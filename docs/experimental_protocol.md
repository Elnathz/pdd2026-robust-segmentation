# Experimental protocol

**Status:** Proposed mixed-device revision. Farros requested a direct CPU workflow without a new lock. This revision records both training snapshots and software environments explicitly.

Manuscript §3.5 and Table 11 currently describe matching FP16 AMP on both training systems. This proposal assigns E1/E2 to CUDA FP16 AMP and E3/E4 to CPU FP32, with a common CUDA evaluation machine. Update §3.5 and Table 11 before reporting the mixed results. Architecture comparisons are comparisons between full configurations because the training backend and precision vary with architecture. Within each pair, augmentation remains the only training intervention.

This study compares U-Net and DeepLabV3+ on the official PDD2026 Version 2 split. Within each architecture, the sole training intervention is degradation-based augmentation. Report clean and corrupted scores together so a low robustness drop cannot hide uniformly weak segmentation. The study does not estimate the individual contribution of each training transform.

| ID | Architecture | Training RGB | Owner |
|---|---|---|---|
| E1 | U-Net | Clean | Farros |
| E2 | U-Net | Online degradation | Farros |
| E3 | DeepLabV3+ | Clean | Rofa |
| E4 | DeepLabV3+ | Online degradation | Rofa |

## Dataset and masks

Use the published 4,450/1,282/600 train/validation/test split at 1024 × 1024. PDD2026 [22,37] provides five deformation categories. Validate the literal local data.yaml and match each image with its YOLO polygon TXT. Train, validation and test pipeline use integer masks with Background 0, Depression 1, Rutting 2, Upheaval 3, Pothole 4 and Patching 5. Keep raw RGB bytes unchanged in the processed copy.

Proposed implementation decisions: multiply normalized XY by width minus one and height minus one, round to nearest integer with NumPy ties to even and fill the resulting OpenCV contours. Reject unreadable images, invalid IDs and coordinates, degenerate contours and missing or empty labels. When classes overlap, paint larger rounded contours first. A smaller contour wins and the lower semantic ID wins ties. Record overlap pixels in the manifest. This rule preserves smaller annotations in mixed regions but can change class-area counts. The team must review it with actual overlap examples before locking. The official image-level split can contain images from the same route or session. Checksums only identify exact file matches.

The local release audit found 103 SHA-256 groups with identical image files across official partitions: 76 train/validation, 20 train/test and 7 validation/test. In particular, 20 of 600 test images are byte-identical to an image in training. Preserve the published split for comparability. Record this limitation before freezing the protocol, disclose it with the results, and avoid describing the split as image-independent. The audit does not measure near-duplicates or route-level dependence.

Notebook 02 saves the validated raw inventory and file hashes under data/splits. Notebook 03 verifies those hashes, builds or verifies masks, and records the audit hash in its processed manifest. Notebook 04 previews a training sample from that manifest. Notebook 05 uses the same manifest for pilots. The processed manifest is the handoff artifact needed on both training machines.

## Training and pilot

Use ResNet34 with ImageNet weights, RGB ImageNet normalization, and six output logits. The experiment YAML records the manuscript's AdamW schedule, loss weights, per-experiment training device and precision, batch size and seed list. For a given seed, each arm uses the same epoch shuffle. Use a separate deterministic RNG for augmentation across image, seed and epoch. Stop on deterministic kernel errors and report them before changing the shared setting.

The pilot uses seed 42, one short pass of four training batches and four clean-validation batches. This is a proposed resource and pipeline check. It keeps the main resolution and batch size. Run E1/E2 on CUDA and E3/E4 on a CPU-only PyTorch build. Record the actual software on both machines. All runs within each pair must have identical software signatures. Preserve pilot artifacts separately. A full main run uses 50 epochs and one of seeds 42, 43 or 44. Retain the earliest checkpoint at the highest clean-validation foreground mIoU. Nothing from the test split guides model or setting decisions.

## Image degradation

Image corruption rationale in the manuscript comes from [9,23,25,34]. YAML gives the study-specific strengths. Work on RGB float intensities in [0,1]. E2/E4 independently sample brightness/contrast, blur and noise with probability 0.5 each, in that order, clipping after each operation. Brightness/contrast is centered at 0.5. Blur uses OpenCV reflect-101 boundaries. The masks are untouched.

| Test | Image condition |
|---|---|
| T0 | Original RGB pixels |
| T1 | Gaussian noise with mean 0 and std 0.04 |
| T2 | Gaussian blur, 13 × 13 kernel, sigma 1.5 |
| T3 | Brightness offset ±0.12 with contrast 0.8 or 1.2 |
| T4 | Same brightness/contrast, blur and noise realizations in that order |

The proposed fixed test seed is 2026, independent of training seeds. Use a SHA-256-derived RNG key from the seed and test image ID. Draw brightness sign and contrast independently for each image from the two specified possibilities. Reuse both selections in T3/T4 and reuse the exact noise field in T1/T4. Quantize once to 8-bit PNG. The central evaluation operator uses the same frozen files and masks for every run.

## Loss, selection and reporting

Use the two §3.2 loss terms with weight 0.5 each. CE computes the manuscript's log(p + epsilon) stably. Soft Dice averages all six classes over the batch pixels. Apply argmax to obtain discrete predictions. Accumulate true-label by predicted-label confusion counts across the whole split. Compute per-class intersection-over-union and Dice with epsilon in the denominator as written. Average IoU across IDs 1–5 for the foreground score. Report signed clean minus corrupt mIoU in percentage points. Report mean and sample standard deviation across the three runs. Keep per-seed results and the matching checkpoint, manifest and environment fingerprints. Use one common machine for evaluation. Document differences in the training hardware without drawing speed comparisons across machines.

## Record and verify run provenance

Farros’s CUDA branch keeps its existing lock. The CPU checkout uses an explicit reference to those CUDA fingerprints and validates the processed dataset, corruption settings and shared hyperparameters before training or evaluation. CPU results keep their own snapshot and environment signatures. Notebook 07 checks the original checkpoint and history hashes for every branch, then uses the same evaluation device and frozen PNGs for all runs. The CPU path does not write a replacement protocol lock or approval record.

Manuscript items for documented resolution before main training:

- Table 8 ends at Pothole. Section 3.3 and local data.yaml both give Patching as YOLO ID 4 and semantic ID 5.
- Chapters 1–3 sometimes say “absolute mIoU drop”. Equation 8 defines the signed difference and AGENTS.md requires the signed value in percentage points. The implementation follows Equation 8.
- Section 3.2 gives both the claimed combined-loss equation and IoU as Equation 5. Table 9 supplies equal weights. Section 2.2 uses local citation numbers [1–4] for Kamann and Rother, Liu, Li and Tran; the reference list uses [34], [9], [25] and [23].
- Rounding, overlap precedence, blur border behavior, the test seed and the pilot budget are implementation proposals. Record acceptance or revised choices before freezing the snapshot.
