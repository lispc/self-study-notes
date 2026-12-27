# 超弦理论：RNS 世界面超对称、GSO 投影与五种十维超弦

> **路线图位置**：弦论、共形场论与扭量几何 · 第三部分（弦论、D-膜与全息对偶）· 第 7 章
> **前置知识**：[第 1 章 2D CFT](./01-two-dimensional-cft.md)、[第 2 章 高维旋量与超对称](./02-supersymmetry-high-dim-spinors.md)、[第 6 章 玻色弦](./06-bosonic-string-polyakov-critical-dim.md)、[QFT 第 6 阶段（反常消除）](../../qft-sm/docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)。
> **学习目标**：掌握 RNS 世界面超对称与临界维数 **$D = 10$** 的推导；分清 NS（时空玻色子，$a_{\mathrm{NS}} = 1/2$）与 R（时空费米子，$a_{\mathrm{R}} = 0$，零模构成 10D Clifford 代数！）两个边界扇区；精通 **GSO 投影**如何一箭三雕（消除快子 + 保持模不变 + 涌现 10D 时空超对称 $8_v = 8_s$！）；熟记并对比**五种自洽 10 维超弦理论**（IIA、IIB、I、杂化 $\mathrm{SO}(32)$、杂化 $E_8\times E_8$），理解 **Green–Schwarz 反常消除**为何精准锁死维度 $496$！

---

## 1. 一句话总结

**玻色弦 ($D=26$) 有两个致命缺陷：真空不稳定的快子、以及完全没有费米子（构不成物质！）。RNS 超弦给世界面装上超伴子 $\psi^\mu$，把临界维数降到天选的 $D = 10$，再用一记优雅的 GSO 投影同时斩杀快子、保住环面模不变性、并变出精确相等的玻色/费米无质量自由度 $8_v = 8_s$——最终配合 Green–Schwarz 反常消除，宇宙中自洽的 10 维超弦恰好不多不少只有五种！**

---

## 2. RNS 世界面超对称与临界维数 $D = 10$

在 **Ramond–Neveu–Schwarz（RNS）** 形式中，我们在二维世界面上给每个时空坐标玻色子 $X^\mu(\tau,\sigma)$ 配上一位**二维 Majorana 费米子超伴子** $\psi^\mu(\tau,\sigma)$（注意 $\psi^\mu$ 是**时空矢量**、**世界面旋量**！）。平坦共形规范下的世界面作用量为：

$$S_{\mathrm{RNS}} = -\frac{1}{4\pi\alpha'}\int \mathrm{d}^2\sigma\,\big(\partial_a X^\mu \partial^a X_\mu - i\,\bar\psi^\mu \rho^a \partial_a \psi_\mu\big),$$

其中 $\rho^a$ 是二维世界面 $\gamma$-矩阵。

**一秒锁定临界维数 $D = 10$！**
直接调用[第 1 章](./01-two-dimensional-cft.md)算透的全部中心荷：
- 每个时空维度含 $1$ 个玻色子（$c = 1$）+ $1$ 个 Majorana 费米子（$c = 1/2$），共 $c = \frac{3}{2}$ $\implies$ $c_{\mathrm{matter}} = \frac{3}{2} D$；
- 重参数化鬼场 $(b, c)$（权重 $(2, -1)$）贡献 $c_{bc} = -26$；
- 局域世界面超对称的 Faddeev–Popov **玻色超鬼场 $(\beta, \gamma)$**（权重 $(3/2, -1/2)$）贡献 $c_{\beta\gamma} = +11$！

要求总量子 Weyl/超共形反常为零：

$$\boxed{\;c_{\mathrm{tot}} = \frac{3}{2}D - 26 + 11 = \frac{3}{2}D - 15 = 0 \implies D = 10!}$$

（这恰恰与[第 2 章](./02-supersymmetry-high-dim-spinors.md) Bott 周期表里 **Majorana–Weyl 旋量存在并实现壳上 $8=8$ 匹配**的天选维数 $D = 10$ 不谋而合！）

---

## 3. 两个边界扇区：NS（玻色子）与 R（费米子）

由于世界面作用量对费米子是双线性的（$\bar\psi\partial\psi$），闭合弦绕一圈 $\sigma \mapsto \sigma + 2\pi$（或开弦两端匹配）时，费米子 $\psi^\mu$ 允许**差一个正负号**！这立刻把希尔伯特空间劈成两个完全不同的物理世界（以右行模 $\psi_+^\mu$ 为例，左行 $\psi_-^\mu$ 完全平行）：

### 3.1 Neveu–Schwarz（NS）扇区：反周期 $\Rightarrow$ 时空玻色子

$$\psi_+^\mu(\tau, \sigma + 2\pi) = -\psi_+^\mu(\tau, \sigma) \implies \text{半整数模 } b_r^\mu \quad \left(r \in \mathbb{Z} + \frac{1}{2}\right), \qquad \{b_r^\mu, b_s^\nu\} = \eta^{\mu\nu}\delta_{r+s, 0}.$$

- **零点能 $a_{\mathrm{NS}}$**（光锥规范共 $D - 2 = 8$ 个横向方向；用 $\zeta$-正则化，每个横向玻色子贡献 $\frac{1}{24}$，每个反周期半整数费米子贡献 $-\frac{1}{2}\sum_{n=0}^\infty(n+\frac{1}{2}) = +\frac{1}{48}$！）：

$$\boxed{\;a_{\mathrm{NS}} = (D - 2)\left(\frac{1}{24} + \frac{1}{48}\right) = \frac{D - 2}{16} \;\xrightarrow{\,D=10\,}\; \frac{1}{2}!}$$

（验算：Hurwitz $\zeta$ 函数满足 $\zeta(s, \frac{1}{2}) = (2^s - 1)\zeta(s)$，代入 $s = -1$ 得 $(\frac{1}{2} - 1)(-\frac{1}{12}) = +\frac{1}{24}$；乘以 $-\frac{1}{2}$ 得 $-\frac{1}{48}$，故偏移常数 $-a$ 中的 $a$ 贡献 $+\frac{1}{48}$！）

- **开弦 NS 谱**（$\alpha' M^2 = N - \frac{1}{2}$）：
  - $N = 0$：真空 $\lvert 0\rangle_{\mathrm{NS}}$ 是标量**快子**（$\alpha' M^2 = -\frac{1}{2} \lt 0$！）；
  - $N = \frac{1}{2}$：第一激发态 $b_{-1/2}^i \lvert 0\rangle_{\mathrm{NS}}$ 是严格**无质量矢量**（$\mathrm{SO}(8)$ 的 **$8_v$** 表示，$8$ 个自由度！）。

### 3.2 Ramond（R）扇区：周期 $\Rightarrow$ 时空费米子

$$\psi_+^\mu(\tau, \sigma + 2\pi) = +\psi_+^\mu(\tau, \sigma) \implies \text{整数模 } d_n^\mu \quad (n \in \mathbb{Z}), \qquad \{d_m^\mu, d_n^\nu\} = \eta^{\mu\nu}\delta_{m+n, 0}.$$

- **零点能 $a_{\mathrm{R}}$**：每个横向玻色子贡献 $+\frac{1}{24}$，每个整数模费米子贡献 $-\frac{1}{24}$，**玻色-费米零点能精准完全抵消！**

$$\boxed{\;a_{\mathrm{R}} = (D - 2)\left(\frac{1}{24} - \frac{1}{24}\right) \equiv 0!}$$

- **零模 $d_0^\mu$ 的惊人身份**：令 $m = n = 0$，得 $\{d_0^\mu, d_0^\nu\} = \eta^{\mu\nu}$！乘以 $\sqrt{2}$ 即 **10 维 Clifford 代数 $\{\Gamma^\mu, \Gamma^\nu\} = 2\eta^{\mu\nu}$**（[第 2 章](./02-supersymmetry-high-dim-spinors.md)）！因此 **Ramond 基态 $\lvert 0\rangle_{\mathrm{R}}$ 不是标量，而是一个 10 维时空旋量（无质量费米子，$\alpha' M^2 = N = 0$！）**！按小群 $\mathrm{SO}(8)$ 的手性（$\Gamma_* = \pm 1$）裂成两套 $8$ 维 Weyl 旋量：**$8_s \oplus 8_c$**（共 $16$ 个态！）。

---

## 4. GSO 投影（1976）：一箭三雕的终极魔法

目前无质量层看起来不太对劲：NS 扇区既有快子又有 $8_v$（$8$ 玻色）；R 扇区却有 $8_s \oplus 8_c$（$16$ 费米）——**自由度不相等，还有快子！**

1976 年 **Gliozzi–Scherk–Olive（GSO）** 挥出了神来一笔：定义世界面费米子数算符 $(-1)^F$（每个 $b_r, d_n$ 携带 $-1$ 荷，规定 NS 真空为 **$-1$**，R 真空按手性 $\Gamma_* = \pm 1$ 区分），**强制截断到单一投影扇区**：

$$\boxed{\;\text{NS 扇区只留 } (-1)^F = +1 \quad (\text{NS}+); \qquad \text{R 扇区只留 } \Gamma_* = +1 \text{ (R}+) \text{ 或 } \Gamma_* = -1 \text{ (R}-)!}$$

**同时降临三大奇迹！**
1. **一刀斩死快子！** $\lvert 0\rangle_{\mathrm{NS}}$ 的 $(-1)^F = -1$ 被直接投影掉！最低态变成 $b_{-1/2}^i\lvert 0\rangle_{\mathrm{NS}}$（$(-1)^F = (-1)(-1) = +1$！），**整个能谱从此 $M^2 \ge 0$ 无任何快子！**
2. **涌现 10D 时空超对称！** 无质量层只剩下玻色 **$8_v$** 与单一手性费米 **$8_s$**（或 $8_c$）——**$8 = 8$ 精确相等！**（而且可以用 **Jacobi 神奇恒等式 / æquatio identica satis abstrusa** 验证**每一个高激发质量层**的玻色与费米态数都严格相等！）：

$$\boxed{\;\vartheta_3(0,\tau)^4 - \vartheta_4(0,\tau)^4 - \vartheta_2(0,\tau)^4 \equiv 0!}$$

3. **环面配分函数严格 $\mathrm{SL}_2(\mathbb{Z})$ 模不变！**（如果只留 NS 不留 R，或不做 GSO 投影，一圈环面配分函数都会破坏模不变性！正是 **GSO 投影后的 NS+ 与 R± 组合**才精确闭合成模不变配分函数！）

---

## 5. 五种自洽的十维超弦理论

对于闭弦，左行与右行世界面彼此独立，各需做一次 GSO 投影！加上定向反演与左右杂交的巧妙选项，辅以 **Green–Schwarz 反常消除**，数学上自洽的 10 维超弦理论**不多不少正好有五种**：

| 理论 | 弦类型 | 10D 超对称 | 规范群 | 无质量闭弦玻色场（NS-NS + RR） | 特点 |
| --- | --- | --- | --- | --- | --- |
| **Type IIA** | 定向闭弦 | $\mathcal{N}=(1,1)$（非手性） | 无（含 $C_1$） | $G,B,\Phi$ + **$C_1, C_3$**（奇） | 左右 R 投影**相反** $(8_v\oplus 8_s)\otimes(8_v\oplus 8_c)$；强耦合 = **11D M-理论**！ |
| **Type IIB** | 定向闭弦 | $\mathcal{N}=(2,0)$（手性） | 无 | $G,B,\Phi$ + **$C_0, C_2, C_4^+$**（偶） | 左右 R 投影**相同** $(8_v\oplus 8_s)\otimes(8_v\oplus 8_s)$；自对偶 $C_4^+$；**AdS$_5\times S^5$** 舞台！ |
| **Type I** | 非定向开+闭 | $\mathcal{N}=1$ | **$\mathrm{SO}(32)$** | $G,\Phi, C_2$（闭）+ $A_\mu$（开） | IIB 的世界面定向反演 $\Omega$ 商 + $32$ 个 Chan–Paton 指标 |
| **Heterotic $\mathrm{SO}(32)$** | 定向闭弦 | $\mathcal{N}=1$ | **$\mathrm{SO}(32)$** | $G,B,\Phi$ + $A_\mu$ | 左 26D 玻色 + 右 10D 超弦；$\Gamma_{16}$ 偶自对偶格 |
| **Heterotic $E_8\times E_8$** | 定向闭弦 | $\mathcal{N}=1$ | **$E_8\times E_8$** | $G,B,\Phi$ + $A_\mu$ | 左 26D 玻色 + 右 10D 超弦；$\Gamma_8\oplus\Gamma_8$ 格；CY 紧化明星！ |

### 5.1 杂化弦（Heterotic String）的神来之笔

1985 年 Gross–Harvey–Martinec–Rohm 意识到：在闭弦中，左行模与右行模是**完全解耦**的！那干脆让：
- **右行**跑在 $D = 10$ **超弦**里（$c_R = 15$）；
- **左行**跑在 $D = 26$ **玻色弦**里（$c_L = 26$）！

多出来的 $26 - 10 = \mathbf{16}$ 个左行纯内部玻色子必须紧致化在一个 **16 维环面 $\mathbb{R}^{16}/\Lambda_{16}$** 上；而环面配分函数的 $\mathrm{SL}_2(\mathbb{Z})$ 模不变性（[第 1 章](./01-two-dimensional-cft.md)！）铁血要求这个 16 维格 $\Lambda_{16}$ 必须是**欧氏、偶（$\lVert v\rVert^2 \in 2\mathbb{Z}$）、自对偶（$\Lambda = \Lambda^*$）**的！

**惊人的纯粹数学分类定理**（恰好呼应[数论第 4s 章](../../number-theory/docs/04s-minkowski-hermitian-lattices-determinant-ledger.md)的格论！）：16 维欧氏偶自对偶格**只有两个**（不计同构）：
1. **$\Gamma_8 \oplus \Gamma_8$**（两份 $E_8$ 根格直和！）$\implies$ **$E_8 \times E_8$ 杂化弦**！
2. **$\Gamma_{16}$**（$\mathrm{Spin}(32)/\mathbb{Z}_2$ 的权格！）$\implies$ **$\mathrm{SO}(32)$ 杂化弦**！

（检查 $E_8$ 格维数为 $8$——也是 $8$ 的倍数！事实上欧氏偶自对偶格**只存在于维数为 $8$ 的倍数**，如 $8$ 维唯一为 $E_8$、$16$ 维唯二为 $\Gamma_8\oplus\Gamma_8$ 与 $\Gamma_{16}$、$24$ 维共 $24$ 个 Niemeier 格含著名的 Leech 格！）

### 5.2 Green–Schwarz 反常消除（1984，第一次超弦革命）

在 10 维 $\mathcal{N} = 1$ 手性超引力耦合规范群 $G$ 时，一圈**六角形费米子图**会产生致命的规范-引力混合反常，用 12-形式反常多项式 $I_{12}(R, F)$ 编码（Atiyah–Singer 指标定理在 12 维的化身！）。其中包含一个纯粹的引力 $\operatorname{tr} R^6$ 项，其系数精确正比于：

$$\boxed{\;\dim(G) - 496!}$$

**Michael Green 与 John Schwarz（1984）**发现：只有当 $I_{12}$ 能够**因式分解**成 $I_{12} = I_4 \wedge I_8$ 时，反常才能被 Kalb–Ramond 场 $B_{\mu\nu}$ 的树图反常变换（修正场强 $H = \mathrm{d}B - \omega_{3Y} + \omega_{3L}$）彻底精确抵消！而第一关就要求：

$$\dim(G) = 496!$$

检查两大赢家：
- **$\mathrm{SO}(32)$**：$\dim\mathrm{SO}(32) = \frac{32 \times 31}{2} = \mathbf{496}$！
- **$E_8 \times E_8$**：$\dim E_8 = 248 \implies 248 + 248 = \mathbf{496}$！

（其实还有两个平凡代数解 $\mathrm{U}(1)^{496}$ 与 $E_8\times\mathrm{U}(1)^{248}$，但在检验 $I_{12}$ 其余 $\operatorname{tr} F^6$ 项时被彻底淘汰——**全宇宙仅剩 $\mathrm{SO}(32)$ 与 $E_8\times E_8$ 两种！**）

---

## 小结

- **RNS 临界维数**：$X^\mu$（$c=1$）+ $\psi^\mu$（$c=1/2$）对冲 $c_{bc}+c_{\beta\gamma} = -26+11=-15$，给出 $\frac{3}{2}D = 15 \implies D = 10$。
- **NS 与 R 扇区**：NS（半整数模，$a_{\mathrm{NS}}=1/2$）含时空玻色子与快子；R（整数模，$a_{\mathrm{R}}=0$）零模生成 10D Clifford 代数，含时空费米子 $8_s\oplus 8_c$。
- **GSO 投影**：砍死快子、保证模不变、锁定 $8_v = 8_s$（并由 Jacobi 恒等式 $\vartheta_3^4-\vartheta_4^4-\vartheta_2^4=0$ 保证全塔超对称！）。
- **五种十维超弦**：IIA / IIB（含不同手性的 RR 势，将在下章耦合 D-膜！）、Type I（$\mathrm{SO}(32)$）、杂化 $\mathrm{SO}(32)$ 与 $E_8\times E_8$（由 16 维偶自对偶格与 Green–Schwarz $\dim G = 496$ 唯一锁定）。

---

## 自检问题

1. **直接用 $\mathrm{SO}(8)$ 表示张量积分解，逐一核对 Type IIA 与 Type IIB 闭弦无质量扇区中 NS-NS、NS-R、R-NS、R-R 各自包含的场及其物理自由度总数（验证总玻色 = 总费米 = $128$！）！**

<details markdown="1">
<summary>点击显示答案</summary>

1. **NS-NS 扇区（IIA 与 IIB 完全相同！）**：$8_v \otimes 8_v = \mathbf{35_v} \oplus \mathbf{28} \oplus \mathbf{1}$！（分别对应 10D 引力子 $G_{\mu\nu}$ [$\frac{8\cdot 9}{2}-1=35$]、反对称 $B_{\mu\nu}$ [$\frac{8\cdot 7}{2}=28$] 与伸缩子 $\Phi$ [$1$]，共 **$64$** 个玻色自由度！）
2. **R-R 扇区（区分 IIA 与 IIB！）**：
   - **Type IIA**（相反手性）：$8_s \otimes 8_c = \mathbf{8_v} \oplus \mathbf{56_t}$！（分别对应 1-形式 $C_1$ [$\binom{8}{1}=8$] 与 3-形式 $C_3$ [$\binom{8}{3}=56$]，共 **$64$** 个玻色自由度！）
   - **Type IIB**（相同手性）：$8_s \otimes 8_s = \mathbf{1} \oplus \mathbf{28} \oplus \mathbf{35_+}$！（分别对应 0-形式 $C_0$ [$1$]、2-形式 $C_2$ [$\binom{8}{2}=28$] 与**自对偶 4-形式 $C_4^+$** [$\frac{1}{2}\binom{8}{4}=35$]，共 **$64$** 个玻色自由度！）
   - **总玻色自由度**（两者均为）：$64 + 64 = \mathbf{128}$！
3. **NS-R + R-NS 扇区（时空费米子！）**：$8_v \otimes 8_s = \mathbf{56_c} \oplus \mathbf{8_c}$（各含 $1$ 个 gravitino [$56$] + $1$ 个 dilatino [$8$]，共 $64$ 自由度）；两扇区相加共 $64 + 64 = \mathbf{128}$ 个费米自由度！（**$128 = 128$**，而且恰与 11D 超引力总自由度 $128 = 128$ 精准相等——Type IIA 强耦合直接升维成 11D 超引力！）

</details>

2. **验证开弦 NS 扇区里，零点能公式 $a_{\mathrm{NS}} = (D-2)\left(\frac{1}{24} + \frac{1}{48}\right) = \frac{1}{2}$ 如何同样迫使第一激发态 $b_{-1/2}^i\lvert 0\rangle_{\mathrm{NS}}$ 必须严格无质量并锁定 $D = 10$！**

<details markdown="1">
<summary>点击显示答案</summary>

开弦 NS 质量shell 公式为 $\alpha' M^2 = N - a_{\mathrm{NS}} = N - \frac{D - 2}{16}$。

第一激发态 $b_{-1/2}^i \lvert 0\rangle_{\mathrm{NS}}$ 的能级为 **$N = \frac{1}{2}$**，且它只带横向指标 $i = 1, \dots, D-2$（只有 $D - 2$ 个物理极化态！）。

由 Poincaré 群 Wigner 分类，只有严格无质量矢量才能只有 $D - 2$ 个横极化态，故强制 $M^2 = 0$：

$$\frac{1}{2} - \frac{D - 2}{16} = 0 \implies \frac{D - 2}{16} = \frac{1}{2} \implies D - 2 = 8 \implies \mathbf{D = 10}!$$

</details>

3. **解释为什么在 Type I 或杂化弦中，只要看到规范群 $E_8$，它的无质量规范玻色子在 16 维偶自对偶格 $\Gamma_8$ 里恰好有 $240$ 个“根向量”再加上 $8$ 个 Cartan 振荡子，精准凑齐 $\dim E_8 = 248$！**

<details markdown="1">
<summary>点击显示答案</summary>

在杂化弦左行（$D_L = 26$ 玻色弦）中，质量公式为 $\frac{\alpha'}{4} M_L^2 = \frac{1}{2}\mathbf{p}_L^2 + N_L - 1$，其中 $\mathbf{p}_L \in \Lambda_{16}$ 是 16 维内部偶自对偶格上的动量向量！

寻找全部**无质量态 ($M_L^2 = 0$)**，即解 $\frac{1}{2}\mathbf{p}_L^2 + N_L = 1$！只有两种非负整数解：
1. **$N_L = 1,\; \mathbf{p}_L = 0$**：来自内部 $16$ 个左行振荡子 $\alpha_{-1}^I\lvert 0\rangle$（$I = 1, \dots, 16$）——**正好是规范群的 $16$ 个 Cartan 生成元！**（对于 $\Gamma_8\oplus\Gamma_8$，每份 $E_8$ 分得 $8$ 个！）
2. **$N_L = 0,\; \mathbf{p}_L^2 = 2$**：这正好是偶格 $\Lambda_{16}$ 中所有**范数平方等于 $2$ 的最小非零向量（即根向量！）**！
   - 对于 **$E_8$ 根格 $\Gamma_8$**：范数平方为 $2$ 的向量分为两类——① 坐标为 $(\pm 1, \pm 1, 0^6)$ 全排列（共 $\binom{8}{2}\cdot 2^2 = 28\times 4 = 112$ 个）；② 坐标为 $(\pm\frac{1}{2})^8$ 且含偶数个负号（共 $2^7 = 128$ 个）！总计 **$112 + 128 = 240$ 个根！** 加上 $8$ 个 Cartan 生成元：$240 + 8 = \mathbf{248} = \dim E_8$！两份之和正是 $248 + 248 = \mathbf{496}$！
   - 对于 **$\Gamma_{16}$**：范数平方为 $2$ 的向量全为 $(\pm 1, \pm 1, 0^{14})$（共 $\binom{16}{2}\cdot 4 = 120\times 4 = 480$ 个！半整数向量长度平方 $\ge 16\cdot\frac{1}{4} = 4 \gt 2$ 不无质量！），加上 $16$ 个 Cartan：$480 + 16 = \mathbf{496} = \dim\mathrm{SO}(32)$！

</details>

4. **展开 Jacobi 恒等式 $\vartheta_3(0,\tau)^4 - \vartheta_4(0,\tau)^4 - \vartheta_2(0,\tau)^4 = 0$ 的前两项 $q$-级数（已知 $\vartheta_3 = \sum q^{n^2/2} = 1 + 2q^{1/2} + 2q^2 + \cdots$，$\vartheta_4 = 1 - 2q^{1/2} + 2q^2 - \cdots$，$\vartheta_2 = 2q^{1/8}(1 + q + \cdots)$），亲眼验算无质量层 $q^{1/2}$ 的系数为 $8 - (-8) - 16 = 0$（即 $8_v = 8_s$！）！**

<details markdown="1">
<summary>点击显示答案</summary>

分别把三个 $\theta$ 函数做四次方展开到 $q^{1/2}$ 阶：
1. $\vartheta_3^4 = (1 + 2q^{1/2} + \cdots)^4 = 1 + 8q^{1/2} + \cdots$；
2. $\vartheta_4^4 = (1 - 2q^{1/2} + \cdots)^4 = 1 - 8q^{1/2} + \cdots$；
3. $\vartheta_2^4 = \big(2q^{1/8}(1 + q + \cdots)\big)^4 = 16 q^{1/2} + \cdots$！

（注意：在 RNS 配分函数里，NS+ 扇区由 $\frac{1}{2}(\vartheta_3^4 - \vartheta_4^4)$ 给出，而 R+ 扇区由 $-\frac{1}{2}\vartheta_2^4$ 给出！）

逐项相减验算：
- **快子层 $q^0$**：$\frac{1}{2}(1 - 1) - 0 = \mathbf{0}$！（快子精确消失！）
- **无质量层 $q^{1/2}$**：$\frac{1}{2}\big(8 - (-8)\big) - \frac{1}{2}(16) = \mathbf{8 - 8 = 0}$！（玻色 $8_v$ 减去费米 $8_s$ 精确抵消！）

（而且该恒等式对 $q$ 的**所有**高次幂都恒为 $0$，表明整条无穷高塔上每一级玻色态与费米态都精确成对！）

</details>

5. **为什么 Green–Schwarz 反常消除能排除 $\mathrm{SU}(2)$ 或 $E_6$ 作为 10D $\mathcal{N}=1$ 杂化超弦的规范群？如果把 10 维换成 4 维，标准模型 $\mathrm{SU}(3)\times\mathrm{SU}(2)\times\mathrm{U}(1)$ 只有 $12$ 个规范玻色子，它为什么仍无反常？**

<details markdown="1">
<summary>点击显示答案</summary>

1. 在 10 维 $\mathcal{N}=1$ 超引力耦合 Yang–Mills 理论里，纯粹引力六角形反常项 $\operatorname{tr} R^6$ 的系数精确为 $(\dim G - 496)$。由于 $B$-场的 Green–Schwarz 抵消项 $\Delta\mathcal{L}\sim B\wedge I_8$ 必须至少含有一个 $R^2$ 或 $F^2$ 因子，它**绝不可能**抵消不可约的 $\operatorname{tr} R^6$ 项！因此**必须严格满足 $\dim G = 496$**——$\mathrm{SU}(2)$（$\dim=3$）与 $E_6$（$\dim=78$）直接出局！
2. 4 维标准模型的反常来自**三角形图**（6-形式反常多项式 $I_6$），根本没有 10 维的 $\operatorname{tr} R^6$ 项；标准模型靠的是每一代夸克与轻子之间的电荷配比（如 $\sum Y = 0$、$\sum Y^3 = 0$，见[QFT 6.5](../../qft-sm/docs/stage-06-standard-model/05-anomalies-ckm-neutrinos-bsm.md)）逐项相消！而当 10 维杂化 $E_8\times E_8$ 弦紧化到三维 Calabi–Yau 流形时，正好把 $E_8$ 对称性破缺成包含标准模型在内的 $E_6 / \mathrm{SO}(10) / \mathrm{SU}(5)$ 大统一群并自动遗传无反常结构！

</details>

---

## 参考

- J. Polchinski, *String Theory*, Vol. 2, Cambridge University Press (1998), Ch. 10–12（RNS、GSO、杂化弦与 Green–Schwarz 反常消除）。
- K. Becker, M. Becker & J. H. Schwarz, *String Theory and M-Theory*, Cambridge University Press (2007), Ch. 4–5, 7（现代详尽教材，Green–Schwarz 原著者合著）。
- D. Tong, *Lectures on String Theory*, Ch. 5–6（轻快直观的 RNS 超弦入门）。
