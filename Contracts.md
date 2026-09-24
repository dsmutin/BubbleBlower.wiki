# Contracts

Public behaviour of BubbleBlower. Change a row only together with tests.

## Implementation table

| Contract | Implementation |
|----------|----------------|
| Single version source (`VERSION`) | `bubbleblower.__version__` reads `VERSION` |
| CLI `--version` and JSON run | `bubbleblower.cli.main` |
| Pipeline result keys `status`, `ok`, `input_path` | `bubbleblower.baseline.run_pipeline` |
| Conda-only install (`environment.yml`) | env file sets `PYTHONPATH=src` |
| Mandatory pytest on every commit | `pytest -m mandatory` |
| Optional pytest on release or manual dispatch | `pytest` (includes `tests/test_optional.py`; skipped when the heldout CDBG is absent) |
| Required GitHub Action on every push and pull request | `.github/workflows/required-tests.yml` |
| Toy example runs the tool | `examples/toy/run.py` classifies the strain bubble |
| Bubble detection | `bubbleblower.detect.detect_bubbles` |
| Coverage classifier does not edit | `bubbleblower.classify.classify_bubble` |
| Reversible pop, duplicate, split, merge | `bubbleblower.edits` |
| Global score and greedy search | `bubbleblower.score`, `bubbleblower.search.greedy_search` |
| 50-bubble graph-only benchmark | `bubbleblower.generate.generate_bubble_benchmark` |
| Beam search and MCMC | `bubbleblower.search.beam_search`, `mcmc_search` |
| Output tables and resolved CDBG | `bubbleblower.report.write_result` |
| Read-level graph via MetaMetro | `examples/reads/run.py` |
| AMBER F1 (primary quality metric) | `bubbleblower.evaluate.amber_f1` |
| Colour-aware global score | `bubbleblower.score.score_graph` |
| Graph-only debubblers | `bubbleblower.debubblers` (`kmer_divergence`, `colour_topology`) |
| English docs on public APIs | module and function docstrings |
