# D-膜、$T$/$S$-对偶网与十一维 M-理论

> **路线图位置**：弦论、共形场论与扭量几何 · 第三部分（弦论、D-膜与全息对偶）· 第 8 章
> **前置知识**：[第 2 章 高维旋量、超对称与 BPS 态](./02-supersymmetry-high-dim-spinors.md)、[第 6 章 玻色弦](./06-bosonic-string-polyakov-critical-dim.md)、[第 7 章 超弦与五种十维理论](./07-superstrings-gso-five-theories.md)。
> **学习目标**：理解圆周紧化下的 **$T$-对偶（$R \leftrightarrow \alpha'/R$）**如何把自由端点开弦翻转为固定端点开弦，从而诞生动力学 BPS 客体——**D$p$-膜**；读懂 DBI + Chern–Simons 有效作用量、$N$ 层重合 D-膜涌现非阿贝尔 **$\mathrm{U}(N)$ 规范场**（与拉开膜即 Higgs 机制！）；掌握非微扰 **$S$-对偶**（张力 $T_{\mathrm{D}p}\propto g_s^{-1}$）以及第二次超弦革命的最高潮——**Type IIA 强耦合下从 D0-膜塔长出第 11 维圆周 $R_{11} = g_s\ell_s$**，五种超弦与 11 维超引力合龙进 **M-理论**！

---

## 1. 一句话总结

**1995 年第二次超弦革命彻底颠覆了“弦论只研究一维弦”的旧观念：开弦在 $T$-对偶下自然钉死出携带 RR 荷的动力学高维膜——D$p$-膜；它们不仅是产生 $\mathrm{U}(N)$ 规范场的工厂，更让看似彼此独立的五种 10 维超弦通过 $T$-对偶、$S$-对偶与 D0-膜 Kaluza–Klein 塔，全部统一成同一个神秘 11 维理论——M-理论——在不同耦合极限角下的切片！**

---

## 2. $T$-对偶：最小长度与 D-膜的诞生

### 2.1 闭弦在圆 $S^1$ 上的 $T$-对偶（$R \leftrightarrow \alpha'/R$）

把一个空间维度（如 $X^{25}$）卷成一个半径为 $R$ 的圆 $S^1$：$X \sim X + 2\pi R$。与点粒子不同，闭合弦绕圆有两种全新量子数：
1. **动量量子化**（波函数单值性 $e^{ip\cdot 2\pi R} = 1$）：$p = \frac{n}{R}$（$n \in \mathbb{Z}$）；
2. **缠绕数（winding number）**：闭弦绕圆 $w$ 圈，$X(\tau, \sigma + 2\pi) = X(\tau, \sigma) + 2\pi w R$（$w \in \mathbb{Z}$），存储的弹性势能为 $w R / \alpha'$！

把两者代入闭弦质壳条件（左/右动量拆为 $p_L = \frac{n}{R} + \frac{wR}{\alpha'}$ 与 $p_R = \frac{n}{R} - \frac{wR}{\alpha'}$）：

$$\boxed{\;M^2 = \frac{n^2}{R^2} + \frac{w^2 R^2}{\alpha'^2} + \frac{2}{\alpha'}(N + \tilde N - 2), \qquad N - \tilde N = n w!}$$

**盯着这个公式看！** 如果同时做以下两步替换：

$$\boxed{\;n \longleftrightarrow w, \qquad R \longleftrightarrow \widetilde{R} := \frac{\alpha'}{R},\;}$$

**整个闭弦能谱（甚至所有相互作用关联函数！）竟然分毫不差保持完全不变！** 这就是著名的 **$T$-对偶（Target-space duality）**：
- 大圆 $R \gg \ell_s$ 与极小圆 $\alpha'/R \ll \ell_s$ 在弦论里是**同一个物理空间**！（弦论天然拥有自对偶最小探测尺度 $\ell_s = \sqrt{\alpha'}$——在 $R = \sqrt{\alpha'}$ 自对偶点上，还额外涌现出无质量规范玻色子，对称性从 $\mathrm{U}(1)_L\times\mathrm{U}(1)_R$ 增强为 $\mathrm{SU}(2)_L\times\mathrm{SU}(2)_R$！）
- 在世界面语言里，$T$-对偶只不过是翻转右行坐标的符号：$X_L \mapsto +X_L,\; X_R \mapsto -X_R$（定义对偶坐标 $\widetilde{X} := X_L - X_R$）！

### 2.2 开弦 $T$-对偶：Neumann 翻转为 Dirichlet $\implies$ D$p$-膜！

现在把同样的翻转 $X_L \mapsto X_L,\; X_R \mapsto -X_R$ 作用在**开弦**上！
因为 $\partial_\sigma X = \partial_\sigma X_L + \partial_\sigma X_R = \partial_\tau(X_L - X_R) = \partial_\tau \widetilde{X}$：

$$\boxed{\;\underbrace{\partial_\sigma X\big\rvert_{\sigma=0,\pi} = 0}_{\text{Neumann（自由端点）}} \;\xrightarrow{\;\;T\text{-对偶}\;\;}\; \underbrace{\partial_\tau \widetilde{X}\big\rvert_{\sigma=0,\pi} = 0}_{\text{Dirichlet（固定端点 }\widetilde{X} = \text{const!）}}}$$

**端点不再自由飞翔了！** 如果我们对 $9 - p$ 个空间方向做了 $T$-对偶，开弦的两端就被钉死在一个 $(p + 1)$ 维时空超平面（$p$ 维空间 + $1$ 维时间）上！**这个超平面就是 D$p$-膜（Dirichlet $p$-brane）！**

- D$0$-膜：点粒子（$0+1$ 维）；
- D$1$-膜：D-弦（$1+1$ 维）；
- D$2$-膜：D-膜（$2+1$ 维）；
- D$3$-膜：空间 3 维（恰好就是我们这样的“膜世界”维数，也是 $\mathrm{AdS}_5/\mathrm{CFT}_4$ 的主角！）；
- D$(-1)$-膜：时空局域化的 **D-瞬子**！

**Type IIA 与 Type IIB 在 $T$-对偶下互换！** 因为 $T$-对偶只翻转右行方向 $X_R^9 \to -X_R^9$，按世界面超对称它必须同步翻转右行费米子 $\psi_R^9 \to -\psi_R^9$——这恰恰把右行 Ramond 扇区的手性矩阵 $\Gamma_*$ 翻了个负号（$8_s \leftrightarrow 8_c$）！于是：
- **$T$-对偶：Type IIA $\longleftrightarrow$ Type IIB！**
- 沿平行于膜的方向做 $T$-对偶：D$p$-膜 $\to$ D$(p-1)$-膜；沿垂直方向做 $T$-对偶：D$p$-膜 $\to$ D$(p+1)$-膜！
- 精确匹配第 7 章 RR 势阶数：
  - **Type IIA**（含奇阶 RR 势 $C_1, C_3, C_5, C_7, C_9$）：拥有**偶数 D$p$-膜（$p = 0, 2, 4, 6, 8$）**！
  - **Type IIB**（含偶阶 RR 势 $C_0, C_2, C_4^+, C_6, C_8$）：拥有**奇数 D$p$-膜（$p = -1, 1, 3, 5, 7, 9$）**！

---

## 3. D-膜的动力学：DBI 作用量与 $\mathrm{U}(N)$ 规范场

**Joseph Polchinski（1995）**证明了两个惊天事实：
1. **D$p$-膜不是刚性静态墙，而是真正的动力学物体**——垂直方向 $\Phi^I$（$I = p+1, \dots, 9$）的无质量开弦激发就是膜的**横向振动标量场**，平行方向 $A_a$（$a = 0, \dots, p$）的无质量开弦激发就是**生活在膜世界体积上的 $\mathrm{U}(1)$ 规范场**！
2. **D$p$-膜精准携带 1 单位的 RR $(p+1)$-形式荷，且满足 BPS 饱和条件 $T_p = \mu_p$！**（两张平行同向 D$p$-膜之间的**引力 + 伸缩子吸引力**，被它们之间的 **RR 排斥力**分毫不差地完全抵消，净力恒为零！）

### 3.1 DBI + Chern–Simons 有效作用量

将 D$p$-膜放在背景 $(G_{\mu\nu}, B_{\mu\nu}, \Phi, C_{p+1})$ 中，其低能世界体积作用量分为两半：

$$\boxed{\;S_{\mathrm{D}p} = \underbrace{-T_p \int \mathrm{d}^{p+1}\xi\; e^{-\Phi}\sqrt{-\det\!\big(G_{ab} + B_{ab} + 2\pi\alpha' F_{ab}\big)}}_{\text{Dirac–Born–Infeld (DBI) 作用量}} \;+\; \underbrace{\mu_p \int C \wedge e^{B + 2\pi\alpha' F}}_{\text{Chern–Simons / WZ 项}}.\;}$$

**弱场展开一秒还原 Maxwell 理论！** 取平坦空间 $G_{ab} = \eta_{ab}$、$B=0$、常伸缩子 $e^{\Phi}=g_s$，展开平方根 $\sqrt{-\det(\eta + 2\pi\alpha' F)} = 1 + \frac{(2\pi\alpha')^2}{4} F_{ab}F^{ab} + O(F^4)$，得到：

$$S_{\mathrm{DBI}} \approx -\frac{T_p}{g_s}\int\mathrm{d}^{p+1}\xi - \frac{1}{4 g_{\mathrm{YM}}^2}\int\mathrm{d}^{p+1}\xi\, F_{ab}F^{ab} + \cdots!$$

（同时读出两个黄金关系：① **D-膜物理张力** $T_{\mathrm{D}p} = \frac{1}{(2\pi)^p g_s \ell_s^{p+1}} \propto \mathbf{g_s^{-1}}$！② **膜上规范耦合常数** $g_{\mathrm{YM}}^2 = (2\pi)^{p-2} g_s \ell_s^{p-3}$！）

### 3.2 $N$ 层重合 D-膜 $\implies$ 非阿贝尔 $\mathrm{U}(N)$ 规范场与 Higgs 机制！

把 **$N$ 张平行 D$p$-膜**叠放在一起（位置分别为 $x_1, \dots, x_N$）！现在每根开弦的两个端点各自可以附着在任意一张膜上，用一对标签 $(i, j) \in \{1,\dots,N\}^2$ 标记（称为 **Chan–Paton 指标**）！

- 无质量开弦规范矢量 $(A_a)^i{}_j$ 构成一个 **$N \times N$ 厄米矩阵**——自动升级为非阿贝尔 **$\mathrm{U}(N)$ 规范理论**（精确含 $N^2$ 个规范玻色子）！
- **拉开膜就是 Higgs 机制！** 若把第 $N$ 张膜沿垂直方向拉离其余 $N-1$ 张一段距离 $d$，两端跨在这道鸿沟上的开弦被拉长，获得的最小质量恰好为 **$M = T\cdot d = \frac{d}{2\pi\alpha'}$**——正是 $\mathrm{U}(N) \to \mathrm{U}(N-1) \times \mathrm{U}(1)$ 对称性破缺中 $W$-玻色子吃掉标量期望值 $\langle\Phi\rangle = \frac{d}{2\pi\alpha'}$ 获得的质量！

（这同时为[第 9 章](./09-calabi-yau-compactification-ads-cft.md)的 **$\mathrm{AdS}_5/\mathrm{CFT}_4$** 铺好红地毯：$N$ 张重合 D3-膜上住的正是 4 维 $\mathcal{N}=4$ $\mathrm{U}(N)$ SYM 理论！）

---

## 4. $S$-对偶与十一维 M-理论大统一（1995）

回顾刚才算出的 D-膜张力与普通对象张力的 $g_s$ 标度对比：
- **基本弦（F1）**：$T_{\mathrm{F1}} \propto g_s^0$（微扰对象）；
- **D$p$-膜**：$T_{\mathrm{D}p} \propto \mathbf{g_s^{-1}}$（类似场论里的磁单极子孤子，弱耦合时极其沉重，强耦合时反而极轻！）；
- **NS5-膜**（磁对偶于 $B_{\mu\nu}$）：$T_{\mathrm{NS5}} \propto \mathbf{g_s^{-2}}$（类似 Yang–Mills 瞬子！）。

### 4.1 强弱耦合对偶（$S$-对偶）

当把弦耦合常数 $g_s$ 调到**强耦合 $g_s \gg 1$** 时，原来的微扰基本弦重到不可控，而原本沉重的 D-膜却突然变轻，抢班夺权成了新的“基本弦”！**Edward Witten（1995）**揭开了震撼整个物理学的对偶网：
1. **Type IIB 自对偶**：将伸缩子与 RR 轴子 $C_0$ 打包成上半平面复耦合 $\tau := C_0 + \frac{i}{g_s} \in \mathbb{H}$，Type IIB 具有精确的 **$\mathrm{SL}(2, \mathbb{Z})$ $S$-对偶对称性**！其中 $S\colon \tau \mapsto -1/\tau$（在 $C_0=0$ 时即 **$g_s \leftrightarrow 1/g_s$**！）精准地把**基本弦 F1 $\longleftrightarrow$ D1-膜**、**NS5-膜 $\longleftrightarrow$ D5-膜**互换，并保持 **D3-膜自对偶**（连同膜上 4D $\mathcal{N}=4$ SYM 的 Montonen–Olive 电磁对偶！）；
2. **Type I $\mathrm{SO}(32)$ $\longleftrightarrow$ 杂化 $\mathrm{SO}(32)$**：$g_s^{\mathrm{I}} = 1/g_s^{\mathrm{Het}}$！杂化基本弦恰是 Type I 的 D1-膜！

### 4.2 终极震撼：Type IIA 强耦合长出第 11 维（M-理论！）

五种 10 维超弦里还剩 **Type IIA**——它在强耦合 $g_s \to \infty$ 时变成什么？
**盯着 Type IIA 里最轻的 D-膜——D0-膜看！**
- 单个 D0-膜的质量为：

$$M_{\mathrm{D0}} = T_{\mathrm{D0}} = \frac{1}{g_s \ell_s}.$$

- 由 $n$ 个 D0-膜组成的 $\frac{1}{2}$-BPS 阈值束缚态（因为 BPS 饱和保护，零结合能！），其精确质量是：

$$\boxed{\;M_n = \frac{n}{g_s \ell_s} \qquad (n = 1, 2, 3, \dots)!}$$

**对比一下半径为 $R_{11}$ 的圆周 $S^1$ 上的 Kaluza–Klein（KK）动量塔！**
KK 粒子的质量谱正是 $M_n = \frac{n}{R_{11}}$！令两者相等，读出这个隐藏的**第 11 维圆周半径**：

$$\boxed{\;R_{11} = g_s\,\ell_s!}$$

- 在弱耦合 $g_s \ll 1$ 时，$R_{11} \ll \ell_s$，第 11 维卷得比弦长还细，看不见，理论表现为 **10 维 Type IIA 超弦**；
- 在强耦合 $g_s \to \infty$ 时，$R_{11} \to \infty$，D0-膜塔瞬间密集成连续动量，**宇宙奇迹般长出了第 11 个时空维度！**

这个神秘的 11 维母理论就是 **M-理论**：
- 它的低能有效极限是唯一存在的 **11 维超引力**（我们在[第 2 章](./02-supersymmetry-high-dim-spinors.md)验算过 $44 + 84 = 128 = 128$！）；
- 它里面没有基本弦，只有 **M2-膜**（2 维空间，耦合 $C_3$）与 **M5-膜**（5 维空间，磁对偶于 $C_3$）；
- **紧致化在圆 $S^1_{11}$ 上直接吐出 Type IIA 全部对象**：
  - M2-膜**包裹** $S^1_{11}$ $\implies$ **F1 基本弦**；**不包裹** $\implies$ **D2-膜**！
  - M5-膜**包裹** $S^1_{11}$ $\implies$ **D4-膜**；**不包裹** $\implies$ **NS5-膜**！
  - 11D KK 动量 $\implies$ **D0-膜**；KK 磁单极子 $\implies$ **D6-膜**！
- **紧致化在区间 $S^1_{11}/\mathbb{Z}_2$ 上**（Hořava–Witten，1996）：两张 10 维端壁各自携带一个 $E_8$ 规范群 $\implies$ **杂化 $E_8 \times E_8$ 超弦！**

**至此，全部五种 10 维超弦 + 11 维超引力合为一体！**

| 母理论 M-理论的极限/紧化 | 涌现出的 10 维理论 | 联系桥梁 |
| --- | --- | --- |
| $S^1$（半径 $R_{11}\to 0$） | Type IIA | D0-膜 = KK 模 |
| $S^1\times S^1$（$T$-对偶） | Type IIB | $\mathrm{SL}(2,\mathbb{Z})$ = 环面 $T^2$ 模群！ |
| $S^1/\mathbb{Z}_2$（两块端壁） | Heterotic $E_8\times E_8$ | 每面端壁自带一个 $E_8$ |
| 再经 $T$-对偶 | Heterotic $\mathrm{SO}(32)$ | 同处 $S^1$ 紧化模空间 |
| 对杂化 $\mathrm{SO}(32)$ 做 $S$-对偶 | Type I $\mathrm{SO}(32)$ | $g_s^{\mathrm{I}} = 1/g_s^{\mathrm{Het}}$ |

---

## 小结

- **$T$-对偶与 D-膜**：闭弦在 $S^1$ 上满足 $R\leftrightarrow\alpha'/R$；开弦下 Neumann 翻转成 Dirichlet，钉出动力学 BPS 客体 D$p$-膜，并把 Type IIA 与 Type IIB 互换。
- **DBI 与规范场**：D-膜张力 $T_{\mathrm{D}p}\propto g_s^{-1}$；$N$ 张重合 D$p$-膜上开弦生出 $\mathrm{U}(N)$ 规范场，拉开膜对应 Higgs 机制。
- **$S$-对偶与 M-理论**：Type IIB 具 $\mathrm{SL}(2,\mathbb{Z})$ 自对偶（解释 $\tau = C_0 + i/g_s$）；Type IIA 的 D0-膜塔在 $g_s\to\infty$ 长出半径 $R_{11} = g_s\ell_s$ 的第 11 维；M2/M5 膜包裹/不包裹 $S^1_{11}$ 精确还原 F1/D2/D4/NS5，将五种超弦与 11D 超引力大一统进 M-理论。

---

## 自检问题

1. **在闭弦 $S^1$ 紧化质量公式 $M^2 = \frac{n^2}{R^2} + \frac{w^2 R^2}{\alpha'^2} + \frac{2}{\alpha'}(N+\tilde N-2)$（配合 $N - \tilde N = nw$）中，找出自对偶半径 $R = \sqrt{\alpha'}$ 处额外多出来的全部无质量矢量态（验证规范群从 $\mathrm{U}(1)_L\times\mathrm{U}(1)_R$ 增强为 $\mathrm{SU}(2)_L\times\mathrm{SU}(2)_R$）！**

<details markdown="1">
<summary>点击显示答案</summary>

代入 $R = \sqrt{\alpha'}$，质量与匹配条件化为：

$$\frac{\alpha'}{2} M^2 = \frac{n^2 + w^2}{2} + (N + \tilde N - 2) = 0, \qquad N - \tilde N = nw.$$

解出 $N$ 和 $\tilde N$：$\frac{\alpha'}{4}M^2 = \frac{(n+w)^2}{4} + N - 1 = \frac{(n-w)^2}{4} + \tilde N - 1 = 0$！
除了通用半径下已有的 $(n,w)=(0,0)$ 无质量矢量（对应 $\mathrm{U}(1)_L\times\mathrm{U}(1)_R$ 的两个 Cartan 生成元 $\alpha_{-1}^i\tilde\alpha_{-1}^{25}$ 与 $\alpha_{-1}^{25}\tilde\alpha_{-1}^i$）外，只要满足 $(n+w)^2 = 4, \tilde N = 1, N = 0$ 或 $(n-w)^2 = 4, N = 1, \tilde N = 0$，就能凑出新的无质量矢量！
- **左侧增广**（$N=0, \tilde N=1$，需 $n - w = 0$ 且 $n + w = \pm 2$）：得 $(n, w) = (+1, +1)$ 与 $(-1, -1)$ 两个新矢量！加上原有 $1$ 个，恰好凑成 **$3$ 个 $\mathrm{SU}(2)_L$ 规范玻色子**！
- **右侧增广**（$N=1, \tilde N=0$，需 $n + w = 0$ 且 $n - w = \pm 2$）：得 $(n, w) = (+1, -1)$ 与 $(-1, +1)$ 两个新矢量！加上原有 $1$ 个，恰好凑成 **$3$ 个 $\mathrm{SU}(2)_R$ 规范玻色子**！

因此自对偶半径 $R=\sqrt{\alpha'}$ 处规范对称性精确增强为 **$\mathrm{SU}(2)_L\times\mathrm{SU}(2)_R$**！

</details>

2. **用 DBI 作用量弱场展开 $S_{\mathrm{DBI}} \approx -\frac{T_p}{g_s}\int\sqrt{-\det(\eta + 2\pi\alpha' F)}$ 验证 $F_{ab}F^{ab}$ 项的精确系数，并导出膜上 Yang–Mills 耦合常数 $g_{\mathrm{YM}}^2 = (2\pi)^{p-2} g_s \ell_s^{p-3}$（已知 $T_p = \frac{1}{(2\pi)^p \ell_s^{p+1}}$）！**

<details markdown="1">
<summary>点击显示答案</summary>

利用行列式展开公式 $\det(I + M) = 1 + \operatorname{Tr}(M) + \frac{1}{2}\big((\operatorname{Tr}M)^2 - \operatorname{Tr}(M^2)\big) + O(M^3)$，代入 $M^a{}_b = 2\pi\alpha' F^a{}_b$：
- 因 $F$ 反对称，故 $\operatorname{Tr}(F) = 0$；
- $\operatorname{Tr}(F^2) = F^a{}_b F^b{}_a = -F_{ab} F^{ab}$！

于是 $-\det(\eta + 2\pi\alpha' F) = 1 + \frac{1}{2}(2\pi\alpha')^2 F_{ab} F^{ab} + O(F^4)$！取平方根（$\sqrt{1+\varepsilon} = 1 + \frac{1}{2}\varepsilon + \cdots$）：

$$\sqrt{-\det(\eta + 2\pi\alpha' F)} = 1 + \frac{(2\pi\alpha')^2}{4}\, F_{ab} F^{ab} + O(F^4)!$$

乘上前面系数 $-\frac{T_p}{g_s} = -\frac{1}{(2\pi)^p g_s \ell_s^{p+1}}$（注意 $\alpha' = \ell_s^2$，故 $(2\pi\alpha')^2 = (2\pi)^2 \ell_s^4$！）：

$$-\frac{T_p}{g_s}\cdot\frac{(2\pi)^2 \ell_s^4}{4}\, F_{ab}F^{ab} = -\frac{1}{4}\cdot\frac{1}{(2\pi)^{p-2} g_s \ell_s^{p-3}}\, F_{ab} F^{ab}!$$

对比标准 Yang–Mills 拉氏量 $-\frac{1}{4g_{\mathrm{YM}}^2} F_{ab}F^{ab}$，立得 **$g_{\mathrm{YM}}^2 = (2\pi)^{p-2} g_s \ell_s^{p-3}$**！（特例 **$p = 3$ D3-膜**：$\ell_s$ 指数 $3-3=0$ 完全消失，得无量纲 **$g_{\mathrm{YM}}^2 = 2\pi g_s$**（双侧约定为 $4\pi g_s$）——这正是 4D $\mathcal{N}=4$ SYM 共形不变的物理体现！）

</details>

3. **解释为什么在 Type IIB 弦论中，把理论紧致化在一个二维环面 $T^2$ 上看 M-理论时，Type IIB 神秘的 $\mathrm{SL}(2, \mathbb{Z})$ $S$-对偶竟然“退化”成了纯粹的几何——那个二维环面 $T^2$ 自身的模群 $\mathrm{SL}(2,\mathbb{Z})$！**

<details markdown="1">
<summary>点击显示答案</summary>

1. 将 11 维 M-理论紧致化在二维环面 $T^2 = S^1_{10} \times S^1_{11}$（复模参数 $\tau \in \mathbb{H}$）上：
   - 先沿 $S^1_{11}$ 缩成 10 维 Type IIA（仍剩一个圆 $S^1_{10}$）；
   - 再对 $S^1_{10}$ 做一次 $T$-对偶，立刻变成 9 维圆上的 **Type IIB**！
2. 追踪几何量：环面 $T^2$ 的面积趋于 $0$ 时，Type IIB 的圆半径趋于 $\infty$（回到完整 10 维 Type IIB！）；而环面 $T^2$ 的复形状参数 $\tau = \frac{R_{11}}{R_{10}} i + \text{斜角}$ 精确映射到 Type IIB 的复轴子-伸缩子耦合 $\tau = C_0 + \frac{i}{g_s}$！
3. 因为环面 $T^2$ 具有明显的几何对称群 $\mathrm{SL}(2,\mathbb{Z})$（重选两条周期基，同时交换 $S^1_{10}$ 与 $S^1_{11}$！），它在 Type IIB 里就直接化身为 **$\mathrm{SL}(2,\mathbb{Z})$ $S$-对偶**！而且 M2-膜包裹 $S^1_{11}$ 是 F1 基本弦，包裹 $S^1_{10}$ 是 D1-膜——**$S$-对偶交换 F1 与 D1，不过是把环面 $T^2$ 的长轴与短轴转了 $90^\circ$！**

</details>

4. **用 DBI 张力公式检查 Type IIB 中 F1 与 D1-膜在 $S$-对偶（$g_s' = 1/g_s$）下的精确匹配：找出新的弦长 $\ell_s'$ 与 $g_s, \ell_s$ 的关系！**

<details markdown="1">
<summary>点击显示答案</summary>

在 10 维爱因斯坦标架（第 6 章自检题 5：$G_{\mu\nu}^E = g_s^{-1/2} G_{\mu\nu}$，$S$-对偶保持 $G_{\mu\nu}^E$ 不变！）下，弦/膜的物理张力均乘以 $g_s^{1/2}$：
- 基本弦 F1 张力：$T_{\mathrm{F1}}^E = \frac{g_s^{1/2}}{2\pi \ell_s^2}$；
- D1-膜张力：$T_{\mathrm{D1}}^E = \frac{g_s^{1/2}}{2\pi g_s \ell_s^2} = \frac{1}{2\pi g_s^{1/2} \ell_s^2}$！

$S$-对偶要求交换两者（$T_{\mathrm{F1}}'^E = T_{\mathrm{D1}}^E$ 且 $T_{\mathrm{D1}}'^E = T_{\mathrm{F1}}^E$）并取 $g_s' = 1/g_s$：

$$\frac{(g_s')^{1/2}}{2\pi (\ell_s')^2} = \frac{g_s^{-1/2}}{2\pi (\ell_s')^2} \stackrel{!}{=} \frac{1}{2\pi g_s^{1/2} \ell_s^2} \implies (\ell_s')^2 = \ell_s^2 \text{ (在爱因斯坦标架下!)}!$$

若换回弦标架（因为 $G'^E = G^E \implies G' = g_s^{-1} G$，物理长度缩放 $g_s^{-1/2}$），故新弦标架下的弦长为 **$\ell_s' = g_s^{1/2}\ell_s$**（即 $\alpha'_{\text{dual}} = g_s \alpha'$）！代回弦标架检验：$T_{\mathrm{F1}}' = \frac{1}{2\pi g_s \ell_s^2} = T_{\mathrm{D1}}$，精确相等！同时检查 10 维引力常数 $\kappa_{10}^2 \propto g_s^2 \ell_s^8$：$(g_s')^2(\ell_s')^8 = g_s^{-2}(g_s^4\ell_s^8) = g_s^2\ell_s^8$——**牛顿引力常数完美不变！**

</details>

5. **结合 11 维 M-理论，验证为什么 11 维普朗克长度 $\ell_p$ 与 Type IIA 的参数 $(g_s, \ell_s)$ 之间必须满足 $\ell_p = g_s^{1/3}\ell_s$ 与 $R_{11} = g_s\ell_s$！（提示：对比 10D 与 11D 的牛顿引力常数关系 $G_{10} = G_{11}/(2\pi R_{11})$，以及 M2-膜包裹 $S^1_{11}$ 后变成基本弦 F1 的张力 $T_{\mathrm{F1}} = 2\pi R_{11} T_{\mathrm{M2}}$！）**

<details markdown="1">
<summary>点击显示答案</summary>

1. **M2-膜包裹 $S^1_{11}$ 变成基本弦 F1**：M2-膜张力按量纲为 $T_{\mathrm{M2}} \sim \ell_p^{-3}$，基本弦张力为 $T_{\mathrm{F1}} \sim \ell_s^{-2}$！故：

$$\ell_s^{-2} \sim R_{11}\,\ell_p^{-3}.$$

2. **引力常数维度约化**：$11$ 维牛顿常数 $G_{11} \sim \ell_p^9$；$10$ 维 Type IIA 牛顿常数 $G_{10} \sim g_s^2 \ell_s^8$！由 $G_{10} = G_{11} / (2\pi R_{11})$ 得：

$$g_s^2 \ell_s^8 \sim \frac{\ell_p^9}{R_{11}}!$$

3. **联立解两个未知数 $(\ell_p, R_{11})$**：把第 1 式 $R_{11} \sim \ell_p^3 \ell_s^{-2}$ 代入第 2 式：

$$g_s^2 \ell_s^8 \sim \frac{\ell_p^9}{\ell_p^3 \ell_s^{-2}} = \ell_p^6 \ell_s^2 \implies \ell_p^6 \sim g_s^2 \ell_s^6 \implies \boxed{\;\ell_p \sim g_s^{1/3}\,\ell_s!}$$

再代回第 1 式：

$$R_{11} \sim \big(g_s^{1/3}\ell_s\big)^3 \ell_s^{-2} = \boxed{\;g_s\,\ell_s!}$$

（顺带独立验算 D2-膜张力：$T_{\mathrm{D2}} = T_{\mathrm{M2}} \sim \ell_p^{-3} = (g_s^{1/3}\ell_s)^{-3} = \mathbf{g_s^{-1}\ell_s^{-3}}$——与 DBI 公式分毫不差！整张 M-理论关系网严丝合缝。）

</details>

---

## 参考

- J. Polchinski, *String Theory*, Vol. 1 Ch. 8 & Vol. 2 Ch. 13–14, Cambridge University Press (1998)（$T$-对偶、D-膜原著作者权威讲解）。
- K. Becker, M. Becker & J. H. Schwarz, *String Theory and M-Theory*, Cambridge University Press (2007), Ch. 6 & 8（DBI、$S$-对偶与 11D M-理论）。
- E. Witten, *String Theory Dynamics in Various Dimensions*, Nucl. Phys. B 443 (1995), 85–126 [hep-th/9503124]（开创第二次超弦革命的历史文献）。
- B. Zwiebach, *A First Course in String Theory*, Ch. 17–19（最直观的 $T$-对偶与 D-膜几何入门）。
