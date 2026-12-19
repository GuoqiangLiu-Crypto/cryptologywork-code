# Fixed-key differential analysis of RECTANGLE-80: code and data

This archive holds the data and the programs behind the paper *Fixed-key differential analysis of
RECTANGLE-80* (in Chinese, Journal of Software). It covers the two 14-round differential
characteristics TREC1 and TREC2 of RECTANGLE used in the 18-round attack, the truncated models
built on them, and the exact right-pair counts for 8260 master keys.

## Start here

```
python recompute_from_csv.py
```

It needs nothing but `right_pair_counts.csv` and the standard library. It recomputes the measured
column of Table 3 (with Wilson 95% intervals) and the two mean counts of Section 4.2, compares each
with the value printed in the paper, and exits 0 only if every one of them agrees.

## The table of counts

`right_pair_counts.csv` — one row per sampled master key, 8260 rows:

| column | meaning |
|---|---|
| `phase` | `exploration` (620 keys), `confirmation` (3640), `validation` (4000) |
| `id` | key identifier, also the name of the raw solver output under `results/` |
| `characteristic` | `TREC1` or `TREC2` |
| `master_key_hex` | the 80-bit master key, 20 hex digits, most significant first |
| `stratum` | the sampling stratum, as pre-registered |
| `class_state` | the class label of the key under the model of Hu et al. |
| `lambda_C0` | the model value of that class, counted in right pairs |
| `right_pairs` | the exact number of right pairs of the full 14-round characteristic |
| `status` | `EXACT` for every row: the count is complete, not a bound |

A right pair is an unordered plaintext pair that follows the characteristic through all 14 rounds,
so the fixed-key probability is `right_pairs * 2^-63`.

`pre_registration.md` lists the quantities that were fixed before the keys of each phase were drawn.

## Layout

The programs span four of our working directories and locate their inputs relative to each other,
so the directories are reproduced here rather than flattened:

| directory | contents |
|---|---|
| `右密钥分层实测_20261023` | right-key stratified measurement: counting, sampling, models, analysis, and the data files they wrote |
| `模型构造认证_20261001` | the RECTANGLE reference implementation, the relations of a characteristic, and the wire-relaxed models |
| `原文同条件改进_20261001` | exact class distributions under the real key schedule, the Walsh machinery, the two characteristics |
| `长轮改进` | the CNF encoding shared by the counting scripts |

### Programs

In `右密钥分层实测_20261023`:

* counting — `count_pairs.py` (the CNF encoding and the blocking-clause loop of Algorithm 1),
  `count_one.py`, `run_counts.py` (parallel runner with checkpointing), `strata.py` (uniform
  sampling inside a given class), `common.py` (shared paths);
* sampling lists — `make_manifest.py`, `make_manifest_p2.py`, `make_manifest_p3.py`, one per phase;
* models — `qdt_engine.py` with its driver `run_qdt.py` (quasidifferential trail enumeration),
  `select_wires.py` (correlation weight per wire and the retained set), `refine_models.py`,
  `threshold_sweep.py`, `envelope_rank.py` (the rank of a model), `span_exact.py` with its driver
  `run_span.py`, `window_span.py` (shortest unsatisfiable window of consecutive rounds);
* theory and characteristics — `theory_numbers.py` (the exact class distributions and the bounds of
  Section 3), `model_predictions.py`, `enum_chars.py` (MILP enumeration of the characteristics of a
  differential), `enum_diff_iii.py`, `diff_models.py`, `schedule_alias.py`;
* analysis — `analyze.py`, `analyze_p2.py`, `analyze_p3.py`, `analyze_refined.py`,
  `analyze_ablation.py`, `ablation_indep.py` (the key-schedule ablation), `unsat_core.py`,
  `classify_zeros.py`, `paper_numbers.py`, `paper_numbers_extra.py`;
* checks — `selfcheck.py` and `check_model_values.py`, the independent recomputation of every class
  label and of every model value by variable elimination.

`qdt_engine.py` and `span_exact.py` are loaded by their drivers, which set the search path first;
`run_span.py` takes a job file as its only argument.

### Data

`results/` holds the raw solver output, one file per key: 8260 from CaDiCaL and 660 from Glucose 4,
the latter being the independent recount reported in Section 4.1. Each file carries the right pairs
themselves, so any count can be replayed.

The other data files are the sampling lists (`manifest*.json`), the wire sets frozen before the
validation keys were drawn (`frozen_wire_sets.json`: `B` is the set `C0` of the model of Hu et al.,
42 and 45 wires; `Mstar` is the expanded model, 131 and 92), the enumerated trails
(`qdt_TREC*.json`), the exact class distributions and bounds (`theory_numbers.json`,
`result_standard_case*/`), the per-key model values, the shortest unsatisfiable windows
(`span_exact.json`), and the per-phase analyses (`phase2_confirmatory.json`,
`phase3_confirmatory.json`, `paper_numbers*.json`).

### Names used in the code

The code predates the paper and uses shorter internal names:

| in the code | in the paper |
|---|---|
| `case 1`, `case 2` | TREC1, TREC2 |
| `B`, `author_*`, `q0`, `lam` | the model of Hu et al. and its wire set `C0` |
| `Mstar`, `M*` | the expanded model |
| `q9`, `C9` | the model of `C0` plus the nine wires that the threshold dropped |
| parts `A`, `B`, `C` of a manifest | the class-conditional, population and validation samples |

## Environment

Python 3.14, PySAT 1.9.dev15 (CaDiCaL 1.9.5, Glucose 4), Gurobi 13.0.3, NumPy, SciPy. The counts
were produced on an Intel Core i9-13905H with 31.7 GB of memory; the three phases took about 4.9
hours of wall clock time with 12 processes, 44.5 hours of solver time in total, a median of 8.6 s
per key.

## Provenance, and what is not here

The two 14-round characteristics in `原文同条件改进_20261001/source/data/differential_trails/` are
transcribed from Appendix E of the RECTANGLE design paper. The transcription is checked before it is
written: the differences compose under the row shift, their weights are 63 and 66, and the endpoints
are `0020000600000000` and `0004000000000020`, all as the design paper states.

The constraint files `cons_14R_1.py` and `cons_14R_2.py` of Hu et al. are **not** redistributed
here. They are in the authors' repository `Qtarox/decoupling-QD`, at commit
`599ef49a183fa7f827e815a0a9d8dd441ccc1bcd` in our reading of them; place them under
`原文同条件改进_20261001/source/RECT_SOLVER/CONS/` to run `paper_numbers.py`,
`paper_numbers_extra.py`, `span_jobs.py`, or anything else that calls `author_edges`. Everything
else runs without them, because the wire set those files determine is also in
`frozen_wire_sets.json` under the name `B`: 42 wires for TREC1 and 45 for TREC2, over rounds 1 to
13, which is how the two can be compared directly.

The closing block of `paper_numbers_extra.py` computes the exact law of a GIFT-64 model. That cipher
appears nowhere in this paper; the block needs the GIFT constraint files of Hu et al. and modules of
another of our working directories, and neither is included here.
