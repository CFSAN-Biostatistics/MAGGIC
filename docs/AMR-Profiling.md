For AMR gene profiling, `MAGGIC` summarizes `AMRFinderPlus` hits for each refined bin. The summary includes both antimicrobial resistance and stress-response hits. [\[PMID 34135355\]](https://pubmed.ncbi.nlm.nih.gov/34135355/)

## What the columns count

| Column | Interpretation in `maggic-results.tsv` |
|---|---|
| `AMR_Gene_Count` | Number of `AMRFinderPlus` rows with `Type` equal to `AMR` or `STRESS`. This is a hit count, not the number of distinct genes or antibiotics. |
| `AMR_Classes` | Distinct reported `Class` values among those rows, separated by semicolons. |
| `AMR_Genes` | Distinct reported `Element symbol` values among those rows, separated by semicolons. |

For example, if `AMRFinderPlus` reports three qualifying hits for two distinct gene symbols in a bin, `AMR_Gene_Count` is 3, but `AMR_Genes` lists only the two symbols. You can check `Type` in the original `AMRFinderPlus` table to distinguish stress-response hits from antibiotic resistance hits.

A zero count means the supplied file yielded no qualifying hits. A missing file gives `NA`. The lists can be `NA` when no symbols or classes were available, even if a hit was counted.

## Interpreting AMR gene profiles alongside plasmid predictions

An AMR gene hit and a plasmid prediction in the same bin establish **co-occurrence at bin level**. The summary does not show whether the two occur on the same contig, whether the gene is on a plasmid or whether it can transfer. A gene hit alone does not demonstrate expression or a resistance phenotype.

`MultiQC` sums qualifying hits and reports distinct classes across bins. Use the [full results table](Results-Overview) for individual bins and the [AMR plots](MAGGIC-Plots#amr-gene-profiling) for recurring symbols and classes.

To review the database and the evidence for mobile elements, see:

- [`AMRFinderPlus` database](Database-Requirements)
- [Plasmid and virus metrics](Plasmid-Virus-Metrics)
