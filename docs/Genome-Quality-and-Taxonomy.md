## Estimated bin quality and taxonomic assignment

During bin refinement, `Binette` uses `CheckM2` to estimate genome completeness and contamination. `CheckM2` employs machine learning models to assess genome quality across diverse bacterial and archaeal lineages, including those with reduced genome sizes. [\[PMID 37500759\]](https://pubmed.ncbi.nlm.nih.gov/37500759/)

`MAGGIC` then uses `GTDB-Tk`'s `classify_wf` workflow to assign taxonomy to the refined bins based on the configured GTDB release (`release232` in our installation). [\[PMID 36218463\]](https://pubmed.ncbi.nlm.nih.gov/36218463/)

In addition to the taxonomic assignment, `MAGGIC` reports and uses the following measurements associated with the closest bacterial reference genome, when available:

- **Average nucleotide identity (ANI)** describes the average nucleotide similarity of comparable genomic regions. `MAGGIC` reports it as a percentage.
- **Alignment fraction (AF)** describes the extent of the comparison with the closest reference. `MAGGIC` reports it as a fraction. An AF of 0.901 corresponds to 90.1%, not 0.901%.

For example, an ANI of 98.64% tells us how similar the aligned regions are. To see how much of the genome the comparison covers, we also need the alignment fraction. Neither measurement tells us how much of the genome we recovered.

## Bacterial assignment confidence

For this reason, `MAGGIC` considers both ANI and alignment fraction alongside genome completeness and contamination when assigning bacterial confidence. **All four criteria in a column must be met.** `MAGGIC` checks the High criteria first, then Medium. If neither set is met, the label is Low.

| Measurement | [Example bin](Reading-a-MAGGIC-Result#example-bin) | High | Medium |
| --- | ---: | ---: | ---: |
| Completeness | 99.92% | ≥ 90% | ≥ 50% |
| Contamination | 0.28% | < 5% | < 10% |
| Closest reference ANI | 98.64% | ≥ 95% | ≥ 80% |
| Closest reference AF | 0.901 | ≥ 0.65 | ≥ 0.50 |

While the MAG in our example satisfies all four criteria for **High** bacterial assignment confidence, another MAG with comparable genome completeness and contamination estimates would receive a **Low** classification in the absence of ANI or AF estimates.

`MAGGIC` calculates `Bacterial_Confidence` for each bin using only the bacterial `GTDB-Tk` summary (`gtdbtk.bac120.summary.tsv`) for ANI and AF. A bin reported only in the archaeal summary therefore receives a **Low** label, which does not reflect confidence in the archaeal assignment.

The criteria we use to assess confidence in bacterial taxonomic assignments are independent of those used for [bin classification](Bin-Classification) and the MIMAG standards for reporting genome quality. [\[PMID 28787424\]](https://pubmed.ncbi.nlm.nih.gov/28787424/)

<details>
<summary>How missing measurements affect the confidence label</summary>

Both workflows use the thresholds above. `MAGGIC` substitutes zero for missing or nonnumeric measurements when assigning the label. Missing completeness, ANI or AF prevents a High or Medium label; missing contamination can pass an upper limit. Check for `NA` in the full results even when the label is High.

</details>
