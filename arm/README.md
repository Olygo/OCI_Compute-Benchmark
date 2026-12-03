# OCI Compute Benchmark — December 2026 — ARM

**Structured edition · existing CPU and memory measurements**

**4 shapes · 12 VMs · 8 vCPU / 32 GB per VM · 2 measured runs · no whole-suite warmup.** Measurements: 29 November 2026 (UTC).

[Executive summary](#executive-summary) | [Scope and methodology](#scope-and-methodology) | [Single-Core overall](#single-core-overall) | [Multi-Core overall](#multi-core-overall) | [CPU analysis](#single-core-analysis) | [Memory analysis](#memory-analysis) | [Workload guidance](#workload-guidance) | [Detailed results](DETAILS.md) | [All families](../README.md)

<a id="executive-summary"></a>

## 1. Executive Summary

- **Overall CPU and compilation:** A4/A4.Ax lead the overall Geekbench scores and Clang workloads.
- **Prime search and memory:** A1 leads sysbench throughput and STREAM in this sample. A2 is below A1 in the overall scores; a newer shape name does not guarantee a better result.
- **Important context:** A1 uses eight OCPU; the other ARM shapes use four for the same eight vCPU. A4 was measured in Ashburn, while the other shapes were measured in Frankfurt. A1 cache sizing could not be independently verified for STREAM.

**Regional limitation:** A4 was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

The following overall scores are entry points, not substitutes for the workload breakdown. These findings describe the retained samples at eight vCPU / 32 GB; they do not establish application SLAs or performance at another VM size.

<a id="single-core-overall"></a>

### 1.1 Single-Core Overall Score

Geekbench Single-Core combines its single-thread workload scores. Use it as a broad CPU responsiveness proxy; higher is better.

![Single-Core Overall Score](charts/single-core-overall.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Single-Core Overall Score (Score) | 1,007 | 810 | 1,081 | **1,095** |

</details>

<a id="multi-core-overall"></a>

### 1.2 Multi-Core Overall Score

Geekbench Multi-Core combines the parallel workloads across the exposed CPUs. It is a parallel-compute proxy, not a promise of application scaling; higher is better.

![Multi-Core Overall Score](charts/multi-core-overall.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Multi-Core Overall Score (Score) | 6,690 | 5,267 | 7,112 | **7,162** |

</details>

<a id="scope-and-methodology"></a>

## 2. Benchmark Scope and Methodology

This ARM cohort contains 4 shapes and 12 independently provisioned VMs, with two measured suite passes per VM. Measurements were collected on 29 November 2026 (UTC); this edition reorganizes those measurements without adding tests.

**Configuration:** Ubuntu 24.04; Geekbench 7.1.0 ARM Preview with verified Browser imports; sysbench 1.0.20; STREAM 5.10. Each VM exposes eight vCPU and 32 GB RAM. The benchmark service was limited to 28 GiB. Three VMs and two runs are the sampling units, not six independent VM observations.

<details>
<summary>Show tested shapes, processors and allocations</summary>

| Shape | Region | Guest-reported processor | OCPU | vCPU | RAM GB |
| :--- | :--- | :--- | ---: | ---: | ---: |
| VM.Standard.A1.Flex | eu-frankfurt-1 | Neoverse-N1 | 8 | 8 | 32 |
| VM.Standard.A2.Flex | eu-frankfurt-1 | Ampere-1 | 4 | 8 | 32 |
| VM.Standard.A4.Flex | us-ashburn-1 | Ampere-1a | 4 | 8 | 32 |
| VM.Standard.A4.Ax.Flex | eu-frankfurt-1 | Ampere-1a | 4 | 8 | 32 |

</details>

### 2.1 Measurement and aggregation

- **Geekbench:** 16 Single-Core and eight Multi-Core workload scores, with separate overall scores. The two overall scores summarize different workload sets; their ratio is not a parallel-efficiency measurement.
- **sysbench:** prime search up to 20,000, for 60 seconds with one and eight workers. Throughput is events/s; p95 is synthetic event latency.
- **STREAM:** Copy, Scale, Add and Triad at one and eight threads, using three 1-GiB arrays and 20 internal timings. The first internal timing is excluded by STREAM.
- **Repetitions:** two measured runs, no excluded whole-suite warmup. Passive settling/cooldown and tool-internal timing loops remain part of the retained protocol.
- **Aggregation:** take the median of the two runs for each VM, then the median of the three VM medians. With two runs, the per-VM median equals their arithmetic mean.

### 2.2 Interpretation limits

**Regional limitation:** A4 was measured in Ashburn (us-ashburn-1); the other shapes were measured in Frankfurt (eu-frankfurt-1). Comparisons involving Ashburn combine shape and region differences; this experiment cannot isolate their effects.

Three-VM min/max ranges and individual run values are available in [DETAILS.md](DETAILS.md). They are not confidence intervals. Small aggregate differences are not evidence of statistical significance; a matching rounded value does not prove equivalence. Placement diversity does not demonstrate the absence of host contention.

A1 uses eight OCPU while A2/A4/A4.Ax use four OCPU for eight vCPU. A1 cache capacity was unavailable, so the intended STREAM working-set-to-cache condition remains unverified. Browser imports retain workload scores and rounded rates, but do not expose the native internal runtimes. CPU/memory tests do not establish network, storage or Acceleron acceleration benefits. Published client tables use whole numbers; bold marks the best unrounded aggregate, not statistical significance. No measured scenario is replaced with an inferred value.

<a id="single-core-analysis"></a>

## 3. Single-Core Performance Analysis

Start with the [overall Single-Core comparison](#single-core-overall), then use the closest workload below. Geekbench scores are relative performance indicators; higher is better.

A4.Ax is +9% versus A1 on the overall Single-Core score, while A2 is -20% versus A1. A4 and A4.Ax are close overall, but A1 retains several workload leads. Geekbench ARM Preview results came from verified Browser imports.

<a id="single-core-1"></a>

### 3.1 Compression, navigation and web

- File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Single-thread execution. Relative score; higher is better.
- Navigation exercises route calculation; it is a proxy for this type of search and computation. Single-thread execution. Relative score; higher is better.
- HTML5 Browser exercises browser-style page processing; it is not a web-server request benchmark. Single-thread execution. Relative score; higher is better.
- PDF Viewer exercises document rendering and processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Compression, navigation and web](charts/single-core-1.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| File Compression (Score) | 1,241 | 1,096 | 1,499 | **1,510** |
| Navigation (Score) | **1,317** | 700 | 1,138 | 1,199 |
| HTML5 Browser (Score) | 1,055 | 1,089 | 1,399 | **1,419** |
| PDF Viewer (Score) | 1,264 | 1,065 | 1,435 | **1,449** |

</details>

**What the results show.** A4/A4.Ax lead File Compression, HTML5 Browser and PDF Viewer, while A1 leads Navigation. A2 has a higher HTML5 Browser aggregate than A1 despite its lower overall score. The workload breakdown changes the apparent generation ranking.

<a id="single-core-2"></a>

### 3.2 Libraries, compilation and data

- Photo Library exercises photo-library processing. Single-thread execution. Relative score; higher is better.
- Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Single-thread execution. Relative score; higher is better.
- Text Processing exercises document/text transformations. Single-thread execution. Relative score; higher is better.
- Asset Compression exercises compression of application assets. Single-thread execution. Relative score; higher is better.

![Single-Core / Libraries, compilation and data](charts/single-core-2.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Photo Library (Score) | 983 | 816 | 1,121 | **1,128** |
| Clang (Score) | 1,052 | 1,189 | 1,561 | **1,585** |
| Text Processing (Score) | 986 | 1,030 | 1,319 | **1,324** |
| Asset Compression (Score) | 1,080 | 896 | **1,108** | 1,105 |

</details>

**What the results show.** A2 exceeds A1 by +13% on Clang despite its lower overall score. A4.Ax is +51% versus A1 on Clang. Compilation is a stronger case for the newer candidates than the overall score alone suggests.

<a id="single-core-3"></a>

### 3.3 Imaging and rendering

- HDR exercises high-dynamic-range image processing. Single-thread execution. Relative score; higher is better.
- Photo Editor exercises image-editing operations. Single-thread execution. Relative score; higher is better.
- Ray Tracer exercises CPU rendering calculations. Single-thread execution. Relative score; higher is better.
- Structure from Motion exercises image-based reconstruction calculations. Single-thread execution. Relative score; higher is better.

![Single-Core / Imaging and rendering](charts/single-core-3.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| HDR (Score) | **912** | 552 | 736 | 751 |
| Photo Editor (Score) | 608 | 471 | 620 | **632** |
| Ray Tracer (Score) | **1,055** | 762 | 1,014 | 1,043 |
| Structure from Motion (Score) | 1,057 | 861 | 1,110 | **1,137** |

</details>

**What the results show.** A1 leads HDR and Ray Tracer in these single-thread samples. A4/A4.Ax lead Photo Editor and Structure from Motion. There is no single best ARM shape across all imaging and rendering operations in this cohort.

<a id="single-core-4"></a>

### 3.4 Physics and media

- Game Physics exercises a physics-simulation workload. Single-thread execution. Relative score; higher is better.
- Video Encoder exercises CPU video encoding. Single-thread execution. Relative score; higher is better.
- Audio Encoder exercises CPU audio encoding. Single-thread execution. Relative score; higher is better.
- Video Player exercises video playback/processing. Single-thread execution. Relative score; higher is better.

![Single-Core / Physics and media](charts/single-core-4.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Game Physics (Score) | **1,026** | 603 | 777 | 794 |
| Video Encoder (Score) | 870 | 890 | 1,216 | **1,241** |
| Audio Encoder (Score) | **1,111** | 696 | 852 | 853 |
| Video Player (Score) | 759 | 688 | 905 | **921** |

</details>

**What the results show.** A1 leads Game Physics and Audio Encoder, whereas A4/A4.Ax lead Video Encoder and Video Player. Keep this split visible when the application contains a mixture of simulation, audio and video work.

### 3.5 Independent CPU Check — sysbench, One Worker

This test searches for prime numbers using one worker. Higher events/s is better; lower p95 is better. The p95 values below are expressed in microseconds and describe benchmark events, not application or network latency.

![sysbench — one-worker throughput and event latency](charts/sysbench-1t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| CPU throughput - 1 thread (events/s) | **1,282** | 294 | 353 | 353 |
| CPU p95 latency - 1 thread (us) | **800** | 3,430 | 2,860 | 2,835 |

</details>

**What the results show.** A1 has the highest prime-search throughput. A4.Ax is -72% versus A1 for this metric, and A4/A4.Ax have very similar throughput. This large difference is specific to the measured integer workload and software environment; it is not a universal CPU ranking.

<a id="multi-core-analysis"></a>

## 4. Multi-Core Performance Analysis

Use the [overall Multi-Core comparison](#multi-core-overall) as an overview of the measured parallel workloads. Higher scores are better. This fixed-size comparison does not establish how an application scales as more OCPU are added.

A4.Ax is +7% versus A1 and +36% versus A2 overall. These moderate or large aggregate differences coexist with A1 leads in selected subtests. A4/A4.Ax comparisons also cross regions.

<a id="multi-core-1"></a>

### 4.1 Compression, libraries and compilation

- File Compression exercises archive compression and decompression; use it as an archive-processing proxy. Parallel execution. Relative score; higher is better.
- Photo Library exercises photo-library processing. Parallel execution. Relative score; higher is better.
- Clang exercises C/C++ compilation; it is a useful starting point for build-worker comparisons. Parallel execution. Relative score; higher is better.
- Text Processing exercises document/text transformations. Parallel execution. Relative score; higher is better.

![Multi-Core / Compression, libraries and compilation](charts/multi-core-1.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| File Compression (Score) | 6,174 | 4,071 | 6,135 | **6,268** |
| Photo Library (Score) | 6,567 | 5,564 | 7,377 | **7,560** |
| Clang (Score) | 7,587 | 8,268 | 11,251 | **11,302** |
| Text Processing (Score) | 6,678 | 6,720 | 8,666 | **8,880** |

</details>

**What the results show.** A4.Ax exceeds A1 by +49% on parallel Clang and +33% on Text Processing. File Compression is much closer between these two shapes, so a compilation gain should not be applied to an archive pipeline.

<a id="multi-core-2"></a>

### 4.2 Assets, imaging and rendering

- Asset Compression exercises compression of application assets. Parallel execution. Relative score; higher is better.
- HDR exercises high-dynamic-range image processing. Parallel execution. Relative score; higher is better.
- Photo Editor exercises image-editing operations. Parallel execution. Relative score; higher is better.
- Ray Tracer exercises CPU rendering calculations. Parallel execution. Relative score; higher is better.

![Multi-Core / Assets, imaging and rendering](charts/multi-core-2.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Asset Compression (Score) | 8,451 | 6,958 | 8,638 | **8,651** |
| HDR (Score) | **5,604** | 3,435 | 4,345 | 4,368 |
| Photo Editor (Score) | 4,716 | 3,768 | 4,738 | **4,786** |
| Ray Tracer (Score) | **8,636** | 5,533 | 8,086 | 8,195 |

</details>

**What the results show.** A1 retains the highest HDR and Ray Tracer aggregates. A4/A4.Ax lead Asset Compression and Photo Editor, with workload-dependent gaps. The overall Multi-Core score conceals these contrasting strengths.

### 4.3 Independent CPU Check — sysbench, Eight Workers

The same prime-search workload runs with eight workers. Higher events/s is better; lower event p95, displayed in microseconds, is better. This synthetic throughput/latency check complements Geekbench rather than reproducing its workload mix.

![sysbench — eight-worker throughput and event latency](charts/sysbench-8t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| CPU throughput - 8 threads (events/s) | **10,212** | 2,334 | 2,817 | 2,817 |
| CPU p95 latency - 8 threads (us) | **800** | 3,430 | 2,810 | 2,810 |

</details>

**What the results show.** The A1 lead persists at eight workers: A4.Ax is -72% versus A1 on throughput. A4 and A4.Ax are again close. All expose eight vCPU, but A1 uses eight OCPU while the other shapes use four; this is not an equal-OCPU comparison.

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

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Copy - 1 thread (MB/s) | **23,828** | 8,060 | 10,630 | 10,820 |
| Scale - 1 thread (MB/s) | **22,644** | 8,292 | 10,184 | 10,299 |
| Add - 1 thread (MB/s) | **21,751** | 8,490 | 10,985 | 11,176 |
| Triad - 1 thread (MB/s) | **22,532** | 7,919 | 10,135 | 10,310 |

</details>

**What the results show.** A1 has the highest aggregates for all four one-thread STREAM kernels. A4.Ax Triad is -54% versus A1. A1 cache capacity was unavailable, so the intended working-set-to-last-level-cache condition could not be independently verified.

### 5.2 Eight-Thread Memory Throughput

- STREAM Copy (c = a) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Scale (b = scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Add (c = a + b) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.
- STREAM Triad (a = b + scalar × c) measures memory-array throughput with 8 worker(s), using three 1-GiB arrays. Higher MB/s is better; this does not measure storage or network I/O.

![STREAM / 8 threads](charts/stream-8t.png)

<details>
<summary>Show numerical values</summary>

| Scenario / unit | A1 | A2 | A4 | A4.Ax |
| :--- | ---: | ---: | ---: | ---: |
| Copy - 8 threads (MB/s) | **109,314** | 53,894 | 78,266 | 78,496 |
| Scale - 8 threads (MB/s) | **107,465** | 57,964 | 75,390 | 75,934 |
| Add - 8 threads (MB/s) | **109,865** | 60,215 | 82,814 | 83,918 |
| Triad - 8 threads (MB/s) | **111,878** | 55,333 | 76,979 | 78,383 |

</details>

**What the results show.** A1 also leads all four kernels at eight threads. A4.Ax Triad is -30% versus A1, while A4 and A4.Ax remain close. Preserve the A1 cache-sizing limitation when using this result to shortlist memory-sensitive workloads.

### 5.3 What the Platform Context Does — and Does Not — Explain

The observed A1 bandwidth lead is a reason for application-specific investigation, not proof of a generally superior memory subsystem. A1 cache sizing is unverified, OCPU allocations differ, and A4 was measured in another region. The experiment does not isolate DDR generation, memory clocks, cache effects or NUMA placement.

A hardware characteristic can suggest a hypothesis, but it does not identify the cause of an observed difference in this experiment. Use these results to select a matching application test; do not treat a STREAM percentage as an application speedup.

<a id="workload-guidance"></a>

## 6. Workload Recommendations and Migration Guidance

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

### 6.1 Shortlist by Workload

The candidates below follow the measured scenarios. They are starting points for validation on your own application, not universal winners.

| Workload need | Candidates to investigate | Evidence and limits |
| :--- | :--- | :--- |
| Compilation and text processing | A4 / A4.Ax | Higher Clang/Text Processing scores; A4 was measured in Ashburn. |
| Video encoding and playback processing | A4 / A4.Ax | Higher measured video scores; these are CPU workloads, not service-level streaming tests. |
| HDR and CPU ray tracing | A1 as a reference | A1 leads these measured single- and multi-thread subtests. |
| Prime-heavy integer work | A1 as a reference | Highest sysbench throughput; A1 uses eight OCPU in this campaign. |
| Streaming-array workloads | A1 for further validation | Highest measured STREAM aggregates; its cache-sizing condition remains unverified. |
| Network or storage acceleration | Not determined | A4/A4.Ax CPU scores do not establish an Acceleron benefit. |

### 6.2 Shape-by-Shape Strengths and Limits

| Shape | Observed strengths | Observed limits | Migration interpretation |
| :--- | :--- | :--- | :--- |
| A1 | Highest prime-search throughput and STREAM Triad bandwidth in this Arm cohort; strong results on several imaging/physics subtests. | A4/A4.Ax have higher overall scores and compilation results. A1 uses 8 OCPU for 8 vCPU in this campaign. | Retain A1 as a reference for prime-heavy or streaming-memory workloads; inspect specific compilation/media gains before moving to A2/A4/A4.Ax. |
| A2 | Clang compilation scores exceed A1 in this sample. | Overall CPU, prime-search and Triad results are below A1; a higher generation number is not an across-the-board upgrade. | A2 to A4/A4.Ax improves several measured CPU/memory results. An A1 to A2 migration requires a specific application reason and validation. |
| A4 | Higher overall and compilation scores than A2; overall CPU results are close to A4.Ax. | A1 leads prime-search and STREAM bandwidth here. A4 was measured in Ashburn. | A candidate for A2 compilation/general CPU workloads. A1 migrations must check memory/prime-heavy paths; comparison with A4.Ax is cross-region. |
| A4.Ax | Highest observed overall Geekbench and Clang aggregates in this Arm cohort. | Overall scores are close to A4; A1 leads prime-search and STREAM bandwidth. These tests do not isolate an Acceleron benefit. | A candidate for A1/A2 build or text-processing workloads. The small A4/A4.Ax score gap and different regions do not establish an Ax-specific advantage. |

### 6.3 Starting from an Existing Shape

The following graphic summarizes forward changes in the six headline metrics. All six are scores or throughput, so positive is favorable. The full guide preserves gains and regressions across all 38 primary comparisons for every retained route. A later generation or Ax variant is not assumed to be faster for every workload.

![Forward comparisons — observed headline changes](charts/migrations/overview.png)

1. Identify the current application bottleneck and inspect the closest Geekbench, sysbench or STREAM result.
2. Open the relevant forward route in [MIGRATION.md](MIGRATION.md#migration-overview), including VM variation and regional context.
3. Check target allocation, image/application compatibility, capacity and operational requirements; confirm the decision with an application-level acceptance test.

The guide compares separately provisioned VMs; it does not measure the act of migrating or predict how many production VMs can be removed. See OCI Compute Shape Migration for shape-change planning and implementation.

### 6.4 Detailed Evidence and Publications

[DETAILS.md](DETAILS.md) retains all available precise metrics, both runs, VM variation and AD/FD placements. [GEEKBENCH.md](GEEKBENCH.md) retains all public result links for this cohort. Additional native diagnostics remain available where collected; unavailable ARM internal runtimes remain unavailable.
