# Experiment log

## Repository milestones

| Date | Milestone | Evidence |
|---|---|---|
| 2026-12-16 | Implemented notebook workflow from manuscript Chapters 1–3 | Notebook 00–05, experiment and degradation YAML, experimental protocol |
| 2026-12-16 | Notebook 02 completed the read-only release audit | All 6,332 RGB image/TXT pairs decoded and rasterized in memory at 1024 × 1024. No pair or polygon errors. |
| 2026-12-16 | Cross-class annotations overlap | 635 train, 178 validation and 74 test images. The proposed precedence rule affects 17,682,931 pixels in total. |
| 2026-12-16 | Duplicate image bytes cross the official splits | 103 SHA-256 groups span splits: 76 train/validation, 20 train/test and 7 validation/test. 20 of 600 test files have an exact train match. Report this dependence when interpreting the official-split scores. |
| 2026-12-16 | Synthetic workflow verified | Six notebook defaults executed in memory. Shared self-checks passed. A six-pair temporary fixture verified mask generation, manifest integrity, overwrite refusal, missing-lock rejection and E1/E2 sample order. |
| 2026-12-16 | Notebooks 00–05 executed end to end using the pdd2026 CUDA kernel | Notebook 02 saved the audit under `data/splits/`. Notebook 03 built and hash-verified 6,332 processed pairs. Notebook 04 previewed a train sample from that manifest. Notebook 05 completed both U-Net pilots. |

## Proposed settings and decisions

| Item | Source | Status |
|---|---|---|
| Main training, loss and degradation values | Manuscript §3.5 Tables 9 and 10 and §3.2 | Pending matched pilots and team freeze |
| Patching mapping | Manuscript §3.3 and local data.yaml | Table 8 omission requires manuscript correction |
| Signed mIoU drop | Manuscript Eq. 8 and AGENTS.md | Standardize wording in the manuscript |
| Overlap resolution, rounding and blur borders | Experimental protocol | Proposed; inspect actual overlap cases before approval |
| Fixed test seed and pilot budget | YAML and experimental protocol | Proposed; review before approval |
| Official split overlap | Read-only SHA-256 audit of image bytes | Preserve published split; document reporting limitations with team before protocol freeze |

## Run registry

Use each run's completion.json, history.jsonl and best.pt hash as the source of run evidence. Record the run ID, experiment, seed, phase, Git revision, model and dataset fingerprints, environment, best epoch and completion status after each run.

| Run ID | Phase | Seed | Train / clean validation batches | Best epoch | Clean validation foreground mIoU |
|---|---|---:|---:|---:|---:|
| `E1-seed42-9eed962e2be8` | Pilot | 42 | 4 / 4 | 1 | 0.0181 |
| `E2-seed42-56f788073f61` | Pilot | 42 | 4 / 4 | 1 | 0.0160 |

The pilot metrics come from a small validation subset. They establish that the training and checkpoint path works at the configured resolution and batch size. They do not establish which arm is better. At the time of these U-Net pilots on 2026-12-16, E3/E4 matched pilots, team approvals and main runs were pending.

## Notebook functions and Chapter IV provenance

Both training implementations now live in notebook 01. The four completed
seed-42 runs and their evaluation still use the source fingerprints from
Git commit 89ea423ef76f. The existing lock verifies those completed runs.
New main training requires approval for the current notebook sources.
