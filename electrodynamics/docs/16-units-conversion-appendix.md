# 单位制对照：高斯制、SI 制、Heaviside–Lorentz 制与自然单位的完整翻译

> **路线图位置**：电动力学 · 附录 · 第 16 章  
> **前置知识**：电动力学全书任意章节  
> **学习目标**：厘清电磁学四套主流单位制（高斯制、SI 制、Heaviside–Lorentz 制、自然单位 $\hbar=c=1$）背后的物理哲学与构造自由度；掌握各电磁物理量与核心方程在四套体系之间的完整符号替换词典；熟练运用“两步无错翻译法”与基于精细结构常数 $\alpha$ 的量纲体检技巧，彻底杜绝漏乘 $4\pi$、$c$ 或 $\varepsilon_0$；建立与本仓库其余物理书（QFT、量子力学、凝聚态、热统、广义相对论）的精确单位制对齐清单。

---

**单位约定**：本章同时对照**高斯制**（本书主线）、**SI 制**、**Heaviside–Lorentz 制**与**自然单位制**（$\hbar=c=1$）。跨制换算时显式标注下标 $\mathrm{G}$、$\mathrm{SI}$、$\mathrm{HL}$、$\mathrm{nat}$ 以区分同名物理量；涉及四维协变公式时采用本书[第 12 章](12-covariant-electrodynamics.md)与 [QFT 书](../../qft-sm/README.md)统一的 Minkowski 度规号差 $\eta_{\mu\nu}=\mathrm{diag}(+1,-1,-1,-1)$。

## 1. 一句话总结

**电磁学之所以分化出高斯制、SI 制、Heaviside–Lorentz 制与自然单位四套体系，源于理论物理与工程实践在“是否引入第四基本量纲”“把三维球面几何因子 $4\pi$ 放在何处”“是否让 $\mathbf{E}$ 与 $\mathbf{B}$ 在相对论意义下同量纲”以及“是否令 $\hbar=c=1$”这四个记账约定上的不同取舍；所有真实物理观测量以及无量纲的精细结构常数 $\alpha = e_{\mathrm{G}}^2/(\hbar c) = e_{\mathrm{SI}}^2/(4\pi\varepsilon_0\hbar c) = e_{\mathrm{HL}}^2/(4\pi\hbar c) \approx 1/137$ 在四套体系下严格不变，因此跨制翻译不是死记硬背，而是保持力学骨架不变的机械代数替换。**

## 2. 电磁学为何有四套单位制：三个选择与各自的物理哲学

在经典力学中，长度 $L$、质量 $M$、时间 $T$ 三个基本量纲唯一固定了力、能量、动量与作用量。当电磁现象加入舞台时，人们只需对库仑定律、磁力定律及常数约定做出**三项独立的构造选择**（再加一项是否令 $\hbar=c=1$），便衍生出全部主流电磁单位制。

### 2.1 构造电磁单位制的三个自由度

1. **是否引入独立的电学基本量纲？**
   - **力学派（CGS 高斯制、Heaviside–Lorentz 制）**：不引入第四个基本量纲，而是直接把真空库仑定律的比例系数固定为无量纲纯数（高斯制取 $1$，Heaviside–Lorentz 制取 $\frac{1}{4\pi}$）。电荷因此获得派生的力学量纲 $[q]=M^{1/2}L^{3/2}T^{-1}$，真空中不再存在带量纲的“真空介电常数 $\varepsilon_0$”或“真空磁导率 $\mu_0$”——真空本来就空无一物，不应看起来像一种具有两个材料参数的介质。
   - **工程派（SI 制）**：引入独立电流单位安培 $\mathrm{A}$（2019 年新版 SI 改为固定元电荷 $e$ 的精确库仑值），使伏特、安培、欧姆等实用电气单位与日常电路量级贴合。代价是必须引入两个带量纲的换算常数 $\varepsilon_0$ 与 $\mu_0$ 来桥接电学与力学量纲，二者受真空光速约束 $\varepsilon_0\mu_0 = c^{-2}$。

2. **是否“有理化”（$4\pi$ 因子放在哪里）？**
   - 三维空间的立体角总和是 $4\pi$，由 Gauss 散度定理 $\nabla\cdot(\mathbf{r}/r^3)=4\pi\delta^3(\mathbf{r})$ 决定，因子 $4\pi$ **必然**出现在电磁学的某处，不可能同时从所有公式中消失。
   - **非有理化（高斯制）**：令库仑定律 $\mathbf{F}=q_1q_2\hat{\mathbf{r}}/r^2$ 不含 $4\pi$，代价是 $4\pi$ 跑进了 Maxwell 方程（$\nabla\cdot\mathbf{E}=4\pi\rho$）、能量密度（$E^2/(8\pi)$）与场拉氏量（$-\frac{1}{16\pi}F_{\mu\nu}F^{\mu\nu}$）。
   - **有理化（SI 制、Heaviside–Lorentz 制）**：由 Oliver Heaviside 倡导，把 $4\pi$ 从场方程和拉氏量里清走，放回球对称点源公式（库仑定律的 $1/(4\pi r^2)$，恰对应半径 $r$ 球面的面积 $4\pi r^2$）。在场论与微扰计算中，拉氏量里没有 $4\pi$ 会极大简化传播子与费曼规则。

3. **电场 $\mathbf{E}$ 与磁场 $\mathbf{B}$ 是否同量纲（相对论对称性）？**
   - **相对论对称派（高斯制、Heaviside–Lorentz 制）**：洛伦兹力写作 $\mathbf{F}=q(\mathbf{E}+\frac{\mathbf{v}}{c}\times\mathbf{B})$，从而 $[\mathbf{E}]=[\mathbf{B}]$、$[\phi]=[\mathbf{A}]$、$[\mathbf{D}]=[\mathbf{H}]$、$[\mathbf{P}]=[\mathbf{M}]$。真空平面波中 $\lvert\mathbf{E}\rvert=\lvert\mathbf{B}\rvert$，场强张量 $F^{\mu\nu}$ 的全部六个独立分量同量纲，Lorentz 变换与电磁对偶一目了然，光速 $c$ 只在时间导数 $\frac{1}{c}\partial_t$ 与无量纲速度 $\mathbf{v}/c$ 处出现。
   - **非对称派（SI 制）**：洛伦兹力写作 $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$，于是 $[\mathbf{E}]=c[\mathbf{B}]$。在相对论协变表述中，不得不把 $E_i/c$ 与 $B_i$ 混装进同一个张量 $F_{\mu\nu}$，且真空能量密度写作不对称的 $\frac{1}{2}(\varepsilon_0 E^2 + B^2/\mu_0)$。

### 2.2 四套体系的物理哲学与自然单位下的质量量纲

| 单位制 | 第四基本量纲 | 有理化（场方程无 $4\pi$） | $[\mathbf{E}]=[\mathbf{B}]$ | 典型适用领域 |
| :--- | :--- | :--- | :--- | :--- |
| **高斯制（CGS-Gaussian）** | 无 | 否（$4\pi$ 在场方程） | 是 | 经典电动力学、天体物理、等离子体、多体凝聚态 |
| **SI 制（MKSA）** | 有（$\mathrm{A}$ / $\mathrm{C}$） | 是（$4\pi$ 在库仑定律） | 否（$[E]=c[B]$） | 实验测量、工程电路、本科量子力学与输运/超导 |
| **Heaviside–Lorentz 制** | 无 | 是（$4\pi$ 在库仑定律） | 是 | 经典相对论场论、粒子物理过渡阶段 |
| **自然单位（HL + $\hbar=c=1$）** | 无（全化为质量幂） | 是（$\varepsilon_0=\mu_0=1$） | 是 | 量子场论（QED、标准模型）、高能物理 |

**为什么 QFT 几乎统一选用“Heaviside–Lorentz + 自然单位（$\hbar=c=1$）”？** 因为同时满足三条终极简洁性：（1）$\hbar=c=1$ 消去了所有动力学尺度换算常数，使 $[L]=[T]=M^{-1}$、$[E]=[p]=M^1$；（2）Heaviside–Lorentz 有理化使自由光子拉氏量成为标准正则归一化形式 $\mathcal{L}=-\frac{1}{4}F_{\mu\nu}F^{\mu\nu}-J^\mu A_\mu$，没有任何多余的 $4\pi$ 或 $\mu_0$；（3）电荷 $e$ 变成纯无量纲耦合常数 $e_{\mathrm{nat}}=\sqrt{4\pi\alpha}\approx 0.3028$，费曼图顶点直接读出 $-ie\gamma^\mu$。

在自然单位（HL + $\hbar=c=1$）下，由作用量 $S=\int\mathrm{d}^4x\,\mathcal{L}$ 无量纲（$[\mathrm{d}^4x]=M^{-4}\implies[\mathcal{L}]=M^4$）与 $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$（$[\partial_\mu]=M^1$），立得全部电磁量的**质量量纲**（工程量纲）：

$$\boxed{[q] = [e] = M^0, \quad [A_\mu] = [\phi] = [\mathbf{A}] = M^1, \quad [F_{\mu\nu}] = [\mathbf{E}] = [\mathbf{B}] = M^2, \quad [J^\mu] = [\rho] = M^3, \quad [\mathcal{L}] = [u] = M^4.}$$

记住这串递增整数 $0, 1, 2, 3, 4$，即可在 QFT 计算中瞬间检查任何相互作用项的量纲合法性（例如 $[J^\mu A_\mu]=M^3\cdot M^1=M^4$）。

## 3. 四套单位制的完整翻译词典

在查阅词典前，必须严格区分两件不同的事：

- **解析公式翻译（符号替换）**：把一条代数方程从高斯制改写为 SI 制或 Heaviside–Lorentz 制。此时把所有**纯力学与时空量**（$m, \mathbf{r}, t, \mathbf{v}, \mathbf{a}, \mathbf{F}, U, P, \mathbf{S}, \hbar, c, \nabla, \partial_t$）视为物理不变量保持不动，仅对电磁量作等价符号替换。下表即为此用。
- **具体数值换算（CGS $\leftrightarrow$ MKS）**：把实验测得的数值从高斯制单位（如高斯 $\mathrm{G}$、静库 $\mathrm{statC}$）换成 SI 单位（如特斯拉 $\mathrm{T}$、库仑 $\mathrm{C}$）。除了电磁定义外，还须计入力学单位的十进制比例（$1\ \mathrm{m}=10^2\ \mathrm{cm}$、$1\ \mathrm{kg}=10^3\ \mathrm{g}$、$1\ \mathrm{N}=10^5\ \mathrm{dyn}$、$1\ \mathrm{J}=10^7\ \mathrm{erg}$）。

### 3.1 完整符号替换词典（公式翻译用）

表中每一行给出**同一物理状态下**，高斯制符号 $X_{\mathrm{G}}$ 用 SI 制量、Heaviside–Lorentz 制（保留 $c$）量表示的精确等价式，以及自然单位（HL + $\hbar=c=1$）下的记法（即在 HL 列中进一步令 $\hbar=c=1$）。换算依赖真空恒等式 $\varepsilon_0\mu_0 c^2 = 1$（从而 $c\sqrt{4\pi\varepsilon_0} = \sqrt{4\pi/\mu_0}$）。

| 物理量 | 高斯制（$X_{\mathrm{G}}$） | 用 SI 制量表示 | 用 HL 制量表示（保留 $c$） | 自然单位（HL, $\hbar=c=1$） |
| :--- | :--- | :--- | :--- | :--- |
| 电荷、电荷密度 | $q_{\mathrm{G}},\ \rho_{\mathrm{G}}$ | $\dfrac{q_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}},\ \dfrac{\rho_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}$ | $\dfrac{q_{\mathrm{HL}}}{\sqrt{4\pi}},\ \dfrac{\rho_{\mathrm{HL}}}{\sqrt{4\pi}}$ | $q,\ \rho$（$[q]=M^0$） |
| 电流、电流密度 | $I_{\mathrm{G}},\ \mathbf{J}_{\mathrm{G}}$ | $\dfrac{I_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}},\ \dfrac{\mathbf{J}_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}$ | $\dfrac{I_{\mathrm{HL}}}{\sqrt{4\pi}},\ \dfrac{\mathbf{J}_{\mathrm{HL}}}{\sqrt{4\pi}}$ | $I,\ \mathbf{J}$ |
| 电偶极矩、极化强度 | $\mathbf{p}_{\mathrm{G}},\ \mathbf{P}_{\mathrm{G}}$ | $\dfrac{\mathbf{p}_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}},\ \dfrac{\mathbf{P}_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}$ | $\dfrac{\mathbf{p}_{\mathrm{HL}}}{\sqrt{4\pi}},\ \dfrac{\mathbf{P}_{\mathrm{HL}}}{\sqrt{4\pi}}$ | $\mathbf{p},\ \mathbf{P}$ |
| 电场强度 | $\mathbf{E}_{\mathrm{G}}$ | $\sqrt{4\pi\varepsilon_0}\,\mathbf{E}_{\mathrm{SI}}$ | $\sqrt{4\pi}\,\mathbf{E}_{\mathrm{HL}}$ | $\mathbf{E}$（$[\mathbf{E}]=M^2$） |
| 静电势 | $\phi_{\mathrm{G}}$ | $\sqrt{4\pi\varepsilon_0}\,\phi_{\mathrm{SI}}$ | $\sqrt{4\pi}\,\phi_{\mathrm{HL}}$ | $\phi$（$[\phi]=M^1$） |
| 电位移矢量 | $\mathbf{D}_{\mathrm{G}}$ | $\sqrt{\dfrac{4\pi}{\varepsilon_0}}\,\mathbf{D}_{\mathrm{SI}}$ | $\sqrt{4\pi}\,\mathbf{D}_{\mathrm{HL}}$ | $\mathbf{D}$ |
| 磁感应强度 | $\mathbf{B}_{\mathrm{G}}$ | $\sqrt{\dfrac{4\pi}{\mu_0}}\,\mathbf{B}_{\mathrm{SI}} = c\sqrt{4\pi\varepsilon_0}\,\mathbf{B}_{\mathrm{SI}}$ | $\sqrt{4\pi}\,\mathbf{B}_{\mathrm{HL}}$ | $\mathbf{B}$（$[\mathbf{B}]=M^2$） |
| 磁矢势 | $\mathbf{A}_{\mathrm{G}}$ | $\sqrt{\dfrac{4\pi}{\mu_0}}\,\mathbf{A}_{\mathrm{SI}} = c\sqrt{4\pi\varepsilon_0}\,\mathbf{A}_{\mathrm{SI}}$ | $\sqrt{4\pi}\,\mathbf{A}_{\mathrm{HL}}$ | $\mathbf{A}$（$[\mathbf{A}]=M^1$） |
| 磁通量 | $\Phi_{B,\mathrm{G}}$ | $\sqrt{\dfrac{4\pi}{\mu_0}}\,\Phi_{B,\mathrm{SI}} = c\sqrt{4\pi\varepsilon_0}\,\Phi_{B,\mathrm{SI}}$ | $\sqrt{4\pi}\,\Phi_{B,\mathrm{HL}}$ | $\Phi_B$（$[\Phi_B]=M^0$） |
| 辅助磁场 | $\mathbf{H}_{\mathrm{G}}$ | $\sqrt{4\pi\mu_0}\,\mathbf{H}_{\mathrm{SI}}$ | $\sqrt{4\pi}\,\mathbf{H}_{\mathrm{HL}}$ | $\mathbf{H}$ |
| 磁偶极矩、磁化强度 | $\mathbf{m}_{\mathrm{G}},\ \mathbf{M}_{\mathrm{G}}$ | $\sqrt{\dfrac{\mu_0}{4\pi}}\,\mathbf{m}_{\mathrm{SI}},\ \sqrt{\dfrac{\mu_0}{4\pi}}\,\mathbf{M}_{\mathrm{SI}}$ | $\dfrac{\mathbf{m}_{\mathrm{HL}}}{\sqrt{4\pi}},\ \dfrac{\mathbf{M}_{\mathrm{HL}}}{\sqrt{4\pi}}$ | $\mathbf{m},\ \mathbf{M}$ |
| 介电常数、磁导率 | $\varepsilon_{\mathrm{G}},\ \mu_{\mathrm{G}}$ | $\dfrac{\varepsilon_{\mathrm{SI}}}{\varepsilon_0}=\varepsilon_r,\ \dfrac{\mu_{\mathrm{SI}}}{\mu_0}=\mu_r$ | $\varepsilon_{\mathrm{HL}}=\varepsilon_r,\ \mu_{\mathrm{HL}}=\mu_r$ | $\varepsilon_r,\ \mu_r$（无量纲） |
| 电极化率、磁化率 | $\chi_{e,\mathrm{G}},\ \chi_{m,\mathrm{G}}$ | $\dfrac{\chi_{e,\mathrm{SI}}}{4\pi},\ \dfrac{\chi_{m,\mathrm{SI}}}{4\pi}$ | $\dfrac{\chi_{e,\mathrm{HL}}}{4\pi},\ \dfrac{\chi_{m,\mathrm{HL}}}{4\pi}$ | $\chi_e,\ \chi_m$ |
| 电导率、电容 | $\sigma_{\mathrm{G}},\ C_{\mathrm{G}}$ | $\dfrac{\sigma_{\mathrm{SI}}}{4\pi\varepsilon_0},\ \dfrac{C_{\mathrm{SI}}}{4\pi\varepsilon_0}$ | $\dfrac{\sigma_{\mathrm{HL}}}{4\pi},\ \dfrac{C_{\mathrm{HL}}}{4\pi}$ | $\sigma,\ C$ |
| 四维流 | $J^\mu_{\mathrm{G}}=(c\rho_{\mathrm{G}},\mathbf{J}_{\mathrm{G}})$ | $\dfrac{J^\mu_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}$，$J^\mu_{\mathrm{SI}}=(c\rho_{\mathrm{SI}},\mathbf{J}_{\mathrm{SI}})$ | $\dfrac{J^\mu_{\mathrm{HL}}}{\sqrt{4\pi}}$ | $J^\mu=(\rho,\mathbf{J})$ |
| 四维势 | $A^\mu_{\mathrm{G}}=(\phi_{\mathrm{G}},\mathbf{A}_{\mathrm{G}})$ | $\sqrt{\dfrac{4\pi}{\mu_0}}\,A^\mu_{\mathrm{SI}}$，$A^\mu_{\mathrm{SI}}=(\phi_{\mathrm{SI}}/c,\mathbf{A}_{\mathrm{SI}})$ | $\sqrt{4\pi}\,A^\mu_{\mathrm{HL}}$ | $A^\mu=(\phi,\mathbf{A})$ |
| 场强张量 | $F_{\mu\nu,\mathrm{G}}$ | $\sqrt{\dfrac{4\pi}{\mu_0}}\,F_{\mu\nu,\mathrm{SI}}$（$F_{0i,\mathrm{SI}}=E_{i,\mathrm{SI}}/c$） | $\sqrt{4\pi}\,F_{\mu\nu,\mathrm{HL}}$ | $F_{\mu\nu}=\partial_\mu A_\nu-\partial_\nu A_\mu$ |

**三族极简记忆法**：上表看似十几行，其实只有**三个核心因子**——只要记住物理量归属哪一族，全表瞬间复原：

1. **高斯制 $\leftrightarrow$ Heaviside–Lorentz 制**：绝不出现 $\varepsilon_0,\mu_0,c$，纯粹是 $\sqrt{4\pi}$ 的重新分配——所有**源量**（$q,\rho,I,\mathbf{J},\mathbf{P},\mathbf{M}$）除以 $\sqrt{4\pi}$，所有**场与势**（$\mathbf{E},\mathbf{B},\mathbf{D},\mathbf{H},\phi,\mathbf{A},F_{\mu\nu}$）乘以 $\sqrt{4\pi}$；乘积 $q\mathbf{E}$、$J_\mu A^\mu$、$\mathbf{p}\cdot\mathbf{E}$、$\mathbf{m}\cdot\mathbf{B}$ 保持严格不变。
2. **高斯制 $\leftrightarrow$ SI 制**：在 $\sqrt{4\pi}$ 之外再按物理类型乘入 $\varepsilon_0$ 或 $\mu_0$——**电源族**除以 $\sqrt{4\pi\varepsilon_0}$，**电场族**（$\mathbf{E},\phi$）乘 $\sqrt{4\pi\varepsilon_0}$，**磁场族**（$\mathbf{B},\mathbf{A},\Phi_B,F_{\mu\nu}$）乘 $\sqrt{4\pi/\mu_0}=c\sqrt{4\pi\varepsilon_0}$；介质辅助场由能量密度 $\frac{1}{8\pi}\mathbf{E}_{\mathrm{G}}\cdot\mathbf{D}_{\mathrm{G}}=\frac{1}{2}\mathbf{E}_{\mathrm{SI}}\cdot\mathbf{D}_{\mathrm{SI}}$ 与 $\frac{1}{8\pi}\mathbf{B}_{\mathrm{G}}\cdot\mathbf{H}_{\mathrm{G}}=\frac{1}{2}\mathbf{B}_{\mathrm{SI}}\cdot\mathbf{H}_{\mathrm{SI}}$ 一秒反推出 $\mathbf{D}_{\mathrm{G}}=\sqrt{4\pi/\varepsilon_0}\,\mathbf{D}_{\mathrm{SI}}$ 与 $\mathbf{H}_{\mathrm{G}}=\sqrt{4\pi\mu_0}\,\mathbf{H}_{\mathrm{SI}}$。
3. **介质极化率陷阱**：高斯制中 $\varepsilon_{\mathrm{G}}=1+4\pi\chi_{e,\mathrm{G}}$、$\mu_{\mathrm{G}}=1+4\pi\chi_{m,\mathrm{G}}$，而 SI 制中 $\varepsilon_r=1+\chi_{e,\mathrm{SI}}$、$\mu_r=1+\chi_{m,\mathrm{SI}}$，因此无量纲极化率与磁化率相差整整一个因子 $4\pi$：$\chi_{\mathrm{SI}}=4\pi\chi_{\mathrm{G}}$。阅读凝聚态磁性与超导文献时务必先核对 $\chi_m$ 属于哪一套单位制。

### 3.2 常用实验数值换算速查

做数值估算时（取 $c=2.997\,924\,58\times 10^8\ \mathrm{m/s}\approx 3\times 10^8\ \mathrm{m/s}$，记数值因子 $\tilde{c}=2.9979\times 10^{10}$ 为 $c$ 在 $\mathrm{cm/s}$ 下的纯数值），最常用的五组换算为：

- **磁场**：$1\ \mathrm{T} = 10^4\ \mathrm{G}$（高斯）——核磁共振、量子霍尔与天体物理中最常见（地磁场 $\sim 0.5\ \mathrm{G}=5\times 10^{-5}\ \mathrm{T}$）；
- **辅助磁场**：$1\ \mathrm{A/m} = 4\pi\times 10^{-3}\ \mathrm{Oe}$（奥斯特），真空中 $1\ \mathrm{Oe}$ 对应 $1\ \mathrm{G}$；
- **电荷**：$1\ \mathrm{C} = (\tilde{c}/10)\ \mathrm{statC} \approx 2.9979\times 10^9\ \mathrm{esu}$，元电荷 $e_{\mathrm{SI}}\approx 1.602\times 10^{-19}\ \mathrm{C} \leftrightarrow e_{\mathrm{G}}\approx 4.803\times 10^{-10}\ \mathrm{esu}$；
- **电势**：$1\ \mathrm{statV} \approx 299.79\ \mathrm{V}$（即 $1\ \mathrm{V}\approx \frac{1}{300}\ \mathrm{statV}$）；
- **电场**：$1\ \mathrm{statV/cm} \approx 2.9979\times 10^4\ \mathrm{V/m}$（约 $3\times 10^4\ \mathrm{V/m}$）。

## 4. 核心公式逐行对照表

将第 3 节词典逐条代入经典电动力学与相对论场论的核心方程，得到四套单位制的完整逐行对照。阅读表格时可横向体会每项系数的“守恒流转”：

| 物理定律 / 物理量 | 高斯制（本书主线） | SI 制 | Heaviside–Lorentz 制（保留 $c$） | 自然单位（HL, $\hbar=c=1$） |
| :--- | :--- | :--- | :--- | :--- |
| **库仑定律** | $\mathbf{F}=\dfrac{q_1q_2}{r^2}\hat{\mathbf{r}}$ | $\mathbf{F}=\dfrac{1}{4\pi\varepsilon_0}\dfrac{q_1q_2}{r^2}\hat{\mathbf{r}}$ | $\mathbf{F}=\dfrac{q_1q_2}{4\pi r^2}\hat{\mathbf{r}}$ | $\mathbf{F}=\dfrac{q_1q_2}{4\pi r^2}\hat{\mathbf{r}}$ |
| **Gauss 定律（电）** | $\nabla\cdot\mathbf{E}=4\pi\rho$ | $\nabla\cdot\mathbf{E}=\dfrac{\rho}{\varepsilon_0}$ | $\nabla\cdot\mathbf{E}=\rho$ | $\nabla\cdot\mathbf{E}=\rho$ |
| **Gauss 定律（磁）** | $\nabla\cdot\mathbf{B}=0$ | $\nabla\cdot\mathbf{B}=0$ | $\nabla\cdot\mathbf{B}=0$ | $\nabla\cdot\mathbf{B}=0$ |
| **Faraday 定律** | $\nabla\times\mathbf{E}+\dfrac{1}{c}\partial_t\mathbf{B}=\mathbf{0}$ | $\nabla\times\mathbf{E}+\partial_t\mathbf{B}=\mathbf{0}$ | $\nabla\times\mathbf{E}+\dfrac{1}{c}\partial_t\mathbf{B}=\mathbf{0}$ | $\nabla\times\mathbf{E}+\partial_t\mathbf{B}=\mathbf{0}$ |
| **Ampère–Maxwell** | $\nabla\times\mathbf{B}-\dfrac{1}{c}\partial_t\mathbf{E}=\dfrac{4\pi}{c}\mathbf{J}$ | $\nabla\times\mathbf{B}-\mu_0\varepsilon_0\partial_t\mathbf{E}=\mu_0\mathbf{J}$ | $\nabla\times\mathbf{B}-\dfrac{1}{c}\partial_t\mathbf{E}=\dfrac{1}{c}\mathbf{J}$ | $\nabla\times\mathbf{B}-\partial_t\mathbf{E}=\mathbf{J}$ |
| **介质本构定义** | $\mathbf{D}=\mathbf{E}+4\pi\mathbf{P}$，$\mathbf{H}=\mathbf{B}-4\pi\mathbf{M}$ | $\mathbf{D}=\varepsilon_0\mathbf{E}+\mathbf{P}$，$\mathbf{H}=\dfrac{\mathbf{B}}{\mu_0}-\mathbf{M}$ | $\mathbf{D}=\mathbf{E}+\mathbf{P}$，$\mathbf{H}=\mathbf{B}-\mathbf{M}$ | $\mathbf{D}=\mathbf{E}+\mathbf{P}$，$\mathbf{H}=\mathbf{B}-\mathbf{M}$ |
| **宏观有源方程** | $\nabla\cdot\mathbf{D}=4\pi\rho_f$；$\nabla\times\mathbf{H}-\dfrac{1}{c}\partial_t\mathbf{D}=\dfrac{4\pi}{c}\mathbf{J}_f$ | $\nabla\cdot\mathbf{D}=\rho_f$；$\nabla\times\mathbf{H}-\partial_t\mathbf{D}=\mathbf{J}_f$ | $\nabla\cdot\mathbf{D}=\rho_f$；$\nabla\times\mathbf{H}-\dfrac{1}{c}\partial_t\mathbf{D}=\dfrac{1}{c}\mathbf{J}_f$ | $\nabla\cdot\mathbf{D}=\rho_f$；$\nabla\times\mathbf{H}-\partial_t\mathbf{D}=\mathbf{J}_f$ |
| **洛伦兹力** | $\mathbf{F}=q\left(\mathbf{E}+\dfrac{\mathbf{v}}{c}\times\mathbf{B}\right)$ | $\mathbf{F}=q\left(\mathbf{E}+\mathbf{v}\times\mathbf{B}\right)$ | $\mathbf{F}=q\left(\mathbf{E}+\dfrac{\mathbf{v}}{c}\times\mathbf{B}\right)$ | $\mathbf{F}=q\left(\mathbf{E}+\mathbf{v}\times\mathbf{B}\right)$ |
| **势与场的关系** | $\mathbf{E}=-\nabla\phi-\dfrac{1}{c}\partial_t\mathbf{A}$，$\mathbf{B}=\nabla\times\mathbf{A}$ | $\mathbf{E}=-\nabla\phi-\partial_t\mathbf{A}$，$\mathbf{B}=\nabla\times\mathbf{A}$ | $\mathbf{E}=-\nabla\phi-\dfrac{1}{c}\partial_t\mathbf{A}$，$\mathbf{B}=\nabla\times\mathbf{A}$ | $\mathbf{E}=-\nabla\phi-\partial_t\mathbf{A}$，$\mathbf{B}=\nabla\times\mathbf{A}$ |
| **最小耦合机械动量** | $\boldsymbol{\Pi}=\mathbf{p}-\dfrac{q}{c}\mathbf{A}$ | $\boldsymbol{\Pi}=\mathbf{p}-q\mathbf{A}$ | $\boldsymbol{\Pi}=\mathbf{p}-\dfrac{q}{c}\mathbf{A}$ | $\boldsymbol{\Pi}=\mathbf{p}-q\mathbf{A}$ |
| **电磁能量密度 $u$** | $\dfrac{1}{8\pi}\left(E^2+B^2\right)$ | $\dfrac{1}{2}\left(\varepsilon_0 E^2+\dfrac{1}{\mu_0}B^2\right)$ | $\dfrac{1}{2}\left(E^2+B^2\right)$ | $\dfrac{1}{2}\left(E^2+B^2\right)$ |
| **Poynting 矢量 $\mathbf{S}$** | $\dfrac{c}{4\pi}\mathbf{E}\times\mathbf{B}$ | $\dfrac{1}{\mu_0}\mathbf{E}\times\mathbf{B}$ | $c\,\mathbf{E}\times\mathbf{B}$ | $\mathbf{E}\times\mathbf{B}$ |
| **Larmor 辐射功率** | $P=\dfrac{2q^2 a^2}{3c^3}$ | $P=\dfrac{q^2 a^2}{6\pi\varepsilon_0 c^3}=\dfrac{\mu_0 q^2 a^2}{6\pi c}$ | $P=\dfrac{q^2 a^2}{6\pi c^3}$ | $P=\dfrac{q^2 a^2}{6\pi}$ |
| **协变含源方程** | $\partial_\mu F^{\mu\nu}=\dfrac{4\pi}{c}J^\nu$ | $\partial_\mu F^{\mu\nu}=\mu_0 J^\nu$ | $\partial_\mu F^{\mu\nu}=\dfrac{1}{c}J^\nu$ | $\partial_\mu F^{\mu\nu}=J^\nu$ |
| **电磁场拉氏量密度** | $-\dfrac{1}{16\pi}F_{\mu\nu}F^{\mu\nu}-\dfrac{1}{c}J_\mu A^\mu$ | $-\dfrac{1}{4\mu_0}F_{\mu\nu}F^{\mu\nu}-J_\mu A^\mu$ | $-\dfrac{1}{4}F_{\mu\nu}F^{\mu\nu}-\dfrac{1}{c}J_\mu A^\mu$ | $-\dfrac{1}{4}F_{\mu\nu}F^{\mu\nu}-J_\mu A^\mu$ |
| **精细结构常数 $\alpha$** | $\alpha=\dfrac{e^2}{\hbar c}$ | $\alpha=\dfrac{e^2}{4\pi\varepsilon_0\hbar c}$ | $\alpha=\dfrac{e^2}{4\pi\hbar c}$ | $\alpha=\dfrac{e^2}{4\pi}$ |
| **Bohr 半径 $a_0$** | $a_0=\dfrac{\hbar^2}{m_e e^2}$ | $a_0=\dfrac{4\pi\varepsilon_0\hbar^2}{m_e e^2}$ | $a_0=\dfrac{4\pi\hbar^2}{m_e e^2}$ | $a_0=\dfrac{4\pi}{m_e e^2}=\dfrac{1}{\alpha m_e}$ |
| **回旋频率 / 磁通量子** | $\omega_c=\dfrac{eB}{mc}$，$\Phi_0=\dfrac{hc}{e}$ | $\omega_c=\dfrac{eB}{m}$，$\Phi_0=\dfrac{h}{e}$ | $\omega_c=\dfrac{eB}{mc}$，$\Phi_0=\dfrac{hc}{e}$ | $\omega_c=\dfrac{eB}{m}$，$\Phi_0=\dfrac{2\pi}{e}$ |

## 5. 两步无错翻译法与量纲快速体检技巧

背表容易记混，真正可靠的是掌握**无错操作流程**和**事后体检工具**。

### 5.1 两步无错翻译法（以高斯制 $\to$ SI 制为例）

面对任何高斯制公式，严格执行以下两步，绝不会错漏任何因子：

- **第一步（按词典逐项替换电磁量，机械与时空量原封不动）**：保留 $m, \mathbf{r}, t, \mathbf{v}, \mathbf{a}, \mathbf{F}, U, P, \hbar, c, \nabla, \partial_t$，把所有电磁量按第 3.1 节词典替换成对应的 SI 表达式。
- **第二步（用 $\varepsilon_0\mu_0 c^2 = 1$ 合并化简）**：利用 $c\sqrt{\varepsilon_0\mu_0}=1$、$c\sqrt{\varepsilon_0/\mu_0}=1/\mu_0$、$\frac{1}{c}\sqrt{\mu_0/\varepsilon_0}=\mu_0$，把多余的 $c$ 与根号消干净，使式子回归标准 SI 写法。

**实战示范 1（Ampère–Maxwell 方程）**：从高斯制 $\nabla\times\mathbf{B}_{\mathrm{G}} - \frac{1}{c}\partial_t\mathbf{E}_{\mathrm{G}} = \frac{4\pi}{c}\mathbf{J}_{\mathrm{G}}$ 出发。

- 第一步替换：
  $$\sqrt{\frac{4\pi}{\mu_0}}\,\nabla\times\mathbf{B}_{\mathrm{SI}} - \frac{1}{c}\sqrt{4\pi\varepsilon_0}\,\partial_t\mathbf{E}_{\mathrm{SI}} = \frac{4\pi}{c}\frac{\mathbf{J}_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}.$$
- 第二步两边同除以 $\sqrt{4\pi/\mu_0}$，并代入 $\varepsilon_0\mu_0 = 1/c^2$：
  $$\nabla\times\mathbf{B}_{\mathrm{SI}} - \frac{\sqrt{\mu_0\varepsilon_0}}{c}\,\partial_t\mathbf{E}_{\mathrm{SI}} = \frac{1}{c}\sqrt{\frac{\mu_0}{\varepsilon_0}}\,\mathbf{J}_{\mathrm{SI}} \implies \nabla\times\mathbf{B}_{\mathrm{SI}} - \mu_0\varepsilon_0\,\partial_t\mathbf{E}_{\mathrm{SI}} = \mu_0\mathbf{J}_{\mathrm{SI}}.$$

**实战示范 2（磁长度 $\ell_B$）**：高斯制下电子在均匀磁场中的磁长度为 $\ell_B = \sqrt{\frac{\hbar c}{e_{\mathrm{G}} B_{\mathrm{G}}}}$。

- 第一步替换 $e_{\mathrm{G}}=e_{\mathrm{SI}}/\sqrt{4\pi\varepsilon_0}$、$B_{\mathrm{G}}=c\sqrt{4\pi\varepsilon_0}\,B_{\mathrm{SI}}$：
  $$e_{\mathrm{G}} B_{\mathrm{G}} = \frac{e_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}\cdot c\sqrt{4\pi\varepsilon_0}\,B_{\mathrm{SI}} = c\,e_{\mathrm{SI}} B_{\mathrm{SI}}.$$
- 第二步约去分子分母的 $c$：$\ell_B = \sqrt{\frac{\hbar}{e_{\mathrm{SI}} B_{\mathrm{SI}}}}$，与[量子力学书第 11 篇](../../quantum-mechanics/docs/11-particle-in-em-field.md)完全吻合！

**避坑警示：不要盲用“令 $4\pi\varepsilon_0=1$”的伪口诀！** 不少速查手册声称“从 SI 转高斯只需令 $\varepsilon_0\to\frac{1}{4\pi}$、$\mu_0\to\frac{4\pi}{c^2}$”。这条伪口诀**仅对消去了场量的纯荷/流力学公式（如库仑力、Larmor 功率、玻尔半径）碰巧成立**；一旦公式里显式含有 $\mathbf{B},\mathbf{A},\mathbf{D},\mathbf{H}$，伪口诀立刻翻车——例如对 SI 洛伦兹力 $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$，式子中根本没有 $\varepsilon_0$ 和 $\mu_0$，伪口诀完全变不出高斯制里的 $1/c$！反向翻译（SI $\to$ 高斯）同样必须使用词典的逆替换（$q_{\mathrm{SI}}\to\sqrt{4\pi\varepsilon_0}\,q_{\mathrm{G}}$、$\mathbf{E}_{\mathrm{SI}}\to\mathbf{E}_{\mathrm{G}}/\sqrt{4\pi\varepsilon_0}$、$\mathbf{B}_{\mathrm{SI}}\to\sqrt{\mu_0/(4\pi)}\,\mathbf{B}_{\mathrm{G}}$），随后 $\varepsilon_0$ 与 $\mu_0$ 必在 $\varepsilon_0\mu_0 c^2=1$ 下自动彻底消尽——**消不尽就说明原式有错或某一项漏了替换**，这本身就是一道极强的自检机制！

### 5.2 $\alpha$-锚定体检法：一秒识破漏掉的 $4\pi$ 与 $c$

任何电磁或量子电动力学公式，只要牵涉元电荷 $e$（或点电荷 $q$），都可以用**精细结构常数 $\alpha$** 作为所有单位制共享的绝对锚点。因为

$$\boxed{\alpha \equiv \frac{e_{\mathrm{G}}^2}{\hbar c} = \frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0\hbar c} = \frac{e_{\mathrm{HL}}^2}{4\pi\hbar c} = \frac{e_{\mathrm{nat}}^2}{4\pi} \approx \frac{1}{137.036}}$$

是一个与单位制完全无关的无量纲自然常数，故电荷平方必然通过如下**跨制不变量组合**进入一切物理量：

$$\boxed{e_{\mathrm{G}}^2 \;\longleftrightarrow\; \frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0} \;\longleftrightarrow\; \frac{e_{\mathrm{HL}}^2}{4\pi} \;=\; \alpha\hbar c \qquad (\text{量纲恒为 } [\text{能量}]\times[\text{长度}] = M L^3 T^{-2}).}$$

体检操作极为迅速：把待检公式里的 $e^2$ 打包成上述组合并代换为 $\alpha\hbar c$，此时公式中**不再有任何电学量纲或 $4\pi\varepsilon_0$**，剩下的全是纯力学量（$m, \hbar, c, r, t, a$）和无量纲纯数 $\alpha$：

- **经典电子半径**：$r_e = \frac{\alpha\hbar}{m_e c} = \frac{e_{\mathrm{G}}^2}{m_e c^2} = \frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0 m_e c^2}$。量纲 $[\hbar/(m_e c)]=L$（Compton 波长），乘无量纲 $\alpha$ 仍是长度。
- **Larmor 辐射功率**：把高斯制 $P=\frac{2e_{\mathrm{G}}^2 a^2}{3c^3}$ 写成 $P=\frac{2}{3}\alpha\frac{\hbar a^2}{c^2}$。检量纲：$[\hbar a^2/c^2] = (M L^2 T^{-1})(L^2 T^{-4})(L^{-2}T^2)=M L^2 T^{-3} = [\text{功率}]$，并且 $\hbar$ 与 $\alpha$ 中的 $\hbar$ 精确抵消，验证它是一条纯经典结果！若把 $\alpha\hbar c$ 换回 SI 的 $e_{\mathrm{SI}}^2/(4\pi\varepsilon_0)$，立得 $P=\frac{e_{\mathrm{SI}}^2 a^2}{6\pi\varepsilon_0 c^3}$，绝不会把分母的 $6\pi$ 错写成 $3\pi$ 或把 $c^3$ 错写成 $c^2$。
- **氢原子能级阶梯**：$E_n = -\frac{1}{2n^2}\alpha^2 m_e c^2$，精细结构 $\sim \alpha^4 m_e c^2$，超精细结构 $\sim \alpha^4(m_e/m_p)m_e c^2$——写给 $\alpha$ 和 $m_e c^2$ 后，根本不需要操心单位制！

### 5.3 自然单位恢复 $\hbar, c$ 与高斯制对称性速查

1. **从自然单位恢复 $\hbar, c$**：在 QFT 公式中拿到一个以质量幂表示的结果 $Q_{\mathrm{nat}} \propto m^k$，若目标物理量的力学量纲为 $[Q]=M^a L^b T^d$，则存在唯一的指数对 $(x,y)$ 使得 $Q = Q_{\mathrm{nat}}\,\hbar^x c^y$ 满足量纲匹配：
   $$[m^k \hbar^x c^y] = M^{k+x} L^{2x+y} T^{-x-y} = M^a L^b T^d \implies \begin{cases} x = a - k, \\ y = b - 2x, \end{cases}$$
   最后用时间指数 $-x-y \stackrel{?}{=} d$ 作独立冗余校核（若该等式不成立，则说明原自然单位公式本身的质量量纲 $k$ 就有错！）。
2. **高斯制对称性三秒体检**：手算高斯制方程时，立刻扫描三点：（a）每个时间导数 $\partial_t$ 是否都配有 $1/c$（与空间导数 $\nabla$ 同量纲）？（b）每个与 $\mathbf{B}$ 叉乘的速度 $\mathbf{v}$ 是否都写成 $\mathbf{v}/c$？（c）真空能量、动量与波动方程中，交换 $\mathbf{E}\leftrightarrow\mathbf{B}$ 后系数是否完全对称？只要有一条不满足，立刻停下查错。

## 6. 与本仓库各书的精确对齐清单

本仓库由多本相互衔接的自学讲义构成，各书遵循其所属学科最通行、公式最透明的单位制。跨书阅读与推导时，可按以下清单精确对齐：

| 书目与关键章节 | 电磁单位制 | 常数保留约定 | 度规号差 | 跨书衔接注意点 |
| :--- | :--- | :--- | :--- | :--- |
| **本书（[电动力学书](../README.md)）** | **高斯制** | 保留 $c$（无 $4\pi\varepsilon_0$） | $(+,-,-,-)$ | 第 12 章第 7 节给出到 HL 与 QFT 的过渡表；$[\mathbf{E}]=[\mathbf{B}]$，$\alpha=e^2/(\hbar c)$ |
| **[QFT 书](../../qft-sm/README.md)**（如[协变电磁学](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)、[QED](../../qft-sm/docs/stage-04-qft-core/05-qed.md)） | **Heaviside–Lorentz 制** | 自然单位 $\hbar=c=1$ | $(+,-,-,-)$ | 从本书转入时，场与势除 $\sqrt{4\pi}$、荷与流乘 $\sqrt{4\pi}$ 再令 $\hbar=c=1$；$\alpha=e^2/(4\pi)$ |
| **[量子力学书](../../quantum-mechanics/README.md)**（[第 06 篇 氢原子](../../quantum-mechanics/docs/06-hydrogen-and-subshells.md)、[第 11 篇 电磁场中的粒子](../../quantum-mechanics/docs/11-particle-in-em-field.md)） | **SI 制**为主 | 保留 $\hbar, c$ | — | 最小耦合写 $\mathbf{p}-q\mathbf{A}$，$\omega_c=eB/m$，$\Phi_0=h/e$，$\ell_B=\sqrt{\hbar/(eB)}$；注意[第 07s3 篇 精细结构与塞曼效应](../../quantum-mechanics/docs/07s3-fine-structure-zeeman.md)在库仑势处采用简记 $e^2\equiv e_{\mathrm{SI}}^2/(4\pi\varepsilon_0)$，而磁矩仍用 SI 版 $\mu_B=e\hbar/(2m_e)$ |
| **[凝聚态书](../../condensed-matter/README.md)**（按专题区分，看章首约定） | 输运/磁场/超导用 **SI 制**；多体库仑用**高斯制记号** | 保留 $\hbar, k_B$ | — | [第 8 章 超导](../../condensed-matter/docs/08-superconductivity.md)与[第 11 章 量子 Hall 效应](../../condensed-matter/docs/11-quantum-hall-effect.md)用 SI（显含 $\mu_0$ 与 $h/e, h/2e$）；[第 6 章 相互作用电子气](../../condensed-matter/docs/06-interacting-electron-gas.md)用高斯制库仑势 $e^2/r$、傅里叶变换 $4\pi e^2/q^2$ 与 $a_B=\hbar^2/(me^2)$ |
| **[热统书](../../thermal-physics/README.md)** | 力学与统计量为主 | 显式保留 $k_B$、$\hbar$ | — | 光子气体与黑体辐射能量密度 $u=\frac{\pi^2}{15\hbar^3c^3}(k_BT)^4$ 不依赖电磁单位制，与本书第 7 章辐射压 $P=u/3$ 直接衔接 |
| **[广义相对论书](../../general-relativity/README.md)** | 几何化单位 | $c=1$，保留 $G_N$ | $(-,+,+,+)$ | **度规号差与本书及 QFT 书相反**：阅读 Einstein–Maxwell 方程时，除单位制外还须留意 $F_{\mu\nu}F^{\mu\nu}$ 在两种号差下值相同（升降两次指标变号抵消），但 $A_\mu$ 与能动张量 $T^{\mu\nu}$ 的整体符号定义需逐项核对 |

## 小结

1. **三项选择决定单位制**：是否引入第四基本量纲、是否把 $4\pi$ 移出场方程（有理化）、以及是否让 $[\mathbf{E}]=[\mathbf{B}]$，决定了高斯制、SI 制与 Heaviside–Lorentz 制；再加上 $\hbar=c=1$，便得到 QFT 的自然单位制。
2. **三族词典 + 两步翻译法**：保持力学与时空量不变，按“源族 / 电场族 / 磁场族”完成符号替换，再用 $\varepsilon_0\mu_0 c^2=1$ 化简，即可在任意两套单位制之间零失误往返；切勿对含 $\mathbf{B},\mathbf{A},\mathbf{D},\mathbf{H}$ 的公式盲用“令 $4\pi\varepsilon_0=1$”的伪口诀。
3. **$\alpha$ 与量纲双保险**：利用跨制不变量 $e_{\mathrm{G}}^2 \leftrightarrow e_{\mathrm{SI}}^2/(4\pi\varepsilon_0) \leftrightarrow e_{\mathrm{HL}}^2/(4\pi) = \alpha\hbar c$ 与质量量纲反解 $\hbar^x c^y$，可在数秒内揪出任何丢失的 $4\pi$、$c$ 或 $\varepsilon_0$。
4. **跨书接口**：掌握本章后，你可以毫无障碍地把本书（高斯制）的电动力学基础，直接接入[量子力学书](../../quantum-mechanics/README.md)与[凝聚态书](../../condensed-matter/README.md)（SI 与高斯并存）以及 [QFT 书](../../qft-sm/README.md)（Heaviside–Lorentz + $\hbar=c=1$）。

## 自检问题

**1.** 用“两步无错翻译法”，将以下三条高斯制公式严格翻译到 SI 制：（a）带电粒子的非相对论拉格朗日量 $L = \frac{1}{2}mv^2 - q_{\mathrm{G}}\phi_{\mathrm{G}} + \frac{q_{\mathrm{G}}}{c}\mathbf{v}\cdot\mathbf{A}_{\mathrm{G}}$；（b）稳恒电流的 Biot–Savart 定律 $\mathbf{B}_{\mathrm{G}}(\mathbf{r}) = \frac{I_{\mathrm{G}}}{c}\oint\frac{\mathrm{d}\mathbf{l}'\times\hat{\mathbf{R}}}{R^2}$（$\mathbf{R}=\mathbf{r}-\mathbf{r}'$）；（c）线性磁介质的磁能密度 $u_B = \frac{1}{8\pi}\mathbf{B}_{\mathrm{G}}\cdot\mathbf{H}_{\mathrm{G}}$。并简述为什么不能用“把 $\varepsilon_0\to 1/(4\pi)$、$\mu_0\to 4\pi/c^2$”的伪口诀将 SI 洛伦兹力反向翻译回高斯制。

<details markdown="1"><summary>点击显示答案</summary>

按第 5.1 节的两步法（第一步替换电磁量、保持力学量不变；第二步用 $\varepsilon_0\mu_0 c^2=1$ 化简）逐题计算：

**(a) 带电粒子拉格朗日量**：  
第一步，代入 $q_{\mathrm{G}} = q_{\mathrm{SI}}/\sqrt{4\pi\varepsilon_0}$、$\phi_{\mathrm{G}} = \sqrt{4\pi\varepsilon_0}\,\phi_{\mathrm{SI}}$、$\mathbf{A}_{\mathrm{G}} = c\sqrt{4\pi\varepsilon_0}\,\mathbf{A}_{\mathrm{SI}}$：

$$q_{\mathrm{G}}\phi_{\mathrm{G}} = \frac{q_{\mathrm{SI}}}{\sqrt{4\pi\varepsilon_0}}\cdot\sqrt{4\pi\varepsilon_0}\,\phi_{\mathrm{SI}} = q_{\mathrm{SI}}\phi_{\mathrm{SI}},$$

$$\frac{q_{\mathrm{G}}}{c}\mathbf{v}\cdot\mathbf{A}_{\mathrm{G}} = \frac{q_{\mathrm{SI}}}{c\sqrt{4\pi\varepsilon_0}}\mathbf{v}\cdot\left(c\sqrt{4\pi\varepsilon_0}\,\mathbf{A}_{\mathrm{SI}}\right) = q_{\mathrm{SI}}\mathbf{v}\cdot\mathbf{A}_{\mathrm{SI}}.$$

第二步已无多余常数，直接得 SI 制拉格朗日量：

$$L = \frac{1}{2}mv^2 - q_{\mathrm{SI}}\phi_{\mathrm{SI}} + q_{\mathrm{SI}}\mathbf{v}\cdot\mathbf{A}_{\mathrm{SI}}.$$

**(b) Biot–Savart 定律**：  
第一步，代入 $\mathbf{B}_{\mathrm{G}} = \sqrt{4\pi/\mu_0}\,\mathbf{B}_{\mathrm{SI}}$、$I_{\mathrm{G}} = I_{\mathrm{SI}}/\sqrt{4\pi\varepsilon_0}$（几何元 $\mathrm{d}\mathbf{l}'$ 与 $\mathbf{R}$ 不动）：

$$\sqrt{\frac{4\pi}{\mu_0}}\,\mathbf{B}_{\mathrm{SI}}(\mathbf{r}) = \frac{I_{\mathrm{SI}}}{c\sqrt{4\pi\varepsilon_0}}\oint\frac{\mathrm{d}\mathbf{l}'\times\hat{\mathbf{R}}}{R^2}.$$

第二步，两边同乘 $\sqrt{\mu_0/(4\pi)}$，并利用 $\frac{1}{c}\sqrt{\frac{\mu_0}{\varepsilon_0}} = \frac{\mu_0}{c\sqrt{\varepsilon_0\mu_0}} = \mu_0$：

$$\mathbf{B}_{\mathrm{SI}}(\mathbf{r}) = \frac{1}{4\pi c}\sqrt{\frac{\mu_0}{\varepsilon_0}}\,I_{\mathrm{SI}}\oint\frac{\mathrm{d}\mathbf{l}'\times\hat{\mathbf{R}}}{R^2} = \frac{\mu_0 I_{\mathrm{SI}}}{4\pi}\oint\frac{\mathrm{d}\mathbf{l}'\times\hat{\mathbf{R}}}{R^2}.$$

**(c) 磁介质磁能密度**：  
第一步，代入 $\mathbf{B}_{\mathrm{G}} = \sqrt{4\pi/\mu_0}\,\mathbf{B}_{\mathrm{SI}}$、$\mathbf{H}_{\mathrm{G}} = \sqrt{4\pi\mu_0}\,\mathbf{H}_{\mathrm{SI}}$：

$$u_B = \frac{1}{8\pi}\left(\sqrt{\frac{4\pi}{\mu_0}}\,\mathbf{B}_{\mathrm{SI}}\right)\cdot\left(\sqrt{4\pi\mu_0}\,\mathbf{H}_{\mathrm{SI}}\right).$$

第二步，因子 $4\pi$ 与 $\sqrt{\mu_0}$ 精确相消，得

$$u_B = \frac{1}{2}\mathbf{B}_{\mathrm{SI}}\cdot\mathbf{H}_{\mathrm{SI}}.$$

**关于伪口诀失效的原因**：SI 制的洛伦兹力 $\mathbf{F}=q_{\mathrm{SI}}(\mathbf{E}_{\mathrm{SI}}+\mathbf{v}\times\mathbf{B}_{\mathrm{SI}})$ 中根本不含 $\varepsilon_0$ 和 $\mu_0$，若只做常数替换 $\varepsilon_0\to 1/(4\pi)$、$\mu_0\to 4\pi/c^2$，公式纹丝不动，会误以为高斯制也是 $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$，丢失了关键的 $1/c$。根本原因在于 SI 制中 $[\mathbf{E}_{\mathrm{SI}}]=c[\mathbf{B}_{\mathrm{SI}}]$，而高斯制中 $[\mathbf{E}_{\mathrm{G}}]=[\mathbf{B}_{\mathrm{G}}]$，必须通过严格逆替换 $q_{\mathrm{SI}}=\sqrt{4\pi\varepsilon_0}\,q_{\mathrm{G}}$、$\mathbf{E}_{\mathrm{SI}}=\mathbf{E}_{\mathrm{G}}/\sqrt{4\pi\varepsilon_0}$、$\mathbf{B}_{\mathrm{SI}}=\sqrt{\mu_0/(4\pi)}\,\mathbf{B}_{\mathrm{G}}$，再借 $\sqrt{\varepsilon_0\mu_0}=1/c$ 才能正确给出 $\mathbf{F}=q_{\mathrm{G}}(\mathbf{E}_{\mathrm{G}}+\frac{\mathbf{v}}{c}\times\mathbf{B}_{\mathrm{G}})$。

</details>

**2.** 已知 [QFT 书](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)（Heaviside–Lorentz + 自然单位 $\hbar=c=1$，度规 $(+,-,-,-)$）的电磁场拉氏量密度为 $\mathcal{L}_{\mathrm{EM}} = -\frac{1}{4}F_{\mu\nu}F^{\mu\nu} - J_\mu A^\mu$。请先恢复光速 $c$ 回到保留 $c$ 的 Heaviside–Lorentz 制，再将其分别翻译为高斯制与 SI 制下的显式拉氏量密度，并验证 SI 制下由 Euler–Lagrange 方程导出的协变含源方程 $\partial_\mu F^{\mu\nu}_{\mathrm{SI}} = \mu_0 J^\nu_{\mathrm{SI}}$ 精确等价于三维 SI 制 Gauss 定律与 Ampère–Maxwell 定律。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：恢复光速 $c$ 到 Heaviside–Lorentz 制**  
四维坐标恢复为 $x^\mu=(ct,\mathbf{r})$，四维导数 $\partial_\mu=(\frac{1}{c}\partial_t,\nabla)$。在保留 $c$ 的 HL 制下，$A^\mu_{\mathrm{HL}}=(\phi_{\mathrm{HL}},\mathbf{A}_{\mathrm{HL}})$、$J^\mu_{\mathrm{HL}}=(c\rho_{\mathrm{HL}},\mathbf{J}_{\mathrm{HL}})$，故 $F_{0i,\mathrm{HL}}=\partial_0 A_{i,\mathrm{HL}}-\partial_i A_{0,\mathrm{HL}}=-\frac{1}{c}\partial_t A^i_{\mathrm{HL}}-\partial_i\phi_{\mathrm{HL}}=E_{i,\mathrm{HL}}$，$F_{ij,\mathrm{HL}}=-\epsilon_{ijk}B_{k,\mathrm{HL}}$，从而

$$-\frac{1}{4}F_{\mu\nu,\mathrm{HL}}F^{\mu\nu}_{\mathrm{HL}} = \frac{1}{2}\left(E_{\mathrm{HL}}^2 - B_{\mathrm{HL}}^2\right),$$

其量纲已是能量密度 $[\mathcal{L}]=M L^{-1} T^{-2}$。而耦合项须等于 $-\rho_{\mathrm{HL}}\phi_{\mathrm{HL}} + \frac{1}{c}\mathbf{J}_{\mathrm{HL}}\cdot\mathbf{A}_{\mathrm{HL}}$；由于 $J_{\mu,\mathrm{HL}}A^\mu_{\mathrm{HL}} = c\rho_{\mathrm{HL}}\phi_{\mathrm{HL}} - \mathbf{J}_{\mathrm{HL}}\cdot\mathbf{A}_{\mathrm{HL}}$，必须除以 $c$：

$$\mathcal{L}_{\mathrm{HL}} = -\frac{1}{4}F_{\mu\nu,\mathrm{HL}}F^{\mu\nu}_{\mathrm{HL}} - \frac{1}{c}J_{\mu,\mathrm{HL}}A^\mu_{\mathrm{HL}}.$$

**第二步：翻译到高斯制**  
代入词典关系 $F_{\mu\nu,\mathrm{HL}} = F_{\mu\nu,\mathrm{G}}/\sqrt{4\pi}$、$A^\mu_{\mathrm{HL}} = A^\mu_{\mathrm{G}}/\sqrt{4\pi}$、$J_{\mu,\mathrm{HL}} = \sqrt{4\pi}\,J_{\mu,\mathrm{G}}$：

$$\mathcal{L}_{\mathrm{G}} = -\frac{1}{4}\cdot\frac{1}{4\pi}F_{\mu\nu,\mathrm{G}}F^{\mu\nu}_{\mathrm{G}} - \frac{1}{c}\left(\sqrt{4\pi}\,J_{\mu,\mathrm{G}}\right)\left(\frac{A^\mu_{\mathrm{G}}}{\sqrt{4\pi}}\right) = -\frac{1}{16\pi}F_{\mu\nu,\mathrm{G}}F^{\mu\nu}_{\mathrm{G}} - \frac{1}{c}J_{\mu,\mathrm{G}}A^\mu_{\mathrm{G}}.$$

**第三步：翻译到 SI 制**  
在 SI 制中，为使四维势各分量同量纲，定义 $A^\mu_{\mathrm{SI}} = (\phi_{\mathrm{SI}}/c,\mathbf{A}_{\mathrm{SI}})$，配合 $J^\mu_{\mathrm{SI}}=(c\rho_{\mathrm{SI}},\mathbf{J}_{\mathrm{SI}})$ 与 $F_{\mu\nu,\mathrm{SI}}=\partial_\mu A_{\nu,\mathrm{SI}}-\partial_\nu A_{\mu,\mathrm{SI}}$（于是 $F_{0i,\mathrm{SI}} = -\frac{1}{c}\partial_t A^i_{\mathrm{SI}} - \frac{1}{c}\partial_i\phi_{\mathrm{SI}} = E_{i,\mathrm{SI}}/c$，$F^{0i}_{\mathrm{SI}}=-E_{i,\mathrm{SI}}/c$，$F^{ij}_{\mathrm{SI}}=F_{ij,\mathrm{SI}}=-\epsilon_{ijk}B_{k,\mathrm{SI}}$）。按词典代入 $F_{\mu\nu,\mathrm{G}}=\sqrt{4\pi/\mu_0}\,F_{\mu\nu,\mathrm{SI}}$、$A^\mu_{\mathrm{G}}=\sqrt{4\pi/\mu_0}\,A^\mu_{\mathrm{SI}}$、$J_{\mu,\mathrm{G}}=J_{\mu,\mathrm{SI}}/\sqrt{4\pi\varepsilon_0}$：

$$\mathcal{L}_{\mathrm{SI}} = -\frac{1}{16\pi}\frac{4\pi}{\mu_0}F_{\mu\nu,\mathrm{SI}}F^{\mu\nu}_{\mathrm{SI}} - \frac{1}{c}\frac{1}{\sqrt{4\pi\varepsilon_0}}\sqrt{\frac{4\pi}{\mu_0}}\,J_{\mu,\mathrm{SI}}A^\mu_{\mathrm{SI}} = -\frac{1}{4\mu_0}F_{\mu\nu,\mathrm{SI}}F^{\mu\nu}_{\mathrm{SI}} - J_{\mu,\mathrm{SI}}A^\mu_{\mathrm{SI}},$$

其中最后一步用到了 $c\sqrt{\varepsilon_0\mu_0}=1$。展开检验：$-\frac{1}{4\mu_0}\cdot 2(B_{\mathrm{SI}}^2 - E_{\mathrm{SI}}^2/c^2) = \frac{1}{2}\varepsilon_0 E_{\mathrm{SI}}^2 - \frac{1}{2\mu_0}B_{\mathrm{SI}}^2$，$-J_{\mu,\mathrm{SI}}A^\mu_{\mathrm{SI}}=-\rho_{\mathrm{SI}}\phi_{\mathrm{SI}}+\mathbf{J}_{\mathrm{SI}}\cdot\mathbf{A}_{\mathrm{SI}}$，完全正确。

**第四步：SI 制 Euler–Lagrange 方程与三维对账**  
对 $A_{\nu,\mathrm{SI}}$ 变分，$\frac{\partial\mathcal{L}_{\mathrm{SI}}}{\partial(\partial_\mu A_{\nu,\mathrm{SI}})} = -\frac{1}{\mu_0}F^{\mu\nu}_{\mathrm{SI}}$，$\frac{\partial\mathcal{L}_{\mathrm{SI}}}{\partial A_{\nu,\mathrm{SI}}} = -J^\nu_{\mathrm{SI}}$，代入 $\partial_\mu\frac{\partial\mathcal{L}}{\partial(\partial_\mu A_\nu)} = \frac{\partial\mathcal{L}}{\partial A_\nu}$ 得

$$\partial_\mu F^{\mu\nu}_{\mathrm{SI}} = \mu_0 J^\nu_{\mathrm{SI}}.$$

- 取 $\nu=0$：$\partial_i F^{i0}_{\mathrm{SI}} = \partial_i(E_{i,\mathrm{SI}}/c) = \mu_0 c\rho_{\mathrm{SI}} \implies \nabla\cdot\mathbf{E}_{\mathrm{SI}} = \mu_0 c^2\rho_{\mathrm{SI}} = \rho_{\mathrm{SI}}/\varepsilon_0$（Gauss 定律）；
- 取 $\nu=i$：$\partial_0 F^{0i}_{\mathrm{SI}} + \partial_j F^{ji}_{\mathrm{SI}} = \frac{1}{c}\partial_t(-E_{i,\mathrm{SI}}/c) + (\nabla\times\mathbf{B}_{\mathrm{SI}})_i = \mu_0 J_{i,\mathrm{SI}} \implies \nabla\times\mathbf{B}_{\mathrm{SI}} - \mu_0\varepsilon_0\partial_t\mathbf{E}_{\mathrm{SI}} = \mu_0\mathbf{J}_{\mathrm{SI}}$（Ampère–Maxwell 定律）。

</details>

**3.** 利用精细结构常数 $\alpha$ 的单位制不变性：（a）把高斯制下的 Thomson 散射总截面 $\sigma_T = \frac{8\pi}{3}\left(\frac{e_{\mathrm{G}}^2}{m_e c^2}\right)^2$ 与冷等离子体振荡频率平方 $\omega_p^2 = \frac{4\pi n e_{\mathrm{G}}^2}{m_e}$（$n$ 为电子数密度）分别改写为 SI 制、Heaviside–Lorentz 制（保留 $c$）与自然单位（HL, $\hbar=c=1$）形式；（b）某同学默写的 SI 版 Larmor 辐射公式为 $P_{\text{误}} = \frac{q_{\mathrm{SI}}^2 a^2}{6\pi\varepsilon_0 c^2}$，请用 $\alpha$-锚定体检法迅速诊断其错误并改正。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 利用跨制核心不变量 $e_{\mathrm{G}}^2 = \frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0} = \frac{e_{\mathrm{HL}}^2}{4\pi} = \alpha\hbar c$ 一步改写**：

1. **Thomson 散射截面 $\sigma_T$**：
   - 先写成无单位制依赖的 $\alpha$ 形式：$\sigma_T = \frac{8\pi}{3}\left(\frac{\alpha\hbar}{m_e c}\right)^2$（量纲 $[\hbar/(m_e c)]^2=L^2$，确为面积）。
   - **SI 制**：把 $e_{\mathrm{G}}^2$ 换为 $e_{\mathrm{SI}}^2/(4\pi\varepsilon_0)$：
     $$\sigma_T = \frac{8\pi}{3}\left(\frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0 m_e c^2}\right)^2 = \frac{e_{\mathrm{SI}}^4}{6\pi\varepsilon_0^2 m_e^2 c^4}.$$
   - **Heaviside–Lorentz 制（保留 $c$）**：把 $e_{\mathrm{G}}^2$ 换为 $e_{\mathrm{HL}}^2/(4\pi)$：
     $$\sigma_T = \frac{8\pi}{3}\left(\frac{e_{\mathrm{HL}}^2}{4\pi m_e c^2}\right)^2 = \frac{e_{\mathrm{HL}}^4}{6\pi m_e^2 c^4}.$$
   - **自然单位（HL, $\hbar=c=1$）**：令 $\hbar=c=1$，立得
     $$\sigma_T = \frac{8\pi\alpha^2}{3m_e^2} = \frac{e_{\mathrm{nat}}^4}{6\pi m_e^2}$$
     （质量量纲 $M^{-2}=L^2$，完全自洽）。

2. **等离子体频率 $\omega_p^2$**：
   - 先写成 $\alpha$ 形式：$\omega_p^2 = \frac{4\pi n\alpha\hbar c}{m_e}$（检量纲：$L^{-3}\cdot(M L^3 T^{-2})/M = T^{-2}$，正确）。
   - **SI 制**：$\omega_p^2 = \frac{4\pi n}{m_e}\cdot\frac{e_{\mathrm{SI}}^2}{4\pi\varepsilon_0} = \frac{n e_{\mathrm{SI}}^2}{\varepsilon_0 m_e}$（注意 $4\pi$ 刚好抵消！）。
   - **Heaviside–Lorentz 制（保留 $c$）**：$\omega_p^2 = \frac{4\pi n}{m_e}\cdot\frac{e_{\mathrm{HL}}^2}{4\pi} = \frac{n e_{\mathrm{HL}}^2}{m_e}$。
   - **自然单位（HL, $\hbar=c=1$）**：$\omega_p^2 = \frac{n e_{\mathrm{nat}}^2}{m_e} = \frac{4\pi\alpha n}{m_e}$（检量纲：$[n]=M^3$，$[m_e]=M^1$，故 $[\omega_p^2]=M^2=T^{-2}$）。

**(b) 诊断 $P_{\text{误}} = \frac{q_{\mathrm{SI}}^2 a^2}{6\pi\varepsilon_0 c^2}$**：  
把 $\frac{q_{\mathrm{SI}}^2}{4\pi\varepsilon_0}$ 打包提出来（对单电荷即 $\alpha\hbar c$，量纲恒为 $M L^3 T^{-2}$）：

$$P_{\text{误}} = \frac{2}{3}\left(\frac{q_{\mathrm{SI}}^2}{4\pi\varepsilon_0}\right)\frac{a^2}{c^2}.$$

检查其力学量纲：

$$[P_{\text{误}}] = (M L^3 T^{-2})\cdot(L T^{-2})^2\cdot(L T^{-1})^{-2} = M L^3 T^{-4} = (M L^2 T^{-3})\cdot(L T^{-1}) = [\text{功率}]\times[\text{速度}].$$

比功率多了一个速度量纲！因此分母少了一次光速 $c$。补齐 $1/c$ 即得正确的 SI 制 Larmor 公式：

$$P = \frac{2}{3}\left(\frac{q_{\mathrm{SI}}^2}{4\pi\varepsilon_0}\right)\frac{a^2}{c^3} = \frac{q_{\mathrm{SI}}^2 a^2}{6\pi\varepsilon_0 c^3} = \frac{\mu_0 q_{\mathrm{SI}}^2 a^2}{6\pi c}.$$

</details>

**4.** 在 QED 中，能使真空自发击穿产生正负电子对的 Schwinger 临界电场在自然单位（Heaviside–Lorentz，$\hbar=c=1$）下为 $E_{\mathrm{cr,nat}} = \frac{m_e^2}{e_{\mathrm{nat}}}$（临界磁场同量纲，$B_{\mathrm{cr,nat}} = \frac{m_e^2}{e_{\mathrm{nat}}}$）。请先恢复 $\hbar, c$ 得到高斯制与 SI 制下的 $E_{\mathrm{cr}}$ 与 $B_{\mathrm{cr}}$ 表达式，解释为何 $E_{\mathrm{cr}}$ 在三套有量纲单位制下长得一模一样、而 $B_{\mathrm{cr}}$ 在 SI 制下少了一个 $c$，并估算 $E_{\mathrm{cr,SI}}$（单位 $\mathrm{V/m}$）与 $B_{\mathrm{cr,SI}}$（单位 $\mathrm{T}$）的数量级。

<details markdown="1"><summary>点击显示答案</summary>

**第一步：先对纯力学不变量“临界电力 $F_{\mathrm{cr}} = e E_{\mathrm{cr}}$”恢复 $\hbar, c$**  
在自然单位下，$F_{\mathrm{cr,nat}} = e_{\mathrm{nat}} E_{\mathrm{cr,nat}} = m_e^2$（$k=2$）。力的力学量纲是 $[F]=M^1 L^1 T^{-2}$（即 $a=1, b=1, d=-2$）。套用第 5.3 节的恢复公式 $F_{\mathrm{cr}} = m_e^2 \hbar^x c^y$：

$$x = a - k = 1 - 2 = -1, \qquad y = b - 2x = 1 - 2(-1) = 3.$$

用时间指数冗余校核：$-x - y = 1 - 3 = -2 = d$，完全自洽！于是得到跨单位制不变的临界电力：

$$F_{\mathrm{cr}} = \frac{m_e^2 c^3}{\hbar} = \frac{m_e c^2}{\hbar/(m_e c)} = \frac{m_e c^2}{\lambda_C},$$

其中 $\lambda_C = \hbar/(m_e c) \approx 3.86\times 10^{-13}\ \mathrm{m}$ 是电子的约化 Compton 波长。物理图像极其清晰：**外电场在一个 Compton 波长上对虚电子做的功 $e E_{\mathrm{cr}}\lambda_C$ 达到电子静能 $m_e c^2$ 时，虚正负电子对即可被拉成实粒子**。

**第二步：分别写出三套单位制的 $E_{\mathrm{cr}}$ 与 $B_{\mathrm{cr}}$**  
因为电力公式 $F = e E$ 在高斯制、SI 制和 Heaviside–Lorentz 制下形式完全相同（$e_{\mathrm{G}}E_{\mathrm{G}} = e_{\mathrm{SI}}E_{\mathrm{SI}} = e_{\mathrm{HL}}E_{\mathrm{HL}} = F_{\mathrm{cr}}$），所以三套体系下的临界电场**长得一模一样**：

$$E_{\mathrm{cr,G}} = \frac{m_e^2 c^3}{e_{\mathrm{G}}\hbar}, \qquad E_{\mathrm{cr,SI}} = \frac{m_e^2 c^3}{e_{\mathrm{SI}}\hbar}, \qquad E_{\mathrm{cr,HL}} = \frac{m_e^2 c^3}{e_{\mathrm{HL}}\hbar}.$$

（验证自洽性：代入 $e_{\mathrm{G}}=e_{\mathrm{SI}}/\sqrt{4\pi\varepsilon_0}$ 立得 $E_{\mathrm{cr,G}} = \sqrt{4\pi\varepsilon_0}\,E_{\mathrm{cr,SI}}$，精确匹配词典！）

至于临界磁场 $B_{\mathrm{cr}}$：在高斯制与 HL 制中 $[\mathbf{B}]=[\mathbf{E}]$，因此直接有

$$B_{\mathrm{cr,G}} = E_{\mathrm{cr,G}} = \frac{m_e^2 c^3}{e_{\mathrm{G}}\hbar}, \qquad B_{\mathrm{cr,HL}} = \frac{m_e^2 c^3}{e_{\mathrm{HL}}\hbar}.$$

翻译到 SI 制时，按词典 $B_{\mathrm{SI}} = B_{\mathrm{G}}/(c\sqrt{4\pi\varepsilon_0})$ 与 $e_{\mathrm{G}} = e_{\mathrm{SI}}/\sqrt{4\pi\varepsilon_0}$：

$$B_{\mathrm{cr,SI}} = \frac{1}{c\sqrt{4\pi\varepsilon_0}}\cdot\frac{m_e^2 c^3}{(e_{\mathrm{SI}}/\sqrt{4\pi\varepsilon_0})\hbar} = \frac{m_e^2 c^2}{e_{\mathrm{SI}}\hbar} = \frac{E_{\mathrm{cr,SI}}}{c}.$$

因为 SI 制中 $[E]=c[B]$，所以 $B_{\mathrm{cr,SI}}$ 比 $E_{\mathrm{cr,SI}}$ 少了一个光速因子 $c$（其物理意义是电子的回旋能级间距 $\hbar\omega_c = \hbar e_{\mathrm{SI}} B_{\mathrm{cr,SI}}/m_e$ 恰好等于静能 $m_e c^2$）。

**第三步：SI 数值估算**  
利用 $m_e c^2/e_{\mathrm{SI}} \approx 0.511\ \mathrm{MV} = 5.11\times 10^5\ \mathrm{V}$ 与 $\lambda_C \approx 3.86\times 10^{-13}\ \mathrm{m}$：

$$E_{\mathrm{cr,SI}} = \frac{m_e c^2 / e_{\mathrm{SI}}}{\lambda_C} \approx \frac{5.11\times 10^5\ \mathrm{V}}{3.86\times 10^{-13}\ \mathrm{m}} \approx 1.32\times 10^{18}\ \mathrm{V/m},$$

$$B_{\mathrm{cr,SI}} = \frac{E_{\mathrm{cr,SI}}}{c} \approx \frac{1.32\times 10^{18}}{3.00\times 10^8}\ \mathrm{T} \approx 4.41\times 10^9\ \mathrm{T} \quad (= 4.41\times 10^{13}\ \mathrm{G}).$$

（强磁星表面磁场即可达 $10^{10}\sim 10^{11}\ \mathrm{T}$，已跨过 Schwinger 磁场阈值！）

</details>

**5.** 在[量子力学书第 11 篇](../../quantum-mechanics/docs/11-particle-in-em-field.md)与[凝聚态书第 8 章](../../condensed-matter/docs/08-superconductivity.md)（SI 制）中，磁通量子为 $\Phi_{0,\mathrm{SI}} = h/e_{\mathrm{SI}}$，Bohr 磁子为 $\mu_{B,\mathrm{SI}} = e_{\mathrm{SI}}\hbar/(2m_e)$，超导体迈斯纳态的完全抗磁磁化率为 $\chi_{m,\mathrm{SI}} = -1$。请按第 3 节词典导出三者在高斯制下的表达式，验证 Aharonov–Bohm 干涉相位 $\Delta\varphi$ 与 Zeeman 劈裂能量 $\Delta E = \mu_B B$ 在两制下严格一致，并解释为什么同一块超导体的完全抗磁磁化率在高斯制里写作 $\chi_{m,\mathrm{G}} = -\frac{1}{4\pi}$。

<details markdown="1"><summary>点击显示答案</summary>

**1. 磁通量子 $\Phi_0$ 与 Aharonov–Bohm 相位**  
由词典 $\Phi_{B,\mathrm{G}} = c\sqrt{4\pi\varepsilon_0}\,\Phi_{B,\mathrm{SI}}$ 与 $e_{\mathrm{SI}} = \sqrt{4\pi\varepsilon_0}\,e_{\mathrm{G}}$：

$$\Phi_{0,\mathrm{G}} = c\sqrt{4\pi\varepsilon_0}\,\frac{h}{e_{\mathrm{SI}}} = c\sqrt{4\pi\varepsilon_0}\,\frac{h}{\sqrt{4\pi\varepsilon_0}\,e_{\mathrm{G}}} = \frac{hc}{e_{\mathrm{G}}}.$$

（对库珀对，电荷 $2e$ 对应超导磁通量子 $\Phi_{0,\mathrm{G}}^{(2e)} = \frac{hc}{2e_{\mathrm{G}}}$。）验证 Aharonov–Bohm 相位：由 SI 制 $\Delta\varphi = \frac{q_{\mathrm{SI}}}{\hbar}\oint\mathbf{A}_{\mathrm{SI}}\cdot\mathrm{d}\mathbf{l} = \frac{q_{\mathrm{SI}}\Phi_{B,\mathrm{SI}}}{\hbar}$，代入逆替换 $q_{\mathrm{SI}}=\sqrt{4\pi\varepsilon_0}\,q_{\mathrm{G}}$、$\Phi_{B,\mathrm{SI}}=\Phi_{B,\mathrm{G}}/(c\sqrt{4\pi\varepsilon_0})$：

$$\Delta\varphi = \frac{(\sqrt{4\pi\varepsilon_0}\,q_{\mathrm{G}})(\Phi_{B,\mathrm{G}}/(c\sqrt{4\pi\varepsilon_0}))}{\hbar} = \frac{q_{\mathrm{G}}\Phi_{B,\mathrm{G}}}{\hbar c} = 2\pi\,\frac{\Phi_{B,\mathrm{G}}}{\Phi_{0,\mathrm{G}}},$$

与 SI 制下的 $2\pi\,\Phi_{B,\mathrm{SI}}/\Phi_{0,\mathrm{SI}}$ 完全一致。

**2. Bohr 磁子 $\mu_B$ 与 Zeeman 劈裂能量**  
由词典，磁偶极矩按 $\mathbf{m}_{\mathrm{G}} = \sqrt{\frac{\mu_0}{4\pi}}\,\mathbf{m}_{\mathrm{SI}} = \frac{1}{c\sqrt{4\pi\varepsilon_0}}\,\mathbf{m}_{\mathrm{SI}}$ 变换，故

$$\mu_{B,\mathrm{G}} = \frac{1}{c\sqrt{4\pi\varepsilon_0}}\,\frac{e_{\mathrm{SI}}\hbar}{2m_e} = \frac{1}{c\sqrt{4\pi\varepsilon_0}}\,\frac{(\sqrt{4\pi\varepsilon_0}\,e_{\mathrm{G}})\hbar}{2m_e} = \frac{e_{\mathrm{G}}\hbar}{2m_e c}.$$

验证 Zeeman 能量 $\Delta E = \mu_B B$：

$$\mu_{B,\mathrm{G}} B_{\mathrm{G}} = \left(\frac{1}{c\sqrt{4\pi\varepsilon_0}}\,\mu_{B,\mathrm{SI}}\right)\left(c\sqrt{4\pi\varepsilon_0}\,B_{\mathrm{SI}}\right) = \mu_{B,\mathrm{SI}} B_{\mathrm{SI}},$$

两制给出的能级劈裂（纯力学能量）严格相等。

**3. 超导体的完全抗磁磁化率 $\chi_m$**  
迈斯纳效应的物理事实是超导体内部磁感应强度为零：$\mathbf{B} = \mathbf{0}$（而外加驱动场 $\mathbf{H}\neq\mathbf{0}$）。

- **SI 制**：本构关系为 $\mathbf{B}_{\mathrm{SI}} = \mu_0(\mathbf{H}_{\mathrm{SI}} + \mathbf{M}_{\mathrm{SI}}) = \mu_0(1 + \chi_{m,\mathrm{SI}})\mathbf{H}_{\mathrm{SI}}$。令 $\mathbf{B}_{\mathrm{SI}}=\mathbf{0}$ 得 $1+\chi_{m,\mathrm{SI}}=0 \implies \chi_{m,\mathrm{SI}} = -1$。
- **高斯制**：本构关系为 $\mathbf{B}_{\mathrm{G}} = \mathbf{H}_{\mathrm{G}} + 4\pi\mathbf{M}_{\mathrm{G}} = (1 + 4\pi\chi_{m,\mathrm{G}})\mathbf{H}_{\mathrm{G}}$。令 $\mathbf{B}_{\mathrm{G}}=\mathbf{0}$ 得 $1+4\pi\chi_{m,\mathrm{G}}=0 \implies \chi_{m,\mathrm{G}} = -\frac{1}{4\pi}$。

二者之比 $\chi_{m,\mathrm{SI}}/\chi_{m,\mathrm{G}} = 4\pi$，恰好是第 3.1 节词典给出的普适换算关系。物理上两种写法描述的是完全相同的相对磁导率 $\mu_r = \mu_{\mathrm{G}} = 0$。

</details>

## 参考

- **J. D. Jackson**, *Classical Electrodynamics* (3rd ed.), Appendix on Units and Dimensions（电磁单位制构造参数化与四套体系转换的最权威标准参考）。
- **D. J. Griffiths**, *Introduction to Electrodynamics* (4th ed.), Appendix C（SI 与高斯制简洁对照表）。
- **L. D. Landau & E. M. Lifshitz**, *The Classical Theory of Fields* (Vol. 2), §15–§35（全书采用高斯制与相对论协变表述的典范）。
- **本仓库上下游笔记**：[第 1 章 库仑定律与电场](01-coulomb-law-electric-field.md)、[第 12 章 电动力学的协变形式](12-covariant-electrodynamics.md)；[QFT 书：电磁学的协变形式](../../qft-sm/docs/stage-03-relativistic-qm/03-covariant-electromagnetism.md)；[量子力学书：电磁场中的粒子](../../quantum-mechanics/docs/11-particle-in-em-field.md)；[凝聚态书目录](../../condensed-matter/README.md)。
