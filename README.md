### 李金泰 · Jintai Li

**计算地球物理 / 三维电磁正演与反演的高性能数值实现**

博士阶段做的是三维电磁正反演：八叉树矢量有限元、多重低秩修正的高斯–牛顿反演。
日常写 C++（Eigen / FFTW / MUMPS，MPI 做域分解组装），用 Cython 封装给 Python 调用。
针对特定场景的正演加速，另有一套全域三维电磁线性近似方案——以代理模型替代全波仿真。
关心的问题是把大规模仿真与反演（优化）问题算得足够便宜——混合求解器、二阶优化、低秩 Hessian 近似、多目标联合优化。

**Computational geophysics · numerical solvers for 3D EM forward & inverse problems.**
I build the numerical machinery behind geophysical imaging: mostly **C++** (Eigen / FFTW / MUMPS,
MPI for domain-decomposed assembly), wrapped for Python with **Cython**. For a restricted class of
problems I also use a global 3D linear approximation — a surrogate model in place of full-wave
simulation — to speed up forward modelling. My interest is making large-scale simulation and
inversion (optimisation) cheap enough to be practical — hybrid solvers, second-order optimisation,
low-rank Hessian approximation, and multi-objective joint optimisation.

---

### 论文 / Publications

| # | 论文 | 代码 |
|---|---|---|
| 1 | Li, J., J. Liu, W. Liu, J. Ou, R. Liu, 2026. **3D linear approximation modeling of borehole EM response for underground whole-space prospecting.** *Geophysics*, 91(2), D89–D100. [doi](https://doi.org/10.1190/GEO-2024-0563) | [tunnelSigma](https://github.com/jinTai-GitHub/tunnelSigma) |
| 2 | Li, J., J. Liu, W. Liu, R. Guo, K. Du, R. Liu, 2024. **3-D imaging of whole-space environments with electromagnetic induction sensors based on linear approximation.** *Tunnelling and Underground Space Technology*, 147, 105708. [doi](https://doi.org/10.1016/j.tust.2024.105708) | [tunnel-linear-inv](https://github.com/jinTai-GitHub/tunnel-linear-inv) |
| 3 | 李金泰, 柳建新, 江世宇, 等. **低感应数电磁法在月球钛铁矿勘查中的应用.** 中南大学学报（自然科学版）, 2025, 56(11). | [surface-emi-linear](https://github.com/jinTai-GitHub/surface-emi-linear) |

---

### 仓库 / Repositories

#### ① 线性近似快速正演：一套方法，四种受限工作空间

*One linear-approximation framework, instantiated for four constrained working spaces.*

| 仓库 | 环境 | 约束 | 说明 |
|---|---|---|---|
| **[tunnelSigma](https://github.com/jinTai-GitHub/tunnelSigma)** | 钻孔 / 井下 | 二维约束 | C++/Cython，柱坐标系 + 2D FFT，*Geophysics* 2026 |
| **[tunnel-linear-inv](https://github.com/jinTai-GitHub/tunnel-linear-inv)** | 巷道 | 一维约束 | 全空间 EMI 正演 + 三维反演，*TUST* 2024 |
| **[surface-emi-linear](https://github.com/jinTai-GitHub/surface-emi-linear)** | 浅地表 | 开放空间 | 地面 EMI 线性建模与成像；月球算例基础 |
| **[tunnel-gravity](https://github.com/jinTai-GitHub/tunnel-gravity)** | 巷道（重力场） | 一维约束 | 密度异常推广，**未成文**的实验代码 |

#### ② 有限元 / Finite element

*Two FEM lines: unstructured octree vs. structured regular grid.*

| 仓库 | 网格 | 说明 |
|---|---|---|
| **[VFEM](https://github.com/jinTai-GitHub/VFEM)** | 八叉树（非结构） | 棱边（矢量）基函数、MPI + MUMPS、SMW 低秩加速；已并入 octreeEM |
| **[regular-grid-fem](https://github.com/jinTai-GitHub/regular-grid-fem)** | 规则网格 | Python + Cython + C++ 三层架构，含半空间场、Hankel 变换等可复用子模块 |

#### ③ 工具与其它 / Tools

| 仓库 | 说明 |
|---|---|
| **[temSpectrum](https://github.com/jinTai-GitHub/temSpectrum)** | 任意发射波形 TEM 的正演算子与正则化频谱提取，含 Hessian 误差传播 |
| **[TEM1D](https://github.com/jinTai-GitHub/TEM1D)** | TEM 一维层状正反演 + PySide6 图形界面（数据文件未随仓库发布） |
| **[cjg-latex-template](https://github.com/jinTai-GitHub/cjg-latex-template)** | 《地球物理学报》版式实现的 LaTeX 类文件（非官方，仅作排版预览） |

> 这些仓库大多写于数年前，**已归档、不再维护**。数值部分可信（产出过已发表结果），
> 但构建环境已经漂移，重新跑起来通常需要借助 AI 辅助排查。
>
> Most of these are **archived research code**: the numerics are sound (they produced the
> publications above), but the build setups have drifted and are no longer maintained.

---

### 目前 / Currently

中南大学地球科学与信息物理学院 博士研究生，2026 年 12 月毕业。
PhD candidate, School of Geosciences and Info-Physics, Central South University. Graduating December 2026.

### 联系 / Contact

`lijintai2022@126.com`

