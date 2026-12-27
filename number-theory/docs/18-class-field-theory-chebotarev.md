# 局部与全局类域论及 Chebotarev 密度定理

> **路线图位置**：数论与自守形式 · 第三篇（代数数论与类域论）· 第 18 章
> **前置知识**：[第 5 章 伽罗瓦表示与 Artin $L$-函数](./05-galois-representations-artin-l-functions.md)、[第 5s 章 Galois 上同调、Selmer 群与 Euler 系统](./05s-galois-cohomology-selmer-euler-systems.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文](./06-p-adic-numbers-adeles-tate-thesis.md)、[第 17 章 代数数论深化：Dedekind 整环、分歧理论、局部域与单位定理](./17-dedekind-domains-ramification-local-fields.md)。
> **学习目标**：理解类域论的核心使命——**完全用基域 $K$ 自身的数据刻画 $K$ 的一切阿贝尔扩张**；掌握局部 Artin 互反映射、Brauer 群不变同构 $\operatorname{inv}_K\colon \operatorname{Br}(K)\xrightarrow{\sim}\mathbb{Q}/\mathbb{Z}$、Tate 上同调杯积图像与 Lubin–Tate 形式群构造；掌握全局类域论（伊代尔版与理想/射线类群版），显式验证 $K=\mathbb{Q}(\sqrt{-5})$ 的 Hilbert 类域 $H_K = \mathbb{Q}(\sqrt{-5},i)$，一行推出 Kronecker–Weber 定理；掌握 Chebotarev 密度定理的陈述、两步证明骨架与 $S_3$ 扩张 $\mathbb{Q}(\sqrt[3]{2},\omega)/\mathbb{Q}$ 的分裂密度计算。

---

## 1. 一句话总结

**类域论是 20 世纪代数数论的最高成就——它证明了任何局部域或数域 $K$ 的全部阿贝尔扩张（以及素数在其中的分裂律），都完全由 $K$ 自身的乘法群 $K^\times$ 或伊代尔类群 $\mathbb{A}_K^\times / K^\times$ 内在地决定，无需跳出 $K$ 去寻找多项式；而 Chebotarev 密度定理则保证每个共轭类的 Frobenius 元都在素数海中按精确的群论比例均匀出现。**

---

## 2. 中心问题：素数完全分裂的同余刻画

从三个熟悉的问题出发：

1. **高斯整数 $\mathbb{Q}(i)$**：奇素数 $p$ 在 $\mathbb{Z}[i]$ 中分裂（等价于 $p = x^2 + y^2$）$\iff$ $p \equiv 1 \pmod 4$；
2. **分圆域 $\mathbb{Q}(\zeta_m)$**：不整除 $m$ 的素数 $p$ 完全分裂 $\iff$ $p \equiv 1 \pmod m$；
3. **非 UFD 二次域 $K = \mathbb{Q}(\sqrt{-5})$**：哪些素数能表成 $p = x^2 + 5y^2$？答案竟是 $p \equiv 1, 9 \pmod{20}$（而 $p = 2x^2 + 2xy + 3y^2$ 对应 $p \equiv 3, 7 \pmod{20}$）！如果只看 $\mathbb{Q}(\sqrt{-5})$ 中的 $p$ 分裂（$p \equiv 1,3,7,9 \pmod{20}$），我们分不清它究竟对应主理想 $\mathfrak{p} = (x+y\sqrt{-5})$ 还是非主理想类！区分这两者的秘密，恰好需要把 $K$ 再扩一次到 $H_K = \mathbb{Q}(\sqrt{-5}, i)$——一个在 $K$ 上**处处非分歧**的 2 次阿贝尔扩张！

**类域论的总提问**：给定局部域或全局数域 $K$，能否**只用 $K$ 自身的算术数据**，把 $K$ 的所有有限阿贝尔扩张 $L/K$ 及其 Galois 群 $\operatorname{Gal}(L/K)$ 全部分类，并给出素理想在 $L/K$ 中的精确分裂规律？

---

## 3. 局部类域论（Local Class Field Theory）

设 $K$ 是特征 $0$ 的非阿基米德局部域（即 $\mathbb{Q}_p$ 的有限扩张），整数环 $\mathcal{O}_K$，一致化元 $\pi_K$，剩余域 $k_K \cong \mathbb{F}_q$。记 $K^{\mathrm{ab}}$ 为 $K$ 的最大阿贝尔扩张。

### 3.1 局部 Artin 互反映射与存在性定理

**定理（局部类域论主定理）**：存在唯一连续群同态（**局部 Artin 互反映射**）

$$\boxed{\;\theta_K\colon K^\times \longrightarrow \operatorname{Gal}(K^{\mathrm{ab}} / K),\;}$$

满足以下三条核心性质：
1. **归一化（Frobenius 对应一致化元）**：对于任意有限非分歧扩张 $L/K$，$\theta_K(\pi_K)\rvert_L = \operatorname{Frob}_{L/K}$（剩余域上的 $q$ 次幂自同构 $x \mapsto x^q$）；
2. **范数商同构（互反律）**：对任意有限阿贝尔扩张 $L/K$，复合映射 $K^\times \xrightarrow{\theta_K} \operatorname{Gal}(K^{\mathrm{ab}}/K) \twoheadrightarrow \operatorname{Gal}(L/K)$ 是满射，且其核**精确等于范数群 $N_{L/K}(L^\times)$**！从而诱导出典范同构：

$$\boxed{\;K^\times / N_{L/K}(L^\times) \xrightarrow{\;\sim\;} \operatorname{Gal}(L/K);\;}$$

3. **存在性定理**：映射 $L \mapsto N_{L/K}(L^\times)$ 建立起“$K$ 的有限阿贝尔扩张 $L$”与“$K^\times$ 的**有限指标开子群** $U$”之间的一一反序对应（且 $N_{L_1L_2/K} = N_{L_1/K}\cap N_{L_2/K}$）。

> **为什么 $\theta_K$ 本身不是同构，而是带稠密像？**
> 局部域单位群分解为 $K^\times \cong \pi_K^{\mathbb{Z}} \times \mathcal{O}_K^\times$。在 $\operatorname{Gal}(K^{\mathrm{ab}}/K)$ 中，非分歧部分 $\operatorname{Gal}(K^{\mathrm{ur}}/K) \cong \widehat{\mathbb{Z}}$ 是 $\mathbb{Z}$ 的投射有限完备化！因此 $\theta_K$ 把 $\pi_K^{\mathbb{Z}} \cong \mathbb{Z}$ 稠密地打进 $\widehat{\mathbb{Z}}$，同时把紧致的单位群 $\mathcal{O}_K^\times$ **精确同构地**打在惯性群 $I_K^{\mathrm{ab}}$ 上！

### 3.2 上同调骨架：Brauer 群与 Tate 上同调

在现代教材（Neukirch / Serre / Cassels–Fröhlich）中，局部互反律是通过[第 5s 章](./05s-galois-cohomology-selmer-euler-systems.md)的 Galois 上同调证明的：

1. **Brauer 群与不变同构**：对于任意有限 Galois 扩张 $L/K$，二阶 Galois 上同调 $H^2(\operatorname{Gal}(L/K), L^\times)$ 分类了在 $L$ 上分裂的中心单代数（相对 Brauer 群 $\operatorname{Br}(L/K)$）。取全部 $L$ 的直极限得到 $\operatorname{Br}(K) = H^2(G_K, \bar{K}^\times)$。对于非阿基米德局部域，Hasse 证明存在典范同构（**局部不变量映射**）：

$$\boxed{\;\operatorname{inv}_K\colon \operatorname{Br}(K) \xrightarrow{\;\sim\;} \mathbb{Q}/\mathbb{Z},\;}$$

且对任意有限扩张 $L/K$（次数 $n = [L\colon K]$），限制映射使不变元乘 $n$：$\operatorname{inv}_L \circ \operatorname{Res}_{L/K} = n\cdot \operatorname{inv}_K$。因此 $H^2(\operatorname{Gal}(L/K), L^\times) \cong \frac{1}{n}\mathbb{Z}/\mathbb{Z} \cong \mathbb{Z}/n\mathbb{Z}$！

2. **Tate 上同调与杯积同构**：对有限群 $G = \operatorname{Gal}(L/K)$，Tate 上同调 $\widehat{H}^r(G, M)$ 把通常上同调（$r\ge 1$）与同调（$r\le -2$）无缝拼接在一起，且满足：
   - $\widehat{H}^0(G, L^\times) = K^\times / N_{L/K}(L^\times)$；
   - $\widehat{H}^{-2}(G, \mathbb{Z}) \cong H_1(G, \mathbb{Z}) = G^{\mathrm{ab}}$（群 $G$ 的阿贝尔化！）；
   - $\widehat{H}^2(G, L^\times) = H^2(G, L^\times) \cong \mathbb{Z}/n\mathbb{Z}$ 有一个由 $\operatorname{inv}_K(u_{L/K}) = 1/n \bmod 1$ 指定的**典范生成元（基本类）$u_{L/K}$**！

由 **Tate–Nakayama 定理**，与基本类 $u_{L/K}$ 做**杯积（cup product）**诱导所有整数 $r$ 的同构 $\widehat{H}^r(G, \mathbb{Z}) \xrightarrow{\;\sim\;} \widehat{H}^{r+2}(G, L^\times)$！特取 $r = -2$，瞬间获得：

$$\boxed{\;G^{\mathrm{ab}} = \widehat{H}^{-2}(G, \mathbb{Z}) \xrightarrow{\;\cup\, u_{L/K}\;} \widehat{H}^0(G, L^\times) = K^\times / N_{L/K}(L^\times).\;}$$

当 $L/K$ 本身阿贝尔时 $G^{\mathrm{ab}} = G$，其逆映射正是局部 Artin 互反映射 $\theta_K$！

### 3.3 显式构造：$K^{\mathrm{ab}}$ 由 Lubin–Tate 形式群生成

上同调证明极其优美却有些抽象——我们到底能不能像 $\mathbb{Q}(\mu_\infty)$ 生成 $\mathbb{Q}^{\mathrm{ab}}$ 那样，**把 $K^{\mathrm{ab}}$ 的生成元写出来？** 答案是 **Lubin–Tate 理论（1965）**！（这直接呼应[代数几何第 2s 章](../../algebraic-geometry/docs/02s-cm-elliptic-curves-formal-groups.md)里的 CM 椭圆曲线形式群！）

选定一致化元 $\pi = \pi_K$，取任意满足 $f(X) \equiv \pi X \pmod{\deg 2}$ 且 $f(X) \equiv X^q \pmod{\pi}$ 的幂级数（最简单就取**多项式 $f(X) = \pi X + X^q$**！）。Lubin 与 Tate 证明存在唯一的一维形式群律 $F_f(X,Y) \in \mathcal{O}_K[[X,Y]]$ 使 $f$ 成为它的自同态，并构成一个 $\mathcal{O}_K$-模结构（称为 **Lubin–Tate 形式群**）。

令 $\Lambda_{f,n} := \{\alpha \in \mathfrak{m}_{\bar{K}} \colon f^{\circ n}(\alpha) = 0\}$ 为 $f$ 的 $n$ 次迭代零点，并记 $K_{\pi,n} := K(\Lambda_{f,n})$，$K_\pi := \bigcup_{n\ge 1} K_{\pi,n}$。奇迹发生：
- $K_{\pi,n}/K$ 是**完全分歧**的有限阿贝尔扩张，Galois 群同构于 $(\mathcal{O}_K / \pi^n \mathcal{O}_K)^\times$；
- 拼上最大非分歧扩张 $K^{\mathrm{ur}}$，就得到了**整个 $K^{\mathrm{ab}}$**：

$$\boxed{\;K^{\mathrm{ab}} = K^{\mathrm{ur}} \cdot K_\pi.\;}$$

（检核 $K = \mathbb{Q}_p, \pi = p$：取 $f(X) = (1+X)^p - 1 \equiv pX + \cdots + X^p$，它正是乘法形式群 $\mathbb{G}_m$ 的 $p$ 倍映射！其迭代零点正是 $\zeta_{p^n} - 1$，因此 $K_{p,n} = \mathbb{Q}_p(\zeta_{p^n})$——Lubin–Tate 理论正是局部版的 Kronecker–Weber 定理与显式 CM 理论！）

---

## 4. 全局类域论（Global Class Field Theory）

把所有素位 $v$（包括阿基米德无穷远位）的局部 Artin 映射 $\theta_{K_v}$ 拼成一条大河，流向便是全局类域论。回忆[第 6 章](./06-p-adic-numbers-adeles-tate-thesis.md)定义的**伊代尔群** $\mathbb{A}_K^\times$ 与**伊代尔类群** $C_K := \mathbb{A}_K^\times / K^\times$。

### 4.1 伊代尔版主定理与全局互反律

**定理（全局 Artin 互反律与存在性定理）**：对于任意代数数域 $K$，存在唯一连续满同态（**全局 Artin 映射**）

$$\boxed{\;\theta_K\colon \mathbb{A}_K^\times \longrightarrow \operatorname{Gal}(K^{\mathrm{ab}} / K),\qquad \theta_K\big((x_v)_v\big) = \prod_v \theta_{K_v}(x_v),\;}$$

满足：
1. **全局互反律（乘积公式！）**：**$K^\times$（对角嵌入）落在核 $\ker\theta_K$ 内**！即对一切主伊代尔 $a \in K^\times$，

$$\prod_v \theta_{K_v}(a) = 1 \in \operatorname{Gal}(K^{\mathrm{ab}}/K)!$$

（从这个乘积公式，竟然能直接推出二次互反律乃至一切高次幂互反律！）

2. **有限阿贝尔扩张分类**：$\theta_K$ 下降为 $C_K = \mathbb{A}_K^\times / K^\times \twoheadrightarrow \operatorname{Gal}(K^{\mathrm{ab}}/K)$。对任意有限阿贝尔扩张 $L/K$，存在典范同构：

$$\boxed{\;C_K / N_{L/K}(C_L) \xrightarrow{\;\sim\;} \operatorname{Gal}(L/K),\;}$$

并且 $L \mapsto N_{L/K}(C_L)$ 建立起“$K$ 的有限阿贝尔扩张”与“$C_K$ 的**有限指标开子群**”之间的一一反序对应！

3. **与 $\mathrm{GL}_1$ 朗兰兹互反律合龙**：将 $\operatorname{Gal}(K^{\mathrm{ab}}/K)$ 的有限阶特征 $\rho\colon G_K \to \mathbb{C}^\times$ 与 $\theta_K$ 复合，立即得一个有限阶**伊代尔类群 Hecke 特征** $\chi = \rho \circ \theta_K\colon \mathbb{A}_K^\times/K^\times \to \mathbb{C}^\times$，且局部 $L$-因子逐素位相等：$L(s, \rho) = L(s, \chi)$！因此 **Artin 互反律就是 $n=1$ 的朗兰兹互反律**（呼应[第 9 章](./09-langlands-reciprocity-and-grh.md)），并一举证明了所有 **1 维 Artin 猜想**（$L(s,\rho)$ 在非平凡时全平面全纯）！

（局部与全局 Brauer 群之间也有著名的 **Albert–Brauer–Hasse–Noether 正合列**）：

$$0 \longrightarrow \operatorname{Br}(K) \longrightarrow \bigoplus_v \operatorname{Br}(K_v) \xrightarrow{\;\sum_v \operatorname{inv}_{K_v}\;} \mathbb{Q}/\mathbb{Z} \longrightarrow 0.$$

“局部不变元之和为零”正是全局互反律在 $H^2$ 上的化身，同时也包含着[第 19 章](./19-quadratic-forms-hasse-minkowski.md)将证明的 Hasse–Minkowski 二次型定理（$2$-挠部分）！

### 4.2 理想版翻译：射线类群与 Hilbert 类域

对习惯经典理想语言的读者，伊代尔群 $C_K$ 的有限指标开子群可以翻译成一个极具体、极好算的对象——**射线类群（ray class group）**。

一个**模（modulus）** $\mathfrak{m} = \mathfrak{m}_0 \mathfrak{m}_\infty$ 由一个非零整理想 $\mathfrak{m}_0 \subseteq \mathcal{O}_K$ 与若干个**实嵌入** $\mathfrak{m}_\infty$ 的形式乘积组成。记 $I_K^{\mathfrak{m}}$ 为与 $\mathfrak{m}_0$ 互素的分式理想群，$P_K^{\mathfrak{m}}$ 为由满足 $\alpha \equiv 1 \pmod{\mathfrak{m}_0}$（乘法意义：各 $\mathfrak{p}\mid\mathfrak{m}_0$ 上 $v_{\mathfrak{p}}(\alpha-1)\ge v_{\mathfrak{p}}(\mathfrak{m}_0)$）且在每个 $\sigma \in \mathfrak{m}_\infty$ 处满足 $\sigma(\alpha) \gt 0$（全正）的 $\alpha\in K^\times$ 生成的主理想子群。商群

$$\operatorname{Cl}_{\mathfrak{m}}(K) := I_K^{\mathfrak{m}} / P_K^{\mathfrak{m}}$$

总是**有限阿贝尔群**，称为模 $\mathfrak{m}$ 的**射线类群**。全局类域论的理想版断言：
- 存在唯一有限阿贝尔扩张 $K(\mathfrak{m})/K$（**射线类域**），只可能在 $\mathfrak{m}$ 的素位分歧，且 **Artin 符号** $\mathfrak{p} \mapsto \operatorname{Frob}_{\mathfrak{p}} \in \operatorname{Gal}(K(\mathfrak{m})/K)$ 诱导同构 $\operatorname{Cl}_{\mathfrak{m}}(K) \xrightarrow{\sim} \operatorname{Gal}(K(\mathfrak{m})/K)$；
- 特别地，**素理想 $\mathfrak{p}\nmid\mathfrak{m}$ 在 $K(\mathfrak{m})/K$ 中完全分裂 $\iff$ $[\mathfrak{p}] = 1 \in \operatorname{Cl}_{\mathfrak{m}}(K)$**（即 $\mathfrak{p}$ 满足那个精确的同余与符号条件）！

**两大惊天特例！**

**特例 1：Hilbert 类域（取 $\mathfrak{m} = (1)$，空模！）**
此时 $\operatorname{Cl}_{(1)}(K) = \operatorname{Cl}(K)$ 就是普通的**理想类群**！对应的射线类域 $H_K$ 称为 $K$ 的 **Hilbert 类域**：
- 它是 $K$ 的**最大处处非分歧（含无穷远位）阿贝尔扩张**；
- 次数 **$[H_K \colon K] = h_K$**（类数！），且 $\operatorname{Gal}(H_K/K) \cong \operatorname{Cl}(K)$；
- 素理想 $\mathfrak{p} \subset \mathcal{O}_K$ 在 $H_K/K$ 中**完全分裂 $\iff$ $\mathfrak{p}$ 是主理想**！

**算例完整验算：$K = \mathbb{Q}(\sqrt{-5})$ 的 Hilbert 类域是 $H_K = \mathbb{Q}(\sqrt{-5}, i)$！**
我们在[第 17 章](./17-dedekind-domains-ramification-local-fields.md)刚算出 $h_K = 2$。验证 $L := \mathbb{Q}(\sqrt{-5}, i)$ 是否真是 $H_K$：
1. 次数 $[L\colon K] = 2 = h_K$，当然是阿贝尔扩张；
2. 虚二次域没有实嵌入，所以无穷远位自动非分歧；
3. **检验有限素位处处非分歧！** $L$ 既是 $K(\sqrt{-1})$ 又是 $K(\sqrt{5})$（因为 $i\cdot\sqrt{-5} = -\sqrt{5}$！）。
   - 看 $L = K(\sqrt{-1})$：相对判别式因子只可能来自 $2$（因 $\mathbb{Q}(i)$ 仅在 $p=2$ 分歧，判别式 $-4$）；
   - 看 $L = K(\sqrt{5})$：相对判别式因子只可能来自 $5$（因 $\mathbb{Q}(\sqrt{5})$ 仅在 $p=5$ 分歧，判别式 $5$）！
   - 由于 $2$ 与 $5$ 互素，没有任何素理想同时整除 $(2)$ 和 $(5)$，因此 **$L/K$ 的相对判别式必为 $(1)$——在一切有限素位处处非分歧！**
4. 于是 $L = \mathbb{Q}(\sqrt{-5}, i)$ 必是 $K = \mathbb{Q}(\sqrt{-5})$ 的 **Hilbert 类域**！现在回头秒解第 2 节之谜：奇素数 $p \ne 5$ 表为 $p = x^2 + 5y^2 \iff$ $p$ 在 $K$ 中分解为主理想 $\mathfrak{p}\overline{\mathfrak{p}} \iff$ $\mathfrak{p}$ 在 $H_K/K$ 中完全分裂 $\iff$ $p$ 在 $\mathbb{Q}(i)$ 与 $\mathbb{Q}(\sqrt{5})$ 中**都**分裂 $\iff$ $\left(\frac{-1}{p}\right) = 1$ 且 $\left(\frac{5}{p}\right) = 1 \iff$ **$p \equiv 1, 9 \pmod{20}$**！（若 $p \equiv 3, 7 \pmod{20}$，则 $\left(\frac{-5}{p}\right)=1$ 但 $\left(\frac{-1}{p}\right)=-1$，故 $p$ 分裂为非主理想，表成 $2x^2+2xy+3y^2$！）

**特例 2：Kronecker–Weber 定理（取 $K = \mathbb{Q}$！）**
对于 $K = \mathbb{Q}$，取模 $\mathfrak{m} = (m)\cdot\infty$（强制生成元为正数！），算一下射线类群：

$$\operatorname{Cl}_{(m)\infty}(\mathbb{Q}) \cong (\mathbb{Z}/m\mathbb{Z})^\times \cong \operatorname{Gal}\big(\mathbb{Q}(\zeta_m) / \mathbb{Q}\big)!$$

由于每个有限阿贝尔扩张 $L/\mathbb{Q}$ 的导子必整除某个 $(m)\infty$（故 $L$ 必落在对应的射线类域内），**一行推出 Kronecker–Weber 定理**：

$$\boxed{\;\mathbb{Q} \text{ 的每一个有限阿贝尔扩张都包含在某个分圆域 } \mathbb{Q}(\zeta_m) \text{ 中，即 } \mathbb{Q}^{\mathrm{ab}} = \mathbb{Q}(\mu_\infty).\;}$$

---

## 5. Chebotarev 密度定理（1922）

对于任意有限 Galois 扩张 $L/K$（**不再限制阿贝尔！**），一个未分歧素理想 $\mathfrak{p}$ 的 Frobenius 元 $\operatorname{Frob}_{\mathfrak{p}}$ 在 $G = \operatorname{Gal}(L/K)$ 中确定了一个**共轭类** $C \subseteq G$（[第 5 章](./05-galois-representations-artin-l-functions.md)）。每个共轭类出现的频率是多少？

**定理（Chebotarev 密度定理，1922）**：设 $L/K$ 为有限 Galois 扩张，Galois 群 $G = \operatorname{Gal}(L/K)$，共轭类 $C \subseteq G$。则满足 $\operatorname{Frob}_{\mathfrak{p}} \in C$ 的素理想集合具有**自然密度**（也具 Dirichlet 密度）：

$$\boxed{\;\delta\big(\{\mathfrak{p} \subset \mathcal{O}_K \colon \operatorname{Frob}_{\mathfrak{p}} \in C\}\big) = \frac{\lvert C \rvert}{\lvert G \rvert}.\;}$$

（即随着 $x \to \infty$，$\frac{\lvert\{\mathfrak{p}\colon N(\mathfrak{p})\le x,\; \operatorname{Frob}_{\mathfrak{p}}\in C\}\rvert}{\lvert\{\mathfrak{p}\colon N(\mathfrak{p})\le x\}\rvert} \longrightarrow \frac{\lvert C\rvert}{\lvert G\rvert}$。）

### 5.1 完整两步证明骨架

**第一步：先证阿贝尔情形（用 Hecke $L$-函数非零性 $L(1,\chi) \ne 0$！）**
若 $G = \operatorname{Gal}(L/K)$ 是阿贝尔群，则每个共轭类只含单个元素 $C = \{\sigma\}$。利用有限阿贝尔群特征 $\chi \in \widehat{G}$ 的正交性：

$$\sum_{\substack{\mathfrak{p} \nmid \mathfrak{m} \\ \operatorname{Frob}_{\mathfrak{p}} = \sigma}} \frac{1}{N(\mathfrak{p})^s} = \frac{1}{\lvert G \rvert} \sum_{\chi \in \widehat{G}} \bar{\chi}(\sigma) \sum_{\mathfrak{p} \nmid \mathfrak{m}} \frac{\chi(\operatorname{Frob}_{\mathfrak{p}})}{N(\mathfrak{p})^s}.$$

在 $s \to 1^+$ 时，每个内层和与 $\ln L(s, \chi)$ 只差一个绝对收敛（从而有界）的素理想幂尾巴：
- 对**主特征 $\chi = \chi_0$**：$L(s,\chi_0) = \zeta_K(s)\cdot(\text{有限因子})$ 在 $s=1$ 有**一阶极点**，故 $\ln L(s,\chi_0) = \ln\frac{1}{s-1} + O(1)$！
- 对**非主特征 $\chi \ne \chi_0$**：由全局类域论 Artin 互反律，$\chi$ 对应某个非平凡 Hecke 特征（射线类特征），$L(s,\chi)$ 在 $s=1$ 全纯且 **$L(1,\chi) \ne 0$**（与 Dirichlet $L(1,\chi)\ne 0$ 完全同法：用 $\zeta_L(s) = \prod_{\chi\in\widehat{G}} L(s,\chi)$ 在 $s=1$ 只具有一阶极点！），故 $\ln L(s,\chi) = O(1)$！

两端同除以 $\sum_{\mathfrak{p}} N(\mathfrak{p})^{-s} = \ln\frac{1}{s-1} + O(1)$ 并令 $s \to 1^+$，立即得出 Dirichlet 密度恰为 $\frac{1}{\lvert G\rvert}$！（自然密度版本通过 Wiener–Ikehara 或 Perron 围道移线获得。）

**第二步：一般非阿贝尔 $G$ 归约到循环子扩张 $L / L^H$！（神来之笔）**
任意取元素 $g \in C$，令 $H := \langle g \rangle \subseteq G$ 为由 $g$ 生成的**循环子群**，取中间固定域 $F := L^H$！
- **关键观察**：扩张 $L / F$ 的 Galois 群恰为 $H = \langle g \rangle$，它是**阿贝尔群（甚至循环群）**！因此第一步可以直接应用于 $L/F$，给出 $F$ 中满足 $\operatorname{Frob}_{\mathfrak{P}}(L/F) = g$ 的素理想 $\mathfrak{P}$ 的密度为 $\frac{1}{\lvert H\rvert}$！
- **计数对账**：一个未分歧的 $K$-素理想 $\mathfrak{p}$ 满足 $\operatorname{Frob}_{\mathfrak{p}}(L/K) \in C$，看它在中间域 $F$ 上所有剩余次数 $f(\mathfrak{P}/\mathfrak{p}) = 1$（因而贡献密度！）的素理想 $\mathfrak{P}\mid\mathfrak{p}$ 的个数：用群作用轨道-稳定子定理一算，每个这样的 $\mathfrak{p}$ 上方恰好躺着 $\frac{\lvert C_G(g)\rvert}{\lvert H\rvert}$ 个满足 $\operatorname{Frob}_{\mathfrak{P}}(L/F) = g$ 的素理想 $\mathfrak{P}$！（其中 $C_G(g)$ 是 $g$ 的中心化子，且 $\lvert C\rvert = \lvert G\rvert / \lvert C_G(g)\rvert$。）

于是 $\mathfrak{p}$ 的密度等于 $\mathfrak{P}$ 的密度除以重数：

$$\delta\big(\operatorname{Frob}_{\mathfrak{p}} \in C\big) = \frac{1 / \lvert H \rvert}{\lvert C_G(g)\rvert / \lvert H\rvert} = \frac{1}{\lvert C_G(g)\rvert} = \frac{\lvert C \rvert}{\lvert G \rvert}!$$

（$\lvert H\rvert$ 干净利落地消掉了！注意这一步丝毫不需要知道 Artin 猜想或高维 $L$-函数全纯性——只用了阿贝尔情形的 $L(1,\chi)\ne 0$！）

### 5.2 两大经典应用

1. **还原 Dirichlet 等差数列素数定理**：取 $L = \mathbb{Q}(\zeta_m)$、$K = \mathbb{Q}$，则 $G \cong (\mathbb{Z}/m\mathbb{Z})^\times$，且 $\operatorname{Frob}_p = (p \bmod m)$。每个 $a\in(\mathbb{Z}/m\mathbb{Z})^\times$ 独占一个单元素共轭类，故素数满足 $p \equiv a \pmod m$ 的密度恰好为 $\frac{1}{\varphi(m)}$！

2. **非阿贝尔算例：$S_3$ 扩张 $L = \mathbb{Q}(\sqrt[3]{2}, \omega)$（$\omega = e^{2\pi i/3}$）的分裂密度！**
   $G = \operatorname{Gal}(L/\mathbb{Q}) \cong S_3$（阶为 $6$），共有三个共轭类，对应多项式 $x^3 - 2 \pmod p$（$p \ne 2, 3$）的全部三种分解模式：

| 共轭类 $C \subset S_3$ | 置换轮换型 | 大小 $\lvert C\rvert$ | $x^3 - 2 \bmod p$ 分解 | 素数示例（见[第 17 章](./17-dedekind-domains-ramification-local-fields.md)） | Chebotarev 密度 |
| --- | --- | --- | --- | --- | --- |
| $\{e\}$（恒等） | $(1)(1)(1)$ | $1$ | 分裂成 $3$ 个一次因子 | $p = 31$（$31 = 2^2 + 27\cdot 1^2$） | **$1/6$** |
| 对换类 $\{(12),(13),(23)\}$ | $(2)(1)$ | $3$ | 一次 $\times$ 二次 | $p = 5, 11$ | **$3/6 = 1/2$** |
| $3$-轮换类 $\{(123),(132)\}$ | $(3)$ | $2$ | 不可约三次 | $p = 7, 13$ | **$2/6 = 1/3$** |

检验总和：$\frac{1}{6} + \frac{1}{2} + \frac{1}{3} = 1$！

---

## 小结

- **局部类域论**：$\theta_K\colon K^\times \to \operatorname{Gal}(K^{\mathrm{ab}}/K)$ 给出 $K^\times/N_{L/K}(L^\times)\xrightarrow{\sim}\operatorname{Gal}(L/K)$；上同调由 $\operatorname{inv}_K\colon \operatorname{Br}(K)\xrightarrow{\sim}\mathbb{Q}/\mathbb{Z}$ 与 Tate 杯积支撑；显式生成元由 Lubin–Tate 形式群 $K^{\mathrm{ab}} = K^{\mathrm{ur}}\cdot K_\pi$ 给出。
- **全局类域论**：伊代尔版 $C_K/N_{L/K}(C_L)\xrightarrow{\sim}\operatorname{Gal}(L/K)$ 统一了乘积公式、Artin 互反律与 $\mathrm{GL}_1$ 朗兰兹互反律；理想版通过射线类群 $\operatorname{Cl}_{\mathfrak{m}}(K)$ 给出 Hilbert 类域（如 $H_{\mathbb{Q}(\sqrt{-5})}=\mathbb{Q}(\sqrt{-5},i)$）与 Kronecker–Weber 定理。
- **Chebotarev 密度定理**：$\delta(\operatorname{Frob}_{\mathfrak{p}}\in C) = \lvert C\rvert / \lvert G\rvert$，先证阿贝尔情形（靠 $L(1,\chi)\ne 0$），再经循环子扩张 $L/L^{\langle g\rangle}$ 神奇归约到一般非阿贝尔群。

---

## 自检问题

1. **在局部类域论中，验证 $\mathbb{Q}_p^\times / (\mathbb{Q}_p^\times)^2$（对奇素数 $p$）的阶为 $4$，并指出其全部三个二次扩张（一个非分歧、两个分歧）各自对应的指标 $2$ 范数子群。**

<details markdown="1">
<summary>点击显示答案</summary>

对奇素数 $p$，$\mathbb{Q}_p^\times = p^{\mathbb{Z}} \times \mathbb{Z}_p^\times$。由 Hensel 引理（[第 17 章](./17-dedekind-domains-ramification-local-fields.md)），$\mathbb{Z}_p^\times / (\mathbb{Z}_p^\times)^2 \cong \mathbb{F}_p^\times / (\mathbb{F}_p^\times)^2 \cong \mathbb{Z}/2\mathbb{Z}$（生成元是任一模 $p$ 非二次剩余 $u\in\mathbb{Z}_p^\times$）。故

$$\mathbb{Q}_p^\times / (\mathbb{Q}_p^\times)^2 = \langle p, u \rangle \cong (\mathbb{Z}/2\mathbb{Z})^2,$$

阶为 $4$！它恰好有 $3$ 个指标为 $2$ 的开子群（对应全部 $3$ 个二次扩张，由局部存在性定理一一匹配）：
1. **$\langle (\mathbb{Q}_p^\times)^2,\, u \rangle = p^{2\mathbb{Z}} \times \mathbb{Z}_p^\times$**：包含整个单位群 $\mathbb{Z}_p^\times$（惯性群为平凡！），故对应唯一的**非分歧二次扩张** $\mathbb{Q}_p(\sqrt{u})$！
2. **$\langle (\mathbb{Q}_p^\times)^2,\, p \rangle$**：对应分歧二次扩张 $\mathbb{Q}_p(\sqrt{p})$（直接验证 $N(a+b\sqrt{p}) = a^2 - pb^2$，取 $a=0,b=1$ 得 $-p$，若 $-1$ 为平方则包含 $p$）；
3. **$\langle (\mathbb{Q}_p^\times)^2,\, up \rangle$**：对应另一个分歧二次扩张 $\mathbb{Q}_p(\sqrt{up})$（当 $-1$ 非平方时，上面两个扩张的范数群按 $p$ 与 $up$ 的归属对换）。

</details>

2. **用局部互反律与 $\mathbb{Q}_p^\times$ 解释：为什么对全局域 $K$，$\operatorname{Gal}(K^{\mathrm{ab}}/K)$ 的任意有限商 $\operatorname{Gal}(L/K)$ 里，素理想 $\mathfrak{p}$ 非分歧 $\iff$ 局部单位群 $\mathcal{O}_{K_{\mathfrak{p}}}^\times \subseteq N_{L_{\mathfrak{P}}/K_{\mathfrak{p}}}(L_{\mathfrak{P}}^\times)$？**

<details markdown="1">
<summary>点击显示答案</summary>

局部互反律 $\theta_{K_{\mathfrak{p}}}\colon K_{\mathfrak{p}}^\times \twoheadrightarrow \operatorname{Gal}(L_{\mathfrak{P}}/K_{\mathfrak{p}})$ 的核恰为 $N_{L_{\mathfrak{P}}/K_{\mathfrak{p}}}(L_{\mathfrak{P}}^\times)$，且它把单位群 $\mathcal{O}_{K_{\mathfrak{p}}}^\times$ 精确映成**惯性群 $I(L_{\mathfrak{P}}/K_{\mathfrak{p}})$**！（这是因为局部扩张的任意非分歧子扩张，其单位范数映射 $N\colon \mathcal{O}_E^\times \to \mathcal{O}_F^\times$ 都是满射，从而 $\mathcal{O}_{K_{\mathfrak{p}}}^\times$ 在 $K_{\mathfrak{p}}^{\mathrm{ur}}$ 上的像恒为 $1$。）

因此：$\mathfrak{p}$ 在 $L/K$ 中非分歧 $\iff$ 惯性群 $I(L_{\mathfrak{P}}/K_{\mathfrak{p}}) = \{1\} \iff \theta_{K_{\mathfrak{p}}}(\mathcal{O}_{K_{\mathfrak{p}}}^\times) = \{1\} \iff \mathcal{O}_{K_{\mathfrak{p}}}^\times \subseteq \ker\theta_{K_{\mathfrak{p}}} = N_{L_{\mathfrak{P}}/K_{\mathfrak{p}}}(L_{\mathfrak{P}}^\times)$！

</details>

3. **仿照正文验证 $H_{\mathbb{Q}(\sqrt{-5})} = \mathbb{Q}(\sqrt{-5}, i)$ 的思路，证明二次域 $K = \mathbb{Q}(\sqrt{-23})$（已知 $h_K = 3$）的 Hilbert 类域是 $H_K = K(\alpha)$，其中 $\alpha$ 是 $f(x) = x^3 - x - 1 = 0$ 的一个根！（提示：计算 $f(x)$ 的判别式 $\mathrm{disc}(x^3 + px + q) = -4p^3 - 27q^2$。）**

<details markdown="1">
<summary>点击显示答案</summary>

计算 $f(x) = x^3 - x - 1$ 的判别式：

$$\mathrm{disc}(f) = -4(-1)^3 - 27(-1)^2 = 4 - 27 = -23!$$

设 $F = \mathbb{Q}(\alpha)$（次数 $3$，因 $f$ 模 $2$ 为 $x^3+x+1$ 不可约），因 $-23$ 无平方因子，必有 $D_F = -23$，故 $F$ 的伽罗瓦闭包恰为 $L = \mathbb{Q}(\sqrt{-23}, \alpha) = K(\alpha)$！因为 $\mathrm{disc}(f) = -23$ 是 $K = \mathbb{Q}(\sqrt{-23})$ 的判别式，说明 $S_3$ 扩张 $L/\mathbb{Q}$ 唯一可能分歧的素数是 $p=23$，且在 $L/K$ 中验算分歧指数：
- 由于 $p=23$ 在 $K/\mathbb{Q}$ 中已有分歧指数 $2$，而在 $F = \mathbb{Q}(\alpha)$ 中 $x^3 - x - 1 \equiv (x - 10)^2(x - 3) \pmod{23}$（验证：$1000-10-1=989=43\cdot 23$，导数 $3\cdot 100-1=299=13\cdot 23$，$3^3-3-1=23$），说明在 $F/\mathbb{Q}$ 中 $23$ 的最大分歧指数为 $2$！
- 按 Abhyankar 引理（或比较 $L = KF$ 上 $23$ 的惯性群阶：在 $F$ 处为 $2$、在 $K$ 处为 $2$、两者均驯分歧因 $23 \nmid 2$，故合成域 $L$ 中 $23$ 的分歧指数仍为 $\mathrm{lcm}(2,2) = 2$！），所以 $e(L/K, \mathfrak{p}_{23}) = 2/2 = 1$！

于是 $L/K$ 是**处处非分歧**的 $3$ 次循环（阿贝尔）扩张！由于 $h_K = 3 = [L\colon K]$，它必是 $K = \mathbb{Q}(\sqrt{-23})$ 的整个 Hilbert 类域 $H_K$！

</details>

4. **用 $\mathbb{Q}$ 上的 Chebotarev 密度定理的 $S_3$ 算例核验：素数 $p = 31$ 在 $x^3 - 2 \pmod{31}$ 下分裂成几个一次因子？并验证它确实能表成 $p = x^2 + 27y^2$（$2$ 是模 $31$ 的立方剩余）。**

<details markdown="1">
<summary>点击显示答案</summary>

首先验证 $31 = 2^2 + 27 \cdot 1^2 = 4 + 27$！
其次在 $\mathbb{F}_{31}^\times$（阶为 $30$）中检验 $2$ 是否为立方剩余：由 Euler 判别法，$2$ 是立方剩余 $\iff 2^{30/3} = 2^{10} \equiv 1 \pmod{31}$！直接算：

$$2^5 = 32 \equiv 1 \pmod{31} \implies 2^{10} = (2^5)^2 \equiv 1 \pmod{31}!$$

而且 $31 \equiv 1 \pmod 3$ 保证 $\mathbb{F}_{31}$ 含三次单位根 $\omega$（例如 $5^3 = 125 = 4\cdot 31 + 1 \equiv 1\pmod{31}$）！找一个根：$4^3 = 64 = 2\cdot 31 + 2 \equiv 2 \pmod{31}$！乘上三次单位根 $5$ 和 $25$ 得到全部三个互异根：$4,\; 20,\; 100 \equiv 7 \pmod{31}$！

验证：$(x - 4)(x - 7)(x - 20) \equiv x^3 - 31x^2 + (28+80+140)x - 560 = x^3 - 31x^2 + 248x - 560 \equiv x^3 - 2 \pmod{31}$（因 $248 = 8\cdot 31$ 且 $-560 = -18\cdot 31 - 2$）！因此 $p=31$ 在 $\mathbb{Q}(\sqrt[3]{2}, \omega)$ 中完全分裂，对应 $S_3$ 中密度为 $1/6$ 的恒等共轭类 $\{e\}$！

</details>

5. **在 Chebotarev 密度定理的证明中，为什么第一步“阿贝尔情形”必须用到 $L(1,\chi)\ne 0$？如果假设存在某个非主特征 $\chi$ 使 $L(1,\chi) = 0$，推导公式会出什么荒谬结果？**

<details markdown="1">
<summary>点击显示答案</summary>

正交性公式给出（令 $s \to 1^+$）：

$$\sum_{\operatorname{Frob}_{\mathfrak{p}} = \sigma} \frac{1}{N(\mathfrak{p})^s} = \frac{1}{\lvert G\rvert} \left(\ln L(s,\chi_0) + \sum_{\chi \ne \chi_0} \bar{\chi}(\sigma)\ln L(s,\chi)\right) + O(1).$$

若某个非主特征 $\chi_1$ 在 $s=1$ 处有 $m \ge 1$ 阶零点，则 $\ln L(s,\chi_1) = m\ln(s-1) + O(1) = -m\ln\frac{1}{s-1} + O(1)$！代入 $\sigma = 1$（恒等元，此时所有 $\bar{\chi}(1) = 1$）得

$$\sum_{\operatorname{Frob}_{\mathfrak{p}} = 1} \frac{1}{N(\mathfrak{p})^s} = \frac{1 - m}{\lvert G\rvert} \ln\frac{1}{s-1} + O(1)$$

(若再同时存在多个特征在 $s=1$ 有零点，总系数甚至会变为严格负值 $\frac{1 - \sum m_\chi}{\lvert G\rvert} \lt 0$，与左侧非负级数直接矛盾！）。事实上，正是因为 $\zeta_L(s) = \zeta_K(s)\prod_{\chi\ne\chi_0} L(s,\chi)$ 在 $s=1$ 必有**一阶极点**（由 Dedekind 解析类数公式留数严格为正），如果任何 $L(1,\chi_1) = 0$ 就会把 $\zeta_K(s)$ 的一阶极点抵消掉，直接导致 $\zeta_L(s)$ 在 $s=1$ 全纯——矛盾！所以 $L(1,\chi)\ne 0$ 必然成立。

</details>

---

## 参考

- J. Neukirch, *Algebraic Number Theory*, Springer GTM 322 (1999), Ch. V（局部类域论与 Lubin–Tate 理论）、Ch. VI（全局类域论）、Ch. VII §13（Chebotarev 密度定理）。
- J. W. S. Cassels & A. Fröhlich (eds.), *Algebraic Number Theory*, Academic Press (1967), Ch. VI–VII（Tate 与 Serre 撰写的经典上同调类域论讲义）。
- D. A. Cox, *Primes of the Form $x^2 + ny^2$*, 2nd ed., Wiley (2013), Ch. 5–9（用具体二次型问题串讲 Hilbert 类域与射线类域的绝佳读物）。
- J. S. Milne, *Class Field Theory*（在线免费经典讲义，含局部/全局类域论与 Brauer 群完整证明）。
