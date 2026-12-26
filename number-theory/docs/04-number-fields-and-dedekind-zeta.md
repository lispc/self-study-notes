# 代数数域与 Dedekind $\zeta$ 函数

> **路线图位置**：数论与自守形式 第 4 章（第一部分：经典解析数论与 $L$-函数家族）
> **前置知识**：[第 1–3 章](./03-dirichlet-characters-and-l-functions.md)、环与理想（[抽象代数第 2 章](../../abstract-algebra/docs/02-rings-ideals-primes.md)）、域扩张与代数数（[抽象代数第 3 章](../../abstract-algebra/docs/03-fields-extensions-algebraic-numbers.md)）
> **学习目标**：掌握代数整数环 $\mathcal{O}_K$（含二次域完整分类）；理解元素唯一分解失效时如何由 Dedekind 整环与**非零理想唯一分解**挽救；掌握素数在 $\mathcal{O}_K$ 中的分裂规律、$\sum e_i f_i = [K\colon \mathbb{Q}]$ 与理想范数；构造 Dedekind $\zeta_K(s)$，**逐素数验证 $\zeta_{\mathbb{Q}(i)}(s) = \zeta(s)L(s,\chi_4)$**；了解一般完备化 $\Lambda_K(s)$、函数方程与扩张黎曼猜想（ERH）。

---

## 1. 一句话总结

**把正整数环 $\mathbb{Z}$ 换成任意数域的代数整数环 $\mathcal{O}_K$，用“素理想”替代“素数”重写欧拉乘积，就得到 Dedekind $\zeta$ 函数 $\zeta_K(s)$——它直接记录了素数在数域扩张中的全部宏观分裂统计。**

---

## 2. 代数数域与代数整数环

设 $K/\mathbb{Q}$ 是一个有限域扩张，次数 $n = [K\colon \mathbb{Q}] \lt \infty$，称 $K$ 为**代数数域**（简称数域）。$K$ 中所有满足**首一**整系数多项式方程 $x^m + c_{m-1}x^{m-1} + \cdots + c_0 = 0$（$c_j \in \mathbb{Z}$）的元素构成一个子环 $\mathcal{O}_K$，称为 $K$ 的**代数整数环**（ring of integers）。

### 2.1 二次域的完整分类

设 $d \neq 0, 1$ 为无平方因子整数，考察二次域 $K = \mathbb{Q}(\sqrt{d})$。任意元素 $\alpha = a + b\sqrt{d}$（$a,b\in\mathbb{Q}$）的极小多项式（当 $b\neq 0$）为

$$x^2 - 2ax + (a^2 - db^2) = 0.$$

因此 $\alpha \in \mathcal{O}_K$ 当且仅当迹 $\mathrm{Tr}(\alpha) = 2a \in \mathbb{Z}$ 且范数 $N(\alpha) = a^2 - db^2 \in \mathbb{Z}$。令 $u = 2a \in \mathbb{Z}$，则 $db^2 = a^2 - N(\alpha) = \frac{u^2 - 4N(\alpha)}{4}$。令 $v = 2b$，因 $d$ 无平方因子，由 $d v^2 \in \mathbb{Z}$ 推出 $v \in \mathbb{Z}$，条件化简为

$$u^2 - d v^2 \equiv 0 \pmod 4.$$

对平方数模 $4$ 只有 $0$ 和 $1$ 两种可能，分情况讨论：
- **$d \equiv 2, 3 \pmod 4$**：若 $v$ 为奇数，则 $dv^2 \equiv 2,3 \pmod 4$，无法等于 $u^2 \in \{0,1\}$。故 $u, v$ 必同为偶数，即 $a, b \in \mathbb{Z}$。
- **$d \equiv 1 \pmod 4$**：$u^2 \equiv v^2 \pmod 4$ 当且仅当 $u \equiv v \pmod 2$，即 $a, b$ 要么同为整数，要么同为半整数！

因此我们得到了二次域代数整数环的完整分类：

$$\mathcal{O}_{\mathbb{Q}(\sqrt{d})} = \begin{cases} \mathbb{Z}\!\left[\dfrac{1+\sqrt{d}}{2}\right], & d \equiv 1 \pmod 4, \\[10pt] \mathbb{Z}[\sqrt{d}], & d \equiv 2, 3 \pmod 4. \end{cases}$$

$\mathcal{O}_K$ 作为 $\mathbb{Z}$-模总是自由的（秩等于 $n=[K\colon\mathbb{Q}]$）。若取定一组 $\mathbb{Z}$-基 $\omega_1,\dots,\omega_n$，定义数域的**判别式**为 $D_K = \det\!\big(\mathrm{Tr}_{K/\mathbb{Q}}(\omega_i\omega_j)\big) \in \mathbb{Z}\setminus\{0\}$（与基的选取无关）。下面列举几个常见二次域：

| 数域 $K$ | $d \bmod 4$ | 代数整数环 $\mathcal{O}_K$ | 判别式 $D_K$ | 实/复嵌入 $(r_1, r_2)$ | 是否为 UFD |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{Q}(i)$ | $3$ | $\mathbb{Z}[i]$（高斯整数） | $-4$ | $(0, 1)$ | 是 |
| $\mathbb{Q}(\sqrt{-3})$ | $1$ | $\mathbb{Z}[\frac{1+\sqrt{-3}}{2}]$（艾森斯坦整数） | $-3$ | $(0, 1)$ | 是 |
| $\mathbb{Q}(\sqrt{-5})$ | $3$ | $\mathbb{Z}[\sqrt{-5}]$ | $-20$ | $(0, 1)$ | **否** |
| $\mathbb{Q}(\sqrt{5})$ | $1$ | $\mathbb{Z}[\frac{1+\sqrt{5}}{2}]$ | $5$ | $(2, 0)$ | 是 |

---

## 3. 为什么需要理想？Dedekind 整环与唯一分解

在 $\mathbb{Z}[i]$ 中存在带余除法（范数 $N(a+bi)=a^2+b^2$ 是欧几里得函数），所以 $\mathbb{Z}[i]$ 是主理想整环（PID），更是**唯一分解整环（UFD）**。

但是到 $\mathbb{Z}[\sqrt{-5}]$ 中，元素唯一分解突然崩塌了：

$$6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}).$$

验证这四个因子全都是**不可约元**且彼此不相伴：这里范数 $N(a+b\sqrt{-5}) = a^2 + 5b^2$，由于 $a^2+5b^2 = 2$ 与 $a^2+5b^2 = 3$ 都没有整数解，范数为 $4$ 的 $2$、范数为 $9$ 的 $3$、以及范数为 $6$ 的 $1\pm\sqrt{-5}$ 都不可能分解为两个非单位元之积！而且单位群只有 $\{\pm 1\}$（来自 $a^2+5b^2=1$），所以这确实是两种本质不同的分解。

Kummer 和 Dedekind 的天才洞见是：**真正保留唯一分解性的不是元素，而是理想！**在 $\mathbb{Z}[\sqrt{-5}]$ 中定义三个素理想：

$$\mathfrak{p}_2 = (2, 1+\sqrt{-5}), \qquad \mathfrak{p}_3 = (3, 1+\sqrt{-5}), \qquad \mathfrak{p}_3' = (3, 1-\sqrt{-5}).$$

直接展开理想乘积即可核验：
- $\mathfrak{p}_2^2 = (4, 2+2\sqrt{-5}, -4+2\sqrt{-5}) = (2)$（因为 $(2+2\sqrt{-5}) - (-4+2\sqrt{-5}) = 6$，从而 $2 = 6 - 4 \in \mathfrak{p}_2^2$，且三个生成元都是 $2$ 的倍数）；
- $\mathfrak{p}_3\mathfrak{p}_3' = (9, 3-3\sqrt{-5}, 3+3\sqrt{-5}, 6) = (3)$（因 $3 = 9 - 6$）；
- $\mathfrak{p}_2\mathfrak{p}_3 = (6, 2+2\sqrt{-5}, 3+3\sqrt{-5}, -4+2\sqrt{-5}) = (1+\sqrt{-5})$（因 $1+\sqrt{-5} = (3+3\sqrt{-5})-(2+2\sqrt{-5})$，且四个生成元皆为 $1+\sqrt{-5}$ 的倍数，注意到 $(1+\sqrt{-5})^2 = -4+2\sqrt{-5}$）；
- 同理 $\mathfrak{p}_2\mathfrak{p}_3' = (1-\sqrt{-5})$。

于是上面两种看似冲突的分解，在理想层面其实是对**同一份唯一素理想分解**的两种不同括号分组：

$$(6) = (2)(3) = (\mathfrak{p}_2^2)(\mathfrak{p}_3\mathfrak{p}_3') = (\mathfrak{p}_2\mathfrak{p}_3)(\mathfrak{p}_2\mathfrak{p}_3') = (1+\sqrt{-5})(1-\sqrt{-5}).$$

这一奇迹并非二次域特有。一般整环 $R$ 若同时满足 (a) Noether 环、(b) 在其分式域中整闭、(c) 每个非零素理想都是极大理想，则称为 **Dedekind 整环**。可以证明任何数域的代数整数环 $\mathcal{O}_K$ 都是 Dedekind 整环，从而满足：

**定理 3.1**（理想唯一分解定理）
在代数整数环 $\mathcal{O}_K$ 中，每个非零真理想 $\mathfrak{a} \subsetneq \mathcal{O}_K$ 都可以唯一地（不计顺序）分解为有限个非零素理想之积：

$$\mathfrak{a} = \mathfrak{p}_1^{e_1} \mathfrak{p}_2^{e_2} \cdots \mathfrak{p}_g^{e_g} \qquad (e_i \ge 1).$$

（一个数域的“理想类群” $\mathrm{Cl}(\mathcal{O}_K)$ 度量了非主理想偏离主理想的程度；它是有限群，其阶 $h_K = |\mathrm{Cl}(\mathcal{O}_K)|$ 称为**类数**，$h_K = 1 \iff \mathcal{O}_K$ 是 PID/UFD。）

---

## 4. 素数的分裂规律与理想范数

### 4.1 理想范数

对于 $\mathcal{O}_K$ 的任意非零理想 $\mathfrak{a}$，商环 $\mathcal{O}_K/\mathfrak{a}$ 是有限环，定义**理想范数**为它的元素个数：

$$N(\mathfrak{a}) = \lvert \mathcal{O}_K / \mathfrak{a} \rvert \in \mathbb{Z}_{\ge 1}.$$

它具有两个关键性质：
1. **完全积性**：$N(\mathfrak{ab}) = N(\mathfrak{a})N(\mathfrak{b})$（对任意非零理想 $\mathfrak{a},\mathfrak{b}$）。
2. **与元素范数一致**：对主理想 $(\alpha)$，有 $N((\alpha)) = \lvert N_{K/\mathbb{Q}}(\alpha) \rvert$。

### 4.2 素数 $p$ 在 $\mathcal{O}_K$ 中的分裂

取定一个有理素数 $p \in \mathcal{P}$，考察理想 $p\mathcal{O}_K$ 在 $\mathcal{O}_K$ 中的素理想唯一分解：

$$p\mathcal{O}_K = \mathfrak{p}_1^{e_1} \mathfrak{p}_2^{e_2} \cdots \mathfrak{p}_g^{e_g}.$$

由于每个 $\mathfrak{p}_i$ 都是极大理想且含 $p$，商环 $\mathcal{O}_K/\mathfrak{p}_i$ 是特征为 $p$ 的有限域 $\mathbb{F}_p$ 的有限扩张！记：
- $e_i = e(\mathfrak{p}_i/p) \ge 1$ 为**分歧指数**（ramification index）；
- $f_i = f(\mathfrak{p}_i/p) = [\mathcal{O}_K/\mathfrak{p}_i \colon \mathbb{F}_p] \ge 1$ 为**惯性次数**（inertia degree），于是 $N(\mathfrak{p}_i) = p^{f_i}$。

由中国剩余定理 $\mathcal{O}_K/p\mathcal{O}_K \cong \prod_{i=1}^g \mathcal{O}_K/\mathfrak{p}_i^{e_i}$，比较两端作为 $\mathbb{F}_p$-向量空间的维数（左端因 $\mathcal{O}_K \cong \mathbb{Z}^n$ 而维数为 $n$，右端第 $i$ 项可滤过为 $e_i$ 份 $\mathcal{O}_K/\mathfrak{p}_i$），得到代数数论的基本等式：

$$\boxed{\;\sum_{i=1}^g e_i f_i = [K\colon \mathbb{Q}] = n.\;}$$

常见三种分裂形态：
- **分歧（ramified）**：至少有一个 $e_i \gt 1$。Dedekind 判别式定理指出：**$p$ 在 $K$ 中分歧 $\iff p \mid D_K$**。因此只有**有限个**素数会分歧！
- **完全分裂（split completely）**：$g = n$ 且所有 $e_i = f_i = 1$（即 $p\mathcal{O}_K = \mathfrak{p}_1\cdots\mathfrak{p}_n$，$N(\mathfrak{p}_i) = p$）。
- **惰性（inert）**：$g = 1, e_1 = 1, f_1 = n$（即 $p\mathcal{O}_K$ 仍是素理想，$N(p\mathcal{O}_K) = p^n$）。

（在实用计算中，当 $\mathcal{O}_K = \mathbb{Z}[\theta]$ 且 $\theta$ 的极小多项式为 $m(x)\in\mathbb{Z}[x]$ 时，**Dedekind–Kummer 定理**指出：$m(x) \bmod p = \prod_{i=1}^g \bar{g}_i(x)^{e_i}$ 在 $\mathbb{F}_p[x]$ 中的不可约分解，直接与 $p\mathcal{O}_K = \prod_{i=1}^g \mathfrak{p}_i^{e_i}$ 一一对应，且 $\mathfrak{p}_i = (p, g_i(\theta))$、$f_i = \deg \bar{g}_i$！）

---

## 5. Dedekind $\zeta$ 函数与二次域分解

仿照黎曼 $\zeta(s)$，对任意数域 $K$ 定义 **Dedekind $\zeta$ 函数**：

$$\boxed{\;\zeta_K(s) = \sum_{\mathfrak{a}\neq 0} \frac{1}{N(\mathfrak{a})^s} = \prod_{\mathfrak{p}} \frac{1}{1 - N(\mathfrak{p})^{-s}} \qquad (\mathrm{Re}(s) \gt 1),\;}$$

其中求和跑遍 $\mathcal{O}_K$ 的全部非零理想 $\mathfrak{a}$，乘积跑遍全部非零素理想 $\mathfrak{p}$。

**绝对收敛与欧拉乘积**：对每个有理素数 $p$，整除 $p\mathcal{O}_K$ 的素理想至多有 $n = [K\colon\mathbb{Q}]$ 个（由 $\sum e_i f_i = n$），且每个都满足 $N(\mathfrak{p}) = p^{f_{\mathfrak{p}}} \ge p$。于是对实数 $\sigma \gt 1$，

$$\prod_{N(\mathfrak{p}) \le X} (1 - N(\mathfrak{p})^{-\sigma})^{-1} \le \prod_{p \le X} (1 - p^{-\sigma})^{-n} \le \zeta(\sigma)^n \lt \infty.$$

这同时证明了欧拉乘积和 Dirichlet 级数 $\sum_{\mathfrak{a}\neq 0} N(\mathfrak{a})^{-s}$ 在 $\mathrm{Re}(s)\gt 1$ 上绝对收敛且两者相等（由定理 3.1 的理想唯一分解），并且 $\zeta_K(s)$ 在 $\mathrm{Re}(s)\gt 1$ 上全纯且无零点。当 $K = \mathbb{Q}$ 时 $\mathcal{O}_{\mathbb{Q}} = \mathbb{Z}$，显然 $\zeta_{\mathbb{Q}}(s) = \zeta(s)$。

### 5.1 完整验证：$\zeta_{\mathbb{Q}(i)}(s) = \zeta(s)L(s,\chi_4)$

我们按有理素数 $p$ 分组比较两端的局部欧拉因子。对于 $K = \mathbb{Q}(i)$，有 $\mathcal{O}_K = \mathbb{Z}[i]$、$D_K = -4$、$\theta = i$ 的极小多项式为 $m(x) = x^2 + 1$。用 Dedekind–Kummer 定理逐素数核对：

| 素数 $p$ 的条件 | $x^2+1 \bmod p$ 的分解 | $p\mathbb{Z}[i]$ 的分裂（$(g,e,f)$） | $\zeta_{\mathbb{Q}(i)}(s)$ 的局部因子 | $\zeta(s)L(s,\chi_4)$ 的局部因子 |
| --- | --- | --- | --- | --- |
| $p = 2$ | $(x+1)^2$ | 分歧 $(2)=(1+i)^2$，$(1,2,1)$ | $(1-2^{-s})^{-1}$ | $(1-2^{-s})^{-1}\cdot 1 = (1-2^{-s})^{-1}$ |
| $p \equiv 1\pmod 4$ | $(x-r)(x+r)$（因 $-1$ 是二次剩余） | 分裂 $(p)=\mathfrak{p}\bar{\mathfrak{p}}$，$(2,1,1)$ | $(1-p^{-s})^{-2}$ | $(1-p^{-s})^{-1}(1-p^{-s})^{-1} = (1-p^{-s})^{-2}$ |
| $p \equiv 3\pmod 4$ | 不可约（因 $-1$ 是二次非剩余） | 惰性 $(p)$ 仍为素理想，$(1,1,2)$ | $(1-p^{-2s})^{-1}$ | $(1-p^{-s})^{-1}(1+p^{-s})^{-1} = (1-p^{-2s})^{-1}$ |

三个情形下局部欧拉因子**逐一完全相等**！在 $\mathrm{Re}(s)\gt 1$ 上对所有素数 $p$ 连乘，立刻证得

$$\boxed{\;\zeta_{\mathbb{Q}(i)}(s) = \zeta(s)\,L(s,\chi_4).\;}$$

> **惊喜副产品（Jacobi 平方和定理）**：比较两端 $n^{-s}$ 的系数！右端系数正是第 3 章自检题 5 中算出的 $a_n = \sum_{d\mid n}\chi_4(d) = d_1(n) - d_3(n)$（$n$ 的 $4k+1$ 型因子个数减去 $4k+3$ 型因子个数）。左端系数是 $\mathbb{Z}[i]$ 中范数为 $n$ 的非零理想个数。由于 $\mathbb{Z}[i]$ 是 PID 且有 $4$ 个单位 $\{\pm 1, \pm i\}$，每个范数为 $n$ 的理想恰好对应 $4$ 个满足 $a^2 + b^2 = n$ 的整数对 $(a,b)$！于是立得
>
> $$r_2(n) = \#\{(a,b)\in\mathbb{Z}^2\colon a^2+b^2=n\} = 4\big(d_1(n) - d_3(n)\big).$$
>
> 例如 $n=5$：$d_1(5)=2$（$1,5$），$d_3(5)=0$，故 $r_2(5) = 8$（即 $(\pm 1, \pm 2), (\pm 2, \pm 1)$）。

一般地，对任意二次域 $K = \mathbb{Q}(\sqrt{d})$，都有同样的分解

$$\zeta_K(s) = \zeta(s)\, L(s, \chi_{D_K}),$$

其中 $\chi_{D_K}(n) = \left(\frac{D_K}{n}\right)$ 是判别式对应的本原二次 Dirichlet 特征（Kronecker 符号）。（注意：这里的分解能直接写成 Dirichlet $L$-函数，是因为二次扩张必为阿贝尔扩张；到了下一章处理非阿贝尔扩张如 $S_3$ 时，就需要 Artin $L$-函数登场了！）

---

## 6. 完备化、函数方程与扩张黎曼猜想（ERH）

数域 $K$（次数 $n = [K\colon\mathbb{Q}]$）共有 $n$ 个到复数域 $\mathbb{C}$ 的不同域嵌入，它们分为：
- $r_1$ 个**实嵌入** $\sigma\colon K \hookrightarrow \mathbb{R}$；
- $r_2$ 对共轭的**复嵌入** $\{\tau, \bar\tau\}\colon K \hookrightarrow \mathbb{C}$（其像不在 $\mathbb{R}$ 内），满足 $r_1 + 2r_2 = n$。

定义两个标准的阿基米德 $\Gamma$ 因子：

$$\Gamma_{\mathbb{R}}(s) = \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right), \qquad \Gamma_{\mathbb{C}}(s) = 2(2\pi)^{-s}\Gamma(s).$$

（由 Legendre 倍元公式可验证 $\Gamma_{\mathbb{C}}(s) = \Gamma_{\mathbb{R}}(s)\Gamma_{\mathbb{R}}(s+1)$。）

**定理 6.1**（Hecke，1917）
定义数域 $K$ 的完备化 Dedekind $\zeta$ 函数为

$$\boxed{\;\Lambda_K(s) = \lvert D_K \rvert^{s/2}\,\Gamma_{\mathbb{R}}(s)^{r_1}\,\Gamma_{\mathbb{C}}(s)^{r_2}\,\zeta_K(s).\;}$$

则 $\Lambda_K(s)$ 可以亚纯延拓到整个复平面 $\mathbb{C}$，只在 $s = 0$ 与 $s = 1$ 处有两个简单极点，并满足对称的函数方程

$$\Lambda_K(s) = \Lambda_K(1 - s).$$

此外，**解析类数公式**指出 $\zeta_K(s)$ 在 $s = 1$ 处的留数浓缩了数域几乎全部最核心的算术不变量：

$$\operatorname{Res}_{s=1}\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2}\, h_K\, R_K}{w_K \sqrt{\lvert D_K \rvert}},$$

其中 $h_K$ 是类数、$R_K$ 是调节子（regulator，刻画单位群的体积）、$w_K$ 是 $K$ 中单位根的个数。

> **用 $\mathbb{Q}(i)$ 核验函数方程一致性**：对 $K=\mathbb{Q}(i)$，有 $|D_K|=4, r_1=0, r_2=1$，所以
>
> $$\Lambda_{\mathbb{Q}(i)}(s) = 4^{s/2}\cdot 2(2\pi)^{-s}\Gamma(s)\,\zeta_{\mathbb{Q}(i)}(s) = 2\pi^{-s}\Gamma(s)\,\zeta(s)L(s,\chi_4).$$
>
> 另一方面，把第 2 章与第 3 章的完备化相乘并用倍元公式 $\Gamma(s/2)\Gamma((s+1)/2)=2^{1-s}\sqrt{\pi}\,\Gamma(s)$：
>
> $$\Lambda(s)\Lambda(s,\chi_4) = \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right)\left(\frac{4}{\pi}\right)^{(s+1)/2}\Gamma\!\left(\frac{s+1}{2}\right)\zeta(s)L(s,\chi_4) = 4\pi^{-s}\Gamma(s)\,\zeta(s)L(s,\chi_4) = 2\Lambda_{\mathbb{Q}(i)}(s).$$
>
> 两者只差常数 $2$！所以 $\Lambda_{\mathbb{Q}(i)}(s) = \Lambda_{\mathbb{Q}(i)}(1-s)$ 与 $\Lambda(s)\Lambda(s,\chi_4) = \Lambda(1-s)\Lambda(1-s,\chi_4)$ 完美吻合！顺便检查解析类数公式：$K=\mathbb{Q}(i)$ 有 $h_K=1, R_K=1, w_K=4, |D_K|=4, r_1=0, r_2=1$，给出 $\operatorname{Res}_{s=1}\zeta_{\mathbb{Q}(i)}(s) = \frac{2\pi \cdot 1\cdot 1}{4\cdot 2} = \frac{\pi}{4} = 1\cdot L(1,\chi_4)$，分毫不差！

### 6.1 扩张黎曼猜想（ERH）

同样地，由于 $\zeta_K(s) \neq 0$（$\mathrm{Re}(s)\gt 1$）与函数方程 $\Lambda_K(s)=\Lambda_K(1-s)$，$\zeta_K(s)$ 在 $\mathrm{Re}(s)\lt 0$ 的零点全都是用来抵消 $\Gamma_{\mathbb{R}}(s)^{r_1}\Gamma_{\mathbb{C}}(s)^{r_2}$ 极点的**平凡零点**（在负偶数处重数为 $r_1+r_2$，负奇数处重数为 $r_2$；$s=0$ 处有 $r_1+r_2-1$ 阶零点）。所有非平凡零点都落在临界带 $0\le \mathrm{Re}(s)\le 1$ 内，与 $\Lambda_K(s)$ 的零点重合。

**扩张黎曼猜想（Extended Riemann Hypothesis, ERH）**：
对每一个代数数域 $K$，Dedekind $\zeta$ 函数 $\zeta_K(s)$ 的所有非平凡零点都位于临界线 $\mathrm{Re}(s) = \frac{1}{2}$ 上。

（它是 Chebotarev 密度定理最优误差项的关键，也是 GRH 在数域上的自然扩张。下一章的 Artin $L$-函数将把 $\zeta_K(s)$ 进一步拆解到每一个伽罗瓦表示里。）

| $L$-函数家族 | 基本构建块 | 极点 | 完备化函数方程 | 对应猜想 |
| --- | --- | --- | --- | --- |
| $\zeta(s)$ | 有理素数 $p$ | $s=1$ 简单极点 | $\Lambda(s)=\Lambda(1-s)$ | RH |
| $L(s,\chi)$（非主本原） | 模 $q$ 特征值 $\chi(p)$ | 整函数 | $\Lambda(s,\chi)=\varepsilon(\chi)\Lambda(1-s,\bar\chi)$ | GRH |
| $\zeta_K(s)$ | 素理想 $\mathfrak{p}$ 及其范数 $N(\mathfrak{p})$ | $s=1$ 简单极点 | $\Lambda_K(s)=\Lambda_K(1-s)$ | ERH |
| $L(s,\rho)$（下一章） | 伽罗瓦表示 $\rho(\mathrm{Frob}_p)$ | 猜想为整（$\rho$ 非平凡不可约） | $\Lambda(s,\rho)=W(\rho)\Lambda(1-s,\rho^\vee)$ | Artin + 大黎曼猜想 |

---

## 7. 小结

1. 二次域 $K=\mathbb{Q}(\sqrt{d})$（$d$ 无平方因子）的代数整数环在 $d\equiv 1\pmod 4$ 时为 $\mathbb{Z}[\frac{1+\sqrt{d}}{2}]$（$D_K=d$），在 $d\equiv 2,3\pmod 4$ 时为 $\mathbb{Z}[\sqrt{d}]$（$D_K=4d$）。
2. 一般 $\mathcal{O}_K$ 未必是 UFD（如 $\mathbb{Z}[\sqrt{-5}]$），但必为 Dedekind 整环，非零理想拥有唯一的素理想分解。
3. 素数分解为 $p\mathcal{O}_K = \prod \mathfrak{p}_i^{e_i}$，满足 $\sum e_i f_i = [K\colon \mathbb{Q}]$，$N(\mathfrak{p}_i) = p^{f_i}$；只有整除 $D_K$ 的有限个素数分歧。
4. Dedekind $\zeta_K(s) = \sum_{\mathfrak{a}\neq 0} N(\mathfrak{a})^{-s} = \prod_{\mathfrak{p}}(1-N(\mathfrak{p})^{-s})^{-1}$ 在 $\mathrm{Re}(s)\gt 1$ 绝对收敛且无零点。逐素数核验三个情形得 $\zeta_{\mathbb{Q}(i)}(s)=\zeta(s)L(s,\chi_4)$。
5. Hecke 证明 $\Lambda_K(s) = |D_K|^{s/2}\Gamma_{\mathbb{R}}(s)^{r_1}\Gamma_{\mathbb{C}}(s)^{r_2}\zeta_K(s)$ 亚纯延拓到 $\mathbb{C}$（仅 $s=0,1$ 简单极点）并满足 $\Lambda_K(s)=\Lambda_K(1-s)$；ERH 断言 $\zeta_K(s)$ 的全部非平凡零点在 $\mathrm{Re}(s)=1/2$ 上。

---

## 自检问题

**1.** 判断元素 $\alpha = \frac{1+\sqrt{-3}}{2}$ 与 $\beta = \frac{1+\sqrt{-5}}{2}$ 是否分别属于 $\mathcal{O}_{\mathbb{Q}(\sqrt{-3})}$ 和 $\mathcal{O}_{\mathbb{Q}(\sqrt{-5})}$，并写出它们的极小多项式。

<details markdown="1"><summary>点击显示答案</summary>

- 对于 $\alpha = \frac{1+\sqrt{-3}}{2}$：$\mathrm{Tr}(\alpha) = 1 \in \mathbb{Z}$，$N(\alpha) = \frac{1+3}{4} = 1 \in \mathbb{Z}$，极小多项式为 $x^2 - x + 1 \in \mathbb{Z}[x]$（首一整系数）。故 $\alpha \in \mathcal{O}_{\mathbb{Q}(\sqrt{-3})}$（这也吻合 $-3 \equiv 1 \pmod 4$）。
- 对于 $\beta = \frac{1+\sqrt{-5}}{2}$：$\mathrm{Tr}(\beta) = 1 \in \mathbb{Z}$，$N(\beta) = \frac{1+5}{4} = \frac{3}{2} \notin \mathbb{Z}$，极小多项式为 $x^2 - x + \frac{3}{2} \notin \mathbb{Z}[x]$。故 $\beta \notin \mathcal{O}_{\mathbb{Q}(\sqrt{-5})}$（这也吻合 $-5 \equiv 3 \pmod 4$）。

</details>

**2.** 在 $K = \mathbb{Q}(\sqrt{-5})$ 中（$\mathcal{O}_K = \mathbb{Z}[\sqrt{-5}]$, $D_K = -20$），使用 Dedekind–Kummer 定理分解理想 $(2), (3), (5), (7)$，并验证每个素数都满足 $\sum e_i f_i = 2$。

<details markdown="1"><summary>点击显示答案</summary>

极小多项式为 $m(x) = x^2 + 5$。
- $p = 2$：$x^2+5 \equiv x^2+1 \equiv (x+1)^2 \pmod 2$，分歧：$(2) = \mathfrak{p}_2^2$，$\mathfrak{p}_2=(2,1+\sqrt{-5})$，$g=1, e=2, f=1$，$ef=2$。
- $p = 3$：$x^2+5 \equiv x^2-1 \equiv (x-1)(x+1) \pmod 3$，分裂：$(3) = \mathfrak{p}_3\mathfrak{p}_3'$，$\mathfrak{p}_3=(3,1+\sqrt{-5}), \mathfrak{p}_3'=(3,1-\sqrt{-5})$，$g=2, e_1=e_2=1, f_1=f_2=1$，$\sum e_i f_i = 2$。
- $p = 5$：$x^2+5 \equiv x^2 \pmod 5$，分歧：$(5) = (\sqrt{-5})^2$，$g=1, e=2, f=1$，$ef=2$。（注：分歧素数恰好是 $2$ 和 $5$，正是整除 $D_K=-20$ 的素数！）
- $p = 7$：$x^2+5 \equiv x^2-2 \pmod 7$。模 $7$ 的平方数为 $\{0,1,2,4\}$，所以 $2 \equiv 3^2 \pmod 7$！于是 $x^2-2 \equiv (x-3)(x+3) \pmod 7$，分裂：$(7) = (7, \sqrt{-5}-3)(7, \sqrt{-5}+3)$，$g=2, e_i=f_i=1$，$\sum e_i f_i = 2$。

</details>

**3.** 利用二次域分解 $\zeta_{\mathbb{Q}(\sqrt{-3})}(s) = \zeta(s)L(s,\chi_3)$（其中 $\chi_3(n)=\left(\frac{-3}{n}\right)$ 是模 $3$ 的唯一非平凡奇特征），逐素数验证 $p=3, p\equiv 1\bmod 3, p\equiv 2\bmod 3$ 三种情形下的局部欧拉因子。

<details markdown="1"><summary>点击显示答案</summary>

$\mathcal{O}_{\mathbb{Q}(\sqrt{-3})} = \mathbb{Z}[\omega]$（$\omega = \frac{1+\sqrt{-3}}{2}$），极小多项式 $m(x) = x^2 - x + 1$。
- $p = 3$：$x^2 - x + 1 \equiv x^2 + 2x + 1 = (x+1)^2 \pmod 3$，分歧（$e=2,f=1$），局部因子 $(1-3^{-s})^{-1}$。右端因 $\chi_3(3)=0$ 也为 $(1-3^{-s})^{-1}$。
- $p \equiv 1 \pmod 3$：$\chi_3(p) = \left(\frac{-3}{p}\right) = \left(\frac{p}{3}\right) = 1$，故 $\Delta = 1 - 4 = -3$ 是模 $p$ 二次剩余，$m(x)$ 在 $\mathbb{F}_p$ 上分解为两个不同一次因子（$g=2,e=1,f=1$），局部因子 $(1-p^{-s})^{-2}$。右端为 $(1-p^{-s})^{-1}(1-p^{-s})^{-1} = (1-p^{-s})^{-2}$。
- $p \equiv 2 \pmod 3$：$\chi_3(p) = -1$，故 $-3$ 是模 $p$ 二次非剩余（对于 $p=2$ 直接看 $x^2+x+1$ 在 $\mathbb{F}_2$ 上无根也不可约），$m(x)$ 不可约（$g=1,e=1,f=2$），局部因子 $(1-p^{-2s})^{-1}$。右端为 $(1-p^{-s})^{-1}(1+p^{-s})^{-1} = (1-p^{-2s})^{-1}$。

三种情形完全一致！

</details>

**4.** 利用解析类数公式验证 $\mathbb{Q}(\sqrt{-3})$ 的类数 $h_{\mathbb{Q}(\sqrt{-3})} = 1$（已知 $L(1,\chi_3) = \frac{\pi}{3\sqrt{3}}$，可用 $\zeta_{\mathbb{Q}(\sqrt{-3})}(s)=\zeta(s)L(s,\chi_3)$ 求留数）。

<details markdown="1"><summary>点击显示答案</summary>

首先，由 $\zeta_{\mathbb{Q}(\sqrt{-3})}(s) = \zeta(s)L(s,\chi_3)$ 得在 $s=1$ 处的留数为 $L(1,\chi_3) = \frac{\pi}{3\sqrt{3}}$。

其次，列出 $\mathbb{Q}(\sqrt{-3})$ 的不变量：$r_1=0, r_2=1, |D_K|=3, R_K=1$（虚二次域无无限阶单位），单位根为 $6$ 次单位根 $\{\pm 1, \pm \omega, \pm \omega^2\}$ 故 $w_K = 6$。代入解析类数公式：

$$\frac{\pi}{3\sqrt{3}} = \frac{2^0 (2\pi)^1 h_K \cdot 1}{6\sqrt{3}} = \frac{\pi h_K}{3\sqrt{3}}.$$

比较两边立刻得出 $h_{\mathbb{Q}(\sqrt{-3})} = 1$，即 $\mathbb{Z}[\omega]$ 是 PID/UFD！

</details>

**5.** 设 $K$ 是任意满足 $[K\colon\mathbb{Q}] = n = r_1 + 2r_2$ 的数域。根据完备化函数 $\Lambda_K(s) = |D_K|^{s/2}\Gamma_{\mathbb{R}}(s)^{r_1}\Gamma_{\mathbb{C}}(s)^{r_2}\zeta_K(s)$ 的极点情况（仅 $s=0,1$ 简单极点），求出 $\zeta_K(s)$ 在 $s = 0$ 处的零点阶数，以及在负偶数 $s=-2m$ 和负奇数 $s=-(2m-1)$（$m\ge 1$）处的平凡零点阶数。

<details markdown="1"><summary>点击显示答案</summary>

回忆：$\Gamma_{\mathbb{R}}(s) = \pi^{-s/2}\Gamma(s/2)$ 在 $s = 0, -2, -4, \dots$ 有简单极点（其余点非零全纯）；$\Gamma_{\mathbb{C}}(s) = 2(2\pi)^{-s}\Gamma(s)$ 在所有非正整数 $s = 0, -1, -2, -3, \dots$ 都有简单极点。因此阿基米德因子 $G_K(s) = \Gamma_{\mathbb{R}}(s)^{r_1}\Gamma_{\mathbb{C}}(s)^{r_2}$ 的极点阶数为：
- 在 $s = 0$ 处：$r_1 + r_2$ 阶极点；
- 在 $s = -2m$（$m \ge 1$）处：$r_1 + r_2$ 阶极点；
- 在 $s = -(2m-1)$（$m \ge 1$）处：$r_2$ 阶极点。

现在看 $\zeta_K(s) = |D_K|^{-s/2} \Lambda_K(s) / G_K(s)$：
- 在 $s = 0$ 处，$\Lambda_K(s)$ 有 $1$ 阶极点，$1/G_K(s)$ 有 $r_1 + r_2$ 阶零点，净结果为 **$r_1 + r_2 - 1$ 阶零点**！（这恰好是 Dirichlet 单位定理中单位群的秩！例如 $\mathbb{Q}$ 和虚二次域是 $0$ 阶即非零，实二次域是 $1$ 阶简单零点。）
- 在 $\mathrm{Re}(s) \lt 0$ 处，$\Lambda_K(s) = \Lambda_K(1-s)$ 处处有限非零，故零点阶数直接等于 $G_K(s)$ 的极点阶数：负偶数 $-2m$ 处为 **$r_1 + r_2$ 阶**，负奇数 $-(2m-1)$ 处为 **$r_2$ 阶**。

</details>

---

## 参考

- Neukirch, *Algebraic Number Theory*, 第 I 章（代数整数、理想唯一分解与素数分裂）、第 VII 章第 5 节（Dedekind $\zeta$ 函数与 Hecke 函数方程）。
- Marcus, *Number Fields*, 第 2–3 章（二次域、Dedekind 整环与分裂规律）与第 7 章（Dedekind $\zeta$ 函数与解析类数公式）。
- Iwaniec & Kowalski, *Analytic Number Theory*, 第 5 章（$L$-函数的公理化形式与扩张黎曼猜想）。
- Ireland & Rosen, *A Classical Introduction to Modern Number Theory*, 第 12 章（理想与素数分裂入门）。
