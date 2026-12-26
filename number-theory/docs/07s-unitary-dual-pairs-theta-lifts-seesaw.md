# 酉群对偶对、Poincaré 级数与 Theta 提升跷跷板

> **路线图位置**：数论与自守形式 · 第二部分 · 第 7s 章（第 7 章自守形式补充）
> **前置知识**：[第 7 章 模形式、Hecke 算子与椭圆曲线的模性](./07-modular-forms-and-modularity.md)、[分析与 PDE 第 3 章 积分核与 Hilbert–Schmidt 算子](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)、[抽象代数第 6 章 群表示](../../abstract-algebra/docs/06-group-representations.md)
> **学习目标**：掌握保持 Hermitian 型的矩阵群 $\mathrm{U}(V,h) = \{A\colon A^*JA=J\}$ 与 **Sylvester 惯性定律**，区分紧致 $\mathrm{U}(n)$ 与非紧不定 $\mathrm{U}(p,q)$（附 $\mathrm{U}(1)$ 与 $\mathrm{U}(1,1)$ 的显式计算）；完整推导 $\mathrm{SL}_2(\mathbb{Z})$ 上 **Poincaré 级数与 Petersson 内积的展开法（unfolding）**；理解 **Howe 对偶对** $(\mathrm{U}(p,q),\mathrm{U}(n))$ 与 **Weil 表示**的直觉；把 **Theta 提升**看作 Hilbert–Schmidt 积分核算子；掌握 **Kudla 跷跷板恒等式**并理解它如何把不定酉群上的连续自守提升改写成紧致酉群格点类上的有限求和。

---

## 1. 一句话总结

**Poincaré 级数的展开法展示了“对群求和的核函数在积分下自动坍缩并抽出傅里叶系数”；Theta 提升把这个思想升级到一对彼此对易的酉群 $(\mathrm{U}(p,q), \mathrm{U}(n))$ 上，而 Kudla 跷跷板恒等式仅靠一次 Fubini 换序，就把非紧不定酉群上的连续解析周期翻写成了紧致正定酉群格点类上的有限维矩阵求和。**

---

## 2. 保型矩阵群与 Sylvester 惯性定律

### 2.1 Hermitian 型与酉群 $\mathrm{U}(V, h)$

设 $V \cong \mathbb{C}^m$ 是复向量空间。一个非退化 **Hermitian 型**是一个映射 $h\colon V \times V \to \mathbb{C}$，对第一个变量线性、对第二个变量共轭线性，且满足 $h(w, v) = \overline{h(v, w)}$。选定一组基后，它对应一个可逆 Hermitian 矩阵 $J = J^*$（$J^* = \overline{J}^T$ 为共轭转置）：

$$h(v, w) = w^* J v.$$

（注：部分教材约定 $v^* J w$，二者仅差一个复共轭，本文固定 $w^* J v$ 以便保持第一变量线性。）

保持该 Hermitian 型不变的全体线性变换构成**酉群（unitary group）**：

$$\mathrm{U}(V, h) = \{A \in \mathrm{GL}_m(\mathbb{C}) \colon A^* J A = J\}.$$

**验证群公理与行列式条件**：
- 单位阵 $I$ 满足 $I^* J I = J$；
- 若 $A, B \in \mathrm{U}(V, h)$，则 $(AB)^* J (AB) = B^* (A^* J A) B = B^* J B = J$；
- 由 $A^* J A = J$ 两边左乘 $(A^{-1})^*$、右乘 $A^{-1}$，即得 $(A^{-1})^* J A^{-1} = J$，故对逆元封闭；
- 两边取行列式得 $\overline{\det A}\cdot \det J \cdot \det A = \det J$，因 $\det J \ne 0$，必有 $\lvert\det A\rvert = 1$！

### 2.2 Sylvester 惯性定律

如果换一组基，过渡矩阵为 $P \in \mathrm{GL}_m(\mathbb{C})$，Hermitian 矩阵变成**合同（congruent）**矩阵 $J' = P^* J P$。因为 $J$ 是 Hermitian 矩阵，谱定理保证它在某组标准正交基下可对角化为实对角阵，其对角元为实特征值。进一步通过正实数缩放，可以把所有正特征值变成 $+1$，负特征值变成 $-1$。

**Sylvester 惯性定律**：任意非退化 Hermitian 矩阵 $J$ 都合同于唯一的标准对角阵

$$I_{p,q} = \operatorname{diag}(\underbrace{+1, \dots, +1}_{p},\, \underbrace{-1, \dots, -1}_{q}), \qquad p + q = m.$$

正负个数 $(p, q)$（称为**符号差 signature**）完全不依赖基的选择！

**简明证明思路**：设 $V = V_+ \oplus V_-$ 是某种正交分解，其中 $h$ 在 $V_+$ 上正定（$\dim V_+ = p$），在 $V_-$ 上负定（$\dim V_- = q$）。若另有分解 $V = W_+ \oplus W_-$ 使 $h$ 在 $W_+$ 上正定（$\dim W_+ = p'$）、在 $W_-$ 上负定（$\dim W_- = q'$），则交集 $V_+ \cap W_-$ 里任何非零向量 $v$ 会同时满足 $h(v,v) \gt 0$ 与 $h(v,v) \lt 0$，矛盾！因此 $V_+ \cap W_- = \{0\}$，由维数公式：

$$p + q' = \dim V_+ + \dim W_- = \dim(V_+ + W_-) \le m = p' + q' \implies p \le p'.$$

对称地交换角色得 $p' \le p$，于是 $p = p'$ 且 $q = q'$！

因此，在 $\mathbb{C}$ 上，非退化酉群按符号差 $(p,q)$ 完全分类，记作 $\mathrm{U}(p, q)$。

### 2.3 紧致 $\mathrm{U}(n)$ 与非紧不定 $\mathrm{U}(p,q)$：以 $\mathrm{U}(1)$ 和 $\mathrm{U}(1,1)$ 对比

符号差决定了群的拓扑与分析命运——是否有紧致性，决定了自守谱是纯离散的有限维矩阵空间，还是包含连续谱！

- **正定情形 $\mathrm{U}(n) = \mathrm{U}(n, 0)$**：取 $J = I_n$，条件为 $A^* A = I_n$。每个列向量欧氏范数均为 $1$，故 $\mathrm{U}(n)$ 在 $\mathbb{C}^{n^2}$ 中**闭且有界**，因而是**紧致李群**！所有不可约复表示都是有限维的。特别地，$\mathrm{U}(1) = \{z\in\mathbb{C}\colon \lvert z\rvert = 1\} = S^1$ 是单位圆周。

- **不定情形 $\mathrm{U}(p,q)$（$p,q \ge 1$）**：群是**非紧**的！最简单也最重要的例子是 $\mathrm{U}(1,1)$，它与上半平面的等距群 $\mathrm{SL}_2(\mathbb{R})$ 几乎一模一样。取 $J_1 = \operatorname{diag}(1, -1)$，或换一个更漂亮的合同基（Cayley 变换）：

$$C = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 & i \\ 1 & -i \end{pmatrix}, \qquad J_0 := C^* J_1 C = \begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}.$$

直接检验一个**实**矩阵 $g = \begin{pmatrix}a&b\\c&d\end{pmatrix} \in \mathrm{SL}_2(\mathbb{R})$ 是否保持 $J_0$：

$$g^* J_0 g = g^T \begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix} g = i\begin{pmatrix} 0 & ad - bc \\ -(ad - bc) & 0 \end{pmatrix} = (\det g)\, J_0 = J_0!$$

因为 $\det g = 1$！反过来，任何满足 $A^* J_0 A = J_0$ 的矩阵 $A \in \mathrm{GL}_2(\mathbb{C})$ 都有 $\lvert\det A\rvert = 1$，写 $\det A = e^{2i\theta}$ 并令 $g = e^{-i\theta} A$，则 $\det g = 1$ 且 $g^* J_0 g = J_0$。注意到 $J_0^2 = I$（即 $J_0^{-1} = J_0$），故 $g^* = J_0 g^{-1} J_0$。对 $g = \begin{pmatrix}a & b \\ c & d\end{pmatrix}$ 直接展开右侧：

$$J_0 g^{-1} J_0 = \begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix} \begin{pmatrix} d & -b \\ -c & a \end{pmatrix} \begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix} = \begin{pmatrix} -ic & ia \\ -id & ib \end{pmatrix} \begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix} = \begin{pmatrix} a & c \\ b & d \end{pmatrix}.$$

与 $g^* = \begin{pmatrix}\bar a & \bar c \\ \bar b & \bar d\end{pmatrix}$ 逐元素相等 $\iff a, b, c, d \in \mathbb{R}$！因此 $g \in \mathrm{SL}_2(\mathbb{R})$！

因此我们得到精确同构：

$$\mathrm{U}(1, 1) \cong \big(\mathrm{U}(1) \times \mathrm{SL}_2(\mathbb{R})\big) / \{(\pm 1, \pm I)\}.$$

| 群 | 符号差 | 紧致性 | 几何/分析角色 |
| :--- | :---: | :---: | :--- |
| $\mathrm{U}(1)$ | $(1,0)$ | 紧致（圆周 $S^1$） | 离散傅里叶特征 $e^{in\theta}$ |
| $\mathrm{U}(n)$ | $(n,0)$ | 紧致 | 算术商 $[H]$ 分解为有限个格点属类 |
| $\mathrm{U}(1,1)$ | $(1,1)$ | 非紧 | $\mathrm{SL}_2(\mathbb{R})$ 的中心 $\mathrm{U}(1)$ 扭转，作用在 $\mathbb{H}$ 上 |
| $\mathrm{U}(p,q)$ | $(p,q)$ | 非紧（$pq\ge 1$） | 携带连续自守谱、尖点形式与高维周期积分 |

---

## 3. Poincaré 级数与展开法（Unfolding）

在引入高维 Theta 提升之前，先用古典模形式里最干净的一步计算——**Poincaré 级数的展开法**——体会“核函数对群求和，积分自动坍缩出傅里叶系数”的魔力。

### 3.1 Petersson 内积与 Poincaré 级数

设 $\Gamma = \mathrm{SL}_2(\mathbb{Z})$，基本域为 $\mathcal{F}$，偶整数 $k \ge 4$。在尖点形式空间 $S_k(\Gamma)$ 上（见[第 7 章](./07-modular-forms-and-modularity.md)），定义 **Petersson 内积**：

$$\langle f, g \rangle := \int_{\mathcal{F}} f(\tau)\,\overline{g(\tau)}\, y^k \,\frac{\mathrm{d}x\,\mathrm{d}y}{y^2} \qquad (\tau = x + iy).$$

验证被积函数 $\Gamma$-不变：由 $\mathrm{Im}(\gamma\tau) = y \lvert j(\gamma,\tau)\rvert^{-2}$ 及 $f(\gamma\tau) = j(\gamma,\tau)^k f(\tau)$、$\overline{g(\gamma\tau)} = \overline{j(\gamma,\tau)}^k \overline{g(\tau)}$，所有 $j(\gamma,\tau)$ 因子精确抵消；且双曲测度 $\mathrm{d}\mu(\tau) = \frac{\mathrm{d}x\,\mathrm{d}y}{y^2}$ 是 $\mathrm{SL}_2(\mathbb{R})$-不变的。又因尖点形式在 $y\to\infty$ 处像 $O(e^{-2\pi y})$ 指数衰减，积分绝对收敛。

记抛物稳定子群 $\Gamma_\infty = \left\{\pm\begin{pmatrix}1&n\\0&1\end{pmatrix}\colon n\in\mathbb{Z}\right\}$。对任意正整数 $m \ge 1$，定义第 $m$ 个 **Poincaré 级数**：

$$P_m(\tau) := \sum_{\gamma \in \Gamma_\infty \backslash \Gamma} e^{2\pi i m \gamma\tau}\, j(\gamma, \tau)^{-k}.$$

核对两件事：

**1.** **良定性**：若把代表元 $\gamma$ 换为 $T^n\gamma$，则 $e^{2\pi i m (\gamma\tau + n)} = e^{2\pi i m \gamma\tau}$ 且 $j(T^n\gamma, \tau) = j(\gamma,\tau)$；换为 $-\gamma$，因 $k$ 为偶数，$(-j(\gamma,\tau))^{-k} = j(\gamma,\tau)^{-k}$。故每一项仅依赖右陪集 $\Gamma_\infty\gamma$！

**2.** **收敛性与模性**：陪集 $\Gamma_\infty\backslash\mathrm{SL}_2(\mathbb{Z})$ 一一对应于互素整数对 $(c, d)$（模去整体符号 $\pm 1$）。因 $\lvert e^{2\pi i m \gamma\tau}\rvert = e^{-2\pi m \mathrm{Im}(\gamma\tau)} \le 1$，每一项被 $\lvert c\tau + d\rvert^{-k}$ 控制；当 $k \ge 4 \gt 2$ 时，该级数在 $\mathbb{H}$ 的任何紧集上绝对且一致收敛（实际上 $P_m \in S_k(\mathrm{SL}_2(\mathbb{Z}))$）。对任意 $\delta \in \Gamma$，替换 $\gamma \mapsto \gamma\delta$ 并利用上循环律 $j(\gamma\delta,\tau) = j(\gamma,\delta\tau)j(\delta,\tau)$ 立刻得 $P_m(\delta\tau) = j(\delta,\tau)^k P_m(\tau)$。

### 3.2 完整推导：展开法（Unfolding）

取任意尖点形式 $f(\tau) = \sum_{n=1}^\infty a_n(f) e^{2\pi i n\tau} \in S_k(\Gamma)$。计算它与 $P_m$ 的 Petersson 内积：

$$\langle f, P_m \rangle = \int_{\mathcal{F}} f(\tau)\,\sum_{\gamma\in\Gamma_\infty\backslash\Gamma} e^{-2\pi i m \overline{\gamma\tau}}\,\overline{j(\gamma,\tau)}^{-k}\, y^k\,\mathrm{d}\mu(\tau).$$

（因 $f$ 在尖点处指数衰减且级数足够收敛，可将求和与积分互换。）对每一项利用弱模性 $f(\tau) = j(\gamma,\tau)^{-k} f(\gamma\tau)$ 以及 $y^k \lvert j(\gamma,\tau)\rvert^{-2k} = \mathrm{Im}(\gamma\tau)^k$，得到：

$$f(\tau)\,\overline{j(\gamma,\tau)}^{-k}\,y^k = f(\gamma\tau)\,\mathrm{Im}(\gamma\tau)^k.$$

（再核对一次指数：$(j)^{-k}\cdot (\bar j)^{-k}\cdot y^k = \lvert j\rvert^{-2k} y^k = (y/\lvert j\rvert^2)^k = \mathrm{Im}(\gamma\tau)^k$！完全精确！）

于是积分变成：

$$\langle f, P_m \rangle = \sum_{\gamma\in\Gamma_\infty\backslash\Gamma} \int_{\mathcal{F}} f(\gamma\tau)\, e^{-2\pi i m \overline{\gamma\tau}}\, \mathrm{Im}(\gamma\tau)^k\,\mathrm{d}\mu(\tau).$$

对第 $\gamma$ 个积分作变量代换 $w = \gamma\tau$，利用双曲测度不变性 $\mathrm{d}\mu(\tau) = \mathrm{d}\mu(w)$，每个积分都搬移到了平移后的基本域 $\gamma\mathcal{F}$ 上！关键的几何事实是：这些 $\gamma\mathcal{F}$（当 $\gamma$ 跑遍 $\Gamma_\infty\backslash\Gamma$）两两内部不交地**密铺**了 $\Gamma_\infty\backslash\mathbb{H}$ 的基本域——即垂直半带 $[0,1] \times (0, \infty)$！（注意 $\pm I$ 只相差一个恒等变换，这里每对 $(c,d)/\pm 1$ 恰好对应一个 $\gamma\mathcal{F}$。）

因此，整个无穷和合并成一个极简的竖带二重积分：

$$\langle f, P_m \rangle = \int_0^\infty \int_0^1 f(x + iy)\, e^{-2\pi i m (x - iy)}\, y^{k-2}\,\mathrm{d}x\,\mathrm{d}y.$$

把 $f(x+iy) = \sum_{n=1}^\infty a_n(f) e^{2\pi i n x} e^{-2\pi n y}$ 代入内层 $x$-积分，利用正交性 $\int_0^1 e^{2\pi i (n-m)x}\,\mathrm{d}x = \delta_{n,m}$，无穷级数瞬间坍缩为单一的 $n=m$ 项：

$$\langle f, P_m \rangle = a_m(f) \int_0^\infty e^{-4\pi m y}\, y^{k-2}\,\mathrm{d}y.$$

最后作换元 $t = 4\pi m y$（$\mathrm{d}y = \frac{\mathrm{d}t}{4\pi m}$），立刻认出 Gamma 函数 $\Gamma(k-1) = \int_0^\infty e^{-t} t^{k-2}\,\mathrm{d}t$，从而得到精确公式：

$$\boxed{\;\langle f, P_m \rangle = \frac{\Gamma(k-1)}{(4\pi m)^{k-1}}\, a_m(f).\;}$$

### 3.3 这个公式为什么是 Theta 提升的原型？

**1.** 它证明了 $\{P_m\}_{m\ge 1}$ 张成整个有限维空间 $S_k(\mathrm{SL}_2(\mathbb{Z}))$：若 $f \in S_k$ 与所有 $P_m$ 正交，则所有 $a_m(f) = 0$，故 $f \equiv 0$！

**2.** 它揭示了一条贯穿现代自守形式理论的万能套路：**想提取自守形式 $f$ 的周期或傅里叶系数，就把它与一个“对离散群求和的核函数”做内积，然后用 unfolding 把基本域展开到对称性更简单的空间（如竖带 $[0,1]\times (0,\infty)$），让积分自动完成筛选！**

---

## 4. Howe 对偶对与 Weil 表示直觉

### 4.1 辛空间中的互中心化子与对偶对 $(\mathrm{U}(p,q), \mathrm{U}(n))$

设 $V_1$ 是带符号差 $(p,q)$ 的复 Hermitian 空间（维度 $d_1 = p+q$），$V_2$ 是带正定 Hermitian 型的复向量空间（维度 $n$）。记 $G = \mathrm{U}(V_1) \cong \mathrm{U}(p,q)$，$H = \mathrm{U}(V_2) \cong \mathrm{U}(n)$。

考虑复张量积 $W = V_1 \otimes_{\mathbb{C}} V_2$，它带有一个自然的 Hermitian 型 $h_W = h_1 \otimes \bar h_2$（在纯张量上 $h_W(v_1\otimes v_2,\, v_1'\otimes v_2') = h_1(v_1, v_1')\,\overline{h_2(v_2, v_2')}$）。把 $W$ 视作 $2 d_1 n$ 维实向量空间，取 Hermitian 型的虚部：

$$\omega(w, w') := \mathrm{Im}\big(h_W(w, w')\big).$$

因为 $h_W(w', w) = \overline{h_W(w, w')}$，其虚部满足 $\omega(w', w) = -\omega(w, w')$，且非退化！因此 $(W, \omega)$ 是一个**实辛向量空间**，其等距群是实辛群 $\mathrm{Sp}(W, \omega) \cong \mathrm{Sp}_{2d_1 n}(\mathbb{R})$。

现在让 $g \in G$ 作用在第一因子（$v_1\otimes v_2 \mapsto gv_1 \otimes v_2$），让 $h \in H$ 作用在第二因子（$v_1\otimes v_2 \mapsto v_1 \otimes hv_2$）。显然：
- 两个作用都保持 $h_W$，从而都保持 $\omega$，给出了群嵌入 $G \hookrightarrow \mathrm{Sp}(W)$ 与 $H \hookrightarrow \mathrm{Sp}(W)$；
- 它们作用在不同的张量因子上，因此**逐点互相对易**！

事实上可以证明得更强：$G$ 与 $H$ 在 $\mathrm{Sp}(W)$ 中恰好是彼此的**中心化子（centralizers）**！这种成对嵌入大辛群的互中心化子组 $(G, H)$ 就叫做 **Howe 既约对偶对（reductive dual pair）**。

> **注记**：常见对偶对还有正交-辛对偶对 $(\mathrm{O}(p,q), \mathrm{Sp}_{2n}(\mathbb{R}))$，经典 Shimura 对应（半整权模形式与整权模形式之间的提升）就来自 $(\mathrm{O}(2,1), \mathrm{SL}_2)$！

### 4.2 从 Jacobi $\theta$ 函数看 Weil 表示的直觉

为什么辛群 $\mathrm{Sp}(W)$（准确地说是它的二重覆盖——**亚辛群 $\mathrm{Mp}(W)$**）天然带有能产出模形式的“核函数”？只需看最古老的一维 Jacobi Theta 函数：

$$\theta(\tau) = \sum_{n\in\mathbb{Z}} e^{i\pi n^2 \tau} \qquad (\tau = x + iy \in \mathbb{H}).$$

这相当于在实直线 $\mathbb{R}$ 上取高斯 Schwartz 函数 $\varphi(t) = e^{-\pi t^2}$，再做两件事：
1. **乘法操作（$x$ 平移）**：乘上二次型相位 $e^{i\pi x t^2}$；
2. **缩放操作（$y$ 伸缩）**：$t \mapsto y^{1/2} t$（并乘上归一化因子 $y^{1/4}$）。

然后对格点 $t = n \in \mathbb{Z}$ 求和，得到 $\sum_{n\in\mathbb{Z}} y^{1/4} e^{i\pi (x+iy)n^2} = y^{1/4}\theta(\tau)$！而在 $S = \begin{pmatrix}0&-1\\1&0\end{pmatrix}$ 作用下，Poisson 求和公式（利用高斯函数的 Fourier 变换仍是高斯函数：$\widehat{e^{-\pi t^2}}(\xi) = e^{-\pi\xi^2}$）立即把 $\theta(-1/\tau)$ 拉回成 $(-i\tau)^{1/2}\theta(\tau)$！

**Weil 表示（振子表示，oscillator representation）$\omega$** 正是这一奇迹的群论化：对于任何实辛空间 $W = X \oplus Y$（拉格朗日极化），在 Schwartz 函数空间 $\mathcal{S}(X)$ 上，亚辛群 $\mathrm{Mp}(W)$ 的生成元通过三类极其简单的算子作用：
- **对角缩放**（对应 $\mathrm{GL}(X)$）：$[\omega(a)\varphi](x) = \lvert\det a\rvert^{1/2} \varphi(a^T x)$；
- **二次相位乘法**（对应上三角幂幺矩阵）：$[\omega(b)\varphi](x) = e^{i\pi \langle bx, x\rangle}\varphi(x)$；
- **Fourier 变换**（对应辛翻转 $S$）：$[\omega(S)\varphi](x) = \gamma\,\widehat{\varphi}(x)$（其中 $\gamma$ 为 Weil 指标，单位圆上的 8 次单位根）。

当 $G \times H = \mathrm{U}(p,q) \times \mathrm{U}(n)$ 通过对偶对嵌进 $\mathrm{Sp}(W)$ 后，借助适当的分裂特征（Kudla 构造），Weil 表示 $\omega$ 可以拉回为 $G \times H$ 在 Schwartz 空间 $\mathcal{S}(X)$ 上的群作用（此时甚至连二重覆盖都分裂了，直接是线性群作用）！

---

## 5. Theta 提升：作为 Hilbert–Schmidt 积分核算子

### 5.1 Theta 核与阿德勒商空间

在数域框架下（见[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)与[第 8 章](./08-cuspidal-automorphic-representations.md)），设 $F$ 是全实数域（最简为 $F=\mathbb{Q}$），$E/F$ 是虚二次扩张（如 $E = \mathbb{Q}(\sqrt{-d})$），$V_1, V_2$ 是带 $E/F$-Hermitian 型的向量空间，对应酉群 $G = \mathrm{U}(V_1)$（如在实位处为 $\mathrm{U}(p,q)$）与 $H = \mathrm{U}(V_2)$（如在实位处为紧致 $\mathrm{U}(n)$）。

给定极化后的 Schwartz–Bruhat 函数 $\varphi \in \mathcal{S}(X(\mathbb{A}_F))$（在实位处通常是高斯型乘以多项式，在有限素点处是某个格 $L$ 的特征函数），通过 Poisson 求和确保的群不变性，定义 **Theta 核函数**：

$$\Theta_\varphi(g, h) := \sum_{x \in X(F)} \big(\omega(g, h)\varphi\big)(x) \qquad \big(g \in G(\mathbb{A}_F),\ h \in H(\mathbb{A}_F)\big).$$

它同时关于左侧的 $G(F)$ 和右侧的 $H(F)$ **严格不变**，因此是定义在乘积商空间 $[G] \times [H]$（其中 $[G] := G(F)\backslash G(\mathbb{A}_F)$，$[H] := H(F)\backslash H(\mathbb{A}_F)$）上的连续函数！

### 5.2 作为 Hilbert–Schmidt 积分核算子

给定 $H$ 上的一个自守形式 $f \in L^2([H])$，它的 **Theta 提升（theta lift）**就是以 $\Theta_\varphi(g, h)$ 为积分核的线性算子：

$$\theta_\varphi(f)(g) := \int_{[H]} \Theta_\varphi(g, h)\, f(h)\,\mathrm{d}h.$$

对照[分析与 PDE 第 3 章 积分核与 Hilbert–Schmidt 算子](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)，这个视角的威力立竿见影：

**1.** **伴随核法则**：对于任意积分算子 $(T_K f)(g) = \int_{[H]} K(g, h) f(h)\,\mathrm{d}h$，其 Hilbert 空间伴随算子 $T_K^*\colon L^2([G]) \to L^2([H])$ 的积分核恰好是共轭转置核 $K^*(h, g) = \overline{K(g, h)}$！

**2.** **紧致商上的 Hilbert–Schmidt 性**：当 $H(\mathbb{R}) = \mathrm{U}(n)$ 紧致时，商空间 $[H]$ 也是紧致的（有限总体积）；因此任何连续核在 $[G]_{\mathrm{cpt}} \times [H]$ 上都自动满足平方可积条件 $\iint \lvert \Theta_\varphi(g,h)\rvert^2\,\mathrm{d}g\,\mathrm{d}h \lt \infty$，从而是典型的 **Hilbert–Schmidt 算子**（紧算子，谱良好）！

**3.** **与格点类有限求和的对接**：如果 $H$ 在所有无穷位都是紧致正定酉群 $\mathrm{U}(n)$，取 $K_H \subset H(\mathbb{A}_f)$ 是固定某个 Hermitian 格 $L \subset V_2$ 的开紧子群。双陪集分解定理告诉我们，$H(F)\backslash H(\mathbb{A}_f) / K_H$ 是一个**有限集** $\{h_1, \dots, h_r\}$，精确对应于格 $L$ 的**属（genus）中的有限个等距类** $L_1, \dots, L_r$！于是对任何右 $K_H$-不变的（与无穷位平凡的）函数 $f$，原本看似抽象的阿德勒积分瞬间变成了一个**有限求和**：

$$\theta_\varphi(f)(g) = \sum_{j=1}^{r} \frac{f(h_j)}{\lvert \mathrm{Aut}(L_j)\rvert}\, \Theta_\varphi(g, h_j)!$$

这里权重 $1/\lvert\mathrm{Aut}(L_j)\rvert$ 就是格 $L_j$ 的有限等距自同构群的阶的倒数（体积因子）——连续分析被彻底离散化了！

---

## 6. Kudla 跷跷板恒等式（Seesaw Identity）

现在来到本章的高潮。假设我们有两组互相嵌套的 Howe 对偶对，嵌在**同一个**大辛空间 $(W, \omega)$ 内：

- 群 $G_1$ 与 $H_1$ 构成对偶对 $(G_1, H_1)$；
- 群 $G_2$ 与 $H_2$ 构成对偶对 $(G_2, H_2)$；
- 且满足包含关系：

$$G_2 \subset G_1, \qquad H_1 \subset H_2.$$

这种交叉结构画成“跷跷板（seesaw）”图景：

```text
      G_1            H_2
       |  \        /  |
       |    \    /    |
  (包含)       X    (包含)
       |    /    \    |
       |  /        \  |
      G_2            H_1
```

（两条对角线分别代表对偶对 $(G_1, H_1)$ 与 $(G_2, H_2)$；左竖线 $G_2 \subset G_1$，右竖线 $H_1 \subset H_2$。）

**典型实例化**：把 $V_2 = V_2' \oplus V_2''$ 正交拆成两个子空间，于是有包含 $H_1 := \mathrm{U}(V_2') \times \mathrm{U}(V_2'') \subset \mathrm{U}(V_2) =: H_2$！同时在大空间 $W = V_1 \otimes V_2 = (V_1 \otimes V_2') \oplus (V_1 \otimes V_2'')$ 上，把 $G_2 := \mathrm{U}(V_1)$ 对角嵌入到 $G_1 := \mathrm{U}(V_1) \times \mathrm{U}(V_1)$ 中！这就满足 $G_2 \subset G_1$ 且 $H_1 \subset H_2$！

### 6.1 Fubini 换序推导核心恒等式

由于 $(G_1, H_1)$ 与 $(G_2, H_2)$ 共享**同一个**大辛空间 $W$ 和**同一个** Weil 表示 $\omega$，因此对任意 $g \in G_2 \subset G_1$ 和 $h \in H_1 \subset H_2$，它们在 Theta 核上的取值**完全相等**：

$$\Theta_\varphi^{(G_1, H_1)}(g, h) = \Theta_\varphi^{(G_2, H_2)}(g, h) =: \Theta_\varphi(g, h).$$

现在任取 $f_1 \in \mathcal{A}([H_1])$（$H_1$ 上的自守形式）和 $f_2 \in \mathcal{A}([G_2])$（$G_2$ 上的自守形式，通常为尖点形式，保证绝对收敛）。计算 $f_1$ 经 $(G_1, H_1)$ 提升到 $G_1$ 上、再限制到子群 $G_2$ 后，与 $f_2$ 的 Petersson 内积：

$$\begin{aligned}
\big\langle \theta_\varphi(f_1)\big\rvert_{G_2},\; f_2 \big\rangle_{G_2}
&= \int_{[G_2]} \left(\int_{[H_1]} \Theta_\varphi(g, h)\, f_1(h)\,\mathrm{d}h\right) \overline{f_2(g)}\,\mathrm{d}g \\
&= \int_{[H_1]} f_1(h) \left(\int_{[G_2]} \Theta_\varphi(g, h)\,\overline{f_2(g)}\,\mathrm{d}g\right)\,\mathrm{d}h \\
&= \int_{[H_1]} f_1(h)\,\overline{\left(\int_{[G_2]} \overline{\Theta_\varphi(g, h)}\, f_2(g)\,\mathrm{d}g\right)}\,\mathrm{d}h \\
&= \big\langle f_1,\; \theta_{\overline{\varphi}}(f_2)\big\rvert_{H_1} \big\rangle_{H_1}.
\end{aligned}$$

（说明：注意伴随核 $\overline{\Theta_\varphi(g, h)}$ 对应于把 Weil 表示的输入函数与对偶作用匹配，写作 $\theta_\varphi^*$；很多文献直接记作 $\langle \theta(f_1), f_2\rangle_{G_2} = \langle f_1, \theta(f_2)\rangle_{H_2}$ 或明确标注限制 $\rvert_{H_1}$。）

核心等式就是著名的 **Kudla 跷跷板恒等式（seesaw identity）**：

$$\boxed{\;\big\langle \theta_\varphi(f_1)\big\rvert_{G_2},\; f_2 \big\rangle_{G_2} = \big\langle f_1,\; \theta^*_\varphi(f_2)\big\rvert_{H_1} \big\rangle_{H_1}.\;} $$

（若写 $f_2$ 在 $H_2$ 上的提升，更精确地说：左边是 $H_1$ 上的形式提升到 $G_1$ 并限制到 $G_2$，与 $G_2$ 上的 $f_2$ 配对；右边是 $G_2$ 上的 $f_2$ 提升到 $H_2$ 并限制到 $H_1$，与 $H_1$ 上的 $f_1$ 配对！）

### 6.2 为什么跷跷板是现代解析数论的杀手锏？

把上面那一行等式的左右两边并排看，就能体会它为什么令人拍案叫绝：

- **左边** $\langle \theta_\varphi(f_1)\rvert_{G_2},\, f_2\rangle_{G_2}$：可能是一个**非紧不定酉群**（比如 $\mathrm{U}(1,1)$ 或 $\mathrm{U}(p,q)$）上的**高维自守周期积分**、尖点形式与 Theta 级数乘积的 Petersson 内积、甚至是某个 $L$-函数的中心特殊值（通过 Rallis 内积公式 / Ichino–Ikeda / Siegel–Weil 公式翻译）！
- **右边** $\langle f_1,\, \theta^*_\varphi(f_2)\rvert_{H_1}\rangle_{H_1}$：当 $H_1, H_2$ 选成**紧致正定酉群**（比如 $\mathrm{U}(n)$）时，右边的整个内积坍缩成**有限个 Hermitian 格等距类 $L_1, \dots, L_r$ 上的加权有限求和**！

$$(\text{非紧群上的连续解析周期 / 傅里叶系数}) \;=\; \sum_{j=1}^r \frac{1}{\lvert\mathrm{Aut}(L_j)\rvert}\, (\text{紧致正定格上的有限维矩阵/向量求和})!$$

**直接对接前沿**：在 [Alpöge (2026) 黎曼猜想与 GRH 证明路线拆解](../../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md) 中，第 3 站恰恰就是利用这一套“酉群对偶对 + Theta 提升 + 跷跷板恒等式”机制，把与惰性素数、二次扭转 $L$-函数和自守周期相关的解析量，精准地翻译成了第 4 站 Hermitian 格上的有限维矩阵、秩与行列式账本（定理 A、B、C）！

---

## 7. 小结

| 概念 | 核心公式 / 关系 | 紧致性/结构特征 | 在数论中的作用 |
| :--- | :--- | :--- | :--- |
| 酉群 $\mathrm{U}(p,q)$ | $\{A \colon A^* I_{p,q} A = I_{p,q}\}$ | $q=0$ 紧致；$p,q\ge 1$ 非紧 | 按 Sylvester 惯性定律分类 |
| Poincaré 级数 | $\langle f, P_m\rangle = \frac{\Gamma(k-1)}{(4\pi m)^{k-1}} a_m(f)$ | Unfolding 展开成竖带积分 | 抽取傅里叶系数的原型 |
| Howe 对偶对 | $(G,H)=(\mathrm{U}(p,q),\mathrm{U}(n))\subset \mathrm{Sp}(W)$ | 互为中心化子 | 共享 Weil 表示 $\omega$ |
| Theta 提升 | $\theta_\varphi(f)(g) = \int_{[H]} \Theta_\varphi(g,h)f(h)\,\mathrm{d}h$ | Hilbert–Schmidt 积分核 | 在两群之间搬运自守形式 |
| Kudla 跷跷板 | $\langle \theta(f_1), f_2\rangle_{G_2} = \langle f_1, \theta^*(f_2)\rangle_{H_1}$ | 一次 Fubini 换序 | 连续周期 $\leftrightarrow$ 紧致格有限求和 |

---

## 自检问题

**1.** 设 $J = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$ 是实对称矩阵（也是 Hermitian 矩阵）。求它的 Sylvester 符号差 $(p, q)$，并显式找出一个可逆矩阵 $P \in \mathrm{GL}_2(\mathbb{R})$ 使得 $P^T J P = \operatorname{diag}(1, -1)$；最后验证矩阵 $A = \begin{pmatrix}\cosh t & \sinh t \\ \sinh t & \cosh t\end{pmatrix}$ 属于 $\mathrm{U}(1,1)$，说明为何该群非紧。

<details markdown="1"><summary>点击显示答案</summary>

求 $J$ 的特征多项式：$\det(\lambda I - J) = (\lambda - 1)^2 - 4 = (\lambda - 3)(\lambda + 1)$，故特征值为 $\lambda_1 = 3 \gt 0$、$\lambda_2 = -1 \lt 0$。因此 Sylvester 符号差为 **$(p, q) = (1, 1)$**。

正交单位特征向量为 $u_1 = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\1\end{pmatrix}$（特征值 $3$）与 $u_2 = \frac{1}{\sqrt{2}}\begin{pmatrix}1\\-1\end{pmatrix}$（特征值 $-1$）。为把 $3$ 缩放到 $1$，令 $P = \begin{pmatrix}\frac{1}{\sqrt{6}} & \frac{1}{\sqrt{2}} \\ \frac{1}{\sqrt{6}} & -\frac{1}{\sqrt{2}}\end{pmatrix}$。检验：

$$J P = \begin{pmatrix} \frac{3}{\sqrt{6}} & -\frac{1}{\sqrt{2}} \\ \frac{3}{\sqrt{6}} & \frac{1}{\sqrt{2}} \end{pmatrix} \implies P^T J P = \begin{pmatrix} \frac{3}{6}+\frac{3}{6} & -\frac{1}{\sqrt{12}}+\frac{1}{\sqrt{12}} \\ \frac{1}{\sqrt{12}}-\frac{1}{\sqrt{12}} & -\frac{1}{2}-\frac{1}{2} \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}.$$

检验 $A = \begin{pmatrix}\cosh t & \sinh t \\ \sinh t & \cosh t\end{pmatrix}$ 对标准矩阵 $I_{1,1} = \operatorname{diag}(1, -1)$：

$$A^* I_{1,1} A = \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix} \begin{pmatrix} \cosh t & \sinh t \\ -\sinh t & -\cosh t \end{pmatrix} = \begin{pmatrix} \cosh^2 t - \sinh^2 t & 0 \\ 0 & \sinh^2 t - \cosh^2 t \end{pmatrix} = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}.$$

当实参数 $t \to +\infty$ 时，$\cosh t \to +\infty$，矩阵元素无界！因此 $\mathrm{U}(1,1)$ 不是有界集，必然**非紧**。$\square$

</details>

**2.** 在 $\mathrm{SL}_2(\mathbb{Z})$ 上设 $k = 12$，已知 $\dim S_{12}(\mathrm{SL}_2(\mathbb{Z})) = 1$ 且由 Ramanujan 尖点形式 $\Delta = \sum_{n=1}^\infty \tau(n) q^n$ 生成。利用展开法公式精确算出第 $m$ 个 Poincaré 级数 $P_m$ 与 $\Delta$ 的比例系数 $c_m$（满足 $P_m = c_m \Delta$），并写出 $c_2 / c_1$ 的精确数值。

<details markdown="1"><summary>点击显示答案</summary>

因 $\dim S_{12}(\mathrm{SL}_2(\mathbb{Z})) = 1$ 且 $P_m \in S_{12}(\mathrm{SL}_2(\mathbb{Z}))$，必存在唯一复数 $c_m$ 使得 $P_m = c_m \Delta$。两边与 $\Delta$ 取 Petersson 内积：

$$\langle \Delta, P_m \rangle = \langle \Delta, c_m \Delta \rangle = \overline{c_m}\,\langle \Delta, \Delta \rangle.$$

另一方面，由展开法精确公式（代入 $k = 12$，$a_m(\Delta) = \tau(m)$）：

$$\langle \Delta, P_m \rangle = \frac{\Gamma(11)}{(4\pi m)^{11}}\,\tau(m) = \frac{10!}{(4\pi m)^{11}}\,\tau(m).$$

因为 $\tau(m) \in \mathbb{R}$ 且 $\langle \Delta, \Delta \rangle \gt 0$，所以 $c_m$ 是实数：

$$c_m = \frac{10!}{(4\pi m)^{11}\,\langle \Delta, \Delta \rangle}\,\tau(m).$$

（有趣的是：由于对 $\mathrm{SL}_2(\mathbb{Z})$ 有 $\tau(m) \ne 0$（Lehmer 猜想至今未决，但前无数项皆非零），$c_m$ 与 $\tau(m)$ 成正比！）

取 $m = 1$ 与 $m = 2$ 之比，所有常数 $\frac{10!}{(4\pi)^{11}\langle\Delta,\Delta\rangle}$ 精确消去。由[第 7 章](./07-modular-forms-and-modularity.md)知 $\tau(1) = 1$、$\tau(2) = -24$，得

$$\frac{c_2}{c_1} = \frac{\tau(2)}{2^{11}\,\tau(1)} = \frac{-24}{2048} = -\frac{3}{256}.$$

顺便注意到：如果将来某个 $m$ 有 $\tau(m) = 0$，就等价于第 $m$ 个 Poincaré 级数 $P_m$ 恒等于 $0$！$\square$

</details>

**3.** 验证在 $\mathrm{U}(1,1)$ 的展开法类比中，若在 $\mathrm{SL}_2(\mathbb{Z})$ 上把 $P_m(\tau)$ 里的指数换成 $m = 0$（即 $E_k(\tau) = \sum_{\gamma\in\Gamma_\infty\backslash\Gamma} j(\gamma,\tau)^{-k}$，偶 $k\ge 4$），与尖点形式 $f \in S_k(\mathrm{SL}_2(\mathbb{Z}))$ 做 Petersson 内积展开，结果是什么？请说明它揭示了什么正交性质。

<details markdown="1"><summary>点击显示答案</summary>

把 $m = 0$ 逐字代入展开法的每一步（因 $f$ 在尖点处指数衰减，而 $E_k$ 仅多项式增长，故积分绝对收敛，允许展开与交换求和积分）：

$$\langle f, E_k \rangle = \int_0^\infty \int_0^1 f(x + iy)\cdot 1 \cdot y^{k-2}\,\mathrm{d}x\,\mathrm{d}y.$$

把傅里叶展开 $f(x + iy) = \sum_{n=0}^\infty a_n(f) e^{2\pi i n x} e^{-2\pi n y}$ 代入内层 $x$-积分，只有 $n = 0$ 项幸存：

$$\langle f, E_k \rangle = a_0(f) \int_0^\infty y^{k-2}\,\mathrm{d}y.$$

因为 $f$ 是**尖点形式**，常数项 $a_0(f) = 0$！（更严谨地说，对每个有限截断 $y \in (0, T]$ 都有 $\int_0^1 f(x+iy)\,\mathrm{d}x = a_0(f) = 0$，故在发散的 $y$-积分出现之前，内层积分已经恒等于 $0$！）因此：

$$\langle f, E_k \rangle = 0 \qquad (\forall\, f \in S_k(\mathrm{SL}_2(\mathbb{Z}))).$$

这精确证明了：**尖点形式空间 $S_k$ 与 Eisenstein 级数空间 $\mathcal{E}_k = \mathbb{C} E_k$ 关于 Petersson 内积严格正交！**（一般同余子群 $\Gamma_0(N)$ 上也有同样的正交分解 $M_k = S_k \oplus \mathcal{E}_k$。）$\square$

</details>

**4.** 设 $V_1 = \mathbb{C}^d$ 带非退化 Hermitian 型 $h_1$，$V_2 = \mathbb{C}^n$ 带正定 Hermitian 型 $h_2$，在 $W = V_1 \otimes_{\mathbb{C}} V_2$ 上定义 $\omega(w, w') = \mathrm{Im}(h_1 \otimes \bar h_2)(w, w')$。验证 $\omega$ 是反对称、非退化的实双线性型，并验证 $G = \mathrm{U}(V_1)$ 与 $H = \mathrm{U}(V_2)$ 的作用既保持 $\omega$ 又互相对易。

<details markdown="1"><summary>点击显示答案</summary>

先检验 $h_W := h_1 \otimes \bar h_2$ 是 Hermitian 型：对纯张量 $u = v_1\otimes v_2$ 和 $u' = v_1'\otimes v_2'$，

$$\overline{h_W(u, u')} = \overline{h_1(v_1, v_1')}\, h_2(v_2, v_2') = h_1(v_1', v_1)\,\overline{h_2(v_2', v_2)} = h_W(u', u).$$

双线性（实）由 $h_W$ 对第一变量 $\mathbb{C}$-线性、对第二变量共轭 $\mathbb{C}$-线性直接保证。注意 $\mathbb{R}$-双线性型 $\omega = \mathrm{Im}\,h_W$：

**1. 反对称性**：因 $h_W(w', w) = \overline{h_W(w, w')}$，取虚部得 $\omega(w', w) = -\omega(w, w')$（特别地 $\omega(w,w)=0$）。

**2. 非退化性**：设 $w \in W$ 满足对所有 $w' \in W$ 都有 $\omega(w, w') = 0$。取 $w'$ 替换为 $iw'$，因 $h_W$ 对第二变量共轭线性，有 $h_W(w, iw') = -i h_W(w, w')$，故

$$0 = \omega(w, iw') = \mathrm{Im}(-i h_W(w, w')) = -\mathrm{Re}(h_W(w, w')).$$

实部与虚部同时为零 $\implies h_W(w, w') = 0$（对所有 $w'$）$\implies w = 0$（因为 $h_1, h_2$ 皆非退化，其张量积矩阵 $J_1 \otimes \overline{J_2}$ 的行列式为 $(\det J_1)^n (\overline{\det J_2})^d \ne 0$）。故 $\omega$ 是真正的辛形式！

**3. 群作用保持 $\omega$ 且互相对易**：对 $g\in\mathrm{U}(V_1)$、$h\in\mathrm{U}(V_2)$，在纯张量上

$$h_W(gv_1\otimes v_2,\, gv_1'\otimes v_2') = h_1(gv_1, gv_1')\,\overline{h_2(v_2, v_2')} = h_1(v_1, v_1')\,\overline{h_2(v_2, v_2')} = h_W(v_1\otimes v_2,\, v_1'\otimes v_2'),$$

$$h_W(v_1\otimes hv_2,\, v_1'\otimes hv_2') = h_1(v_1, v_1')\,\overline{h_2(hv_2, hv_2')} = h_W(v_1\otimes v_2,\, v_1'\otimes v_2').$$

取虚部即知 $g, h \in \mathrm{Sp}(W, \omega)$。对易性：$(g\cdot h)(v_1\otimes v_2) = g(v_1\otimes hv_2) = gv_1\otimes hv_2 = h(gv_1\otimes v_2) = (h\cdot g)(v_1\otimes v_2)$。$\square$

</details>

**5.** 用一个**有限维矩阵模型**模拟 Kudla 跷跷板恒等式！设有限群 $G_2$ 的空间为 $\mathbb{C}^2$（带标准内积），有限群 $H_1$ 的空间为 $\mathbb{C}^3$（带权重 $\mu = (w_1, w_2, w_3)$ 的加权内积 $\langle u, v\rangle_{H_1} = \sum_{j=1}^3 w_j u_j \bar v_j$，$w_j \gt 0$）。给定 Theta 核矩阵 $\Theta \in M_{2\times 3}(\mathbb{C})$，写下对应的正向提升 $\theta(f_1) \in \mathbb{C}^2$、伴随提升 $\theta^*(f_2) \in \mathbb{C}^3$，并验证跷跷板恒等式 $\langle \theta(f_1), f_2\rangle_{G_2} = \langle f_1, \theta^*(f_2)\rangle_{H_1}$。

<details markdown="1"><summary>点击显示答案</summary>

把连续积分 $\int_{[H_1]} (\cdots)\,\mathrm{d}h$ 离散化为带权求和 $\sum_{j=1}^3 w_j (\cdots)$（这里 $w_j$ 恰好模拟紧致酉群格点类的体积权 $1/\lvert\mathrm{Aut}(L_j)\rvert$！），而把 $\int_{[G_2]} (\cdots)\,\mathrm{d}g$ 离散化为 $\sum_{i=1}^2 (\cdots)$。

于是正向 Theta 提升为：

$$\big(\theta(f_1)\big)_i := \sum_{j=1}^3 w_j\,\Theta_{ij}\,(f_1)_j \qquad (i = 1, 2).$$

反向（伴随）Theta 提升为：

$$\big(\theta^*(f_2)\big)_j := \sum_{i=1}^2 \overline{\Theta_{ij}}\,(f_2)_i \qquad (j = 1, 2, 3).$$

直接用有限和交换次序（有限维 Fubini！）验证跷跷板恒等式：

$$\begin{aligned}
\langle \theta(f_1),\, f_2\rangle_{G_2}
&= \sum_{i=1}^2 \left(\sum_{j=1}^3 w_j\,\Theta_{ij}\,(f_1)_j\right) \overline{(f_2)_i} \\
&= \sum_{j=1}^3 w_j\,(f_1)_j \left(\sum_{i=1}^2 \Theta_{ij}\,\overline{(f_2)_i}\right) \\
&= \sum_{j=1}^3 w_j\,(f_1)_j\,\overline{\left(\sum_{i=1}^2 \overline{\Theta_{ij}}\,(f_2)_i\right)} \\
&= \sum_{j=1}^3 w_j\,(f_1)_j\,\overline{\big(\theta^*(f_2)\big)_j} = \langle f_1,\, \theta^*(f_2)\rangle_{H_1}.
\end{aligned}$$

这清楚地表明：权重 $w_j$ 留在 $H_1$ 的内积里（不出现在 $\theta^*(f_2)$ 定义中），正与连续跷跷板中 $\mathrm{d}h$ 与 $\mathrm{d}g$ 的位置完全一一对应！$\square$

</details>

## 参考

- H. Iwaniec, *Topics in Classical Automorphic Forms*, AMS GSM 17 (1997), Ch. 3（Petersson 内积、Poincaré 级数与展开法）.
- S. Kudla, *Seesaw dual reductive pairs*, in *Automorphic Forms of Several Variables*, Taniguchi Symposium, Birkhäuser (1984), pp. 244–268（跷跷板恒等式的原始经典文献）.
- R. Howe, *$\theta$-series and invariant theory*, Proc. Symp. Pure Math. 33 (1979), Part 1, pp. 275–285（Howe 对偶对）.
- W. T. Gan, *Theta correspondence: recent progress and applications*（综述：酉群对偶对、Weil 表示、阿德勒 Theta 提升与内积公式）.
- A. Ichino, *Pullbacks of Saito–Kurokawa lifts*, Invent. Math. 162 (2005)（跷跷板恒等式在周期积分计算中的经典应用）.
- 本仓库相关章节：[第 7 章 模形式、Hecke 算子与椭圆曲线的模性](./07-modular-forms-and-modularity.md)、[第 8 章 尖点自守表示与自守 $L$-函数](./08-cuspidal-automorphic-representations.md)、[分析与 PDE 第 3 章 积分核与 Hilbert–Schmidt 算子](../../analysis-pde/docs/03-integral-kernels-hilbert-schmidt.md)。
