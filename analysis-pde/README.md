# 分析与偏微分方程

> 面向具备大学工科数学基础（微积分、线性代数、复变函数）的自学者。本书是数学线的分析与算子理论地基，既为[数论与自守形式](../number-theory/README.md)提供 Hilbert–Schmidt 积分核算子、谱理论与复分析进阶工具（三线定理、Jensen 公式、Mellin 变换），也为后续 *Post-Millennium Problems* 中的 Yang–Mills（Problem 5）与 Navier–Stokes（Problem 6）预留偏微分方程与 Sobolev 空间的生长位。
>
> 参考主线教材：Stein & Shakarchi《Real Analysis》与《Complex Analysis》；Reed & Simon《Methods of Modern Mathematical Physics, Vol. I》；Titchmarsh《The Theory of the Riemann Zeta-Function》（第 4 章解析工具）。

---

## 目录

编号留有空位，便于日后随 *Post-Millennium Problems* 系列持续增补。

### 第一部分：实分析、Hilbert 空间与算子

1. [测度、Lebesgue 积分与 $L^p$ 空间](docs/01-measure-lebesgue-lp.md)：$\sigma$-代数与测度、Lebesgue 积分、单调/控制收敛与 Fatou 引理、Fubini–Tonelli 换序、Hölder 与 Minkowski 不等式、Riesz–Fischer 完备性
2. [Hilbert 空间、正交投影与谱理论](docs/02-hilbert-spaces-spectral-theory.md)：内积完备化、正交分解与唯一投影、Bessel 与 Parseval 等式、Riesz 表示定理、伴随算子、紧自伴算子谱定理与二阶矩有效秩不等式 $\operatorname{rank} T \ge (\operatorname{tr} T)^2 / \operatorname{tr}(T^2)$
3. [积分核算子与 Hilbert–Schmidt 算子](docs/03-integral-kernels-hilbert-schmidt.md)：平方可积核与紧算子、伴随核 $K^*(x,y)=\overline{K(y,x)}$、Hilbert–Schmidt 恒等式 $\lVert T\rVert_{\mathrm{HS}}^2 = \operatorname{tr}(T^*T) = \iint \lvert K\rvert^2 = \sum \lvert\lambda_n\rvert^2$、有限矩阵核配对作为 Kudla 跷跷板的原型

### 第二部分：复分析进阶工具

4. [复分析进阶工具：三线定理、Jensen 公式与 Mellin 变换](docs/04-advanced-complex-analysis-tools.md)：Pringsheim 正系数定理、Hadamard 三线定理、Jensen 公式与 Littlewood 引理（盒内零点计数）、Mellin 变换与平滑权（$1/n - 1/y$ 对应分母 $z(z+1)$）

## 与其他书的接口

- 下游是[数论与自守形式](../number-theory/README.md)：第 4 章的 Pringsheim 定理支撑 [02s Landau 正性定理](../number-theory/docs/02s-pnt-perron-zero-free-landau.md)，三线定理与 Jensen 公式支撑 [03s 二次扭转零密度](../number-theory/docs/03s-mobius-reciprocity-zero-density.md)；第 2–3 章的 Hilbert–Schmidt 核、谱定理与有效秩不等式直接支撑 [07s 酉群对偶对与 Theta 提升跷跷板](../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)及[论文阅读第 2 篇](../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md)。
- 与物理线[量子力学书](../quantum-mechanics/README.md)：第 2 章的 Hilbert 空间与伴随/自伴算子是量子力学形式体系与 [09s2 二次量子化严格版](../quantum-mechanics/docs/09s2-second-quantization-rigor.md) 的严格数学对应。
