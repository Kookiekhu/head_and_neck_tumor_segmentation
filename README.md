# Head & Neck Tumour Segmentation — Comparative U-Net Study

A research implementation comparing five U-Net architectures for automated head and neck tumour segmentation on 3D MRI, with cross-domain transfer learning from the BraTS dataset. This project formed the basis of an MSc dissertation and a first-author abstract accepted at **ISMRM 2026**.

---

## Overview

Accurate delineation of head and neck tumours from MRI is a critical but labour-intensive step in radiotherapy planning. This project benchmarks five U-Net variants under identical training conditions to evaluate which architectural choices best handle the domain shift, class imbalance, and volumetric complexity characteristic of this task.

**Models compared:**
- Vanilla U-Net — baseline encoder-decoder with skip connections
- Attention U-Net — gated attention on skip connections to suppress irrelevant activations
- U-Net++ — nested dense skip pathways for multi-scale feature reuse
- U-Net+++ — extended dense connectivity with full-scale feature aggregation
- nnU-Net — self-configuring framework that adapts preprocessing and architecture to the dataset

**Transfer learning:** All models were initialised with weights pretrained on the BraTS brain tumour dataset and fine-tuned on head and neck MRI, probing how well learned features transfer across anatomical domains.

---

## Repository Structure

```
├── modules/
│   ├── dataloader.py          # Custom dataset class, patch sampling, augmentation pipeline
│   ├── trainer.py             # Training loop, AMP, loss functions, LR scheduling
│   ├── evaluation.py          # Dice, HD95, and surface distance metrics
│   └── architectures/
│       ├── vanilla_unet.py
│       ├── attention_unet.py
│       ├── unet_plusplus.py
│       ├── unet_plusplus_plus.py
│       └── nnunet.py
│
├── training/
│   ├── training.ipynb         # End-to-end training pipeline with config and logging
│   ├── visualise_prediction.ipynb   # Slice-level and volumetric prediction visualisation
│   └── evaluation.ipynb       # Cross-model metrics comparison and statistical analysis
│
└── predictions/               # Saved model outputs and segmentation masks
```

---

## Methods

**Data:** Head and neck MRI (preRT and midRT timepoints) from [dataset source]. 142 patients, ~23,700 axial slices. Two distinct acquisition protocols handled via separate normalisation pipelines.

**Preprocessing:** Per-volume intensity normalisation using precomputed statistics; patch-based sampling (64×64×64) with foreground oversampling to address class imbalance.

**Training:** PyTorch with MONAI, mixed precision (AMP), CosineAnnealingLR scheduler, combined Dice + Cross-Entropy loss. Sliding window inference at validation.

**Augmentation:** Affine transforms, random flips, intensity jitter via Albumentations.

**Evaluation metrics:** Volumetric Dice Similarity Coefficient (DSC), Hausdorff Distance 95th percentile (HD95).

---

## Key Findings

- Attention U-Net and U-Net++ outperformed the vanilla baseline in DSC, confirming the benefit of richer skip pathway design for this anatomy.
- nnU-Net demonstrated strong out-of-the-box performance with minimal manual tuning.
- Transfer learning from BraTS provided a measurable improvement in early training convergence, even across anatomical domains with significant appearance differences.

*(Full quantitative results in `training/evaluation.ipynb`)*

---

## Setup

**Requirements**

```bash
pip install torch torchvision monai albumentations numpy nibabel matplotlib
```

**Run training**

Open `training/training.ipynb` and configure the data paths and hyperparameters in the first cell. All architecture choices are selectable via a single config flag.

**Visualise predictions**

Open `training/visualise_prediction.ipynb` with a trained checkpoint path. Outputs side-by-side ground truth vs prediction overlays for qualitative review.

**Evaluate**

Open `training/evaluation.ipynb` to compute per-model metrics and generate comparison plots across all five architectures.

---

## Citation

If this work is useful to you, please cite the associated ISMRM abstract:

> [Your Name et al.], "Comparative Analysis of U-Net Architectures Using Cross-Domain Transfer Learning for Head and Neck Tumour Segmentation", *ISMRM 2026*.

---

## Author

**Khushi** — MSc Data Science  
Research focus: Biomedical AI, medical image segmentation, computational oncology  
[LinkedIn](#) · [GitHub](#)
