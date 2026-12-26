# 群表示论基础：特征标与对偶表示

> 路线图位置：抽象代数 · 第二部分（伽罗瓦理论与表示）· 第 6 章
> 前置知识：[群、商群与群作用](./01-groups-quotients-actions.md)、线性代数（特征值、迹、内积空间、张量积直觉）。
> 学习目标：理解如何把抽象群"矩阵化"并拆解为不可约"原子"；掌握 Maschke 定理、Schur 引理、特征标正交关系以及对偶/对称幂/外幂表示；算通 $\mathbb{Z}/n\mathbb{Z}$ 与 $S_3$ 的特征标表，并完成到拓扑群无穷维幺正表示的过渡。

---

## 1. 一句话总结

**群表示论就是把抽象群 $G$ 的对称性"翻译"成线性代数里的矩阵（$\rho\colon G \to \mathrm{GL}(V)$）：有限群上的任何复线性表示都能唯一拆成不可约表示的直和，而特征标 $\chi(g) = \operatorname{Tr}\rho(g)$ 像指纹一样完全决定了这个分解。**

---

## 2. 线性表示、子表示与不可约性

直接研究抽象群（如 $G_{\mathbb{Q}}$ 或 $S_n$）往往很困难，但人类对线性代数了如指掌。**表示论的核心策略**是让群以线性变换的形式作用在一个向量空间 $V$ 上。

设 $G$ 是群，$V$ 是复数域 $\mathbb{C}$ 上的有限维向量空间（本章第 2–6 节默认 $G$ 为有限群、基域为 $\mathbb{C}$）。一个**线性表示**是一个群同态

$$\rho\colon G \longrightarrow \mathrm{GL}(V), \qquad \text{即 } \rho(gh) = \rho(g)\rho(h),\;\; \rho(e) = \mathrm{id}_V.$$

通常把 $V$ 连同作用 $\rho$ 简记为 $(\rho, V)$，有时干脆写 $g \cdot v = \rho(g)v$。$\dim_{\mathbb{C}} V$ 称为表示的**维数（次数）**。

- **不变子空间与子表示**：若子空间 $W \subseteq V$ 满足 $\rho(g)W \subseteq W$（对所有 $g \in G$），则 $W$ 称为 **$G$-不变子空间**，限制 $\rho\rvert_W\colon G \to \mathrm{GL}(W)$ 构成一个**子表示**。
- **不可约表示（irrep）**：若 $V \neq 0$ 且只有两个 $G$-不变子空间 $\{0\}$ 和 $V$，则称 $(\rho, V)$ **不可约**。不可约表示就是表示论里的"素数"或"基本粒子"。
- **群同态（缠绕算子，intertwiner）**：两个表示 $(\rho_V, V)$ 和 $(\rho_W, W)$ 之间的线性映射 $\varphi\colon V \to W$ 若满足 $\varphi(\rho_V(g)v) = \rho_W(g)\varphi(v)$（$\forall g \in G, v \in V$），称其为 **$G$-等变映射**。全体记为 $\operatorname{Hom}_G(V, W)$。若 $\varphi$ 可逆，则称两个表示**等价（同构）**，记 $V \cong W$。

**直观算例（置换表示）**：让 $S_3$ 置换 $\mathbb{C}^3$ 的三个标准基向量 $e_1, e_2, e_3$。这个 3 维表示不是不可约的，因为：

- 一维子空间 $W_1 = \operatorname{span}\{e_1 + e_2 + e_3\}$ 在所有置换下不变（**平凡表示**）；
- 二维子空间 $W_2 = \{(x_1, x_2, x_3) \in \mathbb{C}^3 \colon x_1 + x_2 + x_3 = 0\}$ 也在所有置换下不变（**标准表示**）。

于是 $\mathbb{C}^3 = W_1 \oplus W_2$。下面这条定理告诉我们，这种"找到不变子空间就一定能找到不变补空间"的好事，对有限群的复表示**永远成立**。

---

## 3. Maschke 定理与 Schur 引理

### Maschke 定理（完全可约性）

**定理（Maschke）**：设 $G$ 是有限群，$(\rho, V)$ 是 $G$ 的有限维复表示。若 $W \subseteq V$ 是 $G$-不变子空间，则存在 $G$-不变子空间 $W' \subseteq V$ 使 $V = W \oplus W'$。

**证明（平均化技巧——整个表示论最有用的魔法）**：
先用线性代数任意挑一个满足 $V = W \oplus U$ 的普通补空间 $U$（它未必 $G$-不变），设 $\pi_0\colon V \to W$ 是沿 $U$ 的投影（即 $\pi_0(V) \subseteq W$ 且 $\pi_0\rvert_W = \mathrm{id}_W$）。我们对群 $G$ 取平均，构造新算子：

$$\pi = \frac{1}{\lvert G \rvert} \sum_{g \in G} \rho(g)\,\pi_0\,\rho(g)^{-1}.$$

验证三条性质：

1. **像落在 $W$ 内**：对任意 $v \in V$，$\pi_0(\rho(g)^{-1}v) \in W$；由于 $W$ 是 $G$-不变的，$\rho(g)\pi_0(\rho(g)^{-1}v) \in W$，求和后仍在 $W$ 内。
2. **限制在 $W$ 上为恒等**：若 $w \in W$，则 $\rho(g)^{-1}w \in W$，故 $\pi_0(\rho(g)^{-1}w) = \rho(g)^{-1}w$，从而 $\rho(g)\pi_0\rho(g)^{-1}w = w$。平均后 $\pi(w) = w$。于是 $\pi^2 = \pi$，是投影，且 $V = W \oplus \ker \pi$。
3. **$\pi$ 是 $G$-等变的**：对任意 $h \in G$，令 $g' = hg$ 重新标号：

$$\rho(h)\pi\rho(h)^{-1} = \frac{1}{\lvert G \rvert} \sum_{g \in G} \rho(hg)\pi_0\rho(hg)^{-1} = \frac{1}{\lvert G \rvert} \sum_{g' \in G} \rho(g')\pi_0\rho(g')^{-1} = \pi.$$

故若 $v \in \ker \pi$，则 $\pi(\rho(h)v) = \rho(h)\pi(v) = 0$，即 $\ker \pi$ 是 **$G$-不变的**！取 $W' = \ker \pi$ 即得证。$\square$

> 注：证明唯一用到域特征的地方是除以 $\lvert G \rvert$。因此 Maschke 定理对任意满足 $\operatorname{char} k \nmid \lvert G \rvert$ 的域 $k$ 都成立。对特征 $p \mid \lvert G \rvert$ 的模表示，完全可约性会失效！

由维数归纳立刻得到：**有限群的每个有限维复表示都可以分解为不可约表示的直和** $V \cong V_1^{\oplus m_1} \oplus \cdots \oplus V_r^{\oplus m_r}$。

### Schur 引理（不可约表示之间的映射极其刚性）

**引理（Schur）**：设 $V, W$ 是群 $G$（甚至不必有限！）在 $\mathbb{C}$ 上的有限维不可约表示，$\varphi\colon V \to W$ 是 $G$-等变线性映射。则：

1. $\varphi$ 要么是零映射，要么是同构；
2. 若 $V = W$，则 $\varphi = \lambda\,\mathrm{id}_V$，其中 $\lambda \in \mathbb{C}$。

**证明**：

1. 易验证 $\ker \varphi$ 是 $V$ 的 $G$-不变子空间，$\operatorname{im} \varphi$ 是 $W$ 的 $G$-不变子空间。由不可约性，$\ker \varphi$ 只能是 $\{0\}$ 或 $V$，$\operatorname{im} \varphi$ 只能是 $\{0\}$ 或 $W$。若 $\varphi \neq 0$，则必有 $\ker \varphi = \{0\}$ 且 $\operatorname{im} \varphi = W$，即 $\varphi$ 是同构。
2. 当 $V = W$ 时，由于 $\mathbb{C}$ 代数闭且 $V$ 有限维非零，$\varphi$ 至少有一个特征值 $\lambda \in \mathbb{C}$。于是 $\varphi - \lambda\,\mathrm{id}_V$ 仍是 $G$-等变映射，且其核非零（包含特征向量），故不可能是同构。由 (1) 只能有 $\varphi - \lambda\,\mathrm{id}_V = 0$，即 $\varphi = \lambda\,\mathrm{id}_V$。$\square$

**立刻收获的推论**：**有限阿贝尔群 $G$ 的所有不可约复表示都是 $1$ 维的！**
证明：若 $G$ 阿贝尔，则对每个 $h \in G$，算子 $\rho(h)\colon V \to V$ 本身都满足 $\rho(h)\rho(g) = \rho(g)\rho(h)$，即 $\rho(h)$ 是 $G$-等变的。由 Schur 引理，$\rho(h) = \lambda_h\,\mathrm{id}_V$ 是纯量矩阵！于是 $V$ 的任何一维子空间都是 $G$-不变的，不可约性迫使 $\dim V = 1$。

---

## 4. 特征标与正交关系

矩阵 $\rho(g)$ 随基的选择而变化，但它的**迹**不随基变。定义表示 $(\rho, V)$ 的**特征标（character）**为函数 $\chi_\rho\colon G \to \mathbb{C}$：

$$\boxed{\;\chi_\rho(g) = \operatorname{Tr}\rho(g).\;}$$

三条基础性质（立即可验证）：

1. **类函数**：$\chi_\rho(hgh^{-1}) = \operatorname{Tr}(\rho(h)\rho(g)\rho(h)^{-1}) = \chi_\rho(g)$，即特征标在每个**共轭类**上取常值。
2. **维数**：$\chi_\rho(e) = \operatorname{Tr}(\mathrm{id}_V) = \dim V$。
3. **逆元与共轭**：有限群中每个元素阶数有限（$g^m = e$），故 $\rho(g)^m = I$，它的所有特征值 $\lambda_1, \dots, \lambda_d$ 都是单位根，满足 $\lambda_j^{-1} = \overline{\lambda_j}$。因此

$$\chi_\rho(g^{-1}) = \sum_{j=1}^d \lambda_j^{-1} = \sum_{j=1}^d \overline{\lambda_j} = \overline{\chi_\rho(g)}.$$

### 特征标内积与第一正交关系

在所有类函数组成的向量空间 $\mathcal{C}_{\mathrm{class}}(G)$ 上定义 Hermitian 内积：

$$\langle \varphi, \psi \rangle = \frac{1}{\lvert G \rvert} \sum_{g \in G} \varphi(g)\,\overline{\psi(g)}.$$

**定理（第一正交关系）**：设 $(\rho_V, V)$ 和 $(\rho_W, W)$ 是有限群 $G$ 的不可约复表示，则

$$\boxed{\;\langle \chi_V, \chi_W \rangle = \begin{cases} 1, & V \cong W, \\ 0, & V \not\cong W. \end{cases}\;}$$

**完整推导**：任取线性映射 $A\colon W \to V$，再次动用平均化技巧构造 $G$-等变映射：

$$\tilde{A} = \frac{1}{\lvert G \rvert} \sum_{g \in G} \rho_V(g)\,A\,\rho_W(g)^{-1} \in \operatorname{Hom}_G(W, V).$$

- 若 $V \not\cong W$：由 Schur 引理，$\tilde{A} = 0$。写成矩阵分量（选定 $V, W$ 的基），取 $A = E_{jk}$（第 $(j,k)$ 元为 $1$ 其余为 $0$），得

$$\frac{1}{\lvert G \rvert} \sum_{g \in G} \rho_V(g)_{ij}\,\rho_W(g^{-1})_{kl} = 0.$$

令 $i = j$ 并对 $i$ 求和，再令 $k = l$ 并对 $k$ 求和，即得 $\frac{1}{\lvert G \rvert} \sum_g \chi_V(g)\chi_W(g^{-1}) = \langle \chi_V, \chi_W \rangle = 0$。

- 若 $V = W$：由 Schur 引理，$\tilde{A} = \lambda(A)\,\mathrm{id}_V$。两边取迹得 $d\,\lambda(A) = \operatorname{Tr}(\tilde{A}) = \operatorname{Tr}(A)$（其中 $d = \dim V$），故 $\lambda(A) = \frac{1}{d}\operatorname{Tr}(A)$。写成分量并取 $A = E_{jk}$ 得

$$\frac{1}{\lvert G \rvert} \sum_{g \in G} \rho_V(g)_{ij}\,\rho_V(g^{-1})_{kl} = \frac{1}{d}\,\delta_{il}\,\delta_{jk}.$$

同样令 $i=j$、$k=l$ 求和，右边为 $\frac{1}{d} \sum_{i,k} \delta_{ik} = \frac{d}{d} = 1$，故 $\langle \chi_V, \chi_V \rangle = 1$。$\square$

### 立竿见影的四大推论

设 $\{V_1, \dots, V_r\}$ 是 $G$ 的两两非同构的不可约表示，特征标分别为 $\chi_1, \dots, \chi_r$，维数 $d_i = \dim V_i$。

1. **重数公式**：任意表示 $V \cong \bigoplus_{i=1}^r V_i^{\oplus m_i}$ 的特征标为 $\chi_V = \sum_i m_i \chi_i$，于是

$$\boxed{\;m_i = \langle \chi_V, \chi_i \rangle.\;}$$

特征标**唯一决定**表示（到同构为止）！
2. **不可约判别法**：$\langle \chi_V, \chi_V \rangle = \sum_i m_i^2$，因此 **$V$ 不可约 $\iff$ $\langle \chi_V, \chi_V \rangle = 1$**。
3. **平方和公式（正则表示）**：让 $G$ 左乘作用在函数空间 $\mathbb{C}[G]$（基 $\{e_h\}_{h\in G}$）上，得到**正则表示**。若 $g \neq e$，则 $gh \neq h$，矩阵对角元全为零；若 $g = e$，迹为 $\lvert G \rvert$。因此 $\chi_{\mathrm{reg}}(g) = \lvert G \rvert\,\delta_{g,e}$。算重数：$m_i = \langle \chi_{\mathrm{reg}}, \chi_i \rangle = \overline{\chi_i(e)} = d_i$。带回 $g = e$ 即得著名的

$$\boxed{\;\sum_{i=1}^r d_i^2 = \lvert G \rvert.\;}$$

4. **不可约表示个数 = 共轭类个数**，以及**第二（列）正交关系**：因为 $\{\chi_1, \dots, \chi_r\}$ 恰好构成 $\mathcal{C}_{\mathrm{class}}(G)$ 的标准正交基（证明需用到 Fourier 级数完备性/Burnside 论证：任何与所有 $\chi_i$ 正交的类函数必为零），所以特征标表的行数等于列数 $r = \#\{\text{共轭类}\}$。把正交矩阵 $U_{i,C} = \sqrt{\frac{\lvert C \rvert}{\lvert G \rvert}}\,\chi_i(g_C)$（满足 $UU^\dagger = I$）反过来写 $U^\dagger U = I$，立刻得到列正交关系：

$$\sum_{i=1}^r \chi_i(g)\,\overline{\chi_i(h)} = \begin{cases} \lvert C_G(g) \rvert = \lvert G \rvert / \lvert C(g) \rvert, & g, h \text{ 共轭}, \\ 0, & \text{否则}. \end{cases}$$

---

## 5. 从旧表示构造新表示（含对偶表示）

有了不可约表示，我们可以像搭积木一样造出新表示。下面逐一写出定义与特征标公式（特征标往往让分解计算变成中学多项式运算！）：

| 构造 | 作用空间与定义 | 维数 | 特征标 $\chi(g)$ |
| :---: | :---: | :---: | :---: |
| 直和 $V \oplus W$ | $\rho(g)(v,w) = (\rho_V(g)v, \rho_W(g)w)$ | $d_V + d_W$ | $\chi_V(g) + \chi_W(g)$ |
| 张量积 $V \otimes W$ | $\rho(g)(v\otimes w) = \rho_V(g)v \otimes \rho_W(g)w$ | $d_V d_W$ | $\chi_V(g)\chi_W(g)$ |
| 对称平方 $\operatorname{Sym}^2 V$ | $V \otimes V$ 中满足 $u \otimes v = v \otimes u$ 的子空间 | $\frac{d(d+1)}{2}$ | $\frac{1}{2}\bigl(\chi_V(g)^2 + \chi_V(g^2)\bigr)$ |
| 外平方 $\bigwedge^2 V$ | $V \otimes V$ 中满足 $u \otimes v = -v \otimes u$ 的子空间 | $\frac{d(d-1)}{2}$ | $\frac{1}{2}\bigl(\chi_V(g)^2 - \chi_V(g^2)\bigr)$ |
| **对偶（反步）表示 $V^*$** | $(\tilde{\rho}(g)f)(v) = f(\rho(g^{-1})v)$ | $d_V$ | $\chi_V(g^{-1}) = \overline{\chi_V(g)}$ |

**验证 $\operatorname{Sym}^2$ 与 $\bigwedge^2$ 的特征标**：设 $\rho_V(g)$ 可对角化，特征值为 $\lambda_1, \dots, \lambda_d$（特征向量 $e_1, \dots, e_d$）。则 $\operatorname{Sym}^2 V$ 的特征向量为 $e_i \odot e_j$（$i \le j$），特征值为 $\lambda_i \lambda_j$，故

$$\chi_{\operatorname{Sym}^2 V}(g) = \sum_{1 \le i \le j \le d} \lambda_i \lambda_j = \frac{1}{2}\!\left[\left(\sum_i \lambda_i\right)^2 + \sum_i \lambda_i^2\right] = \frac{1}{2}\bigl(\chi_V(g)^2 + \chi_V(g^2)\bigr).$$

类似地，$\bigwedge^2 V$ 的特征向量为 $e_i \wedge e_j$（$i \lt j$），于是 $\chi_{\bigwedge^2 V}(g) = \sum_{i \lt j} \lambda_i \lambda_j = \frac{1}{2}(\chi_V(g)^2 - \chi_V(g^2))$。两者相加恰为 $\chi_V(g)^2$，对应分解 $V \otimes V = \operatorname{Sym}^2 V \oplus \bigwedge^2 V$。一般地，还有更高阶的对称幂 $\operatorname{Sym}^m V$ 和外幂 $\bigwedge^k V$（例如朗兰兹纲领里的"对称幂 $L$-函数"就是把 2 维表示 $\rho$ 升级成 $m+1$ 维的 $\operatorname{Sym}^m \rho$！）。

### 重点：对偶表示（contragredient / dual representation）$\tilde{\rho}$

给定 $(\rho, V)$，它的对偶空间是 $V^* = \operatorname{Hom}_{\mathbb{C}}(V, \mathbb{C})$。若天真地定义 $(g \cdot f)(v) = f(\rho(g)v)$，我们来算两次乘法：

$$(g \cdot (h \cdot f))(v) = (h \cdot f)(\rho(g)v) = f(\rho(h)\rho(g)v) = f(\rho(hg)v) \neq f(\rho(gh)v)!$$

顺序反了！正确的定义必须放进 **$g^{-1}$**：

$$\boxed{\;(\tilde{\rho}(g)f)(v) = f\bigl(\rho(g^{-1})v\bigr).\;}$$

立刻验证它确实是左群作用：

$$(\tilde{\rho}(g)\tilde{\rho}(h)f)(v) = (\tilde{\rho}(h)f)(\rho(g^{-1})v) = f\bigl(\rho(h^{-1})\rho(g^{-1})v\bigr) = f\bigl(\rho((gh)^{-1})v\bigr) = (\tilde{\rho}(gh)f)(v).$$

在 $V$ 的一组基 $\{e_i\}$ 和对偶基 $\{e^i\}$（满足 $e^i(e_j) = \delta^i_j$）下，记矩阵 $M(g) = \rho(g)$，则

$$\tilde{M}(g)_{ij} = (\tilde{\rho}(g)e^j)(e_i) = e^j\bigl(\rho(g^{-1})e_i\bigr) = M(g^{-1})_{ji} = \bigl(M(g^{-1})^T\bigr)_{ij},$$

即著名的逆转置公式：

$$\boxed{\;\tilde{\rho}(g) = \rho(g^{-1})^T, \qquad \chi_{\tilde{\rho}}(g) = \operatorname{Tr}\bigl(\rho(g^{-1})^T\bigr) = \operatorname{Tr}\rho(g^{-1}) = \chi_\rho(g^{-1}) = \overline{\chi_\rho(g)}.\;}$$

为什么要这样定义？因为求值配对 $\mathrm{ev}\colon V^* \otimes V \to \mathbb{C}$、$f \otimes v \mapsto f(v)$ 恰好变成 **$G$-不变配对**：

$$\mathrm{ev}\bigl(\tilde{\rho}(g)f \otimes \rho(g)v\bigr) = f\bigl(\rho(g^{-1})\rho(g)v\bigr) = f(v) = \mathrm{ev}(f \otimes v).$$

而且同构 $V^* \otimes W \cong \operatorname{Hom}_{\mathbb{C}}(V, W)$ 是 $G$-等变的，取 $G$-不变子空间就得到：$\operatorname{Hom}_G(V, W) \cong (V^* \otimes W)^G$，于是 $\dim \operatorname{Hom}_G(V, W) = \langle \chi_V, \chi_W \rangle$！若 $\tilde{\rho} \cong \rho$（等价于 $\chi_\rho$ 全取实值），称该表示**自对偶（self-dual）**。

---

## 6. 两个完整算例

### 算例一：循环群 $\mathbb{Z}/n\mathbb{Z}$

由于 $\mathbb{Z}/n\mathbb{Z}$ 阿贝尔，所有不可约表示均为 $1$ 维。设生成元为 $1 \bmod n$，它必须满足 $\rho(1)^n = 1$，故 $\rho(1) = \zeta_n^k = e^{2\pi i k/n}$（$k = 0, 1, \dots, n-1$）。共得 $n$ 个互不等价的 $1$ 维表示：

$$\chi_k(a \bmod n) = e^{2\pi i k a / n} \qquad (k = 0, 1, \dots, n-1).$$

检验平方和：$\sum_{k=0}^{n-1} 1^2 = n$，齐活！特征标正交关系就是工科生最熟悉的**离散傅里叶变换（DFT）正交性**：

$$\frac{1}{n} \sum_{a=0}^{n-1} e^{2\pi i (k - l) a / n} = \delta_{kl}.$$

对偶表示是 $\tilde{\chi}_k = \overline{\chi_k} = \chi_{-k \bmod n}$。把它换成 $(\mathbb{Z}/N\mathbb{Z})^\times$，就是数论里的 **Dirichlet 特征**（见[数论书第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)）。

### 算例二：对称群 $S_3$ 的完整特征标表与分解

$S_3$ 阶数为 $6$，有 $3$ 个共轭类：$\{e\}$（大小 $1$）、对换 $\{(12),(13),(23)\}$（大小 $3$）、$3$-循环 $\{(123),(132)\}$（大小 $2$）。

由 $d_1^2 + d_2^2 + d_3^2 = 6$，唯一的正整数解是 $(d_1, d_2, d_3) = (1, 1, 2)$：

- **平凡表示** $\mathbf{1}$：全映到 $1$；
- **符号表示** $\mathrm{sgn}$：偶置换 $\mapsto +1$，奇置换 $\mapsto -1$；
- **标准二维表示** $V_2$：第 2 节中 $\mathbb{C}^3 = \mathbf{1} \oplus V_2$ 的那个二维子表示。置换表示特征标等于不动点个数（$3, 1, 0$），减去平凡表示 $(1, 1, 1)$ 立即得 $\chi_{V_2} = (2, 0, -1)$！

完整特征标表：

| 不可约表示 | $\{e\}$（大小 $1$） | $(12)$（大小 $3$） | $(123)$（大小 $2$） |
| :---: | :---: | :---: | :---: |
| $\mathbf{1}$ | $1$ | $1$ | $1$ |
| $\mathrm{sgn}$ | $1$ | $-1$ | $1$ |
| $V_2$ | $2$ | $0$ | $-1$ |

验证：

- $\langle \chi_{V_2}, \chi_{V_2} \rangle = \frac{1}{6}(1 \cdot 2^2 + 3 \cdot 0^2 + 2 \cdot (-1)^2) = \frac{6}{6} = 1$，确认不可约！
- **特征标全是实数**，故这三个不可约表示全部自对偶（特别地 $\tilde{V}_2 \cong V_2$）。
- 用特征标一行秒拆张量积 $V_2 \otimes V_2$：逐点平方得 $\chi_{V_2 \otimes V_2} = (4, 0, 1)$。算重数：
  - $\langle (4,0,1), (1,1,1) \rangle = \frac{4+0+2}{6} = 1$；
  - $\langle (4,0,1), (1,-1,1) \rangle = \frac{4+0+2}{6} = 1$；
  - $\langle (4,0,1), (2,0,-1) \rangle = \frac{8+0-2}{6} = 1$。
  故 $V_2 \otimes V_2 \cong \mathbf{1} \oplus \mathrm{sgn} \oplus V_2$！
- 细拆成 $\operatorname{Sym}^2$ 与 $\bigwedge^2$：注意到 $e^2=e$、$(12)^2=e$、$(123)^2=(132)$（与 $(123)$ 同共轭类），故 $\chi_{V_2}(g^2) = (2, 2, -1)$。于是：

$$\chi_{\operatorname{Sym}^2 V_2} = \frac{(4,0,1)+(2,2,-1)}{2} = (3, 1, 0) = \chi_{\mathbf{1}} + \chi_{V_2},$$

$$\chi_{\bigwedge^2 V_2} = \frac{(4,0,1)-(2,2,-1)}{2} = (1, -1, 1) = \chi_{\mathrm{sgn}}.$$

所以 $\operatorname{Sym}^2 V_2 \cong \mathbf{1} \oplus V_2$，而 $\bigwedge^2 V_2 \cong \mathrm{sgn}$（恰为二维旋转/反射矩阵的行列式表示！）。

---

## 7. 走向无限拓扑群与朗兰兹接口

离开有限群以后，情况如何变化？按群的"肥瘦"分成三层：

1. **紧致拓扑群**（如 $\mathrm{SO}(3)$、$\mathrm{SU}(2)$、$G_{\mathbb{Q}}$、$\mathbb{Z}_p^\times$）：有限群的平均化求和 $\frac{1}{\lvert G \rvert}\sum_{g \in G}$ 被 **Haar 概率测度积分** $\int_G (\cdots)\,dg$ 原封不动替代（见[拓扑学第 1 章](../../topology/docs/01-point-set-topology.md)）。因此 Maschke 定理、Schur 引理和特征标正交关系依然成立！所有连续不可约复表示都是**有限维**的（且可幺正化），典型物理原型正是[量子力学书第 02 篇](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)中 $\mathrm{SU}(2)$ 的 $(2j+1)$ 维自旋表示。
2. **投射有限群 $G_{\mathbb{Q}}$ 的连续有限维表示（Artin 表示）**：因为 $G_{\mathbb{Q}}$ 带 Krull 拓扑而 $\mathrm{GL}_n(\mathbb{C})$ 的单位矩阵附近不含非平凡子群（no small subgroups），任意连续同态 $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}_n(\mathbb{C})$ 的核必为开正规子群，从而**必然通过某个有限伽罗瓦商群 $\operatorname{Gal}(K/\mathbb{Q})$ 分解**！这就是[数论书第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)中 Artin $L$-函数用到的有限维伽罗瓦表示。
3. **非紧局部紧致群**（如 $\mathbb{R}$、$\mathrm{GL}_n(\mathbb{R})$、$\mathrm{GL}_n(\mathbb{Q}_p)$、阿代尔群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$）：这里发生戏剧性转折——除了穿过行列式 $\det$ 的 1 维表示外，$\mathrm{GL}_n(\mathbb{R})$（$n \ge 2$）**不存在非平凡的有限维幺正表示**！真正的舞台是**无穷维 Hilbert 空间 $\mathcal{H}$ 上的连续幺正表示** $\pi\colon G \to U(\mathcal{H})$（例如在 $L^2(\mathrm{GL}_n(\mathbb{Q})\backslash\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}}))$ 上的右平移作用）。此时的对偶（反步）表示 $\tilde{\pi}$ 依然扮演关键角色（例如在自守 $L$-函数的函数方程里，$\Lambda(s, \pi) = \varepsilon(s, \pi)\Lambda(1-s, \tilde{\pi})$！）。这正是[数论书第 8 章](../../number-theory/docs/08-cuspidal-automorphic-representations.md)尖点自守表示的出发点。

---

## 8. 小结

- 线性表示 $\rho\colon G \to \mathrm{GL}(V)$ 把抽象群翻译成矩阵；不可约表示是基本砖块。
- 有限群的平均化技巧给出 **Maschke 定理**（完全可约性）；代数闭域上的特征值给出 **Schur 引理**（等变映射非零即同构，自同态必为纯量）。
- 特征标 $\chi_\rho(g) = \operatorname{Tr}\rho(g)$ 是类函数，满足第一、第二正交关系；重数公式 $m_i = \langle \chi, \chi_i \rangle$ 让表示分解变成简单内积，平方和公式 $\sum d_i^2 = \lvert G \rvert$ 控制全部不可约表示维数。
- 对偶（反步）表示 $\tilde{\rho}(g) = \rho(g^{-1})^T$（因左作用需要逆元）的特征标为 $\chi_{\tilde{\rho}}(g) = \chi_\rho(g^{-1}) = \overline{\chi_\rho(g)}$。
- 紧致群上用 Haar 积分替代平均化，结论几乎照搬；非紧群 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 上必须走向无穷维幺正表示 $\pi$ 及其反步 $\tilde{\pi}$。

---

## 自检问题

**1.** 用特征标表验证 $S_3$ 在三个共轭类上的**第二（列）正交关系**。

<details markdown="1"><summary>点击显示答案</summary>

共轭类大小为 $1, 3, 2$，故中心化子阶数 $\lvert C_G(g) \rvert = \lvert G \rvert / \lvert C(g) \rvert$ 分别为 $6, 2, 3$。逐对计算列 Hermitian 内积 $\sum_i \chi_i(g)\overline{\chi_i(h)}$：

- $(e, e)$：$1^2 + 1^2 + 2^2 = 6 = \lvert C_G(e) \rvert$；
- $((12), (12))$：$1^2 + (-1)^2 + 0^2 = 2 = \lvert C_G((12)) \rvert$；
- $((123), (123))$：$1^2 + 1^2 + (-1)^2 = 3 = \lvert C_G((123)) \rvert$；
- $(e, (12))$：$1\cdot 1 + 1\cdot(-1) + 2\cdot 0 = 0$；
- $(e, (123))$：$1\cdot 1 + 1\cdot 1 + 2\cdot(-1) = 0$；
- $((12), (123))$：$1\cdot 1 + (-1)\cdot 1 + 0\cdot(-1) = 0$。

全部吻合第二正交关系。

</details>

**2.** 举一个具体例子（例如在 $S_3$ 中）说明如果漏掉逆元，直接把 $\rho(g)^T$ 作为表示会失败；并验证 $\tilde{\rho}(g) = \rho(g^{-1})^T$ 修复了这个问题。

<details markdown="1"><summary>点击显示答案</summary>

对任意非阿贝尔群，若记 $\tau(g) = \rho(g)^T$，则

$$\tau(gh) = (\rho(g)\rho(h))^T = \rho(h)^T \rho(g)^T = \tau(h)\tau(g),$$

这是**反同态**而非同态。以 $S_3$ 的三维置换表示为例，取 $g = (12)$、$h = (123)$，则 $gh = (23)$（对称置换矩阵），而 $hg = (13)$。由于置换矩阵满足 $P^T = P^{-1}$，$\tau(g)\tau(h) = \rho(g)^{-1}\rho(h)^{-1} = \rho(hg)^{-1} = \rho(13) \neq \rho(23) = \tau(gh)$。

加上逆元后，对 $\tilde{\rho}(g) = \rho(g^{-1})^T$：

$$\tilde{\rho}(gh) = \rho((gh)^{-1})^T = \bigl(\rho(h^{-1})\rho(g^{-1})\bigr)^T = \rho(g^{-1})^T \rho(h^{-1})^T = \tilde{\rho}(g)\tilde{\rho}(h),$$

次序翻转两次正好复原，成为真正的群同态。

</details>

**3.** 利用 $G$-等变同构 $\operatorname{Hom}_{\mathbb{C}}(V, W) \cong V^* \otimes W$，证明对有限群 $G$ 的任意两个有限维复表示 $V, W$，都有 $\dim \operatorname{Hom}_G(V, W) = \langle \chi_W, \chi_V \rangle$。

<details markdown="1"><summary>点击显示答案</summary>

先看 $G$-作用：在线性映射空间 $\operatorname{Hom}_{\mathbb{C}}(V, W)$ 上定义 $(g \cdot \varphi)(v) = \rho_W(g)\varphi(\rho_V(g^{-1})v)$。它与 $V^* \otimes W$ 在 $f \otimes w \mapsto (v \mapsto f(v)w)$ 下 $G$-等变，且 $\varphi$ 固定在 $G$ 下（$\varphi \in \operatorname{Hom}_{\mathbb{C}}(V, W)^G$）恰好等价于 $\rho_W(g)\varphi(\rho_V(g^{-1})v) = \varphi(v)$，即 $\varphi \in \operatorname{Hom}_G(V, W)$。

对任意表示 $U$，算子 $P = \frac{1}{\lvert G \rvert} \sum_{g \in G} \rho_U(g)$ 是到不变子空间 $U^G$ 上的投影，因为对任何 $u \in U$ 都有 $h \cdot Pu = Pu$，且 $u \in U^G \implies Pu = u$。投影的迹等于像的维数，故

$$\dim U^G = \operatorname{Tr}(P) = \frac{1}{\lvert G \rvert} \sum_{g \in G} \chi_U(g).$$

代入 $U = V^* \otimes W$，其表示特征标为 $\chi_U(g) = \chi_{V^*}(g)\chi_W(g) = \overline{\chi_V(g)}\chi_W(g)$，立即得到

$$\dim \operatorname{Hom}_G(V, W) = \frac{1}{\lvert G \rvert} \sum_{g \in G} \chi_W(g)\,\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle.$$

</details>

**4.** 对 $S_3$ 的二维标准表示 $V_2$，不用公式直接选一组二维实矩阵写出 $r=(123)$ 和 $s=(12)$，然后显式验证 $\chi_{\operatorname{Sym}^2 V_2}$ 与 $\chi_{\bigwedge^2 V_2}$ 的取值。

<details markdown="1"><summary>点击显示答案</summary>

将 $V_2$ 视为平面 $\mathbb{R}^2$ 上正三角形的对称群（复化到 $\mathbb{C}^2$），取基 $\{e_1, e_2\}$ 使：

$$\rho(r) = \begin{pmatrix} \cos\frac{2\pi}{3} & -\sin\frac{2\pi}{3} \\ \sin\frac{2\pi}{3} & \cos\frac{2\pi}{3} \end{pmatrix} = \begin{pmatrix} -\frac{1}{2} & -\frac{\sqrt{3}}{2} \\ \frac{\sqrt{3}}{2} & -\frac{1}{2} \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}.$$

验证迹：$\operatorname{Tr}\rho(e)=2$，$\operatorname{Tr}\rho(s)=0$，$\operatorname{Tr}\rho(r)=-1$，与特征标表一致。

- 在 $\bigwedge^2 V_2$ 的基 $\{e_1 \wedge e_2\}$ 上，任意二维线性变换都乘以它的行列式：$\det \rho(e) = 1$，$\det \rho(s) = -1$，$\det \rho(r) = 1$。故 $\chi_{\bigwedge^2 V_2} = (1, -1, 1) = \chi_{\mathrm{sgn}}$。
- 在 $\operatorname{Sym}^2 V_2$ 的基 $\{e_1^2, e_1 e_2, e_2^2\}$ 上：
  - $s$ 把它们映为 $(e_1^2, -e_1 e_2, e_2^2)$，迹为 $1 - 1 + 1 = 1$；
  - $r$ 的特征值为 $\omega, \omega^2$（$\omega = e^{2\pi i/3}$），故其在 $\operatorname{Sym}^2 V_2$ 上的特征值为 $\omega^2, \omega\cdot\omega^2=1, \omega^4=\omega$，迹为 $\omega^2 + 1 + \omega = 0$；
  - $e$ 的迹为 $3$。
  故 $\chi_{\operatorname{Sym}^2 V_2} = (3, 1, 0) = \chi_{\mathbf{1}} + \chi_{V_2}$。

</details>

**5.** 设 $G = \mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/m\mathbb{Z}$。写出 $G$ 的全部不可约复表示，并验证它们彼此正交且维数平方和等于 $\lvert G \rvert$。

<details markdown="1"><summary>点击显示答案</summary>

因 $G$ 是阿贝尔群，所有不可约复表示都是 $1$ 维的。任意同态 $\chi\colon G \to \mathbb{C}^\times$ 由两个生成元 $(1,0)$ 和 $(0,1)$ 的像唯一决定，且必分别满足 $\chi(1,0)^n = 1$ 和 $\chi(0,1)^m = 1$。故共得 $nm$ 个 $1$ 维表示：

$$\chi_{k,l}(a, b) = e^{2\pi i k a / n}\,e^{2\pi i l b / m} \qquad (0 \le k \lt n,\;\; 0 \le l \lt m).$$

检验内积：

$$\langle \chi_{k,l}, \chi_{k',l'} \rangle = \frac{1}{nm} \sum_{a=0}^{n-1} \sum_{b=0}^{m-1} e^{2\pi i (k-k')a/n}\,e^{2\pi i (l-l')b/m} = \left(\frac{1}{n}\sum_{a=0}^{n-1} e^{2\pi i (k-k')a/n}\right)\!\left(\frac{1}{m}\sum_{b=0}^{m-1} e^{2\pi i (l-l')b/m}\right) = \delta_{kk'}\,\delta_{ll'}.$$

它们两两正交（因而互不等价），且维数平方和为 $\sum_{k,l} 1^2 = nm = \lvert G \rvert$，已列尽全部不可约表示。

</details>

---

## 参考

- Serre, *Linear Representations of Finite Groups*, 第 1–2 章（第一部分完整经典蓝本，短小精悍）。
- Fulton & Harris, *Representation Theory: A First Course*, 第 1–2 章。
- Dummit & Foote, *Abstract Algebra*, 第 18 章（Representation Theory and Character Theory）。
- Bump, *Automorphic Forms and Representations*, 第 2–4 章（到局部紧致群与自守表示的过渡）。
