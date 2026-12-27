# 丢番图几何进阶：Brauer–Manin 障碍、Chabauty–Coleman 与 $abc$ 猜想

> **路线图位置**：数论与自守形式 · 第四篇（二次型、丢番图几何与可判定性）· 第 24 章
> **前置知识**：[第 10 章 解析类数公式、Mordell–Weil 定理与 BSD 猜想](./10-elliptic-curves-bsd-conjecture.md)、[第 17 章 代数数论深化：Dedekind 整环与单位定理](./17-dedekind-domains-ramification-local-fields.md)、[第 18 章 局部与全局类域论及 Brauer 群](./18-class-field-theory-chebotarev.md)、[第 19 章 二次型与 Hasse–Minkowski 定理](./19-quadratic-forms-hasse-minkowski.md)、[第 20 章 丢番图逼近、超越数论与高亏格曲线](./20-diophantine-approximation-transcendence.md)、[第 22 章 椭圆曲线算术进阶与局部高度](./22-elliptic-curves-arithmetic-advanced.md)、[代数几何第 2 章 曲线、椭圆曲线与阿贝尔簇](../../algebraic-geometry/docs/02-curves-elliptic-curves-abelian-varieties.md)、[代数几何第 6 章 Weil 与平展上同调](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)。
> **学习目标**：掌握 **Brauer–Manin 障碍**如何借助全局类域论与局部不变量系统解释 Hasse 原理的失效，并**亲手算完 Iskovskikh 曲面反例**；掌握 **Chabauty–Coleman 方法**（$r \lt g$、$p$-进 Coleman 积分、Strassmann 定理与显式上界 $\#C(\mathbb{Q}) \le \#C(\mathbb{F}_p) + 2g - 2$），理解 **Kim 非阿贝尔 Chabauty 与二次 Chabauty** 如何突破秩限制；掌握 **$S$-单位方程与 Siegel 整数点定理**、**$abc$ 猜想**及其推论、**完整证明多项式版 Mason–Stothers 定理**，并用 **Vojta 字典**俯瞰现代丢番图几何的全景。

---

## 1. 一句话总结

**经典丢番图几何回答了“什么时候一定有解”（二次型的 Hasse–Minkowski）和“是不是只有有限解”（Roth、Siegel、Faltings）；现代丢番图几何则进一步追问三件事：局部有解却全局无解时该用什么障碍精准抓住它（Brauer–Manin 障碍）、已知有理点有限时怎么把它们一个不漏地真正算出来（Chabauty–Coleman 与非阿贝尔 Chabauty），以及是否存在一条统御所有指数方程与高亏格曲线的终极不等式（$abc$ 猜想与 Vojta 字典）。**

---

## 2. 局部-全局障碍的系统化：Brauer–Manin 障碍

### 2.1 从 Selmer 反例到阿代尔点集

设 $K$ 是数域，$X/K$ 是光滑射影几何整代数簇。把 $X$ 在 $K$ 的所有完备化 $K_v$（包含阿基米德位与有限素点）上的点拼成**阿代尔点集**（因 $X$ 射影，受限于值性紧性）：

$$X(\mathbb{A}_K) = \prod_v X(K_v),$$

赋予乘积拓扑。若 $X$ 满足 **Hasse 原理**，即

$$X(\mathbb{A}_K) \ne \emptyset \implies X(K) \ne \emptyset.$$

在[第 19 章](./19-quadratic-forms-hasse-minkowski.md)中我们看到：对二次超曲面（二次型）Hasse 原理无条件成立；但一旦升到三次曲线（如 Selmer 曲线 $3x^3 + 4y^3 + 5z^3 = 0$），它处处局部有解却全局无非平凡解！

除此之外，即使 $X(K) \ne \emptyset$，人们还问**弱逼近（weak approximation）**是否成立：$X(K)$ 在 $X(\mathbb{A}_K)$ 中是否稠密？1970 年，Yuri Manin 提出了一个震撼的统一框架——用簇上的 **Brauer 群**在 $X(K)$ 与 $X(\mathbb{A}_K)$ 之间插进一个中间集合 $X(\mathbb{A}_K)^{\mathrm{Br}}$！

### 2.2 Brauer–Manin 配对的显式定义

回顾[第 18 章](./18-class-field-theory-chebotarev.md)中的 **Albert–Brauer–Hasse–Noether（ABHN）正合列**：

$$0 \longrightarrow \operatorname{Br}(K) \longrightarrow \bigoplus_v \operatorname{Br}(K_v) \xrightarrow{\;\sum_v \operatorname{inv}_v\;} \mathbb{Q}/\mathbb{Z} \longrightarrow 0,$$

其中 $\operatorname{Br}(K) = H^2(G_K, \bar{K}^\times)$ 分类 $K$ 上的中心单代数（模 Morita 等价），$\operatorname{inv}_v\colon \operatorname{Br}(K_v) \hookrightarrow \mathbb{Q}/\mathbb{Z}$ 是局部不变量映射（对 $K_v = \mathbb{R}$ 其像为 $\frac{1}{2}\mathbb{Z}/\mathbb{Z} \cong \{\pm 1\}$；对 $K_v = \mathbb{C}$ 为 $0$；对非阿基米德 $K_v$ 为整个 $\mathbb{Q}/\mathbb{Z}$）。

把 Brauer 群推广到代数簇 $X$ 上，定义 **Grothendieck–Brauer 群**（见[代数几何第 6 章](../../algebraic-geometry/docs/06-weil-cohomology-and-etale-cohomology.md)）：

$$\operatorname{Br}(X) := H^2_{\mathrm{\acute{e}t}}(X, \mathbb{G}_m).$$

对于光滑射影簇 $X/K$，每个 $\mathcal{A} \in \operatorname{Br}(X)$ 可以看成一族“随着点 $P \in X$ 连续变化的中心单代数”（即 Azumaya 代数类）；具体地，在任意域扩张 $L/K$ 和点 $P \in X(L)$ 处，拉回给出求值类 $\mathcal{A}(P) \in \operatorname{Br}(L)$。

**定义（Brauer–Manin 配对）**：对阿代尔点 $(P_v)_v \in X(\mathbb{A}_K)$ 与 $\mathcal{A} \in \operatorname{Br}(X)$，定义

$$\bigl\langle (P_v)_v,\; \mathcal{A} \bigr\rangle_{\mathrm{BM}} := \sum_v \operatorname{inv}_v\!\bigl(\mathcal{A}(P_v)\bigr) \;\in\; \mathbb{Q}/\mathbb{Z}.$$

为什么这个无穷求和总是**有限和**？因为 $X$ 和 $\mathcal{A}$ 都只涉及有限多个素点的分母/坏约化：在几乎所有有限素点 $v$ 处，$X$ 和 $\mathcal{A}$ 都可以延拓到赋值环 $\mathcal{O}_v$ 上的光滑模型 $\mathcal{X}$ 上，此时 $\mathcal{A}(P_v) \in \operatorname{Br}(\mathcal{O}_v) = 0$，故 $\operatorname{inv}_v(\mathcal{A}(P_v)) = 0$！

**基本夹逼链**：如果 $P \in X(K)$ 是真正的**全局有理点**，将它对角嵌入 $X(\mathbb{A}_K)$，则 $\mathcal{A}(P) \in \operatorname{Br}(K)$ 是一个全局 Brauer 类！由 ABHN 正合列，必有

$$\sum_v \operatorname{inv}_v\!\bigl(\mathcal{A}(P)\bigr) = 0 \;\in\; \mathbb{Q}/\mathbb{Z}.$$

于是定义 **Brauer–Manin 集合** $X(\mathbb{A}_K)^{\mathrm{Br}} := \bigl\{(P_v)_v \in X(\mathbb{A}_K) : \langle (P_v)_v, \mathcal{A}\rangle_{\mathrm{BM}} = 0,\; \forall \mathcal{A} \in \operatorname{Br}(X)\bigr\}$，恒有

$$X(K) \;\subseteq\; X(\mathbb{A}_K)^{\mathrm{Br}} \;\subseteq\; X(\mathbb{A}_K).$$

当 $X(\mathbb{A}_K) \ne \emptyset$ 却 $X(\mathbb{A}_K)^{\mathrm{Br}} = \emptyset$ 时，就称 **$X$ 存在破坏 Hasse 原理的 Brauer–Manin 障碍**（这直接证明 $X(K) = \emptyset$！）。当 $\overline{X(K)} \subseteq X(\mathbb{A}_K)^{\mathrm{Br}} \subsetneq X(\mathbb{A}_K)$ 时，则称存在破坏弱逼近的 Brauer–Manin 障碍。

### 2.3 完整手算算例：Iskovskikh 曲面（1971）

下面我们**一行不跳**地用[第 19 章](./19-quadratic-forms-hasse-minkowski.md)的 Hilbert 符号算完一个经典的 Brauer–Manin 障碍反例！考虑 $\mathbb{Q}$ 上的圆锥丛曲面 $X$（取其在 $\mathbb{P}^1_x$ 上的光滑射影模型），仿射方程为

$$y^2 + z^2 = (3 - x^2)(x^2 - 2).$$

**第一步：验证 $X(\mathbb{A}_\mathbb{Q}) \ne \emptyset$（处处局部有解）**

- **$v = \infty$**：取 $x = 3/2$，右边 $= (3 - 9/4)(9/4 - 2) = 3/16 \gt 0$，取 $y = \sqrt{3}/4,\; z = 0$。
- **$p = 2$**：取 $x = 0$，右边 $= -6 = 1^2 + (-7)$。因为 $-7 \equiv 1 \pmod 8$，由 Hensel 引理 $\sqrt{-7} \in \mathbb{Z}_2$，故 $(x, y, z) = (0, 1, \sqrt{-7}) \in X(\mathbb{Q}_2)$。
- **$p = 3$**：取 $x = 1$，右边 $= (3-1)(1-2) = -2 \equiv 1 \pmod 3$。因 $1$ 是模 $3$ 非零平方，由 Hensel 引理 $\sqrt{-2} \in \mathbb{Z}_3$，故 $(1, \sqrt{-2}, 0) \in X(\mathbb{Q}_3)$。
- **奇素数 $p \ge 5$**：取 $x = 0$，右边 $= -6 \in \mathbb{Z}_p^\times$。在 $\mathbb{F}_p$ 上集合 $\{y^2\}$ 与 $\{-6 - z^2\}$ 各含 $(p+1)/2$ 个元素，由抽屉原理必有交点且不可能全零，故由 Hensel 引理可提升为 $\mathbb{Z}_p$ 中的解。

所以 $X$ 在 $\mathbb{R}$ 与所有 $\mathbb{Q}_p$ 上都有解！

**第二步：构造无分歧四元数 Brauer 类 $\mathcal{A} \in \operatorname{Br}(X)$**

在函数域 $\mathbb{Q}(X)$ 上取四元数代数类（在 $\operatorname{Br}(\mathbb{Q}_v)$ 中 $\operatorname{inv}_v(a, b) = 0 \iff (a, b)_v = +1$，而 $\operatorname{inv}_v(a, b) = 1/2 \iff (a, b)_v = -1$）：

$$\mathcal{A} := (-1,\; 3 - x^2) \;\in\; \operatorname{Br}(\mathbb{Q}(X)).$$

因为曲面方程表明 $(3 - x^2)(x^2 - 2) = y^2 + z^2$ 是 $\mathbb{Q}(X)(\sqrt{-1}) / \mathbb{Q}(X)$ 的范数，有 $(-1,\; (3 - x^2)(x^2 - 2)) = 0$，由双线性性与 $2$-挠性立刻得到：

$$\mathcal{A} = (-1,\; 3 - x^2) = (-1,\; x^2 - 2) \;\in\; \operatorname{Br}(\mathbb{Q}(X)).$$

注意这两个表达的零点集合永不相交（因为 $(3 - x^2) + (x^2 - 2) = 1$！），并且在无穷远纤维 $x = \infty$ 处 $-x^2$ 与 $x^2$ 相差符号而 $(-1, -1)$ 处处可逆但可查验留数——事实上可以严格验证 $\mathcal{A}$ 在 $X$ 的所有余维 $1$ 子簇处留数为零，故 $\mathcal{A}$ 延拓为全局无分歧类 $\mathcal{A} \in \operatorname{Br}(X)$。

**第三步：逐位计算 $\operatorname{inv}_v(\mathcal{A}(P_v))$**

- **$v = \infty$**：任何实点 $(x, y, z) \in X(\mathbb{R})$ 必满足 $(3 - x^2)(x^2 - 2) = y^2 + z^2 \ge 0$，故 $2 \le x^2 \le 3$。于是 $3 - x^2 \ge 0$ 且 $x^2 - 2 \ge 0$，两者之和为 $1$，至少其一严格为正。用该正的表达求值即得 $(-1, \text{正数})_\infty = +1$，所以 **$\operatorname{inv}_\infty(\mathcal{A}(P_\infty)) = 0$**（无穷远纤维无实点）。
- **任意奇素数 $p$**：若 $v_p(x) \lt 0$，写 $3 - x^2 = -x^2(1 - 3/x^2)$；因 $1 - 3/x^2 \equiv 1 \pmod p$ 是 $\mathbb{Q}_p^\times$ 中的平方，故 $(-1, 3 - x^2)_p = (-1, -1)_p = +1$（奇素数处两单位的 Hilbert 符号恒为 $+1$！）。若 $v_p(x) \ge 0$，由 $(3 - x^2) + (x^2 - 2) = 1$ 知两者中至少有一个是 $p$-进单位 $u \in \mathbb{Z}_p^\times$，用该表达求值仍得 $(-1, u)_p = +1$！因此对所有奇素数 $p$ 恒有 **$\operatorname{inv}_p(\mathcal{A}(P_p)) = 0$**。
- **$p = 2$**：因为 $2$ 和 $3$ 都不是 $\mathbb{Q}_2$ 中的平方（$v_2(2) = 1$，$3 \equiv 3 \pmod 4$），所以 $3 - x^2$ 与 $x^2 - 2$ 在 $\mathbb{Q}_2$ 上永不为零！按 $v_2(x)$ 分四种情况计算（利用奇单位公式 $(-1, u)_2 = (-1)^{(u-1)/2}$）：
  1. $v_2(x) \le -2$：$3 - x^2 = -x^2(1 - 3/x^2)$，且 $3/x^2 \in 16\mathbb{Z}_2 \implies 1 - 3/x^2 \equiv 1 \pmod 8$ 是平方，故 $(-1, 3 - x^2)_2 = (-1, -1)_2 = -1$；
  2. $v_2(x) = -1$：写 $x = u/2$（$u$ 奇，故 $u^2 \equiv 1 \pmod 8$），则 $3 - x^2 = (12 - u^2)/4$ 且 $12 - u^2 \equiv 11 \equiv 3 \pmod 8$，故 $(-1, 3 - x^2)_2 = (-1, 3)_2 = -1$；
  3. $v_2(x) \ge 1$（$x \in 2\mathbb{Z}_2$）：$3 - x^2 \equiv 3 \pmod 4$，故 $(-1, 3 - x^2)_2 = -1$；
  4. $v_2(x) = 0$（$x \in \mathbb{Z}_2^\times$）：改用等价表达 $x^2 - 2 \equiv 1 - 2 \equiv 3 \pmod 4$，故 $(-1, x^2 - 2)_2 = -1$！

  （无穷远纤维同样给出 $-1$。）因此对**每一个** $P_2 \in X(\mathbb{Q}_2)$，恒有 **$\operatorname{inv}_2(\mathcal{A}(P_2)) = 1/2$**！

**第四步：汇总判决**

对于任意阿代尔点 $(P_v)_v \in X(\mathbb{A}_\mathbb{Q})$，

$$\bigl\langle (P_v)_v,\; \mathcal{A} \bigr\rangle_{\mathrm{BM}} = \underbrace{0}_{v = \infty} + \underbrace{\frac{1}{2}}_{p = 2} + \sum_{p \ge 3} \underbrace{0}_{p} = \frac{1}{2} \;\ne\; 0 \;\in\; \mathbb{Q}/\mathbb{Z}.$$

因此 $X(\mathbb{A}_\mathbb{Q})^{\mathrm{Br}} = \emptyset$，从而 **$X(\mathbb{Q}) = \emptyset$**！Iskovskikh 曲面在 $\mathbb{Q}$ 上没有任何有理点，而 Brauer–Manin 障碍把原因解释得滴水不漏。

### 2.4 现代图景：$\text{Ш}$、Colliot-Thélène 猜想与超越 Brauer–Manin

- **与 $\text{Ш}$ 的联系**：对亏格 $1$ 光滑曲线（如 Selmer 曲线），Brauer–Manin 障碍本质上由其 Jacobian 椭圆曲线的 Shafarevich–Tate 群 $\text{Ш}(E/\mathbb{Q})$ 与 Cassels–Tate 配对刻画；若 $\text{Ш}$ 有限，则 Brauer–Manin 障碍是亏格 $1$ 曲线上唯一的局部-全局障碍。
- **Colliot-Thélène 猜想**：对一切光滑射影**有理连通簇**（如 Fano 簇、有理曲面、圆锥丛），猜想 Brauer–Manin 障碍是 Hasse 原理与弱逼近的**唯一**障碍（$X(\mathbb{A}_K)^{\mathrm{Br}} \ne \emptyset \implies X(K) \ne \emptyset$）。
- **超越 Brauer–Manin**：1999 年 Skorobogatov 构造出一张光滑射影双椭圆曲面，它满足 $X(\mathbb{A}_\mathbb{Q})^{\mathrm{Br}} \ne \emptyset$ 但仍然 $X(\mathbb{Q}) = \emptyset$！解释这类更隐蔽失效的工具，是更强的**平展 Brauer–Manin 障碍（下降障碍）**——先做有限平展覆盖 $Y \to X$ 的扭转，再在扭转上施加 Brauer–Manin 筛除。

---

## 3. 显式求高亏格曲线有理点：Chabauty–Coleman 与非阿贝尔 Chabauty

### 3.1 从“存在有限”到“显式列全”

在[第 20 章](./20-diophantine-approximation-transcendence.md)中，Faltings 定理告诉我们：亏格 $g \ge 2$ 的光滑射影曲线 $C/\mathbb{Q}$ 只有**有限多个**有理点。但 Faltings 定理是**非有效的**——它既不给有理点高度上界，也不给有理点个数上界，更不能告诉你“我已经找全了”。

过去三十年，显式丢番图几何最耀眼的武器就是把 $C$ 放进 **$p$-进世界**里的 **Chabauty–Coleman 方法**及其非阿贝尔推广！

### 3.2 Chabauty–Coleman 方法（$r \lt g$ 情形）

设 $C/\mathbb{Q}$ 是亏格 $g \ge 2$ 的光滑射影曲线，设 $P_0 \in C(\mathbb{Q})$，将其经 Abel–Jacobi 映射嵌入它的 $g$ 维 Jacobian 阿贝尔簇 $J = \operatorname{Jac}(C)$ 中：

$$\iota\colon C \hookrightarrow J, \qquad Q \longmapsto [Q - P_0].$$

记 Mordell–Weil 秩为 $r := \operatorname{rank} J(\mathbb{Q})$。选定一个好约化素数 $p$，将所有对象投进 $p$-进完备化空间 $\mathbb{Q}_p$：

$$C(\mathbb{Q}) \;\subseteq\; C(\mathbb{Q}_p) \cap \overline{J(\mathbb{Q})} \;\subseteq\; J(\mathbb{Q}_p).$$

**核心几何直觉（Chabauty, 1941）**：$J(\mathbb{Q}_p)$ 是一个 **$g$ 维 $p$-进李群**，而 $J(\mathbb{Q})$ 的 $p$-进闭包 $\overline{J(\mathbb{Q})}$ 是维数至多为 $r$ 的紧致 $p$-进子流形！只要满足条件

$$r \lt g,$$

$\overline{J(\mathbb{Q})}$ 的维数就严格小于 $g$，它在 $g$ 维空间里的余维至少为 $g - r \ge 1$；与 $1$ 维曲线 $C(\mathbb{Q}_p)$ 相交，原则上只能切出 $0$ 维紧集——即**有限个点**！

**Coleman 的解析化（1985）**：Chabauty 的原始证明还是定性的，Robert Coleman 用 $p$-进微分积分把它变成了**完全可计算的解析方程**！

- 在 $p$-进李群 $J(\mathbb{Q}_p)$ 上存在唯一的线性积分映射 $\int_0^{(\cdot)} \colon J(\mathbb{Q}_p) \times H^0(J_{\mathbb{Q}_p}, \Omega^1) \to \mathbb{Q}_p$，它在 $\mathbb{Q}_p$ 上由李代数对数 $\log_J$ 实现，且恰好把 $J(\mathbb{Q}_p)_{\mathrm{tors}}$ 映成 $0$。
- 利用同构 $H^0(J_{\mathbb{Q}_p}, \Omega^1) \cong H^0(C_{\mathbb{Q}_p}, \Omega^1)$（二者皆为 $g$ 维 $\mathbb{Q}_p$-向量空间），当 $r = \operatorname{rank} J(\mathbb{Q}) \lt g$ 时，线性方程组 $\int_0^{D_i} \omega = 0$（$D_1, \dots, D_r$ 为 $J(\mathbb{Q})$ 的自由生成元）至少有 $g - r \ge 1$ 个线性无关的非零解！
- 任取一个非零消没微分 $\omega \in H^0(C_{\mathbb{Q}_p}, \Omega^1)$（称为**annihilating differential**），则每个真正的有理点 $Q \in C(\mathbb{Q})$ 都必须满足

$$F(Q) := \int_{P_0}^Q \omega = 0.$$

**在残余类盘上展开与 Strassmann 定理**：由于 $p$ 是好约化素数，约化映射 $C(\mathbb{Q}_p) \to C(\mathbb{F}_p)$ 把 $C(\mathbb{Q}_p)$ 剖分成 $\#C(\mathbb{F}_p)$ 个互不相交的“小圆盘”（残余类盘 $U_{\bar{Q}}$），每个小圆盘都同构于 $p\mathbb{Z}_p$（可用均匀化参数 $t \in \mathbb{Z}_p$ 参数化，原点对应 $t=0$）。把 $\omega$ 在小圆盘上展开并逐项积分，就得到一个在 $\mathbb{Z}_p$ 上收敛的 $p$-进幂级数

$$f(t) = \sum_{n=0}^{\infty} a_n t^n \in \mathbb{Q}_p[[t]], \qquad a_n \to 0 \text{ (当 } n \to \infty\text{)}.$$

控制 $f(t)$ 在 $\mathbb{Z}_p$ 上零点个数的经典工具是 **Strassmann 定理**：

**定理（Strassmann）**：设非零幂级数 $f(t) = \sum_{n=0}^\infty a_n t^n \in \mathbb{Q}_p[[t]]$ 满足 $\lim_{n\to\infty} v_p(a_n) = +\infty$。令 $m = \min_{n\ge 0} v_p(a_n)$，并令 $N$ 为**达到最小值 $m$ 的最大下标**：

$$N := \max\{n \ge 0 : v_p(a_n) = m\}.$$

则 $f(t)$ 在 $\mathbb{Z}_p$ 中的零点个数（计重数）**至多为 $N$**。

结合约化微分 $\bar{\omega} \in H^0(C_{\mathbb{F}_p}, \Omega^1)$（先乘适当的 $p$ 次幂把 $\omega$ 归一化使其在好约化模型上非零且无分母），设 $m_{\bar{Q}} := \operatorname{ord}_{\bar{Q}}(\bar{\omega})$。在素数 $p \gt 2g$ 时，积分 $\int \frac{t^k}{k+1}$ 带来的分母修正不会超越主项，故每个残余盘 $U_{\bar{Q}}$ 内 $f(t)$ 的零点个数至多为 $1 + m_{\bar{Q}}$！对全部 $\bar{Q} \in C(\mathbb{F}_p)$ 求和，再利用正则微分典范除子的总度数 $\sum_{\bar{Q}} m_{\bar{Q}} \le \deg K_C = 2g - 2$，立刻得出著名的 **Coleman 显式上界**：

$$\#C(\mathbb{Q}) \;\le\; \#C(\mathbb{F}_p) + 2g - 2 \qquad (r \lt g,\; p \gt 2g \text{ 好约化}).$$

（实际计算中，一旦我们猜出并验证了若干个有理点，只需在每个残余盘上算出前几项展开系数并用 Strassmann 核查是否有额外零点，或者若已知点数恰好撞上 Coleman 上界——甚至加上 $p$-进精算后的更紧界——就严格证明全部有理点已经找齐！）

### 3.3 突破 $r \lt g$ 限制：Kim 非阿贝尔 Chabauty 与二次 Chabauty

如果一条亏格 $g = 2$ 的曲线恰好有 $r = 2$（或 $r = 3$），普通 Chabauty 瞬间失效——因为 $g$ 维空间里不再存在把 $J(\mathbb{Q})$ 全部消没的非零线性泛函。

2005 年，Minhyong Kim 提出了一个革命性的突破：**普通 Chabauty 只使用了曲线基本群的阿贝尔化 $\pi_1^{\mathrm{ab}}$（因为 $J$ 就是由 $\pi_1^{\mathrm{ab}}$ 构造的），为什么不换用更深的非阿贝尔幂零商 $\pi_1^{\mathrm{un}}(C) / \Gamma^{n+1}$ 呢？**

- **深度 $n = 1$（阿贝尔）**：即经典的 Chabauty–Coleman，要求 $r \lt g$。
- **深度 $n \ge 2$（非阿贝尔 Selmer 簇）**：用 Tannakian 幂零基本群 $U_n$ 构造 $p$-进周期映射与非阿贝尔 Selmer 簇 $\mathrm{Sel}_n$。随着深度 $n$ 增大，局部 $p$-进空间的维数增长速度（由 $H^1_f(\mathbb{Q}_p, U_n)$ 决定）有可能**跑赢**全局 Selmer 簇的维数，从而拉出非零的**高阶迭代 Coleman 积分**解析方程，把 $C(\mathbb{Q})$ 依然死死锁进有限集合里！
- **二次 Chabauty（深度 $n = 2$）**：在实践中威力最惊人的特例是**二次 Chabauty**。当 $r = g$ 且 Jacobian 的 Néron–Severi 秩满足 $\operatorname{rk}\operatorname{NS}(J) \gt 1$ 时，存在一个非平凡的零平均自对应，利用[第 22 章](./22-elliptic-curves-arithmetic-advanced.md)的**局部高度分解**思想（把全局 $p$-进高度拆成 $p$ 处局部 $p$-进高度加上其他有限素点处的局部贡献之和），可以把曲线上的有理点逼进一个可显式计算的**双线性迭代积分方程**的零点集！

这一方法的巅峰战果是 Balakrishnan–Dogra–Müller–Tuitman–Vonk（2019）用二次 Chabauty 彻底攻克了著名的分裂 Cartan 模曲线 $X_s^+(13)$（绰号“诅咒曲线”，亏格 $g = 3$、秩 $r = 3$），证明它在 $\mathbb{Q}$ 上精确只有 **$7$ 个有理点**（无任何例外非 CM 椭圆曲线），完成了 Serre 一致性问题中的一个著名里程碑。

---

## 4. $S$-单位方程、Siegel 整数点定理与 $abc$ / Vojta 统一视野

### 4.1 $S$-单位方程 $u + v = 1$ 与 Siegel 整数点定理

设 $K$ 是数域，$S$ 是包含所有阿基米德位的有限素点集，记 **$S$-单位群**为

$$\mathcal{O}_{K, S}^\times := \{u \in K^\times : v(u) = 0,\; \forall v \notin S\}.$$

由[第 17 章](./17-dedekind-domains-ramification-local-fields.md)的 Dirichlet 单位定理推广知，$\mathcal{O}_{K, S}^\times$ 是秩为 $\lvert S\rvert - 1$ 的有限生成阿贝尔群。

**定理（$S$-单位方程有限性，Mahler–Siegel / Baker）**：方程

$$u + v = 1, \qquad u, v \in \mathcal{O}_{K, S}^\times$$

在 $\mathcal{O}_{K, S}^\times$ 中**仅有有限多组解**（且 Baker 对数线性形式理论给出完全**有效**的高度上界！）。

（直觉上，它等价于 $\mathbb{P}^1 \setminus \{0, 1, \infty\}$ 上的 $S$-整点仅有有限多个；利用[第 20 章](./20-diophantine-approximation-transcendence.md)的 Roth / Schmidt 子空间定理可给出非有效证明。）

这一看似极简的方程，却是证明整数点有限性的万能扳手！

- **Thue 方程** $F(x, y) = m$（$\deg F \ge 3$ 不可约）在扩域中分解为 $c \prod (x - \alpha_i y) = m$，把 $x - \alpha_i y$ 看作 $S$-单位，再用三项恒等式消去 $x, y$，立刻归约为若干个 $u + v = 1$！
- **Mordell 曲线 / 椭圆曲线整数点**：将 $y^2 = x^3 + ax + b$ 消去 $x$ 同样化为 $S$-单位方程（见自检题 3），由此得出 **Siegel 整数点定理**：设 $C/K$ 是亏格 $g \ge 1$ 的光滑仿射曲线（或 $\mathbb{P}^1$ 挖去至少 $3$ 个点），则 $C(\mathcal{O}_{K, S})$ 必为**有限集**！

### 4.2 $abc$ 猜想与多项式版 Mason–Stothers 完整证明

定义正整数 $n$ 的**根基（radical）**为它的全部互异素因子之积：

$$\operatorname{rad}(n) := \prod_{p \mid n} p.$$

**$abc$ 猜想（Oesterlé–Masser, 1985）**：对任意 $\varepsilon \gt 0$，存在仅依赖 $\varepsilon$ 的常数 $K_\varepsilon \gt 0$，使得对任意两两互素的正整数 $a, b, c$ 只要满足 $a + b = c$，必有

$$c \;\le\; K_\varepsilon \cdot \operatorname{rad}(abc)^{1 + \varepsilon}.$$

（注：2012 年望月新一提出基于宇宙际 Teichmüller 理论的证明宣称，但学界对其关键推论仍存重大争议，故目前数学界普遍视 $abc$ 猜想为未决猜想。）

别小看这短短一行不等式——它的威力堪称核武器级别！例如取 $\varepsilon = 1/2$ 即可在 **3 行内证出渐近费马大定理**：若互素正整数满足 $x^n + y^n = z^n$，令 $a = x^n, b = y^n, c = z^n$，因 $\operatorname{rad}(x^n y^n z^n) = \operatorname{rad}(xyz) \le xyz \lt z^3$，得

$$z^n \le K_{1/2}\,(z^3)^{3/2} = K_{1/2}\, z^{9/2} \implies z^{n - 9/2} \le K_{1/2}.$$

由于 $z \ge 2$，只要 $n$ 足够大（如 $n \gt \frac{9}{2} + \frac{\log K_{1/2}}{\log 2}$），不等式立即爆炸矛盾！

**为什么人们如此确信 $abc$ 猜想是真的？因为它有完美的多项式版本——Mason–Stothers 定理（1981/1984）！**

**定理（Mason–Stothers）**：设 $a(t), b(t), c(t) \in \mathbb{C}[t]$ 是两两互素且不全为常数的多项式，满足 $a(t) + b(t) = c(t)$。记 $\operatorname{rad}(abc)$ 为 $abc$ 的首一无平方因子部分（即每个互异根只算一次），则

$$\max\bigl(\deg a,\; \deg b,\; \deg c\bigr) \;\le\; \deg\operatorname{rad}(abc) - 1.$$

**完整证明（仅需 Wronskian，8 行证完！）**：

**1.** 构造 Wronskian 行列式 $W(t) := a b' - a' b \in \mathbb{C}[t]$。若 $W \equiv 0$，则 $(a/b)' = 0$，故 $a/b$ 为常数；结合 $\gcd(a, b) = 1$ 知 $a, b, c$ 皆为常数，矛盾！因此 **$W \not\equiv 0$**。

**2.** 对 $a + b = c$ 求导得 $a' + b' = c'$，于是同时有三个等价表达：

$$W = a b' - a' b = a c' - a' c = b' c - b c'.$$

**3.** 考察整除性：设 $p(t) = t - \alpha$ 是 $a(t)$ 的 $m$ 重根（$m \ge 1$），则 $(t - \alpha)^{m-1}$ 同时整除 $a$ 与 $a'$，从而整除 $W = ab' - a'b$！把 $a$ 的所有互异根乘起来，得 $\frac{a}{\operatorname{rad}(a)} \mid W$。

**4.** 同理从 $W = ab' - a'b$ 与 $W = ac' - a'c$ 得出 $\frac{b}{\operatorname{rad}(b)} \mid W$ 和 $\frac{c}{\operatorname{rad}(c)} \mid W$！

**5.** 因为 $a, b, c$ 两两互素，它们的商彼此两两互素，于是三者之积整除非零多项式 $W$：

$$\frac{abc}{\operatorname{rad}(abc)} \;\Big|\; W.$$

**6.** 比较次数：因 $W = ab' - a'b$ 且 $W \not\equiv 0$，有 $\deg W \le \deg a + \deg b - 1$；另一方面由整除性有 $\deg a + \deg b + \deg c - \deg\operatorname{rad}(abc) \le \deg W$。联立消去 $\deg a + \deg b$ 即得：

$$\deg c \;\le\; \deg\operatorname{rad}(abc) - 1.$$

由对称性对 $a, b$ 同样成立！证毕。$\square$

对比一目了然：在多项式环 $\mathbb{C}[t]$ 中，我们有**导数 $\frac{d}{dt}$** 可以把 $m$ 重根降为 $m - 1$ 重根并用 Wronskian 一击毙命；而在整数环 $\mathbb{Z}$ 中，至今没有真正的“算术导数”满足 Leibniz 律！这正是数域 $abc$ 猜想难若登天的根本原因。

### 4.3 Vojta 字典：复分析与丢番图几何的大一统

1987 年，Paul Vojta 发现：复分析中 **Nevanlinna 值分布论**（研究全纯曲线 $f\colon \mathbb{C} \to X$ 多频繁地撞击除子 $D$）与**丢番图几何**（研究有理点 $P \in X(K)$ 多接近除子 $D$）之间存在一份逐字对应的翻译字典！

| Nevanlinna 值分布论（复分析） | 丢番图几何（数论） |
| :--- | :--- |
| 全纯映射 $f\colon \mathbb{C} \to X$ | 无限点列 $P \in X(K)$ |
| 特征函数 $T_f(r, D)$ | 全局高度 $h_D(P)$ |
| 接近函数 $m_f(r, D)$（沿圆周 $\lvert z\rvert = r$ 积分） | 阿基米德局部高度 $\sum_{v \mid \infty} \lambda_{D, v}(P)$ |
| 计数函数 $N_f(r, D)$（计零点重数） | 有限素点交点计数 $\sum_{v \nmid \infty} \lambda_{D, v}(P)$ |
| 第一基本定理 $m_f + N_f = T_f + O(1)$ | 局部高度分解 $h_D(P) = \sum_v \lambda_{D, v}(P) + O(1)$ |
| 第二基本定理 $m_f(r, D) + T_f(r, K_X) \le \varepsilon T_f(r, A) + O(1)$ | **Vojta 主猜想** $m(D, P) + h_{K_X}(P) \le \varepsilon h_A(P) + O(1)$ |

**Vojta 主猜想的震撼统一力**：只要把 $X$ 取成不同维度的代数簇，它几乎自动吞并了丢番图几何的全部巅峰定理——
- 取 $X = \mathbb{P}^1$、$D = \{\alpha_1, \dots, \alpha_m\}$（$K_{\mathbb{P}^1} = -2[\infty]$）：就是 **Roth 定理**（因为 $m - 2 \cdot 1 - \varepsilon$ 正好对应指数 $2 + \varepsilon$！）；
- 取 $X = \mathbb{P}^n$、$D =$ 一般位置超平面：就是 **Schmidt 子空间定理**；
- 取 $X = C$（亏格 $g \ge 2$，故典范除子 $K_C$ 丰沛）、$D = 0$：得到 $h_{K_C}(P) \le \varepsilon h_{K_C}(P) + O(1) \implies h_{K_C}(P)$ 有界，即 **Faltings 定理**！
- 对 $X = \mathbb{P}^1$、$D = \{0, 1, \infty\}$ 的精细分歧版本：就是 **$abc$ 猜想**！

---

## 小结

- **Brauer–Manin 障碍**：利用全局类域论 ABHN 正合列在 $X(K)$ 与 $X(\mathbb{A}_K)$ 之间插入 $X(\mathbb{A}_K)^{\mathrm{Br}}$；Iskovskikh 曲面通过四元数类 $\mathcal{A} = (-1, 3 - x^2)$ 给出 $\sum_v \operatorname{inv}_v = 1/2 \ne 0$ 的完美无解证明。
- **显式求有理点**：$r \lt g$ 时 Chabauty–Coleman 借 $p$-进积分消没微分与 Strassmann 定理给出显式上界 $\#C(\mathbb{Q}) \le \#C(\mathbb{F}_p) + 2g - 2$；$r \ge g$ 时 Kim 非阿贝尔 Chabauty 与二次 Chabauty 依靠幂零基本群与局部高度分解攻克了 $X_s^+(13)$ 等硬骨头。
- **$S$-单位、$abc$ 与 Vojta**：$u + v = 1$ 的有限性统领 Thue 与 Siegel 整数点定理；Mason–Stothers 用 Wronskian 8 行证完多项式版 $abc$，暴露整数环缺少“算术导数”的本质难题；Vojta 字典则将 Roth、Schmidt、Faltings 与 $abc$ 统一在单条不等式之下。

---

## 自检问题

1. **对 Iskovskikh 曲面 $y^2 + z^2 = (3 - x^2)(x^2 - 2)$，请完整验算 $p = 2$ 处按 $v_2(x)$ 划分的四类点均有 $(-1, 3 - x^2)_2 = -1$（并说明为何不存在使 $3 - x^2 = 0$ 或 $x^2 - 2 = 0$ 的 $\mathbb{Q}_2$-点，以及为何 $x = 0$ 确实在 $\mathbb{Q}_2$ 上有解）。**

<details markdown="1"><summary>点击显示答案</summary>

先看为何两个因子在 $\mathbb{Q}_2$ 上永不为零：$v_2(2) = 1$ 是奇数，故 $2 \notin (\mathbb{Q}_2^\times)^2$；$3 \equiv 3 \pmod 4$，而任何 $2$-进单位的平方必 $\equiv 1 \pmod 8$，故 $3 \notin (\mathbb{Q}_2^\times)^2$。因此 $x^2 - 2 \ne 0$ 且 $3 - x^2 \ne 0$ 在 $\mathbb{Q}_2$ 上恒成立。

再看 $x = 0$ 时的 $\mathbb{Q}_2$-解：方程化为 $y^2 + z^2 = -6$。取 $y = 1$，需解 $z^2 = -7$。因 $-7 \equiv 1 \pmod 8$，由 Hensel 引理（模 $8$ 版：若 $a \equiv 1 \pmod 8$ 则 $a$ 是 $\mathbb{Z}_2^\times$ 中的平方）存在 $z \in \mathbb{Z}_2$ 使 $z^2 = -7$，故 $(0, 1, z) \in X(\mathbb{Q}_2)$。

最后用[第 19 章](./19-quadratic-forms-hasse-minkowski.md)公式 $(-1, u)_2 = (-1)^{(u-1)/2}$（对奇单位 $u \in \mathbb{Z}_2^\times$）与 $(-1, 2)_2 = +1$（因 $1^2 + 1^2 = 2$ 是 $\mathbb{Q}(i)$ 的范数！）逐类验证：

1. **$v_2(x) \le -2$**：$3 - x^2 = -x^2(1 - 3x^{-2})$。因 $v_2(3x^{-2}) \ge 4$，有 $1 - 3x^{-2} \equiv 1 \pmod{16}$，是 $\mathbb{Q}_2^\times$ 中的平方！又 $(-1, x^2)_2 = +1$，故 $(-1, 3 - x^2)_2 = (-1, -1)_2 = (-1)^{(-1-1)/2} = -1$。
2. **$v_2(x) = -1$**：写 $x = u/2$（$u \in \mathbb{Z}_2^\times$），则 $3 - x^2 = (12 - u^2)/4$。因 $u^2 \equiv 1 \pmod 8$，有 $12 - u^2 \equiv 11 \equiv 3 \pmod 8$（从而 $\equiv 3 \pmod 4$），故 $(-1, 3 - x^2)_2 = (-1, 12 - u^2)_2 = (-1)^{(3-1)/2} = -1$。
3. **$v_2(x) \ge 1$**：$x \in 2\mathbb{Z}_2 \implies x^2 \in 4\mathbb{Z}_2 \implies 3 - x^2 \equiv 3 \pmod 4$，故 $(-1, 3 - x^2)_2 = -1$。
4. **$v_2(x) = 0$**：$x \in \mathbb{Z}_2^\times \implies x^2 \equiv 1 \pmod 8$，改用等价类 $\mathcal{A} = (-1, x^2 - 2)$，因 $x^2 - 2 \equiv 1 - 2 \equiv 3 \pmod 4$，故 $(-1, x^2 - 2)_2 = -1$。

四种情形穷尽全体 $\mathbb{Q}_2$，故对任意 $P_2 \in X(\mathbb{Q}_2)$ 恒有 $\operatorname{inv}_2(\mathcal{A}(P_2)) = 1/2$。$\square$

</details>

2. **设 $p = 5$，幂级数 $f(t) = 5 + t + 5t^2 + \frac{1}{5} t^3 + t^4 + \sum_{n=5}^\infty a_n t^n \in \mathbb{Q}_5[[t]]$ 满足 $v_5(a_n) \ge 0$ 且 $\lim_{n\to\infty} v_5(a_n) = +\infty$。用 Strassmann 定理求 $f(t)$ 在 $\mathbb{Z}_5$ 中至多有多少个零点（说明重数），并说明若亏格 $g = 2$、秩 $r = 1$ 的曲线 $C/\mathbb{Q}$ 在 $p = 5$ 处好约化且 $\#C(\mathbb{F}_5) = 6$，Coleman 上界给出什么结论。**

<details markdown="1"><summary>点击显示答案</summary>

**(1) Strassmann 定理**：逐项计算系数 $a_n$ 的 $5$-进估值：

- $v_5(a_0) = v_5(5) = 1$，
- $v_5(a_1) = v_5(1) = 0$，
- $v_5(a_2) = v_5(5) = 1$，
- $v_5(a_3) = v_5(1/5) = -1$，
- $v_5(a_4) = v_5(1) = 0$，
- 对所有 $n \ge 5$，$v_5(a_n) \ge 0$。

最小估值是 $m = \min_{n \ge 0} v_5(a_n) = -1$，且达到这一最小值的最大（也是唯一）下标为 $N = 3$。因此由 Strassmann 定理，**$f(t)$ 在 $\mathbb{Z}_5$ 中至多有 $3$ 个零点（计重数）**。

（直觉检验：两边同乘 $5$ 得到整系数级数 $g(t) = 5f(t) = 25 + 5t + 25t^2 + t^3 + 5t^4 + \sum_{n\ge 5} (5a_n)t^n \in \mathbb{Z}_5[[t]]$，模 $5$ 约化恰好是 $\bar{g}(t) = t^3 \in \mathbb{F}_5[t]$，由 Weierstrass 预备定理它在 $\mathbb{Z}_5$ 中的根个数等于 $3$ 次首一多项式的根个数，至多 $3$ 个！）

**(2) Coleman 上界**：因为 $g = 2$，$r = 1 \lt g = 2$，且 $p = 5 \gt 2g = 4$ 是好约化素数，Coleman 上界条件全部满足，因此

$$\#C(\mathbb{Q}) \le \#C(\mathbb{F}_5) + 2g - 2 = 6 + 2(2) - 2 = 8.$$

这意味着该曲线在 $\mathbb{Q}$ 上至多只有 $8$ 个有理点；若在计算机搜索中已经找到 $8$ 个互异有理点，就能立刻无须再做任何积分计算而宣布找齐全部有理点！$\square$

</details>

3. **请说明如何把 Mordell 曲线 $y^2 = x^3 + k$（$k \in \mathbb{Z}\setminus\{0\}$）的整数解 $(x, y) \in \mathbb{Z}^2$ 归约到某个数域上的 $S$-单位方程 $u + v = 1$（提示：利用三次分解 $x^3 + k = (x - \alpha_1)(x - \alpha_2)(x - \alpha_3)$ 与 Siegel 三项恒等式）。**

<details markdown="1"><summary>点击显示答案</summary>

在复数域上把三次多项式 $x^3 + k$ 分解为三个互异根（因为 $k \ne 0$，判别式 $-27k^2 \ne 0$）：

$$x^3 + k = (x - \alpha_1)(x - \alpha_2)(x - \alpha_3).$$

记分裂域为 $K = \mathbb{Q}(\alpha_1, \alpha_2, \alpha_3)$（也可以在二次域 $\mathbb{Q}(\sqrt{k})$ 里分解 $y^2 - k = x^3$，这里采用三次分解路线更通用）。设有限素点集 $S$ 包含 $K$ 的全部阿基米德位，以及整除 $6k$ 与判别式 $\Delta = (\alpha_1 - \alpha_2)^2(\alpha_2 - \alpha_3)^2(\alpha_3 - \alpha_1)^2$ 的全部有限素理想。

对任意整数解 $(x, y) \in \mathbb{Z}^2$，在 $\mathcal{O}_{K, S}$ 中有

$$(x - \alpha_1)(x - \alpha_2)(x - \alpha_3) = y^2.$$

关键观察：若素理想 $\mathfrak{p} \notin S$ 同时整除 $x - \alpha_i$ 与 $x - \alpha_j$（$i \ne j$），则 $\mathfrak{p} \mid (\alpha_j - \alpha_i) \mid \Delta$，与 $\mathfrak{p} \notin S$ 矛盾！因此在 $\mathcal{O}_{K, S}$ 中三个理想 $(x - \alpha_i)$ **两两互素**，而它们的乘积是完全平方 $(y)^2$，从而每个主理想 $(x - \alpha_i)$ 都是某个理想 $\mathfrak{a}_i$ 的平方！

在扩域或利用类群有限性（固定有限个商类代表 $\beta_i \in K^\times$，每个代表对应一种可能的平方类），我们可以把每个因子写成

$$x - \alpha_i = \beta_i\, w_i^2, \qquad w_i \in \mathcal{O}_{K, S}$$

的形式（这里需要一点技巧消去 $w_i$ 非单位部分：把 $x - \alpha_i = \beta_i w_i^2$ 两两相减得 $\alpha_j - \alpha_i = \beta_i w_i^2 - \beta_j w_j^2$；进一步在加入 $\sqrt{\beta_i \beta_j}$ 的有限扩域 $L/K$ 中做平方差分解：

$$\bigl(\sqrt{\beta_i}\, w_i - \sqrt{\beta_j}\, w_j\bigr)\bigl(\sqrt{\beta_i}\, w_i + \sqrt{\beta_j}\, w_j\bigr) = \alpha_j - \alpha_i \in \mathcal{O}_{L, S'}^\times!$$

其中 $S'$ 再补进整除各 $\beta_i$ 的素理想）。因为两个代数整数之积是 $S'$-单位，故**每个因子 $\sqrt{\beta_i} w_i \pm \sqrt{\beta_j} w_j$ 本身就是 $\mathcal{O}_{L, S'}^\times$ 中的 $S'$-单位！**

最后，取三组线性关系（或者直接对 $x - \alpha_i$ 代入 **Siegel 三项恒等式**）：

$$(\sqrt{\beta_1} w_1 - \sqrt{\beta_2} w_2) + (\sqrt{\beta_2} w_2 - \sqrt{\beta_3} w_3) + (\sqrt{\beta_3} w_3 - \sqrt{\beta_1} w_1) = 0.$$

记三个 $S'$-单位为 $U_1, U_2, U_3 \in \mathcal{O}_{L, S'}^\times$，即 $U_1 + U_2 + U_3 = 0$，同除以 $-U_3$ 即化为标准 **$S'$-单位方程**：

$$\left(-\frac{U_1}{U_3}\right) + \left(-\frac{U_2}{U_3}\right) = 1, \qquad u, v \in \mathcal{O}_{L, S'}^\times.$$

由 $S'$-单位方程的有限性（仅有有限多个 $(u, v)$），结合三者中一个线性方程确定的 $U_3$（因 $\alpha_j - \alpha_i = U_k V_k$ 且 $U_1, U_2$ 比值定死），每个 $(u, v)$ 只还原出有限个 $(w_1, w_2, w_3)$，进而只还原出有限个 $(x, y) \in \mathbb{Z}^2$！$\square$

</details>

4. **假设 $abc$ 猜想成立，严格证明：(a) 渐近费马大定理（对充分大的 $n$，$x^n + y^n = z^n$ 无互素正整数解）；(b) Catalan 方程 $x^p - y^q = 1$（要求 $x, y \ge 2$，整数 $p, q \ge 2$ 且满足 $1/p + 1/q \lt 1$，例如所有 $p, q \ge 3$）至多只有有限多组解 $(x, y, p, q)$（注：Mihăilescu 在 2002 年无条件证明了唯一解为 $3^2 - 2^3 = 1$）。**

<details markdown="1"><summary>点击显示答案</summary>

**(a) 渐近费马大定理**：设互素正整数 $x, y, z$ 满足 $x^n + y^n = z^n$（必有 $z \ge 2$）。令 $a = x^n,\; b = y^n,\; c = z^n$，三者互素且 $a + b = c$。根基满足

$$\operatorname{rad}(abc) = \operatorname{rad}(xyz) \le xyz \lt z^3.$$

在 $abc$ 猜想中取 $\varepsilon = 1/2$，得

$$z^n \le K_{1/2}\cdot \operatorname{rad}(abc)^{3/2} \lt K_{1/2}\, z^{9/2} \implies 2^{n - 9/2} \le z^{n - 9/2} \lt K_{1/2}.$$

故 $n \lt \frac{9}{2} + \frac{\log K_{1/2}}{\log 2}$，对所有大于此常数的指数 $n$ 无互素正整数解！

**(b) Catalan 方程（假设 $1/p + 1/q \le 5/6$，涵盖所有 $p, q \ge 2$ 且 $(p, q) \ne (2, 2)$！）**：把 $x^p - y^q = 1$ 改写为互素正整数和 $y^q + 1 = x^p$，取 $a = 1,\; b = y^q,\; c = x^p$。计算根基上界：

$$\operatorname{rad}(abc) = \operatorname{rad}(xy) \le xy.$$

又因 $y^q = x^p - 1 \lt x^p$，有 $y \lt x^{p/q}$ 以及 $x \gt y^{q/p}$，从而 $\operatorname{rad}(abc) \le x \cdot x^{p/q} = x^{1 + p/q}$。对任意 $\varepsilon \gt 0$，由 $abc$ 猜想得：

$$x^p \le K_\varepsilon\,(xy)^{1 + \varepsilon} \implies x^{p(1 - (1+\varepsilon)/p - (1+\varepsilon)/q)} = \frac{x^p}{x^{(1+\varepsilon)(1+p/q)}} \le K_\varepsilon.$$

把指数整理一下：

$$p - (1 + \varepsilon)\!\left(1 + \frac{p}{q}\right) = p\left(1 - (1 + \varepsilon)\!\left(\frac{1}{p} + \frac{1}{q}\right)\right).$$

因为所有满足 $p, q \ge 2$ 且 $1/p + 1/q \lt 1$ 的整数对中，$1/p + 1/q$ 的**最大值**恰好在 $\{p, q\} = \{2, 3\}$ 处取得，等于 $\frac{1}{2} + \frac{1}{3} = \frac{5}{6}$！因此我们可以固定取 $\varepsilon = \frac{1}{10}$，使

$$(1 + \varepsilon)\!\left(\frac{1}{p} + \frac{1}{q}\right) \le \frac{11}{10} \cdot \frac{5}{6} = \frac{11}{12} \implies 1 - (1 + \varepsilon)\!\left(\frac{1}{p} + \frac{1}{q}\right) \ge \frac{1}{12}!$$

代入上式即得统一上界：

$$2^{p/12} \le x^{p/12} \le K_{1/10}!$$

这立刻把 **$x$ 和 $p$ 同时锁死在有限范围内**（因 $x \ge 2$ 且 $p \ge 2$，必有 $x \le K_{1/10}^6$ 且 $p \le 12\log_2 K_{1/10}$）！进而 $y^q = x^p - 1 \le K_{1/10}^{12\log_2 K_{1/10}}$（有限上界），又因 $y \ge 2$，**$y$ 和 $q$ 也同时只有有限多种可能**！因此满足条件的解 $(x, y, p, q)$ 仅有有限组！$\square$

</details>

5. **利用本文完整证明的 Mason–Stothers 定理，给出“多项式费马大定理”的完整证明：对任意整数 $n \ge 3$，不存在两两互素且不全为常数的复多项式 $f, g, h \in \mathbb{C}[t]$ 满足 $f(t)^n + g(t)^n = h(t)^n$。**

<details markdown="1"><summary>点击显示答案</summary>

假设为了反证，存在整数 $n \ge 3$ 以及两两互素且不全为常数的复多项式 $f, g, h \in \mathbb{C}[t]$ 满足 $f^n + g^n = h^n$。显然 $f, g, h$ 中任何一个都不会是零多项式（若 $f = 0$ 则 $g^n = h^n$，因互素必皆为常数，矛盾）。

令 $a = f^n,\; b = g^n,\; c = h^n$。则 $a, b, c \in \mathbb{C}[t]$ 两两互素、不全为常数，且满足 $a + b = c$。计算根基的次数上界：

$$\deg\operatorname{rad}(abc) = \deg\operatorname{rad}(f^n g^n h^n) = \deg\operatorname{rad}(fgh) \le \deg(fgh) = \deg f + \deg g + \deg h.$$

记 $M := \max(\deg f,\; \deg g,\; \deg h)$。因为不全为常数，必有 **$M \ge 1$**。又显然 $\deg f + \deg g + \deg h \le 3M$，且 $\max(\deg a, \deg b, \deg c) = nM$。

应用 Mason–Stothers 定理：

$$nM = \max(\deg a, \deg b, \deg c) \le \deg\operatorname{rad}(abc) - 1 \le \deg f + \deg g + \deg h - 1 \le 3M - 1.$$

移项整理得

$$(n - 3)M \le -1.$$

但是 $n \ge 3$ 且 $M \ge 1$，左边必有 $(n - 3)M \ge 0$，不可能 $\le -1$！矛盾！

（顺便一提：为什么 $n = 2$ 时这一论证恰好失效？因为 $(2 - 3)M = -M \le -1$ 确实可以成立！对应的解就是大家熟悉的勾股多项式恒等式 $(t^2 - 1)^2 + (2t)^2 = (t^2 + 1)^2$，其中 $M = 2$，而 $\deg\operatorname{rad}(abc) = \deg\bigl(t(t-1)(t+1)(t^2+1)\bigr) = 5$，正好取到 Mason–Stothers 界 $4 \le 5 - 1 = 4$ 的等号！）$\square$

</details>

## 参考

- B. Poonen, *Rational Points on Varieties*, AMS Graduate Studies in Mathematics 186 (2017), Chapters 7–8（Brauer–Manin 障碍、Iskovskikh 曲面与下降障碍的经典标准教材）.
- A. Skorobogatov, *Torsors and Rational Points*, Cambridge Tracts in Mathematics 144 (2001)（Brauer–Manin 障碍与超越它的反例）.
- W. McCallum & B. Poonen, *The method of Chabauty and Coleman*, in *Explicit Methods in Number Theory*, Panoramas et Synthèses 36 (2012)（最清晰的 Chabauty–Coleman 与 Strassmann 入门综述）.
- J. S. Balakrishnan, N. Dogra, J. S. Müller, J. Tuitman & J. Vonk, *Explicit Chabauty–Kim for the split Cartan modular curve of level 13*, Annals of Mathematics 189 (2019), 885–944（二次 Chabauty 里程碑）.
- M. Hindry & J. H. Silverman, *Diophantine Geometry: An Introduction*, Springer GTM 201 (2000), Part D & Part F（Siegel 定理、$S$-单位方程、$abc$ 与 Vojta 字典）.
- E. Bombieri & W. Gubler, *Heights in Diophantine Geometry*, Cambridge University Press (2006), Chapter 14（Vojta 猜想与 Nevanlinna 对应）.
