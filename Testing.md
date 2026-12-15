# Testing

## Test data

| Path | Role |
|------|------|
| `examples/toy/data/` | strain-bubble JSON from `run.py` |
| `examples/benchmark/data/` | 50-bubble ground truth; AMBER F1 for classify and resolve |
| `examples/error/data/` | resolved error bubble; score rises; CFA member `E` is removed |
| `examples/reads/data/` | MetaMetro reads and the compacted ToCUMG. That graph has no simple bubble |
| `examples/half/` | close-strain assembly comparison; local only. `examples/half/data` keeps its metrics JSONs in git |
| `tests/` | contract tests; fixture graphs are CFA records compacted by MetaMetro |

The toy, benchmark, error, and reads `data/` folders are written by each `run.py` and are not tracked in git. Do not invent datasets. Optional coverage of an external heldout CDBG lives in `tests/test_optional.py` and is skipped when that directory is absent.

## Integrative testing

1. Mandatory unit and contract tests: `pytest -m mandatory`
2. CLI write path: `tests/test_integration.py`
3. Toy: `python examples/toy/run.py` (strain bubble, `decision=strain`)
4. Benchmark: `python examples/benchmark/run.py` (AMBER F1, AUROC, delta_score; `--namespace` as on [Home](Home)); exit 2 on `ContractError`, 1 on a failed gate
5. Error: `python examples/error/run.py` (score rises; CFA member `E` is removed)
6. Reads: `python examples/reads/run.py` (MetaMetro reads to a ToCUMG with no simple bubble)
7. Install: `tests/test_install.py` pip-installs the package with `--target` and checks that `--version` matches `VERSION`
8. Full suite (optional tests plus toy, error, reads, and benchmark examples): GitHub Action `full-tests.yml` on a published release or `workflow_dispatch`, with MetaMetro 0.25.20 (`d880e87`)

`examples/half/run.py` is not run in CI. It needs local inputs under `examples/half/work/close/` and minimap2 from `MINIMAP2` or `PATH`; without them it lists what is missing and exits 2.

Required CI is `.github/workflows/required-tests.yml` (mandatory pytest only, conda from `environment.yml`). It runs on every push and every pull request.
