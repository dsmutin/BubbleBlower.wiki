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
| Compare those edits with assembler bubble removal on AMBER F1, contig F1, misassemblies, mismatches, N50, and runtime | Not in the tree. The 50-bubble run reports AMBER F1 on fixture colours |
| Benchmark colours are the taxid assigned before metagenome generation | The 50-bubble colours are CFA fixture labels |


## Wave 4 contracts (0.17.1–0.17.6)

- **Split colour partitioning (`#281`, `0.17.1`):** `edits.split_instance` accepts optional `colour_masks` (binary `0`/`1` masks per split group) or `colour_weights` (per-colour weights in `[0, 1]`, stored on `AssemblyGraph.colour_weights`). `revert` / `restore_split` restores the original unitig `color_ids` and `colour_weights`.
- **Launch criterion (`#235`, `0.17.2`, `0.17.5`):** `classify.choose_launch_action` returns a `LaunchDecision` (`"merge"`, `"split"`, or `"none"`) that gates `search.propose_edits` in `greedy_search`, `beam_search`, and `mcmc_search` (`"merge"` proposes only `pop`, `"split"` proposes only colour-masked `split`, `"none"` proposes no edits).
- **Pre-generation read taxids (`#277`, `0.17.3`, `0.17.6`):** `bench_input.load_read_taxids` strictly validates `ground_truth/read_to_genome.tsv` (raising `ContractError` when missing, empty, blank, or containing duplicate `read_id`s), and `bench_input.read_taxid_colours` derives evaluation-only per-unitig genome taxids for read-level benches (`examples/reads/run.py`, `--require-read-taxids` / `--read-taxids-from` in `examples/benchmark/run.py`) without injecting `taxon` into input colours. Full default enforcement on `examples/benchmark/run.py` waits on a read-level 50-bubble bench with `read_to_genome.tsv` in MetaMetro.
- **ML launch criterion on CGT (`#287`, `0.18.0`, `0.18.1`):** `ml_launch.build_launch_cgt` builds a target-leak-free `Cgt` (stripping gold namespaces `taxon`, `truth`, `gold`, `target`, `expected_action`, `ground_truth`, `reference`, `genome_label`, `species`, `taxid`, plus caller `gold_namespaces`, from `X_node`, `X_edge`, and CGT colour channels, checked by `metametro.bench.leakage.assert_cgt_no_target_leak`) and leaves `cgt.node_labels` empty at inference. `ml_launch.train_launch_gcn` trains a `LaunchGcnModel` on labelled training CGTs (feature scaling fitted on training graphs only); `save_launch_gcn` / `load_launch_gcn` store it as JSON. `ml_launch.classify_bubbles_gcn` loads the pretrained `data/launch_gcn_v1.json` (NumPy backend) and runs `infer_launch_gcn`, a forward pass with frozen weights that never trains and never reads `cgt.node_labels`. The NumPy model aggregates self, outgoing and incoming neighbours, and incident `X_edge`; the PyG backend uses two `GCNConv` layers and needs `torch` and `torch_geometric`. Wired into `greedy_search`, `beam_search`, and `mcmc_search` via `mode='gcn'`, `'gcn_numpy'`, and `'gcn_pyg'` (optional `ml_model`). `python -m bubbleblower.train_ml_launch` retrains the checkpoint and writes `data/launch_gcn_v1_metrics.json` (train and held-out accuracy, macro-F1, per-class scores, confusion matrices).
- **MetaMetro `EditProposal` routing (`#299`, `0.20.0`):** `edits.pop_branch`, `edits.cut_link`, `edits.merge_adjacent`, `edits.merge_instances`, `edits.split_instance`, and `edits.split_unitig_boundary` construct MetaMetro `EditProposal` objects (`source="bubbleblower"`, `proposal_id == edit.edit_id`), apply them via `metametro.edits.apply_edit_proposal`, record `cdbg.metadata["edit_provenance"]`, and store the proposal on `Edit.proposal`. MetaMetro 0.37.0 exceptions: (1) MetaMetro 0.37.0 has no `duplicate_unitig` operation, so `duplicate_instance` and repeat-copy allocation inside `split_instance` still allocate cloned unitig records locally while `split_instance` routes instance removal and link reattachment through `EditProposal` (restoring original `link_id`s after `apply_edit_proposal` to preserve `read_support` and carried CFA edge annotations, so `metametro.edits.validate_edit_application` holds on the raw `apply_edit_proposal` output before post-split `link_id` restoration); (2) non-forward (`orientation != "++"`) de Bruijn links and empty-id (`""`) reverse twins are handled alongside `apply_edit_proposal`. `edits.revert` restores the exact pre-edit graph signature, annotations with per-layer provenance, `graph_id`, `compaction`, and `edit_provenance` for all edit types (including `duplicate_instance`).
