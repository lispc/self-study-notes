# 计算多体物理与量子化学

> 面向已学过[量子力学](../quantum-mechanics/README.md)（尤其二次量子化、微扰论与变分法）和[凝聚态物理](../condensed-matter/README.md)前两部分（能带论与相互作用电子气）的自学者。本书原为凝聚态书的第四部分，现独立成书，专注回答一个核心问题：**面对电子数 $N \sim 10$ 到 $10^{23}$ 的多电子薛定谔方程，从头算（*ab initio*）物理学家与量子化学家如何一步步绕过指数墙，搭起从精确解到 DFT、格林函数、张量网络、QMC 与机器学习势的完整方法阶梯**。
>
> 参考主线教材：Szabo & Ostlund《Modern Quantum Chemistry》；Helgaker–Jørgensen–Olsen《Molecular Electronic-Structure Theory》；Martin《Electronic Structure》；Schollwöck《The Density-Matrix Renormalization Group in the Age of Matrix Product States》。

---

## 目录

编号留有空位，便于日后增补分子动力学、量子嵌入新算法与 AI4Science 专题。

### 第一部分：精确解与波函数方法（量子化学主线）

1. [多电子问题与精确解](docs/01-exact-methods-fci-ed.md)：基组、Slater–Condon 规则、FCI 与指数墙、$\mathrm{H}_2$ 显微镜、ED 与符号问题
   - 1s. [高斯基组与双体积分求值](docs/01s-gaussian-integrals.md)：高斯乘积定理、$(ss\lvert ss)$ 闭式、压缩/Schwarz 筛选/密度拟合（RI）与 Kato 尖点条件
2. [HF 之后：相关能、MP2 与耦合簇](docs/02-post-hf-mp2-cc.md)：相关能、Brillouin 定理与 MP2、Goldstone 图、大小一致性、耦合簇 $\mathrm{CCSD(T)}$ 黄金标准

### 第二部分：密度泛函与多体格林函数（固体电子结构主线）

3. [密度泛函理论（DFT）](docs/03-dft.md)：Hohenberg–Kohn、Kohn–Sham、泛函阶梯（LDA/GGA/杂化）、能隙问题与失灵清单
4. [超越 DFT：GW 与 DMFT](docs/04-beyond-dft-gw-dmft.md)：格林函数与 Dyson 方程、屏蔽自能 GW、动力学平均场 DMFT、方法地图

### 第三部分：强静态相关、激发态、张量网络与采样

5. [多参考与 CASSCF](docs/05-multireference-casscf.md)：活性空间、静态相关的正面强攻、CASPT2/NEVPT2、磁交换常数接口
6. [激发态方法](docs/06-excited-states.md)：线性响应与 RPA、EOM-CC、TD-DFT 与 Casida 方程、Bethe–Salpeter 方程
7. [DMRG 与张量网络](docs/07-dmrg-tensor-networks.md)：纠缠面积律、矩阵乘积态（MPS）、扫掠变分与化学活性空间
8. [嵌入方法](docs/08-embedding-methods.md)：QM/MM、DFT+U、子系统 DFT、DMET——分而治之的跨尺度框架
9. [量子蒙特卡洛（QMC）](docs/09-qmc.md)：VMC 与 Slater–Jastrow、DMC 虚时投影、符号问题与固定节点近似、Ceperley–Alder 电子气数据
10. [从半经验到力场与机器学习势](docs/10-semiempirical-ml.md)：半经验方法（xTB）、分子力场、神经网络波函数与 ML 势

## 与其他书的接口

- 上游是[量子力学](../quantum-mechanics/README.md)（第 05s 篇 Slater 行列式、第 07/07s/07s2 篇微扰/变分/显关联波函数、第 09 篇二次量子化、第 10 篇线性响应）与[凝聚态物理](../condensed-matter/README.md)（第 04 章能带论、第 06 章相互作用电子气与 Hartree–Fock、第 13 章强关联 Hubbard 模型）。
- 与[量子场论与标准模型](../qft-sm/README.md)：第 2 章的 Goldstone/连接簇定理对应费曼图与连通图，第 4 章的 Dyson 方程与自能对应一圈重整化，第 9 章 QMC 的符号问题对应格点场论有限密度符号问题。
- 与[热力学与统计物理](../thermal-physics/README.md)：第 9 章的虚时投影与重要采样和统计物理 Monte Carlo 系综采样同源。
