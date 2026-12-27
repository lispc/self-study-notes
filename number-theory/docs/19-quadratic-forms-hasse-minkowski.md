# 二次型与局部-全局原理：Hilbert 符号与 Hasse–Minkowski 定理

> **路线图位置**：数论与自守形式 · 第四篇（二次型、丢番图逼近与超越数论）· 第 19 章
> **前置知识**：[第 3s 章 Möbius 反演、二次互反律与二次扭转零密度](./03s-mobius-reciprocity-zero-density.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)（对比 $\text{Ш}$）、[第 17 章 代数数论深化：Hensel 引理](./17-dedekind-domains-ramification-local-fields.md)。
> **学习目标**：掌握非退化二次空间与 $\mathbb{Q}_p^\times/(\mathbb{Q}_p^\times)^2$ 的精确群结构（奇素数 $4$ 阶、$p=2$ 为 $8$ 阶）；掌握 Hilbert 符号 $(a,b)_v$ 的定义、双线性性与全部显式计算公式，**完整证明 Hilbert 乘积公式 $\prod_{v\le\infty}(a,b)_v = 1$ 等价于 Gauss 二次互反律及两补充律**；按维数 $n=2,3,4,\ge 5$ 掌握 **Hasse–Minkowski 局部-全局定理**（含 $n=3$ Legendre 递降完整证明与显式有解/无解算例）；了解 Hasse 不变量分类、Siegel–Weil 质量公式，并对比三次曲线 Selmer 反例（$\text{Ш}$ 的诞生）。

---

## 1. 一句话总结

**“局部都有解，全局必有解吗？”对于齐次二次方程（二次型），答案是响亮的“是”——这就是 Hasse–Minkowski 定理！它的核心引擎 Hilbert 符号不仅把 Gauss 二次互反律升华为极其简洁的乘积公式 $\prod_{v\le\infty}(a,b)_v = 1$，而且与三次曲线（如 Selmer 曲线）中局部-全局原理的破裂及 Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$ 形成了整个数论中最震撼的正反对照。**

---

## 2. 二次空间与局部平方商群 $\mathbb{Q}_p^\times / (\mathbb{Q}_p^\times)^2$

设 $K$ 是特征不为 $2$ 的域。$K$ 上的一个 **$n$ 元二次型**是齐次二次多项式 $Q(x_1,\dots,x_n) = \sum_{1\le i,j\le n} a_{ij} x_i x_j$（$a_{ij}=a_{ji}\in K$），伴随对称双线性型 $B(x,y) = \frac{1}{2}\big(Q(x+y)-Q(x)-Q(y)\big)$。当 $\det(a_{ij})\ne 0$ 时称 $Q$ **非退化**。

### 2.1 基本代数结构：对角化、各向同性与 Witt 消去

1. **对角化**：特征 $\ne 2$ 时，任意二次型经可逆线性换元都等价于对角型 $\langle a_1, \dots, a_n \rangle := a_1 x_1^2 + \cdots + a_n x_n^2$（$a_i \in K^\times$）。
2. **各向同性（isotropic）与双曲平面**：称 $Q$ **表示 $0$（各向同性）**，如果存在**非零**向量 $x \in K^n\setminus\{0\}$ 满足 $Q(x) = 0$。任何非退化各向同性二次型都能劈出一个**双曲平面** $\mathbb{H} := \langle 1, -1 \rangle$（等价于 $uv = 0$），即 $Q \cong \mathbb{H} \perp Q'$；而 $\mathbb{H}$ 能表示 $K$ 中**一切**数（令 $u=1, v=c$ 得 $uv = c$）。
3. **Witt 消去定理**：若 $Q_1 \perp Q \cong Q_2 \perp Q$（均为非退化），则 $Q_1 \cong Q_2$。由此每个非退化二次型唯一分解为 $Q \cong \mathbb{H}^{\perp m} \perp Q_{\mathrm{an}}$，其中 $Q_{\mathrm{an}}$ **各向异性**（无非零零点）。

### 2.2 $\mathbb{Q}_v^\times / (\mathbb{Q}_v^\times)^2$ 的精确结构

记 $\mathbb{Q}_\infty := \mathbb{R}$，用 $v$ 统一遍历所有素位（$v = \infty$ 或素数 $v = p$）。二次型等价类只依赖系数在**平方商群** $K^\times / (K^\times)^2$ 中的类！直接用 [第 17 章](./17-dedekind-domains-ramification-local-fields.md) 的 Hensel 引理算清每个 $\mathbb{Q}_v$：

1. **$v = \infty$（实数域 $\mathbb{R}$）**：$\mathbb{R}^\times / (\mathbb{R}^\times)^2 = \{+1, -1\} \cong \mathbb{Z}/2\mathbb{Z}$（阶为 $2$）。
2. **$v = p$（奇素数 $p \gt 2$）**：写 $x = p^k u$（$k\in\mathbb{Z}, u\in\mathbb{Z}_p^\times$）。由 Hensel 引理，单位 $u \in \mathbb{Z}_p^\times$ 是平方数 $\iff$ $u \bmod p$ 是 $\mathbb{F}_p^\times$ 中的平方数（即 $\left(\frac{u}{p}\right) = 1$）。因此：

$$\mathbb{Q}_p^\times / (\mathbb{Q}_p^\times)^2 = \langle p, u_0 \rangle \cong (\mathbb{Z}/2\mathbb{Z})^2 \quad (\text{阶为 } 4),$$

代表元为 $\{1, u_0, p, p u_0\}$，其中 $u_0 \in \mathbb{Z}_p^\times$ 是任一模 $p$ 非二次剩余。

3. **$v = 2$（$2$-进域 $\mathbb{Q}_2$）**：在 [第 17 章](./17-dedekind-domains-ramification-local-fields.md) 自检题 3 中我们刚用 Hensel 引理证明了：**奇数单位 $u \in \mathbb{Z}_2^\times$ 是平方数 $\iff u \equiv 1 \pmod 8$！** 因此 $\mathbb{Z}_2^\times / (\mathbb{Z}_2^\times)^2 \cong (\mathbb{Z}/8\mathbb{Z})^\times \cong (\mathbb{Z}/2\mathbb{Z})^2$（代表元 $\{1, -1, 5, -5\}$），乘上 $2^{\mathbb{Z}}/2^{2\mathbb{Z}}$ 立得：

$$\mathbb{Q}_2^\times / (\mathbb{Q}_2^\times)^2 = \langle 2, -1, 5 \rangle \cong (\mathbb{Z}/2\mathbb{Z})^3 \quad (\text{阶为 } 8)!$$

---

## 3. Hilbert 符号与 Gauss 二次互反律的等价形态

### 3.1 定义与全部显式公式

对于任意素位 $v \le \infty$ 与 $a, b \in \mathbb{Q}_v^\times$，定义 **Hilbert 符号 $(a, b)_v \in \{+1, -1\}$**：

$$\boxed{\;(a, b)_v := \begin{cases} +1, & \text{若方程 } ax^2 + by^2 = z^2 \text{ 在 } \mathbb{Q}_v \text{ 中有非零解 } (x,y,z), \\ -1, & \text{否则}. \end{cases}\;}$$

（等价于：$b$ 落在二次扩张 $\mathbb{Q}_v(\sqrt{a})/\mathbb{Q}_v$ 的范数群中！因此 $(a,b)_v$ 正是[第 18 章](./18-class-field-theory-chebotarev.md)局部 Artin 符号 $\theta_{\mathbb{Q}_v}(b)$ 在 $\sqrt{a}$ 上的作用值：$\theta_{\mathbb{Q}_v}(b)(\sqrt{a}) = (a,b)_v \sqrt{a}$！）

**基本性质**（全部由定义和上述局部类域论对应保证）：
- 对称性：$(a, b)_v = (b, a)_v$；
- 只依赖平方类：$(ac^2, bd^2)_v = (a, b)_v$；
- **双线性性**：$(a_1 a_2, b)_v = (a_1, b)_v (a_2, b)_v$；
- 退化恒等式：$(a, -a)_v = 1$ 且 $(a, 1-a)_v = 1$（分别取 $(1,1,0)$ 与 $(1,1,1)$）；
- **非退化性**：若对一切 $b \in \mathbb{Q}_v^\times$ 均有 $(a,b)_v = 1$，则 $a \in (\mathbb{Q}_v^\times)^2$。

**各素位显式计算公式**（写 $a = p^\alpha u,\, b = p^\beta v$，其中 $u, v \in \mathbb{Z}_p^\times$）：

| 素位 $v$ | Hilbert 符号 $(a, b)_v$ 的显式公式 | 简记 |
| --- | --- | --- |
| $v = \infty$ ($\mathbb{R}$) | $(a,b)_\infty = -1 \iff a \lt 0$ 且 $b \lt 0$ | 同负为 $-1$ |
| 奇素数 $p \gt 2$ | $(p^\alpha u, p^\beta v)_p = (-1)^{\alpha\beta \varepsilon(p)} \left(\dfrac{u}{p}\right)^\beta \left(\dfrac{v}{p}\right)^\alpha$ | $\varepsilon(p) := \dfrac{p-1}{2}$ |
| $v = 2$ | $(2^\alpha u, 2^\beta v)_2 = (-1)^{\varepsilon(u)\varepsilon(v) + \alpha\omega(v) + \beta\omega(u)}$ | $\varepsilon(u):=\dfrac{u-1}{2},\; \omega(u):=\dfrac{u^2-1}{8}$ |

（检验奇素数 $p$ 公式：$u, v \in \mathbb{Z}_p^\times$ 时 $\alpha=\beta=0 \implies (u,v)_p = +1$！原因：方程 $ux^2+vy^2=1$ 在 $\mathbb{F}_p$ 上，集合 $\{ux^2\}$ 与 $\{1-vy^2\}$ 各有 $(p+1)/2$ 个元素，由鸽巢原理必有交集，再由 Hensel 引理抬升到 $\mathbb{Z}_p$！而 $(u, p)_p = \left(\frac{u}{p}\right)$，$(p, p)_p = (p, -p)_p(p,-1)_p = (-1)^{(p-1)/2}$！最后 $p=2$ 的公式只需在生成元 $\{2, -1, 5\}$ 上逐对检查 6 次即可验证。）

### 3.2 Hilbert 乘积公式 $\iff$ 二次互反律！

**定理（Hilbert 乘积公式）**：对任意两个非零有理数 $a, b \in \mathbb{Q}^\times$，只有有限个素位上 $(a,b)_v = -1$，且所有素位之积恒为 $+1$：

$$\boxed{\;\prod_{v \le \infty} (a, b)_v = 1.\;}$$

**完整证明（并一眼看穿它就是二次互反律的宇宙版！）**：
由于 $(a,b)_v$ 关于 $a, b$ 都是双线性的，且 $\mathbb{Q}^\times$ 由 $\{-1\}$ 与全体素数 $\{2, 3, 5, 7, \dots\}$ 生成，我们只需在**全部生成元对** $(a, b)$ 上验证乘积为 $1$！

1. **$a = -1,\; b = -1$**：
   - $v = \infty$：$(-1,-1)_\infty = -1$；
   - $v = 2$：$\varepsilon(-1) = -1$，$(-1,-1)_2 = (-1)^{(-1)(-1)} = -1$；
   - 奇素数 $p$：$(-1,-1)_p = +1$。
   - 乘积：$(-1)(-1) = +1$！（自动成立！）

2. **$a = -1,\; b = p$（奇素数 $p$）**：
   - $v = \infty$：$+1$；
   - $v = 2$：$-1$ 与奇素数 $p$ 都是 $2$-进单位（$\alpha = \beta = 0$），且 $\varepsilon(-1) = -1$，故 $(-1, p)_2 = (-1)^{\varepsilon(-1)\varepsilon(p)} = (-1)^{\frac{p-1}{2}}$；
   - $v = p$：$(-1, p)_p = \left(\frac{-1}{p}\right)$；
   - 其他奇素数 $q \ne p$：均为 $+1$。
   - 乘积为 $1 \iff (-1)^{\frac{p-1}{2}} \left(\frac{-1}{p}\right) = 1 \iff$ **$\left(\frac{-1}{p}\right) = (-1)^{\frac{p-1}{2}}$（第一补充律！）**

3. **$a = 2,\; b = p$（奇素数 $p$）**：
   - $v = \infty$：$+1$；
   - $v = 2$：$\alpha = 1, \beta = 0, u = 1, v = p$，故 $(2, p)_2 = (-1)^{\omega(p)} = (-1)^{\frac{p^2-1}{8}}$；
   - $v = p$：$(2, p)_p = \left(\frac{2}{p}\right)$；
   - 其他奇素数 $q \ne p$：均为 $+1$。
   - 乘积为 $1 \iff (-1)^{\frac{p^2-1}{8}} \left(\frac{2}{p}\right) = 1 \iff$ **$\left(\frac{2}{p}\right) = (-1)^{\frac{p^2-1}{8}}$（第二补充律！）**

4. **$a = p,\; b = q$（两个不同奇素数 $p \ne q$）**：
   - $v = \infty$：$+1$；
   - $v = 2$：均为单位，$\alpha=\beta=0$，故 $(p, q)_2 = (-1)^{\varepsilon(p)\varepsilon(q)} = (-1)^{\frac{p-1}{2}\frac{q-1}{2}}$；
   - $v = p$：$(p, q)_p = \left(\frac{q}{p}\right)$；
   - $v = q$：$(p, q)_q = \left(\frac{p}{q}\right)$；
   - 其他奇素数 $\ell \ne p, q$：均为 $+1$。
   - 乘积为 $1 \iff (-1)^{\frac{p-1}{2}\frac{q-1}{2}} \left(\frac{q}{p}\right)\left(\frac{p}{q}\right) = 1 \iff$ **$\left(\frac{p}{q}\right)\left(\frac{q}{p}\right) = (-1)^{\frac{p-1}{2}\frac{q-1}{2}}$（Gauss 二次互反律！）**

5. **$a = -1, b = 2$ 与 $a = 2, b = 2$**：
   - $(-1,2)_v$：仅看 $v=2$ 得 $(-1)^{0 + 1\cdot\omega(-1) + 0} = (-1)^0 = +1$，其余全 $+1$；
   - $(2,2)_v = (2,-1)_v(2,-2)_v = (2,-1)_v \cdot 1 = +1$ 全为 $+1$！

（顺带也证明了任意 $(a,b)_v = -1$ 的个数总是**偶数**！这也正是[第 18 章](./18-class-field-theory-chebotarev.md)全局互反律 $\prod_v \theta_{\mathbb{Q}_v}(b)(\sqrt{a}) = \sqrt{a}$ 的显式体现。）

---

## 4. Hasse–Minkowski 定理（分维完整推进）

**定理（Hasse–Minkowski 定理，1923）**：设 $Q(x_1,\dots,x_n)$ 是 $\mathbb{Q}$ 上的非退化 $n$ 元二次型。则 $Q$ 在 $\mathbb{Q}$ 上各向同性（即 $Q(x)=0$ 有非零**有理**解），**当且仅当** $Q$ 在 $\mathbb{R}$ 上以及在**每一个** $p$-进域 $\mathbb{Q}_p$ 上都各向同性！

（等价表述：$Q$ 在 $\mathbb{Q}$ 上表示数 $c \in \mathbb{Q}^\times \iff Q$ 在一切 $\mathbb{Q}_v$ 上都表示 $c$，只需对 $Q \perp \langle -c \rangle$ 套用定理！）

下面按维数 $n = 2, 3, 4, \ge 5$ 一步步证完（这是 Serre《A Course in Arithmetic》第 IV 章的皇冠明珠！）：

### 4.1 $n = 2$：$ax^2 + by^2 = 0$

有非零解 $\iff -b/a$ 是平方数。若 $-b/a$ 在一切 $\mathbb{Q}_v$ 上都是平方数，则它必为正（$v=\infty$）且每个素数 $p$ 的赋值 $v_p(-b/a)$ 必为偶数（$v=p$）！由唯一分解，$-b/a$ 必是 $\mathbb{Q}$ 中的平方数！显然成立。

### 4.2 $n = 3$：Legendre 定理的完整递降证明

对角化、清分母并消去平方因子，不妨把方程化为 **Serre 标准形式**：

$$z^2 - a x^2 - b y^2 = 0 \qquad (a, b \in \mathbb{Z}\setminus\{0\} \text{ 均无平方因子},\; 1 \le \lvert a\rvert \le \lvert b\rvert).$$

（若某个系数为 $c \ne 1$，先用对角形 $ax^2+by^2+cz^2=0$ 两边同乘 $-c$ 并吸收 $c$ 到 $z$ 里，即可把主系数归一化为 $1$；再消去 $a, b$ 的平方因子。）

现在对系数绝对值之和 $m := \lvert a\rvert + \lvert b \rvert$ 做**无穷递降归纳**：

- **基础情形（$\lvert b\rvert = 1$）**：此时 $(a, b) \in \{(1,1),\; (1,-1),\; (-1,1)\}$（因为 $(-1,-1)$ 给出 $z^2+x^2+y^2=0$，在 $\mathbb{R}$ 上无非零解，被局部假设排除！）。这三组各自都有显式非零整数解：$(x,y,z) = (1,0,1),\; (1,0,1),\; (0,1,1)$！（验算：$1^2-1^2=0$，$1^2-1^2=0$，$1^2-1^2=0$。）

- **归纳递降步（$\lvert b\rvert \ge 2$）**：逐个检查整除 $b$ 的每个素数 $p$（因 $b$ 无平方因子，每个 $p$ 仅以一次幂出现）：
  - 若 $p$ 为奇素数且 $p \nmid a$：由局部有解知 $(a, b)_p = \left(\frac{a}{p}\right) = +1$，故 $a$ 是模 $p$ 的平方剩余，存在 $t_p$ 使 $t_p^2 \equiv a \pmod p$；
  - 若 $p$ 为奇素数且 $p \mid a$：直接取 $t_p = 0$，显然 $0^2 \equiv 0 \equiv a \pmod p$；
  - 若 $p = 2 \mid b$：直接取 $t_2 = a \bmod 2$，显然 $t_2^2 \equiv a \pmod 2$！

  由中国剩余定理拼出绝对值最小的整数 $t$（满足 $\lvert t \rvert \le \frac{\lvert b\rvert}{2}$）使得 $b \mid (t^2 - a)$。写 $t^2 - a = b b'$（$b' \in \mathbb{Z}$）。如果 $b' = 0$，则 $a = t^2$ 为平方数，原方程直接有解 $(x, y, z) = (1, 0, t)$！否则**估算 $\lvert b'\rvert$**：

$$\lvert b' \rvert = \frac{\lvert t^2 - a \rvert}{\lvert b \rvert} \le \frac{\frac{1}{4}b^2 + \lvert b\rvert}{\lvert b\rvert} = \frac{\lvert b\rvert}{4} + 1 \lt \lvert b \rvert \qquad (\text{因 } \lvert b\rvert \ge 2)!$$

  现在利用**二次域 $\mathbb{Q}(\sqrt{a})$ 的范数乘积恒等式**！因为 $b b' = t^2 - a = N_{\mathbb{Q}(\sqrt{a})/\mathbb{Q}}(t + \sqrt{a})$，这意味着 $b$ 能表成 $\mathbb{Q}(\sqrt{a})$ 的范数**当且仅当** $b'$ 能表成范数（若 $z_1^2 - ax_1^2 - b'y_1^2 = 0$，则把 $(z_1+x_1\sqrt{a})(t+\sqrt{a})$ 除以 $b'$ 即得原方程非零有理解，显式公式见自检题 5）。

  把 $b'$ 的平方因子全部除掉得无平方因子整数 $b''$（满足 $1 \le \lvert b''\rvert \le \lvert b'\rvert \lt \lvert b\rvert$）。而且新方程 $z^2 - ax^2 - b''y^2 = 0$ 在一切 $\mathbb{Q}_v$ 上依然有解（因为 $(a, b'')_v = (a, b)_v\,(a, t^2 - a)_v = (+1)(+1) = +1$！）。于是 $\lvert a\rvert + \lvert b''\rvert \lt \lvert a\rvert + \lvert b\rvert$ **严格下降**（若 $\lvert b''\rvert \lt \lvert a\rvert$ 则互换两元角色以维持 $\lvert a\rvert \le \lvert b\rvert$）！由无穷递降，必落回 $\lvert b\rvert = 1$，**$n = 3$ 证毕！**

**双算例正反对决！**
- **例 1：$x^2 - 2y^2 - 3z^2 = 0$**：检验 Hilbert 符号 $(2, 3)_v$：
  - $v = \infty$：$2 \gt 0, 3 \gt 0 \implies (2,3)_\infty = +1$（实数有解！）；
  - $v = 3$：$(2,3)_3 = \left(\frac{2}{3}\right) = -1$（**$\mathbb{Q}_3$ 上无解！**）；
  - $v = 2$：$(2,3)_2 = (-1)^{\omega(3)} = (-1)^{(9-1)/8} = -1$（$\mathbb{Q}_2$ 上也无解！验算乘积 $(+1)(-1)(-1) = +1$！）。
  - 结论：**无非零有理解！**
- **例 2：$x^2 - 2y^2 - 7z^2 = 0$**：检验 Hilbert 符号 $(2, 7)_v$：
  - $v = \infty$：$(2,7)_\infty = +1$；
  - $v = 7$：$(2,7)_7 = \left(\frac{2}{7}\right) = (-1)^{(49-1)/8} = +1$；
  - $v = 2$：$(2,7)_2 = (-1)^{\omega(7)} = +1$；
  - 其他奇素数 $p \ne 2, 7$：$(2,7)_p = +1$。
  - **处处有局部解！** 由 Hasse–Minkowski 定理必有有理解，一眼看出：**$(x, y, z) = (3, 1, 1)$**（验算 $3^2 - 2\cdot 1^2 - 7\cdot 1^2 = 9 - 2 - 7 = 0$！）

### 4.3 $n = 4$：Dirichlet 素数定理桥接回 $n = 3$

将 $Q$ 拆成两对变量之差：$Q = f(x_1, x_2) - g(x_3, x_4)$，其中 $f = \langle a, b \rangle$，$g = \langle -c, -d \rangle$。我们想找一个公共非零有理数 $m \in \mathbb{Q}^\times$ 同时被 $f$ 和 $g$ 表示（那么 $f(x_1,x_2) = m = g(x_3,x_4)$ 立得 $Q$ 的零点！）。

用 Hilbert 符号翻译“同时被 $f$ 和 $g$ 表示”：由 $n=3$ 结论，$f$ 表示 $m$ $\iff$ $(m, -ab)_v = (a, b)_v$ 对一切 $v$；同理 $g$ 表示 $m$ $\iff$ $(m, -cd)_v = (-c, -d)_v$ 对一切 $v$。

设 $S$ 是包含 $\infty, 2$ 及 $a,b,c,d$ 所有素因子的有限素位集合。利用局部有解条件，在每个 $v \in S$ 处必存在一个共同被 $f, g$ 表示的局部数 $m_v \in \mathbb{Q}_v^\times$。利用弱逼近（中国剩余定理），找到一个同余类使 $m$ 在每个 $v \in S$ 处落入 $m_v (\mathbb{Q}_v^\times)^2$，再调用 **Dirichlet 等差数列素数定理**（[第 3 章](./03-dirichlet-characters-and-l-functions.md) / [第 18 章](./18-class-field-theory-chebotarev.md)），在这个同余类里抓出一个大素数 $p \notin S$，令 $m = \pm p$！

检验所有素位 $v$：
- 对所有 $v \in S$：因 $m \equiv m_v \bmod (\mathbb{Q}_v^\times)^2$，自动成立！
- 对所有 $v \notin S \cup \{p\}$：$a,b,c,d,m$ 全是单位且 $v$ 奇，Hilbert 符号全为 $+1$！
- **对唯一剩下的素位 $v = p$**：直接由 **Hilbert 乘积公式 $\prod_v = 1$** 自动强制成立！（因为其他所有素位上的符号都已经对了！）

于是 $f$ 和 $g$ 在一切 $\mathbb{Q}_v$ 上都表示 $m$，退回 **$n=3$ 情形**立得全局有理解！

### 4.4 $n \ge 5$：有限素数**自动有解**！

当变量个数 $n \ge 5$ 时，发生了令人惊叹的简化——**对所有素数 $p$，任意 $n \ge 5$ 元非退化二次型在 $\mathbb{Q}_p$ 上无条件各向同性！**
- 原因直觉（由 **Chevalley–Warning 定理**）：在 $\mathbb{F}_p$ 上，次数为 $d=2$ 的齐次多项式只要变量个数 $n \gt d$（即 $n \ge 3$），就必有非零解！再配合 Hensel 引理（非奇异解直接抬升），对奇素数 $p$ 只需 $n \ge 3$ 就能在无分歧情形有解；如果系数含 $p$ 的幂次，最多分 $v_p(a_i) \in \{0, 1\}$ 两层，抽屉原理要求 $n \ge 5$ 就绝对保证至少 $3$ 个变量同层，从而自动在 $\mathbb{Q}_p$ 上有解！（对 $p = 2$ 同样可验证 $n \ge 5$ 必有 $\mathbb{Q}_2$-零点。）
- 因此对于 $n \ge 5$ 元二次型，**Hasse–Minkowski 定理直接化简成一句极简判据（Meyer 定理）：在 $\mathbb{Q}$ 上有非零有理解 $\iff$ 系数不全同号（实不定号）！**

---

## 5. 完备分类、质量公式与局部-全局原理的破裂

### 5.1 Hasse 不变量与二次型的完备分类

对对角化二次型 $Q = \langle a_1, \dots, a_n \rangle$，定义它在素位 $v$ 的 **Hasse 不变量（Hasse invariant）**：

$$\varepsilon_v(Q) := \prod_{1 \le i \lt j \le n} (a_i, a_j)_v \in \{+1, -1\}.$$

（借助 Hilbert 符号的双线性性与 $(a,-a)_v=1$，可以证明 $\varepsilon_v(Q)$ 不依赖对角化方式！）

**分类定理（Hasse–Minkowski 完备版）**：两个非退化 $\mathbb{Q}$-二次型 $Q_1, Q_2$ 在 $\mathbb{Q}$ 上等价，**当且仅当**它们在所有 $\mathbb{Q}_v$ 上等价，即以下四个不变量完全一致：
1. 维数 $n$；
2. 判别式平方类 $d(Q) = \det(Q) \in \mathbb{Q}^\times / (\mathbb{Q}^\times)^2$；
3. 实符号差 $(r, s)$（$v = \infty$）；
4. 所有素数 $p$ 处的 Hasse 不变量 $\varepsilon_p(Q)$（由乘积公式，$\varepsilon_\infty$ 由其他决定！）。

### 5.2 整系数二次型：属（genus）与 Siegel–Weil 质量公式

如果把要求从“有理解 $\mathbb{Q}$”收紧到“**整数解 $\mathbb{Z}$**”，情况立刻变得微妙！两个 $\mathbb{Z}$-二次型如果在 $\mathbb{R}$ 及所有 $\mathbb{Z}_p$ 上等价，就说它们属于同一个**属（genus）**。同一属内的 $\mathrm{GL}_n(\mathbb{Z})$-等价类不一定只有一个（class number $\ge 1$），但它们的表示数加权平均恰等于**局部密度之积**——这就是著名的 **Siegel–Weil 公式**！（它正是[第 7s 章](./07s-unitary-dual-pairs-theta-lifts-seesaw.md) Theta 提升与 Eisenstein 级数的古典源头！）

### 5.3 从 2 次的完美到 3 次的破裂：Selmer 曲线与 $\text{Ш}$

为什么数学家把 Hasse–Minkowski 定理视作天堂的黄金时代？因为只要把方程次数从 **$2$ 次**升到 **$3$ 次**，局部-全局原理就**轰然破裂**！

回顾[第 10 章](./10-elliptic-curves-bsd-conjecture.md)的 **Selmer 三次曲线（1951）**：

$$C\colon \quad 3x^3 + 4y^3 + 5z^3 = 0.$$

- 它在 $\mathbb{R}$ 上当然有实点，在**每一个** $p$-进域 $\mathbb{Q}_p$ 上也都有非零 $p$-进解；
- 但 Ernst Selmer 证明了它在 $\mathbb{Q}$ 上**没有任何非零有理解**！

而把所有“处处局部有解、唯独全局无解”的椭圆曲线主齐性空间收集起来的群，恰恰就是 **Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$**！对照一眼：

| 几何对象 | 亏格 / 次数 | 局部-全局障碍群 | 结论 |
| --- | --- | --- | --- |
| 二次曲线 / 二次型 | 次数 $2$（$g=0$） | $\text{Br}(\mathbb{Q})[2]$ 注入 $\bigoplus_v \text{Br}(\mathbb{Q}_v)[2]$ | **Hasse–Minkowski 恒成立（无障碍！）** |
| 椭圆曲线 / 三次曲线 | 次数 $3$（$g=1$） | $\text{Ш}(E/\mathbb{Q}) = \ker\!\big(H^1(\mathbb{Q},E)\to\prod_v H^1(\mathbb{Q}_v,E)\big)$ | **可非平凡！如 Selmer 曲线，大小受 BSD 预言！** |

---

## 小结

- **平方商群**：$\mathbb{R}^\times/(\mathbb{R}^\times)^2 \cong \mathbb{Z}/2$；奇素数 $\mathbb{Q}_p^\times/(\mathbb{Q}_p^\times)^2 \cong (\mathbb{Z}/2)^2$；$\mathbb{Q}_2^\times/(\mathbb{Q}_2^\times)^2 \cong (\mathbb{Z}/2)^3$。
- **Hilbert 符号**：$(a,b)_v = 1 \iff ax^2+by^2=z^2$ 在 $\mathbb{Q}_v$ 有非零解；乘积公式 $\prod_{v\le\infty}(a,b)_v = 1$ 逐对等价于 Gauss 二次互反律及两补充律。
- **Hasse–Minkowski 定理**：$Q$ 在 $\mathbb{Q}$ 上各向同性 $\iff$ 在一切 $\mathbb{Q}_v$ 上各向同性。$n=3$ 靠 Legendre 递降，$n=4$ 靠 Dirichlet 素数定理与乘积公式桥接回 $n=3$，$n\ge 5$ 时有限素位自动有解。
- **正反对照**：二次型的完备成功由 Albert–Brauer–Hasse–Noether 保证，而一旦升至三次曲线（$g=1$）局部-全局原理破裂，生出神秘的 $\text{Ш}(E/\mathbb{Q})$ 群。

---

## 自检问题

1. **计算下列方程在 $\mathbb{Q}$ 上是否有非零有理解：$5x^2 + 7y^2 - 11z^2 = 0$，以及 $x^2 - 3y^2 - 5z^2 = 0$。（若有解，请找出一个显式非零整数解。）**

<details markdown="1">
<summary>点击显示答案</summary>

**(1) $5x^2 + 7y^2 - 11z^2 = 0$**（等价于 $55(x/z)^2 + 77(y/z)^2 = 121$，即判断 $(55, 77)_v$ 或直接改写为 $z^2 = \frac{5}{11}x^2 + \frac{7}{11}y^2 \iff (5/11, 7/11)_v = (55, 77)_v$）：
- $v = \infty$：正负号齐全，$(55, 77)_\infty = +1$；
- $v = 11$：$(55, 77)_{11} = (11\cdot 5, 11\cdot 7)_{11} = (-1)^{(11-1)/2} \left(\frac{5}{11}\right)\left(\frac{7}{11}\right)$。算 Legendre 符号：$(-1)^5 = -1$；$5 \equiv 4^2 \pmod{11} \implies \left(\frac{5}{11}\right) = +1$；$7$ 不是模 $11$ 平方（平方为 $1,4,9,5,3$）$\implies \left(\frac{7}{11}\right) = -1$。乘积 $(-1)(+1)(-1) = +1$！
- $v = 5$：$(55, 77)_5 = (5\cdot 11, 77)_5 = \left(\frac{77}{5}\right) = \left(\frac{2}{5}\right) = -1$！
故在 **$\mathbb{Q}_5$ 上无解**，从而无非零有理解！

**(2) $x^2 - 3y^2 - 5z^2 = 0$**，判断 $(3, 5)_v$：
- $v = \infty$：$(3, 5)_\infty = +1$；
- $v = 5$：$(3, 5)_5 = \left(\frac{3}{5}\right) = -1$！
故在 **$\mathbb{Q}_5$ 上无解**！（验算 $(3,5)_3 = \left(\frac{5}{3}\right)=\left(\frac{2}{3}\right)=-1$，$(3,5)_2 = (-1)^{\varepsilon(3)\varepsilon(5)}=(-1)^{1\cdot 2}=+1$，乘积 $(+1)(-1)(-1)(+1)=+1$！）

</details>

2. **用 Hilbert 符号的显式公式直接验证 $(a, b)_2$ 在生成元 $\{2, -1, 5\}$ 上的对称矩阵，并证明方程 $x^2 + y^2 + z^2 = 7w^2$ 在 $\mathbb{Q}_2$ 上无非零解（即 $7$ 不能表成三个有理数的平方和！）。**

<details markdown="1">
<summary>点击显示答案</summary>

记 $\varepsilon(u) = \frac{u-1}{2}\bmod 2$，$\omega(u) = \frac{u^2-1}{8}\bmod 2$。对三个生成元：
- $u = -1$：$\varepsilon = 1, \omega = 0$；
- $u = 5$：$\varepsilon = 0, \omega = 3 \equiv 1$；
- $2$：$\alpha = 1$。

逐对代入 $(2^\alpha u, 2^\beta v)_2 = (-1)^{\varepsilon(u)\varepsilon(v)+\alpha\omega(v)+\beta\omega(u)}$ 得对称矩阵：

| $(a,b)_2$ | $2$ | $-1$ | $5$ |
| --- | --- | --- | --- |
| $2$ | $+1$ | $+1$ | $-1$ |
| $-1$ | $+1$ | $-1$ | $+1$ |
| $5$ | $-1$ | $+1$ | $+1$ |

（注：$(2,2)_2 = (-1)^0=+1$, $(2,-1)_2=(-1)^0=+1$, $(2,5)_2=(-1)^1=-1$, $(-1,-1)_2=(-1)^1=-1$, $(-1,5)_2=(-1)^0=+1$, $(5,5)_2=(-1)^0=+1$。）

现在判断 $7$ 能否表为 $x^2+y^2+z^2$（$x,y,z\in\mathbb{Q}_2$）：清分母即 $X^2+Y^2+Z^2 = 7W^2$（$X,Y,Z,W\in\mathbb{Z}_2$ 不全为偶数）。检查模 $8$！任何整数平方模 $8$ 只取 $\{0, 1, 4\}$。
- 若 $W$ 为奇数：$7W^2 \equiv 7 \pmod 8$，而三个 $\{0, 1, 4\}$ 中元素之和模 $8$ 绝不可能等于 $7$！（最大非进位组合为 $4+1+1=6$，进位组合为 $4+4+0=0, 4+4+1=1, 4+4+4=4$。）
- 若 $W$ 为偶数：$7W^2 \equiv 0 \pmod 4$，于是 $X^2+Y^2+Z^2 \equiv 0 \pmod 4$；因平方模 $4$ 只取 $\{0,1\}$，只能 $X,Y,Z$ 全为偶数，与不全为偶数矛盾！

故 $7$（以及一切 $4^a(8b+7)$ 型整数）连在 $\mathbb{Q}_2$ 上都不能表成三个平方和——这就是 Legendre 三平方和定理的局部本质！（而不在 $4^a(8b+7)$ 中的正整数处处局部有解，由 Hasse–Minkowski 知均可表为三个有理平方和，经 Davenport–Cassels 进而为三个整数平方和。）

</details>

3. **为什么方程 $x^2 + y^2 + z^2 + w^2 = 7t^2$ 在 $\mathbb{Q}$ 上却一定有非零解（而且还不需要算 $p$ 处）？找出一个解！**

<details markdown="1">
<summary>点击显示答案</summary>

这是 $n = 5$ 元二次型 $Q = \langle 1, 1, 1, 1, -7 \rangle$！
由第 4.4 节的 Meyer 定理，只要 $n \ge 5$，所有有限素位 $\mathbb{Q}_p$（包括 $p = 2$！）都自动各向同性！而在实数 $\mathbb{R}$ 上，系数有正有负（不定号），故 $\mathbb{R}$ 上也各向同性！由 Hasse–Minkowski 定理必有非零有理解！

直接找解：$7 = 2^2 + 1^2 + 1^2 + 1^2$，即 $(x, y, z, w, t) = (2, 1, 1, 1, 1)$！

</details>

4. **验证 Hasse 不变量 $\varepsilon_v(\langle a, b \rangle) = (a, b)_v$ 对 $Q = \langle 1, -1 \rangle$ 与 $Q = \langle 2, -2 \rangle$ 给出相同值，并解释为什么对任意 $a, b \in \mathbb{Q}_v^\times$ 有 $(a, b)_v = 1 \iff \langle a, b \rangle \cong \langle 1, ab \rangle$。**

<details markdown="1">
<summary>点击显示答案</summary>

- 对 $\langle 1, -1 \rangle$：$(1, -1)_v = +1$；对 $\langle 2, -2 \rangle$：$(2, -2)_v = +1$（由 $(a, -a)_v = 1$）。确实相等！
- 对于第二问：
  - ($\Rightarrow$) 若 $(a,b)_v = 1$，则 $ax^2 + by^2 = 1$ 有解（因 $\langle a, b, -1\rangle$ 各向同性，且若 $z=0$ 则 $\langle a,b\rangle\cong\langle 1,-1\rangle$ 自动表示 $1$）。这意味着二次型 $\langle a, b \rangle$ 表示 $1$！故存在一组正交基使其第一项为 $1$，即 $\langle a, b\rangle \cong \langle 1, c\rangle$；对比行列式平方类得 $c \equiv ab \pmod{(\mathbb{Q}_v^\times)^2}$，于是 $\langle a, b\rangle \cong \langle 1, ab\rangle$！
  - ($\Leftarrow$) 若 $\langle a, b\rangle \cong \langle 1, ab\rangle$，则 $\langle a, b\rangle$ 显然表示 $1$（取 $(1,0)$），故 $ax^2 + by^2 = 1^2$ 有非零解，即 $(a, b)_v = +1$！

</details>

5. **在 Hasse–Minkowski 定理 $n=3$ 的证明中，我们用到 $z^2 - ax^2 - b'y^2 = 0$ 与 $z^2 - ax^2 - by^2 = 0$ 当 $bb' = t^2 - a$ 时等价（同时有解或无解）。请写出从前者的解 $(z_1, x_1, y_1)$ 构造后者解 $(z, x, y)$ 的显式代数公式！**

<details markdown="1">
<summary>点击显示答案</summary>

将原方程改写为范数方程：$N(z_1 + x_1\sqrt{a}) = b' y_1^2$，且已知 $N(t + \sqrt{a}) = bb'$（这里范数 $N(u+v\sqrt{a}) := u^2 - av^2$ 满足乘性 $N(\alpha\beta) = N(\alpha)N(\beta)$）。

把两个数在 $\mathbb{Q}(\sqrt{a})$ 中相乘并除以 $b'$（若 $b'=0$，则 $a=t^2$ 为平方数，原方程直接有解 $(t, 1, 0)$！）：

$$(z_1 + x_1\sqrt{a})(t + \sqrt{a}) = (z_1 t + a x_1) + (z_1 + t x_1)\sqrt{a}.$$

两侧取范数：

$$(z_1 t + a x_1)^2 - a(z_1 + t x_1)^2 = N(z_1+x_1\sqrt{a})\,N(t+\sqrt{a}) = (b' y_1^2)(b b') = b(b' y_1)^2!$$

两边同除以 $(b')^2$，令

$$z := \frac{z_1 t + a x_1}{b'}, \qquad x := \frac{z_1 + t x_1}{b'}, \qquad y := y_1,$$

立刻验证 $z^2 - ax^2 - by^2 = 0$！而且因为 $t + \sqrt{a} \ne 0$，$(z_1, x_1, y_1) \ne (0,0,0)$ 自动蕴含 $(z, x, y) \ne (0,0,0)$！这正是利用域范数乘性把 $b'$ 无痛切换成 $b$ 的绝妙恒等式。

</details>

---

## 参考

- J.-P. Serre, *A Course in Arithmetic*, Springer GTM 7 (1973), Ch. III（Hilbert 符号与二次互反律）、Ch. IV（Hasse–Minkowski 定理与分类，全书写得最精炼透彻的一本）。
- T. Y. Lam, *Introduction to Quadratic Forms over Fields*, AMS GSM 67 (2005), Ch. I, VI（Witt 环、Hasse 不变量与局部-全局理论）。
- J. W. S. Cassels, *Rational Quadratic Forms*, Academic Press (1978), Ch. 4–6（含整二次型属论与质量公式）。
