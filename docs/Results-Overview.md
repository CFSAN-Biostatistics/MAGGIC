`MAGGIC` consolidates the results of genome quality assessment, taxonomic classification, plasmid and viral sequence identification and AMR gene profiling into a single tab-delimited file (`maggic_results/maggic-results.tsv`).

Each row represents an individual bin identified by the `Name` column. Bins without a taxonomic assignment are also included.

To interpret a row in the full table:

- [Read an example row](Reading-a-MAGGIC-Result#example-bin)
- [Interpret the labels](Understanding-MAGGIC)
- [Look up a column](#column-reference)

## `MultiQC` report

*The following illustration uses synthetic data to show the `MultiQC` summary cards.*

![MultiQC summary cards for bin classifications, bacterial confidence, annotations and taxa](assets/maggic_datasum_cards.png)

- **Bin Classification** counts bins in each of the four [`MAGGIC` classes](Bin-Classification), not individual plasmids or viruses.
- **Bacterial Confidence** combines completeness, contamination, closest-reference ANI and alignment fraction. It is not a genome quality grade.
- **Antimicrobial Resistance** summarizes qualifying `AMRFinderPlus` hits and distinct classes. See [AMR gene profiling](AMR-Profiling) for the inclusion criteria.
- **Top 10 Taxa** counts bins by the most specific available named rank from species back to phylum. A taxonomy string without a named rank in that range contributes to `Unclassified`; missing taxonomy is skipped. This is not a ranking by read abundance.

The report also includes class-specific tables and sequence quality summaries. [`MAGGIC` plots](MAGGIC-Plots) are optional. See [output locations](Usage-Examples#output-directory-structure).

## Files in `maggic_results/`

| File | Contents |
| --- | --- |
| `maggic-results.tsv` | All bins and all 30 columns, including `Bin_Type` |
| `maggic-results-chromosome.tsv` | `Chromosome_MAG` only, 15 columns |
| `maggic-results-plasmid.tsv` | `Plasmid_MAG` and `Mixed_MAG`, 21 columns |
| `maggic-results-virus.tsv` | `Virus_MAG` only, 14 columns |
| `maggic-globalabundance.tsv` | [`CoverM` coverage](Coverage-and-Abundance) by bin (`Genome`) and sample |
| `ALL_REFINED_BINS_QUALITY_REPORT.tsv` | Combined `Binette` quality reports |

In addition to the consolidated results, `MAGGIC` generates separate tables based on bin classification. For example, a bin classified as `Chromosome_MAG` may also contain [predicted plasmid or viral sequences](Reading-a-MAGGIC-Result#example-bin). The corresponding prediction metrics are available in `maggic-results.tsv`. In each mobile-element table, `Length_Weighted_Score` refers to that table's prediction type.

## Column reference

### Identity and [genome quality](Genome-Quality-and-Taxonomy)

| Column | Source and interpretation |
| --- | --- |
| `Name` | Bin identifier used to join results. |
| `Bin_Type` | [`MAGGIC` classification](Bin-Classification) using genome completeness and `geNomad` scores. `Virus_MAG` flags potential viral sequences for review; the [four examples](Bin-Classification#applying-the-rule) show how to interpret the labels. |
| `Bacterial_Confidence` | [Confidence in the bacterial taxonomic assignment](Genome-Quality-and-Taxonomy#bacterial-assignment-confidence) (`High`, `Medium` or `Low`). Bins absent from the bacterial summary receive `Low`. |
| `Taxonomy` | `GTDB-Tk` bacterial classification string; a rank without a name is unassigned. |
| `Completeness` | `CheckM2` estimate of genome completeness (%), via `Binette`. |
| `Contamination` | `CheckM2` estimate of genome contamination (%), via `Binette`. |
| `Closest_Ref_ANI` | `GTDB-Tk` average nucleotide identity to the closest reference (%). |
| `Closest_Ref_AF` | `GTDB-Tk` alignment fraction for that comparison (0 to 1). |
| `Genome_Size` | Total assembled bin length in base pairs, not an estimate of missing sequence. |
| `Total_Contigs` | `Binette` contig count for the bin. |
| `GC_Content` | Placeholder; reported as `NA`. |
| `N50` | Contig length in bp at which contigs of that length or longer account for at least half the bin's assembled bases. |
| `Coding_Density` | `Binette` fraction of sequence annotated as coding. |

### [Plasmid and viral predictions](Plasmid-Virus-Metrics)

| Column | Source and interpretation |
| --- | --- |
| `Plasmid_Fraction` | Number of plasmid scores ≥ 0.75 divided by `Total_Contigs`. |
| `Plasmid_Length_Weighted_Score` | Mean reported plasmid score weighted by sequence length. |
| `Plasmid_Signal_Uniformity` | `MAGGIC` label based on the weighted mean and lowest reported plasmid score. |
| `Virus_Length_Weighted_Score` | Mean reported viral score weighted by sequence length. |
| `Virus_Count` | Rows in the `geNomad` viral summary, including predicted proviral regions. |
| `High_Conf_Viruses` | Viral predictions meeting the [individual score and FDR criteria](Plasmid-Virus-Metrics#additional-evidence-in-the-results-table). |
| `Virus_Signal_Uniformity` | Based on the weighted mean and lowest reported viral score. A predicted proviral region precludes a High label. |
| `Provirus_Count` | Viral summary rows with topology `Provirus`. |
| `Provirus_Fraction` | `Provirus_Count / Virus_Count`; `NA` if no viral predictions are available. |
| `Mobility_Potential` | Available uniformity labels, positive provirus count and conjugation-associated types, separated by pipes. Not a transfer probability. |
| `Virus_Taxonomy` | Distinct viral taxonomy strings reported by `geNomad`. |
| `Plasmid_Count` | Rows in the `geNomad` plasmid summary, not a count of complete plasmids. |
| `High_Conf_Plasmids` | Plasmid predictions meeting the individual score and FDR criteria. |
| `Conjugation_Genes` | Distinct conjugation-associated types reported in the plasmid summary. |

### [AMR gene profiling](AMR-Profiling)

| Column | Source and interpretation |
| --- | --- |
| `AMR_Gene_Count` | Number of `AMR` or `STRESS` hits, including repeated symbols. |
| `AMR_Classes` | Distinct classes among those hits. |
| `AMR_Genes` | Distinct element symbols among those hits. |

## Zero and unavailable measurements

A prediction count of zero indicates that no qualifying predictions were reported, whereas `NA` indicates that the corresponding summary was unavailable. Signal uniformity is reported as `NA` when no prediction scores are available.

**Missing plasmid summary:** `Plasmid_Fraction` can be zero when `Total_Contigs` is positive but the plasmid summary is missing.
