# Cross-Dataset Breast Ultrasound Lesion Segmentation

**Compact U-Net vs. ED-SE skip attention | PyTorch | Medical image segmentation | Domain generalization**

A controlled research project investigating whether lightweight encoder–decoder squeeze-and-excitation (ED-SE) gates on U-Net skip connections improve segmentation of breast ultrasound lesions on an unseen clinical dataset. Both networks are trained from scratch under an identical protocol; only the skip-connection gating changes.

## Key results

| Metric | Baseline U-Net | ED-SE U-Net | Change |
| :-- | --: | --: | --: |
| Internal mean Dice (BUS-BRA) | 0.8054 | **0.8559** | +5.05 pp |
| External mean Dice (BUS-UCLM, lesion frames) | 0.5268 | **0.6077** | +8.09 pp |
| External mean IoU | 0.3921 | **0.4866** | +9.45 pp |
| External precision | 0.4870 | **0.6271** | +14.01 pp |
| External recall | **0.7538** | 0.7151 | -3.87 pp |
| External normal-frame false-positive pixel area | 0.1051 | **0.0788** | -25.0% relative |
| Trainable parameters | 1,926,433 | 1,949,791 | +1.21% |
| Mean inference latency (Tesla T4) | **4.06 ms** | 6.16 ms | +2.10 ms |

The external paired frame-level Dice improvement had a reported 95% bootstrap confidence interval of **[+0.0604, +0.1016]** (260 positive frames, Wilcoxon p < 0.0001). Patient-macro Dice increased from 0.5221 to 0.5987 across 35 patients with eligible positive frames. Results are from the supplied experiment run, not an independent clinical validation.

## Experimental design

- **Source:** BUS-BRA (1,875 images, 1,064 patients); patient-level 70/15/15 train/validation/internal test split (744/160/160 patients).
- **External:** BUS-UCLM v3 (683 frames, 38 patients); four spatially unaligned frames excluded, leaving 679 (260 lesion and 419 normal frames). Never used for training or model/threshold selection.
- **Baseline:** three-stage U-Net, channels 32/64/128/256, double-convolution blocks, batch normalization, ReLU and transposed-convolution upsampling.
- **ED-SE:** three gated skip connections combining recalibrated encoder features and decoder context; shared backbone weights initialized identically between the models.
- **Training:** 256×256 inputs, paired affine augmentation, Adam (learning rate 0.001), batch size 8, max 40 epochs, seed 42, patience 10, equal-weight BCE-with-logits and soft Dice loss, mixed precision on Tesla T4.
- **Evaluation:** patient-disjoint internal and external tests, positive-frame Dice/IoU, normal-frame false positives, paired bootstrap/Wilcoxon comparisons, lesion-size stratification and efficiency benchmarks.

## Data availability

The datasets are **not redistributed** with this repository. Download them directly from their original publishers and comply with the applicable terms:

- [BUS-BRA — Zenodo](https://zenodo.org/records/8231412)
- [BUS-UCLM v3 — Mendeley Data](https://data.mendeley.com/datasets/7fvgj4jsp7/3)

The training notebook and exported reproducibility artifacts are being prepared for publication. The intended workflow is Python 3.11 + PyTorch, locally or in a GPU-enabled Google Colab runtime.

## Limitations

The source data contains no normal frames. Both models retain a very high external normal-frame false-positive rate (0.9952 baseline vs. 0.9905 ED-SE), despite ED-SE reducing false-positive pixel area. Direct square resizing may distort anatomy, and the reported training results use a single seed. Further work should evaluate negative training samples, aspect-preserving preprocessing, multiple seeds and prospective validation.

**Research and educational use only.** This project is not a clinically validated diagnostic tool and must not be used for patient care.

## References

- Ronneberger et al., *U-Net: Convolutional Networks for Biomedical Image Segmentation*, MICCAI 2015. [Paper](https://arxiv.org/abs/1505.04597)
- Hu et al., *Squeeze-and-Excitation Networks*, CVPR 2018. [Paper](https://arxiv.org/abs/1709.01507)
- Brancati et al., *USE-MiT: Attention-based model for breast ultrasound images segmentation*. [DOI](https://doi.org/10.1016/j.cmpbup.2025.100226)
- Gómez-Flores et al., *BUS-BRA: A breast ultrasound dataset for assessing computer-aided diagnosis systems*. [DOI](https://doi.org/10.1002/mp.16812)
- Vallez et al., *BUS-UCLM: Breast ultrasound lesion segmentation dataset*. [DOI](https://doi.org/10.1038/s41597-025-04562-3)
