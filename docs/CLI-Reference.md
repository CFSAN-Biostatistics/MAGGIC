Use the selector for your read type. `--help` lists the available topics; `--help <topic>` shows the options for one tool. Separate multiple topics with commas and no spaces.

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
| `--multi_sample_strata`, `--strata_size` | Use a subset of read sets for binning (default `true`, up to `15`). See [multi-sample binning](Multi-Sample-Binning). |
| `--maggic_wand_run` | Generate optional [plots](MAGGIC-Plots); default `false`. |
| `--coverm_genome_methods` | Coverage statistic for the final matrix; default `trimmed_mean`. The final matrix uses the second column of each `CoverM` file. See [coverage units](Coverage-and-Abundance). |

Both workflows use the same fixed 50% [classification threshold](Bin-Classification) and [bacterial confidence criteria](Genome-Quality-and-Taxonomy#bacterial-assignment-confidence). These are not workflow options. `Binette`'s refinement settings govern a separate step.

Before running either workflow, check:

- [Installation and profiles](Installation-Requirements)
- [Database paths](Database-Requirements)
