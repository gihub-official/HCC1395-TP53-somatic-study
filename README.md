# Somatic mutations around TP53 in the HCC1395 breast cancer cell line

A tumour-versus-matched-normal analysis of whole-genome reads in a 1 Mb window around **TP53**
(GRCh38 chr17:7,000,000–8,000,000), done step by step in [Omicsboard Lab](https://lab.omicsboard.com)
as part of the *Cancer Genomics* course.

**Research question:** which somatic mutations does this tumour carry in this region, and what is their likely effect?

## Data

| Sample | What it is | Source |
|---|---|---|
| HCC1395 | Breast cancer cell line (tumour) | SEQC2 somatic reference samples, NCBI |
| HCC1395BL | B-lymphoblastoid line from the same donor (matched normal) | SEQC2 somatic reference samples, NCBI |

Paired-end Illumina whole-genome reads, limited to the 1 Mb window (tumour 336,382 read pairs, normal 302,281),
mapped to chromosome 17 of the UCSC hg38 reference. Both samples are public reference material; no patient data.
The raw reads and alignments are not in this repository (size); the steps below say how to get them.

## What was done

1. Read quality check (FastQC) and trimming (fastp)
2. A small de novo assembly of the tumour reads (SPAdes) checked against the reference (QUAST)
3. Mapping to the reference, then read depth across the window
4. Variant calling in tumour and normal (FreeBayes)
5. Somatic filtering: tumour-side quality gates, then a clean matched normal at every position (checked in the BAM)
6. Effect prediction (SnpEff, GRCh38.110) and ClinVar matching
7. Figures, a mutation table and a short report
8. A check against the published SEQC2 truth set

## Results

| | |
|---|---|
| Raw tumour calls in the window | 2,658 |
| Somatic SNVs after filtering | **8** |
| Somatic indels | 0 (not callable here; see Limitations) |
| Median depth, tumour / normal | 58.9× / 51.9× |

- **The driver:** TP53 c.524G>A, p.Arg175His (chr17:7,675,088, rs28934578), allele fraction 1.000 in the tumour,
  absent from the normal. ClinVar: Pathogenic (expert panel).
- **Uncertain:** SOX15 c.580C>G, p.Gln194Glu, allele fraction 0.755, not in ClinVar: a variant of uncertain significance.
- **Passengers:** six intronic or flanking variants (DNAH2 ×3, near CLEC10A, RPL7AP64, SAT2), SnpEff impact MODIFIER.

**Check against the SEQC2 truth set:** all 8 calls are true somatic variants (0 false calls). Of the 12 true variants in the
window, the 4 not called all have low allele fractions (0.135 or lower in the truth set): the hardest kind of variant to call
from about 60× coverage.

| Figure | File |
|---|---|
| Allele fraction, tumour vs normal | `figures/allele_fraction.png` |
| Read depth across the window | `figures/coverage_chr17.png` |
| Our calls vs the truth set | `figures/validation_vaf.png` |

## Limitations

- One 1 Mb window (~0.03% of the genome): no tumour mutational burden, signatures or genome-wide claims.
- No copy-number analysis, so allele fractions are descriptive only (no purity or clonality estimates).
- One variant caller, no orthogonal validation (the truth-set check above is the only outside check).
- HCC1395 is a cultured cell line; culture-acquired changes may not reflect the original tumour.

## Files

| Path | What it holds |
|---|---|
| `omicsboard-record/` | The full notebook record (every step, its code and its output) as HTML and JSON, and a run manifest with checksums |
| `figures/` | Figures as PNG, SVG and PDF, each with its source data |
| `cloud_tools/` | Reports from the tools (FastQC, fastp, QUAST, SnpEff, ClinVar, mapping statistics) |

## Reproduce it

Open the HTML file in `omicsboard-record/` to read every step with its code and output. The reads are public:
SEQC2 runs `WGS_IL_T_1` (tumour) and `WGS_IL_N_1` (normal) on the NCBI FTP site
(`ReferenceSamples/seqc/Somatic_Mutation_WG/`), sliced to chr17:7,000,000–8,000,000 on GRCh38.

## Credits

Data: the SEQC2 Somatic Mutation Working Group (FDA / NCBI). Analysis: done with Omi in Omicsboard Lab.
