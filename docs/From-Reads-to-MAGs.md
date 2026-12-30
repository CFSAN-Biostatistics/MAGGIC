`MAGGIC` assembles each sample separately. It then uses reads from across the cohort to help group the contigs **within each assembly**.

```mermaid
flowchart TD
    A[Short reads] --> B[fastp]
    B --> C[MEGAHIT]
    D[Long reads] --> E[Filtlong]
    D --> Q[FastQC reports]
    E --> F[Flye]
    C --> G[One assembly per sample]
    F --> G
    G --> H["Contig composition and<br/>cross-sample coverage"]
    H --> I[VAMB, SemiBin2 and MetaBAT 2]
    I --> J["Binette refinement and<br/>CheckM2 estimates"]
    J --> K[GTDB-Tk taxonomy]
    J --> L[geNomad predictions]
    J --> M["AMR gene profiling<br/>with AMRFinderPlus"]
    J --> N["CoverM coverage<br/>across samples"]
    K --> O["Integrated bin results<br/>and MultiQC"]
    L --> O
    M --> O
    N --> O
```

*Analytical overview. The two input paths are alternative workflows, not a hybrid assembly.*

## From each assembly to refined bins

1. **Quality control and assembly.** `maggic` processes short reads with `fastp` and assembles them with `MEGAHIT`. `maggic_lr` uses `Filtlong` and `Flye` in metagenome mode, with `FastQC` reports for long reads.
2. **Coverage across samples.** `MAGGIC` uses `minimap2` to align reads from multiple metagenomic samples to each individual assembly. The resulting coverage profiles (`BAM` files) are used during [Multi-sample binning](Multi-Sample-Binning).
3. **Binning and refinement.** `MAGGIC` pools the candidate bins from `VAMB`, `SemiBin2` and `MetaBAT 2` for each assembly. When at least two candidate bins are available, `MAGGIC` submits them to `Binette` for quality assessment and refinement, even if a single binner produced them all. This allows potentially high-quality MAGs recovered by only one binner to be assessed.
4. **Interpretation.** `MAGGIC` combines `Binette`'s quality report, `GTDB-Tk` assignments, `geNomad` predictions and AMR gene profiling results from `AMRFinderPlus` by bin. `CoverM` measures coverage of the refined bins across samples. The [results tables](Results-Overview) retain individual measurements alongside `MAGGIC`'s summary labels.

## Assemblies without refined bins

Samples for which fewer than two candidate bins were recovered, or for which `Binette` did not generate any refined bins, are listed in `table_summary/maggic-SkippedBins.tblsum.txt` or `table_summary/maggic_lr-SkippedBins.tblsum.txt`, depending on the workflow. Samples that failed assembly are not included in this table.

| Number of Candidate Bins | Reason |
| --- | --- |
| `0` or `1` | Insufficient candidate bins for downstream refinement (minimum: 2). |
| `>= 2` | `Binette` did not produce any refined bins. |

Only refined bins proceed to taxonomic classification, plasmid and viral prediction, and AMR gene profiling. If a sample produced an assembly but no refined bins, its reads can still contribute to [coverage estimates](Coverage-and-Abundance) for bins from other samples.

See [workflow options](CLI-Reference) for the settings available at each step.
