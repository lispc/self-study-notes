# $p$-进数、阿代尔环与 Tate 论文直觉

> **路线图位置**：数论与自守形式 · 第二部分 · 第 6 章
> **前置知识**：[第 2 章 解析延拓、完备化与函数方程](./02-analytic-continuation-functional-equation.md)、[第 3 章 Dirichlet 特征与 Dirichlet $L$-函数](./03-dirichlet-characters-and-l-functions.md)、[拓扑学第 1 章 点集拓扑与局部紧致群](../../topology/docs/01-point-set-topology.md)（Haar 测度直觉）
> **学习目标**：理解 Ostrowski 定理对 $\mathbb{Q}$ 上绝对值的完全分类；掌握 $p$-进数域 $\mathbb{Q}_p$、$p$-进整数环 $\mathbb{Z}_p$ 的超度量几何与 Hensel 引理；建立阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 与伊代尔群 $\mathbb{A}_{\mathbb{Q}}^\times$ 的严格图像；领会 Tate 论文如何用 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 上的傅里叶分析一次性导出 $\Lambda(s,\chi)$ 的解析延拓与函数方程。

---

## 1. 一句话总结

**实数域 $\mathbb{R}$ 只是有理数域 $\mathbb{Q}$ 按"大小"完备化得到的一个侧面；把所有素数 $p$ 对应的 "$p$-进完备化" $\mathbb{Q}_p$ 与 $\mathbb{R}$ 拼装进阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 后，黎曼 $\zeta$ 与 Dirichlet $L$-函数的欧拉乘积、$\Gamma$ 因子、解析延拓和函数方程，全部化为 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 上一次统一的 Poisson 求和。**

---

## 2. 为什么只用 $\mathbb{R}$ 丢掉了一半算术信息？

在微积分中，我们习以为常地把 $\mathbb{Q}$ 嵌入 $\mathbb{R}$，用寻常的绝对值 $\lvert x\rvert_\infty$ 来衡量两个有理数的"距离"：$\lvert 1001 - 1\rvert_\infty = 1000$ 很大，而 $\lvert \frac{1}{1000} - 0\rvert_\infty = 0.001$ 很小。

但在数论眼里，同余信息恰恰相反：对于素数 $p=5$，

$$1000 = 8 \cdot 5^3, \qquad 1001 - 1 \equiv 0 \pmod{5^3},$$

也就是说，$1001$ 和 $1$ 在"模 $5$ 的高次幂"意义下非常接近！反之，对方程

$$x^2 + 1 = 0$$

来说：
- 在 $\mathbb{R}$ 中它无解（无穷远处的几何障碍）；
- 在模 $3$ 下它无解（$0^2+1=1, (\pm 1)^2+1=2$），因此在 $3$-进世界无解；
- 在模 $5$ 下它有解 $x\equiv 2, 3\pmod 5$，而且正如我们马上要用 Hensel 引理证明的，它在 $5$-进数域 $\mathbb{Q}_5$ 中有精确的根 $\sqrt{-1} = 2 + 1\cdot 5 + 2\cdot 5^2 + 1\cdot 5^3 + \cdots$。

如果把每个"衡量距离的方式"称为 $\mathbb{Q}$ 的一个**位（place）**，那么 $\mathbb{R}$ 只是其中唯一的一个（无穷远位），而每个素数 $p$ 都给出一个同样重要的有限位 $\mathbb{Q}_p$。Hasse–Minkowski 定理就体现着这种"局部-全局"哲学：一个有理系数二次型在 $\mathbb{Q}$ 上有非平凡零点，当且仅当它在 $\mathbb{R}$ 以及**所有** $\mathbb{Q}_p$ 上都有非平凡零点。

---

## 3. 绝对值与 Ostrowski 定理

### 3.1 绝对值的公理与分类

设 $K$ 是域。一个函数 $\lvert\cdot\rvert\colon K \to \mathbb{R}_{\ge 0}$ 称为 $K$ 上的**绝对值（absolute value）**，如果满足：
1. **正定性**：$\lvert x\rvert = 0 \iff x = 0$；
2. **积性**：$\lvert xy\rvert = \lvert x\rvert\lvert y\rvert$；
3. **三角不等式**：$\lvert x+y\rvert \le \lvert x\rvert + \lvert y\rvert$。

若对所有 $x\neq 0$ 都有 $\lvert x\rvert = 1$，称其为**平凡绝对值**。两个绝对值 $\lvert\cdot\rvert_1, \lvert\cdot\rvert_2$ 称为**等价的**，如果它们诱导相同的度量拓扑，这等价于存在常数 $\alpha \gt 0$ 使得 $\lvert x\rvert_1 = \lvert x\rvert_2^\alpha$ 对一切 $x\in K$ 成立。

一个绝对值称为**非阿基米德的（non-Archimedean）**（或**超度量的**），如果它满足更强的**强三角不等式**：

$$\lvert x + y\rvert \le \max\bigl(\lvert x\rvert,\, \lvert y\rvert\bigr).$$

否则称为**阿基米德的**。

**引理**：$\lvert\cdot\rvert$ 是非阿基米德的，当且仅当集合 $\{\lvert n\cdot 1\rvert \colon n\in\mathbb{Z}\}$ 有界（等价地，$\lvert n\cdot 1\rvert \le 1$ 对一切 $n\in\mathbb{Z}$）。

*证明*：若满足强三角不等式，由 $\lvert 1\rvert = 1$ 和归纳法得 $\lvert n\rvert = \lvert 1+\cdots+1\rvert \le 1$。反之，若 $\lvert n\rvert \le C$ 对一切 $n\in\mathbb{Z}$ 成立，则对任意整数 $m\ge 1$，展开二项式：

$$\lvert x+y\rvert^m = \lvert(x+y)^m\rvert \le \sum_{k=0}^m \left\lvert\binom{m}{k}\right\rvert \lvert x\rvert^k \lvert y\rvert^{m-k} \le (m+1)C \cdot \max(\lvert x\rvert,\lvert y\rvert)^m.$$

两边开 $m$ 次方并令 $m\to\infty$，由于 $(m+1)^{1/m}C^{1/m}\to 1$，即得 $\lvert x+y\rvert \le \max(\lvert x\rvert,\lvert y\rvert)$。$\square$

### 3.2 $p$-进绝对值

固定素数 $p$。任何非零有理数 $x\in\mathbb{Q}^\times$ 都可以唯一写成 $x = p^k \frac{a}{b}$，其中 $k\in\mathbb{Z}$，$a,b\in\mathbb{Z}$ 且 $p\nmid ab$。定义 **$p$-进赋值** $v_p(x) = k$（并约定 $v_p(0) = +\infty$），以及 **$p$-进绝对值**：

$$\boxed{\;\lvert x\rvert_p = p^{-v_p(x)} \quad (x\neq 0), \qquad \lvert 0\rvert_p = 0.\;}$$

验证它是非阿基米德绝对值：
- $v_p(xy) = v_p(x)+v_p(y) \implies \lvert xy\rvert_p = \lvert x\rvert_p\lvert y\rvert_p$；
- 设 $v_p(x)\le v_p(y)$，写 $x=p^k\frac{a}{b}, y=p^\ell\frac{c}{d}$（$k\le\ell$），则 $x+y = p^k\frac{ad + p^{\ell-k}bc}{bd}$，分母不被 $p$ 整除，分子是整数，故 $v_p(x+y)\ge k = \min(v_p(x),v_p(y))$，即 $\lvert x+y\rvert_p \le \max(\lvert x\rvert_p,\lvert y\rvert_p)$。

注意 $p$ 越大，$\lvert p^k\rvert_p = p^{-k}$ 越**小**。它精准捕获了"被 $p$ 的高次幂整除就是接近 $0$"的直觉。

### 3.3 Ostrowski 定理（完整证明）

**定理（Ostrowski, 1916）**：$\mathbb{Q}$ 上每一个非平凡绝对值，要么等价于寻常的无穷远绝对值 $\lvert\cdot\rvert_\infty$，要么等价于某个素数 $p$ 的 $p$-进绝对值 $\lvert\cdot\rvert_p$。

*证明*：设 $\lvert\cdot\rvert$ 是 $\mathbb{Q}$ 上的非平凡绝对值。先注意 $\lvert -1\rvert^2 = \lvert 1\rvert = 1$，故 $\lvert -1\rvert = 1$，从而 $\lvert -x\rvert = \lvert x\rvert$。

**情形一（阿基米德）**：存在正整数 $n\ge 2$ 使得 $\lvert n\rvert \gt 1$。任取另一整数 $m\ge 2$，将 $m$ 的高次幂 $m^k$ 写成 $n$ 进制：

$$m^k = c_0 + c_1 n + \cdots + c_r n^r, \qquad 0\le c_j \le n-1,\quad c_r \neq 0.$$

这里 $n^r \le m^k$，即 $r \le k \frac{\log m}{\log n}$。由三角不等式 $\lvert c_j\rvert \le c_j \le n-1 \lt n$，得

$$\lvert m\rvert^k = \lvert m^k\rvert \le (r+1)\, n\, \lvert n\rvert^r \le \left(k\frac{\log m}{\log n}+1\right) n\, \lvert n\rvert^{k\frac{\log m}{\log n}}.$$

两边开 $k$ 次方并令 $k\to\infty$，得到 $\lvert m\rvert \le \lvert n\rvert^{\frac{\log m}{\log n}}$，两边取对数除以 $\log m$：

$$\frac{\log\lvert m\rvert}{\log m} \le \frac{\log\lvert n\rvert}{\log n}.$$

由于 $m,n$ 均是任意大于 $1$ 的整数且 $\lvert n\rvert\gt 1$ 推出 $\lvert m\rvert\gt 1$（若 $\lvert m\rvert\le 1$，对调 $m,n$ 将得 $\lvert n\rvert\le 1$，矛盾），所以对调 $m,n$ 得反方向不等式。因此比值 $\alpha := \frac{\log\lvert n\rvert}{\log n} \gt 0$ 与 $n$ 无关，于是对所有正整数 $m$ 有 $\lvert m\rvert = m^\alpha = \lvert m\rvert_\infty^\alpha$，进而由积性和 $\lvert -1\rvert=1$ 对所有 $x\in\mathbb{Q}$ 有 $\lvert x\rvert = \lvert x\rvert_\infty^\alpha$。

**情形二（非阿基米德）**：对一切整数 $n\ge 1$ 有 $\lvert n\rvert \le 1$。因为绝对值非平凡，必存在正整数 $n$ 使得 $\lvert n\rvert \lt 1$。取其中**最小**的整数 $p\ge 2$。它必为素数（若 $p=ab$ 且 $1\lt a,b\lt p$，则 $\lvert a\rvert=\lvert b\rvert=1$，矛盾）。

再取任意与 $p$ 不同的素数 $q$。由 Bézout 等式存在 $u,v\in\mathbb{Z}$ 使 $up+vq=1$。若 $\lvert q\rvert\lt 1$，则对充分大的 $k$ 可使 $\lvert p\rvert^k \lt \frac{1}{2}$ 且 $\lvert q\rvert^k \lt \frac{1}{2}$；但 $p^k$ 与 $q^k$ 仍互素，存在 $u',v'\in\mathbb{Z}$ 使 $u'p^k+v'q^k=1$，于是

$$1 = \lvert 1\rvert \le \max(\lvert u'\rvert\lvert p\rvert^k, \lvert v'\rvert\lvert q\rvert^k) \le \max(\lvert p\rvert^k, \lvert q\rvert^k) \lt \frac{1}{2},$$

矛盾！故对所有素数 $q\neq p$ 有 $\lvert q\rvert = 1$。定义 $\alpha := -\frac{\log\lvert p\rvert}{\log p} \gt 0$，则 $\lvert p\rvert = p^{-\alpha}$。由算术基本定理，对任意 $x\in\mathbb{Q}^\times$ 皆有 $\lvert x\rvert = \lvert x\rvert_p^\alpha$。$\square$

Ostrowski 定理给 $\mathbb{Q}$ 的全部非平凡位列了一张穷尽清单：

$$M_{\mathbb{Q}} = \{\infty\} \cup \{2, 3, 5, 7, 11, \dots\}.$$

---

## 4. $\mathbb{Q}_p$、$\mathbb{Z}_p$ 的完备化构造与超度量几何

### 4.1 完备化与 $p$-进整数环

正如 $\mathbb{R}$ 是 $\mathbb{Q}$ 关于 $\lvert\cdot\rvert_\infty$ 的 Cauchy 序列完备化，**$p$-进数域 $\mathbb{Q}_p$** 定义为 $\mathbb{Q}$ 关于度量 $d_p(x,y)=\lvert x-y\rvert_p$ 的完备化：

$$\mathbb{Q}_p = \{\text{关于 }\lvert\cdot\rvert_p\text{ 的 Cauchy 序列}\} \big/ \{\text{趋于 }0\text{ 的序列}\}.$$

绝对值 $\lvert\cdot\rvert_p$ 连续延拓到 $\mathbb{Q}_p$ 上，仍只取值于 $\{0\}\cup\{p^k\colon k\in\mathbb{Z}\}$ 并满足强三角不等式。定义闭单位球和开单位球：

$$\mathbb{Z}_p = \{x\in\mathbb{Q}_p \colon \lvert x\rvert_p \le 1\}, \qquad p\mathbb{Z}_p = \{x\in\mathbb{Q}_p \colon \lvert x\rvert_p \lt 1\} = \{x\in\mathbb{Q}_p \colon \lvert x\rvert_p \le p^{-1}\}.$$

由强三角不等式和积性，$\mathbb{Z}_p$ 是 $\mathbb{Q}_p$ 的子环（称为 **$p$-进整数环**），$p\mathbb{Z}_p$ 是其唯一的极大理想，单位群为 $\mathbb{Z}_p^\times = \{x\in\mathbb{Q}_p \colon \lvert x\rvert_p = 1\}$，剩余域 $\mathbb{Z}_p/p\mathbb{Z}_p \cong \mathbb{F}_p$。

### 4.2 超度量几何的四个奇异定理

强三角不等式赋予 $\mathbb{Q}_p$ 与欧氏空间截然不同的几何直觉：

1. **等腰三角形法则**：若 $\lvert x\rvert_p \neq \lvert y\rvert_p$，则 $\lvert x+y\rvert_p = \max(\lvert x\rvert_p, \lvert y\rvert_p)$。
   *证明*：不妨设 $\lvert x\rvert_p \gt \lvert y\rvert_p$。一方面 $\lvert x+y\rvert_p\le\lvert x\rvert_p$；另一方面 $\lvert x\rvert_p = \lvert(x+y)-y\rvert_p \le \max(\lvert x+y\rvert_p, \lvert y\rvert_p)$，因 $\lvert y\rvert_p\lt\lvert x\rvert_p$，右端必为 $\lvert x+y\rvert_p$。
2. **球内任意一点都是球心**：设闭球 $B(a,r)=\{x\in\mathbb{Q}_p\colon \lvert x-a\rvert_p\le r\}$。对任意 $b\in B(a,r)$，有 $B(b,r)=B(a,r)$。
   *证明*：若 $\lvert x-b\rvert_p\le r$，则 $\lvert x-a\rvert_p\le\max(\lvert x-b\rvert_p,\lvert b-a\rvert_p)\le r$；对称可得反向包含。
3. **两球要么不相交，要么互相包含**：若 $c\in B(a,r_1)\cap B(b,r_2)$ 且 $r_1\le r_2$，则由性质 2 得 $B(a,r_1)=B(c,r_1)\subseteq B(c,r_2)=B(b,r_2)$。
4. **每个球既开又闭（clopen）**：因 $\lvert x\rvert_p$ 的非零值是离散的 $p^k$，闭球 $B(a,p^k)$ 同时等于开球 $\{x\colon \lvert x-a\rvert_p \lt p^{k+1}\}$。因此 $\mathbb{Q}_p$ 是**完全不连通的**。

### 4.3 级数收敛与 $p$-进展开

在 $\mathbb{R}$ 中，调和级数 $\sum 1/n$ 发散尽管通项趋于 $0$。在 $\mathbb{Q}_p$ 中情况奇迹般地简化：

**命题**：无穷级数 $\sum_{n=0}^\infty a_n$ 在 $\mathbb{Q}_p$ 中收敛，**当且仅当** $\lim_{n\to\infty} \lvert a_n\rvert_p = 0$。

*证明*：记部分和 $S_N = \sum_{n=0}^N a_n$。因 $\mathbb{Q}_p$ 完备，级数收敛当且仅当 $\{S_N\}$ 是 Cauchy 序列。由强三角不等式，对 $M\gt N$ 有

$$\lvert S_M - S_N\rvert_p = \left\lvert\sum_{n=N+1}^M a_n\right\rvert_p \le \max_{N\lt n\le M} \lvert a_n\rvert_p.$$

故 $a_n\to 0$ 立即推出 $\{S_N\}$ 是 Cauchy 序列；必要性显然。$\square$

由此，每个非零 $x\in\mathbb{Q}_p$ 都有**唯一的 $p$-进展开**：

$$x = \sum_{n=v}^\infty a_n p^n, \qquad v = v_p(x)\in\mathbb{Z},\quad a_n\in\{0,1,\dots,p-1\},\quad a_v\neq 0.$$

它与实数的十进制展开正好相反：允许向**左**（高次幂 $p^n$）无限延伸，但向**右**（负次幂）只有有限项。

**算例 1**：在 $\mathbb{Q}_p$ 中计算 $-1$。等比级数 $\sum_{n=0}^\infty (p-1)p^n = \frac{p-1}{1-p} = -1$ 收敛（因为 $\lvert(p-1)p^n\rvert_p = p^{-n}\to 0$）。在 $\mathbb{Q}_5$ 中：

$$-1 = 4 + 4\cdot 5 + 4\cdot 5^2 + 4\cdot 5^3 + \cdots.$$

检验前几项：$4+20+100+500 = 624 = 5^4 - 1 \equiv -1 \pmod{5^4}$。

**算例 2**：在 $\mathbb{Q}_5$ 中求 $1/3$。注意 $1 - 3\cdot 2 = -5$，或者直接找 $3\cdot 2 = 6 \equiv 1\pmod 5$：$1/3 = 2 + 3\cdot 5 + 1\cdot 5^2 + 3\cdot 5^3 + \cdots$。验算：$3\times(2+15+25+375) = 3\times 417 = 1251 = 1 + 2\cdot 5^4 \equiv 1\pmod{5^4}$。

### 4.4 Hensel 引理与 $\sqrt{-1}\in\mathbb{Q}_5$

**定理（Hensel 引理）**：设 $f(X)\in\mathbb{Z}_p[X]$。如果存在 $x_0\in\mathbb{Z}_p$ 使得 $\lvert f(x_0)\rvert_p \lt \lvert f'(x_0)\rvert_p^2$（最常见的特例：$f(x_0)\equiv 0\pmod p$ 且 $f'(x_0)\not\equiv 0\pmod p$），则存在唯一的 $x\in\mathbb{Z}_p$ 满足 $f(x)=0$ 且 $\lvert x-x_0\rvert_p \le \lvert f(x_0)\rvert_p/\lvert f'(x_0)\rvert_p$。

*证明思路（牛顿迭代法）*：定义 $x_{n+1} = x_n - \frac{f(x_n)}{f'(x_n)}$。由 Taylor 展开，若 $f(x_n)\equiv 0\pmod{p^{k}}$ 且 $f'(x_n)\not\equiv 0\pmod p$，则 $\frac{f(x_n)}{f'(x_n)}\in p^k\mathbb{Z}_p$，平方项进入 $p^{2k}\mathbb{Z}_p$，因此

$$f(x_{n+1}) \equiv f(x_n) - f'(x_n)\frac{f(x_n)}{f'(x_n)} = 0 \pmod{p^{2k}}, \qquad f'(x_{n+1}) \equiv f'(x_n)\not\equiv 0 \pmod p.$$

收敛速度是二次的（精确位数每步翻倍）！因 $\mathbb{Z}_p$ 完备，极限 $x=\lim x_n\in\mathbb{Z}_p$ 满足 $f(x)=0$。

**实例：在 $\mathbb{Q}_5$ 中求 $\sqrt{-1}$**。取 $f(X) = X^2 + 1$，$f'(X) = 2X$。

- **初值**：$x_0 = 2$。此时 $f(2) = 5 \equiv 0 \pmod 5$，$f'(2) = 4 \not\equiv 0 \pmod 5$，满足 Hensel 条件。
- **模 $5^2 = 25$**：$x_1 \equiv 2 - \frac{5}{4} \equiv 2 - 5\cdot 4 = -18 \equiv 7 \pmod{25}$。
  验算：$7^2+1 = 50 = 2\cdot 5^2 \equiv 0 \pmod{25}$。
- **模 $5^3 = 125$**：$f(7)=50 = 2\cdot 25$，$f'(7)=14 \equiv 4\pmod 5$，其模 $5$ 逆元为 $4$。故

$$x_2 \equiv 7 - 25\cdot (2\cdot 4) = 7 - 200 \equiv 57 \pmod{125}.$$

验算：$57^2 + 1 = 3249 + 1 = 3250 = 26 \cdot 125 \equiv 0 \pmod{125}$。
- **模 $5^4 = 625$**：$f(57)=26\cdot 125 \equiv 1\cdot 125\pmod{625}$，$f'(57)=114\equiv 4\pmod 5$，逆元为 $4$。故

$$x_3 \equiv 57 - 125\cdot (1\cdot 4) = 57 - 500 \equiv 182 \pmod{625}.$$

验算：$182^2 + 1 = 33124 + 1 = 33125 = 53\cdot 625 \equiv 0 \pmod{625}$。

写成 $5$-进展开就是

$$\sqrt{-1} = 2 + 1\cdot 5 + 2\cdot 5^2 + 1\cdot 5^3 + \cdots \in \mathbb{Z}_5,$$

而另一个根是它的相反数 $-\sqrt{-1} = 3 + 3\cdot 5 + 2\cdot 5^2 + 3\cdot 5^3 + \cdots$。

### 4.5 紧致性与 Haar 测度

$\mathbb{Z}_p$ 可以写成有限离散环的逆极限 $\mathbb{Z}_p \cong \varprojlim_n \mathbb{Z}/p^n\mathbb{Z}$（每个 $x\in\mathbb{Z}_p$ 对应一列相容的同余类 $(x\bmod p^n)_{n\ge 1}$）。作为有限紧空间的闭子空间，由 Tychonoff 定理（或对角线论证），**$\mathbb{Z}_p$ 是紧致的**！而每个 $x\in\mathbb{Q}_p$ 都有紧致开邻域 $x+\mathbb{Z}_p$，所以 **$\mathbb{Q}_p$ 是局部紧致的**。

因此在局部紧致加法群 $\mathbb{Q}_p$ 上存在唯一的归一化 **Haar 测度** $\mathrm{d}x$，满足 $\mathrm{vol}(\mathbb{Z}_p) = 1$。由于 $\mathbb{Z}_p$ 是 $p^n$ 个互不相交的陪集 $a+p^n\mathbb{Z}_p$ 的并，每个陪集的测度必为

$$\mathrm{vol}(a + p^n\mathbb{Z}_p) = p^{-n},$$

一般地对任何可测集 $E$ 和 $c\in\mathbb{Q}_p^\times$，有伸缩公式 $\mathrm{vol}(cE) = \lvert c\rvert_p\,\mathrm{vol}(E)$。

同样，在乘法群 $\mathbb{Q}_p^\times$ 上，令

$$\mathrm{d}^\times x = \frac{1}{1 - p^{-1}}\frac{\mathrm{d}x}{\lvert x\rvert_p} = \frac{p}{p-1}\frac{\mathrm{d}x}{\lvert x\rvert_p}.$$

因 $\mathrm{d}(cx) = \lvert c\rvert_p\,\mathrm{d}x$ 与 $\lvert cx\rvert_p$ 恰好相消，$\mathrm{d}^\times x$ 是乘法不变的 Haar 测度。而且前方的归一化常数让单位球壳的体积恰好为 $1$：

$$\int_{\mathbb{Z}_p^\times} \mathrm{d}^\times x = \frac{p}{p-1}\int_{\mathbb{Z}_p\setminus p\mathbb{Z}_p} \mathrm{d}x = \frac{p}{p-1}\left(1 - \frac{1}{p}\right) = 1.$$

---

## 5. 乘积公式、阿代尔环 $\mathbb{A}_{\mathbb{Q}}$ 与伊代尔群 $\mathbb{A}_{\mathbb{Q}}^\times$

### 5.1 乘积公式

对任意非零有理数 $x\in\mathbb{Q}^\times$，只有有限个素数 $p$ 满足 $v_p(x)\neq 0$，因此下面的乘积其实是有限乘积，且恒等于 $1$：

$$\boxed{\;\prod_{v\in M_{\mathbb{Q}}} \lvert x\rvert_v = \lvert x\rvert_\infty \prod_p \lvert x\rvert_p = 1 \qquad (\forall\, x\in\mathbb{Q}^\times).\;}$$

*证明*：两侧都是乘法同态，只需在生成元 $x=-1$ 与素数 $x=q$ 上验证。对 $x=-1$ 所有因子都是 $1$；对 $x=q$，$\lvert q\rvert_\infty = q$，$\lvert q\rvert_q = q^{-1}$，其余 $\lvert q\rvert_p = 1$，乘积为 $q\cdot q^{-1} = 1$。$\square$

乘积公式表明：有理数的所有局部大小不是相互独立的，它们被一个全局守恒律紧紧锁在一起。

### 5.2 阿代尔环 $\mathbb{A}_{\mathbb{Q}}$（受限直积）

我们想把 $\mathbb{R}$ 和所有 $\mathbb{Q}_p$ 打包成一个环，并且仍保持**局部紧致性**（这样上面才有 Haar 测度和傅里叶分析）。注意普通的无限直积 $\prod_p \mathbb{Q}_p$ **不是**局部紧致的（因为无穷多个非紧致空间的直积没有紧致邻域）。解决之道是**受限直积（restricted direct product）**：

$$\boxed{\;\mathbb{A}_{\mathbb{Q}} = \mathbb{R} \times \sideset{}{'}\prod_p \mathbb{Q}_p := \Bigl\{(x_\infty, x_2, x_3, \dots) \in \mathbb{R}\times\prod_p \mathbb{Q}_p \;\colon\; x_p\in\mathbb{Z}_p \text{ 对几乎所有 } p\Bigr\}.\;}$$

"几乎所有"意指除了有限个素数之外的全部素数。$\mathbb{A}_{\mathbb{Q}}$ 上的加法和乘法逐分量定义。其拓扑由以下开集作为基生成：

$$U_\infty \times \prod_{p\in S} U_p \times \prod_{p\notin S} \mathbb{Z}_p,$$

其中 $S$ 遍历所有有限素数集，$U_v\subseteq\mathbb{Q}_v$ 为开集。由于 $\prod_{p\notin S}\mathbb{Z}_p$ 是紧空间直积，按 Tychonoff 定理仍紧致，因此 **$\mathbb{A}_{\mathbb{Q}}$ 是局部紧致拓扑环**！

它上面的归一化加性 Haar 测度是各局部测度的乘积 $\mathrm{d}x = \mathrm{d}x_\infty \prod_p \mathrm{d}x_p$（因为 $\mathrm{vol}(\mathbb{Z}_p)=1$，无限乘积在基本开集上实际是有限乘积）。

### 5.3 伊代尔群 $\mathbb{A}_{\mathbb{Q}}^\times$

$\mathbb{A}_{\mathbb{Q}}$ 的可逆元构成**伊代尔群（idele group）**，也就是 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$：

$$\mathbb{A}_{\mathbb{Q}}^\times = \mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}}) = \mathbb{R}^\times \times \sideset{}{'}\prod_p \mathbb{Q}_p^\times = \Bigl\{(x_v) \;\colon\; x_p\in\mathbb{Z}_p^\times \text{ 对几乎所有 } p\Bigr\}.$$

注意：伊代尔群的拓扑是相对于 $\mathbb{Z}_p^\times$ 的受限直积拓扑（**比**作为 $\mathbb{A}_{\mathbb{Q}}$ 子空间的拓扑更细，因为 $x\mapsto x^{-1}$ 必须连续，而子空间拓扑下它不连续）。伊代尔范数定义为

$$\lvert x\rvert_{\mathbb{A}} = \prod_{v\in M_{\mathbb{Q}}} \lvert x_v\rvert_v.$$

因为几乎所有 $x_p\in\mathbb{Z}_p^\times$，这仍是有限乘积，且是连续群同态 $\mathbb{A}_{\mathbb{Q}}^\times \to \mathbb{R}_{\gt 0}$。

### 5.4 $\mathbb{Q}\hookrightarrow\mathbb{A}_{\mathbb{Q}}$ 的离散性与商空间的紧致性

将每个 $q\in\mathbb{Q}$ 对角嵌入为 $(q, q, q, \dots)\in\mathbb{A}_{\mathbb{Q}}$（合法！因为 $q$ 的分母只有有限个素因子，对几乎所有 $p$ 都有 $q\in\mathbb{Z}_p$）。这恰好是经典关系 $\mathbb{Z}\hookrightarrow\mathbb{R}$ 的全面升级：

| 经典情形 | 阿代尔情形 |
| :--- | :--- |
| $\mathbb{Z} \hookrightarrow \mathbb{R}$ 离散子群 | $\mathbb{Q} \hookrightarrow \mathbb{A}_{\mathbb{Q}}$ 离散子群 |
| 基本域 $[0, 1]$ | 基本域 $[0,1] \times \prod_p \mathbb{Z}_p$ |
| 商群 $\mathbb{R}/\mathbb{Z} \cong S^1$ 紧致 | 商群 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 紧致 |
| $\mathbb{Z}\text{ 上的 }\pm 1$ 单位 | 乘积公式：$\lvert q\rvert_{\mathbb{A}} = 1$（$\forall\,q\in\mathbb{Q}^\times$） |

我们来给出这两条性质的简明完整证明：

1. **离散性**：取开邻域 $U = (-1,1) \times \prod_p \mathbb{Z}_p$。若 $q\in\mathbb{Q}\cap U$，则对所有素数 $p$ 有 $v_p(q)\ge 0$，故 $q\in\mathbb{Z}$；又 $\lvert q\rvert_\infty \lt 1$，故 $q = 0$。于是 $\mathbb{Q}\cap U = \{0\}$，说明 $\mathbb{Q}$ 是离散子群。
2. **商空间 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 紧致**：令 $F = [0,1]\times\prod_p\mathbb{Z}_p$。它明显是 $\mathbb{A}_{\mathbb{Q}}$ 的紧致子集。只需证明每个 $a=(a_v)\in\mathbb{A}_{\mathbb{Q}}$ 都能减去某个 $q\in\mathbb{Q}$ 落入 $F$。
   - 设 $S$ 是使 $a_p\notin\mathbb{Z}_p$ 的有限素数集。对每个 $p\in S$，取 $a_p$ 的 $p$-进展开的**负幂部分（小数部分）** $r_p = \sum_{n=v_p(a_p)}^{-1} c_{p,n} p^n \in \mathbb{Z}[1/p]$。它满足 $a_p - r_p \in \mathbb{Z}_p$，且对所有 $p'\neq p$ 有 $r_p \in \mathbb{Z}_{p'}$！
   - 令 $r = \sum_{p\in S} r_p \in \mathbb{Q}$。则对**所有**素数 $p$ 都有 $a_p - r \in \mathbb{Z}_p$。
   - 再取整数 $m = \lfloor a_\infty - r\rfloor \in \mathbb{Z}$，令 $q = r + m \in \mathbb{Q}$。则 $a_\infty - q \in [0,1)$，且因 $m\in\mathbb{Z}\subset\mathbb{Z}_p$，对所有素数 $p$ 仍有 $a_p - q \in \mathbb{Z}_p$！
   - 因此 $a - q \in F$。这表明连续投影 $F \to \mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 是满射，所以 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 紧致！$\square$

顺便一提，同一论证还给出了体积 $\mathrm{vol}(\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}) = \mathrm{vol}([0,1)\times\prod_p\mathbb{Z}_p) = 1$！

而乘法上，乘积公式确保 $\mathbb{Q}^\times$ 落在核 $\mathbb{A}_{\mathbb{Q}}^1 = \{x\in\mathbb{A}_{\mathbb{Q}}^\times \colon \lvert x\rvert_{\mathbb{A}} = 1\}$ 中，且商群 $\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^1$ 同样是**紧致的**（这实质上是算术中"类数有限 + Dirichlet 单位定理"的阿代尔打包版；对 $\mathbb{Q}$ 来说，$\mathbb{A}_{\mathbb{Q}}^1 = \mathbb{Q}^\times \cdot (\{\pm 1\}\times\prod_p\mathbb{Z}_p^\times)$）。

---

## 6. Tate 论文的核心直觉：一次 Poisson 求和统一函数方程

在第 2、3 章中，证明 $\zeta(s)$ 和 $L(s,\chi)$ 的函数方程需要把它们硬拆成无穷远 $\Gamma$-因子和有限素数欧拉乘积，分别做 $\theta$-函数变换后再手工拼装。1950 年，John Tate 在其博士论文中提出了一个革命性的视角：**不要拆开，直接在 $\mathbb{A}_{\mathbb{Q}}$ 上做傅里叶分析。**

### 6.1 标准加性特征 $\psi$ 与傅里叶变换

在每个局部域上定义非平凡连续加性特征 $\psi_v\colon \mathbb{Q}_v \to S^1$：
- $\psi_\infty(x) = e^{-2\pi i x}$；
- $\psi_p(x) = e^{2\pi i \{x\}_p}$，其中 $\{x\}_p = \sum_{n=v_p(x)}^{-1} a_n p^n \in \mathbb{Z}[1/p]$ 是 $x$ 的 $p$-进负幂部分（当 $x\in\mathbb{Z}_p$ 时 $\{x\}_p = 0$，故 $\psi_p\big|_{\mathbb{Z}_p} \equiv 1$）。

令 $\psi(x) = \prod_v \psi_v(x_v)$。由于 $x_p\in\mathbb{Z}_p$ 对几乎所有 $p$ 成立，这是有限乘积。检查它在 $\mathbb{Q}$ 上平凡：对任意 $q\in\mathbb{Q}$，$q - \sum_p \{q\}_p$ 在每个素数 $p$ 处都没有负幂，所以是一个整数 $\in\mathbb{Z}$！因此

$$\psi(q) = \exp\!\left(-2\pi i\Bigl(q - \sum_p \{q\}_p\Bigr)\right) = 1 \qquad (\forall\,q\in\mathbb{Q}).$$

于是 $\psi$ 下降为紧致群 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 上的特征！

局部傅里叶变换定义为 $\widehat{f_v}(y) = \int_{\mathbb{Q}_v} f_v(x)\psi_v(xy)\,\mathrm{d}x$。有两个令人欣喜的**自对偶测试函数**：

1. **无穷远位**：高斯函数 $f_\infty(x) = e^{-\pi x^2}$ 满足

$$\widehat{f_\infty}(y) = \int_{-\infty}^\infty e^{-\pi x^2 - 2\pi i xy}\,\mathrm{d}x = e^{-\pi y^2} = f_\infty(y).$$

2. **有限位 $p$**：整数环特征函数 $f_p(x) = \mathbf{1}_{\mathbb{Z}_p}(x)$ 满足

$$\widehat{f_p}(y) = \int_{\mathbb{Z}_p} \psi_p(xy)\,\mathrm{d}x = \begin{cases} 1, & y\in\mathbb{Z}_p\text{（此时 }\psi_p(xy)\equiv 1\text{）}, \\ 0, & y\notin\mathbb{Z}_p\text{（}\psi_p(\cdot y)\text{ 是 }\mathbb{Z}_p\text{ 上非平凡特征，积分为 }0\text{）} \end{cases} = \mathbf{1}_{\mathbb{Z}_p}(y).$$

因此全局 Schwartz–Bruhat 函数

$$f = f_\infty \otimes \bigotimes_p f_p = e^{-\pi x_\infty^2} \prod_p \mathbf{1}_{\mathbb{Z}_p}(x_p)$$

恰好满足全局自对偶：$\widehat{f} = f$！而且在 $\mathbb{A}_{\mathbb{Q}}$ 上成立**阿代尔 Poisson 求和公式**：

$$\boxed{\;\sum_{q\in\mathbb{Q}} f(qx) = \frac{1}{\lvert x\rvert_{\mathbb{A}}} \sum_{q\in\mathbb{Q}} \widehat{f}(q x^{-1}) \qquad (\forall\, x\in\mathbb{A}_{\mathbb{Q}}^\times).\;}$$

（这正是对函数 $y\mapsto f(yx)$ 在紧致群 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 上做 $\sum_{q\in\mathbb{Q}} g(q) = \sum_{q\in\mathbb{Q}} \widehat{g}(q)$ 的伸缩版，由于 $\mathrm{vol}(\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}})=1$，没有多余常数。）

### 6.2 局部 zeta 积分：自动吐出 $\Gamma$ 因子与欧拉因子

取一个幺正 **Hecke 特征**（即连续群同态）$\chi\colon \mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \to S^1$，它分解为 $\chi = \prod_v \chi_v$，且对几乎所有 $p$ 未分歧（即 $\chi_p\big|_{\mathbb{Z}_p^\times} \equiv 1$）。对每个位 $v$ 定义**局部 zeta 积分**：

$$Z_v(f_v, \chi_v, s) = \int_{\mathbb{Q}_v^\times} f_v(x)\,\chi_v(x)\,\lvert x\rvert_v^s\,\mathrm{d}^\times x.$$

立刻算两个最基本的情形（先取 $\chi = 1$）：

1. **无穷远位**（取 $\mathrm{d}^\times x = \frac{\mathrm{d}x}{\lvert x\rvert_\infty}$，$f_\infty(x)=e^{-\pi x^2}$）：

$$Z_\infty(f_\infty, 1, s) = \int_{-\infty}^\infty e^{-\pi x^2}\lvert x\rvert^{s-1}\,\mathrm{d}x = 2\int_0^\infty e^{-\pi x^2} x^{s-1}\,\mathrm{d}x.$$

作换元 $t = \pi x^2$（$\frac{\mathrm{d}x}{x} = \frac{\mathrm{d}t}{2t}$，$x^s = \pi^{-s/2} t^{s/2}$），得：

$$\boxed{\;Z_\infty(f_\infty, 1, s) = \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right) = L_\infty(s, 1).\;}$$

2. **有限位 $p$**（取 $f_p = \mathbf{1}_{\mathbb{Z}_p}$，对任意未分歧 $\chi_p$）：将 $\mathbb{Z}_p\setminus\{0\}$ 拆成互不相交的球壳 $\bigsqcup_{n=0}^\infty p^n\mathbb{Z}_p^\times$，利用 $\mathrm{vol}^\times(\mathbb{Z}_p^\times)=1$ 与 $\lvert p^n\rvert_p = p^{-n}$：

$$Z_p(\mathbf{1}_{\mathbb{Z}_p}, \chi_p, s) = \sum_{n=0}^\infty \int_{p^n\mathbb{Z}_p^\times} \chi_p(x)\lvert x\rvert_p^s\,\mathrm{d}^\times x = \sum_{n=0}^\infty \chi_p(p)^n p^{-ns}.$$

当 $\mathrm{Re}(s)\gt 0$ 时几何级数收敛（若 $\chi_p$ 幺正，则 $\lvert\chi_p(p)\rvert = 1$），得：

$$\boxed{\;Z_p(\mathbf{1}_{\mathbb{Z}_p}, \chi_p, s) = \frac{1}{1 - \chi_p(p) p^{-s}} = L_p(s, \chi_p).\;}$$

特别地，当 $\chi_p = 1$ 时它正好是黎曼 $\zeta$ 函数的第 $p$ 个欧拉因子 $(1 - p^{-s})^{-1}$！

于是，对全局测试函数 $f = e^{-\pi x_\infty^2}\otimes\bigotimes_p \mathbf{1}_{\mathbb{Z}_p}$ 和 $\chi = 1$，全局 zeta 积分在 $\mathrm{Re}(s)\gt 1$ 时把所有位一网打尽：

$$Z(f, 1, s) := \int_{\mathbb{A}_{\mathbb{Q}}^\times} f(x)\,\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x = \prod_v Z_v(f_v, 1, s) = \pi^{-s/2}\Gamma\!\left(\frac{s}{2}\right)\prod_p \frac{1}{1 - p^{-s}} = \Lambda(s)!$$

### 6.3 全局函数方程：五行推导

对于一般 Schwartz–Bruhat 函数 $f$ 和幺正 Hecke 特征 $\chi$，把 $\mathbb{A}_{\mathbb{Q}}^\times$ 拆为 $\lvert x\rvert_{\mathbb{A}}\ge 1$ 和 $\lvert x\rvert_{\mathbb{A}}\lt 1$ 两半：

$$Z(f,\chi,s) = \int_{\lvert x\rvert_{\mathbb{A}}\ge 1} f(x)\chi(x)\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x + \int_{\lvert x\rvert_{\mathbb{A}}\lt 1} f(x)\chi(x)\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x.$$

先对第一项按离散子群 $\mathbb{Q}^\times$ 折叠积分（用 $\chi(q)=1$ 和 $\lvert q\rvert_{\mathbb{A}}=1$）：

$$\int_{\lvert x\rvert_{\mathbb{A}}\ge 1} f(x)\chi(x)\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x = \int_{\substack{\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \\ \lvert x\rvert_{\mathbb{A}}\ge 1}} \left(\sum_{q\in\mathbb{Q}^\times} f(qx)\right) \chi(x)\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x.$$

第二项类似折叠，然后代入阿代尔 Poisson 求和 $\sum_{q\in\mathbb{Q}^\times} f(qx) = \lvert x\rvert_{\mathbb{A}}^{-1}\sum_{q\in\mathbb{Q}^\times}\widehat{f}(qx^{-1}) + \lvert x\rvert_{\mathbb{A}}^{-1}\widehat{f}(0) - f(0)$，并对第一部分作变量代换 $x\mapsto x^{-1}$（注意 $\chi(x^{-1})=\bar\chi(x)$，因为 $\chi$ 幺正）：

$$\begin{aligned}
Z(f,\chi,s) &= \int_{\substack{\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \\ \lvert x\rvert_{\mathbb{A}}\ge 1}} \left(\sum_{q\in\mathbb{Q}^\times} f(qx)\right) \chi(x)\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x \\
&\quad + \int_{\substack{\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \\ \lvert x\rvert_{\mathbb{A}}\ge 1}} \left(\sum_{q\in\mathbb{Q}^\times} \widehat{f}(qx)\right) \bar\chi(x)\lvert x\rvert_{\mathbb{A}}^{1-s}\,\mathrm{d}^\times x \\
&\quad + \int_{\substack{\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^\times \\ \lvert x\rvert_{\mathbb{A}}\lt 1}} \bigl(\widehat{f}(0)\lvert x\rvert_{\mathbb{A}}^{-1} - f(0)\bigr)\chi(x)\lvert x\rvert_{\mathbb{A}}^s\,\mathrm{d}^\times x.
\end{aligned}$$

前两项由于 $f,\widehat{f}$ 的快速衰减，对**所有** $s\in\mathbb{C}$ 绝对收敛（定义整函数），并且在 $(f,\chi,s) \leftrightarrow (\widehat{f},\bar\chi,1-s)$ 下**完全对称**！

第三项中，如果 $\chi\big|_{\mathbb{A}_{\mathbb{Q}}^1}$ 非平凡，在紧致群 $\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^1$ 上的特征积分为 $0$，所以第三项**恒等于 $0$**（整延拓！）；如果 $\chi = 1$（平凡特征），$\mathrm{vol}^\times(\mathbb{Q}^\times\backslash\mathbb{A}_{\mathbb{Q}}^1)=1$，积分 $\int_0^1 t^{s-1}\,\frac{\mathrm{d}t}{t} = \frac{1}{s-1}$ 与 $-\int_0^1 t^s\,\frac{\mathrm{d}t}{t} = -\frac{1}{s}$ 恰好吐出极点项 $\frac{\widehat{f}(0)}{s-1} - \frac{f(0)}{s}$，它在 $(f,s)\leftrightarrow(\widehat{f},1-s)$ 下同样**严格不变**！

于是我们一次性得到了 Tate 论文的主定理：

$$\boxed{\;Z(f, \chi, s) = Z(\widehat{f}, \bar\chi, 1-s).\;}$$

对 $\chi = 1$ 代入自对偶函数 $f = e^{-\pi x_\infty^2}\otimes\bigotimes_p\mathbf{1}_{\mathbb{Z}_p}$，立刻得到 $\Lambda(s) = \Lambda(1-s)$（且在 $s=0,1$ 有单极点，留数 $-1,+1$）！对一般本原 Dirichlet 特征 $\chi\pmod q$ 提升而成的 Hecke 特征 $\tilde\chi$，只需在分歧素数 $p\mid q$ 与无穷远位（取决于奇偶性）选取适当的局部测试函数，比较 $Z_v(\widehat{f_v},\bar\chi_v,1-s)$ 与 $Z_v(f_v,\chi_v,s)$ 的比值，便立刻得到全局函数方程

$$\Lambda(s, \chi) = \varepsilon(s, \chi)\,\Lambda(1-s, \bar\chi),$$

其中根号/Gauss 和、导子 $q^{1/2-s}$ 全部从局部积分比值 $\varepsilon_v(s,\chi_v,\psi_v)$ 的乘积中自然析出。

---

## 7. 小结

- **Ostrowski 定理**：$\mathbb{Q}$ 的非平凡绝对值只有无穷远位 $\lvert\cdot\rvert_\infty$ 与各素数的 $p$-进位 $\lvert\cdot\rvert_p$，它们通过乘积公式 $\prod_v\lvert x\rvert_v=1$ 彼此制约。
- **超度量几何**：强三角不等式带来等腰三角形法则、任意球内点都是球心、级数收敛等价于通项趋零；Hensel 引理相当于 $p$-进牛顿法，能在 $\mathbb{Z}_p$ 中把模 $p$ 单根提升为精确解。
- **阿代尔与伊代尔**：受限直积 $\mathbb{A}_{\mathbb{Q}} = \mathbb{R}\times\prod'_p\mathbb{Q}_p$ 保证了局部紧致性，使 $\mathbb{Q}\hookrightarrow\mathbb{A}_{\mathbb{Q}}$ 离散且 $\mathbb{Q}\backslash\mathbb{A}_{\mathbb{Q}}$ 紧致。
- **Tate 论文**：这是 $\mathrm{GL}_1(\mathbb{A}_{\mathbb{Q}})$ 上的调和分析。局部 zeta 积分在无穷远位产生 $\Gamma$ 因子、在有限位产生欧拉因子，全局阿代尔 Poisson 求和一次性证明了所有 Dirichlet/Hecke $L$-函数的解析延拓与函数方程——这正是[第 8 章](./08-cuspidal-automorphic-representations.md)中 Godement–Jacquet 定理（$\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$）的 $n=1$ 原型！

---

## 自检问题

**1.** 证明在 $\mathbb{Q}_p$ 中，若 $\lvert x_n\rvert_p$ 是 Cauchy 序列，且极限不是 $0$，则 $\lvert x_n\rvert_p$ 最终是一个常数。

<details markdown="1"><summary>点击显示答案</summary>

设 $\lim_{n\to\infty} x_n = x \neq 0$，则 $\lvert x\rvert_p = p^{-k} \gt 0$。取 $\varepsilon = \lvert x\rvert_p$，存在 $N$ 使得对所有 $n\ge N$ 有 $\lvert x_n - x\rvert_p \lt \lvert x\rvert_p$。

把 $x_n$ 写作 $x + (x_n - x)$。因为 $\lvert x_n - x\rvert_p \lt \lvert x\rvert_p$，由超度量的等腰三角形法则（强三角不等式的等号情形），必有

$$\lvert x_n\rvert_p = \max\bigl(\lvert x\rvert_p,\, \lvert x_n - x\rvert_p\bigr) = \lvert x\rvert_p$$

对一切 $n\ge N$ 成立。因此 $\lvert x_n\rvert_p$ 不仅收敛到 $\lvert x\rvert_p$，而且从某一项起就恒等于 $\lvert x\rvert_p$。

</details>

**2.** 利用 Hensel 引理证明 $x^2 = 2$ 在 $\mathbb{Q}_7$ 中有解，并算出该解模 $7^3 = 343$ 的两个值。

<details markdown="1"><summary>点击显示答案</summary>

令 $f(X) = X^2 - 2$，$f'(X) = 2X$。模 $7$ 时 $3^2 = 9 \equiv 2 \pmod 7$，取初值 $x_0 = 3$，有 $f(3) = 7 \equiv 0 \pmod 7$ 且 $f'(3) = 6 \equiv -1 \not\equiv 0 \pmod 7$，满足 Hensel 引理条件，故在 $\mathbb{Z}_7$ 中存在唯一根满足 $x\equiv 3\pmod 7$（另一个根是 $-x\equiv 4\pmod 7$）。

- **模 $7^2 = 49$**：$f'(3) = 6 \equiv -1\pmod 7$，逆元为 $-1$。

$$x_1 \equiv 3 - \frac{7}{6} \equiv 3 - 7\cdot(-1) = 10 \pmod{49}.$$

验算：$10^2 - 2 = 98 = 2\cdot 49 \equiv 0\pmod{49}$。
- **模 $7^3 = 343$**：$f(10) = 2\cdot 49$，$f'(10) = 20 \equiv -1\pmod 7$，逆元仍为 $-1$。

$$x_2 \equiv 10 - 49\cdot 2\cdot(-1) = 10 + 98 = 108 \pmod{343}.$$

验算：$108^2 - 2 = 11664 - 2 = 11662 = 34\cdot 343 \equiv 0\pmod{343}$。

另一个根为 $-108 \equiv 235 \pmod{343}$。故两个解模 $343$ 分别为 $108$ 与 $235$。

</details>

**3.** 验证在 $\mathbb{Q}_p$ 中，紧致子环 $\mathbb{Z}_p$ 上的幂级数 $\sum_{n=0}^\infty \frac{x^n}{n!}$ 并不对所有 $x\in\mathbb{Z}_p$ 收敛；具体地，用 Legendre 公式 $v_p(n!) = \frac{n - s_p(n)}{p-1}$ 求出它的收敛半径。

<details markdown="1"><summary>点击显示答案</summary>

这里 $s_p(n)$ 是 $n$ 的 $p$ 进制各位数字之和。计算第 $n$ 项的 $p$-进绝对值：

$$\left\lvert\frac{x^n}{n!}\right\rvert_p = \lvert x\rvert_p^n \cdot p^{v_p(n!)} = \left(\lvert x\rvert_p\, p^{\frac{1}{p-1}}\right)^n \cdot p^{-\frac{s_p(n)}{p-1}}.$$

由于在 $\mathbb{Q}_p$ 中级数收敛当且仅当通项趋于 $0$：
- 若 $\lvert x\rvert_p \lt p^{-\frac{1}{p-1}}$，则 $\lvert x\rvert_p\, p^{\frac{1}{p-1}} \lt 1$，而 $p^{-s_p(n)/(p-1)} \le 1$，故通项指数趋于 $0$，级数收敛。
- 若 $\lvert x\rvert_p \ge p^{-\frac{1}{p-1}}$，取子列 $n = p^k$，此时 $s_p(p^k) = 1$，于是

$$\left\lvert\frac{x^{p^k}}{(p^k)!}\right\rvert_p = \left(\lvert x\rvert_p\, p^{\frac{1}{p-1}}\right)^{p^k} \cdot p^{-\frac{1}{p-1}} \ge p^{-\frac{1}{p-1}} \gt 0,$$

通项不趋于 $0$，级数发散！

因此 $p$-进指数函数的收敛域是开球 $\{x\in\mathbb{Q}_p \colon \lvert x\rvert_p \lt p^{-1/(p-1)}\}$（对于奇素数 $p$ 就是 $p\mathbb{Z}_p$；对于 $p=2$ 就是 $4\mathbb{Z}_2$），确实不覆盖整个 $\mathbb{Z}_p$。

</details>

**4.** 设 $f_p(x) = \mathbf{1}_{\mathbb{Z}_p}(x)$，且 $\chi_p$ 是一个**分歧**特征（即 $\chi_p\big|_{\mathbb{Z}_p^\times}$ 非平凡）。计算此时的局部 zeta 积分 $Z_p(\mathbf{1}_{\mathbb{Z}_p}, \chi_p, s)$，说明为何对分歧素数必须更换测试函数才能得到非零的局部欧拉因子。

<details markdown="1"><summary>点击显示答案</summary>

按球壳分解 $\mathbb{Z}_p\setminus\{0\} = \bigsqcup_{n=0}^\infty p^n\mathbb{Z}_p^\times$：

$$Z_p(\mathbf{1}_{\mathbb{Z}_p}, \chi_p, s) = \sum_{n=0}^\infty \chi_p(p)^n p^{-ns} \int_{\mathbb{Z}_p^\times} \chi_p(u)\,\mathrm{d}^\times u.$$

因为 $\chi_p\big|_{\mathbb{Z}_p^\times}$ 是紧致群 $\mathbb{Z}_p^\times$ 上的非平凡连续特征，由特征正交性，

$$\int_{\mathbb{Z}_p^\times} \chi_p(u)\,\mathrm{d}^\times u = 0.$$

因此 $Z_p(\mathbf{1}_{\mathbb{Z}_p}, \chi_p, s) \equiv 0$！这恰好解释了为何在经典 Dirichlet $L$-函数中，若 $p\mid q$（$\chi$ 在 $p$ 处分歧），则欧拉因子为 $1$（即缺失了 $p$ 处的因子），并且如果我们在 Tate 论文中想要非零的局部 zeta 积分去推导函数方程，就需要把测试函数换成例如 $f_p(x) = \chi_p^{-1}(x)\mathbf{1}_{\mathbb{Z}_p^\times}(x)$（或带导子平移的指示函数），此时积分值恰好为 $1$！

</details>

**5.** 计算无穷远位取奇测试函数 $f_\infty(x) = x e^{-\pi x^2}$ 与符号特征 $\chi_\infty(x) = \mathrm{sgn}(x)$ 时的局部 zeta 积分 $Z_\infty(f_\infty, \chi_\infty, s)$，并说明它与奇 Dirichlet 特征 $L(s,\chi)$ 的 $\Gamma$-因子完全吻合。

<details markdown="1"><summary>点击显示答案</summary>

注意 $f_\infty(x)\chi_\infty(x) = x\,\mathrm{sgn}(x) e^{-\pi x^2} = \lvert x\rvert e^{-\pi x^2}$ 是偶函数。代入定义（$\mathrm{d}^\times x = \frac{\mathrm{d}x}{\lvert x\rvert}$）：

$$Z_\infty(f_\infty, \chi_\infty, s) = \int_{-\infty}^\infty \lvert x\rvert e^{-\pi x^2} \lvert x\rvert^{s-1}\,\mathrm{d}x = 2\int_0^\infty e^{-\pi x^2} x^{s}\,\mathrm{d}x.$$

作换元 $t = \pi x^2$，则 $x = \pi^{-1/2} t^{1/2}$，$\mathrm{d}x = \frac{1}{2}\pi^{-1/2} t^{-1/2}\,\mathrm{d}t$，故

$$Z_\infty(f_\infty, \chi_\infty, s) = \pi^{-(s+1)/2}\int_0^\infty e^{-t} t^{(s+1)/2 - 1}\,\mathrm{d}t = \pi^{-(s+1)/2}\,\Gamma\!\left(\frac{s+1}{2}\right).$$

这恰好就是[第 3 章](./03-dirichlet-characters-and-l-functions.md)中奇 Dirichlet 特征（$\chi(-1)=-1$）完备化 $L$-函数里的无穷远因子！（同时检验其傅里叶变换：$\widehat{f_\infty}(y) = \frac{i}{-2\pi}\frac{\mathrm{d}}{\mathrm{d}y}(e^{-\pi y^2}) = i y e^{-\pi y^2} = i f_\infty(y)$，那个因子 $i$ 正是奇特征根数 $\varepsilon(\chi)$ 中来自无穷远位的因子！）

</details>

---

## 参考

- **N. Koblitz**, *$p$-adic Numbers, $p$-adic Analysis, and Zeta-Functions* (2nd ed., Springer GTM 58), Ch. I–II（Ostrowski 定理、超度量几何、Hensel 引理、$p$-进指数函数）。
- **J. Neukirch**, *Algebraic Number Theory* (Springer GMW 322), Ch. II §§1–4（绝对值与完备化）, Ch. VI §1（阿代尔与伊代尔）。
- **D. Ramakrishnan & R. J. Valenza**, *Fourier Analysis on Number Fields* (Springer GTM 186), Ch. 5（阿代尔拓扑与紧致性）, Ch. 7（Tate 论文完整证明）。
- **J. T. Tate**, *Fourier analysis in number fields and Hecke's zeta-functions*（1950 博士论文，收于 Cassels–Fröhlich *Algebraic Number Theory* Ch. XV）。
