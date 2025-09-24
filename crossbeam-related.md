## Understanding the crossbeam algorithm


## Modification to crossbeam
While Crossfire 2.1 has dropped the dependency on crossbeam-channel, because the notification layer in it is not used by us.
This removes the extra cost in waker registry iteration when each time try_send() / try_recv(). 

The code of ArrayQueue is copied within this library, under the [path](https://github.com/frostyplanet/crossfire-rs/blob/master/src/crossbeam/array_queue.rs)

There are some modifications to ArrayQueue:

1). Unused methods are removed (like `force_push()`)

2). Change the type `T` into *const T in push(), in order to reduce moving cost when the channel is full.

The `push()` method is renamed to [push_with_ptr()](https://github.com/frostyplanet/crossfire-rs/blob/151a2fba1096e58474cd1c22dae48aeb2f0eed18/src/crossbeam/array_queue.rs#L229)
 
`crossbeam-channel` has similar ideas. They also maintained a duplicated implementation to ArrayQueue, by splitting the [try_send](https://github.com/crossbeam-rs/crossbeam/blob/master/crossbeam-channel/src/flavors/array.rs#L319) into two steps 

3). Add a new method [try_push_oneshot()](<a href="https://github.com/frostyplanet/crossfire-rs/blob/151a2fba1096e58474cd1c22dae48aeb2f0eed18/src/crossbeam/array_queue.rs#L156">)

Its purpose is just to combine is_full() and try_send() into one call. We use this method to double-check the full condition.
There are three possible return conditions:  full / send_ok / uncertain (need more spinning)
There's a high chance of sending successfully if the channel is not full.
Note that it has the same ordering as the original `is_full()`
```
let tail = self.tail.load(Ordering::SeqCst); 
let head = self.head.load(Ordering::SeqCst);
if head.wrapping_add(self.one_lap) == $tail {
   // full...
}
```


