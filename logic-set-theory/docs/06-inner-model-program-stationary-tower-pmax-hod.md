# 现代内模型前沿导览：平稳塔、弱扩张模型、HOD 二分与 $\mathbb{P}_{\max}$

> **路线图位置**：数理逻辑与公理集合论 · 第二部分（大基数、决定性与现代内模型前沿）· 第 6 章
> **前置知识**：[第 2 章 哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性](./02-constructible-universe-l-and-hod.md)、[第 3 章 力迫法：脱殊扩张、CH 独立性与二阶算术保守性](./03-forcing-independence-conservativity.md)、[第 4 章 超滤、初等嵌入与大基数天梯](./04-ultrafilters-elementary-embeddings-large-cardinals.md)、[第 5 章 无限博弈、决定性公理（AD）与描述集合论](./05-infinite-games-determinacy-descriptive-set-theory.md)。
> **学习目标**：理解经典内模型计划为何在**超紧基数**处遭遇“超紧屏障”，掌握 Woodin 的**弱扩张模型（weak extender model）**定义及其跨越超紧门槛后的**大基数普适吸收定理**；掌握 Jech 推广的平稳集概念、Woodin 的**可数平稳塔力迫 $\mathbb{Q}_{\lt\delta}$**（及完整平稳塔 $\mathbb{P}_{\lt\delta}$）如何直接诱导出**脱殊超幂嵌入** $j_G \colon V \to M_G \subseteq V[G]$，理解 Woodin 基数如何保证良基性与脱殊不变性；精通 **Woodin 的 $\mathrm{HOD}$ 二分定理**（接近支 vs 远离支），清晰区分 **$\mathrm{HOD}$ 假设**与 **$\mathrm{HOD}$ 猜想**，了解 **Ultimate-$L$ 纲领**与当前（2026 年）关于脱殊不变无选择典范内模型的前沿争论；彻底看懂从决定性内模型 $L(\mathbb{R}) \models \mathrm{AD}$ 出发的**双向分岔**——向内走入 $\mathrm{HOD}^{L(\mathbb{R})} \models \mathrm{ZFC} + \mathrm{GCH}$、向外经 Woodin 的 **$\mathbb{P}_{\max}$ 力迫与公理 $(*)$** 得到 $2^{\aleph_0} = \aleph_2$，并用可数闭坍缩力迫 $\mathrm{Coll}(\omega_1, \omega_2)$ 揭示 $\mathrm{CH}$ 在现代集合论哲学中的深层含义。

---

## 1. 一句话总结

**Cohen 力迫法（[第 3 章](./03-forcing-independence-conservativity.md)）让 $\mathrm{ZFC}$ 分裂成无数互不兼容的数学宇宙，而现代集合论近四十年的核心主线，就是沿着三条相互交织的大动脉重建秩序：一是内模型计划，借助 Woodin 的弱扩张模型试图翻越“超紧屏障”，一劳永逸地吸收全部大基数并逼近 Ultimate-$L$；二是平稳塔力迫 $\mathbb{P}_{\lt\delta}$，它把大基数与力迫法熔为一炉，用脱殊超幂嵌入 $j_G \colon V \to M_G$ 开辟了超越“逐层可定义”的脱殊不变性新范式；三是 $\mathrm{HOD}$ 二分定理与从 $L(\mathbb{R}) \models \mathrm{AD}$ 出发的双向分岔——向内收缩至 $\mathrm{HOD}^{L(\mathbb{R})}$ 得 $\mathrm{CH}$，向外经 $\mathbb{P}_{\max}$ 与公理 $(*)$ 得 $2^{\aleph_0} = \aleph_2$，构成了当代数学基础最激动人心的思想交锋。**

---

## 2. 从 $L$ 到内模型计划：如何跨越超紧门槛？

### 2.1 经典内模型计划与“超紧屏障”

在[第 2 章](./02-constructible-universe-l-and-hod.md)中，Gödel 的可构造宇宙 $L$ 展现了令人沉醉的刚性：在 $V = L$ 下，$\mathrm{ZFC} + \mathrm{GCH}$、钻石原理 $\diamondsuit$、精细结构全部自动成立，连续统假设迎刃而解。然而[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的 **Scott 定理**泼了一盆冷水：$V = L$ 排斥一切可测基数！为了既保留 $L$ 式的典范精细结构、又容纳高阶大基数，集合论学家启动了长达半个世纪的**内模型计划（Inner Model Program）**：

1. **单个可测基数（Silver, Kunen, 1970）**：把一个正规超滤 $U$ 直接作为谓词塞进构造层级，得到相对可构造宇宙 $L[U]$。它仍是典范的、满足 $\mathrm{ZFC} + \mathrm{GCH}$，且在超幂迭代意义下本质唯一。
2. **多个可测基数与强基数（Mitchell, Dodd–Jensen, 1970s–1980s）**：引入相容测度序列与**核心模型（core model）$K$**，把精细结构推上强基数。
3. **扩张子模型与 Woodin 基数（Martin–Steel, Mitchell–Steel, 1994）**：用编码了整族局部初等嵌入的**扩张子序列 $\vec{E}$** 取代单个超滤，构造精细结构内模型 $L[\vec{E}]$，成功攀登到 **Woodin 基数**乃至 Woodin 基数的 Woodin 极限！

然而，当内模型计划试图继续向上攀登、去容纳一颗**超紧基数（supercompact cardinal）**时，却遭遇了著名的**超紧屏障（Supercompact Barrier）**：自下而上拼装 $L[\vec{E}]$ 依赖“小模型（mice）的可迭代性与比较引理”，而超紧基数要求对任意大的 $\lambda$ 都存在 $\lambda$-闭的初等嵌入 $j \colon V \to M$，其迭代树在超紧层级出现了极其狂野的分支与重叠，使传统的“自底向上”精细构造举步维艰。

### 2.2 弱扩张模型（Weak Extender Model）与 Woodin 的大基数普适性定理

面对超紧屏障，W. Hugh Woodin 转换了思路：**先不管如何自底向上造出这个内模型，不妨先问——如果宇宙 $V$ 中存在一个能以“良相容方式”容纳超紧基数 $\delta$ 的内模型 $M$，它必然自动具备哪些惊人性质？**

回顾[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)：$\delta$ 是超紧基数，意味着对每一个基数 $\lambda \ge \delta$，在 $\mathcal{P}_\delta(\lambda) = \{\sigma \subseteq \lambda : \lvert\sigma\rvert \lt \delta\}$ 上都存在一个正规细 $\delta$-完备超滤 $U$。

**定义 2.1（$\delta$ 超紧的弱扩张模型，Woodin）**：设 $M$ 是 $\mathrm{ZFC}$ 的一个内模型，$\delta$ 在 $V$ 中是超紧基数。称 $M$ 是**$\delta$ 超紧的弱扩张模型（weak extender model for $\delta$ supercompact）**，如果对每一个基数 $\lambda \ge \delta$，在 $V$ 中都存在 $\mathcal{P}_\delta(\lambda)$ 上的正规细 $\delta$-完备超滤 $U$，使得以下两条**相容性条件**同时成立：

**1. 归属相容性（测度为 1 的支撑）**：

$$M \cap \mathcal{P}_\delta(\lambda) \in U;$$

**2. 内化相容性（迹落在 $M$ 内）**：

$$U \cap M \in M.$$

这两条极其简练的条件蕴含着强大的几何机制：

- **条件 1 的含义**：考虑超幂嵌入 $j_U \colon V \to N_U \cong \mathrm{Ult}(V, U)$。因为 $U$ 是正规细超滤，恒等函数 $\mathrm{id} \colon \mathcal{P}_\delta(\lambda) \to \mathcal{P}_\delta(\lambda)$ 在超幂中代表的正是逐点像集合 $[\mathrm{id}]_U = j_U''\lambda = \{j_U(\alpha) : \alpha \lt \lambda\}$。由 Łoś 定理，

$$j_U''\lambda \in j_U(M) \iff \{\sigma \in \mathcal{P}_\delta(\lambda) : \sigma \in M\} \in U \iff M \cap \mathcal{P}_\delta(\lambda) \in U!$$

  换言之，条件 1 等价于 **$j_U''\lambda \in j_U(M)$**——超幂中的关键生成集 $j_U''\lambda$ 落在了 $j_U(M)$ 内部！
- **条件 2 的含义**：既然 $U_M := U \cap M \in M$，内模型 $M$ 自己就看得见 $\mathcal{P}_\delta(\lambda)^M$ 上的这个正规细超滤 $U_M$，从而可以在内部独自构造超幂 $\mathrm{Ult}(M, U_M)$（于是 $\delta$ 在 $M$ 中也是超紧基数！）。更妙的是，借助条件 1 保证的 $j_U''\lambda \in j_U(M)$，存在一条自然、良定义的初等因子嵌入

$$k \colon \mathrm{Ult}(M, U \cap M) \longrightarrow j_U(M), \qquad k\bigl([f]_{U \cap M}\bigr) := j_U(f)\bigl(j_U''\lambda\bigr),$$

把 $M$ 的内部超幂与外宇宙 $V$ 的大超幂牢牢锁在一起！

基于这套机制，Woodin 证明了现代内模型论中最震撼人心的结构定理之一：

**定理 2.2（Woodin 普适性 / 吸收定理，2010）**：设 $M$ 是 $\delta$ 超紧的弱扩张模型。那么：
1. **覆盖与奇异基数保真**：对一切奇异基数 $\lambda \ge \delta$，均有 $\operatorname{cf}^M(\lambda) = \operatorname{cf}^V(\lambda)$ 且 $(\lambda^+)^M = (\lambda^+)^V$；
2. **大基数全面吸收**：外宇宙 $V$ 中所有位于 $\delta$ 之上的高阶大基数嵌入都会被 $M$ 自动吸收！具体地，若 $j \colon V_\alpha \to V_\beta$ 是 $V$ 中临界点 $\operatorname{crit}(j) \ge \delta$ 的初等嵌入（在适当秩条件下），则其限制 $j \upharpoonright M_\alpha \colon M_\alpha \to M_\beta$ 自动属于 $M$。特别地，**若 $\kappa \ge \delta$ 在 $V$ 中是可扩张基数（extendible）、巨基数（huge）乃至 $I_3$ 等任何更高阶大基数，则 $\kappa$ 在 $M$ 中自动保持完全相同的大基数性质！**

**哲理意义**：内模型计划并不是一场永无止境的西西弗斯爬梯！在超紧基数下方，每上一级大基数（可测 $\to$ 强 $\to$ Woodin）都必须发明全新的核心模型技术；可一旦我们翻越**超紧基数这一道终极门槛**、构造出哪怕一个典范的弱扩张模型，这道大门背后便是一马平川——**从超紧基数一直到 Kunen 不一致性边界之间的整个大基数天梯，都会被这个单一内模型一次性全部吸收！**

---

## 3. 可数平稳塔力迫 $\mathbb{P}_{\lt\delta}$ 与脱殊超幂嵌入

在经典集合论中，**大基数**（超滤、初等嵌入 $j \colon V \to M$）和**力迫法**（偏序集、脱殊扩张 $V[G]$）像是两台各行其是的机器。20 世纪 80 年代末，Woodin 发明了集合论史上最具革命性的工具之一——**平稳塔力迫（Stationary Tower Forcing）**——将两者直接融为一体：在脱殊扩张 $V[G]$ 中，脱殊滤子 $G$ **自身就充当一张广义超滤**，直接拉出一条覆盖全宇宙的初等嵌入 $j_G \colon V \to M_G \subseteq V[G]$！

### 3.1 从序数 $\kappa$ 到任意集合的平稳集（Jech 推广）

回顾[第 1 章](./01-zfc-ordinals-cardinals-choice.md)：在不可数正则基数 $\kappa$ 上，闭无界集（club）与平稳集（与所有 club 相交）是核心组合工具。Thomas Jech 把这一概念优雅地推广到了**任意非空“集合的集合”$a$**：

设 $a$ 是一个非空集合，记其底层支集（基础全集）为 $X := \bigcup a$。

**1. 广义闭无界集（club）**：称 $C \subseteq \mathcal{P}(X)$ 为广义 club，如果存在某个有限元运算 $F \colon X^{\lt\omega} \to X$，使得所有对 $F$ 封闭的子集构成的族包含在 $C$ 中：

$$\bigl\{x \subseteq X : F''(x^{\lt\omega}) \subseteq x\bigr\} \subseteq C.$$

**2. 广义平稳集（stationary set）**：称 $a$ 是平稳集，如果 $a$ 与每一个广义 club 相交——等价地，对每一个有限元函数 $F \colon (\bigcup a)^{\lt\omega} \to \bigcup a$，都存在某个元素 $x \in a$ 满足 $F''(x^{\lt\omega}) \subseteq x$！

验证一下与经典定义的衔接：当 $a \subseteq \kappa$ 是不可数正则基数 $\kappa$ 的无界子集时，$\bigcup a = \kappa$，而任何有限元函数 $F \colon \kappa^{\lt\omega} \to \kappa$ 的封闭序数集 $\{\alpha \lt \kappa : F''(\alpha^{\lt\omega}) \subseteq \alpha\}$ 恰是 $\kappa$ 中的经典 club（反之任何经典 club $C \subseteq \kappa$ 也是由后继函数 $\beta \mapsto \min(C \setminus (\beta + 1))$ 生成的封闭集！），因此两者完全一致。

同样地，对一个充分大的正则基数 $\theta$ 与基数 $\kappa \le \theta$，当 $a \subseteq \mathcal{P}_\kappa(H_\theta)$ 时，广义平稳集就对应了 $H_\theta$ 中规模小于 $\kappa$ 的初等子模型之族（由 Skolem 函数刻画！）。

### 3.2 Woodin 的平稳塔 $\mathbb{P}_{\lt\delta}$ 与可数平稳塔 $\mathbb{Q}_{\lt\delta}$

设 $\delta$ 是一个不可达基数（核心情形为 **Woodin 基数**或**超紧基数**）。

**1. 完整平稳塔（Full Stationary Tower）$\mathbb{P}_{\lt\delta}$**：
- **条件（元素）**：累积层次 $V_\delta$ 中的**一切平稳集** $a \in V_\delta$；
- **偏序（$b \le a$ 表示 $b$ 比 $a$ 更强）**：

$$b \le a \iff \bigcup a \subseteq \bigcup b \quad \text{且} \quad \forall x \in b,\ x \cap \bigcup a \in a.$$

  （直觉上，$b$ 一方面把底层全集从 $\bigcup a$ 扩大到 $\bigcup b$，另一方面通过截断投影 $x \mapsto x \cap \bigcup a$ 要求 $b$ 中每一个元素都必须严格落回 $a$ 内，即约束更强！）

**2. 可数平稳塔（Countable Stationary Tower）$\mathbb{Q}_{\lt\delta}$**：
- 在 $\mathbb{P}_{\lt\delta}$ 中只保留那些**元素全为可数集**的平稳集 $a \in V_\delta$（即对每个 $x \in a$ 皆有 $\lvert x\rvert \le \aleph_0$，亦即 $a \subseteq \mathcal{P}_{\omega_1}(\bigcup a)$），保持完全相同的偏序 $b \le a$！（许多文献亦直接以 $\mathbb{P}_{\lt\delta}$ 统称平稳塔，并把限定可数元素的版本记作 $\mathbb{Q}_{\lt\delta}$。）

**传递性检验**：若 $c \le b$ 且 $b \le a$，则立即有 $\bigcup a \subseteq \bigcup b \subseteq \bigcup c$；对任意 $z \in c$，由 $c \le b$ 得 $z \cap \bigcup b \in b$，再由 $b \le a$ 得 $(z \cap \bigcup b) \cap \bigcup a \in a$。因为 $\bigcup a \subseteq \bigcup b$，故 $(z \cap \bigcup b) \cap \bigcup a = z \cap \bigcup a \in a$！因此 $c \le a$，$\le$ 确为良定义的预序/偏序。

### 3.3 脱殊超幂嵌入 $j_G \colon V \longrightarrow M_G \subseteq V[G]$ 与 Woodin 基数的威力

设 $G \subseteq \mathbb{Q}_{\lt\delta}$（或 $\mathbb{P}_{\lt\delta}$）是 $V$-脱殊滤子。在脱殊扩张 $V[G]$ 中，我们直接模仿[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的超幂构造，以 $G$ 为“多层次超滤”打造**脱殊超幂（generic ultrapower）** $\mathrm{Ult}(V, G)$：

- **对象**：$V$ 中全体以某个 $a \in G$（或等价地，以某个 $\mathcal{P}(X)$，其中 $X \in V_\delta$）为定义域的函数 $f \colon a \to V$；
- **等价与隶属关系**：对 $f \colon a \to V$ 与 $g \colon b \to V$（$a, b \in G$），记 $X := \bigcup a \cup \bigcup b \in V_\delta$，定义

$$[f]_G = [g]_G \iff \bigl\{z \in \mathcal{P}(X) : f(z \cap \bigcup a) = g(z \cap \bigcup b)\bigr\} \in G,$$

$$[f]_G \in_G [g]_G \iff \bigl\{z \in \mathcal{P}(X) : f(z \cap \bigcup a) \in g(z \cap \bigcup b)\bigr\} \in G.$$

- **为何 $G$ 在每一层都满足“超滤极大性”与 Łoś 定理？**关键在于平稳集的一个基本组合事实：*若平稳集 $a = a_0 \cup a_1$，则 $a_0$ 与 $a_1$ 中至少有一个是平稳集！*（因为两个非平稳集各自错开一个 club，它们的并便错开这两个 club 的交，而两个广义 club 的交仍含广义 club！）于是对任何一阶公式 $\varphi$ 与任意 $a \in G$，在 $a$ 下方把 $a$ 切分并判定 $\varphi$ 真假的条件在 $\mathbb{Q}_{\lt\delta}$ 中稠密，因此 **Łoś 定理对 $\mathrm{Ult}(V, G)$ 严格成立**，给出常值函数诱导的初等嵌入：

$$j_G \colon V \longrightarrow M_G \cong \mathrm{Ult}(V, G) \subseteq V[G]!$$

**关键问题 1：$\mathrm{Ult}(V, G)$ 凭什么是良基的？**
对于一般的不可达基数 $\delta$，脱殊超幂 $\mathrm{Ult}(V, G)$ 完全可能是**非良基（ill-founded）**的，根本无法经 Mostowski 塌缩变成传递内模型！这时，[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)中的 **Woodin 基数**登场发挥了不可替代的魔法：

**定理 3.1（Woodin 平稳塔定理，1988）**：设 $\delta$ 是一个 **Woodin 基数**，$G \subseteq \mathbb{Q}_{\lt\delta}$ 是 $V$-脱殊滤子。那么在脱殊扩张 $V[G]$ 中：

**1.** 脱殊超幂 $\mathrm{Ult}(V, G)$ **必然是良基的**，从而同构于一个传递内模型 $M_G \subseteq V[G]$；

**2.** 诱导出的初等嵌入 $j_G \colon V \longrightarrow M_G$ 具有临界点与像：

$$\operatorname{crit}(j_G) = \omega_1^V, \qquad j_G(\omega_1^V) = \delta = \omega_1^{V[G]};$$

**3.** $M_G$ 在 $V[G]$ 中满足惊人的**$\lt\delta$-序列封闭性**：

$${}^{\lt\delta} M_G \cap V[G] \subseteq M_G!$$

（注：对完整平稳塔 $\mathbb{P}_{\lt\delta}$，脱殊超幂同样良基且 $\lt\delta$-封闭，并且通过挑选不同初始条件 $a \in G$，可以把 $\operatorname{crit}(j_G)$ 自由指定为 $\delta$ 下方的任意不可数正则基数 $\kappa \lt \delta$，同时将其映到 $j_G(\kappa) = \delta$！）

**直观理解 $\operatorname{crit}(j_G) = \omega_1^V$ 与 $j_G(\omega_1^V) = \delta$**：在 $\mathbb{Q}_{\lt\delta}$ 中，每个条件 $a$ 里的每个成员 $x \in a$ 都是**可数集**。按 Łoś 定理，恒等函数代表的集合 $[\mathrm{id}_a]_G = j_G''(\bigcup a)$ 在 $M_G$ 中必须是**可数的**！一方面，这保证小于 $\omega_1^V$ 的每个可数序数都被 $j_G$ 固定；另一方面，对每一个小于 $\delta$ 的基数 $\lambda \lt \delta$，取包含 $\lambda$ 的支集 $\bigcup a$ 即知 $j_G''\lambda$ 在 $M_G$ 中可数，从而 $\lambda$ 在 $M_G$（以及 $V[G]$）中被坍缩为可数集——这意味着 $\omega_1^V$ 必须一路跳升到 $\omega_1^{M_G} = \delta$！

### 3.4 脱殊不变性（Generic Invariance）：超越“逐层可定义”的新典范范式

平稳塔带来的不仅是一个技术工具，更是一场哲学层面的**范式革命**：

- **Gödel 的旧范式（逐层可定义性）**：在 $L$ 与 $\mathrm{HOD}$ 中，一个集合之所以“典范”，是因为它能被有限个一阶公式和序数从下方逐步构造出来。
- **Woodin 的新范式（脱殊不变性，Generic Invariance）**：既然任意 Woodin 基数 $\delta$ 都能通过可数平稳塔产生脱殊超幂嵌入 $j_G \colon V \to M_G \subseteq V[G]$，我们可以追问：一个序数集合 $S$（或一条关于实数世界 $L(\mathbb{R})$ 的命题 $\varphi$），其在脱殊嵌入下的像 $j_G(S)$（或真值）**是否完全不依赖于脱殊滤子 $G$ 的具体选取**？

这一范式立竿见影的巅峰战果，就是 Woodin 著名的 **$L(\mathbb{R})$ 脱殊绝对性定理**：若 $V$ 中存在真类个 Woodin 基数，则对任意集合力迫 $\mathbb{P}$ 与脱殊扩张 $V[g]$，内模型 $L(\mathbb{R})^V$ 与 $L(\mathbb{R})^{V[g]}$ 之间存在保持全体实数（及序数）参数的初等嵌入——**也就是说，整个 $L(\mathbb{R})$ 的一阶真理在所有集合力迫下纹丝不动！**任何用 Cohen 力迫改写实数世界 $L(\mathbb{R})$ 真理的企图，都在 Woodin 基数与平稳塔面前彻底失效。

---

## 4. $\mathrm{HOD}$ 二分定理、$\mathrm{HOD}$ 假设与终极 $L$ 纲领

现在把视线从 $L(\mathbb{R})$ 拉回全宇宙 $V$ 与[第 2 章](./02-constructible-universe-l-and-hod.md)中构造的全局典范内模型 **$\mathrm{HOD}$**（遗传序数可定义集宇宙）。在[第 2 章](./02-constructible-universe-l-and-hod.md)结尾我们曾留下一个悬念：$\mathrm{HOD}$ 究竟离真实宇宙 $V$ 有多近？它会算错奇异基数的后继 $(\lambda^+)^{\mathrm{HOD}}$ 吗？

### 4.1 Woodin 的 $\mathrm{HOD}$ 二分定理（2010）

令人难以置信的是，一旦宇宙中存在一颗[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)中的**可扩张基数（extendible cardinal）**，$\mathrm{HOD}$ 与 $V$ 之间就不存在任何模棱两可的“中间地带”，而是呈现极端尖锐的**非此即彼二分法**！

**定理 4.1（Woodin $\mathrm{HOD}$ 二分定理，2010）**：在 $\mathrm{ZFC}$ 中，设 $\delta$ 是一个**可扩张基数**。则以下两条极端情形**必居其一且严格互斥**：

**1. 接近支（Close branch，$\mathrm{HOD}$ 与 $V$ 紧密贴合）**：对 $V$ 中的每一个奇异基数 $\lambda \gt \delta$，$\lambda$ 在 $\mathrm{HOD}$ 中仍然是奇异基数，且 $\mathrm{HOD}$ 准确无误地算出了它的后继基数：

$$(\lambda^+)^{\mathrm{HOD}} = \lambda^+.$$

**2. 远离支（Far branch，$\mathrm{HOD}$ 与 $V$ 彻底撕裂）**：$V$ 中的**每一个**正则基数 $\kappa \ge \delta$，在 $\mathrm{HOD}$ 中都是**可测基数**！

**为何两条分支必然严格互斥？**（4 行验证！）
在 $V$ 中任取一个大于 $\delta$ 的奇异基数 $\lambda$（例如 $\lambda = \aleph_\omega(\delta)$），并记其在 $V$ 中的后继基数为 $\mu := \lambda^+$。在 $\mathrm{ZFC}$ 中，任意后继基数都是正则基数，故 $\mu \ge \delta$ 在 $V$ 中是正则基数。
- 若**接近支**成立，则 $(\lambda^+)^{\mathrm{HOD}} = \lambda^+ = \mu$，说明 $\mu$ 在 $\mathrm{HOD}$ 中是一个**后继基数**；
- 若**远离支**成立，则 $\mu$ 在 $\mathrm{HOD}$ 中是一个**可测基数**；
- 然而 $\mathrm{HOD} \models \mathrm{ZFC}$（[第 2 章](./02-constructible-universe-l-and-hod.md)），而在 $\mathrm{ZFC}$ 中每个可测基数都是**强不可达基数（特别是极限基数）**（[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)），绝不可能是后继基数！

因此，只要进入远离支，对每一个奇异基数 $\lambda \gt \delta$ 都必然出现严格错位 $(\lambda^+)^{\mathrm{HOD}} \lt \lambda^+$。

### 4.2 $\mathrm{HOD}$ 假设与 $\mathrm{HOD}$ 猜想的三版本

学界极其重视区分以下两个名字相似、却属于不同逻辑层次的概念：

**1. $\mathrm{HOD}$ 假设（HOD Hypothesis）——关于宇宙 $V$ 的一条对象语言命题**：
断言**存在真类个正则基数在 $\mathrm{HOD}$ 中不是可测基数**。结合定理 4.1，一旦存在可扩张基数 $\delta$，$\mathrm{HOD}$ 假设就严格等价于**宇宙 $V$ 落在 $\mathrm{HOD}$ 二分的“接近支”上**！

**2. $\mathrm{HOD}$ 猜想（HOD Conjecture）——关于 $\mathrm{ZFC}$ 大基数公理能否排斥“远离支”的元数学猜想**：
换言之，到底是否存在满足“$\mathrm{ZFC} + \text{大基数} + \text{远离支}$”的模型，还是说高阶大基数本身就会直接**证明** $\mathrm{HOD}$ 假设？按所假定大基数的强弱，学界常讨论三个版本：
- **强 $\mathrm{HOD}$ 猜想**：$\mathrm{ZFC} + \text{存在超紧基数}$ 就能证明 $\mathrm{HOD}$ 假设；
- **标准 $\mathrm{HOD}$ 猜想**：$\mathrm{ZFC} + \text{存在可扩张基数}$ 就能证明 $\mathrm{HOD}$ 假设（即 Woodin 二分中的“远离支”其实是不一致的！）；
- **弱 $\mathrm{HOD}$ 猜想**：至少存在某条与 $\mathrm{ZFC}$ 一致的大基数公理（位于 Kunen 边界之下），能够证明 $\mathrm{HOD}$ 假设（或者至少 $\mathrm{HOD}$ 假设与所有未被 Kunen 否证的大基数相容，且在某大基数下可证）。

**为什么 $\mathrm{HOD}$ 猜想如此难以攻克——它如何串联起第 3 章与第 4 章？**
一方面，从“接近支”出发，无法靠普通集合力迫跳到“远离支”（因为任意大小 $\lt \theta$ 的集合力迫都不会破坏 $\theta$ 以上奇异基数后继与 $\mathrm{HOD}$ 的吻合）。另一方面，**如果**我们能找到某种无选择内模型 $N$，并把 $N$ 嵌进某个满足 $\mathrm{ZFC}$ 的外宇宙 $W$ 中满足 $\mathrm{HOD}^W \subseteq N \subseteq W$（例如[第 3 章](./03-forcing-independence-conservativity.md)中**弱齐性力迫** $W = N[G]$ 所保证的 $\mathrm{HOD}^{N[G]} \subseteq N$！），且在无选择模型 $N$ 中某个后继基数 $\mu = (\lambda^+)^N$ 像 $\mathrm{AD}$ 下的 $\omega_1$ 一样是**可测基数**，那么动用[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)中那个不依赖 $\mathrm{AC}$ 的经典禁单射定理（$\mu$ 上存在 $\mu$-完备非主超滤 $\implies$ 不存在单射 $\mu \hookrightarrow \mathcal{P}(\lambda)$），立刻推出对每一个包含在 $N$ 中的 $\mathrm{ZFC}$ 内模型 $M$（特别是 $M = \mathrm{HOD}^W$）都有

$$(\lambda^+)^{\mathrm{HOD}^W} \lt (\lambda^+)^N \le (\lambda^+)^W!$$

（完整推导见本章自检题第 4 题！）这说明：**$\mathrm{HOD}$ 猜想的成败，在最深处直接系于“无选择大基数”与“弱齐性 $\mathrm{ZFC}$ 恢复力迫”的存在性！**

### 4.3 终极 $L$ 纲领（Ultimate-$L$）与 2026 年前沿动向注记

沿着“接近支”与第 2 节的“弱扩张模型”，Woodin 提出了雄心勃勃的 **Ultimate-$L$ 纲领**：

- **目标公理 $V = \mathrm{Ultimate}\text{-}L$**：试图构造一个兼具 Gödel $L$ 典范性与全大基数包容力的内模型，它结合了描述集合论中的**普适 Baire 集（universally Baire sets）**、$\mathrm{AD}^+$ 决定性模型以及**超紧基数的弱扩张模型**。
- **纲领愿景**：如果 **Ultimate-$L$ 猜想**成立（即存在一颗超紧基数就能保证一个满足 $V = \mathrm{Ultimate}\text{-}L$ 且为弱扩张模型的典范内模型存在），那么：
  1. 它将凭定理 2.2 一次性吸收所有更高阶的 $\mathrm{ZFC}$ 大基数；
  2. 它将自动蕴含 **$\mathrm{HOD}$ 假设**（证明 $\mathrm{HOD}$ 猜想）；
  3. 它将蕴含 **$\mathrm{CH}$**（$2^{\aleph_0} = \aleph_1$），以终极典范内模型的方式延续 Gödel 的单宇宙梦想！

**前沿动向注记（截至 2026 年的待审预印本讨论，供追踪学界动态，尚未成为教材定论）**：近年来，内模型与大基数前沿正经历极为活跃的观念碰撞，以下两股尚处于同行评审与学界消化阶段的预印本工作值得特别关注：

1. **平稳塔封缄（Tower Sealing）与原始 Ultimate-$L$ 路线的技术张力**：以 Alejandro Poveda 等人的近期工作为代表，学界围绕“平稳塔封缄（Tower Sealing）”与超紧基数兼容性的深入检验，揭示了原始 Ultimate-$L$ 构想中部分强反射/封缄机制在超紧层级上遭遇意料之外的阻碍，促使研究者重新审视带 $\mathrm{AC}$ 典范内模型的准确公理化形式。
2. **脱殊不变无选择典范模型（Choiceless Canonical Models）的新探索**：与此同时，Gabriel Goldberg 与伯克利内模型学派（Berkeley IMT）在近期预印本中探索了一条截然不同的道路——**放弃把 $\mathrm{AC}$ 硬绑在典范内模型上**，转而借助**可数平稳塔 $\mathbb{Q}_{\lt\delta}$ 的脱殊不变性**，尝试在适当大基数假设下直接切出一个满足 $\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}_{\mathbb{R}}$ 的无选择典范内模型 $N$。在这类模型中，无选择大基数与可测后继基数 $\mu = (\lambda^+)^N$ 自然涌现，借由上文第 4.2 节的禁单射机制直接叩击 $\mathrm{HOD}$ 猜想的根基。

无论最终鹿死谁手，这一轮前沿交锋都已经把现代集合论最核心的三角张力推到了聚光灯下：**选择公理（$\mathrm{AC}$）、序数可定义性（$\mathrm{HOD}$）与脱殊不变性（平稳塔）**，三者在高阶大基数的世界里究竟该如何安放？

---

## 5. 从 $L(\mathbb{R})$ 出发的双向分岔：$\mathrm{HOD}^{L(\mathbb{R})}$ vs Woodin 的 $\mathbb{P}_{\max}$ 与公理 $(*)$

如果说关于超紧基数与 Ultimate-$L$ 的讨论仍在云端激战，那么把视角降回实数世界 **$L(\mathbb{R})$**（假定外宇宙 $V$ 拥有真类个 Woodin 基数，故由[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)知 $L(\mathbb{R}) \models \mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$，且其理论在一切集合力迫下脱殊绝对），我们已经拥有一幅**完全证明、无比清晰、却令人目眩神迷的双向分岔全景图**！

问题非常朴素：**$L(\mathbb{R})$ 既典范又刚性，但它不满足 $\mathrm{AC}$。从同一座 $L(\mathbb{R}) \models \mathrm{AD}$ 出发，怎样才能回到 $\mathrm{ZFC}$——而连续统 $2^{\aleph_0}$ 又会取什么值？**

### 5.1 向内走：$\mathrm{HOD}^{L(\mathbb{R})} \models \mathrm{ZFC} + \mathrm{GCH}$（但丢掉了一批实数）

第一条路线是**向内收缩**：在 $L(\mathbb{R})$ 内部取遗传序数可定义集，形成内模型 $\mathrm{HOD}^{L(\mathbb{R})} \subseteq L(\mathbb{R})$。

**1. 自动满足 $\mathrm{ZFC}$**：由[第 2 章](./02-constructible-universe-l-and-hod.md)的一般定理，$\mathrm{HOD}^{L(\mathbb{R})}$ 自动满足 $\mathrm{ZFC}$。

**2. Steel & Woodin 的 $\mathrm{HOD}^{L(\mathbb{R})}$ 精细分析定理**：当 $L(\mathbb{R}) \models \mathrm{AD}$ 时，$\mathrm{HOD}^{L(\mathbb{R})}$ 具有类似 $L[\vec{E}]$ 的精细扩张子模型结构（带迭代策略的策略前小鼠模型），并且满足**广义连续统假设**：

$$\mathrm{HOD}^{L(\mathbb{R})} \models \mathrm{ZFC} + \mathrm{GCH} \quad (\text{特别地 } 2^{\aleph_0} = \aleph_1,\ \mathrm{CH}\text{ 成立})!$$

**3. 付出的代价**：因为 $L(\mathbb{R}) \models \mathrm{AD}$ 中实数集不可良序，而 $\mathrm{HOD}^{L(\mathbb{R})}$ 中实数集可良序，故 $\mathrm{HOD}^{L(\mathbb{R})}$ **绝不可能保留 $L(\mathbb{R})$ 的全部实数**！事实上，由于 $\omega_1^{L(\mathbb{R})}$ 在 $L(\mathbb{R})$ 中是可测基数，它在 $\mathrm{HOD}^{L(\mathbb{R})}$ 中成为一颗**强不可达基数**（甚至是 Woodin 基数！），这意味着在 $L(\mathbb{R})$ 看来，$\mathrm{HOD}^{L(\mathbb{R})}$ **仅仅保留了可数个实数**，丢掉了几乎所有非序数可定义的实数！

### 5.2 向外走：Woodin 的 $\mathbb{P}_{\max}$ 力迫与公理 $(*)$（保留全部实数，却强制 $2^{\aleph_0} = \aleph_2$！）

第二条路线是**向外力迫**：如果我们**决不丢弃 $L(\mathbb{R})$ 中的任何一个实数**，而是直接在 $L(\mathbb{R})$ 上做集合力迫，给全体实数添上一条良序，并且让二阶集合世界 $H(\omega_2)$ 达到极致的丰富与极大性，会发生什么？

1999 年，Woodin 构造了现代力迫理论的巅峰杰作——**$\mathbb{P}_{\max}$ 力迫**：

- **$\mathbb{P}_{\max}$ 的条件**：每个条件是一个三元组 $\langle M, I, a\rangle$，其中：
  1. $M$ 是一个**可数传递模型**（满足足够强的有限片断 $\mathrm{ZFC}^-$ 及适当的 Martin 公理片段）；
  2. $I \in M$ 是 $\omega_1^M$ 上的一个正规均匀理想，满足**可迭代性（iterability）**——即可以沿任意超限长度反复对 $(M, I)$ 做脱殊超幂迭代，每一步所得模型皆保持良基；
  3. $a \in \mathcal{P}(\omega_1)^M$ 是一个标记子集（且满足 $\omega_1^M = \omega_1^{L[a, x]}$，其中 $x \in \mathbb{R} \cap M$）。
**$\mathbb{P}_{\max}$ 的偏序**：$\langle N, J, b\rangle \le \langle M, I, a\rangle$ 当且仅当在 $N$ 中存在一条长度为 $\omega_1^N$ 的**脱殊迭代** $j \colon (M, I) \longrightarrow (M^*, I^*)$，使得

$$j(a) = b \qquad \text{且} \qquad I^* = J \cap M^*.$$

（直观上，较强条件 $N$ 通过一次脱殊迭代把较弱条件 $M$ 的世界“拉伸并嵌入”到自己内部，使 $a$ 成长为 $b$！）

**定理 5.1（Woodin $\mathbb{P}_{\max}$ 定理，1999）**：假定 $L(\mathbb{R}) \models \mathrm{AD}$，设 $G \subseteq \mathbb{P}_{\max}$ 是 $L(\mathbb{R})$-脱殊滤子。那么脱殊扩张 $L(\mathbb{R})[G]$ 满足：

**1. 恢复完整 $\mathrm{ZFC}$**：$L(\mathbb{R})[G] \models \mathrm{ZFC}$；

**2. 零新增实数且保 $\omega_1$**：$\mathbb{P}_{\max}$ 在 $L(\mathbb{R})$ 上具有齐性与可数封闭性质，从而

$$\mathbb{R}^{L(\mathbb{R})[G]} = \mathbb{R}^{L(\mathbb{R})}, \qquad \omega_1^{L(\mathbb{R})[G]} = \omega_1^{L(\mathbb{R})};$$

**3. $H(\omega_2)$ 的极大性**：在 $L(\mathbb{R})[G]$ 中，$\omega_1$ 上的非平稳理想 $\mathrm{NS}_{\omega_1}$ 是**饱和的**，且每一条能通过集合力迫在 $L(\mathbb{R})$ 之上的 $H(\omega_2)$ 中实现的 $\Pi_2$ 命题，都已经在 $L(\mathbb{R})[G]$ 中为真！

**4. 连续统的值被唯一锁定为 $\aleph_2$**：

$$L(\mathbb{R})[G] \models 2^{\aleph_0} = \aleph_2 \quad (\neg\mathrm{CH})!$$

受这一极大模型启发，Woodin 提出了著名的 **公理 $(*)$（Axiom $(*)$）**：断言 $L(\mathbb{R}) \models \mathrm{AD}$，且存在一个 $L(\mathbb{R})$-脱殊滤子 $G \subseteq \mathbb{P}_{\max}$，使得全宇宙 $V$ 中的全部 $\omega_1$ 子集恰由 $L(\mathbb{R})[G]$ 生成：

$$\mathcal{P}(\omega_1)^V = \mathcal{P}(\omega_1)^{L(\mathbb{R})[G]} \quad \bigl(\text{等价地 } L(\mathcal{P}(\omega_1))^V = L(\mathbb{R})[G]\bigr).$$

公理 $(*)$ 是当代主张 **$\neg\mathrm{CH}$（具体即 $2^{\aleph_0} = \aleph_2$）** 的最强旗帜之一。更具里程碑意义的是，2021 年 **David Asperó 与 Ralf Schindler** 证明了震撼整个集合论界的定理：经典的强力迫公理 **$\mathrm{MM}^{++}$**（增强版 Martin 极大公理）**直接蕴含 Woodin 的公理 $(*)$**！原本两条独立支持 $2^{\aleph_0} = \aleph_2$ 的路线（力迫公理 $\mathrm{MM}^{++}$ 与 $\mathbb{P}_{\max}$ 极大模型）就此历史性合流！

### 5.3 关键警示：$\mathrm{Coll}(\omega_1, \omega_2)$ 如何“不改一个实数”就把 $2^{\aleph_0} = \aleph_2$ 翻回 $\mathrm{CH}$

读到这里，一个极其自然、也极其容易踩坑的直觉会浮上心头：“难道不是因为 $L(\mathbb{R})[G]$ 保留了 $L(\mathbb{R})$ 的全部实数，实数实在‘太多了’，所以 $2^{\aleph_0}$ 才不得不等于 $\aleph_2$ 吗？”

**错！**回顾[第 3 章](./03-forcing-independence-conservativity.md)的可数闭坍缩力迫，我们可以瞬间戳破这个幻觉！

令 $W := L(\mathbb{R})[G] \models \mathrm{ZFC} + (2^{\aleph_0} = \aleph_2)$，其中 $\mathbb{R}^W = \mathbb{R}^{L(\mathbb{R})}$。现在在 $W$ 之上再用**可数闭 Lévy 坍缩力迫**

$$\mathbb{Q} := \mathrm{Coll}(\omega_1^W, \omega_2^W) = \bigl\{p : \operatorname{dom}(p) \subset \omega_1^W\text{ 可数},\ \operatorname{ran}(p) \subseteq \omega_2^W\bigr\}$$

（按反包含序 $q \le p \iff q \supseteq p$）取一个 $W$-脱殊滤子 $H \subseteq \mathbb{Q}$，得到扩张 $W[H]$。按[第 3 章](./03-forcing-independence-conservativity.md)关于 $\omega_1$-闭力迫的基本定理：

**1. 零新增实数且保 $\omega_1$**：因为 $\mathbb{Q}$ 是 $\omega_1$-闭（可数闭）的，它绝不添加任何新的自然数可数序列，故

$$\mathbb{R}^{W[H]} = \mathbb{R}^W = \mathbb{R}^{L(\mathbb{R})}, \qquad \omega_1^{W[H]} = \omega_1^W = \omega_1^{L(\mathbb{R})}!$$

**2. 把 $\omega_2^W$ 压成 $\aleph_1$**：脱殊映射 $\bigcup H \colon \omega_1^W \twoheadrightarrow \omega_2^W$ 是一张满射，于是原来大小为 $\omega_2^W$ 的集合 $\mathbb{R}^{L(\mathbb{R})}$，在 $W[H]$ 中瞬间获得了与 $\omega_1^{W[H]}$ 的双射！

**3. 结论**：

$$W[H] \models \mathrm{ZFC} + \mathrm{CH} \quad (2^{\aleph_0} = \aleph_1)!$$

请仔细品味这一幕的震撼：**从 $W$（$2^{\aleph_0} = \aleph_2$）走到 $W[H]$（$2^{\aleph_0} = \aleph_1$），全宇宙没有增加哪怕一个新实数，也没有删掉哪怕一个旧实数，连 $\omega_1$ 本身都毫发无损！**唯一改变的，是在 $\mathcal{P}(\omega_1)$ 这一层添进了一张坍缩映射（把 $W$ 里原本高度对称、极大饱和的 $H(\omega_2)$ 结构打破了，从而破坏了公理 $(*)$）。

这彻底揭示了连续统假设的现代本质：**$\mathrm{CH}$ 归根结底不是在问“实数本身有多少个”，而是在问“在 $\mathcal{P}(\omega_1)$ / $H(\omega_2)$ 层面上，宇宙应该遵循极小可定义原则（偏向 $\mathrm{CH}$），还是遵循极大饱和原则（偏向 $2^{\aleph_0} = \aleph_2$）”！**

### 5.4 哲学综合：三股思想流派与双层基础观

把全书六章的脉络收束到当代集合论哲学的宏观图景中，可以看到三股互为镜像的思想流派：

| 思想流派 | 代表公理 / 模型 | 核心美学原则 | 对 $\mathrm{CH}$ 的态度 | 面临的核心挑战 |
| :--- | :--- | :--- | :--- | :--- |
| **可定义与典范内模型派** | $V = L$、$\mathrm{HOD}$、Ultimate-$L$ | 极小性、精细结构、单一典范宇宙 | 天然支持 $\mathrm{CH}$（$2^{\aleph_0} = \aleph_1$） | 翻越超紧屏障、证明 $\mathrm{HOD}$ 猜想与 Ultimate-$L$ 猜想 |
| **极大性与力迫公理派** | $\mathbb{P}_{\max}$、公理 $(*)$、$\mathrm{MM}^{++}$ | $H(\omega_2)$ 的结构丰富性与极大饱和性 | 天然支持 $2^{\aleph_0} = \aleph_2$（$\neg\mathrm{CH}$） | 难以直接向高阶基数（$\aleph_3$ 以上）统一推广且受 $\mathrm{Coll}(\omega_1, \omega_2)$ 破坏 |
| **脱殊不变与双层 / 温和多宇宙派** | $L(\mathbb{R}) \models \mathrm{AD}$、$\mathrm{AD}_{\mathbb{R}}$、平稳塔 | 二阶算术与分析真理的脱殊绝对性 | 视 $\mathrm{CH}$ 与 $2^{\aleph_0}=\aleph_2$ 为同一刚性底层上的不同高阶外衣 | 厘清无选择典范内模型与 $\mathrm{ZFC}$ 顶层之间的精确桥接 |

回顾[第 3 章](./03-forcing-independence-conservativity.md)的**二阶算术保守性**与本章的双向分岔，一种极具魅力的**双层基础观（dual-layer foundation）**浮现眼前：
- **刚性底层（$\mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$ / $L(\mathbb{R})$）**：借助大基数与平稳塔，全体经典分析、描述集合论与二阶算术命题在这里拥有彻底的**脱殊绝对性**与完美正则性——无论顶层怎么力迫，底层真理岿然不动；
- **可塑顶层（$\mathrm{ZFC}$ 力迫扩张，如 $\mathrm{HOD}^{L(\mathbb{R})}$、$L(\mathbb{R})[G]_{\mathbb{P}_{\max}}$、$W[H]$）**：在这一刚性实数底座之上，依据不同的组合与结构目标（可定义性 vs 极大性），可以合法地架设满足 $\mathrm{CH}$ 或 $2^{\aleph_0} = \aleph_2$ 的不同 $\mathrm{ZFC}$ 高阶宇宙。

从[第 1 章](./01-zfc-ordinals-cardinals-choice.md)的序数与选择公理出发，穿越 $L$、力迫、大基数与无限博弈，我们终于站到了 21 世纪集合论的最前沿！

---

## 6. 小结

- **弱扩张模型与跨越超紧屏障**：经典内模型 $L \to L[U] \to K \to L[\vec{E}]$ 在超紧基数处遇阻；Woodin 证明，只要一个内模型 $M$ 作为弱扩张模型满足 $M \cap \mathcal{P}_\delta(\lambda) \in U$ 与 $U \cap M \in M$，它就会自动吸收 $\delta$ 之上的一切更高阶大基数（可扩张、巨基数等）。
- **平稳塔力迫与脱殊超幂**：Jech 把平稳集推广到任意集合族；Woodin 的可数平稳塔 $\mathbb{Q}_{\lt\delta}$ 以脱殊滤子 $G$ 直接构造出初等嵌入 $j_G \colon V \to M_G \subseteq V[G]$（$\operatorname{crit}(j_G) = \omega_1^V$，$j_G(\omega_1^V) = \delta$）。当 $\delta$ 是 Woodin 基数时，$M_G$ 良基且 $\lt\delta$-封闭，催生了 $L(\mathbb{R})$ 脱殊绝对性与“脱殊不变性”这一超越可定义性的新范式。
- **$\mathrm{HOD}$ 二分、Ultimate-$L$ 与前沿张力**：在可扩张基数 $\delta$ 之上，Woodin 的 $\mathrm{HOD}$ 二分定理把全宇宙严格劈成“接近支（奇异基数后继全对）”与“远离支（$\ge\delta$ 的正则基数在 $\mathrm{HOD}$ 中全可测）”。Ultimate-$L$ 试图通过接近支与弱扩张模型统一大基数与 $\mathrm{CH}$，而近期（2026 年）关于平稳塔封缄与无选择典范内模型的预印本探索则把 $\mathrm{AC}$、$\mathrm{HOD}$ 与脱殊不变性之间的深层张力推向台前。
- **$L(\mathbb{R})$ 的双向分岔与 $\mathrm{CH}$ 本质**：从同一决定性模型 $L(\mathbb{R}) \models \mathrm{AD}$ 出发，向内取 $\mathrm{HOD}^{L(\mathbb{R})}$ 得 $\mathrm{ZFC} + \mathrm{GCH}$（但丢掉大量实数）；向外做 $\mathbb{P}_{\max}$ 力迫得 $L(\mathbb{R})[G] \models \mathrm{ZFC} + (2^{\aleph_0} = \aleph_2)$ 且保留全部实数（催生公理 $(*)$ 并获 $\mathrm{MM}^{++}$ 汇流）；而再施加 $\mathrm{Coll}(\omega_1, \omega_2)$ 竟能在**不改一个实数、不动 $\omega_1$** 的前提下把 $2^{\aleph_0} = \aleph_2$ 翻回 $\mathrm{CH}$，彻底点明了 $\mathrm{CH}$ 作为 $\mathcal{P}(\omega_1)$ 结构选择问题的本质。

---

## 7. 自检问题

**1.** 写出“内模型 $M$ 是 $\delta$ 超紧的弱扩张模型”的两条相容性条件，并严格推导：（a）条件 1 等价于 $j_U''\lambda \in j_U(M)$；（b）结合条件 1 与条件 2，为何能定义初等因子嵌入 $k \colon \mathrm{Ult}(M, U \cap M) \to j_U(M)$，并简述这如何启发跨越超紧屏障后的大基数普适吸收。

<details markdown="1">
<summary>点击显示答案</summary>

**两条相容性条件**：对每一个基数 $\lambda \ge \delta$，在 $V$ 中存在 $\mathcal{P}_\delta(\lambda)$ 上的正规细 $\delta$-完备超滤 $U$，满足：
1. 归属相容性：$M \cap \mathcal{P}_\delta(\lambda) \in U$；
2. 内化相容性：$U \cap M \in M$。

**（a）推导 $M \cap \mathcal{P}_\delta(\lambda) \in U \iff j_U''\lambda \in j_U(M)$**：
设 $j_U \colon V \to N_U \cong \mathrm{Ult}(V, U)$ 是由 $U$ 诱导的超幂嵌入。因为 $U$ 是 $\mathcal{P}_\delta(\lambda)$ 上的正规细超滤，恒等函数 $\mathrm{id}(\sigma) = \sigma$ 在超幂中对应的元素正是逐点像 $[\mathrm{id}]_U = j_U''\lambda$（验证：对每个 $\alpha \lt \lambda$，由细性 $\{\sigma : \alpha \in \sigma\} \in U$，故 $j_U(\alpha) \in [\mathrm{id}]_U$；反之若 $[f]_U \in [\mathrm{id}]_U$，则 $\{\sigma : f(\sigma) \in \sigma\} \in U$，由正规性 $f$ 在某个 $U$-大集上常值为某 $\alpha \lt \lambda$，故 $[f]_U = j_U(\alpha)$）。
现在对谓词“$x \in M$”（准确地，限制在充分大 $V_\theta$ 的 $M_\theta = M \cap V_\theta$ 上）应用 Łoś 定理：

$$j_U''\lambda = [\mathrm{id}]_U \in j_U(M) \iff \bigl\{\sigma \in \mathcal{P}_\delta(\lambda) : \mathrm{id}(\sigma) \in M\bigr\} \in U \iff M \cap \mathcal{P}_\delta(\lambda) \in U.$$

**（b）构造因子映射 $k \colon \mathrm{Ult}(M, U \cap M) \to j_U(M)$**：
由条件 2，$U_M := U \cap M$ 属于 $M$，故 $M$ 内部可以合法构造超幂 $\mathrm{Ult}(M, U_M)$，其元素形如 $[f]_{U_M}$，其中 $f \in M$ 是定义在 $\mathcal{P}_\delta(\lambda)^M = M \cap \mathcal{P}_\delta(\lambda)$ 上的函数。对任意这样的 $f \in M$，定义

$$k\bigl([f]_{U_M}\bigr) := j_U(f)\bigl(j_U''\lambda\bigr).$$

检验良定义性与初等性：
- **为何 $j_U(f)(j_U''\lambda)$ 有意义且落在 $j_U(M)$ 中？**因为 $f \in M$ 且 $\operatorname{dom}(f) = M \cap \mathcal{P}_\delta(\lambda)$，所以 $j_U(f) \in j_U(M)$ 且 $\operatorname{dom}(j_U(f)) = j_U(M) \cap \mathcal{P}_{j_U(\delta)}(j_U(\lambda))$；恰恰由于条件 1 保证了 $j_U''\lambda \in j_U(M)$（且显然 $\lvert j_U''\lambda\rvert \lt j_U(\delta)$），故 $j_U''\lambda \in \operatorname{dom}(j_U(f))$，从而 $j_U(f)(j_U''\lambda) \in j_U(M)$！
- **初等性**：对任意一阶公式 $\varphi$ 与 $f_1, \dots, f_n \in M$，记 $A := \{\sigma \in M \cap \mathcal{P}_\delta(\lambda) : M \models \varphi(f_1(\sigma), \dots, f_n(\sigma))\} \in M$。于是：

$$\mathrm{Ult}(M, U_M) \models \varphi([f_1]_{U_M}, \dots) \iff A \in U_M = U \cap M \iff A \in U \iff j_U''\lambda \in j_U(A) \iff j_U(M) \models \varphi\bigl(j_U(f_1)(j_U''\lambda), \dots\bigr),$$

  这里第三步再次用了 $j_U''\lambda = [\mathrm{id}]_U$ 与 Łoś 定理！因此 $k$ 是良定义的初等嵌入。

**大基数转移机制**：上述结构把 $M$ 内部关于 $\lambda$-超紧性的全部超幂嵌入与 $V$ 的大超幂 $j_U$ 紧密耦合（并使 $M$ 对奇异基数的共尾性与后继做到全保真）；在此刚性覆盖之上，Woodin 证明任何更高阶的局部嵌入 $j \colon V_\alpha \to V_\beta$（$\operatorname{crit}(j) \ge \delta$）都能用 $M$ 内的可定义数据重构其限制 $j \upharpoonright M_\alpha$，从而把 $\delta$ 之上的可扩张、巨基数等高阶大基数自动转移进 $M$ 中。$\square$

</details>

**2.** 验证可数平稳塔 $\mathbb{Q}_{\lt\delta}$ 上的力迫偏序 $b \le a \iff \bigcup a \subseteq \bigcup b \land \forall x \in b\,(x \cap \bigcup a \in a)$ 满足自反性与传递性；说明为何脱殊滤子 $G \subseteq \mathbb{Q}_{\lt\delta}$ 在每一层都充当超滤从而诱导出脱殊超幂嵌入 $j_G \colon V \to M_G \subseteq V[G]$，并简述为何需要 $\delta$ 为 Woodin 基数。

<details markdown="1">
<summary>点击显示答案</summary>

**自反性与传递性**：
- **自反性**：对任意 $a \in \mathbb{Q}_{\lt\delta}$，显然 $\bigcup a \subseteq \bigcup a$，且对任意 $x \in a$ 都有 $x \subseteq \bigcup a$，故 $x \cap \bigcup a = x \in a$，即 $a \le a$。
- **传递性**：设 $c \le b$ 且 $b \le a$。由定义有 $\bigcup a \subseteq \bigcup b \subseteq \bigcup c$。任取 $z \in c$，由 $c \le b$ 得 $y := z \cap \bigcup b \in b$；再由 $b \le a$ 得 $y \cap \bigcup a \in a$。但因为 $\bigcup a \subseteq \bigcup b$，故

$$y \cap \bigcup a = (z \cap \bigcup b) \cap \bigcup a = z \cap (\bigcup b \cap \bigcup a) = z \cap \bigcup a \in a.$$

  因此 $c \le a$。

**为何 $G$ 诱导出脱殊超幂嵌入 $j_G$**：
平稳集的一个核心性质是：**有限分解必留平稳支**——若 $a$ 是平稳集且 $a = a_0 \cup a_1$，则 $a_0$ 或 $a_1$ 必为平稳集。（反证：若 $a_0$ 错开由 $F_0 \colon (\bigcup a)^{\lt\omega} \to \bigcup a$ 生成的 club，$a_1$ 错开由 $F_1$ 生成的 club，则把 $F_0$ 与 $F_1$ 合成单个有限元函数即可生成一个同时避开 $a_0$ 与 $a_1$、从而避开 $a$ 的 club，与 $a$ 平稳矛盾！）
据此，对任意一阶公式 $\varphi(f_1, \dots, f_n)$ 与任意包含它们公共支集的 $a \in \mathbb{Q}_{\lt\delta}$，把 $a$ 按 $\varphi$ 真假拆成 $a = a_{\text{真}} \cup a_{\text{假}}$ 后，至少有一支仍平稳且 $\le a$；故“在支集上统一判定 $\varphi$ 真假”的条件集在 $\mathbb{Q}_{\lt\delta}$ 中稠密！由脱殊性，$G$ 必然命中稠密集，从而在 $\mathrm{Ult}(V, G)$ 上完整满足 Łoś 定理，常值函数映射 $x \mapsto [c_x]_G$ 成为初等嵌入 $j_G \colon V \to \mathrm{Ult}(V, G)$。

**为何需要 $\delta$ 为 Woodin 基数**：
上述 Łoś 定理只要求 $\delta$ 是不可达基数，但一般不可达基数无法排除 $\mathrm{Ult}(V, G)$ 中存在无穷降链 $[f_0]_G \ni_G [f_1]_G \ni_G \cdots$（即超幂非良基）！Woodin 基数的本质特征是存在一族局部强嵌入把任意预设函数 $f \colon \delta \to \delta$ 反射到极强程度；利用 Woodin 基数的这一反射/预饱和性质，Woodin 证明了 $\mathbb{Q}_{\lt\delta}$ 迫使 $\mathrm{Ult}(V, G)$ 不但**良基**（可塌缩为传递内模型 $M_G \subseteq V[G]$），而且在 $V[G]$ 中对任意长度 $\lt \delta$ 的序列封闭（${}^{\lt\delta} M_G \cap V[G] \subseteq M_G$），且 $\operatorname{crit}(j_G) = \omega_1^V$、$j_G(\omega_1^V) = \delta$。$\square$

</details>

**3.** 对比 Woodin 的 $\mathrm{HOD}$ 二分定理的“接近支”与“远离支”，并严格证明：若 $\delta$ 是可扩张基数且 $\lambda \gt \delta$ 是 $V$ 中的奇异基数，则两条分支在 $\mu = \lambda^+$ 处严格互斥（不可能同时成立）。

<details markdown="1">
<summary>点击显示答案</summary>

**两条分支的对比**：在 $\mathrm{ZFC}$ 下设 $\delta$ 是可扩张基数。
- **接近支（Close branch）**：对 $V$ 中每一个奇异基数 $\lambda \gt \delta$，$\lambda$ 在 $\mathrm{HOD}$ 中仍奇异，且 $(\lambda^+)^{\mathrm{HOD}} = \lambda^+$（$\mathrm{HOD}$ 紧贴 $V$，准确计算奇异基数后继）；
- **远离支（Far branch）**：$V$ 中每一个正则基数 $\kappa \ge \delta$ 在 $\mathrm{HOD}$ 中都是可测基数（$\mathrm{HOD}$ 远离 $V$，把 $V$ 的全部高阶正则基数都看作庞大无比的不可达/可测基数）。

**在 $\mu := \lambda^+$ 处严格互斥的证明**：
设 $\lambda \gt \delta$ 是 $V$ 中的任意奇异基数（例如 $\lambda = \aleph_\omega(\delta)$），记 $\mu := (\lambda^+)^V$。
1. 在 $V \models \mathrm{ZFC}$ 中，任何无限基数的后继基数都是**正则基数**（参看[第 1 章](./01-zfc-ordinals-cardinals-choice.md)），因此 $\mu \gt \lambda \gt \delta$ 是 $V$ 中的正则基数。
2. 假若**接近支**成立，则 $(\lambda^+)^{\mathrm{HOD}} = \lambda^+ = \mu$，由此 $\mu$ 在 $\mathrm{HOD}$ 中是一个**后继基数**（存在严格小于 $\mu$ 的最大基数 $\lambda$，故 $\mu$ 不是 $\mathrm{HOD}$ 中的极限基数）。
3. 假若**远离支**同时成立，因为 $\mu \ge \delta$ 是 $V$ 中的正则基数，故 $\mu$ 在 $\mathrm{HOD}$ 中是**可测基数**。
4. 但是由[第 2 章](./02-constructible-universe-l-and-hod.md)知 $\mathrm{HOD} \models \mathrm{ZFC}$，再由[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)知在 $\mathrm{ZFC}$ 中任何可测基数都必然是**强不可达基数**——特别地，必然是**强极限基数**（从而是极限基数），绝不可能是后继基数！

步骤 2 与步骤 4 直接矛盾，故两条分支在 $\mu = \lambda^+$ 处严格互斥。$\square$

</details>

**4.** 结合[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的纯 $\mathrm{ZF}$ 禁单射定理与[第 3 章](./03-forcing-independence-conservativity.md)的弱齐性力迫结论，严格证明：若内模型链满足 $\mathrm{HOD}^W \subseteq N \subseteq W$（其中 $W \models \mathrm{ZFC}$，$N \models \mathrm{ZF}$），且存在基数 $\lambda$ 使得 $\mu := (\lambda^+)^N$ 在 $N$ 中拥有一个 $\mu$-完备非主超滤 $U \in N$，则必有

$$(\lambda^+)^{\mathrm{HOD}^W} \lt (\lambda^+)^N \le (\lambda^+)^W.$$

并说明这一不等式为何直接关联到 $\mathrm{HOD}$ 二分定理的“远离支”。

<details markdown="1">
<summary>点击显示答案</summary>

分三步给出完全自洽的证明：

**第一步：证明 $(\lambda^+)^N \le (\lambda^+)^W$。**
反设 $(\lambda^+)^W \lt (\lambda^+)^N$。按基数后继的定义，在 $N$ 中存在从 $(\lambda^+)^W$ 到 $\lambda$ 的单射（或双射）；因为 $N \subseteq W$，这个映射同样存在于 $W$ 中，导致 $\lvert(\lambda^+)^W\rvert^W \le \lambda$，与 $(\lambda^+)^W$ 是 $W$ 中大于 $\lambda$ 的最小基数矛盾！故必有 $(\lambda^+)^N \le (\lambda^+)^W$。同理，由 $\mathrm{HOD}^W \subseteq N$ 立刻有 $(\lambda^+)^{\mathrm{HOD}^W} \le (\lambda^+)^N = \mu$。

**第二步：证明严格不等式 $(\lambda^+)^{\mathrm{HOD}^W} \lt \mu = (\lambda^+)^N$。**
反设 $(\lambda^+)^{\mathrm{HOD}^W} = \mu$。因为 $\mathrm{HOD}^W \models \mathrm{ZFC}$，在 $\mathrm{HOD}^W$ 中幂集 $\mathcal{P}(\lambda)^{\mathrm{HOD}^W}$ 可以良序化，且由 Cantor 定理其基数至少为 $(\lambda^+)^{\mathrm{HOD}^W} = \mu$！因此，在 $\mathrm{HOD}^W$ 中存在一个单射

$$f \colon \mu \hookrightarrow \mathcal{P}(\lambda)^{\mathrm{HOD}^W}.$$

因为 $\mathrm{HOD}^W \subseteq N$，该单射 $f$ 也属于 $N$，且其值域包含在 $\mathcal{P}(\lambda)^N$ 中，即在 $N$ 中存在单射 $f \colon \mu \hookrightarrow \mathcal{P}(\lambda)^N$！

下面在纯 $\mathrm{ZF}$ 内（即在 $N$ 中，完全不用 $\mathrm{AC}$！）导出矛盾（[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的纯 $\mathrm{ZF}$ 禁单射论证）：
对每一个 $\xi \lt \lambda$，在 $N$ 中定义 $A_\xi := \{\alpha \lt \mu : \xi \in f(\alpha)\} \subseteq \mu$。由于 $U \in N$ 是 $\mu$ 上的超滤，对每个 $\xi \lt \lambda$ 典范地定义

$$B_\xi := \begin{cases} A_\xi, & \text{若 } A_\xi \in U, \\ \mu \setminus A_\xi, & \text{若 } A_\xi \notin U. \end{cases}$$

注意序列 $\langle B_\xi : \xi \lt \lambda\rangle$ 完全典范、零选择公理，故属于 $N$，且每个 $B_\xi \in U$。因为 $\lambda \lt \mu$ 且 $U$ 是 $\mu$-完备的，其交集 $B := \bigcap_{\xi \lt \lambda} B_\xi$ 仍属于 $U$！因为 $U$ 非主，集合 $B$ 绝非单点集（也不为空），必包含至少两个相异序数 $\alpha \ne \beta$（均在 $B$ 中）。但对任意 $\xi \lt \lambda$：

$$\xi \in f(\alpha) \iff \alpha \in A_\xi \iff B_\xi = A_\xi \iff \beta \in A_\xi \iff \xi \in f(\beta),$$

故 $f(\alpha) = f(\beta)$，与 $f$ 单射矛盾！因此必有 $(\lambda^+)^{\mathrm{HOD}^W} \lt \mu = (\lambda^+)^N \le (\lambda^+)^W$。

**第三步：与 $\mathrm{HOD}$ 二分“远离支”的联系。**
若能从一个包含可测后继基数 $\mu = (\lambda^+)^N$ 的无选择典范模型 $N$ 出发，利用**弱齐性力迫** $\mathbb{P}$ 构造出恢复了 $\mathrm{ZFC}$ 的外宇宙 $W = N[G]$，则按[第 3 章](./03-forcing-independence-conservativity.md)的弱齐性定理自动有 $\mathrm{HOD}^W = \mathrm{HOD}^{N[G]} \subseteq N \subseteq W$！此时若 $\lambda \gt \delta$（$\delta$ 可扩张）在 $W$ 中是奇异基数，上式立刻给出 $(\lambda^+)^{\mathrm{HOD}^W} \lt (\lambda^+)^W$，直接打破 Woodin 二分的“接近支”，迫使 $W$ 落入**远离支**！$\square$

</details>

**5.** 从同一个满足 $\mathrm{AD}$ 的决定性内模型 $L(\mathbb{R})$ 出发，系统对比以下三个 $\mathrm{ZFC}$ 模型：（i）向内收缩的 $\mathrm{HOD}^{L(\mathbb{R})}$；（ii）向外做 $\mathbb{P}_{\max}$ 力迫得到的 $W := L(\mathbb{R})[G]$；（iii）在 $W$ 之上再做可数闭坍缩力迫 $\mathrm{Coll}(\omega_1^W, \omega_2^W)$ 得到的 $W[H]$。请逐一回答它们在四项指标上的异同：（a）是否满足 $\mathrm{AC}$；（b）是否保留 $L(\mathbb{R})$ 的全部实数；（c）$\omega_1$ 是否保持等于 $\omega_1^{L(\mathbb{R})}$；（d）$2^{\aleph_0}$ 的值（$\mathrm{CH}$ 真假）。

<details markdown="1">
<summary>点击显示答案</summary>

将三个模型与底层 $L(\mathbb{R}) \models \mathrm{ZF} + \mathrm{DC} + \mathrm{AD}$ 在四项指标上逐一对比如下：

| 指标 | $\mathrm{HOD}^{L(\mathbb{R})}$（向内收缩） | $W = L(\mathbb{R})[G]_{\mathbb{P}_{\max}}$（向外力迫） | $W[H] = W[\mathrm{Coll}(\omega_1^W, \omega_2^W)]$（再坍缩） |
| :--- | :--- | :--- | :--- |
| （a）是否满足 $\mathrm{AC}$ | 是（$\mathrm{HOD} \models \mathrm{ZFC}$） | 是（Woodin 定理） | 是（力迫保持 $\mathrm{ZFC}$） |
| （b）保留 $L(\mathbb{R})$ 全部实数 | **否**（仅保留 $L(\mathbb{R})$ 中可数个实数） | **是**（$\mathbb{R}^W = \mathbb{R}^{L(\mathbb{R})}$） | **是**（$\mathbb{R}^{W[H]} = \mathbb{R}^W = \mathbb{R}^{L(\mathbb{R})}$） |
| （c）$\omega_1$ 是否等于 $\omega_1^{L(\mathbb{R})}$ | **否**（$\omega_1^{\mathrm{HOD}^{L(\mathbb{R})}} \lt \omega_1^{L(\mathbb{R})}$） | **是**（$\omega_1^W = \omega_1^{L(\mathbb{R})}$） | **是**（$\omega_1^{W[H]} = \omega_1^W = \omega_1^{L(\mathbb{R})}$） |
| （d）$2^{\aleph_0}$ 的值（$\mathrm{CH}$ 真假） | $2^{\aleph_0} = \aleph_1$（$\mathrm{CH}$ 与 $\mathrm{GCH}$ 皆真） | $2^{\aleph_0} = \aleph_2$（$\neg\mathrm{CH}$，且满足公理 $(*)$） | $2^{\aleph_0} = \aleph_1$（$\mathrm{CH}$ 翻回真，公理 $(*)$ 失效） |

**核心推导与洞见**：
1. 在 $\mathrm{HOD}^{L(\mathbb{R})}$ 中，$\omega_1^{L(\mathbb{R})}$ 既然是 $L(\mathbb{R})$ 中的可测基数，按纯 $\mathrm{ZF}$ 禁单射论证它在 $\mathrm{HOD}^{L(\mathbb{R})}$ 中必是强不可达基数，因而 $\omega_1^{\mathrm{HOD}^{L(\mathbb{R})}} \lt \omega_1^{L(\mathbb{R})}$，且 $\mathrm{HOD}^{L(\mathbb{R})}$ 丢掉了 $L(\mathbb{R})$ 中绝大多数实数，才换得 $\mathrm{GCH}$。
2. $\mathbb{P}_{\max}$ 在 $L(\mathbb{R})$ 上不添加任何新实数也不坍缩 $\omega_1$，在完整保留 $\mathbb{R}^{L(\mathbb{R})}$ 的同时令 $H(\omega_2)$ 达到 $\Pi_2$-极大性，从而强制 $2^{\aleph_0} = \aleph_2$。
3. 施加 $\mathrm{Coll}(\omega_1^W, \omega_2^W)$ 是**$\omega_1$-闭（可数闭）力迫**（[第 3 章](./03-forcing-independence-conservativity.md)），因此既不添新实数也不坍缩 $\omega_1$；但它添进了一条满射 $\omega_1^W \twoheadrightarrow \omega_2^W$，把原本大小为 $\omega_2^W$ 的同一个实数集 $\mathbb{R}^{L(\mathbb{R})}$ 重新排列成大小为 $\aleph_1$ 的集合，令 $\mathrm{CH}$ 重新为真！这证明 $\mathrm{CH}$ 的真假取决于 $\mathcal{P}(\omega_1)$ 的组合结构，而非实数本身的多少。$\square$

</details>

---

## 8. 参考

- P. B. Larson, *The Stationary Tower: Notes on a Course by W. Hugh Woodin* (AMS University Lecture Series, Vol. 32, 2004)：系统推导 Jech 平稳集、可数与完整平稳塔 $\mathbb{Q}_{\lt\delta}, \mathbb{P}_{\lt\delta}$、脱殊超幂良基性与 $L(\mathbb{R})$ 脱殊绝对性。
- W. H. Woodin, *The Axiom of Determinacy, Forcing Axioms, and the Nonstationary Ideal* (2nd rev. ed., de Gruyter, 2010)：$\mathbb{P}_{\max}$ 力迫、公理 $(*)$ 与 $2^{\aleph_0} = \aleph_2$ 的奠基专著。
- W. H. Woodin, *Suitable Extender Models I & II*, Journal of Mathematical Logic 10 (2010), 101–339 & 11 (2011), 115–436：弱扩张模型、大基数普适吸收定理、$\mathrm{HOD}$ 二分定理与 Ultimate-$L$ 纲领的原始论文。
- J. R. Steel, *An Outline of Inner Model Theory*, in *Handbook of Set Theory* (Springer, 2010), pp. 1595–1684：从 $L[U]$ 到扩张子模型 $L[\vec{E}]$ 与 $\mathrm{HOD}^{L(\mathbb{R})}$ 分析的权威综述。
- P. Koellner, *The Continuum Hypothesis* & *Large Cardinals and Determinacy*, *Stanford Encyclopedia of Philosophy*：关于 $\mathrm{CH}$、Ultimate-$L$、公理 $(*)$ 与多宇宙观哲学争论的清晰导览。
- D. Asperó & R. Schindler, *Martin's Maximum++ implies Woodin's Axiom $(*)$*, Annals of Mathematics 193 (2021), 793–835：证明 $\mathrm{MM}^{++} \implies (*)$ 的里程碑论文。
