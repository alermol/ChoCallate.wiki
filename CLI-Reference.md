ChoCallate is configured primarily via a Nextflow params YAML file (recommended). Use `ChoCallate/assets/templates/config.yaml` as the template for each run.

# Quick start (recommended)

1) Copy the template:

```
cp ChoCallate/assets/templates/config.yaml my_run.yaml
```

2) Edit `my_run.yaml` and set at least:

| Key | Required | Description |
| --- | --- | --- |
| `samples_tsv` | yes | TSV describing input samples (see below). |
| `reference_genome` | yes | Reference genome FASTA (plain or bgzip-compressed). |
| `cons_threshold` | yes | Minimum number of callers that must agree for a variant to be included in consensus. Must be \(1..N\) where \(N =\) number of `callers`. |
| `outdir` | recommended | Output directory (default in template: `ChoCallate_output`). |

3) Edit additional parameters depending on data you have

| Key | Default (template) | Allowed values | Notes |
| --- | --- | --- | --- |
| `input_format` | `"fastq"` | `"fastq"`, `"bam"` | Describes what `samples_tsv` contains. |
| `reads_type` | `"pe"` | `"pe"`, `"se"`, `"mx"` | `"mx"` is only supported with Bowtie2. |
| `custom_bed` | `null` | path | Restrict coverage/calling to these intervals. |
| `ploidy` | `2` | integer | Affects which callers are valid (see below). |
| `callers` | `"bcftools,gatk,freebayes,snver,vardict"` | comma-separated list | Supported: `bcftools`, `gatk`, `freebayes`, `snver`, `vardict`. |

4) Run:

```
nextflow run main.nf -params-file my_run.yaml
```

# `samples_tsv` format

- If `input_format: "fastq"`:
  - `reads_type: "pe"`: `sample_id <TAB> R1 <TAB> R2`
  - `reads_type: "se"`: `sample_id <TAB> R1`
  - `reads_type: "mx"`: `sample_id <TAB> R1 <TAB> R2 <TAB> U` (supported **only** with `bam_preparation.mapping.mapper: "bowtie2"`)

- If `input_format: "bam"`:
  - `sample_id <TAB> bam_path`

**It is strogly recommended to use absoule paths**

# Ploidy vs callers (validation rules)

- If `ploidy = 2`, allowed callers are: `bcftools,gatk,freebayes,snver,vardict`
- If `ploidy > 2`, allowed callers are: `gatk,freebayes,snver`

If you set `ploidy` to a non-diploid value, make sure to also update `callers` accordingly.

# Mapper settings (when `input_format: "fastq"`)

| Key | Default (template) | Allowed values |
| --- | --- | --- |
| `bam_preparation.mapping.mapper` | `"bowtie2"` | `"bowtie2"`, `"bwa"`, `"minimap2"` |

CPU/forks and `extra_args` for each mapper are configured under `bam_preparation.mapping.*` in the same YAML file.


# Reference Genome Index

When running ChoCallate, the reference genome index files are automatically searched for in the same directory as the reference genome FASTA file you specify.

- Place your reference genome file (e.g., `genome.fa` or `genome.fa.gz`) in a directory.
- Required index files (such as Bowtie2, BWA, or Minimap2 indices) should also be present in this same directory.
- ChoCallate will look for index files matching the reference genome filename.

```
/data/reference/
├── genome.fa.gz
└── genome.fa.gz.[tool-specific extensions]
```


# Output

| Key | Default (template) | Allowed values |
| --- | --- | --- |
| `output.type` | `"sample"` | `"single"`, `"sample"` |
| `output.format` | `"bcf"` | `"bcf"`, `"vcf"` |

`output.type`:

- `sample`: one consensus file per sample.
- `single`: merge all sample consensus outputs into a single file.

# Other parameters available in the template

`ChoCallate/assets/templates/config.yaml` is the authoritative list of supported parameters. This table lists the remaining keys (not already described above) with a general description.

| Parameter (YAML key path) | Description |
| --- | --- |
| `reference_preparation.decompress.bgzip` | Whether to decompress the reference before downstream steps. |
| `reference_preparation.decompress.cpu` | CPU allocation for reference decompression. |
| `reference_preparation.fai_index.cpu` | CPU allocation for FASTA `.fai` indexing. |
| `bam_preparation.mapping.forks` | Parallelism (number of mapping jobs in flight). |
| `bam_preparation.mapping.bowtie2.cpu` | CPU allocation for Bowtie2 mapping. |
| `bam_preparation.mapping.bowtie2.extra_args` | Extra Bowtie2 command-line arguments. |
| `bam_preparation.mapping.bwa.cpu` | CPU allocation for BWA mapping. |
| `bam_preparation.mapping.bwa.extra_args` | Extra BWA command-line arguments. |
| `bam_preparation.mapping.minimap2.cpu` | CPU allocation for Minimap2 mapping. |
| `bam_preparation.mapping.minimap2.extra_args` | Extra Minimap2 command-line arguments. |
| `bam_preparation.filter.cpu` | CPU allocation for BAM filtering. |
| `bam_preparation.filter.forks` | Parallelism for BAM filtering tasks. |
| `bam_preparation.filter.min_map_qual` | Minimum mapping quality threshold. |
| `bam_preparation.filter.samtools.view.extra_args` | Extra `samtools view` arguments for filtering. |
| `bam_preparation.rm_duplicates.enabled` | Enable/disable duplicate removal. |
| `bam_preparation.rm_duplicates.cpu` | CPU allocation for duplicate removal. |
| `bam_preparation.rm_duplicates.forks` | Parallelism for duplicate removal tasks. |
| `bam_preparation.rm_duplicates.extra_args` | Extra arguments for the duplicate removal tool. |
| `bam_preparation.left_align_indels.enabled` | Enable/disable indel left-alignment. |
| `bam_preparation.left_align_indels.cpu` | CPU allocation for indel left-alignment. |
| `bam_preparation.left_align_indels.forks` | Parallelism for indel left-alignment tasks. |
| `bam_preparation.left_align_indels.extra_args` | Extra arguments for indel left-alignment. |
| `coverage.cpu` | CPU allocation for coverage calculation. |
| `coverage.forks` | Parallelism for coverage tasks. |
| `coverage.min_coverage` | Minimum coverage threshold used downstream. |
| `coverage.extra_args.depth` | Extra arguments for coverage depth calculation. |
| `calling.min_base_quality` | Minimum base quality used by callers (global threshold). |
| `calling.min_snp_qual` | Minimum variant quality threshold (global). |
| `calling.bcftools.cpu` | CPU allocation for bcftools. |
| `calling.bcftools.forks` | Parallelism for bcftools tasks. |
| `calling.bcftools.extra_args.call` | Extra `bcftools call` arguments. |
| `calling.bcftools.extra_args.mpileup` | Extra `bcftools mpileup` arguments. |
| `calling.freebayes.cpu` | CPU allocation for FreeBayes. |
| `calling.freebayes.forks` | Parallelism for FreeBayes tasks. |
| `calling.freebayes.extra_args` | Extra FreeBayes arguments. |
| `calling.gatk.cpu` | CPU allocation for GATK. |
| `calling.gatk.forks` | Parallelism for GATK tasks. |
| `calling.gatk.extra_args` | Extra GATK arguments. |
| `calling.vardict.cpu` | CPU allocation for VarDict. |
| `calling.vardict.forks` | Parallelism for VarDict tasks. |
| `calling.vardict.extra_args` | Extra VarDict arguments. |
| `calling.snver.cpu` | CPU allocation for SNVer. |
| `calling.snver.forks` | Parallelism for SNVer tasks. |
| `calling.snver.extra_args` | Extra SNVer arguments. |
| `consensus.cpu` | CPU allocation for consensus generation. |
| `consensus.forks` | Parallelism for consensus tasks. |

# Reports and run artifacts

ChoCallate enables standard Nextflow run artifacts (written into `outdir`):

| File | Description |
| --- | --- |
| `pipeline_report.html` | Nextflow execution report. |
| `timeline_report.html` | Nextflow timeline view. |
| `trace.txt` | Per-process resource usage trace. |
