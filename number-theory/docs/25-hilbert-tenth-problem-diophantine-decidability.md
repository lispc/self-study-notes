# 希尔伯特第十问题与丢番图可判定性：从 MRDP 定理到数域与有理数前沿

> **路线图位置**：数论与自守形式 · 第四篇（二次型、丢番图几何与可判定性）· 第 25 章
> **前置知识**：[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[第 17 章 代数数论深化：Dedekind 整环与 Dirichlet 单位定理](./17-dedekind-domains-ramification-local-fields.md)、[第 19 章 二次型与 Hasse–Minkowski 定理](./19-quadratic-forms-hasse-minkowski.md)、[第 20 章 丢番图逼近、超越数论与 Pell 方程](./20-diophantine-approximation-transcendence.md)、[第 22 章 椭圆曲线算术进阶](./22-elliptic-curves-arithmetic-advanced.md)、[第 24 章 丢番图几何进阶](./24-diophantine-geometry-brauer-manin-chabauty.md)。
> **学习目标**：理解**希尔伯特第十问题（H10）**的精确表述、丢番图集合与递归可枚举集合等价（**MRDP 定理**）为何立刻导出不可判定性；**掌握用参数化 Pell 方程 $x^2 - (a^2 - 1)y^2 = 1$ 编码指数级增长的完整算术证明**；理解如何通过“丢番图定义 $\mathbb{Z}$”与**椭圆曲线秩稳定性**将不可判定性推广到任意数域整数环 $\mathcal{O}_K$（含 2024–2025 年无条件突破）；掌握有理数域 $\mathbb{Q}$ 上 H10 至今悬而未决的深层障碍——**Mazur 拓扑猜想**与 **Koenigsmann 定理**（借助四元数代数与 Hilbert 符号全称定义 $\mathbb{Z}$）。

---

## 1. 一句话总结

**是否存在一台万能算法，判断任意整系数多项式方程有没有整数解？MRDP 定理（1970）给出了干脆的“不存在”——因为借助 Pell 方程的指数增长，整系数多项式竟然能模拟任何图灵机！半个世纪后，借助椭圆曲线秩稳定性与 2-Selmer 群，所有数域整数环 $\mathcal{O}_K$ 上的 H10 也在 2024–2025 年被无条件证伪；而一旦把“整数解”换成“有理数解”，$\mathbb{Q}$ 上的 H10 距离终局却只差一个量词（Koenigsmann 定理），至今仍是横亘在算术几何与逻辑交界处的顶级悬案。**

---

## 2. 希尔伯特第十问题、丢番图集与可计算性极简铺垫

### 2.1 问题陈述与两大初等归约

1900 年巴黎国际数学家大会上，David Hilbert 提出第 10 问题（H10）：

> **给定任意一个整系数多项式 $P(x_1, \dots, x_n) \in \mathbb{Z}[x_1, \dots, x_n]$，设计一个有限步骤的算法，判定方程 $P(x_1, \dots, x_n) = 0$ 是否存在整数解 $(x_1, \dots, x_n) \in \mathbb{Z}^n$。**

把“整数环 $\mathbb{Z}$”换成任意交换环 $R$，就得到该环上的希尔伯特第十问题 $\mathrm{H10}(R)$。在进入逻辑之前，先做两个只需中学/大学初等数论的归约：

**1. 方程组 $\longleftrightarrow$ 单方程**：在任何实序环（如 $\mathbb{Z}$ 或 $\mathbb{Q}$）上，联立方程组 $P_1 = 0,\; \dots,\; P_k = 0$ 有解，当且仅当单个方程

$$P_1^2 + P_2^2 + \dots + P_k^2 = 0$$

有解！因为实数平方和为零当且仅当每一项为零。（注：在 $\mathbb{C}$ 上不行，例如 $1^2 + i^2 = 0$。）

**2. 整数解 $\mathbb{Z}$ $\longleftrightarrow$ 自然数解 $\mathbb{N} = \{0, 1, 2, \dots\}$**：
- 若能判定 $\mathbb{Z}$ 解：由 **Lagrange 四平方和定理**，一个整数 $y \ge 0$ 当且仅当存在 $u_1, u_2, u_3, u_4 \in \mathbb{Z}$ 使 $y = u_1^2 + u_2^2 + u_3^2 + u_4^2$。所以 $P(y_1, \dots, y_n) = 0$ 有 $\mathbb{N}$ 解 $\iff P\bigl(\sum_{j=1}^4 u_{1j}^2, \dots, \sum_{j=1}^4 u_{nj}^2\bigr) = 0$ 有 $\mathbb{Z}$ 解！
- 若能判定 $\mathbb{N}$ 解：每个整数 $x \in \mathbb{Z}$ 都可写成两个自然数之差 $x = u - v$（$u, v \in \mathbb{N}$），故 $P(x_1, \dots, x_n) = 0$ 有 $\mathbb{Z}$ 解 $\iff P(u_1 - v_1, \dots, u_n - v_n) = 0$ 有 $\mathbb{N}$ 解！

因此**判定 $\mathrm{H10}(\mathbb{Z})$ 与判定 $\mathbb{N}$ 上的多方程联立有解完全等价**！

### 2.2 丢番图集、递归可枚举集与基本编码

**定义（丢番图集）**：称子集 $A \subseteq \mathbb{N}^m$ 是**丢番图集（Diophantine set）**，如果存在多项式 $P \in \mathbb{Z}[a_1, \dots, a_m, x_1, \dots, x_n]$ 使得对任意 $\vec{a} \in \mathbb{N}^m$，

$$\vec{a} \in A \iff \exists (x_1, \dots, x_n) \in \mathbb{N}^n,\quad P(\vec{a}, x_1, \dots, x_n) = 0.$$

（等价地，在数理逻辑中，丢番图集就是只用存在量词 $\exists$ 和多项式等式定义出来的集合。）

**定义（递归可枚举集，r.e.）**：称 $A \subseteq \mathbb{N}^m$ 是**递归可枚举（recursively enumerable, r.e.）**的，如果存在一台图灵机（程序），对每个输入 $\vec{a}$：当 $\vec{a} \in A$ 时程序**最终停机并输出“是”**；当 $\vec{a} \notin A$ 时程序可以永远运行不停止（只需“半判定”）。

两者之间的单向关系是**平凡**的：每个丢番图集都是 r.e. 集——因为我们只需把所有元组 $(x_1, \dots, x_n) \in \mathbb{N}^n$ 排成一队逐个代进 $P(\vec{a}, \vec{x})$ 里检验，一旦撞见 $0$ 就停机报“是”！

**反向猜想（MRDP 定理）**则惊世骇俗：*是否每一个 r.e. 集（即每一台图灵机的停机输入集！）都可以用一个多项式方程是否有解来精确刻画？*

一旦答案是肯定的，取著名的**停机集** $K := \{e \in \mathbb{N} : \text{第 } e \text{ 号程序在输入 } e \text{ 上停机}\}$——它是 r.e. 集但由对角线论证知**不可判定**（不存在能总在有限步回答 $e \in K?$ 的算法）——必存在一个固定整系数多项式 $P_K(e, x_1, \dots, x_n)$ 使

$$e \in K \iff \exists (x_1, \dots, x_n) \in \mathbb{N}^n,\quad P_K(e, x_1, \dots, x_n) = 0.$$

于是**若 $\mathrm{H10}(\mathbb{Z})$ 有算法可解，停机问题就可解，直接矛盾！**

为了搭建这座桥，先确认几个极其好用的丢番图闭包性质（变量全在 $\mathbb{N}$ 中）：

- **并与交**：若 $A$ 由 $P=0$ 定义、$B$ 由 $Q=0$ 定义，则 $A \cup B$ 由 $PQ = 0$ 定义，$A \cap B$ 由 $P^2 + Q^2 = 0$ 定义。
- **大小与整除**：$a \le b \iff \exists x,\, a + x = b$；$a \lt b \iff \exists x,\, a + x + 1 = b$；$a \mid b \iff \exists x,\, ax = b$。
- **同余**：$a \equiv b \pmod m \iff \exists x, y,\, (a - b = mx \;\lor\; b - a = my)$（写成 $(a-b-mx)(b-a-my)=0$ 即可）。
- **Gödel $\beta$-函数（无损序列压缩）**：任意有限长自然数序列 $(a_0, a_1, \dots, a_k)$ 都可以用**两个**自然数 $(c, d)$ 编码！定义 $\beta(c, d, i)$ 为 $c$ 除以 $m_i := 1 + (i + 1)d$ 的余数（即 $0 \le r \lt m_i$ 且 $c \equiv r \pmod{m_i}$，显然是丢番图关系）。只需选取 $d$ 是 $(k+1)!$ 的倍数且大于 $\max(a_0, \dots, a_k)$，则模数 $m_0, \dots, m_k$ **两两互素**（若素数 $p$ 同时整除 $m_i$ 与 $m_j$，则 $p \mid (j - i)d$；因 $1 \le j - i \le k \implies (j-i) \mid d$，若 $p \mid d$ 则 $p \mid (m_i - (i+1)d) = 1$ 矛盾；否则 $p \mid (j-i) \mid d$ 仍矛盾！），故由中国剩余定理必存在 $c \in \mathbb{N}$ 使 $\beta(c, d, i) = a_i$ 对所有 $0 \le i \le k$ 成立！（数值演算见自检题 3。）

---

## 3. MRDP 定理（1970）的数论心脏：Pell 方程编码指数增长

### 3.1 二十年接力路线图

把图灵机的执行过程（一连串状态与纸带整数的有限序列）译成丢番图方程，只差一个看似初等、却卡住全人类 20 年的障碍：**多项式生长速度是有限的，怎么用多项式方程表达指数函数 $z = x^y$？**

这段历史是 20 世纪逻辑与数论交汇的传奇接力：

1. **Martin Davis（1953）**证明了 Davis 范式：每个 r.e. 集都可以写成“一个**有界全称量词** $\forall y \le b$ + 一个丢番图方程”。
2. **Julia Robinson（1952）**证明了著名的 **J.R. 假说归约**：只要能找到**任意一个**具有指数级增长特征的丢番图关系 $R(u, v)$（满足：(i) 对所有 $(u, v) \in R$ 有 $v \le u^u$，(ii) 对任意常数 $k$ 存在 $(u, v) \in R$ 使 $v \gt u^k$），就立刻能用它把**指数函数 $c = b^n$**、阶乘 $n!$ 和二项式系数 $\binom{n}{k}$ 全部做成丢番图关系！
3. **Davis–Putnam–Robinson（1961）**攻克了有界全称量词消除，证明：*每个 r.e. 集都是“指数丢番图集”*（即允许变量出现在指数位置）。从此整个希尔伯特第十问题就只悬在 **J.R. 假说**这一根细丝上！
4. **Yuri Matiyasevich（1970，时年 22 岁）**利用 Fibonacci 数列 $F_{2n}$ 的整除性攻破了 J.R. 假说！后来 Julia Robinson 与 Matiyasevich 发现，用[第 20 章](./20-diophantine-approximation-transcendence.md)的**参数化 Pell 方程**替代 Fibonacci 数列，证明更加简明透明！

### 3.2 完整核心推导：用 Pell 方程 $x^2 - (a^2 - 1)y^2 = 1$ 造指数增长

取整数参数 $a \ge 2$，考察 Pell 方程

$$x^2 - (a^2 - 1) y^2 = 1 \qquad (x, y \in \mathbb{N}).$$

显然它的最小正整数解（实二次域基本单位）就是 $(x_1, y_1) = (a, 1)$！按[第 20 章](./20-diophantine-approximation-transcendence.md)，全部非负整数解由乘方给出：

$$x_n(a) + y_n(a)\sqrt{a^2 - 1} := \bigl(a + \sqrt{a^2 - 1}\bigr)^n \qquad (n = 0, 1, 2, \dots).$$

因为 $\bigl(a + \sqrt{a^2-1}\bigr)$ 与 $\bigl(a - \sqrt{a^2-1}\bigr)$ 是二次方程 $t^2 - 2at + 1 = 0$ 的两根，两序列满足完全相同的线性递推：

$$x_{n+1}(a) = 2a\, x_n(a) - x_{n-1}(a), \qquad y_{n+1}(a) = 2a\, y_n(a) - y_{n-1}(a),$$

初值为 $(x_0, y_0) = (1, 0)$ 和 $(x_1, y_1) = (a, 1)$。

下面证明这套序列令人惊叹的四大算术刚性性质（合起来就把**下标 $n$** 与**指数大小 $y_n(a)$** 锁成了一个纯丢番图关系！）：

**性质 1（指数增长双侧界）**：对所有 $a \ge 2$ 与 $n \ge 0$，

$$(2a - 1)^n \;\le\; y_{n+1}(a) \;\le\; (2a)^n.$$

*（归纳骨架：$y_1 = 1 = (2a-1)^0 = (2a)^0$；$y_2 = 2a$，故 $(2a-1)^1 \le y_2 \le (2a)^1$；归纳步中因 $y_n \ge y_{n-1}$，得 $y_{n+1} = 2a y_n - y_{n-1} \ge (2a-1)y_n \ge (2a-1)^n$，且 $y_{n+1} \le 2a y_n \le (2a)^n$。详细归纳见自检题 2。）*

**性质 2（下标读取窗口：模 $a - 1$ 线性刚性）**：对所有 $a \ge 2$ 与 $n \ge 0$，

$$y_n(a) \equiv n \pmod{a - 1}.$$

*（理由：在递推式 $y_{n+1} = 2a y_n - y_{n-1}$ 中把 $a \equiv 1 \pmod{a - 1}$ 代入，立刻变成 $y_{n+1} \equiv 2y_n - y_{n-1} \pmod{a - 1}$，即一阶差分恒为 $y_1 - y_0 = 1$！)*

此外，对任意整数 $a, b \ge 2$ 还有**同余对齐引理**：若 $b \equiv a \pmod{M}$，则 $y_n(b) \equiv y_n(a) \pmod{M}$ 且 $x_n(b) \equiv x_n(a) \pmod{M}$。

**性质 3（整除刚性与平方步进引理）**：利用加法公式 $y_{m+n} = x_m y_n + y_m x_n$ 与 $\gcd(x_n, y_n) = 1$，可证两个核心整除律：一次整除律 $y_k(a) \mid y_n(a) \iff k \mid n$（若 $k \ge 1$），以及**平方整除“步进引理”（step-down lemma）**：

$$y_k(a)^2 \mid y_n(a) \iff k\, y_k(a) \mid n.$$

*（直觉：把 $n = mk$ 代入二项展开 $\bigl(x_k + y_k\sqrt{a^2-1}\bigr)^m = x_n + y_n\sqrt{a^2-1}$，取 $\sqrt{a^2-1}$ 的系数得到*

$$y_{mk}(a) = m\, x_k^{m-1} y_k + \binom{m}{3} x_k^{m-3} y_k^3 (a^2 - 1) + \cdots \equiv m\, x_k^{m-1} y_k \pmod{y_k^3}!$$

*因 $\gcd(x_k, y_k) = 1$，除以 $y_k$ 后知 $y_k \mid y_{mk}/y_k \iff y_k \mid m$，即 $k y_k \mid n$！)*

**性质 4（纯多项式锁定关系 $y = y_n(a)$）**：要想只用**多项式方程**声明“$y = y_n(a)$”（而不是某个别的 $y_m(a)$），只要联合下面几组纯丢番图约束（其中引入辅助大参数 $b$）：
1. $x^2 - (a^2 - 1)y^2 = 1$（保证 $y = y_m(a)$ 对**某个** $m$ 成立）；
2. 用另一个大参数 $b$ 满足 $u^2 - (b^2 - 1)v^2 = 1$，$b \equiv 1 \pmod{4y}$ 且 $b \equiv a \pmod{s}$（其中 $s$ 是 $y_k(a)^2$ 类型的巨大模数），利用性质 3 的平方整除律迫使 $v$ 恰好是 $y_m(b)$ 的整除窗口，再借性质 2 读出 $m \equiv v \equiv n \pmod{b - 1}$；
3. 因为我们人为把 $b$ 选得远大于 $m$ 与 $n$（通过把 $y$ 放在上限里），$m \equiv n \pmod{b - 1}$ 直接迫使 **$m = n$**！

由此得到里程碑式的结论：**三元关系 $y = y_n(a)$ 是丢番图关系！**再结合性质 1 的指数界 $(2a-1)^n \le y_{n+1}(a) \le (2a)^n$，J.R. 假说当场证破，进而立即用二项近似极限把**指数函数 $c = b^n$** 完整写进丢番图方程——最终完成 **MRDP 定理**的证明！

$$\boxed{\;A \subseteq \mathbb{N}^m \text{ 是丢番图集} \;\iff\; A \text{ 是递归可枚举集（r.e.）}\;}$$

### 3.3 震撼推论

- **素数集是多项式的正值集**：既然素数集显然是递归可枚举（甚至是可判定）的，由 MRDP 定理必存在整系数多项式 $P(x_1, \dots, x_n)$，使得当变量遍历 $\mathbb{N}^n$ 时，**$P$ 取到的全部正整数值恰好就是全体素数**！1976 年 Jones–Sato–Wada–Wiens 显式写出了一个 **26 变量 25 次**的整系数多项式（仅作理论奇迹，不适合用来找大素数）。
- **著名猜想的丢番图化身**：哥德巴赫猜想、孪生素数猜想、甚至黎曼猜想（通过有限步验证无零点程序的不停机性！），都可以严格等价地翻译成“某个具体的整系数多项式方程 $P(x_1, \dots, x_n) = 0$ 没有整数解”。
- **常见误区澄清**：$\mathrm{H10}(\mathbb{Z})$ 不可判定，说的是**不存在通用于所有方程的单一算法**；它**并不**阻止我们对单个具体方程（如费马大定理 $x^n + y^n = z^n$）证明有解或无解！

---

## 4. 换一个环：从 $\mathbb{R}, \mathbb{C}, \mathbb{Q}_p$ 到数域整数环 $\mathcal{O}_K$ 的大突破

### 4.1 不同数域/环上的可判定性全景图

| 环或域 $R$ | $\mathrm{H10}(R)$ 结论 | 核心理论 / 年份 |
| :---: | :---: | :--- |
| $\mathbb{C}$ | **可判定** | Hilbert 零点定理 + Chevalley 构筑集消元（本质是代数几何！） |
| $\mathbb{R}$ | **可判定** | Tarski–Seidenberg 实闭域量词消去定理（1948） |
| $\mathbb{Q}_p$ | **可判定** | Ax–Kochen–Ershov / Macintyre 量词消去（1965–1976） |
| $\mathbb{Z}$ | **不可判定** | MRDP 定理（1970，Pell 方程 / Fibonacci） |
| 数域整数环 $\mathcal{O}_K$ | **不可判定** | **2024–2025 年无条件彻底攻克！**（Koymans–Pagano；Alpöge–Bhargava–Ho–Shnidman） |
| 全局域 $\mathbb{F}_q[t]$ 与 $\mathbb{F}_q(t)$ | **不可判定** | Denef（1979）、Pheidas（1991）、Videla（1994） |
| 有理数域 $\mathbb{Q}$ | **至今开放！** | 受 Mazur 猜想约束；Koenigsmann（2016）证明 $\mathbb{Z}$ 在 $\mathbb{Q}$ 中 $\forall$-可定义 |

（关于为什么 $\mathbb{C}, \mathbb{R}, \mathbb{Q}_p$ 满足量词消去而属于“温顺几何”，以及 o-极小性与 Pila–Wilkie 定理如何反过来攻克 Manin–Mumford 与 André–Oort 等丢番图猜想，详见补充章[第 25s 章](./25s-model-theory-tame-geometry-diophantine.md)。）

### 4.2 核心归约原则（丢番图定义 $\mathbb{Z}$）与单位群瓶颈

要证明某个环 $R$（例如数域整数环 $\mathcal{O}_K$）上的 $\mathrm{H10}(R)$ 不可判定，最直接的思路就是**“在 $R$ 内部用丢番图方程把 $\mathbb{Z}$ 认出来”**！一旦存在 $P \in R[a, \vec{x}]$ 使

$$a \in \mathbb{Z} \iff \exists \vec{x} \in R^n,\quad P(a, \vec{x}) = 0,$$

那任何整系数方程 $Q(a_1, \dots, a_m) = 0$ 在 $\mathbb{Z}$ 中有解，就等价于联合系统 $Q(a_1, \dots, a_m) = 0 \;\land\; \bigwedge_i (a_i \in \mathbb{Z})$ 在 $R$ 中有解！把 MRDP 定理直接搬进 $R$，立刻得证 $\mathrm{H10}(R)$ 不可判定！

（顺带一提：若只要求证 $\mathrm{H10}(R)$ 不可判定，其实甚至不必定义出 $\mathbb{Z}$ 的集合本身，只需在 $R$ 上建一个**丢番图模型**，即用丢番图关系编码 $\mathbb{Z}$ 的加法与乘法即可。）

**为什么简单套用 Pell 方程在一般数域上卡住了？**

- 在**虚二次域** $\mathcal{O}_K$（如 $\mathbb{Z}[i]$）里，单位群 $\mathcal{O}_K^\times$ 是**有限**的！所以在 $\mathcal{O}_K$ 里解 Pell 方程 $x^2 - (a^2 - 1)y^2 = 1$ 的解群秩仍是 $1$，Denef（1975）顺利把 $\mathbb{Z}$ 在一切虚二次域整数环和实二次域整数环里定义出来！
- 但到了一般数域 $K$，由[第 17 章](./17-dedekind-domains-ramification-local-fields.md)的 **Dirichlet 单位定理**，单位群秩变为 $r_1 + r_2 - 1$！只要有两对以上非平凡独立单位，Pell 方程的解空间就成了高维自由阿贝尔群，里面混进了一大堆无法用“模 $a - 1$ 同余”筛掉的非有理整数分量！

### 4.3 椭圆曲线引擎：Poonen–Shlapentokh 秩稳定性与 Mazur–Rubin

1990–2000 年代，Denef、Lipshitz、Poonen、Cornelissen–Pheidas–Zahidi 与 Shlapentokh 完成了一个极其精彩的观念跃迁：**既然乘法群 $\mathbb{G}_m(\mathcal{O}_K) = \mathcal{O}_K^\times$ 的秩随数域 $K$ 膨胀得太快，为什么不把它换成一条在扩域上秩“冻结不变”的椭圆曲线 $E(K)$ 呢？**

**定理（Poonen 2002 / Shlapentokh 2008 秩稳定性归约）**：设 $L/K$ 是数域扩张。如果存在定义在 $K$ 上的椭圆曲线 $E/K$，满足**秩稳定性条件**：

$$\operatorname{rank} E(L) = \operatorname{rank} E(K) \gt 0,$$

那么 $\mathcal{O}_K$ 在 $\mathcal{O}_L$ 中是**丢番图可定义**的！特别地，若能对 $L/K$ 逐级取 $K = \mathbb{Q}$ 并找到满足 $\operatorname{rank} E(L) = \operatorname{rank} E(\mathbb{Q}) \gt 0$ 的椭圆曲线 $E/\mathbb{Q}$，则 $\mathbb{Z}$ 在 $\mathcal{O}_L$ 中是丢番图可定义的，从而 **$\mathrm{H10}(\mathcal{O}_L)$ 不可判定！**

为什么“秩保持不变且为正”就能把 $\mathbb{Z}$ 认出来？直觉非常美妙：
- 因为 $\operatorname{rank} E(L) = \operatorname{rank} E(\mathbb{Q}) \gt 0$，所以 $E(L)$ 与 $E(\mathbb{Q})$ 相差一个有限指标子群；
- 挑一个无限阶点 $P \in E(\mathbb{Q})$，由 $E(L)$ 的群加法与坐标分母（或 $\mathcal{O}_L$-整点上的倍点公式，衔接[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)），可以在 $L$ 的整数环中强行抓取沿着 $nP$（$n \in \mathbb{Z}$）线性增长的指标 $n$，如同在 Pell 方程里一样把一维离散的 $\mathbb{Z}$ 钉死出来！

2010 年，Barry Mazur 与 Karl Rubin 迈出巨步：利用[第 10 章](./10-elliptic-curves-bsd-conjecture.md)的 **2-Selmer 群**与二次扭转技术，他们证明——**如果假设所有数域上椭圆曲线的 $\text{Ш}(E/K)[2^\infty]$ 有限**，那么对任意数域扩张 $L/K$ 都存在满足秩稳定性的椭圆曲线，从而条件性地彻底解决了一切数域整数环 $\mathcal{O}_K$ 上的希尔伯特第十问题！

### 4.4 2024–2025 年的无条件彻底攻克

十几年后，最后那块“假设 $\text{Ш}$ 有限”的拐杖也被彻底踢掉了！

- **Peter Koymans 与 Carlo Pagano（2024 年 12 月）**：绕开 $\text{Ш}$ 有限性假设，直接利用精细控制的二次扭转族与 2-Selmer 群加性组合/代数构造（配合 Green–Tao 型素数分布思路），对任意数域 $K$ 构造出所需的秩稳定阿贝尔簇/椭圆曲线，**无条件证明了：对任意数域 $K$，$\mathrm{H10}(\mathcal{O}_K)$ 均不可判定！**
- **Levent Alpöge、Manjul Bhargava、Wei Ho 与 Ari Shnidman（2025 年 4 月）**：通过另一套完全独立的算术统计与几何构造路线，同样**无条件证明了所有数域整数环 $\mathcal{O}_K$ 上的 $\mathbb{Z}$ 存在性/不可判定性定理**（给出每个数域 $\mathcal{O}_K$ 中 $\mathbb{Z}$ 的丢番图定义或等价模型，彻底解决 $\mathrm{H10}(\mathcal{O}_K)$）！

从此，延续一百余年的“所有数域整数环上的希尔伯特第十问题”画上了历史性的句号！

---

## 5. 最后的堡垒：有理数域 $\mathbb{Q}$ 上的希尔伯特第十问题

### 5.1 为什么 $\mathbb{Q}$ 如此特殊？

与 $\mathbb{Z}$ 和一切 $\mathcal{O}_K$ 截然不同，在**有理数域 $\mathbb{Q}$** 上我们失去了所有最趁手的工具：
1. 每个非零元都可逆——再也没有“整除 $a \mid b$”和“素理想分解”；
2. $\mathbb{Q}$ 在实数轴 $\mathbb{R}$ 中**处处稠密**——再也无法用不等式或实区间把离散的 $\mathbb{Z}$ 切出来！

（顺带注意：在 $\mathbb{Q}$ 上“单方程 $\iff$ 方程组”依然成立，且判定仿射方程 $P(\vec{x}) = 0$ 有无 $\mathbb{Q}$ 解等价于判定对应射影簇有无在超平面外的 $\mathbb{Q}$-有理点。）

如果你想把 MRDP 定理照搬到 $\mathbb{Q}$ 上，最直接的幻想就是：*能不能在 $\mathbb{Q}$ 上用丢番图方程定义出 $\mathbb{Z}$？*

### 5.2 Mazur 拓扑猜想（1992）的强力封杀

1992 年，Barry Mazur 提出了一个极其优美、至今广受认可的拓扑猜想，它几乎宣判了“在 $\mathbb{Q}$ 中丢番图定义 $\mathbb{Z}$”的死刑：

**猜想（Mazur 拓扑猜想，1992）**：设 $V/\mathbb{Q}$ 是光滑代数簇。则有理点集 $V(\mathbb{Q})$ 在实流形 $V(\mathbb{R})$ 中的拓扑闭包 $\overline{V(\mathbb{Q})}$ 至多只有**有限多个连通分支**。

**为什么这立刻封杀 $\mathbb{Z}$ 在 $\mathbb{Q}$ 中的丢番图定义？**（4 行反证，细化见自检题 4）：

假设 $\mathbb{Z}$ 在 $\mathbb{Q}$ 中是丢番图集，即存在代数簇 $V \subseteq \mathbb{A}^{1+n}_{\mathbb{Q}}$ 使第一坐标投影满足 $\pi_1(V(\mathbb{Q})) = \mathbb{Z}$。因为 $\pi_1\colon V(\mathbb{R}) \to \mathbb{R}$ 连续，而 $\mathbb{Z}$ 在 $\mathbb{R}$ 中是**闭集**，故

$$\mathbb{Z} = \pi_1(V(\mathbb{Q})) \;\subseteq\; \pi_1\!\left(\overline{V(\mathbb{Q})}\right) \;\subseteq\; \overline{\pi_1(V(\mathbb{Q}))} = \overline{\mathbb{Z}} = \mathbb{Z},$$

即 $\pi_1\bigl(\overline{V(\mathbb{Q})}\bigr) = \mathbb{Z}$！但如果 Mazur 猜想为真（对奇异 $V$ 可将其分解为有限个光滑局部闭片处理），$\overline{V(\mathbb{Q})}$ 只有有限个连通分支；连续映射把每个连通分支映进 $\mathbb{R}$ 的连通子集，而 $\mathbb{Z}$ 的连通子集只有**单点**！于是 $\pi_1\bigl(\overline{V(\mathbb{Q})}\bigr)$ 只能是有限集，绝不可能是无限集 $\mathbb{Z}$！矛盾！

> 这意味着：若 $\mathrm{H10}(\mathbb{Q})$ 真如大多数数论学家相信的那样不可判定，那证明方法恐怕必须**绕开在 $\mathbb{Q}$ 中丢番图定义 $\mathbb{Z}$**（转而寻找某种巧妙的丢番图模型或全新的不可判定源头）！

### 5.3 Koenigsmann 定理（2016）：只差一个量词的距离！

在 Mazur 猜想看起来把大门焊死的时候，Jochen Koenigsmann 在 2016 年《Annals of Mathematics》上抛出了一个震撼全数学界的定理：

**定理（Koenigsmann, 2016）**：$\mathbb{Z}$ 在 $\mathbb{Q}$ 中是**全称可定义（$\forall$-definable）**的！等价地，它的补集 **$\mathbb{Q} \setminus \mathbb{Z}$ 在 $\mathbb{Q}$ 中是丢番图集（$\exists$-definable）**！

也就是说，存在一个整系数多项式 $P(t, x_1, \dots, x_n)$（Koenigsmann 证明可以做到 **$n = 418$ 个变量**！），使得对任意有理数 $t \in \mathbb{Q}$：

$$t \in \mathbb{Z} \iff \forall (x_1, \dots, x_n) \in \mathbb{Q}^n,\quad P(t, x_1, \dots, x_n) \ne 0!$$

（比较一下：MRDP 与 $\mathrm{H10}(\mathbb{Q})$ 需要的是前面的量词是 $\exists$ 且右边是 $= 0$；Koenigsmann 给出的恰好是它的对偶——前面是 $\forall$ 且右边是 $\ne 0$！）

**Koenigsmann 到底靠什么工具在稠密的 $\mathbb{Q}$ 里把 $\mathbb{Z}$ 精确“筛”了出来？答案无缝衔接[第 19 章](./19-quadratic-forms-hasse-minkowski.md)的 Hilbert 符号与 Hasse–Minkowski 定理！**

**1. 四元数代数与分歧素数集**：对任意 $a, b \in \mathbb{Q}^\times$，考虑四元数代数 $H_{a, b} = (a, b)_{\mathbb{Q}}$（基底 $1, i, j, ij$，满足 $i^2 = a,\; j^2 = b,\; ij = -ji$）。它的有限分歧素数集为

$$\Delta(a, b) := \{p \text{ 素数} : (a, b)_p = -1\}.$$

由 Hilbert 乘积公式，$\Delta(a, b)$ 是一个有限偶（若 $a, b$ 不同负）或有限奇素数集。

**2. Poonen 的半局部子环 $S_{a, b}$**：记所有在 $\Delta(a, b)$ 中每个素数 $p$ 处都非负估值的有理数构成的环为

$$S_{a, b} := \{x \in \mathbb{Q} : v_p(x) \ge 0,\; \forall p \in \Delta(a, b)\} = \bigcap_{p \in \Delta(a, b)} \mathbb{Z}_{(p)}.$$

2009 年 Bjorn Poonen 证明：借助四元数范数二次型

$$\operatorname{Nrd}(u_0 + u_1 i + u_2 j + u_3 ij) = u_0^2 - a u_1^2 - b u_2^2 + ab u_3^2$$

以及 **Hasse–Minkowski 定理**，**$S_{a, b}$ 本身在 $\mathbb{Q}$ 中竟然是纯存在（$\exists$）可定义的**！（具体地，定义 $T_{a,b} := \{x \in \mathbb{Q} : \exists u_0, u_1, u_2, u_3 \in \mathbb{Q},\; x^2 + ab = \operatorname{Nrd}(u)\}$ 类局部约束的集合，再做和与乘即可把 $S_{a, b}$ 用若干存在量词切出来！）

**3. 补集的并 vs 交（从 $\forall$ 切出 $\mathbb{Z}$）**：注意到每一个素数 $p$ 都出现在某个 $\Delta(a, b)$ 中（例如取 $a = -1$、$b = p$ 或自检题 5 的 $H_{-1, 3}$），因此全部半局部环的交集恰好就是整数环：

$$\mathbb{Z} = \bigcap_{a, b \in \mathbb{Q}^\times} S_{a, b}!$$

Koenigsmann 更进一步（利用对 $\mathbb{Q}$ 的“绝对 Jacobson 根”与更精巧的四元数补集刻画 $\mathbb{Q}\setminus S_{a, b}$ 的一致存在定义，即把 $t \notin \mathbb{Z}$ 写成 $\exists a, b \in \mathbb{Q}^\times,\; t \notin S_{a, b}$！），证明**$\mathbb{Q}\setminus \mathbb{Z}$ 是 $\mathbb{Q}$ 中的丢番图集**，于是它的补集 $\mathbb{Z}$ 是 $\forall$-可定义的！

至此，我们看到了数论与逻辑交界处最令人震撼的一幅风景画：
- $\mathbb{Z}$ 与全部 $\mathcal{O}_K$ 上的 H10 均已被攻破（不可判定）；
- $\mathbb{Q}$ 上只差“一个量词”（Koenigsmann 证明 $\mathbb{Z}$ 在 $\mathbb{Q}$ 中是 $\forall$-可定义的），却被 Mazur 拓扑猜想挡住了“换成 $\exists$”的直路！

---

## 小结

- **MRDP 定理（1970）**：通过 Lagrange 四平方和归约与 Gödel $\beta$-函数，再借助参数化 Pell 方程 $x^2 - (a^2 - 1)y^2 = 1$ 的四大刚性性质编码指数增长，证出“丢番图集 = 递归可枚举集”，从而由停机问题彻底否定 $\mathrm{H10}(\mathbb{Z})$。
- **数域整数环 $\mathcal{O}_K$**：高维单位群让 Pell 方程失控；改用**椭圆曲线秩稳定性** $\operatorname{rank} E(L) = \operatorname{rank} E(K) \gt 0$（Poonen–Shlapentokh），2010 年 Mazur–Rubin 条件性解决，2024–2025 年 Koymans–Pagano 与 Alpöge–Bhargava–Ho–Shnidman 两条独立路线彻底**无条件**证伪了所有 $\mathrm{H10}(\mathcal{O}_K)$！
- **有理数域 $\mathbb{Q}$**：至今未决。Mazur 拓扑猜想封杀了在 $\mathbb{Q}$ 中存在定义 $\mathbb{Z}$ 的企图；而 Koenigsmann（2016）借四元数代数、Hilbert 符号与 Hasse–Minkowski 定理证出 $\mathbb{Z}$ 在 $\mathbb{Q}$ 中是全称可定义的。

---

## 自检问题

1. **证明：(a) 如果存在一个判定 $\mathbb{Z}$ 上单方程 $P(\vec{x}) = 0$ 是否有整数解的算法，如何用它构造一个判定 $\mathbb{N}$ 上有限方程组 $Q_1(\vec{y}) = \dots = Q_k(\vec{y}) = 0$ 是否有自然数解的算法（反之亦然）？(b) 解释为什么合并单方程的技巧 $P_1^2 + P_2^2 = 0$ 在 $\mathbb{C}$ 上会彻底失效（给出反例）。**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 正向（假设可判定 $\mathbb{Z}$ 单方程 $\implies$ 可判定 $\mathbb{N}$ 方程组）**：给定 $\mathbb{N}$ 上 $m$ 个变量的方程组 $Q_1(y_1, \dots, y_m) = \dots = Q_k(y_1, \dots, y_m) = 0$。对每个变量 $y_i$ 引入四个整数新变量 $u_{i1}, u_{i2}, u_{i3}, u_{i4} \in \mathbb{Z}$，令 $s_i := u_{i1}^2 + u_{i2}^2 + u_{i3}^2 + u_{i4}^2$。构造单个 $4m$ 元整系数多项式

$$P(\vec{u}) := \sum_{j=1}^k Q_j(s_1, \dots, s_m)^2.$$

- 若原方程组有解 $(y_1, \dots, y_m) \in \mathbb{N}^m$，由 Lagrange 四平方和定理每个 $y_i$ 可写成 $s_i = \sum_{r=1}^4 u_{ir}^2$（$u_{ir} \in \mathbb{Z}$），此时每个 $Q_j(s_1, \dots, s_m) = 0$，故 $P(\vec{u}) = 0$ 有整数解。
- 反之，若 $P(\vec{u}) = 0$ 有整数解，因实数平方和为零必每一项皆零，故 $Q_j(s_1, \dots, s_m) = 0$ 对所有 $j$ 成立；而每个 $s_i$ 为平方和故 $s_i \in \mathbb{N}$，即 $(s_1, \dots, s_m)$ 是原方程组的自然数解！调用 $\mathbb{Z}$ 单方程判定算法即可判定原方程组。

**反向（假设可判定 $\mathbb{N}$ 方程组 $\implies$ 可判定 $\mathbb{Z}$ 单方程）**：给定 $P(x_1, \dots, x_n) = 0$，引入 $2n$ 个自然数变量 $u_1, v_1, \dots, u_n, v_n \in \mathbb{N}$，令 $x_i = u_i - v_i$。因每个整数都能写成两个非负整数之差（$x \ge 0$ 取 $(x, 0)$；$x \lt 0$ 取 $(0, -x)$），故 $P(\vec{x}) = 0$ 有 $\mathbb{Z}$ 解 $\iff$ 单方程组 $\{P(u_1 - v_1, \dots, u_n - v_n) = 0\}$ 有 $\mathbb{N}$ 解！

**(b) 为何在 $\mathbb{C}$ 上失效**：在 $\mathbb{C}$ 中平方和为零**不**推出每项为零！反例：$P_1 = 1,\; P_2 = x$。联立方程组 $P_1 = 0,\; P_2 = 0$ 显然无解；但合并后的单方程 $P_1^2 + P_2^2 = 1 + x^2 = 0$ 在 $\mathbb{C}$ 中有解 $x = \pm i$！$\square$

</details>

2. **对参数化 Pell 方程 $x^2 - (a^2 - 1)y^2 = 1$（$a \ge 2$），其非负解的 $y$ 分量满足 $y_0(a) = 0,\; y_1(a) = 1,\; y_{n+1}(a) = 2a\, y_n(a) - y_{n-1}(a)$。用数学归纳法严格证明对所有 $n \ge 0$ 成立：(a) $(2a - 1)^n \le y_{n+1}(a) \le (2a)^n$；(b) $y_n(a) \equiv n \pmod{a - 1}$。**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 指数双侧界（强归纳法）**：

- **基础步骤**：$n = 0$ 时 $y_1(a) = 1 = (2a - 1)^0 = (2a)^0$；$n = 1$ 时 $y_2(a) = 2a \cdot 1 - 0 = 2a$，明显有 $(2a - 1)^1 \le 2a \le (2a)^1$。
- **同时维护单调性 $y_{n+1}(a) \ge y_n(a) \ge 0$**：对 $n = 0$ 有 $1 \ge 0$。假设对所有 $k \le n$（$n \ge 1$）成立 $(2a - 1)^{k-1} \le y_k(a) \le (2a)^{k-1}$ 以及 $y_k(a) \ge y_{k-1}(a) \ge 0$。

先看下界：因 $y_n(a) \ge y_{n-1}(a)$，

$$y_{n+1}(a) = 2a\, y_n(a) - y_{n-1}(a) \ge (2a - 1)\, y_n(a) \ge (2a - 1)\cdot (2a - 1)^{n-1} = (2a - 1)^n.$$

（且因 $2a - 1 \ge 3 \gt 1$，这同时保证了 $y_{n+1}(a) \ge y_n(a) \ge 0$，单调性归纳闭合！）再看上界：因 $y_{n-1}(a) \ge 0$，

$$y_{n+1}(a) = 2a\, y_n(a) - y_{n-1}(a) \le 2a\, y_n(a) \le 2a \cdot (2a)^{n-1} = (2a)^n.$$

由数学归纳法，不等式对所有 $n \ge 0$ 成立！

**(b) 模 $a - 1$ 线性刚性**：

**基础步骤**：$n = 0$ 时 $y_0(a) = 0 \equiv 0 \pmod{a - 1}$；$n = 1$ 时 $y_1(a) = 1 \equiv 1 \pmod{a - 1}$。

**归纳步骤**：假设对 $n - 1$ 与 $n$ 成立 $y_{n-1}(a) \equiv n - 1$ 和 $y_n(a) \equiv n \pmod{a - 1}$。利用 $2a = 2(a - 1) + 2 \equiv 2 \pmod{a - 1}$，得

$$y_{n+1}(a) = 2a\, y_n(a) - y_{n-1}(a) \equiv 2n - (n - 1) = n + 1 \pmod{a - 1}.$$

归纳闭合，故 $y_n(a) \equiv n \pmod{a - 1}$ 对所有 $n \ge 0$ 成立！$\square$

</details>

3. **用 Gödel $\beta$-函数 $\beta(c, d, i) := c \bmod \bigl(1 + (i + 1)d\bigr)$（$i = 0, 1, 2$）编码有限序列 $(a_0, a_1, a_2) = (3, 1, 4)$。取 $d = 6$，请用中国剩余定理显式算出满足要求的最小正整数 $c$，并逐项验证模运算能准确还原出 $(3, 1, 4)$。**

<details markdown="1"><summary>点击显示答案</summary>

取 $d = 6$（注意 $6 = 3!$ 且大于 $\max(3, 1, 4) = 4$），三个模数为

$$m_0 = 1 + 1\cdot 6 = 7, \qquad m_1 = 1 + 2\cdot 6 = 13, \qquad m_2 = 1 + 3\cdot 6 = 19.$$

显然 $7, 13, 19$ 两两互素，且均严格大于对应的 $a_i$。总乘积为

$$M = 7 \times 13 \times 19 = 1729.$$

需解同余方程组：

$$c \equiv 3 \pmod 7, \qquad c \equiv 1 \pmod{13}, \qquad c \equiv 4 \pmod{19}.$$

按中国剩余定理标准公式 $c \equiv \sum_{i=0}^2 a_i M_i y_i \pmod M$（其中 $M_i = M/m_i$，$M_i y_i \equiv 1 \pmod{m_i}$）：

- $i = 0$：$M_0 = 13 \times 19 = 247 \equiv 2 \pmod 7$，逆元 $y_0 = 4$（因 $2 \times 4 = 8 \equiv 1 \pmod 7$），贡献项 $3 \times 247 \times 4 = 2964$。
- $i = 1$：$M_1 = 7 \times 19 = 133 \equiv 3 \pmod{13}$，逆元 $y_1 = 9$（因 $3 \times 9 = 27 \equiv 1 \pmod{13}$），贡献项 $1 \times 133 \times 9 = 1197$。
- $i = 2$：$M_2 = 7 \times 13 = 91 \equiv 15 \pmod{19}$，逆元 $y_2 = 14$（因 $15 \times 14 = 210 = 11 \times 19 + 1 \equiv 1 \pmod{19}$），贡献项 $4 \times 91 \times 14 = 5096$。

相加并对 $M = 1729$ 取余：

$$2964 + 1197 + 5096 = 9257 = 5 \times 1729 + 612 \implies c = 612.$$

**逐项回验**：
- $\beta(612, 6, 0) = 612 \bmod 7 = 3$（因为 $612 = 7 \times 87 + 3$）；
- $\beta(612, 6, 1) = 612 \bmod 13 = 1$（因为 $612 = 13 \times 47 + 1$）；
- $\beta(612, 6, 2) = 612 \bmod 19 = 4$（因为 $612 = 19 \times 32 + 4$）。

因此这对整数 $(c, d) = (612, 6)$ 无损编码了序列 $(3, 1, 4)$！$\square$

</details>

4. **假设 Mazur 拓扑猜想成立（任意光滑代数簇 $W/\mathbb{Q}$ 的实闭包 $\overline{W(\mathbb{Q})} \subseteq W(\mathbb{R})$ 只有有限个连通分支）。请写出完整严谨的证明：$\mathbb{Z}$ 在 $\mathbb{Q}$ 中不是丢番图集（请妥善处理定义簇 $V$ 可能存在奇点的情形）。**

<details markdown="1"><summary>点击显示答案</summary>

假设为了反证，$\mathbb{Z}$ 在 $\mathbb{Q}$ 中是丢番图集，则存在多项式 $P(t, x_1, \dots, x_n) \in \mathbb{Q}[t, x_1, \dots, x_n]$，使仿射代数集 $V := Z(P) \subseteq \mathbb{A}^{1+n}_{\mathbb{Q}}$ 在第一坐标投影 $\pi_1\colon \mathbb{A}^{1+n} \to \mathbb{A}^1$ 下满足

$$\pi_1\bigl(V(\mathbb{Q})\bigr) = \mathbb{Z}.$$

**处理可能存在的奇点**：$V$ 未必光滑。由于 $\operatorname{char}(\mathbb{Q}) = 0$，我们可以按维数对 $V$ 做有限光滑分层（无需重武器 Hironaka 奇点解消也行！反复取非空光滑开子簇 $W_1 = V_{\mathrm{sm}}$ 与维数严格更低的闭补集 $V_1 = V \setminus W_1$，由 Noether 性有限步终止），把 $V$ 拆成有限个互不相交的**光滑**局部闭子簇的并：

$$V = \bigsqcup_{j=1}^s W_j.$$

（注：Mazur 猜想对任意光滑簇——无论是否射影——陈述，若仅对光滑拟射影簇陈述则 $W_j$ 均满足；若需光滑射影簇，再由 Hironaka 奇点解消取真满态射即可。）

由此得到

$$\mathbb{Z} = \pi_1\bigl(V(\mathbb{Q})\bigr) = \bigcup_{j=1}^s \pi_1\bigl(W_j(\mathbb{Q})\bigr).$$

对于每一个 $j \in \{1, \dots, s\}$：

**1.** 因 $\pi_1(W_j(\mathbb{Q})) \subseteq \mathbb{Z}$ 且 $\mathbb{Z}$ 在 $\mathbb{R}$ 中是**闭集**，而 $\pi_1\colon W_j(\mathbb{R}) \to \mathbb{R}$ 是连续映射，有

$$\pi_1\!\left(\overline{W_j(\mathbb{Q})}\right) \;\subseteq\; \overline{\pi_1(W_j(\mathbb{Q}))} \;\subseteq\; \overline{\mathbb{Z}} = \mathbb{Z},$$

这里闭包 $\overline{W_j(\mathbb{Q})}$ 在 $W_j(\mathbb{R})$ 中取得。

**2.** 由 Mazur 猜想，$\overline{W_j(\mathbb{Q})} = \bigsqcup_{m=1}^{r_j} C_{j, m}$ 只有有限个连通分支 $C_{j, m}$。

**3.** 连续映射 $\pi_1$ 把每个连通集 $C_{j, m}$ 映为 $\mathbb{R}$ 中的连通子集，而该子集又被包含在离散空间 $\mathbb{Z}$ 中；但 $\mathbb{Z}$ 的非空连通子集只能是**单点集**！因此每个 $\pi_1(C_{j, m})$ 至多包含 $1$ 个元素！

于是

$$\lvert \pi_1(W_j(\mathbb{Q})) \rvert \le \bigl\lvert \pi_1\bigl(\overline{W_j(\mathbb{Q})}\bigr) \bigr\rvert \le r_j \lt \infty.$$

对有限个 $j = 1, \dots, s$ 求并，得 $\lvert \mathbb{Z} \rvert \le \sum_{j=1}^s r_j \lt \infty$，与 $\mathbb{Z}$ 是无限集矛盾！故在 Mazur 猜想下，$\mathbb{Z}$ 在 $\mathbb{Q}$ 中绝不是丢番图集。$\square$

</details>

5. **利用[第 19 章](./19-quadratic-forms-hasse-minkowski.md)的 Hilbert 符号显式公式，逐位计算四元数代数 $H_{-1, 3} = (-1, 3)_{\mathbb{Q}}$ 在 $\mathbb{Q}$ 的所有位 $v \le \infty$ 上的 Hilbert 符号 $(-1, 3)_v$，确定其分歧素数集 $\Delta(-1, 3)$ 并检验乘积公式；进而写出半局部子环 $S_{-1, 3}$ 并解释为何 $\bigcap_{a, b} S_{a, b} = \mathbb{Z}$。**

<details markdown="1"><summary>点击显示答案</summary>

逐位计算 $(-1, 3)_v$：

- **$v = \infty$**：$-1 \lt 0$ 且 $3 \gt 0$，并非两负，故 **$(-1, 3)_\infty = +1$**。
- **$p = 2$**：两数都是奇 $2$-进单位（$u = -1,\; v = 3$）。套用 $2$-进单位公式 $(-1, v)_2 = (-1)^{\frac{u-1}{2}\cdot\frac{v-1}{2}}$：因 $\frac{-1-1}{2} = -1$ 且 $\frac{3-1}{2} = 1$，乘积为 $-1$（奇数），故 **$(-1, 3)_2 = -1$**。
- **$p = 3$**：$v_3(-1) = 0$，$v_3(3) = 1$。套用奇素数公式得 **$(-1, 3)_3 = \left(\frac{-1}{3}\right) = (-1)^{(3-1)/2} = -1$**。
- **奇素数 $p \ge 5$**：$-1$ 和 $3$ 都是 $\mathbb{Z}_p^\times$ 中的单位，而奇素数处两单位的 Hilbert 符号恒为 $+1$，故 **$(-1, 3)_p = +1$**。

**检验乘积公式**：

$$\prod_{v \le \infty} (-1, 3)_v = (+1) \cdot (-1) \cdot (-1) \cdot \prod_{p \ge 5} (+1) = +1.$$

分歧素数集精确为 **$\Delta(-1, 3) = \{2, 3\}$**（恰好含 $2$ 个素数，为偶数！）。

对应的半局部子环为：

$$S_{-1, 3} = \{x \in \mathbb{Q} : v_2(x) \ge 0 \text{ 且 } v_3(x) \ge 0\} = \mathbb{Z}_{(2)} \cap \mathbb{Z}_{(3)},$$

即所有写成既约分数时分母不被 $2$ 和 $3$ 整除的有理数构成的环。

**为何 $\bigcap_{a, b \in \mathbb{Q}^\times} S_{a, b} = \mathbb{Z}$**：
- 首先每个 $S_{a, b}$ 都包含 $\mathbb{Z}$，故交集包含 $\mathbb{Z}$。
- 反之，对任意素数 $p$，只要能找到 $(a, b)$ 使 $p \in \Delta(a, b)$（对于 $p = 2$ 上面 $H_{-1, 3}$ 已做到；对于任意奇素数 $p$，只需取 $b = p$ 并选一个模 $p$ 二次非剩余整数 $a$，就有 $(a, p)_p = \left(\frac{a}{p}\right) = -1$，故 $p \in \Delta(a, p)$！），就必有 $\bigcap_{a, b} S_{a, b} \subseteq \mathbb{Z}_{(p)}$。
- 对一切素数 $p$ 求交即得 $\bigcap_{p} \mathbb{Z}_{(p)} = \mathbb{Z}$！这正是 Koenigsmann 定理中把全称量词 $\forall a, b$ 转译成“同时在每个素数处分母非负”从而切出 $\mathbb{Z}$ 的几何根基。$\square$

</details>

## 参考

- Y. V. Matiyasevich, *Hilbert's Tenth Problem*, MIT Press (1993)（最经典的 MRDP 定理与 Pell 方程全细节专著）.
- M. Davis, *Hilbert's tenth problem is unsolvable*, American Mathematical Monthly 80 (1973), 233–269（历史上最清晰可读的 MRDP 证明综述）.
- B. Poonen, *Hilbert's tenth problem over rings of number-theoretic interest*, Arizona Winter School notes (2003)（数域整数环、$\mathbb{Q}$ 与 Mazur 猜想的最佳入门讲义）.
- A. Shlapentokh, *Hilbert's Tenth Problem: Diophantine Classes and Extensions to Global Fields*, Cambridge University Press (2007).
- B. Mazur & K. Rubin, *Ranks of twists of elliptic curves and Hilbert's tenth problem*, Inventiones Mathematicae 181 (2010), 541–575.
- J. Koenigsmann, *Defining $\mathbb{Z}$ in $\mathbb{Q}$*, Annals of Mathematics 183 (2016), 73–93.
- P. Koymans & C. Pagano, *Hilbert's tenth problem via additive combinatorics*, arXiv:2412.01768 (2024)；L. Alpöge, M. Bhargava, W. Ho & A. Shnidman, *Integral points on twists of elliptic curves and Hilbert's tenth problem for rings of integers* (2025)（两条独立无条件攻克全部 $\mathrm{H10}(\mathcal{O}_K)$ 的里程碑预印本）.
