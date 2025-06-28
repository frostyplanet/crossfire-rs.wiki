# Benchmark Result

## Platform

- Intel(R) Core(TM) i7-8550U with hyper-thread, turbo boost on
- Ubuntu 24.04
- rust 1.87.0
- crossbeam v0.8.4
- flume 0.11.1

## Charts

![mpsc unbounded async](images/benchmark-2025-06-27/mpsc_unbounded_async.png)

![mpmc unbounded async](images/benchmark-2025-06-27/mpmc_unbounded_async.png)

![mpsc bounded size 100 async ](images/benchmark-2025-06-27/mpsc_bound_size_100_async.png)

![mpmc bounded size 100 async ](images/benchmark-2025-06-27/mpmc_bound_size_100_async.png)

![mpsc bounded size 1 async ](images/benchmark-2025-06-27/mpsc_bound_size_1_async.png)

![spsc bounded size 100 async ](images/benchmark-2025-06-27/spsc_bound_size_100_async.png)

## The numbers

The measurement unit is million elements per second.

**mpmc ubounded_async** | 1x1 | 2x2 | 4x4 | 8x8 | 16x16 
-- | -- | -- | -- | -- | --
crossfire::mpmc (Me/s) |15.691 | 14.332 | 12.457 | 12.216 | 12.818 
flume (Me/s) |7.9879 |4.7015 | 3.1206 | 3.0562 | 2.9572  
  |   |   |   |   |  
**mpsc unbounded_async** | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
crossfire::mpmc (Me/s) | 15.691 | 14.455 | 13.154 | 10.545 | 10.47
crossfire::mpsc (Me/s) | 18.021 | 15.148 | 13.299 | 11.127 | 10.12
crossfire::spsc (Me/s) | 18.153 |   |   |   |  
flume (Me/s) | 7.9879 | 8.186 | 6.2164 | 5.0646 | 5.0781
  |   |   |   |   |  
**mpsc bounded_async (size 100)** | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
crossfire::mpmc (Me/s) | 10.639 | 9.4709 | 7.4138 | 4.6991 | 3.9492
crossfire::mpsc (Me/s) | 12.104 | 10.377 | 7.8992 | 5.2893 | 3.5925
crossfire::spsc (Me/s) | 10.236 |   |   |   |  
flume (Me/s) | 5.3625 | 4.3943 | 2.9271 | 1.9059 | 1.4388
  |   |   |   |   |  
**mpsc bounded_async (size 1)** | 1x1 | 2x1  | 3x1  | 4x1  |  
crossfire::mpmc (Me/s) | 0.11658 |   |   |   |  
crossfire::mpsc (Me/s) | 0.15023 |   |   |   |  
crossfire::spsc (Me/s) | 0.15373 |   |   |   |  
flume (Me/s) | 0.17626 | 0.24744  | 0.42052   | 0.56692   | 0.533564 
  |   |   |   |   |  
**mpmc bounded_async (size 100)** |   | 2x2 | 4x4 | 8x8 | 16x16
crossfire::mpmc (Me/s) | 10.639  | 8.8728 | 7.6762 | 7.4087 | 7.4475
flume (Me/s) | 7.9879  | 4.1362 | 2.685 | 2.3369 | 2.2937
  |   |   |   |   |  
**mpmc bounded_sync (size 100)** |   | 2x2 | 4x4 | 8x8 | 16x16
crossbeam (Me/s) |   | 14.199 | 15.507 | 13.926 | 8.9083
flume (Me/s) |   | 4.4146 | 2.568 | 1.8669 | 1.4746
  |   |   |   |   |  
**mpsc bounded_sync (size 100)** | 1x1 | 2x1 | 4x1 | 8x1 | 16x1
crossbeam (Me/s) | 17.817 | 18.881 | 19.659 | 19.553 | 16.912
flume (Me/s)| 7.9591 | 5.4153 | 2.0428 | 0.71437 | 0.3531

## Problem and Analysis

- There might be a problem that `criterion` does not generate images on throughput. The data needs to be collected manually.

- Unbounded is better than bounded due to fewer context switches. 

- In most cases, Crossfire throughput is by far higher than Flume. In sync context, Flume is much slower than Crossbeam.

- Currently, SPSC and MPSC are not better than MPMC. Further optimization is needed.

- Inside 1-size bounded async tests, the throughput on crossfire dropped due to high context switches. 
While Flume benchmark result shows that throughput increases when concurrency rises, which is weird. It's the only field in that Flume outperforms Crossfire.

