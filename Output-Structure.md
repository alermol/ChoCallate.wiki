# Output Structure

ChoCallate writes its *published* outputs into the directory specified by `outdir` (default: `ChoCallate_output`). The exact files present depend on `output.type` and `output.format`.

## Top-level files (always in `outdir`)

These standard Nextflow reports are written directly into `outdir`:

- `pipeline_report.html`: execution report (process runtimes, resource usage)
- `timeline_report.html`: timeline view of pipeline processes
- `trace.txt`: per-process resource usage trace (tabular)

## Consensus outputs

Consensus outputs are named `consensus.*` and are published according to your output settings.

### `output.type: "sample"` + `output.format: "bcf"` (default)

One consensus BCF per sample:

```
<outdir>/
└── per_sample/
    ├── <sample_id_1>/
    │   └── consensus.bcf
    ├── <sample_id_2>/
    │   └── consensus.bcf
    └── ...
```

### `output.type: "sample"` + `output.format: "vcf"`

One consensus BCF per sample:

```
<outdir>/
└── per_sample/
    ├── <sample_id_1>/
    │   └── consensus.vcf.gz
    ├── <sample_id_2>/
    │   └── consensus.vcf.gz
    └── ...
```

### `output.type: "single"` + `output.format: "bcf"`

A single merged BCF for all samples:

```
<outdir>/
└── consensus.bcf
```

### `output.type: "single"` + `output.format: "vcf"`

A single merged VCF (bgzipped) for all samples:

```
<outdir>/
└── consensus.vcf.gz
```