# 顶点算子代数与魔群月光：从格 VOA、轨形到 Borcherds 证明

> **路线图位置**：弦论、共形场论与扭量几何 · 第一部分（共形场论与超对称桥梁）· 第 1s 章（第 1 章补充）；“魔群月光”三章系列的收官章。
> **前置知识**：[第 1 章 二维共形场论](./01-two-dimensional-cft.md)（Virasoro 代数、OPE、环面配分函数、$\eta$ 的模变换、Cardy 公式）、[第 6 章 玻色弦](./06-bosonic-string-polyakov-critical-dim.md)（$D=26$、24 个横向自由度、光锥量子化）、[数论第 7 章（模形式）](../../number-theory/docs/07-modular-forms-and-modularity.md)、[数论第 7s3 章（Hauptmoduln 与格的 Theta 级数）](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)、[抽象代数第 8 章（有限单群与魔群）](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)。
> **学习目标**：把第 1 章的 OPE 与态–场对应提炼成**顶点算子代数（VOA）公理**；用 Heisenberg 与格 VOA 算出 $V_{E_8}$ 的 $248$ 与 Leech 格 VOA 的特征标 $j-720$；跟着 **Frenkel–Lepowsky–Meurman 轨形构造**逐项数出月光模权 2 空间 $196884 = 300 + 98280 + 98304$，并用级数核对 $\operatorname{ch}V^\natural = J$；读懂 **Borcherds 证明**的四步（no-ghost 定理 → 魔群李代数 → 分母恒等式 → 扭曲分母恒等式与复制公式）；最后对模拟模形式、Mathieu 月光与本影月光有一张清楚的地图。

---

## 1. 一句话总结

**$J(\tau)=j(\tau)-744$ 的系数是魔群表示维数这一“巧合”，背后是一个具体的空间：中心荷 $c=24$、没有权 1 态的全纯顶点算子代数 $V^\natural$。它由 Leech 格上的 24 个自由玻色子做 $\mathbb{Z}/2$ 轨形得到，其特征标就是 $J$，自同构群就是魔群 $\mathbb{M}$；Borcherds 再把它与两维洛伦兹格拼成 $c=26$ 的“玻色弦”，用 no-ghost 定理得到魔群李代数，其 Weyl 分母公式正是 $J(p)-J(q)$ 的乘积展开，由此证明了 Conway–Norton 的全部月光猜想。**

---

## 2. 引子：哪一个空间同时看得见魔群与模不变性

[数论第 7s3 章](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)已经介绍了 $j$ 作为 $\mathrm{SL}_2(\mathbb{Z})$ 的 Hauptmodul，以及 McKay 的观察 $196884 = 1 + 196883$；[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)则介绍了魔群、Griess 代数与 McKay–Thompson 级数 $T_g$。这里只回顾一行（已用 Python 展开核对）：

$$J(q) = j - 744 = q^{-1} + 196884\,q + 21493760\,q^2 + 864299970\,q^3 + 20245856256\,q^4 + 333202640600\,q^5 + \cdots$$

记 $J=\sum_{n\ge -1}c(n)q^n$，于是 $c(-1)=1$，$c(0)=0$。Conway–Norton 猜想说：存在一个分次 $\mathbb{M}$-模 $V=\bigoplus_n V_n$，使 $\dim V_{n+1}=c(n)$，且每个 $g\in\mathbb{M}$ 的分次迹 $T_g=\sum_n \operatorname{tr}(g\vert V_{n+1})q^n$ 都是某个亏格零群的 Hauptmodul。

把问题换成物理语言：我们要找一个空间，它的**分次维数生成函数是模函数**，同时**带一个巨大的有限群作用**。第 1 章已经告诉我们模不变性从哪里来——二维 CFT 的环面配分函数。若一个手性 CFT 的态空间按 $L_0$ 分次，配分函数 $\operatorname{Tr}q^{L_0-c/24}$ 的首项是 $q^{-c/24}$；要和 $J$ 的首项 $q^{-1}$ 对上，需要 $c=24$。所以答案的轮廓是：**中心荷 24 的全纯共形场论**，数学上的名字叫**顶点算子代数**。本章的任务就是造出这个对象 $V^\natural$，并说明 Borcherds 如何用它完成证明。

---

## 3. 从 OPE 到顶点算子代数公理

### 3.1 公理与物理对照

一个**顶点算子代数**是一组数据 $(V, Y, \lvert 0\rangle, \omega)$：

**1. 分次空间**：$V=\bigoplus_{n\ge 0}V_n$，每个 $V_n$ 有限维（物理上：$L_0$ 本征值为 $n$ 的态，下界 $0$ 由幺正性给出，见第 1 章自检题 4）。

**2. 态–场对应**：每个态 $a\in V$ 对应一个场

$$Y(a,z)=\sum_{n\in\mathbb{Z}}a_{(n)}\,z^{-n-1},\qquad a_{(n)}\in\operatorname{End}V,$$

并且对任意 $b$，当 $n$ 足够大时 $a_{(n)}b=0$（场作用在态上只有有限阶极点）。

**3. 真空**：$Y(\lvert 0\rangle,z)=\mathrm{id}$；$Y(a,z)\lvert 0\rangle = a + O(z)$，即 $a_{(n)}\lvert 0\rangle=0$（$n\ge 0$）、$a_{(-1)}\lvert 0\rangle = a$。这正是第 1 章的 $\lvert\mathcal{O}\rangle=\lim_{z\to 0}\mathcal{O}(z)\lvert 0\rangle$。

**4. 共形向量**：存在 $\omega\in V_2$，使 $Y(\omega,z)=\sum_n L_n z^{-n-2}$ 的模满足中心荷为 $c$ 的 Virasoro 代数，$L_0$ 在 $V_n$ 上作用为 $n$，且平移公理

$$[L_{-1},Y(a,z)]=\partial_z Y(a,z),\qquad Y(L_{-1}a,z)=\partial_z Y(a,z).$$

物理上 $\omega=L_{-2}\lvert 0\rangle$ 就是能动张量 $T(z)$ 对应的态，$L_{-1}$ 是 $z$ 方向的平移生成元。

**5. 局部性**：对任意 $a,b$，存在 $N$ 使

$$(z-w)^N\,[Y(a,z),Y(b,w)]=0 .$$

这是“类空分离的算符对易”在二维全纯场上的形式：两个场的对易子只能支撑在 $z=w$ 上，至多是 $\delta(z-w)$ 的有限阶导数。

| 公理 | 对应第 1 章的物理事实 |
| --- | --- |
| $V=\bigoplus V_n$，$\dim V_n$ 有限 | 径向量子化下 $L_0$ 的本征空间，能级有限简并 |
| $Y(a,z)$ 与 $a_{(n)}$ | 态–算符对应与 Laurent 模式展开 |
| $Y(a,z)\lvert 0\rangle\to a$ | 原点插入算符生成态 |
| $Y(\omega,z)=T(z)$，Virasoro | $T(z)T(w)$ 的 OPE 与中心荷 $c$ |
| $[L_{-1},Y(a,z)]=\partial_zY(a,z)$ | 平移不变性，$L_{-1}=-\partial_z$ |
| 局部性 | 径向有序下场的对易性与 OPE 的存在 |

局部性与前几条合起来，等价于一条**Borcherds（Jacobi）恒等式**；它最常用的推论是交换子公式

$$[a_{(m)},b_{(n)}]=\sum_{j\ge 0}\binom{m}{j}\,(a_{(j)}b)_{(m+n-j)} ,$$

它说明 OPE 的奇异部分完全由 $a_{(j)}b$（$j\ge 0$）编码：

$$Y(a,z)Y(b,w)\sim\sum_{j\ge 0}\frac{Y(a_{(j)}b,\,w)}{(z-w)^{j+1}} .$$

把第 1 章的 $T(z)T(w)$ OPE 对照这个公式读，得到 $\omega_{(3)}\omega=\tfrac{c}{2}\lvert 0\rangle$、$\omega_{(1)}\omega=2\omega$、$\omega_{(0)}\omega=L_{-1}\omega$。从分次看，若 $a\in V_k$，则 $a_{(n)}$ 把权升高 $k-n-1$：例如 $a,b\in V_2$ 时 $a_{(1)}b\in V_2$、$a_{(3)}b\in V_0$，这两点在 Griess 代数里会用到。

### 3.2 特征标与 Zhu 定理

VOA 的**特征标**就是手性环面配分函数：

$$\operatorname{ch}_V(\tau)=\operatorname{Tr}_V\,q^{L_0-c/24}=q^{-c/24}\sum_{n\ge 0}\dim V_n\,q^n .$$

称 $V$ 为**全纯的**，若它是有理且 $C_2$-余有限的（有限性条件），并且唯一的不可约模是它自身。物理上这对应一个只有恒等算符一个初级场族的手性 CFT。

**Zhu 定理（1996）**：有理且 $C_2$-余有限的 VOA 的不可约模特征标张成一个 $\mathrm{SL}_2(\mathbb{Z})$ 不变的有限维空间。对全纯 VOA，这个空间是一维的，所以 $\operatorname{ch}_V$ 在 $\mathrm{SL}_2(\mathbb{Z})$ 下至多差一个相位：$\operatorname{ch}_V(\tau+1)=e^{-2\pi i c/24}\operatorname{ch}_V(\tau)$。已知全纯 VOA 的 $c$ 必为 8 的倍数，相位是三次单位根；当 $c\equiv 0 \pmod{24}$ 时 $\operatorname{ch}_V$ 严格模不变。

这立刻给出 $c=24$ 的全纯 VOA 的特征标：它是在尖点处只有 $q^{-1}$ 极点的模函数，必为 $j$ 加常数；常数项是 $\dim V_1$，于是

$$\operatorname{ch}_V = J(\tau)+\dim V_1 .$$

月光模要求 $\operatorname{ch}=J$，等价于**$V_1=0$**。这一条件将在第 5–6 节反复出现。

---

## 4. Heisenberg VOA 与格 VOA

### 4.1 Heisenberg VOA：$d$ 个自由玻色子

取 $\mathfrak{h}=\mathbb{C}^d$ 带标准内积，振子满足（第 6 章的 $\alpha^i_n$，横向号差为正）

$$[\alpha^i_m,\alpha^j_n]=m\,\delta^{ij}\,\delta_{m+n,0}.$$

Fock 空间 $M(1)$ 由 $\alpha^i_{-n}$（$n\ge 1$）作用在 $\lvert 0\rangle$ 上张成，$\alpha^i_{-1}\lvert 0\rangle$ 对应场 $Y(\alpha^i_{-1}\lvert 0\rangle,z)=\sum_n\alpha^i_n z^{-n-1}$，也就是第 1 章的 $i\partial X^i$（取 $\alpha'=2$ 归一化）。共形向量 $\omega=\frac12\sum_i\alpha^i_{-1}\alpha^i_{-1}\lvert 0\rangle$ 给出 $c=d$。特征标与第 1 章完全相同（这里没有连续动量零模）：

$$\operatorname{ch}_{M(1)}=\frac{q^{-d/24}}{\prod_{n\ge1}(1-q^n)^d}=\frac{1}{\eta(\tau)^d}.$$

### 4.2 格 VOA

设 $L\subset\mathbb{R}^d$ 是秩 $d$ 的**偶格**（$(v,v)\in 2\mathbb{Z}$）。把连续动量换成格点动量：

$$V_L = M(1)\otimes\mathbb{C}[L],\qquad \mathbb{C}[L]=\bigoplus_{v\in L}\mathbb{C}\,e^v ,$$

其中 $e^v$ 是动量为 $v$ 的基态，$\alpha^i_0 e^v = v^i e^v$。动量态对应的场就是第 1 章的顶点算符 $\colon\! e^{ik\cdot X}\!\colon$（记 $v_n:=\sum_i v^i\alpha^i_n$）：

$$Y(e^v,z)=e^v\,z^{v_0}\exp\Big(-\sum_{n\lt 0}\frac{v_n}{n}z^{-n}\Big)\exp\Big(-\sum_{n\gt 0}\frac{v_n}{n}z^{-n}\Big)\,\varepsilon_v .$$

前一个指数只含产生算符（$n\lt 0$ 时 $-v_n z^{-n}/n=v_{-\lvert n\rvert}z^{\lvert n\rvert}/\lvert n\rvert$），后一个只含湮灭算符，这正是正规序；$z^{v_0}$ 作用在 $e^u$ 上给出 $z^{(v,u)}$。要使局部性成立，还需一个符号因子：取 2-上循环 $\varepsilon\colon L\times L\to\{\pm1\}$ 满足 $\varepsilon(u,v)\varepsilon(v,u)^{-1}=(-1)^{(u,v)}$，令 $\varepsilon_v e^u=\varepsilon(v,u)e^u$。这一步对应物理里不同动量的顶点算符之间的“cocycle 因子”，在弦论的环面紧化中同样需要。

动量态的共形权为

$$L_0\,e^v=\frac{(v,v)}{2}\,e^v ,$$

这与第 1 章的 $h=\alpha'k^2/4$ 在 $\alpha'=2$ 下一致；“偶格”正保证所有态的权为整数。于是

$$\operatorname{ch}_{V_L}=\frac{\Theta_L(\tau)}{\eta(\tau)^d},\qquad \Theta_L=\sum_{v\in L}q^{(v,v)/2}.$$

若 $L$ 是**偶幺模格**（$L=L^{*}$），则 $V_L$ 是全纯 VOA（它的不可约模与 $L^{*}/L$ 一一对应）；$\Theta_L$ 是权 $d/2$ 的模形式（[数论第 7s3 章](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)），$d$ 必为 8 的倍数，与 Zhu 定理的 $c\in 8\mathbb{Z}$ 吻合。

### 4.3 例：$V_{E_8}$ 与 248

$E_8$ 格是 8 维偶幺模格，$\Theta_{E_8}=E_4=1+240q+2160q^2+\cdots$。于是

$$\operatorname{ch}_{V_{E_8}}=\frac{E_4}{\eta^8}=q^{-1/3}\big(1+248\,q+4124\,q^2+34752\,q^3+\cdots\big).$$

权 1 空间的 248 个态是 $\alpha^i_{-1}\lvert 0\rangle$（8 个）加上 $(v,v)=2$ 的 240 个根 $e^v$。在任何 VOA 中 $V_1$ 带李括号 $[a,b]=a_{(0)}b$；这里它就是 $E_8$ 李代数（$\dim E_8=248$），这是 Frenkel–Kac 构造。杂化弦的 $E_8\times E_8$ 规范对称正是这样从 16 个紧化在 $E_8\oplus E_8$ 格上的左行玻色子里长出来的（[第 7 章](./07-superstrings-gso-five-theories.md)）。

---

## 5. Leech 格 VOA 及其缺陷

Leech 格 $\Lambda$ 是 24 维偶幺模格中唯一没有根（$(v,v)=2$ 的向量）的一个；它的构造与 196560 个最短向量见[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)，其 Theta 级数 $\Theta_\Lambda=E_4^3-720\Delta=1+196560q^2+16773120q^3+\cdots$ 见[数论第 7s3 章](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)。代入格 VOA 公式，用 $E_4^3/\Delta=j$：

$$\operatorname{ch}_{V_\Lambda}=\frac{E_4^3-720\Delta}{\Delta}=j-720=q^{-1}+24+196884\,q+21493760\,q^2+\cdots$$

逐权核对：

- **权 1（$q^0$ 项）**：只有 $\alpha^i_{-1}\lvert 0\rangle$，共 24 个；由于 $\Lambda$ 没有根，没有 $e^v$ 贡献。
- **权 2（$q^1$ 项）**：$\alpha^i_{-1}\alpha^j_{-1}\lvert 0\rangle$ 有 $\binom{25}{2}=300$ 个，$\alpha^i_{-2}\lvert 0\rangle$ 有 24 个，$(v,v)=4$ 的 $e^v$ 有 196560 个；$\alpha_{-1}e^v$ 需要 $(v,v)=2$，不存在。合计 $300+24+196560=196884$。

权 2 维数已经是 196884，但 $V_1$ 是 24 维的。$V_1$ 上的李括号 $[\alpha^i_{-1}\lvert 0\rangle,\alpha^j_{-1}\lvert 0\rangle]=\alpha^i_0\alpha^j_{-1}\lvert 0\rangle=0$，是**交换李代数** $\mathfrak{u}(1)^{24}$。由第 3.2 节，$\operatorname{ch}_{V_\Lambda}=J+24$ 恰好多了这 24。更糟的是，$V_1$ 经 $\exp(a_{(0)})$ 生成连续的环面对称 $\mathrm{U}(1)^{24}$，使 $\operatorname{Aut}(V_\Lambda)$ 成为无限群（大致是这个环面与 Conway 群的扩张），而魔群是有限群。我们需要把权 1 的 24 个态去掉，同时保持全纯与模不变——这就是轨形。

---

## 6. FLM 轨形构造：月光模 $V^\natural$

### 6.1 对合 $\theta$ 与扭曲扇区

Leech 格的对称 $v\mapsto -v$ 可以提升为 $V_\Lambda$ 的对合 $\theta$：在振子上 $\theta\alpha^i_n\theta^{-1}=-\alpha^i_n$，在动量态上 $\theta e^v=\pm e^{-v}$（适当选取上循环后可让符号为 $+$，且 $\theta^2=1$）。物理上这就是把 24 个玻色子放在环面轨形 $\mathbb{R}^{24}/(\Lambda\rtimes\mathbb{Z}_2)$ 上。

只保留 $\theta$ 不变部分 $V_\Lambda^+$ 会破坏模不变性（第 1 章：轨形必须加扭曲扇区）。扭曲扇区中玻色子满足 $X(e^{2\pi i}z)=-X(z)$，振子取半整数模 $\alpha^i_{n+1/2}$，没有动量零模。

**扭曲基态能量**：用[第 6 章](./06-bosonic-string-polyakov-critical-dim.md)的 $\zeta$ 正则化。一个未扭曲玻色子的 Casimir 能量是 $\tfrac12\zeta(-1)=-\tfrac1{24}$；扭曲玻色子是 $\tfrac12\sum_{n\ge0}(n+\tfrac12)=\tfrac12\zeta(-1,\tfrac12)$，其中 Hurwitz $\zeta$ 满足 $\zeta(-1,a)=-B_2(a)/2$，$B_2(\tfrac12)=\tfrac14-\tfrac12+\tfrac16=-\tfrac1{12}$，所以等于 $\tfrac1{48}$。扭曲基态的 $L_0$ 等于两者之差：

$$h_{\mathrm{tw}}=\frac{1}{48}+\frac{1}{24}=\frac{1}{16}\ \text{（每个玻色子）},\qquad 24\times\frac1{16}=\frac32 .$$

**扭曲基态简并度**：零模缺失后，原来的格点动量被“$\Lambda/2\Lambda$ 的有限 Heisenberg 群”代替：$\Lambda/2\Lambda\cong\mathbb{F}_2^{24}$ 按交换子 $(-1)^{(u,v)}$ 中心扩张成 extraspecial 群 $2^{1+24}_+$。它的中心以 $-1$ 作用的不可约表示唯一，维数 $2^{24/2}=2^{12}=4096$（有限版本的 Stone–von Neumann 定理）。记这个表示为 $T$，扭曲模为 $V_\Lambda^T=M(1)[\theta]\otimes T$，其中 $M(1)[\theta]$ 是半整数振子的 Fock 空间。

这个 $2^{12}$ 也可以从模变换直接读出：$\theta$ 在未扭曲扇区的迹（只有 $v=0$ 的动量态对迹有贡献，振子贡献 $\prod(1+q^n)^{-24}$）是

$$Z(1,\theta)=\operatorname{Tr}_{V_\Lambda}\theta\,q^{L_0-1}=q^{-1}\prod_{n\ge1}(1+q^n)^{-24}=\frac{\eta(\tau)^{24}}{\eta(2\tau)^{24}} .$$

做 $S$ 变换，用 $\eta(-1/\tau)=\sqrt{-i\tau}\,\eta(\tau)$ 与 $\eta(-2/\tau)=\sqrt{-i\tau/2}\,\eta(\tau/2)$，得到

$$Z(\theta,1)=Z(1,\theta)(-1/\tau)=2^{12}\,\frac{\eta(\tau)^{24}}{\eta(\tau/2)^{24}}=2^{12}\,q^{1/2}\prod_{n\ge1}(1-q^{n-1/2})^{-24},$$

正是“扭曲扇区的配分函数”：首项 $2^{12}q^{1/2}=2^{12}q^{3/2-1}$，简并 $2^{12}$、权 $3/2$，与上面两段的独立推导一致。再做 $T$ 变换得 $Z(\theta,\theta)=Z(\theta,1)(\tau+1)=-2^{12}q^{1/2}\prod_{n\ge1}(1+q^{n-1/2})^{-24}$（$\eta(\tfrac{\tau+1}{2})^{24}$ 多出相位 $e^{\pi i}=-1$）。四项 $Z(1,1)=\Theta_\Lambda/\eta^{24}$、$Z(1,\theta)$、$Z(\theta,1)$、$Z(\theta,\theta)$ 在 $\mathrm{SL}_2(\mathbb{Z})$ 下互相置换，所以它们的和的一半是模不变的。

### 6.2 月光模与逐项计数

FLM（1988）定义

$$V^\natural = V_\Lambda^+\oplus V_\Lambda^{T,+},$$

其中 $V_\Lambda^{T,+}$ 是扭曲扇区中 $\theta$ 的 $+1$ 本征空间。$\theta$ 在半整数振子上作用为 $-1$，在 $T$ 上作用为一个整体符号；**适当选取这个符号（取 $-1$）后**，$V_\Lambda^{T,+}$ 恰好由奇数个半整数振子作用在 $T$ 上的态组成，也就是扭曲扇区中**权为整数**的部分。这是自洽的选择：$V^\natural$ 要成为 VOA，权必须是整数（否则 $Y(a,z)$ 不是单值的，特征标也不会在 $\tau\mapsto\tau+1$ 下不变），而另一种符号选择会保留 $\tfrac32,\tfrac52,\dots$ 的半整数权态。它对应的配分函数组合正是 $\tfrac12\big(Z(\theta,1)+Z(\theta,\theta)\big)$，其中所有 $q^{\text{半整数}}$ 项相消。

现在逐权计数：

- **权 0**：$\lvert 0\rangle$，1 维。
- **权 1**：未扭曲的 $\alpha^i_{-1}\lvert 0\rangle$ 是 $\theta$ 奇的，被投掉；扭曲扇区最低权是 $\tfrac32$。所以 $V^\natural_1=0$，正是第 3.2 节要求的条件。
- **权 2**，三块：

**（a）$300$**：$\alpha^i_{-1}\alpha^j_{-1}\lvert 0\rangle$ 含两个振子，$\theta$ 偶，全部保留，$\binom{25}{2}=300=\dim\operatorname{Sym}^2\mathbb{C}^{24}$。而 $\alpha^i_{-2}\lvert 0\rangle$ 是 $\theta$ 奇的，24 个全被投掉。

**（b）$98280$**：$\theta$ 交换 $e^v$ 与 $e^{-v}$，196560 个最短向量两两配对，每对只留下 $e^v+e^{-v}$，共 $196560/2=98280$ 个。

**（c）$98304$**：扭曲基态 $T$ 本身权 $\tfrac32$、不含振子，按上面的符号约定被投掉；$\alpha^i_{-1/2}$ 作用一次后权为 $\tfrac32+\tfrac12=2$，含一个振子，保留。共 $24\times 2^{12}=98304$ 个。

$$\dim V^\natural_2 = 300+98280+98304 = 196884 = c(1).$$

### 6.3 生成函数层面的核对

把上面的符号约定写成特征标：

$$\operatorname{ch}V_\Lambda^+=\frac12\Big(\frac{\Theta_\Lambda}{\eta^{24}}+q^{-1}\prod_{n\ge1}(1+q^n)^{-24}\Big),$$

$$\operatorname{ch}V_\Lambda^{T,+}=2^{11}\,q^{1/2}\Big(\prod_{n\ge1}(1-q^{n-1/2})^{-24}-\prod_{n\ge1}(1+q^{n-1/2})^{-24}\Big).$$

用 Python 展开（以 $q^{1/2}$ 为单位做幂级数乘法与求逆，精确整数运算），结果如下，半整数幂项全部相消：

| $q$ 的幂 | $\operatorname{ch}V_\Lambda^+$ | $\operatorname{ch}V_\Lambda^{T,+}$ | 合计 | $J$ 的系数 |
| --- | --- | --- | --- | --- |
| $q^{-1}$ | 1 | 0 | 1 | 1 |
| $q^{0}$ | 0 | 0 | 0 | 0 |
| $q^{1}$ | 98580 | 98304 | 196884 | 196884 |
| $q^{2}$ | 10745856 | 10747904 | 21493760 | 21493760 |
| $q^{3}$ | 432155586 | 432144384 | 864299970 | 864299970 |
| $q^{4}$ | 10122903552 | 10122952704 | 20245856256 | 20245856256 |
| $q^{5}$ | 166601412312 | 166601228288 | 333202640600 | 333202640600 |

$q^1$ 一行的 $98580=300+98280$ 与 $98304$ 正是第 6.2 节的三块。于是

$$\operatorname{ch}V^\natural=J(\tau)=j(\tau)-744 .$$

### 6.4 Griess 代数与 $\operatorname{Aut}(V^\natural)=\mathbb{M}$

在 $V_1=0$ 的 VOA 中，$V_2$ 上定义积与内积：

$$a\cdot b:=a_{(1)}b\in V_2,\qquad \langle a,b\rangle\lvert 0\rangle := a_{(3)}b .$$

由斜对称性 $Y(a,z)b=e^{zL_{-1}}Y(b,-z)a$ 可得 $b_{(1)}a=a_{(1)}b-L_{-1}(a_{(2)}b)+\cdots$，而 $a_{(2)}b\in V_1=0$，所以积是交换的（一般不结合）；$\omega_{(1)}=L_0$ 在 $V_2$ 上作用为 2，故 $\tfrac12\omega$ 是单位元。FLM 证明 $V^\natural_2$ 上的这个 196884 维交换代数就是 Griess 代数（Conway 形式：196883 维部分加单位元），并证明

$$\operatorname{Aut}(V^\natural)=\mathbb{M}.$$

这里的分工很清楚：$\mathbb{M}$ 的构造与 Griess 代数的群论见[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)；VOA 的贡献是把有限维的 Griess 代数延拓成无限维分次空间 $V^\natural$，并把魔群作用延拓到每一个 $V^\natural_n$ 上。于是 $V^\natural$ 是一个分次 $\mathbb{M}$-模，其分次维数是 $J$——Conway–Norton 猜想中“$g=1$”的那一个函数已对上。剩下的是：对每个 $g$，分次迹 $T_g$ 是否就是 Conway–Norton 表中的 Hauptmodul。这需要 Borcherds 的想法。

---

## 7. Borcherds 的证明（1992）

Borcherds 的证明（1998 年菲尔兹奖工作之一）可以浓缩为一句话：**把 $V^\natural$ 当作 24 个横向自由度，配上两维光锥方向，造一个 $c=26$ 的玻色弦；它的物理态构成一个带魔群作用的李代数，而这个李代数的 Weyl 分母公式把 $T_g$ 的系数之间的关系全部锁死。**

### 7.1 No-ghost 定理

第 6 章用光锥规范看到：$D=26$ 玻色弦的物理态由 $D-2=24$ 个横向振子张成。协变量子化下的同一事实叫 **no-ghost 定理**（Goddard–Thorn 1972），第 6 章没有写出它，这里补上 Borcherds 所用的陈述。

设 $V'$ 是 $c=24$ 的 VOA（带非退化不变双线性型，权空间有限维），$V_{II_{1,1}}$ 是二维偶幺模洛伦兹格 $II_{1,1}$ 的格 VOA（$c=2$，两个方向扮演光锥 $X^\pm$）。令 $V=V'\otimes V_{II_{1,1}}$，则 $c=26$。定义物理态空间

$$P^1=\{\,v\in V:\ L_0v=v,\ L_nv=0\ (n\gt 0)\,\}.$$

$P^1$ 中有一部分零范数态（它们包含 $L_{-1}P^0$，即“纯规范”态）。**定理**：对动量 $r\in II_{1,1}$，$r\ne 0$，

$$P^1_r\big/\operatorname{rad}\ \cong\ V'_{\,1-(r,r)/2}.$$

这里的计数与第 6 章完全一样：质壳条件 $L_0=1$ 把 $V'$ 中的权固定为 $1-(r,r)/2$，Virasoro 约束与零范数态恰好消去两个光锥方向的全部振子激发。第 6 章的情形是 $V'=$ 24 个非紧自由玻色子；定理只需要 $c(V')=24$（以及 $V'$ 上的非退化不变双线性型），所以可以把 $V'$ 换成任何 $c=24$ 的幺正 VOA，包括 $V^\natural$。同样的商空间也可写成 BRST 上同调 $H^1_{\mathrm{BRST}}$，鬼场中心荷 $-26$ 恰好与 $c(V)=26$ 抵消（第 1 章）。

### 7.2 魔群李代数 $\mathfrak{m}$

取 $V'=V^\natural$。在 $P^1/\operatorname{rad}$ 上定义 $[a,b]=a_{(0)}b$，得到一个李代数 $\mathfrak{m}$（任何 VOA 的 $V_1/L_{-1}V_0$ 都带这样的括号，这里在 $P^1$ 上做同样的事），称为**魔群李代数**。$\mathbb{M}$ 通过 $V^\natural$ 作用在 $\mathfrak{m}$ 上并保持括号。

记 $II_{1,1}\cong\mathbb{Z}^2$，取内积 $((m,n),(m',n'))=-(mn'+m'n)$，于是 $(r,r)=-2mn$。由 no-ghost 定理

$$\mathfrak{m}_{(m,n)}\cong V^\natural_{1+mn},\qquad \dim\mathfrak{m}_{(m,n)}=c(mn)\quad((m,n)\ne(0,0)),$$

其中用了 $\dim V^\natural_k=c(k-1)$；$\mathfrak{m}_{(0,0)}$ 是二维 Cartan 子代数（来自 $II_{1,1}$ 的两个 $\alpha_{-1}$）。根是 $c(mn)\ne 0$ 的 $(m,n)$，即 $mn=-1$ 或 $mn\ge 1$。

$\mathfrak{m}$ 是一个**广义 Kac–Moody 代数**（Borcherds–Kac–Moody 代数）：与 Kac–Moody 代数不同，它允许范数 $\le 0$ 的**虚单根**。具体地：

- 实单根 $(1,-1)$，范数 $2$，重数 $c(-1)=1$；对应的 Weyl 反射 $s(m,n)=(m,n)-(m-n)(1,-1)=(n,m)$，Weyl 群 $W=\{1,s\}\cong\mathbb{Z}/2$。
- 虚单根 $(1,n)$，$n\ge 1$，范数 $-2n\lt 0$，重数 $c(n)$。
- 正根：$(1,-1)$ 与全部 $(m,n)$，$m,n\ge 1$（重数 $c(mn)$）。Weyl 向量 $\rho=(-1,0)$ 满足 $(\rho,\alpha)=-\tfrac12(\alpha,\alpha)$ 对实单根成立。

### 7.3 分母恒等式

记 $e^{(m,n)}=p^mq^n$，$p=e^{2\pi i\sigma}$，$q=e^{2\pi i\tau}$。**Weyl 分母**（左边）是 $e^\rho$ 乘以全部正根的乘积：

$$e^\rho\prod_{\alpha\gt 0}(1-e^\alpha)^{\operatorname{mult}\alpha}=p^{-1}(1-pq^{-1})\prod_{m,n\ge1}(1-p^mq^n)^{c(mn)}=p^{-1}\prod_{m\ge1,\,n\in\mathbb{Z}}(1-p^mq^n)^{c(mn)},$$

最后一步是因为 $m\ge2$、$n\le -1$ 时 $c(mn)=0$，$n=0$ 时 $c(0)=0$。**Weyl–Kac–Borcherds 分子**（右边）是

$$\sum_{w\in W}\det(w)\,w\Big(e^\rho\sum_{S}(-1)^{\lvert S\rvert}e^{\Sigma S}\Big),$$

其中 $S$ 取遍两两正交的虚单根的有限集合。对 $\mathfrak{m}$，任意两个虚单根 $((1,n),(1,n'))=-(n+n')\lt 0$，自身范数也非零，所以 $S$ 只能是空集或单个虚单根（$(1,n)$ 有 $c(n)$ 份）：

$$e^\rho\Big(1-\sum_{n\ge1}c(n)\,pq^n\Big)=p^{-1}-\sum_{n\ge1}c(n)q^n .$$

再对 $W=\{1,s\}$ 求和（$s$ 交换 $p,q$，$\det s=-1$）：

$$\Big(p^{-1}-\sum_{n\ge1}c(n)q^n\Big)-\Big(q^{-1}-\sum_{n\ge1}c(n)p^n\Big)=J(p)-J(q).$$

于是得到 **Koike–Norton–Zagier 乘积公式**：

$$p^{-1}\prod_{m\ge1,\,n\in\mathbb{Z}}(1-p^mq^n)^{c(mn)}=J(p)-J(q).$$

这个恒等式先由 Koike、Norton、Zagier 独立发现；在 Borcherds 的论证中，它被用来确定 $\mathfrak{m}$ 的单根恰是上面列出的那些。**数值核对**：把两边乘以 $pq$，比较 $p,q$ 各自次数 $\le 7$ 的全部系数（左边的乘积需要 $c(k)$ 到 $k=64$），用 Python 精确整数运算，64 个系数无一不符。

**复制公式**。比较两边 $p^1$ 的系数。把左边写成 $(p^{-1}-q^{-1})\prod_{m,n\ge1}(1-p^mq^n)^{c(mn)}$，其 $p^1$ 系数由 $p^{-1}$ 乘乘积的 $p^2$ 项与 $-q^{-1}$ 乘乘积的 $p^1$ 项组成；乘积中 $p^1$ 项是 $-\sum_n c(n)q^n=-(J(q)-q^{-1})$，$p^2$ 项是 $-\sum_n c(2n)q^n$（来自 $m=2$ 的因子）加上 $m=1$ 因子的二次初等对称和 $\tfrac12\big[(J(q)-q^{-1})^2-(J(q^2)-q^{-2})\big]$。右边 $p^1$ 系数是 $c(1)$。化简后 $q^{-1},q^{-2}$ 项全部抵消，得到

$$\sum_{n\ge1}c(2n)\,q^n=\frac{J(q)^2-J(q^2)}{2}-c(1).$$

逐项读出（$J^2$ 的 $q^k$ 系数是 $\sum_{a+b=k}c(a)c(b)$）：

$$c(4)=c(3)+\frac{c(1)^2-c(1)}{2},\qquad c(6)=c(4)+c(1)c(2),\qquad c(8)=c(5)+c(1)c(3)+\frac{c(2)^2-c(2)}{2}.$$

数值：$c(3)+\tfrac12(196884^2-196884)=864299970+19381556286=20245856256=c(4)$；$c(4)+c(1)c(2)=4252023300096=c(6)$；$c(8)=401490886656000$ 亦吻合（$c(10)=c(6)+c(1)c(4)+c(2)c(3)$ 也已核对）。这类关系就是 $J$ 的**复制公式**；它们与 [数论第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)的 Hecke 算子同源：比较 $p^N$ 的系数等价于说 $J$ 在 Hecke 算子 $T_N$ 下的像是 $J$ 的多项式。注意 $c(5)$ 并不由 $c(1),\dots,c(4)$ 决定；文献中的经典结论（Mahler 的递推）是 $J$ 的全部系数由 $c(1),c(2),c(3),c(5)$ 经这类公式递推得到。

### 7.4 扭曲分母恒等式与证明的收尾

分母恒等式不只是维数等式，而是**$\mathbb{M}$-模的等式**：左边来自正根部分 $\mathfrak{m}^+$ 的外代数 $\Lambda(\mathfrak{m}^+)$ 的交错和（李代数同调的 Euler 特征），右边来自同调本身。对 $g\in\mathbb{M}$ 取迹，外代数的交错迹给出 $\exp\big(-\sum_i\operatorname{tr}(g^i)/i\big)$。记 $c_g(n)=\operatorname{tr}(g\vert V^\natural_{n+1})$，$T_g=\sum c_g(n)q^n$，得到**扭曲分母恒等式**：

$$p^{-1}\exp\Big(-\sum_{i\ge1}\sum_{m\ge1,\,n\in\mathbb{Z}}\frac{c_{g^i}(mn)}{i}\,p^{mi}q^{ni}\Big)=T_g(p)-T_g(q).$$

$g=1$ 时 $\exp(-\sum_i x^i/i)=1-x$，回到上一节。比较 $p^2q^1$ 的系数（类似自检题 4 的计算）给出扭曲版本的复制公式

$$c_g(4)=c_g(3)+\frac{c_g(1)^2-c_{g^2}(1)}{2}.$$

以[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)的 $T_{2A}=q^{-1}+4372q+96256q^2+1240002q^3+10698752q^4+\cdots$ 为例（$g^2=1$，$c_{g^2}(1)=196884$）：$1240002+\tfrac12(4372^2-196884)=1240002+9458750=10698752$；$T_{2B}=q^{-1}+276q-2048q^2+11202q^3-49152q^4+\cdots$ 同样满足 $11202+\tfrac12(276^2-196884)=-49152$（两者均已用 $\eta$ 商展开核对）。满足全部这类关系的函数族称为**完全可复制的**。

证明的收尾是一个有限计算：

**1.** 扭曲分母恒等式说明每个 $T_g$ 是完全可复制的，其系数由有限多个低阶系数（连同 $T_{g^i}$ 的系数）递推决定。

**2.** Conway–Norton 表中的每个 Hauptmodul 也是完全可复制的（可直接验证）。

**3.** 因此只需对 $\mathbb{M}$ 的每个共轭类，比较 $T_g$ 与表中函数的前若干个系数；前者可以从 $V^\natural$ 的构造与魔群特征标表算出。Borcherds 完成了这一核对，从而 $T_g$ 等于 Conway–Norton 表中的函数，猜想得证。

需要强调证明的逻辑性质：Borcherds 证明的是“$T_g$ 恰是表中那些函数”，而这些函数恰好都是亏格零群的 Hauptmoduln，是逐项对照后的结果。**为什么**魔群的分次迹必然是亏格零的 Hauptmodul，概念性的解释至今不完整；Duncan–Frenkel 等人从三维引力与 Rademacher 和的角度给出了部分解释（保守地说，这仍是活跃的研究方向）。

---

## 8. 物理视角与现状

**$c=24$ 全纯 CFT 的分类**。由第 3.2 节，$c=24$ 全纯 VOA 的特征标是 $J+\dim V_1$，$V_1$ 是一个约化李代数。Schellekens（1993）用模不变性与 $V_1$ 的结构给出 71 种可能的 $V_1$（包括 $V_1=0$ 与 24 个 Niemeier 格 VOA 的情形）。此后多组作者在 2020 年前后基本完成了对 $V_1\ne0$ 的 70 种情形的存在性与（给定 $V_1$ 时的）唯一性证明。$V_1=0$ 的情形，$V^\natural$ 是已知的唯一例子；FLM 猜想它在同构意义下唯一，这一**唯一性猜想仍是开放的**。

**三维引力**。Witten（2007）推测：负宇宙学常数的纯三维量子引力，在 Brown–Henneaux 中心荷 $c=24k$ 处，对偶于一个“极值”全纯 CFT——它没有权低于 $k+1$ 的非平凡 Virasoro 初级态；$k=1$ 时这正是 $V_1=0$ 的条件，候选者就是 $V^\natural$（AdS/CFT 的一般背景见[第 9 章](./09-calabi-yau-compactification-ads-cft.md)）。这一推测对大 $k$ 的情形受到多方质疑，至今没有定论；但 $k=1$ 的数值一致性是可以直接检查的：[第 1 章](./01-two-dimensional-cft.md)自检题 5 的 Cardy 熵公式给出

$$S(L_0)\approx 2\pi\sqrt{\frac{c}{6}L_0}\ \xrightarrow{\ c=24,\ L_0\approx n\ }\ 2\pi\sqrt{4n}=4\pi\sqrt n ,$$

而 Rademacher 精确公式（[数论第 7s3 章](../../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)）的领头项是

$$c(n)\sim\frac{e^{4\pi\sqrt n}}{\sqrt2\,n^{3/4}}.$$

Python 核对：$n=5$ 时比值 $c(n)\big/\big(e^{4\pi\sqrt n}/\sqrt2 n^{3/4}\big)=0.9865$，$n=10$ 时为 $0.9905$。也就是说，月光模的态密度精确具有 $c=24$ 的 BTZ 黑洞熵的形式 $\ln c(n)\approx 4\pi\sqrt n$。

---

## 9. 导览：模拟模形式、Mathieu 月光与本影月光

魔群月光的模对象是真正的模函数。2010 年以后出现的新月光现象，模对象换成了**模拟模形式**。

### 9.1 模拟模形式

Ramanujan 1920 年的最后一封信列出了十几个“mock theta 函数”，例如

$$f(q)=\sum_{n\ge0}\frac{q^{n^2}}{(1+q)^2(1+q^2)^2\cdots(1+q^n)^2}=1+q-2q^2+3q^3-3q^4+3q^5-5q^6+7q^7-6q^8+\cdots$$

（已用级数展开核对）。它们在尖点附近的渐近行为像 theta 函数，却不是任何模形式。Zwegers（2002 年博士论文）找到了正确框架：存在一个非全纯修正 $g^{*}$，使 $\hat f=f+g^{*}$ 按权 $\tfrac12$ 的（向量值）模形式变换。一般地：

- **调和 Maass 形式** $\hat f$：权 $k$、在 $\mathrm{SL}_2(\mathbb{Z})$ 子群下按权 $k$ 变换，被权 $k$ 双曲 Laplace 算子零化，可分解为全纯部分 $f^+$ 与非全纯部分 $f^-$。
- 全纯部分 $f^+$ 称为**模拟模形式**。
- 算子 $\xi_k=2i\,y^k\,\overline{\partial_{\bar\tau}}$ 把 $\hat f$ 映为一个权 $2-k$ 的全纯模形式 $g$（只依赖于 $f^-$），称为 $f$ 的**影子**（shadow）。影子为零当且仅当 $f$ 本身是模形式。

最干净的例子是 Zagier 的 **Hurwitz 类数生成函数**：

$$\mathcal{H}(\tau)=\sum_{n\ge0}H(n)q^n=-\frac1{12}+\frac13q^3+\frac12q^4+q^7+q^8+q^{11}+\frac43q^{12}+2q^{15}+\cdots$$

其中 $H(n)$ 是判别式 $-n$ 的正定二元二次型类数（$ax^2+bxy+cy^2$ 的约化型计数，带 $\tfrac12,\tfrac13$ 权重；与[数论第 19 章](../../number-theory/docs/19-quadratic-forms-hasse-minkowski.md)的二次型理论相接），上面的系数已用约化型计数核对。$\mathcal{H}$ 是 $\Gamma_0(4)$ 上权 $\tfrac32$ 的模拟模形式，加上一个由 $\theta$ 决定的非全纯修正项后成为调和 Maass 形式，其影子正比于 $\theta(\tau)=\sum_{n\in\mathbb{Z}}q^{n^2}$（权 $2-\tfrac32=\tfrac12$）。

### 9.2 Mathieu 月光

**K3 椭圆亏格**。K3 曲面上的 $\mathcal{N}=(4,4)$ 超共形 $\sigma$ 模型（$c=6$）的椭圆亏格 $Z_{K3}(\tau,z)$ 是一个权 0、指标 1 的弱 Jacobi 形式，$Z_{K3}=2\phi_{0,1}$，且 $Z_{K3}(\tau,0)=\chi(K3)=24$。按 $\mathcal{N}=4$ 超共形代数（$c=6$，Ramond 扇区）的不可约表示特征标分解（第 2 章的超对称在世界面上的二维版本）：无质量表示 $\operatorname{ch}_{h=1/4,l=0}$，以及有质量表示 $\operatorname{ch}_{h=n+1/4}=q^{n-1/8}\,\theta_1(\tau,z)^2/\eta(\tau)^3$，

$$Z_{K3}(\tau,z)=24\,\operatorname{ch}_{h=1/4,l=0}+\sum_{n\ge0}A_n\operatorname{ch}_{h=n+1/4},$$

其中 $n=0$ 项是阈值处形式上的有质量特征标（它分解为无质量的 $l=\tfrac12$ 特征标加 2 倍 $l=0$ 特征标）。系数为

$$A_n=-2,\ 90,\ 462,\ 1540,\ 4554,\ 11592,\ 27830,\ \dots$$

Eguchi–Ooguri–Tachikawa（2010）注意到：$24=23+1$，$90=45+\overline{45}$，$462=231+\overline{231}$，$1540=770+\overline{770}$，$4554=2\times2277$，$11592=2\times5796$，括号里全是 Mathieu 群 $M_{24}$ 的不可约表示维数（$M_{24}$ 与 Golay 码见[抽象代数第 8 章](../../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)）。生成函数

$$H(\tau)=q^{-1/8}\big(-2+90q+462q^2+1540q^3+\cdots\big)=\frac{-2E_2(\tau)+48F_2^{(2)}(\tau)}{\eta(\tau)^3},\qquad F_2^{(2)}=\sum_{\substack{r\gt s\gt0\\ r-s\ \text{奇}}}(-1)^r s\,q^{rs/2}$$

是权 $\tfrac12$ 的模拟模形式，影子正比于 $\eta(\tau)^3$（右边的表达式已用级数展开核对前 8 个系数）。

**现状**：Cheng、Gaberdiel–Hohenegger–Volpato、Eguchi–Hikami 等算出了全部 $M_{24}$ 共轭类的扭曲版本 $H_g$；Gannon（2016）证明确实存在一个分次 $M_{24}$-模，其分次迹给出全部 $H_g$。但**至今没有像 $V^\natural$ 那样的自然构造**。更令人意外的是 Gaberdiel–Hohenegger–Volpato（2011）的定理：K3 $\sigma$ 模型（保持 $\mathcal{N}=(4,4)$ 与谱流）的对称群都是 Conway 群 $\mathrm{Co}_0$ 的子群（固定 $\Lambda\otimes\mathbb{R}$ 中一个 4 维子空间），**没有一个包含 $M_{24}$**。所以 $M_{24}$ 不是任何单个 K3 模型的对称群，它从哪里来仍是谜。

### 9.3 本影月光

Cheng–Duncan–Harvey（2012–2014）把 Mathieu 月光放进一个更大的家族。24 维偶幺模格（Niemeier 格）共 24 个：23 个带根系 $X$（如 $A_1^{24}$、$A_2^{12}$、$D_{24}$、$E_8^3$ 等，每个 $X$ 的各分量 Coxeter 数相同），外加没有根的 Leech 格。对每个带根系的 Niemeier 格 $L^X$：

- 群 $G^X=\operatorname{Aut}(L^X)/W(X)$（格自同构模去根系的 Weyl 群）；
- 一个向量值权 $\tfrac12$ 模拟模形式 $H^X$，其影子是由根系 $X$ 决定的一元 theta 级数；
- 猜想：存在分次 $G^X$-模，其分次迹给出 $H^X_g$。

$X=A_1^{24}$ 给出 $G^X=M_{24}$，$H^X$ 就是 Mathieu 月光的 $H$；$X=A_2^{12}$ 给出 $G^X=2.M_{12}$。“umbral”一词来自拉丁语 umbra（影子），因为整个结构由影子决定。Duncan–Griffin–Ono（2015）证明了这些模的存在性（与 Mathieu 情形一样，存在性证明不提供自然构造）。第 24 个 Niemeier 格 Leech 格没有根，它的对称群是 Conway 群，而 Leech 格经第 6 节的轨形通向魔群——三种月光通过 Niemeier 格联系在一起。

### 9.4 对比

| | 魔群月光 | Mathieu 月光 | 本影月光 |
| --- | --- | --- | --- |
| 群 | 魔群 $\mathbb{M}$ | $M_{24}$ | $G^X=\operatorname{Aut}(L^X)/W(X)$，23 个 |
| 模对象 | 模函数 $J$ 与 Hauptmoduln $T_g$ | 权 $\tfrac12$ 模拟模形式 $H$，影子 $\propto\eta^3$ | 向量值权 $\tfrac12$ 模拟模形式 $H^X$ |
| 来源 | $c=24$ 全纯 VOA $V^\natural$ | K3 椭圆亏格的 $\mathcal{N}=4$ 分解 | 带根 Niemeier 格 $L^X$ |
| 关键格 | Leech 格 $\Lambda$ | $A_1^{24}$ Niemeier 格 | 23 个带根 Niemeier 格 |
| 证明状态 | FLM 1988 构造 + Borcherds 1992 证明 | Gannon 2016 证明模存在，无自然构造 | Duncan–Griffin–Ono 2015 证明模存在 |

---

## 小结

- **VOA 公理**是第 1 章 CFT 结构的代数化：分次空间、态–场对应 $Y(a,z)=\sum a_{(n)}z^{-n-1}$、真空、Virasoro 共形向量、平移与局部性；Zhu 定理保证全纯 VOA 的特征标模不变，$c=24$ 时 $\operatorname{ch}=J+\dim V_1$。
- **格 VOA** $V_L=M(1)\otimes\mathbb{C}[L]$ 的特征标是 $\Theta_L/\eta^d$；$V_{E_8}$ 的 $V_1$ 是 248 维 $E_8$ 李代数；Leech 格 VOA 特征标 $j-720$，权 1 有 24 个交换态。
- **FLM 轨形**：$V^\natural=V_\Lambda^+\oplus V_\Lambda^{T,+}$，扭曲基态权 $24/16=3/2$、简并 $2^{12}$；$V^\natural_1=0$，$V^\natural_2=300+98280+98304=196884$，$\operatorname{ch}V^\natural=J$，$\operatorname{Aut}V^\natural=\mathbb{M}$。
- **Borcherds 证明**：no-ghost 定理把 $V^\natural\otimes V_{II_{1,1}}$ 的物理态变成魔群李代数 $\mathfrak{m}$，$\dim\mathfrak{m}_{(m,n)}=c(mn)$；分母恒等式 $p^{-1}\prod(1-p^mq^n)^{c(mn)}=J(p)-J(q)$ 及其扭曲版本给出完全可复制性，有限核对完成证明。
- **新月光**：Mathieu 月光（K3 椭圆亏格、$M_{24}$）与本影月光（Niemeier 格、$G^X$）以模拟模形式为模对象，模的存在性已证明，自然构造仍缺。

---

## 自检问题

1. **用 $\Theta_{E_8}=E_4=1+240q+2160q^2+\cdots$ 与 $1/\eta^8$ 的展开，算出 $V_{E_8}$ 权 1 与权 2 空间的维数，并用振子与动量态逐一解释。**

<details markdown="1">
<summary>点击显示答案</summary>

$1/\prod(1-q^n)^8=1+8q+44q^2+\cdots$：$q^1$ 是 $\alpha^i_{-1}$ 的 8 种选法；$q^2$ 是 $\alpha^i_{-2}$（8 种）加 $\alpha^i_{-1}\alpha^j_{-1}$（$\binom{9}{2}=36$ 种），共 44。乘以 $E_4$：

$$(1+240q+2160q^2)(1+8q+44q^2)=1+(240+8)q+(2160+240\cdot8+44)q^2+\cdots=1+248q+4124q^2+\cdots$$

权 1：8 个 $\alpha^i_{-1}\lvert 0\rangle$ 加 240 个根 $e^v$，$248=\dim E_8$。权 2：2160 个 $(v,v)=4$ 的 $e^v$，240 个根各配 8 个 $\alpha^i_{-1}e^v$ 共 1920，加 44 个纯振子态，合计 4124。

</details>

2. **由 $\Theta_\Lambda=E_4^3-720\Delta$ 算出 Leech 格 VOA 的权 1、权 2 维数，并解释为什么权 1 的李代数是交换的。**

<details markdown="1">
<summary>点击显示答案</summary>

$E_4^3$ 的 $q^1$ 系数是 $3\cdot240=720$，$q^2$ 系数是 $3\cdot2160+3\cdot240^2=6480+172800=179280$；$\Delta=q-24q^2+\cdots$。所以

$$\Theta_\Lambda=1+(720-720)q+(179280+720\cdot24)q^2+\cdots=1+0\cdot q+196560q^2+\cdots$$

$q^1$ 系数为 0 说明没有根。除以 $\eta^{24}=q\prod(1-q^n)^{24}$，$1/\prod(1-q^n)^{24}=1+24q+324q^2+\cdots$：$\operatorname{ch}=q^{-1}(1+24q+(324+196560)q^2+\cdots)$。权 1 为 24，权 2 为 $324+196560=196884$，其中 $324=300+24$ 是 $\alpha_{-1}\alpha_{-1}$ 与 $\alpha_{-2}$ 两类振子态。权 1 只有 $\alpha^i_{-1}\lvert 0\rangle$，括号 $[a,b]=a_{(0)}b=\alpha^i_0\alpha^j_{-1}\lvert 0\rangle$，而 $\alpha^i_0$ 在零动量态上为 0，故 $V_1=\mathfrak{u}(1)^{24}$ 交换。

</details>

3. **说明 $V^\natural_2=300+98280+98304$ 每一项的来源，并解释为什么 $\alpha^i_{-2}\lvert 0\rangle$ 与扭曲基态 $T$ 不在 $V^\natural_2$ 或 $V^\natural$ 中。**

<details markdown="1">
<summary>点击显示答案</summary>

未扭曲扇区权 2 的态：$\alpha^i_{-1}\alpha^j_{-1}\lvert 0\rangle$（300 个，两个振子，$\theta$ 偶，保留）；$\alpha^i_{-2}\lvert 0\rangle$（24 个，一个振子，$\theta\alpha_{-2}\theta^{-1}=-\alpha_{-2}$，$\theta$ 奇，投掉）；$e^v$（$(v,v)=4$，196560 个），$\theta e^v=e^{-v}$，不变组合 $e^v+e^{-v}$ 共 $196560/2=98280$ 个。未扭曲部分权 2 共 $300+98280=98580$，与第 6.3 节表中 $\operatorname{ch}V_\Lambda^+$ 的 $q^1$ 系数一致。

扭曲扇区：基态 $T$ 的权为 $24\times\tfrac1{16}=\tfrac32$。为使 $V^\natural$ 的权全为整数，$\theta$ 在 $T$ 上取 $-1$，于是保留的是奇数个半整数振子的态：$T$ 本身（0 个振子，权 $\tfrac32$）被投掉，$\alpha^i_{-1/2}T$（1 个振子，权 2）保留，共 $24\cdot4096=98304$。总和 $196884=c(1)$。

</details>

4. **从分母恒等式 $(p^{-1}-q^{-1})\prod_{m,n\ge1}(1-p^mq^n)^{c(mn)}=J(p)-J(q)$ 出发，比较 $p^2q^1$ 的系数，推出 $c(4)=c(3)+\tfrac12(c(1)^2-c(1))$ 并代入数值核对。**

<details markdown="1">
<summary>点击显示答案</summary>

记乘积为 $P=\sum P_{a,b}p^aq^b$。左边 $p^2q^1$ 的系数是 $P_{3,1}-P_{2,2}$；右边 $J(p)-J(q)$ 没有 $p^2q^1$ 项，为 0。

$P_{3,1}$：$q$ 的次数为 1，只能来自单个因子 $(1-p^3q)^{c(3)}$ 的一次项，$P_{3,1}=-c(3)$。

$P_{2,2}$：单个因子 $(1-p^2q^2)^{c(4)}$ 的一次项给 $-c(4)$；因子 $(1-pq)^{c(1)}$ 的二次项给 $\binom{c(1)}{2}$；其余组合如 $(p q^2)(p)$ 不存在（$n\ge1$）。所以 $P_{2,2}=-c(4)+\tfrac12c(1)(c(1)-1)$。

于是 $-c(3)+c(4)-\tfrac12(c(1)^2-c(1))=0$，即

$$c(4)=c(3)+\frac{c(1)^2-c(1)}{2}=864299970+\frac{196884^2-196884}{2}=864299970+19381556286=20245856256 .$$

与 $J$ 的第 4 个系数完全一致。同理 $p^1q^1$ 系数给出 $P_{2,1}-P_{1,2}=-c(2)+c(2)=0$，是平凡的自洽检查。

</details>

5. **用第 1 章的 Cardy 公式估计 $V^\natural$ 在 $L_0\approx n$ 处的熵，并与 $c(n)$ 的渐近 $e^{4\pi\sqrt n}/(\sqrt2n^{3/4})$ 比较；解释为什么指数部分必然一致。**

<details markdown="1">
<summary>点击显示答案</summary>

Cardy 公式 $S\approx2\pi\sqrt{cL_0/6}$，代入 $c=24$、$L_0\approx n$：

$$S\approx2\pi\sqrt{\frac{24n}{6}}=2\pi\cdot2\sqrt n=4\pi\sqrt n .$$

而 $\ln c(n)=4\pi\sqrt n-\tfrac34\ln n-\tfrac12\ln2+o(1)$，领头项相同；Python 给出 $n=5$、$10$ 时 $c(n)$ 与 $e^{4\pi\sqrt n}/(\sqrt2n^{3/4})$ 之比为 $0.9865$、$0.9905$。

指数一致的原因：两者用的是同一个模变换。$\operatorname{ch}V^\natural=J$ 模不变，$S$ 变换把高温 $\tau\to i0^+$ 映为低温 $\tau'\to i\infty$，那里由真空项 $q'^{-1}=q'^{-c/24}$ 主导，给出 $\ln Z\approx 4\pi^2/\beta\cdot(c/24)$ 与 $c=24$ 时的 $4\pi\sqrt n$；Rademacher 公式只是把这个鞍点估计做成了收敛级数，次领头的 $n^{-3/4}$ 来自鞍点附近的 Gauss 积分（即 Bessel 函数的渐近展开）。

</details>

---

## 参考

- I. Frenkel, J. Lepowsky & A. Meurman, *Vertex Operator Algebras and the Monster*, Academic Press (1988)（$V_L$、扭曲模与 $V^\natural$ 的构造，$\operatorname{Aut}V^\natural=\mathbb{M}$）。
- R. E. Borcherds, "Monstrous moonshine and monstrous Lie superalgebras", *Invent. Math.* 109 (1992), 405–444（no-ghost 定理的使用、魔群李代数、扭曲分母恒等式）。
- T. Gannon, *Moonshine beyond the Monster*, Cambridge University Press (2006)，第 4–7 章（VOA、轨形与 Borcherds 证明的综合讲述）。
- V. Kac, *Vertex Algebras for Beginners*, 2nd ed., AMS University Lecture Series 10（VOA 公理、局部性与格 VOA）。
- Y. Zhu, "Modular invariance of characters of vertex operator algebras", *J. Amer. Math. Soc.* 9 (1996)。
- P. Goddard & C. B. Thorn, "Compatibility of the dual Pomeron with unitarity and the absence of ghosts in the dual resonance model", *Phys. Lett. B* 40 (1972)（no-ghost 定理）。
- J. Polchinski, *String Theory*, Vol. 1, Ch. 4（BRST 量子化与 no-ghost 定理的物理讲法）。
- E. Witten, "Three-dimensional gravity revisited", arXiv:0706.3359 (2007)。
- T. Eguchi, H. Ooguri & Y. Tachikawa, "Notes on the K3 surface and the Mathieu group $M_{24}$", *Exp. Math.* 20 (2011)。
- M. Cheng, J. Duncan & J. Harvey, "Umbral moonshine", *Commun. Number Theory Phys.* (2014)；"Umbral moonshine and the Niemeier lattices", *Res. Math. Sci.* 1 (2014)。
- J. Duncan, M. Griffin & K. Ono, "Proof of the umbral moonshine conjecture", *Res. Math. Sci.* 2 (2015)；"Moonshine", *Res. Math. Sci.* 2 (2015)（综述）。
- S. Zwegers, *Mock Theta Functions*, PhD thesis, Utrecht (2002)。
- D. Zagier, "Ramanujan's mock theta functions and their applications", Séminaire Bourbaki, exposé 986 (2007)。
