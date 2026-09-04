[ChoCallate](https://github.com/alermol/ChoCallate) (Chorus of Callers) is a [Nextflow](https://www.nextflow.io/) pipeline for consensus-based variant calling. It combines results from multiple variant callers and applies configurable consensus rules to produce high-confidence SNVs and indels.

## What you provide

- **Reads**: FASTQs, or a pre-aligned BAM (if you provide a BAM, read mapping is skipped)
- **Reference genome**: FASTA (plus any indexes required by the selected tools)

<p align="center">
    <img src="https://github.com/alermol/ChoCallate/blob/main/res/scheme.svg" width="40%">
</p>

## What you get

- **Consensus variant calls**: BCF and/or VCF (depending on options), with `FORMAT/GT`, `AD`, `DP` and site-level `INFO` annotations (`AN`, `AC`, `AF`, `NS`, depth totals, etc.)
- **Optional post-processing**: remove monomorphic sites (`output.remove_invariant`) and/or keep multi-allelic sites split in multi-sample outputs (`output.split_multiallelic`)
- **Reports and logs**: per-step outputs for troubleshooting

## Workflow overview

- (Optional) Read mapping
- BAM preprocessing: filtering, (optional) duplicate marking, (optional) indel left-alignment
- Variant calling with multiple callers
- Consensus generation
- (Optional) Merge of per-sample outputs into one multi-sample file (`output.type: "single"`) via chunked pipe merge — see [Merge strategies and testing](Merge-Strategies-and-Testing)
- (Optional) Convert BCF → VCF