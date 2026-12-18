# Contracts

Public behaviour of BubbleBlower. Change a row only together with tests.

## Implementation table

| Contract | Implementation |
|----------|----------------|
| Single version source (`VERSION`) | `bubbleblower.__version__` reads `VERSION` in a `src/` checkout and distribution metadata (`importlib.metadata`) in an installed package |
| CLI `--version` and JSON run | `bubbleblower.cli.main` |
| Demo result keys `status`, `ok`, `input_path` (CLI run without a graph) | `bubbleblower.pipeline.run_demo` |
| Conda-only install (`environment.yml`) | env file sets `PYTHONPATH=src` |
| Mandatory pytest on every commit | `pytest -m mandatory` |
| Optional pytest on release or manual dispatch | `pytest` (includes `tests/test_optional.py`; skipped when the heldout CDBG is absent) |
| Required GitHub Action on every push and pull request | `.github/workflows/required-tests.yml` |
| Toy example runs the tool | `examples/toy/run.py` classifies the strain bubble |
| Input graph is a MetaMetro ToCUMG | `bubbleblower.graph.adopt_cfa`, `from_cdbg`, `load_cdbg` |
| A CGT is a view of that ToCUMG | `from_cgt`, `as_cgt`; colours stay off `X` when no features are passed |
| GFA and FASTG loaders | MetaMetro `gfa_to_cfa`, `fastg_to_cfa`, then `cfa_to_cdbg` |
| Bubble detection | `bubbleblower.detect.detect_bubbles` |
| Bayesian posteriors do not edit | `classify_bubble` modes `coverage` and `multimodal` |
| Reversible pop, duplicate, split, merge | `bubbleblower.edits` |
| Global score and greedy search | `bubbleblower.score`, `bubbleblower.search.greedy_search` |
| 50-bubble graph-only benchmark | `bubbleblower.generate.generate_bubble_benchmark` (seed 42) |
| Beam search and MCMC | `bubbleblower.search.beam_search`, `mcmc_search` |
| Output tables and resolved ToCUMG | `bubbleblower.report.write_result` |
| Bootstrap confidence (`--bootstrap B`) writes `bootstrap/{edit,link,contig}_confidence.tsv` and `manifest.yaml` with sequence-derived keys | `bubbleblower.bootstrap.run_bootstrap`, `write_bootstrap`, `cli` |
| `state_scores.tsv` columns `iteration, state_id, score, coverage_score, likelihood_score, topology_penalty, complexity_penalty, colour_score, read_support_score, n_forks, n_bubbles, n_instances`; `n_bubbles` is `len(detect_bubbles(graph))` for that state | `bubbleblower.report`, `bubbleblower.score.Score` |
| Example runners read a MetaMetro bench build under `{root}/data/bench`; `root=` or `$BUBBLEBLOWER_BENCH_ROOT`, else the MetaMetro repository | `bubbleblower.bench_input.ensure_bench`, `load_bench_graph` |
| Read-level graph via MetaMetro | `examples/reads/run.py` adopts `cfa_to_cdbg` |
| AMBER F1 (primary quality metric) | `bubbleblower.evaluate.amber_f1` |
| Colour-aware global score | `bubbleblower.score.score_graph` |
| Graph-only debubblers | `bubbleblower.debubblers` (`kmer_divergence`, `colour_topology`) |
| Pre-generation taxid and no GCN leakage | `CONTRIBUTING.md`, rule `taxon-identity` |
| English docs on public APIs | module and function docstrings |

Unitig ids are assigned by MetaMetro. CFA node ids stay on `unitig.members`.

## Not implemented

| Expected behaviour | Current code |
|--------------------|----------------|
| Merge two bubble or adjacent nodes and union their colours | `merge_adjacent` requires equal colours. `merge_instances` unions colours only for copies of one sequence |
| Split one node and partition its colour (binary 0/1 or a weight in `[0, 1]`) | `split_instance` copies the full colour set onto every piece |
| A launch criterion chooses merge versus split | `coverage` and `multimodal` reweight a pop. The debubblers use fixed thresholds |
| ML launch criterion on a MetaMetro GCN | NumPy GCN and PyG GCN are not called |
| Compare those edits with assembler bubble removal on AMBER F1, contig F1, misassemblies, mismatches, N50, and runtime | Not in the tree. The 50-bubble run reports AMBER F1 on fixture colours |
| Benchmark colours are the taxid assigned before metagenome generation | The 50-bubble colours are CFA fixture labels |
| Edits go through MetaMetro `EditProposal` | Edits allocate unitig records on the existing ToCUMG |


## Wave 4 contracts (0.17.1–0.17.3)

- **Split colour partitioning (`#281`, `0.17.1`):** `edits.split_instance` accepts optional `colour_masks` (binary `0`/`1` masks per split group) or `colour_weights` (per-colour weights in `[0, 1]`, stored on `AssemblyGraph.colour_weights`). `revert` / `restore_split` restores the original unitig `color_ids` and `colour_weights`.
- **Launch criterion (`#235`, `0.17.2`):** `classify.choose_launch_action` returns a `LaunchDecision` (`"merge"`, `"split"`, or `"none"`) used in `greedy_search`, `beam_search`, and `mcmc_search` (recorded on `SearchResult.launch_decisions`).
- **Pre-generation read taxids (`#277`, `0.17.3`):** `bench_input.load_read_taxids` loads `ground_truth/read_to_genome.tsv` for evaluation only and raises `ContractError` when the table is missing; `examples/benchmark/run.py` exposes `--require-read-taxids` / `--read-taxids-from` without feeding `taxon` colours into the graph.
