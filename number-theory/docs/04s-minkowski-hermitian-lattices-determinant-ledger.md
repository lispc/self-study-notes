# Minkowski 几何数论、Hermitian 格与行列式账本

> **路线图位置**：数论与自守形式 第 4 章补充（乘积公式、格余体积与 Arakelov 行列式记账法）
> **前置知识**：[第 4 章：数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[Hilbert 空间与谱理论](../../analysis-pde/docs/02-hilbert-spaces-spectral-theory.md)、线性代数（Gram 矩阵、行列式、Gram–Schmidt 正交化）
> **学习目标**：掌握 Chebyshev 整除性对数账本并用 $\binom{2n}{n}$ 给出素数分布下界；理解数域 Minkowski 空间 $K \hookrightarrow \mathbb{R}^{r_1}\times\mathbb{C}^{r_2}$、复嵌入位的平方归一化以及乘积公式 $\prod_v \lvert\alpha\rvert_v = 1$（以 $\mathbb{Q}(i)$ 显式验算）；完整证明格余体积 $\operatorname{covol}(\Lambda) = \sqrt{\det G}$ 的幺模不变性、子格指数缩放与 Hadamard 不等式；精通局部换基矩阵 $U$ 在无穷远端与有限素点之间的指数对账（用 $2\times 2$ 有理矩阵手算）；看懂 Hermitian 格（Arakelov 度数直觉）以及如何通过上下界相减干净消去未知共有主项 $h$。

---

## 1. 一句话总结

**几何数论与 Arakelov 行列式账本的核心绝技，是利用数域乘积公式 $\prod_v \lvert\alpha\rvert_v = 1$ 把“有限素点处的整除指数”和“无穷远处的格余体积 / Gram 行列式”放进同一本对数账本里对冲；当上下界各自挂着同一个未知主项 $h$ 时，两式相减就让 $h$ 干净蒸发，只留下纯净的矛盾或定量界。**

---

## 2. Chebyshev 整除性对数账本

在进入高维格之前，先看整个仓库里最简洁、却贯穿所有数论证明的“一维对数账本”。

### 2.1 一行不等式：整除性化为对数求和

**引理 2.1**（Chebyshev 整除性账本）：设 $A$ 是一个**非零整数**，若它被素数幂乘积 $\prod_p p^{e_p}$（其中 $e_p \in \mathbb{Z}_{\ge 0}$，仅有限个非零）整除，则

$$\boxed{\;\sum_p e_p \ln p \le \ln\lvert A\rvert\;}$$

**证明**：整除性与 $A \neq 0$ 蕴含 $\prod_p p^{e_p} \le \lvert A\rvert$。由于自然对数严格递增，两边取 $\ln$ 立得结论！$\square$

这句话看似平平无奇，却有惊人的威力：**只要你能构造出一个“既非零、又有明确大小上界、又被一大堆素数幂整除”的整数 $A$，你就同时锁住了这些素数幂的总重量。**（在 Arakelov 语境下，这正是 $\mathbb{Z}$ 上的乘积公式：$\ln\lvert A\rvert_\infty + \sum_p \ln\lvert A\rvert_p = 0$，即 $\sum_p v_p(A)\ln p = \ln\lvert A\rvert$！）

### 2.2 典范算例：中心二项式系数 $\binom{2n}{n}$ 与素数分布

取 $A = \binom{2n}{n} = \frac{(2n)!}{(n!)^2} \in \mathbb{Z}_{\ge 1}$。

- **上界**：因为 $\binom{2n}{n}$ 只是二项式展开 $4^n = (1+1)^{2n} = \sum_{k=0}^{2n}\binom{2n}{k}$ 中最大的一项，所以

$$\frac{4^n}{2n + 1} \le \binom{2n}{n} \le 4^n \implies 2n\ln 2 - \ln(2n + 1) \le \ln\binom{2n}{n} \le 2n\ln 2.$$

- **整除下界（上界素数密度）**：每个落在区间 $(n, 2n]$ 内的素数 $p$ 都在分子 $(2n)!$ 中出现**恰好一次**，在分母 $(n!)^2$ 中出现**零次**，因此 $e_p = 1$！代入 Chebyshev 账本：

$$\sum_{n \lt p \le 2n} \ln p \le \ln\binom{2n}{n} \le 2n\ln 2.$$

- **精细 $p$-进估值（下界素数个数）**：由 Legendre 公式，每个素数 $p$ 在 $\binom{2n}{n}$ 中的精确指数为

$$e_p = v_p\!\left(\binom{2n}{n}\right) = \sum_{k \ge 1} \left(\left\lfloor \frac{2n}{p^k} \right\rfloor - 2\left\lfloor \frac{n}{p^k} \right\rfloor\right).$$

注意到对任意实数 $u$ 都有 $\lfloor 2u\rfloor - 2\lfloor u\rfloor \in \{0, 1\}$，且当 $p^k \gt 2n$ 时该项为 $0$！故 $e_p \le \lfloor \log_p(2n)\rfloor$，即 **$p^{e_p} \le 2n$** 对每个素数都成立！于是 $\binom{2n}{n} = \prod_{p \le 2n} p^{e_p} \le (2n)^{\pi(2n)}$，取对数并与下界合并：

$$\pi(2n)\ln(2n) \ge \ln\binom{2n}{n} \ge 2n\ln 2 - \ln(2n + 1) \implies \pi(2n) \ge \frac{2n\ln 2 - \ln(2n + 1)}{\ln(2n)}.$$

**具体验算 $n = 6$**：$A = \binom{12}{6} = 924 = 2^2 \cdot 3 \cdot 7 \cdot 11$。

- 精确账本：$2\ln 2 + \ln 3 + \ln 7 + \ln 11 \approx 1.386 + 1.099 + 1.946 + 2.398 = 6.829 = \ln 924$；
- 落在 $(6, 12]$ 的素数 $7, 11$ 账本：$\ln 7 + \ln 11 \approx 4.344 \le 6.829 \le 12\ln 2 \approx 8.318$；
- 每项 $p^{e_p} \in \{4, 3, 7, 11\}$ 确实全部 $\le 2n = 12$！

---

## 3. 数域 Minkowski 空间与乘积公式

要把 Chebyshev 账本从有理整数 $\mathbb{Z}$ 推广到一般数域 $K$（次数 $n = [K : \mathbb{Q}]$），需要同时装下 $K$ 的全部**阿基米德位（无穷远位）**和**非阿基米德位（有限素理想）**。

### 3.1 Minkowski 嵌入与局部绝对值的归一化

回忆[第 4 章](./04-number-fields-and-dedekind-zeta.md)：次数为 $n$ 的数域 $K$ 有 $r_1$ 个实嵌入 $\sigma_1, \dots, \sigma_{r_1}\colon K \hookrightarrow \mathbb{R}$ 和 $r_2$ 对复共轭嵌入 $\tau_1, \bar{\tau}_1, \dots, \tau_{r_2}, \bar{\tau}_{r_2}\colon K \hookrightarrow \mathbb{C}$，满足 $n = r_1 + 2r_2$。定义 **Minkowski 空间**与规范嵌入：

$$j\colon K \hookrightarrow K_{\mathbb{R}} = \mathbb{R}^{r_1} \times \mathbb{C}^{r_2} \cong \mathbb{R}^{n}, \qquad \alpha \longmapsto \bigl(\sigma_1(\alpha), \dots, \sigma_{r_1}(\alpha),\, \tau_1(\alpha), \dots, \tau_{r_2}(\alpha)\bigr).$$

我们在 $K_{\mathbb{R}}$ 上赋予标准迹型内积（对应于 $\mathbb{C}$ 坐标取实部并乘因子 $2$，从而整数环格 $j(\mathcal{O}_K)$ 的余体积恰好为 $\sqrt{\lvert d_K\rvert}$；若在每个 $\mathbb{C}$ 因子上取普通 $\mathbb{R}^2$ 欧氏面积，则余体积为 $2^{-r_2}\sqrt{\lvert d_K\rvert}$）：

$$\langle x, y\rangle = \sum_{a = 1}^{r_1} x_a y_a + 2\sum_{b = 1}^{r_2} \mathrm{Re}(z_b \bar{w}_b).$$

接下来给 $K$ 的每个**位**（place）$v$ 定义**归一化绝对值** $\lvert\alpha\rvert_v$：

| 位的类型 | 记号 | 归一化绝对值 $\lvert\alpha\rvert_v$ | 关键提醒 |
| --- | --- | --- | --- |
| 实嵌入位 | $v = \sigma_a$ | $\lvert\sigma_a(\alpha)\rvert$ | 一次方，标准绝对值 |
| 复嵌入位（一对共轭） | $v = \{\tau_b, \bar{\tau}_b\}$ | **$\lvert\tau_b(\alpha)\rvert^2 = \tau_b(\alpha)\bar{\tau}_b(\alpha)$** | **平方归一化！**（不满足三角不等式，但匹配域范数与 Haar 测度伸缩因子） |
| 有限素理想位 | $v = \mathfrak{p}$ | $(N\mathfrak{p})^{-v_{\mathfrak{p}}(\alpha)}$ | $N\mathfrak{p} = \lvert\mathcal{O}_K/\mathfrak{p}\rvert$，$v_{\mathfrak{p}}(\alpha)$ 为 $\mathfrak{p}$ 在主理想 $(\alpha)$ 中的指数 |

### 3.2 数域乘积公式与 $\mathbb{Q}(i)$ 显式验算

**定理 3.1**（数域乘积公式）：对任意非零元素 $\alpha \in K^\times$，

$$\boxed{\;\prod_v \lvert\alpha\rvert_v = 1 \qquad \Longleftrightarrow \qquad \sum_{v \mid \infty} \ln\lvert\alpha\rvert_v = \sum_{\mathfrak{p}} v_{\mathfrak{p}}(\alpha)\ln(N\mathfrak{p})\;}$$

**证明**：一方面，主理想 $(\alpha)$ 在 Dedekind 整环 $\mathcal{O}_K$ 中唯一分解为 $(\alpha) = \prod_{\mathfrak{p}} \mathfrak{p}^{v_{\mathfrak{p}}(\alpha)}$（仅有限个指数非零）。对两端取理想范数（完全积性）：

$$\prod_{\mathfrak{p}} \lvert\alpha\rvert_{\mathfrak{p}}^{-1} = \prod_{\mathfrak{p}} (N\mathfrak{p})^{v_{\mathfrak{p}}(\alpha)} = N((\alpha)) = \lvert N_{K/\mathbb{Q}}(\alpha)\rvert.$$

另一方面，域范数等于 $\alpha$ 在全部 $n$ 个嵌入下的乘积：

$$\lvert N_{K/\mathbb{Q}}(\alpha)\rvert = \prod_{a = 1}^{r_1} \lvert\sigma_a(\alpha)\rvert \cdot \prod_{b = 1}^{r_2} \lvert\tau_b(\alpha)\rvert\,\lvert\bar{\tau}_b(\alpha)\rvert = \prod_{a = 1}^{r_1} \lvert\sigma_a(\alpha)\rvert \cdot \prod_{b = 1}^{r_2} \lvert\tau_b(\alpha)\rvert^2 = \prod_{v \mid \infty} \lvert\alpha\rvert_v.$$

两端相等，移项即得 $\prod_v \lvert\alpha\rvert_v = 1$！$\square$

**显式验算：$K = \mathbb{Q}(i)$（$r_1 = 0,\; r_2 = 1$），取 $\alpha = 2 + i$**。

- **无穷远位**（唯一的复嵌入位 $\tau(i) = i$，**必须平方！**）：

$$\lvert 2 + i\rvert_\infty = \lvert 2 + i\rvert^2 = 2^2 + 1^2 = 5.$$

- **有限素理想位**：在 $\mathbb{Z}[i]$ 中，$(5) = (2 + i)(2 - i)$ 分裂为两个互异素理想 $\mathfrak{p}_1 = (2 + i)$ 与 $\mathfrak{p}_2 = (2 - i)$，理想范数均为 $N\mathfrak{p}_1 = N\mathfrak{p}_2 = 5$。对于 $\alpha = 2 + i$：
  - $v_{\mathfrak{p}_1}(2 + i) = 1 \implies \lvert 2 + i\rvert_{\mathfrak{p}_1} = 5^{-1} = \frac{1}{5}$；
  - $v_{\mathfrak{p}_2}(2 + i) = 0 \implies \lvert 2 + i\rvert_{\mathfrak{p}_2} = 1$；
  - 其余一切素理想 $\mathfrak{p}$ 均有 $v_{\mathfrak{p}}(2 + i) = 0 \implies \lvert 2 + i\rvert_{\mathfrak{p}} = 1$。
- **乘积核对**：$\prod_v \lvert 2 + i\rvert_v = 5 \times \frac{1}{5} \times 1 = 1$！（如果复嵌入位忘了平方，就会算出 $\sqrt{5} \times \frac{1}{5} = \frac{1}{\sqrt{5}} \neq 1$，账本立刻穿帮！）

（顺带核对 $\mathcal{O}_{\mathbb{Q}(i)} = \mathbb{Z}[i]$ 在 $K_{\mathbb{R}} = \mathbb{C}$ 中的余体积：在迹内积 $2\mathrm{Re}(z\bar{w})$ 下，基 $\{1, i\}$ 的 Gram 矩阵是 $\mathrm{diag}(2, 2)$，故 $\operatorname{covol} = \sqrt{\det G} = \sqrt{4} = 2 = \sqrt{\lvert d_{\mathbb{Q}(i)}\rvert}$！）

---

## 4. 格基变换、Gram 矩阵、余体积与 Hadamard 不等式

设 $V$ 是 $n$ 维欧氏空间（或复内积空间，配正定 Hermitian 内积 $\langle\cdot, \cdot\rangle$）。满秩**格**（lattice）形如 $\Lambda = \mathbb{Z}v_1 \oplus \cdots \oplus \mathbb{Z}v_n$，其中 $v_1, \dots, v_n$ 是 $V$ 的一组实基。

把基向量按列排成矩阵 $B = [v_1 \mid \cdots \mid v_n]$，定义 **Gram 矩阵**

$$G = B^* B, \qquad G_{ij} = \langle v_i, v_j\rangle$$

（实空间中 $B^* = B^T$）。显然 $G$ 是正定对称/Hermitian 矩阵，故 $\det G \gt 0$。格的**余体积**（covolume，即基本平行多面体的体积）定义为

$$\boxed{\;\operatorname{covol}(\Lambda) = \sqrt{\det G}\;}$$

（在实空间 $\mathbb{R}^n$ 中，若 $B$ 是 $n\times n$ 方阵，则 $\sqrt{\det(B^T B)} = \lvert\det B\rvert$。）

### 4.1 幺模基变换不变性与子格指数缩放

**命题 4.1**：

**1.（基无关性）** 若 $v_1', \dots, v_n'$ 是 $\Lambda$ 的另一组 $\mathbb{Z}$-基，即 $B' = BU$（$U \in \mathrm{GL}_n(\mathbb{Z})$），则 $\det G' = \det G$，从而 $\operatorname{covol}(\Lambda)$ 不依赖于基的选择。

**2.（子格指数）** 若 $\Lambda' \subseteq \Lambda$ 是有限指数 $N = [\Lambda : \Lambda']$ 的子格，则

$$\det G' = N^2 \det G, \qquad \operatorname{covol}(\Lambda') = N\,\operatorname{covol}(\Lambda).$$

**证明**：设 $B' = BU$，则

$$G' = (B')^* B' = U^* (B^* B) U = U^* G U.$$

取行列式得

$$\det G' = \det(U^*)\det(G)\det(U) = \lvert\det U\rvert^2 \det G.$$

- 当 $U \in \mathrm{GL}_n(\mathbb{Z})$ 时，$\det U \in \{\pm 1\}$（幺模矩阵），故 $\lvert\det U\rvert^2 = 1$，立得 $\det G' = \det G$！
- 当 $\Lambda' \subseteq \Lambda$ 是指数为 $N$ 的子格时，$U \in M_n(\mathbb{Z})$ 为整矩阵；由 Smith 标准型存在幺模矩阵 $P, Q \in \mathrm{GL}_n(\mathbb{Z})$ 使 $PUQ = \mathrm{diag}(d_1, \dots, d_n)$（$d_i \in \mathbb{Z}_{\ge 1}$），此时商群 $\Lambda/\Lambda' \cong \bigoplus_{i=1}^n \mathbb{Z}/d_i\mathbb{Z}$，故 $N = [\Lambda : \Lambda'] = \prod_{i=1}^n d_i = \lvert\det U\rvert$！代入上式即得 $\det G' = N^2\det G$。$\square$

### 4.2 Hadamard 不等式（完整证明）

**定理 4.2**（Hadamard 不等式）：对任意 $n$ 个向量 $v_1, \dots, v_n \in V$ 及其 Gram 矩阵 $G = (\langle v_i, v_j\rangle)$，

$$\boxed{\;\det G \le \prod_{i = 1}^{n} \lVert v_i\rVert^2 \qquad \Longleftrightarrow \qquad \operatorname{covol}(\Lambda) \le \prod_{i = 1}^{n} \lVert v_i\rVert\;}$$

当所有 $v_i \neq 0$ 时，等号成立当且仅当 $v_1, \dots, v_n$ 两两正交。

**证明**：若 $v_1, \dots, v_n$ 线性相关，则 $\det G = 0 \le \prod \lVert v_i\rVert^2$ 显然成立。

设 $v_1, \dots, v_n$ 线性无关，对其作 **Gram–Schmidt 正交化**：定义

$$v_1^\perp = v_1, \qquad v_i^\perp = v_i - \sum_{j = 1}^{i - 1} \frac{\langle v_i, v_j^\perp\rangle}{\lVert v_j^\perp\rVert^2}\, v_j^\perp \qquad (i = 2, \dots, n).$$

矩阵形式为 $B = B^\perp R$，其中 $R$ 是对角元全为 $1$ 的上三角矩阵（$\det R = 1$）。因此

$$\det G = \det(R^* (B^\perp)^* B^\perp R) = \lvert\det R\rvert^2 \det((B^\perp)^* B^\perp) = \prod_{i = 1}^{n} \lVert v_i^\perp\rVert^2,$$

因为 $v_1^\perp, \dots, v_n^\perp$ 两两正交使 $(B^\perp)^* B^\perp = \mathrm{diag}(\lVert v_1^\perp\rVert^2, \dots, \lVert v_n^\perp\rVert^2)$！

另一方面，由勾股定理（正交投影减小长度）：

$$\lVert v_i\rVert^2 = \lVert v_i^\perp\rVert^2 + \sum_{j = 1}^{i - 1} \left\lvert\frac{\langle v_i, v_j^\perp\rangle}{\lVert v_j^\perp\rVert}\right\rvert^2 \ge \lVert v_i^\perp\rVert^2,$$

等号成立当且仅当所有 $j \lt i$ 的投影系数全为零。全部 $i = 1, \dots, n$ 连乘，立得 $\det G \le \prod_{i=1}^n \lVert v_i\rVert^2$，且等号成立当且仅当原基两两正交！$\square$

---

## 5. 局部换基矩阵 $U$ 与有限/无穷远指数预算

在算术应用里，我们经常手握同一个有理向量空间 $V_{\mathbb{Q}}$ 的两组 $\mathbb{Q}$-基：一组是在**无穷远端**方便用 Hadamard 估计长度的“解析基” $B_2$，另一组是在**有限素点**容易看出整性的“算术基” $B_1$。它们之间由一个可逆有理矩阵 $U \in \mathrm{GL}_n(\mathbb{Q})$ 相连：

$$B_2 = B_1 U.$$

### 5.1 乘积公式把 $\det G$ 的缩放锁定在有限素点上

把命题 4.1 的行列式公式与 $\mathbb{Q}$ 上的乘积公式 $\lvert\det U\rvert_\infty \cdot \prod_p \lvert\det U\rvert_p = 1$ 合二为一：

$$\ln\det G_2 - \ln\det G_1 = 2\ln\lvert\det U\rvert_\infty = 2\sum_p v_p(\det U)\ln p.$$

特别地，如果 $\det U \in \mathbb{Q}^\times$ 满足我们已知某个**分母指数预算** $\delta$：

- 当 $U$ 的列表示“整数关系”（即 $B_2$ 落在 $B_1$ 生成的整格里，$U \in M_n(\mathbb{Z})$），则每个 $v_p(\det U) \ge 0$，且 $\delta \ge \sum_p v_p(\det U)\ln p = \ln\lvert\det U\rvert$ 恰好给出**上界** $\ln\det G_2 \le \ln\det G_1 + 2\delta$；
- 反过来，若 $B_1 = B_2 U^{-1}$ 才是整的（即 $U^{-1} \in M_n(\mathbb{Z})$，或者更一般地用某个分母预算控制负估值 $\delta \ge \sum_{v_p(\det U)\lt 0} (-v_p(\det U))\ln p$），则乘积公式立即吐出**下界**：

$$\ln\det G_2 \ge \ln\det G_1 - 2\delta!$$

**这一对符号（$-2\delta$）就是第 6 节行列式账本里 $2\delta$ 的精确身世！** 因为 $\ln\det G = 2\ln\operatorname{covol}$，每一个单位的局部换基对数指数预算 $\delta$，在 Gram 行列式的对数账本里恰好记成 **$2\delta$**。

### 5.2 手算对账：$2 \times 2$ 有理矩阵实例

取算术基 $B_1 = I_2$（标准格 $\mathbb{Z}^2$，故 $G_1 = I_2$，$\det G_1 = 1$），局部换基矩阵

$$U = \begin{pmatrix} 3/2 & 1/2 \\ 0 & 2/5 \end{pmatrix} \in \mathrm{GL}_2(\mathbb{Q}).$$

逐项手算对账：

**1. 行列式与有限素点估值**：$\det U = \frac{3}{2}\cdot\frac{2}{5} = \frac{3}{5}$。其素因子分解给出

$$v_3(\det U) = +1, \qquad v_5(\det U) = -1, \qquad v_p(\det U) = 0 \quad (p \neq 3, 5).$$

因此正估值预算为 $\delta_+ = \ln 3$，负估值（分母）预算为 $\delta_- = \ln 5$。

**2. 无穷远端 Gram 矩阵与行列式**：$U$ 的两列为 $w_1 = (3/2, 0)^T$ 与 $w_2 = (1/2, 2/5)^T$。直接计算内积：

$$G_2 = U^T U = \begin{pmatrix} 9/4 & 3/4 \\ 3/4 & 1/4 + 4/25 \end{pmatrix} = \begin{pmatrix} 9/4 & 3/4 \\ 3/4 & 41/100 \end{pmatrix}.$$

$$\det G_2 = \frac{9}{4}\cdot\frac{41}{100} - \frac{9}{16} = \frac{369 - 225}{400} = \frac{144}{400} = \frac{9}{25} = \left(\frac{3}{5}\right)^2.$$

**3. 对数账本核对**：

- 左端（无穷远）：$\ln\det G_2 - \ln\det G_1 = \ln\!\left(\frac{9}{25}\right) = 2(\ln 3 - \ln 5) \approx -1.02165$；
- 右端（有限素点）：$2\sum_p v_p(\det U)\ln p = 2\bigl((+1)\ln 3 + (-1)\ln 5\bigr) = 2(\ln 3 - \ln 5) \approx -1.02165$；
- 检查双边预算：$-2\delta_- = -2\ln 5 \le 2(\ln 3 - \ln 5) \le 2\ln 3 = +2\delta_+$；
- 检查 Hadamard 上界：$\lVert w_1\rVert^2 \lVert w_2\rVert^2 = \frac{9}{4}\cdot\frac{41}{100} = \frac{369}{400} \ge \frac{144}{400} = \det G_2$，分毫不差！

---

## 6. Hermitian 格（Arakelov 直觉）与消去共有主项 $h$ 的行列式账本

### 6.1 Hermitian 格与 Arakelov 度数

将第 4 节的格概念升级到 Arakelov 几何的语言：一个**Hermitian 格**（亦称 $\operatorname{Spec}\mathbb{Z}$ 上的度量向量丛）是一个二元组 $\overline{\Lambda} = (\Lambda, \langle\cdot,\cdot\rangle)$，其中 $\Lambda$ 是秩为 $r$ 的自由 $\mathbb{Z}$-模，而 $\langle\cdot,\cdot\rangle$ 是 $\Lambda \otimes_{\mathbb{Z}} \mathbb{C}$ 上的正定 Hermitian 内积。

类比代数曲线上向量丛的度数，定义 $\overline{\Lambda}$ 的 **Arakelov 度数**（负的对数余体积）：

$$\widehat{\deg}(\overline{\Lambda}) = -\ln\operatorname{covol}(\overline{\Lambda}) = -\frac{1}{2}\ln\det G.$$

为什么偏偏加一个负号？对照代数曲线上的“有效除子 / 截面高度”就一目了然：

- **子格更稀疏（有限素点约束增多）**：若 $\Lambda' \subseteq \Lambda$ 指数为 $N$，则 $\operatorname{covol}$ 变大 $N$ 倍，从而 $\widehat{\deg}(\overline{\Lambda'}) = \widehat{\deg}(\overline{\Lambda}) - \ln N$；
- **无穷远度量缩小（存在很多短非零截面）**：若把内积乘以 $\lambda^2$（$\lambda \lt 1$），则 $\det G$ 乘以 $\lambda^{2r}$，从而 $\widehat{\deg}$ 增加 $r\ln(1/\lambda)$——**度数越大，说明“短而整”的非零元素越多**（这正是 Arakelov 版 Riemann–Roch / Minkowski 第二定理的灵魂！）。

### 6.2 核心绝技：相减消去未知共有主项 $h$ 的行列式账本

在许多高阶数论证明中（如超越性证明、Siegel 引理、以及 [RH/GRH 证明导览](../../paper-reading/docs/02-alpoge-rh-grh-proof-atlas.md) 中对比构造格的上下界），我们会面临一个看似绝望的处境：**Gram 行列式的对数 $c = \ln\det G$ 含有某个极其复杂、甚至根本算不出来的共有主项 $h$**！

好消息是：我们**根本不需要算出 $h$**！只要 $h$ 在上界和下界里带着**同阶符号**出现，就能在相减时让它干净蒸发。

下面完整演示在典型参数范围 **$D/2 \le n \le D$** 下的标准行列式账本（其中 $E \gt 0$ 是小误差容差，$\delta \ge 0$ 是第 5 节的局部换基分母指数预算，$m\,\mathrm{rem} \ge 0$ 是反设产生的“额外负收益 / 剩余量”）：

| 账本条目 | 数学来源 | 对 $c = \ln\det G$ 的不等式 |
| --- | --- | --- |
| **上界（解析端）** | 构造定理 A+B 压低基向量范数 + Hadamard 不等式 $\ln\det G \le \sum_{i=1}^n \ln\lVert v_i\rVert^2$ | $c \le n\bigl(h - m\,\mathrm{rem} + E\bigr)$ |
| **下界（算术端）** | 整性/非退化定理 C（整形式体积 $\ge 1$）+ 局部换基指数预算 $-2\delta$ | $D(h - 3E) - 2\delta \le c$ |

**现在把两行合并成一个不等式**：

$$D(h - 3E) - 2\delta \le c \le n(h - m\,\mathrm{rem} + E).$$

展开并把含 $h$ 与 $m\,\mathrm{rem}$ 的项移到左端，把误差与换基预算移到右端：

$$\boxed{\;(D - n)h + n m\,\mathrm{rem} \le (3D + n)E + 2\delta\;}$$

**仔细欣赏这行式子的两种完美结局**：

**1. 精确满秩情形 $n = D$**：左端的 $(D - n)h = 0$ **无条件彻底消失**（根本不管 $h$ 是正还是负！）。两边除以 $D$ 得

$$m\,\mathrm{rem} \le 4E + \frac{2\delta}{D}.$$

**2. 一般共同参数情形 $D/2 \le n \le D$（配合 $h \ge 0$）**：由于 $n \le D$ 且主项 $h \ge 0$，我们有 $(D - n)h \ge 0$，直接在左端**放心丢弃它**！于是

$$n m\,\mathrm{rem} \le (3D + n)E + 2\delta.$$

两边除以 $n$，并代入 $D/n \le 2$（由 $D/2 \le n$ 给出）：

$$\boxed{\;m\,\mathrm{rem} \le \left(3\frac{D}{n} + 1\right)E + \frac{2\delta}{n} \le 7E + \frac{4\delta}{D}\;}$$

只要我们把反设里的剩余收益 $m\,\mathrm{rem}$ 推动到严格超过误差阈值 $7E + \frac{4\delta}{D}$，整个行列式账本瞬间爆出**矛盾**！不需要知道 $h$ 是 $10^{100}$ 还是 $D\ln D$，它从头到尾都是个幽灵，在上下界一碰面的那一秒就灰飞烟灭了。

> **注记**：这里也可以用更松但更易记的放缩：由 $3D + n \le 4D$ 与 $n \ge D/2$ 得 $m\,\mathrm{rem} \le 8E + \frac{4\delta}{D}$；保留 $D/n \le 2$ 则得到稍紧的系数 $7$。另外请注意，如果 $h \lt 0$ 且 $n \lt D$，丢弃 $(D-n)h$ 会**反向出错**——此时要么改取 $n = D$，要么先单独证明 $h \ge 0$（这在检查真实论文的行列式账本时是最常见的防错核查点！）。

---

## 7. 小结

- **Chebyshev 整除性账本**：只要非零整数 $A$ 被 $\prod_p p^{e_p}$ 整除，就有 $\sum_p e_p \ln p \le \ln\lvert A\rvert$；应用于 $\binom{2n}{n}$ 立即给出素数上界与下界。
- **Minkowski 空间与乘积公式**：复嵌入位必须使用**平方归一化** $\lvert\alpha\rvert_v = \lvert\tau(\alpha)\rvert^2$，才能使 $\prod_v \lvert\alpha\rvert_v = 1$ 对所有 $\alpha \in K^\times$ 成立。
- **Gram 矩阵与 Hadamard 不等式**：$\operatorname{covol}(\Lambda) = \sqrt{\det G}$ 在 $\mathrm{GL}_n(\mathbb{Z})$ 下不变，在指数 $N$ 子格下 $\det G' = N^2\det G$，且由 Gram–Schmidt 正交化证得 $\det G \le \prod_{i=1}^n \lVert v_i\rVert^2$。
- **局部换基矩阵 $U$**：无穷远端的 $\ln\det G_2 - \ln\det G_1 = 2\ln\lvert\det U\rvert_\infty$ 通过乘积公式严格等于有限素点估值和 $2\sum_p v_p(\det U)\ln p$，分母指数预算 $\delta$ 在 Gram 行列式对数中记作 $-2\delta$。
- **Hermitian 格与行列式账本**：Arakelov 度数 $\widehat{\deg}(\overline{\Lambda}) = -\frac{1}{2}\ln\det G$；将上界 $c \le n(h - m\,\mathrm{rem} + E)$ 与下界 $D(h - 3E) - 2\delta \le c$ 合并得 $(D-n)h + nm\,\mathrm{rem} \le (3D+n)E + 2\delta$，在 $n = D$（或 $D/2\le n\le D$ 且 $h \ge 0$）时干净消去未知主项 $h$，导出 $m\,\mathrm{rem} \le 7E + \frac{4\delta}{D}$。

---

## 自检问题

**1.** 用 Chebyshev 整除性账本检验 $n = 10$ 时的中心二项式系数 $\binom{20}{10}$：先做素因数分解，核对 $\sum_{10\lt p\le 20}\ln p \le \ln\binom{20}{10} \le 20\ln 2$ 以及 $p^{e_p} \le 20$ 对每个素数 $p$ 成立。

<details markdown="1"><summary>点击显示答案</summary>

用 Legendre 公式 $e_p = \sum_{k\ge 1}(\lfloor 20/p^k\rfloor - 2\lfloor 10/p^k\rfloor)$ 逐素数计算：

- $p = 2$：$(10-10) + (5-4) + (2-2) + (1-0) = 2 \implies 2^2 = 4 \le 20$；
- $p = 3$：$(6-6) + (2-2) = 0$（注意 $20/3=6.\bar{6}$，$10/3=3.\bar{3}$，$6 - 2\times 3 = 0$！）；
- $p = 5$：$(4-4) = 0$；
- $p = 7$：$(2-2) = 0$；
- $p = 11, 13, 17, 19$：各为 $1 - 0 = 1$（均 $\le 20$）。

核对乘积：$\binom{20}{10} = \frac{20!}{(10!)^2} = 184756$，而 $4 \times 11 \times 13 \times 17 \times 19 = 4 \times 143 \times 323 = 572 \times 323 = 184756$！精确无误！

再核对对数账本：

$$\sum_{10 \lt p \le 20} \ln p = \ln(11\cdot 13\cdot 17\cdot 19) = \ln 46189 \approx 10.7405,$$

$$\ln\binom{20}{10} = \ln 184756 \approx 12.1268, \qquad 20\ln 2 \approx 13.8629.$$

满足 $10.7405 \le 12.1268 \le 13.8629$，且每个素数幂 $p^{e_p} \in \{4, 11, 13, 17, 19\}$ 均 $\le 20$！

</details>

**2.** 在数域 $K = \mathbb{Q}(\sqrt{-3})$（$r_1 = 0, r_2 = 1$，$\mathcal{O}_K = \mathbb{Z}[\omega]$，$\omega = \frac{-1+\sqrt{-3}}{2}$）中，取元素 $\alpha = 2 + \omega$。请显式列出 $\alpha$ 在无穷远位和全部有限素理想位的归一化绝对值，并验证乘积公式 $\prod_v \lvert\alpha\rvert_v = 1$。

<details markdown="1"><summary>点击显示答案</summary>

先算域范数：利用 $\omega^2 + \omega + 1 = 0$（即 $\omega + \bar{\omega} = -1,\; \omega\bar{\omega} = 1$），

$$N_{K/\mathbb{Q}}(2 + \omega) = (2 + \omega)(2 + \bar{\omega}) = 4 + 2(\omega + \bar{\omega}) + \omega\bar{\omega} = 4 - 2 + 1 = 3.$$

因为 $3$ 是有理素数且在 $\mathbb{Q}(\sqrt{-3})$ 中分歧（$(3) = (1 - \omega)^2$），注意到 $(1 - \omega)(-\omega^2) = -\omega^2 + \omega^3 = 1 - \omega^2 = 2 + \omega$，其中 $-\omega^2$ 是单位，故 $(2 + \omega) = (1 - \omega) = \mathfrak{p}$ 是 $3$ 上方唯一的素理想（范数 $N\mathfrak{p} = 3$）。

- **无穷远位**（复嵌入，平方归一化）：$\lvert 2 + \omega\rvert_\infty = \lvert 2 + \omega\rvert^2 = 3$；
- **有限素理想位**：在 $\mathfrak{p} = (1 - \omega)$ 处 $v_{\mathfrak{p}}(2+\omega) = 1$，故 $\lvert 2+\omega\rvert_{\mathfrak{p}} = (N\mathfrak{p})^{-1} = 3^{-1} = \frac{1}{3}$；其余所有素理想处估值均为 $0$，绝对值为 $1$。

乘积核对：$\prod_v \lvert 2 + \omega\rvert_v = 3 \times \frac{1}{3} = 1$。

</details>

**3.** 设 $\mathbb{R}^2$ 中标准格 $\Lambda = \mathbb{Z}^2$，子格 $\Lambda'$ 由列向量 $v_1 = (2, 1)^T$ 与 $v_2 = (1, 3)^T$ 生成。计算 $G'$、$\det G'$、$[\Lambda : \Lambda']$ 与 Hadamard 比值 $\frac{\det G'}{\lVert v_1\rVert^2\lVert v_2\rVert^2}$，并从几何角度解释该比值等于 $\sin^2\theta$（$\theta$ 为两向量夹角）。

<details markdown="1"><summary>点击显示答案</summary>

换基矩阵 $U = \begin{pmatrix} 2 & 1 \\ 1 & 3 \end{pmatrix} \in M_2(\mathbb{Z})$，故 $\det U = 2\cdot 3 - 1\cdot 1 = 5$，子格指数 $[\Lambda : \Lambda'] = \lvert\det U\rvert = 5$。

Gram 矩阵：

$$G' = U^T U = \begin{pmatrix} 2^2+1^2 & 2\cdot 1+1\cdot 3 \\ 2\cdot 1+1\cdot 3 & 1^2+3^2 \end{pmatrix} = \begin{pmatrix} 5 & 5 \\ 5 & 10 \end{pmatrix}.$$

行列式：$\det G' = 5\times 10 - 5^2 = 25 = 5^2 = [\Lambda : \Lambda']^2 \det G$（这里 $\det G = 1$）。

Hadamard 上界：$\lVert v_1\rVert^2\lVert v_2\rVert^2 = 5\times 10 = 50$，因此比值为

$$\frac{\det G'}{\lVert v_1\rVert^2\lVert v_2\rVert^2} = \frac{25}{50} = \frac{1}{2}.$$

几何解释：由 $\langle v_1, v_2\rangle = \lVert v_1\rVert\,\lVert v_2\rVert\cos\theta$，直接计算 $2\times 2$ Gram 行列式得

$$\det G' = \lVert v_1\rVert^2\lVert v_2\rVert^2 - \langle v_1, v_2\rangle^2 = \lVert v_1\rVert^2\lVert v_2\rVert^2(1 - \cos^2\theta) = \lVert v_1\rVert^2\lVert v_2\rVert^2\sin^2\theta.$$

本例中 $\cos\theta = \frac{5}{\sqrt{50}} = \frac{1}{\sqrt{2}}$（$\theta = 45^\circ$），故 $\sin^2\theta = \frac{1}{2}$，正好就是平行四边形面积平方与两边长平方积的比值！

</details>

**4.** 设两组基之间满足 $B_2 = B_1 U$，其中 $U = \begin{pmatrix} 7/3 & 1/3 \\ 1/2 & 5/6 \end{pmatrix}$。直接计算 $\det U$、$v_p(\det U)$、$\det G_2$（设 $G_1 = I_2$），并验证乘积公式对账式 $\ln\det G_2 = 2\sum_p v_p(\det U)\ln p$ 与 Hadamard 不等式。

<details markdown="1"><summary>点击显示答案</summary>

首先算行列式：

$$\det U = \frac{7}{3}\cdot\frac{5}{6} - \frac{1}{3}\cdot\frac{1}{2} = \frac{35}{18} - \frac{3}{18} = \frac{32}{18} = \frac{16}{9} = 2^4 \cdot 3^{-2}.$$

有限素点估值：$v_2(\det U) = +4$，$v_3(\det U) = -2$，其余素数 $v_p(\det U) = 0$。

再算两列范数与内积：$w_1 = (7/3, 1/2)^T$，$w_2 = (1/3, 5/6)^T$。

- $G_{11} = \lVert w_1\rVert^2 = \frac{49}{9} + \frac{1}{4} = \frac{196 + 9}{36} = \frac{205}{36}$；
- $G_{22} = \lVert w_2\rVert^2 = \frac{1}{9} + \frac{25}{36} = \frac{4 + 25}{36} = \frac{29}{36}$；
- $G_{12} = \langle w_1, w_2\rangle = \frac{7}{9} + \frac{5}{12} = \frac{28 + 15}{36} = \frac{43}{36}$。

算 $\det G_2$：

$$\det G_2 = \frac{205\cdot 29 - 43^2}{36^2} = \frac{5945 - 1849}{1296} = \frac{4096}{1296} = \frac{256}{81} = \left(\frac{16}{9}\right)^2.$$

验证对账式：

$$\ln\det G_2 = 2\ln\!\left(\frac{16}{9}\right) = 2(4\ln 2 - 2\ln 3) = 2\bigl(v_2(\det U)\ln 2 + v_3(\det U)\ln 3\bigr).$$

验证 Hadamard 不等式：$\lVert w_1\rVert^2\lVert w_2\rVert^2 = \frac{5945}{1296} \gt \frac{4096}{1296} = \det G_2$，严格成立！

</details>

**5.** 在第 6.2 节的行列式账本 $D(h - 3E) - 2\delta \le c \le n(h - m\,\mathrm{rem} + E)$ 中，假设 $D = 1000,\; n = 800,\; E = 0.01,\; \delta = 10,\; h \ge 0$。求为了诱发矛盾，$m\,\mathrm{rem}$ 至少需要严格大于哪一个具体数值？如果某人不小心把条件换成 $h = -5$（未知主项为负），上述推导会在哪一步失效？

<details markdown="1"><summary>点击显示答案</summary>

将上下界合并并整理：

$$(D - n)h + n m\,\mathrm{rem} \le (3D + n)E + 2\delta.$$

代入 $D = 1000,\; n = 800,\; E = 0.01,\; \delta = 10$：

$$200 h + 800 m\,\mathrm{rem} \le (3000 + 800)\times 0.01 + 2\times 10 = 38 + 20 = 58.$$

因为已知 $h \ge 0$，所以 $200 h \ge 0$，安全丢弃得 $800 m\,\mathrm{rem} \le 58$，即

$$m\,\mathrm{rem} \le \frac{58}{800} = 0.0725.$$

（验证通式：$3(D/n) + 1 = 3(1.25) + 1 = 4.75$，$4.75\times 0.01 + 20/800 = 0.0475 + 0.025 = 0.0725$，完全一致！也严格优于用 $D/n \le 2$ 粗放得到的 $7E + 4\delta/D = 0.07 + 0.04 = 0.11$。）故只要 $m\,\mathrm{rem} \gt 0.0725$ 即可诱发矛盾！

如果 $h = -5 \lt 0$，那么 $200 h = -1000 \lt 0$，此时式子变为 $800 m\,\mathrm{rem} \le 58 + 1000 = 1058$，即 $m\,\mathrm{rem} \le 1.3225$——在“丢弃 $(D-n)h$”这一步，**不能**把一个负项从左端直接删掉，否则方向反了！这也再次凸显了检查 $h \ge 0$（或直接令 $n = D$）的重要性。

</details>

---

## 参考

- J. Neukirch, *Algebraic Number Theory* (Springer GTM 322), Ch. I §5（Minkowski 嵌入与格余体积）、Ch. III §1（乘积公式与 Arakelov 除子/Hermitian 格入门）。
- D. A. Marcus, *Number Fields* (2nd ed., Springer UTM), Ch. 5（几何数论、Minkowski 空间与理想类群有限性）。
- J.-B. Bost, *Theta Invariants of Euclidean Lattices and Infinite-Dimensional Hermitian Vector Bundles over Arithmetic Curves* (Cambridge Univ. Press, 2020), Ch. 1–2（Hermitian 格、Arakelov 度数与行列式）。
- E. Bombieri & W. Gubler, *Heights in Diophantine Geometry* (Cambridge Univ. Press), Ch. 1 §1.4（乘积公式）、§2.6（Hadamard 不等式与 Siegel 引理）。
- P. Chebyshev (1852) / H. L. Montgomery & R. C. Vaughan, *Multiplicative Number Theory I*, Ch. 2 §2.1（$\binom{2n}{n}$ 与 Chebyshev 素数界）。
