# TaSS: Task-Adaptive Semantic Space

This is the project repository for our **NeurIPS 2026 (Main Track)** paper:

**Learning a Task-Adaptive Low-Dimensional Semantic Space for Improved Visual Classification**

Nikalal Kaldera, Wanqing Li, Chris Bunn, and Philip O. Ogunbona  
School of Computing and Information Technology, University of Wollongong, Australia

**Project materials:** [Paper (arXiv)](https://arxiv.org/abs/2611.20553) · Code *(coming soon)* · Poster *(to be added)*

## Overview

TaSS learns a task-adaptive low-dimensional semantic space for visual classification. Rather than directly aligning visual features with the original high-dimensional text-encoder space, TaSS reshapes pretrained semantic embeddings to improve class discrimination while preserving meaningful semantic relationships.

The framework combines:

- **Semantic geometry enhancement:** selectively increases inter-class separation through an order-preserving distance transformation.
- **Multi-prototype compactness:** controls intra-class dispersion while retaining meaningful semantic variation.
- **Semantic fidelity:** aims to preserve the relative ordering of inter-class semantic dissimilarities.

Frozen visual encoder features are aligned to the learned TaSS using a lightweight MLP, followed by nearest-prototype classification, without fine-tuning the visual backbone.

![Overview of the original semantic alignment approach and the proposed TaSS framework](assets/tass_framework.png)

*Figure 1. Alignment to the original text-encoder semantic space (left) versus alignment to the task-adaptive semantic space (right).* 

## News

- **[Nov 2026]** Our paper is available on [arXiv](https://arxiv.org/abs/2611.20553).
- **[2026]** Our work has been accepted to **NeurIPS 2026 (Main Track)**!

## Selected Results

Top-1 classification accuracy (%) using frozen visual encoders. The results are selected from Table 2 of the paper and are reported as mean ± standard deviation over three independent seeds.

| Dataset / Encoder | Text-encoder MLP alignment | TaSS MLP alignment | Gain |
| :--- | ---: | ---: | ---: |
| NTU60 / MAMP | 85.2 ± 0.2 | **88.2 ± 0.2** | +3.0 pp |
| Aridv1.5 / SMILE | 74.2 ± 0.3 | **77.2 ± 0.4** | +3.0 pp |
| CIFAR10 / MAE | 84.8 ± 0.1 | **89.2 ± 0.2** | +4.4 pp |
| CUB200 / DINOv3 | 85.4 ± 0.2 | **88.2 ± 0.3** | +2.8 pp |

TaSS also achieves a **+8.5 percentage-point** improvement on the hardest 30% of CUB200 classes using DINOv3.

## Paper & Citation

**Nikalal Kaldera, Wanqing Li, Chris Bunn, and Philip O. Ogunbona.**  
*Learning a Task-Adaptive Low-Dimensional Semantic Space for Improved Visual Classification.*  
**NeurIPS 2026** (Main Track, Accepted).

If you find TaSS useful in your research, please cite our paper. The following BibTeX entry is provisional and can be updated once the final proceedings details are available.

```bibtex
@inproceedings{kaldera2026tass,
  title     = {Learning a Task-Adaptive Low-Dimensional Semantic Space for Improved Visual Classification},
  author    = {Kaldera, Nikalal and Li, Wanqing and Bunn, Chris and Ogunbona, Philip O.},
  booktitle = {Advances in Neural Information Processing Systems},
  year      = {2026}
}
```

## Repository Status

The implementation is being prepared for public release. Training and evaluation code, configuration files, and reproduction instructions are not yet available in this initial repository.

## Installation & Usage

Installation instructions, dependencies, and runnable examples will be added with the code release.

## Dataset Access

Dataset files are not included in this initial release. Researchers should obtain the datasets from their original sources and comply with the respective dataset licenses and terms of use. Dataset preparation instructions will be added with the implementation.

## Repository Structure

The initial repository contains the project README and framework figure. The source code and experiment configurations will be organised and documented when they are released.

## Release Roadmap

- [ ] Publish the initial project repository and README.
- [ ] Add the conference poster and final proceedings link.
- [ ] Release the core TaSS implementation.
- [ ] Add visual-to-TaSS alignment and classification code.
- [ ] Add installation, dataset preparation, training, and evaluation instructions.
- [ ] Add experimental configurations and reproduction scripts.
- [ ] Add the agreed code license.

## Contact

For questions about TaSS or the code release, please open an issue in this repository once it is available on GitHub.
