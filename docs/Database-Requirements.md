Both `MAGGIC` workflows require four reference databases. Provide the paths as workflow options or use the paths configured for your installation.

| Database | Purpose | Workflow option |
|---|---|---|
| `GTDB-Tk` | Taxonomic assignment of bins | `--gtdbtk_classify_wf_data_path` |
| `CheckM2` | Estimated genome completeness and contamination through `Binette` | `--binette_checkm2_db` |
| `geNomad` | Plasmid and viral sequence predictions | `--genomad_db` |
| `AMRFinderPlus` | AMR gene profiling, including stress-response hits | `--amrfinderplus_db` |

The project lists a [database archive](https://research.foodsafetyrisk.org/maggic/dbs/maggic_dbs.tar.bz2). Verify its contents and versions against the installed tools.

Record the release or dated snapshot of each database, especially for paths named `latest`. A different reference set can change the closest taxonomic match or the annotations reported for the same sequence. A missing database is not evidence that a feature is absent.

For examples of database use and result interpretation, see:

- [Usage examples](Usage-Examples)
- [Genome quality and taxonomy](Genome-Quality-and-Taxonomy)
