# 局部朗兰兹对应、Weil–Deligne 表示、Arthur 参数与 $\lambda=1/4$ Maass 波形

> **路线图位置**：数论与自守形式 · 第五篇（模形式、谱理论与自守表示）· 第 8s 章
> **前置知识**：[第 5 章 伽罗瓦表示与 Artin $L$-函数](./05-galois-representations-artin-l-functions.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 7 章 模形式、Hecke 算子与椭圆曲线的模性](./07-modular-forms-and-modularity.md)、[第 8 章 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示与自守 $L$-函数](./08-cuspidal-automorphic-representations.md)、[第 17 章 代数数论深化：Dedekind 整环、分歧理论、局部域与单位定理](./17-dedekind-domains-ramification-local-fields.md)、[第 18 章 局部与全局类域论及 Chebotarev 密度定理](./18-class-field-theory-chebotarev.md)、[第 21 章 Maass 波形、双曲谱理论与迹公式](./21-maass-forms-spectral-theory-trace-formula.md)、[第 22 章 椭圆曲线算术进阶](./22-elliptic-curves-arithmetic-advanced.md)
> **学习目标**：把[第 8 章](./08-cuspidal-automorphic-representations.md)的未分歧 Satake 参数图像全面推进到**分歧素点**与**阿基米德位**；掌握局部 Weil 群 $W_F$、Grothendieck $\ell$-进单值定理与 **Weil–Deligne 表示 $(r, N)$**（含椭圆曲线好约化与分裂乘性约化 Tate 曲线的完整显式计算）；掌握 $\mathrm{GL}_n(F)$ 光滑容许表示的 **Bernstein–Zelevinsky 线段分类**与 **$\mathrm{GL}_n(F)$ 局部朗兰兹对应（LLC）**；理解广义 Ramanujan 缓增性、**Arthur 参数**如何借助 Arthur $\mathrm{SL}_2(\mathbb{C})$ 精确刻画非缓增谱，以及由对称幂自守性推出 **Sato–Tate 分布律**的完整逻辑链；最后打通 **$\lambda=1/4$ Maass 尖点波形**与**偶二维 Artin 表示**的深层对应。

---

## 1. 一句话总结

**在每个分歧局部素位 $v$，Grothendieck 单值定理把 $\ell$-进伽罗瓦表示压缩成复线性代数对象——Weil–Deligne 表示 $(r, N)$，而局部朗兰兹对应将其与 $\mathrm{GL}_n(F_v)$ 的不可约光滑表示精确双射；在此基础上，Arthur 参数用额外的 $\mathrm{SL}_2(\mathbb{C})$ 标尺系统量化非缓增性，对称幂自守性驱动 Sato–Tate 分布律，而 $\lambda=1/4$ Maass 尖点波形则成为补全二维 Artin 互反律最后一块拼图的非全纯试金石。**

---

## 2. 分歧素点的语言：局部 Weil 群 $W_F$ 与 Weil–Deligne 表示

在[第 8 章](./08-cuspidal-automorphic-representations.md)中，Flath 定理把 $\mathrm{GL}_n(\mathbb{A}_K)$ 的尖点自守表示分解为 $\pi \cong \bigotimes'_v \pi_v$，而在几乎所有有限素位 $v \notin S$（未分歧位），Satake 同构把 $\pi_v$ 简单地编码为 $\mathrm{GL}_n(\mathbb{C})$ 中的一组半单共轭类 $A_{\pi_v} \sim \operatorname{diag}(\alpha_{v,1}, \dots, \alpha_{v,n})$。

然而，真正携带最丰富算术信息（椭圆曲线的坏约化、模形式的水平 $N$、导子与根数 $\varepsilon(1/2, \pi)$、甚至 BSD 猜想中的局部 Tamagawa 数）的，恰恰是那有限个**分歧素位 $v \in S$**！在 $v \in S$ 处：
- 自守侧的 $\pi_v$ 不再有 $\mathrm{GL}_n(\mathcal{O}_{F_v})$-不变非零向量，Satake 参数完全失效；
- 伽罗瓦侧的 $\rho|_{G_{F_v}}$ 在惰性群 $I_{F_v}$ 上不再平凡，甚至像无限（对 $\ell$-进表示而言）！

我们需要一套在分歧素位上照样精确运作、且完全摆脱辅助素数 $\ell$ 选择的**复表示论语言**——这就是 **Weil 群**与 **Weil–Deligne 表示**。

### 2.1 局部 Weil 群 $W_F$ 与范数特征 $\lVert\cdot\rVert$

设 $F$ 是特征 $0$ 的非阿基米德局部域（即 $\mathbb{Q}_p$ 的有限扩张），整数环为 $\mathcal{O}_F$，极大理想为 $\mathfrak{p}_F = (\varpi_F)$（$\varpi_F$ 为一致化元），剩余域为 $k_F = \mathcal{O}_F/\mathfrak{p}_F \cong \mathbb{F}_q$（$q = p^f$）。固定代数闭包 $\bar F$，记绝对伽罗瓦群为 $G_F = \operatorname{Gal}(\bar F/F)$，其惰性子群为 $I_F$（见[第 17 章](./17-dedekind-domains-ramification-local-fields.md)）。我们有经典短正合列：

$$1 \longrightarrow I_F \longrightarrow G_F \xrightarrow{\;\pi\;} \operatorname{Gal}(\bar k_F / k_F) \cong \widehat{\mathbb{Z}} \longrightarrow 1.$$

> **Frobenius 约定说明（务必留意）**：在[第 5 章](./05-galois-representations-artin-l-functions.md)与[第 18 章](./18-class-field-theory-chebotarev.md)中，我们以**算术 Frobenius** $\phi_q\colon x \mapsto x^q$ 为主。在局部朗兰兹对应、Deligne（1973）、Tate（1979 Corvallis）与平展上同调的标准体系中，则统一采用**几何 Frobenius** $\mathrm{Frob}_F := \phi_q^{-1}$（即 $x \mapsto x^{q^{-1}}$）。下文全程固定采用**几何 Frobenius**，并显式标明每一次归一化换算。

将 $\operatorname{Gal}(\bar k_F / k_F) \cong \widehat{\mathbb{Z}}$ 的典范生成元 $1$ 固定对应于几何 Frobenius $\mathrm{Frob}_F$，于是 $\mathbb{Z} = \langle \mathrm{Frob}_F \rangle \subset \widehat{\mathbb{Z}}$ 成为稠密子群。

**定义（局部 Weil 群）**：局部域 $F$ 的 **Weil 群（Weil group）** $W_F \subset G_F$ 定义为 $\mathbb{Z}$ 在满射 $\pi\colon G_F \twoheadrightarrow \widehat{\mathbb{Z}}$ 下的原像：

$$\boxed{\;W_F := \pi^{-1}\bigl(\langle \mathrm{Frob}_F \rangle\bigr) \subset G_F,\qquad 1 \longrightarrow I_F \longrightarrow W_F \xrightarrow{\;\deg\;} \mathbb{Z} \longrightarrow 1.\;}$$

赋予 $W_F$ 局部紧致拓扑，使 $I_F$ 带着原来的投射有限拓扑成为 $W_F$ 的**开子群**（从而商群 $W_F/I_F \cong \mathbb{Z}$ 带有**离散拓扑**！）。

**为什么要把 $G_F$ 换成 $W_F$？**
因为 $G_F$ 是紧致的投射有限群，任何连续复表示 $G_F \to \mathrm{GL}_n(\mathbb{C})$ 必须经过某个有限商群，故 $\mathrm{Frob}_F$ 的像只能是有限阶矩阵（所有特征值皆为单位根）——它甚至装不下最简单的未分歧特征 $x \mapsto \lvert x \rvert_F^s$（$s \in \mathbb{C}$）！把 $\widehat{\mathbb{Z}}$ 替换成离散的 $\mathbb{Z}$ 后，只要表示在 $I_F$ 的某个开子群上平凡，几何 Frobenius 提升 $\Phi \in W_F$（满足 $\deg(\Phi) = 1$）就可以映到 $\mathrm{GL}_n(\mathbb{C})$ 中**任意**可逆矩阵，从而把所有 Satake 参数与复平移 $\lvert\cdot\rvert_F^s$ 一网打尽！

**定义（范数特征）**：$W_F$ 上的**范数特征（norm character）** $\lVert\cdot\rVert\colon W_F \to q^{\mathbb{Z}} \subset \mathbb{C}^\times$ 定义为

$$\boxed{\;\lVert w \rVert := q^{-\deg(w)} \qquad \bigl(\text{即 } \lVert I_F \rVert = 1,\;\; \lVert \Phi \rVert = q^{-1} \text{ 对任意几何 Frobenius 提升 } \Phi\bigr).\;}$$

在几何 Frobenius 归一化下，局部类域论（[第 18 章](./18-class-field-theory-chebotarev.md)）的局部 Artin 互反映射 $\operatorname{Art}_F\colon F^\times \xrightarrow{\;\sim\;} W_F^{\mathrm{ab}}$ 将一致化元 $\varpi_F$ 映到几何 Frobenius 提升，此时两个范数严丝合缝地重合：

$$\lVert \operatorname{Art}_F(x) \rVert = \lvert x \rvert_F \qquad (\forall\, x \in F^\times,\;\; \lvert \varpi_F \rvert_F = q^{-1})!$$

### 2.2 Grothendieck $\ell$-进单值定理（$\ell \neq p$）与 Weil–Deligne 表示

现在考虑一个来自代数几何的连续 $\ell$-进伽罗瓦表示 $\rho\colon G_F \to \mathrm{GL}(V)$（其中 $\ell \neq p$，$V$ 是 $n$ 维 $\mathbb{Q}_\ell$-向量空间）。为什么它在 $I_F$ 上的作用不像复表示那样必然具有有限像？以 Tate 椭圆曲线为例（下节详算），$I_F$ 的像可以是无穷循环群 $\mathbb{Z}_\ell$，以幂幺矩阵 $\begin{pmatrix} 1 & t_\ell(\sigma) \\ 0 & 1 \end{pmatrix}$ 作用！

奇迹在于：**幂幺作用是唯一可能出现的无限像！**

**定理（Grothendieck $\ell$-进单值定理，1972）**：设 $\ell \neq p$，$\rho\colon G_F \to \mathrm{GL}_n(\mathbb{Q}_\ell)$ 是任意连续表示。则存在惰性群 $I_F$ 的一个**有限指标开子群** $I'_F \subset I_F$，使得 $\rho(I'_F)$ 由**幂幺矩阵**组成。

**证明骨架（三步看清本质）**：

**1. 消去野惰性**：回忆[第 17 章](./17-dedekind-domains-ramification-local-fields.md)，野惰性子群 $P_F \triangleleft I_F$ 是投射有限 $p$-群。由于 $\mathrm{GL}_n(\mathbb{Q}_\ell)$ 含有一个由 $1 + \ell M_n(\mathbb{Z}_\ell)$ 给出的开 pro-$\ell$ 子群（而 $\ell \neq p$，pro-$\ell$ 群里没有任何非平凡 $p$-幂阶元！），连续同态 $\rho$ 必将 $P_F$ 的一个开子群映到 $1$，即 $\rho(P_F)$ 必为**有限群**！

**2. 压缩到驯顺惰性的 $\ell$-部**：取开子群 $I''_F \subset I_F$ 使得 $\rho(P_F \cap I''_F) = \{1\}$，则 $\rho|_{I''_F}$ 通过驯顺惰性商 $I_F / P_F \cong \prod_{\ell' \neq p} \mathbb{Z}_{\ell'}(1)$ 分解。同理，对所有 $\ell' \neq \ell$，$\mathbb{Z}_{\ell'}$ 的像必有限；再缩小到开子群 $I'_F \subset I''_F$ 后，$\rho|_{I'_F}$ 完全通过 $\ell$-进驯顺特征

$$t_\ell\colon I_F \twoheadrightarrow I_F / P_F \twoheadrightarrow \mathbb{Z}_\ell(1) \cong \mathbb{Z}_\ell$$

分解！

**3. Frobenius 共轭迫出幂零性**：任取几何 Frobenius 提升 $\Phi \in W_F$。因为算术 Frobenius $\phi_q = \Phi^{-1}$ 在单位根上作 $q$ 次幂，它在驯顺惰性群 $I_F/P_F$ 上的共轭作用为 $\phi_q \sigma \phi_q^{-1} = \sigma^q$，故几何 Frobenius 满足

$$\Phi\, \sigma\, \Phi^{-1} = \sigma^{q^{-1}} \qquad (\text{在 } I_F/P_F \text{ 中}).$$

记 $\rho(\sigma) = \exp\bigl(t_\ell(\sigma) N\bigr)$（其中 $N \in \mathfrak{gl}_n(\mathbb{Q}_\ell)$ 为幂级数对数确定的矩阵，在充分小开子群 $I'_F$ 上收敛）。两边同时用 $\rho(\Phi)$ 共轭：

$$\exp\!\bigl(t_\ell(\sigma)\, \rho(\Phi) N \rho(\Phi)^{-1}\bigr) = \rho(\Phi \sigma \Phi^{-1}) = \exp\!\bigl(q^{-1} t_\ell(\sigma)\, N\bigr) \implies \rho(\Phi)\, N\, \rho(\Phi)^{-1} = q^{-1} N!$$

于是 $N$ 与 $q^{-1} N$ 相似，二者拥有完全相同的特征值集合。由于 $q \neq 1$，特征值集合只有在**全部特征值均为 $0$** 时才能在乘以 $q^{-1}$ 下不变！因此 **$N$ 必为幂零矩阵**，从而 $\rho(\sigma) = \exp(t_\ell(\sigma) N)$ 必为幂幺矩阵！$\blacksquare$

更妙的是，一旦把连续 $\ell$-进表示 $\rho$ 的幂幺部分剥离成代数幂零算子 $N$，剩余部分 $r(w) := \rho(w)\,\exp(-t_\ell(w) N)$ 在整个开子群 $I'_F$ 上都变成**恒等映射**（纯离散/有限像，再也不依赖 $\ell$-进拓扑了！）。借助固定同构 $\overline{\mathbb{Q}}_\ell \cong \mathbb{C}$，我们就把 $\ell$-进表示完全翻译成了纯粹的**复线性代数对象**！

**定义（Weil–Deligne 表示）**：局部域 $F$ 上的一个 $n$ 维复 **Weil–Deligne 表示**是一个三元组 $(V, r, N)$（常简记为 $(r, N)$），其中 $V \cong \mathbb{C}^n$，满足：

**1.** $r\colon W_F \to \mathrm{GL}(V)$ 是连续群同态（这里 $\mathrm{GL}(V)$ 赋予**离散拓扑**，等价于 $\ker(r) \cap I_F$ 是 $I_F$ 的有限指标开子群）；

**2.** $N \in \operatorname{End}_{\mathbb{C}}(V)$ 是**幂零**线性算子（称为**单值算子**, monodromy operator）；

**3.** 对一切 $w \in W_F$，满足相容关系：

$$\boxed{\;r(w)\, N\, r(w)^{-1} = \lVert w \rVert\, N.\;}$$

此外，若 $r(\Phi)$（对某一个，从而对所有几何 Frobenius 提升 $\Phi$）是**半单（可对角化）**的，称 $(r, N)$ 是 **Frobenius-半单的（Frobenius-semisimple）**。任意 $(r, N)$ 都可通过把 $r(\Phi)$ 替换为其 Jordan 分解的半单部分 $r(\Phi)_{\mathrm{ss}}$ 得到唯一的 **Frobenius-半单化** $(r, N)^{\mathrm{F\text{-}ss}}$（注意半单部分仍满足 $r(\Phi)_{\mathrm{ss}} N r(\Phi)_{\mathrm{ss}}^{-1} = q^{-1} N$！）。全体 $n$ 维 Frobenius-半单 Weil–Deligne 表示的同构类记作 $\operatorname{WD}_n^{\mathrm{F\text{-}ss}}(F)$。

**局部 $L$-因子公式**：仿照 Artin $L$-函数（[第 5 章](./05-galois-representations-artin-l-functions.md)），但现在必须同时取惰性不变且被单值算子 $N$ 湮灭的子空间 $V^{I_F,\, N=0} := \{v \in V \colon r(I_F)v = v,\; Nv = 0\}$：

$$\boxed{\;L\bigl(s, (r, N)\bigr) := \det\!\Bigl(I - q^{-s}\, r(\Phi)\,\Big\rvert_{V^{I_F,\, N=0}}\Bigr)^{-1}.\;}$$

（由于 $r(w)Nr(w)^{-1} = \lVert w \rVert N$，算子 $r(\Phi)$ 严格保持 $V^{I_F,\, N=0}$ 不变，且局部 $L$-因子不依赖几何 Frobenius 提升 $\Phi$ 的选取！）

**等价语言——Weil–Deligne 群 $W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$**：由 Jacobson–Morozov 定理（任何幂零元 $N$ 都可以嵌入到一个 $\mathfrak{sl}_2$-三元组 $\{H, X, Y\}$ 中），$\operatorname{WD}_n^{\mathrm{F\text{-}ss}}(F)$ 与连续半单同态（限制到 $\mathrm{SL}_2(\mathbb{C})$ 为代数表示）

$$\varphi\colon W'_F := W_F \times \mathrm{SL}_2(\mathbb{C}) \longrightarrow \mathrm{GL}_n(\mathbb{C})$$

的共轭类之间存在典范一一对应，显式词典为：

$$r(w) = \varphi\!\left(w,\, \begin{pmatrix} \lVert w \rVert^{1/2} & 0 \\ 0 & \lVert w \rVert^{-1/2} \end{pmatrix}\right), \qquad N = \mathrm{d}\varphi\!\begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}.$$

一行验证相容性：在 $\mathrm{SL}_2(\mathbb{C})$ 中，$\begin{pmatrix} a & 0 \\ 0 & a^{-1} \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} a^{-1} & 0 \\ 0 & a \end{pmatrix} = \begin{pmatrix} 0 & a^2 \\ 0 & 0 \end{pmatrix}$；代入 $a = \lVert w \rVert^{1/2}$ 且利用 $\varphi(w,1)$ 与 $\varphi(1, \mathrm{SL}_2(\mathbb{C}))$ 交换，立即得到 $r(w) N r(w)^{-1} = \lVert w \rVert N$！我们称这里 $W'_F$ 中的 $\mathrm{SL}_2(\mathbb{C})$ 为 **Deligne $\mathrm{SL}_2(\mathbb{C})$**，它专门编码局部单值 $N$（切勿与第 5 节的 Arthur $\mathrm{SL}_2(\mathbb{C})$ 混淆！）。

### 2.3 完整算例：椭圆曲线 $E/\mathbb{Q}_p$ 的二维 Weil–Deligne 表示

设 $E/\mathbb{Q}_p$ 是椭圆曲线，$\ell \neq p$。回顾[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)，其 $L$-函数附着在平展上同调 $V := H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell) \cong V_\ell(E)^\vee$ 上（其中 $V_\ell(E) = T_\ell(E)\otimes\mathbb{Q}_\ell$ 是 Tate 模，由 Weil 配对有 $V_\ell(E) \cong H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell)(1)$）。我们来显式算出两种最典型情形的 $(r, N)$ 与 $L_p(E, s)$！

#### 情形 (a)：好约化（Good Reduction）

由 Néron–Ogg–Shafarevich 准则（[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)），$E$ 在 $p$ 处好约化 $\iff$ 惰性群 $I_{\mathbb{Q}_p}$ 在 $V = H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell)$ 上作用**平凡**！因此：
- 单值算子 $N = 0$，$r|_{I_{\mathbb{Q}_p}} = \mathbf{1}$；
- 几何 Frobenius $\Phi_p$ 在 $H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell) \cong H^1_{\text{ét}}(\tilde E_{\bar{\mathbb{F}}_p}, \mathbb{Q}_\ell)$ 上的特征多项式为 $T^2 - a_p T + p = (T - \alpha_p)(T - \beta_p)$（其中 $a_p = p + 1 - \#\tilde E(\mathbb{F}_p)$，且由 Hasse 界 $\lvert\alpha_p\rvert = \lvert\beta_p\rvert = p^{1/2}$）；
- 在特征基下，未归一化（算术权重 $1$）的 Weil–Deligne 表示为

$$r(\Phi_p) = \begin{pmatrix} \alpha_p & 0 \\ 0 & \beta_p \end{pmatrix}, \qquad N = \begin{pmatrix} 0 & 0 \\ 0 & 0 \end{pmatrix}.$$

因为 $V^{I_{\mathbb{Q}_p}, N=0} = V$，局部 $L$-因子为

$$L_p(E, s) = \det\!\bigl(I - p^{-s}\, r(\Phi_p)\bigr)^{-1} = \frac{1}{(1 - \alpha_p p^{-s})(1 - \beta_p p^{-s})} = \frac{1}{1 - a_p p^{-s} + p^{1-2s}}.$$

若作**幺正归一化** $r_{\mathrm{unit}} := r \otimes \lVert\cdot\rVert^{1/2}$（将 $r(\Phi_p)$ 乘以 $\lVert\Phi_p\rVert^{1/2} = p^{-1/2}$），则 $r_{\mathrm{unit}}(\Phi_p) = \operatorname{diag}(\alpha_p p^{-1/2}, \beta_p p^{-1/2})$ 的两个特征值恰好落在单位圆上，正是[第 8 章](./08-cuspidal-automorphic-representations.md)中未分歧 Satake 参数，且 $L_p(E, s) = L_p(s - 1/2, (r_{\mathrm{unit}}, 0))$！

#### 情形 (b)：分裂乘性约化（Split Multiplicative Reduction / Tate 曲线）

当 $E/\mathbb{Q}_p$ 具有分裂乘性约化时，由 **Tate 曲线均匀化定理**（[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)），存在唯一的 Tate 参数 $q_E \in \mathbb{Q}_p^\times$ 满足 $v_p(q_E) = m \ge 1$（即 $\lvert q_E \rvert_p = p^{-m} \lt 1$），给出 $G_{\mathbb{Q}_p}$-等变刚性解析同构

$$E(\bar{\mathbb{Q}}_p) \cong \bar{\mathbb{Q}}_p^\times / q_E^{\mathbb{Z}}.$$

立刻读出 $\ell^n$-挠点群 $E[\ell^n]$ 的精确结构：它由 $\mu_{\ell^n}$ 以及 $q_E$ 的 $\ell^n$ 次方根生成，坐落在短正合列

$$1 \longrightarrow \mu_{\ell^n} \longrightarrow E[\ell^n] \longrightarrow \mathbb{Z}/\ell^n\mathbb{Z} \longrightarrow 0$$

中。取投射极限并张量 $\mathbb{Q}_\ell$，得到 Tate 模 $V_\ell(E)$ 的非分裂扩张：

$$0 \longrightarrow \mathbb{Q}_\ell(1) \longrightarrow V_\ell(E) \longrightarrow \mathbb{Q}_\ell \longrightarrow 0.$$

对偶化到平展上同调 $V = H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell) = V_\ell(E)^\vee$，箭头反转、权重取负：

$$0 \longrightarrow \mathbb{Q}_\ell \longrightarrow H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell) \longrightarrow \mathbb{Q}_\ell(-1) \longrightarrow 0!$$

现在逐项算出矩阵！选基 $(f_1, f_2)$，其中 $f_1$ 张成不变子空间 $\mathbb{Q}_\ell$，$f_2$ 是商空间 $\mathbb{Q}_\ell(-1)$ 的基提升。
- 对**几何 Frobenius** $\Phi_p$：它在 $\mathbb{Q}_\ell(1)$ 上作用为 $\chi_{\mathrm{cyc}}(\Phi_p) = p^{-1}$，因此在对偶 $\mathbb{Q}_\ell(-1)$ 上作用为 **$p$**！而在 $\mathbb{Q}_\ell$ 上作用为 **$1$**！
- 对惰性元 $\sigma \in I_{\mathbb{Q}_p}$：$\sigma(q_E^{1/\ell^n}) / q_E^{1/\ell^n} = \zeta_{\ell^n}^{m\, t_\ell(\sigma)}$（因 $v_p(q_E) = m \ge 1$），故对偶作用在基 $(f_1, f_2)$ 下恰为 $\begin{pmatrix} 1 & -m\, t_\ell(\sigma) \\ 0 & 1 \end{pmatrix}$。

于是（将 $f_2$ 伸缩 $-1/m$ 倍标准化单值算子后），$H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell)$ 的 Weil–Deligne 表示精确为：

$$\boxed{\;r(\Phi_p) = \begin{pmatrix} 1 & 0 \\ 0 & p \end{pmatrix},\qquad r|_{I_{\mathbb{Q}_p}} = I_2,\qquad N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}.\;}$$

（若改看 Tate 模 $V_\ell(E) = H^1_{\text{ét}}(E)(1)$，则 $r_{V_\ell}(\Phi_p) = \operatorname{diag}(p^{-1}, 1)$，$N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$。）立刻检验两条黄金恒等式：

**1. 检验相容关系 $r(\Phi_p) N r(\Phi_p)^{-1} = \lVert \Phi_p \rVert N$**：

$$\begin{pmatrix} 1 & 0 \\ 0 & p \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ 0 & p^{-1} \end{pmatrix} = \begin{pmatrix} 0 & p^{-1} \\ 0 & 0 \end{pmatrix} = p^{-1} N = \lVert \Phi_p \rVert\, N!$$

**2. 算出局部 $L$-因子**：由于 $r|_{I_{\mathbb{Q}_p}} = I_2$，我们有 $V^{I_{\mathbb{Q}_p}, N=0} = \ker(N) = \mathbb{C}\cdot f_1$（一维！），而 $r(\Phi_p)$ 在 $f_1$ 上的特征值恰好是 **$1$**！代入定义：

$$\boxed{\;L_p(E, s) = \det\!\Bigl(I - p^{-s}\, r(\Phi_p)\,\Big\rvert_{\mathbb{C}\cdot f_1}\Bigr)^{-1} = \frac{1}{1 - p^{-s}}.\;}$$

这与[第 7 章](./07-modular-forms-and-modularity.md)和[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)中分裂乘性约化的 Euler 因子 $(1 - p^{-s})^{-1}$ 严丝合缝！

再作**幺正归一化** $r_{\mathrm{unit}} = r \otimes \lVert\cdot\rVert^{1/2}$（注意无论是从 $H^1_{\text{ét}}(E)$ 乘 $\lVert\cdot\rVert^{1/2}$，还是从 $V_\ell(E)$ 乘 $\lVert\cdot\rVert^{-1/2}$，两者落到同一个表示！）：

$$r_{\mathrm{unit}}(\Phi_p) = \begin{pmatrix} p^{-1/2} & 0 \\ 0 & p^{1/2} \end{pmatrix}, \qquad N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}, \qquad L_p\bigl(s, (r_{\mathrm{unit}}, N)\bigr) = \frac{1}{1 - p^{-(s+1/2)}}.$$

用 $W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$ 写出，这个幺正表示简单得令人屏息——它就是 **$\mathrm{Sp}(2)$**：在 $W_F$ 上平凡，在 Deligne $\mathrm{SL}_2(\mathbb{C})$ 上是标准二维表示！稍后我们会看到，它在局部朗兰兹对应下精准匹配 $\mathrm{GL}_2(\mathbb{Q}_p)$ 的 **Steinberg 表示 $\mathrm{St}_2$**！

---

## 3. $\mathrm{GL}_n(F)$ 的光滑容许表示与 Bernstein–Zelevinsky 分类

现在转到自守/群表示侧：设 $G = \mathrm{GL}_n(F)$（$F$ 为非阿基米德局部域）。我们要把 $G$ 的**全部**不可约光滑表示像化学元素周期表一样彻底分类出来。

### 3.1 光滑容许表示、归一化抛物诱导与超尖点原子

**定义（光滑表示与容许表示）**：设 $(\pi, V)$ 是 $G = \mathrm{GL}_n(F)$ 在复向量空间 $V$（通常无限维！）上的线性表示。
- 称 $\pi$ 是**光滑的（smooth）**，若每个向量 $v \in V$ 的稳定子群 $\{g \in G \colon \pi(g)v = v\}$ 都是 $G$ 的开子群（等价地 $V = \bigcup_K V^K$，其中 $K$ 跑遍 $G$ 的紧致开子群）；
- 称 $\pi$ 是**容许的（admissible）**，若它光滑且对每个紧致开子群 $K \subset G$，不变子空间 $V^K$ 都是**有限维**的。

（基本定理，Jacquet / Bernstein：$\mathrm{GL}_n(F)$ 的每一个不可约光滑表示都自动是**容许的**，并且由可数维 Schur 引理具有中心特征 $\omega_\pi\colon F^\times \to \mathbb{C}^\times$。全体不可约光滑表示的同构类记作 $\operatorname{Irr}(\mathrm{GL}_n(F))$。）

如何从低阶 $\mathrm{GL}_{n_i}(F)$ 搭积木造出高阶 $\mathrm{GL}_n(F)$ 的表示？工具正是**归一化抛物诱导（normalized parabolic induction）**！

取有序分拆 $n = n_1 + \cdots + n_r$，对应标准抛物子群 $P = MN \subset \mathrm{GL}_n(F)$，其中 Levi 因子 $M \cong \mathrm{GL}_{n_1}(F) \times \cdots \times \mathrm{GL}_{n_r}(F)$，$N$ 为幂幺根。定义**模特征（modular character）**

$$\delta_P(m) := \bigl\lvert \det\bigl(\operatorname{Ad}(m)\,\big\rvert_{\operatorname{Lie}(N)}\bigr) \bigr\rvert_F \qquad (m \in M).$$

例如当 $n = 2$、$P = B$ 为上三角 Borel 子群时，$\operatorname{Ad}\!\begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix}\!\begin{pmatrix} 0 & x \\ 0 & 0 \end{pmatrix} = \begin{pmatrix} 0 & ad^{-1}x \\ 0 & 0 \end{pmatrix}$，故

$$\delta_B\!\begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix} = \lvert a \rvert_F\, \lvert d \rvert_F^{-1}, \qquad \delta_B^{1/2}\!\begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix} = \lvert a \rvert_F^{1/2}\, \lvert d \rvert_F^{-1/2}.$$

给定 $M$ 的光滑表示 $\sigma = \sigma_1 \boxtimes \cdots \boxtimes \sigma_r$，将其平凡延拓到 $P = MN$（让 $N$ 平凡作用），定义**归一化抛物诱导表示**（也用 Bernstein–Zelevinsky 乘积记作 $\sigma_1 \times \cdots \times \sigma_r$）：

$$\operatorname{Ind}_P^G(\sigma) = \sigma_1 \times \cdots \times \sigma_r := \Bigl\{ f\colon G \to V_\sigma \text{ 局部常值} \;\colon\; f(mng) = \delta_P(m)^{1/2}\,\sigma(m)\,f(g)\;\; (\forall\, m\in M, n\in N, g\in G) \Bigr\},$$

$G$ 通过右平移 $(R(h)f)(g) = f(gh)$ 作用。乘上 $\delta_P(m)^{1/2}$ 的意义极其关键：**它把幺正表示映为幺正表示**，并且使抛物诱导在局部朗兰兹对应下恰好对应伽罗瓦侧的**直和**！

抛物诱导的左伴随函子是 **Jacquet 模**（$N$-余不变量）：$r_{M, G}(\pi) := \pi_N \otimes \delta_P^{-1/2}$，其中 $\pi_N = V / \operatorname{span}\{\pi(n)v - v \colon n \in N, v \in V\}$。

**定义（超尖点表示，Supercuspidal Representation）**：一个不可约光滑表示 $\rho \in \operatorname{Irr}(\mathrm{GL}_n(F))$ 称为**超尖点的**，若它满足下列三条等价条件之一：

**1.** 对每一个真抛物子群 $P = MN \subsetneq G$，其 Jacquet 模为零：$\rho_N = 0$；

**2.** $\rho$ 不能作为任何真抛物诱导表示 $\operatorname{Ind}_P^G(\sigma)$ 的子商出现；

**3.** $\rho$ 的每一个矩阵系数 $g \mapsto \langle \rho(g)v, \tilde v \rangle$ 在模中心商空间 $Z_n(F)\backslash G$ 上都具有**紧致支集**！

如果把 $\operatorname{Irr}(\mathrm{GL}_n(F))$ 比作分子，**超尖点表示就是无法再通过抛物诱导拆分的不可约原子**！

### 3.2 Steinberg 表示 $\mathrm{St}_n$：抛物诱导中的分裂奇迹

并非所有抛物诱导都不可约——恰恰是那些**可约**的抛物诱导，生出了除超尖点之外的全部新成员，其中最著名的便是 **Steinberg 表示**！

先完整算出 **$n = 2$** 的情形。取 $\mathrm{GL}_2(F)$ 的两个未分歧特征 $\chi_1 = \lvert\cdot\rvert_F^{-1/2}$ 与 $\chi_2 = \lvert\cdot\rvert_F^{1/2}$，考察归一化抛物诱导 $\lvert\cdot\rvert_F^{-1/2} \times \lvert\cdot\rvert_F^{1/2} = \operatorname{Ind}_B^{\mathrm{GL}_2(F)}(\lvert\cdot\rvert_F^{-1/2} \otimes \lvert\cdot\rvert_F^{1/2})$。

根据定义，其中函数 $f$ 满足：

$$f\!\left(\begin{pmatrix} a & b \\ 0 & d \end{pmatrix} g\right) = \delta_B^{1/2}\!\begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix} \lvert a \rvert_F^{-1/2} \lvert d \rvert_F^{1/2}\, f(g) = 1 \cdot f(g)!$$

$\delta_B^{1/2}$ 与特征正好**完全抵消**！于是该诱导空间就是射影直线 $\mathbb{P}^1(F) = B\backslash\mathrm{GL}_2(F)$ 上的全体局部常值复函数空间 $\mathcal{C}^\infty(\mathbb{P}^1(F))$！它显然包含一维常数函数空间 $\mathbf{1}$ 作为不变子表示，而商空间恰是不可约的 **Steinberg 表示 $\mathrm{St}_2$**：

$$\boxed{\;0 \longrightarrow \mathbf{1} \longrightarrow \lvert\cdot\rvert_F^{-1/2} \times \lvert\cdot\rvert_F^{1/2} \longrightarrow \mathrm{St}_2 \longrightarrow 0.\;}$$

反过来，若把两个特征对调为 $\lvert\cdot\rvert_F^{1/2} \times \lvert\cdot\rvert_F^{-1/2}$，变换律变成 $f(mng) = \delta_B(m) f(g)$（$B\backslash G$ 上的光滑测度密度空间），此时积分泛函 $f \mapsto \int_{B\backslash G} f$ 给出一维不变**商表示** $\mathbf{1}$，其核正是 $\mathrm{St}_2$：

$$0 \longrightarrow \mathrm{St}_2 \longrightarrow \lvert\cdot\rvert_F^{1/2} \times \lvert\cdot\rvert_F^{-1/2} \longrightarrow \mathbf{1} \longrightarrow 0!$$

（对比这两个组成因子：$\mathrm{St}_2$ 是**平方可积模中心**的离散系列表示，故是**缓增的**；而平凡表示 $\mathbf{1}$ 的矩阵系数是常数 $1$，在非紧商 $Z_2(F)\backslash\mathrm{GL}_2(F)$ 上根本不衰减，因而是**非缓增的**！）

推广到任意 **$n \ge 2$**：考察 $\lvert\cdot\rvert_F^{-(n-1)/2} \times \lvert\cdot\rvert_F^{-(n-3)/2} \times \cdots \times \lvert\cdot\rvert_F^{(n-1)/2}$。它的唯一不可约**子表示**是平凡表示 $\mathbf{1}_{\mathrm{GL}_n}$，而它的唯一不可约**商表示**就是 $n$ 阶 **Steinberg 表示 $\mathrm{St}_n$**（显式实现为 $\mathcal{C}^\infty(B\backslash G) / \sum_{P \supsetneq B} \mathcal{C}^\infty(P\backslash G)$）。$\mathrm{St}_n$ 是幺正、平方可积模中心、从而缓增的不可约表示。

### 3.3 Zelevinsky 线段与 Bernstein–Zelevinsky / Langlands 分类

如何把上述机制推广到**任意**超尖点表示 $\rho$？答案是 **Bernstein–Zelevinsky 线段理论（1977–1980）**！

记 $\nu(g) := \lvert \det g \rvert_F$。设 $\rho \in \operatorname{Irr}(\mathrm{GL}_d(F))$ 是超尖点表示，$k \ge 1$ 是整数。称有序集合

$$\Delta = [\rho,\, \rho\nu^{k-1}] := \bigl\{\rho,\; \rho\nu,\; \rho\nu^2,\; \dots,\; \rho\nu^{k-1}\bigr\}$$

为一条长为 $k$ 的 **Zelevinsky 线段（segment）**。考察 $\mathrm{GL}_{dk}(F)$ 上的抛物诱导表示 $\rho \times \rho\nu \times \cdots \times \rho\nu^{k-1}$。Bernstein 与 Zelevinsky 证明它拥有：
- 唯一的不可约**商表示** **$Q(\Delta)$**（称为**广义 Steinberg 表示**，亦记作 $\operatorname{St}_k(\rho)$）：它同时是反序诱导 $\rho\nu^{k-1} \times \cdots \times \rho$ 的唯一不可约子表示；当 $\rho = \lvert\cdot\rvert_F^{-(k-1)/2}$ 时，$Q(\Delta) = \mathrm{St}_k$！
- 唯一的不可约**子表示** **$Z(\Delta)$**（称为 **Zelevinsky 子表示**）：它同时是反序诱导 $\rho\nu^{k-1} \times \cdots \times \rho$ 的唯一不可约商表示；当 $\rho = \lvert\cdot\rvert_F^{-(k-1)/2}$ 时，$Z(\Delta) = \mathbf{1}_{\mathrm{GL}_k}$！

每条线段 $\Delta = [\rho, \rho\nu^{k-1}]$ 都有一个唯一的实**中心指数** $e(\Delta) \in \mathbb{R}$，使得扭转 $Q(\Delta) \otimes \nu^{-e(\Delta)}$ 具有幺正中心特征（等价于该扭转成为幺正平方可积表示）。

**定理（Bernstein–Zelevinsky 与 Langlands 分类）**：

**1. 离散系列分类**：$\mathrm{GL}_n(F)$ 的每一个不可约**本质平方可积**（即相差一个特征扭转后平方可积模中心）表示，都唯一地形如广义 Steinberg 表示 $Q(\Delta)$（其中 $\Delta = [\rho, \rho\nu^{k-1}]$ 满足 $dk = n$）；它是幺正平方可积的 $\iff e(\Delta) = 0$。

**2. 缓增表示分类**：$\mathrm{GL}_n(F)$ 的每一个不可约**缓增（tempered）**表示，都可以唯一地（不计顺序）写成幺正离散系列的抛物诱导

$$\pi \cong Q(\Delta_1) \times Q(\Delta_2) \times \cdots \times Q(\Delta_r), \qquad e(\Delta_1) = e(\Delta_2) = \cdots = e(\Delta_r) = 0,$$

并且这样的抛物诱导**恒为不可约**！

**3. 全体不可约表示分类（Langlands 商分类）**：任给一组线段的多重集 $\{\Delta_1, \dots, \Delta_r\}$（$\sum d_i k_i = n$），将其按中心指数**非递增**排列 $e(\Delta_1) \ge e(\Delta_2) \ge \cdots \ge e(\Delta_r)$，则抛物诱导

$$Q(\Delta_1) \times Q(\Delta_2) \times \cdots \times Q(\Delta_r)$$

拥有唯一的不可约商表示（称为 **Langlands 商**），记作 $J\bigl(Q(\Delta_1), \dots, Q(\Delta_r)\bigr)$。而且，映射

$$\bigl\{\Delta_1, \dots, \Delta_r\bigr\} \longmapsto J\bigl(Q(\Delta_1), \dots, Q(\Delta_r)\bigr)$$

给出"总度数为 $n$ 的线段多重集"与**全体不可约光滑表示 $\operatorname{Irr}(\mathrm{GL}_n(F))$** 之间的一一对应！

立刻拿 $\mathrm{GL}_2(F)$ 验算两条特例：
- $\mathrm{St}_2$ 对应**单条**长为 $2$ 的线段 $\Delta = [\lvert\cdot\rvert_F^{-1/2}, \lvert\cdot\rvert_F^{1/2}]$（$e(\Delta) = 0$，缓增！）；
- 平凡表示 $\mathbf{1}_{\mathrm{GL}_2}$ 对应**两条**长为 $1$ 的线段 $\Delta_1 = [\lvert\cdot\rvert_F^{1/2}]$（$e = +1/2$）与 $\Delta_2 = [\lvert\cdot\rvert_F^{-1/2}]$（$e = -1/2$）：按降序诱导 $\lvert\cdot\rvert_F^{1/2} \times \lvert\cdot\rvert_F^{-1/2}$ 取唯一商，恰好就是 $\mathbf{1}_{\mathrm{GL}_2}$（因 $e(\Delta_i) \neq 0$，非缓增！）！

---

## 4. 局部朗兰兹对应（LLC）与阿基米德位

现在我们把第 2 节的伽罗瓦/Weil–Deligne 侧与第 3 节的 $\mathrm{GL}_n(F)$ 表示论侧精准合龙——这就是 20 世纪末至 21 世纪初数论最耀眼的丰碑之一。

### 4.1 $\mathrm{GL}_n(F)$ 的局部朗兰兹对应（LLC）

**定理（局部朗兰兹对应；Harris–Taylor 2001，Henniart 2000，Scholze 2013）**：设 $F$ 是特征 $0$ 的非阿基米德局部域。存在**唯一**一族双射

$$\boxed{\;\operatorname{rec}_n\colon \operatorname{Irr}\bigl(\mathrm{GL}_n(F)\bigr) \xrightarrow{\;\sim\;} \operatorname{WD}_n^{\mathrm{F\text{-}ss}}(F) \qquad (n \ge 1),\;}$$

满足下列公理：

**1. $n = 1$ 归约到局部类域论**：对任意光滑特征 $\chi\colon F^\times \to \mathbb{C}^\times$，

$$\operatorname{rec}_1(\chi) = \chi \circ \operatorname{Art}_F^{-1},$$

其中 $\operatorname{Art}_F\colon F^\times \xrightarrow{\sim} W_F^{\mathrm{ab}}$ 是[第 18 章](./18-class-field-theory-chebotarev.md)的局部 Artin 互反映射（在几何 Frobenius 归一化下把一致化元 $\varpi_F$ 映到几何 Frobenius 提升）。

**2. 保持全部成对 Rankin–Selberg $L$-因子与根数 $\varepsilon$-因子**：对任意 $\pi \in \operatorname{Irr}(\mathrm{GL}_n(F))$、$\pi' \in \operatorname{Irr}(\mathrm{GL}_m(F))$ 以及非平凡加法特征 $\psi\colon F \to \mathbb{C}^\times$，有

$$L(s, \pi \times \pi') = L\bigl(s,\, \operatorname{rec}_n(\pi) \otimes \operatorname{rec}_m(\pi')\bigr), \qquad \varepsilon(s, \pi \times \pi', \psi) = \varepsilon\bigl(s,\, \operatorname{rec}_n(\pi) \otimes \operatorname{rec}_m(\pi'),\, \psi\bigr).$$

（Henniart 的唯一性定理证明：只要固定 $\operatorname{rec}_1$ 并保持所有 $m \le n - 1$ 的成对 $L$-因子与 $\varepsilon$-因子，双射 $\operatorname{rec}_n$ 就被**唯一锁定**！）

**3. 扭转、中心特征与对偶相容**：
- $\operatorname{rec}_n\bigl(\pi \otimes (\chi \circ \det)\bigr) = \operatorname{rec}_n(\pi) \otimes \operatorname{rec}_1(\chi)$；
- $\det\bigl(\operatorname{rec}_n(\pi)\bigr) = \operatorname{rec}_1(\omega_\pi)$（自守侧中心特征 $\longleftrightarrow$ 伽罗瓦侧行列式！）；
- $\operatorname{rec}_n(\tilde\pi) = \operatorname{rec}_n(\pi)^\vee$（反步表示 $\longleftrightarrow$ 对偶表示！）。

**4. 精确翻译 Bernstein–Zelevinsky 分类（结构词典）**：

- **超尖点 $\longleftrightarrow$ 不可约 $W_F$-表示**：$\rho \in \operatorname{Irr}(\mathrm{GL}_d(F))$ 是超尖点表示 $\iff$ $\operatorname{rec}_d(\rho) = (\sigma, 0)$ 是不可约 $d$ 维 $W_F$-表示（单值算子 $N = 0$）！
- **广义 Steinberg $\longleftrightarrow$ 不可分解单值块 $\sigma \otimes \mathrm{Sp}(k)$**：对线段 $\Delta = [\rho, \rho\nu^{k-1}]$，记中点超尖点 $\rho_0 := \rho \nu^{(k-1)/2}$，则

$$\operatorname{rec}_{dk}\bigl(Q(\Delta)\bigr) = \operatorname{rec}_d(\rho_0) \otimes \mathrm{Sp}(k),$$

其中 **$\mathrm{Sp}(k)$** 是 $k$ 维特殊 Weil–Deligne 表示：$r_{\mathrm{Sp}(k)} = \lVert\cdot\rVert^{(k-1)/2} \oplus \lVert\cdot\rVert^{(k-3)/2} \oplus \cdots \oplus \lVert\cdot\rVert^{-(k-1)/2}$，而 $N$ 是单一的 $k \times k$ 幂零 Jordan 块（在 $W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$ 语言中，$\mathrm{Sp}(k)$ 恰是 $W_F$ 平凡、Deligne $\mathrm{SL}_2(\mathbb{C})$ 取不可约 $k$ 维表示 $\operatorname{Sym}^{k-1}$！）。特别地，**$\operatorname{rec}_n(\mathrm{St}_n) = \mathrm{Sp}(n)$**！
- **Langlands 商 $\longleftrightarrow$ 直和**：对任意线段多重集，

$$\operatorname{rec}_n\Bigl(J\bigl(Q(\Delta_1), \dots, Q(\Delta_r)\bigr)\Bigr) = \bigoplus_{i=1}^r \operatorname{rec}_{n_i}\bigl(Q(\Delta_i)\bigr)!$$

下面这张对照表一眼看穿 $\mathrm{GL}_2(F)$ 局部朗兰兹对应的所有基本成员：

| $\mathrm{GL}_2(F)$ 不可约表示 $\pi$ | Weil–Deligne 参数 $(r, N)$ | $W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$ 参数 | 缓增性 | 局部 $L$-因子 $L(s, \pi)$ |
| :--- | :--- | :--- | :---: | :--- |
| 未分歧主序列（Satake 参数 $\alpha, \beta$） | $r(\Phi)=\operatorname{diag}(\alpha,\beta)$，$N=0$ | $\alpha^{\deg} \oplus \beta^{\deg}$（$\mathrm{SL}_2$ 平凡） | $\lvert\alpha\rvert=\lvert\beta\rvert=1$ 时缓增 | $(1-\alpha q^{-s})^{-1}(1-\beta q^{-s})^{-1}$ |
| Steinberg 表示 $\mathrm{St}_2$ | $r=\lVert\cdot\rVert^{1/2}\oplus\lVert\cdot\rVert^{-1/2}$，$N=\begin{pmatrix}0&1\\0&0\end{pmatrix}$ | $\mathbf{1} \boxtimes \operatorname{Sym}^1$（Deligne $\mathrm{SL}_2$） | **缓增**（离散系列） | $(1 - q^{-(s+1/2)})^{-1}$ |
| 平凡表示 $\mathbf{1}_{\mathrm{GL}_2}$ | $r=\lVert\cdot\rVert^{1/2}\oplus\lVert\cdot\rVert^{-1/2}$，$N=0$ | $(\lVert\cdot\rVert^{1/2}\oplus\lVert\cdot\rVert^{-1/2}) \boxtimes \mathbf{1}$ | **非缓增** | $(1-q^{-(s+1/2)})^{-1}(1-q^{-(s-1/2)})^{-1}$ |
| 超尖点表示 $\rho$ | 不可约 $2$ 维 $W_F$-表示，$N=0$ | 不可约 $\sigma \boxtimes \mathbf{1}$ | 中心特征幺正时**缓增** | $1$ |

**特别留意中间两行**：$\mathrm{St}_2$ 与 $\mathbf{1}_{\mathrm{GL}_2}$ 拥有**完全相同**的 $W_F$-表示 $r = \lVert\cdot\rVert^{1/2}\oplus\lVert\cdot\rVert^{-1/2}$，唯一差别就是单值算子 $N \neq 0$ 与 $N = 0$——而这一个矩阵元素之差，就把表示从缓增离散系列（对应 Tate 椭圆曲线的分裂乘性约化！）彻底变成了非缓增的平凡表示！

（关于证明里程碑：Laumon–Rapoport–Stuhler 在 1993 年首先证明了正特征函数域情形，见[第 27 章 函数域朗兰兹与 Drinfeld Shtuka](./27-function-field-langlands-drinfeld-shtukas.md)；特征 $0$ 情形由 Harris–Taylor（2001）借助 Lubin–Tate 塔与酉 Shimura 簇的几何实现率先攻克，Henniart（2000）紧接着利用 Brauer 诱导给出了更简短的存在性证明；Scholze（2013）则用 Lubin–Tate 空间上的邻近循环（nearby cycles）与几何轨迹公式给出了极为透明的新证明。）

### 4.2 阿基米德位：$W_{\mathbb{C}}$、$W_{\mathbb{R}}$ 与离散/主序列

为了让全局框架在无穷远位同样封闭，还需定义复数域 $\mathbb{C}$ 与实数域 $\mathbb{R}$ 的局部 Weil 群：
- **$F = \mathbb{C}$**：$W_{\mathbb{C}} := \mathbb{C}^\times$（范数 $\lVert z \rVert_{\mathbb{C}} = \lvert z \rvert_{\mathbb{C}} = z\bar z$）。因为它是交换群，所有不可约有限维表示都是一维拟特征 $\chi_{p,q}(z) = z^p \bar z^q = (z/\lvert z \rvert)^{p-q} (z\bar z)^{(p+q)/2}$（要求 $p - q \in \mathbb{Z}$ 以保证单值性！）。
- **$F = \mathbb{R}$**：$W_{\mathbb{R}} := \mathbb{C}^\times \sqcup j\,\mathbb{C}^\times$，乘法由两条关系定义：

$$\boxed{\;j^2 = -1, \qquad j\, z\, j^{-1} = \bar z \qquad (\forall\, z \in \mathbb{C}^\times).\;}$$

（这是一个非分裂扩张 $1 \to \mathbb{C}^\times \to W_{\mathbb{R}} \to \operatorname{Gal}(\mathbb{C}/\mathbb{R}) \to 1$；检验阿贝尔化：$W_{\mathbb{R}}^{\mathrm{ab}} \cong \mathbb{R}^\times$，恰把 $j$ 映到 $-1 \in \mathbb{R}^\times$，把 $z \in \mathbb{C}^\times$ 映到 $z\bar z \in \mathbb{R}_{\gt 0}$，与实局部类域论严丝合缝！）

因为 $\mathbb{C}^\times$ 在 $W_{\mathbb{R}}$ 中指标为 $2$，由 Clifford 理论，**$W_{\mathbb{R}}$ 的不可约复表示只有 $1$ 维和 $2$ 维两种**！以 $\mathrm{GL}_2(\mathbb{R})$ 为例，Langlands（1973）的阿基米德局部对应呈现为极清晰的二分法：

**1. 不可约 $2$ 维表示 $\varphi_{k} = \operatorname{Ind}_{\mathbb{C}^\times}^{W_{\mathbb{R}}}(z \mapsto (z/\lvert z\rvert)^{k-1})$（$k \ge 2$ 为整数）**：对应 $\mathrm{GL}_2(\mathbb{R})$ 的**权 $k$ 离散系列表示 $D_k$**，正是经典**权 $k \ge 2$ 全纯尖点模形式**在无穷远位的局部表示 $\pi_\infty$！其 $\Gamma$-因子为 $L_\infty(s, D_k) = \Gamma_{\mathbb{C}}(s + \frac{k-1}{2})$，与[第 8 章](./08-cuspidal-automorphic-representations.md)完全一致！

**2. 可约 $2$ 维表示 $\chi_1 \oplus \chi_2$（两个 $1$ 维表示 $\operatorname{sgn}^{\varepsilon_i}\lvert\cdot\rvert_{\mathbb{R}}^{t_i}$ 之直和）**：
- 当 $t_1 = t_2 = 0$ 且 $\varepsilon_1 \neq \varepsilon_2$（即 $\mathbf{1} \oplus \operatorname{sgn}$）时，对应**离散系列极限 $D_1$**，即**权 $1$ 全纯尖点模形式**（$\Gamma$-因子 $\Gamma_{\mathbb{R}}(s)\Gamma_{\mathbb{R}}(s+1) = \Gamma_{\mathbb{C}}(s)$）；
- 当 $t_1 = ir, t_2 = -ir$ 且 $\varepsilon_1 = \varepsilon_2 = \varepsilon \in \{0, 1\}$ 时，对应**主序列表示**（$r \in \mathbb{R}$）或**补序列表示**（$r \in i(-1/2, 1/2)$），即特征值 $\lambda = \frac{1}{4} + r^2$、奇偶性 $(-1)^\varepsilon$ 的 **Maass 尖点波形**（[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)），$\Gamma$-因子为 $\Gamma_{\mathbb{R}}(s + \varepsilon + ir)\Gamma_{\mathbb{R}}(s + \varepsilon - ir)$！

### 4.3 局部-全局相容性（Local-Global Compatibility）

把局部朗兰兹对应放回[第 8 章](./08-cuspidal-automorphic-representations.md)与[第 9 章](./09-langlands-reciprocity-and-grh.md)的全局舞台，就能说出比"几乎所有未分歧素数匹配"强得多的命题！

设 $\pi = \bigotimes'_v \pi_v$ 是 $\mathrm{GL}_n(\mathbb{A}_K)$ 上的正则代数尖点自守表示，且已附着了一个全局 $\ell$-进伽罗瓦表示 $\rho_{\pi,\ell}\colon G_K \to \mathrm{GL}_n(\overline{\mathbb{Q}}_\ell)$。**局部-全局相容性**断言：对**每一个**有限素位 $v \nmid \ell$（无论是否分歧！），在选定 $\overline{\mathbb{Q}}_\ell \cong \mathbb{C}$ 下，都有 Weil–Deligne 表示的精确同构：

$$\boxed{\;\operatorname{WD}\bigl(\rho_{\pi, \ell}\big\rvert_{G_{K_v}}\bigr)^{\mathrm{F\text{-}ss}} \cong \operatorname{rec}_n\!\left(\pi_v \otimes \lvert\det\rvert_v^{(1-n)/2}\right).\;}$$

（注意 $(1-n)/2$ 这个归一化平移：它把幺正自守表示平移为代数/算术归一化！当 $n = 2$ 时 $(1-2)/2 = -1/2$，恰好复现了椭圆曲线的 $L(E, s) = L(s - 1/2, \pi_f)$ 与 Tate 曲线的 $r(\Phi_p) = p^{1/2} r_{\mathrm{unit}}(\Phi_p)$！）

（对于 $v \mid \ell$ 的残余素位，Grothendieck 单值定理不再适用，必须改用 Fontaine 的 $p$-进 Hodge 理论，通过 $\mathrm{WD}(D_{\mathrm{pst}}(\rho_{\pi,\ell}|_{G_{K_v}}))$ 陈述相容性，并牵出著名的**权重-单值猜想**——详见[第 26 章 $p$-进 Hodge 理论、Fontaine–Mazur 与权重-单值猜想](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)！）

---

## 5. Ramanujan 缓增性、Arthur 参数与 Sato–Tate 分布律

有了 $W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$ 的完整语言，现在可以俯瞰自守表示论中最深刻的三座高峰：缓增性（广义 Ramanujan 猜想）、非缓增谱的精密标尺（Arthur 参数），以及 Frobenius 角的统计学（Sato–Tate 分布律）。

### 5.1 缓增性 $\iff$ 广义 Ramanujan 猜想

在[第 8 章](./08-cuspidal-automorphic-representations.md)中，我们只在未分歧有限位陈述了广义 Ramanujan 猜想（$\lvert\alpha_{v,i}\rvert = 1$）。现在借助局部朗兰兹对应，我们可以给**一切素位**（未分歧、分歧、阿基米德）下达一个完全统一的定义！

一个局部不可约表示 $\pi_v \in \operatorname{Irr}(\mathrm{GL}_n(F_v))$ 称为**缓增的（tempered）**，如果它是幺正的且其矩阵系数对所有 $\varepsilon \gt 0$ 都落在 $L^{2+\varepsilon}(Z_n(F_v)\backslash\mathrm{GL}_n(F_v))$ 中。在局部朗兰兹对应的 $W'_{F_v} = W_{F_v} \times \mathrm{SL}_2(\mathbb{C})$ 语言中，这等价于一个异常简洁的几何判据：

$$\boxed{\;\pi_v \text{ 是缓增的} \iff \text{其 } L\text{-参数 } \varphi_v\colon W_{F_v} \times \mathrm{SL}_2(\mathbb{C}) \to \mathrm{GL}_n(\mathbb{C}) \text{ 在 } W_{F_v} \text{ 上的像是有界的}!\;}$$

逐位核对这个统一判据的威力：
- **未分歧有限位 $v$**：$N = 0$，像 $\varphi_v(W_{F_v})$ 有界 $\iff$ 全部 Satake 参数满足 $\lvert \alpha_{v,i} \rvert = 1$；
- **分歧有限位（如 $\mathrm{St}_n$）**：$\varphi_v|_{W_{F_v}} = \mathbf{1}$ 显然有界，故 $\mathrm{St}_n$ 自动缓增——尽管在 $(r, N)$ 记法里 $r(\Phi_v)$ 的特征值是 $q_v^{-(n-1)/2}, \dots, q_v^{(n-1)/2}$ 而不在单位圆上！（这正凸显了把 Deligne $\mathrm{SL}_2(\mathbb{C})$ 剥离出来的优越性！）
- **阿基米德位（$\mathrm{GL}_2(\mathbb{R})$）**：离散系列 $D_k$ 恒有界（缓增）；主序列 $\lvert\cdot\rvert^{ir}\oplus\lvert\cdot\rvert^{-ir}$ 有界 $\iff r \in \mathbb{R} \iff \lambda = \frac{1}{4} + r^2 \ge \frac{1}{4}$——这正是[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)的 **Selberg $\lambda_1 \ge 1/4$ 特征值猜想**！

**广义 Ramanujan 猜想（GRC）**：对任意数域 $K$ 与 $\mathrm{GL}_n(\mathbb{A}_K)$ 上的每一个幺正**尖点**自守表示 $\pi = \bigotimes'_v \pi_v$，其**每一个**局部成分 $\pi_v$（包括全部有限位与无穷远位）都是**缓增的**！

（现状速览：对正则代数自对偶尖点表示，Clozel–Harris–Taylor 与 Caraiani 借助 Shimura 簇几何和 Weil 猜想已证明了全部有限位的 Ramanujan 猜想；对一般非代数表示如 Maass 波形，仍是开放大难题，目前无条件最佳界为 Jacquet–Shalika 的 $\lvert\alpha_{v,i}\rvert \lt q_v^{1/2}$、Luo–Rudnick–Sarnak 的 $q_v^{1/2 - 1/(n^2+1)}$，以及 Kim–Sarnak 对 $\mathrm{GL}_2$ 的 $q_v^{7/64}$ 与 $\lambda_1 \ge 975/4096$。）

### 5.2 Arthur 参数：用 Arthur $\mathrm{SL}_2(\mathbb{C})$ 精确度量非缓增性

为什么广义 Ramanujan 猜想在 $\mathrm{GL}_n$ 上**必须**加上"尖点"二字？甚至更惊人的是，对于 $\mathrm{GL}_n$ 之外的经典群（例如辛群 $\mathrm{GSp}_4$），**连真正的尖点自守表示都会公然违背 Ramanujan 猜想**！

看两个最著名的非缓增反例：

**1. $\mathrm{GL}_n(\mathbb{A}_K)$ 上的残余谱（Residual Spectrum）**：完整的离散谱分解为 $L^2_{\mathrm{disc}} = L^2_{\mathrm{cusp}} \oplus L^2_{\mathrm{res}}$。由 Moeglin–Waldspurger（1989）分类，残余谱 $L^2_{\mathrm{res}}$ 由 Eisenstein 级数的留数（所谓 **Speh 表示**）构成，其中最简单的就是**平凡表示 $\mathbf{1}_{\mathrm{GL}_n}$**（它对 $n \ge 2$ 在每个素位都严重非缓增！）。

**2. $\mathrm{GSp}_4(\mathbb{A}_{\mathbb{Q}})$ 上的 Saito–Kurokawa 提升**：把一个权 $2k-2$ 的经典 $\mathrm{GL}_2$ 尖点模形式 $f$ 提升为 $\mathrm{GSp}_4$ 上权 $k$ 的 Siegel 尖点模形式 $F$。它是货真价实的**尖点**表示，但在每个未分歧素数 $p$ 处，它的四个 Satake 参数是 $\{\alpha_p, \alpha_p^{-1}, p^{1/2}, p^{-1/2}\}$——后两个严重偏离单位圆！

非缓增的程度难道是杂乱无章的吗？James Arthur（1989, 2013）发现了一个令人拍案叫绝的刚性定律：**离散谱中一切偏离缓增性的现象，全部由一个额外的代数群 $\mathrm{SL}_2(\mathbb{C})$ 的有限维表示精确量化！**

**定义（Arthur 参数）**：设 $G$ 是局部域或数域 $F$ 上的拟分裂约化群，${}^L G$ 是其朗兰兹对偶群。一个 **Arthur 参数**是一条连续同态

$$\boxed{\;\psi\colon L_F \times \mathrm{SL}_2(\mathbb{C}) \longrightarrow {}^L G,\;}$$

其中：
- 在局部情形 $L_F = W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$（在全局情形 $L_F$ 是假想的全局朗兰兹群）；
- 限制 $\psi|_{L_F}$ 具有**有界像**（即纯粹的**缓增**部分！）；
- 限制到第二个因子（称为 **Arthur $\mathrm{SL}_2(\mathbb{C})$**）是复代数群同态！

给定一个 Arthur 参数 $\psi$，通过将范数特征嵌入 Arthur $\mathrm{SL}_2(\mathbb{C})$ 的对角环面，即得到对应的普通 $L$-参数 $\varphi_\psi\colon L_F \to {}^L G$：

$$\boxed{\;\varphi_\psi(w) := \psi\!\left(w,\, \begin{pmatrix} \lVert w \rVert^{1/2} & 0 \\ 0 & \lVert w \rVert^{-1/2} \end{pmatrix}\right).\;}$$

当 Arthur $\mathrm{SL}_2(\mathbb{C})$ 作用**平凡**时，$\varphi_\psi = \psi|_{L_F}$ 有界，故表示是**缓增的**；当 Arthur $\mathrm{SL}_2(\mathbb{C})$ 作用**非平凡**时，它的最高权恰好精确锁定 Satake 参数偏离单位圆的幂次！

**完整验算 $\mathrm{GL}_n$ 平凡表示 $\mathbf{1}_{\mathrm{GL}_n}$ 的 Satake 参数**：
取 Arthur 参数

$$\psi = \mathbf{1} \boxtimes \operatorname{Sym}^{n-1}\colon W'_F \times \mathrm{SL}_2(\mathbb{C}) \longrightarrow \mathrm{GL}_n(\mathbb{C}),$$

其中 $W'_F$ 平凡作用，Arthur $\mathrm{SL}_2(\mathbb{C})$ 取其唯一的 $n$ 维不可约表示 $\operatorname{Sym}^{n-1}(\mathbb{C}^2)$。对角矩阵 $\operatorname{diag}(a, a^{-1}) \in \mathrm{SL}_2(\mathbb{C})$ 作用在多项式基 $\{X^{n-1}, X^{n-2}Y, \dots, Y^{n-1}\}$ 上的特征值为 $a^{n-1}, a^{n-3}, \dots, a^{-(n-1)}$。代入 $w = \Phi_p$ 与 $a = \lVert \Phi_p \rVert^{1/2} = p^{-1/2}$，立得：

$$\varphi_\psi(\Phi_p) \sim \operatorname{diag}\!\left(p^{-(n-1)/2},\, p^{-(n-3)/2},\, \dots,\, p^{(n-1)/2}\right) \sim \operatorname{diag}\!\left(p^{(n-1)/2},\, p^{(n-3)/2},\, \dots,\, p^{-(n-1)/2}\right)!$$

这**恰好**就是 $\mathrm{GL}_n(\mathbb{Q}_p)$ 平凡表示 $\mathbf{1}_{\mathrm{GL}_n}$ 的全部 $n$ 个 Satake 参数！（再看 Saito–Kurokawa 提升：对 $\mathrm{PGSp}_4$，其对偶群为 $\mathrm{Sp}_4(\mathbb{C})$，Arthur 参数恰为 $\psi = (\varphi_f \boxtimes \mathbf{1}) \oplus (\mathbf{1} \boxtimes \operatorname{Sym}^1)$，瞬间算出 Satake 参数 $\{\alpha_p, \alpha_p^{-1}, p^{1/2}, p^{-1/2}\}$！）

**千万分清两个 $\mathrm{SL}_2(\mathbb{C})$**！把局部 Arthur 参数展开写全，其实是 $W_F \times \mathrm{SL}_2(\mathbb{C})_{\mathrm{Deligne}} \times \mathrm{SL}_2(\mathbb{C})_{\mathrm{Arthur}} \to {}^L G$：

| 比较维度 | Deligne $\mathrm{SL}_2(\mathbb{C})$（在 $W'_F$ 内部） | Arthur $\mathrm{SL}_2(\mathbb{C})$（在 $W'_F$ 外部） |
| :--- | :--- | :--- |
| 物理/几何角色 | 编码局部幂零单值算子 $N$（分歧/退化纤维） | 编码非缓增性与残余/内窥 Arthur 谱包 |
| 在 $\mathrm{GL}_n$ 上取 $\mathbf{1} \boxtimes \operatorname{Sym}^{n-1}$ 的像 | **Steinberg 表示 $\mathrm{St}_n$** | **平凡表示 $\mathbf{1}_{\mathrm{GL}_n}$** |
| 缓增性 | **缓增**（离散系列） | **非缓增**（$n \ge 2$ 时达到最大非缓增界） |
| $L$-因子变化 | 截掉 $N$-像，只留 $\ker N$（例如 $\mathrm{St}_2$ 得 $(1-p^{-(s+1/2)})^{-1}$） | 保留全部对角特征值（例如 $\mathbf{1}_{\mathrm{GL}_2}$ 得 $(1-p^{-(s-1/2)})^{-1}(1-p^{-(s+1/2)})^{-1}$） |

### 5.3 从对称幂自守性到广义 Sato–Tate 分布律

回到缓增（满足 Ramanujan 界）的世界：对一条定义在 $\mathbb{Q}$ 上的**非 CM 椭圆曲线** $E/\mathbb{Q}$（导子 $N$），在每个好约化素数 $p \nmid N$ 处，两个幺正归一化 Satake 参数互为共轭且乘积为 $1$，故唯一确定了一个共轭类

$$A_p \sim \begin{pmatrix} e^{i\theta_p} & 0 \\ 0 & e^{-i\theta_p} \end{pmatrix} \in \mathrm{SU}(2)/\text{共轭}, \qquad \theta_p \in [0, \pi], \qquad \frac{a_p}{2\sqrt{p}} = \cos\theta_p.$$

当素数 $p$ 跑遍无穷时，Frobenius 角 $\theta_p \in [0, \pi]$ 遵循什么统计分布？

**Sato–Tate 定理（Clozel–Harris–Shepherd-Barron–Taylor 2008；Barnet-Lamb–Geraghty–Harris–Taylor 2011；全对称幂自守性由 Newton–Thorne 2021 完结）**：对任意非 CM 椭圆曲线 $E/\mathbb{Q}$，角度序列 $\{\theta_p\}_{p \nmid N}$ 在 $[0, \pi]$ 上关于 **Sato–Tate 测度**

$$\boxed{\;\mathrm{d}\mu_{\mathrm{ST}}(\theta) := \frac{2}{\pi}\sin^2\theta\,\mathrm{d}\theta\;}$$

均匀分布！即对任意子区间 $[\alpha, \beta] \subseteq [0, \pi]$，有

$$\lim_{X \to \infty} \frac{\#\{p \le X \colon p \nmid N,\; \theta_p \in [\alpha, \beta]\}}{\pi(X)} = \frac{2}{\pi}\int_{\alpha}^{\beta} \sin^2\theta\,\mathrm{d}\theta.$$

（注意 $\mu_{\mathrm{ST}}$ 并不是 $[0, \pi]$ 上的均匀分布 $\frac{1}{\pi}\mathrm{d}\theta$，而是紧李群 **$\mathrm{SU}(2)$ 上的 Haar 测度推前到共轭类空间 $\mathrm{SU}(2)^\sharp \cong [0, \pi]$** 所得的 Weyl 积分测度！）

**如何用朗兰兹函子性证明 Sato–Tate？（Serre 1968 纲领的三步推导）**：

**1. Weyl 均匀分布判据**：紧群 $\mathrm{SU}(2)$ 的全部不可约表示恰好是对称幂 $\operatorname{Sym}^m(\mathbb{C}^2)$（$m = 0, 1, 2, \dots$），其特征标（Chebyshev 第二类多项式）

$$\chi_m(\theta) := \operatorname{Tr}\bigl(\operatorname{Sym}^m(A_p)\bigr) = \sum_{j=0}^m e^{i(m-2j)\theta} = \frac{\sin\bigl((m+1)\theta\bigr)}{\sin\theta}$$

构成 $L^2([0, \pi], \mu_{\mathrm{ST}})$ 的标准正交基。由 Peter–Weyl 定理与 Weyl 判据，$\{\theta_p\}$ 按 $\mu_{\mathrm{ST}}$ 均匀分布 $\iff$ 对每一个整数 $m \ge 1$，都有

$$\lim_{X \to \infty} \frac{1}{\pi(X)} \sum_{\substack{p \le X \\ p \nmid N}} \chi_m(\theta_p) = 0.$$

**2. 对数导数与 Tauberian 归约**：回忆[第 7 章](./07-modular-forms-and-modularity.md)与[第 9 章](./09-langlands-reciprocity-and-grh.md)的对称幂 $L$-函数（取幺正归一化）：

$$L\bigl(s, \operatorname{Sym}^m \pi_E\bigr) = \prod_{p \nmid N} \prod_{j=0}^{m} \frac{1}{1 - e^{i(m-2j)\theta_p}\, p^{-s}} \cdot (\text{有限个分歧因子}).$$

取对数导数立得 $-\frac{L'}{L}(s, \operatorname{Sym}^m \pi_E) = \sum_p \chi_m(\theta_p) (\log p)\, p^{-s} + O(1)$（对 $\mathrm{Re}(s) \gt 1$）。与经典素数定理（[第 2s 章](./02s-pnt-perron-zero-free-landau.md)）一模一样：若 $L(s, \operatorname{Sym}^m \pi_E)$ 可以全纯延拓到闭半平面 $\mathrm{Re}(s) \ge 1$ 且在竖线 **$\mathrm{Re}(s) = 1$ 上无零点**，则由 Wiener–Ikehara Tauberian 定理立得 $\sum_{p \le X} \chi_m(\theta_p)\log p = o(X)$，从而 $\frac{1}{\pi(X)}\sum_{p \le X} \chi_m(\theta_p) \to 0$！

**3. 朗兰兹函子性 + Jacquet–Shalika 无零点定理**：对单个 $m$，我们本来根本不知道 $L(s, \operatorname{Sym}^m \pi_E)$ 在 $\mathrm{Re}(s) = 1$ 上解析且非零！但 **Newton–Thorne（2021）** 证明了对一切 $m \ge 1$，$\operatorname{Sym}^m \pi_E$ 确实对应于 $\mathrm{GL}_{m+1}(\mathbb{A}_{\mathbb{Q}})$ 上的一个幺正**尖点**自守表示 $\Pi_m$！于是：
- 由 Godement–Jacquet 定理（[第 8 章](./08-cuspidal-automorphic-representations.md)），$L(s, \Pi_m)$ 是全平面**整函数**；
- 由 **Jacquet–Shalika 无零点定理（1976）**，任何 $\mathrm{GL}_N(\mathbb{A}_K)$ 幺正尖点自守表示的 $L$-函数在边界线 **$\mathrm{Re}(s) = 1$ 上永不为零**！

两相合璧，全部 $m \ge 1$ 的均匀分布条件瞬间全部就位，Sato–Tate 分布律宣告成立！

**广义 Sato–Tate 猜想（Serre）**：对任意动机 $M$（如 $g$ 维阿贝尔簇 $A/\mathbb{Q}$，甚至带 CM 的椭圆曲线），在辛群 $\mathrm{USp}(2g)$ 或正交群中存在一个紧致实李群——**Sato–Tate 群 $G_{\mathrm{ST}}(M)$**（它可能不连通，例如 CM 椭圆曲线的 $G_{\mathrm{ST}} = \mathrm{N}_{\mathrm{SU}(2)}(\mathrm{U}(1)) = \mathrm{U}(1) \rtimes (\mathbb{Z}/2\mathbb{Z})$，反映一半素数惰性给出 $a_p = 0$、另一半分裂按 $\mathrm{U}(1)$ 均匀分布；$g = 2$ 阿贝尔曲面共有 52 种可能的 Sato–Tate 群！）。广义 Sato–Tate 猜想断言，归一化 Frobenius 共轭类按 $G_{\mathrm{ST}}(M)$ 的 Haar 测度在共轭类空间 $G_{\mathrm{ST}}(M)^\sharp$ 上均匀分布——其背后机制完全相同：由朗兰兹函子性导出 $G_{\mathrm{ST}}(M)$ 全部非平凡不可约表示的 $L$-函数在 $\mathrm{Re}(s) = 1$ 上全纯且无零点！

---

## 6. $\lambda = 1/4$ Maass 尖点波形与偶二维 Artin 表示

把视角收束回 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$，我们在[第 5 章](./05-galois-representations-artin-l-functions.md)、[第 7 章](./07-modular-forms-and-modularity.md)和[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)里已经分别见过了全纯模形式、Artin 表示和 Maass 波形。现在借助第 4.2 节的阿基米德 Weil 群 $W_{\mathbb{R}}$，可以把 $\mathrm{GL}_2/\mathbb{Q}$ 上全部**代数型**尖点自守形式拼成一张完整的三联画！

### 6.1 $\mathrm{GL}_2/\mathbb{Q}$ 三大家族的精确对照

考虑 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示 $\pi = \pi_\infty \otimes \bigotimes'_p \pi_p$。决定它是否具有**代数算术起源**（即能否附着 $2$ 维伽罗瓦表示，属于 Clozel 意义下的 **L-代数**表示）的，正是它的无穷远位成分 $\pi_\infty$！

| 家族类型 | 无穷远位 $\pi_\infty$ | $W_{\mathbb{R}}$-参数 $\varphi_\infty$ | 复共轭 $\rho(c)$ 特征值与行列式 | $\Gamma$-因子 $L_\infty(s,\pi)$ | 对应伽罗瓦表示与几何载体 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **权 $k \ge 2$ 全纯尖点形式** | 离散系列 $D_k$ | $\operatorname{Ind}_{\mathbb{C}^\times}^{W_{\mathbb{R}}}((z/\lvert z\rvert)^{k-1})$ | $\{+1, -1\}$，$\det\rho(c)=-1$（**奇**） | $\Gamma_{\mathbb{C}}(s + \frac{k-1}{2})$ | 不可约 $\ell$-进表示（Deligne 1969）；模曲线平展上同调 $H^1_{\text{ét}}(X_1(N))$ |
| **权 $k = 1$ 全纯尖点形式** | 离散系列极限 $D_1$ | $\mathbf{1} \oplus \operatorname{sgn}$ | $\{+1, -1\}$，$\det\rho(c)=-1$（**奇**） | $\Gamma_{\mathbb{R}}(s)\Gamma_{\mathbb{R}}(s+1) = \Gamma_{\mathbb{C}}(s)$ | **奇**二维 Artin 表示（Deligne–Serre 1974）；凝聚上同调 $H^0(X_1(N), \omega)$ |
| **$\lambda = 1/4$ Maass 尖点波形**（$r = 0$） | 幺正主序列（偶/奇） | $\mathbf{1} \oplus \mathbf{1}$ 或 $\operatorname{sgn} \oplus \operatorname{sgn}$ | $\{+1,+1\}$ 或 $\{-1,-1\}$，$\det\rho(c)=+1$（**偶**） | $\Gamma_{\mathbb{R}}(s)^2$ 或 $\Gamma_{\mathbb{R}}(s+1)^2$ | **偶**二维 Artin 表示（**猜想！**）；**无已知代数几何上同调载体** |
| **一般 Maass 尖点波形**（$\lambda \neq 1/4, r \neq 0$） | 幺正主序列 | $\operatorname{sgn}^\varepsilon\lvert\cdot\rvert^{ir} \oplus \operatorname{sgn}^\varepsilon\lvert\cdot\rvert^{-ir}$ | 不对应任何 Artin / 动机表示 | $\Gamma_{\mathbb{R}}(s+\varepsilon+ir)\Gamma_{\mathbb{R}}(s+\varepsilon-ir)$ | **非代数/超越型**（如 $\mathrm{SL}_2(\mathbb{Z})$ 的 $\lambda_1 \approx 91.1413$） |

看这张表最惊艳的地方：
1. 对任何二维复 Artin 表示 $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\mathbb{C})$，因为复共轭 $c \in G_{\mathbb{Q}}$ 满足 $c^2 = 1$，$\rho(c)$ 只能有三种特征值组合：$\{+1, -1\}$（奇表示，$\det\rho(c) = -1$）、$\{+1, +1\}$（全偶表示，$\det\rho(c) = +1$）或 $\{-1, -1\}$（全奇但行列式偶，$\det\rho(c) = +1$）！
2. 奇表示 $\det\rho(c) = -1$ 全部被**权 $1$ 全纯尖点形式**精准接收（Deligne–Serre 1974 完成了模形式 $\to$ Artin，而 Hecke、Langlands–Tunnell 与 Khare–Wintenberger 2009 完成了全部 Artin $\to$ 模形式，双向彻底打通！）；
3. 偶表示 $\det\rho(c) = +1$ 却**绝不可能**对应任何全纯模形式（因为 $\Gamma_{\mathbb{R}}(s)^2$ 与 $\Gamma_{\mathbb{R}}(s+1)^2$ 不是 $\Gamma_{\mathbb{C}}$）——它们在自守侧的唯一归宿，恰恰是双曲拉普拉斯特征值恰好卡在连续谱底端 **$\lambda = \frac{1}{4}$**（即谱参数 $r = 0$）的 **Maass 尖点波形**！

### 6.2 偶二维 Artin 表示 $\longleftrightarrow$ $\lambda = 1/4$ Maass 波形：双向现状与代数性猜想

这条对应关系沿着两个方向呈现出惊人的不对称性：

#### 方向一：偶 Artin 表示 $\longrightarrow$ $\lambda = 1/4$ Maass 波形（构造与可解情形已证）

- **二面体情形（Maass 1949）**：早在 1949 年，Hans Maass 引入 Maass 波形的初衷，正是为了给**实二次域** $K = \mathbb{Q}(\sqrt{D})$（$D \gt 0$）上的 Hecke $L$-函数 $L(s, \chi)$ 找一个自守宿主！当有限阶射线类特征 $\chi$ 在 $K$ 的两个实嵌入处符号相同（同为偶或同为奇）时，诱导二维 Artin 表示 $\rho = \operatorname{Ind}_{G_K}^{G_{\mathbb{Q}}}(\chi)$ 满足 $\det\rho(c) = +1$（偶表示），其 $L$-函数 $L(s, \rho) = L(s, \chi)$ 满足的正是 $\Gamma_{\mathbb{R}}(s)^2$ 或 $\Gamma_{\mathbb{R}}(s+1)^2$ 函数方程；Maass 用不定二次型的非全纯 theta 级数（现称自守诱导 $\operatorname{AI}_{K/\mathbb{Q}}(\chi)$）直接造出了 $\lambda = 1/4$ 的 Maass 尖点波形！
- **四面体与八面体情形（Langlands–Tunnell，1980–1981）**：当 $\rho$ 的射影像 $\operatorname{im}(\bar\rho) \subset \mathrm{PGL}_2(\mathbb{C})$ 是可解群 $A_4$ 或 $S_4$ 时，Langlands 的循环基变换（base change）与 Tunnell 的推进，完全不依赖 $\rho$ 的奇偶性！因此**每一个可解的偶二维 Artin 表示都已无条件证明来自一个 $\lambda = 1/4$ 的 Maass 尖点波形**（从而满足 Artin 猜想！）。
- **二十面体情形（$A_5$）**：当 $\operatorname{im}(\bar\rho) \cong A_5$（不可解！）且 $\det\rho(c) = +1$ 时，由于无法使用 Khare–Wintenberger 依赖的奇表示 $p$-进形变/模曲线几何，目前连"偶 $A_5$ Artin 表示是自守的"这一方向也仍未完全攻克！

#### 方向二：$\lambda = 1/4$ Maass 波形 $\longrightarrow$ 偶 Artin 表示与代数性猜想（极深难题！）

**猜想（$\lambda = 1/4$ Maass 波形的代数性与 Artin 对应）**：设 $f$ 是同余子群 $\Gamma_0(N)$（带有限阶 nebentypus 特征 $\chi$）上的归一化 Hecke–Maass 尖点新形式，满足双曲拉普拉斯特征值 **$\lambda = \frac{1}{4}$**（即 $r = 0$）。则：

**1. 代数性**：$f$ 的全部 Hecke 特征值 $a_p$ 都是**代数整数**（不仅如此，它们都落在某个分圆域内，可写成两个单位根之和，从而自然满足 Ramanujan 界 $\lvert a_p \rvert \le 2$！）；

**2. 互反律**：存在唯一的不可约**偶**二维 Artin 表示 $\rho_f\colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\mathbb{C})$（$\det\rho_f(c) = +1$），使得对所有 $p \nmid N$ 都有 $\operatorname{Tr}\rho_f(\mathrm{Frob}_p) = a_p$ 与 $\det\rho_f(\mathrm{Frob}_p) = \chi(p)$（从而 $L(s, f) = L(s, \rho_f)$）！

**为什么 $\lambda = 1/4$ Maass $\longrightarrow$ Artin 比权 $1$ 全纯 $\longrightarrow$ Artin 难出一个量级？**

把 Deligne–Serre（1974）证明权 $1$ 模形式定理的秘密武器拿出来一对照，症结立刻暴露无遗：
- **权 $1$ 模形式虽然不在平展上同调 $H^1_{\text{ét}}(X_1(N))$ 里，但它依然是全纯的，活在代数曲线的凝聚层上同调 $H^0(X_1(N), \omega)$ 里！** 因此在特征 $p$ 下，它可以乘上 Hasse 不变量 $E_{p-1} \equiv 1 \pmod p$，模 $p$ 同余地抬升成权 $k = p \ge 2$ 的全纯模形式！进而借用 Deligne 定理造出模 $p$ 伽罗瓦表示 $\bar\rho_{f, p}$，再把无穷多个素数 $p$ 的模 $p$ 信息用 Chebotarev 密度定理拼回特征 $0$ 的有限像 Artin 表示！
- **$\lambda = 1/4$ Maass 尖点波形彻底失去了全纯性与代数几何载体！** 它的 $(\mathfrak{g}, K)$-上同调恒为零，既不出现在模曲线 $X_1(N)$ 的 Betti/平展上同调中，也不出现在任何代数向量丛的凝聚上同调中！我们甚至没有一条途径去定义"Maass 波形的模 $p$ 约化"或将它与权 $k \ge 2$ 模形式作 $p$-进同余！正因如此，面对一个由数值计算或迹公式证明存在的 $\lambda = 1/4$ Maass 新形式，当今数学界连"$a_2$ 是不是代数数"都无法一般地判定！

（当代前沿一瞥：为了绕开模曲线无上同调载体的死锁，学者们正尝试借道高阶群或虚二次域上的算术双曲 $3$-流形——如 Calegari–Geraghty 与 Scholze 的挠上同调纲领——把非正则/偶伽罗瓦表示嵌入到更高维局部对称空间的**模 $p$ 挠上同调**中。如果这条路最终打通，将成为朗兰兹互反律超越传统 Shimura 簇/纯动机边界的里程碑！）

---

## 7. 小结

本章补齐了从[第 8 章](./08-cuspidal-automorphic-representations.md)的未分歧 Satake 图像通往[第 9 章](./09-langlands-reciprocity-and-grh.md)全局朗兰兹互反律之间最关键的四块局部与谱理论拼图：

1. **分歧素位的统一语言**：用局部 Weil 群 $W_F$ 替换 $G_F$ 解放了 Frobenius 的复平移，而 Grothendieck $\ell$-进单值定理（$\ell \neq p$）把分歧 $\ell$-进表示无损转化为复线性代数对象——Weil–Deligne 表示 $(r, N)$（满足 $r(w)Nr(w)^{-1} = \lVert w \rVert N$），精准复现了椭圆曲线好约化与 Tate 曲线分裂乘性约化的局部 $L$-因子。
2. **局部朗兰兹对应（LLC）**：Bernstein–Zelevinsky 线段理论把 $\mathrm{GL}_n(F)$ 的全体不可约光滑表示归约到超尖点原子与广义 Steinberg 块；LLC 则给出双射 $\operatorname{rec}_n\colon \operatorname{Irr}(\mathrm{GL}_n(F)) \xrightarrow{\sim} \operatorname{WD}_n^{\mathrm{F\text{-}ss}}(F)$，将超尖点映为不可约 $W_F$-表示、$\mathrm{St}_n$ 映为单 Jordan 块 $\mathrm{Sp}(n)$、Langlands 商映为直和，并无缝衔接 $W_{\mathbb{R}}, W_{\mathbb{C}}$ 的阿基米德分类。
3. **缓增性、Arthur 参数与 Sato–Tate**：缓增性即 $L$-参数在 $W_F$ 上有界（统一了有限位 Ramanujan 与无穷远位 Selberg $\lambda_1 \ge 1/4$）；Arthur 参数 $\psi\colon L_F \times \mathrm{SL}_2(\mathbb{C}) \to {}^L G$ 以 Arthur $\mathrm{SL}_2(\mathbb{C})$ 精确刻画残余谱与 Saito–Kurokawa 等非缓增现象；Newton–Thorne 的全对称幂自守性结合 Jacquet–Shalika 无零点定理，一举锁死椭圆曲线的 Sato–Tate 分布律。
4. **$\lambda = 1/4$ Maass 波形**：它是 $\mathrm{GL}_2/\mathbb{Q}$ 上除全纯权 $k \ge 2$ 和权 $k = 1$ 之外的第三种代数型尖点自守形式，精准对接偶二维 Artin 表示；由于缺乏代数几何上同调载体，从 $\lambda = 1/4$ Maass 波形反推代数性与 Artin 表示，至今仍是朗兰兹纲领最迷人的未解深渊之一。

（后续延伸：当 $v \mid \ell$ 时局部-全局相容性需要 $p$-进 Hodge 理论与权重-单值猜想，见[第 26 章](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)；而正特征函数域上全局与局部朗兰兹对应的完整几何实现，见[第 27 章](./27-function-field-langlands-drinfeld-shtukas.md)。）

---

## 8. 自检问题

### 问题 1（非分裂乘性约化椭圆曲线的 Weil–Deligne 表示与局部 $L$-因子）

设 $E/\mathbb{Q}_p$ 是一条具有**非分裂乘性约化**的椭圆曲线（即它在唯一未分歧二次扩张 $\mathbb{Q}_{p^2}/\mathbb{Q}_p$ 上变为分裂乘性约化，因此是某条分裂 Tate 曲线 $E_0/\mathbb{Q}_p$ 关于未分歧二次特征 $\chi_{\mathrm{ur}}$ 的二次扭转，其中 $\chi_{\mathrm{ur}}(\Phi_p) = -1$）。请写出 $H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell)$（$\ell \neq p$）的 Weil–Deligne 表示 $(r, N)$，验证关系 $r(\Phi_p) N r(\Phi_p)^{-1} = \lVert\Phi_p\rVert N$，并完整算出局部 $L$-因子 $L_p(E, s)$ 与幺正归一化表示 $\operatorname{rec}_2(\pi_{E, p})$。

<details markdown="1">
<summary>点击显示答案</summary>

由于 $E$ 是分裂 Tate 曲线 $E_0$ 关于未分歧二次特征 $\chi_{\mathrm{ur}}\colon W_{\mathbb{Q}_p} \to \{\pm 1\}$（满足 $\chi_{\mathrm{ur}}|_{I_{\mathbb{Q}_p}} = 1$ 且 $\chi_{\mathrm{ur}}(\Phi_p) = -1$）的扭转，其平展上同调满足

$$H^1_{\text{ét}}(E_{\bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell) \cong H^1_{\text{ét}}(E_{0, \bar{\mathbb{Q}}_p}, \mathbb{Q}_\ell) \otimes \chi_{\mathrm{ur}}.$$

直接用第 2.3 节的情形 (b) 乘上 $\chi_{\mathrm{ur}}$，得到 $E$ 的 Weil–Deligne 表示：

$$r(\Phi_p) = \chi_{\mathrm{ur}}(\Phi_p) \begin{pmatrix} 1 & 0 \\ 0 & p \end{pmatrix} = \begin{pmatrix} -1 & 0 \\ 0 & -p \end{pmatrix}, \qquad r\big\rvert_{I_{\mathbb{Q}_p}} = I_2, \qquad N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}.$$

**验证相容关系**：标量因子 $-1$ 在共轭下抵消，故

$$r(\Phi_p)\, N\, r(\Phi_p)^{-1} = \begin{pmatrix} -1 & 0 \\ 0 & -p \end{pmatrix} \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \begin{pmatrix} -1 & 0 \\ 0 & -p^{-1} \end{pmatrix} = \begin{pmatrix} 0 & p^{-1} \\ 0 & 0 \end{pmatrix} = p^{-1} N = \lVert\Phi_p\rVert\, N.$$

**计算局部 $L$-因子**：因为 $r|_{I_{\mathbb{Q}_p}} = I_2$，我们有 $V^{I_{\mathbb{Q}_p},\, N=0} = \ker(N) = \mathbb{C}\cdot f_1$。在此一维子空间上，$r(\Phi_p)f_1 = -f_1$（特征值为 $-1$）。代入定义：

$$L_p(E, s) = \det\!\Bigl(I - p^{-s}\, r(\Phi_p)\,\Big\rvert_{\mathbb{C}\cdot f_1}\Bigr)^{-1} = \frac{1}{1 - (-1)p^{-s}} = \frac{1}{1 + p^{-s}}.$$

这正与非分裂乘性约化椭圆曲线的局部欧拉因子 $(1 + p^{-s})^{-1}$ 完全吻合！

**幺正归一化与 LLC 对应**：乘以 $\lVert\cdot\rVert^{1/2}$ 得到 $r_{\mathrm{unit}} = \chi_{\mathrm{ur}} \otimes r_{\mathrm{Sp}(2)}$，即 $(r_{\mathrm{unit}}, N) = \chi_{\mathrm{ur}} \otimes \mathrm{Sp}(2)$。由局部朗兰兹对应的扭转相容性，自守侧的局部表示正是**二次扭转的 Steinberg 表示** $\pi_{E, p} \cong \mathrm{St}_2 \otimes (\tilde\chi_{\mathrm{ur}} \circ \det)$（其中 $\tilde\chi_{\mathrm{ur}}(x) = (-1)^{v_p(x)}$）。

</details>

### 问题 2（$\mathrm{St}_2$ 与 $\mathbf{1}_{\mathrm{GL}_2}$ 的抛物诱导构造与 LLC 对比）

对非阿基米德局部域 $F$，从归一化抛物诱导的定义出发，验证 $\operatorname{Ind}_B^{\mathrm{GL}_2(F)}(\lvert\cdot\rvert_F^{-1/2} \otimes \lvert\cdot\rvert_F^{1/2})$ 包含一维常数函数空间 $\mathbf{1}_{\mathrm{GL}_2}$ 作为子表示（其商为 $\mathrm{St}_2$），而在交换特征顺序后的 $\operatorname{Ind}_B^{\mathrm{GL}_2(F)}(\lvert\cdot\rvert_F^{1/2} \otimes \lvert\cdot\rvert_F^{-1/2})$ 中 $\mathbf{1}_{\mathrm{GL}_2}$ 成为唯一不可约商（Langlands 商）。随后比较 $\operatorname{rec}_2(\mathrm{St}_2)$ 与 $\operatorname{rec}_2(\mathbf{1}_{\mathrm{GL}_2})$，解释为何二者在 $W_F$ 上完全相同却在缓增性与 $L$-因子上截然不同。

<details markdown="1">
<summary>点击显示答案</summary>

记上三角 Borel 子群 $B = TN$，$m = \begin{pmatrix} a & 0 \\ 0 & d \end{pmatrix} \in T$，$n = \begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix} \in N$。因为 $m n m^{-1} = \begin{pmatrix} 1 & ad^{-1}x \\ 0 & 1 \end{pmatrix}$，模特征为 $\delta_B(m) = \lvert a d^{-1} \rvert_F$，故 $\delta_B(m)^{1/2} = \lvert a \rvert_F^{1/2} \lvert d \rvert_F^{-1/2}$。

**1. 顺序 $(\lvert\cdot\rvert_F^{-1/2}, \lvert\cdot\rvert_F^{1/2})$**：对 $f \in \operatorname{Ind}_B^{\mathrm{GL}_2(F)}(\lvert\cdot\rvert_F^{-1/2} \otimes \lvert\cdot\rvert_F^{1/2})$，定义条件给出

$$f(mng) = \delta_B(m)^{1/2}\, \lvert a \rvert_F^{-1/2} \lvert d \rvert_F^{1/2}\, f(g) = f(g).$$

因此常数函数 $f(g) \equiv c$ 满足诱导条件并在右平移下不变，构成一维子表示 $\mathbf{1}_{\mathrm{GL}_2} \hookrightarrow \mathcal{C}^\infty(B\backslash \mathrm{GL}_2(F))$；其商空间 $\mathcal{C}^\infty(\mathbb{P}^1(F)) / \mathbb{C}$ 即为不可约的 Steinberg 表示 $\mathrm{St}_2$。

**2. 顺序 $(\lvert\cdot\rvert_F^{1/2}, \lvert\cdot\rvert_F^{-1/2})$**：此时条件化为

$$f(mng) = \delta_B(m)^{1/2}\, \lvert a \rvert_F^{1/2} \lvert d \rvert_F^{-1/2}\, f(g) = \delta_B(m)\, f(g).$$

常数函数不再满足条件！相反，由 Iwasawa 分解 $G = BK$（$K = \mathrm{GL}_2(\mathcal{O}_F)$），线性泛函 $\Lambda(f) := \int_K f(k)\,\mathrm{d}k$ 恰好满足右 $\mathrm{GL}_2(F)$-不变性（因 Jacobians 与 $\delta_B(m)$ 恰好抵消！），从而诱导出非零满同态 $\operatorname{Ind}_B^{\mathrm{GL}_2(F)}(\lvert\cdot\rvert_F^{1/2} \otimes \lvert\cdot\rvert_F^{-1/2}) \twoheadrightarrow \mathbf{1}_{\mathrm{GL}_2}$。因两个分段指数满足 $e([\lvert\cdot\rvert_F^{1/2}]) = +1/2 \gt -1/2 = e([\lvert\cdot\rvert_F^{-1/2}])$，$\mathbf{1}_{\mathrm{GL}_2}$ 正是该诱导的唯一不可约 Langlands 商，而 $\ker(\Lambda) \cong \mathrm{St}_2$ 是唯一不可约子表示。

**3. LLC 下的深度对比**：
- $\operatorname{rec}_2(\mathrm{St}_2) = \mathrm{Sp}(2)$：$r = \lVert\cdot\rVert^{1/2} \oplus \lVert\cdot\rVert^{-1/2}$，单值算子 $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix} \neq 0$；
- $\operatorname{rec}_2(\mathbf{1}_{\mathrm{GL}_2})$：$r = \lVert\cdot\rVert^{1/2} \oplus \lVert\cdot\rVert^{-1/2}$，单值算子 $N = 0$。

二者在 $W_F$ 上的表示 $r$ 完全重合，但用 $W'_F = W_F \times \mathrm{SL}_2(\mathbb{C})$ 改写立刻暴露本质差异：
- 对 $\mathrm{St}_2$，非零的 $N$ 把 $\lVert\cdot\rVert^{\pm 1/2}$ 全部吸收进了 Deligne $\mathrm{SL}_2(\mathbb{C})$ 的标准二维表示 $\operatorname{Sym}^1$ 中，从而 $\varphi|_{W_F} = \mathbf{1}$ **有界**（故 $\mathrm{St}_2$ 是**缓增**离散系列！）；同时 $\ker(N)$ 是一维的（$\Phi$ 特征值为 $q^{-1/2}$），故 $L(s, \mathrm{St}_2) = (1 - q^{-(s+1/2)})^{-1}$。
- 对 $\mathbf{1}_{\mathrm{GL}_2}$，由于 $N = 0$，Deligne $\mathrm{SL}_2(\mathbb{C})$ 作用平凡，$\lVert\cdot\rVert^{\pm 1/2}$ 留在 $W_F$ 上导致 $\varphi(W_F)$ **无界**（故 $\mathbf{1}_{\mathrm{GL}_2}$ **非缓增**！）；此时 $\ker(N) = \mathbb{C}^2$ 全空间保留，故 $L(s, \mathbf{1}_{\mathrm{GL}_2}) = (1 - q^{-(s+1/2)})^{-1}(1 - q^{-(s-1/2)})^{-1}$。

</details>

### 问题 3（用 Arthur 参数计算 $\mathbf{1}_{\mathrm{GL}_n}$ 的 Satake 参数与 $L$-函数极点）

由 Arthur 参数 $\psi = \mathbf{1} \boxtimes \operatorname{Sym}^{n-1}\colon L_{\mathbb{Q}} \times \mathrm{SL}_2(\mathbb{C}) \to \mathrm{GL}_n(\mathbb{C})$ 出发，推导 $\mathbf{1}_{\mathrm{GL}_n}$ 在素数 $p$ 处的 Satake 参数与全局 $L$-函数 $L(s, \mathbf{1}_{\mathrm{GL}_n})$；特别地，显式写出 $n = 3$ 时的全部 Satake 参数、$L(s, \mathbf{1}_{\mathrm{GL}_3})$ 的表达式及其全部极点位置，并说明为什么 $\mathrm{GL}_3$ 的尖点自守表示绝不可能具有这些极点。

<details markdown="1">
<summary>点击显示答案</summary>

按第 5.2 节公式，Arthur 参数 $\psi = \mathbf{1} \boxtimes \operatorname{Sym}^{n-1}$ 对应的局部 $L$-参数在素数 $p$ 的几何 Frobenius $\Phi_p$（满足 $\lVert \Phi_p \rVert = p^{-1}$）处取值为

$$\varphi_\psi(\Phi_p) = \operatorname{Sym}^{n-1}\!\begin{pmatrix} p^{-1/2} & 0 \\ 0 & p^{1/2} \end{pmatrix}.$$

在 $\operatorname{Sym}^{n-1}(\mathbb{C}^2)$ 的单项式基 $\{X^{n-1-j} Y^j\}_{j=0}^{n-1}$ 上，对角矩阵 $\operatorname{diag}(p^{-1/2}, p^{1/2})$ 作用在 $X^{n-1-j}Y^j$ 上乘以 $(p^{-1/2})^{n-1-j}(p^{1/2})^j = p^{j - (n-1)/2}$。因此 $\mathbf{1}_{\mathrm{GL}_n}$ 在素数 $p$ 处的全部 $n$ 个 Satake 参数为

$$\alpha_{p, j} = p^{j - (n-1)/2} \qquad (j = 0, 1, \dots, n-1),$$

即 $\bigl\{p^{-(n-1)/2},\, p^{-(n-3)/2},\, \dots,\, p^{(n-1)/2}\bigr\}$。

把所有素数 $p$ 的局部因子乘起来，即得全局 $L$-函数：

$$L(s, \mathbf{1}_{\mathrm{GL}_n}) = \prod_p \prod_{j=0}^{n-1} \frac{1}{1 - p^{j - (n-1)/2}\, p^{-s}} = \prod_{j=0}^{n-1} \zeta\!\left(s + \frac{n-1}{2} - j\right) = \prod_{j=0}^{n-1} \zeta\!\left(s - \frac{n-1}{2} + j\right).$$

**特取 $n = 3$**：
- Satake 参数为 $\bigl\{p,\, 1,\, p^{-1}\bigr\}$（明显严重违背缓增界 $\lvert\alpha_i\rvert = 1$，甚至越过了 Jacquet–Shalika 对尖点表示的界 $\lvert\alpha_i\rvert \lt p^{1/2}$！）；
- 全局 $L$-函数为

$$L(s, \mathbf{1}_{\mathrm{GL}_3}) = \zeta(s - 1)\,\zeta(s)\,\zeta(s + 1).$$

- 由于 $\zeta(z)$ 在 $\mathbb{C}$ 上唯一的极点是在 $z = 1$ 处的单极点（且 $\zeta(z)$ 在 $z = 0, -1, 2, 3$ 均非零！验证：$\zeta(0) = -1/2 \neq 0$，$\zeta(-1) = -1/12 \neq 0$，$\zeta(2) = \pi^2/6 \neq 0$，$\zeta(3) \neq 0$），三个因子的单极点互不抵消，因此 $L(s, \mathbf{1}_{\mathrm{GL}_3})$ 在复平面上恰好有**三个单极点**：

$$s = 2, \qquad s = 1, \qquad s = 0!$$

（若看完备化 $\Lambda(s, \mathbf{1}_{\mathrm{GL}_3}) = \Lambda(s-1)\Lambda(s)\Lambda(s+1)$，则极点位于 $s = 2, 1, 0, -1$，且在 $s=0, 1$ 处分别为二阶极点。）

**为何 $\mathrm{GL}_3$ 尖点自守表示绝无这些极点？**
由 Godement–Jacquet 定理（[第 8 章](./08-cuspidal-automorphic-representations.md)），对任何 $n \ge 2$，$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上幺正**尖点**自守表示的完备 $L$-函数 $\Lambda(s, \pi)$ 必然是**全平面整函数**（无任何极点！），且其欧拉乘积在 $\mathrm{Re}(s) \gt 1$ 上绝对收敛（无极点）；出现 $s = 2$ 等极点，正是 $\mathbf{1}_{\mathrm{GL}_3}$ 属于非尖点**残余谱**（Arthur $\mathrm{SL}_2(\mathbb{C})$ 非平凡！）的铁证。

</details>

### 问题 4（Sato–Tate 测度的矩计算与对称幂 $L$-函数）

设非 CM 椭圆曲线 $E/\mathbb{Q}$ 的归一化 Frobenius 迹为 $t_p := \frac{a_p}{\sqrt{p}} = 2\cos\theta_p \in [-2, 2]$。利用 Sato–Tate 测度 $\mathrm{d}\mu_{\mathrm{ST}}(\theta) = \frac{2}{\pi}\sin^2\theta\,\mathrm{d}\theta$ 与 $\mathrm{SU}(2)$ 不可约特征标 $\chi_m(\theta) = \frac{\sin((m+1)\theta)}{\sin\theta}$：
1. 将 $(2\cos\theta)^2$ 与 $(2\cos\theta)^4$ 显式分解为特征标 $\chi_m(\theta)$ 的非负整数线性组合；
2. 利用特征标正交性，一行算出二阶矩 $\int_0^\pi (2\cos\theta)^2\,\mathrm{d}\mu_{\mathrm{ST}}$ 与四阶矩 $\int_0^\pi (2\cos\theta)^4\,\mathrm{d}\mu_{\mathrm{ST}}$（它们恰好是 Catalan 数 $C_1 = 1, C_2 = 2$！）；
3. 说明要证明经验均值 $\frac{1}{\pi(X)}\sum_{p \le X} (a_p/\sqrt{p})^4 \to 2$，只需知道哪些对称幂 $L$-函数在 $\mathrm{Re}(s) = 1$ 上全纯且非零。

<details markdown="1">
<summary>点击显示答案</summary>

记 $u := e^{i\theta}$，则 $2\cos\theta = u + u^{-1} = \chi_1(\theta)$，而 $\chi_m(\theta) = u^m + u^{m-2} + \cdots + u^{-m}$（Clebsch–Gordan 递推为 $\chi_1 \cdot \chi_m = \chi_{m+1} + \chi_{m-1}$）。

**1. 特征标分解**：
- 对二阶幂：

$$(2\cos\theta)^2 = (u + u^{-1})^2 = (u^2 + 1 + u^{-2}) + 1 = \chi_2(\theta) + \chi_0(\theta).$$

- 对四阶幂，继续展开：

$$(2\cos\theta)^4 = (u + u^{-1})^4 = u^4 + 4u^2 + 6 + 4u^{-2} + u^{-4}.$$

逐项剥离最高次项：
- 减去 $1\cdot\chi_4 = u^4 + u^2 + 1 + u^{-2} + u^{-4}$，余下 $3u^2 + 5 + 3u^{-2}$；
- 再减去 $3\cdot\chi_2 = 3u^2 + 3 + 3u^{-2}$，余下 $2 = 2\cdot\chi_0$！

因此精确分解为

$$(2\cos\theta)^4 = \chi_4(\theta) + 3\,\chi_2(\theta) + 2\,\chi_0(\theta)!$$

（从表示论看，这正是 $\mathrm{SU}(2)$ 张量积分解 $(\mathbb{C}^2)^{\otimes 2} \cong \operatorname{Sym}^2 \oplus \mathbf{1}$ 与 $(\mathbb{C}^2)^{\otimes 4} \cong \operatorname{Sym}^4 \oplus (\operatorname{Sym}^2)^{\oplus 3} \oplus \mathbf{1}^{\oplus 2}$！）

**2. 瞬间算出矩（正交性）**：因为 $\{\chi_m\}_{m \ge 0}$ 是 $L^2([0,\pi], \mu_{\mathrm{ST}})$ 的标准正交基且 $\chi_0(\theta) \equiv 1$，有 $\int_0^\pi \chi_m(\theta)\,\mathrm{d}\mu_{\mathrm{ST}} = \delta_{m, 0}$！直接读取 $\chi_0$ 的系数即得：

$$\int_0^\pi (2\cos\theta)^2\,\mathrm{d}\mu_{\mathrm{ST}} = 1 = C_1, \qquad \int_0^\pi (2\cos\theta)^4\,\mathrm{d}\mu_{\mathrm{ST}} = 2 = C_2!$$

（一般地，对任意偶阶矩 $\int_0^\pi (2\cos\theta)^{2k}\,\mathrm{d}\mu_{\mathrm{ST}} = \frac{1}{k+1}\binom{2k}{k} = C_k$，即第 $k$ 个 Catalan 数；而所有奇阶矩因 $\chi_0$ 不出现恒为 $0$！）

**3. 所需的对称幂 $L$-函数**：由 $(a_p/\sqrt{p})^4 = 2 + 3\chi_2(\theta_p) + \chi_4(\theta_p)$，经验均值满足

$$\frac{1}{\pi(X)} \sum_{\substack{p \le X \\ p \nmid N}} \left(\frac{a_p}{\sqrt{p}}\right)^4 = 2 + \frac{3}{\pi(X)} \sum_{p \le X} \chi_2(\theta_p) + \frac{1}{\pi(X)} \sum_{p \le X} \chi_4(\theta_p) + o(1).$$

因此只需 $\operatorname{Sym}^2 \pi_E$ 与 $\operatorname{Sym}^4 \pi_E$ 两个对称幂 $L$-函数 $L(s, \operatorname{Sym}^2 \pi_E)$ 与 $L(s, \operatorname{Sym}^4 \pi_E)$ 在 $\mathrm{Re}(s) \ge 1$ 上全纯且在 $\mathrm{Re}(s) = 1$ 上非零，由 Wiener–Ikehara 定理即得 $\frac{1}{\pi(X)}\sum \chi_2(\theta_p) \to 0$ 与 $\frac{1}{\pi(X)}\sum \chi_4(\theta_p) \to 0$，从而四阶矩收敛到 $2$！（历史上 Gelbart–Jacquet 1978 证明了 $\operatorname{Sym}^2$，Kim 2003 证明了 $\operatorname{Sym}^4$，远早于一般 $m$ 的 Sato–Tate 证明！）

</details>

### 问题 5（区分 $\mathrm{GL}_2/\mathbb{Q}$ 的三类代数型尖点自守形式与 Maass $\lambda=1/4$ 障碍）

设 $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\mathbb{C})$ 是一个不可约二维 Artin 表示，复共轭为 $c \in G_{\mathbb{Q}}$。
1. 请从 $c^2 = 1$ 出发分类 $\rho|_{W_{\mathbb{R}}}$ 的全部可能形态，并写出对应的 $\Gamma$-因子 $L_\infty(s, \rho)$；
2. 指出这几种形态各自对应的 $\mathrm{GL}_2(\mathbb{R})$ 局部表示 $\pi_\infty$ 与经典自守形式（权 $1$ 全纯形式 vs 偶/奇 $\lambda=1/4$ Maass 波形），并与权 $k \ge 2$ 全纯形式作对照；
3. 简明解释为何 Deligne–Serre（1974）的同余法能把权 $1$ 全纯形式映到奇 Artin 表示，却对 $\lambda = 1/4$ Maass 尖点波形彻底失效。

<details markdown="1">
<summary>点击显示答案</summary>

**1. $W_{\mathbb{R}}$ 限制分类与 $\Gamma$-因子**：因为 $\rho$ 是 Artin 表示（具有有限像），其限制 $\rho|_{W_{\mathbb{R}}}$ 必须通过商群 $W_{\mathbb{R}} / \mathbb{C}^\times \cong \operatorname{Gal}(\mathbb{C}/\mathbb{R}) = \{1, c\}$ 分解！由于 $c^2 = 1$，线性算子 $\rho(c)$ 必可对角化，特征值只可能取 $+1$ 或 $-1$。不计顺序恰好有三种可能：
- **特征值 $\{+1, -1\}$**（$\det\rho(c) = -1$，**奇** Artin 表示）：$\rho|_{W_{\mathbb{R}}} \cong \mathbf{1} \oplus \operatorname{sgn}$，其 $\Gamma$-因子为

$$L_\infty(s, \rho) = \Gamma_{\mathbb{R}}(s)\,\Gamma_{\mathbb{R}}(s+1) = \Gamma_{\mathbb{C}}(s) = 2(2\pi)^{-s}\Gamma(s).$$

- **特征值 $\{+1, +1\}$**（$\det\rho(c) = +1$，**偶** Artin 表示，全偶型）：$\rho|_{W_{\mathbb{R}}} \cong \mathbf{1} \oplus \mathbf{1}$，其 $\Gamma$-因子为

$$L_\infty(s, \rho) = \Gamma_{\mathbb{R}}(s)^2 = \pi^{-s}\,\Gamma\!\left(\frac{s}{2}\right)^2.$$

- **特征值 $\{-1, -1\}$**（$\det\rho(c) = +1$，**偶** Artin 表示，全奇型）：$\rho|_{W_{\mathbb{R}}} \cong \operatorname{sgn} \oplus \operatorname{sgn}$，其 $\Gamma$-因子为

$$L_\infty(s, \rho) = \Gamma_{\mathbb{R}}(s+1)^2 = \pi^{-(s+1)}\,\Gamma\!\left(\frac{s+1}{2}\right)^2.$$

**2. 自守侧对照**：
- $\mathbf{1} \oplus \operatorname{sgn}$ 对应 $\mathrm{GL}_2(\mathbb{R})$ 的**离散系列极限 $D_1$**，即**权 $k = 1$ 全纯尖点模形式**；
- $\mathbf{1} \oplus \mathbf{1}$ 对应**偶** $\lambda = 1/4$（$r = 0$）**Maass 尖点波形**（满足 $f(-\bar z) = +f(z)$）；
- $\operatorname{sgn} \oplus \operatorname{sgn}$ 对应**奇** $\lambda = 1/4$（$r = 0$）**Maass 尖点波形**（满足 $f(-\bar z) = -f(z)$）；
- 而**权 $k \ge 2$ 全纯尖点模形式**对应的是不可约 $2$ 维 $W_{\mathbb{R}}$-表示 $\operatorname{Ind}_{\mathbb{C}^\times}^{W_{\mathbb{R}}}((z/\lvert z\rvert)^{k-1})$（它在 $\mathbb{C}^\times$ 上非平凡，故绝非有限像 Artin 表示，而是真正无限像的 $\ell$-进伽罗瓦表示！），$\Gamma$-因子为 $\Gamma_{\mathbb{C}}(s + \frac{k-1}{2})$。

**3. Deligne–Serre 同余法失效的根源**：权 $k = 1$ 全纯尖点形式虽然不在模曲线 $X_1(N)$ 的 Betti/平展上同调中，但它是全纯截面，落在线丛的**代数凝聚上同调 $H^0(X_1(N), \omega)$** 里；因此在整模型上可以模 $p$ 约化并乘以 Hasse 不变量 $E_{p-1} \equiv 1 \pmod p$，将其模 $p$ 抬升到权 $p \ge 2$ 的全纯模形式空间，进而借用 Deligne 定理构造模 $p$ 伽罗瓦表示并拼出特征 $0$ 的 Artin 表示。

反观 $\lambda = 1/4$ 的 Maass 尖点波形，它是**非全纯的实解析函数**，其 $(\mathfrak{g}, K)$-上同调恒为零，在代数曲线 $X_1(N)$ 上既没有平展上同调实现，也没有凝聚层上同调实现。因此不存在天然的整结构、模 $p$ 约化或乘以 Hasse 不变量向高权全纯形式抬升的同余通道——连 Hecke 特征值 $a_p$ 是否为代数数都无法用经典模曲线几何直接触及！

</details>

---

## 9. 参考

1. J. Tate, *Number Theoretic Background*, in *Automorphic Forms, Representations and $L$-Functions* (Corvallis, 1977), Proc. Sympos. Pure Math. 33, Part 2, AMS, 1979, pp. 3–26（Weil 群、Weil–Deligne 表示与局部 $L$/$\varepsilon$-因子的奠基综述）.
2. S. S. Kudla, *The Local Langlands Correspondence: The Non-Archimedean Case*, in *Motives* (Seattle, 1991), Proc. Sympos. Pure Math. 55, Part 2, AMS, 1994, pp. 365–391（Bernstein–Zelevinsky 线段分类与 LLC 的最清晰导引）.
3. M. Harris & R. Taylor, *The Geometry and Cohomology of Some Simple Shimura Varieties*, Annals of Mathematics Studies 151, Princeton Univ. Press, 2001；G. Henniart, *Une preuve simple des conjectures de Langlands pour $\mathrm{GL}(n)$ sur un corps $p$-adique*, Invent. Math. 139 (2000), 439–455；P. Scholze, *The Local Langlands Correspondence for $\mathrm{GL}_n$ over $p$-adic Fields*, Invent. Math. 192 (2013), 663–715（$\mathrm{GL}_n(F)$ 局部朗兰兹对应的三大证明里程碑）.
4. J. Arthur, *The Endoscopic Classification of Representations: Orthogonal and Symplectic Groups*, AMS Colloquium Publications 61, 2013（Arthur 参数、Arthur 谱包与非缓增离散谱的系统理论）.
5. D. Bump, *Automorphic Forms and Representations*, Cambridge Univ. Press, 1997（第 2–4 章：$\mathrm{GL}_2(\mathbb{R})$ 离散/主序列、$\mathrm{GL}_2(\mathbb{Q}_p)$ 光滑表示与 Steinberg 表示）；S. Gelbart, *Automorphic Forms on Adele Groups*, Annals of Mathematics Studies 83, Princeton Univ. Press, 1975.
6. P. Deligne & J.-P. Serre, *Formes modulaires de poids $1$*, Ann. Sci. Éc. Norm. Supér. 7 (1974), 507–530（权 $1$ 全纯模形式与奇二维 Artin 表示的经典构造）.
7. L. Clozel, *Motifs et formes automorphes: applications du principe de fonctorialité*, in *Automorphic Forms, Shimura Varieties, and $L$-functions*, Vol. I, Academic Press, 1990, pp. 77–159（代数型自守表示、纯度与 $\lambda=1/4$ Maass 代数性框架）.
8. T. Barnet-Lamb, D. Geraghty, M. Harris & R. Taylor, *A Family of Calabi–Yau Varieties and Potential Automorphy II*, Publ. RIMS 47 (2011), 29–98；J. Newton & J. A. Thorne, *Symmetric Power Functoriality for Holomorphic Modular Forms* (I & II), Publ. Math. IHÉS 134 (2021), 1–116 & 117–152（全对称幂自守性与 Sato–Tate 分布律的最终完结）.
