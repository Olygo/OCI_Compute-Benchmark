# Intel shape migration comparisons

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

[Client report](README.md) | [Detailed evidence](DETAILS.md)

Only forward upgrades in the listed generation/variant order are included: **Std3 → Opt3 → Std4.Ax**. All forward jumps are retained; reverse and same-shape routes are omitted. This order does not imply a performance improvement in every workload. These are comparisons of separately provisioned VMs, not measurements of an in-place migration.

Standard3 to Optimized3 is a Standard-to-Optimized variant transition, not a claim of a newer CPU generation. Both can also be compared with Standard4.Ax.

Percent change = (target / source − 1) × 100, calculated before rounding. Positive means a larger score/rate; negative latency change means lower latency. These ratios do not predict application speedup, cost savings or how many production VMs can be removed.

**Regional limitation:** Std4.Ax was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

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
| [Std3 → Opt3](#std3-to-opt3) | +7% | +8% | +9% | +9% | 0% | 0% | Same region |
| [Std3 → Std4.Ax](#std3-to-std4-ax) | +13% | +26% | +4% | +1% | +5% | -8% | Cross-region sample |
| [Opt3 → Std4.Ax](#opt3-to-std4-ax) | +6% | +16% | -5% | -8% | +5% | -9% | Cross-region sample |

</details>

## Before an actual migration

- Identify the application bottleneck and match the relevant workload below; retain a production-like application test as the acceptance criterion.
- Check target image/OS compatibility, native binaries and libraries, licensing, target-region capacity and service limits. Same CPU architecture does not guarantee image or application compatibility.
- All targets in this family use 4 OCPU / 8 vCPU / 32 GB. Recalculate target OCPU and memory allocations for your application. No price/performance comparison is included.
- Validate networking, storage, attached VNICs, latency and availability requirements separately; this CPU/memory campaign did not measure them.
- Prepare a backup, planned cutover and rollback. A supported in-place shape change may reboot the VM; a cross-region application move is a separate operation.

Oracle documents [shape-change prerequisites](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/resizinginstances.htm) and [image compatibility for flexible shapes](https://docs.oracle.com/en-us/iaas/Content/Compute/References/computeshapes.htm). This report does not certify that a specific source image can be resized to every listed target.

<a id="std3-to-opt3"></a>

## Std3 to Opt3

Both samples were measured in Frankfurt; per-VM placement remains relevant.

<!-- migration-charts:start std3-to-opt3 -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/std3-to-opt3-overview.png)

![Geekbench workload changes](charts/migrations/std3-to-opt3-geekbench.png)

![CPU and memory metric changes](charts/migrations/std3-to-opt3-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,383 | 5,802 | +8% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,264 | 6,847 | +9% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 6,494 | 7,020 | +8% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 4,969 | 5,407 | +9% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 5,278 | 5,784 | +10% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,092 | 4,392 | +7% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 6,705 | 6,949 | +4% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 7,782 | 8,439 | +8% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,456 | 1,580 | +9% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,576 | 1,693 | +7% | higher | Overlap |
| Single-Core / HTML5 Browser / score (score) | 1,391 | 1,508 | +8% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,581 | 1,707 | +8% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,359 | 1,482 | +9% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,330 | 1,448 | +9% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,375 | 1,504 | +9% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,038 | 1,137 | +10% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,231 | 1,307 | +6% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,546 | 1,592 | +3% | higher | Overlap |
| Single-Core / Ray Tracer / score (score) | 1,407 | 1,508 | +7% | higher | Overlap |
| Single-Core / Structure from Motion / score (score) | 1,691 | 1,758 | +4% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,261 | 1,345 | +7% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,346 | 1,427 | +6% | higher | Overlap |
| Single-Core / Audio Encoder / score (score) | 1,268 | 1,330 | +5% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,526 | 1,608 | +5% | higher | Overlap |
| Multi-Core Overall Score (Score) | 5,757 | 6,238 | +8% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,389 | 1,485 | +7% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 16,111 | 16,104 | 0% | higher | Overlap |
| Copy - 1 thread (MB/s) | 28,535 | 27,927 | -2% | higher | Overlap |
| Scale - 1 thread (MB/s) | 15,034 | 15,030 | 0% | higher | Overlap |
| Triad - 1 thread (MB/s) | 16,178 | 16,170 | 0% | higher | Overlap |
| Add - 8 threads (MB/s) | 61,743 | 62,131 | +1% | higher | Overlap |
| Copy - 8 threads (MB/s) | 94,127 | 95,024 | +1% | higher | Overlap |
| Scale - 8 threads (MB/s) | 55,347 | 54,782 | -1% | higher | Overlap |
| Triad - 8 threads (MB/s) | 62,062 | 62,241 | 0% | higher | Overlap |
| CPU throughput - 1 thread (events/s) | 1,075 | 1,175 | +9% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 940 | 860 | -9% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 4,480 | 4,893 | +9% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,790 | 1,640 | -8% | lower | Do not overlap |

</details>

<a id="std3-to-std4-ax"></a>

## Std3 to Std4.Ax

Cross-region observations; shape and region effects are confounded.

<!-- migration-charts:start std3-to-std4-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/std3-to-std4-ax-overview.png)

![Geekbench workload changes](charts/migrations/std3-to-std4-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/std3-to-std4-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,383 | 5,818 | +8% | higher | Do not overlap |
| Multi-Core / Photo Library / score (score) | 6,264 | 7,583 | +21% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 6,494 | 7,852 | +21% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 4,969 | 7,408 | +49% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 5,278 | 8,812 | +67% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,092 | 4,543 | +11% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 6,705 | 7,795 | +16% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 7,782 | 9,224 | +19% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,456 | 1,582 | +9% | higher | Do not overlap |
| Single-Core / Navigation / score (score) | 1,576 | 1,562 | -1% | higher | Overlap |
| Single-Core / HTML5 Browser / score (score) | 1,391 | 1,614 | +16% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,581 | 1,709 | +8% | higher | Do not overlap |
| Single-Core / Photo Library / score (score) | 1,359 | 1,593 | +17% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,330 | 1,529 | +15% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,375 | 1,640 | +19% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,038 | 1,761 | +70% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,231 | 1,301 | +6% | higher | Do not overlap |
| Single-Core / Photo Editor / score (score) | 1,546 | 1,830 | +18% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,407 | 1,455 | +3% | higher | Do not overlap |
| Single-Core / Structure from Motion / score (score) | 1,691 | 1,728 | +2% | higher | Do not overlap |
| Single-Core / Game Physics / score (score) | 1,261 | 1,441 | +14% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,346 | 1,591 | +18% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,268 | 1,299 | +2% | higher | Do not overlap |
| Single-Core / Video Player / score (score) | 1,526 | 1,663 | +9% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 5,757 | 7,244 | +26% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,389 | 1,573 | +13% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 16,111 | 17,537 | +9% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 28,535 | 26,173 | -8% | higher | Do not overlap |
| Scale - 1 thread (MB/s) | 15,034 | 17,956 | +19% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 16,178 | 17,007 | +5% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 61,743 | 57,118 | -7% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 94,127 | 88,675 | -6% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 55,347 | 56,730 | +2% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 62,062 | 56,838 | -8% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,075 | 1,115 | +4% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 940 | 920 | -2% | lower | Overlap |
| CPU throughput - 8 threads (events/s) | 4,480 | 4,525 | +1% | higher | Overlap |
| CPU p95 latency - 8 threads (us) | 1,790 | 1,820 | +2% | lower | Overlap |

</details>

<a id="opt3-to-std4-ax"></a>

## Opt3 to Std4.Ax

Cross-region observations; shape and region effects are confounded.

<!-- migration-charts:start opt3-to-std4-ax -->

**Observed metric changes: target versus source.** Green marks a favorable change; red marks an unfavorable change. A latency decrease is favorable.

![Headline metric changes](charts/migrations/opt3-to-std4-ax-overview.png)

![Geekbench workload changes](charts/migrations/opt3-to-std4-ax-geekbench.png)

![CPU and memory metric changes](charts/migrations/opt3-to-std4-ax-cpu-memory.png)

<!-- migration-charts:end -->

<details><summary>Show all 38 workload changes</summary>

| Metric / display unit | Source | Target | Change | Preferred | VM-median ranges |
| :--- | ---: | ---: | ---: | :--- | :--- |
| Multi-Core / File Compression / score (score) | 5,802 | 5,818 | 0% | higher | Overlap |
| Multi-Core / Photo Library / score (score) | 6,847 | 7,583 | +11% | higher | Do not overlap |
| Multi-Core / Clang / score (score) | 7,020 | 7,852 | +12% | higher | Do not overlap |
| Multi-Core / Text Processing / score (score) | 5,407 | 7,408 | +37% | higher | Do not overlap |
| Multi-Core / Asset Compression / score (score) | 5,784 | 8,812 | +52% | higher | Do not overlap |
| Multi-Core / HDR / score (score) | 4,392 | 4,543 | +3% | higher | Do not overlap |
| Multi-Core / Photo Editor / score (score) | 6,949 | 7,795 | +12% | higher | Do not overlap |
| Multi-Core / Ray Tracer / score (score) | 8,439 | 9,224 | +9% | higher | Do not overlap |
| Single-Core / File Compression / score (score) | 1,580 | 1,582 | 0% | higher | Overlap |
| Single-Core / Navigation / score (score) | 1,693 | 1,562 | -8% | higher | Overlap |
| Single-Core / HTML5 Browser / score (score) | 1,508 | 1,614 | +7% | higher | Do not overlap |
| Single-Core / PDF Viewer / score (score) | 1,707 | 1,709 | 0% | higher | Overlap |
| Single-Core / Photo Library / score (score) | 1,482 | 1,593 | +8% | higher | Do not overlap |
| Single-Core / Clang / score (score) | 1,448 | 1,529 | +6% | higher | Do not overlap |
| Single-Core / Text Processing / score (score) | 1,504 | 1,640 | +9% | higher | Do not overlap |
| Single-Core / Asset Compression / score (score) | 1,137 | 1,761 | +55% | higher | Do not overlap |
| Single-Core / HDR / score (score) | 1,307 | 1,301 | 0% | higher | Overlap |
| Single-Core / Photo Editor / score (score) | 1,592 | 1,830 | +15% | higher | Do not overlap |
| Single-Core / Ray Tracer / score (score) | 1,508 | 1,455 | -4% | higher | Overlap |
| Single-Core / Structure from Motion / score (score) | 1,758 | 1,728 | -2% | higher | Overlap |
| Single-Core / Game Physics / score (score) | 1,345 | 1,441 | +7% | higher | Do not overlap |
| Single-Core / Video Encoder / score (score) | 1,427 | 1,591 | +11% | higher | Do not overlap |
| Single-Core / Audio Encoder / score (score) | 1,330 | 1,299 | -2% | higher | Overlap |
| Single-Core / Video Player / score (score) | 1,608 | 1,663 | +3% | higher | Do not overlap |
| Multi-Core Overall Score (Score) | 6,238 | 7,244 | +16% | higher | Do not overlap |
| Single-Core Overall Score (Score) | 1,485 | 1,573 | +6% | higher | Do not overlap |
| Add - 1 thread (MB/s) | 16,104 | 17,537 | +9% | higher | Do not overlap |
| Copy - 1 thread (MB/s) | 27,927 | 26,173 | -6% | higher | Overlap |
| Scale - 1 thread (MB/s) | 15,030 | 17,956 | +19% | higher | Do not overlap |
| Triad - 1 thread (MB/s) | 16,170 | 17,007 | +5% | higher | Do not overlap |
| Add - 8 threads (MB/s) | 62,131 | 57,118 | -8% | higher | Do not overlap |
| Copy - 8 threads (MB/s) | 95,024 | 88,675 | -7% | higher | Do not overlap |
| Scale - 8 threads (MB/s) | 54,782 | 56,730 | +4% | higher | Do not overlap |
| Triad - 8 threads (MB/s) | 62,241 | 56,838 | -9% | higher | Do not overlap |
| CPU throughput - 1 thread (events/s) | 1,175 | 1,115 | -5% | higher | Do not overlap |
| CPU p95 latency - 1 thread (us) | 860 | 920 | +7% | lower | Do not overlap |
| CPU throughput - 8 threads (events/s) | 4,893 | 4,525 | -8% | higher | Do not overlap |
| CPU p95 latency - 8 threads (us) | 1,640 | 1,820 | +11% | lower | Do not overlap |

</details>

