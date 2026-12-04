# Automotive Ultrasonic Perception

**Classical Signal Processing · Geometric Localization · DOA · Lightweight ML · Multi-Target Tracking**

An Engineering Research & Applied AI portfolio project by George X. Ji, Ph.D.

**Status:** Simulation-verified research prototypes; documentation release. Not production software or an automotive safety qualification.

## Research objective

Develop and evaluate short-range automotive ultrasonic perception algorithms using physical models, robust classical processing and selectively integrated machine learning. Establish strong classical baselines before evaluating ML gains under explicit coverage, precision, latency and false-alarm constraints.

## Research tracks and technical reports

| Track | Scope | Report |
|---|---|---|
| Overview | 12/8/4 USS research program and interim results | [Interim research report (EN)](docs/USS_Interim_Research_Report_EN.pdf) |
| A | 12 USS robust localization and tracking, V0.49–V0.54 | [Extended technical report (EN)](docs/12USS_V049_V054_Extended_EN.pdf) |
| B | 4 USS TOF-only range perception, V1.0 | [Technical report (EN)](docs/4USS_TOF_RPE_V1.0_EN.pdf) |
| C | Generic 4 USS range + simulated DOA, V1.1-C9 | [Full technical report (EN)](docs/4USS_RPE_DOA_V1.1_Technical_Report_EN.pdf) |
| C | Generic 4 USS embedded ML contribution, V1.1 | [Evidence brief (EN)](docs/4USS_RPE_DOA_V1.1_ML_EN.pdf) |
| D | Vehicle-specific geometry simulation (Highlander) | Planned portfolio addition; no real-vehicle validation claimed |

## Track A — Coverage-constrained 12 USS perception

A 12-sensor, three-pair geometric localization pipeline generates circle-intersection hypotheses, checks cross-sensor range consistency, filters candidates, applies spatial non-maximum suppression (NMS), and performs Kalman tracking with continuity-aware global assignment.

The study compares robust residual statistics with logistic regression, LightGBM and MLP classifiers at a required target-coverage operating point. Trimmed RMS with density-specific thresholds was selected for the C++20 implementation. It discards the two largest of twelve sorted nearest-echo residuals before computing RMS.

### V0.54 paired robustness benchmark

340 runs and 730,000 processed synthetic frames across both variants (365,000 per variant), with two moving targets. Report: pp. 1, 12–13.

| Metric | Original F4 | Trimmed RMS + F4 |
|---|---:|---:|
| Approximate identity switches | 5,851 | 143 |
| ID switches / 1,000 frames | 16.030 | 0.392 |
| Tracking precision | 94.441% | 99.9812% |
| Tracking coverage | 98.820% | 98.6953% |
| False track confirmations | 20,846 | 117 |
| Scenario-level acceptance | 2/13 | 13/13 |
| Maximum run-level P99 latency | 1.129 ms | 1.324 ms |

Identity switches decreased by 97.56% and false confirmations by 99.44%. Coverage decreased slightly. Precision and coverage are frame-weighted means of per-run ratios. Scenario-level acceptance is based on scenario means; 8 proposed-system runs missed tracking coverage and 12 missed candidate coverage. Runtime was measured on Apple M5, not an automotive ECU.

### Preliminary 8 USS classical perception

The interim research report (p. 4) records 100% tracking precision, 93% coverage, zero identity switches and 2.982 ms P99 latency. A separate persistent-clutter evaluation reports approximately 89% coverage at 100% precision. These preliminary results have a smaller validation scale than the 12 USS study and were not independently revalidated for the English interim report.

## Track B — Four-sensor TOF range perception

The frozen RPE V1.0 study estimates the nearest validated range and coarse warning zones, not 2-D object positions or track identities. It compares classical multi-velocity evidence (Q7), selective LR/LightGBM/MLP, temporal CNNs, attention, adaptive fusion and sequential confidence.

| Validation result | Value |
|---|---:|
| Synthetic cases / mode records | 27,360 / 136,800 |
| Full-grid L1 moving nearest accuracy, CNN37 | 89.248% |
| Gain over Q7 | +0.944 percentage points |
| Heldout L1 E3 nearest accuracy, sequential MLP | 90.469% |
| Apple M5 timed calls | 4,000 |
| Maximum observed timed-call latency | 21.236 ms |
| Timed calls exceeding 50 ms | 0 |

No full-grid configuration met all five average requirements. Persistent and coherent L1 clutter produced frame false-alarm rates of 57.037% and 100% respectively. The synthetic TOF model does not provide calibrated acoustic waveform evidence. See report pp. 1–3 and 15–16.

## Track C — Generic four-sensor range + DOA perception

The generic G0 layout combines simulated range and DOA, geometric localization, echo recovery, constrained spatial association, covariance-aware KF/EKF state estimation, single-sensor track continuation and dormant-track re-identification. DOA is simulated, not a measured waveform-level angle estimator. Single-sensor measurements do not initialize confirmed tracks in the V1.0 design.

### V1.1 — Frozen C9 system evaluation

The latest full English technical report documents B5 classical temporal association, KF/EKF, R6 dormant memory, 15-feature LR echo recovery, 30-feature LR spatial association, and LightGBM/MLP track management. The 54-feature causal MLP has 1,025 trainable parameters. The system outputs position, velocity, range, azimuth, track ID, covariance and support.

| Metric | V1.0 reference | V1.1 C9 |
|---|---:|---:|
| Legacy Grid precision | 99.5406% | 99.7620% |
| Legacy Grid coverage | — | 97.0486% |
| Legacy Grid identity switches | 48 | 6 |
| Matched multi-target precision | 88.0756% | 91.2786% |
| Matched multi-target coverage | — | 93.0041% |
| Long-duration precision | 77.2253% | 80.3641% |
| Formal gates (different protocols) | 22/32 | 25/34 |

The evaluation comprises 3,262,272 algorithm-configuration frame replays, not unique input frames; the matched 1–4-target suite includes 116,640 target instances. Nine C9 gates remain unmet. The 48-to-6 legacy identity-switch improvement is primarily due to classical B5, not embedded ML. See the V1.1 technical report, pp. 1–4. Official model binaries still require hash verification on the Mac.

### V1.1 — Embedded ML contribution

Frozen C9 was evaluated on 17,280 fresh input frames and 21,600 true target instances without retraining. The paired ablation compares three ML layers and classical controls.

| Mode | TP | FP | Precision | Coverage | Internal IDSW |
|---|---:|---:|---:|---:|---:|
| V10 | 20,179 | 1,850 | 91.602% | 93.421% | 350 |
| C0 | 20,246 | 1,728 | 92.136% | 93.731% | 208 |
| C6 | 20,193 | 1,282 | 94.030% | 93.486% | 208 |
| C9 | 20,205 | 1,383 | 93.594% | 93.542% | 207 |
| NO_ML1 | 19,923 | 1,338 | 93.707% | 92.236% | 193 |
| NO_ML2 | 20,161 | 1,327 | 93.824% | 93.338% | 219 |
| CLASSICAL | 19,920 | 1,641 | 92.389% | 92.222% | 209 |

- ML1 echo recovery: +1.306 percentage points of coverage, with 45 additional false outputs.
- ML2 spatial association: 5.20% relative reduction in pre-tracking wrong links; internal ID switches 219 to 207, with 56 additional false outputs.
- ML6.3 C9 management: 19.97% fewer fresh false outputs versus the reported B5 comparison, with a 0.190 percentage-point coverage cost.
- Combined ML layers: 15.72% fewer false outputs and +1.319 percentage points of coverage versus CLASSICAL, using the reported unrounded comparison.

The B5 classical continuity improvement (48 to 6 legacy ID switches) is attributed to AI-assisted classical algorithm development, not embedded ML. Individual ML contributions are conditional and not additive. C9 passed 25 of 34 gates; coherent ghosts, association, full-pipeline timing and several fresh coverage/false-alarm/confirmation targets remain unresolved. Severe DOA loss is not solved. See the two-page V1.1 evidence brief.

## Engineering methodology

```mermaid
flowchart TD
    A[Physical and measurement modeling] --> B[Classical processing baseline]
    B --> C[Geometric consistency and data association]
    C --> D[Optional lightweight ML enhancement]
    D --> E[Temporal estimation and tracking]
    E --> F[Independent evaluation and acceptance gates]
    F --> G[Freeze candidate and document limitations]
```

This diagram summarizes the research approach rather than a single shared implementation. Track B is range-only. Track A and Track C use different sensor layouts and test protocols; their percentages are not directly comparable.

## Evidence and reproducibility

The five original English PDF reports are included unchanged apart from filenames. [Benchmark summaries](benchmark/README.md) provide report-derived numerical extracts, not raw observations or independently rerun experiments. Source code, model weights, full configurations and raw benchmark logs are not part of this documentation release. Full reproduction is therefore not yet supported by this repository. The V1.1 technical report notes that official model binaries must be inserted and hash-verified on the Mac.

All reported measurements are synthetic perception experiments or host-computer runtime measurements. No real-vehicle sensing performance, calibrated acoustic propagation, automotive certification or production readiness is claimed.

## Research roadmap

- Archive exact frozen implementations, configuration files, model hashes and benchmark logs when publication clearance permits.
- Extend preliminary 8 USS validation and document waveform-level DOA research when evidence is available.
- Investigate coherent and persistent clutter, severe DOA loss and high-load pipeline latency.
- Evaluate vehicle-specific sensor geometry separately, followed by calibrated real-sensor validation.

## Citation and rights

Please cite the relevant technical report by its original title, version and date. The reports retain their original attribution. No open-source or redistribution license is granted by this repository draft; publication and licensing are subject to the rights holder's approval.

[Research profile](https://github.com/gxji-2026)
