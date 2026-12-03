# AMD detailed results

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

[Single-Core overall](README.md#single-core-overall) | [Multi-Core overall](README.md#multi-core-overall) | [Client report](README.md) | [Migration guide](MIGRATION.md)

## Methodology

2 measured runs per VM, no excluded whole-suite warmup. Shape values are the median of three VM medians.

Two measured suite passes (iterations 0 and 1), with passive settling/cooldown and no excluded whole-suite warmup. Internal tool timing loops remain part of the tool protocol. With two runs, the per-VM median is their arithmetic mean. Repeated runs are not independent VMs; the independent sample size is three VMs per shape.

Charts below show the shape aggregate, three VM-median points and their min/max range. This range is not a confidence interval. Precise tables include both runs so large run differences remain visible. Missing metrics stay N/A. A checksum/collection validation confirms evidence integrity, not the statistical stability of a performance difference.

All shapes in this report were measured in Frankfurt (eu-frankfurt-1). The detailed page retains the actual AD/FD placements.

sysbench searches primes up to 20,000 for 60 seconds at 1/8 threads. STREAM uses three 1-GiB double arrays, 20 internal timings, native compilation and 1/8 threads; its first internal timing is excluded by STREAM. Geekbench 7.1.0 has 16 Single-Core and 8 Multi-Core workload scores. Raw guest configuration, tool/source hashes, identity and imported Browser pages were revalidated offline for this release.

The Arm Browser exposes workload scores and rounded rates, but not the native internal runtimes. Native x86 exports retain those additional diagnostics. The benchmark cgroup memory limit was 28 GiB; original collection checks reject memory-limit events. No fio, Redis, network or storage measurements are included.

## Placements

| Shape | VM | Region | AD | FD |
| :--- | :--- | :--- | :--- | :--- |
| E3 | e3-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| E3 | e3-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| E3 | e3-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| E4 | e4-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| E4 | e4-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| E4 | e4-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| E5 | e5-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| E5 | e5-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| E5 | e5-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| E6 | e6-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| E6 | e6-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| E6 | e6-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| E6.Ax | e6-ax-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| E6.Ax | e6-ax-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| E6.Ax | e6-ax-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |

## Observed environment limitations

No additional limitation recorded by the guest validator.

## All available metrics

## Single-Core Overall Score

Geekbench Single-Core combines its single-thread workload scores. Use it as a broad CPU responsiveness proxy; higher is better.

![Single-Core Overall Score — VM variation](charts/details/single_core_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,301 | 1,288.5 | 1,305 | 3 |
| E4 | 1,434.5 | 1,424 | 1,445.5 | 3 |
| E5 | 1,780.5 | 1,766 | 1,789.5 | 3 |
| E6 | 2,295.5 | 2,280.5 | 2,321.5 | 3 |
| E6.Ax | 2,359 | 2,328.5 | 2,364.5 | 3 |

Unit: Score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,304 | 1,306 | 1,305 |
| E3 / e3-02 | 1,300 | 1,302 | 1,301 |
| E3 / e3-03 | 1,294 | 1,283 | 1,288.5 |
| E4 / e4-01 | 1,421 | 1,427 | 1,424 |
| E4 / e4-02 | 1,430 | 1,439 | 1,434.5 |
| E4 / e4-03 | 1,448 | 1,443 | 1,445.5 |
| E5 / e5-01 | 1,791 | 1,788 | 1,789.5 |
| E5 / e5-02 | 1,784 | 1,777 | 1,780.5 |
| E5 / e5-03 | 1,770 | 1,762 | 1,766 |
| E6 / e6-01 | 2,308 | 2,283 | 2,295.5 |
| E6 / e6-02 | 2,293 | 2,268 | 2,280.5 |
| E6 / e6-03 | 2,326 | 2,317 | 2,321.5 |
| E6.Ax / e6-ax-01 | 2,302 | 2,355 | 2,328.5 |
| E6.Ax / e6-ax-02 | 2,361 | 2,368 | 2,364.5 |
| E6.Ax / e6-ax-03 | 2,356 | 2,362 | 2,359 |

</details>

## Multi-Core Overall Score

Geekbench Multi-Core combines the parallel workloads across the exposed CPUs. It is a parallel-compute proxy, not a promise of application scaling; higher is better.

![Multi-Core Overall Score — VM variation](charts/details/multi_core_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 5,501.5 | 5,494 | 5,668.5 | 3 |
| E4 | 6,184.5 | 6,175 | 6,187.5 | 3 |
| E5 | 8,005.5 | 7,902.5 | 8,057 | 3 |
| E6 | 10,257 | 10,081.5 | 10,785.5 | 3 |
| E6.Ax | 10,329.5 | 10,195 | 10,374 | 3 |

Unit: Score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 5,487 | 5,501 | 5,494 |
| E3 / e3-02 | 5,487 | 5,516 | 5,501.5 |
| E3 / e3-03 | 5,669 | 5,668 | 5,668.5 |
| E4 / e4-01 | 6,148 | 6,202 | 6,175 |
| E4 / e4-02 | 6,176 | 6,199 | 6,187.5 |
| E4 / e4-03 | 6,165 | 6,204 | 6,184.5 |
| E5 / e5-01 | 8,078 | 8,036 | 8,057 |
| E5 / e5-02 | 7,813 | 7,992 | 7,902.5 |
| E5 / e5-03 | 7,949 | 8,062 | 8,005.5 |
| E6 / e6-01 | 10,789 | 10,782 | 10,785.5 |
| E6 / e6-02 | 10,057 | 10,106 | 10,081.5 |
| E6 / e6-03 | 10,223 | 10,291 | 10,257 |
| E6.Ax / e6-ax-01 | 10,006 | 10,384 | 10,195 |
| E6.Ax / e6-ax-02 | 10,338 | 10,410 | 10,374 |
| E6.Ax / e6-ax-03 | 10,362 | 10,297 | 10,329.5 |

</details>

## CPU throughput - 1 thread

sysbench searches for prime numbers up to 20,000 with 1 worker(s) for 60 seconds. Events/s measures synthetic integer-arithmetic throughput; higher is better.

![CPU throughput - 1 thread — VM variation](charts/details/sysbench_1t_events_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 633.515 | 633.2 | 634.105 | 3 |
| E4 | 1,437.505 | 1,436.415 | 1,438.9099999999999 | 3 |
| E5 | 1,632.83 | 1,632.585 | 1,634.5 | 3 |
| E6 | 1,922.5300000000002 | 1,920.46 | 1,923.405 | 3 |
| E6.Ax | 1,927.08 | 1,918.845 | 1,930.1100000000001 | 3 |

Unit: events/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 633.29 | 633.74 | 633.515 |
| E3 / e3-02 | 633.2 | 633.2 | 633.2 |
| E3 / e3-03 | 634.13 | 634.08 | 634.105 |
| E4 / e4-01 | 1,435.71 | 1,437.12 | 1,436.415 |
| E4 / e4-02 | 1,440.95 | 1,436.87 | 1,438.9099999999999 |
| E4 / e4-03 | 1,436.38 | 1,438.63 | 1,437.505 |
| E5 / e5-01 | 1,632.32 | 1,633.34 | 1,632.83 |
| E5 / e5-02 | 1,634.84 | 1,634.16 | 1,634.5 |
| E5 / e5-03 | 1,632.73 | 1,632.44 | 1,632.585 |
| E6 / e6-01 | 1,917.69 | 1,929.12 | 1,923.405 |
| E6 / e6-02 | 1,920.16 | 1,920.76 | 1,920.46 |
| E6 / e6-03 | 1,922.63 | 1,922.43 | 1,922.5300000000002 |
| E6.Ax / e6-ax-01 | 1,923.66 | 1,930.5 | 1,927.08 |
| E6.Ax / e6-ax-02 | 1,929.78 | 1,930.44 | 1,930.1100000000001 |
| E6.Ax / e6-ax-03 | 1,918.02 | 1,919.67 | 1,918.845 |

</details>

## CPU p95 latency - 1 thread

sysbench searches for prime numbers up to 20,000 with 1 worker(s) for 60 seconds. p95 is an event-latency percentile; lower is better. It is not application or network latency. Milliseconds are displayed as microseconds.

![CPU p95 latency - 1 thread — VM variation](charts/details/sysbench_1t_p95_ms.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,580 | 1,580 | 1,580 | 3 |
| E4 | 700 | 700 | 700 | 3 |
| E5 | 620 | 620 | 620 | 3 |
| E6 | 530 | 530 | 530 | 3 |
| E6.Ax | 530 | 525 | 530 | 3 |

Unit: us. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,580 | 1,580 | 1,580 |
| E3 / e3-02 | 1,580 | 1,580 | 1,580 |
| E3 / e3-03 | 1,580 | 1,580 | 1,580 |
| E4 / e4-01 | 700 | 700 | 700 |
| E4 / e4-02 | 700 | 700 | 700 |
| E4 / e4-03 | 700 | 700 | 700 |
| E5 / e5-01 | 620 | 620 | 620 |
| E5 / e5-02 | 620 | 620 | 620 |
| E5 / e5-03 | 620 | 620 | 620 |
| E6 / e6-01 | 530 | 530 | 530 |
| E6 / e6-02 | 530 | 530 | 530 |
| E6 / e6-03 | 530 | 530 | 530 |
| E6.Ax / e6-ax-01 | 530 | 530 | 530 |
| E6.Ax / e6-ax-02 | 520 | 530 | 525 |
| E6.Ax / e6-ax-03 | 530 | 530 | 530 |

</details>

## Copy - 1 thread

STREAM Copy (c = a) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Copy - 1 thread — VM variation](charts/details/stream_1t_copy_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 34,131.05 | 34,084.55 | 34,622.75 | 3 |
| E4 | 36,749.05 | 36,299.7 | 36,897.2 | 3 |
| E5 | 35,103.7 | 34,829.3 | 35,124.350000000006 | 3 |
| E6 | 47,547.3 | 46,934.4 | 47,562.75 | 3 |
| E6.Ax | 51,933.7 | 51,933.2 | 51,966.55 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 33,319.2 | 34,942.9 | 34,131.05 |
| E3 / e3-02 | 33,918.5 | 34,250.6 | 34,084.55 |
| E3 / e3-03 | 34,957.2 | 34,288.3 | 34,622.75 |
| E4 / e4-01 | 36,353.1 | 36,246.3 | 36,299.7 |
| E4 / e4-02 | 37,432.2 | 36,362.2 | 36,897.2 |
| E4 / e4-03 | 36,562.9 | 36,935.2 | 36,749.05 |
| E5 / e5-01 | 35,108 | 35,099.4 | 35,103.7 |
| E5 / e5-02 | 35,122.4 | 35,126.3 | 35,124.350000000006 |
| E5 / e5-03 | 35,078.7 | 34,579.9 | 34,829.3 |
| E6 / e6-01 | 47,560 | 47,565.5 | 47,562.75 |
| E6 / e6-02 | 46,900.5 | 46,968.3 | 46,934.4 |
| E6 / e6-03 | 47,413 | 47,681.6 | 47,547.3 |
| E6.Ax / e6-ax-01 | 51,865.4 | 52,001 | 51,933.2 |
| E6.Ax / e6-ax-02 | 51,969.5 | 51,897.9 | 51,933.7 |
| E6.Ax / e6-ax-03 | 51,925.8 | 52,007.3 | 51,966.55 |

</details>

## Scale - 1 thread

STREAM Scale (b = scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Scale - 1 thread — VM variation](charts/details/stream_1t_scale_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 17,040.6 | 16,840.800000000003 | 17,189.800000000003 | 3 |
| E4 | 22,732.800000000003 | 22,122.9 | 23,248.35 | 3 |
| E5 | 21,898 | 21,859.949999999997 | 21,929.25 | 3 |
| E6 | 44,191.55 | 44,163.2 | 44,708.899999999994 | 3 |
| E6.Ax | 47,006.75 | 46,980.05 | 47,043.35 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 16,806.2 | 16,875.4 | 16,840.800000000003 |
| E3 / e3-02 | 16,926.9 | 17,452.7 | 17,189.800000000003 |
| E3 / e3-03 | 17,011.1 | 17,070.1 | 17,040.6 |
| E4 / e4-01 | 22,155.7 | 22,090.1 | 22,122.9 |
| E4 / e4-02 | 22,772.4 | 22,693.2 | 22,732.800000000003 |
| E4 / e4-03 | 22,484.2 | 24,012.5 | 23,248.35 |
| E5 / e5-01 | 21,920 | 21,876 | 21,898 |
| E5 / e5-02 | 21,869.1 | 21,989.4 | 21,929.25 |
| E5 / e5-03 | 21,642.1 | 22,077.8 | 21,859.949999999997 |
| E6 / e6-01 | 44,275.1 | 44,108 | 44,191.55 |
| E6 / e6-02 | 44,163.1 | 44,163.3 | 44,163.2 |
| E6 / e6-03 | 44,839.2 | 44,578.6 | 44,708.899999999994 |
| E6.Ax / e6-ax-01 | 47,002.1 | 47,011.4 | 47,006.75 |
| E6.Ax / e6-ax-02 | 47,072.1 | 47,014.6 | 47,043.35 |
| E6.Ax / e6-ax-03 | 46,928.1 | 47,032 | 46,980.05 |

</details>

## Add - 1 thread

STREAM Add (c = a + b) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Add - 1 thread — VM variation](charts/details/stream_1t_add_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 17,125.949999999997 | 17,002.8 | 17,424.2 | 3 |
| E4 | 24,371.449999999997 | 23,401.550000000003 | 24,581.7 | 3 |
| E5 | 21,809.2 | 21,610.25 | 21,991.35 | 3 |
| E6 | 45,931.350000000006 | 45,243.45 | 46,225.600000000006 | 3 |
| E6.Ax | 48,797.5 | 48,794.7 | 48,838.35 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 16,997.1 | 17,008.5 | 17,002.8 |
| E3 / e3-02 | 17,273.7 | 17,574.7 | 17,424.2 |
| E3 / e3-03 | 17,110.6 | 17,141.3 | 17,125.949999999997 |
| E4 / e4-01 | 23,315.4 | 23,487.7 | 23,401.550000000003 |
| E4 / e4-02 | 24,520.3 | 24,222.6 | 24,371.449999999997 |
| E4 / e4-03 | 24,086.5 | 25,076.9 | 24,581.7 |
| E5 / e5-01 | 22,027.6 | 21,955.1 | 21,991.35 |
| E5 / e5-02 | 21,917 | 21,701.4 | 21,809.2 |
| E5 / e5-03 | 21,616.3 | 21,604.2 | 21,610.25 |
| E6 / e6-01 | 46,019.4 | 45,843.3 | 45,931.350000000006 |
| E6 / e6-02 | 45,153.8 | 45,333.1 | 45,243.45 |
| E6 / e6-03 | 46,404.8 | 46,046.4 | 46,225.600000000006 |
| E6.Ax / e6-ax-01 | 48,812.5 | 48,864.2 | 48,838.35 |
| E6.Ax / e6-ax-02 | 48,833.1 | 48,756.3 | 48,794.7 |
| E6.Ax / e6-ax-03 | 48,668.4 | 48,926.6 | 48,797.5 |

</details>

## Triad - 1 thread

STREAM Triad (a = b + scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Triad - 1 thread — VM variation](charts/details/stream_1t_triad_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 16,099 | 15,945.55 | 16,338.25 | 3 |
| E4 | 19,972.550000000003 | 18,669.800000000003 | 21,663.35 | 3 |
| E5 | 18,342.550000000003 | 18,202.9 | 18,491.550000000003 | 3 |
| E6 | 44,734.35 | 44,401.9 | 45,386 | 3 |
| E6.Ax | 48,646.149999999994 | 48,369.899999999994 | 48,753.85 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 15,949.3 | 15,941.8 | 15,945.55 |
| E3 / e3-02 | 16,224.7 | 16,451.8 | 16,338.25 |
| E3 / e3-03 | 16,022.1 | 16,175.9 | 16,099 |
| E4 / e4-01 | 18,449.7 | 18,889.9 | 18,669.800000000003 |
| E4 / e4-02 | 20,313.2 | 19,631.9 | 19,972.550000000003 |
| E4 / e4-03 | 19,569.7 | 23,757 | 21,663.35 |
| E5 / e5-01 | 18,525.9 | 18,457.2 | 18,491.550000000003 |
| E5 / e5-02 | 18,445.2 | 18,239.9 | 18,342.550000000003 |
| E5 / e5-03 | 18,121.4 | 18,284.4 | 18,202.9 |
| E6 / e6-01 | 45,592.8 | 45,179.2 | 45,386 |
| E6 / e6-02 | 44,429.4 | 44,374.4 | 44,401.9 |
| E6 / e6-03 | 45,609 | 43,859.7 | 44,734.35 |
| E6.Ax / e6-ax-01 | 48,691.2 | 48,048.6 | 48,369.899999999994 |
| E6.Ax / e6-ax-02 | 48,701.6 | 48,590.7 | 48,646.149999999994 |
| E6.Ax / e6-ax-03 | 48,646.5 | 48,861.2 | 48,753.85 |

</details>

## CPU throughput - 8 threads

sysbench searches for prime numbers up to 20,000 with 8 worker(s) for 60 seconds. Events/s measures synthetic integer-arithmetic throughput; higher is better.

![CPU throughput - 8 threads — VM variation](charts/details/sysbench_8t_events_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2,635.27 | 2,635.125 | 2,641.495 | 3 |
| E4 | 6,297.715 | 6,297.58 | 6,302.71 | 3 |
| E5 | 7,192.085 | 7,191.27 | 7,192.44 | 3 |
| E6 | 8,089.995000000001 | 8,078.325000000001 | 8,095.125 | 3 |
| E6.Ax | 8,131.165 | 8,083.16 | 8,134.635 | 3 |

Unit: events/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2,634.06 | 2,636.19 | 2,635.125 |
| E3 / e3-02 | 2,634.87 | 2,635.67 | 2,635.27 |
| E3 / e3-03 | 2,641.22 | 2,641.77 | 2,641.495 |
| E4 / e4-01 | 6,304.89 | 6,300.53 | 6,302.71 |
| E4 / e4-02 | 6,296.43 | 6,299 | 6,297.715 |
| E4 / e4-03 | 6,298.01 | 6,297.15 | 6,297.58 |
| E5 / e5-01 | 7,190.5 | 7,192.04 | 7,191.27 |
| E5 / e5-02 | 7,192.69 | 7,192.19 | 7,192.44 |
| E5 / e5-03 | 7,193.32 | 7,190.85 | 7,192.085 |
| E6 / e6-01 | 8,092.64 | 8,087.35 | 8,089.995000000001 |
| E6 / e6-02 | 8,073.64 | 8,083.01 | 8,078.325000000001 |
| E6 / e6-03 | 8,097.27 | 8,092.98 | 8,095.125 |
| E6.Ax / e6-ax-01 | 8,134.43 | 8,134.84 | 8,134.635 |
| E6.Ax / e6-ax-02 | 8,130.5 | 8,131.83 | 8,131.165 |
| E6.Ax / e6-ax-03 | 8,081.2 | 8,085.12 | 8,083.16 |

</details>

## CPU p95 latency - 8 threads

sysbench searches for prime numbers up to 20,000 with 8 worker(s) for 60 seconds. p95 is an event-latency percentile; lower is better. It is not application or network latency. Milliseconds are displayed as microseconds.

![CPU p95 latency - 8 threads — VM variation](charts/details/sysbench_8t_p95_ms.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 3,070 | 3,020 | 3,070 | 3 |
| E4 | 1,270 | 1,270 | 1,270 | 3 |
| E5 | 1,120 | 1,120 | 1,120 | 3 |
| E6 | 990 | 990 | 990 | 3 |
| E6.Ax | 990 | 990 | 990 | 3 |

Unit: us. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 3,070 | 3,070 | 3,070 |
| E3 / e3-02 | 3,070 | 3,070 | 3,070 |
| E3 / e3-03 | 3,020 | 3,020 | 3,020 |
| E4 / e4-01 | 1,270 | 1,270 | 1,270 |
| E4 / e4-02 | 1,270 | 1,270 | 1,270 |
| E4 / e4-03 | 1,270 | 1,270 | 1,270 |
| E5 / e5-01 | 1,120 | 1,120 | 1,120 |
| E5 / e5-02 | 1,120 | 1,120 | 1,120 |
| E5 / e5-03 | 1,120 | 1,120 | 1,120 |
| E6 / e6-01 | 990 | 990 | 990 |
| E6 / e6-02 | 990 | 990 | 990 |
| E6 / e6-03 | 990 | 990 | 990 |
| E6.Ax / e6-ax-01 | 990 | 990 | 990 |
| E6.Ax / e6-ax-02 | 990 | 990 | 990 |
| E6.Ax / e6-ax-03 | 990 | 990 | 990 |

</details>

## Copy - 8 threads

STREAM Copy (c = a) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Copy - 8 threads — VM variation](charts/details/stream_8t_copy_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 43,400.75 | 43,182.2 | 82,932.04999999999 | 3 |
| E4 | 44,720.600000000006 | 44,618 | 44,773.75 | 3 |
| E5 | 53,263 | 52,617.850000000006 | 54,954.45 | 3 |
| E6 | 59,516.7 | 59,421.3 | 114,755.29999999999 | 3 |
| E6.Ax | 60,419.2 | 60,386.350000000006 | 60,425.25 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 43,346.8 | 43,017.6 | 43,182.2 |
| E3 / e3-02 | 43,389.8 | 43,411.7 | 43,400.75 |
| E3 / e3-03 | 83,017.2 | 82,846.9 | 82,932.04999999999 |
| E4 / e4-01 | 44,652.7 | 44,583.3 | 44,618 |
| E4 / e4-02 | 44,813.9 | 44,733.6 | 44,773.75 |
| E4 / e4-03 | 44,745.8 | 44,695.4 | 44,720.600000000006 |
| E5 / e5-01 | 54,967.9 | 54,941 | 54,954.45 |
| E5 / e5-02 | 52,522.3 | 52,713.4 | 52,617.850000000006 |
| E5 / e5-03 | 53,222.7 | 53,303.3 | 53,263 |
| E6 / e6-01 | 114,801.4 | 114,709.2 | 114,755.29999999999 |
| E6 / e6-02 | 59,429.5 | 59,413.1 | 59,421.3 |
| E6 / e6-03 | 59,534.8 | 59,498.6 | 59,516.7 |
| E6.Ax / e6-ax-01 | 60,376.8 | 60,395.9 | 60,386.350000000006 |
| E6.Ax / e6-ax-02 | 60,422.6 | 60,427.9 | 60,425.25 |
| E6.Ax / e6-ax-03 | 60,449.8 | 60,388.6 | 60,419.2 |

</details>

## Scale - 8 threads

STREAM Scale (b = scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Scale - 8 threads — VM variation](charts/details/stream_8t_scale_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 31,128.6 | 30,924.1 | 56,643.95 | 3 |
| E4 | 35,286.3 | 34,302.25 | 35,482.100000000006 | 3 |
| E5 | 42,252.45 | 42,032.350000000006 | 43,841.85 | 3 |
| E6 | 50,071.35 | 50,062.649999999994 | 96,304.1 | 3 |
| E6.Ax | 52,067.6 | 51,894.399999999994 | 52,135.5 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 30,993.6 | 30,854.6 | 30,924.1 |
| E3 / e3-02 | 31,132.4 | 31,124.8 | 31,128.6 |
| E3 / e3-03 | 56,700.8 | 56,587.1 | 56,643.95 |
| E4 / e4-01 | 34,233.2 | 34,371.3 | 34,302.25 |
| E4 / e4-02 | 35,399.1 | 35,173.5 | 35,286.3 |
| E4 / e4-03 | 35,460.4 | 35,503.8 | 35,482.100000000006 |
| E5 / e5-01 | 43,820 | 43,863.7 | 43,841.85 |
| E5 / e5-02 | 41,948.8 | 42,115.9 | 42,032.350000000006 |
| E5 / e5-03 | 42,387.6 | 42,117.3 | 42,252.45 |
| E6 / e6-01 | 96,463.7 | 96,144.5 | 96,304.1 |
| E6 / e6-02 | 50,124.7 | 50,018 | 50,071.35 |
| E6 / e6-03 | 49,985.6 | 50,139.7 | 50,062.649999999994 |
| E6.Ax / e6-ax-01 | 52,085.2 | 52,050 | 52,067.6 |
| E6.Ax / e6-ax-02 | 52,061.4 | 52,209.6 | 52,135.5 |
| E6.Ax / e6-ax-03 | 51,952.1 | 51,836.7 | 51,894.399999999994 |

</details>

## Add - 8 threads

STREAM Add (c = a + b) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Add - 8 threads — VM variation](charts/details/stream_8t_add_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 33,011.850000000006 | 32,912.15 | 59,888.65 | 3 |
| E4 | 36,913.2 | 35,813.350000000006 | 37,033.25 | 3 |
| E5 | 42,217.75 | 41,464.85 | 44,632.100000000006 | 3 |
| E6 | 52,385.8 | 52,306.85 | 98,810.70000000001 | 3 |
| E6.Ax | 52,729.45 | 52,262.2 | 53,053.1 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 32,882.4 | 32,941.9 | 32,912.15 |
| E3 / e3-02 | 33,013.9 | 33,009.8 | 33,011.850000000006 |
| E3 / e3-03 | 59,802.9 | 59,974.4 | 59,888.65 |
| E4 / e4-01 | 35,762.4 | 35,864.3 | 35,813.350000000006 |
| E4 / e4-02 | 36,906 | 36,920.4 | 36,913.2 |
| E4 / e4-03 | 37,044.7 | 37,021.8 | 37,033.25 |
| E5 / e5-01 | 44,641.4 | 44,622.8 | 44,632.100000000006 |
| E5 / e5-02 | 41,330.6 | 41,599.1 | 41,464.85 |
| E5 / e5-03 | 42,627.4 | 41,808.1 | 42,217.75 |
| E6 / e6-01 | 98,062.1 | 99,559.3 | 98,810.70000000001 |
| E6 / e6-02 | 52,400.7 | 52,370.9 | 52,385.8 |
| E6 / e6-03 | 52,228.2 | 52,385.5 | 52,306.85 |
| E6.Ax / e6-ax-01 | 52,196.9 | 52,327.5 | 52,262.2 |
| E6.Ax / e6-ax-02 | 53,068 | 53,038.2 | 53,053.1 |
| E6.Ax / e6-ax-03 | 52,845.1 | 52,613.8 | 52,729.45 |

</details>

## Triad - 8 threads

STREAM Triad (a = b + scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Triad - 8 threads — VM variation](charts/details/stream_8t_triad_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 32,971.25 | 32,645.15 | 59,758.95 | 3 |
| E4 | 36,897.75 | 35,863.2 | 37,152.75 | 3 |
| E5 | 41,877.1 | 41,272.25 | 44,171.2 | 3 |
| E6 | 52,228.600000000006 | 52,145.399999999994 | 99,356.45 | 3 |
| E6.Ax | 52,471.5 | 52,187.6 | 53,049.15 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 32,638.6 | 32,651.7 | 32,645.15 |
| E3 / e3-02 | 32,868.3 | 33,074.2 | 32,971.25 |
| E3 / e3-03 | 59,458.4 | 60,059.5 | 59,758.95 |
| E4 / e4-01 | 36,042.1 | 35,684.3 | 35,863.2 |
| E4 / e4-02 | 36,875.6 | 36,919.9 | 36,897.75 |
| E4 / e4-03 | 37,091.7 | 37,213.8 | 37,152.75 |
| E5 / e5-01 | 44,110 | 44,232.4 | 44,171.2 |
| E5 / e5-02 | 41,135.3 | 41,409.2 | 41,272.25 |
| E5 / e5-03 | 42,391.7 | 41,362.5 | 41,877.1 |
| E6 / e6-01 | 99,102.2 | 99,610.7 | 99,356.45 |
| E6 / e6-02 | 52,229.8 | 52,227.4 | 52,228.600000000006 |
| E6 / e6-03 | 52,065.1 | 52,225.7 | 52,145.399999999994 |
| E6.Ax / e6-ax-01 | 52,225.7 | 52,149.5 | 52,187.6 |
| E6.Ax / e6-ax-02 | 53,072.4 | 53,025.9 | 53,049.15 |
| E6.Ax / e6-ax-03 | 52,508.3 | 52,434.7 | 52,471.5 |

</details>

## Multi-Core / File Compression / score

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Relative score; higher is better.

![Multi-Core / File Compression / score — VM variation](charts/details/gb7_multi_101_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 5,435.5 | 5,411.5 | 5,486 | 3 |
| E4 | 6,006.5 | 5,929.5 | 6,074.5 | 3 |
| E5 | 7,029.5 | 7,018 | 7,054 | 3 |
| E6 | 8,539.5 | 8,523.5 | 8,775.5 | 3 |
| E6.Ax | 8,724 | 8,517.5 | 8,827 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 5,422 | 5,449 | 5,435.5 |
| E3 / e3-02 | 5,410 | 5,413 | 5,411.5 |
| E3 / e3-03 | 5,503 | 5,469 | 5,486 |
| E4 / e4-01 | 6,021 | 6,128 | 6,074.5 |
| E4 / e4-02 | 5,947 | 6,066 | 6,006.5 |
| E4 / e4-03 | 5,948 | 5,911 | 5,929.5 |
| E5 / e5-01 | 7,062 | 6,974 | 7,018 |
| E5 / e5-02 | 7,055 | 7,004 | 7,029.5 |
| E5 / e5-03 | 6,977 | 7,131 | 7,054 |
| E6 / e6-01 | 8,846 | 8,705 | 8,775.5 |
| E6 / e6-02 | 8,427 | 8,620 | 8,523.5 |
| E6 / e6-03 | 8,637 | 8,442 | 8,539.5 |
| E6.Ax / e6-ax-01 | 8,484 | 8,551 | 8,517.5 |
| E6.Ax / e6-ax-02 | 8,688 | 8,760 | 8,724 |
| E6.Ax / e6-ax-03 | 8,883 | 8,771 | 8,827 |

</details>

## Multi-Core / File Compression / throughput

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / File Compression / throughput — VM variation](charts/details/gb7_multi_101_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 810,935,085.5817226 | 807,349,063.1999617 | 818,421,492.07655 | 3 |
| E4 | 896,116,128.8711852 | 884,624,738.502192 | 906,236,276.9880404 | 3 |
| E5 | 1,048,723,225.514039 | 1,046,998,324.8121269 | 1,052,337,482.5367602 | 3 |
| E6 | 1,274,019,716.1354089 | 1,271,577,203.3510578 | 1,309,232,270.1014285 | 3 |
| E6.Ax | 1,301,541,355.5611086 | 1,270,797,909.536126 | 1,316,904,518.2078414 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 808,918,996.6902446 | 812,951,174.4732007 | 810,935,085.5817226 |
| E3 / e3-02 | 807,073,706.419549 | 807,624,419.9803743 | 807,349,063.1999617 |
| E3 / e3-03 | 820,986,644.032129 | 815,856,340.1209708 | 818,421,492.07655 |
| E4 / e4-01 | 898,213,135.528828 | 914,259,418.4472529 | 906,236,276.9880404 |
| E4 / e4-02 | 887,244,519.1784797 | 904,987,738.5638907 | 896,116,128.8711852 |
| E4 / e4-03 | 887,323,028.3249171 | 881,926,448.6794668 | 884,624,738.502192 |
| E5 / e5-01 | 1,053,513,142.3611279 | 1,040,483,507.263126 | 1,046,998,324.8121269 |
| E5 / e5-02 | 1,052,559,449.2787315 | 1,044,887,001.7493467 | 1,048,723,225.514039 |
| E5 / e5-03 | 1,040,840,500.8587857 | 1,063,834,464.2147347 | 1,052,337,482.5367602 |
| E6 / e6-01 | 1,319,790,818.5620701 | 1,298,673,721.640787 | 1,309,232,270.1014285 |
| E6 / e6-02 | 1,257,154,073.1321766 | 1,286,000,333.569939 | 1,271,577,203.3510578 |
| E6 / e6-03 | 1,288,545,306.8052607 | 1,259,494,125.465557 | 1,274,019,716.1354089 |
| E6.Ax / e6-ax-01 | 1,265,801,957.5138485 | 1,275,793,861.5584033 | 1,270,797,909.536126 |
| E6.Ax / e6-ax-02 | 1,296,169,033.7966743 | 1,306,913,677.3255432 | 1,301,541,355.5611086 |
| E6.Ax / e6-ax-03 | 1,325,314,452.0423887 | 1,308,494,584.373294 | 1,316,904,518.2078414 |

</details>

## Multi-Core / File Compression / internal runtime

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / File Compression / internal runtime — VM variation](charts/details/gb7_multi_101_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.49852012312500005 | 0.493961773125 | 0.500731375625 | 3 |
| E4 | 0.45117432150000003 | 0.44612719562500003 | 0.45699459175 | 3 |
| E5 | 0.38548814375000007 | 0.384204901375 | 0.38613300837500003 | 3 |
| E6 | 0.31735577775000007 | 0.30880025187500004 | 0.317964947125 | 3 |
| E6.Ax | 0.310610067125 | 0.306993743375 | 0.31812391662500006 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.49975950825000004 | 0.497280738 | 0.49852012312500005 |
| E3 / e3-02 | 0.5009021565 | 0.50056059475 | 0.500731375625 |
| E3 / e3-03 | 0.49241356475000003 | 0.49550998150000003 | 0.493961773125 |
| E4 / e4-01 | 0.45007687375000005 | 0.4421775175 | 0.44612719562500003 |
| E4 / e4-02 | 0.45564097750000004 | 0.4467076655000001 | 0.45117432150000003 |
| E4 / e4-03 | 0.455600663 | 0.4583885205 | 0.45699459175 |
| E5 / e5-01 | 0.3837303435 | 0.38853567325000005 | 0.38613300837500003 |
| E5 / e5-02 | 0.38407803025000004 | 0.38689825725000004 | 0.38548814375000007 |
| E5 / e5-03 | 0.38840241100000006 | 0.38000739175 | 0.384204901375 |
| E6 / e6-01 | 0.3063098745 | 0.31129062925000006 | 0.30880025187500004 |
| E6 / e6-02 | 0.321571531 | 0.31435836325 | 0.317964947125 |
| E6 / e6-03 | 0.31373748200000007 | 0.32097407350000007 | 0.31735577775000007 |
| E6.Ax / e6-ax-01 | 0.31937457325 | 0.31687326000000005 | 0.31812391662500006 |
| E6.Ax / e6-ax-02 | 0.31189216025 | 0.309327974 | 0.310610067125 |
| E6.Ax / e6-ax-03 | 0.305033239 | 0.30895424775 | 0.306993743375 |

</details>

## Multi-Core / Photo Library / score

Photo Library exercises photo-library processing. Parallel execution. Relative score; higher is better.

![Multi-Core / Photo Library / score — VM variation](charts/details/gb7_multi_105_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 5,815.5 | 5,710.5 | 5,848 | 3 |
| E4 | 6,144.5 | 6,135 | 6,146.5 | 3 |
| E5 | 8,830.5 | 8,818 | 8,904.5 | 3 |
| E6 | 11,599.5 | 11,237.5 | 11,686.5 | 3 |
| E6.Ax | 11,631.5 | 11,576 | 11,786 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 5,818 | 5,813 | 5,815.5 |
| E3 / e3-02 | 5,691 | 5,730 | 5,710.5 |
| E3 / e3-03 | 5,903 | 5,793 | 5,848 |
| E4 / e4-01 | 6,151 | 6,142 | 6,146.5 |
| E4 / e4-02 | 6,145 | 6,125 | 6,135 |
| E4 / e4-03 | 5,979 | 6,310 | 6,144.5 |
| E5 / e5-01 | 8,938 | 8,871 | 8,904.5 |
| E5 / e5-02 | 8,812 | 8,849 | 8,830.5 |
| E5 / e5-03 | 8,809 | 8,827 | 8,818 |
| E6 / e6-01 | 11,741 | 11,632 | 11,686.5 |
| E6 / e6-02 | 11,169 | 11,306 | 11,237.5 |
| E6 / e6-03 | 11,513 | 11,686 | 11,599.5 |
| E6.Ax / e6-ax-01 | 11,372 | 11,780 | 11,576 |
| E6.Ax / e6-ax-02 | 11,770 | 11,802 | 11,786 |
| E6.Ax / e6-ax-03 | 11,608 | 11,655 | 11,631.5 |

</details>

## Multi-Core / Photo Library / throughput

Photo Library exercises photo-library processing. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Photo Library / throughput — VM variation](charts/details/gb7_multi_105_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 19.928824083432858 | 19.567866984267425 | 20.040133713779134 | 3 |
| E4 | 21.05544903203169 | 21.024878596018837 | 21.06296396009845 | 3 |
| E5 | 30.259516854042964 | 30.218673575396295 | 30.513993404058255 | 3 |
| E6 | 39.74950731579435 | 38.508160041569695 | 40.04713053538518 | 3 |
| E6.Ax | 39.8587670472827 | 39.669169564692666 | 40.38809757279434 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 19.938203447083364 | 19.91944471978235 | 19.928824083432858 |
| E3 / e3-02 | 19.500872592291387 | 19.634861376243467 | 19.567866984267425 |
| E3 / e3-03 | 20.229475335607145 | 19.85079209195112 | 20.040133713779134 |
| E4 / e4-01 | 21.079823557441273 | 21.04610436275563 | 21.06296396009845 |
| E4 / e4-02 | 21.059304810815053 | 20.99045238122262 | 21.024878596018837 |
| E4 / e4-03 | 20.488897468183108 | 21.622000595880266 | 21.05544903203169 |
| E5 / e5-01 | 30.627735715215927 | 30.40025109290058 | 30.513993404058255 |
| E5 / e5-02 | 30.19596822441462 | 30.32306548367131 | 30.259516854042964 |
| E5 / e5-03 | 30.187605606002315 | 30.24974154479028 | 30.218673575396295 |
| E6 / e6-01 | 40.233074778705294 | 39.86118629206506 | 40.04713053538518 |
| E6 / e6-02 | 38.272475537422174 | 38.743844545717224 | 38.508160041569695 |
| E6 / e6-03 | 39.45321109247397 | 40.045803539114715 | 39.74950731579435 |
| E6.Ax / e6-ax-01 | 38.97145083101659 | 40.366888298368735 | 39.669169564692666 |
| E6.Ax / e6-ax-02 | 40.333979136428745 | 40.442216009159935 | 40.38809757279434 |
| E6.Ax / e6-ax-03 | 39.77904063920562 | 39.93849345535978 | 39.8587670472827 |

</details>

## Multi-Core / Photo Library / internal runtime

Photo Library exercises photo-library processing. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Photo Library / internal runtime — VM variation](charts/details/gb7_multi_105_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.408572148125 | 2.395407430125 | 2.453029892625 | 3 |
| E4 | 2.281346648625 | 2.2788830121250006 | 2.2830157365000003 | 3 |
| E5 | 1.5862848021250002 | 1.573070634 | 1.5884234831250001 | 3 |
| E6 | 1.207629237 | 1.1986135885000002 | 1.2465357485 | 3 |
| E6.Ax | 1.20425681975 | 1.188471086 | 1.21038211975 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.40743857025 | 2.4097057260000003 | 2.408572148125 |
| E3 / e3-02 | 2.46142831675 | 2.4446314685 | 2.453029892625 |
| E3 / e3-03 | 2.37277532925 | 2.4180395310000002 | 2.395407430125 |
| E4 / e4-01 | 2.2770589075000007 | 2.2807071167500004 | 2.2788830121250006 |
| E4 / e4-02 | 2.2792775180000002 | 2.286753955 | 2.2830157365000003 |
| E4 / e4-03 | 2.34273220775 | 2.2199610895 | 2.281346648625 |
| E5 / e5-01 | 1.567206941 | 1.5789343270000002 | 1.573070634 |
| E5 / e5-02 | 1.5896161912500002 | 1.582953413 | 1.5862848021250002 |
| E5 / e5-03 | 1.59005654925 | 1.5867904170000002 | 1.5884234831250001 |
| E6 / e6-01 | 1.1930482635000002 | 1.2041789135 | 1.1986135885000002 |
| E6 / e6-02 | 1.25416501875 | 1.23890647825 | 1.2465357485 |
| E6 / e6-03 | 1.2166310085 | 1.1986274655 | 1.207629237 |
| E6.Ax / e6-ax-01 | 1.23167085075 | 1.18909338875 | 1.21038211975 |
| E6.Ax / e6-ax-02 | 1.19006358975 | 1.18687858225 | 1.188471086 |
| E6.Ax / e6-ax-03 | 1.2066656015000001 | 1.201848038 | 1.20425681975 |

</details>

## Multi-Core / Clang / score

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Relative score; higher is better.

![Multi-Core / Clang / score — VM variation](charts/details/gb7_multi_201_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 5,851 | 5,839 | 5,901.5 | 3 |
| E4 | 6,145 | 6,089.5 | 6,309.5 | 3 |
| E5 | 8,615.5 | 8,580 | 8,660 | 3 |
| E6 | 10,831.5 | 10,651 | 11,064.5 | 3 |
| E6.Ax | 10,994.5 | 10,857.5 | 11,090 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 5,871 | 5,807 | 5,839 |
| E3 / e3-02 | 5,833 | 5,869 | 5,851 |
| E3 / e3-03 | 5,890 | 5,913 | 5,901.5 |
| E4 / e4-01 | 6,033 | 6,146 | 6,089.5 |
| E4 / e4-02 | 6,221 | 6,398 | 6,309.5 |
| E4 / e4-03 | 6,162 | 6,128 | 6,145 |
| E5 / e5-01 | 8,560 | 8,671 | 8,615.5 |
| E5 / e5-02 | 8,551 | 8,609 | 8,580 |
| E5 / e5-03 | 8,561 | 8,759 | 8,660 |
| E6 / e6-01 | 10,673 | 10,629 | 10,651 |
| E6 / e6-02 | 10,919 | 10,744 | 10,831.5 |
| E6 / e6-03 | 11,017 | 11,112 | 11,064.5 |
| E6.Ax / e6-ax-01 | 10,754 | 10,961 | 10,857.5 |
| E6.Ax / e6-ax-02 | 10,950 | 11,039 | 10,994.5 |
| E6.Ax / e6-ax-03 | 11,167 | 11,013 | 11,090 |

</details>

## Multi-Core / Clang / throughput

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Clang / throughput — VM variation](charts/details/gb7_multi_201_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 31,646.011799363056 | 31,580.671986739 | 31,917.11644858959 | 3 |
| E4 | 33,238.4288840397 | 32,935.28811356457 | 34,125.38644500161 | 3 |
| E5 | 46,598.745131504984 | 46,405.62609763919 | 46,840.46814391786 | 3 |
| E6 | 58,583.93508831189 | 57,608.42818331627 | 59,841.37553177013 | 3 |
| E6.Ax | 59,465.32405822934 | 58,724.93204821396 | 59,982.83081648394 | 3 |

Unit: lines/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 31,752.61712525213 | 31,408.726848225866 | 31,580.671986739 |
| E3 / e3-02 | 31,549.58249345436 | 31,742.441105271755 | 31,646.011799363056 |
| E3 / e3-03 | 31,854.373300543757 | 31,979.859596635422 | 31,917.11644858959 |
| E4 / e4-01 | 32,631.130837002645 | 33,239.44539012651 | 32,935.28811356457 |
| E4 / e4-02 | 33,648.944023336284 | 34,601.82886666693 | 34,125.38644500161 |
| E4 / e4-03 | 33,330.694966323215 | 33,146.16280175618 | 33,238.4288840397 |
| E5 / e5-01 | 46,298.93805546351 | 46,898.55220754646 | 46,598.745131504984 |
| E5 / e5-02 | 46,250.36997592929 | 46,560.8822193491 | 46,405.62609763919 |
| E5 / e5-03 | 46,304.49519398531 | 47,376.44109385041 | 46,840.46814391786 |
| E6 / e6-01 | 57,728.163033331206 | 57,488.69333330134 | 57,608.42818331627 |
| E6 / e6-02 | 59,058.17260788876 | 58,109.69756873501 | 58,583.93508831189 |
| E6 / e6-03 | 59,584.60877983005 | 60,098.1422837102 | 59,841.37553177013 |
| E6.Ax / e6-ax-01 | 58,166.68989266499 | 59,283.17420376292 | 58,724.93204821396 |
| E6.Ax / e6-ax-02 | 59,226.3767406709 | 59,704.27137578778 | 59,465.32405822934 |
| E6.Ax / e6-ax-03 | 60,399.320921485036 | 59,566.340711482844 | 59,982.83081648394 |

</details>

## Multi-Core / Clang / internal runtime

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Clang / internal runtime — VM variation](charts/details/gb7_multi_201_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 7.90754693125 | 7.840337564375 | 7.92406882425 | 3 |
| E4 | 7.5286930415 | 7.334386901 | 7.5985776325 | 3 |
| E5 | 5.370323988500001 | 5.3430885395 | 5.3925099621250006 | 3 |
| E6 | 4.2717580975 | 4.181799047875 | 4.3438276116250005 | 3 |
| E6.Ax | 4.208234706750001 | 4.172061600875001 | 4.26160757025 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 7.880925185250001 | 7.96721246325 | 7.92406882425 |
| E3 / e3-02 | 7.931642203250001 | 7.8834516592499995 | 7.90754693125 |
| E3 / e3-03 | 7.855750218 | 7.824924910750001 | 7.840337564375 |
| E4 / e4-01 | 7.66875047175 | 7.52840479325 | 7.5985776325 |
| E4 / e4-02 | 7.436786124 | 7.231987678000001 | 7.334386901 |
| E4 / e4-03 | 7.5077942495 | 7.549591833500001 | 7.5286930415 |
| E5 / e5-01 | 5.404875587 | 5.335772390000001 | 5.370323988500001 |
| E5 / e5-02 | 5.410551313 | 5.37446861125 | 5.3925099621250006 |
| E5 / e5-03 | 5.404226932 | 5.281950147 | 5.3430885395 |
| E6 / e6-01 | 4.33479928775 | 4.3528559355 | 4.3438276116250005 |
| E6 / e6-02 | 4.2371781745 | 4.3063380205 | 4.2717580975 |
| E6 / e6-03 | 4.19974226775 | 4.163855828000001 | 4.181799047875 |
| E6.Ax / e6-ax-01 | 4.302118626 | 4.2210965145 | 4.26160757025 |
| E6.Ax / e6-ax-02 | 4.225144501000001 | 4.191324912500001 | 4.208234706750001 |
| E6.Ax / e6-ax-03 | 4.143092938500001 | 4.201030263250001 | 4.172061600875001 |

</details>

## Multi-Core / Text Processing / score

Text Processing exercises document/text transformations. Parallel execution. Relative score; higher is better.

![Multi-Core / Text Processing / score — VM variation](charts/details/gb7_multi_202_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 4,824 | 4,786 | 4,919 | 3 |
| E4 | 5,393 | 5,388 | 5,417.5 | 3 |
| E5 | 7,666.5 | 7,606 | 7,673 | 3 |
| E6 | 9,757 | 9,372 | 9,920.5 | 3 |
| E6.Ax | 9,900 | 9,672.5 | 10,005 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 4,831 | 4,817 | 4,824 |
| E3 / e3-02 | 4,977 | 4,861 | 4,919 |
| E3 / e3-03 | 4,823 | 4,749 | 4,786 |
| E4 / e4-01 | 5,410 | 5,366 | 5,388 |
| E4 / e4-02 | 5,409 | 5,377 | 5,393 |
| E4 / e4-03 | 5,413 | 5,422 | 5,417.5 |
| E5 / e5-01 | 7,687 | 7,659 | 7,673 |
| E5 / e5-02 | 7,651 | 7,682 | 7,666.5 |
| E5 / e5-03 | 7,593 | 7,619 | 7,606 |
| E6 / e6-01 | 9,359 | 9,385 | 9,372 |
| E6 / e6-02 | 9,763 | 9,751 | 9,757 |
| E6 / e6-03 | 9,911 | 9,930 | 9,920.5 |
| E6.Ax / e6-ax-01 | 9,522 | 9,823 | 9,672.5 |
| E6.Ax / e6-ax-02 | 9,990 | 10,020 | 10,005 |
| E6.Ax / e6-ax-03 | 9,832 | 9,968 | 9,900 |

</details>

## Multi-Core / Text Processing / throughput

Text Processing exercises document/text transformations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Text Processing / throughput — VM variation](charts/details/gb7_multi_202_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 284.5988876730992 | 282.37062130971003 | 290.20602784963535 | 3 |
| E4 | 318.16532099921653 | 317.87597969995375 | 319.6198340419914 | 3 |
| E5 | 452.34127281714774 | 448.7433689191171 | 452.7141409844553 | 3 |
| E6 | 575.6551911740975 | 552.9249422084692 | 585.3016055697897 | 3 |
| E6.Ax | 584.0799574554052 | 570.644490463462 | 590.2820101677164 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 285.00390961238105 | 284.1938657338174 | 284.5988876730992 |
| E3 / e3-02 | 293.63533284287473 | 286.7767228563959 | 290.20602784963535 |
| E3 / e3-03 | 284.54239326786654 | 280.1988493515535 | 282.37062130971003 |
| E4 / e4-01 | 319.15923982240713 | 316.59271957750036 | 317.87597969995375 |
| E4 / e4-02 | 319.1046052418755 | 317.2260367565576 | 318.16532099921653 |
| E4 / e4-03 | 319.3738635735046 | 319.8658045104782 | 319.6198340419914 |
| E5 / e5-01 | 453.55540711031887 | 451.8728748585918 | 452.7141409844553 |
| E5 / e5-02 | 451.4299788548713 | 453.25256677942417 | 452.34127281714774 |
| E5 / e5-03 | 447.95314115908985 | 449.53359667914435 | 448.7433689191171 |
| E6 / e6-01 | 552.1630095171716 | 553.6868748997667 | 552.9249422084692 |
| E6 / e6-02 | 575.9931787856225 | 575.3172035625724 | 575.6551911740975 |
| E6 / e6-03 | 584.7474034864755 | 585.855807653104 | 585.3016055697897 |
| E6.Ax / e6-ax-01 | 561.7692416080793 | 579.5197393188448 | 570.644490463462 |
| E6.Ax / e6-ax-02 | 589.4043319906201 | 591.1596883448126 | 590.2820101677164 |
| E6.Ax / e6-ax-03 | 580.0509622548223 | 588.1089526559881 | 584.0799574554052 |

</details>

## Multi-Core / Text Processing / internal runtime

Text Processing exercises document/text transformations. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Text Processing / internal runtime — VM variation](charts/details/gb7_multi_202_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.6676076156250002 | 0.654798716875 | 0.6729143392500001 | 3 |
| E4 | 0.59717902425 | 0.594456577125 | 0.5977271283750001 | 3 |
| E5 | 0.420038547375 | 0.419692337625 | 0.4234058982500001 | 3 |
| E6 | 0.33005880675 | 0.324619253625 | 0.34362776262500005 | 3 |
| E6.Ax | 0.32531340737500003 | 0.32188075662500004 | 0.333037424625 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.6666575215000001 | 0.6685577097500001 | 0.6676076156250002 |
| E3 / e3-02 | 0.6470610950000001 | 0.6625363387500001 | 0.654798716875 |
| E3 / e3-03 | 0.6677388132500001 | 0.67808986525 | 0.6729143392500001 |
| E4 / e4-01 | 0.59531411375 | 0.6001401430000001 | 0.5977271283750001 |
| E4 / e4-02 | 0.59541603875 | 0.59894200975 | 0.59717902425 |
| E4 / e4-03 | 0.59491405425 | 0.5939991 | 0.594456577125 |
| E5 / e5-01 | 0.418912435 | 0.42047224025 | 0.419692337625 |
| E5 / e5-02 | 0.42088476375 | 0.41919233100000003 | 0.420038547375 |
| E5 / e5-03 | 0.42415150725000006 | 0.42266028925000004 | 0.4234058982500001 |
| E6 / e6-01 | 0.34410128300000004 | 0.34315424225 | 0.34362776262500005 |
| E6 / e6-02 | 0.3298650175 | 0.330252596 | 0.33005880675 |
| E6 / e6-03 | 0.3249266245 | 0.32431188275 | 0.324619253625 |
| E6.Ax / e6-ax-01 | 0.33821716450000006 | 0.32785768475 | 0.333037424625 |
| E6.Ax / e6-ax-02 | 0.32235935450000003 | 0.32140215875 | 0.32188075662500004 |
| E6.Ax / e6-ax-03 | 0.32755742575 | 0.323069389 | 0.32531340737500003 |

</details>

## Multi-Core / Asset Compression / score

Asset Compression exercises compression of application assets. Parallel execution. Relative score; higher is better.

![Multi-Core / Asset Compression / score — VM variation](charts/details/gb7_multi_203_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 6,323 | 6,312.5 | 6,341 | 3 |
| E4 | 7,153 | 7,135 | 7,224.5 | 3 |
| E5 | 8,927 | 8,916.5 | 8,934.5 | 3 |
| E6 | 11,495 | 11,494 | 11,586 | 3 |
| E6.Ax | 11,543.5 | 11,499.5 | 11,578 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 6,365 | 6,317 | 6,341 |
| E3 / e3-02 | 6,342 | 6,283 | 6,312.5 |
| E3 / e3-03 | 6,331 | 6,315 | 6,323 |
| E4 / e4-01 | 7,229 | 7,220 | 7,224.5 |
| E4 / e4-02 | 7,066 | 7,204 | 7,135 |
| E4 / e4-03 | 7,103 | 7,203 | 7,153 |
| E5 / e5-01 | 8,954 | 8,879 | 8,916.5 |
| E5 / e5-02 | 8,970 | 8,884 | 8,927 |
| E5 / e5-03 | 8,942 | 8,927 | 8,934.5 |
| E6 / e6-01 | 11,486 | 11,504 | 11,495 |
| E6 / e6-02 | 11,519 | 11,469 | 11,494 |
| E6 / e6-03 | 11,579 | 11,593 | 11,586 |
| E6.Ax / e6-ax-01 | 11,398 | 11,689 | 11,543.5 |
| E6.Ax / e6-ax-02 | 11,616 | 11,540 | 11,578 |
| E6.Ax / e6-ax-03 | 11,481 | 11,518 | 11,499.5 |

</details>

## Multi-Core / Asset Compression / throughput

Asset Compression exercises compression of application assets. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Asset Compression / throughput — VM variation](charts/details/gb7_multi_203_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 147,317,655.635722 | 147,070,295.45646745 | 147,738,498.66483057 | 3 |
| E4 | 166,662,315.97397035 | 166,242,053.77928618 | 168,328,211.36635935 | 3 |
| E5 | 207,988,937.7882737 | 207,746,120.46278512 | 208,161,519.87186843 | 3 |
| E6 | 267,815,843.52843177 | 267,802,616.94443053 | 269,942,211.51657593 | 3 |
| E6.Ax | 268,961,836.84181863 | 267,918,335.64188468 | 269,760,109.0272013 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 148,290,766.16983736 | 147,186,231.15982378 | 147,738,498.66483057 |
| E3 / e3-02 | 147,758,538.55481362 | 146,382,052.35812125 | 147,070,295.45646745 |
| E3 / e3-03 | 147,494,994.58108893 | 147,140,316.6903551 | 147,317,655.635722 |
| E4 / e4-01 | 168,426,110.2161682 | 168,230,312.51655054 | 168,328,211.36635935 |
| E4 / e4-02 | 164,637,484.24000767 | 167,846,623.31856468 | 166,242,053.77928618 |
| E4 / e4-03 | 165,494,263.5540879 | 167,830,368.39385277 | 166,662,315.97397035 |
| E5 / e5-01 | 208,615,249.5219951 | 206,876,991.40357518 | 207,746,120.46278512 |
| E5 / e5-02 | 208,995,225.26945284 | 206,982,650.3070945 | 207,988,937.7882737 |
| E5 / e5-03 | 208,339,826.4918702 | 207,983,213.25186664 | 208,161,519.87186843 |
| E6 / e6-01 | 267,608,627.00708932 | 268,023,060.0497742 | 267,815,843.52843177 |
| E6 / e6-02 | 268,392,674.3367931 | 267,212,559.55206797 | 267,802,616.94443053 |
| E6 / e6-03 | 269,788,142.1279307 | 270,096,280.9052212 | 269,942,211.51657593 |
| E6.Ax / e6-ax-01 | 265,573,086.07415107 | 272,350,587.60948616 | 268,961,836.84181863 |
| E6.Ax / e6-ax-02 | 270,637,636.19353527 | 268,882,581.86086726 | 269,760,109.0272013 |
| E6.Ax / e6-ax-03 | 267,485,691.65640855 | 268,350,979.62736085 | 267,918,335.64188468 |

</details>

## Multi-Core / Asset Compression / internal runtime

Asset Compression exercises compression of application assets. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Asset Compression / internal runtime — VM variation](charts/details/gb7_multi_203_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.43816552025 | 2.4312506926250004 | 2.4423162611249998 | 3 |
| E4 | 2.1552679713750003 | 2.1338338153750005 | 2.16081169 | 3 |
| E5 | 1.7269799047500003 | 1.7255089786250002 | 1.72898821875 | 3 |
| E6 | 1.341162338625 | 1.330597474875 | 1.3412342860000002 | 3 |
| E6.Ax | 1.3356591392500001 | 1.3315093555000002 | 1.3406519706249997 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.422162332 | 2.4403390532500002 | 2.4312506926250004 |
| E3 / e3-02 | 2.4308869829999997 | 2.4537455392500003 | 2.4423162611249998 |
| E3 / e3-03 | 2.4352304905 | 2.4411005500000003 | 2.43816552025 |
| E4 / e4-01 | 2.13259278825 | 2.1350748425000003 | 2.1338338153750005 |
| E4 / e4-02 | 2.1816678605 | 2.1399555195000004 | 2.16081169 |
| E4 / e4-03 | 2.1703731615 | 2.14016278125 | 2.1552679713750003 |
| E5 / e5-01 | 1.7217548037500001 | 1.73622163375 | 1.72898821875 |
| E5 / e5-02 | 1.71862446875 | 1.7353353407500003 | 1.7269799047500003 |
| E5 / e5-03 | 1.7240309452500002 | 1.7269870120000002 | 1.7255089786250002 |
| E6 / e6-01 | 1.3422000330000001 | 1.3401246442499999 | 1.341162338625 |
| E6 / e6-02 | 1.3382791050000002 | 1.344189467 | 1.3412342860000002 |
| E6 / e6-03 | 1.33135691275 | 1.329838037 | 1.330597474875 |
| E6.Ax / e6-ax-01 | 1.3524876082500001 | 1.3188306702500001 | 1.3356591392500001 |
| E6.Ax / e6-ax-02 | 1.32717796775 | 1.3358407432500004 | 1.3315093555000002 |
| E6.Ax / e6-ax-03 | 1.3428169027499999 | 1.3384870384999998 | 1.3406519706249997 |

</details>

## Multi-Core / HDR / score

HDR exercises high-dynamic-range image processing. Parallel execution. Relative score; higher is better.

![Multi-Core / HDR / score — VM variation](charts/details/gb7_multi_403_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 3,651.5 | 3,596 | 3,939 | 3 |
| E4 | 4,804.5 | 4,747 | 4,829.5 | 3 |
| E5 | 5,864 | 5,234.5 | 5,868.5 | 3 |
| E6 | 7,677 | 7,370.5 | 8,379 | 3 |
| E6.Ax | 7,717 | 7,647.5 | 7,735.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 3,558 | 3,634 | 3,596 |
| E3 / e3-02 | 3,632 | 3,671 | 3,651.5 |
| E3 / e3-03 | 3,960 | 3,918 | 3,939 |
| E4 / e4-01 | 4,695 | 4,914 | 4,804.5 |
| E4 / e4-02 | 4,785 | 4,709 | 4,747 |
| E4 / e4-03 | 4,845 | 4,814 | 4,829.5 |
| E5 / e5-01 | 6,003 | 5,725 | 5,864 |
| E5 / e5-02 | 4,827 | 5,642 | 5,234.5 |
| E5 / e5-03 | 5,825 | 5,912 | 5,868.5 |
| E6 / e6-01 | 8,300 | 8,458 | 8,379 |
| E6 / e6-02 | 7,326 | 7,415 | 7,370.5 |
| E6 / e6-03 | 7,628 | 7,726 | 7,677 |
| E6.Ax / e6-ax-01 | 7,403 | 7,892 | 7,647.5 |
| E6.Ax / e6-ax-02 | 7,600 | 7,834 | 7,717 |
| E6.Ax / e6-ax-03 | 7,942 | 7,529 | 7,735.5 |

</details>

## Multi-Core / HDR / throughput

HDR exercises high-dynamic-range image processing. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / HDR / throughput — VM variation](charts/details/gb7_multi_403_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 220,649,498.4921043 | 217,268,415.22139657 | 238,005,732.31293118 | 3 |
| E4 | 290,272,986.2900884 | 286,807,026.1813935 | 291,819,602.1492902 | 3 |
| E5 | 354,297,789.86876285 | 316,285,528.74091905 | 354,558,893.74109125 | 3 |
| E6 | 463,858,234.7374122 | 445,352,285.7714955 | 506,275,166.59244776 | 3 |
| E6.Ax | 466,298,848.98959005 | 462,062,088.0489228 | 467,395,386.8217446 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 214,981,350.2513128 | 219,555,480.19148034 | 217,268,415.22139657 |
| E3 / e3-02 | 219,464,732.62172443 | 221,834,264.3624842 | 220,649,498.4921043 |
| E3 / e3-03 | 239,256,353.55895394 | 236,755,111.06690845 | 238,005,732.31293118 |
| E4 / e4-01 | 283,660,170.25326914 | 296,885,802.32690775 | 290,272,986.2900884 |
| E4 / e4-02 | 289,087,012.16855115 | 284,527,040.1942358 | 286,807,026.1813935 |
| E4 / e4-03 | 292,766,447.98507595 | 290,872,756.3135045 | 291,819,602.1492902 |
| E5 / e5-01 | 362,691,692.27094513 | 345,903,887.46658057 | 354,297,789.86876285 |
| E5 / e5-02 | 291,658,134.0404872 | 340,912,923.44135094 | 316,285,528.74091905 |
| E5 / e5-03 | 351,927,872.96309876 | 357,189,914.5190838 | 354,558,893.74109125 |
| E6 / e6-01 | 501,513,097.3031496 | 511,037,235.881746 | 506,275,166.59244776 |
| E6 / e6-02 | 442,675,829.9617581 | 448,028,741.58123296 | 445,352,285.7714955 |
| E6 / e6-03 | 460,888,800.2453921 | 466,827,669.22943234 | 463,858,234.7374122 |
| E6.Ax / e6-ax-01 | 447,278,240.37243456 | 476,845,935.725411 | 462,062,088.0489228 |
| E6.Ax / e6-ax-02 | 459,228,848.81211054 | 473,368,849.16706955 | 466,298,848.98959005 |
| E6.Ax / e6-ax-03 | 479,871,490.47530055 | 454,919,283.1681887 | 467,395,386.8217446 |

</details>

## Multi-Core / HDR / internal runtime

HDR exercises high-dynamic-range image processing. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / HDR / internal runtime — VM variation](charts/details/gb7_multi_403_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.301180924625 | 0.279217387875 | 0.30589291225000004 | 3 |
| E4 | 0.229053387 | 0.227723576875 | 0.23171574525 | 3 |
| E5 | 0.187669319 | 0.187436176625 | 0.21138766887500005 | 3 |
| E6 | 0.14326840062500001 | 0.13127126975000003 | 0.14922097925 | 3 |
| E6.Ax | 0.1425454605 | 0.142279723375 | 0.14396680475 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.3091128785 | 0.302672946 | 0.30589291225000004 |
| E3 / e3-02 | 0.30279809975000005 | 0.29956374950000003 | 0.301180924625 |
| E3 / e3-03 | 0.2777502165 | 0.28068455925 | 0.279217387875 |
| E4 / e4-01 | 0.23427153675 | 0.22383523725 | 0.229053387 |
| E4 / e4-02 | 0.22987371 | 0.2335577805 | 0.23171574525 |
| E4 / e4-03 | 0.22698469875 | 0.228462455 | 0.227723576875 |
| E5 / e5-01 | 0.18322312150000003 | 0.1921155165 | 0.187669319 |
| E5 / e5-02 | 0.22784725075000004 | 0.19492808700000003 | 0.21138766887500005 |
| E5 / e5-03 | 0.1888270555 | 0.18604529775 | 0.187436176625 |
| E6 / e6-01 | 0.13250601900000003 | 0.1300365205 | 0.13127126975000003 |
| E6 / e6-02 | 0.15011776 | 0.1483241985 | 0.14922097925 |
| E6 / e6-03 | 0.1441855475 | 0.14235125375000002 | 0.14326840062500001 |
| E6.Ax / e6-ax-01 | 0.14857307600000003 | 0.13936053350000002 | 0.14396680475 |
| E6.Ax / e6-ax-02 | 0.14470672775 | 0.14038419325 | 0.1425454605 |
| E6.Ax / e6-ax-03 | 0.1384818755 | 0.14607757124999998 | 0.142279723375 |

</details>

## Multi-Core / Photo Editor / score

Photo Editor exercises image-editing operations. Parallel execution. Relative score; higher is better.

![Multi-Core / Photo Editor / score — VM variation](charts/details/gb7_multi_404_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 5,424 | 5,423.5 | 6,400 | 3 |
| E4 | 6,094 | 6,022 | 6,096.5 | 3 |
| E5 | 7,527.5 | 7,454.5 | 7,692 | 3 |
| E6 | 9,509.5 | 9,437.5 | 14,158 | 3 |
| E6.Ax | 9,654.5 | 9,578.5 | 9,765.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 5,401 | 5,446 | 5,423.5 |
| E3 / e3-02 | 5,279 | 5,569 | 5,424 |
| E3 / e3-03 | 6,290 | 6,510 | 6,400 |
| E4 / e4-01 | 6,000 | 6,044 | 6,022 |
| E4 / e4-02 | 6,118 | 6,070 | 6,094 |
| E4 / e4-03 | 6,097 | 6,096 | 6,096.5 |
| E5 / e5-01 | 7,604 | 7,780 | 7,692 |
| E5 / e5-02 | 7,406 | 7,649 | 7,527.5 |
| E5 / e5-03 | 7,278 | 7,631 | 7,454.5 |
| E6 / e6-01 | 14,211 | 14,105 | 14,158 |
| E6 / e6-02 | 9,371 | 9,504 | 9,437.5 |
| E6 / e6-03 | 9,354 | 9,665 | 9,509.5 |
| E6.Ax / e6-ax-01 | 9,204 | 9,953 | 9,578.5 |
| E6.Ax / e6-ax-02 | 9,684 | 9,847 | 9,765.5 |
| E6.Ax / e6-ax-03 | 9,638 | 9,671 | 9,654.5 |

</details>

## Multi-Core / Photo Editor / throughput

Photo Editor exercises image-editing operations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Photo Editor / throughput — VM variation](charts/details/gb7_multi_404_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 99.66677500781351 | 99.65935888645629 | 117.59938112205558 | 3 |
| E4 | 111.97697826263685 | 110.65670232722898 | 112.0223371829031 | 3 |
| E5 | 138.3234294514381 | 136.97855538894822 | 141.34398750324578 | 3 |
| E6 | 174.74076168889718 | 173.41703957625532 | 260.1654762149102 | 3 |
| E6.Ax | 177.40086533333277 | 176.0065651720061 | 179.44018575564203 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 99.24884842724242 | 100.06986934567017 | 99.65935888645629 |
| E3 / e3-02 | 97.00969965427137 | 102.32385036135565 | 99.66677500781351 |
| E3 / e3-03 | 115.57522287565708 | 119.62353936845408 | 117.59938112205558 |
| E4 / e4-01 | 110.25117704294425 | 111.06222761151372 | 110.65670232722898 |
| E4 / e4-02 | 112.42362310571139 | 111.53033341956231 | 111.97697826263685 |
| E4 / e4-03 | 112.03461752045034 | 112.01005684535586 | 112.0223371829031 |
| E5 / e5-01 | 139.72641545149054 | 142.96155955500106 | 141.34398750324578 |
| E5 / e5-02 | 136.08785031419723 | 140.55900858867898 | 138.3234294514381 |
| E5 / e5-03 | 133.73842892918756 | 140.21868184870888 | 136.97855538894822 |
| E6 / e6-01 | 261.1401498413693 | 259.19080258845105 | 260.1654762149102 |
| E6 / e6-02 | 172.1930269841809 | 174.64105216832974 | 173.41703957625532 |
| E6 / e6-03 | 171.88904973084425 | 177.59247364695014 | 174.74076168889718 |
| E6.Ax / e6-ax-01 | 169.12823224770034 | 182.88489809631187 | 176.0065651720061 |
| E6.Ax / e6-ax-02 | 177.94320544672675 | 180.93716606455732 | 179.44018575564203 |
| E6.Ax / e6-ax-03 | 177.10206452857616 | 177.69966613808938 | 177.40086533333277 |

</details>

## Multi-Core / Photo Editor / internal runtime

Photo Editor exercises image-editing operations. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Photo Editor / internal runtime — VM variation](charts/details/gb7_multi_404_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.401374032 | 0.340238644875 | 0.40162280325 | 3 |
| E4 | 0.35722196675000006 | 0.357071647375 | 0.361483185125 | 3 |
| E5 | 0.28925288550000006 | 0.28303460375 | 0.29217999400000005 | 3 |
| E6 | 0.22897151025 | 0.15375045912500002 | 0.23066933287500002 | 3 |
| E6.Ax | 0.225478683 | 0.22293102250000002 | 0.227611868875 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.40302734625000003 | 0.39972071774999995 | 0.401374032 |
| E3 / e3-02 | 0.4123299025 | 0.39091570400000003 | 0.40162280325 |
| E3 / e3-03 | 0.34609494150000003 | 0.33438234825 | 0.340238644875 |
| E4 / e4-01 | 0.362807918 | 0.36015845225000004 | 0.361483185125 |
| E4 / e4-02 | 0.35579710825000005 | 0.35864682525 | 0.35722196675000006 |
| E4 / e4-03 | 0.35703250375 | 0.35711079100000004 | 0.357071647375 |
| E5 / e5-01 | 0.28627371475 | 0.27979549275000004 | 0.28303460375 |
| E5 / e5-02 | 0.293927782 | 0.28457798900000003 | 0.28925288550000006 |
| E5 / e5-03 | 0.29909129575000004 | 0.28526869225 | 0.29217999400000005 |
| E6 / e6-01 | 0.1531744545 | 0.15432646375 | 0.15375045912500002 |
| E6 / e6-02 | 0.23229744375000003 | 0.22904122200000004 | 0.23066933287500002 |
| E6 / e6-03 | 0.23270825025000003 | 0.22523477025000002 | 0.22897151025 |
| E6.Ax / e6-ax-01 | 0.236506936 | 0.21871680175000002 | 0.227611868875 |
| E6.Ax / e6-ax-02 | 0.22479082525 | 0.22107121975000002 | 0.22293102250000002 |
| E6.Ax / e6-ax-03 | 0.2258584625 | 0.2250989035 | 0.225478683 |

</details>

## Multi-Core / Ray Tracer / score

Ray Tracer exercises CPU rendering calculations. Parallel execution. Relative score; higher is better.

![Multi-Core / Ray Tracer / score — VM variation](charts/details/gb7_multi_501_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 7,541.5 | 7,380 | 7,546.5 | 3 |
| E4 | 8,302.5 | 8,259 | 8,383 | 3 |
| E5 | 10,616.5 | 10,536.5 | 10,694 | 3 |
| E6 | 13,186 | 13,120 | 13,324.5 | 3 |
| E6.Ax | 13,391 | 13,335 | 13,597.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 7,510 | 7,573 | 7,541.5 |
| E3 / e3-02 | 7,557 | 7,536 | 7,546.5 |
| E3 / e3-03 | 7,330 | 7,430 | 7,380 |
| E4 / e4-01 | 8,291 | 8,227 | 8,259 |
| E4 / e4-02 | 8,317 | 8,288 | 8,302.5 |
| E4 / e4-03 | 8,389 | 8,377 | 8,383 |
| E5 / e5-01 | 10,680 | 10,708 | 10,694 |
| E5 / e5-02 | 10,645 | 10,588 | 10,616.5 |
| E5 / e5-03 | 10,525 | 10,548 | 10,536.5 |
| E6 / e6-01 | 13,060 | 13,180 | 13,120 |
| E6 / e6-02 | 13,187 | 13,185 | 13,186 |
| E6 / e6-03 | 13,302 | 13,347 | 13,324.5 |
| E6.Ax / e6-ax-01 | 13,091 | 13,579 | 13,335 |
| E6.Ax / e6-ax-02 | 13,646 | 13,549 | 13,597.5 |
| E6.Ax / e6-ax-03 | 13,354 | 13,428 | 13,391 |

</details>

## Multi-Core / Ray Tracer / throughput

Ray Tracer exercises CPU rendering calculations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Ray Tracer / throughput — VM variation](charts/details/gb7_multi_501_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2,118,473.8392745266 | 2,073,082.1859746699 | 2,119,831.829607655 | 3 |
| E4 | 2,332,267.987392487 | 2,319,942.641337879 | 2,354,814.5025153803 | 3 |
| E5 | 2,982,188.656575269 | 2,959,784.31580922 | 3,003,968.2036456317 | 3 |
| E6 | 3,704,015.6507357247 | 3,685,527.347466835 | 3,743,064.306751795 | 3 |
| E6.Ax | 3,761,695.052661609 | 3,745,793.036122663 | 3,819,655.096982045 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2,109,723.885213699 | 2,127,223.7933353544 | 2,118,473.8392745266 |
| E3 / e3-02 | 2,122,757.2862680857 | 2,116,906.372947224 | 2,119,831.829607655 |
| E3 / e3-03 | 2,058,950.2733058506 | 2,087,214.0986434892 | 2,073,082.1859746699 |
| E4 / e4-01 | 2,328,890.7465403406 | 2,310,994.536135417 | 2,319,942.641337879 |
| E4 / e4-02 | 2,336,270.839288752 | 2,328,265.1354962224 | 2,332,267.987392487 |
| E4 / e4-03 | 2,356,543.7738626786 | 2,353,085.2311680824 | 2,354,814.5025153803 |
| E5 / e5-01 | 3,000,096.441241074 | 3,007,839.9660501895 | 3,003,968.2036456317 |
| E5 / e5-02 | 2,990,234.860822595 | 2,974,142.452327943 | 2,982,188.656575269 |
| E5 / e5-03 | 2,956,436.8539359313 | 2,963,131.7776825083 | 2,959,784.31580922 |
| E6 / e6-01 | 3,668,723.148321652 | 3,702,331.5466120173 | 3,685,527.347466835 |
| E6 / e6-02 | 3,704,342.080188063 | 3,703,689.2212833865 | 3,704,015.6507357247 |
| E6 / e6-03 | 3,736,758.8214491988 | 3,749,369.792054392 | 3,743,064.306751795 |
| E6.Ax / e6-ax-01 | 3,677,272.2589406203 | 3,814,313.813304706 | 3,745,793.036122663 |
| E6.Ax / e6-ax-02 | 3,833,163.544333813 | 3,806,146.649630277 | 3,819,655.096982045 |
| E6.Ax / e6-ax-03 | 3,751,292.7383257207 | 3,772,097.3669974967 | 3,761,695.052661609 |

</details>

## Multi-Core / Ray Tracer / internal runtime

Ray Tracer exercises CPU rendering calculations. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Ray Tracer / internal runtime — VM variation](charts/details/gb7_multi_501_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 6.960601204 | 6.956036737125 | 7.113217871250001 | 3 |
| E4 | 6.32244815575 | 6.261897884625001 | 6.356113770625001 | 3 |
| E5 | 4.944592392375 | 4.908715238 | 4.981991012875001 | 3 |
| E6 | 3.980976730375 | 3.9394572566250003 | 4.00103029075 | 3 |
| E6.Ax | 3.9199649505000007 | 3.860501551875 | 3.9378939893750005 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 6.989350646 | 6.931851762 | 6.960601204 |
| E3 / e3-02 | 6.94643711525 | 6.965636359000001 | 6.956036737125 |
| E3 / e3-03 | 7.161707687250001 | 7.064728055250001 | 7.113217871250001 |
| E4 / e4-01 | 6.331598003 | 6.380629538250001 | 6.356113770625001 |
| E4 / e4-02 | 6.31159699125 | 6.33329932025 | 6.32244815575 |
| E4 / e4-03 | 6.257299424500001 | 6.266496344750001 | 6.261897884625001 |
| E5 / e5-01 | 4.91504199575 | 4.90238848025 | 4.908715238 |
| E5 / e5-02 | 4.931251452250001 | 4.9579333325 | 4.944592392375 |
| E5 / e5-03 | 4.987625553500001 | 4.976356472250001 | 4.981991012875001 |
| E6 / e6-01 | 4.01927302875 | 3.98278755275 | 4.00103029075 |
| E6 / e6-02 | 3.98062589275 | 3.981327568 | 3.980976730375 |
| E6 / e6-03 | 3.9460935812500004 | 3.932820932 | 3.9394572566250003 |
| E6.Ax / e6-ax-01 | 4.0099288172500005 | 3.8658591615000004 | 3.9378939893750005 |
| E6.Ax / e6-ax-02 | 3.8468486485000004 | 3.8741544552500002 | 3.860501551875 |
| E6.Ax / e6-ax-03 | 3.9308049327500005 | 3.9091249682500004 | 3.9199649505000007 |

</details>

## Single-Core / File Compression / score

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Relative score; higher is better.

![Single-Core / File Compression / score — VM variation](charts/details/gb7_single_101_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,436 | 1,434 | 1,436 | 3 |
| E4 | 1,509.5 | 1,503.5 | 1,513 | 3 |
| E5 | 1,786.5 | 1,778 | 1,791.5 | 3 |
| E6 | 2,131 | 2,114.5 | 2,132.5 | 3 |
| E6.Ax | 2,134 | 2,134 | 2,149.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,433 | 1,435 | 1,434 |
| E3 / e3-02 | 1,433 | 1,439 | 1,436 |
| E3 / e3-03 | 1,438 | 1,434 | 1,436 |
| E4 / e4-01 | 1,503 | 1,504 | 1,503.5 |
| E4 / e4-02 | 1,508 | 1,511 | 1,509.5 |
| E4 / e4-03 | 1,515 | 1,511 | 1,513 |
| E5 / e5-01 | 1,796 | 1,787 | 1,791.5 |
| E5 / e5-02 | 1,788 | 1,785 | 1,786.5 |
| E5 / e5-03 | 1,782 | 1,774 | 1,778 |
| E6 / e6-01 | 2,122 | 2,107 | 2,114.5 |
| E6 / e6-02 | 2,129 | 2,136 | 2,132.5 |
| E6 / e6-03 | 2,126 | 2,136 | 2,131 |
| E6.Ax / e6-ax-01 | 2,120 | 2,148 | 2,134 |
| E6.Ax / e6-ax-02 | 2,163 | 2,136 | 2,149.5 |
| E6.Ax / e6-ax-03 | 2,134 | 2,134 | 2,134 |

</details>

## Single-Core / File Compression / throughput

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / File Compression / throughput — VM variation](charts/details/gb7_single_101_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 214,240,198.3574926 | 213,905,374.91243643 | 214,258,019.54645443 | 3 |
| E4 | 225,194,405.52575958 | 224,250,853.2985202 | 225,743,861.0590555 | 3 |
| E5 | 266,505,411.86550012 | 265,226,174.46185058 | 267,236,655.6287446 | 3 |
| E6 | 317,917,821.24386233 | 315,458,195.52499795 | 318,134,161.06160545 | 3 |
| E6.Ax | 318,355,005.3508525 | 318,304,761.5136506 | 320,746,066.30291414 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 213,773,617.3272041 | 214,037,132.49766874 | 213,905,374.91243643 |
| E3 / e3-02 | 213,749,358.9636844 | 214,731,037.75130078 | 214,240,198.3574926 |
| E3 / e3-03 | 214,516,949.4944565 | 213,999,089.59845233 | 214,258,019.54645443 |
| E4 / e4-01 | 224,180,470.03143537 | 224,321,236.56560507 | 224,250,853.2985202 |
| E4 / e4-02 | 225,017,979.22789562 | 225,370,831.82362354 | 225,194,405.52575958 |
| E4 / e4-03 | 226,024,696.80634752 | 225,463,025.31176353 | 225,743,861.0590555 |
| E5 / e5-01 | 267,932,047.3784552 | 266,541,263.879034 | 267,236,655.6287446 |
| E5 / e5-02 | 266,684,061.85011926 | 266,326,761.88088098 | 266,505,411.86550012 |
| E5 / e5-03 | 265,852,385.51820734 | 264,599,963.40549386 | 265,226,174.46185058 |
| E6 / e6-01 | 316,508,854.43247634 | 314,407,536.6175195 | 315,458,195.52499795 |
| E6 / e6-02 | 317,601,457.96528476 | 318,666,864.1579262 | 318,134,161.06160545 |
| E6 / e6-03 | 317,235,596.7536614 | 318,600,045.73406327 | 317,917,821.24386233 |
| E6.Ax / e6-ax-01 | 316,215,590.32447255 | 320,393,932.70282865 | 318,304,761.5136506 |
| E6.Ax / e6-ax-02 | 322,748,370.1110891 | 318,743,762.4947391 | 320,746,066.30291414 |
| E6.Ax / e6-ax-03 | 318,352,173.23651516 | 318,357,837.46518975 | 318,355,005.3508525 |

</details>

## Single-Core / File Compression / internal runtime

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / File Compression / internal runtime — VM variation](charts/details/gb7_single_101_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1.8869805251250003 | 1.88681642475 | 1.88992498925 | 3 |
| E4 | 1.795183176 | 1.7908154125000002 | 1.8027356145 | 3 |
| E5 | 1.516911566 | 1.512770381125 | 1.524235737375 | 3 |
| E6 | 1.271607927 | 1.2707409105 | 1.281530961 | 3 |
| E6.Ax | 1.2698558315000001 | 1.260438576 | 1.2701109905 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1.89108911125 | 1.8887608672500003 | 1.88992498925 |
| E3 / e3-02 | 1.8913037305000002 | 1.88265731975 | 1.8869805251250003 |
| E3 / e3-03 | 1.8845362147500002 | 1.88909663475 | 1.88681642475 |
| E4 / e4-01 | 1.8033014202500002 | 1.80216980875 | 1.8027356145 |
| E4 / e4-02 | 1.7965895942500003 | 1.7937767577500001 | 1.795183176 |
| E4 / e4-03 | 1.7885875557500002 | 1.7930432692500002 | 1.7908154125000002 |
| E5 / e5-01 | 1.5088339149999999 | 1.51670684725 | 1.512770381125 |
| E5 / e5-02 | 1.5158947152500002 | 1.5179284167500002 | 1.516911566 |
| E5 / e5-03 | 1.5206369475 | 1.52783452725 | 1.524235737375 |
| E6 / e6-01 | 1.277262719 | 1.2857992030000003 | 1.281530961 |
| E6 / e6-02 | 1.272868716 | 1.268613105 | 1.2707409105 |
| E6 / e6-03 | 1.274336689 | 1.268879165 | 1.271607927 |
| E6.Ax / e6-ax-01 | 1.27844727575 | 1.2617747052500001 | 1.2701109905 |
| E6.Ax / e6-ax-02 | 1.2525701055000003 | 1.2683070465 | 1.260438576 |
| E6.Ax / e6-ax-03 | 1.26986712825 | 1.26984453475 | 1.2698558315000001 |

</details>

## Single-Core / Navigation / score

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Relative score; higher is better.

![Single-Core / Navigation / score — VM variation](charts/details/gb7_single_102_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,544.5 | 1,501 | 1,550.5 | 3 |
| E4 | 1,562 | 1,522 | 1,580 | 3 |
| E5 | 1,858.5 | 1,823 | 1,892 | 3 |
| E6 | 2,210 | 2,104.5 | 2,297.5 | 3 |
| E6.Ax | 2,377.5 | 2,323.5 | 2,383 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,554 | 1,547 | 1,550.5 |
| E3 / e3-02 | 1,559 | 1,530 | 1,544.5 |
| E3 / e3-03 | 1,529 | 1,473 | 1,501 |
| E4 / e4-01 | 1,535 | 1,509 | 1,522 |
| E4 / e4-02 | 1,561 | 1,563 | 1,562 |
| E4 / e4-03 | 1,609 | 1,551 | 1,580 |
| E5 / e5-01 | 1,901 | 1,883 | 1,892 |
| E5 / e5-02 | 1,865 | 1,852 | 1,858.5 |
| E5 / e5-03 | 1,837 | 1,809 | 1,823 |
| E6 / e6-01 | 2,120 | 2,089 | 2,104.5 |
| E6 / e6-02 | 2,217 | 2,203 | 2,210 |
| E6 / e6-03 | 2,300 | 2,295 | 2,297.5 |
| E6.Ax / e6-ax-01 | 2,274 | 2,373 | 2,323.5 |
| E6.Ax / e6-ax-02 | 2,385 | 2,381 | 2,383 |
| E6.Ax / e6-ax-03 | 2,409 | 2,346 | 2,377.5 |

</details>

## Single-Core / Navigation / throughput

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Navigation / throughput — VM variation](charts/details/gb7_single_102_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 8.5021908278205 | 8.263455479257384 | 8.535163039119329 | 3 |
| E4 | 8.599152900532003 | 8.37935692490032 | 8.69793531739369 | 3 |
| E5 | 10.232756990797222 | 10.037637072493261 | 10.415128997923013 | 3 |
| E6 | 12.168339544355515 | 11.585048465801442 | 12.649449265996786 | 3 |
| E6.Ax | 13.090558918370967 | 12.792556989359118 | 13.118027342793614 | 3 |

Unit: routes/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 8.555915096943338 | 8.514410981295319 | 8.535163039119329 |
| E3 / e3-02 | 8.581219560596296 | 8.423162095044706 | 8.5021908278205 |
| E3 / e3-03 | 8.416404205024804 | 8.110506753489965 | 8.263455479257384 |
| E4 / e4-01 | 8.449401056971277 | 8.309312792829362 | 8.37935692490032 |
| E4 / e4-02 | 8.595233847442405 | 8.603071953621601 | 8.599152900532003 |
| E4 / e4-03 | 8.857693538183858 | 8.538177096603519 | 8.69793531739369 |
| E5 / e5-01 | 10.463909331387137 | 10.366348664458888 | 10.415128997923013 |
| E5 / e5-02 | 10.26751576381 | 10.197998217784445 | 10.232756990797222 |
| E5 / e5-03 | 10.115361757965882 | 9.95991238702064 | 10.037637072493261 |
| E6 / e6-01 | 11.669722467370876 | 11.50037446423201 | 11.585048465801442 |
| E6 / e6-02 | 12.206928218653195 | 12.129750870057837 | 12.168339544355515 |
| E6 / e6-03 | 12.664854228753416 | 12.634044303240154 | 12.649449265996786 |
| E6.Ax / e6-ax-01 | 12.517815271568377 | 13.06729870714986 | 12.792556989359118 |
| E6.Ax / e6-ax-02 | 13.12804003356424 | 13.10801465202299 | 13.118027342793614 |
| E6.Ax / e6-ax-03 | 13.264749693411254 | 12.916368143330681 | 13.090558918370967 |

</details>

## Single-Core / Navigation / internal runtime

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Navigation / internal runtime — VM variation](charts/details/gb7_single_102_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.823045758375 | 2.8119136995000003 | 2.905349332125 | 3 |
| E4 | 2.79097316475 | 2.7602067048750003 | 2.864381757875 | 3 |
| E5 | 2.3454360291250005 | 2.304390707375 | 2.391144343125 | 3 |
| E6 | 1.9723513858750001 | 1.8973186176249999 | 2.0717463738750004 | 3 |
| E6.Ax | 1.8337070612500002 | 1.8295444395000002 | 1.8769566616250002 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.80507692375 | 2.8187504752500003 | 2.8119136995000003 |
| E3 / e3-02 | 2.7968052595 | 2.84928625725 | 2.823045758375 |
| E3 / e3-03 | 2.85157407075 | 2.9591245935000003 | 2.905349332125 |
| E4 / e4-01 | 2.840438019 | 2.8883254967500003 | 2.864381757875 |
| E4 / e4-02 | 2.79224514725 | 2.78970118225 | 2.79097316475 |
| E4 / e4-03 | 2.7095089592500003 | 2.8109044505000003 | 2.7602067048750003 |
| E5 / e5-01 | 2.29359785525 | 2.3151835595 | 2.304390707375 |
| E5 / e5-02 | 2.3374690190000003 | 2.3534030392500003 | 2.3454360291250005 |
| E5 / e5-03 | 2.3726289355 | 2.4096597507500004 | 2.391144343125 |
| E6 / e6-01 | 2.0566041795000003 | 2.08688856825 | 2.0717463738750004 |
| E6 / e6-02 | 1.9660965945000002 | 1.97860617725 | 1.9723513858750001 |
| E6 / e6-03 | 1.8950079935 | 1.89962924175 | 1.8973186176249999 |
| E6.Ax / e6-ax-01 | 1.9172674687500002 | 1.8366458545000002 | 1.8769566616250002 |
| E6.Ax / e6-ax-02 | 1.8281479900000002 | 1.830940889 | 1.8295444395000002 |
| E6.Ax / e6-ax-03 | 1.8093066627499998 | 1.8581074597500002 | 1.8337070612500002 |

</details>

## Single-Core / HTML5 Browser / score

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Relative score; higher is better.

![Single-Core / HTML5 Browser / score — VM variation](charts/details/gb7_single_103_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,178.5 | 1,178 | 1,181 | 3 |
| E4 | 1,367.5 | 1,367 | 1,377.5 | 3 |
| E5 | 1,791.5 | 1,790.5 | 1,793.5 | 3 |
| E6 | 2,279.5 | 2,276 | 2,286 | 3 |
| E6.Ax | 2,326.5 | 2,304 | 2,328.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,183 | 1,179 | 1,181 |
| E3 / e3-02 | 1,181 | 1,176 | 1,178.5 |
| E3 / e3-03 | 1,175 | 1,181 | 1,178 |
| E4 / e4-01 | 1,372 | 1,363 | 1,367.5 |
| E4 / e4-02 | 1,365 | 1,369 | 1,367 |
| E4 / e4-03 | 1,372 | 1,383 | 1,377.5 |
| E5 / e5-01 | 1,782 | 1,801 | 1,791.5 |
| E5 / e5-02 | 1,795 | 1,792 | 1,793.5 |
| E5 / e5-03 | 1,789 | 1,792 | 1,790.5 |
| E6 / e6-01 | 2,296 | 2,276 | 2,286 |
| E6 / e6-02 | 2,279 | 2,273 | 2,276 |
| E6 / e6-03 | 2,284 | 2,275 | 2,279.5 |
| E6.Ax / e6-ax-01 | 2,274 | 2,334 | 2,304 |
| E6.Ax / e6-ax-02 | 2,335 | 2,322 | 2,328.5 |
| E6.Ax / e6-ax-03 | 2,326 | 2,327 | 2,326.5 |

</details>

## Single-Core / HTML5 Browser / throughput

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / HTML5 Browser / throughput — VM variation](charts/details/gb7_single_103_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 14.73710784326975 | 14.730860447611963 | 14.766030852146386 | 3 |
| E4 | 17.09657614164891 | 17.09106305332723 | 17.215142096953528 | 3 |
| E5 | 22.395421845372894 | 22.37888206743934 | 22.416012922050015 | 3 |
| E6 | 28.49933799183168 | 28.45395400277014 | 28.577235880672 | 3 |
| E6.Ax | 29.08503363374868 | 28.80080774084157 | 29.108237539729004 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 14.793183201881332 | 14.738878502411442 | 14.766030852146386 |
| E3 / e3-02 | 14.76874168758104 | 14.70547399895846 | 14.73710784326975 |
| E3 / e3-03 | 14.693019627103668 | 14.768701268120259 | 14.730860447611963 |
| E4 / e4-01 | 17.155397033491962 | 17.037755249805855 | 17.09657614164891 |
| E4 / e4-02 | 17.068382708209445 | 17.113743398445013 | 17.09106305332723 |
| E4 / e4-03 | 17.145126487107124 | 17.28515770679993 | 17.215142096953528 |
| E5 / e5-01 | 22.28091302508155 | 22.509930665664236 | 22.395421845372894 |
| E5 / e5-02 | 22.437098984797416 | 22.39492685930262 | 22.416012922050015 |
| E5 / e5-03 | 22.362152725141065 | 22.39561140973761 | 22.37888206743934 |
| E6 / e6-01 | 28.70213350017238 | 28.45233826117162 | 28.577235880672 |
| E6 / e6-02 | 28.492754986917724 | 28.41515301862255 | 28.45395400277014 |
| E6 / e6-03 | 28.55558639102789 | 28.443089592635474 | 28.49933799183168 |
| E6.Ax / e6-ax-01 | 28.422141754026878 | 29.179473727656266 | 28.80080774084157 |
| E6.Ax / e6-ax-02 | 29.18709958218083 | 29.029375497277172 | 29.108237539729004 |
| E6.Ax / e6-ax-03 | 29.07963568279981 | 29.090431584697548 | 29.08503363374868 |

</details>

## Single-Core / HTML5 Browser / internal runtime

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / HTML5 Browser / internal runtime — VM variation](charts/details/gb7_single_103_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.5428498553750001 | 0.541785882125 | 0.54308116075 | 3 |
| E4 | 0.46793548787500006 | 0.464714859 | 0.468081714 | 3 |
| E5 | 0.35722520462500007 | 0.35688804725 | 0.357480076375 | 3 |
| E6 | 0.28070936825000004 | 0.279948447375 | 0.281156526625 | 3 |
| E6.Ax | 0.27505556212500004 | 0.274838306875 | 0.277818011875 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.54078962525 | 0.542782139 | 0.541785882125 |
| E3 / e3-02 | 0.5416846045000001 | 0.54401510625 | 0.5428498553750001 |
| E3 / e3-03 | 0.5444762345 | 0.541686087 | 0.54308116075 |
| E4 / e4-01 | 0.4663255525 | 0.46954542325000004 | 0.46793548787500006 |
| E4 / e4-02 | 0.46870287225 | 0.46746055575 | 0.468081714 |
| E4 / e4-03 | 0.46660489825 | 0.46282481975 | 0.464714859 |
| E5 / e5-01 | 0.35905171350000004 | 0.35539869575000005 | 0.35722520462500007 |
| E5 / e5-02 | 0.35655233350000004 | 0.35722376100000003 | 0.35688804725 |
| E5 / e5-03 | 0.35774731075 | 0.35721284200000003 | 0.357480076375 |
| E6 / e6-01 | 0.27872492475 | 0.28117197000000005 | 0.279948447375 |
| E6 / e6-02 | 0.28077313000000004 | 0.28153992325000005 | 0.281156526625 |
| E6 / e6-03 | 0.28015533950000004 | 0.281263397 | 0.28070936825000004 |
| E6.Ax / e6-ax-01 | 0.28147069525 | 0.2741653285 | 0.277818011875 |
| E6.Ax / e6-ax-02 | 0.274093696 | 0.27558291775 | 0.274838306875 |
| E6.Ax / e6-ax-03 | 0.27510661025 | 0.27500451400000003 | 0.27505556212500004 |

</details>

## Single-Core / PDF Viewer / score

PDF Viewer exercises document rendering and processing. Single-thread execution. Relative score; higher is better.

![Single-Core / PDF Viewer / score — VM variation](charts/details/gb7_single_104_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,375.5 | 1,371.5 | 1,379.5 | 3 |
| E4 | 1,503.5 | 1,503 | 1,510 | 3 |
| E5 | 1,797.5 | 1,793.5 | 1,812.5 | 3 |
| E6 | 2,457 | 2,444 | 2,467 | 3 |
| E6.Ax | 2,500.5 | 2,486 | 2,508.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,380 | 1,379 | 1,379.5 |
| E3 / e3-02 | 1,379 | 1,372 | 1,375.5 |
| E3 / e3-03 | 1,368 | 1,375 | 1,371.5 |
| E4 / e4-01 | 1,499 | 1,507 | 1,503 |
| E4 / e4-02 | 1,508 | 1,512 | 1,510 |
| E4 / e4-03 | 1,499 | 1,508 | 1,503.5 |
| E5 / e5-01 | 1,800 | 1,825 | 1,812.5 |
| E5 / e5-02 | 1,807 | 1,788 | 1,797.5 |
| E5 / e5-03 | 1,808 | 1,779 | 1,793.5 |
| E6 / e6-01 | 2,462 | 2,452 | 2,457 |
| E6 / e6-02 | 2,450 | 2,438 | 2,444 |
| E6 / e6-03 | 2,471 | 2,463 | 2,467 |
| E6.Ax / e6-ax-01 | 2,462 | 2,510 | 2,486 |
| E6.Ax / e6-ax-02 | 2,503 | 2,514 | 2,508.5 |
| E6.Ax / e6-ax-03 | 2,500 | 2,501 | 2,500.5 |

</details>

## Single-Core / PDF Viewer / throughput

PDF Viewer exercises document rendering and processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / PDF Viewer / throughput — VM variation](charts/details/gb7_single_104_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 61,764,666.359074354 | 61,591,933.52504043 | 61,967,665.04333936 | 3 |
| E4 | 67,506,462.20472835 | 67,500,780.66784663 | 67,810,262.03888796 | 3 |
| E5 | 80,721,859.75198638 | 80,549,124.47767326 | 81,386,704.47968858 | 3 |
| E6 | 110,339,147.92324314 | 109,771,109.4304963 | 110,777,791.32937077 | 3 |
| E6.Ax | 112,286,605.7029705 | 111,632,612.10251346 | 112,637,647.49444291 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 61,988,514.87716474 | 61,946,815.209513985 | 61,967,665.04333936 |
| E3 / e3-02 | 61,938,208.38470219 | 61,591,124.33344651 | 61,764,666.359074354 |
| E3 / e3-03 | 61,430,350.08964575 | 61,753,516.96043512 | 61,591,933.52504043 |
| E4 / e4-01 | 67,308,456.54411428 | 67,693,104.791579 | 67,500,780.66784663 |
| E4 / e4-02 | 67,706,310.92595363 | 67,914,213.1518223 | 67,810,262.03888796 |
| E4 / e4-03 | 67,316,091.17173064 | 67,696,833.23772606 | 67,506,462.20472835 |
| E5 / e5-01 | 80,831,392.39854531 | 81,942,016.56083186 | 81,386,704.47968858 |
| E5 / e5-02 | 81,130,209.01663728 | 80,313,510.4873355 | 80,721,859.75198638 |
| E5 / e5-03 | 81,198,162.43194233 | 79,900,086.52340421 | 80,549,124.47767326 |
| E6 / e6-01 | 110,558,292.22735168 | 110,120,003.6191346 | 110,339,147.92324314 |
| E6 / e6-02 | 110,042,478.35084456 | 109,499,740.51014806 | 109,771,109.4304963 |
| E6 / e6-03 | 110,969,937.8214592 | 110,585,644.83728231 | 110,777,791.32937077 |
| E6.Ax / e6-ax-01 | 110,543,191.23054633 | 112,722,032.9744806 | 111,632,612.10251346 |
| E6.Ax / e6-ax-02 | 112,398,878.2701284 | 112,876,416.71875742 | 112,637,647.49444291 |
| E6.Ax / e6-ax-03 | 112,254,257.78965141 | 112,318,953.61628959 | 112,286,605.7029705 |

</details>

## Single-Core / PDF Viewer / internal runtime

PDF Viewer exercises document rendering and processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / PDF Viewer / internal runtime — VM variation](charts/details/gb7_single_104_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1.1709576887500002 | 1.167112689125 | 1.1742404180000001 | 3 |
| E4 | 1.071361360125 | 1.066555529875 | 1.0714517137500001 | 3 |
| E5 | 0.895978995875 | 0.8886784105000001 | 0.8979357185000001 | 3 |
| E6 | 0.6554656860000001 | 0.652869647625 | 0.6588589873749999 | 3 |
| E6.Ax | 0.644095041875 | 0.642090514125 | 0.647930091375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1.16671999875 | 1.1675053795 | 1.167112689125 |
| E3 / e3-02 | 1.167667614 | 1.1742477635000002 | 1.1709576887500002 |
| E3 / e3-03 | 1.1773209805 | 1.1711598555 | 1.1742404180000001 |
| E4 / e4-01 | 1.07450450825 | 1.06839891925 | 1.0714517137500001 |
| E4 / e4-02 | 1.0681905277500001 | 1.064920532 | 1.066555529875 |
| E4 / e4-03 | 1.0743826437500001 | 1.0683400765 | 1.071361360125 |
| E5 / e5-01 | 0.8947419790000002 | 0.8826148420000001 | 0.8886784105000001 |
| E5 / e5-02 | 0.89144648925 | 0.9005115025 | 0.895978995875 |
| E5 / e5-03 | 0.89070045225 | 0.90517098475 | 0.8979357185000001 |
| E6 / e6-01 | 0.6541638672500001 | 0.65676750475 | 0.6554656860000001 |
| E6 / e6-02 | 0.6572301995 | 0.66048777525 | 0.6588589873749999 |
| E6 / e6-03 | 0.651737231 | 0.6540020642500001 | 0.652869647625 |
| E6.Ax / e6-ax-01 | 0.65425323075 | 0.6416069520000001 | 0.647930091375 |
| E6.Ax / e6-ax-02 | 0.64345161725 | 0.640729411 | 0.642090514125 |
| E6.Ax / e6-ax-03 | 0.644280595 | 0.6439094887500001 | 0.644095041875 |

</details>

## Single-Core / Photo Library / score

Photo Library exercises photo-library processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Photo Library / score — VM variation](charts/details/gb7_single_105_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,174.5 | 1,173 | 1,186.5 | 3 |
| E4 | 1,303.5 | 1,298.5 | 1,307.5 | 3 |
| E5 | 1,814 | 1,813.5 | 1,814 | 3 |
| E6 | 2,291.5 | 2,257.5 | 2,311 | 3 |
| E6.Ax | 2,329.5 | 2,305 | 2,338 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,189 | 1,184 | 1,186.5 |
| E3 / e3-02 | 1,176 | 1,173 | 1,174.5 |
| E3 / e3-03 | 1,172 | 1,174 | 1,173 |
| E4 / e4-01 | 1,300 | 1,297 | 1,298.5 |
| E4 / e4-02 | 1,303 | 1,304 | 1,303.5 |
| E4 / e4-03 | 1,312 | 1,303 | 1,307.5 |
| E5 / e5-01 | 1,820 | 1,808 | 1,814 |
| E5 / e5-02 | 1,815 | 1,813 | 1,814 |
| E5 / e5-03 | 1,814 | 1,813 | 1,813.5 |
| E6 / e6-01 | 2,319 | 2,303 | 2,311 |
| E6 / e6-02 | 2,264 | 2,251 | 2,257.5 |
| E6 / e6-03 | 2,293 | 2,290 | 2,291.5 |
| E6.Ax / e6-ax-01 | 2,281 | 2,329 | 2,305 |
| E6.Ax / e6-ax-02 | 2,341 | 2,335 | 2,338 |
| E6.Ax / e6-ax-03 | 2,329 | 2,330 | 2,329.5 |

</details>

## Single-Core / Photo Library / throughput

Photo Library exercises photo-library processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Photo Library / throughput — VM variation](charts/details/gb7_single_105_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 4.023726331047822 | 4.019045367281745 | 4.066162594366121 | 3 |
| E4 | 4.467063677585932 | 4.449966920677079 | 4.479936439883099 | 3 |
| E5 | 6.216181692872173 | 6.213727796284331 | 6.216675193459315 | 3 |
| E6 | 7.852221703339852 | 7.736115045927773 | 7.918151808757045 | 3 |
| E6.Ax | 7.982656556488272 | 7.898458716140707 | 8.01083297373827 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 4.075049360228176 | 4.057275828504067 | 4.066162594366121 |
| E3 / e3-02 | 4.029459047704218 | 4.017993614391426 | 4.023726331047822 |
| E3 / e3-03 | 4.014564664295767 | 4.023526070267724 | 4.019045367281745 |
| E4 / e4-01 | 4.453866484346256 | 4.4460673570079035 | 4.449966920677079 |
| E4 / e4-02 | 4.464596993694859 | 4.469530361477005 | 4.467063677585932 |
| E4 / e4-03 | 4.494411619098237 | 4.465461260667962 | 4.479936439883099 |
| E5 / e5-01 | 6.2379382551745755 | 6.195412131744054 | 6.216675193459315 |
| E5 / e5-02 | 6.218351320404654 | 6.214012065339691 | 6.216181692872173 |
| E5 / e5-03 | 6.215117342350927 | 6.212338250217736 | 6.213727796284331 |
| E6 / e6-01 | 7.945717510513533 | 7.890586107000558 | 7.918151808757045 |
| E6 / e6-02 | 7.757464195524206 | 7.7147658963313415 | 7.736115045927773 |
| E6 / e6-03 | 7.857518076782639 | 7.846925329897067 | 7.852221703339852 |
| E6.Ax / e6-ax-01 | 7.81693379945727 | 7.979983632824144 | 7.898458716140707 |
| E6.Ax / e6-ax-02 | 8.021252712798946 | 8.000413234677593 | 8.01083297373827 |
| E6.Ax / e6-ax-03 | 7.980835105896346 | 7.984478007080198 | 7.982656556488272 |

</details>

## Single-Core / Photo Library / internal runtime

Photo Library exercises photo-library processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Photo Library / internal runtime — VM variation](charts/details/gb7_single_105_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.9823162340000007 | 2.9511995747500004 | 2.9857873745 | 3 |
| E4 | 2.68632921425 | 2.678637396625 | 2.69665133 | 3 |
| E5 | 1.930445739 | 1.9303148406250001 | 1.931207963 | 3 |
| E6 | 1.52823059675 | 1.51552353725 | 1.551177990375 | 3 |
| E6.Ax | 1.503259039125 | 1.4979740985000003 | 1.519445628375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.9447496065000003 | 2.957649543 | 2.9511995747500004 |
| E3 / e3-02 | 2.9780672437500004 | 2.9865652242500005 | 2.9823162340000007 |
| E3 / e3-03 | 2.98911613175 | 2.98245861725 | 2.9857873745 |
| E4 / e4-01 | 2.6942882195 | 2.6990144405 | 2.69665133 |
| E4 / e4-02 | 2.6878125880000003 | 2.6848458405 | 2.68632921425 |
| E4 / e4-03 | 2.6699824175 | 2.6872923757500002 | 2.678637396625 |
| E5 / e5-01 | 1.9237125327500002 | 1.9369171485 | 1.9303148406250001 |
| E5 / e5-02 | 1.9297719575 | 1.9311195205 | 1.930445739 |
| E5 / e5-03 | 1.9307760962500002 | 1.93163982975 | 1.931207963 |
| E6 / e6-01 | 1.5102474992500001 | 1.52079957525 | 1.51552353725 |
| E6 / e6-02 | 1.546897246 | 1.5554587347500002 | 1.551177990375 |
| E6 / e6-03 | 1.5271997955 | 1.529261398 | 1.52823059675 |
| E6.Ax / e6-ax-01 | 1.535128774 | 1.50376248275 | 1.519445628375 |
| E6.Ax / e6-ax-02 | 1.4960256745000002 | 1.4999225225000001 | 1.4979740985000003 |
| E6.Ax / e6-ax-03 | 1.5036020467500002 | 1.5029160315 | 1.503259039125 |

</details>

## Single-Core / Clang / score

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Relative score; higher is better.

![Single-Core / Clang / score — VM variation](charts/details/gb7_single_201_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,181.5 | 1,176 | 1,184.5 | 3 |
| E4 | 1,185.5 | 1,181 | 1,205 | 3 |
| E5 | 1,660 | 1,657.5 | 1,669.5 | 3 |
| E6 | 1,966 | 1,925.5 | 1,991.5 | 3 |
| E6.Ax | 1,981 | 1,967.5 | 1,995.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,186 | 1,183 | 1,184.5 |
| E3 / e3-02 | 1,178 | 1,185 | 1,181.5 |
| E3 / e3-03 | 1,177 | 1,175 | 1,176 |
| E4 / e4-01 | 1,181 | 1,190 | 1,185.5 |
| E4 / e4-02 | 1,179 | 1,183 | 1,181 |
| E4 / e4-03 | 1,205 | 1,205 | 1,205 |
| E5 / e5-01 | 1,678 | 1,661 | 1,669.5 |
| E5 / e5-02 | 1,662 | 1,653 | 1,657.5 |
| E5 / e5-03 | 1,665 | 1,655 | 1,660 |
| E6 / e6-01 | 1,909 | 1,942 | 1,925.5 |
| E6 / e6-02 | 2,013 | 1,970 | 1,991.5 |
| E6 / e6-03 | 1,967 | 1,965 | 1,966 |
| E6.Ax / e6-ax-01 | 1,959 | 1,976 | 1,967.5 |
| E6.Ax / e6-ax-02 | 1,977 | 1,985 | 1,981 |
| E6.Ax / e6-ax-03 | 1,971 | 2,020 | 1,995.5 |

</details>

## Single-Core / Clang / throughput

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Clang / throughput — VM variation](charts/details/gb7_single_201_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 6,392.352787038675 | 6,358.293989400136 | 6,406.213078839082 | 3 |
| E4 | 6,410.49989814769 | 6,388.910897387381 | 6,515.709514512893 | 3 |
| E5 | 8,976.348958030427 | 8,964.22694062856 | 9,030.664535696505 | 3 |
| E6 | 10,633.172920686351 | 10,414.16732639862 | 10,771.363789806317 | 3 |
| E6.Ax | 10,714.869704880903 | 10,640.26244909002 | 10,791.079936530707 | 3 |

Unit: lines/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 6,415.162371130239 | 6,397.263786547925 | 6,406.213078839082 |
| E3 / e3-02 | 6,372.893328844281 | 6,411.812245233069 | 6,392.352787038675 |
| E3 / e3-03 | 6,364.024913917285 | 6,352.5630648829865 | 6,358.293989400136 |
| E4 / e4-01 | 6,386.671839767407 | 6,434.327956527974 | 6,410.49989814769 |
| E4 / e4-02 | 6,377.846022365911 | 6,399.97577240885 | 6,388.910897387381 |
| E4 / e4-03 | 6,515.320571574692 | 6,516.098457451095 | 6,515.709514512893 |
| E5 / e5-01 | 9,075.235646210984 | 8,986.093425182025 | 9,030.664535696505 |
| E5 / e5-02 | 8,989.222242384461 | 8,939.231638872656 | 8,964.22694062856 |
| E5 / e5-03 | 9,003.711087634842 | 8,948.986828426012 | 8,976.348958030427 |
| E6 / e6-01 | 10,324.162394400866 | 10,504.172258396373 | 10,414.16732639862 |
| E6 / e6-02 | 10,888.750411924944 | 10,653.97716768769 | 10,771.363789806317 |
| E6 / e6-03 | 10,638.122825522887 | 10,628.223015849815 | 10,633.172920686351 |
| E6.Ax / e6-ax-01 | 10,593.272020445702 | 10,687.25287773434 | 10,640.26244909002 |
| E6.Ax / e6-ax-02 | 10,695.06592348199 | 10,734.673486279815 | 10,714.869704880903 |
| E6.Ax / e6-ax-03 | 10,658.004963275494 | 10,924.154909785919 | 10,791.079936530707 |

</details>

## Single-Core / Clang / internal runtime

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Clang / internal runtime — VM variation](charts/details/gb7_single_201_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1.22334807375 | 1.2206923442500002 | 1.229890654 | 3 |
| E4 | 1.2198905186250002 | 1.2001762832500003 | 1.223999454875 | 3 |
| E5 | 0.8711863475000001 | 0.865959583 | 0.872363099625 | 3 |
| E6 | 0.7354344515 | 0.72608529625 | 0.750956260125 | 3 |
| E6.Ax | 0.72982938 | 0.7247828268750001 | 0.734958612 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1.21898707275 | 1.22239761575 | 1.2206923442500002 |
| E3 / e3-02 | 1.22707216275 | 1.2196239847500001 | 1.22334807375 |
| E3 / e3-03 | 1.228782116 | 1.230999192 | 1.229890654 |
| E4 / e4-01 | 1.2244248955 | 1.21535614175 | 1.2198905186250002 |
| E4 / e4-02 | 1.22611928425 | 1.2218796255000002 | 1.223999454875 |
| E4 / e4-03 | 1.2002479255000003 | 1.200104641 | 1.2001762832500003 |
| E5 / e5-01 | 0.8616856140000001 | 0.870233552 | 0.865959583 |
| E5 / e5-02 | 0.8699306557500001 | 0.8747955435 | 0.872363099625 |
| E5 / e5-03 | 0.8685307562500001 | 0.87384193875 | 0.8711863475000001 |
| E6 / e6-01 | 0.757446435 | 0.7444660852500001 | 0.750956260125 |
| E6 / e6-02 | 0.7181723985 | 0.733998194 | 0.72608529625 |
| E6 / e6-03 | 0.7350920955 | 0.7357768075000001 | 0.7354344515 |
| E6.Ax / e6-ax-01 | 0.7382043985000001 | 0.7317128255 | 0.734958612 |
| E6.Ax / e6-ax-02 | 0.73117828875 | 0.72848047125 | 0.72982938 |
| E6.Ax / e6-ax-03 | 0.7337208067500001 | 0.7158448470000001 | 0.7247828268750001 |

</details>

## Single-Core / Text Processing / score

Text Processing exercises document/text transformations. Single-thread execution. Relative score; higher is better.

![Single-Core / Text Processing / score — VM variation](charts/details/gb7_single_202_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,118.5 | 1,115.5 | 1,124 | 3 |
| E4 | 1,295 | 1,290.5 | 1,301.5 | 3 |
| E5 | 1,665.5 | 1,657 | 1,667 | 3 |
| E6 | 2,261 | 2,239 | 2,271.5 | 3 |
| E6.Ax | 2,286.5 | 2,286 | 2,301.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,117 | 1,114 | 1,115.5 |
| E3 / e3-02 | 1,132 | 1,116 | 1,124 |
| E3 / e3-03 | 1,125 | 1,112 | 1,118.5 |
| E4 / e4-01 | 1,293 | 1,288 | 1,290.5 |
| E4 / e4-02 | 1,299 | 1,291 | 1,295 |
| E4 / e4-03 | 1,305 | 1,298 | 1,301.5 |
| E5 / e5-01 | 1,670 | 1,664 | 1,667 |
| E5 / e5-02 | 1,672 | 1,659 | 1,665.5 |
| E5 / e5-03 | 1,655 | 1,659 | 1,657 |
| E6 / e6-01 | 2,272 | 2,271 | 2,271.5 |
| E6 / e6-02 | 2,243 | 2,235 | 2,239 |
| E6 / e6-03 | 2,260 | 2,262 | 2,261 |
| E6.Ax / e6-ax-01 | 2,290 | 2,283 | 2,286.5 |
| E6.Ax / e6-ax-02 | 2,297 | 2,306 | 2,301.5 |
| E6.Ax / e6-ax-03 | 2,276 | 2,296 | 2,286 |

</details>

## Single-Core / Text Processing / throughput

Text Processing exercises document/text transformations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Text Processing / throughput — VM variation](charts/details/gb7_single_202_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 65.99663757403671 | 65.8125331928491 | 66.2893769170461 | 3 |
| E4 | 76.38431552545126 | 76.14838657772418 | 76.8148984472524 | 3 |
| E5 | 98.26219980802438 | 97.75055397972224 | 98.33869047545035 | 3 |
| E6 | 133.4095994792649 | 132.0854974263459 | 133.9956888741832 | 3 |
| E6.Ax | 134.89022732240136 | 134.88570363898472 | 135.80112111655103 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 65.88896091038777 | 65.73610547531044 | 65.8125331928491 |
| E3 / e3-02 | 66.75903531119526 | 65.81971852289693 | 66.2893769170461 |
| E3 / e3-03 | 66.36531605247987 | 65.62795909559355 | 65.99663757403671 |
| E4 / e4-01 | 76.29628027705195 | 76.00049287839641 | 76.14838657772418 |
| E4 / e4-02 | 76.62804677402875 | 76.14058427687377 | 76.38431552545126 |
| E4 / e4-03 | 77.02226898416684 | 76.60752791033798 | 76.8148984472524 |
| E5 / e5-01 | 98.528547945594 | 98.1488330053067 | 98.33869047545035 |
| E5 / e5-02 | 98.61703661668008 | 97.90736299936866 | 98.26219980802438 |
| E5 / e5-03 | 97.62481622417366 | 97.87629173527083 | 97.75055397972224 |
| E6 / e6-01 | 134.0331468705697 | 133.9582308777967 | 133.9956888741832 |
| E6 / e6-02 | 132.3215207375028 | 131.849474115189 | 132.0854974263459 |
| E6 / e6-03 | 133.34379782707572 | 133.47540113145405 | 133.4095994792649 |
| E6.Ax / e6-ax-01 | 135.0871273702777 | 134.693327274525 | 134.89022732240136 |
| E6.Ax / e6-ax-02 | 135.53949944578736 | 136.0627427873147 | 135.80112111655103 |
| E6.Ax / e6-ax-03 | 134.3076450766145 | 135.46376220135494 | 134.88570363898472 |

</details>

## Single-Core / Text Processing / internal runtime

Text Processing exercises document/text transformations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Text Processing / internal runtime — VM variation](charts/details/gb7_single_202_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.87902439425 | 2.866364819125 | 2.8869919910000004 | 3 |
| E4 | 2.4874469740000005 | 2.4734965293749998 | 2.495137786 | 3 |
| E5 | 1.9336273566250002 | 1.9321053320000001 | 1.9437262157500002 | 3 |
| E6 | 1.424185718 | 1.417956177875 | 1.4384668292500002 | 3 |
| E6.Ax | 1.4085557465 | 1.3991099897500001 | 1.4086258547500001 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.8836393437500005 | 2.89034463825 | 2.8869919910000004 |
| E3 / e3-02 | 2.846056704 | 2.8866729342500004 | 2.866364819125 |
| E3 / e3-03 | 2.8629412364999998 | 2.8951075520000003 | 2.87902439425 |
| E4 / e4-01 | 2.490291785 | 2.499983787 | 2.495137786 |
| E4 / e4-02 | 2.4795098922500003 | 2.4953840557500007 | 2.4874469740000005 |
| E4 / e4-03 | 2.46681904475 | 2.480174014 | 2.4734965293749998 |
| E5 / e5-01 | 1.9283751152500002 | 1.93583554875 | 1.9321053320000001 |
| E5 / e5-02 | 1.9266447920000003 | 1.9406099212500003 | 1.9336273566250002 |
| E5 / e5-03 | 1.9462264550000001 | 1.9412259765000002 | 1.9437262157500002 |
| E6 / e6-01 | 1.4175597935000002 | 1.41835256225 | 1.417956177875 |
| E6 / e6-02 | 1.4358964357500001 | 1.4410372227500001 | 1.4384668292500002 |
| E6 / e6-03 | 1.4248881695 | 1.4234832665 | 1.424185718 |
| E6.Ax / e6-ax-01 | 1.4064996695 | 1.4106118235 | 1.4085557465 |
| E6.Ax / e6-ax-02 | 1.4018053835000002 | 1.396414596 | 1.3991099897500001 |
| E6.Ax / e6-ax-03 | 1.41466258225 | 1.4025891272500002 | 1.4086258547500001 |

</details>

## Single-Core / Asset Compression / score

Asset Compression exercises compression of application assets. Single-thread execution. Relative score; higher is better.

![Single-Core / Asset Compression / score — VM variation](charts/details/gb7_single_203_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,263.5 | 1,257.5 | 1,275.5 | 3 |
| E4 | 1,431.5 | 1,396.5 | 1,433 | 3 |
| E5 | 1,754.5 | 1,754 | 1,755.5 | 3 |
| E6 | 2,181 | 2,180 | 2,186.5 | 3 |
| E6.Ax | 2,185 | 2,184 | 2,194 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,277 | 1,274 | 1,275.5 |
| E3 / e3-02 | 1,263 | 1,264 | 1,263.5 |
| E3 / e3-03 | 1,258 | 1,257 | 1,257.5 |
| E4 / e4-01 | 1,367 | 1,426 | 1,396.5 |
| E4 / e4-02 | 1,432 | 1,431 | 1,431.5 |
| E4 / e4-03 | 1,431 | 1,435 | 1,433 |
| E5 / e5-01 | 1,757 | 1,754 | 1,755.5 |
| E5 / e5-02 | 1,754 | 1,755 | 1,754.5 |
| E5 / e5-03 | 1,752 | 1,756 | 1,754 |
| E6 / e6-01 | 2,179 | 2,183 | 2,181 |
| E6 / e6-02 | 2,177 | 2,183 | 2,180 |
| E6 / e6-03 | 2,183 | 2,190 | 2,186.5 |
| E6.Ax / e6-ax-01 | 2,177 | 2,193 | 2,185 |
| E6.Ax / e6-ax-02 | 2,196 | 2,192 | 2,194 |
| E6.Ax / e6-ax-03 | 2,185 | 2,183 | 2,184 |

</details>

## Single-Core / Asset Compression / throughput

Asset Compression exercises compression of application assets. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Asset Compression / throughput — VM variation](charts/details/gb7_single_203_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 29,440,261.11845443 | 29,297,904.327476166 | 29,725,637.94880943 | 3 |
| E4 | 33,354,666.35564525 | 32,541,220.89516148 | 33,379,137.587055765 | 3 |
| E5 | 40,878,347.252162784 | 40,863,465.06219703 | 40,899,973.220927805 | 3 |
| E6 | 50,819,816.38613498 | 50,793,954.72458978 | 50,945,975.69023222 | 3 |
| E6.Ax | 50,903,901.48181196 | 50,889,412.70652971 | 51,118,477.70268516 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 29,764,082.619235817 | 29,687,193.278383046 | 29,725,637.94880943 |
| E3 / e3-02 | 29,420,456.155433353 | 29,460,066.081475507 | 29,440,261.11845443 |
| E3 / e3-03 | 29,318,743.97650872 | 29,277,064.67844361 | 29,297,904.327476166 |
| E4 / e4-01 | 31,861,047.77832507 | 33,221,394.011997886 | 32,541,220.89516148 |
| E4 / e4-02 | 33,373,446.7943339 | 33,335,885.9169566 | 33,354,666.35564525 |
| E4 / e4-03 | 33,329,492.730214726 | 33,428,782.443896804 | 33,379,137.587055765 |
| E5 / e5-01 | 40,929,995.74189456 | 40,869,950.69996105 | 40,899,973.220927805 |
| E5 / e5-02 | 40,878,191.08551078 | 40,878,503.41881478 | 40,878,347.252162784 |
| E5 / e5-03 | 40,812,870.71616501 | 40,914,059.408229046 | 40,863,465.06219703 |
| E6 / e6-01 | 50,776,386.55447396 | 50,863,246.217796 | 50,819,816.38613498 |
| E6 / e6-02 | 50,729,850.70971545 | 50,858,058.739464104 | 50,793,954.72458978 |
| E6 / e6-03 | 50,867,953.23736226 | 51,023,998.14310218 | 50,945,975.69023222 |
| E6.Ax / e6-ax-01 | 50,719,333.06273782 | 51,088,469.9008861 | 50,903,901.48181196 |
| E6.Ax / e6-ax-02 | 51,154,506.812336355 | 51,082,448.59303398 | 51,118,477.70268516 |
| E6.Ax / e6-ax-03 | 50,906,938.769845195 | 50,871,886.64321421 | 50,889,412.70652971 |

</details>

## Single-Core / Asset Compression / internal runtime

Asset Compression exercises compression of application assets. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Asset Compression / internal runtime — VM variation](charts/details/gb7_single_203_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 3.050112812375 | 3.0208343166250002 | 3.0649332945000003 | 3 |
| E4 | 2.692160206625 | 2.6901916024999997 | 2.760662403125 | 3 |
| E5 | 2.1966660356250003 | 2.195505725625 | 2.19746941475 | 3 |
| E6 | 1.7669513383750002 | 1.7625786216250001 | 1.7678525035 | 3 |
| E6.Ax | 1.7640545206250002 | 1.7566274592500002 | 1.76453377775 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 3.0169274205 | 3.0247412127500004 | 3.0208343166250002 |
| E3 / e3-02 | 3.052164675 | 3.04806094975 | 3.050112812375 |
| E3 / e3-03 | 3.0627532022500006 | 3.0671133867500004 | 3.0649332945000003 |
| E4 / e4-01 | 2.81836547325 | 2.702959333 | 2.760662403125 |
| E4 / e4-02 | 2.69064437825 | 2.693676035 | 2.692160206625 |
| E4 / e4-03 | 2.69419272975 | 2.6861904752499997 | 2.6901916024999997 |
| E5 / e5-01 | 2.19389412025 | 2.197117331 | 2.195505725625 |
| E5 / e5-02 | 2.1966744275 | 2.19665764375 | 2.1966660356250003 |
| E5 / e5-03 | 2.200190171 | 2.1947486585 | 2.19746941475 |
| E6 / e6-01 | 1.7684613477500002 | 1.7654413290000002 | 1.7669513383750002 |
| E6 / e6-02 | 1.7700836045 | 1.7656214025 | 1.7678525035 |
| E6 / e6-03 | 1.7652779655000002 | 1.75987927775 | 1.7625786216250001 |
| E6.Ax / e6-ax-01 | 1.7704506660000001 | 1.7576583752500001 | 1.7640545206250002 |
| E6.Ax / e6-ax-02 | 1.7553893605 | 1.7578655580000002 | 1.7566274592500002 |
| E6.Ax / e6-ax-03 | 1.7639260810000001 | 1.7651414745000003 | 1.76453377775 |

</details>

## Single-Core / HDR / score

HDR exercises high-dynamic-range image processing. Single-thread execution. Relative score; higher is better.

![Single-Core / HDR / score — VM variation](charts/details/gb7_single_403_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,061 | 1,057.5 | 1,063.5 | 3 |
| E4 | 1,435 | 1,394 | 1,442 | 3 |
| E5 | 1,794.5 | 1,771.5 | 1,797 | 3 |
| E6 | 2,232 | 2,181 | 2,255.5 | 3 |
| E6.Ax | 2,272.5 | 2,260 | 2,285 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,063 | 1,059 | 1,061 |
| E3 / e3-02 | 1,061 | 1,066 | 1,063.5 |
| E3 / e3-03 | 1,056 | 1,059 | 1,057.5 |
| E4 / e4-01 | 1,412 | 1,376 | 1,394 |
| E4 / e4-02 | 1,436 | 1,448 | 1,442 |
| E4 / e4-03 | 1,439 | 1,431 | 1,435 |
| E5 / e5-01 | 1,797 | 1,797 | 1,797 |
| E5 / e5-02 | 1,798 | 1,791 | 1,794.5 |
| E5 / e5-03 | 1,759 | 1,784 | 1,771.5 |
| E6 / e6-01 | 2,256 | 2,255 | 2,255.5 |
| E6 / e6-02 | 2,227 | 2,237 | 2,232 |
| E6 / e6-03 | 2,245 | 2,117 | 2,181 |
| E6.Ax / e6-ax-01 | 2,230 | 2,290 | 2,260 |
| E6.Ax / e6-ax-02 | 2,283 | 2,287 | 2,285 |
| E6.Ax / e6-ax-03 | 2,275 | 2,270 | 2,272.5 |

</details>

## Single-Core / HDR / throughput

HDR exercises high-dynamic-range image processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / HDR / throughput — VM variation](charts/details/gb7_single_403_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 64,082,301.96746555 | 63,907,264.94409761 | 64,240,212.457008705 | 3 |
| E4 | 86,718,951.21965463 | 84,210,004.0642258 | 87,132,859.76986888 | 3 |
| E5 | 108,451,054.50864348 | 107,049,420.01714507 | 108,578,572.99355617 | 3 |
| E6 | 134,860,079.56502914 | 131,779,000.67331356 | 136,287,724.48875812 | 3 |
| E6.Ax | 137,321,073.13087934 | 136,536,738.65190846 | 138,067,137.38324827 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 64,200,164.30912018 | 63,964,439.62581093 | 64,082,301.96746555 |
| E3 / e3-02 | 64,099,873.90107193 | 64,380,551.01294548 | 64,240,212.457008705 |
| E3 / e3-03 | 63,818,184.74295132 | 63,996,345.1452439 | 63,907,264.94409761 |
| E4 / e4-01 | 85,307,047.60196449 | 83,112,960.5264871 | 84,210,004.0642258 |
| E4 / e4-02 | 86,782,115.86060284 | 87,483,603.67913492 | 87,132,859.76986888 |
| E4 / e4-03 | 86,956,925.96354349 | 86,480,976.47576578 | 86,718,951.21965463 |
| E5 / e5-01 | 108,601,923.96892498 | 108,555,222.01818736 | 108,578,572.99355617 |
| E5 / e5-02 | 108,658,434.44581112 | 108,243,674.57147583 | 108,451,054.50864348 |
| E5 / e5-03 | 106,291,530.27076066 | 107,807,309.76352948 | 107,049,420.01714507 |
| E6 / e6-01 | 136,321,725.72752312 | 136,253,723.24999312 | 136,287,724.48875812 |
| E6 / e6-02 | 134,531,647.89817083 | 135,188,511.23188746 | 134,860,079.56502914 |
| E6 / e6-03 | 135,622,382.10179693 | 127,935,619.24483019 | 131,779,000.67331356 |
| E6.Ax / e6-ax-01 | 134,733,298.9370634 | 138,340,178.36675355 | 136,536,738.65190846 |
| E6.Ax / e6-ax-02 | 137,948,703.1259558 | 138,185,571.64054075 | 138,067,137.38324827 |
| E6.Ax / e6-ax-03 | 137,482,670.7783148 | 137,159,475.4834439 | 137,321,073.13087934 |

</details>

## Single-Core / HDR / internal runtime

HDR exercises high-dynamic-range image processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / HDR / internal runtime — VM variation](charts/details/gb7_single_403_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1.03700595575 | 1.03445830275 | 1.0398447371250001 | 3 |
| E4 | 0.7663146695 | 0.7626810481249999 | 0.7892742057500001 | 3 |
| E5 | 0.61275335025 | 0.6120315016250001 | 0.6208051856250001 | 3 |
| E6 | 0.49276181912500006 | 0.4875971653750001 | 0.504709235375 | 3 |
| E6.Ax | 0.48392860987499997 | 0.48131332450000003 | 0.486792788375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1.03509865925 | 1.03891325225 | 1.03700595575 |
| E3 / e3-02 | 1.0367181705000001 | 1.0321984350000002 | 1.03445830275 |
| E3 / e3-03 | 1.0412941745000002 | 1.0383952997500001 | 1.0398447371250001 |
| E4 / e4-01 | 0.7789919575 | 0.7995564540000001 | 0.7892742057500001 |
| E4 / e4-02 | 0.76575113825 | 0.759610958 | 0.7626810481249999 |
| E4 / e4-03 | 0.7642117435000001 | 0.7684175955 | 0.7663146695 |
| E5 / e5-01 | 0.6118998777500001 | 0.6121631255000001 | 0.6120315016250001 |
| E5 / e5-02 | 0.61158164425 | 0.61392505625 | 0.61275335025 |
| E5 / e5-03 | 0.6252003695 | 0.61641000175 | 0.6208051856250001 |
| E6 / e6-01 | 0.4874755190000001 | 0.48771881175000004 | 0.4875971653750001 |
| E6 / e6-02 | 0.49396186725 | 0.49156177100000004 | 0.49276181912500006 |
| E6 / e6-03 | 0.489989211 | 0.51942925975 | 0.504709235375 |
| E6.Ax / e6-ax-01 | 0.49322257025 | 0.4803630065 | 0.486792788375 |
| E6.Ax / e6-ax-02 | 0.48172619600000005 | 0.480900453 | 0.48131332450000003 |
| E6.Ax / e6-ax-03 | 0.483359129 | 0.48449809075 | 0.48392860987499997 |

</details>

## Single-Core / Photo Editor / score

Photo Editor exercises image-editing operations. Single-thread execution. Relative score; higher is better.

![Single-Core / Photo Editor / score — VM variation](charts/details/gb7_single_404_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,385.5 | 1,385 | 1,389.5 | 3 |
| E4 | 1,583.5 | 1,581.5 | 1,654 | 3 |
| E5 | 2,085 | 2,080 | 2,088.5 | 3 |
| E6 | 3,220 | 3,033.5 | 3,286.5 | 3 |
| E6.Ax | 3,312.5 | 3,107 | 3,401 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,340 | 1,439 | 1,389.5 |
| E3 / e3-02 | 1,333 | 1,438 | 1,385.5 |
| E3 / e3-03 | 1,436 | 1,334 | 1,385 |
| E4 / e4-01 | 1,517 | 1,650 | 1,583.5 |
| E4 / e4-02 | 1,513 | 1,650 | 1,581.5 |
| E4 / e4-03 | 1,660 | 1,648 | 1,654 |
| E5 / e5-01 | 2,097 | 2,073 | 2,085 |
| E5 / e5-02 | 2,093 | 2,084 | 2,088.5 |
| E5 / e5-03 | 2,083 | 2,077 | 2,080 |
| E6 / e6-01 | 3,314 | 3,126 | 3,220 |
| E6 / e6-02 | 3,221 | 2,846 | 3,033.5 |
| E6 / e6-03 | 3,290 | 3,283 | 3,286.5 |
| E6.Ax / e6-ax-01 | 3,020 | 3,194 | 3,107 |
| E6.Ax / e6-ax-02 | 3,197 | 3,428 | 3,312.5 |
| E6.Ax / e6-ax-03 | 3,396 | 3,406 | 3,401 |

</details>

## Single-Core / Photo Editor / throughput

Photo Editor exercises image-editing operations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Photo Editor / throughput — VM variation](charts/details/gb7_single_404_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 25.45835902626537 | 25.44862506694777 | 25.527568577221814 | 3 |
| E4 | 29.101035801541315 | 29.060643089805225 | 30.386893613648013 | 3 |
| E5 | 38.31684373139853 | 38.223101154385844 | 38.377209146921274 | 3 |
| E6 | 59.17154760162876 | 55.74355833007218 | 60.39068090510803 | 3 |
| E6.Ax | 60.86681676848894 | 57.09852156422576 | 62.497614926782404 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 24.62161470209944 | 26.433522452344192 | 25.527568577221814 |
| E3 / e3-02 | 24.491126211366687 | 26.425591841164053 | 25.45835902626537 |
| E3 / e3-03 | 26.387164166117067 | 24.510085967778476 | 25.44862506694777 |
| E4 / e4-01 | 27.87750589619878 | 30.32456570688385 | 29.101035801541315 |
| E4 / e4-02 | 27.802119556722143 | 30.31916662288831 | 29.060643089805225 |
| E4 / e4-03 | 30.498869272721038 | 30.274917954574985 | 30.386893613648013 |
| E5 / e5-01 | 38.53892087192717 | 38.09476659086989 | 38.31684373139853 |
| E5 / e5-02 | 38.45246759837906 | 38.301950695463496 | 38.377209146921274 |
| E5 / e5-03 | 38.2821665969432 | 38.1640357118285 | 38.223101154385844 |
| E6 / e6-01 | 60.89908059226901 | 57.44401461098852 | 59.17154760162876 |
| E6 / e6-02 | 59.19331965503967 | 52.29379700510469 | 55.74355833007218 |
| E6 / e6-03 | 60.45583765067236 | 60.3255241595437 | 60.39068090510803 |
| E6.Ax / e6-ax-01 | 55.50091082336624 | 58.696132305085285 | 57.09852156422576 |
| E6.Ax / e6-ax-02 | 58.7400491768461 | 62.99358436013178 | 60.86681676848894 |
| E6.Ax / e6-ax-03 | 62.40160563574609 | 62.593624217818714 | 62.497614926782404 |

</details>

## Single-Core / Photo Editor / internal runtime

Photo Editor exercises image-editing operations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Photo Editor / internal runtime — VM variation](charts/details/gb7_single_404_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.39336609787500004 | 0.3922273565 | 0.3934837211250001 | 3 |
| E4 | 0.344238896625 | 0.32909371787499997 | 0.344754587875 | 3 |
| E5 | 0.260990597125 | 0.26057232087500004 | 0.261622515625 | 3 |
| E6 | 0.16914431600000002 | 0.16558865525000002 | 0.180082625875 | 3 |
| E6.Ax | 0.16449396275 | 0.16000648362500003 | 0.17527310000000001 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.40614720525000003 | 0.37830750775 | 0.3922273565 |
| E3 / e3-02 | 0.40831115375000004 | 0.37842104200000004 | 0.39336609787500004 |
| E3 / e3-03 | 0.37897213725000006 | 0.40799530500000003 | 0.3934837211250001 |
| E4 / e4-01 | 0.35871214725 | 0.329765646 | 0.344238896625 |
| E4 / e4-02 | 0.35968480675000003 | 0.32982436900000006 | 0.344754587875 |
| E4 / e4-03 | 0.327881008 | 0.33030642775 | 0.32909371787499997 |
| E5 / e5-01 | 0.25947794525 | 0.262503249 | 0.260990597125 |
| E5 / e5-02 | 0.2600613335 | 0.26108330825000003 | 0.26057232087500004 |
| E5 / e5-03 | 0.26121823525 | 0.262026796 | 0.261622515625 |
| E6 / e6-01 | 0.1642060915 | 0.1740825405 | 0.16914431600000002 |
| E6 / e6-02 | 0.16893798250000003 | 0.19122726925000003 | 0.180082625875 |
| E6 / e6-03 | 0.16540999825000002 | 0.16576731225000002 | 0.16558865525000002 |
| E6.Ax / e6-ax-01 | 0.18017722325 | 0.17036897675 | 0.17527310000000001 |
| E6.Ax / e6-ax-02 | 0.17024160075 | 0.15874632475 | 0.16449396275 |
| E6.Ax / e6-ax-03 | 0.16025228675000003 | 0.15976068050000003 | 0.16000648362500003 |

</details>

## Single-Core / Ray Tracer / score

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Ray Tracer / score — VM variation](charts/details/gb7_single_501_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,375 | 1,347 | 1,387.5 | 3 |
| E4 | 1,467 | 1,448.5 | 1,482.5 | 3 |
| E5 | 1,698 | 1,663 | 1,705.5 | 3 |
| E6 | 2,071.5 | 2,002.5 | 2,084.5 | 3 |
| E6.Ax | 2,094 | 2,087.5 | 2,115.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,387 | 1,388 | 1,387.5 |
| E3 / e3-02 | 1,377 | 1,373 | 1,375 |
| E3 / e3-03 | 1,345 | 1,349 | 1,347 |
| E4 / e4-01 | 1,452 | 1,445 | 1,448.5 |
| E4 / e4-02 | 1,469 | 1,465 | 1,467 |
| E4 / e4-03 | 1,485 | 1,480 | 1,482.5 |
| E5 / e5-01 | 1,699 | 1,712 | 1,705.5 |
| E5 / e5-02 | 1,700 | 1,696 | 1,698 |
| E5 / e5-03 | 1,662 | 1,664 | 1,663 |
| E6 / e6-01 | 2,046 | 1,959 | 2,002.5 |
| E6 / e6-02 | 2,080 | 2,063 | 2,071.5 |
| E6 / e6-03 | 2,087 | 2,082 | 2,084.5 |
| E6.Ax / e6-ax-01 | 2,075 | 2,113 | 2,094 |
| E6.Ax / e6-ax-02 | 2,131 | 2,100 | 2,115.5 |
| E6.Ax / e6-ax-03 | 2,072 | 2,103 | 2,087.5 |

</details>

## Single-Core / Ray Tracer / throughput

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Ray Tracer / throughput — VM variation](charts/details/gb7_single_501_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 386,246.6025468613 | 378,356.2656727612 | 389,671.2495684559 | 3 |
| E4 | 412,208.6825460687 | 406,986.27857261454 | 416,566.56561012275 | 3 |
| E5 | 476,883.79781040153 | 467,128.879170536 | 479,103.4462824244 | 3 |
| E6 | 581,812.6899339568 | 562,604.3240279083 | 585,508.279059804 | 3 |
| E6.Ax | 588,145.9508064822 | 586,394.6055137655 | 594,330.8621313535 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 389,581.53186999465 | 389,760.96726691717 | 389,671.2495684559 |
| E3 / e3-02 | 386,813.8455682389 | 385,679.35952548374 | 386,246.6025468613 |
| E3 / e3-03 | 377,808.18439444934 | 378,904.34695107304 | 378,356.2656727612 |
| E4 / e4-01 | 408,004.33559548605 | 405,968.22154974303 | 406,986.27857261454 |
| E4 / e4-02 | 412,771.62336949364 | 411,645.7417226437 | 412,208.6825460687 |
| E4 / e4-03 | 417,251.0461160593 | 415,882.08510418626 | 416,566.56561012275 |
| E5 / e5-01 | 477,260.2256420495 | 480,946.6669227992 | 479,103.4462824244 |
| E5 / e5-02 | 477,468.8828700561 | 476,298.7127507469 | 476,883.79781040153 |
| E5 / e5-03 | 466,899.7140858156 | 467,358.0442552564 | 467,128.879170536 |
| E6 / e6-01 | 574,848.4659426162 | 550,360.1821132002 | 562,604.3240279083 |
| E6 / e6-02 | 584,242.9061801103 | 579,382.4736878033 | 581,812.6899339568 |
| E6 / e6-03 | 586,227.5699083906 | 584,788.9882112176 | 585,508.279059804 |
| E6.Ax / e6-ax-01 | 582,796.258884845 | 593,495.6427281194 | 588,145.9508064822 |
| E6.Ax / e6-ax-02 | 598,653.2366836048 | 590,008.487579102 | 594,330.8621313535 |
| E6.Ax / e6-ax-03 | 582,005.6016857176 | 590,783.6093418133 | 586,394.6055137655 |

</details>

## Single-Core / Ray Tracer / internal runtime

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Ray Tracer / internal runtime — VM variation](charts/details/gb7_single_501_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.122586355 | 2.103927462875 | 2.166851179 | 3 |
| E4 | 1.9888992245000003 | 1.968094132375 | 2.014429412375 | 3 |
| E5 | 1.71916353175 | 1.7112215350000002 | 1.755062112125 | 3 |
| E6 | 1.4091378862500001 | 1.40022142575 | 1.45791359925 | 3 |
| E6.Ax | 1.39405505325 | 1.3795066306250001 | 1.39818123025 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.10441187 | 2.10344305575 | 2.103927462875 |
| E3 / e3-02 | 2.11946911775 | 2.12570359225 | 2.122586355 |
| E3 / e3-03 | 2.1699900475000002 | 2.1637123105000002 | 2.166851179 |
| E4 / e4-01 | 2.009390412 | 2.01946841275 | 2.014429412375 |
| E4 / e4-02 | 1.9861830455000002 | 1.9916154035000004 | 1.9888992245000003 |
| E4 / e4-03 | 1.9648602625000002 | 1.9713280022500002 | 1.968094132375 |
| E5 / e5-01 | 1.7178049960000001 | 1.7046380740000002 | 1.7112215350000002 |
| E5 / e5-02 | 1.71705430325 | 1.72127276025 | 1.71916353175 |
| E5 / e5-03 | 1.7559231142500002 | 1.7542011100000001 | 1.755062112125 |
| E6 / e6-01 | 1.4261845487500002 | 1.48964264975 | 1.45791359925 |
| E6 / e6-02 | 1.4032519545000002 | 1.415023818 | 1.4091378862500001 |
| E6 / e6-03 | 1.3985012682500002 | 1.40194158325 | 1.40022142575 |
| E6.Ax / e6-ax-01 | 1.40673517975 | 1.38137492675 | 1.39405505325 |
| E6.Ax / e6-ax-02 | 1.3694739287500002 | 1.3895393325 | 1.3795066306250001 |
| E6.Ax / e6-ax-03 | 1.40864623575 | 1.3877162247500001 | 1.39818123025 |

</details>

## Single-Core / Structure from Motion / score

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Structure from Motion / score — VM variation](charts/details/gb7_single_502_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,506 | 1,495.5 | 1,519.5 | 3 |
| E4 | 1,570 | 1,567 | 1,593.5 | 3 |
| E5 | 1,857 | 1,845.5 | 1,858.5 | 3 |
| E6 | 2,665.5 | 2,324 | 2,727.5 | 3 |
| E6.Ax | 2,744.5 | 2,681 | 2,770 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,509 | 1,503 | 1,506 |
| E3 / e3-02 | 1,519 | 1,520 | 1,519.5 |
| E3 / e3-03 | 1,502 | 1,489 | 1,495.5 |
| E4 / e4-01 | 1,595 | 1,592 | 1,593.5 |
| E4 / e4-02 | 1,566 | 1,568 | 1,567 |
| E4 / e4-03 | 1,579 | 1,561 | 1,570 |
| E5 / e5-01 | 1,866 | 1,851 | 1,858.5 |
| E5 / e5-02 | 1,859 | 1,855 | 1,857 |
| E5 / e5-03 | 1,851 | 1,840 | 1,845.5 |
| E6 / e6-01 | 2,735 | 2,720 | 2,727.5 |
| E6 / e6-02 | 2,335 | 2,313 | 2,324 |
| E6 / e6-03 | 2,672 | 2,659 | 2,665.5 |
| E6.Ax / e6-ax-01 | 2,617 | 2,745 | 2,681 |
| E6.Ax / e6-ax-02 | 2,766 | 2,774 | 2,770 |
| E6.Ax / e6-ax-03 | 2,743 | 2,746 | 2,744.5 |

</details>

## Single-Core / Structure from Motion / throughput

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Structure from Motion / throughput — VM variation](charts/details/gb7_single_502_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 27,230.33669576716 | 27,032.43275832211 | 27,469.772294157014 | 3 |
| E4 | 28,382.92089754424 | 28,324.95469404317 | 28,808.815434994693 | 3 |
| E5 | 33,570.88656573009 | 33,361.736303600264 | 33,599.4440736126 | 3 |
| E6 | 48,192.83416549031 | 42,016.538277152045 | 49,308.81669831212 | 3 |
| E6.Ax | 49,614.81985702993 | 48,471.40286684826 | 50,076.12523322897 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 27,281.712795479707 | 27,178.960596054618 | 27,230.33669576716 |
| E3 / e3-02 | 27,465.71227621757 | 27,473.832312096456 | 27,469.772294157014 |
| E3 / e3-03 | 27,145.237437956563 | 26,919.62807868766 | 27,032.43275832211 |
| E4 / e4-01 | 28,829.352398438008 | 28,788.27847155138 | 28,808.815434994693 |
| E4 / e4-02 | 28,303.642242420574 | 28,346.267145665766 | 28,324.95469404317 |
| E4 / e4-03 | 28,541.826207410613 | 28,224.01558767787 | 28,382.92089754424 |
| E5 / e5-01 | 33,730.27565487934 | 33,468.61249234585 | 33,599.4440736126 |
| E5 / e5-02 | 33,598.78413576738 | 33,542.988995692795 | 33,570.88656573009 |
| E5 / e5-03 | 33,464.36331281085 | 33,259.10929438968 | 33,361.736303600264 |
| E6 / e6-01 | 49,451.93819326464 | 49,165.6952033596 | 49,308.81669831212 |
| E6 / e6-02 | 42,216.16070713494 | 41,816.91584716915 | 42,016.538277152045 |
| E6 / e6-03 | 48,312.018234696116 | 48,073.65009628451 | 48,192.83416549031 |
| E6.Ax / e6-ax-01 | 47,312.723328020904 | 49,630.08240567561 | 48,471.40286684826 |
| E6.Ax / e6-ax-02 | 50,003.96207956161 | 50,148.28838689633 | 50,076.12523322897 |
| E6.Ax / e6-ax-03 | 49,589.281141254636 | 49,640.35857280523 | 49,614.81985702993 |

</details>

## Single-Core / Structure from Motion / internal runtime

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Structure from Motion / internal runtime — VM variation](charts/details/gb7_single_502_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.93791023125 | 2.9122921330000002 | 2.9594596170000003 | 3 |
| E4 | 2.818684797625 | 2.776929195 | 2.8243662225 | 3 |
| E5 | 2.3830188425000003 | 2.381027877 | 2.397979419125 | 3 |
| E6 | 1.660007979875 | 1.62244157025 | 1.904055143875 | 3 |
| E6.Ax | 1.61242188175 | 1.597571013375 | 1.651401342 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.9323672087500006 | 2.94345325375 | 2.93791023125 |
| E3 / e3-02 | 2.91272256825 | 2.91186169775 | 2.9122921330000002 |
| E3 / e3-03 | 2.9471099740000004 | 2.97180926 | 2.9594596170000003 |
| E4 / e4-01 | 2.7749496032500005 | 2.77890878675 | 2.776929195 |
| E4 / e4-02 | 2.826491351 | 2.822241094 | 2.8243662225 |
| E4 / e4-03 | 2.8029040405 | 2.83446555475 | 2.818684797625 |
| E5 / e5-01 | 2.3717564842500005 | 2.39029926975 | 2.381027877 |
| E5 / e5-02 | 2.3810385422500002 | 2.38499914275 | 2.3830188425000003 |
| E5 / e5-03 | 2.390602781 | 2.40535605725 | 2.397979419125 |
| E6 / e6-01 | 1.61773234625 | 1.62715079425 | 1.62244157025 |
| E6 / e6-02 | 1.89500889375 | 1.9131013940000001 | 1.904055143875 |
| E6 / e6-03 | 1.6559026702500002 | 1.6641132895 | 1.660007979875 |
| E6.Ax / e6-ax-01 | 1.69087709125 | 1.61192559275 | 1.651401342 |
| E6.Ax / e6-ax-02 | 1.5998732235000002 | 1.5952688032500002 | 1.597571013375 |
| E6.Ax / e6-ax-03 | 1.61325185925 | 1.6115919042500002 | 1.61242188175 |

</details>

## Single-Core / Game Physics / score

Game Physics exercises a physics-simulation workload. Single-thread execution. Relative score; higher is better.

![Single-Core / Game Physics / score — VM variation](charts/details/gb7_single_603_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,313.5 | 1,292 | 1,357.5 | 3 |
| E4 | 1,340.5 | 1,326 | 1,347 | 3 |
| E5 | 1,690 | 1,675 | 1,705 | 3 |
| E6 | 2,099 | 2,090.5 | 2,109.5 | 3 |
| E6.Ax | 2,093 | 2,078 | 2,103.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,356 | 1,359 | 1,357.5 |
| E3 / e3-02 | 1,319 | 1,308 | 1,313.5 |
| E3 / e3-03 | 1,293 | 1,291 | 1,292 |
| E4 / e4-01 | 1,322 | 1,330 | 1,326 |
| E4 / e4-02 | 1,345 | 1,336 | 1,340.5 |
| E4 / e4-03 | 1,344 | 1,350 | 1,347 |
| E5 / e5-01 | 1,706 | 1,704 | 1,705 |
| E5 / e5-02 | 1,691 | 1,689 | 1,690 |
| E5 / e5-03 | 1,693 | 1,657 | 1,675 |
| E6 / e6-01 | 2,089 | 2,092 | 2,090.5 |
| E6 / e6-02 | 2,099 | 2,099 | 2,099 |
| E6 / e6-03 | 2,099 | 2,120 | 2,109.5 |
| E6.Ax / e6-ax-01 | 2,085 | 2,071 | 2,078 |
| E6.Ax / e6-ax-02 | 2,092 | 2,115 | 2,103.5 |
| E6.Ax / e6-ax-03 | 2,091 | 2,095 | 2,093 |

</details>

## Single-Core / Game Physics / throughput

Game Physics exercises a physics-simulation workload. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Game Physics / throughput — VM variation](charts/details/gb7_single_603_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 53.12069015604675 | 52.25705752013573 | 54.90272004588848 | 3 |
| E4 | 54.199885594085515 | 53.63413297931895 | 54.464444340002395 | 3 |
| E5 | 68.34350291522775 | 67.74472276284811 | 68.95316866311435 | 3 |
| E6 | 84.8906435669632 | 84.54089465773275 | 85.30187402054179 | 3 |
| E6.Ax | 84.62595127996696 | 84.03754177507263 | 85.07660119276605 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 54.82979338022907 | 54.97564671154789 | 54.90272004588848 |
| E3 / e3-02 | 53.35016973070009 | 52.891210581393416 | 53.12069015604675 |
| E3 / e3-03 | 52.29236967894418 | 52.22174536132728 | 52.25705752013573 |
| E4 / e4-01 | 53.48330940972133 | 53.784956548916576 | 53.63413297931895 |
| E4 / e4-02 | 54.38579576081542 | 54.01397542735562 | 54.199885594085515 |
| E4 / e4-03 | 54.34730180680623 | 54.58158687319856 | 54.464444340002395 |
| E5 / e5-01 | 68.98229943596729 | 68.92403789026143 | 68.95316866311435 |
| E5 / e5-02 | 68.3766707359661 | 68.31033509448939 | 68.34350291522775 |
| E5 / e5-03 | 68.48156289153152 | 67.00788263416472 | 67.74472276284811 |
| E6 / e6-01 | 84.49285480360246 | 84.58893451186304 | 84.54089465773275 |
| E6 / e6-02 | 84.90266229935318 | 84.87862483457322 | 84.8906435669632 |
| E6 / e6-03 | 84.8847221528344 | 85.71902588824918 | 85.30187402054179 |
| E6.Ax / e6-ax-01 | 84.30769629241126 | 83.76738725773399 | 84.03754177507263 |
| E6.Ax / e6-ax-02 | 84.60246061204231 | 85.55074177348978 | 85.07660119276605 |
| E6.Ax / e6-ax-03 | 84.54647446247225 | 84.70542809746168 | 84.62595127996696 |

</details>

## Single-Core / Game Physics / internal runtime

Game Physics exercises a physics-simulation workload. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Game Physics / internal runtime — VM variation](charts/details/gb7_single_603_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 2.3531759930000002 | 2.2767582451250004 | 2.392022494375 | 3 |
| E4 | 2.3063050656249997 | 2.2950858998750006 | 2.330623831125 | 3 |
| E5 | 1.8289965265 | 1.81282491775 | 1.845380489 | 3 |
| E6 | 1.472482681875 | 1.465419029625 | 1.47857484675 | 3 |
| E6.Ax | 1.477089573125 | 1.469309784375 | 1.4874458385000002 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 2.2797824375 | 2.27373405275 | 2.2767582451250004 |
| E3 / e3-02 | 2.3430103527500004 | 2.36334163325 | 2.3531759930000002 |
| E3 / e3-03 | 2.39040611025 | 2.3936388785 | 2.392022494375 |
| E4 / e4-01 | 2.337177736 | 2.32406992625 | 2.330623831125 |
| E4 / e4-02 | 2.29839424525 | 2.314215886 | 2.3063050656249997 |
| E4 / e4-03 | 2.3000221877500002 | 2.2901496120000004 | 2.2950858998750006 |
| E5 / e5-01 | 1.81205905025 | 1.8135907852500002 | 1.81282491775 |
| E5 / e5-02 | 1.8281088952500002 | 1.8298841577500002 | 1.8289965265 |
| E5 / e5-03 | 1.825308809 | 1.865452169 | 1.845380489 |
| E6 / e6-01 | 1.479415038 | 1.4777346555000002 | 1.47857484675 |
| E6 / e6-02 | 1.47227420925 | 1.4726911545 | 1.472482681875 |
| E6 / e6-03 | 1.4725853702499998 | 1.4582526890000003 | 1.465419029625 |
| E6.Ax / e6-ax-01 | 1.4826641635 | 1.4922275135000003 | 1.4874458385000002 |
| E6.Ax / e6-ax-02 | 1.47749839775 | 1.461121171 | 1.469309784375 |
| E6.Ax / e6-ax-03 | 1.478476788 | 1.47570235825 | 1.477089573125 |

</details>

## Single-Core / Video Encoder / score

Video Encoder exercises CPU video encoding. Single-thread execution. Relative score; higher is better.

![Single-Core / Video Encoder / score — VM variation](charts/details/gb7_single_701_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,228 | 1,219.5 | 1,238 | 3 |
| E4 | 1,406 | 1,386.5 | 1,410 | 3 |
| E5 | 1,714.5 | 1,680 | 1,732.5 | 3 |
| E6 | 2,307.5 | 2,269 | 2,308 | 3 |
| E6.Ax | 2,371 | 2,341.5 | 2,387.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,233 | 1,223 | 1,228 |
| E3 / e3-02 | 1,240 | 1,236 | 1,238 |
| E3 / e3-03 | 1,222 | 1,217 | 1,219.5 |
| E4 / e4-01 | 1,394 | 1,379 | 1,386.5 |
| E4 / e4-02 | 1,409 | 1,403 | 1,406 |
| E4 / e4-03 | 1,411 | 1,409 | 1,410 |
| E5 / e5-01 | 1,730 | 1,735 | 1,732.5 |
| E5 / e5-02 | 1,708 | 1,721 | 1,714.5 |
| E5 / e5-03 | 1,692 | 1,668 | 1,680 |
| E6 / e6-01 | 2,259 | 2,279 | 2,269 |
| E6 / e6-02 | 2,309 | 2,307 | 2,308 |
| E6 / e6-03 | 2,310 | 2,305 | 2,307.5 |
| E6.Ax / e6-ax-01 | 2,302 | 2,381 | 2,341.5 |
| E6.Ax / e6-ax-02 | 2,395 | 2,380 | 2,387.5 |
| E6.Ax / e6-ax-03 | 2,373 | 2,369 | 2,371 |

</details>

## Single-Core / Video Encoder / throughput

Video Encoder exercises CPU video encoding. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Video Encoder / throughput — VM variation](charts/details/gb7_single_701_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 44.66585730814534 | 44.35441312904118 | 45.022778792566406 | 3 |
| E4 | 51.135574723345066 | 50.44045281340054 | 51.287927396183804 | 3 |
| E5 | 62.3658145556828 | 61.12050603122336 | 63.01940341603138 | 3 |
| E6 | 83.93497716057303 | 82.52020437751557 | 83.96217228437843 | 3 |
| E6.Ax | 86.24864306186959 | 85.16763116488539 | 86.84145577493919 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 44.86025003468662 | 44.47146458160406 | 44.66585730814534 |
| E3 / e3-02 | 45.10162270793086 | 44.943934877201954 | 45.022778792566406 |
| E3 / e3-03 | 44.454103181723625 | 44.25472307635874 | 44.35441312904118 |
| E4 / e4-01 | 50.71295462299062 | 50.16795100381045 | 50.44045281340054 |
| E4 / e4-02 | 51.239383677936175 | 51.03176576875396 | 51.135574723345066 |
| E4 / e4-03 | 51.34117097392596 | 51.234683818441646 | 51.287927396183804 |
| E5 / e5-01 | 62.921103654732406 | 63.11770317733035 | 63.01940341603138 |
| E5 / e5-02 | 62.13321302923892 | 62.59841608212669 | 62.3658145556828 |
| E5 / e5-03 | 61.55750068625994 | 60.683511376186765 | 61.12050603122336 |
| E6 / e6-01 | 82.15237082163225 | 82.88803793339889 | 82.52020437751557 |
| E6 / e6-02 | 84.00535729045156 | 83.91898727830531 | 83.96217228437843 |
| E6 / e6-03 | 84.01519825526735 | 83.8547560658787 | 83.93497716057303 |
| E6.Ax / e6-ax-01 | 83.74368263548952 | 86.59157969428126 | 85.16763116488539 |
| E6.Ax / e6-ax-02 | 87.12494296637874 | 86.55796858349966 | 86.84145577493919 |
| E6.Ax / e6-ax-03 | 86.32327488712322 | 86.17401123661595 | 86.24864306186959 |

</details>

## Single-Core / Video Encoder / internal runtime

Video Encoder exercises CPU video encoding. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Video Encoder / internal runtime — VM variation](charts/details/gb7_single_701_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1.679166709 | 1.6658285431250002 | 1.690933857125 | 3 |
| E4 | 1.4666953387500001 | 1.4623340157500002 | 1.486945197 | 3 |
| E5 | 1.202598632125 | 1.1901125433750002 | 1.2271468113750001 | 3 |
| E6 | 0.8935496386250001 | 0.8932596406250001 | 0.9088863847500002 | 3 |
| E6.Ax | 0.86957954925 | 0.86365202625 | 0.880862484 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1.6718587155 | 1.6864747025000002 | 1.679166709 |
| E3 / e3-02 | 1.66291134325 | 1.6687457430000003 | 1.6658285431250002 |
| E3 / e3-03 | 1.6871333495000003 | 1.6947343647500002 | 1.690933857125 |
| E4 / e4-01 | 1.47891205625 | 1.49497833775 | 1.486945197 |
| E4 / e4-02 | 1.4637178400000002 | 1.4696728375 | 1.4666953387500001 |
| E4 / e4-03 | 1.46081592175 | 1.4638521097500001 | 1.4623340157500002 |
| E5 / e5-01 | 1.1919689205000001 | 1.18825616625 | 1.1901125433750002 |
| E5 / e5-02 | 1.20708388225 | 1.198113382 | 1.202598632125 |
| E5 / e5-03 | 1.21837305225 | 1.2359205705000003 | 1.2271468113750001 |
| E6 / e6-01 | 0.9129377430000001 | 0.9048350265000001 | 0.9088863847500002 |
| E6 / e6-02 | 0.8928002025 | 0.8937190787500001 | 0.8932596406250001 |
| E6 / e6-03 | 0.8926956260000001 | 0.8944036512500001 | 0.8935496386250001 |
| E6.Ax / e6-ax-01 | 0.8955899435000001 | 0.8661350244999999 | 0.880862484 |
| E6.Ax / e6-ax-02 | 0.86083270125 | 0.8664713512500001 | 0.86365202625 |
| E6.Ax / e6-ax-03 | 0.8688270932500001 | 0.8703320052500001 | 0.86957954925 |

</details>

## Single-Core / Audio Encoder / score

Audio Encoder exercises CPU audio encoding. Single-thread execution. Relative score; higher is better.

![Single-Core / Audio Encoder / score — VM variation](charts/details/gb7_single_702_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,325 | 1,320.5 | 1,335.5 | 3 |
| E4 | 1,481.5 | 1,480 | 1,490 | 3 |
| E5 | 1,738.5 | 1,714 | 1,755 | 3 |
| E6 | 2,099.5 | 2,094.5 | 2,121.5 | 3 |
| E6.Ax | 2,107 | 2,100.5 | 2,124 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,334 | 1,316 | 1,325 |
| E3 / e3-02 | 1,335 | 1,336 | 1,335.5 |
| E3 / e3-03 | 1,327 | 1,314 | 1,320.5 |
| E4 / e4-01 | 1,492 | 1,488 | 1,490 |
| E4 / e4-02 | 1,472 | 1,488 | 1,480 |
| E4 / e4-03 | 1,473 | 1,490 | 1,481.5 |
| E5 / e5-01 | 1,755 | 1,755 | 1,755 |
| E5 / e5-02 | 1,756 | 1,721 | 1,738.5 |
| E5 / e5-03 | 1,714 | 1,714 | 1,714 |
| E6 / e6-01 | 2,096 | 2,093 | 2,094.5 |
| E6 / e6-02 | 2,100 | 2,099 | 2,099.5 |
| E6 / e6-03 | 2,117 | 2,126 | 2,121.5 |
| E6.Ax / e6-ax-01 | 2,113 | 2,135 | 2,124 |
| E6.Ax / e6-ax-02 | 2,103 | 2,098 | 2,100.5 |
| E6.Ax / e6-ax-03 | 2,093 | 2,121 | 2,107 |

</details>

## Single-Core / Audio Encoder / throughput

Audio Encoder exercises CPU audio encoding. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Audio Encoder / throughput — VM variation](charts/details/gb7_single_702_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,844,522.9123962624 | 1,838,499.3873745976 | 1,858,806.9115559803 | 3 |
| E4 | 2,061,826.02143932 | 2,059,875.1267747928 | 2,074,156.7900418318 | 3 |
| E5 | 2,420,035.3393354206 | 2,385,985.9948945204 | 2,442,954.2625043895 | 3 |
| E6 | 2,922,374.5603176155 | 2,915,583.5966972047 | 2,953,219.4738502433 | 3 |
| E6.Ax | 2,932,755.6827289267 | 2,923,752.1950868536 | 2,956,179.1313394024 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,856,936.801338069 | 1,832,109.0234544557 | 1,844,522.9123962624 |
| E3 / e3-02 | 1,858,588.4661078986 | 1,859,025.357004062 | 1,858,806.9115559803 |
| E3 / e3-03 | 1,847,728.8273889346 | 1,829,269.9473602606 | 1,838,499.3873745976 |
| E4 / e4-01 | 2,077,164.7966051768 | 2,071,148.783478487 | 2,074,156.7900418318 |
| E4 / e4-02 | 2,048,740.2817710862 | 2,071,009.9717784994 | 2,059,875.1267747928 |
| E4 / e4-03 | 2,050,317.389873757 | 2,073,334.653004883 | 2,061,826.02143932 |
| E5 / e5-01 | 2,443,119.95122729 | 2,442,788.573781489 | 2,442,954.2625043895 |
| E5 / e5-02 | 2,444,487.2504562805 | 2,395,583.4282145607 | 2,420,035.3393354206 |
| E5 / e5-03 | 2,386,451.8036358403 | 2,385,520.1861532 | 2,385,985.9948945204 |
| E6 / e6-01 | 2,917,881.185678915 | 2,913,286.007715494 | 2,915,583.5966972047 |
| E6 / e6-02 | 2,922,922.539579123 | 2,921,826.581056108 | 2,922,374.5603176155 |
| E6 / e6-03 | 2,946,552.811505582 | 2,959,886.1361949043 | 2,953,219.4738502433 |
| E6.Ax / e6-ax-01 | 2,940,815.9158290797 | 2,971,542.346849725 | 2,956,179.1313394024 |
| E6.Ax / e6-ax-02 | 2,927,416.9114792664 | 2,920,087.478694441 | 2,923,752.1950868536 |
| E6.Ax / e6-ax-03 | 2,913,198.603362753 | 2,952,312.7620951 | 2,932,755.6827289267 |

</details>

## Single-Core / Audio Encoder / internal runtime

Audio Encoder exercises CPU audio encoding. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Audio Encoder / internal runtime — VM variation](charts/details/gb7_single_702_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 0.87814217725 | 0.8713546373750001 | 0.881001555 | 3 |
| E4 | 0.7855805716250001 | 0.78088764275 | 0.7863230678750002 | 3 |
| E5 | 0.66934781625 | 0.663000545 | 0.67883049825 | 3 |
| E6 | 0.554234244625 | 0.54844831825 | 0.5555254898750002 | 3 |
| E6.Ax | 0.5522969533750001 | 0.547911230875 | 0.553973947375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 0.8722321615 | 0.884052193 | 0.87814217725 |
| E3 / e3-02 | 0.8714570382500001 | 0.8712522365 | 0.8713546373750001 |
| E3 / e3-03 | 0.87657884425 | 0.88542426575 | 0.881001555 |
| E4 / e4-01 | 0.7797551752499999 | 0.7820201102500001 | 0.78088764275 |
| E4 / e4-02 | 0.7905736097500001 | 0.7820725260000001 | 0.7863230678750002 |
| E4 / e4-03 | 0.789965499 | 0.7811956442500001 | 0.7855805716250001 |
| E5 / e5-01 | 0.6629555782500001 | 0.66304551175 | 0.663000545 |
| E5 / e5-02 | 0.6625847607500001 | 0.67611087175 | 0.66934781625 |
| E5 / e5-03 | 0.67869797225 | 0.6789630242500001 | 0.67883049825 |
| E6 / e6-01 | 0.5550877150000001 | 0.5559632647500001 | 0.5555254898750002 |
| E6 / e6-02 | 0.55413031925 | 0.5543381700000001 | 0.554234244625 |
| E6 / e6-03 | 0.5496863975 | 0.547210239 | 0.54844831825 |
| E6.Ax / e6-ax-01 | 0.55075871675 | 0.545063745 | 0.547911230875 |
| E6.Ax / e6-ax-02 | 0.55327958025 | 0.5546683145 | 0.553973947375 |
| E6.Ax / e6-ax-03 | 0.55597994525 | 0.5486139615000001 | 0.5522969533750001 |

</details>

## Single-Core / Video Player / score

Video Player exercises video playback/processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Video Player / score — VM variation](charts/details/gb7_single_703_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 1,423.5 | 1,397 | 1,431 | 3 |
| E4 | 1,588.5 | 1,572 | 1,610.5 | 3 |
| E5 | 1,824.5 | 1,803 | 1,846.5 | 3 |
| E6 | 2,810 | 2,734 | 2,824 | 3 |
| E6.Ax | 2,899 | 2,857 | 2,912.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 1,433 | 1,429 | 1,431 |
| E3 / e3-02 | 1,431 | 1,416 | 1,423.5 |
| E3 / e3-03 | 1,402 | 1,392 | 1,397 |
| E4 / e4-01 | 1,576 | 1,568 | 1,572 |
| E4 / e4-02 | 1,585 | 1,592 | 1,588.5 |
| E4 / e4-03 | 1,616 | 1,605 | 1,610.5 |
| E5 / e5-01 | 1,848 | 1,845 | 1,846.5 |
| E5 / e5-02 | 1,827 | 1,822 | 1,824.5 |
| E5 / e5-03 | 1,802 | 1,804 | 1,803 |
| E6 / e6-01 | 2,806 | 2,662 | 2,734 |
| E6 / e6-02 | 2,812 | 2,808 | 2,810 |
| E6 / e6-03 | 2,820 | 2,828 | 2,824 |
| E6.Ax / e6-ax-01 | 2,795 | 2,919 | 2,857 |
| E6.Ax / e6-ax-02 | 2,916 | 2,909 | 2,912.5 |
| E6.Ax / e6-ax-03 | 2,895 | 2,903 | 2,899 |

</details>

## Single-Core / Video Player / throughput

Video Player exercises video playback/processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Video Player / throughput — VM variation](charts/details/gb7_single_703_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 150.4788883930973 | 147.67219111895645 | 151.30333156258638 | 3 |
| E4 | 167.96393257002944 | 166.18306193934586 | 170.2438220974949 | 3 |
| E5 | 192.86489170566296 | 190.54418028912232 | 195.16928273689808 | 3 |
| E6 | 297.03679066450604 | 289.0057920463363 | 298.51033497585195 | 3 |
| E6.Ax | 306.442027118217 | 302.05753847947676 | 307.8910881616804 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 151.5255924439732 | 151.08107068119952 | 151.30333156258638 |
| E3 / e3-02 | 151.28762099804666 | 149.6701557881479 | 150.4788883930973 |
| E3 / e3-03 | 148.16120644354064 | 147.1831757943723 | 147.67219111895645 |
| E4 / e4-01 | 166.64217168504467 | 165.72395219364708 | 166.18306193934586 |
| E4 / e4-02 | 167.600367484651 | 168.3274976554079 | 167.96393257002944 |
| E4 / e4-03 | 170.7853677042772 | 169.7022764907126 | 170.2438220974949 |
| E5 / e5-01 | 195.33123641127384 | 195.0073290625223 | 195.16928273689808 |
| E5 / e5-02 | 193.10167881248853 | 192.62810459883738 | 192.86489170566296 |
| E5 / e5-03 | 190.43804951340562 | 190.650311064839 | 190.54418028912232 |
| E6 / e6-01 | 296.5892674493024 | 281.4223166433702 | 289.0057920463363 |
| E6 / e6-02 | 297.27623128835654 | 296.79735004065554 | 297.03679066450604 |
| E6 / e6-03 | 298.09246902912395 | 298.9282009225799 | 298.51033497585195 |
| E6.Ax / e6-ax-01 | 295.5065654432054 | 308.6085115157481 | 302.05753847947676 |
| E6.Ax / e6-ax-02 | 308.2615321742185 | 307.5206441491423 | 307.8910881616804 |
| E6.Ax / e6-ax-03 | 306.02754926081263 | 306.8565049756214 | 306.442027118217 |

</details>

## Single-Core / Video Player / internal runtime

Video Player exercises video playback/processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Video Player / internal runtime — VM variation](charts/details/gb7_single_703_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| E3 | 3.1899083645 | 3.172441947125 | 3.250478374375 | 3 |
| E4 | 2.8577697698750004 | 2.8195141012500002 | 2.888403053625 | 3 |
| E5 | 2.48879264275 | 2.459405106125 | 2.5191015972500006 | 3 |
| E6 | 1.6159624901250003 | 1.6079876786250002 | 1.6620107132500002 | 3 |
| E6.Ax | 1.5663676507500002 | 1.5589950905 | 1.589849015 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| E3 / e3-01 | 3.16778170775 | 3.1771021865 | 3.172441947125 |
| E3 / e3-02 | 3.172764545 | 3.207052184 | 3.1899083645 |
| E3 / e3-03 | 3.23971444025 | 3.2612423085 | 3.250478374375 |
| E4 / e4-01 | 2.8804233354999997 | 2.89638277175 | 2.888403053625 |
| E4 / e4-02 | 2.86395553425 | 2.8515840055000004 | 2.8577697698750004 |
| E4 / e4-03 | 2.8105452267500004 | 2.82848297575 | 2.8195141012500002 |
| E5 / e5-01 | 2.457364264 | 2.46144594825 | 2.459405106125 |
| E5 / e5-02 | 2.48573706325 | 2.4918482222500002 | 2.48879264275 |
| E5 / e5-03 | 2.5205047060000005 | 2.5176984885 | 2.5191015972500006 |
| E6 / e6-01 | 1.6183997625000002 | 1.7056216640000001 | 1.6620107132500002 |
| E6 / e6-02 | 1.6146598667500003 | 1.6172651135 | 1.6159624901250003 |
| E6 / e6-03 | 1.6102386000000002 | 1.6057367572500003 | 1.6079876786250002 |
| E6.Ax / e6-ax-01 | 1.6243293927500002 | 1.55536863725 | 1.589849015 |
| E6.Ax / e6-ax-02 | 1.557119361 | 1.56087082 | 1.5589950905 |
| E6.Ax / e6-ax-03 | 1.5684862397500003 | 1.56424906175 | 1.5663676507500002 |

</details>

