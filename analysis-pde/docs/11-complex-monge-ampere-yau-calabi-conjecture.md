# 复 Monge–Ampère 方程、连续性方法与丘成桐 Calabi 猜想证明

> **路线图位置**：分析与偏微分方程 · 第 11 章（第三部分：偏微分方程、Navier–Stokes 与几何分析；承接第 10 章，完成[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)中 Calabi 猜想的完整 PDE 证明）
> **前置知识**：[第 5 章 广义函数、Sobolev 空间与椭圆边值问题](05-distributions-sobolev-elliptic-pde.md)（Sobolev 空间、嵌入与椭圆算子理论）、[第 9 章 Ricci 流与几何分析](09-ricci-flow-hamilton-perelman.md)（几何演化方程与极大值原理对照）、[第 10 章 实 Monge–Ampère 方程、Caffarelli 正则性与最优传输](10-real-monge-ampere-optimal-transport.md)（实 Monge–Ampère、凹凸性与 Evans–Krylov 定理）、[代数几何第 9 章 复流形、全纯向量丛与层上同调](../../algebraic-geometry/docs/09-complex-manifolds-sheaves-cohomology.md)（复流形、$\partial$ 与 $\bar{\partial}$ 算子）、[代数几何第 10 章 Kähler 几何、Hodge 分解与 Hodge 菱形](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)（Kähler 度规、$\partial\bar{\partial}$-引理与 Hodge 理论）、[代数几何第 11 章 Calabi–Yau 流形与镜像对称入门](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)（Calabi–Yau 流形与 Calabi 猜想陈述）。
> **学习目标**：掌握将 Calabi 猜想精确化归为复 Monge–Ampère 方程 $(\omega + i\partial\bar{\partial}\varphi)^n = e^F\omega^n$ 的完整几何步骤，独立写出 Calabi 唯一性定理的 6 行积分分部证明；打通连续性方法（Continuity Method）的开性（Fréchet 导数即复拉普拉斯算子 $\Delta_{\omega_{\varphi_t}}$ + 隐函数定理）与闭性框架；完整推演丘成桐（Yau, 1978）先验估计全链条——$C^0$ 估计（Moser 迭代与 Green 函数启动）、$C^2$ 估计（同步对角化法坐标下的 Laplacian 极大值原理与 Yau 辅助函数 $H = \ln(n+\Delta_\omega\varphi) - A\varphi$）、$C^{2,\alpha}$ 与 $C^\infty$ 正则性（Evans–Krylov 凹性定理、Calabi 三阶估计与 Schauder 拔升）；最后俯瞰 Kähler–Einstein 度规三分律（$c_1 = 0,\lt 0,\gt 0$）以及 Fano 情形下的 Matsushima 障碍与 K-多稳定性定理。
>
> **符号约定**：本章研究连通紧致无边复 $n$ 维 Kähler 流形 $(X, \omega)$。为与复 Monge–Ampère 方程的标准文献（Yau, Błocki, Székelyhidi）完全对齐，本章将[代数几何第 10 章](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)中的因子 $\frac{1}{2}$ 吸收进 Hermitian 度规分量 $g_{j\bar{k}}$，记 Kähler 形式为 $\omega = i\,g_{j\bar{k}}\,dz^j \wedge d\bar{z}^k$（采用 Einstein 求和约定），从而 $\omega_\varphi = \omega + i\partial\bar{\partial}\varphi$ 对应的度规分量直接写作 $g_{\varphi,j\bar{k}} = g_{j\bar{k}} + \varphi_{j\bar{k}}$（下标表示偏导数 $\varphi_{j\bar{k}} := \partial_j\partial_{\bar{k}}\varphi$）。伴随的复拉普拉斯算子记为 $\Delta_\omega f := g^{j\bar{k}}\partial_j\partial_{\bar{k}} f$（与对应黎曼度规的 Laplace–Beltrami 算子满足 $\Delta_\omega = \frac{1}{2}\Delta_{g_{\mathrm{R}}}$，与非负 Hodge 拉普拉斯算子满足 $\Delta_\omega = -\Delta_{\bar{\partial}}$）。

---

## 1. 一句话总结

**丘成桐证明 Calabi 猜想的核心壮举，是利用 $\partial\bar{\partial}$-引理把“寻找指定 Ricci 曲率的 Kähler 度规”压缩成一个标量完全非线性椭圆方程 $(\omega + i\partial\bar{\partial}\varphi)^n = e^F\omega^n$，再架起连续性方法之桥，用一套极其精妙的几何分析先验估计链条——Moser 迭代锁死 $C^0$、对角化法坐标下 $H = \ln(n+\Delta_\omega\varphi) - A\varphi$ 的极大值原理锁死 $C^2$、复 Monge–Ampère 算子的凹性与 Evans–Krylov 定理（或 Calabi $C^3$ 估计）锁死 $C^{2,\alpha}$——一举证明解集合非空、既开又闭，从而宣告任意满足 $c_1(X) = 0$ 的紧 Kähler 流形都携带着唯一的 Ricci 平坦度规。**

---

## 2. 从 Kähler 几何到复 Monge–Ampère 方程（Calabi 猜想的 PDE 化归）

在[第 10 章](10-real-monge-ampere-optimal-transport.md)中，我们研究的是 $\mathbb{R}^n$ 上凸函数的实 Monge–Ampère 方程 $\det(D^2 u) = f$。现在把舞台搬到紧复 $n$ 维 Kähler 流形 $(X, \omega)$ 上，惊人的是，复几何中的 Ricci 曲率恰好是体积元对数的复 Hessian，从而把几何问题瞬间变成实 Monge–Ampère 方程的复孪生兄弟。

### 2.1 Kähler 形式、Ricci 形式与第一 Chern 类

设 $(X, \omega)$ 是连通紧致复 $n$ 维 Kähler 流形。在局部全纯坐标 $(z^1, \dots, z^n)$ 下，Hermitian 度规矩阵 $g = (g_{j\bar{k}})$ 正定且满足 $g_{j\bar{k}} = \overline{g_{k\bar{j}}}$，基本 $(1,1)$-形式写作：

$$\omega = i\,g_{j\bar{k}}\,dz^j \wedge d\bar{z}^k.$$

验证实性：$\overline{\omega} = -i\,\overline{g_{j\bar{k}}}\,d\bar{z}^j\wedge dz^k = i\,g_{k\bar{j}}\,dz^k\wedge d\bar{z}^j = \omega$。写实坐标 $z^j = x^j + i y^j$，有 $i\,dz^j\wedge d\bar{z}^j = 2\,dx^j\wedge dy^j \gt 0$，因此顶阶外幂给出正的体积形式：

$$\omega^n = n!\,\det(g_{j\bar{k}})\,i\,dz^1\wedge d\bar{z}^1 \wedge \cdots \wedge i\,dz^n\wedge d\bar{z}^n = 2^n n!\,\det(g_{j\bar{k}})\,dx^1\wedge dy^1 \wedge \cdots \wedge dx^n\wedge dy^n \gt 0.$$

Kähler 条件 $d\omega = 0$ 在局部等价于 $\partial\omega = 0$（因 $\omega$ 为实形式，自动蕴含 $\bar{\partial}\omega = 0$），展开即对称性：

$$\frac{\partial g_{j\bar{k}}}{\partial z^l} = \frac{\partial g_{l\bar{k}}}{\partial z^j}, \qquad \frac{\partial g_{j\bar{k}}}{\partial \bar{z}^l} = \frac{\partial g_{j\bar{l}}}{\partial \bar{z}^k}.$$

正是这条对称性带来两个极其优雅的后果：

**后果一（二阶欧氏全纯法坐标）**：在每一点 $p \in X$ 附近都存在全纯坐标 $(z^1, \dots, z^n)$，使得 $g_{j\bar{k}}(p) = \delta_{jk}$ 且所有一阶偏导数 $\partial_l g_{j\bar{k}}(p) = \partial_{\bar{l}} g_{j\bar{k}}(p) = 0$。若再作一个常值酉变换，还可同时令任意给定的 Hermitian $(1,1)$-张量 $\varphi_{j\bar{k}}(p)$ 对角化。

**后果二（Ricci 形式的极简公式）**：一般黎曼几何中 Ricci 张量需要堆砌 Christoffel 符号与二次项，但在 Kähler 几何里，Chern 联络的唯一非零 Christoffel 符号是 $\Gamma^p_{jk} = g^{p\bar{q}}\partial_j g_{k\bar{q}}$，其迹恰为：

$$\Gamma^p_{jp} = g^{p\bar{q}}\frac{\partial g_{p\bar{q}}}{\partial z^j} = \frac{\partial}{\partial z^j}\ln\det(g_{p\bar{q}}).$$

因此 Ricci 曲率张量 $R_{j\bar{k}} = -\partial_{\bar{k}}\Gamma^p_{jp}$ 化简为令人屏息的局部表达式：

$$R_{j\bar{k}} = -\frac{\partial^2}{\partial z^j \partial\bar{z}^k}\ln\det(g_{p\bar{q}}).$$

相应的 Ricci $(1,1)$-形式定义为：

$$\operatorname{Ric}(\omega) := i\,R_{j\bar{k}}\,dz^j\wedge d\bar{z}^k = -i\partial\bar{\partial}\ln\det(g_{p\bar{q}}).$$

**验证符号（$\mathbb{CP}^1$ 的 Fubini–Study 度规）**：在仿射卡 $z \in \mathbb{C}$ 上，$g_{1\bar{1}} = (1+\lvert z\rvert^2)^{-2}$，则 $\operatorname{Ric}(\omega) = -i\partial\bar{\partial}(-2\ln(1+\lvert z\rvert^2)) = 2i\partial\bar{\partial}\ln(1+\lvert z\rvert^2) = 2\omega \gt 0$，确实给出正曲率圆球。并且积分 $\int_{\mathbb{CP}^1}\frac{1}{2\pi}\operatorname{Ric}(\omega) = \frac{1}{2\pi}\int_{\mathbb{C}}\frac{4\,dx\wedge dy}{(1+r^2)^2} = \frac{4\pi}{2\pi} = 2 = \chi(\mathbb{CP}^1)$，精确核对了 $2\pi$ 归一化。

**验证全局良定性（变换律）**：设 $w = w(z)$ 是局部全纯坐标变换，Jacobian 矩阵为 $J^a_j = \frac{\partial w^a}{\partial z^j}$。由度规变换律 $g_{j\bar{k}}(z) = J^a_j\,\tilde{g}_{a\bar{b}}(w)\,\overline{J^b_k}$，两侧取行列式得：

$$\det\bigl(g_{j\bar{k}}(z)\bigr) = \lvert\det J(z)\rvert^2\,\det\bigl(\tilde{g}_{a\bar{b}}(w)\bigr).$$

由于 $\det J(z)$ 是局部处处非零的全纯函数，取对数后的额外项可局部裂解为全纯函数与反全纯函数之和：

$$\ln\lvert\det J(z)\rvert^2 = \ln\det J(z) + \overline{\ln\det J(z)}.$$

因为 $\bar{\partial}(\ln\det J) = 0$ 且 $\partial(\overline{\ln\det J}) = 0$，算子 $\partial\bar{\partial} = -\bar{\partial}\partial$ 将这一项彻底湮灭！因此：

$$-i\partial\bar{\partial}\ln\det\bigl(g_{j\bar{k}}(z)\bigr) = -i\partial\bar{\partial}\ln\det\bigl(\tilde{g}_{a\bar{b}}(w)\bigr).$$

故 $\operatorname{Ric}(\omega)$ 是 $X$ 上全局良定义的实 $(1,1)$-形式。又因为局部上 $\operatorname{Ric}(\omega) = d\bigl(-i\bar{\partial}\ln\det g\bigr)$，它还是 $d$-闭形式（$d\operatorname{Ric}(\omega) = 0$），从而确定了一个 de Rham 上同调类 $[\operatorname{Ric}(\omega)] \in H^2(X, \mathbb{R})$。

**证明 $[\operatorname{Ric}(\omega)] = 2\pi c_1(X)$ 与度规选取无关**：设 $\omega_1, \omega_2$ 是 $X$ 上任意两个 Kähler 度规，则体积元之比

$$h := \frac{\omega_2^n}{\omega_1^n} = \frac{\det(g_{2,j\bar{k}})}{\det(g_{1,j\bar{k}})} \in C^\infty(X, \mathbb{R}_{\gt 0})$$

在坐标变换下因子 $\lvert\det J\rvert^2$ 分子分母精确抵消，因此 $h$ 是全局良定义的光滑严格正函数。于是：

$$\operatorname{Ric}(\omega_2) - \operatorname{Ric}(\omega_1) = -i\partial\bar{\partial}\ln h = d\bigl(-i\bar{\partial}\ln h\bigr)$$

是一个全局 $d$-恰当形式！因此 $[\operatorname{Ric}(\omega_2)] = [\operatorname{Ric}(\omega_1)]$ 完全不依赖度规选取。再结合 Chern–Weil 理论（见[拓扑学第 6 章](../../topology/docs/06-characteristic-classes-chern-weil.md)），反典范线丛 $K_X^{-1} = \det(T^{1,0}X)$ 上诱导的 Hermitian 纤维度规恰好由 $\det(g_{j\bar{k}})$ 给出，其曲率 $(1,1)$-形式为 $\Theta_{\det TX} = -\partial\bar{\partial}\ln\det g$，故：

$$\left[\frac{\operatorname{Ric}(\omega)}{2\pi}\right] = \left[\frac{i}{2\pi}\Theta_{\det TX}\right] = c_1(TX) = c_1(X) \in H^2(X, \mathbb{R}).$$

### 2.2 $\partial\bar{\partial}$-引理化归：复 Monge–Ampère 方程

Calabi（1954）提出了一个大胆的逆问题：**既然每个 Kähler 度规 $\omega$ 的 Ricci 形式都落在 $2\pi c_1(X)$ 内，反过来，给定 $2\pi c_1(X)$ 中的任意实闭 $(1,1)$-形式 $\rho'$，能否在任意给定的 Kähler 类 $[\omega]$ 中找到一个唯一的 Kähler 度规 $\omega' \in [\omega]$，使得 $\operatorname{Ric}(\omega') = \rho'$？**

首先用 **$\partial\bar{\partial}$-引理**（见[代数几何第 10 章](../../algebraic-geometry/docs/10-kahler-geometry-hodge-theory.md)）把两个同调条件翻译为标量势函数：

**1. 目标 Ricci 形式的势函数 $F$**：因为 $\rho'$ 与 $\operatorname{Ric}(\omega)$ 同属于 $2\pi c_1(X)$，它们的差 $\rho' - \operatorname{Ric}(\omega)$ 是 $d$-恰当的实 $(1,1)$-形式。由紧 Kähler 流形上的 $\partial\bar{\partial}$-引理，存在光滑实函数 $F \in C^\infty(X, \mathbb{R})$（在加常数意义下唯一）使得：

$$\rho' - \operatorname{Ric}(\omega) = -i\partial\bar{\partial} F.$$

利用这个加常数的自由度，我们唯一地将 $F$ 归一化，使其满足总体积相容条件：

$$\int_X e^F\,\omega^n = \int_X \omega^n.$$

**2. 同 Kähler 类新度规的势函数 $\varphi$**：若 $\omega' \in [\omega]$ 是同一 Kähler 类中的另一 Kähler 形式，则 $\omega' - \omega$ 是 $d$-恰当的实 $(1,1)$-形式。再次调用 $\partial\bar{\partial}$-引理，存在光滑实函数 $\varphi \in C^\infty(X, \mathbb{R})$（同样在加常数意义下唯一）使得：

$$\omega' = \omega_\varphi := \omega + i\partial\bar{\partial}\varphi \gt 0,$$

其中不等式 $\omega_\varphi \gt 0$ 表示 Hermitian 矩阵 $(g_{j\bar{k}} + \varphi_{j\bar{k}})$ 在每一点正定（这样的函数 $\varphi$ 称为 **$\omega$-严格多重次调和函数**，strictly $\omega$-plurisubharmonic）。为钉住 $\varphi$ 的加常数自由度，加上零均值归一化 $\int_X \varphi\,\omega^n = 0$。

**3. 等价性推导**：将 $\omega_\varphi$ 代入 Ricci 形式之差：

$$\operatorname{Ric}(\omega_\varphi) - \operatorname{Ric}(\omega) = -i\partial\bar{\partial}\ln\frac{\omega_\varphi^n}{\omega^n}.$$

与 $\rho' - \operatorname{Ric}(\omega) = -i\partial\bar{\partial}F$ 相减，条件 $\operatorname{Ric}(\omega_\varphi) = \rho'$ 等价于：

$$-i\partial\bar{\partial}\left(\ln\frac{\omega_\varphi^n}{\omega^n} - F\right) = 0.$$

记 $u := \ln\frac{\omega_\varphi^n}{\omega^n} - F \in C^\infty(X, \mathbb{R})$。对 $i\partial\bar{\partial}u = 0$ 关于 $\omega$ 取迹即得 $\Delta_\omega u = 0$。在连通紧流形 $X$ 上，由极大值原理（或直接分部积分 $\int_X \lvert\partial u\rvert_\omega^2\,\omega^n = -\int_X u\,\Delta_\omega u\,\omega^n = 0$），$u$ 必为常数 $c \in \mathbb{R}$，即：

$$\omega_\varphi^n = e^{F + c}\,\omega^n.$$

现在对两边在 $X$ 上积分。注意 $\omega_\varphi - \omega = i\partial\bar{\partial}\varphi$，由二项式/望远镜恒等式：

$$\omega_\varphi^n - \omega^n = i\partial\bar{\partial}\varphi \wedge \sum_{k=0}^{n-1} \omega_\varphi^k \wedge \omega^{n-1-k} = d\!\left(i\bar{\partial}\varphi \wedge \sum_{k=0}^{n-1} \omega_\varphi^k \wedge \omega^{n-1-k}\right)$$

是 $d$-恰当形式（因为 $d\omega_\varphi = d\omega = 0$ 且 $\bar{\partial}^2 = 0$）。由 Stokes 定理，总体积是 Kähler 类的拓扑不变量：$\int_X \omega_\varphi^n = \int_X \omega^n$。结合 $F$ 的归一化 $\int_X e^F\omega^n = \int_X \omega^n$，立刻逼出：

$$e^c \int_X \omega^n = e^c \int_X e^F\,\omega^n = \int_X \omega_\varphi^n = \int_X \omega^n \implies e^c = 1 \implies c = 0.$$

于是，Calabi 猜想被精确等价地化归为紧 Kähler 流形上的**复 Monge–Ampère 方程**（Complex Monge–Ampère Equation）：

$$\frac{(\omega + i\partial\bar{\partial}\varphi)^n}{\omega^n} = \frac{\det(g_{j\bar{k}} + \varphi_{j\bar{k}})}{\det(g_{j\bar{k}})} = e^F, \qquad \omega + i\partial\bar{\partial}\varphi \gt 0, \qquad \int_X \varphi\,\omega^n = 0.$$

**复拉普拉斯算子的外微分恒等式**（后文反复使用）：对任意光滑函数 $f$，在 $p$ 点的法坐标（$g_{j\bar{k}}(p)=\delta_{jk}$）下直接展开 $\omega^{n-1} = (n-1)!\sum_j\prod_{l\ne j}(i\,dz^l\wedge d\bar{z}^l)$ 与 $i\partial\bar{\partial}f = \sum_{j,k} f_{j\bar{k}}\,i\,dz^j\wedge d\bar{z}^k$ 的楔积，即得全局等式：

$$n\,\frac{i\partial\bar{\partial}f\wedge\omega^{n-1}}{\omega^n} = g^{j\bar{k}}f_{j\bar{k}} = \Delta_\omega f, \qquad n\,\frac{i\partial f\wedge\bar{\partial}f\wedge\omega^{n-1}}{\omega^n} = g^{j\bar{k}}f_j f_{\bar{k}} = \lvert\partial f\rvert_\omega^2.$$

分部积分公式（因 $d\bigl(i f\bar{\partial}f\wedge\omega^{n-1}\bigr) = i\partial f\wedge\bar{\partial}f\wedge\omega^{n-1} + f\,i\partial\bar{\partial}f\wedge\omega^{n-1}$）：

$$\int_X f\,\Delta_\omega f\,\omega^n = -\int_X \lvert\partial f\rvert_\omega^2\,\omega^n \le 0.$$

特别地，若 $\omega_\varphi = \omega + i\partial\bar{\partial}\varphi \gt 0$，则立刻有两条至关重要的迹恒等式：

$$n + \Delta_\omega\varphi = g^{j\bar{k}}g_{\varphi,j\bar{k}} = \operatorname{tr}_\omega\omega_\varphi \gt 0, \qquad \Delta_{\omega_\varphi}\varphi = g_\varphi^{j\bar{k}}(g_{\varphi,j\bar{k}} - g_{j\bar{k}}) = n - \operatorname{tr}_{\omega_\varphi}\omega.$$

### 2.3 Calabi 唯一性定理（1957）：极简 6 行证明

Calabi 在提出猜想的同时，几乎不费吹灰之力地证明了解的唯一性（反倒是存在性悬而未决了整整 24 年！）：

**定理（Calabi 唯一性定理，1957）**：设 $\varphi_1, \varphi_2 \in C^\infty(X, \mathbb{R})$ 均满足 $\omega_a := \omega + i\partial\bar{\partial}\varphi_a \gt 0$（$a = 1, 2$）且 $\omega_1^n = \omega_2^n$，则 $\varphi_1 - \varphi_2$ 必为常数。若再满足 $\int_X \varphi_1\,\omega^n = \int_X \varphi_2\,\omega^n = 0$，则 $\varphi_1 \equiv \varphi_2$。

**证明**：令 $\psi := \varphi_1 - \varphi_2$，则 $\omega_1 - \omega_2 = i\partial\bar{\partial}\psi$。记辅助 $(n-1,n-1)$-形式 $T := \sum_{k=0}^{n-1}\omega_1^k\wedge\omega_2^{n-1-k}$，它是 $d$-闭形式且每项均为正定 $(1,1)$-形式的楔积。

**1.** 展开 $\omega_1^n - \omega_2^n = 0$：

$$0 = \omega_1^n - \omega_2^n = (\omega_1 - \omega_2) \wedge \sum_{k=0}^{n-1}\omega_1^k \wedge \omega_2^{n-1-k} = i\partial\bar{\partial}\psi \wedge T.$$

**2.** 两边同乘 $\psi$ 并在紧无边流形 $X$ 上积分：

$$0 = \int_X \psi\,i\partial\bar{\partial}\psi \wedge T.$$

**3.** 注意 $d(i\psi\bar{\partial}\psi\wedge T) = i\partial\psi\wedge\bar{\partial}\psi\wedge T + \psi\,i\partial\bar{\partial}\psi\wedge T$（因为 $\bar{\partial}\psi\wedge\bar{\partial}\psi = 0$，$\bar{\partial}^2\psi = 0$，$dT = 0$），应用 Stokes 定理分部积分：

$$0 = -\int_X i\partial\psi\wedge\bar{\partial}\psi \wedge T = -\sum_{k=0}^{n-1}\int_X i\partial\psi\wedge\bar{\partial}\psi \wedge \omega_1^k \wedge \omega_2^{n-1-k}.$$

**4.** 逐点正定性：在任一点 $p$ 同时对角化 $\omega_1$ 与 $\omega_2$，可设 $\omega_1 = \sum_{j=1}^n i\,dz^j\wedge d\bar{z}^j$，$\omega_2 = \sum_{j=1}^n \mu_j\,i\,dz^j\wedge d\bar{z}^j$（$\mu_j \gt 0$）。此时被积的每一个 $(n,n)$-形式都是 $\lvert\partial_j\psi\rvert^2$ 的严格正线性组合，特别地仅保留 $k = n-1$ 项就有：

$$0 \ge \int_X i\partial\psi\wedge\bar{\partial}\psi \wedge \omega_1^{n-1} = \frac{1}{n}\int_X \lvert\partial\psi\rvert_{\omega_1}^2\,\omega_1^n \ge 0.$$

**5.** 故 $\partial\psi \equiv 0$。因 $\psi$ 是实函数，$\bar{\partial}\psi = \overline{\partial\psi} \equiv 0$，从而 $d\psi = \partial\psi + \bar{\partial}\psi \equiv 0$。

**6.** 由 $X$ 连通知 $\psi \equiv \text{常数}$。结合零均值归一化即得 $\varphi_1 \equiv \varphi_2$。$\square$

---

## 3. 连续性方法（Continuity Method）：开性与闭性框架

复 Monge–Ampère 方程是**完全非线性**（对最高阶导数 $\varphi_{j\bar{k}}$ 取行列式）且**非一致椭圆**（椭圆系数 $g_\varphi^{j\bar{k}}$ 依赖未知解本身）的二阶偏微分方程。Calabi 本人指明了攻克存在性的经典路线——**连续性方法**：把目标右端项 $e^F$ 从平凡值 $1$ 平滑形变到 $e^F$。

### 3.1 单参数方程族与连通性策略

引入参数 $t \in [0, 1]$，考虑方程族：

$$(\omega + i\partial\bar{\partial}\varphi_t)^n = e^{tF + c_t}\,\omega^n, \qquad \omega + i\partial\bar{\partial}\varphi_t \gt 0, \qquad \int_X \varphi_t\,\omega^n = 0,$$

其中常数 $c_t \in \mathbb{R}$ 由总体积守恒唯一确定：

$$\int_X e^{tF + c_t}\,\omega^n = \int_X \omega^n \implies c_t = \ln\!\left(\frac{\int_X \omega^n}{\int_X e^{tF}\,\omega^n}\right).$$

立即注意到 $c_t$ 在整个 $t \in [0, 1]$ 上**一致有界**：设 $M_F := \sup_X \lvert F\rvert$，则 $e^{-t M_F} \le e^{tF} \le e^{t M_F}$，积分后取对数即得 $\lvert c_t\rvert \le t M_F \le M_F$。并且 $c_0 = 0$，以及因 $\int_X e^F\omega^n = \int_X \omega^n$ 有 $c_1 = 0$。

定义有解参数集合：

$$I := \bigl\{t \in [0, 1] : \text{存在光滑解 } \varphi_t \in C^\infty(X, \mathbb{R}) \text{ 满足上述方程族}\bigr\}.$$

显然 **$0 \in I$**（取平凡解 $\varphi_0 \equiv 0$，此时 $\omega_{\varphi_0} = \omega$ 且 $c_0 = 0$），故 $I$ 非空。由于 $[0, 1]$ 是连通空间，只要我们证明：
- **开性**：$I$ 是 $[0, 1]$ 中的相对开集；
- **闭性**：$I$ 是 $[0, 1]$ 中的闭集；

就立刻推出 $I = [0, 1]$，特别地 $1 \in I$，此时 $c_1 = 0$，方程恰好还原为 $(\omega + i\partial\bar{\partial}\varphi_1)^n = e^F\omega^n$，Calabi 猜想获证！

### 3.2 开性（Openness）完整证明

开性归功于经典的 **Banach 空间隐函数定理**与椭圆算子的 **Fredholm / Hodge 理论**。固定整数 $k \ge 4$ 与 Hölder 指数 $\alpha \in (0, 1)$，定义两个 Banach 流形：

$$\mathcal{B}_1 := \left\{\varphi \in C^{k,\alpha}(X, \mathbb{R}) : \int_X \varphi\,\omega^n = 0,\; \omega + i\partial\bar{\partial}\varphi \gt 0\right\},$$

$$\mathcal{B}_2 := \left\{h \in C^{k-2,\alpha}(X, \mathbb{R}) : \int_X e^h\,\omega^n = \int_X \omega^n\right\}.$$

验证它们确是光滑 Banach 流形：$\mathcal{B}_1$ 是闭子空间 $C_0^{k,\alpha}(X,\mathbb{R}) := \{\varphi\in C^{k,\alpha} : \int_X\varphi\,\omega^n = 0\}$ 中的开集（因 $X$ 紧致，正定性 $\omega_\varphi \gt 0$ 在 $C^2$ 拓扑下稳定）；$\mathcal{B}_2$ 是光滑泛函 $G(h) := \int_X e^h\omega^n - \int_X\omega^n$ 的零点集，且导数 $DG_h(u) = \int_X u\,e^h\omega^n$ 在任意 $h$ 处非零（取 $u \equiv 1$ 得正体积），故为余维 $1$ 的光滑 Banach 子流形。

定义非线性微分算子 $\Phi : \mathcal{B}_1 \to \mathcal{B}_2$：

$$\Phi(\varphi) := \ln\frac{(\omega + i\partial\bar{\partial}\varphi)^n}{\omega^n}.$$

由 Stokes 定理，$\int_X e^{\Phi(\varphi)}\omega^n = \int_X \omega_\varphi^n = \int_X \omega^n$，故 $\Phi$ 确实映入 $\mathcal{B}_2$，且它是光滑（$C^\infty$）映射。注意 $t \in I$ 意味着方程 $\Phi(\varphi_t) = tF + c_t$ 在 $\mathcal{B}_1$ 中有解（且 $t \mapsto tF + c_t$ 是 $[0,1] \to \mathcal{B}_2$ 的光滑曲线）。

**步骤 1：计算 Fréchet 导数 $D\Phi_{\varphi_t}$**。设 $t_0 \in I$ 对应光滑解 $\varphi_0 := \varphi_{t_0}$，取切向量 $\psi \in T_{\varphi_0}\mathcal{B}_1 = C_0^{k,\alpha}(X,\mathbb{R})$。利用矩阵行列式的 Jacobi 变分公式 $\left.\frac{d}{ds}\right\rvert_{s=0}\ln\det(A + sB) = \operatorname{tr}(A^{-1}B)$，直接在局部坐标中计算：

$$D\Phi_{\varphi_0}(\psi) = \left.\frac{d}{ds}\right\rvert_{s=0}\ln\frac{\det(g_{j\bar{k}} + \varphi_{0,j\bar{k}} + s\psi_{j\bar{k}})}{\det(g_{j\bar{k}})} = g_{\varphi_0}^{j\bar{k}}\psi_{j\bar{k}} = \Delta_{\omega_{\varphi_0}}\psi.$$

极其漂亮——**复 Monge–Ampère 算子在 $\varphi_0$ 处的线性化，恰恰就是新 Kähler 度规 $\omega_{\varphi_0}$ 上的复拉普拉斯算子！**

**步骤 2：核对切空间与同构性**。在 $\varphi_0 \in \mathcal{B}_1$ 与 $h_0 = \Phi(\varphi_0) \in \mathcal{B}_2$ 处，两个切空间分别是：

$$T_{\varphi_0}\mathcal{B}_1 = \left\{\psi \in C^{k,\alpha}(X, \mathbb{R}) : \int_X \psi\,\omega^n = 0\right\},$$

$$T_{h_0}\mathcal{B}_2 = \left\{u \in C^{k-2,\alpha}(X, \mathbb{R}) : \int_X u\,e^{h_0}\,\omega^n = 0\right\} = \left\{u \in C^{k-2,\alpha}(X, \mathbb{R}) : \int_X u\,\omega_{\varphi_0}^n = 0\right\}.$$

验证 $D\Phi_{\varphi_0} = \Delta_{\omega_{\varphi_0}} : T_{\varphi_0}\mathcal{B}_1 \to T_{h_0}\mathcal{B}_2$ 是 Banach 空间之间的有界线性同构：

- **良定性**：对任意 $\psi \in T_{\varphi_0}\mathcal{B}_1$，由 Stokes 定理 $\int_X (\Delta_{\omega_{\varphi_0}}\psi)\,\omega_{\varphi_0}^n = n\int_X i\partial\bar{\partial}\psi\wedge\omega_{\varphi_0}^{n-1} = 0$，故确实映入 $T_{h_0}\mathcal{B}_2$。
- **单射性**：若 $\Delta_{\omega_{\varphi_0}}\psi = 0$，由连通紧流形上的极大值原理（或分部积分 $\int_X\lvert\partial\psi\rvert_{\omega_{\varphi_0}}^2\,\omega_{\varphi_0}^n = 0$），$\psi$ 必为常数；再由归一化条件 $\int_X\psi\,\omega^n = 0$ 逼出 $\psi \equiv 0$。
- **满射性**：算子 $\Delta_{\omega_{\varphi_0}}$ 是 $(X, \omega_{\varphi_0})$ 上的光滑二阶严格椭圆算子，且关于 $L^2(\omega_{\varphi_0}^n)$ 内积形式自伴（$\int_X f(\Delta_{\omega_{\varphi_0}}g)\,\omega_{\varphi_0}^n = \int_X (\Delta_{\omega_{\varphi_0}}f)g\,\omega_{\varphi_0}^n$），其核 $\ker(\Delta_{\omega_{\varphi_0}}) = \mathbb{R}$。根据[第 5 章](05-distributions-sobolev-elliptic-pde.md)的 Fredholm 理论（紧流形椭圆算子指标为零，值域等于核的正交补）以及内部 Schauder 正则性，对任意 $u \in T_{h_0}\mathcal{B}_2$（即 $u \perp_{L^2(\omega_{\varphi_0}^n)} \mathbb{R}$），存在函数 $\tilde{\psi} \in C^{k,\alpha}(X, \mathbb{R})$ 使得 $\Delta_{\omega_{\varphi_0}}\tilde{\psi} = u$。现在只需平移常数：

$$\psi := \tilde{\psi} - \frac{\int_X \tilde{\psi}\,\omega^n}{\int_X \omega^n}.$$

则 $\Delta_{\omega_{\varphi_0}}\psi = \Delta_{\omega_{\varphi_0}}\tilde{\psi} = u$ 保持不变，而 $\int_X \psi\,\omega^n = 0$，故 $\psi \in T_{\varphi_0}\mathcal{B}_1$！

- **有界逆**：由开映射定理，$D\Phi_{\varphi_0}$ 是连续双射，故为 Banach 空间同构。

**步骤 3：应用反函数定理与椭圆拔升（Bootstrapping）**。由 Banach 空间反函数定理，$\Phi$ 在 $\varphi_0$ 的某个开邻域上是到 $h_0 = t_0 F + c_{t_0}$ 的某个开邻域的微分同胚。因 $t \mapsto tF + c_t$ 连续，存在 $\varepsilon \gt 0$，对所有 $t \in [0, 1] \cap (t_0 - \varepsilon, t_0 + \varepsilon)$，方程 $\Phi(\varphi_t) = tF + c_t$ 都存在解 $\varphi_t \in \mathcal{B}_1 \subset C^{k,\alpha}(X, \mathbb{R})$。

最后确认 $\varphi_t \in C^\infty(X, \mathbb{R})$：在任意局部坐标卡上，对 $\ln\det(g_{j\bar{k}} + \varphi_{t,j\bar{k}}) - \ln\det(g_{j\bar{k}}) = tF + c_t$ 沿任一实坐标方向 $\partial_\mu$ 求导，得到 $v_\mu := \partial_\mu\varphi_t \in C^{k-1,\alpha}$ 满足的**线性一致椭圆方程**：

$$g_{\varphi_t}^{j\bar{k}}\frac{\partial^2 v_\mu}{\partial z^j \partial\bar{z}^k} = \partial_\mu(tF) + g^{j\bar{k}}\partial_\mu g_{j\bar{k}} - g_{\varphi_t}^{j\bar{k}}\partial_\mu g_{j\bar{k}}.$$

因为 $\varphi_t \in C^{k,\alpha}$，系数 $g_{\varphi_t}^{j\bar{k}}$ 与右端项全部属于 $C^{k-2,\alpha}$！由线性椭圆方程的 Schauder 估计，$v_\mu \in C^{k,\alpha}$ 对所有 $\mu$ 成立，即 $\varphi_t \in C^{k+1,\alpha}$。重复归纳即得 $\varphi_t \in C^\infty(X, \mathbb{R})$。因此 $I$ 是 $[0, 1]$ 中的相对开集！$\square$

*(注：等价的表述是把常数 $c_t$ 也纳入未知量，考虑算子 $\tilde{\Phi}(\varphi, c) := \ln\frac{\omega_\varphi^n}{\omega^n} - c : \mathcal{B}_1 \times \mathbb{R} \to C^{k-2,\alpha}(X, \mathbb{R})$。其 Fréchet 导数 $D\tilde{\Phi}_{(\varphi_0,c_0)}(\psi, \dot{c}) = \Delta_{\omega_{\varphi_0}}\psi - \dot{c}$ 对任意 $u \in C^{k-2,\alpha}$ 恰好自动选出 $\dot{c} = -\frac{\int_X u\,\omega_{\varphi_0}^n}{\int_X\omega_{\varphi_0}^n}$ 来保证 $u + \dot{c} \perp \mathbb{R}$。两种写法本质完全相同。)*

### 3.3 闭性（Closedness）归结为一致先验估计

设 $\{t_m\} \subset I$ 是一列单调收敛于 $t_\infty \in [0, 1]$ 的参数，对应的光滑解为 $\varphi_m := \varphi_{t_m}$。为了证明 $t_\infty \in I$，假设我们已经掌握了**与 $t$ 无关的一致 $C^{2,\alpha}$ 先验估计**：存在仅依赖 $(X, \omega)$ 与 $F$（及 $\alpha \in (0, 1)$）的常数 $C \gt 0$，使得对所有 $t \in I$，

$$\lVert\varphi_t\rVert_{C^{2,\alpha}(X)} \le C, \qquad C^{-1}\omega \le \omega_{\varphi_t} \le C\omega.$$

那么闭性立刻像多米诺骨牌一样倒下：

**1. Schauder 拔升到一致 $C^{k,\alpha}$ 界**：对前文求导得到的线性椭圆方程 $\Delta_{\omega_{\varphi_t}}(\partial_\mu\varphi_t) = \partial_\mu(tF) + \cdots$，此时系数 $g_{\varphi_t}^{j\bar{k}}$ 已经**一致严格椭圆**（来自 $C^{-1}\omega \le \omega_{\varphi_t} \le C\omega$）且具有**一致 $C^{0,\alpha}$ 范数**（来自 $\lVert\varphi_t\rVert_{C^{2,\alpha}} \le C$）！全局 Schauder 估计立刻给出 $\lVert\partial_\mu\varphi_t\rVert_{C^{2,\alpha}} \le C_1$，即 $\lVert\varphi_t\rVert_{C^{3,\alpha}} \le C_1$。逐阶归纳，对每个 $k \ge 2$ 都有一致界 $\lVert\varphi_t\rVert_{C^{k,\alpha}} \le C_k$（仅依赖 $(X, \omega), F, k, \alpha$）。

**2. Arzelà–Ascoli 抽子列取极限**：对每个 $k$，借助紧嵌入 $C^{k,\alpha}(X) \hookrightarrow C^k(X)$ 并作对角线抽取，得到子列 $\varphi_{m_j}$ 在 $C^\infty$ 意义下（即在每个 $C^k$ 范数下）一致收敛于某个光滑实函数 $\varphi_\infty \in C^\infty(X, \mathbb{R})$。

**3. 逐点取极限验方程**：在方程 $(\omega + i\partial\bar{\partial}\varphi_{m_j})^n = e^{t_{m_j}F + c_{t_{m_j}}}\omega^n$、$\omega_{\varphi_{m_j}} \ge C^{-1}\omega$ 与 $\int_X \varphi_{m_j}\,\omega^n = 0$ 中令 $j \to \infty$，立即得 $\omega_{\varphi_\infty} \ge C^{-1}\omega \gt 0$、$\int_X \varphi_\infty\,\omega^n = 0$ 以及 $\omega_{\varphi_\infty}^n = e^{t_\infty F + c_{t_\infty}}\omega^n$。故 $t_\infty \in I$，$I$ 为闭集！

整个 Calabi 猜想的世纪难题，至此全部浓缩为一个硬核分析目标：**建立与 $t \in I$ 无关的一致先验估计链条 $C^0 \to C^2 \to C^{2,\alpha}$！**

---

## 4. 丘成桐（Yau, 1978）先验估计全链条：$C^0 \to C^2 \to C^{2,\alpha}$

为简化记号，在本节中省去下标 $t$，记 $\tilde{F} := tF + c_t$，令 $\varphi \in C^\infty(X, \mathbb{R})$ 为以下方程的光滑解：

$$(\omega + i\partial\bar{\partial}\varphi)^n = e^{\tilde{F}}\,\omega^n, \qquad \omega_\varphi = \omega + i\partial\bar{\partial}\varphi \gt 0, \qquad \int_X \varphi\,\omega^n = 0.$$

注意到 $\tilde{F}$ 及其各阶导数在 $t \in [0, 1]$ 上全部一致有界：因为 $\lvert c_t\rvert \le \sup_X\lvert F\rvert$，有

$$\sup_X \lvert\tilde{F}\rvert \le 2\sup_X \lvert F\rvert, \qquad \sup_X \lvert\Delta_\omega\tilde{F}\rvert = t\sup_X\lvert\Delta_\omega F\rvert \le \sup_X\lvert\Delta_\omega F\rvert, \qquad \lVert\tilde{F}\rVert_{C^k} \le 2\lVert F\rVert_{C^k}.$$

下文中的常数 $C, C_0, C_1, \dots$ 均**只依赖 $(X, \omega)$ 与 $F$**，绝不依赖 $t$ 或 $\varphi$。

### 4.1 第一关：$C^0$ 估计（Yau 的 Moser 迭代完整推导）

**定理（Yau $C^0$ 估计）**：存在仅依赖 $(X, \omega)$ 与 $\sup_X \lvert F\rvert$ 的常数 $C$，使得 $\lVert\varphi\rVert_{C^0(X)} \le C$。

由于加减常数不改变 $\omega_\varphi$，先作临时平移：

$$\hat{\varphi} := \varphi - \sup_X\varphi \le 0, \qquad \sup_X\hat{\varphi} = 0.$$

再定义一个严格大于等于 $1$ 的正函数：

$$\psi := -\hat{\varphi} + 1 = \sup_X\varphi - \varphi + 1 \ge 1.$$

一旦证得 $\sup_X\psi \le C$，立即得到振幅界 $\operatorname{osc}_X\varphi = \sup_X\psi - \inf_X\psi \le C - 1 \lt C$；而原解的归一化 $\int_X \varphi\,\omega^n = 0$ 蕴含 $\inf_X\varphi \le 0 \le \sup_X\varphi$，故 $\lVert\varphi\rVert_{C^0} \le \operatorname{osc}_X\varphi \le C$！

#### 步骤 1：推导核心 Moser 能量不等式（逐行验算正负号）

注意到 $\omega_\varphi = \omega + i\partial\bar{\partial}\hat{\varphi} = \omega - i\partial\bar{\partial}\psi$，因此：

$$\omega_\varphi^n - \omega^n = (\omega_\varphi - \omega) \wedge T = -i\partial\bar{\partial}\psi \wedge T, \qquad T := \sum_{k=0}^{n-1} \omega^k \wedge \omega_\varphi^{n-1-k}.$$

对任意实数 $p \ge 1$，将两边同乘 $\psi^p \ge 1$ 并在 $X$ 上积分：

$$\int_X \psi^p\bigl(e^{\tilde{F}} - 1\bigr)\,\omega^n = \int_X \psi^p\bigl(\omega_\varphi^n - \omega^n\bigr) = -\int_X \psi^p\,i\partial\bar{\partial}\psi \wedge T.$$

计算外微分 $d\bigl(i\psi^p\bar{\partial}\psi\wedge T\bigr)$：因 $\bar{\partial}(\psi^p\bar{\partial}\psi) = p\psi^{p-1}\bar{\partial}\psi\wedge\bar{\partial}\psi + \psi^p\bar{\partial}^2\psi = 0$ 且 $dT = 0$，只有 $\partial$ 项存活：

$$d\bigl(i\psi^p\bar{\partial}\psi \wedge T\bigr) = p\psi^{p-1}\,i\partial\psi\wedge\bar{\partial}\psi \wedge T + \psi^p\,i\partial\bar{\partial}\psi \wedge T.$$

由 Stokes 定理，左侧积分为零，于是移项得到：

$$-\int_X \psi^p\,i\partial\bar{\partial}\psi \wedge T = +p\int_X \psi^{p-1}\,i\partial\psi\wedge\bar{\partial}\psi \wedge T.$$

**符号自检**：右侧 $p \ge 1$，$\psi^{p-1} \ge 1$，每个 $i\partial\psi\wedge\bar{\partial}\psi\wedge\omega^k\wedge\omega_\varphi^{n-1-k} \ge 0$ 逐点非负！而左侧在 $\omega_\varphi^n \gt \omega^n$（即 $\Delta_\omega\psi \lt 0$，对应 $\psi$ 的高值峰区，权重 $\psi^p$ 更大）处为正，两者符号完全一致！

记 $C_0 := \sup_X\bigl(e^{\tilde{F}} - 1\bigr) \le e^{2\sup\lvert F\rvert}$（注意因 $\int_X e^{\tilde{F}}\omega^n = \int_X\omega^n$，必有 $C_0 \ge 0$）。在右侧扔掉所有 $k = 0, \dots, n-2$ 的非负项，**仅保留 $k = n-1$ 项**（从而彻底摆脱未知度规 $\omega_\varphi$！）：

$$p\int_X \psi^{p-1}\,i\partial\psi\wedge\bar{\partial}\psi \wedge \omega^{n-1} \le C_0 \int_X \psi^p\,\omega^n.$$

利用恒等式 $n\,i\partial\psi\wedge\bar{\partial}\psi\wedge\omega^{n-1} = \lvert\partial\psi\rvert_\omega^2\,\omega^n$（以及与黎曼梯度范数的关系 $\lvert\nabla\psi\rvert_{g_{\mathrm{R}}}^2 = 2\lvert\partial\psi\rvert_\omega^2$），得：

$$p\int_X \psi^{p-1}\,\lvert\partial\psi\rvert_\omega^2\,\omega^n \le n C_0 \int_X \psi^p\,\omega^n \qquad (\forall\,p \ge 1).$$

现在引入幂次函数 $\psi^{(p+1)/2}$。链式法则给出：

$$\partial\bigl(\psi^{(p+1)/2}\bigr) = \frac{p+1}{2}\,\psi^{(p-1)/2}\,\partial\psi \implies \bigl\lvert\partial\bigl(\psi^{(p+1)/2}\bigr)\bigr\rvert_\omega^2 = \frac{(p+1)^2}{4}\,\psi^{p-1}\,\lvert\partial\psi\rvert_\omega^2.$$

代入上一个不等式，立即收获核心的 **Moser 能量不等式**：

$$\int_X \bigl\lvert\partial\bigl(\psi^{(p+1)/2}\bigr)\bigr\rvert_\omega^2\,\omega^n \le \frac{n C_0}{4}\,\frac{(p+1)^2}{p}\int_X \psi^p\,\omega^n \le \frac{n C_0}{2}\,(p+1)\int_X \psi^{p+1}\,\omega^n,$$

其中最后一步同时用了 $p \ge 1 \implies \frac{p+1}{p} \le 2$ 与 $\psi \ge 1 \implies \psi^p \le \psi^{p+1}$。

#### 步骤 2：Green 函数给出一致 $L^1$ 初值与 $L^2$ 启动

记背景总体积 $V := \int_X \omega^n$。在紧致黎曼流形 $(X, g_{\mathrm{R}})$ 上，存在 Laplace–Beltrami 算子 $-\Delta_{g_{\mathrm{R}}}$ 的 Green 函数 $G(x, y)$，满足分布意义下的 $-\Delta_{g_{\mathrm{R}},y} G(x, y) = \delta_x(y) - \frac{1}{V}$。由于 $G$ 在 $X \times X$ 上有下界（对角线附近奇性为正的 $+c\,d(x,y)^{2-2n}$ 当 $n \ge 2$，或 $-\frac{1}{2\pi}\ln d(x,y)$ 当 $n = 1$），加上足够大的常数后可使 $G(x, y) \ge 0$ 处处成立，且一致可积：

$$\sup_{x \in X}\int_X G(x, y)\,\omega^n(y) \le C_G \lt \infty.$$

取 $\hat{\varphi}$ 的极大值点 $x_0$（故 $\hat{\varphi}(x_0) = 0$）。由 Green 表示公式：

$$0 = \hat{\varphi}(x_0) = \frac{1}{V}\int_X \hat{\varphi}(y)\,\omega^n(y) - \int_X G(x_0, y)\,\Delta_{g_{\mathrm{R}}}\hat{\varphi}(y)\,\omega^n(y).$$

因为 $\omega_\varphi = \omega + i\partial\bar{\partial}\hat{\varphi} \gt 0$，我们有 $\Delta_\omega\hat{\varphi} \gt -n$，即 $\Delta_{g_{\mathrm{R}}}\hat{\varphi} = 2\Delta_\omega\hat{\varphi} \gt -2n$。于是 $-\Delta_{g_{\mathrm{R}}}\hat{\varphi} \lt 2n$，利用 $G \ge 0$ 得：

$$\frac{1}{V}\int_X (-\hat{\varphi})\,\omega^n = -\int_X G(x_0, y)\,\Delta_{g_{\mathrm{R}}}\hat{\varphi}(y)\,\omega^n(y) \le 2n\int_X G(x_0, y)\,\omega^n(y) \le 2n C_G.$$

从而得到一致 **$L^1$ 界**：

$$\lVert\psi\rVert_{L^1} = \int_X (-\hat{\varphi} + 1)\,\omega^n \le (2n C_G + 1)V =: M_1.$$

现在借助 $p = 1$ 时的能量不等式 $\int_X \lvert\partial\psi\rvert_\omega^2\,\omega^n \le n C_0 \int_X \psi\,\omega^n \le n C_0 M_1$ 和紧流形上的 **Poincaré 不等式**（记均值 $\bar{\psi} := \frac{1}{V}\int_X \psi\,\omega^n \le \frac{M_1}{V}$），一行跨入一致 **$L^2$ 界**：

$$\lVert\psi\rVert_{L^2}^2 = \int_X (\psi - \bar{\psi})^2\,\omega^n + V\bar{\psi}^2 \le C_P\int_X \lvert\nabla\psi\rvert_{g_{\mathrm{R}}}^2\,\omega^n + \frac{\lVert\psi\rVert_{L^1}^2}{V} \le 2 C_P n C_0 M_1 + \frac{M_1^2}{V} =: M_2^2.$$

#### 步骤 3：Sobolev 嵌入与几何级数迭代锁死 $L^\infty$

$X$ 的实维数是 $m = 2n$。根据[第 5 章](05-distributions-sobolev-elliptic-pde.md)的 Sobolev 嵌入定理，对 $n \ge 2$ 有临界嵌入 $W^{1,2}(X) \hookrightarrow L^{2\beta}(X)$，其中：

$$\beta := \frac{m}{m - 2} = \frac{2n}{2n - 2} = \frac{n}{n - 1} \gt 1.$$

（若 $n = 1$，实维数为 $2$，$W^{1,2} \hookrightarrow L^q$ 对任意 $q \lt \infty$ 成立，直接任取 $\beta = 2$ 即可。）即存在仅依赖 $(X, \omega)$ 的 Sobolev 常数 $C_S$，使对所有 $u \in W^{1,2}(X)$：

$$\lVert u\rVert_{L^{2\beta}}^2 \le C_S\bigl(\lVert\nabla u\rVert_{L^2}^2 + \lVert u\rVert_{L^2}^2\bigr).$$

代入 $u = \psi^{(p+1)/2}$ 并联合步骤 1 的能量不等式（回忆 $\lvert\nabla u\rvert_{g_{\mathrm{R}}}^2 = 2\lvert\partial u\rvert_\omega^2$）：

$$\left(\int_X \psi^{(p+1)\beta}\,\omega^n\right)^{1/\beta} \le C_S\bigl(n C_0(p+1) + 1\bigr)\int_X \psi^{p+1}\,\omega^n \le C_2(p+1)\int_X \psi^{p+1}\,\omega^n,$$

其中 $C_2 := C_S(n C_0 + 1)$（因为 $p+1 \ge 2 \gt 1$）。两侧同时取 $(p+1)$ 次方根，得到 **Moser 递推不等式**：

$$\lVert\psi\rVert_{L^{(p+1)\beta}} \le \bigl(C_2(p+1)\bigr)^{\frac{1}{p+1}}\,\lVert\psi\rVert_{L^{p+1}} \qquad (\forall\,p \ge 1).$$

取几何级数指标 $q_k := 2\beta^k$（$k = 0, 1, 2, \dots$），则 $q_0 = 2$ 且 $p_k := q_k - 1 \ge 1$。反复递推 $N$ 次：

$$\lVert\psi\rVert_{L^{q_N}} \le \left(\prod_{k=0}^{N-1}\bigl(2 C_2 \beta^k\bigr)^{\frac{1}{2\beta^k}}\right)\lVert\psi\rVert_{L^2} = \exp\!\left(\frac{1}{2}\sum_{k=0}^{N-1}\frac{\ln(2C_2) + k\ln\beta}{\beta^k}\right)\lVert\psi\rVert_{L^2}.$$

由于 $\beta \gt 1$，两个正项级数 $\sum_{k=0}^\infty \beta^{-k} = \frac{\beta}{\beta - 1}$ 与 $\sum_{k=0}^\infty k\beta^{-k} = \frac{\beta}{(\beta - 1)^2}$ 均绝对收敛！在有限测度空间 $(X, \omega^n)$ 上令 $N \to \infty$，因 $\lim_{q\to\infty}\lVert\psi\rVert_{L^q} = \lVert\psi\rVert_{L^\infty}$，立刻锁死：

$$\sup_X\psi \le \exp\!\left(\frac{\beta\ln(2C_2)}{2(\beta - 1)} + \frac{\beta\ln\beta}{2(\beta - 1)^2}\right) M_2 =: C.$$

于是 $\lVert\varphi\rVert_{C^0} \le \operatorname{osc}_X\varphi \le C$ 证毕！$\square$

> **现代简化：Kołodziej 的多重位势 $C^0$ 定理（1998）**
> 丘成桐的 Moser 迭代需要 $e^F \in L^\infty$（实则可略微推广至 $L^p$，$p \gt n$）。1998 年，S. Kołodziej 利用 Bedford–Taylor 的**复 Monge–Ampère 容量**理论（衡量集合上所有满足 $-1 \le u \le 0$ 的 $\omega$-多重次调和函数所能达到的最大 Monge–Ampère 质量 $\operatorname{Cap}_\omega(E) := \sup\int_E (\omega+i\partial\bar{\partial}u)^n$），给出了一个极简而更强的 $C^0$ 估计：只要右端密度 $e^F \in L^p(X, \omega^n)$（任意 $p \gt 1$！），解就满足一致的 $\lVert\varphi\rVert_{C^0} \le C(\lVert e^F\rVert_{L^p})$。这一工具后来成为研究退化 Kähler–Einstein 度规、奇异代数簇上的 Calabi–Yau 度规以及 Kähler–Ricci 流奇点分析的基石。

### 4.2 第二关：$C^2$（Laplacian）估计（Yau 1978 极大值原理计算）

有了 $\lVert\varphi\rVert_{C^0} \le C$，接下来是整篇证明中最具传奇色彩的逐点微积分——同时锁住 $\omega_\varphi$ 的上下界：

**定理（Yau–Aubin 二阶估计）**：存在仅依赖 $(X, \omega)$、$\inf_X \tilde{F}$、$\sup_X \tilde{F}$、$\inf_X \Delta_\omega\tilde{F}$ 以及 $\lVert\varphi\rVert_{C^0}$ 的常数 $C \gt 0$，使得：

$$C^{-1}\omega \le \omega_\varphi \le C\omega.$$

#### 步骤 1：等价于上界 $n + \Delta_\omega\varphi \le C$

在任意点 $p \in X$ 选取关于 $\omega$ 的**同步对角化全纯法坐标**：

$$g_{i\bar{j}}(p) = \delta_{ij}, \qquad \partial_k g_{i\bar{j}}(p) = \partial_{\bar{l}} g_{i\bar{j}}(p) = 0, \qquad \varphi_{i\bar{j}}(p) = \varphi_{i\bar{i}}\delta_{ij}.$$

记 $\lambda_i := 1 + \varphi_{i\bar{i}} \gt 0$ 为 $\omega_\varphi$ 相对于 $\omega$ 的特征值。则方程在 $p$ 点写作：

$$\prod_{i=1}^n \lambda_i = e^{\tilde{F}(p)}, \qquad u(p) := n + \Delta_\omega\varphi(p) = \sum_{i=1}^n \lambda_i.$$

一方面，由算术–几何均值不等式（AM–GM），$u$ 有自动的严格正下界：

$$u = \sum_{i=1}^n \lambda_i \ge n\left(\prod_{i=1}^n \lambda_i\right)^{1/n} = n\,e^{\tilde{F}/n} \ge n\,e^{\inf\tilde{F}/n} =: c_0 \gt 0.$$

另一方面，若证得上界 $u \le C$，则每个 $\lambda_i \le u \le C$（给出 $\omega_\varphi \le C\omega$），并且立刻反解出每个特征值的正下界：

$$\lambda_k = \frac{e^{\tilde{F}}}{\prod_{j\ne k}\lambda_j} \ge \frac{e^{\inf\tilde{F}}}{C^{n-1}} \gt 0,$$

从而同时得到 $\omega_\varphi \ge C'^{-1}\omega$！

#### 步骤 2：核心点态微分不等式（四阶消去与三阶 Cauchy–Schwarz 奇迹）

在 $p$ 点的同步对角化法坐标中，背景 Kähler 度规的 Riemann 曲率张量满足：

$$R_{i\bar{j}k\bar{l}}(p) = -\partial_k\partial_{\bar{l}} g_{i\bar{j}}(p), \qquad R_{i\bar{j}k\bar{l}} = R_{k\bar{l}i\bar{j}} = R_{i\bar{l}k\bar{j}},$$

Ricci 张量为 $R_{i\bar{j}} = \sum_{k=1}^n R_{i\bar{j}k\bar{k}}$，标量曲率为 $R_\omega = \sum_{i,k=1}^n R_{i\bar{i}k\bar{k}}$。设 $-B$（$B \ge 0$）是背景度规 $\omega$ 的**全纯双截曲率**（holomorphic bisectional curvature）下界，即对一切单位向量 $v, w$ 有 $R_{i\bar{j}k\bar{l}}v^i\bar{v}^j w^k\bar{w}^l \ge -B$；特别地在法坐标基向量上：

$$R_{i\bar{i}k\bar{k}} \ge -B \qquad (\forall\,1 \le i, k \le n).$$

**(a) 直接计算 $\Delta_{\omega_\varphi}(n + \Delta_\omega\varphi)$**：由 $g^{k\bar{l}}g_{l\bar{m}} = \delta^k_m$ 与 $dg(p) = 0$，求两次偏导得 $\partial_i\partial_{\bar{i}}g^{k\bar{l}}(p) = -\partial_i\partial_{\bar{i}}g_{l\bar{k}}(p) = R_{l\bar{k}i\bar{i}}$。因此：

$$\Delta_{\omega_\varphi}(n + \Delta_\omega\varphi) = \sum_{i=1}^n \frac{1}{\lambda_i}\partial_i\partial_{\bar{i}}\bigl(g^{k\bar{l}}\varphi_{k\bar{l}}\bigr) = \sum_{i,k=1}^n \frac{\varphi_{k\bar{k}i\bar{i}}}{\lambda_i} + \sum_{i,k=1}^n \frac{R_{k\bar{k}i\bar{i}}}{\lambda_i}\,\varphi_{k\bar{k}},$$

其中最后一项利用了 $\varphi_{k\bar{l}}(p) = \varphi_{k\bar{k}}\delta_{kl}$。

**(b) 用 Monge–Ampère 方程精确消去四阶导数 $\varphi_{k\bar{k}i\bar{i}}$**：将方程写成 $\ln\det(g_{i\bar{j}} + \varphi_{i\bar{j}}) - \ln\det(g_{i\bar{j}}) = \tilde{F}$，先关于 $z^k$ 求导一次：

$$g_\varphi^{i\bar{j}}\bigl(\partial_k g_{i\bar{j}} + \varphi_{i\bar{j}k}\bigr) - g^{i\bar{j}}\partial_k g_{i\bar{j}} = \tilde{F}_k.$$

再关于 $\bar{z}^k$ 求导并在 $p$ 点取值（使用 $dg(p) = 0$、$\partial_k\partial_{\bar{k}}g_{i\bar{j}} = -R_{i\bar{j}k\bar{k}}$ 以及 $\partial_{\bar{k}}g_\varphi^{i\bar{j}} = -g_\varphi^{i\bar{q}}g_\varphi^{p\bar{j}}\varphi_{p\bar{q}\bar{k}} = -\frac{\varphi_{j\bar{i}\bar{k}}}{\lambda_i\lambda_j}$）：

$$\sum_{i=1}^n \frac{\varphi_{i\bar{i}k\bar{k}} - R_{i\bar{i}k\bar{k}}}{\lambda_i} - \sum_{i,j=1}^n \frac{\lvert\varphi_{i\bar{j}k}\rvert^2}{\lambda_i\lambda_j} + \sum_{i=1}^n R_{i\bar{i}k\bar{k}} = \tilde{F}_{k\bar{k}}.$$

注意我们用了 $\overline{\varphi_{j\bar{i}\bar{k}}} = \varphi_{i\bar{j}k}$。对 $k = 1, \dots, n$ 求和，并利用偏导数可换 $\varphi_{i\bar{i}k\bar{k}} = \varphi_{k\bar{k}i\bar{i}}$，四阶项瞬间被 $\Delta_\omega\tilde{F}$ 替换：

$$\sum_{i,k=1}^n \frac{\varphi_{k\bar{k}i\bar{i}}}{\lambda_i} = \Delta_\omega\tilde{F} - R_\omega + \sum_{i,j,k=1}^n \frac{\lvert\varphi_{i\bar{j}k}\rvert^2}{\lambda_i\lambda_j} + \sum_{i,k=1}^n \frac{R_{i\bar{i}k\bar{k}}}{\lambda_i}.$$

**(c) 合并曲率项**：将 (b) 代入 (a)，利用 $1 + \varphi_{k\bar{k}} = \lambda_k$ 与对称性 $R_{k\bar{k}i\bar{i}} = R_{i\bar{i}k\bar{k}}$，得到极为整洁的 **Yau 基本恒等式**：

$$\Delta_{\omega_\varphi}(n + \Delta_\omega\varphi) = \Delta_\omega\tilde{F} - R_\omega + \sum_{i,j,k=1}^n \frac{\lvert\varphi_{i\bar{j}k}\rvert^2}{\lambda_i\lambda_j} + \sum_{i,k=1}^n R_{i\bar{i}k\bar{k}}\,\frac{\lambda_k}{\lambda_i}.$$

*(自检：取平凡解 $\varphi \equiv 0$ 时 $\lambda_i = 1$、$\tilde{F} = 0$，右端为 $-R_\omega + \sum_{i,k} R_{i\bar{i}k\bar{k}} = 0$，与左端精确吻合！)*

由全纯双截曲率下界 $R_{i\bar{i}k\bar{k}} \ge -B$ 与 $\frac{\lambda_k}{\lambda_i} \gt 0$，曲率项立即被控制：

$$\sum_{i,k=1}^n R_{i\bar{i}k\bar{k}}\,\frac{\lambda_k}{\lambda_i} \ge -B\left(\sum_{k=1}^n \lambda_k\right)\left(\sum_{i=1}^n \frac{1}{\lambda_i}\right) = -B\,u\sum_{i=1}^n \frac{1}{\lambda_i}.$$

**(d) 取对数并施展 Cauchy–Schwarz 神来之笔**：记 $u = n + \Delta_\omega\varphi \gt 0$，则：

$$\Delta_{\omega_\varphi}(\ln u) = \frac{\Delta_{\omega_\varphi} u}{u} - \frac{\lvert\partial u\rvert_{\omega_\varphi}^2}{u^2}.$$

在法坐标下 $\partial_i u(p) = \sum_{k=1}^n \varphi_{k\bar{k}i} = \sum_{k=1}^n \varphi_{i\bar{k}k}$（因偏导数可换），故：

$$\lvert\partial u\rvert_{\omega_\varphi}^2 = \sum_{i=1}^n \frac{1}{\lambda_i}\left\lvert\sum_{k=1}^n \varphi_{i\bar{k}k}\right\rvert^2.$$

对内层和施用 **Cauchy–Schwarz 不等式**：

$$\left\lvert\sum_{k=1}^n \varphi_{i\bar{k}k}\right\rvert^2 = \left\lvert\sum_{k=1}^n \sqrt{\lambda_k}\cdot\frac{\varphi_{i\bar{k}k}}{\sqrt{\lambda_k}}\right\rvert^2 \le \left(\sum_{k=1}^n \lambda_k\right)\left(\sum_{k=1}^n \frac{\lvert\varphi_{i\bar{k}k}\rvert^2}{\lambda_k}\right) = u\sum_{k=1}^n \frac{\lvert\varphi_{i\bar{k}k}\rvert^2}{\lambda_k}.$$

两边同除以 $u^2\lambda_i$ 并对 $i$ 求和：

$$\frac{\lvert\partial u\rvert_{\omega_\varphi}^2}{u^2} \le \frac{1}{u}\sum_{i,k=1}^n \frac{\lvert\varphi_{i\bar{k}k}\rvert^2}{\lambda_i\lambda_k} \le \frac{1}{u}\sum_{i,j,k=1}^n \frac{\lvert\varphi_{i\bar{j}k}\rvert^2}{\lambda_i\lambda_j}!$$

**整个负的三阶梯度项被基本恒等式中 $j = k$ 的那一部分正三阶项分毫不差地完全吞没！** 其余非负项直接扔掉，我们得到 Yau（1978）最核心的点态微分不等式（记 $C_2 := B \ge 0$，以及 $C_1 := \sup_X \lvert R_\omega\rvert$）：

$$\Delta_{\omega_\varphi}\ln(n + \Delta_\omega\varphi) \ge \frac{\Delta_\omega\tilde{F} - C_1}{n + \Delta_\omega\varphi} - C_2\sum_{i=1}^n \frac{1}{1 + \varphi_{i\bar{i}}}.$$

*(注：若需要显式写为原函数 $F$ 而非 $\tilde{F} = tF + c_t$，因 $t \in [0, 1]$ 且 $\Delta_\omega c_t = 0$，只需记 $\tilde{C}_1 := \sup_X\lvert\Delta_\omega F\rvert + \sup_X\lvert R_\omega\rvert$，同样有 $\Delta_\omega\tilde{F} - R_\omega \ge -\tilde{C}_1$。)*

#### 步骤 3：Yau 辅助函数与极大值原理一行锁死

为了抵消讨厌的负项 $-C_2\sum_{i=1}^n\frac{1}{\lambda_i}$，丘成桐构造了名垂青史的辅助函数：

$$H := \ln(n + \Delta_\omega\varphi) - A\varphi, \qquad A := C_2 + 1.$$

回忆迹恒等式 $\Delta_{\omega_\varphi}(-A\varphi) = -A\bigl(n - \sum_{i=1}^n \frac{1}{\lambda_i}\bigr) = A\sum_{i=1}^n \frac{1}{\lambda_i} - An$。将它与步骤 2 的核心不等式相加：

$$\Delta_{\omega_\varphi} H \ge \frac{\Delta_\omega\tilde{F} - C_1}{u} + (A - C_2)\sum_{i=1}^n \frac{1}{\lambda_i} - An = \frac{\Delta_\omega\tilde{F} - C_1}{u} + \sum_{i=1}^n \frac{1}{\lambda_i} - An.$$

由于 $X$ 紧致，$H$ 必在某点 $x_0 \in X$ 达到全局极大值，此时二阶导数半负定，故 $\Delta_{\omega_\varphi} H(x_0) \le 0$。结合前述下界 $u(x_0) \ge c_0 \gt 0$，立得 $x_0$ 处的一条惊人上界：

$$\sum_{i=1}^n \frac{1}{\lambda_i(x_0)} \le An + \frac{\tilde{C}_1}{u(x_0)} \le An + \frac{\tilde{C}_1}{c_0} =: M.$$

接下来祭出 **AM–GM 代数桥梁**（完整证明留作本章自检题 4）：对任意满足 $\prod_{i=1}^n \lambda_i = e^{\tilde{F}}$ 的正实数 $\lambda_1, \dots, \lambda_n$（$n \ge 2$），恒有

$$\sum_{i=1}^n \frac{1}{\lambda_i} \ge \left(\frac{\sum_{i=1}^n \lambda_i}{e^{\tilde{F}}}\right)^{\frac{1}{n-1}} = \left(\frac{u}{e^{\tilde{F}}}\right)^{\frac{1}{n-1}}.$$

（当 $n = 1$ 时直接有 $u = \lambda_1 = e^{\tilde{F}} \le e^{\sup\tilde{F}}$。）在极大值点 $x_0$ 处代入 $\sum_{i=1}^n \frac{1}{\lambda_i(x_0)} \le M$，立即把 $u(x_0)$ 锁死：

$$u(x_0) \le e^{\tilde{F}(x_0)}\,M^{n-1} \le e^{\sup\tilde{F}}\,M^{n-1} =: C_3.$$

最后，利用极大值性质 $H(x) \le H(x_0)$（对一切 $x \in X$）：

$$\ln u(x) - A\varphi(x) \le \ln u(x_0) - A\varphi(x_0) \implies u(x) \le u(x_0)\,e^{A(\varphi(x) - \varphi(x_0))} \le C_3\,e^{A(\varphi(x) - \inf_X\varphi)} \le C_3\,e^{A\operatorname{osc}_X\varphi}!$$

*(请品鉴这个不等式的美妙结构：**即便完全不知道 $C^0$ 估计，二阶估计本身仍然以 $e^{A\operatorname{osc}_X\varphi}$ 的形式精确依赖振荡！** 现在代入 4.1 节已经证明的 $\operatorname{osc}_X\varphi \le C$，立即得出 $n + \Delta_\omega\varphi \le C_4$，从而 $C^{-1}\omega \le \omega_\varphi \le C\omega$！)*

### 4.3 第三关：$C^{2,\alpha}$ 与高阶正则性（Evans–Krylov 与 Calabi–Yau $C^3$）

有了 $C^{-1}\omega \le \omega_\varphi \le C\omega$，复 Monge–Ampère 算子

$$G\bigl(D^2\varphi, x\bigr) := \ln\det\bigl(g_{j\bar{k}}(x) + \varphi_{j\bar{k}}\bigr) - \ln\det\bigl(g_{j\bar{k}}(x)\bigr)$$

就已经成为**一致椭圆**算子！接下来的 $C^{2,\alpha}$ 估计有两条历史与现代交相辉映的路线：

#### 路线一（现代标准）：Evans–Krylov 定理（1982）

在[第 10 章](10-real-monge-ampere-optimal-transport.md)中，我们看到实 Monge–Ampère 方程能够跨过 $C^2 \to C^{2,\alpha}$ 的关键在于算子 $M \mapsto \ln\det M$ 在正定对称矩阵锥上的凹性。在复情形下，这一神级结构**分毫不差地保留了下来**：

设 $\mathcal{H}_n^+$ 为所有 $n \times n$ 正定 Hermitian 矩阵构成的开凸锥。对任意 $M \in \mathcal{H}_n^+$ 与任意 Hermitian 矩阵 $H$，沿射线 $s \mapsto M + sH$ 计算二阶导数：

$$\left.\frac{d^2}{ds^2}\right\rvert_{s=0}\ln\det(M + sH) = -\operatorname{tr}\bigl(M^{-1} H M^{-1} H\bigr) = -\operatorname{tr}\Bigl(\bigl(M^{-1/2} H M^{-1/2}\bigr)^2\Bigr) \le 0.$$

（因为 $M^{-1/2} H M^{-1/2}$ 仍是 Hermitian 矩阵，其特征值全为实数，平方和必非负！）这证明了 $M \mapsto \ln\det M$ 是 $\mathcal{H}_n^+$ 上的**凹函数**。

于是在每个覆盖 $X$ 的局部全纯坐标球上，复 Monge–Ampère 方程满足 **Evans–Krylov 定理**（1982）的全部假设：一致椭圆 + 关于复 Hessian 凹 + 光滑右端项 $\tilde{F}$。直接应用 Evans–Krylov 内估计，立得某个 $\alpha \in (0, 1)$ 与一致常数 $C$ 使：

$$\lVert\varphi\rVert_{C^{2,\alpha}(X)} \le C.$$

#### 路线二（历史原证）：Calabi–Yau 三阶导数（$C^3$）估计

1978 年丘成桐完成证明时，Evans–Krylov 定理还要再等四年才会问世！丘成桐是怎样硬啃下 $C^{2,\alpha}$ 这一关的？他借用了 Calabi 在实 Monge–Ampère 方程上首创的**三阶导数张量**技术！

令 $\nabla$ 为背景 Kähler 度规 $\omega$ 的 Levi-Civita 联络。定义全局非负标量函数 $S$，它是两个联络之差张量 $T^j_{ik} := \Gamma_{\varphi,ik}^j - \Gamma_{ik}^j = g_\varphi^{j\bar{t}}\nabla_i g_{\varphi,k\bar{t}}$（因 $\nabla g = 0$，即 $\nabla_i g_{\varphi,k\bar{t}} = \nabla_i\varphi_{k\bar{t}}$）关于新度规 $\omega_\varphi$ 的模长平方：

$$S := \lvert\nabla g_\varphi\rvert_{\omega_\varphi}^2 = g_\varphi^{i\bar{r}} g_\varphi^{j\bar{s}} g_\varphi^{k\bar{t}}\,\bigl(\nabla_i\varphi_{j\bar{t}}\bigr)\bigl(\nabla_{\bar{r}}\varphi_{k\bar{s}}\bigr) \ge 0.$$

（在局部令 $g_\varphi$ 对角化时，$S = \sum_{i,j,k}\lvert\nabla_i\varphi_{j\bar{k}}\rvert^2 \ge 0$，确为所有三阶导数平方和。）经过一段极其壮观的 Bochner–Calabi 曲率换序计算，丘成桐证明了 $S$ 满足如下形式的椭圆微分不等式（常数 $C_5, C_6$ 依赖已获得的 $C^2$ 界与 $\lVert\tilde{F}\rVert_{C^3}$）：

$$\Delta_{\omega_\varphi} S \ge -C_5 S - C_6.$$

同时，从 4.2 节的基本恒等式中留下的那部分正三阶项，配合 $C^{-1}\omega \le \omega_\varphi \le C\omega$，给出：

$$\Delta_{\omega_\varphi}\bigl(\Delta_\omega\varphi\bigr) \ge c_3 S - C_7 \qquad (c_3 \gt 0)!$$

于是再构造一个线性组合辅助函数 $\widetilde{H} := S + K\Delta_\omega\varphi$（取足够大的常数 $K \gt C_5 / c_3$），则：

$$\Delta_{\omega_\varphi}\widetilde{H} \ge (K c_3 - C_5)S - (C_6 + K C_7).$$

在 $\widetilde{H}$ 的极大值点 $y_0$ 处由 $\Delta_{\omega_\varphi}\widetilde{H}(y_0) \le 0$ 立刻解出 $S(y_0) \le \frac{C_6 + K C_7}{K c_3 - C_5}$，再结合已有的 $\lvert\Delta_\omega\varphi\rvert \le C$，全流形锁死 $\sup_X S \le C_8$！

因为 $C^{-1}\omega \le \omega_\varphi \le C\omega$，控制 $S = \lvert\nabla\partial\bar{\partial}\varphi\rvert_{\omega_\varphi}^2$ 就控制了 $\varphi$ 的全部三阶混合导数 $\lvert\nabla\partial\bar{\partial}\varphi\rvert_\omega \le C_9$，从而给出 $g_{\varphi,j\bar{k}} = g_{j\bar{k}} + \varphi_{j\bar{k}}$ 的一致 Lipschitz 界（$C^{0,1}$ 界），自然蕴含任意 $\alpha \in (0,1)$ 的一致 $C^{0,\alpha}$ 界！然后**直接代入线性椭圆方程** $\Delta_{\omega_\varphi}(\partial_\mu\varphi) = \partial_\mu\tilde{F} + \cdots$ 的 Schauder 估计，便一步跳过 $C^{2,\alpha}$ 并拔升至 $\lVert\varphi\rVert_{C^{3,\alpha}} \le C$ 乃至 $C^\infty$！

至此，第 3.3 节所需的全部一致先验估计严格闭合——**Calabi 猜想宣告完整证明！**

*(注：在 2005–2012 年 Błocki 等人的后续工作中，也发现了不依赖完整 $C^3$ 张量的直接 $C^{2,\alpha}$ 证明以及更简洁的 $C^2$ 估计；而在实际几何应用中，只需知道 $C^0 \to C^2 \to C^{2,\alpha}$ 这条三段式引擎即可应对几乎所有 Kähler–Monge–Ampère 变体。)*

---

## 5. Kähler–Einstein 度规三分律全景（$c_1 = 0, \lt 0, \gt 0$）

Calabi 猜想允许我们指定任意代表 $2\pi c_1(X)$ 的 Ricci 形式。一个更加雄心勃勃的几何问题是寻找 **Kähler–Einstein（KE）度规**，即满足

$$\operatorname{Ric}(\omega) = \lambda\,\omega \qquad (\lambda \in \{-1, 0, +1\})$$

的“最均匀、最典范”的 Kähler 度规。由于 $[\operatorname{Ric}(\omega)] = 2\pi c_1(X)$，上式立刻给出一个**拓扑必要条件**：第一 Chern 类 $c_1(X)$ 必须是**定号**或**为零**的（即 $c_1(X) \lt 0$、$c_1(X) = 0$ 或 $c_1(X) \gt 0$，其中正/负号指该上同调类中包含正定/负定实闭 $(1,1)$-形式）。这一符号三分，将复 Monge–Ampère 方程的世界截然划分为三种命运迥异的几何宇宙！

### 5.1 三类方程与 $C^0$ 命运一览表

在每一类情形中，选取合适符号的背景度规 $\omega \in \operatorname{sgn}(\lambda)\cdot 2\pi c_1(X)$（或 $c_1 = 0$ 时任意 Kähler 类 $[\omega]$），由 $\partial\bar{\partial}$-引理写 $\operatorname{Ric}(\omega) - \lambda\omega = -i\partial\bar{\partial}F$，代入 $\omega_\varphi = \omega + i\partial\bar{\partial}\varphi$ 即得 $\operatorname{Ric}(\omega_\varphi) = \lambda\omega_\varphi$ 的等价 PDE（对 $\lambda \ne 0$ 可平移 $\varphi$ 吸掉常数 $c$）：

| 类型 | 几何代表 | 复 Monge–Ampère 方程 | $C^0$ 估计与存在性结论 |
| --- | --- | --- | --- |
| **$c_1(X) \lt 0$**（$\lambda = -1$） | 一般型流形（$K_X$ 丰沛），如高亏格曲线 $g \ge 2$、高次超曲面 $\mathbb{CP}^n[d]$（$d \ge n+2$） | $(\omega + i\partial\bar{\partial}\varphi)^n = e^{+\varphi + F}\omega^n$ | **最容易！** 极大值原理一行给出 $-\sup F \le \varphi \le -\inf F$；**Aubin–Yau 定理（1976/1978）**：存在唯一 KE 度规 |
| **$c_1(X) = 0$**（$\lambda = 0$） | Calabi–Yau 流形（$K_X$ 平凡），如椭圆曲线、K3 曲面、五次三维流形 $\mathbb{CP}^4[5]$ | $(\omega + i\partial\bar{\partial}\varphi)^n = e^F\omega^n$（$\int_X e^F\omega^n = \int_X\omega^n$） | **中等难度！** 极大值原理失效，需 Yau Moser 迭代（或 Kołodziej 容量）；**Yau 定理（1978）**：每个 Kähler 类中存在唯一 Ricci 平坦度规 |
| **$c_1(X) \gt 0$**（$\lambda = +1$） | Fano 流形（$-K_X$ 丰沛），如 $\mathbb{CP}^n$、del Pezzo 曲面 $\mathrm{Bl}_k\mathbb{CP}^2$ | $(\omega + i\partial\bar{\partial}\varphi)^n = e^{-\varphi + F}\omega^n$ | **极其困难！** 负号 $-\varphi$ 彻底破坏极大值原理与唯一性，存在真正阻碍；**CDS（2015）/ Tian（2015）**：存在 KE 度规 $\iff$ **K-多稳定性** |

### 5.2 $c_1(X) = 0$：Calabi–Yau 流形与 Ricci 平坦度规

取 $\rho' = 0$，Yau 定理直接确保在每个 Kähler 类 $[\omega]$ 中存在唯一的 Ricci 平坦 Kähler 度规。结合[代数几何第 11 章](../../algebraic-geometry/docs/11-calabi-yau-manifolds-mirror-symmetry.md)，这正是将拓扑条件 $c_1(X) = 0$ 转化为黎曼和乐群 $\operatorname{Hol}(g) \subseteq \mathrm{SU}(n)$ 与协变常旋量 $\nabla\eta = 0$ 的唯一桥梁，从而为[超弦紧化](../../string-twistor/docs/09-calabi-yau-compactification-ads-cft.md)（如五次三维流形 $\mathbb{CP}^4[5]$ 上隐藏 6 个紧致维度）提供了严格的存在性基石。

### 5.3 $c_1(X) \lt 0$：Aubin–Yau 定理（为何比 $c_1 = 0$ 更容易？）

当 $c_1(X) \lt 0$ 时，典范丛 $K_X$ 丰沛，故 $-2\pi c_1(X) = 2\pi c_1(K_X)$ 是一个正定 Kähler 类。取背景度规 $\omega \in -2\pi c_1(X)$，则 $\operatorname{Ric}(\omega) + \omega = -i\partial\bar{\partial}F$（**无需对 $F$ 做体积归一化！**）。寻觅 $\operatorname{Ric}(\omega_\varphi) = -\omega_\varphi$ 等价于：

$$-\omega - i\partial\bar{\partial}\varphi = -\omega - i\partial\bar{\partial}F - i\partial\bar{\partial}\ln\frac{\omega_\varphi^n}{\omega^n} \iff \ln\frac{\omega_\varphi^n}{\omega^n} = \varphi + F + c.$$

把 $\varphi$ 平移成 $\varphi - c$ 即可吸收常数 $c$，得到 **Aubin–Yau 方程**：

$$(\omega + i\partial\bar{\partial}\varphi)^n = e^{\varphi + F}\,\omega^n, \qquad \omega + i\partial\bar{\partial}\varphi \gt 0.$$

右边多出的正号 **$\boldsymbol{+\varphi}$** 是上天的恩赐，让它在连续性方法的所有环节都比 Calabi 猜想**容易整整一个量级**：

- **$C^0$ 估计与唯一性瞬间秒杀**（无需 Moser 迭代！见自检题 3）：在极大值点 $i\partial\bar{\partial}\varphi \le 0$ 故 $e^{\varphi+F} \le 1 \implies \varphi \le -\inf F$；在极小值点 $e^{\varphi+F} \ge 1 \implies \varphi \ge -\sup F$！
- **开性甚至不需要零均值子空间或常数 $c_t$**：算子 $\Psi(\varphi) := \ln\frac{\omega_\varphi^n}{\omega^n} - \varphi$ 的 Fréchet 导数是 $\Delta_{\omega_\varphi}\psi - \psi$，它在整个 $C^{k,\alpha}(X, \mathbb{R})$ 上**直接无核且可逆**（若 $\Delta_{\omega_\varphi}\psi = \psi$，极大值点处 $0 \ge \Delta_{\omega_\varphi}\psi = \psi \implies \psi \le 0$，极小值点处 $\psi \ge 0$，故 $\psi \equiv 0$）！
- **$C^2$ 与 $C^{2,\alpha}$ 估计照搬 Yau 定理**：因为已有 $\lVert\varphi\rVert_{C^0} \le \sup\lvert F\rvert$，只需将 4.2 节中 $\tilde{F}$ 换成 $\varphi + F$；此时 $\Delta_\omega(\varphi + F) = \Delta_\omega\varphi + \Delta_\omega F$ 多出的 $\Delta_\omega\varphi$ 被分母 $n + \Delta_\omega\varphi$ 除掉后化为 $\frac{\Delta_\omega\varphi}{n+\Delta_\omega\varphi} = 1 - \frac{n}{n+\Delta_\omega\varphi}$，对下界无害反而有利！

由此 T. Aubin（1976）与丘成桐（1978）独立证明：每个 $c_1(X) \lt 0$ 的紧 Kähler 流形都携带着**唯一**的满足 $\operatorname{Ric}(\omega) = -\omega$ 的 Kähler–Einstein 度规。

### 5.4 $c_1(X) \gt 0$：Fano 流形、经典障碍与 Yau–Tian–Donaldson 猜想

当 $c_1(X) \gt 0$ 时（称为 **Fano 流形**），取 $\omega \in 2\pi c_1(X)$，方程变为：

$$(\omega + i\partial\bar{\partial}\varphi)^n = e^{-\varphi + F}\,\omega^n, \qquad \omega + i\partial\bar{\partial}\varphi \gt 0.$$

仅仅翻转了一个符号变成 **$\boldsymbol{-\varphi}$**，整个分析大厦就轰然倒塌：在极大值点 $e^{-\varphi + F} \le 1$ 只能给出 $\sup\varphi \ge \inf F$（反了！），在极小值点只能给出 $\inf\varphi \le \sup F$（也反了！）。线性化算子 $\Delta_{\omega_\varphi}\psi + \psi$ 也可能出现非平凡核（实际上由 Lichnerowicz 定理，第一特征值 $\lambda_1(-\Delta_{\omega_\varphi}) \ge 2$ 在 KE 度规处恰好对应全纯向量场！）。

事实上，**并非所有 Fano 流形都存在 Kähler–Einstein 度规！** 数学家先后发现了两条著名的经典阻碍：

**1. Matsushima 定理（1957）**：若紧 Kähler 流形 $(X, \omega)$ 携带着 Kähler–Einstein 度规，则其全纯向量场李代数 $\mathfrak{h}^0(X, TX)$ 必为**约化李代数**（reductive Lie algebra，即等于其等距群李代数 $\mathfrak{isom}(X, g)$ 的复化，等价于其根基等于中心）。这立刻枪毙了 $\mathbb{CP}^2$ 吹起一点 $\mathrm{Bl}_p\mathbb{CP}^2$ 与吹起两点 $\mathrm{Bl}_{p,q}\mathbb{CP}^2$（详见自检题 5）。

**2. Futaki 不变量（1983）**：对任意 Fano 流形 $X$ 及任一全纯向量场 $V \in \mathfrak{h}^0(X, TX)$，定义：

$$\mathcal{F}(V) := \int_X V(F)\,\omega^n,$$

其中 $F$ 是 Ricci 势（$\operatorname{Ric}(\omega) - \omega = -i\partial\bar{\partial}F$）。Futaki 惊人地证明 $\mathcal{F}(V)$ **完全不依赖 Kähler 类 $2\pi c_1(X)$ 中度规 $\omega$ 的选取**！因此，若存在 KE 度规（此时 $F \equiv \text{const}$），必有 $\mathcal{F} \equiv 0$。

**3. 终极答案：K-多稳定性（Yau–Tian–Donaldson 定理）**：即使排除了 Matsushima 与 Futaki 障碍（甚至完全没有非平凡全纯向量场！），Fano 流形依然可能不存在 KE 度规（例如 Tian 1997 构造的某些 Mukai–Umemura 三维流形形变）。丘成桐猜想、田刚提出并由 Donaldson 精确化的 **Yau–Tian–Donaldson（YTD）猜想**指出，存在性的充要条件是一种来自几何不变量理论（GIT）的代数稳定性——**K-多稳定性（K-polystability）**，即对 $X$ 的一切非平凡测试构型（test configuration，单参数 $\mathbb{C}^*$-等变退化），其广义 Futaki 不变量 $\mathrm{DF} \ge 0$，且等号仅在乘积构型上成立。

经过近三十年的接力攻坚，**Chen–Donaldson–Sun（2015）**与 **Tian（2015）**独立沿带有锥奇点的 Kähler–Einstein 连续性路径（锥角从 $0$ 增大到 $2\pi$）以及 Gromov–Hausdorff 紧性理论，完整证明了 Fano 流形上的 YTD 定理：

$$\text{Fano 流形 } X \text{ 存在 Kähler–Einstein 度规} \iff X \text{ 是 K-多稳定的。}$$

在复曲面（$n = 2$）的情形下，这完美还原了 Tian（1990）的经典分类：在所有光滑 del Pezzo 曲面中，恰好只有 $\mathrm{Bl}_p\mathbb{CP}^2$ 与 $\mathrm{Bl}_{p,q}\mathbb{CP}^2$ 不存在 Kähler–Einstein 度规，其余全部（$\mathbb{CP}^2$、$\mathbb{CP}^1\times\mathbb{CP}^1$ 以及 $\mathrm{Bl}_{p_1,\dots,p_k}\mathbb{CP}^2$，$3 \le k \le 8$）都存在！

---

## 小结

1. **PDE 化归与唯一性**：在紧 Kähler 流形上，$\operatorname{Ric}(\omega) = -i\partial\bar{\partial}\ln\det(g_{j\bar{k}})$ 代表 $2\pi c_1(X)$。两次使用 $\partial\bar{\partial}$-引理，Calabi 猜想精确化归为复 Monge–Ampère 方程 $(\omega + i\partial\bar{\partial}\varphi)^n = e^F\omega^n$（$\omega_\varphi \gt 0$，$\int_X\varphi\,\omega^n = 0$）。Calabi（1957）利用 $\omega_1^n - \omega_2^n = i\partial\bar{\partial}\psi\wedge T = 0$ 分部积分瞬间证得解的唯一性。
2. **连续性方法**：构造 $(\omega+i\partial\bar{\partial}\varphi_t)^n = e^{tF+c_t}\omega^n$（$t \in [0,1]$），$0 \in I$ 平凡。开性由线性化算子 $D\Phi_{\varphi_t} = \Delta_{\omega_{\varphi_t}}$ 的 Fredholm 理论与 Banach 隐函数定理保证；闭性归结为一致的 $C^{2,\alpha}$ 先验估计、Schauder 拔升与 Arzelà–Ascoli 紧性。
3. **Yau 先验估计三部曲**：
   - **$C^0$**：平移 $\psi = \sup\varphi - \varphi + 1 \ge 1$，分部积分扔掉高阶正项得 Moser 能量不等式，Green 函数与 Poincaré 不等式启动 $L^1 \to L^2$，Sobolev 嵌入（$\beta = \frac{n}{n-1}$）迭代至 $L^\infty$。
   - **$C^2$**：同步对角化法坐标下消去四阶导数、用 Cauchy–Schwarz 吞没三阶梯度项，得 $\Delta_{\omega_\varphi}\ln(n+\Delta_\omega\varphi) \ge \frac{\Delta_\omega\tilde{F}-C_1}{n+\Delta_\omega\varphi} - C_2\sum_i \lambda_i^{-1}$；辅助函数 $H = \ln(n+\Delta_\omega\varphi) - A\varphi$ 在极大值点配合 AM–GM 锁死 $C^{-1}\omega \le \omega_\varphi \le C\omega$。
   - **$C^{2,\alpha} \to C^\infty$**：由 $M \mapsto \ln\det M$ 的凹性直接调用 Evans–Krylov 定理（或 Yau 原证的 Calabi 三阶张量 $S = \lvert\nabla g_\varphi\rvert_{\omega_\varphi}^2$ 估计），再经线性 Schauder 拔升获光滑性。
4. **Kähler–Einstein 三分律**：$c_1 \lt 0$（$e^{+\varphi+F}$）由 Aubin–Yau 定理无障碍存在唯一；$c_1 = 0$（$e^F$）由 Yau 定理每类唯一 Ricci 平坦；$c_1 \gt 0$（$e^{-\varphi+F}$）遭受 Matsushima 与 Futaki 障碍，由 Chen–Donaldson–Sun（2015）/ Tian（2015）刻画为 K-多稳定性。

---

## 自检问题

**1.** 验证局部 Kähler 坐标下 $\operatorname{Ric}(\omega) = -i\partial\bar{\partial}\ln\det(g_{j\bar{k}})$ 在全纯坐标变换下全局良定义且所属上同调类与度规无关；并独立完整写出 Calabi 唯一性定理（1957）的 6 行积分分部证明。

<details markdown="1">
<summary>点击显示答案</summary>

**第一部分：变换律与上同调类无关性。**

设 $(z^1, \dots, z^n)$ 与 $(w^1, \dots, w^n)$ 是两套重叠的局部全纯坐标，全纯 Jacobian 矩阵记为 $J^a_j(z) := \frac{\partial w^a}{\partial z^j}$。由 $\omega = i g_{j\bar{k}}(z)\,dz^j\wedge d\bar{z}^k = i \tilde{g}_{a\bar{b}}(w)\,dw^a\wedge d\bar{w}^b$ 与 $dw^a = J^a_j dz^j$，度规矩阵满足变换律 $g(z) = J(z)^T \tilde{g}(w) \overline{J(z)}$。两端取行列式得：

$$\det g(z) = \lvert\det J(z)\rvert^2\,\det \tilde{g}(w).$$

因坐标变换是双全纯映射，$\det J(z)$ 局部全纯且处处非零，故在单连通邻域内存在全纯对数分支 $h(z) = \ln\det J(z)$，从而 $\ln\lvert\det J(z)\rvert^2 = h(z) + \overline{h(z)}$。由于 $\bar{\partial}h = 0$ 且 $\partial\overline{h} = 0$，我们有：

$$\partial\bar{\partial}\ln\lvert\det J(z)\rvert^2 = \partial(\bar{\partial}h) - \bar{\partial}(\partial\overline{h}) = 0.$$

因此 $-i\partial\bar{\partial}\ln\det g(z) = -i\partial\bar{\partial}\ln\det\tilde{g}(w)$，即 $\operatorname{Ric}(\omega)$ 全局良定义。又因在每张坐标卡上 $\operatorname{Ric}(\omega) = d(-i\bar{\partial}\ln\det g)$，故 $d\operatorname{Ric}(\omega) = 0$。

对任意两个 Kähler 度规 $\omega_1, \omega_2$，比值 $r := \frac{\omega_2^n}{\omega_1^n} = \frac{\det g_2}{\det g_1}$ 中因子 $\lvert\det J\rvert^2$ 抵消，故 $r \in C^\infty(X, \mathbb{R}_{\gt 0})$ 是全局正函数。从而：

$$\operatorname{Ric}(\omega_2) - \operatorname{Ric}(\omega_1) = -i\partial\bar{\partial}\ln r = d\bigl(-i\bar{\partial}\ln r\bigr)$$

全局 $d$-恰当，因此 $[\operatorname{Ric}(\omega_2)] = [\operatorname{Ric}(\omega_1)]$ 与度规选取无关。

**第二部分：Calabi 唯一性定理 6 行证明。**

设 $\varphi_1, \varphi_2$ 均为光滑解，记 $\omega_a := \omega + i\partial\bar{\partial}\varphi_a \gt 0$（$a = 1, 2$）与 $\psi := \varphi_1 - \varphi_2$。则 $\omega_1 - \omega_2 = i\partial\bar{\partial}\psi$，令 $T := \sum_{k=0}^{n-1}\omega_1^k\wedge\omega_2^{n-1-k}$（$d$-闭）：

1. $0 = \omega_1^n - \omega_2^n = (\omega_1 - \omega_2)\wedge T = i\partial\bar{\partial}\psi\wedge T$；
2. 同乘 $\psi$ 积分：$0 = \int_X \psi\,i\partial\bar{\partial}\psi\wedge T$；
3. 注意 $d(i\psi\bar{\partial}\psi\wedge T) = i\partial\psi\wedge\bar{\partial}\psi\wedge T + \psi\,i\partial\bar{\partial}\psi\wedge T$（用 $\bar{\partial}\psi\wedge\bar{\partial}\psi = 0$ 与 $dT = 0$）；
4. 由 Stokes 定理得 $0 = -\int_X i\partial\psi\wedge\bar{\partial}\psi\wedge T = -\sum_{k=0}^{n-1}\int_X i\partial\psi\wedge\bar{\partial}\psi\wedge\omega_1^k\wedge\omega_2^{n-1-k}$；
5. 每项逐点非负（在同时对角化 $\omega_1, \omega_2$ 的坐标中清晰可见），故仅留 $k = n-1$ 项即有 $\frac{1}{n}\int_X \lvert\partial\psi\rvert_{\omega_1}^2\,\omega_1^n \le 0 \implies \partial\psi \equiv 0$；
6. 因 $\psi$ 为实函数，$\bar{\partial}\psi = \overline{\partial\psi} \equiv 0$，故 $d\psi \equiv 0$。$X$ 连通蕴含 $\psi \equiv \text{常数}$；若均满足 $\int_X\varphi_a\,\omega^n = 0$，则 $\varphi_1 \equiv \varphi_2$。

</details>

**2.** 计算非线性算子 $\Phi(\varphi) = \ln\frac{(\omega + i\partial\bar{\partial}\varphi)^n}{\omega^n}$ 在 $\varphi_t$ 处的 Fréchet 导数为 $\Delta_{\omega_{\varphi_t}}\psi$，并解释为何在连续性方法证明开性时必须把值域限制在零均值空间 $\int_X u\,\omega_{\varphi_t}^n = 0$（或同步调节常数 $c_t$）且在定义域中加入归一化 $\int_X\psi\,\omega^n = 0$。

<details markdown="1">
<summary>点击显示答案</summary>

**Fréchet 导数计算。**

对足够小的实数 $s$，矩阵 $A(s) := g_{j\bar{k}} + \varphi_{t,j\bar{k}} + s\psi_{j\bar{k}} = g_{\varphi_t,j\bar{k}} + s\psi_{j\bar{k}}$ 仍然正定。利用 Jacobi 行列式求导公式：对任何光滑可逆矩阵曲线 $A(s)$，有 $\frac{d}{ds}\det A(s) = (\det A(s))\operatorname{tr}(A(s)^{-1}A'(s))$，故 $\frac{d}{ds}\ln\det A(s) = \operatorname{tr}(A(s)^{-1}A'(s))$。因背景项 $-\ln\det(g_{j\bar{k}})$ 不依赖 $s$，求导得：

$$D\Phi_{\varphi_t}(\psi) = \left.\frac{d}{ds}\right\rvert_{s=0}\Phi(\varphi_t + s\psi) = \operatorname{tr}\!\left(g_{\varphi_t}^{-1}(\psi_{j\bar{k}})\right) = g_{\varphi_t}^{j\bar{k}}\frac{\partial^2\psi}{\partial z^j\partial\bar{z}^k} = \Delta_{\omega_{\varphi_t}}\psi.$$

（等价的微分形式推导：$\left.\frac{d}{ds}\right\rvert_{s=0}\frac{(\omega_{\varphi_t}+s\,i\partial\bar{\partial}\psi)^n}{\omega_{\varphi_t}^n} = \frac{n\,i\partial\bar{\partial}\psi\wedge\omega_{\varphi_t}^{n-1}}{\omega_{\varphi_t}^n} = \Delta_{\omega_{\varphi_t}}\psi$。）

**为何必须限制定义域与值域（或加入 $c_t$）。**

1. **值域限制 $\int_X u\,\omega_{\varphi_t}^n = 0$**：算子 $\Delta_{\omega_{\varphi_t}}$ 是紧无边流形 $(X, \omega_{\varphi_t})$ 上的形式自伴椭圆算子，其核（及余核）恰为一维常数空间 $\mathbb{R}$。由 Fredholm 择一性，方程 $\Delta_{\omega_{\varphi_t}}\psi = u$ 有解的**充要条件**是 $u$ 在 $L^2(\omega_{\varphi_t}^n)$ 中正交于常数函数，即 $\int_X u\,\omega_{\varphi_t}^n = 0$。这在非线性层面正好对应于 Banach 流形 $\mathcal{B}_2 = \{h : \int_X e^h\omega^n = \int_X\omega^n\}$ 在 $h_t = \Phi(\varphi_t)$ 处的切空间（因为 $\left.\frac{d}{ds}\right\rvert_{s=0}\int_X e^{h_t+su}\omega^n = \int_X u\,\omega_{\varphi_t}^n = 0$），反映了体积守恒 $\int_X\omega_\varphi^n = \int_X\omega^n$ 这一拓扑约束。若不限制值域（也不引入自由常数 $c_t$ 来吸收平均值），则 $D\Phi_{\varphi_t}$ 不是满射，无法应用隐函数定理。
2. **定义域归一化 $\int_X\psi\,\omega^n = 0$**：若不限制定义域，$\Delta_{\omega_{\varphi_t}}$ 对常数函数取零（核为 $\mathbb{R}$），不是单射。加上 $\int_X\psi\,\omega^n = 0$ 后：一方面单射性成立（$\psi$ 为常数且均值为零 $\implies \psi \equiv 0$）；另一方面满射性不受破坏，因为对任意满足 $\Delta_{\omega_{\varphi_t}}\tilde{\psi} = u$ 的解，平移常数 $\psi := \tilde{\psi} - \frac{1}{V}\int_X\tilde{\psi}\,\omega^n$ 既不改变 $\Delta_{\omega_{\varphi_t}}\psi = u$，又精确满足 $\int_X\psi\,\omega^n = 0$。
3. **加入 $c_t$ 的等价视角**：若改考虑 $\tilde{\Phi}(\varphi, c) = \ln\frac{\omega_\varphi^n}{\omega^n} - c : \mathcal{B}_1\times\mathbb{R} \to C^{k-2,\alpha}$，则多出来的自由参数 $\dot{c}$ 恰补足了余维 $1$ 的余核，方程 $\Delta_{\omega_{\varphi_t}}\psi - \dot{c} = u$ 对任意 $u \in C^{k-2,\alpha}$ 均有唯一解 $(\psi, \dot{c})$（其中 $\dot{c} = -\frac{\int_X u\,\omega_{\varphi_t}^n}{\int_X\omega_{\varphi_t}^n}$）。

</details>

**3.** 对 $c_1(X) \lt 0$ 情形下的 Aubin–Yau 方程 $(\omega + i\partial\bar{\partial}\varphi)^n = e^{\varphi + F}\omega^n$（$\omega + i\partial\bar{\partial}\varphi \gt 0$），用极大值原理与极小值原理完整证明 $C^0$ 先验界 $-\sup_X F \le \varphi \le -\inf_X F$ 以及解的绝对唯一性（无需零均值归一化）。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：$C^0$ 先验界。**

因 $X$ 紧致，光滑实函数 $\varphi$ 在某点 $x_{\max} \in X$ 达到全局极大值，在某点 $x_{\min} \in X$ 达到全局极小值。

- **在极大值点 $x_{\max}$ 处**：在任意局部全纯坐标 $(z^1, \dots, z^n)$ 下，对任何方向向量 $v \in \mathbb{C}^n$，实单变量函数 $s \mapsto \varphi(x_{\max} + sv)$ 与 $s \mapsto \varphi(x_{\max} + isv)$ 都在 $s = 0$ 处达到极大值，故实二阶导数均非正。利用 $\frac{\partial^2\varphi}{\partial z^j\partial\bar{z}^k} v^j\bar{v}^k = \frac{1}{4}\bigl(\partial_s^2\varphi(x_{\max}+sv) + \partial_s^2\varphi(x_{\max}+isv)\bigr)\rvert_{s=0} \le 0$，可见复 Hessian 矩阵 $(\varphi_{j\bar{k}}(x_{\max}))$ 为半负定 Hermitian 矩阵。因此：

$$0 \lt g_{j\bar{k}}(x_{\max}) + \varphi_{j\bar{k}}(x_{\max}) \le g_{j\bar{k}}(x_{\max}).$$

同时对角化后每个特征值 $\lambda_i(x_{\max}) \in (0, 1]$，故行列式比值满足 $\frac{\omega_\varphi^n}{\omega^n}(x_{\max}) = \prod_{i=1}^n \lambda_i(x_{\max}) \le 1$。代入方程得：

$$e^{\varphi(x_{\max}) + F(x_{\max})} \le 1 \implies \varphi(x_{\max}) + F(x_{\max}) \le 0 \implies \sup_X\varphi = \varphi(x_{\max}) \le -F(x_{\max}) \le -\inf_X F.$$

- **在极小值点 $x_{\min}$ 处**：完全对称地，复 Hessian 矩阵 $(\varphi_{j\bar{k}}(x_{\min}))$ 为半正定 Hermitian 矩阵，故 $g_{j\bar{k}}(x_{\min}) + \varphi_{j\bar{k}}(x_{\min}) \ge g_{j\bar{k}}(x_{\min})$，所有特征值 $\lambda_i(x_{\min}) \ge 1$，从而 $\frac{\omega_\varphi^n}{\omega^n}(x_{\min}) \ge 1$。代入方程得：

$$e^{\varphi(x_{\min}) + F(x_{\min})} \ge 1 \implies \varphi(x_{\min}) + F(x_{\min}) \ge 0 \implies \inf_X\varphi = \varphi(x_{\min}) \ge -F(x_{\min}) \ge -\sup_X F.$$

合并两式即得一致 $C^0$ 先验界：

$$-\sup_X F \le \varphi(x) \le -\inf_X F \qquad (\forall\,x \in X).$$

**第二步：解的绝对唯一性。**

设 $\varphi_1, \varphi_2$ 均为该方程的光滑解，记 $\psi := \varphi_1 - \varphi_2$，则 $\omega_{\varphi_1} = \omega_{\varphi_2} + i\partial\bar{\partial}\psi$，且方程相除给出：

$$\frac{\omega_{\varphi_1}^n}{\omega_{\varphi_2}^n} = \frac{e^{\varphi_1 + F}}{e^{\varphi_2 + F}} = e^{\varphi_1 - \varphi_2} = e^\psi.$$

在 $\psi$ 的全局极大值点 $p_{\max}$ 处，$i\partial\bar{\partial}\psi(p_{\max}) \le 0$，故 $0 \lt \omega_{\varphi_1}(p_{\max}) \le \omega_{\varphi_2}(p_{\max})$，于是 $e^{\psi(p_{\max})} = \frac{\omega_{\varphi_1}^n}{\omega_{\varphi_2}^n}(p_{\max}) \le 1 \implies \sup_X\psi = \psi(p_{\max}) \le 0$。同理，在 $\psi$ 的全局极小值点 $p_{\min}$ 处，$i\partial\bar{\partial}\psi(p_{\min}) \ge 0$，得 $e^{\psi(p_{\min})} \ge 1 \implies \inf_X\psi = \psi(p_{\min}) \ge 0$。因此 $\psi \equiv 0$，即 $\varphi_1 \equiv \varphi_2$（连加常数自由度也被唯一钉死）。

</details>

**4.** 设正实数 $\lambda_1, \dots, \lambda_n$（$n \ge 2$）满足 $\prod_{i=1}^n \lambda_i = e^F$。用算术–几何均值不等式（AM–GM）完整证明代数不等式

$$\sum_{i=1}^n \frac{1}{\lambda_i} \ge \left(\frac{\sum_{i=1}^n \lambda_i}{e^F}\right)^{\frac{1}{n-1}},$$

检验 $n = 2$ 与 $n \ge 3$ 的常数精确性，并说明它如何在 Yau 辅助函数 $H = \ln(n + \Delta_\omega\varphi) - A\varphi$ 的极大值点处锁死 $n + \Delta_\omega\varphi$ 的上界。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：代数不等式的完整证明。**

**情形 $n = 2$**：此时 $\lambda_1\lambda_2 = e^F$，直接通分即可得**精确恒等式**：

$$\frac{1}{\lambda_1} + \frac{1}{\lambda_2} = \frac{\lambda_1 + \lambda_2}{\lambda_1\lambda_2} = \left(\frac{\lambda_1 + \lambda_2}{e^F}\right)^{\frac{1}{2-1}}.$$

**情形 $n \ge 3$**：不妨设 $\lambda_m := \max_{1 \le i \le n}\lambda_i$。由乘积约束 $\prod_{i=1}^n \lambda_i = e^F$，有：

$$\lambda_m = e^F \prod_{j \ne m}\frac{1}{\lambda_j}.$$

对剩余 $n - 1$ 个正实数 $\{\lambda_j^{-1}\}_{j \ne m}$ 应用 AM–GM 不等式：

$$\left(\prod_{j \ne m}\frac{1}{\lambda_j}\right)^{\frac{1}{n-1}} \le \frac{1}{n-1}\sum_{j \ne m}\frac{1}{\lambda_j} \lt \frac{1}{n-1}\sum_{i=1}^n \frac{1}{\lambda_i}.$$

两侧取 $(n-1)$ 次幂并代入 $\lambda_m$ 的表达式，得：

$$\lambda_m \le e^F\left(\frac{1}{n-1}\sum_{i=1}^n \frac{1}{\lambda_i}\right)^{n-1} \implies \sum_{i=1}^n \frac{1}{\lambda_i} \ge (n-1)\,e^{-\frac{F}{n-1}}\,\lambda_m^{\frac{1}{n-1}}.$$

再由极大值性质 $\sum_{i=1}^n \lambda_i \le n\lambda_m \implies \lambda_m \ge \frac{1}{n}\sum_{i=1}^n \lambda_i$，代入上式得到**更强的不等式**：

$$\sum_{i=1}^n \frac{1}{\lambda_i} \ge \frac{n-1}{n^{\frac{1}{n-1}}}\left(\frac{\sum_{i=1}^n \lambda_i}{e^F}\right)^{\frac{1}{n-1}}.$$

现在检查系数 $\frac{n-1}{n^{1/(n-1)}}$：它大于等于 $1$ 等价于 $(n-1)^{n-1} \ge n$。对所有 $n \ge 3$，有：

$$(n-1)^{n-1} \ge (n-1)^2 = n^2 - 2n + 1 = n + \bigl(n^2 - 3n + 1\bigr) \gt n$$

（因为 $n \ge 3 \implies n(n-3) + 1 \ge 1 \gt 0$）。故 $\frac{n-1}{n^{1/(n-1)}} \gt 1$，所求不等式对一切 $n \ge 2$ 严格成立！

**常数检验**：取 $\lambda_1 = \dots = \lambda_n = 1$（$F = 0$），左端为 $n$，右端为 $n^{1/(n-1)}$：当 $n = 2$ 时两者相等（$2 = 2$）；当 $n = 3$ 时左端 $3$、带强系数右端 $\frac{2}{\sqrt{3}}\cdot\sqrt{3} = 2$、题设右端 $\sqrt{3} \approx 1.732$，满足 $3 \gt 2 \gt \sqrt{3}$。若取极端各向异性 $\lambda_1 = L \gg 1$、$\lambda_2 = \dots = \lambda_n = L^{-1/(n-1)}$（$F = 0$），左端渐近于 $(n-1)L^{1/(n-1)}$，题设右端渐近于 $L^{1/(n-1)}$（恰好差渐近锐利常数 $n-1$，等号取在 $n = 2$ 处！）。

**第二步：在 $H$ 的极大值点锁死 $u = n + \Delta_\omega\varphi$。**

取 $A = C_2 + 1$，记 $H = \ln u - A\varphi$。在 $H$ 的全局极大值点 $x_0$ 处有 $\Delta_{\omega_\varphi} H(x_0) \le 0$。结合 Yau 点态微分不等式与 $\Delta_{\omega_\varphi}(-A\varphi) = A\sum_{i=1}^n\lambda_i^{-1} - An$：

$$0 \ge \frac{\Delta_\omega\tilde{F}(x_0) - C_1}{u(x_0)} + (A - C_2)\sum_{i=1}^n\frac{1}{\lambda_i(x_0)} - An = \frac{\Delta_\omega\tilde{F}(x_0) - C_1}{u(x_0)} + \sum_{i=1}^n\frac{1}{\lambda_i(x_0)} - An.$$

因 $u(x_0) = \sum_{i=1}^n\lambda_i(x_0) \ge n e^{\tilde{F}(x_0)/n} \ge c_0 \gt 0$，这立即给出上界 $\sum_{i=1}^n\frac{1}{\lambda_i(x_0)} \le An + \frac{\tilde{C}_1}{c_0} =: M$。此时代入刚刚证明的 AM–GM 不等式：

$$\left(\frac{u(x_0)}{e^{\tilde{F}(x_0)}}\right)^{\frac{1}{n-1}} \le \sum_{i=1}^n\frac{1}{\lambda_i(x_0)} \le M \implies u(x_0) \le e^{\tilde{F}(x_0)}\,M^{n-1} \le C_3.$$

最后对全流形任意点 $x \in X$ 利用 $H(x) \le H(x_0)$：

$$u(x) \le u(x_0)\,e^{A(\varphi(x) - \varphi(x_0))} \le C_3\,e^{A\operatorname{osc}_X\varphi}.$$

结合 4.1 节已锁死的一致 $C^0$ 界 $\operatorname{osc}_X\varphi \le C$，即得全流形一致上界 $n + \Delta_\omega\varphi \le C_4$。

</details>

**5.** 对比 $c_1 \lt 0$、$c_1 = 0$、$c_1 \gt 0$ 三个复 Monge–Ampère 方程在 $C^0$ 估计上的根本差异；并以 $\mathbb{CP}^2$ 吹起一点 $X = \mathrm{Bl}_p\mathbb{CP}^2$ 为例，显式写出它的全纯向量场李代数并证明它不是约化李代数，说明 Matsushima 定理如何阻止 $X$ 上存在 Kähler–Einstein 度规。

<details markdown="1">
<summary>点击显示答案</summary>

**第一部分：三类方程 $C^0$ 估计的根本差异。**

三个方程分别为 $(\omega + i\partial\bar{\partial}\varphi)^n = e^{\sigma\varphi + F}\omega^n$，其中 $\sigma = +1, 0, -1$ 对应 $c_1 \lt 0, = 0, \gt 0$：

- **$\sigma = +1$（$c_1 \lt 0$）**：$\varphi$ 与 $i\partial\bar{\partial}\varphi$ 具有**同向阻尼效应**。在极大值点 $i\partial\bar{\partial}\varphi \le 0 \implies e^{+\varphi+F} \le 1$ 恰好逼出上界 $\varphi \le -\inf F$；在极小值点 $i\partial\bar{\partial}\varphi \ge 0 \implies e^{+\varphi+F} \ge 1$ 恰好逼出下界 $\varphi \ge -\sup F$。同样，两解相减的极大值原理一行给出绝对唯一性。
- **$\sigma = 0$（$c_1 = 0$）**：极大值点只给出 $e^F \le 1$ 的空洞结论，对 $\varphi$ 本身没有任何约束！因此必须改用积分能量方法——丘成桐的 Moser 迭代（或 Kołodziej 的 Monge–Ampère 容量理论）才能提取出 $\operatorname{osc}_X\varphi \le C$。同时线性化算子 $\Delta_{\omega_\varphi}$ 出现了常数核，必须加零均值归一化。
- **$\sigma = -1$（$c_1 \gt 0$）**：$\varphi$ 与 $i\partial\bar{\partial}\varphi$ **反向对抗**。在极大值点 $e^{-\varphi+F} \le 1$ 给出 $\sup\varphi \ge \inf F$，在极小值点给出 $\inf\varphi \le \sup F$——两头都只给出平凡方向的不等式，完全无法控制 $\operatorname{osc}_X\varphi$！实际上在没有 K-多稳定性的 Fano 流形上，$\operatorname{osc}_X\varphi_t$ 沿连续性路径真的会发散到 $+\infty$（发生流形退化或形成泡泡）。

**第二部分：$\mathrm{Bl}_p\mathbb{CP}^2$ 的全纯向量场李代数与 Matsushima 障碍。**

首先确认 $X = \mathrm{Bl}_p\mathbb{CP}^2$ 是 Fano 曲面：设 $\pi : X \to \mathbb{CP}^2$ 是吹起点 $p = [1:0:0]$ 的态射，$E = \pi^{-1}(p)$ 是例外曲线（$E^2 = -1$），$H = \pi^*\mathcal{O}(1)$（$H^2 = 1$，$H\cdot E = 0$）。则反典范除子 $-K_X = 3H - E$，验证 Nakai–Moishezon 判据：$(-K_X)^2 = 9 - 1 = 8 \gt 0$，$(-K_X)\cdot E = 1 \gt 0$，$(-K_X)\cdot (H - E) = 2 \gt 0$（且对任何不可约曲线 $C$ 均有 $(-K_X)\cdot C \gt 0$），故 $-K_X$ 丰沛，$c_1(X) \gt 0$。

其次计算自同构群 $\operatorname{Aut}(X)$：因 $E$ 是 $X$ 上唯一的 $(-1)$-曲线，每个双全纯自同构必保持 $E$，从而通过缩并 $\pi$ 诱导 $\mathbb{CP}^2$ 上一个固定点 $p = [1:0:0]$ 的射影变换；反之每个固定 $p$ 的 $\mathbb{CP}^2$ 射影变换唯一提升到 $X$。故：

$$\operatorname{Aut}(X) \cong \left\{\begin{pmatrix} a & b^T \\ 0 & D \end{pmatrix} \in \mathrm{GL}(3, \mathbb{C}) : a \in \mathbb{C}^*,\; b \in \mathbb{C}^2,\; D \in \mathrm{GL}(2, \mathbb{C})\right\} \Big/ \mathbb{C}^*.$$

利用标量商自由度固定左上角为 $1$，其在单位元处的切空间即全纯向量场李代数 $\mathfrak{g} := \mathfrak{h}^0(X, TX)$（$\dim_{\mathbb{C}}\mathfrak{g} = 6$），同构于二维复仿射李代数 $\mathfrak{aff}(2, \mathbb{C})$：

$$\mathfrak{g} = \left\{\begin{pmatrix} 0 & v^T \\ 0 & A \end{pmatrix} : v \in \mathbb{C}^2,\; A \in \mathfrak{gl}(2, \mathbb{C})\right\}.$$

考察其中由平移构成的非零二维阿贝尔子代数：

$$\mathfrak{u} := \left\{\begin{pmatrix} 0 & v^T \\ 0 & 0 \end{pmatrix} : v \in \mathbb{C}^2\right\} \cong \mathbb{C}^2.$$

直接计算矩阵李括号：

$$\left[\begin{pmatrix} 0 & w^T \\ 0 & A \end{pmatrix}, \begin{pmatrix} 0 & v^T \\ 0 & 0 \end{pmatrix}\right] = \begin{pmatrix} 0 & -v^T A \\ 0 & 0 \end{pmatrix} \in \mathfrak{u}.$$

这同时说明了两件事：
1. $\mathfrak{u}$ 是 $\mathfrak{g}$ 的一个非零阿贝尔**理想**（且是 $\mathfrak{g}$ 的幂零根基）；
2. $\mathfrak{u}$ **不在 $\mathfrak{g}$ 的中心 $\mathfrak{z}(\mathfrak{g})$ 中**（例如取 $A = I_2$，则 $-v^T I_2 = -v^T \ne 0$ 对一切 $v \ne 0$ 成立）。

回忆一个复李代数是**约化李代数**当且仅当其可解根基等于其中心（等价于其幂零根基为零，即不存在非中心阿贝尔理想）。此处 $\mathfrak{u} \not\subset \mathfrak{z}(\mathfrak{g})$，故 $\mathfrak{h}^0(\mathrm{Bl}_p\mathbb{CP}^2, TX)$ **不是约化李代数**！根据 Matsushima 定理（若存在 KE 度规，则 $\mathfrak{h}^0(X, TX) = \mathfrak{isom}(X, g)\otimes_{\mathbb{R}}\mathbb{C}$ 必为紧实李代数的复化，因而必为约化李代数），$\mathrm{Bl}_p\mathbb{CP}^2$ 上绝不存在任何 Kähler–Einstein 度规。

</details>

---

## 参考

- S.-T. Yau, *On the Ricci curvature of a compact Kähler manifold and the complex Monge–Ampère equation, I*, Comm. Pure Appl. Math. **31** (1978), 339–411（Calabi 猜想完整证明原论文）。
- Y.-T. Siu, *Lectures on Hermitian–Einstein Metrics for Stable Bundles and Kähler–Einstein Metrics*, Birkhäuser (1987)（极清晰的自足讲义，含 Yau $C^0/C^2/C^3$ 与 Aubin–Yau 完整推导）。
- G. Tian, *Canonical Metrics in Kähler Geometry*, Birkhäuser (2000)（Kähler–Einstein 三分律、Mabuchi 能量、Futaki 不变量与复曲面分类）。
- G. Székelyhidi, *An Introduction to Extremal Kähler Metrics*, AMS Graduate Studies in Mathematics **152** (2014)（第 2–3 章给出 Calabi 猜想、连续性方法与 Evans–Krylov 路线的现代极简推导，第 4 章衔接 K-稳定性）。
- Z. Błocki, *The Calabi–Yau Theorem*, in *Complex Monge–Ampère Equations and Geodesics in the Space of Kähler Metrics*, Springer LNM **2038** (2012)（兼含 Yau 证明、Kołodziej $C^0$ 定理与直接 $C^{2,\alpha}$ 估计）。
- X. Chen, S. Donaldson, and S. Sun, *Kähler–Einstein metrics on Fano manifolds, I–III*, J. Amer. Math. Soc. **28** (2015), 183–278（Fano 流形 Yau–Tian–Donaldson 猜想的里程碑证明）。
