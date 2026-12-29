## Minimum Requirements

1. **`Nextflow`**: `MAGGIC` requires 25.10.2 or later. The documented `MAGGIC` environment uses 25.10.5.
    - Make the `nextflow` binary executable (`chmod 755 nextflow`) and ensure it is available in your `$PATH`.
    - If your existing `JAVA` install does not support the newest `Nextflow` version, use Amazon's `JAVA` (OpenJDK): [Corretto](https://docs.aws.amazon.com/corretto/latest/corretto-21-ug/downloads-list.html).

2. **Container or package manager**: One of `micromamba`, `docker`, `singularity`, or `apptainer` installed and available in `$PATH`.
    - To install `micromamba`, follow these [installation steps](https://mamba.readthedocs.io/en/latest/installation/micromamba-installation.html#linux-and-macos).
    - Just the `curl` step is sufficient for running workflows.
    - After installation, upgrade to at least version `2.3.2`:

    ```bash
    micromamba --version
    micromamba self-update -c conda-forge
    ```

3. **Note**: Due to testing priority, only container (`apptainer`, `singularity`) based workflow has been fully validated. Please [report issues via GitHub](https://github.com/CFSAN-Biostatistics/MAGGIC/issues) if you encounter failures.

4. **Hardware guidance**: Plan for 20 CPU cores and 128 GB of memory. Actual requirements depend on input size and the selected tools. Check [database requirements](Database-Requirements) before running either workflow.

## Computational Resources

The default CPU limit is 20. Individual tasks may request fewer CPUs depending on the tool and active profile. To specify a different CPU limit, use `--max_cpus`:

```bash
./cpipes \
    --pipeline maggic \
    --input /path/to/metagenomic_fastq/dir \
    --output /path/to/output \
    --max_cpus 5 \
    -profile ahptainer \
    -resume
```

## Runtime Profiles

Run the workflow on different compute environments by specifying a profile:

```bash
./cpipes \
    --pipeline maggic \
    --input /path/to/fastq_pass_dir \
    --output /path/to/where/output/should/go \
    -profile your_institution
```

Output goes to the `--output` path. `Nextflow` reports are stored in the working directory where `cpipes` is run.

### Custom and cloud profiles

For a shared cluster, confirm the profile name, scheduler, queue and software environment with your administrator. For cloud execution, confirm the region, batch queue and access to storage and reference databases. Replace `your_institution` in the example with the profile name for your environment.
