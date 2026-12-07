### Jintai Li · 李金泰

**Computational geophysics · numerical solvers for 3D electromagnetic forward & inverse problems**

I build the numerical machinery behind geophysical imaging: mostly **C++** (Eigen / FFTW / MUMPS, MPI
for domain-decomposed assembly), wrapped for Python with **Cython**. My research interest is making
large-scale inverse problems cheap enough to be practical — second-order optimisation, low-rank
Hessian approximations, and multi-objective weighting for joint datasets.

博士阶段做的是三维电磁正反演：柱坐标系线性近似、八叉树有限元、多重低秩修正的高斯-牛顿反演。

---

#### Selected repositories

| Repository | What it is |
|---|---|
| **[tunnelSigma](https://github.com/jinTai-GitHub/tunnelSigma)** | C++/Cython implementation of the cylindrical-grid linear-approximation method for 3D borehole EMI modelling — published in *Geophysics* (2026) 91(2), D89–D100. [doi:10.1190/GEO-2024-0563](https://doi.org/10.1190/GEO-2024-0563) |
| **[temSpectrum](https://github.com/jinTai-GitHub/temSpectrum)** | Python package: forward operator and regularised spectrum extraction for arbitrary-waveform TEM data, with Hessian-based uncertainty propagation |
| **[cjg-latex-template](https://github.com/jinTai-GitHub/cjg-latex-template)** | Unofficial LaTeX layout implementation of the *Chinese Journal of Geophysics* manuscript format (typesetting preview only — the journal accepts Word) |

#### Currently

PhD candidate, School of Geosciences and Info-Physics, Central South University (Changsha).
Graduating December 2026.

#### Contact

`lijintai2022@126.com`
