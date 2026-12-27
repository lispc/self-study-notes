# 椭圆曲线算术进阶：同源、Weil 配对、约化类型与局部高度

> **路线图位置**：数论与自守形式 · 第六篇（算术几何、特殊值与现代大猜想）· 第 22 章
> **前置知识**：[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统](./05s-galois-cohomology-selmer-euler-systems.md)、[第 7 章 模形式、Hecke 算子与椭圆曲线模性](./07-modular-forms-and-modularity.md)、[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[第 17 章 代数数论深化：局部域与 Hensel 引理](./17-dedekind-domains-ramification-local-fields.md)、[代数几何第 2 章 曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)。
> **学习目标**：补齐 Silverman《AEC》与《ATAEC》的中层核心工具——① 同源（isogeny）、对偶同源 $\hat\phi\circ\phi=[\deg\phi]$、自同态环三分律与同源保 $L$-函数；② **Weil 配对**及其两大震撼推论（$\det\rho_{E,\ell} = \chi_{\mathrm{cyc}}$ 与 **3 行纯代数证完 Hasse 界 $\lvert a_p\rvert \le 2\sqrt{p}$**）；③ 局部约化类型、形式群过滤证明 **Lutz–Nagell 与好约化挠点单射定理**（**手算 `11a3` 锁定 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert = 5$**）、Kodaira 纤维与 Tate 算法（对比 `11a1` $c_{11}=5$ vs `11a3` $c_{11}=1$）；④ **Néron–Tate 典范高度**精确二次型性质与局部高度分解。

---

## 1. 一句话总结

**在[代数几何第 2 章](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)建立椭圆曲线群律、在[第 10 章](./10-elliptic-curves-bsd-conjecture.md)眺望 BSD 猜想之后，中间还缺一套每位算术几何学者天天打磨的“机床”：同源与对偶同源用 3 行纯代数压死 Hasse 界，Weil 配对锁死 $\ell$-进表示的行列式，形式群过滤与 Tate 算法把全局挠群与局部 Tamagawa 数精确算到个位数，而 Néron–Tate 典范高度则把 $E(\mathbb{Q})$ 放进了欧几里得空间。**

---

## 2. 同源、对偶同源与自同态环

设 $E_1, E_2$ 是定义在域 $K$ 上的两条椭圆曲线（零点记为 $O_1, O_2$）。一个**同源（isogeny）** $\phi\colon E_1 \to E_2$ 是满足 $\phi(O_1) = O_2$ 的代数簇态射（自动是群同态！）。非零同源必为满射且具**有限核**；定义其**次数（degree）** $\deg\phi$ 为相应函数域扩张的次数 $[K(E_1)\colon \phi^* K(E_2)]$。当 $\phi$ 可分时，$\deg\phi = \lvert \ker\phi(\bar{K})\rvert$。

### 2.1 对偶同源与数乘映射 $[m]$

**定理（对偶同源，Dual Isogeny）**：对每个次数 $d = \deg\phi \ge 1$ 的同源 $\phi\colon E_1 \to E_2$，存在**唯一**的同源 $\hat{\phi}\colon E_2 \to E_1$（称为**对偶同源**），满足

$$\boxed{\;\hat{\phi} \circ \phi = [d] \text{ on } E_1, \qquad \phi \circ \hat{\phi} = [d] \text{ on } E_2,\;}$$

并且满足三大算术法则：
1. $\deg(\hat{\phi}) = \deg(\phi)$，且 $\widehat{\hat{\phi}} = \phi$；
2. 反协变性：$\widehat{\psi\circ\phi} = \hat{\phi}\circ\hat{\psi}$；
3. 可加性：$\widehat{\phi + \psi} = \hat{\phi} + \hat{\psi}$！（这意味着 $\phi \mapsto \hat{\phi}$ 是自同态环上的对合，且**次数映射 $\phi \mapsto \deg\phi$ 是一个正定二次型！**）

**最重要的例子——数乘映射 $[m]\colon E \to E$（$m \in \mathbb{Z}\setminus\{0\}$）**：
可以证明 $\widehat{[m]} = [m]$ 且 **$\deg[m] = m^2$**！（复环面直觉：$E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 上乘 $m$ 把二维面积放大 $m^2$ 倍！）当 $\operatorname{char}(K) \nmid m$ 时，$[m]$ 可分，于是 $m$-挠点群精确有 $m^2$ 个元素。再对所有 $d \mid m$ 归纳，立即得出椭圆曲线的挠点结构：

$$\boxed{\;E[m](\bar{K}) \cong \mathbb{Z}/m\mathbb{Z} \times \mathbb{Z}/m\mathbb{Z} \qquad (\operatorname{char}(K) \nmid m).\;}$$

（在特征 $p \gt 0$ 时，对 $m = p^r$ 只有两种可能：$E[p^r](\bar{K}) \cong \mathbb{Z}/p^r\mathbb{Z}$ 称为**平常（ordinary）约化**，或 $E[p^r](\bar{K}) = \{O\}$ 称为**超奇异（supersingular）约化**！）

### 2.2 自同态环 $\operatorname{End}_{\bar{K}}(E)$ 三分律

固定代数闭包 $\bar{K}$，一条椭圆曲线的所有自同态组成一个无零因子环 $\operatorname{End}(E)$（包含 $\mathbb{Z}$）。它只有以下**三种**可能结构：

| $\operatorname{End}_{\bar{K}}(E)$ 的结构 | 出现特征 | 典型例子 |
| --- | --- | --- |
| **$\mathbb{Z}$**（阶数 $1$） | 任何特征（$\mathbb{Q}$ 上绝大多数） | $y^2+y=x^3-x^2$（`11a3`） |
| **虚二次域的序 $\mathcal{O}$**（秩 $2$，CM） | 任何特征 | $y^2 = x^3 - x$（含 $[i]\colon (x,y)\mapsto(-x,iy)$，CM 域 $\mathbb{Q}(i)$） |
| **四元数代数中的极大序**（秩 $4$） | **仅特征 $p \gt 0$ 超奇异曲线！** | $p = 11$ 处的 $y^2 = x^3 + 1$（当 $p\equiv 2\pmod 3$） |

（注意：在特征 $0$ 中，$\mathbb{Z}$ 之外唯一多的就是[代数几何第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)详述的 **CM 椭圆曲线**！）

### 2.3 同源保 $L$-函数（Faltings / Tate 定理的缩影）

如果两条定义在 $\mathbb{Q}$ 上的椭圆曲线 $E_1, E_2$ 之间存在非零 $\mathbb{Q}$-同源 $\phi\colon E_1 \to E_2$，那么它在每个好素数 $p$ 处诱导出 $\mathbb{F}_p$-同源 $\tilde{\phi}\colon \tilde{E}_1 \to \tilde{E}_2$，与 Frobenius 交换！因此 $\tilde{E}_1(\mathbb{F}_p)$ 与 $\tilde{E}_2(\mathbb{F}_p)$ **点数完全相等**，从而 $a_p(E_1) = a_p(E_2)$ 对一切好素数成立（甚至连导子 $N$ 和整个 $L$-函数 **$L(E_1, s) = L(E_2, s)$** 都完全相等！）。

**经典例子**：导子 $11$ 的同一同源类里共有三条著名曲线：`11a1`, `11a2`, `11a3`！它们两两之间由 $5$-同源相连，共享完全相同的 $L$-函数 $L(E, s) = L(s, f_{11})$（其中 $f_{11} = q\prod (1-q^n)^2(1-q^{11n})^2$），**甚至有相同的解析秩和 Mordell–Weil 秩 $r = 0$**，但它们的**挠群阶数 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert$、实周期 $\Omega_E$、局部 Tamagawa 数 $c_{11}$** 却各不相同（第 4 节精准对账）！

---

## 3. Weil 配对及其两大震撼推论

设 $\operatorname{char}(K) \nmid m$，记 $\mu_m \subset \bar{K}^\times$ 为全体 $m$ 次单位根。

### 3.1 构造直觉与五大黄金性质

在复环面 $E(\mathbb{C}) \cong \mathbb{C}/\Lambda$ 上，取格基 $\Lambda = \mathbb{Z}\omega_1 \oplus \mathbb{Z}\omega_2$（满足 $\mathrm{Im}(\omega_1/\omega_2) \gt 0$）。那么 $m$-挠点 $E[m] = \frac{1}{m}\Lambda / \Lambda$ 恰好同构于 $(\mathbb{Z}/m\mathbb{Z})^2$！任意两点 $P = \frac{a\omega_1+b\omega_2}{m}$, $Q = \frac{c\omega_1+d\omega_2}{m}$ 的 **Weil 配对**就是由二维行列式驱动的单位根：

$$\boxed{\;e_m(P, Q) = \exp\!\left(\frac{2\pi i\,(ad - bc)}{m}\right) \in \mu_m.\;}$$

（代数一般构造使用除子与函数：对 $P, Q \in E[m]$，取函数 $f, g\in\bar{K}(E)^\times$ 使 $\operatorname{div}(f) = m(P) - m(O)$、$\operatorname{div}(g) = [m]^*(Q) - [m]^*(O)$，则 $g(X+P)/g(X)$ 恰为常数单位根 $e_m(P,Q)$！）

**Weil 配对的五大性质**：
1. **双线性**：$e_m(P_1+P_2, Q) = e_m(P_1,Q)e_m(P_2,Q)$，第二变量同理；
2. **交错性**：$e_m(P, P) = 1$（由此推出反对称 $e_m(P,Q) = e_m(Q,P)^{-1}$）；
3. **非退化性**：若对所有 $Q\in E[m]$ 有 $e_m(P,Q)=1$，则 $P = O$；
4. **Galois 等变性**：对一切 $\sigma \in \operatorname{Gal}(\bar{K}/K)$，均有 $e_m(\sigma P, \sigma Q) = \sigma\big(e_m(P, Q)\big)$！
5. **同源伴随性**：$e_m(\phi(P), Q) = e_m(P, \hat{\phi}(Q))$（且在 $T_\ell E = \varprojlim E[\ell^n]$ 上相容成 $e_\ell\colon T_\ell E \times T_\ell E \to \mathbb{Z}_\ell(1)$）。

### 3.2 推论一：补全 $\ell$-进表示的行列式 $\det\rho_{E,\ell} = \chi_{\mathrm{cyc}}$！

在[第 5 章](./05-galois-representations-artin-l-functions.md)和[第 7 章](./07-modular-forms-and-modularity.md)中，我们曾直接使用了“椭圆曲线 $\ell$-进 Galois 表示 $\rho_{E,\ell}\colon G_{\mathbb{Q}} \to \mathrm{GL}_2(\mathbb{Z}_\ell)$ 的行列式等于 $\ell$-进分圆特征 $\chi_{\mathrm{cyc}}$”。现在用 Weil 配对 **2 行证完！**

在 $E[\ell^n] \cong (\mathbb{Z}/\ell^n\mathbb{Z})^2$ 上取定一组基 $\{P, Q\}$，则 $\sigma \in G_K$ 作用矩阵为 $\begin{pmatrix} a & b \\ c & d \end{pmatrix}$。由双线性、交错性与 Galois 等变性：

$$e_{\ell^n}(P, Q)^{\det\rho(\sigma)} = e_{\ell^n}(P, Q)^{ad - bc} = e_{\ell^n}(aP+cQ,\, bP+dQ) = e_{\ell^n}(\sigma P, \sigma Q) = \sigma\big(e_{\ell^n}(P, Q)\big) = e_{\ell^n}(P, Q)^{\chi_{\mathrm{cyc}}(\sigma)}!$$

因 $e_{\ell^n}$ 非退化，$e_{\ell^n}(P,Q)$ 是本原 $\ell^n$ 次单位根，故 $\det\rho(\sigma) \equiv \chi_{\mathrm{cyc}}(\sigma) \pmod{\ell^n}$！对所有 $n$ 取逆极限，立得 **$\det\rho_{E,\ell} = \chi_{\mathrm{cyc}}$**！

### 3.3 推论二：3 行纯代数证完 Hasse 界 $\lvert a_p \rvert \le 2\sqrt{p}$！

回忆有限域 $\mathbb{F}_p$ 上椭圆曲线的点数写为 $\lvert E(\mathbb{F}_p)\rvert = p + 1 - a_p$，其中 $\pi_p\colon (x,y)\mapsto(x^p,y^p)$ 是 Frobenius 自同态（次数 $\deg\pi_p = p$）。点 $P \in E(\mathbb{F}_p) \iff (1 - \pi_p)(P) = O$，由于 $1 - \pi_p$ 可分，故

$$\lvert E(\mathbb{F}_p) \rvert = \deg(1 - \pi_p) = (1 - \pi_p)(1 - \hat{\pi}_p) = 1 - (\pi_p + \hat{\pi}_p) + p!$$

对比两式知 **$\pi_p + \hat{\pi}_p = [a_p]$**（即 Frobenius 满足二次方程 $\pi_p^2 - [a_p]\pi_p + [p] = 0$！）。

**现在直接算 $\deg([m] - [n]\pi_p)$！** 因为任意同源的次数恒非负，对一切整数 $m, n \in \mathbb{Z}$：

$$0 \le \deg([m] - [n]\pi_p) = \big([m] - [n]\pi_p\big)\big([m] - [n]\hat{\pi}_p\big) = m^2 - a_p m n + p n^2!$$

这是一个关于实比值 $m/n$ **恒非负的二次三项式**，它的判别式必 $\le 0$：

$$\boxed{\;a_p^2 - 4p \le 0 \iff \lvert a_p \rvert \le 2\sqrt{p}!\;}$$

**3 行证完！**（而且再配一次 $\det\rho_{E,\ell}(\mathrm{Frob}_p) = p$ 与 $\mathrm{Tr}\,\rho_{E,\ell}(\mathrm{Frob}_p) = a_p$，立即还原[代数几何第 4 章](../../algebraic-geometry/docs/04-point-counting-hasse-weil-zeta.md)的局部欧拉因子 $(1 - a_p p^{-s} + p^{1-2s})^{-1}$！）

---

## 4. 局部约化、Lutz–Nagell、Néron 模型与 Tate 算法

给定 $\mathbb{Q}$ 上的椭圆曲线 $E$，总能找到在每个素数 $p$ 处都具有最小 $p$-进判别式估值 $v_p(\Delta)$ 的**全局极小 Weierstrass 模型**：

$$y^2 + a_1 xy + a_3 y = x^3 + a_2 x^2 + a_4 x + a_6 \qquad (a_i \in \mathbb{Z}).$$

### 4.1 约化三分与形式群过滤

将极小模型模素数 $p$ 约化得到 $\mathbb{F}_p$ 上的平面三次曲线 $\tilde{E}/\mathbb{F}_p$，只有三种可能：
1. **好约化（good reduction）**：$p \nmid \Delta$，$\tilde{E}$ 光滑，仍是椭圆曲线；
2. **乘性约化（multiplicative reduction）**：$p \mid \Delta$ 且 $p \nmid c_4$，$\tilde{E}$ 有一个**结点（node）**；
   - 若两条切线斜率在 $\mathbb{F}_p$ 中，称**分裂乘性**（$\tilde{E}_{\mathrm{ns}}(\mathbb{F}_p) \cong \mathbb{F}_p^\times$，$a_p = +1$）；
   - 若切线斜率在二次扩域 $\mathbb{F}_{p^2}$ 中，称**非分裂乘性**（$\tilde{E}_{\mathrm{ns}}(\mathbb{F}_p)$ 阶为 $p+1$，$a_p = -1$）。
3. **加性约化（additive reduction）**：$p \mid \Delta$ 且 $p \mid c_4$，$\tilde{E}$ 有一个**尖点（cusp）**（$\tilde{E}_{\mathrm{ns}}(\mathbb{F}_p) \cong (\mathbb{F}_p, +)$，$a_p = 0$）。

在 $p$-进域 $\mathbb{Q}_p$ 上，点群 $E(\mathbb{Q}_p)$ 具有一条极其干净的**三层过滤**：

$$E_1(\mathbb{Q}_p) \;\subseteq\; E_0(\mathbb{Q}_p) \;\subseteq\; E(\mathbb{Q}_p),$$

其中：
- $E_0(\mathbb{Q}_p)$：模 $p$ 落在**光滑点** $\tilde{E}_{\mathrm{ns}}(\mathbb{F}_p)$ 上的点，满足 **$E_0(\mathbb{Q}_p) / E_1(\mathbb{Q}_p) \cong \tilde{E}_{\mathrm{ns}}(\mathbb{F}_p)$**；
- $E_1(\mathbb{Q}_p)$：模 $p$ 落在无穷远点 $\tilde{O}$ 上的点（即**形式群核** $\widehat{E}(p\mathbb{Z}_p)$！坐标满足 $v_p(x)\le -2, v_p(y)\le -3$）。

**形式群无挠定理（证明 Lutz–Nagell 与好约化单射的共同钥匙！）**：
因为形式群 $\widehat{E}(p\mathbb{Z}_p)$ 的 $m$-倍映射满足 $[m](z) = mz + \cdots$：
- 若 $p \nmid m$，$[m]$ 在 $p\mathbb{Z}_p$ 上可逆，无任何非零 $m$-挠点！
- 若 $m = p$，精确估值分析表明唯一可能的非零 $p$-挠点只出现在 **$p = 2$**（当 $v_2(x), v_2(y)$ 压到最小极限时！）。

于是立得两条**手算挠群的超级定理**：
1. **好约化单射定理**：若 $p$ 是奇素数且为 $E$ 的好约化素数（此时 $E_0 = E$ 且 $E_1(\mathbb{Q}_p)$ 无挠！），则模 $p$ 约化映射

$$\boxed{\;E(\mathbb{Q})_{\mathrm{tors}} \hookrightarrow \tilde{E}(\mathbb{F}_p) \quad \text{是单射！}\;}$$

（$p = 2$ 时对**奇数阶**挠点单射；事实上若 $E$ 在 $2$ 好约化，只需检查 $p=2$ 的 $E_1(\mathbb{Q}_2)$ 无 $2$-挠，一般只需对 $p=2$ 看偶数阶，好在有多个奇素数可用！）

2. **Lutz–Nagell 定理**（短 Weierstrass 模型 $y^2 = x^3 + Ax + B$，$A,B\in\mathbb{Z}$）：每个非零有理挠点 $P = (x,y) \in E(\mathbb{Q})_{\mathrm{tors}}$ 都必有**整数坐标** $x, y \in \mathbb{Z}$，且要么 $y = 0$（$2$-挠点），要么 **$y^2 \mid \Delta_0$**（$\Delta_0 = 4A^3 + 27B^2$）！（只需对所有 $p$ 分析 $E_1(\mathbb{Q}_p)$ 证明 $x, y \in \mathbb{Z}_p$ 即得！）

**手算锁定 `11a3` 的挠群阶数 $\lvert E(\mathbb{Q})_{\mathrm{tors}} \rvert = 5$！**
考虑 [第 10 章](./10-elliptic-curves-bsd-conjecture.md) 的最小模型 `11a3`：$E\colon y^2 + y = x^3 - x^2$，判别式 $\Delta = -11$（因此除 $p = 11$ 外**一切素数都是好约化！**）。
逐一数模 $p$ 点数（包括无穷远点 $O$）：
- **$p = 2$**：$(x,y)\in\{(0,0),(0,1),(1,0),(1,1)\}$ 加 $O$，共 **$\lvert\tilde{E}(\mathbb{F}_2)\rvert = 5$** 个点！（$a_2 = 3 - 5 = -2$）
- **$p = 3$**：$(x,y)\in\{(0,0),(0,2),(1,0),(1,2)\}$ 加 $O$，共 **$\lvert\tilde{E}(\mathbb{F}_3)\rvert = 5$** 个点！（$a_3 = 4 - 5 = -1$）
- **$p = 5$**：$(x,y)\in\{(0,0),(0,4),(1,0),(1,4)\}$ 加 $O$，共 **$\lvert\tilde{E}(\mathbb{F}_5)\rvert = 5$** 个点！（$a_5 = 6 - 5 = +1$）
- **$p = 7$**：共 **$\lvert\tilde{E}(\mathbb{F}_7)\rvert = 10$** 个点！（$a_7 = 8 - 10 = -2$）

由好约化单射定理，$\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert$ 必同时整除 $5$ 与 $10$，即只能是 $1$ 或 $5$！再直接检查点 $P = (0, 0)$：它在 `11a3` 上（$0 = 0$），算出 $2P = (1, -1)$、$3P = (1, 0)$、$4P = (0, -1) = -P$、**$5P = O$**！因此精确锁定：

$$E(\mathbb{Q})_{\mathrm{tors}} = \langle (0, 0) \rangle \cong \mathbb{Z}/5\mathbb{Z}, \qquad \lvert E(\mathbb{Q})_{\mathrm{tors}} \rvert = 5!$$

### 4.2 Néron 模型、Kodaira 纤维与 Tate 算法

在坏素数 $p$ 处，$E_0(\mathbb{Q}_p)$ 只是 $E(\mathbb{Q}_p)$ 的有限指标子群！这个**局部指标**正是 BSD 首项系数公式（[第 10 章](./10-elliptic-curves-bsd-conjecture.md)）里的 **Tamagawa 数**：

$$\boxed{\;c_p := \big[E(\mathbb{Q}_p) \colon E_0(\mathbb{Q}_p)\big].\;}$$

几何上，将 $E/\mathbb{Q}_p$ 延拓为 $\mathbb{Z}_p$ 上满足泛性质（Neron mapping property）的光滑群概形 $\mathcal{E}/\mathbb{Z}_p$——称为 **Néron 模型**——其特殊纤维 $\mathcal{E}_{\mathbb{F}_p}$ 的连通分支群 $\Phi_p := \mathcal{E}_{\mathbb{F}_p}/\mathcal{E}_{\mathbb{F}_p}^0$ 中 $\mathbb{F}_p$-有理分支的个数恰为 $c_p = \lvert \Phi_p(\mathbb{F}_p)\rvert$！

**Tate 算法（1975）**给出了在任意坏素数 $p$ 处机械判定 Kodaira 特殊纤维类型、导子指数 $f_p$ 与 Tamagawa 数 $c_p$ 的流程。常用类型速查表（以及连接三者的 **Ogg–Saito 公式** $v_p(\Delta) = f_p + m_p - 1$，其中 $m_p$ 是极小正则模型的不可约分支总数）：

| Kodaira 纤维类型 | 约化类型 | 极小模型条件（特征 $\ne 2,3$ 简记） | 分支数 $m_p$ | 导子指数 $f_p$ | Tamagawa 数 $c_p$ |
| --- | --- | --- | --- | --- | --- |
| $I_0$ | 好约化 | $v_p(\Delta) = 0$ | $1$ | $0$ | $1$ |
| $I_n$ ($n\ge 1$) | 分裂乘性 | $v_p(\Delta)=n,\; v_p(c_4)=0$ | $n$ | $1$ | **$n$** |
| $I_n$ ($n\ge 1$) | 非分裂乘性 | 同上 | $n$ | $1$ | $1$（$n$ 奇）或 $2$（$n$ 偶） |
| $II$ | 加性 | $v_p(\Delta)=2$ | $1$ | $2$ | $1$ |
| $III$ | 加性 | $v_p(\Delta)=3$ | $2$ | $2$ | $2$ |
| $IV$ | 加性 | $v_p(\Delta)=4$ | $3$ | $2$ | $1$ 或 $3$ |
| $I_n^*$ | 加性 | $v_p(\Delta)=n+6$ | $n+5$ | $2$ | $1, 2$ 或 $4$ |
| $IV^*, III^*, II^*$ | 加性 | $v_p(\Delta)=8,9,10$ | $7, 8, 9$ | $2$ | $1, 2$ 或 $3$ |

**绝佳对照：同源类 `11a1` vs `11a3` 的 BSD 账本！**
- **`11a3`** ($y^2+y=x^3-x^2$)：$\Delta = -11 = -11^1 \implies v_{11}(\Delta) = 1 \implies$ 分裂乘性 **$I_1$** $\implies$ **$c_{11} = 1$**，挠群 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert = 5$。
- **`11a1`** ($y^2+y=x^3-x^2-10x-20$)：$\Delta = -11^5 \implies v_{11}(\Delta) = 5 \implies$ 分裂乘性 **$I_5$** $\implies$ **$c_{11} = 5$**，挠群 $\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert = 5$！同时 $5$-同源使实周期变为 $\Omega_{\mathrm{11a1}} = \frac{1}{5}\Omega_{\mathrm{11a3}}$，故左侧 $L(E,1)/\Omega_E$ 从 `11a3` 的 $\frac{1}{25}$ 变为 `11a1` 的 $\frac{5}{25} = \frac{1}{5}$，正好与右侧 Tamagawa 数从 $c_{11}=1$ 变为 $c_{11}=5$ 同步！两条曲线各自完美平衡 BSD 首项公式，**这就是“同源不变性”的精妙之处：单个不变量全变了，乘积 $\frac{\Omega_E R_E \prod c_p \lvert\text{Ш}\rvert}{\lvert E_{\mathrm{tors}}\rvert^2}$ 却纹丝不动！**

---

## 5. 局部与全局 Néron–Tate 典范高度

在[第 10 章](./10-elliptic-curves-bsd-conjecture.md)里我们用 **Néron–Tate 典范高度** $\hat{h}(P)$ 完成了 Mordell–Weil 无穷递降并定义了调节子 $R_E$。这里补上它的精确定义、二次型性质与局部高度分解。

### 5.1 从朴素高度到典范高度 $\hat{h}$

对有理点 $P = (x, y) \in E(\mathbb{Q})$，写 $x = a/b$（最简分数），定义**朴素 Weil 高度**：

$$h(P) := \ln \max(\lvert a\rvert, \lvert b\rvert) \ge 0 \qquad (h(O) := 0).$$

朴素高度只**近似**满足平行四边形定律（相差一个仅依赖曲线 $E$ 的有界常数 $C_E$）：

$$\big\lvert h(P+Q) + h(P-Q) - 2h(P) - 2h(Q) \big\rvert \le C_E.$$

特别地取 $Q = P$ 得 $\lvert h([2]P) - 4h(P) \rvert \le C_E$！**Tate 的极限抹平技巧（telescoping trick）**一行消除所有误差：

$$\boxed{\;\hat{h}(P) := \frac{1}{2} \lim_{n \to \infty} \frac{h([2^n]P)}{4^n}.\;}$$

（为什么收敛？因 $\left\lvert \frac{h([2^{n+1}]P)}{4^{n+1}} - \frac{h([2^n]P)}{4^n} \right\rvert \le \frac{C_E}{4^{n+1}}$ 是公比 $1/4$ 的等比收敛级数！同时得出 $\lvert \hat{h}(P) - \frac{1}{2}h(P)\rvert \le \frac{C_E}{6}$！）

**三大核心性质**：
1. **精确平行四边形定律**：$\hat{h}(P+Q) + \hat{h}(P-Q) = 2\hat{h}(P) + 2\hat{h}(Q)$（只需把 $[2^n]$ 代入朴素高度误差式再除以 $4^n \to 0$！）；
2. **精确二次型与正定内积**：$\hat{h}([m]P) = m^2\hat{h}(P)$，且由极化恒等式 $\langle P, Q\rangle := \frac{1}{2}\big(\hat{h}(P+Q)-\hat{h}(P)-\hat{h}(Q)\big)$ 在 $E(\mathbb{Q})\otimes\mathbb{R} \cong \mathbb{R}^r$ 上定义了一个**正定欧几里得内积**！其 Gram 行列式正是 BSD 里的调节子 $R_E = \det\big(\langle P_i, P_j\rangle\big)$！
3. **挠点刻画**：$\hat{h}(P) \ge 0$，且 **$\hat{h}(P) = 0 \iff P \in E(\mathbb{Q})_{\mathrm{tors}}$**！（证明：若 $\hat{h}(P)=0$，则所有 $[m]P$ 的朴素高度均满足 $h([m]P) \le C_E/3$ 有界！而分母分子有界的有理点只有有限个，故 $\{[m]P\}$ 有限，必为挠点！）

### 5.2 局部 Néron 高度分解

正如绝对值满足 $\ln\max(\lvert a\rvert, \lvert b\rvert) = \sum_{v \le \infty} \ln\max(\lvert x\rvert_v, 1)$（清分母后），全局典范高度 $\hat{h}$ 也可以精确拆解为**所有素位 $v$ 上局部 Néron 高度 $\lambda_v\colon E(\mathbb{Q}_v)\setminus\{O\} \to \mathbb{R}$ 之和**：

$$\hat{h}(P) = \sum_{v \le \infty} \lambda_v(P).$$

- 在无穷远位 $v = \infty$，$\lambda_\infty(P)$ 由复环面上的 **Weierstrass $\sigma$-函数**与准周期给出；
- 在有限好素数 $v = p$，$\lambda_p(P) = \frac{1}{2}\max\!\big(0, -v_p(x(P))\big)\ln p$ 极其简单；
- 在坏素数 $v = p$，$\lambda_p(P)$ 精确记录了 $P$ 落在 Néron 特殊纤维哪一个不可约分支上（出现有理分数倍的 $\ln p$）！

这一分解正是 **Gross–Zagier 定理**（把 Heegner 点的典范高度拆成局部交叉数，对应模形式 $L'(E,1)$！）的直接技术基石。

---

## 小结

- **同源与对偶**：$\hat{\phi}\circ\phi = [\deg\phi]$，$\deg[m]=m^2 \implies E[m](\bar{K})\cong(\mathbb{Z}/m)^2$；$\operatorname{End}_{\bar{K}}(E)$ 只有 $\mathbb{Z}$、虚二次序（CM）、四元数极大序三种可能。
- **Weil 配对威力**：双线性、交错、非退化、Galois 等变；2 行推出 $\det\rho_{E,\ell} = \chi_{\mathrm{cyc}}$；结合 $\deg([m]-[n]\pi_p)\ge 0$ 用 **3 行纯代数证完 Hasse 界 $\lvert a_p\rvert \le 2\sqrt{p}$**。
- **局部约化与 Tate 算法**：形式群过滤 $E_1\subset E_0\subset E$ 给出好约化挠点单射定理与 Lutz–Nagell（手算 `11a3` 锁定 $\lvert E_{\mathrm{tors}}\rvert=5$）；Kodaira 纤维与 Tate 算法精确计算 $c_p = [E(\mathbb{Q}_p)\colon E_0(\mathbb{Q}_p)]$。
- **Néron–Tate 典范高度**：Tate 极限抹平技巧 $\hat{h}(P)=\frac{1}{2}\lim 4^{-n}h([2^n]P)$ 造出正定二次型（$\hat{h}(P)=0\iff$ 挠点），分解为局部 Néron 高度之和 $\sum_v \lambda_v$。

---

## 自检问题

1. **利用对偶同源性质证明：若 $E/\mathbb{F}_p$ 的 Frobenius 自同态满足 $\pi_p^2 - [a_p]\pi_p + [p] = 0$，则对任意正整数 $r \ge 1$，记 $E(\mathbb{F}_{p^r})$ 的点数为 $p^r + 1 - a_{p^r}$，必有 $a_{p^r} = \alpha^r + \beta^r$（其中 $\alpha, \beta$ 是 $T^2 - a_p T + p = 0$ 的两个复共轭根，且 $\lvert\alpha\rvert = \lvert\beta\rvert = \sqrt{p}$）。**

<details markdown="1">
<summary>点击显示答案</summary>

点 $P \in E(\mathbb{F}_{p^r}) \iff \pi_p^r(P) = P$，因 $1 - \pi_p^r$ 可分，故

$$\lvert E(\mathbb{F}_{p^r})\rvert = \deg(1 - \pi_p^r) = (1 - \pi_p^r)(1 - \hat{\pi}_p^r) = 1 - (\pi_p^r + \hat{\pi}_p^r) + p^r,$$

所以 $[a_{p^r}] = \pi_p^r + \hat{\pi}_p^r$！由第 3.3 节 Hasse 界知 $a_p^2 - 4p \le 0$，故特征多项式 $T^2 - a_p T + p = 0$ 的两个根 $\alpha, \beta$ 满足 $\alpha + \beta = a_p$、$\alpha\beta = p$ 且共轭（$\lvert\alpha\rvert = \lvert\beta\rvert = \sqrt{p}$）。

用递推法验证 $s_r := \alpha^r + \beta^r$ 与 $a_{p^r}$ 满足**完全相同的二阶线性递推**：
- $r=0$：$s_0 = 2$，$[\pi_p^0 + \hat{\pi}_p^0] = [2]$；
- $r=1$：$s_1 = a_p$，$a_{p^1} = a_p$；
- 递推：由 $\pi_p^2 = [a_p]\pi_p - [p]$ 两端乘 $\pi_p^{r-2}$ 再与对偶式相加，立得 $a_{p^r} = a_p a_{p^{r-1}} - p a_{p^{r-2}}$！

因初值与递推式完全相同，故对一切 $r \ge 1$ 都有 **$a_{p^r} = \alpha^r + \beta^r$**！这正是 Weil 猜想在椭圆曲线（$g=1$）上的完整证明！

</details>

2. **验证椭圆曲线 $E\colon y^2 = x^3 - x$（CM 曲线）的挠群结构：证明 $E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$！**

<details markdown="1">
<summary>点击显示答案</summary>

判别式 $\Delta_0 = 4(-1)^3 = -4$，即 $\Delta = -16\Delta_0 = 64 = 2^6$（只有 $p=2$ 是坏素数，其余一切奇素数均好约化！）。

**第一步（直接找出 $4$ 个挠点）**：$y = 0 \implies x^3 - x = x(x-1)(x+1) = 0$，得到三个 $2$-挠点 $(0,0), (1,0), (-1,0)$，加上无穷远点 $O$ 构成子群 $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z} \subseteq E(\mathbb{Q})_{\mathrm{tors}}$！

**第二步（好约化单射锁死上限！）**：只需数奇素数 $p = 3$ 处的点数！在 $\mathbb{F}_3$ 上逐一代入 $x = 0, 1, 2$：
- $x=0$: $y^2 = 0 \implies (0,0)$（$1$ 个）；
- $x=1$: $y^2 = 0 \implies (1,0)$（$1$ 个）；
- $x=2$: $y^2 = 8 - 2 = 6 \equiv 0 \implies (2,0)$（$1$ 个）。

加上 $O$，共 **$\lvert \tilde{E}(\mathbb{F}_3)\rvert = 4$** 个点！由好约化单射定理，$\lvert E(\mathbb{Q})_{\mathrm{tors}}\rvert \mid 4$。由于我们已找到了 $4$ 个挠点，立得 **$E(\mathbb{Q})_{\mathrm{tors}} \cong \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$**！（一秒收工，比 Lutz–Nagell 穷举还快十倍！）

</details>

3. **在 `11a3` ($y^2 + y = x^3 - x^2$) 上，手动用椭圆曲线群律验证 $(0,0)$ 确实是 $5$ 阶挠点（算出 $2(0,0) = (1,-1)$ 与 $3(0,0) = (1,0)$）。**

<details markdown="1">
<summary>点击显示答案</summary>

设 $P = (0, 0)$。注意该曲线的负元公式是 $-(x, y) = (x, -y - 1)$！（因此 $-P = (0, -1)$。）

1. **算 $2P$**：隐函数求导 $(2y+1)y' = 3x^2 - 2x$，在 $P=(0,0)$ 处斜率 $\lambda = \frac{0}{1} = 0$！切线为 $y = 0$，代入曲线得 $x^3 - x^2 = 0$，三根为 $0, 0, 1$！故第三交点为 $(1, 0)$，取负得 **$2P = -(1, 0) = (1, -1)$**！
2. **算 $3P = P + 2P$**：连接 $P=(0,0)$ 与 $2P=(1,-1)$ 的直线斜率 $\lambda = \frac{-1 - 0}{1 - 0} = -1$，直线为 $y = -x$。代入曲线：$(-x)^2 + (-x) = x^3 - x^2 \implies x^3 - 2x^2 + x = x(x-1)^2 = 0$！三根为 $0, 1, 1$！故第三交点恰为 $(1, -1)$，取负得 **$3P = -(1, -1) = (1, 0)$**！
3. **验证 $5P = O$**：注意到 $3P = (1, 0) = -(1, -1) = -2P$！移项即得 **$5P = 3P + 2P = O$**！且 $P \ne O$、$5$ 为素数，故 $P$ 的阶精确为 $5$！

</details>

4. **用 Néron–Tate 典范高度的定义 $\hat{h}(P) = \frac{1}{2}\lim_{n\to\infty} 4^{-n} h([2^n]P)$，直接证明：(a) $\hat{h}([2]P) = 4\hat{h}(P)$；(b) $\lvert \hat{h}(P) - \frac{1}{2}h(P)\rvert \le \frac{C_E}{6}$（其中 $\lvert h([2]Q) - 4h(Q)\rvert \le C_E$ 对一切 $Q$ 成立）。**

<details markdown="1">
<summary>点击显示答案</summary>

**(a)** 把 $[2]P$ 代入极限：

$$\hat{h}([2]P) = \frac{1}{2}\lim_{n\to\infty} \frac{h([2^{n+1}]P)}{4^n} = 4 \cdot \frac{1}{2}\lim_{n\to\infty} \frac{h([2^{n+1}]P)}{4^{n+1}} = 4\hat{h}(P).$$

**(b)** 用裂项相消（telescoping sum）：

$$\hat{h}(P) - \frac{1}{2}h(P) = \frac{1}{2}\sum_{n=0}^{\infty} \left(\frac{h([2^{n+1}]P)}{4^{n+1}} - \frac{h([2^n]P)}{4^n}\right) = \frac{1}{2}\sum_{n=0}^{\infty} \frac{h([2^{n+1}]P) - 4h([2^n]P)}{4^{n+1}}.$$

对每项套用三角不等式并代入 $\lvert h([2]Q) - 4h(Q)\rvert \le C_E$（取 $Q = [2^n]P$）：

$$\left\lvert \hat{h}(P) - \frac{1}{2}h(P) \right\rvert \le \frac{1}{2}\sum_{n=0}^{\infty} \frac{C_E}{4^{n+1}} = \frac{C_E}{8} \cdot \frac{1}{1 - 1/4} = \frac{C_E}{8}\cdot\frac{4}{3} = \frac{C_E}{6}!$$

</details>

5. **对比同源曲线 `11a1` 与 `11a3` 的 Tate 算法结果：为什么两者在 $p=11$ 处都具有分裂乘性约化、导子指数都是 $f_{11} = 1$（从而导子都是 $N=11$），但 `11a1` 的 Tamagawa 数是 $c_{11}=5$ 而 `11a3` 却是 $c_{11}=1$？**

<details markdown="1">
<summary>点击显示答案</summary>

查 Tate 算法速查表：对于任意分裂乘性约化类型 $I_n$（$v_p(\Delta) = n \ge 1,\; v_p(c_4) = 0$）：
- 导子指数 $f_p$ **恒等于 $1$**，不依赖 $n$！因为 `11a1` ($\Delta=-11^5$) 与 `11a3` ($\Delta=-11^1$) 都在 $p=11$ 处分裂乘性约化且其余素数好约化，所以两者导子都是 $N = 11^1 = 11$（与两者共享同一水平 $11$ 模形式 $f_{11}$ 完美呼应！）。
- 但是极小正则模型特殊纤维的不可约分支数等于 $n$（形成一个 $n$ 边形 Néron 圈！），对于分裂乘性约化所有分支均定义在 $\mathbb{F}_p$ 上，故 Tamagawa 数 **$c_p = n = v_p(\Delta)$**！
  - `11a1`：$v_{11}(\Delta) = 5 \implies$ 类型 $I_5$（$5$ 边形），$c_{11} = 5$；
  - `11a3`：$v_{11}(\Delta) = 1 \implies$ 类型 $I_1$（单条结点曲线），$c_{11} = 1$！

（注意 $5$-同源恰把 `11a1` 与 `11a3` 的 $\Delta$ 估值差了 $5-1=4$，在 BSD 首项公式里与实周期 $\Omega$ 的 $5$ 倍差异精确对冲！）

</details>

---

## 参考

- J. H. Silverman, *The Arithmetic of Elliptic Curves*, 2nd ed., Springer GTM 106 (2009), Ch. III（同源、对偶同源、Weil 配对与 Hasse 界）、Ch. VII（局部约化与好约化单射）、Ch. VIII（Néron–Tate 典范高度与 Lutz–Nagell）。
- J. H. Silverman, *Advanced Topics in the Arithmetic of Elliptic Curves*, Springer GTM 151 (1994), Ch. IV（Néron 模型与 Tate 算法）、Ch. VI（局部 Néron 高度）。
- J. Tate, *Algorithm for determining the type of a singular fiber in an elliptic pencil*, Springer LNM 476 (1975), 33–52（Tate 算法原著）。
