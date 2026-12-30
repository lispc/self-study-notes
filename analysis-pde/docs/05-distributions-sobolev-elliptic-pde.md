# 广义函数、Sobolev 空间与椭圆边值问题

> 路线图位置：分析与偏微分方程 · 第 5 章
> 前置知识：多元微积分（分部积分、散度定理、Fourier 级数）、[第 1 章](./01-measure-lebesgue-lp.md)（$L^p$ 空间、Hölder 不等式、Fubini–Tonelli 与 Riesz–Fischer 完备性）、[第 2 章](./02-hilbert-spaces-spectral-theory.md)（Hilbert 空间、正交分解、Riesz 表示定理与紧自伴算子谱定理）、[第 3 章](./03-integral-kernels-hilbert-schmidt.md)（紧算子谱展开背景）。
> 学习目标：理解古典 $C^2$ 解的局限，掌握检验函数、广义函数与弱导数；建立 Sobolev 空间 $W^{k,p}(\Omega)$、$H^k(\Omega)$ 与 $H_0^1(\Omega)$ 并证明其完备性；掌握 Poincaré 不等式、Sobolev 嵌入与 Rellich–Kondrachov 紧嵌入三大核心工具（含完整证明）；用 Lax–Milgram 定理求解椭圆边值问题弱解，并用紧自伴算子谱定理建立 Dirichlet 拉普拉斯算子的离散谱，为下一章的 Stokes 算子与 Navier–Stokes 方程打通全部地基。

---

## 1. 一句话总结

**把求导通过分部积分转移到光滑紧支检验函数上，就能在完备的 Sobolev 空间 $H^k$ 里讨论偏微分方程的弱解；配合 Poincaré 不等式、Lax–Milgram 定理与 Rellich–Kondrachov 紧嵌入，求解椭圆边值问题并证明 $-\Delta$ 具有离散正特征值谱变成了一套严密而通用的泛函分析流水线。**

---

## 2. 检验函数、广义函数与弱导数

### 2.1 为什么古典 $C^2$ 解远远不够？

考虑有界开集 $\Omega \subset \mathbb{R}^d$ 上的 Dirichlet Poisson 问题：$-\Delta u = f$（$\Omega$ 内），$u\rvert_{\partial\Omega} = 0$。古典理论要求 $u \in C^2(\Omega) \cap C(\overline{\Omega})$，但这会立刻遇到三道硬墙：

1. **极小化序列会逃出古典空间**：Dirichlet 原理把方程化为极小化能量 $J(u) = \frac{1}{2}\int_\Omega \lvert\nabla u\rvert^2\,\mathrm{d}x - \int_\Omega f u\,\mathrm{d}x$。即使取光滑极小化列 $\{u_n\} \subset C^2(\Omega)$，它按能量范数收敛的极限几乎永远不再是 $C^2$——正如[第 1 章](./01-measure-lebesgue-lp.md)中 $C([0,1])$ 在 $L^2$ 下不完备。
2. **粗糙源项无古典解**：物理与流体外力常只是 $L^2(\Omega)$ 或分片连续函数；在 $d \ge 2$ 维下，即便 $f$ 连续有界，也未必存在 $C^2$ 解。
3. **几何折角与物理奇点**：边界有尖角或方程带非线性项时，解的自然正则性就是"有限能量、但二阶古典导数不存在"。

出路不是强迫函数处处可微，而是把"导数"从逐点极限改造成积分号下的分部积分关系。

### 2.2 检验函数空间 $C_c^\infty(\Omega)$ 与标准磨光算子

设 $\Omega \subseteq \mathbb{R}^d$ 为开集，支集记为 $\operatorname{supp}\varphi = \overline{\{x \in \Omega \colon \varphi(x) \ne 0\}}$。全体在 $\Omega$ 内无穷可微且支集为 $\Omega$ 内紧集的函数构成**检验函数空间** $C_c^\infty(\Omega)$（亦记 $\mathcal{D}(\Omega)$）。

其非平凡性由**标准磨光核（mollifier）** $\eta \in C_c^\infty(\mathbb{R}^d)$ 保证：

$$\eta(x) = \begin{cases} C \exp\!\left(-\dfrac{1}{1 - \lvert x\rvert^2}\right), & \lvert x\rvert \lt 1, \\ 0, & \lvert x\rvert \ge 1, \end{cases}$$

其中常数 $C \gt 0$ 选取使 $\int_{\mathbb{R}^d}\eta(x)\,\mathrm{d}x = 1$（因为 $r \to 1^-$ 时 $(1-r^2)^{-m} e^{-1/(1-r^2)} \to 0$，各阶导数在球面 $\lvert x\rvert = 1$ 处连续为零）。对 $\varepsilon \gt 0$，令 $\eta_\varepsilon(x) = \varepsilon^{-d}\eta(x/\varepsilon)$，则 $\operatorname{supp}\eta_\varepsilon \subseteq \overline{B_\varepsilon(0)}$ 且 $\int \eta_\varepsilon = 1$。对任意局部可积函数 $u \in L^1_{\mathrm{loc}}(\Omega)$（在每个紧子集 $K \Subset \Omega$ 上可积），在 $\Omega_\varepsilon = \{x \in \Omega \colon \operatorname{dist}(x, \partial\Omega) \gt \varepsilon\}$ 上定义**磨光**：

$$u_\varepsilon(x) = (\eta_\varepsilon * u)(x) = \int_\Omega \eta_\varepsilon(x - y)\,u(y)\,\mathrm{d}y = \int_{B_\varepsilon(0)} \eta_\varepsilon(y)\,u(x - y)\,\mathrm{d}y.$$

磨光算子具有四条核心性质：

1. **无限光滑性**：$u_\varepsilon \in C^\infty(\Omega_\varepsilon)$，且导数可直接落在核函数上：$D^\alpha u_\varepsilon = (D^\alpha \eta_\varepsilon) * u$；
2. **局部 $L^p$ 逼近**：若 $u \in L^p_{\mathrm{loc}}(\Omega)$（$1 \le p \lt \infty$），则对任意紧集 $K \Subset \Omega$ 有 $\lVert u_\varepsilon - u\rVert_{L^p(K)} \to 0$（$\varepsilon \to 0^+$）；若 $u$ 连续，则在 $K$ 上一致收敛；
3. **稠密性**：配合紧支截断函数，可知 $C_c^\infty(\Omega)$ 在 $L^p(\Omega)$（$1 \le p \lt \infty$）中稠密；
4. **与弱导数交换**：若 $u$ 存在下文定义的弱导数 $D^\alpha u \in L^1_{\mathrm{loc}}(\Omega)$，则在 $\Omega_\varepsilon$ 上有 $D^\alpha(\eta_\varepsilon * u) = \eta_\varepsilon * (D^\alpha u)$（利用 $y \mapsto \eta_\varepsilon(x-y) \in C_c^\infty(\Omega)$ 代入弱导数定义立得）。这一性质是把光滑函数上的积分恒等式推广到 Sobolev 函数的标准桥梁。

> **引理（变分法基本引理）**：若 $v \in L^1_{\mathrm{loc}}(\Omega)$ 满足对一切 $\varphi \in C_c^\infty(\Omega)$ 均有 $\int_\Omega v(x)\varphi(x)\,\mathrm{d}x = 0$，则 $v = 0$ 几乎处处成立。

**证明**：对固定 $x \in \Omega_\varepsilon$，$y \mapsto \eta_\varepsilon(x - y)$ 属于 $C_c^\infty(\Omega)$，故 $v_\varepsilon(x) = 0$。令 $\varepsilon \to 0^+$，在任意紧集 $K \Subset \Omega$ 上 $\lVert v\rVert_{L^1(K)} = \lim_{\varepsilon\to 0^+} \lVert v - v_\varepsilon\rVert_{L^1(K)} = 0$。用可数个紧集覆盖 $\Omega$ 即得 $v = 0$ a.e.。证毕。

### 2.3 广义函数（分布）与分布导数

使用多重指标 $\alpha = (\alpha_1, \dots, \alpha_d) \in \mathbb{Z}_{\ge 0}^d$，阶数 $\lvert\alpha\rvert = \sum_{j=1}^d \alpha_j$，偏导记作 $D^\alpha = \partial_{x_1}^{\alpha_1}\cdots\partial_{x_d}^{\alpha_d}$。

**定义（广义函数 / 分布）**：$C_c^\infty(\Omega)$ 上的连续线性泛函 $T\colon C_c^\infty(\Omega) \to \mathbb{R}$（或 $\mathbb{C}$）称为 $\Omega$ 上的**广义函数（distribution）**，全体记作 $\mathcal{D}'(\Omega)$。连续性指：对每个紧子集 $K \Subset \Omega$，存在 $C_K \ge 0$ 与 $N_K \in \mathbb{Z}_{\ge 0}$，使对一切 $\operatorname{supp}\varphi \subseteq K$ 的 $\varphi \in C_c^\infty(\Omega)$ 有 $\lvert\langle T, \varphi\rangle\rvert \le C_K \sum_{\lvert\alpha\rvert\le N_K} \sup_{K}\lvert D^\alpha\varphi\rvert$（等价于：若 $\varphi_n$ 支集含于公共紧集 $K$ 且各阶导数一致收敛到 $0$，则 $\langle T, \varphi_n\rangle \to 0$）。

- **正则分布**：每个 $u \in L^1_{\mathrm{loc}}(\Omega)$ 诱导分布 $\langle T_u, \varphi\rangle = \int_\Omega u(x)\varphi(x)\,\mathrm{d}x$。由变分法基本引理，$T_u = T_v \iff u = v$ a.e.，故 $L^1_{\mathrm{loc}}(\Omega) \hookrightarrow \mathcal{D}'(\Omega)$。
- **奇异分布**：设 $0 \in \Omega$，Dirac 分布 $\langle \delta_0, \varphi\rangle = \varphi(0)$ 满足 $\lvert\langle\delta_0, \varphi\rangle\rvert \le \sup\lvert\varphi\rvert$，属于 $\mathcal{D}'(\Omega)$，但不对应任何 $L^1_{\mathrm{loc}}$ 函数（否则在 $\Omega\setminus\{0\}$ 上函数必为 $0$ a.e.，与 $\varphi(0)=1$ 矛盾）。

对光滑函数 $u \in C^k(\Omega)$ 与 $\varphi \in C_c^\infty(\Omega)$，因 $\varphi$ 在边界附近为零，反复分部积分无边界项：$\int_\Omega (D^\alpha u)\varphi = (-1)^{\lvert\alpha\rvert}\int_\Omega u(D^\alpha\varphi)$。据此定义任意分布 $T \in \mathcal{D}'(\Omega)$ 的**分布导数** $D^\alpha T \in \mathcal{D}'(\Omega)$：

$$\boxed{\;\langle D^\alpha T, \varphi\rangle = (-1)^{\lvert\alpha\rvert}\langle T, D^\alpha\varphi\rangle \qquad \big(\forall \varphi \in C_c^\infty(\Omega)\big).\;}$$

在 $\mathcal{D}'(\Omega)$ 中，一切分布皆无穷次可微。

### 2.4 弱导数与经典算例

**定义（弱导数）**：设 $u \in L^1_{\mathrm{loc}}(\Omega)$。若存在 $v \in L^1_{\mathrm{loc}}(\Omega)$，使对一切 $\varphi \in C_c^\infty(\Omega)$ 均有

$$\int_\Omega u(x)\,D^\alpha \varphi(x)\,\mathrm{d}x = (-1)^{\lvert\alpha\rvert}\int_\Omega v(x)\,\varphi(x)\,\mathrm{d}x,$$

则称 $v$ 为 $u$ 的 **$\alpha$ 阶弱导数**，记作 $D^\alpha u = v$（即分布导数 $D^\alpha T_u$ 仍是正则分布）。由变分法基本引理，弱导数若存在则几乎处处唯一。

**例 1（$u(x) = \lvert x\rvert$ 于 $\Omega = (-1, 1)$）**：任取 $\varphi \in C_c^\infty(-1, 1)$，拆成 $(-1, 0)$ 与 $(0, 1)$ 分部积分：

$$\int_{-1}^1 \lvert x\rvert\varphi'(x)\,\mathrm{d}x = \big[-x\varphi(x)\big]_{-1}^0 + \int_{-1}^0 \varphi(x)\,\mathrm{d}x + \big[x\varphi(x)\big]_0^1 - \int_0^1 \varphi(x)\,\mathrm{d}x = -\int_{-1}^1 \operatorname{sgn}(x)\,\varphi(x)\,\mathrm{d}x.$$

边界项全为零（$\varphi(\pm 1)=0$ 且 $x\varphi(x)\rvert_{x=0}=0$），故一阶弱导数为 $u' = \operatorname{sgn}(x) \in L^2(-1, 1)$。再求二阶分布导数：

$$\langle u'', \varphi\rangle = -\int_{-1}^1 \operatorname{sgn}(x)\varphi'(x)\,\mathrm{d}x = \int_{-1}^0 \varphi'(x)\,\mathrm{d}x - \int_0^1 \varphi'(x)\,\mathrm{d}x = 2\varphi(0) = \langle 2\delta_0, \varphi\rangle.$$

因 $2\delta_0 \notin L^1_{\mathrm{loc}}(-1, 1)$，$\lvert x\rvert$ **不存在二阶弱导数**。

**例 2（Heaviside 阶跃函数 $H(x) = \mathbf{1}_{(0, \infty)}(x)$ 于 $\mathbb{R}$）**：对任意 $\varphi \in C_c^\infty(\mathbb{R})$，

$$\langle H', \varphi\rangle = -\int_0^\infty \varphi'(x)\,\mathrm{d}x = \varphi(0) = \langle \delta_0, \varphi\rangle.$$

故 $H' = \delta_0 \notin L^1_{\mathrm{loc}}(\mathbb{R})$，跳跃间断函数不存在一阶弱导数。一维直觉：**折角函数有 $L^2$ 弱导数，跳跃函数会炸出 $\delta$**。三种导数概念的层级关系汇总如下：

| 导数层级 | 所在对象 | 存在条件 | 典型示例（$\Omega = (-1, 1)$） |
| --- | --- | --- | --- |
| 古典导数 | 逐点定义的函数 | 差商极限处处存在 | $x^2 \in C^2$，处处可微 |
| 弱导数 | $L^1_{\mathrm{loc}}(\Omega)$ 等价类 | 分部积分公式对所有 $\varphi \in C_c^\infty$ 成立 | $\lvert x\rvert$ 有一阶弱导数 $\operatorname{sgn}(x)$，无二阶弱导数 |
| 分布导数 | 泛函空间 $\mathcal{D}'(\Omega)$ | 对一切分布永远存在、无穷次可微 | $H' = \delta_0$，$\lvert x\rvert'' = 2\delta_0$ |

---

## 3. Sobolev 空间 $W^{k,p}(\Omega)$、$H^k(\Omega)$ 与边界零值空间 $H_0^1(\Omega)$

### 3.1 定义与完备性证明

设 $\Omega \subseteq \mathbb{R}^d$ 为开集，$k \in \mathbb{Z}_{\ge 0}$，$1 \le p \le \infty$。定义 **Sobolev 空间**

$$W^{k,p}(\Omega) = \big\{u \in L^p(\Omega) \colon D^\alpha u \in L^p(\Omega),\;\forall \lvert\alpha\rvert \le k\big\},$$

赋予范数

$$\lVert u\rVert_{W^{k,p}(\Omega)} = \begin{cases} \displaystyle\left(\sum_{\lvert\alpha\rvert \le k} \lVert D^\alpha u\rVert_{L^p(\Omega)}^p\right)^{1/p}, & 1 \le p \lt \infty, \\ \displaystyle\max_{\lvert\alpha\rvert \le k} \lVert D^\alpha u\rVert_{L^\infty(\Omega)}, & p = \infty. \end{cases}$$

当 $p = 2$ 时记 $H^k(\Omega) = W^{k,2}(\Omega)$，赋予内积

$$\langle u, v\rangle_{H^k(\Omega)} = \sum_{\lvert\alpha\rvert \le k} \int_\Omega D^\alpha u(x)\,\overline{D^\alpha v(x)}\,\mathrm{d}x.$$

> **内积约定**：沿用[第 2 章](./02-hilbert-spaces-spectral-theory.md)的**第一变量线性**约定 $\langle f, g\rangle = \int f\bar{g}$。讨论实系数偏微分方程时自然工作在实 Hilbert 空间上，复共轭自动省去。

> **定理（Sobolev 空间的完备性）**：对任意开集 $\Omega \subseteq \mathbb{R}^d$、$k \ge 0$ 与 $1 \le p \le \infty$，$W^{k,p}(\Omega)$ 是 **Banach 空间**；特别地，$H^k(\Omega)$ 是 **Hilbert 空间**。

**证明**：范数公理直接源于 $L^p$ 的 Minkowski 不等式（[第 1 章](./01-measure-lebesgue-lp.md)）。现设 $\{u_n\}_{n=1}^\infty$ 为 $W^{k,p}(\Omega)$ 中的 Cauchy 列，则对每个 $\lvert\alpha\rvert \le k$，

$$\lVert D^\alpha u_n - D^\alpha u_m\rVert_{L^p(\Omega)} \le \lVert u_n - u_m\rVert_{W^{k,p}(\Omega)} \xrightarrow{m,n\to\infty} 0.$$

于是每个 $\{D^\alpha u_n\}$ 都是 $L^p(\Omega)$ 中的 Cauchy 列。由[第 1 章](./01-measure-lebesgue-lp.md)的 **Riesz–Fischer 完备性定理**，存在 $u_\alpha \in L^p(\Omega)$ 使 $D^\alpha u_n \to u_\alpha$ 于 $L^p(\Omega)$。记 $u = u_0$（$\alpha = 0$），下证 $D^\alpha u = u_\alpha$。

任取 $\varphi \in C_c^\infty(\Omega)$，并设 $q$ 为 $p$ 的 Hölder 共轭指标（$\frac{1}{p}+\frac{1}{q}=1$）。因为 $\varphi, D^\alpha\varphi \in C_c^\infty(\Omega) \subset L^q(\Omega)$，对弱导数等式 $\int_\Omega u_n\,D^\alpha\varphi = (-1)^{\lvert\alpha\rvert}\int_\Omega (D^\alpha u_n)\,\varphi$ 两边应用 Hölder 不等式：

$$\left\lvert\int_\Omega (u_n - u)\,D^\alpha\varphi\,\mathrm{d}x\right\rvert \le \lVert u_n - u\rVert_{L^p}\lVert D^\alpha\varphi\rVert_{L^q} \to 0, \qquad \left\lvert\int_\Omega (D^\alpha u_n - u_\alpha)\,\varphi\,\mathrm{d}x\right\rvert \le \lVert D^\alpha u_n - u_\alpha\rVert_{L^p}\lVert\varphi\rVert_{L^q} \to 0.$$

令 $n \to \infty$ 即得 $\int_\Omega u\,D^\alpha\varphi\,\mathrm{d}x = (-1)^{\lvert\alpha\rvert}\int_\Omega u_\alpha\,\varphi\,\mathrm{d}x$ 对所有 $\varphi \in C_c^\infty(\Omega)$ 成立！故 $u_\alpha = D^\alpha u \in L^p(\Omega)$，从而 $u \in W^{k,p}(\Omega)$ 且 $\lVert u_n - u\rVert_{W^{k,p}(\Omega)} \to 0$。当 $p=2$ 时范数由内积诱导，故 $H^k(\Omega)$ 为 Hilbert 空间。证毕。

### 3.2 边界零值空间 $H_0^1(\Omega)$ 与迹定理

由于 $\partial\Omega$ 的 $d$ 维 Lebesgue 测度为零，$L^2$ 等价类不能逐点取值于边界。为了严格刻画齐次 Dirichlet 边界条件 $u\rvert_{\partial\Omega} = 0$，我们把边界附近恒为零的光滑函数在 $H^1$ 中取闭包：

$$\boxed{\;H_0^1(\Omega) = \overline{C_c^\infty(\Omega)}^{\,H^1(\Omega)}.\;}$$

作为 Hilbert 空间 $H^1(\Omega)$ 的闭子空间，$H_0^1(\Omega)$ 自身是 Hilbert 空间。在全空间 $\mathbb{R}^d$ 上无有限边界，$H_0^1(\mathbb{R}^d) = H^1(\mathbb{R}^d)$；而在有界区域 $\Omega$ 上，常函数 $1 \in H^1(\Omega) \setminus H_0^1(\Omega)$（见 4.1 节）。

同时记 $H_0^1(\Omega)$ 的连续对偶空间为 $H^{-1}(\Omega) := (H_0^1(\Omega))^*$。每个 $f \in L^2(\Omega)$ 通过内积配对 $\ell_f(v) = \int_\Omega f v\,\mathrm{d}x$ 定义一个 $H_0^1(\Omega)$ 上的有界线性泛函（$\lvert\ell_f(v)\rvert \le \lVert f\rVert_{L^2}\lVert v\rVert_{L^2} \le \lVert f\rVert_{L^2}\lVert v\rVert_{H^1}$），且不同 $L^2$ 函数给出不同泛函（因为 $C_c^\infty(\Omega)$ 在 $L^2$ 中稠密）。由此形成偏微分方程中标准的 **Gelfand 三元组**：

$$H_0^1(\Omega) \hookrightarrow L^2(\Omega) \hookrightarrow H^{-1}(\Omega),$$

其中每个嵌入都连续且稠密。像一阶导数 $\partial_j g$（$g \in L^2$）这样粗糙的源项虽然不属于 $L^2(\Omega)$，但通过分部积分 $-\int_\Omega g\,\partial_j v\,\mathrm{d}x$ 却自然落在 $H^{-1}(\Omega)$ 中！

那么一般 $H^1(\Omega)$ 函数的"边界值"能否有严格意义？先在半空间 $\mathbb{R}_+^d = \{(x', x_d) \colon x_d \gt 0\}$ 上对 $u \in C_c^\infty(\overline{\mathbb{R}_+^d})$ 做一行微积分基本定理估计：

$$\lvert u(x', 0)\rvert^2 = -\int_0^\infty \partial_d\big(\lvert u(x', x_d)\rvert^2\big)\,\mathrm{d}x_d = -2\int_0^\infty u\,\partial_d u\,\mathrm{d}x_d \le 2\int_0^\infty \lvert u\rvert\,\lvert\partial_d u\rvert\,\mathrm{d}x_d.$$

对 $x' \in \mathbb{R}^{d-1}$ 积分并用 Cauchy–Schwarz 与 $2ab \le a^2 + b^2$，立即得

$$\lVert u(\cdot, 0)\rVert_{L^2(\mathbb{R}^{d-1})}^2 \le 2\lVert u\rVert_{L^2(\mathbb{R}_+^d)}\lVert\partial_d u\rVert_{L^2(\mathbb{R}_+^d)} \le \lVert u\rVert_{H^1(\mathbb{R}_+^d)}^2.$$

虽然超平面测度为零，但 $H^1$ 对法向导数的控制恰好足以连续控制边界上的 $L^2$ 范数（对比：$L^2$ 函数无迹算子）。经局部拉直边界与单位分解即得：

> **定理（迹定理，Trace Theorem）**：设 $\Omega \subset \mathbb{R}^d$ 为有界开集且 $\partial\Omega$ 为 $C^1$（或 Lipschitz）。则存在唯一的有界线性**迹算子** $T\colon H^1(\Omega) \to L^2(\partial\Omega)$，对所有 $u \in C^1(\overline{\Omega})$ 满足 $Tu = u\rvert_{\partial\Omega}$，存在常数 $C(\Omega)$ 使 $\lVert Tu\rVert_{L^2(\partial\Omega)} \le C\lVert u\rVert_{H^1(\Omega)}$，并且其核空间恰好是边界零值空间：

$$\ker T = H_0^1(\Omega).$$

### 3.3 $H^s(\mathbb{T}^d)$ 与 $H^s(\mathbb{R}^d)$ 的 Fourier 刻画

在无边界的周期环面 $\mathbb{T}^d = (\mathbb{R}/2\pi\mathbb{Z})^d$ 或全空间 $\mathbb{R}^d$ 上，Fourier 分析把求导变成乘波数，直接推广到任意实阶 $s \in \mathbb{R}$。

**1. 周期环面 $\mathbb{T}^d$**：取正交规范基 $e_{\mathbf{k}}(x) = (2\pi)^{-d/2} e^{i\mathbf{k}\cdot x}$（$\mathbf{k} \in \mathbb{Z}^d$），记 $\hat{u}(\mathbf{k}) = \langle u, e_{\mathbf{k}}\rangle_{L^2(\mathbb{T}^d)}$。分部积分得 $\widehat{D^\alpha u}(\mathbf{k}) = (i\mathbf{k})^\alpha \hat{u}(\mathbf{k})$，由[第 2 章](./02-hilbert-spaces-spectral-theory.md) Parseval 等式，$\lVert D^\alpha u\rVert_{L^2}^2 = \sum_{\mathbf{k}} \lvert\mathbf{k}^\alpha\rvert^2 \lvert\hat{u}(\mathbf{k})\rvert^2$。对整数 $m \ge 0$，$\sum_{\lvert\alpha\rvert\le m}\lvert\mathbf{k}^\alpha\rvert^2$ 与 $(1+\lvert\mathbf{k}\rvert^2)^m$ 上下只差常数倍，故 $u \in H^m(\mathbb{T}^d)$ 等价于

$$\boxed{\;\lVert u\rVert_{H^s(\mathbb{T}^d)}^2 := \sum_{\mathbf{k}\in\mathbb{Z}^d} (1 + \lvert\mathbf{k}\rvert^2)^s\,\lvert\hat{u}(\mathbf{k})\rvert^2 \lt \infty\;}$$

在 $s = m$ 时成立；上式自然定义了一切分数阶与负阶空间 $H^s(\mathbb{T}^d)$（$H^{-s}$ 为 $H^s$ 的对偶空间）。

**2. 全空间 $\mathbb{R}^d$**：取酉归一化 Fourier 变换 $\hat{u}(\boldsymbol{\xi}) = (2\pi)^{-d/2}\int_{\mathbb{R}^d} u(x) e^{-i\boldsymbol{\xi}\cdot x}\,\mathrm{d}x$，由 Plancherel 定理，对任意 $s \in \mathbb{R}$，

$$H^s(\mathbb{R}^d) = \left\{u \in \mathcal{S}'(\mathbb{R}^d) \colon \lVert u\rVert_{H^s(\mathbb{R}^d)}^2 := \int_{\mathbb{R}^d} (1 + \lvert\boldsymbol{\xi}\rvert^2)^s\,\lvert\hat{u}(\boldsymbol{\xi})\rvert^2\,\mathrm{d}\boldsymbol{\xi} \lt \infty\right\},$$

在 $s \in \mathbb{Z}_{\ge 0}$ 时与弱导数定义的 $H^k(\mathbb{R}^d)$ 等价。这套波数加权视角将在[第 7 章](./07-turbulence-kolmogorov-anomalous-dissipation.md)的湍流能谱分析中直接复用。

---

## 4. 三大核心工具：Poincaré 不等式、Sobolev 嵌入与 Rellich–Kondrachov 紧性

### 4.1 Poincaré 不等式

在有界区域上，只要函数在边界被钉死为零，梯度 $L^2$ 范数就完全锁死了函数本身的 $L^2$ 范数。

> **定理（Poincaré 不等式）**：设开集 $\Omega \subset \mathbb{R}^d$ 至少在一个坐标方向上有界（例如任何有界开集，平移后满足 $\Omega \subset (0, L) \times \mathbb{R}^{d-1}$）。则对一切 $u \in H_0^1(\Omega)$，有

$$\boxed{\;\lVert u\rVert_{L^2(\Omega)} \le \frac{L}{\sqrt{2}}\,\lVert\partial_1 u\rVert_{L^2(\Omega)} \le \frac{L}{\sqrt{2}}\,\lVert\nabla u\rVert_{L^2(\Omega)}.\;}$$

**证明**：先设 $u \in C_c^\infty(\Omega)$ 并在 $\Omega$ 外延拓为零，故 $u(0, x') = 0$（$x' = (x_2, \dots, x_d)$）。对任意 $(x_1, x') \in (0, L)\times\mathbb{R}^{d-1}$，由微积分基本定理与 Cauchy–Schwarz 不等式：

$$\lvert u(x_1, x')\rvert^2 = \left\lvert\int_0^{x_1} \partial_1 u(t, x')\,\mathrm{d}t\right\rvert^2 \le x_1 \int_0^{x_1} \lvert\partial_1 u(t, x')\rvert^2\,\mathrm{d}t \le x_1 \int_0^L \lvert\partial_1 u(t, x')\rvert^2\,\mathrm{d}t.$$

先对 $x_1 \in (0, L)$ 积分（$\int_0^L x_1\,\mathrm{d}x_1 = L^2/2$），再对 $x' \in \mathbb{R}^{d-1}$ 积分并应用[第 1 章](./01-measure-lebesgue-lp.md) Tonelli 定理：

$$\int_\Omega \lvert u(x)\rvert^2\,\mathrm{d}x \le \frac{L^2}{2}\int_{\mathbb{R}^{d-1}}\int_0^L \lvert\partial_1 u(t, x')\rvert^2\,\mathrm{d}t\,\mathrm{d}x' = \frac{L^2}{2}\lVert\partial_1 u\rVert_{L^2(\Omega)}^2.$$

开方即得对 $C_c^\infty(\Omega)$ 成立。对一般 $u \in H_0^1(\Omega)$，取 $\varphi_n \in C_c^\infty(\Omega)$ 使 $\varphi_n \to u$ 于 $H^1(\Omega)$，取极限即证毕。

**直接推论**：

1. **等价范数**：记最优 Poincaré 常数为 $C_P(\Omega)$（已有 $C_P \le L/\sqrt{2}$）。因 $\lVert\nabla u\rVert_{L^2}^2 \le \lVert u\rVert_{H^1}^2 \le (1+C_P^2)\lVert\nabla u\rVert_{L^2}^2$，故 $\lVert\nabla u\rVert_{L^2(\Omega)}$ 是 $H_0^1(\Omega)$ 上的等价范数，且立即排除非零常函数（$1 \notin H_0^1(\Omega)$）。
2. **Poincaré–Wirtinger 不等式（零均值情形）**：在周期环面 $\mathbb{T}^d$ 上，对任意零均值函数（$\bar{u} = (2\pi)^{-d}\int_{\mathbb{T}^d} u\,\mathrm{d}x = 0$，即 $\hat{u}(\mathbf{0}) = 0$），因所有非零整点满足 $\lvert\mathbf{k}\rvert^2 \ge 1$，Parseval 等式一行给出

$$\lVert u\rVert_{L^2(\mathbb{T}^d)}^2 = \sum_{\mathbf{k}\ne\mathbf{0}} \lvert\hat{u}(\mathbf{k})\rvert^2 \le \sum_{\mathbf{k}\ne\mathbf{0}} \lvert\mathbf{k}\rvert^2\,\lvert\hat{u}(\mathbf{k})\rvert^2 = \lVert\nabla u\rVert_{L^2(\mathbb{T}^d)}^2.$$

对一般有界连通 Lipschitz 区域 $\Omega$，同样有 $\lVert u - \bar{u}\rVert_{L^2(\Omega)} \le C(\Omega)\lVert\nabla u\rVert_{L^2(\Omega)}$（$\forall u \in H^1(\Omega)$）。

### 4.2 Sobolev 嵌入定理：尺度分析、Morrey 嵌入与流体力学基准

**1. 尺度变换推导临界共轭指标 $p^*$**：

设 $1 \le p \lt d$，假设存在全局估计 $\lVert u\rVert_{L^q(\mathbb{R}^d)} \le C\lVert\nabla u\rVert_{L^p(\mathbb{R}^d)}$。对非零 $u \in C_c^\infty(\mathbb{R}^d)$ 作伸缩 $u_\lambda(x) = u(\lambda x)$（$\lambda \gt 0$），换元 $y = \lambda x$（$\mathrm{d}x = \lambda^{-d}\mathrm{d}y$）得

$$\lVert u_\lambda\rVert_{L^q(\mathbb{R}^d)} = \lambda^{-d/q}\lVert u\rVert_{L^q(\mathbb{R}^d)}, \qquad \lVert\nabla u_\lambda\rVert_{L^p(\mathbb{R}^d)} = \lambda^{1 - d/p}\lVert\nabla u\rVert_{L^p(\mathbb{R}^d)}.$$

要使不等式对所有 $\lambda \gt 0$ 成立，两侧 $\lambda$ 幂次必须相等：

$$-\frac{d}{q} = 1 - \frac{d}{p} \iff \frac{1}{q} = \frac{1}{p} - \frac{1}{d} \iff q = p^* := \frac{dp}{d - p}.$$

> **定理（Gagliardo–Nirenberg–Sobolev 嵌入）**：设 $1 \le p \lt d$，则存在常数 $C(d, p)$ 使对一切 $u \in W^{1,p}(\mathbb{R}^d)$ 成立

$$\lVert u\rVert_{L^{p^*}(\mathbb{R}^d)} \le C(d, p)\,\lVert\nabla u\rVert_{L^p(\mathbb{R}^d)}, \qquad p^* = \frac{dp}{d-p},$$

即连续嵌入 $W^{1,p}(\mathbb{R}^d) \hookrightarrow L^{p^*}(\mathbb{R}^d)$。对有界开集 $\Omega$，零延拓结合 Hölder 给出 $H_0^1(\Omega) \hookrightarrow L^q(\Omega)$（$\forall 1 \le q \le 2^* = \frac{2d}{d-2}$，$d \ge 3$）。

**2. 超临界情形 $s \gt m + d/2$：Morrey / Sobolev 连续嵌入的 Fourier 证明**：

> **定理（$H^s$ 的连续与光滑嵌入）**：设 $s \gt m + \frac{d}{2}$（$m \in \mathbb{Z}_{\ge 0}$）。则连续嵌入 $H^s(\mathbb{T}^d) \hookrightarrow C^m(\mathbb{T}^d)$ 与 $H^s(\mathbb{R}^d) \hookrightarrow C_b^m(\mathbb{R}^d)$ 成立，且 $\lVert u\rVert_{C^m} \le C(d,s,m)\lVert u\rVert_{H^s}$。

**证明（以 $\mathbb{T}^d$、$m=0$ 为例）**：对 $u \in H^s(\mathbb{T}^d)$，对 Fourier 系数绝对和施加 Cauchy–Schwarz 不等式：

$$\sum_{\mathbf{k}\in\mathbb{Z}^d} \lvert\hat{u}(\mathbf{k})\rvert = \sum_{\mathbf{k}\in\mathbb{Z}^d} (1+\lvert\mathbf{k}\rvert^2)^{-s/2}\cdot (1+\lvert\mathbf{k}\rvert^2)^{s/2}\lvert\hat{u}(\mathbf{k})\rvert \le \left(\sum_{\mathbf{k}\in\mathbb{Z}^d} (1+\lvert\mathbf{k}\rvert^2)^{-s}\right)^{1/2} \lVert u\rVert_{H^s(\mathbb{T}^d)}.$$

按球壳计数，级数 $\sum_{\mathbf{k}} (1+\lvert\mathbf{k}\rvert^2)^{-s}$ 与积分 $\int_0^\infty (1+r^2)^{-s} r^{d-1}\,\mathrm{d}r$ 同敛散，收敛当且仅当 $d - 1 - 2s \lt -1 \iff s \gt d/2$。此时由 Weierstrass M 判别法，Fourier 级数 $\sum_{\mathbf{k}} \hat{u}(\mathbf{k}) e_{\mathbf{k}}(x)$ 一致收敛到连续函数 $\tilde{u} \in C(\mathbb{T}^d)$（且 $\tilde{u} = u$ a.e.），满足 $\sup\lvert\tilde{u}\rvert \le C_{d,s}\lVert u\rVert_{H^s}$。对一般 $m \ge 1$，为 $\lvert\alpha\rvert \le m$ 乘入 $\lvert\mathbf{k}^\alpha\rvert$ 后权重变为 $(1+\lvert\mathbf{k}\rvert^2)^{-(s-m)/2}$，收敛条件正是 $s - m \gt d/2$，故各阶导数级数亦一致收敛。在 $\mathbb{R}^d$ 上以积分和 Fourier 逆变换替代，证明完全相同。证毕。（一般 $W^{1,p}$ 在 $p \gt d$ 时有 Morrey 不等式 $W^{1,p} \hookrightarrow C^{0, 1-d/p}$，一维 $H_0^1$ 情形见自检问题 2。）

**3. 流体力学关键基准（$d = 2, 3$ 与 Ladyzhenskaya 不等式）**：

在[第 6 章](./06-heat-stokes-navier-stokes-pde.md)控制 Navier–Stokes 非线性项 $(u\cdot\nabla)u$ 时，核心是用 $\lVert u\rVert_{L^2}$ 与 $\lVert\nabla u\rVert_{L^2}$ 控制 $L^4$ 范数：

- **三维（$d = 3$）**：$2^* = \frac{2\cdot 3}{3-2} = 6$，故 $H^1(\mathbb{R}^3) \hookrightarrow L^6(\mathbb{R}^3)$（$\lVert u\rVert_{L^6} \le C\lVert\nabla u\rVert_{L^2}$）。由 Cauchy–Schwarz，$\int \lvert u\rvert^4 = \int \lvert u\rvert\cdot\lvert u\rvert^3 \le \lVert u\rVert_{L^2}\lVert u\rVert_{L^6}^3 \le C^3\lVert u\rVert_{L^2}\lVert\nabla u\rVert_{L^2}^3$，开四次方得 **3D Ladyzhenskaya 不等式**：

$$\lVert u\rVert_{L^4(\mathbb{R}^3)} \le C_3\,\lVert u\rVert_{L^2(\mathbb{R}^3)}^{1/4}\,\lVert\nabla u\rVert_{L^2(\mathbb{R}^3)}^{3/4}.$$

- **二维（$d = 2$）**：临界情形 $p = d = 2$ 虽不能嵌入 $L^\infty$（原点处允许 $\log\log(1+1/\lvert x\rvert)$ 奇性），但嵌入所有 $L^q$（$2 \le q \lt \infty$），并满足更温和的 **2D Ladyzhenskaya 不等式**：

$$\lVert u\rVert_{L^4(\mathbb{R}^2)} \le 2^{1/4}\,\lVert u\rVert_{L^2(\mathbb{R}^2)}^{1/2}\,\lVert\nabla u\rVert_{L^2(\mathbb{R}^2)}^{1/2}.$$

**2D Ladyzhenskaya 的初等证明**：对任意 $u \in C_c^\infty(\mathbb{R}^2)$，固定坐标并由微积分基本定理写出两方向的逐点控制：

$$\lvert u(x_1, x_2)\rvert^2 = \int_{-\infty}^{x_1} \partial_1\big(u(t_1, x_2)^2\big)\,\mathrm{d}t_1 \le 2\int_{\mathbb{R}} \lvert u(t_1, x_2)\rvert\,\lvert\partial_1 u(t_1, x_2)\rvert\,\mathrm{d}t_1,$$

$$\lvert u(x_1, x_2)\rvert^2 = \int_{-\infty}^{x_2} \partial_2\big(u(x_1, t_2)^2\big)\,\mathrm{d}t_2 \le 2\int_{\mathbb{R}} \lvert u(x_1, t_2)\rvert\,\lvert\partial_2 u(x_1, t_2)\rvert\,\mathrm{d}t_2.$$

注意第一式右端只依赖 $x_2$，第二式右端只依赖 $x_1$！将两式相乘，对 $(x_1, x_2) \in \mathbb{R}^2$ 积分，由 Tonelli 定理变量分离并各用一次 Cauchy–Schwarz：

$$\int_{\mathbb{R}^2} \lvert u\rvert^4\,\mathrm{d}x \le 4\left(\int_{\mathbb{R}^2} \lvert u\rvert\,\lvert\partial_1 u\rvert\,\mathrm{d}x\right)\left(\int_{\mathbb{R}^2} \lvert u\rvert\,\lvert\partial_2 u\rvert\,\mathrm{d}x\right) \le 4\lVert u\rVert_{L^2}^2\,\lVert\partial_1 u\rVert_{L^2}\lVert\partial_2 u\rVert_{L^2} \le 2\lVert u\rVert_{L^2}^2\,\lVert\nabla u\rVert_{L^2}^2$$

（最后一步用了 $2ab \le a^2 + b^2$）。两边开四次方并对 $C_c^\infty(\mathbb{R}^2)$ 取 $H^1$ 闭包，即得证！

正是二维 $\lVert\nabla u\rVert_{L^2}$ 指数为 $1/2$ 而三维跃升至 $3/4$，划分了二维 Navier–Stokes 全局适定与三维千禧年难题的分水岭！

| 维数 $d$ | $H^1$ 嵌入目标 | 能否嵌入 $L^\infty$ / $C^0$？ | Ladyzhenskaya $L^4$ 插值界 |
| --- | --- | --- | --- |
| $d = 1$ | $H^1 \hookrightarrow C^{0, 1/2}$ | 可以（自动 Hölder 连续） | $\lVert u\rVert_{L^4} \le C\lVert u\rVert_{L^2}^{3/4}\lVert u'\rVert_{L^2}^{1/4}$ |
| $d = 2$ | $H^1 \hookrightarrow L^q$（$\forall\,2\le q\lt\infty$） | 否（允许 $\log\log(1/\lvert x\rvert)$ 奇性） | $\lVert u\rVert_{L^4} \le C\lVert u\rVert_{L^2}^{1/2}\lVert\nabla u\rVert_{L^2}^{1/2}$ |
| $d = 3$ | $H^1 \hookrightarrow L^6$（$2^* = 6$） | 否（允许 $\lvert x\rvert^{-\alpha}$，$\alpha \lt 1/2$） | $\lVert u\rVert_{L^4} \le C\lVert u\rVert_{L^2}^{1/4}\lVert\nabla u\rVert_{L^2}^{3/4}$ |
| 一般 $d \ge 3$ | $H^1 \hookrightarrow L^{2d/(d-2)}$ | 需更高阶：$H^s \hookrightarrow C^0$（$s \gt d/2$） | 维数越高，非线性控制越难 |

### 4.3 Rellich–Kondrachov 紧嵌入定理

在有界区域上同时控制梯度，就能彻底压制高频震荡，从而把 $H_0^1$ 有界列压出 $L^2$ 强收敛子列（记作紧嵌入 $H_0^1(\Omega) \hookrightarrow\hookrightarrow L^2(\Omega)$）。注意**有界性不可去掉**：在 $\mathbb{R}^d$ 上平移非零紧支函数 $u_n(x) = \varphi(x - n\mathbf{e}_1)$ 保持 $H^1$ 范数不变，却无任何 $L^2$ 收敛子列。

先证一条来自[第 2 章](./02-hilbert-spaces-spectral-theory.md)算子理论的基本引理，再给出**零边界光滑假设**的 Rellich–Kondrachov 完整证明。

> **引理（紧算子空间的闭性）**：若紧算子列 $T_N \in \mathcal{B}(\mathcal{H}_1, \mathcal{H}_2)$ 在算子范数下收敛到 $T$（$\lVert T - T_N\rVert \to 0$），则 $T$ 也是紧算子。

**证明**：设 $\{u_j\}$ 为 $\mathcal{H}_1$ 中有界列（$\lVert u_j\rVert \le M$）。依次利用 $T_1, T_2, \dots$ 的紧性逐层抽取子列，取对角子列 $\{v_j\}$ 使对每个 $N$ 均有 $\{T_N v_j\}$ 收敛。任给 $\varepsilon \gt 0$，先取 $N$ 使 $\lVert T - T_N\rVert \lt \frac{\varepsilon}{3M}$，再取 $J$ 使 $j, k \ge J$ 时 $\lVert T_N v_j - T_N v_k\rVert \lt \frac{\varepsilon}{3}$，由三角不等式得

$$\lVert Tv_j - Tv_k\rVert \le \lVert (T-T_N)v_j\rVert + \lVert T_N v_j - T_N v_k\rVert + \lVert (T_N - T)v_k\rVert \lt \varepsilon.$$

故 $\{Tv_j\}$ 为 Cauchy 列且在完备空间 $\mathcal{H}_2$ 中收敛，即 $T$ 紧。证毕。

> **定理（Rellich–Kondrachov 紧嵌入）**：设 $\Omega \subset \mathbb{R}^d$ 为**任意有界开集**（对 $\partial\Omega$ 无任何光滑性要求）。则自然嵌入是紧算子：

$$\boxed{\;H_0^1(\Omega) \hookrightarrow\hookrightarrow L^2(\Omega).\;}$$

**证明**：分两步完成。

**第一步：环面 $\mathbb{T}_L^d = (\mathbb{R}/L\mathbb{Z})^d$ 上的紧嵌入 $H^1(\mathbb{T}_L^d) \hookrightarrow\hookrightarrow L^2(\mathbb{T}_L^d)$**。取 $L^2(\mathbb{T}_L^d)$ 正交规范基 $e_{\mathbf{k}}(x) = L^{-d/2} \exp\!\big(i\frac{2\pi}{L}\mathbf{k}\cdot x\big)$，记 $c_{\mathbf{k}} = \langle u, e_{\mathbf{k}}\rangle_{L^2}$，由 Parseval 等式：

$$\lVert u\rVert_{L^2(\mathbb{T}_L^d)}^2 = \sum_{\mathbf{k}\in\mathbb{Z}^d} \lvert c_{\mathbf{k}}\rvert^2, \qquad \lVert\nabla u\rVert_{L^2(\mathbb{T}_L^d)}^2 = \sum_{\mathbf{k}\in\mathbb{Z}^d} \left(\frac{2\pi}{L}\lvert\mathbf{k}\rvert\right)^2 \lvert c_{\mathbf{k}}\rvert^2.$$

记自然嵌入为 $\iota\colon H^1(\mathbb{T}_L^d) \to L^2(\mathbb{T}_L^d)$，对正整数 $N$ 定义低频截断算子 $P_N u = \sum_{\lvert\mathbf{k}\rvert \le N} c_{\mathbf{k}}\,e_{\mathbf{k}}$。每个 $P_N$ 值域维数不超过 $(2N+1)^d$，故是**有限秩紧算子**。估计尾部残差：对 $\lvert\mathbf{k}\rvert \gt N$ 有 $1 \le \lvert\mathbf{k}\rvert^2/N^2$，于是

$$\lVert (\iota - P_N)u\rVert_{L^2(\mathbb{T}_L^d)}^2 = \sum_{\lvert\mathbf{k}\rvert \gt N} \lvert c_{\mathbf{k}}\rvert^2 \le \frac{L^2}{4\pi^2 N^2}\sum_{\lvert\mathbf{k}\rvert \gt N} \left(\frac{2\pi}{L}\lvert\mathbf{k}\rvert\right)^2 \lvert c_{\mathbf{k}}\rvert^2 \le \frac{L^2}{4\pi^2 N^2}\lVert u\rVert_{H^1(\mathbb{T}_L^d)}^2.$$

因此 $\lVert \iota - P_N\rVert_{\mathcal{B}(H^1, L^2)} \le \frac{L}{2\pi N} \to 0$。由上述引理，$\iota$ 是紧算子！

**第二步：零延拓推广到任意有界开集 $\Omega$**。因 $\Omega$ 有界，取大边长 $L \gt 0$ 并平移使 $\overline{\Omega} \subset (0, L)^d$。对任意 $\varphi \in C_c^\infty(\Omega)$，在 $(0, L)^d\setminus\Omega$ 补零得到 $E_0\varphi \in C^\infty(\mathbb{T}_L^d)$，它严格保持 $L^2$ 与 $H^1$ 范数。由 $C_c^\infty(\Omega)$ 在 $H_0^1(\Omega)$ 中稠密，零延拓扩张为等距算子 $E_0\colon H_0^1(\Omega) \to H^1(\mathbb{T}_L^d)$（亦在 $L^2$ 上等距）。任取 $H_0^1(\Omega)$ 有界列 $\{u_n\}$，则 $\{E_0 u_n\}$ 在 $H^1(\mathbb{T}_L^d)$ 中有界，由第一步抽出子列 $\{E_0 u_{n_j}\}$ 在 $L^2(\mathbb{T}_L^d)$ 中为 Cauchy 列；由 $E_0$ 的 $L^2$ 等距性，

$$\lVert u_{n_j} - u_{n_m}\rVert_{L^2(\Omega)} = \lVert E_0 u_{n_j} - E_0 u_{n_m}\rVert_{L^2(\mathbb{T}_L^d)} \xrightarrow{j,m\to\infty} 0.$$

故 $\{u_{n_j}\}$ 在 $L^2(\Omega)$ 中强收敛！证毕。

（注记：不要求边界为零时的紧嵌入 $H^1(\Omega) \hookrightarrow\hookrightarrow L^2(\Omega)$ 需要延拓算子，因而要求 $\partial\Omega$ 至少 Lipschitz 连续；一般 $W_0^{1,p}(\Omega) \hookrightarrow\hookrightarrow L^q(\Omega)$ 对一切严格次临界指标 $1 \le q \lt p^*$ 成立。）

---

## 5. Lax–Milgram 定理与椭圆边值问题的弱解

### 5.1 椭圆边值问题的弱形式

考虑有界开集 $\Omega \subset \mathbb{R}^d$ 上的实系数 Dirichlet 问题 $-\Delta u = f$（$f \in L^2(\Omega)$），$u\rvert_{\partial\Omega} = 0$。若 $u$ 是光滑解，乘以 $v \in C_c^\infty(\Omega)$ 并用散度定理（$v\rvert_{\partial\Omega} = 0$ 消去边界项）得 $\int_\Omega \nabla u\cdot\nabla v\,\mathrm{d}x = \int_\Omega f v\,\mathrm{d}x$。由稠密性扩大检验函数到 $H_0^1(\Omega)$：称 $u \in H_0^1(\Omega)$ 为**弱解**，若对一切 $v \in H_0^1(\Omega)$ 成立

$$B[u, v] = \ell(v), \qquad B[u, v] := \int_\Omega \nabla u\cdot\nabla v\,\mathrm{d}x, \qquad \ell(v) := \int_\Omega f v\,\mathrm{d}x.$$

（该提法同样适用于任意对偶源项 $f \in H^{-1}(\Omega) := (H_0^1(\Omega))^*$。）

### 5.2 Lax–Milgram 定理及其完整证明

为了同时覆盖带对流项的非对称椭圆方程，我们需要比 Riesz 表示定理更一般的工具。

> **定理（Lax–Milgram 定理）**：设 $H$ 为实 Hilbert 空间，双线性型 $B\colon H \times H \to \mathbb{R}$ 满足：
> 1. **有界性**：存在 $M \gt 0$，使 $\lvert B[u, v]\rvert \le M\lVert u\rVert\,\lVert v\rVert$（$\forall u, v \in H$）；
> 2. **强制性（coercivity）**：存在 $\alpha \gt 0$，使 $B[u, u] \ge \alpha\lVert u\rVert^2$（$\forall u \in H$）。
>
> 则对任意有界线性泛函 $\ell \in H^*$，存在**唯一**的 $u \in H$，满足

$$\boxed{\;B[u, v] = \ell(v) \qquad (\forall v \in H),\;}$$

且有稳定性估计 $\lVert u\rVert \le \frac{1}{\alpha}\lVert\ell\rVert_{H^*}$。

**证明**：仅调用[第 2 章](./02-hilbert-spaces-spectral-theory.md)的 **Riesz 表示定理**与**正交分解定理**，分四步完成。

**第一步（构造有界算子 $A$）**：固定 $u \in H$，泛函 $v \mapsto B[u, v]$ 属于 $H^*$（范数 $\le M\lVert u\rVert$）。由 Riesz 表示定理，存在唯一向量 $Au \in H$ 使 $B[u, v] = \langle Au, v\rangle$（$\forall v \in H$）。由 $B$ 的双线性及唯一性，$A\colon H \to H$ 为线性算子；取 $v = Au$ 得 $\lVert Au\rVert^2 = B[u, Au] \le M\lVert u\rVert\lVert Au\rVert$，故 $\lVert Au\rVert \le M\lVert u\rVert$，即 $A \in \mathcal{B}(H)$。

**第二步（单射性与值域闭性）**：由强制性与 Cauchy–Schwarz 不等式，

$$\alpha\lVert u\rVert^2 \le B[u, u] = \langle Au, u\rangle \le \lVert Au\rVert\,\lVert u\rVert \implies \lVert Au\rVert \ge \alpha\lVert u\rVert.$$

此下界立得：(a) 若 $Au = 0$ 则 $u = 0$（$A$ 单射）；(b) 若 $Au_n \to w$ 于 $H$，则 $\alpha\lVert u_n - u_m\rVert \le \lVert Au_n - Au_m\rVert \to 0$，故 $\{u_n\}$ 为 Cauchy 列，由 $H$ 完备存在 $u_n \to u$，再由 $A$ 连续得 $w = Au \in R(A)$，因此像空间 $R(A)$ 是**闭子空间**。

**第三步（满射性 $R(A) = H$）**：因 $R(A)$ 闭，正交分解给出 $H = R(A) \oplus R(A)^\perp$。任取 $z \in R(A)^\perp$，由于 $Az \in R(A)$，有 $0 = \langle Az, z\rangle = B[z, z] \ge \alpha\lVert z\rVert^2 \implies z = 0$。故 $R(A)^\perp = \{0\}$，即 $R(A) = H$，$A$ 为双射！

**第四步（求解与估计）**：由 Riesz 表示定理，存在唯一 $w \in H$ 使 $\ell(v) = \langle w, v\rangle$ 且 $\lVert w\rVert = \lVert\ell\rVert_{H^*}$。方程 $B[u, v] = \ell(v)$（$\forall v$）等价于 $Au = w$，故有唯一解 $u = A^{-1}w$，并且 $\alpha\lVert u\rVert \le \lVert Au\rVert = \lVert w\rVert = \lVert\ell\rVert_{H^*}$。证毕。

**对称情形与严格版 Dirichlet 原理**：当双线性型 $B$ 对称（$B[u, v] = B[v, u]$）时，有界性与强制性恰好说明 $B[\cdot, \cdot]$ 本身是 $H$ 上的等价内积，Lax–Milgram 直接退化为 Riesz 表示定理。不仅如此，定义二次能量泛函 $J(v) = \frac{1}{2}B[v, v] - \ell(v)$，对任意 $u, v \in H$ 与 $t \in \mathbb{R}$ 展开：

$$J(u + tv) = J(u) + t\big(B[u, v] - \ell(v)\big) + \frac{t^2}{2}B[v, v].$$

因为 $B[v, v] \ge \alpha\lVert v\rVert^2 \gt 0$（$v \ne 0$），上式立即表明：**$u$ 满足弱方程 $B[u, v] = \ell(v)$（$\forall v \in H$）当且仅当 $u$ 是能量泛函 $J$ 的唯一全局极小值点！** 第 2.1 节中古典 $C^2$ 空间里失效的 Dirichlet 原理，终于在完备的 Sobolev 空间 $H_0^1(\Omega)$ 中严格复活。而当方程含有非对称项（例如自检问题 4 的对流-扩散方程）时，能量泛函不存在，但完整的 Lax–Milgram 定理照样适用。

### 5.3 应用于 $-\Delta u = f$ 与椭圆正则性概览

取实 Hilbert 空间 $H = H_0^1(\Omega)$（配完整 $H^1$ 范数），检验条件：

1. **有界性**：$\lvert B[u, v]\rvert \le \lVert\nabla u\rVert_{L^2}\lVert\nabla v\rVert_{L^2} \le \lVert u\rVert_{H^1}\lVert v\rVert_{H^1}$；
2. **强制性（Poincaré 不等式）**：由 $\lVert u\rVert_{L^2}^2 \le C_P^2 \lVert\nabla u\rVert_{L^2}^2$，

$$B[u, u] = \lVert\nabla u\rVert_{L^2}^2 = \frac{1}{1+C_P^2}\lVert\nabla u\rVert_{L^2}^2 + \frac{C_P^2}{1+C_P^2}\lVert\nabla u\rVert_{L^2}^2 \ge \frac{1}{1+C_P^2}\lVert u\rVert_{H^1}^2;$$

3. **右端项有界性**：对 $f \in L^2(\Omega)$，$\lvert\ell(v)\rvert \le \lVert f\rVert_{L^2}\lVert v\rVert_{L^2} \le C_P\lVert f\rVert_{L^2}\lVert\nabla v\rVert_{L^2}$。

由 Lax–Milgram 定理，对任意有界开集 $\Omega$ 与 $f \in L^2(\Omega)$，$-\Delta u = f$ 存在唯一弱解 $u \in H_0^1(\Omega)$，且（取 $v = u$ 立得）

$$\lVert\nabla u\rVert_{L^2(\Omega)} \le C_P \lVert f\rVert_{L^2(\Omega)}, \qquad \lVert u\rVert_{L^2(\Omega)} \le C_P^2 \lVert f\rVert_{L^2(\Omega)}.$$

**椭圆正则性与自举（Bootstrapping）**：为什么光滑源项下的弱解自动变回古典光滑解？在 $\mathbb{R}^d$ 上对 $(-\Delta + 1)u = f$ 取 Fourier 变换立刻看见本质：$(1+\lvert\boldsymbol{\xi}\rvert^2)\hat{u}(\boldsymbol{\xi}) = \hat{f}(\boldsymbol{\xi}) \implies \lVert u\rVert_{H^{k+2}} = \lVert f\rVert_{H^k}$——**椭圆算子求逆凭空白送两阶导数！** 在一般区域上同样成立：

- **内正则性**：对任意开集 $\Omega$，$f \in H^k_{\mathrm{loc}}(\Omega) \implies u \in H^{k+2}_{\mathrm{loc}}(\Omega)$；
- **全局正则性**：若 $\partial\Omega \in C^{k+2}$ 且 $f \in H^k(\Omega)$，则 $u \in H^{k+2}(\Omega) \cap H_0^1(\Omega)$（特别地，$k=0$ 时的 $H^2$ 正则性对凸区域如立方体 $(0, L)^3$ 同样成立）；
- **自举到 $C^\infty$**：若 $f \in C^\infty(\Omega)$，则 $u \in H^k_{\mathrm{loc}}(\Omega)$ 对一切 $k$ 成立，由 4.2 节 Morrey/Sobolev 嵌入（$s \gt m + d/2$）推出 $u \in C^\infty(\Omega)$！

---

## 6. Dirichlet 拉普拉斯算子的离散谱

### 6.1 解算子 $T = (-\Delta)^{-1}$ 的四条核心性质

$-\Delta$ 本身是无界算子，但它的逆算子有界且紧。对任意有界开集 $\Omega \subset \mathbb{R}^d$，记 $Sf \in H_0^1(\Omega)$ 为 $-\Delta u = f$ 的唯一弱解，定义复合算子 $T = (-\Delta)^{-1} = \iota \circ S\colon L^2(\Omega) \to L^2(\Omega)$：

$$L^2(\Omega) \xrightarrow{\;S\;} H_0^1(\Omega) \xrightarrow{\;\iota\;} L^2(\Omega).$$

五行验证 $T$ 满足[第 2 章](./02-hilbert-spaces-spectral-theory.md)紧自伴谱定理的全部前提：

**1. 线性与有界**：由弱解唯一性 $T$ 线性，且 $\lVert Tf\rVert_{L^2} \le C_P^2\lVert f\rVert_{L^2}$，故 $T \in \mathcal{B}(L^2(\Omega))$。

**2. 对称（从而自伴）**：对任意 $f, g \in L^2(\Omega)$，令 $u = Tf, v = Tg \in H_0^1(\Omega)$，由弱解定义与 $B$ 对称性：

$$\langle Tf, g\rangle_{L^2} = \int_\Omega u\,g\,\mathrm{d}x = B[v, u] = B[u, v] = \int_\Omega f\,v\,\mathrm{d}x = \langle f, Tg\rangle_{L^2}.$$

全空间有界对称算子自动自伴（$T^* = T$）。

**3. 严格正定（从而 $\ker T = \{0\}$）**：令 $u = Tf$，则 $\langle Tf, f\rangle_{L^2} = B[u, u] = \lVert\nabla u\rVert_{L^2}^2 \ge 0$。若其为 $0$，则 $\nabla u = 0 \implies u = 0$（Poincaré）$\implies \int_\Omega f v = B[0, v] = 0$（$\forall v \in H_0^1$）$\implies f = 0$。故 $T$ 单射且特征值全严格为正。

**4. 紧性**：$S\colon L^2(\Omega) \to H_0^1(\Omega)$ 有界（$\lVert Sf\rVert_{H_0^1} \le C_P\lVert f\rVert_{L^2}$），$\iota\colon H_0^1(\Omega) \hookrightarrow\hookrightarrow L^2(\Omega)$ 由 **Rellich–Kondrachov 定理**是紧算子，故复合算子 $T = \iota \circ S$ 必为紧算子！

### 6.2 离散谱与 $L^2 / H_0^1$ 双重正交特征基

对紧自伴算子 $T$ 调用[第 2 章](./02-hilbert-spaces-spectral-theory.md)**紧自伴算子谱定理**（Hilbert–Schmidt）：因 $\ker T = \{0\}$ 且 $T \gt 0$，存在由 $T$ 的特征函数组成的 $L^2(\Omega)$ 正交规范基 $\{e_k\}_{k=1}^\infty$，对应特征值 $\mu_1 \ge \mu_2 \ge \cdots \to 0$（$\mu_k \gt 0$，有限重数）。

令 $\lambda_k = \mu_k^{-1}$。则 $Te_k = \mu_k e_k \iff e_k = \lambda_k Te_k \in H_0^1(\Omega)$，满足弱特征方程

$$\boxed{\;\int_\Omega \nabla e_k \cdot \nabla v\,\mathrm{d}x = \lambda_k \int_\Omega e_k\,v\,\mathrm{d}x \qquad \big(\forall v \in H_0^1(\Omega)\big),\;}$$

即弱意义下的 $-\Delta e_k = \lambda_k e_k$、$e_k\rvert_{\partial\Omega} = 0$，特征值满足 $0 \lt \lambda_1 \le \lambda_2 \le \cdots \to +\infty$。同时验算 $H_0^1$ 内积：

$$\langle e_j, e_k\rangle_{H_0^1} = \int_\Omega \nabla e_j\cdot\nabla e_k\,\mathrm{d}x = \lambda_j \langle e_j, e_k\rangle_{L^2} = \lambda_j \delta_{jk}.$$

若 $v \in H_0^1(\Omega)$ 与所有 $e_k$ 在 $H_0^1$ 正交，则 $\langle e_k, v\rangle_{L^2} = 0$（$\forall k$）$\implies v = 0$。故 $\{e_k\}$ 是 $L^2(\Omega)$ 正交规范基，$\{\lambda_k^{-1/2} e_k\}$ **同时**是 $H_0^1(\Omega)$ 正交规范基！对任意 $u = \sum c_k e_k \in H_0^1(\Omega)$ 有双重 Parseval 等式：

$$\lVert u\rVert_{L^2(\Omega)}^2 = \sum_{k=1}^\infty \lvert c_k\rvert^2, \qquad \lVert\nabla u\rVert_{L^2(\Omega)}^2 = \sum_{k=1}^\infty \lambda_k \lvert c_k\rvert^2,$$

并立得 Rayleigh 商变分公式 $\lambda_1 = \min_{u\in H_0^1\setminus\{0\}} \frac{\lVert\nabla u\rVert_{L^2}^2}{\lVert u\rVert_{L^2}^2} = C_P(\Omega)^{-2}$（见自检问题 5）。

### 6.3 显式算例：三维立方体 $(0, L)^3$ 与 Weyl 渐近律

在 $\Omega = (0, L)^3$ 上分离变量，一维正弦基的张量积给出全部正交规范特征函数与特征值：对 $\mathbf{n} = (n_1, n_2, n_3) \in \mathbb{Z}_{\ge 1}^3$，

$$e_{\mathbf{n}}(x) = \left(\frac{2}{L}\right)^{3/2}\sin\!\left(\frac{n_1\pi x_1}{L}\right)\sin\!\left(\frac{n_2\pi x_2}{L}\right)\sin\!\left(\frac{n_3\pi x_3}{L}\right), \qquad \lambda_{\mathbf{n}} = \frac{\pi^2}{L^2}(n_1^2 + n_2^2 + n_3^2).$$

统计不超过 $\Lambda$ 的特征值个数 $N(\Lambda) = \#\{\mathbf{n} \in \mathbb{Z}_{\ge 1}^3 \colon \lvert\mathbf{n}\rvert \le \frac{L\sqrt{\Lambda}}{\pi}\}$：大 $\Lambda$ 时它渐近等于第一卦限球体体积，

$$N(\Lambda) \sim \frac{1}{8}\cdot\frac{4\pi}{3}\left(\frac{L\sqrt{\Lambda}}{\pi}\right)^3 = \frac{L^3}{6\pi^2}\,\Lambda^{3/2} \implies \lambda_k \sim \left(\frac{6\pi^2}{L^3}\right)^{2/3} k^{2/3} \qquad (k \to \infty).$$

惊人的是，这一领头渐近律与区域几何形状无关，只依赖维数 $d$ 与体积 $\lvert\Omega\rvert$：

> **定理（Weyl 渐近律）**：对任意有界开集 $\Omega \subset \mathbb{R}^d$，记单位球体积为 $\omega_d = \frac{\pi^{d/2}}{\Gamma(d/2+1)}$，则当 $\Lambda, k \to \infty$ 时，

$$\boxed{\;N(\Lambda) \sim \frac{\omega_d}{(2\pi)^d}\,\lvert\Omega\rvert\,\Lambda^{d/2}, \qquad \lambda_k \sim \frac{4\pi^2}{(\omega_d\lvert\Omega\rvert)^{2/d}}\,k^{2/d}.\;}$$

（例如 $d=3$ 时 $\omega_3 = 4\pi/3$，给出 $\frac{\omega_3}{(2\pi)^3} = \frac{1}{6\pi^2}$，与立方体计算精确吻合！）

### 6.4 预告：从拉普拉斯到第 6 章的 Stokes 算子

在下一章[热方程、Stokes 方程与 Navier–Stokes 方程](./06-heat-stokes-navier-stokes-pde.md)中，不可压缩流体速度场须满足无散约束 $\operatorname{div}\mathbf{u} = 0$。只需把本章模板里的空间对 $(H_0^1(\Omega), L^2(\Omega))$ 整体替换为无散矢量空间对 $(V, H)$——其中 $V = \overline{\{\mathbf{u} \in C_c^\infty(\Omega)^d \colon \operatorname{div}\mathbf{u} = 0\}}^{H^1}$、$H$ 为其 $L^2$ 闭包（Leray 投影 $\mathbb{P}$ 的像）——然后原样重演四步曲：

1. 在 $V$ 上用 **Poincaré + Lax–Milgram** 解定常 Stokes 方程 $-\Delta\mathbf{u} + \nabla p = \mathbf{f}$；
2. 由 $V \subset H_0^1(\Omega)^d \hookrightarrow\hookrightarrow L^2(\Omega)^d$ 自动继承 **Rellich–Kondrachov 紧性**；
3. 调用**紧自伴算子谱定理**证明 **Stokes 算子** $A = -\mathbb{P}\Delta$ 拥有离散正特征值 $0 \lt \mu_1 \le \mu_2 \le \cdots \to \infty$ 与 $H / V$ 双重正交特征基 $\{\mathbf{w}_k\}$；
4. 以 $\{\mathbf{w}_k\}$ 作 Faedo–Galerkin 逼近构造 Navier–Stokes 方程的 Leray–Hopf 弱解，并衔接[第 7 章](./07-turbulence-kolmogorov-anomalous-dissipation.md)的湍流能量级联与正则性阈值分析。

| 泛函分析构件 | 本章：Dirichlet 拉普拉斯算子 $-\Delta$ | 第 6 章：Stokes 算子 $A = -\mathbb{P}\Delta$ |
| --- | --- | --- |
| 基础 $L^2$ 空间 | $L^2(\Omega)$（标量场） | $H = \overline{\{\mathbf{u} \in C_c^\infty(\Omega)^d \colon \operatorname{div}\mathbf{u} = 0\}}^{L^2}$ |
| 能量 Sobolev 空间 | $H_0^1(\Omega)$ | $V = \overline{\{\mathbf{u} \in C_c^\infty(\Omega)^d \colon \operatorname{div}\mathbf{u} = 0\}}^{H^1}$ |
| 强制双线性型 | $B[u, v] = \int_\Omega \nabla u\cdot\nabla v\,\mathrm{d}x$ | $B[\mathbf{u}, \mathbf{v}] = \int_\Omega \nabla\mathbf{u} : \nabla\mathbf{v}\,\mathrm{d}x$ |
| 紧嵌入链 | $H_0^1(\Omega) \hookrightarrow\hookrightarrow L^2(\Omega)$ | $V \subset H_0^1(\Omega)^d \hookrightarrow\hookrightarrow H$ |
| 逆算子与谱结构 | $(-\Delta)^{-1}$ 紧自伴正定，$\lambda_k \sim C k^{2/d}$ | $A^{-1}$ 紧自伴正定，特征基驱动 Galerkin 逼近 |

---

## 小结

- **广义函数与弱导数**：借 $C_c^\infty(\Omega)$ 磨光与分部积分定义分布导数和弱导数；折角函数（$\lvert x\rvert$）有 $L^2$ 弱导数，跳跃函数（$H(x)$）导数为 $\delta_0$ 而不属于 $H^1$。
- **Sobolev 空间与迹**：由 $L^p$ 完备性证得 $W^{k,p}(\Omega)$ 为 Banach 空间、$H^k(\Omega)$ 为 Hilbert 空间；$H_0^1(\Omega) = \overline{C_c^\infty(\Omega)}^{H^1}$ 严格编码齐次 Dirichlet 边界条件（迹定理 $\ker T = H_0^1(\Omega)$）；$\mathbb{T}^d$ 与 $\mathbb{R}^d$ 上 $H^s$ 由 $(1+\lvert\mathbf{k}\rvert^2)^s$ 加权 Fourier 系数刻画。
- **三大分析支柱**：Poincaré 不等式证得 $\lVert\nabla u\rVert_{L^2}$ 是 $H_0^1(\Omega)$ 等价范数；尺度分析导出临界指标 $p^* = \frac{dp}{d-p}$，Fourier + Cauchy–Schwarz 证得 $H^s \hookrightarrow C^m$（$s \gt m + d/2$），并给出 2D/3D Ladyzhenskaya 不等式；环面高频截断 + 零延拓对任意有界开集证得 Rellich–Kondrachov 紧嵌入 $H_0^1(\Omega) \hookrightarrow\hookrightarrow L^2(\Omega)$。
- **Lax–Milgram 与椭圆正则性**：有界性与强制性加 Riesz 表示与正交分解即得一般（可非对称）弱方程唯一解；椭圆正则性自举把光滑源项的弱解还原为 $C^\infty$ 古典解。
- **Dirichlet 拉普拉斯谱**：$T = (-\Delta)^{-1} = \iota \circ S$ 有界、自伴、严格正定且紧，谱定理给出离散正特征值 $\lambda_k \to \infty$（遵循 Weyl 律 $\lambda_k \sim C k^{2/d}$）及 $L^2 / H_0^1$ 双重正交特征基，直接作为下一章 Stokes 算子的模板。

---

## 自检问题

**1.** 考虑 $\Omega = (-1, 1)$ 上的斜坡（ReLU）函数 $u(x) = \max(x, 0)$。计算它的一阶与二阶分布导数，并确定使 $u \in H^k(-1, 1)$ 成立的最大非负整数 $k$。

<details markdown="1">
<summary>点击显示答案</summary>

任取 $\varphi \in C_c^\infty(-1, 1)$（$\varphi(\pm 1) = 0$），计算一阶分布导数：

$$\langle u', \varphi\rangle = -\int_0^1 x\varphi'(x)\,\mathrm{d}x = -\big[x\varphi(x)\big]_0^1 + \int_0^1 \varphi(x)\,\mathrm{d}x = \int_{-1}^1 H(x)\varphi(x)\,\mathrm{d}x,$$

其中 $H = \mathbf{1}_{(0,1)} \in L^2(-1, 1)$。故一阶弱导数为 $u' = H \in L^2(-1, 1)$，得 $u \in H^1(-1, 1)$。再求二阶分布导数：

$$\langle u'', \varphi\rangle = -\langle u', \varphi'\rangle = -\int_0^1 \varphi'(x)\,\mathrm{d}x = \varphi(0) = \langle \delta_0, \varphi\rangle.$$

因 $\delta_0 \notin L^1_{\mathrm{loc}}(-1, 1)$，$u$ 无二阶弱导数，故 $u \notin H^2(-1, 1)$。最大非负整数为 $k = 1$。

</details>

**2.** 证明一维 Sobolev–Morrey 嵌入 $H_0^1(0, L) \hookrightarrow C^{0, 1/2}([0, L])$：对所有 $u \in H_0^1(0, L)$（连续代表元）与任意 $x, y \in [0, L]$，有 $\lvert u(x) - u(y)\rvert \le \lvert x - y\rvert^{1/2}\lVert u'\rVert_{L^2(0, L)}$，并导出一致上界 $\sup_{[0, L]}\lvert u\rvert \le \frac{\sqrt{L}}{2}\lVert u'\rVert_{L^2(0, L)}$。

<details markdown="1">
<summary>点击显示答案</summary>

先设 $u \in C_c^\infty(0, L)$。对 $0 \le y \lt x \le L$，由微积分基本定理与 Cauchy–Schwarz：

$$\lvert u(x) - u(y)\rvert = \left\lvert\int_y^x u'(t)\,\mathrm{d}t\right\rvert \le \lvert x - y\rvert^{1/2}\left(\int_y^x \lvert u'(t)\rvert^2\,\mathrm{d}t\right)^{1/2} \le \lvert x - y\rvert^{1/2}\lVert u'\rVert_{L^2(0, L)}.$$

利用 $u(0) = u(L) = 0$，将 $\lvert u(x)\rvert \le \int_0^x \lvert u'\rvert$ 与 $\lvert u(x)\rvert \le \int_x^L \lvert u'\rvert$ 相加除以 $2$，再用 Cauchy–Schwarz：

$$\lvert u(x)\rvert \le \frac{1}{2}\int_0^L \lvert u'(t)\rvert\,\mathrm{d}t \le \frac{\sqrt{L}}{2}\lVert u'\rVert_{L^2(0, L)}.$$

对一般 $u \in H_0^1(0, L)$，取 $\varphi_n \in C_c^\infty(0, L)$ 使 $\varphi_n \to u$ 于 $H^1$。由上述一致界，$\{\varphi_n\}$ 在 $C([0, L])$ 中一致收敛到 $\tilde{u} \in C([0, L])$（与 $u$ 几乎处处相等），对两条不等式取极限即证毕（常数 $\frac{\sqrt{L}}{2}$ 由帐篷函数 $\min(x, L-x)$ 取等）。

</details>

**3.** 设 $B_1 = \{x \in \mathbb{R}^d \colon \lvert x\rvert \lt 1\}$（$d \ge 2$），$u(x) = \lvert x\rvert^{-\alpha}$（$\alpha \gt 0$）。证明：$u \in H^1(B_1)$ 当且仅当 $\alpha \lt \frac{d-2}{2}$（表明 $d \ge 3$ 时 $H^1$ 函数可无界）。

<details markdown="1">
<summary>点击显示答案</summary>

在 $B_1\setminus\{0\}$ 上古典梯度为 $\nabla u(x) = -\alpha\lvert x\rvert^{-\alpha-2}x$，模长 $\alpha\lvert x\rvert^{-\alpha-1}$。球坐标下（$\mathrm{d}x = c_d r^{d-1}\mathrm{d}r$）：

- $u \in L^2(B_1) \iff \int_0^1 r^{-2\alpha+d-1}\,\mathrm{d}r \lt \infty \iff \alpha \lt \frac{d}{2}$；
- $\nabla u \in L^2(B_1) \iff \int_0^1 r^{-2\alpha+d-3}\,\mathrm{d}r \lt \infty \iff \alpha \lt \frac{d-2}{2}$。

故 $\alpha \lt \frac{d-2}{2}$ 必要（$d=2$ 时无解，$d \ge 3$ 时取 $0 \lt \alpha \lt \frac{d-2}{2}$ 即得无界函数）。充分性须验证原点不产生额外奇异分布：任取 $\varphi \in C_c^\infty(B_1)$，在 $B_1\setminus B_\varepsilon(0)$ 上用散度定理（外法向 $-x/\varepsilon$）：

$$\int_{B_1\setminus B_\varepsilon} u\,\partial_j\varphi\,\mathrm{d}x = -\int_{B_1\setminus B_\varepsilon} (\partial_j u)\,\varphi\,\mathrm{d}x - \int_{\partial B_\varepsilon} u\,\varphi\,\frac{x_j}{\varepsilon}\,\mathrm{d}S.$$

球面积分为 $O(\varepsilon^{d-1-\alpha})$。因 $\alpha \lt \frac{d-2}{2} \lt d-1$，有 $d-1-\alpha \gt 0$，故 $\varepsilon \to 0^+$ 时边界项趋于 $0$；由控制收敛定理体积分收敛到 $B_1$ 上积分，证得 $v = \nabla u$ 确为全局弱导数，即 $u \in H^1(B_1)$。

</details>

**4.** 设 $\Omega \subset \mathbb{R}^d$ 有界，$\mathbf{b} \in C^1(\overline{\Omega})^d$ 满足 $\operatorname{div}\mathbf{b} = 0$，$c \in L^\infty(\Omega)$ 满足 $c \ge 0$ a.e.。证明非对称对流-扩散方程 $-\Delta u + \mathbf{b}\cdot\nabla u + c u = f$（$f \in L^2(\Omega)$，$u\rvert_{\partial\Omega} = 0$）在 $H_0^1(\Omega)$ 中存在唯一弱解。

<details markdown="1">
<summary>点击显示答案</summary>

弱形式为 $B[u, v] = \int_\Omega \nabla u\cdot\nabla v + \int_\Omega (\mathbf{b}\cdot\nabla u) v + \int_\Omega c\,u v = \int_\Omega f v =: \ell(v)$。在 $H_0^1(\Omega)$（取等价范数 $\lVert\nabla u\rVert_{L^2}$）上检验 Lax–Milgram 条件：

**1. 有界性**：由 Cauchy–Schwarz 与 Poincaré 不等式，$\lvert B[u, v]\rvert \le (1 + C_P\lVert\mathbf{b}\rVert_{L^\infty} + C_P^2\lVert c\rVert_{L^\infty})\lVert\nabla u\rVert_{L^2}\lVert\nabla v\rVert_{L^2}$。

**2. 强制性**：对 $u \in C_c^\infty(\Omega)$，由散度定理及 $\operatorname{div}\mathbf{b} = 0$，对流项在对角线上严格抵消：

$$\int_\Omega (\mathbf{b}\cdot\nabla u)\,u\,\mathrm{d}x = \frac{1}{2}\int_\Omega \mathbf{b}\cdot\nabla(u^2)\,\mathrm{d}x = -\frac{1}{2}\int_\Omega (\operatorname{div}\mathbf{b})\,u^2\,\mathrm{d}x = 0.$$

由稠密性该式对一切 $u \in H_0^1(\Omega)$ 成立。结合 $c \ge 0$，立得 $B[u, u] = \lVert\nabla u\rVert_{L^2}^2 + \int_\Omega c u^2 \ge \lVert\nabla u\rVert_{L^2}^2$（$\alpha = 1$）。

**3. 泛函有界性**：$\lvert\ell(v)\rvert \le C_P\lVert f\rVert_{L^2}\lVert\nabla v\rVert_{L^2}$。由 Lax–Milgram 定理存在唯一弱解 $u \in H_0^1(\Omega)$。

</details>

**5.** 利用第 6 节的 Dirichlet 特征值 $0 \lt \lambda_1 \le \lambda_2 \le \cdots$ 与特征基 $\{e_k\}$，证明有界区域 $\Omega$ 上的最优 Poincaré 常数精确等于 $C_P(\Omega) = \lambda_1^{-1/2}$，并求三维立方体 $(0, L)^3$ 的精确值，与 4.1 节初等上界 $\frac{L}{\sqrt{2}}$ 比较。

<details markdown="1">
<summary>点击显示答案</summary>

将任意 $u \in H_0^1(\Omega)$ 展开为 $u = \sum_{k=1}^\infty c_k e_k$，由双重 Parseval 等式与 $\lambda_k \ge \lambda_1 \gt 0$：

$$\lVert\nabla u\rVert_{L^2(\Omega)}^2 = \sum_{k=1}^\infty \lambda_k \lvert c_k\rvert^2 \ge \lambda_1 \sum_{k=1}^\infty \lvert c_k\rvert^2 = \lambda_1 \lVert u\rVert_{L^2(\Omega)}^2 \implies \lVert u\rVert_{L^2} \le \lambda_1^{-1/2}\lVert\nabla u\rVert_{L^2}.$$

再取 $u = e_1$，有 $\lVert e_1\rVert_{L^2} = 1$ 且 $\lVert\nabla e_1\rVert_{L^2} = \lambda_1^{1/2}$，等号取到，故最小可能常数为 $C_P(\Omega) = \lambda_1^{-1/2}$。

在 $(0, L)^3$ 上，$\lambda_1 = \frac{\pi^2}{L^2}(1^2+1^2+1^2) = \frac{3\pi^2}{L^2}$，因此

$$C_P\big((0, L)^3\big) = \frac{L}{\sqrt{3}\,\pi} \approx 0.1838\,L.$$

4.1 节初等上界 $\frac{L}{\sqrt{2}} \approx 0.7071\,L$ 仅利用了单方向单侧边界零值，因而约为真实最优常数的 $3.85$ 倍。

</details>

---

## 参考

- L. C. Evans, *Partial Differential Equations*（2nd ed., AMS）, Ch. 5（Sobolev 空间、完备性、迹定理、Sobolev 嵌入与 Rellich–Kondrachov）& Ch. 6（Lax–Milgram、椭圆正则性与特征值谱）
- H. Brezis, *Functional Analysis, Sobolev Spaces and Partial Differential Equations*, Ch. 5（Lax–Milgram）、Ch. 8–9（Sobolev 空间与 Dirichlet 拉普拉斯谱）
- G. B. Folland, *Real Analysis*（2nd ed.）, Ch. 9（分布、Fourier 变换与 $H^s(\mathbb{R}^d)$）
- J. C. Robinson, *Infinite-Dimensional Dynamical Systems*, Ch. 5–6（椭圆谱与 Stokes/Navier–Stokes 接口）
