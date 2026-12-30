## From reads to MAGs

`MAGGIC` groups contigs from each metagenomic assembly into bins and reports the evidence for each bin's classification. A bin may represent part of a bacterial or archaeal genome, a nearly complete metagenome-assembled genome (MAG) or sequences associated with plasmids or viruses. Use `maggic` for short reads and `maggic_lr` for long reads.

To illustrate how these measurements can be interpreted together, we have included an [example of a reconstructed bin](Reading-a-MAGGIC-Result#example-bin) assigned to *Streptococcus thermophilus* that contains both a putative plasmid sequence and a predicted proviral region.

To plan an analysis, see [From Reads to MAGs](From-Reads-to-MAGs) for the workflow and [Installation Requirements](Installation-Requirements) for setup.

## Understanding results

- [Understanding `MAGGIC`](Understanding-MAGGIC): distinguish estimated completeness, assignment confidence, prediction strength and extent.
- [Results overview](Results-Overview): find the `MultiQC` summaries, TSVs and all 30 columns.
- [Genome quality and taxonomy](Genome-Quality-and-Taxonomy): interpret completeness, contamination, ANI and alignment fraction.
- [Bin classification](Bin-Classification): compare four measured examples and follow the decision tree.
- [Plasmid and virus metrics](Plasmid-Virus-Metrics): compare prediction counts, fractions, uniformity and proviral regions.
- [AMR gene profiling](AMR-Profiling): distinguish hit counts from gene symbols and phenotypes.
- [Coverage and abundance](Coverage-and-Abundance): compare a bin across samples.
- [`MAGGIC` plots](MAGGIC-Plots): read the axes, percentages and denominators.

## Running `MAGGIC`

Use these guides to prepare and run an analysis:

- [Installation](Installation-Requirements)
- [Databases](Database-Requirements)
- [Usage examples](Usage-Examples)
- [CLI reference](CLI-Reference)
- [Multi-sample binning](Multi-Sample-Binning)

## Future roadmap

A proposed low-depth screen would consider mappings with fewer than 1% of reads mapped, fewer than 100,000 reads and fewer than 5,000 contigs. `MAGGIC` does not use this proposed screen to classify bins.
