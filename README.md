# Freshness-Aware Port Observability

Model, experiments and figures for a temporal-graph approach to the observability of a
port water area that accounts for the freshness of data at the decision point.

---

## What the model does

Environmental monitoring in a port relies on heterogeneous, partly mobile sensing
infrastructure: fixed water-quality buoys, shore-based LoRaWAN gateways, port service vessels,
unmanned aerial vehicles, and workers carrying radios and ultra-wideband badges. Classical and
intermittent-observation formulations assess state reconstructability under a given
measurement model or observation probability, but they do not model the time-respecting
paths along which data reach the decision point or how fresh the data are at decision time. During an
incident this matters, because the event that causes pollution may simultaneously
disable sensors, gateways or communication links.

The observing infrastructure is represented as a **directed temporal graph with non-zero
link latency**. For every zone and every time step the model determines whether a
measurement has reached the control center along a **time-respecting path**, how old that
measurement is, and how credible its source was. From this it derives:

* **Δ-observability** of a zone means that the age of the freshest delivered measurement
  does not exceed the maximum allowable data age set for that zone.
* **The observability score O(t)** is the risk-weighted average, over zones, of the highest
  source credibility among delivered measurements that satisfy the data-age constraint.
* **Node criticality χ(v)** is the drop in the mean score when a node is removed.

Three baseline methods are implemented for comparison: instantaneous reachability, a
time-aggregated static graph, and temporal reachability without age constraints or
credibility weights.

## Selected results

Three configurations of participants are compared.

* **A** contains the fixed infrastructure only.
* **B** adds the vessels to A.
* **C** contains all participants, including workers and the unmanned aerial vehicle.

| Result | Value |
|---|---|
| Mean score over the accident interval (60–115 min) | 0.192 (A) / 0.280 (B) / 0.398 (C) |
| Time with a critical zone (Z1, Z2) not Δ-observable, 60–115 min: control run / main scenario | A: 60 / 60 min; B: 60 / 60 min; C: 25 / 45 min |
| Overestimate by the time-aggregated static graph (C) | 0.084 on average, up to 0.215 at 100 min |
| Overestimate when the data-age constraint is ignored (C) | 0.238 |
| Interaction of node failures and link degradation | 0.109 (B), 0.082 (C), exactly zero for A |
| Runtime per step for a 250-node network | 1119 ms (0.37% of the 5-min time step) |

The time-aggregated static graph overstates observability because of **observer islands**,
which are groups of participants holding fresh measurements that have no time-respecting path to
the control center.

## Repository layout

```
model/            the model and the computational experiments
  observability.py  directed links, latency, earliest arrival, score, criticality
  experiments.py    regenerates every result table and check
  counterexample.py stationary network where the static graph overstates the score
figures/          generated figures, 600 dpi
  sources/          scripts that build them
results/          generated CSV files with the result tables
```

## Requirements

* Python 3.9 or newer. The model itself uses the **standard library only**.
* Matplotlib, needed for the figures only (`pip install matplotlib`).

No configuration, no external data files.

## Reproducing the results

```bash
python model/observability.py    # main results, detection delays, criticality
python model/experiments.py      # all result tables and the buffer-size check
python model/counterexample.py   # stationary network counterexample

python figures/sources/fig1.py      # conceptual scheme
python figures/sources/figs.py      # graph snapshots and score dynamics
python figures/sources/figures2.py  # ablation, sensitivity, scalability, criticality
```

`experiments.py` writes eleven CSV files to `results/`: ablation of the baseline methods,
separation of the freshness and credibility contributions, the static-graph gap, the
factorial failure analysis, two sensitivity studies, the control run, the buffer-size
statistics, the spatial-quantization check, the robustness of the headline results to
the time step (base step 5 min versus 1 min), and the
scalability test.

### Determinism

The port scenario is fully deterministic: no random number generation, no external data,
no wall-clock dependence. The only random component in the repository is the generator of
the synthetic networks used in the scalability test, and it uses a fixed seed of zero. Any run on any
machine yields identical values; only the timings differ.
The file `results/scalability.csv` holds the reference timings;
re-running `model/experiments.py` overwrites it with timings from your own machine, which
will differ, while all edge counts and every other result stay identical.

### Control run

The control run disables the node failures (gateway R1 and buoy S1) and the link
degradation, while keeping the spill, its spread and the worker evacuation, which are
defined by routes and not by flags. `experiments.py` performs this run and writes
`results/control_run.csv`. To repeat it interactively, run the following from the
`model/` directory.

```python
from observability import FLAGS, run
FLAGS.update(jam=False, destroy=False)
O, age, first_seen = run("C")
```

With this setting the time during which at least one critical zone (Z1, Z2) is not
Δ-observable over 60–115 min is 60 min for configurations A and B and 25 min for C,
against 60, 60 and 45 min in the main scenario.

### Measured buffer statistics

Maximum size of the pair set for one buffer key: **P = 3**. Maximum number of distinct
departure times per vertex: **D = 6**. Both are taken over all operations of a step,
including intermediate states before buffer compaction.

### Environment used for the reported timings

CPython 3.12.3 on an x86-64 Linux host, identified in the virtualized environment as
Intel Xeon Processor @ 2.10 GHz. No parallelization, no optimization of data structures.

## The scenario

An accident during a storm at a petroleum and vegetable oil terminal. The parameters are
grouped by origin into technical, operational, and assumed, and the assumed ones are
covered by the sensitivity analysis.

**Water area.** 2 × 1.5 km, split into 12 zones of 0.5 × 0.5 km. Zones Z1 and Z2 next to
the terminal carry risk weight *w* = 3 and a maximum allowable data age of 10 min; Z5, Z6 and
the fairway zones Z10, Z11 carry *w* = 2 and 20 min; the rest carry *w* = 1 and 30 min.

**Participants (15).** Control center CC and shore-based LoRaWAN gateways R1, R2 (wired to CC); buoys
S1–S6 with LoRaWAN in zones Z1, Z3, Z6, Z8, Z10, Z12; tanker V1 at the berth, leaving at
120 min and clearing the area at 150 min; port service vessel V2 with an onboard sensor
and a LoRaWAN gateway, heading for the terminal at 70 min and deploying booms from
100 min; unmanned aerial vehicle D1, airborne from 90 to 170 min; workers W1–W3 with
portable radios and visual observation of the nearby zones.

**Events.** At 60 min a pipeline ruptures at the berth and oil enters zone Z1. The
terminal section is de-energized, so gateway R1 goes down; buoy S1 is torn from its
mooring by the storm. The slick advances one zone every 15 min and is contained by booms
two zones out. From 60 to 120 min link conditions are degraded: communication ranges are halved (κ = 0.5). Workers W1 and
W2 are evacuated from 65 min and return at 100 and 105 min.

Time step δ = 5 min, horizon 180 min.

## How to cite

If you use this code or these results, please cite the repository using the metadata in
`CITATION.cff` (GitHub shows it under "Cite this repository"), including the release tag
of the version you used.

## Licenses

The figures and result files are licensed under **CC BY 4.0** (`LICENSE-TEXT`); the
source code is licensed under the **MIT License** (`LICENSE`).
