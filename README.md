# High Performance Computing Project

Performance, power and energy exploration of CPU architectures with the **Sniper** simulator and **SPLASH-3** benchmarks.

- **Course:** High Performance Computing, Lucian Blaga University of Sibiu (ULBS)
- **Team:** Mihai Albu (group 1), `<Teammate name>` (group `<N>`)
- **Deadline:** Friday, 8 January 2027
- **Presentation:** 5-10 minutes in English + Q&A, Lab 11, 11-17 January 2027
- **Chosen option for point 6:** `<A / B / C / D>` (`<short description>`)

---

## 1. Environment

| Component | Details |
|-----------|---------|
| Host | `<OS>` |
| Virtual machine | Ubuntu 24.04 (VirtualBox) |
| Simulator | Sniper (with McPAT for power/area) |
| Benchmarks | SPLASH-3 |
| Baseline runs | small input size, 1, 2, 4, 8 and 16 cores |
| Python | `<version>` + `<matplotlib, pandas, ...>` |

### Setup

```bash
# Path to the Sniper installation
export SNIPER_ROOT=~/sniper
export BENCHMARKS_ROOT=$SNIPER_ROOT/benchmarks

# Python dependencies for the automation and plotting scripts
pip install -r requirements.txt
```

---

## 2. Repository structure

> Adjust to match your actual layout.

```
.
├── README.md
├── requirements.txt
├── docs/
│   ├── analogy.md                # Point 1: real-life analogy
│   ├── apple_vs_intel.md         # Point 5: Apple M-series vs Intel Core Ultra
│   └── presentation.pdf          # Slides
├── lab_graphs/                   # Point 2: 5 selected graphs from previous labs
├── optimization_graphs/          # Point 3: 2D/3D optimization graphs
├── automation/                   # Point 4: automation application
│   ├── config.json               # Run configuration (benchmark, cores, input size, power flag)
│   ├── run_simulations.py        # 4.i   Automated simulator runs
│   ├── parse_results.py          # 4.ii  Output parsing -> CSV
│   ├── aggregate_results.py      # 4.iii Aggregation of repeated runs
│   ├── plot_results.py           # 4.iv  Graph generation
│   └── results/
│       ├── raw/                  # Sniper output directories
│       ├── csv/                  # Per-run CSV files
│       ├── aggregated/           # Averaged results
│       └── plots/                # Generated graphs
├── optimization/                 # Point 6: chosen option
│   └── ...
└── results/                      # Other run results
```

---

## 3. Project points

### Point 1: Real-life analogy (1 p)

**Topic of our course presentation:** `<topic>`

**Analogy:** `<describe the real-life example in a few sentences>`

See [`docs/analogy.md`](docs/analogy.md).

### Point 2: Five most suggestive graphs from previous labs (2 p)

Graphs are in [`lab_graphs/`](lab_graphs/).

| # | Graph | Lab | What it shows | Why it matters |
|---|-------|-----|---------------|----------------|
| 1 | `<file>` | `<lab>` | `<description>` | `<reason>` |
| 2 | `<file>` | `<lab>` | `<description>` | `<reason>` |
| 3 | `<file>` | `<lab>` | `<description>` | `<reason>` |
| 4 | `<file>` | `<lab>` | `<description>` | `<reason>` |
| 5 | `<file>` | `<lab>` | `<description>` | `<reason>` |

### Point 3: Optimization graphs, 2D and/or 3D (1 p)

Objectives: `<e.g. performance vs. power, energy vs. CPU area>`

| # | Graph | Objectives | Explanation |
|---|-------|------------|-------------|
| 1 | `<file>` | `<x, y, (z)>` | `<explanation>` |
| 2 | `<file>` | `<x, y, (z)>` | `<explanation>` |
| 3 | `<file>` | `<x, y, (z)>` | `<explanation>` |

### Point 4: Benchmark automation application (2 p)

Everything is driven by a single configuration file.

**Example `config.json`:**

```json
{
  "runs": [
    { "benchmark": "fft",    "cores": 4, "input": "small", "power": true },
    { "benchmark": "lu.cont","cores": 8, "input": "small", "power": true }
  ],
  "repetitions": 3
}
```

| Sub-point | Description | Script | Output |
|-----------|-------------|--------|--------|
| 4.i (0.5 p) | Run the simulator for every entry of the configuration file (benchmark, nrCores, input size, power flag) | `run_simulations.py` | `results/raw/` |
| 4.ii (0.5 p) | Read simulator outputs and write CSVs with IPC, area, power, real simulation time, simulated instructions | `parse_results.py` | `results/csv/` |
| 4.iii (0.5 p) | Average the metrics across runs of the same configuration | `aggregate_results.py` | `results/aggregated/` |
| 4.iv (0.5 p) | Generate 5 graphs with explanations | `plot_results.py` | `results/plots/` |

**Usage:**

```bash
cd automation
python run_simulations.py   --config config.json
python parse_results.py     --input results/raw --output results/csv
python aggregate_results.py --input results/csv --output results/aggregated
python plot_results.py      --input results/aggregated --output results/plots
```

**Graphs generated (4.iv):**

1. `<graph + explanation>`
2. `<graph + explanation>`
3. `<graph + explanation>`
4. `<graph + explanation>`
5. `<graph + explanation>`

### Point 5: Apple M-series vs Intel Core Ultra (1 p)

Compared CPUs: `<Apple M?>` vs `<Intel Core Ultra ?>`

**Similarities**

1. `<similarity>`
2. `<similarity>`
3. `<similarity>`

**Differences**

1. `<difference>`
2. `<difference>`
3. `<difference>`

**Comparison table**

| Parameter | Apple `<M?>` | Intel Core Ultra `<?>` | Impact |
|-----------|--------------|------------------------|--------|
| Transistor count | | | Integration area, power |
| Fabrication process | | | Density, efficiency |
| CPU performance | | | |
| GPU performance | | | |
| Power consumption (TDP) | | | |
| Die area | | | |

Full write-up: [`docs/apple_vs_intel.md`](docs/apple_vs_intel.md). Sources are listed at the end of that file.

### Point 6: Sniper + `<chosen option>` (2 p)

Select one option and delete the others.

- [ ] **A.** Genetic algorithm (single or multi-objective)
- [ ] **B.** Neural network / LLM for predicting performance or energy, or suggesting CPU configurations, **validated with Sniper**
- [ ] **C.** Interpolation for computing objectives
- [ ] **D.** Optimization framework (e.g. Optuna) tuning at least 3 CPU parameters, or NSGA-II / SPEA2 / SMPSO settings

**Approach:** `<description>`

**Parameters / search space:**

| Parameter | Range / values |
|-----------|----------------|
| `<e.g. cores>` | `<...>` |
| `<e.g. L3 cache size>` | `<...>` |
| `<e.g. frequency>` | `<...>` |

**Objectives:** `<e.g. minimize energy, maximize IPC>`

**Run:**

```bash
cd optimization
python main.py --config optimization_config.json
```

**Results and validation:** `<summary, best configurations found, comparison against real Sniper runs>`

---

## 4. Key results

| Finding | Evidence |
|---------|----------|
| `<finding 1>` | `<graph / table>` |
| `<finding 2>` | `<graph / table>` |
| `<finding 3>` | `<graph / table>` |

---

## 5. Submission checklist

- [ ] Source code
- [ ] Run results (raw outputs, CSVs, aggregated data, plots)
- [ ] Presentation (5-10 min, English)
- [ ] Everything packed in one archive and uploaded to the assignment page by **8 January 2027**
- [ ] Presentation and Q&A in Lab 11 (11-17 January 2027)

---

## 6. Authors

- Mihai Albu: `<contributions>`
- `<Teammate name>`: `<contributions>`
