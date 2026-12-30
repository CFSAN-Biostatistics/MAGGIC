## Multi-sample binning with separate assemblies

`MAGGIC` implements strata-limited multi-sample binning, a computationally efficient approach that can improve MAG recovery while keeping alignment counts tractable for large cohorts. Multi-sample binning aligns reads from multiple samples against each set of assembled contigs, providing cross-sample coverage profiles for binning. As shown by Han *et al.* in a marine short-read dataset, near-complete MAGs represented 41% more species with multi-sample binning than with single-sample binning. [\[PMID 40128535\]](https://pubmed.ncbi.nlm.nih.gov/40128535/)

This differs from **co-assembly**, where reads from multiple samples contribute to the same assembly. The choice of assembly and binning strategy can depend on the study design. [\[PMID 35756038\]](https://pubmed.ncbi.nlm.nih.gov/35756038/)

## How `MAGGIC` selects samples

We consider only samples for which an assembly was generated. As the number of samples increases, aligning reads from every sample to every assembly becomes computationally expensive. For example, with 500 samples and one assembly per sample, we would need 250,000 sample-to-assembly mappings.

To reduce this workload, `MAGGIC` selects a subset of `--strata_size` samples (default 15) and aligns their reads to every assembly, producing `strata_size` × `N` BAM files instead of `N²` when `N` exceeds `strata_size`. `MAGGIC` uses **staggered sampling** to distribute the selected indices uniformly across the full list of samples sorted by identifier.

For `N` available samples and a smaller subset of size `k`, the selected zero-based indices are `floor(i × N / k)` for `i` from `0` to `k - 1`. With 500 samples and `k = 15`, the indices are:

```text
0, 33, 66, 100, 133, 166, 200, 233, 266, 300, 333, 366, 400, 433, 466
```

This can reduce geographic selection bias. In runs where sample IDs encode spatial or temporal information (state prefixes, site codes, collection dates), taking the first `k` samples may concentrate coverage estimates for binning on a single region or collection period.

For example, Qu *et al.* observed that soil bacterial communities on the Qinghai-Tibet Plateau became less similar with increasing geographic distance. [\[PMID 36526178\]](https://pubmed.ncbi.nlm.nih.gov/36526178/) In maritime Antarctic soils, Fuentes-Alburquenque *et al.* identified geographic distance as the primary factor associated with bacterial and archaeal beta diversity. [\[PMID 41620637\]](https://pubmed.ncbi.nlm.nih.gov/41620637/)

## Number of sample-to-assembly mappings

Full comparison requires `N²` mappings. Subset selection requires `N × min(N, k)`, assuming one assembly per sample. The table counts mapping tasks, not elapsed time or total pipeline cost.

| Samples | All versus all | Subset limit of 15 | Ratio of mapping counts |
| ---: | ---: | ---: | ---: |
| 30 | 900 | 450 | 2.0× |
| 50 | 2,500 | 750 | 3.3× |
| 100 | 10,000 | 1,500 | 6.7× |
| 200 | 40,000 | 3,000 | 13.3× |
| 500 | 250,000 | 7,500 | 33.3× |

## Parameters

| Parameter | Default | Meaning |
| --- | --- | --- |
| `--multi_sample_strata` | `true` | Set to `false` for full all-versus-all mapping. |
| `--strata_size` | `15` | Maximum number of read sets used per assembly in subset mode. |

Depending on your study design and available computational resources, you can modify the default number of samples used for binning (`--strata_size 15`) or perform all-versus-all read mapping using `--multi_sample_strata false`.

To change the number of samples used for binning or use all samples, see:

- [Usage examples](Usage-Examples)
- [CLI reference](CLI-Reference)
