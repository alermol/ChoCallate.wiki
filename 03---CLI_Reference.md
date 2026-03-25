### CLI reference

ChoCallate groups CLI parameters hierarchically. Nested parameters are passed using dot-notation, for example: `--bam_preparation.mapping.mapper bwa`.

#### Profiles

ChoCallate currently supports two main profiles that set `ploidy` and the default set of `callers`.


| Profile   | Nextflow flag        | `params.ploidy` default | `params.callers` default                |
| --------- | -------------------- | ----------------------- | --------------------------------------- |
| Diploid   | `-profile diploid`   | 2                       | `bcftools,gatk,freebayes,snver,vardict` |
| Polyploid | `-profile polyploid` | null                    | `gatk,freebayes,snver`                  |


If you use `-profile polyploid`, you must also provide `--ploidy` explicitly (because the profile default is `null`).

#### Required parameters


| Parameter            | Default | Description                                                                                                   |
| -------------------- | ------- | ------------------------------------------------------------------------------------------------------------- |
| `--samples_tsv`      | null    | TSV file describing input samples.                                                                            |
| `--outdir`           | null    | Absolute path to output directory.                                                                            |
| `--reference_genome` | null    | Reference genome FASTA (plain or bgzip-compressed).                                                      |
| `--cons_threshold`   | null    | Consensus threshold: minimum number of callers that must agree for a variant to be included in the consensus. |


#### Input parameters


| Parameter        | Default           | Allowed values       | Description                                                                                                                                                                             |
| ---------------- | ----------------- | -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `--custom_bed`   | null              | path                 | Optional BED intervals to restrict processing/calling.                                                                                                                                  |
| `--input_format` | `fastq`           | `fastq`, `bam`       | Input type described in `--samples_tsv`.                                                                                                                                                |
| `--reads_type`   | `pe`              | `pe`, `se`, `mx`     | Paired-end (`pe`), single-end (`se`) or mixed paired-end and single-end (`mx`) reads (used when `--input_format fastq`). Mixed reads processing are available only for `bowtie2` mapper |
| `--ploidy`       | profile-dependent | integer              | Ploidy for variant calling. In `-profile diploid` it defaults to 2; in `-profile polyploid` it must be set by the user.                                                                 |
| `--callers`      | profile-dependent | comma-separated list | Variant callers to run. Supported values in config: `bcftools`, `gatk`, `freebayes`, `snver`, `vardict`.                                                                                |


#### Reference preparation parameters


| Parameter                                  | Default | Description                                                 |
| ------------------------------------------ | ------- | ----------------------------------------------------------- |
| `--reference_preparation.decompress.bgzip` | `false` | Decompress reference using `bgzip` before downstream steps. |
| `--reference_preparation.decompress.cpu`   | 1       | CPUs for reference decompression.                           |
| `--reference_preparation.fai_index.cpu`    | 1       | CPUs for FASTA `.fai` indexing.                             |


#### BAM preparation parameters

##### Mapping

**Common paramaters**


| Parameter                          | Default   | Description                                                                                |
| ---------------------------------- | --------- | ------------------------------------------------------------------------------------------ |
| `--bam_preparation.mapping.mapper` | `bowtie2` | Mapper to use when mapping is required. Supported in config: `bowtie2`, `bwa`, `minimap2`. |
| `--bam_preparation.mapping.forks`  | 1         | Parallelism for mapping tasks.                                                             |


**Bowtie2 paramaters**


| Parameter                                      | Default       | Description                           |
| ---------------------------------------------- | ------------- | ------------------------------------- |
| `--bam_preparation.mapping.bowtie2.cpu`        | 10            | CPUs for Bowtie2.                     |
| `--bam_preparation.mapping.bowtie2.extra_args` | `"--no-unal"` | Extra Bowtie2 command-line arguments. |


> All extra arguments passes into command as is. Extra arguments must be passed in quotes.

**BWA paramaters**


| Parameter                                  | Default | Description                       |
| ------------------------------------------ | ------- | --------------------------------- |
| `--bam_preparation.mapping.bwa.cpu`        | 10      | CPUs for BWA.                     |
| `--bam_preparation.mapping.bwa.extra_args` | `""`    | Extra BWA command-line arguments. |


**Minimap2 paramaters**


| Parameter                                       | Default | Description                            |
| ----------------------------------------------- | ------- | -------------------------------------- |
| `--bam_preparation.mapping.minimap2.cpu`        | 10      | CPUs for minimap2.                     |
| `--bam_preparation.mapping.minimap2.extra_args` | `""`    | Extra minimap2 command-line arguments. |


##### BAM Filtering


| Parameter                                           | Default  | Description                        |
| --------------------------------------------------- | -------- | ---------------------------------- |
| `--bam_preparation.filter.cpu`                      | 1        | CPUs for filtering.                |
| `--bam_preparation.filter.forks`                    | 1        | Parallelism for filtering tasks.   |
| `--bam_preparation.filter.min_map_qual`             | 0        | Minimum mapping quality threshold. |
| `--bam_preparation.filter.samtools.view.extra_args` | `"-F 4"` | Extra `samtools view` arguments.   |


##### Duplicate removal


| Parameter                                    | Default                                                     | Description                                     |
| -------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------- |
| `--bam_preparation.rm_duplicates.enabled`    | `false`                                                     | Enable duplicate removal.                       |
| `--bam_preparation.rm_duplicates.cpu`        | 1                                                           | CPUs for duplicate removal.                     |
| `--bam_preparation.rm_duplicates.forks`      | 1                                                           | Parallelism for duplicate removal tasks.        |
| `--bam_preparation.rm_duplicates.extra_args` | `"--VALIDATION_STRINGENCY SILENT --REMOVE_DUPLICATES true"` | Extra arguments for the duplicate removal tool. |


##### Left-align indels


| Parameter                                        | Default | Description                                 |
| ------------------------------------------------ | ------- | ------------------------------------------- |
| `--bam_preparation.left_align_indels.enabled`    | `true`  | Enable indel left-alignment.                |
| `--bam_preparation.left_align_indels.cpu`        | 1       | CPUs for indel left-alignment.              |
| `--bam_preparation.left_align_indels.forks`      | 1       | Parallelism for indel left-alignment tasks. |
| `--bam_preparation.left_align_indels.extra_args` | `""`   | Extra arguments for indel left-alignment.   |


#### Coverage parameters


| Parameter                     | Default | Description                                     |
| ----------------------------- | ------- | ----------------------------------------------- |
| `--coverage.cpu`              | 1       | CPUs for coverage calculation.                  |
| `--coverage.forks`            | 1       | Parallelism for coverage tasks.                 |
| `--coverage.min_coverage`     | 1       | Minimum coverage threshold.                     |
| `--coverage.extra_args.depth` | `"-J"`    | Extra arguments for coverage depth calculation. |


#### Variant calling parameters

##### Global calling thresholds


| Parameter                    | Default | Description                                               |
| ---------------------------- | ------- | --------------------------------------------------------- |
| `--calling.min_base_quality` | 0       | Minimum base quality used by callers.  |
| `--calling.min_snp_qual`     | 0       | Minimum variant quality threshold. |


##### BCFtools


| Parameter                               | Default                                 | Description                             |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| `--calling.bcftools.cpu`                | 4                                       | CPUs for bcftools calling.              |
| `--calling.bcftools.forks`              | 1                                       | Parallelism for bcftools calling tasks. |
| `--calling.bcftools.extra_args.call`    | `"--multiallelic-caller --variants-only"` | Extra `bcftools call` arguments.        |
| `--calling.bcftools.extra_args.mpileup` | `"--count-orphans --max-depth 250"`       | Extra `bcftools mpileup` arguments.     |


##### FreeBayes


| Parameter                        | Default                                                                                                                                                                                    | Description                      |
| -------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------- |
| `--calling.freebayes.cpu`        | 4                                                                                                                                                                                          | CPUs for FreeBayes.              |
| `--calling.freebayes.forks`      | 1                                                                                                                                                                                          | Parallelism for FreeBayes tasks. |
| `--calling.freebayes.extra_args` | `"--use-best-n-alleles 4 --hwe-priors-off --no-population-priors --allele-balance-priors-off --haplotype-length -1 --throw-away-complex-obs --no-partial-observations --limit-coverage 250"` | Extra FreeBayes arguments.       |


##### GATK


| Parameter                   | Default                                                                                                                                 | Description                 |
| --------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| `--calling.gatk.cpu`        | 4                                                                                                                                       | CPUs for GATK.              |
| `--calling.gatk.forks`      | 1                                                                                                                                       | Parallelism for GATK tasks. |
| `--calling.gatk.extra_args` | `"--do-not-run-physical-phasing true --smith-waterman FASTEST_AVAILABLE --create-output-variant-index false --native-pair-hmm-threads 1"` | Extra GATK arguments.       |


##### VarDict


| Parameter                      | Default       | Description                    |
| ------------------------------ | ------------- | ------------------------------ |
| `--calling.vardict.cpu`        | 4             | CPUs for VarDict.              |
| `--calling.vardict.forks`      | 1             | Parallelism for VarDict tasks. |
| `--calling.vardict.extra_args` | `"--nosv -k 0"` | Extra VarDict arguments.       |


##### SNVer


| Parameter                    | Default   | Description                  |
| ---------------------------- | --------- | ---------------------------- |
| `--calling.snver.cpu`        | 4         | CPUs for SNVer.              |
| `--calling.snver.forks`      | 1         | Parallelism for SNVer tasks. |
| `--calling.snver.extra_args` | `"-p 0.01"` | Extra SNVer arguments.       |


#### Consensus parameters


| Parameter           | Default | Description                      |
| ------------------- | ------- | -------------------------------- |
| `--consensus.cpu`   | 4       | CPUs for consensus generation.   |
| `--consensus.forks` | 1       | Parallelism for consensus tasks. |


#### Output parameters


| Parameter         | Default  | Allowed values     | Description                                                             |
| ----------------- | -------- | ------------------ | ----------------------------------------------------------------------- |
| `--output.type`   | `single` | `single`, `sample` | `single`: one file for all samples; `sample`: separate file per sample. |
| `--output.format` | `bcf`    | `bcf`, `vcf`       | Output variant file format.                                             |


#### Reports and run artifacts

ChoCallate enables standard Nextflow run artifacts (written into `--outdir`):


| File                   | Description                       |
| ---------------------- | --------------------------------- |
| `pipeline_report.html` | Nextflow execution report.        |
| `timeline_report.html` | Nextflow timeline view.           |
| `trace.txt`            | Per-process resource usage trace. |


#### Examples

Diploid run (defaults to all diploid callers):

```
nextflow run main.nf -profile diploid \
  --samples_tsv samples.tsv \
  --reference_genome ref.fa.gz \
  --outdir results \
  --cons_threshold 3
```

Polyploid run (explicit `--ploidy` required):

```
nextflow run main.nf -profile polyploid \
  --samples_tsv samples.tsv \
  --reference_genome ref.fa.gz \
  --outdir results \
  --ploidy 6 \
  --cons_threshold 2
```

Override callers and mapper:

```
nextflow run main.nf -profile diploid \
  --samples_tsv samples.tsv \
  --reference_genome ref.fa.gz \
  --outdir results \
  --cons_threshold 2 \
  --callers gatk,freebayes \
  --bam_preparation.mapping.mapper bwa
```