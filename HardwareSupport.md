## Introduction

This wiki is intended to track the support for various hardware types within the BLIS framework source distribution.

If you are a developer and have already contributed kernels, and need this wiki updated, please contact the [blis-devel](http://groups.google.com/group/blis-devel) mailing list.


## Level-3 micro-kernels

The following table lists architectures for which there exist optimized level-3 micro-kernels, which micro-kernels are optimized, the name of the author or maintainer, and the current status of the micro-kernels.

A few remarks / reminders:
  * Optimizing only the [gemm micro-kernel](KernelsHowTo#gemm-micro-kernel) will result in optimal performance for all [level-3 operations](BLISAPIQuickReference#level-3-operations) except `trsm` (which will typically achieve 60 - 80% of attainable peak performance).
  * The [trsm](BLISAPIQuickReference#trsm) operation needs the [gemmtrsm micro-kernel(s)](KernelsHowTo#gemmtrsm-micro-kernels), in addition to the aforementioned [gemm micro-kernel](KernelsHowTo#gemm-micro-kernel), in order reach optimal performance.
  * The [trsm](BLISAPIQuickReference#trsm) operation can be accelerated (though not optimized) by instead providing an optimized [trsm micro-kernel](KernelsHowTo#trsm-micro-kernels) in addition to the [gemm micro-kernel](KernelsHowTo#gemm-micro-kernel).
  * Induced complex implementations are employed in all situations where the real domain [gemm micro-kernel](KernelsHowTo#gemm-micro-kernel) of the corresponding precision is available.

| Vendor/Architecture          | BLIS configuration | `gemm` | `trsm` | `gemmtrsm` | Maintainer(s)        | Status    |
|:-----------------------------|:-------------------|:-------|:-------|:-----------|:---------------------|:----------|
| AMD Piledriver (AVX/FMA3)    | `piledriver`       | `sdcz` |        |            | Field Van Zee        | Stable    |
| AMD Excavator (AVX/FMA3)     | `carrizo`          | `sdcz` |        |            | Field Van Zee        | Stable    |
| ARM Cortex-A9/A15 (NEON int) | `cortex-a9,-a15`   | `sd`   |        |            | Francisco Igual      | Testing   |
| ARMv8 (NEON int)             | `armv8a`           | `sdcz` |        |            | Francisco Igual      | Testing   |
| IBM Blue Gene/Q (QPX int)    | `bgq`              |  `d`   |        |            | Tyler Smith          | Testing   |
| IBM Power7 (QPX int)         | `power7`           |  `d`   |        |            | Mike Kistler         | Testing   |
| Intel Dunnington (SSE3)      | `dunnington`       | `sd`   |  `d`   |  `d`       | Field Van Zee        | Stable    |
| Intel MIC (AVX/FMA3)         | `mic`              |  `d`   |        |            | Tyler Smith          | Testing   |
| Intel Sandy Bridge, Ivy Bridge (AVX asm) | `sandybridge`      | `sdcz` |        |            | Field Van Zee        | Stable    |
| Intel Haswell, Broadwell (AVX asm)      | `haswell`          | `sd`   |        |            | Field Van Zee        | Stable    |
| Loongson 3A                  | `loongson3a`       |  `d`   |        |            | Xianyi Zhang         | Testing   |
| reference (C99)              | `reference`        | `sdcz` | `sdcz` | `sdcz`     | Field Van Zee        | Stable    |
| template (C99)               | `template`         | `sdcz` | `sdcz` | `sdcz`     | Field Van Zee        | Stable    |
