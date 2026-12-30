Run the examples from your `MAGGIC` installation directory, where `./cpipes` is available. Check the [installation](Installation-Requirements), [database paths](Database-Requirements) and [workflow options](CLI-Reference) first. The `ahptainer` profile used here requires `Apptainer` and `SLURM`.

```bash
./cpipes --pipeline maggic --help
```

## Default Run (Short-Read)

```bash
./cpipes \
    --pipeline maggic \
    --input /path/to/illumina/fastq/dir \
    --output /path/to/output \
    -profile ahptainer \
    -resume
```

## Long-Read Mode

Select exactly one `Flye` read type. In this example, we use corrected Oxford Nanopore reads. For PacBio HiFi reads, replace `--flye_nano_corr true` with `--flye_pacbio_hifi true`.

```bash
./cpipes \
    --pipeline maggic_lr \
    --flye_nano_corr true \
    --input /path/to/nanopore/fastq/dir \
    --output /path/to/output \
    -profile ahptainer \
    -resume
```

## Single-End Mode (Short-Read)

```bash
./cpipes \
    --pipeline maggic \
    --input /path/to/illumina/fastq/dir \
    --output /path/to/output \
    --fq_single_end true \
    --fq_filename_delim_idx 4 \
    -profile ahptainer \
    -resume
```

## Input

The input is a folder containing compressed (`.gz`) FASTQ files. `MAGGIC` automatically groups FASTQ files belonging to the same sample based on their filenames.

For example, with these files:

- KB-01_apple_L001_R1_001.fastq.gz
- KB-01_apple_L001_R2_001.fastq.gz
- KB-01_apple_L002_R1_001.fastq.gz
- KB-01_apple_L002_R2_001.fastq.gz
- KB-02_mango_L001_R1_001.fastq.gz
- KB-02_mango_L001_R2_001.fastq.gz
- KB-02_mango_L002_R1_001.fastq.gz
- KB-02_mango_L002_R2_001.fastq.gz

With an underscore delimiter, `--fq_filename_delim_idx 2` retains the first two fields. The sample identifiers are `KB-01_apple` and `KB-02_mango`. Confirm the grouping before interpreting coverage by sample.

All FASTQ files should have uniform naming patterns.

## Output Directory Structure

Results are organized into separate subdirectories within the directory specified by `--output`. Look for `*multiqc_report.html` in the workflow-specific `MultiQC` directory. Start with [the full results table](Results-Overview) for bin interpretation. Directory names follow the process names; available files depend on workflow and task completion.

| Directory | Description |
|-----------|-------------|
| `fastp/` | Filtered short reads |
| `filtlong/` | Quality-filtered long-read FASTQ |
| `fastqc/` | Long-read quality control reports |
| `megahit_assemble/` | Short-read assemblies |
| `flye_assemble/` | Long-read assemblies |
| `minimap2_align/` | Alignment BAM files |
| `vamb_bin_def/` | `VAMB` bins |
| `semibin2_seb/` | `SemiBin2` bins |
| `metabat2/` | `MetaBAT 2` bins |
| `binette/` | Consensus refined bins and quality reports |
| `gtdbtk_classify_wf/` | Taxonomic classification results |
| `genomad_endtoend/` | Virus and plasmid predictions |
| `amrfinderplus_run/` | AMR gene profiling results from `AMRFinderPlus` |
| `coverm_genome/` | [Coverage tables](Coverage-and-Abundance) |
| `maggic_results/` | Aggregated results TSVs |
| `table_summary/` | Summary tables |
| `maggic-multiqc/` | **`MultiQC`** HTML report (short-read) |
| `maggic_lr-multiqc/` | **`MultiQC`** HTML report (long-read) |
