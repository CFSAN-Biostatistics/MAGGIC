Set `--maggic_wand_run true` to include optional `MAGGIC-wand` figures in `MultiQC`. For exact values, use the [results tables](Results-Overview).

## Quality Assessment

### Quality Scatter

See [bacterial confidence](Genome-Quality-and-Taxonomy#bacterial-assignment-confidence).

![Quality Scatter](assets/quality_scatter.png)

### Quality ECDF

The empirical cumulative distribution shows the fraction of bins at or below each completeness value, grouped by reported tool of origin.

![Quality ECDF](assets/quality_ecdf.png)

### Completeness vs Contig Count

The horizontal axis shows contig count on a log scale.

![Completeness Contig Scatter](assets/completeness_contig_scatter.png)

## Taxonomic Diversity

`MAGGIC-wand` sums bin coverage by taxonomic label within each sample and expresses the plotted totals as percentages. The denominator depends on the taxa retained in the panel, including any `Other` group. Samples with no positive total are omitted. These percentages are not raw [`CoverM` depths](Coverage-and-Abundance) or counts of organisms.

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

Larger terms represent symbols reported in more bins.

![AMR Wordcloud](assets/amr_wordcloud.png)

### AMR Class Distribution

Slices count reported class entries across bins. See [AMR gene profiling](AMR-Profiling).

![AMR Class Donut](assets/amr_class_donut.png)

## Mobile Genetic Elements

### MGE Radar

Each spoke summarizes a different mobile-element measurement on a rescaled axis. Compare the same spoke across profiles, not the area of the polygon. Read more about [prediction counts, fractions and uniformity metrics](Plasmid-Virus-Metrics).

![MGE Radar](assets/mge_radar.png)
