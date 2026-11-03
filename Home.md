# ChoCallate

[ChoCallate](https://github.com/alermol/ChoCallate) (Chorus of Callers) is a [Nextflow](https://www.nextflow.io/) pipeline for consensus-based variant calling. It maps FASTQ reads or accepts aligned BAMs, calls variants with bcftools, FreeBayes and GATK, and applies a configurable consensus rule to produce high-confidence SNVs and indels.

This documentation targets ChoCallate 4.1.2.

## Documentation

- [Installing ChoCallate](Installing-ChoCallate)
- [Pipeline overview](Pipeline-Overview)
- [Inputs and reference](Inputs-and-Reference)
- [CLI reference](CLI-Reference)
- [Consensus model](Consensus-Model)
- [Output structure](Output-Structure)
- [Merge strategies and testing](Merge-Strategies-and-Testing)
- [Operations and troubleshooting](Operations-and-Troubleshooting)
- [Testing and CI](Testing)
- [Developer guide](Developer-Guide)

Source code, releases and changelog: [alermol/ChoCallate](https://github.com/alermol/ChoCallate) | [CHANGELOG](https://github.com/alermol/ChoCallate/blob/main/CHANGELOG.md).

## Pipeline at a glance

1. Read mapping with Bowtie2, BWA or Minimap2 (skipped for BAM input).
2. Shared BAM post-processing: mate fixing, sorting, duplicate handling, MAPQ filtering, optional left-alignment and one CSI index.
3. Coverage BED generation with mosdepth, restricted by `include_bed` and `exclude_bed`.
4. Variant calling with the configured callers on shared intervals.
5. Consensus generation over every covered position, with two-stage voting.
6. Optional multi-sample merge and final BCF/VCF export.

## Inputs and outputs

**Inputs:** FASTQ (paired-end, single-end or mixed) or a pre-aligned BAM; a plain or bgzip-compressed reference FASTA; mapper indexes for FASTQ input; optional include/exclude BED files.

**Outputs:** one merged consensus BCF/VCF, one BCF/VCF per sample under `per_sample/`, or both; mapping statistics, `dropped_samples.txt`, and standard Nextflow reports. All covered sites are written by default, including monomorphic positions.

Start with [Installing ChoCallate](Installing-ChoCallate), then configure a run with the [CLI reference](CLI-Reference). See [Output structure](Output-Structure) for the exact files, header metadata and FORMAT/INFO fields.
