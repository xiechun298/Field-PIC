<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo.svg" alt="Field-PIC" height="84">
  </picture>
</p>

# Field-PIC: Point Cloud In-Context Learning via Field Transfer

Chun Xie, Itaru Kitahara — University of Tsukuba

[![arXiv](https://img.shields.io/badge/arXiv-2612.00937-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.00937)
[![Project Page](https://img.shields.io/badge/Project-Page-2a5aa8)](https://xiechun298.github.io/Field-PIC/)

> **Code coming soon.** This repository will host the official implementation of Field-PIC: the model, the
> training and evaluation code, the trained checkpoints, and the ShapeNet In-Context Rules benchmark.

![Left: three ways of reading a prompt pair. Right: one Field-PIC model reconstructs a sparse query, follows two part-removal demonstrations, and combines denoising with segmentation.](assets/teaser.png)

*Left: PIC predicts masked target patches (a), DeformPIC conditions query processing on a prompt-derived task token
(b), and Field-PIC learns pointwise correspondences that transfer field samples from the prompt to the query (c).
Right: a single Field-PIC model reconstructs a sparse query, follows two part-removal demonstrations and combines
denoising with segmentation. Pink marks input noise.*

## News

- **2026-12-02** — The paper is on [arXiv](https://arxiv.org/abs/2612.00937).
- **2026-12-01** — The [project page](https://xiechun298.github.io/Field-PIC/) is online.

## TL;DR

Field-PIC reads a prompt pair as a field over points: where each point moves, whether it is kept, and which label
it carries. Learned point-to-point correspondences transfer this field to the query, so one model handles the
benchmark tasks, follows prompt-defined edits, and combines separately trained tasks.

## Abstract

Point cloud in-context learning enables a single model to perform multiple tasks from example prompts. However,
strong performance on training tasks does not establish whether a model can follow prompts that specify new
operations or task combinations. We address this challenge with Field-PIC, which explicitly represents the
demonstrated operation as a field specifying each point's displacement, whether it is retained, and its label.
Learned point-to-point correspondences transfer the field to the query, providing a common mechanism for geometric
changes, point deletion, and labelling. Using this formulation, a single model performs prompt-defined part removal
and merging and combines separately learned tasks, pairing segmentation with denoising or reconstruction. We
introduce ShapeNet In-Context Rules to evaluate prompt-defined editing and task composition. On this benchmark,
Field-PIC outperforms existing in-context models, including variants retrained on the training data used for
Field-PIC. It also improves reconstruction, denoising, and registration over prior methods on ShapeNet In-Context
and two out-of-domain benchmarks.

## Examples

Each strip is one test episode, and all outputs come from the same model with the same weights. More visual results,
for every task, are on the [project page](https://xiechun298.github.io/Field-PIC/).

**Reconstruction.** A sparse input, 129 of 1,024 points, is completed to a dense cloud. PIC-Cat and DeformPIC are
run from their public checkpoints on the same prompt and query.

![Reconstruction: prompt input, prompt target, query input, and the outputs of PIC-Cat, DeformPIC and Field-PIC next to the ground truth.](assets/reconstruction.webp)

**Part removal.** The prompt removes one part; the same part is removed from the query. Part removal is not a
training task: the model reads the operation from the prompt pair.

![Part removal: prompt input, prompt target, query input, Field-PIC output and ground truth.](assets/part_removal.webp)

**Denoising + segmentation.** Two tasks that are trained separately are demonstrated together in one prompt: noise
points (pink) are removed and the retained points are labelled by part.

![Denoising + segmentation: prompt input, prompt target, query input, Field-PIC output and ground truth.](assets/denoise_seg.webp)

## Results at a glance

ShapeNet In-Context, Chamfer distance ×10³ averaged over five difficulty levels (lower is better):

| Method | Reconstruction | Denoising | Registration |
|---|---|---|---|
| PIC-Cat | 4.3 | 5.3 | 14.1 |
| DeformPIC | 2.7 | 3.5 | 2.0 |
| **Field-PIC** | **2.12** | **0.95** | **0.020** |

ShapeNet In-Context Rules, 2,000 fixed episodes per task (higher is better):

| Method | Part removal, F1 | Region crop, F1 | Part merge, mIoU | Denoising + seg., mIoU | Reconstruction + seg., mIoU |
|---|---|---|---|---|---|
| PIC-Cat | 30.6 | 41.6 | 31.8 | 9.9 | 19.8 |
| DeformPIC | 25.8 | 39.3 | 31.6 | 6.0 | 19.5 |
| PIC-Cat + RC | 80.3 | 81.6 | 75.1 | 17.2 | 60.9 |
| DeformPIC + RC | 47.0 | 66.2 | 49.1 | 10.7 | 46.1 |
| **Field-PIC** | **88.3** | **97.1** | **84.7** | **75.0** | **77.0** |

PIC-Cat and DeformPIC are the public checkpoints. + RC rows are retrained with random-code labelling, the training
data used for Field-PIC. The two joint tasks are averaged over five noise or sparsity levels. The paper has the full
tables, including part segmentation, the out-of-domain sets and the ablations.

## Release plan

- [ ] Model and inference code
- [ ] Training code
- [ ] Evaluation scripts (ShapeNet In-Context, out-of-domain sets, ShapeNet In-Context Rules)
- [ ] Checkpoints (full model and four ablations)
- [ ] ShapeNet In-Context Rules evaluation episodes

## Citation

```bibtex
@misc{xie2026fieldpic,
  title         = {Field-PIC: Point Cloud In-Context Learning via Field Transfer},
  author        = {Xie, Chun and Kitahara, Itaru},
  year          = {2026},
  eprint        = {2612.00937},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2612.00937}
}
```

## Acknowledgements

Field-PIC builds on the ShapeNet In-Context benchmark of
[Point-In-Context](https://github.com/fanglaosi/Point-In-Context) and on the out-of-domain sets of
[DeformPIC](https://github.com/linchengxing/DeformPIC).
