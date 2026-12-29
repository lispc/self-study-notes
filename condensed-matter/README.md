# 凝聚态物理入门导论

> 面向有本科量子力学基础的自学者（量子力学基础需要补的话，见[量子力学书](../quantum-mechanics/README.md)）。主线观点：**凝聚态物理是场论思想的应用现场**——声子是场量子化、Fermi 液体是准粒子、超导是自发对称性破缺、临界现象是重整化群。本书与[量子场论与标准模型](../qft-sm/README.md)的笔记大量互相引用。
>
> 参考书主线：Kittel《固体物理导论》打底 + Ashcroft & Mermin 查细节；拓扑部分参考 Asbóth 短讲义、Bernevig《Topological Insulators》。

---

## 目录

### 第〇部分：多体量子力学工具箱（前置语言）

前置语言（二次量子化、线性响应与 Kubo 公式）已移至[量子力学书](../quantum-mechanics/README.md)的第 09、10 篇。

### 第一部分：结构与无相互作用电子（骨架）

1. [晶体结构](docs/01-crystal-structure.md)：晶格与基元、倒格子、Brillouin 区、X 射线衍射
2. [晶格振动与声子](docs/02-lattice-vibrations-phonons.md)：单/双原子链、声子量子化、热容（Einstein/Debye）
3. [金属自由电子气](docs/03-free-electron-gas.md)：Drude、Sommerfeld、费米海与态密度
4. [能带论](docs/04-band-theory.md)：Bloch 定理、近自由电子、紧束缚、金属/绝缘体判据
5. [半导体浅尝](docs/05-semiconductors.md)：有效质量、载流子统计、pn 结

### 第二部分：相互作用、序与相变（核心物理）

6. [相互作用电子气](docs/06-interacting-electron-gas.md)：Hartree–Fock、屏蔽与等离激元、Fermi 液体（[补充材料：费米液体补全——动理学方程、求和规则、不稳定性与 Luttinger 定理](docs/06s-fermi-liquid-toolbox.md)）
7. [磁性](docs/07-magnetism.md)：交换作用、Ising/Heisenberg 模型、平均场、自旋波（[补充材料：为什么铁有磁性而铜、铝没有](docs/07s-why-iron-magnetic.md)）
8. [超导](docs/08-superconductivity.md)：London 方程、Cooper 对、BCS、作为"光子获质量"的迈斯纳效应
9. [相变与临界现象](docs/09-phase-transitions-criticality.md)：Landau 理论、临界指数、普适性、Wilson 重整化群（[补充阅读：二维 Ising 模型——最简单的相变系统及其数学](docs/09s-2d-ising-model.md)）

### 第三部分：现代专题

10. [量子输运浅尝](docs/10-quantum-transport.md)：三个长度尺度、Landauer 公式与接触电阻、点接触的电导量子化、弱局域化与 Anderson 标度理论
11. [量子 Hall 效应](docs/11-quantum-hall-effect.md)：Landau 能级、精确量子化、边缘态、Laughlin 论证（[补充材料：分数量子霍尔效应与任意子](docs/11s-fractional-quantum-hall.md)）
12. [拓扑物态入门](docs/12-topological-phases.md)：Berry 相、SSH 模型、TKNN/Chern 数、拓扑绝缘体（[补充材料：拓扑序——长程纠缠、规范结构与弦网](docs/12s-topological-order.md)）
13. [强关联浅尝](docs/13-strong-correlations.md)：Mott 绝缘体、Hubbard 模型、超交换、高温超导悬案（[补充材料：一维的无费米面世界——Luttinger 液体与玻色化](docs/13s-luttinger-liquid.md)）

> 注：原第四部分“多电子问题怎么算——近似阶梯（FCI/MP2/CCSD(T)/DFT/GW/DMFT/CASSCF/激发态/DMRG/嵌入/QMC/ML 势）”共 11 篇已独立成书，见[计算多体物理与量子化学](../computational-many-body/README.md)。

## 与量子力学书、QFT 书、计算多体书的接口

- [二次量子化](../quantum-mechanics/docs/09-second-quantization.md)（量子力学书第 09 篇）←→ [谐振子代数解法](../quantum-mechanics/docs/04-harmonic-oscillator-ladder.md)、[标量场量子化](../qft-sm/docs/stage-04-qft-core/01-scalar-field-quantization.md)
- [线性响应与 Kubo 公式](../quantum-mechanics/docs/10-linear-response-kubo.md)（量子力学书第 10 篇）←→ [微扰论](../quantum-mechanics/docs/07-perturbation-theory.md)（含时微扰论与费米黄金定则是 Kubo 公式的直接前身）
- 第 2 章（声子）←→ [谐振子代数解法](../quantum-mechanics/docs/04-harmonic-oscillator-ladder.md)、[标量场量子化](../qft-sm/docs/stage-04-qft-core/01-scalar-field-quantization.md)
- 第 6 章（Fermi 液体）←→ [一圈修正与重整化](../qft-sm/docs/stage-04-qft-core/06-one-loop-renormalization.md)（准粒子与穿衣粒子）
- 第 7、8 章（磁性、超导）←→ 自发对称性破缺、Goldstone、希格斯机制（[电弱统一](../qft-sm/docs/stage-06-standard-model/02-electroweak-unification.md)）
- 第 9 章（重整化群）←→ [Wilson 有效理论视角](../qft-sm/docs/stage-04-qft-core/06-one-loop-renormalization.md)
- 下游计算方法：第 4、6、13 章（能带论、Hartree–Fock、强关联）直接衔接独立新书[计算多体物理与量子化学](../computational-many-body/README.md)（FCI/CCSD(T)/DFT/GW/DMFT/DMRG/QMC）。
