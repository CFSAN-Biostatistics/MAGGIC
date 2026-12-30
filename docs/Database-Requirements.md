Both `MAGGIC` workflows require four reference databases. Provide the paths as workflow options or use the paths configured for your installation.

| Database | Purpose | Workflow option |
| --- | --- | --- |
| `GTDB-Tk` | Taxonomic assignment of bins | `--gtdbtk_classify_wf_data_path` |
| `CheckM2` | Estimated genome completeness and contamination through `Binette` | `--binette_checkm2_db` |
| `geNomad` | Plasmid and viral sequence predictions | `--genomad_db` |
| `AMRFinderPlus` | AMR gene profiling, including stress-response hits | `--amrfinderplus_db` |

Download all databases from [research.foodsafetyrisk.org](https://research.foodsafetyrisk.org/maggic/dbs/maggic_dbs.tar.bz2).

Use the databases as shown above during pipeline invocation, or edit [workflows/conf/maggic.config](https://github.com/CFSAN-Biostatistics/MAGGIC/blob/main/workflows/conf/maggic.config) and [workflows/conf/maggic_lr.config](https://github.com/CFSAN-Biostatistics/MAGGIC/blob/main/workflows/conf/maggic_lr.config) and modify these parameters to avoid specifying them on the CLI every time you use `MAGGIC`.

In the `params` block of each configuration file, set the paths as follows:

```groovy
binette_checkm2_db = '/path/to/maggic_dbs/checkm2/latest'
gtdbtk_classify_wf_data_path = '/path/to/gtdbtk/release232'
genomad_db = '/path/to/maggic_dbs/genomad/latest/genomad_db'
amrfinderplus_db = '/path/to/maggic_dbs/amrfinderplus/latest'
```

For examples of database use and result interpretation, see:

- [Usage examples](Usage-Examples)
- [Genome quality and taxonomy](Genome-Quality-and-Taxonomy)
