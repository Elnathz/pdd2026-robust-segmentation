# Mixed training handoff

Farros continues E1/E2 on CUDA with FP16 AMP. Rofa trains E3/E4 on CPU with FP32. The CPU checkout runs without creating a new lock. The original CUDA lock and results stay in Farros’s checkout. The compatibility reference records the existing CUDA fingerprints and training settings without copying approval messages.

## Run on Rofa’s laptop

1. Apply the handoff patch to a clean copy of the specified base commit. Prepare a CPU-only PyTorch kernel with the notebook dependencies, including Torchvision and Segmentation Models PyTorch. Run notebooks 00 through 04. Use B mode in 00.
2. Transfer the official raw release, Farros’s data/splits audit JSON, and the exact data/processed/pdd2026-v2 build. Preserve paths and bytes. Notebook 04 rejects a different manifest, even if derived from the same release. The raw release is used for the audit in notebook 02.
3. Run All in notebook 06. By default it trains E3 and E4, sequentially, for each of 42, 43, and 44. Each run uses 50 epochs, resolution 1024 × 1024, and batch 4. Keep the same CPU kernel across runs. An initial ImageNet download may be required. CPU training speed and peak RAM on Rofa’s laptop have not been measured.
4. Copy the completed E1/E2 run folders, with their original checkpoint, history, and metadata, to the corresponding experiments directory. Run 07 after all 12 runs exist. It prepares T0–T4 and scores all models on this same machine. Its evaluation can use CPU, though it may take longer. Run 08 to export and view results. Run 09 for a status view anytime.

Report differences in hardware, precision, and software versions in the manuscript. Within E1/E2 and E3/E4, keep each pair’s environment identical. Interpret E1–E4 as complete configuration comparisons because architecture, hardware, and precision vary together.
