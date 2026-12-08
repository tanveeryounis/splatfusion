# SplatFusion

**Training-Free 3D Scene Completion from Sparse Views Using Temporal Diffusion Priors and Gaussian Splatting**

Tanveer Younis, Dawar Khan, and Zhanglin Cheng — International Conference on 3D Vision (3DV), 2026.

[Project page](https://tanveeryounis.github.io/splatfusion/) · [Paper (DOI)](https://doi.org/10.1109/3DV69130.2026.00179)

## Overview

SplatFusion addresses 3D scene completion from two or three wide-baseline input images with limited overlap. It combines an initial Gaussian scene representation with pretrained video diffusion priors. Scene-consistent temporal guidance aligns generated views with the evolving 3D geometry, and the resulting views are used to refine the scene. The diffusion model is not retrained or fine-tuned; the Gaussian representation is optimized per scene.

## Repository contents

This repository contains the academic project website and its demonstration assets (`index.html` and `static/`). It does not contain the reconstruction or training implementation.

To preview the website locally, run the following command from the repository root and open `http://localhost:8000`:

```sh
python -m http.server 8000
```

## Citation

```bibtex
@inproceedings{younis2026splatfusion,
  title={SplatFusion: Training-Free 3D Scene Completion from Sparse Views Using Temporal Diffusion Priors and Gaussian Splatting},
  author={Younis, Tanveer and Khan, Dawar and Cheng, Zhanglin},
  booktitle={2026 International Conference on 3D Vision (3DV)},
  pages={1895--1904},
  year={2026},
  doi={10.1109/3DV69130.2026.00179}
}
```

## Acknowledgments

The project website acknowledges the [Nerfies](https://github.com/nerfies/nerfies.github.io) project page template. Third-party assets remain subject to their respective terms.
