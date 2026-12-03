# AMD shape migration comparisons

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

[Client report](README.md) | [Detailed evidence](DETAILS.md)

Only forward upgrades in the listed generation/variant order are included: **E3 → E4 → E5 → E6 → E6.Ax**. All forward jumps are retained; reverse and same-shape routes are omitted. This order does not imply a performance improvement in every workload. These are comparisons of separately provisioned VMs, not measurements of an in-place migration.

Standard-to-Ax variant upgrades are included where present.

Percent change = (target / source − 1) × 100, calculated before rounding. Positive means a larger score/rate; negative latency change means lower latency. These ratios do not predict application speedup, cost savings or how many production VMs can be removed.

All shapes in this report were measured in Frankfurt (eu-frankfurt-1). The detailed page retains the actual AD/FD placements.

All comparisons use 8 vCPU / 32 GB. Three VMs per shape, two measured runs per VM; no excluded whole-suite warmup. The range-overlap flag describes VM medians, not a confidence interval or a significance test.

## Migration overview

<!-- migration-charts:start overview -->

Each row is a forward migration; cells show observed changes in the six headline metrics. All six are scores or throughput, so positive is favorable. No overall application-speedup score is inferred.

![Migration headline changes (%)](charts/migrations/overview.png)

<!-- migration-charts:end -->

<details>
<summary>Show migration overview values</summary>

| Source → target | Single-Core | Multi-Core | Prime CPU 1T | Prime CPU 8T | Triad 1T | Triad 8T | Region context |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| [E3 → E4](#e3-to-e4) | +10% | +12% | +127% | +139% | +24% | +12% | Same region |
| [E3 → E5](#e3-to-e5) | +37% | +46% | +158% | +173% | +14% | +27% | Same region |
| [E3 → E6](#e3-to-e6) | +76% | +86% | +203% | +207% | +178% | +58% | Same region |
| [E3 → E6.Ax](#e3-to-e6-ax) | +81% | +88% | +204% | +209% | +202% | +59% | Same region |
| [E4 → E5](#e4-to-e5) | +24% | +29% | +14% | +14% | -8% | +13% | Same region |
| [E4 → E6](#e4-to-e6) | +60% | +66% | +34% | +28% | +124% | +42% | Same region |
| [E4 → E6.Ax](#e4-to-e6-ax) | +64% | +67% | +34% | +29% | +144% | +42% | Same region |
| [E5 → E6](#e5-to-e6) | +29% | +28% | +18% | +12% | +144% | +25% | Same region |
| [E5 → E6.Ax](#e5-to-e6-ax) | +32% | +29% | +18% | +13% | +165% | +25% | Same region |
| [E6 → E6.Ax](#e6-to-e6-ax) | +3% | +1% | 0% | +1% | +9% | 0% | Same region |

</details>

## Before an actual migration

- Identify the application bottleneck and match the relevant workload below; retain a production-like application test as the acceptance criterion.
- Check target image/OS compatibility, native binaries and libraries, licensing, target-region capacity and service limits. Same CPU architecture does not guarantee image or application compatibility.
- All targets in this family use 4 OCPU / 8 vCPU / 32 GB. Recalculate target OCPU and memory allocations for your application. No price/performance comparison is included.
- Validate networking, storage, attached VNICs, latency and availability requirements separately; this CPU/memory campaign did not measure them.
- Prepare a backup, planned cutover and rollback. A supported in-place shape change may reboot the VM; a cross-region application move is a separate operation.

Oracle documents [shape-change prerequisites](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/resizinginstances.htm) and [image compatibility for flexible shapes](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computeshapes.htm). This report does not certify that a specific source image can be resized to every listed target.

<a id="e3-to-e4"></a>

## E3 to E4

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e3-to-e4 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e3-to-e4-overview.png)

![Geekbench workload changes](charts/migrations/e3-to-e4-geekbench.png)

![CPU and memory metric changes](charts/migrations/e3-to-e4-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,436 | 6,007 | +11% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 5,816 | 6,145 | +6% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 5,851 | 6,145 | +5% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 4,824 | 5,393 | +12% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 6,323 | 7,153 | +13% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 3,652 | 4,805 | +32% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 5,424 | 6,094 | +12% | higher | Overlap |
| Multi-Core / Ray Tracer / score (score) | 7,542 | 8,303 | +10% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,436 | 1,510 | +5% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,545 | 1,562 | +1% | higher | Overlap |
| Single-Core / HTML5 Browser / score (score) | 1,179 | 1,368 | +16% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,376 | 1,504 | +9% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,175 | 1,304 | +11% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,182 | 1,186 | 0% | higher | Overlap |
| Single-Core / Text Processing / score (score) | 1,119 | 1,295 | +16% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,264 | 1,432 | +13% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,061 | 1,435 | +35% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,386 | 1,584 | +14% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,375 | 1,467 | +7% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,506 | 1,570 | +4% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,314 | 1,341 | +2% | higher | Overlap |
| Single-Core / Video Encoder / score (score) | 1,228 | 1,406 | +14% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,325 | 1,482 | +12% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,424 | 1,589 | +12% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,502 | 6,185 | +12% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,301 | 1,435 | +10% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 17,126 | 24,371 | +42% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 34,131 | 36,749 | +8% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 17,041 | 22,733 | +33% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 16,099 | 19,973 | +24% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 33,012 | 36,913 | +12% | higher | Overlap |
| Copy - 8 threads (MB/s) | 43,401 | 44,721 | +3% | higher | Overlap |
| Scale - 8 threads (MB/s) | 31,129 | 35,286 | +13% | higher | Overlap |
| Triad - 8 threads (MB/s) | 32,971 | 36,898 | +12% | higher | Overlap |
| CPU throughput - 1 thread (events/s) | 634 | 1,438 | +127% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 1,580 | 700 | -56% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 2,635 | 6,298 | +139% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 3,070 | 1,270 | -59% | lower | Do not overlap |

</details>

<a id="e3-to-e5"></a>

## E3 to E5

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e3-to-e5 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e3-to-e5-overview.png)

![Geekbench workload changes](charts/migrations/e3-to-e5-geekbench.png)

![CPU and memory metric changes](charts/migrations/e3-to-e5-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,436 | 7,030 | +29% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 5,816 | 8,831 | +52% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 5,851 | 8,616 | +47% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 4,824 | 7,667 | +59% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 6,323 | 8,927 | +41% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 3,652 | 5,864 | +61% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 5,424 | 7,528 | +39% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 7,542 | 10,617 | +41% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,436 | 1,787 | +24% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,545 | 1,859 | +20% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,179 | 1,792 | +52% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,376 | 1,798 | +31% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,175 | 1,814 | +54% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,182 | 1,660 | +40% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,119 | 1,666 | +49% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,264 | 1,755 | +39% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,061 | 1,795 | +69% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,386 | 2,085 | +50% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,375 | 1,698 | +23% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,506 | 1,857 | +23% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,314 | 1,690 | +29% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,228 | 1,715 | +40% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,325 | 1,739 | +31% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,424 | 1,825 | +28% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,502 | 8,006 | +46% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,301 | 1,781 | +37% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 17,126 | 21,809 | +27% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 34,131 | 35,104 | +3% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 17,041 | 21,898 | +29% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 16,099 | 18,343 | +14% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 33,012 | 42,218 | +28% | higher | Overlap |
| Copy - 8 threads (MB/s) | 43,401 | 53,263 | +23% | higher | Overlap |
| Scale - 8 threads (MB/s) | 31,129 | 42,252 | +36% | higher | Overlap |
| Triad - 8 threads (MB/s) | 32,971 | 41,877 | +27% | higher | Overlap |
| CPU throughput - 1 thread (events/s) | 634 | 1,633 | +158% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 1,580 | 620 | -61% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 2,635 | 7,192 | +173% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 3,070 | 1,120 | -64% | lower | Do not overlap |

</details>

<a id="e3-to-e6"></a>

## E3 to E6

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e3-to-e6 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e3-to-e6-overview.png)

![Geekbench workload changes](charts/migrations/e3-to-e6-geekbench.png)

![CPU and memory metric changes](charts/migrations/e3-to-e6-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,436 | 8,540 | +57% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 5,816 | 11,600 | +99% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 5,851 | 10,832 | +85% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 4,824 | 9,757 | +102% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 6,323 | 11,495 | +82% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 3,652 | 7,677 | +110% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 5,424 | 9,510 | +75% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 7,542 | 13,186 | +75% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,436 | 2,131 | +48% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,545 | 2,210 | +43% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,179 | 2,280 | +93% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,376 | 2,457 | +79% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,175 | 2,292 | +95% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,182 | 1,966 | +66% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,119 | 2,261 | +102% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,264 | 2,181 | +73% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,061 | 2,232 | +110% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,386 | 3,220 | +132% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,375 | 2,072 | +51% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,506 | 2,666 | +77% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,314 | 2,099 | +60% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,228 | 2,308 | +88% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,325 | 2,100 | +58% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,424 | 2,810 | +97% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,502 | 10,257 | +86% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,301 | 2,296 | +76% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 17,126 | 45,931 | +168% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 34,131 | 47,547 | +39% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 17,041 | 44,192 | +159% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 16,099 | 44,734 | +178% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 33,012 | 52,386 | +59% | higher | Overlap |
| Copy - 8 threads (MB/s) | 43,401 | 59,517 | +37% | higher | Overlap |
| Scale - 8 threads (MB/s) | 31,129 | 50,071 | +61% | higher | Overlap |
| Triad - 8 threads (MB/s) | 32,971 | 52,229 | +58% | higher | Overlap |
| CPU throughput - 1 thread (events/s) | 634 | 1,923 | +203% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 1,580 | 530 | -66% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 2,635 | 8,090 | +207% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 3,070 | 990 | -68% | lower | Do not overlap |

</details>

<a id="e3-to-e6-ax"></a>

## E3 to E6.Ax

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e3-to-e6-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e3-to-e6-ax-overview.png)

![Geekbench workload changes](charts/migrations/e3-to-e6-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/e3-to-e6-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,436 | 8,724 | +61% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 5,816 | 11,632 | +100% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 5,851 | 10,995 | +88% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 4,824 | 9,900 | +105% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 6,323 | 11,544 | +83% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 3,652 | 7,717 | +111% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 5,424 | 9,655 | +78% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 7,542 | 13,391 | +78% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,436 | 2,134 | +49% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,545 | 2,378 | +54% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,179 | 2,327 | +97% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,376 | 2,501 | +82% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,175 | 2,330 | +98% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,182 | 1,981 | +68% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,119 | 2,287 | +104% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,264 | 2,185 | +73% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,061 | 2,273 | +114% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,386 | 3,313 | +139% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,375 | 2,094 | +52% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,506 | 2,745 | +82% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,314 | 2,093 | +59% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,228 | 2,371 | +93% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,325 | 2,107 | +59% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,424 | 2,899 | +104% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,502 | 10,330 | +88% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,301 | 2,359 | +81% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 17,126 | 48,798 | +185% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 34,131 | 51,934 | +52% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 17,041 | 47,007 | +176% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 16,099 | 48,646 | +202% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 33,012 | 52,729 | +60% | higher | Overlap |
| Copy - 8 threads (MB/s) | 43,401 | 60,419 | +39% | higher | Overlap |
| Scale - 8 threads (MB/s) | 31,129 | 52,068 | +67% | higher | Overlap |
| Triad - 8 threads (MB/s) | 32,971 | 52,472 | +59% | higher | Overlap |
| CPU throughput - 1 thread (events/s) | 634 | 1,927 | +204% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 1,580 | 530 | -66% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 2,635 | 8,131 | +209% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 3,070 | 990 | -68% | lower | Do not overlap |

</details>

<a id="e4-to-e5"></a>

## E4 to E5

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e4-to-e5 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e4-to-e5-overview.png)

![Geekbench workload changes](charts/migrations/e4-to-e5-geekbench.png)

![CPU and memory metric changes](charts/migrations/e4-to-e5-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,007 | 7,030 | +17% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,145 | 8,831 | +44% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 6,145 | 8,616 | +40% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 5,393 | 7,667 | +42% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 7,153 | 8,927 | +25% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,805 | 5,864 | +22% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 6,094 | 7,528 | +24% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 8,303 | 10,617 | +28% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,510 | 1,787 | +18% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,562 | 1,859 | +19% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,368 | 1,792 | +31% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,504 | 1,798 | +20% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,304 | 1,814 | +39% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,186 | 1,660 | +40% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,295 | 1,666 | +29% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,432 | 1,755 | +23% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,435 | 1,795 | +25% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,584 | 2,085 | +32% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,467 | 1,698 | +16% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,570 | 1,857 | +18% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,341 | 1,690 | +26% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,406 | 1,715 | +22% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,482 | 1,739 | +17% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,589 | 1,825 | +15% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,185 | 8,006 | +29% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,435 | 1,781 | +24% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 24,371 | 21,809 | -11% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 36,749 | 35,104 | -4% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 22,733 | 21,898 | -4% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 19,973 | 18,343 | -8% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 36,913 | 42,218 | +14% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 44,721 | 53,263 | +19% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 35,286 | 42,252 | +20% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 36,898 | 41,877 | +13% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,438 | 1,633 | +14% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 700 | 620 | -11% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 6,298 | 7,192 | +14% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,270 | 1,120 | -12% | lower | Do not overlap |

</details>

<a id="e4-to-e6"></a>

## E4 to E6

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e4-to-e6 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e4-to-e6-overview.png)

![Geekbench workload changes](charts/migrations/e4-to-e6-geekbench.png)

![CPU and memory metric changes](charts/migrations/e4-to-e6-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,007 | 8,540 | +42% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,145 | 11,600 | +89% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 6,145 | 10,832 | +76% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 5,393 | 9,757 | +81% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 7,153 | 11,495 | +61% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,805 | 7,677 | +60% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 6,094 | 9,510 | +56% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 8,303 | 13,186 | +59% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,510 | 2,131 | +41% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,562 | 2,210 | +41% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,368 | 2,280 | +67% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,504 | 2,457 | +63% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,304 | 2,292 | +76% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,186 | 1,966 | +66% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,295 | 2,261 | +75% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,432 | 2,181 | +52% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,435 | 2,232 | +56% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,584 | 3,220 | +103% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,467 | 2,072 | +41% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,570 | 2,666 | +70% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,341 | 2,099 | +57% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,406 | 2,308 | +64% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,482 | 2,100 | +42% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,589 | 2,810 | +77% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,185 | 10,257 | +66% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,435 | 2,296 | +60% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 24,371 | 45,931 | +88% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 36,749 | 47,547 | +29% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 22,733 | 44,192 | +94% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 19,973 | 44,734 | +124% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 36,913 | 52,386 | +42% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 44,721 | 59,517 | +33% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 35,286 | 50,071 | +42% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 36,898 | 52,229 | +42% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,438 | 1,923 | +34% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 700 | 530 | -24% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 6,298 | 8,090 | +28% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,270 | 990 | -22% | lower | Do not overlap |

</details>

<a id="e4-to-e6-ax"></a>

## E4 to E6.Ax

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e4-to-e6-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e4-to-e6-ax-overview.png)

![Geekbench workload changes](charts/migrations/e4-to-e6-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/e4-to-e6-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,007 | 8,724 | +45% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,145 | 11,632 | +89% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 6,145 | 10,995 | +79% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 5,393 | 9,900 | +84% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 7,153 | 11,544 | +61% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,805 | 7,717 | +61% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 6,094 | 9,655 | +58% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 8,303 | 13,391 | +61% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,510 | 2,134 | +41% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,562 | 2,378 | +52% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,368 | 2,327 | +70% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,504 | 2,501 | +66% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,304 | 2,330 | +79% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,186 | 1,981 | +67% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,295 | 2,287 | +77% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,432 | 2,185 | +53% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,435 | 2,273 | +58% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,584 | 3,313 | +109% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,467 | 2,094 | +43% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,570 | 2,745 | +75% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,341 | 2,093 | +56% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,406 | 2,371 | +69% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,482 | 2,107 | +42% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,589 | 2,899 | +82% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,185 | 10,330 | +67% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,435 | 2,359 | +64% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 24,371 | 48,798 | +100% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 36,749 | 51,934 | +41% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 22,733 | 47,007 | +107% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 19,973 | 48,646 | +144% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 36,913 | 52,729 | +43% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 44,721 | 60,419 | +35% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 35,286 | 52,068 | +48% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 36,898 | 52,472 | +42% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,438 | 1,927 | +34% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 700 | 530 | -24% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 6,298 | 8,131 | +29% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,270 | 990 | -22% | lower | Do not overlap |

</details>

<a id="e5-to-e6"></a>

## E5 to E6

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e5-to-e6 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e5-to-e6-overview.png)

![Geekbench workload changes](charts/migrations/e5-to-e6-geekbench.png)

![CPU and memory metric changes](charts/migrations/e5-to-e6-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 7,030 | 8,540 | +21% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 8,831 | 11,600 | +31% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 8,616 | 10,832 | +26% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 7,667 | 9,757 | +27% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 8,927 | 11,495 | +29% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 5,864 | 7,677 | +31% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 7,528 | 9,510 | +26% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 10,617 | 13,186 | +24% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,787 | 2,131 | +19% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,859 | 2,210 | +19% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,792 | 2,280 | +27% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,798 | 2,457 | +37% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,814 | 2,292 | +26% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,660 | 1,966 | +18% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,666 | 2,261 | +36% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,755 | 2,181 | +24% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,795 | 2,232 | +24% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 2,085 | 3,220 | +54% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,698 | 2,072 | +22% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,857 | 2,666 | +44% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,690 | 2,099 | +24% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,715 | 2,308 | +35% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,739 | 2,100 | +21% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,825 | 2,810 | +54% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 8,006 | 10,257 | +28% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,781 | 2,296 | +29% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 21,809 | 45,931 | +111% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 35,104 | 47,547 | +35% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 21,898 | 44,192 | +102% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 18,343 | 44,734 | +144% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 42,218 | 52,386 | +24% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 53,263 | 59,517 | +12% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 42,252 | 50,071 | +19% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 41,877 | 52,229 | +25% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,633 | 1,923 | +18% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 620 | 530 | -15% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 7,192 | 8,090 | +12% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,120 | 990 | -12% | lower | Do not overlap |

</details>

<a id="e5-to-e6-ax"></a>

## E5 to E6.Ax

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e5-to-e6-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e5-to-e6-ax-overview.png)

![Geekbench workload changes](charts/migrations/e5-to-e6-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/e5-to-e6-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 7,030 | 8,724 | +24% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 8,831 | 11,632 | +32% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 8,616 | 10,995 | +28% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 7,667 | 9,900 | +29% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 8,927 | 11,544 | +29% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 5,864 | 7,717 | +32% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 7,528 | 9,655 | +28% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 10,617 | 13,391 | +26% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,787 | 2,134 | +19% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,859 | 2,378 | +28% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,792 | 2,327 | +30% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,798 | 2,501 | +39% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,814 | 2,330 | +28% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,660 | 1,981 | +19% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,666 | 2,287 | +37% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,755 | 2,185 | +25% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,795 | 2,273 | +27% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 2,085 | 3,313 | +59% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,698 | 2,094 | +23% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,857 | 2,745 | +48% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,690 | 2,093 | +24% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,715 | 2,371 | +38% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,739 | 2,107 | +21% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,825 | 2,899 | +59% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 8,006 | 10,330 | +29% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,781 | 2,359 | +32% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 21,809 | 48,798 | +124% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 35,104 | 51,934 | +48% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 21,898 | 47,007 | +115% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 18,343 | 48,646 | +165% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 42,218 | 52,729 | +25% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 53,263 | 60,419 | +13% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 42,252 | 52,068 | +23% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 41,877 | 52,472 | +25% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,633 | 1,927 | +18% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 620 | 530 | -15% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 7,192 | 8,131 | +13% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,120 | 990 | -12% | lower | Do not overlap |

</details>

<a id="e6-to-e6-ax"></a>

## E6 to E6.Ax

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start e6-to-e6-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/e6-to-e6-ax-overview.png)

![Geekbench workload changes](charts/migrations/e6-to-e6-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/e6-to-e6-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 8,540 | 8,724 | +2% | higher | Overlap |
| Multi-Core / Photo Library / score (score) | 11,600 | 11,632 | 0% | higher | Overlap |
| Multi-Core / Clang / score (score) | 10,832 | 10,995 | +2% | higher | Overlap |
| Multi-Core / Text Processing / score (score) | 9,757 | 9,900 | +1% | higher | Overlap |
| Multi-Core / Asset Compression / score (score) | 11,495 | 11,544 | 0% | higher | Overlap |
| Multi-Core / HDR / score (score) | 7,677 | 7,717 | +1% | higher | Overlap |
| Multi-Core / Photo Editor / score (score) | 9,510 | 9,655 | +2% | higher | Overlap |
| Multi-Core / Ray Tracer / score (score) | 13,186 | 13,391 | +2% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 2,131 | 2,134 | 0% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 2,210 | 2,378 | +8% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 2,280 | 2,327 | +2% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 2,457 | 2,501 | +2% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 2,292 | 2,330 | +2% | higher | Overlap |
| Single-Core / Clang / score (score) | 1,966 | 1,981 | +1% | higher | Overlap |
| Single-Core / Text Processing / score (score) | 2,261 | 2,287 | +1% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 2,181 | 2,185 | 0% | higher | Overlap |
| Single-Core / HDR / score (score) | 2,232 | 2,273 | +2% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 3,220 | 3,313 | +3% | higher | Overlap |
| Single-Core / Ray Tracer / score (score) | 2,072 | 2,094 | +1% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 2,666 | 2,745 | +3% | higher | Overlap |
| Single-Core / Game Physics / score (score) | 2,099 | 2,093 | 0% | higher | Overlap |
| Single-Core / Video Encoder / score (score) | 2,308 | 2,371 | +3% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 2,100 | 2,107 | 0% | higher | Overlap |
| Single-Core / Video Player / score (score) | 2,810 | 2,899 | +3% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 10,257 | 10,330 | +1% | higher | Overlap |
| Single-Core Overall Score (Score) | 2,296 | 2,359 | +3% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 45,931 | 48,798 | +6% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 47,547 | 51,934 | +9% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 44,192 | 47,007 | +6% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 44,734 | 48,646 | +9% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 52,386 | 52,729 | +1% | higher | Overlap |
| Copy - 8 threads (MB/s) | 59,517 | 60,419 | +2% | higher | Overlap |
| Scale - 8 threads (MB/s) | 50,071 | 52,068 | +4% | higher | Overlap |
| Triad - 8 threads (MB/s) | 52,229 | 52,472 | 0% | higher | Overlap |
| CPU throughput - 1 thread (events/s) | 1,923 | 1,927 | 0% | higher | Overlap |
| CPU p95 latency - 1 thread (us) | 530 | 530 | 0% | lower | Overlap |
| CPU throughput - 8 threads (events/s) | 8,090 | 8,131 | +1% | higher | Overlap |
| CPU p95 latency - 8 threads (us) | 990 | 990 | 0% | lower | Overlap |

</details>

