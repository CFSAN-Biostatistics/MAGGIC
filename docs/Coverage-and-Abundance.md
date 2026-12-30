## Two uses of coverage

In `MAGGIC`, we use sequencing coverage at two stages of the analysis. We first use contig coverage during [multi-sample binning](Multi-Sample-Binning). Then, in a separate process, `MAGGIC` uses `CoverM` to estimate the coverage of each reconstructed bin across all samples for which an assembly was generated. These estimates are reported in `maggic-globalabundance.tsv`. [\[PMID 40193404\]](https://pubmed.ncbi.nlm.nih.gov/40193404/)

## Reading the coverage matrix

Each row represents a bin from a particular sample, identified in the `Genome` column (for example, `Genome1_bin1` or `Genome1_bin2`). Each subsequent column represents a sample. Read across a row to compare coverage of **the same bin** in different samples.

By default, `MAGGIC` uses `CoverM`'s `trimmed_mean` method to estimate the average sequencing depth of each bin, excluding the lowest and highest 5% of per-base coverage values.

`CoverM` also excludes the first and last 75 bp of each contig. Reads must cover at least 10% of the remaining sequence for `CoverM` to report a nonzero coverage estimate.

For example, a coverage value of 10 represents an estimated average sequencing depth of approximately 10× for that bin in the corresponding sample. Differences in sequencing depth across samples and sequence similarity among closely related genomes should be considered when comparing these estimates.

The [taxonomic plots](MAGGIC-Plots#taxonomic-diversity) can rescale grouped coverage within a sample. Those percentages have a different denominator from the raw matrix. The `MultiQC` **Top 10 Taxa** summary instead counts recovered bins.

To locate the matrix and check the coverage method, see:

- [Results overview](Results-Overview)
- [`CoverM` options](CLI-Reference)
