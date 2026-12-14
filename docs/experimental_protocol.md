# Experimental Protocol

**Status:** Placeholder — Initial Setup

## 1. Study Title and Objective

**Title:** Evaluating Combined Degradation-Based Image Augmentation for Robust Pavement-Deformation Semantic Segmentation with U-Net and DeepLabV3+ on PDD2026

> _Placeholder: Document research questions, hypotheses, and controlled empirical evaluation scope._

## 2. Controlled Experimental Matrix

| ID | Architecture | Encoder | Augmentation | PIC |
|---|---|---|---|---|
| E1 | U-Net | ResNet34 | None | Farros |
| E2 | U-Net | ResNet34 | Combined degradation | Farros |
| E3 | DeepLabV3+ | ResNet34 | None | Rofa |
| E4 | DeepLabV3+ | ResNet34 | Combined degradation | Rofa |

## 3. Shared Controls and Invariants

All configurations (E1–E4) MUST share identical:
- Dataset partition (train / validation / test split)
- Preprocessing and YOLO-polygon-to-mask conversion rules
- Input normalisation and resizing strategy
- Encoder backbone (ResNet34)
- Combined loss formulation and weighting
- Optimiser, learning rate schedule, batch size, and epoch budget
- Random seed protocol across independent runs
- Checkpoint selection criterion and evaluation metrics

> _Placeholder: Record finalised shared rules after pilot runs and team alignment._

## 4. Training-Time Augmentation Protocol

> _Placeholder: Specify exact degradation operations, probabilities, parameter ranges, and transformation order for E2 and E4 (linked to `configs/degradation.yaml`)._

## 5. Test-Time Corruption Protocol

| ID | Condition | Description |
|---|---|---|
| T0 | Clean Baseline | Original uncorrupted test images |
| T1 | Gaussian Noise | Deterministic additive Gaussian noise |
| T2 | Gaussian Blur | Deterministic Gaussian blur |
| T3 | Brightness/Contrast | Deterministic brightness/contrast adjustment |
| T4 | Combined Corruption | Deterministic combined degradation |

> _Placeholder: Specify fixed corruption seed, severity parameters, and validation checks to ensure all models are evaluated on identical corrupted test files._

## 6. Evaluation Metrics and Statistical Reporting

> _Placeholder: Define exact equations and aggregation rules for Class-Wise IoU, Foreground mIoU, Dice Score, Robustness Drop, Confusion Matrix, and multi-run Mean ± SD reporting._

## 7. Governance and Change Control

> _Placeholder: Define rules for modifying `configs/experiment.yaml`, `configs/degradation.yaml`, and `notebooks/01_shared_functions.ipynb` before and after protocol freeze._
