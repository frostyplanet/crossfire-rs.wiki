# Benchmark Result

## NOTE

- V3.0 has removed enum dispatch and changed to generic flavor interface; the waker registry has also removed enum from it.
- Spsc, Mpsc, and one size has add specified optimized flavor type.
- waker cache has been removed temporarily
- Direct copy has been disabled with no performance loss for multicore

## Platform

- Intel(R) Core(TM) i7-8550U 4 cores with 8 hyper-threads, turbo boost on
- Ubuntu 24.04
- rust 1.92
- tokio 1.49.0
- crossbeam v0.8.4
- flume 0.11.1
- kanal 0.1.1

## bounded channel
### bounded size 100 tokio

unit: million/s

mpsc bounded size 100 tokio | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
-- | -- | -- | -- | -- | --
crossfire::spsc | 73.979 |   |   |   |  
crossfire::mpsc | 59.721 | 57.473 | 51.182 | 41.003 | 38.981
crossfire::mpmc | 39.908 | 35.569 | 34.866 | 30.082 | 28.322
kanal | 10.549 | 10.767 | 10.381 | 10.186 | 10.462
flume | 7.9363 | 5.925 | 4.2317 | 2.6682 | 2.0159
async-channel | 6.0784 | 5.5772 | 5.0109 | 4.2245 | 3.6917
tokio | 6.4089 | 5.9596 | 4.847 | 3.4356 | 2.6008


![mpsc bounded size 100 tokio ](images/benchmark-3.0.0-2026-01-18/mpsc_size_100_tokio.png)

mpmc bounded size 100 tokio |   | 2x2 | 4x4 | 8x8 | 16x16
-- | -- | -- | -- | -- | --
crossfire::mpmc |   | 38.226 | 37.408 | 29.649 | 26.124
kanal |   | 23.578 | 7.6766 | 17.652 | 19.327
flume |   | 5.5305 | 3.8072 | 3.1198 | 2.8173
async-channel |   | 5.677 | 4.9866 | 3.9711 | 3.764


![mpmc bounded size 100 tokio ](images/benchmark-3.0.0-2026-01-18/mpmc_size_100_tokio.png)

### Bounded size 1 async

unit: million/s

mpsc bounded size 1 tokio | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
-- | -- | -- | -- | -- | --
crossfire::spsc | 9.2021 |   |   |   |  
crossfire::mpsc | 7.3764 | 7.0433 | 6.7904 | 6.5864 | 6.3597
crossfire::mpmc | 6.4721 | 6.5146 | 6.9967 | 6.6025 | 6.3291
kanal | 0.32689 | 0.38732 | 0.55014 | 0.81729 | 0.97879
flume | 0.17626 | 0.24744 | 0.42052 | 0.56692 | 0.53564
async-channel | 0.108 | 0.091666 | 0.082779 | 0.08482 | 0.085164


![mpsc bounded size 1 tokio ](images/benchmark-3.0.0-2026-01-18/mpsc_size_1_tokio.png)


### bounded size 100 blocking

mpsc bounded size 100 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
-- | -- | -- | -- | -- | --
crossfire::spsc | 88.031 |   |   |   |  
crossfire::mpsc | 66.271 | 66.502 | 54.369 | 44.274 | 43
crossfire::mpmc | 49.747 | 48.925 | 47.727 | 35.25 | 36.312
crossbeam | 30.81 | 31.817 | 28.523 | 33.881 | 33.278
kanal | 24.679 | 30.299 | 23.54 | 18.938 | 17.71
flume | 13.132 | 8.0159 | 3.3441 | 1.0544 | 0.51756


![mpsc bounded size 100 blocking](images/benchmark-3.0.0-2026-01-18/mpsc_size_100_sync.png)


mpmc bounded size 100 blocking |   | 2x2 | 4x4 | 8x8 | 16x16
-- | -- | -- | -- | -- | --
crossfire::mpmc |   | 54.944 | 50.379 | 32.673 | 16.794
crossbeam |   | 33.082 | 26.475 | 19.569 | 13.245
kanal |   | 16.104 | 20.459 | 7.9588 | 9.6356
flume |   | 6.8004 | 3.775 | 2.5744 | 2.0051

![mpmc bounded size 100 blocking](images/benchmark-3.0.0-2026-01-18/mpmc_size_100_sync.png)

### bounded size 1 blocking

unit: million/s

mpsc bounded size 1 blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
-- | -- | -- | -- | -- | --
crossfire::spsc | 7.9813 |   |   |   |  
crossfire::mpsc | 5.7645 | 5.7612 | 6.3827 | 5.7732 | 5.0576
crossfire::mpmc | 5.383 | 5.8303 | 6.9236 | 5.7188 | 5.0733
crossbeam | 4.8877 | 4.7712 | 5.5047 | 5.5022 | 5.8586
kanal | 2.7992 | 2.9495 | 2.4648 | 1.6127 | 1.4414
flume | 0.4225 | 0.50063 | 0.55053 | 0.39121 | 0.30535


![mpsc bounded size 1 blocking](images/benchmark-3.0.0-2026-01-18/mpsc_size_1_sync.png)

## Unbounded Channel


### Unbounded async

unit: million/s

mpsc unbounded_async | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
-- | -- | -- | -- | -- | --
crossfire::spsc | 38.405 |   |   |   |  
crossfire::mpsc | 38.789 | 39.228 | 38.446 | 40.208 | 39.984
crossfire::mpmc | 37.934 | 37.917 | 37.973 | 36.419 | 36.937
kanal | 36.054 | 38.284 | 32.155 | 28.497 | 31.057
flume | 12.279 | 11.153 | 9.1671 | 7.5639 | 7.4911
async-channel | 5.8421 | 5.0894 | 4.9306 | 4.2715 | 4.2476
tokio | 5.1505 | 5.8724 | 8.1421 | 8.1421 | 7.9821


![mpsc unbounded async](images/benchmark-3.0.0-2026-01-18/mpsc_unbounded_tokio.png)

unit: million/s

mpmc ubounded_async |   | 2x2 | 4x4 | 8x8 | 16x16
-- | -- | -- | -- | -- | --
crossfire::mpmc (Me/s) |   | 40.115 | 39.324 | 38.458 | 39.195
kanal |   | 29.896 | 19.624 | 16.905 | 18.758
flume (Me/s) |   | 7.4458 | 4.3728 | 4.3213 | 4.5644
async-channel |   | 4.9271 | 4.5423 | 4.1087 | 4.3246


![mpmc unbounded async](images/benchmark-3.0.0-2026-01-18/mpmc_unbounded_tokio.png)


### unbounded blocking

unit: million/s

mpsc unbounded blocking | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
-- | -- | -- | -- | -- | --
crossfire(spsc) | 40.057 |   |   |   |  
crossfire(mpsc) | 40.259 | 39.197 | 38.479 | 37.964 | 37.871
crossfire(mpmc) | 40.187 | 37.998 | 39.35 | 37.007 | 38.424
crossbeam | 28.095 | 41.119 | 38.08 | 39.705 | 39.771
kanal | 28.146 | 39.225 | 37.825 | 23.933 | 24.65
flume | 12.445 | 10.086 | 9.1263 | 7.3567 | 7.2426

![mpsc unbounded blocking](images/benchmark-3.0.0-2026-01-18/mpsc_unbounded_sync.png)

mpmc unbounded blocking |   | 2x2 | 4x4 | 8x8 | 16x16
-- | -- | -- | -- | -- | --
crossfire(mpmc) |   | 40.509 | 43.256 | 45.009 | 29.941
crossbeam |   | 40.445 | 37.37 | 39.01 | 38.949
kanal |   | 17.218 | 21.637 | 22.024 | 14.515
flume |   | 8.1359 | 4.8267 | 4.1219 | 4.2847


![mpmc unbounded blocking](images/benchmark-3.0.0-2026-01-18/mpmc_unbounded_sync.png)

## Select


4 mpsc chanels sync context | default/fair | bias | rand
-- | -- | -- | --
crossfire multiplex | 46.236 | 12.957 | 12.07
crossfire select | 29.353 | 11.103 | 16.367
crossbeam select | 21.489 | 14.174 |  

![4 mpsc select](images/benchmark-3.0.0-2026-01-18/4_mpsc_select.png)

## Problem and Analysis

- In async context, SPSC, MPSC benefit from the removal of enum.  While in the blocking context, not much change due to the compiler already optimized out the unreachable branch for previous versions.
- SPSC and MPSC has been greatly improved (+70%/ +30%  compared to beta version), thanks to reduced atomic ops and CPU cache affinity
- Direct-copy mechanism has been disabled due to miri report of race, performance mostly unchanged for multicore