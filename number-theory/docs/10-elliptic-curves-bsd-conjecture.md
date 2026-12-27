# 解析类数公式、Mordell–Weil 定理与 BSD 猜想

> **路线图位置**：数论与自守形式 · 第四部分 · 第 10 章
> **前置知识**：[第 4 章 代数数域与 Dedekind $\zeta$ 函数](./04-number-fields-and-dedekind-zeta.md)、[第 4s 章 Minkowski 理论与 Hermitian 格](./04s-minkowski-hermitian-lattices-determinant-ledger.md)、[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统](./05s-galois-cohomology-selmer-euler-systems.md)、[第 7 章 模形式与模性](./07-modular-forms-and-modularity.md)、[第 9 章 Langlands 互反性与 GRH](./09-langlands-reciprocity-and-grh.md)、[代数几何第 2 章 曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[代数几何第 4 章 点计数与 Hasse–Weil Zeta 函数](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)
> **学习目标**：掌握 Dirichlet 单位定理与解析类数公式（$s=1$ 与 $s=0$ 两版及函数方程对账），并在 $\mathbb{Q}$、$\mathbb{Q}(i)$、$\mathbb{Q}(\sqrt{2})$ 上完成显式验证；理解 Mordell–Weil 定理的两步证明骨架（Kummer/Selmer 弱版本 + Néron–Tate 典范高度无穷递降）；掌握 Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$ 的定义与 Hasse 原理障碍（含 Selmer 三次曲线）；完整读懂 BSD 猜想的秩公式与首项系数公式的六个不变量，并在最小模型 `11a3`（$y^2+y=x^3-x^2$）上逐项验算 $L(E,1)/\Omega_E = 1/25$；理解从 0 维类数公式到 1 维 BSD 再到[第 11 章 Bloch–Kato 猜想](./11-bloch-kato-tamagawa-number-conjecture.md)的统一蓝图。

---

## 1. 一句话总结

**BSD 猜想是 Dirichlet 解析类数公式从“0 维数域单位群”升级到“1 维椭圆曲线有理点群”的宏伟翻版：它断言椭圆曲线 $L$-函数在中心点 $s=1$ 的零点阶数恰好等于有理点群的自由秩，而其泰勒首项系数则由实周期、调节子、局部 Tamagawa 数、挠群与局部-全局障碍群 $\text{Ш}$ 精确拼装而成。**

---

## 2. 0 维原型：Dirichlet 单位定理与解析类数公式

在直面椭圆曲线之前，先看一个已经完全证明、却蕴含几乎全部未来结构的“0 维原型”。对于代数数域 $K$（视作 $\operatorname{Spec}\mathcal{O}_K$，Krull 维数为 $1$，泛点 $\operatorname{Spec} K$ 为 $0$ 维簇），我们关心两个纯代数不变量：**理想类群**与**单位群**。

### 2.1 代数整数环里的两种有限性：类群与单位群

设 $[K\colon \mathbb{Q}] = n = r_1 + 2r_2$，其中 $r_1$ 是 $K$ 的实嵌入个数（$\sigma_1, \dots, \sigma_{r_1}\colon K \hookrightarrow \mathbb{R}$），$r_2$ 是共轭复嵌入对的个数（代表元取 $\tau_1, \dots, \tau_{r_2}\colon K \hookrightarrow \mathbb{C}$）。

- **理想类群 $\operatorname{Cl}(K)$**：全部非零分式理想模去主分式理想构成的阿贝尔群。它测量元素唯一分解失效的程度。由 Minkowski 几何数论（见[第 4s 章](./04s-minkowski-hermitian-lattices-determinant-ledger.md)），$\operatorname{Cl}(K)$ 总是**有限群**，其阶 $h_K := \lvert\operatorname{Cl}(K)\rvert$ 称为**类数**。
- **单位群 $\mathcal{O}_K^\times$**：代数整数环中可逆元素的乘法群（等价地，$\alpha \in \mathcal{O}_K$ 满足 $\lvert N_{K/\mathbb{Q}}(\alpha)\rvert = 1$）。它内部的挠子群就是 $K$ 中全部单位根构成的有限循环群 $\mu(K)$，记其阶为 $w_K := \lvert\mu(K)\rvert$（例如 $w_{\mathbb{Q}}=2$，$w_{\mathbb{Q}(i)}=4$）。

### 2.2 Dirichlet 单位定理与调节子 $R_K$

为了看清 $\mathcal{O}_K^\times$ 的“大小”，Dirichlet 发明了**对数嵌入** $\ell\colon \mathcal{O}_K^\times \to \mathbb{R}^{r_1+r_2}$：

$$\ell(u) := \big(\ln\lvert\sigma_1(u)\rvert, \dots, \ln\lvert\sigma_{r_1}(u)\rvert,\, 2\ln\lvert\tau_1(u)\rvert, \dots, 2\ln\lvert\tau_{r_2}(u)\rvert\big).$$

复嵌入前多出的系数 $2$ 正好对应 $\tau_j(u)\overline{\tau_j(u)} = \lvert\tau_j(u)\rvert^2$。因为任意单位 $u$ 满足 $\lvert N_{K/\mathbb{Q}}(u)\rvert = 1$，取对数后所有坐标之和恒为零：

$$\sum_{i=1}^{r_1} \ln\lvert\sigma_i(u)\rvert + \sum_{j=1}^{r_2} 2\ln\lvert\tau_j(u)\rvert = \ln\lvert N_{K/\mathbb{Q}}(u)\rvert = 0.$$

因此像 $\ell(\mathcal{O}_K^\times)$ 落在 $\mathbb{R}^{r_1+r_2}$ 的一个 $(r_1 + r_2 - 1)$ 维超平面 $H$ 中。Minkowski 格点定理证明 $\ker\ell = \mu(K)$ 且 $\ell(\mathcal{O}_K^\times)$ 是 $H$ 中的**满秩离散格**。这便是经典的 **Dirichlet 单位定理**：

$$\boxed{\;\mathcal{O}_K^\times \cong \mu(K) \times \mathbb{Z}^{r_1 + r_2 - 1}.\;}$$

取定自由部分 $\mathcal{O}_K^\times / \mu(K)$ 的一组基（称为**基本单位系**）$u_1, \dots, u_r$，其中 $r = r_1 + r_2 - 1$。将向量 $\ell(u_1), \dots, \ell(u_r)$ 排成 $(r+1)\times r$ 矩阵，**删去任意一行**（因为行和为零，所得行列式的绝对值与删哪一行无关），定义**调节子（regulator）**：

$$R_K := \left\lvert\det\!\big(\text{删去任意一行后的 } r\times r \text{ 子矩阵}\big)\right\rvert \gt 0.$$

当 $r = 0$（即 $K=\mathbb{Q}$ 或虚二次域）时，约定空行列式 $R_K := 1$。直觉上，$R_K$ 衡量基本单位在“对数空间”中张成的平行多面体体积——$R_K$ 越大，基本单位越稀疏。

### 2.3 解析类数公式：$s=1$ 留数版与 $s=0$ 首项系数版

在[第 4 章](./04-number-fields-and-dedekind-zeta.md)中，我们定义了 Dedekind $\zeta$ 函数 $\zeta_K(s) = \sum_{\mathfrak{a}\neq 0} N(\mathfrak{a})^{-s}$（$\operatorname{Re} s \gt 1$）。它可亚纯延拓到全复平面，仅在 $s=1$ 处有一个简单极点，且**解析类数公式（$s=1$ 版）**断言：

$$\operatorname{Res}_{s=1}\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2}\, h_K R_K}{w_K \sqrt{\lvert D_K\rvert}},$$

其中 $D_K$ 是数域 $K$ 的判别式。公式右边包含 $\sqrt{\lvert D_K\rvert}$ 与 $2^{r_1}(2\pi)^{r_2}$ 等阿基米德归一化因子；但若用完备函数方程把视野搬到 $s=0$，这些因子会奇迹般全部抵消！

回忆 $\zeta_K(s)$ 的完备化函数方程：

$$\Lambda_K(s) := \lvert D_K\rvert^{s/2} \Gamma_{\mathbb{R}}(s)^{r_1} \Gamma_{\mathbb{C}}(s)^{r_2} \zeta_K(s) = \Lambda_K(1-s),$$

其中 $\Gamma_{\mathbb{R}}(s) = \pi^{-s/2}\Gamma(s/2)$，$\Gamma_{\mathbb{C}}(s) = 2(2\pi)^{-s}\Gamma(s)$。考察 $s \to 0$ 时的渐近行为：

- 左端：$\lvert D_K\rvert^{s/2} \to 1$，$\Gamma_{\mathbb{R}}(s) \sim 2/s$，$\Gamma_{\mathbb{C}}(s) \sim 2/s$，故左端主部为 $\dfrac{2^{r_1+r_2}}{s^{r_1+r_2}}\zeta_K(s)$。
- 右端：$1-s \to 1$，$\Gamma_{\mathbb{R}}(1) = 1$，$\Gamma_{\mathbb{C}}(1) = 1/\pi$，且 $\zeta_K(1-s) \sim \dfrac{\operatorname{Res}_{s=1}\zeta_K(s)}{-s}$，故右端主部为 $-\dfrac{\sqrt{\lvert D_K\rvert}}{\pi^{r_2}} \dfrac{\operatorname{Res}_{s=1}\zeta_K(s)}{s}$。

两端对比立即推出两个惊人结论：**第一**，$\zeta_K(s)$ 在 $s=0$ 处的零点阶数恰好为 $r = r_1 + r_2 - 1 = \operatorname{rank}\mathcal{O}_K^\times$；**第二**，记首项泰勒系数为 $\zeta_K^*(0) := \lim_{s\to 0} s^{-r}\zeta_K(s) = \zeta_K^{(r)}(0)/r!$，则

$$\zeta_K^*(0) = -\frac{\sqrt{\lvert D_K\rvert}}{2^{r_1+r_2}\pi^{r_2}} \operatorname{Res}_{s=1}\zeta_K(s) = -\frac{\sqrt{\lvert D_K\rvert}}{2^{r_1}(2\pi)^{r_2}} \cdot \frac{2^{r_1}(2\pi)^{r_2} h_K R_K}{w_K\sqrt{\lvert D_K\rvert}}.$$

所有杂项系数精确消去，留下数论中最凝练的恒等式之一——**解析类数公式（$s=0$ 版）**：

$$\boxed{\;\operatorname{ord}_{s=0}\zeta_K(s) = r_1 + r_2 - 1 = \operatorname{rank}\mathcal{O}_K^\times, \qquad \zeta_K^*(0) = -\frac{h_K R_K}{w_K}.\;}$$

### 2.4 三个完整算例验证

**算例 1：$K = \mathbb{Q}$。** 此时 $(r_1, r_2) = (1, 0)$，零点阶数 $r = 0$，$D_{\mathbb{Q}} = 1$。$\mathbb{Z}$ 是主理想整环故 $h_{\mathbb{Q}} = 1$，$\mathbb{Z}^\times = \{\pm 1\}$ 故 $w_{\mathbb{Q}} = 2$，约定 $R_{\mathbb{Q}} = 1$。

- $s=0$ 公式预测：$\zeta(0) = -\dfrac{1 \cdot 1}{2} = -\dfrac{1}{2}$，与黎曼 $\zeta$ 函数在 $0$ 处的经典值完全吻合！
- $s=1$ 公式核对：$\operatorname{Res}_{s=1}\zeta(s) = \dfrac{2^1 \cdot 1 \cdot 1 \cdot 1}{2 \cdot \sqrt{1}} = 1$，完全吻合！

**算例 2：$K = \mathbb{Q}(i)$。** 此时 $(r_1, r_2) = (0, 1)$，零点阶数 $r = 0$，$D_K = -4$。高斯整数环 $\mathbb{Z}[i]$ 是欧几里得整环故 $h_K = 1$，单位群 $\mathbb{Z}[i]^\times = \{\pm 1, \pm i\}$ 故 $w_K = 4$，约定 $R_K = 1$。

- $s=0$ 公式预测：$\zeta_{\mathbb{Q}(i)}(0) = -\dfrac{1 \cdot 1}{4} = -\dfrac{1}{4}$。
- 分解独立核对：由[第 4 章](./04-number-fields-and-dedekind-zeta.md)，$\zeta_{\mathbb{Q}(i)}(s) = \zeta(s) L(s, \chi_4)$，其中 $\chi_4$ 是模 $4$ 非平凡特征（$\chi_4(1)=1, \chi_4(3)=-1$）。利用 Hurwitz $\zeta$ 函数在 $0$ 处的值 $\zeta(0, a) = \frac{1}{2} - a$（等价于 Bernoulli 多项式 $B_1(a) = a - \frac{1}{2}$ 的负号），有

$$L(0, \chi_4) = -\frac{1}{4}\sum_{a=1}^{3} \chi_4(a)\,a = -\frac{1\cdot 1 + (-1)\cdot 3}{4} = \frac{1}{2}.$$

于是 $\zeta(0)\,L(0, \chi_4) = \left(-\dfrac{1}{2}\right)\left(\dfrac{1}{2}\right) = -\dfrac{1}{4}$，分毫不差！（同时在 $s=1$ 处，$\operatorname{Res}_{s=1}\zeta_{\mathbb{Q}(i)}(s) = \dfrac{2\pi \cdot 1 \cdot 1}{4 \cdot \sqrt{4}} = \dfrac{\pi}{4} = L(1, \chi_4) = 1 - \frac{1}{3} + \frac{1}{5} - \cdots$，正是 Leibniz 级数！）

**算例 3：$K = \mathbb{Q}(\sqrt{2})$。** 此时 $(r_1, r_2) = (2, 0)$，零点阶数 $r = 2 + 0 - 1 = 1$，$D_K = 8$。$\mathcal{O}_K = \mathbb{Z}[\sqrt{2}]$ 是欧几里得整环故 $h_K = 1$，实域只有 $\pm 1$ 两个单位根故 $w_K = 2$。基本单位为 $\varepsilon = 1 + \sqrt{2}$（其范数 $N(\varepsilon) = 1 - 2 = -1$，且大于 $1$ 的最小正单位就是它），对数嵌入为

$$\ell(\varepsilon) = \big(\ln(1+\sqrt{2}),\, \ln\lvert 1-\sqrt{2}\rvert\big) = \big(\ln(1+\sqrt{2}),\, -\ln(1+\sqrt{2})\big).$$

删去任意一行并取绝对值得 $R_K = \ln(1+\sqrt{2}) \approx 0.8813735870$。

- $s=0$ 公式预测：$\zeta_K(0) = 0$，且 $\zeta_K'(0) = -\dfrac{1 \cdot \ln(1+\sqrt{2})}{2} = -\dfrac{1}{2}\ln(1+\sqrt{2}) \approx -0.4406867935$。
- 分解独立核对：$\zeta_K(s) = \zeta(s) L(s, \chi_8)$，其中 $\chi_8(n) = \left(\frac{8}{n}\right)$ 是模 $8$ 的本原偶特征（$\chi_8(1)=\chi_8(7)=1$，$\chi_8(3)=\chi_8(5)=-1$）。检查 $L(0, \chi_8) = -\frac{1}{8}(1 - 3 - 5 + 7) = 0$，确为一阶零点！由偶特征函数方程 $\left(\frac{8}{\pi}\right)^{s/2}\Gamma\!\left(\frac{s}{2}\right)L(s,\chi_8) = \left(\frac{8}{\pi}\right)^{(1-s)/2}\Gamma\!\left(\frac{1-s}{2}\right)L(1-s,\chi_8)$ 在 $s\to 0$ 取主部得 $2L'(0,\chi_8) = \sqrt{8}\,L(1,\chi_8)$。而 $s=1$ 公式给出 $L(1, \chi_8) = \operatorname{Res}_{s=1}\zeta_K(s) = \dfrac{2^2 \ln(1+\sqrt{2})}{2\sqrt{8}} = \dfrac{\ln(1+\sqrt{2})}{\sqrt{2}} \approx 0.6232252401$，代回得 $L'(0, \chi_8) = \ln(1+\sqrt{2})$，从而 $\zeta_K'(0) = \zeta(0)\,L'(0, \chi_8) = -\dfrac{1}{2}\ln(1+\sqrt{2})$，精确一致！

---

## 3. 1 维主角：Mordell–Weil 定理

现在把舞台从 $0$ 维的数域单位群升级到 $1$ 维的**椭圆曲线** $E/\mathbb{Q}$（见[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)）：它在仿射平面中由光滑的 Weierstrass 方程给出（加一个无穷远点 $O$ 作为加法单位元），且 $\mathbb{Q}$-有理点集 $E(\mathbb{Q})$ 通过“割线-切线法”构成一个阿贝尔群。

### 3.1 定理陈述与 Mazur 挠群分类

**定理 3.1（Mordell 1922；Weil 1928）**：对 $\mathbb{Q}$（以及任意数域 $K$）上的任意椭圆曲线 $E$，其有理点群 $E(\mathbb{Q})$ 是**有限生成阿贝尔群**，即存在唯一非负整数 $r \ge 0$ 与有限群 $E(\mathbb{Q})_{\mathrm{tors}}$，使得

$$\boxed{\;E(\mathbb{Q}) \cong \mathbb{Z}^r \oplus E(\mathbb{Q})_{\mathrm{tors}}.\;}$$

这里 $r = \operatorname{rank} E(\mathbb{Q})$ 称为 $E$ 的**代数秩**（algebraic rank），对应 Dirichlet 单位定理里的 $r_1 + r_2 - 1$；有限群 $E(\mathbb{Q})_{\mathrm{tors}}$ 对应单位根群 $\mu(K)$。但与数域单位定理的本质差异在于：**$r_1+r_2-1$ 一眼就能读出，而椭圆曲线的秩 $r$ 极其神秘，甚至迄今不知道 $r$ 在全体 $E/\mathbb{Q}$ 上是否有上界！**

关于挠群部分，**Mazur 定理（1977）**给出了完整的 15 种分类：对任何 $E/\mathbb{Q}$，$E(\mathbb{Q})_{\mathrm{tors}}$ 必同构于以下 15 个有限群之一：

- 循环群 $\mathbb{Z}/n\mathbb{Z}$，其中 $1 \le n \le 10$ 或 $n = 12$；
- 直和群 $\mathbb{Z}/2\mathbb{Z} \oplus \mathbb{Z}/2m\mathbb{Z}$，其中 $1 \le m \le 4$。

Mordell–Weil 定理的证明分为清晰的两步，完美演示了算术几何中“上同调 + 高度”的经典合奏。

### 3.2 第一步：弱 Mordell–Weil 定理（Kummer 与 Selmer 有限性）

**定理 3.2（弱 Mordell–Weil 定理）**：对任意整数 $m \ge 2$，商群 $E(\mathbb{Q}) / mE(\mathbb{Q})$ 是**有限群**。

证明骨架直接承接[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)的 Galois 上同调机器。在 $\overline{\mathbb{Q}}$ 上，乘 $m$ 映射 $[m]\colon E(\overline{\mathbb{Q}}) \to E(\overline{\mathbb{Q}})$ 是满射，核为 $m$-挠群 $E[m] \cong (\mathbb{Z}/m\mathbb{Z})^2$，故有 $G_{\mathbb{Q}}$-模的 Kummer 短正合列：

$$0 \longrightarrow E[m] \longrightarrow E(\overline{\mathbb{Q}}) \xrightarrow{\;[m]\;} E(\overline{\mathbb{Q}}) \longrightarrow 0.$$

取 $G_{\mathbb{Q}}$-上同调长正合列开头，得到单射连接同态 $\delta$（称为 **Kummer 嵌入**）：

$$0 \longrightarrow E(\mathbb{Q}) / mE(\mathbb{Q}) \xrightarrow{\;\delta\;} H^1(G_{\mathbb{Q}}, E[m]) \longrightarrow H^1(G_{\mathbb{Q}}, E(\overline{\mathbb{Q}}))[m] \longrightarrow 0.$$

其中 $\delta(P) = [\sigma \mapsto \sigma(Q) - Q]$，这里 $Q \in E(\overline{\mathbb{Q}})$ 满足 $mQ = P$。

整个 $H^1(G_{\mathbb{Q}}, E[m])$ 是**无限群**（因为域扩张可以在任意多素数处分歧）。妙处在于：如果 $P \in E(\mathbb{Q})$ 是全局有理点，那么把上述正合列限制到任意地方素点 $v$ 的分解群 $G_{\mathbb{Q}_v}$ 上，局部连接同态 $\delta_v(P)$ 必落在 $\operatorname{im}\delta_v \subseteq H^1(G_{\mathbb{Q}_v}, E[m])$ 中！因此 $\delta(E(\mathbb{Q})/mE(\mathbb{Q}))$ 必定落入 **$m$-Selmer 群**：

$$\operatorname{Sel}^{(m)}(E/\mathbb{Q}) := \ker\!\left(H^1(G_{\mathbb{Q}}, E[m]) \longrightarrow \prod_v H^1(G_{\mathbb{Q}_v}, E(\overline{\mathbb{Q}}_v))[m]\right).$$

对任何在集合 $S := \{p \colon p \mid m \text{ 或 } E \text{ 在 } p \text{ 处坏约化}\} \cup \{\infty\}$ 之外的素数 $p$，$E$ 在 $p$ 处有好约化且 $p \nmid m$，从而对任意 $P \in E(\mathbb{Q}_p)$，求解 $mQ = P$ 生成的局部扩域在 $p$ 处**不分歧**！这意味着 $\operatorname{Sel}^{(m)}(E/\mathbb{Q})$ 完全包含在“仅在有限集合 $S$ 处分歧”的子群 $H^1(G_{\mathbb{Q}, S}, E[m])$ 中。再由代数数论的 **Hermite–Minkowski 定理**（固定次数与有限分歧素数集合的数域只有有限多个），可证 $H^1(G_{\mathbb{Q}, S}, E[m])$ 有限（进而 $\operatorname{Sel}^{(m)}(E/\mathbb{Q})$ 有限），从而其子群 $E(\mathbb{Q})/mE(\mathbb{Q})$ 必为有限群！

> **注记**：这里 $m=2$ 在实操中最直观——若 $E\colon y^2 = (x-e_1)(x-e_2)(x-e_3)$ 的三个根都在 $\mathbb{Q}$ 里，那么 $E[2]\cong (\mathbb{Z}/2\mathbb{Z})^2$ 是平凡 $G_{\mathbb{Q}}$-模，$H^1(G_{\mathbb{Q}, S}, \mathbb{Z}/2\mathbb{Z}) \cong \mathbb{Q}(S, 2)$ 正是由 $-1$ 与 $S$ 中有限个素数生成的有限乘法群（每个素数指数取 $0$ 或 $1$），其有限性一目了然。

### 3.3 第二步：Néron–Tate 典范高度与无穷递降

弱 Mordell–Weil 定理只说明商群 $E(\mathbb{Q})/2E(\mathbb{Q})$ 有限，并不能直接推出 $E(\mathbb{Q})$ 有限生成（例如 $\mathbb{Q}$ 就满足 $\mathbb{Q}/2\mathbb{Q} = 0$ 却不是有限生成的！）。排除 $\mathbb{Q}$ 这种无限可除群的工具是**高度函数**——它测量有理点的“算术复杂度”。

对于有理数 $x = u/v$（$\gcd(u,v)=1$），定义**素朴高度**：

$$h(x) := \ln\max(\lvert u\rvert, \lvert v\rvert) \ge 0.$$

对椭圆曲线上的点 $P = (x, y) \in E(\mathbb{Q})$，简记 $h_x(P) := h(x)$（并令 $h_x(O) := 0$）。它有两个基本性质：
1. **Northcott 有限性**：对任意常数 $B \gt 0$，集合 $\{P \in E(\mathbb{Q}) \colon h_x(P) \le B\}$ 是**有限集**（因为分子分母界定后的有理数只有有限个，每个 $x$ 最多对应两个 $y$）。
2. **近似二次性**：利用群律的显式多项式表达式，可证明存在仅依赖于 $E$ 的常数 $C_1, C_2 \ge 0$，使得对一切 $P, Q \in E(\mathbb{Q})$ 有：
   - 近似平行四边形法则：$\lvert h_x(P+Q) + h_x(P-Q) - 2h_x(P) - 2h_x(Q)\rvert \le C_1$；
   - 倍增误差：$\lvert h_x(2P) - 4h_x(P)\rvert \le C_2$。

为了消除讨厌的误差常数 $C_1, C_2$，Tate 发明了一个极其优雅的“重整化”极限——**Néron–Tate 典范高度（canonical height）**：

$$\hat{h}(P) := \lim_{n\to\infty} \frac{h_x(2^n P)}{4^n}.$$

由倍增误差不等式，序列 $4^{-n} h_x(2^n P)$ 是 Cauchy 列：

$$\left\lvert \frac{h_x(2^{n+1}P)}{4^{n+1}} - \frac{h_x(2^n P)}{4^n} \right\rvert \le \frac{C_2}{4^{n+1}},$$

因此极限一定存在，且满足 $\lvert \hat{h}(P) - h_x(P)\rvert \le C_2 / 3$！由此继承以下黄金性质：

**1.** **精确二次型与平行四边形法则**：$\hat{h}(P+Q) + \hat{h}(P-Q) = 2\hat{h}(P) + 2\hat{h}(Q)$，且对任意整数 $m \in \mathbb{Z}$ 有 $\hat{h}(mP) = m^2 \hat{h}(P)$。

**2.** **半正定与挠点判别**：$\hat{h}(P) \ge 0$，且 $\hat{h}(P) = 0 \iff P \in E(\mathbb{Q})_{\mathrm{tors}}$（因为若 $\hat{h}(P)=0$，则所有 $mP$ 满足 $h_x(mP) \le C_2/3$，由 Northcott 有限性知 $\{mP\}$ 是有限集，故 $P$ 阶有限）。

**3.** **Northcott 有限性**：对任何 $B \gt 0$，集合 $\{P \in E(\mathbb{Q}) \colon \hat{h}(P) \le B\}$ 是**有限集**。

**4.** **Néron–Tate 高度配对**：极化得到 $E(\mathbb{Q})$ 上的双线性对称配对：

$$\langle P, Q\rangle_{\mathrm{NT}} := \frac{1}{2}\big(\hat{h}(P+Q) - \hat{h}(P) - \hat{h}(Q)\big),$$

它在 $E(\mathbb{Q}) \otimes_{\mathbb{Z}} \mathbb{R} \cong \mathbb{R}^r$ 上是**正定内积**！（注：部分教材如 Silverman 省去因子 $\frac{1}{2}$ 或以 $\frac{1}{2}h_x$ 定义 $\hat{h}$，使用调节子 $R_E$ 时必须核对约定，本文采用满足 $\langle P, P\rangle_{\mathrm{NT}} = \hat{h}(P) = \lim 4^{-n} h_x(2^n P)$ 的标准 LMFDB/BSD 约定，其中注意**在 BSD 公式里**若以 $\hat{h}_{\mathrm{BSD}}(P) = \frac{1}{2}\lim 4^{-n}h_x(2^n P)$（针对 $x$-坐标高度）还是 $\lim 4^{-n}h_x(2^n P)$ 会差一个 $2^r$ 因子——下文第 5.3 节会明确写出与 LMFDB 一致的标准规范化！）

现在我们只需 5 行就能完成**无穷递降引理**的证明：

设 $Q_1, \dots, Q_t$ 是有限商群 $E(\mathbb{Q})/2E(\mathbb{Q})$ 的一组完整代表元。令 $M := \max_{1\le i\le t} \hat{h}(Q_i)$，并取有限生成子群

$$G := \big\langle \{P \in E(\mathbb{Q}) \colon \hat{h}(P) \le M\} \big\rangle.$$

（由 Northcott 有限性，$G$ 确由有限个点生成，且包含所有 $Q_i$。）我们声称 $G = E(\mathbb{Q})$。反设 $E(\mathbb{Q}) \setminus G \neq \varnothing$，由 Northcott 有限性在 $\hat{h}(P)$ 最小的区域里可挑出一个点 $P \in E(\mathbb{Q}) \setminus G$ 使 $\hat{h}(P)$ 取极小值。必有 $\hat{h}(P) \gt M$。按 $Q_i$ 选代表元使 $P - Q_i = 2P_1$（$P_1 \in E(\mathbb{Q})$）。显然 $P_1 \notin G$（否则 $P = 2P_1 + Q_i \in G$）。现在用平行四边形法则估计 $\hat{h}(P_1)$：

$$4\hat{h}(P_1) = \hat{h}(P - Q_i) \le \hat{h}(P - Q_i) + \hat{h}(P + Q_i) = 2\hat{h}(P) + 2\hat{h}(Q_i) \le 2\hat{h}(P) + 2M \lt 4\hat{h}(P).$$

故 $\hat{h}(P_1) \lt \hat{h}(P)$，与 $P$ 在 $E(\mathbb{Q}) \setminus G$ 中高度极小矛盾！因此 $E(\mathbb{Q}) = G$ 是有限生成群。证毕！

---

## 4. Shafarevich–Tate 群与局部-全局障碍

回顾第 3.2 节的 Kummer 短正合列与 Selmer 群定义。对比二者，自然产生一个衡量“局部有解但未必全局有解”的神秘商群——**Shafarevich–Tate 群**（读作 Sha，记作西里尔大写字母 $\text{Ш}$）。

### 4.1 主齐性空间与 $\text{Ш}(E/\mathbb{Q})$ 的定义

对任意地方素点 $v \in \{\infty, 2, 3, 5, \dots\}$，限制映射 $H^1(G_{\mathbb{Q}}, E(\overline{\mathbb{Q}})) \to H^1(G_{\mathbb{Q}_v}, E(\overline{\mathbb{Q}}_v))$ 收集到一起，其核定义为 **Shafarevich–Tate 群**：

$$\boxed{\;\text{Ш}(E/\mathbb{Q}) := \ker\!\left(H^1(G_{\mathbb{Q}}, E(\overline{\mathbb{Q}})) \longrightarrow \prod_v H^1(G_{\mathbb{Q}_v}, E(\overline{\mathbb{Q}}_v))\right).\;}$$

它有什么鲜活的几何意义？
- **Weil–Châtelet 群 $H^1(G_{\mathbb{Q}}, E(\overline{\mathbb{Q}}))$** 分类了 $E$ 在 $\mathbb{Q}$ 上的全体**主齐性空间（torsors，也叫 twists）**——即光滑亏格 $1$ 曲线 $C/\mathbb{Q}$，配备一个 $E$ 对 $C$ 的简单传递作用（粗略说，就是在 $\overline{\mathbb{Q}}$ 上同构于 $E$、但在 $\mathbb{Q}$ 上“忘了哪个点是原点 $O$”的曲线）。
- 类 $[C] \in H^1(G_{\mathbb{Q}}, E(\overline{\mathbb{Q}}))$ 为**零**，当且仅当 $C$ 拥有一个 **$\mathbb{Q}$-有理点** $C(\mathbb{Q}) \neq \varnothing$（一旦选定一个有理点作为原点，$C$ 就立刻与 $E$ 在 $\mathbb{Q}$ 上同构）。
- 因此，非零元 $[C] \in \text{Ш}(E/\mathbb{Q})$ 正好对应这样一类“幽灵曲线”：**它在 $\mathbb{R}$ 上以及每一个 $p$-进数域 $\mathbb{Q}_p$ 上都有点（$C(\mathbb{Q}_v) \neq \varnothing$ 对所有 $v$），却唯独在全局 $\mathbb{Q}$ 上无点（$C(\mathbb{Q}) = \varnothing$）！**

换言之，二次型上的 Hasse–Minkowski 局部-全局原理在亏格 $1$ 的三次曲线上失效了，而 $\text{Ш}(E/\mathbb{Q})$ 就是这一失效的精确度量衡。

### 4.2 经典反例：Selmer 三次曲线

1951 年，Ernst Selmer 发现了史上最著名的 Hasse 原理反例——射影平面中的光滑三次曲线：

$$C\colon\; 3x^3 + 4y^3 + 5z^3 = 0.$$

- **局部处处有解**：在 $\mathbb{R}$ 上显见有解（如 $(1, 1, -(7/5)^{1/3})$）；在模 $2, 3, 5, 7$ 下易验证有本原解（例如模 $2$ 取 $(0,1,0)$，模 $3$ 取 $(0,1,1)$，模 $5$ 取 $(0,0,1)$，模 $7$ 取 $(1,1,0)$），以及模 $9, 25, 27$ 下亦有本原解（如 $(0,1,1) \bmod 9$，$(1,2,2) \bmod 25$，$(0,1,4) \bmod 27$），利用 Hensel 引理与 Hasse–Weil 界（对大素数 $p$ 必有光滑 $\mathbb{F}_p$-点）可知 $C(\mathbb{Q}_p) \neq \varnothing$ 对**一切素数 $p$** 成立！
- **全局无解**：Selmer 用三次数域 $\mathbb{Q}(\sqrt[3]{6})$ 上的理想分解与互反律证明 $C(\mathbb{Q}) = \varnothing$（没有非平凡整数解）。

这条曲线 $C$ 正是它的雅可比椭圆曲线 $E = \operatorname{Jac}(C)\colon x^3 + y^3 + 60z^3 = 0$（最小模型导子 $N = 24300$，记号中常简作 $X^3 + Y^3 = 60$）的一个非平凡主齐性空间，而且它在 $\text{Ш}(E/\mathbb{Q})$ 中的阶为 $3$！

### 4.3 基本短正合列：Mordell–Weil、Selmer 与 $\text{Ш}$

将 Kummer 正合列与 $\operatorname{Sel}^{(m)}$、$\text{Ш}$ 的定义拼接，立刻得到算术几何中最核心的一条短正合列：

$$\boxed{\;0 \longrightarrow E(\mathbb{Q})/mE(\mathbb{Q}) \longrightarrow \operatorname{Sel}^{(m)}(E/\mathbb{Q}) \longrightarrow \text{Ш}(E/\mathbb{Q})[m] \longrightarrow 0.\;}$$

它道出了计算椭圆曲线秩的根本困难：**我们能通过有限计算（局部条件筛选）算出中间的 $\operatorname{Sel}^{(m)}(E/\mathbb{Q})$，但要从中剥离出真正的有理点 $E(\mathbb{Q})/mE(\mathbb{Q})$，就必须理解右边的障碍群 $\text{Ш}(E/\mathbb{Q})[m]$！**

由 Cassels–Tate 交错配对（$\text{Ш}$ 上一个非退化的反对称双线性配对），只要 $\text{Ш}(E/\mathbb{Q})$ 是**有限群**，它的阶 $\lvert\text{Ш}(E/\mathbb{Q})\rvert$ 就必定是一个**完全平方数**（$1, 4, 9, 16, \dots$）！可惜迄今为止，对一般的椭圆曲线 $E/\mathbb{Q}$，人们甚至还未证明 $\text{Ш}(E/\mathbb{Q})$ 一定是有限的。

---

## 5. Birch 与 Swinnerton-Dyer（BSD）猜想

1960 年代初，Bryan Birch 和 Peter Swinnerton-Dyer 在剑桥的 EDSAC 计算机上统计大批椭圆曲线在模 $p$ 下的点数 $N_p = \#E(\mathbb{F}_p)$。朴素的启发式想法是：如果 $E(\mathbb{Q})$ 有很多有理点，它们约化到模 $p$ 后应当让 $N_p/p$ 系统性地略大于 $1$！因此他们考察了部分乘积

$$\prod_{p \le X} \frac{N_p}{p} \sim C\,(\ln X)^r \qquad (X \to \infty).$$

注意到 $L(E, s)$ 在好约化素数处的欧拉因子恰为 $(1 - a_p p^{-s} + p^{1-2s})^{-1}$，而在 $s=1$ 处它的倒数恰好就是 $1 - \frac{a_p}{p} + \frac{1}{p} = \frac{p + 1 - a_p}{p} = \frac{N_p}{p}$！于是“乘积像 $(\ln X)^r$ 那样发散”翻译到 $L$-函数上，就变成了“$L(E, s)$ 在 $s=1$ 处有一个 $r$ 阶零点”！

### 5.1 从模性定理到中心点 $s=1$

回忆[代数几何第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)的 Hasse–Weil $L$-函数：对 $\mathbb{Q}$ 上的椭圆曲线 $E$（取全局最小 Weierstrass 模型，导子为 $N$），定义

$$L(E, s) := \prod_{p \nmid N} \frac{1}{1 - a_p p^{-s} + p^{1-2s}} \prod_{p \mid N} \frac{1}{1 - a_p p^{-s}},$$

其中好素数 $a_p = p + 1 - \#E(\mathbb{F}_p)$，坏素数 $a_p = +1$（分裂乘性）、$-1$（非分裂乘性）或 $0$（加性约化）。由 Hasse 界 $\lvert a_p\rvert \le 2\sqrt{p}$，该欧拉乘积仅在 $\operatorname{Re} s \gt \frac{3}{2}$ 处绝对收敛！若不能延拓到 $s=1$，BSD 猜想甚至无从陈述。

**模性定理**（Wiles 1995；Taylor–Wiles 1995；Breuil–Conrad–Diamond–Taylor 2001，见[第 7 章](./07-modular-forms-and-modularity.md)）一举解决了这个问题：每条 $E/\mathbb{Q}$ 都对应一个权 $2$、水平 $N$ 的归一化 Hecke 尖点新形式 $f(\tau) = \sum_{n=1}^\infty a_n q^n \in S_2^{\mathrm{new}}(\Gamma_0(N))$，使得 $L(E, s) = L(f, s)$。由此 $L(E, s)$ 解析延拓为**全复平面上的整函数**，且完备化函数满足函数方程：

$$\Lambda(E, s) := \left(\frac{\sqrt{N}}{2\pi}\right)^s \Gamma(s)\, L(E, s) = w_E\,\Lambda(E, 2 - s) \qquad (w_E \in \{+1, -1\}).$$

对称轴恰好是 $\operatorname{Re} s = 1$，中心点正是 $s = 1$！全局根数 $w_E = \pm 1$ 直接决定了**解析秩的奇偶性**：$w_E = +1 \implies \operatorname{ord}_{s=1}L(E,s)$ 为偶数；$w_E = -1 \implies$ 为奇数（特别地 $L(E,1) = 0$）。

### 5.2 完整陈述：秩公式与首项系数公式

**猜想 5.1（Birch–Swinnerton-Dyer，弱形式 / 秩公式）**：设 $E/\mathbb{Q}$ 是椭圆曲线，其 $L$-函数在中心点 $s=1$ 处的零点阶数（**解析秩**）等于其有理点群的自由秩（**代数秩**）：

$$\boxed{\;\operatorname{ord}_{s=1} L(E, s) = \operatorname{rank} E(\mathbb{Q}) = r.\;}$$

**猜想 5.2（Birch–Swinnerton-Dyer，强形式 / 首项系数公式）**：$\text{Ш}(E/\mathbb{Q})$ 是有限群，且 $L(E, s)$ 在 $s=1$ 处的泰勒展开首项系数满足

$$\boxed{\;\frac{L^{(r)}(E, 1)}{r!} = \frac{\Omega_E \cdot \lvert\text{Ш}(E/\mathbb{Q})\rvert \cdot R_E \cdot \prod_{p} c_p}{\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2}.\;}$$

### 5.3 六大不变量逐项拆解

式中的每一项都有明确的几何与算术身份，且**依赖且仅依赖于全局最小 Weierstrass 模型**的选取（单项会随同源改变，但整体乘积保持平衡）：

**1. 实周期 $\Omega_E$**：在全局最小 Weierstrass 模型 $y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6$ 上，不变微分形式为 $\omega = \dfrac{\mathrm{d}x}{2y + a_1 x + a_3}$。实周期定义为在整个实轨迹上积分：

$$\Omega_E := \int_{E(\mathbb{R})} \lvert\omega\rvert.$$

> **注记（两连通分支陷阱！）**：$E(\mathbb{R})$ 在实拓扑下要么同胚于一个圆周 $S^1$（三次右端只有 $1$ 个实根），要么同胚于两个圆周 $S^1 \sqcup S^1$（有 $3$ 个实根：一个无界分支和一个有界卵形分支）。**$\Omega_E$ 必须对 $E(\mathbb{R})$ 的全部连通分支积分**！很多教材定义 $\Omega_E^+ = \int_{E(\mathbb{R})^0}\lvert\omega\rvert$ 为中性分支周期，此时在 BSD 公式里必须写成 $c_\infty \Omega_E^+$（其中 $c_\infty = [E(\mathbb{R})\colon E(\mathbb{R})^0] \in \{1, 2\}$ 是实 Tamagawa 数），二者完全等价：$\Omega_E = c_\infty \Omega_E^+$。

**2. Néron–Tate 调节子 $R_E$**：取 $E(\mathbb{Q})/E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}^r$ 的一组基 $P_1, \dots, P_r$，定义

$$R_E := \det\!\Big(\langle P_i, P_j\rangle_{\mathrm{NT}}\Big)_{1\le i,j\le r},$$

其中 $\langle P, Q\rangle_{\mathrm{NT}} = \frac{1}{2}\big(\hat{h}(P+Q) - \hat{h}(P) - \hat{h}(Q)\big)$，且这里典范高度采用与 BSD 规范化一致的**标准高度** $\hat{h}(P) = \lim_{n\to\infty} 4^{-n} h(x(2^n P))$（注意：部分文献记 $h_{\mathrm{deg}}(P) = \frac{1}{2} h_x(P)$ 并把 $\langle P,P\rangle_{\mathrm{BSD}} = 2 h_{\mathrm{deg}}(P) = \hat{h}(P)$，恰好与本文约定一致！）。当 $r = 0$ 时约定空行列式 $R_E := 1$。注意 $R_E$ 就是格 $E(\mathbb{Q})/E(\mathbb{Q})_{\mathrm{tors}}$ 在内积空间里的 **Gram 行列式**，即基本平行多面体体积的平方（对比数域中 $R_K$ 是体积本身，这里对应 $1$ 维曲线自对偶带来的二次结构）。

**3. Shafarevich–Tate 群阶 $\lvert\text{Ш}(E/\mathbb{Q})\rvert$**：猜想它是有限完全平方数；从某种角度看，BSD 公式把“不可直接计算的幽灵障碍 $\lvert\text{Ш}\rvert$”翻译成了其它可计算量之比。

**4. 局部 Tamagawa 数 $c_p$**：对每个素数 $p$，记 $E^0(\mathbb{Q}_p) \subseteq E(\mathbb{Q}_p)$ 为模 $p$ 约化后落在**光滑部分** $E_{\mathrm{ns}}(\mathbb{F}_p)$ 中的有理点子群（具有有限指数），定义

$$c_p := [E(\mathbb{Q}_p)\colon E^0(\mathbb{Q}_p)].$$

若 $p$ 是**好约化素数**，则 $E(\mathbb{Q}_p) = E^0(\mathbb{Q}_p)$，故 $c_p = 1$——因此 $\prod_p c_p$ 实际上只是对**有限个坏素数**的乘积！在 Kodaira–Tate 分类中，对分裂乘性约化 $I_n$ 有 $c_p = n$，非分裂乘性约化 $I_n$ 有 $c_p = 1$（$n$ 奇）或 $2$（$n$ 偶），加性约化则 $c_p \in \{1,2,3,4\}$。

**5. 挠群阶的平方 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2$**：为什么分母出现平方而不是一次方？因为 BSD 本质上是一个关于 $E \times E^\vee$（自对偶阿贝尔簇）的 Tamagawa 数恒等式（详见[第 11 章](./11-bloch-kato-tamagawa-number-conjecture.md)）：$E(\mathbb{Q})_{\mathrm{tors}}$ 和对偶 $E^\vee(\mathbb{Q})_{\mathrm{tors}} \cong E(\mathbb{Q})_{\mathrm{tors}}$ 各贡献一个因子！

### 5.4 数值对账算例：`11a3`（最小模型 $y^2 + y = x^3 - x^2$）

取导体最小的椭圆曲线同源类 `11a` 中著名的曲线 **`11a3`**：

$$E\colon\; y^2 + y = x^3 - x^2 \qquad (a_1=0,\; a_2=-1,\; a_3=1,\; a_4=0,\; a_6=0).$$

我们来逐项硬核验算它的全部 7 个数！

**1. 判别式、极小性与导子**：直接代入 Tate 公式得 $b_2=-4, b_4=0, b_6=1, b_8=-1$，进而

$$c_4 = 16, \qquad c_6 = -152, \qquad \Delta = -11.$$

因为 $v_p(\Delta) \le 1 \lt 12$ 对所有素数 $p$ 成立，这个方程自动是**全局最小 Weierstrass 模型**！唯一坏素数是 $p = 11$，且 $v_{11}(\Delta) = 1$、$11 \nmid c_4$，故导子为 $N = 11$（在 $p=11$ 处为乘性约化）。

**2. 局部 Tamagawa 数 $c_{11}$**：把方程模 $11$ 约化，求偏导 $2y+1\equiv 0$、$3x^2-2x\equiv 0 \pmod{11}$ 得唯一奇异点 $(x,y) \equiv (8,5) \pmod{11}$（检验：$5^2+5=30\equiv 8$，$8^3-8^2=448\equiv 8$）。作平移 $x = X+8,\; y = Y+5 \pmod{11}$：

$$(Y+5)^2+(Y+5) - (X+8)^3+(X+8)^2 \equiv Y^2 - X^2 - X^3 \pmod{11}.$$

切锥为 $Y^2 - X^2 = (Y-X)(Y+X) \equiv 0 \pmod{11}$，两条切线斜率 $\pm 1$ 都落在 $\mathbb{F}_{11}$ 中！因此 $E$ 在 $p=11$ 处为**分裂乘性约化**，Kodaira 型为 $I_1$，从而

$$c_{11} = 1 \implies \prod_p c_p = 1.$$

**3. 挠群与秩**：直接用割线-切线公式计算 $P = (0, 0)$ 的倍点：

$$1P = (0,0), \quad 2P = (1,-1), \quad 3P = (1,0), \quad 4P = (0,-1), \quad 5P = O.$$

这表明 $P$ 阶为 $5$；结合下降法可证它就是全部有理点：$E(\mathbb{Q}) = \langle P\rangle \cong \mathbb{Z}/5\mathbb{Z}$。因此：

$$r = \operatorname{rank} E(\mathbb{Q}) = 0, \qquad R_E = 1, \qquad \lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert = 5.$$

（已知对 `11a3` 有 $\lvert\text{Ш}(E/\mathbb{Q})\rvert = 1$。）

**4. 实周期 $\Omega_E$**：配方得 $(y + \frac{1}{2})^2 = g(x) := x^3 - x^2 + \frac{1}{4}$。导数 $g'(x) = 3x^2 - 2x$ 在 $x=0$ 取极大值 $\frac{1}{4}\gt 0$，在 $x=\frac{2}{3}$ 取极小值 $\frac{11}{108}\gt 0$，故 $g(x)$ 只有**一个实根** $e_1 \approx -0.4196433776$！因此 $E(\mathbb{R})$ 只有 $1$ 个连通分支（$c_\infty = 1$），积分给出：

$$\Omega_E = \int_{E(\mathbb{R})} \left\lvert\frac{\mathrm{d}x}{2y+1}\right\rvert = 2\int_{e_1}^{\infty} \frac{\mathrm{d}x}{2\sqrt{x^3 - x^2 + \tfrac{1}{4}}} = \int_{e_1}^{\infty} \frac{\mathrm{d}x}{\sqrt{x^3 - x^2 + \tfrac{1}{4}}} \approx 6.3460465214.$$

**5. 中心 $L$-值 $L(E, 1)$**：整个 `11a` 同源类对应 $\Gamma_0(11)$ 上唯一的归一化权 $2$ 尖点新形式：

$$f(\tau) = q\prod_{n=1}^{\infty}(1 - q^n)^2(1 - q^{11n})^2 = q - 2q^2 - q^3 + 2q^4 + q^5 + 2q^6 - 2q^7 - 2q^9 - 2q^{10} + q^{11} + \cdots.$$

可逐素数核对点计数（例如 $p=2\colon \#E(\mathbb{F}_2)=5, a_2=-2$；$p=3\colon a_3=-1$；$p=5\colon a_5=1$；$p=7\colon a_7=-2$；$p=11$ 处光滑点 $\#E_{\mathrm{ns}}(\mathbb{F}_{11})=10$，分裂乘性故 $a_{11}=+1$）。利用函数方程（根数 $w_E = +1$）的快速收敛级数：

$$L(E, 1) = 2\sum_{n=1}^{\infty} \frac{a_n}{n}\,\exp\!\left(-\frac{2\pi n}{\sqrt{11}}\right) \approx 0.2538418609.$$

**6. 终极对账！** 比较 BSD 公式两端：

$$\text{左端} = \frac{L(E, 1)}{\Omega_E} \approx \frac{0.2538418609}{6.3460465214} = 0.0400000000 = \frac{1}{25},$$

$$\text{右端} = \frac{\lvert\text{Ш}\rvert \cdot R_E \cdot \prod_p c_p}{\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2} = \frac{1 \cdot 1 \cdot 1}{5^2} = \frac{1}{25}.$$

小数点后 12 位精确吻合！（这一有理值也早已被模符号方法严格证实！）

作为绝佳的对比，同源类里的 `11a1`（即模曲线 $X_0(11)$：$y^2+y = x^3 - x^2 - 10x - 20$，最小判别式 $\Delta = -11^5$）与 `11a3` 是 $5$-同源的，因此**共享同一个 $L$-函数**（$L(E,1)\approx 0.2538418609$ 不变），挠群仍为 $\mathbb{Z}/5\mathbb{Z}$，但它的坏素数局部结构变成了 $I_5$（$c_{11} = 5$），同时实周期精确缩小为 $5$ 分之一（$\Omega_{11a1} \approx 1.2692093043 = \frac{1}{5}\Omega_{11a3}$）——于是 $\frac{L(E,1)}{\Omega_{11a1}} = \frac{1}{5} = \frac{1\cdot 1\cdot 5}{5^2}$，BSD 公式在同源变换下严丝合缝地自我平衡！

### 5.5 跨维度总对照：Dirichlet（0 维）vs BSD（1 维）

| 结构要素 | 0 维：数域 $K$（解析类数公式） | 1 维：椭圆曲线 $E/\mathbb{Q}$（BSD 猜想） |
| --- | --- | --- |
| 算术 $L$-函数 | Dedekind $\zeta_K(s)$ | Hasse–Weil $L(E, s)$ |
| 关键中心点 | $s = 0$（对偶于 $s=1$） | $s = 1$（函数方程 $s \leftrightarrow 2-s$） |
| 自由阿贝尔群 | 单位群 $\mathcal{O}_K^\times / \mu(K) \cong \mathbb{Z}^{r_1+r_2-1}$ | 有理点群 $E(\mathbb{Q}) / E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}^r$ |
| 挠子群 | 单位根群 $\mu(K)$，阶 $w_K$ | 挠点群 $E(\mathbb{Q})_{\mathrm{tors}}$，阶出现在分母平方 |
| 零点阶数 | $\operatorname{ord}_{s=0}\zeta_K(s) = r_1 + r_2 - 1$ | $\operatorname{ord}_{s=1} L(E, s) = r$ |
| 调节子 | 对数嵌入格体积 $R_K$ | Néron–Tate 高度 Gram 行列式 $R_E$ |
| 阿基米德周期 | 已在 $s=0$ 版消去（$s=1$ 版为 $2^{r_1}(2\pi)^{r_2}/\sqrt{\lvert D_K\rvert}$） | 实周期 $\Omega_E = \int_{E(\mathbb{R})}\lvert\omega\rvert$ |
| 有限/障碍群 | 理想类群 $\operatorname{Cl}(K)$，阶 $h_K$（已知有限） | Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$（猜想有限） |
| 坏素数局部修正 | 无（已收入 $\mathcal{O}_K$ 的 $\sqrt{\lvert D_K\rvert}$ 中） | 局部 Tamagawa 乘积 $\prod_p c_p$ |
| 统一框架 | $h^0(\operatorname{Spec} K)$ 的 Tamagawa 数 | $h^1(E)(1)$ 的 [Bloch–Kato 猜想](./11-bloch-kato-tamagawa-number-conjecture.md) |

---

## 6. 研究进展与当前格局

BSD 猜想作为千禧年七大难题之一，半个多世纪以来诞生了无数现代数论的核心工具：

- **Coates–Wiles (1977)**：利用椭圆单位与 Iwasawa 理论证明，对具有复乘（CM）的椭圆曲线 $E/\mathbb{Q}$，若 $L(E, 1) \neq 0$，则 $E(\mathbb{Q})$ 有限（秩公式在 $r_{\mathrm{an}}=0$ 的 CM 情形）。
- **Gross–Zagier (1986)**：建立了震古烁今的 **Gross–Zagier 公式**——将一阶导数 $L'(E, 1)$ 与模曲线上 **Heegner 点** $P_K$ 的典范高度 $\hat{h}(P_K)$ 精确关联。
- **Kolyvagin (1988–1990)**：发明 **Euler 系统**（见[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)），用一族相容的 Heegner 点上同调类压低 Selmer 群规模。结合 Gross–Zagier 与模性定理，彻底证明了：**只要椭圆曲线的解析秩 $r_{\mathrm{an}} \le 1$，BSD 秩公式成立，且 $\text{Ш}(E/\mathbb{Q})$ 是有限群！**（此外 Skinner–Urban 与 Zhang 等人在 $p$-进主猜想方向推进了强形式首项公式的诸多 $p$-部分。）
- **Bhargava–Shankar (2010–2015)**：通过数的几何统计平均 Selmer 群阶（证明平均 $\lvert\operatorname{Sel}^{(2)}\rvert = 3$、$\lvert\operatorname{Sel}^{(3)}\rvert = 4$、$\lvert\operatorname{Sel}^{(5)}\rvert = 6$ 等），并结合 Kolyvagin/Skinner 等人的工作，证明**在全体按高度排序的 $\mathbb{Q}$ 上椭圆曲线中，有正比例（超过 $66\%$）满足完整的 BSD 秩公式！**（这使人们得以在统计意义上确认绝大多数椭圆曲线的解析秩与代数秩确实都是 $0$ 或 $1$。）
- **关于 2026 年末形式化手稿的客观注记**：正如 John Baez 在 *Post-Millennium Problem 2* 中提及，2026 年 12 月 19 日 OpenAI 发布了一份长达 896 页的 Lean 形式化手稿，宣称证明了 $\mathbb{Q}$ 上全部椭圆曲线的 BSD **秩公式**（未包含首项系数公式与 $\text{Ш}$ 的普遍有限性）。目前已有独立检验确认其 Lean 文件可以通过编译器检查，但该手稿**尚未经过数学界正式的同行审稿**（形式化验证与对“定义及陈述本身无漏洞且逻辑忠实于目标猜想”的社区审阅仍在进行中）。

---

## 7. 小结

- **0 维模板**：Dirichlet 单位定理给出 $\mathcal{O}_K^\times \cong \mu(K)\times\mathbb{Z}^{r_1+r_2-1}$；解析类数公式把 $s=0$ 处 $\zeta_K(s)$ 的零点阶数与首项系数精准翻译为代数不变量 $-\frac{h_K R_K}{w_K}$。
- **1 维有限生成性**：Mordell–Weil 定理 $E(\mathbb{Q})\cong \mathbb{Z}^r\oplus E(\mathbb{Q})_{\mathrm{tors}}$ 由“弱 Mordell–Weil（Kummer + Selmer + 有限分歧）”与“Néron–Tate 典范高度无穷递降”两步合奏完成。
- **局部-全局障碍**：$\text{Ш}(E/\mathbb{Q})$ 收集了所有处处局部有解却全局无解的主齐性空间（如 Selmer 曲线 $3x^3+4y^3+5z^3=0$），正好卡在 $E(\mathbb{Q})/mE(\mathbb{Q})$ 与 $\operatorname{Sel}^{(m)}(E/\mathbb{Q})$ 之间。
- **BSD 猜想**：依托模性定理把 $L(E,s)$ 延拓到中心点 $s=1$，秩公式断言 $\operatorname{ord}_{s=1}L(E,s)=r$，首项系数公式把 $L^{(r)}(E,1)/r!$ 写成 $\Omega_E \lvert\text{Ш}\rvert R_E \prod_p c_p / \lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert^2$；在 `11a3` 上两边都精确等于 $\frac{1}{25}\Omega_E$。
- **通向下一章**：数域的 $s=0$ 与椭圆曲线的 $s=1$，都只是更宏大的**动机 $L$-函数**特殊值理论的冰山一角——下一章我们将迈向 [Bloch–Kato 玉河数猜想](./11-bloch-kato-tamagawa-number-conjecture.md)与[代数几何第 8 章 Beilinson 猜想](../../algebraic-geometry/docs/08-motivic-cohomology-beilinson-conjectures.md)。

---

## 自检问题

**1.** 已知实二次域 $K = \mathbb{Q}(\sqrt{5})$ 的代数整数环为 $\mathcal{O}_K = \mathbb{Z}\!\left[\frac{1+\sqrt{5}}{2}\right]$，它是欧几里得整环（$h_K = 1$），判别式 $D_K = 5$，基本单位为黄金分割 $\phi = \frac{1+\sqrt{5}}{2}$。请同时写出 $\zeta_K(s)$ 在 $s=0$ 处的零点阶数、$\zeta_K^*(0)$ 以及 $\operatorname{Res}_{s=1}\zeta_K(s)$，并验证函数方程在它们之间成立。

<details markdown="1"><summary>点击显示答案</summary>

$K = \mathbb{Q}(\sqrt{5})$ 有两个实嵌入 $\sigma_1(\sqrt{5}) = \sqrt{5}$ 和 $\sigma_2(\sqrt{5}) = -\sqrt{5}$，故 $(r_1, r_2) = (2, 0)$，单位根群只有 $\{\pm 1\}$（$w_K = 2$）。

- 零点阶数：$r = r_1 + r_2 - 1 = 1$。
- 调节子：$\ell(\phi) = (\ln\phi, \ln\lvert\frac{1-\sqrt{5}}{2}\rvert) = (\ln\phi, -\ln\phi)$，删去一行取绝对值得 $R_K = \ln\phi = \ln\!\left(\frac{1+\sqrt{5}}{2}\right)$。
- $s=0$ 版解析类数公式：

$$\zeta_K'(0) = -\frac{h_K R_K}{w_K} = -\frac{1}{2}\ln\!\left(\frac{1+\sqrt{5}}{2}\right).$$

- $s=1$ 版解析类数公式：

$$\operatorname{Res}_{s=1}\zeta_K(s) = \frac{2^{r_1}(2\pi)^{r_2} h_K R_K}{w_K\sqrt{\lvert D_K\rvert}} = \frac{4 \cdot 1 \cdot \ln\phi}{2\sqrt{5}} = \frac{2}{\sqrt{5}}\ln\!\left(\frac{1+\sqrt{5}}{2}\right).$$

- 函数方程校验：$\zeta_K^*(0) = -\frac{\sqrt{\lvert D_K\rvert}}{2^{r_1}(2\pi)^{r_2}}\operatorname{Res}_{s=1}\zeta_K(s) = -\frac{\sqrt{5}}{4} \cdot \frac{2}{\sqrt{5}}\ln\phi = -\frac{1}{2}\ln\phi$，精确一致！

</details>

**2.** 在证明弱 Mordell–Weil 定理转化为 Mordell–Weil 定理的无穷递降步骤中，我们为什么不能只靠“$E(\mathbb{Q})/2E(\mathbb{Q})$ 有限”？请直接用 $\mathbb{Q}$ 本身作为反例说明，并指出 Néron–Tate 高度满足的哪两条核心性质破坏了反例。

<details markdown="1"><summary>点击显示答案</summary>

取阿贝尔群 $A = (\mathbb{Q}, +)$。因为任何有理数 $x$ 都可以写成 $x = 2\cdot(x/2)$，所以 $2\mathbb{Q} = \mathbb{Q}$，商群 $\mathbb{Q}/2\mathbb{Q} = 0$ 是有限群（甚至只有 $1$ 个元素）！但 $\mathbb{Q}$ 显然**不是**有限生成阿贝尔群（任意有限个有理数的分母最小公倍数 $D$ 会限制其整数线性组合只能是 $\frac{1}{D}\mathbb{Z}$ 的子集，永远生成不出 $\frac{1}{pD}$）。

在 $\mathbb{Q}$ 上尝试构造像 $\hat{h}(x)$ 一样的“高度”时，若取通常绝对值平方 $h(x) = x^2$，它满足二次性 $h(x/2) = \frac{1}{4}h(x)$，但**破坏了 Northcott 有限性**（$\{x\in\mathbb{Q}\colon x^2 \le 1\}$ 是无限集！）。反过来，若取素朴对数高度 $h_{\text{naive}}(u/v) = \ln\max(\lvert u\rvert, \lvert v\rvert)$，它满足 Northcott 有限性，但**破坏了倍增二次性**（例如 $x = 1/3$ 与 $2x = 2/3$ 高度几乎相等，$h(2x) \neq 4h(x)$！），导致无法通过除以 $2$ 严格把高度降下去。Néron–Tate 典范高度在 $E(\mathbb{Q})$ 上**同时**具备精确二次性（从而 $\hat{h}(P_1) \lt \hat{h}(P)$）与 Northcott 有限性（从而下降链必须在有限步终止于生成集 $G$）。

</details>

**3.** 设 $E$ 是一条定义在 $\mathbb{Q}$ 上的椭圆曲线。假设我们已经算得 $\lvert\operatorname{Sel}^{(2)}(E/\mathbb{Q})\rvert = 8$，并且知道 $E(\mathbb{Q})[2] \cong \mathbb{Z}/2\mathbb{Z}$。如果进一步确认 $\text{Ш}(E/\mathbb{Q})[2]$ 平凡，求 $E(\mathbb{Q})$ 的代数秩 $r$；如果只知道 $\text{Ш}(E/\mathbb{Q})$ 有限且 $\text{Ш}(E/\mathbb{Q})[2] \neq 0$，那么 $r$ 有哪些可能值？

<details markdown="1"><summary>点击显示答案</summary>

利用基本短正合列（取 $m=2$）：

$$0 \longrightarrow E(\mathbb{Q})/2E(\mathbb{Q}) \longrightarrow \operatorname{Sel}^{(2)}(E/\mathbb{Q}) \longrightarrow \text{Ш}(E/\mathbb{Q})[2] \longrightarrow 0.$$

因为 $E(\mathbb{Q}) \cong \mathbb{Z}^r \oplus E(\mathbb{Q})_{\mathrm{tors}}$，且对任何有限阿贝尔群 $T$ 都有 $\lvert T/2T\rvert = \lvert T[2]\rvert$，所以

$$\lvert E(\mathbb{Q})/2E(\mathbb{Q})\rvert = 2^r \cdot \lvert E(\mathbb{Q})[2]\rvert = 2^{r+1}.$$

代入短正合列取阶得：

$$2^{r+1} \cdot \lvert\text{Ш}(E/\mathbb{Q})[2]\rvert = \lvert\operatorname{Sel}^{(2)}(E/\mathbb{Q})\rvert = 8 = 2^3.$$

- **情形 A**：若 $\text{Ш}(E/\mathbb{Q})[2] = 0$（阶为 $1$），则 $2^{r+1} = 2^3 \implies r = 2$。
- **情形 B**：若 $\text{Ш}(E/\mathbb{Q})$ 有限，由 Cassels–Tate 配对可知 $\lvert\text{Ш}(E/\mathbb{Q})\rvert$ 是完全平方数，进而其 $2$-挠子群 $\text{Ш}(E/\mathbb{Q})[2]$ 的阶必定是 $2$ 的**偶次幂**（因为有限 $2$-群若同构于 $\bigoplus (\mathbb{Z}/2^{a_i}\mathbb{Z})^2$，其 $2$-挠维数必为偶数！）。既然 $\text{Ш}[2]\neq 0$ 且整除 $2^3$，唯一可能是 $\lvert\text{Ш}[2]\rvert = 2^2 = 4$！代入得 $2^{r+1} \cdot 4 = 8 \implies r = 0$！（这就是著名的“$2$-下降中 $\text{Ш}[2]$ 总是把秩的预测一次拉低 $2$”的现象！）

</details>

**4.** 对椭圆曲线 `11a3`（$y^2 + y = x^3 - x^2$），请独立用割线-切线公式计算 $P = (0,0)$ 的 $2P$ 与 $3P$，并验证 $5P = O$。同时解释为什么它在 $p=11$ 处是分裂乘性约化而非非分裂乘性约化。

<details markdown="1"><summary>点击显示答案</summary>

对于一般 Weierstrass 方程 $y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6$，此处 $a_1=0, a_2=-1, a_3=1, a_4=0, a_6=0$，求负公式为 $-(x,y) = (x, -y-1)$。

- **求 $2P$**：在 $P=(0,0)$ 处隐式微分得 $(2y+1)\frac{\mathrm{d}y}{\mathrm{d}x} = 3x^2 - 2x$，斜率 $\lambda = \frac{0}{1} = 0$，切线方程 $y = 0$。代入曲线得 $x^3 - x^2 = 0$，根为 $0, 0, 1$，故第三交点 $(1, 0)$，取负得 $2P = (1, -1)$。
- **求 $3P = P + 2P$**：过 $(0,0)$ 与 $(1,-1)$ 的直线斜率为 $\lambda = \frac{-1-0}{1-0} = -1$，方程 $y = -x$。代入曲线得 $(-x)^2 + (-x) = x^3 - x^2 \implies x^3 - 2x^2 + x = x(x-1)^2 = 0$，第三个根为 $x = 1$，交点 $(1, -1)$，取负得 $3P = (1, 0)$。
- **验证 $5P = O$**：注意到 $-2P = -(1,-1) = (1,0) = 3P$！移项即得 $5P = 2P + 3P = O$，因此 $P$ 的阶精确为 $5$（因 $5$ 是素数且 $P \neq O$）。

关于 $p=11$ 处的约化类型：曲线模 $11$ 唯一的奇异点是 $(8,5)$，平移 $x=X+8,\; y=Y+5$ 后方程在 $\mathbb{F}_{11}$ 上化为 $Y^2 - X^2 - X^3 = 0$。二次项（切锥）分解为 $(Y - X)(Y + X) = 0$。两切线 $Y = X$ 与 $Y = -X$ 不仅互异（故是节点，即**乘性约化**），而且它们的斜率 $+1, -1$ 都**属于 $\mathbb{F}_{11}$**（无需作二次扩域就能分解），因此属于**分裂乘性约化**（Kodaira 型 $I_1$，从而 $c_{11}=1$，$a_{11}=+1$）。

</details>

**5.** 考虑一条全局最小模型具有实周期 $\Omega_E^+ = \int_{E(\mathbb{R})^0}\lvert\omega\rvert$（只对含原点 $O$ 的中性分支积分）且 $E\colon y^2 = x^3 - x$（这是经典的同余数曲线 $n=1$，无有理正秩点）。请判断 $E(\mathbb{R})$ 有几个连通分支？说明 BSD 公式中应该如何写实周期因子才能不漏掉 $2$。

<details markdown="1"><summary>点击显示答案</summary>

右端多项式 $x^3 - x = x(x-1)(x+1)$ 有**三个互异实根** $-1, 0, 1$！在实平面上：
- 当 $x \in [-1, 0]$ 时 $x^3 - x \ge 0$，构成一个封闭的卵形连通分支（不含 $O$）；
- 当 $x \in [1, +\infty)$ 时 $x^3 - x \ge 0$，连同无穷远点 $O$ 构成中性连通分支 $E(\mathbb{R})^0$。

因此 $E(\mathbb{R})$ 共有 **$2$ 个连通分支**，实 Tamagawa 数 $c_\infty = [E(\mathbb{R})\colon E(\mathbb{R})^0] = 2$。由于不变微分 $\omega = \frac{\mathrm{d}x}{2y}$ 在两个分支上的积分绝对值相等（利用代换或平移对称性），有

$$\Omega_E = \int_{E(\mathbb{R})} \lvert\omega\rvert = \int_{[-1,0]} \frac{\mathrm{d}x}{\sqrt{x^3-x}} + \int_{[1,\infty)} \frac{\mathrm{d}x}{\sqrt{x^3-x}} = 2\,\Omega_E^+.$$

验证积分相等：对第一个积分作代换 $s = -1/x$（将 $[-1, 0)$ 一一映到 $[1, +\infty)$，且 $\mathrm{d}x = \mathrm{d}s/s^2$）：

$$x^3 - x = -\frac{1}{s^3} + \frac{1}{s} = \frac{s^2 - 1}{s^3}, \qquad \frac{\lvert\mathrm{d}x\rvert}{\sqrt{x^3-x}} = \frac{\mathrm{d}s/s^2}{\sqrt{(s^2-1)/s^3}} = \frac{\mathrm{d}s}{\sqrt{s(s^2-1)}} = \frac{\mathrm{d}s}{\sqrt{s^3 - s}}.$$

两个分支的积分一字不差地相等！因此在 BSD 公式中必须写入完整的 $\Omega_E = 2\Omega_E^+$（绝不能漏掉因子 $2$，否则用偏小的 $\Omega_E^+$ 去除 $L(E,1)$ 会导致反推的 $\lvert\text{Ш}\rvert$ 凭空大一倍，甚至违反完全平方数定律！）。

</details>

---

## 参考

1. **J. H. Silverman**, *The Arithmetic of Elliptic Curves* (2nd ed.), Springer GTM 106, 2009 — 第 VIII 章（Mordell–Weil 定理、弱版本、高度与典范高度）、第 X 章（Selmer 群、$\text{Ш}$、下降法与 $3x^3+4y^3+5z^3=0$ 反例）、附录 C（BSD 猜想陈述与 Tate 判别法）。
2. **J. Neukirch**, *Algebraic Number Theory*, Springer Grundlehren 322, 1999 — 第 I 章第 7 节（Dirichlet 单位定理与 Minkowski 几何数论）、第 VII 章第 5 节（Dedekind $\zeta$ 函数、解析类数公式 $s=1$ 与 $s=0$ 版）。
3. **A. Wiles**, *The Birch and Swinnerton-Dyer Conjecture*, Clay Mathematics Institute Millennium Problem Official Description — 标准陈述、历史背景与 Gross–Zagier / Kolyvagin 进展概览。
4. **D. Zagier**, *The Birch–Swinnerton-Dyer Conjecture from a Naive Point of View*, Prog. Math. 89 (1991), 377–389 — 绝佳的直觉与数值算例导读。
5. **LMFDB** (The $L$-functions and Modular Forms Database) — 椭圆曲线 `11a3`（$y^2+y=x^3-x^2$）与 `11a1`（$y^2+y=x^3-x^2-10x-20$）的最小模型、实周期、$L(E,1)$ 与 BSD 全部不变量。
6. **J. Baez**, *Post-Millennium Problem 2* (Azimuth blog, December 2026) — 对 2026 年 12 月 19 日 OpenAI 发布的 896 页 Lean 形式化 BSD 秩公式手稿及审稿现状的评述。
