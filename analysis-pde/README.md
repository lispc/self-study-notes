# 分析与偏微分方程

> 面向具备大学工科数学基础（微积分、线性代数、复变函数）的自学者。本书是数学线的分析、算子理论与偏微分方程地基：前半部为[数论与自守形式](../number-theory/README.md)提供 Hilbert–Schmidt 积分核算子、谱理论与复分析进阶工具（三线定理、Jensen 公式、Mellin 变换）；后半部建立分布、Sobolev 空间、椭圆算子谱与 Navier–Stokes / 湍流反常耗散的现代 PDE 理论，直接对接 *Post-Millennium Problem 5*（湍流第零定律）。
>
> 参考主线教材：Stein & Shakarchi《Real Analysis》与《Complex Analysis》；Reed & Simon《Methods of Modern Mathematical Physics, Vol. I》；Titchmarsh《The Theory of the Riemann Zeta-Function》（第 4 章解析工具）；Evans《Partial Differential Equations》与 Brezis《Functional Analysis, Sobolev Spaces and PDEs》；Robinson–Rodrigo–Sadowski《The Three-Dimensional Navier–Stokes Equations》与 Frisch《Turbulence》。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：实分析、Hilbert 空间与算子

1. [测度、Lebesgue 积分与 $L^p$ 空间](docs/01-measure-lebesgue-lp.md)：$\sigma$-代数与测度、Lebesgue 积分、单调/控制收敛与 Fatou 引理、Fubini–Tonelli 换序、Hölder 与 Minkowski 不等式、Riesz–Fischer 完备性
2. [Hilbert 空间、正交投影与谱理论](docs/02-hilbert-spaces-spectral-theory.md)：内积完备化、正交分解与唯一投影、Bessel 与 Parseval 等式、Riesz 表示定理、伴随算子、紧自伴算子谱定理与二阶矩有效秩不等式 $\operatorname{rank} T \ge (\operatorname{tr} T)^2 / \operatorname{tr}(T^2)$
3. [积分核算子与 Hilbert–Schmidt 算子](docs/03-integral-kernels-hilbert-schmidt.md)：平方可积核与紧算子、伴随核 $K^*(x,y)=\overline{K(y,x)}$、Hilbert–Schmidt 恒等式 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \iint \lvert K\rvert^2 = \sum \lvert\lambda_n\rvert^2$、有限矩阵核配对作为 Kudla 跷跷板的原型

### 第二部分：复分析进阶工具与位势理论

4. [复分析进阶工具：三线定理、Jensen 公式与 Mellin 变换](docs/04-advanced-complex-analysis-tools.md)：Pringsheim 正系数定理、Hadamard 三线定理、Jensen 公式与 Littlewood 引理（盒内零点计数）、Mellin 变换与平滑权（$1/n - 1/y$ 对应分母 $z(z+1)$）
8. [对数位势理论、平衡测度与复零点分布](docs/08-logarithmic-potential-equilibrium-measure-complex-zeros.md)：归一化多项式对数位势与分布 Poisson 方程 $\Delta_w V_\mu = 2\pi\mu$、跨曲线法向导数跳变与 Sokhotski–Plemelj 公式、对数能量泛函与平衡测度（手算 Chebyshev 反正弦律与高斯外场 Wigner 半圆律）、辐角原理与 Rouché 指数精度零点定位、弱收敛两排点反例及共同围道多平移零点分配

### 第三部分：偏微分方程、Navier–Stokes 与湍流理论

5. [广义函数、Sobolev 空间与椭圆边值问题](docs/05-distributions-sobolev-elliptic-pde.md)：分布与弱导数、Sobolev 空间 $W^{k,p}$ / $H_0^1(\Omega)$ 与迹定理、Poincaré 不等式、Sobolev 嵌入与 Rellich–Kondrachov 紧性、Lax–Milgram 定理与 Dirichlet 拉普拉斯算子的离散谱
6. [热方程、Stokes 算子与 Navier–Stokes 方程的数学理论](docs/06-heat-stokes-navier-stokes-pde.md)：热核平滑与能量耗散、Helmholtz–Leray 正交分解与 Leray 投影 $\mathbb{P}$、Stokes 算子 $A = -\mathbb{P}\Delta$ 的离散光滑无散本征基、三线性反对称性与 Leray–Hopf 弱解、标度临界分析（2D 全局光滑 vs 3D 能量超临界）与 LPS/BKM/CKN 正则性判据
7. [湍流的数学理论：能量级串、Kolmogorov 标度与反常耗散](docs/07-turbulence-kolmogorov-anomalous-dissipation.md)：三维涡旋拉伸 vs 二维 Fjørtoft 逆向能量级串、Kolmogorov K41 理论（$k^{-5/3}$ 谱、耗散尺度 $\eta$ 与 $4/5$ 定律）、Doering–Foias 耗散率上界定理 $\varepsilon \le C\,U^3/L$ 完整证明、Onsager 猜想与 Constantin–E–Titi 交换子证明、Post-Millennium Problem 5（通有正则性与湍流第零定律）

## 与其他书的接口

- 下游是[数论与自守形式](../number-theory/README.md)：第 4 章的 Pringsheim 定理支撑 [02s Landau 正性定理](../number-theory/docs/02s-pnt-perron-zero-free-landau.md)，三线定理与 Jensen 公式支撑 [03s 二次扭转零密度](../number-theory/docs/03s-mobius-reciprocity-zero-density.md)；第 2–3 章的 Hilbert–Schmidt 核、谱定理与有效秩不等式直接支撑 [07s 酉群对偶对与 Theta 提升跷跷板](../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)及[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)。
- 与物理线[理论力学](../classical-mechanics/README.md)与[热统书](../thermal-physics/README.md)：第 6–7 章的 Navier–Stokes PDE 与湍流统计理论直接承接[理论力学第 16 章（连续介质与流体力学）](../classical-mechanics/docs/16-fluid-mechanics-navier-stokes.md)与[热统书第 17 章（涨落理论）](../thermal-physics/docs/17-fluctuation-theory.md)；第 8 章的对数位势跳变与辐角原理零点匹配直接支撑[热统书第 29 章（XXZ 弦假设、TBA 与 QTM）](../thermal-physics/docs/29-string-hypothesis-tba-yang-yang-qtm.md)。
- 与物理线[量子力学书](../quantum-mechanics/README.md)：第 2 章的 Hilbert 空间与伴随/自伴算子是量子力学形式体系与 [09s2 二次量子化严格版](../quantum-mechanics/docs/09s2-second-quantization-rigor.md) 的严格数学对应。
