## Identification of plasmid and viral sequences

`MAGGIC` uses `geNomad` to identify plasmid and viral sequences, including potential proviral regions, within each reconstructed bin. `geNomad` combines a neural network-based classifier that uses nucleotide sequence information with a marker-based classifier that uses protein profiles characteristic of chromosomes, plasmids and viruses. [\[PMID 37735266\]](https://pubmed.ncbi.nlm.nih.gov/37735266/)

`MAGGIC` uses `geNomad`'s `--enable-score-calibration` option to account for differences in the relative proportions of chromosomal, plasmid and viral sequences and estimate the false discovery rate (FDR) associated with the predictions. For inputs containing fewer than 1,000 sequences, `geNomad` uses its predefined metagenomic composition for score calibration.

Following classification and score calibration, `geNomad` filters predictions based on prediction scores, FDR, gene content and marker enrichment. `MAGGIC` uses the resulting plasmid (`*_plasmid_summary.tsv`) and viral (`*_virus_summary.tsv`) prediction summaries to calculate the following metrics for each bin.

When you see **High** plasmid or viral signal uniformity, check the corresponding `Plasmid_Count` or `Virus_Count` column in `maggic_results/maggic-results.tsv`. If the count is one, **High** tells you that the prediction was strong. It does not mean that other contigs in the bin showed the same signal.

## Plasmid signal uniformity

Plasmids are generally separate from the bacterial chromosome. An assembly can represent a plasmid in one contig or in several fragments. A strong plasmid prediction can therefore be confined to a small part of a bin. [\[PMID 37505810\]](https://pubmed.ncbi.nlm.nih.gov/37505810/) [\[PMID 26122045\]](https://pubmed.ncbi.nlm.nih.gov/26122045/)

For example, [this bin](Reading-a-MAGGIC-Result#example-bin) has 53 contigs. `geNomad` reported one plasmid-predicted contig with a score of 0.940.

| Measurement | Sequences included | Example |
| --- | --- | --- |
| `Plasmid_Count` | All rows in the plasmid summary | 1 prediction |
| `Plasmid_Fraction` | Reported plasmid scores ≥ 0.75 divided by **all contigs in the bin** | 1 / 53 = 0.019, about 1.9% of contigs, not base pairs |
| `Plasmid_Signal_Uniformity` | Strength and consistency of **reported plasmid scores** | High: the average and minimum are both 0.940 |

All 53 contigs contribute to the denominator of the plasmid fraction, but only the one reported score contributes to uniformity. In this example, **High** reflects the strength of that single prediction. With only one score, we cannot assess agreement across contigs.

> **Important:** A strong prediction on one contig does not establish that the contig represents a complete circular plasmid or that the plasmid belongs to the organism named in the bin. Plasmid sequences can be lost or assigned to the wrong bin during reconstruction. [\[PMID 33001022\]](https://pubmed.ncbi.nlm.nih.gov/33001022/)

## Viral signal uniformity

Viral DNA can occur within a longer host sequence. `geNomad` uses a conditional random field (CRF) model to identify a region enriched in viral markers between host-like regions and report it as a candidate provirus. [\[PMID 37735266\]](https://pubmed.ncbi.nlm.nih.gov/37735266/)

```text
                         One assembled contig
|------------------------------------------------------------------|
|   Host-like sequence   |   Proviral region   | Host-like sequence |
                         |---------------------|
                            Viral prediction
```

*Conceptual illustration, not a sequence map of the example bin.* A viral prediction may cover only part of a contig. `Virus_Count` counts predicted sequences, not necessarily distinct contigs.

### Why a viral score of 0.998 gives Medium uniformity

Since a proviral region may constitute only a small portion of a bacterial contig, we also consider the presence of predicted proviral regions when assessing viral signal uniformity.

In our [example bin](Reading-a-MAGGIC-Result#example-bin), `geNomad` identified a single proviral region with a score of 0.998. Although this score satisfies both numerical criteria for **High** viral signal uniformity, `MAGGIC` reports **Medium** uniformity because the prediction is proviral. The region still counts as a high-confidence viral prediction (`High_Conf_Viruses = 1`). Below 50% genome completeness, a single proviral prediction can determine the [bin classification](Bin-Classification#applying-the-rule).

`Provirus_Fraction` is the number of predictions with topology `Provirus` divided by the number of viral predictions. Here, **1 / 1 = 1.000**. All reported viral predictions were proviral. This does not mean that all 53 contigs contain viral DNA or that the predicted virus is complete or active. [\[PMID 33349699\]](https://pubmed.ncbi.nlm.nih.gov/33349699/) [\[PMID 35323045\]](https://pubmed.ncbi.nlm.nih.gov/35323045/)

If viral predictions are present but none are proviral, the fraction is zero. With no viral predictions, there is no denominator and the fraction is `NA`.

## How `MAGGIC` scores uniformity

To account for differences in the lengths of the predicted plasmid and viral sequences within a bin, we use the same length-weighted scoring formula implemented in `PlasMAAG` by Piera Líndez *et al.* (2026). [\[PMID 41639269\]](https://pubmed.ncbi.nlm.nih.gov/41639269/)

$$
\text{Length-weighted score} = \frac{\sum_{i=1}^{n} S_i L_i}{\sum_{i=1}^{n} L_i}
$$

Here, $S_i$ and $L_i$ represent the `geNomad` prediction score and sequence length (bp), respectively, and $n$ is the number of scored predictions in the corresponding summary.

`MAGGIC` calculates the length-weighted scores for plasmid and viral sequences independently. In addition to the length-weighted score, we consider the minimum prediction score to assess the uniformity of each signal within a bin.

Both calculations include all available scores in the corresponding summary, not just high-confidence predictions. If the total available length is zero, `MAGGIC` uses the arithmetic mean. A score with zero recorded length still contributes to the minimum.

| Level, tested in order | Length-weighted mean | Lowest score | Additional condition for viral predictions |
| --- | ---: | ---: | --- |
| High | ≥ 0.90 | ≥ 0.80 | No predicted proviral regions |
| Medium | ≥ 0.70 | ≥ 0.50 | Proviruses allowed, including when both High score criteria are met |
| Low | Neither rule met | | |
| Not scored (`NA`) | No usable scores | | |

## Additional evidence in the results table

- In addition to the total number of plasmid and viral predictions, `MAGGIC` reports the number of high-confidence predictions (`High_Conf_Plasmids` and `High_Conf_Viruses`) with a prediction score ≥ 0.90 and an estimated FDR ≤ 0.10. When an FDR estimate is unavailable, only the prediction score is considered.
- `Mobility_Potential` joins available annotations with `|`. For example, `plasmid:High|virus:Medium|proviruses:1` describes two uniformity labels and one predicted proviral region. A `mob:` entry lists reported conjugation-associated types. `none` means that no components were available to assess mobility, not that mobility is absent.
- Neither the presence of a conjugation-associated annotation nor co-occurrence with an [AMR gene hit](AMR-Profiling) establishes physical linkage or transfer.
