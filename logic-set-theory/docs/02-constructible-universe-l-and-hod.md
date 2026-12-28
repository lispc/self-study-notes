# 哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性

> **路线图位置**：数理逻辑与公理集合论 · 第一部分（公理集合论、内模型与力迫法）· 第 2 章
> **前置知识**：[第 1 章 公理集合论 ZFC、序数、基数与选择公理光谱](./01-zfc-ordinals-cardinals-choice.md)；基础一阶逻辑语法与模型论直觉（可参考[数论第 25 章](../../number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md)与[数论第 25s 章](../../number-theory/docs/25s-model-theory-tame-geometry-diophantine.md)）。
> **学习目标**：掌握内模型（inner model）、相对化与 $\Delta_0$ 绝对性，完整证明 **Mostowski 塌缩引理**与 **Lévy 反映定理**（并推出 ZFC 不可有限公理化）；理解哥德尔可构造宇宙 $L = \bigcup_{\alpha\in\mathrm{Ord}} L_\alpha$ 的定义、全局可定义良序 $\lt_L$、绝对性（最小内模型与力迫不变性），并由**凝聚引理（Condensation Lemma）**完整证出 **$L \models \mathrm{GCH}$**，收获 $\operatorname{Con}(\mathrm{ZF}) \implies \operatorname{Con}(\mathrm{ZFC}+\mathrm{GCH})$；最后构造**遗传序数可定义宇宙 $\mathrm{HOD}$**，看清它如何绕过 Tarski 真值不可定义定理并在纯 ZF 下满足 ZFC，同时揭示其非绝对性与**可能算错后继基数 $(\lambda^+)^{\mathrm{HOD}} \lt \lambda^+$** 的深层伏笔。

---

## 1. 一句话总结

**要想证明选择公理（AC）与广义连续统假设（GCH）不与 ZF 矛盾，只需在任意 ZF 宇宙内部削出一座干净的“内模型”：哥德尔把每层任性的幂集 $\mathcal{P}(V_\alpha)$ 缩紧为一阶可定义子集 $\operatorname{Def}(L_\alpha)$，造出最小内模型 $L$ 并借凝聚引理一举锁定 $L \models \mathrm{ZFC}+\mathrm{GCH}$；而把视野放宽到全体“由序数可定义”的集合则得到更丰满的内模型 $\mathrm{HOD}$，它同样自动满足 ZFC，却不再绝对，甚至可能因为看不见外部坍缩双射而算错后继基数。**

---

## 2. 内模型、相对化、绝对性与 Mostowski 塌缩

### 2.1 内模型与相对一致性的逻辑引擎

由哥德尔第二不完备定理，我们不可能在 ZF 内部证明 ZF 自身无矛盾。但我们可以证明**相对一致性（relative consistency）**：形如

$$\operatorname{Con}(\mathrm{ZF}) \implies \operatorname{Con}(\mathrm{ZF} + \psi).$$

具体做法是**内模型法（inner model method）**：在 $\mathrm{ZF}$ 中用一条一阶公式定义一个**内模型（inner model）**——即一个满足以下三条的类 $M$：

**1.** $M$ 是**传递类**（$y \in x \in M \implies y \in M$）；

**2.** $M$ 包含**全部序数**（$\mathrm{Ord} \subseteq M$）；

**3.** $(M, \in)$ 满足 $\mathrm{ZF}$ 的每一条公理（以及目标命题 $\psi$）。

只要 ZF 证明了上述性质，那么任何从 $\mathrm{ZF} + \psi$ 推出的矛盾都可以全部相对化到 $M$ 中，翻译成纯粹在 $\mathrm{ZF}$ 中的矛盾！因此只要 $\mathrm{ZF}$ 无矛盾，$\mathrm{ZF} + \psi$ 就必然无矛盾。

### 2.2 相对化、$\Delta_0$ 公式与绝对性

给定类 $M$ 与集合论公式 $\varphi(x_1, \dots, x_n)$，把 $\varphi$ 中所有量词限制到 $M$ 中（$\forall y$ 改为 $\forall y\in M$，$\exists y$ 改为 $\exists y\in M$），所得公式称为 $\varphi$ 对 $M$ 的**相对化（relativization）**，记作 $\varphi^M(x_1, \dots, x_n)$。

设 $M \subseteq N$ 为两个类（常取 $N = V$）。称公式 $\varphi(x_1, \dots, x_n)$ 在 $M, N$ 之间是**绝对的（absolute）**，如果对任意参数 $a_1, \dots, a_n \in M$，

$$\varphi^M(a_1, \dots, a_n) \iff \varphi^N(a_1, \dots, a_n).$$

哪些公式自动绝对？关键在于**有界量词** $\forall y\in z$ 与 $\exists y\in z$！

**定义（Lévy 层次 $\Delta_0, \Sigma_1, \Pi_1$）**：
- **$\Delta_0$ 公式（有界公式）**：由原子公式 $x \in y$、$x = y$ 仅通过布尔联结词（$\neg, \land, \lor, \to$）与**有界量词** $\forall u\in v$、$\exists u\in v$ 构造出的公式；
- **$\Sigma_1$ 公式**：形如 $\exists y\,\psi(y, \vec{x})$，其中 $\psi$ 为 $\Delta_0$；
- **$\Pi_1$ 公式**：形如 $\forall y\,\psi(y, \vec{x})$，其中 $\psi$ 为 $\Delta_0$。

**定理（$\Delta_0$ 绝对性定理）**：设 $M \subseteq N$ 均为**传递类**。则：

**1.** 每一条 $\Delta_0$ 公式在 $M, N$ 之间**完全绝对**；

**2.** 每一条 $\Sigma_1$ 公式**向上绝对**（对 $\vec{a} \in M$，$\varphi^M(\vec{a}) \implies \varphi^N(\vec{a})$）；

**3.** 每一条 $\Pi_1$ 公式**向下绝对**（对 $\vec{a} \in M$，$\varphi^N(\vec{a}) \implies \varphi^M(\vec{a})$）。

*证明*：对 $\Delta_0$ 公式结构做归纳。原子公式与布尔联结词平凡。关键在有界量词步：设 $\varphi(z, \vec{x})$ 为 $\exists u\in z\,\psi(u, z, \vec{x})$，参数 $a, \vec{b} \in M$。由于 **$M$ 是传递类**，对 $a \in M$ 恰好有 $\{u \in M \colon u \in a\} = \{u \in N \colon u \in a\} = a$！因此

$$(\exists u\in a\,\psi)^M(a,\vec{b}) \iff \exists u\in a\,\psi^M(u,a,\vec{b}) \iff \exists u\in a\,\psi^N(u,a,\vec{b}) \iff (\exists u\in a\,\psi)^N(a,\vec{b}),$$

中间的等价来自归纳假设！$\Sigma_1$ 向上绝对（在 $M$ 中找到的见证 $y \in M$ 自动也是 $N$ 中的见证）与 $\Pi_1$ 向下绝对（对所有 $y \in N$ 成立的性质自动对 $y \in M$ 成立）随即显然。$\square$

实际工作中，必须一眼分清哪些集合论概念是绝对的、哪些**绝不绝对**：

| 集合论概念 / 公式 | Lévy 复杂度 | 传递模型间是否绝对 | 原因与典型现象 |
| :---: | :---: | :---: | :---: |
| $x \subseteq y$、$x = \emptyset$、$x = \{a, b\}$、$x = (a, b)$ | $\Delta_0$ | **完全绝对** | 只涉及已有集合的成员枚举与检查 |
| “$x$ 是传递集”、“$x$ 是序数”、“$x = \omega$” | $\Delta_0$ | **完全绝对** | $\forall y\in x\,\forall z\in y\,(z\in x)$ 全部有界；$\omega$ 是不含更小极限序数的极限序数 |
| “$f$ 是函数”、“$f\colon a \xrightarrow{\sim} b$ 是双射” | $\Delta_0$ | **完全绝对** | 有序对、定义域、值域、单满射量词全受限于 $f, a, b$ |
| “$a$ 可数”（$\exists f\,(f\colon \omega \to a \text{ 满射})$） | $\Sigma_1$ | **仅向上绝对** | $M$ 中可数则 $N$ 中必可数；反之 $N$ 可添新双射把 $M$ 的不可数集变可数！ |
| “$y = \mathcal{P}(x)$”（$\forall z\,(z\subseteq x \to z\in y)$） | $\Pi_1$ | **仅向下绝对** | $\mathcal{P}^M(x) = \mathcal{P}^N(x) \cap M$，$M$ 可能漏掉 $N$ 中的子集！ |
| “$\kappa$ 是基数”（$\forall \alpha\in\kappa\,\forall f\,(f \text{ 非 } \alpha\to\kappa \text{ 双射})$） | $\Pi_1$ | **仅向下绝对** | $N$ 中的基数在 $M$ 中必是基数；但 $M$ 中的基数可能在 $N$ 中被坍缩！ |

### 2.3 Mostowski 塌缩引理

如果手头有一个满足外延性的良基结构（比如通过 Löwenheim–Skolem 抽出的初等子模型 $X \prec L_\lambda$），它通常**不是传递集**（里面会有“洞”）。Mostowski 塌缩引理把所有“洞”一口气填平，把它唯一同构地压成一个传递集！

**定理（Mostowski 塌缩引理）**：设 $E$ 是类 $A$ 上的二元关系，满足三条性质：

**1. 良基（well-founded）**：$A$ 的每个非空子集都有 $E$-极小元；

**2. 集合型（set-like）**：对每个 $a \in A$，其前驱类 $\operatorname{ext}_E(a) := \{b \in A \colon b E a\}$ 是集合；

**3. 外延（extensional）**：对任意 $a, a' \in A$，$\operatorname{ext}_E(a) = \operatorname{ext}_E(a') \implies a = a'$。

则存在**唯一的传递类 $M$**（若 $A$ 为集合则 $M$ 为集合）和**唯一的同构映射** $\pi\colon (A, E) \xrightarrow{\sim} (M, \in)$。

*完整证明*：利用良基且集合型关系上的**良基递归**（证明与超限递归相同），对每个 $a \in A$ 定义

$$\pi(a) := \bigl\{\pi(b) \;\bigm|\; b \in A,\; b E a\bigr\}.$$

令 $M := \operatorname{ran}(\pi) = \{\pi(a) \colon a \in A\}$。

**第一步（$M$ 传递）**：若 $y \in \pi(a) \in M$，由定义必存在 $b \in A$（$b E a$）使 $y = \pi(b) \in M$，故 $M$ 传递。

**第二步（$\pi$ 单射）**：反证。若 $S := \{a \in A \colon \exists a' \in A\,(a' \neq a \land \pi(a) = \pi(a'))\}$ 非空，由 $E$ 良基性（若 $A$ 为真类，先截取包含一个反例的 $E$-传递闭包集合），取 $S$ 的一个 **$E$-极小元 $a$**，并取 $a' \neq a$ 使 $\pi(a) = \pi(a')$。
- 任取 $b E a$：则 $\pi(b) \in \pi(a) = \pi(a')$，故存在 $b' E a'$ 使 $\pi(b) = \pi(b')$。因 $b E a$ 且 $a$ 是 $S$ 的 $E$-极小元，$b \notin S$，迫使 $b = b'$，从而 $b E a'$！
- 反过来，任取 $b' E a'$：则 $\pi(b') \in \pi(a') = \pi(a)$，故存在 $b E a$ 使 $\pi(b') = \pi(b)$；同样由 $b \notin S$ 得 $b = b'$，从而 $b' E a$！

于是 $\operatorname{ext}_E(a) = \operatorname{ext}_E(a')$；由**外延性**得 $a = a'$，矛盾！故 $\pi$ 为单射（从而是 $A \to M$ 双射）。

**第三步（同构性）**：按定义 $b E a \implies \pi(b) \in \pi(a)$；反之若 $\pi(b) \in \pi(a)$，则 $\pi(b) = \pi(c)$ 对某 $c E a$ 成立，由 $\pi$ 单射得 $b = c$，故 $b E a$！

**第四步（唯一性）**：若 $\pi'\colon (A, E) \xrightarrow{\sim} (M', \in)$ 也是到传递类 $M'$ 的同构，反证设 $\{a \in A \colon \pi'(a) \neq \pi(a)\}$ 非空并取 $E$-极小元 $a$。由 $M'$ 传递且 $\pi'$ 是满射同构，对任意 $y$：

$$y \in \pi'(a) \iff y \in M' \land y \in \pi'(a) \iff \exists b \in A\,(b E a \land y = \pi'(b)).$$

对一切 $b E a$，由极小性有 $\pi'(b) = \pi(b)$，因此

$$\pi'(a) = \{\pi'(b) \colon b E a\} = \{\pi(b) \colon b E a\} = \pi(a),$$

矛盾！故 $\pi' = \pi$ 且 $M' = M$。$\square$

**常用推论（传递子集不动点）**：当 $E$ 就是真实的 $\in$ 关系时，若子集 $T \subseteq A$ 本身是传递集，则对所有 $x \in T$ 都有 **$\pi(x) = x$**！（$\in$-归纳：对 $x \in T$，因为 $T$ 传递，$x \subseteq T \subseteq A$，故 $\pi(x) = \{\pi(y) \colon y \in x \cap A\} = \{y \colon y \in x\} = x$。）这条推论将是第 4 节证明 $L \models \mathrm{GCH}$ 的点睛之笔！

### 2.4 Lévy 反映定理与 ZFC 的不可有限公理化

真类宇宙 $V$ 太庞大了，很多时候我们想把某条公式在 $V$ 中的真值“截断”到一个**集合层 $V_\alpha$** 里。**Lévy–Montague 反映定理**告诉我们：对任意**有限条**公式，总能做到！

**定理（Lévy 反映定理）**：对任意有限个集合论公式 $\varphi_1(\vec{x}), \dots, \varphi_n(\vec{x})$，存在一个闭无界（club）的序数类 $C \subseteq \mathrm{Ord}$，使得对每个 $\alpha \in C$、每个 $1 \le i \le n$ 以及任意参数 $\vec{a} \in V_\alpha$，

$$\varphi_i^{V_\alpha}(\vec{a}) \iff \varphi_i(\vec{a}).$$

*证明思路*：先将列表扩充使其对子公式封闭。由 Tarski–Vaught 判别法，只需让 $V_\alpha$ 对列表中每条存在公式 $\exists y\,\psi(y, \vec{x})$ 封闭于见证元即可。对每条这样的 $\psi$ 和每个序数 $\beta$，考虑集合 $V_\beta$ 中所有参数元组 $\vec{a}$：若 $V \models \exists y\,\psi(y, \vec{a})$，记 $r_\psi(\vec{a}) := \min\{\operatorname{rank}(y) \colon \psi(y, \vec{a})\}$，否则记为 $0$。由**替换公理**，定义

$$F_\psi(\beta) := \sup\bigl\{r_\psi(\vec{a}) + 1 \;\bigm|\; \vec{a} \in V_\beta^{k}\bigr\} \in \mathrm{Ord}.$$

令 $F(\beta) := \max\bigl(\{\beta + 1\} \cup \{F_\psi(\beta) \colon \exists y\,\psi \text{ 在列表中}\}\bigr)$。从任意起点 $\alpha_0$ 出发，取 $\alpha_{m+1} := F(\alpha_m)$ 与极限 $\alpha := \sup_{m\lt\omega} \alpha_m$，则对所有 $\vec{a} \in V_\alpha$，必有某个 $m$ 使 $\vec{a} \in V_{\alpha_m}$，于是若存在见证 $y \in V$，最小的见证必落在 $V_{F(\alpha_m)} = V_{\alpha_{m+1}} \subseteq V_\alpha$ 中！显然这类不动点 $\alpha$ 构成闭无界类。$\square$

**震撼推论（ZFC 不可有限公理化）**：假设 $\mathrm{ZFC}$ 无矛盾，则不存在任何有限条 ZFC 定理 $\Phi$ 能推出全部 ZFC 公理！

*证明*：反证，假设单条句子 $\Phi$（有限条公理的合取）与 $\mathrm{ZFC}$ 等价。在 $\mathrm{ZFC}$ 中对 $\Phi$ 应用 Lévy 反映定理，立得存在序数 $\alpha$ 使得 $V_\alpha \models \Phi$——也就是说，$V_\alpha$ 是 $\mathrm{ZFC}$ 的一个**集合模型**！由一阶逻辑可靠性，集合模型的存在立刻让 $\mathrm{ZFC}$ 证明自身无矛盾 $\operatorname{Con}(\mathrm{ZFC})$，直接撞上**哥德尔第二不完备定理**！$\square$

---

## 3. 哥德尔可构造宇宙 $L$ 的构造与 $V = L$

### 3.1 从任意幂集到一阶可定义子集 $\operatorname{Def}(X)$

累积层次 $V_{\alpha+1} = \mathcal{P}(V_\alpha)$ 每步都把 $V_\alpha$ 的**全部**子集一网打尽——无论它们有没有规律、能不能用公式写出来。这种“无限制取幂集”正是连续统大小无法确定、选择公理无法从 ZF 推出的根源。

1938 年，Kurt Gödel 提出了一个极具控制力的替代方案：每一步不再取全部子集，只保留**能用一阶公式带参数从上一层明确定义出来的子集**！

**定义（一阶可定义子集族 $\operatorname{Def}(X)$）**：对任意集合 $X$，定义

$$\operatorname{Def}(X) := \Bigl\{\bigl\{y \in X \;\bigm|\; (X, \in) \models \varphi(y, a_1, \dots, a_n)\bigr\} \;\Bigm|\; \varphi \text{ 为 } \mathcal{L}_\in\text{-公式},\; a_1, \dots, a_n \in X\Bigr\}.$$

（关键检查：这里 $(X, \in) \models \varphi[\vec{a}]$ 是在**集合** $X$ 上定义的满足关系，完全可以用 ZF 内部的有限语法树/哥德尔编码与自然数递归精确定义出来，并不触犯仅针对真类 $V$ 的 Tarski 真值不可定义定理！）

由此用超限递归定义**哥德尔可构造层次（constructible hierarchy）**与**可构造宇宙 $L$**：

$$L_0 := \emptyset, \qquad L_{\alpha+1} := \operatorname{Def}(L_\alpha), \qquad L_\lambda := \bigcup_{\beta\lt\lambda} L_\beta \quad (\lambda \text{ 为极限序数}),$$

$$L := \bigcup_{\alpha \in \mathrm{Ord}} L_\alpha.$$

先核对最基础的结构性质（均由超限归纳立得）：

**1.** 对所有 $\alpha$，$L_\alpha \subseteq V_\alpha$；$L_\alpha$ 是传递集；$\alpha \le \beta \implies L_\alpha \subseteq L_\beta$；$L_\alpha \in L_{\alpha+1}$（用公式 $y = y$ 即可定义出 $L_\alpha$ 自身）。

**2.** $L_\alpha \cap \mathrm{Ord} = \alpha$（特别地 $\mathrm{Ord} \subseteq L$）。

**3.** 有限阶段与 $V$ 完全重合：$L_n = V_n$（对一切 $n \lt \omega$），故 $L_\omega = V_\omega$。但从 $L_{\omega+1}$ 开始分道扬镳：$\mathcal{P}(V_\omega) = V_{\omega+1}$ 不可数，而 $L_{\omega+1} = \operatorname{Def}(L_\omega)$ 只有可数个集合！

**4. 基数控制（极关键！）**：对一切**无限**序数 $\alpha$，恒有

$$\lvert L_\alpha \rvert = \lvert \alpha \rvert.$$

（*归纳验证*：$\alpha = \omega$ 显然；后继步 $\alpha + 1$，可定义子集由“可数个公式 $\varphi$”与“$L_\alpha$ 中有限参数元组 $(a_1, \dots, a_n)$”决定，因此 $\lvert L_{\alpha+1} \rvert \le \aleph_0 \cdot \lvert L_\alpha \rvert^{\lt\omega} = \lvert \alpha \rvert = \lvert \alpha+1 \rvert$，反向由 $\alpha+1 \subseteq L_{\alpha+1}$ 显然；极限步 $\lambda$，$\lvert L_\lambda \rvert = \lvert\bigcup_{\beta\lt\lambda} L_\beta\rvert \le \lvert\lambda\rvert \cdot \lvert\lambda\rvert = \lvert\lambda\rvert$！注意：这里为了在不假定外部 AC 的情况下对无限 $\alpha$ 计算 $\lvert L_\alpha \rvert$，可以直接用下文立刻构造出来的 $L_\alpha$ 上的典范良序 $\lt_\alpha$！）

### 3.2 $L \models \mathrm{ZF}$ 与典范良序 $\lt_L$（$L \models \mathrm{AC}$）

**定理 1（$L$ 是内模型）**：在纯 $\mathrm{ZF}$ 中，可证 $L$ 是满足 $\mathrm{ZF}$ 的内模型。

*证明要点*：外延、基础由 $L$ 传递直接继承；无穷公理因为 $\omega \in L_{\omega+1} \subseteq L$ 成立；配对与并集因为 $a, b \in L_\alpha \implies \{a, b\}, \bigcup a \in \operatorname{Def}(L_\alpha) = L_{\alpha+1}$ 成立。
- **幂集公理**：给定 $x \in L$，集合 $\mathcal{P}^L(x) = \mathcal{P}(x) \cap L$ 是 $V$ 中的集合（用 $V$ 的幂集与分离公理）。对每个 $y \in \mathcal{P}(x) \cap L$，记 $\rho(y) := \min\{\alpha \colon y \in L_\alpha\}$。由 $V$ 中的替换公理，令 $\gamma := \sup\{\rho(y) \colon y \in \mathcal{P}(x) \cap L\} \in \mathrm{Ord}$，则 $\mathcal{P}(x) \cap L \subseteq L_\gamma$。于是 $\mathcal{P}(x) \cap L = \{y \in L_\gamma \colon (L_\gamma, \in) \models y \subseteq x\} \in \operatorname{Def}(L_\gamma) = L_{\gamma+1} \subseteq L$！
- **分离公理**：给定 $x \in L_\alpha$ 与公式 $\varphi(y, \vec{p})$（$\vec{p} \in L_\alpha$），欲证 $A := \{y \in x \colon \varphi^L(y, \vec{p})\} \in L$。对公式 $\varphi$ 在层次 $\{L_\beta\}_{\beta\in\mathrm{Ord}}$ 上应用完全平行于第 2.4 节的**反映定理**，必存在 $\gamma \ge \alpha$ 使得对所有 $y \in L_\gamma$ 都有 $\varphi^L(y, \vec{p}) \iff \varphi^{L_\gamma}(y, \vec{p})$！于是 $A = \{y \in L_\gamma \colon (L_\gamma, \in) \models (y \in x \land \varphi(y, \vec{p}))\} \in \operatorname{Def}(L_\gamma) = L_{\gamma+1} \subseteq L$！
- **替换公理**：给定 $a \in L$ 及 $L$ 中可定义类函数 $F$，先在 $V$ 中用替换公理找一个足够大的 $\gamma$ 盖住所有像 $F(u) \in L_\gamma$（$u \in a$），再用已证的 $L$ 中分离公理从 $L_\gamma$ 中筛出 $\{F(u) \colon u \in a\} \in L$！$\square$

**定理 2（$L$ 上的全局可定义良序 $\lt_L$ 与 $L \models \mathrm{AC}$）**：在纯 ZF 中，可以显式递归定义 $L$ 上的一个良序关系 $\lt_L$，且其对每个 $L_\alpha$ 的限制 $\lt_\alpha$ 都属于 $L$；由此立刻推出 **$L \models \mathrm{AC}$**！

*构造*：对每个公式固定一个自然数哥德尔编码 $\ulcorner\varphi\urcorner \in \omega$。超限递归定义 $L_\alpha$ 上的良序 $\lt_\alpha$：

**1.** $\lt_0 := \emptyset$；在极限序数 $\lambda$ 处，直接取并 $\lt_\lambda := \bigcup_{\beta\lt\lambda} \lt_\beta$（每一步都是**末端扩张**，绝不打乱前面已排好的次序！）。

**2.** 在后继步 $\alpha + 1$：$L_\alpha$ 中的老元素保持 $\lt_\alpha$ 次序，且全部排在 $L_{\alpha+1} \setminus L_\alpha$ 中新元素的前面。对每个新元素 $x \in L_{\alpha+1} \setminus L_\alpha$，它在 $(L_\alpha, \in)$ 中至少有一个定义配方 $(\ulcorner\varphi\urcorner, (a_1, \dots, a_n))$（$a_i \in L_\alpha$）。由于自然数 $\omega$ 良序、且 $(L_\alpha, \lt_\alpha)$ 已良序，所有有限参数元组 $L_\alpha^{\lt\omega}$ 按“先比长度、同长按字典序”也自然良序，因此全体配方 $(\ulcorner\varphi\urcorner, \vec{a})$ 也是良序的！于是每个新元素 $x$ 拥有**唯一的最小定义配方** $\operatorname{code}_\alpha(x)$，规定新元素之间直接按 $\operatorname{code}_\alpha(x)$ 的大小排序！

令 $\lt_L := \bigcup_{\alpha\in\mathrm{Ord}} \lt_\alpha$。因为每步都是末端扩张，$\lt_L$ 良序化了整个 $L$！对任意非空集族 $\mathcal{F} \in L$，取足够大的 $\alpha$ 使 $\bigcup\mathcal{F} \subseteq L_\alpha$；由于递归定义 $\alpha \mapsto (L_\alpha, \lt_\alpha)$ 在 $L$ 内部完全照样进行（见下节绝对性），$\lt_\alpha \in L$，从而选择函数 $A \mapsto \min_{\lt_\alpha}(A)$ 也属于 $L$！故 **$L \models \mathrm{AC}$**。$\square$

### 3.3 $L$ 的绝对性、$V = L$ 与力迫不变性

检查构造 $L$ 所需的全部组件：语法编码与有限序列是 $\Delta_0$ 的；集合上的满足关系 $(X, \in) \models \varphi[\vec{a}]$ 通过“存在有限赋值校验函数”表达为 $\Delta_1^{\mathrm{ZF}}$；因此算子 $X \mapsto \operatorname{Def}(X)$ 以及超限递归 $\alpha \mapsto L_\alpha$ 在**任何**满足 ZF（甚至只满足有限子理论 $T_0 \subseteq \mathrm{ZF}$）的传递模型间都是**完全绝对的**！

**定理 3（$L$ 的绝对性与最小性）**：对任意内模型 $M$（即包含 $\mathrm{Ord}$ 的传递 ZF 模型），对一切序数 $\alpha$ 都有 $(L_\alpha)^M = L_\alpha$，从而

$$L^M = L.$$

这条短短的等式一口气带来三条深刻推论：

**1. $L$ 是最小的内模型**：对任意内模型 $M$，必有 $L = L^M \subseteq M$。

**2. 可构造公理 $V = L$ 成立**：取 $M = L$，立刻得 $L^L = L$！把“每个集合都是可构造的”（$\forall x\,\exists\alpha\,(x \in L_\alpha)$）记作公理 **$V = L$**，则 **$L \models \mathrm{ZFC} + (V = L)$**。

**3. 力迫不变性（预告第 3 章）**：在[第 3 章](./03-forcing-independence-conservativity.md)中，Cohen 力迫法构造一个外扩张传递模型 $M[G] \supseteq M$，且 $M[G]$ 与 $M$ 拥有**完全相同的序数**。由绝对性立刻得

$$L^{M[G]} = L^M.$$

无论你用集合力迫如何狂暴地增广宇宙、改变 $2^{\aleph_0}$ 或坍缩基数，底层的可构造核心 $L$ **纹丝不动**！

---

## 4. 凝聚引理与 $L \models \mathrm{GCH}$

$L \models \mathrm{AC}$ 来自 $L$ 的显式良序；而 **$L \models \mathrm{GCH}$**（对一切无限基数 $\kappa$ 有 $2^\kappa = \kappa^+$）则需要一把威力惊人的结构锁——**哥德尔凝聚引理（Condensation Lemma）**。

### 4.1 凝聚引理的陈述与证明

固定一个足够强但**有限**的公理片段 $T_0 \subseteq \mathrm{ZF}$（包含外延、配对、并集、基础、无穷以及保证 $\alpha \mapsto L_\alpha$ 的递归与绝对性成立的有限条分离/替换实例，例如 Kripke–Platek 集合论加 $\mathrm{BS}$ 的有限片段）。

**定理（哥德尔凝聚引理 / Condensation Lemma）**：设 $\lambda$ 为序数，满足 $L_\lambda \models T_0 + (V = L)$（例如由反映定理得到的任意充分大极限序数 $\lambda$；在 Jensen 的精细结构 $J_\alpha$ 语言中对一切极限 $\lambda$ 无条件成立）。若 $X \prec L_\lambda$ 是 $(L_\lambda, \in)$ 的任意一个**初等子结构**，则 $(X, \in)$ 的 Mostowski 塌缩恰好等于某个 $L_\gamma$（其中 $\gamma \le \lambda$）！

*完整证明*：

**1.** 因为 $X \prec L_\lambda$ 且 $L_\lambda \models \text{外延公理}$，初等等价性保证 $(X, \in)$ 满足外延公理；又 $\in$ 在 $X \subseteq L_\lambda$ 上自动良基且集合型。

**2.** 套用 **Mostowski 塌缩引理**，得到唯一传递集 $M$ 与同构 $\pi\colon (X, \in) \xrightarrow{\sim} (M, \in)$。

**3.** 因为 $M \cong X \prec L_\lambda \models T_0 + (V = L)$，故传递集 $M$ 满足 $T_0 + (V = L)$！

**4.** 记 $\gamma := M \cap \mathrm{Ord}$。因为 $M$ 传递，对每个 $\beta \lt \gamma$ 都有 $\beta \in M$；又 $M \models T_0$，保证公式“$y = L_\beta$”在 $M$ 与 $V$ 之间绝对，从而

$$(L_\beta)^M = L_\beta \qquad (\forall \beta \lt \gamma).$$

**5.** 因为 $M \models V = L$，对每个 $y \in M$ 都存在 $\beta \in M \cap \mathrm{Ord} = \gamma$ 使 $y \in (L_\beta)^M = L_\beta$；反过来 $L_\beta = (L_\beta)^M \subseteq M$。因此

$$M = \bigcup_{\beta\lt\gamma} L_\beta = L_\gamma!$$

（最后，对所有序数 $\alpha \in X$ 易用归纳法证 $\pi(\alpha) \le \alpha$，故 $\gamma = \sup\{\pi(\alpha)+1 \colon \alpha \in X\cap\mathrm{Ord}\} \le \lambda$。）$\square$

**直觉比喻**：如果把 $V_\lambda$ 剪掉一大块再压缩，得到的往往是千疮百孔的畸形传递集；而 $L_\lambda$ 具有惊人的**自相似晶体刚性**——任意初等子结构一经 Mostowski 压缩，竟然严丝合缝地变回更早的一层 $L_\gamma$！

### 4.2 完整证明：$L \models \mathrm{GCH}$

现在我们在 $L$ 内部工作（即假定 $V = L$，且已由第 3.2 节知 ZFC 成立）。任取一个无限基数 $\kappa$。我们的目标是证明一条令人拍案叫绝的包含关系：

$$\mathcal{P}(\kappa) \subseteq L_{\kappa^+}.$$

*证明*：任取一个子集 $a \subseteq \kappa$（即 $a \in \mathcal{P}(\kappa)$）。我们分五步把 $a$ 强行拉进 $L_{\kappa^+}$！

**第一步（反映选大层）**：因为 $V = L$，必有某个阶段包含 $a$ 和 $\kappa$。由 Lévy 反映定理（作用于有限理论 $T_0 + (V = L)$），选取足够大的序数 $\lambda \gt \kappa$，使得

$$a \in L_\lambda \qquad \text{且} \qquad L_\lambda \models T_0 + (V = L).$$

**第二步（向下 Löwenheim–Skolem 取初等包）**：在 $(L_\lambda, \in)$ 中构造包含集合 $\kappa \cup \{a\}$ 的初等子结构 $X \prec L_\lambda$，满足基数控制

$$\kappa \cup \{a\} \subseteq X \prec L_\lambda, \qquad \lvert X \rvert = \lvert \kappa \cup \{a\} \rvert = \kappa.$$

（注：甚至无需外部 AC——直接在每步用典范良序 $\lt_\lambda$ 挑出最小 Skolem 见证，迭代 $\omega$ 步即得精确的 Skolem 包 $X$！）

**第三步（Mostowski 塌缩与凝聚）**：对 $X \prec L_\lambda$ 施行 Mostowski 塌缩 $\pi\colon (X, \in) \xrightarrow{\sim} (M, \in)$。由**凝聚引理**，必存在序数 $\gamma$ 使

$$M = L_\gamma.$$

**第四步（定出 $\gamma$ 的上界）**：因为 $\gamma = L_\gamma \cap \mathrm{Ord} \subseteq L_\gamma$ 且 $\pi$ 是 $X \to L_\gamma$ 的双射，我们有

$$\lvert \gamma \rvert \le \lvert L_\gamma \rvert = \lvert X \rvert = \kappa \implies \gamma \lt \kappa^+!$$

**第五步（证明 $\pi(a) = a$，最关键的一击！）**：观察 $\kappa \subseteq X$ 是一个**传递集**！由第 2.3 节 Mostowski 塌缩的不动点推论（对 $\xi \in \kappa$ 做 $\in$-归纳），

$$\pi(\xi) = \xi \qquad (\forall \xi \in \kappa).$$

现在计算 $\pi(a)$：因为 $a \subseteq \kappa \subseteq X$，按塌缩定义

$$\pi(a) = \{\pi(\xi) \colon \xi \in a \cap X\} = \{\pi(\xi) \colon \xi \in a\} = \{\xi \colon \xi \in a\} = a!$$

因此

$$a = \pi(a) \in L_\gamma \subseteq L_{\kappa^+}!$$

由于 $a \in \mathcal{P}(\kappa)$ 是任意的，我们证明了 $\mathcal{P}(\kappa) \subseteq L_{\kappa^+}$！最后套用第 3.1 节的基数公式 $\lvert L_{\kappa^+} \rvert = \kappa^+$（以及 Cantor 定理 $\kappa^+ \le 2^\kappa$），立刻得出

$$\kappa^+ \le 2^\kappa = \lvert \mathcal{P}(\kappa) \rvert \le \lvert L_{\kappa^+} \rvert = \kappa^+ \implies 2^\kappa = \kappa^+!$$

这就完整证明了 **$L \models \mathrm{GCH}$**！$\square$

### 4.3 相对一致性推论与精细结构展望

合并第 3 节与第 4 节的全部结果，我们就收获了 20 世纪数理逻辑最著名的里程碑之一：

**定理（Gödel 1938/1940）**：

$$\operatorname{Con}(\mathrm{ZF}) \implies \operatorname{Con}(\mathrm{ZFC} + \mathrm{GCH} + V = L).$$

换言之，只要 ZF 本身不矛盾，就**绝不可能**从 ZF 推翻选择公理 AC，也**绝不可能**从 ZFC 推翻连续统假设 CH！二十五年后，Paul Cohen 发明力迫法（[第 3 章](./03-forcing-independence-conservativity.md)）证明了反向的相对一致性 $\operatorname{Con}(\mathrm{ZF}) \implies \operatorname{Con}(\mathrm{ZFC} + \neg\mathrm{CH})$ 与 $\operatorname{Con}(\mathrm{ZF}+\neg\mathrm{AC})$，最终宣告了 AC 与 CH 相对于 ZF/ZFC 的完全独立性。

**向现代内模型论的延伸**：Ronald Jensen 在 1970 年代把 $L_\alpha$ 精炼为由初等算子生成的 **Jensen 精细结构层次 $J_\alpha$**（使凝聚引理对一切极限 $\alpha$ 无条件成立），并由此在 $L$ 中证出一系列强力组合原理，如**钻石原理 $\diamondsuit$**（推出存在 Suslin 树）和**方块原理 $\square_\kappa$**。然而 $L$ 过于“瘦削”——在[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)我们将证明 **Scott 定理**：$V = L$ 排斥可测基数的存在！如何保留 $L$ 的刚性结构却又能容纳大基数，催生了现代内模型纲领（[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)）。

---

## 5. 遗传序数可定义宇宙 $\mathrm{HOD}$ 与后继基数之谜

$L$ 虽然漂亮，却排斥可测基数以上的整个大基数天梯。有没有办法在**任意**一个 ZF 宇宙 $V$ 中，切出一个**既自动满足 ZFC、又足够丰满以至于可以容纳超紧基数**的典范内模型？1946 年哥德尔在普林斯顿双百周年演讲中首次提出这一构想，Myhill 与 Scott（1971）将其严格化为**遗传序数可定义宇宙 $\mathrm{HOD}$**。

### 5.1 绕过 Tarski 不可定义定理：$\mathrm{OD}$ 与 $\mathrm{HOD}$ 的定义

直观上，我们想定义类 $\mathrm{OD}$ 为“全体能在宇宙 $(V, \in)$ 中用一条一阶公式加有限个序数参数唯一定义出来的集合”。

这里有一个致命的逻辑障碍：**Tarski 真值不可定义定理**指出，不存在任何单条集合论公式 $\mathrm{Sat}(\ulcorner\varphi\urcorner, \vec{a})$ 能在 $V$ 中表达整个真类 $(V, \in)$ 的真值！所以上面那句直观描述**不能直接写进 ZF 的公式里**！

破局的钥匙正是第 2.4 节的 **Lévy 反映定理**！把“在 $V$ 中定义”换成“在某个集合层 $V_\alpha$ 中定义”：

**定义（序数可定义类 $\mathrm{OD}$）**：称集合 $x$ 是**序数可定义的（ordinal definable，记作 $x \in \mathrm{OD}$）**，如果存在序数 $\alpha$、公式 $\varphi(v_0, v_1, \dots, v_n)$ 以及序数参数 $\gamma_1, \dots, \gamma_n \lt \alpha$，使得 $x \in V_\alpha$ 且 $x$ 是 $V_\alpha$ 中满足 $\varphi$ 的**唯一**元素：

$$\{y \in V_\alpha \colon (V_\alpha, \in) \models \varphi(y, \gamma_1, \dots, \gamma_n)\} = \{x\}.$$

检查为什么这个“集合截断版”完胜直观定义：
- 因为 $V_\alpha$ 是**集合**，满足关系 $(V_\alpha, \in) \models \varphi[\vec{a}]$ 在 ZF 中完全可定义（单条公式搞定！）；
- 反过来，如果 $x$ 能被某条具体公式 $\psi(v_0, \vec{\gamma})$ 在整个 $V$ 中唯一定义，套用 **Lévy 反映定理**到 $\psi$，必存在足够大的 $\alpha$ 使 $x, \vec{\gamma} \in V_\alpha$ 且 $V_\alpha$ 反映 $\psi$，于是 $x$ 照样在 $V_\alpha$ 中被 $\psi$ 唯一定义！

但 $\mathrm{OD}$ 自身**一般不是传递类**！举个直观例子：实数集 $\mathbb{R}$ 无需任何参数即可定义，所以 $\mathbb{R} \in \mathrm{OD}$；但如果宇宙里存在“对称/脱殊的实数”$r \in \mathbb{R}$（见[第 3 章](./03-forcing-independence-conservativity.md)），$r$ 自身就可能不在 $\mathrm{OD}$ 中！

为了得到传递内模型，必须要求 $x$ 本身及其传递闭包中的每一个祖先成员全都序数可定义：

**定义（遗传序数可定义宇宙 $\mathrm{HOD}$）**：

$$x \in \mathrm{HOD} \iff x \in \mathrm{OD} \;\land\; \operatorname{TC}(x) \subseteq \mathrm{OD}.$$

等价地，$\mathrm{HOD}$ 是包含在 $\mathrm{OD}$ 中的**最大传递类**（递归表述：$x \in \mathrm{HOD} \iff x \in \mathrm{OD} \land x \subseteq \mathrm{HOD}$）。

### 5.2 证明 $\mathrm{HOD} \models \mathrm{ZFC}$（在纯 ZF 中！）

**定理（Myhill–Scott）**：在纯 $\mathrm{ZF}$（无需 AC！）中，可证 $\mathrm{HOD}$ 是包含 $L$ 的内模型，且 **$\mathrm{HOD} \models \mathrm{ZFC}$**！

*证明核心*：

**1. $L \subseteq \mathrm{HOD}$**：对任意 $x \in L$，取最小 $\alpha$ 使 $x \in L_\alpha$，再记 $x$ 在良序 $(L_\alpha, \lt_\alpha)$ 中的序数位置为 $\xi$。由于 $(L_\alpha, \lt_\alpha)$ 仅由序数 $\alpha$ 唯一定义，故 $x$ 仅由序数对 $(\alpha, \xi)$ 唯一定义（取足够大 $V_\beta$ 容纳 $L_\alpha$ 即可），因此 $L \subseteq \mathrm{OD}$。又 $L$ 是传递类，故 $L \subseteq \mathrm{HOD}$！（特别地 $\mathrm{Ord} \subseteq L \subseteq \mathrm{HOD}$。）

**2. $\mathrm{OD}$ 上的典范良序 $\lt_{\mathrm{OD}}$**：对每个 $x \in \mathrm{OD}$，它至少有一个合法的定义元组 $(\alpha, \ulcorner\varphi\urcorner, \gamma_1, \dots, \gamma_n)$（其中 $\gamma_i \lt \alpha$）。由于序数良序、自然数 $\ulcorner\varphi\urcorner$ 良序、有限序数序列按长短与字典序良序，每个 $x \in \mathrm{OD}$ 都拥有**唯一的字典序最小定义元组** $\operatorname{od}(x)$！规定

$$x \lt_{\mathrm{OD}} y \iff \operatorname{od}(x) \lt_{\mathrm{lex}} \operatorname{od}(y),$$

这就给出了整个 $\mathrm{OD}$（从而 $\mathrm{HOD}$）的一个全局可定义良序！

**3. 关键一步——良序的限制落回 $\mathrm{HOD}$**：仅有外部良序还不够，要证 $\mathrm{HOD} \models \mathrm{AC}$，必须证明对每个集合 $a \in \mathrm{HOD}$，限制关系 $W_a := \lt_{\mathrm{OD}} \restriction a$ **本身就属于 $\mathrm{HOD}$**！
- 首先，$W_a \subseteq a \times a$ 的每个成员是有序对 $(x, y)$（$x, y \in a \subseteq \mathrm{HOD}$），有序对可由两元素定义，故 $W_a \subseteq \mathrm{HOD}$。
- 其次，验证 $W_a \in \mathrm{OD}$：因为 $a \in \mathrm{OD}$，$a$ 自身可由某个序数元组 $\vec{\eta}$ 在某 $V_{\alpha_0}$ 中定义；对每个 $x \in a$，其最小定义元组 $\operatorname{od}(x)$ 出现在某个 $V_{\alpha_x}$ 中；由 $V$ 中的**替换公理**取 $\beta := \sup(\{\alpha_0\} \cup \{\alpha_x \colon x \in a\}) + 1$。则在 $V_\beta$ 中，集合 $W_a$ 完全由参数 $(\alpha_0, \vec{\eta}, \beta)$ 一阶唯一定义！因此 $W_a \in \mathrm{OD}$，结合 $W_a \subseteq \mathrm{HOD}$ 立得 **$W_a \in \mathrm{HOD}$**！

这就直接证明了 **$\mathrm{HOD} \models \mathrm{AC}$**（甚至在外部 $V$ 彻底违反 AC 的 $\mathrm{ZF}+\mathrm{AD}$ 宇宙中，$\mathrm{HOD}$ 依然是一个规规矩矩的 ZFC 模型！）。

**4. $\mathrm{HOD} \models \mathrm{ZF}$**：外延、基础、无穷平凡。配对与并集显然保持 $\mathrm{OD}$ 与遗传性。幂集：对 $a \in \mathrm{HOD}$，令 $p := \mathcal{P}(a) \cap \mathrm{HOD}$；由 $a \in \mathrm{OD}$ 及反映定理，存在 $\beta$ 使得 $p$ 中全部元素连同其 $\mathrm{OD}$-见证都落在 $V_\beta$ 中，从而 $p$ 在 $V_{\beta+1}$ 中由定义 $a$ 的序数参数和 $\beta$ 唯一定义，故 $p \in \mathrm{OD}$ 且 $p \subseteq \mathrm{HOD}$，即 $p \in \mathrm{HOD}$！分离与替换公理同样通过用替换公理取足够大的 $V_\beta$ 反映所涉公式，再由序数参数和 $\beta$ 定义出目标子集而立得！$\square$

（顺带记住一条极其好用的等价刻画：**任意序数集合 $A \subseteq \mathrm{Ord}$ 只要属于 $\mathrm{OD}$ 就自动属于 $\mathrm{HOD}$**——因为它的元素全是序数，自动在 $\mathrm{OD}$ 里！反之，一个集合属于 $\mathrm{HOD}$ 当且仅当它的传递闭包同构于某个可由序数集合编码的良基关系，故 $\mathrm{HOD}$ 本质上由所有 $\mathrm{OD}$ 的序数集合完全决定！）

### 5.3 $\mathrm{HOD}$ 的非绝对性与后继基数之谜 $(\lambda^+)^{\mathrm{HOD}}$

尽管 $\mathrm{HOD}$ 与 $L$ 都是纯 ZF 内部可定义的 ZFC 内模型，两者的脾气却截然相反：

| 性质对比 | 哥德尔可构造宇宙 $L$ | 遗传序数可定义宇宙 $\mathrm{HOD}$ |
| :---: | :---: | :---: |
| 构造原料 | 逐层一阶可定义性 $\operatorname{Def}(L_\alpha)$ | 全宇宙累积层 $V_\alpha$ 中的序数可定义性 |
| 绝对性 / 幂等性 | **绝对**：任意内模型 $M$ 有 $L^M = L$；$L^L = L$ | **非绝对**：一般 $\mathrm{HOD}^{\mathrm{HOD}} \subsetneq \mathrm{HOD}$ 可能发生！ |
| 集合力迫下的稳定性 | **完全不变**：$L^{M[G]} = L^M$ | **高度敏感**：可随力迫扩张剧烈变化（弱齐性力迫时 $\mathrm{HOD}^{M[G]} \subseteq M$） |
| 是否自动满足 GCH | **是**（凝聚引理锁定 $L \models \mathrm{GCH}$） | **否**（$\mathrm{HOD}$ 中 $2^{\aleph_0}$ 可以很大，如等于 $\aleph_2$ 等） |
| 容纳大基数的能力 | **极弱**：无任何可测基数（Scott 定理） | **极强**：可与超紧、可扩张等超大基数共存！ |

最耐人寻味的现象，出现在 $\mathrm{HOD}$ 对**后继基数**的计算上！

先证一条对**任何**内模型 $M \subseteq V$ 都成立的普适不等式：

**命题（内模型后继基数上界）**：设 $M \subseteq V$ 是任意内模型，$\lambda$ 是 $V$ 中的无限基数。则

$$(\lambda^+)^M \le (\lambda^+)^V.$$

*证明*：令 $\kappa := (\lambda^+)^V$。回忆第 2.2 节：“$\kappa$ 是基数”是 **$\Pi_1$ 公式**，因此**向下绝对**！既然在更大的宇宙 $V$ 中不存在从任何 $\alpha \lt \kappa$ 到 $\kappa$ 的双射，在更小的内模型 $M \subseteq V$ 中当然更不可能存在这样的双射！因此 $\kappa$ 在 $M$ 中依然是一个基数，且严格大于 $\lambda$。而 $(\lambda^+)^M$ 是 $M$ 中严格大于 $\lambda$ 的**最小**基数，故必有 $(\lambda^+)^M \le \kappa = (\lambda^+)^V$！$\square$

**那么，严格不等号 $(\lambda^+)^{\mathrm{HOD}} \lt (\lambda^+)^V$ 什么时候会发生？**

想象一个严格夹在 $\lambda$ 与 $\lambda^+ = (\lambda^+)^V$ 之间的序数 $\mu$（$\lambda \lt \mu \lt \lambda^+$）。站在外部宇宙 $V$ 的视角，$\mu$ **不是基数**——因为 $V$ 里存在把 $\mu$ 压平到 $\lambda$ 的**坍缩双射** $f\colon \lambda \xrightarrow{\sim} \mu$。

但是，设想宇宙 $V$ 是以某种“完全对称的方式”把 $\mu$ 坍缩掉的：虽然 $V$ 中满地都是双射 $f\colon \lambda \xrightarrow{\sim} \mu$，但**没有任何一个这样的双射是序数可定义的**（它们全都是彼此等价、无法用序数唯一点名的脱殊对象）！那么站在 $\mathrm{HOD}$ 的内部往外看：$\mathrm{HOD}$ 根本看不见任何一张双射 $\lambda \to \mu$，于是 $\mathrm{HOD}$ **坚定地误以为 $\mu$ 依然是个不可逾越的基数**！这就直接导致

$$(\lambda^+)^{\mathrm{HOD}} \le \mu \lt (\lambda^+)^V!$$

这一看似细微的“算错后继基数”现象，正是贯穿整本后续章节的暗线：
- 在[第 3 章](./03-forcing-independence-conservativity.md)中，我们将用**弱齐性坍缩力迫**具体实现 $\mathrm{HOD}^{M[G]} \subseteq M$，亲手制造出 $(\omega_1)^{\mathrm{HOD}} \lt \omega_1$ 的显式例子；
- 在[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)中，Woodin 的 **$\mathrm{HOD}$ 二分定理（HOD Dichotomy Theorem）**将揭示一个石破天惊的刚性法则：在存在可扩张基数 $\delta$ 的宇宙里，$\mathrm{HOD}$ 不可能“半近不远”——要么 $\mathrm{HOD}$ 离 $V$ 极近，对一切奇异基数 $\lambda \gt \delta$ 精确算对 $(\lambda^+)^{\mathrm{HOD}} = \lambda^+$；要么 $\mathrm{HOD}$ 离 $V$ 极远，所有大于 $\delta$ 的正则基数在 $\mathrm{HOD}$ 里竟然全是可测基数，从而必然大面积算错 $(\lambda^+)^{\mathrm{HOD}} \lt \lambda^+$！

---

## 6. 小结

- **绝对性、塌缩与反映**：传递模型间 $\Delta_0$ 完全绝对、$\Sigma_1$ 向上绝对、$\Pi_1$ 向下绝对（基数与幂集均非完全绝对）；Mostowski 塌缩把任意良基集合型外延结构唯一压缩为传递集且保持传递子集逐点不动；Lévy 反映定理将有限条公式的真值截断到 club 多个 $V_\alpha$ 中，直接推出 ZFC 不可有限公理化。
- **可构造宇宙 $L$**：由 $L_{\alpha+1} = \operatorname{Def}(L_\alpha)$ 生成，$L$ 是最小内模型（$L^M = L$，力迫不变），自带典范全局良序 $\lt_L$ 故 $L \models \mathrm{ZFC} + (V=L)$。
- **凝聚引理与 $L \models \mathrm{GCH}$**：任意初等子结构 $X \prec L_\lambda$ 塌缩为某个 $L_\gamma$；对任意 $a \subseteq \kappa$ 取含 $\kappa \cup \{a\}$ 的基数 $\kappa$ 初等包，塌缩后 $\pi$ 固定 $\kappa$ 故 $\pi(a) = a \in L_\gamma \subseteq L_{\kappa^+}$，证得 $\mathcal{P}(\kappa) \cap L \subseteq L_{\kappa^+}$ 与 $L \models \mathrm{GCH}$，完成 $\operatorname{Con}(\mathrm{ZF}) \implies \operatorname{Con}(\mathrm{ZFC}+\mathrm{GCH})$。
- **遗传序数可定义宇宙 $\mathrm{HOD}$**：借 Lévy 反映用 $V_\alpha$ 绕过 Tarski 真值不可定义定理定义 $\mathrm{OD}$ 与 $\mathrm{HOD}$；典范良序限制到每个 $a \in \mathrm{HOD}$ 仍落回 $\mathrm{HOD}$，故纯 ZF 即可证 $\mathrm{HOD} \models \mathrm{ZFC}$。但 $\mathrm{HOD}$ 非绝对、对力迫敏感，且可能因缺失坍缩双射而算错后继基数 $(\lambda^+)^{\mathrm{HOD}} \lt \lambda^+$。

下一章（[第 3 章 力迫法：脱殊扩张、CH 独立性与二阶算术保守性](./03-forcing-independence-conservativity.md)）将反转方向：不再往内削减宇宙，而是用 Cohen 力迫法往外生长脱殊扩张 $M[G]$！

---

## 7. 自检问题

**1.** 完整证明 Mostowski 塌缩引理中的**单射性**与**唯一性**，并证明推论：当 $E$ 就是 $\in$ 且 $T \subseteq A$ 为传递集时，对所有 $x \in T$ 恒有 $\pi(x) = x$。

<details markdown="1">
<summary>点击显示答案</summary>

回顾塌缩递归定义：$\pi(a) := \{\pi(b) \colon b \in A,\, b E a\}$。

**单射性证明**：反证。设 $S := \{a \in A \colon \exists a' \in A\,(a' \neq a \land \pi(a) = \pi(a'))\}$ 非空。由 $E$ 良基性，取 $S$ 的 $E$-极小元 $a$，并取 $a' \neq a$ 满足 $\pi(a) = \pi(a')$。
- 若 $b E a$，则 $\pi(b) \in \pi(a) = \pi(a')$，故存在 $b' E a'$ 使 $\pi(b) = \pi(b')$。因 $b E a$ 且 $a$ 是 $S$ 中极小元，故 $b \notin S$，迫使 $b = b'$，因此 $b E a'$。
- 若 $b' E a'$，则 $\pi(b') \in \pi(a') = \pi(a)$，故存在 $b E a$ 使 $\pi(b') = \pi(b)$；同理由 $b \notin S$ 得 $b = b'$，因此 $b' E a$。

综上 $\operatorname{ext}_E(a) = \operatorname{ext}_E(a')$。由 $E$ 的**外延性**得 $a = a'$，与 $a' \neq a$ 矛盾！

**唯一性证明**：设 $\pi'\colon (A, E) \xrightarrow{\sim} (M', \in)$ 是另一个到传递类 $M'$ 的同构。反证设 $D := \{a \in A \colon \pi'(a) \neq \pi(a)\}$ 非空，取其 $E$-极小元 $a$。由于 $M'$ 传递，$\pi'(a) \subseteq M' = \operatorname{ran}(\pi')$；再由 $\pi'$ 是同构，$y \in \pi'(a) \iff \exists b \in A\,(b E a \land y = \pi'(b))$。对一切 $b E a$，因 $a$ 是 $D$ 中极小元，有 $\pi'(b) = \pi(b)$。从而

$$\pi'(a) = \{\pi'(b) \colon b E a\} = \{\pi(b) \colon b E a\} = \pi(a),$$

矛盾！故 $\pi' = \pi$ 且 $M' = \operatorname{ran}(\pi') = \operatorname{ran}(\pi) = M$。

**传递子集不动点推论**：对 $x \in T$ 做 $\in$-归纳。假设对所有 $y \in x$（因 $T$ 传递且 $x \in T$，必有 $y \in T$）已证 $\pi(y) = y$。由于 $T \subseteq A$，有 $x \cap A = x$，于是

$$\pi(x) = \{\pi(y) \colon y \in x \cap A\} = \{\pi(y) \colon y \in x\} = \{y \colon y \in x\} = x.$$

证毕。

</details>

**2.** 严格写出“$x$ 是序数”的 $\Delta_0$ 表达式（证明其在传递模型间完全绝对），以及“$\kappa$ 是基数”的 $\Pi_1$ 表达式（说明为什么它只向下绝对而不向上绝对）。

<details markdown="1">
<summary>点击显示答案</summary>

**“$x$ 是序数”是 $\Delta_0$**：
在基础公理下，$x$ 是序数当且仅当“$x$ 是传递集，且 $x$ 的每个元素也是传递集”（或等价地，$x$ 是传递集且 $\in$ 在 $x$ 上严格全序——反自反、传递、三歧性均只需有界量词！）。写出显式 $\Delta_0$ 公式：

$$\operatorname{Ord}(x) \;\equiv\; \bigl(\forall y\in x\,\forall z\in y\,(z\in x)\bigr) \;\land\; \bigl(\forall y\in x\,\forall u\in y\,\forall v\in u\,(v\in y)\bigr).$$

这里所有量词（$\forall y\in x, \forall z\in y, \forall u\in y, \forall v\in u$）都是**有界量词**！因此 $\operatorname{Ord}(x)$ 是严格的 $\Delta_0$ 公式，由 $\Delta_0$ 绝对性定理在任意两个传递模型 $M \subseteq N$ 间完全绝对。

**“$\kappa$ 是基数”是 $\Pi_1$ 且仅向下绝对**：
$\kappa$ 是基数意味着 $\kappa$ 是序数，且不存在任何小于 $\kappa$ 的序数 $\alpha$ 以及双射 $f\colon \alpha \xrightarrow{\sim} \kappa$：

$$\operatorname{Card}(\kappa) \;\equiv\; \operatorname{Ord}(\kappa) \;\land\; \forall f\,\Bigl(\neg\bigl(\exists \alpha\in\kappa\,\operatorname{Bij}(f, \alpha, \kappa)\bigr)\Bigr).$$

先检验 $\operatorname{Bij}(f, \alpha, \kappa)$（“$f$ 是从 $\alpha$ 到 $\kappa$ 的双射”）是 $\Delta_0$ 的：有序对 $p = (u, v) = \{\{u\},\{u,v\}\}$ 只需在 $p$ 与元素内做有界检验；“$f$ 是关系”、“每 $u\in\alpha$ 存在唯一 $v\in\kappa$ 使 $(u,v)\in f$”、“每 $v\in\kappa$ 存在唯一 $u\in\alpha$ 使 $(u,v)\in f$”全部只用限定在 $f, \alpha, \kappa$ 内的有界量词！因此括号内部是 $\Delta_0$ 的，最外层只有一个**无界全称量词** $\forall f$，故 $\operatorname{Card}(\kappa)$ 是 $\Pi_1$ 公式！

**为何只向下绝对而不向上绝对**：
- 向下绝对：若较大模型 $N$ 中根本找不到把 $\alpha \lt \kappa$ 双射到 $\kappa$ 的函数 $f$，较小模型 $M \subseteq N$ 中自然更找不到，故 $N \models \operatorname{Card}(\kappa) \implies M \models \operatorname{Card}(\kappa)$。
- 不向上绝对：较小模型 $M$ 中可能缺少所有把 $\omega$ 双射到 $\omega_1^M$ 的函数，于是 $M$ 认为 $\omega_1^M$ 是不可数基数；但外扩张 $N \supseteq M$（例如可数传递模型 $M$ 嵌进 $V$，或第 3 章的坍缩力迫扩张 $M[G]$）可以包含一个新双射 $f\colon \omega \xrightarrow{\sim} \omega_1^M$，从而在 $N$ 中 $\omega_1^M$ 不再是基数！

</details>

**3.** 把第 4.2 节的凝聚引理论证特化到 $\kappa = \omega$，一步不漏地证明 $\mathcal{P}(\omega) \cap L \subseteq L_{\omega_1^L}$，并由此推导出 $L \models \mathrm{CH}$。

<details markdown="1">
<summary>点击显示答案</summary>

在 $L$ 内部工作（即假定 $V = L$，此时 $\omega_1 = \omega_1^L$）。任取实数（即自然数子集）$a \subseteq \omega$。

1. **取反映层**：由 Lévy 反映定理，选足够大的序数 $\lambda \gt \omega$ 使 $a \in L_\lambda$ 且 $L_\lambda \models T_0 + (V = L)$。
2. **取可数初等子结构**：利用 $L_\lambda$ 上的典范良序 $\lt_\lambda$ 构造包含 $\omega \cup \{a\}$ 的最小 Skolem 包 $X \prec L_\lambda$（从 $X_0 = \omega \cup \{a\}$ 出发，对每个带 $X_n$ 参数的存在公式添进 $\lt_\lambda$-最小见证得 $X_{n+1}$，取 $X = \bigcup_{n\lt\omega} X_n$）。因为公式集可数且每步至多添可数个见证，故 $X$ 是**可数集**（$\lvert X \rvert = \aleph_0$）。
3. **Mostowski 塌缩与凝聚**：令 $\pi\colon (X, \in) \xrightarrow{\sim} (M, \in)$ 为 Mostowski 塌缩。因为 $M \cong X \prec L_\lambda \models T_0 + (V = L)$，凝聚引理给出 $M = L_\gamma$，其中 $\gamma = M \cap \mathrm{Ord}$。
4. **$\gamma$ 必为可数序数**：由于 $\gamma \subseteq L_\gamma$ 且 $\lvert L_\gamma \rvert = \lvert X \rvert = \aleph_0$，序数 $\gamma$ 至多可数，因此 $\gamma \lt \omega_1$！
5. **$\pi$ 逐点固定 $\omega$ 与 $a$**：因为 $\omega \subseteq X$ 是传递集，对 $n \in \omega$ 归纳得 $\pi(n) = n$。再因 $a \subseteq \omega \subseteq X$，有

$$\pi(a) = \{\pi(n) \colon n \in a \cap X\} = \{n \colon n \in a\} = a.$$

于是 $a = \pi(a) \in L_\gamma \subseteq L_{\omega_1}$！

因 $a \subseteq \omega$ 任意，证得 $\mathcal{P}(\omega) \subseteq L_{\omega_1}$（站在外部 $V$ 看，即 $\mathcal{P}(\omega) \cap L \subseteq L_{\omega_1^L}$）。再由 $\lvert L_{\omega_1} \rvert = \aleph_1$（每层 $L_\alpha$ 对可数 $\alpha \lt \omega_1$ 均至多可数，故 $L_{\omega_1} = \bigcup_{\alpha\lt\omega_1} L_\alpha$ 的基数至多为 $\aleph_1 \cdot \aleph_0 = \aleph_1$），结合 Cantor 定理得

$$\aleph_1 \le 2^{\aleph_0} = \lvert \mathcal{P}(\omega) \rvert \le \lvert L_{\omega_1} \rvert = \aleph_1 \implies 2^{\aleph_0} = \aleph_1,$$

即 $L \models \mathrm{CH}$！

</details>

**4.** 为什么“$x$ 在 $(V, \in)$ 中可用序数参数一阶定义”不能直接写为一条 ZF 公式？Lévy 反映定理如何化解这一困难？再仔细解释为何在纯 ZF 下对任意 $a \in \mathrm{HOD}$，良序限制 $\lt_{\mathrm{OD}} \restriction a$ 本身也属于 $\mathrm{HOD}$。

<details markdown="1">
<summary>点击显示答案</summary>

**为何直观定义触犯 Tarski 定理**：
要把“存在某条公式 $\varphi$ 与序数 $\vec{\gamma}$ 使得 $V \models \forall y\,(\varphi(y, \vec{\gamma}) \leftrightarrow y = x)$”写成单条 ZF 公式，必须在 ZF 语言内部对公式哥德尔号 $\ulcorner\varphi\urcorner$ 量化，这等价于要求存在一条能在全宇宙 $V$ 中判定任意公式真假的真值谓词 $\mathrm{Tr}(\ulcorner\varphi\urcorner, \vec{p})$。但由 Tarski 真值不可定义定理（说谎者悖论的对角化），任何包含基本算术的一致一阶理论都无法定义自身的真值谓词！

**Lévy 反映定理的化解之道**：
虽然真类 $(V, \in)$ 的满足关系不可定义，但对任何**集合** $V_\alpha$，集合结构 $(V_\alpha, \in)$ 的满足关系 $(V_\alpha, \in) \models \varphi[\vec{p}]$ 可以通过有限赋值函数完全在 ZF 内定义（属于 $\Delta_1^{\mathrm{ZF}}$）！因此把定义改写为：

$$x \in \mathrm{OD} \iff \exists \alpha \in \mathrm{Ord}\,\exists \ulcorner\varphi\urcorner\in\omega\,\exists \vec{\gamma}\in\alpha^{\lt\omega}\,\Bigl(\{y\in V_\alpha \colon (V_\alpha,\in)\models\varphi(y,\vec{\gamma})\} = \{x\}\Bigr).$$

反过来，对任何具体的一条公式 $\psi(y, \vec{\gamma})$，只要它在 $V$ 中唯一定义 $x$，Lévy 反映定理就保证存在某个 $\alpha$ 使 $V_\alpha$ 反映 $\psi$ 并含 $x, \vec{\gamma}$，因此新定义没有漏掉任何能在 $V$ 中用具体公式加序数定义的集合！

**为何 $W_a := \lt_{\mathrm{OD}} \restriction a \in \mathrm{HOD}$（纯 ZF！）**：
设 $a \in \mathrm{HOD}$。
1. **遗传性（$W_a \subseteq \mathrm{HOD}$）**：$W_a$ 的每个元素是 Kuratowski 有序对 $(x, y) = \{\{x\}, \{x, y\}\}$，其中 $x, y \in a$。因 $a \in \mathrm{HOD}$ 且 $\mathrm{HOD}$ 传递，故 $x, y \in \mathrm{HOD}$，从而 $\{x\}, \{x, y\}, (x, y) \in \mathrm{HOD}$，即 $W_a \subseteq \mathrm{HOD}$。
2. **序数可定义性（$W_a \in \mathrm{OD}$）**：因为 $a \in \mathrm{OD}$，存在固定元组 $(\alpha_0, \ulcorner\psi\urcorner, \vec{\eta})$ 在 $V_{\alpha_0}$ 中唯一定义 $a$。对每个 $x \in a$，由于 $x \in \mathrm{OD}$，存在最小的阶段序数 $\alpha(x)$ 使 $x$ 在 $V_{\alpha(x)}$ 中序数可定义。利用 $V$ 中的**替换公理**（无需 AC，因为 $\alpha(x)$ 是最小序数，函数 $x \mapsto \alpha(x)$ 唯一确定！），令

$$\beta := \max\Bigl(\alpha_0,\; \sup_{x\in a} \alpha(x)\Bigr) + 3.$$

在集合 $V_\beta$ 中，集合 $a$、$a \times a$ 以及每个 $x \in a$ 的最小 $\mathrm{OD}$-定义元组 $\operatorname{od}(x)$（因为 $\alpha(x) \lt \beta$，所有检验均在 $V_{\alpha(x)} \in V_\beta$ 内进行！）全都内部可见！因此 $W_a$ 就是在 $V_\beta$ 中由序数参数 $(\alpha_0, \vec{\eta}, \beta)$ 与公式 $\psi$ 唯一定义的集合！故 $W_a \in \mathrm{OD}$，合并 1 得 $W_a \in \mathrm{HOD}$！

</details>

**5.** 证明：对任意内模型 $M \subseteq V$ 与任意无限基数 $\lambda$，恒有 $(\lambda^+)^M \le (\lambda^+)^V$；并说明当取 $M = \mathrm{HOD}$ 时，什么机制会导致严格不等号 $(\lambda^+)^{\mathrm{HOD}} \lt (\lambda^+)^V$ 成立。

<details markdown="1">
<summary>点击显示答案</summary>

**不等式 $(\lambda^+)^M \le (\lambda^+)^V$ 的证明**：
记 $\kappa := (\lambda^+)^V$。因为 $M$ 是内模型，$\mathrm{Ord} \subseteq M$，故 $\lambda, \kappa \in M$ 且 $\lambda \lt \kappa$。

由题 2，“$\kappa$ 是基数”是 $\Pi_1$ 公式，在传递模型 $M \subseteq V$ 间**向下绝对**。因为 $V \models \text{“}\kappa\text{ 是基数”}$，立刻推出 $M \models \text{“}\kappa\text{ 是基数”}$。具体验证更直接：若 $M$ 中存在序数 $\alpha \lt \kappa$ 与双射 $f\colon \alpha \xrightarrow{\sim} \kappa$，由于 $M \subseteq V$ 且“是双射”为 $\Delta_0$ 绝对，同一个 $f$ 也在 $V$ 中是从 $\alpha$ 到 $\kappa$ 的双射，与 $\kappa$ 是 $V$ 的基数矛盾！

既然 $\kappa$ 是 $M$ 中严格大于 $\lambda$ 的一个基数，而 $(\lambda^+)^M$ 是 $M$ 中严格大于 $\lambda$ 的**最小**基数，立刻得到

$$(\lambda^+)^M \le \kappa = (\lambda^+)^V.$$

**严格不等号 $(\lambda^+)^{\mathrm{HOD}} \lt (\lambda^+)^V$ 发生的机制**：
记 $\mu := (\lambda^+)^{\mathrm{HOD}}$。严格不等号 $\mu \lt (\lambda^+)^V$ 意味着：
- **在外部宇宙 $V$ 中**：$\mu$ 的基数仅为 $\lambda$，即 $V$ 中存在把 $\mu$ 坍缩成 $\lambda$ 的双射 $f\colon \lambda \xrightarrow{\sim} \mu$；
- **但在 $\mathrm{HOD}$ 内部**：**没有任何一个**这样的坍缩双射 $f$ 属于 $\mathrm{HOD}$！换言之，所有能把 $\mu$ 与 $\lambda$ 一一对应的双射在 $V$ 中都“不可由序数参数唯一定义”（例如它们全部是由对称/弱齐性的力迫脱殊滤子生成的，彼此在宇宙自同构下不可区分，见[第 3 章](./03-forcing-independence-conservativity.md)）。

于是 $\mathrm{HOD}$ 看不见 $V$ 中的坍缩见证，从而把一个在 $V$ 中只有大小 $\lambda$ 的序数 $\mu$ 错认成了后继基数 $(\lambda^+)^{\mathrm{HOD}}$！

</details>

---

## 8. 参考

1. **K. Gödel**, *The Consistency of the Axiom of Choice and of the Generalized Continuum-Hypothesis with the Axioms of Set Theory* (Annals of Mathematics Studies, No. 3, Princeton University Press, 1940) — 可构造宇宙 $L$ 的原始经典专著.
2. **K. Kunen**, *Set Theory* (College Publications, 2011) — Ch. II（绝对性、Mostowski 塌缩、反映定理与 $L$、凝聚引理与 $L \models \mathrm{GCH}$）.
3. **T. Jech**, *Set Theory* (The Third Millennium Edition, Springer, 2003) — Ch. 12（模型与反映）、Ch. 13（可构造集 $L$、$\mathrm{OD}$ 与 $\mathrm{HOD}$）.
4. **K. J. Devlin**, *Constructibility* (Perspectives in Mathematical Logic, Springer, 1984) — $L$ 与 Jensen 精细结构 $J_\alpha$ 的系统专著.
5. **J. Myhill and D. Scott**, *Ordinal definability*, in *Axiomatic Set Theory* (Proc. Sympos. Pure Math., Vol. XIII, Part I, AMS, 1971), 271–278 — $\mathrm{OD}$ 与 $\mathrm{HOD}$ 的奠基论文.
