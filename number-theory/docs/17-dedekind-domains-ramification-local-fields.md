# 代数数论深化：Dedekind 整环、分歧理论、局部域与单位定理

> **路线图位置**：数论与自守形式 · 第三篇（代数数论与类域论）· 第 17 章
> **前置知识**：[第 4 章 代数数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[第 4s 章 Minkowski 理论与 Hermitian 格](./04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文](./06-p-adic-numbers-adeles-tate-thesis.md)、[抽象代数第 2–5 章](../../abstract-algebra/docs/05-galois-theory.md)。
> **学习目标**：补齐标准研究生代数数论的四大核心支柱——① Dedekind 整环三公理、理想唯一分解骨架与 Dedekind–Kummer 定理；② 对偶格、不同理想 $\mathfrak{D}_{K/\mathbb{Q}}$ 与判别式定理（$p$ 分歧 $\iff p\mid D_K$）；③ 局部域完备化、**Hensel 引理完整证明**（含 $\sqrt{-1}\in\mathbb{Q}_5$ 逐位展开）及高阶分歧群过滤（推出局部伽罗瓦群恒可解）；④ 两大全局有限性定理的完整证明——**Minkowski 常数与理想类群有限性**（手算 $h(\mathbb{Q}(\sqrt{-5}))=2$、$h(\mathbb{Q}(\sqrt{-23}))=3$）与 **Dirichlet 单位定理完整证明**。

---

## 1. 一句话总结

**如果说[第 4 章](./04-number-fields-and-dedekind-zeta.md)让你见到了代数整数环与素理想分解的风景，本章则把支撑整个代数数论大厦的承重梁完整焊牢：从 Dedekind 整环到不同理想、从 Hensel 引理到高阶分歧群，最终用 Minkowski 凸体定理一次性完成理想类群有限性与 Dirichlet 单位定理两大基石的严格证明。**

---

## 2. Dedekind 整环与 Dedekind–Kummer 分解定理

（二次域整数环分类已在[第 4 章](./04-number-fields-and-dedekind-zeta.md)完整给出，这里直接进入一般数域的抽象机制。）

### 2.1 Dedekind 整环三公理与理想唯一分解骨架

称整环 $R$（非域）为 **Dedekind 整环**，如果它满足以下三条公理：
1. **Noether 性**：每个理想都是有限生成的（或等价地，理想升链必稳定）；
2. **整闭性**：$R$ 在其分式域 $K$ 中整闭（凡满足 $R$-系数首一多项式方程的 $K$ 中元素必落入 $R$）；
3. **Krull 维数为 $1$**：每个非零素理想都是极大理想。

**经典定理**：任意代数数域 $K$ 的代数整数环 $\mathcal{O}_K$ 都是 Dedekind 整环。
- *整闭性*由“整的整仍是整”直接保证；
- *Noether 性*来自 $\mathcal{O}_K$ 作为 $\mathbb{Z}$-模是有限生成自由模（由迹配对 $\mathrm{Tr}_{K/\mathbb{Q}}(\alpha\beta)$ 非退化夹进 $\frac{1}{D}\mathbb{Z}^n$）；
- *维数 $1$*：对非零素理想 $\mathfrak{p}$，任意非零 $\alpha\in\mathfrak{p}$ 满足首一整数方程 $\alpha^m + c_{m-1}\alpha^{m-1}+\cdots+c_0=0$（取最低次使 $c_0\ne 0$），故 $c_0 \in \mathfrak{p}\cap\mathbb{Z} = p\mathbb{Z}$；于是 $\mathcal{O}_K/\mathfrak{p}$ 是有限整环（作为 $\mathbb{F}_p$-空间维数 $\le n$），**有限整环必是域**，故 $\mathfrak{p}$ 极大！

**非零理想唯一分解证明骨架**：引入**分式理想**（$\mathcal{O}_K$ 的非零有限生成子模 $\mathfrak{a}\subset K$），定义乘积 $\mathfrak{ab}$。关键引理是：对每个非零素理想 $\mathfrak{p}$，定义其逆

$$\mathfrak{p}^{-1} := \{x \in K \colon x\mathfrak{p} \subseteq \mathcal{O}_K\}.$$

利用 Noether 性与整闭性可以证明存在 $x\in K\setminus\mathcal{O}_K$ 使得 $x\mathfrak{p}\subseteq\mathcal{O}_K$，从而 $\mathfrak{p}\subsetneq \mathfrak{p}\mathfrak{p}^{-1} \subseteq \mathcal{O}_K$。因为 $\mathfrak{p}$ 极大，必有 **$\mathfrak{p}\mathfrak{p}^{-1} = \mathcal{O}_K$**！一旦每个素理想都可逆，所有非零分式理想在乘法下构成阿贝尔群，且由 Noether 归纳法立得每个非零理想 $\mathfrak{a}$ 唯一分解为素理想乘积 $\mathfrak{a} = \mathfrak{p}_1^{e_1}\cdots\mathfrak{p}_g^{e_g}$。

### 2.2 Dedekind–Kummer 定理：一秒算出素数如何分裂

假设 $\mathcal{O}_K = \mathbb{Z}[\theta]$（称为**单生环**），其中 $\theta$ 的极小多项式为 $f(x)\in\mathbb{Z}[x]$。对于任意素数 $p$，只需把 $f(x)$ 在有限域 $\mathbb{F}_p[x]$ 中做一次多项式分解！

**定理（Dedekind–Kummer）**：即使 $\mathcal{O}_K \ne \mathbb{Z}[\theta]$，只要 $p$ 不整除指标 $[\mathcal{O}_K \colon \mathbb{Z}[\theta]]$，在 $\mathbb{F}_p[x]$ 中将 $\bar{f}(x) = f(x)\bmod p$ 分解为互异首一不可约多项式之幂的乘积：

$$\bar{f}(x) = \bar{g}_1(x)^{e_1}\cdots \bar{g}_r(x)^{e_r},$$

则 $p\mathcal{O}_K$ 在 $\mathcal{O}_K$ 中的素理想分解**精确同步**为：

$$\boxed{\;p\mathcal{O}_K = \mathfrak{p}_1^{e_1}\cdots \mathfrak{p}_r^{e_r}, \qquad \mathfrak{p}_i = \big(p,\, g_i(\theta)\big),\;}$$

且剩余次数恰好为 $f(\mathfrak{p}_i/p) = \deg \bar{g}_i$！（其中 $g_i(x)\in\mathbb{Z}[x]$ 是 $\bar{g}_i(x)$ 的任意首一提升。）

**证明要点**：由中国剩余定理与同构 $\mathcal{O}_K/p\mathcal{O}_K \cong \mathbb{Z}[\theta]/p\mathbb{Z}[\theta] \cong \mathbb{F}_p[x]/(\bar{f}(x)) \cong \prod_{i=1}^r \mathbb{F}_p[x]/(\bar{g}_i(x)^{e_i})$，每个极大理想对应一个不可约因子 $\bar{g}_i$，即 $\mathfrak{p}_i = (p, g_i(\theta))$，商环 $\mathcal{O}_K/\mathfrak{p}_i \cong \mathbb{F}_p[x]/(\bar{g}_i)$ 的次数恰为 $\deg \bar{g}_i$；再比对理想范数 $p^{\sum e_i \deg\bar{g}_i} = p^n = N(p\mathcal{O}_K)$ 确认指数恰为 $e_i$。

**算例：三次域 $K = \mathbb{Q}(\sqrt[3]{2})$**（已知 $\mathcal{O}_K = \mathbb{Z}[\sqrt[3]{2}]$，判别式 $D_K = -108 = -2^2\cdot 3^3$，$f(x)=x^3-2$）：

| 素数 $p$ | $x^3 - 2 \bmod p$ 的分解 | $p\mathcal{O}_K$ 的素理想分解 | 分歧/分裂类型 |
| --- | --- | --- | --- |
| $p = 2$ | $x^3$ | $\mathfrak{p}_2^3$（$\mathfrak{p}_2=(\sqrt[3]{2})$） | 完全分歧 ($e=3, f=1$) |
| $p = 3$ | $(x - 2)^3$ | $\mathfrak{p}_3^3$（$\mathfrak{p}_3=(3, \sqrt[3]{2}-2)$） | 完全分歧 ($e=3, f=1$) |
| $p = 5$ | $(x - 3)(x^2 + 3x + 4)$ | $\mathfrak{p}_5 \mathfrak{q}_5$ | 部分分裂 ($f_1=1, f_2=2$) |
| $p = 7$ | 不可约（立方模 $7$ 只取 $0,\pm 1$） | $(7)$ | 惰性 ($e=1, f=3$) |

（顺带预告：到[第 18 章](./18-class-field-theory-chebotarev.md)你会看到，对 $p\equiv 1\pmod 3$，$p$ 完全分裂当且仅当 $p = x^2 + 27y^2$！）

---

## 3. 对偶格、不同理想与判别式定理

为什么 $K = \mathbb{Q}(\sqrt[3]{2})$ 恰好只在 $p = 2, 3$ 分歧，而这两个素数正是 $D_K = -2^2\cdot 3^3$ 的素因子？答案藏在迹配对的**对偶理想**里。

### 3.1 不同理想（Different）$\mathfrak{D}_{K/\mathbb{Q}}$

迹双线性型 $(x,y) \mapsto \mathrm{Tr}_{K/\mathbb{Q}}(xy)$ 在 $\mathbb{Q}$-空间 $K$ 上非退化。定义 $\mathcal{O}_K$ 的**余不同（对偶格）**为分式理想：

$$\mathcal{O}_K^\vee := \big\{x \in K \colon \mathrm{Tr}_{K/\mathbb{Q}}(x\mathcal{O}_K) \subseteq \mathbb{Z}\big\} \supseteq \mathcal{O}_K.$$

它的逆是一个**整理想**，称为 $K/\mathbb{Q}$ 的**不同理想（different）**：

$$\mathfrak{D}_{K/\mathbb{Q}} := (\mathcal{O}_K^\vee)^{-1} \subseteq \mathcal{O}_K.$$

（对一般扩张 $L/K$ 同理定义相对不同理想 $\mathfrak{D}_{L/K} := \big\{x\in L\colon \mathrm{Tr}_{L/K}(x\mathcal{O}_L)\subseteq\mathcal{O}_K\big\}^{-1}$。）

**两大核心公式**：
1. **范数即判别式**：取定 $\mathcal{O}_K$ 的 $\mathbb{Z}$-基 $\omega_1,\dots,\omega_n$ 与其迹对偶基 $\omega_1^\vee,\dots,\omega_n^\vee$（满足 $\mathrm{Tr}(\omega_i\omega_j^\vee)=\delta_{ij}$）。若 $\omega_i = \sum_j a_{ij}\omega_j^\vee$，两侧乘 $\omega_k$ 取迹得 $a_{ik} = \mathrm{Tr}(\omega_i\omega_k)$！故转换矩阵行列式恰为 $D_K = \det(\mathrm{Tr}(\omega_i\omega_k))$，即 $[\mathcal{O}_K^\vee \colon \mathcal{O}_K] = \lvert D_K\rvert$，从而

$$\boxed{\;N_{K/\mathbb{Q}}(\mathfrak{D}_{K/\mathbb{Q}}) = \lvert D_K\rvert.\;}$$

2. **单生环的显式导数公式**：若 $\mathcal{O}_K = \mathbb{Z}[\theta]$（极小多项式 $f(x)$），由欧拉插值公式 $\mathrm{Tr}_{K/\mathbb{Q}}\!\left(\frac{\theta^j}{f'(\theta)}\right) = \delta_{j, n-1}$（$0 \le j \le n-1$），直接看出 $\mathcal{O}_K^\vee = \frac{1}{f'(\theta)}\mathcal{O}_K$，故

$$\mathfrak{D}_{K/\mathbb{Q}} = \big(f'(\theta)\big).$$

（核验 $K = \mathbb{Q}(\sqrt[3]{2})$：$f'(x) = 3x^2$，故 $N(3(\sqrt[3]{2})^2) = 27\cdot 4 = 108 = \lvert D_K\rvert$，分毫不差！）

### 3.2 判别式定理与驯/野分歧指标

**定理（Dedekind 不同理想定理）**：素理想 $\mathfrak{p} \mid p\mathcal{O}_K$（分歧指数 $e = e(\mathfrak{p}/p)$）满足：
1. $\mathfrak{p} \mid \mathfrak{D}_{K/\mathbb{Q}} \iff e \ge 2$（即 $\mathfrak{p}$ 在 $K/\mathbb{Q}$ 中分歧）；
2. 若 $p \nmid e$（**驯分歧，tame ramification**），则精确有 $v_{\mathfrak{p}}(\mathfrak{D}_{K/\mathbb{Q}}) = e - 1$；
3. 若 $p \mid e$（**野分歧，wild ramification**），则严格有 $v_{\mathfrak{p}}(\mathfrak{D}_{K/\mathbb{Q}}) \ge e$。

**立即推论（判别式定理）**：对一切素数 $p$，

$$\boxed{\;p \text{ 在 } K/\mathbb{Q} \text{ 中分歧} \iff p \mid D_K.\;}$$

（因为 $p \mid D_K = N(\mathfrak{D}_{K/\mathbb{Q}}) \iff$ 存在 $\mathfrak{p} \mid p$ 使得 $\mathfrak{p} \mid \mathfrak{D}_{K/\mathbb{Q}}$！）特别地，**只有有限个素数在任意数域扩张中分歧**。

**回头验算 $K = \mathbb{Q}(\sqrt[3]{2})$**：
- $p = 2$：$e = 3$ 且 $2 \nmid 3$（驯分歧），公式预言 $v_{\mathfrak{p}_2}(\mathfrak{D}) = 3 - 1 = 2$，贡献 $2^2$ 到 $D_K$！
- $p = 3$：$e = 3$ 且 $3 \mid 3$（野分歧），公式预言 $v_{\mathfrak{p}_3}(\mathfrak{D}) \ge 3$；实际 $v_{\mathfrak{p}_3}(3(\sqrt[3]{2})^2) = 3$，贡献 $3^3$ 到 $D_K$！
乘积正是 $-2^2 \cdot 3^3 = -108$！

---

## 4. 局部域精细结构：Hensel 引理与高阶分歧群

为了放大观察单个素理想 $\mathfrak{p} \mid p$ 的微观分歧，我们将 $K$ 关于 $\mathfrak{p}$-进赋值完备化为**非阿基米德局部域** $K_{\mathfrak{p}}$（参考[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)）。其整数环 $\mathcal{O}$ 是一个**离散赋值环（DVR）**：主理想整环，有唯一极大理想 $\mathfrak{m} = (\pi)$（$\pi$ 称为**一致化元 / uniformizer**），剩余域 $k = \mathcal{O}/(\pi) \cong \mathbb{F}_{q}$ 是有限域（$q = p^f$）。

### 4.1 Hensel 引理的完整证明（$p$-进 Newton 迭代）

**定理（Hensel 引理）**：设 $K$ 是完备离散赋值域（归一化赋值 $v\colon K^\times \twoheadrightarrow \mathbb{Z}$），整数环为 $\mathcal{O}$，多项式 $f(x) \in \mathcal{O}[x]$。若存在近似根 $a_0 \in \mathcal{O}$ 使得

$$\boxed{\;v\big(f(a_0)\big) \gt 2\,v\big(f'(a_0)\big),\;}$$

则在 $\mathcal{O}$ 中存在**唯一**的真根 $a \in \mathcal{O}$ 满足 $f(a) = 0$ 且 $v(a - a_0) \gt v(f'(a_0))$。
（最常用的特例：$f(a_0) \equiv 0 \pmod{\pi}$ 且 $f'(a_0) \not\equiv 0 \pmod{\pi}$，此时 $v(f(a_0)) \ge 1 \gt 0 = 2v(f'(a_0))$。）

**完整证明（完全就是微积分里 Newton 法的超度量版！）**：

记 $m := v(f'(a_0)) \ge 0$，并令 $d := v(f(a_0)) - 2m \ge 1$。递归构造 Newton 序列：

$$a_{n+1} := a_n - \frac{f(a_n)}{f'(a_n)} \qquad (n = 0, 1, 2, \dots).$$

用数学归纳法证明以下三条对所有 $n \ge 0$ 同时成立：
1. $a_n \in \mathcal{O}$；
2. $v(f'(a_n)) = m$；
3. $v(f(a_n)) \ge 2m + 2^n d$（**二次收敛！**）。

基础步 $n=0$ 即假设本身。假设第 $n$ 步成立，令 $h_n := -\frac{f(a_n)}{f'(a_n)}$。则

$$v(h_n) = v(f(a_n)) - v(f'(a_n)) \ge (2m + 2^n d) - m = m + 2^n d \ge 1,$$

故 $h_n \in \mathcal{O}$ 从而 $a_{n+1} = a_n + h_n \in \mathcal{O}$。

由于 $f(x)\in\mathcal{O}[x]$，用形式泰勒展开（多项式展开中 $\frac{f^{(j)}(a_n)}{j!} \in \mathcal{O}$ 全是整系数，不需除阶乘！）分别看 $f$ 和 $f'$：
- $f'(a_{n+1}) = f'(a_n) + h_n \cdot (\text{某 }\mathcal{O}\text{ 中元素})$。因为 $v(h_n) \ge m + 2^n d \gt m = v(f'(a_n))$，由超度量等号原则得 **$v(f'(a_{n+1})) = m$**！
- $f(a_{n+1}) = \underbrace{f(a_n) + f'(a_n) h_n}_{=\,0} + h_n^2 \cdot (\text{某 }\mathcal{O}\text{ 中元素})$，故

$$v(f(a_{n+1})) \ge 2\,v(h_n) \ge 2(m + 2^n d) = 2m + 2^{n+1} d!$$

归纳完成！因 $v(a_{n+1} - a_n) = v(h_n) \to \infty$，在超度量完备域里 $\{a_n\}$ 自动是 Cauchy 列，收敛于唯一极限 $a \in \mathcal{O}$。取连续极限得 $f(a) = 0$，且 $v(a - a_0) = \min_n v(h_n) = v(h_0) \ge m + d \gt m$。

*唯一性*：若 $b \in \mathcal{O}$ 也满足 $f(b) = 0$ 且 $v(b - a_0) \gt m$，则 $v(b - a) \gt m$。展开 $0 = f(b) - f(a) = (b - a)\big(f'(a) + (b-a)g\big)$（$g\in\mathcal{O}$），因 $v(f'(a)) = m \lt v(b-a)$，括号内赋值仍为 $m \ne \infty$ 不为零，故 $b = a$！证毕。

**算例：展开 $\sqrt{-1} \in \mathbb{Q}_5$ 至 $\bmod\, 5^3$**
令 $f(x) = x^2 + 1$，取 $a_0 = 2$（$f(2)=5\equiv 0$, $f'(2)=4\not\equiv 0\pmod 5$）。执行 Newton 迭代（因二次收敛，仅 2 步就精确到 $\bmod\, 5^4$！）：
- $a_1 = 2 - \frac{5}{4} \pmod{5^2}$：因为 $4 \equiv -1 \pmod 5$，故 $a_1 \equiv 2 + 5 = 7 \pmod{25}$。验算 $7^2 + 1 = 50 = 2\cdot 5^2 \equiv 0\pmod{25}$！
- $a_2 = 7 - \frac{50}{14} \pmod{5^3}$：因 $14 \equiv 4 \equiv -1 \pmod 5$，故 $\frac{50}{14} \equiv -50 \pmod{125}$，于是 $a_2 \equiv 7 + 50 = 57 \pmod{125}$！
  5 进制展开：$57 = 2 + 1\cdot 5 + 2\cdot 5^2$（另一根为 $-57 \equiv 68 = 3 + 3\cdot 5 + 2\cdot 5^2 \pmod{125}$）。验算 $57^2 + 1 = 3250 = 26 \cdot 125 \equiv 0 \pmod{125}$！

### 4.2 局部域扩张三分与高阶分歧群过滤

设 $L/K$ 是特征 $0$ 非阿基米德局部域的有限 Galois 扩张，Galois 群 $G = \mathrm{Gal}(L/K)$，统一化元 $\pi_L \in \mathcal{O}_L$，剩余域扩张 $k_L / k_K$（特征 $p$）。对每个整数 $i \ge -1$，定义第 $i$ 阶**分歧群（ramification group）**：

$$\boxed{\;G_i := \big\{\sigma \in G \colon v_L\big(\sigma(x) - x\big) \ge i + 1 \text{ 对所有 } x \in \mathcal{O}_L\big\}.\;}$$

这是一条逐级收缩的**正规子群降链**（因为 $v_L$ 是 $G$-不变的）：

$$G = G_{-1} \supseteq G_0 \supseteq G_1 \supseteq G_2 \supseteq \cdots \supseteq G_M = \{1\}.$$

每个商群都有极其干净的结构：
1. **$G / G_0 \cong \mathrm{Gal}(k_L / k_K)$**：因为 $G_0 = \{\sigma\colon \sigma\text{ 作用在 }k_L\text{ 上为恒等}\}$ 正是**惯性群（inertia group）**！由于有限域扩张恒为循环扩张，商群 $G/G_0$ 是循环群，其固定域 $L^{G_0}$ 是最大**非分歧**子扩张（$e=1$，由单位根生成）。
2. **$G_0 / G_1 \hookrightarrow k_L^\times$（阶与 $p$ 互素）**：映射 $\sigma \mapsto \frac{\sigma(\pi_L)}{\pi_L} \bmod \pi_L$ 是群同态，核恰为 $G_1$！由于有限域乘法群 $k_L^\times$ 是循环群，它的任何子群都是**阶与 $p$ 互素的循环群**！固定域 $L^{G_1}$ 是最大**驯分歧**子扩张（由 $\pi_K^{1/e'}$ 根式生成，$p\nmid e'$）。
3. **$G_i / G_{i+1} \hookrightarrow (k_L, +)$（$i \ge 1$，初等阿贝尔 $p$-群）**：映射 $\sigma \mapsto \frac{\sigma(\pi_L) - \pi_L}{\pi_L^{i+1}} \bmod \pi_L$ 是群同态，核恰为 $G_{i+1}$！因此 $G_1$（称为**野惯性群**）是 $G_0$ 的**唯一 Sylow $p$-子群**！

**震撼推论**：局部域的任意有限 Galois 扩张都自然拆成三层高塔——

$$K \xrightarrow{\text{非分歧（循环）}} L^{G_0} \xrightarrow{\text{驯分歧（循环，}p\nmid e'\text{）}} L^{G_1} \xrightarrow{\text{野分歧（}p\text{-群）}} L.$$

因为每个 $p$-群都可解、循环群都阿贝尔，**任意非阿基米德局部域的有限 Galois 群恒为可解群！（与全局数域里 $A_5, S_5$ 随处可见形成鲜明对比！）**

（顺带一提，Hilbert 不同理想公式也用分歧群一行写出：$v_L(\mathfrak{D}_{L/K}) = \sum_{i=0}^\infty (\lvert G_i \rvert - 1)$！驯分歧时 $G_1 = \{1\}$ 只剩 $i=0$ 一项，立得 $\lvert G_0\rvert - 1 = e - 1$！）

---

## 5. 两大全局有限性定理的完整证明

[第 4s 章](./04s-minkowski-hermitian-lattices-determinant-ledger.md)建立了 Minkowski 凸体定理：$\mathbb{R}^N$ 中余体积为 $\mathrm{covol}(\Lambda)$ 的格 $\Lambda$，凡体积超过 $2^N \mathrm{covol}(\Lambda)$ 的中心对称凸体 $B$ 必含 $\Lambda$ 的非零格点。现在用它一举拿下全局代数数论的两座巅峰！

### 5.1 理想类群有限性与 Minkowski 常数

设 $[K\colon\mathbb{Q}] = n = r_1 + 2r_2$，判别式为 $D_K$。将 $K$ 嵌入 Minkowski 空间 $\mathbb{R}^{r_1}\times\mathbb{C}^{r_2} \cong \mathbb{R}^n$（[第 4s 章](./04s-minkowski-hermitian-lattices-determinant-ledger.md)）：对任意非零整理想 $\mathfrak{a}\subseteq\mathcal{O}_K$，其像是一个满秩格，余体积为

$$\mathrm{covol}(\mathfrak{a}) = 2^{-r_2}\,\sqrt{\lvert D_K\rvert}\, N(\mathfrak{a}).$$

选取八面体-圆柱凸体 $B_t := \big\{(x_1,\dots,x_{r_1}, z_1,\dots,z_{r_2}) \colon \sum_{i=1}^{r_1}\lvert x_i\rvert + 2\sum_{j=1}^{r_2}\lvert z_j\rvert \lt t\big\}$。它中心对称、凸，且体积精确为：

$$\mathrm{Vol}(B_t) = 2^{r_1} \left(\frac{\pi}{2}\right)^{r_2} \frac{t^n}{n!}.$$

令 $\mathrm{Vol}(B_t) \gt 2^n \mathrm{covol}(\mathfrak{a}) = 2^{r_1+r_2}\sqrt{\lvert D_K\rvert}\,N(\mathfrak{a})$，解出临界半径 $t$：

$$t^n \gt \frac{n!}{n^n} \cdot n^n \left(\frac{4}{\pi}\right)^{r_2} \sqrt{\lvert D_K\rvert}\, N(\mathfrak{a}).$$

由 Minkowski 凸体定理（在闭包边界紧性处理后），$\mathfrak{a}$ 中必含非零元素 $\alpha$ 落在 $\overline{B_t}$ 内。对 $\alpha$ 的坐标用 **AM–GM（算术-几何平均）不等式**：

$$\lvert N_{K/\mathbb{Q}}(\alpha) \rvert = \prod_{i=1}^{r_1} \lvert x_i \rvert \cdot \prod_{j=1}^{r_2} \lvert z_j \rvert^2 \le \left(\frac{\sum_{i=1}^{r_1}\lvert x_i\rvert + 2\sum_{j=1}^{r_2}\lvert z_j\rvert}{n}\right)^n \le \left(\frac{t}{n}\right)^n \le M_K\, N(\mathfrak{a}),$$

其中定义 **Minkowski 常数**：

$$\boxed{\;M_K := \frac{n!}{n^n} \left(\frac{4}{\pi}\right)^{r_2} \sqrt{\lvert D_K\rvert}.\;}$$

**定理（理想类群有限性）**：理想类群 $\operatorname{Cl}(K)$ 的**每个理想类**都包含一个范数 $N(\mathfrak{b}) \le M_K$ 的整理想 $\mathfrak{b}$！

*证明*：给定任意理想类 $C$，在逆类 $C^{-1}$ 中任取一个整理想 $\mathfrak{a}$。按上式取非零 $\alpha \in \mathfrak{a}$ 使 $\lvert N(\alpha)\rvert \le M_K N(\mathfrak{a})$。因为 $\alpha\in\mathfrak{a}$，主理想 $(\alpha)$ 可被 $\mathfrak{a}$ 整除，记整理想 $\mathfrak{b} := (\alpha)\mathfrak{a}^{-1} \subseteq \mathcal{O}_K$。它与 $\mathfrak{a}^{-1}$ 同类（即 $\mathfrak{b}\in C$），且范数为 $N(\mathfrak{b}) = \lvert N(\alpha)\rvert / N(\mathfrak{a}) \le M_K$！因范数 $\le M_K$ 的整理想只有有限个，**$\operatorname{Cl}(K)$ 必是有限群！**

**手算双杀！**

**算例 1：$K = \mathbb{Q}(\sqrt{-5})$**（$n=2, r_2=1, D_K = -20$）：

$$M_K = \frac{2}{4}\cdot\frac{4}{\pi}\cdot\sqrt{20} = \frac{2\sqrt{20}}{\pi} \approx 2.847 \lt 3.$$

故只需检查范数为 $2$ 的素理想！$x^2 + 5 \equiv (x+1)^2 \pmod 2$，得 $2\mathcal{O}_K = \mathfrak{p}_2^2$，其中 $\mathfrak{p}_2 = (2, 1+\sqrt{-5})$（范数 $2$）。是否存在元素 $a+b\sqrt{-5}$ 范数 $a^2+5b^2 = 2$？显然无整数解！故 $\mathfrak{p}_2$ 非主理想，但 $\mathfrak{p}_2^2 = (2)$ 为主理想，阶恰为 $2$！于是 $\operatorname{Cl}(\mathbb{Q}(\sqrt{-5})) \cong \mathbb{Z}/2\mathbb{Z}$，**$h(\mathbb{Q}(\sqrt{-5})) = 2$**！

**算例 2：$K = \mathbb{Q}(\sqrt{-23})$**（$d=-23\equiv 1\pmod 4$，故 $\mathcal{O}_K = \mathbb{Z}[\frac{1+\sqrt{-23}}{2}]$，$D_K = -23$）：

$$M_K = \frac{2}{\pi}\sqrt{23} \approx 3.053 \lt 4.$$

故只需检查范数 $\le 3$ 的素理想！极小多项式 $f(x) = x^2 - x + 6$：
- $p = 2$：$x^2 - x + 6 \equiv x(x-1) \pmod 2$，分裂成 $2\mathcal{O}_K = \mathfrak{p}_2 \overline{\mathfrak{p}_2}$，$\mathfrak{p}_2 = (2, \frac{1+\sqrt{-23}}{2})$；
- $p = 3$：$x^2 - x + 6 \equiv x(x-1) \pmod 3$，分裂成 $3\mathcal{O}_K = \mathfrak{p}_3 \overline{\mathfrak{p}_3}$。

检验主理想性：元素 $\frac{a+b\sqrt{-23}}{2}$ 的范数是 $\frac{a^2+23b^2}{4}$。要等于 $2$ 或 $3$ 即 $a^2+23b^2 = 8$ 或 $12$，均无整数解！故 $[\mathfrak{p}_2], [\mathfrak{p}_3] \ne 1$。再找一个关系：元素 $\frac{3+\sqrt{-23}}{2}$ 的范数为 $\frac{9+23}{4} = 8 = 2^3$！因为 $\frac{3+\sqrt{-23}}{2} \notin 2\mathcal{O}_K$，它不能被 $\mathfrak{p}_2\overline{\mathfrak{p}_2}$ 整除，故主理想 $\left(\frac{3+\sqrt{-23}}{2}\right)$ 只能等于 $\mathfrak{p}_2^3$ 或 $\overline{\mathfrak{p}_2}^3$！因此 $[\mathfrak{p}_2]$ 的阶**恰为 $3$**！同理 $[\mathfrak{p}_3]$ 也落在阶为 $3$ 的循环子群中（验算 $\frac{1+\sqrt{-23}}{2}$ 范数为 $6 = 2\cdot 3$，给出 $[\mathfrak{p}_2][\mathfrak{p}_3] = 1$ 或 $[\mathfrak{p}_2][\overline{\mathfrak{p}_3}]=1$，即 $[\mathfrak{p}_3] = [\mathfrak{p}_2]^{\pm 1}$！）。综上：$\operatorname{Cl}(\mathbb{Q}(\sqrt{-23})) \cong \mathbb{Z}/3\mathbb{Z}$，**$h(\mathbb{Q}(\sqrt{-23})) = 3$**！

### 5.2 Dirichlet 单位定理完整证明

接续[第 10 章](./10-elliptic-curves-bsd-conjecture.md)节 2.2 的对数嵌入 $\ell\colon \mathcal{O}_K^\times \to H \subset \mathbb{R}^{r_1+r_2}$：

$$\ell(u) := \big(\ln\lvert\sigma_1(u)\rvert, \dots, \ln\lvert\sigma_{r_1}(u)\rvert,\, 2\ln\lvert\tau_1(u)\rvert, \dots, 2\ln\lvert\tau_{r_2}(u)\rvert\big),$$

其中超平面 $H = \{(y_1,\dots,y_{r_1+r_2}) \colon \sum y_k = 0\}$ 维数为 $r := r_1 + r_2 - 1$。要证明 **$\mathcal{O}_K^\times \cong \mu(K) \times \mathbb{Z}^r$**，只需验证以下三步：

**第 1 步：$\ker\ell = \mu(K)$（有限循环群）且像 $\ell(\mathcal{O}_K^\times)$ 是 $H$ 中的离散子群。**
在 $\mathbb{R}^{r_1+r_2}$ 中任取有界盒子 $B = \{\lvert y_k \rvert \le C\}$。若 $\ell(u) \in B$，则 $u$ 的所有嵌入模长满足 $e^{-C} \le \lvert\sigma(u)\rvert \le e^C$。故 $u$ 的像落在 Minkowski 空间 $\mathbb{R}^n$ 的有界集内！由于 $\mathcal{O}_K$ 是 $\mathbb{R}^n$ 中的**离散格**，有界集与离散格之交**必为有限集**！
- 令 $C = 0$ 知 $\ker\ell$ 有限，即全是单位根 $\mu(K)$（域乘法群的有限子群必循环）；
- 任意有限 $C$ 知 $B \cap \ell(\mathcal{O}_K^\times)$ 有限，故像 $\ell(\mathcal{O}_K^\times)$ 必为离散子群，从而是秩 $\le r$ 的自由阿贝尔群 $\mathbb{Z}^{r'}$。

**第 2 步：对任意固定嵌入索引 $k_0 \in \{1,\dots,r_1+r_2\}$，存在单位 $u \in \mathcal{O}_K^\times$ 满足 $\ell(u)_{k_0} \gt 0$ 且其余坐标 $\ell(u)_k \lt 0$（$k \ne k_0$）。**
（用 Minkowski 凸体定理变出无数范数有界的整元素，再用鸽巢原理除出单位！）

任取正数 $c_1, \dots, c_{r_1+r_2} \gt 0$ 满足其乘积 $\prod_{i=1}^{r_1} c_i \prod_{j=1}^{r_2} c_{r_1+j}^2 = C_0$（其中 $C_0 := (2/\pi)^{r_2}\sqrt{\lvert D_K\rvert} + 1$ 保证中心对称凸柱体 $\lvert x_i\rvert \le c_i$, $\lvert z_j\rvert \le c_{r_1+j}$ 的体积 $2^{r_1}(2\pi)^{r_2} C_0$ 严格大于 $2^n \mathrm{covol}(\mathcal{O}_K)$）。

由 Minkowski 凸体定理，存在非零 $\alpha \in \mathcal{O}_K$ 落入该柱体，自动满足 $1 \le \lvert N(\alpha)\rvert \le C_0$！

**构造无限缩放序列**：现在固定 $k_0$，反复把其余坐标 $c_k$（$k\ne k_0$）缩小，同时放大 $c_{k_0}$ 以保持总乘积 $C_0$ 不变！得到一串非零元素 $\alpha_1, \alpha_2, \dots \in \mathcal{O}_K$：
- 所有 $\alpha_m$ 的范数均满足 $1 \le \lvert N(\alpha_m)\rvert \le C_0$；
- 每步都取新的 $c_k \lt \min_{j \lt m} \lvert\sigma_k(\alpha_j)\rvert$（$k \ne k_0$），强迫 $\lvert\sigma_k(\alpha_m)\rvert$ 严格递减。

由于范数在 $[1, C_0]$ 内的**主理想**只有有限个（每个理想范数 $\le C_0$ 的整理想有限），按鸽巢原理必存在 $m_1 \lt m_2$ 使得 $(\alpha_{m_1}) = (\alpha_{m_2})$！令 $u := \alpha_{m_2} / \alpha_{m_1}$：
- 因生成同一主理想，**$u \in \mathcal{O}_K^\times$ 是单位！**
- 对所有 $k \ne k_0$，有 $\lvert\sigma_k(u)\rvert = \frac{\lvert\sigma_k(\alpha_{m_2})\rvert}{\lvert\sigma_k(\alpha_{m_1})\rvert} \lt 1 \implies \ell(u)_k \lt 0$！
- 因所有坐标和为 $0$，必有 $\ell(u)_{k_0} = -\sum_{k\ne k_0} \ell(u)_k \gt 0$！

**第 3 步：线性无关（严格对角占优矩阵满秩！）**
用第 2 步对 $k = 1, \dots, r$（前 $r = r_1 + r_2 - 1$ 个坐标）各造出一个单位 $u_1, \dots, u_r \in \mathcal{O}_K^\times$，排成 $r \times r$ 矩阵 $A = \big(\ell(u_i)_j\big)_{1\le i,j\le r}$。矩阵 $A$ 满足两条神奇性质：
- 对角元全正：$a_{ii} \gt 0$；
- 非对角元全负：$a_{ij} \lt 0$（$i \ne j$）；
- 每一行之和**严格大于零**：$\sum_{j=1}^r a_{ij} = -\ell(u_i)_{r+1} \gt 0$！

**1 行反证法证 $\det A \ne 0$**：若存在非零实向量 $v = (v_1,\dots,v_r)$ 满足 $Av = 0$，取绝对值最大的坐标 $\lvert v_m \rvert = \max_j \lvert v_j \rvert \gt 0$（不妨设 $v_m \gt 0$）。看第 $m$ 行：

$$0 = a_{mm} v_m + \sum_{j \ne m} a_{mj} v_j \ge a_{mm} v_m + \sum_{j \ne m} a_{mj} v_m = v_m \sum_{j=1}^r a_{mj} \gt 0,$$

矛盾！（注意 $a_{mj} \lt 0$ 且 $v_j \le v_m$ 导致 $a_{mj}v_j \ge a_{mj}v_m$。）

故 $\ell(u_1),\dots,\ell(u_r)$ 线性无关！离散子群 $\ell(\mathcal{O}_K^\times) \subset H \cong \mathbb{R}^r$ 的秩既 $\le r$ 又 $\ge r$，必为满秩格 $\mathbb{Z}^r$！**Dirichlet 单位定理证毕！**

---

## 小结

- **Dedekind 整环**：Noether + 整闭 + 维数 $1$ 推出分式理想成群、非零理想唯一分解；Dedekind–Kummer 定理将素数分裂直接翻译成多项式模 $p$ 分解（只要 $p\nmid[\mathcal{O}_K\colon\mathbb{Z}[\theta]]$）。
- **不同理想与判别式**：$\mathfrak{D}_{K/\mathbb{Q}} = (\mathcal{O}_K^\vee)^{-1}$ 满足 $N(\mathfrak{D}_{K/\mathbb{Q}}) = \lvert D_K\rvert$，并精确探测分歧（$p$ 分歧 $\iff p\mid D_K$，驯分歧 $v_{\mathfrak{p}}(\mathfrak{D}) = e-1$、野分歧 $\ge e$）。
- **局部域**：Hensel 引理（超度量 Newton 迭代，二次收敛）是把模 $p$ 信息抬升到 $\mathbb{Q}_p$ 的万能钥匙；高阶分歧群过滤将任意局部 Galois 扩张切为“非分歧 → 驯分歧 → 野分歧”，证明局部 Galois 群恒可解。
- **两大全局有限性**：Minkowski 凸体定理给出类群有限性的显式上界 $M_K$（手算 $h(-5)=2, h(-23)=3$）与 Dirichlet 单位定理的完整三步证明。

---

## 自检问题

1. **用 Dedekind–Kummer 定理分解 $p = 2, 3, 5, 7, 11$ 在 $K = \mathbb{Q}(\sqrt[3]{2})$ 中的素理想，并验证 $p=5$ 与 $p=7$ 的范数关系 $\sum e_i f_i = 3$。**

<details markdown="1">
<summary>点击显示答案</summary>

已知 $\mathcal{O}_K = \mathbb{Z}[\sqrt[3]{2}]$，故 Dedekind–Kummer 定理对所有素数 $p$ 适用，只需分解 $f(x) = x^3 - 2 \pmod p$：
- $p = 2$：$x^3 - 2 \equiv x^3$，得 $(2) = (2, \sqrt[3]{2})^3 = (\sqrt[3]{2})^3$，$e=3, f=1$；
- $p = 3$：$x^3 - 2 \equiv x^3 + 1 \equiv (x+1)^3 \equiv (x-2)^3$，得 $(3) = (3, \sqrt[3]{2}+1)^3$，$e=3, f=1$；
- $p = 5$：尝试根 $x=3$，$27 - 2 = 25 \equiv 0\pmod 5$，做长除法得 $x^3 - 2 \equiv (x-3)(x^2+3x+4)\pmod 5$。检查 $x^2+3x+4$ 判别式 $9-16=-7\equiv 3\pmod 5$ 非平方，不可约！故 $(5) = \mathfrak{p}_5\mathfrak{q}_5$，$e_1=e_2=1, f_1=1, f_2=2$，$1\cdot 1 + 1\cdot 2 = 3$；
- $p = 7$：计算 $x^3 \bmod 7$ 只取 $\{0, 1, 6\}$，不包含 $2$，故无一次因子从而不可约！$(7)$ 惰性，$e=1, f=3$，$1\cdot 3 = 3$；
- $p = 11$：尝试根 $x=7$，$7^3 - 2 = 341 = 31\cdot 11 \equiv 0\pmod{11}$，$x^3 - 2 \equiv (x-7)(x^2+7x+5)\pmod{11}$。判别式 $49-20=29\equiv 7\pmod{11}$（$11$ 的二次剩余为 $1,4,9,5,3$，不含 $7$），不可约！故 $(11) = \mathfrak{p}_{11}\mathfrak{q}_{11}$，$f_1=1, f_2=2$。

</details>

2. **验证单生环 $\mathcal{O}_K = \mathbb{Z}[\theta]$ 的极小多项式导数公式：为什么对 $K = \mathbb{Q}(\sqrt{d})$（$d\equiv 1\pmod 4$）用 $\theta = \frac{1+\sqrt{d}}{2}$ 给出 $D_K = d$，而用 $\sqrt{d}$ 则错出 $4d$？**

<details markdown="1">
<summary>点击显示答案</summary>

- 当 $d \equiv 1 \pmod 4$ 时，真正整环是 $\mathcal{O}_K = \mathbb{Z}[\theta]$（$\theta = \frac{1+\sqrt{d}}{2}$），极小多项式 $f(x) = x^2 - x + \frac{1-d}{4}$，导数 $f'(x) = 2x - 1$。代入得 $f'(\theta) = \sqrt{d}$，故 $\mathfrak{D}_{K/\mathbb{Q}} = (\sqrt{d})$，判别式大小 $N(\sqrt{d}) = \lvert -d \rvert = \lvert d\rvert$（且符号为 $\mathrm{disc}(f) = 1 - 4\cdot\frac{1-d}{4} = d$）。
- 若错误地用子环 $\mathbb{Z}[\sqrt{d}]$（指标 $[\mathcal{O}_K\colon\mathbb{Z}[\sqrt{d}]] = 2$），则 $g(x) = x^2 - d$，$g'(\sqrt{d}) = 2\sqrt{d}$，算出的 $4d = 2^2 D_K$ 正好多乘了指标平方 $[\mathcal{O}_K\colon\mathbb{Z}[\sqrt{d}]]^2 = 4$！这直观展示了一般恒等式 $\mathrm{disc}(\mathbb{Z}[\alpha]) = [\mathcal{O}_K\colon\mathbb{Z}[\alpha]]^2 D_K$。

</details>

3. **用 Hensel 引理证明：对奇素数 $p$，$1 + 8\mathbb{Z}_2$ 中的每个元素都是 $\mathbb{Z}_2$ 中的平方数（即 $\mathbb{Q}_2$ 里 $\sqrt{17}$ 存在！），并用 Newton 迭代算出 $\sqrt{17} \pmod{2^5}$。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $u \in 1 + 8\mathbb{Z}_2$，令 $f(x) = x^2 - u \in \mathbb{Z}_2[x]$，取 $a_0 = 1$。计算 $2$-进赋值：
- $f(1) = 1 - u \in 8\mathbb{Z}_2 \implies v_2(f(1)) \ge 3$；
- $f'(1) = 2 \implies v_2(f'(1)) = 1$。

检验 Hensel 严格不等式：$v_2(f(1)) \ge 3 \gt 2 = 2\,v_2(f'(1))$！成立！因此 $\mathbb{Z}_2$ 中存在唯一根 $a \equiv 1 \pmod 4$ 满足 $a^2 = u$！

以 $u = 17$ 为例，从 $a_0 = 1$ 开始 Newton 迭代：
- $a_1 = 1 - \frac{1 - 17}{2} = 1 + 8 = 9$。验算 $9^2 - 17 = 64 = 2^6 \equiv 0 \pmod{2^5}$！（一次迭代就直接精确到 $\bmod\, 2^6$！因为在 $2$-进下 $m=1, d=2$，第一步后 $v_2(f(a_1)) \ge 2m + 2d = 2 + 4 = 6$！）

故 $\sqrt{17} \equiv 9 \pmod{32}$（另一根为 $-9 \equiv 23 \pmod{32}$）。

</details>

4. **用 Minkowski 常数证明二次虚域 $K = \mathbb{Q}(\sqrt{-163})$ 之前的 $\mathbb{Q}(\sqrt{-11})$ 与 $\mathbb{Q}(\sqrt{-19})$ 的类数均为 $1$，并手算 $\mathbb{Q}(\sqrt{-26})$ 的类数为 $6$ 或验证 $\mathbb{Q}(\sqrt{-14})$ 的类数为 $4$。**

<details markdown="1">
<summary>点击显示答案</summary>

- **$K = \mathbb{Q}(\sqrt{-11})$**：$-11\equiv 1\pmod 4$，故 $D_K = -11$，$M_K = \frac{2}{\pi}\sqrt{11} \approx 2.11 \lt 3$。只需查 $p=2$：$x^2 - x + 3 \equiv x^2 + x + 1 \pmod 2$ 不可约（惰性，范数 $4 \gt M_K$）。故无范数 $\le M_K$ 的非平凡素理想，$h(-11) = 1$！
- **$K = \mathbb{Q}(\sqrt{-19})$**：$D_K = -19$，$M_K = \frac{2}{\pi}\sqrt{19} \approx 2.77 \lt 3$。只需查 $p=2$：$x^2 - x + 5 \equiv x^2 + x + 1 \pmod 2$ 同样不可约！故 $h(-19) = 1$！
- **$K = \mathbb{Q}(\sqrt{-14})$**：$-14\equiv 2\pmod 4$，故 $\mathcal{O}_K = \mathbb{Z}[\sqrt{-14}]$，$D_K = -56$，$M_K = \frac{2}{\pi}\sqrt{56} \approx 4.76 \lt 5$。只需查 $p = 2, 3$：
  - $p=2$：$x^2+14\equiv x^2$，$(2) = \mathfrak{p}_2^2$（$\mathfrak{p}_2=(2,\sqrt{-14})$）；
  - $p=3$：$x^2+14\equiv x^2-1\equiv (x-1)(x+1)$，$(3) = \mathfrak{p}_3\overline{\mathfrak{p}_3}$（$\mathfrak{p}_3=(3,1+\sqrt{-14})$）。
  看元素 $2+\sqrt{-14}$，范数 $4+14 = 18 = 2\cdot 3^2$！它不被 $3$ 整除，故 $(2+\sqrt{-14}) = \mathfrak{p}_2 \mathfrak{p}_3^2$（或 $\overline{\mathfrak{p}_3}^2$）。于是在类群里 $[\mathfrak{p}_3]^2 = [\mathfrak{p}_2]^{-1} = [\mathfrak{p}_2] \ne 1$（因 $a^2+14b^2=2$ 无解），且 $[\mathfrak{p}_3]^4 = [\mathfrak{p}_2]^2 = 1$！故 $\operatorname{Cl}(\mathbb{Q}(\sqrt{-14})) = \langle [\mathfrak{p}_3]\rangle \cong \mathbb{Z}/4\mathbb{Z}$，$h(-14) = 4$！

</details>

5. **在 Dirichlet 单位定理证明的第 2 步中，如果直接要求 $\lvert \sigma_k(\alpha_m) \rvert$ 越来越小并套用 Minkowski 定理，为什么非要经过“按主理想 $(\alpha_{m_1}) = (\alpha_{m_2})$ 鸽巢相除”这一步，而不能直接说 $\alpha_m$ 自己就是单位？**

<details markdown="1">
<summary>点击显示答案</summary>

Minkowski 凸体定理只能保证存在非零元素 $\alpha_m \in \mathcal{O}_K$ 满足 $1 \le \lvert N_{K/\mathbb{Q}}(\alpha_m) \rvert \le C_0$，它**无法**强制 $\lvert N(\alpha_m) \rvert = 1$（因为一般数域的 $C_0 = (2/\pi)^{r_2}\sqrt{\lvert D_K\rvert} + 1$ 远远大于 $1$！）。只有当 $\lvert N(\alpha)\rvert = 1$ 时 $\alpha$ 才是单位。

但是，由理想范数与唯一分解，范数落在有限区间 $[1, C_0]$ 内的**整理想总数有限**！所以虽然每个 $\alpha_m$ 本身不是单位，无穷序列 $\{(\alpha_m)\}$ 中必然存在两个不同下标 $m_1 \lt m_2$ 生成**完全相同的主理想** $(\alpha_{m_1}) = (\alpha_{m_2})$。一旦两主理想相等，它们的商 $u = \alpha_{m_2}/\alpha_{m_1}$ 自动同时满足 $u\in\mathcal{O}_K$ 与 $u^{-1}\in\mathcal{O}_K$，也就是范数精确为 $\pm 1$ 的真单位，同时所有 $k \ne k_0$ 的坐标因严格递减构造自动满足 $\lvert\sigma_k(u)\rvert \lt 1$！

</details>

---

## 参考

- J. Neukirch, *Algebraic Number Theory*, Springer GTM 322 (1999), Ch. I–II（Dedekind 整环、判别式/不同理想、Minkowski 与 Dirichlet 单位定理、局部域）。
- J.-P. Serre, *Local Fields*, Springer GTM 67 (1979), Ch. I–IV（离散赋值环、Hensel 引理、不同理想与高阶分歧群的权威经典）。
- D. A. Marcus, *Number Fields*, 2nd ed., Springer (2018), Ch. 3–5（非常适合做手算练习：Minkowski 常数、类群与单位计算）。
