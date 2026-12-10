CDRL-RJSP
Data repository for the revised manuscript:
Collaborative Dual-Agent Deep Reinforcement Learning for the Reconfigurable Job Shop Scheduling Problem
Houxiang Li, Lixin Cheng, Zhenghui Teng, Yu Zhang
Algorithms (MDPI), manuscript algorithms-4747372 — under revision
This repository holds the training, validation, and test instances, the per-instance
solutions behind every numerical table and figure of the manuscript, and the raw
aggregated experimental data. File names in data in paper.zip encode the item they
support in the revised manuscript (T## = table, F## = figure). Case folders in the
solutions archives carry the same tags in their group column.
Contents
File
Size
Description
instance.zip
37 KB
The 30 benchmark test instances (JSON): 20 random instances case_S/M/L… and the 10 converted Brandimarte instances mk1–mk10 (MK1–MK10 in the paper).
training_set.zip
4.6 MB
The complete training and validation pool (rjsp_training_set/): 1200 training instances (400 S + 400 M + 400 L), 30 validation instances (10 each of S/M/L), index.csv, and val_cpsat_reference.csv.
casa solutions 1.zip
10 MB
Per-instance solutions for the 30 benchmark test instances (30 case folders: caseS/M/L… + MK1–MK10).
casa solutions 2.zip
7.9 MB
Per-instance solutions for the illustrative example (illustrative_T02) and the 10 large 50×10 instances (large_50x10_01–10).
casa solutions 3.zip
25.7 MB
Per-instance solutions for the 10 large 100×20 instances (large_100x20_01–10) and the 15 small instances (small_5x3_01–05, small_8x4_01–05, small_10x5_01–05).
data in paper.zip
58 KB
Aggregated raw experimental data (21 CSV files) underlying the numerical tables and figures of the revised manuscript.
The three casa solutions *.zip files are the "case solutions" archives (one folder
per instance/case); they were split by size only because of the single-file upload
limit of the hosting platform.
Instance sets (cf. Table 6 of the manuscript)
Set
Use
Size
Where
Training
Agent training
S/M/L mixed (S: 20–40, M: 30–75, L: 50–150 operations), 1200 instances
training_set.zip → rjsp_training_set/train/
Validation
Taguchi calibration, model selection
30 (10 each of S/M/L)
training_set.zip → rjsp_training_set/val/
Random test
Main comparison
20 instances caseS…, caseM…, caseL…
instance.zip
Brandimarte
Generalization
MK1–MK10 (converted)
instance.zip
Small
Comparison with exact methods
15 instances (5×3, 8×4, 10×5)
solutions in casa solutions 3.zip; aggregated data in data in paper.zip
Large
Scalability
20 instances (50×10, 100×20)
solutions in casa solutions 2.zip / 3.zip; aggregated data in data in paper.zip
The random instances (training, validation, and the 20 random test instances) are
generated from a common generator with recorded seeds. Processing times lie in
[30, 100], machines offer 2–3 processing configurations with efficiencies in
[0.8, 1.3] and unit-time energy costs in [3.0, 7.0]; switching costs and switching
times follow the settings of Table 7. The Brandimarte conversion assigns each
operation to its eligible machine with the shortest processing time (ties broken by
the smallest machine index) and generates configuration parameters as for the random
instances.
Instance formats
Two JSON schemas are used, one for the training/validation pool and one for the
benchmark test instances.
1. Training and validation instances (training_set.zip)
Each file train_{S|M|L}_####.json / val_{S|M|L}_####.json:
Field
Meaning
name, size_class, n_jobs, n_machines, n_ops
Identity and size (S/M/L).
configs_global
Configuration labels available in the instance (e.g. [1, 2, 3]).
machines
Per machine: n_configs and per-configuration efficiency $\eta$ and unit-time energy cost $r$.
jobs
Per job: list of operations; each operation carries machine, base processing time $p$, and per-configuration duration ($\tilde{p}=p/\eta$) and energy.
switch_cost, switch_time, switch_time_mean
Configuration-switching cost matrix $v_{c,c'}$, switching-time matrix, and mean switching time $\bar{s}$.
h, weights
Objective parameters: time-cost coefficient $h$ and weights $(\omega_m, \omega_{sw}, \omega_{pow})$.
lower_bound
Analytical lower bound of the MILP relaxation.
seed
Generation seed record (master_seed, spawn_key) for reproducibility.
index.csv lists all 1230 instances with split, size_class, name, file,
n_jobs, n_machines, n_ops, lower_bound, and content_md5.
val_cpsat_reference.csv gives CP-SAT reference results on the 30 validation
instances (cost, makespan, energy, switches, gap to the lower bound, solve time).
2. Benchmark test instances (instance.zip)
Each file case_{S|M|L}_{jobs}J_{machines}M_{id}.json or mk{1..10}.json uses the
legacy schema: jobs (per-operation [machine_id, base_processing_time]),
num_machines, machine_modes (per-configuration efficiency, power_cost,
cost), process_cost ($h$), reconfig_cost ($v$), and layout bookkeeping fields
(location, origin_layout, machine_modules, machine_modules_function,
num_module, …). In the manuscript the random instances appear as caseS0001,
caseM0043, caseL0113, etc. (scale letter + ID) and the converted Brandimarte
instances as MK1–MK10.
Per-instance solutions (casa solutions 1/2/3.zip)
Each case folder contains four CSV files:
File
Columns (main)
Content
instance_machines.csv
instance, machine, kappa
Machine list and reconfiguration factor $\kappa$.
instance_operations.csv
instance, op, label, job, pos, machine, p, eta_c1, eta_c2, r_c1, r_c2, dur_c1, E_c1, dur_c2, E_c2, min_energy_config
The instance in tabular form; per-configuration duration $\tilde{p}=p/\eta$ and energy.
schedules.csv
solution_id, op, machine, config, switch_before, switch_time, start, end, energy
Operation-level schedule of every stored solution (machine, processing configuration, switching, start/end, energy).
solutions.csv
32 columns: solution_id, instance, group, method, run, run_type, variant, w_m, w_sw, w_pow, v, s_bar, budget_s, training_set, makespan, n_switches, total_switch_time, switch_time_if_s10, energy_cost, weighted_processing, weighted_switching, weighted_energy, weighted_total_cost, weighted_total_cost_exact, lower_bound, gap_to_lb_pct, semi_active_makespan, idle_inserted, time_s, proven_optimal, source_tables, note
One row per run of every method, with the objective decomposition and the provenance tag group (e.g. T10, T16, T21, F08).
solution_id follows the pattern
{instance}__{group}__{method}__w{wm}-{wsw}-{wpow}_v{v}_s{sbar}[__budget{t}]__r{run}
(e.g. caseS0001__T10__CDRL-G__w0.6-0.1-0.3_v2_s0__r1,
large_50x10_01__F08__CDRL-S__w0.6-0.1-0.3_v2_s0__budget10__r1).
Methods. CDRL-G is the deterministic graph policy (one pass per instance);
CDRL-S is the search-enhanced variant run under a time budget. Baselines include
metaheuristics (GA, IG, SAHG, CADHG, AHG), exact methods (MILP, CP-SAT), dispatching
rules (SPT, LPT, MOR, MinE+rule), and learning-based methods (PPO, Dual-agent PPO,
L2D, Song et al.).
Runs. Column run_type distinguishes training_seed (a learned method evaluated
with one training seed), repeat_run (a repeated run of a stochastic method),
deterministic_single_pass (a single deterministic run), and single_run (one run of
an exact/solver method). Stochastic methods are evaluated with five runs / five
training seeds.
Costs. weighted_total_cost is the weighted objective
$\omega_m\cdot\text{(makespan cost)}+\omega_{sw}\cdot\text{(switching cost)}+\omega_{pow}\cdot\text{(energy cost)}$
under the weights $(\omega_m,\omega_{sw},\omega_{pow})$ and switching cost $v$ recorded
in the same row; weighted_total_cost_exact keeps full precision. gap_to_lb_pct is
computed against the analytical lower bound; on small instances the gap is measured
against the optimum or the best bound (see data in paper.zip → T09_…).
Data in paper
data in paper.zip contains one CSV per numerical item, in long format (one row per
instance, run, or training seed). Mapping to the revised manuscript:
File
Item
Content
T02_illustrative_instance.csv
Table 2
Data of the illustrative example
T03_illustrative_schedules.csv
Figure 1 / Table 3
Operation-level schedules of schemes A and B (machine, configuration, switching, start/end, energy)
T05_milp_model_size.csv
Table 5
Size of the MILP model (variables, binary variables, constraints)
F05_coupling_strength_curve.csv
Figure 5
Coupling strength $\lambda$ vs. TD-error moving average
F06_taguchi_L16_runs.csv
Figure 6
Taguchi $L_{16}$ runs: parameter combinations, replicate mean RPDs, S/N ratios
T09_small_instances_per_instance.csv
Table 9
Small instances: per-instance results of MILP, CP-SAT, GA, CDRL-G, CDRL-S
T10_T11_T19_benchmark_per_run.csv
Tables 10, 11, 19
Benchmark: weighted total cost of every run of every method (per-run raw data)
T12_gap_to_lb_per_instance.csv
Table 12
Gap to the lower bound per instance and method
T12_rpd_per_instance.csv
Table 12
RPD (%) per instance and method
T12_solution_time_per_instance.csv
Table 12
Solution time per instance and method
T13_wilcoxon_recomputed.csv
Table 13
Wilcoxon signed-rank tests with Holm-corrected $p$-values
F08_anytime_gap_summary.csv
Figure 8
Mean gap to the lower bound vs. time budget
F08_F09_T15_large_and_L_per_instance.csv
Figures 8–9, Table 15
Per-instance data on the L and large instance sets
F09_scalability_summary.csv
Figure 9
Solution time and gap vs. number of operations
T15_generalization_benchmark_per_instance.csv
Table 15
Cross-size generalization (training set × test set), per instance
T16_weight_sensitivity_per_instance.csv
Table 16
Sensitivity to the objective weights $(\omega_m, \omega_{sw}, \omega_{pow})$
T17_switching_sensitivity_per_instance.csv
Table 17
Sensitivity to switching cost $v$ and mean switching time $\bar{s}$
T18_cost_breakdown_per_instance.csv
Table 18
Share (%) of the three weighted cost terms
T20_reward_ablation_per_seed.csv
Table 20
Reward-design ablation, per training seed
T21_case_study_caseL0113.csv
Table 21
Case study on caseL0113 (case_L_20J_8M_0113)
S45_large_cdrlg_seed_level_gap.csv
Supplementary
CDRL-G gap to the lower bound per training seed on the 50×10 and 100×20 instances
Notes on the data:
- RPD is the relative percentage deviation with respect to the best mean weighted
total cost over the compared methods; the gap to the lower bound is computed
against the analytical lower bound of the MILP relaxation (on small instances,
against the optimum or the best bound).
- Table 14 (Brandimarte instances on which CDRL-S is not best) can be derived from
T10_T11_T19_benchmark_per_run.csv or from the solutions.csv files of
casa solutions 1.zip. Tables 1, 4, 6–8 summarize the literature, notation, instance
sets, parameters, and compared methods and have no underlying data files. Table 19
shares the per-run data of Tables 10–11. The case-study schedule of Figure 13 is
available operation-by-operation in casa solutions 1.zip → caseL0113/schedules.csv
(rows with method = PPO).
Availability
Everything in this repository is released under the CC BY 4.0 license. The
manuscript's Data Availability Statement points here. The repository provides the
training, validation, and test instances (with their generation seeds) and the raw
experimental results of every run of every method behind each numerical table and
figure of the manuscript.
Reference
Brandimarte, P. Routing and scheduling in a flexible job shop by tabu search.
Ann. Oper. Res. 1993, 41, 157–183.
https://doi.org/10.1007/BF02023073
