Our goal with `MAGGIC` is to simplify end-to-end metagenomic analysis, allowing us to reconstruct MAGs from metagenomic samples sequenced at varying depths and on different sequencing platforms.

`MAGGIC` integrates genome reconstruction with taxonomic classification, genome quality assessment, plasmid and viral sequence identification, AMR gene profiling and coverage estimation. This allows us to examine both the genomic composition of individual bins and their representation across samples.

For example, a MAG assigned to a bacterial species may also contain a contig predicted to be a plasmid or a region identified as a potential provirus. In our [example bin](Reading-a-MAGGIC-Result#example-bin), `geNomad` reported a plasmid prediction for just one of 53 contigs. The **High plasmid signal uniformity** label describes that prediction, while the **chromosomal** classification describes the bin as a whole.

## Interpreting the measurements

| Feature | Read these measurements together | Interpretation |
|---|---|---|
| Genome quality | Completeness and contamination | [Estimated recovery of a bacterial or archaeal genome](Genome-Quality-and-Taxonomy), not physical closure |
| Taxonomic assignment | Closest-reference ANI and alignment fraction, plus both quality estimates | [Bacterial assignment confidence](Genome-Quality-and-Taxonomy#bacterial-assignment-confidence), not a measure of every contig's origin |
| Prediction strength | Plasmid and viral scores, prediction counts, uniformity and proviral context | [Strength and consistency](Plasmid-Virus-Metrics) among the sequences scored |
| Prediction fractions | Plasmid fraction and provirus fraction | Qualifying plasmid predictions among **all bin contigs**, or proviral regions among **all viral predictions** |

[Bin type](Bin-Classification) is a separate summary. Start with `maggic-results.tsv` to see all measurements, including predictions that do not determine the label. The shorter tables omit some of these columns.

## From bins to samples

A metagenome includes DNA from a community. A bin groups contigs from its assembly. Several bins can share a taxonomic assignment, and some sequences may remain unbinned. The number of bins is therefore not a count of the organisms or complete genomes in the sample. A bin without a species name still contributes to the total bin count.

Use the [coverage matrix](Coverage-and-Abundance) for sample comparisons. Use the [AMR gene profiling results](AMR-Profiling) to describe reported hits, not to infer a resistance phenotype or the location of a gene on a plasmid.

Choose a starting point for interpreting a run:

- [Follow the workflow](From-Reads-to-MAGs)
- [Read one result](Reading-a-MAGGIC-Result)
- [Look up a column](Results-Overview#column-reference)
