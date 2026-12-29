## Two uses of coverage

`MAGGIC` uses contig coverage across samples to help [group contigs into bins](Multi-Sample-Binning). After refinement it uses `CoverM` to measure how reads from each sample align to the recovered bins. The second calculation produces `maggic-globalabundance.tsv`. Limiting the samples used for binning does not limit the final matrix to those samples. [\[PMID 40193404\]](https://pubmed.ncbi.nlm.nih.gov/40193404/)

## Reading the coverage matrix

Despite the column name `Genome`, each row represents a bin. Match its identifier to `Name` in `maggic-results.tsv`. Each subsequent column represents a sample. Read across a row to compare coverage of **the same bin** in different samples.

| Observation | What it means |
|---|---|
| A bin was recovered from a sample | That sample's assembly yielded the bin. |
| Another sample has positive coverage for the bin | Reads from that sample aligned to the bin under the configured mapping and coverage criteria. It need not have yielded its own bin with that assignment. |
| Coverage is zero | `CoverM` reported zero under the run's criteria. This can include insufficient breadth of coverage and does not establish biological absence. |
| A measurement is missing | No value is available for comparison. Do not replace it with a measured zero. |

## Default units

Both workflows request `trimmed_mean` by default. `CoverM` averages read depth across positions after trimming the lower and upper tails of the depth distribution (5th and 95th percentile settings). The configured minimum covered fraction is 10%. Depth describes how many reads cover a position, not the percentage of all reads assigned to a bin.

A value of 10 under this setting represents roughly 10-fold trimmed mean depth, not 10% of the community. Values across a column need not sum to 100. Differences in sequencing depth and similarity between references can affect comparisons. Verify the method and filters used for the run before interpreting the units.

The [taxonomic plots](MAGGIC-Plots#taxonomic-diversity) can rescale grouped coverage within a sample. Those percentages have a different denominator from the raw matrix. The `MultiQC` **Top 10 Taxa** summary instead counts recovered bins.

To locate the matrix and check the coverage method, see:

- [Results overview](Results-Overview)
- [`CoverM` options](CLI-Reference)
