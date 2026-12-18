# Delusional Bezoar Goat Optimizer (DBGO)

Code, data and results for the paper **"Delusional Bezoar Goat Optimizer: A Metaheuristic Combining Local Steps with Archive-Anchored Leaps"** [citation to be added after publication].

DBGO is a population-based metaheuristic for continuous optimization on the unit cube. Every move merges two unevaluated destinations into one trial point that is evaluated once: a **near** destination (Normal jump around the current point) and a **far** destination (Cauchy jump around an anchor drawn from an archive of the best distinct solutions). The merge is a precision-weighted fusion of the two estimates. Step sizes shrink with an evaluation-indexed temperature, which also drives an annealing-style acceptance rule. The method is inspired by the bezoar goat (*Capra aegagrus*), which moves in short steps and occasionally leaps to a distant ledge. The biological description is a source of terminology, not a model of animal behavior.

> **Naming note.** The algorithm was originally called HBGO. The code (`hbgo.py`, class `HBGO`, the label `"HBGO"` in result files) keeps the old name; **HBGO = DBGO**.

## Contents of the study

| Part | What it contains | Main entry point |
|---|---|---|
| Benchmark study | 7 shifted functions, D = 10/30/100, 30 seeds, 200·D evaluations, 11 algorithms, tuning and ablation | `run_experiments.py`, `run_scaling.py`, `tune_hbgo.py` |
| Deadline-aware LoRA tuning | distilgpt2 + LoRA, soft and hard deadlines, 6 algorithms | `dbgo_lora.py` |
| Appendix A | 5 constrained engineering design problems (spring, welded beam, pressure vessel, 25-bar and 52-bar trusses) | `eng_run.py` |
| Appendix B | three-objective relay-node placement in wireless sensor networks | `iot_run.py` |
| Figures | all figures of the paper | `make_benchmark_figures.py`, `remake_lora_figures.py`, `flowchart/` |

## Quick start

```bash
git clone <this repository>
cd <repository>
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

```python
from common import CountedObjective
from hbgo import HBGO, HBGOConfig
from benchmarks import Problem

prob = Problem("rastrigin_rot", 10, instance=0)          # shifted, rotated Rastrigin in 10-D
obj = CountedObjective(prob.f_unit, 10, 2000)            # budget: 2,000 evaluations
best_x, best_f = HBGO(10, HBGOConfig(), seed=0).minimize(obj)
print(best_f, obj.n)
```

`HBGOConfig()` holds the benchmark-tuned settings. The untuned **initial** settings of Table 1 of the paper are the dictionary `INITIAL` in `eng_run.py`, `iot_run.py` and `dbgo_lora.py`; use `HBGOConfig(**INITIAL)`.

## Repository layout

The experiment folders are self-contained and each contains its own copy of the three core files (`hbgo.py`, `common.py`, `baselines.py`). The copies must be identical (check with `md5sum`); the version in this repository includes L-SHADE.

```
README.md  LICENSE  requirements.txt  requirements-lora.txt
benchmark/      hbgo.py common.py baselines.py benchmarks.py analysis.py run_experiments.py run_scaling.py
                tune_hbgo.py test_hbgo.py drv.py drv_cma.py drv_lshade.py cmaes_own.py make_benchmark_figures.py
lora/           dbgo_lora.py (+ core files) dbgo_lora_colab.ipynb remake_lora_figures.py
engineering/    eng_run.py eng_problems.py truss_data/ (+ core files) dbgo_engineering_colab.ipynb
iot/            iot_run.py rnpp.py rnpp_fast.py check_accel.py (+ core files) dbgo_iot_colab.ipynb
flowchart/      dbgo_flowchart.tex dbgo_flowchart.pdf
results/        benchmark/  lora/  engineering/  iot/
```

## Reproducing the experiments

### 1. Benchmark study (CPU, about 1 hour per dimension on one core for D = 100)

```bash
cd benchmark
python run_experiments.py bench --dims 10 --seeds 30 --budget-per-dim 200 --out bench_d10
python run_experiments.py ablation --dims 10 --seeds 30 --budget-per-dim 200 --out ablation_d10
python run_experiments.py report --csv bench_d10.csv --outdir report_d10 --plots
python drv_lshade.py 10 sphere,ellipsoid_rot,rosenbrock,rastrigin_rot,ackley_rot,griewank_rot,schwefel lshade_d10
python make_benchmark_figures.py --data-dir ../results/benchmark --out figures
```

Protocol: seed `s` uses problem instance `s mod 5`; the budget is 200·D evaluations; every algorithm has its own random stream; all algorithms run under the same evaluation-counting wrapper (`common.CountedObjective`). Tuning of the DBGO settings (`tune_hbgo.py`) used problem instances 5–7 and a check on instances 8–10; evaluation uses instances 0–4.

### 2. Deadline-aware LoRA tuning (NVIDIA GPU; about 3 hours on a Colab T4)

```bash
pip install -r requirements-lora.txt
cd lora
python dbgo_lora.py run --smoke --out smoke                      # 2-minute check
python dbgo_lora.py run --out results --modes soft hard --seeds 8 --budget 40 --design 40
python dbgo_lora.py report --out results                         # tables (csv/tex/md) and figures
python remake_lora_figures.py --data-dir results --out figures
```

Latency is measured on the GPU in use, and the deadlines are derived from a measured Latin-hypercube design, so the numbers are **hardware dependent**. The reported study used a Google Colab Tesla T4.

### 3. Engineering design problems (CPU, about 1 hour with 2 workers)

```bash
cd engineering
python eng_run.py run --out results --runs 30 --fe 15000 --workers 2 --handling death
python eng_run.py report --out results
```

Constraints use the death penalty (infeasible = +inf), with a normalized tolerance of 1e-6. The 25-bar (continuous) and 52-bar trusses were checked against the published designs of Mirjalili and Lewis (2016); see `truss_data/README_truss.md`. The 15-bar truss is **not** included, because its geometry could not be reconstructed unambiguously; add `truss_data/15bar.json` to enable it.

### 4. Relay-node placement in wireless sensor networks (CPU)

```bash
cd iot
python check_accel.py                                            # optional numba speed-up check
python iot_run.py timing --workers 4                             # time estimate
python iot_run.py run --out results --runs 10 --budget 4200 --workers 4 --cases 50:1 100:3 200:6 300:12
python iot_run.py report --out results
```

See `iot/README_LOCAL.md` for details of the model and the local-machine setup. This problem is evaluated with single-objective optimizers inside a Tchebycheff decomposition and with NSGA-II as a native multiobjective reference.

## Results in this repository

`results/` contains the raw outputs used in the paper (CSV/JSONL), the derived tables (CSV/Markdown/LaTeX) and the figures (PNG/PDF).

| Folder | Content | Paper |
|---|---|---|
| `results/benchmark/` | `raw_bench_D*_with_cma_lshade.csv`, `pairwise_*`, `summary_*`, `raw_ablation_D10.csv`, `curves/`, `figures/` | Tables 2–5, Figures 2–8 |
| `results/lora/` | `runs_soft.jsonl`, `runs_hard.jsonl`, `paper_table_*.csv/.tex`, figures | Tables 7–8, Figures 9–11 |
| `results/engineering/` | `runs.jsonl`, `RESULTS.md`, `table_all_stats.csv`, figures | Appendix A |
| `results/iot/` | `runs.jsonl`, `RESULTS.md`, `hypervolume_runs.csv`, figures | Appendix B |

## Important notes for reproducibility

- **CMA-ES.** The benchmark study (`drv_cma.py`) used the in-house implementation `cmaes_own.py` (default strategy parameters, no restarts, bounds by clipping with a distance penalty). The engineering and LoRA studies use the `cma` package (with restarts in the engineering study). If `cma` is not installed, the code falls back to `cmaes_own.py` and prints a warning.
- **L-SHADE.** `baselines.lshade` follows Tanabe and Fukunaga (2014) with the initial population `min(18·D, budget/20)`. This cap is an adaptation to a small budget and was fixed before the experiments.
- **Tuned vs. initial DBGO.** The defaults of `hbgo.py` are the benchmark-tuned settings. They were tuned on the same function families (different instances), and the untuned initial settings are reported separately in the paper.
- **IoT study.** The original data set of Lanza-Gutierrez and Gomez-Pulido was not used; the instances are generated (k-means placement) and the model details are listed in `iot/README_LOCAL.md`. The results shipped here come from a reduced-scale CPU run (2,100 evaluations, 6–10 runs, no 300×300 case). The optional numba evaluation reproduces the numpy evaluation exactly in plain-Python mode; check it on your machine with `iot/check_accel.py` (it falls back automatically).
- **Hardware.** Timings in the result files were measured on shared cloud CPUs or a laptop CPU and are indicative only.

## Tests

```bash
cd benchmark && pytest -q test_hbgo.py
```

## Third-party assets

The LoRA study downloads **distilgpt2** and **WikiText-2** from the Hugging Face hub; both come with their own licenses, which apply to those assets and not to this code. The baselines in `baselines.py` are our implementations of published algorithms (DE, JADE, L-SHADE, PSO, simulated annealing, evolutionary programming); the `cma` package is an external dependency.

## Citation

```
[Your Name] ([Year]). Delusional Bezoar Goat Optimizer: A Metaheuristic Combining Local Steps with Archive-Anchored Leaps.
[Journal, volume, pages, DOI] (to be completed after publication)
```

## License

The code is released under the MIT License (see `LICENSE`).

## Contact
Mohammadali Afsharkazemi
Moh.afsharkazemi@iauctb.ac.ir

Hossein Esmaeili
hossein.esmaili@srbiau.ac.ir

Parham Riahi
Parhamriahi@hotmail.com