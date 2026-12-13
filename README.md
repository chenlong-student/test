# He-MTIRP-TSI

Code for the manuscript "He-MTIRP-TSI" (heterogeneous metro track-inspection
routing with target service intervals).

This repository contains the code only: the algorithm core, the experiment
runners, the table and figure generators, six independent verifiers, and the
unit tests. Instance data and raw results are not included (see
[Data](#data) below). A self-contained package with data, raw results and the
published tables was verified end to end by the authors: all published tables
regenerate byte-identical, and `verify_results.py` alone passes 31,259 checks
with 0 failures (six independent verifiers in total).

## Layout

```
├── requirements.txt         # exact environment pins (numpy/scipy/matplotlib/xlrd)
├── code/                    # main chain (frozen production snapshot)
│   ├── hemtirp/             # algorithm core: instance, loaders, decode,
│   │                        #   schedule, metaheuristic, metrics, exact (MILP),
│   │                        #   sota_baselines (NRV-MOEA / HEA ports, new),
│   │                        #   metaheuristic_lite (budget-adapted variant, new)
│   ├── run_experiments.py   # main / coupling / ablation runners (NSGA-II,
│   │                        #   I-LIP-ASD, AI-LIP-ASD)
│   ├── run_moead_baseline.py# MOEA/D baseline (main + Beijing)
│   ├── run_sota_baselines.py# NRV-MOEA + HEA baselines (main + Beijing; new raw only)
│   ├── stats_sota.py        # pooled six-config re-aggregation + BH/paired/external
│   ├── stats_sota_beijing.py# Beijing six-config pooled re-aggregation + BH/paired
│   ├── beijing_case.py      # Beijing real-world case (30-seed published protocol)
│   ├── param_sweep.py       # population-size x generations sweep
│   ├── exact_validation.py  # tiny-instance MILP <-> heuristic cross-validation
│   ├── exact_flow_validation.py  # flow re-formulation MILP cross-validation
│   ├── kshs1_position_size.py    # position-indexed model size (kshs1)
│   ├── kshs1_flow_probe.py       # flow model size + 1800 s MILP probe (kshs1)
│   ├── bound_probe.py            # LP/MIP bounds: position + flow LP, reduced horizons
│   ├── bound_probe_beijing.py    # same bound probe on the Beijing case (flow LP)
│   ├── bound_probe_long.py       # D=6 reduced-horizon MIP, 6000 s long probe
│   ├── bound_probe_flow_long.py  # kshs1 flow D=30 MIP, 6000 s long probe
│   ├── d10_confirm.py            # D=10 negative-result confirmation, 30 keeper seeds
│   ├── position_size_analytic.py # per-variable model-size counts (Beijing witness)
│   ├── xy_witness_check.py       # activity-link correction witness (3 / 212,552 rows)
│   ├── hemtirp/published_rules.py # literal transcription of the two published models
│   ├── published_model_witness.py # both-direction structural-error witness (21 checks)
│   ├── exact_validation_v2.py, exact_v2_supplements.py  # corrected-model re-validation
│   ├── probe_nfe.py, probe_nfe_beijing.py  # per-generation evaluation-count probes
│   ├── fe_audit_beijing.py       # measured Beijing FE (180 re-runs, counting evaluator)
│   ├── run_equalfe.py, run_equalfe_beijing.py  # equal-evaluation-budget comparison
│   ├── run_beijing_lite.py       # budget-adapted variant, Beijing equal-budget panel
│   ├── run_noimmigrant.py        # NRV/HEA immigrant-injection control (720 runs)
│   ├── run_nsga2_ia.py           # NSGA-II with interval-aware seeding (control)
│   ├── run_beijing100_sota.py    # Beijing 100-seed recheck, all six algorithms
│   ├── run_beijing_coupling.py   # Beijing fixed-on / fixed-off / optimized coupling
│   ├── run_coupling_family.py, run_coupling_jc.py  # coupling-beneficial synthetic family
│   ├── coupling_family.py        # synthetic corridor family generator
│   ├── run_screening87.py        # full 87-instance screening (3 seeds, directional)
│   ├── beijing_window_audit.py   # maintenance-window time-feasibility audit
│   ├── beijing_plan_detail.py    # per-day / per-line plan detail CSVs from the anchor
│   ├── stats_effectsize.py       # Cliff's delta + rank-biserial + bootstrap CIs
│   ├── ref_front_audit.py        # pooled-reference composition / external re-pooling
│   ├── gen_global_bh_check.py    # global BH-FDR over all 240 benchmark tests
│   ├── run_convergence_curves.py  # per-generation HV/IGD+ archives, 3 instances x 6 algos x 30 seeds
│   ├── plot_convergence.py    # 2x3 convergence panel figure
│   ├── run_equaltime.py       # equal-wall-clock control, 4 instances x 30 seeds
│   ├── gen_equaltime_table.py # equal-wall-clock panel
│   ├── run_hetero_instances.py, run_hetero_corridor_exact_long.py,
│   │   gen_hetero_table.py    # hetero-H tiny/corridor witnesses + eps-gap closure
│   ├── run_hetero_extra.py    # boundary witnesses tinyH23c/tinyND5 (0.2-step grid)
│   ├── stats_tost_lite.py     # TOST equivalence screen of the lite variant, margin 0.05
│   ├── round4_r2_recompute.py # R2 recomputations: anchor re-score, tally, BH80, TOST bootstrap, sd, calibration
│   ├── gen_main_mean_sd.py    # mean(sd) refresh of the published main mean table
│   ├── gen_possession_table.py # possession hours + boundary deviations
│   ├── audit_pseudocode_constants.py # pseudocode constants / branch probabilities, 46 checks
│   ├── gen_budget_table.py       # evaluation-count + runtime table (Beijing measured)
│   ├── gen_equalfe_table.py, gen_equalfe_lite_table.py, gen_effectsize_table.py,
│   │   gen_coupling_family_table.py  # tables for the controls above
│   ├── make_tables.py       # main/wdl/mean, flow-size, manual, exact(5-ε),
│   │                        #   realworld (dagger stage) tables
│   ├── make_tables_sota.py  # published six-algorithm main wdl/mean + Beijing Table 16
│   ├── make_supp_tables.py  # instance-characteristics table (runtime opt-in)
│   ├── gen_tables_v2.py     # per-instance coupling/ablation panels + param table
│   ├── gen_exact30_table.py # published exact table: 30/30 consistency overlay
│   ├── gen_realworld_marks.py # dagger -> published bold/underline scheme
│   ├── plot_fronts.py, plot_beijing.py, plot_beijing_schedule.py,
│   │   plot_problem_example.py  # data figures (matplotlib)
│   ├── plot_fronts_sota.py  # published six-algorithm fronts figure
│   ├── verify_results.py    # independent verifier (every published cell)
│   ├── verify5.py           # second independent verifier (panels + realworld)
│   ├── verify_sota.py       # third independent verifier (SOTA extension)
│   ├── verify_budget.py     # fourth independent verifier (budget table cells)
│   ├── verify_round4.py     # fifth independent verifier (round-4 artifacts, 80 checks)
│   ├── tests/               # test_exact.py, test_metrics.py, test_sota_baselines.py,
│   │                        #   test_multipoint_negative.py (multi-point + 25 negative checks)
│   └── reproduce_chain.sh   # orchestration of the full chain (103 steps)
├── supplements/             # frozen-decoder supplement scripts (30 seeds / 30 ε)
│   ├── _multiarc_frozen30.py    # multi-arc benchmark variants
│   ├── _beijing_q30.py          # Beijing capacity Q x {0.8, 1.0, 1.2}
│   ├── _beijing100.py           # Beijing 100-seed robustness check
│   ├── _tiny_eps30.py           # tiny instances x 30 ε levels (90 MILP checks)
│   ├── _const_sensitivity.py    # design-constant sensitivity
│   ├── _beijing_anchor.py       # anchor quantities (S, slack, extreme agreement)
│   ├── _verify30_partial.py     # independent check of the 30-seed/30-ε records
│   ├── _arc_length_source.py    # col11 vs node-distance matrix cross-check (read-only)
│   ├── reproduce_coverage.md    # claim-by-claim coverage map (E1-E16) + verifier list
│   ├── round4_r2_recompute.md   # R2 recomputations: fronts/tally, boundary z2>0, bootstrap CI
│   ├── equaltime_timing_protocol.md  # equal-wall-clock timing protocol (clean re-measurement)
│   ├── equaltime_original_timing.log # archived original (contaminated) timing log
│   ├── possession_speed_basis.md     # walking-speed basis + mode conditionality + break-even + arc-length source
│   └── pseudocode_audit.md           # 46-check pseudocode-vs-engine audit record
└── decoder_candidate/       # not adopted: position-aware decoder fix + probes
    ├── _probe_decoder_fix.py    # candidate-decoder probe on benchmarks/Beijing
    ├── _probe_decoder_fix30.py  # same comparison at the published 30 seeds (paired)
    └── _tiny_eps30.py           # tiny x 30 ε under the candidate decoder
```

Each of `code/`, `supplements/`, `decoder_candidate/` carries its own copy of
`hemtirp/` and of the shared runners (`run_experiments.py`, `beijing_case.py`,
`exact_validation.py`), because the supplement scripts import them from their
own directory. The three snapshots differ only in the decoder and metaheuristic
constants they were frozen with. `code/` and `supplements/` use the frozen keeper
decoder; `decoder_candidate/` uses the candidate fix, which was not adopted: the
published results stay frozen with the keeper decoder, and the tinyM residual
(heuristic z1 @ z2 = 0 of 14 against the exact optimum 10, gap 0.4) is disclosed
in the manuscript.

## Requirements

- Python ≥ 3.11 (developed and verified on 3.11.15)
- `numpy`, `scipy` (MILP via `scipy.optimize.milp` / HiGHS; no external solver
  installation), `matplotlib`, `xlrd` (reads the Beijing `.xls` workbook)
- Exact pins in `requirements.txt`: numpy 2.4.6, scipy 1.15.3 (bundles
  HiGHS 1.8.0), matplotlib 3.10.9, xlrd 2.0.2.

```bash
pip install -r requirements.txt
```

All paths are package-relative; no absolute paths remain in the code. Runners
create their output directories (`experiments/`, `paper/tables/`, `paper/`)
automatically.

## Data

The loaders expect a `data/` directory at the repository root:

```
data/
├── carp_benchmarks/     # CARP benchmark instances (gdb, val, egl, kshs, ...)
├── cpp_benchmarks/      # companion arc-routing data required by the loaders
├── synthetic_shift/     # synthetic shift data used by the loaders
└── beijing/弧属性.xls    # Beijing arc-attribute workbook
```

The benchmark families are standard CARP instances; the copies used in the paper
come from the authors' `carp_GPHH_BBRL_fast_exact` data directory, and both
`carp_benchmarks/` and `cpp_benchmarks/` are required. The Beijing workbook is
recovered real-world data. The CARP benchmark copies, the Beijing workbook, the
per-run raw fronts behind every published table and figure, and the full
self-contained reproduction archive are all available from the corresponding
author on reasonable request, consistent with the manuscript's data availability
statement.

## Usage

Unit tests run without any data:

```bash
cd code
PYTHONPATH=. python3 tests/test_exact.py
PYTHONPATH=. python3 tests/test_metrics.py
PYTHONPATH=. python3 tests/test_sota_baselines.py
```

With `data/` in place, the full chain reproduces every published experiment,
table and figure, including the reviewer-response controls (keeper configuration
`--daysls2`, population 40, generations 60; 30 seeds for main / coupling /
Beijing / ablation and for every stochastic comparison table, 5 per parameter
setting, 3 for the 87-instance screening, 100 for the Beijing robustness
recheck):

```bash
cd code
bash reproduce_chain.sh           # log: ../experiments/reproduce_chain.log
```

A full run takes many hours: the main table alone is 30 seeds x 12 instances
x 6 algorithms (including the NRV-MOEA and HEA ports), before coupling,
ablation, Beijing (also six algorithms), the equal-budget controls, the
coupling family, the screening, the supplements and the MILP/LP probes. With
raw results already present in `experiments/`, the runners' seed-skip logic
makes the experiment stages a no-op refresh; the MILP/LP probes, the witnesses
and the unit tests always re-run, and the bound probes alone add several hours.

Individual stages:

```bash
cd code
export PYTHONPATH=.
python3 run_experiments.py --mode main --runs 30 --pop 40 --gen 60 --daysls2
python3 run_sota_baselines.py --mode main --runs 30 --pop 40 --gen 60
python3 beijing_case.py --runs 30 --pop 40 --gen 60 --daysls2
python3 run_sota_baselines.py --mode beijing --runs 30 --pop 40 --gen 60
python3 make_tables.py            # then make_supp_tables.py, gen_tables_v2.py,
                                  # gen_exact30_table.py, gen_realworld_marks.py,
                                  # stats_sota.py, stats_sota_beijing.py,
                                  # make_tables_sota.py (marks stage must precede
                                  # the sota tables, which emit the final Table 16)
python3 verify_results.py         # independent verification of every cell
python3 verify5.py                # second, independent code path
python3 verify_sota.py            # third, independent code path (SOTA extension)
python3 verify_budget.py          # fourth, independent code path (budget table)
python3 verify_round4.py          # fifth, independent code path (round-4 artifacts, 80 checks)
python3 audit_pseudocode_constants.py  # pseudocode vs engine, 46 checks
cd ../supplements
PYTHONPATH=. python3 _verify30_partial.py
python3 _arc_length_source.py       # arc-length source cross-check (read-only)
```

Reviewer-response controls (all additive; each writes its own new raw/CSV files):

```bash
cd code
export PYTHONPATH=.
python3 run_equalfe.py            # equal evaluation budget (2,680 FE), 12 benchmarks
python3 run_equalfe_beijing.py    # same control on the Beijing case
python3 gen_equalfe_table.py      # equal-FE panels (a)/(b)/(c)
python3 run_beijing_lite.py       # budget-adapted variant on Beijing, same budget
python3 gen_equalfe_lite_table.py # variant panel (fixed six-config reference)
python3 run_noimmigrant.py        # NRV/HEA without immigrant injection (720 runs)
python3 run_nsga2_ia.py           # NSGA-II + interval-aware seeding control
python3 run_beijing100_sota.py    # Beijing 100-seed recheck, six algorithms
                                  #   (reads raw_beijing100.json from _beijing100.py)
python3 run_beijing_coupling.py   # Beijing coupling three-configuration sweep
python3 run_coupling_family.py --mode pilot   # 3-seed calibration
python3 run_coupling_family.py --mode main    # published 30-seed protocol
python3 gen_coupling_family_table.py          # witness + search panels
python3 run_coupling_jc.py --runs 30          # coordinated-move diagnostic (not adopted)
python3 run_screening87.py --workers 4 --time-budget 6600   # resumable segments
python3 run_screening87.py --aggregate-only                # summary/wdl/attainment
python3 stats_effectsize.py       # Cliff's delta + bootstrap CIs + rank-biserial
python3 gen_effectsize_table.py   # effect-size summary table
python3 ref_front_audit.py        # pooled-reference composition / external re-pooling
python3 gen_global_bh_check.py    # global BH-FDR over all 240 benchmark tests
python3 probe_nfe.py              # per-generation FE counts (12 benchmarks)
python3 probe_nfe_beijing.py      # per-generation FE counts (Beijing)
python3 fe_audit_beijing.py       # measured Beijing evaluation counts (180 re-runs)
python3 gen_budget_table.py       # budget table (Beijing FE measured, marked *)
python3 bound_probe.py --lp --time-limit 900        # kshs1 position LP (no bound)
python3 bound_probe.py --lp-flow --time-limit 900   # flow-LP lower bound (4,660 m)
python3 bound_probe.py --lp-reduced --time-limit 600        # D=10 position LP
python3 bound_probe.py --reduced --time-limit 1800          # D=10 MIP + 30 seeds
python3 bound_probe.py --lp-reduced --D 6 --time-limit 600  # D=6 LP (947.10 m)
python3 bound_probe.py --reduced --D 6 --time-limit 1200    # D=6 MIP + 30 seeds
python3 bound_probe_beijing.py --size-only                  # flow model size only
python3 bound_probe_beijing.py --lp-flow --time-limit 1800  # Beijing flow LP (no bound)
python3 published_model_witness.py # published-rule transcription vs corrected evaluator
python3 xy_witness_check.py       # activity-link witness on the published offspring
python3 exact_validation_v2.py    # corrected (xy) model cross-validation
python3 exact_v2_supplements.py   # 30-eps sweep, flow equivalence, model size
python3 beijing_window_audit.py   # maintenance-window feasibility audit
python3 beijing_plan_detail.py    # per-day / per-line plan detail CSVs
python3 position_size_analytic.py # analytic per-variable model-size counts
python3 tests/test_multipoint_negative.py  # multi-point front + 25 negative checks
python3 run_convergence_curves.py # per-generation archives (3 instances x 6 algos x 30 seeds)
python3 plot_convergence.py       # convergence panel from the shipped archives
python3 run_equaltime.py --instance beijing   # equal-wall-clock control, 30 seeds
python3 run_equaltime.py --instance kshs1     # same control on kshs1
python3 run_equaltime.py --instance gdb1      # same control on gdb1
python3 run_equaltime.py --instance egl-e1-A  # same control on egl-e1-A
python3 gen_equaltime_table.py    # equal-wall-clock panel
python3 run_hetero_instances.py --mode tiny      # hetero-H tiny exact witnesses
python3 run_hetero_instances.py --mode corridor  # corr234 corridor witness + 30 seeds x 3 configs
python3 run_hetero_corridor_exact_long.py  # corr234 corridor eps-gap closure (long)
python3 run_hetero_extra.py       # boundary witnesses tinyH23c/tinyND5 (exact sweep + 30 keeper seeds)
python3 gen_hetero_table.py       # hetero-H witness panels (tiny + corridor; extras are prose-only)
python3 bound_probe_long.py --limit 6000             # D=6 reduced-horizon MIP long probe
python3 bound_probe_flow_long.py --limit 6000        # kshs1 flow D=30 MIP long probe
python3 d10_confirm.py            # D=10 negative-result confirmation, 30 keeper seeds
python3 stats_tost_lite.py        # TOST screen of the lite variant (margin 0.05)
python3 round4_r2_recompute.py    # R2 recomputations (anchor, tally, BH80, bootstrap, sd, calibration)
python3 gen_main_mean_sd.py       # mean(sd) refresh of the published main mean table
python3 gen_possession_table.py   # possession hours + boundary deviations
```

The verifiers read `experiments/` and `paper/tables/`; run them after the chain
(or against results obtained from the authors).

## Notes on the published protocol

- Significance: two-sided Wilcoxon rank-sum / Mann-Whitney, α = 0.05, values
  rounded to 12 decimals before testing. In the published mark scheme, underline
  means significantly worse than that table's reference algorithm, bold means
  significantly better, and plain means not significant; the reference row is
  always plain. A dagger marks a cell that is significant at the raw α = 0.05
  level but does not survive Benjamini-Hochberg FDR control (q = 0.05) within its
  indicator family: the bold/underline is kept and the dagger is added, so the
  prespecified protocol and the multiplicity check are both visible. Win/draw/loss
  tallies name their subject in the table caption or panel heading (the main and
  equal-budget benchmark panels are AI-LIP-ASD's calls against each baseline;
  the coupling-family panel is each row configuration's calls against
  AI-optimized).
- The published Beijing table uses the 30-seed protocol. `_beijing100.py` is a
  100-seed robustness check; it reads and writes `raw_beijing100.json` and emits
  `beijing100_*` files, so it never overwrites the published 30-seed set.
  `run_beijing100_sota.py` reads that same `raw_beijing100.json` to add the two
  later baselines, so `_beijing100.py` must have run first.
- The published exact table combines `exact_validation.csv` (5 ε levels: front,
  heuristic z1, gap) with `tiny_eps30_freeze.json` (30 ε levels: 30/30
  consistency). `gen_exact30_table.py` performs this overlay and asserts the two
  sources agree on every front; no number is hand-entered.
- The manuscript reports an evaluation-count and runtime table (`tab:budget`,
  generated by `gen_budget_table.py`): benchmark FE counts are probe-based
  estimates, the Beijing AI-LIP-ASD count is the measured 30-run mean from
  `fe_audit_beijing.py` (180 re-runs, every point identical to the frozen record)
  and carries a `*` in the table. `make_supp_tables.py` still emits no runtime
  table by default; set `HEMTIRP_EMIT_RUNTIME=1` to opt in. Raw `time` fields are
  recorded in every raw JSON.
- Equal-budget control: `run_equalfe.py` re-runs the comparison at a common
  2,680 feasibility evaluations (baselines reuse the frozen runs; I-LIP-ASD and
  AI-LIP-ASD run calibrated generation counts). The published advantage survives
  on the twelve benchmarks (230 wins / 10 draws / 0 losses).
  `run_equalfe_beijing.py` applies the same control to Beijing (4 wins / 13 draws
  / 3 losses; the wins are against MOEA/D and HEA, all three losses against
  NSGA-II). `gen_equalfe_table.py` emits three panels: (a) the per-instance
  win/draw/loss tally on the twelve benchmarks (20 comparisons per instance),
  (b) the Beijing cell-by-cell comparison under the dual-mark scheme, and
  (c) measured wall-clock seconds per run at the equal budget, so the runtime
  comparison is reported alongside the evaluation-count comparison rather than
  inferred from it. `run_beijing_lite.py` adds a budget-adapted variant of
  AI-LIP-ASD on Beijing only (`hemtirp/metaheuristic_lite.py`: coupling probability
  0.25, coupling tries 4, days-level local search every third generation; defaults
  reproduce the frozen published run point-for-point). At the same 2,680-FE budget
  the calibrated 20 generations remove all three NSGA-II losses (6 wins / 14 draws
  / 0 losses against the fixed six-config reference); `gen_equalfe_lite_table.py`
  emits that panel. The variant is a budget-adapted design, not a replacement for
  the published algorithm.
- Beijing bound probe: `bound_probe_beijing.py` builds the flow relaxation at the
  published horizon (`D=60`, `eps=0`): 3,858,380 variables, 12,911,935 rows,
  40,846,481 nonzeros (build 45 s). HiGHS reaches the 1800 s limit with primal
  status none and returns neither a primal solution nor a dual bound. The failure
  is recorded in `experiments/bound_probe_beijing.json` and disclosed in the
  manuscript; no lower bound is claimed for the Beijing case.
- Structural-error witnesses: `hemtirp/published_rules.py` transcribes the
  relevant constraint rows of the two published formulations literally, quoting
  each with its source equation number and stating the transcription conventions
  (idle days, traversal counts, the absence of a service mode). It is imported by
  no production code. `published_model_witness.py` evaluates eight schedules
  under those published rules and under the corrected evaluator, asserts all 21
  numbers quoted in the manuscript, and writes
  `experiments/published_model_witness.json`. The witness runs in both
  directions: published rows that reject schedules the corrected evaluator
  accepts (restart after an idle day, late start, depot return on the last active
  day, repeated deadheading arcs) and published rows that accept schedules the
  corrected evaluator rejects (disconnected cycle, deadhead-only line coverage,
  coupled ride over a required arc).
- Full-suite screening: `run_screening87.py` covers all 87 CARP instances with
  3 seeds per cell (0-2), pop 40 / gen 60, keeper configuration. It is a
  directional screening, not the published 30-seed protocol: verdicts compare
  per-instance indicator means with no significance claims. AI-LIP-ASD wins all
  1,740 mean comparisons and reaches z2 = 0 in every seed of every instance;
  no baseline reaches z2 = 0 in any run.
- Coupling-beneficial family: `coupling_family.py` builds three synthetic corridor
  instances (syn-corr-S/M/L) where the two vehicle types share a corridor and `D`
  is divisible by `H`. `run_coupling_family.py` runs the published protocol
  (pop 40, gen 60, seeds 0-29) for AI-optimized, AI-fixed-on, AI-fixed-off,
  NSGA-II and NSGA-II-IA. `gen_coupling_family_table.py` emits the analytic
  witness (coupled versus staggered schedules, both at zero deviation; savings
  22.6% / 30.1% / 30.3%) and the search panel. The stored win/draw/loss calls are
  AI-optimized's and are displayed inverted, from the row configuration's
  perspective.
- Multiplicity and effect sizes: `gen_global_bh_check.py` re-runs
  Benjamini-Hochberg over all 240 benchmark p-values at once (q = 0.05, threshold
  p = 0.045072) and confirms the 235 wins retained by the per-family control.
  `stats_effectsize.py` adds Cliff's delta with bootstrap confidence intervals and
  the rank-biserial correlation; `ref_front_audit.py` records the pooled-reference
  composition and re-pools it externally.
- Round-4 additions (all additive; each writes its own new raw/CSV files):
  `run_convergence_curves.py` archives per-generation HV/IGD+ for 3 instances
  x 6 algorithms x 30 seeds and `plot_convergence.py` renders the 2x3 panel.
  `run_equaltime.py` repeats the comparison at a common wall-clock budget
  (4 instances x 30 seeds, keeper time target T); the clean re-measurement
  protocol is in `supplements/equaltime_timing_protocol.md` and the original
  contaminated log is archived as `equaltime_original_timing.log`.
  `run_hetero_instances.py` / `run_hetero_corridor_exact_long.py` /
  `gen_hetero_table.py` produce the hetero-H tiny and corr234 corridor
  witnesses with eps-gap closure; `run_hetero_extra.py` adds the boundary
  witnesses tinyH23c (7 exact checks, eps 0..6, all gap 0) and tinyND5
  (29 exact checks on the 0.2-step deviation grid up to eps_max = 6.0, above
  its largest attainable deviation 5.6, all gap 0). The corr234 13-node
  unit-step sweep is certified by squeezing: z1*(eps) is non-increasing, and
  the gap-0 values z1*(0) = 37, z1*(1) = z1*(12) = 29 pin every intermediate
  node to 29 despite residual gaps 0.172 / 0.069 at eps = 5 / 8. The extra
  witnesses are reported in the prose and `hetero_extra.csv`, not as rows of
  `table_hetero.tex`. `d10_confirm.py` re-runs the D=10 reduced horizon with
  the shipped frozen engine (0/30 seeds reach z2 = 0, min z2 = 1, per-seed
  point sets identical to the frozen record). The 6000 s long probes
  (`bound_probe_long.py`, D=6 reduced MIP; `bound_probe_flow_long.py`, kshs1
  flow D=30 MIP, 63,676 variables / 206,545 rows) return no incumbent and no
  dual bound at the limit; no lower bound is claimed from them.
  `stats_tost_lite.py` screens the lite variant for equivalence at an
  a-priori margin of 0.05 (5% of the normalized reference-front span); the
  bootstrap CI90 of the paired difference is [-0.0089, +0.0588] (10,000
  resamples, `round4_r2_recompute.py`), so no equivalence is claimed.
  `gen_possession_table.py` recomputes possession hours from the frozen
  anchor plan at assumed slow-mode walking speeds of 3/5/8 km/h; the speed
  basis, mode conditionality and break-even are in
  `supplements/possession_speed_basis.md`. `gen_main_mean_sd.py` refreshes
  the published main mean table as mean(sd). `audit_pseudocode_constants.py`
  checks 46 pseudocode constants / branch probabilities against the frozen
  engine; `verify_round4.py` is a fifth independent code path over the
  round-4 artifacts (80 checks).
- Version-field drift (disclosed, not patched): `bound_probe_long.json` was
  produced before the probe scripts recorded environment versions and has no
  version keys; `bound_probe_flow_long.json` records `scipy_version=1.15.3`
  with `highs_version=null` (the probe returned None at run time). The pinned
  scipy 1.15.3 bundles HiGHS 1.8.0 (verified in the release environment).
  `bound_probe.py`, `bound_probe_long.py` and `bound_probe_flow_long.py` now
  record python/scipy/HiGHS versions for future runs. Shipped measured
  artifacts are never hand-patched.
- Spacing is still computed in the CSVs but was removed from the manuscript
  scope.
- SOTA extension: NRV-MOEA (Hua et al., 2024) and HEA (Liu et al., 2023) are
  faithful ports of the authors' PlatEMO implementations (Tian et al., 2017,
  acknowledged and cited per its copyright terms), run under the identical
  shared protocol on the 12 benchmark instances (720 new runs) and on the
  Beijing case (60 new runs). The published main and Beijing tables therefore
  carry six algorithms (235 wins / 5 draws / 0 losses out of 240; on Beijing
  10 wins robust to multiplicity control, 3 suggestive, 7 draws out of 20).
  The coupling/ablation subsets use 30 seeds; the Beijing 100-seed recheck
  covers all six algorithms (`run_beijing100_sota.py`). The new baselines
  contribute no
  points to any pooled benchmark reference front, and on Beijing NRV-MOEA only
  shares the existing MOEA/D tail point while HEA contributes none, so all
  frozen four-algorithm indicators stay byte-identical. Three borderline
  Beijing Hypervolume marks (p = 0.042, BH-adjusted p = 0.070) do not survive
  FDR control and carry a dagger in the published table; the bold/underline
  marks keep the prespecified rank-sum protocol. The ports inherit shared
  random immigrants (~10% of offspring) and the shared external archive; this
  behavioral deviation is disclosed in the manuscript and controlled by
  `run_noimmigrant.py` (the win/draw/loss pattern is unchanged).

## Release adaptations

Relative to the authors' frozen working directories, all differences are
non-algorithmic: absolute path constants were replaced by package-relative ones;
`verify_results.py` checks the published bold/underline mark scheme and skips the
5-ε exact and instance-averaged coupling/ablation checks (those tables are
covered by `gen_exact30_table.py`, `verify5.py` and `_verify30_partial.py`);
runtime emission is opt-in; `reproduce_chain.sh` and `gen_exact30_table.py` were
added for orchestration; and `aggregate_beijing` gained an optional `prefix=""`
parameter (default unchanged) to isolate the 100-seed robustness outputs. The
SOTA extension is purely additive (new `hemtirp/sota_baselines.py` module plus
the `*_sota*.py` runners/stats/tables/verifier and their tests; no frozen file
modified): `verify_results.py` and `verify5.py` read the six-config
`sota_beijing_*` CSVs for the published Table 16 while the frozen four-config
Beijing CSVs stay checked against `raw_beijing.json`, and `verify_sota.py`
re-derives the pooled main and Beijing results, BH/paired robustness and the
published six-algorithm table cells on a third code path. The `hemtirp/` core
is shared across the three directories with two intentional differences:
`supplements/` and `decoder_candidate/` parameterize the design constants
(quota divisor, days-LS trials, cap divisor; defaults identical to `code/`),
and `decoder_candidate/` carries the candidate decode fix plus a
pre-correction `exact.py` snapshot. In `code/`, `exact.py` carries the
corrected per-position activity link; the pre-correction model is retained as
`exact_v1_frozen.py` for provenance, and the correction changes no reported
optimum.
