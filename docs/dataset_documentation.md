# Dataset Documentation — PDD2026 Version 2

**Status:** Placeholder — Initial Setup

## 1. Dataset Source and Citation

- **Name:** Pavement Deformation Dataset 2026 (PDD2026) — Version 2
- **Repository URL:** https://data.mendeley.com/datasets/fgtjn9kjkd/2
- **Local Raw Location (not tracked by Git):** `data/raw/FinalDataset_1024/` (relative to repository root; keep identical on both Farros's and Rofa's workstations)

> _Placeholder: Add full bibliographic citation and dataset licence terms._

## 2. Dataset Specifications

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

## 3. Raw Directory Structure

> _Placeholder: Document verified raw folder layout (`images/{train,val,test}`, `labels/{train,val,test}`, `data.yaml`) after running `notebooks/02_dataset_exploration.ipynb`._

## 4. Semantic Class Mapping

| Original YOLO ID | Semantic Mask ID | Class |
|---|---|---|
| N/A | 0 | Background |
| 0 | 1 | Depression |
| 1 | 2 | Rutting |
| 2 | 3 | Upheaval |
| 3 | 4 | Pothole |
| 4 | 5 | Patching |

## 5. Preprocessing Pipeline

> _Placeholder: Document YOLO polygon parsing, rasterisation to single-channel semantic masks, overlapping polygon precedence policy, image-mask alignment checks, and processed dataset organisation (`data/processed/{train,val,test}/{images,masks}`) after completing `notebooks/03_dataset_preprocessing.ipynb`._

## 6. Validation and Quality Assessment

> _Placeholder: Record verified file counts, missing/corrupt file audit, class/instance/pixel distribution summaries, and dataset manifest checksums._
