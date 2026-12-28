# 超滤、初等嵌入与大基数天梯

> **路线图位置**：数理逻辑与公理集合论 · 第二部分（大基数、决定性与现代内模型前沿）· 第 4 章
> **前置知识**：[第 1 章 公理集合论 ZFC、序数、基数与选择公理光谱](./01-zfc-ordinals-cardinals-choice.md)、[第 2 章 哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性](./02-constructible-universe-l-and-hod.md)、[第 3 章 力迫法：脱殊扩张、CH 独立性与二阶算术保守性](./03-forcing-independence-conservativity.md)、[抽象代数第 2 章 环、理想与素理想](../../abstract-algebra/docs/02-rings-ideals-primes.md)（极大理想与素理想）、[数论第 25s 章 模型论、温顺几何与丢番图应用](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)（一阶理论与超积初遇）。
> **学习目标**：掌握滤子、非主超滤与布尔环极大理想的等价性，并亲手用非主超滤 10 行证明**无限 Ramsey 定理**（直接呼应[第 3 章](./03-forcing-independence-conservativity.md)的二阶算术保守性）；精通**$\kappa$-完备超滤**、**正规超滤**、**超幂构造 $\mathrm{Ult}(V, U)$**、**Łoś 定理**、由 $\sigma$-完备性导出良基性及 Mostowski 塌缩得到初等嵌入 $j_U\colon V \to M$（临界点 $\operatorname{crit}(j_U) = \kappa$）的完整双向词典；掌握关于可测基数的两大明珠定理——**Scott 定理**（$V = L \implies$ 无可测基数）与**纯 $\mathrm{ZF}$ 下可测基数 $\mu$ 禁止单射 $\mu \hookrightarrow \mathcal{P}(\lambda)$**；建立从不可达、Mahlo、弱紧、可测、强、**Woodin**、**超紧（$\mathcal{P}_\kappa(\lambda)$ 正规细超滤）**到**可扩张基数**的大基数天梯精确定义；看懂选择公理如何借 **Kunen 不一致性定理**（$\omega$-Jónsson 函数）竖起 $j\colon V \to V$ 的铁壁，并一览铁壁之下（$I_3, I_1$）与跨越选择公理之外（**Reinhardt、原伯克利与伯克利基数**）的壮阔前沿光谱。

---

## 1. 一句话总结

**如何把集合论的“无限”推向 $\mathrm{ZFC}$ 自身永远无法企及的高度？现代集合论的终极望远镜不是机械累加幂集，而是把“非主超滤（绝大多数的投票机制）”升级为“$\kappa$-完备超滤”，再通过超幂与 Mostowski 塌缩转化为宇宙到内模型的非平凡初等嵌入 $j\colon V \to M$。沿着要求 $M$ 越来越贴近 $V$ 的阶梯一路攀登——可测、强、Woodin、超紧、可扩张——不仅击碎了 $V = L$、锁死了无选择模型中 $\mathrm{ZFC}$ 内模型的后继计算，更在 $j\colon V \to V$ 处迎头撞上选择公理筑起的 Kunen 天花板，由此开启了从 $I_1$ 到 Reinhardt 与伯克利基数的无选择大基数新大陆。**

---

## 2. 滤子、非主超滤与无限 Ramsey 定理

### 2.1 滤子、超滤与布尔环极大理想

直觉上，一个集合 $X$ 上的**滤子**是一套自洽的“大子集”判定标准，而**超滤**则是一套绝不弃权的“二值测度”——对 $X$ 的每一个子集，要么它本身够大（测度为 $1$），要么它的补集够大（测度为 $0$）。

**定义（滤子与超滤）**：设 $X$ 为非空集合。子集族 $\mathcal{F} \subseteq \mathcal{P}(X)$ 称为 $X$ 上的**（真）滤子（proper filter）**，若满足：
1. $\emptyset \notin \mathcal{F}$ 且 $X \in \mathcal{F}$；
2. 有限交封闭：$A, B \in \mathcal{F} \implies A \cap B \in \mathcal{F}$；
3. 向上封闭：$A \in \mathcal{F}$ 且 $A \subseteq B \subseteq X \implies B \in \mathcal{F}$。

真滤子 $U \subseteq \mathcal{P}(X)$ 称为**超滤（ultrafilter）**，如果它在包含关系下是极大的——等价地，对每一个子集 $A \subseteq X$，**$A$ 与 $X \setminus A$ 之中恰有一个属于 $U$**（从而立刻推出：若 $A \cup B \in U$，则 $A \in U$ 或 $B \in U$）。

- **主超滤（principal ultrafilter）**：固定某一点 $x_0 \in X$，令 $U_{x_0} := \{A \subseteq X : x_0 \in A\}$。它等价于在 $x_0$ 处放一粒 Dirac 测度——所有投票权都集中在独裁者 $x_0$ 一人手里。
- **非主超滤 / 自由超滤（nonprincipal / free ultrafilter）**：不含任何单点集的超滤（等价地，不含任何有限集，即包含全体余有限集构成的 **Fréchet 滤子**）。

**与抽象代数、模型论的直接接口**：回顾[抽象代数第 2 章](../../abstract-algebra/docs/02-rings-ideals-primes.md)，在幂集 $\mathcal{P}(X)$ 上以对称差 $A \triangle B$ 为加法、交集 $A \cap B$ 为乘法，构成一个以 $\emptyset$ 为零元、$X$ 为单位元的交换布尔环。对任意滤子 $\mathcal{F}$，其补集族 $I_{\mathcal{F}} := \{X \setminus A : A \in \mathcal{F}\}$ 正是该布尔环的真理想；而 **$U$ 是超滤 $\iff I_U$ 是极大理想 $\iff I_U$ 是素理想**！因此，“任何无限集上都存在非主超滤”（把 Fréchet 滤子扩张为超滤）正是[第 1 章](./01-zfc-ordinals-cardinals-choice.md)中的**布尔素理想定理（$\mathrm{BPI}$）**，也是[数论第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)中超积与 Ax–Kochen–Ershov 转移原理的底层引擎。

### 2.2 实战演练：用非主超滤 10 行证明无限 Ramsey 定理

为了亲身感受超滤化繁为简的魔力，我们先来看一个组合数学瑰宝——**无限 Ramsey 定理**（记作 $[\omega]^2 \to (\omega)^2_2$）：

**定理（无限 Ramsey 定理）**：对自然数无序对集 $[\omega]^2 := \{\{a, b\} \subseteq \omega : a \ne b\}$ 的任意 2-染色 $c\colon [\omega]^2 \to \{0, 1\}$，都存在一个无限的**单色子集（monochromatic subset）** $H \subseteq \omega$，使得 $c$ 在 $[H]^2$ 上取常值。

*完整证明（借助 $\omega$ 上的非主超滤 $U$）*：取 $\omega$ 上的一个非主超滤 $U$（它包含一切余有限集）。

**1. 每点向超滤“投票”决定自己的倾向色**：对每个 $a \in \omega$，把比 $a$ 大的自然数按与 $a$ 连边的颜色一分为二：

$$S_a^0 := \{b \in \omega : b \gt a \land c(\{a, b\}) = 0\}, \qquad S_a^1 := \{b \in \omega : b \gt a \land c(\{a, b\}) = 1\}.$$

由于 $S_a^0 \cup S_a^1 = \omega \setminus \{0, 1, \dots, a\}$ 是余有限集，故 $S_a^0 \cup S_a^1 \in U$。由超滤性质，$S_a^0$ 与 $S_a^1$ 中**恰有一个**属于 $U$！记该唯一颜色为 $d(a) \in \{0, 1\}$，于是对一切 $a \in \omega$ 皆有 $S_a^{d(a)} \in U$。

**2. 全体顶点再次向超滤投票**：将 $\omega$ 按倾向色分为 $A_0 := \{a \in \omega : d(a) = 0\}$ 与 $A_1 := \{a \in \omega : d(a) = 1\}$。因 $A_0 \cup A_1 = \omega \in U$，必有唯一颜色 $i^* \in \{0, 1\}$ 使得 $A_{i^*} \in U$。

**3. 沿有限交无限抽点**：递归构造严格递增序列 $a_0 \lt a_1 \lt a_2 \lt \dots$ 全部落在 $A_{i^*}$ 中：
- 先任取 $a_0 \in A_{i^*}$（非空，因 $A_{i^*} \in U$）；
- 已知 $a_0 \lt \dots \lt a_n$ 都在 $A_{i^*}$ 中，考察有限交

$$B_n := A_{i^*} \cap \bigcap_{k=0}^n S_{a_k}^{i^*}.$$

因为 $A_{i^*} \in U$ 且每个 $a_k \in A_{i^*}$ 意味着 $S_{a_k}^{i^*} = S_{a_k}^{d(a_k)} \in U$，由滤子的有限交封闭性得 $B_n \in U$！又因 $U$ 是非主超滤，$B_n$ 必是无限集，故可挑出满足 $a_{n+1} \gt a_n$ 的元素 $a_{n+1} \in B_n \subseteq A_{i^*}$。

**4. 验证单色**：令 $H := \{a_0, a_1, a_2, \dots\}$。对任意 $k \lt m$，构造保证了 $a_m \in B_{m-1} \subseteq S_{a_k}^{i^*}$，从而 $c(\{a_k, a_m\}) = i^*$！故 $H$ 是颜色为 $i^*$ 的无限单色集。$\square$

> **与[第 3 章](./03-forcing-independence-conservativity.md)保守性定理的精彩回响**：回头看刚才的证明——它动用了 $\omega$ 上的非主超滤 $U$，而我们将在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)看到，$\mathrm{ZF} + \mathrm{DC}$ 根本证明不了 $\omega$ 上存在非主超滤（在 $\mathrm{AD}$ 模型里一个也没有）！可是，无限 Ramsey 定理本身是一条标准的**二阶算术语句**（只对函数 $c\colon [\omega]^2 \to 2$ 与子集 $H \subseteq \omega$ 量化）。于是[第 3 章](./03-forcing-independence-conservativity.md)的保守性定理立刻打包票：**哪怕宇宙里根本没有非主超滤，无限 Ramsey 定理在 $\mathrm{ZF} + \mathrm{DC}$ 中也必然成立！**（事实上，不用超滤而逐轮用抽屉原理保留无限子集，只需 $\mathrm{DC}$ 就能直接构造 $H$。）

### 2.3 $\kappa$-完备性与正规性

$\omega$ 上的非主超滤只对**有限交**封闭，绝不可能对**可数交**封闭：因为每个余单点集 $\omega \setminus \{n\} \in U$，但它们的交 $\bigcap_{n \in \omega} (\omega \setminus \{n\}) = \emptyset \notin U$！如果我们要求一个非主超滤对无穷多个集合的交也封闭，宇宙会发生什么剧变？

**定义（$\kappa$-完备性与正规性）**：

**1. $\kappa$-完备性（$\kappa$-completeness）**：称 $X$ 上的超滤 $U$ 是**$\kappa$-完备的**，如果对任意 $\gamma \lt \kappa$ 以及 $U$ 中的任意族 $\{A_\xi : \xi \lt \gamma\} \subseteq U$，其交集仍属于 $U$：

$$\bigcap_{\xi \lt \gamma} A_\xi \in U.$$

等价表述：若 $X$ 被少于 $\kappa$ 个集合覆盖（$X = \bigcup_{\xi \lt \gamma} B_\xi$，$\gamma \lt \kappa$），则至少有一个 $B_\xi \in U$。特别地，**$\omega_1$-完备**也称**$\sigma$-完备**或**可数完备（countably complete）**。

**2. 最小性自举**：设 $\kappa$ 是**最小的**存在 $\sigma$-完备非主超滤的基数，则 $\kappa$ 上该超滤自动是**$\kappa$-完备的**！验证仅需 3 行：反设存在 $\gamma \lt \kappa$ 与 $\{A_\xi : \xi \lt \gamma\} \subseteq U$ 使 $A := \bigcap_{\xi \lt \gamma} A_\xi \notin U$。定义函数 $f\colon \kappa \setminus A \to \gamma$ 把每个 $\alpha \notin A$ 映到使 $\alpha \notin A_\xi$ 的最小 $\xi \lt \gamma$，再把 $U$ 推送到 $\gamma$ 上得 $f_*(U) := \{Y \subseteq \gamma : f^{-1}(Y) \in U\}$。容易核验 $f_*(U)$ 是 $\gamma$ 上的 $\sigma$-完备非主超滤，与 $\kappa$ 的最小性矛盾！

**3. 对角交与正规性（normality）**：对序数 $\kappa$ 上的一族子集 $\{A_\alpha : \alpha \lt \kappa\} \subseteq \mathcal{P}(\kappa)$，定义其**对角交（diagonal intersection）**为

$$\triangle_{\alpha \lt \kappa} A_\alpha := \bigl\{\beta \lt \kappa : \forall \alpha \lt \beta,\, \beta \in A_\alpha\bigr\}.$$

称 $\kappa$ 上的 $\kappa$-完备非主超滤 $U$ 是**正规的（normal）**，如果它对对角交封闭（$\forall \alpha \lt \kappa,\, A_\alpha \in U \implies \triangle_{\alpha \lt \kappa} A_\alpha \in U$）。类比[第 1 章](./01-zfc-ordinals-cardinals-choice.md)的 Fodor 压低引理，正规性完全等价于：**每一个在 $U$-几乎处处压低的函数 $f\colon \kappa \to \kappa$（即 $\{\alpha \lt \kappa : f(\alpha) \lt \alpha\} \in U$）都在某个 $A \in U$ 上取常值**！

---

## 3. 超幂嵌入、可测基数与两大惊人定理

### 3.1 可测基数、超幂 $\mathrm{Ult}(V, U)$、Łoś 定理与初等嵌入

**定义（可测基数，Ulam 1930）**：一个不可数基数 $\kappa \gt \omega$ 称为**可测基数（measurable cardinal）**，如果 $\kappa$ 上存在一个**$\kappa$-完备的非主超滤** $U$（等价地，$\kappa$ 上存在非平凡的 $\kappa$-可加二值测度 $\mu\colon \mathcal{P}(\kappa) \to \{0, 1\}$ 满足对所有单点集 $\mu(\{\alpha\}) = 0$ 且 $\mu(\kappa) = 1$）。

给定可测基数 $\kappa$ 与其上的 $\kappa$-完备非主超滤 $U$，我们把整个宇宙 $V$ 对 $U$ 做**超幂（ultrapower）** $\mathrm{Ult}(V, U)$：

**1. 构造商类**：考察全体函数 $f\colon \kappa \to V$，定义等价关系与伪属于关系：

$$f \sim_U g \iff \{\alpha \lt \kappa : f(\alpha) = g(\alpha)\} \in U, \qquad f \mathrel{E_U} g \iff \{\alpha \lt \kappa : f(\alpha) \in g(\alpha)\} \in U.$$

为避免等价类变成真类而无法放进集合，采用 **Scott 技巧（Scott's trick）**：令 $[f]_U$ 只收集等价类 $\{g : g \sim_U f\}$ 中**冯·诺依曼秩最小**的那些函数构成的非空集合。由此 $\mathrm{Ult}(V, U) := \{[f]_U : f\colon \kappa \to V\}$ 连同关系 $[f]_U \mathrel{E_U} [g]_U$ 成为定义良好的真类结构。

**2. Łoś 定理（超幂基本定理）**：对任意集合论公式 $\varphi(x_1, \dots, x_n)$ 与函数 $f_1, \dots, f_n \colon \kappa \to V$，

$$\mathrm{Ult}(V, U) \models \varphi\bigl([f_1]_U, \dots, [f_n]_U\bigr) \iff \bigl\{\alpha \lt \kappa : V \models \varphi(f_1(\alpha), \dots, f_n(\alpha))\bigr\} \in U.$$

*证明要点*：对公式复杂度归纳。原子公式 $=$、$\in$ 直接是定义；$\land$ 用滤子交封闭；$\neg$ 用超滤的“恰有一半属于 $U$”；存在量词 $\exists x\,\psi(x, \vec{y})$ 的“$\Leftarrow$”方向最关键——若 $A = \{\alpha \lt \kappa : \exists x\,\psi(x, f_1(\alpha), \dots, f_n(\alpha))\} \in U$，在 $\mathrm{ZFC}$ 中用选择公理（配合 Scott 技巧取最小秩见证集）为每个 $\alpha \in A$ 选出一个 $g(\alpha)$ 使 $V \models \psi(g(\alpha), f_1(\alpha), \dots, f_n(\alpha))$，对 $\alpha \notin A$ 令 $g(\alpha) = \emptyset$，则由归纳假设即得 $\mathrm{Ult}(V, U) \models \psi([g]_U, [f_1]_U, \dots, [f_n]_U)$！$\square$

**3. $\sigma$-完备性 $\implies$ 超幂良基（完整证明）**：一般的非主超滤（如 $\omega$ 上的超滤）造出的超幂是**非良基**的（含有无穷下降链）。而一旦 $U$ 是 $\sigma$-完备的，一切立刻翻转！

反设存在无穷下降链 $\dots \mathrel{E_U} [f_2]_U \mathrel{E_U} [f_1]_U \mathrel{E_U} [f_0]_U$。则对每个 $n \in \omega$，集合

$$A_n := \bigl\{\alpha \lt \kappa : f_{n+1}(\alpha) \in f_n(\alpha)\bigr\}$$

都属于 $U$。由 $U$ 的**$\sigma$-完备性**（可数交封闭），交集 $A := \bigcap_{n \in \omega} A_n$ 也属于 $U$，从而 $A \ne \emptyset$！任取一点 $\alpha_0 \in A$，便在原宇宙 $V$ 中得到一条无穷下降 $\in$-链

$$\dots \in f_2(\alpha_0) \in f_1(\alpha_0) \in f_0(\alpha_0),$$

与基础公理矛盾！故 $(\mathrm{Ult}(V, U), E_U)$ 是**良基的**！$\square$

**4. Mostowski 塌缩与超幂初等嵌入**：由 Łoś 定理知 $(\mathrm{Ult}(V, U), E_U)$ 满足外延公理；又按秩易验它是集合状的（set-like），故由[第 2 章](./02-constructible-universe-l-and-hod.md)的 **Mostowski 塌缩引理**，存在唯一的传递类 $M \subseteq V$ 与同构 $\pi\colon (\mathrm{Ult}(V, U), E_U) \xrightarrow{\sim} (M, \in)$。

对每个集合 $x \in V$，记 $c_x\colon \kappa \to V$ 为常值函数 $c_x(\alpha) \equiv x$，并定义

$$j_U\colon V \longrightarrow M, \qquad j_U(x) := \pi\bigl([c_x]_U\bigr).$$

由 Łoś 定理，$V \models \varphi(x_1, \dots, x_n) \iff \mathrm{Ult}(V, U) \models \varphi([c_{x_1}]_U, \dots, [c_{x_n}]_U) \iff M \models \varphi(j_U(x_1), \dots, j_U(x_n))$，故 **$j_U\colon V \to M$ 是一个初等嵌入（elementary embedding）**！

**5. 计算临界点 $\operatorname{crit}(j_U) = \kappa$**：对任意非平凡初等嵌入 $j\colon V \to M$（$M$ 传递），必存在被 $j$ 移动的序数（否则按冯·诺依曼秩归纳可证 $j = \mathrm{id}$）；把被 $j$ 移动的**最小序数**称为 $j$ 的**临界点（critical point）**，记作 $\operatorname{crit}(j)$（必满足 $j(\operatorname{crit}(j)) \gt \operatorname{crit}(j)$）。

我们来核验 $\operatorname{crit}(j_U) = \kappa$：
- **对所有 $\alpha \lt \kappa$，有 $j_U(\alpha) = \alpha$**：对 $\alpha \lt \kappa$ 做归纳。若 $[f]_U \mathrel{E_U} [c_\alpha]_U$，则 $\{\xi \lt \kappa : f(\xi) \lt \alpha\} = \bigcup_{\beta \lt \alpha} \{\xi \lt \kappa : f(\xi) = \beta\} \in U$。因为 $\alpha \lt \kappa$ 且 $U$ 是**$\kappa$-完备的**，必存在某个单个 $\beta \lt \alpha$ 使 $\{\xi \lt \kappa : f(\xi) = \beta\} \in U$，即 $[f]_U = [c_\beta]_U$！从而 $\pi([f]_U) = j_U(\beta) = \beta$。由此 $j_U(\alpha) = \{\beta : \beta \lt \alpha\} = \alpha$。
- **在 $\kappa$ 处严格上跳**：考察恒等函数 $\mathrm{id}(\xi) = \xi$。因为 $U$ 是 $\kappa$-完备非主超滤，一切大小 $\lt \kappa$ 的集合都不在 $U$ 中，故对每个 $\alpha \lt \kappa$ 皆有 $\{\xi \lt \kappa : \alpha \lt \xi\} = \kappa \setminus (\alpha + 1) \in U$，同时 $\{\xi \lt \kappa : \xi \lt \kappa\} = \kappa \in U$。按 Łoś 定理立得

$$\forall \alpha \lt \kappa,\quad \alpha = j_U(\alpha) \lt \pi([\mathrm{id}]_U) \lt j_U(\kappa),$$

于是 $\kappa \le \pi([\mathrm{id}]_U) \lt j_U(\kappa)$！这就证明了 **$\operatorname{crit}(j_U) = \kappa$**！（顺带一提：不难看出 $U$ 是正规超滤当且仅当 $\pi([\mathrm{id}]_U) = \kappa$。）

**6. 反向词典——从任意初等嵌入收回正规超滤**：反过来，只要存在一个到传递内模型 $M$ 的非平凡初等嵌入 $j\colon V \to M$，记 $\kappa := \operatorname{crit}(j)$，直接定义

$$U_j := \bigl\{X \subseteq \kappa : \kappa \in j(X)\bigr\}.$$

只需 4 行便验证 $U_j$ 是 $\kappa$ 上的**正规（从而 $\kappa$-完备非主）超滤**：
- $\emptyset \notin U_j$（$j(\emptyset) = \emptyset$），$\kappa \in U_j$（$\kappa \lt j(\kappa)$）；
- 对任意 $X \subseteq \kappa$，$j(X)$ 与 $j(\kappa \setminus X) = j(\kappa) \setminus j(X)$ 恰有一个含 $\kappa$，故为超滤；
- 对任意 $\alpha \lt \kappa$，$j(\{\alpha\}) = \{j(\alpha)\} = \{\alpha\} \not\ni \kappa$，故非主；
- **正规性**：设对一切 $\alpha \lt \kappa$ 皆有 $A_\alpha \in U_j$，记序列 $\vec{A} = \langle A_\alpha : \alpha \lt \kappa\rangle$，并设 $j(\vec{A}) = \langle B_\beta : \beta \lt j(\kappa)\rangle$。对任意 $\alpha \lt \kappa$，由于 $j(\alpha) = \alpha$，由初等性得 $B_\alpha = j(A_\alpha) \ni \kappa$；因而 $\kappa$ 满足对角交的定义条件 $\forall \alpha \lt \kappa\,(\kappa \in B_\alpha)$，即 $\kappa \in j(\triangle_{\alpha \lt \kappa} A_\alpha)$，所以 $\triangle_{\alpha \lt \kappa} A_\alpha \in U_j$！

（注意这也顺便证明了：只要 $\kappa$ 是可测基数，就一定存在 $\kappa$ 上的**正规**超滤！）

**核心结论**：**$\kappa$ 是可测基数 $\iff$ 存在传递内模型 $M$ 与初等嵌入 $j\colon V \to M$ 满足 $\operatorname{crit}(j) = \kappa$**。

### 3.2 定理一：Scott 定理（1961）——可测基数摧毁 $V = L$

哥德尔在 1938 年曾猜想可构造公理 $V = L$ 或许能作为一切数学的终极公理。1961 年，Dana Scott 用仅仅 6 行证明彻底粉碎了这一设想——**大基数与 $V = L$ 水火不容**！

**定理（Scott 定理，1961）**：如果存在可测基数，则 **$V \ne L$**！

*完整证明*：反设 $V = L$ 且存在可测基数。取 $V = L$ 中**最小的**可测基数 $\kappa$，选一个 $\kappa$ 上的 $\kappa$-完备非主超滤 $U$，构造对应的超幂初等嵌入

$$j_U\colon V \longrightarrow M \cong \mathrm{Ult}(V, U), \qquad \operatorname{crit}(j_U) = \kappa.$$

**1.** 因为 $V \models (V = L)$，由初等性立刻有 $M \models (V = L)$，即 $M = L^M$。

**2.** 因为 $M$ 是包含全体序数的传递 $\mathrm{ZF}$ 模型，由[第 2 章](./02-constructible-universe-l-and-hod.md)中 $L$ 的绝对性可知 $L^M = L = V$！于是超幂目标模型居然就是 $L$ 自身：**$M = L$**，从而 $j_U$ 是一个从 $L$ 到 $L$ 的初等嵌入！

**3.** 现在把“$\kappa$ 是最小的可测基数”这句话沿初等嵌入 $j_U\colon L \to L$ 搬过去：既然在左边的 $L$ 中“$\kappa$ 是最小的可测基数”为真，由初等性在右边的 $M = L$ 中“$j_U(\kappa)$ 是最小的可测基数”也必须为真！

**4.** 可是左右两边是**同一个模型 $L$**，最小可测基数只有一个，因此必有 $j_U(\kappa) = \kappa$——与 $\operatorname{crit}(j_U) = \kappa$（即 $j_U(\kappa) \gt \kappa$）直接矛盾！证毕！$\square$

（顺带一提：这个证明比 Kunen 1971 年的不一致性定理早了整整 10 年，且完全不需要 $\omega$-Jónsson 函数，只用“最小可测基数”的唯一性一剑封喉！）

### 3.3 定理二：纯 ZF 下的明珠——可测基数 $\mu$ 禁止单射 $\mu \hookrightarrow \mathcal{P}(\lambda)$

下面这条定理篇幅极短，却在两个完全不同的舞台上同时大放异彩：在 $\mathrm{ZFC}$ 下它一步推出“每个可测基数都是强不可达基数”；在**无选择公理的 $\mathrm{ZF}$ 宇宙**里，它更是[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)与[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)中判定“$\mathrm{ZFC}$ 内模型（如 $\mathrm{HOD}$）必然算错基数后继”的致命利器！

**定理（无选择基数障碍定理）**：仅在 **$\mathrm{ZF}$** 下工作（**零使用选择公理 $\mathrm{AC}$**！）。设 $\mu$ 是可测基数（携带 $\mu$-完备非主超滤 $U$），$\lambda \lt \mu$ 是任意序数。则**不存在任何单射 $\iota\colon \mu \hookrightarrow \mathcal{P}(\lambda)$**！

*完整证明（全程零 $\mathrm{AC}$）*：反设存在一族两两互异的 $\lambda$ 的子集 $\langle A_\xi : \xi \lt \mu\rangle$（即 $\xi_1 \ne \xi_2 \implies A_{\xi_1} \ne A_{\xi_2}$）。

**1.** 对每一个序数 $\alpha \lt \lambda$，考察那些“包含 $\alpha$”的指标集合：

$$B_\alpha := \bigl\{\xi \lt \mu : \alpha \in A_\xi\bigr\} \subseteq \mu.$$

**2.** 因为 $U$ 是 $\mu$ 上的超滤，对每个 $\alpha \lt \lambda$，$B_\alpha$ 与 $\mu \setminus B_\alpha$ 中**恰有一个**属于 $U$。因此**完全不需要选择公理**，就能唯一典范地定义

$$C_\alpha := \begin{cases} B_\alpha, & \text{若 } B_\alpha \in U, \\ \mu \setminus B_\alpha, & \text{若 } B_\alpha \notin U. \end{cases}$$

**3.** 既然 $\lambda \lt \mu$ 且 $U$ 是 $\mu$-完备的，这 $\lambda$ 个测度为 $1$ 的集合之交

$$C := \bigcap_{\alpha \lt \lambda} C_\alpha$$

依然属于 $U$！

**4.** 因为 $U$ 是非主超滤（且 $\mu$-完备），任何单点集都不属于 $U$；故 $C$ 至少包含两个不同元素 $\xi_1 \ne \xi_2$（实际上 $\lvert C \rvert = \mu$）。

**5.** 现在检验 $A_{\xi_1}$ 与 $A_{\xi_2}$：对任意 $\alpha \lt \lambda$，因为 $\xi_1, \xi_2$ 同属 $C \subseteq C_\alpha$，立刻得到

$$\alpha \in A_{\xi_1} \iff \xi_1 \in B_\alpha \iff C_\alpha = B_\alpha \iff \xi_2 \in B_\alpha \iff \alpha \in A_{\xi_2}!$$

由外延公理得 $A_{\xi_1} = A_{\xi_2}$，与单射假设矛盾！证毕！$\square$

立刻品味这条零 $\mathrm{AC}$ 定理的两大震撼推论：

**推论 1（在 $\mathrm{ZFC}$ 下，每个可测基数都是强不可达基数）**：
- **正则性**：若 $\operatorname{cf}(\mu) = \gamma \lt \mu$，则 $\mu$ 是 $\gamma$ 个大小 $\lt \mu$ 的初段之并，而每个初段不在 $U$ 中，违背 $\mu$-完备性。
- **强极限性**：对任意 $\lambda \lt \mu$，在 $\mathrm{ZFC}$ 下 $\mathcal{P}(\lambda)$ 可良序化为基数 $2^\lambda$；若 $2^\lambda \ge \mu$，便立刻产生单射 $\mu \hookrightarrow \mathcal{P}(\lambda)$，违背上述定理！故 $2^\lambda \lt \mu$，即 $\mu$ 必为强不可达基数！（事实上，利用超幂易进一步证出：可测基数 $\mu$ 下方的强不可达基数、Mahlo 基数、弱紧基数全都落进 $U$ 中，故 $\mu$ 远在它们的无穷深处之上！）

**推论 2（无选择模型中的内模型后继坍塌）**：设 $N \models \mathrm{ZF}$ 是一个（可能不满足 $\mathrm{AC}$ 的）集合模型，且其中某个后继基数 $\mu = (\lambda^+)^N$ 居然是**可测基数**！则对**每一个**包含于 $N$ 的 **$\mathrm{ZFC}$ 内模型 $M \subseteq N$**，必然有

$$(\lambda^+)^M \lt \mu = (\lambda^+)^N!$$

*2 行证明*：因为 $M \models \mathrm{ZFC}$，在 $M$ 中存在良序化给出单射 $(\lambda^+)^M \hookrightarrow \mathcal{P}^M(\lambda) \subseteq \mathcal{P}^N(\lambda)$（由康托尔定理 $(2^\lambda)^M \ge (\lambda^+)^M$），该单射属于 $M \subseteq N$。但定理禁止 $N$ 中存在单射 $\mu \hookrightarrow \mathcal{P}^N(\lambda)$，故 $(\lambda^+)^M \ne \mu$；结合 $(\lambda^+)^M \le (\lambda^+)^N = \mu$ 即得 $(\lambda^+)^M \lt \mu$！$\square$

（提前剧透[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)：在决定性模型 $N = L(\mathbb{R}) \models \mathrm{ZF} + \mathrm{AD}$ 中，$\omega_1 = (\omega^+)^{L(\mathbb{R})}$ 正是一个可测基数！推论 2 立刻宣告：在 $L(\mathbb{R})$ 的遗传序数可定义内模型 $\mathrm{HOD}^{L(\mathbb{R})} \models \mathrm{ZFC}$ 里，**$\omega_1^{\mathrm{HOD}^{L(\mathbb{R})}}$ 必定严格小于真正的 $\omega_1^{L(\mathbb{R})}$**——事实上 $\omega_1^{L(\mathbb{R})}$ 在 $\mathrm{HOD}^{L(\mathbb{R})}$ 眼里大到成了一个可测基数！）

---

## 4. 攀登大基数天梯：从不可达、Woodin 到超紧与可扩张基数

第 3 节已经给出了大基数研究的统一视角：**大基数本质上就是不断要求初等嵌入 $j\colon V \to M$ 的目标内模型 $M$ 越来越接近整个宇宙 $V$**！下面我们沿相容性强度从低到高，给出大基数天梯每一级严谨的数学定义与直觉。

### 4.1 可测基数之下：不可达、Mahlo 与弱紧基数

在真正出现全域嵌入 $j\colon V \to M$ 之前，先有三阶靠“封闭性、反射与组合划分”定义的经典阶梯：

**1. 强不可达基数（strongly inaccessible cardinal）**：不可数正则基数 $\kappa$，且是强极限（$\forall \lambda \lt \kappa,\, 2^\lambda \lt \kappa$）。等价特征：$V_\kappa \models \mathrm{ZFC}$（实际上满足二阶 $\mathrm{ZFC}$），它既是幂集运算也是替换运算都永远跨不过去的绝对墙。由哥德尔第二不完备定理，$\mathrm{ZFC}$ 自身绝不能证明强不可达基数相容（因为强不可达基数直接导出 $\mathrm{Con}(\mathrm{ZFC})$）。

**2. Mahlo 基数（Mahlo cardinal）**：强不可达基数 $\kappa$，使得 $\kappa$ 下方全体强不可达基数构成的集合在 $\kappa$ 中是**平稳集**（见[第 1 章](./01-zfc-ordinals-cardinals-choice.md)，即与每个闭无界集相交）。它强于“第 $\kappa$ 个强不可达基数”等一切常规不动点枚举。

**3. 弱紧基数（weakly compact cardinal）**：不可数基数 $\kappa$，满足无限 Ramsey 定理的高阶推广 $\kappa \to (\kappa)^2_2$（对 $[\kappa]^2$ 的任意 2-染色存在大小为 $\kappa$ 的单色集）。它有多种惊人的等价刻画：无穷逻辑 $\mathcal{L}_{\kappa,\kappa}$ 的紧致性、$\Pi^1_1$-不可描述性、以及**局部初等嵌入刻画**——对每个大小为 $\kappa$、满足 $\kappa \in M$ 且 ${}^{\lt\kappa}M \subseteq M$ 的传递集 $M$，都存在传递集 $N$ 与初等嵌入 $j\colon M \to N$ 使 $\operatorname{crit}(j) = \kappa$。

### 4.2 可测基数与强基数（Strong Cardinals）

当嵌入从局部集合 $M$ 跃升到**整个宇宙 $V$** 时，便踏上了**可测基数**台阶：$\exists j\colon V \to M$ 满足 $\operatorname{crit}(j) = \kappa$。

如果取 $M \cong \mathrm{Ult}(V, U)$，它离 $V$ 有多近？容易验证：
- $V_{\kappa+1} \subseteq M$（因为对任意 $X \subseteq \kappa$，有 $X = j(X) \cap \kappa \in M$）；
- ${}^\kappa M \subseteq M$（即 $M$ 对长度为 $\kappa$ 的序列封闭：给定 $\langle \pi([f_\alpha]_U) : \alpha \lt \kappa\rangle$，令 $g(\xi) = \langle f_\alpha(\xi) : \alpha \lt \kappa\rangle$，则 $\pi([g]_U) \upharpoonright \kappa \in M$ 恰好还原出原序列）。

但通常 $V_{\kappa+2} \not\subseteq M$（例如超滤 $U$ 本身就不属于 $M$，否则 $M$ 中就能造出 $U$ 的副本并导出矛盾）。为了强迫 $M$ 吞下越来越厚的宇宙切片 $V_\eta$，我们定义——

**定义（强基数，strong cardinal）**：给定序数 $\eta$，称 $\kappa$ 是**$\eta$-强的（$\eta$-strong）**，如果存在传递内模型 $M$ 与初等嵌入 $j\colon V \to M$，满足

$$\operatorname{crit}(j) = \kappa, \qquad j(\kappa) \gt \eta, \qquad V_\eta \subseteq M.$$

若 $\kappa$ 对**一切**序数 $\eta$ 皆是 $\eta$-强的，则称 $\kappa$ 为**强基数**。直觉上，强基数能够把任意庞大的宇宙初段 $V_\eta$ 完完整整地拉进内模型 $M$ 中。

### 4.3 Woodin 基数：现代集合论的核心引擎

如果把强基数的条件稍作“局部化”，并要求嵌入额外保护任意给定的“染色/谓词” $A \subseteq V_\delta$，就诞生了驱动现代内模型论与决定性理论的王牌主角——**Woodin 基数**！

**定义（Woodin 基数，W. Hugh Woodin 1984）**：给定集合 $A \subseteq V_\delta$ 与序数 $\gamma \lt \delta$，称基数 $\kappa \lt \delta$ 是**$\gamma$-$A$-强的（$\gamma$-$A$-strong）**，如果存在初等嵌入 $j\colon V \to M$ 满足 $\operatorname{crit}(j) = \kappa$、$j(\kappa) \gt \gamma$、$V_\gamma \subseteq M$，且额外保持 $A$ 的截段：

$$j(A) \cap V_\gamma = A \cap V_\gamma.$$

若 $\kappa$ 对一切 $\gamma \lt \delta$ 都是 $\gamma$-$A$-强的，称 $\kappa$ 是**$\lt\delta$-$A$-强的**。

称不可数基数 $\delta$ 为**Woodin 基数（Woodin cardinal）**，如果对**每一个**子集 $A \subseteq V_\delta$，都存在一个基数 $\kappa \lt \delta$ 使得 $\kappa$ 是 $\lt\delta$-$A$-强的。

请格外留意 Woodin 基数的两个经典微妙之处：

**1. 并非可测，却比强基数更强**：**最小的 Woodin 基数绝不是可测基数**（因为 Woodin 性是 $V_\delta$ 内部的 $\Pi^1_1$ 性质，若 $\delta$ 既是最小 Woodin 又是可测，则由超幂 $j\colon V \to M$ 与 $V_{\delta+1} \subseteq M$ 知 $\delta$ 在 $M$ 中仍是 Woodin，按初等性下方必有更小的 Woodin 基数，矛盾！）。然而在相容性强度上，**一个 Woodin 基数严格强于“存在真类多个强基数”**——事实上，对任意 $A \subseteq V_\delta$，$\{\kappa \lt \delta : \kappa\text{ 是 }\lt\delta\text{-}A\text{-强的}\}$ 在 $\delta$ 中甚至是**平稳集**；取 $A = \emptyset$ 即知 $V_\delta$ 内部就有无界多个（真类多个）强基数！

**2. 为什么它统领后半本书**：在[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)中，无穷多个 Woodin 基数加其上一个可测基数是 Martin–Steel 证明 $L(\mathbb{R}) \models \mathrm{AD}$ 的精确门槛；在[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)中，一个 Woodin 基数 $\delta$ 恰好就是保证**平稳塔力迫 $\mathbb{P}_{\lt\delta}$** 的脱殊超幂良基的充要核心！

### 4.4 超紧基数（Supercompact Cardinals）

强基数要求 $M$ 包含完整的秩截段 $V_\eta$（“按秩逼近”）；而**超紧基数**则提出了一种更具穿透力的要求——**按序列长度封闭（${}^\lambda M \subseteq M$）**，让 $M$ 能够把任意高秩的 $\lambda$ 个元素打包带走！

**定义（超紧基数，Reinhardt–Solovay）**：给定基数 $\lambda \ge \kappa$，称 $\kappa$ 是**$\lambda$-超紧的（$\lambda$-supercompact）**，如果存在传递内模型 $M$ 与初等嵌入 $j\colon V \to M$，满足

$$\operatorname{crit}(j) = \kappa, \qquad j(\kappa) \gt \lambda, \qquad {}^\lambda M \subseteq M.$$

若 $\kappa$ 对**一切**基数 $\lambda \ge \kappa$ 皆是 $\lambda$-超紧的，则称 $\kappa$ 为**超紧基数（supercompact cardinal）**。

就像可测基数等价于 $\kappa$ 上的正规超滤，超紧基数也有一个极其优美的组合刻画——把舞台从 $\kappa$ 推广到 **$\lambda$ 的全体大小 $\lt\kappa$ 的子集构成的空间**

$$\mathcal{P}_\kappa(\lambda) := \bigl\{x \subseteq \lambda : \lvert x \rvert \lt \kappa\bigr\}.$$

称 $\mathcal{P}_\kappa(\lambda)$ 上的超滤 $U$ 是：
- **$\kappa$-完备的**：对少于 $\kappa$ 个集合的交封闭；
- **细的（fine）**：对每个 $\alpha \lt \lambda$，集合 $\hat{\alpha} := \{x \in \mathcal{P}_\kappa(\lambda) : \alpha \in x\} \in U$（每个坐标都能被大多数小片覆盖）；
- **正规的（normal）**：每个选择函数 $f\colon \mathcal{P}_\kappa(\lambda) \to \lambda$ 若对 $U$-几乎所有 $x$ 满足 $f(x) \in x$，则 $f$ 在某个 $A \in U$ 上取常值。

**定理（超紧基数的组合刻画）**：$\kappa$ 是 $\lambda$-超紧的，当且仅当 $\mathcal{P}_\kappa(\lambda)$ 上存在一个**$\kappa$-完备的正规细超滤** $U$！

*双向构造要点*：
- **“$\Rightarrow$”**：给定 $j\colon V \to M$ 满足 $\operatorname{crit}(j)=\kappa, j(\kappa) \gt \lambda, {}^\lambda M \subseteq M$。由 ${}^\lambda M \subseteq M$，点像集 $j[\lambda] = \{j(\alpha) : \alpha \lt \lambda\}$ 属于 $M$，且在 $M$ 中大小 $\lvert j[\lambda] \rvert^M = \lambda \lt j(\kappa)$，故 $j[\lambda] \in j(\mathcal{P}_\kappa(\lambda))$！直接定义

$$U := \bigl\{X \subseteq \mathcal{P}_\kappa(\lambda) : j[\lambda] \in j(X)\bigr\},$$

类比第 3.1 节立可核验 $U$ 是 $\mathcal{P}_\kappa(\lambda)$ 上的 $\kappa$-完备正规细超滤（细性：对任意 $\alpha \lt \lambda$，$j(\alpha) \in j[\lambda] \implies j[\lambda] \in j(\hat{\alpha})$！）。
- **“$\Leftarrow$”**：给定 $\mathcal{P}_\kappa(\lambda)$ 上的正规细超滤 $U$，取超幂 $j_U\colon V \to M \cong \mathrm{Ult}(V, U)$。正规性与细性迫使 $\pi([\mathrm{id}]_U) = j_U[\lambda]$，由此可证 $\operatorname{crit}(j_U) = \kappa$、$j_U(\kappa) \gt \lambda$ 且 ${}^\lambda M \subseteq M$！$\square$

超紧基数的结构威力极其惊人：每个超紧基数本身既是强基数又是 Woodin 基数，更是无数个强基数与 Woodin 基数的极限；不仅如此，在[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)中我们将看到，**一个超紧基数恰好就是内模型理论中“能够跨越一切大基数障碍”的终极分水岭（终极 $L$ 与弱扩张模型定理）**！

### 4.5 可扩张基数（Extendible Cardinals）

把超紧基数再推高一级，我们甚至不再让 $j$ 从 $V$ 映入真子模型 $M$，而是要求宇宙的**任意大秩截段 $V_\eta$** 都能初等嵌入到更高的**完整秩截段 $V_\theta$**（不再损失任何幂集！）：

**定义（可扩张基数，Reinhardt）**：给定序数 $\eta \gt \kappa$，称 $\kappa$ 是**$\eta$-可扩张的（$\eta$-extendible）**，如果存在序数 $\theta$ 与非平凡初等嵌入

$$j\colon V_\eta \longrightarrow V_\theta \qquad \text{满足}\qquad \operatorname{crit}(j) = \kappa \quad \text{且} \quad j(\kappa) \gt \eta.$$

若 $\kappa$ 对**一切**序数 $\eta \gt \kappa$ 皆是 $\eta$-可扩张的，则称 $\kappa$ 为**可扩张基数（extendible cardinal）**。

**为何可扩张严格强于超紧？** 任取基数 $\lambda \ge \kappa$，挑一个足够大的 $\eta \gt \lambda$ 使 $\mathcal{P}(\mathcal{P}_\kappa(\lambda)) \in V_\eta$，并取 $j\colon V_\eta \to V_\theta$ 使 $\operatorname{crit}(j) = \kappa, j(\kappa) \gt \eta \gt \lambda$。因为 $V_\theta$ 是完整的秩截段且 $j[\lambda] \subseteq j(\lambda) \lt \theta$，自动有 $j[\lambda] \in V_\theta$！于是 $U := \{X \subseteq \mathcal{P}_\kappa(\lambda) : j[\lambda] \in j(X)\}$ 立刻给出 $\mathcal{P}_\kappa(\lambda)$ 上的正规细超滤，证明每个可扩张基数都是超紧基数——不仅如此，在 $V_\theta$ 中初等性立得 $\kappa$ 是超紧基数的极限，且可扩张基数蕴含著名的 **Vopěnka 原理**，更是[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md) **Woodin $\mathrm{HOD}$ 二分定理**的直接舞台！

---

## 5. 选择公理的天花板（Kunen 定理）与无选择大基数光谱

沿着大基数天梯一路要求 $M$ 越来越接近 $V$，一个自然到近乎诱人的终极梦想浮出水面：

> 能不能干脆要求 **$M = V$**——即存在整个宇宙到自身的非平凡初等嵌入 **$j\colon V \to V$**？

1971 年，Kenneth Kunen 给出了一记响彻集合论史的惊雷：**在 $\mathrm{ZFC}$ 中，这个梦想绝对不可能实现——而竖起这道铁壁的，正是选择公理 $\mathrm{AC}$ 本身！**

### 5.1 临界序列与 Kunen 不一致性定理（1971）

假设存在非平凡初等嵌入 $j\colon V \to V$（或退而求其次，仅存在到某个足够高秩截段自身的初等嵌入 $j\colon V_\theta \to V_\theta$），记 $\kappa_0 := \operatorname{crit}(j)$。递归定义 $j$ 的**临界序列（critical sequence）**：

$$\kappa_0 := \operatorname{crit}(j), \qquad \kappa_{n+1} := j(\kappa_n) \quad (n \in \omega),$$

并记其上确界为

$$\lambda := \sup_{n \in \omega} \kappa_n.$$

先看临界序列的一条神奇不动点性质：**$j(\lambda) = \lambda$**！证明只有两行：
因为 $\kappa_0$ 是不可数基数，自然数集 $\omega \lt \kappa_0 = \operatorname{crit}(j)$，所以 $j$ 逐点固定 $\omega$ 且 $j(\omega) = \omega$。由于 $\lambda = \sup\{\kappa_n : n \in \omega\}$，沿初等嵌入 $j$ 搬过去即得

$$j(\lambda) = \sup\bigl\{j(\kappa_n) : n \in j(\omega)\bigr\} = \sup\bigl\{\kappa_{n+1} : n \in \omega\bigr\} = \lambda!$$

而且显然 $\operatorname{cf}(\lambda) = \omega$，故 $\lambda$ 是一个共尾性为 $\omega$ 的奇异强极限基数。

**定理（Kunen 不一致性定理，1971）**：在 **$\mathrm{ZFC}$** 中，**不存在**非平凡初等嵌入 $j\colon V \to V$——更强地，对任何序数 $\lambda$，都**不存在**非平凡初等嵌入

$$j\colon V_{\lambda+2} \longrightarrow V_{\lambda+2}!$$

*证明架构（借助 $\omega$-Jónsson 函数，精准标出 $\mathrm{AC}$ 的致命出手点）*：

**第一步（$\mathrm{AC}$ 构造 $\omega$-Jónsson 函数）**：由 Erdős–Hajnal 的组合定理（**此处本质依赖选择公理 $\mathrm{AC}$**！），对任意无限基数 $\lambda$，存在一个**$\omega$-Jónsson 函数** $f\colon [\lambda]^\omega \to \lambda$——即对**每一个**大小为 $\lambda$ 的子集 $S \subseteq \lambda$（$\lvert S \rvert = \lambda$），$f$ 把 $S$ 的可数无限子集全体 $[S]^\omega$ **满射**到整个 $\lambda$ 上：

$$\forall S \subseteq \lambda,\quad \lvert S \rvert = \lambda \implies f\bigl[[S]^\omega\bigr] = \lambda.$$

关键观察：既然 $[\lambda]^\omega \subseteq \mathcal{P}(\lambda) \subseteq V_{\lambda+1}$，函数 $f$ 本身作为有序对集合属于 **$V_{\lambda+2}$**！

**第二步（假设 $j\colon V_{\lambda+2} \to V_{\lambda+2}$ 非平凡并推进临界序列）**：设 $j\colon V_{\lambda+2} \to V_{\lambda+2}$ 非平凡，记 $\kappa_0 = \operatorname{crit}(j)$、$\kappa_{n+1} = j(\kappa_n)$、$\lambda_0 = \sup_{n \in \omega} \kappa_n$（注意 $\lambda_0 \le \lambda$ 且 $j(\lambda_0) = \lambda_0$；为简明记，可直接对 $\lambda_0$ 取 $\omega$-Jónsson 函数 $f \in V_{\lambda_0+2} \subseteq V_{\lambda+2}$，下文把 $\lambda_0$ 仍写作 $\lambda$）。

因为 $f \in V_{\lambda+2}$ 且 $j(\lambda) = \lambda$，由初等性，像函数

$$j(f)\colon [\lambda]^\omega \longrightarrow \lambda$$

在 $V_{\lambda+2}$ 中依然是一个**$\omega$-Jónsson 函数**！

**第三步（在点像集 $S = j[\lambda]$ 上一击致命）**：考虑点像集 $S := j[\lambda] = \{j(\alpha) : \alpha \lt \lambda\} \subseteq \lambda$。由于初等嵌入 $j$ 必为单射，$\lvert S \rvert = \lambda$！

因为 $j(f)$ 是 $\omega$-Jónsson 函数，对 $S$ 应用满射性，必存在一个可数无限子集 $s \in [S]^\omega$ 使得 $j(f)$ 在 $s$ 处恰好命中临界点 $\kappa_0$：

$$j(f)(s) = \kappa_0!$$

把 $s$ 的元素写成 $s = \{j(\alpha_0), j(\alpha_1), j(\alpha_2), \dots\}$，并令原像集 $t := \{\alpha_0, \alpha_1, \alpha_2, \dots\} \in [\lambda]^\omega$。

**核心一跃**：$j(t)$ 是什么？因为 $t$ 是可数序列 $\langle \alpha_n : n \in \omega\rangle$ 的值域，而 $j(\omega) = \omega$ 且对一切 $n \in \omega$ 有 $j(n) = n$，所以

$$j(t) = \bigl\{j(\alpha_n) : n \in j(\omega)\bigr\} = \bigl\{j(\alpha_n) : n \in \omega\bigr\} = s!$$

立刻代入等式：

$$\kappa_0 = j(f)(s) = j(f)\bigl(j(t)\bigr) = j\bigl(f(t)\bigr)!$$

这说明 **$\kappa_0$ 落在了 $j$ 的值域 $\operatorname{ran}(j)$ 中**！

**第四步（矛盾！）**：临界点 $\kappa_0 = \operatorname{crit}(j)$ **绝不可能**属于 $\operatorname{ran}(j)$：若 $\beta \lt \kappa_0$，则 $j(\beta) = \beta \lt \kappa_0$；若 $\beta \ge \kappa_0$，则 $j(\beta) \ge j(\kappa_0) \gt \kappa_0$！不存在任何序数 $\beta$ 满足 $j(\beta) = \kappa_0$！矛盾！证毕！$\square$

请反复回味这一证法：整条逻辑链条如精密钟表般严丝合缝，而唯一动用 $\mathrm{AC}$ 的地方，正是第一步中对奇异基数 $\lambda$ 存在 $\omega$-Jónsson 函数 $f\colon [\lambda]^\omega \to \lambda$！

### 5.2 ZFC 天花板下的最后一级：秩到秩公理 $I_3$ 与 $I_1$

既然 Kunen 彻底封死了 $V_{\lambda+2} \to V_{\lambda+2}$，$\mathrm{ZFC}$ 世界里目前已知最强大的大基数公理——**秩到秩公理（rank-into-rank axioms）**——就精准地卡在 Kunen 铁壁之下一到两层幂集的悬崖边上：

- **$I_3$**：存在极限序数 $\lambda$ 与非平凡初等嵌入 **$j\colon V_\lambda \to V_\lambda$**（自动地，$\lambda = \sup_{n \in \omega} \kappa_n$）。
- **$I_2$**：存在传递内模型 $M$ 与非平凡初等嵌入 $j\colon V \to M$，使得 $V_\lambda \subseteq M$（其中 $\lambda = \sup_{n \in \omega} \kappa_n$）。
- **$I_1$**：存在极限序数 $\lambda$ 与非平凡初等嵌入 **$j\colon V_{\lambda+1} \to V_{\lambda+1}$**！

强弱关系为 $I_1 \implies I_2 \implies I_3$。注意 $I_1$ 之所以能够险之又险地躲过 Kunen 定理的屠刀，仅仅因为 $\omega$-Jónsson 函数 $f\colon [\lambda]^\omega \to \lambda$ 住在 $V_{\lambda+2} \setminus V_{\lambda+1}$——差了**一层幂集**，刚好装不进 $V_{\lambda+1}$ 的定义域！

### 5.3 跨越选择公理之墙：Reinhardt、原伯克利与伯克利基数

如果像[第 1 章](./01-zfc-ordinals-cardinals-choice.md)与[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)那样放开完整选择公理 $\mathrm{AC}$、只在 **$\mathrm{ZF}$** 内部工作，Kunen 铁壁的支撑柱（$\omega$-Jónsson 函数）轰然撤去，一片比 $I_1$ 壮阔得多的**无选择大基数光谱（Large Cardinals Beyond Choice）**豁然展现在眼前：

**1. Reinhardt 基数（Reinhardt cardinal）**：在扩充语言 $\{\in, j\}$ 的理论 $\mathrm{ZF}(j)$（允许分离与替换公理模式提及符号 $j$）中，称 $\kappa$ 为 **Reinhardt 基数**，如果存在全域非平凡初等嵌入

$$j\colon V \longrightarrow V, \qquad \operatorname{crit}(j) = \kappa.$$

由 Kunen 定理，$\mathrm{ZFC}(j)$ 立刻推翻 Reinhardt 基数；但在纯 $\mathrm{ZF}(j)$ 下，Reinhardt 基数是否相容至今仍是集合论最深邃的未解难题之一。

**2. 原伯克利基数与伯克利基数（Proto-Berkeley & Berkeley Cardinals，Woodin / Bagaria–Koellner–Woodin）**：为了彻底摆脱扩充语言 $\mathrm{ZF}(j)$、纯粹在标准一阶集合论语言 $\mathrm{ZF}$ 内部刻画甚至超越 Reinhardt 基数的力量，引入如下惊人定义：

- **原伯克利基数（proto-Berkeley cardinal）**：基数 $\delta$，使得对**每一个包含 $\delta$ 的传递集 $M$**（$\delta \in M$），都存在非平凡初等嵌入

$$j\colon (M, \in) \longrightarrow (M, \in) \qquad \text{满足}\qquad \operatorname{crit}(j) \lt \delta.$$

- **伯克利基数（Berkeley cardinal）**：基数 $\delta$，使得对**每一个包含 $\delta$ 的传递集 $M$** 以及**每一个序数 $\alpha \lt \delta$**，都存在非平凡初等嵌入

$$j\colon (M, \in) \longrightarrow (M, \in) \qquad \text{满足}\qquad \alpha \lt \operatorname{crit}(j) \lt \delta.$$

请务必彻底分辨 **$I_3$、Reinhardt 与原伯克利基数**三者之间天壤之别的逻辑力度：

**1. $I_3$ vs 原伯克利**：$I_3$ 只要求存在**某一个**特制的极限秩截段 $V_\lambda$ 上有 $j\colon V_\lambda \to V_\lambda$；而原伯克利基数要求**每一个**含 $\delta$ 的传递集 $M$ 上都有 $j\colon M \to M$！这立刻导致**原伯克利基数与 $\mathrm{ZFC}$ 矛盾**：在 $\mathrm{ZFC}$ 中任取正则不可数基数 $\gamma \gt \delta$（如 $\gamma = \delta^+$），令 $M := V_{\gamma+2} \ni \delta$。按原伯克利定义存在非平凡 $j\colon V_{\gamma+2} \to V_{\gamma+2}$ 满足 $\kappa_0 = \operatorname{crit}(j) \lt \delta \lt \gamma$；因为 $j$ 必固定顶序数 $\gamma + 1$ 从而固定 $\gamma$，归纳得所有 $\kappa_n \lt \gamma$；由 $\operatorname{cf}(\gamma) = \gamma \gt \omega$ 得 $\lambda := \sup_n \kappa_n \lt \gamma$，故 $\lambda + 2 \lt \gamma + 2$，于是限制 $j \upharpoonright V_{\lambda+2}\colon V_{\lambda+2} \to V_{\lambda+2}$ 直接撞死在 Kunen 定理上！

**2. Reinhardt vs 原伯克利 / 伯克利**：单个全局 Reinhardt 嵌入 $j\colon V \to V$ 只把 $V_\alpha$ 映到 $V_{j(\alpha)}$，仅在不动点 $j(\alpha) = \alpha$ 处才给出自嵌入，绝不能保证**任意**传递集 $M \ni \delta$（比如把任意古怪集合打包进传递闭包得到的 $M$）都允许自身到自身的非平凡初等嵌入！在 Bagaria–Koellner–Woodin 的无选择大基数光谱中，伯克利基数位于整个光谱的极高巅，严格超越单个 Reinhardt 基数（甚至超越超 Reinhardt 基数），将人类对集合论无穷对称性的想象推至极限。

---

## 6. 小结

下表按相容性强度从低到高全景汇总本章的大基数天梯：

| 大基数台阶 | 精确核心刻画 | 与 $V = L$ / $\mathrm{ZFC}$ 的关系 |
| :--- | :--- | :--- |
| **强不可达** | 不可数正则强极限基数（$V_\kappa \models \mathrm{ZFC}$） | 与 $V = L$、$\mathrm{ZFC}$ 相容 |
| **Mahlo** | 强不可达，且下方强不可达基数集在 $\kappa$ 中平稳 | 与 $V = L$、$\mathrm{ZFC}$ 相容 |
| **弱紧** | $\kappa \to (\kappa)^2_2$；局部传递集嵌入 $j\colon M \to N$ | 与 $V = L$、$\mathrm{ZFC}$ 相容 |
| **可测** | $\kappa$-完备非主超滤 $\iff$ $j\colon V \to M$，$\operatorname{crit}(j) = \kappa$ | **摧毁 $V = L$**（Scott 定理）；与 $\mathrm{ZFC}$ 相容 |
| **强** | $\forall \eta\,\exists j\colon V \to M$，$\operatorname{crit}(j)=\kappa$，$V_\eta \subseteq M$ | 与 $\mathrm{ZFC}$ 相容 |
| **Woodin** | $\forall A \subseteq V_\delta\,\exists \kappa \lt \delta$ 为 $\lt\delta$-$A$-强 | 最小者非可测，却强于真类多个强基数；驱动 $\mathrm{AD}$ 与平稳塔 |
| **超紧** | $\forall \lambda \ge \kappa\,\exists j\colon V \to M$，${}^\lambda M \subseteq M$（$\mathcal{P}_\kappa(\lambda)$ 正规细超滤） | 强于 Woodin；现代内模型理论的核心分水岭 |
| **可扩张** | $\forall \eta \gt \kappa\,\exists \theta\,\exists j\colon V_\eta \to V_\theta$，$\operatorname{crit}(j)=\kappa \lt \eta \lt j(\kappa)$ | 强于超紧；蕴含 Vopěnka 原理与 $\mathrm{HOD}$ 二分 |
| **$I_3 / I_1$** | $j\colon V_\lambda \to V_\lambda$（$I_3$）；$j\colon V_{\lambda+1} \to V_{\lambda+1}$（$I_1$） | $\mathrm{ZFC}$ 在 Kunen 铁壁下的最后防线 |
| **Reinhardt** | $\mathrm{ZF}(j)$ 中全局初等嵌入 $j\colon V \to V$ | **被 $\mathrm{ZFC}$ 否证**（Kunen 定理）；纯 $\mathrm{ZF}$ 相容性未决 |
| **原伯克利 / 伯克利** | $\forall$ 传递集 $M \ni \delta$，$\exists j\colon M \to M$（$\operatorname{crit}(j) \lt \delta$ / 任意近 $\delta$） | **被 $\mathrm{ZFC}$ 否证**；超越单个 Reinhardt 基数 |

核心定理与机制回顾：
- **双向引擎**：$\kappa$-完备非主超滤 $\overset{\mathrm{Ult}(V,U) + \text{Mostowski}}{\longleftrightarrow}$ 初等嵌入 $j\colon V \to M$（$\sigma$-完备性保障良基）。
- **两大明珠**：Scott 定理（最小可测基数摧毁 $V = L$）；纯 $\mathrm{ZF}$ 下可测基数 $\mu$ 禁止 $\mu \hookrightarrow \mathcal{P}(\lambda)$（推翻一切 $\mathrm{ZFC}$ 内模型在无选择宇宙中算对后继 $(\lambda^+)^N$ 的可能）。
- **天花板之谜**：$\mathrm{AC}$ 借助 $\omega$-Jónsson 函数筑起 Kunen 铁壁；卸下 $\mathrm{AC}$ 后，从 Reinhardt 到伯克利基数的新光谱豁然展开。

---

## 7. 自检问题

**1. 用 $\omega$ 上的非主超滤 $U$ 完整证明无限 Ramsey 定理（$[\omega]^2 \to (\omega)^2_2$），并结合[第 3 章](./03-forcing-independence-conservativity.md)解释为何这一依赖超滤的证明居然自动保证了该定理在不含非主超滤的 $\mathrm{ZF} + \mathrm{DC}$ 模型中也必然为真。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 超滤证明**：设 $c\colon [\omega]^2 \to \{0, 1\}$，取 $\omega$ 上的非主超滤 $U$（故 $U$ 包含所有余有限集）。
- 对每个 $a \in \omega$，令 $S_a^i := \{b \gt a : c(\{a, b\}) = i\}$（$i = 0, 1$）。因 $S_a^0 \cup S_a^1 = \omega \setminus \{0, \dots, a\} \in U$，由超滤性质存在唯一 $d(a) \in \{0, 1\}$ 使 $S_a^{d(a)} \in U$。
- 令 $A_i := \{a \in \omega : d(a) = i\}$。因 $A_0 \cup A_1 = \omega \in U$，存在唯一 $i^* \in \{0, 1\}$ 使 $A_{i^*} \in U$。
- 递归选取 $a_0 \lt a_1 \lt a_2 \lt \dots$ 在 $A_{i^*}$ 中：任取 $a_0 \in A_{i^*}$；已知 $a_0 \lt \dots \lt a_n \in A_{i^*}$，有限交 $B_n := A_{i^*} \cap \bigcap_{k=0}^n S_{a_k}^{i^*} \in U$，因 $U$ 非主故 $B_n$ 无限，可选 $a_{n+1} \in B_n$ 使 $a_{n+1} \gt a_n$。
- 令 $H = \{a_0, a_1, \dots\}$。对任意 $k \lt m$，$a_m \in B_{m-1} \subseteq S_{a_k}^{i^*}$，故 $c(\{a_k, a_m\}) = i^*$，$H$ 为无限单色集。

**2. 与二阶算术保守性的联系**：上述证明在 $\mathrm{ZFC}$ 中有效（$\mathrm{ZFC} \vdash \text{“}\omega\text{ 上存在非主超滤”} \implies \mathrm{ZFC} \vdash \text{无限 Ramsey 定理}$）。然而无限 Ramsey 定理只对自然数子集（等价地实数，因 $[\omega]^2$ 可与 $\omega$ 建立原始递归双射，2-染色即 $\mathcal{P}(\omega)$ 的元素）与自然数做量化，是一条标准的**二阶算术语句**。由[第 3 章](./03-forcing-independence-conservativity.md)的二阶算术保守性定理（$\mathrm{ZFC} \vdash \varphi \implies \mathrm{ZF} + \mathrm{DC} \vdash \varphi$），无限 Ramsey 定理必然在 $\mathrm{ZF} + \mathrm{DC}$ 中可证，从而在任何满足 $\mathrm{ZF} + \mathrm{DC}$ 的模型（包括[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)中无任何非主超滤的 $\mathrm{AD}$ 模型）中全都为真！

</details>

**2. 设 $U$ 是不可数基数 $\kappa$ 上的 $\kappa$-完备非主超滤。严格证明超幂 $(\mathrm{Ult}(V, U), E_U)$ 良基，并在 Mostowski 塌缩后验证初等嵌入 $j_U\colon V \to M$ 的临界点恰好满足 $\operatorname{crit}(j_U) = \kappa$。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 良基性证明**：反设存在无穷下降链 $\dots \mathrel{E_U} [f_2]_U \mathrel{E_U} [f_1]_U \mathrel{E_U} [f_0]_U$。按 $E_U$ 定义，对每个 $n \in \omega$ 有 $A_n := \{\alpha \lt \kappa : f_{n+1}(\alpha) \in f_n(\alpha)\} \in U$。因为 $\kappa \gt \omega$ 且 $U$ 是 $\kappa$-完备的（特别地 $\sigma$-完备），可数交 $A := \bigcap_{n \in \omega} A_n$ 属于 $U$，故非空！任取 $\alpha_0 \in A$，即得 $V$ 中的无穷下降 $\in$-链 $\dots \in f_2(\alpha_0) \in f_1(\alpha_0) \in f_0(\alpha_0)$，违背基础公理。因此 $(\mathrm{Ult}(V, U), E_U)$ 良基。

**2. 验证 $\operatorname{crit}(j_U) = \kappa$**：记 Mostowski 塌缩同构为 $\pi\colon \mathrm{Ult}(V, U) \xrightarrow{\sim} M$，$j_U(x) = \pi([c_x]_U)$。
- **对所有 $\alpha \lt \kappa$，证 $j_U(\alpha) = \alpha$**：按 $\alpha \lt \kappa$ 归纳。任取 $y \in j_U(\alpha)$，写作 $y = \pi([f]_U)$，则 $[f]_U \mathrel{E_U} [c_\alpha]_U$，即 $\{\xi \lt \kappa : f(\xi) \lt \alpha\} = \bigcup_{\beta \lt \alpha} \{\xi \lt \kappa : f(\xi) = \beta\} \in U$。若对每个 $\beta \lt \alpha$ 该集合都不属于 $U$，则它们的补集交（少于 $\kappa$ 个！）按 $\kappa$-完备性应属于 $U$，矛盾！故存在唯一 $\beta \lt \alpha$ 使 $\{\xi : f(\xi) = \beta\} \in U$，从而 $[f]_U = [c_\beta]_U$，即 $y = j_U(\beta) = \beta$（归纳假设）。因此 $j_U(\alpha) = \{\beta : \beta \lt \alpha\} = \alpha$。
- **证 $j_U(\kappa) \gt \kappa$**：考虑恒等函数 $\mathrm{id}(\xi) = \xi$。对每个 $\alpha \lt \kappa$，集合 $\{\xi \lt \kappa : \xi \le \alpha\}$ 大小 $\lt \kappa$，因 $U$ 为 $\kappa$-完备非主超滤，所有单点集均不在 $U$ 中，故大小 $\lt \kappa$ 的集合均不在 $U$ 中，于是其补集 $\{\xi \lt \kappa : \alpha \lt \xi\} \in U$；同时 $\{\xi \lt \kappa : \xi \lt \kappa\} = \kappa \in U$。由 Łoś 定理立得对一切 $\alpha \lt \kappa$ 有 $\alpha = j_U(\alpha) \lt \pi([\mathrm{id}]_U) \lt j_U(\kappa)$。因此 $\kappa \le \pi([\mathrm{id}]_U) \lt j_U(\kappa)$，故 $\operatorname{crit}(j_U) = \kappa$！

</details>

**3. 完整证明 Scott 定理（1961）：如果存在可测基数，则 $V \ne L$。并说明证明中究竟用到了 $L$ 的哪两条关键性质。**

<details markdown="1">
<summary>点击显示答案</summary>

**证明**：反设 $V = L$ 且存在可测基数。取 $V = L$ 中**最小的**可测基数 $\kappa$，并取其上的 $\kappa$-完备非主超滤 $U$，构造超幂初等嵌入 $j_U\colon V \to M \cong \mathrm{Ult}(V, U)$，满足 $\operatorname{crit}(j_U) = \kappa$（故 $j_U(\kappa) \gt \kappa$）。

1. 因为 $V \models (V = L)$ 且 $j_U$ 是初等嵌入，必有 $M \models (V = L)$，即 $M = L^M$。
2. 因为 $M$ 是包含全体序数的传递 $\mathrm{ZF}$ 模型，由[第 2 章](./02-constructible-universe-l-and-hod.md)中可构造层次的绝对性，有 $L^M = L^V = L = V$。因此 **$M = L$**，即 $j_U\colon L \to L$。
3. 在左边的 $L$ 中，“$\kappa$ 是最小的可测基数”为真；由初等性，在右边的 $M = L$ 中，“$j_U(\kappa)$ 是最小的可测基数”也为真。
4. 同一模型 $L$ 中最小可测基数唯一，故 $j_U(\kappa) = \kappa$，与 $j_U(\kappa) \gt \kappa$ 矛盾！因此 $V \ne L$。

**用到的 $L$ 的两条核心性质**：
- “$V = L$”是一阶集合论语句（从而沿初等嵌入 $j_U$ 保持到 $M$）；
- $L$ 在一切含全体序数的传递 $\mathrm{ZF}$ 模型中绝对不变（$L^M = L$），迫使 $M = L$，从而 $j_U$ 成为自嵌入。

</details>

**4. 在纯 $\mathrm{ZF}$（零使用 $\mathrm{AC}$）下证明：若 $\mu$ 是可测基数且 $\lambda \lt \mu$，则不存在单射 $\mu \hookrightarrow \mathcal{P}(\lambda)$。由此证明：若在某个模型 $N \models \mathrm{ZF}$ 中，后继基数 $\mu = (\lambda^+)^N$ 是可测基数，则对每一个 $\mathrm{ZFC}$ 内模型 $M \subseteq N$ 皆有 $(\lambda^+)^M \lt \mu$。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 零 $\mathrm{AC}$ 证明无单射 $\mu \hookrightarrow \mathcal{P}(\lambda)$**：设 $U$ 是 $\mu$ 上的 $\mu$-完备非主超滤。反设 $\langle A_\xi : \xi \lt \mu\rangle$ 是两两互异的 $\lambda$ 的子集。对每个 $\alpha \lt \lambda$，令 $B_\alpha := \{\xi \lt \mu : \alpha \in A_\xi\}$。因为 $U$ 是超滤，$B_\alpha$ 与 $\mu \setminus B_\alpha$ 恰有一个属于 $U$，故**无需 $\mathrm{AC}$**即可典范定义：若 $B_\alpha \in U$ 则 $C_\alpha := B_\alpha$，否则 $C_\alpha := \mu \setminus B_\alpha$。由于 $\lambda \lt \mu$ 且 $U$ 是 $\mu$-完备的，交集 $C := \bigcap_{\alpha \lt \lambda} C_\alpha \in U$。因 $U$ 非主，单点集均不在 $U$ 中，故 $C$ 必含至少两个不同元素 $\xi_1 \ne \xi_2$。此时对任意 $\alpha \lt \lambda$，

$$\alpha \in A_{\xi_1} \iff \xi_1 \in B_\alpha \iff C_\alpha = B_\alpha \iff \xi_2 \in B_\alpha \iff \alpha \in A_{\xi_2},$$

故 $A_{\xi_1} = A_{\xi_2}$，与单射矛盾！

**2. 推导 $(\lambda^+)^M \lt \mu$**：设 $M \subseteq N$ 是任意满足 $\mathrm{ZFC}$ 的内模型。因为 $M$ 含于 $N$，任何在 $M$ 中能压扁序数的满射也在 $N$ 中，故 $(\lambda^+)^M \le (\lambda^+)^N = \mu$。又因 $M \models \mathrm{ZFC}$，在 $M$ 中 $\mathcal{P}^M(\lambda)$ 可良序化且由康托尔定理满足 $(2^\lambda)^M \ge (\lambda^+)^M$，从而在 $M$（因而也在 $N$）中存在单射

$$\iota\colon (\lambda^+)^M \hookrightarrow \mathcal{P}^M(\lambda) \subseteq \mathcal{P}^N(\lambda).$$

若 $(\lambda^+)^M = \mu$，则 $\iota$ 就是 $N$ 中从 $\mu$ 到 $\mathcal{P}^N(\lambda)$ 的单射，与第一部分（在 $N \models \mathrm{ZF}$ 中成立！）直接矛盾！因此必有 $(\lambda^+)^M \lt \mu$！

</details>

**5. 设非平凡初等嵌入 $j$ 的临界序列为 $\kappa_0 = \operatorname{crit}(j)$、$\kappa_{n+1} = j(\kappa_n)$、$\lambda = \sup_{n \in \omega} \kappa_n$。证明 $j(\lambda) = \lambda$；借助 Kunen 定理在 3 行内证明 $\mathrm{ZFC}$ 否证原伯克利基数；并精准辨析 $I_3$、Reinhardt 与原伯克利基数的本质区别。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 证明 $j(\lambda) = \lambda$**：因为 $\kappa_0 = \operatorname{crit}(j)$ 是不可数基数（由 $\kappa_0$-完备非主超滤的存在性，$\omega \lt \kappa_0$），故 $j(\omega) = \omega$ 且 $j$ 逐点固定每个 $n \in \omega$。由于 $\lambda = \sup\{\kappa_n : n \in \omega\}$，由初等性即得

$$j(\lambda) = \sup\bigl\{j(\kappa_n) : n \in j(\omega)\bigr\} = \sup\bigl\{\kappa_{n+1} : n \in \omega\bigr\} = \lambda.$$

**2. $\mathrm{ZFC}$ 否证原伯克利基数**：反设在 $\mathrm{ZFC}$ 中存在原伯克利基数 $\delta$。取任意不可数正则基数 $\gamma \gt \delta$（例如 $\gamma = \delta^+$），令传递集 $M := V_{\gamma+2} \ni \delta$。由原伯克利定义，存在非平凡初等嵌入 $j\colon V_{\gamma+2} \to V_{\gamma+2}$ 且 $\kappa_0 = \operatorname{crit}(j) \lt \delta \lt \gamma$。因为 $j$ 是 $V_{\gamma+2}$ 到自身的初等嵌入，它必固定最大序数 $\gamma + 1$ 从而固定 $\gamma$；由归纳 $\kappa_n \lt \gamma \implies \kappa_{n+1} = j(\kappa_n) \lt j(\gamma) = \gamma$。因 $\gamma$ 正则不可数（$\operatorname{cf}(\gamma) \gt \omega$），上确界 $\lambda = \sup_{n \in \omega} \kappa_n \lt \gamma$，故 $\lambda + 2 \lt \gamma + 2$。于是限制 $j \upharpoonright V_{\lambda+2}\colon V_{\lambda+2} \to V_{\lambda+2}$ 是非平凡初等嵌入，与 Kunen 不一致性定理直接矛盾！

**3. 精准辨析三者**：
- **$I_3$**：仅要求存在**某一个**极限序数 $\lambda$ 使 $V_\lambda$ 上有非平凡自嵌入 $j\colon V_\lambda \to V_\lambda$；由于缺少 $V_{\lambda+2}$ 层的 $\omega$-Jónsson 函数，它留在 Kunen 铁壁之下，目前认为与 $\mathrm{ZFC}$ 相容。
- **Reinhardt 基数**：要求在扩充语言 $\mathrm{ZF}(j)$ 中存在**单个全域**自嵌入 $j\colon V \to V$；它在 $\mathrm{ZFC}$ 中被 Kunen 定理否证，但全局 $j$ 只把一般 $V_\alpha$ 映到 $V_{j(\alpha)}$，并不要求每个任意传递集 $M$ 都自带自嵌入。
- **原伯克利基数**：纯在一阶语言 $\mathrm{ZF}$ 中表述，要求对**每一个**包含 $\delta$ 的传递集 $M$（无论 $M$ 编码了什么复杂集合或高秩 $V_{\gamma+2}$）都存在 $j\colon M \to M$（$\operatorname{crit}(j) \lt \delta$）；它同样被 $\mathrm{ZFC}$ 否证，且其局部普遍对称性（升级为伯克利基数后）严格超越单个 Reinhardt 基数。

</details>

---

## 8. 参考

- **Akihiro Kanamori**, *The Higher Infinite: Large Cardinals in Set Theory from Their Beginnings*（2nd Edition, Springer, 2003）：大基数理论的百科全书级标准教材，详尽覆盖超滤、超幂、Scott 定理、强/Woodin/超紧/可扩张基数与 Kunen 定理。
- **Thomas Jech**, *Set Theory*（3rd Millennium Edition, Springer, 2003），第 10、17、20、22–24 章：可测基数、初等嵌入、超紧基数与秩到秩公理的系统推导。
- **Kenneth Kunen**, *Elementary Embeddings and Infinitary Combinatorics*, *Journal of Symbolic Logic* 36 (1971), 407–413：证明 $\mathrm{ZFC}$ 排斥 $j\colon V \to V$ 的经典原始论文。
- **Joan Bagaria, Peter Koellner, and W. Hugh Woodin**, *Large Cardinals Beyond Choice*, *Bulletin of Symbolic Logic* 25 (2019), 283–318：系统奠基无选择大基数光谱（Reinhardt、超 Reinhardt、原伯克利与伯克利基数）的前沿纲领性论文。
