# Week 2: drafts for GitHub (PRs and Week 3 issues)

Nothing here has been posted. The Week 2 work is uncommitted in the working tree. Below is a suggested way to
split it into branches and PRs, the PR texts (each closes one of issues #1-#4), and the Week 3 issues to create.

## Suggested branches and commits

| Branch | Files | Closes |
|---|---|---|
| `feat/reasoning-week2` | `interfaces.py` (solver uses `SolveResult.message`), `reasoning/explain.py`, `reasoning/solver.py`, `reasoning/baselines.py`, `scripts/bench_encoding.py`, `tests/test_reasoning.py`, `docs/reasoning.md`, `docs/interfaces.md` | (no issue; Task 3) |
| `feat/vision-robust` | `vision/grid_detect.py`, `vision/cell_extract.py`, `synth/noise.py`, `scripts/eval_grid_detect.py`, `tests/test_vision.py`, `tests/test_noise.py`, `docs/vision.md` | #2 |
| `feat/perception-cnn` | `perception/*`, `synth/render.py`, `scripts/render_synthetic.py`, `scripts/make_digit_dataset.py`, `tests/test_dataset.py`, `tests/test_perception.py`, `.github/workflows/ci.yml`, `docs/perception.md`, `docs/synthetic-data.md` | #1 |
| `feat/e2e-harness` | `pipeline.py`, `configs/`, `scripts/run_e2e.py`, `scripts/summarize_e2e.py`, `scripts/tune_threshold.py`, `scripts/label_real.py`, `data/real/README.md`, `.gitignore`, `tests/test_e2e.py`, `tests/test_pipeline.py`, `docs/evaluation.md`, `README.md`, `docs/dataflow.md`, `docs/progress.md` | #3, #4 (tooling part) |

Merge order: reasoning → vision → perception (its dataset depends on the vision code) → harness. Checked on
2026-11-04 by replaying the four commits in a fresh clone: ruff + pytest pass after each one (58 / 72 / 77 / 85
tests). This file itself is working notes and is not committed.

## PR texts

### feat(vision): robust grid detection and cell cleaning (closes #2)

Detection now proposes quadrilaterals from three binarisations (plain, denoised, CLAHE), ranks them by shape,
verifies them by their internal line structure (projection profiles) and refines corners to the centre of the
border line. Cells get border-touching line remnants erased, brightness normalised and the digit centred.
Cleaning never decides "empty". Adds `lighting` and `clutter` degradations and extends `eval_grid_detect.py`
to a table of noise type × severity.

Results on 50 held-out renders per cell: 100% success in every condition (6 noise types × 4 severities + clean),
with mean corner error 0.6-1.2 px. The Week 1 detector managed 22% at Gaussian noise severity 1.0, and its error
was 1.7 px. Details: docs/vision.md.

Note: the crop function changed, so the digit dataset was regenerated (perception PR).

### feat(perception): CNN, temperature scaling, CNNPerceiver (closes #1)

Dataset regenerated from 2,000 train, 300 val and 200 test renders in disjoint font families. Crops are cut from
**detected** corners with `extract_cells`, the pipeline's own code path. Small CNN (32-64-128, 288k parameters),
AdamW, cosine schedule, early stopping on val loss, no class rebalancing (reason in docs/perception.md).
Temperature fitted on val. CI now installs CPU-only torch so the perception tests run.

Numbers: see docs/perception.md (val/test accuracy, per-class accuracy, confusion matrices, NLL/ECE before and
after calibration).

### feat(eval): end-to-end harness, real-photo tooling (closes #3; part of #4)

`run_e2e.py` (config-driven, resumable, one row per image × method, records which stage failed),
`summarize_e2e.py`, `tune_threshold.py` (tau chosen on val), JSON configs, the capture protocol in
`data/real/README.md` and `label_real.py`. The pipeline CLI saves a visualisation, and vision failures return
`SolveResult(status=ERROR, message=...)`. #4 stays open until the 40 photos are taken and labelled.

## Week 3 issues to create

### Full noise sweeps (label: evaluation, milestone Week 3)
Run `run_e2e.py` with the CNN perceiver on full-size noisy test sets: 200 images per (noise type, severity), with
severities 0, 0.25, 0.5, 0.75 and 1.0 for rotate, blur, gaussian_noise, jpeg and lighting, plus combined specs.
Plot % solved and cell accuracy before/after against severity for each method. Report n and confidence intervals.

### Ablations (labels: reasoning, perception)
- calibration on/off (`CNNPerceiver(use_temperature=False)`)
- weighted vs unweighted MaxSAT
- SCALE sensitivity (100 / 1000 / 10000) and EPS (1e-4 / 1e-6 / 1e-8)
- `require_unique` on/off and its runtime

Same test images for every variant; report % solved, overrides and broken readings.

### Real-photo evaluation (labels: vision, evaluation)
Collect and label 40 photos following data/real/README.md, then run `run_e2e.py` on `data/real`. Compare with
`test_clean`, break down failures by stage and by source (newspaper, book, screen, print), and decide whether the
synthetic renders need to be made harder.

### Failure-case gallery (label: evaluation)
For every failure in the Week 3 runs, save the pipeline visualisation, grouped by failure stage. Pick about 10
representative cases for the report, with a one-line diagnosis each.

### Demo UI (label: evaluation)
Live demo for the viva: upload or photograph a puzzle → detected grid → CNN reading with confidences → solution with
overrides and their unsat-core explanations. Streamlit or a small Flask page around `pipeline.run` and
`pipeline.visualize`.
