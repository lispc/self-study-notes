# 有限域与 Frobenius 自同构

> **路线图位置**：抽象代数 · 第 4 章（第一部分：群、环、域）
> **前置知识**：[群、商群与群作用](./01-groups-quotients-actions.md)（Lagrange 定理）、[域扩张与代数数](./03-fields-extensions-algebraic-numbers.md)（特征与素域、塔律、分裂域、形式导数判重根）
> **学习目标**：完整掌握有限域的存在唯一性证明与乘法群 $\mathbb{F}_q^\times$ 循环性证明；理解 Frobenius 自同构 $\mathrm{Frob}_p\colon x \mapsto x^p$ 生成 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \cong \mathbb{Z}/n\mathbb{Z}$；掌握子域判据与不动点刻画 $\mathbb{F}_{p^n} = \{x \in \overline{\mathbb{F}}_p \colon \mathrm{Frob}_p^n(x) = x\}$；能亲手构造 $\mathbb{F}_4, \mathbb{F}_8, \mathbb{F}_9$ 的乘法与 Frobenius 表。

---

## 1. 一句话总结

**有限域是所有域里结构最透明、对称性最精致的宝石：对每个素数幂 $q = p^n$ 都存在唯一一个 $q$ 元域 $\mathbb{F}_q$，它的乘法群必循环，它相对于 $\mathbb{F}_p$ 的全部伽罗瓦对称都由一个映射——Frobenius 自同构 $x \mapsto x^p$——反复迭代而成。**

---

## 2. 有限域的阶必为素数幂 $p^n$

除掉熟悉的模素数域 $\mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$ 之外，还有哪些有限域？比如有没有 $4$ 元域、$6$ 元域、$8$ 元域？先从塔律（线性代数）迈出第一步：

**定理（有限域的阶）**　若 $F$ 是有限域，则 $\lvert F \rvert = p^n$，其中 $p = \operatorname{char}(F)$ 为素数，$n \ge 1$ 为正整数。

**证明**　$F$ 有限，故不可能包含无限的 $\mathbb{Q}$，其特征必为某个素数 $p$，素域为 $\mathbb{F}_p \subseteq F$。把 $F$ 看作 $\mathbb{F}_p$ 上的向量空间：因为 $F$ 有限，维数 $n = [F \colon \mathbb{F}_p]$ 必为正整数。取一组基 $\{e_1, \dots, e_n\}$，则每个元素唯一地写成 $c_1 e_1 + \cdots + c_n e_n$（$c_i \in \mathbb{F}_p$）。每个系数有 $p$ 种选法，故 $\lvert F \rvert = p^n$。 $\square$

立刻排除了一大批数：**不存在** $6$ 元、$10$ 元、$12$ 元、$14$ 元、$15$ 元域！（注意 $\mathbb{Z}/4\mathbb{Z}$ 和 $\mathbb{Z}/9\mathbb{Z}$ 也不是域，因为它们有零因子。）

---

## 3. 有限域的存在唯一性（完整证明）

现在反过来问：对**每一个**素数 $p$ 和正整数 $n \ge 1$，是不是**一定存在**且**在同构意义下唯一**一个 $p^n$ 元域？答案是肯定的！核心主角是一个朴素得出奇的多项式：

$$
f(x) = x^{p^n} - x \in \mathbb{F}_p[x].
$$

**定理（有限域的分类定理）**　对任意素数 $p$ 与正整数 $n \ge 1$，存在一个 $p^n$ 元域 $\mathbb{F}_{p^n}$，并且它在同构意义下唯一（它是 $x^{p^n} - x$ 在 $\mathbb{F}_p$ 上的分裂域）。

**证明**

**第一部分：存在性。** 设 $E$ 是 $f(x) = x^{p^n} - x$ 在 $\mathbb{F}_p$ 上的分裂域。

1. **无重根**：计算形式导数（注意 $\operatorname{char}(E) = p$）：

$$
f'(x) = p^n x^{p^n - 1} - 1 = -1.
$$

   因 $f'$ 是非零常数，故 $\gcd(f, f') = 1$！由上一章重根判据，$f(x)$ 在 $E$ 中有恰好 $p^n$ 个**互不相同**的根。
2. **根集构成子域**：令 $S = \{\alpha \in E \colon \alpha^{p^n} = \alpha\}$ 为 $f$ 的全体根之集，则 $\lvert S \rvert = p^n$。我们来验证 $S$ 是 $E$ 的一个子域：
   - $0^{p^n} = 0$，$1^{p^n} = 1$，故 $0, 1 \in S$；
   - 对任意 $a, b \in S$，反复应用特征 $p$ 的"新生之梦" $(a + b)^p = a^p + b^p$（对 $n$ 归纳得 $(a+b)^{p^n} = a^{p^n} + b^{p^n}$）：

$$
(a + b)^{p^n} = a^{p^n} + b^{p^n} = a + b, \qquad (ab)^{p^n} = a^{p^n} b^{p^n} = ab,
$$

故 $a + b \in S$，$ab \in S$；
   - 加法逆元：$(-a)^{p^n} = (-1)^{p^n} a^{p^n} = -a$（若 $p$ 奇则 $(-1)^{p^n}=-1$；若 $p=2$ 则 $-1=1$），故 $-a \in S$；
   - 乘法逆元：若 $a \in S \setminus \{0\}$，则 $(a^{-1})^{p^n} = (a^{p^n})^{-1} = a^{-1}$，故 $a^{-1} \in S$。
3. **收尾**：$S$ 是包含 $\mathbb{F}_p$ 且包含 $f$ 的所有根的子域，而分裂域 $E$ 是具有此性质的最小域，故 $E = S$，从而 $\lvert E \rvert = p^n$！

**第二部分：唯一性。** 设 $F$ 是任意一个 $p^n$ 元域。它的乘法群 $F^\times$ 有 $p^n - 1$ 个元素，由 Lagrange 定理，对每个 $a \in F^\times$ 有 $a^{p^n - 1} = 1$，两边同乘 $a$ 得 $a^{p^n} = a$；$a = 0$ 时也明显成立。

因此，$F$ 的全部 $p^n$ 个元素都是 $x^{p^n} - x$ 的根！由于一个 $p^n$ 次多项式在域中至多有 $p^n$ 个根，故 $x^{p^n} - x$ 在 $F$ 中恰好完全分解为 $\prod_{a \in F} (x - a)$，且 $F$ 由这些根生成——也就是说，$F$ 正是 $x^{p^n} - x$ 在 $\mathbb{F}_p$ 上的分裂域！由分裂域在同构意义下的唯一性，任何两个 $p^n$ 元域必同构。 $\square$

（顺便记下实用符号：记 $q = p^n$，通常把这唯一的 $q$ 元域写作 $\mathbb{F}_q$ 或 $\mathrm{GF}(q)$。）

---

## 4. 乘法群 $\mathbb{F}_q^\times$ 的循环性

$\mathbb{F}_q$ 的加法群只是 $(\mathbb{Z}/p\mathbb{Z})^n$，一点也不循环（当 $n \ge 2$ 时）；但它的**乘法群 $\mathbb{F}_q^\times$ 永远是循环群**！这不仅是数论中原根存在性的源头，也是下一节数清伽罗瓦群的关键。

**定理**　对任意有限域 $\mathbb{F}_q$（$q = p^n$），乘法群 $\mathbb{F}_q^\times$ 是 $q - 1$ 阶循环群。

**证明**　先证一个关于任意有限阿贝尔群 $A$ 的小引理：**若 $a, b \in A$ 的阶分别为 $r, s$，则 $A$ 中存在阶为 $\operatorname{lcm}(r, s)$ 的元素。**

- 特别地，当 $\gcd(r, s) = 1$ 时，$\operatorname{ord}(ab) = rs$：因 $(ab)^{rs} = (a^r)^s (b^s)^r = 1$，故 $d = \operatorname{ord}(ab) \mid rs$；反之 $a^{ds} = (ab)^{ds} = 1 \implies r \mid ds \implies r \mid d$（因 $\gcd(r,s)=1$），同理 $s \mid d$，故 $rs \mid d$。
- 一般情形：对每个整除 $\operatorname{lcm}(r, s)$ 的素数 $\ell$，记 $r, s$ 中 $\ell$ 的最高幂次分别为 $\ell^\alpha, \ell^\beta$，不妨设 $\alpha \ge \beta$。取 $c_\ell = a^{r/\ell^\alpha}$，其阶恰为 $\ell^\alpha = \max(\ell^\alpha, \ell^\beta)$。将这些阶两两互素的 $c_\ell$ 全部相乘，即得阶为 $\prod_\ell \ell^{\max(\alpha, \beta)} = \operatorname{lcm}(r, s)$ 的元素！

现在回到 $A = \mathbb{F}_q^\times$。设 $e$ 是 $\mathbb{F}_q^\times$ 中所有元素阶的**最大值**，由某元素 $g \in \mathbb{F}_q^\times$ 达到。对任意 $x \in \mathbb{F}_q^\times$，记 $r = \operatorname{ord}(x)$，由引理存在阶为 $\operatorname{lcm}(e, r)$ 的元素，由最大性必有 $\operatorname{lcm}(e, r) \le e$，故 $r \mid e$！

因此，对**所有** $x \in \mathbb{F}_q^\times$ 都有 $x^e = 1$。然而多项式 $x^e - 1$ 在域 $\mathbb{F}_q$ 中至多有 $e$ 个根，所以

$$
q - 1 = \lvert \mathbb{F}_q^\times \rvert \le e \le q - 1 \implies e = q - 1.
$$

这意味着 $\operatorname{ord}(g) = q - 1 = \lvert \mathbb{F}_q^\times \rvert$，故 $\mathbb{F}_q^\times = \langle g \rangle$ 是循环群！ $\square$

这个生成元 $g$ 称为 $\mathbb{F}_q$ 的一个**本原元**（primitive element）；特别当 $q = p$ 时，就是初等数论里的**模 $p$ 原根**。而且顺手得到一个超漂亮的推论：**任意有限扩张 $\mathbb{F}_{p^n}/\mathbb{F}_p$ 都是单扩张！** 只需取 $\mathbb{F}_{p^n}^\times = \langle g \rangle$，就有 $\mathbb{F}_{p^n} = \mathbb{F}_p(g)$！

---

## 5. Frobenius 自同构与 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \cong \mathbb{Z}/n\mathbb{Z}$

在特征 $p$ 的域 $F$ 上，定义 **Frobenius 映射**：

$$
\boxed{\;\mathrm{Frob}_p \colon F \to F, \qquad x \mapsto x^p.\;}
$$

在实数或复数上，$x \mapsto x^p$ 根本不是加法同态；但在特征 $p$ 下，神奇的事情发生了：

1. **保持加法**：由"新生之梦"，$\mathrm{Frob}_p(x + y) = (x + y)^p = x^p + y^p = \mathrm{Frob}_p(x) + \mathrm{Frob}_p(y)$；
2. **保持乘法与单位元**：$\mathrm{Frob}_p(xy) = (xy)^p = x^p y^p = \mathrm{Frob}_p(x)\mathrm{Frob}_p(y)$，$\mathrm{Frob}_p(1) = 1^p = 1$；
3. **单射**：域同态的核是理想且不含 $1$，必为 $(0)$，故 $\mathrm{Frob}_p$ 自动单射；
4. **有限域上必为满射**：有限集上的单射必为双射！因此 $\mathrm{Frob}_p$ 是 $\mathbb{F}_{p^n}$ 的一个**域自同构**；
5. **固定素域 $\mathbb{F}_p$**：由 Fermat 小定理，对所有 $a \in \mathbb{F}_p$ 有 $a^p = a$，即 $\mathrm{Frob}_p(a) = a$！

把固定 $\mathbb{F}_p$ 的全体域自同构构成的群记作 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) = \operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_p)$（第 5 章会看到 $\mathbb{F}_{p^n}/\mathbb{F}_p$ 确实是伽罗瓦扩张——它是可分多项式 $x^{p^n}-x$ 的分裂域）。

**定理（有限域的伽罗瓦群）**　$\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ 是 $n$ 阶循环群，由 Frobenius 自同构 $\mathrm{Frob}_p$ 生成：

$$
\boxed{\;\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) = \langle \mathrm{Frob}_p \rangle = \{\mathrm{id}, \; \mathrm{Frob}_p, \; \mathrm{Frob}_p^2, \; \dots, \; \mathrm{Frob}_p^{n-1}\} \;\cong\; \mathbb{Z}/n\mathbb{Z}.\;}
$$

**证明**　分两步，先求 $\mathrm{Frob}_p$ 的阶，再封住整个群的阶上限。

1. **$\operatorname{ord}(\mathrm{Frob}_p) = n$**：首先，对任意 $x \in \mathbb{F}_{p^n}$ 有 $\mathrm{Frob}_p^n(x) = x^{p^n} = x$，故 $\mathrm{Frob}_p^n = \mathrm{id}$。其次，若对某个 $1 \le k \lt n$ 有 $\mathrm{Frob}_p^k = \mathrm{id}$，则 $\mathbb{F}_{p^n}$ 的全部 $p^n$ 个元素都是多项式 $x^{p^k} - x$ 的根；但 $\deg(x^{p^k} - x) = p^k \lt p^n$，矛盾！因此 $\mathrm{Frob}_p$ 的阶恰好是 $n$，故 $\lvert \langle \mathrm{Frob}_p \rangle \rvert = n$。
2. **$\lvert \operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \rvert \le n$**：由上一节，$\mathbb{F}_{p^n}^\times$ 循环，取生成元 $g$ 使 $\mathbb{F}_{p^n} = \mathbb{F}_p(g)$。$g$ 在 $\mathbb{F}_p$ 上的极小多项式 $m_g(x) \in \mathbb{F}_p[x]$ 的次数等于 $[\mathbb{F}_{p^n} \colon \mathbb{F}_p] = n$。

   任取 $\sigma \in \operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$：因 $\sigma$ 是固定 $\mathbb{F}_p$ 的自同构，它把 $m_g(g) = 0$ 映为 $m_g(\sigma(g)) = 0$，即 $\sigma(g)$ 必须是 $m_g(x)$ 在 $\mathbb{F}_{p^n}$ 中的某个根；而且 $\sigma$ 在生成元 $g$ 和素域 $\mathbb{F}_p$ 上的取值完全决定了 $\sigma$ 在整个 $\mathbb{F}_p(g) = \mathbb{F}_{p^n}$ 上的作用！因为 $n$ 次多项式 $m_g$ 至多有 $n$ 个根，所以这样的 $\sigma$ 至多有 $n$ 个。

结合 $n = \lvert \langle \mathrm{Frob}_p \rangle \rvert \le \lvert \operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \rvert \le n$，立即得到 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) = \langle \mathrm{Frob}_p \rangle \cong \mathbb{Z}/n\mathbb{Z}$！ $\square$

附带收获一个漂亮结论：对任意 $\alpha \in \mathbb{F}_{p^n}$，它的 Frobenius 轨道 $\{\alpha, \alpha^p, \alpha^{p^2}, \dots, \alpha^{p^{d-1}}\}$（$d$ 为使 $\alpha^{p^d} = \alpha$ 的最小正整数，必整除 $n$）恰好就是 $\alpha$ 的极小多项式的全部根！即

$$
m_\alpha(x) = (x - \alpha)(x - \alpha^p)\cdots(x - \alpha^{p^{d-1}}).
$$

（因为 $\mathrm{Frob}_p$ 只是把这些根循环置换一遍，所以乘积多项式的系数被 $\mathrm{Frob}_p$ 固定，从而全落在 $\mathbb{F}_p$ 里！）

---

## 6. 子域判据与 $\overline{\mathbb{F}}_p$ 中的不动点刻画

### 6.1 子域判据

**定理**　$\mathbb{F}_{p^n}$ 包含同构于 $\mathbb{F}_{p^m}$ 的子域 $\iff m \mid n$；且当 $m \mid n$ 时，该子域**唯一**，恰好是 $\{x \in \mathbb{F}_{p^n} \colon x^{p^m} = x\}$。

**证明**　($\Rightarrow$) 若 $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$，由塔律 $n = [\mathbb{F}_{p^n} \colon \mathbb{F}_p] = [\mathbb{F}_{p^n} \colon \mathbb{F}_{p^m}][\mathbb{F}_{p^m} \colon \mathbb{F}_p] = [\mathbb{F}_{p^n} \colon \mathbb{F}_{p^m}] \cdot m$，故 $m \mid n$。并且任何 $p^m$ 元子域的元素都满足 $x^{p^m} = x$，而该方程至多有 $p^m$ 个根，故子域唯一。

($\Leftarrow$) 若 $n = mk$，先证 $p^m - 1 \mid p^{mk} - 1$：利用等比级数恒等式

$$
p^{mk} - 1 = (p^m - 1)(p^{m(k-1)} + p^{m(k-2)} + \cdots + p^m + 1).
$$

同理令 $t = x^{p^m - 1}$，得 $(x^{p^m - 1} - 1) \mid (x^{p^{mk} - 1} - 1)$，两边乘 $x$ 即得 $(x^{p^m} - x) \mid (x^{p^n} - x)$！由于 $x^{p^n} - x$ 在 $\mathbb{F}_{p^n}$ 中完全分裂为 $p^n$ 个互异一次因子，它的因式 $x^{p^m} - x$ 也在 $\mathbb{F}_{p^n}$ 中有 $p^m$ 个互异根。同第 3 节完全一样，这 $p^m$ 个根构成 $\mathbb{F}_{p^n}$ 的一个 $p^m$ 元子域！ $\square$

### 6.2 在 $\overline{\mathbb{F}}_p$ 中的不动点刻画

取所有有限域的并集（严格说是沿 $\mathbb{F}_{p^m} \hookrightarrow \mathbb{F}_{p^n}$ 的并集 $\bigcup_{n \ge 1} \mathbb{F}_{p^n}$），就得到了 $\mathbb{F}_p$ 的**代数闭包** $\overline{\mathbb{F}}_p$（任意 $\overline{\mathbb{F}}_p$ 系数多项式的系数都落在某个 $\mathbb{F}_{p^m}$ 里，它的根就在某个更小的扩域 $\mathbb{F}_{p^{mk}} \subseteq \overline{\mathbb{F}}_p$ 里！）。

把 $\mathrm{Frob}_p\colon x \mapsto x^p$ 推广到整个 $\overline{\mathbb{F}}_p$ 上，它仍是自同构，并且每个有限域 $\mathbb{F}_{p^n}$ 都瞬间被刻画为 **$\mathrm{Frob}_p^n$ 的不动点集合**：

$$
\boxed{\;\mathbb{F}_{p^n} = \bigl\{\,x \in \overline{\mathbb{F}}_p \colon \mathrm{Frob}_p^n(x) = x\,\bigr\} = \bigl\{\,x \in \overline{\mathbb{F}}_p \colon x^{p^n} = x\,\bigr\}.\;}
$$

**为什么这是通往大黎曼猜想与 Weil 猜想的黄金钥匙？**

想象一个由整系数（或 $\mathbb{F}_p$ 系数）多项式方程定义的光滑代数簇 $X$（比如上一章的圆 $x^2 + y^2 = 1$）。如果 $\mathrm{Frob}_p$ 作用在坐标 $(x, y) \mapsto (x^p, y^p)$ 上，因为方程系数在 $\mathbb{F}_p$ 里被 Frobenius 固定，所以 $(x, y) \in X(\overline{\mathbb{F}}_p) \implies (x^p, y^p) \in X(\overline{\mathbb{F}}_p)$！于是：

$$
X(\mathbb{F}_{p^n}) = \bigl\{\,P \in X(\overline{\mathbb{F}}_p) \colon \mathrm{Frob}_p^n(P) = P\,\bigr\}, \qquad N_n = \# X(\mathbb{F}_{p^n}) = \# \mathrm{Fix}(\mathrm{Frob}_p^n).
$$

**数有限域上的点数 $N_n$，竟然等价于数 Frobenius 自同构的 $n$ 次幂在几何空间上的不动点个数！** 这正是 Grothendieck–Lefschetz 迹公式与 Hasse–Weil Zeta 函数的起点，也是代数几何书 [有限域上点数与 Hasse–Weil Zeta 函数](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md) 与 [Weil 猜想](../../algebraic-geometry/docs/05-weil-conjectures.md) 的核心发动机！

---

## 7. 具体构造表：$\mathbb{F}_4$、$\mathbb{F}_8$、$\mathbb{F}_9$

亲手算一遍三个最小的非素有限域，所有抽象定理都会瞬间落地。

### 7.1 $\mathbb{F}_4 = \mathbb{F}_2[x]/(x^2 + x + 1)$

$x^2 + x + 1$ 在 $\mathbb{F}_2$ 上无根（$0\mapsto 1, 1\mapsto 1$），不可约。设 $\alpha = \bar{x}$，则 $\alpha^2 = \alpha + 1$（特征 $2$ 下减号变加号），$\alpha^3 = \alpha(\alpha+1) = \alpha^2 + \alpha = 1$。

| 元素 | $\alpha$ 的幂 | 加法逆元 | 乘法逆元 | $\mathrm{Frob}_2(u) = u^2$ | 极小多项式（在 $\mathbb{F}_2$ 上） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $0$ | — | $0$ | — | $0$ | $x$ |
| $1$ | $\alpha^0$ | $1$ | $1$ | $1$ | $x + 1$ |
| $\alpha$ | $\alpha^1$ | $\alpha$ | $\alpha + 1$ | $\alpha + 1 = \alpha^2$ | $x^2 + x + 1$ |
| $\alpha + 1$ | $\alpha^2$ | $\alpha + 1$ | $\alpha$ | $\alpha$ | $x^2 + x + 1$ |

### 7.2 $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$

$x^3 + x + 1$ 在 $\mathbb{F}_2$ 上无根（$0\mapsto 1, 1\mapsto 1$），三次无根必不可约。设 $\alpha = \bar{x}$，则 $\alpha^3 = \alpha + 1$。

| $\alpha$ 的幂 | 多项式表示 | 乘法阶 | $\mathrm{Frob}_2(u) = u^2$ | 极小多项式（在 $\mathbb{F}_2$ 上） |
| :--- | :--- | :--- | :--- | :--- |
| $0$ | $0$ | — | $0$ | $x$ |
| $\alpha^0$ | $1$ | $1$ | $1$ | $x + 1$ |
| $\alpha^1$ | $\alpha$ | $7$ | $\alpha^2$ | $x^3 + x + 1$ |
| $\alpha^2$ | $\alpha^2$ | $7$ | $\alpha^4 = \alpha^2 + \alpha$ | $x^3 + x + 1$ |
| $\alpha^3$ | $\alpha + 1$ | $7$ | $\alpha^6 = \alpha^2 + 1$ | $x^3 + x^2 + 1$ |
| $\alpha^4$ | $\alpha^2 + \alpha$ | $7$ | $\alpha^8 = \alpha$ | $x^3 + x + 1$ |
| $\alpha^5$ | $\alpha^2 + \alpha + 1$ | $7$ | $\alpha^{10} = \alpha^3 = \alpha + 1$ | $x^3 + x^2 + 1$ |
| $\alpha^6$ | $\alpha^2 + 1$ | $7$ | $\alpha^{12} = \alpha^5 = \alpha^2 + \alpha + 1$ | $x^3 + x^2 + 1$ |

核对：$x^8 - x = x(x+1)(x^3+x+1)(x^3+x^2+1)$！两个 Frobenius 3-轮换轨道 $\{\alpha, \alpha^2, \alpha^4\}$ 与 $\{\alpha^3, \alpha^6, \alpha^5\}$ 分别给出 $\mathbb{F}_2$ 上的全部两个不可约三次多项式！而且 $\mathbb{F}_8^\times$ 中除 $1$ 外的 6 个元素阶全是 $7$（因为 $7$ 是素数）。

### 7.3 $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$

$x^2 + 1$ 在 $\mathbb{F}_3$ 上无根（$0\mapsto 1, 1\mapsto 2, 2\mapsto 2$），不可约。设 $i = \bar{x}$，则 $i^2 = -1 = 2$。**特别注意**：$i$ 本身只有 $4$ 阶（$i^4 = 1$），**不是** $\mathbb{F}_9^\times \cong \mathbb{Z}/8\mathbb{Z}$ 的生成元！取 $\beta = 1 + i$ 才是本原元（它满足另一个不可约二次式 $x^2 + x + 2 = 0$）。

| $\beta = 1+i$ 的幂 | 在基 $\{1, i\}$ 下的表示 | 乘法阶 | $\mathrm{Frob}_3(u) = u^3$ | 极小多项式（在 $\mathbb{F}_3$ 上） |
| :--- | :--- | :--- | :--- | :--- |
| $0$ | $0$ | — | $0$ | $x$ |
| $\beta^0$ | $1$ | $1$ | $1$ | $x - 1$ |
| $\beta^1$ | $1 + i$ | $8$ | $\beta^3 = 1 + 2i$ | $x^2 + x + 2$ |
| $\beta^2$ | $2i$ | $4$ | $\beta^6 = i$ | $x^2 + 1$ |
| $\beta^3$ | $1 + 2i$ | $8$ | $\beta^1 = 1 + i$ | $x^2 + x + 2$ |
| $\beta^4$ | $2$ | $2$ | $2$ | $x + 1$ |
| $\beta^5$ | $2 + 2i$ | $8$ | $\beta^7 = 2 + i$ | $x^2 + 2x + 2$ |
| $\beta^6$ | $i$ | $4$ | $\beta^2 = 2i$ | $x^2 + 1$ |
| $\beta^7$ | $2 + i$ | $8$ | $\beta^5 = 2 + 2i$ | $x^2 + 2x + 2$ |

核对：$\mathbb{F}_3$ 上恰好有 $3$ 个首一不可约二次多项式（$x^2+1$、$x^2+x+2$、$x^2+2x+2$），它们的乘积乘以 $x(x-1)(x+1)$ 正是 $x^9 - x$！

---

## 8. 小结

- 有限域的阶必为素数幂 $q = p^n$（作为 $\mathbb{F}_p$-向量空间计数）。
- 对每个素数幂 $p^n$，**存在唯一**的 $p^n$ 元域 $\mathbb{F}_{p^n}$，即 $x^{p^n} - x$ 在 $\mathbb{F}_p$ 上的分裂域（导数为 $-1$ 保证无重根，根集闭合构成子域）。
- 乘法群 $\mathbb{F}_q^\times$ 永远是 $q - 1$ 阶**循环群**，从而每个 $\mathbb{F}_{p^n}/\mathbb{F}_p$ 都是单扩张。
- **Frobenius 自同构** $\mathrm{Frob}_p\colon x \mapsto x^p$ 生成 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \cong \mathbb{Z}/n\mathbb{Z}$。
- 子域判据：$\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n} \iff m \mid n$（且唯一）；在代数闭包中，$\mathbb{F}_{p^n} = \{x \in \overline{\mathbb{F}}_p \colon \mathrm{Frob}_p^n(x) = x\}$。

---

## 自检问题

**1.** 用 $\mathbb{F}_p$ 上的多项式计数公式，说明为什么 $\mathbb{F}_2[x]$ 上恰好有 $1$ 个不可约二次多项式、$2$ 个不可约三次多项式、$3$ 个不可约四次多项式。

<details markdown="1"><summary>点击显示答案</summary>

一般地，任意不可约多项式 $f \in \mathbb{F}_p[x]$（首一，次数 $d$）都整除 $x^{p^n} - x$ 当且仅当 $d \mid n$！理由：设 $\alpha$ 是 $f$ 的根，则 $\mathbb{F}_p(\alpha) \cong \mathbb{F}_{p^d}$，而 $f \mid (x^{p^n} - x) \iff \alpha^{p^n} = \alpha \iff \alpha \in \mathbb{F}_{p^n} \iff \mathbb{F}_{p^d} \subseteq \mathbb{F}_{p^n} \iff d \mid n$。同时 $x^{p^n} - x$ 无重根，故它是所有次数整除 $n$ 的首一不可约多项式（各出现一次）的乘积！

比较两边次数，记 $N_p(d)$ 为 $\mathbb{F}_p[x]$ 上首一不可约 $d$ 次多项式个数，得

$$
p^n = \sum_{d \mid n} d \, N_p(d).
$$

令 $p = 2$ 逐个解出：
- $n = 1$：$2 = 1 \cdot N_2(1) \implies N_2(1) = 2$（即 $x, x+1$）；
- $n = 2$：$4 = 1 \cdot 2 + 2 \cdot N_2(2) \implies N_2(2) = 1$（即 $x^2+x+1$）；
- $n = 3$：$8 = 1 \cdot 2 + 3 \cdot N_2(3) \implies N_2(3) = 2$（即 $x^3+x+1, x^3+x^2+1$）；
- $n = 4$：$16 = 1 \cdot 2 + 2 \cdot 1 + 4 \cdot N_2(4) \implies 4 N_2(4) = 12 \implies N_2(4) = 3$。

这正是 Möbius 反演在有限域上的经典应用！

</details>

**2.** 证明在 $\mathbb{F}_{p^n}$ 中，对于任意 $\alpha \in \mathbb{F}_{p^n}$，若 $m = \min\{k \ge 1 \colon \alpha^{p^k} = \alpha\}$，则 $\alpha$ 在 $\mathbb{F}_p$ 上的极小多项式次数恰好是 $m$，且 $m \mid n$。

<details markdown="1"><summary>点击显示答案</summary>

考虑集合 $O = \{\alpha, \alpha^p, \alpha^{p^2}, \dots, \alpha^{p^{m-1}}\}$。由 $m$ 的最小性，这 $m$ 个元素互不相同（若 $\alpha^{p^i} = \alpha^{p^j}$ 且 $0 \le i \lt j \lt m$，施加 $\mathrm{Frob}_p^{-i}$ 得 $\alpha^{p^{j-i}} = \alpha$，与 $m$ 最小性矛盾）。

定义 $g(x) = \prod_{k=0}^{m-1} (x - \alpha^{p^k}) \in \mathbb{F}_{p^n}[x]$。将 $\mathrm{Frob}_p$ 作用在 $g$ 的系数上（因为 $\mathrm{Frob}_p$ 是域自同构），得到

$$
\mathrm{Frob}_p(g)(x) = \prod_{k=0}^{m-1} (x - \alpha^{p^{k+1}}) = g(x),
$$

因为 $\alpha^{p^m} = \alpha$ 只是循环置换了各因子。被 $\mathrm{Frob}_p$ 固定的元素满足 $c^p = c$，故必在 $\mathbb{F}_p$ 中！所以 $g(x) \in \mathbb{F}_p[x]$ 是首一 $m$ 次且 $g(\alpha) = 0$。

设 $m_\alpha(x) \in \mathbb{F}_p[x]$ 是 $\alpha$ 的极小多项式，则 $m_\alpha \mid g$。另一方面，因 $\mathrm{Frob}_p$ 固定 $m_\alpha$ 的系数，$m_\alpha(\alpha) = 0 \implies m_\alpha(\alpha^{p^k}) = 0$ 对所有 $k = 0, \dots, m-1$ 成立！这 $m$ 个根互不相同，故 $\deg m_\alpha \ge m = \deg g$。综上 $m_\alpha = g$，次数恰好为 $m$。

最后，因 $\mathbb{F}_p(\alpha) \subseteq \mathbb{F}_{p^n}$ 且 $[\mathbb{F}_p(\alpha) \colon \mathbb{F}_p] = m$，由塔律 $m \mid n$。

</details>

**3.** 利用 $\mathbb{F}_q^\times$ 的循环性证明 Wilson 定理：对任意素数 $p$，$(p - 1)! \equiv -1 \pmod p$。

<details markdown="1"><summary>点击显示答案</summary>

当 $p = 2$ 时，$(2-1)! = 1 \equiv -1 \pmod 2$，显然成立。设 $p$ 为奇素数，取 $\mathbb{F}_p^\times = \langle g \rangle$ 的生成元 $g$，其阶为 $p - 1$。则 $\mathbb{F}_p^\times$ 的全部元素恰好是 $1, g, g^2, \dots, g^{p-2}$。全部相乘得

$$
(p - 1)! \equiv \prod_{k=0}^{p-2} g^k = g^{\frac{(p-2)(p-1)}{2}} = \bigl(g^{\frac{p-1}{2}}\bigr)^{p-2} \pmod p.
$$

因为 $g$ 的阶为 $p - 1$，元素 $u = g^{(p-1)/2}$ 满足 $u^2 = g^{p-1} = 1$ 且 $u \ne 1$。在域 $\mathbb{F}_p$ 中 $u^2 - 1 = (u-1)(u+1) = 0$ 的解只有 $\pm 1$，故必有 $u = -1$！又因 $p$ 是奇素数，$p - 2$ 是奇数，所以

$$
(p - 1)! \equiv (-1)^{p-2} = -1 \pmod p.
$$

</details>

**4.** 证明：在 $\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$ 中，设 $\alpha = \bar{x}$，确定所有中间子域 $\mathbb{F}_2 \subsetneq E \subsetneq \mathbb{F}_{16}$，并用 $\alpha$ 的幂写出唯一 $4$ 元子域 $\mathbb{F}_4$ 的全部元素。

<details markdown="1"><summary>点击显示答案</summary>

由于 $16 = 2^4$，由子域判据，中间子域与 $4$ 的正因数一一对应：$1, 2, 4$。因此严格位于 $\mathbb{F}_2$ 与 $\mathbb{F}_{16}$ 之间的中间子域**只有一个**，即 $\mathbb{F}_4$。

检验 $\alpha$ 是否为 $\mathbb{F}_{16}^\times$（阶 $15$）的生成元：由 $\alpha^4 = \alpha + 1$，算 $\alpha^5 = \alpha^2 + \alpha \ne 1$，且 $\alpha^3 \ne 1$（否则 $\alpha$ 满足三次式，不可能）。因 $\operatorname{ord}(\alpha) \mid 15$ 且不为 $1, 3, 5$，故 $\operatorname{ord}(\alpha) = 15$！

$\mathbb{F}_4$ 的非零元素恰好是满足 $u^3 = 1$ 的元素，即 $15$ 阶循环群中指数是 $5$ 的倍数的元素：$\{1, \alpha^5, \alpha^{10}\}$。计算它们的多项式表示：
- $\alpha^5 = \alpha^2 + \alpha$；
- $\alpha^{10} = (\alpha^2 + \alpha)^2 = \alpha^4 + \alpha^2 = \alpha^2 + \alpha + 1$（核对：$\alpha^5 + \alpha^{10} = 1$，且 $(\alpha^5)^2 + \alpha^5 + 1 = \alpha^{10} + \alpha^5 + 1 = 0$！）。

因此唯一的中间子域是 $\mathbb{F}_4 = \{0, \; 1, \; \alpha^5, \; \alpha^{10}\} = \{0, \; 1, \; \alpha^2 + \alpha, \; \alpha^2 + \alpha + 1\}$。

</details>

**5.** 计算圆 $C\colon x^2 + y^2 = 1$ 在 $\mathbb{F}_3$、$\mathbb{F}_9$ 与 $\mathbb{F}_{27}$ 上的点数 $N_1, N_2, N_3$（提示：利用上一章的观察 $C(\mathbb{F}_9)$ 可通过有理参数化或直接用 $x^2 + y^2 = 1 \iff (x+iy)(x-iy)=1$ 计数！）。

<details markdown="1"><summary>点击显示答案</summary>

1. **$N_1 = \# C(\mathbb{F}_3)$**：平方模 $3$ 为 $0, 1$，解只有 $(\pm 1, 0)$ 和 $(0, \pm 1)$，故 $N_1 = 4 = 3^1 + 1$。
2. **$N_2 = \# C(\mathbb{F}_9)$**：在 $\mathbb{F}_9 = \mathbb{F}_3(i)$（$i^2 = -1$）中，方程化为

$$
(x + iy)(x - iy) = 1.
$$

   作可逆线性换元 $u = x + iy, \; v = x - iy$（因 $\operatorname{char} \ne 2$，可反解 $x = (u+v)/2, \; y = (u-v)/(2i)$）。方程变成 $uv = 1$！于是每个 $u \in \mathbb{F}_9^\times$ 唯一确定 $v = u^{-1}$，故

$$
N_2 = \lvert \mathbb{F}_9^\times \rvert = 9 - 1 = 8 = 3^2 - 1.
$$

   （验证：这也正好说明我们在第 2 章构造的 $\mathbb{F}_9$-共轭点对 $\{(i,i), (-i,-i)\}$ 只是 4 个 $\mathbb{F}_9 \setminus \mathbb{F}_3$ 点之一！那 4 个点恰好是：$(\pm i, \pm i)$。）
3. **$N_3 = \# C(\mathbb{F}_{27})$**：在 $\mathbb{F}_{27}$ 中 $i \notin \mathbb{F}_{27}$（因为 $2 \nmid 3$，故 $\mathbb{F}_9 \not\subseteq \mathbb{F}_{27}$）。但在 $\mathbb{F}_{27^2} = \mathbb{F}_{27}(i)$ 中，方程仍化为 $uv = 1$，且 $\mathrm{Frob}_{27}(i) = i^{27} = i^3 = -i$！因此 $(x, y) \in \mathbb{F}_{27}^2 \iff \mathrm{Frob}_{27}(u) = v = u^{-1} \iff u^{28} = 1$！

   由于 $\mathbb{F}_{27^2}^\times$ 是阶为 $27^2 - 1 = 28 \times 26$ 的循环群，方程 $u^{28} = 1$ 在其中恰有 $28$ 个根！故

$$
N_3 = 28 = 3^3 + 1.
$$

（发现规律了吗？一般地，对任意奇素数 $p$，圆 $x^2 + y^2 = 1$ 在 $\mathbb{F}_{p^n}$ 上的点数恰好是 $N_n = p^n - (-1)^{(p-1)n/2}$！这正是 Frobenius 在圆上作用的特征值写出来的点计数公式——下一站代数几何书第 4 章马上就会把这写成 Hasse–Weil Zeta 函数！）

</details>

---

## 参考

- D. S. Dummit & R. M. Foote, *Abstract Algebra* (3rd ed.), §13.5 (Finite Fields), §14.3 (Finite Fields as Galois Extensions).
- M. Artin, *Algebra* (2nd ed.), §15.7 (Finite Fields).
- 下游接口：[有限域上点数与 Hasse–Weil Zeta 函数](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)、[Weil 猜想](../../algebraic-geometry/docs/05-weil-conjectures.md)、[Dirichlet 特征与 $L$-函数](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)。
