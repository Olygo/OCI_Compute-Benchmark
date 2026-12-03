# OCI Compute Benchmark — December 2026 — Intel

**Structured edition · existing CPU and memory measurements**

**3 shapes · 9 VMs · 8 vCPU / 32 GB per VM · 2 measured runs · no whole-suite warmup.** Measurements: 29 November 2026 (UTC).

[Executive summary](#executive-summary) | [Scope and methodology](#scope-and-methodology) | [Single-Core overall](#single-core-overall) | [Multi-Core overall](#multi-core-overall) | [CPU analysis](#single-core-analysis) | [Memory analysis](#memory-analysis) | [Workload guidance](#workload-guidance) | [Detailed results](DETAILS.md) | [All families](../README.md)

<a id="executive-summary"></a>

## 1. Executive Summary

- **Overall CPU:** Standard4.Ax has the highest Geekbench overall scores. Relative to Optimized3, the observed differences are +6% Single-Core and +16% Multi-Core.
- **Workload trade-off:** Optimized3 leads prime-search throughput and eight-thread STREAM Triad; the Geekbench ranking is not universal.
- **Regional context:** Standard4.Ax was measured in Ashburn; Standard3 and Optimized3 were measured in Frankfurt. Shape and region effects cannot be separated here.

**Regional limitation:** Std4.Ax was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

The following overall scores are entry points, not substitutes for the workload breakdown. These findings describe the retained samples at eight vCPU / 32 GB; they do not establish application SLAs or performance at another VM size.

<a id="single-core-overall"></a>

### 1.1 Single-Core Overall Score

Geekbench Single-Core combines its single-thread workload scores. Use it as a broad CPU responsiveness proxy; higher is better.

![Single-Core Overall Score](charts/single-core-overall.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Single-Core Overall Score (Score) | 1,389 | 1,485 | **1,573** |

</details>

<a id="multi-core-overall"></a>

### 1.2 Multi-Core Overall Score

Geekbench Multi-Core combines the parallel workloads across the exposed CPUs. It is a parallel-compute proxy, not a promise of application scaling; higher is better.

![Multi-Core Overall Score](charts/multi-core-overall.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Multi-Core Overall Score (Score) | 5,757 | 6,238 | **7,244** |

</details>

<a id="scope-and-methodology"></a>

## 2. Benchmark Scope and Methodology

This Intel cohort contains 3 shapes and 9 independently provisioned VMs, with two measured suite passes per VM. Measurements were collected on 29 November 2026 (UTC); this edition reorganizes those measurements without adding tests.

**Configuration:** Ubuntu 24.04; Geekbench 7.1.0 with native x86 exports; sysbench 1.0.20; STREAM 5.10. Each VM exposes eight vCPU and 32 GB RAM. The benchmark service was limited to 28 GiB. Three VMs and two runs are the sampling units, not six independent VM observations.

<details>
<summary>Show tested shapes, processors and allocations</summary>

| Shape | Region | Guest-reported processor | OCPU | vCPU | RAM GB |
| :--- | :--- | :--- | ---: | ---: | ---: |
| VM.Standard3.Flex | eu-frankfurt-1 | Intel(R) Xeon(R) Platinum 8358 CPU @ 2.60GHz | 4 | 8 | 32 |
| VM.Optimized3.Flex | eu-frankfurt-1 | Intel(R) Xeon(R) Gold 6354 CPU @ 3.00GHz | 4 | 8 | 32 |
| VM.Standard4.Ax.Flex | us-ashburn-1 | Intel(R) Xeon(R) 6987P-C | 4 | 8 | 32 |

</details>

### 2.1 Measurement and aggregation

- **Geekbench:** 16 Single-Core and eight Multi-Core workload scores, with separate overall scores. The two overall scores summarize different workload sets; their ratio is not a parallel-efficiency measurement.
- **sysbench:** prime search up to 20,000, for 60 seconds with one and eight workers. Throughput is events/s; p95 is synthetic event latency.
- **STREAM:** Copy, Scale, Add and Triad at one and eight threads, using three 1-GiB arrays and 20 internal timings. The first internal timing is excluded by STREAM.
- **Repetitions:** two measured runs, no excluded whole-suite warmup. Passive settling/cooldown and tool-internal timing loops remain part of the retained protocol.
- **Aggregation:** take the median of the two runs for each VM, then the median of the three VM medians. With two runs, the per-VM median equals their arithmetic mean.

### 2.2 Interpretation limits

**Regional limitation:** Std4.Ax was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

Three-VM min/max ranges and individual run values are available in [DETAILS.md](DETAILS.md). They are not confidence intervals. Small aggregate differences are not evidence of statistical significance; a matching rounded value does not prove equivalence. Placement diversity does not demonstrate the absence of host contention.

CPU/memory tests do not establish network, storage or Acceleron acceleration benefits. Published client tables use whole numbers; bold marks the best unrounded aggregate, not statistical significance. No measured scenario is replaced with an inferred value.

<a id="single-core-analysis"></a>

## 3. Single-Core Performance Analysis

Start with the [overall Single-Core comparison](#single-core-overall), then use the closest workload below. Geekbench scores are relative performance indicators; higher is better.

Standard4.Ax is +13% versus Standard3 and +6% versus Optimized3 overall. Some individual workloads favor Optimized3. Comparisons involving Standard4.Ax also cross regions, so these are observed deployment differences rather than an isolated processor-generation effect.

<a id="single-core-1"></a>

### 3.1 Compression, navigation and web

- File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Relative score; higher is better.
- Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Relative score; higher is better.
- HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Relative score; higher is better.
- PDF Viewer exercises document rendering and processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Compression, navigation and web](charts/single-core-1.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| File Compression (Score) | 1,456 | 1,580 | **1,582** |
| Navigation (Score) | 1,576 | **1,693** | 1,562 |
| HTML5 Browser (Score) | 1,391 | 1,508 | **1,614** |
| PDF Viewer (Score) | 1,581 | 1,707 | **1,709** |

</details>

**What the results show.** Standard4.Ax leads the displayed HTML5 Browser score, but Optimized3 leads Navigation. File Compression and PDF Viewer aggregates for Optimized3 and Standard4.Ax are close. Treat this as a mixed workload profile rather than a universal ordering.

<a id="single-core-2"></a>

### 3.2 Libraries, compilation and data

- Photo Library exercises photo-library processing. Single-thread execution. Relative score; higher is better.
- Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Relative score; higher is better.
- Text Processing exercises document/text transformations. Single-thread execution. Relative score; higher is better.
- Asset Compression exercises compression of application assets. Single-thread execution. Relative score; higher is better.

![Single-Core / Libraries, compilation and data](charts/single-core-2.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Photo Library (Score) | 1,359 | 1,482 | **1,593** |
| Clang (Score) | 1,330 | 1,448 | **1,529** |
| Text Processing (Score) | 1,375 | 1,504 | **1,640** |
| Asset Compression (Score) | 1,038 | 1,137 | **1,761** |

</details>

**What the results show.** Relative to Optimized3, Standard4.Ax changes by +6% on Clang and +55% on Asset Compression. Asset compression is a stronger differentiator here than compilation.

<a id="single-core-3"></a>

### 3.3 Imaging and rendering

- HDR exercises high-dynamic-range image processing. Single-thread execution. Relative score; higher is better.
- Photo Editor exercises image-editing operations. Single-thread execution. Relative score; higher is better.
- Ray Tracer exercises CPU rendering calculations. Single-thread execution. Relative score; higher is better.
- Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Imaging and rendering](charts/single-core-3.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| HDR (Score) | 1,231 | **1,307** | 1,301 |
| Photo Editor (Score) | 1,546 | 1,592 | **1,830** |
| Ray Tracer (Score) | 1,407 | **1,508** | 1,455 |
| Structure from Motion (Score) | 1,691 | **1,758** | 1,728 |

</details>

**What the results show.** Standard4.Ax leads Photo Editor, while Optimized3 leads HDR, Ray Tracer and Structure from Motion in this sample. An imaging workload should select the closest measured operation rather than inherit the overall ranking.

<a id="single-core-4"></a>

### 3.4 Physics and media

- Game Physics exercises a physics-simulation workload. Single-thread execution. Relative score; higher is better.
- Video Encoder exercises CPU video encoding. Single-thread execution. Relative score; higher is better.
- Audio Encoder exercises CPU audio encoding. Single-thread execution. Relative score; higher is better.
- Video Player exercises video playback/processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Physics and media](charts/single-core-4.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Game Physics (Score) | 1,261 | 1,345 | **1,441** |
| Video Encoder (Score) | 1,346 | 1,427 | **1,591** |
| Audio Encoder (Score) | 1,268 | **1,330** | 1,299 |
| Video Player (Score) | 1,526 | 1,608 | **1,663** |

</details>

**What the results show.** Standard4.Ax leads Game Physics, Video Encoder and Video Player here; Optimized3 has the highest Audio Encoder aggregate. A media pipeline can therefore contain stages with different preferred candidates.

### 3.5 Independent CPU Check — sysbench, One Worker

This test searches for prime numbers using one worker. Higher events/s is better; lower p95 is better. The p95 values below are expressed in microseconds and describe benchmark events, not application or network latency.

![sysbench — one-worker throughput and event latency](charts/sysbench-1t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| CPU throughput - 1 thread (events/s) | 1,075 | **1,175** | 1,115 |
| CPU p95 latency - 1 thread (us) | 940 | **860** | 920 |

</details>

**What the results show.** Optimized3 has the highest prime-search throughput and lowest p95. Standard4.Ax throughput is -5% versus Optimized3, despite its higher overall Geekbench score. The result concerns this synthetic integer workload, not all single-thread code.

<a id="multi-core-analysis"></a>

## 4. Multi-Core Performance Analysis

Use the [overall Multi-Core comparison](#multi-core-overall) as an overview of the measured parallel workloads. Higher scores are better. This fixed-size comparison does not establish how an application scales as more OCPU are added.

Standard4.Ax is +26% versus Standard3 and +16% versus Optimized3 overall. This lead coexists with lower sysbench throughput and STREAM Triad than Optimized3; tool choice changes the conclusion.

<a id="multi-core-1"></a>

### 4.1 Compression, libraries and compilation

- File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Relative score; higher is better.
- Photo Library exercises photo-library processing. Parallel execution. Relative score; higher is better.
- Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Relative score; higher is better.
- Text Processing exercises document/text transformations. Parallel execution. Relative score; higher is better.

![Multi-Core / Compression, libraries and compilation](charts/multi-core-1.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| File Compression (Score) | 5,383 | 5,802 | **5,818** |
| Photo Library (Score) | 6,264 | 6,847 | **7,583** |
| Clang (Score) | 6,494 | 7,020 | **7,852** |
| Text Processing (Score) | 4,969 | 5,407 | **7,408** |

</details>

**What the results show.** Standard4.Ax exceeds Optimized3 by +12% on Clang and +37% on Text Processing. Its File Compression score is much closer to Optimized3; the improvements are not uniform.

<a id="multi-core-2"></a>

### 4.2 Assets, imaging and rendering

- Asset Compression exercises compression of application assets. Parallel execution. Relative score; higher is better.
- HDR exercises high-dynamic-range image processing. Parallel execution. Relative score; higher is better.
- Photo Editor exercises image-editing operations. Parallel execution. Relative score; higher is better.
- Ray Tracer exercises CPU rendering calculations. Parallel execution. Relative score; higher is better.

![Multi-Core / Assets, imaging and rendering](charts/multi-core-2.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Asset Compression (Score) | 5,278 | 5,784 | **8,812** |
| HDR (Score) | 4,092 | 4,392 | **4,543** |
| Photo Editor (Score) | 6,705 | 6,949 | **7,795** |
| Ray Tracer (Score) | 7,782 | 8,439 | **9,224** |

</details>

**What the results show.** The Standard4.Ax versus Optimized3 differences include +52% for Asset Compression and +9% for Ray Tracer. It leads all eight measured parallel Geekbench subtest aggregates, within the cross-region comparison limit.

### 4.3 Independent CPU Check — sysbench, Eight Workers

The same prime-search workload runs with eight workers. Higher events/s is better; lower event p95, displayed in microseconds, is better. This synthetic throughput/latency check complements Geekbench rather than reproducing its workload mix.

![sysbench — eight-worker throughput and event latency](charts/sysbench-8t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| CPU throughput - 8 threads (events/s) | 4,480 | **4,893** | 4,525 |
| CPU p95 latency - 8 threads (us) | 1,790 | **1,640** | 1,820 |

</details>

**What the results show.** Optimized3 retains the prime-search lead at eight workers. Standard4.Ax is -8% versus Optimized3 in throughput, and its recorded p95 is higher. Neither the Geekbench lead nor the newer platform name predicts every CPU result.

<a id="memory-analysis"></a>

## 5. Memory Performance and Platform Context

STREAM measures streaming-array throughput in MB/s. Copy moves data; Scale adds scalar multiplication; Add sums two arrays; Triad combines addition and scalar multiplication. These kernels exercise different read/write and arithmetic patterns. Higher throughput is better; the test does not measure memory-access latency, database cache hit rates, storage or network I/O.

### 5.1 One-Thread Memory Throughput

- STREAM Copy (c = a) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Scale (b = scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Add (c = a + b) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Triad (a = b + scalar × c) measures memory-array throughput with 1 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![STREAM / 1 thread](charts/stream-1t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Copy - 1 thread (MB/s) | **28,535** | 27,927 | 26,173 |
| Scale - 1 thread (MB/s) | 15,034 | 15,030 | **17,956** |
| Add - 1 thread (MB/s) | 16,111 | 16,104 | **17,537** |
| Triad - 1 thread (MB/s) | 16,178 | 16,170 | **17,007** |

</details>

**What the results show.** Standard4.Ax is +5% versus Optimized3 on one-thread Triad, while the two older shapes have close Triad aggregates. Inspect all four kernels: each performs a different mix of reads, writes and arithmetic.

### 5.2 Eight-Thread Memory Throughput

- STREAM Copy (c = a) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Scale (b = scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Add (c = a + b) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Triad (a = b + scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![STREAM / 8 threads](charts/stream-8t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | Std3 | Opt3 | Std4.Ax |
| :--- | ---: | ---: | ---: |
| Copy - 8 threads (MB/s) | 94,127 | **95,024** | 88,675 |
| Scale - 8 threads (MB/s) | 55,347 | 54,782 | **56,730** |
| Add - 8 threads (MB/s) | 61,743 | **62,131** | 57,118 |
| Triad - 8 threads (MB/s) | 62,062 | **62,241** | 56,838 |

</details>

**What the results show.** At eight threads, Standard4.Ax is -9% versus Optimized3 on Triad. Standard3 and Optimized3 are close on this metric. The one-thread Standard4.Ax lead therefore does not extend to eight-thread Triad.

### 5.3 What the Platform Context Does — and Does Not — Explain

The memory results do not give Standard4.Ax an across-the-board lead. They describe bandwidth exposed to these VMs, with Standard4.Ax measured in another region; they do not isolate memory technology or predict a larger VM allocation.

A hardware characteristic can suggest a hypothesis, but it does not identify the cause of an observed difference in this experiment. Use these results to select a matching application test; do not treat a STREAM percentage as an application speedup.

<a id="workload-guidance"></a>

## 6. Workload Recommendations and Migration Guidance

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

### 6.1 Shortlist by Workload

The candidates below follow the measured scenarios. They are starting points for validation on your own application, not universal winners.

| Workload need | Candidates to investigate | Evidence and limits |
| :--- | :--- | :--- |
| Broad CPU and parallel data processing | Std4.Ax | Highest overall scores and all measured parallel Geekbench subtest aggregates; cross-region comparison. |
| Compilation and asset compression | Std4.Ax | Leads these Geekbench cases; the gain differs considerably between workloads. |
| Navigation or single-thread ray tracing | Opt3 | Higher scores for these specific single-thread cases than Std4.Ax. |
| Prime-heavy integer work | Opt3 | Highest measured sysbench throughput and lowest p95 at both thread counts. |
| Eight-thread streaming-array work | Opt3 / Std3 as references | Their Triad aggregates are close and above Std4.Ax; inspect the matching kernel. |
| Network or storage acceleration | Not determined | No matching benchmark was included. |

### 6.2 Shape-by-Shape Strengths and Limits

| Shape | Observed strengths | Observed limits | Migration interpretation |
| :--- | :--- | :--- | :--- |
| Std3 | Reference for existing Standard3 deployments; 8-thread Triad is close to Optimized3. | Lower overall CPU scores than Optimized3 and Standard4.Ax in this sample. | Compare Optimized3 for a modest CPU improvement and Standard4.Ax for the measured multi-core/data-processing uplift; inspect cross-region context. |
| Opt3 | Highest prime-search throughput and 8-thread Triad aggregate in this Intel cohort. | Standard4.Ax has higher overall Geekbench scores and several compression/compilation scores. | An Optimized3 to Standard4.Ax move trades measured workload strengths: check prime-search and memory results alongside compilation and compression. |
| Std4.Ax | Highest overall Geekbench scores; strong measured asset-compression and text-processing results. | Prime-search throughput and 8-thread Triad trail Optimized3; this shape was measured in Ashburn. | A candidate for Standard3/Optimized3 CPU workloads matching its strengths. Validate target-region application latency and do not infer a pure shape effect from this cross-region sample. |

### 6.3 Starting from an Existing Shape

The following graphic summarizes forward changes in the six headline metrics. All six are scores or throughput, so positive is favorable. The full guide preserves gains and regressions across all 38 primary comparisons for every retained route. A later generation or Ax variant is not assumed to be faster for every workload.

![Forward comparisons — observed headline changes](charts/migrations/overview.png)

1. Identify the current application bottleneck and inspect the closest Geekbench, sysbench or STREAM result.
2. Open the relevant forward route in [MIGRATION.md](MIGRATION.md#migration-overview), including VM variation and regional context.
3. Check target allocation, image/application compatibility, capacity and operational requirements; confirm the decision with an application-level acceptance test.

The guide compares separately provisioned VMs; it does not measure the act of migrating or predict how many production VMs can be removed. See OCI Compute Shape Migration for shape-change planning and implementation.

### 6.4 Detailed Evidence and Publications

[DETAILS.md](DETAILS.md) retains all available precise metrics, both runs, VM variation and AD/FD placements. [GEEKBENCH.md](GEEKBENCH.md) retains all public result links for this cohort. Additional native diagnostics remain available where collected; unavailable ARM internal runtimes remain unavailable.
