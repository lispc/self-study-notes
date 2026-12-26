# $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示与自守 $L$-函数

> **路线图位置**：数论与自守形式 · 第三部分 · 第 8 章
> **前置知识**：[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 7 章 模形式、Hecke 算子与椭圆曲线的模性](./07-modular-forms-and-modularity.md)、[抽象代数第 6 章 群表示与对偶表示](../../abstract-algebra/docs/06-group-representations.md)
> **学习目标**：完成从经典模形式到阿代尔群表示的观念跃升；理解 $n=1,2$ 到一般 $n$ 的光滑阶梯；掌握尖点条件、幺正归一化、Flath 受限张量积分解与 Satake 参数；建立标准自守 $L$-函数 $L(s,\pi)$、完备化 $\Lambda(s,\pi)$、对偶表示 $\tilde\pi$ 与 Godement–Jacquet 函数方程的完整图景。

---

## 1. 一句话总结

**把经典的模形式提升到阿代尔群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的右平移表示中，并用"沿所有真抛物子群幂幺根的常数项积分为零"筛选出离散谱里的不可约原子——这就是幺正尖点自守表示 $\pi$；它自动因子分解为各局部位置的张量积，且由 Godement–Jacquet 定理赋予全平面延拓与函数方程 $\Lambda(s,\pi)=\varepsilon(s,\pi)\Lambda(1-s,\tilde\pi)$。**

---

## 2. 为什么要从经典模形式升级到阿代尔群表示？

[第 7 章](./07-modular-forms-and-modularity.md)中的全纯模形式已经足够证明椭圆曲线的模性与费马大定理，但面对一般的代数簇 $X$（例如亏格 $g\ge 2$ 的曲线、高维流形、或椭圆曲线的对称幂 $\operatorname{Sym}^m E$），经典上半平面的语言很快碰到了天花板：

1. **只涵盖了 $\mathrm{GL}_2$**：一般 $n$ 维动机（如 2 维以上伽罗瓦表示、$g\ge 2$ 曲线的 $H^1$）对应的是 $\mathrm{GL}_n$ 上的对象，而不是单个上半平面 $\mathbb{H}$ 上的函数。
2. **割裂了全纯与非全纯**：一些数论对象（如偶/奇 Maass 波形式，对应实二次域上的 Artin 表示）根本不是全纯函数，却是拉普拉斯算子的本征函数；在群表示框架下，全纯模形式和 Maass 形式只是无穷远位 $\pi_\infty$ 选了不同类型（离散序列 vs 主序列）！
3. **割裂了 $\infty$ 与有限素数 $p$**：经典理论里，水平 $N$ 的同余子群 $\Gamma_0(N)$ 和 Hecke 算子 $T_p$ 像是手工拼凑的技巧；在阿代尔群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上，无穷远位 $\mathbb{R}$ 和每个有限位 $\mathbb{Q}_p$ 平起平坐，Hecke 本征形式自然化身为**局部表示 $\pi_p$**！

---

## 3. 从 $n=1,2$ 到一般 $n$ 的光滑阶梯

### 3.1 第一阶：$n = 1$（Hecke 特征）

当 $n=1$ 时，$\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}}) = \mathbb{A}_{\mathbb{Q}}^\times$ 是阿代尔可逆元群（伊代尔群），商空间是伊代尔类群 $\mathrm{GL}_1(\mathbb{Q})\backslash\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}}) = \mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times$。

因为群是**交换的**，它的不可约幺正表示全都是一维的——也就是连续特征

$$\chi\colon \mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \longrightarrow S^1.$$

这就是幺正 **Hecke 特征**（又称 Grössencharakter）。回忆 $\mathbb{A}_{\mathbb{Q}}^\times \cong \mathbb{R}_{\gt 0} \times \mathbb{A}_{\mathbb{Q}}^1$（其中 $\mathbb{A}_{\mathbb{Q}}^1 = \{x\colon \lvert x\rvert_{\mathbb{A}}=1\}$ 满足 $\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^1$ 紧致），因此每个幺正 Hecke 特征都形如 $\chi_0 \cdot \lvert\cdot\rvert_{\mathbb{A}}^{it}$（$t\in\mathbb{R}$），其中本原 Dirichlet 特征 $\chi\pmod q$ 恰是无穷远位 $\chi_\infty$ 只取值于 $\{\pm 1\}$（且 $t=0$）的特例。

### 3.2 第二阶：$n = 2$（把尖点模形式提升为群上的函数）

设 $f\in S_k(\Gamma_0(N))$ 是权 $k$ 尖点形式（暂取平凡 nebentypus 特征）。利用矩阵作用 $g\mapsto g\cdot i$，把上半平面写成齐性空间：

$$\mathbb{H} \cong \mathrm{SL}_2(\mathbb{R}) / \mathrm{SO}(2) \cong \mathrm{GL}_2^+(\mathbb{R}) / \bigl(\mathbb{R}_{\gt 0}\,\mathrm{SO}(2)\bigr).$$

先把 $f$ 提升为 $\mathrm{GL}_2^+(\mathbb{R})$ 上的光滑函数 $\tilde f_\infty$：

$$\tilde f_\infty(g_\infty) := (\det g_\infty)^{k/2}\,(ci + d)^{-k}\,f(g_\infty\cdot i), \qquad g_\infty = \begin{pmatrix} a & b \\ c & d \end{pmatrix}\in\mathrm{GL}_2^+(\mathbb{R}).$$

立刻验证它的两个神奇性质（由上循环恒等式 $j(\gamma g_\infty, i) = j(\gamma, g_\infty\cdot i)j(g_\infty, i)$）：
- **左 $\Gamma_0(N)$-不变**：对 $\gamma\in\Gamma_0(N)$，$\tilde f_\infty(\gamma g_\infty) = \tilde f_\infty(g_\infty)$（恰由 $f\mid_k\gamma = f$ 给出！）；
- **右 $\mathrm{SO}(2)$-等变（权 $k$）**：对旋转矩阵 $r_\theta = \begin{pmatrix}\cos\theta & \sin\theta \\ -\sin\theta & \cos\theta\end{pmatrix}$，有 $j(r_\theta, i) = -i\sin\theta + \cos\theta = e^{-i\theta}$，故 $\tilde f_\infty(g_\infty r_\theta) = e^{ik\theta}\tilde f_\infty(g_\infty)$；
- **中心不变**：标量矩阵 $\lambda I$（$\lambda\gt 0$）给出 $(\lambda^2)^{k/2}\lambda^{-k} = 1$！

再定义与 $\Gamma_0(N)$ 匹配的紧致开子群 $K_0(N) = \prod_p K_{0,p}(N) \subset \mathrm{GL}_2(\widehat{\mathbb{Z}})$，其中

$$K_{0,p}(N) = \left\{\begin{pmatrix} a & b \\ c & d \end{pmatrix} \in \mathrm{GL}_2(\mathbb{Z}_p) \;\colon\; c \equiv 0 \pmod{N\mathbb{Z}_p}\right\}.$$

（当 $p\nmid N$ 时就是完整的极大紧致子群 $\mathrm{GL}_2(\mathbb{Z}_p)$。）由于 $\mathbb{Q}$ 的类数为 $1$，有 $\mathbb{A}_{\mathbb{Q}}^\times = \mathbb{Q}^\times \cdot \mathbb{R}_{\gt 0} \cdot \widehat{\mathbb{Z}}^\times$，结合 $\mathrm{SL}_2$ 的**强逼近定理**，得到关键的全局分解：

$$\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}}) = \mathrm{GL}_2(\mathbb{Q}) \cdot \mathrm{GL}_2^+(\mathbb{R}) \cdot K_0(N).$$

把任意 $g\in\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 写成 $g = \gamma g_\infty k$，定义**阿代尔提升函数**：

$$\boxed{\;\varphi_f(\gamma g_\infty k) := \tilde f_\infty(g_\infty) \qquad \bigl(\gamma\in\mathrm{GL}_2(\mathbb{Q}),\ g_\infty\in\mathrm{GL}_2^+(\mathbb{R}),\ k\in K_0(N)\bigr).\;}$$

检验良定义性：若 $\gamma g_\infty k = \gamma' g'_\infty k'$，则 $\gamma'^{-1}\gamma = (g'_\infty g_\infty^{-1})(k'k^{-1}) \in \mathrm{GL}_2(\mathbb{Q})\cap(\mathrm{GL}_2^+(\mathbb{R})K_0(N))$，它的每个元素必是行列式为 $+1$ 的整数矩阵且左下角被 $N$ 整除——恰好就是 $\Gamma_0(N)$！于是 $\tilde f_\infty(g'_\infty) = \tilde f_\infty((\gamma'^{-1}\gamma)g_\infty) = \tilde f_\infty(g_\infty)$！

现在让 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 通过**右平移** $(R(h)\varphi)(g) := \varphi(gh)$ 作用在 $\varphi_f$ 上，张成的子表示空间（严格说是 $(\mathfrak{g}_\infty, \mathrm{SO}(2))\times\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q},f})$-模的 $L^2$ 闭包）记作 **$\pi_f$**。一个深刻而优美的事实是：

> $f$ 是归一化 Hecke 本征新形式 $\iff$ $\pi_f$ 是**不可约**表示！

而且，对每个素数 $p$，右平移作用在 $K_{0,p}(N)$ 固定的子空间上，正好复现了经典 Hecke 算子 $T_p$！

### 3.3 第三阶：一般 $n$（$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的 $L^2$ 空间）

设 $n\ge 1$。$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的定义与 $n=1,2$ 一样采用受限直积：所有矩阵 $g=(g_v)$ 满足对几乎所有素数 $p$ 有 $g_p\in\mathrm{GL}_n(\mathbb{Z}_p)$。将 $\mathrm{GL}_n(\mathbb{Q})$ 对角嵌入其中，它是离散子群。

记中心为 $Z_n \cong \mathrm{GL}_1$（标量矩阵 $zI_n$）。给定一个连续幺正中心特征 $\omega\colon \mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \to S^1$，定义 Hilbert 空间

$$L^2\bigl(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}),\, \omega\bigr)$$

为所有满足以下三个条件的可测函数 $\varphi\colon \mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})\to\mathbb{C}$ 构成的完备空间：
1. **左自守性**：$\varphi(\gamma g) = \varphi(g)$（$\forall\,\gamma\in\mathrm{GL}_n(\mathbb{Q})$）；
2. **中心特征**：$\varphi(zg) = \omega(z)\varphi(g)$（$\forall\,z\in Z_n(\mathbb{A}_{\mathbb{Q}})$）；
3. **平方可积**：$\int_{Z_n(\mathbb{A}_{\mathbb{Q}})\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})} \lvert\varphi(g)\rvert^2\,\mathrm{d}g \lt \infty$。

（注意：由 $\lvert\omega(z)\rvert=1$，被积函数 $\lvert\varphi(g)\rvert^2$ 在中心 $Z_n(\mathbb{A}_{\mathbb{Q}})$ 下确实不变！而且商空间 $Z_n(\mathbb{A}_{\mathbb{Q}})\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 具有有限体积。）

群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 通过右平移 $(R(h)\varphi)(g) = \varphi(gh)$ 成为这个 Hilbert 空间上的**幺正表示**。

---

## 4. 尖点条件（Cuspidal）：筛选出离散谱的原子积木

整个 $L^2(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}),\omega)$ 既包含离散谱，又包含由低阶 $\mathrm{GL}_m$（$m\lt n$）诱导上来的**连续谱**（对应于 Eisenstein 级数）。要把真正属于 $\mathrm{GL}_n$ 自己的"基本粒子"分离出来，需要施加**尖点条件**。

### 4.1 精确定义

设 $n = n_1 + n_2 + \cdots + n_r$（$r\ge 2$，$n_i\ge 1$）是 $n$ 的一个非平凡有序分拆。对应的**标准真抛物子群** $P = MN$ 由分块上三角矩阵组成，其 Levi 因子 $M \cong \mathrm{GL}_{n_1}\times\cdots\times\mathrm{GL}_{n_r}$ 为分块对角矩阵，**幂幺根（unipotent radical）** $N$ 为对角块全是单位矩阵的分块上三角矩阵：

$$N = \left\{\begin{pmatrix} I_{n_1} & * & \cdots & * \\ 0 & I_{n_2} & \cdots & * \\ \vdots & & \ddots & \vdots \\ 0 & 0 & \cdots & I_{n_r} \end{pmatrix}\right\}.$$

**定义（尖点函数与尖点自守表示）**：函数 $\varphi\in L^2(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}),\omega)$ 称为**尖点的（cuspidal）**，如果对每一个标准真抛物子群 $P=MN$ 及几乎所有 $g\in\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$，它的**常数项积分**都为零：

$$\boxed{\;\int_{N(\mathbb{Q})\backslash N(\mathbb{A}_{\mathbb{Q}})} \varphi(ng)\,\mathrm{d}n = 0.\;}$$

全体尖点函数构成的闭不变子空间记作 $L^2_{\mathrm{cusp}}(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}),\omega)$。它在右平移下出现的每一个不可约子表示 $\pi$，称为 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的一个**（幺正）尖点自守表示（cuspidal automorphic representation）**。

### 4.2 检验 $n=1$ 与 $n=2$

- **$n = 1$**：没有真分拆（$r\ge 2$ 不存在），所以没有任何真抛物子群！条件空洞成立，因此**每一个**幺正 Hecke 特征 $\chi$ 都自动算作 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示。
- **$n = 2$**：只有一个标准真抛物子群（上三角 Borel 子群），其幂幺根是 $N = \left\{n(x) = \begin{pmatrix}1 & x\\ 0 & 1\end{pmatrix}\right\} \cong \mathbb{G}_a$。取 $g = \begin{pmatrix}y^{1/2}&0\\0&y^{-1/2}\end{pmatrix}\in\mathrm{GL}_2^+(\mathbb{R})$ 并回顾 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 的基本域为 $[0,1]\times\prod_p\mathbb{Z}_p$。因为 $n(x_f)\in K_0(N)$ 对所有 $x_f\in\prod_p\mathbb{Z}_p$ 不变，常数项积分精确化为：

$$\int_{N(\mathbb{Q})\backslash N(\mathbb{A}_{\mathbb{Q}})} \varphi_f(n(x)g)\,\mathrm{d}x = \int_0^1 \tilde f_\infty\!\left(\begin{pmatrix} 1 & x_\infty \\ 0 & 1 \end{pmatrix}\begin{pmatrix} y^{1/2} & 0 \\ 0 & y^{-1/2} \end{pmatrix}\right)\mathrm{d}x_\infty = y^{k/2}\int_0^1 f(x_\infty + iy)\,\mathrm{d}x_\infty = y^{k/2} a_0(f)!$$

看，**常数项积分为零 $\iff$ 模形式的第 $0$ 个傅里叶系数 $a_0(f)=0$**（对所有 $g$ 成立则等价于在**所有**尖点处常数项为零）！这正是"尖点（cuspidal）"一词的由来。

### 4.3 谱分解与重数一定理

施加尖点条件后，连续谱被彻底净化：

**定理（Gelfand–Piatetski-Shapiro；Shalika–Piatetski-Shapiro）**：
1. **纯离散分解**：$L^2_{\mathrm{cusp}}(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}),\omega)$ 正交直和分解为可数多个不可约幺正尖点自守表示：

$$L^2_{\mathrm{cusp}}\bigl(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}),\,\omega\bigr) = \widehat{\bigoplus_{\pi}} \pi.$$

2. **重数一（Multiplicity One）**：每一个不可约表示 $\pi$ 在上述分解中**至多出现一次**！
3. **强重数一（Jacquet–Shalika）**：两个尖点自守表示 $\pi_1, \pi_2$ 如果在**几乎所有**有限素数 $p$ 处同构（$\pi_{1,p}\cong\pi_{2,p}$），则它们**全局相等**（$\pi_1 = \pi_2$）！

简言之，尖点自守表示就是整个自守谱中彼此正交、独一无二的"基本原子"。

---

## 5. 幺正归一化（Normalized to be unitary）

在[第 9 章](./09-langlands-reciprocity-and-grh.md)陈述朗兰兹互反律与 GRH 时，总是强调一句话："设 $\pi$ 是 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示，**归一化为幺正的**（normalized to be unitary）"。这到底是什么意思？

对于任何一个尖点自守表示 $\pi$，它的中心特征 $\omega\colon\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times\to\mathbb{C}^\times$ 在 $\mathbb{R}_{\gt 0}$ 上的部分必形如 $r\mapsto r^{s_0}$。记 $t = \mathrm{Re}(s_0)/n \in \mathbb{R}$，作扭转：

$$\pi_{\mathrm{unit}} := \pi \otimes \lvert\det\rvert_{\mathbb{A}}^{-t}.$$

此时 $\pi_{\mathrm{unit}}$ 的中心特征 $\omega\cdot\lvert\cdot\rvert_{\mathbb{A}}^{-nt}$ 在所有 $z\in\mathbb{A}_{\mathbb{Q}}^\times$ 上模长恒为 $1$（即幺正特征），于是 $\pi_{\mathrm{unit}}$ 成为真正落在 $L^2_{\mathrm{cusp}}$ 中的**幺正**表示。反映在 $L$-函数上，扭转 $\lvert\det\rvert_{\mathbb{A}}^{t}$ 只是把复变量平移 $s \mapsto s + t$。

**以权 $k_{\mathrm{mod}}$ 模形式 $f\in S_{k_{\mathrm{mod}}}(\Gamma_0(N))$ 为例**（这里特意写 $k_{\mathrm{mod}}$ 以区别于[第 9 章](./09-langlands-reciprocity-and-grh.md)中上同调的权重 $k_{\mathrm{mot}} = k_{\mathrm{mod}} - 1$）：
- 我们在 §3.2 提升时乘了 $(\det g_\infty)^{k_{\mathrm{mod}}/2}$，已自动完成了幺正归一化！
- 它的结果是把经典傅里叶系数 $a_p(f)$ 统一除以 $p^{(k_{\mathrm{mod}}-1)/2}$：

$$L(s, \pi_f) = L\!\left(s + \frac{k_{\mathrm{mod}}-1}{2},\, f\right) \iff \boxed{\;L(s, f) = L\!\left(s - \frac{k_{\mathrm{mod}}-1}{2},\, \pi_f\right).\;}$$

- 特别地，对于椭圆曲线 $E/\mathbb{Q}$（$k_{\mathrm{mod}} = 2$，而 $H^1(E)$ 的上同调权重是 $k_{\mathrm{mot}} = 1$）：

$$L(E, s) = L(s, f) = L\!\left(s - \frac{1}{2},\, \pi_f\right)!$$

- 经过幺正归一化后，**所有** $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示的 $L$-函数，函数方程的对称中心都被铁律般统一在 **$\mathrm{Re}(s) = \frac{1}{2}$**！

---

## 6. Flath 受限张量积分解与 Satake 参数

### 6.1 Flath 定理

阿代尔群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 是所有局部群 $\mathrm{GL}_n(\mathbb{Q}_v)$ 的受限直积。它的不可约（容许）表示也拥有一个同样干净的"欧拉乘积"式分解：

**定理（Flath, 1979）**：$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的每一个不可约尖点自守表示 $\pi$ 都可以唯一地（在同构意义下）分解为局部不可约表示的**受限张量积**：

$$\boxed{\;\pi \cong \sideset{}{'}\bigotimes_{v\in M_{\mathbb{Q}}} \pi_v = \pi_\infty \otimes \sideset{}{'}\bigotimes_p \pi_p,\;}$$

其中：
- $\pi_\infty$ 是 $\mathrm{GL}_n(\mathbb{R})$ 的不可约表示（严格说是 $(\mathfrak{gl}_n(\mathbb{C}), O(n))$-模）；
- 对每个素数 $p$，$\pi_p$ 是 $\mathrm{GL}_n(\mathbb{Q}_p)$ 的不可约光滑容许表示；
- 对**几乎所有**素数 $p$，$\pi_p$ 是**未分歧的（unramified / spherical）**，即 $\pi_p$ 中存在非零向量（唯一的伸缩倍数，记为 $v_p^0$）被极大紧致子群 $K_p = \mathrm{GL}_n(\mathbb{Z}_p)$ 固定。

"受限"的含义与阿代尔相同：张量积由纯张量 $\otimes_v w_v$ 张成，其中对几乎所有素数 $p$ 要求 $w_p = v_p^0$。

### 6.2 Satake 参数

对于未分歧的有限位 $p$，**Satake 同构**告诉我们：$\mathrm{GL}_n(\mathbb{Q}_p)$ 的不可约未分歧表示 $\pi_p$ 与对偶复群 $\mathrm{GL}_n(\mathbb{C})$ 中的半单共轭类一一对应！更具体地，每个未分歧 $\pi_p$ 由一组（不计顺序的）$n$ 个非零复数确定：

$$A_{\pi_p} \sim \mathrm{diag}\bigl(\alpha_{p,1},\, \alpha_{p,2},\, \dots,\, \alpha_{p,n}\bigr) \in \mathrm{GL}_n(\mathbb{C}) / \text{共轭},$$

它们称为 $\pi_p$ 的 **Satake 参数**（满足 $\prod_{i=1}^n \alpha_{p,i} = \omega_p(p)$，其中 $\omega_p$ 是中心特征在 $p$ 处的分量）。

用已知的两个例子立刻验算：

| 群与对象 | 未分歧 $\pi_p$ 的 Satake 参数 | 乘积 $\det A_{\pi_p}$ |
| :--- | :--- | :--- |
| $\mathrm{GL}_1$：Hecke 特征 $\chi$ | $\{\chi_p(p)\}$ | $\chi_p(p)$ |
| $\mathrm{GL}_2$：权 $k_{\mathrm{mod}}$ 新形式 $f$（$p\nmid N$，平凡 nebentypus） | $\{\alpha_p, \beta_p\}$，满足 $\alpha_p + \beta_p = a_p p^{-(k_{\mathrm{mod}}-1)/2}$ | $\alpha_p\beta_p = 1$ |
| $\mathrm{GL}_n$：$\pi = \bigotimes'_v \pi_v$ | $\{\alpha_{p,1},\dots,\alpha_{p,n}\}$ | $\omega_p(p)$ |

顺便指出：**广义 Ramanujan 猜想**断言，对所有未分歧素数 $p$，幺正尖点自守表示的每个 Satake 参数都落在单位圆上：$\lvert\alpha_{p,i}\rvert = 1$。（对于 $\mathrm{GL}_2$ 全纯模形式，这正是 Deligne 定理 $\lvert a_p p^{-(k_{\mathrm{mod}}-1)/2}\rvert\le 2 \iff \lvert\alpha_p\rvert=\lvert\beta_p\rvert=1$；一般 $\mathrm{GL}_n$ 目前尚属开放，但 Jacquet–Shalika 已无条件证明了界 $\lvert\alpha_{p,i}\rvert \lt p^{1/2}$。）

---

## 7. 自守 $L$-函数、对偶表示与 Godement–Jacquet 定理

### 7.1 局部因子、全局 $L$-函数与完备化

凭借 Flath 分解和 Satake 参数，我们给任意幺正尖点自守表示 $\pi = \bigotimes'_v \pi_v$ 定义**标准自守 $L$-函数**：

- **未分歧有限位 $p$**：

$$\boxed{\;L_p(s, \pi_p) := \det\!\bigl(I_n - A_{\pi_p}\,p^{-s}\bigr)^{-1} = \prod_{i=1}^n \frac{1}{1 - \alpha_{p,i}\,p^{-s}}.\;}$$

- **分歧有限位 $p$**（仅有限个）：通过 Godement–Jacquet 局部 zeta 积分的最大公因式定义，仍是一个次数 $\le n$ 的 $p^{-s}$ 多项式的倒数 $L_p(s,\pi_p) = P_p(p^{-s})^{-1}$。
- **无穷远位 $\infty$**：按局部朗兰兹对应（Langlands 分类），$L_\infty(s,\pi_\infty)$ 是若干个平移后的实/复 $\Gamma$ 因子的乘积，其中

$$\Gamma_{\mathbb{R}}(s) := \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right), \qquad \Gamma_{\mathbb{C}}(s) := 2(2\pi)^{-s}\Gamma(s) = \Gamma_{\mathbb{R}}(s)\Gamma_{\mathbb{R}}(s+1).$$

（用 $\mathrm{GL}_2$ 权 $k_{\mathrm{mod}}$ 模形式核对：$L_\infty(s,\pi_{f,\infty}) = \Gamma_{\mathbb{C}}\!\bigl(s + \frac{k_{\mathrm{mod}}-1}{2}\bigr) = 2(2\pi)^{-(s+(k_{\mathrm{mod}}-1)/2)}\Gamma\!\bigl(s + \frac{k_{\mathrm{mod}}-1}{2}\bigr)$，与[第 7 章](./07-modular-forms-and-modularity.md)分毫不差！）

把所有有限位乘起来得到**自守 $L$-函数**，再乘上无穷远因子得到**完备自守 $L$-函数**：

$$L(s, \pi) := \prod_p L_p(s, \pi_p), \qquad \Lambda(s, \pi) := L_\infty(s, \pi_\infty)\,L(s, \pi).$$

由 Jacquet–Shalika 的界 $\lvert\alpha_{p,i}\rvert\lt p^{1/2}$，可严格证明上述欧拉乘积在右半平面 **$\mathrm{Re}(s)\gt 1$**（严格说利用 Rankin–Selberg 估计可证明到 $\mathrm{Re}(s)\gt 1$！）绝对且内闭一致收敛，且在 $\mathrm{Re}(s)\gt 1$ 上无零点。（对非分歧因子本身，单看 $\lvert\alpha_{p,i}\rvert\lt p^{1/2}$ 只给 $\mathrm{Re}(s)\gt 3/2$，但结合 Rankin–Selberg 对 $L(s,\pi\times\tilde\pi)$ 在 $s=1$ 处单极点的分析，能把 $L(s,\pi)$ 欧拉乘积的绝对收敛域收紧到 $\mathrm{Re}(s)\gt 1$！）

### 7.2 对偶（反步）表示 $\tilde\pi$

在[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)中，表示 $\pi$ 的对偶（反步）表示 $\tilde\pi$ 作用在对偶空间 $V^\vee$ 上，定义为 $\langle\tilde\pi(g)\lambda, v\rangle = \langle\lambda, \pi(g^{-1})v\rangle$。

对于 $\mathrm{GL}_n$，**Gelfand–Kazhdan 定理**给出了一个惊人简洁的显式模型：

$$\tilde\pi(g) \cong \pi\bigl(g^{-T}\bigr) \qquad (g^{-T} = (g^{-1})^T\text{ 为逆转置}).$$

因此，在每个未分歧素数 $p$ 处，$\tilde\pi_p$ 的 Satake 参数恰好是 $\pi_p$ 的 Satake 参数**全部取倒数**：$\{\alpha_{p,1}^{-1}, \dots, \alpha_{p,n}^{-1}\}$！又因为 $\pi$ 是幺正的，其对偶表示还同构于复共轭表示 $\tilde\pi \cong \bar\pi$（因此在未分歧处 $L_p(s,\tilde\pi_p) = \overline{L_p(\bar s, \pi_p)}$，意味着 $\Lambda(s,\tilde\pi) = \overline{\Lambda(\bar s,\pi)}$！）。

检验低维特例：
- $n=1$：$\tilde\chi(x) = \chi(x^{-1}) = \chi^{-1}(x) = \bar\chi(x)$，回到 Dirichlet 特征的复共轭！
- $n=2$：对 $g\in\mathrm{GL}_2$，$g^{-T}$ 与 $(\det g)^{-1} g$ 共轭（因为对 $2\times 2$ 矩阵，$\begin{pmatrix}0&1\\-1&0\end{pmatrix}g^{-T}\begin{pmatrix}0&-1\\1&0\end{pmatrix} = (\det g)^{-1}g$），故 $\tilde\pi \cong \pi\otimes(\omega^{-1}\circ\det)$！特别地，当中心特征 $\omega = 1$（例如 $\Gamma_0(N)$ 上的模形式）时，$\pi_f$ 是**自对偶的**：$\tilde\pi_f \cong \pi_f$！

### 7.3 Godement–Jacquet 定理（Tate 论文的 $\mathrm{GL}_n$ 升华）

1972 年，Godement 与 Jacquet 把 Tate 论文（[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)）一字不差地推广到了任意 $\mathrm{GL}_n$：把标量变量 $x\in\mathbb{A}_{\mathbb{Q}}^\times$ 换成矩阵 $g\in\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$，把 Schwartz 函数 $f\in\mathcal{S}(\mathbb{A}_{\mathbb{Q}})$ 换成矩阵空间上的 Schwartz–Bruhat 函数 $\Phi\in\mathcal{S}(M_n(\mathbb{A}_{\mathbb{Q}}))$，把特征 $\chi(x)$ 换成 $\pi$ 的**矩阵系数** $\phi(g) = \langle\pi(g)v, \tilde v\rangle$，构造全局矩阵 zeta 积分：

$$Z(\Phi, \phi, s) := \int_{\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})} \Phi(g)\,\phi(g)\,\lvert\det g\rvert_{\mathbb{A}}^{s + \frac{n-1}{2}}\,\mathrm{d}^\times g.$$

（验证 $n=1$：$\frac{n-1}{2}=0$，$\phi=\chi$，**完全退化为 Tate 论文的 zeta 积分！**）用矩阵空间 $M_n(\mathbb{A}_{\mathbb{Q}})$ 上的阿代尔 Poisson 求和，便得到核心定理：

**定理（Godement–Jacquet, 1972）**：设 $\pi$ 是 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上的幺正尖点自守表示。
1. **解析延拓**：$\Lambda(s,\pi)$ 亚纯延拓到整个复平面 $\mathbb{C}$。而且：
   - 若 $n\ge 2$，或者 $n=1$ 且 $\pi$ **不是** $\lvert\cdot\rvert_{\mathbb{A}}^{it}$（$t\in\mathbb{R}$）的形式，则 **$\Lambda(s,\pi)$ 是全平面整函数**（无任何极点，且在竖直带域内有界）！
   - 若 $n=1$ 且 $\pi = \lvert\cdot\rvert_{\mathbb{A}}^{it}$，则 $\Lambda(s,\pi) = \Lambda(s+it)$，仅在 $s = -it$ 与 $s = 1-it$ 处有单极点。
2. **函数方程**：对一切 $s\in\mathbb{C}$，满足

$$\boxed{\;\Lambda(s, \pi) = \varepsilon(s, \pi)\,\Lambda(1 - s, \tilde\pi),\;}$$

其中 $\varepsilon$-因子具有形式

$$\varepsilon(s, \pi) = \varepsilon\!\left(\tfrac{1}{2}, \pi\right)\,N(\pi)^{1/2 - s}.$$

这里 $N(\pi)\in\mathbb{Z}_{\ge 1}$ 是 $\pi$ 的算术导子，$\varepsilon(\frac{1}{2},\pi)\in\mathbb{C}$ 是模长为 $1$ 的根数（root number），因此 $\varepsilon(s,\pi)$ 在整个 $\mathbb{C}$ 上**无零点、无极点**！

> **为什么需要尖点条件？** 在 Godement–Jacquet 的证明中，折叠后的积分能对一切 $s\in\mathbb{C}$ 收敛，并且没有边界极点项（当 $n\ge 2$ 时），全靠 $\pi$ 是尖点表示（矩阵系数快速消失于抛物方向）！这就像[第 7 章](./07-modular-forms-and-modularity.md)里尖点形式 $f(iy)=O(e^{-2\pi y})$ 保证了 Mellin 变换全平面收敛。

---

## 8. 小结

- **光滑阶梯**：$n=1$ 是幺正 Hecke 特征；$n=2$ 通过 $\varphi_f(\gamma g_\infty k) = (\det g_\infty)^{k/2}(ci+d)^{-k}f(g_\infty\cdot i)$ 把尖点模形式提升为 $L^2_{\mathrm{cusp}}(\mathrm{GL}_2(\mathbb{Q})\backslash\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}}),\omega)$ 中的不可约表示；一般 $n$ 同理定义在 $\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上。
- **尖点条件与离散谱**：$\int_{N(\mathbb{Q})\backslash N(\mathbb{A}_{\mathbb{Q}})}\varphi(ng)\,\mathrm{d}n = 0$ 是 $a_0=0$ 的高维推广，剔除连续谱，使 $L^2_{\mathrm{cusp}}$ 纯离散、无重数分解为不可约尖点自守表示。
- **幺正归一化**：乘以 $\lvert\det g\rvert_{\mathbb{A}}^t$ 让中心特征模长为 $1$；对权 $k_{\mathrm{mod}}$ 模形式这相当于 $a_p\mapsto a_p p^{-(k_{\mathrm{mod}}-1)/2}$，把对称中心统一搬到 $\mathrm{Re}(s)=\frac{1}{2}$。
- **Flath 分解与 Godement–Jacquet**：$\pi\cong\bigotimes'_v\pi_v$ 把欧拉乘积与局部表示一一对应；$L_p(s,\pi_p)=\prod_{i=1}^n(1-\alpha_{p,i}p^{-s})^{-1}$；Godement–Jacquet 定理证明 $\Lambda(s,\pi)$ 整延拓（除 $n=1$ 平凡平移外）并满足 $\Lambda(s,\pi)=\varepsilon(s,\pi)\Lambda(1-s,\tilde\pi)$。

至此，**大黎曼猜想（GRH）所需要的全部机器已就绪！** 下一章我们将它与代数几何的动机 $L$-函数合龙，完整陈述 *Post-Millennium Problem 1*。

---

## 自检问题

**1.** 证明对于 $g_\infty = \begin{pmatrix}a&b\\c&d\end{pmatrix}\in\mathrm{GL}_2^+(\mathbb{R})$，函数 $\tilde f_\infty(g_\infty) = (\det g_\infty)^{k/2}(ci+d)^{-k} f(g_\infty\cdot i)$ 在左乘 $\gamma\in\Gamma_0(N)$ 下不变，并在右乘旋转矩阵 $r_\theta = \begin{pmatrix}\cos\theta&\sin\theta\\-\sin\theta&\cos\theta\end{pmatrix}\in\mathrm{SO}(2)$ 时获得相位 $e^{ik\theta}$。

<details markdown="1"><summary>点击显示答案</summary>

利用自守因子上循环恒等式 $j(g_1 g_2, \tau) = j(g_1, g_2\cdot\tau)j(g_2,\tau)$ 和行列式积性：

1. **左乘 $\gamma\in\Gamma_0(N)$**（$\det\gamma = 1$）：

$$\tilde f_\infty(\gamma g_\infty) = (\det g_\infty)^{k/2}\,j(\gamma, g_\infty\cdot i)^{-k} j(g_\infty, i)^{-k}\,f(\gamma\cdot(g_\infty\cdot i)).$$

由 $f\in S_k(\Gamma_0(N))$，有 $f(\gamma\cdot\tau) = j(\gamma,\tau)^k f(\tau)$，代入 $\tau = g_\infty\cdot i$ 恰好与 $j(\gamma, g_\infty\cdot i)^{-k}$ 抵消，故 $\tilde f_\infty(\gamma g_\infty) = \tilde f_\infty(g_\infty)$。

2. **右乘 $r_\theta\in\mathrm{SO}(2)$**（$\det r_\theta = 1$，且 $r_\theta\cdot i = \frac{i\cos\theta+\sin\theta}{-i\sin\theta+\cos\theta} = \frac{i(\cos\theta-i\sin\theta)}{\cos\theta-i\sin\theta} = i$）：

$$j(g_\infty r_\theta, i) = j(g_\infty, r_\theta\cdot i)\,j(r_\theta, i) = j(g_\infty, i)\cdot(\cos\theta - i\sin\theta) = j(g_\infty, i)\,e^{-i\theta}.$$

取 $-k$ 次方得 $j(g_\infty, i)^{-k} e^{ik\theta}$，故 $\tilde f_\infty(g_\infty r_\theta) = e^{ik\theta}\tilde f_\infty(g_\infty)$。

</details>

**2.** 对 $\mathrm{GL}_2$ 的权 $k_{\mathrm{mod}}$ 归一化新形式 $f$（平凡 nebentypus），检验未分歧素数 $p$ 处的局部因子 $L_p(s,\pi_f) = (1-\alpha_p p^{-s})^{-1}(1-\beta_p p^{-s})^{-1}$ 确实等于 $L_p(s + \frac{k_{\mathrm{mod}}-1}{2}, f)$，并验算 $\pi_f$ 满足自对偶条件。

<details markdown="1"><summary>点击显示答案</summary>

已知 Satake 参数满足 $\alpha_p + \beta_p = a_p p^{-(k_{\mathrm{mod}}-1)/2}$ 且 $\alpha_p\beta_p = 1$。展开分母：

$$(1 - \alpha_p p^{-s})(1 - \beta_p p^{-s}) = 1 - (\alpha_p+\beta_p)p^{-s} + \alpha_p\beta_p p^{-2s} = 1 - a_p p^{-\left(s+\frac{k_{\mathrm{mod}}-1}{2}\right)} + p^{k_{\mathrm{mod}}-1-2\left(s+\frac{k_{\mathrm{mod}}-1}{2}\right)}.$$

这恰好是 $L_p\!\bigl(s + \frac{k_{\mathrm{mod}}-1}{2}, f\bigr)$ 的分母！

检验自对偶：对偶表示 $\tilde\pi_{f,p}$ 的 Satake 参数是 $\{\alpha_p^{-1}, \beta_p^{-1}\}$。因为 $\alpha_p\beta_p = 1$，恰好有 $\alpha_p^{-1} = \beta_p$ 和 $\beta_p^{-1} = \alpha_p$！两个无序对完全相同，故在所有未分歧素数 $p$ 处 $\tilde\pi_{f,p}\cong\pi_{f,p}$，由强重数一定理即得全局自对偶 $\tilde\pi_f\cong\pi_f$。

</details>

**3.** 对于 $\mathrm{GL}_3(\mathbb{A}_{\mathbb{Q}})$，列出全部标准真抛物子群 $P=MN$ 的 Levi 因子 $M$ 和幂幺根 $N$ 的形状，并写出尖点条件的具体积分公式。

<details markdown="1"><summary>点击显示答案</summary>

$3$ 的非平凡有序分拆（$r\ge 2$）共有三个：$3 = 2+1$，$3 = 1+2$，$3 = 1+1+1$。对应的三个标准真抛物子群为：

1. **$(2,1)$ 型**：$M \cong \mathrm{GL}_2\times\mathrm{GL}_1$，$N_{2,1} = \left\{\begin{pmatrix}1 & 0 & x\\ 0 & 1 & y\\ 0 & 0 & 1\end{pmatrix}\right\}$；
2. **$(1,2)$ 型**：$M \cong \mathrm{GL}_1\times\mathrm{GL}_2$，$N_{1,2} = \left\{\begin{pmatrix}1 & x & y\\ 0 & 1 & 0\\ 0 & 0 & 1\end{pmatrix}\right\}$；
3. **$(1,1,1)$ 型（Borel）**：$M \cong \mathrm{GL}_1^3$，$N_{1,1,1} = \left\{\begin{pmatrix}1 & x & z\\ 0 & 1 & y\\ 0 & 0 & 1\end{pmatrix}\right\}$。

（注意：$N_{2,1}$ 和 $N_{1,2}$ 都是 $N_{1,1,1}$ 的正规子群，因此由 Fubini 定理，实际上只需检查两个极大真抛物子群 $N_{2,1}$ 和 $N_{1,2}$ 上的积分为零即可自动推出 $N_{1,1,1}$ 上积分为零！）尖点条件即：

$$\int_{(\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}})^2} \varphi\!\left(\begin{pmatrix}1&0&x\\0&1&y\\0&0&1\end{pmatrix}g\right)\mathrm{d}x\,\mathrm{d}y = 0, \qquad \int_{(\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}})^2} \varphi\!\left(\begin{pmatrix}1&x&y\\0&1&0\\0&0&1\end{pmatrix}g\right)\mathrm{d}x\,\mathrm{d}y = 0$$

对几乎所有 $g\in\mathrm{GL}_3(\mathbb{A}_{\mathbb{Q}})$ 成立。

</details>

**4.** 设 $\pi$ 是 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示。利用 Godement–Jacquet 函数方程 $\Lambda(s,\pi) = \varepsilon(s,\pi)\Lambda(1-s,\tilde\pi)$ 和幺正性 $\tilde\pi\cong\bar\pi$，证明：$\Lambda(s,\pi)$ 的零点关于临界线 $\mathrm{Re}(s)=\frac{1}{2}$ **对称分布**（即 $\rho$ 是零点当且仅当 $1-\bar\rho$ 是零点，重数相同）。

<details markdown="1"><summary>点击显示答案</summary>

设 $\rho\in\mathbb{C}$ 是 $\Lambda(s,\pi)$ 的 $m$ 阶零点。因为 $\varepsilon(s,\pi) = \varepsilon(\frac{1}{2},\pi)N(\pi)^{1/2-s}$ 在全平面无零点无极点，函数方程立刻说明 $1-\rho$ 是 $\Lambda(s,\tilde\pi)$ 的 $m$ 阶零点。

又因为 $\pi$ 是幺正表示，$\tilde\pi\cong\bar\pi$，从而对一切 $s\in\mathbb{C}$ 有

$$\Lambda(s, \tilde\pi) = \overline{\Lambda(\bar s, \pi)}.$$

（对欧拉乘积在 $\mathrm{Re}(s)\gt 1$ 内检查：$\overline{\prod(1-\alpha_{p,i}p^{-\bar s})^{-1}} = \prod(1-\bar\alpha_{p,i}p^{-s})^{-1} = \prod L_p(s,\bar\pi_p)$，再由解析延拓推广到全平面；无穷远 $\Gamma$ 因子满足 $\overline{\Gamma(\bar s)}=\Gamma(s)$。）

因此，

$$\Lambda(1 - \rho, \tilde\pi) = 0 \iff \overline{\Lambda(1 - \bar\rho, \pi)} = 0 \iff \Lambda(1 - \bar\rho, \pi) = 0,$$

且零点重数均为 $m$。而 $\rho = \sigma + it$ 与 $1-\bar\rho = (1-\sigma) + it$ 恰好是关于竖线 $\mathrm{Re}(s) = \frac{1}{2}$ 的镜面对称点！

</details>

**5.** 当 $\pi = \tilde\pi$ 是自对偶幺正尖点自守表示且中心点根数 $\varepsilon(\frac{1}{2},\pi) = -1$ 时，证明 $\Lambda(\frac{1}{2},\pi) = 0$（且零点重数必为奇数）。这与椭圆曲线 BSD 猜想有什么直接联系？

<details markdown="1"><summary>点击显示答案</summary>

在函数方程 $\Lambda(s,\pi) = \varepsilon(\frac{1}{2},\pi) N(\pi)^{1/2-s} \Lambda(1-s,\pi)$ 中直接代入 $s = \frac{1}{2}$：

$$\Lambda\!\left(\tfrac{1}{2}, \pi\right) = (-1)\cdot N(\pi)^0 \cdot \Lambda\!\left(\tfrac{1}{2}, \pi\right) = -\Lambda\!\left(\tfrac{1}{2}, \pi\right) \implies \Lambda\!\left(\tfrac{1}{2}, \pi\right) = 0.$$

进一步，将 $\Lambda(s,\pi) = c(s-\frac{1}{2})^r + \cdots$（$c\neq 0$）代入两侧并令 $s-\frac{1}{2} = u$：左侧首项为 $c u^r$，右侧首项为 $(-1)\cdot 1\cdot c(-u)^r = (-1)^{r+1} c u^r$。比较系数得 $(-1)^{r+1} = 1$，故零点阶数 $r = \operatorname{ord}_{s=1/2}\Lambda(s,\pi)$ 必为**奇数**！

对于椭圆曲线 $E/\mathbb{Q}$ 对应的自对偶 $\pi_f$，中心点 $s=\frac{1}{2}$ 正对应 $L(E,s)$ 的 $s=1$（因为 $L(E,s)=L(s-1/2,\pi_f)$），且 $\varepsilon(\frac{1}{2},\pi_f)=w_E$。因此当根数 $w_E = -1$ 时，$L(E,s)$ 在 $s=1$ 处必有奇数阶零点；按 BSD 猜想，这意味着椭圆曲线 $E(\mathbb{Q})$ 的 Mordell–Weil 秩必为奇数（特别地至少为 $1$，有无穷多个有理点）！

</details>

---

## 参考

- **J. W. Cogdell**, *L-functions and Functoriality*（IAS/Park City Lectures, *Automorphic Forms and Applications*, AMS 2007）, Lecture 1–2（尖点自守表示、Flath 分解、Satake 参数与 Godement–Jacquet 定理的权威导览）。
- **S. S. Gelbart**, *Automorphic Forms on Adele Groups* (Princeton Annals of Math. Studies 83, 1975), Ch. 1–6（模形式提升为 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 表示、尖点条件、强逼近与 Jacquet–Langlands）。
- **D. Bump**, *Automorphic Forms and Representations* (Cambridge Univ. Press, 1997), Ch. 3（阿代尔自守表示、Flath 定理、重数一与 Satake 同构）。
- **R. Godement & H. Jacquet**, *Zeta Functions of Simple Algebras* (Springer LNM 260, 1972)（Godement–Jacquet 定理原始文献）。
