# Bootstrap confidence (`--bootstrap B`)

`bubbleblower.bootstrap` repeats full debubbling across `B` independent replicates with resampling and aggregates confidence for edits, links, and contigs using sequence-derived keys.

## Command

```bash
bubbleblower --cdbg path/to/cdbg --out-dir out \
  --search greedy --bootstrap 20 --bootstrap-axes reads --bootstrap-seed 42 --bootstrap-workers 4
```

Options:
- `--bootstrap B`: number of replicates (`B >= 1`).
- `--bootstrap-axes`: comma-separated subset of `seed`, `namespaces`, `reads` (default: `seed` for `--search mcmc`, `reads` for `greedy`/`beam`; `seed` alone requires `--search mcmc`).
- `--bootstrap-seed`: base seed (`replicate_seeds = [seed + i for i in range(B)]`); identical parameters produce identical tables regardless of `--bootstrap-workers`.
- `--bootstrap-workers`: parallel worker processes (`ProcessPoolExecutor`).
- `--fastq`: optional FASTQ file(s) resampled with replacement via `colour_from_fastq` when `reads` is active (otherwise flow-conserving Poisson coverage resampling is applied).

## Output tables (`<out-dir>/bootstrap/`)

- `edit_confidence.tsv`: `bubble_id`, `edit_type`, `target_signature`, `count`, `replicates`, `confidence` — fraction of replicates accepting the same edit type on the same sequence-signature bubble and target unitig sequence signature.
- `link_confidence.tsv`: `link_key`, `count`, `replicates`, `confidence` — fraction of replicates retaining the canonical junction `(k+1)`-mer (or oriented sequence-hash pair when links carry no overlap).
- `contig_confidence.tsv`: `contig_hash`, `length`, `count`, `replicates`, `confidence` — fraction of replicates producing the same canonical contig SHA-256 hash.
- `manifest.yaml`: `replicates`, `axes`, `search`, `base_seed`, `replicate_seeds`, `workers`, `colourings_used` (`schema_ref: CAM1-110`), and `versions` (`bubbleblower`, `metametro`).

## Synthetic 50-bubble benchmark (`seed=42`, `B=20`)

Measured on `generate_bubble_benchmark(seed=42)` (25 error bubbles, 25 strain bubbles) with `run_bootstrap(graph, replicates=20, axes=("reads",), search="greedy", seed=42, max_iterations=30, workers=4)` (196.15 s):

- **Bootstrap `pop` confidence**: AUROC `0.9800` (mean error `0.8920`, mean strain `0.0000` — zero false-positive strain pops across all 20 replicates)
- **Single-run `Posterior.confidence`**: AUROC `0.0704` (mean error `0.9533`, mean strain `0.9825`, since `max(p_error, p_strain)` is high for both classes)
- **Single-run `Posterior.p_error`**: AUROC `0.9952`
