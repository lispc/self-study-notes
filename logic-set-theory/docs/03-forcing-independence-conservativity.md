# 力迫法（Forcing）：脱殊扩张、CH 独立性与二阶算术保守性

> **路线图位置**：数理逻辑与公理集合论 · 第一部分（公理集合论、内模型与力迫法）· 第 3 章
> **前置知识**：[第 1 章 公理集合论 ZFC、序数、基数与选择公理光谱](./01-zfc-ordinals-cardinals-choice.md)、[第 2 章 哥德尔可构造宇宙 $L$、$\mathrm{HOD}$ 与相对一致性](./02-constructible-universe-l-and-hod.md)、[拓扑学第 1 章 点集拓扑基础](../../topology/docs/01-point-set-topology.md)（稠密集与 Baire 纲直觉）、[数论第 25 章 希尔伯特第十问题与丢番图可判定性](../../number-theory/docs/25-hilbert-tenth-problem-diophantine-decidability.md)（形式系统与相对一致性背景）。
> **学习目标**：彻底掌握 Paul Cohen 发明的**力迫法（Forcing）**核心机制——从可数传递模型 $M$、力迫偏序集 $(\mathbb{P}, \le, \mathbf{1})$、稠密集与 $M$-脱殊滤子 $G$（含 Rasiowa–Sikorski 引理及无原子时的 $G \notin M$），到 $\mathbb{P}$-名称、脱殊扩张 $M[G]$ 与力迫基本定理（可定义性引理与真值引理）；精通**可数链条件（c.c.c.）保基数定理**与有限集**$\Delta$-系统引理**的完整证明，亲手走通 **Cohen 证 $\neg\mathrm{CH}$** 与**连续统假设独立性**；掌握**$\kappa$-闭力迫**不添新短序列的机制与可数闭坍缩 $\mathrm{Coll}(\omega_1, \omega_2^M)$ 如何“不添一个实数却令 $\mathrm{CH}$ 复活”，并应用这一技术与相对 $\mathrm{HOD}$ 完整证明 **$\mathrm{ZFC}$ 对 $\mathrm{ZF}+\mathrm{DC}$ 的二阶算术保守性定理**；最后掌握**弱齐性力迫（weakly homogeneous forcing）**的齐性定理及其奠基性推论 $\mathrm{HOD}^{M[G]} \subseteq M$，为[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)与[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)铺平道路。

---

## 1. 一句话总结

**哥德尔用可构造宇宙 $L$ 把集合宇宙“往里削瘦”证明了 $\mathrm{CH}$ 与 $\mathrm{ZFC}$ 相容，但任何“往里削瘦”都无法否定 $\mathrm{CH}$；1963 年 Paul Cohen 发明的力迫法反其道而行之——在可数传递模型 $M$ 外精准“嫁接”一个绕开一切 $M$-内障碍的脱殊滤子 $G$，把宇宙向外扩张为 $M[G] \models \mathrm{ZFC}$。借助可数链条件（c.c.c.）保基数、$\kappa$-闭力迫控新实数、以及弱齐性对称压制 $\mathrm{HOD}^{M[G]} \subseteq M$，力迫法不仅一举确立了 $\mathrm{CH}$ 的独立性，更成为证明 $\mathrm{ZFC}$ 对二阶算术保守性与解剖现代内模型边界的万能手术刀。**

---

## 2. 力迫法的直觉与核心机制：偏序集、脱殊滤子与名称

### 2.1 为什么必须“向外扩张”？以及可数传递模型的有穷辩护

在[第 2 章](./02-constructible-universe-l-and-hod.md)中，我们构造了哥德尔可构造宇宙 $L$，证明 $L \models \mathrm{ZFC} + \mathrm{GCH}$。为什么不能如法炮制，再定义一个“内模型”来证明 $\neg\mathrm{CH}$ 与 $\mathrm{ZFC}$ 相容？

原因一针见血：**$L$ 是包含全体序数的最小传递内模型**。如果原宇宙恰好就是 $V = L$，那么 $V$ 里根本不存在任何更小的传递内模型——无论你怎么在 $L$ 内部做“截取”，拿到的还是 $L$ 本身，里面的 $\mathrm{CH}$ 岿然不动！因此，要构造一个满足 $\mathrm{ZFC} + \neg\mathrm{CH}$ 的模型，唯一出路是把给定的模型 $M$ **向外扩张**成一个更大的传递模型 $M[G] \supsetneq M$，往里面塞进至少 $\aleph_2^M$ 个新实数，同时又绝不能把 $\omega_1^M$ 或 $\omega_2^M$ 压扁成可数序数。

**如何合法地从“可数传递模型 $M \models \mathrm{ZFC}$”出发？**

按直觉，我们想从整个宇宙 $V$ 开始往外加新集合——可 $V$ 已经包罗万象，上哪去找“不在 $V$ 里的 $G$”？力迫法的标准舞台是先取一个**可数传递模型（countable transitive model, c.t.m.）** $M \models \mathrm{ZFC}$：由于 $M$ 只是整个宇宙 $V$ 中的一个**可数集合**，在 $M$ 之外有无穷无尽的富余空间来构造新对象 $G \notin M$。

初学者常在此处产生一个敏锐的逻辑疑虑：“$\mathrm{ZFC}$ 本身连‘存在传递模型 $M \models \mathrm{ZFC}$’都证不出来（那需要更强的相容性假设，见[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)的不可达基数），凭什么假定 c.t.m. 存在来证相对一致性 $\mathrm{Con}(\mathrm{ZFC}) \implies \mathrm{Con}(\mathrm{ZFC} + \neg\mathrm{CH})$？”

答案正是[第 2 章](./02-constructible-universe-l-and-hod.md)已备好的**反映原理 + 向下 Löwenheim–Skolem + Mostowski 塌缩三连击**：

**1.** 假设反过来 $\mathrm{ZFC} + \neg\mathrm{CH}$ 矛盾。因为任何形式证明都只用到**有限条**公理，故存在某个有限子理论 $T_0 \subseteq \mathrm{ZFC}$ 使得 $T_0 + \neg\mathrm{CH} \vdash \bot$。

**2.** 在力迫构造中，要保证 $M[G] \models T_0 + \neg\mathrm{CH}$，我们只需要基础模型 $M$ 满足某个足够大但依然**有限**的子理论 $T_1 \subseteq \mathrm{ZFC}$。

**3.** 而在 $\mathrm{ZFC}$ 内部，对任意有限条公理 $T_1$，由 Lévy 反映原理存在足够大的 $V_\alpha \models T_1$；再取其可数初等子结构 $X \prec V_\alpha$（向下 Löwenheim–Skolem 定理）并做 Mostowski 塌缩，便在 $\mathrm{ZFC}$ 内直接造出一个**满足 $T_1$ 的可数传递集合 $M$**！随后在 $M$ 上施行力迫得到 $M[G] \models T_0 + \neg\mathrm{CH}$，立刻在 $\mathrm{ZFC}$ 内导出矛盾！

因此，下文在写作时均假设 $M$ 是 $\mathrm{ZFC}$ 的可数传递模型（以省去繁琐的有限子理论记号），而每一次相对一致性定理在元数学层面都拥有完全有穷、不依赖任何额外公理的严格辩护。

### 2.2 力迫偏序集、稠密集与 $M$-脱殊滤子

力迫的直觉就像“用有限（或受控）的近似碎片逐步拼出一个未知的新对象 $G$”。每一块碎片都给出关于 $G$ 的一部分确定信息；碎片越多，信息越强。

**定义（力迫偏序集）**：一个**力迫偏序集（forcing poset）**是三元组 $(\mathbb{P}, \le, \mathbf{1})$，其中 $\le$ 是 $\mathbb{P}$ 上的偏序（或预序，自反且传递），$\mathbf{1} \in \mathbb{P}$ 是最大元（对一切 $p \in \mathbb{P}$ 皆有 $p \le \mathbf{1}$）。

> **方向约定（务必牢记）**：本文遵循 Kunen 与 Jech 教材的集合论惯例——**$q \le p$ 读作“$q$ 比 $p$ 更强（stronger）”或“$q$ 是 $p$ 的扩张（extension）”**，表示 $q$ 携带比 $p$ 更多、更细的约束信息；$\mathbf{1}$ 则是“零信息”的平凡条件。例如当条件是有限偏函数时，$q \le p$ 就是函数扩张 $q \supseteq p$。

基于偏序集 $(\mathbb{P}, \le, \mathbf{1})$，引入四个核心组合概念：

**1. 相容与不相容**：若存在 $r \in \mathbb{P}$ 满足 $r \le p$ 且 $r \le q$，称 $p$ 与 $q$ **相容（compatible）**，记作 $p \parallel q$（表示两份信息没有矛盾，可合并）；否则称 $p$ 与 $q$ **不相容（incompatible）**，记作 $p \perp q$。

**2. 反链（antichain）**：子集 $A \subseteq \mathbb{P}$ 称为反链，如果其中任意两个不同元素两两不相容（$\forall p, q \in A,\, p \ne q \implies p \perp q$）。

**3. 稠密集（dense set）**：子集 $D \subseteq \mathbb{P}$ 称为**稠密的**，如果对任意 $p \in \mathbb{P}$，都存在 $q \in D$ 满足 $q \le p$（任何信息都可以被进一步细化到满足性质 $D$）。类似地，称 $D$ **在 $p$ 下方稠密**，如果对任意 $r \le p$ 都存在 $q \in D$ 满足 $q \le r$。

**4. 滤子与 $M$-脱殊滤子**：子集 $G \subseteq \mathbb{P}$ 称为**滤子（filter）**，若它满足三条：
- 非空：$\mathbf{1} \in G$；
- 向上封闭：$p \in G$ 且 $p \le q \implies q \in G$（接受强信息就接受它蕴含的一切弱信息）；
- 内部相容：对任意 $p, q \in G$，存在 $r \in G$ 使得 $r \le p$ 且 $r \le q$（滤子中任意两条信息皆可在滤子内统一细化，绝不自相矛盾）。

设 $\mathbb{P} \in M$。滤子 $G \subseteq \mathbb{P}$ 称为**$M$-脱殊的（$M$-generic）**，如果对每一个属于 $M$ 的稠密集 $D \subseteq \mathbb{P}$，皆有

$$G \cap D \ne \emptyset.$$

从[点集拓扑](../../topology/docs/01-point-set-topology.md)的角度看，每个稠密集 $D \in M$ 就像一个稠密开集，而“命中 $M$ 中所有稠密集”正是 Baire 纲定理精神的集合论化身——$G$ 避开了 $M$ 能辨识出的一切“特殊/贫瘠”约束，因而是纯粹“典型/脱殊（generic）”的。

**引理（Rasiowa–Sikorski 引理与非平凡性）**：设 $M$ 是可数传递模型，$\mathbb{P} \in M$ 是力迫偏序集。

**1.（存在性）** 对任意 $p_0 \in \mathbb{P}$，存在 $M$-脱殊滤子 $G \subseteq \mathbb{P}$ 满足 $p_0 \in G$。

**2.（跳出 $M$）** 称 $\mathbb{P}$ 是**无原子的（atomless / splitting）**，如果对任意 $p \in \mathbb{P}$ 都存在两个不相容的扩张 $q_1, q_2 \le p$（$q_1 \perp q_2$）。若 $\mathbb{P} \in M$ 无原子，则任何 $M$-脱殊滤子 $G$ 必满足 **$G \notin M$**。

*证明*：**1.** 因为 $M$ 是可数集，$M$ 中所有 $\mathbb{P}$ 的稠密集构成的族至多可数，在 $V$ 中将其枚举为 $\{D_n : n \in \omega\}$。从给定的 $p_0$ 出发做递归：已知 $p_n \in \mathbb{P}$，因 $D_n$ 稠密，必可选出 $p_{n+1} \in D_n$ 满足 $p_{n+1} \le p_n$。令

$$G := \bigl\{q \in \mathbb{P} : \exists n \in \omega\,(p_n \le q)\bigr\}.$$

容易验证：$p_0 \in G$（故 $\mathbf{1} \in G$）；若 $q \in G$ 且 $q \le r$，则由 $p_n \le q \le r$ 得 $r \in G$；若 $q, r \in G$，取 $p_m \le q, p_n \le r$ 并令 $k = \max(m, n)$，则 $p_k \in G$ 且 $p_k \le q, r$；最后对每个 $n \in \omega$ 皆有 $p_{n+1} \in G \cap D_n$。故 $G$ 是含 $p_0$ 的 $M$-脱殊滤子。

**2.** 反设 $G \in M$。因为 $\mathbb{P} \in M$ 且 $G \in M$，差集 $D := \mathbb{P} \setminus G$ 也属于 $M$。我们来验证 $D$ 稠密：任取 $p \in \mathbb{P}$，由无原子性，存在 $q_1, q_2 \le p$ 满足 $q_1 \perp q_2$。由于 $G$ 是滤子，内部任意两元素必须相容，故 $q_1$ 与 $q_2$ 不可能同时属于 $G$；于是至少有一个落在 $D = \mathbb{P} \setminus G$ 中，且它 $\le p$。因此 $D \in M$ 是稠密集，按脱殊性必有 $G \cap (\mathbb{P} \setminus G) \ne \emptyset$，荒谬！故 $G \notin M$。$\square$

### 2.3 $\mathbb{P}$-名称与脱殊扩张 $M[G]$

现在我们手里有了 $M$ 和一个跳出 $M$ 的脱殊滤子 $G \notin M$。如何把 $M$ 和 $G$ 一起装进一个**最小的满足 $\mathrm{ZFC}$ 的传递模型 $M[G]$**？Cohen 的天才想法是：虽然 $M$ 看不到真正的 $G$，但 $M$ 可以预先为扩张宇宙里的每一个潜在集合写好一份**蓝图（名称）**——蓝图里逐项注明“假如条件 $p$ 将来真的落进 $G$，那么这份蓝图对应的集合就包含某张子蓝图所解释出来的元素”。

**定义（$\mathbb{P}$-名称与解释）**：在 $M$ 内部，通过超限递归定义**$\mathbb{P}$-名称（$\mathbb{P}$-name）**的类 $M^{\mathbb{P}}$：集合 $\tau \in M$ 是一个 $\mathbb{P}$-名称，当且仅当 $\tau$ 是形如 $(\sigma, p)$ 的有序对的集合，其中 $\sigma$ 是 $\mathbb{P}$-名称且 $p \in \mathbb{P}$。更严格地，在 $M$ 内按序数 $\alpha$ 定义累积层次

$$V_0^{\mathbb{P}} = \emptyset, \qquad V_{\alpha+1}^{\mathbb{P}} = \mathcal{P}\bigl(V_\alpha^{\mathbb{P}} \times \mathbb{P}\bigr), \qquad V_\lambda^{\mathbb{P}} = \bigcup_{\alpha \lt \lambda} V_\alpha^{\mathbb{P}} \;(\lambda\text{ 为极限序数}),$$

并令 $M^{\mathbb{P}} := \bigcup_{\alpha \in \mathrm{Ord}^M} (V_\alpha^{\mathbb{P}})^M$。

给定 $M$-脱殊滤子 $G \subseteq \mathbb{P}$，在外部宇宙 $V$ 中对 $\tau \in M^{\mathbb{P}}$ 的良基秩做递归，定义 $\tau$ 在 $G$ 下的**赋值（evaluation）** $\tau^G$：

$$\tau^G := \bigl\{\sigma^G : \exists p \in G\,\bigl((\sigma, p) \in \tau\bigr)\bigr\}.$$

全体名称赋值所构成的集合称为**脱殊扩张（generic extension）**：

$$M[G] := \bigl\{\tau^G : \tau \in M^{\mathbb{P}}\bigr\}.$$

两类最常用的典范名称立刻确认 $M[G]$ 确实同时包含 $M$ 与 $G$：

**1. 基础模型元素的典范名称（check name）**：对每个 $x \in M$，按 $\in$-递归定义

$$\check{x} := \bigl\{(\check{y}, \mathbf{1}) : y \in x\bigr\} \in M^{\mathbb{P}}.$$

由于 $\mathbf{1} \in G$，对 $x$ 的 $\in$-归纳立刻给出 $\check{x}^G = \{\check{y}^G : y \in x\} = \{y : y \in x\} = x$，故 **$M \subseteq M[G]$**。

**2. 脱殊滤子的典范名称**：定义

$$\dot{G} := \bigl\{(\check{p}, p) : p \in \mathbb{P}\bigr\} \in M^{\mathbb{P}}.$$

直接展开赋值即得 $\dot{G}^G = \{\check{p}^G : p \in G\} = \{p : p \in G\} = G$，故 **$G \in M[G]$**。

再看 $M[G]$ 的三条立即可证的结构性质：

**1. 传递性**：若 $u \in \tau^G$，则存在 $(\sigma, p) \in \tau$（$p \in G$）使 $u = \sigma^G \in M[G]$，故 $M[G]$ 是传递集。

**2. 序数严格不变（$\mathrm{Ord}^{M[G]} = \mathrm{Ord}^M$）**：对任意 $\tau \in M^{\mathbb{P}}$，按 $\operatorname{rank}(\tau)$ 归纳即知 $\operatorname{rank}(\tau^G) \le \operatorname{rank}(\tau)$（因为若 $(\sigma, p) \in \tau$，按 Kuratowski 有序对定义有 $\operatorname{rank}(\sigma) \lt \operatorname{rank}((\sigma, p)) \lt \operatorname{rank}(\tau)$，故 $\operatorname{rank}(\sigma^G) \le \operatorname{rank}(\sigma) \lt \operatorname{rank}(\tau)$，取上确界得 $\operatorname{rank}(\tau^G) \le \operatorname{rank}(\tau)$）。既然每个 $\tau \in M$ 的秩都在 $\mathrm{Ord}^M$ 中，任何 $\tau^G$ 的秩都不会超过 $\mathrm{Ord}^M$，所以 **$M[G]$ 绝不产生任何新序数**！

**3. 极小性**：若 $N$ 是任意满足 $M \subseteq N$ 且 $G \in N$ 的传递 $\mathrm{ZF}$ 模型，则赋值递归 $\tau \mapsto \tau^G$ 在 $N$ 内绝对可做，故 $M[G] \subseteq N$。换言之，$M[G]$ 是包含 $M$ 与 $G$ 的最小传递 $\mathrm{ZF}$ 模型！

### 2.4 力迫关系 $\Vdash$ 与力迫基本定理

虽然 $M$ 看不到 $G$，但 $M$ 居然能通过一个完全定义在 $M$ 内部的句法关系“$p \Vdash \varphi(\tau_1, \dots, \tau_n)$”（读作“条件 $p$ **力迫（forces）** $\varphi(\tau_1, \dots, \tau_n)$”）来精确预言 $M[G]$ 中发生的一切真理！

语义上，我们希望 $p \Vdash \varphi(\tau_1, \dots, \tau_n)$ 表达的是：“只要脱殊滤子 $G$ 包含 $p$，就必有 $M[G] \models \varphi(\tau_1^G, \dots, \tau_n^G)$”。为了避免循环依赖 $G$，在 $M$ 内部按公式复杂度直接递归定义句法力迫关系 $p \Vdash \varphi(\tau_1, \dots, \tau_n)$：

**1. 原子公式（对名称秩同时做超限递归）**：
- $p \Vdash \tau_1 = \tau_2$ 当且仅当对一切 $(\sigma, r) \in \tau_1$，集合 $\{q \le p : q \le r \implies \exists (\rho, s) \in \tau_2\,(q \le s \land q \Vdash \sigma = \rho)\}$ 在 $p$ 下方稠密，且交换 $\tau_1, \tau_2$ 亦然；
- $p \Vdash \tau_1 \in \tau_2$ 当且仅当集合 $\{q \le p : \exists (\sigma, r) \in \tau_2\,(q \le r \land q \Vdash \tau_1 = \sigma)\}$ 在 $p$ 下方稠密。

**2. 联结词与量词（对公式长度归纳）**：
- $p \Vdash (\varphi \land \psi)$ 当且仅当 $p \Vdash \varphi$ 且 $p \Vdash \psi$；
- $p \Vdash \neg\varphi$ 当且仅当**不存在** $q \le p$ 满足 $q \Vdash \varphi$；
- $p \Vdash \exists x\,\varphi(x, \vec{\tau})$ 当且仅当集合 $\{q \le p : \exists \sigma \in M^{\mathbb{P}}\,(q \Vdash \varphi(\sigma, \vec{\tau}))\}$ 在 $p$ 下方稠密。

（其余联结词 $\lor, \to, \forall$ 按标准逻辑等价归约。）

由此我们得到整座力迫大厦的基石——

**定理（力迫基本定理，Cohen 1963）**：设 $M$ 是 $\mathrm{ZFC}$ 的可数传递模型，$\mathbb{P} \in M$ 是力迫偏序集，$G$ 是 $M$-脱殊滤子。对任意集合论公式 $\varphi(x_1, \dots, x_n)$ 与名称 $\tau_1, \dots, \tau_n \in M^{\mathbb{P}}$：

**1.（可定义性引理，Definability Lemma）** 关系

$$\bigl\{(p, \tau_1, \dots, \tau_n) \in \mathbb{P} \times (M^{\mathbb{P}})^n : p \Vdash \varphi(\tau_1, \dots, \tau_n)\bigr\}$$

在基础模型 $M$ 中是**一阶可定义的**（以 $\mathbb{P}$ 为参数）。

**2.（真值引理，Truth Lemma）**

$$M[G] \models \varphi(\tau_1^G, \dots, \tau_n^G) \iff \exists p \in G\,\bigl(p \Vdash \varphi(\tau_1, \dots, \tau_n)\bigr).$$

**3.（语义等价）** $p \Vdash \varphi(\tau_1, \dots, \tau_n)$ 当且仅当对**一切**包含 $p$ 的 $M$-脱殊滤子 $H$，皆有 $M[H] \models \varphi(\tau_1^H, \dots, \tau_n^H)$。

**4.（公理保持）** $M[G] \models \mathrm{ZFC}$。（若基础模型仅满足 $M \models \mathrm{ZF}$，则力迫基本定理与 $M[G] \models \mathrm{ZF}$ 依然完全成立，上述全过程均不依赖 $\mathrm{AC}$！）

**为什么 $M[G]$ 依然满足 $\mathrm{ZFC}$？（四大关键公理的核心机制）**

- **分离公理**：给定 $\tau^G$ 与公式 $\varphi(x, \vec{\rho}^G)$，在 $M$ 内利用可定义性引理直接造出子集名称 $\sigma := \{(\pi, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash (\pi \in \tau \land \varphi(\pi, \vec{\rho}))\} \in M^{\mathbb{P}}$，由真值引理立得 $\sigma^G = \{x \in \tau^G : M[G] \models \varphi(x, \vec{\rho}^G)\} \in M[G]$。
- **幂集公理**：给定 $\tau^G$，其任意子集 $X \subseteq \tau^G$ 都可由一个只使用 $\operatorname{dom}(\tau) := \{\pi : \exists r\,((\pi, r) \in \tau)\}$ 中子名称的**规整子集名称** $\sigma \subseteq \operatorname{dom}(\tau) \times \mathbb{P}$ 解释出来（只需令 $\sigma = \{(\pi, p) \in \operatorname{dom}(\tau) \times \mathbb{P} : p \Vdash \pi \in \dot{X}\}$！）。于是名称 $\mathcal{P}_{\mathbb{P}}(\tau) := \{(\sigma, \mathbf{1}) : \sigma \in \mathcal{P}^M(\operatorname{dom}(\tau) \times \mathbb{P})\} \in M^{\mathbb{P}}$ 解释出包含 $\mathcal{P}^{M[G]}(\tau^G)$ 的集合，再配合分离公理即得幂集！注意这一步只需要 $M$ 里的幂集公理，完全不需要 $\mathrm{AC}$。
- **替换公理**：在 $M$ 中利用可定义性引理与 $M$ 内的替换公理，把每个 $(\pi, p)$ 所力迫出的像名称的最小秩收集起来取上界 $\theta \in \mathrm{Ord}^M$，从而把全部像名称装进同一个集合 $(V_\theta^{\mathbb{P}})^M$。
- **选择公理（当 $M \models \mathrm{ZFC}$ 时）**：给定任意 $\tau^G \in M[G]$，因为 $\operatorname{dom}(\tau) \in M$ 且 $M \models \mathrm{AC}$，在 $M$ 中存在序数 $\alpha$ 与满射 $f\colon \alpha \twoheadrightarrow \operatorname{dom}(\tau)$。在 $M[G]$ 中令 $g(\xi) := (f(\xi))^G$，则 $g$ 给出序数 $\alpha$ 到包含 $\tau^G$ 的集合的满射，从而诱导 $\tau^G$ 上的良序！

---

## 3. 保基数机器与 Cohen 证 $\neg\mathrm{CH}$

### 3.1 为什么力迫会意外压扁基数？

扩张模型 $M[G] \supseteq M$ 往宇宙里添加了新函数。回忆[第 1 章](./01-zfc-ordinals-cardinals-choice.md)，序数 $\kappa$ 是基数当且仅当不存在从更小序数 $\alpha \lt \kappa$ 到 $\kappa$ 的满射。添加新函数**绝不会把非基数变成基数**，却完全可能**把 $M$ 里的基数压扁成非基数**！

**反面教材——Lévy 坍缩 $\mathrm{Coll}(\omega, \omega_1^M)$**：在 $M$ 内令 $\mathbb{P} = \mathrm{Coll}(\omega, \omega_1^M)$ 为全体从 $\omega$ 到 $\omega_1^M$ 的**有限偏函数**（即 $\operatorname{dom}(p) \subset \omega$ 有限、$\operatorname{ran}(p) \subseteq \omega_1^M$），按反包含排序：$q \le p \iff q \supseteq p$，最大元 $\mathbf{1} = \emptyset$。对每个 $n \in \omega$ 与 $\alpha \lt \omega_1^M$，集合

$$D_n = \{p \in \mathbb{P} : n \in \operatorname{dom}(p)\}, \qquad E_\alpha = \{p \in \mathbb{P} : \alpha \in \operatorname{ran}(p)\}$$

全都是 $M$ 中的稠密集！于是对任意 $M$-脱殊滤子 $G$，并集 $f = \bigcup G \in M[G]$ 是一个从 $\omega$ 到 $\omega_1^M$ 的**满射**！结果：$M$ 里堂堂不可数基数 $\omega_1^M$，在 $M[G]$ 里瞬间坍缩成了一个可数序数！

如果我们在证 $\neg\mathrm{CH}$ 时不小心把 $\omega_2^M$ 坍缩成了 $\omega_1^{M[G]}$，那么即便塞进了 $\omega_2^M$ 个新实数，在 $M[G]$ 看来依然只有 $\aleph_1^{M[G]}$ 个实数——功亏一篑！因此，力迫法必须配备一套精密的**保基数机器**。

先看一条共尾性与基数的简洁联系：在 $M[G] \supseteq M$ 中，因为新共尾序列只可能拉低共尾性，总有 $\operatorname{cf}^{M[G]}(\alpha) \le \operatorname{cf}^M(\alpha)$。如果一个力迫**保持一切序数的共尾性**（$\forall \alpha \in \mathrm{Ord}^M,\, \operatorname{cf}^{M[G]}(\alpha) = \operatorname{cf}^M(\alpha)$），则它**自动保持一切基数**！因为一切正则基数显然保持正则从而仍是基数；而任何无限极限基数 $\lambda$ 在 $M \models \mathrm{ZFC}$ 中都是其下方无穷多后继基数（它们全是正则基数！）的上确界，既然那些正则基数在 $M[G]$ 中仍是基数，它们的上确界 $\lambda$ 也必然仍是基数。

### 3.2 可数链条件（c.c.c.）保一切基数与共尾性

**定义（可数链条件，c.c.c.）**：称力迫偏序集 $\mathbb{P}$ 满足**可数链条件（countable chain condition, 简称 c.c.c.）**，如果 $\mathbb{P}$ 的每一个**反链**都是至多可数的。

（注：历史遗留术语中“chain”实际上指偏序集里的*反链*——源自 Suslin 线与完备布尔代数中两两不交非零元的传统叫法。检验 $\mathrm{Coll}(\omega, \omega_1^M)$ 立知它**不满足** c.c.c.：集合 $\{\{(0, \alpha)\} : \alpha \lt \omega_1^M\}$ 就是一个大小为 $\aleph_1^M$ 的不可数反链！）

下面这条引理揭示了 c.c.c. 的全部威力：虽然扩张模型里冒出了新函数，但基础模型总能用“可数个候选值”把新函数在每一点的取值死死罩住！

**引理（c.c.c. 可数逼近引理）**：设 $\mathbb{P} \in M$ 在 $M$ 内满足 c.c.c.，$A, B \in M$，且 $f \in M[G]$ 是函数 $f\colon A \to B$。则存在**属于 $M$** 的函数 $F\colon A \to \mathcal{P}(B)$，使得对一切 $a \in A$，皆有

$$f(a) \in F(a) \qquad \text{且} \qquad \lvert F(a) \rvert^M \le \aleph_0.$$

*证明*：取 $f$ 的名称 $\dot{f} \in M^{\mathbb{P}}$，由真值引理选出 $p_0 \in G$ 使得 $p_0 \Vdash \text{“}\dot{f}\colon \check{A} \to \check{B}\text{ 是函数”}$。在 $M$ 内部，利用可定义性引理定义函数 $F\colon A \to \mathcal{P}(B)$ 为

$$F(a) := \bigl\{b \in B : \exists q \le p_0\,\bigl(q \Vdash \dot{f}(\check{a}) = \check{b}\bigr)\bigr\}.$$

首先，对任意 $a \in A$，因为 $M[G] \models f(a) = b$（记 $b = f(a)$），由真值引理存在 $r \in G$ 力迫 $\dot{f}(\check{a}) = \check{b}$；由于 $p_0, r \in G$，存在公共扩张 $q \in G$ 满足 $q \le p_0, r$，故 $q \Vdash \dot{f}(\check{a}) = \check{b}$，从而 $f(a) \in F(a)$。

其次，证明 $\lvert F(a) \rvert^M \le \aleph_0$：在 $M$ 中利用选择公理，对每个 $b \in F(a)$ 挑出一个见证条件 $q_b \le p_0$ 使 $q_b \Vdash \dot{f}(\check{a}) = \check{b}$。若 $b_1, b_2 \in F(a)$ 且 $b_1 \ne b_2$，则必有 $q_{b_1} \perp q_{b_2}$——否则公共扩张 $r \le q_{b_1}, q_{b_2}$ 会同时力迫 $\dot{f}(\check{a}) = \check{b}_1$ 与 $\dot{f}(\check{a}) = \check{b}_2$，推出 $\check{b}_1 = \check{b}_2$，矛盾！因此 $\{q_b : b \in F(a)\} \in M$ 是 $\mathbb{P}$ 的一条反链。按 c.c.c.，这条反链在 $M$ 中至多可数，故 $\lvert F(a) \rvert^M \le \aleph_0$。$\square$

**定理（c.c.c. 保一切基数与共尾性）**：若 $\mathbb{P} \in M$ 在 $M$ 中满足 c.c.c.，则对任意极限序数 $\lambda \in \mathrm{Ord}^M$ 皆有 $\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$；从而 $M[G]$ 与 $M$ 拥有**完全相同的基数与共尾性**（对一切 $\alpha \in \mathrm{Ord}^M$，皆有 $\aleph_\alpha^{M[G]} = \aleph_\alpha^M$）。

*证明*：任取极限序数 $\lambda \in \mathrm{Ord}^M$，记 $\gamma := \operatorname{cf}^{M[G]}(\lambda)$。显然 $\gamma$ 是无限基数（在 $M[G]$ 中，故在 $M$ 中亦是无限基数），且总有 $\gamma \le \operatorname{cf}^M(\lambda)$。在 $M[G]$ 中取一个共尾函数 $f\colon \gamma \to \lambda$（即 $\sup_{\xi \lt \gamma} f(\xi) = \lambda$）。由可数逼近引理，存在 $F\colon \gamma \to [\lambda]^{\le\omega}$ 属于 $M$ 使 $f(\xi) \in F(\xi)$ 对一切 $\xi \lt \gamma$ 成立。

在 $M$ 内部令 $S := \bigcup_{\xi \lt \gamma} F(\xi) \in M$。由于 $\operatorname{ran}(f) \subseteq S \subseteq \lambda$，$S$ 在 $\lambda$ 中共尾；另一方面，在 $M \models \mathrm{ZFC}$ 中计算基数得

$$\lvert S \rvert^M \le \gamma \cdot \aleph_0 = \gamma$$

（这里用到了 $\gamma \ge \aleph_0$ 与 $M$ 中的选择公理）。于是把 $S$ 按序排列即给出 $M$ 内长度为 $\le \gamma$ 的 $\lambda$-共尾序列，从而 $\operatorname{cf}^M(\lambda) \le \lvert S \rvert^M \le \gamma = \operatorname{cf}^{M[G]}(\lambda)$。双向夹逼得 $\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$，继而一切基数悉数保留。$\square$

### 3.3 有限集 $\Delta$-系统引理与 $\operatorname{Add}(\omega, \kappa)$ 的 c.c.c. 证明

如何判定一个具体的力迫偏序集满足 c.c.c.？组合集合论中最犀利的工具是**$\Delta$-系统引理（$\Delta$-System Lemma，又称向日葵引理）**。

**定义（$\Delta$-系统）**：一族集合 $\mathcal{B}$ 称为一个**$\Delta$-系统（$\Delta$-system）**，如果存在一个固定集合 $r$（称为**花心 / root**），使得 $\mathcal{B}$ 中任意两个不同集合的交都恰好等于 $r$：

$$\forall a, b \in \mathcal{B},\quad a \ne b \implies a \cap b = r.$$

**定理（有限集 $\Delta$-系统引理，Shanin 1946）**：任意一个不可数的有限集族 $\mathcal{A}$ 都包含一个不可数的 $\Delta$-系统 $\mathcal{B} \subseteq \mathcal{A}$。

*完整证明*：按每个有限集的大小将 $\mathcal{A}$ 分解为可数并 $\mathcal{A} = \bigcup_{n \in \omega} \mathcal{A}_n$，其中 $\mathcal{A}_n = \{a \in \mathcal{A} : \lvert a \rvert = n\}$。因为 $\omega_1$ 是正则基数（可数个可数集之并仍可数），必存在某个 $n \in \omega$ 使得 $\mathcal{A}_n$ 不可数。下面对自然数 $n$ 做数学归纳，证明任何不可数的 $n$-元集族 $\mathcal{A}_n$ 都包含不可数 $\Delta$-系统：

**1. 归纳奠基（$n = 1$）**：$\mathcal{A}_1$ 中的集合全都是互不相同的单点集，两两交皆为空集 $\emptyset$，故 $\mathcal{A}_1$ 本身就是以 $r = \emptyset$ 为花心的不可数 $\Delta$-系统。（$n = 0$ 时不可能不可数。）

**2. 归纳递推（假设对 $n - 1$ 成立，证 $n \ge 2$）**：令 $U := \bigcup \mathcal{A}_n$，按元素出现频次分两种情形：

- **情形一**：存在某个元素 $x \in U$ 落在 $\mathcal{A}_n$ 的**不可数多个**成员中。记 $\mathcal{A}' := \{a \setminus \{x\} : a \in \mathcal{A}_n \land x \in a\}$。因为映射 $a \mapsto a \setminus \{x\}$ 在含 $x$ 的成员上单射，$\mathcal{A}'$ 是一个不可数的 $(n-1)$-元集族。由归纳假设，$\mathcal{A}'$ 包含一个不可数 $\Delta$-系统 $\mathcal{B}'$，设其花心为 $r'$（显然 $x \notin r'$）。把 $x$ 放回去，令 $\mathcal{B} := \{b \cup \{x\} : b \in \mathcal{B}'\} \subseteq \mathcal{A}_n$，则 $\mathcal{B}$ 是以 $r = r' \cup \{x\}$ 为花心的不可数 $\Delta$-系统！

- **情形二**：每一个元素 $x \in U$ 至多落在 $\mathcal{A}_n$ 的**可数多个**成员中。此时我们直接用超限递归在 $\mathcal{A}_n$ 中挑出 $\omega_1$ 个**两两不交**的集合 $\{a_\alpha : \alpha \lt \omega_1\}$：设对所有 $\beta \lt \alpha$（其中 $\alpha \lt \omega_1$）已挑出 $a_\beta \in \mathcal{A}_n$，令 $W_\alpha := \bigcup_{\beta \lt \alpha} a_\beta$。因为 $\alpha$ 可数且每个 $a_\beta$ 有限，$W_\alpha$ 至多可数；又按情形二，每个 $x \in W_\alpha$ 至多碰到可数个 $a \in \mathcal{A}_n$，所以与 $W_\alpha$ 相交的 $\mathcal{A}_n$ 成员全体是“可数个可数集之并”，仍为可数集！而 $\mathcal{A}_n$ 不可数，故必可挑出 $a_\alpha \in \mathcal{A}_n$ 满足 $a_\alpha \cap W_\alpha = \emptyset$。如此得到的 $\{a_\alpha : \alpha \lt \omega_1\}$ 就是以 $r = \emptyset$ 为花心的不可数 $\Delta$-系统！

归纳完成，证毕。$\square$

**推论（Cohen 力迫满足 c.c.c.）**：对任意集合 $I$ 与任意**至多可数**集合 $J$，记 $\operatorname{Fn}(I, J)$ 为全体从 $I$ 到 $J$ 的**有限偏函数**构成的力迫偏序集（按反包含 $q \le p \iff q \supseteq p$ 排序）。则 $\operatorname{Fn}(I, J)$ 满足 **c.c.c.**！特别地，对任意基数 $\kappa$，**Cohen 力迫**

$$\operatorname{Add}(\omega, \kappa) := \operatorname{Fn}(\kappa \times \omega, 2)$$

满足 c.c.c.！

*证明*：反设 $\{p_\alpha : \alpha \lt \omega_1\} \subseteq \operatorname{Fn}(I, J)$ 是一条不可数反链。考虑定义域族 $\mathcal{D} := \{\operatorname{dom}(p_\alpha) : \alpha \lt \omega_1\}$。

若 $\mathcal{D}$ 可数，则由 $\omega_1$ 正则性必有某个固定有限集 $d$ 对应不可数多个 $\alpha$；然而从有限集 $d$ 到可数集 $J$ 的函数总数 $\lvert J^d \rvert \le \aleph_0$（对 $J = 2$ 更只是有限数 $2^{\lvert d \rvert}$），由抽屉原理必存在 $\alpha \ne \beta$ 使 $p_\alpha = p_\beta$，与反链矛盾！

故 $\mathcal{D}$ 必不可数。先对每个 $d \in \mathcal{D}$ 任取一个 $\alpha_d$ 使 $\operatorname{dom}(p_{\alpha_d}) = d$，再对不可数有限集族 $\mathcal{D}$ 应用 $\Delta$-系统引理，得到不可数指标子集 $S \subseteq \omega_1$ 使得 $\{\operatorname{dom}(p_\alpha) : \alpha \in S\}$ 构成以有限集 $r$ 为花心的 $\Delta$-系统。

现在考察限制映射 $\alpha \mapsto p_\alpha \upharpoonright r \in J^r$（$\alpha \in S$）。因为 $r$ 有限且 $J$ 至多可数，$J^r$ 至多可数；而 $S$ 不可数，由抽屉原理必存在不同的 $\alpha, \beta \in S$ 满足

$$p_\alpha \upharpoonright r = p_\beta \upharpoonright r.$$

由于 $\operatorname{dom}(p_\alpha) \cap \operatorname{dom}(p_\beta) = r$，两函数在公共定义域上取值完全一致！因此 $p_\alpha \cup p_\beta \in \operatorname{Fn}(I, J)$ 是合法的有限偏函数，同时扩张 $p_\alpha$ 与 $p_\beta$，与 $p_\alpha \perp p_\beta$ 矛盾！$\square$

### 3.4 完整证明：Cohen 证 $\neg\mathrm{CH}$ 与连续统假设的独立性

一切零件已组装完毕。现在见证 20 世纪最震撼的数学证明之一——

**定理（Cohen, 1963）**：若 $\mathrm{ZFC}$ 相容，则 $\mathrm{ZFC} + (2^{\aleph_0} = \aleph_2)$ 相容；从而结合哥德尔 $L \models \mathrm{ZFC} + \mathrm{CH}$，**连续统假设 $\mathrm{CH}$ 独立于 $\mathrm{ZFC}$**。

*完整证明*：取可数传递模型 $M \models \mathrm{ZFC} + \mathrm{GCH}$（例如取某 c.t.m. 的可构造宇宙 $L^M$，见[第 2 章](./02-constructible-universe-l-and-hod.md)）。在 $M$ 内取力迫偏序集

$$\mathbb{P} := \operatorname{Add}(\omega, \omega_2^M) = \operatorname{Fn}\bigl(\omega_2^M \times \omega, 2\bigr),$$

并由 Rasiowa–Sikorski 引理取 $M$-脱殊滤子 $G \subseteq \mathbb{P}$，构成脱殊扩张 $M[G] \models \mathrm{ZFC}$。我们分三步核验 $M[G] \models 2^{\aleph_0} = \aleph_2$：

**第一步（基数完美保持）**：由第 3.3 节推论，$\mathbb{P} = \operatorname{Add}(\omega, \omega_2^M)$ 在 $M$ 内满足 c.c.c.；由第 3.2 节定理，$M[G]$ 保持一切基数，特别地

$$\omega_1^{M[G]} = \omega_1^M, \qquad \omega_2^{M[G]} = \omega_2^M.$$

**第二步（下界 $2^{\aleph_0} \ge \aleph_2$：塞入 $\aleph_2$ 个互异 Cohen 实数）**：令 $F := \bigcup G \in M[G]$。因 $G$ 中任意两条件相容，$F$ 是从 $\omega_2^M \times \omega$ 到 $2 = \{0, 1\}$ 的偏函数。对每一对 $(\alpha, n) \in \omega_2^M \times \omega$，集合

$$D_{\alpha, n} := \bigl\{p \in \mathbb{P} : (\alpha, n) \in \operatorname{dom}(p)\bigr\} \in M$$

显然稠密（若 $(\alpha, n) \notin \operatorname{dom}(p)$，添上 $((\alpha, n), 0)$ 即可扩张 $p$）。故 $F\colon \omega_2^M \times \omega \to 2$ 是全函数！

对每个 $\alpha \lt \omega_2^M$，抽取出第 $\alpha$ 个**Cohen 实数** $r_\alpha\colon \omega \to 2$，定义为 $r_\alpha(n) := F(\alpha, n)$。下面用稠密论证证明它们两两互异：任取 $\alpha \ne \beta \lt \omega_2^M$，考察属于 $M$ 的集合

$$E_{\alpha, \beta} := \bigl\{p \in \mathbb{P} : \exists n \in \omega\,\bigl((\alpha, n), (\beta, n) \in \operatorname{dom}(p) \land p(\alpha, n) \ne p(\beta, n)\bigr)\bigr\}.$$

验证 $E_{\alpha, \beta}$ 稠密：任给 $p \in \mathbb{P}$，因为 $\operatorname{dom}(p)$ 有限，必可选出某个自然数 $n \in \omega$ 使得 $(\alpha, n)$ 与 $(\beta, n)$ 都不在 $\operatorname{dom}(p)$ 中；定义 $q := p \cup \{((\alpha, n), 0), ((\beta, n), 1)\} \in \mathbb{P}$，便有 $q \le p$ 且 $q \in E_{\alpha, \beta}$！由 $G$ 的脱殊性，$G \cap E_{\alpha, \beta} \ne \emptyset$，于是存在 $n \in \omega$ 使 $r_\alpha(n) \ne r_\beta(n)$，即 $r_\alpha \ne r_\beta$。由此在 $M[G]$ 中 $\alpha \mapsto r_\alpha$ 给出单射 $\omega_2^{M[G]} \hookrightarrow 2^\omega$，即

$$M[G] \models 2^{\aleph_0} \ge \aleph_2.$$

**第三步（精确上界 $2^{\aleph_0} \le \aleph_2$：好名称计数）**：会不会在无意间把 $2^{\aleph_0}$ 撑得比 $\aleph_2$ 更大？我们来数一数 $M[G]$ 中究竟最多有多少个 $\omega$ 的子集！

对任意 $X \subseteq \omega$（$X \in M[G]$），取其名称 $\dot{X} \in M^{\mathbb{P}}$。在 $M$ 中对每个 $n \in \omega$，利用 Zorn 引理挑出一个**极大反链** $A_n \subseteq \{p \in \mathbb{P} : p \Vdash \check{n} \in \dot{X}\}$。构造对应的**好名称（nice name）**：

$$\tau := \bigcup_{n \in \omega} \bigl(\{\check{n}\} \times A_n\bigr) \in M^{\mathbb{P}}.$$

容易验证 $\tau^G = X$（若 $n \in X$，有 $q \in G$ 力迫 $\check{n} \in \dot{X}$，由 $A_n$ 极大性，集合 $\{r \in \mathbb{P} : \exists a \in A_n\,(r \le a)\}$ 在 $q$ 下方稠密，故 $G \cap A_n \ne \emptyset$，即 $n \in \tau^G$；反之显然）。

现在在 $M$ 内计算所有好名称的总数：因为 $\mathbb{P}$ 满足 c.c.c.，每条反链 $A_n$ 都是 $\mathbb{P}$ 的**可数子集**；而在 $M$ 中 $\lvert \mathbb{P} \rvert^M = \aleph_2^M$（$\omega_2^M \times \omega$ 的有限子集乘以有限值域的数目等于 $\aleph_2^M$）。利用 $M \models \mathrm{GCH}$（特别地 $(\aleph_2^{\aleph_0})^M = \aleph_2^M$，因 $\operatorname{cf}^M(\aleph_2) = \aleph_2 \gt \omega$），在 $M$ 中：
- 单个可数反链 $A_n$ 的选法至多 $(\aleph_2^{\aleph_0})^M = \aleph_2^M$ 种；
- 整个序列 $\langle A_n : n \in \omega\rangle$ 的选法至多 $((\aleph_2^M)^{\aleph_0})^M = \aleph_2^M$ 种！

既然每个 $X \subseteq \omega$ 都至少对应一个好名称，而映射 $\tau \mapsto \tau^G$ 在 $M[G]$ 内给出好名称集到 $\mathcal{P}^{M[G]}(\omega)$ 的满射，便立刻得到

$$M[G] \models 2^{\aleph_0} \le \aleph_2.$$

合二为一，即得 $M[G] \models 2^{\aleph_0} = \aleph_2$！$\square$

（顺便一提：将上述 $\omega_2^M$ 换成任意满足 $\operatorname{cf}^M(\kappa) \gt \omega$ 的基数 $\kappa$——例如 $\aleph_3, \aleph_{\omega+1}, \aleph_{\omega_1}$——完全同样的证明立刻给出 $M[G] \models 2^{\aleph_0} = \kappa$。唯一不可逾越的禁忌是[第 1 章](./01-zfc-ordinals-cardinals-choice.md)的 König 定理 $\operatorname{cf}(2^{\aleph_0}) \gt \omega$，故 $2^{\aleph_0}$ 绝不能等于 $\aleph_\omega$！）

---

## 4. $\kappa$-闭力迫、坍缩基数与 ZFC 对二阶算术的保守性

### 4.1 $\kappa$-闭偏序集与“不添新短序列”定理

c.c.c. 靠“反链窄”保基数，但通常会往宇宙里塞入大量新实数。力迫法的另一大黄金家族则走完全相反的路线——靠“下降链深”彻底**锁死低阶集合**，一个新实数也不加！

**定义（$\kappa$-闭偏序集）**：设 $\kappa$ 是基数。称力迫偏序集 $(\mathbb{P}, \le, \mathbf{1})$ 是**$\kappa$-闭的（$\kappa$-closed）**，如果对任意序数 $\gamma \lt \kappa$ 以及 $\mathbb{P}$ 中任意长度为 $\gamma$ 的下降序列 $\langle p_\xi : \xi \lt \gamma\rangle$（即 $\xi \lt \eta \lt \gamma \implies p_\eta \le p_\xi$），都存在下界 $q \in \mathbb{P}$ 满足 $\forall \xi \lt \gamma,\, q \le p_\xi$。

最重要的特例是 $\kappa = \omega_1$：**$\omega_1$-闭**通常称为**可数闭的（countably closed）**——任意可数下降链 $p_0 \ge p_1 \ge p_2 \ge \dots$ 皆有下界 $q \in \mathbb{P}$。

**定理（$\kappa$-闭力迫不添新 $\lt\kappa$-序列）**：设 $\mathbb{P} \in M$ 在 $M$ 中是 $\kappa$-闭的。则对任意序数 $\gamma \lt \kappa$、任意集合 $A \in M$ 以及 $M[G]$ 中的任意函数 $f\colon \gamma \to A$，皆有 **$f \in M$**！

特别地，如果 $\mathbb{P}$ 是**可数闭的（$\omega_1$-闭）**，则：
1. **$M[G]$ 不添加任何新实数**：$\mathcal{P}(\omega)^{M[G]} = \mathcal{P}(\omega)^M$，$\mathbb{R}^{M[G]} = \mathbb{R}^M$；
2. **$\omega_1$ 必然保持**：$\omega_1^{M[G]} = \omega_1^M$（因为任何可能压扁 $\omega_1^M$ 的满射 $f\colon \omega \to \omega_1^M$ 都必须已经属于 $M$，不可能！）。

*完整证明*：取名称 $\dot{f} \in M^{\mathbb{P}}$ 与 $p_0 \in G$ 使得 $p_0 \Vdash \text{“}\dot{f}\colon \check{\gamma} \to \check{A}\text{ 是函数”}$。我们证明如下属于 $M$ 的集合在 $p_0$ 下方稠密：

$$D := \bigl\{q \le p_0 : \exists g \in M\,\bigl(q \Vdash \dot{f} = \check{g}\bigr)\bigr\}.$$

任取 $r \le p_0$。在 $M$ 内部，按 $\xi \lt \gamma$ 做超限递归构造下降序列 $\langle r_\xi : \xi \lt \gamma\rangle$ 与函数值序列 $\langle a_\xi : \xi \lt \gamma\rangle \subseteq A$：

**1.** 在第 $\xi$ 步（$\xi \lt \gamma$），已经造好的前驱链 $\langle r_\eta : \eta \lt \xi\rangle$ 长度为 $\xi \lt \gamma \lt \kappa$（特别地 $\xi = 0$ 时直接取 $r'_0 = r$）。由 $\mathbb{P}$ 的 $\kappa$-闭性，存在下界 $r'_\xi \le r$（且对一切 $\eta \lt \xi$ 有 $r'_\xi \le r_\eta$）。

**2.** 因为 $r'_\xi \le p_0$ 力迫 $\dot{f}(\check{\xi}) \in \check{A}$，按存在量词的力迫定义，必存在 $r_\xi \le r'_\xi$ 与 $a_\xi \in A$ 使得 $r_\xi \Vdash \dot{f}(\check{\xi}) = \check{a}_\xi$。

**3.** 全部 $\gamma$ 步完成后，序列 $\langle r_\xi : \xi \lt \gamma\rangle$ 本身的长度依然满足 $\gamma \lt \kappa$！再次动用 $\kappa$-闭性，取其统一的下界 $q \in \mathbb{P}$（满足 $q \le r_\xi \le r$ 对一切 $\xi \lt \gamma$ 成立）。

**4.** 在 $M$ 内令 $g := \{(\xi, a_\xi) : \xi \lt \gamma\} \in M$。对每个 $\xi \lt \gamma$，既然 $q \le r_\xi$，便有 $q \Vdash \dot{f}(\check{\xi}) = \check{a}_\xi = \check{g}(\check{\xi})$；因而 $q \Vdash \dot{f} = \check{g}$，即 $q \in D$ 且 $q \le r$！

既然 $D \in M$ 在 $p_0$ 下方稠密且 $p_0 \in G$，脱殊性给出某个 $q \in G \cap D$，由真值引理立得 $f = \dot{f}^G = g \in M$！$\square$

> **为第 4.3 节埋下伏笔**：请注意当 $\gamma = \omega$ 且 $\mathbb{P}$ 是可数闭时，上述构造仅仅需要递归挑选一条可数链 $r \ge r_0 \ge r_1 \ge \dots$——这一步**完全不需要完整的选择公理 $\mathrm{AC}$，只需依赖选择公理 $\mathrm{DC}$**（见[第 1 章](./01-zfc-ordinals-cardinals-choice.md)）！只要基础模型 $V \models \mathrm{ZF} + \mathrm{DC}$ 且 $\mathbb{P}$ 在 $V$ 中可数闭，上述证明原封不动地表明 $V[G]$ 绝不添加任何新实数！

### 4.2 可数闭坍缩 $\mathrm{Coll}(\omega_1, \omega_2^M)$：不添一粒新实数却让 CH 复活

把“可数闭”和“坍缩基数”拼在一起，会出现一种极具哲学冲击力的现象：

令 $M \models \mathrm{ZFC} + (2^{\aleph_0} = \aleph_2)$（例如刚刚用 Cohen 力迫造出的模型！）。在 $M$ 中定义**可数闭坍缩偏序集**：

$$\mathbb{P} := \mathrm{Coll}\bigl(\omega_1^M, \omega_2^M\bigr) = \bigl\{p : p\text{ 是 }\omega_1^M \rightharpoonup \omega_2^M\text{ 的偏函数，且 }\lvert \operatorname{dom}(p) \rvert^M \le \aleph_0\bigr\},$$

按反包含 $q \le p \iff q \supseteq p$ 排序，$\mathbf{1} = \emptyset$。我们逐条核验它的惊人性质：

**1. 可数闭**：任给下降链 $p_0 \subseteq p_1 \subseteq p_2 \subseteq \dots$，其并集 $q := \bigcup_{n \in \omega} p_n$ 仍是偏函数，且定义域 $\operatorname{dom}(q) = \bigcup_{n \in \omega} \operatorname{dom}(p_n)$ 是可数个可数集之并，依然至多可数！故 $q \in \mathbb{P}$ 是该链的下界。

**2. 实数集纹丝不动且 $\omega_1$ 保持**：由第 4.1 节定理，$\mathbb{R}^{M[G]} = \mathbb{R}^M$ 且 $\omega_1^{M[G]} = \omega_1^M$。

**3. 压扁 $\omega_2^M$ 为 $\omega_1$**：对每个 $\alpha \lt \omega_1^M$ 与 $\beta \lt \omega_2^M$，集合 $D_\alpha = \{p : \alpha \in \operatorname{dom}(p)\}$ 与 $E_\beta = \{p : \beta \in \operatorname{ran}(p)\}$ 皆稠密（因 $\operatorname{dom}(p)$ 可数，总能选出 $\alpha' \in \omega_1^M \setminus \operatorname{dom}(p)$ 映射到 $\beta$）。于是 $f := \bigcup G \in M[G]$ 是满射 $\omega_1^M \twoheadrightarrow \omega_2^M$！

请停下来震撼片刻：在 $M$ 中，$\mathbb{R}^M$ 的大小是 $\aleph_2^M$，故 $\mathrm{CH}$ 为假；扩张到 $M[G]$ 之后，**实数轴 $\mathbb{R}^{M[G]} = \mathbb{R}^M$ 连一个实数都没有增加或减少**，仅仅因为 $M[G]$ 里多出了一张从 $\omega_1^M$ 铺到 $\omega_2^M$ 的满射表，实数集的大小便被重新计为 $\aleph_1^{M[G]}$——**$\mathrm{CH}$ 死而复生了**！

（同理，对任意 $M \models \mathrm{ZFC}$，用 $\mathrm{Coll}(\omega_1^M, (2^{\aleph_0})^M)$ 力迫都能在不添任何新实数的前提下强制 $\mathrm{CH}$ 成立。）这深刻地说明：$\mathrm{CH}$ 的真假并非单单由实数集合本身的“局部厚度”决定，而是取决于整个集合宇宙高阶层中双射与良序的丰度。

### 4.3 巅峰应用：ZFC 对 $\mathrm{ZF} + \mathrm{DC}$ 的二阶算术保守性

[第 1 章](./01-zfc-ordinals-cardinals-choice.md)展示过，完整选择公理 $\mathrm{AC}$ 会制造出 Vitali 不可测集、Banach–Tarski 悖论等怪兽；而在[第 4 章](./04-ultrafilters-elementary-embeddings-large-cardinals.md)中，我们马上会看到用非主超滤（依赖 $\mathrm{AC}$ 的一部分）可以极其优雅地证明无限 Ramsey 定理。于是数学基础中浮现出一个核心问题：

> 如果一个纯粹关于自然数与实数的定理（**二阶算术命题**，例如分析学、组合数论、射影描述集合论里的几乎全部定理）借助 $\mathrm{ZFC}$ 里的选择公理被证出来了，它会不会偷偷依赖了“不可测集式的怪兽”，从而在无完整选择的 $\mathrm{ZF} + \mathrm{DC}$ 里失效？

答案是一个令人拍案叫绝的**绝对安全保证**——

**定理（$\mathrm{ZFC}$ 对 $\mathrm{ZF} + \mathrm{DC}$ 的二阶算术保守性）**：设 $\varphi$ 是任意一条**二阶算术语句**（即只对自然数 $\omega$ 与自然数子集 $\mathcal{P}(\omega)$——等价地，实数 $\mathbb{R}$——施加以有限层交替量词的一阶语句，如“对任意 2-染色 $c\colon [\omega]^2 \to 2$ 存在无限单色集”）。则：

$$\mathrm{ZFC} \vdash \varphi \iff \mathrm{ZF} + \mathrm{DC} \vdash \varphi.$$

换言之，**$\mathrm{AC}$ 在二阶算术层面上相比 $\mathrm{DC}$ 绝不增添任何一条新定理！**

下面我们用**可数闭力迫 + 相对 $\mathrm{HOD}$**（Shoenfield / Enayat 风格的经典论证）给出完整、自洽的证明。为清晰起见，在任意可数传递模型 $V \models \mathrm{ZF} + \mathrm{DC}$ 上展开（借助句法力迫与第 2.1 节的有限子理论归约，整个证明无需额外假定传递模型存在，可机械转化为形式证明变换）：

*完整证明*：右推左显然；下证左推右。设 $\mathrm{ZFC} \vdash \varphi$，任取模型 $V \models \mathrm{ZF} + \mathrm{DC}$，只需证 $V \models \varphi$。

**第一步（构造良序化实数的可数闭力迫）**：在 $V$ 内定义力迫偏序集 $\mathbb{P}$ 为全体“从某个可数序数 $\alpha \lt \omega_1^V$ 到 $\mathbb{R}^V$ 的**单射** $p\colon \alpha \hookrightarrow \mathbb{R}^V$”（等价地，$\mathbb{R}^V$ 的某个可数子集连同其上的一个良序），按**末端扩张（end-extension）**即反包含排序：

$$q \le p \iff q \supseteq p \qquad (\text{即 }\operatorname{dom}(p) \le \operatorname{dom}(q)\text{ 且 }q \upharpoonright \operatorname{dom}(p) = p),$$

最大元 $\mathbf{1} = \emptyset$。

**第二步（仅用 $\mathrm{DC}$ 核验可数闭性与不添新实数）**：任取 $\mathbb{P}$ 中的可数下降链 $p_0 \subseteq p_1 \subseteq p_2 \subseteq \dots$，设 $\operatorname{dom}(p_n) = \alpha_n \lt \omega_1^V$。在 $V \models \mathrm{ZF} + \mathrm{DC}$ 中，由 $\mathrm{DC} \implies \mathrm{AC}_\omega$（[第 1 章](./01-zfc-ordinals-cardinals-choice.md)），可数个可数序数的上确界 $\alpha := \sup_{n \in \omega} \alpha_n$ 依然满足 $\alpha \lt \omega_1^V$！于是 $q := \bigcup_{n \in \omega} p_n\colon \alpha \hookrightarrow \mathbb{R}^V$ 是单射且属于 $\mathbb{P}$，即 $\mathbb{P}$ 在 $V$ 中是**可数闭的**！

取 $V$-脱殊滤子 $G \subseteq \mathbb{P}$ 得脱殊扩张 $V[G] \models \mathrm{ZF}$。按第 4.1 节定理及其关于 $\mathrm{DC}$ 的注记：验证任意新实数名称 $\dot{f}\colon \check{\omega} \to \check{2}$ 归回 $V$，只需在 $V$ 内用 $\mathrm{DC}$ 沿 $\omega$ 逐项决定 $\dot{f}(\check{n})$ 并取下界，完全不需要完整 $\mathrm{AC}$！因此 $V[G]$ **绝不添加任何新实数**：

$$\mathbb{R}^{V[G]} = \mathbb{R}^V, \qquad \mathcal{P}(\omega)^{V[G]} = \mathcal{P}(\omega)^V.$$

**第三步（$G$ 拼出 $\mathbb{R}^V$ 的一个良序）**：令 $F := \bigcup G \in V[G]$。对每个实数 $r \in \mathbb{R}^V$，集合

$$D_r := \bigl\{p \in \mathbb{P} : r \in \operatorname{ran}(p)\bigr\} \in V$$

都是稠密的：任给 $p\colon \alpha \hookrightarrow \mathbb{R}^V$，若 $r \in \operatorname{ran}(p)$ 则已有 $p \in D_r$；若 $r \notin \operatorname{ran}(p)$，则 $q := p \cup \{(\alpha, r)\}$ 的定义域是 $\alpha + 1 \lt \omega_1^V$ 且仍是单射，满足 $q \le p$ 且 $q \in D_r$！

因此 $F$ 是从某个序数 $\theta := \operatorname{dom}(F) \le \omega_1^V$ **满射且单射**到 $\mathbb{R}^V$ 的双射（由 $\mathrm{ZF}$ 里的康托尔定理，$\mathbb{R}^V$ 不可数，故必有 $\theta = \omega_1^V$）。由此 $F$ 在 $V[G]$ 中给出了 $\mathbb{R}^V$ 的一个良序 $\prec$：

$$x \prec y \iff F^{-1}(x) \lt F^{-1}(y) \qquad (x, y \in \mathbb{R}^V).$$

**第四步（在 $V[G]$ 中截取相对 $\mathrm{HOD}(\prec)$ 并转移真理）**：回顾[第 2 章](./02-constructible-universe-l-and-hod.md)，在任何 $\mathrm{ZF}$ 模型中都可以构造遗传序数可定义内模型 $\mathrm{HOD}$ 且其自动满足 $\mathrm{ZFC}$。完全类似地，在 $V[G] \models \mathrm{ZF}$ 中定义以单个固定集合 $\prec$ 为额外参数的**相对遗传序数可定义内模型** $N := \mathrm{HOD}_{\{\prec\}}^{V[G]}$（即其传递闭包中每一元素都在某个 $V_\beta^{V[G]}$ 中由有限个序数与参数 $\prec$ 一阶可定义的集合全体）。

立刻检查 $N$ 的三条黄金性质：

**1. 囊括全体旧实数**：对每一个实数 $r \in \mathbb{R}^V$，设 $\alpha = F^{-1}(r) \lt \omega_1^V$，则 $r$ 正是良序 $(\mathbb{R}^V, \prec)$ 中排在第 $\alpha$ 位的唯一元素——于是 $r$ 由序数 $\alpha$ 与参数 $\prec$ 唯一可定义！而自然数本身就是序数，故每个 $r \in \mathbb{R}^V$ 遗传地属于 $\mathrm{OD}_{\{\prec\}}$，从而 $\mathbb{R}^V \subseteq N$ 且 $\prec \in N$！同时因 $N \subseteq V[G]$ 且 $\mathbb{R}^{V[G]} = \mathbb{R}^V$，我们得到

$$\mathbb{R}^N = \mathbb{R}^{V[G]} = \mathbb{R}^V, \qquad \mathcal{P}(\omega)^N = \mathcal{P}(\omega)^V!$$

**2. 满足完整 $\mathrm{ZFC}$**：与[第 2 章](./02-constructible-universe-l-and-hod.md)证明 $\mathrm{HOD} \models \mathrm{ZFC}$ 完全一致（且该证明只用背景宇宙的 $\mathrm{ZF}$），把每个 $x \in N$ 对应到它在 $V[G]$ 中定义它时用到的字典序最小三元组 $(\beta, \ulcorner\psi\urcorner, \vec{\gamma})$（其中参数固定为 $\prec \in N$），便在 $N$ 内部给出了 $N$ 的全局良序！故 **$N \models \mathrm{ZFC}$**。

**3. 转移 $\varphi$ 回 $V$**：因为 $\mathrm{ZFC} \vdash \varphi$ 且 $N \models \mathrm{ZFC}$，必有 $N \models \varphi$。但 $\varphi$ 是一条二阶算术语句，其真值只依赖于二阶结构 $(\omega, \mathcal{P}(\omega), +, \cdot, \in)$；而 $N$ 与 $V$ 拥有**一模一样的自然数集与实数集**，因此

$$N \models \varphi \iff V \models \varphi!$$

于是 $V \models \varphi$。由于 $V$ 是 $\mathrm{ZF} + \mathrm{DC}$ 的任意模型，由哥德尔完备性定理即得 $\mathrm{ZF} + \mathrm{DC} \vdash \varphi$！证毕！$\square$

---

## 5. 弱齐性力迫与 $\mathrm{HOD}^{M[G]} \subseteq M$

力迫扩张把宇宙变大了，但有一个关键问题贯穿整个现代内模型理论：如果力迫偏序集本身高度对称，扩张宇宙 $M[G]$ 中的**遗传序数可定义宇宙 $\mathrm{HOD}^{M[G]}$** 会变大，还是反而只能待在基础模型 $M$ 里面？

答案是集合论中最精粹的结构定理之一：**只要力迫偏序集是弱齐性的，扩张宇宙的整个 $\mathrm{HOD}$ 都被死死按在基础模型 $M$ 之内**！

### 5.1 偏序集自同构与名称的提升

设 $\mathbb{P} \in M$ 是力迫偏序集。$\mathbb{P}$ 的一个**自同构（automorphism）**是指双射 $\pi\colon \mathbb{P} \to \mathbb{P}$ 满足保序与反保序：$p \le q \iff \pi(p) \le \pi(q)$（自动有 $\pi(\mathbf{1}) = \mathbf{1}$）。记 $\operatorname{Aut}(\mathbb{P})$ 为 $M$ 中 $\mathbb{P}$ 的全体自同构构成的群。

每一个 $\pi \in \operatorname{Aut}(\mathbb{P})$ 都可以按名称秩超限递归地**提升（lift）**到全体 $\mathbb{P}$-名称上，定义为

$$\tilde{\pi}(\tau) := \bigl\{\bigl(\tilde{\pi}(\sigma),\, \pi(p)\bigr) : (\sigma, p) \in \tau\bigr\}.$$

立刻核验两条基本事实：

**1. 固定一切基础模型典范名称**：对任意 $x \in M$，按 $\in$-归纳得

$$\tilde{\pi}(\check{x}) = \bigl\{(\tilde{\pi}(\check{y}), \pi(\mathbf{1})) : y \in x\bigr\} = \bigl\{(\check{y}, \mathbf{1}) : y \in x\bigr\} = \check{x}!$$

**2. 力迫关系的自同构不变性**：对任意公式 $\varphi(x_1, \dots, x_k)$、任意 $p \in \mathbb{P}$ 与名称 $\tau_1, \dots, \tau_k \in M^{\mathbb{P}}$，皆有

$$p \Vdash \varphi(\tau_1, \dots, \tau_k) \iff \pi(p) \Vdash \varphi\bigl(\tilde{\pi}(\tau_1), \dots, \tilde{\pi}(\tau_k)\bigr).$$

*简证*：可直接对句法力迫关系做公式归纳；也可从语义一眼看穿——因为 $\pi \in M$ 是 $\mathbb{P}$ 的自同构，子集 $G \subseteq \mathbb{P}$ 是含 $p$ 的 $M$-脱殊滤子当且仅当像集 $\pi[G]$ 是含 $\pi(p)$ 的 $M$-脱殊滤子！又对名称秩归纳可知 $(\tilde{\pi}(\tau))^{\pi[G]} = \tau^G$，从而 $M[\pi[G]] = M[G]$，于是语义力迫等价性立得。$\square$

### 5.2 弱齐性力迫与齐性定理

**定义（弱齐性偏序集）**：称力迫偏序集 $\mathbb{P}$ 是**弱齐性的（weakly homogeneous）**，如果对任意两个条件 $p, q \in \mathbb{P}$，都存在自同构 $\pi \in \operatorname{Aut}(\mathbb{P})$ 使得 $\pi(p)$ 与 $q$ **相容**（$\pi(p) \parallel q$）。

直觉上，弱齐性意味着偏序集里“没有特权角落”：无论你站在条件 $p$ 还是条件 $q$，总能通过一次全局对称变换把 $p$ 搬到与 $q$ 兼容的位置。我们本章见过的明星力迫几乎全都是弱齐性的：
- **Cohen 力迫 $\operatorname{Add}(\omega, \kappa)$**：给定有限偏函数 $p, q$，在有限交集 $\operatorname{dom}(p) \cap \operatorname{dom}(q)$ 上把那些 $p(i) \ne q(i)$ 的坐标做 $0 \leftrightarrow 1$ 翻转，即得自同构 $\pi$ 使 $\pi(p) \parallel q$！
- **Lévy 坍缩 $\mathrm{Coll}(\omega, \kappa)$ 与可数闭坍缩 $\mathrm{Coll}(\omega_1, \kappa)$**：给定 $p, q$，只需对定义域坐标做一次置换把 $\operatorname{dom}(p)$ 搬离 $\operatorname{dom}(q)$（或对齐公共定义域的取值），便立刻得到自同构 $\pi$ 使 $\pi(p) \parallel q$！

**定理（齐性定理，Homogeneity Theorem）**：设 $\mathbb{P} \in M$ 在 $M$ 内是弱齐性的。则对任意集合论公式 $\varphi(x_1, \dots, x_k)$ 与任意来自基础模型的参数 $a_1, \dots, a_k \in M$，平凡条件 $\mathbf{1}$ 必直接裁决其真假——即以下两者必居其一：

$$\mathbf{1} \Vdash \varphi(\check{a}_1, \dots, \check{a}_k) \qquad \text{或} \qquad \mathbf{1} \Vdash \neg\varphi(\check{a}_1, \dots, \check{a}_k).$$

*完整证明*：反设两者均不成立。

**1.** 因为 $\mathbf{1} \not\Vdash \neg\varphi(\check{a}_1, \dots, \check{a}_k)$，由否定句的力迫定义，必存在 $p \le \mathbf{1}$ 满足

$$p \Vdash \varphi(\check{a}_1, \dots, \check{a}_k).$$

**2.** 因为 $\mathbf{1} \not\Vdash \varphi(\check{a}_1, \dots, \check{a}_k)$，由语义等价（存在含 $\mathbf{1}$ 的脱殊滤子使 $\neg\varphi$ 为真，再用真值引理），必存在 $q \le \mathbf{1}$ 满足

$$q \Vdash \neg\varphi(\check{a}_1, \dots, \check{a}_k).$$

**3.** 由 $\mathbb{P}$ 的弱齐性，存在自同构 $\pi \in \operatorname{Aut}(\mathbb{P})$ 使得 $\pi(p) \parallel q$。利用力迫关系的自同构不变性与 $\tilde{\pi}(\check{a}_i) = \check{a}_i$，由 $p \Vdash \varphi(\check{a}_1, \dots, \check{a}_k)$ 立刻推出

$$\pi(p) \Vdash \varphi(\check{a}_1, \dots, \check{a}_k).$$

**4.** 既然 $\pi(p) \parallel q$，取公共扩张 $r \in \mathbb{P}$ 满足 $r \le \pi(p)$ 且 $r \le q$。则 $r$ 同时力迫 $\varphi(\check{a}_1, \dots, \check{a}_k)$ 与 $\neg\varphi(\check{a}_1, \dots, \check{a}_k)$，矛盾！证毕！$\square$

### 5.3 核心推论：$\mathrm{HOD}^{M[G]} \subseteq M$（及 $\mathrm{HOD}^{M[G]} \subseteq \mathrm{HOD}^M$）

齐性定理的一个 5 行推论，直接撬动了从对称模型到现代 $\mathrm{HOD}$ 猜想的半壁江山：

**定理（弱齐性力迫下的 $\mathrm{HOD}$ 塌落）**：设 $\mathbb{P} \in M$ 在 $M$ 内是弱齐性的，$G$ 是 $M$-脱殊滤子。则：

**1.** $M[G]$ 中的每一个序数可定义的序数子集都已属于 $M$；更强地，整个遗传序数可定义内模型满足

$$\mathrm{HOD}^{M[G]} \subseteq M!$$

**2.** 若进一步 $\mathbb{P}$ 在 $M$ 中是序数可定义的（$\mathbb{P} \in \mathrm{OD}^M$，例如 $\operatorname{Add}(\omega, \kappa)$、$\mathrm{Coll}(\omega, \kappa)$、$\mathrm{Coll}(\omega_1, \kappa)$ 皆然！），则更有

$$\mathrm{HOD}^{M[G]} \subseteq \mathrm{HOD}^M.$$

*完整证明*：**先证 1**。对任意 $X \in \mathrm{HOD}^{M[G]}$ 做 $\in$-归纳：假设 $X$ 的一切元素都已经属于 $M$（即 $X \subseteq M$），我们要证 $X \in M$。

因为 $X \in \mathrm{OD}^{M[G]}$，按[第 2 章](./02-constructible-universe-l-and-hod.md)中 $\mathrm{OD}$ 的严格定义，存在序数 $\theta$、一阶公式 $\psi(z, y_1, \dots, y_k)$ 与序数参数 $\gamma_1, \dots, \gamma_k \in \mathrm{Ord}^{M[G]} = \mathrm{Ord}^M$，使得在 $M[G]$ 中

$$X = \bigl\{z \in V_\theta^{M[G]} : V_\theta^{M[G]} \models \psi(z, \gamma_1, \dots, \gamma_k)\bigr\}.$$

记单个集合论公式 $\varphi(z, \theta, \vec{\gamma})$ 为“$z \in V_\theta \land V_\theta \models \psi(z, \vec{\gamma})$”。又由归纳假设 $X \subseteq M$，且 $X$ 中每个元素的秩都不超过 $\beta := \operatorname{rank}(X) \in \mathrm{Ord}^{M[G]} = \mathrm{Ord}^M$，故 $X \subseteq V_\beta^M$。

现在任取 $z \in V_\beta^M$。因为 $z, \theta, \gamma_1, \dots, \gamma_k$ 全都属于基础模型 $M$，由**真值引理**与**齐性定理**（$\mathbf{1}$ 已提前裁决 $\varphi(\check{z}, \check{\theta}, \check{\vec{\gamma}})$，故它在 $M[G]$ 为真当且仅当 $\mathbf{1}$ 力迫它为真！），我们有

$$z \in X \iff M[G] \models \varphi(z, \theta, \vec{\gamma}) \iff \bigl(\mathbf{1} \Vdash_{\mathbb{P}} \varphi(\check{z}, \check{\theta}, \check{\vec{\gamma}})\bigr)^M!$$

于是

$$X = \bigl\{z \in V_\beta^M : (\mathbf{1} \Vdash_{\mathbb{P}} \varphi(\check{z}, \check{\theta}, \check{\vec{\gamma}}))^M\bigr\}.$$

由力迫基本定理中的**可定义性引理**，右侧条件在 $M$ 中一阶可定义（参数为 $\mathbb{P}, \theta, \vec{\gamma} \in M$），从而由 $M$ 内的分离公理立得 **$X \in M$**！由 $\in$-归纳，**$\mathrm{HOD}^{M[G]} \subseteq M$**。

**再证 2**。若 $\mathbb{P} \in \mathrm{OD}^M$，则做同样 $\in$-归纳，把归纳假设加强为 $X \subseteq \mathrm{HOD}^M$：此时在右侧表达式中，集合 $V_\beta^M$ 由序数 $\beta$ 定义，$\mathbb{P}$ 由有限个序数在 $M$ 中定义，而力迫关系 $\mathbf{1} \Vdash_{\mathbb{P}} \varphi(\check{z}, \check{\theta}, \check{\vec{\gamma}})$ 由 $\mathbb{P}$ 与序数 $\theta, \vec{\gamma}$ 在 $M$ 中一阶定义；再由反映原理可把该定义压缩进足够大的 $V_\eta^M$。因此 $X \in \mathrm{OD}^M$；结合 $X \subseteq \mathrm{HOD}^M$ 即得 $X \in \mathrm{HOD}^M$！$\square$

### 5.4 通向对称模型与现代 HOD 分析的桥梁

$\mathrm{HOD}^{M[G]} \subseteq M$ 看似只是一行简短的包含式，却是整座集合论从古典走向当代的核心枢纽：

**1. 否定选择公理与对称模型**：在 $M = L$ 上用 $\operatorname{Add}(\omega, \omega)$ 或 Lévy 坍缩 $\mathrm{Coll}(\omega, \lt\kappa)$ 做弱齐性扩张，再截取扩张里的子模型（例如 $\mathrm{HOD}(\mathbb{R})^{M[G]}$ 或 $L(\mathbb{R})^{M[G]}$），因为任何试图良序化实数的对象都需要破坏对称性而无法被序数与有限参数定义，便造出了 **Solovay 模型**（一切实数集皆 Lebesgue 可测且具 Baire 性质，见[第 5 章](./05-infinite-games-determinacy-descriptive-set-theory.md)）等经典无选择宇宙。

**2. 现代 $\mathrm{HOD}$ 分析与脱殊不变性**：在[第 6 章](./06-inner-model-program-stationary-tower-pmax-hod.md)中，当我们分析 $L(\mathbb{R})$ 的 $\mathrm{HOD}$ 以及“$\mathrm{HOD}$ 离 $V$ 究竟有多近（$\mathrm{HOD}$ 二分定理）”时，反复出现的招牌动作就是构造一个高度齐性的扩张（如对称坍缩或齐性锥），迫使某个难以捉摸的 $\mathrm{HOD}$ 跌回已知的地面模型或典范内模型中！

---

## 6. 小结

下表汇总本章出现的四类核心力迫偏序集及其保基数、实数变化与齐性特征：

| 力迫偏序集 $\mathbb{P}$ | 链条件 / 闭性 | 新增核心对象 | 基数与 $\mathbb{R}$ 变化 | 弱齐性 |
| :--- | :--- | :--- | :--- | :--- |
| $\operatorname{Add}(\omega, \kappa)$（有限偏函数 $\kappa \times \omega \rightharpoonup 2$） | c.c.c.（$\Delta$-系统引理） | $\kappa$ 个互异 Cohen 实数 | 保一切基数与共尾性；令 $2^{\aleph_0} \ge \kappa$ | 是 |
| $\mathrm{Coll}(\omega, \omega_1^M)$（有限偏函数 $\omega \rightharpoonup \omega_1^M$） | 含大小为 $\aleph_1^M$ 的反链（非 c.c.c.） | 满射 $\omega \twoheadrightarrow \omega_1^M$ | 坍缩 $\omega_1^M$ 为可数序数；添新实数 | 是 |
| $\mathrm{Coll}(\omega_1^M, \omega_2^M)$（可数偏函数 $\omega_1^M \rightharpoonup \omega_2^M$） | 可数闭（$\omega_1$-闭） | 满射 $\omega_1^M \twoheadrightarrow \omega_2^M$ | **不添新实数**、保 $\omega_1^M$；坍缩 $\omega_2^M$ 为 $\omega_1$ | 是 |
| 实数可数良序 $\mathbb{P}_{\mathrm{wo}}$（单射 $\alpha \hookrightarrow \mathbb{R}^V$，$\alpha \lt \omega_1^V$） | $\mathrm{ZF}+\mathrm{DC}$ 下可数闭 | $\mathbb{R}^V$ 的良序 $\prec$ | **不添新实数**；支撑 $\mathrm{HOD}(\prec) \models \mathrm{ZFC}$ | 是 |

核心逻辑脉络回顾：
- **基础引擎**：c.t.m.（由反映 + Löwenheim–Skolem 有穷辩护）+ $\mathbb{P}$-名称 + 力迫基本定理（可定义性 + 真值引理）。
- **控制扩张的两把锁**：**c.c.c.**（窄反链 $\implies$ 可数逼近 $\implies$ 保一切基数）与 **$\kappa$-闭**（深下降链 $\implies$ 不添新 $\lt\kappa$-序列）。
- **控制内模型的对称锁**：**弱齐性** $\implies$ $\mathbf{1}$ 裁决一切地面参数命题 $\implies$ $\mathrm{HOD}^{M[G]} \subseteq M$。

---

## 7. 自检问题

**1. 证明 Rasiowa–Sikorski 引理，并证明对任意无原子偏序集 $\mathbb{P} \in M$，任何 $M$-脱殊滤子 $G$ 都满足 $G \notin M$。若 $\mathbb{P}$ 含有原子（即存在 $p \in \mathbb{P}$ 使得其下方任意两扩张皆相容），结论会怎样变化？**

<details markdown="1">
<summary>点击显示答案</summary>

**1. Rasiowa–Sikorski 引理证明**：因为 $M$ 可数，$M$ 中 $\mathbb{P}$ 的全体稠密集构成可数族 $\{D_n : n \in \omega\}$。对任意 $p_0 \in \mathbb{P}$，递归选取下降序列 $p_0 \ge p_1 \ge p_2 \ge \dots$ 使 $p_{n+1} \in D_n$（每次利用 $D_n$ 的稠密性）。令 $G := \{q \in \mathbb{P} : \exists n \in \omega\,(p_n \le q)\}$。显然 $p_0 \in G$（故 $\mathbf{1} \in G$）；若 $q \in G$ 且 $q \le r$，则 $p_n \le q \le r$ 推出 $r \in G$；若 $q, r \in G$，取 $p_m \le q, p_n \le r$ 及 $k = \max(m, n)$，则 $p_k \in G$ 是两者的公共下界；且对每个 $n$ 有 $p_{n+1} \in G \cap D_n$。故 $G$ 是含 $p_0$ 的 $M$-脱殊滤子。

**2. 无原子性推出 $G \notin M$**：反设 $G \in M$，则 $D := \mathbb{P} \setminus G \in M$。任给 $p \in \mathbb{P}$，因 $\mathbb{P}$ 无原子，存在 $q_1, q_2 \le p$ 满足 $q_1 \perp q_2$。由于滤子 $G$ 中任意两元素必相容，$q_1, q_2$ 不可同属 $G$，故至少有一个落在 $D$ 中且 $\le p$。由此 $D \in M$ 稠密，但 $G \cap D = \emptyset$，与脱殊性矛盾！

**3. 含原子情形**：若 $p \in \mathbb{P}$ 是原子（任意 $q_1, q_2 \le p$ 皆相容），则主滤子 $G_p := \{r \in \mathbb{P} : \exists q \le p\,(q \le r)\} = \{r \in \mathbb{P} : r \parallel p\} \in M$ 本身就是 $M$-脱殊滤子！检验：若 $r_1, r_2 \in G_p$，取 $q_1, q_2 \le p$ 使 $q_i \le r_i$，由 $p$ 为原子得 $q_1 \parallel q_2$，取公共下界 $s \le q_1, q_2 \le p$，则 $s \in G_p$ 且 $s \le r_1, r_2$；对任意稠密集 $D \in M$，存在 $q \in D$ 满足 $q \le p$，而该 $q$ 自动属于 $G_p$！此时 $G_p \in M$ 且 $M[G_p] = M$（平凡扩张）。

</details>

**2. 完整证明有限集 $\Delta$-系统引理，并由此严格推导出 $\operatorname{Add}(\omega, \kappa) = \operatorname{Fn}(\kappa \times \omega, 2)$ 满足 c.c.c.。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 有限集 $\Delta$-系统引理**：设 $\mathcal{A}$ 为不可数有限集族。写作 $\mathcal{A} = \bigcup_{n \in \omega} \mathcal{A}_n$，其中 $\mathcal{A}_n = \{a \in \mathcal{A} : \lvert a \rvert = n\}$。因 $\omega_1$ 正则，必存在 $n \ge 1$ 使 $\mathcal{A}_n$ 不可数。对 $n$ 归纳：
- $n = 1$：$\mathcal{A}_1$ 全是互异单点集，两两交为 $\emptyset$，即花心 $r = \emptyset$ 的不可数 $\Delta$-系统。
- $n \ge 2$：令 $U = \bigcup \mathcal{A}_n$。
  - 若存在 $x \in U$ 属于不可数多个 $a \in \mathcal{A}_n$，则 $\mathcal{A}' = \{a \setminus \{x\} : a \in \mathcal{A}_n, x \in a\}$ 是不可数 $(n-1)$-元集族；由归纳假设得不可数 $\Delta$-系统 $\mathcal{B}' \subseteq \mathcal{A}'$（花心 $r'$），则 $\{b \cup \{x\} : b \in \mathcal{B}'\}$ 是以 $r' \cup \{x\}$ 为花心的不可数 $\Delta$-系统。
  - 若每个 $x \in U$ 至多属于可数个 $a \in \mathcal{A}_n$，按超限递归对 $\alpha \lt \omega_1$ 选 $a_\alpha \in \mathcal{A}_n$ 与 $W_\alpha = \bigcup_{\beta \lt \alpha} a_\beta$ 不交：因 $W_\alpha$ 可数且每点仅碰可数个成员，碰 $W_\alpha$ 的成员总共可数，故总可选出 $a_\alpha$。得不可数两两不交族（花心 $r = \emptyset$）。

**2. 推导 $\operatorname{Add}(\omega, \kappa)$ 的 c.c.c.**：反设 $\{p_\alpha : \alpha \lt \omega_1\}$ 为不可数反链。对每个固定有限集 $d \subset \kappa \times \omega$，函数空间 $2^d$ 是有限的（大小为 $2^{\lvert d \rvert}$），故不可能有不可数个互异条件共享同一定义域 $d$；于是定义域集 $\mathcal{D} = \{\operatorname{dom}(p_\alpha) : \alpha \lt \omega_1\}$ 必不可数。先为每个 $d \in \mathcal{D}$ 选一个代表 $\alpha_d$，再对 $\mathcal{D}$ 用 $\Delta$-系统引理，得不可数 $S \subseteq \omega_1$ 使 $\{\operatorname{dom}(p_\alpha) : \alpha \in S\}$ 构成花心为有限集 $r$ 的 $\Delta$-系统。因 $2^r$ 有限而 $S$ 不可数，由抽屉原理存在 $\alpha \ne \beta \in S$ 使 $p_\alpha \upharpoonright r = p_\beta \upharpoonright r$。从而 $p_\alpha \cup p_\beta \in \operatorname{Add}(\omega, \kappa)$ 同时扩张 $p_\alpha$ 与 $p_\beta$，与 $p_\alpha \perp p_\beta$ 矛盾！

</details>

**3. 证明若 $\mathbb{P} \in M$ 在 $M$ 内满足 c.c.c.，则 $M[G]$ 保持一切共尾性与一切基数（请务必同时说明后继基数与极限基数为何均被保持）。**

<details markdown="1">
<summary>点击显示答案</summary>

**第一步（可数逼近引理）**：设 $f\colon A \to B$ 在 $M[G]$ 中（$A, B \in M$），取 $p_0 \in G$ 使 $p_0 \Vdash \text{“}\dot{f}\colon \check{A} \to \check{B}\text{ 是函数”}$。在 $M$ 内令 $F(a) = \{b \in B : \exists q \le p_0\,(q \Vdash \dot{f}(\check{a}) = \check{b})\}$。由真值引理知 $f(a) \in F(a)$。在 $M$ 中为每个 $b \in F(a)$ 挑出见证条件 $q_b \le p_0$，不同 $b_1 \ne b_2$ 对应的 $q_{b_1}, q_{b_2}$ 必不相容（否则公共下界力迫 $\check{b}_1 = \check{b}_2$），故 $\{q_b : b \in F(a)\} \in M$ 是反链；由 c.c.c. 得 $\lvert F(a) \rvert^M \le \aleph_0$。

**第二步（保一切共尾性）**：设 $\lambda \in \mathrm{Ord}^M$ 是极限序数，记 $\gamma = \operatorname{cf}^{M[G]}(\lambda)$。总有 $\omega \le \gamma \le \operatorname{cf}^M(\lambda)$。取 $M[G]$ 中共尾函数 $f\colon \gamma \to \lambda$，按第一步得 $F\colon \gamma \to [\lambda]^{\le\omega}$ 属于 $M$ 使 $f(\xi) \in F(\xi)$。在 $M$ 中 $S = \bigcup_{\xi \lt \gamma} F(\xi)$ 在 $\lambda$ 中共尾，且由 $M \models \mathrm{AC}$ 与 $\gamma \ge \aleph_0$ 得 $\lvert S \rvert^M \le \gamma \cdot \aleph_0 = \gamma$。于是 $\operatorname{cf}^M(\lambda) \le \lvert S \rvert^M \le \gamma = \operatorname{cf}^{M[G]}(\lambda)$，故 $\operatorname{cf}^{M[G]}(\lambda) = \operatorname{cf}^M(\lambda)$。

**第三步（保一切基数，含极限基数）**：
- 若 $\kappa$ 是 $M$ 中的无限正则基数（特别是所有后继基数 $\mu^+$ 以及 $\omega$），则 $\operatorname{cf}^{M[G]}(\kappa) = \operatorname{cf}^M(\kappa) = \kappa$，而任何序数的共尾性必为基数，故 $\kappa$ 在 $M[G]$ 中仍是正则基数。
- 若 $\lambda$ 是 $M$ 中的无限极限基数，则在 $M$ 中 $\lambda = \sup\{\mu^+ : \mu \lt \lambda\}$ 是一族后继基数（全是正则基数！）的上确界。既然每个 $\mu^+$ 在 $M[G]$ 中都仍是基数，一族无上界基数的上确界 $\lambda$ 也不可能存在更小序数到它的满射（否则若 $g\colon \alpha \twoheadrightarrow \lambda$ 且 $\alpha \lt \lambda$，取满足 $\alpha \lt \mu^+ \lt \lambda$ 的后继基数，将产生 $\alpha$ 到 $\mu^+$ 的满射，矛盾！），故 $\lambda$ 在 $M[G]$ 中仍是基数。

</details>

**4. 验证 $\mathrm{Coll}(\omega_1^M, \omega_2^M)$ 是可数闭的，证明它不添加任何新实数且保持 $\omega_1^M$，却能把 $M \models 2^{\aleph_0} = \aleph_2$ 变成 $M[G] \models \mathrm{CH}$。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 可数闭**：$\mathrm{Coll}(\omega_1^M, \omega_2^M)$ 的元素是满足 $\lvert \operatorname{dom}(p) \rvert^M \le \aleph_0$ 的偏函数 $p\colon \omega_1^M \rightharpoonup \omega_2^M$，排序为 $q \le p \iff q \supseteq p$。任给可数下降链 $p_0 \subseteq p_1 \subseteq p_2 \subseteq \dots$，并集 $q = \bigcup_{n \in \omega} p_n$ 仍是偏函数，且 $\operatorname{dom}(q) = \bigcup_{n \in \omega} \operatorname{dom}(p_n)$ 为可数个可数集之并，故 $\lvert \operatorname{dom}(q) \rvert^M \le \aleph_0$，即 $q \in \mathbb{P}$ 是下界。

**2. 不添新实数与保 $\omega_1$**：设 $\dot{f}$ 与 $p_0 \in G$ 满足 $p_0 \Vdash \dot{f}\colon \check{\omega} \to \check{A}$（取 $A = 2$ 或 $A = \omega_1^M$）。对任意 $r \le p_0$，在 $M$ 内递归选下降链 $r \ge r_0 \ge r_1 \ge \dots$ 与 $a_n \in A$ 使 $r_n \Vdash \dot{f}(\check{n}) = \check{a}_n$。由可数闭性取下界 $q = \bigcup_{n \in \omega} r_n \in \mathbb{P}$，令 $g = \{(n, a_n) : n \in \omega\} \in M$，则 $q \Vdash \dot{f} = \check{g}$。故 $\{q \le p_0 : \exists g \in M\,(q \Vdash \dot{f} = \check{g})\}$ 在 $p_0$ 下方稠密，从而 $f = g \in M$！取 $A = 2$ 知 $\mathbb{R}^{M[G]} = \mathbb{R}^M$；取 $A = \omega_1^M$ 知不存在新函数 $\omega \to \omega_1^M$，故 $\omega_1^{M[G]} = \omega_1^M$。

**3. 恢复 $\mathrm{CH}$**：对每个 $\alpha \lt \omega_1^M$ 与 $\beta \lt \omega_2^M$，$D_\alpha = \{p : \alpha \in \operatorname{dom}(p)\}$ 与 $E_\beta = \{p : \beta \in \operatorname{ran}(p)\}$ 在 $M$ 内稠密（因 $\lvert \operatorname{dom}(p) \rvert^M \le \aleph_0 \lt \omega_1^M$，总能从 $\omega_1^M \setminus \operatorname{dom}(p)$ 中选出未用位置填入 $\beta$）。由脱殊性，$F = \bigcup G \in M[G]$ 是满射 $\omega_1^M \twoheadrightarrow \omega_2^M$。又因 $M \models 2^{\aleph_0} = \aleph_2$，在 $M$ 中已有双射 $h\colon \omega_2^M \xrightarrow{\sim} \mathbb{R}^M = \mathbb{R}^{M[G]}$；复合 $h \circ F\colon \omega_1^{M[G]} \twoheadrightarrow \mathbb{R}^{M[G]}$ 在 $M[G]$ 中给出满射，而康托尔定理知 $\lvert \mathbb{R}^{M[G]} \rvert \ge \aleph_1^{M[G]}$，故 $M[G] \models 2^{\aleph_0} = \aleph_1$，即 $\mathrm{CH}$ 成立！

</details>

**5. 证明弱齐性偏序集的齐性定理（$\mathbf{1}$ 裁决一切带地面模型参数的公式），并由此严格推导出 $\mathrm{HOD}^{M[G]} \subseteq M$（以及当 $\mathbb{P} \in \mathrm{OD}^M$ 时 $\mathrm{HOD}^{M[G]} \subseteq \mathrm{HOD}^M$）。**

<details markdown="1">
<summary>点击显示答案</summary>

**1. 齐性定理证明**：设 $\mathbb{P} \in M$ 弱齐性，$a_1, \dots, a_k \in M$。反设 $\mathbf{1} \not\Vdash \varphi(\check{a}_1, \dots, \check{a}_k)$ 且 $\mathbf{1} \not\Vdash \neg\varphi(\check{a}_1, \dots, \check{a}_k)$。由后者存在 $p \in \mathbb{P}$ 使 $p \Vdash \varphi(\check{a}_1, \dots, \check{a}_k)$；由前者存在 $q \in \mathbb{P}$ 使 $q \Vdash \neg\varphi(\check{a}_1, \dots, \check{a}_k)$。按弱齐性，取 $\pi \in \operatorname{Aut}(\mathbb{P})$ 使 $\pi(p) \parallel q$。因为自同构提升满足 $\tilde{\pi}(\check{a}_i) = \check{a}_i$ 且保持力迫关系，立刻得 $\pi(p) \Vdash \varphi(\check{a}_1, \dots, \check{a}_k)$。取 $\pi(p)$ 与 $q$ 的公共下界 $r$，则 $r$ 同时力迫 $\varphi(\check{a}_1, \dots, \check{a}_k)$ 与 $\neg\varphi(\check{a}_1, \dots, \check{a}_k)$，矛盾！

**2. 推导 $\mathrm{HOD}^{M[G]} \subseteq M$**：对 $X \in \mathrm{HOD}^{M[G]}$ 做 $\in$-归纳，假设 $X \subseteq M$。由 $X \in \mathrm{OD}^{M[G]}$，存在公式 $\psi$ 及序数 $\theta, \vec{\gamma} \in \mathrm{Ord}^M$ 使 $X = \{z \in V_\theta^{M[G]} : V_\theta^{M[G]} \models \psi(z, \vec{\gamma})\}$。记 $\varphi(z, \theta, \vec{\gamma})$ 为“$z \in V_\theta \land V_\theta \models \psi(z, \vec{\gamma})$”，并令 $\beta = \operatorname{rank}(X) \in \mathrm{Ord}^M$，则 $X \subseteq V_\beta^M$。对任意 $z \in V_\beta^M$，由真值引理与齐性定理得

$$z \in X \iff M[G] \models \varphi(z, \theta, \vec{\gamma}) \iff \bigl(\mathbf{1} \Vdash_{\mathbb{P}} \varphi(\check{z}, \check{\theta}, \check{\vec{\gamma}})\bigr)^M.$$

于是 $X = \{z \in V_\beta^M : (\mathbf{1} \Vdash_{\mathbb{P}} \varphi(\check{z}, \check{\theta}, \check{\vec{\gamma}}))^M\}$。由可定义性引理与 $M$ 内分离公理立得 $X \in M$，完成归纳。

**3. 当 $\mathbb{P} \in \mathrm{OD}^M$ 时**：把归纳假设加强为 $X \subseteq \mathrm{HOD}^M$。上述定义式只用到序数 $\beta, \theta, \vec{\gamma}$ 以及序数可定义的参数 $\mathbb{P} \in \mathrm{OD}^M$，故该定义在 $M$ 中仅依赖序数参数（结合反映原理压进充分大的 $V_\eta^M$），由此 $X \in \mathrm{OD}^M$；再结合 $X \subseteq \mathrm{HOD}^M$ 即得 $X \in \mathrm{HOD}^M$。

</details>

---

## 8. 参考

- **Paul J. Cohen**, *The Independence of the Continuum Hypothesis* (I & II), *Proceedings of the National Academy of Sciences* 50 (1963), 1143–1148 & 51 (1964), 105–110：力迫法的开山原始论文。
- **Kenneth Kunen**, *Set Theory*（Studies in Logic, Vol. 34, College Publications, 2011; 或 1980 版 *Set Theory: An Introduction to Independence Proofs*），第 IV 章（Forcing）：力迫基本定理、c.c.c.、$\Delta$-系统引理、Cohen 证 $\neg\mathrm{CH}$ 与弱齐性力迫的教科书黄金标准。
- **Thomas Jech**, *Set Theory*（3rd Millennium Edition, Springer, 2003），第 14–16 章：力迫法、布尔值模型、坍缩力迫与对称模型全面参考。
- **Nik Weaver**, *Forcing for Mathematicians*（World Scientific, 2014）：面向一般数学家（非专业逻辑学家）的紧凑、直观的力迫教程。
- **Timothy Y. Chow**, *A Beginner's Guide to Forcing*（arXiv:0712.1320）：公认最通透的力迫法概念导读。
