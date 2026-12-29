# `MAGGIC`

<p align="center">
  <img src="./assets/maggic-icon.svg" alt="MAGGIC" width="450"/>
</p>

## From reads to MAGs

`MAGGIC` (**M**etagenomically **A**ssembled **G**enome **G**eneration with **I**ntegrated **C**lassification) is an automated workflow for the generation and refinement of Metagenome-Assembled Genomes (MAGs) from metagenomic sequencing data.

`MAGGIC` assembles short or long reads from each metagenomic sample and groups contigs into bins. Some bins represent partial or nearly complete MAGs. Others may contain mainly plasmid or viral sequences. For each bin, `MAGGIC` reports estimated genome completeness and contamination, taxonomic assignments, plasmid and viral predictions, antimicrobial resistance (AMR) gene profiling results and sequencing coverage across samples.

You can explore the results in `MultiQC` or follow individual bins through the tab-separated tables. `MAGGIC` is a `Nextflow` workflow in the modular CFSAN Pipelines (`CPIPES`) framework at **HFP**, **FDA**.

Start with the example or browse the project documentation:

- [Read an example result](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Reading-a-MAGGIC-Result#example-bin)
- [Wiki](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki)
- [Releases](https://github.com/CFSAN-Biostatistics/MAGGIC/releases)

## What the results tell you

- Which bins were recovered from each metagenome, how much of a bacterial or archaeal genome each bin may represent and how well the evidence supports its bacterial assignment.
- Which bins contain predicted plasmid or viral sequences and how strong those predictions are.
- Which resistance and stress-response genes were predicted and how coverage of each bin varies across samples.

Use these guides to interpret the results:

- [Bin classification and examples of all four labels](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Bin-Classification)
- [Plasmid and virus metrics](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Plasmid-Virus-Metrics)
- [AMR gene profiling](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/AMR-Profiling)
- [Results and column reference](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Results-Overview)

## Workflows

| Workflow | Sequencing data | Quality control | Assembly |
| --- | --- | --- | --- |
| `maggic` | Short reads | `fastp` | `MEGAHIT` |
| `maggic_lr` | Long reads (Oxford Nanopore or PacBio) | `Filtlong` and `FastQC` | `Flye` |

```mermaid
flowchart TD
    A[Short reads] --> B[fastp and MEGAHIT]
    C[Long reads] --> D[Filtlong, FastQC and Flye]
    B --> E["Separate assembly<br/>for each sample"]
    D --> E
    E --> F["Cross-sample coverage<br/>and contig binning"]
    F --> G["Refinement and<br/>genome quality estimates"]
    G --> H["Taxonomy,<br/>plasmid and viral predictions,<br/>AMR gene profiling"]
    G --> I["Coverage of refined bins<br/>by sample"]
    H --> J[MultiQC and tabular results]
    I --> J
```

The two workflows share the same bin interpretation rules. See [From Reads to MAGs](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/From-Reads-to-MAGs) for the analytical steps and [multi-sample binning](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Multi-Sample-Binning) for the sample selection rule.

## Getting started

Review the [installation requirements](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Installation-Requirements) and [reference databases](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Database-Requirements). From the `MAGGIC` installation directory, list the available options for your workflow:

```bash
./cpipes --pipeline maggic --help
./cpipes --pipeline maggic_lr --help
```

For commands and workflow settings, see:

- [Usage examples](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/Usage-Examples)
- [CLI reference](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/CLI-Reference)

## Example `MultiQC` report

![MultiQC summary of recovered bins, bacterial confidence, annotations and taxa](docs/assets/maggic_datasum_cards.png)

Set `--maggic_wand_run true` to include optional plots. The [plot guide](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/MAGGIC-Plots) explains the axes and denominators for all ten figures.

<details>
<summary>Example plots: genome quality and species composition</summary>

![Estimated genome completeness versus contamination](docs/assets/quality_scatter.png)

![Relative contributions of species to grouped coverage by sample](docs/assets/species_diversity.png)

</details>

## Related software

- **`MAGGIC-wand`** generates [plots from `MAGGIC` output](https://github.com/CFSAN-Biostatistics/MAGGIC/wiki/MAGGIC-Plots).
- **`MAGGIC-eval`** (*Beyond the MAGs*) provides optional scientific interpretation using LLMs from `MAGGIC` results. *Work in progress.*

## Interpreting the evidence

`MAGGIC` is intended for research. Recovery depends on the input data and assembly, and reference databases affect taxonomic and functional assignments. Bin labels summarize evidence; they do not certify a pure or closed genome. An AMR gene hit and a plasmid prediction in the same bin do not establish gene location, transfer or a resistance phenotype.

## Citing `MAGGIC`

> **`MAGGIC`: Metagenomically Assembled Genome Generation with Integrated Classification**
>
> Kranti Konganti. *Work in progress.*

Report the workflow version and database releases used.

## Acknowledgements

We thank the developers and maintainers of `Nextflow`, `fastp`, `Filtlong`, `FastQC`, `MEGAHIT`, `Flye`, `minimap2`, `VAMB`, `SemiBin2`, `MetaBAT 2`, `Binette`, `CheckM2`, `GTDB-Tk`, `geNomad`, `AMRFinderPlus`, `CoverM` and `MultiQC`, and the contributors who share genomes and metadata through NCBI, GTDB and other public databases.

## Disclaimer

**HFP, FDA** assumes no responsibility whatsoever for use by other parties of the Software, its source code, documentation or compiled or uncompiled executables, and makes no guarantees, expressed or implied, about its quality, reliability, or any other characteristic. Further, **HFP, FDA** makes no representations that the use of the Software will not infringe any patent or proprietary rights of third parties. The use of this code in no way implies endorsement by the **HFP, FDA** or confers any advantage in regulatory decisions.
