## Example bin

Consider a bin assigned to *Streptococcus thermophilus*. `MAGGIC` classified it as chromosomal, yet `geNomad` reported both a plasmid prediction and a candidate proviral region. We can see how these results fit together by looking at a single row in `maggic-results.tsv`.

| Measurement | Reported value |
| --- | ---: |
| Total contigs | 53 |
| Genome completeness | 99.92% |
| Genome contamination | 0.28% |
| Closest reference ANI | 98.64% |
| Closest reference alignment fraction | 0.901 |
| Bacterial confidence | **High** |
| Bin classification | **Chromosome_MAG** |
| Plasmid-predicted contigs | 1 |
| Plasmid fraction | 0.019 |
| Plasmid length-weighted score | 0.940 |
| Plasmid signal uniformity | **High** |
| Predicted viral sequences | 1 |
| Predicted proviral regions | 1 |
| Provirus fraction | 1.000 |
| Viral length-weighted score | 0.998 |
| Viral signal uniformity | **Medium** |

## Reading the row

**Bacterial assignment.** `CheckM2` estimated 99.92% genome completeness and 0.28% contamination for this bin. `GTDB-Tk` reported 98.64% average nucleotide identity (ANI) and an alignment fraction of 0.901 to the closest reference. Together, the four measurements meet `MAGGIC`'s [High bacterial confidence criteria](Genome-Quality-and-Taxonomy#bacterial-assignment-confidence).

**Bin classification.** Since the estimated genome completeness of this bin is 99.92%, `MAGGIC` uses the plasmid fraction to distinguish between `Chromosome_MAG` and `Mixed_MAG`. Only one of the 53 contigs (1.9%) met the plasmid score criterion, well below the 20% required for `Mixed_MAG`. `MAGGIC` therefore assigned `Chromosome_MAG`. [See the decision tree](Bin-Classification#classification-rules).

**Plasmid signal.** With one reported plasmid prediction, 0.940 is both the average and the lowest score. It meets both criteria for High uniformity. The remaining 52 contigs contribute to the denominator of the fraction, not to the average score. [See plasmid signal uniformity](Plasmid-Virus-Metrics#plasmid-signal-uniformity).

**Viral signal.** The single viral prediction scored 0.998. `geNomad` identified it as a proviral region, so `MAGGIC` assigned Medium viral uniformity. Since the only viral prediction was proviral, the provirus fraction was 1.000 (1/1). [See viral signal uniformity](Plasmid-Virus-Metrics#viral-signal-uniformity).

## Reporting the result

> `MAGGIC` classified the bin assigned to *Streptococcus thermophilus* as chromosomal, with High bacterial assignment confidence. `geNomad` reported one plasmid-predicted contig and one candidate proviral region.

Further examination of the contig identifiers and proviral coordinates reported by `geNomad` would allow us to determine whether these predictions originated from the same contig.

To compare this example with your own bins:

- [Find these measurements in your results](Results-Overview#column-reference)
- [Compare the four bin classifications](Bin-Classification#applying-the-rule)
- [Interpret coverage across samples](Coverage-and-Abundance)
