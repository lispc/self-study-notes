# 有限域点计数与 Hasse–Weil Zeta 函数

> 路线图位置：代数几何第 4 章  
> 前置知识：[概形与点函子入门](./03-schemes-and-functor-of-points.md)、[有限域](../../abstract-algebra/docs/04-finite-fields.md)、[黎曼 Zeta 函数与欧拉乘积](../../number-theory/docs/01-riemann-zeta-euler-product.md)、[Dirichlet 特征与 L-函数](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)  
> 学习目标：掌握局部 Zeta 函数 $Z(X_p, T)$ 与闭点欧拉乘积的严格等价证明；从 Serre 的闭点定义推出 Hasse–Weil $\zeta_X(s)$ 公式；亲手算通四个经典实例（点 $\operatorname{Spec}\mathbb{Z}$、$\mathbb{A}^1$ 与 $\mathbb{P}^1$、圆 $x^2+y^2=1$、椭圆曲线 $E$）；理解该函数尚未完备化，仍需补充无穷远 $\Gamma$ 因子与坏素数因子。

---

## 1. 一句话总结

数一个算术对象 $X$ 在所有有限域 $\mathbb{F}_{p^n}$ 上的点数 $\lvert X(\mathbb{F}_{p^n}) \rvert$，等价于把它的全部闭点打包进欧拉乘积 $\zeta_X(s) = \prod_{x\in\lvert X\rvert} (1 - N(x)^{-s})^{-1}$——点是 $\zeta(s)$，射影直线是 $\zeta(s)\zeta(s-1)$，圆是 $\zeta(s-1)/L(s,\chi_4)$，椭圆曲线是 $\zeta(s)\zeta(s-1)/L(E,s)$。

---

## 2. 局部 Zeta 函数与闭点欧拉乘积

设 $X_p$ 是有限域 $\mathbb{F}_p$（更一般地，任意有限域 $\mathbb{F}_q$，$q = p^r$）上的有限型概形。回忆[第 3 章](./03-schemes-and-functor-of-points.md)：对每个正整数 $n \ge 1$，集合 $X_p(\mathbb{F}_{p^n})$ 都是有限集。

我们用一个指数生成函数把这无穷多个整数 $\lvert X_p(\mathbb{F}_{p^n}) \rvert$ 编码进一个形式幂级数 $Z(X_p, T) \in \mathbb{Q}[[T]]$，称为 **$X_p$ 的局部 Zeta 函数（local zeta function / congruence zeta function）**：

$$\boxed{\;Z(X_p, T) := \exp\!\left(\sum_{n \ge 1} \frac{\lvert X_p(\mathbb{F}_{p^n}) \rvert}{n} T^n\right).\;}$$

（初学者常问：为什么要除以 $n$ 再取指数？下面的定理一举揭晓——**这样定义恰好把它变成闭点上的欧拉乘积！**）

### 2.1 等价性定理的完整证明

记 $\lvert X_p \rvert$ 为 $X_p$ 的闭点集合。每个闭点 $x \in \lvert X_p \rvert$ 的剩余域 $\kappa(x)$ 是 $\mathbb{F}_p$ 的有限扩张，定义它的**度数**

$$\deg x := [\kappa(x) \colon \mathbb{F}_p] \in \mathbb{Z}_{\ge 1},$$

因此 $\lvert \kappa(x) \rvert = p^{\deg x}$。记 $N_d := \#\{x \in \lvert X_p \rvert \colon \deg x = d\}$ 为度数为 $d$ 的闭点个数（由 $X_p(\mathbb{F}_{p^d})$ 有限，每个 $N_d$ 必有限）。

> **定理**：作为形式幂级数 $\mathbb{Q}[[T]]$ 中的等式（以及在收敛圆盘内的解析函数），
>
> $$\boxed{\;Z(X_p, T) = \exp\!\left(\sum_{n \ge 1} \frac{\lvert X_p(\mathbb{F}_{p^n}) \rvert}{n} T^n\right) = \prod_{x \in \lvert X_p \rvert} \frac{1}{1 - T^{\deg x}}.\;}$$

**证明**：分两步完成，每一步都干脆利落。

**第一步：建立 $\lvert X_p(\mathbb{F}_{p^n}) \rvert$ 与 $N_d$ 的计数关系。**  
一个 $\mathbb{F}_{p^n}$-点就是 $\mathbb{F}_p$-概形态射 $f\colon \operatorname{Spec}\mathbb{F}_{p^n} \to X_p$。由于 $\operatorname{Spec}\mathbb{F}_{p^n}$ 只含一个点，它的像必落入某个闭点 $x \in \lvert X_p \rvert$ 中，且给定像 $x$ 后，这样的态射 $f$ 与 $\mathbb{F}_p$-代数同态（即域嵌入）

$$\kappa(x) \hookrightarrow \mathbb{F}_{p^n}$$

一一对应。回忆[有限域](../../abstract-algebra/docs/04-finite-fields.md)的基本结构：设 $d = \deg x$，则 $\kappa(x) \cong \mathbb{F}_{p^d}$。
- 域 $\mathbb{F}_{p^n}$ 包含 $\mathbb{F}_{p^d}$ 的同构拷贝，当且仅当 **$d \mid n$**；
- 一旦 $d \mid n$，$\mathbb{F}_{p^n}$ 中恰有**唯一**一个 $p^d$ 元子域，而 $\operatorname{Aut}_{\mathbb{F}_p}(\mathbb{F}_{p^d}) \cong \mathbb{Z}/d\mathbb{Z}$（由 Frobenius 自同构 $a \mapsto a^p$ 生成），因此恰有 **$d$** 个不同的 $\mathbb{F}_p$-域嵌入 $\kappa(x) \hookrightarrow \mathbb{F}_{p^n}$！

（从 Galois 视角看更直观：一个度数为 $d$ 的闭点，在代数闭包里恰好对应一个长度为 $d$ 的 Frobenius 轨道，轨道里的每个点都定义在 $\mathbb{F}_{p^n}$ 上当且仅当 $d \mid n$。）

按像的度数 $d$ 分类求和，得到：

$$\lvert X_p(\mathbb{F}_{p^n}) \rvert = \sum_{d \mid n} d\, N_d.$$

**第二步：对欧拉乘积取对数。**  
利用泰勒级数 $-\ln(1 - u) = \sum_{m \ge 1} \frac{u^m}{m}$，对右端取正式对数：

$$\begin{aligned}
\ln \prod_{x \in \lvert X_p \rvert} \frac{1}{1 - T^{\deg x}}
&= \sum_{d \ge 1} N_d \left(-\ln(1 - T^d)\right) \\
&= \sum_{d \ge 1} N_d \sum_{m \ge 1} \frac{T^{dm}}{m}.
\end{aligned}$$

做指标替换 $n = dm$（则 $m = n/d$，且 $d$ 遍历 $n$ 的所有正因子）：

$$= \sum_{n \ge 1} \left(\sum_{d \mid n} N_d \frac{d}{n}\right) T^n = \sum_{n \ge 1} \frac{\lvert X_p(\mathbb{F}_{p^n}) \rvert}{n} T^n.$$

两端同时取指数 $\exp$，即得所证！ $\square$

> **注记**：上述证明对任意有限域 $\mathbb{F}_q$（$q = p^r$）一字不改成立，只需把 $\mathbb{F}_p, \mathbb{F}_{p^n}$ 换成 $\mathbb{F}_q, \mathbb{F}_{q^n}$ 即可。

---

## 3. 全局 Hasse–Weil（Serre）Zeta 函数

现在设 $X$ 是 **$\mathbb{Z}$ 上有限型概形**（见[第 3 章](./03-schemes-and-functor-of-points.md)）。回忆每个闭点 $x \in \lvert X \rvert$ 的剩余域 $\kappa(x)$ 都是有限域，因此 $\mathbb{Z} \to \kappa(x)$ 的核是某个唯一素数生成的 $(p)$，也就是说 $x$ 唯一地落在纤维 $X_p = X \times_{\operatorname{Spec}\mathbb{Z}} \operatorname{Spec}\mathbb{F}_p$ 上，且

$$N(x) = \lvert \kappa(x) \rvert = p^{\deg x}.$$

此外，任何态射 $\operatorname{Spec}\mathbb{F}_{p^n} \to X$ 与结构态射 $X \to \operatorname{Spec}\mathbb{Z}$ 复合后必定落入 $(p)$，从而唯一分解通过纤维 $X_p$，故 $X(\mathbb{F}_{p^n}) = X_p(\mathbb{F}_{p^n})$。

于是，在 Serre 的闭点欧拉乘积中把所有闭点按素数 $p$ 分组，并令 $T = p^{-s}$：

$$\begin{aligned}
\zeta_X(s) &:= \prod_{x \in \lvert X \rvert} \frac{1}{1 - N(x)^{-s}}
= \prod_{p \in \mathcal{P}} \prod_{x \in \lvert X_p \rvert} \frac{1}{1 - (p^{-s})^{\deg x}} \\
&= \prod_{p \in \mathcal{P}} Z(X_p, p^{-s}).
\end{aligned}$$

代入第 2 节的指数公式，就得到了 John Baez 博客里核心的 **Serre / Hasse–Weil Zeta 函数公式**：

$$\boxed{\;\zeta_X(s) = \prod_{p \in \mathcal{P}} \exp\!\left(\sum_{n \ge 1} \frac{\lvert X(\mathbb{F}_{p^n}) \rvert}{n} p^{-ns}\right).\;}$$

> **收敛域提示**：由 Lang–Weil 估计，若 $X$ 的一般纤维维数为 $d$，则 $\lvert X(\mathbb{F}_{p^n}) \rvert = O(p^{nd})$。由此可证上述欧拉乘积在右半平面 **$\mathrm{Re}(s) \gt d + 1$** 内绝对收敛，并定义那里的全纯函数。我们关心的问题是：能否将其亚纯延拓到整个复平面 $\mathbb{C}$？它的零点和极点在哪里？

---

## 4. 四个必须亲手算通的实例

下面我们从 $0$ 维一路算到 $1$ 维椭圆曲线，每一步都不跳步。

### 实例 1：点 $X = \operatorname{Spec}\mathbb{Z}$

由于 $\operatorname{Spec}\mathbb{Z}$ 是概形范畴的终对象，对每个有限域 $\mathbb{F}_{p^n}$ 都存在唯一态射 $\operatorname{Spec}\mathbb{F}_{p^n} \to \operatorname{Spec}\mathbb{Z}$，故

$$\lvert X(\mathbb{F}_{p^n}) \rvert = 1 \qquad (\forall p \in \mathcal{P},\; \forall n \ge 1).$$

局部 Zeta 函数：

$$Z(X_p, T) = \exp\!\left(\sum_{n \ge 1} \frac{T^n}{n}\right) = \exp(-\ln(1 - T)) = \frac{1}{1 - T}.$$

令 $T = p^{-s}$ 并对所有素数乘积：

$$\boxed{\;\zeta_{\operatorname{Spec}\mathbb{Z}}(s) = \prod_{p \in \mathcal{P}} \frac{1}{1 - p^{-s}} = \zeta(s).\;}$$

最简单的算术对象给出了最著名的函数——黎曼 $\zeta$ 函数！

### 实例 2：仿射直线 $\mathbb{A}^1_\mathbb{Z}$ 与射影直线 $\mathbb{P}^1_\mathbb{Z}$

对 $X = \mathbb{A}^1_\mathbb{Z} = \operatorname{Spec}\mathbb{Z}[x]$，有 $\mathbb{A}^1(\mathbb{F}_{p^n}) = \mathbb{F}_{p^n}$，点数为 $p^n$：

$$Z(\mathbb{A}^1_p, T) = \exp\!\left(\sum_{n \ge 1} \frac{(pT)^n}{n}\right) = \frac{1}{1 - pT}.$$

全局得：

$$\boxed{\;\zeta_{\mathbb{A}^1}(s) = \prod_{p \in \mathcal{P}} \frac{1}{1 - p^{1-s}} = \zeta(s - 1).\;}$$

同理，对 $d$ 维仿射空间 $\mathbb{A}^d_\mathbb{Z}$ 有 $\lvert \mathbb{A}^d(\mathbb{F}_{p^n}) \rvert = p^{nd}$，故 $\zeta_{\mathbb{A}^d}(s) = \zeta(s - d)$！**每乘一个 $\mathbb{A}^1$，就把 $\zeta$ 函数的自变量向右平移 $1$！**

对于射影直线 $\mathbb{P}^1_\mathbb{Z} = \mathbb{A}^1_\mathbb{Z} \sqcup \{\infty\}$，在每个有限域上点数为 $\lvert \mathbb{P}^1(\mathbb{F}_{p^n}) \rvert = p^n + 1$：

$$Z(\mathbb{P}^1_p, T) = \exp\!\left(\sum_{n \ge 1} \frac{p^n + 1}{n} T^n\right) = \frac{1}{(1 - T)(1 - pT)}.$$

全局得：

$$\boxed{\;\zeta_{\mathbb{P}^1}(s) = \zeta(s)\,\zeta(s - 1).\;}$$

推广到 $\mathbb{P}^d_\mathbb{Z}$：因为 $\mathbb{P}^d = \mathbb{A}^0 \sqcup \mathbb{A}^1 \sqcup \cdots \sqcup \mathbb{A}^d$，点数为 $1 + p^n + \cdots + p^{nd}$，故 $\zeta_{\mathbb{P}^d}(s) = \prod_{k=0}^d \zeta(s - k)$。

### 实例 3：圆 $C = \operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1)$

这是 Baez 博客重点点名的例子！我们来逐个素数精确计数 $\lvert C(\mathbb{F}_{p^n}) \rvert$。

**情形 A：$p = 2$（坏约化素数）。**  
在特征 $2$ 的域 $\mathbb{F}_{2^n}$ 中，$x^2 + y^2 - 1 = (x + y - 1)^2$。因为域里没有非零幂零元，所以

$$x^2 + y^2 = 1 \iff x + y = 1 \iff y = x + 1.$$

$x$ 可以在 $\mathbb{F}_{2^n}$ 中任意取值，唯一确定 $y$。因此

$$\lvert C(\mathbb{F}_{2^n}) \rvert = 2^n \implies Z(C_2, T) = \frac{1}{1 - 2T}.$$

**情形 B：奇素数 $p$（好约化素数）。**  
使用高中就会的**从 $(-1, 0)$ 出发的立体投影**！过 $(-1, 0)$ 画斜率为 $t$ 的直线 $y = t(x + 1)$，代入圆方程 $x^2 + y^2 = 1$：

$$t^2(x + 1)^2 = 1 - x^2 = (1 - x)(1 + x).$$

- 当 $x = -1$ 时，圆方程给出 $y^2 = 0 \implies y = 0$，即唯一点 $(-1, 0)$；
- 当 $x \neq -1$ 时，消去 $1 + x$ 得 $t^2(x + 1) = 1 - x$，整理为

$$(1 + t^2) x = 1 - t^2.$$

  - 若 $1 + t^2 = 0$（即 $t^2 = -1$），方程化为 $0 = 1 - (-1) = 2$，因为 **$p$ 是奇素数**，$2 \neq 0$，**无解**！
  - 若 $1 + t^2 \neq 0$，给出唯一解

$$(x, y) = \left(\frac{1 - t^2}{1 + t^2},\; \frac{2t}{1 + t^2}\right),$$

且逆映射 $t = \frac{y}{x + 1}$ 明确存在！

于是我们得到严格双射：

$$C(\mathbb{F}_{p^n}) \setminus \{(-1, 0)\} \;\longleftrightarrow\; \{t \in \mathbb{F}_{p^n} \colon t^2 \neq -1\}.$$

别忘了把 $(-1, 0)$ 加回来！因此：

$$\lvert C(\mathbb{F}_{p^n}) \rvert = 1 + \left(p^n - \#\{t \in \mathbb{F}_{p^n} \colon t^2 = -1\}\right) = p^n + 1 - \#\{t \in \mathbb{F}_{p^n} \colon t^2 = -1\}.$$

现在只需判断 $-1$ 在 $\mathbb{F}_{p^n}$ 中有几个平方根！回忆[有限域](../../abstract-algebra/docs/04-finite-fields.md)：乘法群 $\mathbb{F}_{p^n}^\times$ 是 $p^n - 1$ 阶循环群，$-1$ 是其中唯一的 $2$ 阶元。故 $-1$ 是平方元（此时恰有 $2$ 个平方根）当且仅当 $2 \mid \frac{p^n - 1}{2}$，即 $p^n \equiv 1 \pmod{4}$；否则（$p^n \equiv 3 \pmod{4}$）有 $0$ 个平方根：
- $p^n \equiv 1 \pmod{4}$：$\lvert C(\mathbb{F}_{p^n}) \rvert = p^n + 1 - 2 = p^n - 1$；
- $p^n \equiv 3 \pmod{4}$：$\lvert C(\mathbb{F}_{p^n}) \rvert = p^n + 1 - 0 = p^n + 1$。

引入**模 $4$ 非平凡 Dirichlet 特征** $\chi_4$（见[数论第 3 章](../../number-theory/docs/03-dirichlet-characters-and-l-functions.md)）：

$$\chi_4(m) = \begin{cases} 0, & 2 \mid m, \\ +1, & m \equiv 1 \pmod{4}, \\ -1, & m \equiv 3 \pmod{4}. \end{cases}$$

注意 $\chi_4$ 是完全积性的，故对奇素数 $p$ 有 $\chi_4(p)^n = \chi_4(p^n)$！因此：
- 若 $p^n \equiv 1 \pmod{4}$，$\chi_4(p)^n = +1$，$p^n - \chi_4(p)^n = p^n - 1$；
- 若 $p^n \equiv 3 \pmod{4}$，$\chi_4(p)^n = -1$，$p^n - \chi_4(p)^n = p^n + 1$；
- 若 $p = 2$，$\chi_4(2)^n = 0$，$2^n - \chi_4(2)^n = 2^n$！

**三种情形合并成一个极其优美的统一公式**（对**所有**素数 $p$ 与**所有** $n \ge 1$ 成立）：

$$\lvert C(\mathbb{F}_{p^n}) \rvert = p^n - \chi_4(p)^n.$$

代进局部 Zeta 函数：

$$Z(C_p, T) = \exp\!\left(\sum_{n \ge 1} \frac{p^n - \chi_4(p)^n}{n} T^n\right) = \exp\!\left(-\ln(1 - pT) + \ln(1 - \chi_4(p)T)\right) = \frac{1 - \chi_4(p) T}{1 - pT}.$$

令 $T = p^{-s}$ 并对所有素数乘积，回忆 $L(s, \chi_4) = \prod_p (1 - \chi_4(p) p^{-s})^{-1} = 1 - \frac{1}{3^s} + \frac{1}{5^s} - \frac{1}{7^s} + \cdots$：

$$\boxed{\;\zeta_C(s) = \prod_{p \in \mathcal{P}} \frac{1 - \chi_4(p) p^{-s}}{1 - p^{1-s}} = \frac{\zeta(s - 1)}{L(s, \chi_4)}.\;}$$

**一个小验证**（取 $p = 3$）：$C(\mathbb{F}_3)$ 有 $4$ 个点 $(1,0), (-1,0), (0,1), (0,-1)$，公式给出 $3 - (-1)^1 = 4$；$C(\mathbb{F}_9)$ 公式给出 $9 - (-1)^2 = 8$。此时

$$Z(C_3, T) = \frac{1 + T}{1 - 3T} = 1 + 4T + 12T^2 + \cdots$$

检查 $\ln(1 + 4T + 12T^2 + \cdots) = 4T + (12 - 8)T^2 + \cdots = 4T + \frac{8}{2}T^2 + \cdots$，完全吻合！

> **提示** · **几何透视：为什么恰好是 $\zeta(s-1)/L(s,\chi_4)$？**  
> 在射影平面 $\mathbb{P}^2$ 里，圆的射影闭包 $\overline{C}\colon X^2 + Y^2 = Z^2$ 与 $\mathbb{P}^1$ 同构（在奇素数处光滑且有理点丰富），而仿射圆 $C = \overline{C} \setminus D$ 是从 $\mathbb{P}^1$ 中挖掉了无穷远直线 $Z = 0$ 上的闭子概形 $D\colon X^2 + Y^2 = 0$，即高斯整数 $\operatorname{Spec}\mathbb{Z}[i] = \operatorname{Spec}\mathbb{Z}[t]/(t^2 + 1)$！  
> 由[第 3 章自检题 4](./03-schemes-and-functor-of-points.md)知，对**所有**素数 $p$（连 $p = 2$ 也成立！）都有 $\lvert D(\mathbb{F}_{p^n}) \rvert = 1 + \chi_4(p)^n$，所以高斯整数的 Dedekind Zeta 函数正是
>
> $$\zeta_{\mathbb{Z}[i]}(s) = \zeta(s)\, L(s, \chi_4).$$
>
> 两者一除，恰好就是：
>
> $$\frac{\zeta_{\mathbb{P}^1}(s)}{\zeta_{\mathbb{Z}[i]}(s)} = \frac{\zeta(s)\,\zeta(s - 1)}{\zeta(s)\, L(s, \chi_4)} = \frac{\zeta(s - 1)}{L(s, \chi_4)} = \zeta_C(s)!$$
>
> 甚至在坏素数 $p = 2$ 处也丝毫不差：$\frac{1/((1-T)(1-2T))}{1/(1-T)} = \frac{1}{1-2T}$！这一减一除将在[第 7 章动机](./07-grothendieck-motives.md)里得到更深层的结构解释。

### 实例 4：椭圆曲线 $E$（好约化素数）

设 $E$ 是定义在 $\mathbb{Q}$ 上的椭圆曲线（见[第 2 章](./02-curves-elliptic-curves-abelian-varieties.md)），选定一个整系数 Weierstrass 模型 $\mathcal{E}$。对于除了有限多个**坏约化素数**以外的所有素数 $p$，约化后的曲线 $E_p$ 仍是 $\mathbb{F}_p$ 上的光滑椭圆曲线。

我们定义**Frobenius 迹** $a_p$：

$$a_p := p + 1 - \lvert E_p(\mathbb{F}_p) \rvert.$$

直观上，$\mathbb{P}^1(\mathbb{F}_p)$ 有 $p + 1$ 个点，$a_p$ 衡量的是 $E_p(\mathbb{F}_p)$ 偏离 $p + 1$ 的程度。著名的 **Hasse 定理**指出，这个偏离受到严格的平方根界控制：

$$\lvert a_p \rvert \le 2\sqrt{p}.$$

由 Hasse 定理，二次多项式 $1 - a_p T + p T^2$ 的判别式 $a_p^2 - 4p \le 0$，因此它在 $\mathbb{C}$ 中分解为一对共轭根（倒数根）：

$$1 - a_p T + p T^2 = (1 - \alpha_p T)(1 - \bar{\alpha}_p T), \qquad \alpha_p + \bar{\alpha}_p = a_p,\quad \alpha_p \bar{\alpha}_p = p,\quad \lvert \alpha_p \rvert = \sqrt{p}.$$

进一步（由 Hasse / Weil 证明，我们将在[第 5](./05-weil-conjectures.md)、[第 6 章](./06-weil-cohomology-and-etale-cohomology.md)看到它源自 Frobenius 在 Tate 模 $T_\ell(E)$ 上的特征多项式），对**所有** $n \ge 1$ 都有：

$$\lvert E_p(\mathbb{F}_{p^n}) \rvert = p^n + 1 - \alpha_p^n - \bar{\alpha}_p^n.$$

（核对 $n = 1$：$\alpha_p + \bar{\alpha}_p = a_p$，正好还原 $p + 1 - a_p$！）

将此公式代进局部 Zeta 函数：

$$\begin{aligned}
Z(E_p, T)
&= \exp\!\left(\sum_{n \ge 1} \frac{p^n + 1 - \alpha_p^n - \bar{\alpha}_p^n}{n} T^n\right) \\
&= \frac{(1 - \alpha_p T)(1 - \bar{\alpha}_p T)}{(1 - T)(1 - pT)}
= \frac{1 - a_p T + p T^2}{(1 - T)(1 - pT)}.
\end{aligned}$$

对所有好约化素数取乘积（令 $T = p^{-s}$），并定义（暂时只包含好素数的）椭圆曲线 $L$-函数

$$L^{\text{good}}(E, s) := \prod_{p\text{ good}} \frac{1}{1 - a_p p^{-s} + p^{1 - 2s}},$$

我们就得到：

$$\boxed{\;\zeta_E^{\text{good}}(s) = \frac{\zeta^{\text{good}}(s)\,\zeta^{\text{good}}(s - 1)}{L^{\text{good}}(E, s)}.\;}$$

**具体数值检验**：取椭圆曲线 $E\colon y^2 = x^3 - x$（仅在 $p = 2$ 处坏约化），在 $p = 5$ 处逐个尝试 $x \in \mathbb{F}_5$：
- $x = 0, 1, 4$：$x^3 - x \equiv 0$，各给出 $1$ 个点 $(x, 0)$；
- $x = 2$：$x^3 - x = 6 \equiv 1 = (\pm 1)^2$，给出 $2$ 个点；
- $x = 3$：$x^3 - x = 24 \equiv 4 = (\pm 2)^2$，给出 $2$ 个点；
- 再加无穷远点 $\infty$：总计 $\lvert E(\mathbb{F}_5) \rvert = 3 + 2 + 2 + 1 = 8$。

因此 $a_5 = 5 + 1 - 8 = -2$（检验 Hasse 界：$\lvert -2 \rvert = 2 \le 2\sqrt{5} \approx 4.47$）。解 $1 + 2T + 5T^2 = (1 - \alpha_5 T)(1 - \bar{\alpha}_5 T)$ 得 $\alpha_5 = -1 + 2i, \bar{\alpha}_5 = -1 - 2i$，满足 $\lvert \alpha_5 \rvert^2 = 5$。公式预言

$$\lvert E(\mathbb{F}_{25}) \rvert = 25 + 1 - \left((-1+2i)^2 + (-1-2i)^2\right) = 26 - (-3 - 3) = 32.$$

（对照 Hasse 界：$\lvert 25 + 1 - 32 \rvert = 6 \le 2\sqrt{25} = 10$！）

而 $L(E, s)$ 将在[数论第 7 章](../../number-theory/docs/07-modular-forms-and-modularity.md)通过**模性定理**（Wiles 等）与一个权重为 $2$ 的模形式 $f$ 的 $L$-函数相等！

---

## 5. 小结对比表与"尚未完备化"提醒

| 算术对象 $X$ | $\lvert X(\mathbb{F}_{p^n}) \rvert$ | 局部 $Z(X_p, T)$ | 全局 $\zeta_X(s)$ |
| :--- | :--- | :--- | :--- |
| 点 $\operatorname{Spec}\mathbb{Z}$ | $1$ | $\dfrac{1}{1 - T}$ | $\zeta(s)$ |
| 仿射直线 $\mathbb{A}^1_\mathbb{Z}$ | $p^n$ | $\dfrac{1}{1 - pT}$ | $\zeta(s - 1)$ |
| 射影直线 $\mathbb{P}^1_\mathbb{Z}$ | $p^n + 1$ | $\dfrac{1}{(1-T)(1-pT)}$ | $\zeta(s)\zeta(s - 1)$ |
| 圆 $x^2 + y^2 = 1$ | $p^n - \chi_4(p)^n$ | $\dfrac{1 - \chi_4(p)T}{1 - pT}$ | $\dfrac{\zeta(s - 1)}{L(s, \chi_4)}$ |
| 高斯整数 $\operatorname{Spec}\mathbb{Z}[i]$ | $1 + \chi_4(p)^n$ | $\dfrac{1}{(1-T)(1-\chi_4(p)T)}$ | $\zeta(s) L(s, \chi_4)$ |
| 椭圆曲线 $E$（好素数） | $p^n + 1 - \alpha_p^n - \bar{\alpha}_p^n$ | $\dfrac{1 - a_p T + pT^2}{(1-T)(1-pT)}$ | $\dfrac{\zeta(s)\zeta(s - 1)}{L(E, s)}$（差有限个坏素数） |

> **重要** · **必须牢记：$\zeta_X(s)$ 公式尚未"完备化（completed）"！**  
> 正如黎曼 $\zeta(s)$ 必须乘上无穷远素数处的 Gamma 因子 $\pi^{-s/2}\Gamma(s/2)$ 才能得到满足对称函数方程 $\xi(s) = \xi(1 - s)$ 的 $\xi(s)$，一般概形的 $\zeta_X(s)$（以及每个 $L(H^k(X), s)$）也需要两类修正才能满足函数方程：
> 1. 精修**坏素数处的局部因子**（用第 6 章的惰性群不变量 $H^k_{\text{ét}}(X_{\overline{\mathbb{Q}}}, \mathbb{Q}_\ell)^{I_p}$ 定义，而不是直接套坏模型的点计数）；
> 2. 乘上由 Hodge 结构决定的**阿基米德（无穷远）$\Gamma$-因子**与**导子因子** $N^{s/2}$。

---

## 6. 小结

1. **局部 Zeta 函数** $Z(X_p, T) = \exp\!\left(\sum_{n\ge 1} \frac{\lvert X_p(\mathbb{F}_{p^n}) \rvert}{n} T^n\right)$ 与闭点欧拉乘积 $\prod_{x\in\lvert X_p\rvert} (1 - T^{\deg x})^{-1}$ 严格等价，核心桥梁是 $\lvert X_p(\mathbb{F}_{p^n}) \rvert = \sum_{d \mid n} d N_d$。
2. **Hasse–Weil（Serre）公式**：将 $\lvert X \rvert$ 按素数分层并令 $T = p^{-s}$，得 $\zeta_X(s) = \prod_p \exp\!\left(\sum_{n\ge 1} \frac{\lvert X(\mathbb{F}_{p^n}) \rvert}{n} p^{-ns}\right)$。
3. **四个典型公式**：$\zeta_{\mathrm{pt}}(s) = \zeta(s)$，$\zeta_{\mathbb{A}^1}(s) = \zeta(s-1)$，$\zeta_{\mathbb{P}^1}(s) = \zeta(s)\zeta(s-1)$，$\zeta_C(s) = \zeta(s-1)/L(s, \chi_4)$，$\zeta_E^{\text{good}}(s) = \zeta(s)\zeta(s-1)/L(E, s)$。
4. **结构初现**：所有例子都能拆成一堆"分子/分母上的 $L$-函数"，且自变量平移反映了**维数 / 权重**——这正是下一章 Weil 猜想的出发点。

---

## 自检问题

**1.** 已知某曲线 $X_2$ 在 $\mathbb{F}_2$ 上满足 $\lvert X_2(\mathbb{F}_2) \rvert = 3$、$\lvert X_2(\mathbb{F}_4) \rvert = 5$、$\lvert X_2(\mathbb{F}_8) \rvert = 9$、$\lvert X_2(\mathbb{F}_{16}) \rvert = 17$。求度数 $d = 1, 2, 3, 4$ 的闭点个数 $N_1, N_2, N_3, N_4$，并核对欧拉乘积展开到 $T^4$ 项。

<details markdown="1"><summary>点击显示答案</summary>

利用 $\lvert X_2(\mathbb{F}_{2^n}) \rvert = \sum_{d \mid n} d N_d$ 逐个解出：
- $n = 1$：$1\cdot N_1 = 3 \implies N_1 = 3$；
- $n = 2$：$N_1 + 2 N_2 = 5 \implies 3 + 2 N_2 = 5 \implies N_2 = 1$；
- $n = 3$：$N_1 + 3 N_3 = 9 \implies 3 + 3 N_3 = 9 \implies N_3 = 2$；
- $n = 4$：$N_1 + 2 N_2 + 4 N_4 = 17 \implies 3 + 2 + 4 N_4 = 17 \implies N_4 = 3$。

实际上这正是射影直线 $\mathbb{P}^1_{\mathbb{F}_2}$（$\lvert \mathbb{P}^1(\mathbb{F}_{2^n}) \rvert = 2^n + 1$）！欧拉乘积到 $T^4$ 项为：

$$(1 - T)^{-3}(1 - T^2)^{-1}(1 - T^3)^{-2}(1 - T^4)^{-3} \equiv (1 + 3T + 6T^2 + 10T^3 + 15T^4)(1 + T^2 + T^4)(1 + 2T^3)(1 + 3T^4)$$

逐步计算至 $T^4$：
- $(1 + 3T + 6T^2 + 10T^3 + 15T^4)(1 + T^2 + T^4) \equiv 1 + 3T + 7T^2 + 13T^3 + 22T^4$；
- 再乘 $(1 + 2T^3 + 3T^4)$：
  - $T^0$: $1$
  - $T^1$: $3$
  - $T^2$: $7$
  - $T^3$: $13 + 2 = 15$
  - $T^4$: $22 + 3\cdot 2 + 3 = 31$。

对照 $\frac{1}{(1-T)(1-2T)} = (1 + T + T^2 + T^3 + T^4)(1 + 2T + 4T^2 + 8T^3 + 16T^4) \equiv 1 + 3T + 7T^2 + 15T^3 + 31T^4 \pmod{T^5}$，完全一致！

</details>

**2.** 在圆 $C\colon x^2 + y^2 = 1$ 上，求 $Z(C_5, T)$ 与 $Z(C_7, T)$，并计算 $C(\mathbb{F}_{25})$、$C(\mathbb{F}_{49})$ 与 $C(\mathbb{F}_{343})$ 的点数。

<details markdown="1"><summary>点击显示答案</summary>

使用 $\lvert C(\mathbb{F}_{p^n}) \rvert = p^n - \chi_4(p)^n$ 与 $Z(C_p, T) = \frac{1 - \chi_4(p)T}{1 - pT}$：
- 对于 $p = 5 \equiv 1 \pmod{4}$，$\chi_4(5) = +1$：

$$Z(C_5, T) = \frac{1 - T}{1 - 5T}, \qquad \lvert C(\mathbb{F}_{25}) \rvert = 5^2 - 1^2 = 24.$$

- 对于 $p = 7 \equiv 3 \pmod{4}$，$\chi_4(7) = -1$：

$$Z(C_7, T) = \frac{1 + T}{1 - 7T}, \qquad \lvert C(\mathbb{F}_{49}) \rvert = 7^2 - (-1)^2 = 48, \qquad \lvert C(\mathbb{F}_{343}) \rvert = 7^3 - (-1)^3 = 344.$$

几何检验：对 $C(\mathbb{F}_{343})$，因为 $343 = 7^3 \equiv 3 \pmod{4}$，$-1$ 在 $\mathbb{F}_{343}$ 中没有平方根，立体投影给出的 $343$ 个 $t$ 全部对应圆上的点，加上 $(-1, 0)$ 正好是 $344$ 个点！

</details>

**3.** 考虑乘法群概形 $\mathbb{G}_m = \operatorname{Spec}\mathbb{Z}[x, x^{-1}]$（即双曲线 $xy = 1$）。直接计算 $\lvert \mathbb{G}_m(\mathbb{F}_{p^n}) \rvert$、$Z((\mathbb{G}_m)_p, T)$ 与 $\zeta_{\mathbb{G}_m}(s)$，并对比它与圆 $C$ 的 Zeta 函数在 $p \equiv 1 \pmod{4}$ 处的局部因子。

<details markdown="1"><summary>点击显示答案</summary>

$\mathbb{G}_m(\mathbb{F}_{p^n}) = \mathbb{F}_{p^n}^\times$，所以点数为

$$\lvert \mathbb{G}_m(\mathbb{F}_{p^n}) \rvert = p^n - 1.$$

局部 Zeta 函数：

$$Z((\mathbb{G}_m)_p, T) = \exp\!\left(\sum_{n\ge 1} \frac{p^n - 1}{n} T^n\right) = \frac{1 - T}{1 - pT}.$$

全局得：

$$\zeta_{\mathbb{G}_m}(s) = \frac{\zeta(s - 1)}{\zeta(s)}.$$

对比圆 $C$：在 $p \equiv 1 \pmod{4}$ 处，$\chi_4(p) = 1$，故 $Z(C_p, T) = \frac{1 - T}{1 - pT} = Z((\mathbb{G}_m)_p, T)$！原因非常漂亮：当 $p \equiv 1 \pmod{4}$ 时，$-1$ 在 $\mathbb{F}_p$ 中有平方根 $i$，做线性变量代换 $u = x + iy, v = x - iy$，圆方程 $x^2 + y^2 = 1$ 在 $\mathbb{F}_p$ 上就**同构**变成了双曲线 $uv = 1$，即 $C_p \cong (\mathbb{G}_m)_p$！而在 $p \equiv 3 \pmod{4}$ 处，$C_p$ 是 $\mathbb{G}_m$ 的一个**二次扭转（quadratic twist）**（要到 $\mathbb{F}_{p^2}$ 上才变成 $\mathbb{G}_m$）。

</details>

**4.** 设椭圆曲线 $E$ 在素数 $p = 3$ 处有好约化，且满足 $\lvert E(\mathbb{F}_3) \rvert = 7$。求出 $a_3$、$Z(E_3, T)$ 以及 $\lvert E(\mathbb{F}_9) \rvert$ 和 $\lvert E(\mathbb{F}_{27}) \rvert$。

<details markdown="1"><summary>点击显示答案</summary>

$a_3 = 3 + 1 - 7 = -3$。验证 Hasse 界：$\lvert -3 \rvert = 3 \le 2\sqrt{3} \approx 3.464$，合法！
局部 Zeta 函数：

$$Z(E_3, T) = \frac{1 - a_3 T + 3T^2}{(1 - T)(1 - 3T)} = \frac{1 + 3T + 3T^2}{(1 - T)(1 - 3T)}.$$

设 $1 + 3T + 3T^2 = (1 - \alpha T)(1 - \bar{\alpha} T)$，则 $\alpha + \bar{\alpha} = -3$、$\alpha \bar{\alpha} = 3$。利用牛顿恒等式计算幂和 $s_n = \alpha^n + \bar{\alpha}^n$：
- $s_1 = -3$；
- $s_2 = s_1^2 - 2\alpha\bar{\alpha} = (-3)^2 - 6 = 3$；
- $s_3 = s_1 s_2 - (\alpha\bar{\alpha}) s_1 = (-3)(3) - 3(-3) = 0$。

因此：

$$\lvert E(\mathbb{F}_9) \rvert = 9 + 1 - s_2 = 10 - 3 = 7, \qquad \lvert E(\mathbb{F}_{27}) \rvert = 27 + 1 - s_3 = 28 - 0 = 28.$$

（注意 $\lvert E(\mathbb{F}_3) \rvert = \lvert E(\mathbb{F}_9) \rvert = 7$ 并不矛盾——恰恰说明此时 $E(\mathbb{F}_9) = E(\mathbb{F}_3)$，没有新增的二次扩域有理点！）

</details>

**5.** 假设某个 $\mathbb{Z}$ 上有限型概形 $X$ 可以分解成一个闭子概形 $Z$ 和它的开补集 $U = X \setminus Z$ 的无交并。证明它们的 Hasse–Weil Zeta 函数满足乘法性：

$$\zeta_X(s) = \zeta_Z(s)\, \zeta_U(s).$$

<details markdown="1"><summary>点击显示答案</summary>

对于任意素数 $p$ 和任意 $n \ge 1$，由于 $\operatorname{Spec}\mathbb{F}_{p^n}$ 只包含单个点，任意态射 $f\colon \operatorname{Spec}\mathbb{F}_{p^n} \to X$ 的像要么落在闭子集 $Z$ 中，要么落在开子集 $U = X \setminus Z$ 中，且二者互斥。
- 若像落在 $U$ 中，因为 $U$ 是开子概形，$f$ 唯一分解通过 $U$；
- 若像落在 $Z$ 中，因为 $\mathbb{F}_{p^n}$ 是**约化环**（无非零幂零元），$f$ 唯一分解通过闭子概形 $Z$（具体而言，在仿射块 $\operatorname{Spec} A$ 上，若 $Z = V(I)$，环同态 $\psi\colon A \to \mathbb{F}_{p^n}$ 满足 $\ker\psi \supseteq \sqrt{I} \supseteq I$，故唯一通过 $A/I$）。

因此存在无交并 $X(\mathbb{F}_{p^n}) = Z(\mathbb{F}_{p^n}) \sqcup U(\mathbb{F}_{p^n})$，即

$$\lvert X(\mathbb{F}_{p^n}) \rvert = \lvert Z(\mathbb{F}_{p^n}) \rvert + \lvert U(\mathbb{F}_{p^n}) \rvert.$$

代进局部 Zeta 函数的指数定义，求和变乘积：

$$Z(X_p, T) = \exp\!\left(\sum_{n\ge 1} \frac{\lvert Z(\mathbb{F}_{p^n}) \rvert + \lvert U(\mathbb{F}_{p^n}) \rvert}{n} T^n\right) = Z(Z_p, T)\, Z(U_p, T).$$

令 $T = p^{-s}$ 并对所有素数 $p \in \mathcal{P}$ 取乘积（在共同绝对收敛域内），即得 $\zeta_X(s) = \zeta_Z(s)\,\zeta_U(s)$。

（另一种更快的证明：在闭点集合上 $\lvert X \rvert = \lvert Z \rvert \sqcup \lvert U \rvert$ 且每个闭点的剩余域不变，直接在欧拉乘积上拆开即可！）

</details>

---

## 参考

- Ireland & Rosen, *A Classical Introduction to Modern Number Theory*, Chapter 11（有限域 Zeta 函数、等价性证明与初等实例）。
- Silverman, *The Arithmetic of Elliptic Curves*, Chapter V §1–2（椭圆曲线的局部 Zeta 函数与 Hasse 定理）。
- Serre, *Zeta and L-functions*, in *Arithmetical Algebraic Geometry* (1965)（$\mathbb{Z}$ 上有限型概形的 Hasse–Weil Zeta 函数）。
- Milne, *Lectures on Étale Cohomology*, Chapter 26（局部 Zeta 函数与 Weil 猜想引言）。
