ChoCallate writes its *published* outputs into the directory specified by `outdir` (default: `ChoCallate_output`). The exact files present depend on `output.type` and `output.format`.

## Top-level files (always in `outdir`)

These standard Nextflow reports are written directly into `outdir`:

- `pipeline_report.html`: execution report (process runtimes, resource usage)
- `timeline_report.html`: timeline view of pipeline processes
- `trace.txt`: per-process resource usage trace (tabular)

## Consensus outputs

Consensus outputs are named `consensus.*` and are published according to your output settings.

One consensus BCF per sample (`output.type: "sample"` + `output.format: "bcf"` (default)):

```
<outdir>/
└── per_sample/
    ├── <sample_id_1>/
    │   └── consensus.bcf
    ├── <sample_id_2>/
    │   └── consensus.bcf
    └── ...
```



One consensus BCF per sample (`output.type: "sample"` + `output.format: "vcf"`):

```
<outdir>/
└── per_sample/
    ├── <sample_id_1>/
    │   └── consensus.vcf.gz
    ├── <sample_id_2>/
    │   └── consensus.vcf.gz
    └── ...
```



A single merged BCF for all samples (`output.type: "single"` + `output.format: "bcf"`):

```
<outdir>/
└── consensus.bcf
```


A single merged VCF (bgzipped) for all samples (`output.type: "single"` + `output.format: "vcf"`):

```
<outdir>/
└── consensus.vcf.gz
```