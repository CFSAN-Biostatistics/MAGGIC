Set `--maggic_wand_run true` to include optional `MAGGIC-wand` figures in `MultiQC`. For exact values, use the [results tables](Results-Overview).

## Quality Assessment

### Quality Scatter

In this example, several bins classified as `Chromosome_MAG` and `Mixed_MAG` exhibit genome completeness estimates approaching 100%, with less than 2% contamination. The shaded region highlights bins with estimated genome completeness ≥ 80% and contamination ≤ 5%.

![Quality Scatter](assets/quality_scatter.png)

### Quality ECDF

The empirical cumulative distribution function (ECDF) allows us to compare the distribution of estimated genome completeness among bins recovered by the three binning algorithms: `VAMB`, `SemiBin2` and `MetaBAT 2`.

![Quality ECDF](assets/quality_ecdf.png)

### Completeness vs Contig Count

Examining genome completeness in relation to contig count allows us to compare the extent of assembly fragmentation among MAGs with similar genome completeness estimates. Contig counts are represented on a logarithmic scale.

![Completeness Contig Scatter](assets/completeness_contig_scatter.png)

## Taxonomic Diversity

To examine differences in taxonomic composition across samples, `MAGGIC-wand` groups bins classified as `Chromosome_MAG` by genus and species. For each sample, the [sequencing coverage estimates](Coverage-and-Abundance) of bins assigned to the same taxon are summed and expressed as a percentage of the total coverage represented in the corresponding plot.

### Genus Diversity

![Genus Diversity](assets/genus_diversity.png)

### Species Diversity

![Species Diversity](assets/species_diversity.png)

### Genus Heatmap

![Genus Heatmap](assets/genus_heatmap.png)

### Species Heatmap

![Species Heatmap](assets/species_heatmap.png)

## AMR Gene Profiling

### AMR Wordcloud

The word cloud highlights the most frequently identified AMR and stress-response genes, with the size of each gene symbol reflecting the number of bins in which it was identified.

![AMR Wordcloud](assets/amr_wordcloud.png)

### AMR Class Distribution

The distribution of AMR classes is based on the number of bins in which each class was identified. A bin containing genes associated with multiple classes contributes to each of the corresponding categories. See [AMR gene profiling](AMR-Profiling).

![AMR Class Donut](assets/amr_class_donut.png)

## Mobile Genetic Elements

### MGE Radar

Each spoke summarizes a different mobile-element measurement on a rescaled axis. Compare the same spoke across profiles, not the area of the polygon. Read more about [prediction counts, fractions and uniformity metrics](Plasmid-Virus-Metrics).

![MGE Radar](assets/mge_radar.png)
