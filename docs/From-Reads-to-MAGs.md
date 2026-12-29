`MAGGIC` assembles each sample separately. It then uses reads from across the cohort to help group the contigs **within each assembly**. The resulting bins retain their sample of origin even when reads from other samples align to them.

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
2. **Coverage across samples.** `MAGGIC` aligns reads to assemblies with `minimap2`. Contigs that rise and fall together in coverage across samples may originate from the same population. [Multi-sample binning](Multi-Sample-Binning) describes which samples contribute to this comparison.
3. **Binning and refinement.** `MAGGIC` pools the candidate bins from `VAMB`, `SemiBin2` and `MetaBAT 2` for each assembly. When at least two candidate bins are available, `MAGGIC` submits them to `Binette` for quality assessment and refinement, even if a single binner produced them all. This allows potentially high-quality MAGs recovered by only one binner to be assessed.
4. **Interpretation.** `MAGGIC` combines `Binette`'s quality report, `GTDB-Tk` assignments, `geNomad` predictions and AMR gene profiling results from `AMRFinderPlus` by bin. `CoverM` measures coverage of the refined bins across samples. The [results tables](Results-Overview) retain individual measurements alongside `MAGGIC`'s summary labels.

For the [example bin](Reading-a-MAGGIC-Result#example-bin), the 53 contigs are the result of binning and refinement. The single plasmid prediction and single viral prediction describe sequences within that bin, not additional bins.

## Assemblies without refined bins

`FAILED_SAMPLES.tsv` distinguishes assemblies skipped before refinement from those for which `Binette` produced no refined bins. The two-bin minimum is a `MAGGIC` workflow rule.

| Number of Candidate Bins | Reason |
|---|---|
| `0` or `1` | Insufficient candidate bins for downstream refinement (minimum: 2). |
| `>= 2` | `Binette` did not produce any refined bins. |

Only refined bins proceed to taxonomic classification, plasmid and viral prediction, and AMR gene profiling. Processed reads from a sample without refined bins can still contribute to [coverage estimates](Coverage-and-Abundance) for bins from other samples.

See [workflow options](CLI-Reference) for the settings available at each step.
