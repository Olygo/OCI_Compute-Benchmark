# Arm shape migration comparisons

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

[Client report](README.md) | [Detailed evidence](DETAILS.md)

Only forward upgrades in the listed generation/variant order are included: **A1 → A2 → A4 → A4.Ax**. All forward jumps are retained; reverse and same-shape routes are omitted. This order does not imply a performance improvement in every workload. These are comparisons of separately provisioned VMs, not measurements of an in-place migration.

Standard-to-Ax variant upgrades are included where present.

Percent change = (target / source − 1) × 100, calculated before rounding. Positive means a larger score/rate; negative latency change means lower latency. These ratios do not predict application speedup, cost savings or how many production VMs can be removed.

**Regional limitation:** A4 was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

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
| [A1 → A2](#a1-to-a2) | -20% | -21% | -77% | -77% | -65% | -51% | Same region |
| [A1 → A4](#a1-to-a4) | +7% | +6% | -72% | -72% | -55% | -31% | Cross-region sample |
| [A1 → A4.Ax](#a1-to-a4-ax) | +9% | +7% | -72% | -72% | -54% | -30% | Same region |
| [A2 → A4](#a2-to-a4) | +33% | +35% | +20% | +21% | +28% | +39% | Cross-region sample |
| [A2 → A4.Ax](#a2-to-a4-ax) | +35% | +36% | +20% | +21% | +30% | +42% | Same region |
| [A4 → A4.Ax](#a4-to-a4-ax) | +1% | +1% | 0% | 0% | +2% | +2% | Cross-region sample |

</details>

## Before an actual migration

- Identify the application bottleneck and match the relevant workload below; retain a production-like application test as the acceptance criterion.
- Check target image/OS compatibility, native binaries and libraries, licensing, target-region capacity and service limits. Same CPU architecture does not guarantee image or application compatibility.
- A1 uses 8 OCPU here; A2/A4/A4.Ax use 4 OCPU for the same 8-vCPU / 32-GB profile. Recalculate target OCPU and memory allocations. No price/performance comparison is included.
- Validate networking, storage, attached VNICs, latency and availability requirements separately; this CPU/memory campaign did not measure them.
- Prepare a backup, planned cutover and rollback. A supported in-place shape change may reboot the VM; a cross-region application move is a separate operation.

Oracle documents [shape-change prerequisites](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/resizinginstances.htm) and [image compatibility for flexible shapes](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computeshapes.htm). This report does not certify that a specific source image can be resized to every listed target.

<a id="a1-to-a2"></a>

## A1 to A2

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start a1-to-a2 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/a1-to-a2-overview.png)

![Geekbench workload changes](charts/migrations/a1-to-a2-geekbench.png)

![CPU and memory metric changes](charts/migrations/a1-to-a2-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,174 | 4,071 | -34% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,567 | 5,564 | -15% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 7,587 | 8,268 | +9% | higher | Overlap |
| Multi-Core / Text Processing / score (score) | 6,678 | 6,720 | +1% | higher | Overlap |
| Multi-Core / Asset Compression / score (score) | 8,451 | 6,958 | -18% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 5,604 | 3,435 | -39% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 4,716 | 3,768 | -20% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 8,636 | 5,533 | -36% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,241 | 1,096 | -12% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,317 | 700 | -47% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,055 | 1,089 | +3% | higher | Overlap |
| Single-Core / PDF Viewer / score (score) | 1,264 | 1,065 | -16% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 983 | 816 | -17% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,052 | 1,189 | +13% | higher | Overlap |
| Single-Core / Text Processing / score (score) | 986 | 1,030 | +4% | higher | Overlap |
| Single-Core / Asset Compression / score (score) | 1,080 | 896 | -17% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 912 | 552 | -39% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 608 | 471 | -23% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,055 | 762 | -28% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,057 | 861 | -19% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,026 | 603 | -41% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 870 | 890 | +2% | higher | Overlap |
| Single-Core / Audio Encoder / score (score) | 1,111 | 696 | -37% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 759 | 688 | -9% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,690 | 5,267 | -21% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,007 | 810 | -20% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 21,751 | 8,490 | -61% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 23,828 | 8,060 | -66% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 22,644 | 8,292 | -63% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 22,532 | 7,919 | -65% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 109,865 | 60,215 | -45% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 109,314 | 53,894 | -51% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 107,465 | 57,964 | -46% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 111,878 | 55,333 | -51% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,282 | 294 | -77% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 800 | 3,430 | +329% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 10,212 | 2,334 | -77% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 800 | 3,430 | +329% | lower | Do not overlap |

</details>

<a id="a1-to-a4"></a>

## A1 to A4

Cross-region observations; shape and region effects are confounded.

<!-- migration-charts:start a1-to-a4 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/a1-to-a4-overview.png)

![Geekbench workload changes](charts/migrations/a1-to-a4-geekbench.png)

![CPU and memory metric changes](charts/migrations/a1-to-a4-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,174 | 6,135 | -1% | higher | Overlap |
| Multi-Core / Photo Library / score (score) | 6,567 | 7,377 | +12% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 7,587 | 11,251 | +48% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 6,678 | 8,666 | +30% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 8,451 | 8,638 | +2% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 5,604 | 4,345 | -22% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 4,716 | 4,738 | 0% | higher | Overlap |
| Multi-Core / Ray Tracer / score (score) | 8,636 | 8,086 | -6% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,241 | 1,499 | +21% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,317 | 1,138 | -14% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,055 | 1,399 | +33% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,264 | 1,435 | +14% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 983 | 1,121 | +14% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,052 | 1,561 | +48% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 986 | 1,319 | +34% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,080 | 1,108 | +3% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 912 | 736 | -19% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 608 | 620 | +2% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,055 | 1,014 | -4% | higher | Overlap |
| Single-Core / Structure from Motion / score (score) | 1,057 | 1,110 | +5% | higher | Overlap |
| Single-Core / Game Physics / score (score) | 1,026 | 777 | -24% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 870 | 1,216 | +40% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,111 | 852 | -23% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 759 | 905 | +19% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,690 | 7,112 | +6% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,007 | 1,081 | +7% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 21,751 | 10,985 | -49% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 23,828 | 10,630 | -55% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 22,644 | 10,184 | -55% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 22,532 | 10,135 | -55% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 109,865 | 82,814 | -25% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 109,314 | 78,266 | -28% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 107,465 | 75,390 | -30% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 111,878 | 76,979 | -31% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,282 | 353 | -72% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 800 | 2,860 | +258% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 10,212 | 2,817 | -72% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 800 | 2,810 | +251% | lower | Do not overlap |

</details>

<a id="a1-to-a4-ax"></a>

## A1 to A4.Ax

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start a1-to-a4-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/a1-to-a4-ax-overview.png)

![Geekbench workload changes](charts/migrations/a1-to-a4-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/a1-to-a4-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,174 | 6,268 | +2% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,567 | 7,560 | +15% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 7,587 | 11,302 | +49% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 6,678 | 8,880 | +33% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 8,451 | 8,651 | +2% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 5,604 | 4,368 | -22% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 4,716 | 4,786 | +1% | higher | Overlap |
| Multi-Core / Ray Tracer / score (score) | 8,636 | 8,195 | -5% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,241 | 1,510 | +22% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,317 | 1,199 | -9% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,055 | 1,419 | +35% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,264 | 1,449 | +15% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 983 | 1,128 | +15% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,052 | 1,585 | +51% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 986 | 1,324 | +34% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,080 | 1,105 | +2% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 912 | 751 | -18% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 608 | 632 | +4% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,055 | 1,043 | -1% | higher | Overlap |
| Single-Core / Structure from Motion / score (score) | 1,057 | 1,137 | +8% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,026 | 794 | -23% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 870 | 1,241 | +43% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,111 | 853 | -23% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 759 | 921 | +21% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,690 | 7,162 | +7% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,007 | 1,095 | +9% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 21,751 | 11,176 | -49% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 23,828 | 10,820 | -55% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 22,644 | 10,299 | -55% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 22,532 | 10,310 | -54% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 109,865 | 83,918 | -24% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 109,314 | 78,496 | -28% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 107,465 | 75,934 | -29% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 111,878 | 78,383 | -30% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,282 | 353 | -72% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 800 | 2,835 | +254% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 10,212 | 2,817 | -72% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 800 | 2,810 | +251% | lower | Do not overlap |

</details>

<a id="a2-to-a4"></a>

## A2 to A4

Cross-region observations; shape and region effects are confounded.

<!-- migration-charts:start a2-to-a4 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/a2-to-a4-overview.png)

![Geekbench workload changes](charts/migrations/a2-to-a4-geekbench.png)

![CPU and memory metric changes](charts/migrations/a2-to-a4-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 4,071 | 6,135 | +51% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 5,564 | 7,377 | +33% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 8,268 | 11,251 | +36% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 6,720 | 8,666 | +29% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 6,958 | 8,638 | +24% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 3,435 | 4,345 | +26% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 3,768 | 4,738 | +26% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 5,533 | 8,086 | +46% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,096 | 1,499 | +37% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 700 | 1,138 | +63% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,089 | 1,399 | +28% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,065 | 1,435 | +35% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 816 | 1,121 | +37% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,189 | 1,561 | +31% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,030 | 1,319 | +28% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 896 | 1,108 | +24% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 552 | 736 | +33% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 471 | 620 | +32% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 762 | 1,014 | +33% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 861 | 1,110 | +29% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 603 | 777 | +29% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 890 | 1,216 | +37% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 696 | 852 | +22% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 688 | 905 | +32% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,267 | 7,112 | +35% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 810 | 1,081 | +33% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 8,490 | 10,985 | +29% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 8,060 | 10,630 | +32% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 8,292 | 10,184 | +23% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 7,919 | 10,135 | +28% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 60,215 | 82,814 | +38% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 53,894 | 78,266 | +45% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 57,964 | 75,390 | +30% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 55,333 | 76,979 | +39% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 294 | 353 | +20% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 3,430 | 2,860 | -17% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 2,334 | 2,817 | +21% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 3,430 | 2,810 | -18% | lower | Do not overlap |

</details>

<a id="a2-to-a4-ax"></a>

## A2 to A4.Ax

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start a2-to-a4-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/a2-to-a4-ax-overview.png)

![Geekbench workload changes](charts/migrations/a2-to-a4-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/a2-to-a4-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 4,071 | 6,268 | +54% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 5,564 | 7,560 | +36% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 8,268 | 11,302 | +37% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 6,720 | 8,880 | +32% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 6,958 | 8,651 | +24% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 3,435 | 4,368 | +27% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 3,768 | 4,786 | +27% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 5,533 | 8,195 | +48% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,096 | 1,510 | +38% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 700 | 1,199 | +71% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,089 | 1,419 | +30% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,065 | 1,449 | +36% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 816 | 1,128 | +38% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,189 | 1,585 | +33% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,030 | 1,324 | +29% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 896 | 1,105 | +23% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 552 | 751 | +36% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 471 | 632 | +34% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 762 | 1,043 | +37% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 861 | 1,137 | +32% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 603 | 794 | +32% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 890 | 1,241 | +40% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 696 | 853 | +22% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 688 | 921 | +34% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,267 | 7,162 | +36% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 810 | 1,095 | +35% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 8,490 | 11,176 | +32% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 8,060 | 10,820 | +34% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 8,292 | 10,299 | +24% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 7,919 | 10,310 | +30% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 60,215 | 83,918 | +39% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 53,894 | 78,496 | +46% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 57,964 | 75,934 | +31% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 55,333 | 78,383 | +42% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 294 | 353 | +20% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 3,430 | 2,835 | -17% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 2,334 | 2,817 | +21% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 3,430 | 2,810 | -18% | lower | Do not overlap |

</details>

<a id="a4-to-a4-ax"></a>

## A4 to A4.Ax

Cross-region observations; shape and region effects are confounded.

<!-- migration-charts:start a4-to-a4-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/a4-to-a4-ax-overview.png)

![Geekbench workload changes](charts/migrations/a4-to-a4-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/a4-to-a4-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 6,135 | 6,268 | +2% | higher | Overlap |
| Multi-Core / Photo Library / score (score) | 7,377 | 7,560 | +2% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 11,251 | 11,302 | 0% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 8,666 | 8,880 | +2% | higher | Overlap |
| Multi-Core / Asset Compression / score (score) | 8,638 | 8,651 | 0% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,345 | 4,368 | +1% | higher | Overlap |
| Multi-Core / Photo Editor / score (score) | 4,738 | 4,786 | +1% | higher | Overlap |
| Multi-Core / Ray Tracer / score (score) | 8,086 | 8,195 | +1% | higher | Overlap |
| Single-Core / File Compression / score (score) | 1,499 | 1,510 | +1% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,138 | 1,199 | +5% | higher | Do not overlap |
| Single-Core / HTML5 Browser / score (score) | 1,399 | 1,419 | +1% | higher | Overlap |
| Single-Core / PDF Viewer / score (score) | 1,435 | 1,449 | +1% | higher | Overlap |
| Single-Core / Photo Library / score (score) | 1,121 | 1,128 | +1% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,561 | 1,585 | +2% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,319 | 1,324 | 0% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,108 | 1,105 | 0% | higher | Overlap |
| Single-Core / HDR / score (score) | 736 | 751 | +2% | higher | Overlap |
| Single-Core / Photo Editor / score (score) | 620 | 632 | +2% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,014 | 1,043 | +3% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,110 | 1,137 | +2% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 777 | 794 | +2% | higher | Overlap |
| Single-Core / Video Encoder / score (score) | 1,216 | 1,241 | +2% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 852 | 853 | 0% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 905 | 921 | +2% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 7,112 | 7,162 | +1% | higher | Overlap |
| Single-Core Overall Score (Score) | 1,081 | 1,095 | +1% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 10,985 | 11,176 | +2% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 10,630 | 10,820 | +2% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 10,184 | 10,299 | +1% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 10,135 | 10,310 | +2% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 82,814 | 83,918 | +1% | higher | Overlap |
| Copy - 8 threads (MB/s) | 78,266 | 78,496 | 0% | higher | Overlap |
| Scale - 8 threads (MB/s) | 75,390 | 75,934 | +1% | higher | Overlap |
| Triad - 8 threads (MB/s) | 76,979 | 78,383 | +2% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 353 | 353 | 0% | higher | Overlap |
| CPU p95 latency - 1 thread (us) | 2,860 | 2,835 | -1% | lower | Overlap |
| CPU throughput - 8 threads (events/s) | 2,817 | 2,817 | 0% | higher | Overlap |
| CPU p95 latency - 8 threads (us) | 2,810 | 2,810 | 0% | lower | Overlap |

</details>

