# Hilbert 空间、正交投影与谱理论

> 路线图位置：分析与偏微分方程 · 第 2 章
> 前置知识：线性代数（内积、Gram–Schmidt 正交化、厄米矩阵对角化）、[第 1 章](./01-measure-lebesgue-lp.md)（$L^2$ 空间、Cauchy–Schwarz 与 Riesz–Fischer 完备性）。
> 学习目标：掌握抽象 Hilbert 空间及其几何（正交分解与唯一投影）、正交规范基与 Parseval 等式（以 Fourier 级数为具体模型），理解 Riesz 表示定理如何定义伴随算子，把握紧自伴算子谱定理的直觉与框架，并完整证明正半定算子的二阶矩有效秩不等式 $\operatorname{rank} T \ge (\operatorname{tr} T)^2 / \operatorname{tr}(T^2)$ 及其在数论证明中的作用。

---

## 1. 一句话总结

**Hilbert 空间把欧几里得几何里的"长度、夹角与垂足"完完整整搬到了无穷维函数空间 $L^2$ 上；在此之上，紧自伴算子几乎和有限维厄米矩阵一样可以对角化，而一条基于 Cauchy–Schwarz 的有效秩不等式能从二阶矩数据直接锁住算子像空间的维数下界。**

---

## 2. 内积空间、Cauchy–Schwarz 不等式与完备化

### 2.1 内积与数学/物理记号对照

设 $\mathcal{H}$ 是复数域 $\mathbb{C}$ 上的线性空间。映射 $\langle \cdot, \cdot \rangle\colon \mathcal{H}\times\mathcal{H} \to \mathbb{C}$ 称为**内积**，如果对所有 $x, y, z \in \mathcal{H}$ 和 $\alpha, \beta \in \mathbb{C}$ 满足：

1. **共轭对称性**：$\langle y, x\rangle = \overline{\langle x, y\rangle}$；
2. **第一变量线性**：$\langle \alpha x + \beta y, z\rangle = \alpha\langle x, z\rangle + \beta\langle y, z\rangle$（从而第二变量**共轭线性**：$\langle x, \alpha y\rangle = \bar{\alpha}\langle x, y\rangle$）；
3. **正定性**：$\langle x, x\rangle \ge 0$，且 $\langle x, x\rangle = 0 \iff x = 0$。

> **注记（与量子力学书的约定对照）**：本系列数学书采用"**第一变量线性**"惯例，这与[量子力学第 3 章](../../quantum-mechanics/docs/03-formalism-hilbert-dirac.md)中的 Dirac 记号 $\langle \phi\rvert\psi\rangle$（右矢线性、左矢共轭线性）恰好相反。翻译公式时只需记住把内积左右两项对调即可，所有几何结论（范数、正交、自伴、谱定理）完全一致。

定义诱导范数 $\lVert x\rVert = \sqrt{\langle x, x\rangle}$。最核心的不等式在任何内积空间都成立：

> **定理（Cauchy–Schwarz 不等式）**：对所有 $x, y \in \mathcal{H}$，有 $\lvert\langle x, y\rangle\rvert \le \lVert x\rVert\,\lVert y\rVert$，等号成立当且仅当 $x, y$ 线性相关。

**证明**：若 $y=0$ 显然。若 $y\ne 0$，对任意 $\lambda \in \mathbb{C}$，展开非负量 $\lVert x - \lambda y\rVert^2 \ge 0$：

$$0 \le \langle x - \lambda y, x - \lambda y\rangle = \lVert x\rVert^2 - \lambda\langle y, x\rangle - \bar{\lambda}\langle x, y\rangle + \lvert\lambda\rvert^2\lVert y\rVert^2.$$

取最巧妙的值 $\lambda = \frac{\langle x, y\rangle}{\lVert y\rVert^2}$（正是 $x$ 在 $y$ 方向上的投影系数！），代入即得

$$0 \le \lVert x\rVert^2 - \frac{\lvert\langle x, y\rangle\rvert^2}{\lVert y\rVert^2} \implies \lvert\langle x, y\rangle\rvert^2 \le \lVert x\rVert^2 \lVert y\rVert^2.$$

等号成立当且仅当 $x - \lambda y = 0$，即 $x, y$ 线性相关。证毕。

由 Cauchy–Schwarz 立刻推出三角不等式 $\lVert x+y\rVert^2 = \lVert x\rVert^2 + 2\operatorname{Re}\langle x,y\rangle + \lVert y\rVert^2 \le (\lVert x\rVert + \lVert y\rVert)^2$，故 $\lVert\cdot\rVert$ 是真正的范数。

### 2.2 平行四边形法则与 Hilbert 空间的定义

直接展开 $\lVert x+y\rVert^2$ 与 $\lVert x-y\rVert^2$ 并相加，交叉项恰好抵消，得到**平行四边形法则**：

$$\lVert x + y\rVert^2 + \lVert x - y\rVert^2 = 2\lVert x\rVert^2 + 2\lVert y\rVert^2.$$

这是范数源自内积的"指纹"（例如在 $L^p([0,1])$ 上只有 $p=2$ 满足它，可取 $f=\mathbf{1}_{[0,1/2]}$、$g=\mathbf{1}_{[1/2,1]}$ 检验：$2 \cdot 2^{p}$ 仅在 $p=2$ 匹配）。

**定义**：按诱导范数 $\lVert\cdot\rVert$ **完备**的内积空间称为 **Hilbert 空间**。

三个最常用的原型：

1. **有限维欧氏/酉空间 $\mathbb{C}^n$**：$\langle x, y\rangle = \sum_{j=1}^n x_j \overline{y_j}$；
2. **平方可和序列空间 $\ell^2(\mathbb{N})$**：$\langle a, b\rangle = \sum_{n=1}^\infty a_n \overline{b_n}$；
3. **平方可积函数空间 $L^2(X, \mu)$**：$\langle f, g\rangle = \int_X f(x)\overline{g(x)}\,\mathrm{d}\mu(x)$。其完备性正是由[第 1 章](./01-measure-lebesgue-lp.md)的 **Riesz–Fischer 定理**保证！

（如果手头只有一个不完备的内积空间，例如 $[0,1]$ 上的连续函数 $C([0,1])$ 配 $L^2$ 内积，它的 Cauchy 列未必收敛到连续函数，但总可以像从 $\mathbb{Q}$ 构造 $\mathbb{R}$ 一样做完备化，得到的正是 $L^2([0,1])$。）

---

## 3. 闭子空间的正交分解与唯一正交投影

在有限维里，"点到子空间的垂足唯一存在"靠挑正交基算出来；但在无穷维 Hilbert 空间里，无需先找基，只需**平行四边形法则 + 完备性**就能一举证明！

### 3.1 闭凸集最近点定理（引理）

设 $K \subseteq \mathcal{H}$ 是非空闭凸集，$x \in \mathcal{H}$。记距离 $d = \inf_{y\in K} \lVert x - y\rVert$。则存在**唯一**的 $y_0 \in K$ 使 $\lVert x - y_0\rVert = d$。

**证明**：取极小化序列 $\{y_n\} \subseteq K$ 使 $\lVert x - y_n\rVert \to d$。对任意 $m, n$，在平行四边形法则中代入 $u = x - y_m$ 与 $v = x - y_n$：

$$\lVert y_n - y_m\rVert^2 + \lVert 2x - (y_m + y_n)\rVert^2 = 2\lVert x - y_m\rVert^2 + 2\lVert x - y_n\rVert^2.$$

关键一步：因 $K$ 是**凸集**，中点 $\frac{y_m + y_n}{2} \in K$，所以 $\left\lVert x - \frac{y_m+y_n}{2}\right\rVert \ge d$，即 $\lVert 2x - (y_m+y_n)\rVert^2 \ge 4d^2$。移项得

$$\lVert y_n - y_m\rVert^2 \le 2\lVert x - y_m\rVert^2 + 2\lVert x - y_n\rVert^2 - 4d^2 \xrightarrow{m,n\to\infty} 2d^2 + 2d^2 - 4d^2 = 0.$$

因此 $\{y_n\}$ 是 Cauchy 列！由 $\mathcal{H}$ **完备**，存在 $y_0\in\mathcal{H}$ 使 $y_n \to y_0$；由 $K$ **闭**，$y_0 \in K$；由范数连续性，$\lVert x - y_0\rVert = \lim \lVert x - y_n\rVert = d$。

若另有一点 $y_0' \in K$ 也达到 $d$，把 $y_m = y_0, y_n = y_0'$ 代入同一不等式即得 $\lVert y_0' - y_0\rVert^2 \le 0$，故 $y_0' = y_0$。唯一性得证！

### 3.2 正交分解定理

对子集 $M \subseteq \mathcal{H}$，定义其**正交补** $M^\perp = \{z \in \mathcal{H} \colon \langle z, y\rangle = 0,\;\forall y \in M\}$。容易检查 $M^\perp$ 总是闭子空间。

> **定理（正交分解）**：设 $M$ 是 Hilbert 空间 $\mathcal{H}$ 的**闭子空间**。则每个 $x \in \mathcal{H}$ 都可以**唯一**分解为

$$\boxed{\;x = y + z, \qquad y \in M,\quad z \in M^\perp,\;}$$

记作 $\mathcal{H} = M \oplus M^\perp$，并有勾股定理 $\lVert x\rVert^2 = \lVert y\rVert^2 + \lVert z\rVert^2$。

**证明**：闭子空间 $M$ 当然是闭凸集。由上述引理，存在唯一的 $y \in M$ 使 $\lVert x - y\rVert = d = \inf_{w\in M}\lVert x - w\rVert$。令 $z = x - y$，只需验证 $z \in M^\perp$。

任取 $w \in M$（不妨设 $w \ne 0$）和任意 $t \in \mathbb{C}$。因 $y + tw \in M$，距离极小性给出

$$d^2 \le \lVert x - (y + tw)\rVert^2 = \lVert z - tw\rVert^2 = d^2 - 2\operatorname{Re}\big(\bar{t}\langle z, w\rangle\big) + \lvert t\rvert^2 \lVert w\rVert^2.$$

取 $t = \varepsilon \langle z, w\rangle$（$\varepsilon \in \mathbb{R}$），得 $0 \le -2\varepsilon\lvert\langle z, w\rangle\rvert^2 + \varepsilon^2 \lvert\langle z, w\rangle\rvert^2 \lVert w\rVert^2$。若 $\langle z, w\rangle \ne 0$，除以 $\lvert\langle z, w\rangle\rvert^2$ 得 $2\varepsilon \le \varepsilon^2 \lVert w\rVert^2$，对充分小的 $\varepsilon \gt 0$ 矛盾！故 $\langle z, w\rangle = 0$，即 $z \in M^\perp$。

**唯一性**：若另有 $x = y' + z'$（$y'\in M, z'\in M^\perp$），则 $y - y' = z' - z \in M \cap M^\perp = \{0\}$（自身内积为 $0$ 必为 $0$），故 $y = y', z = z'$。证毕。

把 $x$ 映到 $y$ 的映射记为 $P_M\colon \mathcal{H}\to\mathcal{H}$，称为到 $M$ 的**正交投影算子**。由唯一性与勾股定理立即读出其四条代数指纹：

1. **线性**；
2. **有界压缩**：$\lVert P_M x\rVert \le \lVert x\rVert$；
3. **幂等**：$P_M^2 = P_M$；
4. **自伴**：$\langle P_M x_1, x_2\rangle = \langle y_1, y_2 + z_2\rangle = \langle y_1, y_2\rangle = \langle y_1 + z_1, y_2\rangle = \langle x_1, P_M x_2\rangle$。

**几何算例**：在 $L^2([-\pi, \pi])$ 中，取 $M_N = \operatorname{span}\{e^{inx}\colon \lvert n\rvert \le N\}$（有限维自动封闭！）。任何 $f\in L^2$ 到 $M_N$ 的最佳平方逼近 $P_{M_N} f$ 恰好就是它的 $N$ 阶 Fourier 部分和！

---

## 4. 正交规范基、Bessel 不等式与 Parseval 等式

一族向量 $\{e_n\}_{n=1}^\infty$ 若满足 $\langle e_j, e_k\rangle = \delta_{jk}$，称为**正交规范系**。

### 4.1 Bessel 不等式

任取 $f \in \mathcal{H}$ 和 $N \ge 1$。记 $S_N = \sum_{n=1}^N \langle f, e_n\rangle e_n$（正是 $f$ 在 $M_N = \operatorname{span}\{e_1,\dots,e_N\}$ 上的正交投影）。展开残差范数平方：

$$0 \le \lVert f - S_N\rVert^2 = \lVert f\rVert^2 - \sum_{n=1}^N \lvert\langle f, e_n\rangle\rvert^2 - \sum_{n=1}^N \lvert\langle f, e_n\rangle\rvert^2 + \sum_{n=1}^N \lvert\langle f, e_n\rangle\rvert^2 = \lVert f\rVert^2 - \sum_{n=1}^N \lvert\langle f, e_n\rangle\rvert^2.$$

因此 $\sum_{n=1}^N \lvert\langle f, e_n\rangle\rvert^2 \le \lVert f\rVert^2$。令 $N\to\infty$，得到 **Bessel 不等式**：

$$\sum_{n=1}^\infty \lvert\langle f, e_n\rangle\rvert^2 \le \lVert f\rVert^2.$$

### 4.2 完全性与 Parseval 等式

若 $\{e_n\}$ 的有限线性组合在 $\mathcal{H}$ 中稠密（即 $\overline{\operatorname{span}\{e_n\}} = \mathcal{H}$），称 $\{e_n\}$ 为**正交规范基**（或**完全正交规范系**）。此时 $\mathcal{H}$ 是可分的，且以下四条彼此等价：

1. $\{e_n\}$ 是正交规范基；
2. 若 $\langle f, e_n\rangle = 0$ 对所有 $n$ 成立，则 $f = 0$（不能再塞进新的正交单位向量）；
3. 对每个 $f \in \mathcal{H}$，级数 $\sum_{n=1}^\infty \langle f, e_n\rangle e_n$ 在 $\mathcal{H}$ **范数**意义下收敛到 $f$；
4. **Parseval 等式**：对所有 $f \in \mathcal{H}$，有

$$\boxed{\;\lVert f\rVert^2 = \sum_{n=1}^\infty \lvert\langle f, e_n\rangle\rvert^2.\;}$$

（极化后还有内积版：$\langle f, g\rangle = \sum_{n=1}^\infty \langle f, e_n\rangle \overline{\langle g, e_n\rangle}$。）

### 4.3 算例：Fourier 级数秒算 Basel 和

在 $L^2([-\pi, \pi])$ 中，$e_n(x) = \frac{1}{\sqrt{2\pi}} e^{inx}$（$n \in \mathbb{Z}$）构成正交规范基。对 $f(x) = x$ 计算 Fourier 系数：

- $n = 0$：$\langle x, e_0\rangle = \frac{1}{\sqrt{2\pi}}\int_{-\pi}^\pi x\,\mathrm{d}x = 0$；
- $n \ne 0$：分部积分得

$$\langle x, e_n\rangle = \frac{1}{\sqrt{2\pi}}\int_{-\pi}^\pi x e^{-inx}\,\mathrm{d}x = \frac{1}{\sqrt{2\pi}}\left[\frac{x e^{-inx}}{-in} + \frac{e^{-inx}}{n^2}\right]_{-\pi}^\pi = \frac{\sqrt{2\pi}\,i\,(-1)^n}{n}.$$

于是 $\lvert\langle x, e_n\rangle\rvert^2 = \frac{2\pi}{n^2}$。另一方面 $\lVert x\rVert^2 = \int_{-\pi}^\pi x^2\,\mathrm{d}x = \frac{2\pi^3}{3}$。代入 Parseval 等式：

$$\frac{2\pi^3}{3} = \sum_{n\in\mathbb{Z}\setminus\{0\}} \frac{2\pi}{n^2} = 4\pi \sum_{n=1}^\infty \frac{1}{n^2} \implies \sum_{n=1}^\infty \frac{1}{n^2} = \frac{\pi^2}{6}.$$

（注意 $f(x)=x$ 在端点 $x=\pm\pi$ 周期延拓后不连续，Fourier 级数在端点不逐点收敛到 $f$，但在 $L^2$ 范数下依然精确收敛，Parseval 等式毫发无损！）

---

## 5. Riesz 表示定理与伴随算子

### 5.1 Riesz 表示定理

线性泛函 $\varphi\colon \mathcal{H}\to\mathbb{C}$ 若满足 $\lVert\varphi\rVert = \sup_{\lVert x\rVert=1}\lvert\varphi(x)\rvert \lt \infty$，称为**有界（连续）线性泛函**，全体构成对偶空间 $\mathcal{H}^*$。

> **定理（Riesz 表示定理）**：对每个 $\varphi \in \mathcal{H}^*$，存在**唯一**的向量 $y_\varphi \in \mathcal{H}$，使得

$$\boxed{\;\varphi(x) = \langle x, y_\varphi\rangle \quad (\forall x \in \mathcal{H}), \qquad \text{且} \qquad \lVert y_\varphi\rVert = \lVert\varphi\rVert.\;}$$

**证明**：若 $\varphi = 0$，取 $y_\varphi = 0$ 即可。若 $\varphi \ne 0$，考察核空间 $M = \ker\varphi$。因 $\varphi$ 连续，$M$ 是 $\mathcal{H}$ 的真**闭子空间**。由第 3 节正交分解定理，$M^\perp \ne \{0\}$，取单位向量 $e \in M^\perp$（$\lVert e\rVert = 1$），从而 $\varphi(e) \ne 0$。

对任意 $x \in \mathcal{H}$，构造向量 $u = x - \frac{\varphi(x)}{\varphi(e)}\,e$。直接检验 $\varphi(u) = \varphi(x) - \varphi(x) = 0$，故 $u \in M$，因此 $\langle u, e\rangle = 0$！展开得

$$\langle x, e\rangle - \frac{\varphi(x)}{\varphi(e)}\underbrace{\langle e, e\rangle}_{=1} = 0 \implies \varphi(x) = \varphi(e)\langle x, e\rangle = \langle x,\, \overline{\varphi(e)}\,e\rangle.$$

令 $y_\varphi = \overline{\varphi(e)}\,e$，存在性得证！唯一性显然：若 $\langle x, y_1\rangle = \langle x, y_2\rangle$ 对所有 $x$ 成立，取 $x = y_1 - y_2$ 即得 $y_1 = y_2$。范数等式：由 Cauchy–Schwarz 有 $\lvert\varphi(x)\rvert \le \lVert y_\varphi\rVert \lVert x\rVert$ 故 $\lVert\varphi\rVert \le \lVert y_\varphi\rVert$；反过来取 $x = y_\varphi/\lVert y_\varphi\rVert$ 达到等号。证毕。

（这意味着在 Hilbert 空间里，连续线性泛函和向量本身之间有一一对应的共轭线性等距同构——数学上称为 $\mathcal{H}$ **自对偶**。）

### 5.2 有界算子、伴随算子 $T^*$ 与自伴算子

线性算子 $T\colon \mathcal{H}_1 \to \mathcal{H}_2$ 的**算子范数**定义为 $\lVert T\rVert = \sup_{\lVert x\rVert = 1} \lVert Tx\rVert$；$\lVert T\rVert \lt \infty$ 时称 $T$ 有界（等价于连续），全体记为 $\mathcal{B}(\mathcal{H}_1, \mathcal{H}_2)$。

固定有界算子 $T\colon \mathcal{H}_1 \to \mathcal{H}_2$ 与向量 $y \in \mathcal{H}_2$，映射 $x \mapsto \langle Tx, y\rangle$ 是 $\mathcal{H}_1$ 上的有界线性泛函（范数 $\le \lVert T\rVert\,\lVert y\rVert$）。由 **Riesz 表示定理**，存在唯一向量（记作 $T^* y \in \mathcal{H}_1$）使得

$$\langle Tx, y\rangle = \langle x, T^* y\rangle \qquad (\forall x \in \mathcal{H}_1,\;\forall y \in \mathcal{H}_2).$$

这样定义的 $T^*\colon \mathcal{H}_2 \to \mathcal{H}_1$ 称为 $T$ 的**伴随算子**（在 $\mathbb{C}^n$ 里就是共轭转置矩阵 $\overline{A}^T$！）。它满足：

- **共轭线性与反序律**：$(\alpha S + \beta T)^* = \bar{\alpha} S^* + \bar{\beta} T^*$，$(ST)^* = T^* S^*$，$(T^*)^* = T$；
- **等距与 $C^*$-恒等式**：$\lVert T^*\rVert = \lVert T\rVert$，且 $\lVert T^* T\rVert = \lVert T\rVert^2$（因 $\lVert Tx\rVert^2 = \langle T^*Tx, x\rangle \le \lVert T^*T\rVert\,\lVert x\rVert^2$）。

当 $\mathcal{H}_1 = \mathcal{H}_2 = \mathcal{H}$ 时，满足 **$T^* = T$**（即 $\langle Tx, y\rangle = \langle x, Ty\rangle$）的有界算子称为**自伴算子**。它像有限维厄米矩阵一样具有两条好性质：

1. **特征值必为实数**：若 $Tx = \lambda x$（$x \ne 0$），则 $\lambda\lVert x\rVert^2 = \langle Tx, x\rangle = \langle x, Tx\rangle = \bar{\lambda}\lVert x\rVert^2 \implies \lambda \in \mathbb{R}$；
2. **不同特征值的特征向量必正交**：若 $Tx = \lambda x, Ty = \mu y$ 且 $\lambda \ne \mu$，则 $(\lambda - \mu)\langle x, y\rangle = \langle Tx, y\rangle - \langle x, Ty\rangle = 0 \implies \langle x, y\rangle = 0$。

> **注记（无界算子的陷阱）**：量子力学中的位置算子 $\hat{x}$、动量算子 $\hat{p}$ 与 Hamiltonian 算子都是**无界**的，此时仅满足"对称"（在稠密定义域上 $\langle Tx, y\rangle = \langle x, Ty\rangle$）**不等于**真正自伴（还必须验证定义域 $D(T^*) = D(T)$）。详见[量子力学 09s2 二次量子化严格版](../../quantum-mechanics/docs/09s2-second-quantization-rigor.md)。本章以下只处理有界算子。

---

## 6. 紧自伴算子谱定理

并非每个有界自伴算子都有足够的特征向量——例如 $L^2([0,1])$ 上的乘法算子 $(Mf)(x) = x f(x)$ 是有界自伴的，但它**一个特征向量也没有**！（因为 $xf(x) = \lambda f(x)$ a.e. 迫使 $f(x) = 0$ a.e.。）

要让无穷维算子重新拥有像有限维厄米矩阵那样的"正交规范特征基 + 离散特征值"，最核心的条件就是**紧性**。

**定义（紧算子）**：算子 $T \in \mathcal{B}(\mathcal{H}_1, \mathcal{H}_2)$ 称为**紧算子**，如果它把任何有界序列 $\{x_n\}$ 映成一个包含收敛子列的序列 $\{Tx_{n_k}\}$。（直觉：它把无限维单位球"压扁"成接近有限维的集合；所有有限秩算子以及它们在算子范数下的极限都是紧算子。）

> **定理（紧自伴算子谱定理 / Hilbert–Schmidt）**：设 $T$ 是可分 Hilbert 空间 $\mathcal{H}$ 上的**紧自伴算子**。则存在由 $T$ 的特征向量组成的 $\mathcal{H}$ 的一组**正交规范基** $\{e_n\}$，对应的特征值 $\lambda_n \in \mathbb{R}$，使得：
>
> 1. 所有非零特征值的重数都是**有限的**；
> 2. 若有无穷多个非零特征值，则它们只能以 **$0$ 为唯一聚点**（即按模长排序后 $\lvert\lambda_1\rvert \ge \lvert\lambda_2\rvert \ge \cdots \to 0$）；
> 3. **谱展开**：对每个 $x \in \mathcal{H}$，有范数收敛的展开式

$$\boxed{\;Tx = \sum_n \lambda_n \langle x, e_n\rangle\,e_n.\;}$$

### 证明路线直觉（"逐层剥洋葱"）

1. **取最外层极值特征值**：对有界自伴算子，可证明算子范数等于 Rayleigh 商的上确界 $\lVert T\rVert = \sup_{\lVert x\rVert=1}\lvert\langle Tx, x\rangle\rvert$。取极小/极大化单位列 $\{x_k\}$ 使 $\langle Tx_k, x_k\rangle \to \lambda_1$（$\lvert\lambda_1\rvert = \lVert T\rVert$）。利用 $T$ 的**紧性**，抽子列使 $Tx_{k_j}$ 强收敛到某向量 $v$；可以验证 $\lVert Tx_{k_j} - \lambda_1 x_{k_j}\rVert^2 \to 0$，从而迫使 $x_{k_j}$ 也收敛到单位特征向量 $e_1 = v/\lambda_1$，满足 $Te_1 = \lambda_1 e_1$！
2. **正交补递归剥离**：因为 $T$ 自伴，正交补 $M_1 = \{e_1\}^\perp$ 是 $T$-不变闭子空间（若 $x\perp e_1$，则 $\langle Tx, e_1\rangle = \langle x, Te_1\rangle = \lambda_1\langle x, e_1\rangle = 0$）。把 $T$ 限制在 $M_1$ 上仍是紧自伴算子，重复第 1 步取出 $\lvert\lambda_2\rvert \le \lvert\lambda_1\rvert$ 与 $e_2 \perp e_1$，如此继续。
3. **特征值趋于 $0$**：若存在无穷多个 $\lvert\lambda_n\rvert \ge c \gt 0$，则有界正交规范列 $\{e_n\}$ 满足 $\lVert Te_m - Te_n\rVert^2 = \lambda_m^2 + \lambda_n^2 \ge 2c^2$，不可能有收敛子列，与 $T$ 紧矛盾！故 $\lambda_n \to 0$。
4. **完备化**：在所有非零特征向量的正交补 $K$ 上，$\lVert T|_K\rVert = \lim \lvert\lambda_n\rvert = 0$，即 $K = \ker T$，补上 $\ker T$ 的正交规范基即得全空间正交规范特征基！

| 算子类别 | 谱的形态 | 是否有正交规范特征基 |
| --- | --- | --- |
| 有限维厄米矩阵 | 有限个实特征值 | 是（总可酉对角化） |
| 紧自伴算子（如 $L^2$ 核积分算子） | 可数实特征值，仅在 $0$ 处聚集，非零重数有限 | 是（Hilbert–Schmidt 谱定理） |
| 一般有界自伴算子（如乘法算子 $xf(x)$） | 可含连续谱（整段区间） | 否（须升级为投影值测度谱定理） |

下一章的 [Hilbert–Schmidt 积分算子](./03-integral-kernels-hilbert-schmidt.md)将是这一定理最重要的舞台。

---

## 7. 正半定算子的二阶矩有效秩不等式

在许多现代数学和数论问题里，我们手头有一族向量（或一个由它们搭出来的投影/核的复合算子 $T$），想知道它们张成的空间维数 $\operatorname{rank} T$ 到底有多大——换句话说，是否"几乎张满了整个环境空间"？直接数特征值往往太难，但**迹（一阶矩 $\operatorname{tr} T$）和平方迹（二阶矩 $\operatorname{tr}(T^2)$）往往非常容易通过积分或求和算出来！**

下面这条极短却极威力巨大的不等式，把这两个可计算的矩直接转化为秩的下界。

### 7.1 定理与完整证明

称自伴算子 $T$ 是**正半定的**（记 $T \ge 0$），如果对所有 $x$ 有 $\langle Tx, x\rangle \ge 0$（等价于其所有特征值 $\lambda_i \ge 0$）。

> **定理（二阶矩有效秩不等式）**：设 $T$ 是非零有限秩（更一般地，非零迹类）正半定自伴算子。则

$$\boxed{\;\operatorname{rank} T \ge \frac{(\operatorname{tr} T)^2}{\operatorname{tr}(T^2)}.\;}$$

等号成立当且仅当 $T$ 的所有非零特征值彼此相等（即 $T = c P$ 是某个有限秩正交投影 $P$ 的正数倍）。

**证明**：设 $r = \operatorname{rank} T$。若 $r = \infty$，右边为有限正数，不等式显然成立。现设 $1 \le r \lt \infty$。由谱定理，列出 $T$ 的全部非零特征值（按重数计）为 $\lambda_1, \dots, \lambda_r \gt 0$，其余特征值皆为 $0$。于是

$$\operatorname{tr} T = \sum_{i=1}^r \lambda_i, \qquad \operatorname{tr}(T^2) = \sum_{i=1}^r \lambda_i^2 \gt 0.$$

对 $\mathbb{R}^r$ 中的两个向量 $(1, 1, \dots, 1)$ 与 $(\lambda_1, \lambda_2, \dots, \lambda_r)$ 应用 **Cauchy–Schwarz 不等式**：

$$\operatorname{tr} T = \sum_{i=1}^r 1 \cdot \lambda_i \le \left(\sum_{i=1}^r 1^2\right)^{1/2} \left(\sum_{i=1}^r \lambda_i^2\right)^{1/2} = \sqrt{r}\,\sqrt{\operatorname{tr}(T^2)}.$$

两边平方后除以正数 $\operatorname{tr}(T^2)$，即得

$$\operatorname{rank} T = r \ge \frac{(\operatorname{tr} T)^2}{\operatorname{tr}(T^2)}.$$

由 Cauchy–Schwarz 的取等条件，等号成立当且仅当 $(\lambda_1, \dots, \lambda_r)$ 与 $(1, \dots, 1)$ 线性相关，即 $\lambda_1 = \lambda_2 = \cdots = \lambda_r = c \gt 0$。证毕。

### 7.2 数值直觉："有效秩"量的是谱的平坦度

定义 $r_{\mathrm{eff}}(T) = \frac{(\operatorname{tr} T)^2}{\operatorname{tr}(T^2)}$。来看两个 $4\times 4$ 对角矩阵的对比：

- **谱完全平坦** $T_1 = \operatorname{diag}(1, 1, 1, 1)$：$\operatorname{tr}(T_1) = 4$，$\operatorname{tr}(T_1^2) = 4$，有效秩 $r_{\mathrm{eff}} = \frac{16}{4} = 4 = \operatorname{rank} T_1$。
- **谱严重坍缩** $T_2 = \operatorname{diag}(10, 0.1, 0.1, 0.1)$：虽然真实秩也是 $4$，但 $\operatorname{tr}(T_2) = 10.3$，$\operatorname{tr}(T_2^2) = 100.03$，有效秩仅为 $r_{\mathrm{eff}} = \frac{106.09}{100.03} \approx 1.06$——能量几乎全塌在第一个方向上！

因此，如果我们在某个 $D$ 维空间里构造出正半定算子 $T$（例如由一族向量 $v_1, \dots, v_N$ 组成的 Gram 型算子 $T = \sum_{k=1}^N \lvert v_k\rangle\langle v_k\rvert$，或某核算子 $A^*A$），**只需同时证明 $\operatorname{tr} T$ 足够大、$\operatorname{tr}(T^2)$ 没有失控**——比如 $\operatorname{tr}(T^2) \le (1+\varepsilon)\frac{(\operatorname{tr} T)^2}{D}$——就能立刻推出

$$\operatorname{rank} T \ge \frac{D}{1 + \varepsilon},$$

强行锁住这族向量或像空间几乎张满了整个 $D$ 维空间！

> **注记（与数论和论文阅读的接口）**：这条看似只有两行证明的不等式，正是 Alpöge 等工作里的定理 B（"平移几乎张满" / almost spanning by translates）与[数论 07s 酉群对偶对与 Theta 提升跷跷板](../../number-theory/docs/07s-unitary-dual-pairs-theta-lifts-seesaw.md)中控制提升维数下界的核心武器——它把棘手的"线性无关计数"问题，转化为可借由迹公式和[第 3 章](./03-integral-kernels-hilbert-schmidt.md) Hilbert–Schmidt 范数 $\operatorname{tr}(T^*T) = \iint \lvert K\rvert^2$ 计算的一二阶矩问题！

---

## 8. 小结

- 内积空间上的 Cauchy–Schwarz 不等式与平行四边形法则给出全部欧氏几何直觉；再加上完备性（如 $L^2$ 的 Riesz–Fischer 定理），便得到 Hilbert 空间。
- 闭子空间正交分解 $\mathcal{H} = M \oplus M^\perp$ 与唯一正交投影 $P_M$ 无需先找正交基即可由完备性直接推出。
- 正交规范基给出 Bessel 不等式与 Parseval 等式；Fourier 级数是它在 $L^2([-\pi,\pi])$ 上的标准范本。
- **Riesz 表示定理**把有界线性泛函识别为内积，由此严格定义伴随算子 $T^*$；**紧自伴算子谱定理**把有限维厄米矩阵的对角化完整推广到无穷维。
- **有效秩不等式** $\operatorname{rank} T \ge (\operatorname{tr} T)^2 / \operatorname{tr}(T^2)$ 仅凭两行 Cauchy–Schwarz 证明，却能把迹与 Hilbert–Schmidt 范数直接转化为维数下界。

---

## 自检问题

**1.** 证明：若 $T \in \mathcal{B}(\mathcal{H})$ 满足 $T^* = T$ 且 $\langle Tx, x\rangle = 0$ 对所有 $x \in \mathcal{H}$ 成立，则 $T = 0$。并思考：去掉"复 Hilbert 空间"条件换成实空间时结论是否还成立？

<details markdown="1"><summary>点击显示答案</summary>

使用**极化恒等式**。对任意 $x, y \in \mathcal{H}$，展开已知为 $0$ 的 $\langle T(x+y), x+y\rangle - \langle T(x-y), x-y\rangle$：

$$0 = 2\langle Tx, y\rangle + 2\langle Ty, x\rangle.$$

再把 $y$ 换成 $iy$（因为 $\mathcal{H}$ 是**复**空间！注意这里甚至还没用到自伴性）：

$$0 = 2\langle Tx, iy\rangle + 2\langle T(iy), x\rangle = -2i\langle Tx, y\rangle + 2i\langle Ty, x\rangle.$$

后式除以 $i$ 得 $-\langle Tx, y\rangle + \langle Ty, x\rangle = 0$，与前式 $\langle Tx, y\rangle + \langle Ty, x\rangle = 0$ 相减得 $2\langle Tx, y\rangle = 0$，即 $\langle Tx, y\rangle = 0$ 对所有 $x, y$ 成立。取 $y = Tx$ 得 $\lVert Tx\rVert^2 = 0 \implies Tx = 0$，故 $T = 0$。

**实空间补充**：若只知 $\langle Tx, x\rangle = 0$ 而**不**知自伴，实空间反例是二维平面 $90^\circ$ 旋转矩阵 $\begin{pmatrix} 0 & -1 \\ 1 & 0\end{pmatrix}$！但如果**同时**假设 $T^* = T$，则实空间里 $\langle Ty, x\rangle = \langle y, Tx\rangle = \langle Tx, y\rangle$，只需第一式就能得到 $4\langle Tx, y\rangle = 0 \implies T = 0$。

</details>

**2.** 在 $L^2([-1, 1])$ 中，求函数 $f(x) = x^2$ 到闭子空间 $M = \operatorname{span}\{1, x\}$ 的正交投影 $P_M f$ 及最小均方误差 $\inf_{a,b\in\mathbb{R}} \int_{-1}^1 (x^2 - a - bx)^2\,\mathrm{d}x$。

<details markdown="1"><summary>点击显示答案</summary>

先将基 $\{1, x\}$ 正交规范化（它们已正交，因 $\int_{-1}^1 x\,\mathrm{d}x = 0$）：

- $\lVert 1\rVert^2 = \int_{-1}^1 1\,\mathrm{d}x = 2 \implies e_1(x) = \frac{1}{\sqrt{2}}$；
- $\lVert x\rVert^2 = \int_{-1}^1 x^2\,\mathrm{d}x = \frac{2}{3} \implies e_2(x) = \sqrt{\frac{3}{2}}\,x$。

计算投影系数：

$$\langle x^2, e_1\rangle = \frac{1}{\sqrt{2}}\int_{-1}^1 x^2\,\mathrm{d}x = \frac{\sqrt{2}}{3}, \qquad \langle x^2, e_2\rangle = \sqrt{\frac{3}{2}}\int_{-1}^1 x^3\,\mathrm{d}x = 0.$$

因此最佳逼近（正交投影）为常函数

$$P_M f(x) = \frac{\sqrt{2}}{3}\cdot\frac{1}{\sqrt{2}} = \frac{1}{3}.$$

（顺便一提：残差 $x^2 - \frac{1}{3}$ 正是 2 阶 Legendre 多项式的常数倍！）

由勾股定理，最小均方误差为

$$\lVert f - P_M f\rVert^2 = \lVert f\rVert^2 - \lVert P_M f\rVert^2 = \int_{-1}^1 x^4\,\mathrm{d}x - \left(\frac{\sqrt{2}}{3}\right)^2 = \frac{2}{5} - \frac{2}{9} = \frac{8}{45}.$$

</details>

**3.** 设 $P$ 和 $Q$ 是 Hilbert 空间上的正交投影（分别投到闭子空间 $M$ 和 $N$）。证明 $P + Q$ 是正交投影的充要条件是 $M \perp N$（等价于 $PQ = QP = 0$）。

<details markdown="1"><summary>点击显示答案</summary>

已知 $P, Q$ 都是自伴幂等算子，故 $P + Q$ 自动自伴。于是 $P + Q$ 是正交投影 $\iff (P+Q)^2 = P + Q$。展开左边：

$$(P + Q)^2 = P^2 + PQ + QP + Q^2 = P + Q + PQ + QP.$$

因此充要条件化简为 $PQ + QP = 0$。

- **充分性**：若 $M \perp N$，则对任意 $x$，$Qx \in N \subseteq M^\perp = \ker P$，故 $PQ = 0$；同理 $QP = 0$，于是 $PQ + QP = 0$。
- **必要性**：若 $PQ + QP = 0$，则对任意 $x \in M$ 有 $Px = x$，代入 $PQx + QPx = 0$ 得 $PQx + Qx = 0$。与 $x$ 作内积：

$$0 = \langle PQx, x\rangle + \langle Qx, x\rangle = \langle Qx, Px\rangle + \lVert Qx\rVert^2 = \langle Qx, x\rangle + \lVert Qx\rVert^2 = 2\lVert Qx\rVert^2.$$

（因 $Q = Q^2 = Q^*$ 给出 $\langle Qx, x\rangle = \lVert Qx\rVert^2$。）故 $Qx = 0$ 对所有 $x\in M$ 成立，即 $M \subseteq \ker Q = N^\perp$，所以 $M \perp N$！

</details>

**4.** 设 $T = \sum_{k=1}^N v_k v_k^*$ 是由 $N$ 个单位向量 $v_1, \dots, v_N \in \mathbb{C}^D$ 构成的半正定矩阵（其中 $v_k v_k^*$ 表示作用 $x \mapsto \langle x, v_k\rangle v_k$）。写出 $\operatorname{tr} T$ 与 $\operatorname{tr}(T^2)$ 关于内积 $\langle v_j, v_k\rangle$ 的表达式，并利用有效秩不等式证明：若 $\lvert\langle v_j, v_k\rangle\rvert \le \mu$（$j \ne k$，称为**相干度**），则这些向量张成的维数满足

$$\dim\operatorname{span}\{v_1, \dots, v_N\} \ge \frac{N}{1 + (N-1)\mu^2}.$$

<details markdown="1"><summary>点击显示答案</summary>

首先验证迹：$\operatorname{tr}(v_k v_k^*) = \lVert v_k\rVert^2 = 1$，故 $\operatorname{tr} T = N$。

其次计算 $T^2 = \sum_{j,k=1}^N (v_j v_j^*)(v_k v_k^*) = \sum_{j,k=1}^N \langle v_k, v_j\rangle\, v_j v_k^*$。因为 $\operatorname{tr}(v_j v_k^*) = \langle v_j, v_k\rangle$，所以

$$\operatorname{tr}(T^2) = \sum_{j,k=1}^N \lvert\langle v_j, v_k\rangle\rvert^2 = N + \sum_{j\ne k} \lvert\langle v_j, v_k\rangle\rvert^2.$$

（这正是 Gram 矩阵 $G_{jk} = \langle v_j, v_k\rangle$ 的 Frobenius 范数平方！）

若对所有 $j\ne k$ 有 $\lvert\langle v_j, v_k\rangle\rvert \le \mu$，则非对角项共 $N(N-1)$ 个，每项不超过 $\mu^2$，故

$$\operatorname{tr}(T^2) \le N + N(N-1)\mu^2 = N\big(1 + (N-1)\mu^2\big).$$

由于 $\operatorname{im} T = \operatorname{span}\{v_1, \dots, v_N\}$（检查 $\langle Tx, x\rangle = \sum \lvert\langle x, v_k\rangle\rvert^2 = 0 \iff x \perp \operatorname{span}\{v_k\}$，故 $\ker T = (\operatorname{span}\{v_k\})^\perp$），由二阶矩有效秩不等式即得

$$\dim\operatorname{span}\{v_1, \dots, v_N\} = \operatorname{rank} T \ge \frac{(\operatorname{tr} T)^2}{\operatorname{tr}(T^2)} \ge \frac{N^2}{N\big(1 + (N-1)\mu^2\big)} = \frac{N}{1 + (N-1)\mu^2}.$$

（这就是组合几何与压缩感知中极著名的 **Welch–Rank 下界**：只要两两几乎正交，比如 $\mu \le 1/\sqrt{N}$，那么 $N$ 个单位向量至少张成 $N/2$ 维！）

</details>

**5.** 在 $L^2([0,1])$ 上验证右移算子 $(Sf)(x) = f(x-1)$（或序列空间 $\ell^2(\mathbb{N})$ 上的右移算子 $S(a_1, a_2, \dots) = (0, a_1, a_2, \dots)$）不是紧算子，并求其伴随算子 $S^*$。

<details markdown="1"><summary>点击显示答案</summary>

在 $\ell^2(\mathbb{N})$ 上计算伴随：对 $a = (a_1, a_2, \dots)$ 与 $b = (b_1, b_2, \dots)$，

$$\langle Sa, b\rangle = 0\cdot\overline{b_1} + \sum_{n=1}^\infty a_n \overline{b_{n+1}} = \langle a,\, (b_2, b_3, \dots)\rangle.$$

因此 $S^*$ 是**左移算子** $S^*(b_1, b_2, b_3, \dots) = (b_2, b_3, \dots)$（可见 $S^*S = I$ 但 $SS^* \ne I$，所以 $S$ 是等距但非酉算子）。

证明 $S$ 不是紧算子：取标准正交规范基 $\{e_n\}_{n=1}^\infty$（是有界列，因为 $\lVert e_n\rVert = 1$）。其像列是 $Se_n = e_{n+1}$。对任意 $m \ne n$，

$$\lVert Se_m - Se_n\rVert = \lVert e_{m+1} - e_{n+1}\rVert = \sqrt{2}.$$

因此 $\{Se_n\}$ 中任何子列都不是 Cauchy 列，不可能收敛！故 $S$ 不是紧算子。

</details>

---

## 参考

- E. M. Stein & R. Shakarchi, *Real Analysis*（Princeton Lectures in Analysis III）, Ch. 4（Hilbert 空间、正交投影、Riesz 表示定理、紧自伴算子谱定理）
- M. Reed & B. Simon, *Methods of Modern Mathematical Physics, Vol. I: Functional Analysis*, Ch. II（Hilbert Spaces）& Ch. VI（Bounded Operators and Compact Operators）
- P. D. Lax, *Functional Analysis*, Ch. 6–8 & Ch. 21（Compact Operators）
