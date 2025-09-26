## V2.1 WakerState

In the waker, there were 6 states. And because direct-copy is disabled for possible cancelling situations, we reduced them to 5.
```
pub enum WakerState {
    Init = 0, // A temporary state, https://github.com/frostyplanet/crossfire-rs/issues/22
    Waiting = 1,
    //Copy = 2, // Omit due to skipping direct copy on async or with deadline
    Waked = 3,
    Closed = 4, // Channel closed, or timeout cancellation
    Done = 5,
}
```

Let view the state transfer from the sender-side:

1. The sender will call the crossbeam try_send().  On try_send success, should always call on_send() to wake up one or more receiver waker. 

2. On `SendWaker` is allocated, or being popped from object pool (we reused ChannelWaker only in blocking context, no performance benefit for async context). State is set to `Init`. (Because setting this before we call reg_waker(), so it's safe to use Relaxed, which behaves just like non-atomic)

3. Call Registry::reg_waker(). The Registry can be either `RegistrySingle` or `RegistryMulti`. `RegistryMulti` can be implemented with Mutex or SpinLock.  Acquiring and releasing the lock flag will ensure a synchronized-with (and happen-before) relationship with another thread.

4. The sender side should try_send_oneshot() to double check, in case the receiver consumes value before reg_waker() without seeing the SendWaker.  

    4.1. If send succeeds, the sender may optionally use cancel_waker() to remove the previous SendWaker and set the state to `Done`. (There's no logic error if you don't call cancel_waker, because of the `Init` state, so this can be `Relaxed`).

    4.2. If the channel is full,  use `commit_waiting()` to change the state with SeqCst CAS to `Waiting`.

      + If the CAS suc, then the sender may park(); 

         + park() could be early return (spurious wake if in async case), check the stat with load(SeqCst)

           + if it's still `Waiting`, then it's safe to park() again.
          
           + if it's `Wake`, go to step (1)

           + If it's `Done`: direct-copy success case, return.
           
           + If it's `Closed`: abort because the channel is closed.           
           
      + the CAS might fail and see:

        + `Waked` state (woken up by the other side), go back to step (1).

        + `Closed` state: abort because the channel is closed.

    4.3. If the channel is in an undetermined condition (for example, the `stamp` of the slot has not been updated yet), 

        + optionally use `cancel_waker()` to prevent waker accumulation in the Registry (the same as 4.1) 

        + The previously registered **waker should be dropped and not used again**, to prevent a racing condition. Because there's no guarantee that `cancel_waker()` can take the waker before consumed by the other side.

        + then go back to step (1). 

The receiver side:

5. when try_recv success, call `on_recv()`, in which it will call `fire()` on the sender Registry. `fire()` will `pop()` a registered SendWaker and it will perform `wake_or_copy()`  (For RecvWaker, it is `wake()`).

    + If `wake_or_copy()` or `wake()` returns `WakeResult::Send` or `WakeResult::Waked`, it will stop iteration and return;

    + Otherwise (WakerResult::Next, `WakerResult::Skip`), it should continue iteration with `pop()`.  

6. `wake_or_copy()` / `wake()`: It's ok use Relaxed to read the state, because the lock in pop() has already established a happen-before relationship with `reg_waker()`, everything we do before `reg_waker()` and in `reg_waker()` will be seen here. (A load(Relaxed) is equal to a non-atomic read) 

    6.1. If the state is `Init` 

     + use SeqCst CAS to convert to `Waked`

         + On CAS success, let the sender unpark, and return `WakeResult::Next` which indicates continue polling more waker.

         + On CAS fail, loop with the new state that has been read. 

    6.2. If the state is `Waiting`,

     + do direct_copy if the data pointer is set in SendWaker,

         + return `WakeResult::Sent` on a successful send, it will trigger `on_send()`
         
         + otherwise (channel full), fall through. 

     + Then change WakerState to `Waked` (or `Done` on direct-copy success) with `SeqCst`. (CAS is not required because the `Waiting` state means the sender is already parked and there is no further action.)
    
     + let the waker unpark.

    6.3. If the state is >= `Waked`, these states are considered final, just do nothing and return `WakeResult::Skip`.

      + `Waked` means the waker has been canceled
         
      + `Done` means the double check try_send_oneshot() or try_recv success

      + `Closed` is not possible here since our side is not closed

**NOTE：**

for AsyncStream::poll_item() and AsyncSink::poll_send(), `commit_to_waiting()` is skipped (there's no `Waiting` state). In case user embeds these poll_XX() functions among other stuff and don't strictly call poll_XX() again while the future is poll again, so that there will not be a deadlock situation which they don't realize. 


## Difference with V1.0

Previously in V1.0, there were only two flags in `LockedWaker`. `is_waked` and `locked`. `is_waked == false` equals to current `Waiting` state. There was no problem, because reg_waker will put a waker with `locked` = true, the lock is not released until the double-check channel full/empty is done. And the other side spins until the lock can be acquired, and only calls waked() when is_waked = false.

What will happen if there's no spinlock in the waker and there's no `Init` state? In the initial versions of V2.0, I made this mistake, and it was proven wrong. Refer to https://github.com/frostyplanet/crossfire-rs/issues/22.  (because of this, we add `Init` state in V2.0.13).

Consider the following scenario without `Init` state, in the case with a bounded channel size 1:
```
(1): thread1(sender) try_send failed
(2): thread1(sender) reg_send_async (waker1)
(3): thread1(sender) while double check with try_send SUCCESS, but waker is still in the sender Registry.
(4): thread2(sender) reg_send_async (waker2)
(5): thread2(sender) try_send failed (channel is full).
(6): thread3(receiver) try_recv  SUCCESS,   (channel is empty)
(7): thread3(receiver) on_recv,  saw  waker1. (waked=false)
(8): thread3(receiver) waker1.wake() and returned. waked=true.
(9): thread1(sender) tried to cancel waker1, which is registered from (2), but it has already been consumed in (7).
(10): No more receivers will call try_recv() again, 
```

But there is one sender left after (10), thread3(sender) will hang while the channel is empty (because waker2 is not called)