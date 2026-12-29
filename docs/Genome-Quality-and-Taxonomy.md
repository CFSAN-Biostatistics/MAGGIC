## Estimated bin quality and taxonomic assignment

`CheckM2` estimates how much of a bacterial or archaeal genome a bin represents and how much contamination it may contain. `MAGGIC` reads both estimates from `Binette`'s quality report. A high completeness estimate does not establish that a chromosome is closed or that every contig came from one organism. [\[PMID 37500759\]](https://pubmed.ncbi.nlm.nih.gov/37500759/)

`GTDB-Tk` assigns taxonomy in the context of the Genome Taxonomy Database. `MAGGIC` reads the classification and closest-reference measurements from `gtdbtk.bac120.summary.tsv`. Keep the GTDB release with the result. If the species rank is empty, report the most specific rank supported by the assignment rather than supplying a species name. [\[PMID 36218463\]](https://pubmed.ncbi.nlm.nih.gov/36218463/)

- **Average nucleotide identity (ANI)** describes the average nucleotide similarity of comparable genomic regions. `MAGGIC` reports it as a percentage.
- **Alignment fraction (AF)** describes the extent of the comparison with the closest reference. `MAGGIC` reports it as a fraction. An AF of 0.901 corresponds to 90.1%, not 0.901%.

For example, an ANI of 98.64% tells us how similar the aligned regions are. To see how much of the genome the comparison covers, we also need the alignment fraction. Neither measurement tells us how much of the genome we recovered.

## Bacterial assignment confidence

For this reason, `MAGGIC` considers both ANI and alignment fraction alongside genome completeness and contamination when assigning bacterial confidence. **All four criteria in a column must be met.** `MAGGIC` checks the High criteria first, then Medium. If neither set is met, the label is Low.

| Measurement | [Example bin](Reading-a-MAGGIC-Result#example-bin) | High | Medium |
|---|---:|---:|---:|
| Completeness | 99.92% | ≥ 90% | ≥ 50% |
| Contamination | 0.28% | < 5% | < 10% |
| Closest reference ANI | 98.64% | ≥ 95% | ≥ 80% |
| Closest reference AF | 0.901 | ≥ 0.65 | ≥ 0.50 |

The example meets all four High criteria. A bin with equally high completeness but no available ANI or AF would receive Low. Inspect the four inputs before attributing a Low label to a poor assembly.

`Bacterial_Confidence` is a `MAGGIC` label for the bacterial assignment. It is not a `GTDB-Tk` species designation, a [MIMAG genome quality grade](https://pubmed.ncbi.nlm.nih.gov/28787424/) or evidence that a predicted plasmid belongs to that organism. [Bin classification](Bin-Classification) uses a separate rule.

<details>
<summary>How missing measurements affect the confidence label</summary>

Both workflows use the thresholds above. `MAGGIC` substitutes zero for missing or nonnumeric measurements when assigning the label. Missing completeness, ANI or AF prevents a High or Medium label; missing contamination can pass an upper limit. Check for `NA` in the full results even when the label is High.

</details>
