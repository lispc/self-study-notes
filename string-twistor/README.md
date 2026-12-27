# 弦论、共形场论与扭量几何

> 面向已读[量子场论与标准模型](../qft-sm/README.md)（尤其是第 4 阶段路径积分、第 5–6 阶段规范场与反常、第 7 阶段旋量螺旋度与 $\mathcal{N}=4$ SYM）、[广义相对论](../general-relativity/README.md)（第 1–5、7、13 章），并配合阅读[拓扑学](../topology/README.md)（第 5–6 章：纤维丛与示性类）与[代数几何](../algebraic-geometry/README.md)（第 9–11 章：复流形、层上同调、Kähler 与 Calabi–Yau）的自学者。本书以**二维共形场论与高维超对称**为共同桥梁，并行展开**扭量理论**与**弦-膜理论**这两座兼具极致数学美感与前沿物理野心的现代巅峰。
>
> 参考主线教材：
> - 桥梁（2D CFT 与超对称）：Di Francesco–Mathieu–Sénéchal《Conformal Field Theory》；Blumenhagen & Plauschinn；Wess & Bagger；Terning《Modern Supersymmetry》
> - 扭量理论：Penrose & Rindler Vol. 2；Huggett & Tod《An Introduction to Twistor Theory》；Ward & Wells《Twistor Geometry and Field Theory》；Adamo《Lectures on Twistor Theory》
> - 弦论、D-膜、M-理论与全息：Tong《Lectures on String Theory》；Polchinski《String Theory》Vol. 1–2；Becker–Becker–Schwarz《String Theory and M-Theory》；Ammon & Erdmenger《Gauge/Gravity Duality》

---

## 约定与选读路线

**约定**：自然单位 $\hbar = c = 1$。**第一部分（CFT/SUSY 桥梁）与第三部分（弦-膜理论）**统一采用广相与 Polchinski 弦论惯例 $\eta = \mathrm{diag}(-, +, +, \dots, +)$；**第二部分（扭量理论）**为无缝对接 QFT 书第 7 阶段旋量螺旋度，采用 $(+, -, -, -)$（核心几何在复化时空 $\mathbb{CM}$ 中进行，复化后不同号差等价）。

| 学习目标 | 推荐阅读路径 |
| --- | --- |
| **扭量理论主线（Penrose → Ward/ADHM → 扭量弦/天球全息）** | 拓扑 `05–06` + 代几 `09` + QFT `7.1–7.2` → 本书 `01 → 03 → 04 → 05` |
| **弦-膜与全息主线（玻色弦 → 超弦 → D-膜/M-理论 → AdS/CFT）** | 拓扑 `05–06` + 代几 `09–11` + 数论 `02, 07` → 本书 `01 → 02 → 06 → 07 → 08 → 09` |
| **魔群月光（VOA 与 Borcherds 证明）** | 数论 `07, 07s3` + 抽象代数 `08` → 本书 `01 → 06 → 01s` |

---

## 目录

编号留有空位，便于日后增补。

### 第一部分：共形场论与超对称桥梁

1. [二维共形场论：Virasoro 代数、OPE、鬼场与模不变性](docs/01-two-dimensional-cft.md)：Witt 与 Virasoro 代数、径向有序与 Wick 定理算出 $c=1$ 与 $c=1/2$、顶点算符共形权 $h=\alpha' k^2/4$、鬼场中心荷 $c_{bc}=-26$ 与 $c_{\beta\gamma}=+11$、环面配分函数与 $\mathrm{SL}_2(\mathbb{Z})$ 模不变性（附 Cardy 熵公式推导）
   - 1s. [顶点算子代数与魔群月光：从格 VOA、轨形到 Borcherds 证明](docs/01s-vertex-operator-algebras-monstrous-moonshine.md)：VOA 公理与 Zhu 定理（$c=24$ 全纯 VOA 特征标 $=J+\dim V_1$）、格 VOA 与 $V_{E_8}$ 的 $248$、Leech 格 VOA 特征标 $j-720$、FLM 轨形构造（扭曲基态权 $3/2$、简并 $2^{12}$，$V^\natural_2=300+98280+98304=196884$，$\operatorname{ch}V^\natural=J$）、Borcherds 证明（no-ghost 定理、魔群李代数 $\dim\mathfrak{m}_{(m,n)}=c(mn)$、分母恒等式 $p^{-1}\prod(1-p^mq^n)^{c(mn)}=J(p)-J(q)$ 与复制公式）、Mathieu/本影月光与模拟模形式导览
2. [高维旋量、Clifford 代数、超对称与 BPS 态](docs/02-supersymmetry-high-dim-spinors.md)：Bott 周期模 8 旋量表（$D=10$ 唯一 Majorana–Weyl 高维壳上匹配 $8=8$）、4D $\mathcal{N}=1$ 超代数与 $\operatorname{Tr}(-1)^F=0$、Grassmann 超空间与 Wess–Zumino 模型、中心荷与 BPS 界 $M\ge\lvert Z\rvert$

### 第二部分：扭量理论

3. [扭量空间、Klein 对应与 Penrose 变换](docs/03-twistor-space-penrose-transform.md)：关联关系 $\omega^A=ix^{AA'}\pi_{A'}$、时空点 $\leftrightarrow$ 射影直线 $L_x\cong\mathbb{CP}^1$、光锥 $\leftrightarrow$ 两直线相交、Penrose 围道积分变换 $H^1(\mathbb{PT}^+,\mathcal{O}(-2s-2))\xrightarrow{\sim}\{\text{零质量自由场}\}$ 与留数算出基本解 $\phi(x)\propto 1/(x-y)^2$
4. [Ward 对应、ADHM 瞬子与 Penrose 非线性引力子](docs/04-ward-correspondence-nonlinear-graviton.md)：自对偶 Yang–Mills = $\alpha$-平面平坦性、Ward 对应双向构造（Birkhoff 分解 + Liouville 定理读出规范势 $A_{AA'}$）、ADHM 瞬子 monad 构造（$8k-3$ 模空间）、Penrose 非线性引力子（扭量复结构形变编码自对偶 Einstein 方程）与 googly 问题
5. [扭量弦论、现代振幅与天球全息导览](docs/05-twistor-strings-amplitudes-celestial.md)：半傅里叶变换、Witten 扭量弦论与 Parke–Taylor MHV 共线性定理、超 Calabi–Yau 条件 $c_1(\mathbb{CP}^{3|4})=4-4=0$、RSV 公式与 Ambitwistor 弦论、动量扭量与振幅多面体、天球全息 Mellin 变换与 $w_{1+\infty}$ 软引力子代数

### 第三部分：弦论、D-膜与全息对偶

6. [玻色弦：Polyakov 作用量、临界维数 $D=26$ 与引力子涌现](docs/06-bosonic-string-polyakov-critical-dim.md)：Nambu–Goto 与 Polyakov 作用量、Diff+Weyl 对称性、光锥零点能（$\zeta(-1)=-1/12$）与鬼场中心荷双路锁死 $D=26$、闭弦无质量谱（$G_{\mu\nu}+B_{\mu\nu}+\Phi$）、一圈 $\beta$-函数推出爱因斯坦场方程 $R_{\mu\nu}=0$
7. [超弦理论：RNS 世界面超对称、GSO 投影与五种十维超弦](docs/07-superstrings-gso-five-theories.md)：RNS 超对称与 $D=10$、NS（玻色子/$a_{\mathrm{NS}}=1/2$）与 R（费米子/$a_{\mathrm{R}}=0$，零模生成 10D Clifford 代数）扇区、GSO 投影一箭三雕（砍快子 + Jacobi 恒等式 $8_v=8_s$ + 模不变）、IIA/IIB/I/杂化 $\mathrm{SO}(32)$/杂化 $E_8\times E_8$ 总表、16 维偶自对偶格与 Green–Schwarz 反常消除（$\dim G=496$）
8. [D-膜、$T$/$S$-对偶网与十一维 M-理论](docs/08-d-branes-dualities-m-theory.md)：闭弦 $T$-对偶 $R\leftrightarrow\alpha'/R$、开弦 Neumann$\leftrightarrow$Dirichlet 翻转诞生 D$p$-膜、DBI+CS 作用量与 $N$ 层膜涌现 $\mathrm{U}(N)$ 规范场、IIB $\mathrm{SL}(2,\mathbb{Z})$ $S$-对偶、Type IIA D0-膜塔在 $g_s\to\infty$ 长出第 11 维 $R_{11}=g_s\ell_s$ 与 M-理论大统一
9. [Calabi–Yau 紧化、AdS/CFT 对偶与黑洞微观熵](docs/09-calabi-yau-compactification-ads-cft.md)：10D $\to$ 4D CY$_3$ 紧化字典（模场、净代数 $\frac{1}{2}\lvert\chi\rvert$、镜像对称与通量景观）、$N$ 层 D3-膜开/闭弦双视角导出 Maldacena $\mathrm{AdS}_5/\mathrm{CFT}_4$ 对偶（GKPW、$\Delta(\Delta-4)=m^2 L^2$、Ryu–Takayanagi 纠缠熵）、Strominger–Vafa D1–D5–P 极值黑洞熵计数（Cardy 公式精确给出 $S=2\pi\sqrt{Q_1Q_5 n}$）

---

## 与其他书的接口

- **数学上游**：[拓扑学](../topology/README.md)第 5–6 章（纤维丛、$\mathcal{O}(n)$、BPST 瞬子、Chern–Weil 与指标定理）；[代数几何](../algebraic-geometry/README.md)第 9–11 章（复流形、层上同调、$\mathbb{CP}^1$ 线丛上同调、Kähler/Hodge 菱形、Calabi–Yau 与镜像对称）；[数论与自守形式](../number-theory/README.md)第 2 章（$\zeta(-1)=-1/12$）、第 7 章（$\mathrm{SL}_2(\mathbb{Z})$ 模形式与 $\eta(\tau)$）与第 21 章（基本域 $\mathcal{F}$）。
- **物理上游**：[量子场论与标准模型](../qft-sm/README.md)第 4–6 阶段与第 7 阶段（旋量螺旋度与 $\mathcal{N}=4$ SYM）、第 8 阶段（量子引力候选地图）；[广义相对论](../general-relativity/README.md)第 1–5、7、13 章（微分形式、Weyl 曲率、EH 作用量、因果结构与黑洞热力学）。
- **魔群月光专题**：本书[第 1s 章](docs/01s-vertex-operator-algebras-monstrous-moonshine.md)与[数论第 7s3 章](../number-theory/docs/07s3-modular-functions-hauptmoduln-lattice-theta-series.md)（Hauptmoduln、偶幺模格 Theta 级数、Conway–Norton 猜想的模形式陈述）、[抽象代数第 8 章](../abstract-algebra/docs/08-finite-simple-groups-sporadic-monster.md)（有限单群分类、Leech 格与 Conway 群、魔群与 Griess 代数）构成三章系列：数论给模函数，代数给群，本章用顶点算子代数把两者装进同一个空间 $V^\natural$ 并走完 Borcherds 证明。
