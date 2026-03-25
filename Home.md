ChoCallate User Guide
==================
<!--- TOC START -->
Table of Contents
-----------------

- [Summary](#summary)
- [Installation](#installation)

<!--- TOC END -->

Summary
-------
**ChoCallate** (**Cho**rus of **Call**ers) is a high-performance Nextflow pipeline designed for consensus-based variant calling that combines multiple variant callers to produce robust, high-confidence single-nucleotide variants (SNVs) and indels (INDELs). By implementing a consensus-driven approach, ChoCallate combines results from multiple variant callers and applies configurable consensus rules to generate reliable, high-quality variant calls.

Installation
------------
ChoCallate was tested on Linux. Windows and Mac were not tested, but could be no problems since ChoCallate uses Conda environment.

### Installation on Linux using conda

To install the latest ChoCallate version on Linux, follow these steps:

Clone the github repository
```
git clone --depth 1 https://github.com/alermol/ChoCallate.git
```

Set up the conda environment
```
cd ChoCallate
conda env create -y -f environment.yaml
conda activate ChoCallate
```

Perform test run to verify installation (optional)
```
bash run_test.sh
```

Check and clean up test output (optional)
```
bash cleanup.sh
```

### Use the Docker container

Coming soon



Pipeline Architecture
---------------

ChoCallate workflow contains multiple steps which could be configured via CLI parameters at the start of the pipeline.

The main steps of the pipeline are:
1. Preparation of BAM file

    1.1 Mapping reads on reference genome assembly (optional)

    1.2 Filtering resulting BAM file (optional)

    1.3 Deduplication of resulting BAM file (optional)
    
    1.4 Left align indels in resulting BAM file (optional)
2. Variant calling
3. Consensus generation
4. Merging of calling results (optional)
5. Format conversion (BCF to VCF) of calling result (optional)

Mapping of reads could be passed if BAM file was used as input.

### Supported mapping tools

| Tool     | Version |
|--------- | ------- |
| bowtie2  | 2.5.4   |
| bwa      | 0.7.19  |
| minimap2 | 2.30    |

All mappers could process single-end (`--reads_type se`) and paired-end (`--reads_type pe`) reads. 

### Supported variant callers 


| Caller    | Diploid Support | Polyploid Support | Version |
| --------- | --------------- | ----------------- | ------- |
| bcftools  | ✅              | ❌                | 1.22    |
| GATK4     | ✅              | ✅                | 4.6.2.0 |
| FreeBayes | ✅              | ✅                | 1.3.10  |
| SNVer     | ✅              | ✅                | 0.5.3   |
| VarDict   | ✅              | ❌                | 1.8.3   |


### CLI reference

All CLI parameters are grouped hierarchically in logical structure.

There two main profiles: for diploid (`-profile diploid`) and poliploid (`-profile polyploid`) calling. Each of them contains paramters of ploidy and callers used for variant identification.

| Profile   | Ploidy                   | Callers                                    |
| --------- | ------------------------ | ------------------------------------------ |
| Diploid   | 2                        | bcftools, GATK4, Freebayes, SNVer, VarDict |
| Polyploid | null (must be specified) | GATK4, Freebayes, SNVer                    |

#### Top level paramaters

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `--samples_tsv` | ✅ | null    | TSV file with sample information ([more information](#input-tsv-file-format)) |
| `--outdir` | ✅ | null    |  Output directory for results ([more information](#output-structure)) |
| `--reference_genome` | ✅ | null    |  Reference genome in FASTA format (supports gzipped using bgzip) |
| `--cons_threshold` | ✅ | null    |  Number of matching calls for  |


### Input TSV file format

### Utilization of reference genome and index

### Output structure

### Consensus generation
