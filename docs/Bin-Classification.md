Binning algorithms group contigs that appear to originate from the same genome. A bin may include chromosomal fragments, plasmid sequences and viral regions within longer host sequences. `MAGGIC` assigns one `Bin_Type` to the bin and reports the individual prediction counts separately.

## Using `CheckM2` estimates of genome completeness

`MAGGIC` obtains estimates of genome completeness and contamination from `CheckM2` through `Binette`. `CheckM2` uses gene functions and other genomic characteristics to assess bacterial and archaeal genomes. [\[PMID 37500759\]](https://pubmed.ncbi.nlm.nih.gov/37500759/)

A bin can be classified as **chromosomal** and still have **High plasmid signal uniformity**. In our [example bin](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Reading-a-MAGGIC-Result#example-bin), `geNomad` reported one strong plasmid prediction among 53 contigs. That prediction scored 0.940 but accounted for only 1.9% of the contigs.

Now consider a completely assembled 8 kb plasmid. Although we have recovered the entire plasmid sequence, it may encode only a small subset of the functions found in a bacterial genome. A low genome completeness estimate therefore tells us little about how much of the plasmid was assembled. [\[PMID 11729261\]](https://pubmed.ncbi.nlm.nih.gov/11729261/)

## Why `MAGGIC` uses 50%

A predicted proviral region may occupy only part of a bacterial contig. To avoid classifying a nearly complete bacterial genome as viral on that basis, `MAGGIC` restricts the `Virus_MAG` and `Plasmid_MAG` labels to bins with estimated genome completeness below 50%. Bins on both sides of this boundary remain in the results. [See the proviral region illustration](Plasmid-Virus-Metrics#viral-signal-uniformity).

In `MAGGIC`, we use an estimated genome completeness of 50% as a practical cutoff for bin classification. This threshold coincides with the minimum genome completeness recommended for medium-quality draft genomes under the MIMAG reporting standards, which additionally require less than 10% contamination. [\[PMID 28787424\]](https://pubmed.ncbi.nlm.nih.gov/28787424/)

## Classification rules

`MAGGIC` uses the scores in the plasmid and viral prediction summaries from `geNomad`. Below 50% genome completeness, a single viral prediction with a score takes precedence over any plasmid predictions. The score need not meet the [high-confidence criteria](Plasmid-Virus-Metrics#additional-evidence-in-the-results-table). If the completeness estimate is missing, `MAGGIC` applies the same rules as for bins below 50% completeness.

At 50% genome completeness or higher, only the fraction of contigs with plasmid scores of at least 0.75 distinguishes `Mixed_MAG` from `Chromosome_MAG`. Viral predictions and signal uniformity do not affect this decision.

```mermaid
flowchart TD
    A[Refined bin] --> B{"Genome completeness<br/>≥ 50%?"}
    B -->|Yes| C{"Plasmid score ≥ 0.75<br/>in ≥ 20% of all contigs?"}
    C -->|Yes| D[Mixed_MAG]
    C -->|No| E[Chromosome_MAG]
    B -->|No| F{"Does geNomad report<br/>a viral score for any sequence<br/>or proviral region?"}
    F -->|Yes| G[Virus_MAG]
    F -->|No| H{"Does geNomad report<br/>a plasmid score for<br/>any sequence?"}
    H -->|Yes| I[Plasmid_MAG]
    H -->|No| E
    classDef chromosome fill:#e3f2fa,stroke:#25658c,color:#173955
    classDef mixed fill:#fff4d9,stroke:#ad7a19,color:#62440e
    classDef virus fill:#f2e9fa,stroke:#8057aa,color:#51346f
    classDef plasmid fill:#def4ed,stroke:#287c66,color:#184e40
    class E chromosome
    class D mixed
    class G virus
    class I plasmid
```

## Applying the rule

The table compares four example bins from `maggic-results.tsv`. Each column represents one bin. Proviral regions are included in the viral prediction count.

| Measurement | `Virus_MAG` | `Plasmid_MAG` | `Chromosome_MAG` | `Mixed_MAG` |
| --- | ---: | ---: | ---: | ---: |
| Genome completeness | 44.28% | 48.68% | 50.00% | 96.35% |
| Total contigs | 336 | 346 | 109 | 30 |
| Plasmid predictions | 43 | 20 | 0 | 6 |
| Plasmid fraction | 0.113 | 0.052 | 0.000 | 0.200 |
| Viral predictions | 1 | 0 | 3 | 2 |
| Predicted proviral regions | 1 | 0 | 0 | 2 |

Consider the first example in the table. `geNomad` reported 43 plasmid predictions and only one viral prediction among the 336 contigs. Yet `MAGGIC` classified this bin as `Virus_MAG`.

The estimated genome completeness was 44.28%. Below 50% genome completeness, a single viral prediction with a score takes precedence over all plasmid predictions. In this case, the viral prediction was a [candidate proviral region](Plasmid-Virus-Metrics#viral-signal-uniformity).

> **Important:** We use `Virus_MAG` to draw attention to potential viral sequences for review. For this reason, below 50% genome completeness, a single scored viral prediction is sufficient to classify a bin as `Virus_MAG`. The label does not establish that the entire bin represents a viral genome.
>
> We are developing new classification criteria for future versions of `MAGGIC` to improve the accuracy of bin labels, particularly when a bin contains both plasmid and viral predictions.

Notice that although `geNomad` reported 43 plasmid predictions in the first example, only 38 met the minimum prediction score of 0.75 used to calculate the [plasmid fraction](Plasmid-Virus-Metrics#plasmid-signal-uniformity) (38/336 = 0.113). Of these, 29 met our criteria for [high-confidence plasmid predictions](Plasmid-Virus-Metrics#additional-evidence-in-the-results-table).

Now compare that with the second example. Genome completeness was also below 50% (48.68%), but `geNomad` reported 20 plasmid predictions among 346 contigs and no viral predictions. `MAGGIC` therefore assigned `Plasmid_MAG` to this bin, whereas the single predicted proviral region in the first bin resulted in a `Virus_MAG` classification. At this level of genome completeness, there is no minimum plasmid fraction.

If neither summary provides a score for a bin below 50% genome completeness, `MAGGIC` assigns `Chromosome_MAG` by default. This label does not establish that every contig is chromosomal.

The last two examples illustrate what changes at 50% genome completeness. The third bin was exactly 50% complete by estimate, so its three viral predictions did not affect the classification. None of its 109 contigs had a reported plasmid prediction, and `MAGGIC` assigned `Chromosome_MAG`. In the fourth example, six of 30 contigs had a plasmid score of at least 0.75, meeting the 20% threshold for `Mixed_MAG` exactly. `MAGGIC` applies this threshold before rounding the reported fraction to three decimal places.

For a detailed interpretation of a bin with both plasmid and viral predictions, see the [worked example](Reading-a-MAGGIC-Result#example-bin).
