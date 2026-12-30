# Numerical study: excess risk in federated differentially private variational quantum learning

Public artifact for the numerical study of the paper

> **Excess risk in federated differentially private variational quantum learning: matching upper and lower bounds**
> Sarfaraj Khan, Jasmine Sultana (Department of Computer Science, Vidyasagar University)

The Lean 4 formal development of the proofs is **not** part of this repository. It is available
from the authors upon reasonable request (sarfaraj.khan.cs@outlook.com) and will be released with
the published version of the paper.

## Contents

| Path | What it is |
|---|---|
| `experiments/` | Dependency-free Python study (standard library only): the two-sided rate on the hard family, the CPU-scale benchmark, shot-noise privacy, non-i.i.d. parties, composition, ablations. Run `python experiments/run_all.py --quick` for a smoke test. |
| `experiments/REPORT.txt` | Generated report with every table and plain-text plot. |
| `experiments/results_v2.json` | Machine-readable results (canonical numbers of the full run). |
| `experiments/figures/` | The six vector figures of the manuscript (`make_figures.py`, needs matplotlib). |
| `analysis/` | Experiment log and analysis (`ANALYSIS.md`, `analysis.tex`). |
| `hardware/iqm/` | IQM Garnet device validation: H4 shot-noise privacy test and H2 expectation-fidelity series (`exp_h*.py`, `iqm_harness.py`, simulator-trained `thetas/`), committed device outputs in `results/`, calibration snapshot `CALIBRATION_2026-12-29.md`, and figures (`make_hardware_figures.py`). Device runs in `results/` carry `is_hardware_result: true`; synthetic-mode outputs are code-path checks only. |
| `kaggle/` | GPU (PyTorch/CUDA) follow-up: batched state-vector simulator with adjoint gradients (`kaggle_gpu_experiments.py`) and the executed pilot outputs in `results/` (CUDA self-test, 20-qubit E2 pilot 8/8 cells, E6b barren sweep to q=20, with checkpoints; Tesla T4, float32). The paper-scale preset has not been run. |

## Reproducing

```bash
python experiments/run_all.py           # full run, ~7-20 min on one core
python experiments/run_all.py --quick   # reduced repetitions (smoke test)
```

**Careful:** `run_all.py` (any mode) overwrites `experiments/REPORT.txt` and
`experiments/results_v2.json`. The canonical numbers are the committed full-run files; restore
them from git after a `--quick` run.

Optional extras: `numpy` and `matplotlib` enable the fast simulator path and the figures;
`pennylane` enables the backend cross-check. The suite runs without any of them.

## License

- Code: Apache License 2.0 (`LICENSE-CODE`)
- Text and documentation: CC BY 4.0 (`LICENSE-TEXT`)
