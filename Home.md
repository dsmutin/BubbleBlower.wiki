# BubbleBlower🫧 <img src="BubbleBlower.png" align="right" width="150" alt="BubbleBlower logo">

Iterative debubbling of a MetaMetro ToCUMG (totally coloured universal metagenomic graph).

The graph is an input. BubbleBlower adopts a ToCUMG from `cfa_to_cdbg` or `load_cdbg`, or binds a coloured graph tensor to that same ToCUMG. It does not assemble unitigs. GFA and MEGAHIT FASTG enter through MetaMetro `gfa_to_cfa` and `fastg_to_cfa`.

Strain variation and sequencing error both appear as bubbles. A colour-aware score keeps an edit only when that score rises.

Repository: https://github.com/dsmutin/BubbleBlower

Version: repository file `VERSION`.

## How it works

```
ToCUMG or CGT bound to that ToCUMG
        ↓
  detect bubbles → Bayesian posterior (no edit)
        ↓
  greedy / beam / MCMC
        ↓
resolved ToCUMG + bubble_results.tsv + edit_history.tsv + state_scores.tsv
```

1. Load a ToCUMG, or the built-in strain bubble. That bubble is a CFA compacted by MetaMetro.
2. Detect bubbles between a shared source and sink.
3. Classify each bubble. `coverage` is a Poisson posterior (`coverage-poisson-1`). `multimodal` adds colour equality, long-read linkage, and k-mer support. Neither posterior edits the graph.
4. Search proposes pops and splits (`search.propose_edits`). An edit is kept only when the score rises. Search is greedy, beam, or MCMC. Same-colour merging lives separately in `debubblers.compact_same_colour` (`edits.merge_adjacent`).
5. Write the resolved ToCUMG and the three tables above.

`kmer_divergence` and `colour_topology` are fixed thresholds. They label a simple bubble as error, variation, or multi, then pop, retain, or split.

## Not in the code

- An iteration is not yet "merge two nodes and union their colours" or "split one node and partition its colour". Adjacent merge requires equal colours. A split copies the full colour set onto every piece.
- There is no binary 0/1 colour mask and no gradual colour weight in `[0, 1]`.
- Nothing chooses merge versus split. The Bayesian posteriors reweight a pop. The two debubblers are thresholds, not a trained model.
- The MetaMetro NumPy GCN and the PyTorch Geometric GCN are not called.
- Those two edits are not compared with assembler bubble removal on AMBER F1, contig F1, misassemblies, mismatches, N50, and runtime.
- The 50-bubble AMBER F1 run uses CFA fixture labels, not the taxid assigned to each read before metagenome generation.
- Accepted edits allocate unitig records on the ToCUMG. They do not use MetaMetro `EditProposal`.

## CLI

```bash
bubbleblower --version
bubbleblower                                   # built-in strain bubble, prints JSON
bubbleblower --cdbg path/to/cdbg --out-dir out --search greedy
```

`--search` is `greedy` (default), `beam`, or `mcmc`; `none` is a deprecated alias for `greedy`. With `--cdbg`, pass either a CDBG directory with `node_coverage.tsv` and `link_coverage.tsv` for every unitig and link, or a MetaMetro bench directory (or its `cdbg/` beside a sibling `../cfa/`) to adopt CFA coverage. Otherwise the CLI stops with a `ValueError`.

`examples/benchmark/run.py --namespace <name>` picks the MetaMetro colouring namespace (default `composition`; `none` drops every colour layer). A missing namespace, or gold `taxon`, raises `ContractError`: one line on stderr, no `metrics.json`, exit 2. A failed quality gate exits 1.

## MetaMetro pin

BubbleBlower is tested against MetaMetro 0.30.8 (`1c78ec9`), pinned in `environment.yml`, `required-tests.yml`, `full-tests.yml`, and CONTRIBUTING.md. MetaMetro is not on PyPI, so `pyproject.toml` declares only numpy, pyyaml, matplotlib, and pillow.

## Pages

- [Contracts](Contracts)
- [Testing](Testing)
- [Bootstrap](Bootstrap) — `--bootstrap B` confidence tables and resampling axes
