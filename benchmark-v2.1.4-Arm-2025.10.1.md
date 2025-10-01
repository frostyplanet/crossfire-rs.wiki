# Benchmark Result

## Platform

- VPS from netcup,  6 vcpu, Neoverse-N1（aarch64）
```
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x3
CPU part        : 0xd0c
CPU revision    : 1
``` 
- benchmark inside podman
- kernel 6.8.0-84-generic
- Ubuntu 24.04
- rust 1.90.0
- tokio 1.47.0
- crossbeam v0.8.4
- flume 0.11.1
- kanal 0.1.1

## async context
### bounded size 100 async

unit: million/s

mpsc bounded size 100 tokio | 1x1 | 2x1 | 4x1 | 8x1
-- | -- | -- | -- | --
crossfire::spsc | 8.9564 |   |   |  
crossfire::mpsc | 8.2027 | 5.4497 | 3.9956 | 3.8059
crossfire::mpmc | 8.7647 | 6.1908 | 4.0581 | 3.8019
kanal | 1.6676 | 1.8238 | 1.777 | 1.6707
flume | 4.1508 | 3.5783 | 2.6907 | 2.2914
async-channel | 3.4617 | 2.9496 | 2.1827 | 1.8034
tokio | 3.4999 | 3.5604 | 3.1774 | 3.3933

mpmc bounded size 100 tokio |   | 2x2 | 4x4
-- | -- | -- | --
crossfire::mpmc |   | 7.0868 | 3.6549
kanal |   | 12.297 | 15.326
flume |   | 4.1951 | 2.4028
async-channel |   | 3.4427 | 2.3068


### Bounded size 1 async

unit: million/s

mpsc bounded size 1 tokio | 1x1 | 2x1 | 4x1
-- | -- | -- | --
crossfire::spsc | 1.9285 |   |  
crossfire::mpsc | 1.9913 | 2.0322 | 1.8921
crossfire::mpmc | 1.9373 | 1.9333 | 1.9276
kanal | 0.083114 | 0.14918 | 0.16501
flume | 0.08637 | 0.12392 | 0.21258
async-channel | 0.056699 | 0.054102 | 0.054227


### Unbounded async

unit: million/s

mpsc unbounded_async | 1x1 | 2x1 | 4x1 | 8x1
-- | -- | -- | -- | --
crossfire::spsc | 17.492 |   |   |  
crossfire::mpsc | 18.021 | 19.047 | 11.333 | 8.44
crossfire::mpmc | 18.174 | 19.75 | 11.189 | 8.1619
kanal | 25.989 | 25.974 | 25.449 | 25.09
flume | 6.0414 | 5.4546 | 4.4193 | 4.0353
async-channel | 7.1463 | 3.7671 | 2.5539 | 2.2635
tokio | 5.009 | 4.5047 | 3.8838 | 3.0428


unit: million/s

mpmc ubounded_async |   | 2x2 | 4x4
-- | -- | -- | --
crossfire::mpmc (Me/s) |   | 14.767 | 9.2072
kanal |   | 24.285 | 22.697
flume (Me/s) |   | 4.5605 | 2.5217
async-channel |   | 3.91 | 2.4795


## blocking context

### bounded size 100 blocking

unit: million/s

mpsc bounded size 100 blocking | 1x1 | 2x1 | 4x1 | 8x1
-- | -- | -- | -- | --
crossfire::spsc | 12.528 |   |   |  
crossfire::mpsc | 17.432 | 10.999 | 3.8841 | 2.6931
crossfire::mpmc | 14.71 | 12.016 | 4.1843 | 2.7595
crossbeam | 13.641 | 5.4652 | 3.4853 | 2.583
kanal | 0.85575 | 0.97957 | 0.96202 | 1.187
flume | 5.58 | 4.5838 | 2.1031 | 0.97861

mpmc bounded size 100 blocking |   | 2x2 | 4x4
-- | -- | -- | --
crossfire::mpmc |   | 10.092 | 3.7189
crossbeam |   | 6.7074 | 2.9651
kanal |   | 1.3942 | 2.885
flume |   | 3.5695 | 1.7154


### bounded size 1 blocking

unit: million/s
mpsc bounded size 1 blocking | 1x1 | 2x1 | 4x1
-- | -- | -- | --
crossfire::spsc | 1.2613 |   |  
crossfire::mpsc | 1.2255 | 1.2112 | 1.0124
crossfire::mpmc | 1.2502 | 1.2355 | 1.2355
crossbeam | 2.7557 | 2.8051 | 2.0517
kanal | 1.117 | 0.9924 | 0.9961
flume | 0.15911 | 0.19569 | 0.24579


### unbounded blocking

unit: million/s

mpsc unbounded blocking | 1x1 | 2x1 | 4x1 | 8x1
-- | -- | -- | -- | --
crossfire(spsc) | 20.065 |   |   |  
crossfire(mpsc) | 20.291 | 19.457 | 10.982 | 9.0552
crossfire(mpmc) | 20.326 | 19.896 | 11.713 | 8.338
crossbeam | 19.432 | 20.859 | 11.757 | 9.082
kanal | 27.649 | 27.934 | 27.157 | 26.675
flume | 6.2448 | 5.5508 | 4.423 | 3.7978

mpmc unbounded blocking |   | 2x2 | 4x4
-- | -- | -- | --
crossfire(mpmc) |   | 13.104 | 8.2582
crossbeam |   | 14.542 | 8.7837
kanal |   | 23.912 | 21.158
flume |   | 3.936 | 2.0722

## Problem and Analysis

- Optimise backoff limit for Arm, so the scores of size 1 have increased.
- There's no native CAS instruction on Arm, but crossfire uses a lot of CAS. 
- Some potential optimizations:
  - Skip unnecessary CAS