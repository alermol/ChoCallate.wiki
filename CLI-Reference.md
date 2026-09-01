ChoCallate is configured via a Nextflow params YAML file. Use `assets/templates/config.yaml`.

## Quick start

Copy the template:

```
cp assets/templates/config.yaml my_run.yaml
```

Edit `my_run.yaml` and set at least:


| Parameter (YAML key path) | Required | Description                                                                                                                              |
| ------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `input.samples_tsv`       | yes      | TSV describing input samples (see below).                                                                                                |
| `input.reference_genome`  | yes      | Reference genome FASTA (plain or bgzip-compressed).                                                                                      |
| `input.reference_index_dir` | yes    | Directory containing reference genome indexes required by the selected mapper/callers.                                                  |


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
| `input.include_bed`       | `null`                | path                   | If set, restricts coverage BED generation and variant calling to these intervals (BED). |
| `input.exclude_bed`       | `null`                | path                   | If set, excludes these intervals (BED) from the derived coverage BED (and therefore from variant calling). |
| `output.directory`        | `"ChoCallate_output"` | path                   | Output directory for results and Nextflow reports/artifacts.                   |
| `output.type`             | `"single"`            | `"single"`, `"sample"` | `single`: merged consensus across all samples; `sample`: per-sample consensus. |
| `output.format`           | `"bcf"`               | `"bcf"`, `"vcf"`       | If `vcf` and `output.type: single`, a gzipped VCF is produced.                 |
| `output.remove_invariant` | `true`                | boolean                | If true, drops monomorphic (invariant) positions from consensus outputs to reduce file size. Applies to both `sample` and `single` output types. |
| `output.split_multiallelic` | `false`             | boolean                | If true, keeps multi-allelic sites split in multi-sample (`output.type: "single"`) outputs. If false, alleles are rejoined after filtering. |


## Reference genome handling


| Parameter (YAML key path) | Default (template) | Description                                                                                        |
| ------------------------- | ------------------ | -------------------------------------------------------------------------------------------------- |
| `ref_genome.bgzip`        | `true`             | If true, the pipeline will decompress a bgzip-compressed reference genome before downstream steps. |


Index discovery behavior depends on the chosen mapper (Bowtie2/BWA/Minimap2). Place the mapper index files in the same directiory with the FASTA you provide in `input.reference_genome`.

## Mapping parameters (when `input.format: "fastq"`)


| Parameter (YAML key path) | Default (template) | Allowed values                     | Notes                         |
| ------------------------- | ------------------ | ---------------------------------- | ----------------------------- |
| `mapping.mapper`          | `"bowtie2"`        | `"bowtie2"`, `"bwa"`, `"minimap2"` | Mapper selection.             |
| `mapping.extra_args`      | `""`               | string                             | Extra arguments passed to the selected mapper. |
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
| `coverage.min_coverage`   | `2`                | Minimum per-base depth for inclusion in the derived coverage BED. |


During coverage BED generation:

- If `input.include_bed` is set, coverage calculation is restricted to those intervals.
- If `input.exclude_bed` is set, those intervals are subtracted from the derived coverage BED after applying `coverage.min_coverage`.

## Variant calling parameters


| Parameter (YAML key path)  | Default (template)          | Description                                                                          |
| -------------------------- | --------------------------- | ------------------------------------------------------------------------------------ |
| `calling.callers`          | `"bcftools,gatk,freebayes"` | Comma-separated caller list. Supported in template: `bcftools`, `gatk`, `freebayes`. |
| `calling.cpu`              | `4`                         | Threads used by calling processes.                                                   |
| `calling.min_snp_qual`     | `20`                        | Minimum variant QUAL threshold applied via `bcftools filter`.                        |


Caller-specific extra args (as in the template):

- `calling.bcftools.call.extra_args`
- `calling.bcftools.mpileup.extra_args`
- `calling.freebayes.extra_args`
- `calling.gatk.extra_args`

## Consensus parameters


| Parameter (YAML key path) | Default (template) | Description                                                                                                              |
| ------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `consensus.threshold`     | `2`                | Minimum number of caller BCFs that must support a variant.          |
| `consensus.cpu`           | `4`                | Threads for consensus generation and final merge threads. |

For multi-sample merge behavior (chunked pipe merge, benchmarks, and `ulimit`), see [Merge strategies and testing](Merge-Strategies-and-Testing).

## Reports and run artifacts

ChoCallate enables standard Nextflow run artifacts written into `output.directory`:


| File                   | Description                       |
| ---------------------- | --------------------------------- |
| `pipeline_report.html` | Nextflow execution report.        |
| `timeline_report.html` | Nextflow timeline view.           |
| `trace.txt`            | Per-process resource usage trace. |


