# PDD2026 Robust Pavement Segmentation

This research repository evaluates combined degradation-based training augmentation for pavement-deformation semantic segmentation on **PDD2026 Version 2**. It compares U-Net and DeepLabV3+ with a ResNet34 encoder initialized from ImageNet. The study measures segmentation on clean images and four controlled corruption conditions using the official dataset split.

**Seed 42 is complete.** The central evaluation covers four trained models, each tested under five conditions on 600 images. Seeds **43 and 44** are configured but have not been evaluated in this archive. Every reported score represents one run per configuration.

The research question is whether training with a mixture of degradations improves performance on corrupted images while preserving clean-image performance. Compare E2 with E1 for U-Net and E4 with E3 for DeepLabV3+. Read the [scores](#clean-and-combined-corruption-scores) before interpreting the reduction in performance drop.

## Which version should I use?

| Material | Availability and purpose |
| --- | --- |
| [Original seed-42 release](https://github.com/Elnathz/pdd2026-robust-segmentation/releases/tag/pdd2026-seed42) | The paper links to tag `pdd2026-seed42` at `1c6c4c0`. Its source notebooks have no saved cell outputs. The [original report](outputs/chapter4-ffbf043412d4) and evaluation bundle support offline inspection. |
| [Seed-42 v2](https://github.com/Elnathz/pdd2026-robust-segmentation/releases/tag/pdd2026-seed42-v2) | The v2 release page and both downloads below will be publicly accessible once `pdd2026-seed42-v2` is published. They cover the same seed-42 evaluation as the original release. |
| [code.zip](https://github.com/Elnathz/pdd2026-robust-segmentation/releases/download/pdd2026-seed42-v2/code.zip) | Nine notebooks (00–08) with saved outputs and four configuration files. Three local paths in the saved outputs of 00, 07 and 08 are masked. Extract the archive and open the notebooks without running cells. |
| [results.zip](https://github.com/Elnathz/pdd2026-robust-segmentation/releases/download/pdd2026-seed42-v2/results.zip) | English report under `outputs/chapter4-c75b6ac99b5a/`. It contains 12 CSV files, five Markdown tables, six PNG figures, six PDFs and one manifest. Start with `table_13.md` for the full test comparison. |

Both reports reference the same four run IDs, checkpoint and history hashes, and evaluation JSON. All 12 CSV files match byte for byte. The English figures use E1–E4 labels. Saved outputs in notebooks 07–08 retain the Indonesian labels *tanpa augmentasi* (without augmentation) and *dengan augmentasi* (with augmentation). Notebook 08 still names the original report directory. Its Table 16 preview omits middle rows. Use `table_16.csv` for all 100 rows.

The two ZIPs are separate from the original release. Neither contains the Git history, full dataset, model checkpoints or complete evaluation bundle needed to repeat the workflow.

## Repository layout

| Path | What belongs here |
| --- | --- |
| [notebooks/](notebooks/) | Executable workflow and shared functions. See the [notebook guide](#notebook-workflow) before executing cells. |
| [configs/](configs/) | Experiment and corruption parameters, DeepLab training settings and the recorded CUDA reference. |
| [docs/](docs/) | Proposed protocol, dataset notes, environment records and experiment log. Some entries describe earlier plans. |
| `data/` | Local raw files, audit, processed images and masks, and frozen test conditions. A clone provides placeholders. |
| `experiments/E1/` through `experiments/E4/` | Local pilot and main run directories. The repository provides placeholders for these runs. |
| [outputs/](outputs/) | Archived tables, figures, evaluation records, selected predictions and environment reports. |

## Read the published results

Start here to inspect the results without setting up Python or running notebooks.

| Artifact | Contents |
| --- | --- |
| [Table 12](outputs/chapter4-ffbf043412d4/table_12.md) | Training and clean-validation metrics at the selected checkpoints |
| [Table 13](outputs/chapter4-ffbf043412d4/table_13.md) | Foreground mIoU and Dice for all 20 experiment-condition pairs |
| [Table 14](outputs/chapter4-ffbf043412d4/table_14.md) | Signed mIoU drops from clean to corrupted test images |
| [Table 15](outputs/chapter4-ffbf043412d4/table_15.md) | Paired augmentation effects within each architecture |
| [Table 16](outputs/chapter4-ffbf043412d4/table_16.md) | Per-class IoU and Dice for the five foreground classes |
| [Chapter IV export](outputs/chapter4-ffbf043412d4) | The tables in CSV and Markdown, Figures 2–7 in PDF and PNG, and per-run records |
| [Chapter manifest](outputs/chapter4-ffbf043412d4/chapter_manifest.json) | File hashes, experiment fingerprints, evaluated seeds, and run identifiers |
| [Evaluation bundle](outputs/metrics/main-87aef9e25238) | Evaluation JSON with confusion counts, checkpoint hashes, and qualitative prediction masks |

Figure 2 shows [learning curves](outputs/chapter4-ffbf043412d4/fig_2.png). Figures 3 and 4 show [test performance](outputs/chapter4-ffbf043412d4/fig_3.png) and [corruption-specific drops](outputs/chapter4-ffbf043412d4/fig_4.png). Figures 5–7 show [augmentation effects](outputs/chapter4-ffbf043412d4/fig_5.png), [confusion matrices](outputs/chapter4-ffbf043412d4/fig_6.png), and [qualitative comparisons](outputs/chapter4-ffbf043412d4/fig_7.png).

### Clean and combined-corruption scores

| Experiment | Epochs completed | Best epoch | T0 mIoU (%) | T4 mIoU (%) | T0 − T4 (pp) |
| --- | ---: | ---: | ---: | ---: | ---: |
| E1 | 50 | 28 | 36.181 | 11.144 | 25.038 |
| E2 | 50 | 28 | 38.573 | 36.131 | 2.442 |
| E3 | 33 | 23 | 40.260 | 19.480 | 20.780 |
| E4 | 50 | 43 | 43.316 | 42.006 | 1.310 |

The CSV files contain the full-precision [test scores](outputs/chapter4-ffbf043412d4/test_seed_scores.csv), [drops](outputs/chapter4-ffbf043412d4/seed_drops.csv), and [checkpoint selections](outputs/chapter4-ffbf043412d4/selected_validation_runs.csv). Drops are calculated before rounding.

For seed 42, augmentation increased foreground mIoU by **2.392 percentage points on T0 and 24.987 on T4** for U-Net. The corresponding differences for DeepLabV3+ were **3.056 and 22.526 percentage points**. These [paired differences](outputs/chapter4-ffbf043412d4/seed_augmentation_effects.csv) describe this seed only. Variation across training seeds remains unknown.

## Dataset and masks

Use the [official PDD2026 Version 2 release](https://data.mendeley.com/datasets/fgtjn9kjkd/2) and preserve its partitioning. The published split contains **4,450 training**, **1,282 validation**, and **600 test** images, for **6,332** total. Inputs are RGB at **1024 × 1024**. The source labels are YOLO polygon text files.

Place the dataset at the paths below. Notebook 02 checks image and polygon pairs against `data.yaml` and records the inventory in `data/splits/pdd2026-v2-audit.json`. Notebook 03 checks those hashes before building the processed dataset and `data/processed/pdd2026-v2/manifest.json`. Keep the release files in `data/raw/` intact.

```text
data/raw/FinalDataset_1024/
├── images/
│   ├── train/
│   ├── val/
│   └── test/
├── labels/
│   ├── train/
│   ├── val/
│   └── test/
└── data.yaml
```

| YOLO polygon ID | Semantic PNG mask ID | Class |
| ---: | ---: | --- |
| — | 0 | Background |
| 0 | 1 | Depression |
| 1 | 2 | Rutting |
| 2 | 3 | Upheaval |
| 3 | 4 | Pothole |
| 4 | 5 | Patching |

Masks are single-channel integer PNGs. For cross-class overlap, the smaller polygon wins. Equal-area conflicts go to the lower semantic class ID. The configured policy rejects missing or empty labels during the audit and preprocessing. See the [dataset notes](docs/dataset_documentation.md) and [experimental protocol](docs/experimental_protocol.md) for annotation and split assumptions.

## Experiment design

### Training configurations

| Experiment | Architecture | Training augmentation | Stopping rule | Owner |
| --- | --- | --- | --- | --- |
| E1 | U-Net | None | 50 epochs | Farros |
| E2 | U-Net | Combined degradation | 50 epochs | Farros |
| E3 | DeepLabV3+ | None | Up to 50 epochs, patience 10 | Rofa |
| E4 | DeepLabV3+ | Combined degradation | Up to 50 epochs, patience 10 | Rofa |

The paired augmentation comparisons are E2 versus E1 and E4 versus E3. Batch size is 4 at 1024 × 1024. The trainable configurations use AdamW with initial learning rate and weight decay of `0.0001`, cosine annealing, and equally weighted cross-entropy and soft Dice losses. Checkpoint selection uses the highest clean-validation foreground mIoU, with the earliest epoch breaking ties. The same seed fixes data order within each architecture.

For E2 and E4, the training pipeline samples brightness/contrast, Gaussian blur, and Gaussian noise independently with probability 0.5 each and applies enabled transforms in that order. Transforms affect the RGB input. The semantic mask stays aligned and retains its original labels.

Use [experiment.yaml](configs/experiment.yaml) and [degradation.yaml](configs/degradation.yaml) for the numeric settings. [deeplab_training.yaml](configs/deeplab_training.yaml) records the DeepLab stopping rule and requested precision. [cuda_run_reference.json](configs/cuda_run_reference.json) records the historical training fingerprints used to identify the published runs.

### Test conditions

| Condition | Corruption | Setting |
| --- | --- | --- |
| T0 | Clean | Original RGB pixels |
| T1 | Gaussian noise | Mean 0, standard deviation 0.04 on RGB scaled to [0, 1] |
| T2 | Gaussian blur | 13 × 13 kernel, sigma 1.5 pixels |
| T3 | Brightness and contrast | Offset ±0.12 and contrast 0.8 or 1.2, sampled per image |
| T4 | Combined | T3 brightness/contrast, then T2 blur, then T1 noise |

The corruption seed is 2026. T3 and T4 share the per-image brightness and contrast draws. T1 and T4 share the noise field. Evaluation uses the same frozen PNGs and ground-truth masks for every checkpoint. Each of the 20 seed-42 experiment-condition pairs covers the same 600 test images.

### Metrics

The evaluation accumulates a six-class confusion matrix over all pixels in each test split. For each class, IoU is intersection divided by union, and Dice is twice the intersection divided by the total predicted and true pixel counts. The implementation applies the configured numerical epsilon. Foreground mIoU and macro Dice average class IDs 1–5 and are displayed as percentages. The robustness drop is the clean foreground mIoU minus the corrupted foreground mIoU in **percentage points**. Positive drops indicate lower performance under corruption.

## Environment setup

Skip setup to read the tables or inspect saved outputs. For execution, use a dedicated environment and a full Git clone. The [recorded CUDA environment](configs/cuda_run_reference.json) used Python 3.11.17, PyTorch 2.11.0+cu128, Torchvision 0.26.0+cu128, CUDA 12.8 and segmentation-models-pytorch 0.6.0. Training used mixed precision. Central evaluation used CUDA FP32.

1. Clone this repository with Git. Open its root in JupyterLab or VS Code. Notebook helpers find the repository from `configs/` and `notebooks/`.
2. Prepare a Python kernel with compatible PyTorch, Torchvision, segmentation-models-pytorch, NumPy, Pillow, OpenCV, PyYAML, pandas, matplotlib, tqdm, and Jupyter/IPython support. The [environment notes](docs/environment_specifications.md) and archived [evaluation software record](outputs/metrics/main-87aef9e25238/evaluation.json) describe the verified environment. Check wheel availability for the Python version, operating system, CUDA runtime, and GPU.
3. Select the intended kernel and run [notebook 00](notebooks/00_environment_check.ipynb). Review the software inventory and synthetic CUDA forward-pass results before planning full-resolution training. The recorded CUDA runs used a shared RTX 5060 Laptop GPU under CUDA FP16 training. A small forward pass does not establish full-resolution batch capacity.

`requirements.txt` is a dependency-category placeholder. Use the recorded package versions and local CUDA compatibility when creating a training environment. The published artifacts can be read with a browser and spreadsheet viewer.

## Notebook workflow

**Avoid Run All when inspecting results.** Notebook 05 defaults to `RUN_MAIN = True` and 06 to `ACTION = "main"`. With prerequisites in place these can start training. Notebook 07 enables `RUN_EVALUATION = True` and 08 enables `EXPORT_CHAPTER = True`. For passive viewing, open saved outputs without executing any cells.

For a fresh experiment, check the environment first, then follow 02–04 for data preparation and pilot setup. The task notebooks load 01 for shared logic. Complete pilots in 05–06, return to 04 for protocol approval and freezing, then run the approved main experiments in 05–06. Evaluate centrally in 07 and prepare the report in 08.

| Notebook | Role | Inputs and side effects |
| --- | --- | --- |
| [00 Environment check](notebooks/00_environment_check.ipynb) | Verify kernel, software, and GPU | Runs synthetic smoke checks. `EXPORT_REPORT = True` writes a local environment report. |
| [01 Shared functions](notebooks/01_shared_functions.ipynb) | Load configuration and common data, model, training, and metric functions | Other notebooks load it via IPython. Running it directly runs its synthetic checks. |
| [02 Dataset exploration](notebooks/02_dataset_exploration.ipynb) | Audit official RGB and polygon pairs, masks, overlaps, and duplicates | Uses the raw release. Writes an audit under `data/splits/` when that audit is absent. |
| [03 Dataset preprocessing](notebooks/03_dataset_preprocessing.ipynb) | Rasterize annotations and build the processed manifest | Requires the matching audit. Writes the processed image and mask tree under `data/processed/`. |
| [04 Degradation pipeline](notebooks/04_degradation_pipeline.ipynb) | Preview paired corruptions and verify protocol artifacts | Reads the processed manifest. May create an approval template or lock after validation. `FREEZE_TEST_IMAGES = True` generates a frozen suite for the locked settings. |
| [05 U-Net training](notebooks/05_unet_training.ipynb) | Manage E1 and E2 pilots and main runs | Check `RUN_PILOTS` and `RUN_MAIN` before execution. Main training uses the matching protocol lock and writes run folders under `experiments/E1` and `experiments/E2`. |
| [06 DeepLabV3+ training](notebooks/06_deeplabv3plus_training.ipynb) | Manage E3 and E4 pilots, main runs, and inspection | Use `ACTION = "inspect"` to inspect existing results. `"pilot"` and `"main"` run training. Matching unfinished main runs can resume from `last.pt`. |
| [07 Central evaluation](notebooks/07_model_evaluation.ipynb) | Validate checkpoint identities and evaluate the T0–T4 suite | Use `USE_RECORDED_RUNS` to select historical provenance and review `RUN_EVALUATION` inside the execution block. For new compatible runs it can write frozen test images and an evaluation bundle. |
| [08 Results analysis](notebooks/08_results_analysis.ipynb) | Validate evaluation data and create the chapter tables and figures | Set `EVALUATION_FILE` when selecting a specific bundle. Review `EXPORT_CHAPTER` before writing a new chapter export. |

For a new study run, first audit the dataset and verify the processed outputs. Complete all four matched pilots and obtain actual written approvals for the same protocol fingerprint before starting main training. Use training and validation for model selection. Keep pilot artifacts separate. Record each main run in its own folder with `run.json`, `completion.json`, `history.jsonl`, and `best.pt`. Check recorded hashes when moving checkpoints between machines.

See the [experiment log](docs/experiment_log.md) for the recorded workflow and the [shared-functions guide](docs/panduan_notebook_01.md) for a cell-by-cell introduction.

## Reproduce or verify the archived results

**Inspect the historical results.** Use the committed Markdown tables, CSV files, and figures linked above. The archived evaluation JSON uses schema 2. It contains confusion counts, evaluated seeds, and evidence linking the scores to the selected runs and frozen test manifest.

**Regenerate the report locally.** The historical verification code in notebook 01 reads notebook sources from Git revision `89ea423ef76fc9d24505f2dd5c0939a6b568467c`. Verify that your clone contains this revision. Restore the matching processed dataset, frozen test suite, run records, checkpoint files and histories. Obtain the corresponding protocol lock from the experiment team where required. The historical lock does not authorize training with changed sources.

In notebook 08, point `EVALUATION_FILE` at `ROOT / "outputs/metrics/main-87aef9e25238/evaluation.json"` and leave historical run selection enabled. Set `EXPORT_CHAPTER = False` to display Tables 12–16 and Figures 2–7 without creating another export directory. Notebook 07 supplies Indonesian model labels to 08. The English export is a separate presentation of the recorded evaluation.

**Check archive integrity.** From the repository root, run this Python 3 snippet to validate the chapter files, the linked evaluation JSON, and each published prediction mask against the recorded SHA-256 values. It uses only the standard library and reads the published files.

~~~python
from hashlib import sha256
import json
from pathlib import Path

chapter = Path("outputs/chapter4-ffbf043412d4")
evaluation = Path("outputs/metrics/main-87aef9e25238/evaluation.json")
manifest = json.loads((chapter / "chapter_manifest.json").read_bytes())
bundle = json.loads(evaluation.read_bytes())

expected = {chapter / name: digest for name, digest in manifest["files"].items()}
expected[evaluation] = manifest["evaluation_sha256"]
for record in bundle["predictions"]:
    expected[evaluation.parent / record["image"]] = record["sha256"]

for path, digest in expected.items():
    if sha256(path.read_bytes()).hexdigest() != digest:
        raise ValueError(f"Hash mismatch: {path}")

print(f"Verified {len(expected)} artifact hashes.")
~~~

For the original archive, the check covers 29 chapter files, one evaluation JSON and 24 prediction masks. To check the English export alongside the same evaluation bundle, extract `results.zip` at the repository root and change only `chapter` to `Path("outputs/chapter4-c75b6ac99b5a")`. Preserve the original line endings. A matching hash confirms file integrity. It cannot establish that retraining would produce the same scores.

**Run a new evaluation.** Prepare the official raw release, matching processed manifest, approved protocol, compatible checkpoints, and run histories. Use one inference environment for the full suite. Build frozen test images once for a given fingerprint and verify the manifest before evaluating each checkpoint. Preserve the generated evaluation bundle and chapter manifest together. The repository distributes the results and selected prediction masks. Full datasets, frozen test images, checkpoints, pilot artifacts, and individual execution outputs remain separate.

## Interpretation and limitations

- The published comparison contains one seed. Sample standard deviation across seeds is undefined. Seeds 43 and 44 are part of the configured study and are absent from the published tables.
- The release audit found that **20 of 600** test images have an exact byte match in training. The published evaluation retains the official split. This overlap limits claims about independent generalization.
- The proposed protocol describes 50 epochs for all models. The recorded DeepLab runs used patience 10 with a 50-epoch cap. E3 stopped at epoch 33 and E4 reached 50. Cross-architecture comparisons therefore reflect complete configurations. Each within-architecture pair shares a stopping rule.
- The experiment tests a combined augmentation policy. It cannot isolate the training contribution of noise, blur or brightness and contrast individually.
- Robustness requires reading clean mIoU, corrupted mIoU, and the signed drop together. The T1–T4 grid characterizes test corruptions for the combined training treatment.
- Qualitative images illustrate selected cases. Use split-wide scores and per-class support for conclusions about overall performance.

The dataset is distributed separately. See the [PDD2026 Version 2 record](https://data.mendeley.com/datasets/fgtjn9kjkd/2) for citation and dataset terms, and the [repository license](LICENSE) for the accompanying repository material.
