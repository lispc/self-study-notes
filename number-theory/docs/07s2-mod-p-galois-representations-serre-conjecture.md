# 模 $p$ 伽罗瓦表示、Serre 模性猜想与 Taylor–Wiles 方法

> **路线图位置**：数论与自守形式 · 第五篇 · 第 7s2 章（第 7 章的第二篇补充）
> **前置知识**：[第 5 章 伽罗瓦表示与 Artin L-函数](./05-galois-representations-artin-l-functions.md)（分解群、惰性群、Frobenius、$\ell$-进表示）、[第 5s 章 Galois 上同调与 Selmer 群](./05s-galois-cohomology-selmer-euler-systems.md)（$H^1$、局部条件、Deligne 表示的模 $\lambda$ 约化）、[第 7 章 模形式与模性](./07-modular-forms-and-modularity.md)（Hecke 本征形式、$S_k(\Gamma_0(N))$、费马大定理纲要）、[第 17 章 分歧理论与局部域](./17-dedekind-domains-ramification-local-fields.md)（高阶分歧群）、[第 22 章 椭圆曲线算术进阶](./22-elliptic-curves-arithmetic-advanced.md)（Weil 配对、约化类型）
> **学习目标**：理解模形式与椭圆曲线如何产生模 $p$ 伽罗瓦表示 $\bar\rho\colon G_{\mathbb{Q}}\to\mathrm{GL}_2(\overline{\mathbb{F}}_p)$；准确陈述 Serre 模性猜想的弱形式与强形式（水平 $N(\bar\rho)$、权 $k(\bar\rho)$ 的配方）；用 Tate 曲线判别法手算降水平，并重新审视费马大定理的逻辑链；掌握 Mazur 形变环、$R=\mathbb{T}$ 与 Taylor–Wiles 补丁法的核心计数（"奇"条件恰好在这里起作用）；了解 Khare–Wintenberger 证明 Serre 猜想的"换素数归纳"策略。

---

## 1. 一句话总结

**每一个奇的、不可约的二维模 $p$ 伽罗瓦表示 $\bar\rho\colon G_{\mathbb{Q}}\to\mathrm{GL}_2(\overline{\mathbb{F}}_p)$ 都来自一个模形式，并且 Serre 还从 $\bar\rho$ 本身的分歧数据精确地预言了这个模形式的水平与权；这一猜想由 Khare–Wintenberger（2009，借助 Kisin 的工作）证明，其核心引擎是 Wiles 开创的"$R=\mathbb{T}$"模性提升定理。**

第 7 章把费马大定理写成了"Frey 曲线 + Ribet 降水平 + $\dim S_2(\Gamma_0(2))=0$ + Wiles"四步，其中第二步只被一笔带过为"Serre $\varepsilon$-猜想的特例"。本章把这句话完整展开：$\varepsilon$-猜想正是 Serre 猜想强形式里"水平配方"的一部分，而 Wiles 的 $R=\mathbb{T}$ 则是证明整个猜想的发动机。

---

## 2. 从 $\ell$-进表示到模 $p$ 表示

### 2.1 模形式的伽罗瓦表示及其约化

设 $f=\sum a_n q^n\in S_k(\Gamma_0(N))$ 是归一化 Hecke 新形式，其系数生成数域 $K_f$。Eichler–Shimura（$k=2$）与 Deligne（$k\ge 2$）构造了：对 $K_f$ 的任意素位 $\lambda\mid p$，存在连续表示

$$\rho_{f,\lambda}\colon G_{\mathbb{Q}}\longrightarrow \mathrm{GL}_2(K_{f,\lambda}),$$

它在 $Np$ 之外不分歧，且对每个素数 $\ell\nmid Np$，

$$\det\bigl(X-\rho_{f,\lambda}(\mathrm{Frob}_\ell)\bigr)=X^2-a_\ell X+\ell^{k-1}.$$

特别地 $\operatorname{tr}\rho_{f,\lambda}(\mathrm{Frob}_\ell)=a_\ell$，$\det\rho_{f,\lambda}=\chi_p^{k-1}$，其中 $\chi_p\colon G_{\mathbb{Q}}\to\mathbb{Z}_p^\times$ 是 $p$-进分圆特征（$\sigma(\zeta)=\zeta^{\chi_p(\sigma)}$ 对一切 $p$ 幂次单位根 $\zeta$）。

因为 $G_{\mathbb{Q}}$ 紧致，它在 $K_{f,\lambda}^2$ 中保持某个格 $\mathcal{O}_\lambda^2$；把矩阵元素模 $\lambda$ 约化，就得到

$$\bar\rho_{f,\lambda}\colon G_{\mathbb{Q}}\longrightarrow\mathrm{GL}_2(\mathbb{F}_\lambda),\qquad \mathbb{F}_\lambda=\mathcal{O}_\lambda/\lambda .$$

不同的格可能给出不同构的约化，但它们的**半单化**相同：$\bar\rho^{\mathrm{ss}}$ 的特征多项式在稠密的 Frobenius 集合上都等于 $X^2-\bar a_\ell X+\ell^{k-1}$（Chebotarev 密度定理，见[第 18 章](./18-class-field-theory-chebotarev.md)），而 **Brauer–Nesbitt 定理**保证：域上有限群（或紧群的连续）表示的半单化由所有元素的特征多项式唯一决定。因此当 $\bar\rho$ 不可约时，它在同构意义下是良定义的。

### 2.2 椭圆曲线的模 $p$ 表示

对 $E/\mathbb{Q}$ 和素数 $p$，$p$-挠点群 $E[p]\cong(\mathbb{Z}/p)^2$ 带有 $G_{\mathbb{Q}}$ 作用，直接给出

$$\bar\rho_{E,p}\colon G_{\mathbb{Q}}\longrightarrow\operatorname{Aut}(E[p])\cong\mathrm{GL}_2(\mathbb{F}_p),$$

不需要选格。它在 $pN_E$ 之外不分歧；由 Weil 配对（[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)）有 $\det\bar\rho_{E,p}=\bar\chi_p$（模 $p$ 分圆特征），而 $\operatorname{tr}\bar\rho_{E,p}(\mathrm{Frob}_\ell)\equiv a_\ell(E)\pmod p$。

一个基本事实：$\bar\rho_{E,p}$ 可约（即保持一条直线）当且仅当 $E$ 具有 $\mathbb{Q}$-有理的 $p$-同源。Mazur 的同源定理（1978）说：$E/\mathbb{Q}$ 的有理循环同源次数只能取有限个值，其中素数次只可能是 $p\in\{2,3,5,7,11,13,17,19,37,43,67,163\}$，而 $4p$（$p\ge 5$）型的循环同源根本不存在。特别地，若 $E$ 的 $2$-挠点全部有理，则对 $p\ge 5$，$\bar\rho_{E,p}$ 不可约（否则把 $p$-同源与 $2$-挠点结构拼接，会在同源类里产生一条有理循环 $4p$-同源）。注意仅有半稳定性是不够的：下面的 `11a1` 半稳定，却有有理 $5$-同源。

### 2.3 "奇"条件

设 $c\in G_{\mathbb{Q}}$ 是复共轭。它作用在单位根上是取逆，所以 $\chi_p(c)=-1$。于是对上面两类表示都有

$$\det\rho_{f,\lambda}(c)=(-1)^{k-1}=-1\quad(k\text{ 偶}),\qquad \det\bar\rho_{E,p}(c)=\bar\chi_p(c)=-1.$$

（对带特征 $\varepsilon$ 的 $f\in S_k(\Gamma_1(N))$，$\det\rho=\varepsilon\chi_p^{k-1}$，而 $S_k(N,\varepsilon)\ne 0$ 迫使 $\varepsilon(-1)=(-1)^k$，结论不变。）称满足 $\det\bar\rho(c)=-1$ 的表示为**奇的（odd）**。当 $p$ 为奇素数时，$c^2=1$ 且行列式为 $-1$ 意味着 $\bar\rho(c)$ 共轭于 $\mathrm{diag}(1,-1)$。

奇性是"来自全纯模形式"的指纹。偶的二维表示（$\bar\rho(c)=\pm I$）被猜想对应 Laplace 本征值为 $1/4$ 的 Maass 波形（[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)），后者没有代数结构可供约化，这类问题至今基本开放。

### 2.4 算例一：Ramanujan 同余与可约的 $\bar\rho$

第 7 章的 $\Delta=\sum\tau(n)q^n\in S_{12}(\mathrm{SL}_2(\mathbb{Z}))$ 满足 Ramanujan 同余

$$\tau(n)\equiv\sigma_{11}(n)\pmod{691}\qquad(\text{对一切 }n\ge 1).$$

例如 $\tau(2)-\sigma_{11}(2)=-24-2049=-3\cdot 691$，$\tau(3)-\sigma_{11}(3)=252-177148=-256\cdot 691$。于是对 $\ell\ne 691$，$\operatorname{tr}\bar\rho_{\Delta,691}(\mathrm{Frob}_\ell)\equiv 1+\ell^{11}$，$\det\equiv\ell^{11}$，这恰好是 $\mathbf 1\oplus\bar\chi_{691}^{11}$ 的特征多项式。由 Brauer–Nesbitt：

$$\bar\rho_{\Delta,691}^{\mathrm{ss}}\cong\mathbf 1\oplus\bar\chi_{691}^{11}.$$

这是**可约**（"Eisenstein 型"）约化：$\Delta$ 与 Eisenstein 级数 $E_{12}$ 模 $691$ 同余，而 $691$ 正是 $B_{12}$ 的分子。Ribet（1976）的天才之处是：选取合适的格使约化**非分裂**，那个非平凡扩张类恰好构造出 $\mathbb{Q}(\zeta_{691})$ 上的一个非平凡非分歧 $691$-扩张，证明了 Herbrand 定理的逆命题（见[第 23 章](./23-p-adic-l-functions-iwasawa-theory.md)）。Serre 猜想只处理**不可约**情形，可约情形属于另一套（Eisenstein 理想）理论。

### 2.5 算例二：$\Delta$ 模 $11$ 与椭圆曲线 `11a1`

设 $E=$ `11a1`：$y^2+y=x^3-x^2-10x-20$，导子 $11$，$\Delta_E=-11^5$，对应的权 2 新形式是

$$f_{11}=q\prod_{n\ge 1}(1-q^n)^2(1-q^{11n})^2=q-2q^2-q^3+2q^4+q^5+2q^6-2q^7-2q^9-2q^{10}+q^{11}+\cdots$$

逐项比较 $\Delta$ 的系数 $\tau(n)=1,-24,252,-1472,4830,-6048,-16744,\dots$，会发现一个惊人的同余：

$$\tau(n)\equiv a_n(f_{11})\pmod{11}\qquad(\text{对一切 }n\ge 1).$$

例如 $\tau(2)=-24\equiv -2$，$\tau(5)=4830=11\cdot 439+1\equiv 1$，$\tau(7)=-16744\equiv -2$，甚至 $\tau(11)=534612=11\cdot 48601+1\equiv 1=a_{11}(f_{11})$（笔者用 $q$-展开验算了 $n\lt 60$ 的全部系数）。因此

$$\bar\rho_{\Delta,11}\cong\bar\rho_{E,11}.$$

同一个模 $11$ 表示同时来自"水平 $1$、权 $12$"与"水平 $11$、权 $2$"的两个形式。哪一组才是"最本质"的？Serre 猜想的强形式正是要回答这个问题（答案见第 3.4 节：水平 $1$、权 $12$）。顺带一提，`11a1` 有有理 $5$-挠点，因此 $\bar\rho_{E,5}^{\mathrm{ss}}\cong\mathbf 1\oplus\bar\chi_5$，即对 $\ell\ne 11$ 有 $a_\ell(E)\equiv 1+\ell\pmod 5$（如 $a_2=-2\equiv 3$，$a_{13}=4\equiv 14$），又是一个可约例子。

---

## 3. Serre 模性猜想（1973 年提出，1987 年完整发表）

### 3.1 弱形式

**猜想（Serre，弱形式）**：设 $\bar\rho\colon G_{\mathbb{Q}}\to\mathrm{GL}_2(\overline{\mathbb{F}}_p)$ 连续、不可约且为奇。则存在某个 Hecke 本征新形式 $f$（某个权、某个水平）及素位 $\lambda\mid p$，使 $\bar\rho\cong\bar\rho_{f,\lambda}$。

这里"连续"意味着 $\bar\rho$ 的像是有限群，因此 $\bar\rho$ 通过某个有限伽罗瓦扩张 $K/\mathbb{Q}$ 分解，问题本质上是：**一个具有二维奇表示的有限伽罗瓦扩张，其 Frobenius 迹是否总能由某个模形式的 Fourier 系数模 $p$ 读出来？**这是"非阿贝尔类域论"的一个模 $p$ 版本。

### 3.2 强形式：水平配方

Serre 的真正创见是：他从 $\bar\rho$ 自身读出了"最小"的水平、权与特征。

**水平**取 $\bar\rho$ 的**素数到 $p$ 的 Artin 导子**。对 $\ell\ne p$，设 $V=\overline{\mathbb{F}}_p^2$ 为表示空间，$I_\ell$ 为惰性群，$V^{I_\ell}$ 为惰性不变量，定义

$$n(\ell,\bar\rho)=\dim V-\dim V^{I_\ell}+\operatorname{sw}_\ell(V),\qquad N(\bar\rho)=\prod_{\ell\ne p}\ell^{\,n(\ell,\bar\rho)},$$

其中 Swan 导子 $\operatorname{sw}_\ell(V)$ 衡量野分歧（由[第 17 章](./17-dedekind-domains-ramification-local-fields.md)的高阶分歧群决定，驯分歧时为 $0$）。$N(\bar\rho)$ 只依赖 $\bar\rho$ 在 $p$ 以外各素数处的局部行为，而且**故意不含 $p$**。

**特征**由行列式决定：$\det\bar\rho=\varepsilon\,\bar\chi_p^{\,k-1}$，其中 $\varepsilon$ 是模 $N(\bar\rho)$ 的 Dirichlet 特征。

### 3.3 强形式：权配方

**权** $k(\bar\rho)$ 只依赖 $\bar\rho\vert_{I_p}$（$p$ 处惰性群上的限制）。设 $\omega=\bar\chi_p\vert_{I_p}$ 为一级基本特征，$\omega_2$ 为二级基本特征（$I_p$ 的驯商到 $\mathbb{F}_{p^2}^\times$ 的特征，满足 $\omega_2^{p+1}=\omega$）。对 $p\ge 3$，在用 $\bar\chi_p$ 的适当幂扭转后，可以化归为两种基本情形（Serre 的完整配方给出 $2\le k(\bar\rho)\le p^2-1$，这里只列 $2\le k\le p+1$ 的部分）：

**(a) 超奇异型**：若

$$\bar\rho\vert_{I_p}\cong\omega_2^{\,k-1}\oplus\omega_2^{\,p(k-1)},\qquad 2\le k\le p,$$

则 $k(\bar\rho)=k$。

**(b) 寻常型**：若

$$\bar\rho\vert_{I_p}\cong\begin{pmatrix}\omega^{k-1}&\ast\\0&1\end{pmatrix},\qquad 2\le k\le p,$$

则 $k(\bar\rho)=k$；唯一的例外是 $k=2$ 且扩张类 $\ast$ 是"**很分歧的**"（très ramifié），此时 $k(\bar\rho)=p+1$。

对椭圆曲线（$p\ge 3$），这套配方化为非常实用的形式：

| $E$ 在 $p$ 处的约化 | $k(\bar\rho_{E,p})$ |
| --- | --- |
| 好约化 | $2$ |
| 乘性约化，且 $p\mid v_p(\Delta_{\min})$ | $2$ |
| 乘性约化，且 $p\nmid v_p(\Delta_{\min})$ | $p+1$ |

而在 $\ell\ne p$ 处，若 $E$ 在 $\ell$ 为乘性约化，则 $n(\ell,\bar\rho_{E,p})=0$ 当且仅当 $p\mid v_\ell(\Delta_{\min})$，否则为 $1$（第 4.1 节推导）。

**猜想（Serre，强形式）**：在弱形式的假设下，$\bar\rho$ 来自一个权为 $k(\bar\rho)$、水平为 $N(\bar\rho)$、特征为 $\varepsilon$ 的本征形式。

### 3.4 回到算例二

用上面的配方处理 $\bar\rho=\bar\rho_{E,11}$（$E=$ `11a1`，$\Delta_E=-11^5$）。它不可约，因为 `11a` 同源类只有 $5$-同源。

- **水平**：$E$ 只在 $11$ 处坏约化，而 $11=p$ 不计入 $N(\bar\rho)$，所以 $N(\bar\rho)=1$。
- **权**：$E$ 在 $p=11$ 处是乘性约化，$v_{11}(\Delta_{\min})=5$，而 $11\nmid 5$，所以 $k(\bar\rho)=p+1=12$。

Serre 预言 $\bar\rho_{E,11}$ 来自 $S_{12}(\mathrm{SL}_2(\mathbb{Z}))=\mathbb{C}\Delta$，这正是 2.5 节验证的同余。"水平 $Np$、权 $2$"与"水平 $N$、权 $p+1$"之间的这种转换是模 $p$ 模形式理论中的标准现象（Serre、Ribet），它说明**"水平中的 $p$"可以被"权"吸收**，这也是为什么配方里 $N(\bar\rho)$ 不含 $p$。

### 3.5 一个必要的检验：水平 1、小素数

由于 $\dim S_k(\mathrm{SL}_2(\mathbb{Z}))=0$ 对 $k\lt 12$ 与 $k=14$ 成立，而任何 $\bar\rho$ 都是某个权 $\le p+1$ 的形式的分圆扭转，强形式预言：**对 $p\le 7$，不存在在 $p$ 之外不分歧的、不可约奇表示 $\bar\rho\colon G_{\mathbb{Q}}\to\mathrm{GL}_2(\overline{\mathbb{F}}_p)$**。对 $p=2$ 这是 Tate（1973）的定理，对 $p=3$ 是 Serre 的定理，二者都用 Odlyzko 判别式下界：若这样的 $\bar\rho$ 存在，其像对应的伽罗瓦扩张 $K/\mathbb{Q}$ 只在 $p$ 处分歧，分歧受控导致根判别式 $\lvert D_K\rvert^{1/[K:\mathbb{Q}]}$ 有上界，而 Odlyzko 下界随次数增长而增大，二者冲突（再辅以有限群论的逐一排除）。这些"空集"情形将成为 Khare 归纳法的**地基**（第 6 节）。

---

## 4. 弱形式推出强形式：降水平与费马大定理

### 4.1 Tate 曲线判别法

设 $\ell\ne p$，$E$ 在 $\ell$ 处分裂乘性约化。Tate 一致化给出 $G_{\mathbb{Q}_\ell}$-等变同构 $E(\overline{\mathbb{Q}}_\ell)\cong\overline{\mathbb{Q}}_\ell^\times/q_E^{\mathbb{Z}}$，其中 Tate 参数 $q_E\in\mathbb{Q}_\ell^\times$ 满足 $v_\ell(q_E)=-v_\ell(j_E)=v_\ell(\Delta_{\min})$（乘性约化时 $c_4$ 是单位，$j=c_4^3/\Delta$）。于是 $E[p]$ 由 $\{\zeta_p^a\,(q_E^{1/p})^b\}$ 组成，形成 $G_{\mathbb{Q}_\ell}$-模的正合列

$$0\longrightarrow\mu_p\longrightarrow E[p]\longrightarrow\mathbb{Z}/p\longrightarrow 0,$$

其扩张类就是 $q_E$ 在 Kummer 群 $H^1(\mathbb{Q}_\ell,\mu_p)=\mathbb{Q}_\ell^\times/(\mathbb{Q}_\ell^\times)^p$ 中的像。因为 $\ell\ne p$，$\mathbb{Q}_\ell^\times=\ell^{\mathbb{Z}}\times\mu_{\ell-1}\times(1+\ell\mathbb{Z}_\ell)$ 中第三个因子 $p$-可除，单位的 $p$ 次根只生成非分歧扩张；所以

$$\bar\rho_{E,p}\text{ 在 }\ell\text{ 处不分歧}\iff\mathbb{Q}_\ell(q_E^{1/p})/\mathbb{Q}_\ell\text{ 非分歧}\iff p\mid v_\ell(q_E)=v_\ell(\Delta_{\min}).$$

（非分裂乘性约化只差一个非分歧二次扭转，结论相同。）在 $\ell=p$ 处同样的论证给出：$p\mid v_p(\Delta_{\min})$ 时 $\bar\rho\vert_{G_{\mathbb{Q}_p}}$ 来自有限平坦群概形（"少分歧"，peu ramifié），对应 3.3 节表格中的权 $2$。

### 4.2 Ribet 降水平定理

**定理（Ribet，1990）**：设 $f\in S_2(\Gamma_0(N\ell))$ 是新形式，$\ell\nmid N$，$p\ne\ell$ 为奇素数，$\bar\rho_{f,\lambda}$ 不可约且在 $\ell$ 处不分歧。则存在新形式 $g\in S_2(\Gamma_0(M))$，$M\mid N$，使 $\bar\rho_{g,\lambda'}\cong\bar\rho_{f,\lambda}$。

证明的几何核心是比较模曲线在 $\ell$ 处的坏约化（Deligne–Rapoport：$X_0(N\ell)_{\mathbb{F}_\ell}$ 由两条 $X_0(N)_{\mathbb{F}_\ell}$ 在超奇异点处横截相交而成）与判别式为 $\ell q$ 的不定四元数代数所对应 Shimura 曲线的坏约化（Čerednik–Drinfeld 一致化），用 Jacobian 的 Néron 模型分量群与特征群（Grothendieck、Raynaud）把"在 $\ell$ 处不分歧"翻译为"来自旧形式部分"。此后 Carayol、Edixhoven（1992，处理权）、Diamond 等补完了一般情形：**对 $p\ge 3$，Serre 猜想的弱形式推出强形式**（$p=2$ 由 Buzzard 等完成）。

### 4.3 重温费马大定理

假设 $a^p+b^p=c^p$，$p\ge 5$，$abc\ne 0$ 互素，归一化 $a^p\equiv -1\pmod 4$、$b^p\equiv 0\pmod{32}$。Frey 曲线 $E\colon y^2=x(x-a^p)(x+b^p)$ 半稳定，导子 $N_E=\operatorname{rad}(abc)$，**极小**判别式（第 7 章写的 $16(abc)^{2p}$ 是这个 Weierstrass 方程的判别式，消去 $2^{12}$ 后才极小）为

$$\Delta_{\min}=2^{-8}(abc)^{2p}.$$

现在逐项套 Serre 配方于 $\bar\rho=\bar\rho_{E,p}$：

- **奇素数 $\ell\mid abc$，$\ell\ne p$**：$v_\ell(\Delta_{\min})=2p\,v_\ell(abc)$ 被 $p$ 整除，由 4.1 节，$\bar\rho$ 在 $\ell$ 处不分歧，$n(\ell)=0$。
- **$\ell=2$**：$v_2(\Delta_{\min})=2p\,v_2(b)-8$，而 $p\ge 5$ 不整除 $8$，故 $p\nmid v_2(\Delta_{\min})$，$n(2)=1$。
- **$\ell=p$**：若 $p\mid abc$，同理 $p\mid v_p(\Delta_{\min})$；若 $p\nmid abc$ 则为好约化。两种情形都给出 $k(\bar\rho)=2$。
- **不可约性**：$E$ 的 $2$-挠点 $(0,0),(a^p,0),(-b^p,0)$ 全部有理，由 2.2 节的 Mazur 定理推论，$\bar\rho_{E,p}$ 不可约。

于是 $N(\bar\rho)=2$，$k(\bar\rho)=2$，而 $S_2(\Gamma_0(2))=0$（$X_0(2)$ 亏格为 $0$）。只要 $E$ 是模的，Ribet 定理就把它降到这个空空间里，矛盾。剩下的"$E$ 是模的"正是 Wiles 与 Taylor–Wiles 用 $R=\mathbb{T}$ 证明的部分。

### 4.4 强形式的威力

Serre 在 1987 年的文章中已经指出，强形式推出大量经典猜想：

1. **费马大定理**及其许多变体（如 $x^p+y^p=2z^p$、$x^p+y^p=z^2$），只需对相应 Frey 曲线重复 4.3 节的计算。
2. **$\mathbb{Q}$ 上椭圆曲线的模性**（自检第 4 题给出鸽笼论证），以及更一般的 $\mathrm{GL}_2$ 型阿贝尔簇的模性（Ribet）。
3. **二维奇 Artin 表示的 Artin 猜想**：复表示 $\rho\colon G_{\mathbb{Q}}\to\mathrm{GL}_2(\mathbb{C})$ 有限像且为奇，取遍其模 $p$ 约化（对几乎所有 $p$ 不可约，且在 $p$ 处不分歧），用 Serre 猜想得到一族固定水平的模 $p$ 权 $1$ 形式；由于固定水平的权 $1$ 形式只有有限多个、且对充分大的 $p$ 模 $p$ 权 $1$ 形式可以提升到特征 $0$，与自检第 4 题同样的鸽笼论证给出一个特征 $0$ 的权 $1$ 新形式 $f$ 使 $\rho\cong\rho_f$（Deligne–Serre 构造的逆），从而 $L(s,\rho)=L(s,f)$ 是整函数。这正是[第 5 章](./05-galois-representations-artin-l-functions.md)提到的二十面体 $A_5$ 奇情形的来源。

---

## 5. 发动机：Mazur 形变环与 Taylor–Wiles 的 $R=\mathbb{T}$

### 5.1 形变函子与切空间

固定绝对不可约的 $\bar\rho\colon G_{\mathbb{Q},S}\to\mathrm{GL}_2(\mathbb{F})$（$G_{\mathbb{Q},S}$ 是 $S$ 外不分歧的最大扩张的伽罗瓦群，$S\ni p,\infty$ 有限），$\mathcal{O}$ 为剩余域 $\mathbb{F}$ 的 $p$-进整数环。对完备局部 Noether $\mathcal{O}$-代数 $A$（剩余域 $\mathbb{F}$），一个**形变**是提升 $\rho\colon G_{\mathbb{Q},S}\to\mathrm{GL}_2(A)$（$\rho\bmod\mathfrak{m}_A=\bar\rho$）模去 $\ker(\mathrm{GL}_2(A)\to\mathrm{GL}_2(\mathbb{F}))$ 共轭的等价类。

**定理（Mazur，1989）**：这个函子可表，即存在**泛形变环** $R_S$ 和泛形变 $\rho^{\mathrm{univ}}\colon G_{\mathbb{Q},S}\to\mathrm{GL}_2(R_S)$，使每个形变都由唯一的 $R_S\to A$ 拉回得到。其（约化）切空间为

$$\operatorname{Hom}_{\mathbb{F}}\bigl(\mathfrak{m}_{R}/(\mathfrak{m}_R^2,\varpi),\mathbb{F}\bigr)\cong H^1\bigl(G_{\mathbb{Q},S},\operatorname{ad}\bar\rho\bigr),$$

其中 $\operatorname{ad}\bar\rho$ 是 $M_2(\mathbb{F})$ 上的共轭作用（固定行列式时换成迹零部分 $\operatorname{ad}^0\bar\rho$）。推导见自检第 5 题。若对各 $v\in S$ 规定**局部条件**（如 $p$ 处有限平坦、$\ell$ 处极小分歧），就得到商环 $R_\Sigma$，其切空间正是[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)意义下的 **Selmer 群** $H^1_\Sigma(G_{\mathbb{Q},S},\operatorname{ad}^0\bar\rho)$。

### 5.2 Hecke 代数与 $R\to\mathbb{T}$

设 $\mathbb{T}_\Sigma$ 是由 Hecke 算子 $T_\ell$（$\ell\notin S$）生成、作用在相应类型的权 $2$ 形式空间上的 $\mathcal{O}$-代数，在 $\bar\rho$ 对应的极大理想处局部化。把各本征形式的 $\rho_{f,\lambda}$ 粘起来（Carayol，利用绝对不可约性）得到一个取值于 $\mathbb{T}_\Sigma$ 的类型 $\Sigma$ 提升，因此泛性质给出

$$\phi\colon R_\Sigma\longrightarrow\mathbb{T}_\Sigma,\qquad \operatorname{tr}\rho^{\mathrm{univ}}(\mathrm{Frob}_\ell)\longmapsto T_\ell .$$

因为 $\mathbb{T}_\Sigma$ 由 $T_\ell$ 生成，$\phi$ **自动满射**。**$R=\mathbb{T}$ 定理**断言 $\phi$ 是同构。其直接推论是**模性提升定理**：

**定理（Wiles，Taylor–Wiles，1995，简化版）**：设 $p\ge 3$，$\rho\colon G_{\mathbb{Q}}\to\mathrm{GL}_2(\overline{\mathbb{Q}}_p)$ 连续、几乎处处不分歧、在 $p$ 处有限平坦（或寻常），且 $\bar\rho$ 是模的、$\bar\rho\vert_{G_{\mathbb{Q}(\zeta_p)}}$ 绝对不可约。则 $\rho$ 是模的。

口号是：**"剩余模 $\Rightarrow$ 模"**。对半稳定椭圆曲线，Wiles 取 $p=3$：$\mathrm{GL}_2(\mathbb{F}_3)$ 可解（$\mathrm{PGL}_2(\mathbb{F}_3)\cong S_4$），由 Langlands–Tunnell 的权 $1$ 形式知 $\bar\rho_{E,3}$ 是模的，这是 Serre 猜想第一个被大规模实际运用的情形；若 $\bar\rho_{E,3}$ 可约，则用"**3–5 切换**"换一条与 $E$ 有相同 $E[5]$ 的辅助曲线 $E'$。

Wiles 最初的路线是**数值判别法**：$\phi$ 是同构当且仅当 $\#\bigl(\mathfrak{p}_R/\mathfrak{p}_R^2\bigr)\le\#\bigl(\mathcal{O}/\eta\bigr)$，左边是伴随 Selmer 群的大小，右边是同余模 $\eta$，与 $L(1,\operatorname{ad}^0 f)$ 除以周期的值相关。这本质上是伴随动机 $\operatorname{ad}^0\rho_f$ 的 Bloch–Kato 公式（[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md)），后来 Diamond–Flach–Guo 正是沿这条路证明了该情形的 Bloch–Kato 猜想。

### 5.3 Taylor–Wiles 补丁法与"奇"的作用

Taylor–Wiles 的关键想法是加入辅助的 **Taylor–Wiles 素数**集 $Q$：每个 $q\in Q$ 满足 $q\equiv 1\pmod p$ 且 $\bar\rho(\mathrm{Frob}_q)$ 有两个不同本征值，并在 $q$ 处放开局部条件。Selmer 群的维数由 **Greenberg–Wiles 公式**（Poitou–Tate 对偶的推论）控制：

$$\dim H^1_{\mathcal{L}}(M)-\dim H^1_{\mathcal{L}^\perp}(M^\vee(1))=h^0(G_{\mathbb{Q}},M)-h^0(G_{\mathbb{Q}},M^\vee(1))+\sum_{v\in S\cup Q\cup\{\infty\}}\bigl(\dim\mathcal{L}_v-h^0(G_{\mathbb{Q}_v},M)\bigr).$$

取 $M=\operatorname{ad}^0\bar\rho$（三维）。在绝对不可约性假设下，全局 $h^0$ 两项都为 $0$；逐项计算局部贡献：

- **$v=\infty$**：$p$ 奇时 $H^1(\mathrm{Gal}(\mathbb{C}/\mathbb{R}),M)=0$，而 $\bar\rho(c)\sim\mathrm{diag}(1,-1)$ 在 $\operatorname{ad}^0$ 上的共轭作用本征值为 $+1,-1,-1$，故 $h^0=1$，贡献 $-1$。
- **$v=p$**（有限平坦条件）：$\dim\mathcal{L}_p-h^0=1$，贡献 $+1$。
- **$v\in S$ 其余素数**（极小条件）：$\dim\mathcal{L}_v=h^0$，贡献 $0$。
- **$q\in Q$**：$\mathcal{L}_q=H^1(G_{\mathbb{Q}_q},M)$ 全取；局部 Euler 示性数 $h^0-h^1+h^2=0$（$q\ne p$）给出贡献 $h^2=h^0(G_{\mathbb{Q}_q},M^\vee(1))$；而 $q\equiv 1\pmod p$ 使 $M^\vee(1)\cong M$，$\mathrm{Frob}_q$ 在 $\operatorname{ad}^0$ 上的本征值为 $1,\alpha/\beta,\beta/\alpha$（$\alpha\ne\beta$），所以贡献恰好 $+1$。

合起来：

$$\dim H^1_Q(\operatorname{ad}^0\bar\rho)-\dim H^1_{Q^\perp}(\operatorname{ad}^0\bar\rho(1))=\#Q.$$

再用 Chebotarev 选择 $Q$ 杀掉对偶 Selmer 群 $H^1_{Q^\perp}=0$，便得 $R_Q$ 恰由 $r=\#Q$ 个元素生成；另一方面 $\mathbb{T}_Q$ 是群环 $\mathcal{O}[\Delta_Q]$（$\Delta_Q$ 是 $\prod_{q\in Q}(\mathbb{Z}/q)^\times$ 的 $p$ 部分，作为"钻石算子"作用）上的自由模。让 $Q=Q_n$ 中的 $q\equiv 1\pmod{p^n}$ 且 $n\to\infty$，用紧致性（鸽笼原理）把这些数据**补丁**（patch）成

$$\mathcal{O}[[x_1,\dots,x_r]]\twoheadrightarrow R_\infty\twoheadrightarrow\mathbb{T}_\infty,\qquad \mathbb{T}_\infty\text{ 是 }\mathcal{O}[[y_1,\dots,y_r]]\text{ 上的有限自由模}.$$

最左边是维数 $r+1$ 的正则局部整环，最右边作为 $\mathcal{O}[[y_1,\dots,y_r]]$ 上的有限自由模维数恰为 $r+1$；整环到同维数环的满射核只能是 $0$，于是两个满射都是同构。再模去 $(y_1,\dots,y_r)$ 就回到 $R_\Sigma\cong\mathbb{T}_\Sigma$。

**这里"奇"不可或缺**：若 $\bar\rho$ 是偶的，$\bar\rho(c)=\pm I$，则 $v=\infty$ 处 $h^0=3$，贡献 $-3$，计数变成 $\#Q-2$，生成元比维数多出"亏量 $\ell_0=2$"，补丁法失效。这正是偶表示（Maass 形式）与非 Shimura 簇情形（如虚二次域上的 $\mathrm{GL}_2$）困难的根源，Calegari–Geraghty（2018）发展了处理 $\ell_0\gt 0$ 的推广框架。

---

## 6. Khare–Wintenberger 的证明策略

### 6.1 四件工具

Khare（2006，水平 $1$）与 Khare–Wintenberger（2009，一般情形）把 Serre 猜想化归为对 $(p,N(\bar\rho),k(\bar\rho))$ 的归纳，用到：

1. **模性提升定理**：Wiles、Taylor–Wiles 及其推广，特别是 Kisin 对潜在 Barsotti–Tate / 晶体表示和 $p=2$ 情形的工作（Kisin 2009）；以及 Skinner–Wiles 对**剩余可约**情形的提升定理。
2. **潜在模性**（Taylor，2002 起）：存在全实数域 $F$，使 $\bar\rho\vert_{G_F}$ 是模的；结合提升定理，可证明 $R_\Sigma$ 是有限 $\mathcal{O}$-模，从而**存在**具有指定局部性质的特征 $0$ 提升 $\rho$（Ramakrishna 的方法给出另一种构造）。
3. **相容系**：潜在模的 $\rho$ 可以放进一族**强相容的 $\lambda$-进表示** $\{\rho_\lambda\}$（所有 $\lambda$ 共享 Frobenius 特征多项式），每个成员在 $p$ 处的 Hodge–Tate 权与在 $\ell\ne p$ 处的分歧类型相同。
4. **地基**：Tate（$p=2$）与 Serre（$p=3$）的水平 $1$ 非存在定理（3.5 节）。

### 6.2 换素数归纳（以水平 $1$ 为例）

设 $\bar\rho$ 模 $p$、$N(\bar\rho)=1$、权 $k\le p+1$。

1. 用工具 2 取一个晶体（权 $k$）、在 $p$ 外不分歧的提升 $\rho$，并用工具 3 把它放进相容系 $\{\rho_\lambda\}$。
2. 换一个素数 $p'$，取 $\lambda'\mid p'$，考察 $\bar\rho'=\bar\rho_{\lambda'}$。相容系中"在 $p$ 处晶体"对应"$\ell\ne p$ 的成员在 $p$ 处不分歧"，所以 $\bar\rho'$ 仍是水平 $1$、在 $p'$ 外不分歧；只要 $p'$ 相对权 $k$ 不太小，Fontaine–Laffaille 理论保证它的 Serre 权仍不超过 $k$。
3. 精心安排 $p'$ 的选取（必要时配合降权技巧），让剩余特征逐步变小，直到落入 $p'\in\{2,3\}$ 的地基：此时 $\bar\rho'$ 必定**可约**。
4. 反向爬梯：可约的 $\bar\rho'$ 是"Eisenstein 型"的模表示，用 Skinner–Wiles 型提升定理推出 $\rho_{\lambda'}$ 是模的；相容系中一员是模的，则全族（共享所有 $a_\ell$）都是模的，于是 $\rho_\lambda$ 模，从而 $\bar\rho=\bar\rho_\lambda\bmod\lambda$ 模。

一般水平的情形需要额外的"**杀分歧**"步骤：把 $\bar\rho$ 在 $\ell\mid N(\bar\rho)$ 处的分歧通过换到 $p=\ell$ 的成员转移到"权"里（权可以用 $p$ 处的 $p$-进 Hodge 理论控制），再配合降/升水平逐个消除。最后一个技术障碍是 $p=2$ 的模性提升，由 Kisin 同期完成。Dieulefait 也独立给出了水平 $1$ 情形的若干关键步骤。

### 6.3 历史速览

| 年份 | 进展 |
| --- | --- |
| 1973 | Serre 在给 Tate 的信中提出猜想；Tate 证明 $p=2$、水平 1 的非存在定理 |
| 1987 | Serre 发表强形式（Duke Math. J.），附水平、权、特征配方与大量数值例 |
| 1990 | Ribet 降水平定理证明 $\varepsilon$-猜想，从而"模性定理蕴含费马大定理" |
| 1992 | Edixhoven 完成权的部分；弱形式推出强形式基本确立（$p\ge 3$） |
| 1995 | Wiles、Taylor–Wiles 的 $R=\mathbb{T}$，半稳定椭圆曲线模性与费马大定理 |
| 2001 | Breuil–Conrad–Diamond–Taylor 完成全部 $E/\mathbb{Q}$ 的模性 |
| 2006 | Khare 证明水平 1 情形 |
| 2009 | Khare–Wintenberger 证明完整的 Serre 猜想（配合 Kisin 的 $p=2$ 提升定理） |

### 6.4 推广方向

- **全实数域**：Buzzard–Diamond–Jarvis（2010）提出了全实数域 $F$ 上的 Serre 权猜想（权变成 $\mathrm{GL}_2(\mathcal{O}_F/p)$ 的不可约模表示，即"**Serre 权**"），已由 Gee、Kisin 等在许多情形证明；但"任意 $\bar\rho$ 都模"的弱形式在 $F\ne\mathbb{Q}$ 上仍开放。
- **高维**：Herzig 等对 $\mathrm{GL}_n$ 给出了 Serre 权的猜想性配方，与 Breuil–Mézard 猜想、模 $p$ 局部朗兰兹纲领紧密相连。
- **与第 9 章的关系**：Serre 猜想是[朗兰兹互反律](./09-langlands-reciprocity-and-grh.md)在"$\mathrm{GL}_2/\mathbb{Q}$、奇、模 $p$"这一角落的完整实现；其证明中的 $R=\mathbb{T}$ 方法则是今天几乎所有模性定理（对称幂、阿贝尔曲面、全实域上的椭圆曲线）的共同母体。

---

## 小结

- **模 $p$ 表示**：模形式的 $\rho_{f,\lambda}$ 约化后半单化良定义（Brauer–Nesbitt + Chebotarev）；椭圆曲线直接给出 $E[p]$ 上的 $\bar\rho_{E,p}$；两者都是**奇**的。可约约化（如 $\Delta$ 模 $691$、`11a1` 模 $5$）是 Eisenstein 同余，不在 Serre 猜想范围内。
- **Serre 猜想**：不可约奇 $\bar\rho$ 必来自模形式（弱形式）；水平取素数到 $p$ 的 Artin 导子 $N(\bar\rho)$，权 $k(\bar\rho)$ 由 $\bar\rho\vert_{I_p}$ 决定（强形式）。$\Delta\equiv f_{11}\pmod{11}$ 是"水平 $p$、权 $2$ ↔ 水平 $1$、权 $p+1$"的标准例子。
- **降水平与 FLT**：Tate 曲线判别法 $p\mid v_\ell(\Delta_{\min})\Leftrightarrow$ 在 $\ell$ 处不分歧；Frey 曲线给出 $(N,k)=(2,2)$，与 $S_2(\Gamma_0(2))=0$ 矛盾。
- **$R=\mathbb{T}$**：Mazur 形变环的切空间是伴随 Selmer 群；Taylor–Wiles 素数与补丁法依赖 Greenberg–Wiles 计数中 $\infty$ 的 $-1$ 恰好抵消 $p$ 的 $+1$，这正是"奇"条件的用武之地。
- **Khare–Wintenberger**：潜在模性 → 提升存在 → 相容系 → 换素数归纳至 Tate/Serre 地基，再借可约提升定理逆向爬回。

---

## 自检问题

**1.** 利用 $\tau(n)\equiv\sigma_{11}(n)\pmod{691}$，验证 $\tau(2)$、$\tau(3)$ 的同余，并严格说明为什么由此推出 $\bar\rho_{\Delta,691}^{\mathrm{ss}}\cong\mathbf 1\oplus\bar\chi_{691}^{11}$。

<details markdown="1"><summary>点击显示答案</summary>

数值：$\sigma_{11}(2)=1+2^{11}=2049$，$\tau(2)-2049=-2073=-3\cdot 691$；$\sigma_{11}(3)=1+3^{11}=177148$，$\tau(3)-177148=-176896=-256\cdot 691$。

推理：对每个素数 $\ell\ne 691$，$\bar\rho=\bar\rho_{\Delta,691}$ 在 $\mathrm{Frob}_\ell$ 处的特征多项式为

$$X^2-\bar\tau(\ell)X+\ell^{11}=X^2-(1+\ell^{11})X+\ell^{11}=(X-1)(X-\ell^{11}),$$

而 $\mathbf 1\oplus\bar\chi^{11}$ 在 $\mathrm{Frob}_\ell$ 处的特征多项式也是 $(X-1)(X-\bar\chi(\mathrm{Frob}_\ell)^{11})=(X-1)(X-\ell^{11})$。

两个表示都通过同一个有限伽罗瓦群 $\mathrm{Gal}(K/\mathbb{Q})$ 分解（取二者核的固定域的合成）。由 Chebotarev 密度定理，该有限群的每个元素都是某个 $\mathrm{Frob}_\ell$（$\ell$ 不分歧），所以两个表示在**所有**群元上特征多项式相同。Brauer–Nesbitt 定理说：域上有限维表示的半单化由所有元素的特征多项式决定。$\mathbf 1\oplus\bar\chi^{11}$ 本身半单，故 $\bar\rho^{\mathrm{ss}}\cong\mathbf 1\oplus\bar\chi_{691}^{11}$。

</details>

**2.** 证明 $f\in S_k(\Gamma_0(N))$（$k$ 偶）的 $\rho_{f,\lambda}$ 是奇的；对奇素数 $p$ 说明 $\bar\rho(c)$ 共轭于 $\mathrm{diag}(1,-1)$，并计算复共轭在 $\operatorname{ad}^0\bar\rho$ 上的不变子空间维数。若 $\bar\rho$ 是偶的，这个维数变成多少？

<details markdown="1"><summary>点击显示答案</summary>

复共轭 $c$ 把每个单位根 $\zeta$ 映到 $\bar\zeta=\zeta^{-1}$，故 $\chi_p(c)=-1$，从而 $\det\rho_{f,\lambda}(c)=\chi_p(c)^{k-1}=(-1)^{k-1}=-1$（$k-1$ 奇）。

$c^2=1$ 推出 $\bar\rho(c)^2=I$；$p$ 奇时多项式 $X^2-1=(X-1)(X+1)$ 有两个不同单根，所以 $\bar\rho(c)$ 可对角化，本征值属于 $\{\pm 1\}$；行列式 $-1$ 迫使恰好是 $\{1,-1\}$，即 $\bar\rho(c)\sim\mathrm{diag}(1,-1)$。

$\operatorname{ad}^0$ 是迹零矩阵 $X$ 上的作用 $X\mapsto gXg^{-1}$。取基 $H=\mathrm{diag}(1,-1)$，$E=\begin{pmatrix}0&1\\0&0\end{pmatrix}$，$F=\begin{pmatrix}0&0\\1&0\end{pmatrix}$。令 $g=\mathrm{diag}(1,-1)$，则

$$gHg^{-1}=H,\qquad gEg^{-1}=-E,\qquad gFg^{-1}=-F.$$

故不变子空间是 $\mathbb{F}H$，维数 $1$。若 $\bar\rho$ 偶，则 $\bar\rho(c)=\pm I$ 是标量，共轭作用平凡，不变子空间是整个 $\operatorname{ad}^0$，维数 $3$。这就是 5.3 节中 $\infty$ 处贡献从 $-1$ 变成 $-3$、补丁计数出现亏量 $2$ 的原因。

</details>

**3.** 用 Tate 曲线判别法完成：(a) 对 $E=$ `11a1`（$\Delta_{\min}=-11^5$）求 $\bar\rho_{E,5}$ 的 Serre 水平和权，并解释为什么"$S_2(\mathrm{SL}_2(\mathbb{Z}))=0$"不构成矛盾；(b) 对 Frey 曲线说明为什么归一化必须让 $2$ 处的 $v_2(\Delta_{\min})$ 不被 $p$ 整除不会影响结论。

<details markdown="1"><summary>点击显示答案</summary>

(a) 对 $p=5$：唯一坏素数 $\ell=11\ne 5$，乘性约化，$v_{11}(\Delta_{\min})=5$ 被 $5$ 整除，所以 $\bar\rho_{E,5}$ 在 $11$ 处不分歧，$N(\bar\rho)=1$；$E$ 在 $5$ 处好约化，$k(\bar\rho)=2$。如果 $\bar\rho_{E,5}$ 不可约，Serre 猜想（已是定理）会要求它来自 $S_2(\mathrm{SL}_2(\mathbb{Z}))=0$，矛盾。但 `11a1` 有有理 $5$-挠点 $P$，$\langle P\rangle$ 是 $G_{\mathbb{Q}}$-稳定直线，$\bar\rho_{E,5}$ **可约**：$\bar\rho^{\mathrm{ss}}\cong\mathbf 1\oplus\bar\chi_5$，其迹 $1+\ell$ 正是权 2 Eisenstein 级数系数 $\sigma_1(\ell)$ 的模 5 约化，属于 Mazur 的 Eisenstein 理想（$5$ 整除 $(11-1)/12=5/6$ 的分子）。Serre 猜想只对不可约表示作出断言，没有矛盾。这同时说明 Mazur 不可约性定理在费马大定理证明中不可或缺。

(b) Frey 曲线的极小判别式 $\Delta_{\min}=2^{-8}(abc)^{2p}$。在 $2$ 处，$v_2(\Delta_{\min})=2p\,v_2(b)-8$；由于 $p\ge 5$ 与 $8$ 互素，这个数不被 $p$ 整除，所以 $\bar\rho$ 在 $2$ 处分歧，$n(2)=1$，水平停在 $N(\bar\rho)=2$ 而不能降到 $1$。这不影响结论：$S_2(\Gamma_0(2))$ 与 $S_2(\mathrm{SL}_2(\mathbb{Z}))$ 一样是零空间（$X_0(2)$ 亏格为 0），矛盾照样成立。而对奇素数 $\ell\mid abc$，$v_\ell(\Delta_{\min})=2p\,v_\ell(abc)$ 总被 $p$ 整除，这些素数全部被剥掉，这是"$a^p+b^p=c^p$ 中的 $p$ 次幂"在整个论证中唯一被用到的地方。

</details>

**4.** 假设 Serre 猜想强形式成立，并假设对充分大的 $p$，$\bar\rho_{E,p}$ 不可约（这是 Mazur/Serre 的定理）。证明 $\mathbb{Q}$ 上任意椭圆曲线 $E$ 都是模的（只需证明存在权 2 新形式 $f$ 使 $a_\ell(f)=a_\ell(E)$ 对几乎所有 $\ell$ 成立）。

<details markdown="1"><summary>点击显示答案</summary>

设 $E$ 的导子为 $N$。对每个素数 $p\nmid 6N$ 且 $p$ 充分大：$\bar\rho_{E,p}$ 不可约、奇。水平：在 $\ell\mid N$ 处 $n(\ell,\bar\rho_{E,p})\le n(\ell,\rho_{E,p})=v_\ell(N)$（约化后惰性不变量只会变大；野惰性群是 $\ell$-群，$\ell\ne p$ 时其表示的阶与 $p$ 互素，模 $p$ 约化不改变它，故 Swan 导子不变），所以 $N(\bar\rho)\mid N$。权：$E$ 在 $p$ 处好约化，$k(\bar\rho)=2$。于是强形式给出某个新形式 $f_p\in S_2^{\mathrm{new}}(\Gamma_0(M_p))$，$M_p\mid N$，及 $\lambda_p\mid p$，使

$$a_\ell(f_p)\equiv a_\ell(E)\pmod{\lambda_p}\qquad\text{对所有 }\ell\nmid Np.$$

但 $\bigcup_{M\mid N}S_2^{\mathrm{new}}(\Gamma_0(M))$ 中的新形式只有**有限多个**，而满足条件的 $p$ 有无穷多个。由鸽笼原理，存在一个 $f$ 使 $f=f_p$ 对无穷多个 $p$ 成立。固定 $\ell\nmid N$，代数整数 $\alpha=a_\ell(f)-a_\ell(E)\in\mathcal{O}_{K_f}$ 被无穷多个不同素理想 $\lambda_p$ 整除，所以其范数 $N_{K_f/\mathbb{Q}}(\alpha)$ 被无穷多个素数 $p$ 整除，只能为 $0$，即 $\alpha=0$。于是 $a_\ell(f)=a_\ell(E)$ 对所有 $\ell\nmid N$ 成立，$L(E,s)$ 与 $L(s,f)$ 的好欧拉因子全部一致，$E$ 是模的（再由 Faltings 同源定理与强重数一可知坏因子也一致）。

</details>

**5.** (a) 证明 $\bar\rho$ 到对偶数环 $\mathbb{F}[\epsilon]/(\epsilon^2)$ 的形变一一对应于 $H^1(G_{\mathbb{Q},S},\operatorname{ad}\bar\rho)$。(b) 利用 5.3 节的局部贡献表，说明若 $p$ 处换成"无条件"（$\mathcal{L}_p=H^1(G_{\mathbb{Q}_p},\operatorname{ad}^0)$ 全取，局部 Euler 示性数为 $h^0-h^1+h^2=-3$），则 $\dim H^1-\dim H^1_{\perp}$ 比 $\#Q$ 多多少。

<details markdown="1"><summary>点击显示答案</summary>

(a) 任一提升可写成 $\rho(g)=(I+\epsilon\,c(g))\,\bar\rho(g)$，$c\colon G\to M_2(\mathbb{F})$ 连续。由 $\epsilon^2=0$，

$$\rho(gh)=(I+\epsilon c(gh))\bar\rho(g)\bar\rho(h),$$

$$\rho(g)\rho(h)=(I+\epsilon c(g))\bar\rho(g)(I+\epsilon c(h))\bar\rho(h)=\bigl(I+\epsilon\,[c(g)+\bar\rho(g)c(h)\bar\rho(g)^{-1}]\bigr)\bar\rho(g)\bar\rho(h).$$

故 $\rho$ 是同态当且仅当 $c(gh)=c(g)+g\cdot c(h)$，其中 $g\cdot X=\bar\rho(g)X\bar\rho(g)^{-1}$，即 $c$ 是 $\operatorname{ad}\bar\rho$ 值 $1$-上循环。用 $I+\epsilon X\in\ker(\mathrm{GL}_2(\mathbb{F}[\epsilon])\to\mathrm{GL}_2(\mathbb{F}))$ 共轭：

$$(I+\epsilon X)(I+\epsilon c(g))\bar\rho(g)(I-\epsilon X)=\bigl(I+\epsilon[c(g)+X-g\cdot X]\bigr)\bar\rho(g),$$

$c$ 变为 $c+(X-g\cdot X)$，恰好差一个上边缘。因此严格等价类 $\leftrightarrow H^1(G_{\mathbb{Q},S},\operatorname{ad}\bar\rho)$。固定行列式要求 $\operatorname{tr}c(g)=0$，得到 $\operatorname{ad}^0$。

(b) 对 $\ell\ne p$，局部 Euler 示性数为 $0$；在 $p$ 处，Tate 局部 Euler 示性数公式给出 $h^0-h^1+h^2=-\dim M=-3$。全取 $\mathcal{L}_p=H^1$ 时，$p$ 处贡献为

$$\dim H^1-h^0=3+h^2\ge 3,$$

而有限平坦条件下贡献只有 $1$。于是（$h^2=h^0(G_{\mathbb{Q}_p},\operatorname{ad}^0(1))$ 通常为 $0$ 时）总计数变成 $\#Q+3-1=\#Q+2$，比 $\#Q$ 多 $2$：生成元多于补丁后 Hecke 端的维数，$R_\infty$ 不再与 $\mathcal{O}[[y_1,\dots,y_r]]$ 维数匹配。这说明局部条件（几何性 / Fontaine–Mazur 型条件）对于 $R=\mathbb{T}$ 是必要的：无条件的泛形变环"太大"，它包含大量非几何、不可能来自模形式的表示。

</details>

---

## 参考

- J.-P. Serre, *Sur les représentations modulaires de degré 2 de $\mathrm{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$*, Duke Math. J. 54 (1987), 179–230（猜想的原始强形式、水平与权配方、数值例与推论清单）。
- K. Ribet & W. Stein, *Lectures on Serre's conjectures*, in *Arithmetic Algebraic Geometry* (IAS/Park City Math. Ser. 9, AMS, 2001)（最适合入门的讲义：模 $p$ 表示、Tate 曲线、降水平与权）。
- F. Diamond & J. Shurman, *A First Course in Modular Forms* (Springer GTM 228), Ch. 9（伽罗瓦表示、Serre 猜想与 Ribet 定理的概览）。
- K. Ribet, *On modular representations of $\mathrm{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ arising from modular forms*, Invent. Math. 100 (1990), 431–476；B. Edixhoven, *The weight in Serre's conjectures on modular forms*, Invent. Math. 109 (1992), 563–594。
- K. Ribet, *A modular construction of unramified $p$-extensions of $\mathbb{Q}(\mu_p)$*, Invent. Math. 34 (1976), 151–162（$691$ 型可约约化与 Herbrand 逆定理）。
- B. Mazur, *Deforming Galois representations*, in *Galois Groups over $\mathbb{Q}$* (MSRI Publ. 16, 1989)；G. Cornell, J. Silverman & G. Stevens (eds.), *Modular Forms and Fermat's Last Theorem*, Springer (1997)（形变理论、$R=\mathbb{T}$、Greenberg–Wiles 公式的系统讲解）。
- H. Darmon, F. Diamond & R. Taylor, *Fermat's Last Theorem*, Current Developments in Math. (1995)（Wiles 证明的完整导读，含数值判别法与补丁法）。
- A. Wiles, *Modular elliptic curves and Fermat's Last Theorem*, Ann. of Math. 141 (1995), 443–551；R. Taylor & A. Wiles, *Ring-theoretic properties of certain Hecke algebras*, Ann. of Math. 141 (1995), 553–572。
- C. Khare, *Serre's modularity conjecture: the level one case*, Duke Math. J. 134 (2006), 557–589；C. Khare & J.-P. Wintenberger, *Serre's modularity conjecture (I), (II)*, Invent. Math. 178 (2009), 485–504, 505–586；M. Kisin, *Modularity of 2-adic Barsotti–Tate representations*, Invent. Math. 178 (2009), 587–634。
- F. Calegari & D. Geraghty, *Modularity lifting beyond the Taylor–Wiles method*, Invent. Math. 211 (2018), 297–433（亏量 $\ell_0\gt 0$ 的推广）；K. Buzzard, F. Diamond & F. Jarvis, *On Serre's conjecture for mod $\ell$ Galois representations over totally real fields*, Duke Math. J. 155 (2010), 105–161。
