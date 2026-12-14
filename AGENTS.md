# AGENTS.md — PDD2026 Robust Segmentation

## Mission and scope
Research repository for **Evaluating Combined Degradation-Based Image Augmentation for Robust Pavement-Deformation Semantic Segmentation with U-Net and DeepLabV3+ on PDD2026** (AICT journal format). This is a controlled empirical comparison, not a new architecture or production application. Use Jupyter notebooks as the executable interface; do not create a `src/` package unless explicitly requested. Do not claim an improvement before actual results exist.

## Read before editing
1. `docs/experimental_protocol.md` (methodology and decisions).
2. `configs/experiment.yaml` and `configs/degradation.yaml` (numeric source of truth).
3. `docs/experiment_log.md` and `docs/dataset_documentation.md`.
4. `notebooks/01_shared_functions.ipynb` (shared implementation).
5. If present, `docs/protocol_lock.json` (approved fingerprint). Do not modify or regenerate a lock on your own.

The latest manuscript provided by the team is the academic source. If manuscript, protocol, YAML and code disagree, report the exact discrepancy to Farros and request a documented resolution before main training. Do not quietly reinterpret the research design. Do not assume a notebook output is evidence without matching run metadata.

## Ownership and task boundaries
| Member | Primary responsibility | Files / outputs |
|---|---|---|
| Farros (integrator) | U-Net E1/E2; degradation pipeline; methodology integration, protocol decisions, central evaluation | `04_degradation_pipeline.ipynb`, `05_unet_training.ipynb`, `configs/`, `docs/experimental_protocol.md`, shared review |
| Rofa | Dataset audit, annotation conversion, DeepLabV3+ E3/E4 | `02_dataset_exploration.ipynb`, `03_dataset_preprocessing.ipynb`, `06_deeplabv3plus_training.ipynb`, dataset manifest |
| Surya | Verify mathematical formulation, loss, metric aggregation and robustness drop | Review shared functions, unit tests, `07_model_evaluation.ipynb`, Section 3.2/3.4 |
| Okta | Verify framework, E/T mapping, experimental consistency and qualitative presentation | Review protocol, diagrams, `08_results_analysis.ipynb`, Section 3.1 |
| Farros + Rofa | Environment setup, shared functions, matched pilots, checkpoint exchange, central evaluation | `00_environment_check.ipynb`, `01_shared_functions.ipynb`, `07_model_evaluation.ipynb` |
| All | Review protocol lock and interpret results; Section 4 and 5 writing | Approval records, actual metrics and figures |

Only E1/E2 vs E3/E4 ownership is explicitly settled by the user; other assignments are proposed coordination responsibilities. Do not impersonate team members or record approval without their actual confirmation. When asked to work for a member, restrict edits to that person's tasks and obtain explicit instruction before changing shared configuration or another person's work.

## Non-negotiable experiment controls
- Preserve PDD2026 Version 2 official splits (4450/1282/600), source `data/raw/FinalDataset_1024/{images,labels}/{train,val,test}`. Never write to raw data or reuse YOLO cache as labels.
- Semantic masks are integer PNG: background 0; Depression 1, Rutting 2, Upheaval 3, Pothole 4, Patching 5. Check `data.yaml`; do not invent labels. Missing labels and cross-class overlap require documented handling.
- E1 U-Net baseline, E2 U-Net augmented; E3 DeepLabV3+ baseline, E4 DeepLabV3+ augmented. ResNet34/ImageNet for both. Same training protocol, data order per seed and loss; augmentation must be only training intervention within architecture.
- T0 original, T1 Gaussian noise, T2 Gaussian blur, T3 brightness/contrast, T4 combined in order brightness/contrast → blur → noise. Same noise field and parameters for paired individual and combined tests. No JPEG, motion blur, geometry, extra datasets or test-time adaptation in primary experiment.
- Do not duplicate training or metric logic into owner-specific notebooks. Load `01_shared_functions.ipynb` using `%run`. YAML is the only hyperparameter source. Do not silently reduce batch size, resolution, epochs, or seed count for one laptop.
- Use train/validation only for tuning; no test scores to choose parameters, architecture or checkpoint. Highest clean-validation foreground mIoU selects checkpoint; earliest tie wins. Keep pilot artifacts separate. Do not run long training unless user explicitly asks.
- Foreground mIoU uses pixel counts over entire split, classes 1–5 (not per-image IoU average); report per-class IoU/Dice and signed clean-minus-corrupt drop in percentage points. A lower drop is not sufficient if clean or corrupted performance is poor. Three seeds; mean and sample SD. Do not call this component-wise ablation.
- Software versions must match; training GPU can differ as documented limitation. Centralised inference on one machine. Do not compare training times/FPS across GPUs as architecture efficiency evidence.

## Workflow and gates
1. Inspect current repo, branch, working tree; preserve user edits. Do not create a new repo or overwrite existing dataset/LICENSE.
2. Verify environment, dataset and masks. Run small synthetic tests and pilots on both architectures with baseline and augmented treatments.
3. Document any proposed change in experiment log, update manuscript/ YAML/ shared notebook together, get human approval; rerun affected pilots. No test tuning.
4. Farros collects four actual approvals and uses notebook 04 to lock matching configs, shared code and manifest. The lock requires all four pilot completions with matching environments. Do not bypass gate or falsify pilot files.
5. Run main experiments with unique folders; never overwrite artifacts. Transfer checkpoints, run metadata, history and completion files securely outside Git. Check hashes. Evaluate all on a common system after generating frozen test PNGs once.
6. Export actual tables and figures for BAB IV. Report incomplete runs honestly. Preserve raw per-run results, config fingerprints, environment records and Git commit IDs.

## Git and review
Work on scoped branches, e.g. `research/farros-unet`, `research/rofa-deeplab`, `research/surya-metrics`, `research/okta-framework`. Shared changes require Farros and affected member review. Never force push, expose secrets, upload raw/processed datasets, large checkpoints or personal environment info without permission. Clear notebook outputs before commits unless small verified outputs explicitly requested. Preserve LICENSE already present; do not change data licensing. Use actual Git status, commit IDs and test output in reports. Do not invent citations; current paper reference numbering [22,37] dataset, [35,36] architectures, [9,23,25,34] degradation rationale. Recheck numbering in final manuscript. State blockers and tests not run.
