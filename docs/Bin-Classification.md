Binning algorithms group contigs that appear to originate from the same genome. A bin may include chromosomal fragments, plasmid sequences and viral regions within longer host sequences. `MAGGIC` assigns one `Bin_Type` to the bin and reports the individual prediction counts separately.

## Interpreting `CheckM2` completeness

`MAGGIC` obtains estimates of genome completeness and contamination from `CheckM2` through `Binette`. `CheckM2` uses gene functions and other genomic characteristics to assess bacterial and archaeal genomes. [\[PMID 37500759\]](https://pubmed.ncbi.nlm.nih.gov/37500759/)

A bin can be classified as **chromosomal** and still have **High plasmid signal uniformity**. In our [example bin](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Reading-a-MAGGIC-Result#example-bin), `geNomad` reported one strong plasmid prediction among 53 contigs. That prediction scored 0.940 but accounted for only 1.9% of the contigs.

Now consider a completely assembled 8 kb plasmid. Although we have recovered the entire plasmid sequence, it may encode only a small subset of the functions found in a bacterial genome. A low genome completeness estimate therefore tells us little about how much of the plasmid was assembled. [\[PMID 11729261\]](https://pubmed.ncbi.nlm.nih.gov/11729261/)

Parks *et al.* evaluated 10 plasmids and 11 bacteriophages using `CheckM`. Eighteen received completeness estimates of 0%. The other three estimates were 4.2%, 2.7% and 0.15%. [\[PMID 25977477\]](https://pubmed.ncbi.nlm.nih.gov/25977477/)

## Why `MAGGIC` uses 50%

A predicted proviral region may occupy only part of a bacterial contig. To avoid classifying a nearly complete bacterial genome as viral on that basis, `MAGGIC` restricts the `Virus_MAG` and `Plasmid_MAG` labels to bins with estimated genome completeness below 50%. Bins on both sides of this boundary remain in the results. [See the proviral region illustration](Plasmid-Virus-Metrics#viral-signal-uniformity).

We chose 50% as a practical cutoff without comparing alternative thresholds in bins of known origin. The same value is the minimum completeness for a medium-quality draft genome under the MIMAG reporting standards, which also require less than 10% contamination. The MIMAG criteria describe draft genome quality rather than the origin of individual sequences. [\[PMID 28787424\]](https://pubmed.ncbi.nlm.nih.gov/28787424/)

## Classification rules

`MAGGIC` uses the scores in the plasmid and viral prediction summaries from `geNomad`. Below 50% genome completeness, a single viral prediction with a score takes precedence over any plasmid predictions. The score need not meet the [high-confidence criteria](Plasmid-Virus-Metrics#additional-evidence-in-the-results-table).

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

> **Important:** We use `Virus_MAG` to draw attention to potential viral sequences for review. The label does not establish that the entire bin represents a viral genome.
>
> We are developing new classification criteria for future versions of `MAGGIC` to improve the accuracy of bin labels, particularly when a bin contains both plasmid and viral predictions.

Now compare that with the second example. Genome completeness was also below 50% (48.68%), but `geNomad` reported 20 plasmid predictions among 346 contigs and no viral predictions. `MAGGIC` therefore assigned `Plasmid_MAG`. At this level of genome completeness, there is no minimum plasmid fraction.

If neither summary provides a score for a bin below 50% genome completeness, `MAGGIC` assigns `Chromosome_MAG` by default. This label does not establish that every contig is chromosomal.

The last two examples illustrate what changes at 50% genome completeness. The third bin was exactly 50% complete by estimate, so its three viral predictions did not affect the classification. None of its 109 contigs had a reported plasmid prediction, and `MAGGIC` assigned `Chromosome_MAG`. In the fourth example, six of 30 contigs had a plasmid score of at least 0.75, meeting the 20% threshold for `Mixed_MAG` exactly. The [plasmid fraction](Plasmid-Virus-Metrics#plasmid-signal-uniformity) counts only predictions meeting that score threshold, whereas the plasmid prediction count includes all reported predictions.

For a detailed interpretation of a bin with both plasmid and viral predictions, see the [worked example](Reading-a-MAGGIC-Result#example-bin).

## Rounding and missing measurements

The decision uses the unrounded plasmid fraction. The table displays three decimal places. A missing or zero contig count gives a reported fraction of `NA`, although classification uses a denominator of one.

If genome completeness is unavailable, classification follows the branch below 50%. The missing estimate is not a measured zero. A missing prediction summary contributes no scores. A row with a blank or `NA` score contributes to the prediction count but not to classification. Check the original summaries if a count and a label appear inconsistent.
