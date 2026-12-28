# 无限博弈、决定性公理（AD）与描述集合论

> **路线图位置**：数理逻辑与公理集合论 · 第二部分（大基数、决定性与现代内模型前沿）· 第 5 章
> **前置知识**：[第 1 章 公理集合论 ZFC、序数、基数与选择公理光谱](./01-zfc-ordinals-cardinals-choice.md)、[第 2 章 哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性](./02-constructible-universe-l-and-hod.md)、[第 4 章 超滤、初等嵌入与大基数天梯](./04-ultrafilters-elementary-embeddings-large-cardinals.md)、[拓扑学第 1 章 点集拓扑基础](../../topology/docs/01-point-set-topology.md)、[分析与偏微分方程第 1 章 测度、Lebesgue 积分与 $L^p$ 空间](../../analysis-pde/docs/01-measure-lebesgue-lp.md)。
> **学习目标**：掌握 Baire 空间 $\omega^\omega$、Cantor 空间 $2^\omega$ 与 Gale–Stewart 无限博弈 $G(A)$ 的严格定义；在纯 $\mathrm{ZF}$ 中证明开/闭博弈决定性，理解 Martin Borel 决定性定理对替换公理的深刻依赖；严格证明决定性公理 $\mathrm{AD}$ 蕴含 $\mathbb{R}$ 不可良序（从而 $\neg\mathrm{AC}$）却仍允许 $\mathrm{AC}_\omega(\mathbb{R})$ 与 $\mathrm{DC}$；完整推导 $\mathrm{AD}$ 下的**三大正则性奇迹**（通过 Davis 博弈证完美集性质 PSP、通过 Banach–Mazur 博弈证 Baire 性质并彻底消灭 $\omega$ 上的非主超滤、通过全集 Lebesgue 可测与 Pettis 论证证 Cauchy 函数自动连续性及无 Hamel 基）；借 Martin 锥定理证明 Solovay 定理（$\mathrm{AD}$ 下 $\omega_1$ 是可测基数且闭无界滤子成为超滤），看懂连续统 $\lvert\mathbb{R}\rvert$ 如何从阿列夫序列中“失踪”以及满射序数 $\Theta$、Wadge 引理与 Solovay 序列的层级结构；最终抵达内模型 $L(\mathbb{R})$ 与“大基数 $\longleftrightarrow$ 决定性”的世纪等一致性定理。

---

## 1. 一句话总结

**在[第 1 章](./01-zfc-ordinals-cardinals-choice.md)中，完全选择公理 $\mathrm{AC}$ 把实数直线良序化，却同时放出了 Vitali 不可测集、Bernstein 集、Hamel 基与不连续线性函数等一众分析怪物；如果我们反其道而行之，在 $\mathrm{ZF}$ 中以无限双人博弈的决定性公理（$\mathrm{AD}$）取代 $\mathrm{AC}$，那么上述全部病态瞬间灰飞烟灭——实数的每一个子集都同时拥有完美集性质、Baire 性质与 Lebesgue 可测性，一切可加函数自动连续，$\omega$ 上不再有任何非主超滤，而 $\omega_1$ 反而凭闭无界滤子摇身成为可测基数，实数基数 $\lvert\mathbb{R}\rvert$ 彻底从阿列夫数轴上消失；更令人震撼的是，这一看似与 $\mathrm{ZFC}$ 水火不容的无选择天堂并非空中楼阁——Martin–Steel 与 Woodin 的世纪等一致性定理证明，只要 $\mathrm{ZFC}$ 宇宙拥有无穷多个 Woodin 基数，典范内模型 $L(\mathbb{R})$ 就天然满足 $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$！**

---

## 2. Gale–Stewart 无限博弈与决定性公理（$\mathrm{AD}$ / $\mathrm{AD}_{\mathbb{R}}$）

### 2.1 Baire 空间 $\omega^\omega$、Cantor 空间 $2^\omega$ 与实数编码

在描述集合论中，直接研究实直线 $\mathbb{R}$ 往往因为连通性而略显笨拙；更顺手的舞台是两个零维完全可分完备度量空间（Polish 空间，参看[拓扑学第 1 章](../../topology/docs/01-point-set-topology.md)）：

**1. Baire 空间 $\omega^\omega$**：全体自然数无穷序列 $x = (x(0), x(1), x(2), \dots)$ 的集合，赋予离散空间 $\omega$ 的可数乘积拓扑。其拓扑基由所有有限前缀 $s \in \omega^{\lt\omega}$ 切出的既开又闭的柱集给出：

$$N_s := \{x \in \omega^\omega : s \subset x\} = \{x \in \omega^\omega : \forall i \lt \lvert s\rvert,\ x(i) = s(i)\}.$$

配以超度量 $d(x, y) = 2^{-\min\{n : x(n) \ne y(n)\}}$（$x \ne y$），$\omega^\omega$ 成为完备可分度量空间。令人惊喜的是，**$\omega^\omega$ 与全体无理数空间 $\mathbb{R} \setminus \mathbb{Q}$ 同胚**：先取固定双射 $\phi \colon \omega \to \mathbb{Z}$，再把序列 $(a_0, a_1, a_2, \dots) \in \omega^\omega$ 映为唯一对应的无限连分数

$$\Phi(a_0, a_1, a_2, \dots) := \phi(a_0) + \cfrac{1}{(a_1 + 1) + \cfrac{1}{(a_2 + 1) + \cfrac{1}{(a_3 + 1) + \ddots}}} \in \mathbb{R} \setminus \mathbb{Q}.$$

由于无理数的正规无限连分数展开唯一且按词典序（交替单调）连续对应，上式给出 $\omega^\omega \cong \mathbb{R} \setminus \mathbb{Q}$ 的显式同胚。因为有理数集 $\mathbb{Q}$ 仅是可数集（测度为零、贫集、且不含任何完美集），所以关于不可数子集基数、完美集性质、Baire 性质、Lebesgue 可测性等绝大多数问题，在 $\mathbb{R}$ 与 $\omega^\omega$ 上完全等价——因此描述集合论习惯把 $\omega^\omega$（以及 $2^\omega$）中的元素直接称作**实数（reals）**。

**2. Cantor 空间 $2^\omega$**：全体二进制无穷序列 $x \colon \omega \to \{0, 1\}$ 的集合，作为 $\omega^\omega$ 的紧致闭子空间（同时与 $\mathcal{P}(\omega)$ 经由特征函数 $S \mapsto \chi_S$ 一一对应，并与 $[0, 1]$ 中的经典康托三分集同胚）。

### 2.2 Gale–Stewart 无限博弈 $G(A)$ 与必胜策略

给定任意子集 $A \subseteq \omega^\omega$（称为**支付集，payoff set**），定义二人完全信息零和无限博弈 **$G(A)$**（Gale–Stewart, 1953）：玩家 $\mathrm{I}$ 与玩家 $\mathrm{II}$ 轮流依次报出一个自然数：

| 回合 | 0 | 1 | 2 | 3 | $\cdots$ |
| :--- | :---: | :---: | :---: | :---: | :---: |
| 玩家 $\mathrm{I}$ | $a_0$ | | $a_2$ | | $\cdots$ |
| 玩家 $\mathrm{II}$ | | $a_1$ | | $a_3$ | $\cdots$ |

经过 $\omega$ 步后，双方共同拼出一条无穷序列（称为一局**对弈，play/run**）

$$x = (a_0, a_1, a_2, a_3, \dots) \in \omega^\omega.$$

胜负规则极其简明：**若 $x \in A$，则玩家 $\mathrm{I}$ 获胜；若 $x \notin A$，则玩家 $\mathrm{II}$ 获胜。**没有平局。

把“走法规则”严格形式化：记 $\omega^{\lt\omega}_{\mathrm{even}}$ 与 $\omega^{\lt\omega}_{\mathrm{odd}}$ 分别为偶数长度与奇数长度的有限自然数序列之集。

- **玩家 $\mathrm{I}$ 的策略（strategy）**是一个函数 $\sigma \colon \omega^{\lt\omega}_{\mathrm{even}} \to \omega$，根据当前已走出的偶数长局面决定下一步落子。若 $\mathrm{I}$ 严格按 $\sigma$ 应对 $\mathrm{II}$ 的序列 $b = (a_1, a_3, a_5, \dots) \in \omega^\omega$，记所产生的完整对弈为 $\sigma * b \in \omega^\omega$（满足 $a_{2k} = \sigma(a_0, a_1, \dots, a_{2k-1})$）。
- **玩家 $\mathrm{II}$ 的策略**是一个函数 $\tau \colon \omega^{\lt\omega}_{\mathrm{odd}} \to \omega$；面对 $\mathrm{I}$ 的序列 $a = (a_0, a_2, a_4, \dots) \in \omega^\omega$ 时产生的对弈记作 $a * \tau \in \omega^\omega$。
- 称 $\sigma$ 为 $\mathrm{I}$ 在 $G(A)$ 中的**必胜策略（winning strategy）**，若对一切 $b \in \omega^\omega$ 皆有 $\sigma * b \in A$；称 $\tau$ 为 $\mathrm{II}$ 的**必胜策略**，若对一切 $a \in \omega^\omega$ 皆有 $a * \tau \notin A$。
- 若 $\mathrm{I}$ 或 $\mathrm{II}$ 之一拥有必胜策略，称博弈 $G(A)$（或集合 $A$）是**决定的（determined）**。

注意双方**绝不可能同时拥有必胜策略**：只要让 $\sigma$ 与 $\tau$ 正面对决，便唯一确定一条对弈 $x = \sigma * \tau \in \omega^\omega$，而 $x \in A$ 与 $x \notin A$ 必居其一且不可兼得。

### 2.3 开/闭博弈的纯 ZF 决定性与 Martin 的 Borel 决定性定理

对于拓扑上最简单的开集与闭集，不需要任何选择公理就能证明博弈必然决定。

**定理 2.1（Gale–Stewart 闭/开博弈决定性，1953；在纯 $\mathrm{ZF}$ 中可证）**：若 $A \subseteq \omega^\omega$ 是闭集（或开集），则博弈 $G(A)$ 是决定的。

*证明（纯 $\mathrm{ZF}$，零选择公理）*：先设 $A$ 为闭集，故其补集 $U := \omega^\omega \setminus A$（即玩家 $\mathrm{II}$ 的获胜集）是开集。直觉上，若 $\mathrm{I}$ 无必胜策略，则 $\mathrm{II}$ 只要每步避免落入“$\mathrm{I}$ 必胜局面”即可获胜——但要彻底绕开从无穷多策略中挑选的 $\mathrm{AC}_\omega$ 陷阱，最严谨的做法是对“$\mathrm{II}$ 能在有限步内彻底锁定胜局的位置”做**超限序数分级**：

定义有限局面集合的递增序列 $\{W_\alpha\}_{\alpha \in \mathrm{Ord}} \subseteq \mathcal{P}(\omega^{\lt\omega})$：

1. $W_0 := \{s \in \omega^{\lt\omega} : N_s \subseteq U\}$（走到 $s$ 时，无论后续如何走，最终结果必落入开集 $U$，$\mathrm{II}$ 已提前获胜）；
2. 对任意序数 $\alpha$，设 $s \in \omega^{\lt\omega}$：
   - 若 $\lvert s\rvert$ 为奇数（轮到 $\mathrm{II}$ 走），令 $s \in W_{\alpha+1} \iff \exists b \in \omega,\ s^\frown\langle b\rangle \in W_\alpha$；
   - 若 $\lvert s\rvert$ 为偶数（轮到 $\mathrm{I}$ 走），令 $s \in W_{\alpha+1} \iff \forall a \in \omega,\ s^\frown\langle a\rangle \in W_\alpha$；
3. 对极限序数 $\lambda$，令 $W_\lambda := \bigcup_{\beta \lt \lambda} W_\beta$。

因为全体有限序列 $\omega^{\lt\omega}$ 是可数集，单调递增序列 $W_0 \subseteq W_1 \subseteq \dots$ 至多在某个序数 $\theta$ 处必然稳定，满足 $W_\theta = W_{\theta+1} =: W$（不需要 $\omega_1$ 正则，仅用 Hartogs 序数即可在纯 $\mathrm{ZF}$ 中保证稳定）。下面分两种情况：

**情形一：空序列 $\varnothing \in W$。**对每个 $s \in W$，记 $\rho(s) := \min\{\alpha : s \in W_\alpha\}$ 为它的**秩**。为玩家 $\mathrm{II}$ 构造典范必胜策略 $\tau$：每当轮到 $\mathrm{II}$ 走且当前奇数长局面 $s \in W$：
- 若 $\rho(s) = 0$，则 $N_s \subseteq U$，$\mathrm{II}$ 随便走 $0$ 即可；
- 若 $\rho(s) = \alpha + 1 \gt 0$，由定义存在 $b \in \omega$ 使 $s^\frown\langle b\rangle \in W_\alpha$，令 $\tau(s)$ 取**最小的**这样的自然数 $b$（自然数的良序性无需任何 $\mathrm{AC}$！）。

随后轮到 $\mathrm{I}$ 在偶数长局面 $t = s^\frown\langle b\rangle \in W_\alpha$ 走棋：无论 $\mathrm{I}$ 报出哪个 $a \in \omega$，只要 $\rho(t) \gt 0$，必有 $\rho(t^\frown\langle a\rangle) \lt \rho(t)$。因此每一轮 $\mathrm{II}$ 都严格压低秩 $\rho$；由序数的良基性，至多经有限步后对弈必进入 $W_0$，即某个前缀 $x \upharpoonright n$ 满足 $N_{x \upharpoonright n} \subseteq U$，于是最终对弈 $x \in U = \omega^\omega \setminus A$，$\mathrm{II}$ 必胜！

**情形二：$\varnothing \notin W$。**为玩家 $\mathrm{I}$ 构造典范必胜策略 $\sigma$：保持每一步局面都落在 $W$ 之外！具体地，若当前偶数长局面 $s \notin W = W_{\theta+1}$，由定义必存在 $a \in \omega$ 使得 $s^\frown\langle a\rangle \notin W_\theta = W$；令 $\sigma(s)$ 取**最小的**这样的自然数 $a$。接下来轮到 $\mathrm{II}$ 在奇数长局面 $t = s^\frown\langle a\rangle \notin W$ 走棋：无论 $\mathrm{II}$ 报出什么 $b \in \omega$，必有 $t^\frown\langle b\rangle \notin W$（否则按定义就有 $t \in W_{\theta+1} = W$，矛盾！）。由此归纳可知，整条无穷对弈 $x$ 的每一个有限前缀 $x \upharpoonright n$ 都满足 $x \upharpoonright n \notin W \supseteq W_0$，即 $N_{x \upharpoonright n} \not\subseteq U$。因为 $U = \omega^\omega \setminus A$ 是开集，若 $x \in U$ 则必有某个基本邻域 $N_{x \upharpoonright n} \subseteq U$，矛盾！故必有 $x \in A$，$\mathrm{I}$ 必胜！

若 $A$ 为开集，只需在构造中把 $\mathrm{I}$ 与 $\mathrm{II}$ 的角色（奇偶步条件）互换即可，证明完全相同。$\square$

顺着 Borel 层级（从开集出发经可数并与补集超限生成的最小 $\sigma$-代数）往上爬，决定性很快变得异常凶险：$\boldsymbol{\Sigma}^0_2$（$F_\sigma$）决定性由 Wolfe (1955) 证明，$\boldsymbol{\Sigma}^0_3$ 由 Morton Davis (1964) 证明，而跨越整个 Borel 层级的最终堡垒由 Donald A. Martin 于 1975 年攻克：

**定理 2.2（Martin Borel 决定性定理，1975）**：在 $\mathrm{ZFC}$（事实上仅在 $\mathrm{ZF} + \mathrm{DC}$）中，每一个 Borel 集 $A \subseteq \omega^\omega$ 都是决定的。

这一结果在元数学史上地位极其特殊：早在 1971 年，Harvey Friedman 就证明，**Borel 决定性在没有替换公理的 Zermelo 集合论 $\mathrm{ZC}$ 中不可证**——哪怕只证明 $\boldsymbol{\Sigma}^0_5$ 决定性，就必须在 $\mathrm{ZFC}$ 中利用替换公理把幂集公理迭代无穷多次（直达 $\beth_{\omega_1}$ 层次）！它是极少数表述完全初等（只涉及自然数序列的博弈）、却真正动用了完整替换公理的经典数学定理。

再往上一步，来到**解析集（$\boldsymbol{\Sigma}^1_1$，Borel 集的连续像）**时，$\mathrm{ZFC}$ 彻底失灵：在 Gödel 的可构造宇宙 $L$ 中存在不决定的 $\boldsymbol{\Sigma}^1_1$ 集；反过来，Martin (1970) 证明只要存在一个可测基数，全体 $\boldsymbol{\Sigma}^1_1$ 集便全部决定——大基数与决定性的宿命羁绊由此拉开了帷幕。

### 2.4 决定性公理（$\mathrm{AD}$）与实数决定性（$\mathrm{AD}_{\mathbb{R}}$）

既然 Borel 集全都决定，能否干脆把决定性提升为一条**涵盖 $\omega^\omega$ 全体子集的集合论公理**？1962 年，Jan Mycielski 与 Hugo Steinhaus 正式提出：

- **决定性公理（Axiom of Determinacy, $\mathrm{AD}$）**：对每一个子集 $A \subseteq \omega^\omega$，无限博弈 $G(A)$ 都是决定的。
- **实数决定性公理（Axiom of Real Determinacy, $\mathrm{AD}_{\mathbb{R}}$）**：对每一个子集 $A \subseteq \mathbb{R}^\omega$，由玩家 $\mathrm{I}$ 与 $\mathrm{II}$ 轮流报出**实数** $x_0, x_1, x_2, \dots \in \mathbb{R}$ 构成的无限博弈 $G_{\mathbb{R}}(A)$ 都是决定的。

显然 $\mathrm{AD}_{\mathbb{R}}$ 蕴含 $\mathrm{AD}$（只看每步实数的整数部分即可模拟自然数博弈），而且正如我们在第 5 节与[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)将会看到的，$\mathrm{AD}_{\mathbb{R}}$ 的一致性强度远高于 $\mathrm{AD}$，是现代无选择内模型与大基数前沿的核心公理。

### 2.5 完整证明：$\mathrm{AD} \implies \mathbb{R}$ 不可良序 $\implies \neg\mathrm{AC}$

为什么 $\mathrm{AD}$ 绝不可能与完全选择公理 $\mathrm{AC}$ 共存？原因非常直接：一旦 $\mathbb{R}$ 可以良序化，我们就拥有了“逐一枚举全体策略并做超限对角线破坏”的武器！

**定理 2.3（$\mathrm{AD}$ 排斥实数良序与 $\mathrm{AC}$）**：在 $\mathrm{ZF}$ 中，若 $\mathbb{R}$ 可以良序，则存在非决定的子集 $A \subseteq \omega^\omega$。因而 $\mathrm{AD} \implies \mathbb{R}\text{ 不可良序} \implies \neg\mathrm{AC}$。

*证明*：因为 $\omega^\omega \cong \mathbb{R} \setminus \mathbb{Q}$，假定 $\omega^\omega$ 可以良序，记其基数为初始序数 $\mathfrak{c} = \lvert\omega^\omega\rvert$。

**第一步：统计策略总数。**玩家 $\mathrm{I}$ 的全体策略构成函数空间 $\Sigma_{\mathrm{I}} = \omega^{\omega^{\lt\omega}_{\mathrm{even}}}$。由于 $\omega^{\lt\omega}_{\mathrm{even}}$ 是可数无限集，故存在自然双射 $\Sigma_{\mathrm{I}} \leftrightarrow \omega^\omega$，从而 $\lvert\Sigma_{\mathrm{I}}\rvert = \mathfrak{c}$；同理，玩家 $\mathrm{II}$ 的全体策略之集 $\Sigma_{\mathrm{II}}$ 也满足 $\lvert\Sigma_{\mathrm{II}}\rvert = \mathfrak{c}$。借助 $\omega^\omega$ 的良序，把双方全体策略分别排成长度为 $\mathfrak{c}$ 的超限序列：

$$\Sigma_{\mathrm{I}} = \{\sigma_\alpha : \alpha \lt \mathfrak{c}\}, \qquad \Sigma_{\mathrm{II}} = \{\tau_\alpha : \alpha \lt \mathfrak{c}\}.$$

**第二步：估算单个策略生成的对弈数。**固定任意 $\sigma \in \Sigma_{\mathrm{I}}$。当 $\mathrm{II}$ 遍历一切应答序列 $b \in \omega^\omega$ 时，映射 $b \mapsto \sigma * b$ 是**单射**（因为从 $\sigma * b$ 的奇数位坐标可以直接读回完整的 $b$！）。因此集合 $\{\sigma * b : b \in \omega^\omega\}$ 的基数恰为 $\mathfrak{c}$。同理，对任意 $\tau \in \Sigma_{\mathrm{II}}$，集合 $\{a * \tau : a \in \omega^\omega\}$ 的基数也恰为 $\mathfrak{c}$。

**第三步：超限对角线构造。**沿 $\alpha \lt \mathfrak{c}$ 超限递归挑选两个互不相交的实数序列 $\{x_\alpha\}_{\alpha \lt \mathfrak{c}}$ 与 $\{y_\alpha\}_{\alpha \lt \mathfrak{c}}$（分别用来“枪毙”$\sigma_\alpha$ 与 $\tau_\alpha$）：

- 在第 $\alpha$ 步，已选出的 $Y_{\lt\alpha} := \{y_\beta : \beta \lt \alpha\}$ 满足 $\lvert Y_{\lt\alpha}\rvert \le \lvert\alpha\rvert \lt \mathfrak{c}$（因为 $\mathfrak{c}$ 是初始序数！）。而 $\{\sigma_\alpha * b : b \in \omega^\omega\}$ 的基数为 $\mathfrak{c}$，故其中必存在不属于 $Y_{\lt\alpha}$ 的元素；利用 $\omega^\omega$ 的给定良序，取**最小的** $x_\alpha \in \{\sigma_\alpha * b : b \in \omega^\omega\} \setminus Y_{\lt\alpha}$。
- 接着记 $X_{\le\alpha} := \{x_\beta : \beta \le \alpha\}$，其基数 $\le \lvert\alpha\rvert + 1 \lt \mathfrak{c}$；同理，从基数为 $\mathfrak{c}$ 的集合 $\{a * \tau_\alpha : a \in \omega^\omega\}$ 中取**最小的** $y_\alpha \notin X_{\le\alpha}$。

令支付集 $A := \{y_\alpha : \alpha \lt \mathfrak{c}\}$。按构造，$x_\alpha \notin A$ 对一切 $\alpha \lt \mathfrak{c}$ 成立（因为若 $x_\alpha = y_\beta$，当 $\beta \lt \alpha$ 时违反 $x_\alpha \notin Y_{\lt\alpha}$，当 $\beta \ge \alpha$ 时违反 $y_\beta \notin X_{\le\beta}$）。于是：
- 对 $\mathrm{I}$ 的任意策略 $\sigma_\alpha$，存在对弈 $x_\alpha = \sigma_\alpha * b \notin A$，故 $\sigma_\alpha$ 不是 $\mathrm{I}$ 的必胜策略；
- 对 $\mathrm{II}$ 的任意策略 $\tau_\alpha$，存在对弈 $y_\alpha = a * \tau_\alpha \in A$，故 $\tau_\alpha$ 不是 $\mathrm{II}$ 的必胜策略。

因此 $G(A)$ 不是决定的，与 $\mathrm{AD}$ 矛盾！$\square$

**重要对照：$\mathrm{AD}$ 并非“彻底反选择”！**抛弃完全 $\mathrm{AC}$ 并不意味着经典分析随之瘫痪——恰恰相反，在[第 1 章](./01-zfc-ordinals-cardinals-choice.md)的选择公理光谱中：

1. **$\mathrm{AD}$ 自动蕴含实数子集族的可数选择公理 $\mathrm{AC}_\omega(\mathbb{R})$！**证明仅需 3 行：设 $\{E_n\}_{n \in \omega}$ 是一列非空子集 $E_n \subseteq \omega^\omega$。考虑博弈 $G$：玩家 $\mathrm{I}$ 在第 0 步报出 $n = a_0 \in \omega$（随后走什么无关紧要），玩家 $\mathrm{II}$ 在所有奇数步输出实数 $y = (a_1, a_3, a_5, \dots) \in \omega^\omega$，且 $\mathrm{II}$ 获胜当且仅当 $y \in E_n$。因为每个 $E_n$ 非空，$\mathrm{I}$ 不可能有必胜策略（不管 $\mathrm{I}$ 第一步报什么 $n$，$\mathrm{II}$ 只要照抄某个固定元素 $y \in E_n$ 就赢了）；于是由 $\mathrm{AD}$，$\mathrm{II}$ 必有必胜策略 $\tau$！此时令 $f(n)$ 为 $\mathrm{II}$ 按 $\tau$ 应对 $\mathrm{I}$ 的序列 $(n, 0, 0, \dots)$ 时输出的实数，则 $f(n) \in E_n$ 对一切 $n \in \omega$ 成立，$f$ 就是所需的显式选择函数！
2. **依赖选择公理 $\mathrm{DC}$ 可与 $\mathrm{AD}$ 和平共处！**$\mathrm{DC}$ 足以支撑几乎全部经典实分析与泛函分析（Lebesgue 测度的可数可加性、一般完备度量空间的 Baire 纲定理、可分空间上的 Hahn–Banach 定理等）；如第 5 节所述，在合适的大基数下，典范内模型 $L(\mathbb{R})$ 同时满足 $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$！

---

## 3. $\mathrm{AD}$ 的三大正则性奇迹与自动连续性

在 $\mathrm{ZFC}$ 中，为了确保实数子集“规矩”（没有不可测集、没有 Bernstein 集、没有不连续可加函数），我们只能把讨论限制在 Borel 集或解析集等小类里。一旦进入 $\mathrm{ZF} + \mathrm{AD}$ 的宇宙，**实数的每一个子集**——没有任何复杂度限制！——都会自动享有描述集合论的三大正则性。

### 3.1 奇迹一：完美集性质（PSP）与连续统假设的分裂

回顾[拓扑学第 1 章](../../topology/docs/01-point-set-topology.md)：度量空间中非空、闭且无孤立点的子集称为**完美集（perfect set）**；Polish 空间中的任何非空完美集都包含 Cantor 空间 $2^\omega$ 的同胚副本，因而基数至少为 $\lvert 2^\omega\rvert = \lvert\mathbb{R}\rvert$。称子集 $A \subseteq \mathbb{R}$ 具有**完美集性质（Perfect Set Property, PSP）**，若 $A$ 要么至多可数，要么包含一个非空完美子集。

**定理 3.1（Morton Davis, 1964）**：在 $\mathrm{ZF} + \mathrm{AD}$ 下，每个子集 $A \subseteq 2^\omega$（从而每个 $A \subseteq \mathbb{R}$）都具有完美集性质；特别地，每个不可数子集 $A \subseteq \mathbb{R}$ 都满足 $\lvert A\rvert = \lvert\mathbb{R}\rvert$。

*证明（展开博弈 / Cantor 博弈 $G^*(A)$）*：固定双射 $2^{\lt\omega} \leftrightarrow \omega$，把有限二进制串（**允许空串 $\varnothing$**）编码为自然数。给定 $A \subseteq 2^\omega$，定义博弈 $G^*(A)$：

- 第 $n$ 回合：玩家 $\mathrm{I}$ 报出一个有限二进制串 $s_n \in 2^{\lt\omega}$（可为空串），玩家 $\mathrm{II}$ 报出一个单比特 $i_n \in \{0, 1\}$；
- 最终拼出无穷二进制序列

$$x = s_0 {}^\frown \langle i_0\rangle {}^\frown s_1 {}^\frown \langle i_1\rangle {}^\frown s_2 {}^\frown \langle i_2\rangle {}^\frown \cdots \in 2^\omega.$$

（因为每回合至少追加一个比特 $i_n$，拼接结果必为无穷序列。）规则：**$x \in A$ 则 $\mathrm{I}$ 胜，否则 $\mathrm{II}$ 胜。**通过上述编码，$G^*(A)$ 等价于 $\omega^\omega$ 上的 Gale–Stewart 博弈，故由 $\mathrm{AD}$ 必有必胜策略。

**情形一：玩家 $\mathrm{I}$ 有必胜策略 $\sigma$。**对 $\mathrm{II}$ 的每一条二进制应答序列 $b = (i_0, i_1, \dots) \in 2^\omega$，令 $f(b) := \sigma * b \in A$（指拼接出的最终二进制序列）。我们验证映射 $f \colon 2^\omega \to 2^\omega$ **连续且单射**：
- **连续性**：$f(b)$ 的前 $n$ 个比特完全由前 $n$ 回合决定，从而仅依赖 $(i_0, \dots, i_{n-1})$，故 $f$ 连续。
- **单射性**：若 $b \ne b'$，取最小的下标 $k$ 使 $i_k \ne i'_k$。在前 $k$ 回合中，$\sigma$ 看到的对手历史 $(i_0, \dots, i_{k-1})$ 完全一致，因此 $\sigma$ 在第 $k$ 回合输出完全相同的串 $s_k$！紧跟在前缀 $s_0 {}^\frown \langle i_0\rangle \cdots {}^\frown s_k$ 之后的下一位比特，在 $f(b)$ 中为 $i_k$，在 $f(b')$ 中为 $i'_k \ne i_k$，故 $f(b) \ne f(b')$！

由于 $2^\omega$ 紧致而目标空间 Hausdorff，连续单射 $f$ 是到其像 $P := f(2^\omega) \subseteq A$ 的同胚。因为 $2^\omega$ 自身是紧致无孤立点的完美集，$P$ 即是 $A$ 中包含的一个非空完美子集！再由 Cantor–Bernstein 定理（纯 $\mathrm{ZF}$ 成立），$\lvert\mathbb{R}\rvert = \lvert 2^\omega\rvert = \lvert P\rvert \le \lvert A\rvert \le \lvert 2^\omega\rvert = \lvert\mathbb{R}\rvert$，故 $\lvert A\rvert = \lvert\mathbb{R}\rvert$。

**情形二：玩家 $\mathrm{II}$ 有必胜策略 $\tau$。**我们证明 $A$ 至多可数！记 $\mathcal{P}_\tau$ 为所有与 $\tau$ 相容的有限局面 $p = (s_0, i_0, \dots, s_{k-1}, i_{k-1})$ 之集，并记 $u(p) := s_0 {}^\frown \langle i_0\rangle \cdots {}^\frown s_{k-1} {}^\frown \langle i_{k-1}\rangle \in 2^{\lt\omega}$ 为该局面已拼出的二进制前缀。对 $x \in 2^\omega$ 与 $p \in \mathcal{P}_\tau$，称 $p$ **封锁了 $x$（bad for $x$）**，如果 $u(p) \subset x$，且对**每一个**有限串 $s \in 2^{\lt\omega}$（含空串）满足 $u(p){}^\frown s \subset x$，策略 $\tau$ 的应答 $\tau(p, s) \in \{0, 1\}$ 都与 $x$ 的下一位比特**相反**（即 $u(p){}^\frown s {}^\frown \langle\tau(p, s)\rangle \not\subset x$）。

**断言 A**：每个 $x \in A$ 都至少存在一个 $p \in \mathcal{P}_\tau$ 封锁了 $x$。
*证明*：反设不存在。从空局面 $p_0 = \varnothing \in \mathcal{P}_\tau$（显然 $u(p_0) = \varnothing \subset x$）出发，归纳地在第 $k$ 步因 $p_k$ 未封锁 $x$，必存在有限串 $s_k \in 2^{\lt\omega}$ 使 $u(p_k){}^\frown s_k {}^\frown \langle\tau(p_k, s_k)\rangle \subset x$（按固定枚举取最小的 $s_k$）。记 $p_{k+1} = (p_k, s_k, \tau(p_k, s_k))$，则极限对弈完全符合 $\tau$ 且恰好拼出 $x \in A$，与 $\tau$ 是 $\mathrm{II}$ 的必胜策略矛盾！

**断言 B**：每个 $p \in \mathcal{P}_\tau$ 至多封锁**一个** $x \in 2^\omega$。
*证明*：反设 $p$ 同时封锁两个相异序列 $x \ne y$。因两者皆延拓 $u(p)$，令 $m \ge \lvert u(p)\rvert$ 为 $x(m) \ne y(m)$ 的最小坐标，并令 $s \in 2^{\lt\omega}$ 为 $x$（亦即 $y$）从下标 $\lvert u(p)\rvert$ 到 $m - 1$ 的片段（若 $m = \lvert u(p)\rvert$ 则 $s = \varnothing$）。于是 $u(p){}^\frown s$ 同时是 $x$ 与 $y$ 的前缀，而 $\{x(m), y(m)\} = \{0, 1\}$，因此 $\tau(p, s) \in \{0, 1\}$ 必然命中 $x(m)$ 或 $y(m)$ 之一，与 $p$ 同时封锁 $x, y$ 矛盾！

集合 $\mathcal{P}_\tau$ 至多可数（它是 $\omega^{\lt\omega}$ 的子集）。结合断言 A 与断言 B，把每个 $x \in A$ 映到按固定枚举下第一个封锁 $x$ 的局面 $p \in \mathcal{P}_\tau$，便得到一个单射 $A \hookrightarrow \mathcal{P}_\tau$（纯 $\mathrm{ZF}$！），从而 $A$ 至多可数！$\square$

**$\mathrm{ZFC} + \mathrm{CH}$ 与 $\mathrm{ZF} + \mathrm{AD}$ 的鲜明对比**：回顾[第 1 章](./01-zfc-ordinals-cardinals-choice.md)中连续统假设在 $\mathrm{ZF}$ 下的三种分裂形式——
- $\mathrm{CH}_1$（阿列夫/良序形式）：$\lvert\mathbb{R}\rvert = \aleph_1$（存在双射 $\mathbb{R} \leftrightarrow \omega_1$）；
- $\mathrm{CH}_2$（无中间基数形式）：不存在子集 $A \subseteq \mathbb{R}$ 满足 $\aleph_0 \lt \lvert A\rvert \lt \lvert\mathbb{R}\rvert$（每个不可数实数子集皆与 $\mathbb{R}$ 等势）；
- $\mathrm{CH}_3$（弱形式）：$\neg(\aleph_1 \lt \lvert\mathbb{R}\rvert)$（不存在严格小于 $\lvert\mathbb{R}\rvert$ 的不可数良序实数子集）。

在 $\mathrm{ZFC} + \mathrm{CH}$ 下三者等价且同真，但由于 $\mathrm{AC}$ 的存在，仍可造出既不含完美集又不可数的 **Bernstein 集**，破坏了 PSP；而在 $\mathrm{ZF} + \mathrm{AD}$ 下，全集 PSP 自动成立，从而 **$\mathrm{CH}_2$ 与 $\mathrm{CH}_3$ 皆自动为真**，但因 $\mathbb{R}$ 不可良序，**$\mathrm{CH}_1$ 必然为假**！这以最戏剧化的方式揭示了：Cantor 最初追求“实数子集无中间基数”的直觉（完美集路线），其真正归宿反倒在 $\mathrm{AD}$ 而非 $\mathrm{AC}$ 一侧。

### 3.2 奇迹二：Baire 性质与“彻底消灭 $\omega$ 上的非主超滤”

回顾[拓扑学第 1 章](../../topology/docs/01-point-set-topology.md)：拓扑空间 $X$ 中的子集 $E$ 称为**贫集（meager / 第一纲集）**，如果 $E$ 是可数个无处稠密集之并；称 $E$ 为**余贫集（comeager）**，如果 $X \setminus E$ 是贫集；称 $A \subseteq X$ 具有 **Baire 性质（Baire property）**，如果存在开集 $U \subseteq X$ 使对称差 $A \triangle U = (A \setminus U) \cup (U \setminus A)$ 是贫集。

**Banach–Mazur 博弈 $G^{**}(A)$**：给定 $A \subseteq \omega^\omega$，玩家 $\mathrm{I}$ 与 $\mathrm{II}$ 轮流报出**非空**有限序列 $s_0, s_1, s_2, \dots \in \omega^{\lt\omega} \setminus \{\varnothing\}$，拼出无穷序列 $x = s_0 {}^\frown s_1 {}^\frown s_2 {}^\frown \cdots \in \omega^\omega$；$x \in A$ 则 $\mathrm{I}$ 胜，否则 $\mathrm{II}$ 胜。经典 **Banach–Mazur 定理**（在 $\mathrm{ZF} + \mathrm{AC}_\omega(\mathbb{R})$ 下成立，证明思路是通过策略在每步躲避或逼近可数个稠密开集）刻画了双方必胜的充要条件：
- 玩家 $\mathrm{II}$ 在 $G^{**}(A)$ 中有必胜策略 $\iff$ $A$ 是贫集；
- 玩家 $\mathrm{I}$ 在 $G^{**}(A)$ 中有必胜策略 $\iff$ 存在某个非空基本开集 $N_s$，使得 $N_s \setminus A$ 是贫集（即 $A$ 在 $N_s$ 中余贫）。

由此立刻从 $\mathrm{AD}$ 推出 **Baire 性质定理**：令开集 $U := \bigcup\{N_s : N_s \setminus A \text{ 是贫集}\}$。因为 $\omega^{\lt\omega}$ 可数，故 $U \setminus A = \bigcup_{N_s \subseteq U} (N_s \setminus A)$ 是可数个贫集之并，仍为贫集（此处用 $\mathrm{AC}_\omega(\mathbb{R})$ 或直接在 $\omega^\omega$ 中把每个无处稠密集换成其闭包的补集之并，从而仅需 $\mathrm{AC}_\omega(\mathbb{R})$）。再看 $A \setminus U$：对博弈 $G^{**}(A \setminus U)$ 应用 $\mathrm{AD}$：
- 若 $\mathrm{I}$ 有必胜策略，则存在某 $N_s$ 使 $N_s \setminus (A \setminus U)$ 贫，从而 $N_s \setminus A \subseteq N_s \setminus (A \setminus U)$ 亦贫；按定义必有 $N_s \subseteq U$，于是 $N_s \cap (A \setminus U) = \varnothing$，导致非空开集 $N_s$ 本身被 $N_s \setminus (A \setminus U)$ 覆盖而成贫集，违背 Baire 纲定理（$\omega^\omega$ 有可数基，其 Baire 纲定理在纯 $\mathrm{ZF}$ 中成立！）；
- 故必是 $\mathrm{II}$ 有必胜策略，从而 $A \setminus U$ 是贫集！

综上，$A \triangle U = (A \setminus U) \cup (U \setminus A)$ 是贫集——**在 $\mathrm{AD}$ 下，$\omega^\omega$（以及 $2^\omega, \mathbb{R}$）的每个子集都具有 Baire 性质！**

下面这一推论极具视觉冲击力：把[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的“超滤”放进 Cantor 空间 $2^\omega$ 的拓扑显微镜下，立刻看到它与 Baire 性质水火不容！

**定理 3.2（$\omega$ 上的非主超滤绝无 Baire 性质）**：在 $\mathrm{ZF}$ 中，自然数集 $\omega$ 上的任意非主超滤 $\mathcal{U} \subseteq \mathcal{P}(\omega) \cong 2^\omega$ 都不具有 Baire 性质。因此，**在 $\mathrm{ZF} + \mathrm{AD}$ 下，$\omega$ 上不存在任何非主超滤！**

*证明*：经特征函数 $S \mapsto \chi_S$ 把 $\mathcal{U}$ 视作 $2^\omega$ 的子集。它满足两条核心对称性：

1. **有限坐标改动不变性（尾事件性质）**：因为 $\mathcal{U}$ 非主，故包含一切余有限集；若两个集合 $S, T \subseteq \omega$ 仅在有限多个自然数上不同（即 $S \triangle T$ 有限），则 $S \in \mathcal{U} \iff T \in \mathcal{U}$。
2. **逐位取反对合互补性**：定义映射 $\Phi \colon 2^\omega \to 2^\omega$ 为逐位取反 $\Phi(x)(n) := 1 - x(n)$。显然 $\Phi$ 是 $2^\omega$ 到自身的同胚，且由超滤的极大性（$S \in \mathcal{U} \iff \omega \setminus S \notin \mathcal{U}$）立刻得到

$$\Phi(\mathcal{U}) = 2^\omega \setminus \mathcal{U}.$$

反设 $\mathcal{U}$ 具有 Baire 性质，即存在开集 $U \subseteq 2^\omega$ 使 $\mathcal{U} \triangle U$ 是贫集。我们首先证明 **Baire 纲的拓扑 Kolmogorov 0–1 律**：*$\mathcal{U}$ 要么是贫集，要么是余贫集！*

- 若 $U = \varnothing$，则 $\mathcal{U} = \mathcal{U} \triangle \varnothing$ 本身就是贫集。
- 若 $U \ne \varnothing$，则 $U$ 包含某个基本既开又闭的柱集 $N_s$（固定前 $k = \lvert s\rvert$ 位比特），从而 $N_s \setminus \mathcal{U} \subseteq U \setminus \mathcal{U}$ 是贫集。对**任意**另一个长度为 $k$ 的二进制串 $t \in 2^k$，定义同胚 $\psi_{s,t} \colon 2^\omega \to 2^\omega$：只把每个序列的前 $k$ 位中 $s$ 与 $t$ 不同的位置逐位翻转，其余坐标不动。由于 $\psi_{s,t}$ 仅修改有限个坐标，按性质 1 有 $\psi_{s,t}(\mathcal{U}) = \mathcal{U}$，且显然 $\psi_{s,t}(N_s) = N_t$！因为同胚把贫集映为贫集，于是对一切 $t \in 2^k$，

$$N_t \setminus \mathcal{U} = \psi_{s,t}(N_s \setminus \mathcal{U})$$

都是贫集。取全部 $2^k$ 个有限个柱集之并，立刻得出 $2^\omega \setminus \mathcal{U} = \bigcup_{t \in 2^k} (N_t \setminus \mathcal{U})$ 是贫集，即 $\mathcal{U}$ 是**余贫集**！

最后动用同胚 $\Phi$ 完成致命一击：
- 若 $\mathcal{U}$ 是贫集，则 $2^\omega \setminus \mathcal{U} = \Phi(\mathcal{U})$ 也是贫集，于是全空间 $2^\omega = \mathcal{U} \cup (2^\omega \setminus \mathcal{U})$ 是贫集，与 $2^\omega$ 的 Baire 纲定理矛盾！
- 若 $\mathcal{U}$ 是余贫集，则 $2^\omega \setminus \mathcal{U}$ 是贫集，从而 $\mathcal{U} = \Phi(2^\omega \setminus \mathcal{U})$ 也是贫集，同样推出 $2^\omega$ 是贫集，矛盾！$\square$

顺带可见，因为布尔素理想定理（BPI）等价于“每个滤子都可扩展为超滤”（参看[第 1 章](./01-zfc-ordinals-cardinals-choice.md)与[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)），故 $\mathrm{AD}$ 不仅否定完整 $\mathrm{AC}$，甚至连弱得多的 BPI 也一并否决。

### 3.3 奇迹三：全集 Lebesgue 可测与自动连续性

**定理 3.3（Mycielski–Świerczkowski, 1964）**：在 $\mathrm{ZF} + \mathrm{AD}$ 下，实直线 $\mathbb{R}$ 的每一个子集都是 Lebesgue 可测的（[分析与偏微分方程第 1 章](../../analysis-pde/docs/01-measure-lebesgue-lp.md)）。

其核心工具是**覆盖博弈（covering game）**：给定子集 $A \subseteq [0, 1]$ 与阈值 $\varepsilon \gt 0$，玩家 $\mathrm{I}$ 依次报出 $x \in [0, 1]$ 的二进制小数位（企图落入 $A$），而玩家 $\mathrm{II}$ 在第 $n$ 步报出一个有理端点的有限开区间并 $I_n$，其总长度受限为 $\mu(I_n) \le \varepsilon / 2^{n+1}$（企图用总测度 $\le \varepsilon$ 的开集 $\bigcup_n I_n$ 盖住 $x$）；若 $x \in A \setminus \bigcup_n I_n$ 则 $\mathrm{I}$ 胜，否则 $\mathrm{II}$ 胜。
- 若 $\mathrm{II}$ 有必胜策略，可以证明 $A$ 的外测度 $\mu^*(A) \le \varepsilon$（适当放宽步长即可控住覆盖）；
- 若 $\mathrm{I}$ 有必胜策略，利用策略树可从 $A$ 中挖出一个正测度的闭子集 $F \subseteq A$！

不断从 $A$ 中挖去闭子集直至剩余部分外测度为零，便在 $\mathrm{AC}_\omega(\mathbb{R})$ 配合下证明 $A$ 是 $F_\sigma$ 集与零测集之并，从而 Lebesgue 可测！Vitali 不可测集与 Banach–Tarski 分球悖论在 $\mathrm{AD}$ 宇宙中彻底绝迹。

更迷人的是，一旦“全集具有 Baire 性质”或“全集 Lebesgue 可测”成立，分析学中诸多线性映射就获得了惊人的**自动连续性（automatic continuity）**！

**定理 3.4（Cauchy 函数方程的自动连续性）**：假定实直线 $\mathbb{R}$ 的每个子集都具有 Baire 性质（或皆 Lebesgue 可测）——特别地，在 $\mathrm{ZF} + \mathrm{AD}$ 下——则 Cauchy 函数方程

$$f(x + y) = f(x) + f(y) \qquad (\forall x, y \in \mathbb{R})$$

的每一个解 $f \colon \mathbb{R} \to \mathbb{R}$ 都自动是线性函数 $f(x) = c x$（其中 $c = f(1)$）。

*证明（Baire 性质 / Pettis 差集法）*：由可加性易见 $f(0) = 0$、$f(-x) = -f(x)$，且对一切 $q \in \mathbb{Q}$ 与 $x \in \mathbb{R}$ 皆有 $f(q x) = q f(x)$。只需证 $f$ 在 $0$ 点连续即可：

任取 $\varepsilon \gt 0$，把 $\mathbb{R}$ 剖分为可数个子集之并：

$$\mathbb{R} = \bigcup_{n \in \mathbb{Z}} A_n, \qquad A_n := \left\{x \in \mathbb{R} : \frac{n\varepsilon}{2} \le f(x) \lt \frac{(n+1)\varepsilon}{2}\right\}.$$

由 $\mathbb{R}$ 的 Baire 纲定理（因为 $\mathbb{R}$ 有可数有理开区间基，纯 $\mathrm{ZF}$ 可证！），$\mathbb{R}$ 不是贫集，故必存在某个 $n \in \mathbb{Z}$ 使 $A_n$ 不是贫集。因为 $A_n$ 具有 Baire 性质（$A_n \triangle U$ 贫，其中开集 $U$ 必非空），存在某个非空开区间 $I = (a, b) \subseteq U$，使得 $A_n$ 在 $I$ 中**余贫**（即 $I \setminus A_n$ 是贫集）。

下面动用 **Pettis 差集技巧**：令 $\delta := (b - a)/2 \gt 0$，任取 $t \in (-\delta, \delta)$。此时平移交集 $J := I \cap (I + t)$ 仍是**非空开区间**！
- 因为 $A_n$ 在 $I$ 中余贫，故 $J \setminus A_n$ 是贫集；
- 因为平移是同胚，$A_n + t$ 在 $I + t$ 中余贫，故 $J \setminus (A_n + t)$ 也是贫集；
- 于是 $J \setminus \bigl(A_n \cap (A_n + t)\bigr) = (J \setminus A_n) \cup \bigl(J \setminus (A_n + t)\bigr)$ 是贫集。由 Baire 纲定理，非空开区间 $J$ 不是贫集，故 $A_n \cap (A_n + t)$ 必**非空**！

任取 $x \in A_n \cap (A_n + t)$，则 $x \in A_n$ 且 $x - t \in A_n$。按 $A_n$ 的定义，两者函数值同落在长度为 $\varepsilon / 2$ 的半开区间内，故由可加性：

$$\lvert f(t)\rvert = \lvert f(x) - f(x - t)\rvert \le \frac{\varepsilon}{2} \lt \varepsilon.$$

这就证明了 $f$ 在 $0$ 点连续！由可加性 $f(x + h) - f(x) = f(h)$，$f$ 处处连续；再结合 $f(q) = f(1) \cdot q$ 在稠密集 $\mathbb{Q}$ 上成立，立刻得到 $f(x) = f(1) \cdot x$ 对一切 $x \in \mathbb{R}$ 成立。$\square$

（注：若改用全集 Lebesgue 可测性，由可数可加性知某 $A_n$ 测度为正，再由 **Steinhaus 定理**知差集 $A_n - A_n$ 包含某个开区间 $(-\delta, \delta)$，立即得到完全相同的结论！）

**两大直接推论**：
1. **$\mathbb{R}$ 作为 $\mathbb{Q}$-向量空间不存在 Hamel 基**：若存在 Hamel 基 $\mathcal{B}$，任取两个不同基向量 $e_1, e_2 \in \mathcal{B}$，定义 $\mathbb{Q}$-线性映射 $f$ 使 $f(e_1) = 1$ 而对所有 $e \in \mathcal{B} \setminus \{e_1\}$ 令 $f(e) = 0$；则 $f$ 满足 Cauchy 方程却不为 $cx$（因为 $f(e_1) \ne 0$ 而 $f(e_2) = 0$），矛盾！
2. **可分 Banach 空间上的自动连续性（Garnir–Wright / Solovay）**：把上述 Pettis 论证推广到可分实 Banach 空间 $X$ 与 $Y$ 之间的任意线性算子 $T \colon X \to Y$（在 $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$ 下），只要每个子集具有 Baire 性质，所有线性泛函与线性算子都**自动连续**——代数对偶空间与连续对偶空间彻底重合！

---

## 4. 决定性如何生出大基数：$\omega_1$ 可测与连续统的失踪

到这里，你或许以为 $\mathrm{AD}$ 只是“压制病态、削弱集合论”的温和公理。接下来的一幕将彻底颠覆这一印象：**$\mathrm{AD}$ 不仅没有削弱无穷，反而凭空在 $\omega_1$ 上催生出了[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)中的顶级大基数——可测基数！**

### 4.1 Solovay 定理：$\mathrm{AD}$ 下 $\omega_1$ 是可测基数

回想刚才 3.2 节的惊人结论：在 $\mathrm{AD}$ 下，**$\omega$ 上连一个非主超滤都没有**。然而往上仅仅跨出一级，来到第一个不可数序数 $\omega_1$ 时，奇迹发生了：

**定理 4.1（Solovay, 1967）**：在 $\mathrm{ZF} + \mathrm{AD}$ 下，**$\omega_1$ 是一个可测基数**——具体而言，$\omega_1$ 上存在一个 $\omega_1$-完备（即可数完备）的非主超滤 $\mathcal{U}$；事实上，**$\omega_1$ 上的闭无界滤子（club filter）$\mathcal{C}_{\omega_1}$ 本身就是一个 $\omega_1$-完备超滤！**

**如何化解“$\omega$ 上无非主超滤，而 $\omega_1$ 却可测”以及“$\mathrm{ZFC}$ 下可测基数必强不可达”的双重悖论？**
- 在 $\mathrm{ZFC}$ 中，为了证明可测基数 $\kappa$ 必满足 $\kappa \gt 2^{\aleph_0}$（从而 $\omega_1$ 不可能可测），我们需要把 $\mathcal{P}(\omega)$ 良序化以与 $\kappa$ 比较大小；在 $\mathrm{AD}$ 下 $\mathbb{R}$ 不可良序，这条防线根本不存在！
- 同样，$\omega$ 上的超滤之所以被 Baire 性质消灭，是因为 $\mathcal{P}(\omega) \cong 2^\omega$ 具有紧致乘积拓扑与逐位取反对合；而 $\omega_1$ 上的闭无界滤子天然受博弈决定性护航，反倒一步登天成了超滤！

下面给出借助 **Turing 度**与 **Martin 锥定理**的完整、透彻证明！

**第一步：Martin 锥定理（1968）。**对两个实数 $x, y \in \omega^\omega$，记 $x \le_T y$ 表示存在以 $y$ 为神谕（oracle）的图灵机能计算出 $x$（即 $x$ **图灵可归约**于 $y$）；记 $x \equiv_T y \iff (x \le_T y \land y \le_T x)$，其等价类 $[x]_T$ 称为 **Turing 度**。称子集 $D \subseteq \omega^\omega$ 为 **Turing 不变的**，如果 $x \in D \land y \equiv_T x \implies y \in D$。

**引理 4.2（Martin 锥定理）**：在 $\mathrm{ZF} + \mathrm{AD}$ 下，对每一个 Turing 不变集 $D \subseteq \omega^\omega$，必存在某个实数 $x_0 \in \omega^\omega$，使得整个**上锥（cone）** $\{z \in \omega^\omega : x_0 \le_T z\}$ 要么完全包含在 $D$ 中，要么与 $D$ 完全不相交。

*证明*：考虑博弈 $G(D)$。由 $\mathrm{AD}$，必有一方有必胜策略，不妨设玩家 $\mathrm{I}$ 有必胜策略 $\sigma$（$\mathrm{II}$ 胜的情形完全对称）。固定一个可计算双射 $\omega^{\lt\omega}_{\mathrm{even}} \leftrightarrow \omega$，把策略 $\sigma$ 编码为单个实数 $x_0 \in \omega^\omega$。现在任取满足 $x_0 \le_T z$ 的实数 $z \in \omega^\omega$，让玩家 $\mathrm{II}$ 在奇数步照抄 $z$（即 $a_{2k+1} = z(k)$）来应对 $\sigma$，记完整对弈为 $w = \sigma * z \in \omega^\omega$。观察图灵归约关系：
- 一方面，$z \le_T w$（只需读出 $w$ 的全部奇数位坐标）；
- 另一方面，$w \le_T x_0 \oplus z \equiv_T z$（因为有 $z$ 为神谕就能算出 $x_0$ 从而一步步模拟策略 $\sigma$，再拼入 $z$ 自身即得整条对弈 $w$！）。

因此 $w \equiv_T z$！由于 $\sigma$ 是 $\mathrm{I}$ 的必胜策略，必有 $w \in D$；由 $D$ 的 Turing 不变性，立得 $z \in D$！故整个上锥 $\{z : x_0 \le_T z\} \subseteq D$。若 $\mathrm{II}$ 有必胜策略 $\tau$，取 $x_0$ 为 $\tau$ 的编码即得 $\{z : x_0 \le_T z\} \cap D = \varnothing$。$\square$

**第二步：沿着 $\omega_1^{\mathrm{ck}}$ 推前，构造 $\omega_1$ 上的 $\omega_1$-完备非主超滤 $\mathcal{U}$。**对任意实数 $z \in \omega^\omega$，记 $\omega_1^{\mathrm{ck}}(z)$ 为相对 $z$ 的 **Church–Kleene 序数**，即不能由任何 $z$-可计算的 $\omega$ 上良序所实现的最小序数：

$$\omega_1^{\mathrm{ck}}(z) := \sup\bigl\{\lVert e\rVert : e \in \mathrm{WO}\text{ 且 } e \le_T z\bigr\} \lt \omega_1,$$

其中 $\mathrm{WO} \subseteq \omega^\omega$ 表示编码了 $\omega$ 上良序关系的实数集，$\lVert e\rVert \lt \omega_1$ 为该良序的序型。显见 $\omega_1^{\mathrm{ck}}(z)$ 仅依赖于 $z$ 的 Turing 度 $[z]_T$。对任意子集 $A \subseteq \omega_1$，定义

$$A \in \mathcal{U} \iff \exists x_0 \in \omega^\omega\ \forall z \ge_T x_0,\ \omega_1^{\mathrm{ck}}(z) \in A.$$

检验 $\mathcal{U}$ 是 $\omega_1$ 上的**$\omega_1$-完备非主超滤**：
- **极大性（超滤）**：集合 $D_A := \{z \in \omega^\omega : \omega_1^{\mathrm{ck}}(z) \in A\}$ 是 Turing 不变的！由 Martin 锥定理，必有 $A \in \mathcal{U}$ 或 $\omega_1 \setminus A \in \mathcal{U}$（且因任意两个锥有公共上界 $x_0 \oplus x_1$，两者不可兼得）。
- **$\omega_1$-完备性（可数交封闭）**：设 $\{A_n\}_{n \in \omega} \subseteq \mathcal{U}$。借助 $\mathrm{AD}$ 蕴含的 $\mathrm{AC}_\omega(\mathbb{R})$（或 $\mathrm{DC}$），为每个 $n$ 选出一个锥底 $x_n \in \omega^\omega$ 见证 $A_n \in \mathcal{U}$，再把它们有效并合为单个实数 $x^* := \bigoplus_{n \in \omega} x_n$（通过可计算配对函数令 $x^*(\langle n, k\rangle) = x_n(k)$）。于是对任何 $z \ge_T x^*$ 与每个 $n \in \omega$ 皆有 $z \ge_T x_n$，从而 $\omega_1^{\mathrm{ck}}(z) \in \bigcap_{n \in \omega} A_n$，故 $\bigcap_{n \in \omega} A_n \in \mathcal{U}$！
- **非主性**：对任意固定序数 $\alpha \lt \omega_1$，任取 $x_\alpha \in \mathrm{WO}$ 使 $\lVert x_\alpha\rVert = \alpha$；则对一切 $z \ge_T x_\alpha$ 皆有 $\omega_1^{\mathrm{ck}}(z) \gt \alpha$，故 $\{\alpha\} \notin \mathcal{U}$（事实上每个有界子集都不在 $\mathcal{U}$ 中）。

至此，**我们已经在 15 行内彻底证明了 $\omega_1$ 在 $\mathrm{AD}$ 下是可测基数！**

**第三步：为何 $\mathcal{U}$ 恰等于闭无界滤子 $\mathcal{C}_{\omega_1}$？**

**1. $\mathcal{C}_{\omega_1} \subseteq \mathcal{U}$（每个 club 都在 $\mathcal{U}$ 中）**：设 $C \subseteq \omega_1$ 是闭无界集，记 $f(\alpha) := \min(C \setminus (\alpha + 1))$。设计博弈 $G_C$：$\mathrm{I}$ 在偶数步拼出实数 $x$，$\mathrm{II}$ 在奇数步拼出实数 $y$；规则是 **$\mathrm{II}$ 胜当且仅当：$x \notin \mathrm{WO}$，或者（$x, y \in \mathrm{WO}$ 且 $\lVert y\rVert \ge f(\lVert x\rVert)$）**。玩家 $\mathrm{I}$ 绝不可能有必胜策略 $\sigma$：否则 $B := \{\sigma * y : y \in \omega^\omega\} \subseteq \mathrm{WO}$ 是 $\mathrm{WO}$ 中的解析（$\boldsymbol{\Sigma}^1_1$）子集，由经典的 **$\boldsymbol{\Sigma}^1_1$ 有界性定理**（Lusin–Sierpiński，仅需 $\mathrm{ZF}+\mathrm{AC}_\omega(\mathbb{R})$），$\sup\{\lVert x\rVert : x \in B\} = \beta \lt \omega_1$，于是 $\mathrm{II}$ 只要无视 $\sigma$ 直接报出一个固定 $y_0 \in \mathrm{WO}$ 满足 $\lVert y_0\rVert \ge f(\beta)$ 就能击败 $\sigma$，矛盾！故由 $\mathrm{AD}$，$\mathrm{II}$ 有必胜策略 $\tau$，记其编码为 $x_0$。现在任取 $z \ge_T x_0$ 与任意 $\alpha \lt \omega_1^{\mathrm{ck}}(z)$：取 $z$-可计算的 $x \in \mathrm{WO}$ 使 $\lVert x\rVert = \alpha$，则 $y = x * \tau \le_T x \oplus x_0 \le_T z$ 也是 $z$-可计算的良序，因而

$$\alpha = \lVert x\rVert \lt f(\alpha) \le \lVert y\rVert \lt \omega_1^{\mathrm{ck}}(z),$$

且 $f(\alpha) \in C$！因为 $\alpha \lt \omega_1^{\mathrm{ck}}(z)$ 任意，说明 $C \cap \omega_1^{\mathrm{ck}}(z)$ 在 $\omega_1^{\mathrm{ck}}(z)$ 中无界；由 $C$ 闭即得 $\omega_1^{\mathrm{ck}}(z) \in C$！故 $C \in \mathcal{U}$。

**2. $\mathcal{U} \subseteq \mathcal{C}_{\omega_1}$（$\mathcal{U}$ 中每个集合都包含一个 club）**：若 $A \in \mathcal{U}$ 且锥底为 $x_0$，注意到相对可构造层级 $L_{\omega_1}[x_0]$ 具有可定义的良序（因而无须 $\mathrm{AC}$ 即可做 Skolem 壳），集合 $C_{x_0} := \{\alpha \lt \omega_1 : L_\alpha[x_0] \prec L_{\omega_1}[x_0]\}$ 是 $\omega_1$ 中的闭无界集，且其中每个 $\alpha$ 都是可数 $x_0$-容许（$x_0$-admissible）序数；由相对化的 **Sacks 定理**（每个大于 $\omega$ 的可数 $x_0$-容许序数都形如 $\omega_1^{\mathrm{ck}}(z)$，其中 $z \ge_T x_0$），必有 $C_{x_0} \subseteq A$，故 $A \in \mathcal{C}_{\omega_1}$！

于是 **$\mathcal{U} = \mathcal{C}_{\omega_1}$**：在 $\mathrm{AD}$ 下，一个极其初等的组合对象——$\omega_1$ 上的闭无界滤子——竟然就是一颗正规 $\omega_1$-完备超滤！（更令人称奇的是，Solovay 进一步证明在 $\mathrm{AD}$ 下 $\omega_2$ 也是可测基数，而且 $\omega_1, \omega_2$ 之后紧接着出现一整串奇异基数 $\omega_3, \omega_4, \dots, \omega_\omega$，它们全部具有可数共尾性或 $\omega_1/\omega_2$ 共尾性！）

### 4.2 连续统的失踪：$\lvert\mathbb{R}\rvert$ 与一切不可数 $\aleph_\alpha$ 严格不可比

在 $\mathrm{ZFC}$ 中，基数按单射构成线性良序，连续统 $\lvert\mathbb{R}\rvert = 2^{\aleph_0}$ 必定落到某一个 $\aleph_\alpha$（$\alpha \ge 1$）头上。可在 $\mathrm{AD}$ 宇宙中，连续统直接从阿列夫数轴上**人间蒸发**了！

**定理 4.3（连续统的不可比性）**：在 $\mathrm{ZF} + \mathrm{AD}$ 下，对**每一个**序数 $\alpha \ge 1$，$\lvert\mathbb{R}\rvert$ 与 $\aleph_\alpha$ 在单射意义下**严格不可比**——既不存在单射 $\mathbb{R} \hookrightarrow \aleph_\alpha$，也不存在单射 $\aleph_\alpha \hookrightarrow \mathbb{R}$。

*证明（仅需 4 行）*：
1. 若存在单射 $f \colon \mathbb{R} \hookrightarrow \aleph_\alpha$，把序数 $\aleph_\alpha$ 上的良序沿 $f$ 拉回即可将 $\mathbb{R}$ 良序化，与定理 2.3（$\mathrm{AD} \implies \mathbb{R}$ 不可良序）直接矛盾！
2. 若存在单射 $g \colon \aleph_\alpha \hookrightarrow \mathbb{R}$，因 $\alpha \ge 1$ 故 $\omega_1 \le \aleph_\alpha$，限制得单射 $g \upharpoonright \omega_1 \colon \omega_1 \hookrightarrow \mathbb{R}$。记其像为 $A = g(\omega_1) \subseteq \mathbb{R}$，则 $A$ 不可数且可良序（与 $\omega_1$ 双射）。但由完美集性质（定理 3.1），不可数集 $A$ 包含非空完美子集 $P \cong 2^\omega \cong \mathbb{R}$，于是得到复合单射 $\mathbb{R} \hookrightarrow P \hookrightarrow A \leftrightarrow \omega_1$，再次把 $\mathbb{R}$ 良序化，矛盾！$\square$

这意味着在 $\mathrm{AD}$ 的基数偏序图中，$\aleph_0$ 上方立刻分出两条永不相交的平行支路：一边是良序基数之塔 $\aleph_1 \lt \aleph_2 \lt \dots$，另一边是孤悬于外的连续统 $\lvert\mathbb{R}\rvert$，两者之间没有任何单射桥梁！

### 4.3 满射视角：$\mathbb{R} \twoheadrightarrow \omega_1$、$\Theta$、Wadge 层级与 Solovay 序列

尽管不存在单射 $\omega_1 \hookrightarrow \mathbb{R}$，方向倒过来却存在典范的**满射** $\pi \colon \omega^\omega \twoheadrightarrow \omega_1$！只需定义：

$$\pi(x) := \begin{cases} \lVert x\rVert, & x \in \mathrm{WO}, \\ 0, & x \notin \mathrm{WO}. \end{cases}$$

因为每个可数序数 $\alpha \lt \omega_1$ 都可以实现为 $\omega$ 上某个良序的序型，故 $\pi$ 是满射！这生动地展示了无选择集合论与 $\mathrm{ZFC}$ 的深刻差异：在 $\mathrm{ZFC}$ 中满射 $X \twoheadrightarrow Y$ 自动产生单射 $Y \hookrightarrow X$（挑出每个纤维里的一个代表元），而在 $\mathrm{AD}$ 下我们能把实数连续不断地“拍扁”覆盖到 $\omega_1$ 上，却永远无法从每个纤维里同步挑出一条截面！

顺着这一思路，既然单射无法度量 $\mathbb{R}$ 在序数轴上的投影高度，描述集合论便改用**满射**来定义 $\mathrm{AD}$ 宇宙中最核心的基数不变量——**序数 $\Theta$**：

$$\Theta := \sup\bigl\{\alpha \in \mathrm{Ord} : \exists\text{ 满射 } \mathbb{R} \twoheadrightarrow \alpha\bigr\}.$$

（等价地，$\Theta$ 是 $\mathbb{R}$ 上全体预良序（prewellordering）之长度的上确界。）在 $\mathrm{ZFC}$ 中，$\Theta$ 平淡无奇地就是 $(2^{\aleph_0})^+$；而在 $\mathrm{ZF} + \mathrm{AD}$ 下，$\Theta$ 是一个庞大到超乎想象的**弱不可达基数兼可测基数之极限**！

更令人惊叹的是，$\Theta$ 恰好度量了全体实数子集的拓扑复杂度阶梯——**Wadge 层级（Wadge hierarchy）**。对 $A, B \subseteq \omega^\omega$，若存在**连续函数** $f \colon \omega^\omega \to \omega^\omega$ 使 $A = f^{-1}(B)$（即对一切 $x \in \omega^\omega$ 有 $x \in A \iff f(x) \in B$），称 $A$ **Wadge 归约**于 $B$，记作 $A \le_W B$（直觉上“判定 $A$ 比判定 $B$ 更简单”）。

**定理 4.4（Wadge 引理，1972）**：在 $\mathrm{ZF} + \mathrm{AD}$ 下，对**任意**两个子集 $A, B \subseteq \omega^\omega$，必有

$$A \le_W B \qquad \text{或} \qquad B \le_W \omega^\omega \setminus A.$$

*证明（Wadge 博弈 $G_W(A, B)$）*：设计博弈 $G_W(A, B)$——玩家 $\mathrm{I}$ 每步报出一个自然数，拼成序列 $x \in \omega^\omega$；玩家 $\mathrm{II}$ 每步既可报出一个自然数，也可选择“跳过（pass）”（只需编码 $0$ 为“跳过”、$n + 1$ 表示输出自然数 $n$，即可纳入标准 $\omega^\omega$ 博弈）。规则：**玩家 $\mathrm{II}$ 获胜当且仅当 $\mathrm{II}$ 总共输出了无穷多个自然数（拼成 $y \in \omega^\omega$）且满足 $x \in A \iff y \in B$。**

由 $\mathrm{AD}$，博弈 $G_W(A, B)$ 必有必胜策略：
- **若 $\mathrm{II}$ 有必胜策略 $\tau$**：面对 $\mathrm{I}$ 的任意输入 $x \in \omega^\omega$，记 $f(x) \in \omega^\omega$ 为 $\mathrm{II}$ 按 $\tau$ 输出的无穷序列。因为 $f(x)$ 的第 $k$ 位输出是在 $\mathrm{I}$ 走完有限步后确定的，故 $f \colon \omega^\omega \to \omega^\omega$ 是**连续函数**；且获胜条件直接保证 $x \in A \iff f(x) \in B$，即 $A = f^{-1}(B)$，故 $A \le_W B$！
- **若 $\mathrm{I}$ 有必胜策略 $\sigma$**：对任意 $y \in \omega^\omega$，强制玩家 $\mathrm{II}$ **从不跳过**、逐位照抄 $y$ 来应对 $\sigma$，记 $\mathrm{I}$ 按 $\sigma$ 拼出的序列为 $g(y) \in \omega^\omega$。显见 $g \colon \omega^\omega \to \omega^\omega$ 连续（甚至是 1-Lipschitz 压缩映射！）。因为 $\mathrm{II}$ 确实输出了无穷多个自然数 $y$，而 $\mathrm{I}$ 获胜，故 $\mathrm{II}$ 的获胜等价式必不成立，即 $g(y) \in A \iff y \notin B$，等价于 $y \in B \iff g(y) \in \omega^\omega \setminus A$，即 $B = g^{-1}(\omega^\omega \setminus A)$，故 $B \le_W \omega^\omega \setminus A$！$\square$

结合 **Martin–Monk 定理**（在 $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$ 下，$\le_W$ 是**良基的**，不存在严格递降无穷链 $A_0 \gt_W A_1 \gt_W \cdots$），Wadge 引理告诉我们：把每个集合 $A$ 与其补集 $\omega^\omega \setminus A$ 视为同一层级后，$\mathcal{P}(\omega^\omega)$ 的全体子集被 $\le_W$ 严丝合缝地排成一条**良序阶梯**，其总长度不多不少，恰好就是 $\Theta$！

为了精细刻画 $\Theta$ 内部的大基数层次，集合论还引入了 **Solovay 序列（Solovay sequence）** $\langle \theta_\alpha : \alpha \le \Omega\rangle$：
- $\theta_0 := \sup\{\beta \in \mathrm{Ord} : \exists\ \mathrm{OD}\text{ 满射 } \mathbb{R} \twoheadrightarrow \beta\}$（即只允许使用[第 2 章](./02-constructible-universe-l-and-hod.md)中**序数可定义**的满射所达到的高度）；
- 对已有 $\theta_\alpha \lt \Theta$，取一个 Wadge 秩恰为 $\theta_\alpha$ 的集合 $A \subseteq \mathbb{R}$，定义 $\theta_{\alpha+1} := \sup\{\beta \in \mathrm{Ord} : \exists\ \mathrm{OD}(A)\text{ 满射 } \mathbb{R} \twoheadrightarrow \beta\}$（允许以 $A$ 为参数）；
- 对极限序数 $\lambda$，令 $\theta_\lambda := \sup_{\alpha \lt \lambda} \theta_\alpha$。

在最基础的决定性模型 $L(\mathbb{R})$ 中，Solovay 序列一步到顶：$\Theta = \theta_0$；而在更强的 $\mathrm{AD}_{\mathbb{R}}$ 宇宙中，Solovay 序列会向远方无限延展，$\Theta$ 甚至本身成为极限步 $\theta_\lambda$！这条序列正是[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)中 Woodin 分析 $\mathrm{HOD}$ 精细结构的标尺。

---

## 5. $L(\mathbb{R})$ 与“大基数 $\longleftrightarrow$ 决定性”的世纪等一致性

前面所有精彩结果都挂在一条悬而未决的大问号上：**$\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$ 本身到底是不是一致的？它跟 $\mathrm{ZFC}$ 宇宙有什么关系？**

### 5.1 内模型 $L(\mathbb{R})$

回顾[第 2 章](./02-constructible-universe-l-and-hod.md)中 Gödel 可构造宇宙 $L$ 的构造：从空集出发，沿全体序数迭代一阶可定义幂集运算 $\mathrm{Def}$。如果我们把**全部实数 $\mathbb{R}$** 一股脑放进地基，再沿全体序数做完全相同的 $\mathrm{Def}$ 迭代，就得到典范内模型 **$L(\mathbb{R})$**：

$$L_0(\mathbb{R}) := \operatorname{tc}(\{\mathbb{R}\}), \qquad L_{\alpha+1}(\mathbb{R}) := \mathrm{Def}\bigl(L_\alpha(\mathbb{R})\bigr), \qquad L_\lambda(\mathbb{R}) := \bigcup_{\beta \lt \lambda} L_\beta(\mathbb{R}),$$

$$L(\mathbb{R}) := \bigcup_{\alpha \in \mathrm{Ord}} L_\alpha(\mathbb{R}).$$

$L(\mathbb{R})$ 是包含全体序数与全体实数的**最小内模型**。它有两个至关重要的元数学性质：
1. **$L(\mathbb{R})$ 总是 $\mathrm{ZF}$ 的模型，且只要外宇宙 $V \models \mathrm{ZFC}$（或仅 $V \models \mathrm{ZF} + \mathrm{DC}$），就有 $L(\mathbb{R}) \models \mathrm{ZF} + \mathrm{DC}$！**（原因：$L(\mathbb{R})$ 中的每个元素都可由有限个序数与单个实数参数在某 $L_\alpha(\mathbb{R})$ 中一阶定义，因此对任意树状关系做 $\omega$ 步依赖选择时，只需在外宇宙 $V$ 中选出一列序数与实数参数，再把可数个实数编码进单个实数即可把整条选择链收进 $L(\mathbb{R})$！）
2. **然而 $L(\mathbb{R})$ 未必满足 $\mathrm{AC}$**：尽管 $V \models \mathrm{ZFC}$ 中存在实数的良序，但这条良序未必属于 $L(\mathbb{R})$！恰恰相反，只要 $V$ 中大基数足够高，$L(\mathbb{R})$ 就会把 $V$ 中所有依赖 $\mathrm{AC}$ 的病态良序统统关在门外，自己变成一个纯净的 $\mathrm{AD}$ 天堂！

### 5.2 世纪等一致性定理：大基数 $\longleftrightarrow$ 决定性

在集合论史上，20 世纪 80 年代末由 Donald A. Martin、John R. Steel 与 W. Hugh Woodin 完成的**大基数—决定性等价大厦**堪称皇冠上的明珠。回顾[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的 **Woodin 基数**以及描述集合论的**射影层级（projective hierarchy）**（从 Borel 集出发，交替取连续投影 $\boldsymbol{\Sigma}^1_n$ 与补集 $\boldsymbol{\Pi}^1_n$ 生成的集合类；**射影决定性 $\mathrm{PD}$** 断言所有射影集都决定）：

**定理 5.1（Martin–Steel 1989 & Woodin 世纪等一致性定理）**：

**1. 射影决定性（$\mathrm{PD}$）与 Woodin 基数**：在 $\mathrm{ZFC}$ 中，若存在 $n$ 个 Woodin 基数且其上方有一个可测基数，则全体 $\boldsymbol{\Pi}^1_{n+1}$ 集皆决定；特别地，若存在无穷多个 Woodin 基数，则 **$\mathrm{PD}$ 在 $V$ 中成立**（Martin–Steel, 1989）。其精确等一致性（Woodin）为：

$$\mathrm{Con}(\mathrm{ZF} + \mathrm{PD}) \iff \mathrm{Con}\bigl(\mathrm{ZFC} + \text{对每个 } n \in \omega\text{ 存在 } n\text{ 个 Woodin 基数}\bigr).$$

**2. 完整决定性 $\mathrm{AD}$ 与 $L(\mathbb{R})$**：在 $\mathrm{ZFC}$ 中，若存在无穷多个 Woodin 基数且其上方有一个可测基数，则内模型 $L(\mathbb{R})$ 满足完整决定性：

$$L(\mathbb{R}) \models \mathrm{ZF} + \mathrm{DC} + \mathrm{AD}!$$

借助平稳塔与导出模型定理，Woodin 进一步确立了精确等一致性：

$$\mathrm{Con}(\mathrm{ZF} + \mathrm{AD}) \iff \mathrm{Con}(\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}) \iff \mathrm{Con}\bigl(\mathrm{ZFC} + \text{存在无穷多个 Woodin 基数}\bigr)!$$

**3. 更高处的 $\mathrm{AD}_{\mathbb{R}}$**：实数决定性 $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}_{\mathbb{R}}$ 位于大基数天梯的更高处，其一致性强度对应于**Woodin 基数的 Woodin 极限（Woodin limit of Woodin cardinals）**；而更强的 $\mathrm{AD}_{\mathbb{R}} + \text{“}\Theta\text{ 为正则基数”}$ 则继续攀向更高的 Woodin 基数构型。

请停下来体会这一幕的宏伟与奇妙：
- **从 $\mathrm{ZFC}$ 到 $\mathrm{AD}$**：表面上看，$\mathrm{ZFC}$ 的高阶大基数公理（Woodin 基数）极度依赖选择公理；可一旦它们在顶层宇宙 $V$ 中存在，它们就隔空“压制”了底层的实数世界 $L(\mathbb{R})$，迫使 $L(\mathbb{R})$ 自动满足 $\mathrm{AD}$ 与全部三大正则性！
- **从 $\mathrm{AD}$ 回到 $\mathrm{ZFC}$**：反过来，在一个满足 $\mathrm{ZF} + \mathrm{AD}$ 的无选择宇宙中，通过分析 $\mathrm{HOD}$ 与内模型核心，又能重新提炼出满足 $\mathrm{ZFC}$ 且拥有无穷多个 Woodin 基数的内模型！

大基数与决定性绝非两条对立的公理，而是同一座无穷山峰的**正面与背面**！

### 5.3 三大实数宇宙全景对照

把[第 1 章](./01-zfc-ordinals-cardinals-choice.md)、[第 3 章](./03-forcing-independence-conservativity.md)与本章的核心结论收进一张全景对照表：

| 性质 / 命题 | $\mathrm{ZFC} + \mathrm{CH}$ | $\mathrm{ZFC} + \neg\mathrm{CH}$ | $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$ |
| :--- | :--- | :--- | :--- |
| $\mathbb{R}$ 是否可良序 | 是（$\lvert\mathbb{R}\rvert = \aleph_1$） | 是（$\lvert\mathbb{R}\rvert \ge \aleph_2$） | 否（与一切 $\aleph_\alpha,\ \alpha \ge 1$ 不可比） |
| 连续统假设分裂（$\mathrm{CH}_1 / \mathrm{CH}_2 / \mathrm{CH}_3$） | 三者皆真 | 三者皆假 | $\mathrm{CH}_1$ 假，$\mathrm{CH}_2$ 与 $\mathrm{CH}_3$ 皆真 |
| 全体 $A \subseteq \mathbb{R}$ 具完美集性质（PSP） | 否（存在 Bernstein 集） | 否（存在 Bernstein 集） | 是（Davis 博弈定理） |
| 全体 $A \subseteq \mathbb{R}$ 皆 Lebesgue 可测 | 否（存在 Vitali 集） | 否（存在 Vitali 集） | 是（Mycielski–Świerczkowski 定理） |
| 全体 $A \subseteq \mathbb{R}$ 具 Baire 性质 | 否（存在非主超滤） | 否（存在非主超滤） | 是（Banach–Mazur 博弈） |
| $\omega$ 上存在非主超滤 | 是（超滤引理） | 是（超滤引理） | 否（Baire 0–1 律 + 取反对合） |
| $\omega_1$ 是可测基数 | 否（可测必强不可达） | 否（可测必强不可达） | 是（Solovay 定理：$\mathcal{C}_{\omega_1}$ 即超滤） |
| $\mathbb{R}$ 有 $\mathbb{Q}$-Hamel 基 / 非线性 Cauchy 解 | 是 | 是 | 否（Pettis / Steinhaus 自动连续） |

---

## 6. 小结

- **博弈与决定性**：通过连分数同胚 $\omega^\omega \cong \mathbb{R} \setminus \mathbb{Q}$，实数子集的性质等价于 Baire 空间上的 Gale–Stewart 无限博弈 $G(A)$。开/闭博弈在纯 $\mathrm{ZF}$ 中经超限秩即得决定（Gale–Stewart）；全体 Borel 集在 $\mathrm{ZFC}$ 中决定（Martin），但已真正动用完整替换公理。
- **$\mathrm{AD}$ 排斥 $\mathrm{AC}$ 却亲和 $\mathrm{DC}$**：借助实数良序枚举全部 $\mathfrak{c}$ 个策略并做超限对角线即可造出非决定集，故 $\mathrm{AD} \implies \mathbb{R}\text{ 不可良序} \implies \neg\mathrm{AC}$；但 $\mathrm{AD}$ 自动推出 $\mathrm{AC}_\omega(\mathbb{R})$，且与 $\mathrm{DC}$ 在 $L(\mathbb{R})$ 中和谐共存。
- **三大正则性与自动连续**：在 $\mathrm{AD}$ 下，实数的**每一个**子集皆具完美集性质（Davis 展开博弈）、Baire 性质（Banach–Mazur 博弈）与 Lebesgue 可测性（覆盖博弈）。由此推出 $\omega$ 上无非主超滤、Cauchy 可加函数自动线性、$\mathbb{R}$ 无 $\mathbb{Q}$-Hamel 基。
- **大基数涌现与满射标尺**：Martin 锥定理沿 $\omega_1^{\mathrm{ck}}$ 推前直接给出 $\omega_1$ 上的 $\omega_1$-完备非主超滤（事实上恰为闭无界滤子 $\mathcal{C}_{\omega_1}$），故 $\omega_1$ 在 $\mathrm{AD}$ 下成为可测基数；与此同时，$\lvert\mathbb{R}\rvert$ 与一切不可数 $\aleph_\alpha$ 单射不可比，改由满射上确界 $\Theta$ 与 Wadge 良序层级刻画复杂度。
- **世纪等一致性**：Martin–Steel 与 Woodin 定理揭示了 $\mathrm{Con}(\mathrm{ZF}+\mathrm{AD}) \iff \mathrm{Con}(\mathrm{ZFC}+\text{无穷多 Woodin 基数})$，在 $L(\mathbb{R})$ 中将大基数与决定性统一为一体——而在[下一章](./06-inner-model-program-stationary-tower-pmax-hod.md)中，我们将看到正是从这座刚性的 $L(\mathbb{R}) \models \mathrm{AD}$ 出发，现代集合论向内走入 $\mathrm{HOD}^{L(\mathbb{R})} \models \mathrm{GCH}$，向外经 $\mathbb{P}_{\max}$ 力迫走向 $2^{\aleph_0} = \aleph_2$！

---

## 7. 自检问题

**1.** 为什么“若 $\mathrm{I}$ 没有必胜策略，则 $\mathrm{II}$ 只要每步停留在对 $\mathrm{I}$ 非必胜的位置即可获胜”这一直觉论证在纯 $\mathrm{ZF}$ 中存在隐藏的选择公理漏洞？请给出闭博弈 $G(A)$（$A \subseteq \omega^\omega$ 闭）在**纯 $\mathrm{ZF}$** 中的完整决定性证明。

<details markdown="1">
<summary>点击显示答案</summary>

**隐藏的 $\mathrm{AC}_\omega$ 漏洞**：在直觉论证中，要说明“若偶数长局面 $s$ 对 $\mathrm{I}$ 非必胜，则对任意 $a \in \omega$ 必存在 $b \in \omega$ 使 $s^\frown\langle a, b\rangle$ 仍对 $\mathrm{I}$ 非必胜”，反证法会得到：存在某个 $a_0$，使得对**每一个** $b \in \omega$，都**存在** $\mathrm{I}$ 从 $s^\frown\langle a_0, b\rangle$ 出发的必胜策略 $\sigma_b$。要把这可数族策略 $\{\sigma_b\}_{b \in \omega}$ 粘合成 $\mathrm{I}$ 从 $s$ 出发的单个必胜策略，需要从每个 $b$ 对应的非空策略集合中同步挑选一个 $\sigma_b$——这就偷偷用到了 $\mathrm{AC}_\omega(\mathbb{R})$！

**纯 $\mathrm{ZF}$ 的完整证明（超限序数秩法）**：记开集 $U = \omega^\omega \setminus A$（$\mathrm{II}$ 的获胜集）。超限递归定义 $W_\alpha \subseteq \omega^{\lt\omega}$：
- $W_0 = \{s \in \omega^{\lt\omega} : N_s \subseteq U\}$；
- 对偶数长 $s$，$s \in W_{\alpha+1} \iff \forall a \in \omega,\ s^\frown\langle a\rangle \in W_\alpha$；
- 对奇数长 $s$，$s \in W_{\alpha+1} \iff \exists b \in \omega,\ s^\frown\langle b\rangle \in W_\alpha$；
- 极限步 $W_\lambda = \bigcup_{\beta \lt \lambda} W_\beta$。

因为 $\omega^{\lt\omega}$ 是集合，递增列 $\{W_\alpha\}$ 必在某序数 $\theta$ 处稳定，记 $W := W_\theta = W_{\theta+1}$。

- **情形 1（$\varnothing \in W$）**：对 $s \in W$ 记 $\rho(s) = \min\{\alpha : s \in W_\alpha\}$。定义 $\mathrm{II}$ 的策略 $\tau$：每当奇数长局面 $s \in W$ 且 $\rho(s) = \alpha + 1$，取**最小的** $b \in \omega$ 使 $s^\frown\langle b\rangle \in W_\alpha$（若 $\rho(s)=0$ 则走 $0$）。随后 $\mathrm{I}$ 无论报出什么 $a \in \omega$，只要当前秩大于 $0$，秩 $\rho$ 必严格下降。由序数良基性，有限步内局面必进入 $W_0$，即某前缀 $x \upharpoonright n$ 满足 $N_{x \upharpoonright n} \subseteq U$，故 $x \in U = \omega^\omega \setminus A$，$\mathrm{II}$ 必胜。
- **情形 2（$\varnothing \notin W$）**：定义 $\mathrm{I}$ 的策略 $\sigma$：每当偶数长局面 $s \notin W = W_{\theta+1}$，取**最小的** $a \in \omega$ 使 $s^\frown\langle a\rangle \notin W$。随后 $\mathrm{II}$ 无论报出什么 $b \in \omega$，必有 $s^\frown\langle a, b\rangle \notin W$（否则 $s^\frown\langle a\rangle \in W_{\theta+1} = W$，矛盾）。于是整条对弈 $x$ 的每个前缀 $x \upharpoonright n \notin W_0$，即 $N_{x \upharpoonright n} \not\subseteq U$。因为 $U$ 是开集，必有 $x \notin U$，即 $x \in A$，$\mathrm{I}$ 必胜。

全过程只用到自然数上的最小元原理，零选择公理！$\square$

</details>

**2.** 完整证明：在 $\mathrm{ZF}$ 中，$\mathrm{AD} \implies \mathbb{R}$ 不可良序（从而 $\neg\mathrm{AC}$）。并说明为何这一反证法无法排除 $\mathrm{AC}_\omega(\mathbb{R})$（事实上 $\mathrm{AD}$ 还主动蕴含 $\mathrm{AC}_\omega(\mathbb{R})$）。

<details markdown="1">
<summary>点击显示答案</summary>

**证明 $\mathrm{AD} \implies \mathbb{R}$ 不可良序**：
反设 $\mathbb{R}$（从而同胚的 $\omega^\omega$）可以良序，令初始序数 $\mathfrak{c} = \lvert\omega^\omega\rvert$。因为有限序列集 $\omega^{\lt\omega}$ 可数，故双方全体策略之集 $\Sigma_{\mathrm{I}} = \omega^{\omega^{\lt\omega}_{\mathrm{even}}}$ 与 $\Sigma_{\mathrm{II}} = \omega^{\omega^{\lt\omega}_{\mathrm{odd}}}$ 都与 $\omega^\omega$ 等势，均可排成长度为 $\mathfrak{c}$ 的良序序列：

$$\Sigma_{\mathrm{I}} = \{\sigma_\alpha : \alpha \lt \mathfrak{c}\}, \qquad \Sigma_{\mathrm{II}} = \{\tau_\alpha : \alpha \lt \mathfrak{c}\}.$$

对每个固定策略 $\sigma_\alpha$，映射 $b \mapsto \sigma_\alpha * b$ 是单射（$b$ 位于奇数坐标），故 $\lvert\{\sigma_\alpha * b : b \in \omega^\omega\}\rvert = \mathfrak{c}$；同理 $\lvert\{a * \tau_\alpha : a \in \omega^\omega\}\rvert = \mathfrak{c}$。

按 $\alpha \lt \mathfrak{c}$ 超限递归构造两列实数 $x_\alpha, y_\alpha \in \omega^\omega$：
- 第 $\alpha$ 步时，$\lvert\{y_\beta : \beta \lt \alpha\}\rvert \le \lvert\alpha\rvert \lt \mathfrak{c}$，故可取 $\omega^\omega$ 良序下最小的 $x_\alpha \in \{\sigma_\alpha * b : b \in \omega^\omega\} \setminus \{y_\beta : \beta \lt \alpha\}$；
- 紧接着 $\lvert\{x_\beta : \beta \le \alpha\}\rvert \le \lvert\alpha\rvert + 1 \lt \mathfrak{c}$，取最小的 $y_\alpha \in \{a * \tau_\alpha : a \in \omega^\omega\} \setminus \{x_\beta : \beta \le \alpha\}$。

置 $A := \{y_\alpha : \alpha \lt \mathfrak{c}\}$。按构造 $\{x_\alpha\}_{\alpha\lt\mathfrak{c}} \cap A = \varnothing$：
- 任一 $\sigma_\alpha$ 都在 $x_\alpha \notin A$ 处落败，非 $\mathrm{I}$ 之必胜策略；
- 任一 $\tau_\alpha$ 都在 $y_\alpha \in A$ 处落败，非 $\mathrm{II}$ 之必胜策略。

故 $G(A)$ 非决定，与 $\mathrm{AD}$ 矛盾！既然 $\mathrm{AC}$ 蕴含 $\mathbb{R}$ 可良序，立即得 $\neg\mathrm{AC}$。

**为何不排斥反而蕴含 $\mathrm{AC}_\omega(\mathbb{R})$**：上述构造必须一次性把**全部不可数个**策略（共 $\mathfrak{c}$ 个）排成良序才能逐一消灭；仅有可数选择 $\mathrm{AC}_\omega(\mathbb{R})$ 根本无法良序化 $\mathbb{R}$。反过来，给定一列非空实数子集 $\{E_n\}_{n \in \omega}$，令玩家 $\mathrm{I}$ 第 0 步报出 $n \in \omega$，玩家 $\mathrm{II}$ 在奇数步拼出实数 $y \in \omega^\omega$，$\mathrm{II}$ 胜当且仅当 $y \in E_n$。因为每个 $E_n$ 非空，$\mathrm{I}$ 无法必胜；由 $\mathrm{AD}$，$\mathrm{II}$ 有必胜策略 $\tau$，令 $f(n)$ 为 $\tau$ 应对 $(n, 0, 0, \dots)$ 的输出即得 $f(n) \in E_n$，从而 $\mathrm{AD} \implies \mathrm{AC}_\omega(\mathbb{R})$！$\square$

</details>

**3.** 证明自然数集 $\omega$ 上的任意非主超滤 $\mathcal{U} \subseteq 2^\omega$ 都不具有 Baire 性质，并说明这如何与第 3.2 节的 Banach–Mazur 博弈结合得出“$\mathrm{AD}$ 下 $\omega$ 上无非主超滤”。

<details markdown="1">
<summary>点击显示答案</summary>

把 $\mathcal{U}$ 经特征函数视作 Cantor 空间 $2^\omega$ 的子集。它满足两条核心性质：
1. **有限改动不变性**：若 $x, y \in 2^\omega$ 仅在有限多个坐标上不同，由于 $\mathcal{U}$ 非主且包含一切余有限集，必有 $x \in \mathcal{U} \iff y \in \mathcal{U}$。
2. **逐位取反互补性**：同胚 $\Phi \colon 2^\omega \to 2^\omega$，定义为 $\Phi(x)(n) = 1 - x(n)$，由超滤极大性满足 $\Phi(\mathcal{U}) = 2^\omega \setminus \mathcal{U}$。

反设 $\mathcal{U}$ 具有 Baire 性质，即存在开集 $U \subseteq 2^\omega$ 使 $\mathcal{U} \triangle U$ 是贫集。
- **若 $U = \varnothing$**，则 $\mathcal{U}$ 是贫集。于是 $2^\omega \setminus \mathcal{U} = \Phi(\mathcal{U})$ 作为贫集的同胚像也是贫集，导致 $2^\omega = \mathcal{U} \cup (2^\omega \setminus \mathcal{U})$ 为贫集，违背 Baire 纲定理。
- **若 $U \ne \varnothing$**，则 $U$ 包含某个基本柱集 $N_s$（$s \in 2^k$），故 $N_s \setminus \mathcal{U}$ 是贫集。对任意 $t \in 2^k$，只在前 $k$ 位上把前缀 $s$ 翻成 $t$ 的映射 $\psi_{s,t} \colon 2^\omega \to 2^\omega$ 是同胚，且由性质 1 满足 $\psi_{s,t}(\mathcal{U}) = \mathcal{U}$。因此 $N_t \setminus \mathcal{U} = \psi_{s,t}(N_s \setminus \mathcal{U})$ 对全部 $2^k$ 个 $t \in 2^k$ 都是贫集。取有限并得 $2^\omega \setminus \mathcal{U} = \bigcup_{t \in 2^k}(N_t \setminus \mathcal{U})$ 是贫集；再作用同胚 $\Phi$，得 $\mathcal{U} = \Phi(2^\omega \setminus \mathcal{U})$ 也是贫集，再次推出 $2^\omega$ 为贫集，矛盾！

结合 3.2 节：由 $\mathrm{AD}$ 应用于 Banach–Mazur 博弈 $G^{**}(A \setminus U)$，可知 $2^\omega$ 的**每一个**子集都具有 Baire 性质。因此 $\mathrm{AD}$ 宇宙中绝不存在 $\omega$ 上的非主超滤。$\square$

</details>

**4.** 写出 Wadge 博弈 $G_W(A, B)$ 的规则，并由 $\mathrm{AD}$ 严格证明 **Wadge 引理**：对任意 $A, B \subseteq \omega^\omega$，必有 $A \le_W B$ 或 $B \le_W \omega^\omega \setminus A$。

<details markdown="1">
<summary>点击显示答案</summary>

**规则**：在博弈 $G_W(A, B)$ 中，玩家 $\mathrm{I}$ 每回合报出一个自然数，依次拼出实数 $x \in \omega^\omega$；玩家 $\mathrm{II}$ 每回合既可报出一个自然数，也可选择“跳过（pass）”（编码方式：$\mathrm{II}$ 报 $0$ 代表跳过，报 $n + 1$ 代表输出自然数 $n$，从而仍是 $\omega^\omega$ 上的标准博弈）。获胜条件：玩家 $\mathrm{II}$ 获胜当且仅当 $\mathrm{II}$ 共输出了无穷多个自然数（拼成序列 $y \in \omega^\omega$）且满足

$$x \in A \iff y \in B.$$

**由 $\mathrm{AD}$ 推导 Wadge 引理**：因为 $G_W(A, B)$ 必决定，分两种情形：

- **情形 1：$\mathrm{II}$ 有必胜策略 $\tau$。**对每个 $x \in \omega^\omega$，让 $\mathrm{I}$ 依次报出 $x(0), x(1), \dots$，令 $f(x) \in \omega^\omega$ 为 $\mathrm{II}$ 按 $\tau$ 输出的全部有效自然数拼成的无穷序列（因 $\tau$ 必胜，输出必为无穷长）。对任意 $k \in \omega$，$f(x)(k)$ 必在 $\mathrm{I}$ 走完某个有限步 $N$ 时已经吐出，故只要 $x' \upharpoonright N = x \upharpoonright N$ 便有 $f(x') \upharpoonright (k+1) = f(x) \upharpoonright (k+1)$，这证明 $f \colon \omega^\omega \to \omega^\omega$ 连续！由获胜条件，$x \in A \iff f(x) \in B$，即 $A = f^{-1}(B)$，故 $A \le_W B$。
- **情形 2：$\mathrm{I}$ 有必胜策略 $\sigma$。**对每个 $y \in \omega^\omega$，令 $\mathrm{II}$ 按“从不跳过”的方式在每步依次报出 $y(0) + 1, y(1) + 1, \dots$（即输出完整序列 $y$），记 $g(y) \in \omega^\omega$ 为 $\mathrm{I}$ 按 $\sigma$ 回应拼出的序列。显然 $g(y)(k)$ 仅依赖于 $y(0), \dots, y(k-1)$，故 $g \colon \omega^\omega \to \omega^\omega$ 连续。因为 $\mathrm{II}$ 已合法输出无穷序列 $y$，而 $\mathrm{I}$ 获胜，故 $\mathrm{II}$ 的获胜等价式必为假，即 $\neg(g(y) \in A \iff y \in B)$，等价于 $y \in B \iff g(y) \in \omega^\omega \setminus A$，即 $B = g^{-1}(\omega^\omega \setminus A)$，故 $B \le_W \omega^\omega \setminus A$。$\square$

</details>

**5.** 证明在 $\mathrm{ZF} + \mathrm{AD}$ 下：（a）对一切序数 $\alpha \ge 1$，$\lvert\mathbb{R}\rvert$ 与 $\aleph_\alpha$ 在单射意义下严格不可比；（b）尽管不存在单射 $\omega_1 \hookrightarrow \mathbb{R}$，却仍存在显式满射 $\mathbb{R} \twoheadrightarrow \omega_1$。

<details markdown="1">
<summary>点击显示答案</summary>

**（a）严格不可比性的证明**：设 $\alpha \ge 1$ 为任意非零序数。
1. **不存在单射 $f \colon \mathbb{R} \hookrightarrow \aleph_\alpha$**：若存在这样的单射，则定义 $x \prec y \iff f(x) \lt f(y)$ 便把 $\mathbb{R}$ 良序化，直接与定理 2.3（$\mathrm{AD} \implies \mathbb{R}$ 不可良序）矛盾。
2. **不存在单射 $g \colon \aleph_\alpha \hookrightarrow \mathbb{R}$**：因 $\alpha \ge 1$ 故 $\omega_1 \subseteq \aleph_\alpha$，把 $g$ 限制在 $\omega_1$ 上得到像集 $A := g(\omega_1) \subseteq \mathbb{R}$。一方面 $A$ 不可数，由 Davis 的完美集定理（定理 3.1），$A$ 包含一个非空完美子集 $P$，而每个非空完美集都包含 $2^\omega$ 的同胚副本，故存在单射 $h \colon \mathbb{R} \hookrightarrow P \subseteq A$；另一方面 $g^{-1} \colon A \to \omega_1$ 是双射。于是复合映射 $g^{-1} \circ h \colon \mathbb{R} \hookrightarrow \omega_1$ 是单射，再次把 $\mathbb{R}$ 良序化，矛盾！

因此对一切 $\alpha \ge 1$，$\lvert\mathbb{R}\rvert$ 与 $\aleph_\alpha$ 既不 $\le$ 也不 $\ge$，严格不可比。

**（b）构造满射 $\mathbb{R} \twoheadrightarrow \omega_1$**：由 $\omega^\omega \cong \mathbb{R} \setminus \mathbb{Q} \subseteq \mathbb{R}$，只需构造满射 $\pi \colon \omega^\omega \twoheadrightarrow \omega_1$（对 $\mathbb{Q}$ 上的点统一映到 $0$ 即可）。固定标准配对双射 $\langle \cdot, \cdot\rangle \colon \omega \times \omega \to \omega$，把每个 $x \in \omega^\omega$ 解释为 $\omega$ 上的二元关系

$$R_x := \{(m, n) \in \omega \times \omega : x(\langle m, n\rangle) = 1\}.$$

令 $\mathrm{WO} := \{x \in \omega^\omega : (\omega, R_x)\text{ 是良序集}\}$；对 $x \in \mathrm{WO}$，由序数唯一性定理（[第 1 章](./01-zfc-ordinals-cardinals-choice.md)），$(\omega, R_x)$ 同构于唯一的可数序数，记为 $\lVert x\rVert \lt \omega_1$。定义

$$\pi(x) := \begin{cases} \lVert x\rVert, & x \in \mathrm{WO}, \\ 0, & x \notin \mathrm{WO}. \end{cases}$$

对任意无限可数序数 $\alpha \lt \omega_1$，存在双射 $e \colon \omega \to \alpha$，拉回序关系定义 $x(\langle m, n\rangle) = 1 \iff e(m) \lt e(n)$，即得 $x \in \mathrm{WO}$ 且 $\pi(x) = \lVert x\rVert = \alpha$（有限序数可直接用 $\omega$ 上的良序或单独补入，例如把 $\alpha \in \omega$ 编为 $x(0) = 0, x(1) = \alpha$，或直接在 $\omega$ 上把前 $\alpha$ 个点截出同构于 $\alpha$ 的良序再令其余点不入域，即考虑 $(\operatorname{field}(R_x), R_x)$ 为良序！）。最严谨的写法即取 $\mathrm{WO} = \{x \in \omega^\omega : R_x \text{ 是其域上的严格良序}\}$：对任意 $\alpha \lt \omega_1$（含有限序数与 $0$），总能把 $\alpha$ 双射嵌入 $\omega$ 的子集并编码为某个 $x \in \mathrm{WO}$ 使 $\pi(x) = \alpha$。因此 $\pi \colon \omega^\omega \twoheadrightarrow \omega_1$ 是纯 $\mathrm{ZF}$ 中良定义的显式满射！$\square$

</details>

---

## 8. 参考

- Y. N. Moschovakis, *Descriptive Set Theory* (2nd ed., AMS, 2009)：第 6 章（博弈、决定性、完美集性质、Baire 性质、Lebesgue 可测性与 Wadge 博弈）及第 7 章（可测基数与 $L(\mathbb{R})$）。
- A. S. Kechris, *Classical Descriptive Set Theory* (Springer GTM 156, 1995)：第 II–III 章（Baire 空间、Cantor 空间、Gale–Stewart 定理、Borel 决定性、Banach–Mazur 博弈、Pettis 定理与 Wadge 层级）。
- A. Kanamori, *The Higher Infinite* (2nd ed., Springer, 2003)：第 6 章（§27–§32，决定性公理、Martin 锥定理、Solovay 定理证 $\omega_1$ 可测、大基数与 $L(\mathbb{R})$ 决定性）。
- T. Jech, *Set Theory* (3rd Millennium ed., Springer, 2003)：第 33 章（Determinacy：Gale–Stewart、Davis 博弈、$\omega_1$ 可测、Wadge 引理与 Woodin 基数等一致性）。
- P. Koellner & W. H. Woodin, *Large Cardinals from Determinacy*, in *Handbook of Set Theory* (Springer, 2010), pp. 1951–2119：深入阐述 Solovay 序列、$L(\mathbb{R})$ 与 $\mathrm{AD}_{\mathbb{R}}$ 的大基数等一致性。
