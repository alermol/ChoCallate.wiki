# Merge strategies and testing

When `output.type` is `"single"` or `"both"`, ChoCallate merges the per-sample consensus BCFs into one multi-sample file in `MERGE_OUTPUTS`. With `"both"`, the same per-sample BCFs are also exported individually under `per_sample/`. `MERGE_OUTPUTS` delegates the merge chain to `bin/merge_outputs.sh`. A single sample bypasses the tree merge; two or more samples use a chunked merge through named FIFOs.

## Merge chain

`bin/merge_outputs.sh` performs the following steps:

1. For one input BCF: optional `SamplesDropped` header patch, then the same invariant/join/fill-tags pipeline and BCF/VCF output.
2. For two or more inputs:
   - index every input BCF in parallel (see below);
   - build the merged `##ChoCallate=` header with `merge_cho_headers.py`;
   - merge with `merge_bcf_tree.py --gvcf` through named pipes;
   - split multi-allelic records with `bcftools norm -m -any`;
   - run `drop_refonly_duplicates.py` to remove a redundant reference-only record at positions where another sample has a real variant and to preserve hom-reference sample values on the surviving split records;
   - apply the invariant filter, the multi-allelic join/split, `bcftools +fill-tags` and the `##ChoCallate=` header;
   - write BCF or bgzip-compressed VCF.
3. `EXPORT_OUTPUT` applies `output.format` and the layout's resolved `remove_invariant` and `split_multiallelic` settings for the final published file (`output.merged` for the merged file, `output.per_sample` for per-sample files).

The internal merged file is always BCF.

## Parallel input indexing

For two or more inputs, `merge_outputs.sh` indexes every BCF before building the merged header. Indexing runs under GNU `parallel` with `-j consensus.cpu`, and each job uses `bcftools index --threads 1 -f --csi`, so the files are indexed concurrently without oversubscribing the task. An exported helper keeps the `--bcftools` path and file names intact even when they contain spaces. `--halt now,fail=1` aborts the merge step on the first indexing failure.

GNU `parallel` is installed by `environment.yaml` and bundled in the Docker image. It is also used by the calling and consensus stages.

## `bcftools merge --gvcf`

Reference positions are represented as gVCF-style `ALT="<*>"` records. Merging with `--gvcf` lets `bcftools` map a hom-reference sample's non-reference depth onto another sample's real ALT, so `FORMAT/AD` is not fabricated as zero. `drop_refonly_duplicates.py` removes the reference-only record that the split leaves at a variant position while keeping genuine monomorphic sites.

The merged output uses `output.merged.remove_invariant`, which inherits `output.remove_invariant` when `null`. With the default `false`, the merged output keeps monomorphic sites; `true` drops reference-only records at export.

## Multi-allelic output

The internal merge always splits multi-allelic records so each ALT is represented separately. At export:

- `output.merged.split_multiallelic: false` (the default, inherited from `output.split_multiallelic`) re-joins ALT records at the same position with `bcftools norm -m +any`.
- `output.merged.split_multiallelic: true` keeps one record per ALT.

## Chunked pipe merge

For two or more samples, inputs are merged in two levels. Chunk outputs stream through named FIFOs instead of temporary BCF files on disk.

1. Split the input list into `min(N, consensus.cpu)` roughly equal groups, where N is the sample count.
2. Run one chunk merge per group. A one-file group uses `bcftools view`; a larger group uses `bcftools merge --gvcf`.
3. Merge the FIFOs with a final `bcftools merge --gvcf`.
4. Stream the result through normalization, reference-only duplicate removal, filtering, tag filling and export.

### Resource profile

| Resource | Count |
| --- | --- |
| Chunk merge jobs | `min(N, consensus.cpu)` |
| Final merge job | 1 |
| Named pipes (FIFOs) | `min(N, consensus.cpu)` |
| Peak concurrent merges | `min(N, consensus.cpu) + 1` |

## Open-file limit

Before the first task, the pipeline checks the soft open-file limit when `output.type` is `"single"` or `"both"`. The required descriptor count is computed from the sample count N and `consensus.cpu` P:

```text
chunks         = min(max(P, 1), N)
largest_chunk  = ceil(N / chunks)
required_fds   = max(largest_chunk * 2, chunks) + 64
```

If the current soft limit is lower, the run aborts with the required `ulimit -n` value and a suggestion to lower `consensus.cpu`.

Examples at P = 8:

| Samples (N) | Chunks | Largest chunk | Required FDs |
| --- | --- | --- | --- |
| 10 | 8 | 2 | 72 |
| 50 | 8 | 7 | 78 |
| 100 | 8 | 13 | 90 |
| 500 | 8 | 63 | 190 |

Check and raise the limit in the shell or job script:

```bash
ulimit -n
ulimit -n 4096
```

The merge also starts child processes, so the job's process limit (`ulimit -u`) must be high enough for the chunk merges and the final merge. On shared clusters, set limits in the job script, container runtime or system configuration.

## Historical benchmarks

The following numbers were measured before the 4.0.0 `--gvcf` merge changes and are retained as an architectural reference. Re-measure on your own data and current version.

### Identity check

Fifty samples with `consensus.cpu: 8` and about 4.7 GB of input BCFs were compared against a single-pass flat `bcftools merge -m all` with the same post-processing:

| | Flat reference | Chunked pipes |
| --- | --- | --- |
| Variants | 220,573 | 220,573 |
| `bcftools isec` | 0 only in flat | 0 only in pipes |

### Performance

Includes post-merge normalization, filtering and sorting.

| Method | Wall time | Peak RAM | Temp disk | Variants |
| --- | --- | --- | --- | --- |
| Flat reference | 312 s | 371 MB | — | 220,573 |
| Chunked pipes | 217 s | 228 MB | ~8 MB | 220,573 |

At N <= `consensus.cpu`, chunked merge was about 1-2% slower than flat. At N = 50 it was about 30% faster with lower RAM and minimal temporary disk.

## Testing

The merge chain is exercised by `tests/python/test_merge_outputs.py` and by the `MERGE_OUTPUTS` nf-test module. See [Testing and CI](Testing) for the full test and lint commands.
