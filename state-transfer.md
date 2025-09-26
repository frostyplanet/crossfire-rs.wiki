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

On `ChannelWaker` is allocated, or being pop from object pool (we reused ChannelWaker only in blocking context, no performance benefit for async context). State is set to `Init`.

