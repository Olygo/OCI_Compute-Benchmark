# Arm detailed results

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

[Single-Core overall](README.md#single-core-overall) | [Multi-Core overall](README.md#multi-core-overall) | [Client report](README.md) | [Migration guide](MIGRATION.md)

## Methodology

2 measured runs per VM, no excluded whole-suite warmup. Shape values are the median of three VM medians.

Two measured suite passes (iterations 0 and 1), with passive settling/cooldown and no excluded whole-suite warmup. Internal tool timing loops remain part of the tool protocol. With two runs, the per-VM median is their arithmetic mean. Repeated runs are not independent VMs; the independent sample size is three VMs per shape.

Charts below show the shape aggregate, three VM-median points and their min/max range. This range is not a confidence interval. Precise tables include both runs so large run differences remain visible. Missing metrics stay N/A. A checksum/collection validation confirms evidence integrity, not the statistical stability of a performance difference.

**Regional limitation:** A4 was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

sysbench searches primes up to 20,000 for 60 seconds at 1/8 threads. STREAM uses three 1-GiB double arrays, 20 internal timings, native compilation and 1/8 threads; its first internal timing is excluded by STREAM. Geekbench 7.1.0 has 16 Single-Core and 8 Multi-Core workload scores. Raw guest configuration, tool/source hashes, identity and imported Browser pages were revalidated offline for this release.

The Arm Browser exposes workload scores and rounded rates, but not the native internal runtimes. Native x86 exports retain those additional diagnostics. The benchmark cgroup memory limit was 28 GiB; original collection checks reject memory-limit events. No fio, Redis, network or storage measurements are included.

## Placements

| Shape | VM | Region | AD | FD |
| :--- | :--- | :--- | :--- | :--- |
| A1 | a1-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| A1 | a1-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| A1 | a1-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| A2 | a2-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| A2 | a2-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| A2 | a2-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-2 | FAULT-DOMAIN-2 |
| A4 | a4-01 | us-ashburn-1 | fyxu:US-ASHBURN-AD-1 | FAULT-DOMAIN-1 |
| A4 | a4-02 | us-ashburn-1 | fyxu:US-ASHBURN-AD-1 | FAULT-DOMAIN-2 |
| A4 | a4-03 | us-ashburn-1 | fyxu:US-ASHBURN-AD-1 | FAULT-DOMAIN-3 |
| A4.Ax | a4-ax-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-3 | FAULT-DOMAIN-1 |
| A4.Ax | a4-ax-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-3 | FAULT-DOMAIN-2 |
| A4.Ax | a4-ax-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-3 | FAULT-DOMAIN-1 |

## Observed environment limitations

- Guest cache capacity unavailable; four-times-LLC condition unverified. STREAM uses at least 1 GiB per array.

## All available metrics

## Single-Core Overall Score

Geekbench Single-Core combines its single-thread workload scores. Use it as a broad CPU responsiveness proxy; higher is better.

![Single-Core Overall Score — VM variation](charts/details/single_core_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,006.5 | 985.5 | 1,014.5 | 3 |
| A2 | 810 | 690 | 848 | 3 |
| A4 | 1,081 | 1,037.5 | 1,084 | 3 |
| A4.Ax | 1,094.5 | 1,091 | 1,099 | 3 |

Unit: Score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,014 | 1,015 | 1,014.5 |
| A1 / a1-02 | 1,012 | 1,001 | 1,006.5 |
| A1 / a1-03 | 987 | 984 | 985.5 |
| A2 / a2-01 | 691 | 689 | 690 |
| A2 / a2-02 | 849 | 847 | 848 |
| A2 / a2-03 | 834 | 786 | 810 |
| A4 / a4-01 | 1,085 | 1,077 | 1,081 |
| A4 / a4-02 | 1,045 | 1,030 | 1,037.5 |
| A4 / a4-03 | 1,084 | 1,084 | 1,084 |
| A4.Ax / a4-ax-01 | 1,095 | 1,094 | 1,094.5 |
| A4.Ax / a4-ax-02 | 1,102 | 1,096 | 1,099 |
| A4.Ax / a4-ax-03 | 1,087 | 1,095 | 1,091 |

</details>

## Multi-Core Overall Score

Geekbench Multi-Core combines the parallel workloads across the exposed CPUs. It is a parallel-compute proxy, not a promise of application scaling; higher is better.

![Multi-Core Overall Score — VM variation](charts/details/multi_core_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 6,689.5 | 6,570 | 6,742 | 3 |
| A2 | 5,267 | 4,611.5 | 5,567.5 | 3 |
| A4 | 7,111.5 | 6,874 | 7,152 | 3 |
| A4.Ax | 7,161.5 | 7,122.5 | 7,230 | 3 |

Unit: Score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 6,713 | 6,666 | 6,689.5 |
| A1 / a1-02 | 6,760 | 6,724 | 6,742 |
| A1 / a1-03 | 6,570 | 6,570 | 6,570 |
| A2 / a2-01 | 4,601 | 4,622 | 4,611.5 |
| A2 / a2-02 | 5,554 | 5,581 | 5,567.5 |
| A2 / a2-03 | 5,529 | 5,005 | 5,267 |
| A4 / a4-01 | 7,095 | 7,128 | 7,111.5 |
| A4 / a4-02 | 6,901 | 6,847 | 6,874 |
| A4 / a4-03 | 7,170 | 7,134 | 7,152 |
| A4.Ax / a4-ax-01 | 7,181 | 7,142 | 7,161.5 |
| A4.Ax / a4-ax-02 | 7,268 | 7,192 | 7,230 |
| A4.Ax / a4-ax-03 | 6,985 | 7,260 | 7,122.5 |

</details>

## CPU throughput - 1 thread

sysbench searches for prime numbers up to 20,000 with 1 worker(s) for 60 seconds. Events/s measures synthetic integer-arithmetic throughput; higher is better.

![CPU throughput - 1 thread — VM variation](charts/details/sysbench_1t_events_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,282.15 | 1,281.76 | 1,284.69 | 3 |
| A2 | 293.92999999999995 | 293.305 | 293.96500000000003 | 3 |
| A4 | 353.48 | 353.27 | 353.54499999999996 | 3 |
| A4.Ax | 353.48 | 353.47 | 353.505 | 3 |

Unit: events/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,281.81 | 1,282.49 | 1,282.15 |
| A1 / a1-02 | 1,280.98 | 1,282.54 | 1,281.76 |
| A1 / a1-03 | 1,285.28 | 1,284.1 | 1,284.69 |
| A2 / a2-01 | 293.29 | 293.32 | 293.305 |
| A2 / a2-02 | 293.97 | 293.96 | 293.96500000000003 |
| A2 / a2-03 | 293.9 | 293.96 | 293.92999999999995 |
| A4 / a4-01 | 353.55 | 353.41 | 353.48 |
| A4 / a4-02 | 353.28 | 353.26 | 353.27 |
| A4 / a4-03 | 353.58 | 353.51 | 353.54499999999996 |
| A4.Ax / a4-ax-01 | 353.48 | 353.53 | 353.505 |
| A4.Ax / a4-ax-02 | 353.47 | 353.49 | 353.48 |
| A4.Ax / a4-ax-03 | 353.48 | 353.46 | 353.47 |

</details>

## CPU p95 latency - 1 thread

sysbench searches for prime numbers up to 20,000 with 1 worker(s) for 60 seconds. p95 is an event-latency percentile; lower is better. It is not application or network latency. Milliseconds are displayed as microseconds.

![CPU p95 latency - 1 thread — VM variation](charts/details/sysbench_1t_p95_ms.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 800 | 780 | 800 | 3 |
| A2 | 3,430 | 3,430 | 3,430 | 3 |
| A4 | 2,860 | 2,835 | 2,860 | 3 |
| A4.Ax | 2,835 | 2,835 | 2,860 | 3 |

Unit: us. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 800 | 800 | 800 |
| A1 / a1-02 | 800 | 800 | 800 |
| A1 / a1-03 | 780 | 780 | 780 |
| A2 / a2-01 | 3,430 | 3,430 | 3,430 |
| A2 / a2-02 | 3,430 | 3,430 | 3,430 |
| A2 / a2-03 | 3,430 | 3,430 | 3,430 |
| A4 / a4-01 | 2,860 | 2,860 | 2,860 |
| A4 / a4-02 | 2,860 | 2,860 | 2,860 |
| A4 / a4-03 | 2,810 | 2,860 | 2,835 |
| A4.Ax / a4-ax-01 | 2,860 | 2,810 | 2,835 |
| A4.Ax / a4-ax-02 | 2,810 | 2,860 | 2,835 |
| A4.Ax / a4-ax-03 | 2,860 | 2,860 | 2,860 |

</details>

## Copy - 1 thread

STREAM Copy (c = a) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Copy - 1 thread — VM variation](charts/details/stream_1t_copy_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 23,828.25 | 22,234.8 | 25,335.85 | 3 |
| A2 | 8,059.6 | 6,230.55 | 8,152.049999999999 | 3 |
| A4 | 10,629.7 | 10,475.5 | 10,756.7 | 3 |
| A4.Ax | 10,819.95 | 10,812.7 | 10,896.6 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 25,272.5 | 25,399.2 | 25,335.85 |
| A1 / a1-02 | 23,810.4 | 23,846.1 | 23,828.25 |
| A1 / a1-03 | 22,421.5 | 22,048.1 | 22,234.8 |
| A2 / a2-01 | 6,140.8 | 6,320.3 | 6,230.55 |
| A2 / a2-02 | 8,129.7 | 8,174.4 | 8,152.049999999999 |
| A2 / a2-03 | 8,084.5 | 8,034.7 | 8,059.6 |
| A4 / a4-01 | 10,771 | 10,742.4 | 10,756.7 |
| A4 / a4-02 | 10,479.9 | 10,471.1 | 10,475.5 |
| A4 / a4-03 | 10,633.2 | 10,626.2 | 10,629.7 |
| A4.Ax / a4-ax-01 | 10,798.4 | 10,841.5 | 10,819.95 |
| A4.Ax / a4-ax-02 | 10,893.1 | 10,900.1 | 10,896.6 |
| A4.Ax / a4-ax-03 | 10,788.4 | 10,837 | 10,812.7 |

</details>

## Scale - 1 thread

STREAM Scale (b = scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Scale - 1 thread — VM variation](charts/details/stream_1t_scale_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 22,644.25 | 21,118.25 | 24,290 | 3 |
| A2 | 8,291.599999999999 | 6,661 | 8,328.099999999999 | 3 |
| A4 | 10,184.45 | 10,043.75 | 10,214.900000000001 | 3 |
| A4.Ax | 10,299.4 | 10,291.3 | 10,317.65 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 24,082.3 | 24,497.7 | 24,290 |
| A1 / a1-02 | 22,532.5 | 22,756 | 22,644.25 |
| A1 / a1-03 | 21,210.8 | 21,025.7 | 21,118.25 |
| A2 / a2-01 | 6,599.8 | 6,722.2 | 6,661 |
| A2 / a2-02 | 8,318.4 | 8,337.8 | 8,328.099999999999 |
| A2 / a2-03 | 8,230.9 | 8,352.3 | 8,291.599999999999 |
| A4 / a4-01 | 10,177.1 | 10,191.8 | 10,184.45 |
| A4 / a4-02 | 10,088.6 | 9,998.9 | 10,043.75 |
| A4 / a4-03 | 10,220.6 | 10,209.2 | 10,214.900000000001 |
| A4.Ax / a4-ax-01 | 10,287.1 | 10,295.5 | 10,291.3 |
| A4.Ax / a4-ax-02 | 10,318.9 | 10,316.4 | 10,317.65 |
| A4.Ax / a4-ax-03 | 10,314.3 | 10,284.5 | 10,299.4 |

</details>

## Add - 1 thread

STREAM Add (c = a + b) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Add - 1 thread — VM variation](charts/details/stream_1t_add_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 21,751 | 20,133.35 | 22,521.9 | 3 |
| A2 | 8,489.55 | 6,307.5 | 8,600.650000000001 | 3 |
| A4 | 10,985.4 | 10,854.65 | 11,071.6 | 3 |
| A4.Ax | 11,175.85 | 11,124.3 | 11,190.349999999999 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 22,584.7 | 22,459.1 | 22,521.9 |
| A1 / a1-02 | 21,808.8 | 21,693.2 | 21,751 |
| A1 / a1-03 | 20,118.8 | 20,147.9 | 20,133.35 |
| A2 / a2-01 | 6,117.9 | 6,497.1 | 6,307.5 |
| A2 / a2-02 | 8,500.7 | 8,700.6 | 8,600.650000000001 |
| A2 / a2-03 | 8,476.9 | 8,502.2 | 8,489.55 |
| A4 / a4-01 | 11,006.9 | 10,963.9 | 10,985.4 |
| A4 / a4-02 | 10,860.4 | 10,848.9 | 10,854.65 |
| A4 / a4-03 | 11,112.7 | 11,030.5 | 11,071.6 |
| A4.Ax / a4-ax-01 | 11,170.3 | 11,210.4 | 11,190.349999999999 |
| A4.Ax / a4-ax-02 | 11,177 | 11,174.7 | 11,175.85 |
| A4.Ax / a4-ax-03 | 11,093.4 | 11,155.2 | 11,124.3 |

</details>

## Triad - 1 thread

STREAM Triad (a = b + scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Triad - 1 thread — VM variation](charts/details/stream_1t_triad_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 22,531.9 | 21,187.35 | 23,775.449999999997 | 3 |
| A2 | 7,918.700000000001 | 6,088.25 | 7,974.75 | 3 |
| A4 | 10,134.8 | 10,033.8 | 10,190.400000000001 | 3 |
| A4.Ax | 10,309.55 | 10,294.4 | 10,322.9 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 24,157.3 | 23,393.6 | 23,775.449999999997 |
| A1 / a1-02 | 22,568.7 | 22,495.1 | 22,531.9 |
| A1 / a1-03 | 21,377.2 | 20,997.5 | 21,187.35 |
| A2 / a2-01 | 6,006.6 | 6,169.9 | 6,088.25 |
| A2 / a2-02 | 7,941.3 | 8,008.2 | 7,974.75 |
| A2 / a2-03 | 7,879.1 | 7,958.3 | 7,918.700000000001 |
| A4 / a4-01 | 10,145.2 | 10,124.4 | 10,134.8 |
| A4 / a4-02 | 10,076.3 | 9,991.3 | 10,033.8 |
| A4 / a4-03 | 10,209.6 | 10,171.2 | 10,190.400000000001 |
| A4.Ax / a4-ax-01 | 10,312.5 | 10,333.3 | 10,322.9 |
| A4.Ax / a4-ax-02 | 10,324 | 10,295.1 | 10,309.55 |
| A4.Ax / a4-ax-03 | 10,274.3 | 10,314.5 | 10,294.4 |

</details>

## CPU throughput - 8 threads

sysbench searches for prime numbers up to 20,000 with 8 worker(s) for 60 seconds. Events/s measures synthetic integer-arithmetic throughput; higher is better.

![CPU throughput - 8 threads — VM variation](charts/details/sysbench_8t_events_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 10,212.154999999999 | 10,208.86 | 10,219.814999999999 | 3 |
| A2 | 2,334.3900000000003 | 2,327.02 | 2,337.96 | 3 |
| A4 | 2,816.8 | 2,812.035 | 2,817.365 | 3 |
| A4.Ax | 2,817.08 | 2,816.315 | 2,818.46 | 3 |

Unit: events/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 10,209.5 | 10,214.81 | 10,212.154999999999 |
| A1 / a1-02 | 10,216.46 | 10,201.26 | 10,208.86 |
| A1 / a1-03 | 10,220.81 | 10,218.82 | 10,219.814999999999 |
| A2 / a2-01 | 2,326.85 | 2,327.19 | 2,327.02 |
| A2 / a2-02 | 2,336.02 | 2,332.76 | 2,334.3900000000003 |
| A2 / a2-03 | 2,338.81 | 2,337.11 | 2,337.96 |
| A4 / a4-01 | 2,818.8 | 2,815.93 | 2,817.365 |
| A4 / a4-02 | 2,815.33 | 2,808.74 | 2,812.035 |
| A4 / a4-03 | 2,817.63 | 2,815.97 | 2,816.8 |
| A4.Ax / a4-ax-01 | 2,817.18 | 2,816.98 | 2,817.08 |
| A4.Ax / a4-ax-02 | 2,818.8 | 2,818.12 | 2,818.46 |
| A4.Ax / a4-ax-03 | 2,817.88 | 2,814.75 | 2,816.315 |

</details>

## CPU p95 latency - 8 threads

sysbench searches for prime numbers up to 20,000 with 8 worker(s) for 60 seconds. p95 is an event-latency percentile; lower is better. It is not application or network latency. Milliseconds are displayed as microseconds.

![CPU p95 latency - 8 threads — VM variation](charts/details/sysbench_8t_p95_ms.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 800 | 790 | 800 | 3 |
| A2 | 3,430 | 3,430 | 3,430 | 3 |
| A4 | 2,810 | 2,810 | 2,860 | 3 |
| A4.Ax | 2,810 | 2,810 | 2,860 | 3 |

Unit: us. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 800 | 800 | 800 |
| A1 / a1-02 | 800 | 800 | 800 |
| A1 / a1-03 | 780 | 800 | 790 |
| A2 / a2-01 | 3,430 | 3,430 | 3,430 |
| A2 / a2-02 | 3,430 | 3,430 | 3,430 |
| A2 / a2-03 | 3,430 | 3,430 | 3,430 |
| A4 / a4-01 | 2,810 | 2,810 | 2,810 |
| A4 / a4-02 | 2,860 | 2,860 | 2,860 |
| A4 / a4-03 | 2,810 | 2,810 | 2,810 |
| A4.Ax / a4-ax-01 | 2,810 | 2,810 | 2,810 |
| A4.Ax / a4-ax-02 | 2,810 | 2,810 | 2,810 |
| A4.Ax / a4-ax-03 | 2,860 | 2,860 | 2,860 |

</details>

## Copy - 8 threads

STREAM Copy (c = a) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Copy - 8 threads — VM variation](charts/details/stream_8t_copy_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 109,313.55 | 107,096.75 | 114,793.6 | 3 |
| A2 | 53,893.55 | 31,935.8 | 58,788.25 | 3 |
| A4 | 78,266.05 | 77,752.55 | 78,561.85 | 3 |
| A4.Ax | 78,495.6 | 78,041.7 | 79,348.45000000001 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 113,858.1 | 115,729.1 | 114,793.6 |
| A1 / a1-02 | 109,992.8 | 108,634.3 | 109,313.55 |
| A1 / a1-03 | 106,803.9 | 107,389.6 | 107,096.75 |
| A2 / a2-01 | 32,257.5 | 31,614.1 | 31,935.8 |
| A2 / a2-02 | 58,308.1 | 59,268.4 | 58,788.25 |
| A2 / a2-03 | 57,608.8 | 50,178.3 | 53,893.55 |
| A4 / a4-01 | 79,257.3 | 77,866.4 | 78,561.85 |
| A4 / a4-02 | 77,824 | 77,681.1 | 77,752.55 |
| A4 / a4-03 | 78,441.5 | 78,090.6 | 78,266.05 |
| A4.Ax / a4-ax-01 | 77,007 | 79,076.4 | 78,041.7 |
| A4.Ax / a4-ax-02 | 78,050.6 | 78,940.6 | 78,495.6 |
| A4.Ax / a4-ax-03 | 79,362.8 | 79,334.1 | 79,348.45000000001 |

</details>

## Scale - 8 threads

STREAM Scale (b = scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Scale - 8 threads — VM variation](charts/details/stream_8t_scale_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 107,464.9 | 103,884.9 | 112,677 | 3 |
| A2 | 57,963.9 | 36,445.600000000006 | 60,034 | 3 |
| A4 | 75,390.15 | 75,035.9 | 76,014.1 | 3 |
| A4.Ax | 75,933.6 | 75,062.3 | 76,283.05 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 112,327.4 | 113,026.6 | 112,677 |
| A1 / a1-02 | 108,180.3 | 106,749.5 | 107,464.9 |
| A1 / a1-03 | 103,553.6 | 104,216.2 | 103,884.9 |
| A2 / a2-01 | 36,461.8 | 36,429.4 | 36,445.600000000006 |
| A2 / a2-02 | 59,206.9 | 60,861.1 | 60,034 |
| A2 / a2-03 | 58,980.4 | 56,947.4 | 57,963.9 |
| A4 / a4-01 | 75,727.7 | 76,300.5 | 76,014.1 |
| A4 / a4-02 | 75,366.5 | 75,413.8 | 75,390.15 |
| A4 / a4-03 | 75,060.6 | 75,011.2 | 75,035.9 |
| A4.Ax / a4-ax-01 | 75,863.5 | 76,003.7 | 75,933.6 |
| A4.Ax / a4-ax-02 | 73,872.5 | 76,252.1 | 75,062.3 |
| A4.Ax / a4-ax-03 | 76,270.8 | 76,295.3 | 76,283.05 |

</details>

## Add - 8 threads

STREAM Add (c = a + b) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Add - 8 threads — VM variation](charts/details/stream_8t_add_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 109,865.2 | 107,422 | 113,973.35 | 3 |
| A2 | 60,215.149999999994 | 31,483.85 | 64,047.45 | 3 |
| A4 | 82,814.45000000001 | 82,320.15 | 83,666.45 | 3 |
| A4.Ax | 83,918.35 | 83,612.6 | 84,249.75 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 113,451.3 | 114,495.4 | 113,973.35 |
| A1 / a1-02 | 110,150.2 | 109,580.2 | 109,865.2 |
| A1 / a1-03 | 107,006.1 | 107,837.9 | 107,422 |
| A2 / a2-01 | 31,604.5 | 31,363.2 | 31,483.85 |
| A2 / a2-02 | 64,252.4 | 63,842.5 | 64,047.45 |
| A2 / a2-03 | 62,667.2 | 57,763.1 | 60,215.149999999994 |
| A4 / a4-01 | 83,866.4 | 83,466.5 | 83,666.45 |
| A4 / a4-02 | 82,310.6 | 82,329.7 | 82,320.15 |
| A4 / a4-03 | 82,842.1 | 82,786.8 | 82,814.45000000001 |
| A4.Ax / a4-ax-01 | 83,085.1 | 84,140.1 | 83,612.6 |
| A4.Ax / a4-ax-02 | 83,442.7 | 84,394 | 83,918.35 |
| A4.Ax / a4-ax-03 | 84,451.5 | 84,048 | 84,249.75 |

</details>

## Triad - 8 threads

STREAM Triad (a = b + scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Triad - 8 threads — VM variation](charts/details/stream_8t_triad_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 111,877.8 | 109,474.15 | 115,600.75 | 3 |
| A2 | 55,332.95 | 30,525.3 | 60,043.7 | 3 |
| A4 | 76,978.9 | 76,934.2 | 77,934.75 | 3 |
| A4.Ax | 78,382.85 | 78,124.65 | 78,536.55 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 114,541 | 116,660.5 | 115,600.75 |
| A1 / a1-02 | 112,132.1 | 111,623.5 | 111,877.8 |
| A1 / a1-03 | 109,542.9 | 109,405.4 | 109,474.15 |
| A2 / a2-01 | 31,074.6 | 29,976 | 30,525.3 |
| A2 / a2-02 | 60,240.2 | 59,847.2 | 60,043.7 |
| A2 / a2-03 | 58,083 | 52,582.9 | 55,332.95 |
| A4 / a4-01 | 78,359.8 | 77,509.7 | 77,934.75 |
| A4 / a4-02 | 77,657.2 | 76,211.2 | 76,934.2 |
| A4 / a4-03 | 77,349.5 | 76,608.3 | 76,978.9 |
| A4.Ax / a4-ax-01 | 77,842.9 | 78,922.8 | 78,382.85 |
| A4.Ax / a4-ax-02 | 77,989.8 | 78,259.5 | 78,124.65 |
| A4.Ax / a4-ax-03 | 78,268.6 | 78,804.5 | 78,536.55 |

</details>

## Multi-Core / File Compression / score

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Relative score; higher is better.

![Multi-Core / File Compression / score — VM variation](charts/details/gb7_multi_101_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 6,174 | 5,945 | 6,199 | 3 |
| A2 | 4,070.5 | 3,901.5 | 4,849.5 | 3 |
| A4 | 6,134.5 | 6,127.5 | 6,296.5 | 3 |
| A4.Ax | 6,268 | 6,232.5 | 6,319 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 6,352 | 6,046 | 6,199 |
| A1 / a1-02 | 6,131 | 6,217 | 6,174 |
| A1 / a1-03 | 6,011 | 5,879 | 5,945 |
| A2 / a2-01 | 4,080 | 4,061 | 4,070.5 |
| A2 / a2-02 | 4,849 | 4,850 | 4,849.5 |
| A2 / a2-03 | 4,746 | 3,057 | 3,901.5 |
| A4 / a4-01 | 6,194 | 6,061 | 6,127.5 |
| A4 / a4-02 | 6,227 | 6,042 | 6,134.5 |
| A4 / a4-03 | 6,345 | 6,248 | 6,296.5 |
| A4.Ax / a4-ax-01 | 6,092 | 6,373 | 6,232.5 |
| A4.Ax / a4-ax-02 | 6,416 | 6,222 | 6,319 |
| A4.Ax / a4-ax-03 | 6,177 | 6,359 | 6,268 |

</details>

## Multi-Core / File Compression / throughput

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / File Compression / throughput — VM variation](charts/details/gb7_multi_101_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 878,350,000 | 845,900,000 | 881,950,000 | 3 |
| A2 | 579,100,000 | 555,050,000 | 689,950,000 | 3 |
| A4 | 872,850,000 | 871,850,000 | 895,850,000 | 3 |
| A4.Ax | 891,750,000 | 886,750,000 | 899,100,000 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 903,700,000 | 860,200,000 | 881,950,000 |
| A1 / a1-02 | 872,200,000 | 884,500,000 | 878,350,000 |
| A1 / a1-03 | 855,300,000 | 836,500,000 | 845,900,000 |
| A2 / a2-01 | 580,400,000 | 577,800,000 | 579,100,000 |
| A2 / a2-02 | 689,900,000 | 690,000,000 | 689,950,000 |
| A2 / a2-03 | 675,200,000 | 434,900,000 | 555,050,000 |
| A4 / a4-01 | 881,300,000 | 862,400,000 | 871,850,000 |
| A4 / a4-02 | 886,000,000 | 859,700,000 | 872,850,000 |
| A4 / a4-03 | 902,800,000 | 888,900,000 | 895,850,000 |
| A4.Ax / a4-ax-01 | 866,800,000 | 906,700,000 | 886,750,000 |
| A4.Ax / a4-ax-02 | 912,900,000 | 885,300,000 | 899,100,000 |
| A4.Ax / a4-ax-03 | 878,800,000 | 904,700,000 | 891,750,000 |

</details>

## Multi-Core / Photo Library / score

Photo Library exercises photo-library processing. Parallel execution. Relative score; higher is better.

![Multi-Core / Photo Library / score — VM variation](charts/details/gb7_multi_105_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 6,567 | 6,462.5 | 6,953 | 3 |
| A2 | 5,563.5 | 4,909.5 | 5,617.5 | 3 |
| A4 | 7,376.5 | 7,291.5 | 7,401 | 3 |
| A4.Ax | 7,559.5 | 7,425.5 | 7,568.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 6,572 | 6,562 | 6,567 |
| A1 / a1-02 | 6,988 | 6,918 | 6,953 |
| A1 / a1-03 | 6,464 | 6,461 | 6,462.5 |
| A2 / a2-01 | 4,838 | 4,981 | 4,909.5 |
| A2 / a2-02 | 5,549 | 5,686 | 5,617.5 |
| A2 / a2-03 | 5,682 | 5,445 | 5,563.5 |
| A4 / a4-01 | 7,364 | 7,438 | 7,401 |
| A4 / a4-02 | 7,302 | 7,281 | 7,291.5 |
| A4 / a4-03 | 7,340 | 7,413 | 7,376.5 |
| A4.Ax / a4-ax-01 | 7,654 | 7,465 | 7,559.5 |
| A4.Ax / a4-ax-02 | 7,618 | 7,519 | 7,568.5 |
| A4.Ax / a4-ax-03 | 7,157 | 7,694 | 7,425.5 |

</details>

## Multi-Core / Photo Library / throughput

Photo Library exercises photo-library processing. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Photo Library / throughput — VM variation](charts/details/gb7_multi_105_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 22.5 | 22.15 | 23.799999999999997 | 3 |
| A2 | 19.1 | 16.85 | 19.25 | 3 |
| A4 | 25.299999999999997 | 25 | 25.35 | 3 |
| A4.Ax | 25.9 | 25.45 | 25.950000000000003 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 22.5 | 22.5 | 22.5 |
| A1 / a1-02 | 23.9 | 23.7 | 23.799999999999997 |
| A1 / a1-03 | 22.2 | 22.1 | 22.15 |
| A2 / a2-01 | 16.6 | 17.1 | 16.85 |
| A2 / a2-02 | 19 | 19.5 | 19.25 |
| A2 / a2-03 | 19.5 | 18.7 | 19.1 |
| A4 / a4-01 | 25.2 | 25.5 | 25.35 |
| A4 / a4-02 | 25 | 25 | 25 |
| A4 / a4-03 | 25.2 | 25.4 | 25.299999999999997 |
| A4.Ax / a4-ax-01 | 26.2 | 25.6 | 25.9 |
| A4.Ax / a4-ax-02 | 26.1 | 25.8 | 25.950000000000003 |
| A4.Ax / a4-ax-03 | 24.5 | 26.4 | 25.45 |

</details>

## Multi-Core / Clang / score

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Relative score; higher is better.

![Multi-Core / Clang / score — VM variation](charts/details/gb7_multi_201_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 7,586.5 | 7,231 | 7,737.5 | 3 |
| A2 | 8,267.5 | 6,511 | 8,649.5 | 3 |
| A4 | 11,250.5 | 10,396 | 11,258.5 | 3 |
| A4.Ax | 11,301.5 | 11,279.5 | 11,405 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 7,935 | 7,540 | 7,737.5 |
| A1 / a1-02 | 7,678 | 7,495 | 7,586.5 |
| A1 / a1-03 | 7,140 | 7,322 | 7,231 |
| A2 / a2-01 | 6,541 | 6,481 | 6,511 |
| A2 / a2-02 | 8,627 | 8,672 | 8,649.5 |
| A2 / a2-03 | 8,453 | 8,082 | 8,267.5 |
| A4 / a4-01 | 11,257 | 11,260 | 11,258.5 |
| A4 / a4-02 | 10,567 | 10,225 | 10,396 |
| A4 / a4-03 | 11,318 | 11,183 | 11,250.5 |
| A4.Ax / a4-ax-01 | 11,393 | 11,210 | 11,301.5 |
| A4.Ax / a4-ax-02 | 11,459 | 11,351 | 11,405 |
| A4.Ax / a4-ax-03 | 11,179 | 11,380 | 11,279.5 |

</details>

## Multi-Core / Clang / throughput

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Clang / throughput — VM variation](charts/details/gb7_multi_201_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 41,000 | 39,100 | 41,850 | 3 |
| A2 | 44,700 | 35,250 | 46,800 | 3 |
| A4 | 60,850 | 56,250 | 60,900 | 3 |
| A4.Ax | 61,100 | 61,050 | 61,700 | 3 |

Unit: lines/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 42,900 | 40,800 | 41,850 |
| A1 / a1-02 | 41,500 | 40,500 | 41,000 |
| A1 / a1-03 | 38,600 | 39,600 | 39,100 |
| A2 / a2-01 | 35,400 | 35,100 | 35,250 |
| A2 / a2-02 | 46,700 | 46,900 | 46,800 |
| A2 / a2-03 | 45,700 | 43,700 | 44,700 |
| A4 / a4-01 | 60,900 | 60,900 | 60,900 |
| A4 / a4-02 | 57,200 | 55,300 | 56,250 |
| A4 / a4-03 | 61,200 | 60,500 | 60,850 |
| A4.Ax / a4-ax-01 | 61,600 | 60,600 | 61,100 |
| A4.Ax / a4-ax-02 | 62,000 | 61,400 | 61,700 |
| A4.Ax / a4-ax-03 | 60,500 | 61,600 | 61,050 |

</details>

## Multi-Core / Text Processing / score

Text Processing exercises document/text transformations. Parallel execution. Relative score; higher is better.

![Multi-Core / Text Processing / score — VM variation](charts/details/gb7_multi_202_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 6,678 | 6,595 | 6,693.5 | 3 |
| A2 | 6,719.5 | 5,964.5 | 6,820.5 | 3 |
| A4 | 8,666 | 8,455.5 | 8,758 | 3 |
| A4.Ax | 8,880 | 8,739.5 | 8,891.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 6,685 | 6,671 | 6,678 |
| A1 / a1-02 | 6,713 | 6,674 | 6,693.5 |
| A1 / a1-03 | 6,621 | 6,569 | 6,595 |
| A2 / a2-01 | 5,977 | 5,952 | 5,964.5 |
| A2 / a2-02 | 6,790 | 6,851 | 6,820.5 |
| A2 / a2-03 | 6,865 | 6,574 | 6,719.5 |
| A4 / a4-01 | 8,555 | 8,777 | 8,666 |
| A4 / a4-02 | 8,492 | 8,419 | 8,455.5 |
| A4 / a4-03 | 8,741 | 8,775 | 8,758 |
| A4.Ax / a4-ax-01 | 8,645 | 8,834 | 8,739.5 |
| A4.Ax / a4-ax-02 | 8,893 | 8,867 | 8,880 |
| A4.Ax / a4-ax-03 | 8,886 | 8,897 | 8,891.5 |

</details>

## Multi-Core / Text Processing / throughput

Text Processing exercises document/text transformations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Text Processing / throughput — VM variation](charts/details/gb7_multi_202_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 394 | 389.1 | 394.9 | 3 |
| A2 | 396.45 | 351.95 | 402.4 | 3 |
| A4 | 511.29999999999995 | 498.85 | 516.7 | 3 |
| A4.Ax | 523.95 | 515.6 | 524.5999999999999 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 394.4 | 393.6 | 394 |
| A1 / a1-02 | 396.1 | 393.7 | 394.9 |
| A1 / a1-03 | 390.6 | 387.6 | 389.1 |
| A2 / a2-01 | 352.7 | 351.2 | 351.95 |
| A2 / a2-02 | 400.6 | 404.2 | 402.4 |
| A2 / a2-03 | 405 | 387.9 | 396.45 |
| A4 / a4-01 | 504.7 | 517.9 | 511.29999999999995 |
| A4 / a4-02 | 501 | 496.7 | 498.85 |
| A4 / a4-03 | 515.7 | 517.7 | 516.7 |
| A4.Ax / a4-ax-01 | 510 | 521.2 | 515.6 |
| A4.Ax / a4-ax-02 | 524.7 | 523.2 | 523.95 |
| A4.Ax / a4-ax-03 | 524.3 | 524.9 | 524.5999999999999 |

</details>

## Multi-Core / Asset Compression / score

Asset Compression exercises compression of application assets. Parallel execution. Relative score; higher is better.

![Multi-Core / Asset Compression / score — VM variation](charts/details/gb7_multi_203_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 8,451 | 8,383.5 | 8,467.5 | 3 |
| A2 | 6,958 | 6,884 | 6,979.5 | 3 |
| A4 | 8,638 | 8,632 | 8,640.5 | 3 |
| A4.Ax | 8,650.5 | 8,641 | 8,691 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 8,429 | 8,473 | 8,451 |
| A1 / a1-02 | 8,490 | 8,445 | 8,467.5 |
| A1 / a1-03 | 8,303 | 8,464 | 8,383.5 |
| A2 / a2-01 | 6,907 | 6,861 | 6,884 |
| A2 / a2-02 | 6,980 | 6,936 | 6,958 |
| A2 / a2-03 | 6,964 | 6,995 | 6,979.5 |
| A4 / a4-01 | 8,638 | 8,626 | 8,632 |
| A4 / a4-02 | 8,616 | 8,660 | 8,638 |
| A4 / a4-03 | 8,636 | 8,645 | 8,640.5 |
| A4.Ax / a4-ax-01 | 8,605 | 8,696 | 8,650.5 |
| A4.Ax / a4-ax-02 | 8,708 | 8,674 | 8,691 |
| A4.Ax / a4-ax-03 | 8,641 | 8,641 | 8,641 |

</details>

## Multi-Core / Asset Compression / throughput

Asset Compression exercises compression of application assets. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Asset Compression / throughput — VM variation](charts/details/gb7_multi_203_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 187,800,000 | 186,300,000 | 188,100,000 | 3 |
| A2 | 154,600,000 | 153,000,000 | 155,050,000 | 3 |
| A4 | 191,950,000 | 191,800,000 | 192,000,000 | 3 |
| A4.Ax | 192,200,000 | 192,000,000 | 193,100,000 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 187,300,000 | 188,300,000 | 187,800,000 |
| A1 / a1-02 | 188,600,000 | 187,600,000 | 188,100,000 |
| A1 / a1-03 | 184,500,000 | 188,100,000 | 186,300,000 |
| A2 / a2-01 | 153,500,000 | 152,500,000 | 153,000,000 |
| A2 / a2-02 | 155,100,000 | 154,100,000 | 154,600,000 |
| A2 / a2-03 | 154,700,000 | 155,400,000 | 155,050,000 |
| A4 / a4-01 | 191,900,000 | 191,700,000 | 191,800,000 |
| A4 / a4-02 | 191,500,000 | 192,400,000 | 191,950,000 |
| A4 / a4-03 | 191,900,000 | 192,100,000 | 192,000,000 |
| A4.Ax / a4-ax-01 | 191,200,000 | 193,200,000 | 192,200,000 |
| A4.Ax / a4-ax-02 | 193,500,000 | 192,700,000 | 193,100,000 |
| A4.Ax / a4-ax-03 | 192,000,000 | 192,000,000 | 192,000,000 |

</details>

## Multi-Core / HDR / score

HDR exercises high-dynamic-range image processing. Parallel execution. Relative score; higher is better.

![Multi-Core / HDR / score — VM variation](charts/details/gb7_multi_403_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 5,604 | 5,403.5 | 5,678.5 | 3 |
| A2 | 3,435 | 2,625 | 3,522 | 3 |
| A4 | 4,345 | 4,213.5 | 4,440.5 | 3 |
| A4.Ax | 4,368 | 4,357.5 | 4,511.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 5,330 | 5,477 | 5,403.5 |
| A1 / a1-02 | 5,671 | 5,686 | 5,678.5 |
| A1 / a1-03 | 5,625 | 5,583 | 5,604 |
| A2 / a2-01 | 2,659 | 2,591 | 2,625 |
| A2 / a2-02 | 3,528 | 3,516 | 3,522 |
| A2 / a2-03 | 3,479 | 3,391 | 3,435 |
| A4 / a4-01 | 4,310 | 4,380 | 4,345 |
| A4 / a4-02 | 4,270 | 4,157 | 4,213.5 |
| A4 / a4-03 | 4,451 | 4,430 | 4,440.5 |
| A4.Ax / a4-ax-01 | 4,434 | 4,281 | 4,357.5 |
| A4.Ax / a4-ax-02 | 4,536 | 4,487 | 4,511.5 |
| A4.Ax / a4-ax-03 | 4,276 | 4,460 | 4,368 |

</details>

## Multi-Core / HDR / throughput

HDR exercises high-dynamic-range image processing. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / HDR / throughput — VM variation](charts/details/gb7_multi_403_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 338,600,000 | 326,500,000 | 343,150,000 | 3 |
| A2 | 207,550,000 | 158,550,000 | 212,800,000 | 3 |
| A4 | 262,500,000 | 254,600,000 | 268,300,000 | 3 |
| A4.Ax | 263,950,000 | 263,300,000 | 272,600,000 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 322,100,000 | 330,900,000 | 326,500,000 |
| A1 / a1-02 | 342,700,000 | 343,600,000 | 343,150,000 |
| A1 / a1-03 | 339,900,000 | 337,300,000 | 338,600,000 |
| A2 / a2-01 | 160,600,000 | 156,500,000 | 158,550,000 |
| A2 / a2-02 | 213,200,000 | 212,400,000 | 212,800,000 |
| A2 / a2-03 | 210,200,000 | 204,900,000 | 207,550,000 |
| A4 / a4-01 | 260,399,999.99999997 | 264,600,000.00000003 | 262,500,000 |
| A4 / a4-02 | 258,000,000 | 251,200,000 | 254,600,000 |
| A4 / a4-03 | 268,900,000 | 267,700,000 | 268,300,000 |
| A4.Ax / a4-ax-01 | 267,899,999.99999997 | 258,700,000 | 263,300,000 |
| A4.Ax / a4-ax-02 | 274,100,000 | 271,100,000 | 272,600,000 |
| A4.Ax / a4-ax-03 | 258,399,999.99999997 | 269,500,000 | 263,950,000 |

</details>

## Multi-Core / Photo Editor / score

Photo Editor exercises image-editing operations. Parallel execution. Relative score; higher is better.

![Multi-Core / Photo Editor / score — VM variation](charts/details/gb7_multi_404_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 4,715.5 | 4,715 | 4,762 | 3 |
| A2 | 3,768 | 2,974.5 | 4,038 | 3 |
| A4 | 4,737.5 | 4,683 | 4,874.5 | 3 |
| A4.Ax | 4,786 | 4,607 | 4,798 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 4,762 | 4,762 | 4,762 |
| A1 / a1-02 | 4,724 | 4,706 | 4,715 |
| A1 / a1-03 | 4,759 | 4,672 | 4,715.5 |
| A2 / a2-01 | 2,907 | 3,042 | 2,974.5 |
| A2 / a2-02 | 4,025 | 4,051 | 4,038 |
| A2 / a2-03 | 4,027 | 3,509 | 3,768 |
| A4 / a4-01 | 4,857 | 4,892 | 4,874.5 |
| A4 / a4-02 | 4,595 | 4,771 | 4,683 |
| A4 / a4-03 | 4,774 | 4,701 | 4,737.5 |
| A4.Ax / a4-ax-01 | 4,873 | 4,699 | 4,786 |
| A4.Ax / a4-ax-02 | 4,818 | 4,778 | 4,798 |
| A4.Ax / a4-ax-03 | 4,377 | 4,837 | 4,607 |

</details>

## Multi-Core / Photo Editor / throughput

Photo Editor exercises image-editing operations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Photo Editor / throughput — VM variation](charts/details/gb7_multi_404_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 86.65 | 86.6 | 87.5 | 3 |
| A2 | 69.25 | 54.65 | 74.2 | 3 |
| A4 | 87.05000000000001 | 86.05000000000001 | 89.55000000000001 | 3 |
| A4.Ax | 87.95 | 84.65 | 88.15 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 87.5 | 87.5 | 87.5 |
| A1 / a1-02 | 86.8 | 86.5 | 86.65 |
| A1 / a1-03 | 87.4 | 85.8 | 86.6 |
| A2 / a2-01 | 53.4 | 55.9 | 54.65 |
| A2 / a2-02 | 74 | 74.4 | 74.2 |
| A2 / a2-03 | 74 | 64.5 | 69.25 |
| A4 / a4-01 | 89.2 | 89.9 | 89.55000000000001 |
| A4 / a4-02 | 84.4 | 87.7 | 86.05000000000001 |
| A4 / a4-03 | 87.7 | 86.4 | 87.05000000000001 |
| A4.Ax / a4-ax-01 | 89.5 | 86.4 | 87.95 |
| A4.Ax / a4-ax-02 | 88.5 | 87.8 | 88.15 |
| A4.Ax / a4-ax-03 | 80.4 | 88.9 | 84.65 |

</details>

## Multi-Core / Ray Tracer / score

Ray Tracer exercises CPU rendering calculations. Parallel execution. Relative score; higher is better.

![Multi-Core / Ray Tracer / score — VM variation](charts/details/gb7_multi_501_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 8,635.5 | 8,556.5 | 8,774.5 | 3 |
| A2 | 5,532.5 | 4,907.5 | 5,802.5 | 3 |
| A4 | 8,085.5 | 7,442.5 | 8,231.5 | 3 |
| A4.Ax | 8,194.5 | 8,167.5 | 8,251.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 8,710 | 8,839 | 8,774.5 |
| A1 / a1-02 | 8,679 | 8,592 | 8,635.5 |
| A1 / a1-03 | 8,503 | 8,610 | 8,556.5 |
| A2 / a2-01 | 4,875 | 4,940 | 4,907.5 |
| A2 / a2-02 | 5,793 | 5,812 | 5,802.5 |
| A2 / a2-03 | 5,719 | 5,346 | 5,532.5 |
| A4 / a4-01 | 8,081 | 8,090 | 8,085.5 |
| A4 / a4-02 | 7,457 | 7,428 | 7,442.5 |
| A4 / a4-03 | 8,261 | 8,202 | 8,231.5 |
| A4.Ax / a4-ax-01 | 8,285 | 8,218 | 8,251.5 |
| A4.Ax / a4-ax-02 | 8,213 | 8,176 | 8,194.5 |
| A4.Ax / a4-ax-03 | 7,978 | 8,357 | 8,167.5 |

</details>

## Multi-Core / Ray Tracer / throughput

Ray Tracer exercises CPU rendering calculations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Ray Tracer / throughput — VM variation](charts/details/gb7_multi_501_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 2,425,000 | 2,405,000 | 2,465,000 | 3 |
| A2 | 1,555,000 | 1,380,000 | 1,630,000 | 3 |
| A4 | 2,270,000 | 2,089,999.9999999998 | 2,310,000 | 3 |
| A4.Ax | 2,305,000 | 2,295,000 | 2,320,000 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 2,450,000 | 2,480,000 | 2,465,000 |
| A1 / a1-02 | 2,440,000 | 2,410,000 | 2,425,000 |
| A1 / a1-03 | 2,390,000 | 2,420,000 | 2,405,000 |
| A2 / a2-01 | 1,370,000 | 1,390,000 | 1,380,000 |
| A2 / a2-02 | 1,630,000 | 1,630,000 | 1,630,000 |
| A2 / a2-03 | 1,610,000 | 1,500,000 | 1,555,000 |
| A4 / a4-01 | 2,270,000 | 2,270,000 | 2,270,000 |
| A4 / a4-02 | 2,089,999.9999999998 | 2,089,999.9999999998 | 2,089,999.9999999998 |
| A4 / a4-03 | 2,320,000 | 2,300,000 | 2,310,000 |
| A4.Ax / a4-ax-01 | 2,330,000 | 2,310,000 | 2,320,000 |
| A4.Ax / a4-ax-02 | 2,310,000 | 2,300,000 | 2,305,000 |
| A4.Ax / a4-ax-03 | 2,240,000 | 2,350,000 | 2,295,000 |

</details>

## Single-Core / File Compression / score

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Relative score; higher is better.

![Single-Core / File Compression / score — VM variation](charts/details/gb7_single_101_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,241 | 1,237 | 1,260 | 3 |
| A2 | 1,095.5 | 935.5 | 1,151 | 3 |
| A4 | 1,498.5 | 1,446.5 | 1,503.5 | 3 |
| A4.Ax | 1,509.5 | 1,508 | 1,519.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,261 | 1,259 | 1,260 |
| A1 / a1-02 | 1,251 | 1,231 | 1,241 |
| A1 / a1-03 | 1,252 | 1,222 | 1,237 |
| A2 / a2-01 | 937 | 934 | 935.5 |
| A2 / a2-02 | 1,160 | 1,142 | 1,151 |
| A2 / a2-03 | 1,129 | 1,062 | 1,095.5 |
| A4 / a4-01 | 1,506 | 1,491 | 1,498.5 |
| A4 / a4-02 | 1,485 | 1,408 | 1,446.5 |
| A4 / a4-03 | 1,502 | 1,505 | 1,503.5 |
| A4.Ax / a4-ax-01 | 1,509 | 1,507 | 1,508 |
| A4.Ax / a4-ax-02 | 1,524 | 1,515 | 1,519.5 |
| A4.Ax / a4-ax-03 | 1,505 | 1,514 | 1,509.5 |

</details>

## Single-Core / File Compression / throughput

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / File Compression / throughput — VM variation](charts/details/gb7_single_101_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 176,600,000 | 176,000,000 | 179,250,000 | 3 |
| A2 | 155,850,000 | 133,100,000 | 163,700,000 | 3 |
| A4 | 213,200,000 | 205,900,000 | 213,900,000 | 3 |
| A4.Ax | 214,800,000 | 214,600,000 | 216,250,000 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 179,400,000 | 179,100,000 | 179,250,000 |
| A1 / a1-02 | 178,000,000 | 175,200,000 | 176,600,000 |
| A1 / a1-03 | 178,200,000 | 173,800,000 | 176,000,000 |
| A2 / a2-01 | 133,300,000.00000001 | 132,900,000 | 133,100,000 |
| A2 / a2-02 | 165,000,000 | 162,400,000 | 163,700,000 |
| A2 / a2-03 | 160,600,000 | 151,100,000 | 155,850,000 |
| A4 / a4-01 | 214,300,000 | 212,100,000 | 213,200,000 |
| A4 / a4-02 | 211,400,000 | 200,400,000 | 205,900,000 |
| A4 / a4-03 | 213,700,000 | 214,100,000 | 213,900,000 |
| A4.Ax / a4-ax-01 | 214,700,000 | 214,500,000 | 214,600,000 |
| A4.Ax / a4-ax-02 | 216,900,000 | 215,600,000 | 216,250,000 |
| A4.Ax / a4-ax-03 | 214,100,000 | 215,500,000 | 214,800,000 |

</details>

## Single-Core / Navigation / score

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Relative score; higher is better.

![Single-Core / Navigation / score — VM variation](charts/details/gb7_single_102_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,316.5 | 1,288.5 | 1,331.5 | 3 |
| A2 | 699.5 | 693 | 881.5 | 3 |
| A4 | 1,138 | 1,068 | 1,188 | 3 |
| A4.Ax | 1,198.5 | 1,193.5 | 1,213.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,343 | 1,320 | 1,331.5 |
| A1 / a1-02 | 1,341 | 1,292 | 1,316.5 |
| A1 / a1-03 | 1,320 | 1,257 | 1,288.5 |
| A2 / a2-01 | 702 | 697 | 699.5 |
| A2 / a2-02 | 893 | 870 | 881.5 |
| A2 / a2-03 | 779 | 607 | 693 |
| A4 / a4-01 | 1,157 | 1,119 | 1,138 |
| A4 / a4-02 | 1,075 | 1,061 | 1,068 |
| A4 / a4-03 | 1,186 | 1,190 | 1,188 |
| A4.Ax / a4-ax-01 | 1,229 | 1,198 | 1,213.5 |
| A4.Ax / a4-ax-02 | 1,220 | 1,177 | 1,198.5 |
| A4.Ax / a4-ax-03 | 1,184 | 1,203 | 1,193.5 |

</details>

## Single-Core / Navigation / throughput

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Navigation / throughput — VM variation](charts/details/gb7_single_102_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 7.245 | 7.095 | 7.33 | 3 |
| A2 | 3.855 | 3.815 | 4.855 | 3 |
| A4 | 6.265000000000001 | 5.88 | 6.54 | 3 |
| A4.Ax | 6.595000000000001 | 6.57 | 6.68 | 3 |

Unit: routes/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 7.39 | 7.27 | 7.33 |
| A1 / a1-02 | 7.38 | 7.11 | 7.245 |
| A1 / a1-03 | 7.27 | 6.92 | 7.095 |
| A2 / a2-01 | 3.87 | 3.84 | 3.855 |
| A2 / a2-02 | 4.92 | 4.79 | 4.855 |
| A2 / a2-03 | 4.29 | 3.34 | 3.815 |
| A4 / a4-01 | 6.37 | 6.16 | 6.265000000000001 |
| A4 / a4-02 | 5.92 | 5.84 | 5.88 |
| A4 / a4-03 | 6.53 | 6.55 | 6.54 |
| A4.Ax / a4-ax-01 | 6.77 | 6.59 | 6.68 |
| A4.Ax / a4-ax-02 | 6.71 | 6.48 | 6.595000000000001 |
| A4.Ax / a4-ax-03 | 6.52 | 6.62 | 6.57 |

</details>

## Single-Core / HTML5 Browser / score

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Relative score; higher is better.

![Single-Core / HTML5 Browser / score — VM variation](charts/details/gb7_single_103_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,055 | 1,036 | 1,058.5 | 3 |
| A2 | 1,089 | 977 | 1,096.5 | 3 |
| A4 | 1,398.5 | 1,374 | 1,417 | 3 |
| A4.Ax | 1,419 | 1,416 | 1,421.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,061 | 1,056 | 1,058.5 |
| A1 / a1-02 | 1,053 | 1,057 | 1,055 |
| A1 / a1-03 | 1,035 | 1,037 | 1,036 |
| A2 / a2-01 | 966 | 988 | 977 |
| A2 / a2-02 | 1,090 | 1,088 | 1,089 |
| A2 / a2-03 | 1,106 | 1,087 | 1,096.5 |
| A4 / a4-01 | 1,404 | 1,393 | 1,398.5 |
| A4 / a4-02 | 1,375 | 1,373 | 1,374 |
| A4 / a4-03 | 1,414 | 1,420 | 1,417 |
| A4.Ax / a4-ax-01 | 1,427 | 1,411 | 1,419 |
| A4.Ax / a4-ax-02 | 1,430 | 1,402 | 1,416 |
| A4.Ax / a4-ax-03 | 1,425 | 1,418 | 1,421.5 |

</details>

## Single-Core / HTML5 Browser / throughput

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / HTML5 Browser / throughput — VM variation](charts/details/gb7_single_103_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 13.2 | 12.95 | 13.25 | 3 |
| A2 | 13.6 | 12.25 | 13.7 | 3 |
| A4 | 17.5 | 17.2 | 17.75 | 3 |
| A4.Ax | 17.700000000000003 | 17.7 | 17.75 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 13.3 | 13.2 | 13.25 |
| A1 / a1-02 | 13.2 | 13.2 | 13.2 |
| A1 / a1-03 | 12.9 | 13 | 12.95 |
| A2 / a2-01 | 12.1 | 12.4 | 12.25 |
| A2 / a2-02 | 13.6 | 13.6 | 13.6 |
| A2 / a2-03 | 13.8 | 13.6 | 13.7 |
| A4 / a4-01 | 17.6 | 17.4 | 17.5 |
| A4 / a4-02 | 17.2 | 17.2 | 17.2 |
| A4 / a4-03 | 17.7 | 17.8 | 17.75 |
| A4.Ax / a4-ax-01 | 17.8 | 17.6 | 17.700000000000003 |
| A4.Ax / a4-ax-02 | 17.9 | 17.5 | 17.7 |
| A4.Ax / a4-ax-03 | 17.8 | 17.7 | 17.75 |

</details>

## Single-Core / PDF Viewer / score

PDF Viewer exercises document rendering and processing. Single-thread execution. Relative score; higher is better.

![Single-Core / PDF Viewer / score — VM variation](charts/details/gb7_single_104_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,263.5 | 1,252.5 | 1,267 | 3 |
| A2 | 1,064.5 | 973.5 | 1,099.5 | 3 |
| A4 | 1,435 | 1,395 | 1,447.5 | 3 |
| A4.Ax | 1,448.5 | 1,440 | 1,452 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,266 | 1,268 | 1,267 |
| A1 / a1-02 | 1,264 | 1,263 | 1,263.5 |
| A1 / a1-03 | 1,256 | 1,249 | 1,252.5 |
| A2 / a2-01 | 974 | 973 | 973.5 |
| A2 / a2-02 | 1,105 | 1,094 | 1,099.5 |
| A2 / a2-03 | 1,099 | 1,030 | 1,064.5 |
| A4 / a4-01 | 1,441 | 1,429 | 1,435 |
| A4 / a4-02 | 1,400 | 1,390 | 1,395 |
| A4 / a4-03 | 1,451 | 1,444 | 1,447.5 |
| A4.Ax / a4-ax-01 | 1,438 | 1,442 | 1,440 |
| A4.Ax / a4-ax-02 | 1,455 | 1,442 | 1,448.5 |
| A4.Ax / a4-ax-03 | 1,447 | 1,457 | 1,452 |

</details>

## Single-Core / PDF Viewer / throughput

PDF Viewer exercises document rendering and processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / PDF Viewer / throughput — VM variation](charts/details/gb7_single_104_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 56,750,000 | 56,250,000 | 56,850,000 | 3 |
| A2 | 47,800,000 | 43,750,000 | 49,350,000 | 3 |
| A4 | 64,450,000 | 62,650,000 | 65,000,000 | 3 |
| A4.Ax | 65,050,000 | 64,700,000 | 65,200,000 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 56,800,000 | 56,900,000 | 56,850,000 |
| A1 / a1-02 | 56,800,000 | 56,700,000 | 56,750,000 |
| A1 / a1-03 | 56,400,000 | 56,100,000 | 56,250,000 |
| A2 / a2-01 | 43,800,000 | 43,700,000 | 43,750,000 |
| A2 / a2-02 | 49,600,000 | 49,100,000 | 49,350,000 |
| A2 / a2-03 | 49,300,000 | 46,300,000 | 47,800,000 |
| A4 / a4-01 | 64,700,000 | 64,200,000 | 64,450,000 |
| A4 / a4-02 | 62,900,000 | 62,400,000 | 62,650,000 |
| A4 / a4-03 | 65,099,999.99999999 | 64,900,000.00000001 | 65,000,000 |
| A4.Ax / a4-ax-01 | 64,599,999.99999999 | 64,800,000 | 64,700,000 |
| A4.Ax / a4-ax-02 | 65,300,000 | 64,800,000 | 65,050,000 |
| A4.Ax / a4-ax-03 | 65,000,000 | 65,400,000.00000001 | 65,200,000 |

</details>

## Single-Core / Photo Library / score

Photo Library exercises photo-library processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Photo Library / score — VM variation](charts/details/gb7_single_105_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 982.5 | 977 | 984 | 3 |
| A2 | 815.5 | 759 | 839.5 | 3 |
| A4 | 1,121 | 1,101.5 | 1,122 | 3 |
| A4.Ax | 1,128 | 1,124 | 1,130 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 985 | 983 | 984 |
| A1 / a1-02 | 984 | 981 | 982.5 |
| A1 / a1-03 | 978 | 976 | 977 |
| A2 / a2-01 | 757 | 761 | 759 |
| A2 / a2-02 | 840 | 839 | 839.5 |
| A2 / a2-03 | 837 | 794 | 815.5 |
| A4 / a4-01 | 1,124 | 1,120 | 1,122 |
| A4 / a4-02 | 1,099 | 1,104 | 1,101.5 |
| A4 / a4-03 | 1,124 | 1,118 | 1,121 |
| A4.Ax / a4-ax-01 | 1,123 | 1,133 | 1,128 |
| A4.Ax / a4-ax-02 | 1,124 | 1,136 | 1,130 |
| A4.Ax / a4-ax-03 | 1,123 | 1,125 | 1,124 |

</details>

## Single-Core / Photo Library / throughput

Photo Library exercises photo-library processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Photo Library / throughput — VM variation](charts/details/gb7_single_105_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 3.365 | 3.3449999999999998 | 3.37 | 3 |
| A2 | 2.795 | 2.5999999999999996 | 2.875 | 3 |
| A4 | 3.84 | 3.775 | 3.8449999999999998 | 3 |
| A4.Ax | 3.865 | 3.855 | 3.87 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 3.37 | 3.37 | 3.37 |
| A1 / a1-02 | 3.37 | 3.36 | 3.365 |
| A1 / a1-03 | 3.35 | 3.34 | 3.3449999999999998 |
| A2 / a2-01 | 2.59 | 2.61 | 2.5999999999999996 |
| A2 / a2-02 | 2.88 | 2.87 | 2.875 |
| A2 / a2-03 | 2.87 | 2.72 | 2.795 |
| A4 / a4-01 | 3.85 | 3.84 | 3.8449999999999998 |
| A4 / a4-02 | 3.77 | 3.78 | 3.775 |
| A4 / a4-03 | 3.85 | 3.83 | 3.84 |
| A4.Ax / a4-ax-01 | 3.85 | 3.88 | 3.865 |
| A4.Ax / a4-ax-02 | 3.85 | 3.89 | 3.87 |
| A4.Ax / a4-ax-03 | 3.85 | 3.86 | 3.855 |

</details>

## Single-Core / Clang / score

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Relative score; higher is better.

![Single-Core / Clang / score — VM variation](charts/details/gb7_single_201_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,051.5 | 1,010 | 1,064.5 | 3 |
| A2 | 1,188.5 | 1,000.5 | 1,248.5 | 3 |
| A4 | 1,560.5 | 1,511.5 | 1,570 | 3 |
| A4.Ax | 1,584.5 | 1,573 | 1,585 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,066 | 1,063 | 1,064.5 |
| A1 / a1-02 | 1,063 | 1,040 | 1,051.5 |
| A1 / a1-03 | 1,005 | 1,015 | 1,010 |
| A2 / a2-01 | 1,003 | 998 | 1,000.5 |
| A2 / a2-02 | 1,248 | 1,249 | 1,248.5 |
| A2 / a2-03 | 1,201 | 1,176 | 1,188.5 |
| A4 / a4-01 | 1,576 | 1,564 | 1,570 |
| A4 / a4-02 | 1,519 | 1,504 | 1,511.5 |
| A4 / a4-03 | 1,564 | 1,557 | 1,560.5 |
| A4.Ax / a4-ax-01 | 1,579 | 1,590 | 1,584.5 |
| A4.Ax / a4-ax-02 | 1,588 | 1,582 | 1,585 |
| A4.Ax / a4-ax-03 | 1,572 | 1,574 | 1,573 |

</details>

## Single-Core / Clang / throughput

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Clang / throughput — VM variation](charts/details/gb7_single_201_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 5,690 | 5,460 | 5,760 | 3 |
| A2 | 6,430 | 5,410 | 6,755 | 3 |
| A4 | 8,440 | 8,180 | 8,495 | 3 |
| A4.Ax | 8,570 | 8,505 | 8,575 | 3 |

Unit: lines/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 5,770 | 5,750 | 5,760 |
| A1 / a1-02 | 5,750 | 5,630 | 5,690 |
| A1 / a1-03 | 5,430 | 5,490 | 5,460 |
| A2 / a2-01 | 5,420 | 5,400 | 5,410 |
| A2 / a2-02 | 6,750 | 6,760 | 6,755 |
| A2 / a2-03 | 6,500 | 6,360 | 6,430 |
| A4 / a4-01 | 8,530 | 8,460 | 8,495 |
| A4 / a4-02 | 8,220 | 8,140.000000000001 | 8,180 |
| A4 / a4-03 | 8,460 | 8,420 | 8,440 |
| A4.Ax / a4-ax-01 | 8,540 | 8,600 | 8,570 |
| A4.Ax / a4-ax-02 | 8,590 | 8,560 | 8,575 |
| A4.Ax / a4-ax-03 | 8,500 | 8,510 | 8,505 |

</details>

## Single-Core / Text Processing / score

Text Processing exercises document/text transformations. Single-thread execution. Relative score; higher is better.

![Single-Core / Text Processing / score — VM variation](charts/details/gb7_single_202_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 986 | 962.5 | 987 | 3 |
| A2 | 1,029.5 | 930 | 1,043.5 | 3 |
| A4 | 1,319 | 1,297 | 1,319 | 3 |
| A4.Ax | 1,323.5 | 1,321.5 | 1,323.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 988 | 986 | 987 |
| A1 / a1-02 | 991 | 981 | 986 |
| A1 / a1-03 | 963 | 962 | 962.5 |
| A2 / a2-01 | 930 | 930 | 930 |
| A2 / a2-02 | 1,046 | 1,041 | 1,043.5 |
| A2 / a2-03 | 1,037 | 1,022 | 1,029.5 |
| A4 / a4-01 | 1,323 | 1,315 | 1,319 |
| A4 / a4-02 | 1,292 | 1,302 | 1,297 |
| A4 / a4-03 | 1,322 | 1,316 | 1,319 |
| A4.Ax / a4-ax-01 | 1,328 | 1,319 | 1,323.5 |
| A4.Ax / a4-ax-02 | 1,328 | 1,319 | 1,323.5 |
| A4.Ax / a4-ax-03 | 1,318 | 1,325 | 1,321.5 |

</details>

## Single-Core / Text Processing / throughput

Text Processing exercises document/text transformations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Text Processing / throughput — VM variation](charts/details/gb7_single_202_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 58.2 | 56.75 | 58.25 | 3 |
| A2 | 60.75 | 54.8 | 61.55 | 3 |
| A4 | 77.85 | 76.5 | 77.85 | 3 |
| A4.Ax | 78.1 | 77.94999999999999 | 78.1 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 58.3 | 58.2 | 58.25 |
| A1 / a1-02 | 58.5 | 57.9 | 58.2 |
| A1 / a1-03 | 56.8 | 56.7 | 56.75 |
| A2 / a2-01 | 54.8 | 54.8 | 54.8 |
| A2 / a2-02 | 61.7 | 61.4 | 61.55 |
| A2 / a2-03 | 61.2 | 60.3 | 60.75 |
| A4 / a4-01 | 78.1 | 77.6 | 77.85 |
| A4 / a4-02 | 76.2 | 76.8 | 76.5 |
| A4 / a4-03 | 78 | 77.7 | 77.85 |
| A4.Ax / a4-ax-01 | 78.4 | 77.8 | 78.1 |
| A4.Ax / a4-ax-02 | 78.4 | 77.8 | 78.1 |
| A4.Ax / a4-ax-03 | 77.8 | 78.1 | 77.94999999999999 |

</details>

## Single-Core / Asset Compression / score

Asset Compression exercises compression of application assets. Single-thread execution. Relative score; higher is better.

![Single-Core / Asset Compression / score — VM variation](charts/details/gb7_single_203_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,079.5 | 1,073 | 1,081.5 | 3 |
| A2 | 896 | 882.5 | 896.5 | 3 |
| A4 | 1,107.5 | 1,101.5 | 1,108.5 | 3 |
| A4.Ax | 1,104.5 | 1,103.5 | 1,107 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,081 | 1,082 | 1,081.5 |
| A1 / a1-02 | 1,079 | 1,080 | 1,079.5 |
| A1 / a1-03 | 1,071 | 1,075 | 1,073 |
| A2 / a2-01 | 886 | 879 | 882.5 |
| A2 / a2-02 | 897 | 895 | 896 |
| A2 / a2-03 | 898 | 895 | 896.5 |
| A4 / a4-01 | 1,107 | 1,108 | 1,107.5 |
| A4 / a4-02 | 1,104 | 1,099 | 1,101.5 |
| A4 / a4-03 | 1,107 | 1,110 | 1,108.5 |
| A4.Ax / a4-ax-01 | 1,099 | 1,108 | 1,103.5 |
| A4.Ax / a4-ax-02 | 1,111 | 1,103 | 1,107 |
| A4.Ax / a4-ax-03 | 1,100 | 1,109 | 1,104.5 |

</details>

## Single-Core / Asset Compression / throughput

Asset Compression exercises compression of application assets. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Asset Compression / throughput — VM variation](charts/details/gb7_single_203_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 24,000,000 | 23,850,000 | 24,000,000 | 3 |
| A2 | 19,900,000 | 19,600,000 | 19,900,000 | 3 |
| A4 | 24,600,000 | 24,450,000 | 24,650,000 | 3 |
| A4.Ax | 24,500,000 | 24,500,000 | 24,600,000 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 24,000,000 | 24,000,000 | 24,000,000 |
| A1 / a1-02 | 24,000,000 | 24,000,000 | 24,000,000 |
| A1 / a1-03 | 23,800,000 | 23,900,000 | 23,850,000 |
| A2 / a2-01 | 19,700,000 | 19,500,000 | 19,600,000 |
| A2 / a2-02 | 19,900,000 | 19,900,000 | 19,900,000 |
| A2 / a2-03 | 19,900,000 | 19,900,000 | 19,900,000 |
| A4 / a4-01 | 24,600,000 | 24,600,000 | 24,600,000 |
| A4 / a4-02 | 24,500,000 | 24,400,000 | 24,450,000 |
| A4 / a4-03 | 24,600,000 | 24,700,000 | 24,650,000 |
| A4.Ax / a4-ax-01 | 24,400,000 | 24,600,000 | 24,500,000 |
| A4.Ax / a4-ax-02 | 24,700,000 | 24,500,000 | 24,600,000 |
| A4.Ax / a4-ax-03 | 24,400,000 | 24,600,000 | 24,500,000 |

</details>

## Single-Core / HDR / score

HDR exercises high-dynamic-range image processing. Single-thread execution. Relative score; higher is better.

![Single-Core / HDR / score — VM variation](charts/details/gb7_single_403_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 911.5 | 898.5 | 916.5 | 3 |
| A2 | 552 | 441.5 | 578 | 3 |
| A4 | 735.5 | 675 | 746 | 3 |
| A4.Ax | 750.5 | 745 | 753 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 914 | 919 | 916.5 |
| A1 / a1-02 | 914 | 909 | 911.5 |
| A1 / a1-03 | 898 | 899 | 898.5 |
| A2 / a2-01 | 457 | 426 | 441.5 |
| A2 / a2-02 | 572 | 584 | 578 |
| A2 / a2-03 | 566 | 538 | 552 |
| A4 / a4-01 | 739 | 732 | 735.5 |
| A4 / a4-02 | 682 | 668 | 675 |
| A4 / a4-03 | 746 | 746 | 746 |
| A4.Ax / a4-ax-01 | 748 | 753 | 750.5 |
| A4.Ax / a4-ax-02 | 753 | 753 | 753 |
| A4.Ax / a4-ax-03 | 741 | 749 | 745 |

</details>

## Single-Core / HDR / throughput

HDR exercises high-dynamic-range image processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / HDR / throughput — VM variation](charts/details/gb7_single_403_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 55,100,000 | 54,300,000 | 55,350,000 | 3 |
| A2 | 33,350,000 | 26,650,000 | 34,950,000 | 3 |
| A4 | 44,450,000 | 40,800,000 | 45,100,000 | 3 |
| A4.Ax | 45,350,000 | 45,050,000 | 45,500,000 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 55,200,000 | 55,500,000 | 55,350,000 |
| A1 / a1-02 | 55,300,000 | 54,900,000 | 55,100,000 |
| A1 / a1-03 | 54,300,000 | 54,300,000 | 54,300,000 |
| A2 / a2-01 | 27,600,000 | 25,700,000 | 26,650,000 |
| A2 / a2-02 | 34,600,000 | 35,300,000 | 34,950,000 |
| A2 / a2-03 | 34,200,000 | 32,500,000 | 33,350,000 |
| A4 / a4-01 | 44,700,000 | 44,200,000 | 44,450,000 |
| A4 / a4-02 | 41,200,000 | 40,400,000 | 40,800,000 |
| A4 / a4-03 | 45,100,000 | 45,100,000 | 45,100,000 |
| A4.Ax / a4-ax-01 | 45,200,000 | 45,500,000 | 45,350,000 |
| A4.Ax / a4-ax-02 | 45,500,000 | 45,500,000 | 45,500,000 |
| A4.Ax / a4-ax-03 | 44,800,000 | 45,300,000 | 45,050,000 |

</details>

## Single-Core / Photo Editor / score

Photo Editor exercises image-editing operations. Single-thread execution. Relative score; higher is better.

![Single-Core / Photo Editor / score — VM variation](charts/details/gb7_single_404_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 607.5 | 603.5 | 611.5 | 3 |
| A2 | 470.5 | 428.5 | 512.5 | 3 |
| A4 | 620 | 612 | 631 | 3 |
| A4.Ax | 632 | 631.5 | 634 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 611 | 612 | 611.5 |
| A1 / a1-02 | 607 | 608 | 607.5 |
| A1 / a1-03 | 605 | 602 | 603.5 |
| A2 / a2-01 | 426 | 431 | 428.5 |
| A2 / a2-02 | 511 | 514 | 512.5 |
| A2 / a2-03 | 508 | 433 | 470.5 |
| A4 / a4-01 | 627 | 635 | 631 |
| A4 / a4-02 | 612 | 612 | 612 |
| A4 / a4-03 | 618 | 622 | 620 |
| A4.Ax / a4-ax-01 | 629 | 634 | 631.5 |
| A4.Ax / a4-ax-02 | 633 | 635 | 634 |
| A4.Ax / a4-ax-03 | 633 | 631 | 632 |

</details>

## Single-Core / Photo Editor / throughput

Photo Editor exercises image-editing operations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Photo Editor / throughput — VM variation](charts/details/gb7_single_404_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 11.2 | 11.1 | 11.2 | 3 |
| A2 | 8.64 | 7.885 | 9.42 | 3 |
| A4 | 11.350000000000001 | 11.2 | 11.6 | 3 |
| A4.Ax | 11.649999999999999 | 11.6 | 11.649999999999999 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 11.2 | 11.2 | 11.2 |
| A1 / a1-02 | 11.2 | 11.2 | 11.2 |
| A1 / a1-03 | 11.1 | 11.1 | 11.1 |
| A2 / a2-01 | 7.84 | 7.93 | 7.885 |
| A2 / a2-02 | 9.39 | 9.45 | 9.42 |
| A2 / a2-03 | 9.33 | 7.95 | 8.64 |
| A4 / a4-01 | 11.5 | 11.7 | 11.6 |
| A4 / a4-02 | 11.2 | 11.2 | 11.2 |
| A4 / a4-03 | 11.3 | 11.4 | 11.350000000000001 |
| A4.Ax / a4-ax-01 | 11.6 | 11.7 | 11.649999999999999 |
| A4.Ax / a4-ax-02 | 11.6 | 11.7 | 11.649999999999999 |
| A4.Ax / a4-ax-03 | 11.6 | 11.6 | 11.6 |

</details>

## Single-Core / Ray Tracer / score

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Ray Tracer / score — VM variation](charts/details/gb7_single_501_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,054.5 | 1,014 | 1,064 | 3 |
| A2 | 761.5 | 635 | 796.5 | 3 |
| A4 | 1,014 | 945.5 | 1,030.5 | 3 |
| A4.Ax | 1,042.5 | 1,032.5 | 1,046 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,054 | 1,074 | 1,064 |
| A1 / a1-02 | 1,072 | 1,037 | 1,054.5 |
| A1 / a1-03 | 1,018 | 1,010 | 1,014 |
| A2 / a2-01 | 632 | 638 | 635 |
| A2 / a2-02 | 795 | 798 | 796.5 |
| A2 / a2-03 | 775 | 748 | 761.5 |
| A4 / a4-01 | 1,026 | 1,002 | 1,014 |
| A4 / a4-02 | 956 | 935 | 945.5 |
| A4 / a4-03 | 1,026 | 1,035 | 1,030.5 |
| A4.Ax / a4-ax-01 | 1,044 | 1,048 | 1,046 |
| A4.Ax / a4-ax-02 | 1,044 | 1,041 | 1,042.5 |
| A4.Ax / a4-ax-03 | 1,015 | 1,050 | 1,032.5 |

</details>

## Single-Core / Ray Tracer / throughput

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Ray Tracer / throughput — VM variation](charts/details/gb7_single_501_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 296,250 | 284,850 | 298,900 | 3 |
| A2 | 213,850 | 178,400 | 223,700 | 3 |
| A4 | 284,900 | 265,500 | 289,400 | 3 |
| A4.Ax | 292,800 | 290,150 | 293,700 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 296,000 | 301,800 | 298,900 |
| A1 / a1-02 | 301,100 | 291,400 | 296,250 |
| A1 / a1-03 | 286,100 | 283,600 | 284,850 |
| A2 / a2-01 | 177,500 | 179,300 | 178,400 |
| A2 / a2-02 | 223,300 | 224,100 | 223,700 |
| A2 / a2-03 | 217,600 | 210,100 | 213,850 |
| A4 / a4-01 | 288,300 | 281,500 | 284,900 |
| A4 / a4-02 | 268,400 | 262,600 | 265,500 |
| A4 / a4-03 | 288,100 | 290,700 | 289,400 |
| A4.Ax / a4-ax-01 | 293,100 | 294,300 | 293,700 |
| A4.Ax / a4-ax-02 | 293,100 | 292,500 | 292,800 |
| A4.Ax / a4-ax-03 | 285,200 | 295,100 | 290,150 |

</details>

## Single-Core / Structure from Motion / score

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Structure from Motion / score — VM variation](charts/details/gb7_single_502_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,057 | 1,030.5 | 1,077 | 3 |
| A2 | 860.5 | 683.5 | 891 | 3 |
| A4 | 1,110 | 1,076 | 1,120.5 | 3 |
| A4.Ax | 1,137 | 1,132.5 | 1,147 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,072 | 1,082 | 1,077 |
| A1 / a1-02 | 1,064 | 1,050 | 1,057 |
| A1 / a1-03 | 1,024 | 1,037 | 1,030.5 |
| A2 / a2-01 | 685 | 682 | 683.5 |
| A2 / a2-02 | 894 | 888 | 891 |
| A2 / a2-03 | 887 | 834 | 860.5 |
| A4 / a4-01 | 1,108 | 1,112 | 1,110 |
| A4 / a4-02 | 1,089 | 1,063 | 1,076 |
| A4 / a4-03 | 1,121 | 1,120 | 1,120.5 |
| A4.Ax / a4-ax-01 | 1,143 | 1,131 | 1,137 |
| A4.Ax / a4-ax-02 | 1,152 | 1,142 | 1,147 |
| A4.Ax / a4-ax-03 | 1,134 | 1,131 | 1,132.5 |

</details>

## Single-Core / Structure from Motion / throughput

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Structure from Motion / throughput — VM variation](charts/details/gb7_single_502_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 19,100 | 18,600 | 19,500 | 3 |
| A2 | 15,550 | 12,350 | 16,150 | 3 |
| A4 | 20,050 | 19,450 | 20,250 | 3 |
| A4.Ax | 20,550 | 20,500 | 20,700 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 19,400 | 19,600 | 19,500 |
| A1 / a1-02 | 19,200 | 19,000 | 19,100 |
| A1 / a1-03 | 18,500 | 18,700 | 18,600 |
| A2 / a2-01 | 12,400 | 12,300 | 12,350 |
| A2 / a2-02 | 16,200 | 16,100.000000000002 | 16,150 |
| A2 / a2-03 | 16,000 | 15,100 | 15,550 |
| A4 / a4-01 | 20,000 | 20,100 | 20,050 |
| A4 / a4-02 | 19,700 | 19,200 | 19,450 |
| A4 / a4-03 | 20,300 | 20,200 | 20,250 |
| A4.Ax / a4-ax-01 | 20,700 | 20,400 | 20,550 |
| A4.Ax / a4-ax-02 | 20,800 | 20,600 | 20,700 |
| A4.Ax / a4-ax-03 | 20,500 | 20,500 | 20,500 |

</details>

## Single-Core / Game Physics / score

Game Physics exercises a physics-simulation workload. Single-thread execution. Relative score; higher is better.

![Single-Core / Game Physics / score — VM variation](charts/details/gb7_single_603_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,026 | 971 | 1,040 | 3 |
| A2 | 602.5 | 314 | 616 | 3 |
| A4 | 776.5 | 748 | 797.5 | 3 |
| A4.Ax | 794 | 792 | 815 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,049 | 1,031 | 1,040 |
| A1 / a1-02 | 1,034 | 1,018 | 1,026 |
| A1 / a1-03 | 969 | 973 | 971 |
| A2 / a2-01 | 316 | 312 | 314 |
| A2 / a2-02 | 617 | 615 | 616 |
| A2 / a2-03 | 610 | 595 | 602.5 |
| A4 / a4-01 | 797 | 798 | 797.5 |
| A4 / a4-02 | 762 | 734 | 748 |
| A4 / a4-03 | 777 | 776 | 776.5 |
| A4.Ax / a4-ax-01 | 798 | 790 | 794 |
| A4.Ax / a4-ax-02 | 819 | 811 | 815 |
| A4.Ax / a4-ax-03 | 794 | 790 | 792 |

</details>

## Single-Core / Game Physics / throughput

Game Physics exercises a physics-simulation workload. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Game Physics / throughput — VM variation](charts/details/gb7_single_603_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 41.5 | 39.3 | 42.05 | 3 |
| A2 | 24.4 | 12.7 | 24.95 | 3 |
| A4 | 31.4 | 30.25 | 32.25 | 3 |
| A4.Ax | 32.099999999999994 | 32 | 32.95 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 42.4 | 41.7 | 42.05 |
| A1 / a1-02 | 41.8 | 41.2 | 41.5 |
| A1 / a1-03 | 39.2 | 39.4 | 39.3 |
| A2 / a2-01 | 12.8 | 12.6 | 12.7 |
| A2 / a2-02 | 25 | 24.9 | 24.95 |
| A2 / a2-03 | 24.7 | 24.1 | 24.4 |
| A4 / a4-01 | 32.2 | 32.3 | 32.25 |
| A4 / a4-02 | 30.8 | 29.7 | 30.25 |
| A4 / a4-03 | 31.4 | 31.4 | 31.4 |
| A4.Ax / a4-ax-01 | 32.3 | 31.9 | 32.099999999999994 |
| A4.Ax / a4-ax-02 | 33.1 | 32.8 | 32.95 |
| A4.Ax / a4-ax-03 | 32.1 | 31.9 | 32 |

</details>

## Single-Core / Video Encoder / score

Video Encoder exercises CPU video encoding. Single-thread execution. Relative score; higher is better.

![Single-Core / Video Encoder / score — VM variation](charts/details/gb7_single_701_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 869.5 | 835 | 873.5 | 3 |
| A2 | 889.5 | 748 | 925.5 | 3 |
| A4 | 1,216 | 1,113 | 1,224 | 3 |
| A4.Ax | 1,241 | 1,230.5 | 1,250.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 869 | 878 | 873.5 |
| A1 / a1-02 | 871 | 868 | 869.5 |
| A1 / a1-03 | 831 | 839 | 835 |
| A2 / a2-01 | 739 | 757 | 748 |
| A2 / a2-02 | 927 | 924 | 925.5 |
| A2 / a2-03 | 907 | 872 | 889.5 |
| A4 / a4-01 | 1,228 | 1,220 | 1,224 |
| A4 / a4-02 | 1,131 | 1,095 | 1,113 |
| A4 / a4-03 | 1,214 | 1,218 | 1,216 |
| A4.Ax / a4-ax-01 | 1,235 | 1,247 | 1,241 |
| A4.Ax / a4-ax-02 | 1,244 | 1,257 | 1,250.5 |
| A4.Ax / a4-ax-03 | 1,214 | 1,247 | 1,230.5 |

</details>

## Single-Core / Video Encoder / throughput

Video Encoder exercises CPU video encoding. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Video Encoder / throughput — VM variation](charts/details/gb7_single_701_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 31.65 | 30.35 | 31.75 | 3 |
| A2 | 32.35 | 27.2 | 33.650000000000006 | 3 |
| A4 | 44.25 | 40.45 | 44.55 | 3 |
| A4.Ax | 45.15 | 44.8 | 45.5 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 31.6 | 31.9 | 31.75 |
| A1 / a1-02 | 31.7 | 31.6 | 31.65 |
| A1 / a1-03 | 30.2 | 30.5 | 30.35 |
| A2 / a2-01 | 26.9 | 27.5 | 27.2 |
| A2 / a2-02 | 33.7 | 33.6 | 33.650000000000006 |
| A2 / a2-03 | 33 | 31.7 | 32.35 |
| A4 / a4-01 | 44.7 | 44.4 | 44.55 |
| A4 / a4-02 | 41.1 | 39.8 | 40.45 |
| A4 / a4-03 | 44.2 | 44.3 | 44.25 |
| A4.Ax / a4-ax-01 | 44.9 | 45.4 | 45.15 |
| A4.Ax / a4-ax-02 | 45.3 | 45.7 | 45.5 |
| A4.Ax / a4-ax-03 | 44.2 | 45.4 | 44.8 |

</details>

## Single-Core / Audio Encoder / score

Audio Encoder exercises CPU audio encoding. Single-thread execution. Relative score; higher is better.

![Single-Core / Audio Encoder / score — VM variation](charts/details/gb7_single_702_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,110.5 | 1,110 | 1,111.5 | 3 |
| A2 | 696 | 686 | 696 | 3 |
| A4 | 851.5 | 850 | 851.5 | 3 |
| A4.Ax | 852.5 | 852 | 852.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,110 | 1,111 | 1,110.5 |
| A1 / a1-02 | 1,112 | 1,111 | 1,111.5 |
| A1 / a1-03 | 1,112 | 1,108 | 1,110 |
| A2 / a2-01 | 684 | 688 | 686 |
| A2 / a2-02 | 696 | 696 | 696 |
| A2 / a2-03 | 696 | 696 | 696 |
| A4 / a4-01 | 852 | 851 | 851.5 |
| A4 / a4-02 | 851 | 849 | 850 |
| A4 / a4-03 | 852 | 851 | 851.5 |
| A4.Ax / a4-ax-01 | 853 | 852 | 852.5 |
| A4.Ax / a4-ax-02 | 852 | 852 | 852 |
| A4.Ax / a4-ax-03 | 852 | 853 | 852.5 |

</details>

## Single-Core / Audio Encoder / throughput

Audio Encoder exercises CPU audio encoding. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Audio Encoder / throughput — VM variation](charts/details/gb7_single_702_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 1,550,000 | 1,545,000 | 1,550,000 | 3 |
| A2 | 968,450 | 954,800 | 968,600 | 3 |
| A4 | 1,185,000 | 1,180,000 | 1,190,000 | 3 |
| A4.Ax | 1,190,000 | 1,190,000 | 1,190,000 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 1,550,000 | 1,550,000 | 1,550,000 |
| A1 / a1-02 | 1,550,000 | 1,550,000 | 1,550,000 |
| A1 / a1-03 | 1,550,000 | 1,540,000 | 1,545,000 |
| A2 / a2-01 | 952,500 | 957,100 | 954,800 |
| A2 / a2-02 | 968,300 | 968,600 | 968,450 |
| A2 / a2-03 | 968,600 | 968,600 | 968,600 |
| A4 / a4-01 | 1,190,000 | 1,180,000 | 1,185,000 |
| A4 / a4-02 | 1,180,000 | 1,180,000 | 1,180,000 |
| A4 / a4-03 | 1,190,000 | 1,190,000 | 1,190,000 |
| A4.Ax / a4-ax-01 | 1,190,000 | 1,190,000 | 1,190,000 |
| A4.Ax / a4-ax-02 | 1,190,000 | 1,190,000 | 1,190,000 |
| A4.Ax / a4-ax-03 | 1,190,000 | 1,190,000 | 1,190,000 |

</details>

## Single-Core / Video Player / score

Video Player exercises video playback/processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Video Player / score — VM variation](charts/details/gb7_single_703_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 759 | 733 | 772.5 | 3 |
| A2 | 688 | 515 | 723 | 3 |
| A4 | 905 | 865 | 908 | 3 |
| A4.Ax | 921 | 920.5 | 932.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 772 | 773 | 772.5 |
| A1 / a1-02 | 764 | 754 | 759 |
| A1 / a1-03 | 732 | 734 | 733 |
| A2 / a2-01 | 519 | 511 | 515 |
| A2 / a2-02 | 724 | 722 | 723 |
| A2 / a2-03 | 714 | 662 | 688 |
| A4 / a4-01 | 915 | 895 | 905 |
| A4 / a4-02 | 873 | 857 | 865 |
| A4 / a4-03 | 910 | 906 | 908 |
| A4.Ax / a4-ax-01 | 921 | 921 | 921 |
| A4.Ax / a4-ax-02 | 937 | 928 | 932.5 |
| A4.Ax / a4-ax-03 | 914 | 927 | 920.5 |

</details>

## Single-Core / Video Player / throughput

Video Player exercises video playback/processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Video Player / throughput — VM variation](charts/details/gb7_single_703_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| A1 | 80.2 | 77.5 | 81.65 | 3 |
| A2 | 72.7 | 54.4 | 76.4 | 3 |
| A4 | 95.65 | 91.4 | 96 | 3 |
| A4.Ax | 97.35 | 97.35 | 98.55 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| A1 / a1-01 | 81.6 | 81.7 | 81.65 |
| A1 / a1-02 | 80.7 | 79.7 | 80.2 |
| A1 / a1-03 | 77.4 | 77.6 | 77.5 |
| A2 / a2-01 | 54.8 | 54 | 54.4 |
| A2 / a2-02 | 76.5 | 76.3 | 76.4 |
| A2 / a2-03 | 75.4 | 70 | 72.7 |
| A4 / a4-01 | 96.7 | 94.6 | 95.65 |
| A4 / a4-02 | 92.3 | 90.5 | 91.4 |
| A4 / a4-03 | 96.2 | 95.8 | 96 |
| A4.Ax / a4-ax-01 | 97.3 | 97.4 | 97.35 |
| A4.Ax / a4-ax-02 | 99 | 98.1 | 98.55 |
| A4.Ax / a4-ax-03 | 96.7 | 98 | 97.35 |

</details>

## Unavailable native-only diagnostics

The 24 internal Geekbench workload runtimes (16 Single-Core and 8 Multi-Core) are N/A in the Arm Browser source. They are not zero and are not inferred from scores or rounded throughput. All 24 workload scores and published rates are included above.
