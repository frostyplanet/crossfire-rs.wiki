Welcome to the crossfire-rs wiki!

# The history of the project

I started the original demo in our internal shared library on 2019.10. Because async/await was relatively new at that time. There was no other option to get an MPMC channel supporting async, so I decided to create a wrapper on crossbeam, which provides lockless MPMC. The basic idea is to wrap Waker in Arc and post to the other side by a channel, so that pending coroutines will be woken by on_send() and on_recv(). 

On 2020.06.29, I turned this piece of code into open source and posted on <https://www.reddit.com/r/rust/comments/hi9vhj/crossfire_yet_another_async_mpmcmpsc_based_on/>. Since there were other async MPMC implementations around, it did not get much attention. Nevertheless, this project was heavily used in our distributed storage, and the algorithm showed reliability. In v2.0, the code was refactored to be more readable and concise, and it shows you the basic considerations of turning sync code into async. 

These are the rules we follow while developing crossfire [Async-and-Future-basics](Async-and-Future-basics).

On 2025.6, I re-visited the long-dusted code, and made some comparison benchmark with other popular channels (flume, kanal...).
I found our performance is still competitive, but the original API design was bad, so I went for a complete rewrite and released v2.0.
Within the lifecycle of v2.0, I did these things:

* Explore with the state transfer, some mistakes have been made, and fixed (refer to [State transfer explained](state-transfer))

* Found a way to minimize the waker overhead in V1.x, for idle-select scenario （v2.0.17）

* Some simple but very effective optimizations to the waker registry, led to 2x performance increase.

* Refine the API for customized polling future， for safe use (v2.0.20).

* Adding test and fixing atomic ordering for Arm. （Although some problem inside Tokio is not discovered until I start testing v2.1）

In the meantime, I started to work on V2.1 with new ideas.

# V2.1 compared to other channels

There are many channels based on locking, besides std and tokio. But no matter how much they have optimized for non-contenting situations,
each time a sender or receiver accesses the shared state of the channel, it prevents access from the other side. So at max, they can only use one core. 

## Flume

Flume is known for rendezvous queues and no safe code implementation. Initially claimed to be faster than Crossbeam, but I failed to reproduce their claim, it's been in maintenance mode. Feature like async timeout is missing. 

## Kanal 

Kanal is very popular, probably due to aggressive idea like "direct-stack copying". 

## Crossbeam


# V2.1 internal details

[Crossbeam algorithm](crossbeam-related)

[State transfer explained](state-transfer) 

# Test

We have a large test suite with various async runtimes and CPU arches, refer to the [Test Status](https://github.com/frostyplanet/crossfire-rs?tab=readme-ov-file#test-status) section in README.

# Benchmark

[2.1.0 vs. 2.0.26（2025-09-21）](benchmark-v2.1.0-vs-v2.0.26-2025‐09‐21)

[2.0.14（2025-08-03）](benchmark-v2.0.14-2025‐08‐03)

[2.0.0（2025-06-27）](benchmark-v2.0-2025‐06‐27)
