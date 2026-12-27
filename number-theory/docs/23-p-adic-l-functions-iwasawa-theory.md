# $p$-进 $L$-函数与岩泽理论（Iwasawa Main Conjecture）

> **路线图位置**：数论与自守形式 · 第六篇（算术几何、特殊值与现代大猜想）· 第 23 章
> **前置知识**：[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统](./05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[第 11 章 Bloch–Kato 猜想与 Tamagawa 数猜想](./11-bloch-kato-tamagawa-number-conjecture.md)、[第 18 章 局部与全局类域论及 Chebotarev 密度定理](./18-class-field-theory-chebotarev.md)、[第 22 章 椭圆曲线算术进阶](./22-elliptic-curves-arithmetic-advanced.md)。
> **学习目标**：从 Bernoulli 数与 Kummer 同余（含显式数值验算）出发构造 **Kubota–Leopoldt $p$-进 $L$-函数**与 $p$-进测度视角；掌握岩泽代数 $\Lambda = \mathbb{Z}_p[[T]]$、Weierstrass 预备定理、$\Lambda$-模伪同构分类与**岩泽类数公式** $e_n = \mu p^n + \lambda n + \nu$；完整陈述 **Iwasawa 主猜想**（对比 Mazur–Wiles 与 Rubin Euler 系统证法），并用 **$p = 691 \mid B_{12}$** 验证 Herbrand–Ribet 定理；最后登顶**椭圆曲线岩泽理论**，看清它如何通过 Mazur 控制定理直接收割 $p$-部分 BSD 与 Bloch–Kato 猜想！

---

## 1. 一句话总结

**岩泽理论是 20 世纪下半叶最神奇的“算术–解析双生桥”：它把单个素数域 $\mathbb{Q}(\zeta_p)$ 或单条椭圆曲线 $E/\mathbb{Q}$ 放进一座无穷高的分圆 $\mathbb{Z}_p$-高塔里，将纯代数的“类群/Selmer 群增长速率”与纯解析的“$p$-进 $L$-函数插值幂级数”打包进同一个岩泽代数 $\Lambda = \mathbb{Z}_p[[T]]$ 中，并断言两者的特征理想严格相等——这就是通往 BSD 与 Bloch–Kato 已知全部重大定理的总枢纽！**

---

## 2. Kummer 同余与 Kubota–Leopoldt $p$-进 $L$-函数

### 2.1 Bernoulli 数与 $\zeta$ 函数的负整数特殊值

在[第 2 章](./02-analytic-continuation-functional-equation.md)中，我们知道黎曼 $\zeta$ 函数在负奇数处的特殊值为精确有理数（由生成函数 $\frac{t}{e^t - 1} = \sum_{k=0}^\infty \frac{B_k}{k!} t^k$ 定义 **Bernoulli 数 $B_k$**）：

$$\zeta(1 - k) = -\frac{B_k}{k} \qquad (k \ge 2 \text{ 偶数}).$$

（回忆 $B_2 = \frac{1}{6},\; B_4 = -\frac{1}{30},\; B_6 = \frac{1}{42},\; B_8 = -\frac{1}{30},\; B_{10} = \frac{5}{66},\; B_{12} = -\frac{691}{2730}$；负偶数处 $\zeta(-2m) = 0$ 为平凡零点。）

### 2.2 Kummer 同余与去掉 $p$-处欧拉因子

在复数拓扑里，负整数 $1-k$ 彼此相距遥远，似乎毫无连续性；但一旦换上 **$p$-进绝对值**，奇迹发生了！

**定理（Kummer 同余，1851）**：设 $p$ 为奇素数，偶数 $k, k' \ge 2$ 满足 $k \not\equiv 0 \pmod{p-1}$ 且 $k \equiv k' \pmod{(p-1)p^n}$。定义**去掉 $p$-处欧拉因子后的修正值**：

$$\zeta^*(1 - k) := \big(1 - p^{k-1}\big)\,\zeta(1 - k) = -\big(1 - p^{k-1}\big)\,\frac{B_k}{k}.$$

则两者在 $\mathbb{Z}_p$ 中**高精度同余**：

$$\boxed{\;\big(1 - p^{k-1}\big)\,\frac{B_k}{k} \;\equiv\; \big(1 - p^{k'-1}\big)\,\frac{B_{k'}}{k'} \pmod{p^{n+1}}.\;}$$

**显式数值验算！**
1. **$p = 5,\; k = 2,\; k' = 6$**（$6 - 2 = 4 = 5 - 1$，应 $\bmod\, 5$ 同余）：
   - $\zeta^*(-1) = (1 - 5)\left(-\frac{1}{12}\right) = \frac{1}{3}$；
   - $\zeta^*(-5) = (1 - 5^5)\left(-\frac{1}{252}\right) = (-3124)\left(-\frac{1}{252}\right) = \frac{781}{63}$；
   - 作差：$\zeta^*(-1) - \zeta^*(-5) = \frac{21 - 781}{63} = -\frac{760}{63} = -\frac{5 \cdot 152}{63} \equiv 0 \pmod 5$！（分母 $63$ 与 $5$ 互素！）
2. **$p = 7,\; k = 2,\; k' = 8$**（$8 - 2 = 6 = 7 - 1$，应 $\bmod\, 7$ 同余）：
   - $\zeta^*(-1) = (1 - 7)\left(-\frac{1}{12}\right) = \frac{1}{2}$；
   - $\zeta^*(-7) = (1 - 7^7)\left(\frac{1}{240}\right) = (-823542)\left(\frac{1}{240}\right) = -\frac{137257}{40}$；
   - 作差：$\zeta^*(-1) - \zeta^*(-7) = \frac{20 + 137257}{40} = \frac{137277}{40} = \frac{7 \cdot 19611}{40} \equiv 0 \pmod 7$！（分母 $40$ 与 $7$ 互素！）
3. **为何必须乘上 $(1 - p^{k-1})$？** 考察高阶同余 **$p = 5,\; k = 2,\; k' = 22$**（$22 - 2 = 20 = (5-1)\cdot 5^1$，要求 $\bmod\, 5^2$ 同余！）：
   - 不去欧拉因子：$v_5\!\big(\zeta(-21) - \zeta(-1)\big) = 1$（**在 $\bmod\, 25$ 下失败！**）；
   - 去掉欧拉因子后：$v_5\!\big(\zeta^*(-21) - \zeta^*(-1)\big) = 2$（**精准满足 $\bmod\, 25$ 同余！**）

（而且对 $k$ 落在同一模 $p-1$ 类内，$n$ 越大 $p^{k-1}$ 越靠近 $0$，去掉欧拉因子正是把复欧拉乘积中的 $p$ 处局部因子抹平，为 $p$-进插值铺平道路！）

### 2.3 Kubota–Leopoldt $p$-进 $L$-函数与 $p$-进测度

由于 $\mathbb{Z}_p^\times \cong \mu_{p-1} \times (1 + p\mathbb{Z}_p)$，每个 $x \in \mathbb{Z}_p^\times$ 唯一拆为 $x = \omega(x)\langle x\rangle$，其中 **Teichmüller 特征** $\omega\colon \mathbb{Z}_p^\times \to \mu_{p-1}$ 满足 $\omega(x) \equiv x \pmod p$，而 $\langle x\rangle \in 1 + p\mathbb{Z}_p$。

**定理（Kubota–Leopoldt，1964）**：对任意偶 Dirichlet 特征 $\chi$（例如 $\chi = \omega^{1-i}$，$i$ 为奇数），存在唯一的 **$p$-进亚纯函数** $L_p(s, \chi)\colon \mathbb{Z}_p \to \mathbb{C}_p$（$\chi \ne 1$ 时全解析；$\chi = 1$ 时仅在 $s=1$ 有简单极点），在**所有正整数 $k \ge 1$** 处精确插值复 $L$-函数的特殊值：

$$\boxed{\;L_p(1 - k, \chi) = \big(1 - \chi\omega^{-k}(p)\, p^{k-1}\big)\, L(1 - k, \chi\omega^{-k}).\;}$$

**为什么能这样插值？** 现代最干净的观点是 **Mazur $p$-进测度**：存在 $\mathbb{Z}_p^\times$ 上的有界 $p$-进测度 $\mu_\chi$，使得

$$L_p(1 - k, \chi) = \int_{\mathbb{Z}_p^\times} \langle x \rangle^{k - 1}\,\mathrm{d}\mu_\chi(x).$$

一旦固定拓扑生成元 $\gamma = 1 + p$（故 $\langle x \rangle = \gamma^{a(x)}$），通过 **Mahler / Iwasawa 变量替换** $1 + T = \gamma^{1-s}$，这个 $p$-进 $L$-函数竟然瞬间变成了一个**普通的 $\mathbb{Z}_p$-系数幂级数** $f_\chi(T) \in \mathbb{Z}_p[[T]]$（称为 **Iwasawa 幂级数**）：

$$\boxed{\;L_p(s, \chi) = f_\chi(\gamma^{1-s} - 1), \qquad f_\chi(T) \in \mathbb{Z}_p[[T]]!\;}$$

（只有 $\chi = 1$ 的平凡特征分母多一个极点因子 $T$ 或 $1+T-\gamma$。）

---

## 3. 岩泽代数 $\Lambda = \mathbb{Z}_p[[T]]$ 与分圆 $\mathbb{Z}_p$-塔

### 3.1 分圆 $\mathbb{Z}_p$-扩张与 $\mathbb{Z}_p[[\Gamma]] \cong \mathbb{Z}_p[[T]]$

取奇素数 $p$，考察全部分圆域构成的无穷高塔：

$$\mathbb{Q} \subset K_0 := \mathbb{Q}(\zeta_p) \subset K_1 := \mathbb{Q}(\zeta_{p^2}) \subset \cdots \subset K_n := \mathbb{Q}(\zeta_{p^{n+1}}) \subset \cdots \subset K_\infty := \bigcup_{n=0}^{\infty} \mathbb{Q}(\zeta_{p^{n+1}}).$$

看它的 Galois 群分解（[第 18 章](./18-class-field-theory-chebotarev.md)）：

$$\operatorname{Gal}(K_\infty / \mathbb{Q}) \cong \mathbb{Z}_p^\times \cong \underbrace{\Delta}_{\cong\,(\mathbb{Z}/p\mathbb{Z})^\times} \times \underbrace{\Gamma}_{\cong\,1+p\mathbb{Z}_p\,\cong\,\mathbb{Z}_p}!$$

其中 $\Delta$ 是阶为 $p-1$ 的有限循环群（负责用 Teichmüller 特征 $\omega^i$ 拆分出特征空间！），而 $\Gamma = \operatorname{Gal}(K_\infty / K_0) \cong \mathbb{Z}_p$ 由拓扑生成元 $\gamma$ 生成。

把所有有限层群环 $\mathbb{Z}_p[\Gamma / \Gamma^{p^n}]$ 取投射极限，就得到了**岩泽代数（Iwasawa algebra）**，它由 Serre 的一个优美同构直接认出就是**单变量形式幂级数环**（映射 $\gamma \mapsto 1 + T$）：

$$\boxed{\;\Lambda := \mathbb{Z}_p[[\Gamma]] := \varprojlim_n \mathbb{Z}_p[\Gamma/\Gamma^{p^n}] \;\xrightarrow{\;\sim\;}\; \mathbb{Z}_p[[T]].\;}$$

（验证良定性：$\Gamma^{p^n}$ 对应 $\gamma^{p^n} - 1 = (1+T)^{p^n} - 1 \equiv T^{p^n} \pmod p$，随着 $n\to\infty$ 在 $(p, T)$-进拓扑下收敛到 $0$！）

### 3.2 Weierstrass 预备定理与 $\Lambda$-模结构定理

$\Lambda = \mathbb{Z}_p[[T]]$ 是一个二维正则局部环（几乎和主理想整环 $\mathbb{Z}_p$ 一样温顺！）。它的核心分析工具是 **$p$-进 Weierstrass 预备定理**：每个非零幂级数 $f(T) \in \mathbb{Z}_p[[T]]$ 唯一分解为

$$f(T) = p^\mu \cdot P(T) \cdot u(T),$$

其中 $\mu \ge 0$ 是整数，$u(T) \in \mathbb{Z}_p[[T]]^\times$ 是可逆幂级数，而 **$P(T) = T^\lambda + a_{\lambda-1}T^{\lambda-1} + \cdots + a_0 \in \mathbb{Z}_p[T]$** 是**区分多项式（distinguished polynomial，所有低次系数 $p \mid a_j$）**！这两个非负整数 $(\mu, \lambda)$ 直接掌控了幂级数在 $p$-进单位圆盘 $\lvert T\rvert_p \lt 1$ 内的全部零点信息（$P(T)$ 的次数 $\lambda$ 就是零点个数！）。

**岩泽 $\Lambda$-模分类定理（伪同构！）**：称两个 $\Lambda$-模 $M, N$ **伪同构**（记 $M \sim N$），如果存在 $\Lambda$-模同态 $\phi\colon M \to N$ 其核与余核均为**有限群**。于是任意有限生成**挠** $\Lambda$-模 $M$ 必伪同构于唯一的标准直和：

$$\boxed{\;M \;\sim\; \bigoplus_{i=1}^s \Lambda / (p^{\mu_i}) \;\oplus\; \bigoplus_{j=1}^t \Lambda / (f_j(T)^{e_j}),\;}$$

其中每个 $f_j(T)$ 是不可约区分多项式！据此定义 $M$ 的三大不变量：
- **特征理想**：$\operatorname{char}_\Lambda(M) := \big(\prod_i p^{\mu_i} \cdot \prod_j f_j(T)^{e_j}\big) \subset \Lambda$（主理想！）；
- **$\mu$-不变量**：$\mu(M) := \sum_i \mu_i$；
- **$\lambda$-不变量**：$\lambda(M) := \sum_j e_j \deg f_j$。

### 3.3 岩泽类数公式（1959）的惊人推导

令 $A_n := \operatorname{Cl}(K_n)[p^\infty]$ 为第 $n$ 层分圆域 $K_n = \mathbb{Q}(\zeta_{p^{n+1}})$ 的**理想类群的 $p$-Sylow 部分**，设其阶为 $\lvert A_n \rvert = p^{e_n}$。沿范数映射取逆极限 $X_\infty := \varprojlim_n A_n$！由类域论（[第 18 章](./18-class-field-theory-chebotarev.md)），$X_\infty$ 恰同构于 $K_\infty$ 的最大处处非分歧阿贝尔 pro-$p$ 扩张的 Galois 群 $\operatorname{Gal}(L_\infty / K_\infty)$！

岩泽证明了 $X_\infty$ 是**有限生成挠 $\Lambda$-模**，并且用 $\omega_n := (1+T)^{p^n} - 1$ 近似控住各层 $A_n \cong X_\infty / \nu_n X_\infty$（$\nu_n = \omega_n / \omega_0$）。算一下标准元模 $\omega_n$ 的阶：
- $\Lambda / (p^\mu, \omega_n)$ 的阶为 **$p^{\mu p^n}$**；
- $\Lambda / (f(T), \omega_n)$ 当 $n$ 充分大时的阶增长率为 **$p^{(\deg f)\cdot n + O(1)}$**！

全部加总，立得震惊数学界的 **岩泽类数公式（1959）**：存在仅依赖 $p$ 的非负整数 $\mu, \lambda$ 与整数 $\nu$，使得对一切充分大的 $n$，

$$\boxed{\;e_n = \mu\, p^n + \lambda\, n + \nu!}$$

（随后 **Ferrero–Washington 定理，1979** 证明了对任意阿贝尔数域的分圆 $\mathbb{Z}_p$-扩张，**恒有 $\mu = 0$**！因此类群 $p$-部分的指数实际上只按温和的线性规律 $\lambda n + \nu$ 增长！）

---

## 4. Iwasawa 主猜想（Mazur–Wiles / Rubin）

把 $X_\infty$ 按有限群 $\Delta \cong (\mathbb{Z}/p\mathbb{Z})^\times$ 的幂等元拆成 $p - 1$ 个特征分量：$X_\infty = \bigoplus_{i=0}^{p-2} X_\infty^{(i)}$（$\Delta$ 作用为 Teichmüller 特征 $\omega^i$）。重点关注**奇分量**（$i$ 为奇数，对应虚部分类群 $A_n^-$，恰好匹配 Kubota–Leopoldt 的偶特征 $\chi = \omega^{1-i}$！）。

### 4.1 精确陈述与两大证法对比

**定理（Iwasawa 主猜想；Mazur–Wiles 1984，Rubin 1990）**：对奇素数 $p$ 及任意奇数 $i$（$3 \le i \le p-2$），**纯代数构造**的岩泽模 $X_\infty^{(i)}$ 的特征理想，**严格等于**由**纯解析插值**的 Kubota–Leopoldt $p$-进 $L$-函数所生成的 $\Lambda$-主理想：

$$\boxed{\;\operatorname{char}_\Lambda\!\big(X_\infty^{(i)}\big) = \big(f_{\omega^{1-i}}(T)\big) \subset \mathbb{Z}_p[[T]].\;}$$

（当 $i = 1$ 时由经典分析可知 $X_\infty^{(1)} = 0$，且 $L_p$ 恰在此时对应极点因子。）

| 证明路线 | 年份与作者 | 核心武器 |
| --- | --- | --- |
| **模形式 / Eisenstein 理想** | 1984, Mazur–Wiles | 构造模曲线 $J_1(Np)$ 上与 Eisenstein 级数同余的尖点形式，用 Galois 表示扩张强行制造出 $X_\infty^{(i)}$ 中的非平凡元素（推广 Ribet 证法！） |
| **Euler 系统（分圆单位）** | 1990, Karl Rubin | 直接把**分圆单位**喂进[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)的 Kolyvagin–Rubin **Euler 系统**机器，先得整除 $\operatorname{char}_\Lambda(X_\infty^{(i)}) \mid (f_{\omega^{1-i}}(T))$，再配解析类数公式“总乘积相等”一口气锁定全部相等！ |

### 4.2 显式算例：Herbrand–Ribet 定理与著名素数 $p = 691$！

把 Iwasawa 主猜想投影到**最底层** $K_0 = \mathbb{Q}(\zeta_p)$（即取 $T = \gamma^{1-k}-1$ 或 $k = i$ 处模 $p$），立刻收割著名的 **Herbrand–Ribet 定理（1908 / 1976）**：对于奇数 $3 \le i \le p-2$，

$$\boxed{\;A_0^{(i)} = \operatorname{Cl}\big(\mathbb{Q}(\zeta_p)\big)[p]^{(i)} \ne 0 \iff p \mid B_{p - i} \iff L_p(1 - (p-i), \omega^{1-i}) \equiv 0 \pmod p!\;}$$

**用史上最著名的非正则素数 $p = 691$ 验算！**
查 Bernoulli 数表（第 2.1 节）：

$$B_{12} = -\frac{691}{2730}!$$

素数 $p = 691$ 整除 $B_{12}$ 的分子（注意 $12 \not\equiv 0 \pmod{690}$，因此 $691$ 是**非正则素数**，即 $691 \mid h(\mathbb{Q}(\zeta_{691}))$！）。令 $p - i = 12 \implies i = 691 - 12 = 679$（奇数！）。Herbrand–Ribet 定理预言——**并被 Iwasawa 主猜想定量确认**：在 $\mathbb{Q}(\zeta_{691})$ 的理想类群里，特征为 $\omega^{679}$ 的那一个分量 $A_0^{(679)}$ **精确非零**！

（顺带连接[第 7 章](./07-modular-forms-and-modularity.md)：正是同一个 $691 \mid B_{12}$，引发了 **Ramanujan $\tau$-函数与除数和的同余** $\tau(n) \equiv \sigma_{11}(n) \pmod{691}$——因为权 $12$ Eisenstein 级数 $E_{12}(q) = 1 + \frac{65520}{691}\sum \sigma_{11}(n)q^n$ 的常数项分母里躺着 $691$！同余模形式与类群在 $691$ 处握手言和！）

---

## 5. 椭圆曲线岩泽理论：通往 BSD 与 Bloch–Kato 之路

1972 年 **Barry Mazur** 完成了一次惊天推广：既然分圆域的类群能放进 $\mathbb{Z}_p$-塔里和 Kubota–Leopoldt $p$-进 $L$-函数配对，为什么不把**椭圆曲线 $E/\mathbb{Q}$ 的 Selmer 群**也放进同一座分圆 $\mathbb{Z}_p$-塔 $\mathbb{Q} \subset \mathbb{Q}_1 \subset \cdots \subset \mathbb{Q}_\infty \subset \mathbb{Q}(\mu_{p^\infty})$ 里，去和椭圆曲线的 $p$-进 $L$-函数配对呢？

设 $E/\mathbb{Q}$ 是椭圆曲线，$p$ 是奇素数且为 $E$ 的**好平常约化（good ordinary reduction，即 $p\nmid N$ 且 $p\nmid a_p$）**素数。于是特征多项式 $T^2 - a_p T + p \equiv T(T - a_p) \pmod p$ 在 $\mathbb{Z}_p$ 中有一个唯一的**单位根 $\alpha_p \in \mathbb{Z}_p^\times$**（满足 $\alpha_p \equiv a_p \pmod p$）。

### 5.1 椭圆曲线 $p$-进 $L$-函数与 Selmer 群对偶

1. **解析对象 $\mathcal{L}_p(E, T) \in \Lambda$**：由 Mazur–Swinnerton-Dyer（1974）利用模符号（modular symbols）构造出满足插值公式的 $p$-进 $L$-函数：在 $T = 0$（即中心点 $s = 1$！）处，精确有

$$\boxed{\;\mathcal{L}_p(E, 0) = \left(1 - \frac{1}{\alpha_p}\right)^2 \frac{L(E, 1)}{\Omega_E}!\;}$$

（对比[第 10 章](./10-elliptic-curves-bsd-conjecture.md)的 BSD 首项公式：右边出现的正是代数化的 $L$-值 $\frac{L(E,1)}{\Omega_E}$！）

2. **代数对象 $X(E/\mathbb{Q}_\infty)$**：对每一层 $\mathbb{Q}_n$ 定义 $p$-主 Selmer 群 $\operatorname{Sel}_{p^\infty}(E/\mathbb{Q}_n)$（回忆正合列 $0 \to E(\mathbb{Q}_n)\otimes \mathbb{Q}_p/\mathbb{Z}_p \to \operatorname{Sel}_{p^\infty}(E/\mathbb{Q}_n) \to \text{Ш}(E/\mathbb{Q}_n)[p^\infty] \to 0$，见[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)与[第 10 章](./10-elliptic-curves-bsd-conjecture.md)）。取直极限后做 Pontryagin 对偶 $X(E/\mathbb{Q}_\infty) := \operatorname{Hom}(\varinjlim_n \operatorname{Sel}_{p^\infty}(E/\mathbb{Q}_n), \mathbb{Q}_p/\mathbb{Z}_p)$，它是一个有限生成 $\Lambda$-模！

### 5.2 椭圆曲线 Iwasawa 主猜想（Kato + Skinner–Urban）

**Mazur 主猜想（现已在极大一般性下被证明！）**：$X(E/\mathbb{Q}_\infty)$ 是 $\Lambda$-挠模（**Kazuya Kato，2004** 用 Kato Euler 系统严格证出！），且其特征理想等于 $p$-进 $L$-函数：

$$\boxed{\;\operatorname{char}_\Lambda\!\big(X(E/\mathbb{Q}_\infty)\big) = \big(\mathcal{L}_p(E, T)\big) \subset \mathbb{Z}_p[[T]].\;}$$

- **一侧整除 $\operatorname{char}_\Lambda(X) \mid (\mathcal{L}_p)$**：由 **Kato（2004）** 构造的 $\mathrm{GL}_2$ **Kato Euler 系统**证明（极大推广了 Rubin 的分圆单位！）；
- **另一侧整除 $(\mathcal{L}_p) \mid \operatorname{char}_\Lambda(X)$**：由 **Skinner–Urban（2014）** 借助 $\mathrm{GU}(2,2)$ 上的 Eisenstein 同余与自守形式证明（在温和剩余不可约条件下完成全等式！）。

### 5.3 Mazur 控制定理：在 $T = 0$ 处一举收割 $p$-部分 BSD 与 Bloch–Kato！

主猜想锁死了整座高塔上的等式 $\operatorname{char}_\Lambda(X) = (\mathcal{L}_p(E,T))$。怎么把它降回底层的单条椭圆曲线 $E/\mathbb{Q}$ 呢？**Mazur 控制定理（1972）** 证明了自然限制映射

$$\operatorname{Sel}_{p^\infty}(E/\mathbb{Q}) \longrightarrow \operatorname{Sel}_{p^\infty}(E/\mathbb{Q}_\infty)^\Gamma \quad \big(\text{对偶为 } X(E/\mathbb{Q}_\infty)/T X(E/\mathbb{Q}_\infty)\big)$$

的核与余核全都是**有限群**！

立刻代值 **$T = 0$**（取常数项！）：
1. **如果 $L(E, 1) \ne 0$**：则 $\mathcal{L}_p(E, 0) \ne 0$，即 $T \nmid \mathcal{L}_p(E, T)$！由主猜想知 $X/TX$ **必为有限群**！结合控制定理，**$\operatorname{Sel}_{p^\infty}(E/\mathbb{Q})$ 有限**——这同时证明了：
   - **$E(\mathbb{Q})$ 的秩 $r = 0$**；
   - **$\text{Ш}(E/\mathbb{Q})[p^\infty]$ 有限**；
   - 而且算出 $X/TX$ 的 $p$-进大小恰等于 $\mathcal{L}_p(E,0)$ 的 $p$-进估值，直接验证了 **BSD 首项系数公式的 $p$-部分**（以及[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md) **Bloch–Kato / Tamagawa 数猜想**的 $p$-部分）！
2. **如果 $L(E, 1) = 0$**：则 $\mathcal{L}_p(E, 0) = 0$，即 $T \mid \mathcal{L}_p(E, T)$！甚至只要 $T$ 的阶数 $\operatorname{ord}_{T=0}\mathcal{L}_p(E,T)$ 被算出，就能给出 Selmer 群的**$p$-进上界乃至精确值**——例如 **Gross–Zagier + Kolyvagin**（解析秩 $1$）和 **Skinner–Urban**（大量 $p$-部分 BSD 全成立！）都是这样诞生的！

---

## 小结

- **Kummer 同余与 $p$-进 $L$-函数**：去掉 $p$ 处欧拉因子 $(1-p^{k-1})$ 后，负整数特殊值满足高精度 $p$-进同余，通过 Mazur 测度插值成 Kubota–Leopoldt $p$-进 $L$-函数，经 $\gamma^{1-s} = 1+T$ 变身为岩泽幂级数 $f_\chi(T) \in \mathbb{Z}_p[[T]]$。
- **岩泽代数与类数公式**：$\mathbb{Z}_p[[\Gamma]] \cong \mathbb{Z}_p[[T]]$ 上 Weierstrass 预备定理将挠模伪同构分类为 $(\mu, \lambda)$ 与特征理想，直接导出 $e_n = \mu p^n + \lambda n + \nu$（Ferrero–Washington 证出 $\mu=0$）。
- **Iwasawa 主猜想**：Mazur–Wiles（Eisenstein 理想）与 Rubin（分圆单位 Euler 系统）双路证出 $\operatorname{char}_\Lambda(X_\infty^{(i)}) = (f_{\omega^{1-i}}(T))$，蕴含 Herbrand–Ribet 定理（以 $691 \mid B_{12}$ 为经典例证）。
- **椭圆曲线岩泽理论**：Kato 与 Skinner–Urban 证明了 $\operatorname{char}_\Lambda(X(E/\mathbb{Q}_\infty)) = (\mathcal{L}_p(E,T))$；配合 Mazur 控制定理在 $T=0$ 处收割 $p$-部分 BSD 与 Bloch–Kato 猜想。

---

## 自检问题

1. **请亲自验算 Kummer 同余在 $p = 5$、偶数 $k = 4$ 与 $k' = 8$ 上为何*失效*（提醒：$k \equiv 0 \pmod{p-1}$），并再验证 $p = 11,\; k = 2$ 与 $k' = 12$（$k' - k = 10 = p-1$）确实满足 $\bmod\, 11$ 同余！（已知 $B_2 = \frac{1}{6},\; B_4 = -\frac{1}{30},\; B_8 = -\frac{1}{30},\; B_{12} = -\frac{691}{2730}$。）**

<details markdown="1">
<summary>点击显示答案</summary>

**(1) $p = 5,\; k = 4,\; k' = 8$（失效案例）**：因为 $4 \equiv 0 \pmod{5-1}$，由 von Staudt–Clausen 定理，$5$ 整除 $B_4 = -\frac{1}{30}$ 和 $B_8 = -\frac{1}{30}$ 的**分母**！算一下修正值：
- $\zeta^*(-3) = (1 - 5^3)\left(-\frac{-1/30}{4}\right) = (-124)\left(\frac{1}{120}\right) = -\frac{31}{30}$（分母含 $5$，$v_5 = -1$！）；
- $\zeta^*(-7) = (1 - 5^7)\left(-\frac{-1/30}{8}\right) = (-78124)\left(\frac{1}{240}\right) = -\frac{19531}{60}$（分母同样含 $5$，$v_5 = -1$！）。

它们甚至**根本不在 $\mathbb{Z}_5$ 里**（正是 $p$-进极点 $s = 1$ 的影子）！

**(2) $p = 11,\; k = 2,\; k' = 12$（成功案例）**：因为 $2 \not\equiv 0 \pmod{10}$ 且 $12 - 2 = 10 = 11 - 1$，应满足 $\zeta^*(-1) \equiv \zeta^*(-11) \pmod{11}$！分别计算模 $11$（注意 $11^1 \equiv 11^{11} \equiv 0 \pmod{11}$！）：
- $-\frac{B_2}{2} = -\frac{1}{12} \equiv -\frac{1}{1} = -1 \pmod{11}$；
- $-\frac{B_{12}}{12} = \frac{691}{32760}$。逐一模 $11$：
  - $691 = 62\cdot 11 + 9 \equiv 9 \pmod{11}$；
  - $32760 = 12\cdot 2730$，因 $12 \equiv 1$ 且 $2730 = 248\cdot 11 + 2 \equiv 2 \pmod{11}$，故 $32760 \equiv 2 \pmod{11}$；
  - 分数 $\frac{9}{2} \equiv 9\cdot 6 = 54 \equiv 10 \equiv -1 \pmod{11}$！

两值在 $\mathbb{Z}_{11}$ 里精准同余：$-1 \equiv -1 \pmod{11}$！

</details>

2. **说明为什么 $p = 691$ 既让 $A_0^{(679)} = \operatorname{Cl}(\mathbb{Q}(\zeta_{691}))[691]^{(679)} \ne 0$，又让 $L_p(1 - 12, \omega^{1-679}) \equiv 0 \pmod{691}$！**

<details markdown="1">
<summary>点击显示答案</summary>

取 $p = 691$ 与奇数 $i = 679$（满足 $3 \le i \le 689$）。算特征指标：$p - i = 691 - 679 = 12$！注意到 $\omega^{1-i} = \omega^{1 - (691-12)} = \omega^{12 - 690} = \omega^{12}$（因为 $\omega$ 的阶恰为 $p - 1 = 690$！）。

现在代入 Kubota–Leopoldt 插值公式（取 $k = 12$，故 $\omega^{1-i}\omega^{-k} = \omega^{12}\omega^{-12} = 1$ 平凡特征！）：

$$L_{691}(1 - 12,\; \omega^{12}) = \big(1 - 691^{11}\big)\,\zeta(-11) = -\big(1 - 691^{11}\big)\,\frac{B_{12}}{12} = \big(1 - 691^{11}\big)\,\frac{691}{32760}!$$

因为 $691 \nmid 32760$（验证 $32760 = 2^3\cdot 3^2\cdot 5\cdot 7\cdot 13$，全是小素数！），右边在 $\mathbb{Z}_{691}$ 中的 $691$-进估值**精确为 $+1$**，即 $L_{691}(-11, \omega^{12}) \equiv 0 \pmod{691}$！再结合 Herbrand–Ribet 定理（及 Iwasawa 主猜想在 $T$ 处代值），$p$-进 $L$-函数被 $691$ 整除与理想类群特征分量 $A_0^{(679)}$ 非零**精确等价**！

</details>

3. **用 $\Lambda$-模结构定理说明：为什么只要一个 $\Lambda$-挠模 $M$ 满足 $\mu(M) = 0$，它对应的有限层阶指数 $e_n$ 就只按线性规律 $e_n = \lambda n + \nu$ 增长，而不会指数爆炸成 $\mu p^n$？**

<details markdown="1">
<summary>点击显示答案</summary>

按结构定理，$M \sim \bigoplus_i \Lambda/(p^{\mu_i}) \oplus \bigoplus_j \Lambda/(f_j(T)^{e_j})$，其中每个 $f_j$ 为区分多项式。在有限层 $K_n$ 处取商 $M / \omega_n M$（$\omega_n = (1+T)^{p^n} - 1$）：
- 对第一类直和项 $\Lambda / (p^{\mu_i}, \omega_n)$：因 $\omega_n \equiv T^{p^n} \pmod p$ 是次数 $p^n$ 的首一区分多项式，商模作为 $\mathbb{Z}/p^{\mu_i}\mathbb{Z}$-模自由，秩为 $p^n$！故阶精确等于 $(p^{\mu_i})^{p^n} = p^{\mu_i p^n}$，贡献 **$\mu_i p^n$**（关于 $n$ 指数爆炸！）。
- 对第二类直和项 $\Lambda / (P(T), \omega_n)$（设 $P(T) = f_j^{e_j}$ 为区分多项式，次数 $d = e_j\deg f_j$）：因为 $P$ 与 $\omega_n$ 在 $\mathbb{Z}_p[T]$ 里可算结式，用 $\omega_n = p\cdot\omega_{n-1} + \text{高次}$，每升一层 $n \to n+1$，除 $\Phi_{p^n}(1+T) = \omega_n/\omega_{n-1}$ 产生的 $p$-因子贡献恰等于 $p^{\deg P} = p^d$！故阶精确按 $p^{d\cdot n + O(1)}$ 增长，贡献 **$d\cdot n + O(1)$**！

因此，一旦 $\mu(M) = \sum \mu_i = 0$，第一类直和项彻底消失，总指数 $e_n$ 必定只按线性规律 $\lambda n + \nu$（$\lambda = \sum e_j\deg f_j$）增长！

</details>

4. **检查 Mazur–Swinnerton-Dyer 的插值公式 $\mathcal{L}_p(E, 0) = \left(1 - \frac{1}{\alpha_p}\right)^2 \frac{L(E,1)}{\Omega_E}$：为什么好平常约化（$p\nmid a_p$）保证 $\alpha_p \in \mathbb{Z}_p^\times$ 且插值修正因子 $\left(1 - \frac{1}{\alpha_p}\right)^2$ **绝对不为 $0$**？**

<details markdown="1">
<summary>点击显示答案</summary>

1. **$\alpha_p \in \mathbb{Z}_p^\times$ 的存在唯一性**：考虑特征多项式 $f(T) = T^2 - a_p T + p \in \mathbb{Z}_p[T]$。因为 $p\nmid a_p$，模 $p$ 化为 $f(T) \equiv T(T - a_p) \pmod p$，有近似根 $T_0 = a_p \not\equiv 0 \pmod p$，且 $f'(a_p) = 2a_p - a_p = a_p \not\equiv 0 \pmod p$！由 **Hensel 引理**（[第 17 章](./17-dedekind-domains-ramification-local-fields.md)），存在唯一根 $\alpha_p \in \mathbb{Z}_p^\times$ 满足 $\alpha_p \equiv a_p \pmod p$！（另一个根 $\beta_p = p/\alpha_p$ 满足 $v_p(\beta_p) = 1$。）
2. **因子 $(1 - 1/\alpha_p)^2 \ne 0$**：由 **Hasse 界**（[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)），$\alpha_p$ 作为复数满足绝对值 $\lvert\alpha_p\rvert = \sqrt{p} \gt 1$（因为 $p \ge 2$）！因此 $\frac{1}{\alpha_p}$ 的复模长为 $\frac{1}{\sqrt{p}} \lt 1$，绝不可能等于 $1$！故 $1 - \frac{1}{\alpha_p} \ne 0$！（注：它甚至在 $\mathbb{Z}_p$ 中也不等于 $0$；仅当 $\alpha_p \equiv 1 \pmod p$ 即 $a_p \equiv 1 \pmod p$ 时称为**反常素数 / anomalous prime**，此时它可被 $p$ 整除，会额外贡献一个 $p$-因子进 Selmer 群 $\Phi_p$，与 BSD 的 $p$-部分精准吻合！）

</details>

5. **结合岩泽理论主猜想与 Mazur 控制定理，解释“若已知 $E/\mathbb{Q}$ 满足 $L(E,1) \ne 0$ 且好平常约化主猜想成立，为什么能立刻推出 $E(\mathbb{Q})$ 是有限群（即 Mordell–Weil 秩 $r = 0$）以及 $\text{Ш}(E/\mathbb{Q})[p^\infty]$ 是有限群？”**

<details markdown="1">
<summary>点击显示答案</summary>

推理链条只有 4 步，如多米诺骨牌般依次倒下：
1. 由插值公式，$\mathcal{L}_p(E, 0) = (1 - \alpha_p^{-1})^2 \frac{L(E,1)}{\Omega_E}$。因 $L(E,1)\ne 0$ 且 $(1-\alpha_p^{-1})\ne 0$，得 $\mathcal{L}_p(E,0) \ne 0$，从而幂级数 $\mathcal{L}_p(E, T)$ **不被 $T$ 整除**（即 $\Lambda / (\mathcal{L}_p(E,T), T) = \mathbb{Z}_p / (\mathcal{L}_p(E,0))$ 是**有限群**！）。
2. 由 **Iwasawa 主猜想** $\operatorname{char}_\Lambda(X(E/\mathbb{Q}_\infty)) = (\mathcal{L}_p(E,T))$，可得 $X(E/\mathbb{Q}_\infty)/T X(E/\mathbb{Q}_\infty)$ 也必为**有限群**！
3. 由 **Mazur 控制定理**，$\operatorname{Sel}_{p^\infty}(E/\mathbb{Q})$ 与 $X(E/\mathbb{Q}_\infty)/TX(E/\mathbb{Q}_\infty)$ 的 Pontryagin 对偶只差有限核与有限余核，故 **$\operatorname{Sel}_{p^\infty}(E/\mathbb{Q})$ 必为有限群**！
4. 看正合列（[第 10 章](./10-elliptic-curves-bsd-conjecture.md)）：

$$0 \longrightarrow E(\mathbb{Q})\otimes_{\mathbb{Z}} \mathbb{Q}_p/\mathbb{Z}_p \longrightarrow \operatorname{Sel}_{p^\infty}(E/\mathbb{Q}) \longrightarrow \text{Ш}(E/\mathbb{Q})[p^\infty] \longrightarrow 0.$$

因为中间群 $\operatorname{Sel}_{p^\infty}(E/\mathbb{Q})$ 有限：
- 左边 $E(\mathbb{Q})\otimes\mathbb{Q}_p/\mathbb{Z}_p \cong (\mathbb{Q}_p/\mathbb{Z}_p)^r$ 仅当 **$r = 0$** 时才是有限群（因为 $\mathbb{Q}_p/\mathbb{Z}_p$ 无穷大！），故 **$E(\mathbb{Q})$ 有限**；
- 右边作为有限群的商群，**$\text{Ш}(E/\mathbb{Q})[p^\infty]$ 也必有限**！

（这比一般性证明 BSD 迈出了一大步——事实上它不仅给出有限性，还把 $p$-进估值 $\operatorname{ord}_p\big(\lvert\text{Ш}(E/\mathbb{Q})[p^\infty]\rvert\big)$ 与 $\operatorname{ord}_p\big(L(E,1)/\Omega_E\big)$ 精确挂钩！）

</details>

---

## 参考

- L. C. Washington, *Introduction to Cyclotomic Fields*, 2nd ed., Springer GTM 83 (1997), Ch. 5（Kummer 同余与 Kubota–Leopoldt $p$-进 $L$-函数）、Ch. 7 & 13（岩泽代数、类数公式与主猜想）、Ch. 15（Rubin 的 Euler 系统证法）。
- K. Rubin, *Euler Systems*, Annals of Math. Studies 147, Princeton Univ. Press (2000)（分圆单位与主猜想的现代标杆）。
- R. Greenberg, *Iwasawa Theory for Elliptic Curves*, Springer LNM 1716 (1999), 51–144（椭圆曲线 $p$-进 $L$-函数、Selmer 群、Mazur 控制定理与主猜想最清晰的入门讲义）。
- C. Skinner & E. Urban, *The Iwasawa Main Conjectures for $\mathrm{GL}_2$*, Invent. Math. 195 (2014), 1–277（完成椭圆曲线岩泽主猜想的历史性突破）。
