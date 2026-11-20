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
4. Benchmark: `python examples/benchmark/run.py` (error F1 and AUROC)
5. Full suite (optional tests, toy, and any other `examples/*/run.py`): GitHub Action `full-tests.yml` on a published release or `workflow_dispatch`

Required CI is `.github/workflows/required-tests.yml` (mandatory pytest only, conda from `environment.yml`). It runs on every push and every pull request.
