Specify `--pipeline maggic` for short-read data or `--pipeline maggic_lr` for long-read data. `--help` lists the available topics; `--help <topic>` shows the options for one tool. Separate multiple topics with commas and no spaces.

```bash
./cpipes --pipeline maggic --help
./cpipes --pipeline maggic_lr --help
./cpipes --pipeline maggic --help fastp,megahit
./cpipes --pipeline maggic_lr --help filtlong,flye
```

## Available tool help

| Topic after `--help` | Workflow | Tool |
|---|---|---|
| `fastp` | `maggic` | Short-read filtering |
| `megahit` | `maggic` | Short-read assembly |
| `filtlong` | `maggic_lr` | Long-read filtering |
| `flye` | `maggic_lr` | Long-read assembly |
| `minimap2` | Both | Alignment |
| `seb` | Both | `SemiBin2` `single_easy_bin` |
| `vamb` | Both | `VAMB` `bin def` |
| `metabat2` | Both | `MetaBAT 2` |
| `binette` | Both | Bin refinement and quality estimation |
| `gtdbtk` | Both | `GTDB-Tk` `classify_wf` |
| `abundance` | Both | `CoverM` `genome` |
| `amrfinderplus` | Both | `AMRFinderPlus` |

## Workflow settings

| Option | Purpose |
|---|---|
| `--input`, `--output` | Input FASTQ directory and destination for published files. See [usage examples](Usage-Examples). |
| `--multi_sample_strata`, `--strata_size` | With `--multi_sample_strata true` (default), `MAGGIC` selects 15 samples for [multi-sample binning](Multi-Sample-Binning), or all eligible samples if fewer are available. `--strata_size` accepts any positive integer, including values above 15. |
| `--minimap2_bam_format` | Must be `true` (default). Both workflows require sorted BAM files and their indexes for binning. |
| `--maggic_wand_run` | Generate optional [plots](MAGGIC-Plots); default `false`. |
| `--coverm_genome_methods` | Coverage statistic for the final matrix; default `trimmed_mean`. The final matrix uses the second column of each `CoverM` file. See [coverage units](Coverage-and-Abundance). |

Both workflows use the same fixed 50% [classification threshold](Bin-Classification) and [bacterial confidence criteria](Genome-Quality-and-Taxonomy#bacterial-assignment-confidence). These criteria cannot be changed from the command line and are independent of the parameters used by `Binette` during bin refinement.

Before running either workflow, check:

- [Installation and profiles](Installation-Requirements)
- [Database paths](Database-Requirements)
