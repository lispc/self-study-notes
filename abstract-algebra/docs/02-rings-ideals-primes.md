# 交换环、理想与素理想

> **路线图位置**：抽象代数 · 第 2 章（第一部分：群、环、域）
> **前置知识**：[群、商群与群作用](./01-groups-quotients-actions.md)（正规子群、商群、第一同构定理）、多项式与整数的带余除法
> **学习目标**：掌握交换含幺环、整环、域与理想的概念；完整证明素理想与极大理想的商环判据以及中国剩余定理；理解 PID 与 UFD 的差异（$\mathbb{Z}[\sqrt{-5}]$ 反例）；通过 $\mathbb{Z}[x,y]/(x^2+y^2-1)$ 首次看到"几何曲线的坐标环"和"圆的素数"。

---

## 1. 一句话总结

**交换环把"加、减、乘"抽象成既能研究整数、也能研究几何图形上函数空间的统一容器；其中素理想与极大理想正是"不可分解的素数"和"几何空间上的点"在代数世界里的化身。**

---

## 2. 交换环、整环与域

如果群只抽象了"可逆的复合"，那么**环**（ring）就同时抽象了算术中的加法和乘法。本书主要关心**交换含幺环**（下文简称为"环"）：一个集合 $R$ 配有两个二元运算 $+$ 和 $\cdot$，满足：

1. $(R, +)$ 是阿贝尔群，单位元记作 $0$，逆元记作 $-a$；
2. 乘法满足结合律、交换律（$ab = ba$），且存在乘法单位元 $1 \in R$（$1 \cdot a = a$）；
3. 乘法对加法满足分配律：$a(b+c) = ab + ac$。

约定通常要求 $1 \ne 0$（排除零环 $\{0\}$，以免把 $0$ 误认为素理想或域）。若 $a \in R$ 存在 $b \in R$ 使 $ab = 1$，则称 $a$ 为**单位**（unit，可逆元），全体单位在乘法下构成群 $R^\times$。

与熟悉的整数相比，一般环里可能出现两个非零元素相乘得零的现象：若 $a \ne 0$ 且存在 $b \ne 0$ 使 $ab = 0$，称 $a$ 为**零因子**（zero divisor）。例如 $\mathbb{Z}/6\mathbb{Z}$ 中 $\bar{2} \cdot \bar{3} = \bar{0}$。

- **整环**（integral domain）：无零因子的交换含幺环（$1 \ne 0$），即 $ab = 0 \implies a = 0$ 或 $b = 0$。在整环中乘法消去律成立：若 $a \ne 0$ 且 $ab = ac$，则 $a(b-c)=0 \implies b=c$。典型例子：$\mathbb{Z}$、高斯整数 $\mathbb{Z}[i] = \{a+bi \colon a,b \in \mathbb{Z}\}$、整环上的多项式环 $R[x]$。
- **域**（field）：每个非零元素都可逆的交换含幺环（$1 \ne 0$），即 $R^\times = R \setminus \{0\}$。典型例子：$\mathbb{Q}, \mathbb{R}, \mathbb{C}, \mathbb{F}_p = \mathbb{Z}/p\mathbb{Z}$。

每个域自动是整环（若 $ab=0$ 且 $a \ne 0$，乘 $a^{-1}$ 得 $b=0$）。反过来不一定（$\mathbb{Z}$ 不是域），但在**有限**情形下两者等价：

**命题（有限整环必为域）**　每个有限整环 $R$ 都是域。

**证明**　任取非零元 $a \in R$，考虑左乘映射 $m_a\colon R \to R$，$r \mapsto ar$。因 $R$ 是整环，消去律表明 $m_a$ 是单射。由于 $R$ 是有限集，单射必为双射，故 $1$ 在像中：存在 $b \in R$ 使 $ab = 1$。因此 $a$ 可逆。 $\square$

（顺手提一句：将它应用于 $\mathbb{Z}/p\mathbb{Z}$，就立即又证了一遍 $\mathbb{Z}/p\mathbb{Z}$ 是域！）

---

## 3. 理想、商环与第一同构定理

在群论里，能用来作商的子结构不是任意子群，而是**正规子群**。在环论里，能用来作商的子结构不是任意子环，而是**理想**（ideal）。

**定义（理想）**　交换环 $R$ 的子集 $I$ 称为**理想**，如果：

1. $(I, +)$ 是 $(R, +)$ 的加法子群（即 $0 \in I$，且 $a,b \in I \implies a - b \in I$）；
2. **吸收性**：对所有 $r \in R$ 和 $a \in I$，都有 $ra \in I$。

为什么需要吸收性？我们想在加法商群 $R/I = \{a + I \colon a \in R\}$ 上定义乘法 $(a+I)(b+I) = ab + I$。若换用代表元 $a+i_1$ 与 $b+i_2$（$i_1, i_2 \in I$），则

$$
(a + i_1)(b + i_2) = ab + (a i_2 + b i_1 + i_1 i_2).
$$

要让括号里的误差项始终落在 $I$ 里，恰恰需要 $r \cdot I \subseteq I$！验证良定义后，交换律、结合律、分配律和单位元 $1+I$ 全部从 $R$ 自动继承，$R/I$ 成为一个交换含幺环，称为**商环**（quotient ring）。注意：$R/I$ 是零环当且仅当 $1 \in I$，也当且仅当 $I = R$。

**环同态** $\varphi\colon R \to S$ 是保持加法、乘法和单位元的映射：$\varphi(a+b)=\varphi(a)+\varphi(b)$，$\varphi(ab)=\varphi(a)\varphi(b)$，$\varphi(1_R)=1_S$。它的核 $\ker \varphi = \{r \in R \colon \varphi(r) = 0\}$ 一定是 $R$ 的理想（吸收性：$\varphi(ra) = \varphi(r)\varphi(a) = \varphi(r)\cdot 0 = 0$）。完全仿照群的情形，可得：

**定理（环的第一同构定理）**　设 $\varphi\colon R \to S$ 是环同态，则 $\ker \varphi$ 是 $R$ 的理想，且

$$
\boxed{\;R / \ker \varphi \;\cong\; \operatorname{im} \varphi, \qquad r + \ker \varphi \mapsto \varphi(r).\;}
$$

**证明**　前已由群的第一同构定理知 $\bar{\varphi}\colon R/\ker\varphi \to \operatorname{im}\varphi$ 是加法群同构。只需补验保持乘法和单位元：$\bar{\varphi}((a+I)(b+I)) = \bar{\varphi}(ab+I) = \varphi(ab) = \varphi(a)\varphi(b) = \bar{\varphi}(a+I)\bar{\varphi}(b+I)$，且 $\bar{\varphi}(1_R + I) = \varphi(1_R) = 1_S$。 $\square$

此外有一个极其有用的**对应定理**：自然投射 $\pi\colon R \to R/I$ 在"$R$ 中包含 $I$ 的理想"与"$R/I$ 中的全体理想"之间建立保包含关系的双射（$J \mapsto J/I$）。

### 主理想与多项式环

给定元素 $a_1, \dots, a_k \in R$，它们**生成的理想**是所有 $R$-线性组合：

$$
(a_1, \dots, a_k) = \{r_1 a_1 + \cdots + r_k a_k \colon r_1, \dots, r_k \in R\}.
$$

只由单个元素生成的理想 $(a) = aR = \{ra \colon r \in R\}$ 称为**主理想**（principal ideal）。

- 在整数环 $\mathbb{Z}$ 中，每个理想都是主理想：若 $I \ne (0)$，取 $I$ 中最小正整数 $d$，由带余除法知任何 $a \in I$ 写成 $a = qd + r$（$0 \le r \lt d$）必有 $r = a - qd \in I$，从而 $r = 0$，故 $I = (d)$。
- 在**域上的一元多项式环** $k[x]$ 中，每个理想也都是主理想：把"最小正整数"换成"非零多项式中次数最低者" $f$，由多项式带余除法完全同样证得 $I = (f)$！
- 但在**整环上的多元（或整系数）多项式环**如 $\mathbb{Z}[x]$、$\mathbb{Z}[x_1,\dots,x_m]$ 中，并非所有理想都是主理想！例如 $\mathbb{Z}[x]$ 中的理想 $I = (2, x) = \{2f(x) + x g(x)\}$（即常数项为偶数的整系数多项式）就不是主理想：反设 $(2,x) = (h)$，则 $h \mid 2$，故 $h \in \{\pm 1, \pm 2\}$；若 $h = \pm 1$ 则 $1 \in (2,x)$（常数项为奇数，矛盾）；若 $h = \pm 2$ 则 $2 \mid x$（矛盾）。

---

## 4. 素理想与极大理想

理想中最耀眼的两类是**素理想**和**极大理想**，它们把"素数"的概念推广到了任意交换环。

**定义**　设 $R$ 是交换含幺环，$I \subsetneq R$ 是真理想（即 $I \ne R$，等价于 $1 \notin I$）。

1. 若对所有 $a, b \in R$，$ab \in I \implies a \in I$ 或 $b \in I$，则称 $I$ 为**素理想**（prime ideal），常记作 $\mathfrak{p}$。
2. 若不存在真理想 $J$ 满足 $I \subsetneq J \subsetneq R$，则称 $I$ 为**极大理想**（maximal ideal），常记作 $\mathfrak{m}$。

为什么整数里素数 $p$ 生成的理想 $(p)$ 恰好是素理想？因为 $p \mid ab \implies p \mid a$ 或 $p \mid b$！下面两条等价刻画把素理想、极大理想与商环的结构直接锁死：

**定理（素理想与极大理想的商环刻画）**　设 $R$ 是交换含幺环，则：

$$
\boxed{\;\begin{aligned}
\mathfrak{p} \text{ 是素理想} &\iff R/\mathfrak{p} \text{ 是整环}, \\
\mathfrak{m} \text{ 是极大理想} &\iff R/\mathfrak{m} \text{ 是域}.
\end{aligned}\;}
$$

**证明**　先证第一条。记 $\bar{r} = r + \mathfrak{p} \in R/\mathfrak{p}$。注意到 $\mathfrak{p} \ne R \iff \bar{1} \ne \bar{0}$，而 $\bar{a}\bar{b} = \bar{0} \iff ab \in \mathfrak{p}$。因此：

$$
R/\mathfrak{p} \text{ 无零因子} \iff (\bar{a}\bar{b} = \bar{0} \implies \bar{a} = \bar{0} \text{ 或 } \bar{b} = \bar{0}) \iff (ab \in \mathfrak{p} \implies a \in \mathfrak{p} \text{ 或 } b \in \mathfrak{p}).
$$

故 $R/\mathfrak{p}$ 是整环 $\iff \mathfrak{p}$ 是素理想。

再证第二条。首先观察一个简单事实：交换含幺环 $S$（$1_S \ne 0_S$）是域 $\iff S$ 只有两个理想 $(0)$ 和 $S$。原因：若 $S$ 是域，任何非零理想 $J$ 含某个 $u \ne 0$，于是 $1 = u^{-1}u \in J$，故 $J = S$；反之，若 $S$ 只有 $(0)$ 与 $S$ 两个理想，对任意非零 $a \in S$，非零理想 $(a)$ 必等于 $S$，故 $1 \in (a)$，即存在 $b$ 使 $ab = 1$，$a$ 可逆。

结合对应定理，对真理想 $\mathfrak{m} \subsetneq R$（等价于 $R/\mathfrak{m} \ne \{0\}$）：

$$
\mathfrak{m} \text{ 极大} \iff R \text{ 中介于 } \mathfrak{m} \text{ 与 } R \text{ 之间的理想只有 } \mathfrak{m}, R \iff R/\mathfrak{m} \text{ 的理想只有 } (0), R/\mathfrak{m} \iff R/\mathfrak{m} \text{ 是域}. \;\square
$$

**推论**　**每个极大理想都是素理想。**（因为每个域都是整环。）

反过来不成立！把 $\mathbb{Z}$ 和 $\mathbb{Z}[x]$ 摆在一起对照最为透彻：

| 环 $R$ | 理想 $I$ | 商环 $R/I$ | 素理想？ | 极大理想？ |
| :--- | :--- | :--- | :--- | :--- |
| $\mathbb{Z}$ | $(0)$ | $\mathbb{Z}$（整环非域） | 是 | 否 |
| $\mathbb{Z}$ | $(p)$（$p$ 素数） | $\mathbb{F}_p$（域） | 是 | 是 |
| $\mathbb{Z}$ | $(6)$ | $\mathbb{Z}/6\mathbb{Z}$（有零因子） | 否 | 否 |
| $\mathbb{Z}[x]$ | $(x)$ | $\mathbb{Z}$（整环非域） | 是 | 否 |
| $\mathbb{Z}[x]$ | $(2, x)$ | $\mathbb{F}_2$（域） | 是 | 是 |
| $k[x]$ | $(f)$（$f$ 不可约） | $k[x]/(f)$（域） | 是 | 是 |

从表格里能一眼看出 $\mathbb{Z}[x]$ 里的 $(2,x)$：投射 $\varphi\colon \mathbb{Z}[x] \to \mathbb{F}_2$，$f(x) \mapsto f(0) \bmod 2$，是满同态且核正是 $(2,x)$，于是 $\mathbb{Z}[x]/(2,x) \cong \mathbb{F}_2$ 是域，瞬间判定 $(2,x)$ 极大！

---

## 5. PID、UFD 与唯一分解的破灭

我们在小学就知道每个大于 $1$ 的整数都可以唯一分解成素数之积。推广到一般整环 $R$，先区分两个容易混淆的概念（设 $a \in R$ 为非零非单位元）：

- **不可约元**（irreducible）：若 $a = bc$，则 $b$ 或 $c$ 必为单位。("不能再拆"。)
- **素元**（prime）：若 $a \mid bc$，则 $a \mid b$ 或 $a \mid c$——等价于主理想 $(a)$ 是素理想。("整除乘积必整除因子"。)

若 $a = ub$（$u \in R^\times$），称 $a$ 与 $b$ **相伴**（associate）。定义两类好环：

- **主理想整环（PID）**：每个理想都是主理想的整环（如 $\mathbb{Z}$、$k[x]$、$\mathbb{Z}[i]$）。
- **唯一分解整环（UFD）**：每个非零非单位元都能写成不可约元之积，且在不计次序与相伴的意义下唯一。

**关系链**：$\text{域} \implies \text{PID} \implies \text{UFD} \implies \text{整环}$。

- 在任意整环中，**素元必不可约**：若 $p = bc$，由 $p \mid bc$ 不妨设 $p \mid b$，即 $b = pr$，于是 $p = prc$，消去 $p$ 得 $rc = 1$，故 $c$ 为单位。
- 在 **PID** 中，**不可约元必为素元**：若 $p$ 不可约且 $(p) \subseteq (d) \subseteq R$，则 $p = dr$；因 $p$ 不可约，要么 $d$ 是单位（$(d)=R$），要么 $r$ 是单位（$(d)=(p)$）。故 $(p)$ 是极大理想，从而必为素理想，即 $p$ 是素元！
- **PID $\implies$ UFD**：存在性来自 PID 中不存在严格无穷升链 $I_1 \subsetneq I_2 \subsetneq \cdots$（因为并集 $\bigcup I_n$ 仍是理想，必为某个 $(a)$，而 $a$ 落在某个 $I_N$ 中，此后全相等）；若某个元素不能拆成不可约元之积，就可不断拆出更严格的主理想升链，矛盾。唯一性则直接依赖"不可约元 = 素元"对因子个数作归纳。

### 经典反例：$\mathbb{Z}[\sqrt{-5}]$ 中唯一分解失效

考虑整环 $R = \mathbb{Z}[\sqrt{-5}] = \{a + b\sqrt{-5} \colon a, b \in \mathbb{Z}\}$，定义乘性范数

$$
N(a + b\sqrt{-5}) = (a + b\sqrt{-5})(a - b\sqrt{-5}) = a^2 + 5b^2 \in \mathbb{Z}_{\ge 0},
$$

它满足 $N(\alpha\beta) = N(\alpha)N(\beta)$，且 $\alpha$ 是单位 $\iff N(\alpha) = 1$（若 $\alpha\beta=1$ 则 $N(\alpha)N(\beta)=1$，只能 $N(\alpha)=1$）。解 $a^2 + 5b^2 = 1$ 知 $R^\times = \{\pm 1\}$。

现在看数字 $6$ 的两种分解：

$$
\boxed{\;6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}).\;}
$$

检查四个因子的范数：$N(2) = 4$，$N(3) = 9$，$N(1 \pm \sqrt{-5}) = 6$。

1. **没有范数为 $2$ 或 $3$ 的元素**：因为 $a^2 + 5b^2 = 2$ 或 $3$ 在整数里无解（$b \ne 0$ 时至少为 $5$，而 $2, 3$ 都不是平方数）。
2. **四个因子全是不可约元**：若 $2 = \alpha\beta$ 且都非单位，则 $N(\alpha)N(\beta) = 4$ 且都 $\gt 1$，只能 $N(\alpha) = 2$，不可能！同理 $3$ 的非平凡分解需范数为 $3$，$1 \pm \sqrt{-5}$ 的非平凡分解需范数为 $2, 3$，统统不可能！
3. **两套分解不相伴**：由于单位只有 $\pm 1$，$2$ 的相伴元是 $\pm 2$，不是 $\pm(1 \pm \sqrt{-5})$。

因此 **$\mathbb{Z}[\sqrt{-5}]$ 不是 UFD**，也就当然不是 PID！并且这里 $2$ 是**不可约元但不是素元**：$2 \mid (1+\sqrt{-5})(1-\sqrt{-5})$，却既不整除 $1+\sqrt{-5}$ 也不整除 $1-\sqrt{-5}$。

> **历史伏笔**：正是为了拯救 $\mathbb{Z}[\sqrt{-5}]$ 这类数域整数环的唯一分解，Kummer 和 Dedekind 发明了**理想**！在 Dedekind 整环（如数域的整数环 $\mathcal{O}_K$）里，元素分解未必唯一，但**每个非零理想都可以唯一分解成素理想的乘积**！比如在 $\mathbb{Z}[\sqrt{-5}]$ 中，$(6) = \mathfrak{p}_2^2 \mathfrak{p}_3 \mathfrak{p}_3'$，其中 $\mathfrak{p}_2 = (2, 1+\sqrt{-5})$、$\mathfrak{p}_3 = (3, 1+\sqrt{-5})$、$\mathfrak{p}_3' = (3, 1-\sqrt{-5})$ 都是素理想！

---

## 6. 中国剩余定理（CRT）

把两个理想**互素**定义为 $I + J = R$（即存在 $x \in I, y \in J$ 使 $x + y = 1$）。例如在 $\mathbb{Z}$ 中 $(m) + (n) = (\gcd(m,n))$，故 $(m) + (n) = \mathbb{Z} \iff \gcd(m,n) = 1$。

**定理（中国剩余定理）**　设 $I_1, \dots, I_k$ 是交换含幺环 $R$ 中两两互素的理想（对所有 $i \ne j$ 有 $I_i + I_j = R$），则自然映射

$$
\varphi\colon R \to R/I_1 \times \cdots \times R/I_k, \qquad r \mapsto (r + I_1, \dots, r + I_k)
$$

是满环同态，其核为 $I_1 \cap \cdots \cap I_k = I_1 \cdots I_k$，从而诱导出环同构

$$
\boxed{\;R / (I_1 \cdots I_k) \;\cong\; R/I_1 \times \cdots \times R/I_k.\;}
$$

**证明（以 $k = 2$ 为核心，多理想由归纳同理）**　显然 $\varphi$ 是环同态，且 $\ker \varphi = \{r \colon r \in I_1 \text{ 且 } r \in I_2\} = I_1 \cap I_2$。

1. **证明 $I_1 \cap I_2 = I_1 I_2$**：$I_1 I_2 \subseteq I_1 \cap I_2$ 总是成立（吸收性）。反之，因 $I_1 + I_2 = R$，取 $x \in I_1, y \in I_2$ 使 $x + y = 1$。对任意 $r \in I_1 \cap I_2$，有

$$
r = r(x + y) = xr + ry \in I_1 I_2,
$$

   因为 $x \in I_1, r \in I_2$ 故 $xr \in I_1 I_2$，$r \in I_1, y \in I_2$ 故 $ry \in I_1 I_2$。
2. **证明 $\varphi$ 满射**：对任意 $(a + I_1, b + I_2)$，仍用 $x + y = 1$（$x \in I_1, y \in I_2$），构造 $r = ay + bx$。于是：

$$
r = a(1 - x) + bx = a + (b-a)x \equiv a \pmod{I_1},
$$

$$
r = ay + b(1 - y) = b + (a-b)y \equiv b \pmod{I_2}.
$$

   故 $\varphi(r) = (a + I_1, b + I_2)$！

对一般 $k$，只需证明 $I_1$ 与 $J = I_2 \cdots I_k$ 互素：对每个 $j \ge 2$ 写 $x_j + y_j = 1$（$x_j \in I_1, y_j \in I_j$），全部相乘展开即得 $1 \in I_1 + I_2 \cdots I_k$。随后对 $k$ 作归纳并应用第一同构定理即证。 $\square$

两个立即可用的特例：

- 整数环：若 $m, n$ 互素，则 $\mathbb{Z}/mn\mathbb{Z} \cong \mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$，同时对单位群给出 $(\mathbb{Z}/mn\mathbb{Z})^\times \cong (\mathbb{Z}/m\mathbb{Z})^\times \times (\mathbb{Z}/n\mathbb{Z})^\times$，由此立即得 $\varphi(mn) = \varphi(m)\varphi(n)$！
- 多项式环：若 $f, g \in k[x]$ 互素，则 $k[x]/(fg) \cong k[x]/(f) \times k[x]/(g)$。

---

## 7. 核心亮点：圆 $x^2 + y^2 = 1$ 的坐标环与"圆的素数"

学抽象代数最激动人心的时刻，是发现**多项式环的商环就是几何图形上的函数环，而它的素理想与极大理想就是图形上的"素数"和"点"**。

考虑圆 $C\colon x^2 + y^2 = 1$ 的整系数**坐标环**：

$$
\boxed{\;R = \mathbb{Z}[x, y] / (x^2 + y^2 - 1).\;}
$$

这里的每个元素都可以看作一个"整系数多项式函数 $f(x,y)$，只是规定只要在圆上满足 $x^2 + y^2 = 1$，两个多项式就视为同一个函数"。例如 $x^2$ 与 $1 - y^2$ 在 $R$ 里完全相等。

现在问一个听起来很科幻的问题：**环 $R$ 的素理想和极大理想是什么？** 这就是"圆 $C$ 上有哪些素数 / 闭点"！我们先用对应定理把 $R$ 的理想翻译成 $\mathbb{Z}[x,y]$ 中包含 $x^2 + y^2 - 1$ 的理想，并按它们包含哪个素数 $p \in \mathbb{Z}$ 来分类：

### 7.1 $\mathbb{F}_p$-有理点：$(p, x - a, y - b)$

设 $p$ 是素数，$(a, b) \in \mathbb{F}_p^2$ 满足 $a^2 + b^2 \equiv 1 \pmod p$。考虑 $R$ 中的理想 $\mathfrak{m} = (p, x - a, y - b)$（严格记作 $(p, \bar{x} - \bar{a}, \bar{y} - \bar{b})$，简写时省略横线）。计算商环：

$$
R / (p, x - a, y - b) \;\cong\; \mathbb{Z}[x,y] / (p, x - a, y - b, x^2 + y^2 - 1) \;\cong\; \mathbb{F}_p / (a^2 + b^2 - 1) = \mathbb{F}_p.
$$

因为 $\mathbb{F}_p$ 是域，所以 $\mathfrak{m}$ 是**极大理想**！它正好对应"圆在模 $p$ 意义下的一个解 $(a, b) \in C(\mathbb{F}_p)$"：

- $p = 5$ 时，模 $5$ 的平方只有 $0, 1, 4$，解 $a^2 + b^2 \equiv 1 \pmod 5$ 恰有 $4$ 个：$(1,0), (4,0), (0,1), (0,4)$，对应 $4$ 个极大理想 $(5, x-1, y)$、$(5, x-4, y)$、$(5, x, y-1)$、$(5, x, y-4)$。
- $p = 3$ 时，解 $a^2 + b^2 \equiv 1 \pmod 3$ 恰有 $4$ 个：$(1,0), (2,0), (0,1), (0,2)$，对应 $4$ 个极大理想 $(3, x-1, y)$ 等。
- $p = 2$ 时，解有 $2$ 个：$(1,0)$ 和 $(0,1)$，对应 $(2, x-1, y)$ 和 $(2, x, y-1)$。

### 7.2 真正"不落在 $\mathbb{F}_p$ 里"的闭点：共轭点对

圆上还有更妙的极大理想，它们的剩余域不是 $\mathbb{F}_p$，而是**有限扩域** $\mathbb{F}_{p^2}$！

在 $p = 3$ 上看一个完全算得清的例子：取理想

$$
\mathfrak{m} = (3, \; y - x, \; x^2 + 1) \subseteq R.
$$

先验算一个 $\mathbb{Z}[x,y]$ 中的恒等式：

$$
x^2 + y^2 - 1 = (y - x)(y + x) + 2(x^2 + 1) - 3.
$$

这意味着一旦模掉 $3$、$y - x$ 和 $x^2 + 1$，圆的方程 $x^2 + y^2 - 1$ 就自动变成 $0$！（等价写法：$(3, y-x, 2x^2-1)$，因为模 $3$ 下 $2x^2 - 1 \equiv -(x^2 + 1)$。）因此商环为

$$
R / \mathfrak{m} \;\cong\; \mathbb{F}_3[x, y] / (y - x, x^2 + 1) \;\cong\; \mathbb{F}_3[x] / (x^2 + 1).
$$

检验 $x^2 + 1$ 在 $\mathbb{F}_3$ 上有没有根：$0^2+1=1$，$1^2+1=2$，$2^2+1=2$，全非零！二次多项式无根即不可约，所以 $(x^2 + 1)$ 是 $\mathbb{F}_3[x]$ 的极大理想，商环 $\mathbb{F}_3[x]/(x^2+1) \cong \mathbb{F}_9$ 是一个 **9 元域**！

由此可知 $\mathfrak{m} = (3, y-x, x^2+1)$ 是 $R$ 的一个货真价实的**极大理想**！它代表什么几何对象？令 $i \in \mathbb{F}_9$ 满足 $i^2 = -1$，那么 $(i, i)$ 和 $(-i, -i)$ 满足 $i^2 + i^2 = -2 \equiv 1 \pmod 3$，是一对在 $\mathbb{F}_3$ 里看不见、只在 $\mathbb{F}_9$ 里才现身的**共轭点**！因为 $\mathbb{Z}$-系数多项式分不开 $i$ 和 $-i$，它们在 $R$ 中被打包成了**同一个极大理想** $\mathfrak{m}$！

同理，在 $p = 5$ 上，取 $\mathfrak{m}' = (5, y - x, x^2 - 3)$：恒等式 $x^2 + y^2 - 1 = (y-x)(y+x) + 2(x^2-3) + 5$ 表明商环为 $\mathbb{F}_5[x]/(x^2 - 3) \cong \mathbb{F}_{25}$（因 $3$ 不是模 $5$ 的平方），对应 $\mathbb{F}_{25}$ 中的一对共轭点 $(\sqrt{3}, \sqrt{3})$ 与 $(-\sqrt{3}, -\sqrt{3})$。

### 7.3 非极大的素理想：曲线本身

$R$ 里还有不是极大、但仍是素理想的"大对象"：

- **$(0)$**：$R$ 本身是整环（$x^2+y^2-1$ 在 $\mathbb{Q}[x,y]$ 中不可约且本原），故 $(0)$ 是素理想——它代表整张圆在 $\mathbb{Z}$ 上的"泛型点"。
- **$(p)$（$p$ 为奇素数）**：商环 $R/(p) \cong \mathbb{F}_p[x,y]/(x^2+y^2-1)$。它在 $\overline{\mathbb{F}}_p$ 上换成 $u = x+iy, v = x-iy$ 后方程变成 $uv = 1$，显然不可约，故 $R/(p)$ 是整环！因此 $(p)$ 是素理想，但它不是极大理想（商环无限）——它代表"模 $p$ 后的那整条圆 $C_{\mathbb{F}_p}$"。
- **$p = 2$ 的例外**：模 $2$ 时 $x^2 + y^2 - 1 \equiv (x + y - 1)^2 \pmod 2$，于是 $R/(2) \cong \mathbb{F}_2[x,y]/((x+y-1)^2)$ 含有**非零幂零元** $\overline{x+y-1}$（它的平方为 $0$）！所以 $(2)$ **不是**素理想，对应的极小素理想是 $(2, x + y - 1)$，商环为 $\mathbb{F}_2[x]$。几何上，这意味着圆在素数 $2$ 处发生"坏约化"——变成了一根重线！

| 理想（在 $R = \mathbb{Z}[x,y]/(x^2+y^2-1)$ 中） | 商环 | 类型 | 几何含义 |
| :--- | :--- | :--- | :--- |
| $(0)$ | $R$（整环） | 素理想，非极大 | 整张圆的泛型点 |
| $(p)$（$p$ 奇素数） | $\mathbb{F}_p[x,y]/(x^2+y^2-1)$ | 素理想，非极大 | 模 $p$ 的圆 $C_{\mathbb{F}_p}$ |
| $(2)$ | $\mathbb{F}_2[x,y]/((x+y-1)^2)$ | 非素理想（含幂零元） | 模 $2$ 处的坏约化（重线） |
| $(p, x-a, y-b)$（$a^2+b^2\equiv 1\pmod p$） | $\mathbb{F}_p$ | 极大理想 | $C(\mathbb{F}_p)$ 中的有理点 $(a,b)$ |
| $(3, y-x, x^2+1)$ | $\mathbb{F}_9$ | 极大理想 | $C(\mathbb{F}_9)$ 中的共轭点对 $\{(i,i),(-i,-i)\}$ |
| $(5, y-x, x^2-3)$ | $\mathbb{F}_{25}$ | 极大理想 | $C(\mathbb{F}_{25})$ 中的共轭点对 $\{(\pm\sqrt{3},\pm\sqrt{3})\}$ |

这就是 Grothendieck 的**概形**（scheme）思想的第一次亮相：一个交换环 $R$ 的全体素理想构成几何空间 $\operatorname{Spec} R$！详细的展开将在代数几何书 [概形与点函子](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md) 中正式登场。

---

## 8. 小结

- **交换含幺环 $\supset$ 整环 $\supset$ 域**；有限整环必为域。
- **理想**的吸收性保证商环 $R/I$ 乘法良定义；第一同构定理给出 $R / \ker \varphi \cong \operatorname{im} \varphi$。
- **核心判定定理**：$\mathfrak{p}$ 素 $\iff R/\mathfrak{p}$ 是整环；$\mathfrak{m}$ 极大 $\iff R/\mathfrak{m}$ 是域。极大理想必为素理想。
- **PID $\implies$ UFD**（因为 PID 中不可约元 = 素元且无无穷理想升链）；$\mathbb{Z}[\sqrt{-5}]$ 中 $6 = 2\cdot 3 = (1+\sqrt{-5})(1-\sqrt{-5})$ 说明唯一分解可以失败。
- **中国剩余定理**：若 $I_1, \dots, I_k$ 两两互素，则 $R/(I_1\cdots I_k) \cong \prod_i R/I_i$。
- 在圆的坐标环 $\mathbb{Z}[x,y]/(x^2+y^2-1)$ 中，极大理想既有 $\mathbb{F}_p$-有理点 $(p,x-a,y-b)$，也有 $\mathbb{F}_{p^2}$-共轭点对如 $(3, y-x, x^2+1)$，它们共同构成"圆的素数"。

---

## 自检问题

**1.** 证明 $\mathbb{Z}[i] = \{a + bi \colon a,b \in \mathbb{Z}\}$ 是整环，但 $2$ 在 $\mathbb{Z}[i]$ 中不是素元（顺便分解它）。再证明 $\mathbb{Z}[i]/(2)$ 不是域且含非零幂零元。

<details markdown="1"><summary>点击显示答案</summary>

$\mathbb{Z}[i]$ 是域 $\mathbb{C}$ 的含幺子环，子环继承无零因子性，故 $\mathbb{Z}[i]$ 是整环。

注意到 $2 = (1 + i)(1 - i)$。用范数 $N(a+bi) = a^2 + b^2$ 检验：$N(1+i) = N(1-i) = 2 \gt 1$，故 $1 \pm i$ 都不是单位（单位需 $N=1$）。同时 $N(2) = 4 \gt 2$，所以 $2$ 不能整除 $1+i$ 也不能整除 $1-i$。因此 $2$ 既不是不可约元也不是素元。

在商环 $\mathbb{Z}[i]/(2)$ 中，元素 $\overline{1+i} \ne \bar{0}$（因为 $1+i \notin 2\mathbb{Z}[i]$），但

$$
(\overline{1+i})^2 = \overline{(1+i)^2} = \overline{2i} = \bar{0}.
$$

故 $\overline{1+i}$ 是非零幂零元（当然也是零因子），从而 $\mathbb{Z}[i]/(2)$ 连整环都不是，更不是域。

</details>

**2.** 在多项式环 $\mathbb{R}[x,y]$ 中，判断理想 $I = (x^2 + 1)$ 和 $J = (x^2 + 1, y - 3)$ 分别是素理想、极大理想还是都不是。

<details markdown="1"><summary>点击显示答案</summary>

对于 $I = (x^2 + 1)$，商环为

$$
\mathbb{R}[x,y] / (x^2 + 1) \;\cong\; (\mathbb{R}[x]/(x^2+1))[y] \;\cong\; \mathbb{C}[y].
$$

$\mathbb{C}[y]$ 是整环但不是域（$y$ 不可逆），因此 $I$ 是**素理想但不是极大理想**。

对于 $J = (x^2 + 1, y - 3)$，商环为

$$
\mathbb{R}[x,y] / (x^2 + 1, y - 3) \;\cong\; \mathbb{C}[y] / (y - 3) \;\cong\; \mathbb{C}.
$$

$\mathbb{C}$ 是域，因此 $J$ 是**极大理想**（从而也是素理想）。

</details>

**3.** 用中国剩余定理求一个整数 $x$，使得 $x \equiv 2 \pmod 3$，$x \equiv 3 \pmod 5$，$x \equiv 2 \pmod 7$，并写出全部整数解。

<details markdown="1"><summary>点击显示答案</summary>

模数 $3, 5, 7$ 两两互素，总模数为 $M = 3 \times 5 \times 7 = 105$。记 $M_1 = 35, M_2 = 21, M_3 = 15$，分别求它们模对应小模数的逆元：
- $35 \equiv 2 \pmod 3$，逆元为 $2$（因 $2 \times 2 = 4 \equiv 1$），故 $e_1 = 35 \times 2 = 70$；
- $21 \equiv 1 \pmod 5$，逆元为 $1$，故 $e_2 = 21 \times 1 = 21$；
- $15 \equiv 1 \pmod 7$，逆元为 $1$，故 $e_3 = 15 \times 1 = 15$。

显然 $(e_1, e_2, e_3)$ 模 $(3, 5, 7)$ 依次为 $(1,0,0), (0,1,0), (0,0,1)$。构造特解：

$$
x_0 = 2 \cdot 70 + 3 \cdot 21 + 2 \cdot 15 = 140 + 63 + 30 = 233 \equiv 23 \pmod{105}.
$$

验证：$23 = 3\cdot 7 + 2$，$23 = 5\cdot 4 + 3$，$23 = 7\cdot 3 + 2$，全部满足！由 CRT 唯一性，全部整数解为 $x \equiv 23 \pmod{105}$（即 $x = 23 + 105k$，$k \in \mathbb{Z}$）。

</details>

**4.** 在 $\mathbb{Z}[\sqrt{-5}]$ 中验证 $\mathfrak{p}_2 = (2, 1 + \sqrt{-5})$ 是极大理想，并证明 $\mathfrak{p}_2^2 = (2)$。

<details markdown="1"><summary>点击显示答案</summary>

构造映射 $\varphi\colon \mathbb{Z}[\sqrt{-5}] \to \mathbb{F}_2$ 为 $\varphi(a + b\sqrt{-5}) = (a + b) \bmod 2$。验证是环同态：加法明显保持，对乘法：

$$
(a+b\sqrt{-5})(c+d\sqrt{-5}) = (ac - 5bd) + (ad + bc)\sqrt{-5},
$$

模 $2$ 下系数之和为 $(ac + bd) + (ad + bc) = (a+b)(c+d) \bmod 2$，故保持乘法且 $\varphi(1)=1$！明显满射。

计算 $\ker \varphi$：$a + b$ 为偶数 $\iff a = 2k + b$，于是 $a + b\sqrt{-5} = 2k + b(1 + \sqrt{-5}) \in (2, 1 + \sqrt{-5})$；反之 $2$ 与 $1+\sqrt{-5}$ 都在 $\ker \varphi$ 内。故 $\ker \varphi = \mathfrak{p}_2$，由第一同构定理得 $\mathbb{Z}[\sqrt{-5}]/\mathfrak{p}_2 \cong \mathbb{F}_2$，是域，所以 $\mathfrak{p}_2$ 是极大理想。

计算乘积理想 $\mathfrak{p}_2^2$：由生成元相乘得

$$
\mathfrak{p}_2^2 = (4, \; 2(1+\sqrt{-5}), \; (1+\sqrt{-5})^2) = (4, \; 2+2\sqrt{-5}, \; -4 + 2\sqrt{-5}).
$$

每个生成元都能被 $2$ 整除，故 $\mathfrak{p}_2^2 \subseteq (2)$。另一方面，

$$
2 = (2 + 2\sqrt{-5}) - (-4 + 2\sqrt{-5}) - 4 \in \mathfrak{p}_2^2,
$$

故 $(2) \subseteq \mathfrak{p}_2^2$。因此 $\mathfrak{p}_2^2 = (2)$！这正是理想唯一分解如何"修复"了 $2$ 不是素元的问题。

</details>

**5.** 证明：在圆的坐标环 $R = \mathbb{Z}[x,y]/(x^2 + y^2 - 1)$ 中，理想 $\mathfrak{m} = (7, x - 2, y - 3)$ 不是真理想（即等于整个 $R$）；再给出一个商环同构于 $\mathbb{F}_{49}$ 的 $R$ 的极大理想并验证。

<details markdown="1"><summary>点击显示答案</summary>

1. 对于 $\mathfrak{m} = (7, x - 2, y - 3)$：在 $R$ 中 $x^2 + y^2 - 1 = 0$。代入 $x = (x-2) + 2$，$y = (y-3) + 3$，展开得

$$
0 = x^2 + y^2 - 1 \equiv 2^2 + 3^2 - 1 = 12 \pmod{(x-2, y-3)}.
$$

   因此 $12 \in \mathfrak{m}$。同时 $7 \in \mathfrak{m}$，因 $\gcd(7, 12) = 1$，有 $1 = 3\cdot 12 - 5\cdot 7 \in \mathfrak{m}$！故 $\mathfrak{m} = R$，不是真理想（几何上 $(2,3)$ 不在模 $7$ 的圆上）。

2. 构造商环为 $\mathbb{F}_{49}$ 的极大理想：找模 $7$ 的非平方元（平方模 $7$ 为 $0, 1, 2, 4$，故 $3, 5, 6$ 非平方）。仿照前文设 $y = x$，要求 $2x^2 \equiv 1 \pmod 7$，即 $x^2 \equiv 4 \pmod 7$（有根 $\pm 2$，不行！）。改设 $y = 2x$，要求 $x^2 + (2x)^2 = 5x^2 \equiv 1 \pmod 7$；因 $5 \cdot 3 = 15 \equiv 1 \pmod 7$，即要求 $x^2 \equiv 3 \pmod 7$！而 $3$ 是模 $7$ 的非平方元，故 $x^2 - 3$ 在 $\mathbb{F}_7[x]$ 上不可约！

   于是取 $\mathfrak{n} = (7, y - 2x, x^2 - 3)$。验证恒等式：

$$
x^2 + y^2 - 1 = (y - 2x)(y + 2x) + 5(x^2 - 3) + 14.
$$

   因 $14 = 2 \cdot 7$，商环为

$$
R / \mathfrak{n} \;\cong\; \mathbb{F}_7[x,y] / (y - 2x, x^2 - 3) \;\cong\; \mathbb{F}_7[x] / (x^2 - 3) \;\cong\; \mathbb{F}_{49}.
$$

   因为 $\mathbb{F}_{49}$ 是域，所以 $\mathfrak{n}$ 是 $R$ 的极大理想（对应 $\mathbb{F}_{49}$ 中的一对共轭点 $(\pm\sqrt{3}, \pm 2\sqrt{3})$）。

</details>

---

## 参考

- D. S. Dummit & R. M. Foote, *Abstract Algebra* (3rd ed.), Chapter 7 (Introduction to Rings), Chapter 8 (Euclidean Domains, PIDs, and UFDs), Chapter 9 (Polynomial Rings), §7.6 (Chinese Remainder Theorem).
- M. Artin, *Algebra* (2nd ed.), Chapter 11 (Rings), Chapter 12 (Factorization).
- 几何下游接口：本仓库 [概形与点函子](../../algebraic-geometry/docs/03-schemes-and-functor-of-points.md)。
