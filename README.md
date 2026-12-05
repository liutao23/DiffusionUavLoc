# DiffusionUavLoc: Visually Prompted Diffusion for Cross-View UAV Localization

[![Hugging Face Dataset](https://img.shields.io/badge/🤗%20Hugging%20Face-Dataset-yellow)](https://huggingface.co/datasets/happyPHD/DiffusionUavLoc) [![arXiv](https://img.shields.io/badge/arXiv-2511.06422-b31b1b.svg)](https://arxiv.org/abs/2511.06422) [![Hugging Face Paper](https://img.shields.io/badge/🤗%20Hugging%20Face-Paper-blue)](https://huggingface.co/papers/2511.06422)

This repository contains the PyTorch implementation of the method proposed in the paper "DiffusionUavLoc: Visually Prompted Diffusion for Cross-View UAV Localization". The proposed framework addresses the challenge of cross-view UAV localization by combining geometry-driven image prompting and text-free diffusion models.

## Dataset and Orthographic Visual Prompts

The DiffusionUavLoc orthographic visual prompts, generated using 3D Gaussian Splatting (3DGS) reconstruction, are hosted on Hugging Face:

**[Download the DiffusionUavLoc dataset on Hugging Face](https://huggingface.co/datasets/happyPHD/DiffusionUavLoc)**

The released resources cover the training scenes of University-1652, SUES-200 (150 m, 200 m, 250 m, and 300 m), and IR-VL328. The dataset repository also includes rendering scripts and documentation for generating orthographic images.

### Download

```bash
pip install -U huggingface_hub

hf download happyPHD/DiffusionUavLoc \
    --repo-type dataset \
    --local-dir ./Ortho
```

The original scene directory structure is preserved. See the [Hugging Face dataset card](https://huggingface.co/datasets/happyPHD/DiffusionUavLoc) for more details. If access is restricted, authenticate with `hf auth login` using an account with access.

We hope these resources will be useful to the research community and wish you every success in your research!

**Note:** This dataset repository provides orthographic visual prompts and related rendering resources, not the full diffusion model weights.

## Code and Model Availability
Due to the large size of the diffusion model weights, we are unable to provide a complete demonstration via Google Drive at this time. If you are interested in our work, please feel free to contact us by email. We will be happy to share the code and model weights in an appropriate manner.

## Overview

DiffusionUavLoc is designed to handle the task of cross-view UAV localization, where UAV images (oblique perspectives) are matched against satellite images (near-nadir perspectives). The core idea of the method is to use a **text-free conditional diffusion model** that utilizes structural priors (e.g., edges, depth, semantic masks) to guide the synthesis of high-quality pseudo-satellite images. This enables efficient and stable retrieval-based localization without relying on textual descriptions or large-scale labeled data.

### Key Features:

* **Text-free conditional diffusion model**: Replaces textual prompts with visually derived image prompts for cross-view localization.
* **Geometric-prior orthophoto rendering**: Utilizes UAV imagery for rendering near-nadir pseudo-satellite images.
* **Structure-guided feature extraction**: Enhances feature extraction using multi-modal structural cues (e.g., edges, semantic masks, depth).
* **Unified retrieval**: Uses latent-space descriptors for efficient retrieval and matching.

### Datasets Used:

* **University-1652**: A multi-view dataset of 1,652 university buildings worldwide, supporting UAV-view target localization and navigation.
* **SUES-200**: A dataset for cross-view image matching with varying UAV altitudes, providing comprehensive localization data.

## Citation

If you use DiffusionUavLoc in your research, please cite our paper:

```
@article{liu2026diffusionuavloc,
  title={DiffusionUavLoc: Visually Prompted Diffusion for Cross-View UAV Localization},
  author={Liu, Tao and Ren, Kan and Chen, Qian},
  journal={IEEE Internet of Things Journal},
  year={2026},
  publisher={IEEE}
}
```

## Future Work

* **Weakly supervised end-to-end training**: To reduce dependency on manual annotations.
* **Cross-domain robustness**: Investigate better generalization methods across different seasons and cities.

