ChoCallate writes its *published* outputs into the directory specified by `output.directory` (default: `ChoCallate_output`). The exact files present depend on `output.type` and `output.format`.

## Top-level files (always in `outdir`)

These standard Nextflow reports are written directly into `outdir`:

- `pipeline_report.html`: execution report (process runtimes, resource usage)
- `timeline_report.html`: timeline view of pipeline processes
- `trace.txt`: per-process resource usage trace (tabular)

## Consensus outputs

Consensus files are published according to your output settings.

A single merged BCF for all samples (`output.type: "single"` + `output.format: "bcf"` (default)):

```
<outdir>/
└── consensus.bcf
```

A single merged VCF (bgzipped) for all samples (`output.type: "single"` + `output.format: "vcf"`):

```
<outdir>/
└── consensus.vcf.gz
```

One consensus BCF per sample (`output.type: "sample"` + `output.format: "bcf"`):

```
<outdir>/
└── per_sample/
    ├── <sample_id_1>.bcf
    ├── <sample_id_2>.bcf
    └── ...
```

One consensus VCF per sample (`output.type: "sample"` + `output.format: "vcf"`):

```
<outdir>/
└── per_sample/
    ├── <sample_id_1>.vcf.gz
    ├── <sample_id_2>.vcf.gz
    └── ...
```



## Output filtering options

- `output.remove_invariant` (default `true`): removes monomorphic/invariant positions from consensus outputs.
- `output.split_multiallelic` (default `false`): when `output.type` is `single`, keeps multi-allelic sites split instead of rejoining them after merge/filter.



## VCF/BCF header metadata

Consensus outputs include header lines documenting run settings:

- `##tool=ChoCallate <version>`
- `##consensusThreshold=<N>`
- `##multialleleSplit=<true|false>`
- `##noMonomorphic=<true|false>`



## FORMAT and INFO tags

Per-sample and merged consensus files include:

### FORMAT


| Tag  | Description                                                                                                       |
| ---- | ----------------------------------------------------------------------------------------------------------------- |
| `GT` | Genotype                                                                                                          |
| `AD` | Allelic depths for REF and ALT alleles (from BAM pileup; overlapping PE mates counted once for allele assignment) |
| `DP` | Read depth at the site (all covering reads; aligned with `samtools depth` used for the coverage BED)              |




### INFO

Filled with `bcftools +fill-tags` after consensus (and after merge for multi-sample outputs):


| Tag                 | Description                                               |
| ------------------- | --------------------------------------------------------- |
| `NS`                | Number of samples with data                               |
| `AN`                | Total number of alleles in called genotypes               |
| `AC`                | Allele count in genotypes                                 |
| `AC_Hom` / `AC_Het` | Allele counts in homozygous / heterozygous genotypes      |
| `AF`                | Allele frequency                                          |
| `MAF`               | Frequency of the second most common allele                |
| `TYPE`              | Variant type (e.g. SNP, INDEL)                            |
| `F_MISSING`         | Fraction of missing genotypes                             |
| `DP`                | Total read depth summed across samples (`sum(FORMAT/DP)`) |


