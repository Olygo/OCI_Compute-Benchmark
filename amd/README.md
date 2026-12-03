# OCI Compute Benchmark — December 2026 — AMD

**Structured edition · existing CPU and memory measurements**

**5 shapes · 15 VMs · 8 vCPU / 32 GB per VM · 2 measured runs · no whole-suite warmup.** Measurements: 29 November 2026 (UTC).

[Executive summary](#executive-summary) | [Scope and methodology](#scope-and-methodology) | [Single-Core overall](#single-core-overall) | [Multi-Core overall](#multi-core-overall) | [CPU analysis](#single-core-analysis) | [Memory analysis](#memory-analysis) | [Workload guidance](#workload-guidance) | [Detailed results](DETAILS.md) | [All families](../README.md)

<a id="executive-summary"></a>

## 1. Executive Summary

- **Overall CPU:** E6 and E6.Ax lead this AMD sample. E6 exceeds E5 by +29% Single-Core and +28% Multi-Core.
- **Memory:** E6/E6.Ax lead STREAM Triad at both tested thread counts; E5 does not exceed E4 on every one-thread memory kernel.
- **Standard versus Ax:** the E6.Ax overall-score differences versus E6 are small. This CPU/memory suite does not establish an Acceleron network or storage benefit.

All shapes in this report were measured in Frankfurt (eu-frankfurt-1). The detailed page retains the actual AD/FD placements.

The following overall scores are entry points, not substitutes for the workload breakdown. These findings describe the retained samples at eight vCPU / 32 GB; they do not establish application SLAs or performance at another VM size.

<a id="single-core-overall"></a>

### 1.1 Single-Core Overall Score

Geekbench Single-Core combines its single-thread workload scores. Use it as a broad CPU responsiveness proxy; higher is better.

![Single-Core Overall Score](charts/single-core-overall.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Single-Core Overall Score (Score) | 1,301 | 1,435 | 1,781 | 2,296 | **2,359** |

</details>

<a id="multi-core-overall"></a>

### 1.2 Multi-Core Overall Score

Geekbench Multi-Core combines the parallel workloads across the exposed CPUs. It is a parallel-compute proxy, not a promise of application scaling; higher is better.

![Multi-Core Overall Score](charts/multi-core-overall.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Multi-Core Overall Score (Score) | 5,502 | 6,185 | 8,006 | 10,257 | **10,330** |

</details>

<a id="scope-and-methodology"></a>

## 2. Benchmark Scope and Methodology

This AMD cohort contains 5 shapes and 15 independently provisioned VMs, with two measured suite passes per VM. Measurements were collected on 29 November 2026 (UTC); this edition reorganizes those measurements without adding tests.

**Configuration:** Ubuntu 24.04; Geekbench 7.1.0 with native x86 exports; sysbench 1.0.20; STREAM 5.10. Each VM exposes eight vCPU and 32 GB RAM. The benchmark service was limited to 28 GiB. Three VMs and two runs are the sampling units, not six independent VM observations.

<details>
<summary>Show tested shapes, processors and allocations</summary>

| Shape | Region | Guest-reported processor | OCPU | vCPU | RAM GB |
| :--- | :--- | :--- | ---: | ---: | ---: |
| VM.Standard.E3.Flex | eu-frankfurt-1 | AMD EPYC 7742 64-Core Processor | 4 | 8 | 32 |
| VM.Standard.E4.Flex | eu-frankfurt-1 | AMD EPYC 7J13 64-Core Processor | 4 | 8 | 32 |
| VM.Standard.E5.Flex | eu-frankfurt-1 | AMD EPYC 9J14 96-Core Processor | 4 | 8 | 32 |
| VM.Standard.E6.Flex | eu-frankfurt-1 | AMD EPYC 9J45 128-Core Processor | 4 | 8 | 32 |
| VM.Standard.E6.Ax.Flex | eu-frankfurt-1 | AMD EPYC 9J45 128-Core Processor | 4 | 8 | 32 |

</details>

### 2.1 Measurement and aggregation

- **Geekbench:** 16 Single-Core and eight Multi-Core workload scores, with separate overall scores. The two overall scores summarize different workload sets; their ratio is not a parallel-efficiency measurement.
- **sysbench:** prime search up to 20,000, for 60 seconds with one and eight workers. Throughput is events/s; p95 is synthetic event latency.
- **STREAM:** Copy, Scale, Add and Triad at one and eight threads, using three 1-GiB arrays and 20 internal timings. The first internal timing is excluded by STREAM.
- **Repetitions:** two measured runs, no excluded whole-suite warmup. Passive settling/cooldown and tool-internal timing loops remain part of the retained protocol.
- **Aggregation:** take the median of the two runs for each VM, then the median of the three VM medians. With two runs, the per-VM median equals their arithmetic mean.

### 2.2 Interpretation limits

All shapes in this report were measured in Frankfurt (eu-frankfurt-1). The detailed page retains the actual AD/FD placements.

Three-VM min/max ranges and individual run values are available in [DETAILS.md](DETAILS.md). They are not confidence intervals. Small aggregate differences are not evidence of statistical significance; a matching rounded value does not prove equivalence. Placement diversity does not demonstrate the absence of host contention.

CPU/memory tests do not establish network, storage or Acceleron acceleration benefits. Published client tables use whole numbers; bold marks the best unrounded aggregate, not statistical significance. No measured scenario is replaced with an inferred value.

<a id="single-core-analysis"></a>

## 3. Single-Core Performance Analysis

Start with the [overall Single-Core comparison](#single-core-overall), then use the closest workload below. Geekbench scores are relative performance indicators; higher is better.

E6 records +76% versus E3 and +29% versus E5 on the overall Single-Core score. E6.Ax is +3% versus E6. These are aggregate score differences at this allocation, not measured response-time reductions for an application.

<a id="single-core-1"></a>

### 3.1 Compression, navigation and web

- File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Relative score; higher is better.
- Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Relative score; higher is better.
- HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Relative score; higher is better.
- PDF Viewer exercises document rendering and processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Compression, navigation and web](charts/single-core-1.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| File Compression (Score) | 1,436 | 1,510 | 1,787 | 2,131 | **2,134** |
| Navigation (Score) | 1,545 | 1,562 | 1,859 | 2,210 | **2,378** |
| HTML5 Browser (Score) | 1,179 | 1,368 | 1,792 | 2,280 | **2,327** |
| PDF Viewer (Score) | 1,376 | 1,504 | 1,798 | 2,457 | **2,501** |

</details>

**What the results show.** E6 is above E5 on all four displayed workloads: HTML5 Browser changes by +27% and PDF Viewer by +37%. The browser workload concerns page processing; it does not measure HTTP service capacity.

<a id="single-core-2"></a>

### 3.2 Libraries, compilation and data

- Photo Library exercises photo-library processing. Single-thread execution. Relative score; higher is better.
- Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Relative score; higher is better.
- Text Processing exercises document/text transformations. Single-thread execution. Relative score; higher is better.
- Asset Compression exercises compression of application assets. Single-thread execution. Relative score; higher is better.

![Single-Core / Libraries, compilation and data](charts/single-core-2.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Photo Library (Score) | 1,175 | 1,304 | 1,814 | 2,292 | **2,330** |
| Clang (Score) | 1,182 | 1,186 | 1,660 | 1,966 | **1,981** |
| Text Processing (Score) | 1,119 | 1,295 | 1,666 | 2,261 | **2,287** |
| Asset Compression (Score) | 1,264 | 1,432 | 1,755 | 2,181 | **2,185** |

</details>

**What the results show.** The E5-to-E6 differences are +18% for Clang and +36% for Text Processing. Build and document-processing workloads should use these specific results rather than the overall score alone.

<a id="single-core-3"></a>

### 3.3 Imaging and rendering

- HDR exercises high-dynamic-range image processing. Single-thread execution. Relative score; higher is better.
- Photo Editor exercises image-editing operations. Single-thread execution. Relative score; higher is better.
- Ray Tracer exercises CPU rendering calculations. Single-thread execution. Relative score; higher is better.
- Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Imaging and rendering](charts/single-core-3.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| HDR (Score) | 1,061 | 1,435 | 1,795 | 2,232 | **2,273** |
| Photo Editor (Score) | 1,386 | 1,584 | 2,085 | 3,220 | **3,313** |
| Ray Tracer (Score) | 1,375 | 1,467 | 1,698 | 2,072 | **2,094** |
| Structure from Motion (Score) | 1,506 | 1,570 | 1,857 | 2,666 | **2,745** |

</details>

**What the results show.** E6 exceeds E5 by +54% on Photo Editor and +22% on Ray Tracer. The different gains show why a single CPU uplift should not be applied to every imaging pipeline.

<a id="single-core-4"></a>

### 3.4 Physics and media

- Game Physics exercises a physics-simulation workload. Single-thread execution. Relative score; higher is better.
- Video Encoder exercises CPU video encoding. Single-thread execution. Relative score; higher is better.
- Audio Encoder exercises CPU audio encoding. Single-thread execution. Relative score; higher is better.
- Video Player exercises video playback/processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Physics and media](charts/single-core-4.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Game Physics (Score) | 1,314 | 1,341 | 1,690 | **2,099** | 2,093 |
| Video Encoder (Score) | 1,228 | 1,406 | 1,715 | 2,308 | **2,371** |
| Audio Encoder (Score) | 1,325 | 1,482 | 1,739 | 2,100 | **2,107** |
| Video Player (Score) | 1,424 | 1,589 | 1,825 | 2,810 | **2,899** |

</details>

**What the results show.** Video Encoder changes by +35% from E5 to E6. E6.Ax is ahead on several media scores, while E6 is slightly ahead on Game Physics; the Ax variant does not lead every subtest.

### 3.5 Independent CPU Check — sysbench, One Worker

This test searches for prime numbers using one worker. Higher events/s is better; lower p95 is better. The p95 values below are expressed in microseconds and describe benchmark events, not application or network latency.

![sysbench — one-worker throughput and event latency](charts/sysbench-1t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| CPU throughput - 1 thread (events/s) | 634 | 1,438 | 1,633 | 1,923 | **1,927** |
| CPU p95 latency - 1 thread (us) | 1,580 | 700 | 620 | **530** | **530** |

</details>

**What the results show.** The prime-search throughput change from E5 to E6 is +18%, smaller than their overall Geekbench difference. E6/E6.Ax have the lowest recorded p95 values here. Agreement in ranking does not make the tools interchangeable.

<a id="multi-core-analysis"></a>

## 4. Multi-Core Performance Analysis

Use the [overall Multi-Core comparison](#multi-core-overall) as an overview of the measured parallel workloads. Higher scores are better. This fixed-size comparison does not establish how an application scales as more OCPU are added.

E6 records +86% versus E3 and +28% versus E5 on the overall Multi-Core score. E6.Ax is +1% versus E6. The smaller Standard/Ax difference should be read alongside VM/run variation rather than treated as proven equivalence or superiority.

<a id="multi-core-1"></a>

### 4.1 Compression, libraries and compilation

- File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Relative score; higher is better.
- Photo Library exercises photo-library processing. Parallel execution. Relative score; higher is better.
- Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Relative score; higher is better.
- Text Processing exercises document/text transformations. Parallel execution. Relative score; higher is better.

![Multi-Core / Compression, libraries and compilation](charts/multi-core-1.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| File Compression (Score) | 5,436 | 6,007 | 7,030 | 8,540 | **8,724** |
| Photo Library (Score) | 5,816 | 6,145 | 8,831 | 11,600 | **11,632** |
| Clang (Score) | 5,851 | 6,145 | 8,616 | 10,832 | **10,995** |
| Text Processing (Score) | 4,824 | 5,393 | 7,667 | 9,757 | **9,900** |

</details>

**What the results show.** Clang and Text Processing change by +26% and +27% from E5 to E6. These parallel compilation/data-processing results support a more specific comparison than an overall CPU ranking.

<a id="multi-core-2"></a>

### 4.2 Assets, imaging and rendering

- Asset Compression exercises compression of application assets. Parallel execution. Relative score; higher is better.
- HDR exercises high-dynamic-range image processing. Parallel execution. Relative score; higher is better.
- Photo Editor exercises image-editing operations. Parallel execution. Relative score; higher is better.
- Ray Tracer exercises CPU rendering calculations. Parallel execution. Relative score; higher is better.

![Multi-Core / Assets, imaging and rendering](charts/multi-core-2.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Asset Compression (Score) | 6,323 | 7,153 | 8,927 | 11,495 | **11,544** |
| HDR (Score) | 3,652 | 4,805 | 5,864 | 7,677 | **7,717** |
| Photo Editor (Score) | 5,424 | 6,094 | 7,528 | 9,510 | **9,655** |
| Ray Tracer (Score) | 7,542 | 8,303 | 10,617 | 13,186 | **13,391** |

</details>

**What the results show.** From E5 to E6, Ray Tracer changes by +24% and HDR by +31%. E6.Ax is slightly above E6 on all eight measured Multi-Core subtest aggregates, with workload-dependent differences.

### 4.3 Independent CPU Check — sysbench, Eight Workers

The same prime-search workload runs with eight workers. Higher events/s is better; lower event p95, displayed in microseconds, is better. This synthetic throughput/latency check complements Geekbench rather than reproducing its workload mix.

![sysbench — eight-worker throughput and event latency](charts/sysbench-8t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| CPU throughput - 8 threads (events/s) | 2,635 | 6,298 | 7,192 | 8,090 | **8,131** |
| CPU p95 latency - 8 threads (us) | 3,070 | 1,270 | 1,120 | **990** | **990** |

</details>

**What the results show.** At eight workers, E6 is +12% versus E5, while E6.Ax is +1% versus E6 after whole-percent rounding. The chart and detailed page retain the underlying nonzero differences.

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

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Copy - 1 thread (MB/s) | 34,131 | 36,749 | 35,104 | 47,547 | **51,934** |
| Scale - 1 thread (MB/s) | 17,041 | 22,733 | 21,898 | 44,192 | **47,007** |
| Add - 1 thread (MB/s) | 17,126 | 24,371 | 21,809 | 45,931 | **48,798** |
| Triad - 1 thread (MB/s) | 16,099 | 19,973 | 18,343 | 44,734 | **48,646** |

</details>

**What the results show.** E5 is -8% versus E4 on one-thread Triad, despite its higher overall CPU score. E6 is +144% versus E5, while E6.Ax is +9% versus E6. The memory ranking must be assessed separately from CPU scores.

### 5.2 Eight-Thread Memory Throughput

- STREAM Copy (c = a) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Scale (b = scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Add (c = a + b) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Triad (a = b + scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![STREAM / 8 threads](charts/stream-8t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | E3 | E4 | E5 | E6 | E6.Ax |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Copy - 8 threads (MB/s) | 43,401 | 44,721 | 53,263 | 59,517 | **60,419** |
| Scale - 8 threads (MB/s) | 31,129 | 35,286 | 42,252 | 50,071 | **52,068** |
| Add - 8 threads (MB/s) | 33,012 | 36,913 | 42,218 | 52,386 | **52,729** |
| Triad - 8 threads (MB/s) | 32,971 | 36,898 | 41,877 | 52,229 | **52,472** |

</details>

**What the results show.** The eight-thread Triad difference from E5 to E6 is +25%. E6.Ax is close to E6 here: their difference rounds to +0%, even though the one-thread Triad gap is larger. Results at one thread do not predict proportional gains at eight threads.

### 5.3 What the Platform Context Does — and Does Not — Explain

E6/E6.Ax have the highest observed STREAM aggregates, but E5 versus E4 illustrates that generation order alone is insufficient. Guest processor identity supplies platform context; this campaign does not isolate a DDR-generation, memory-clock, cache or NUMA contribution.

A hardware characteristic can suggest a hypothesis, but it does not identify the cause of an observed difference in this experiment. Use these results to select a matching application test; do not treat a STREAM percentage as an application speedup.

<a id="workload-guidance"></a>

## 6. Workload Recommendations and Migration Guidance

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

### 6.1 Shortlist by Workload

The candidates below follow the measured scenarios. They are starting points for validation on your own application, not universal winners.

| Workload need | Candidates to investigate | Evidence and limits |
| :--- | :--- | :--- |
| Broad single-thread CPU work | E6 / E6.Ax | Highest overall Single-Core scores; match the relevant subtest and inspect VM variation. |
| Parallel compilation and text processing | E6 / E6.Ax | Clang and Text Processing lead this sample; full build times were not measured. |
| CPU image processing and rendering | E6 / E6.Ax | Strong measured image/render scores, with operation-dependent differences. |
| Prime-heavy integer work | E6 / E6.Ax | Highest measured sysbench throughput; not an application transaction benchmark. |
| Streaming-array workloads | E6 / E6.Ax | Highest Triad aggregates at both thread counts; check kernel-specific behavior. |
| Network or storage acceleration | Not determined | This campaign does not measure an Acceleron advantage. |

### 6.2 Shape-by-Shape Strengths and Limits

| Shape | Observed strengths | Observed limits | Migration interpretation |
| :--- | :--- | :--- | :--- |
| E3 | Legacy reference for existing E3 installations. | Lowest overall CPU and 8-thread Triad results in this AMD sample. | For CPU-bound services or build workers, compare E5/E6/E6.Ax against your E3 baseline; do not convert benchmark ratios directly into application savings. |
| E4 | Higher overall CPU and prime-search throughput than E3; 1-thread Triad exceeds E5 in this sample. | Overall CPU and 8-thread memory throughput trail E5/E6/E6.Ax. | E4 to E5 improves the overall CPU scores, but inspect the specific STREAM kernels; E6 offers a larger observed CPU and single-thread bandwidth change. |
| E5 | Higher overall CPU scores and 8-thread Triad than E3/E4. | Its 1-thread Triad is below E4 here, and overall CPU scores trail E6/E6.Ax. | E5 to E6/E6.Ax is a candidate for CPU-heavy workloads; use Clang, rendering or the matching subtest to estimate the direction of change. |
| E6 | High single-thread and parallel CPU scores, with higher Triad bandwidth than E3/E4/E5. | E6.Ax has slightly higher overall aggregates; individual workload differences vary. | For an existing E6 application, the small overall CPU gap alone is insufficient to justify an E6.Ax migration. |
| E6.Ax | Highest observed overall CPU scores and Triad aggregates in this AMD cohort. | Most overall CPU differences versus E6 are small; no network/storage advantage is measured by this suite. | Treat E6.Ax as a CPU/memory candidate on the evidence below. Acceleron-specific claims require a separate suitable study. |

### 6.3 Starting from an Existing Shape

The following graphic summarizes forward changes in the six headline metrics. All six are scores or throughput, so positive is favorable. The full guide preserves gains and regressions across all 38 primary comparisons for every retained route. A later generation or Ax variant is not assumed to be faster for every workload.

![Forward comparisons — observed headline changes](charts/migrations/overview.png)

1. Identify the current application bottleneck and inspect the closest Geekbench, sysbench or STREAM result.
2. Open the relevant forward route in [MIGRATION.md](MIGRATION.md#migration-overview), including VM variation and regional context.
3. Check target allocation, image/application compatibility, capacity and operational requirements; confirm the decision with an application-level acceptance test.

The guide compares separately provisioned VMs; it does not measure the act of migrating or predict how many production VMs can be removed. See OCI Compute Shape Migration for shape-change planning and implementation.

### 6.4 Detailed Evidence and Publications

[DETAILS.md](DETAILS.md) retains all available precise metrics, both runs, VM variation and AD/FD placements. [GEEKBENCH.md](GEEKBENCH.md) retains all public result links for this cohort. Additional native diagnostics remain available where collected; unavailable ARM internal runtimes remain unavailable.
