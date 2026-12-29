## Identification of plasmid and viral sequences

`MAGGIC` uses `geNomad` to identify plasmid and viral sequences in recovered bins. `geNomad` combines two sources of evidence:

- **Nucleotide sequence:** A neural network examines patterns in the DNA sequence associated with chromosomes, plasmids and viruses.
- **Gene content:** `geNomad` compares predicted proteins with marker protein profiles and considers the types of markers present and the organization of genes along the sequence.

`geNomad` combines the two classifications to generate prediction scores. Both `MAGGIC` workflows request score calibration, which uses the composition of the input sequences. `geNomad` also identifies candidate proviral regions within longer sequences. A score is not a percentage identity, the fraction of the sequence that aligned or the proportion of plasmid or viral DNA in the bin. [\[PMID 37735266\]](https://pubmed.ncbi.nlm.nih.gov/37735266/)

The `geNomad` summaries (`*_plasmid_summary.tsv` and `*_virus_summary.tsv`) list reported predictions rather than scores for every contig in a bin. When calculating the average and minimum scores for each type of prediction, `MAGGIC` uses only the scores in the corresponding summary. Contigs that do not appear in that summary do not lower either score.

When you see **High** plasmid or viral signal uniformity, check `Plasmid_Count` or `Virus_Count` alongside it. If the count is one, **High** tells you that the prediction was strong. It does not mean that other contigs in the bin showed the same signal.

## Plasmid signal uniformity

Plasmids are generally separate from the bacterial chromosome. An assembly can represent a plasmid in one contig or in several fragments. A strong plasmid prediction can therefore be confined to a small part of a bin. [\[PMID 37505810\]](https://pubmed.ncbi.nlm.nih.gov/37505810/) [\[PMID 26122045\]](https://pubmed.ncbi.nlm.nih.gov/26122045/)

The [example bin](Reading-a-MAGGIC-Result#example-bin) has 53 contigs. `geNomad` reported one plasmid-predicted contig with a score of 0.940.

| Measurement | Sequences included | Example |
|---|---|---|
| `Plasmid_Count` | All rows in the plasmid summary | 1 prediction |
| `Plasmid_Fraction` | Reported plasmid scores ≥ 0.75 divided by **all contigs in the bin** | 1 / 53 = 0.019, about 1.9% of contigs, not base pairs |
| `Plasmid_Signal_Uniformity` | Strength and consistency of **reported plasmid scores** | High: the average and minimum are both 0.940 |

All 53 contigs contribute to the denominator of the plasmid fraction, but only the one reported score contributes to uniformity. In this example, **High** reflects the strength of that single prediction. With only one score, we cannot assess agreement across contigs.

> **Important:** A strong prediction on one contig does not establish that the contig represents a complete circular plasmid or that the plasmid belongs to the organism named in the bin. Plasmid sequences can be lost or assigned to the wrong bin during reconstruction. [\[PMID 33001022\]](https://pubmed.ncbi.nlm.nih.gov/33001022/)

## Viral signal uniformity

Viral DNA can occur within a longer host sequence. `geNomad` can identify a region enriched in viral markers between host-like regions and report it as a candidate provirus. [\[PMID 37735266\]](https://pubmed.ncbi.nlm.nih.gov/37735266/)

```text
                         One assembled contig
|------------------------------------------------------------------|
|   Host-like sequence   |   Proviral region   | Host-like sequence |
                         |---------------------|
                            Viral prediction
```

*Conceptual illustration, not a sequence map of the example bin.* A viral prediction may cover only part of a contig. `Virus_Count` counts predicted sequences, not necessarily distinct contigs.

### Why a viral score of 0.998 gives Medium uniformity

In the [example bin](Reading-a-MAGGIC-Result#example-bin), `geNomad` reported one viral sequence and identified it as a proviral region. `MAGGIC` counted it as one high-confidence viral prediction (`High_Conf_Viruses = 1`). Its score of 0.998 meets both numerical criteria for High uniformity.

`MAGGIC` reserves High viral uniformity for bins with **no reported proviral regions**. Because the prediction was proviral, `MAGGIC` assigned Medium viral uniformity despite the score of 0.998. The same type of prediction can prompt a [`Virus_MAG` label below 50% genome completeness](Bin-Classification#applying-the-rule).

`Provirus_Fraction` is the number of predictions with topology `Provirus` divided by the number of viral predictions. Here, **1 / 1 = 1.000**. All reported viral predictions were proviral. This does not mean that all 53 contigs contain viral DNA or that the predicted virus is complete or active. [\[PMID 33349699\]](https://pubmed.ncbi.nlm.nih.gov/33349699/) [\[PMID 35323045\]](https://pubmed.ncbi.nlm.nih.gov/35323045/)

If viral predictions are present but none are proviral, the fraction is zero. With no viral predictions, there is no denominator and the fraction is `NA`.

## How `MAGGIC` scores uniformity

`MAGGIC` calculates the plasmid and viral scores separately. Longer predicted sequences contribute more to the average because they represent more assembled DNA. A strong prediction on a long sequence can mask a weaker prediction on a short one, so `MAGGIC` also checks the **lowest** reported score.

**Length-weighted score** = sum of (prediction score × sequence length in bp) / sum of the corresponding lengths in bp.

`MAGGIC` uses all usable scores in the relevant summary, not just high-confidence predictions. If the total available length is zero, it uses the ordinary mean. A score with zero recorded length still participates in the minimum.

| Level, tested in order | Length-weighted mean | Lowest score | Additional condition for viral predictions |
|---|---:|---:|---|
| High | ≥ 0.90 | ≥ 0.80 | No predicted proviral regions |
| Medium | ≥ 0.70 | ≥ 0.50 | Proviruses allowed, including when both High score criteria are met |
| Low | Neither rule met | | |
| Not scored (`NA`) | No usable scores | | |

Both score criteria must hold. Thresholds apply before rounding. `MAGGIC` assigns these labels to bins. They are not `geNomad` classifications or measures of bin purity.

## Additional evidence in the results table

- `High_Conf_Plasmids` and `High_Conf_Viruses` count individual predictions with scores ≥ 0.90 and, when reported, a false discovery rate (FDR) ≤ 0.10. If FDR is blank or `NA`, `MAGGIC` uses the score alone. These counts do not determine uniformity or [bin type](Bin-Classification).
- `Mobility_Potential` joins available annotations with `|`. For example, `plasmid:High|virus:Medium|proviruses:1` describes two uniformity labels and one predicted proviral region. A `mob:` entry lists reported conjugation-associated types. `none` means no components were available, not demonstrated absence of mobility.
- Neither the presence of a conjugation-associated annotation nor co-occurrence with an [AMR gene hit](AMR-Profiling) establishes physical linkage or transfer.

When summarizing a dataset, report **High among scored bins** separately for plasmid and viral uniformity. State how many bins were not scored and how many High labels relied on a single prediction.
