# Bloch–Kato 猜想与 Tamagawa 数猜想

> **路线图位置**：数论与自守形式 · 第四部分 · 第 11 章
> **前置知识**：[第 4 章 代数数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统入门](./05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 9 章 朗兰兹互反律、大黎曼猜想与函子性](./09-langlands-reciprocity-and-grh.md)、[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[代数几何第 2s 章 复乘椭圆曲线、形式群与 Chowla–Selberg 周期](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[代数几何第 7 章 Grothendieck 动机](../../algebraic-geometry/docs/07-grothendieck-motives.md)、[代数几何第 8 章 动机上同调与 Beilinson 猜想](../../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)
> **学习目标**：理解为何 Beilinson 猜想只精确到 $\mathbb{Q}^\times$，而 Bloch–Kato 必须借所有素数 $p$ 的 $p$-进赋值追回精确有理因子；掌握极简 $p$-进 Hodge 理论与晶体局部条件 $H^1_f(\mathbb{Q}_p, V)$、Bloch–Kato 指数映射及广义 Shafarevich–Tate 群 $\text{Ш}(M)$；理解动机 Tamagawa 数 $\operatorname{Tam}(M) = 1$ 的测度论直觉；完整掌握 Guido Kings (2003) 的 Conjectures 1.2.3 & 1.2.4（*Post-Millennium Problem 2*），并能用 6 大核心算例（含 $\zeta(2)=\pi^2/6$ 与 $w_2(\mathbb{Q})=24$）完成逐项验算。

---

## 1. 一句话总结

**Beilinson 猜想用周期与调节子把 $L$-函数的特殊值钉死到了“差一个非零有理数 $\mathbb{Q}^\times$”的精度；Bloch–Kato（Tamagawa 数）猜想则通过 $p$-进 Hodge 理论的局部条件 $H^1_f$ 与全球阿代尔测度归一化，对每一个素数 $p$ 精确锁死该有理数的 $p$-进赋值，断言全局算术商的 Tamagawa 数恒等于 $1$——从而将解析类数公式、Euler 偶数 $\zeta$-值公式、BSD 猜想与所有代数簇动机 $L$-函数的首项系数统一进同一条终极方程。**

---

## 2. 从 Beilinson 到 Bloch–Kato：追回那丢失的有理数

### 2.1 Beilinson 猜想留下的“$\mathbb{Q}^\times$ 尾巴”

在[代数几何第 8 章](../../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)中，Beilinson 猜想对任意纯动机 $M$ 给出了两个重磅预言：零点阶数由动机上同调的维数决定，而首项 Laurent 系数 $L^*(M,0)$ 满足

$$L^*(M, 0) \equiv \Omega(M) \cdot R(M) \pmod{\mathbb{Q}^\times},$$

即 $L^*(M,0)$ 等于“超越周期 $\Omega(M)$ 乘以超越调节子 $R(M)$”，**再乘上某个未知的非零有理数 $q \in \mathbb{Q}^\times$**。

但数论里最迷人的算术秘密，恰恰全部藏在这个被 Beilinson 模掉的有理数 $q$ 里！回顾我们已经见过的三个经典公式：

**1.** **Euler 特殊值**：$\zeta(2) = \frac{\pi^2}{6} = \frac{1}{24}(2\pi)^2$。超越部分是 $(2\pi)^2$，有理因子是 **$\frac{1}{24}$**。

**2.** **Dirichlet 解析类数公式**（[第 10 章](./10-elliptic-curves-bsd-conjecture.md)）：$\zeta_K^*(0) = -\frac{h_K}{w_K} \cdot R_K$。超越调节子是 $R_K$，有理因子是 **$-\frac{h_K}{w_K}$**（隐藏了理想类数与单位根阶）。

**3.** **BSD 首项系数公式**（[第 10 章](./10-elliptic-curves-bsd-conjecture.md)）：

$$L^*(E, 1) = \Omega_E \cdot R_E \cdot \frac{\lvert\text{Ш}(E/\mathbb{Q})\rvert \cdot \prod_p c_p}{\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2}.$$

超越部分是 $\Omega_E R_E$，有理因子则是 **$\frac{\lvert\text{Ш}(E/\mathbb{Q})\rvert \cdot \prod_p c_p}{\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2}$**——全书最核心的算术不变量（$\text{Ш}$、Tamagawa 数 $c_p$、挠点群）全在这个有理数里！

### 2.2 为什么必须请所有素数 $p$ 同时出场？

要把一个未知的非零有理数 $q \in \mathbb{Q}^\times$ 精确钉死（例如证明 $q = 1$），代数上只有一条路可走——由算术基本定理，

$$q = \pm \prod_{p} p^{v_p(q)}.$$

换言之，证明 $q = \pm 1$ **完全等价于**对**每一个素数 $p$** 证明它的 $p$-进赋值满足 $v_p(q) = 0$（等价于 $q \in \mathbb{Z}_p^\times$）。

> **注记**：在 Beilinson 的世界里，系数环是域 $\mathbb{Q}$，我们可以随意乘除任何整数，格（lattice）的体积差异被一笔抹杀。而 Bloch–Kato（1990）的核心思想是：**为动机 $M$ 选定一个 $\mathbb{Z}$-整结构（从而对每个素数 $\ell$ 得到一个 Galois 稳定的 $\mathbb{Z}_\ell$-格 $T \subset V = M_\ell$）**。只要换到 $\mathbb{Z}_\ell$ 上，任何因子 $\ell$ 都再也无法被约掉，从而强行把丢失的有理数按素数幂逐一追回！

---

## 3. 极简 $p$-进 Hodge 理论与 Bloch–Kato 局部条件 $H^1_f$

在[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)中，我们已经见识过 **Selmer 群**的基本蓝图：给定一个全局 $G_{\mathbb{Q}}$-表示 $V$ 与每个素点 $v$ 处的“局部合法子空间” $L_v \subseteq H^1(G_{\mathbb{Q}_v}, V)$，全局 Selmer 群定义为

$$\operatorname{Sel}_{\mathcal{L}}(\mathbb{Q}, V) := \ker\!\left(H^1(G_{\mathbb{Q}}, V) \longrightarrow \prod_{v} \frac{H^1(G_{\mathbb{Q}_v}, V)}{L_v}\right).$$

Bloch 与 Kato 的创举，是为**任意纯动机 $M$** 的 $\ell$-进实现 $V = M_\ell$（及 Galois 稳定 $\mathbb{Z}_\ell$-格 $T \subset V$），在每一个素点 $v$ 都开出了一条标准化的局部合法条件 **$H^1_f(\mathbb{Q}_v, V)$**（下标 $f$ 来自 *finite*，意为“有限/好约化/几何来源”）。

### 3.1 异特征位（$\ell \neq p$）：未分歧扩张类

设 $p$ 是有理素数且 $p \neq \ell$。记 $I_p \triangleleft G_{\mathbb{Q}_p}$ 为 $p$ 处的惯性群（[第 5 章](./05-galois-representations-artin-l-functions.md)）。定义：

$$H^1_f(\mathbb{Q}_p, V) := \ker\!\big(H^1(G_{\mathbb{Q}_p}, V) \longrightarrow H^1(I_p, V)\big).$$

由通胀–限制序列（inflation-restriction），这恰好等于未分歧上同调群 $H^1(G_{\mathbb{Q}_p}/I_p, V^{I_p}) = H^1(\widehat{\mathbb{Z}}, V^{I_p})$！用第 5s 章的语言说，它就是“只在未分歧扩张层面扭曲、不引入任何新分歧”的局部上同调类。由于 $\widehat{\mathbb{Z}}$ 由单个 Frobenius 生成元 $\mathrm{Frob}_p$ 拓扑生成，它还有极其简洁的计算公式：

$$H^1_f(\mathbb{Q}_p, V) \cong V^{I_p} \big/ (\mathrm{Frob}_p - 1)V^{I_p}.$$

当 $M$ 在 $p$ 处有好约化时，由 Weil 猜想（$\mathrm{Frob}_p$ 本征值的模长为 $p^{w/2}$），只要权 $w \neq 0$，$\mathrm{Frob}_p - 1$ 就自动可逆，此时 $H^1_f(\mathbb{Q}_p, V) = 0$！

### 3.2 同特征位（$\ell = p$）：Fontaine 周期环与晶体条件

一旦 $p = \ell$，灾难就来了：$\mathbb{Q}_p$-系数表示本身就生活在 $p$-进世界里，**几乎所有来自几何的表示（比如椭圆曲线的 $V_p(E)$）在 $p$ 处都严重分歧**！如果还用 $H^1(I_p, V)$ 的核，会把真正来自全局有理点 $E(\mathbb{Q})$ 的好类统统错杀。

为解决同特征位难题，Jean-Marc Fontaine 构建了 **$p$-进 Hodge 理论**。你可以把它极其直观地理解为复数域上经典比较同构的 $p$-进镜像：

- 在复数域 $\mathbb{C}$ 上，Betti 上同调（拓扑）与 de Rham 上同调（代数微分形式）不能直接相等，必须张量上**周期环 $\mathbb{C}$**（装有 $2\pi i$、椭圆积分周期 $\omega_1,\omega_2$ 等）才能比较：

$$H^k_B(X) \otimes_{\mathbb{Q}} \mathbb{C} \xrightarrow{\;\sim\;} H^k_{\mathrm{dR}}(X) \otimes_{\mathbb{Q}} \mathbb{C}.$$

- 在 $p$-进域 $\mathbb{Q}_p$ 上，$p$-进 étale 上同调 $V = H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}_p}, \mathbb{Q}_p)$（带有 $G_{\mathbb{Q}_p}$-作用）与代数 de Rham 上同调（带有 Hodge 过滤 $\mathrm{Fil}^\bullet$）同样不能直接相等，必须张量上巨大的 **$p$-进周期环 $B_{\mathrm{cris}} \subset B_{\mathrm{dR}}$**（装有 $p$-进的 $2\pi i$、$p$-进周期等）才能建立 $G_{\mathbb{Q}_p}$-等变比较！其中：
  - **$B_{\mathrm{dR}}$** 是带有过滤与 $G_{\mathbb{Q}_p}$-作用的域，用来回收 de Rham 实现 $D_{\mathrm{dR}}(V) := (V \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}})^{G_{\mathbb{Q}_p}}$ 及其 Hodge 过滤 $\mathrm{Fil}^i D_{\mathrm{dR}}(V)$；
  - **$B_{\mathrm{cris}} \subset B_{\mathrm{dR}}$** 是更精细的子环（还配备 Frobenius 算子 $\varphi$），专门捕捉“在 $p$ 处有**好约化**（晶体）”的信息。

有了 $B_{\mathrm{cris}}$，Bloch 与 Kato 写下了同特征位 $p = \ell$ 处的神来之笔——**晶体局部条件**：

$$\boxed{\;H^1_f(\mathbb{Q}_p, V) := \ker\!\big(H^1(G_{\mathbb{Q}_p}, V) \longrightarrow H^1(G_{\mathbb{Q}_p}, V \otimes_{\mathbb{Q}_p} B_{\mathrm{cris}})\big).\;}$$

（在几何语言下，$H^1_f(\mathbb{Q}_p, V)$ 参数化了所有**作为晶体表示**的 $0 \to V \to E \to \mathbb{Q}_p \to 0$ 扩张类！它恰是异特征位“未分歧扩张类”在 $p=\ell$ 处的完美替身。）

### 3.3 Bloch–Kato 指数映射与形式群类比

更神奇的是，Fontaine 的基本正合列（关于 $B_{\mathrm{cris}}^{\varphi=1}$ 与 $B_{\mathrm{dR}}/\mathrm{Fil}^0 B_{\mathrm{dR}}$）与 $V$ 张量并取 $G_{\mathbb{Q}_p}$-上同调后，自然诱导出 **Bloch–Kato 指数映射**：

$$\exp_{\mathrm{BK}} \colon \frac{D_{\mathrm{dR}}(V)}{\mathrm{Fil}^0 D_{\mathrm{dR}}(V)} \longrightarrow H^1_f(\mathbb{Q}_p, V),$$

其核是 $D_{\mathrm{cris}}(V)^{\varphi=1} / V^{G_{\mathbb{Q}_p}}$，当 $V$ 在 $p$ 处晶体且 $1$ 不是 $\varphi$ 在 $D_{\mathrm{cris}}(V)$ 上的本征值时，它直接是**同构**！

为什么它叫“指数映射”？看下面两个最透明的原型：

**原型一：乘法群 $V = \mathbb{Q}_p(1)$**。此时 $D_{\mathrm{dR}}(\mathbb{Q}_p(1)) / \mathrm{Fil}^0 = \mathbb{Q}_p$，而 $H^1_f(\mathbb{Q}_p, \mathbb{Q}_p(1)) = \mathbb{Z}_p^\times \otimes_{\mathbb{Z}_p} \mathbb{Q}_p$（局部单位的 $p$-进 Kummer 像！）。此时 $\exp_{\mathrm{BK}}$ 恰好就是经典的 **$p$-进指数函数**

$$\exp_p(z) = \sum_{n=0}^{\infty} \frac{z^n}{n!}$$

（在足够靠近 $0$ 的格 $p^m\mathbb{Z}_p$ 上收敛，映入 $1 + p^m\mathbb{Z}_p \subset \mathbb{Z}_p^\times$），把切空间 $\mathbb{Q}_p$ 映进局部单位群！

**原型二：椭圆曲线 $V = V_p(E) = T_p(E)\otimes_{\mathbb{Z}_p}\mathbb{Q}_p$**（对照[代数几何第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)）。此时切空间为 $D_{\mathrm{dR}}(V_p(E))/\mathrm{Fil}^0 \cong \operatorname{Lie}(E/\mathbb{Q}_p) \cong \mathbb{Q}_p$，而 $H^1_f(\mathbb{Q}_p, V_p(E)) \cong E(\mathbb{Q}_p)\otimes_{\mathbb{Z}}\mathbb{Q}_p$（局部有理点的 Kummer 像！）。此时 $\exp_{\mathrm{BK}}$ 恰好就是**形式群指数映射 $\exp_{\hat{E}}$** 与 Kummer 映射 $\delta$ 的复合：

$$\operatorname{Lie}(E/\mathbb{Q}_p) \xrightarrow{\;\exp_{\hat{E}}\;} \hat{E}(p\mathbb{Z}_p) \hookrightarrow E(\mathbb{Q}_p) \xrightarrow{\;\delta\;} H^1_f(\mathbb{Q}_p, V_p(E)).$$

这一下就打通了“高冷的 $p$-进 Hodge 理论”与“手算幂级数的形式群”之间的任督二脉！

| 素点类型 | 局部条件 $H^1_f(\mathbb{Q}_v, V)$ 的定义 | 原型 $V = \mathbb{Q}_\ell(1)$ | 原型 $V = V_\ell(E)$ |
| :--- | :--- | :--- | :--- |
| 有限异特征 $p \neq \ell$ | $\ker\big(H^1(G_{\mathbb{Q}_p}, V) \to H^1(I_p, V)\big)$ | $\mathbb{Z}_p^\times \otimes \mathbb{Q}_\ell = 0$（对 $\ell \neq p$） | $E(\mathbb{Q}_p) \otimes \mathbb{Q}_\ell = 0$（有限群） |
| 有限同特征 $p = \ell$ | $\ker\big(H^1(G_{\mathbb{Q}_p}, V) \to H^1(G_{\mathbb{Q}_p}, V \otimes B_{\mathrm{cris}})\big)$ | $\mathbb{Z}_p^\times \otimes \mathbb{Q}_p$（1 维） | $E(\mathbb{Q}_p) \otimes \mathbb{Q}_p$（1 维） |
| 无穷远位 $v = \infty$ | $H^1(\operatorname{Gal}(\mathbb{C}/\mathbb{R}), V) = 0$（$\mathbb{Q}_\ell$-系数） | $0$ | $0$ |

（注：对 $p \neq \ell$，$E(\mathbb{Q}_p)$ 含有与 $\mathbb{Z}_p$ 同构的有限指数开子群，它是 pro-$p$ 群，所以 $\otimes_{\mathbb{Z}} \mathbb{Q}_\ell$ 精确归零！而对 $p = \ell$，它恰保留 1 维。）

### 3.4 全局 Selmer 群与广义 Shafarevich–Tate 群 $\text{Ш}(M)$

把全部素点的局部条件拼在一起，就得到全局 **Bloch–Kato Selmer 群**：

$$H^1_f(\mathbb{Q}, V) := \ker\!\left(H^1(G_{\mathbb{Q}}, V) \longrightarrow \prod_{p} \frac{H^1(G_{\mathbb{Q}_p}, V)}{H^1_f(\mathbb{Q}_p, V)}\right).$$

为了追回整数/有理数精度，取 Galois 稳定的 $\mathbb{Z}_\ell$-格 $T \subset V$，考虑短正合列 $0 \to T \to V \to V/T \to 0$，并在每个 $p$ 处定义 $H^1_f(\mathbb{Q}_p, V/T)$ 为 $H^1_f(\mathbb{Q}_p, V)$ 在 $H^1(G_{\mathbb{Q}_p}, V/T)$ 中的像（类似地，$H^1_f(\mathbb{Q}_p, T)$ 是它的原像）。于是得到整系数 Selmer 群 $H^1_f(\mathbb{Q}, T)$ 与可除系数 Selmer 群 $H^1_f(\mathbb{Q}, V/T)$。

注意到来自 $H^1_f(\mathbb{Q}, V)$ 的像构成 $H^1_f(\mathbb{Q}, V/T)$ 的最大可除子群（同构于 $(\mathbb{Q}_\ell/\mathbb{Z}_\ell)^r$，其中 $r = \dim_{\mathbb{Q}_\ell} H^1_f(\mathbb{Q}, V)$）。把它商掉，我们就得到了**广义 Shafarevich–Tate 群**的 $\ell$-进主部：

$$\boxed{\;\text{Ш}(M)[\ell^\infty] := H^1_f(\mathbb{Q}, V/T) \big/ \bigl(H^1_f(\mathbb{Q}, V) \otimes \mathbb{Q}_\ell/\mathbb{Z}_\ell\bigr).\;}$$

（这里 $H^1_f(\mathbb{Q}, V) \otimes \mathbb{Q}_\ell/\mathbb{Z}_\ell$ 指 $H^1_f(\mathbb{Q}, V) \to H^1_f(\mathbb{Q}, V/T)$ 的像。）

**立刻验算两个老朋友！**

**1.** **椭圆曲线 $M = h^1(E)(1)$**：取 $T = T_\ell E$，$V = V_\ell E$，则 $V/T \cong E[\ell^\infty]$。经典 Kummer 短正合列

$$0 \longrightarrow E(\mathbb{Q}) \otimes \mathbb{Q}_\ell/\mathbb{Z}_\ell \longrightarrow \operatorname{Sel}_{\ell^\infty}(E/\mathbb{Q}) \longrightarrow \text{Ш}(E/\mathbb{Q})[\ell^\infty] \longrightarrow 0$$

中的 $\operatorname{Sel}_{\ell^\infty}(E/\mathbb{Q})$ 正是 $H^1_f(\mathbb{Q}, E[\ell^\infty])$！当 $\text{Ш}(E/\mathbb{Q})[\ell^\infty]$ 有限时，$H^1_f(\mathbb{Q}, V_\ell E) \cong E(\mathbb{Q})\otimes\mathbb{Q}_\ell$，因此商群恰好还原 **$\text{Ш}(E/\mathbb{Q})[\ell^\infty]$**！

**2.** **数域的理想类群 $M = \mathbf{1}_K(1)$ 或 $\mathbf{1}_K(0)$**：

取 $M = \mathbf{1}_K(1)$，则 $T = \mathbb{Z}_\ell(1)$、$V/T = \mu_{\ell^\infty}$。对 $\mathcal{O}_K$ 的 Kummer 序列给出

$$0 \longrightarrow \mathcal{O}_K^\times \otimes \mathbb{Q}_\ell/\mathbb{Z}_\ell \longrightarrow H^1_f(K, \mu_{\ell^\infty}) \longrightarrow \operatorname{Cl}(K)[\ell^\infty] \longrightarrow 0.$$

因 $H^1_f(K, \mathbb{Q}_\ell(1)) = \mathcal{O}_K^\times \otimes \mathbb{Q}_\ell$，商群精确给出 **$\operatorname{Cl}(K)[\ell^\infty]$**！若取 Kummer 对偶 $M = \mathbf{1}_K(0)$（$T = \mathbb{Z}_\ell$、$V/T = \mathbb{Q}_\ell/\mathbb{Z}_\ell$），则 $H^1_f(K, \mathbb{Q}_\ell) = 0$，而 $H^1_f(K, \mathbb{Q}_\ell/\mathbb{Z}_\ell) = \operatorname{Hom}_{\mathrm{cont}}(G_K^{\mathrm{unr}}, \mathbb{Q}_\ell/\mathbb{Z}_\ell) = \operatorname{Cl}(K)^\vee[\ell^\infty]$（Hilbert 类域理论！），与 $\operatorname{Cl}(K)[\ell^\infty]$ 同阶（即 $h_K$ 的 $\ell$-部分）。

**惊喜发现**：理想类群 $\operatorname{Cl}(K)$ 就是 0 维数域动机的 Shafarevich–Tate 群！这把[第 10 章](./10-elliptic-curves-bsd-conjecture.md)里“$h_K$ 与 $\lvert\text{Ш}(E)\rvert$ 并排站”的直觉彻底升华为定理。

---

## 4. 为什么又叫 Tamagawa 数猜想？

### 4.1 古典代数群的 Tamagawa 数

在[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)里，我们把所有地方域拼成阿代尔环 $\mathbb{A}_{\mathbb{Q}} = \mathbb{R} \times \prod'_p \mathbb{Q}_p$。对定义在 $\mathbb{Q}$ 上的线性代数群 $G$（例如 $\mathrm{SL}_n$、$\mathrm{SO}_q$、$\mathbb{G}_m$），选一个定义在 $\mathbb{Q}$ 上的非零左不变最高次微分形式 $\omega$，它就在每个素点 $v$ 诱导一个局部 Haar 测度 $\mu_{\omega, v}$。把这些测度乘起来（必要时插入收敛因子 $\lambda_p^{-1}$）：

$$\mu_{\mathrm{Tam}} = \mu_{\omega, \infty} \times \prod_{p} \big(\lambda_p^{-1}\mu_{\omega, p}\big).$$

由**乘积公式** $\prod_v \lvert a\rvert_v = 1$（$a \in \mathbb{Q}^\times$），若把 $\omega$ 换成 $a\omega$，总测度完全不变！于是商空间的体积——即**古典 Tamagawa 数**

$$\tau(G) := \mu_{\mathrm{Tam}}\!\big(G(\mathbb{Q}) \backslash G(\mathbb{A}_{\mathbb{Q}})\big)$$

是一个不依赖任何辅助选择的纯算术不变量！André Weil 的著名猜想（后由 Langlands、Lai、Kottwitz 完全证明）指出：对于任意单连通半单代数群 $G$（如 $\mathrm{SL}_n$、$\mathrm{Sp}_{2g}$、$\mathrm{Spin}_n$），

$$\tau(G) = 1!$$

（而对于非单连通的 $\mathrm{SO}_n$，$n \ge 3$，有 $\tau(\mathrm{SO}_n) = \lvert\pi_1(\mathrm{SO}_n)\rvert = 2$；对于乘法群 $\mathbb{G}_m$，收敛因子恰是 $(1-p^{-1})^{-1} = L_p(\mathbf{1}(1), 0)$，余体积的有限部分直接算出类数与调节子！）

### 4.2 动机的 Tamagawa 测度：每一个素点的体积如何定标？

Bloch 与 Kato 把这套“全局体积 = $1$”的阿代尔哲学，大胆搬到了纯动机 $M$ 的切空间 $A(M) := D_{\mathrm{dR}}(M) / \mathrm{Fil}^0 D_{\mathrm{dR}}(M)$（的阿代尔点群 $A_{\mathbb{A}} = A(\mathbb{R}) \times \prod'_p H^1_f(\mathbb{Q}_p, T)$）上！

**1.** **切空间上的参考微分形式 $\omega$**：在 $A(M)$ 的行列式线上选定一个 $\mathbb{Q}$-基（即 $\mathbb{Z}$-格基）$\omega$。它同时在 $\mathbb{R}$ 和每个 $\mathbb{Q}_p$ 上定出一把 Haar 测度标尺。

**2.** **无穷远位 $v = \infty$**：对比 $\omega$ 诱导的测度与由 Betti 整格 $H_B(M)^+$ 及动机上同调格 $H^1_f(\mathbb{Q}, M)$ 定出的测度——两把标尺的换算系数恰恰是 **Deligne 周期 $\Omega(M)$ 与 Beilinson 调节子 $R(M)$**！（乘上 $L^*(M,0)^{-1}$ 后，整个无穷远余体积恰好贡献 $\frac{\Omega(M) R(M)}{L^*(M,0)}$。）

**3.** **有限素点 $p$**：用 Bloch–Kato 指数映射 $\exp_{\mathrm{BK}}$ 把 $\omega$ 诱导的切空间测度推前到 $H^1_f(\mathbb{Q}_p, T)$ 上，并乘上**局部欧拉因子 $L_p(M, 0)$** 作为收敛因子（正是 $\tau(\mathbb{G}_m)$ 的直接推广！）。对几乎所有好约化素数 $p$，理论计算保证局部体积恰好等于

$$\mu_p\big(H^1_f(\mathbb{Q}_p, T)\big) = \frac{\lvert\widetilde{M}(\mathbb{F}_p)\rvert}{p^{\dim A(M)}} = L_p(M, 0)^{-1},$$

于是乘以收敛因子后**精确等于 $1$**！而在少数坏约化素数（或 $p$ 处整格失配）处，这一体积与 $L_p(M, 0)^{-1}$ 的比值正是**局部 Tamagawa 数 $c_p(M)$**：

$$c_p(M) := \frac{\mu_p\big(H^1_f(\mathbb{Q}_p, T)\big)}{L_p(M, 0)^{-1}} = L_p(M, 0) \cdot \mu_p\big(H^1_f(\mathbb{Q}_p, T)\big).$$

（对椭圆曲线 $E$，这个比值严格等于 Néron 模型的连通分支群阶 $[E(\mathbb{Q}_p) \colon E_0(\mathbb{Q}_p)]$，也就是[第 10 章](./10-elliptic-curves-bsd-conjecture.md) BSD 公式里的局部 Tamagawa 数 $c_p$！）

**4.** **全局拼装**：把全局商群（含有理挠群与 $\text{Ш}(M)$）和所有素点的局部测度合在一起，定义动机的**Tamagawa 数 $\operatorname{Tam}(M)$**。Bloch–Kato 的 Tamagawa 数猜想只有极短的一行：

$$\boxed{\;\operatorname{Tam}(M) = 1.\;}$$

它的直观含义震耳欲聋：**在正确归一化下，动机的全局 $L$-值特殊值把所有有限素点 $p$ 的局部体积与全局算术商严丝合缝地抵消干净，既不多一个素因子 $p$，也不少一个素因子 $p$！**

---

## 5. *Post-Millennium Problem 2* 完整陈述（Kings 2003）

在 2003 年的著名综述（Guido Kings, *The Bloch–Kato conjecture on special values of L-functions. A survey of known results*）中，作者用动机上同调与 Bloch–Kato Selmer 群的统一语言，把这条宏伟猜想凝练为两条并行命题——这正是 John Baez 博客里 ***Post-Millennium Problem 2*** 的精确陈述。

设 $M$ 是定义在 $\mathbb{Q}$ 上的**纯动机**（例如光滑射影簇 $X/\mathbb{Q}$ 的上同调片段 $M = h^k(X)(n)$，权为 $w = k - 2n$），定义它的 **Kummer 对偶**：

$$M^*(1) := \operatorname{Hom}\big(M, \mathbf{1}(1)\big)$$

（权为 $-2 - w$）。注意在函数方程里，与 $L(M, s)$ 配对的正是 $L(M^*(1), -s)$！例如对 $M = \mathbf{1}(r)$，$L(M, s) = \zeta(s+r)$，而 $M^*(1) = \mathbf{1}(1-r)$，$L(M^*(1), -s) = \zeta(1-(s+r))$。

### 5.1 Conjecture 1.2.3：零点/极点阶数公式

> **猜想（Kings 2003, Conjecture 1.2.3）**：$L(M, s)$ 在 $s = 0$ 处的亚纯阶（零点为正，极点为负）满足
>
> $$\boxed{\;\operatorname{ord}_{s=0} L(M, s) = \dim_{\mathbb{Q}} H^1_f\big(\mathbb{Q}, M^*(1)\big) - \dim_{\mathbb{Q}} H^0\big(\mathbb{Q}, M^*(1)\big).\;}$$

> **注记**：为表达简洁，此处沿用 Kings 原文记号，把“期望与 $\ell$-进 Bloch–Kato Selmer 群 $H^1_f(\mathbb{Q}, M^*(1)_\ell)$ 在 $\text{Ш}$ 有限下维数相等的 $\mathbb{Q}$-向量空间（即整动机上同调 $H^1_{\mathcal{M}}(\mathbb{Z}, M^*(1))$）”统一写作 $H^1_f(\mathbb{Q}, M^*(1))$。特别留意第二项 **$-\dim_{\mathbb{Q}} H^0(\mathbb{Q}, M^*(1))$**——这正是处理 **$L$-函数在 $s=0$ 处有极点**时的关键修正项！

让我们立刻用 **4 个经典例子**把这条公式检验到骨髓里：

**算例 1：$M = \mathbf{1}(1)$（$\zeta(s)$ 在 $s=1$ 的单极点）**。
此时 $L(M, s) = \zeta(s+1)$，在 $s=0$ 处就是 $\zeta(1)$，已知有 **1 阶极点**（$\operatorname{ord}_{s=0} = -1$）。计算右侧：
- Kummer 对偶为 $M^*(1) = \mathbf{1}(0) = \mathbb{Q}$；
- $H^0(\mathbb{Q}, \mathbb{Q}) = \mathbb{Q}$，维数为 **$1$**；
- $H^1_f(\mathbb{Q}, \mathbb{Q}) = 0$！（**小心陷阱**：虽然全局连续同态 $\operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}, \mathbb{Q}_p) \cong \mathbb{Q}_p$ 非零——它由分圆 $\mathbb{Z}_p$-扩张贡献——但分圆扩张在 $p$ 处严重分歧且**不是晶体扩张**！加上全部素点的 $H^1_f$ 局部条件后，只剩下处处未分歧的阿贝尔扩张 $\operatorname{Hom}(\operatorname{Cl}(\mathbb{Q}), \mathbb{Q}_p) = 0$！）
- 代入公式：$0 - 1 = -1 = \operatorname{ord}_{s=0}\zeta(s+1)$！极点修正项精准命中！

**算例 2：$M = \mathbf{1}(0)$（$\zeta(s)$ 在 $s=0$ 的非零值）**。
此时 $L(M, s) = \zeta(s)$，而 $\zeta(0) = -\frac{1}{2} \neq 0$（$\operatorname{ord}_{s=0} = 0$）。右侧：
- $M^*(1) = \mathbf{1}(1) = \mathbb{Q}(1)$；
- $H^1_f(\mathbb{Q}, \mathbb{Q}(1)) = \mathbb{Z}^\times \otimes_{\mathbb{Z}} \mathbb{Q} = \{\pm 1\} \otimes \mathbb{Q} = 0$；
- $H^0(\mathbb{Q}, \mathbb{Q}(1)) = 0$（$\mathbb{Q}$ 只含有限个单位根 $\{\pm 1\}$）；
- 代入公式：$0 - 0 = 0 = \operatorname{ord}_{s=0}\zeta(s)$！

**算例 3：$M = \mathbf{1}(1-m)$，$m \ge 3$ 为奇数（负偶整数处的平凡零点）**。
此时 $L(M, s) = \zeta(s + 1 - m)$，在 $s=0$ 处为 $\zeta(1-m)$，因 $1-m = -2, -4, -6, \dots$ 是负偶整数，有**一阶平凡零点**（$\operatorname{ord}_{s=0} = 1$）。右侧：
- $M^*(1) = \mathbf{1}(m) = \mathbb{Q}(m)$；
- 由 **Borel 定理**，$H^1_f(\mathbb{Q}, \mathbb{Q}(m)) \cong K_{2m-1}(\mathbb{Z}) \otimes_{\mathbb{Z}} \mathbb{Q} \cong \mathbb{Q}$（维数为 **$1$**！对照：$m \ge 2$ 为偶数时维数为 $0$，恰对应 $\zeta(1-m) = -B_m/m \neq 0$！）；
- $H^0(\mathbb{Q}, \mathbb{Q}(m)) = 0$；
- 代入公式：$1 - 0 = 1 = \operatorname{ord}_{s=0}\zeta(s+1-m)$！

**算例 4：$M = h^1(E)(1)$（椭圆曲线 BSD 秩公式）**。
此时 $L(M, s) = L(E, s+1)$，在 $s=0$ 处即 $L(E, 1)$。由 Poincaré 对偶，椭圆曲线动机满足 **Kummer 自对偶** $M^*(1) \cong h^1(E)(1) = M$（在 $\ell$-进实现下即 $V_\ell(E)$）：
- 当 $\text{Ш}(E/\mathbb{Q})$ 有限时，$H^1_f(\mathbb{Q}, V_\ell(E)) \cong E(\mathbb{Q}) \otimes_{\mathbb{Z}} \mathbb{Q}_\ell$，维数为 $\operatorname{rank} E(\mathbb{Q})$；
- $H^0(\mathbb{Q}, V_\ell(E)) = 0$（因为 $E(\mathbb{Q})_{\mathrm{tors}}$ 有限）；
- 代入公式：$\operatorname{ord}_{s=1} L(E, s) = \operatorname{rank} E(\mathbb{Q})$！

### 5.2 Conjecture 1.2.4：首项 Laurent 系数公式（广义 BSD）

设 $r = \operatorname{ord}_{s=0} L(M, s)$，记 $L^*(M, 0) := \lim_{s \to 0} s^{-r} L(M, s)$ 为 $L(M, s)$ 在 $s=0$ 处的首项 Laurent 系数。

> **猜想（Kings 2003, Conjecture 1.2.4 / Tamagawa 数猜想等价形式）**：在适当的 $\mathbb{Z}$-整结构下，
>
> $$\boxed{\;L^*(M, 0) = \pm \dfrac{\Omega(M) \cdot R(M) \cdot \lvert\text{Ш}(M)\rvert \cdot \prod_p c_p(M)}{\lvert H^0(\mathbb{Q}, M)_{\mathrm{tors}}\rvert \cdot \lvert H^0(\mathbb{Q}, M^*(1))_{\mathrm{tors}}\rvert}.\;}$$

> **注记**：这里写为 $\lvert H^0(\mathbb{Q}, M)_{\mathrm{tors}}\rvert$ 与 $\lvert H^0(\mathbb{Q}, M^*(1))_{\mathrm{tors}}\rvert$，在严格的 $\ell$-进陈述中指的是可除系数群 $H^0(\mathbb{Q}, V/T)$ 模去其最大可除子群后的有限商之阶（乘遍所有素数 $\ell$）。当 $H^0(\mathbb{Q}, V) = 0$ 时它直接等于 $\lvert H^0(\mathbb{Q}, V/T)\rvert$（如椭圆曲线的 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert$ 或 $\mu(K)$ 的阶 $w_K$）；当 $H^0(\mathbb{Q}, V) \neq 0$（如 $M = \mathbf{1}(0)$）时，最大可除子群 $\mathbb{Q}/\mathbb{Z}$ 被商掉，剩余有限挠部阶为 $1$！

看看这个分母有多么优雅：在椭圆曲线情形 $M = h^1(E)(1)$ 下，因为 Kummer 自对偶 **$M \cong M^*(1)$**，分母上的两个因子完全相等，乘在一起恰好就是经典 BSD 公式里的 **$\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2$**！原本令人困惑的“平方”，在动机对偶下不过是 $M$ 与 $M^*(1)$ 碰巧撞了脸！

---

## 6. 大一统验算总表

把六大代表性动机并排摆在一起，逐项核对 *Post-Millennium Problem 2* 的预言与已知精确值（注意下表中不含裸竖线）：

| 动机 $M$ | 特殊值 / 首项 | 阶 $r$ | 周期与调节子 $\Omega \cdot R$ | $\text{Ш}(M)$ | 挠群分母 | 精确值验证 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $\mathbf{1}(0)$ | $\zeta(0)$ | $0$ | $1 \cdot 1$ | $1$ | $1 \cdot w_{\mathbb{Q}} = 2$ | $-\frac{1}{2}$ |
| $\mathbf{1}(1)$ | $\operatorname{Res}_{s=1}\zeta(s)$ | $-1$ | $c_\infty \cdot 1 = 2$ | $1$ | $w_{\mathbb{Q}} \cdot 1 = 2$ | $\frac{2}{2} = 1$ |
| $\mathbf{1}(2)$ | $\zeta(2)$ | $0$ | $(2\pi)^2 \cdot 1$ | $K_2(\mathbb{Z}) \cong \mathbb{Z}/2\mathbb{Z}$ | $w_2(\mathbb{Q}) \cdot w_{-1}(\mathbb{Q}) = 24 \cdot 2$ | $\frac{(2\pi)^2 \cdot 2}{24 \cdot 2} = \frac{\pi^2}{6}$ |
| $\mathbf{1}_K(0)$ | $\zeta_K^*(0)$ | $r_1 + r_2 - 1$ | $1 \cdot R_K$ | $\operatorname{Cl}(K)$（阶 $h_K$） | $1 \cdot w_K = w_K$ | $-\frac{h_K R_K}{w_K}$ |
| $h^1(E)(1)$ | $L^*(E,1)$ | $\operatorname{rank} E(\mathbb{Q})$ | $\Omega_E \cdot R_E$ | $\text{Ш}(E/\mathbb{Q})$ | $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2$ | $\frac{\Omega_E R_E \lvert\text{Ш}\rvert \prod c_p}{\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2}$ |
| 一般 $h^k(X)(n)$ | $L^*(M,0)$ | $\dim H^1_f - \dim H^0$ | $\Omega(M) \cdot R(M)$ | $\text{Ш}(M)$ | $\lvert H^0(M)_{\mathrm{tors}}\rvert \cdot \lvert H^0(M^*(1))_{\mathrm{tors}}\rvert$ | Problem 2 完整猜想 |

### 6.1 重点验算：$\mathbf{1}(2)$ 中的神秘数字 $w_2(\mathbb{Q}) = 24$

这一行最令人拍案叫绝，值得手算到底！对 $M = \mathbf{1}(2)$，考虑有限挠部

$$H^0\big(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}(2)\big) = \varinjlim_{n} \big(\mu_n^{\otimes 2}\big)^{G_{\mathbb{Q}}}.$$

元素 $\sigma \in G_{\mathbb{Q}}$ 在 $\mu_n$ 上乘以分圆特征 $\chi_{\mathrm{cyc}}(\sigma) = a \in (\mathbb{Z}/n\mathbb{Z})^\times$，因而在 $\mu_n^{\otimes 2}$ 上乘以 $a^2$。所以 $\mu_n^{\otimes 2}$ 被全体 $G_{\mathbb{Q}}$ 固定，**当且仅当** $(\mathbb{Z}/n\mathbb{Z})^\times$ 中每个元素的平方都模 $n$ 同余于 $1$！逐个素数幂检验：

- **奇素数 $p$**：$(\mathbb{Z}/p^k\mathbb{Z})^\times$ 是阶为 $(p-1)p^{k-1}$ 的循环群，其指数整除 $2$ 当且仅当 $(p-1)p^{k-1} \mid 2$，唯一解是 **$p = 3,\; k = 1$**（因子 $3$）。
- **素数 $p = 2$**：$(\mathbb{Z}/2\mathbb{Z})^\times$ 平凡、$(\mathbb{Z}/4\mathbb{Z})^\times \cong \mathbb{Z}/2\mathbb{Z}$、$(\mathbb{Z}/8\mathbb{Z})^\times \cong (\mathbb{Z}/2\mathbb{Z})^2$，所有元素平方均为 $1$；但对 $k \ge 4$，$3^2 = 9 \not\equiv 1 \pmod{16}$。故最大 $2$-幂是 **$2^3 = 8$**。

两者相乘，精确给出

$$\lvert H^0\big(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}(2)\big)\rvert = w_2(\mathbb{Q}) = 8 \times 3 = 24!$$

另一方面，对 $M^*(1) = \mathbf{1}(-1)$，要求 $a^{-1} \equiv 1 \pmod{n}$ 对所有 $a \in (\mathbb{Z}/n\mathbb{Z})^\times$ 成立，最大解是 $n = 2$（即 $w_{-1}(\mathbb{Q}) = 2$）。而 $\mathbb{Q}(2)$ 的周期是 $\Omega(\mathbf{1}(2)) = (2\pi)^2$，且 $\lvert K_2(\mathbb{Z})\rvert = 2$（由 Steinberg 符号 $\{-1,-1\}$ 生成）、$\lvert K_3(\mathbb{Z})\rvert = 48 = w_2(\mathbb{Q}) \cdot w_{-1}(\mathbb{Q})$。代入公式：

$$\zeta(2) = \frac{(2\pi)^2 \cdot 2}{24 \cdot 2} = \frac{(2\pi)^2}{24} = \frac{\pi^2}{6}!$$

再通过函数方程 $\pi^{-s/2}\Gamma(s/2)\zeta(s) = \pi^{-(1-s)/2}\Gamma((1-s)/2)\zeta(1-s)$ 在 $s=2$ 处转换，左侧为 $\pi^{-1}\cdot 1 \cdot \frac{\pi^2}{6} = \frac{\pi}{6}$，右侧为 $\pi^{1/2}(-2\pi^{1/2})\zeta(-1) = -2\pi\zeta(-1)$，立刻对照出 $\zeta(-1) = -\frac{1}{12} = -\frac{1}{w_2(\mathbb{Q})/2}$！

> **注记（关于一般偶数 $r = 2k$ 与 $2$-进精细度）**：对所有偶数 $r = 2k \ge 2$，取 $\Omega(\mathbf{1}(r)) = \frac{(2\pi)^r}{(r-1)!}$，Euler 公式给出 $\frac{\zeta(r)}{\Omega(\mathbf{1}(r))} = \frac{\lvert B_r\rvert}{2r}$。对 $r = 2, 4, 6, 8$，分子 $\lvert B_r\rvert$ 的分子部分都是 $1$，分母精确等于 $w_r(\mathbb{Q})$（如 $r=4$ 时 $\frac{(2\pi)^4/6}{240} = \frac{\pi^4}{90} = \zeta(4)$）！直到 **$r = 12$**，$B_{12} = -\frac{691}{2730}$ 的分子突然冒出非正则素数 **$691$**，这个多出来的 $691$ 正被广义 $\text{Ш}(\mathbf{1}(12))$（以及 $\mathbb{Q}(\zeta_{691})$ 的理想类群，即 Herbrand–Ribet 定理与 Iwasawa 主猜想）精确接住！另需注意，$p=2$ 处在 $\mathbb{Q}(2)$ 中存在精细的 $2$-挠配对，Bloch–Kato (1990) 定理 6.1 与 Burns–Flach (2003) 证明了对所有素数 $p$（含 $p=2$）整系数等式都无误。

### 6.2 已知进展一瞥（Kings 2003）

截至目前，完整的 Bloch–Kato 猜想依然是数论最壮阔的未解高峰，但一批里程碑成果已经验证了它的惊人真确性：
- **Tate 动机 $\mathbf{1}(r)$ 与 Dirichlet 特征**：借助 Mazur–Wiles 的 Iwasawa 主猜想、Huber–Kings 及 Burns–Greither 的工作，阿贝尔数域上的 $\mathbf{1}_K(r)$ 已在绝大多数（含所有 $p$-部分）情形下完全解决；
- **椭圆曲线 $h^1(E)(1)$**：Gross–Zagier 与 Kolyvagin（利用 Heegner 点 Euler 系统，[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)）解决了 $\operatorname{ord}_{s=1} L(E,s) \le 1$ 时的 BSD 秩公式与 $\text{Ш}$ 有限性；Rubin 用椭圆单位解决了 CM 椭圆曲线的完整 BSD（除有限素数）以及部分 $p$-部分；
- **模形式 $h^1(f)(r)$**：Kato 通过 Beilinson–Kato Euler 系统证明了大量 $L$-函数非零情形的整除性单侧界。

---

## 7. 三大后千禧年难题的总全景

把[第 9 章](./09-langlands-reciprocity-and-grh.md)与本章放在一起，John Baez 勾勒的当代算术几何宏伟蓝图已经显露出清晰的三层架构：

| 难题 | 核心对象与陈述 | 解决的核心问题 | 依赖的关键桥梁 |
| :--- | :--- | :--- | :--- |
| **Problem 1**（第 9 章） | 朗兰兹互反律 + 大黎曼猜想（GRH） | $L(M,s)$ 能否解析延拓、所有非平凡零点落在哪条临界线上 | $L(M,s) = L(s-k/2, \pi)$ 与 Godement–Jacquet |
| **Problem 2**（第 10–11 章） | Bloch–Kato / Tamagawa 数猜想（含 BSD） | 整数点 $s=0$ 处的精确零点/极点阶数与首项系数（精确到每个素数 $p$） | $p$-进 Hodge 理论、$H^1_f$、广义 $\text{Ш}(M)$、$\operatorname{Tam}(M)=1$ |
| **Problem 3**（预告） | Hodge 猜想与 Grothendieck 标准猜想 | 代数闭链能否撑起所有上同调类，确保“动机世界”本身坚不可摧 | 动机范畴的半单性与偏振正定性 |

三座高峰环环相扣：**Problem 3** 保证我们谈论的“纯动机 $M$”地基稳固；**Problem 1** 把动机 $L$-函数送进自守分析世界，锁定全平面延拓与零点分布；**Problem 2** 则重返算术整数世界，把特殊值里隐藏的每一个素因子——包括类数、挠群、Tamagawa 数与 Shafarevich–Tate 群——一滴不漏地翻译出来。

---

## 8. 小结

| 概念 | 核心公式 / 机制 | 扮演角色 |
| :--- | :--- | :--- |
| 追回有理数 | $q = \pm \prod_p p^{v_p(q)}$ | 把 Beilinson 的 $\bmod\;\mathbb{Q}^\times$ 推进到每个素数 $\ell$ |
| 异特征局部条件 | $H^1_f(\mathbb{Q}_p, V) = \ker(H^1(G_{\mathbb{Q}_p}, V)\to H^1(I_p, V))$ | 未分歧扩张类 |
| 同特征晶体条件 | $H^1_f(\mathbb{Q}_p, V) = \ker(H^1(G_{\mathbb{Q}_p}, V)\to H^1(G_{\mathbb{Q}_p}, V\otimes B_{\mathrm{cris}}))$ | $p=\ell$ 处的“好约化”扩张类，配有 $\exp_{\mathrm{BK}}$ |
| 广义 $\text{Ш}(M)$ | $H^1_f(\mathbb{Q}, V/T) / (H^1_f(\mathbb{Q}, V)\otimes \mathbb{Q}_\ell/\mathbb{Z}_\ell)$ | 统一 $\text{Ш}(E/\mathbb{Q})$ 与理想类群 $\operatorname{Cl}(K)$ |
| 动机 Tamagawa 数 | $\operatorname{Tam}(M) = 1$ | 全局商与局部体积（含 $L_p(M,0)$ 与 $c_p$）严格抵消 |
| Kings 1.2.3 & 1.2.4 | $\operatorname{ord}_{s=0} = \dim H^1_f - \dim H^0$，$L^*(M,0) = \pm\frac{\Omega R \lvert\text{Ш}\rvert \prod c_p}{\lvert H^0(M)_{\mathrm{tors}}\rvert\lvert H^0(M^*(1))_{\mathrm{tors}}\rvert}$ | *Post-Millennium Problem 2* 完整陈述 |

---

## 自检问题

**1.** 为什么 Beilinson 猜想无法解释 $\zeta(2) = \frac{\pi^2}{6}$ 中的 $\frac{1}{6}$、类数公式里的 $\frac{h_K}{w_K}$ 或 BSD 中的 $\lvert\text{Ш}(E/\mathbb{Q})\rvert$？从有理数乘法群 $\mathbb{Q}^\times$ 的素分解角度说明 Bloch–Kato 是如何解决这一困境的。

<details markdown="1"><summary>点击显示答案</summary>

Beilinson 猜想在域系数 $\mathbb{Q}$ 上表述，断言 $L^*(M,0)$ 等于周期 $\Omega(M)$ 与调节子 $R(M)$ 之积**模去 $\mathbb{Q}^\times$**。在 $\mathbb{Q}$-向量空间里选取不同基会把行列式改变一个非零有理数 $q \in \mathbb{Q}^\times$，因此 $\frac{1}{6}$、$\frac{h_K}{w_K}$ 和 $\frac{\lvert\text{Ш}\rvert\prod c_p}{\lvert E_{\mathrm{tors}}\rvert^2}$ 这类纯粹的**有理数因子**都被直接吞没在 $\bmod\;\mathbb{Q}^\times$ 的等价关系中。

要精确确定一个有理数 $q \in \mathbb{Q}^\times$（例如证明它恰好等于 $1$），由算术基本定理 $q = \pm \prod_p p^{v_p(q)}$，必须同时确定正负号 $\pm$ 以及**对每一个素数 $p$ 的 $p$-进赋值 $v_p(q)$**。Bloch–Kato 的办法是给纯动机 $M$ 选定一个 $\mathbb{Z}$-整结构，从而对每个素数 $\ell$ 得到 Galois 稳定的 $\mathbb{Z}_\ell$-格 $T \subset V = M_\ell$；利用局部条件 $H^1_f$ 与指数映射 $\exp_{\mathrm{BK}}$，逐个素数 $\ell$ 比较局部 Haar 测度体积与 $L$-值，从而精确锁死 $v_\ell(q) = 0$。当所有素数 $\ell$ 的估值都为零时，丢失的有理数就只剩 $\pm 1$ 了。$\square$

</details>

**2.** 在同特征位 $p = \ell$ 处，为什么不能沿用异特征位的未分歧条件 $\ker\big(H^1(G_{\mathbb{Q}_p}, V)\to H^1(I_p, V)\big)$？对比 Bloch–Kato 条件 $H^1_f(\mathbb{Q}_p, V) = \ker\big(H^1(G_{\mathbb{Q}_p}, V)\to H^1(G_{\mathbb{Q}_p}, V\otimes B_{\mathrm{cris}})\big)$，并以 $V = V_p(E)$ 与形式群指数 $\exp_{\hat{E}}$ 为例说明其几何意义。

<details markdown="1"><summary>点击显示答案</summary>

对于源自几何的 $\mathbb{Q}_p$-表示（例如椭圆曲线的 Tate 模 $V_p(E)$），分圆特征 $\chi_{\mathrm{cyc}}$ 或形式群的 $p$-进除法域都在 $p$ 处产生剧烈的**野生分歧**，因此惯性群 $I_p$ 对 $V_p(E)$ 的作用本身就非常非平凡。具体来说，若强行要求一个 Kummer 类 $c \in H^1(G_{\mathbb{Q}_p}, V_p(E))$ 限制到 $I_p$ 上为零，几乎所有非挠局部有理点 $P \in E(\mathbb{Q}_p)$ 对应的 Kummer 类（如形式邻域 $\hat{E}(p\mathbb{Z}_p)$ 中的点）都会被错误地排除掉，导致 $H^1_f(\mathbb{Q}_p, V_p(E))$ 丧失应有的 $1$ 维大小（而 $E(\mathbb{Q}_p)\otimes\mathbb{Q}_p$ 实际是 $1$ 维的！）。

Bloch–Kato 的晶体条件 $H^1_f(\mathbb{Q}_p, V) = \ker\big(H^1(G_{\mathbb{Q}_p}, V)\to H^1(G_{\mathbb{Q}_p}, V\otimes B_{\mathrm{cris}})\big)$ 把“在 $p$ 处未分歧”替换为“作为 $p$-进 Galois 表示是**晶体（好约化）的扩张**”。对于 $V = V_p(E)$（好约化情形），它与切空间通过 **Bloch–Kato 指数映射**相连：

$$\exp_{\mathrm{BK}} \colon \frac{D_{\mathrm{dR}}(V_p(E))}{\mathrm{Fil}^0 D_{\mathrm{dR}}(V_p(E))} \cong \operatorname{Lie}(E/\mathbb{Q}_p) \xrightarrow{\;\exp_{\hat{E}}\;} \hat{E}(p\mathbb{Z}_p) \hookrightarrow E(\mathbb{Q}_p) \xrightarrow{\;\delta\;} H^1_f(\mathbb{Q}_p, V_p(E)).$$

这恰好通过形式群指数 $\exp_{\hat{E}}$ 精确回收了 $E(\mathbb{Q}_p)\otimes\mathbb{Q}_p$ 的完整 $1$ 维空间，证明 $H^1_f$ 才是同特征位正确的“局部合法条件”。$\square$

</details>

**3.** 验证 Kings Conjecture 1.2.3 对数域动机 $M = \mathbf{1}_K(0)$（其中 $K$ 是有 $r_1$ 个实嵌入、$r_2$ 对复嵌入的代数数域）给出的 $\operatorname{ord}_{s=0}\zeta_K(s)$ 与解析函数方程算出的零点阶数完全一致。

<details markdown="1"><summary>点击显示答案</summary>

**解析侧（函数方程）**：完备化 Dedekind Zeta 函数为

$$\Lambda_K(s) = \lvert D_K\rvert^{s/2} \big(\pi^{-s/2}\Gamma(s/2)\big)^{r_1} \big(2(2\pi)^{-s}\Gamma(s)\big)^{r_2} \zeta_K(s),$$

满足 $\Lambda_K(s) = \Lambda_K(1-s)$。由[第 4 章](./04-number-fields-and-dedekind-zeta.md)与[第 10 章](./10-elliptic-curves-bsd-conjecture.md)，$\zeta_K(s)$ 在 $s=1$ 处有 **1 阶极点**，而 $\Gamma$ 因子在 $s=1$ 处全纯非零，故 $\Lambda_K(s)$ 在 $s=1$ 有 1 阶极点；由函数方程，$\Lambda_K(s)$ 在 $s=0$ 处也有 **1 阶极点**。另一方面，在 $s=0$ 处，$\Gamma(s/2)$ 与 $\Gamma(s)$ 各有一个 1 阶极点，所以总 Gamma 因子贡献了 $r_1 + r_2$ 阶极点。比较极点阶数得：

$$-1 = \operatorname{ord}_{s=0} \Lambda_K(s) = -(r_1 + r_2) + \operatorname{ord}_{s=0} \zeta_K(s) \implies \operatorname{ord}_{s=0}\zeta_K(s) = r_1 + r_2 - 1.$$

**算术侧（Conjecture 1.2.3）**：$M = \mathbf{1}_K(0) = h^0(\mathrm{Spec}\, K)$ 的 Kummer 对偶是 $M^*(1) = \mathbf{1}_K(1)$。
- $H^0(\mathbb{Q}, M^*(1)) = H^0(K, \mathbb{Q}(1)) = 0$（因为 $K$ 中只含有限个单位根 $\mu(K)$，张量 $\mathbb{Q}$ 后归零）；
- $H^1_f(\mathbb{Q}, M^*(1)) = H^1_f(K, \mathbb{Q}(1)) = \mathcal{O}_K^\times \otimes_{\mathbb{Z}} \mathbb{Q}$。由 **Dirichlet 单位定理**，代数整数环的单位群满足 $\mathcal{O}_K^\times \cong \mu(K) \times \mathbb{Z}^{r_1 + r_2 - 1}$，张量 $\mathbb{Q}$ 后的维数恰好是 $r_1 + r_2 - 1$！

于是 $\dim_{\mathbb{Q}} H^1_f - \dim_{\mathbb{Q}} H^0 = (r_1 + r_2 - 1) - 0 = r_1 + r_2 - 1$，与解析侧丝毫不差。$\square$

</details>

**4.** 类似正文对 $w_2(\mathbb{Q}) = 24$ 的推导，完整计算 $w_4(\mathbb{Q}) := \lvert H^0(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}(4))\rvert$，并利用 Euler 公式 $\zeta(4) = \frac{\pi^4}{90}$ 与 $\Omega(\mathbf{1}(4)) = \frac{(2\pi)^4}{3!}$ 验证 $\frac{\zeta(4)}{\Omega(\mathbf{1}(4))} = \frac{1}{w_4(\mathbb{Q})}$。

<details markdown="1"><summary>点击显示答案</summary>

元素 $\sigma \in G_{\mathbb{Q}}$ 在 $\mu_n^{\otimes 4}$ 上乘以 $a^4$（其中 $a = \chi_{\mathrm{cyc}}(\sigma) \in (\mathbb{Z}/n\mathbb{Z})^\times$）。因此 $\mu_n^{\otimes 4}$ 被 $G_{\mathbb{Q}}$ 平凡固定，当且仅当 $(\mathbb{Z}/n\mathbb{Z})^\times$ 的群指数整除 $4$。逐个素数幂检验：

- **奇素数 $p$**：$(\mathbb{Z}/p^k\mathbb{Z})^\times$ 是阶为 $(p-1)p^{k-1}$ 的循环群，要求 $(p-1)p^{k-1} \mid 4$。可能的素数满足 $(p-1) \mid 4$，即 $p-1 \in \{1, 2, 4\}$，对应 **$p \in \{2, 3, 5\}$**：
  - 对 $p = 3$：$(3-1)\cdot 3^{k-1} = 2\cdot 3^{k-1} \mid 4 \implies k = 1$（最大因子 **$3$**）；
  - 对 $p = 5$：$(5-1)\cdot 5^{k-1} = 4\cdot 5^{k-1} \mid 4 \implies k = 1$（最大因子 **$5$**）。
- **素数 $p = 2$**：$(\mathbb{Z}/2^k\mathbb{Z})^\times$ 的指数在 $k=1,2,3,4$ 时分别为 $1, 2, 2, 4$（因为 $(\mathbb{Z}/16\mathbb{Z})^\times \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/4\mathbb{Z}$），而 $k = 5$ 时指数为 $8 \nmid 4$。故最大因子是 **$2^4 = 16$**。

三者相乘得：

$$w_4(\mathbb{Q}) = 16 \times 3 \times 5 = 240!$$

（检验：$w_4(\mathbb{Q})$ 也恰好是 $\zeta(-3) = -B_4/4 = 1/120$ 的分母的两倍：$2 \times 120 = 240$！）

再计算周期比值：$\Omega(\mathbf{1}(4)) = \frac{(2\pi)^4}{3!} = \frac{16\pi^4}{6} = \frac{8\pi^4}{3}$，代入 $\zeta(4) = \frac{\pi^4}{90}$：

$$\frac{\zeta(4)}{\Omega(\mathbf{1}(4))} = \frac{\pi^4/90}{8\pi^4/3} = \frac{3}{720} = \frac{1}{240} = \frac{1}{w_4(\mathbb{Q})}!$$

精确吻合。$\square$

</details>

**5.** 已知 $M = \mathbf{1}(1)$ 对应 $\zeta(s+1)$ 在 $s=0$ 处的一阶极点，且 $\operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}, \mathbb{Q}_p) \cong \mathbb{Q}_p$ 是 $1$ 维的（非零）。请明确指出：在验算 Conjecture 1.2.3 时，究竟是哪一条局部条件把这 $1$ 维的同态空间杀成 $0$，从而避免得出“$1 - 1 = 0$”的错误结论？

<details markdown="1"><summary>点击显示答案</summary>

对于平凡表示 $V = \mathbb{Q}_p$，确实有 $H^1(G_{\mathbb{Q}}, \mathbb{Q}_p) = \operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}, \mathbb{Q}_p) = \operatorname{Hom}_{\mathrm{cont}}(G_{\mathbb{Q}}^{\mathrm{ab}}, \mathbb{Q}_p)$。由 Kronecker–Weber 定理，$G_{\mathbb{Q}}^{\mathrm{ab}} \cong \widehat{\mathbb{Z}}^\times \cong \prod_\ell \mathbb{Z}_\ell^\times$。注意到 $\mathbb{Z}_p^\times$ 含有与 $\mathbb{Z}_p$ 同构的有限指数子群（即 $1+p\mathbb{Z}_p$ 对奇素数 $p$，或 $1+4\mathbb{Z}_2$ 对 $p=2$），所以存在非零连续同态 $\psi_{\mathrm{cyc}}\colon G_{\mathbb{Q}} \to \mathbb{Z}_p^\times \to \mathbb{Q}_p$（对应**分圆 $\mathbb{Z}_p$-扩张 $\mathbb{Q}_\infty/\mathbb{Q}$**），故全局 $H^1(G_{\mathbb{Q}}, \mathbb{Q}_p)$ 确实是 **$1$ 维**的！

杀死 $\psi_{\mathrm{cyc}}$ 的，正是同特征位 $p = \ell$ 处的 **Bloch–Kato 晶体局部条件**（等价地，在 $\mathbb{Q}_p$ 处要求该类对应于“未分歧扩张”）：
- 对任意异特征素数 $q \neq p$，$\psi_{\mathrm{cyc}}$ 在 $q$ 处已经未分歧（$\mathbb{Q}_\infty/\mathbb{Q}$ 只在 $p$ 处分歧）；
- 但在同特征素数 $p$ 处，由 $p$-进 Hodge 理论计算可知，对于平凡表示 $V = \mathbb{Q}_p$，有 $D_{\mathrm{dR}}(\mathbb{Q}_p)/\mathrm{Fil}^0 D_{\mathrm{dR}}(\mathbb{Q}_p) = 0$，且 $H^1_f(\mathbb{Q}_p, \mathbb{Q}_p) = \ker\big(H^1(G_{\mathbb{Q}_p}, \mathbb{Q}_p) \to H^1(G_{\mathbb{Q}_p}, B_{\mathrm{cris}})\big)$ 精确等于**未分歧同态** $H^1_{\mathrm{ur}}(G_{\mathbb{Q}_p}, \mathbb{Q}_p) = \operatorname{Hom}(G_{\mathbb{Q}_p}/I_p, \mathbb{Q}_p)$！
- 然而 $\psi_{\mathrm{cyc}}$ 在 $I_p$ 上映射非平凡（分圆 $\mathbb{Z}_p$-扩张在 $p$ 处完全分歧！），因此它**不在 $H^1_f(\mathbb{Q}_p, \mathbb{Q}_p)$ 中**。

于是满足全部局部条件的全局类必须**在包括 $p$ 在内的所有有限素数处都未分歧**，即

$$H^1_f(\mathbb{Q}, \mathbb{Q}_p) = \operatorname{Hom}\big(\operatorname{Gal}(H_{\mathbb{Q}}/\mathbb{Q}), \mathbb{Q}_p\big) = \operatorname{Hom}\big(\operatorname{Cl}(\mathbb{Q}), \mathbb{Q}_p\big) = 0,$$

因为 $\mathbb{Z}$ 是主理想整环，理想类群 $\operatorname{Cl}(\mathbb{Q})$ 平凡！代回 Conjecture 1.2.3 即得 $0 - 1 = -1 = \operatorname{ord}_{s=0}\zeta(s+1)$。$\square$

</details>

## 参考

- G. Kings, *The Bloch–Kato conjecture on special values of L-functions. A survey of known results*, J. Théor. Nombres Bordeaux 15 (2003), 179–198（Baez 博客直接引用综述；Conjectures 1.2.3 & 1.2.4 与主要已知结果总览）.
- S. Bloch & K. Kato, *L-functions and Tamagawa numbers of motives*, in *The Grothendieck Festschrift*, Vol. I, Progr. Math. 86, Birkhäuser (1990), 333–400（$H^1_f$、Bloch–Kato 指数映射、动机 Tamagawa 数与 $\mathbb{Q}(r)$ 验算的奠基原论文）.
- J.-M. Fontaine & B. Perrin-Riou, *Autour des conjectures de Bloch et Kato: cohomologie galoisienne et valeurs de fonctions L*, in *Motives*, Proc. Sympos. Pure Math. 55, Part 1, AMS (1994), 599–706（系统的 $p$-进 Hodge 理论、Tamagawa 数公式与广义 BSD 表述）.
- D. Burns & M. Flach, *Tamagawa numbers for motives with (non-commutative) coefficients*, Doc. Math. 6 (2001), 501–570 & Part II, Amer. J. Math. 125 (2003), 475–512（等变 Tamagawa 数猜想及 $\mathbb{Q}(r)$ 的完整 $2$-进验证）.
- J. Neukirch, A. Schmidt, K. Wingberg, *Cohomology of Number Fields*, 2nd ed., Springer (2008), Ch. VIII & XI.
- 本仓库相关章节：[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统入门](./05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 9 章 朗兰兹互反律、大黎曼猜想与函子性](./09-langlands-reciprocity-and-grh.md)、[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[代数几何第 2s 章 CM 椭圆曲线与形式群](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)、[代数几何第 8 章 动机上同调与 Beilinson 猜想](../../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)。
