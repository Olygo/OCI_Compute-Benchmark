# OCI Compute Benchmark — December 2026 — Structured Edition

This edition presents the existing CPU and memory measurements in a consistent analytical sequence: executive summary, scope and methodology, Single-Core analysis, Multi-Core analysis, memory analysis, and workload/migration guidance. Each family remains independent.

For shape-change planning and implementation, see [OCI Compute Shape Migration](https://github.com/Olygo/OCI_Compute_Shape_Migration).

| Family | Tested shapes | Reports |
| :--- | :--- | :--- |
| AMD | E3, E4, E5, E6, E6.Ax | [Structured report](amd/README.md) · [Forward comparisons](amd/MIGRATION.md) · [Detailed evidence](amd/DETAILS.md) · [Geekbench publications](amd/GEEKBENCH.md) |
| Intel | Std3, Opt3, Std4.Ax | [Structured report](intel/README.md) · [Forward comparisons](intel/MIGRATION.md) · [Detailed evidence](intel/DETAILS.md) · [Geekbench publications](intel/GEEKBENCH.md) |
| ARM | A1, A2, A4, A4.Ax | [Structured report](arm/README.md) · [Forward comparisons](arm/MIGRATION.md) · [Detailed evidence](arm/DETAILS.md) · [Geekbench publications](arm/GEEKBENCH.md) |

Measurements: **29 November 2026 (UTC)**. Editorial edition: **3 December 2026**. The retained campaign covers 36 VMs and 72 measured suite passes, with eight vCPU / 32 GB per VM, two runs and no excluded whole-suite warmup. This edition adds no benchmark measurements.
