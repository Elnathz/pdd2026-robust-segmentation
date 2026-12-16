# Environment specifications

**Status:** Shared training host audited on 2026-12-16. The full-resolution DeepLabV3+ pilots and protocol lock are pending.

Both architectures use Farros's laptop as the CUDA training host. The mode in notebook 00 is SHARED. Experiment ownership comes from the experiment YAML.

| Runs | Architecture | PIC | Training device |
|---|---|---|---|
| E1 and E2 | U-Net | Farros | Shared host |
| E3 and E4 | DeepLabV3+ | Rofa | Shared host |

## Shared training host

| Specification | Measured value |
|---|---|
| Device | LENOVO 83F0 |
| CPU | Intel(R) Core(TM) Ultra 7 255HX |
| System memory | 31.43 GiB |
| Operating system reported by Python | Windows-10-10.0.26300-SP0 |
| GPU | NVIDIA GeForce RTX 5060 Laptop GPU |
| GPU memory | 7.93 GiB |
| NVIDIA driver | 621.40 |
| Training kernel | pdd2026 |
| Python | 3.11.17 |
| PyTorch | 2.11.0+cu128 |
| Torchvision | 0.26.0+cu128 |
| CUDA runtime | 12.8 |
| cuDNN | 91900 |
| Segmentation Models PyTorch | 0.6.0 |
| OpenCV | 5.1.0.95 |
| NumPy | 2.4.6 |
| Albumentations | 2.0.8 |

CUDA FP32 and FP16 smoke tests passed. U-Net and DeepLabV3+ each produced finite logits of shape (2, 6, 128, 128) in separate synthetic CUDA forward passes without pretrained weights. The environment audit does not test full-resolution DeepLabV3+ training memory. Use the matched E3/E4 pilots to verify batch size 4 at 1024 × 1024.

## Historical workstation records

The earlier local reports for separate workstations remain archived under outputs/environment. Rofa's CPU laptop report records PyTorch 2.14.1+cpu and unavailable CUDA. Rofa retains responsibility for E3 and E4 on the shared host.

## Manuscript and central evaluation

Report one measured training device in Table 11 and retain the separate experiment PICs. Reconcile the manuscript and protocol wording about the proposed two training devices before the protocol is locked. Record the central evaluation environment when running notebook 07. Pin the environment versions after team verification.
