# Evaluating Combined Degradation-Based Image Augmentation for Robust Pavement-Deformation Semantic Segmentation with U-Net and DeepLabV3+ on PDD2026

**Project Status:** Initial Setup

## Research Overview

This repository hosts the experimental notebooks, configuration templates, and documentation for an academic controlled empirical study comparing **U-Net** and **DeepLabV3+** (both using a shared ResNet34 encoder) under **combined degradation-based image augmentation** on the **PDD2026 Version 2** pavement-deformation dataset.

All experimental configurations share the same dataset partition, preprocessing pipeline, loss formulation, training protocol, and evaluation metrics to isolate the effects of model architecture and combined degradation augmentation under clean and corrupted test conditions.

## Research Objectives

1. Establish a reproducible, controlled experimental protocol for semantic segmentation of five pavement-deformation classes on PDD2026 Version 2.
2. Evaluate the clean and corrupted segmentation performance of U-Net and DeepLabV3+ with and without combined degradation-based training augmentation.
3. Quantify within-architecture and cross-architecture robustness under single and combined test-time image corruptions (Gaussian noise, Gaussian blur, brightness/contrast shifts, and combined corruption).

## Dataset Information

- **Dataset:** PDD2026 Version 2
- **Reference:** https://data.mendeley.com/datasets/fgtjn9kjkd/2

| Parameter | Specification |
|---|---|
| Dataset | PDD2026 Version 2 |
| Total images | 6,332 |
| Training images | 4,450 |
| Validation images | 1,282 |
| Test images | 600 |
| Original resolution | 1024 × 1024 |
| Image format | RGB |
| Annotation format | YOLO Polygon Segmentation |
| Foreground classes | 5 |
| Semantic output classes | 6 |

### Semantic Class Mapping

| Original YOLO ID | Semantic Mask ID | Class |
|---|---|---|
| N/A | 0 | Background |
| 0 | 1 | Depression |
| 1 | 2 | Rutting |
| 2 | 3 | Upheaval |
| 3 | 4 | Pothole |
| 4 | 5 | Patching |

## Experimental Configurations

### Training Configurations

| ID | Architecture | Augmentation | PIC |
|---|---|---|---|
| E1 | U-Net | None | Farros |
| E2 | U-Net | Combined degradation | Farros |
| E3 | DeepLabV3+ | None | Rofa |
| E4 | DeepLabV3+ | Combined degradation | Rofa |

### Test Conditions

| ID | Condition |
|---|---|
| T0 | Original test images |
| T1 | Gaussian noise |
| T2 | Gaussian blur |
| T3 | Brightness/contrast |
| T4 | Combined corruption |

## Repository Structure

```text
pdd2026-robust-segmentation/
├── notebooks/
│   ├── 00_environment_check.ipynb
│   ├── 01_shared_functions.ipynb
│   ├── 02_dataset_exploration.ipynb
│   ├── 03_dataset_preprocessing.ipynb
│   ├── 04_degradation_pipeline.ipynb
│   ├── 05_unet_training.ipynb
│   ├── 06_deeplabv3plus_training.ipynb
│   ├── 07_model_evaluation.ipynb
│   └── 08_results_analysis.ipynb
├── configs/
│   ├── experiment.yaml
│   └── degradation.yaml
├── data/
│   ├── raw/
│   ├── processed/
│   │   ├── train/{images,masks}/
│   │   ├── val/{images,masks}/
│   │   └── test/{images,masks}/
│   ├── splits/
│   └── corrupted_test/{T0,T1,T2,T3,T4}/
├── experiments/{E1,E2,E3,E4}/
├── outputs/{figures,tables,predictions,metrics}/
├── docs/
│   ├── experimental_protocol.md
│   ├── dataset_documentation.md
│   ├── environment_specifications.md
│   └── experiment_log.md
├── requirements.txt
├── .gitignore
└── README.md
```

## Research Team

| Member | Primary Responsibility |
|---|---|
| Farros | E1 (U-Net Baseline), E2 (U-Net + Combined Degradation Augmentation) |
| Rofa | E3 (DeepLabV3+ Baseline), E4 (DeepLabV3+ + Combined Degradation Augmentation) |

## Dataset Reference

- PDD2026 Version 2 (Mendeley Data): https://data.mendeley.com/datasets/fgtjn9kjkd/2
