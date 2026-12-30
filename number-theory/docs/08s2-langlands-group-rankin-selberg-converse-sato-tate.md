# 全局 Langlands 群、$L$-群与函子性、Rankin–Selberg、逆定理与广义 Sato–Tate 定理

> **路线图位置**：数论与自守形式 · 第五篇（模形式、谱理论与自守表示）· 第 8s2 章
> **前置知识**：[第 8 章 $\mathrm{GL}_n(\mathbb{A}_{\mathbb{Q}})$ 的尖点自守表示与自守 $L$-函数](./08-cuspidal-automorphic-representations.md)、[第 8s 章 局部朗兰兹对应、Weil–Deligne 表示与 Arthur 参数](./08s-local-langlands-weil-deligne-arthur.md)、[第 21 章 Maass 波形、双曲谱理论与迹公式](./21-maass-forms-spectral-theory-trace-formula.md)、[第 5 章 伽罗瓦表示与 Artin $L$-函数](./05-galois-representations-artin-l-functions.md)、[第 6 章 $p$-进数、阿代尔环与 Tate 论文直觉](./06-p-adic-numbers-adeles-tate-thesis.md)、[抽象代数第 6 章 群表示与对偶表示](../../abstract-algebra/docs/06-group-representations.md)
> **学习目标**：掌握约化群的复对偶群 $\widehat{G}$、$L$-群 ${}^LG = \widehat{G} \rtimes G_F$（含标量限制槽位置换的显式构造）与一般 Langlands 函子性原理；理解为何绝对伽罗瓦群 $G_F$ 与全局 Weil 群 $W_F$ 装不下一般自守表示，从而引出 Arthur 全局 Langlands 群 $L_F$ 与等重和范畴的 Tannakian 图景；掌握 $\mathrm{GL}_n$ 上 Whittaker 模型、Rankin–Selberg 积分与 $L(s, \pi \times \pi')$ 的解析延拓、极点判据、强重数一定理及二次型递推正性证明；精通从 Hecke、Weil 到 Cogdell–Piatetski-Shapiro 的逆定理体系及其与结合律联手构造函子提升的标准策略；完整推导从对称幂全纯无零点到广义 Sato–Tate 等分布的 Serre 准则，厘清 $\nu^{-it}$ 振荡障碍、对数加权平均与 Goursat 引理锁死的联合独立半圆律。

---

## 1. 一句话总结

**$L$-群 ${}^LG$ 的同态把看似孤立的基变换、自守诱导、张量积与对称幂统一进 Langlands 函子性，而 conjectural 全局 Langlands 群 $L_F$ 将全体等重自守表示组织成单一群表示范畴；在解析执行层面，Rankin–Selberg $L$-函数提供极点判据与强重数一，逆定理把 $L$-函数的解析好性质反向锻造成自守性，而由对称幂无零点驱动的广义 Sato–Tate 定理则将这些高维表示的谱信息精准翻译为素数处 Frobenius 共轭类的等分布律。**

---

## 2. 复对偶群 $\widehat{G}$、$L$-群 ${}^LG$ 与 Langlands 函子性

在[第 8 章](./08-cuspidal-automorphic-representations.md)与[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)中，我们主要聚焦于一般线性群 $\mathrm{GL}_n$。但在朗兰兹纲领中，真正把不同维数、不同数域乃至不同古典群上的自守形式彼此串联起来的桥梁，并非群 $G$ 之间的同态，而是它们的**对偶群**之间的同态。

### 2.1 根系对偶与复对偶群 $\widehat{G}$

设 $G$ 是数域 $F$ 上的连通约化代数群，在代数闭包 $\bar{F}$ 上选定极大环面 $T \subset G_{\bar{F}}$ 与包含它的 Borel 子群 $B \subset G_{\bar{F}}$。它的组合骨架由**带基根资料（based root datum）**唯一决定：

$$\Psi_0(G) = \bigl(X^*(T),\, \Delta,\, X_*(T),\, \Delta^\vee\bigr),$$

其中 $X^*(T) = \operatorname{Hom}(T_{\bar{F}}, \mathbb{G}_m)$ 是特征标格，$X_*(T) = \operatorname{Hom}(\mathbb{G}_m, T_{\bar{F}})$ 是余特征标格，二者通过自然配对 $\langle\cdot, \cdot\rangle\colon X^*(T) \times X_*(T) \to \mathbb{Z}$ 互为对偶，$\Delta \subset \Phi \subset X^*(T)$ 是单根系，$\Delta^\vee \subset \Phi^\vee \subset X_*(T)$ 是单余根系。

Langlands 在 1967 年致 Weil 的著名信件中敏锐地发现：若把特征标与余特征标、根与余根**彻底对调**，得到对偶带基根资料

$$\Psi_0(G)^\vee := \bigl(X_*(T),\, \Delta^\vee,\, X^*(T),\, \Delta\bigr),$$

它恰好决定了一个唯一的复连通约化群 $\widehat{G}$（称为 $G$ 的 **Langlands 复对偶群**，Langlands dual group），其极大环面为 $\widehat{T} = X^*(T) \otimes_{\mathbb{Z}} \mathbb{C}^\times$。对常用古典群，根与余根的对调（特别是长根与短根互换、单连通与伴随型互换）给出如下速查表：

| 原约化群 $G$ | 根系类型 | Langlands 复对偶群 $\widehat{G}$ | 对偶根系类型 | 关键特征 |
| :--- | :--- | :--- | :--- | :--- |
| $\mathrm{GL}_n$ | $A_{n-1}$（自对偶） | $\mathrm{GL}_n(\mathbb{C})$ | $A_{n-1}$ | 完全自对偶，Satake 参数直接是 $\mathrm{GL}_n(\mathbb{C})$ 半单共轭类 |
| $\mathrm{SL}_n$ | $A_{n-1}$（单连通） | $\mathrm{PGL}_n(\mathbb{C})$ | $A_{n-1}$（伴随型） | 单连通群的对偶群是伴随群 |
| $\mathrm{PGL}_n$ | $A_{n-1}$（伴随型） | $\mathrm{SL}_n(\mathbb{C})$ | $A_{n-1}$（单连通） | 伴随群的对偶群是单连通群 |
| $\mathrm{Sp}_{2n}$ | $C_n$ | $\mathrm{SO}_{2n+1}(\mathbb{C})$ | $B_n$ | 长短根互换：$C_n \leftrightarrow B_n$ |
| $\mathrm{SO}_{2n+1}$ | $B_n$ | $\mathrm{Sp}_{2n}(\mathbb{C})$ | $C_n$ | 长短根互换：$B_n \leftrightarrow C_n$ |
| $\mathrm{SO}_{2n}$ | $D_n$ | $\mathrm{SO}_{2n}(\mathbb{C})$ | $D_n$ | 分裂偶正交群自对偶 |

### 2.2 $L$-群 ${}^LG = \widehat{G} \rtimes G_F$ 与标量限制的显式构造

如果 $G$ 在 $F$ 上**不是分裂的**（例如非分裂环面、酉群，或者下文至关重要的**Weil 标量限制** $\operatorname{Res}_{E/F}\mathrm{GL}_n$），绝对伽罗瓦群 $G_F = \operatorname{Gal}(\bar{F}/F)$ 会通过一个非平凡同态作用在带基根资料 $\Psi_0(G)$ 上，从而经由固定的一组 pinning（销钉，即单根子群上的基向量选择）提升为 $G_F$ 在 $\widehat{G}$ 上的代数自同构作用 $\rho_G\colon G_F \to \operatorname{Aut}(\widehat{G})$。

**定义（$L$-群）**：$G$ 的 **$L$-群（Langlands dual group / $L$-group）**定义为半直积

$$\boxed{\;{}^LG := \widehat{G} \rtimes G_F\;}$$

（在需要精细编码局部/全局阿基米德与分歧信息时，也常取 Weil 形式 ${}^LG = \widehat{G} \rtimes W_F$，其中 $W_F$ 经由满射 $W_F \twoheadrightarrow G_F$ 作用在 $\widehat{G}$ 上；当 $G$ 在 $F$ 上分裂时作用平凡，退化为直积 ${}^LG = \widehat{G} \times G_F$）。

**核心范例：Weil 标量限制的 $L$-群与槽位置换**

设 $E_1, \dots, E_r$ 是 $F$ 的有限可分扩张，考虑 $F$ 上的约化群

$$G = \prod_{i=1}^r \operatorname{Res}_{E_i/F} \mathrm{GL}_{n_i}.$$

它的 $F$-有理点就是 $G(F) = \prod_{i=1}^r \mathrm{GL}_{n_i}(E_i)$，阿代尔点是 $G(\mathbb{A}_F) = \prod_{i=1}^r \mathrm{GL}_{n_i}(\mathbb{A}_{E_i})$。基变换到代数闭包 $\bar{F}$ 上时，由于 $E_i \otimes_F \bar{F} \cong \prod_{t \in \operatorname{Hom}_F(E_i, \bar{F})} \bar{F}$，群 $G_{\bar{F}}$ 分裂成每个嵌入一个拷贝的乘积：

$$G_{\bar{F}} \cong \prod_{i=1}^r \prod_{t \in \operatorname{Hom}_F(E_i, \bar{F})} \mathrm{GL}_{n_i, \bar{F}}.$$

因此其复对偶群为

$$\widehat{G} = \prod_{i=1}^r \prod_{t \in \operatorname{Hom}_F(E_i, \bar{F})} \mathrm{GL}_{n_i}(\mathbb{C}).$$

伽罗瓦元素 $\sigma \in G_F$ 如何作用在 $\widehat{G}$ 的元素 $g = (g_{i, t})_{i, t}$ 上？由于 $\sigma$ 在嵌入集合 $\operatorname{Hom}_F(E_i, \bar{F})$ 上以复合 $t \mapsto \sigma \circ t$ 左作用，它**把第 $t$ 号槽位（slot）中的矩阵搬运到第 $\sigma \circ t$ 号槽位**！按左群作用的标准写法，第 $t$ 号槽位的新值为

$$\boxed{\;(\sigma \cdot g)_{i,\, t} = g_{i,\, \sigma^{-1} \circ t} \qquad \bigl(\forall\, \sigma \in G_F,\;\; t \in \operatorname{Hom}_F(E_i, \bar{F})\bigr).\;}$$

（验算左作用律：$(\sigma_1\sigma_2 \cdot g)_{i,t} = g_{i, (\sigma_1\sigma_2)^{-1}\circ t} = g_{i, \sigma_2^{-1}\circ (\sigma_1^{-1}\circ t)} = (\sigma_2 \cdot g)_{i, \sigma_1^{-1}\circ t} = (\sigma_1 \cdot (\sigma_2 \cdot g))_{i,t}$！）

这个极其具体的**槽位置换（slot permutation）**构造，正是下文基变换与自守诱导两个核心函子提升的统一源头！

### 2.3 $L$-同态与一般 Langlands 函子性原理

设 $G, G'$ 是 $F$ 上两个连通约化群（此处设 $G'$ 在 $F$ 上拟分裂，尤其取 $G' = \mathrm{GL}_N$）。一个 **$L$-同态（$L$-homomorphism）** $u\colon {}^LG \to {}^LG'$ 是满足以下条件的连续同态：

**1.** $u$ 与两个 $L$-群到 $G_F$（或 $W_F$）的自然投射相容，即 $u(\widehat{G}) \subseteq \widehat{G}'$ 且对一切 $\sigma \in G_F$ 有 $u(1 \rtimes \sigma) = c(\sigma) \rtimes \sigma$；

**2.** 限制 $u|_{\widehat{G}}\colon \widehat{G} \to \widehat{G}'$ 是复代数群的正则同态。

回忆对 $G(\mathbb{A}_F)$ 的尖点（或更一般地，自守）表示 $\pi = \bigotimes'_v \pi_v$，在几乎所有有限素位 $v \notin S$（未分歧素位），局部表示 $\pi_v$ 由 Satake 同构唯一对应于半直积 $\widehat{G} \rtimes \langle\mathrm{Frob}_v\rangle$ 中的一个半单 $\widehat{G}$-共轭类 $a_v(\pi) = t_v \rtimes \mathrm{Frob}_v$（其中 $\mathrm{Frob}_v$ 为几何 Frobenius；当 $G = \mathrm{GL}_n$ 时 $a_v(\pi)$ 就是 $\mathrm{GL}_n(\mathbb{C})$ 中的对角矩阵类 $\operatorname{diag}(\alpha_{v,1}, \dots, \alpha_{v,n})$）。

**猜想（一般 Langlands 函子性原理，Functoriality Principle）**：设 $u\colon {}^LG \to {}^L\mathrm{GL}_N = \mathrm{GL}_N(\mathbb{C}) \times G_F$ 是任意 $L$-同态，$\pi$ 是 $G(\mathbb{A}_F)$ 的自守表示（在非 $\mathrm{GL}_n$ 情形为缓增全局 $L$-包）。则存在 $\mathrm{GL}_N(\mathbb{A}_F)$ 上**唯一的等重和（isobaric sum）**

$$u_* \pi = \Pi_1 \boxplus \Pi_2 \boxplus \cdots \boxplus \Pi_r$$

（其中每个 $\Pi_k$ 是 $\mathrm{GL}_{N_k}(\mathbb{A}_F)$ 的尖点自守表示，$\sum_{k=1}^r N_k = N$），使得在几乎所有未分歧素位 $v \notin S$ 处，其局部 Satake 参数恰好等于 $u$ 推前的共轭类：

$$\boxed{\;a_v(u_* \pi) = u\bigl(a_v(\pi)\bigr) \in \mathrm{GL}_N(\mathbb{C})/\text{共轭}\;}$$

（在全局完备层面，更要求对每个局部素位 $v$ 都有 $\operatorname{rec}(u_*\pi_v) = u \circ \operatorname{rec}(\pi_v)$，从而自动蕴含 $L(s, u_*\pi) = L(s, \pi, u)$）。

需要强调：**等重和** $\Pi_1 \boxplus \cdots \boxplus \Pi_r$ 是通过抛物诱导的 Langlands 商（见[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)第 3.3 节）定义的 $\mathrm{GL}_N(\mathbb{A}_F)$ 自守表示，其 $L$-函数精确满足 $L(s, \boxplus_k \Pi_k) = \prod_k L(s, \Pi_k)$。即便 $\pi$ 是不可约尖点表示，推前 $u_*\pi$ 也可能分解成多个尖点块的等重和（例如 $\mathrm{GL}_2$ 的 CM 尖点表示做对称平方 $\operatorname{Sym}^2\pi$ 会拆成 $\chi \boxplus \Pi'$！）。唯一性则由第 4 节的**强重数一定理**无条件保证。

### 2.4 四大核心函子提升与 Satake 参数变换

几乎所有数论应用中的朗兰兹函子性，都围绕以下四个显式 $L$-同态展开：

**(a) 基变换（Base Change）$\mathrm{BC}_{E/F}\colon \mathrm{GL}_n/F \longrightarrow \mathrm{GL}_n/E$**

取 $G = \mathrm{GL}_n$ 与 $G' = \operatorname{Res}_{E/F}\mathrm{GL}_n$（$d = [E:F]$）。构造对角嵌入 $L$-同态

$$u_{\mathrm{BC}}\colon \mathrm{GL}_n(\mathbb{C}) \times G_F \longrightarrow \Bigl(\prod_{t \in \operatorname{Hom}_F(E,\bar{F})} \mathrm{GL}_n(\mathbb{C})\Bigr) \rtimes G_F, \qquad g \rtimes \sigma \longmapsto (g, g, \dots, g) \rtimes \sigma.$$

因为 $G_F$ 只是置换槽位，常向量 $(g, \dots, g)$ 在 $G_F$ 作用下不变，故 $u_{\mathrm{BC}}$ 是良定义的群同态！考察在未分歧有限素位 $v$ 上方的一个 $E$-素位 $w \mid v$，设其剩余域次数为 $f_w = [k_w : k_v]$。由于 $\mathrm{Frob}_w = \mathrm{Frob}_v^{f_w}$，把 $a_v(\pi) \rtimes \mathrm{Frob}_v$ 送进 $u_{\mathrm{BC}}$ 后做 $f_w$ 次幂，即得 $w$ 处的 Satake 参数：

$$\boxed{\;a_w\bigl(\mathrm{BC}_{E/F}(\pi)\bigr) = a_v(\pi)^{f_w} \qquad \bigl(\{\alpha_1, \dots, \alpha_n\} \longmapsto \{\alpha_1^{f_w}, \dots, \alpha_n^{f_w}\}\bigr).\;}$$

（在伽罗瓦侧，这精确对应于把表示 $\rho\colon G_F \to \mathrm{GL}_n(\mathbb{C})$ **限制**到子群 $G_E$！当 $E/F$ 是素数次循环扩张时，Arthur–Clozel 1989 用迹公式无条件证明了 $\mathrm{GL}_n$ 的基变换存在性，从而可解扩张的基变换全部成立。）

**(b) 自守诱导（Automorphic Induction）$\mathrm{AI}_{E/F}\colon \mathrm{GL}_n/E \longrightarrow \mathrm{GL}_{nd}/F$**

反过来，取 $G = \operatorname{Res}_{E/F}\mathrm{GL}_n$ 与 $G' = \mathrm{GL}_{nd}$。把 $\mathbb{C}^{nd}$ 写作按嵌入集 $I = \operatorname{Hom}_F(E, \bar{F})$ 索引的直和 $\bigoplus_{t \in I} \mathbb{C}^n$。定义 $L$-同态

$$u_{\mathrm{AI}}\colon \Bigl(\prod_{t \in I} \mathrm{GL}_n(\mathbb{C})\Bigr) \rtimes G_F \longrightarrow \mathrm{GL}_{nd}(\mathbb{C}) \times G_F,$$

将 $(g_t)_{t \in I} \rtimes \sigma$ 映为分块单倍矩阵（block-monomial matrix）：先按 $\sigma$ 置换直和项 $t \mapsto \sigma \circ t$，再在每个槽位 $t$ 上左乘 $g_t$。考察未分歧素位 $v$ 在 $E$ 中的分裂 $v\mathcal{O}_E = \prod_{w \mid v} \mathfrak{p}_w$（剩余次数 $f_w$ 满足 $\sum_{w \mid v} f_w = d$）。$\mathrm{Frob}_v$ 把嵌入集 $I$ 拆成若干个轨道，每条轨道恰对应一个 $w \mid v$ 且长度为 $f_w$！在长度为 $f_w$ 的循环置换块上，矩阵乘积的 $f_w$ 次幂的对角块正是 $a_w(\pi)$。利用线性代数恒等式 $\det\!\bigl(I_{f_w n} - T\cdot P_{\text{cycle}}(A_1,\dots,A_{f_w})\bigr) = \det\!\bigl(I_n - T^{f_w} A_1\cdots A_{f_w}\bigr)$，局部特征多项式精确变换为：

$$\boxed{\;1 - \alpha\, T \;\longmapsto\; 1 - \alpha\, T^{f_w} = \prod_{r=0}^{f_w - 1}\!\bigl(1 - \zeta_{f_w}^r \alpha^{1/f_w}\, T\bigr),\qquad L_v\bigl(s, \mathrm{AI}_{E/F}(\pi)\bigr) = \prod_{w \mid v} L_w(s, \pi).\;}$$

于是在全局上恒有 $L(s, \mathrm{AI}_{E/F}(\pi)) = L(s, \pi)$！在伽罗瓦侧，这正是**诱导表示** $\operatorname{Ind}_{G_E}^{G_F}(\rho)$（Arthur–Clozel 同样对可解扩张 $E/F$ 完整证明了自守诱导存在性）。

**(c) Rankin–Selberg 张量积（Automorphic Tensor Product）$\pi \boxtimes \pi'\colon \mathrm{GL}_n \times \mathrm{GL}_m \longrightarrow \mathrm{GL}_{nm}$**

取 $G = \mathrm{GL}_n \times \mathrm{GL}_m$ 与 $G' = \mathrm{GL}_{nm}$，$L$-同态取矩阵的 Kronecker 张量积：

$$u_{\boxtimes}\colon \bigl(\mathrm{GL}_n(\mathbb{C}) \times \mathrm{GL}_m(\mathbb{C})\bigr) \times G_F \longrightarrow \mathrm{GL}_{nm}(\mathbb{C}) \times G_F, \qquad (A, B) \rtimes \sigma \longmapsto (A \otimes B) \rtimes \sigma.$$

在未分歧素位 $v$，若 $\pi_v$ 的 Satake 参数为 $\{\alpha_1, \dots, \alpha_n\}$，$\pi'_v$ 的 Satake 参数为 $\{\beta_1, \dots, \beta_m\}$，则 $\pi \boxtimes \pi'$ 的 Satake 参数恰好是全体两两乘积

$$\bigl\{\alpha_i \beta_j \;\colon\; 1 \le i \le n,\; 1 \le j \le m\bigr\}.$$

（目前除 $\mathrm{GL}_2 \times \mathrm{GL}_2 \to \mathrm{GL}_4$（Ramakrishnan 2000）与 $\mathrm{GL}_2 \times \mathrm{GL}_3 \to \mathrm{GL}_6$（Kim–Shahidi 2002）外，一般高秩张量积 $\pi \boxtimes \pi'$ 的自守存在性仍是朗兰兹纲领最核心的公开难题！）

**(d) 对称幂提升（Symmetric Power Lift）$\operatorname{Sym}^j \pi\colon \mathrm{GL}_2 \longrightarrow \mathrm{GL}_{j+1}$**

取 $G = \mathrm{GL}_2$ 与 $G' = \mathrm{GL}_{j+1}$，$L$-同态取 $\mathrm{GL}_2(\mathbb{C})$ 的第 $j$ 次对称幂表示 $\operatorname{Sym}^j\colon \mathrm{GL}_2(\mathbb{C}) \to \mathrm{GL}_{j+1}(\mathbb{C})$。若 $\pi_v$ 的 Satake 参数为 $\{\alpha_v, \beta_v\}$，则 $\operatorname{Sym}^j \pi$ 在 $v$ 处的 Satake 参数为

$$\bigl\{\alpha_v^j,\; \alpha_v^{j-1}\beta_v,\; \dots,\; \alpha_v \beta_v^{j-1},\; \beta_v^j\bigr\}.$$

由于 $\mathrm{GL}_2(\mathbb{C})$ 的表示环满足经典 **Clebsch–Gordan 恒等式** $\mathbb{C}^2 \otimes \operatorname{Sym}^{j+1}(\mathbb{C}^2) \cong \operatorname{Sym}^{j+2}(\mathbb{C}^2) \oplus \bigl(\det \otimes \operatorname{Sym}^j(\mathbb{C}^2)\bigr)$，在自守侧立刻对应递推关系：

$$\boxed{\;\pi \boxtimes \operatorname{Sym}^{j+1}\pi = \operatorname{Sym}^{j+2}\pi \boxplus \bigl(\omega_\pi \otimes \operatorname{Sym}^j\pi\bigr)\qquad (j \ge 0).\;}$$

特别当中心特征平凡（$\omega_\pi = \mathbf{1}$）时，化为极其简洁的递推 $\pi \boxtimes \operatorname{Sym}^{j+1}\pi = \operatorname{Sym}^{j+2}\pi \boxplus \operatorname{Sym}^j\pi$。（注意：当 $\pi$ 是有理数域上的正则代数尖点形式，即全纯权 $k \ge 2$ 新形式时，Newton–Thorne 2021 已无条件证明了全部 $\operatorname{Sym}^j\pi$ 的自守性；而对非代数 Maass 波形，目前仅知 $j \le 4$！）

### 2.5 从对称幂函子性秒推广义 Ramanujan 猜想与极点阶数判据

Langlands 函子性最震撼的威力之一，在于它能**把极其粗糙的通用平凡界自动放大为尖锐的广义 Ramanujan 猜想**！

**定理（对称幂自守性 $\implies$ $\mathrm{GL}_2$ Ramanujan 猜想）**：设 $\pi$ 是 $\mathrm{GL}_2(\mathbb{A}_F)$ 的幺正尖点自守表示。若对任意整数 $j \ge 1$，对称幂提升 $\operatorname{Sym}^j\pi$ 都存在且为 $\mathrm{GL}_{j+1}(\mathbb{A}_F)$ 上幺正尖点表示的等重和，则对 $\pi$ 的每一个未分歧有限素位 $v$，其 Satake 参数 $\{\alpha_v, \beta_v\}$ 必满足

$$\boxed{\;\lvert\alpha_v\rvert = \lvert\beta_v\rvert = 1.\;}$$

**完整证明**：

**第一步（无条件的通用上界）**：对任意 $m \ge 1$ 与 $\mathrm{GL}_m(\mathbb{A}_F)$ 上任何幺正尖点自守表示 $\Pi$，Jacquet–Shalika（1981）证明了其每一个未分歧素位 $v$ 处的 Satake 参数 $\gamma$ 都严格满足

$$q_v^{-1/2} \lt \lvert\gamma\rvert \lt q_v^{1/2}$$

（我们将在第 4.3 节用 Rankin–Selberg $L$-函数的单极点性质给出这一界的自包含证明！）。特别地，对任意幺正等重和 $\Pi = \boxplus_k \Pi_k$，其全体 Satake 参数皆满足 $\lvert\gamma\rvert \lt q_v^{1/2}$。

**第二步（高次对称幂放大）**：固定未分歧素位 $v$。因为 $\pi$ 是幺正的，其中心特征 $\omega_\pi$ 在 $v$ 处满足 $\lvert\alpha_v \beta_v\rvert = \lvert\omega_{\pi, v}(\varpi_v)\rvert = 1$。对任意 $j \ge 1$，按假设 $\operatorname{Sym}^j\pi$ 是幺正等重和，而 $\alpha_v^j$ 与 $\beta_v^j$ 都是它的 Satake 参数！应用第一步的通用上界：

$$\lvert\alpha_v\rvert^j = \lvert\alpha_v^j\rvert \lt q_v^{1/2} \quad \Longleftrightarrow \quad \lvert\alpha_v\rvert^{2j} \lt q_v \quad \Longleftrightarrow \quad \lvert\alpha_v\rvert \lt q_v^{1/(2j)}.$$

**第三步（令 $j \to \infty$ 夹逼）**：让 $j \to \infty$，右边 $q_v^{1/(2j)} \to 1$，故必有 $\lvert\alpha_v\rvert \le 1$！完全对称地，对 $\beta_v^j$ 施行同样论证得 $\lvert\beta_v\rvert \le 1$。结合 $\lvert\alpha_v\rvert \cdot \lvert\beta_v\rvert = 1$，被迫导出

$$\lvert\alpha_v\rvert = \lvert\beta_v\rvert = 1!$$

（同样的技巧对任意 $\mathrm{GL}_n$ 只需用张量幂 $\pi^{\boxtimes j}$ 与 $(\pi^\vee)^{\boxtimes j}$ 即可把 $\lvert\alpha_{v,i}\rvert^j \lt q_v^{1/2}$ 瞬间压成 $\lvert\alpha_{v,i}\rvert = 1$！）

**另类全局判据：Rankin–Selberg 极点阶数矛盾**

即便不假定高次对称幂的自守性，我们也能直接利用 $L^S(s, \pi \times \pi^\vee)$ 在 $s = 1$ 处**仅有单极点**的事实，给出一个极具启发性的全局极点阶数判据。设 $\pi$ 是 $\mathrm{GL}_2(\mathbb{A}_K)$ 上带平凡中心特征的幺正尖点自守表示。考察实变量 $\sigma \gt 1$ 时对数欧拉乘积的展开：

$$\log L^S(\sigma, \pi \times \pi^\vee) = \sum_{v \notin S} \sum_{m=1}^\infty \frac{\lvert\operatorname{tr}(a_v^m)\rvert^2}{m\, q_v^{m\sigma}} = \sum_{v \notin S} \frac{\lvert\operatorname{tr}(a_v)\rvert^2}{q_v^\sigma} + \sum_{v \notin S} \sum_{m \ge 2} \frac{\lvert\operatorname{tr}(a_v^m)\rvert^2}{m\, q_v^{m\sigma}}.$$

注意到第二项非负，而对 Dedekind $\zeta$-函数，$\log \zeta_K^S(\sigma) = \sum_{v \notin S} q_v^{-\sigma} + O(1)$（其中 $m \ge 2$ 尾项在 $\sigma \to 1^+$ 时一致有界）。假如 $\pi$ 在几乎所有未分歧素位 $v \notin S$ 处都具有实数型的非缓增 Satake 参数（$\alpha_v \in \mathbb{R}^\times, \beta_v = \alpha_v^{-1}$，从而 $\lvert\operatorname{tr}(a_v)\rvert = \lvert\alpha_v + \alpha_v^{-1}\rvert \ge 2$），则必有 $\lvert\operatorname{tr}(a_v)\rvert^2 \ge 4$，于是对 $\sigma \gt 1$：

$$\log L^S(\sigma, \pi \times \pi^\vee) \ge \sum_{v \notin S} \frac{4}{q_v^\sigma} = 4 \log \zeta_K^S(\sigma) - O(1).$$

两边取指数即得

$$\bigl\lvert\zeta_K^S(\sigma)\bigr\rvert^4 \ll \bigl\lvert L^S(\sigma, \pi \times \pi^\vee)\bigr\rvert \qquad (\sigma \to 1^+).$$

然而当 $\sigma \to 1^+$ 时，左端 $\lvert\zeta_K^S(\sigma)\rvert^4 \asymp (\sigma - 1)^{-4}$ 是 **$4$ 阶极点**，而右端对任何尖点表示 $\pi$ 只有 **$1$ 阶极点** $(\sigma - 1)^{-1}$——彻底矛盾！事实上，同样的比较立即可推出：使 $\lvert\operatorname{tr}(a_v)\rvert \ge 2$ 的素位集合的上 Dirichlet 密度不可能超过 $1/4$（若结合对称幂，这一密度一路压低到 $0$）。

---

## 3. 全局 Langlands 群 $L_F$（Arthur 猜想）与等重和范畴

如果朗兰兹互反律要把数域 $F$ 上**所有** $\mathrm{GL}_n(\mathbb{A}_F)$ 的等重自守表示都解释为某个群的 $n$ 维复表示，那么这个神秘的全局群究竟是什么？

### 3.1 为什么绝对伽罗瓦群 $G_F$ 和全局 Weil 群 $W_F$ 都不够用？

在[第 5 章](./05-galois-representations-artin-l-functions.md)与[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)中，我们已经见识过两个著名的数论群：$G_F = \operatorname{Gal}(\bar{F}/F)$ 与全局 Weil 群 $W_F$。但它们都远不足以承载全部自守表示：

**1. 绝对伽罗瓦群 $G_F$ 太"紧"了**：$G_F$ 是投射有限群（紧致、完全不连通），而复李群 $\mathrm{GL}_n(\mathbb{C})$ 在单位元附近没有非平凡闭子群（"no small subgroups"性质）。因此任何连续复表示 $\rho\colon G_F \to \mathrm{GL}_n(\mathbb{C})$ 必须把 $G_F$ 的某个开正规子群映到 $I_n$，从而**只能拥有有限像**（即 Artin 表示）。它甚至装不下最基本的 $n = 1$ 连续特征 $\lvert\cdot\rvert_{\mathbb{A}_F}^{it}$（$t \in \mathbb{R}\setminus\{0\}$），更装不下权 $k \ge 2$ 全纯模形式（对应的 $\ell$-进表示像在 $\mathrm{GL}_2(\mathbb{Z}_\ell)$ 中开且无限！）或带超越谱参数的 Maass 波形。

**2. 全局 Weil 群 $W_F$ 太"近交换"了**：全局 Weil 群 $W_F$ 通过全局类域论基本类构造，满足阿贝尔化 $W_F^{\mathrm{ab}} \cong C_F = F^\times \backslash \mathbb{A}_F^\times$，因此它完美吃下了全部 $n = 1$ 的 Hecke 特征，也吃下了通过有限扩张诱导的二面体表示。但是，$W_F$ 是相对 Weil 群 $W_{E/F}$ 的投射极限，而每个 $W_{E/F}$ 都是有限群 $\operatorname{Gal}(E/F)$ 被阿贝尔群 $C_E$ 的扩张！同样因 $\mathrm{GL}_n(\mathbb{C})$ 无小子群，任何连续有限维复表示 $\rho\colon W_F \to \mathrm{GL}_n(\mathbb{C})$ 必经过某个 $W_{E/F}$ 分解，因而其像的 Zariski 闭包的单位连通分支必然是**阿贝尔群（环面）**！换言之，$W_F$ 的连续复表示永远无法生成非交换单群如 $\mathrm{SU}(2)$ 或 $\mathrm{SL}_2(\mathbb{C})$——它把非 CM 全纯模形式和非二面体 Maass 尖点波形（特别是拥有连续阿基米德参数 $t \in \mathbb{R}$ 且 Satake 参数稠密分布于 $\mathrm{SU}(2)$ 的波形）统统挡在了门外！

### 3.2 Arthur 全局 Langlands 群 $L_F$（亦记 $D_F$）的公理化图景

为了把所有尖点自守表示——无论是代数的还是非代数的 Maass 波形——全部纳入统一的群表示论，Langlands（1979）预言并由 Arthur（2002）系统公理化了**全局 Langlands 群（automorphic Langlands group）** $L_F$（部分文献亦记为 $D_F$）。

**猜想（Arthur 全局 Langlands 群的存在性）**：存在一个局部紧拓扑群 $L_F$，满足以下核心结构公理：

**1. 拓扑分解与商群链**：存在连续满同态链

$$L_F \twoheadrightarrow W_F \twoheadrightarrow G_F,$$

其核 $K_F = \ker(L_F \to W_F)$ 是由一系列紧连通单李群的扩张构成的紧群；特别地，抽取阿基米德范数映射 $\lVert\cdot\rVert\colon L_F \to W_F \xrightarrow{\lVert\cdot\rVert} \mathbb{R}_{\gt 0} \cong \mathbb{R}$ 后，在结构上具有直积（或半直积）分解

$$L_F \simeq \mathbb{R} \times L_F^1 \qquad \bigl(\text{在幺正/缓增语境下亦可抽象化为 } D_F \simeq \mathbb{R} \times C,\; C \text{ 紧致}\bigr),$$

其中 $\mathbb{R}$ 因子恰好掌管行列式范数扭转 $\nu^s = \lvert\det\rvert_{\mathbb{A}_F}^s$，而紧致部分掌管全部幺正缓增参数。

**2. 局部嵌入相容性**：对数域 $F$ 的每一个素位 $v$（有限或无限），存在局部 Langlands 群 $L_{F_v}$ 到 $L_F$ 的连续同态（在共轭意义下唯一）：

$$\iota_v\colon L_{F_v} \longrightarrow L_F, \qquad \text{其中 } L_{F_v} = \begin{cases} W_{F_v}, & v \mid \infty, \\ W_{F_v} \times \mathrm{SL}_2(\mathbb{C}) \text{（或紧型 } W_{F_v} \times \mathrm{SU}(2)\text{）}, & v \nmid \infty, \end{cases}$$

与 $W_{F_v} \to W_F$ 相容，且对任一有限维连续表示 $\rho$，在几乎所有有限位 $v$ 上 $\rho \circ \iota_v$ 未分歧。

**3. 全局双射字典**：$L_F$ 的 $n$ 维连续半单复表示（在 $L_F^1$ 上像有界对应于缓增幺正谱）的同构类，与 $\mathrm{GL}_n(\mathbb{A}_F)$ 上秩 $n$ **等重和** $A = \pi_1 \boxplus \cdots \boxplus \pi_r$ 之间存在一一对应，精确维持如下运算字典：

| 全局 Langlands 群 $L_F$ 表示侧 | $\mathrm{GL}_n(\mathbb{A}_F)$ 自守等重和侧 |
| :--- | :--- |
| 不可约 $n$ 维表示 $\rho$ | 尖点自守表示 $\pi$ |
| 直和 $\rho_1 \oplus \rho_2$ | 等重和 $\pi_1 \boxplus \pi_2$ |
| 张量积 $\rho_1 \otimes \rho_2$ | Rankin–Selberg 乘积 $\pi_1 \boxtimes \pi_2$ |
| 对偶表示 $\rho^\vee$ | 反步表示 $\pi^\vee$ |
| 行列式 $\det \rho$ | 中心特征 $\omega_\pi$ |
| 限制 $\rho\rvert_{L_E}$（$L_E \subset L_F$ 有限指标） | 基变换 $\mathrm{BC}_{E/F}(\pi)$ |
| 诱导 $\operatorname{Ind}_{L_E}^{L_F}(\sigma)$ | 自守诱导 $\mathrm{AI}_{E/F}(\sigma)$ |
| 局部拉回 $\rho \circ \iota_v$ | 局部 Langlands 参数 $\operatorname{rec}(\pi_v)$ |
| 欧拉乘积 $L(s, \rho)$ | Godement–Jacquet $L$-函数 $L(s, A)$ |

不仅如此，只要 $L_F$ 存在，第 2.3 节的**一般 Langlands 函子性原理几乎成了平凡推论**：任何 $L$-同态 $u\colon {}^LG \to {}^LG'$ 只需把全局参数 $\varphi\colon L_F \to {}^LG$ 左复合为 $u \circ \varphi\colon L_F \to {}^LG'$ 即可瞬间完成！

### 3.3 Tannakian 视角：为什么函子性闭合原则上就能反推出 $L_F$？

听上去 $L_F$ 像是天马行空的乌托邦？其实在范畴论的显微镜下，它与代数几何中**动机伽罗瓦群 $G_{\mathrm{mot}}$** 的重构逻辑如出一辙（见[代数几何第 13 章 Tannakian 范畴与动机伽罗瓦群](../../algebraic-geometry/docs/13-tannakian-categories-motivic-galois-group.md)）！

考察范畴 $\mathcal{A}_F$，其对象是所有 $n \ge 1$ 上 $\mathrm{GL}_n(\mathbb{A}_F)$ 的缓增幺正等重和 $A = \boxplus_i \pi_i$。我们目前已经**无条件**拥有了 $\mathcal{A}_F$ 的大半壁江山：
- 每个对象都有唯一的不可约（尖点）直和分解（强重数一定理！）；
- 存在反步对偶 $A \mapsto A^\vee$ 与单位对象 $\mathbf{1}_{\mathrm{GL}_1}$；
- 局部地，在每个素位 $v$ 处我们已经有局部朗兰兹对应 $\operatorname{rec}_v$，从而给出了一个自然的**纤维函子（fiber functor）**候选（例如取某固定阿基米德位 $v_0 \mid \infty$，把 $A$ 映到其局部 $W_{F_{v_0}}$-参数 $\varphi_{A_{v_0}}$ 的底层复向量空间！）。

唯一缺失的，就是范畴 $\mathcal{A}_F$ 在**张量积 $\pi_1 \boxtimes \pi_2$** 以及**子商分解**下的封闭性！一旦证明：

**1.** 对任意 $\pi_1, \pi_2 \in \mathcal{A}_F$，张量积 $\pi_1 \boxtimes \pi_2$ 落在 $\mathcal{A}_F$ 中（即 Rankin–Selberg 函子性成立）；

**2.** 相应的态射空间与结合/交换约束满足刚性对称张量范畴（或带 $*$-结构的 $C^*$-张量范畴）公理；

那么由 **Tannaka–Krein 重构定理**（或 Deligne 的中性 Tannakian 范畴定理），直接取纤维函子的张量自同构群 $\operatorname{Aut}^\otimes(\omega)$，就**自动构造出一个紧群 $C$（或投射约化复代数群 $L_F^{\mathrm{alg}}$）**，使得它的有限维表示范畴**精确等价于等重和范畴 $\mathcal{A}_F$**！

换言之：**朗兰兹函子性（特别是张量积封闭性）与全局 Langlands 群 $L_F$ 的存在性，本质上是同一枚硬币的正反两面。**

### 3.4 复互反律 vs. 算术互反律与 $\lambda = 1/4$ Maass 波形的交汇

利用 $L_F$ 的语言，我们能一针见血地区分朗兰兹纲领里的两个层次：

- **复互反律（Complex Reciprocity）**：覆盖 $L_F$ 的**全部**有限维复表示，不要求无穷远位 $\pi_\infty$ 满足任何整权或代数条件。因此，带超越拉普拉斯特征值 $\lambda = 1/4 + t^2$（$t \in \mathbb{R}\setminus\{0\}$）的一般 Maass 尖点波形（[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)）天然属于复互反律的版图，但不对应任何动机或 $\ell$-进伽罗瓦表示。
- **算术互反律（Arithmetic Reciprocity）**：只筛选那些在无穷远位满足 **$L$-代数性（$L$-algebraicity，Buzzard–Gee / Clozel）** 的自守表示——即在每个阿基米德位 $v \mid \infty$，局部参数 $\varphi_{\pi_v}$ 限制到 $\mathbb{C}^\times \subset W_{F_v}$ 上分解为代数特征的直和

$$\varphi_{\pi_v}\big\rvert_{\mathbb{C}^\times}(z) \;\cong\; \bigoplus_{j=1}^n z^{-p_j}\bar{z}^{-q_j}, \qquad \text{要求全部 } p_j,\, q_j \in \mathbb{Z}!$$

算术互反律猜想（详见[第 9 章](./09-langlands-reciprocity-and-grh.md)与[第 26 章](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)）：这些 $L$-代数表示恰恰是 $L_F$ 的表示中**通过动机伽罗瓦群 $G_{\mathrm{mot}}$ 分解**（从而带相容 $\ell$-进伽罗瓦表示族）的那一子范畴！

最耐人寻味的交汇点恰好出现在 **$p_j = q_j = 0$**：对 $\mathrm{GL}_2/\mathbb{Q}$，这就是权 $1$ 全纯尖点形式（奇二维 Artin 表示）与**权 $0$、特征值 $\lambda = 1/4$（$t = 0$）的 Maass 尖点波形**（偶二维 Artin 表示，见[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)第 6 节）！它们既是 $L$-代数的（对应有限像 $G_{\mathbb{Q}}$ 表示，与**强 Artin 猜想**直接交汇），又脱离了常规 Shimura 簇的平展上同调，成为检验复互反律与算术互反律边界的试金石。

---

## 4. Rankin–Selberg $L$-函数 $L(s, \pi \times \pi')$、Whittaker 模型与极点准则

如何把两张看似抽象的自守表示 $\pi$（在 $\mathrm{GL}_n$ 上）与 $\pi'$（在 $\mathrm{GL}_m$ 上）的张量积 $L$-函数 $L(s, \pi \times \pi')$ **无条件**地构造出来，并且证明它的解析延拓、函数方程与极点位置——甚至在我们还不知道 $\pi \boxtimes \pi'$ 是否自守之前？答案就是 **Whittaker 模型**与 **Rankin–Selberg 积分法**。

### 4.1 非退化加性特征、Whittaker 模型与高维傅里叶展开

经典 $\mathrm{GL}_2$ 模形式之所以威力无穷，是因为它有傅里叶展开 $f(\tau) = \sum_{n=1}^\infty a_n e^{2\pi i n \tau}$。到了 $\mathrm{GL}_n$（$n \ge 3$），极大幂幺子群 $N_n$（对角线为 $1$ 的上三角矩阵群）**不再交换**，简单的标量傅里叶系数失效了！

正确的推广是只保留 $N_n$ 的**阿贝尔化** $N_n / [N_n, N_n] \cong \mathbb{G}_a^{n-1}$（即超对角线上的 $n-1$ 个矩阵元 $n_{1,2}, n_{2,3}, \dots, n_{n-1, n}$）。固定非平凡全局加性特征 $\psi = \prod_v \psi_v\colon F \backslash \mathbb{A}_F \to \mathbb{C}^\times$，定义 $N_n(\mathbb{A}_F)$ 上的**非退化（generic）特征**：

$$\psi_N(n) := \psi\bigl(n_{1,2} + n_{2,3} + \cdots + n_{n-1, n}\bigr), \qquad n = (n_{ij}) \in N_n(\mathbb{A}_F).$$

对尖点表示 $\pi$ 中的任意尖点形式 $\varphi \in \pi$，定义其全局 **Whittaker 函数**：

$$\boxed{\;W_\varphi(g) := \int_{N_n(F)\backslash N_n(\mathbb{A}_F)} \varphi(ng)\, \psi_N(n)^{-1}\, \mathrm{d}n.\;}$$

显然它满足左等变律 $W_\varphi(ng) = \psi_N(n) W_\varphi(g)$（$\forall\, n \in N_n(\mathbb{A}_F)$）。在阿基米德位 $\mathrm{GL}_2(\mathbb{R})$ 上，对 Maass 波形解微分方程得到的正是[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)中的修正 Bessel 函数 $K_{ir}(2\pi y)$！

下面的奠基定理说明，对 $\mathrm{GL}_n$ 而言，Whittaker 函数完整保留了尖点形式的全部信息：

**定理（Shalika 1974 / Piatetski-Shapiro 1975 唯一定理与展开定理）**：

**1. 局部重数一**：对任意局部域 $F_v$ 及 $\mathrm{GL}_n(F_v)$ 的任意不可约容许表示 $\pi_v$，有

$$\dim_{\mathbb{C}} \operatorname{Hom}_{N_n(F_v)}(\pi_v,\, \psi_{N, v}) \le 1.$$

当维数为 $1$ 时称 $\pi_v$ 为**一般的（generic）**，对应的函数空间 $\mathcal{W}(\pi_v, \psi_{N, v})$ 称为其唯一的**局部 Whittaker 模型**。

**2. 尖点必为一般与欧拉因子分解**：$\mathrm{GL}_n(\mathbb{A}_F)$ 的每一个尖点自守表示 $\pi = \bigotimes'_v \pi_v$ 皆为全局一般的（存在 $\varphi$ 使 $W_\varphi \not\equiv 0$），从而每一个局部成分 $\pi_v$ 皆为一般的！并且由局部重数一，对纯张量 $\varphi = \bigotimes_v \varphi_v$，全局 Whittaker 函数精准分解为局部乘积：

$$W_\varphi(g) = \prod_v W_v(g_v).$$

（在未分歧有限素位 $v$，球面 Whittaker 函数 $W_v^0$ 的值由 **Casselman–Shalika 公式**给出：在 $\operatorname{diag}(\varpi_v^{k_1}, \dots, \varpi_v^{k_n})$ 处（$k_1 \ge \cdots \ge k_n$），它等于模特征 $\delta_B^{1/2}$ 乘以 Satake 参数的 Schur 多项式 $s_{(k_1,\dots,k_n)}(\alpha_{v,1}, \dots, \alpha_{v,n})$！）

**3. 高维傅里叶展开公式**：对任意尖点形式 $\varphi \in \pi$，有绝对收敛的展开

$$\boxed{\;\varphi(g) = \sum_{\gamma \in N_{n-1}(F) \backslash \mathrm{GL}_{n-1}(F)} W_\varphi\!\left(\begin{pmatrix} \gamma & 0 \\ 0 & 1 \end{pmatrix} g\right).\;}$$

当 $n = 2$ 时，$N_1(F) \backslash \mathrm{GL}_1(F) = F^\times$，上式立即退化为 $\varphi(g) = \sum_{\alpha \in F^\times} W_\varphi(\operatorname{diag}(\alpha, 1)g)$——恰好就是经典的模形式与 Maass 波形傅里叶级数！

### 4.2 Rankin–Selberg 积分构造：从经典 $\mathrm{GL}_2 \times \mathrm{GL}_2$ 到一般 $\mathrm{GL}_n \times \mathrm{GL}_m$

**切入点：经典 $\mathrm{GL}_2 \times \mathrm{GL}_2$ 的 Rankin–Selberg 展开（Rankin 1939，Selberg 1940）**

设 $f(z) = \sum_{n=1}^\infty a_n e^{2\pi i n z}$ 与 $g(z) = \sum_{n=1}^\infty b_n e^{2\pi i n z}$ 是 $\Gamma = \mathrm{SL}_2(\mathbb{Z})$ 上两个权 $k$ 归一化 Hecke 尖点特征形式，记幺正化系数 $\lambda_f(n) := a_n n^{-(k-1)/2}$，$\lambda_g(n) := b_n n^{-(k-1)/2}$。引入[第 21 章](./21-maass-forms-spectral-theory-trace-formula.md)中的非全纯 Eisenstein 级数

$$E(z, s) := \sum_{\gamma \in \Gamma_\infty \backslash \Gamma} \operatorname{Im}(\gamma z)^s \qquad (\operatorname{Re}(s) \gt 1),$$

考察 Rankin–Selberg 积分

$$I(s) := \int_{\Gamma \backslash \mathbb{H}} f(z)\,\overline{g(z)}\, y^k E(z, s)\, \frac{\mathrm{d}x\,\mathrm{d}y}{y^2}.$$

因为 $f(z)\overline{g(z)}y^k$ 在 $\Gamma$ 下不变，将 $E(z, s)$ 的级数展开与积分区域 $\Gamma\backslash\mathbb{H}$ 合并（**展开技巧 / unfolding**），积分域瞬间铺平为竖直带 $\Gamma_\infty \backslash \mathbb{H} = [0, 1] \times (0, \infty)$：

$$I(s) = \int_0^\infty \left(\int_0^1 f(x+iy)\,\overline{g(x+iy)}\,\mathrm{d}x\right) y^{k + s - 2}\,\mathrm{d}y = \sum_{n=1}^\infty a_n \overline{b_n} \int_0^\infty e^{-4\pi n y}\, y^{s + k - 2}\,\mathrm{d}y.$$

用 $\Gamma$-积分算出内层积分（换元 $u = 4\pi n y$）：

$$I(s) = \frac{\Gamma(s + k - 1)}{(4\pi)^{s + k - 1}} \sum_{n=1}^\infty \frac{a_n \overline{b_n}}{n^{s + k - 1}} = \frac{\Gamma(s + k - 1)}{(4\pi)^{s + k - 1}} \sum_{n=1}^\infty \frac{\lambda_f(n)\,\overline{\lambda_g(n)}}{n^s}.$$

利用 Cauchy 恒等式检验素数 $p$ 处的局部级数（记 $\pi_f, \pi_g$ 在 $p$ 处的 Satake 参数分别为 $\{\alpha_1, \alpha_2\}$ 与 $\{\beta_1, \beta_2\}$，满足 $\alpha_1\alpha_2 = \beta_1\beta_2 = 1$）：

$$\sum_{m=0}^\infty \lambda_f(p^m)\,\overline{\lambda_g(p^m)}\, T^m = \sum_{m=0}^\infty \frac{\alpha_1^{m+1} - \alpha_2^{m+1}}{\alpha_1 - \alpha_2} \cdot \frac{\bar\beta_1^{m+1} - \bar\beta_2^{m+1}}{\bar\beta_1 - \bar\beta_2}\, T^m = \frac{1 - T^2}{\prod_{i, j=1}^2 (1 - \alpha_i \bar\beta_j T)}!$$

于是两边同乘 $\zeta(2s) = \prod_p (1 - p^{-2s})^{-1}$ 恰好消去全部 $1 - p^{-2s}$ 分子，得到完整的 Rankin–Selberg $L$-函数积分表示：

$$\boxed{\;\frac{\Gamma(s + k - 1)}{(4\pi)^{s + k - 1}}\, L(s, \pi_f \times \pi_g^\vee) = \int_{\Gamma \backslash \mathbb{H}} f(z)\,\overline{g(z)}\, y^k\, \bigl(\zeta(2s)\, E(z, s)\bigr)\, \frac{\mathrm{d}x\,\mathrm{d}y}{y^2}!\;}$$

奇迹立刻在眼前发生！完备 Eisenstein 级数 $E^*(z, s) := \pi^{-s}\Gamma(s)\zeta(2s)E(z, s)$ 的全部解析性质（全平面亚纯延拓、$s \leftrightarrow 1 - s$ 函数方程、在 $s = 1$ 处仅有常数留数 $\operatorname{Res}_{s=1} E^*(z, s) = 1/2$ 的单极点）**一字不差地遗传给了 $\Lambda(s, \pi_f \times \pi_g^\vee)$**！特别地，在 $s = 1$ 处取留数：

$$\operatorname{Res}_{s=1}\!\Bigl(\pi^{-s}\Gamma(s)\frac{\Gamma(s+k-1)}{(4\pi)^{s+k-1}}\, L(s, \pi_f \times \pi_g^\vee)\Bigr) = \frac{1}{2} \int_{\Gamma\backslash\mathbb{H}} f(z)\,\overline{g(z)}\, y^k\, \frac{\mathrm{d}x\,\mathrm{d}y}{y^2} = \frac{1}{2}\langle f, g \rangle_{\mathrm{Pet}}!$$

由于不同的归一化 Hecke 尖点新形式在 Petersson 内积下两两正交，这就一目了然地揭示了：**$L(s, \pi_f \times \pi_g^\vee)$ 在 $s = 1$ 有极点 $\iff \langle f, g \rangle_{\mathrm{Pet}} \neq 0 \iff f = g$！**

**推广到一般 $\mathrm{GL}_n \times \mathrm{GL}_m$（Jacquet–Piatetski-Shapiro–Shalika, 1983）**

设 $\pi$ 是 $\mathrm{GL}_n(\mathbb{A}_F)$ 的尖点自守表示，$\pi'$ 是 $\mathrm{GL}_m(\mathbb{A}_F)$ 的尖点自守表示（不失一般性设 $n \ge m$）。JPSS 构造了高维阿代尔 Rankin–Selberg 积分：

**1. 相等秩情形（$n = m$）**：引入伴随 Schwartz–Bruhat 函数 $\Phi \in \mathcal{S}(\mathbb{A}_F^n)$ 的 mirabolic Eisenstein 级数 $E(g, \Phi, s)$，考察全局积分

$$I(s, \varphi, \varphi', \Phi) := \int_{Z_n(\mathbb{A}_F)\mathrm{GL}_n(F) \backslash \mathrm{GL}_n(\mathbb{A}_F)} \varphi(g)\,\varphi'(g)\, E(g, \Phi, s)\, \mathrm{d}g.$$

代入 $\varphi$ 的高维 Whittaker 展开并做 unfolding，该全局积分拆成局部 zeta 积分的欧拉乘积 $\prod_v \Psi_v(s, W_v, W'_v, \Phi_v)$，其中（$e_n = (0, \dots, 0, 1)$）：

$$\Psi_v(s, W_v, W'_v, \Phi_v) = \int_{N_n(F_v) \backslash \mathrm{GL}_n(F_v)} W_v(g)\, W'_v(g)\, \Phi_v(e_n g)\, \lvert\det g\rvert_v^s\, \mathrm{d}g.$$

**2. 不等秩情形（$n \gt m$）**：甚至无需 Eisenstein 级数！直接把 $\mathrm{GL}_m$ 嵌入 $\mathrm{GL}_n$ 左上角（并在 $n - m \ge 2$ 时沿中间幂幺块投影），积分 $\int_{\mathrm{GL}_m(F)\backslash \mathrm{GL}_m(\mathbb{A}_F)} \varphi\!\begin{pmatrix} h & 0 \\ 0 & I_{n-m} \end{pmatrix} \varphi'(h)\,\lvert\det h\rvert^{s - \frac{n-m}{2}}\,\mathrm{d}h$，同样展开为局部 zeta 积分乘积 $\prod_v \Psi_v(s, W_v, W'_v)$。

在每个未分歧有限素位 $v$，将球面 Whittaker 函数代入后，借助 Casselman–Shalika 公式与 Schur 多项式的 Cauchy 恒等式 $\sum_\lambda s_\lambda(\alpha) s_\lambda(\beta) T^{\lvert\lambda\rvert} = \prod_{i,j}(1 - \alpha_i\beta_j T)^{-1}$，局部 zeta 积分精确算出：

$$\Psi_v(s, W_v^0, {W'_v}^0, \Phi_v^0) = L_v(s, \pi_v \times \pi'_v) = \prod_{i=1}^n \prod_{j=1}^m \frac{1}{1 - \alpha_{v,i} \beta_{v,j}\, q_v^{-s}}!$$

而在所有分歧位与阿基米德位，局部 zeta 积分族 $\{\Psi_v\}$ 的最大公因子定义了精准的局部 $L$-因子 $L_v(s, \pi_v \times \pi'_v)$ 与局部根数 $\varepsilon_v(s, \pi_v \times \pi'_v, \psi_v)$（且在局部 Langlands 对应下与 Weil–Deligne 张量积的 $L$/$\varepsilon$-因子完全一致！）。

### 4.3 三大黄金分析性质、强重数一与二次型递推正性证明

将局部因子乘起得到全局完备 Rankin–Selberg $L$-函数 $\Lambda(s, \pi \times \pi') := \prod_v L_v(s, \pi_v \times \pi'_v)$。Jacquet–Piatetski-Shapiro–Shalika、Jacquet–Shalika（1981）与 Shahidi（1981）建立了它的三大黄金性质：

**(a) 解析延拓、函数方程与竖直带有界性**：$\Lambda(s, \pi \times \pi')$ 亚纯延拓到整个复平面 $\mathbb{C}$，在除去极点邻域后的任意有限宽竖直带 $\sigma_1 \le \operatorname{Re}(s) \le \sigma_2$ 上有界，并满足全局函数方程

$$\boxed{\;\Lambda(s, \pi \times \pi') = \varepsilon(s, \pi \times \pi')\, \Lambda(1 - s, \pi^\vee \times \pi'^\vee).\;}$$

**(b) 极点判据与 $\operatorname{Re}(s) = 1$ 无零点定理**：设 $\pi, \pi'$ 分别为 $\mathrm{GL}_n(\mathbb{A}_F)$ 与 $\mathrm{GL}_m(\mathbb{A}_F)$ 的**幺正尖点**自守表示：
- 若 $n \neq m$，则 $\Lambda(s, \pi \times \pi')$ 是**全平面整函数**（绝无极点！因为积分不含 Eisenstein 级数）；
- 若 $n = m$，则 $\Lambda(s, \pi \times \pi')$ 有极点**当且仅当**存在 $t \in \mathbb{R}$ 使

$$\pi' \cong \pi^\vee \otimes \lvert\det\rvert^{-it},$$

此时 $\Lambda(s, \pi \times \pi')$ 在复平面上**仅有两个单极点**，分别位于 $s = 1 + it$ 与 $s = it$（而在 $\operatorname{Re}(s) = 1$ 上唯一的极点为 $s = 1 + it$，且对任意包含全部坏位的有限素位集 $S$，部分 $L$-函数 $L^S(s, \pi \times \pi')$ 在 $s = 1 + it$ 同样有单极点！）；
- **无零点定理（Shahidi 1981）**：对任意幺正尖点表示 $\pi, \pi'$，完备与部分 Rankin–Selberg $L$-函数满足 $L^S(s, \pi \times \pi') \neq 0$（$\forall\, \operatorname{Re}(s) \ge 1$）。

**推论 1（自包含证明 Jacquet–Shalika 通用上界 $\lvert\alpha_{v,i}\rvert \lt q_v^{1/2}$）**：

设 $\pi$ 是 $\mathrm{GL}_n(\mathbb{A}_F)$ 的幺正尖点表示，$S$ 包含全部坏位，$v \notin S$ 是任意未分歧有限素位。由于对 $S$ 与 $S' = S \cup \{v\}$，$L^S(s, \pi \times \pi^\vee)$ 与 $L^{S'}(s, \pi \times \pi^\vee)$ 都在 $\operatorname{Re}(s) \gt 1$ 上全纯且在 $s = 1$ 处**各有单极点**，并且它们的 Dirichlet 系数全部非负（因为 $\log L^{S'}(\sigma, \pi\times\pi^\vee) = \sum_{w\notin S'}\sum_{m\ge 1}\frac{\lvert\operatorname{tr}(a_w^m)\rvert^2}{m q_w^{m\sigma}} \ge 0$），故 $L^{S'}(\sigma, \pi\times\pi^\vee) \ge 1$ 在 $\sigma \gt 1$ 上无零点！由此商函数

$$L_v(s, \pi_v \times \pi_v^\vee) = \frac{L^S(s, \pi \times \pi^\vee)}{L^{S \cup \{v\}}(s, \pi \times \pi^\vee)} = \prod_{i, j=1}^n \frac{1}{1 - \alpha_{v, i} \bar\alpha_{v, j}\, q_v^{-s}}$$

在实半射线 $[1, +\infty)$ 上**绝无极点**！特别地，对角正实项 $1 - \lvert\alpha_{v,i}\rvert^2 q_v^{-s}$ 在 $s \ge 1$ 上绝不能为零，从而迫使 $\lvert\alpha_{v,i}\rvert^2 \lt q_v$，即 $\lvert\alpha_{v,i}\rvert \lt q_v^{1/2}$！对 $\pi^\vee$ 用同一论证即得 $q_v^{-1/2} \lt \lvert\alpha_{v,i}\rvert \lt q_v^{1/2}$。$\square$

**(c) 强重数一定理（Strong Multiplicity One，Jacquet–Shalika 1981）**

**定理**：设 $\pi, \pi'$ 是 $\mathrm{GL}_n(\mathbb{A}_F)$ 的两个幺正尖点自守表示。如果存在有限素位集 $S$，使得对一切 $v \notin S$ 都有 $\pi_v \cong \pi'_v$（即几乎处处 Satake 参数相同），那么全局必有 **$\pi \cong \pi'$**（包括坏位 $v \in S$ 与阿基米德位也完全同构！）。

**三行证明**：在 $v \notin S$ 上 $\pi_v \cong \pi'_v$，故部分 Rankin–Selberg $L$-函数逐因子恒等：

$$L^S(s, \pi \times {\pi'}^\vee) = L^S(s, \pi \times \pi^\vee).$$

右端在 $s = 1$ 处有一个单极点，因而左端 $L^S(s, \pi \times {\pi'}^\vee)$ 在 $s = 1$ 处也必有极点！由上述极点判据（取 $t = 0$），立刻得出 ${\pi'}^\vee \cong \pi^\vee$，即 $\pi' \cong \pi$！$\square$

同一判据立即给出**等重和分解的唯一性与重数读出公式**：若 $A = \boxplus_{i=1}^r m_i \pi_i$ 是两两不同幺正尖点表示的等重和，则

$$m_i = \operatorname{ord}_{s=1} L^S(s, A \times \pi_i^\vee), \qquad \sum_{i=1}^r m_i^2 = \operatorname{ord}_{s=1} L^S(s, A \times A^\vee).$$

特别地，$\operatorname{ord}_{s=1} L^S(s, \pi \times \pi^\vee) = 1$ 意味着在虚拟或实际分解中，$\pi \boxtimes \pi^\vee$ 恰好包含**一次**平凡特征 $\mathbf{1}$。

**延伸精粹：用二次型守恒证明对称幂递推的重数非负性**

在利用 Clebsch–Gordan 递推 $\operatorname{Sym}^{j+2}\pi = \pi \boxtimes \operatorname{Sym}^{j+1}\pi - \operatorname{Sym}^j\pi$（此处设 $\pi$ 自对偶、$\omega_\pi = \mathbf{1}$）把高次对称幂写成已知尖点表示 $\{\sigma_1, \dots, \sigma_N\}$（令 $\sigma_1 = \mathbf{1}$，记秩向量 $d_i = \operatorname{rank}(\sigma_i) \gt 0$）的线性组合时，减号会带来一个微妙担忧：即使已知 $\pi \boxtimes \sigma_k = \boxplus_i A_{ik} \sigma_i$ 在该有限族内封闭（其中重数矩阵 $A_{ik} = \operatorname{ord}_{s=1} L^S(s, (\pi \boxtimes \sigma_k) \times \sigma_i^\vee) \in \mathbb{Z}_{\ge 0}$），怎么保证递推序列

$$v_0 = e_1, \qquad v_1 = A v_0, \qquad v_{j+2} = A v_{j+1} - v_j \qquad (j \ge 0)$$

永远不会在某一步减出**负重数**（从而沦为“虚拟自守表示”而非真正的有效等重和）？

这里有一个极其精妙的初等线性代数证明！由于 $\pi \cong \pi^\vee$（且 $\{\sigma_i\}$ 闭合于对偶，若在自对偶基或经重排配对下），矩阵 $A$ 是**对称非负整数矩阵**（$A_{ik} = A_{ki} \ge 0$），且比较两边的秩 $\operatorname{rank}(\pi \boxtimes \sigma_i) = 2 d_i$ 给出特征方程 **$Ad = 2d$**。在 $\mathbb{R}^N \times \mathbb{R}^N$ 上定义二次型：

$$\boxed{\;Q(u, w) := \lVert u \rVert^2 + \lVert w \rVert^2 - \langle Au, w \rangle.\;}$$

借助 $A = A^T$ 与 $\sum_k A_{ik} d_k = 2 d_i$，可以直接配方为**完全非负的平方和**：

$$Q(u, w) = \frac{1}{2} \sum_{i, k=1}^N A_{ik}\, d_i d_k \left(\frac{u_i}{d_i} - \frac{w_k}{d_k}\right)^2 \ge 0!$$

并且它在递推 $v_{j+2} = A v_{j+1} - v_j$ 下**严格守恒**：

$$Q(v_{j+1}, v_{j+2}) = \lVert v_{j+1} \rVert^2 + \lVert A v_{j+1} - v_j \rVert^2 - \langle A v_{j+1}, A v_{j+1} - v_j \rangle = \lVert v_j \rVert^2 + \lVert v_{j+1} \rVert^2 - \langle A v_j, v_{j+1} \rangle = Q(v_j, v_{j+1}).$$

由于 $Q(v_0, v_1) = \lVert v_0 \rVert^2 + \lVert A v_0 \rVert^2 - \langle A v_0, A v_0 \rangle = \lVert v_0 \rVert^2 = 1$，故对一切 $j \ge 0$ 恒有 $Q(v_j, v_{j+1}) = 1$！同时 $\langle d, v_j \rangle = j + 1 \gt 0$ 保证 $v_j \neq 0$。若归纳假设 $v_{j+1} \ge 0$ 而将 $v_{j+2}$ 拆成互不相交的正负部 $v_{j+2} = w^+ - w^-$（$w^+, w^- \in \mathbb{Z}_{\ge 0}^N$），则

$$1 = Q(v_{j+1}, w^+ - w^-) = Q(v_{j+1}, w^+) + \lVert w^- \rVert^2 + \langle A v_{j+1}, w^- \rangle.$$

若 $w^- \neq 0$，则整数向量范数满足 $\lVert w^- \rVert^2 \ge 1$，再由三项皆非负立刻迫使 $Q(v_{j+1}, w^+) = 0$ 且存在某坐标 $w^-_k = 1, w^+_k = 0$；沿着 $A$ 的连通图传播平方和为零的条件，会迫使 $v_{j+1} \equiv 0$（见自检问题 3 的完整推演），与 $\langle d, v_{j+1} \rangle = j + 2 \gt 0$ 矛盾！于是必然 $w^- = 0$，即对所有 $j \ge 0$ 皆有 **$v_j \in \mathbb{Z}_{\ge 0}^N$**——每一步对称幂都是真正的**有效非负等重和**！

---

## 5. 逆定理（Converse Theorem）：从 $L$-函数反推自守性

到目前为止，我们一直沿着“自守表示 $\Pi \implies$ 好的 $L$-函数 $L(s, \Pi)$”的方向前进。但在实际证明朗兰兹互反律与函子性时，我们手头往往**只有一个候选欧拉乘积**（例如来自伽罗瓦表示 $\rho$ 的 Artin $L$-函数，或来自某 $L$-同态推前 Satake 参数拼出的 $\Pi = \bigotimes'_v \Pi_v$），迫切需要反过来问：**仅凭 $L$-函数的解析好性质，能否证明 $\Pi$ 真的是一个自守表示？**

回答这一问题的利剑，就是**逆定理（Converse Theorem）**。

### 5.1 起点：Hecke 逆定理（$\mathrm{GL}_2$ 满级）与 Weil 逆定理（$\Gamma_0(N)$ 加扭转）

**定理（Hecke 逆定理，1936）**：设 $k \in 2\mathbb{Z}_{\gt 0}$ 为正偶数，复数列 $\{a_n\}_{n \ge 1}$ 满足多项式增长 $a_n = O(n^C)$，令 Dirichlet 级数 $L(s) := \sum_{n=1}^\infty a_n n^{-s}$ 与完备化函数 $\Lambda(s) := (2\pi)^{-s}\Gamma(s)L(s)$。假设：

**1.** $\Lambda(s)$ 解析延拓为全平面整函数，且在任意有限宽竖直带 $\sigma_1 \le \operatorname{Re}(s) \le \sigma_2$ 上有界；

**2.** $\Lambda(s)$ 满足函数方程 $\Lambda(s) = i^k \Lambda(k - s)$。

则傅里叶级数 $f(\tau) := \sum_{n=1}^\infty a_n e^{2\pi i n \tau}$（$\tau \in \mathbb{H}$）必为满模群 $\mathrm{SL}_2(\mathbb{Z})$ 上权 $k$ 的尖点模形式，即 $f \in S_k(\mathrm{SL}_2(\mathbb{Z}))$！

**完整推导（Mellin 反演翻回模变换）**：

因为 $f(\tau)$ 由 $e^{2\pi i n\tau}$ 展开，它自动在 $\mathbb{H}$ 上全纯、满足平移不变性 $f(\tau + 1) = f(\tau)$ 并在尖点 $i\infty$ 处指数衰减；又 $\mathrm{SL}_2(\mathbb{Z})$ 由 $T\colon \tau \mapsto \tau + 1$ 与 $S\colon \tau \mapsto -1/\tau$ 生成，因此只需证明 $f(-1/\tau) = \tau^k f(\tau)$！

**第一步（Mellin 变换与反演）**：对 $y \gt 0$，当 $\sigma_0 = \operatorname{Re}(s) \gt C + 1$ 时绝对收敛，逐项积分得

$$\int_0^\infty f(iy)\, y^{s-1}\,\mathrm{d}y = \sum_{n=1}^\infty a_n \int_0^\infty e^{-2\pi n y}\, y^{s-1}\,\mathrm{d}y = (2\pi)^{-s}\Gamma(s)\sum_{n=1}^\infty \frac{a_n}{n^s} = \Lambda(s).$$

由 Mellin 反演公式，对 $\sigma_0 \gt \max(C + 1, k)$ 有

$$f(iy) = \frac{1}{2\pi i} \int_{\sigma_0 - i\infty}^{\sigma_0 + i\infty} \Lambda(s)\, y^{-s}\,\mathrm{d}s.$$

**第二步（Phragmén–Lindelöf 快速衰减与围道平移）**：在右边界 $\operatorname{Re}(s) = \sigma_0$ 上，$L(s)$ 有界而 Stirling 公式给出 $\lvert\Gamma(\sigma_0 + it)\rvert \sim \sqrt{2\pi}\lvert t\rvert^{\sigma_0 - 1/2} e^{-\pi\lvert t\rvert/2}$ 指数衰减；由函数方程 $\Lambda(s) = i^k\Lambda(k - s)$，在左边界 $\operatorname{Re}(s) = k - \sigma_0$ 上 $\Lambda(s)$ 同样指数衰减。结合竖直带有界性，Phragmén–Lindelöf 原理保证 $\Lambda(\sigma + it)$ 在整个竖直带 $k - \sigma_0 \le \sigma \le \sigma_0$ 内随 $\lvert t\rvert \to \infty$ 一致快速衰减（比任意负幂 $\lvert t\rvert^{-M}$ 更快）。由于 $\Lambda(s)$ 整函数无极点，把积分竖线向左平移到 $\operatorname{Re}(s) = k - \sigma_0$ 不产生任何留数：

$$f(iy) = \frac{1}{2\pi i} \int_{k - \sigma_0 - i\infty}^{k - \sigma_0 + i\infty} \Lambda(s)\, y^{-s}\,\mathrm{d}s.$$

**第三步（代入函数方程并解析延拓）**：代入 $\Lambda(s) = i^k \Lambda(k - s)$ 并换元 $w = k - s$（积分方向反转恰好与 $\mathrm{d}s = -\mathrm{d}w$ 的负号抵消）：

$$f(iy) = \frac{i^k}{2\pi i} \int_{\sigma_0 - i\infty}^{\sigma_0 + i\infty} \Lambda(w)\, y^{-(k - w)}\,\mathrm{d}w = i^k y^{-k} \cdot \frac{1}{2\pi i} \int_{\sigma_0 - i\infty}^{\sigma_0 + i\infty} \Lambda(w)\, (y^{-1})^{-w}\,\mathrm{d}w = i^k y^{-k}\, f(i/y).$$

因为 $k$ 是偶数，$i^k = i^{-k} = (-1)^{k/2}$，改写即得 $f(i/y) = i^k y^k f(iy) = (iy)^k f(iy)$！换言之，两个在 $\mathbb{H}$ 上全纯的函数 $f(-1/\tau)$ 与 $\tau^k f(\tau)$ 在整个正虚轴 $i\mathbb{R}_{\gt 0}$ 上完全重合。由全纯函数唯一性定理，对一切 $\tau \in \mathbb{H}$ 都有 $f(-1/\tau) = \tau^k f(\tau)$，证毕！$\square$

**为什么有水平 $N$ 时必须引入 Dirichlet 特征扭转（Weil 逆定理，1967）？**

一旦把群换成同余子群 $\Gamma_0(N)$，单个函数方程（关联 $L(s, f)$ 与 $L(s, f|_{W_N})$）只能把 $f(\tau)$ 与 Fricke 对合 $W_N = \begin{pmatrix} 0 & -1 \\ N & 0 \end{pmatrix}$ 联系起来。但当 $N \ge 5$ 时，$T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ 与 $W_N$ 生成的群在 $\Gamma_0(N)$ 中的指标是**无穷大**（双曲基本域面积无穷）——单个函数方程根本管不住 $\Gamma_0(N)$ 里其他矩阵 $\begin{pmatrix} a & b \\ Nc & d \end{pmatrix}$！

André Weil 的天才突破是：**同时考察一族扭转 $L$-函数 $L(s, f \times \chi) = \sum_{n=1}^\infty a_n \chi(n) n^{-s}$**（$\chi$ 跑遍与 $N$ 互素的素数导子 $q$ 的本原 Dirichlet 特征）。每个扭转函数方程经由高斯和展开，等价于把 Fricke 对合推广到了分母带素数 $q$ 的一族矩阵关系；借助 Dirichlet 算术级数素数定理，这些关系足以把整个同余子群 $\Gamma_0(N)$ 全部生成！Weil 正是用这一定理预言了椭圆曲线的模性（谷山–志村–Weil 猜想），并且 Deligne–Langlands–Tunnell 也是靠 $\mathrm{GL}_2$ 逆定理（Jacquet–Langlands 的阿代尔版本，对一切 Hecke 特征 $\chi$ 扭转）来从二维 Artin 表示反推模形式！

### 5.2 Cogdell–Piatetski-Shapiro $\mathrm{GL}_n$ 逆定理（1994 / 1999）

迈向一般 $\mathrm{GL}_n$（$n \ge 3$）时，需要多少秩的扭转 $\tau$ 才够把全部 $\mathrm{GL}_n(F)$ 生成出来？令人惊叹的是，**并不需要一路扭转到 $n - 1$，只需到 $n - 2$ 即可！**（特别地，对 $\mathrm{GL}_3$ 只需 $\mathrm{GL}_1$ 特征扭转——这由 Jacquet–Piatetski-Shapiro–Shalika 在 1979 年率先证出。）

先定义“好性质（nice）”：对 $\mathrm{GL}_n(\mathbb{A}_F)$ 的不可约容许一般表示 $\Pi = \bigotimes'_v \Pi_v$（中心特征 $\omega_\Pi$ 在 $F^\times$ 上平凡，且 $L(s, \Pi)$ 在某右半平面收敛）及 $\mathrm{GL}_m(\mathbb{A}_F)$ 的尖点自守表示 $\tau$，称 $L(s, \Pi \times \tau)$ 是**好的（nice）**，如果：

**1. 整性**：$L(s, \Pi \times \tau)$ 与 $L(s, \Pi^\vee \times \tau^\vee)$ 解析延拓为全平面整函数；

**2. 竖直带有界性**：二者在任意有限宽竖直带上皆有界；

**3. 正确函数方程**：满足 $L(s, \Pi \times \tau) = \varepsilon(s, \Pi \times \tau)\, L(1 - s, \Pi^\vee \times \tau^\vee)$。

**定理（Cogdell–Piatetski-Shapiro $\mathrm{GL}_n$ 逆定理，1994 / 1999）**：设 $n \ge 3$，$\Pi = \bigotimes'_v \Pi_v$ 如上所述。

- **无例外位版本（1994）**：若对所有秩 **$1 \le m \le n - 2$** 的 $\mathrm{GL}_m(\mathbb{A}_F)$ 尖点自守表示 $\tau$，$L(s, \Pi \times \tau)$ 皆为好的，则 $\Pi$ 必是 $\mathrm{GL}_n(\mathbb{A}_F)$ 的一个**自守表示**（且若进一步对 $m = n - 1$ 亦整，则可精确判定其为尖点表示）。
- **带有限例外集版本（1999，实用主力！）**：固定任意非空有限素位集 $S$（甚至只需控制分歧处！），若仅对在 $S$ 上未分歧的全体 $\tau$（$1 \le m \le n - 2$，或甚至进一步固定某 Hecke 特征 $\eta$ 的扭转族），$L(s, \Pi \times \tau)$ 皆为好的，则存在 $\mathrm{GL}_n(\mathbb{A}_F)$ 的一个**自守表示 $\Pi'$**，使得在几乎所有素位 $v \notin S$ 上都有 **$\Pi'_v \cong \Pi_v$**！

（带有限例外集版本之所以在实践中威力暴增，是因为在坏位 $v \in S$ 上核对局部 $\varepsilon$-因子的精确匹配往往极其繁琐；允许跳过坏位 $S$ 后，只要扭转测试族 $\tau$ 在 $S$ 处足够简单，就能先造出几乎处处匹配的全局自守表示 $\Pi'$，再用局部-全局相容性事后收拾坏位！）

### 5.3 $\mathrm{GL}_n$ 逆定理的证明骨架：把局部 Whittaker 级数升级为 $\mathrm{GL}_n(F)$-不变函数

Cogdell–Piatetski-Shapiro 的证明把 Hecke 逆定理的 Mellin 反演思想升华到了高维阿代尔群上，其骨架异常清晰：

**第一步（构造两个候选自守函数）**：给定 $\Pi$ 的可分解全局 Whittaker 函数 $W = \prod_v W_v$，借用第 4.1 节的 Shalika–PS 展开式，直接“强行”拼出候选函数

$$U_W(g) := \sum_{\gamma \in N_{n-1}(F) \backslash \mathrm{GL}_{n-1}(F)} W\!\left(\begin{pmatrix} \gamma & 0 \\ 0 & 1 \end{pmatrix} g\right).$$

同时用反步 Whittaker 函数 $\widetilde{W}(g) := W(w_n {}^t g^{-1})$（其中 $w_n$ 是反对角全 $1$ 的最长 Weyl 元），拼出对偶候选函数

$$\widetilde{U}_W(g) := \sum_{\gamma \in N_{n-1}(F) \backslash \mathrm{GL}_{n-1}(F)} \widetilde{W}\!\left(\begin{pmatrix} \gamma & 0 \\ 0 & 1 \end{pmatrix} w_n {}^t g^{-1}\right).$$

**第二步（先天的抛物不变性与生成元约化）**：由构造，$U_W$ 自动满足在 **mirabolic 子群** $P_n(F) = \left\{\begin{pmatrix} A & b \\ 0 & 1 \end{pmatrix}\right\}$ 左平移下不变（对应 Hecke 逆定理里的 $f(\tau+1)=f(\tau)$！），而 $\widetilde{U}_W$ 自动在转置 mirabolic 子群 ${}^t P_n(F)$ 左平移下不变！关键群论事实：由 Bruhat 分解可知，

$$\mathrm{GL}_n(F) = \bigl\langle P_n(F),\; {}^t P_n(F),\; Z_n(F) \bigr\rangle \qquad \bigl(\text{等价地 } \langle P_n(F), w_n, Z_n(F) \rangle\bigr)!$$

中心 $Z_n(F)$ 的不变性已由中心特征 $\omega_\Pi$ 的自守性保证。因此，**只要证明恒等式 $U_W(g) = \widetilde{U}_W(g)$**，$U_W$ 就同时对 $P_n(F)$ 与 ${}^t P_n(F)$ 不变，从而对**整个有理群 $\mathrm{GL}_n(F)$ 不变**——它就是真真正正的 $\mathrm{GL}_n(\mathbb{A}_F)$ 自守形式！

**第三步（Mellin 反演 + 函数方程 $\implies$ 差函数在全部 $\mathrm{GL}_m$ 谱上正交为零）**：考察差函数 $V(g) := U_W(g) - \widetilde{U}_W(g)$。对任意 $1 \le m \le n - 2$ 及 $\mathrm{GL}_m(\mathbb{A}_F)$ 的尖点形式 $\varphi_\tau \in \tau$，将 $U_W$ 与 $\widetilde{U}_W$ 沿 $\mathrm{GL}_m(F)\backslash\mathrm{GL}_m(\mathbb{A}_F)$ 与 $\varphi_\tau$ 做 Rankin–Selberg 积分！
- $U_W$ 的积分给出 $L(s, \Pi \times \tau)$ 乘局部因子；
- $\widetilde{U}_W$ 的积分给出 $\varepsilon(s, \Pi \times \tau)\, L(1 - s, \Pi^\vee \times \tau^\vee)$ 乘对偶局部因子！

与 Hecke 逆定理完全一样：借助 $L(s, \Pi \times \tau)$ 的整性、竖直带有界性与全局函数方程做 Mellin 反演与围道平移，精确推出 $U_W$ 与 $\widetilde{U}_W$ 在 $\mathrm{GL}_m$ 的所有尖点表示 $\tau$ 上的投影完全相等！进而由 $V$ 在交群 $P_n(F) \cap {}^t P_n(F) \supset \mathrm{GL}_{n-2}(F)$ 下的对称性，结合 $\mathrm{GL}_{n-2}$ 上自守谱（尖点谱 + 由 $m \lt n - 2$ 归纳得到的 Eisenstein 连续谱）的完备性，迫使 $V \equiv 0$，即 $U_W = \widetilde{U}_W$，大功告成！

### 5.4 “结合律 + 逆定理”：构造朗兰兹函子提升的标准策略

逆定理本身是一台强大的“验证机”，但它需要一个外部发动机来提前提供扭转 $L$-函数的解析好性质。现代数论构造新函子提升的两大经典联动方案如下：

**方案一：Langlands–Shahidi 法 + 逆定理（Kim–Shahidi 2002，Kim 2003）**

把已知的尖点表示放在更大例外群或古典群（如 $E_6, E_7, E_8, \mathrm{Spin}_{10}$）的 Levi 子群上，通过分析 Eisenstein 级数的常数项（Langlands–Shahidi 法），可以**在尚不知道目标提升存在之前**，就无条件证明高阶对称幂或外平方扭转 $L$-函数的亚纯延拓、竖直带有界性与函数方程！再将其喂进 Cogdell–PS 逆定理，便诞生了一系列里程碑式提升：
- $\mathrm{GL}_2 \times \mathrm{GL}_2 \to \mathrm{GL}_4$（Ramakrishnan 2000）；
- $\mathrm{GL}_2 \times \mathrm{GL}_3 \to \mathrm{GL}_6$（Kim–Shahidi 2002），结合 $\pi \boxtimes \operatorname{Sym}^2\pi = \operatorname{Sym}^3\pi \boxplus (\omega_\pi \otimes \pi)$ 直接剥离出 **$\operatorname{Sym}^3 \pi$**；
- $\operatorname{Sym}^4 \pi$（Kim 2003，通过外平方 $\Lambda^2$ 与 $E_8$ 上的 Langlands–Shahidi 分析联手逆定理证出，进而把 Maass 波形的 Ramanujan 界一路推进到著名的 Kim–Sarnak 界 $\theta \le 7/64$！）。

**方案二：“结合律 + 逆定理”两步借力法（Associativity Bootstrap）**

在系统构造高秩张量积（如 Saha 等在 2026 年综述 `constantterm/gln` 架构 §2.2 中重点剖析的标准推进机制）时，常常面临如下局面：我们已经有一个高秩自守表示 $Z$ 和低秩尖点表示 $\tau$，想证明候选张量积 $[Z \boxtimes \tau]$（秩为 $N$）是自守的。

为了启动 $\mathrm{GL}_N$ 逆定理，我们需要检验 $L^S\bigl(s,\, [Z \boxtimes \tau] \times \tau'\bigr)$ 对所有测试尖点表示 $\tau'$（秩 $m \le N - 2$）皆满足整性、竖直带有界性与函数方程。此时只需在未分歧 Satake 参数层面施展**张量积的结合律**：

$$\boxed{\;L^S\bigl(s,\, [Z \boxtimes \tau] \times \tau'\bigr) \;=\; L^S\bigl(s,\, Z \times (\tau \boxtimes \tau')\bigr)!\;}$$

只要小秩张量积 $\tau \boxtimes \tau'$ **事先已经被证明**是一个自守等重和 $\boxplus_k \sigma_k$，右端就瞬间化为**已知自守表示**的标准 Rankin–Selberg $L$-函数之积 $\prod_k L^S(s, Z \times \sigma_k)$！它的解析延拓、竖直带有界性与函数方程全部已由第 4 节的 JPSS 理论无条件兜底；只需核对 $s = 1$ 无极点（由强重数一与正交性控制），即可一键触发 Cogdell–PS 逆定理，把 $[Z \boxtimes \tau]$ 正式提拔为全局自守表示！这种“先借小秩乘积结合律、再借逆定理反推大秩乘积”的脚手架策略，正是从低秩向高秩攀登朗兰兹函子性的核心范式。

---

## 6. 广义 Sato–Tate 定理与素数等分布

有了 $L$-群、全局 Langlands 群、Rankin–Selberg 无零点定理与对称幂函子性，我们终于可以站在全局高度，完整收束数论中最优雅的统计律——**广义 Sato–Tate 定理**。

### 6.1 从经典 $\mathrm{GL}_2$ 半圆律到广义 Sato–Tate 群 $H$

回忆[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)第 5.3 节对非 CM 椭圆曲线（或权 $k \ge 2$ 非 CM 新形式）的经典 Sato–Tate 律：在好约化素数 $p$ 处，归一化 Frobenius 迹写为

$$x_p := \frac{a_p}{\sqrt{p}} = 2\cos\theta_p \in [-2, 2] \qquad \left(\text{即 } \frac{a_p}{2\sqrt{p}} = \cos\theta_p,\;\; \theta_p \in [0, \pi]\right).$$

$\theta_p$ 依测度 $\frac{2}{\pi}\sin^2\theta\,\mathrm{d}\theta$ 分布；换元 $x = 2\cos\theta$（$\mathrm{d}x = -2\sin\theta\,\mathrm{d}\theta$），迹 $x_p \in [-2, 2]$ 精确服从 **Wigner 半圆律**：

$$\mathrm{d}\mu_{\mathrm{ST}}(x) = \frac{\sqrt{4 - x^2}}{2\pi}\,\mathrm{d}x \qquad (x \in [-2, 2]).$$

正如[第 8s 章](./08s-local-langlands-weil-deligne-arthur.md)所预告的，这并非巧合，而是 $\mathrm{SU}(2)$ 上归一化 Haar 测度推前到共轭类空间 $\mathrm{SU}(2)^\natural \cong [0, \pi]$ 的必然结果！

将其推广到任意一组缓增幺正尖点表示 $\pi_1, \dots, \pi_k$（分别位于 $\mathrm{GL}_{n_1}(\mathbb{A}_F), \dots, \mathrm{GL}_{n_k}(\mathbb{A}_F)$），或者任意纯动机 $M$：

**1. 自守 / Langlands 群定义**：在全局 Langlands 群图景下，元组 $(\pi_1, \dots, \pi_k)$ 对应连续幺正表示 $\rho\colon D_F \to \prod_{i=1}^k U(n_i)$。定义其**广义 Sato–Tate 群** $H$ 为像的紧致闭包：

$$\boxed{\;H := \overline{\rho(D_F)} \;\subseteq\; \prod_{i=1}^k U(n_i).\;}$$

在每个未分歧素位 $v \notin S$，联立 Satake 参数给出 $H$ 的共轭类空间 $H^\natural$ 中的一个点 $g_v := \bigl(a_v(\pi_1), \dots, a_v(\pi_k)\bigr) \in H^\natural$。

**2. 几何 / $\ell$-进表示定义（Serre）**：对数域 $F$ 上权 $w$ 纯动机的 $\ell$-进实现 $R\colon G_F \to \mathrm{GL}_n(\mathbb{Q}_\ell)$，取像的 Zariski 闭包 $G_R \subset \mathrm{GL}_{n, \overline{\mathbb{Q}}_\ell}$，再截到分圆特征权 $w$ 幂为 $1$ 的纤维 $G_R^1 := \ker(\chi_{\mathrm{cyc}}^w\colon G_R \to \mathbb{G}_m)$，借嵌入 $\overline{\mathbb{Q}}_\ell \hookrightarrow \mathbb{C}$ 任取 $G_R^1(\mathbb{C})$ 的一个**极大紧子群** $K \subset G_R^1(\mathbb{C})$——这个紧李群 $H = K$ 就是动机的 Sato–Tate 群！

常见几何例子的 Sato–Tate 群 $H$：
- 非 CM 椭圆曲线 $E/\mathbb{Q}$：$H = \mathrm{SU}(2)$；
- CM 椭圆曲线 $E/\mathbb{Q}$：$H = N_{\mathrm{SU}(2)}(U(1)) \cong O(2)$（由单位分支 $U(1)$ 与复共轭翻转支构成，导致一半素数满足 $a_p = 0$！）；
- 一般亏格 $g = 2$ 曲线（如无额外自同态的雅可比簇）：$H = \mathrm{USp}(4)$！

### 6.2 完整推导：全纯无零点 $\implies$ 广义 Sato–Tate 等分布（Serre 1968 准则）

设 $H$ 是紧致拓扑群，带归一化 Haar 测度 $\mathrm{d}h$，$\{g_v\}_{v \notin S} \subset H^\natural$ 为素位处的共轭类序列，记 $\pi_F(X) := \#\{v \notin S \colon q_v \le X\}$。

**定理（Serre 等分布准则，1968）**：假设对 $H$ 的每一个**非平凡不可约有限维复表示** $r \in \widehat{H} \setminus \{\mathbf{1}\}$，对应的部分 $L$-函数

$$L^S(s, r \circ \rho) := \prod_{v \notin S} \det\bigl(I - r(g_v)\, q_v^{-s}\bigr)^{-1}$$

均能解析延拓至闭半平面 $\operatorname{Re}(s) \ge 1$ 上**全纯且无零点**。那么序列 $\{g_v\}$ 在 $H^\natural$ 中关于推前 Haar 测度**等分布**：对任意连续类函数 $f \in C(H^\natural)$，

$$\boxed{\;\lim_{X \to \infty} \frac{1}{\pi_F(X)} \sum_{\substack{v \notin S \\ q_v \le X}} f(g_v) = \int_H f(h)\,\mathrm{d}h.\;}$$

**完整证明（三步严密推导）**：

**第一步（Peter–Weyl 特征标约化）**：由紧群表示论的 Peter–Weyl 定理（见[抽象代数第 6 章](../../abstract-algebra/docs/06-group-representations.md)），不可约特征标 $\{\chi_r = \operatorname{tr} r \colon r \in \widehat{H}\}$ 的有限线性组合在 $C(H^\natural)$ 中依一致范数稠密。由于对平凡表示 $\chi_{\mathbf{1}} \equiv 1$ 两侧皆为 $1$，而对所有非平凡不可约表示 $r \neq \mathbf{1}$ 由正交性有 $\int_H \operatorname{tr} r(h)\,\mathrm{d}h = 0$，因此等分布充要条件化简为：对每个 $r \in \widehat{H} \setminus \{\mathbf{1}\}$，

$$\lim_{X \to \infty} \frac{1}{\pi_F(X)} \sum_{\substack{v \notin S \\ q_v \le X}} \operatorname{tr} r(g_v) = 0.$$

由分部求和（Abel 变换），它又等价于 Chebyshev 加权渐近式 $\sum_{q_v \le X} \operatorname{tr} r(g_v) \log q_v = o(X)$。

**第二步（对数导数 + 非负化平移 + Wiener–Ikehara Tauberian 定理）**：取定 $r \in \widehat{H} \setminus \{\mathbf{1}\}$，记 $d := \dim r$。因 $H$ 紧致，$r$ 可取为幺正表示，故对所有 $v, m$ 有 $\lvert\operatorname{tr}(r(g_v)^m)\rvert \le d$，且对偶表示 $r^\vee \in \widehat{H} \setminus \{\mathbf{1}\}$ 满足 $\operatorname{tr} r^\vee(g_v) = \overline{\operatorname{tr} r(g_v)}$。在 $\operatorname{Re}(s) \gt 1$ 上对 $L^S(s, r \circ \rho)$ 取对数导数：

$$-\frac{(L^S)'}{L^S}(s, r \circ \rho) = \sum_{v \notin S} \sum_{m=1}^\infty \operatorname{tr}\!\bigl(r(g_v)^m\bigr)\, \frac{\log q_v}{q_v^{ms}} = \sum_{v \notin S} \frac{\operatorname{tr} r(g_v)\log q_v}{q_v^s} + G_r(s),$$

其中高次幂尾项 $G_r(s) = \sum_{v \notin S}\sum_{m \ge 2}\operatorname{tr}(r(g_v)^m)\frac{\log q_v}{q_v^{ms}}$ 在 $\operatorname{Re}(s) \gt 1/2$ 上绝对一致收敛，从而在 $\operatorname{Re}(s) \ge 1$ 上全纯！

为满足 Wiener–Ikehara 定理所要求的**非负系数**条件，令 $b_v^{(+)} := d + \operatorname{Re}\bigl(\operatorname{tr} r(g_v)\bigr) \ge 0$。构造 Dirichlet 级数：

$$F_+(s) := \sum_{v \notin S} \frac{b_v^{(+)} \log q_v}{q_v^s} = d\left(-\frac{(\zeta_F^S)'}{\zeta_F^S}(s)\right) + \frac{1}{2}\left(-\frac{(L^S)'}{L^S}(s, r\circ\rho) - \frac{(L^S)'}{L^S}(s, r^\vee\circ\rho)\right) + H_+(s),$$

其中 $H_+(s)$ 在 $\operatorname{Re}(s) \gt 1/2$ 上全纯。关键时刻到了：按假设，$L^S(s, r\circ\rho)$ 与 $L^S(s, r^\vee\circ\rho)$ 都在 $\operatorname{Re}(s) \ge 1$ 上**全纯且无零点**，故它们的对数导数在 $\operatorname{Re}(s) \ge 1$ 上**处处全纯**！因此 $F_+(s)$ 在 $\operatorname{Re}(s) \ge 1$ 上**仅有一个极点**：来自 $d\cdot(-(\zeta_F^S)'/\zeta_F^S)(s)$ 在 $s = 1$ 处的单极点，留数为 $d$！

套用 **Wiener–Ikehara Tauberian 定理**，立刻得到

$$\sum_{\substack{v \notin S \\ q_v \le X}} \bigl(d + \operatorname{Re}\operatorname{tr} r(g_v)\bigr)\log q_v = d X + o(X).$$

减去素理想定理 $d \sum_{q_v \le X} \log q_v = d X + o(X)$，立得 $\sum_{q_v \le X} \operatorname{Re}\operatorname{tr} r(g_v)\log q_v = o(X)$！完全同理，对非负系数 $b_v^{(-)} := d + \operatorname{Im}\bigl(\operatorname{tr} r(g_v)\bigr) \ge 0$ 用 $\frac{1}{2i}\bigl(-(L^S)'/L^S(r) + (L^S)'/L^S(r^\vee)\bigr)$ 重复一遍，得 $\sum_{q_v \le X} \operatorname{Im}\operatorname{tr} r(g_v)\log q_v = o(X)$。合并实部与虚部，即证

$$\sum_{\substack{v \notin S \\ q_v \le X}} \operatorname{tr} r(g_v)\log q_v = o(X) \quad \Longrightarrow \quad \frac{1}{\pi_F(X)} \sum_{\substack{v \notin S \\ q_v \le X}} \operatorname{tr} r(g_v) \longrightarrow 0! \quad \square$$

**第三步（若进一步成立 GRH：定量误差项）**：如果对每个 $r \in \widehat{H}\setminus\{\mathbf{1}\}$，$L(s, r\circ\rho)$ 是自守 $L$-函数且满足**大黎曼猜想（GRH）**（全部非平凡零点落在 $\operatorname{Re}(s) = 1/2$ 上），则用 Perron 显式公式把围道左移收集零点之和 $-\sum_{\lvert\gamma\rvert \le T} \frac{X^{1/2 + i\gamma}}{1/2 + i\gamma}$（取 $T = X$ 并用零点计数 $N(t) = O(t\log t)$ 估计 $\sum_{\lvert\gamma\rvert \le X} \lvert\gamma\rvert^{-1} = O((\log X)^2)$），立刻把 $o(X)$ 锐化为平方根对消的精确误差项：

$$\boxed{\;\sum_{\substack{v \notin S \\ q_v \le X}} \operatorname{tr} r(g_v)\log q_v = O_r\!\left(\sqrt{X}\,(\log X)^2\right).\;}$$

（在经典 $\mathrm{GL}_2$ 情形 $H = \mathrm{SU}(2)$，其非平凡不可约表示恰是全部对称幂 $r = \operatorname{Sym}^m$（$m \ge 1$）；Newton–Thorne 2021 证明了有理数域上全纯新形式的全部 $\operatorname{Sym}^m\pi$ 皆为尖点自守表示，再由 Shahidi 无零点定理确保 $L(s, \operatorname{Sym}^m\pi)$ 在 $\operatorname{Re}(s) \ge 1$ 全纯无零点，这就一步到位地完结了所有权 $k \ge 2$ 非 CM 全纯模形式的 Sato–Tate 定理！）

### 6.3 精微之处：范数扭转 $\nu^{-it}$ 障碍、对数加权平均与联合独立半圆律

在将 Serre 准则用于一般自守表示（而非纯代数几何动机）时，会出现一个经典教材常忽略、却在 $D_F \simeq \mathbb{R} \times C$ 框架下至关重要的精微陷阱：

**障碍：当 $r \circ \rho = \nu^{-it}$（$t \in \mathbb{R}\setminus\{0\}$）时，自然平均发散振荡！**

假设存在某个一维连续同态 $r\colon H \to U(1)$，使得拉回到 $D_F$ 上的特征恰好是非平凡的阿基米德范数扭转 $\nu^{-it} = \lvert\cdot\rvert_{\mathbb{A}_F}^{-it}$（$t \neq 0$，例如给一个 $\mathrm{GL}_2$ Maass 波形整体扭上 $\lvert\det\rvert^{-it/2}$ 后，行列式特征恰为 $\nu^{-it}$！）。在未分歧有限素位 $v$，几何 Frobenius 的范数为 $\lVert\mathrm{Frob}_v\rVert = q_v^{-1}$，故

$$r(g_v) = (q_v^{-1})^{-it} = q_v^{it}!$$

此时它的 $L$-函数是移位的 Dedekind $\zeta$-函数：

$$L^S(s, r\circ\rho) = \prod_{v \notin S} \frac{1}{1 - q_v^{it}\, q_v^{-s}} = \zeta_F^S(s - it).$$

它在临界线边界 $\operatorname{Re}(s) = 1$ 上**并非全纯**——它在 **$s = 1 + it$ 处有一个单极点**！因此 Serre 准则失效了！后果直接反映在素数和上（由素理想定理 $\psi_F(u) = \sum_{q_v \le u}\log q_v = u + o(u)$ 分部积分）：

$$\sum_{q_v \le X} q_v^{it}\log q_v = \int_1^X u^{it}\,\mathrm{d}\psi_F(u) = \frac{X^{1+it}}{1 + it} + o(X)!$$

除以 $X$ 后得到 $\frac{X^{it}}{1+it} + o(1)$——随着 $X \to \infty$，它沿着半径为 $(1 + t^2)^{-1/2}$ 的圆周**永不停歇地振荡，自然平均根本不收敛**！

**解药：对数加权平均（Logarithmic Averaging）依然绝对收敛！**

神奇的是，只要把自然平均换成**对数加权平均（Dirichlet 密度型平均）**，这一障碍瞬间被抹平！对同一个 $q_v^{it}$ 计算对数加权和（令 $E(u) := \psi_F(u) - u = o(u)$）：

$$\sum_{q_v \le X} \frac{q_v^{it}\log q_v}{q_v} = \int_1^X u^{it - 1}\,\mathrm{d}u + \int_1^X u^{it - 1}\,\mathrm{d}E(u) = \frac{X^{it} - 1}{it} + o(\log X).$$

两边同除以 $\log X$，主项 $\frac{X^{it}-1}{it \log X} = O\bigl((\lvert t\rvert \log X)^{-1}\bigr)$ 被分母 $\log X$ 彻底压死！因此：

$$\boxed{\;\lim_{X \to \infty} \frac{1}{\log X} \sum_{\substack{v \notin S \\ q_v \le X}} \frac{f(g_v)\log q_v}{q_v} = \int_H f(h)\,\mathrm{d}h\;}$$

**即使存在 $\nu^{-it}$ 扭转也依然成立**！反之，**自然平均收敛当且仅当没有任何非平凡连续同态 $r\colon H \to U(1)$ 拉回为 $\nu^{-it}$（$t \neq 0$）**（特别地，对一切代数/动机来源的表示，因中心特征在 $\infty$ 处具有整数权而无超越 $it$ 扭转，自然平均恒收敛！）。

**高潮：联合独立半圆律与 Goursat 引理**

最后考虑 $k$ 个 $\mathrm{GL}_2(\mathbb{A}_F)$ 上带平凡中心特征的幺正尖点自守表示 $\pi_1, \dots, \pi_k$（不仅可以是全纯新形式，在假定朗兰兹函子性/全局群 $D_F$ 下也可以是**非二面体 Maass 尖点波形**！），假设它们满足三条自然条件：

**1. 各自无自扭转**：对每个 $i$ 及任意非平凡二次特征 $\chi$，$\pi_i \not\cong \pi_i \otimes \chi$（排除了 CM / 二面体型，后者的 Sato–Tate 群为 $O(2)$）；

**2. 各自非标量无穷小特征 / 无限像**：每个 $\pi_i$ 的局部像无限（例如全纯权 $k \ge 2$，或非有限像的 Maass 波形；排除了 $A_4, S_4, A_5$ 等有限子群）；

**3. 两两互不扭转等价**：对任意 $i \neq j$ 及任意 Hecke 特征 $\chi$，都有 $\pi_i \not\cong \pi_j \otimes \chi$。

由 $\mathrm{SU}(2)$ 闭子群的分类定理（仅有的闭子群为有限群、$U(1)$、$N_{\mathrm{SU}(2)}(U(1))$ 与 $\mathrm{SU}(2)$ 本身），条件 1 与 2 立刻锁死每个单因子的 Sato–Tate 群为 $H_i = \mathrm{SU}(2)$！现在考察它们的联合 Sato–Tate 群 $H \subseteq \mathrm{SU}(2)^k$，其到每个坐标因子的投射 $p_i\colon H \twoheadrightarrow \mathrm{SU}(2)$ 皆为满射。

**定理（Goursat 引理锁死联合群为 $\mathrm{SU}(2)^k$）**：在上述条件下，联合 Sato–Tate 群必为全直积

$$\boxed{\;H = \mathrm{SU}(2)^k,\;}$$

因而在相应函子性成立的前提下，$k$ 个归一化 Frobenius 迹 $\bigl(x_{1, v}, \dots, x_{k, v}\bigr)$ 在 $[-2, 2]^k$ 上服从 **$k$ 个相互独立的 Wigner 半圆律**（测度 $\prod_{i=1}^k \frac{\sqrt{4 - x_i^2}}{2\pi}\,\mathrm{d}x_i$）！

**证明（Goursat 引理 + $\mathrm{SO}(3)$ 单性）**：

- **先证两两投射满射（$k = 2$）**：设 $H_{12} = (p_1 \times p_2)(H) \subseteq \mathrm{SU}(2) \times \mathrm{SU}(2)$，记正规核 $N_1 = \ker(p_2|_{H_{12}}) \trianglelefteq \mathrm{SU}(2)$ 与 $N_2 = \ker(p_1|_{H_{12}}) \trianglelefteq \mathrm{SU}(2)$。由经典 **Goursat 引理**，存在拓扑群同构 $\phi\colon \mathrm{SU}(2)/N_1 \xrightarrow{\sim} \mathrm{SU}(2)/N_2$，使 $H_{12}$ 是 $\phi$ 图像的原像。由于 $\mathrm{SU}(2)$ 的真闭正规子群**仅有 $\{I\}$ 与中心 $\{\pm I\}$**：
  - 若 $N_1 = \mathrm{SU}(2)$，则 $N_2 = \mathrm{SU}(2)$，立即得 $H_{12} = \mathrm{SU}(2) \times \mathrm{SU}(2)$；
  - 若 $N_1, N_2 \subseteq \{\pm I\}$，则 $\phi$ 诱导出伴随商群 $\mathrm{SO}(3) = \mathrm{SU}(2)/\{\pm I\}$ 的一个连续自同构！而 $\mathrm{SO}(3)$ 的一切连续自同构皆为**内自同构**（由某矩阵 $g \in \mathrm{SU}(2)$ 共轭实现），这意味着在 $\mathrm{SU}(2)$ 层面上对一切 $x \in D_F$ 有 $\rho_2(x) = \chi(x)\cdot g \rho_1(x) g^{-1}$（其中 $\chi(x) \in \{\pm 1\}$ 是二次特征），即 $\pi_2 \cong \pi_1 \otimes \chi$——与条件 3（两两互不扭转等价）矛盾！
- **归纳推广到任意 $k$**：把 $H$ 投射到商群 $\bar{H} \subseteq \mathrm{SO}(3)^k$。由于 $\mathrm{SO}(3)$ 是非交换单李群，任何到每个两两因子 $\mathrm{SO}(3) \times \mathrm{SO}(3)$ 都满射的闭子群 $\bar{H} \subseteq \mathrm{SO}(3)^k$ 必等于全部 $\mathrm{SO}(3)^k$（对 $k$ 归纳：核 $\ker(\bar{H} \to \mathrm{SO}(3)^{k-1}) \trianglelefteq \mathrm{SO}(3)$ 要么是 $\mathrm{SO}(3)$ 立即得证，要么是 $\{1\}$，此时 $\bar{H}$ 是满同态 $\mathrm{SO}(3)^{k-1} \to \mathrm{SO}(3)$ 的图像，而由单群的 Goursat 结构，该满同态必经过某单一因子分解，从而与两两满射矛盾！）。最后，既然 $H \twoheadrightarrow \mathrm{SO}(3)^k$，比较李代数即得 $\operatorname{Lie}(H) = \mathfrak{so}(3)^k = \mathfrak{su}(2)^k$，从而连通分支 $H^\circ = \mathrm{SU}(2)^k$，故必有 $H = \mathrm{SU}(2)^k$！$\square$

---

## 小结

本章完整搭建了从局部/未分歧自守表示走向全局朗兰兹互反律、函子性构造与现代素数等分布理论的五大支柱：

1. **$L$-群与朗兰兹函子性**：复对偶群 $\widehat{G}$ 颠倒根与余根，$L$-群 ${}^LG = \widehat{G} \rtimes G_F$ 通过标量限制的槽位置换把基变换（$a_v \mapsto a_v^{f_w}$）、自守诱导（$1 - \alpha T \mapsto 1 - \alpha T^{f_w}$）、张量积（$\{\alpha_i\beta_j\}$）与对称幂（$\{\alpha^j, \dots, \beta^j\}$）统一于 $L$-同态 $u\colon {}^LG \to {}^LG'$ 之下；全对称幂自守性借由 Jacquet–Shalika 通用界 $\lvert\alpha_v\rvert \lt q_v^{1/2}$ 一步推出广义 Ramanujan 猜想 $\lvert\alpha_v\rvert = 1$。
2. **全局 Langlands 群 $L_F$ 与 Tannakian 图景**：$G_F$ 只能装有限像表示，$W_F$ 的连续复表示只能生成近交换像，唯有 Arthur 猜想的局部紧群 $L_F$（$D_F \simeq \mathbb{R} \times C$）才能与全体 $\mathrm{GL}_n$ 等重和范畴 $\mathcal{A}_F$ 一一对应；在 Tannakian 视角下，只要证明 $\boxtimes$ 与子商封闭，Tannaka–Krein 对偶原则上就能反推出 $L_F$，而 $L$-代数性则精准切分出算术互反律的边界。
3. **Whittaker 模型与 Rankin–Selberg 理论**：尖点表示必为一般且拥有唯一局部 Whittaker 模型，高维傅里叶展开与 Rankin–Selberg 积分无条件赋予 $L(s, \pi \times \pi')$ 解析延拓、函数方程、$\operatorname{Re}(s) \ge 1$ 无零点与精确极点判据（$\pi' \cong \pi^\vee \otimes \lvert\det\rvert^{-it}$），由此三行证出强重数一定理，并用守恒二次型 $Q(u,w)$ 保证了对称幂递推的重数非负性。
4. **逆定理与结合律借力**：从 Hecke（Mellin 反演翻回 $S$-变换）、Weil（Dirichlet 扭转生成 $\Gamma_0(N)$）到 Cogdell–Piatetski-Shapiro（秩 $1 \le m \le n - 2$ 扭转把 mirabolic 级数升级为 $\mathrm{GL}_n(F)$-不变自守形式），逆定理与 Langlands–Shahidi 法或张量积结合律 $L^S(s, [Z\boxtimes\tau]\times\tau') = L^S(s, Z\times(\tau\boxtimes\tau'))$ 联手，构成构造新函子提升的核心引擎。
5. **广义 Sato–Tate 定理**：Peter–Weyl 约化配合对数导数与 Wiener–Ikehara Tauberian 定理，将 $L^S(s, r\circ\rho)$ 在 $\operatorname{Re}(s) \ge 1$ 的全纯无零点转化为紧群 $H^\natural$ 上的等分布（GRH 下误差压到 $O(\sqrt{X}(\log X)^2)$）；面对 $\nu^{-it}$ 极点引发的自然平均振荡，对数加权平均仍保收敛；而对互不扭转等价、无自扭转的 $k$ 个 $\mathrm{GL}_2$ 尖点表示，Goursat 引理把联合群锁死为 $\mathrm{SU}(2)^k$，导出 $k$ 个独立半圆律。

（下游衔接：本章的函子性、等重和与 $L$-函数解析机器，直接支撑[第 9 章 朗兰兹互反律、大黎曼猜想与函子性](./09-langlands-reciprocity-and-grh.md)中的全局大一统框架；$p$-进局部相容性与算术互反律的精细结构见[第 26 章 $p$-进 Hodge 理论、Fontaine–Mazur 与权重-单值性](./26-p-adic-hodge-fontaine-mazur-weight-monodromy.md)；函数域情形上无条件完成的全局朗兰兹对应见[第 27 章 函数域朗兰兹对应与 Drinfeld Shtukas](./27-function-field-langlands-drinfeld-shtukas.md)。）

---

## 自检问题

### 问题 1（Hecke 逆定理的 Mellin 反演完整推导）

设 $k$ 为正偶数，数列 $\{a_n\}_{n \ge 1}$ 满足多项式增长 $a_n = O(n^C)$，令 $L(s) = \sum_{n=1}^\infty a_n n^{-s}$ 与 $\Lambda(s) = (2\pi)^{-s}\Gamma(s)L(s)$。假设 $\Lambda(s)$ 解析延拓为全平面整函数，在任意有限宽竖直带上一致衰减（或有界），并满足函数方程 $\Lambda(s) = i^k \Lambda(k - s)$。请从 Mellin 变换与 Mellin 反演公式出发，完整证明全纯函数 $f(\tau) := \sum_{n=1}^\infty a_n e^{2\pi i n\tau}$（$\tau \in \mathbb{H}$）满足模变换恒等式 $f(-1/\tau) = \tau^k f(\tau)$，并指出为什么这里必须要求 $k$ 为偶数（若 $k$ 为奇数会发生什么？）。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：验证正虚轴上的 Mellin 变换与反演**

令 $\tau = iy$（$y \gt 0$），则 $f(iy) = \sum_{n=1}^\infty a_n e^{-2\pi n y}$。由于 $a_n = O(n^C)$，当 $y \to \infty$ 时 $f(iy) = O(e^{-2\pi y})$ 指数衰减，当 $y \to 0^+$ 时 $\lvert f(iy)\rvert \ll \sum_{n=1}^\infty n^C e^{-2\pi n y} \ll y^{-C-1}$。因此对任何实部 $\sigma_0 \gt \max(C + 1, k)$，积分与级数可以绝对收敛地交换次序：

$$\int_0^\infty f(iy)\, y^{s-1}\,\mathrm{d}y = \sum_{n=1}^\infty a_n \int_0^\infty e^{-2\pi n y}\, y^{s-1}\,\mathrm{d}y.$$

在每一项作换元 $u = 2\pi n y$（$\mathrm{d}y/y = \mathrm{d}u/u$），得 $\int_0^\infty e^{-2\pi n y} y^{s-1}\,\mathrm{d}y = (2\pi n)^{-s}\Gamma(s)$，于是

$$\int_0^\infty f(iy)\, y^{s-1}\,\mathrm{d}y = (2\pi)^{-s}\Gamma(s)\sum_{n=1}^\infty \frac{a_n}{n^s} = \Lambda(s) \qquad (\operatorname{Re}(s) = \sigma_0).$$

由 Mellin 反演公式（因 $f(iy)$ 光滑且 $\Lambda(\sigma_0 + it)$ 由 Stirling 公式随 $\lvert t\rvert \to \infty$ 指数衰减从而绝对可积）：

$$f(iy) = \frac{1}{2\pi i} \int_{\sigma_0 - i\infty}^{\sigma_0 + i\infty} \Lambda(s)\, y^{-s}\,\mathrm{d}s \qquad (\forall\, y \gt 0).$$

**第二步：围道平移与函数方程代入**

考虑矩形围道，左右竖边为 $\operatorname{Re}(s) = k - \sigma_0$ 与 $\operatorname{Re}(s) = \sigma_0$，上下横边为 $\operatorname{Im}(s) = \pm T$。在右竖边 $\operatorname{Re}(s) = \sigma_0$ 上 $\Lambda(s)$ 指数衰减，由函数方程 $\Lambda(s) = i^k \Lambda(k - s)$，在左竖边 $\operatorname{Re}(s) = k - \sigma_0$ 上同样指数衰减；结合竖直带有界性，Phragmén–Lindelöf 原理推出 $\Lambda(\sigma + it)$ 在带状区域 $k - \sigma_0 \le \sigma \le \sigma_0$ 内随 $\lvert t\rvert \to \infty$ 一致快速衰减，从而上下横边积分当 $T \to \infty$ 时趋于 $0$。

又因 $\Lambda(s)$ 在全平面上**全纯无极点**，由 Cauchy 积分定理直接左移围道：

$$f(iy) = \frac{1}{2\pi i} \int_{k - \sigma_0 - i\infty}^{k - \sigma_0 + i\infty} \Lambda(s)\, y^{-s}\,\mathrm{d}s.$$

在被积函数中代入 $\Lambda(s) = i^k \Lambda(k - s)$，并做变量替换 $w = k - s$（当 $s$ 从 $k - \sigma_0 - i\infty$ 走到 $k - \sigma_0 + i\infty$ 时，$w$ 从 $\sigma_0 + i\infty$ 走到 $\sigma_0 - i\infty$；同时 $\mathrm{d}s = -\mathrm{d}w$，负号恰好把积分方向翻回从 $\sigma_0 - i\infty$ 到 $\sigma_0 + i\infty$！）：

$$f(iy) = \frac{i^k}{2\pi i} \int_{\sigma_0 - i\infty}^{\sigma_0 + i\infty} \Lambda(w)\, y^{-(k - w)}\,\mathrm{d}w = i^k y^{-k} \left(\frac{1}{2\pi i} \int_{\sigma_0 - i\infty}^{\sigma_0 + i\infty} \Lambda(w)\, (y^{-1})^{-w}\,\mathrm{d}w\right) = i^k y^{-k}\, f(i/y).$$

**第三步：整理符号并延拓至整个上半平面**

将上式改写为

$$f(i/y) = i^{-k} y^k\, f(iy).$$

因为 $k$ 是**偶数**，有 $i^{-k} = (-1)^{-k/2} = (-1)^{k/2} = i^k$，从而 $i^{-k} y^k = (iy)^k$！于是对一切 $y \gt 0$：

$$f\!\left(-\frac{1}{iy}\right) = f(i/y) = (iy)^k\, f(iy).$$

由于 $g_1(\tau) := f(-1/\tau)$ 与 $g_2(\tau) := \tau^k f(\tau)$ 都是连通开集 $\mathbb{H}$ 上的全纯函数，且它们在含聚点的集合 $i\mathbb{R}_{\gt 0} \subset \mathbb{H}$ 上恒等，由复分析唯一性定理即得对一切 $\tau \in \mathbb{H}$ 都有 $f(-1/\tau) = \tau^k f(\tau)$！

**为什么必须要求 $k$ 为偶数？**

若 $k$ 为奇数，一方面 $i^{-k} = -i^k$，上面的推导实际上给出 $f(-1/\tau) = -\tau^k f(\tau)$；另一方面，将函数方程 $\Lambda(s) = i^k \Lambda(k - s)$ 迭代两次立刻得到 $\Lambda(s) = i^{2k} \Lambda(s) = (-1)^k \Lambda(s) = -\Lambda(s)$，从而被迫 $\Lambda(s) \equiv 0$、$f \equiv 0$！（几何上这是因为矩阵 $S = \begin{pmatrix}0 & -1 \\ 1 & 0\end{pmatrix}$ 满足 $S^2 = -I$，而 $-I \in \mathrm{SL}_2(\mathbb{Z})$ 在权 $k$ 模形式上作用为 $(-1)^k$，所以满模群无平凡 nebentypus 时不存在非零奇权模形式！）

</details>

### 问题 2（由全对称幂自守性推导 $\mathrm{GL}_2$ Ramanujan 猜想）

设 $\pi$ 是 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示，在未分歧素数 $p$ 处的 Satake 参数为 $\{\alpha_p, \beta_p\}$。假设对任意正整数 $j \ge 1$，对称幂提升 $\operatorname{Sym}^j\pi$ 皆存在且为 $\mathrm{GL}_{j+1}(\mathbb{A}_{\mathbb{Q}})$ 上幺正尖点自守表示的等重和。结合对任意秩 $m$ 幺正尖点表示的通用 Satake 参数上界 $\lvert\gamma_p\rvert \lt p^{1/2}$，完整证明 $\pi$ 在 $p$ 处满足 Ramanujan 猜想 $\lvert\alpha_p\rvert = \lvert\beta_p\rvert = 1$；并简述这一通用界 $\lvert\gamma_p\rvert \lt p^{1/2}$ 本身如何从 Rankin–Selberg $L$-函数 $L^S(s, \Pi \times \Pi^\vee)$ 的极点性质得出。

<details markdown="1">
<summary>点击显示答案</summary>

**第一步：确立乘积模长为 $1$**

因为 $\pi$ 是 $\mathrm{GL}_2(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点自守表示，其中心特征 $\omega_\pi\colon \mathbb{Q}^\times \backslash \mathbb{A}_{\mathbb{Q}}^\times \to \mathbb{C}^\times$ 是幺正 Hecke 特征（取值于单位圆 $S^1$）。在未分歧素数 $p$ 处，Satake 参数的乘积等于局部中心特征在一致化元 $p$ 处的值：

$$\alpha_p \beta_p = \omega_{\pi, p}(p) \in S^1 \quad \Longrightarrow \quad \lvert\alpha_p\rvert \cdot \lvert\beta_p\rvert = 1.$$

**第二步：对称幂的 Satake 参数与通用界夹逼**

对任意固定正整数 $j \ge 1$，按假设存在幺正尖点表示 $\Pi_{j,1}, \dots, \Pi_{j, r_j}$ 使 $\operatorname{Sym}^j \pi = \Pi_{j, 1} \boxplus \cdots \boxplus \Pi_{j, r_j}$。在素数 $p$ 处，等重和的局部 Satake 参数集合是各尖点分量 Satake 参数的并集，按对称幂定义它等于：

$$\bigl\{\alpha_p^j,\; \alpha_p^{j-1}\beta_p,\; \dots,\; \alpha_p \beta_p^{j-1},\; \beta_p^j\bigr\}.$$

特别地，$\alpha_p^j$ 与 $\beta_p^j$ 各自必然是某个幺正尖点分量 $\Pi_{j, k}$ 在 $p$ 处的 Satake 参数。套用 Jacquet–Shalika 的通用上界 $\lvert\gamma_p\rvert \lt p^{1/2}$：

$$\lvert\alpha_p\rvert^j = \lvert\alpha_p^j\rvert \lt p^{1/2}, \qquad \lvert\beta_p\rvert^j = \lvert\beta_p^j\rvert \lt p^{1/2}.$$

等价地写为

$$\lvert\alpha_p\rvert \lt p^{1/(2j)}, \qquad \lvert\beta_p\rvert \lt p^{1/(2j)} \qquad (\forall\, j \ge 1).$$

令 $j \to \infty$，由于 $\lim_{j \to \infty} p^{1/(2j)} = p^0 = 1$，立得

$$\lvert\alpha_p\rvert \le 1 \quad \text{且} \quad \lvert\beta_p\rvert \le 1.$$

结合第一步的 $\lvert\alpha_p\rvert \cdot \lvert\beta_p\rvert = 1$，倘若 $\lvert\alpha_p\rvert \lt 1$ 则必有 $\lvert\beta_p\rvert = \lvert\alpha_p\rvert^{-1} \gt 1$，矛盾！因此必然

$$\lvert\alpha_p\rvert = \lvert\beta_p\rvert = 1.$$

**第三步：通用界 $\lvert\gamma_p\rvert \lt p^{1/2}$ 的 Rankin–Selberg 来源**

对任意 $\mathrm{GL}_m(\mathbb{A}_{\mathbb{Q}})$ 的幺正尖点表示 $\Pi$，设 $S$ 包含其全部坏素数且 $p \notin S$。考察部分 Rankin–Selberg $L$-函数 $L^S(s, \Pi \times \Pi^\vee)$ 与 $L^{S \cup \{p\}}(s, \Pi \times \Pi^\vee)$：二者都是 Dirichlet 系数非负的级数（因对数欧拉乘积的系数 $\lvert\operatorname{tr}(a_q^r)\rvert^2/r \ge 0$），在 $\operatorname{Re}(s) \gt 1$ 上全纯且在实轴 $(1, +\infty)$ 上严格 $\ge 1$（无零点），并且在 $s = 1$ 处都具有**单极点**。因此商函数

$$L_p(s, \Pi_p \times \Pi_p^\vee) = \frac{L^S(s, \Pi \times \Pi^\vee)}{L^{S \cup \{p\}}(s, \Pi \times \Pi^\vee)} = \prod_{i, k=1}^m \frac{1}{1 - \gamma_{p, i}\overline{\gamma_{p, k}}\, p^{-s}}$$

在实半射线 $[1, +\infty)$ 上**没有极点**。由于每个对角因子 $1 - \lvert\gamma_{p,i}\rvert^2 p^{-s}$ 对应的正实根为 $s = 2\log_p\lvert\gamma_{p,i}\rvert$，且分子恒为 $1$ 不可能抵消该极点，故必有 $2\log_p\lvert\gamma_{p,i}\rvert \lt 1$，即 $\lvert\gamma_{p,i}\rvert \lt p^{1/2}$！

</details>

### 问题 3（二次型守恒与对称幂递推重数的非负性证明）

设 $A = (A_{ij}) \in \mathbb{Z}_{\ge 0}^{N \times N}$ 是一个对称非负整数矩阵（其邻接图连通），存在严格正向量 $d = (d_1, \dots, d_N)^T \in \mathbb{R}_{\gt 0}^N$ 满足 $Ad = 2d$。定义 $\mathbb{R}^N \times \mathbb{R}^N$ 上的二次型

$$Q(u, w) := \lVert u \rVert^2 + \lVert w \rVert^2 - \langle Au, w \rangle.$$

1. 显式验证恒等式 $Q(u, w) = \frac{1}{2}\sum_{i, j=1}^N A_{ij} d_i d_j \left(\frac{u_i}{d_i} - \frac{w_j}{d_j}\right)^2 \ge 0$；
2. 令 $v_0 = e_1$（单位基向量，设 $d_1 = 1$），$v_1 = A v_0$，并由递推 $v_{j+2} = A v_{j+1} - v_j$（$j \ge 0$）定义整向量序列 $\{v_j\} \subset \mathbb{Z}^N$。验证 $Q(v_{j+1}, v_{j+2}) = Q(v_j, v_{j+1}) = 1$ 与 $\langle d, v_j \rangle = j + 1$；
3. 由此用数学归纳法完整证明：对一切 $j \ge 0$，均有 $v_j \in \mathbb{Z}_{\ge 0}^N$（注意妥善处理图 $A$ 可能为二分图的情形！）。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 验证平方和恒等式**

直接展开右端：

$$\frac{1}{2}\sum_{i, j=1}^N A_{ij}\, d_i d_j \left(\frac{u_i}{d_i} - \frac{w_j}{d_j}\right)^2 = \frac{1}{2}\sum_{i, j=1}^N A_{ij} \left(\frac{d_j}{d_i}\, u_i^2 + \frac{d_i}{d_j}\, w_j^2 - 2 u_i w_j\right).$$

利用条件 $\sum_{j=1}^N A_{ij} d_j = (Ad)_i = 2 d_i$ 与对称性 $A_{ij} = A_{ji}$（从而 $\sum_{i=1}^N A_{ij} d_i = (A^T d)_j = (Ad)_j = 2 d_j$），逐项化简：
- 第一项：$\frac{1}{2}\sum_{i=1}^N \frac{u_i^2}{d_i}\left(\sum_{j=1}^N A_{ij} d_j\right) = \frac{1}{2}\sum_{i=1}^N \frac{u_i^2}{d_i}(2 d_i) = \sum_{i=1}^N u_i^2 = \lVert u \rVert^2$；
- 第二项：$\frac{1}{2}\sum_{j=1}^N \frac{w_j^2}{d_j}\left(\sum_{i=1}^N A_{ij} d_i\right) = \frac{1}{2}\sum_{j=1}^N \frac{w_j^2}{d_j}(2 d_j) = \sum_{j=1}^N w_j^2 = \lVert w \rVert^2$；
- 第三项：$-\sum_{i, j=1}^N A_{ij} u_i w_j = -\langle Au, w \rangle$。

三项相加精确等于 $Q(u, w)$！由于 $A_{ij} \ge 0$ 且 $d_i, d_j \gt 0$，平方和恒 $\ge 0$。

**2. 验证守恒量与线性秩增长**

对守恒量，代入 $v_{j+2} = A v_{j+1} - v_j$ 并利用对称性 $\langle A v_{j+1}, v_j \rangle = \langle v_{j+1}, A v_j \rangle = \langle A v_j, v_{j+1} \rangle$：

$$Q(v_{j+1}, v_{j+2}) = \lVert v_{j+1} \rVert^2 + \lVert A v_{j+1} - v_j \rVert^2 - \langle A v_{j+1}, A v_{j+1} - v_j \rangle$$

$$= \lVert v_{j+1} \rVert^2 + \lVert A v_{j+1} \rVert^2 - 2\langle A v_{j+1}, v_j \rangle + \lVert v_j \rVert^2 - \lVert A v_{j+1} \rVert^2 + \langle A v_{j+1}, v_j \rangle = Q(v_j, v_{j+1}).$$

计算初值：

$$Q(v_0, v_1) = \lVert v_0 \rVert^2 + \lVert A v_0 \rVert^2 - \langle A v_0, A v_0 \rangle = \lVert v_0 \rVert^2 = \lVert e_1 \rVert^2 = 1,$$

故对一切 $j \ge 0$ 恒有 $Q(v_j, v_{j+1}) = 1$！

对秩的增长：初值 $\langle d, v_0 \rangle = d_1 = 1$，$\langle d, v_1 \rangle = \langle d, A v_0 \rangle = \langle Ad, v_0 \rangle = 2\langle d, v_0 \rangle = 2$；递推步骤

$$\langle d, v_{j+2} \rangle = \langle d, A v_{j+1} \rangle - \langle d, v_j \rangle = 2\langle d, v_{j+1} \rangle - \langle d, v_j \rangle,$$

由数学归纳法立即给出 $\langle d, v_j \rangle = j + 1 \gt 0$（从而 $v_j \neq 0$ 对所有 $j \ge 0$ 成立）。

**3. 归纳证明 $v_j \in \mathbb{Z}_{\ge 0}^N$**

当 $N = 1$ 时，$Ad = 2d \implies A = (2)$，故 $v_j = j + 1 \ge 0$ 显然成立。设 $N \ge 2$。基础情形 $v_0 = e_1 \ge 0$、$v_1 = A e_1 \ge 0$ 显然成立。

先记录一个奇偶支撑引理：若邻接图 $A$ 是**二分图** $V_+ \sqcup V_-$（令 $1 \in V_+$），则由 $v_0 = e_1$ 支撑在 $V_+$ 上、$A$ 把 $V_+$ 映到 $V_-$ 并把 $V_-$ 映到 $V_+$，归纳立即得出：所有偶数项 $v_{2m}$ 支撑在 $V_+$ 上，所有奇数项 $v_{2m+1}$ 支撑在 $V_-$ 上！

现在归纳假设 $v_0, \dots, v_{j+1} \in \mathbb{Z}_{\ge 0}^N$，考察 $v_{j+2} \in \mathbb{Z}^N$。拆成互不相交的非负整向量之差 $v_{j+2} = w^+ - w^-$（$w^+, w^- \in \mathbb{Z}_{\ge 0}^N$，且对任意坐标 $r$ 至多一个非零）。令 $u := v_{j+1} \ge 0$，利用 $\langle w^+, w^- \rangle = 0$ 展开 $Q(u, v_{j+2})$：

$$1 = Q(u, w^+ - w^-) = \lVert u \rVert^2 + \lVert w^+ \rVert^2 + \lVert w^- \rVert^2 - \langle Au, w^+ \rangle + \langle Au, w^- \rangle = Q(u, w^+) + \lVert w^- \rVert^2 + \langle Au, w^- \rangle.$$

反设 $w^- \neq 0$。因为 $w^-$ 是非零整向量，必有 $\lVert w^- \rVert^2 \ge 1$；又由第 1 问知 $Q(u, w^+) \ge 0$，且 $A, u, w^- \ge 0 \implies \langle Au, w^- \rangle \ge 0$。三项之和等于 $1$ 唯一可能的情形是：

$$\lVert w^- \rVert^2 = 1, \qquad Q(u, w^+) = 0, \qquad \langle Au, w^- \rangle = 0.$$

于是存在唯一指标 $k$ 使 $w^-_k = 1$（从而 $v_{j+2, k} = -1 \neq 0$，且由支撑不相交得 $w^+_k = 0$）。因为 $Q(u, w^+) = \frac{1}{2}\sum_{i, r} A_{ir} d_i d_r (u_i/d_i - w^+_r/d_r)^2 = 0$，每条边 $(i, r)$（$A_{ir} \gt 0$）皆迫使 $u_i / d_i = w^+_r / d_r$。从 $w^+_k = 0$ 出发沿连通图 $A$ 的边交替传播：
- 所有与 $k$ 距离为**奇数**的顶点 $i$ 满足 $u_i = 0$；
- 所有与 $k$ 距离为**偶数**的顶点 $r$ 满足 $w^+_r = 0$。

分两种情况收官：
- 若 $A$ **非二分图**，则存在奇圈，任意顶点 $i$ 到 $k$ 皆存在奇数长通路，故 $u_i = 0$ 对所有 $i$ 成立，即 $v_{j+1} = u \equiv 0$，与 $\langle d, v_{j+1} \rangle = j + 2 \gt 0$ 矛盾！
- 若 $A$ 是**二分图** $V_+ \sqcup V_-$，因 $v_{j+2, k} = -1 \neq 0$，顶点 $k$ 必落在 $v_{j+2}$ 的支撑侧，而 $u = v_{j+1}$ 的全部非零坐标都落在**对侧**——即每个 $i \in \operatorname{supp}(u)$ 与 $k$ 的距离皆为奇数！因而再次得出 $u_i = 0$（$\forall\, i \in \operatorname{supp}(u)$），即 $v_{j+1} = u \equiv 0$，再次与 $\langle d, v_{j+1} \rangle = j + 2 \gt 0$ 矛盾！

因此反设不成立，必有 $w^- = 0$，即 $v_{j+2} = w^+ \in \mathbb{Z}_{\ge 0}^N$！归纳完成。

</details>

### 问题 4（从 $\mathrm{SU}(2)$ 的 Weyl 积分公式推导半圆律与二阶/四阶矩）

1. 利用紧李群 $\mathrm{SU}(2)$ 上的 Weyl 积分公式，从极大环面 $T = \{t(\theta) = \operatorname{diag}(e^{i\theta}, e^{-i\theta}) \colon \theta \in [0, 2\pi)\}$ 与 Weyl 群 $W = S_2$ 出发，显式推导出迹映射 $x = \operatorname{tr}(g) = 2\cos\theta \in [-2, 2]$ 的推前测度恰好是 Wigner 半圆律 $\mathrm{d}\mu_{\mathrm{ST}}(x) = \frac{\sqrt{4 - x^2}}{2\pi}\,\mathrm{d}x$；
2. 直接算出该测度的二阶矩 $\mathbb{E}[x^2]$ 与四阶矩 $\mathbb{E}[x^4]$；
3. 将其与 $[-2, 2]$ 上对称二点分布 $\frac{1}{2}(\delta_{-1} + \delta_{+1})$（以及 CM 椭圆曲线对应的 $O(2)$ 分布）比较，说明为什么至少要看到**四阶矩**才能把半圆律与其他常见零均值单位方差分布区分开来。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 用 Weyl 积分公式推导半圆律**

对紧连通李群 $G = \mathrm{SU}(2)$，极大环面 $T = \{t(\theta) = \operatorname{diag}(e^{i\theta}, e^{-i\theta})\}$ 上归一化 Haar 测度为 $\mathrm{d}t = \frac{\mathrm{d}\theta}{2\pi}$，Weyl 群 $W = N_G(T)/T \cong S_2$ 阶数为 $\lvert W\rvert = 2$（作用为 $\theta \mapsto -\theta$）。在复化李代数 $\mathfrak{g}_{\mathbb{C}} / \mathfrak{t}_{\mathbb{C}} \cong \mathfrak{sl}_2(\mathbb{C}) / \mathfrak{h}$ 上，伴随作用 $\operatorname{Ad}(t(\theta))$ 在两个根空间 $E_{12}, E_{21}$ 上的特征值分别为 $e^{2i\theta}$ 与 $e^{-2i\theta}$。故 Weyl 积分公式的雅可比行列式为

$$\det\bigl(I - \operatorname{Ad}(t(\theta))\big\rvert_{\mathfrak{g}/\mathfrak{t}}\bigr) = (1 - e^{2i\theta})(1 - e^{-2i\theta}) = \lvert e^{i\theta} - e^{-i\theta} \rvert^2 = \lvert 2i\sin\theta \rvert^2 = 4\sin^2\theta.$$

代入 Weyl 积分公式，对任意连续类函数 $f \in C(\mathrm{SU}(2)^\natural)$：

$$\int_{\mathrm{SU}(2)} f(g)\,\mathrm{d}g = \frac{1}{\lvert W\rvert} \int_0^{2\pi} f\bigl(t(\theta)\bigr)\cdot 4\sin^2\theta\, \frac{\mathrm{d}\theta}{2\pi} = \frac{1}{\pi} \int_0^{2\pi} f\bigl(t(\theta)\bigr)\sin^2\theta\,\mathrm{d}\theta.$$

（核对归一化：取 $f \equiv 1$ 得 $\frac{1}{\pi}\int_0^{2\pi} \sin^2\theta\,\mathrm{d}\theta = \frac{1}{\pi}\cdot \pi = 1$！）

因为 $t(\theta)$ 与 $t(-\theta)$ 共轭（$f(t(-\theta)) = f(t(\theta))$），利用被积函数的偶对称性将 $[0, 2\pi]$ 折半到 $[0, \pi]$：

$$\int_{\mathrm{SU}(2)} f(g)\,\mathrm{d}g = \frac{2}{\pi} \int_0^\pi f\bigl(t(\theta)\bigr)\sin^2\theta\,\mathrm{d}\theta.$$

现在考察仅依赖迹 $x = \operatorname{tr}(t(\theta)) = e^{i\theta} + e^{-i\theta} = 2\cos\theta \in [-2, 2]$ 的函数 $f(g) = h(\operatorname{tr} g)$。在 $\theta \in [0, \pi]$ 上做单调代换 $x = 2\cos\theta$：此时 $\sin\theta = \frac{\sqrt{4 - x^2}}{2} \ge 0$，$\mathrm{d}x = -2\sin\theta\,\mathrm{d}\theta$（即 $\sin\theta\,\mathrm{d}\theta = -\frac{\mathrm{d}x}{2}$），积分上下限 $\theta = 0 \to \pi$ 对应 $x = 2 \to -2$（翻转抵消负号）：

$$\int_{\mathrm{SU}(2)} h(\operatorname{tr} g)\,\mathrm{d}g = \frac{2}{\pi} \int_{-2}^2 h(x) \cdot \frac{\sqrt{4 - x^2}}{2} \cdot \frac{\mathrm{d}x}{2} = \int_{-2}^2 h(x)\, \frac{\sqrt{4 - x^2}}{2\pi}\,\mathrm{d}x.$$

这就精确证出迹 $x = \operatorname{tr}(g)$ 的推前测度正是 Wigner 半圆律 $\frac{\sqrt{4 - x^2}}{2\pi}\,\mathrm{d}x$！

**2. 显式计算二阶矩与四阶矩**

回到角变量 $\theta \in [0, \pi]$（$x = 2\cos\theta$），计算异常轻快：

- **二阶矩**：利用二倍角公式 $2\cos\theta\sin\theta = \sin(2\theta)$，

$$\mathbb{E}[x^2] = \frac{2}{\pi} \int_0^\pi (2\cos\theta)^2 \sin^2\theta\,\mathrm{d}\theta = \frac{2}{\pi} \int_0^\pi \sin^2(2\theta)\,\mathrm{d}\theta = \frac{2}{\pi} \cdot \frac{\pi}{2} = 1.$$

- **四阶矩**：写 $(2\cos\theta)^4 \sin^2\theta = 4\cos^2\theta \cdot \sin^2(2\theta) = 2\bigl(1 + \cos(2\theta)\bigr)\sin^2(2\theta)$，

$$\mathbb{E}[x^4] = \frac{4}{\pi} \int_0^\pi \sin^2(2\theta)\,\mathrm{d}\theta + \frac{4}{\pi} \int_0^\pi \cos(2\theta)\sin^2(2\theta)\,\mathrm{d}\theta = \frac{4}{\pi}\cdot \frac{\pi}{2} + \frac{4}{\pi}\left[\frac{\sin^3(2\theta)}{6}\right]_0^\pi = 2 + 0 = 2.$$

（这正是 Catalan 数 $C_1 = 1, C_2 = 2$；所有奇阶矩因测度关于 $x \mapsto -x$ 对称皆为 $0$。）

**3. 四阶矩的区分力**

考察另外两个极常见的对称概率测度：
- **对称 $\pm 1$ 二点分布** $\mu_{\pm 1} = \frac{1}{2}(\delta_{-1} + \delta_{+1})$：其一阶、二阶、三阶矩分别为 $0, 1, 0$——**前三个矩与半圆律一模一样**！但它的四阶矩是 $\frac{1}{2}\bigl((-1)^4 + 1^4\bigr) = 1 \neq 2$！
- **CM 椭圆曲线的 $O(2)$ 分布** $\mu_{\mathrm{CM}} = \frac{1}{2}\delta_0 + \frac{1}{2}\cdot\frac{\mathrm{d}x}{\pi\sqrt{4 - x^2}}$（一半质量在 $x = 0$，另一半为 $[-2, 2]$ 上的反正弦分布）：一阶、二阶、三阶矩同样是 $0$、$\frac{1}{2}\cdot 0 + \frac{1}{2}\cdot\frac{1}{\pi}\int_0^\pi 4\cos^2\theta\,\mathrm{d}\theta = 1$、$0$——前三个矩依然完全重合！直到四阶矩才露出真容：$\frac{1}{2}\cdot\frac{1}{\pi}\int_0^\pi 16\cos^4\theta\,\mathrm{d}\theta = \frac{1}{2}\cdot 16\cdot \frac{3}{8} = 3 \neq 2$！

因此，仅靠均值为 $0$、方差为 $1$（这对应于 $\operatorname{Sym}^2$ 极点与 Rankin–Selberg 阶数）根本不足以分辨半圆律、二点分布与 CM 分布；必须推进到**四阶矩**（自守侧即推进到 $\operatorname{Sym}^4$ 的无零点性！）才能首次区分三者（四阶矩分别为 $2$、$1$、$3$）。

</details>

### 问题 5（$\nu^{-it}$ 扭转下的素数和振荡与对数加权平均收敛）

设 $t \in \mathbb{R} \setminus \{0\}$，考察数域 $F = \mathbb{Q}$ 上范数扭转 $\nu^{-it}$ 在素数 $p$ 处的值 $p^{it}$。仅借助基础素数定理 $\vartheta(u) := \sum_{p \le u} \log p = u + E(u)$（其中 $E(u) = o(u)$），通过分部积分（Riemann–Stieltjes 积分）：
1. 显式推导 $\sum_{p \le X} p^{it}\log p = \frac{X^{1+it}}{1 + it} + o(X)$，并说明为何自然平均 $\frac{1}{X}\sum_{p \le X} p^{it}\log p$ 永不收敛；
2. 显式推导 $\frac{1}{\log X}\sum_{p \le X} \frac{p^{it}\log p}{p} \longrightarrow 0$（$X \to \infty$），解释对数加权平均如何克服 $L(s, \nu^{-it}) = \zeta(s - it)$ 在 $s = 1 + it$ 处的单极点障碍。

<details markdown="1">
<summary>点击显示答案</summary>

**1. 推导 $\sum_{p \le X} p^{it}\log p$ 的振荡主项**

将素数和写成 Riemann–Stieltjes 积分并分部积分（记 $\vartheta(u) = \sum_{p \le u}\log p = u + E(u)$，注意 $\vartheta(1) = 0$）：

$$\sum_{p \le X} p^{it}\log p = \int_1^X u^{it}\,\mathrm{d}\vartheta(u) = \int_1^X u^{it}\,\mathrm{d}u + \int_1^X u^{it}\,\mathrm{d}E(u).$$

先算主项积分：

$$\int_1^X u^{it}\,\mathrm{d}u = \left[\frac{u^{1+it}}{1 + it}\right]_1^X = \frac{X^{1+it} - 1}{1 + it} = \frac{X^{1+it}}{1 + it} + O(1).$$

再对误差项积分做分部积分（$E(1) = -1$）：

$$\int_1^X u^{it}\,\mathrm{d}E(u) = X^{it} E(X) - E(1) - it \int_1^X u^{it - 1} E(u)\,\mathrm{d}u.$$

因为 $E(u) = o(u)$，对任意 $\varepsilon \gt 0$ 存在 $U_0 \ge 1$ 使 $u \ge U_0$ 时 $\lvert E(u) \rvert \le \varepsilon u$。于是：
- 第一项 $\lvert X^{it} E(X) \rvert = \lvert E(X) \rvert = o(X)$；
- 积分项拆分 $[1, U_0]$ 与 $[U_0, X]$：

$$\left\lvert it \int_1^X u^{it - 1} E(u)\,\mathrm{d}u \right\rvert \le \lvert t\rvert \int_1^{U_0} \frac{\lvert E(u)\rvert}{u}\,\mathrm{d}u + \lvert t\rvert \varepsilon \int_{U_0}^X \mathrm{d}u \le O_{\varepsilon, t}(1) + \lvert t\rvert \varepsilon X.$$

由于 $\varepsilon \gt 0$ 任意，这表明误差项整体为 $o(X)$！合并得

$$\sum_{p \le X} p^{it}\log p = \frac{X^{1+it}}{1 + it} + o(X).$$

两边除以 $X$：

$$\frac{1}{X} \sum_{p \le X} p^{it}\log p = \frac{e^{it \log X}}{1 + it} + o(1).$$

当 $X \to \infty$ 时，相位 $t\log X$ 线性发散到 $\pm\infty$，因此该比值沿着复平面上半径为 $\frac{1}{\sqrt{1 + t^2}} \gt 0$ 的圆周无限次绕圈振荡，**绝不收敛于任何极限**（更不可能收敛到群积分 $\int_{U(1)} z\,\mathrm{d}z = 0$！）。

**2. 推导对数加权平均收敛到 $0$**

同样写成 Stieltjes 积分并拆为 $\mathrm{d}u + \mathrm{d}E(u)$：

$$\sum_{p \le X} \frac{p^{it}\log p}{p} = \int_1^X u^{it - 1}\,\mathrm{d}\vartheta(u) = \int_1^X u^{it - 1}\,\mathrm{d}u + \int_1^X u^{it - 1}\,\mathrm{d}E(u).$$

计算主项积分（利用 $t \neq 0$！）：

$$\int_1^X u^{it - 1}\,\mathrm{d}u = \left[\frac{u^{it}}{it}\right]_1^X = \frac{X^{it} - 1}{it}.$$

关键对比来了：当 $t = 0$ 时 $\int_1^X u^{-1}\,\mathrm{d}u = \log X$ 随 $X$ 无界增长；而当 **$t \neq 0$** 时，$\left\lvert\frac{X^{it} - 1}{it}\right\rvert \le \frac{2}{\lvert t\rvert} = O_t(1)$ 是**一致有界的**！

再分部积分估计误差项：

$$\int_1^X u^{it - 1}\,\mathrm{d}E(u) = X^{it - 1} E(X) - E(1) - (it - 1)\int_1^X u^{it - 2} E(u)\,\mathrm{d}u.$$

同样利用 $E(u) = o(u)$（对任意 $\varepsilon \gt 0$，当 $u \ge U_0$ 时 $\lvert E(u)\rvert \le \varepsilon u$）：
- 第一项 $\lvert X^{it - 1} E(X) \rvert = \frac{\lvert E(X)\rvert}{X} = o(1)$；
- 积分项：

$$\left\lvert (it - 1) \int_1^X u^{it - 2} E(u)\,\mathrm{d}u \right\rvert \le \sqrt{1 + t^2} \left(\int_1^{U_0} \frac{\lvert E(u)\rvert}{u^2}\,\mathrm{d}u + \varepsilon \int_{U_0}^X \frac{\mathrm{d}u}{u}\right) = O_{\varepsilon, t}(1) + \sqrt{1 + t^2}\,\varepsilon \log X.$$

因 $\varepsilon \gt 0$ 任意，误差项为 $o(\log X)$。因此整体除以 $\log X$ 得到：

$$\frac{1}{\log X} \sum_{p \le X} \frac{p^{it}\log p}{p} = \frac{X^{it} - 1}{it \log X} + o(1) \longrightarrow 0 \qquad (X \to \infty)!$$

**本质解释**：$L(s, \nu^{-it}) = \zeta(s - it)$ 在 $s = 1 + it$ 处的单极点给自然求和带来了幅值与主项 $X$ 同阶的振荡项 $\frac{X^{1+it}}{1+it}$；而对数加权把求和核换成了 $\frac{\mathrm{d}u}{u}$（对应于把极点留数除以 $\log X$ 的发散尺度），使 $s = 1$ 处的极点贡献 $\log X$，而任何偏离实轴的极点 $s = 1 + it$（$t \neq 0$）的贡献被振荡相消压成 $O(1)$，除以 $\log X$ 后自然归零！

</details>

---

## 参考

1. J. W. Cogdell, *Lectures on $L$-functions, Converse Theorems, and Functoriality for $\mathrm{GL}_n$*, in *Lectures on Automorphic $L$-functions*, Fields Institute Monographs 20, AMS, 2004, pp. 1–96（Rankin–Selberg 积分、$\mathrm{GL}_n$ 逆定理完整证明骨架与朗兰兹函子性最经典的讲义）.
2. D. Bump, *Automorphic Forms and Representations*, Cambridge Univ. Press, 1997（第 1 章 Hecke/Weil 逆定理与 Rankin–Selberg 展开；第 3–4 章 Whittaker 模型与局部理论）.
3. J. Arthur, *A Note on the Automorphic Langlands Group*, Canad. Math. Bull. 45 (2002), 466–482（全局 Langlands 群 $L_F$ 的系统公理化构造与 Tannakian 视角）.
4. J.-P. Serre, *Abelian $\ell$-adic Representations and Elliptic Curves*, Benjamin, 1968（Chapter I Appendix：紧群上 Frobenius 共轭类等分布的 Serre 准则与广义 Sato–Tate 猜想的奠基论述）.
5. H. Jacquet & J. A. Shalika, *On Euler Products and the Classification of Automorphic Representations I & II*, Amer. J. Math. 103 (1981), 499–558 & 777–815（Rankin–Selberg 极点判据、强重数一定理与通用界 $\lvert\alpha_v\rvert \lt q_v^{1/2}$）；F. Shahidi, *On Certain $L$-functions*, Amer. J. Math. 103 (1981), 297–355（$\operatorname{Re}(s) = 1$ 无零点定理与 Langlands–Shahidi 法）.
6. H. H. Kim & F. Shahidi, *Functorial Products for $\mathrm{GL}_2 \times \mathrm{GL}_3$ and the Symmetric Cube for $\mathrm{GL}_2$*, Ann. of Math. 155 (2002), 837–893；H. H. Kim, *Functoriality for the Exterior Square of $\mathrm{GL}_4$ and the Symmetric Fourth of $\mathrm{GL}_2$*, J. Amer. Math. Soc. 16 (2003), 139–183（逆定理 + Langlands–Shahidi 构造 $\mathrm{GL}_2 \times \mathrm{GL}_3, \operatorname{Sym}^3, \operatorname{Sym}^4$ 的典范）.
7. T. Barnet-Lamb, D. Geraghty, M. Harris & R. Taylor, *A Family of Calabi–Yau Varieties and Potential Automorphy II*, Publ. RIMS 47 (2011), 29–98；J. Newton & J. A. Thorne, *Symmetric Power Functoriality for Holomorphic Modular Forms I & II*, Publ. Math. IHÉS 134 (2021), 1–116 & 117–152（全对称幂自守性与全纯模形式 Sato–Tate 定理的最终完结）.
8. A. Saha & Astra 6.3, *Survey of `constantterm/gln`: Functoriality, Converse Theorems, and Generalized Sato–Tate Equidistribution* (Dec 2026)（聚焦“结合律 + 逆定理”两步借力法、二次型递推正性与一般自守等分布综述）.
