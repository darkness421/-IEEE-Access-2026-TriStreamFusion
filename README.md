# TriStreamFusion

**Semantic-Conditioned TriStreamFusion for Cross-Dataset Deepfake Detection**

[![Paper](https://img.shields.io/badge/IEEE%20Access-2026-0066CC)](https://doi.org/10.1109/ACCESS.2026.3737167) [![Status](https://img.shields.io/badge/Status-Published-22863a)](https://doi.org/10.1109/ACCESS.2026.3737167) [![Code](https://img.shields.io/badge/Code-GitHub-24292f)](https://github.com/park3010/Deepfake-Detection)

**Jong-Chan Park, Su-Jin Park, Yu-Jin Ha, Sang-Min Choi, and Gun-Woo Kim**

*IEEE Access*, 2026.

[Paper / DOI](https://doi.org/10.1109/ACCESS.2026.3737167) · [Research implementation](https://github.com/park3010/Deepfake-Detection)

## Overview

TriStreamFusion combines spatial RGB, wavelet-frequency, and semantic representations to address cross-dataset generalization in deepfake detection. The architecture uses a ConvNeXtV2-Tiny RGB encoder, a ResNet-50 wavelet encoder with a nine-channel stationary wavelet representation, and a frozen CLIP ViT-B/32 semantic encoder. Semantic-conditioned attention refines the complementary main-stream features.

## Evaluation

The study trains on FaceForensics++ and evaluates at video level on Celeb-DF v2, DeepfakeTIMIT, DFDC, and WildDeepfake without target-domain fine-tuning.

| Evaluation setting | Accuracy | F1-Binary | Balanced accuracy | AUROC |
| --- | ---: | ---: | ---: | ---: |
| Pooled test set | 74.33% | 83.60% | 61.35% | 70.47% |
| Excluding DeepfakeTIMIT | 73.38% | 82.82% | 61.13% | 70.44% |

Values are the five-run results reported in the published paper. Calibration and generalization under severe domain shifts remain open challenges.

## Code

The existing public research implementation is maintained at [park3010/Deepfake-Detection](https://github.com/park3010/Deepfake-Detection). See that repository for training, evaluation, and dependency information. Its README describes an experimental workspace; verify the final paper configuration before reproduction. No source files are duplicated here.

## Citation

```bibtex
@article{park2026tristreamfusion,
  title   = {Semantic-Conditioned TriStreamFusion for Cross-Dataset Deepfake Detection},
  author  = {Park, Jong-Chan and Park, Su-Jin and Ha, Yu-Jin and Choi, Sang-Min and Kim, Gun-Woo},
  journal = {IEEE Access},
  year    = {2026},
  doi     = {10.1109/ACCESS.2026.3737167}
}
```
