# Ising 模型与平均场：一维精确解、平均场近似与涨落判据

> 路线图位置：第 4 部分（相互作用与相变入门）· 第 23 章
> 前置知识：[第 8 章](08-canonical-ensemble.md)（正则系综、配分函数与自由能）、[第 17 章](17-fluctuation-theory.md)（涨落理论、关联函数与涨落–响应关系）、第 22 章（相互作用经典气体与 van der Waals 方程）。
> 学习目标：理解 Ising 模型为何是统计物理的“果蝇”（单轴铁磁体、格点气体与二元合金的精确映射）及其 $\mathbb{Z}_2$ 自旋翻转对称性；掌握一维 Ising 模型的传递矩阵精确解（自由能、零场磁化与两点关联长度）；通过 Peierls 能量–熵论证理解为何一维无有限温相变而二维有相变（二维 Onsager 精确解见[凝聚态书 9s](../../condensed-matter/docs/09s-2d-ising-model.md)）；从 Weiss 分子场与 Gibbs–Bogoliubov 变分不等式两条路径推导平均场自洽方程、临界温度与四个平均场临界指数；通过 Landau–Ginzburg 自由能导出 Ginzburg 判据与上临界维数 $d_c = 4$，明确平均场理论的适用边界。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**Ising 模型把多体相互作用削减到极致——仅留格点二值自旋 $s_i = \pm 1$、最近邻耦合与 $\mathbb{Z}_2$ 翻转对称性——却精确覆盖了铁磁体、气液相变与二元合金三类物理系统；一维传递矩阵证明零场有限温下毫无相变，Peierls 能量–熵竞争揭示维数 $d = 2$ 才是长程序存活的门槛；平均场理论通过忽略空间涨落给出普适临界指数（$\beta = 1/2,\ \gamma = 1,\ \delta = 3,\ \alpha = 0$），而 Ginzburg 判据以一记反问划定了它的生死线——只有在 $d \gt 4$ 时临界涨落才真正退场，三维世界里的真实临界现象必须走向标度理论与重整化群。**

## 2. Ising 模型：统计物理的“果蝇”与 $\mathbb{Z}_2$ 对称性

### 2.1 哈密顿量与自发对称破缺的定义

第 22 章处理的相互作用气体仍属于连续空间中的复杂积分问题；要直击相变与临界现象的数学本质，统计物理需要一个剥离一切非本质细节的最小模型。在 $d$ 维晶格（总格点数 $N$、配位数 $q$）的每个格点 $i$ 上放置一个经典二值自旋变量 $s_i \in \{+1, -1\}$，**Ising 模型**的哈密顿量定义为

$$\boxed{\;H = -J \sum_{\langle ij\rangle} s_i s_j - h \sum_{i=1}^{N} s_i\;}$$

其中 $\langle ij\rangle$ 表示对所有最近邻键求和（每根键只计一次，总键数为 $\frac{1}{2} N q$）；$J \gt 0$ 为**铁磁耦合**（同向排列降低能量，反向排列升高能量），$J \lt 0$ 为反铁磁耦合；$h$ 为外磁场（已把单个磁矩 $\mu$ 吸收进 $h$，使其具有能量量纲）。

当外场 $h = 0$ 时，哈密顿量在全体自旋同时翻转的操作 $s_i \to -s_i$（$\forall i$）下严格不变，称为全局 **$\mathbb{Z}_2$ 对称性**。对任意有限尺寸系统（$N \lt \infty$），这一对称性迫使每个位形 $\{s_i\}$ 与其翻转位形 $\{-s_i\}$ 拥有完全相同的 Boltzmann 权重，因此零场磁化强度严格为零：$\langle s_i\rangle_{N, h=0} = 0$。

由此可见，有限系统的配分函数 $Z_N(T, h) = \sum_{\{s_i\}} e^{-\beta H}$ 是有限项正指数之和，对 $(T, h)$ 处处解析，**不可能出现数学奇异性**。真正的相变与自发对称破缺只存在于热力学极限 $N \to \infty$ 中，**自发磁化强度**必须按不可交换的双重极限定义：

$$\boxed{\;m_0(T) \equiv \lim_{h \to 0^+} \lim_{N \to \infty} \frac{1}{N} \sum_{i=1}^{N} \langle s_i\rangle_{N, h}\;}$$

若先取 $h \to 0^+$ 再取 $N \to \infty$，结果恒为零；只有先取 $N \to \infty$ 再撤去无穷小对称破缺场 $h \to 0^+$，低温下的系统才能被“锁”在 $+m_0(T)$ 的遍历分量中，体现出 $\mathbb{Z}_2$ 自发对称破缺。

### 2.2 为什么 Ising 模型是统计物理的“果蝇”

生物学用果蝇研究普适遗传规律，统计物理用 Ising 模型研究相变，不仅因为它最简单，更因为至少三类表面截然不同的物理系统可以**精确映射**到同一个 Ising 哈密顿量：

1. **单轴各向异性铁磁体**：晶体场把局域磁矩强烈钉扎在某一易轴（$\pm \hat{z}$）上，相邻磁矩通过量子交换相互作用耦合（见[凝聚态书第 7 章](../../condensed-matter/docs/07-magnetism.md)），直接得到 $H = -J\sum_{\langle ij\rangle} s_i s_j - h\sum_i s_i$。
2. **格点气体（气–液相变）**：将流体空间划分为 $N$ 个分子大小的格胞，第 $i$ 个格胞的占据数 $n_i \in \{0, 1\}$（硬核排斥禁止双占据），最近邻分子间存在吸引势 $-\varepsilon$（$\varepsilon \gt 0$）。在化学势 $\mu$ 的巨正则系综（[第 10 章](10-grand-canonical-ensemble.md)）中，有效哈密顿量为
   $$H_{\mathrm{LG}} - \mu\sum_{i=1}^{N} n_i = -\varepsilon \sum_{\langle ij\rangle} n_i n_j - \mu\sum_{i=1}^{N} n_i.$$
   作一一对应的变量代换 $n_i = \frac{1 + s_i}{2}$（$s_i = +1$ 表示占据，$s_i = -1$ 表示空位），利用每个格点连有 $q$ 根键，展开得
   $$H_{\mathrm{LG}} - \mu\sum_{i=1}^{N} n_i = E_0 - \frac{\varepsilon}{4}\sum_{\langle ij\rangle} s_i s_j - \left(\frac{\mu}{2} + \frac{q\varepsilon}{4}\right)\sum_{i=1}^{N} s_i, \qquad E_0 \equiv -\frac{Nq\varepsilon}{8} - \frac{N\mu}{2}.$$
   除去与位形无关的常数 $E_0$，格点气体的巨配分函数 $\Xi(T, V, \mu)$ 与 Ising 模型的正则配分函数 $Z(T, h)$ 完全同构，字典为：$J = \varepsilon/4$，$h = \frac{1}{2}(\mu + q\varepsilon/2)$，平均粒子数密度 $\rho = \langle n_i\rangle = \frac{1 + m}{2}$。铁磁体的零场共存线 $h = 0$ 精确对应气–液共存化学势 $\mu_{\mathrm{coex}} = -q\varepsilon/2$，自发磁化 $m_0$ 对应液相与气相的密度差 $\rho_l - \rho_g$，磁化率 $\chi$ 对应等温压缩率 $\kappa_T$！
3. **二元替代合金（A–B 分相或有序化）**：晶格每个格点被 A 原子（$s_i = +1$）或 B 原子（$s_i = -1$）占据，最近邻键能分别为 $\varepsilon_{AA}, \varepsilon_{BB}, \varepsilon_{AB}$。将占据数写成 $n_i^A = \frac{1+s_i}{2}$、$n_i^B = \frac{1-s_i}{2}$，代入总键能与化学势项后同样化为 Ising 模型，其有效耦合为 $J = \frac{1}{4}(2\varepsilon_{AB} - \varepsilon_{AA} - \varepsilon_{BB})$，化学势差 $\mu_A - \mu_B$ 充当外场 $h$。当 $J \gt 0$（同类原子互吸更强）时低温发生相分离；当 $J \lt 0$（异类互吸更强）时低温形成交错有序超晶格。

这一严格同构是“相变普适性”的第一次正面亮相：微观载体千差万别，只要对称性与有效维数相同，临界行为便共享同一套数学。

## 3. 一维 Ising 模型的传递矩阵精确解

### 3.1 传递矩阵构造与配分函数

考虑由 $N$ 个自旋组成、满足周期性边界条件（$s_{N+1} \equiv s_1$）的一维闭合环，记无量纲耦合与外场为

$$K \equiv \beta J = \frac{J}{k_B T}, \qquad B \equiv \beta h = \frac{h}{k_B T}.$$

将每个格点的外场项对称平摊到左右相邻两根键上，正则配分函数可以写成乘积形式：

$$Z_N = \sum_{s_1 = \pm 1}\cdots\sum_{s_N = \pm 1} \prod_{i=1}^{N} \exp\!\left[K s_i s_{i+1} + \frac{B}{2}(s_i + s_{i+1})\right].$$

引入 $2 \times 2$ 实对称**传递矩阵（transfer matrix）** $T$，其矩阵元按基态顺序 $(+1, -1)$ 定义为 $T_{s, s'} \equiv \exp\!\left[K s s' + \frac{B}{2}(s + s')\right]$：

$$T = \begin{pmatrix} T_{+1, +1} & T_{+1, -1} \\ T_{-1, +1} & T_{-1, -1} \end{pmatrix} = \begin{pmatrix} e^{K + B} & e^{-K} \\ e^{-K} & e^{K - B} \end{pmatrix}.$$

对中间自旋指标 $s_2, \dots, s_N$ 求和恰好就是矩阵乘法，而周期性边界条件 $s_{N+1} = s_1$ 对应取矩阵的迹：

$$Z_N = \sum_{s_1 = \pm 1} (T^N)_{s_1, s_1} = \mathrm{Tr}\,(T^N) = \lambda_+^N + \lambda_-^N,$$

其中 $\lambda_\pm$ 是 $T$ 的两个本征值。由特征方程 $\det(T - \lambda I) = \lambda^2 - 2 e^K \cosh B\,\lambda + (e^{2K} - e^{-2K}) = 0$，立即解得

$$\boxed{\;\lambda_\pm = e^K \cosh B \pm \sqrt{e^{2K}\sinh^2 B + e^{-2K}}\;}$$

### 3.2 热力学极限自由能与有限温无相变

由于矩阵 $T$ 的所有元素均为严格正数（对任意有限温度 $T \gt 0$，即 $K \lt \infty$），Perron–Frobenius 定理保证最大本征值非简并且严格占优；从显式公式也可直接看出 $\sqrt{e^{2K}\sinh^2 B + e^{-2K}} \gt 0$，故 $\lambda_+ \gt \lvert\lambda_-\rvert$。取热力学极限 $N \to \infty$ 时 $(\lambda_-/\lambda_+)^N \to 0$，每个自旋的 Helmholtz 自由能严格为

$$\boxed{\;f(T, h) = -k_B T \lim_{N \to \infty} \frac{\ln Z_N}{N} = -k_B T \ln\lambda_+ = -k_B T \ln\!\left(e^{\beta J}\cosh(\beta h) + \sqrt{e^{2\beta J}\sinh^2(\beta h) + e^{-2\beta J}}\right)\;}$$

对 $h$ 求偏导，得到任意温度与外场下的精确磁化强度：

$$m(T, h) = -\left(\frac{\partial f}{\partial h}\right)_T = \frac{\sinh(\beta h)}{\sqrt{\sinh^2(\beta h) + e^{-4\beta J}}}.$$

检验自发磁化：只要 $T \gt 0$，根号内的 $e^{-4\beta J}$ 严格大于零，因此当 $h \to 0^+$ 时分子趋于零而分母保持正值，从而

$$m_0(T) = \lim_{h \to 0^+} m(T, h) = 0 \qquad (\forall\,T \gt 0).$$

只有在绝对零度 $T = 0$（$e^{-4\beta J} = 0$）时，$\lim_{h \to 0^+} m = +1$。与此同时，自由能 $f(T, h)$ 对一切 $T \gt 0$ 都是无限次可微的解析函数——这无可辩驳地证明：**一维短程 Ising 模型在任何有限温度下都不存在相变**（临界点被压到了 $T_c = 0$）。

在零场 $h = 0$ 下，本征值简化为 $\lambda_+ = 2\cosh K$、$\lambda_- = 2\sinh K$，由此顺手读出三个重要热力学量：
- **零场自由能与内能**：$f(T, 0) = -k_B T\ln(2\cosh\beta J)$，$u(T, 0) = \frac{\partial(\beta f)}{\partial\beta} = -J\tanh(\beta J)$；
- **零场定场比热**：$c_h(T) = \left(\frac{\partial u}{\partial T}\right)_{h=0} = k_B (\beta J)^2 \operatorname{sech}^2(\beta J)$，呈现平滑无奇异性的 Schottky 单峰；
- **零场等温磁化率**：
  $$\chi(T) = \left.\frac{\partial m}{\partial h}\right\rvert_{h=0} = \beta e^{2\beta J} = \frac{1}{k_B T} e^{2J/(k_B T)}.$$
  低温下 $\chi(T)$ 按指数发散，预告着 $T = 0$ 处存在一个本性奇点般的零温临界点。

### 3.3 精确两点关联函数与关联长度

为了看清一维链中自旋究竟在多大尺度上保持一致，我们在零场 $h = 0$ 下精确计算相距 $r$ 个格点的两点关联函数 $G(r) \equiv \langle s_0 s_r\rangle$（热力学极限 $N \to \infty$，周期链具平移不变性，不妨取 $r \ge 0$）。

用 Pauli 矩阵 $\sigma_z = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$ 把自旋取值 $s = \pm 1$ 写成矩阵算符，则 $s_0 s_r$ 的系综平均可以直接表示为传递矩阵乘积的迹：

$$\langle s_0 s_r\rangle = \frac{1}{Z_N}\sum_{\{s_i\}} s_1 \left(\prod_{i=1}^{r} T_{s_i, s_{i+1}}\right) s_{r+1} \left(\prod_{j=r+1}^{N} T_{s_j, s_{j+1}}\right) = \frac{\mathrm{Tr}\!\left(\sigma_z T^r \sigma_z T^{N-r}\right)}{\mathrm{Tr}\,(T^N)}.$$

当 $h = 0$ 时，$T = \begin{pmatrix} e^K & e^{-K} \\ e^{-K} & e^K \end{pmatrix}$ 的两个正交归一化本征矢恰好是

$$\lvert +\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ 1 \end{pmatrix}\ (\lambda_+ = 2\cosh K), \qquad \lvert -\rangle = \frac{1}{\sqrt{2}}\begin{pmatrix} 1 \\ -1 \end{pmatrix}\ (\lambda_- = 2\sinh K).$$

关键在于 $\sigma_z$ 恰好把这两个本征态互换：$\sigma_z\lvert +\rangle = \lvert -\rangle$，$\sigma_z\lvert -\rangle = \lvert +\rangle$。在该本征基下展开迹：

$$\langle s_0 s_r\rangle = \frac{\langle +\rvert \sigma_z T^r \sigma_z\lvert +\rangle\,\lambda_+^{N-r} + \langle -\rvert \sigma_z T^r \sigma_z\lvert -\rangle\,\lambda_-^{N-r}}{\lambda_+^N + \lambda_-^N} = \frac{\lambda_-^r \lambda_+^{N-r} + \lambda_+^r \lambda_-^{N-r}}{\lambda_+^N + \lambda_-^N}.$$

固定距离 $r$ 并取热力学极限 $N \to \infty$，分母与分子同除 $\lambda_+^N$，利用 $(\lambda_-/\lambda_+)^{N-2r} \to 0$，得精确结果：

$$\boxed{\;\langle s_0 s_r\rangle = \left(\frac{\lambda_-}{\lambda_+}\right)^r = (\tanh\beta J)^r = e^{-r/\xi}\;}$$

由此立即读出一维 Ising 模型的精确**关联长度**（以晶格常数为单位）：

$$\boxed{\;\xi(T) = -\frac{1}{\ln(\tanh\beta J)} = \frac{1}{\ln(\coth\beta J)}\;}$$

物理图像一目了然：
- 高温时（$\beta J \ll 1$），$\tanh(\beta J) \approx \beta J$，$\xi \to 0$，自旋几乎毫无关联；
- 低温时（$\beta J \gg 1$），$\tanh(\beta J) \approx 1 - 2e^{-2\beta J}$，故 $\xi(T) \approx \frac{1}{2} e^{2\beta J}$——虽然在有限温下关联长度可以极其庞大，但只要 $T \gt 0$ 它永远有限，距离超过 $\xi$ 后自旋便彼此遗忘，因此不可能建立贯穿整个系统的长程序；
- 检验[第 17 章](17-fluctuation-theory.md)的涨落–响应求和规则：
  $$\chi = \beta \sum_{r = -\infty}^{\infty} \langle s_0 s_r\rangle = \beta\left(1 + 2\sum_{r=1}^{\infty} (\tanh K)^r\right) = \beta\,\frac{1 + \tanh K}{1 - \tanh K} = \beta e^{2K},$$
  与前文自由能二阶导的结果分毫不差！

## 4. 维度分水岭：Peierls 能量–熵论证

传递矩阵虽然给出了精确答案，却容易让人误以为一维无相变只是代数巧合。1936 年 Rudolf Peierls 提出的能量–熵竞争论证，直击了**空间维数**为何决定相变生死这一物理核心。

### 4.1 一维：点状畴壁导致熵恒赢

考虑一条含 $N$ 个自旋、处于完全铁磁基态（全体 $s_i = +1$）的一维链。现在引入一个**畴壁（domain wall）**：选定某根键，将其右侧全部自旋翻转成 $-1$。
- **能量代价**：仅有这一根键从平行翻成反平行，能量升高 $\Delta E = 2J$，**与系统尺寸 $N$ 无关**；
- **熵增益**：畴壁可以放在 $N - 1$ 根键中的任意位置，宏观熵增加 $\Delta S = k_B \ln N$。

由此 Helmholtz 自由能的变化为

$$\Delta F = \Delta E - T\Delta S = 2J - k_B T\ln N.$$

对**任意** $T \gt 0$，只要系统足够大（$N \gt e^{2\beta J}$），必有 $\Delta F \lt 0$！引入畴壁反而降低自由能，因此一维链在热力学极限下必然自发涌现密度 $\sim e^{-2\beta J}$ 的畴壁气体，把整条链切碎成平均长度为 $\sim e^{2\beta J}$（恰好匹配关联长度 $\xi$）的正负交替磁畴，任何有限温度下长程序都被热熵彻底摧毁。

### 4.2 二维：线状围道使自由能变号

将同一个 Ising 模型搬到二维方格子上，局势彻底逆转。固定样本外边界的所有自旋为 $+1$，若要在体内翻转出一块连通的 $-1$ 岛屿，它必须被对偶晶格上一条周长为 $L$（偶整数，$L \ge 4$）的**闭合畴壁（围道）**包围：
- **能量代价**：围道每走一步就切断一根铁磁键，故能量代价与周长成正比，
  $$\Delta E(L) = 2 J L;$$
- **熵增益**：从给定起点出发、长度为 $L$ 的自回避闭合围道总数至多按指数增长 $N(L) \sim \mu^L$（每一步至多 $3$ 个非折返方向，故有效连通常数满足 $\mu \le 3$，方格子精确渐近值 $\mu \approx 2.638$）。其构型熵同样与周长 $L$ 成正比：
  $$\Delta S(L) \approx k_B L \ln \mu.$$

于是翻转出一块周长为 $L$ 的反向磁畴所需的自由能变化为

$$\boxed{\;\Delta F(L) = 2 J L - k_B T\,L\ln\mu = (2J - k_B T\ln\mu)\,L\;}$$

注意这里与一维的本质区别：**能量与熵现在都是 $L$ 的同阶线性函数，可以直接拔河！**
- 当温度足够低，即 $k_B T \lt \frac{2J}{\ln\mu}$ 时，括号系数为正，$\Delta F(L) \gt 0$ 且随 $L$ 线性增长。大尺寸反向岛屿受到指数压制 $e^{-\beta\Delta F(L)}$，零星的小岛屿不足以推翻主体磁化，从而在有限温下稳稳保住长程铁磁序 $m_0(T) \gt 0$；
- 当温度升高至 $k_B T \gtrsim \frac{2J}{\ln\mu}$ 时，熵项反超能量项，$\Delta F(L)$ 变号，任意大尺寸的畴壁开始增殖并贯通全空间，长程序瓦解为顺磁相。

推广到任意维数 $d$：线度为 $R$ 的磁畴界面积为 $R^{d-1}$，能量代价 $\propto J R^{d-1}$。唯有在 $d = 1$ 时界面是零维的点（能量不随 $R$ 增长），因此 **$d_{\mathrm{lc}} = 1$ 是具有离散 $\mathbb{Z}_2$ 对称性的 Ising 模型的下临界维数**，$d = 2$ 是出现有限温相变的最低维数。

> **分工提示**：二维方格子 Ising 模型的严格 Peierls 组合上界证明、Kramers–Wannier 对偶精确临界温度 $\sinh(2\beta_c J) = 1$（$k_B T_c/J = 2/\ln(1+\sqrt{2}) \approx 2.269$）以及 Onsager（1944）与 Yang（1952）精确解的完整骨架，已单列于[凝聚态书 9s：二维方格子 Ising 模型](../../condensed-matter/docs/09s-2d-ising-model.md)，本篇不再重复，下文转向适用于任意维数的平均场理论及其失效判据。

## 5. 平均场近似：Weiss 分子场与变分推导

二维以上（特别是现实世界的三维）Ising 模型迄今没有封闭解析解。**平均场近似（mean-field theory, MFT）**是最基础也最具普适性的解析框架——下面先用直观的 Weiss 分子场法导出它，再用 Gibbs–Bogoliubov 变分不等式赋予其严格的数学地位。

### 5.1 途径一：Weiss 分子场（截断二阶涨落）

设均匀磁化强度为 $m \equiv \langle s_i\rangle$，将每个格点自旋拆成平均值与涨落之和：$s_i = m + \delta s_i$。展开最近邻耦合项：

$$s_i s_j = (m + \delta s_i)(m + \delta s_j) = -m^2 + m(s_i + s_j) + \delta s_i\,\delta s_j.$$

**平均场的核心近似**是直接忽略涨落的二阶关联项 $\delta s_i\,\delta s_j$。注意到共有 $\frac{1}{2} N q$ 根最近邻键，且每个格点 $s_i$ 参与了 $q$ 根键的求和，代回 Ising 哈密顿量立即得到彼此解耦的有效单自旋哈密顿量：

$$H_{\mathrm{MF}} = \frac{1}{2} N q J m^2 - \sum_{i=1}^{N} h_{\mathrm{eff}}\,s_i, \qquad h_{\mathrm{eff}} \equiv q J m + h.$$

这里 $h_{\mathrm{eff}}$ 称为 **Weiss 有效分子场**：每个自旋不再逐个“看清”周围邻居的瞬时涨落，而是只感受到外场 $h$ 与周围 $q$ 个邻居提供的平均内场 $qJm$。由于各格点完全独立，配分函数瞬间因子化：

$$Z_{\mathrm{MF}} = e^{-\frac{1}{2}\beta N q J m^2}\big[2\cosh(\beta h_{\mathrm{eff}})\big]^N, \qquad f_{\mathrm{MF}}(m) = \frac{1}{2} q J m^2 - k_B T \ln\!\Big(2\cosh\big[\beta(q J m + h)\big]\Big).$$

计算该有效系综下的单自旋平均磁矩 $\langle s_i\rangle_{\mathrm{MF}} = \tanh(\beta h_{\mathrm{eff}})$，要求它与预设的 $m$ 相等（等价于极值条件 $\frac{\partial f_{\mathrm{MF}}}{\partial m} = 0$），即得著名的**平均场自洽方程**：

$$\boxed{\;m = \tanh\!\Big[\beta(q J m + h)\Big]\;}$$

### 5.2 途径二：Gibbs–Bogoliubov 变分不等式

Weiss 分子场看似只是粗暴丢弃了 $\delta s_i\,\delta s_j$，而变分法能精确说明平均场近似究竟在最小化什么。

任取一个可精确求解的试探哈密顿量 $H_0$，记 $H = H_0 + \Delta H$，其配分函数与自由能分别为 $Z_0$ 与 $F_0 = -k_B T\ln Z_0$。将真实配分函数改写为在 $H_0$ 正则系综下的期望：

$$Z = \sum_{\{s_i\}} e^{-\beta H_0}\,e^{-\beta\Delta H} = Z_0\,\left\langle e^{-\beta(H - H_0)}\right\rangle_0 \ge Z_0\,e^{-\beta\langle H - H_0\rangle_0},$$

最后一步应用了凸函数 $e^x$ 的 **Jensen 不等式** $\langle e^X\rangle_0 \ge e^{\langle X\rangle_0}$。两边取 $-k_B T\ln$，便得到统计力学中极为有力的 **Gibbs–Bogoliubov（Bogoliubov–Feynman）变分不等式**：

$$\boxed{\;F \le F_{\mathrm{var}} \equiv F_0 + \langle H - H_0\rangle_0\;}$$

现在选取最简单的无关联单自旋试探哈密顿量 $H_0 = -\eta \sum_{i=1}^{N} s_i$，其中 $\eta$ 为待优化的变分参数。在 $H_0$ 的系综下，各格点严格独立：
- 试探自由能：$F_0 = -N k_B T \ln(2\cosh\beta\eta)$；
- 单自旋均值：$m \equiv \langle s_i\rangle_0 = \tanh(\beta\eta)$；
- 键关联因子化：$\langle s_i s_j\rangle_0 = \langle s_i\rangle_0 \langle s_j\rangle_0 = m^2$（$i \neq j$）。

因此每个自旋的变分自由能上界为

$$f_{\mathrm{var}}(\eta) = \frac{F_{\mathrm{var}}}{N} = -k_B T \ln(2\cosh\beta\eta) - \frac{1}{2} q J m^2 - (h - \eta) m.$$

对变分参数 $\eta$ 求极小值，利用 $\frac{\mathrm{d}}{\mathrm{d}\eta}\big[-k_B T\ln(2\cosh\beta\eta)\big] = -\tanh(\beta\eta) = -m$：

$$\frac{\partial f_{\mathrm{var}}}{\partial\eta} = -m - q J m\frac{\mathrm{d}m}{\mathrm{d}\eta} + m - (h - \eta)\frac{\mathrm{d}m}{\mathrm{d}\eta} = (\eta - q J m - h)\frac{\mathrm{d}m}{\mathrm{d}\eta} = 0.$$

因为 $\frac{\mathrm{d}m}{\mathrm{d}\eta} = \beta\operatorname{sech}^2(\beta\eta) \gt 0$，最优变分场唯一确定为 $\eta = q J m + h$，代回 $m = \tanh(\beta\eta)$ 再次得到完全相同的自洽方程 $m = \tanh[\beta(qJm + h)]$！这赋予平均场清晰的几何意义：**在所有无空间关联的乘积概率分布族中，平均场解是给出最紧自由能上界的最佳近似**。

更进一步，通过 $\beta\eta = \operatorname{artanh} m = \frac{1}{2}\ln\frac{1+m}{1-m}$ 与 $\ln(2\cosh\beta\eta) = \ln 2 - \frac{1}{2}\ln(1-m^2)$ 消去 $\eta$，可以把变分自由能直接写成序参量 $m$ 的显式函数：

$$f_{\mathrm{var}}(m) = -\frac{1}{2} q J m^2 - h m + k_B T \left[\frac{1+m}{2}\ln\frac{1+m}{2} + \frac{1-m}{2}\ln\frac{1-m}{2}\right].$$

前两项是平均场能量，方括号乘以 $k_B T$ 恰好是 $-T s_{\mathrm{mix}}(m)$（由二项分布 Stirling 公式得到的 $N$ 个自旋实现净磁化 $m$ 的组合熵，见[第 6 章](06-probability-and-counting.md)）。

### 5.3 临界温度与四个平均场临界指数

令外场 $h = 0$，考察自洽方程 $m = \tanh(\beta q J m)$。显然 $m = 0$ 恒为解。因 $\tanh x$ 在 $x \gt 0$ 严格上凸且原点斜率为 $1$：
- 当 $\beta q J \le 1$ 时，曲线 $y = \tanh(\beta q J m)$ 除原点外不与直线 $y = m$ 相交，仅有顺磁解 $m = 0$；
- 当 $\beta q J \gt 1$ 时，原点处斜率超过 $1$，$m = 0$ 变为自由能极大值（不稳定），同时对称分岔出一对稳定的铁磁解 $\pm m_0(T)$。

因此平均场预言的**临界温度（Curie 温度）**为

$$\boxed{\;k_B T_c = q J\;}$$

引入无量纲约化温度 $t \equiv \frac{T - T_c}{T_c}$。在临界点附近（$\lvert t\rvert \ll 1,\ \lvert m\rvert \ll 1$，$h$ 微小），将 $f_{\mathrm{var}}(m)$ 按 $m$ 幂级数展开（利用 $\ln(1 \pm m) = \pm m - \frac{m^2}{2} \pm \frac{m^3}{3} - \frac{m^4}{4} + \cdots$）：

$$f_{\mathrm{var}}(m) = -k_B T\ln 2 + \frac{1}{2} k_B(T - T_c)\,m^2 + \frac{1}{12} k_B T\,m^4 - h m + O(m^6).$$

这正是从微观统计直接导出的 **Landau 自由能展开**！极值条件 $\frac{\partial f_{\mathrm{var}}}{\partial m} = 0$ 给出临界区状态方程：

$$k_B(T - T_c)\,m + \frac{1}{3} k_B T\,m^3 = h.$$

由此一口气解出全部四个热力学临界指数（注意：物理文献习惯同时用 $\beta$ 表示逆温 $1/(k_B T)$ 与自发磁化临界指数，下文推导显式写 $k_B T$ 以免混淆）：

1. **自发磁化指数 $\beta$**（$h = 0,\ t \to 0^-$）：舍去不稳定的 $m = 0$，由 $k_B T_c\,t + \frac{1}{3} k_B T_c\,m_0^2 \approx 0$ 解得
   $$m_0(T) \approx \sqrt{3}\,(-t)^{1/2} \implies \beta = \frac{1}{2}.$$

2. **零场磁化率指数 $\gamma$**（$h \to 0$）：对状态方程关于 $m$ 求导得 $\chi^{-1} = \left(\frac{\partial h}{\partial m}\right)_T = k_B(T - T_c) + k_B T\,m^2$：
   - 高温顺磁相（$T \gt T_c,\ m = 0$）：$\chi_+ = \frac{1}{k_B(T - T_c)} = \frac{1}{k_B T_c}\,t^{-1}$（**Curie–Weiss 定律**）；
   - 低温铁磁相（$T \lt T_c,\ m_0^2 \approx -3t$）：$\chi_- = \frac{1}{k_B T_c(t - 3t)} = \frac{1}{2 k_B T_c}\,(-t)^{-1}$。
   两侧发散指数相同（临界振幅比 $C_+/C_- = 2$），故 $\gamma = 1$。

3. **临界等温线指数 $\delta$**（$T = T_c,\ h \to 0$）：状态方程中线性项消失，只剩 $\frac{1}{3} k_B T_c\,m^3 = h$，即
   $$m = \left(\frac{3 h}{k_B T_c}\right)^{1/3} \implies \delta = 3.$$

4. **零场比热指数 $\alpha$**（$h = 0$）：将平衡解代回 $f_{\mathrm{var}}$：
   - $T \gt T_c$：$f_0(T) = -k_B T\ln 2 \implies c_h^+ = -T\frac{\partial^2 f_0}{\partial T^2} = 0$；
   - $T \lt T_c$：$f_0(T) \approx -k_B T\ln 2 - \frac{3}{4} k_B T_c\,t^2 \implies \lim_{T \to T_c^-} c_h^- = \frac{3}{2} k_B$。
   比热在 $T_c$ 处呈现**有限跳变** $\Delta c_h = \frac{3}{2} k_B$ 而非幂律发散，对应 $\alpha = 0$。

把平均场预言与不同维数的精确/高精度数值结果并排对照，裂痕立刻显现：

| 物理量 / 临界指数 | 平均场理论（任意 $d$） | 1D 精确解（本章） | 2D 方格子精确解（Onsager/Yang） | 3D 简立方 Ising（RG/数值） |
| :--- | :---: | :---: | :---: | :---: |
| 临界温度 $k_B T_c / J$ | $q = 2d$ | $0$（无相变） | $2/\ln(1+\sqrt{2}) \approx 2.269$ | $\approx 4.511$ |
| 比热指数 $\alpha$ | $0$（有限跳变） | — | $0$（对数发散） | $\approx 0.110$ |
| 磁化指数 $\beta$ | $1/2$ | — | $1/8 = 0.125$ | $\approx 0.326$ |
| 磁化率指数 $\gamma$ | $1$ | — | $7/4 = 1.75$ | $\approx 1.237$ |
| 临界等温线指数 $\delta$ | $3$ | — | $15$ | $\approx 4.789$ |

平均场在 $d = 1$ 给出了完全虚假的相变（$k_B T_c = 2J$），在 $d = 2, 3$ 系统性高估了 $T_c$（忽略了倾向于破坏有序的热涨落），更致命的是它对所有维数都吐出同一组与维数无关的临界指数。为什么平均场会失灵？它在什么维数下才会重新变准？

## 6. 平均场何时失效：Ginzburg 判据与上临界维数 $d_c = 4$

检验一个近似理论的最好办法，就是把它忽略掉的东西（此处为**空间涨落**）放回去算一遍，看它相对于保留项究竟是大是小——这就是 1960 年 V. L. Ginzburg 提出的自洽性检验。

### 6.1 Landau–Ginzburg 自由能与高斯关联长度

把均匀序参量 $m$ 推广为随空间缓变的粗粒化局域磁化场 $m(\mathbf{r})$（以晶格常数 $a$ 为微观截断，格胞体积 $a^d$）。当相邻区域磁化不同时，$-J s_i s_j = \frac{1}{2} J (s_i - s_j)^2 - J$ 会额外贡献正比于 $(\nabla m)^2$ 的梯度能量代价。于是 $d$ 维空间的 **Landau–Ginzburg 有效自由能泛函**写作

$$\mathcal{F}[m(\mathbf{r})] = \int \mathrm{d}^d r \left[\frac{c}{2}\big(\nabla m(\mathbf{r})\big)^2 + \frac{r_0}{2} m(\mathbf{r})^2 + \frac{u}{4} m(\mathbf{r})^4 - h(\mathbf{r})\,m(\mathbf{r})\right],$$

其中由前节超立方格子微观展开除以格胞体积 $a^d$，有 $r_0 = \tilde{a} t$（$\tilde{a} = k_B T_c/a^d$）、$u = k_B T_c/(3 a^d)$，以及梯度刚度系数 $c = J a^{2-d} = \frac{k_B T_c}{2d} a^{2-d}$。

零场下在平均场均匀解 $m_0$ 附近做微小空间涨落展开 $m(\mathbf{r}) = m_0 + \delta m(\mathbf{r})$，保留到二阶（**高斯近似**），并转到 Fourier 空间 $\delta m(\mathbf{r}) = \frac{1}{V}\sum_{\mathbf{k}} \delta m_{\mathbf{k}}\,e^{i\mathbf{k}\cdot\mathbf{r}}$：

$$\Delta\mathcal{F}[\delta m] = \frac{1}{2}\int \mathrm{d}^d r \left[c\big(\nabla\delta m\big)^2 + \tilde{r}\,(\delta m)^2\right] = \frac{1}{2 V}\sum_{\mathbf{k}} \left(c k^2 + \tilde{r}\right)\lvert\delta m_{\mathbf{k}}\rvert^2,$$

其中有效刚度系数在 $T_c$ 两侧分别为

$$\tilde{r} = \begin{cases} r_0 = \tilde{a} t, & T \gt T_c\ (m_0 = 0), \\[4pt] r_0 + 3 u m_0^2 = 2\tilde{a}\lvert t\rvert, & T \lt T_c\ (m_0^2 = \tilde{a}\lvert t\rvert / u). \end{cases}$$

利用高斯涨落公式（[第 17 章](17-fluctuation-theory.md)），每个独立模式 $\mathbf{k}$ 按 $P \propto \exp(-\beta\Delta\mathcal{F})$ 满足能量均分，直接给出 **Ornstein–Zernike 涨落谱**：

$$\langle\lvert\delta m_{\mathbf{k}}\rvert^2\rangle = \frac{V k_B T}{c k^2 + \tilde{r}} = \frac{V k_B T / c}{k^2 + \xi^{-2}}.$$

反变换回实空间，$G(\mathbf{r}) \equiv \langle\delta m(\mathbf{r})\,\delta m(\mathbf{0})\rangle$ 在大距离下按 $e^{-r/\xi}$ 衰减，从中直接读出平均场/高斯**关联长度**：

$$\boxed{\;\xi(t) = \sqrt{\frac{c}{\tilde{r}}} = \begin{cases} \xi_0\,t^{-1/2}, & T \gt T_c, \\[4pt] \dfrac{\xi_0}{\sqrt{2}}\,\lvert t\rvert^{-1/2}, & T \lt T_c, \end{cases} \qquad \xi_0 \equiv \sqrt{\frac{c}{\tilde{a}}}\;}$$

这同时给出了平均场近似下的关联长度临界指数 $\nu = 1/2$（以及临界点 $G(\mathbf{k}) \propto k^{-2}$ 对应的反常维数 $\eta = 0$）。注意关联长度在 $T \to T_c$ 时按 $\lvert t\rvert^{-1/2}$ 发散：临界点附近涨落不再局限于单个晶胞，而是联结成尺度为 $\xi$ 的宏大涨落团块。

### 6.2 Ginzburg 判据与上临界维数 $d_c = 4$

考察低温铁磁相（$T \lt T_c$）。如果平均场近似自洽，那么在**一个特征关联体积 $\xi^d$ 内**，序参量涨落的均方幅度必须远小于平衡序参量自身的平方：

$$Q_G \equiv \frac{\displaystyle\int_{\lvert\mathbf{r}\rvert \lt \xi} \mathrm{d}^d r\,\langle\delta m(\mathbf{r})\,\delta m(\mathbf{0})\rangle}{\displaystyle\int_{\lvert\mathbf{r}\rvert \lt \xi} \mathrm{d}^d r\,m_0^2} \ll 1.$$

分别估算分子与分母：
- 分母直接为 $\xi^d m_0^2 = \xi^d\,\frac{\tilde{a}\lvert t\rvert}{u}$；
- 分子在关联球内的空间积分与全空间积分（即零波矢涨落 $\langle\lvert\delta m_{\mathbf{k}=\mathbf{0}}\rvert^2\rangle / V$）同量级，由 Ornstein–Zernike 谱（亦可由实空间 $G(r) \sim \frac{k_B T_c}{c} r^{-(d-2)}$ 积分 $\int_0^\xi r^{d-1} G(r)\,\mathrm{d}r \sim \frac{k_B T_c}{c}\xi^2 = \frac{k_B T_c}{\tilde{r}}$ 验证）得
  $$\int_{\lvert\mathbf{r}\rvert \lt \xi} \mathrm{d}^d r\,G(\mathbf{r}) \sim \frac{k_B T_c}{\tilde{r}} = \frac{k_B T_c}{2\tilde{a}\lvert t\rvert}.$$

将两式相除并代入 $\xi \sim \xi_0\lvert t\rvert^{-1/2}$，便导出著名的 **Ginzburg 判据**：

$$\boxed{\;Q_G \sim \frac{k_B T_c\,u}{\tilde{a}^2\,\xi_0^d}\,\lvert t\rvert^{(d - 4)/2} = \frac{k_B}{2\,\Delta c_V\,\xi_0^d}\,\lvert t\rvert^{(d - 4)/2} \ll 1\;}$$

其中第二个等号利用了平均场单位体积比热跳变 $\Delta c_V = \frac{\tilde{a}^2}{2 u T_c}$，使分子分母的物理量纲一目了然（$\Delta c_V\,\xi_0^d$ 正是一个零温关联体积 $\xi_0^d$ 内的比热跳变，除以 $k_B$ 为无量纲数）。

观察指数 $(d - 4)/2$ 的符号，空间维数立刻被 $d_c = 4$ 劈成两半：

- **$d \gt 4$**：当逼近临界点 $t \to 0$ 时，$\lvert t\rvert^{(d-4)/2} \to 0$！高维空间中每个自旋拥有如此多的近邻、体积 $\xi^d$ 增长如此之快，以致相对涨落反而被压死，**平均场理论与 Landau 临界指数在临界点附近严格正确**；
- **$d = 4$**：**上临界维数（upper critical dimension）** $d_c = 4$，幂次消失，涨落给出温和的对数修正；
- **$d \lt 4$**（包括我们居住的三维与二维世界）：当 $\lvert t\rvert \to 0$ 时，$\lvert t\rvert^{(d-4)/2} \to \infty$！无论微观参数多么有利，只要温度落入 **Ginzburg 温区**
  $$\lvert t\rvert \lesssim t_G \equiv \left(\frac{k_B}{2\,\Delta c_V\,\xi_0^d}\right)^{\frac{2}{4 - d}} \sim \left(\frac{a}{\xi_0}\right)^{\frac{2d}{4 - d}},$$
  序参量涨落必然压倒平均值，高斯近似与平均场临界指数彻底崩溃。

这一公式还干净地解答了凝聚态物理中一个著名的反差：
- 对**短程最近邻 Ising 磁体**（以及普通气–液临界点），零温关联长度与晶格常数同量级（$\xi_0 \sim a$），三维下 $t_G \sim O(1)$，几乎整个临界区都被强涨落统治，因此实验测得的临界指数远离平均场值；
- 对**常规低温超导体**（[凝聚态书第 8 章](../../condensed-matter/docs/08-superconductivity.md)），Cooper 对的相干长度高达 $\xi_0 \sim 10^3 a$，三维下 $t_G \sim (a/\xi_0)^6 \sim 10^{-18} \text{–} 10^{-12}$，实验仪器几乎不可能逼近这么窄的温区，故 BCS 平均场理论表现得精准无比！

在 $d \lt 4$ 的真正临界区内，各尺度的涨落模式（从 $a$ 到 $\xi$）强耦合在一起，无法再靠“单自旋感受平均场”解决。这正是引入下章**标度假说**与**Wilson 重整化群**（[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)）的历史必然。

## 小结

本章以 Ising 模型为主线，完整走通了统计物理处理相互作用多体系统与相变的第一条道路：

1. **建模与同构**：$H = -J\sum_{\langle ij\rangle} s_i s_j - h\sum_i s_i$ 具有全局 $\mathbb{Z}_2$ 对称性，并严格映射单轴铁磁体、格点气体（气–液相变）与二元合金；真正的相变要求先取 $N \to \infty$ 再取 $h \to 0^+$。
2. **一维精确解与维度门槛**：传递矩阵给出 $f = -k_B T\ln\lambda_+$、$\langle s_0 s_r\rangle = (\tanh\beta J)^r$ 与 $\xi = 1/\ln(\coth\beta J)$，证明一维无有限温相变；Peierls 能量–熵竞争解释了一维点状畴壁（$\Delta F = 2J - k_B T\ln N$）与二维线状畴壁（$\Delta F = (2J - k_B T\ln\mu)L$）的本质分岔，确立下临界维数 $d_{\mathrm{lc}} = 1$。
3. **平均场理论**：Weiss 分子场与 Gibbs–Bogoliubov 变分不等式共同导出自洽方程 $m = \tanh[\beta(qJm + h)]$、临界温度 $k_B T_c = qJ$，以及与维数无关的临界指数 $\alpha = 0,\ \beta = 1/2,\ \gamma = 1,\ \delta = 3,\ \nu = 1/2,\ \eta = 0$。
4. **涨落与失效边界**：Ginzburg 判据 $Q_G \propto \lvert t\rvert^{(d-4)/2} \ll 1$ 确定上临界维数 $d_c = 4$，解释了三维短程磁体平均场失效与常规超导体平均场精准并存的物理根源。

**下游接口**：下一章（第 24 章）将系统建立临界指数的标度律与普适类概念；二维 Ising 精确解（Kramers–Wannier 对偶与 Onsager 解）见[凝聚态书 9s](../../condensed-matter/docs/09s-2d-ising-model.md)；越过 $d_c = 4$ 障碍的重整化群与 $\varepsilon = 4 - d$ 展开见[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)；而第 6 节的 Landau–Ginzburg 自由能泛函 $\mathcal{F}[m(\mathbf{r})]$ 在数学上正是欧几里得 $\phi^4$ 量子场论的作用量（见[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)）。

## 自检问题

**1.** 考虑**开放边界条件**（无首尾相连键）的零场一维 Ising 链，$H = -J \sum_{i=1}^{N-1} s_i s_{i+1}$（共 $N$ 个自旋、$N - 1$ 根键）。
(a) 分别用**键变量代换**（$\tau_i \equiv s_i s_{i+1}$）与**传递矩阵**两种方法，严格计算其配分函数 $Z_N^{\mathrm{open}}$ 与任意两点关联函数 $\langle s_i s_{i+r}\rangle_{\mathrm{open}}$（$1 \le i \lt i + r \le N$）；
(b) 比较有限 $N$ 下开放链与周期链的单自旋自由能 $f_N^{\mathrm{open}}$、$f_N^{\mathrm{PBC}}$，说明边界条件引起的差异如何随 $N$ 衰减，为何不影响热力学极限。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 方法一（键变量代换）**：记 $K \equiv \beta J$，定义 $N - 1$ 个键变量 $\tau_i \equiv s_i s_{i+1} \in \{+1, -1\}$（$i = 1, \dots, N-1$）。给定首自旋 $s_1$ 与全部键变量 $\{\tau_i\}$，每个自旋可唯一反解为 $s_k = s_1 \tau_1 \tau_2 \cdots \tau_{k-1}$，因此 $(s_1, \dots, s_N) \leftrightarrow (s_1, \tau_1, \dots, \tau_{N-1})$ 是 $2^N$ 个状态之间的一一映射。哈密顿量变为 $H = -J\sum_{i=1}^{N-1} \tau_i$，各键变量严格解耦：

$$Z_N^{\mathrm{open}} = \sum_{s_1 = \pm 1} \prod_{i=1}^{N-1} \left(\sum_{\tau_i = \pm 1} e^{K\tau_i}\right) = 2(2\cosh K)^{N-1}.$$

对两点关联，利用 $s_i s_{i+r} = (s_i s_{i+1})(s_{i+1} s_{i+2})\cdots(s_{i+r-1} s_{i+r}) = \tau_i \tau_{i+1}\cdots\tau_{i+r-1}$，由于不同 $\tau_k$ 统计独立且每个键的均值为 $\langle\tau_k\rangle = \frac{e^K - e^{-K}}{e^K + e^{-K}} = \tanh K$，立得

$$\langle s_i s_{i+r}\rangle_{\mathrm{open}} = \prod_{k=i}^{i+r-1} \langle\tau_k\rangle = (\tanh K)^r,$$

这一结果对**任意有限 $N$** 都严格成立（无需取热力学极限）！

**方法二（传递矩阵）**：引入边界向量 $\lvert v\rangle \equiv \binom{1}{1} = \sqrt{2}\lvert +\rangle$（对首尾自旋等权求和），零场传递矩阵 $T$ 满足 $T\lvert +\rangle = \lambda_+\lvert +\rangle$、$T\lvert -\rangle = \lambda_-\lvert -\rangle$（$\lambda_+ = 2\cosh K,\ \lambda_- = 2\sinh K$）。于是

$$Z_N^{\mathrm{open}} = \sum_{s_1, \dots, s_N} T_{s_1 s_2}\cdots T_{s_{N-1} s_N} = \langle v\rvert T^{N-1}\lvert v\rangle = 2\langle +\rvert T^{N-1}\lvert +\rangle = 2\lambda_+^{N-1} = 2(2\cosh K)^{N-1}.$$

同样地，两点关联函数的矩阵表达式为

$$\langle s_i s_{i+r}\rangle_{\mathrm{open}} = \frac{\langle v\rvert T^{i-1} \sigma_z T^r \sigma_z T^{N-i-r}\lvert v\rangle}{\langle v\rvert T^{N-1}\lvert v\rangle}.$$

利用 $\sigma_z\lvert +\rangle = \lvert -\rangle$ 与 $\sigma_z\lvert -\rangle = \lvert +\rangle$，分子中 $\lvert +\rangle$ 经过 $T^{N-i-r}$ 给出 $\lambda_+^{N-i-r}$，被右侧 $\sigma_z$ 翻成 $\lvert -\rangle$，经过 $T^r$ 给出 $\lambda_-^r$，再被左侧 $\sigma_z$ 翻回 $\lvert +\rangle$，最后经过 $T^{i-1}$ 给出 $\lambda_+^{i-1}$。分子分母相消：

$$\langle s_i s_{i+r}\rangle_{\mathrm{open}} = \frac{2\,\lambda_+^{i-1} \lambda_-^r \lambda_+^{N-i-r}}{2\,\lambda_+^{N-1}} = \left(\frac{\lambda_-}{\lambda_+}\right)^r = (\tanh K)^r,$$

与键变量法完全一致。

**(b)** 比较两者的单自旋自由能：

$$f_N^{\mathrm{open}} = -\frac{k_B T}{N}\ln\!\big[2(2\cosh K)^{N-1}\big] = -k_B T\ln(2\cosh K) + \frac{k_B T}{N}\ln(\cosh K),$$

$$f_N^{\mathrm{PBC}} = -\frac{k_B T}{N}\ln\!\big[\lambda_+^N + \lambda_-^N\big] = -k_B T\ln(2\cosh K) - \frac{k_B T}{N}\ln\!\Big[1 + (\tanh K)^N\Big].$$

开放链相对热力学极限的有限尺寸修正为 $O(1/N)$（物理来源是少了一根首尾连接键，产生一个固定量级的表面自由能）；而周期链无边界，其有限尺寸修正是指数级微小的 $O\big(N^{-1} e^{-N/\xi}\big)$。两者之差在 $N \to \infty$ 时均趋于零，因此热力学极限下的自由能密度不依赖边界条件。

</details>

**2.** 考虑零场一维**反铁磁** Ising 模型，$H = +J \sum_{i=1}^{N} s_i s_{i+1}$（$J \gt 0$，周期边界条件，热力学极限 $N \to \infty$）。
(a) 直接利用铁磁解的对称替换，写出其零场自由能 $f(T, 0)$、两点关联函数 $\langle s_0 s_r\rangle$ 与关联长度 $\xi(T)$；
(b) 利用涨落–响应求和规则，计算均匀磁化率 $\chi(T)$ 与交错磁化率（对应交错外场 $-h_s\sum_i (-1)^i s_i$ 的响应）$\chi_s(T) = \beta \sum_{r=-\infty}^{\infty} (-1)^r \langle s_0 s_r\rangle$；
(c) 求出 $\chi(T)$ 取得极大值的温度 $T_{\max}$，并解释为何低温下 $\chi(T) \to 0$ 而 $\chi_s(T)$ 指数发散。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 反铁磁哈密顿量只需在铁磁结果中将耦合 $J$ 替换为 $-J$（即 $K \equiv \beta J \gt 0$ 替换为 $-K$）：
- 自由能：$f(T, 0) = -k_B T \ln\big(2\cosh(-K)\big) = -k_B T \ln(2\cosh K)$，与铁磁链完全相同（因为一维链是二分晶格，仅对奇数格点作 $s_{2k+1} \to -s_{2k+1}$ 即可把反铁磁 $H$ 映成铁磁 $H$，能谱严格一致）；
- 两点关联函数：
  $$\langle s_0 s_r\rangle = \big(\tanh(-K)\big)^{\lvert r\rvert} = (-1)^r (\tanh K)^{\lvert r\rvert} = (-1)^r e^{-\lvert r\rvert/\xi};$$
- 关联长度：$\xi(T) = -\frac{1}{\ln(\tanh K)} = \frac{1}{\ln(\coth K)}$，与铁磁链完全相同。

**(b)** 分别对几何级数求和（因 $0 \le \tanh K \lt 1$，级数绝对收敛）：
- **均匀磁化率**：
  $$\chi(T) = \beta \sum_{r=-\infty}^{\infty} \langle s_0 s_r\rangle = \beta\left(1 + 2\sum_{r=1}^{\infty} (-\tanh K)^r\right) = \beta\left(1 - \frac{2\tanh K}{1 + \tanh K}\right) = \beta\,\frac{1 - \tanh K}{1 + \tanh K} = \beta e^{-2K}.$$
- **交错磁化率**：因子 $(-1)^r$ 恰好抵消关联函数的交替正负号，
  $$\chi_s(T) = \beta \sum_{r=-\infty}^{\infty} (-1)^r \langle s_0 s_r\rangle = \beta\left(1 + 2\sum_{r=1}^{\infty} (\tanh K)^r\right) = \beta\,\frac{1 + \tanh K}{1 - \tanh K} = \beta e^{2K}.$$

**(c)** 对 $\chi(T) = \frac{1}{k_B T} e^{-2J/(k_B T)} = \frac{K}{J} e^{-2K}$ 关于 $K$ 求导：

$$\frac{\mathrm{d}\chi}{\mathrm{d}K} = \frac{1}{J}(1 - 2K) e^{-2K} = 0 \implies K_{\max} = \frac{1}{2} \implies k_B T_{\max} = 2J.$$

此时 $\chi_{\max} = \frac{1}{2 e J}$。低温极限（$T \to 0^+$，$K \to \infty$）下，反铁磁相互作用把自旋牢牢锁定在正负交错的 Néel 构型中，翻转单个自旋以顺应**均匀**外场需要付出 $4J$ 的能量代价，因此 $\chi(T) = \beta e^{-2\beta J} \to 0$；相反，**交错**外场与 Néel 序参量直接共轭，低温下极微弱的交错场就能翻转整段长为 $\xi \sim \frac{1}{2} e^{2\beta J}$ 的反铁磁畴，故 $\chi_s(T) = \beta e^{2\beta J} \to \infty$，标志着 $T = 0$ 是反铁磁临界点。

</details>

**3.** 考虑**无限程（全连接）Curie–Weiss 模型**，每个自旋与系统中其余所有自旋以相同强度 $J_0/N$ 耦合（因子 $1/N$ 确保总能量具有广延性）：
$$H = -\frac{J_0}{2N}\left(\sum_{i=1}^{N} s_i\right)^2 - h\sum_{i=1}^{N} s_i \qquad (J_0 \gt 0).$$
(a) 借助 Hubbard–Stratonovich 高斯积分恒等式
$$\exp\!\left(\frac{a}{2} x^2\right) = \sqrt{\frac{a}{2\pi}} \int_{-\infty}^{\infty} \exp\!\left(-\frac{a}{2} y^2 + a x y\right)\mathrm{d}y \qquad (a \gt 0),$$
将正则配分函数 $Z_N$ 严格化为单变量积分 $Z_N = \sqrt{\frac{N\beta J_0}{2\pi}} \int_{-\infty}^{\infty} e^{-N\beta\phi(y)}\,\mathrm{d}y$，写出函数 $\phi(y)$ 的显式表达式；
(b) 在热力学极限 $N \to \infty$ 下应用 Laplace（鞍点）方法，证明该模型的精确自由能与状态方程**与平均场理论完全一致**，并说明这揭示了平均场近似的何种物理实质。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 记总磁矩 $M \equiv \sum_{i=1}^{N} s_i$，于是 $\frac{\beta J_0}{2N} M^2 = \frac{1}{2}(N\beta J_0)\left(\frac{M}{N}\right)^2$。在 Hubbard–Stratonovich 恒等式中取 $a = N\beta J_0 \gt 0$、$x = M/N$，得

$$\exp\!\left(\frac{\beta J_0}{2N} M^2\right) = \sqrt{\frac{N\beta J_0}{2\pi}} \int_{-\infty}^{\infty} \exp\!\left(-\frac{N\beta J_0}{2} y^2 + \beta J_0 y \sum_{i=1}^{N} s_i\right)\mathrm{d}y.$$

（验证：对 $y$ 配方，指数为 $-\frac{N\beta J_0}{2}\big(y - \frac{M}{N}\big)^2 + \frac{\beta J_0}{2N} M^2$，高斯积分结果恰好消去前置因子。）

代入配分函数 $Z_N = \sum_{\{s_i = \pm 1\}} e^{-\beta H}$，交换积分与有限和的次序，自旋求和瞬间因式分解：

$$Z_N = \sqrt{\frac{N\beta J_0}{2\pi}} \int_{-\infty}^{\infty} \mathrm{d}y\,e^{-\frac{N\beta J_0}{2} y^2} \prod_{i=1}^{N} \left(\sum_{s_i = \pm 1} e^{\beta(J_0 y + h) s_i}\right) = \sqrt{\frac{N\beta J_0}{2\pi}} \int_{-\infty}^{\infty} \mathrm{d}y\,\exp\!\big[-N\beta\phi(y)\big],$$

其中辅助自由能函数为

$$\phi(y) = \frac{1}{2} J_0 y^2 - k_B T \ln\!\Big(2\cosh\big[\beta(J_0 y + h)\big]\Big).$$

**(b)** 当 $N \to \infty$ 时，被积函数尖锐地集中在 $\phi(y)$ 的全局极小点 $y_*$ 附近，由 Laplace 方法有 $\ln Z_N = -N\beta\phi(y_*) + O(\ln N)$，从而热力学极限下的精确单自旋自由能为

$$f(T, h) = -k_B T \lim_{N \to \infty} \frac{\ln Z_N}{N} = \min_{y \in \mathbb{R}} \phi(y) = \phi(y_*).$$

极小点 $y_*$ 满足鞍点方程 $\phi'(y_*) = 0$：

$$J_0 y_* - J_0 \tanh\!\big[\beta(J_0 y_* + h)\big] = 0 \implies y_* = \tanh\!\big[\beta(J_0 y_* + h)\big].$$

同时，精确磁化强度为 $m = -\left(\frac{\partial f}{\partial h}\right)_T = -\left.\frac{\partial\phi}{\partial h}\right\rvert_{y_*} - \phi'(y_*)\frac{\partial y_*}{\partial h} = \tanh\!\big[\beta(J_0 y_* + h)\big] = y_*$。令 $J_0 = qJ$，可见 $\phi(m)$、自洽方程 $m = \tanh[\beta(J_0 m + h)]$ 与临界温度 $k_B T_c = J_0$ 与第 5 节平均场理论**分毫不差**！

**物理实质**：全连接模型中每个自旋与 $N - 1 \to \infty$ 个自旋耦合（等价于维数 $d \to \infty$ 或力程 $R_0 \to \infty$），根据大数定律，每个自旋感受到的总内场 $\frac{J_0}{N}\sum_{j} s_j$ 的涨落以 $O(1/\sqrt{N}) \to 0$ 消失，因此平均场近似在“无限配位数/无限长程相互作用”极限下变得严格精确。

</details>

**4.** **Bethe–Peierls 近似**通过保留中心自旋与最近邻之间的精确关联来超越 Weiss 平均场。在配位数为 $q$ 的晶格中选取 1 个中心自旋 $s_0$ 及与其相连的 $q$ 个最近邻 $s_1, \dots, s_q$（零外场 $h = 0$），严格保留 $s_0$ 与各 $s_j$ 的相互作用，而把外层其余 $(q - 1)$ 个邻居对每个 $s_j$ 的作用近似为一个待定有效场 $h'$，构成团簇哈密顿量：
$$H_{\mathrm{cl}} = -J s_0 \sum_{j=1}^{q} s_j - h' \sum_{j=1}^{q} s_j.$$
(a) 计算团簇配分函数 $Z_{\mathrm{cl}}$、中心自旋均值 $\langle s_0\rangle$ 与任一近邻均值 $\langle s_1\rangle$；
(b) 由平移不变自洽条件 $\langle s_0\rangle = \langle s_1\rangle$ 导出关于 $h'$ 的方程，并在 $h' \to 0$ 处线性化，证明临界温度为
$$k_B T_c^{\mathrm{BP}} = \frac{2J}{\ln\frac{q}{q - 2}};$$
(c) 分别考察 $q = 2$（一维链）、$q = 4$（二维方格子）、$q = 6$（三维简立方）及 $q \to \infty$ 极限，与 Weiss 平均场及精确解对比。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 对 $s_1, \dots, s_q$ 独立求和后再对 $s_0 = \pm 1$ 求和：

$$Z_{\mathrm{cl}} = \sum_{s_0 = \pm 1} \prod_{j=1}^{q} \left(\sum_{s_j = \pm 1} e^{\beta(J s_0 + h') s_j}\right) = Z_+ + Z_-,$$

其中记 $Z_+ \equiv \big[2\cosh\beta(J + h')\big]^q$（对应 $s_0 = +1$）与 $Z_- \equiv \big[2\cosh\beta(J - h')\big]^q$（对应 $s_0 = -1$，利用 $\cosh$ 偶函数性质）。

由此直接读出中心自旋均值：

$$\langle s_0\rangle = \frac{Z_+ - Z_-}{Z_+ + Z_-}.$$

而 $q$ 个近邻等价，故对 $h'$ 求对数导数得

$$\langle s_1\rangle = \frac{1}{q\beta}\frac{\partial\ln Z_{\mathrm{cl}}}{\partial h'} = \frac{Z_+\tanh\beta(J + h') - Z_-\tanh\beta(J - h')}{Z_+ + Z_-}.$$

（注意第二项符号：$\frac{\partial}{\partial h'}\cosh\beta(-J + h') = \beta\sinh\beta(h' - J) = -\beta\sinh\beta(J - h')$。）

**(b)** 令 $\langle s_0\rangle = \langle s_1\rangle$，消去公共分母并移项合并：

$$Z_+\big[1 - \tanh\beta(J + h')\big] = Z_-\big[1 - \tanh\beta(J - h')\big].$$

利用恒等式 $1 - \tanh x = \frac{e^{-x}}{\cosh x}$，并约去两侧的 $2^q e^{-\beta J}$：

$$\cosh^{q-1}\beta(J + h')\,e^{-\beta h'} = \cosh^{q-1}\beta(J - h')\,e^{+\beta h'} \implies e^{2\beta h'} = \left(\frac{\cosh\beta(J + h')}{\cosh\beta(J - h')}\right)^{q-1}.$$

两边取自然对数：

$$2\beta h' = (q - 1)\ln\frac{\cosh\beta(J + h')}{\cosh\beta(J - h')}.$$

在临界点附近 $h' \to 0$，利用 $\ln\cosh\beta(J \pm h') = \ln\cosh(\beta J) \pm \beta h'\tanh(\beta J) + O(h'^2)$，展开至一阶得

$$2\beta h' = (q - 1)\cdot 2\beta h'\tanh(\beta_c J) \implies \tanh(\beta_c J) = \frac{1}{q - 1}.$$

由 $\tanh(\beta_c J) = \frac{e^{2\beta_c J} - 1}{e^{2\beta_c J} + 1} = \frac{1}{q - 1}$ 解得 $e^{2\beta_c J} = \frac{q}{q - 2}$，即

$$k_B T_c^{\mathrm{BP}} = \frac{2J}{\ln\frac{q}{q - 2}}.$$

**(c)** 逐项检验：
- **$q = 2$（一维链）**：$\ln\frac{2}{0} = +\infty \implies T_c^{\mathrm{BP}} = 0$！计入最近邻关联后，虚假的一维相变立刻消失，与精确解完全吻合（因为一维链无闭合环路，Bethe 树对一维精确）；
- **$q = 4$（二维方格子）**：$k_B T_c^{\mathrm{BP}}/J = 2/\ln 2 \approx 2.885$，比 Weiss 的 $4$ 显著逼近 Onsager 精确值 $2.269$；
- **$q = 6$（三维简立方）**：$k_B T_c^{\mathrm{BP}}/J = 2/\ln(3/2) \approx 4.933$，比 Weiss 的 $6$ 明显更接近精确数值 $4.511$；
- **$q \to \infty$ 极限**：$\ln\frac{q}{q-2} = -\ln\left(1 - \frac{2}{q}\right) = \frac{2}{q} + O(q^{-2})$，故 $k_B T_c^{\mathrm{BP}} \to qJ$，无缝退化回 Weiss 平均场。

</details>

**5.** 用 Ginzburg 判据定量比较短程 Ising 磁体与长程相互作用系统（或常规超导体）的平均场适用温区：
(a) 在晶格常数为 $a$ 的 $d$ 维超立方格子（$q = 2d$）上，由恒等式 $-J\sum_{\langle ij\rangle} s_i s_j = \frac{1}{2} J \sum_{\langle ij\rangle}(s_i - s_j)^2 - \frac{1}{2} N q J$ 取连续极限，严格推导 Landau–Ginzburg 泛函中梯度系数 $c = J a^{2-d}$，并结合第 5.3 节的 $\tilde{a} = k_B T_c / a^d$ 与 $u = k_B T_c / (3 a^d)$，求出零温关联长度 $\xi_0 / a$ 的精确表达式；
(b) 将 (a) 的结果代入 Ginzburg 判据 $Q_G = \frac{k_B T_c\,u}{\tilde{a}^2\,\xi_0^d}\lvert t\rvert^{(d-4)/2} \ll 1$（为更精细些，分子可取三维实空间高斯积分因子 $1/(4\pi)$ 修正后的 $\frac{k_B T_c\,u}{4\pi\tilde{a}^2\xi_0^3}\lvert t\rvert^{-1/2} \ll 1$，亦可按量级估算），算出 $d = 3$ 简立方短程 Ising 模型的 Ginzburg 温区 $t_G$；
(c) 若将每个自旋的相互作用力程从最近邻 $a$ 扩大到半径 $R_0 \gg a$（保持临界温度 $T_c$ 固定，此时零温关联长度 $\xi_0 \sim R_0$），$d = 3$ 下的 $t_G$ 如何随 $a/R_0$ 标度变化？据此说明为何 $R_0 \to \infty$ 时平均场对整个临界区都成立。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 在 $d$ 维超立方格子上，每个格点沿 $d$ 个正坐标方向 $\hat{e}_1, \dots, \hat{e}_d$ 各连有一根最近邻键；对所有键求和（每根键计一次）等价于对所有格点 $i$ 与全部 $d$ 个正方向 $\alpha$ 求和。将离散自旋替换为缓变场 $m(\mathbf{r})$，作一阶 Taylor 展开 $m(\mathbf{r}_i + a\hat{e}_\alpha) - m(\mathbf{r}_i) \approx a\,\partial_\alpha m(\mathbf{r}_i)$：

$$\frac{1}{2} J \sum_{\langle ij\rangle} \big(m_i - m_j\big)^2 = \frac{1}{2} J \sum_i \sum_{\alpha=1}^{d} \big[m(\mathbf{r}_i + a\hat{e}_\alpha) - m(\mathbf{r}_i)\big]^2 \approx \frac{1}{2} J a^2 \sum_i \big(\nabla m(\mathbf{r}_i)\big)^2.$$

用连续积分替换格点求和 $\sum_i (\cdots) \to \int \frac{\mathrm{d}^d r}{a^d} (\cdots)$，得

$$\mathcal{F}_{\mathrm{grad}} = \int \mathrm{d}^d r\,\frac{J a^{2-d}}{2}\big(\nabla m(\mathbf{r})\big)^2 \implies c = J a^{2-d}.$$

由于平均场临界温度为 $k_B T_c = q J = 2 d J$，故 $J = \frac{k_B T_c}{2d}$，代入 $\tilde{a} = \frac{k_B T_c}{a^d}$ 即得

$$\xi_0 = \sqrt{\frac{c}{\tilde{a}}} = \sqrt{\frac{(k_B T_c / 2d)\,a^{2-d}}{k_B T_c / a^d}} = \frac{a}{\sqrt{2d}} = \frac{a}{\sqrt{q}}.$$

**(b)** 先计算不含几何因子的特征组合（以 $d = 3$ 为例，$\xi_0 = a/\sqrt{6}$）：

$$\frac{k_B T_c\,u}{\tilde{a}^2\,\xi_0^3} = \frac{k_B T_c \cdot (k_B T_c / 3 a^3)}{(k_B T_c / a^3)^2 \cdot (a/\sqrt{6})^3} = \frac{6^{3/2}}{3} = 2\sqrt{6} \approx 4.90.$$

若更仔细地计算三维球对称关联积分（$G(r) = \frac{k_B T_c}{4\pi c r} e^{-r/\xi}$，计入 $1/(4\pi)$ 几何因子），对应 $Q_G \approx \frac{2\sqrt{6}}{4\pi}\lvert t\rvert^{-1/2} \approx 0.39\,\lvert t\rvert^{-1/2}$。令 $Q_G \sim 1$，得三维简立方短程 Ising 模型的 Ginzburg 温区为

$$t_G \sim (0.39)^2 \approx 0.15 \sim O(10^{-1} \text{–} 1).$$

也就是说，只要距离 $T_c$ 在百分之十几以内（覆盖了几乎整个用来测定临界指数的实验临界区），涨落便已与平均值旗鼓相当，平均场理论彻底失效。

**(c)** 保持 $T_c$ 固定而将相互作用力程扩大为 $R_0 \gg a$ 时，局域热力学参数 $\tilde{a} = k_B T_c/a^3$ 与 $u = k_B T_c/(3 a^3)$（源自单格点熵展开）不变，唯有梯度项因相互作用跨度变为 $R_0$ 而放大为 $c \sim k_B T_c R_0^2 / a^3$，从而零温关联长度变为 $\xi_0 = \sqrt{c/\tilde{a}} \sim R_0$。代回三维 Ginzburg 判据：

$$Q_G \sim \left(\frac{a}{R_0}\right)^3 \lvert t\rvert^{-1/2} \ll 1 \implies t_G \sim \left(\frac{a}{R_0}\right)^6.$$

三维下 Ginzburg 温区按 $(a/R_0)^6$ 急剧塌缩！只要力程 $R_0$ 达到晶格常数的 $10$ 倍，$t_G$ 就暴跌至 $10^{-6}$；对相干长度 $\xi_0 \sim 10^3 a$ 的常规 BCS 超导体，$t_G \sim 10^{-18}$，平均场几乎全程有效。当 $R_0 \to \infty$（正是第 3 题的 Curie–Weiss 无限程模型）时，$t_G \to 0$，涨落温区收缩为零，平均场临界指数成为严格解。

</details>

## 参考

- D. V. Schroeder, *An Introduction to Thermal Physics*, Section 8.2（Ising 模型、平均场近似与 Monte Carlo 直观图像）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics*（3rd ed.）, Chapters 12–13（Ising 模型、格点气体与二元合金映射、Bragg–Williams 与 Bethe 近似、一维传递矩阵精确解）。
- N. Goldenfeld, *Lectures on Phase Transitions and the Renormalization Group*, Chapters 2–6（Ising 模型、Peierls 论证、Gibbs–Bogoliubov 变分原理、Landau–Ginzburg 理论与 Ginzburg 判据）。
- M. Kardar, *Statistical Physics of Fields*, Chapters 2–3（鞍点近似、高斯涨落谱、Ginzburg 判据与上临界维数）。
- 本仓库相关笔记：二维精确解见[凝聚态书 9s：二维方格子 Ising 模型](../../condensed-matter/docs/09s-2d-ising-model.md)；标度律与 Wilson 重整化群见[凝聚态书第 9 章：相变与临界现象](../../condensed-matter/docs/09-phase-transitions-criticality.md)；涨落与响应函数基础见[第 17 章：涨落理论](17-fluctuation-theory.md)；欧几里得 $\phi^4$ 场论接口见[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)。
