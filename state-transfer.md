# V2.1 WakerState

In the waker, there were 6 states. And because direct-copy is disable for possible cancelling situations, we reduced them to 5.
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

1) The sender will call the crossbeam try_send().  On try_send success, should always call on_send() to wake up one or more receiver waker. 

2) On `SendWaker` is allocated, or being popped from object pool (we reused ChannelWaker only in blocking context, no performance benefit for async context). State is set to `Init`. (Because setting this before we call reg_waker(), so it's safe to use Relaxed, which behaves just like non-atomic)

3) Call Registry::reg_waker(). There are a RegistrySender implementation of Single and Multi producer version. RegistryMulti can be implemented with Mutex or SpinLock.  Acquiring and releasing the lock flag will ensure synchronized-with relationship with another thread.

4) The sender side should try_send_oneshot() to double check, in case the receiver consume value before reg_waker() without seeing the SendWaker.  
4.1) If send succeeds, the sender may optionally use cancel_waker() to remove the previous SendWaker and set state to `Done`. (There's no logic error if you don't call cancel_waker, because of the `Init` state, so this can be `Relaxed`).
4.2) If the channel is full,  use commit_waiting() to change the state with SeqCst CAS to `Waiting`. If the CAS suc, then the sender may park(), otherwise it's possible to see `Waked` change on the SendWaker, go back to step (1).
4.3) If the channel is in an undetermined condition (for example, the `stamp` of the slot is not updated yet), use cancel_waker() and the previously registered SendWaker should be dropped, then go back to step (1). 

5) If a receiver sees a registered SendWaker, 

in `Init` state, should wake it (and set to `Waked` state with SeqCst CAS) and pop a next SendWaker. Until  
  

# Difference with v1.0 and v2.0

Previously In v1.0 version. There only two flag in LockedWaker. is_waked and locked. The second retry 