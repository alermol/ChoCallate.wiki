ChoCallate is configured via a Nextflow params YAML file. Use `ChoCallate/assets/templates/config.yaml` as the authoritative template.

## Quick start

Copy the template:

```
cp ChoCallate/assets/templates/config.yaml my_run.yaml
```

Edit `my_run.yaml` and set at least:


| Parameter (YAML key path) | Required | Description                                                                                                                              |
| ------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `input.samples_tsv`       | yes      | TSV describing input samples (see below).                                                                                                |
| `input.reference_genome`  | yes      | Reference genome FASTA (plain or bgzip-compressed).                                                                                      |
| `consensus.threshold`     | yes      | Minimum number of callers that must agree for a variant to be included in consensus. Must be 1..N where N = number of `calling.callers`. |


Run:

```
nextflow run main.nf -params-file my_run.yaml
```

## `samples_tsv` format

- If `input.format: "fastq"`:
  - `input.reads_type: "pe"`: `sample_id <TAB> R1 <TAB> R2`
  - `input.reads_type: "se"`: `sample_id <TAB> R1`
  - `input.reads_type: "mx"`: `sample_id <TAB> R1 <TAB> R2 <TAB> U` (supported only with `mapping.mapper: "bowtie2"`)
- If `input.format: "bam"`:
  - `sample_id <TAB> bam_path`

It is strongly recommended to use absolute paths.

## Core parameters


| Parameter (YAML key path) | Default (template)    | Allowed values         | Notes                                                                          |
| ------------------------- | --------------------- | ---------------------- | ------------------------------------------------------------------------------ |
| `input.format`            | `"fastq"`             | `"fastq"`, `"bam"`     | Describes what `input.samples_tsv` contains.                                   |
| `input.reads_type`        | `"pe"`                | `"pe"`, `"se"`, `"mx"` | `"mx"` is supported only with `mapping.mapper: "bowtie2"`.                     |
| `input.custom_bed`        | `null`                | path                   | Restrict coverage/calling to these intervals (BED).                            |
| `output.directory`        | `"ChoCallate_output"` | path                   | Output directory for results and Nextflow reports/artifacts.                   |
| `output.type`             | `"sample"`            | `"single"`, `"sample"` | `sample`: per-sample consensus; `single`: merged consensus across all samples. |
| `output.format`           | `"bcf"`               | `"bcf"`, `"vcf"`       | If `vcf` and `output.type: single`, a gzipped VCF is produced.                 |


## Reference genome handling


| Parameter (YAML key path) | Default (template) | Description                                                                                        |
| ------------------------- | ------------------ | -------------------------------------------------------------------------------------------------- |
| `ref_genome.bgzip`        | `true`             | If true, the pipeline will decompress a bgzip-compressed reference genome before downstream steps. |


Index discovery behavior depends on the chosen mapper (Bowtie2/BWA/Minimap2). Place the mapper index files in the same directiory with the FASTA you provide in `input.reference_genome`.

## Mapping parameters (when `input.format: "fastq"`)


| Parameter (YAML key path) | Default (template) | Allowed values                     | Notes                         |
| ------------------------- | ------------------ | ---------------------------------- | ----------------------------- |
| `mapping.mapper`          | `"bowtie2"`        | `"bowtie2"`, `"bwa"`, `"minimap2"` | Mapper selection.             |
| `mapping.cpu`             | `10`               | integer                            | Threads used by mapping tool. |


## BAM filtering


| Parameter (YAML key path) | Default (template) | Description                                                |
| ------------------------- | ------------------ | ---------------------------------------------------------- |
| `bam_filter.min_map_qual` | `0`                | Minimum mapping quality threshold used by `samtools view`. |


## Optional preprocessing steps


| Parameter (YAML key path)   | Default (template) | Description                                         |
| --------------------------- | ------------------ | --------------------------------------------------- |
| `rmdup.enabled`             | `false`            | If true, remove duplicates (Picard MarkDuplicates). |
| `left_align_indels.enabled` | `true`             | If true, left-align indels (GATK LeftAlignIndels).  |


## Coverage parameters


| Parameter (YAML key path) | Default (template) | Description                                                       |
| ------------------------- | ------------------ | ----------------------------------------------------------------- |
| `coverage.min_coverage`   | `1`                | Minimum per-base depth for inclusion in the derived coverage BED. |


If `input.custom_bed` is set, coverage is restricted to those intervals during coverage BED generation.

## Variant calling parameters


| Parameter (YAML key path)  | Default (template)                        | Description                                                                                  |
| -------------------------- | ----------------------------------------- | -------------------------------------------------------------------------------------------- |
| `ploidy`                   | `2`                                       | Ploidy passed to applicable callers.                                                         |
| `calling.callers`          | `"bcftools,gatk,freebayes,snver,vardict"` | Comma-separated caller list. Supported: `bcftools`, `gatk`, `freebayes`, `snver`, `vardict`. |
| `calling.cpu`              | `4`                                       | Threads used by calling processes (also drives per-interval splitting via GNU parallel).     |
| `calling.min_base_quality` | `0`                                       | Minimum base quality threshold (used by callers that support it).                            |
| `calling.min_snp_qual`     | `0`                                       | Minimum variant QUAL threshold applied via `bcftools filter`.                                |


Caller-specific extra args (as in the template):

- `calling.bcftools.call.extra_args`
- `calling.bcftools.mpileup.extra_args`
- `calling.freebayes.extra_args`
- `calling.gatk.extra_args`
- `calling.snver.extra_args`
- `calling.vardict.extra_args`

## Consensus parameters


| Parameter (YAML key path) | Default (template) | Description                                                                                                              |
| ------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `consensus.threshold`     | `null`             | Required. Minimum number of caller BCFs that must support a variant. It is recommended to be odd in order to avoid ties. |
| `consensus.cpu`           | `4`                | Threads used by consensus generation and related steps.                                                                  |


## Reports and run artifacts

ChoCallate enables standard Nextflow run artifacts written into `output.directory`:


| File                   | Description                       |
| ---------------------- | --------------------------------- |
| `pipeline_report.html` | Nextflow execution report.        |
| `timeline_report.html` | Nextflow timeline view.           |
| `trace.txt`            | Per-process resource usage trace. |


