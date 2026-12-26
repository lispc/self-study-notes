# 伽罗瓦理论与绝对伽罗瓦群

> 路线图位置：抽象代数 · 第二部分（伽罗瓦理论与表示）· 第 5 章
> 前置知识：[群、商群与群作用](./01-groups-quotients-actions.md)、[域扩张与代数数](./03-fields-extensions-algebraic-numbers.md)、[有限域 $\mathbb{F}_{p^n}$ 与 Frobenius 自同构](./04-finite-fields.md)。
> 学习目标：掌握伽罗瓦扩张与伽罗瓦基本定理，亲手算通三个经典数域算例，理解五次方程不可根式解的逻辑链，并能用投射极限与 Krull 拓扑看懂绝对伽罗瓦群 $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ 的含义。

---

## 1. 一句话总结

**伽罗瓦理论把"解多项式方程"和"研究域扩张"翻译成了群论：一个有限伽罗瓦扩张的中间域与它的自同构群的子群构成反序一一对应；把所有有限伽罗瓦数域打包取投射极限，就得到了统领整个数论的终极对称群——绝对伽罗瓦群 $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$。**

---

## 2. 域自同构群与固定域

在[第 3 章](./03-fields-extensions-algebraic-numbers.md)里，我们看到 $\mathbb{Q}(\sqrt{2})$ 有两个保持 $\mathbb{Q}$ 不动的域自同构：恒等映射和 $\sqrt{2} \mapsto -\sqrt{2}$。一般地，设 $L/K$ 是域扩张，定义 **$L$ 在 $K$ 上的自同构群**：

$$\operatorname{Aut}(L/K) = \{\,\sigma\colon L \to L \mid \sigma \text{ 是域自同构，且 } \sigma(a) = a,\;\forall a \in K\,\}.$$

它最核心的性质是什么？**$\sigma \in \operatorname{Aut}(L/K)$ 必须把系数在 $K$ 中的多项式的根映到同一多项式的根**。确实，若 $f(x) = \sum_{i=0}^n c_i x^i \in K[x]$ 且 $f(\alpha) = 0$，则

$$f(\sigma(\alpha)) = \sum_{i=0}^n c_i \sigma(\alpha)^i = \sum_{i=0}^n \sigma(c_i)\sigma(\alpha)^i = \sigma\!\left(\sum_{i=0}^n c_i \alpha^i\right) = \sigma(0) = 0.$$

所以 $\operatorname{Aut}(L/K)$ 是"多项式所有根的对称置换群"中保持全部代数关系（加减乘除）的那部分。反过来，给定任意子群 $H \le \operatorname{Aut}(L)$，定义它的**固定域**：

$$L^H = \{\,\alpha \in L \colon \sigma(\alpha) = \alpha,\;\forall \sigma \in H\,\}.$$

容易验证 $L^H$ 是 $L$ 的子域（加减乘逆都被 $\sigma$ 保持，故闭）。于是在"中间域"和"自同构子群"之间出现了两个天然的反向映射：

$$E \longmapsto \operatorname{Aut}(L/E), \qquad H \longmapsto L^H.$$

它们都是**反序**的：域越大，固定它的对称性越少；群越大，被它全盘不动的数越少。

### Artin 定理（关键不等式的精确化）

什么时候这两个映射恰好互为逆映射？下面这条由 Emil Artin 给出的定理把核心机制一口气打穿。

**定理（Artin）**：设 $L$ 是域，$H \le \operatorname{Aut}(L)$ 是有限子群，$K = L^H$。则 $L/K$ 是有限扩张，且

$$\boxed{\;[L : L^H] = \lvert H \rvert.\;}$$

**证明（核心部分，极短且精妙）**：先证 $[L : K] \le \lvert H \rvert$。记 $H = \{\sigma_1, \dots, \sigma_n\}$（设 $\sigma_1 = \mathrm{id}$）。若能找到 $n+1$ 个在 $K$ 上线性无关的元素 $\alpha_1, \dots, \alpha_{n+1} \in L$，考虑关于 $x_1, \dots, x_{n+1} \in L$ 的齐次线性方程组

$$\sum_{j=1}^{n+1} \sigma_i(\alpha_j) x_j = 0 \qquad (i = 1, \dots, n).$$

方程数 $n$ 严格小于未知数个数 $n+1$，故存在非零解。在所有非零解中，选**非零分量个数最少**的一个解 $(x_1, \dots, x_{n+1})$。不妨设 $x_1 \neq 0$，整体除以 $x_1$ 使 $x_1 = 1$。由于 $\alpha_1, \dots, \alpha_{n+1}$ 在 $K$ 上线性无关，这个解不可能全落在 $K = L^H$ 中（否则取 $i=1$ 那条方程就是非平凡 $K$-线性关系）。故存在某个 $x_k \notin K$ 和某个 $\tau \in H$ 使 $\tau(x_k) \neq x_k$。

对整个方程组作用 $\tau$：由于 $\tau$ 只是把 $\{\sigma_1, \dots, \sigma_n\}$ 重新排列，得到

$$\sum_{j=1}^{n+1} \sigma_i(\alpha_j)\,\tau(x_j) = 0 \qquad (i = 1, \dots, n).$$

把新解 $(\tau(x_1), \dots, \tau(x_{n+1}))$ 减去原解 $(x_1, \dots, x_{n+1})$：仍满足方程组，第 $1$ 分量变为 $\tau(1)-1 = 0$，第 $k$ 分量 $\tau(x_k)-x_k \neq 0$。于是得到一个**非零分量严格更少**的非零解，矛盾！故 $[L : K] \le n = \lvert H \rvert$。

反方向 $\lvert H \rvert \le [L : K]$ 来自更一般的结论：对任意有限扩张 $L/K$，都有 $\lvert \operatorname{Aut}(L/K) \rvert \le [L : K]$（按单扩张归纳：添加满足 $d$ 次极小多项式 $p(x)$ 的元素 $\alpha$ 时，延拓的像必须是 $p(x)$ 在 $L$ 中的根，至多 $d$ 个）。结合 $H \le \operatorname{Aut}(L/L^H)$ 即得 $\lvert H \rvert \le \lvert \operatorname{Aut}(L/L^H) \rvert \le [L : L^H] \le \lvert H \rvert$，处处取等。$\square$

---

## 3. 伽罗瓦扩张与伽罗瓦基本定理

从 Artin 定理的最后一行，我们立刻读出"对称性刚好拉满"的扩张。

**定义 / 等价刻画**：设 $L/K$ 是有限扩张。以下四个条件等价，满足时称 $L/K$ 为**有限伽罗瓦扩张**，记 $\operatorname{Gal}(L/K) = \operatorname{Aut}(L/K)$：

1. $\lvert \operatorname{Aut}(L/K) \rvert = [L : K]$；
2. 固定域恰为基域：$L^{\operatorname{Aut}(L/K)} = K$；
3. $L/K$ 既是**正规扩张**（每个在 $K[x]$ 不可约且在 $L$ 中有根的多项式在 $L$ 中完全分裂）又是**可分扩张**（每个元素的极小多项式无重根）；
4. $L$ 是某个可分多项式 $f(x) \in K[x]$ 在 $K$ 上的分裂域。

> 注：对于特征 $0$ 的域（如 $\mathbb{Q}$、$\mathbb{R}$、$\mathbb{C}$）以及有限域（见[第 4 章](./04-finite-fields.md)），每个不可约多项式都自动可分。因此在数域里，**有限伽罗瓦扩张 = 正规扩张 = 某个 $f(x) \in \mathbb{Q}[x]$ 的分裂域**。

**反例警示**：$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ 次数为 $3$，但它的两个复根 $\omega\sqrt[3]{2}, \omega^2\sqrt[3]{2}$ 不在实数域 $\mathbb{Q}(\sqrt[3]{2})$ 中，故不是正规扩张。任意自同构只能把 $\sqrt[3]{2}$ 映到自己，于是 $\lvert \operatorname{Aut}(\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}) \rvert = 1 \lt 3$，不是伽罗瓦扩张。

### 伽罗瓦基本定理（Fundamental Theorem of Galois Theory）

设 $L/K$ 是有限伽罗瓦扩张，$G = \operatorname{Gal}(L/K)$。则映射

$$\Phi\colon E \longmapsto \operatorname{Gal}(L/E), \qquad \Psi\colon H \longmapsto L^H$$

建立 $L/K$ 的**所有中间域** $K \subseteq E \subseteq L$ 与 $G$ 的**所有子群** $H \le G$ 之间的**反序双射**，并且满足：

1. **次数对应**：对任意中间域 $E$ 与对应子群 $H = \operatorname{Gal}(L/E)$，有

$$\boxed{\;[L : E] = \lvert H \rvert, \qquad [E : K] = [G : H] = \frac{\lvert G \rvert}{\lvert H \rvert}.\;}$$

而且 $L/E$ 总是伽罗瓦扩张（但 $E/K$ 未必是！）。
2. **共轭对应**：对任意 $\sigma \in G$，中间域 $\sigma(E)$ 对应的子群恰好是共轭子群 $\sigma H \sigma^{-1}$。
3. **正规与商群**：中间域 $E/K$ 是正规（等价于伽罗瓦）扩张，当且仅当 $H$ 是 $G$ 的正规子群（$H \trianglelefteq G$）。此时限制映射 $\sigma \mapsto \sigma\rvert_E$ 诱导群同构

$$\boxed{\;\operatorname{Gal}(E/K) \cong G / H = \operatorname{Gal}(L/K) / \operatorname{Gal}(L/E).\;}$$

4. **交与生成**：$H_1 \cap H_2$ 对应复合域 $E_1 E_2$；由 $H_1, H_2$ 生成的子群 $\langle H_1, H_2 \rangle$ 对应交域 $E_1 \cap E_2$。

**证明骨架**：

- 若 $H \le G$，由 Artin 定理 $[L : L^H] = \lvert H \rvert$ 且 $H = \operatorname{Gal}(L/L^H)$（因为 $H \le \operatorname{Gal}(L/L^H)$ 且阶数均等于 $[L:L^H]$）。故 $\Phi \circ \Psi = \mathrm{id}$。
- 若 $K \subseteq E \subseteq L$，因为 $L$ 是 $K$ 上某可分多项式 $f$ 的分裂域，它当然也是 $E$ 上同一 $f$ 的分裂域，故 $L/E$ 是伽罗瓦扩张。因此 $L^{\operatorname{Gal}(L/E)} = E$，即 $\Psi \circ \Phi = \mathrm{id}$。
- 次数对应直接由塔律 $[L:K] = [L:E][E:K]$ 和 $[G:H] = \lvert G\rvert/\lvert H\rvert$ 得出。
- 共轭对应：$\tau$ 固定 $\sigma(E)$ $\iff$ $\sigma^{-1}\tau\sigma$ 固定 $E$ $\iff$ $\tau \in \sigma H \sigma^{-1}$。
- 正规对应：限制映射 $\mathrm{res}\colon G \to \operatorname{Aut}(E/K)$ 若有良定义，必须对每个 $\sigma \in G$ 都有 $\sigma(E) = E$；这等价于对所有 $x \in E$，其极小多项式的全部共轭根仍在 $E$ 中，即 $E/K$ 正规。按共轭对应，这又等价于 $\sigma H \sigma^{-1} = H$，即 $H \trianglelefteq G$。此时 $\ker(\mathrm{res}) = \operatorname{Gal}(L/E) = H$；再由计数 $\lvert G/H \rvert = [G:H] = [E:K] = \lvert \operatorname{Aut}(E/K) \rvert$（由于 $E/K$ 伽罗瓦），第一同构定理给出 $\operatorname{Gal}(E/K) \cong G/H$。$\square$

---

## 4. 三个完整算例

### 算例一：双二次扩张 $\mathbb{Q}(\sqrt{2}, \sqrt{3})/\mathbb{Q}$ 与 Klein 四元群 $V_4$

令 $L = \mathbb{Q}(\sqrt{2}, \sqrt{3})$。这是 $(x^2-2)(x^2-3)$ 的分裂域，故 $L/\mathbb{Q}$ 是伽罗瓦扩张。因为 $\sqrt{3} \notin \mathbb{Q}(\sqrt{2})$，由塔律 $[L:\mathbb{Q}] = 2 \times 2 = 4$。

任意 $\sigma \in G = \operatorname{Gal}(L/\mathbb{Q})$ 由 $(\sigma(\sqrt{2}), \sigma(\sqrt{3})) = (\pm\sqrt{2}, \pm\sqrt{3})$ 唯一决定。记：

- $e$：恒等；
- $\sigma\colon \sqrt{2} \mapsto -\sqrt{2},\; \sqrt{3} \mapsto \sqrt{3}$；
- $\tau\colon \sqrt{2} \mapsto \sqrt{2},\; \sqrt{3} \mapsto -\sqrt{3}$；
- $\sigma\tau\colon \sqrt{2} \mapsto -\sqrt{2},\; \sqrt{3} \mapsto -\sqrt{3}$。

每个非单位元阶数都是 $2$，故 $G \cong V_4 = \mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$。因为 $V_4$ 是阿贝尔群，**所有子群都正规**，所以**全部 5 个中间域都是 $\mathbb{Q}$ 上的伽罗瓦扩张**：

| 子群 $H \le V_4$ | $\lvert H \rvert$ | $[L^H : \mathbb{Q}]$ | 中间域 $E = L^H$ | 是否对 $\mathbb{Q}$ 正规 |
| :---: | :---: | :---: | :---: | :---: |
| $V_4$ | $4$ | $1$ | $\mathbb{Q}$ | 是 |
| $\langle \tau \rangle$ | $2$ | $2$ | $\mathbb{Q}(\sqrt{2})$ | 是 |
| $\langle \sigma \rangle$ | $2$ | $2$ | $\mathbb{Q}(\sqrt{3})$ | 是 |
| $\langle \sigma\tau \rangle$ | $2$ | $2$ | $\mathbb{Q}(\sqrt{6})$ | 是 |
| $\{e\}$ | $1$ | $4$ | $\mathbb{Q}(\sqrt{2}, \sqrt{3})$ | 是 |

注：$\sigma\tau(\sqrt{6}) = \sigma\tau(\sqrt{2})\sigma\tau(\sqrt{3}) = (-\sqrt{2})(-\sqrt{3}) = \sqrt{6}$，故确实固定 $\mathbb{Q}(\sqrt{6})$。

### 算例二：三次分裂域 $\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}$ 与对称群 $S_3$

令 $\omega = e^{2\pi i/3} = \frac{-1+i\sqrt{3}}{2}$，满足 $\omega^2 + \omega + 1 = 0$。多项式 $f(x) = x^3 - 2$ 的三个根是 $\sqrt[3]{2}, \omega\sqrt[3]{2}, \omega^2\sqrt[3]{2}$，因此它的分裂域是 $L = \mathbb{Q}(\sqrt[3]{2}, \omega)$。

由于 $[\mathbb{Q}(\sqrt[3]{2}):\mathbb{Q}] = 3$、$[\mathbb{Q}(\omega):\mathbb{Q}] = 2$，且 $\gcd(2,3) = 1$，塔律给出 $[L:\mathbb{Q}] = 6$。伽罗瓦群 $G = \operatorname{Gal}(L/\mathbb{Q})$ 阶数为 $6$，且忠实置换 $f$ 的三个根，故 $G \hookrightarrow S_3$ 必为同构 $G \cong S_3$。

选定两个生成元：

- $r$（3 阶循环）：$r(\sqrt[3]{2}) = \omega\sqrt[3]{2}$，$\;r(\omega) = \omega$；
- $s$（复共轭，2 阶对换）：$s(\sqrt[3]{2}) = \sqrt[3]{2}$，$\;s(\omega) = \omega^2$。

直接验证非交换关系：$srs^{-1}(\sqrt[3]{2}) = s(r(\sqrt[3]{2})) = s(\omega\sqrt[3]{2}) = \omega^2\sqrt[3]{2} = r^2(\sqrt[3]{2})$，且 $srs^{-1}(\omega) = \omega = r^2(\omega)$，故 $srs^{-1} = r^{-1}$。

$S_3$ 共有 **6 个子群**，对应 $L/\mathbb{Q}$ 的 **全部 6 个中间域**：

| 子群 $H \le S_3$ | $\lvert H \rvert$ | $[L^H : \mathbb{Q}]$ | 中间域 $E = L^H$ | 是否正规子群 / 正规扩张 | 商群 $\operatorname{Gal}(E/\mathbb{Q})$ |
| :---: | :---: | :---: | :---: | :---: | :---: |
| $S_3$ | $6$ | $1$ | $\mathbb{Q}$ | 是 | $\{e\}$ |
| $\langle r \rangle = A_3$ | $3$ | $2$ | $\mathbb{Q}(\omega) = \mathbb{Q}(\sqrt{-3})$ | **是** | $\mathbb{Z}/2\mathbb{Z}$ |
| $\langle s \rangle$ | $2$ | $3$ | $\mathbb{Q}(\sqrt[3]{2})$ | **否** | — |
| $\langle rs \rangle$ | $2$ | $3$ | $\mathbb{Q}(\omega^2\sqrt[3]{2})$ | **否** | — |
| $\langle r^2 s \rangle$ | $2$ | $3$ | $\mathbb{Q}(\omega\sqrt[3]{2})$ | **否** | — |
| $\{e\}$ | $1$ | $6$ | $\mathbb{Q}(\sqrt[3]{2}, \omega)$ | 是 | $S_3$ |

校验 $rs$ 固定哪个根：$rs(\omega^2\sqrt[3]{2}) = r(\omega\sqrt[3]{2}) = \omega^2\sqrt[3]{2}$！类似地 $r^2s(\omega\sqrt[3]{2}) = r^2(\omega^2\sqrt[3]{2}) = \omega\sqrt[3]{2}$。这三个 2 阶子群互为共轭，恰好对应 $x^3-2$ 的三个共轭但非正规的三次子域。

### 算例三：分圆域 $\mathbb{Q}(\zeta_n)/\mathbb{Q}$ 与阿贝尔性

设 $\zeta_n = e^{2\pi i / n}$ 是 $n$ 次本原单位根。多项式 $x^n - 1$ 的全部 $n$ 个根都是 $\zeta_n$ 的幂，故 $L = \mathbb{Q}(\zeta_n)$ 是 $x^n - 1$ 的分裂域，也是**分圆多项式** $\Phi_n(x) = \prod_{\gcd(a,n)=1} (x - \zeta_n^a)$ 的分裂域。

经典定理（Gauss 等）证明了 $\Phi_n(x)$ 在 $\mathbb{Q}[x]$ 中不可约（当 $n=p$ 为素数时，作代换 $x = y+1$ 用 Eisenstein 判别法即可秒证：$\Phi_p(y+1) = \frac{(y+1)^p - 1}{y} = y^{p-1} + \binom{p}{1}y^{p-2} + \cdots + p$）。因此

$$[\mathbb{Q}(\zeta_n) : \mathbb{Q}] = \deg \Phi_n = \varphi(n) = \lvert (\mathbb{Z}/n\mathbb{Z})^\times \rvert.$$

任意 $\sigma \in \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q})$ 必须把 $\zeta_n$ 映到另一个 $n$ 次本原单位根 $\zeta_n^a$（其中 $\gcd(a,n)=1$）。这定义了一个单群同态

$$\chi\colon \operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \longrightarrow (\mathbb{Z}/n\mathbb{Z})^\times, \qquad \sigma \longmapsto a \pmod n,$$

因为若 $\sigma(\zeta_n) = \zeta_n^a$ 且 $\tau(\zeta_n) = \zeta_n^b$，则 $(\sigma\tau)(\zeta_n) = \sigma(\zeta_n^b) = \zeta_n^{ab}$。两边阶数均为 $\varphi(n)$，故它必是同构：

$$\boxed{\;\operatorname{Gal}(\mathbb{Q}(\zeta_n)/\mathbb{Q}) \cong (\mathbb{Z}/n\mathbb{Z})^\times.\;}$$

**关键推论：分圆扩张是阿贝尔扩张！** 它的每一个子域 $E \subseteq \mathbb{Q}(\zeta_n)$ 对应的子群都正规，故都是 $\mathbb{Q}$ 上的阿贝尔伽罗瓦扩张。震撼数论的 **Kronecker–Weber 定理**指出逆命题也成立：*$\mathbb{Q}$ 的每一个有限阿贝尔扩张都包含在某个分圆域 $\mathbb{Q}(\zeta_n)$ 中！* 这也是[数论书第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)中 Dirichlet 特征（$(\mathbb{Z}/n\mathbb{Z})^\times$ 的 1 维表示）能统一描述全部 1 维伽罗瓦表示的根源。

---

## 5. 五次方程不可根式解的逻辑纲要

中学学过二次、三次、四次方程都有求根公式，五次方程却没有。伽罗瓦理论用一条极其干净的逻辑链终结了这个问题：

1. **可解群定义**：有限群 $G$ 称为**可解群**（solvable），如果存在正规子群链

$$\{e\} = G_0 \trianglelefteq G_1 \trianglelefteq \cdots \trianglelefteq G_m = G$$

使每个商群 $G_{i+1}/G_i$ 都是阿贝尔群。直观上，可解群能一层层拆解成交换群。例如 $S_2, S_3, S_4$ 都可解（$S_4 \trianglerighteq A_4 \trianglerighteq V_4 \trianglerighteq \{e\}$，商群分别是 $\mathbb{Z}/2, \mathbb{Z}/3, V_4$）。
2. **根式扩张与可解群**：一个数能"用根式表示"，意味着它属于某个从 $K$ 出发反复添入 $n$ 次方根 $\sqrt[n]{a}$ 构成的**根式塔** $K = K_0 \subset K_1 \subset \cdots \subset K_m$。事先添入足够多的单位根后（分圆扩张是阿贝尔的！），每一步添入 $\sqrt[n]{a}$ 都是**循环扩张**（伽罗瓦群为 $\mathbb{Z}/n\mathbb{Z}$ 的子群，必阿贝尔）。由伽罗瓦基本定理，反过来看商群链就给出：**$f(x) \in K[x]$（$\operatorname{char} K = 0$）可用根式求解 $\iff$ 它的分裂域的伽罗瓦群 $\operatorname{Gal}(L/K)$ 是可解群。**
3. **$S_5$ 不可解**：对于 $n \ge 5$，交错群 $A_n$ 是**非阿贝尔单群**（没有非平凡正规子群）。而 $S_n$ 唯一非平凡的真正规子群就是 $A_n$（$S_n/A_n \cong \mathbb{Z}/2$）。所以 $S_n$ 的正规链最多停在 $\{e\} \trianglelefteq A_n \trianglelefteq S_n$，底层的商群 $A_n$ 既非平凡又非阿贝尔，**故 $S_n$（$n \ge 5$）不可解**。
4. **具体不可解的五次方程**：考虑 $f(x) = x^5 - 6x + 3 \in \mathbb{Q}[x]$。
   - 由 Eisenstein 判别法（取素数 $p=3$），$f$ 在 $\mathbb{Q}[x]$ 上不可约，故某个根生成 5 次扩张，从而 $5 \mid \lvert G \rvert$。由 Cauchy 定理，$G \le S_5$ 含有一个 **5-循环**。
   - 求导得 $f'(x) = 5x^4 - 6$，只有两个实零点 $x = \pm(6/5)^{1/4}$，故由 Rolle 定理 $f$ 至多有 $3$ 个实根。计算函数值：$f(-2) = -17 \lt 0$，$f(-1) = 8 \gt 0$，$f(1) = -2 \lt 0$，$f(2) = 23 \gt 0$。由介值定理，$f$ 在 $(-2,-1)$、$(-1,1)$、$(1,2)$ 各有一实根，因此**恰好有 3 个实根和 1 对非实共轭复根**。
   - 复共轭作用在 $f$ 的 5 个根上固定 3 个实根、交换那对复根，故 $G$ 含有一个**对换**。
   - 群论小引理：对素数 $p$，$S_p$ 中任意一个 $p$-循环和一个对换必生成整个 $S_p$。于是 $\operatorname{Gal}(f) \cong S_5$，不可解，因此 **$x^5 - 6x + 3 = 0$ 的根无法用四则运算和根号写出！**

---

## 6. 投射极限、Krull 拓扑与绝对伽罗瓦群

有限伽罗瓦扩张只捕获了某个有限多项式的对称性。现代数论想研究**全部代数数**的对称性，就要把所有有限伽罗瓦数域一口气收进 $\overline{\mathbb{Q}}$，定义**绝对伽罗瓦群**：

$$\boxed{\;G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}) = \operatorname{Aut}(\overline{\mathbb{Q}}/\mathbb{Q}).\;}$$

### 怎么理解一个无穷维扩张的伽罗瓦群？

任意一个代数数 $\alpha \in \overline{\mathbb{Q}}$ 都属于某个有限伽罗瓦扩张 $K/\mathbb{Q}$（取 $\alpha$ 的极小多项式的分裂域即可）。而且对任何两个有限伽罗瓦扩张 $K_1, K_2$，它们的复合 $K_1 K_2$ 仍是有限伽罗瓦扩张。所以 $\overline{\mathbb{Q}}$ 是所有有限伽罗瓦数域的定向并集：$\overline{\mathbb{Q}} = \bigcup_K K$。

相应地，若 $K \subseteq L$ 是两个有限伽罗瓦数域，有限伽罗瓦基本定理给了我们一个自然的**限制满同态**：

$$\pi_{L,K}\colon \operatorname{Gal}(L/\mathbb{Q}) \longrightarrow \operatorname{Gal}(K/\mathbb{Q}), \qquad \sigma \longmapsto \sigma\rvert_K.$$

给定一个 $\sigma \in G_{\mathbb{Q}}$，它就给每个有限伽罗瓦数域 $K$ 指派一个有限对称 $\sigma_K = \sigma\rvert_K \in \operatorname{Gal}(K/\mathbb{Q})$，并且这组指派**彼此相容**：只要 $K \subseteq L$，就有 $\sigma_L\rvert_K = \sigma_K$。反过来，任何满足相容性的一整套 $(\sigma_K)_K$ 也唯一拼出一个 $\overline{\mathbb{Q}}$ 的自同构。这个"所有相容序列组成的群"叫做**投射极限（逆极限，inverse limit）**：

$$\boxed{\;G_{\mathbb{Q}} \cong \varprojlim_{K/\mathbb{Q}\text{ 有限伽罗瓦}} \operatorname{Gal}(K/\mathbb{Q}) = \left\{\,(\sigma_K)_K \in \prod_K \operatorname{Gal}(K/\mathbb{Q}) \;\colon\; \sigma_L\rvert_K = \sigma_K \;\text{ 对所有 } K \subseteq L\,\right\}.\;}$$

### Krull 拓扑与无限伽罗瓦基本定理

给每个有限群 $\operatorname{Gal}(K/\mathbb{Q})$ 赋予离散拓扑，给乘积 $\prod_K \operatorname{Gal}(K/\mathbb{Q})$ 赋予乘积拓扑，再把 $G_{\mathbb{Q}}$ 作为子空间继承拓扑——这就是 **Krull 拓扑**。直觉上，两个自同构 $\sigma, \tau \in G_{\mathbb{Q}}$ "很接近"，意思是它们在某个**很大的**有限伽罗瓦数域 $K$ 上作用完全相同（等价于 $\sigma^{-1}\tau \in \operatorname{Gal}(\overline{\mathbb{Q}}/K)$）。

由 Tychonoff 定理（见[拓扑学第 1 章](../../topology/docs/01-point-set-topology.md)），有限离散空间的任意乘积紧致，而相容条件定义的 $G_{\mathbb{Q}}$ 是其中的闭子集，因此 $G_{\mathbb{Q}}$ 是一个**投射有限群（profinite group）**：**紧致、Hausdorff、完全不连通**的拓扑群。

为什么必须引入这个拓扑？因为在无限伽罗瓦理论里，不再是*所有*子群都对应中间域，而只有 **Krull 闭子群**才和中间域 $\mathbb{Q} \subseteq E \subseteq \overline{\mathbb{Q}}$ 一一对应；而开正规子群恰好对应**有限**伽罗瓦扩张 $K/\mathbb{Q}$！

### 最简单的原型：$\operatorname{Gal}(\overline{\mathbb{F}_p}/\mathbb{F}_p) \cong \widehat{\mathbb{Z}}$

在[第 4 章](./04-finite-fields.md)里我们算过 $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p) \cong \mathbb{Z}/n\mathbb{Z}$，由 Frobenius 自同构 $\mathrm{Frob}_p(x) = x^p$ 生成。若 $n \mid m$，限制映射恰好是自然模同态 $\mathbb{Z}/m\mathbb{Z} \to \mathbb{Z}/n\mathbb{Z}$。取投射极限就得到：

$$\operatorname{Gal}(\overline{\mathbb{F}_p}/\mathbb{F}_p) \cong \varprojlim_n \mathbb{Z}/n\mathbb{Z} = \widehat{\mathbb{Z}}$$

（称为**投射有限整数**；中国剩余定理还给出 $\widehat{\mathbb{Z}} \cong \prod_\ell \mathbb{Z}_\ell$）。$\mathrm{Frob}_p$ 对应 $1 \in \widehat{\mathbb{Z}}$，它生成的循环群 $\mathbb{Z} \subset \widehat{\mathbb{Z}}$ 在 Krull 拓扑下**稠密**，但并不等于全部的 $\widehat{\mathbb{Z}}$——这正是必须区分"子群"和"闭子群"的教科书级例子！

### 绝对伽罗瓦群在朗兰兹纲领里的角色

与干净利落的 $\widehat{\mathbb{Z}}$ 相反，$G_{\mathbb{Q}}$ 的内部结构极其神秘，至今没有人能写出它的全部关系。我们能抓住的元素例子包括：

- **复共轭** $c \in G_{\mathbb{Q}}$（依赖于把 $\overline{\mathbb{Q}}$ 嵌入 $\mathbb{C}$），阶数为 $2$；
- 对每个素数 $p$，一类共轭的 **Frobenius 元** $\mathrm{Frob}_p \in G_{\mathbb{Q}}$，它在模 $p$ 约化下表现得像有限域的 $x \mapsto x^p$。

John Baez 在 *Post-Millennium Problem 1* 中把 $G_{\mathbb{Q}}$ 称为数域的终极对称群：既然直接看透 $G_{\mathbb{Q}}$ 太难，现代数学家仿照研究抽象群的经典绝招——研究它的**线性表示** $\rho\colon G_{\mathbb{Q}} \to \mathrm{GL}_n(\mathbb{C})$（下一章[群表示论基础](./06-group-representations.md)的主角！）。由此构造出的 Artin $L$-函数以及它们与自守表示的对应，正是[数论书第 5 章](../../number-theory/docs/05-galois-representations-artin-l-functions.md)到[第 8 章](../../number-theory/docs/08-cuspidal-automorphic-representations.md)的核心故事。

---

## 7. 小结

- 域自同构 $\sigma \in \operatorname{Aut}(L/K)$ 保持系数在 $K$ 中的多项式方程，因此必然置换它的根。
- Artin 定理证明了 $[L : L^H] = \lvert H \rvert$，这是驱动伽罗瓦理论的引擎。
- 有限扩张 $L/K$ 是伽罗瓦扩张 $\iff$ $\lvert \operatorname{Aut}(L/K) \rvert = [L:K]$ $\iff$ 正规且可分 $\iff$ 可分多项式的分裂域。
- 伽罗瓦基本定理建立中间域 $E$ 与子群 $H$ 的反序双射，正规扩张精确对应正规子群，此时 $\operatorname{Gal}(E/K) \cong G/H$。
- 分圆域 $\mathbb{Q}(\zeta_n)/\mathbb{Q}$ 的伽罗瓦群同构于 $(\mathbb{Z}/n\mathbb{Z})^\times$，是阿贝尔扩张；$\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}$ 的伽罗瓦群是 $S_3$，展示了非正规中间域。
- 五次方程不可根式解源于 $S_5$ 不可解（$A_5$ 是非阿贝尔单群）。
- 绝对伽罗瓦群 $G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q}) \cong \varprojlim_K \operatorname{Gal}(K/\mathbb{Q})$ 带 Krull 拓扑后是紧致、Hausdorff、完全不连通的投射有限群；它的表示论是通向朗兰兹互反律的桥梁。

---

## 自检问题

**1.** 设 $L = \mathbb{Q}(\sqrt{2}, i)$。说明 $L/\mathbb{Q}$ 是伽罗瓦扩张，求 $\operatorname{Gal}(L/\mathbb{Q})$，并列出它的全部中间域。

<details markdown="1"><summary>点击显示答案</summary>

$L$ 是可分多项式 $(x^2-2)(x^2+1)$ 的分裂域，故 $L/\mathbb{Q}$ 是伽罗瓦扩张。因为 $i \notin \mathbb{Q}(\sqrt{2}) \subset \mathbb{R}$，塔律得 $[L:\mathbb{Q}] = 2 \times 2 = 4$。

自同构由 $\sqrt{2} \mapsto \pm\sqrt{2}$ 与 $i \mapsto \pm i$ 决定，记 $\sigma(\sqrt{2})=-\sqrt{2}, \sigma(i)=i$ 与 $\tau(\sqrt{2})=\sqrt{2}, \tau(i)=-i$。所有非单位元阶数为 $2$，故 $\operatorname{Gal}(L/\mathbb{Q}) \cong V_4$。

全部 5 个子群与对应中间域为：

- $V_4 \leftrightarrow \mathbb{Q}$；
- $\langle \tau \rangle \leftrightarrow \mathbb{Q}(\sqrt{2})$；
- $\langle \sigma \rangle \leftrightarrow \mathbb{Q}(i)$；
- $\langle \sigma\tau \rangle \leftrightarrow \mathbb{Q}(i\sqrt{2})$（检验：$\sigma\tau(i\sqrt{2}) = (-i)(-\sqrt{2}) = i\sqrt{2}$）；
- $\{e\} \leftrightarrow \mathbb{Q}(\sqrt{2}, i)$。

因 $V_4$ 阿贝尔，这 5 个中间域全部是 $\mathbb{Q}$ 上的伽罗瓦扩张。

</details>

**2.** 在 $\mathbb{Q}(\sqrt[3]{2}, \omega)/\mathbb{Q}$ 中，若 $r(\sqrt[3]{2}) = \omega\sqrt[3]{2}, r(\omega)=\omega$ 且 $s(\sqrt[3]{2})=\sqrt[3]{2}, s(\omega)=\omega^2$，请检验 $r^2 s$ 确实固定 $\omega\sqrt[3]{2}$，并从群论角度解释为什么 $\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ 不是正规扩张。

<details markdown="1"><summary>点击显示答案</summary>

先算 $s(\omega\sqrt[3]{2}) = \omega^2 \sqrt[3]{2}$。再作用 $r^2$：由 $r(\sqrt[3]{2}) = \omega\sqrt[3]{2}$ 和 $r(\omega)=\omega$ 得 $r^2(\sqrt[3]{2}) = \omega^2\sqrt[3]{2}$，所以

$$r^2 s(\omega\sqrt[3]{2}) = r^2(\omega^2\sqrt[3]{2}) = \omega^2 \cdot \omega^2 \sqrt[3]{2} = \omega^4 \sqrt[3]{2} = \omega\sqrt[3]{2}.$$

由于 $[\mathbb{Q}(\omega\sqrt[3]{2}):\mathbb{Q}] = 3$ 且 $\lvert \langle r^2 s \rangle \rvert = 2$，由伽罗瓦基本定理的阶数对应，固定域恰为 $\mathbb{Q}(\omega\sqrt[3]{2})$。

至于 $\mathbb{Q}(\sqrt[3]{2})$，它对应的子群是 $H = \langle s \rangle = \{e, s\}$。计算共轭：$r s r^{-1} = r (r s) = r^2 s \notin H$（因 $srs^{-1} = r^2 \implies sr^{-1} = r s$），故 $H$ 不是 $S_3$ 的正规子群。由基本定理，$\mathbb{Q}(\sqrt[3]{2})/\mathbb{Q}$ 不是正规扩张。

</details>

**3.** 确定分圆扩张 $\mathbb{Q}(\zeta_8)/\mathbb{Q}$ 的伽罗瓦群结构，并找出它的所有二次子域。

<details markdown="1"><summary>点击显示答案</summary>

由分圆域定理，$\operatorname{Gal}(\mathbb{Q}(\zeta_8)/\mathbb{Q}) \cong (\mathbb{Z}/8\mathbb{Z})^\times = \{1, 3, 5, 7\}$。直接计算平方：$3^2 = 9 \equiv 1$，$5^2 = 25 \equiv 1$，$7^2 = 49 \equiv 1 \pmod 8$，故该群同构于 Klein 四元群 $V_4$。

因此它有 $3$ 个 2 阶子群，对应 $3$ 个二次子域。注意到 $\zeta_8 = \frac{\sqrt{2} + i\sqrt{2}}{2} = e^{i\pi/4}$：

- $\zeta_8 + \zeta_8^{-1} = \zeta_8 + \zeta_8^7 = \sqrt{2}$ 被 $\sigma_7$ 固定 $\implies \mathbb{Q}(\sqrt{2}) = \mathbb{Q}(\zeta_8)^{\langle \sigma_7 \rangle}$；
- $\zeta_8^2 = i$ 被 $\sigma_5$ 固定（因 $5 \cdot 2 \equiv 2 \pmod 8$）$\implies \mathbb{Q}(i) = \mathbb{Q}(\zeta_8)^{\langle \sigma_5 \rangle}$；
- $\zeta_8 - \zeta_8^{-1} = i\sqrt{2}$ 被 $\sigma_3$ 固定（检验：$\sigma_3(\zeta_8 - \zeta_8^7) = \zeta_8^3 - \zeta_8^5 = -\zeta_8^7 + \zeta_8 = \zeta_8 - \zeta_8^7$）$\implies \mathbb{Q}(i\sqrt{2}) = \mathbb{Q}(\zeta_8)^{\langle \sigma_3 \rangle}$。

三个二次子域分别是 $\mathbb{Q}(\sqrt{2})$、$\mathbb{Q}(i)$、$\mathbb{Q}(i\sqrt{2})$（实际上 $\mathbb{Q}(\zeta_8) = \mathbb{Q}(\sqrt{2}, i)$，正是第 1 题的域！）。

</details>

**4.** 证明五次多项式 $g(x) = x^5 - 4x + 2$ 在 $\mathbb{Q}$ 上的伽罗瓦群同构于 $S_5$，因而其根不可用根式表示。

<details markdown="1"><summary>点击显示答案</summary>

1. 用 Eisenstein 判别法取素数 $p = 2$：$2 \nmid 1$，$2 \mid -4$，$2 \mid 2$，且 $4 \nmid 2$，故 $g(x)$ 在 $\mathbb{Q}[x]$ 上不可约。于是 $5 \mid \lvert G \rvert$，由 Cauchy 定理 $G \le S_5$ 含一个 $5$-循环。
2. 求导 $g'(x) = 5x^4 - 4$，仅有两个实零点 $\pm(4/5)^{1/4}$，故由 Rolle 定理 $g$ 至多有 $3$ 个实根。计算 $g(-2) = -22 \lt 0$，$g(-1) = 5 \gt 0$，$g(1) = -1 \lt 0$，$g(2) = 26 \gt 0$，由介值定理 $g$ 在 $(-2,-1)$、$(-1,1)$、$(1,2)$ 各有一实根。故 $g$ **恰好有 $3$ 个实根和 $1$ 对非实共轭复根**。
3. 复共轭限制到 $g$ 的分裂域上是 $G$ 中固定 $3$ 个实根、对换 $2$ 个复根的对换。
4. 由于素数 $5$ 次对称群 $S_5$ 可由任意一个 $5$-循环和一个对换生成，故 $G \cong S_5$。因 $A_5$ 是非阿贝尔单群，$S_5$ 不可解，故 $g(x)=0$ 不可根式求解。

</details>

**5.** 解释为什么在 $\operatorname{Gal}(\overline{\mathbb{F}_p}/\mathbb{F}_p) \cong \widehat{\mathbb{Z}} = \varprojlim_n \mathbb{Z}/n\mathbb{Z}$ 中，由 $\mathrm{Frob}_p$ 生成的普通循环群 $\langle \mathrm{Frob}_p \rangle \cong \mathbb{Z}$ 在 Krull 拓扑下稠密但不是闭子群。这对无限伽罗瓦基本定理意味着什么？

<details markdown="1"><summary>点击显示答案</summary>

1. **稠密性**：Krull 拓扑的一个基本开邻域由指定某个有限层 $\mathbb{Z}/n\mathbb{Z}$ 上的像决定：对任意 $a = (a_n)_n \in \widehat{\mathbb{Z}}$ 和任意正整数 $N$，取 $M = N!$（或直接取任意单个 $n$，注意 $\mathbb{Z}/n\mathbb{Z}$ 上 $\mathrm{Frob}_p$ 的像就是 $1 \bmod n$）。要同时匹配有限个层 $n_1, \dots, n_r$，令 $m = \operatorname{lcm}(n_1, \dots, n_r)$，因为 $a$ 满足相容性，$a_{n_i} \equiv a_m \pmod{n_i}$。选普通整数 $k \in \mathbb{Z}$ 使 $k \equiv a_m \pmod m$，则 $\mathrm{Frob}_p^k$ 在所有 $\mathbb{Z}/n_i\mathbb{Z}$ 上的像都与 $a$ 相同。故每个基本开邻域都碰到 $\langle \mathrm{Frob}_p \rangle$，因此它**稠密**。
2. **不是闭子群**：如果 $\langle \mathrm{Frob}_p \rangle$ 是闭的，结合稠密性就必有 $\mathbb{Z} = \widehat{\mathbb{Z}}$。但 $\mathbb{Z}$ 可数，而 $\widehat{\mathbb{Z}} \cong \prod_\ell \mathbb{Z}_\ell$ 不可数（例如有不可数多个 $\ell$-进整数），矛盾！故 $\langle \mathrm{Frob}_p \rangle$ 不是闭子群。
3. **对基本定理的含义**：$\langle \mathrm{Frob}_p \rangle$ 的固定域与它的闭包 $\widehat{\mathbb{Z}}$ 的固定域完全相同（都是 $\mathbb{F}_p$，因为任何 $x \in \overline{\mathbb{F}_p}$ 都在某个有限域 $\mathbb{F}_{p^n}$ 中，若被 $\mathrm{Frob}_p$ 固定就已在 $\mathbb{F}_p$ 中）。所以不同的子群可能对应同一个中间域——无限伽罗瓦基本定理必须限制在 **Krull 闭子群**上才能保证双射！

</details>

---

## 参考

- Dummit & Foote, *Abstract Algebra*, 第 14 章（Galois Theory，14.1–14.7）。
- Artin, *Algebra*, 第 16 章（Galois Theory）。
- Milne, *Fields and Galois Theory*, 第 3–4 章与第 7 章（Infinite Galois Theory）。
- Serre, *Galois Cohomology*, 第一章 §1（投射有限群与 Krull 拓扑）。
