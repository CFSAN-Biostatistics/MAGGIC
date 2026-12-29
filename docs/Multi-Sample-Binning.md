## Multi-sample binning with separate assemblies

`MAGGIC` assembles each sample separately. Reads from several samples are then aligned to each assembly. Two contigs may have similar coverage in one sample but very different coverage across the rest of the cohort. Those differences help binners distinguish sequences that might otherwise be grouped together. `VAMB`, for example, combines cross-sample abundance patterns with the frequencies of short DNA sequences. [\[PMID 33398153\]](https://pubmed.ncbi.nlm.nih.gov/33398153/)

This differs from **co-assembly**, where reads from multiple samples contribute to the same assembly. The choice of assembly and binning strategy can depend on the study design. [\[PMID 35756038\]](https://pubmed.ncbi.nlm.nih.gov/35756038/)

In a marine short-read benchmark, Han *et al.* found that near-complete MAGs represented 41% more species with multi-sample binning than with single-sample binning. [\[PMID 40128535\]](https://pubmed.ncbi.nlm.nih.gov/40128535/)

## How `MAGGIC` selects samples

As the number of samples increases, aligning reads from every sample to every assembly becomes computationally expensive. For example, with 500 samples and one assembly per sample, we would need 250,000 sample-to-assembly mappings.

To reduce this workload, `MAGGIC` sorts the samples by identifier and, by default, selects up to 15 evenly spaced samples. In our example, aligning reads from **the same 15 samples** to all 500 assemblies reduces the number of mappings to 7,500 without excluding any assembly from binning. If there are 15 or fewer samples, `MAGGIC` uses them all.

For `N` available samples and a smaller subset of size `k`, the selected zero-based indices are `floor(i × N / k)` for `i` from `0` to `k - 1`. With 500 samples and `k = 15`, the indices are:

```text
0, 33, 66, 100, 133, 166, 200, 233, 266, 300, 333, 366, 400, 433, 466
```

This spreads the selections across the sorted list instead of taking the first 15. It does not use geography, collection dates or biological groups. Even spacing by identifier cannot guarantee that every site, condition or time point is represented.

## Number of sample-to-assembly mappings

Full comparison requires `N²` mappings. Subset selection requires `N × min(N, k)`, assuming one assembly per sample. The table counts mapping tasks, not elapsed time or total pipeline cost.

| Samples | All versus all | Subset limit of 15 | Ratio of mapping counts |
|---:|---:|---:|---:|
| 30 | 900 | 450 | 2.0× |
| 50 | 2,500 | 750 | 3.3× |
| 100 | 10,000 | 1,500 | 6.7× |
| 200 | 40,000 | 3,000 | 13.3× |
| 500 | 250,000 | 7,500 | 33.3× |

## Parameters

| Parameter | Default | Meaning |
|---|---|---|
| `--multi_sample_strata` | `true` | Set to `false` for full all-versus-all mapping. |
| `--strata_size` | `15` | Maximum number of read sets used per assembly in subset mode. |

Fifteen is a computational default, not a demonstrated point at which additional samples cease to help. The [final `CoverM` matrix](Coverage-and-Abundance) is a separate measurement across samples.

To change the number of samples used for binning or use all samples, see:

- [Usage examples](Usage-Examples)
- [CLI reference](CLI-Reference)
