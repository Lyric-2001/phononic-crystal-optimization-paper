[README.md](https://github.com/user-attachments/files/30832800/README.md)
# A Data-Driven Framework for Band-Structure Optimization and Valley-Topological Control in Phononic Crystals

This repository contains the manuscript and publication information for the study:

> **A data-driven framework for band-structure optimization and valley-topological control in phononic crystals**

![Journal of Applied Physics article homepage](JAP.png)

## Overview

This work develops a unified design framework for two-dimensional phononic crystals that combines machine-learning-based surrogate modeling, global optimization, and valley-topological control. A multilayer perceptron (MLP) is trained to learn the nonlinear relationship between unit-cell geometry and band-gap performance, while particle swarm optimization (PSO) is used to search the design space efficiently. Unit-cell rotation is then introduced as a symmetry-breaking degree of freedom to regulate valley topology and interface-state transport.

## Key Results

- The MLP surrogate model outperformed the CNN and SVM benchmark models in prediction accuracy and convergence behavior.
- The optimized valley-related branch separation reached **16,229 Hz**, spanning **7,347-23,579 Hz** along the Gamma-K-M-Gamma path.
- The reported MLP model achieved a mean squared error of **6.54 x 10^-5**.
- The surrogate-assisted optimization reduced the computational cost by approximately **four orders of magnitude** compared with exhaustive finite-element evaluation.
- Rotation-induced band reconstruction enabled valley-dependent edge states and controllable topological phase transitions.
- Numerical results demonstrated robust interface-state propagation through bends, stubs, cavity defects, and disordered perturbations.

## Methodology

1. Construct a parameterized clover-shaped locally resonant phononic-crystal unit cell on an aluminum substrate.
2. Generate a 5,000-sample finite-element dataset using COMSOL Multiphysics and automated eigenfrequency analysis.
3. Train and evaluate MLP, CNN, and SVM surrogate models using an 80%/10%/10% train-validation-test split.
4. Apply PSO to optimize the valley-related band separation.
5. Tune the unit-cell rotation to control valley topology and assemble heterostructures with opposite valley Chern numbers.
6. Evaluate interface-state transport in ideal and perturbed channels.

## Repository Contents

- `Manuscript.pdf` - manuscript describing the full theory, numerical model, optimization workflow, and results.
- `JAP.png` - journal homepage / article information image for the *Journal of Applied Physics*.

## Publication

- **Journal:** *Journal of Applied Physics*
- **Volume:** 140
- **Year:** 2026
- **DOI:** [10.1063/5.0343068](https://doi.org/10.1063/5.0343068)
- **Submitted:** 10 May 2026
- **Accepted:** 22 July 2026

## Authors and Affiliations

- Weike Li, Jianhua Lin, Yongzhi Ouyang, Tao Yang, Rengui Bi, and Yingli Li
- College of Physics and Electromechanical Engineering, Jishou University, Xiangxi 416000, China
- Key Laboratory of Traffic Safety on Track, Ministry of Education, School of Traffic and Transportation Engineering, Central South University, Changsha 410075, China

## Citation

```text
W. Li, J. Lin, Y. Ouyang, T. Yang, R. Bi, and Y. Li,
"A data-driven framework for band-structure optimization and
valley-topological control in phononic crystals,"
Journal of Applied Physics 140, 000000 (2026).
https://doi.org/10.1063/5.0343068
```

## Data and Code Availability

The data supporting the findings are available from the corresponding authors upon reasonable request. Source code and related implementation files are intended to be made available in this repository following publication.

## Acknowledgments

This work was supported by the National Natural Science Foundation of China (Grant No. U2568226), the Scientific Research Foundation of Hunan Provincial Education Department (Grant Nos. 2026JJ80703 and 2025JJ20004), and the Research Foundation of the Natural Science Foundation of Hunan Province (Grant No. 24B0488).
