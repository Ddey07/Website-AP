---
title: Software
cms_exclude: true

# View
view: card

# Optional cover image (relative to `assets/media/` folder).
image:
  caption: ''
  filename: ''
---

We develop and maintain open-source packages, in Python and R, that implement the statistical methods from our research. All are available on GitHub.

## bmwspatial

**Bigraphical Matérn–Whittle (BMW) processes for big multivariate spatial data.** A Python package for fitting multivariate Gaussian processes on any spatial domain, including irregular shapes and networks. It estimates the model, predicts a variable where it was not observed, and learns the graph that links the variables. The computation is matrix-free, so the cost of each step grows linearly with the number of locations times variables. Implements the methods of [Dey, Manna & Geoga (2026)](https://arxiv.org/abs/2609.01950).

[View on GitHub »](https://github.com/Ddey07/bmwspatial)

```bash
pip install git+https://github.com/Ddey07/bmwspatial.git
```

## M²FPCA

**Multivariate Functional Principal Component Analysis for Mixed-Type Functional Data.** Joint covariance estimation and functional PCA for multiple functional variables measured on different scales — continuous, truncated, ordinal, and binary — over a common time domain. Built on a latent Gaussian copula, it produces shared temporal eigenfunctions and subject-level scores that borrow strength across variables, and supports regular grids as well as irregular, sparse, and asynchronous sampling. Implements the methods of [Dey, Ghosal, Merikangas & Zipunnikov (2026)](https://arxiv.org/abs/2603.11385).

[View on GitHub »](https://github.com/Ddey07/M2FPCA)

```r
remotes::install_github("Ddey07/M2FPCA")
```

## SGCTools

**Semiparametric Gaussian Copula tools for mixed and functional data.** Estimates latent correlations across continuous, truncated, ordinal (any number of categories), and binary data types, with covariance estimation and functional principal component analysis for mixed-type functional data. Implements the methods of [Dey & Zipunnikov (2026)](https://arxiv.org/abs/2205.06868) and [Dey, Ghosal, Merikangas & Zipunnikov (2024)](https://doi.org/10.1002/sim.10240).

[View on GitHub »](https://github.com/Ddey07/SGCTools)

```r
devtools::install_github("Ddey07/SGCTools")
```
