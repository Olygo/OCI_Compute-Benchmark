# Intel detailed results

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

[Single-Core overall](README.md#single-core-overall) | [Multi-Core overall](README.md#multi-core-overall) | [Client report](README.md) | [Migration guide](MIGRATION.md)

## Methodology

2 measured runs per VM, no excluded whole-suite warmup. Shape values are the median of three VM medians.

Two measured suite passes (iterations 0 and 1), with passive settling/cooldown and no excluded whole-suite warmup. Internal tool timing loops remain part of the tool protocol. With two runs, the per-VM median is their arithmetic mean. Repeated runs are not independent VMs; the independent sample size is three VMs per shape.

Charts below show the shape aggregate, three VM-median points and their min/max range. This range is not a confidence interval. Precise tables include both runs so large run differences remain visible. Missing metrics stay N/A. A checksum/collection validation confirms evidence integrity, not the statistical stability of a performance difference.

**Regional limitation:** Std4.Ax was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

sysbench searches primes up to 20,000 for 60 seconds at 1/8 threads. STREAM uses three 1-GiB double arrays, 20 internal timings, native compilation and 1/8 threads; its first internal timing is excluded by STREAM. Geekbench 7.1.0 has 16 Single-Core and 8 Multi-Core workload scores. Raw guest configuration, tool/source hashes, identity and imported Browser pages were revalidated offline for this release.

The Arm Browser exposes workload scores and rounded rates, but not the native internal runtimes. Native x86 exports retain those additional diagnostics. The benchmark cgroup memory limit was 28 GiB; original collection checks reject memory-limit events. No fio, Redis, network or storage measurements are included.

## Placements

| Shape | VM | Region | AD | FD |
| :--- | :--- | :--- | :--- | :--- |
| Std3 | std3-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| Std3 | std3-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| Std3 | std3-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| Opt3 | opt3-01 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-1 |
| Opt3 | opt3-02 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-2 |
| Opt3 | opt3-03 | eu-frankfurt-1 | fyxu:EU-FRANKFURT-1-AD-1 | FAULT-DOMAIN-3 |
| Std4.Ax | std4-ax-01 | us-ashburn-1 | fyxu:US-ASHBURN-AD-2 | FAULT-DOMAIN-1 |
| Std4.Ax | std4-ax-02 | us-ashburn-1 | fyxu:US-ASHBURN-AD-2 | FAULT-DOMAIN-2 |
| Std4.Ax | std4-ax-03 | us-ashburn-1 | fyxu:US-ASHBURN-AD-2 | FAULT-DOMAIN-3 |

## Observed environment limitations

No additional limitation recorded by the guest validator.

## All available metrics

## Single-Core Overall Score

Geekbench Single-Core combines its single-thread workload scores. Use it as a broad CPU responsiveness proxy; higher is better.

![Single-Core Overall Score — VM variation](charts/details/single_core_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,389 | 1,363 | 1,410.5 | 3 |
| Opt3 | 1,484.5 | 1,454 | 1,498 | 3 |
| Std4.Ax | 1,573 | 1,556 | 1,640 | 3 |

Unit: Score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,393 | 1,385 | 1,389 |
| Std3 / std3-02 | 1,368 | 1,358 | 1,363 |
| Std3 / std3-03 | 1,410 | 1,411 | 1,410.5 |
| Opt3 / opt3-01 | 1,496 | 1,500 | 1,498 |
| Opt3 / opt3-02 | 1,456 | 1,452 | 1,454 |
| Opt3 / opt3-03 | 1,484 | 1,485 | 1,484.5 |
| Std4.Ax / std4-ax-01 | 1,580 | 1,566 | 1,573 |
| Std4.Ax / std4-ax-02 | 1,557 | 1,555 | 1,556 |
| Std4.Ax / std4-ax-03 | 1,599 | 1,681 | 1,640 |

</details>

## Multi-Core Overall Score

Geekbench Multi-Core combines the parallel workloads across the exposed CPUs. It is a parallel-compute proxy, not a promise of application scaling; higher is better.

![Multi-Core Overall Score — VM variation](charts/details/multi_core_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 5,756.5 | 5,721 | 5,808.5 | 3 |
| Opt3 | 6,237.5 | 6,134 | 6,244.5 | 3 |
| Std4.Ax | 7,243.5 | 7,047 | 7,553 | 3 |

Unit: Score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 5,771 | 5,742 | 5,756.5 |
| Std3 / std3-02 | 5,724 | 5,718 | 5,721 |
| Std3 / std3-03 | 5,820 | 5,797 | 5,808.5 |
| Opt3 / opt3-01 | 6,240 | 6,235 | 6,237.5 |
| Opt3 / opt3-02 | 6,127 | 6,141 | 6,134 |
| Opt3 / opt3-03 | 6,245 | 6,244 | 6,244.5 |
| Std4.Ax / std4-ax-01 | 7,258 | 7,229 | 7,243.5 |
| Std4.Ax / std4-ax-02 | 7,084 | 7,010 | 7,047 |
| Std4.Ax / std4-ax-03 | 7,403 | 7,703 | 7,553 |

</details>

## CPU throughput - 1 thread

sysbench searches for prime numbers up to 20,000 with 1 worker(s) for 60 seconds. Events/s measures synthetic integer-arithmetic throughput; higher is better.

![CPU throughput - 1 thread — VM variation](charts/details/sysbench_1t_events_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,075.045 | 1,073.94 | 1,076.6750000000002 | 3 |
| Opt3 | 1,174.84 | 1,173.6100000000001 | 1,175.225 | 3 |
| Std4.Ax | 1,115.31 | 1,080.93 | 1,167.8000000000002 | 3 |

Unit: events/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,075.09 | 1,075 | 1,075.045 |
| Std3 / std3-02 | 1,076.17 | 1,077.18 | 1,076.6750000000002 |
| Std3 / std3-03 | 1,074.85 | 1,073.03 | 1,073.94 |
| Opt3 / opt3-01 | 1,176.12 | 1,174.33 | 1,175.225 |
| Opt3 / opt3-02 | 1,173.82 | 1,173.4 | 1,173.6100000000001 |
| Opt3 / opt3-03 | 1,174.36 | 1,175.32 | 1,174.84 |
| Std4.Ax / std4-ax-01 | 1,114.77 | 1,115.85 | 1,115.31 |
| Std4.Ax / std4-ax-02 | 1,085.65 | 1,076.21 | 1,080.93 |
| Std4.Ax / std4-ax-03 | 1,161.65 | 1,173.95 | 1,167.8000000000002 |

</details>

## CPU p95 latency - 1 thread

sysbench searches for prime numbers up to 20,000 with 1 worker(s) for 60 seconds. p95 is an event-latency percentile; lower is better. It is not application or network latency. Milliseconds are displayed as microseconds.

![CPU p95 latency - 1 thread — VM variation](charts/details/sysbench_1t_p95_ms.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 940 | 940 | 940 | 3 |
| Opt3 | 860 | 860 | 860 | 3 |
| Std4.Ax | 920 | 890 | 950 | 3 |

Unit: us. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 940 | 940 | 940 |
| Std3 / std3-02 | 940 | 940 | 940 |
| Std3 / std3-03 | 940 | 940 | 940 |
| Opt3 / opt3-01 | 860 | 860 | 860 |
| Opt3 / opt3-02 | 860 | 860 | 860 |
| Opt3 / opt3-03 | 860 | 860 | 860 |
| Std4.Ax / std4-ax-01 | 920 | 920 | 920 |
| Std4.Ax / std4-ax-02 | 950 | 950 | 950 |
| Std4.Ax / std4-ax-03 | 890 | 890 | 890 |

</details>

## Copy - 1 thread

STREAM Copy (c = a) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Copy - 1 thread — VM variation](charts/details/stream_1t_copy_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 28,534.550000000003 | 28,144.85 | 29,959.85 | 3 |
| Opt3 | 27,926.949999999997 | 25,266.9 | 29,684.35 | 3 |
| Std4.Ax | 26,173 | 25,817.199999999997 | 27,049.800000000003 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 30,058.3 | 29,861.4 | 29,959.85 |
| Std3 / std3-02 | 27,960.6 | 28,329.1 | 28,144.85 |
| Std3 / std3-03 | 28,629.4 | 28,439.7 | 28,534.550000000003 |
| Opt3 / opt3-01 | 25,287.1 | 25,246.7 | 25,266.9 |
| Opt3 / opt3-02 | 27,768.6 | 28,085.3 | 27,926.949999999997 |
| Opt3 / opt3-03 | 29,690.5 | 29,678.2 | 29,684.35 |
| Std4.Ax / std4-ax-01 | 26,311.1 | 26,034.9 | 26,173 |
| Std4.Ax / std4-ax-02 | 25,932.3 | 25,702.1 | 25,817.199999999997 |
| Std4.Ax / std4-ax-03 | 27,014.4 | 27,085.2 | 27,049.800000000003 |

</details>

## Scale - 1 thread

STREAM Scale (b = scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Scale - 1 thread — VM variation](charts/details/stream_1t_scale_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 15,034.349999999999 | 14,593.1 | 15,253.55 | 3 |
| Opt3 | 15,029.5 | 14,983.45 | 15,684.45 | 3 |
| Std4.Ax | 17,956.25 | 17,810.9 | 18,627.6 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 15,244.2 | 15,262.9 | 15,253.55 |
| Std3 / std3-02 | 14,918.7 | 14,267.5 | 14,593.1 |
| Std3 / std3-03 | 15,033.3 | 15,035.4 | 15,034.349999999999 |
| Opt3 / opt3-01 | 15,004.7 | 15,054.3 | 15,029.5 |
| Opt3 / opt3-02 | 14,891.5 | 15,075.4 | 14,983.45 |
| Opt3 / opt3-03 | 15,666 | 15,702.9 | 15,684.45 |
| Std4.Ax / std4-ax-01 | 17,801.8 | 17,820 | 17,810.9 |
| Std4.Ax / std4-ax-02 | 18,033.5 | 17,879 | 17,956.25 |
| Std4.Ax / std4-ax-03 | 18,636.6 | 18,618.6 | 18,627.6 |

</details>

## Add - 1 thread

STREAM Add (c = a + b) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Add - 1 thread — VM variation](charts/details/stream_1t_add_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 16,111.25 | 15,955.150000000001 | 16,390.85 | 3 |
| Opt3 | 16,104.05 | 16,098.35 | 16,568.25 | 3 |
| Std4.Ax | 17,536.75 | 17,438.300000000003 | 17,933.3 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 16,391.2 | 16,390.5 | 16,390.85 |
| Std3 / std3-02 | 16,274.2 | 15,636.1 | 15,955.150000000001 |
| Std3 / std3-03 | 16,119.6 | 16,102.9 | 16,111.25 |
| Opt3 / opt3-01 | 16,097.2 | 16,110.9 | 16,104.05 |
| Opt3 / opt3-02 | 16,074.5 | 16,122.2 | 16,098.35 |
| Opt3 / opt3-03 | 16,580.4 | 16,556.1 | 16,568.25 |
| Std4.Ax / std4-ax-01 | 17,574.4 | 17,499.1 | 17,536.75 |
| Std4.Ax / std4-ax-02 | 17,540.2 | 17,336.4 | 17,438.300000000003 |
| Std4.Ax / std4-ax-03 | 17,959.6 | 17,907 | 17,933.3 |

</details>

## Triad - 1 thread

STREAM Triad (a = b + scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Triad - 1 thread — VM variation](charts/details/stream_1t_triad_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 16,178.45 | 15,910.85 | 16,392.25 | 3 |
| Opt3 | 16,170.45 | 16,098.55 | 16,595.05 | 3 |
| Std4.Ax | 17,006.7 | 16,970.9 | 17,121.050000000003 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 16,385.7 | 16,398.8 | 16,392.25 |
| Std3 / std3-02 | 16,286.2 | 15,535.5 | 15,910.85 |
| Std3 / std3-03 | 16,194.5 | 16,162.4 | 16,178.45 |
| Opt3 / opt3-01 | 16,116.5 | 16,080.6 | 16,098.55 |
| Opt3 / opt3-02 | 16,125.5 | 16,215.4 | 16,170.45 |
| Opt3 / opt3-03 | 16,591.6 | 16,598.5 | 16,595.05 |
| Std4.Ax / std4-ax-01 | 17,098.2 | 16,915.2 | 17,006.7 |
| Std4.Ax / std4-ax-02 | 17,075.9 | 16,865.9 | 16,970.9 |
| Std4.Ax / std4-ax-03 | 17,150.4 | 17,091.7 | 17,121.050000000003 |

</details>

## CPU throughput - 8 threads

sysbench searches for prime numbers up to 20,000 with 8 worker(s) for 60 seconds. Events/s measures synthetic integer-arithmetic throughput; higher is better.

![CPU throughput - 8 threads — VM variation](charts/details/sysbench_8t_events_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 4,480.245 | 4,478.1849999999995 | 4,482.525 | 3 |
| Opt3 | 4,893.415 | 4,885.715 | 4,893.545 | 3 |
| Std4.Ax | 4,524.85 | 4,390.925 | 4,731.69 | 3 |

Unit: events/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 4,479.76 | 4,480.73 | 4,480.245 |
| Std3 / std3-02 | 4,478.23 | 4,478.14 | 4,478.1849999999995 |
| Std3 / std3-03 | 4,482.42 | 4,482.63 | 4,482.525 |
| Opt3 / opt3-01 | 4,893.43 | 4,893.66 | 4,893.545 |
| Opt3 / opt3-02 | 4,886.47 | 4,884.96 | 4,885.715 |
| Opt3 / opt3-03 | 4,893.09 | 4,893.74 | 4,893.415 |
| Std4.Ax / std4-ax-01 | 4,526.66 | 4,523.04 | 4,524.85 |
| Std4.Ax / std4-ax-02 | 4,398.63 | 4,383.22 | 4,390.925 |
| Std4.Ax / std4-ax-03 | 4,692.15 | 4,771.23 | 4,731.69 |

</details>

## CPU p95 latency - 8 threads

sysbench searches for prime numbers up to 20,000 with 8 worker(s) for 60 seconds. p95 is an event-latency percentile; lower is better. It is not application or network latency. Milliseconds are displayed as microseconds.

![CPU p95 latency - 8 threads — VM variation](charts/details/sysbench_8t_p95_ms.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,790 | 1,790 | 1,790 | 3 |
| Opt3 | 1,640 | 1,640 | 1,640 | 3 |
| Std4.Ax | 1,820 | 1,745 | 1,840 | 3 |

Unit: us. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,790 | 1,790 | 1,790 |
| Std3 / std3-02 | 1,790 | 1,790 | 1,790 |
| Std3 / std3-03 | 1,790 | 1,790 | 1,790 |
| Opt3 / opt3-01 | 1,640 | 1,640 | 1,640 |
| Opt3 / opt3-02 | 1,640 | 1,640 | 1,640 |
| Opt3 / opt3-03 | 1,640 | 1,640 | 1,640 |
| Std4.Ax / std4-ax-01 | 1,820 | 1,820 | 1,820 |
| Std4.Ax / std4-ax-02 | 1,820 | 1,860 | 1,840 |
| Std4.Ax / std4-ax-03 | 1,760 | 1,730 | 1,745 |

</details>

## Copy - 8 threads

STREAM Copy (c = a) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Copy - 8 threads — VM variation](charts/details/stream_8t_copy_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 94,126.5 | 92,944.75 | 96,873.54999999999 | 3 |
| Opt3 | 95,024.1 | 94,797 | 95,936.25 | 3 |
| Std4.Ax | 88,675 | 83,089.2 | 89,358.55 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 94,176.2 | 94,076.8 | 94,126.5 |
| Std3 / std3-02 | 93,105.4 | 92,784.1 | 92,944.75 |
| Std3 / std3-03 | 97,113.7 | 96,633.4 | 96,873.54999999999 |
| Opt3 / opt3-01 | 96,070.6 | 95,801.9 | 95,936.25 |
| Opt3 / opt3-02 | 95,215.5 | 94,378.5 | 94,797 |
| Opt3 / opt3-03 | 94,828.6 | 95,219.6 | 95,024.1 |
| Std4.Ax / std4-ax-01 | 88,750.5 | 88,599.5 | 88,675 |
| Std4.Ax / std4-ax-02 | 89,894 | 88,823.1 | 89,358.55 |
| Std4.Ax / std4-ax-03 | 83,029.4 | 83,149 | 83,089.2 |

</details>

## Scale - 8 threads

STREAM Scale (b = scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Scale - 8 threads — VM variation](charts/details/stream_8t_scale_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 55,347.45 | 54,322.2 | 55,372.55 | 3 |
| Opt3 | 54,781.7 | 54,509.7 | 55,189.7 | 3 |
| Std4.Ax | 56,730.05 | 56,260.45 | 60,681.35 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 55,331.9 | 55,413.2 | 55,372.55 |
| Std3 / std3-02 | 54,528.3 | 54,116.1 | 54,322.2 |
| Std3 / std3-03 | 55,270.4 | 55,424.5 | 55,347.45 |
| Opt3 / opt3-01 | 54,203.1 | 54,816.3 | 54,509.7 |
| Opt3 / opt3-02 | 55,022.9 | 54,540.5 | 54,781.7 |
| Opt3 / opt3-03 | 55,117.5 | 55,261.9 | 55,189.7 |
| Std4.Ax / std4-ax-01 | 56,323.2 | 56,197.7 | 56,260.45 |
| Std4.Ax / std4-ax-02 | 56,828.1 | 56,632 | 56,730.05 |
| Std4.Ax / std4-ax-03 | 60,632.5 | 60,730.2 | 60,681.35 |

</details>

## Add - 8 threads

STREAM Add (c = a + b) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Add - 8 threads — VM variation](charts/details/stream_8t_add_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 61,742.5 | 60,692.5 | 61,836.649999999994 | 3 |
| Opt3 | 62,131.35 | 61,735.05 | 62,657.5 | 3 |
| Std4.Ax | 57,118.05 | 56,821.35 | 60,690.95 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 61,770.7 | 61,902.6 | 61,836.649999999994 |
| Std3 / std3-02 | 60,891.5 | 60,493.5 | 60,692.5 |
| Std3 / std3-03 | 61,731.8 | 61,753.2 | 61,742.5 |
| Opt3 / opt3-01 | 61,431.4 | 62,038.7 | 61,735.05 |
| Opt3 / opt3-02 | 62,081.5 | 62,181.2 | 62,131.35 |
| Opt3 / opt3-03 | 62,640.5 | 62,674.5 | 62,657.5 |
| Std4.Ax / std4-ax-01 | 56,862 | 56,780.7 | 56,821.35 |
| Std4.Ax / std4-ax-02 | 57,415.3 | 56,820.8 | 57,118.05 |
| Std4.Ax / std4-ax-03 | 60,658.9 | 60,723 | 60,690.95 |

</details>

## Triad - 8 threads

STREAM Triad (a = b + scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![Triad - 8 threads — VM variation](charts/details/stream_8t_triad_mb_s.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 62,061.75 | 60,970 | 62,101.5 | 3 |
| Opt3 | 62,240.5 | 62,029.05 | 63,015.6 | 3 |
| Std4.Ax | 56,837.9 | 56,717.350000000006 | 60,581.4 | 3 |

Unit: MB/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 62,126.9 | 61,996.6 | 62,061.75 |
| Std3 / std3-02 | 61,173.6 | 60,766.4 | 60,970 |
| Std3 / std3-03 | 62,008.9 | 62,194.1 | 62,101.5 |
| Opt3 / opt3-01 | 61,694 | 62,364.1 | 62,029.05 |
| Opt3 / opt3-02 | 62,453.4 | 62,027.6 | 62,240.5 |
| Opt3 / opt3-03 | 63,036.5 | 62,994.7 | 63,015.6 |
| Std4.Ax / std4-ax-01 | 56,778.8 | 56,655.9 | 56,717.350000000006 |
| Std4.Ax / std4-ax-02 | 57,357.8 | 56,318 | 56,837.9 |
| Std4.Ax / std4-ax-03 | 60,617.8 | 60,545 | 60,581.4 |

</details>

## Multi-Core / File Compression / score

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Relative score; higher is better.

![Multi-Core / File Compression / score — VM variation](charts/details/gb7_multi_101_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 5,382.5 | 5,364.5 | 5,530.5 | 3 |
| Opt3 | 5,801.5 | 5,777.5 | 5,861 | 3 |
| Std4.Ax | 5,817.5 | 5,729 | 6,143 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 5,458 | 5,307 | 5,382.5 |
| Std3 / std3-02 | 5,396 | 5,333 | 5,364.5 |
| Std3 / std3-03 | 5,565 | 5,496 | 5,530.5 |
| Opt3 / opt3-01 | 5,712 | 5,843 | 5,777.5 |
| Opt3 / opt3-02 | 5,845 | 5,758 | 5,801.5 |
| Opt3 / opt3-03 | 5,890 | 5,832 | 5,861 |
| Std4.Ax / std4-ax-01 | 5,908 | 5,727 | 5,817.5 |
| Std4.Ax / std4-ax-02 | 5,628 | 5,830 | 5,729 |
| Std4.Ax / std4-ax-03 | 5,969 | 6,317 | 6,143 |

</details>

## Multi-Core / File Compression / throughput

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / File Compression / throughput — VM variation](charts/details/gb7_multi_101_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 803,005,457.9719595 | 800,307,030.5251968 | 825,107,838.022582 | 3 |
| Opt3 | 865,568,795.5600619 | 861,908,158.9659796 | 874,476,408.7166414 | 3 |
| Std4.Ax | 867,875,760.7307998 | 854,663,681.0366902 | 916,515,960.9532568 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 814,296,981.3102604 | 791,713,934.6336585 | 803,005,457.9719595 |
| Std3 / std3-02 | 805,008,260.4257189 | 795,605,800.6246746 | 800,307,030.5251968 |
| Std3 / std3-03 | 830,316,946.7969533 | 819,898,729.2482108 | 825,107,838.022582 |
| Opt3 / opt3-01 | 852,131,487.8548657 | 871,684,830.0770935 | 861,908,158.9659796 |
| Opt3 / opt3-02 | 872,068,065.8700483 | 859,069,525.2500756 | 865,568,795.5600619 |
| Opt3 / opt3-03 | 878,803,230.505907 | 870,149,586.9273757 | 874,476,408.7166414 |
| Std4.Ax / std4-ax-01 | 881,352,356.9660639 | 854,399,164.4955357 | 867,875,760.7307998 |
| Std4.Ax / std4-ax-02 | 839,620,547.0324413 | 869,706,815.0409393 | 854,663,681.0366902 |
| Std4.Ax / std4-ax-03 | 890,534,469.1127052 | 942,497,452.7938083 | 916,515,960.9532568 |

</details>

## Multi-Core / File Compression / internal runtime

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / File Compression / internal runtime — VM variation](charts/details/gb7_multi_101_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.503539429625 | 0.489973619 | 0.50515476575 | 3 |
| Opt3 | 0.4670775516250001 | 0.46230504712500003 | 0.46909520137500005 | 3 |
| Std4.Ax | 0.46592206037500006 | 0.4414435885 | 0.473157161625 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.496458871 | 0.51061998825 | 0.503539429625 |
| Std3 / std3-02 | 0.50218734375 | 0.5081221877500001 | 0.50515476575 |
| Std3 / std3-03 | 0.4868802950000001 | 0.49306694300000004 | 0.489973619 |
| Opt3 / opt3-01 | 0.47441617375000006 | 0.463774229 | 0.46909520137500005 |
| Opt3 / opt3-02 | 0.4635704205 | 0.4705846827500001 | 0.4670775516250001 |
| Opt3 / opt3-03 | 0.460017608 | 0.46459248625000005 | 0.46230504712500003 |
| Std4.Ax / std4-ax-01 | 0.45868710375000005 | 0.473157017 | 0.46592206037500006 |
| Std4.Ax / std4-ax-02 | 0.48148531075 | 0.4648290125 | 0.473157161625 |
| Std4.Ax / std4-ax-03 | 0.45395767825 | 0.42892949875 | 0.4414435885 |

</details>

## Multi-Core / Photo Library / score

Photo Library exercises photo-library processing. Parallel execution. Relative score; higher is better.

![Multi-Core / Photo Library / score — VM variation](charts/details/gb7_multi_105_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 6,264 | 6,240.5 | 6,275 | 3 |
| Opt3 | 6,847 | 6,808.5 | 6,956.5 | 3 |
| Std4.Ax | 7,582.5 | 7,352 | 7,771 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 6,222 | 6,259 | 6,240.5 |
| Std3 / std3-02 | 6,253 | 6,275 | 6,264 |
| Std3 / std3-03 | 6,343 | 6,207 | 6,275 |
| Opt3 / opt3-01 | 7,024 | 6,889 | 6,956.5 |
| Opt3 / opt3-02 | 6,778 | 6,839 | 6,808.5 |
| Opt3 / opt3-03 | 6,895 | 6,799 | 6,847 |
| Std4.Ax / std4-ax-01 | 7,661 | 7,504 | 7,582.5 |
| Std4.Ax / std4-ax-02 | 7,310 | 7,394 | 7,352 |
| Std4.Ax / std4-ax-03 | 7,677 | 7,865 | 7,771 |

</details>

## Multi-Core / Photo Library / throughput

Photo Library exercises photo-library processing. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Photo Library / throughput — VM variation](charts/details/gb7_multi_105_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 21.464966360768152 | 21.385374222329354 | 21.502614396127427 | 3 |
| Opt3 | 23.463555581558147 | 23.331413767407458 | 23.83911882312902 | 3 |
| Std4.Ax | 25.983842829445145 | 25.1945763743479 | 26.628417186170402 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 21.322357448458916 | 21.448390996199787 | 21.385374222329354 |
| Std3 / std3-02 | 21.427237123905382 | 21.502695597630918 | 21.464966360768152 |
| Std3 / std3-03 | 21.736195273182783 | 21.269033519072067 | 21.502614396127427 |
| Opt3 / opt3-01 | 24.07016755018851 | 23.60807009606953 | 23.83911882312902 |
| Opt3 / opt3-02 | 23.227711365588 | 23.435116169226916 | 23.331413767407458 |
| Opt3 / opt3-03 | 23.628227275543985 | 23.298883887572313 | 23.463555581558147 |
| Std4.Ax / std4-ax-01 | 26.252625735325893 | 25.7150599235644 | 25.983842829445145 |
| Std4.Ax / std4-ax-02 | 25.050864047415878 | 25.33828870127992 | 25.1945763743479 |
| Std4.Ax / std4-ax-03 | 26.306498664480443 | 26.95033570786036 | 26.628417186170402 |

</details>

## Multi-Core / Photo Library / internal runtime

Photo Library exercises photo-library processing. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Photo Library / internal runtime — VM variation](charts/details/gb7_multi_105_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.236208876 | 2.2325501408750004 | 2.2445441588749997 | 3 |
| Opt3 | 2.045826524 | 2.0136863972500003 | 2.0573527510000003 | 3 |
| Std4.Ax | 1.8474995025 | 1.802849036375 | 1.9052339321250003 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.25115820875 | 2.2379301089999997 | 2.2445441588749997 |
| Std3 / std3-02 | 2.240139488 | 2.2322782640000005 | 2.236208876 |
| Std3 / std3-03 | 2.2082981587500004 | 2.256802123 | 2.2325501408750004 |
| Opt3 / opt3-01 | 1.9941697497500002 | 2.0332030447500005 | 2.0136863972500003 |
| Opt3 / opt3-02 | 2.0664971785000006 | 2.0482083235 | 2.0573527510000003 |
| Opt3 / opt3-03 | 2.0314685245 | 2.0601845235000003 | 2.045826524 |
| Std4.Ax / std4-ax-01 | 1.8283885385 | 1.8666104665 | 1.8474995025 |
| Std4.Ax / std4-ax-02 | 1.9161015727500001 | 1.8943662915000001 | 1.9052339321250003 |
| Std4.Ax / std4-ax-03 | 1.824644192 | 1.7810538807500003 | 1.802849036375 |

</details>

## Multi-Core / Clang / score

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Relative score; higher is better.

![Multi-Core / Clang / score — VM variation](charts/details/gb7_multi_201_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 6,494 | 6,437.5 | 6,520 | 3 |
| Opt3 | 7,019.5 | 6,857.5 | 7,029 | 3 |
| Std4.Ax | 7,852 | 7,695.5 | 8,320 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 6,526 | 6,462 | 6,494 |
| Std3 / std3-02 | 6,387 | 6,488 | 6,437.5 |
| Std3 / std3-03 | 6,556 | 6,484 | 6,520 |
| Opt3 / opt3-01 | 7,087 | 6,952 | 7,019.5 |
| Opt3 / opt3-02 | 6,829 | 6,886 | 6,857.5 |
| Opt3 / opt3-03 | 7,000 | 7,058 | 7,029 |
| Std4.Ax / std4-ax-01 | 7,974 | 7,730 | 7,852 |
| Std4.Ax / std4-ax-02 | 7,648 | 7,743 | 7,695.5 |
| Std4.Ax / std4-ax-03 | 8,136 | 8,504 | 8,320 |

</details>

## Multi-Core / Clang / throughput

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Clang / throughput — VM variation](charts/details/gb7_multi_201_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 35,123.798301586256 | 34,817.25147246541 | 35,266.51967587245 | 3 |
| Opt3 | 37,967.054362817755 | 37,089.5194199673 | 38,016.688794955 | 3 |
| Std4.Ax | 42,469.24423841281 | 41,624.54432430281 | 44,999.49274713418 | 3 |

Unit: lines/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 35,295.14132297577 | 34,952.455280196744 | 35,123.798301586256 |
| Std3 / std3-02 | 34,545.575365173216 | 35,088.927579757605 | 34,817.25147246541 |
| Std3 / std3-03 | 35,461.21481024376 | 35,071.82454150114 | 35,266.51967587245 |
| Opt3 / opt3-01 | 38,330.79696253796 | 37,603.311763097554 | 37,967.054362817755 |
| Opt3 / opt3-02 | 36,936.10374387105 | 37,242.93509606355 | 37,089.5194199673 |
| Opt3 / opt3-03 | 37,859.633960048406 | 38,173.743629861594 | 38,016.688794955 |
| Std4.Ax / std4-ax-01 | 43,130.78012536482 | 41,807.70835146079 | 42,469.24423841281 |
| Std4.Ax / std4-ax-02 | 41,367.89590580119 | 41,881.19274280444 | 41,624.54432430281 |
| Std4.Ax / std4-ax-03 | 44,002.62868686332 | 45,996.356807405034 | 44,999.49274713418 |

</details>

## Multi-Core / Clang / internal runtime

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Clang / internal runtime — VM variation](charts/details/gb7_multi_201_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 7.124683756 | 7.095898016625 | 7.187679277750001 | 3 |
| Opt3 | 6.591582484750001 | 6.582484661875 | 6.747034889250001 | 3 |
| Std4.Ax | 5.89369405575 | 5.563681927375001 | 6.012066145250001 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 7.089927696 | 7.159439816 | 7.124683756 |
| Std3 / std3-02 | 7.2437641392500005 | 7.131594416250001 | 7.187679277750001 |
| Std3 / std3-03 | 7.0567238415 | 7.135072191750001 | 7.095898016625 |
| Opt3 / opt3-01 | 6.528431961500001 | 6.654733008000001 | 6.591582484750001 |
| Opt3 / opt3-02 | 6.774943067500001 | 6.719126711000001 | 6.747034889250001 |
| Opt3 / opt3-03 | 6.60967827275 | 6.555291051000001 | 6.582484661875 |
| Std4.Ax / std4-ax-01 | 5.8018890285 | 5.9854990830000006 | 5.89369405575 |
| Std4.Ax / std4-ax-02 | 6.049135314250001 | 5.974996976250001 | 6.012066145250001 |
| Std4.Ax / std4-ax-03 | 5.6869329735 | 5.44043088125 | 5.563681927375001 |

</details>

## Multi-Core / Text Processing / score

Text Processing exercises document/text transformations. Parallel execution. Relative score; higher is better.

![Multi-Core / Text Processing / score — VM variation](charts/details/gb7_multi_202_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 4,969 | 4,944 | 4,977 | 3 |
| Opt3 | 5,406.5 | 5,328.5 | 5,427 | 3 |
| Std4.Ax | 7,407.5 | 7,175.5 | 7,709 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 4,980 | 4,958 | 4,969 |
| Std3 / std3-02 | 4,977 | 4,911 | 4,944 |
| Std3 / std3-03 | 4,965 | 4,989 | 4,977 |
| Opt3 / opt3-01 | 5,431 | 5,382 | 5,406.5 |
| Opt3 / opt3-02 | 5,287 | 5,370 | 5,328.5 |
| Opt3 / opt3-03 | 5,435 | 5,419 | 5,427 |
| Std4.Ax / std4-ax-01 | 7,418 | 7,397 | 7,407.5 |
| Std4.Ax / std4-ax-02 | 7,219 | 7,132 | 7,175.5 |
| Std4.Ax / std4-ax-03 | 7,563 | 7,855 | 7,709 |

</details>

## Multi-Core / Text Processing / throughput

Text Processing exercises document/text transformations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Text Processing / throughput — VM variation](charts/details/gb7_multi_202_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 293.1725248331172 | 291.68372956077565 | 293.63504548632466 | 3 |
| Opt3 | 318.9997966673865 | 314.3778368427461 | 320.1800113972122 | 3 |
| Std4.Ax | 437.03957229630436 | 423.34147896227284 | 454.83582039093494 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 293.8091022475848 | 292.5359474186496 | 293.1725248331172 |
| Std3 / std3-02 | 293.63922353558127 | 289.72823558596997 | 291.68372956077565 |
| Std3 / std3-03 | 292.9132230262578 | 294.3568679463915 | 293.63504548632466 |
| Opt3 / opt3-01 | 320.4371144066626 | 317.5624789281104 | 318.9997966673865 |
| Opt3 / opt3-02 | 311.9312485206404 | 316.8244251648518 | 314.3778368427461 |
| Opt3 / opt3-03 | 320.6465603649007 | 319.71346242952364 | 320.1800113972122 |
| Std4.Ax / std4-ax-01 | 437.64266485052633 | 436.4364797420824 | 437.03957229630436 |
| Std4.Ax / std4-ax-02 | 425.8986016663986 | 420.78435625814706 | 423.34147896227284 |
| Std4.Ax / std4-ax-03 | 446.22264245748426 | 463.44899832438557 | 454.83582039093494 |

</details>

## Multi-Core / Text Processing / internal runtime

Text Processing exercises document/text transformations. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Text Processing / internal runtime — VM variation](charts/details/gb7_multi_202_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.648085614125 | 0.647065638375 | 0.65141974275 | 3 |
| Opt3 | 0.595623756875 | 0.59341744225 | 0.6044049092500001 | 3 |
| Std4.Ax | 0.43474406862500004 | 0.417883005375 | 0.44882663750000007 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.6466783995000001 | 0.64949282875 | 0.648085614125 |
| Std3 / std3-02 | 0.6470525215 | 0.655786964 | 0.65141974275 |
| Std3 / std3-03 | 0.6486562745 | 0.64547500225 | 0.647065638375 |
| Opt3 / opt3-01 | 0.5929400542500001 | 0.5983074595 | 0.595623756875 |
| Opt3 / opt3-02 | 0.6091085805 | 0.5997012380000001 | 0.6044049092500001 |
| Opt3 / opt3-03 | 0.5925527465000001 | 0.5942821380000001 | 0.59341744225 |
| Std4.Ax / std4-ax-01 | 0.43414414375000004 | 0.4353439935 | 0.43474406862500004 |
| Std4.Ax / std4-ax-02 | 0.44611557600000007 | 0.45153769900000007 | 0.44882663750000007 |
| Std4.Ax / std4-ax-03 | 0.42579641175 | 0.40996959899999996 | 0.417883005375 |

</details>

## Multi-Core / Asset Compression / score

Asset Compression exercises compression of application assets. Parallel execution. Relative score; higher is better.

![Multi-Core / Asset Compression / score — VM variation](charts/details/gb7_multi_203_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 5,277.5 | 5,269 | 5,279.5 | 3 |
| Opt3 | 5,784 | 5,729 | 5,786.5 | 3 |
| Std4.Ax | 8,811.5 | 8,460.5 | 9,184 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 5,273 | 5,282 | 5,277.5 |
| Std3 / std3-02 | 5,271 | 5,267 | 5,269 |
| Std3 / std3-03 | 5,286 | 5,273 | 5,279.5 |
| Opt3 / opt3-01 | 5,784 | 5,784 | 5,784 |
| Opt3 / opt3-02 | 5,726 | 5,732 | 5,729 |
| Opt3 / opt3-03 | 5,804 | 5,769 | 5,786.5 |
| Std4.Ax / std4-ax-01 | 8,790 | 8,833 | 8,811.5 |
| Std4.Ax / std4-ax-02 | 8,548 | 8,373 | 8,460.5 |
| Std4.Ax / std4-ax-03 | 9,019 | 9,349 | 9,184 |

</details>

## Multi-Core / Asset Compression / throughput

Asset Compression exercises compression of application assets. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Asset Compression / throughput — VM variation](charts/details/gb7_multi_203_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 122,961,719.48409252 | 122,763,964.50133747 | 123,000,010.48204112 | 3 |
| Opt3 | 134,762,950.63094765 | 133,475,819.8644729 | 134,821,817.0017957 | 3 |
| Std4.Ax | 205,291,791.65982574 | 197,123,930.2999149 | 213,980,087.2197214 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 122,846,753.4520836 | 123,076,685.51610143 | 122,961,719.48409252 |
| Std3 / std3-02 | 122,805,715.93918496 | 122,722,213.06348997 | 122,763,964.50133747 |
| Std3 / std3-03 | 123,152,334.88584267 | 122,847,686.07823956 | 123,000,010.48204112 |
| Opt3 / opt3-01 | 134,752,637.13434964 | 134,773,264.12754565 | 134,762,950.63094765 |
| Opt3 / opt3-02 | 133,408,027.22716205 | 133,543,612.50178376 | 133,475,819.8644729 |
| Opt3 / opt3-03 | 135,223,756.38049623 | 134,419,877.62309515 | 134,821,817.0017957 |
| Std4.Ax / std4-ax-01 | 204,791,004.24835402 | 205,792,579.07129747 | 205,291,791.65982574 |
| Std4.Ax / std4-ax-02 | 199,165,958.60754386 | 195,081,901.9922859 | 197,123,930.2999149 |
| Std4.Ax / std4-ax-03 | 210,136,592.4356054 | 217,823,582.0038374 | 213,980,087.2197214 |

</details>

## Multi-Core / Asset Compression / internal runtime

Asset Compression exercises compression of application assets. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Asset Compression / internal runtime — VM variation](charts/details/gb7_multi_203_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.92110929725 | 2.9202018557500002 | 2.9258125623750004 | 3 |
| Opt3 | 2.6653045842500003 | 2.6641645130000002 | 2.6910072627500004 | 3 |
| Std4.Ax | 1.749638611875 | 1.679129277875 | 1.822319878 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.9238404590000004 | 2.9183781355000002 | 2.92110929725 |
| Std3 / std3-02 | 2.9248175075000002 | 2.9268076172500006 | 2.9258125623750004 |
| Std3 / std3-03 | 2.9165854495000003 | 2.923818262 | 2.9202018557500002 |
| Opt3 / opt3-01 | 2.6655085617500003 | 2.6651006067500003 | 2.6653045842500003 |
| Opt3 / opt3-02 | 2.69237403075 | 2.6896404947500003 | 2.6910072627500004 |
| Opt3 / opt3-03 | 2.65622193625 | 2.6721070897500003 | 2.6641645130000002 |
| Std4.Ax / std4-ax-01 | 1.7539066685000002 | 1.74537055525 | 1.749638611875 |
| Std4.Ax / std4-ax-02 | 1.8034422675 | 1.8411974885000002 | 1.822319878 |
| Std4.Ax / std4-ax-03 | 1.709289676 | 1.64896887975 | 1.679129277875 |

</details>

## Multi-Core / HDR / score

HDR exercises high-dynamic-range image processing. Parallel execution. Relative score; higher is better.

![Multi-Core / HDR / score — VM variation](charts/details/gb7_multi_403_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 4,091.5 | 4,042 | 4,097 | 3 |
| Opt3 | 4,392 | 4,333.5 | 4,399.5 | 3 |
| Std4.Ax | 4,543 | 4,443 | 4,664.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 4,085 | 3,999 | 4,042 |
| Std3 / std3-02 | 4,121 | 4,073 | 4,097 |
| Std3 / std3-03 | 4,075 | 4,108 | 4,091.5 |
| Opt3 / opt3-01 | 4,317 | 4,467 | 4,392 |
| Opt3 / opt3-02 | 4,351 | 4,316 | 4,333.5 |
| Opt3 / opt3-03 | 4,385 | 4,414 | 4,399.5 |
| Std4.Ax / std4-ax-01 | 4,626 | 4,703 | 4,664.5 |
| Std4.Ax / std4-ax-02 | 4,668 | 4,418 | 4,543 |
| Std4.Ax / std4-ax-03 | 4,360 | 4,526 | 4,443 |

</details>

## Multi-Core / HDR / throughput

HDR exercises high-dynamic-range image processing. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / HDR / throughput — VM variation](charts/details/gb7_multi_403_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 247,233,079.01020387 | 244,221,692.6438921 | 247,562,181.9433465 | 3 |
| Opt3 | 265,387,738.78304577 | 261,819,742.64125925 | 265,797,961.72247022 | 3 |
| Std4.Ax | 274,491,056.51105297 | 268,449,259.54423213 | 281,830,450.0067354 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 246,828,595.06399542 | 241,614,790.22378883 | 244,221,692.6438921 |
| Std3 / std3-02 | 249,015,320.46399206 | 246,109,043.42270094 | 247,562,181.9433465 |
| Std3 / std3-03 | 246,226,287.61742482 | 248,239,870.40298292 | 247,233,079.01020387 |
| Opt3 / opt3-01 | 260,853,364.69422293 | 269,922,112.8718686 | 265,387,738.78304577 |
| Opt3 / opt3-02 | 262,891,110.8702095 | 260,748,374.41230902 | 261,819,742.64125925 |
| Opt3 / opt3-03 | 264,925,758.34649917 | 266,670,165.0984413 | 265,797,961.72247022 |
| Std4.Ax / std4-ax-01 | 279,479,392.8829058 | 284,181,507.130565 | 281,830,450.0067354 |
| Std4.Ax / std4-ax-02 | 282,017,928.28392965 | 266,964,184.73817626 | 274,491,056.51105297 |
| Std4.Ax / std4-ax-03 | 263,433,646.16953176 | 273,464,872.9189325 | 268,449,259.54423213 |

</details>

## Multi-Core / HDR / internal runtime

HDR exercises high-dynamic-range image processing. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / HDR / internal runtime — VM variation](charts/details/gb7_multi_403_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.268793343875 | 0.26844081425 | 0.272134207 | 3 |
| Opt3 | 0.250474680875 | 0.25001779225 | 0.253818203625 | 3 |
| Std4.Ax | 0.242279330625 | 0.235808901625 | 0.24763230762500002 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.26922935724999997 | 0.27503905675 | 0.272134207 |
| Std3 / std3-02 | 0.2668651225 | 0.27001650600000004 | 0.26844081425 |
| Std3 / std3-03 | 0.26988793375000003 | 0.267698754 | 0.268793343875 |
| Opt3 / opt3-01 | 0.25475425275 | 0.24619510900000002 | 0.250474680875 |
| Opt3 / opt3-02 | 0.25277957775000004 | 0.2548568295 | 0.253818203625 |
| Opt3 / opt3-03 | 0.25083821375 | 0.24919737075000004 | 0.25001779225 |
| Std4.Ax / std4-ax-01 | 0.2377760425 | 0.23384176075000002 | 0.235808901625 |
| Std4.Ax / std4-ax-02 | 0.23563574275000002 | 0.24892291850000003 | 0.242279330625 |
| Std4.Ax / std4-ax-03 | 0.25225898425000004 | 0.243005631 | 0.24763230762500002 |

</details>

## Multi-Core / Photo Editor / score

Photo Editor exercises image-editing operations. Parallel execution. Relative score; higher is better.

![Multi-Core / Photo Editor / score — VM variation](charts/details/gb7_multi_404_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 6,704.5 | 6,585 | 6,724.5 | 3 |
| Opt3 | 6,949 | 6,906.5 | 7,031 | 3 |
| Std4.Ax | 7,794.5 | 7,624 | 8,230 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 6,627 | 6,782 | 6,704.5 |
| Std3 / std3-02 | 6,577 | 6,593 | 6,585 |
| Std3 / std3-03 | 6,705 | 6,744 | 6,724.5 |
| Opt3 / opt3-01 | 6,997 | 6,901 | 6,949 |
| Opt3 / opt3-02 | 6,864 | 6,949 | 6,906.5 |
| Opt3 / opt3-03 | 6,978 | 7,084 | 7,031 |
| Std4.Ax / std4-ax-01 | 7,656 | 7,933 | 7,794.5 |
| Std4.Ax / std4-ax-02 | 7,723 | 7,525 | 7,624 |
| Std4.Ax / std4-ax-03 | 8,019 | 8,441 | 8,230 |

</details>

## Multi-Core / Photo Editor / throughput

Photo Editor exercises image-editing operations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Photo Editor / throughput — VM variation](charts/details/gb7_multi_404_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 123.19786905370441 | 120.99940293789919 | 123.57054606851949 | 3 |
| Opt3 | 127.6907861179759 | 126.91128517880072 | 129.1964580871002 | 3 |
| Std4.Ax | 143.22741489663187 | 140.09921084077146 | 151.22643835807833 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 121.76551364656743 | 124.63022446084138 | 123.19786905370441 |
| Std3 / std3-02 | 120.85087095051156 | 121.1479349252868 | 120.99940293789919 |
| Std3 / std3-03 | 123.21546977369505 | 123.92562236334393 | 123.57054606851949 |
| Opt3 / opt3-01 | 128.56768082353256 | 126.81389141241927 | 127.6907861179759 |
| Opt3 / opt3-02 | 126.13013994795692 | 127.69243040964453 | 126.91128517880072 |
| Opt3 / opt3-03 | 128.2147899292501 | 130.17812624495036 | 129.1964580871002 |
| Std4.Ax / std4-ax-01 | 140.69011252443562 | 145.76471726882812 | 143.22741489663187 |
| Std4.Ax / std4-ax-02 | 141.91599928494912 | 138.2824223965938 | 140.09921084077146 |
| Std4.Ax / std4-ax-03 | 147.34618284937267 | 155.106693866784 | 151.22643835807833 |

</details>

## Multi-Core / Photo Editor / internal runtime

Photo Editor exercises image-editing operations. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Photo Editor / internal runtime — VM variation](charts/details/gb7_multi_404_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.32472483512500006 | 0.3237044065 | 0.33058064175 | 3 |
| Opt3 | 0.31327151875000003 | 0.3096238865 | 0.315192737875 | 3 |
| Std4.Ax | 0.27936381525000004 | 0.26467826850000004 | 0.285559979375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.32850023625 | 0.32094943400000003 | 0.32472483512500006 |
| Std3 / std3-02 | 0.33098644374999997 | 0.33017483975 | 0.33058064175 |
| Std3 / std3-03 | 0.32463456150000003 | 0.3227742515 | 0.3237044065 |
| Opt3 / opt3-01 | 0.31112018 | 0.31542285750000004 | 0.31327151875000003 |
| Opt3 / opt3-02 | 0.31713276475 | 0.3132527110000001 | 0.315192737875 |
| Opt3 / opt3-03 | 0.31197648899999997 | 0.30727128400000003 | 0.3096238865 |
| Std4.Ax / std4-ax-01 | 0.28431280125 | 0.27441482925000005 | 0.27936381525000004 |
| Std4.Ax / std4-ax-02 | 0.2818568745 | 0.28926308425 | 0.285559979375 |
| Std4.Ax / std4-ax-03 | 0.2714695367500001 | 0.25788700025 | 0.26467826850000004 |

</details>

## Multi-Core / Ray Tracer / score

Ray Tracer exercises CPU rendering calculations. Parallel execution. Relative score; higher is better.

![Multi-Core / Ray Tracer / score — VM variation](charts/details/gb7_multi_501_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 7,782 | 7,550 | 7,921.5 | 3 |
| Opt3 | 8,439 | 8,103 | 8,515 | 3 |
| Std4.Ax | 9,224 | 8,929.5 | 10,305 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 7,811 | 7,753 | 7,782 |
| Std3 / std3-02 | 7,520 | 7,580 | 7,550 |
| Std3 / std3-03 | 7,930 | 7,913 | 7,921.5 |
| Opt3 / opt3-01 | 8,524 | 8,506 | 8,515 |
| Opt3 / opt3-02 | 8,123 | 8,083 | 8,103 |
| Opt3 / opt3-03 | 8,429 | 8,449 | 8,439 |
| Std4.Ax / std4-ax-01 | 9,235 | 9,213 | 9,224 |
| Std4.Ax / std4-ax-02 | 9,056 | 8,803 | 8,929.5 |
| Std4.Ax / std4-ax-03 | 10,149 | 10,461 | 10,305 |

</details>

## Multi-Core / Ray Tracer / throughput

Ray Tracer exercises CPU rendering calculations. Parallel execution. Workload throughput in the stated unit; higher is better.

![Multi-Core / Ray Tracer / throughput — VM variation](charts/details/gb7_multi_501_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2,186,005.2794863405 | 2,120,788.888520895 | 2,225,256.1519467393 | 3 |
| Opt3 | 2,370,578.292704522 | 2,276,280.321385082 | 2,391,833.722861805 | 3 |
| Std4.Ax | 2,591,045.766930615 | 2,508,409.717453407 | 2,894,681.4164451533 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2,194,214.285998675 | 2,177,796.2729740064 | 2,186,005.2794863405 |
| Std3 / std3-02 | 2,112,419.246436141 | 2,129,158.530605649 | 2,120,788.888520895 |
| Std3 / std3-03 | 2,227,660.927854806 | 2,222,851.376038672 | 2,225,256.1519467393 |
| Opt3 / opt3-01 | 2,394,391.9719590056 | 2,389,275.473764605 | 2,391,833.722861805 |
| Opt3 / opt3-02 | 2,281,931.1989586465 | 2,270,629.4438115167 | 2,276,280.321385082 |
| Opt3 / opt3-03 | 2,367,770.3453450687 | 2,373,386.2400639756 | 2,370,578.292704522 |
| Std4.Ax / std4-ax-01 | 2,594,063.851855477 | 2,588,027.6820057533 | 2,591,045.766930615 |
| Std4.Ax / std4-ax-02 | 2,543,921.64726502 | 2,472,897.7876417944 | 2,508,409.717453407 |
| Std4.Ax / std4-ax-03 | 2,850,920.988040063 | 2,938,441.8448502435 | 2,894,681.4164451533 |

</details>

## Multi-Core / Ray Tracer / internal runtime

Ray Tracer exercises CPU rendering calculations. Parallel execution. Internal workload execution time; lower is better.

![Multi-Core / Ray Tracer / internal runtime — VM variation](charts/details/gb7_multi_501_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 6.7455500143750005 | 6.626480824625 | 6.952992700625001 | 3 |
| Opt3 | 6.220263103750001 | 6.164984099000001 | 6.477976695875 | 3 |
| Std4.Ax | 5.690991720375 | 5.095196535625 | 5.879643933250001 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 6.72021875625 | 6.7708812725000005 | 6.7455500143750005 |
| Std3 / std3-02 | 6.980432518250001 | 6.925552883000001 | 6.952992700625001 |
| Std3 / std3-03 | 6.619319760750001 | 6.633641888500001 | 6.626480824625 |
| Opt3 / opt3-01 | 6.158390177 | 6.171578021000001 | 6.164984099000001 |
| Opt3 / opt3-02 | 6.4618950855 | 6.49405830625 | 6.477976695875 |
| Opt3 / opt3-03 | 6.2276309985000005 | 6.212895209000001 | 6.220263103750001 |
| Std4.Ax / std4-ax-01 | 5.6843627767500005 | 5.697620664 | 5.690991720375 |
| Std4.Ax / std4-ax-02 | 5.796404938750001 | 5.96288292775 | 5.879643933250001 |
| Std4.Ax / std4-ax-03 | 5.17222331375 | 5.0181697575 | 5.095196535625 |

</details>

## Single-Core / File Compression / score

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Relative score; higher is better.

![Single-Core / File Compression / score — VM variation](charts/details/gb7_single_101_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,455.5 | 1,440 | 1,457.5 | 3 |
| Opt3 | 1,579.5 | 1,556.5 | 1,582 | 3 |
| Std4.Ax | 1,581.5 | 1,548 | 1,631.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,456 | 1,455 | 1,455.5 |
| Std3 / std3-02 | 1,439 | 1,441 | 1,440 |
| Std3 / std3-03 | 1,462 | 1,453 | 1,457.5 |
| Opt3 / opt3-01 | 1,579 | 1,585 | 1,582 |
| Opt3 / opt3-02 | 1,559 | 1,554 | 1,556.5 |
| Opt3 / opt3-03 | 1,584 | 1,575 | 1,579.5 |
| Std4.Ax / std4-ax-01 | 1,587 | 1,576 | 1,581.5 |
| Std4.Ax / std4-ax-02 | 1,551 | 1,545 | 1,548 |
| Std4.Ax / std4-ax-03 | 1,593 | 1,670 | 1,631.5 |

</details>

## Single-Core / File Compression / throughput

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / File Compression / throughput — VM variation](charts/details/gb7_single_101_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 217,178,308.89530057 | 214,808,595.3696227 | 217,490,130.05770043 | 3 |
| Opt3 | 235,685,493.0551088 | 232,282,268.34054038 | 236,023,206.4520078 | 3 |
| Std4.Ax | 236,004,342.87492314 | 230,966,365.22287387 | 243,421,420.17867506 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 217,238,653.18681285 | 217,117,964.60378826 | 217,178,308.89530057 |
| Std3 / std3-02 | 214,628,629.2330764 | 214,988,561.50616902 | 214,808,595.3696227 |
| Std3 / std3-03 | 218,187,572.10520384 | 216,792,688.010197 | 217,490,130.05770043 |
| Opt3 / opt3-01 | 235,628,276.90504065 | 236,418,135.99897495 | 236,023,206.4520078 |
| Opt3 / opt3-02 | 232,657,672.75391647 | 231,906,863.9271643 | 232,282,268.34054038 |
| Opt3 / opt3-03 | 236,363,501.73962477 | 235,007,484.37059283 | 235,685,493.0551088 |
| Std4.Ax / std4-ax-01 | 236,828,897.33573562 | 235,179,788.41411066 | 236,004,342.87492314 |
| Std4.Ax / std4-ax-02 | 231,366,497.9279331 | 230,566,232.5178146 | 230,966,365.22287387 |
| Std4.Ax / std4-ax-03 | 237,702,911.97705802 | 249,139,928.3802921 | 243,421,420.17867506 |

</details>

## Single-Core / File Compression / internal runtime

File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / File Compression / internal runtime — VM variation](charts/details/gb7_single_101_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1.8614427622500003 | 1.8587929353750001 | 1.8819788987500001 | 3 |
| Opt3 | 1.715287183625 | 1.712823488625 | 1.7404084212500002 | 3 |
| Std4.Ax | 1.712976506625 | 1.6616787065 | 1.750324870625 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1.86092554925 | 1.8619599752500002 | 1.8614427622500003 |
| Std3 / std3-02 | 1.8835556162500002 | 1.88040218125 | 1.8819788987500001 |
| Std3 / std3-03 | 1.8528322035000002 | 1.86475366725 | 1.8587929353750001 |
| Opt3 / opt3-01 | 1.7156894974999999 | 1.7099574797500001 | 1.712823488625 |
| Opt3 / opt3-02 | 1.7375956495000002 | 1.7432211930000001 | 1.7404084212500002 |
| Opt3 / opt3-03 | 1.7103527280000002 | 1.7202216392500003 | 1.715287183625 |
| Std4.Ax / std4-ax-01 | 1.70699169125 | 1.7189613220000002 | 1.712976506625 |
| Std4.Ax / std4-ax-02 | 1.7472925580000003 | 1.7533571832500001 | 1.750324870625 |
| Std4.Ax / std4-ax-03 | 1.7007152190000001 | 1.622642194 | 1.6616787065 |

</details>

## Single-Core / Navigation / score

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Relative score; higher is better.

![Single-Core / Navigation / score — VM variation](charts/details/gb7_single_102_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,576 | 1,499.5 | 1,741.5 | 3 |
| Opt3 | 1,693 | 1,593.5 | 1,756 | 3 |
| Std4.Ax | 1,561.5 | 1,546.5 | 1,626 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,592 | 1,560 | 1,576 |
| Std3 / std3-02 | 1,492 | 1,507 | 1,499.5 |
| Std3 / std3-03 | 1,766 | 1,717 | 1,741.5 |
| Opt3 / opt3-01 | 1,771 | 1,741 | 1,756 |
| Opt3 / opt3-02 | 1,590 | 1,597 | 1,593.5 |
| Opt3 / opt3-03 | 1,704 | 1,682 | 1,693 |
| Std4.Ax / std4-ax-01 | 1,570 | 1,553 | 1,561.5 |
| Std4.Ax / std4-ax-02 | 1,556 | 1,537 | 1,546.5 |
| Std4.Ax / std4-ax-03 | 1,549 | 1,703 | 1,626 |

</details>

## Single-Core / Navigation / throughput

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Navigation / throughput — VM variation](charts/details/gb7_single_102_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 8.677164153746507 | 8.254008987677771 | 9.586711698131218 | 3 |
| Opt3 | 9.321244474566061 | 8.773366619308899 | 9.66671235291179 | 3 |
| Std4.Ax | 8.595894427778529 | 8.514621452376414 | 8.94996907440173 | 3 |

Unit: routes/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 8.766369279039946 | 8.587959028453065 | 8.677164153746507 |
| Std3 / std3-02 | 8.213485763856447 | 8.294532211499096 | 8.254008987677771 |
| Std3 / std3-03 | 9.721933552247432 | 9.451489844015006 | 9.586711698131218 |
| Opt3 / opt3-01 | 9.74982508630986 | 9.583599619513723 | 9.66671235291179 |
| Opt3 / opt3-02 | 8.755420718776989 | 8.791312519840806 | 8.773366619308899 |
| Opt3 / opt3-03 | 9.379484834564364 | 9.26300411456776 | 9.321244474566061 |
| Std4.Ax / std4-ax-01 | 8.643897938201198 | 8.547890917355858 | 8.595894427778529 |
| Std4.Ax / std4-ax-02 | 8.568318873754805 | 8.460924030998022 | 8.514621452376414 |
| Std4.Ax / std4-ax-03 | 8.526497512190868 | 9.373440636612592 | 8.94996907440173 |

</details>

## Single-Core / Navigation / internal runtime

Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Navigation / internal runtime — VM variation](charts/details/gb7_single_102_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.766172950625 | 2.5039634675 | 2.90774804475 | 3 |
| Opt3 | 2.574864015375 | 2.4829304316250003 | 2.7355633771250005 | 3 |
| Std4.Ax | 2.792117643625 | 2.68759035225 | 2.8187929078750003 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.7377354565 | 2.79461044475 | 2.766172950625 |
| Std3 / std3-02 | 2.9220236925000003 | 2.893472397 | 2.90774804475 |
| Std3 / std3-03 | 2.468644727 | 2.539282208 | 2.5039634675 |
| Opt3 / opt3-01 | 2.461582622 | 2.50427824125 | 2.4829304316250003 |
| Opt3 / opt3-02 | 2.7411589655000004 | 2.7299677887500002 | 2.7355633771250005 |
| Opt3 / opt3-03 | 2.55877592675 | 2.5909521040000003 | 2.574864015375 |
| Std4.Ax / std4-ax-01 | 2.77652514775 | 2.8077101395 | 2.792117643625 |
| Std4.Ax / std4-ax-02 | 2.80101620325 | 2.8365696125 | 2.8187929078750003 |
| Std4.Ax / std4-ax-03 | 2.8147548235000004 | 2.560425881 | 2.68759035225 |

</details>

## Single-Core / HTML5 Browser / score

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Relative score; higher is better.

![Single-Core / HTML5 Browser / score — VM variation](charts/details/gb7_single_103_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,390.5 | 1,368 | 1,395.5 | 3 |
| Opt3 | 1,507.5 | 1,472 | 1,509 | 3 |
| Std4.Ax | 1,614 | 1,594 | 1,657 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,392 | 1,389 | 1,390.5 |
| Std3 / std3-02 | 1,367 | 1,369 | 1,368 |
| Std3 / std3-03 | 1,398 | 1,393 | 1,395.5 |
| Opt3 / opt3-01 | 1,512 | 1,503 | 1,507.5 |
| Opt3 / opt3-02 | 1,478 | 1,466 | 1,472 |
| Opt3 / opt3-03 | 1,513 | 1,505 | 1,509 |
| Std4.Ax / std4-ax-01 | 1,608 | 1,620 | 1,614 |
| Std4.Ax / std4-ax-02 | 1,602 | 1,586 | 1,594 |
| Std4.Ax / std4-ax-03 | 1,618 | 1,696 | 1,657 |

</details>

## Single-Core / HTML5 Browser / throughput

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / HTML5 Browser / throughput — VM variation](charts/details/gb7_single_103_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 17.38328212221231 | 17.101584623404136 | 17.443164086347977 | 3 |
| Opt3 | 18.84112199119707 | 18.40046512389302 | 18.863723348725244 | 3 |
| Std4.Ax | 20.176213275309344 | 19.926313715697766 | 20.71279488152504 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 17.405841489064734 | 17.360722755359888 | 17.38328212221231 |
| Std3 / std3-02 | 17.08557152807566 | 17.117597718732615 | 17.101584623404136 |
| Std3 / std3-03 | 17.476477404164285 | 17.409850768531665 | 17.443164086347977 |
| Opt3 / opt3-01 | 18.895923607673414 | 18.786320374720727 | 18.84112199119707 |
| Opt3 / opt3-02 | 18.47070343632447 | 18.330226811461568 | 18.40046512389302 |
| Opt3 / opt3-03 | 18.910412925743778 | 18.81703377170671 | 18.863723348725244 |
| Std4.Ax / std4-ax-01 | 20.105860964466725 | 20.24656558615196 | 20.176213275309344 |
| Std4.Ax / std4-ax-02 | 20.028141203229776 | 19.82448622816576 | 19.926313715697766 |
| Std4.Ax / std4-ax-03 | 20.23112262082156 | 21.19446714222852 | 20.71279488152504 |

</details>

## Single-Core / HTML5 Browser / internal runtime

HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / HTML5 Browser / internal runtime — VM variation](charts/details/gb7_single_103_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.460213060875 | 0.458634060875 | 0.467793318 | 3 |
| Opt3 | 0.42460675562500005 | 0.42409702800000004 | 0.43477795350000004 | 3 |
| Std4.Ax | 0.39651133537500005 | 0.386443677875 | 0.40148965999999997 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.45961581375 | 0.46081030800000006 | 0.460213060875 |
| Std3 / std3-02 | 0.468231337 | 0.46735529900000006 | 0.467793318 |
| Std3 / std3-03 | 0.45775815200000003 | 0.45950996975 | 0.458634060875 |
| Opt3 / opt3-01 | 0.423371737 | 0.42584177425 | 0.42460675562500005 |
| Opt3 / opt3-02 | 0.43311831775000004 | 0.43643758925 | 0.43477795350000004 |
| Opt3 / opt3-03 | 0.423047346 | 0.42514671000000004 | 0.42409702800000004 |
| Std4.Ax / std4-ax-01 | 0.39789392825000003 | 0.3951287425000001 | 0.39651133537500005 |
| Std4.Ax / std4-ax-02 | 0.39943796675 | 0.40354135325 | 0.40148965999999997 |
| Std4.Ax / std4-ax-03 | 0.39543035500000007 | 0.37745700075 | 0.386443677875 |

</details>

## Single-Core / PDF Viewer / score

PDF Viewer exercises document rendering and processing. Single-thread execution. Relative score; higher is better.

![Single-Core / PDF Viewer / score — VM variation](charts/details/gb7_single_104_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,581 | 1,571 | 1,591 | 3 |
| Opt3 | 1,706.5 | 1,678.5 | 1,709 | 3 |
| Std4.Ax | 1,708.5 | 1,703 | 1,779 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,581 | 1,581 | 1,581 |
| Std3 / std3-02 | 1,570 | 1,572 | 1,571 |
| Std3 / std3-03 | 1,598 | 1,584 | 1,591 |
| Opt3 / opt3-01 | 1,705 | 1,713 | 1,709 |
| Opt3 / opt3-02 | 1,681 | 1,676 | 1,678.5 |
| Opt3 / opt3-03 | 1,704 | 1,709 | 1,706.5 |
| Std4.Ax / std4-ax-01 | 1,709 | 1,708 | 1,708.5 |
| Std4.Ax / std4-ax-02 | 1,704 | 1,702 | 1,703 |
| Std4.Ax / std4-ax-03 | 1,729 | 1,829 | 1,779 |

</details>

## Single-Core / PDF Viewer / throughput

PDF Viewer exercises document rendering and processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / PDF Viewer / throughput — VM variation](charts/details/gb7_single_104_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 70,992,858.85089958 | 70,536,919.121577 | 71,445,325.16151553 | 3 |
| Opt3 | 76,616,349.84389125 | 75,368,317.37308913 | 76,741,791.82686669 | 3 |
| Std4.Ax | 76,722,955.77865416 | 76,475,101.26194423 | 79,906,072.80606377 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 70,988,069.72852571 | 70,997,647.97327343 | 70,992,858.85089958 |
| Std3 / std3-02 | 70,481,921.23425904 | 70,591,917.00889494 | 70,536,919.121577 |
| Std3 / std3-03 | 71,760,689.67262062 | 71,129,960.65041044 | 71,445,325.16151553 |
| Opt3 / opt3-01 | 76,554,603.78255011 | 76,928,979.87118325 | 76,741,791.82686669 |
| Opt3 / opt3-02 | 75,474,341.63276929 | 75,262,293.113409 | 75,368,317.37308913 |
| Opt3 / opt3-03 | 76,508,746.94351357 | 76,723,952.74426892 | 76,616,349.84389125 |
| Std4.Ax / std4-ax-01 | 76,746,376.66630784 | 76,699,534.89100046 | 76,722,955.77865416 |
| Std4.Ax / std4-ax-02 | 76,508,541.2035385 | 76,441,661.32034998 | 76,475,101.26194423 |
| Std4.Ax / std4-ax-03 | 77,660,948.288 | 82,151,197.32412754 | 79,906,072.80606377 |

</details>

## Single-Core / PDF Viewer / internal runtime

PDF Viewer exercises document rendering and processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / PDF Viewer / internal runtime — VM variation](charts/details/gb7_single_104_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1.0187396521249998 | 1.012307649375 | 1.02532524625 | 3 |
| Opt3 | 0.943968001625 | 0.9424287416250001 | 0.9595992805 | 3 |
| Std4.Ax | 0.9426545941250001 | 0.90581826525 | 0.9457098145 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1.0188083755 | 1.01867092875 | 1.0187396521249998 |
| Std3 / std3-02 | 1.026124696 | 1.0245257965000003 | 1.02532524625 |
| Std3 / std3-03 | 1.0078392547500001 | 1.016776044 | 1.012307649375 |
| Opt3 / opt3-01 | 0.9447275072500001 | 0.9401299760000001 | 0.9424287416250001 |
| Opt3 / opt3-02 | 0.9582493657500001 | 0.96094919525 | 0.9595992805 |
| Opt3 / opt3-03 | 0.945293746 | 0.9426422572500001 | 0.943968001625 |
| Std4.Ax / std4-ax-01 | 0.9423668340000001 | 0.9429423542500001 | 0.9426545941250001 |
| Std4.Ax / std4-ax-02 | 0.945296288 | 0.9461233410000001 | 0.9457098145 |
| Std4.Ax / std4-ax-03 | 0.93126908175 | 0.8803674487500001 | 0.90581826525 |

</details>

## Single-Core / Photo Library / score

Photo Library exercises photo-library processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Photo Library / score — VM variation](charts/details/gb7_single_105_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,358.5 | 1,358.5 | 1,367 | 3 |
| Opt3 | 1,481.5 | 1,468.5 | 1,481.5 | 3 |
| Std4.Ax | 1,593 | 1,569.5 | 1,648.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,360 | 1,357 | 1,358.5 |
| Std3 / std3-02 | 1,361 | 1,356 | 1,358.5 |
| Std3 / std3-03 | 1,367 | 1,367 | 1,367 |
| Opt3 / opt3-01 | 1,481 | 1,482 | 1,481.5 |
| Opt3 / opt3-02 | 1,474 | 1,463 | 1,468.5 |
| Opt3 / opt3-03 | 1,480 | 1,483 | 1,481.5 |
| Std4.Ax / std4-ax-01 | 1,597 | 1,589 | 1,593 |
| Std4.Ax / std4-ax-02 | 1,570 | 1,569 | 1,569.5 |
| Std4.Ax / std4-ax-03 | 1,588 | 1,709 | 1,648.5 |

</details>

## Single-Core / Photo Library / throughput

Photo Library exercises photo-library processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Photo Library / throughput — VM variation](charts/details/gb7_single_105_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 4.656677696111984 | 4.655111006337149 | 4.6843347566190126 | 3 |
| Opt3 | 5.076655857537234 | 5.032313502239577 | 5.078076907606484 | 3 |
| Std4.Ax | 5.459294388441121 | 5.377125280510213 | 5.648961214232699 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 4.661597262128476 | 4.651758130095493 | 4.656677696111984 |
| Std3 / std3-02 | 4.664864629978425 | 4.645357382695873 | 4.655111006337149 |
| Std3 / std3-03 | 4.685032869926106 | 4.683636643311919 | 4.6843347566190126 |
| Opt3 / opt3-01 | 5.076615611210447 | 5.079538204002521 | 5.078076907606484 |
| Opt3 / opt3-02 | 5.050473987751843 | 5.014153016727311 | 5.032313502239577 |
| Opt3 / opt3-03 | 5.071380530421927 | 5.08193118465254 | 5.076655857537234 |
| Std4.Ax / std4-ax-01 | 5.474295425982977 | 5.444293350899264 | 5.459294388441121 |
| Std4.Ax / std4-ax-02 | 5.378877905625988 | 5.375372655394438 | 5.377125280510213 |
| Std4.Ax / std4-ax-03 | 5.440520424116101 | 5.857402004349297 | 5.648961214232699 |

</details>

## Single-Core / Photo Library / internal runtime

Photo Library exercises photo-library processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Photo Library / internal runtime — VM variation](charts/details/gb7_single_105_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.576947381 | 2.561729869875 | 2.577823099125 | 3 |
| Opt3 | 2.3637633305000003 | 2.3630994985 | 2.3846201703750003 | 3 |
| Std4.Ax | 2.198102859375 | 2.1271805945 | 2.23167596975 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.5742249545 | 2.5796698075 | 2.576947381 |
| Std3 / std3-02 | 2.572421914 | 2.58322428425 | 2.577823099125 |
| Std3 / std3-03 | 2.5613480915 | 2.56211164825 | 2.561729869875 |
| Opt3 / opt3-01 | 2.3637795175000003 | 2.3624194794999998 | 2.3630994985 |
| Opt3 / opt3-02 | 2.3760146135 | 2.39322572725 | 2.3846201703750003 |
| Opt3 / opt3-03 | 2.3662195980000003 | 2.361307063 | 2.3637633305000003 |
| Std4.Ax / std4-ax-01 | 2.192062917 | 2.2041428017499998 | 2.198102859375 |
| Std4.Ax / std4-ax-02 | 2.23094857525 | 2.23240336425 | 2.23167596975 |
| Std4.Ax / std4-ax-03 | 2.20567134475 | 2.04868984425 | 2.1271805945 |

</details>

## Single-Core / Clang / score

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Relative score; higher is better.

![Single-Core / Clang / score — VM variation](charts/details/gb7_single_201_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,330 | 1,315 | 1,346.5 | 3 |
| Opt3 | 1,448 | 1,420 | 1,456.5 | 3 |
| Std4.Ax | 1,529 | 1,500 | 1,582 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,329 | 1,331 | 1,330 |
| Std3 / std3-02 | 1,317 | 1,313 | 1,315 |
| Std3 / std3-03 | 1,345 | 1,348 | 1,346.5 |
| Opt3 / opt3-01 | 1,460 | 1,453 | 1,456.5 |
| Opt3 / opt3-02 | 1,428 | 1,412 | 1,420 |
| Opt3 / opt3-03 | 1,444 | 1,452 | 1,448 |
| Std4.Ax / std4-ax-01 | 1,530 | 1,528 | 1,529 |
| Std4.Ax / std4-ax-02 | 1,501 | 1,499 | 1,500 |
| Std4.Ax / std4-ax-03 | 1,533 | 1,631 | 1,582 |

</details>

## Single-Core / Clang / throughput

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Clang / throughput — VM variation](charts/details/gb7_single_201_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 7,194.691289248713 | 7,111.992119793611 | 7,282.773384502172 | 3 |
| Opt3 | 7,830.913283516689 | 7,679.995756372704 | 7,878.428682110454 | 3 |
| Std4.Ax | 8,269.525250933715 | 8,113.470608618591 | 8,556.468950830407 | 3 |

Unit: lines/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 7,190.467903628316 | 7,198.914674869108 | 7,194.691289248713 |
| Std3 / std3-02 | 7,123.8320815786765 | 7,100.152158008546 | 7,111.992119793611 |
| Std3 / std3-03 | 7,273.524275787453 | 7,292.022493216892 | 7,282.773384502172 |
| Opt3 / opt3-01 | 7,896.479578221074 | 7,860.3777859998345 | 7,878.428682110454 |
| Opt3 / opt3-02 | 7,723.06002125199 | 7,636.9314914934175 | 7,679.995756372704 |
| Opt3 / opt3-03 | 7,809.106370799244 | 7,852.720196234134 | 7,830.913283516689 |
| Std4.Ax / std4-ax-01 | 8,276.122935805492 | 8,262.927566061937 | 8,269.525250933715 |
| Std4.Ax / std4-ax-02 | 8,117.809886219388 | 8,109.131331017794 | 8,113.470608618591 |
| Std4.Ax / std4-ax-03 | 8,290.70266216657 | 8,822.235239494246 | 8,556.468950830407 |

</details>

## Single-Core / Clang / internal runtime

Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Clang / internal runtime — VM variation](charts/details/gb7_single_201_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1.0869128890000002 | 1.0737684945000001 | 1.099554322 | 3 |
| Opt3 | 0.9986141282500001 | 0.9925889243750001 | 1.018261745625 | 3 |
| Std4.Ax | 0.945641344625 | 0.9148109580000001 | 0.9638294897499999 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1.0875509222500002 | 1.0862748557500002 | 1.0869128890000002 |
| Std3 / std3-02 | 1.09772379675 | 1.1013848472499999 | 1.099554322 |
| Std3 / std3-03 | 1.0751321785 | 1.0724048105000001 | 1.0737684945000001 |
| Opt3 / opt3-01 | 0.9903147247500002 | 0.9948631240000001 | 0.9925889243750001 |
| Opt3 / opt3-02 | 1.01255201675 | 1.0239714745000001 | 1.018261745625 |
| Opt3 / opt3-03 | 1.0013949905000001 | 0.9958332660000001 | 0.9986141282500001 |
| Std4.Ax / std4-ax-01 | 0.9448868825000001 | 0.94639580675 | 0.945641344625 |
| Std4.Ax / std4-ax-02 | 0.96331401075 | 0.96434496875 | 0.9638294897499999 |
| Std4.Ax / std4-ax-03 | 0.943225239 | 0.8863966770000001 | 0.9148109580000001 |

</details>

## Single-Core / Text Processing / score

Text Processing exercises document/text transformations. Single-thread execution. Relative score; higher is better.

![Single-Core / Text Processing / score — VM variation](charts/details/gb7_single_202_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,374.5 | 1,364 | 1,380 | 3 |
| Opt3 | 1,504 | 1,482 | 1,510 | 3 |
| Std4.Ax | 1,640 | 1,604 | 1,697 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,373 | 1,376 | 1,374.5 |
| Std3 / std3-02 | 1,360 | 1,368 | 1,364 |
| Std3 / std3-03 | 1,383 | 1,377 | 1,380 |
| Opt3 / opt3-01 | 1,511 | 1,509 | 1,510 |
| Opt3 / opt3-02 | 1,483 | 1,481 | 1,482 |
| Opt3 / opt3-03 | 1,511 | 1,497 | 1,504 |
| Std4.Ax / std4-ax-01 | 1,640 | 1,640 | 1,640 |
| Std4.Ax / std4-ax-02 | 1,596 | 1,612 | 1,604 |
| Std4.Ax / std4-ax-03 | 1,653 | 1,741 | 1,697 |

</details>

## Single-Core / Text Processing / throughput

Text Processing exercises document/text transformations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Text Processing / throughput — VM variation](charts/details/gb7_single_202_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 81.1098923987768 | 80.456127597895 | 81.42952052134531 | 3 |
| Opt3 | 88.75182830593798 | 87.42971602191022 | 89.07648276719736 | 3 |
| Std4.Ax | 96.75115590266302 | 94.627924253786 | 100.10704711882101 | 3 |

Unit: pages/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 81.01561619057608 | 81.20416860697749 | 81.1098923987768 |
| Std3 / std3-02 | 80.23020499167326 | 80.68205020411676 | 80.456127597895 |
| Std3 / std3-03 | 81.62426787295512 | 81.2347731697355 | 81.42952052134531 |
| Opt3 / opt3-01 | 89.12098817938954 | 89.03197735500518 | 89.07648276719736 |
| Opt3 / opt3-02 | 87.47234579195934 | 87.38708625186109 | 87.42971602191022 |
| Opt3 / opt3-03 | 89.15548487314969 | 88.34817173872626 | 88.75182830593798 |
| Std4.Ax / std4-ax-01 | 96.7398133766344 | 96.76249842869161 | 96.75115590266302 |
| Std4.Ax / std4-ax-02 | 94.1499909327984 | 95.1058575747736 | 94.627924253786 |
| Std4.Ax / std4-ax-03 | 97.51502985746876 | 102.69906438017325 | 100.10704711882101 |

</details>

## Single-Core / Text Processing / internal runtime

Text Processing exercises document/text transformations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Text Processing / internal runtime — VM variation](charts/details/gb7_single_202_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.3425041147500005 | 2.3333194835000004 | 2.3615541020000004 | 3 |
| Opt3 | 2.1408452533750006 | 2.132998986125 | 2.1731746803750003 | 3 |
| Std4.Ax | 1.96380085425 | 1.89924156775 | 2.00791519375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.3452268702500003 | 2.3397813592500003 | 2.3425041147500005 |
| Std3 / std3-02 | 2.36818539875 | 2.35492280525 | 2.3615541020000004 |
| Std3 / std3-03 | 2.3277391020000002 | 2.338899865 | 2.3333194835000004 |
| Opt3 / opt3-01 | 2.13193327275 | 2.1340646995000006 | 2.132998986125 |
| Opt3 / opt3-02 | 2.1721150642500002 | 2.1742342965 | 2.1731746803750003 |
| Opt3 / opt3-03 | 2.1311083695000006 | 2.1505821372500002 | 2.1408452533750006 |
| Std4.Ax / std4-ax-01 | 1.9640310785000001 | 1.96357063 | 1.96380085425 |
| Std4.Ax / std4-ax-02 | 2.0180564875 | 1.9977739 | 2.00791519375 |
| Std4.Ax / std4-ax-03 | 1.9484175955 | 1.8500655400000001 | 1.89924156775 |

</details>

## Single-Core / Asset Compression / score

Asset Compression exercises compression of application assets. Single-thread execution. Relative score; higher is better.

![Single-Core / Asset Compression / score — VM variation](charts/details/gb7_single_203_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,037.5 | 1,035.5 | 1,040.5 | 3 |
| Opt3 | 1,136.5 | 1,127.5 | 1,142.5 | 3 |
| Std4.Ax | 1,760.5 | 1,724.5 | 1,810.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,038 | 1,033 | 1,035.5 |
| Std3 / std3-02 | 1,042 | 1,039 | 1,040.5 |
| Std3 / std3-03 | 1,040 | 1,035 | 1,037.5 |
| Opt3 / opt3-01 | 1,143 | 1,142 | 1,142.5 |
| Opt3 / opt3-02 | 1,132 | 1,123 | 1,127.5 |
| Opt3 / opt3-03 | 1,137 | 1,136 | 1,136.5 |
| Std4.Ax / std4-ax-01 | 1,760 | 1,761 | 1,760.5 |
| Std4.Ax / std4-ax-02 | 1,716 | 1,733 | 1,724.5 |
| Std4.Ax / std4-ax-03 | 1,765 | 1,856 | 1,810.5 |

</details>

## Single-Core / Asset Compression / throughput

Asset Compression exercises compression of application assets. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Asset Compression / throughput — VM variation](charts/details/gb7_single_203_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 24,174,003.00198931 | 24,126,433.381618805 | 24,241,043.995670356 | 3 |
| Opt3 | 26,484,055.876023762 | 26,270,420.096452937 | 26,612,788.832496323 | 3 |
| Std4.Ax | 41,007,853.02555075 | 40,174,040.17761269 | 42,187,875.45553499 | 3 |

Unit: B/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 24,195,584.18280239 | 24,057,282.58043522 | 24,126,433.381618805 |
| Std3 / std3-02 | 24,282,072.67164405 | 24,200,015.319696657 | 24,241,043.995670356 |
| Std3 / std3-03 | 24,231,295.210521612 | 24,116,710.793457005 | 24,174,003.00198931 |
| Opt3 / opt3-01 | 26,624,710.04063631 | 26,600,867.62435634 | 26,612,788.832496323 |
| Opt3 / opt3-02 | 26,364,963.25959816 | 26,175,876.93330772 | 26,270,420.096452937 |
| Opt3 / opt3-03 | 26,497,357.154768858 | 26,470,754.597278662 | 26,484,055.876023762 |
| Std4.Ax / std4-ax-01 | 40,996,094.71260892 | 41,019,611.33849259 | 41,007,853.02555075 |
| Std4.Ax / std4-ax-02 | 39,970,377.76282283 | 40,377,702.592402555 | 40,174,040.17761269 |
| Std4.Ax / std4-ax-03 | 41,124,175.38102571 | 43,251,575.530044265 | 42,187,875.45553499 |

</details>

## Single-Core / Asset Compression / internal runtime

Asset Compression exercises compression of application assets. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Asset Compression / internal runtime — VM variation](charts/details/gb7_single_203_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 3.714592960375 | 3.7043096927500003 | 3.721926621375 | 3 |
| Opt3 | 3.3905720510000004 | 3.37417080125 | 3.418188201625 | 3 |
| Std4.Ax | 2.1897289850000003 | 2.129834629875 | 2.2352341066249997 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 3.71125889425 | 3.7325943485 | 3.721926621375 |
| Std3 / std3-02 | 3.6980400402500004 | 3.71057934525 | 3.7043096927500003 |
| Std3 / std3-03 | 3.7057894025 | 3.72339651825 | 3.714592960375 |
| Opt3 / opt3-01 | 3.37265934025 | 3.3756822622500002 | 3.37417080125 |
| Opt3 / opt3-02 | 3.405886673 | 3.43048973025 | 3.418188201625 |
| Opt3 / opt3-03 | 3.3888691795000003 | 3.3922749225000004 | 3.3905720510000004 |
| Std4.Ax / std4-ax-01 | 2.190356853 | 2.1891011170000003 | 2.1897289850000003 |
| Std4.Ax / std4-ax-02 | 2.2465656325 | 2.22390258075 | 2.2352341066249997 |
| Std4.Ax / std4-ax-03 | 2.18353501725 | 2.0761342425000002 | 2.129834629875 |

</details>

## Single-Core / HDR / score

HDR exercises high-dynamic-range image processing. Single-thread execution. Relative score; higher is better.

![Single-Core / HDR / score — VM variation](charts/details/gb7_single_403_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,231 | 1,193.5 | 1,242 | 3 |
| Opt3 | 1,306.5 | 1,274 | 1,316.5 | 3 |
| Std4.Ax | 1,300.5 | 1,284 | 1,333.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,242 | 1,220 | 1,231 |
| Std3 / std3-02 | 1,207 | 1,180 | 1,193.5 |
| Std3 / std3-03 | 1,240 | 1,244 | 1,242 |
| Opt3 / opt3-01 | 1,321 | 1,312 | 1,316.5 |
| Opt3 / opt3-02 | 1,268 | 1,280 | 1,274 |
| Opt3 / opt3-03 | 1,299 | 1,314 | 1,306.5 |
| Std4.Ax / std4-ax-01 | 1,312 | 1,289 | 1,300.5 |
| Std4.Ax / std4-ax-02 | 1,294 | 1,274 | 1,284 |
| Std4.Ax / std4-ax-03 | 1,312 | 1,355 | 1,333.5 |

</details>

## Single-Core / HDR / throughput

HDR exercises high-dynamic-range image processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / HDR / throughput — VM variation](charts/details/gb7_single_403_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 74,380,244.20288488 | 72,109,113.7110712 | 75,048,684.41955861 | 3 |
| Opt3 | 78,930,757.50579783 | 76,973,115.67326026 | 79,543,497.24713436 | 3 |
| Std4.Ax | 78,576,522.98572308 | 77,592,565.59305242 | 80,570,773.13458204 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 75,053,119.72929986 | 73,707,368.67646989 | 74,380,244.20288488 |
| Std3 / std3-02 | 72,934,359.76748517 | 71,283,867.6546572 | 72,109,113.7110712 |
| Std3 / std3-03 | 74,903,072.54614593 | 75,194,296.29297128 | 75,048,684.41955861 |
| Opt3 / opt3-01 | 79,789,186.04139893 | 79,297,808.4528698 | 79,543,497.24713436 |
| Opt3 / opt3-02 | 76,619,513.86162275 | 77,326,717.48489776 | 76,973,115.67326026 |
| Opt3 / opt3-03 | 78,488,066.13126603 | 79,373,448.88032962 | 78,930,757.50579783 |
| Std4.Ax / std4-ax-01 | 79,298,922.39040552 | 77,854,123.58104064 | 78,576,522.98572308 |
| Std4.Ax / std4-ax-02 | 78,194,989.16764833 | 76,990,142.01845649 | 77,592,565.59305242 |
| Std4.Ax / std4-ax-03 | 79,249,002.3042421 | 81,892,543.964922 | 80,570,773.13458204 |

</details>

## Single-Core / HDR / internal runtime

HDR exercises high-dynamic-range image processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / HDR / internal runtime — VM variation](charts/details/gb7_single_403_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.893502617125 | 0.885475270875 | 0.9216894430000001 | 3 |
| Opt3 | 0.841948013125 | 0.8354440060000001 | 0.8633521696249999 | 3 |
| Std4.Ax | 0.8457885221250001 | 0.8250062728750001 | 0.856493266625 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.8854196100000001 | 0.90158562425 | 0.893502617125 |
| Std3 / std3-02 | 0.9111412537500001 | 0.9322376322500001 | 0.9216894430000001 |
| Std3 / std3-03 | 0.8871932985 | 0.88375724325 | 0.885475270875 |
| Opt3 / opt3-01 | 0.8328635407500001 | 0.83802447125 | 0.8354440060000001 |
| Opt3 / opt3-02 | 0.86731826725 | 0.859386072 | 0.8633521696249999 |
| Opt3 / opt3-03 | 0.84667016625 | 0.83722586 | 0.841948013125 |
| Std4.Ax / std4-ax-01 | 0.8380126992500001 | 0.853564345 | 0.8457885221250001 |
| Std4.Ax / std4-ax-02 | 0.8498435092500001 | 0.8631430240000001 | 0.856493266625 |
| Std4.Ax / std4-ax-03 | 0.8385405754999999 | 0.8114719702500001 | 0.8250062728750001 |

</details>

## Single-Core / Photo Editor / score

Photo Editor exercises image-editing operations. Single-thread execution. Relative score; higher is better.

![Single-Core / Photo Editor / score — VM variation](charts/details/gb7_single_404_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,546 | 1,518.5 | 1,557.5 | 3 |
| Opt3 | 1,591.5 | 1,543 | 1,624 | 3 |
| Std4.Ax | 1,829.5 | 1,818 | 1,834.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,595 | 1,497 | 1,546 |
| Std3 / std3-02 | 1,585 | 1,452 | 1,518.5 |
| Std3 / std3-03 | 1,505 | 1,610 | 1,557.5 |
| Opt3 / opt3-01 | 1,540 | 1,643 | 1,591.5 |
| Opt3 / opt3-02 | 1,616 | 1,632 | 1,624 |
| Opt3 / opt3-03 | 1,529 | 1,557 | 1,543 |
| Std4.Ax / std4-ax-01 | 1,889 | 1,747 | 1,818 |
| Std4.Ax / std4-ax-02 | 1,771 | 1,898 | 1,834.5 |
| Std4.Ax / std4-ax-03 | 1,798 | 1,861 | 1,829.5 |

</details>

## Single-Core / Photo Editor / throughput

Photo Editor exercises image-editing operations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Photo Editor / throughput — VM variation](charts/details/gb7_single_404_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 28.404930496809598 | 27.90193812171695 | 28.61658556305061 | 3 |
| Opt3 | 29.245574984257335 | 28.358827948709745 | 29.843674340600103 | 3 |
| Std4.Ax | 33.62180099246363 | 33.40175728935535 | 33.708879902822 | 3 |

Unit: images/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 29.304459768295104 | 27.50540122532409 | 28.404930496809598 |
| Std3 / std3-02 | 29.129168272651775 | 26.674707970782123 | 27.90193812171695 |
| Std3 / std3-03 | 27.65708997726094 | 29.576081148840277 | 28.61658556305061 |
| Opt3 / opt3-01 | 28.305469630705336 | 30.185680337809334 | 29.245574984257335 |
| Opt3 / opt3-02 | 29.701058585453147 | 29.986290095747055 | 29.843674340600103 |
| Opt3 / opt3-03 | 28.10340241668155 | 28.61425348073794 | 28.358827948709745 |
| Std4.Ax / std4-ax-01 | 34.7032064315619 | 32.1003081471488 | 33.40175728935535 |
| Std4.Ax / std4-ax-02 | 32.53612344864418 | 34.88163635699981 | 33.708879902822 |
| Std4.Ax / std4-ax-03 | 33.043325120860956 | 34.20027686406632 | 33.62180099246363 |

</details>

## Single-Core / Photo Editor / internal runtime

Photo Editor exercises image-editing operations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Photo Editor / internal runtime — VM variation](charts/details/gb7_single_404_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.352404971875 | 0.34984099712500005 | 0.3590927305 | 3 |
| Opt3 | 0.34228575925000004 | 0.33508703575000004 | 0.35265249075000005 | 3 |
| Std4.Ax | 0.297514137625 | 0.29701724425 | 0.29984065012500005 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.34124498724999996 | 0.36356495650000004 | 0.352404971875 |
| Std3 / std3-02 | 0.34329850775000004 | 0.37488695325 | 0.3590927305 |
| Std3 / std3-03 | 0.36157093925 | 0.33811105500000005 | 0.34984099712500005 |
| Opt3 / opt3-01 | 0.35328860925000005 | 0.33128290925000003 | 0.34228575925000004 |
| Opt3 / opt3-02 | 0.33668833625000005 | 0.33348573525 | 0.33508703575000004 |
| Opt3 / opt3-03 | 0.3558288015 | 0.34947618 | 0.35265249075000005 |
| Std4.Ax / std4-ax-01 | 0.28815781100000004 | 0.31152348925000006 | 0.29984065012500005 |
| Std4.Ax / std4-ax-02 | 0.30735069025 | 0.28668379825 | 0.29701724425 |
| Std4.Ax / std4-ax-03 | 0.3026329815 | 0.29239529375 | 0.297514137625 |

</details>

## Single-Core / Ray Tracer / score

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Ray Tracer / score — VM variation](charts/details/gb7_single_501_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,407 | 1,341.5 | 1,438.5 | 3 |
| Opt3 | 1,508 | 1,424.5 | 1,526 | 3 |
| Std4.Ax | 1,454.5 | 1,453.5 | 1,561 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,400 | 1,414 | 1,407 |
| Std3 / std3-02 | 1,327 | 1,356 | 1,341.5 |
| Std3 / std3-03 | 1,437 | 1,440 | 1,438.5 |
| Opt3 / opt3-01 | 1,512 | 1,540 | 1,526 |
| Opt3 / opt3-02 | 1,434 | 1,415 | 1,424.5 |
| Opt3 / opt3-03 | 1,511 | 1,505 | 1,508 |
| Std4.Ax / std4-ax-01 | 1,459 | 1,450 | 1,454.5 |
| Std4.Ax / std4-ax-02 | 1,463 | 1,444 | 1,453.5 |
| Std4.Ax / std4-ax-03 | 1,523 | 1,599 | 1,561 |

</details>

## Single-Core / Ray Tracer / throughput

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Ray Tracer / throughput — VM variation](charts/details/gb7_single_501_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 395,263.6037048036 | 376,867.2089063575 | 404,080.8822981374 | 3 |
| Opt3 | 423,643.3636165388 | 400,158.84632262366 | 428,621.66311016143 | 3 |
| Std4.Ax | 408,499.65935897536 | 408,329.39748154103 | 438,451.3690252702 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 393,199.5428764194 | 397,327.6645331879 | 395,263.6037048036 |
| Std3 / std3-02 | 372,772.4016853883 | 380,962.0161273267 | 376,867.2089063575 |
| Std3 / std3-03 | 403,785.6910124247 | 404,376.07358385006 | 404,080.8822981374 |
| Opt3 / opt3-01 | 424,675.996166534 | 432,567.33005378884 | 428,621.66311016143 |
| Opt3 / opt3-02 | 402,957.42884301045 | 397,360.2638022368 | 400,158.84632262366 |
| Opt3 / opt3-03 | 424,546.500884441 | 422,740.2263486367 | 423,643.3636165388 |
| Std4.Ax / std4-ax-01 | 409,764.4246896575 | 407,234.89402829326 | 408,499.65935897536 |
| Std4.Ax / std4-ax-02 | 410,975.10074274725 | 405,683.6942203348 | 408,329.39748154103 |
| Std4.Ax / std4-ax-03 | 427,859.8621654652 | 449,042.8758850753 | 438,451.3690252702 |

</details>

## Single-Core / Ray Tracer / internal runtime

Ray Tracer exercises CPU rendering calculations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Ray Tracer / internal runtime — VM variation](charts/details/gb7_single_501_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.07421667275 | 2.02890182 | 2.175665007625 | 3 |
| Opt3 | 1.935221453625 | 1.91289790125 | 2.04888660875 | 3 |
| Std4.Ax | 2.00697317675 | 1.8709456713750001 | 2.0078750755000003 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.08504820225 | 2.06338514325 | 2.07421667275 |
| Std3 / std3-02 | 2.199304445 | 2.15202557025 | 2.175665007625 |
| Std3 / std3-03 | 2.030383984 | 2.027419656 | 2.02890182 |
| Opt3 / opt3-01 | 1.9305070392500001 | 1.89528876325 | 1.91289790125 |
| Opt3 / opt3-02 | 2.0345573535000003 | 2.063215864 | 2.04888660875 |
| Opt3 / opt3-03 | 1.9310958830000002 | 1.93934702425 | 1.935221453625 |
| Std4.Ax / std4-ax-01 | 2.00075934025 | 2.01318701325 | 2.00697317675 |
| Std4.Ax / std4-ax-02 | 1.9948653787500001 | 2.02088477225 | 2.0078750755000003 |
| Std4.Ax / std4-ax-03 | 1.9161414110000001 | 1.82574993175 | 1.8709456713750001 |

</details>

## Single-Core / Structure from Motion / score

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Structure from Motion / score — VM variation](charts/details/gb7_single_502_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,690.5 | 1,677.5 | 1,698.5 | 3 |
| Opt3 | 1,757.5 | 1,726 | 1,759 | 3 |
| Std4.Ax | 1,728 | 1,724 | 1,832.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,694 | 1,687 | 1,690.5 |
| Std3 / std3-02 | 1,691 | 1,664 | 1,677.5 |
| Std3 / std3-03 | 1,695 | 1,702 | 1,698.5 |
| Opt3 / opt3-01 | 1,766 | 1,749 | 1,757.5 |
| Opt3 / opt3-02 | 1,730 | 1,722 | 1,726 |
| Opt3 / opt3-03 | 1,760 | 1,758 | 1,759 |
| Std4.Ax / std4-ax-01 | 1,731 | 1,725 | 1,728 |
| Std4.Ax / std4-ax-02 | 1,740 | 1,708 | 1,724 |
| Std4.Ax / std4-ax-03 | 1,788 | 1,877 | 1,832.5 |

</details>

## Single-Core / Structure from Motion / throughput

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Structure from Motion / throughput — VM variation](charts/details/gb7_single_502_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 30,563.773638435516 | 30,319.897396246444 | 30,701.185986083477 | 3 |
| Opt3 | 31,770.801728990205 | 31,198.497200489423 | 31,793.80418300302 | 3 |
| Std4.Ax | 31,239.155363927675 | 31,163.229928062814 | 33,129.49504943442 | 3 |

Unit: pixels/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 30,629.50916219608 | 30,498.038114674953 | 30,563.773638435516 |
| Std3 / std3-02 | 30,563.607934172298 | 30,076.186858320587 | 30,319.897396246444 |
| Std3 / std3-03 | 30,637.617042888567 | 30,764.754929278388 | 30,701.185986083477 |
| Opt3 / opt3-01 | 31,917.89985556421 | 31,623.703602416204 | 31,770.801728990205 |
| Opt3 / opt3-02 | 31,273.485514162458 | 31,123.508886816388 | 31,198.497200489423 |
| Opt3 / opt3-03 | 31,808.766785128504 | 31,778.841580877535 | 31,793.80418300302 |
| Std4.Ax / std4-ax-01 | 31,290.661031443386 | 31,187.649696411965 | 31,239.155363927675 |
| Std4.Ax / std4-ax-02 | 31,454.937484884 | 30,871.52237124163 | 31,163.229928062814 |
| Std4.Ax / std4-ax-03 | 32,326.922830049516 | 33,932.06726881932 | 33,129.49504943442 |

</details>

## Single-Core / Structure from Motion / internal runtime

Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Structure from Motion / internal runtime — VM variation](charts/details/gb7_single_502_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.61748994125 | 2.605773699375 | 2.63870184025 | 3 |
| Opt3 | 2.51808927125 | 2.51621407925 | 2.5642408885 | 3 |
| Std4.Ax | 2.5608956625 | 2.4161846322500002 | 2.567352951375 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.611860333 | 2.6231195495 | 2.61748994125 |
| Std3 / std3-02 | 2.6174920242499997 | 2.6599116562500003 | 2.63870184025 |
| Std3 / std3-03 | 2.61116913525 | 2.6003782635 | 2.605773699375 |
| Opt3 / opt3-01 | 2.50643057225 | 2.52974797025 | 2.51808927125 |
| Opt3 / opt3-02 | 2.5580775115 | 2.5704042655 | 2.5642408885 |
| Opt3 / opt3-03 | 2.5150299142500003 | 2.51739824425 | 2.51621407925 |
| Std4.Ax / std4-ax-01 | 2.55667337675 | 2.56511794825 | 2.5608956625 |
| Std4.Ax / std4-ax-02 | 2.54332090275 | 2.5913850000000003 | 2.567352951375 |
| Std4.Ax / std4-ax-03 | 2.474717449 | 2.3576518155 | 2.4161846322500002 |

</details>

## Single-Core / Game Physics / score

Game Physics exercises a physics-simulation workload. Single-thread execution. Relative score; higher is better.

![Single-Core / Game Physics / score — VM variation](charts/details/gb7_single_603_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,261 | 1,245.5 | 1,273.5 | 3 |
| Opt3 | 1,344.5 | 1,314 | 1,361 | 3 |
| Std4.Ax | 1,441 | 1,413 | 1,489 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,253 | 1,269 | 1,261 |
| Std3 / std3-02 | 1,241 | 1,250 | 1,245.5 |
| Std3 / std3-03 | 1,284 | 1,263 | 1,273.5 |
| Opt3 / opt3-01 | 1,363 | 1,359 | 1,361 |
| Opt3 / opt3-02 | 1,329 | 1,299 | 1,314 |
| Opt3 / opt3-03 | 1,336 | 1,353 | 1,344.5 |
| Std4.Ax / std4-ax-01 | 1,460 | 1,422 | 1,441 |
| Std4.Ax / std4-ax-02 | 1,431 | 1,395 | 1,413 |
| Std4.Ax / std4-ax-03 | 1,483 | 1,495 | 1,489 |

</details>

## Single-Core / Game Physics / throughput

Game Physics exercises a physics-simulation workload. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Game Physics / throughput — VM variation](charts/details/gb7_single_603_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 51.015006078125325 | 50.37927988371578 | 51.49399775617931 | 3 |
| Opt3 | 54.369651609476364 | 53.14157213784848 | 55.03340937771547 | 3 |
| Std4.Ax | 58.25936495284731 | 57.132685756568726 | 60.227739530296816 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 50.693687147857176 | 51.33632500839348 | 51.015006078125325 |
| Std3 / std3-02 | 50.20441524410708 | 50.55414452332449 | 50.37927988371578 |
| Std3 / std3-03 | 51.91057349018048 | 51.07742202217813 | 51.49399775617931 |
| Opt3 / opt3-01 | 55.10570152654047 | 54.96111722889048 | 55.03340937771547 |
| Opt3 / opt3-02 | 53.74144036849513 | 52.54170390720183 | 53.14157213784848 |
| Opt3 / opt3-03 | 54.03656550810644 | 54.70273771084628 | 54.369651609476364 |
| Std4.Ax / std4-ax-01 | 59.02773522984837 | 57.49099467584625 | 58.25936495284731 |
| Std4.Ax / std4-ax-02 | 57.857656331196765 | 56.40771518194069 | 57.132685756568726 |
| Std4.Ax / std4-ax-03 | 59.99061008733768 | 60.46486897325595 | 60.227739530296816 |

</details>

## Single-Core / Game Physics / internal runtime

Game Physics exercises a physics-simulation workload. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Game Physics / internal runtime — VM variation](charts/details/gb7_single_603_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.4503566445000002 | 2.427626258875 | 2.4812086686250003 | 3 |
| Opt3 | 2.2991630065 | 2.271351477375 | 2.3525071746250004 | 3 |
| Std4.Ax | 2.145951074 | 2.075487785375 | 2.1882417866250004 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.4657902597500003 | 2.43492302925 | 2.4503566445000002 |
| Std3 / std3-02 | 2.48982085325 | 2.4725964840000003 | 2.4812086686250003 |
| Std3 / std3-03 | 2.4079872672500002 | 2.4472652505 | 2.427626258875 |
| Opt3 / opt3-01 | 2.26836781925 | 2.2743351355 | 2.271351477375 |
| Opt3 / opt3-02 | 2.3259518007500004 | 2.3790625485000003 | 2.3525071746250004 |
| Opt3 / opt3-03 | 2.313248424 | 2.285077589 | 2.2991630065 |
| Std4.Ax / std4-ax-01 | 2.1176485852500004 | 2.17425356275 | 2.145951074 |
| Std4.Ax / std4-ax-02 | 2.16047465325 | 2.21600892 | 2.1882417866250004 |
| Std4.Ax / std4-ax-03 | 2.083659423 | 2.06731614775 | 2.075487785375 |

</details>

## Single-Core / Video Encoder / score

Video Encoder exercises CPU video encoding. Single-thread execution. Relative score; higher is better.

![Single-Core / Video Encoder / score — VM variation](charts/details/gb7_single_701_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,346 | 1,301 | 1,398.5 | 3 |
| Opt3 | 1,427 | 1,389.5 | 1,460.5 | 3 |
| Std4.Ax | 1,590.5 | 1,564.5 | 1,675.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,356 | 1,336 | 1,346 |
| Std3 / std3-02 | 1,310 | 1,292 | 1,301 |
| Std3 / std3-03 | 1,398 | 1,399 | 1,398.5 |
| Opt3 / opt3-01 | 1,460 | 1,461 | 1,460.5 |
| Opt3 / opt3-02 | 1,387 | 1,392 | 1,389.5 |
| Opt3 / opt3-03 | 1,416 | 1,438 | 1,427 |
| Std4.Ax / std4-ax-01 | 1,590 | 1,591 | 1,590.5 |
| Std4.Ax / std4-ax-02 | 1,561 | 1,568 | 1,564.5 |
| Std4.Ax / std4-ax-03 | 1,638 | 1,713 | 1,675.5 |

</details>

## Single-Core / Video Encoder / throughput

Video Encoder exercises CPU video encoding. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Video Encoder / throughput — VM variation](charts/details/gb7_single_701_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 48.96506452248992 | 47.31920794249385 | 50.87800904377392 | 3 |
| Opt3 | 51.89112887391512 | 50.547289713110374 | 53.127067506989434 | 3 |
| Std4.Ax | 57.854140159225935 | 56.90862108976805 | 60.94892902706172 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 49.32060936228388 | 48.609519682695954 | 48.96506452248992 |
| Std3 / std3-02 | 47.65213001954773 | 46.98628586543996 | 47.31920794249385 |
| Std3 / std3-03 | 50.858811443006694 | 50.89720664454115 | 50.87800904377392 |
| Opt3 / opt3-01 | 53.098393840118625 | 53.15574117386024 | 53.127067506989434 |
| Opt3 / opt3-02 | 50.46514989445379 | 50.62942953176696 | 50.547289713110374 |
| Opt3 / opt3-03 | 51.48977476405608 | 52.29248298377416 | 51.89112887391512 |
| Std4.Ax / std4-ax-01 | 57.84299014997042 | 57.86529016848146 | 57.854140159225935 |
| Std4.Ax / std4-ax-02 | 56.77712723451723 | 57.040114945018864 | 56.90862108976805 |
| Std4.Ax / std4-ax-03 | 59.593317147013686 | 62.30454090710976 | 60.94892902706172 |

</details>

## Single-Core / Video Encoder / internal runtime

Video Encoder exercises CPU video encoding. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Video Encoder / internal runtime — VM variation](charts/details/gb7_single_701_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1.53178506575 | 1.4741144963750001 | 1.58505849925 | 3 |
| Opt3 | 1.44542022175 | 1.4117101765000002 | 1.4837629965000003 | 3 |
| Std4.Ax | 1.29636362375 | 1.23114748325 | 1.3179092901250002 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1.5206624770000001 | 1.5429076545 | 1.53178506575 |
| Std3 / std3-02 | 1.5739065592500001 | 1.5962104392500003 | 1.58505849925 |
| Std3 / std3-03 | 1.47467071825 | 1.4735582745000002 | 1.4741144963750001 |
| Opt3 / opt3-01 | 1.41247210275 | 1.4109482502500001 | 1.4117101765000002 |
| Opt3 / opt3-02 | 1.4861741252500003 | 1.4813518677500002 | 1.4837629965000003 |
| Opt3 / opt3-03 | 1.4565998850000001 | 1.4342405585000002 | 1.44542022175 |
| Std4.Ax / std4-ax-01 | 1.296613467 | 1.2961137805000003 | 1.29636362375 |
| Std4.Ax / std4-ax-02 | 1.3209544697500002 | 1.3148641105000003 | 1.3179092901250002 |
| Std4.Ax / std4-ax-03 | 1.25853037875 | 1.20376458775 | 1.23114748325 |

</details>

## Single-Core / Audio Encoder / score

Audio Encoder exercises CPU audio encoding. Single-thread execution. Relative score; higher is better.

![Single-Core / Audio Encoder / score — VM variation](charts/details/gb7_single_702_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,267.5 | 1,263.5 | 1,274.5 | 3 |
| Opt3 | 1,330 | 1,326.5 | 1,338.5 | 3 |
| Std4.Ax | 1,299 | 1,297.5 | 1,410.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,257 | 1,278 | 1,267.5 |
| Std3 / std3-02 | 1,287 | 1,262 | 1,274.5 |
| Std3 / std3-03 | 1,260 | 1,267 | 1,263.5 |
| Opt3 / opt3-01 | 1,333 | 1,327 | 1,330 |
| Opt3 / opt3-02 | 1,324 | 1,329 | 1,326.5 |
| Opt3 / opt3-03 | 1,354 | 1,323 | 1,338.5 |
| Std4.Ax / std4-ax-01 | 1,296 | 1,302 | 1,299 |
| Std4.Ax / std4-ax-02 | 1,304 | 1,291 | 1,297.5 |
| Std4.Ax / std4-ax-03 | 1,384 | 1,437 | 1,410.5 |

</details>

## Single-Core / Audio Encoder / throughput

Audio Encoder exercises CPU audio encoding. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Audio Encoder / throughput — VM variation](charts/details/gb7_single_702_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,763,713.927169988 | 1,758,549.9370051192 | 1,773,684.503096727 | 3 |
| Opt3 | 1,851,291.390140638 | 1,846,463.1009374058 | 1,863,547.182217135 | 3 |
| Std4.Ax | 1,808,095.5184336584 | 1,806,439.5042930455 | 1,963,535.3697638186 | 3 |

Unit: samples/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,749,177.9479622652 | 1,778,249.9063777109 | 1,763,713.927169988 |
| Std3 / std3-02 | 1,791,274.9223470048 | 1,756,094.0838464492 | 1,773,684.503096727 |
| Std3 / std3-03 | 1,754,184.5586468105 | 1,762,915.3153634279 | 1,758,549.9370051192 |
| Opt3 / opt3-01 | 1,855,700.4147204799 | 1,846,882.365560796 | 1,851,291.390140638 |
| Opt3 / opt3-02 | 1,843,308.109432464 | 1,849,618.0924423477 | 1,846,463.1009374058 |
| Opt3 / opt3-03 | 1,885,293.701807683 | 1,841,800.6626265873 | 1,863,547.182217135 |
| Std4.Ax / std4-ax-01 | 1,804,464.5974433173 | 1,811,726.4394239995 | 1,808,095.5184336584 |
| Std4.Ax / std4-ax-02 | 1,815,408.0480524143 | 1,797,470.9605336764 | 1,806,439.5042930455 |
| Std4.Ax / std4-ax-03 | 1,926,684.0099909143 | 2,000,386.729536723 | 1,963,535.3697638186 |

</details>

## Single-Core / Audio Encoder / internal runtime

Audio Encoder exercises CPU audio encoding. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Audio Encoder / internal runtime — VM variation](charts/details/gb7_single_702_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 0.9183972525 | 0.9132623742500001 | 0.9210372402500001 | 3 |
| Opt3 | 0.874896947875 | 0.8692565480000001 | 0.877182288625 | 3 |
| Std4.Ax | 0.89579699475 | 0.8251701141250001 | 0.8966366825000001 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 0.9259663957500001 | 0.91082810925 | 0.9183972525 |
| Std3 / std3-02 | 0.9042051445000001 | 0.9223196040000001 | 0.9132623742500001 |
| Std3 / std3-03 | 0.9233235990000002 | 0.9187508815000001 | 0.9210372402500001 |
| Opt3 / opt3-01 | 0.8728132985 | 0.8769805972500001 | 0.874896947875 |
| Opt3 / opt3-02 | 0.8786811015 | 0.87568347575 | 0.877182288625 |
| Opt3 / opt3-03 | 0.859112826 | 0.8794002700000001 | 0.8692565480000001 |
| Std4.Ax / std4-ax-01 | 0.8975958865 | 0.893998103 | 0.89579699475 |
| Std4.Ax / std4-ax-02 | 0.8921850940000001 | 0.9010882710000001 | 0.8966366825000001 |
| Std4.Ax / std4-ax-03 | 0.8406567925 | 0.80968343575 | 0.8251701141250001 |

</details>

## Single-Core / Video Player / score

Video Player exercises video playback/processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Video Player / score — VM variation](charts/details/gb7_single_703_score.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 1,526 | 1,437 | 1,562 | 3 |
| Opt3 | 1,608 | 1,514 | 1,622 | 3 |
| Std4.Ax | 1,663 | 1,650.5 | 1,782.5 | 3 |

Unit: score. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 1,527 | 1,525 | 1,526 |
| Std3 / std3-02 | 1,439 | 1,435 | 1,437 |
| Std3 / std3-03 | 1,564 | 1,560 | 1,562 |
| Opt3 / opt3-01 | 1,620 | 1,624 | 1,622 |
| Opt3 / opt3-02 | 1,512 | 1,516 | 1,514 |
| Opt3 / opt3-03 | 1,601 | 1,615 | 1,608 |
| Std4.Ax / std4-ax-01 | 1,666 | 1,660 | 1,663 |
| Std4.Ax / std4-ax-02 | 1,648 | 1,653 | 1,650.5 |
| Std4.Ax / std4-ax-03 | 1,729 | 1,836 | 1,782.5 |

</details>

## Single-Core / Video Player / throughput

Video Player exercises video playback/processing. Single-thread execution. Workload throughput in the stated unit; higher is better.

![Single-Core / Video Player / throughput — VM variation](charts/details/gb7_single_703_rate.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 161.3414588641304 | 151.9476305425896 | 165.14775389937753 | 3 |
| Opt3 | 169.95823338781577 | 160.03823455816973 | 171.42632713193717 | 3 |
| Std4.Ax | 175.82908134875032 | 174.49320298780222 | 188.46853595315977 | 3 |

Unit: frames/s. Preferred direction: higher.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 161.43989291192784 | 161.24302481633296 | 161.3414588641304 |
| Std3 / std3-02 | 152.15621874477236 | 151.73904234040685 | 151.9476305425896 |
| Std3 / std3-03 | 165.3583548368711 | 164.93715296188398 | 165.14775389937753 |
| Opt3 / opt3-01 | 171.22015073431248 | 171.63250352956186 | 171.42632713193717 |
| Opt3 / opt3-02 | 159.87071664147788 | 160.20575247486158 | 160.03823455816973 |
| Opt3 / opt3-03 | 169.2405360166688 | 170.67593075896272 | 169.95823338781577 |
| Std4.Ax / std4-ax-01 | 176.12930143565916 | 175.52886126184146 | 175.82908134875032 |
| Std4.Ax / std4-ax-02 | 174.19482236409092 | 174.79158361151352 | 174.49320298780222 |
| Std4.Ax / std4-ax-03 | 182.8070297745586 | 194.13004213176094 | 188.46853595315977 |

</details>

## Single-Core / Video Player / internal runtime

Video Player exercises video playback/processing. Single-thread execution. Internal workload execution time; lower is better.

![Single-Core / Video Player / internal runtime — VM variation](charts/details/gb7_single_703_runtime_seconds.png)

<details><summary>Show precise shape and run values</summary>

| Shape | Aggregate | Lowest VM median | Highest VM median | VM count |
| :--- | ---: | ---: | ---: | ---: |
| Std3 | 2.975057880625 | 2.9064929388750005 | 3.1589890730000003 | 3 |
| Opt3 | 2.824273646 | 2.8000407076250005 | 2.9992865595000002 | 3 |
| Std4.Ax | 2.7299317935000005 | 2.5491444923750004 | 2.7508315242500005 | 3 |

Unit: s. Preferred direction: lower.

| Shape / VM | Run 1 | Run 2 | VM median |
| :--- | ---: | ---: | ---: |
| Std3 / std3-01 | 2.9732428047500004 | 2.9768729565000003 | 2.975057880625 |
| Std3 / std3-02 | 3.1546525272500006 | 3.16332561875 | 3.1589890730000003 |
| Std3 / std3-03 | 2.9027864995000003 | 2.9101993782500006 | 2.9064929388750005 |
| Opt3 / opt3-01 | 2.8034083485 | 2.7966730667500004 | 2.8000407076250005 |
| Opt3 / opt3-02 | 3.00242602325 | 2.9961470957500005 | 2.9992865595000002 |
| Opt3 / opt3-03 | 2.8361999512500002 | 2.81234734075 | 2.824273646 |
| Std4.Ax / std4-ax-01 | 2.7252705602500003 | 2.7345930267500007 | 2.7299317935000005 |
| Std4.Ax / std4-ax-02 | 2.75553540275 | 2.7461276457500006 | 2.7508315242500005 |
| Std4.Ax / std4-ax-03 | 2.6257195940000004 | 2.47256939075 | 2.5491444923750004 |

</details>

