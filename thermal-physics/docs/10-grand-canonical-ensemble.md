# 巨正则系综与化学势：开放系统、巨势与粒子数涨落

> 路线图位置：第 2 部分（统计力学基础）· 第 10 章
> 前置知识：[第 4 章](04-thermodynamic-potentials-maxwell.md)（化学势、Euler 关系、Gibbs–Duhem 关系与巨势 $\Phi_G$）、第 8 章（正则系综、Boltzmann 因子、配分函数与系综等价）、第 9 章（经典理想气体、热 de Broglie 波长 $\lambda_T$ 与全同粒子 $1/N!$ 计数）。
> 学习目标：从大热库加大粒子库的微正则计数导出 Gibbs 因子与逸度 $z = e^{\beta\mu}$；建立巨配分函数 $\mathcal{Z}(T,V,\mu)$ 与巨势 $\Phi_G = -k_B T \ln\mathcal{Z} = -PV$ 的热力学桥接；严格证明粒子数涨落与等温压缩率 $\kappa_T$ 的关系并阐明临界乳光的物理机制；通过经典理想气体与 Langmuir 表面吸附两个实战例掌握巨正则方法与化学势的物理图像；了解等温等压系综（NPT）与四大系综对照，理解巨正则系综为何是量子统计的天然容器。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**将封闭系统向大粒子库开放，就是用软性的化学势 $\mu$ 取代硬性的粒子数守恒约束 $N = \text{const}$：正则配分函数 $Z_N$ 经由逸度 $z = e^{\beta\mu}$ 打包成巨配分函数 $\mathcal{Z} = \sum_N z^N Z_N$，其对数直接给出巨势 $\Phi_G = -k_B T\ln\mathcal{Z} = -PV$；在远离相变的正常态，粒子数相对涨落以 $1/\sqrt{\langle N\rangle}$ 消失从而保证系综等价，而在气液临界点处等温压缩率 $\kappa_T \to \infty$ 将微观涨落放大到肉眼可见的宏观尺度——更关键的是，解除全局粒子数约束 $\sum_k n_k = N$ 使各单粒子轨道彻底退耦，为下一章的量子统计铺平道路。**

## 2. 开放系统与 Gibbs 因子

### 2.1 与热库、粒子库接触的开放系统

第 8 章的正则系综允许小系统 $S$ 与大热库 $R$ 交换能量，但粒子的去留仍被隔板锁死。现实中更常见的是**开放系统**（open system）：一滴与饱和蒸气接触的液体、金属导带中与晶格环境交换电子的区域、催化剂表面与周围气体交换分子的吸附层，或者干脆是均匀大气体中用假想界面划出的一个小体积元 $V$。此时系统 $S$ 与一个既庞大又恒温恒化学势的**大热库兼大粒子库** $R$ 同时交换能量与粒子，只有容器体积 $V$ 保持固定。

把复合系统 $S + R$ 视为孤立系，总能量 $E_{\mathrm{tot}} = E_S + E_R$ 与总粒子数 $N_{\mathrm{tot}} = N_S + N_R$ 严格守恒，且库的尺度远大于系统：$E_S \ll E_{\mathrm{tot}}$、$N_S \ll N_{\mathrm{tot}}$。开放系统 $S$ 的一个微观态由其所含粒子数 $N$ 以及该 $N$ 粒子系统的具体量子态（或相空间微态）编号 $n$ 共同标定，记其能量为 $E_n$（隐含依赖 $N$）。

### 2.2 库熵展开与 Gibbs 因子

依据孤立系 $S + R$ 的等概率原理，当 $S$ 处于给定微态 $(n, N)$ 时，复合系其余自由度全部落在库 $R$ 内，因此出现该微态的概率 $P_{n,N}$ 正比于库 $R$ 剩余微观态数 $\Omega_R$：

$$P_{n,N} \propto \Omega_R(E_{\mathrm{tot}} - E_n,\, N_{\mathrm{tot}} - N) = \exp\!\left[\frac{1}{k_B} S_R(E_{\mathrm{tot}} - E_n,\, N_{\mathrm{tot}} - N)\right],$$

其中利用了 Boltzmann 熵关系 $S_R = k_B \ln \Omega_R$（库体积 $V_R$ 固定，从略）。因为 $E_n \ll E_{\mathrm{tot}}$ 且 $N \ll N_{\mathrm{tot}}$，把库熵 $S_R$ 在 $(E_{\mathrm{tot}}, N_{\mathrm{tot}})$ 处作 Taylor 展开并保留到一阶项：

$$S_R(E_{\mathrm{tot}} - E_n,\, N_{\mathrm{tot}} - N) \simeq S_R(E_{\mathrm{tot}}, N_{\mathrm{tot}}) - \left(\frac{\partial S_R}{\partial E_R}\right)_{V_R, N_R} E_n - \left(\frac{\partial S_R}{\partial N_R}\right)_{E_R, V_R} N.$$

由[第 4 章](04-thermodynamic-potentials-maxwell.md)熵表象的基本热力学方程 $\mathrm{d}S_R = \frac{1}{T}\mathrm{d}E_R + \frac{P}{T}\mathrm{d}V_R - \frac{\mu}{T}\mathrm{d}N_R$，两个一阶偏导正是库 $R$ 的温度 $T$ 与化学势 $\mu$ 的统计定义：

$$\left(\frac{\partial S_R}{\partial E_R}\right)_{V_R, N_R} = \frac{1}{T}, \qquad \left(\frac{\partial S_R}{\partial N_R}\right)_{E_R, V_R} = -\frac{\mu}{T}.$$

特别留意第二项的负号：在总能量与体积固定时，库每**送出** $N$ 个粒子给系统（$\Delta N_R = -N$），库熵改变 $\Delta S_R = \left(-\frac{\mu}{T}\right)(-N) = +\frac{\mu N}{T}$。代回指数并消去与 $(n,N)$ 无关的常数因子 $\exp[S_R(E_{\mathrm{tot}}, N_{\mathrm{tot}})/k_B]$，即得巨正则系综的基本概率分布——**Gibbs 因子**（Gibbs factor）：

$$\boxed{\;P_{n,N} = \frac{1}{\mathcal{Z}} e^{-\beta(E_n - \mu N)} = \frac{1}{\mathcal{Z}} z^N e^{-\beta E_n}\;}$$

其中 $\beta \equiv 1/(k_B T)$，而无量纲正数

$$z \equiv e^{\beta\mu} = e^{\mu/(k_B T)}$$

称为**逸度**（fugacity，又称绝对活度）。

**物理图像**：Gibbs 因子 $e^{-\beta(E_n - \mu N)}$ 是"能量代价"与"粒子红利"之间的权衡。若系统吸纳一个粒子使能量上升 $\Delta E$，只有当 $\Delta E \lt \mu$ 时该微态权重才会增大；反之若 $\mu \lt 0$（如稀薄经典气体），吸纳粒子会受到额外抑制。因此，化学势 $\mu$（以及单调递增的逸度 $z$）直接刻画了粒子库将粒子推入系统的**逸出倾向**（escaping tendency）——$\mu$ 越高，库越急于把粒子送进系统。

## 3. 巨配分函数、巨势与热力学桥接

### 3.1 巨配分函数：正则配分函数的生成函数

对所有可能粒子数 $N = 0, 1, 2, \dots$ 及对应的全部 $N$ 粒子微态 $n$ 归一化 $\sum_{N,n} P_{n,N} = 1$，得到**巨配分函数**（grand partition function）：

$$\boxed{\;\mathcal{Z}(T, V, \mu) \equiv \sum_{N=0}^{\infty} \sum_{n} e^{-\beta(E_n - \mu N)} = \sum_{N=0}^{\infty} z^N Z_N(T, V)\;}$$

其中 $Z_N(T,V) = \sum_n e^{-\beta E_n}$ 是第 8 章的 $N$ 粒子正则配分函数，且约定真空态（$N = 0$，唯一态且 $E = 0$）满足 $Z_0 = 1$。

从数学结构上看，三大核心系综构成一条整齐的积分/级数变换链：

$$\Omega(E,V,N) \;\xrightarrow[\text{Laplace 变换}]{E \to \beta}\; Z(T,V,N) = \sum_E \Omega\,e^{-\beta E} \;\xrightarrow[\text{离散生成函数}]{N \to z}\; \mathcal{Z}(T,V,\mu) = \sum_{N=0}^{\infty} z^N Z_N(T,V).$$

正则配分函数按权重 $e^{-\beta E}$ 释放了能量约束，巨配分函数再按权重 $z^N$ 释放了粒子数约束。

### 3.2 巨势 $\Phi_G = -k_B T \ln\mathcal{Z} = -PV$ 的严格桥接

为了把微观统计量 $\mathcal{Z}(T,V,\mu)$ 接入宏观热力学，直接由 Gibbs 熵公式计算平衡态熵：

$$S = -k_B \sum_{N=0}^{\infty}\sum_n P_{n,N}\ln P_{n,N}.$$

将 $\ln P_{n,N} = -\ln\mathcal{Z} - \beta(E_n - \mu N)$ 代入，利用归一化 $\sum P_{n,N} = 1$ 以及系综平均内能 $U \equiv \langle E\rangle = \sum E_n P_{n,N}$、平均粒子数 $\langle N\rangle = \sum N P_{n,N}$，得

$$S = k_B \ln\mathcal{Z} + \frac{U - \mu\langle N\rangle}{T}.$$

移项即得[第 4 章](04-thermodynamic-potentials-maxwell.md)引入的**巨势**（grand potential，部分教材亦称 Landau 势 $\Omega$）的统计力学核心桥接公式：

$$\Phi_G(T, V, \mu) \equiv U - TS - \mu\langle N\rangle = -k_B T \ln\mathcal{Z}(T, V, \mu).$$

再结合均匀广延系统的 Euler 关系 $U = TS - PV + \mu\langle N\rangle$（[第 4 章](04-thermodynamic-potentials-maxwell.md)），立即得到巨正则系综中最耀眼的物态方程入口：

$$\boxed{\;\Phi_G(T, V, \mu) = -k_B T \ln\mathcal{Z}(T, V, \mu) = -PV\;}$$

换言之，$\ln\mathcal{Z}$ 本身直接等于 $PV/(k_B T)$！不需要再像正则系综那样先算 $F$ 再对 $V$ 求偏导才能拿压强——对于均匀大系统，算出 $\ln\mathcal{Z}$ 的那一刻，压强 $P(T,\mu)$ 就已经写在纸面上了。

### 3.3 由 $\ln\mathcal{Z}$ 导出全部热力学量

巨势的全微分为 $\mathrm{d}\Phi_G = -S\,\mathrm{d}T - P\,\mathrm{d}V - \langle N\rangle\,\mathrm{d}\mu$，因此三个共轭宏观量分别由一阶偏导给出：

1. **平均粒子数**：

   $$\langle N\rangle = -\left(\frac{\partial \Phi_G}{\partial \mu}\right)_{T,V} = k_B T \left(\frac{\partial \ln\mathcal{Z}}{\partial \mu}\right)_{T,V} = z \left(\frac{\partial \ln\mathcal{Z}}{\partial z}\right)_{T,V}.$$

   在具体问题中，此式通常反过来用于由给定密度 $n = \langle N\rangle/V$ 解出化学势 $\mu(T,n)$ 或逸度 $z(T,n)$。

2. **熵与压强**：

   $$S = -\left(\frac{\partial \Phi_G}{\partial T}\right)_{V,\mu} = k_B \ln\mathcal{Z} + k_B T \left(\frac{\partial \ln\mathcal{Z}}{\partial T}\right)_{V,\mu}, \qquad P = -\left(\frac{\partial \Phi_G}{\partial V}\right)_{T,\mu} = k_B T \left(\frac{\partial \ln\mathcal{Z}}{\partial V}\right)_{T,\mu}.$$

   若系统宏观均匀（无外势阱或显著界面能），$\ln\mathcal{Z}$ 与 $V$ 严格成正比，压强退化为 $P = \frac{k_B T}{V}\ln\mathcal{Z}$。

3. **平均内能（固定 $\mu$ 与固定 $z$ 的关键区别）**：
   求内能 $U = \langle E\rangle$ 时，极易踩坑的一处细节是**对 $\beta$ 求偏导时究竟固定 $\mu$ 还是固定 $z = e^{\beta\mu}$**。直接按定义求导立见分晓：

   $$-\left(\frac{\partial \ln\mathcal{Z}}{\partial \beta}\right)_{V,\mu} = \frac{1}{\mathcal{Z}}\sum_{N,n} (E_n - \mu N)\,e^{-\beta(E_n - \mu N)} = U - \mu\langle N\rangle,$$

   $$-\left(\frac{\partial \ln\mathcal{Z}}{\partial \beta}\right)_{V,z} = \frac{1}{\mathcal{Z}}\sum_{N,n} E_n\,z^N e^{-\beta E_n} = U.$$

   前者给出的是 $U - \mu\langle N\rangle$，只有**固定逸度 $z$**（而不是固定 $\mu$）对 $\beta$ 求偏导，才直接得到纯内能 $U$。

## 4. 粒子数涨落、等温压缩率与临界乳光

### 4.1 粒子数方差与化学势导数

在巨正则系综中，系统内粒子数 $N$ 不再是定值而是一个随机变量。把 $\langle N\rangle = \frac{1}{\mathcal{Z}}\sum_{N,n} N e^{-\beta(E_n - \mu N)}$ 在固定 $(T,V)$ 下再对 $\mu$ 求一次偏导：

$$\left(\frac{\partial \langle N\rangle}{\partial \mu}\right)_{T,V} = \frac{\beta}{\mathcal{Z}}\sum_{N,n} N^2 e^{-\beta(E_n - \mu N)} - \frac{1}{\mathcal{Z}^2}\left(\sum_{N,n} N e^{-\beta(E_n - \mu N)}\right)\left(\beta\sum_{N,n} N e^{-\beta(E_n - \mu N)}\right) = \beta\left(\langle N^2\rangle - \langle N\rangle^2\right).$$

于是得到粒子数方差的精确恒等式：

$$\langle(\Delta N)^2\rangle \equiv \langle N^2\rangle - \langle N\rangle^2 = k_B T \left(\frac{\partial \langle N\rangle}{\partial \mu}\right)_{T,V} = (k_B T)^2 \left(\frac{\partial^2 \ln\mathcal{Z}}{\partial \mu^2}\right)_{T,V} = \left(z\frac{\partial}{\partial z}\right)^2 \ln\mathcal{Z}.$$

立刻附带一个热力学稳定性结论：因为方差必然非负，故平衡态必满足 $\left(\frac{\partial \langle N\rangle}{\partial \mu}\right)_{T,V} \ge 0$——提高化学势绝不会导致粒子数减少（化学稳定性，等价于巨势 $\Phi_G$ 是 $\mu$ 的凹函数）。

### 4.2 严格转化为等温压缩率 $\kappa_T$

宏观实验中很难直接测量 $(\partial\langle N\rangle/\partial\mu)_{T,V}$，但可以轻松测量**等温压缩率** $\kappa_T \equiv -\frac{1}{V}\left(\frac{\partial V}{\partial P}\right)_{T,N}$。下面利用热力学广延性与 Gibbs–Duhem 关系完成两者的严格转换（本步推导中简记 $N \equiv \langle N\rangle$，数密度记为 $n \equiv N/V$）。

第一步：在恒温（$\mathrm{d}T = 0$）条件下，Gibbs–Duhem 关系 $S\,\mathrm{d}T - V\,\mathrm{d}P + N\,\mathrm{d}\mu = 0$ 化为

$$N\,\mathrm{d}\mu = V\,\mathrm{d}P \implies \left(\frac{\partial \mu}{\partial P}\right)_T = \frac{V}{N} = \frac{1}{n}.$$

第二步：由广延性，均匀单组分相的强度量 $\mu$ 与 $P$ 在给定温度下仅依赖数密度 $n = N/V$。固定 $(T,V)$ 时 $\mathrm{d}n = \mathrm{d}N / V$，应用链式法则：

$$\left(\frac{\partial \mu}{\partial N}\right)_{T,V} = \frac{1}{V}\left(\frac{\partial \mu}{\partial n}\right)_T = \frac{1}{V}\left(\frac{\partial \mu}{\partial P}\right)_T\left(\frac{\partial P}{\partial n}\right)_T = \frac{1}{V n}\left(\frac{\partial P}{\partial n}\right)_T.$$

第三步：转到固定 $(T, N)$ 视角，此时 $\mathrm{d}n = -\frac{N}{V^2}\,\mathrm{d}V = -\frac{n}{V}\,\mathrm{d}V$，从而把 $(\partial P/\partial n)_T$ 用 $\kappa_T$ 表达出来：

$$\left(\frac{\partial P}{\partial n}\right)_T = -\frac{V}{n}\left(\frac{\partial P}{\partial V}\right)_{T,N} = \frac{1}{n\,\kappa_T}.$$

第四步：将第三步代入第二步并取倒数：

$$\left(\frac{\partial \mu}{\partial N}\right)_{T,V} = \frac{1}{V n^2 \kappa_T} = \frac{V}{N^2 \kappa_T} \implies \left(\frac{\partial \langle N\rangle}{\partial \mu}\right)_{T,V} = \frac{\langle N\rangle^2}{V}\,\kappa_T.$$

回代至粒子数方差公式，得到统计力学中著名的**涨落–压缩率定理**（fluctuation–compressibility theorem）：

$$\boxed{\;\langle(\Delta N)^2\rangle = k_B T \left(\frac{\partial \langle N\rangle}{\partial \mu}\right)_{T,V} = \frac{\langle N\rangle^2}{V}\,k_B T\,\kappa_T\;}$$

这与第 8 章的能量涨落公式 $\langle(\Delta E)^2\rangle = k_B T^2 C_V$ 遥相呼应：**微观涨落的幅度永远由对应的宏观响应函数决定**——热容 $C_V$ 测度能量涨落，压缩率 $\kappa_T$ 测度密度（粒子数）涨落。同时上式自动保证了力学稳定性 $\kappa_T \ge 0$。

### 4.3 正常态的 $1/\sqrt{\langle N\rangle}$ 标度与临界乳光

将涨落–压缩率定理写成相对涨落形式：

$$\frac{\sqrt{\langle(\Delta N)^2\rangle}}{\langle N\rangle} = \sqrt{\frac{k_B T\,\kappa_T}{V}} = \sqrt{\frac{n\,k_B T\,\kappa_T}{\langle N\rangle}}.$$

注意无量纲组合 $n k_B T \kappa_T$ 是纯强度量（对经典理想气体，$\kappa_T = 1/P = 1/(n k_B T)$，该因子恰好等于 $1$）。据此分两种截然不同的物理情形讨论：

1. **普通热力学单相态（系综等价）**：远离相变时，$n k_B T \kappa_T \sim \mathcal{O}(1)$ 为有限常数，因此粒子数相对涨落严格按

   $$\frac{\sqrt{\langle(\Delta N)^2\rangle}}{\langle N\rangle} \propto \frac{1}{\sqrt{\langle N\rangle}}$$

   衰减。对 $1\text{ mol}$ 物质（$\langle N\rangle \sim 10^{23}$），相对涨落仅约 $10^{-12}$。这意味着巨正则系综的概率分布 $P(N)$ 在 $N = \langle N\rangle$ 附近尖锐如 $\delta$ 函数——允许粒子数涨落与把粒子数锁死在 $N = \langle N\rangle$（正则系综）给出的宏观热力学结果完全一致，这便是**热力学极限下的系综等价性**。

2. **气液临界点与临界乳光（系综涨落的宏观放大）**：当流体逼近气液临界点 $(T_c, P_c)$ 时，等温线在临界点处出现水平拐点，$(\partial P/\partial V)_T \to 0^-$，导致等温压缩率**发散**：

   $$\kappa_T \to +\infty \implies \frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = n k_B T\,\kappa_T \to +\infty.$$

   直观地说，压缩率无穷大意味着改变局域密度几乎不需要付出自由能代价，微弱的热扰动就能在流体内部激发出大尺度、大振幅的密度起伏（气相与液相团簇在从纳米到微米的各种尺度上生灭涨落）。当涨落的关联长度 $\xi$ 增长到与可见光波长（约 $400\text{--}700\text{ nm}$）可比时，因折射率随局域密度剧烈变化，原本清澈透明的流体对所有波长的光产生强烈散射，瞬间变得如牛奶般浑浊——这就是著名的**临界乳光**（critical opalescence）。它是微观统计涨落突破 $1/\sqrt{N}$ 压制、直接跃升至宏观可观测尺度的最壮观例证（定量标度留待第 24 章）。

   *注*：在一阶气液共存线上，固定 $(T,V,\mu_{\text{coex}})$ 时巨正则分布 $P(N)$ 呈现双峰结构（分别对应纯气相粒子数 $N_g$ 与纯液相粒子数 $N_l$），此时方差 $\langle(\Delta N)^2\rangle \sim (N_l - N_g)^2 \propto V^2$，宏观相分离打破了单峰高斯涨落假设。

## 5. 实战演练：从理想气体到表面吸附

### 5.1 实战例 1：经典理想气体与泊松粒子数分布

由第 9 章知，三维容器中 $N$ 个无相互作用全同单原子分子的正则配分函数为

$$Z_N(T, V) = \frac{1}{N!}\left(\frac{V}{\lambda_T^3}\right)^N, \qquad \lambda_T \equiv \frac{h}{\sqrt{2\pi m k_B T}},$$

其中 $\lambda_T$ 是热 de Broglie 波长，而 $1/N!$ 来自全同粒子不可分辨性（Gibbs 修正）。将其代入巨配分函数，令人愉悦的事情瞬间发生——$1/N!$ 恰好把求和凑成精确的指数级数：

$$\mathcal{Z}(T, V, \mu) = \sum_{N=0}^{\infty} z^N \frac{1}{N!}\left(\frac{V}{\lambda_T^3}\right)^N = \exp\!\left(\frac{z V}{\lambda_T^3}\right).$$

取对数立得：

$$\boxed{\;\ln\mathcal{Z}(T, V, \mu) = \frac{z V}{\lambda_T^3}\;}$$

值得停顿一秒体会 Gibbs 因子 $1/N!$ 的生死攸关：假如没有 $1/N!$，级数变成几何级数 $\sum_N (zV/\lambda_T^3)^N$，只要 $zV/\lambda_T^3 \ge 1$ 就直接发散，巨正则系综甚至无法定义！全同粒子计数不仅解决了混合熵的 Gibbs 佯谬，也是巨配分函数广延收敛的数学命脉。

由此两行内导出全部热力学量：

- **平均粒子数与化学势**：

  $$\langle N\rangle = z\left(\frac{\partial \ln\mathcal{Z}}{\partial z}\right)_{T,V} = \frac{z V}{\lambda_T^3} \implies z = n\lambda_T^3, \qquad \mu = k_B T \ln(n\lambda_T^3).$$

  在经典稀薄条件 $n\lambda_T^3 \ll 1$（粒子平均间距远大于热波长）下，逸度 $z \ll 1$，化学势为较大的负数——熵增益极大，向稀薄气体中塞入一个粒子反而降低自由能。

- **状态方程与内能**：

  $$PV = k_B T \ln\mathcal{Z} = k_B T \frac{z V}{\lambda_T^3} = \langle N\rangle k_B T,$$

  $$U = -\left(\frac{\partial \ln\mathcal{Z}}{\partial \beta}\right)_{V,z} = -z V \frac{\partial}{\partial \beta}\!\left(\frac{2\pi m}{h^2 \beta}\right)^{3/2} = \frac{3}{2}\frac{z V}{\lambda_T^3}\,k_B T = \frac{3}{2}\langle N\rangle k_B T.$$

- **粒子数精确分布（Poisson 分布）**：把 $P_{n,N}$ 对同一 $N$ 下的所有微态 $n$ 求和，得到容器内恰好有 $N$ 个粒子的概率：

  $$P(N) = \frac{z^N Z_N}{\mathcal{Z}} = \frac{1}{N!}\left(\frac{z V}{\lambda_T^3}\right)^N \exp\!\left(-\frac{z V}{\lambda_T^3}\right) = \frac{\langle N\rangle^N}{N!} e^{-\langle N\rangle}.$$

  这是精确的 **Poisson 分布**，其方差严格满足 $\langle(\Delta N)^2\rangle = \langle N\rangle$，与 4.2 节公式（代入理想气体 $\kappa_T = 1/P$）完全吻合。物理根源同样透明：经典理想气体分子互不作用，每个分子独立地进出体积元 $V$，计数统计必然是无记忆的 Poisson 过程。

### 5.2 实战例 2：固体表面吸附与 Langmuir 等温线

第二个例子展示巨正则系综在处理局域格点系统时的惊人简洁，以及化学势作为"逸出倾向"的直接运作。

考虑一块固体表面有 $M$ 个彼此独立、可分辨的吸附位点，浸泡在温度为 $T$、压强为 $P$ 的单原子理想气体中，两者可自由交换热量与分子。由于短程空间排斥，每个位点最多只能吸附 1 个分子：空位时占据数 $n_i = 0$、能量为 $0$；占据时 $n_i = 1$、吸附结合能为 $-\varepsilon_0$（$\varepsilon_0 \gt 0$）。

因为 $M$ 个位点互不相互作用，且在巨正则系综中**总吸附粒子数不受硬约束**，整块表面的巨配分函数直接因式分解为单个位点巨配分函数 $\mathcal{Z}_1$ 的 $M$ 次方：

$$\mathcal{Z}_{\text{surf}} = \prod_{i=1}^{M} \left(\sum_{n_i = 0}^{1} e^{-\beta(-n_i \varepsilon_0 - n_i \mu)}\right) = \left(1 + z\,e^{\beta\varepsilon_0}\right)^M.$$

平均覆盖度 $\theta \equiv \langle N_{\text{ads}}\rangle / M$（单个位点的平均占据概率）一步求出：

$$\theta = \frac{1}{M}\,z\left(\frac{\partial \ln\mathcal{Z}_{\text{surf}}}{\partial z}\right)_T = \frac{z\,e^{\beta\varepsilon_0}}{1 + z\,e^{\beta\varepsilon_0}} = \frac{1}{e^{-\beta(\mu + \varepsilon_0)} + 1}.$$

气–固达到扩散平衡的条件是**两相化学势相等**（$\mu_{\text{surf}} = \mu_{\text{gas}}$），亦即逸度相等。由 5.1 节理想气体结果并代入 $n = P/(k_B T)$，得气相逸度 $z = \frac{P\lambda_T^3}{k_B T}$。代入上式，即得物理化学中经典的 **Langmuir 吸附等温线**：

$$\boxed{\;\theta(P, T) = \frac{P}{P + P_0(T)}, \qquad P_0(T) \equiv \frac{k_B T}{\lambda_T^3} e^{-\beta\varepsilon_0}\;}$$

透视其中的物理机制：

- **低压极限**（$P \ll P_0$，等价于 $\mu \ll -\varepsilon_0$）：$\theta \approx P/P_0(T)$，覆盖度随压强线性上升（Henry 定律）；气体逸出倾向很弱，绝大多数位点空闲。
- **高压极限**（$P \gg P_0$，等价于 $\mu \gg -\varepsilon_0$）：$\theta \to 1$，单分子层趋于饱和。
- **半饱和点**（$\theta = 1/2$）：恰好出现在 $\mu = -\varepsilon_0$（即 $P = P_0(T)$）处——气体库的化学势刚好与单个吸附位点的束缚能级齐平，吸附与脱附势均力敌。升温时 $P_0(T) \propto T^{5/2} e^{-\varepsilon_0/(k_B T)}$ 急剧增大，同等压强下覆盖度下降（热脱附）。
- **量子统计的预告**：请回头盯住 $\theta = \frac{1}{e^{\beta(-\varepsilon_0 - \mu)} + 1}$——它与即将登场的 **Fermi–Dirac 分布**在数学上分毫不差！原因一目了然："每个格点至多放 1 个分子"的排斥规则，在计数结构上与 Pauli 不相容原理完全同构。

## 6. 等温等压系综（NPT）与四大系综全景

### 6.1 等温等压系综（NPT）简介

实验室里的化学反应与相变大多在敞口烧杯中进行：粒子数 $N$ 固定，系统与恒温热库（固定 $T$）及大气活塞（固定压强 $P$）接触，**能量 $E$ 与体积 $V$ 同时涨落**。这一情形对应**等温等压系综**（isothermal–isobaric ensemble，简称 NPT 系综）。

仿照第 2 节展开库熵 $S_R(E_{\mathrm{tot}} - E_n, V_{\mathrm{tot}} - V) \simeq S_R - \frac{1}{T}E_n - \frac{P}{T}V$（因为 $(\partial S_R/\partial V_R)_{E_R,N_R} = P/T$），微态 $(n, V)$ 的权重正比于 $e^{-\beta(E_n + PV)}$。对其先对微态 $n$ 求和得到 $Z(T,V,N)$，再对体积积分，定义 **NPT 配分函数**：

$$\Delta(T, P, N) \equiv \int_0^{\infty} \frac{\mathrm{d}V}{v_0}\,e^{-\beta P V} Z(T, V, N),$$

其中 $v_0$ 是具有体积量纲的任意参考标度，用来保证 $\Delta$ 无量纲（在热力学极限下 $\frac{k_B T}{N}\ln v_0 \to 0$，不影响任何宏观物理量）。其对应的热力学势正是 **Gibbs 自由能**：

$$G(T, P, N) = -k_B T \ln\Delta(T, P, N).$$

由此立得平均体积 $\langle V\rangle = (\partial G/\partial P)_{T,N}$ 以及体积涨落公式 $\langle(\Delta V)^2\rangle = -k_B T(\partial\langle V\rangle/\partial P)_{T,N} = k_B T \langle V\rangle \kappa_T$（详见自检问题 2）。

*顺便一问：为何不存在固定 $(T, P, \mu)$ 的"全开放系综"？* 答案就在 Gibbs–Duhem 关系里：三个强度量 $(T,P,\mu)$ 并不独立，体系至少必须保留**一个广延控制变量**（$V$ 或 $N$）才能定出系统的宏观尺寸；若全固定强度量，系统既可以缩成真空也可以无限膨胀，配分函数发散。

### 6.2 四大平衡系综对照表

| 系综名称 | 控制变量 | 涨落广延量 | 态数 / 配分函数 | 对应热力学势 | 特征涨落公式 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 微正则（NVE） | $E, V, N$ | 无 | $\Gamma(E,V,N)$ | $S = k_B\ln\Gamma$ | 无涨落 |
| 正则（NVT） | $T, V, N$ | $E$ | $Z = \sum_n e^{-\beta E_n}$ | $F = -k_B T\ln Z$ | $\langle(\Delta E)^2\rangle = k_B T^2 C_V$ |
| 巨正则（$\mu VT$） | $T, V, \mu$ | $E, N$ | $\mathcal{Z} = \sum_N z^N Z_N$ | $\Phi_G = -k_B T\ln\mathcal{Z} = -PV$ | $\langle(\Delta N)^2\rangle = \frac{\langle N\rangle^2}{V} k_B T\kappa_T$ |
| 等温等压（NPT） | $T, P, N$ | $E, V$ | $\Delta = \int \frac{\mathrm{d}V}{v_0} e^{-\beta PV} Z$ | $G = -k_B T\ln\Delta$ | $\langle(\Delta V)^2\rangle = k_B T\langle V\rangle \kappa_T$ |

### 6.3 为何巨正则系综是量子统计的完美容器

回顾 5.2 节中 $M$ 个吸附位点因式分解的爽快感，就能瞬间明白巨正则系综在量子统计中不可替代的地位。对无相互作用的全同量子粒子（费米子或玻色子），多体本征态由各单粒子本征轨道 $k$（能量 $\varepsilon_k$）上的占据数集合 $\{n_k\}$ 唯一指定，总能量 $E = \sum_k n_k \varepsilon_k$，总粒子数 $N = \sum_k n_k$。

若强行在**正则系综**（固定 $N$）下计算配分函数：

$$Z_N = \sum_{\{n_k\},\; \sum_k n_k = N} \exp\!\left(-\beta \sum_k n_k \varepsilon_k\right),$$

那条全局硬约束 $\sum_k n_k = N$ 把所有轨道 $k$ 死死耦合在一起，求和无法拆开，解析计算寸步难行。

一旦切换到**巨正则系综**，最外层对 $N = 0, 1, 2, \dots$ 的求和正好把 $\sum_k n_k = N$ 彻底释放为所有轨道占据数的**无约束独立求和**，求和与连乘立刻交换：

$$\mathcal{Z}(T, V, \mu) = \sum_{N=0}^{\infty} \sum_{\sum_k n_k = N} \prod_k e^{-\beta n_k(\varepsilon_k - \mu)} = \prod_k \left(\sum_{n_k} e^{-\beta n_k(\varepsilon_k - \mu)}\right).$$

对费米子，$n_k \in \{0, 1\}$，每个因子就是 $1 + e^{-\beta(\varepsilon_k - \mu)}$；对玻色子，$n_k \in \{0, 1, 2, \dots\}$，每个因子就是等比级数 $\left[1 - e^{-\beta(\varepsilon_k - \mu)}\right]^{-1}$。巨正则系综用极小的代价（把固定 $N$ 换成通过 $\langle N\rangle(\mu) = N$ 反解 $\mu$），换来了多体量子统计的彻底因式分解。

## 小结

本章补齐了统计力学平衡系综的最后一块核心拼图：

- **Gibbs 因子与巨配分函数**：开放系统的微态概率为 $P_{n,N} = \frac{1}{\mathcal{Z}} e^{-\beta(E_n - \mu N)} = \frac{1}{\mathcal{Z}} z^N e^{-\beta E_n}$，巨配分函数 $\mathcal{Z} = \sum_N z^N Z_N$ 直接给出巨势 $\Phi_G = -k_B T\ln\mathcal{Z} = -PV$；求平均粒子数用 $\langle N\rangle = z(\partial\ln\mathcal{Z}/\partial z)_{T,V}$，求纯内能须**固定 $z$** 对 $\beta$ 求偏导。
- **涨落–压缩率定理**：$\langle(\Delta N)^2\rangle = k_B T(\partial\langle N\rangle/\partial\mu)_{T,V} = \frac{\langle N\rangle^2}{V} k_B T\kappa_T$。普通单相态的相对涨落 $\propto 1/\sqrt{\langle N\rangle}$ 保证了系综等价，而气液临界点处 $\kappa_T \to \infty$ 催生宏观密度起伏与临界乳光。
- **方法论威力**：在经典理想气体中，Gibbs 的 $1/N!$ 使 $\mathcal{Z}$ 瞬间收成 $\exp(zV/\lambda_T^3)$ 并给出 Poisson 分布；在表面吸附中，解除粒子数硬约束使格点完全退耦，三行推出 Langmuir 等温线；在四大系综中，巨正则系综正是解除 $\sum_k n_k = N$ 约束、通往量子统计的钥匙。

**通向下游与兄弟书的接口**：

- **量子系综与量子统计**：第 11 章将把 Gibbs 因子提升为巨正则密度算符 $\hat\rho = \frac{1}{\mathcal{Z}} e^{-\beta(\hat H - \mu \hat N)}$；第 12 章直接接续 6.3 节的因式分解推导 Fermi–Dirac 与 Bose–Einstein 分布（其全同粒子对称性逻辑地基见[量子力学书 9s](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)）。
- **涨落与临界现象**：第 17 章将把能量、粒子数与体积涨落统一进 Einstein 涨落理论；第 24 章与[凝聚态书第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)将用关联函数与重整化群定量刻画临界点处 $\kappa_T$ 的幂律发散。
- **凝聚态与 QFT 应用**：金属自由电子气的化学势随温度演化（Sommerfeld 展开）见[凝聚态书第 3 章](../../condensed-matter/docs/03-free-electron-gas.md)；在有限温度、有限密度的量子场论中，巨正则权重 $e^{-\beta(\hat H - \mu \hat N)}$ 对应在[QFT 书路径积分](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)的虚时演化里为守恒荷引入等效虚时间规范势。

## 自检问题

**1.** 推导巨正则系综中的能量–粒子数协方差 $\langle \Delta E\,\Delta N\rangle$ 以及总能量涨落 $\langle(\Delta E)^2\rangle_{\text{gc}}$，证明：

$$\langle(\Delta E)^2\rangle_{\text{gc}} = k_B T^2 C_V + \left(\frac{\partial U}{\partial \langle N\rangle}\right)_{T,V}^2 \langle(\Delta N)^2\rangle.$$

并解释为何巨正则系综中的能量涨落总是大于或等于正则系综中的能量涨落（利用经典理想气体检验上式）。

<details markdown="1"><summary>点击显示答案</summary>

将微态概率写作 $P_{n,N} = \frac{1}{\mathcal{Z}} z^N e^{-\beta E_n}$，从而平均内能为 $U = \frac{1}{\mathcal{Z}}\sum_{N,n} E_n z^N e^{-\beta E_n}$。

第一步，固定 $(V, z)$ 对 $\beta$ 求偏导。因 $z$ 保持不变，$\frac{\partial}{\partial\beta}\big|_{V,z}(z^N e^{-\beta E_n}) = -E_n z^N e^{-\beta E_n}$，于是

$$-\left(\frac{\partial U}{\partial \beta}\right)_{V,z} = \frac{1}{\mathcal{Z}}\sum_{N,n} E_n^2 z^N e^{-\beta E_n} - \left(\frac{1}{\mathcal{Z}}\sum_{N,n} E_n z^N e^{-\beta E_n}\right)^2 = \langle E^2\rangle - \langle E\rangle^2 = \langle(\Delta E)^2\rangle_{\text{gc}}.$$

同理，对 $\langle N\rangle = \frac{1}{\mathcal{Z}}\sum_{N,n} N z^N e^{-\beta E_n}$ 固定 $(V, z)$ 对 $\beta$ 求偏导，立得能量–粒子数协方差：

$$-\left(\frac{\partial \langle N\rangle}{\partial \beta}\right)_{V,z} = \langle E N\rangle - \langle E\rangle\langle N\rangle = \langle \Delta E\,\Delta N\rangle.$$

另一方面，固定 $(T,V)$ 对 $U$ 关于 $\mu$ 求偏导，也可直接给出 $\langle \Delta E\,\Delta N\rangle$：

$$\left(\frac{\partial U}{\partial \mu}\right)_{T,V} = \beta\left(\langle E N\rangle - \langle E\rangle\langle N\rangle\right) \implies \langle \Delta E\,\Delta N\rangle = k_B T \left(\frac{\partial U}{\partial \mu}\right)_{T,V}.$$

在固定 $(T,V)$ 下应用链式法则并代入 $\langle(\Delta N)^2\rangle = k_B T(\partial\langle N\rangle/\partial\mu)_{T,V}$：

$$\langle \Delta E\,\Delta N\rangle = k_B T \left(\frac{\partial U}{\partial \langle N\rangle}\right)_{T,V}\left(\frac{\partial \langle N\rangle}{\partial \mu}\right)_{T,V} = \left(\frac{\partial U}{\partial \langle N\rangle}\right)_{T,V}\langle(\Delta N)^2\rangle.$$

第二步，将 $U$ 视为状态变量 $(T, V, \langle N\rangle)$ 的函数，在固定 $V$ 下写全微分：

$$\mathrm{d}U = \left(\frac{\partial U}{\partial T}\right)_{V,\langle N\rangle}\mathrm{d}T + \left(\frac{\partial U}{\partial \langle N\rangle}\right)_{T,V}\mathrm{d}\langle N\rangle.$$

在固定 $(V, z)$ 条件下除以 $\mathrm{d}T$，并乘以 $k_B T^2$（注意 $k_B T^2\frac{\partial}{\partial T} = -\frac{\partial}{\partial\beta}$）：

$$-\left(\frac{\partial U}{\partial \beta}\right)_{V,z} = k_B T^2 \left(\frac{\partial U}{\partial T}\right)_{V,\langle N\rangle} + \left(\frac{\partial U}{\partial \langle N\rangle}\right)_{T,V}\left[-\left(\frac{\partial \langle N\rangle}{\partial \beta}\right)_{V,z}\right].$$

将前面已证的三项 $\langle(\Delta E)^2\rangle_{\text{gc}}$、$C_V = (\partial U/\partial T)_{V,\langle N\rangle}$ 与 $-\left(\frac{\partial\langle N\rangle}{\partial\beta}\right)_{V,z} = \langle\Delta E\,\Delta N\rangle = \left(\frac{\partial U}{\partial\langle N\rangle}\right)_{T,V}\langle(\Delta N)^2\rangle$ 代入，即得所证公式：

$$\langle(\Delta E)^2\rangle_{\text{gc}} = k_B T^2 C_V + \left(\frac{\partial U}{\partial \langle N\rangle}\right)_{T,V}^2 \langle(\Delta N)^2\rangle.$$

**物理解释**：第一项 $k_B T^2 C_V$ 是粒子数固定时的纯热传导能量涨落（正则系综值）；第二项恒非负，代表粒子进出开放系统时顺带搬运的能量涨落。因此总有 $\langle(\Delta E)^2\rangle_{\text{gc}} \ge \langle(\Delta E)^2\rangle_{\text{can}}$，开放系统比封闭系统多了一个涨落通道。

**经典理想气体检验**：已知 $U = \frac{3}{2}\langle N\rangle k_B T$，故 $C_V = \frac{3}{2}\langle N\rangle k_B$、$(\partial U/\partial\langle N\rangle)_{T,V} = \frac{3}{2}k_B T$、$\langle(\Delta N)^2\rangle = \langle N\rangle$，公式给出 $\langle(\Delta E)^2\rangle_{\text{gc}} = \left(\frac{3}{2} + \frac{9}{4}\right)\langle N\rangle(k_B T)^2 = \frac{15}{4}\langle N\rangle(k_B T)^2$。另一方面直接对 $\ln\mathcal{Z} = zV/\lambda_T^3 \propto zV\beta^{-3/2}$ 固定 $(V,z)$ 求二阶导：$\left(\frac{\partial^2\ln\mathcal{Z}}{\partial\beta^2}\right)_{V,z} = \frac{3}{2}\cdot\frac{5}{2}\beta^{-2}\ln\mathcal{Z} = \frac{15}{4}\langle N\rangle(k_B T)^2$，完全一致。

</details>

**2.** 用等温等压系综（NPT）精确求解单原子经典理想气体（已知 $Z(T,V,N) = \frac{1}{N!}(V/\lambda_T^3)^N$）：
(a) 积分算出 NPT 配分函数 $\Delta(T,P,N)$ 与 Gibbs 自由能 $G(T,P,N)$，并说明在 $N \gg 1$ 时任意体积标度 $v_0$ 如何退出热力学；
(b) 由 $G(T,P,N)$ 求平均体积 $\langle V\rangle$ 与化学势 $\mu(T,P)$；
(c) 由 $\Delta(T,P,N)$ 推导一般系统的体积涨落公式 $\langle(\Delta V)^2\rangle = k_B T \langle V\rangle \kappa_T$，并计算理想气体的相对体积涨落 $\sqrt{\langle(\Delta V)^2\rangle}/\langle V\rangle$。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 将 $Z(T,V,N)$ 代入 NPT 配分函数定义，并利用 Gamma 函数积分 $\int_0^{\infty} x^N e^{-x}\,\mathrm{d}x = N!$（令 $x = \beta P V$）：

$$\Delta(T, P, N) = \int_0^{\infty} \frac{\mathrm{d}V}{v_0}\,e^{-\beta P V} \frac{1}{N!}\left(\frac{V}{\lambda_T^3}\right)^N = \frac{1}{v_0\,N!\,\lambda_T^{3N}} \cdot \frac{N!}{(\beta P)^{N+1}} = \frac{1}{\beta P v_0}\left(\frac{k_B T}{P \lambda_T^3}\right)^N.$$

注意分子分母的 $N!$ 恰好干净消去！由此得 Gibbs 自由能：

$$G(T, P, N) = -k_B T \ln\Delta = -N k_B T \ln\!\left(\frac{k_B T}{P \lambda_T^3}\right) + k_B T \ln\!\left(\frac{P v_0}{k_B T}\right).$$

在热力学极限 $N \gg 1$ 下，第一项为广延量 $\mathcal{O}(N)$，而含 $v_0$ 的第二项仅是 $\mathcal{O}(1)$（对单粒子自由能 $G/N$ 的贡献为 $\mathcal{O}(1/N) \to 0$），故任意标度 $v_0$ 彻底退出热力学，留下

$$G(T, P, N) = N k_B T \ln\!\left(\frac{P \lambda_T^3}{k_B T}\right).$$

**(b)** 保留主项对 $P$ 与 $N$ 求偏导：

$$\langle V\rangle = \left(\frac{\partial G}{\partial P}\right)_{T,N} = \frac{N k_B T}{P} \implies P\langle V\rangle = N k_B T,$$

$$\mu(T, P) = \left(\frac{\partial G}{\partial N}\right)_{T,P} = k_B T \ln\!\left(\frac{P \lambda_T^3}{k_B T}\right) = k_B T \ln(n \lambda_T^3),$$

与 5.1 节巨正则系综所得化学势分毫不差（若不丢弃 $\mathcal{O}(1)$ 项，会得 $\langle V\rangle = (N + 1)k_B T/P$，反映有限 $N$ 下不同系综存在 $\mathcal{O}(1/N)$ 的边界差异）。

**(c)** 对一般系统的 $\Delta(T,P,N) = \int_0^{\infty} \frac{\mathrm{d}V}{v_0} e^{-\beta P V} Z(T,V,N)$，先得 $\langle V\rangle = -\frac{1}{\beta}\left(\frac{\partial\ln\Delta}{\partial P}\right)_{T,N} = \left(\frac{\partial G}{\partial P}\right)_{T,N}$。再对 $P$ 求一次偏导：

$$\left(\frac{\partial \langle V\rangle}{\partial P}\right)_{T,N} = -\beta\left(\langle V^2\rangle - \langle V\rangle^2\right) = -\beta\langle(\Delta V)^2\rangle.$$

代入等温压缩率定义 $\kappa_T = -\frac{1}{\langle V\rangle}\left(\frac{\partial\langle V\rangle}{\partial P}\right)_{T,N}$，立得

$$\langle(\Delta V)^2\rangle = -k_B T \left(\frac{\partial \langle V\rangle}{\partial P}\right)_{T,N} = k_B T \langle V\rangle \kappa_T.$$

对经典理想气体，$\kappa_T = 1/P = \langle V\rangle/(N k_B T)$，于是 $\langle(\Delta V)^2\rangle = \langle V\rangle^2 / N$，相对体积涨落为 $\frac{\sqrt{\langle(\Delta V)^2\rangle}}{\langle V\rangle} = \frac{1}{\sqrt{N}}$（与正则/巨正则中的 $1/\sqrt{N}$ 标度完全对称）。

</details>

**3.** 推广 Langmuir 表面吸附模型：考虑每个吸附位点最多可容纳 2 个分子（如双齿配位或含自旋的两态杂质能级）。位点空着时能量为 $0$（非简并）；吸附 1 个分子时有 $g = 2$ 个简并态、能量均为 $-\varepsilon_1$（$\varepsilon_1 \gt 0$）；吸附 2 个分子时为非简并态、能量为 $-2\varepsilon_1 + u$，其中 $u$ 为同一位点上两分子间的相互作用能。
(a) 写出单格点巨配分函数 $\mathcal{Z}_1$，求单格点平均占据数 $\langle n\rangle$ 与占据数涨落 $\langle(\Delta n)^2\rangle$；
(b) 验证 $u = 0$（无相互作用）与 $u \to +\infty$（强排斥禁双占）两个极限下的 $\langle n\rangle$；
(c) 考察强吸引协同极限 $u \lt 0$ 且 $\lvert u\rvert \gg k_B T$：说明在半饱和点 $\langle n\rangle = 1$ 附近 $\langle n\rangle$ 随逸度 $z$ 如何变化，并解释为何这会给出比常规 Langmuir 曲线陡峭得多的"开关式"S 型吸附曲线（类似血红蛋白协同结合氧气的 Hill 行为）。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 列出单格点的所有微观态并按 Gibbs 因子 $z^n e^{-\beta E_n}$ 求和：
- $n = 0$：1 个态，权重 $1$；
- $n = 1$：$g = 2$ 个态，权重 $2 z e^{\beta\varepsilon_1}$；
- $n = 2$：1 个态，权重 $z^2 e^{\beta(2\varepsilon_1 - u)}$。

引入简记 $x \equiv z e^{\beta\varepsilon_1} = e^{\beta(\mu + \varepsilon_1)}$，则单格点巨配分函数极为简洁：

$$\mathcal{Z}_1 = 1 + 2x + x^2 e^{-\beta u}.$$

由 $\langle n\rangle = z\frac{\partial\ln\mathcal{Z}_1}{\partial z} = x\frac{\partial\ln\mathcal{Z}_1}{\partial x}$ 计算平均占据数：

$$\langle n\rangle = \frac{2x + 2x^2 e^{-\beta u}}{1 + 2x + x^2 e^{-\beta u}}.$$

再求占据数方差 $\langle(\Delta n)^2\rangle = x\frac{\partial \langle n\rangle}{\partial x}$：

$$\langle(\Delta n)^2\rangle = \frac{2x + 4x^2 e^{-\beta u}}{1 + 2x + x^2 e^{-\beta u}} - \left(\frac{2x + 2x^2 e^{-\beta u}}{1 + 2x + x^2 e^{-\beta u}}\right)^2 = \frac{2x\left(1 + 2x e^{-\beta u} + x^2 e^{-\beta u}\right)}{\left(1 + 2x + x^2 e^{-\beta u}\right)^2}.$$

**(b)** 检验两个极限：
- 当 $u = 0$ 时，$\mathcal{Z}_1 = 1 + 2x + x^2 = (1 + x)^2$，退化为两个完全独立的单占据位点之和，于是 $\langle n\rangle = \frac{2x(1+x)}{(1+x)^2} = \frac{2x}{1 + x}$，恰好是无自旋 Langmuir 占据数的 2 倍。
- 当 $u \to +\infty$ 时，$e^{-\beta u} \to 0$，双占据态被彻底冻结，$\mathcal{Z}_1 = 1 + 2x$，从而 $\langle n\rangle = \frac{2x}{1 + 2x} = \frac{1}{\frac{1}{2}e^{-\beta(\mu + \varepsilon_1)} + 1}$（带简并度 $g = 2$ 的单占据 Langmuir 曲线，也是半导体施主杂质的占据公式）。

**(c)** 当 $u \lt 0$ 且 $\lvert u\rvert \gg k_B T$ 时，$e^{-\beta u} = e^{\beta\lvert u\rvert} \gg 1$。注意到半饱和点 $\langle n\rangle = 1$ 要求分子等于分母的一半，即

$$2x + 2x^2 e^{-\beta u} = 1 + 2x + x^2 e^{-\beta u} \implies x_0^2 e^{-\beta u} = 1 \implies x_0 = e^{\beta u/2} = e^{-\beta\lvert u\rvert/2} \ll 1.$$

因此在半饱和区 $x \sim x_0$ 附近，中间项 $2x \sim 2e^{-\beta\lvert u\rvert/2} \ll 1$ 远小于 $1$ 与 $x^2 e^{-\beta u} = (x/x_0)^2$，从而单占据态几乎从不出现，位点要么全空要么成对满占：

$$\langle n\rangle \simeq \frac{2(x/x_0)^2}{1 + (x/x_0)^2} = \frac{2 P^2}{P^2 + P_{1/2}^2},$$

其中 $P/P_{1/2} = x/x_0$。与标准 Langmuir 曲线 $\theta = P/(P + P_0)$（幂次为 $1$）相比，此处覆盖度按 $P^2$（Hill 系数 $n_H = 2$）随压强跃升，在半饱和点处斜率翻倍（且方差 $\langle(\Delta n)^2\rangle|_{x_0} \simeq 1$，而 $u = 0$ 时仅为 $1/2$），呈现出剧烈的正协同"开关"响应。

</details>

**4.** 考察遵循 van der Waals 状态方程 $P = \frac{n k_B T}{1 - nb} - a n^2$（$n \equiv \langle N\rangle/V$ 为数密度，$a, b \gt 0$）的非理想流体，已知其气液临界点位于 $n_c = \frac{1}{3b}$、$k_B T_c = \frac{8a}{27b}$。
(a) 由涨落–压缩率定理推出粒子数涨落与数密度之比 $\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle}$ 的显式表达式；
(b) 固定密度在临界等容线 $n = n_c$ 上，令温度从上方逼近临界点（$T \gt T_c$，定义约化温度 $\tau \equiv \frac{T - T_c}{T_c} \to 0^+$），证明

$$\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = \frac{4}{9}\left(1 + \frac{1}{\tau}\right) \simeq \frac{4}{9\tau},$$

并指出这对应平均场临界指数 $\gamma = 1$；同时讨论在低温高温极限下排斥体积 $b$ 与吸引势 $a$ 各自对粒子数涨落的影响方向。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 由 4.2 节的涨落–压缩率定理及第三步恒等式 $\left(\frac{\partial P}{\partial n}\right)_T = \frac{1}{n\kappa_T}$，立得

$$\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = n k_B T\,\kappa_T = \frac{k_B T}{\left(\partial P/\partial n\right)_T}.$$

对 van der Waals 状态方程 $P(T,n) = \frac{n k_B T}{1 - nb} - a n^2$ 在恒温下求关于 $n$ 的偏导：

$$\left(\frac{\partial P}{\partial n}\right)_T = \frac{k_B T(1 - nb) + n k_B T b}{(1 - nb)^2} - 2 a n = \frac{k_B T}{(1 - nb)^2} - 2 a n.$$

代入即得：

$$\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = \frac{1}{\frac{1}{(1 - nb)^2} - \frac{2 a n}{k_B T}}.$$

**(b)** 将临界密度 $n = n_c = \frac{1}{3b}$ 代入，此时 $1 - n_c b = \frac{2}{3}$，$(1 - n_c b)^2 = \frac{4}{9}$，且 $\frac{2 a n_c}{k_B} = \frac{2a}{3 k_B b} = \frac{9}{4} T_c$（验证：$\frac{9}{4}\cdot\frac{8a}{27 k_B b} = \frac{2a}{3 k_B b}$）。于是分母化为

$$\frac{1}{(1 - n_c b)^2} - \frac{2 a n_c}{k_B T} = \frac{9}{4} - \frac{9}{4}\frac{T_c}{T} = \frac{9}{4}\frac{T - T_c}{T}.$$

取倒数并用 $\tau = (T - T_c)/T_c$（即 $T/T_c = 1 + \tau$）改写：

$$\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = \frac{4}{9}\frac{T}{T - T_c} = \frac{4}{9}\frac{1 + \tau}{\tau} = \frac{4}{9}\left(1 + \frac{1}{\tau}\right) \xrightarrow{\tau \to 0^+} \frac{4}{9\tau}.$$

由于 $\kappa_T \propto (T - T_c)^{-\gamma}$ 定义了压缩率临界指数 $\gamma$，可见 van der Waals 理论给出平均场指数 $\gamma = 1$，且密度涨落在 $T \to T_c^+$ 时如预期般发散（临界乳光）。

**吸引与排斥对涨落的相反效应**：观察 (a) 式的分母，纯硬核排斥（$a = 0, b \gt 0$）给出 $\frac{\langle(\Delta N)^2\rangle}{\langle N\rangle} = (1 - nb)^2 \lt 1$——分子硬球互相"占位挤兑"，**抑制**了局域粒子数涨落（亚泊松涨落）；而分子间吸引（$a \gt 0$）在分母中减去正项 $\frac{2an}{k_B T}$，使分子倾向于成团聚集，**放大**了粒子数涨落（超泊松涨落），直至吸引效应与热运动排斥在临界点彻底抵消、涨落发散。

</details>

**5.** 预演下一章的量子统计核心：考虑能量为 $\varepsilon$ 的**单个量子轨道**，与温度 $T$、化学势 $\mu$ 的大库接触。
(a) 若占据粒子是**费米子**（Pauli 不相容原理限制 $n \in \{0, 1\}$），求该单轨道的巨配分函数 $\mathcal{Z}_F$、平均占据数 $\langle n\rangle_F$ 及占据数方差 $\langle(\Delta n)^2\rangle_F$，证明 $\langle(\Delta n)^2\rangle_F = \langle n\rangle_F(1 - \langle n\rangle_F)$；
(b) 若占据粒子是**玻色子**（占据数无上限 $n = 0, 1, 2, \dots$），指出收敛条件 $\mu \lt \varepsilon$，求 $\mathcal{Z}_B$、$\langle n\rangle_B$ 及方差 $\langle(\Delta n)^2\rangle_B$，证明 $\langle(\Delta n)^2\rangle_B = \langle n\rangle_B(1 + \langle n\rangle_B)$；
(c) 对比两者在稀薄极限（$\langle n\rangle \ll 1$）与高占据情形下的行为，说明量子全同性如何打破经典 Poisson 涨落，并解释玻色子在 $\mu \to \varepsilon^-$ 时的发散预示了什么物理现象。

<details markdown="1"><summary>点击显示答案</summary>

记 $w \equiv e^{-\beta(\varepsilon - \mu)} = z e^{-\beta\varepsilon} \gt 0$，则对单轨道有 $\langle n\rangle = w\frac{\partial \ln\mathcal{Z}}{\partial w}$ 且 $\langle(\Delta n)^2\rangle = w\frac{\partial \langle n\rangle}{\partial w}$。

**(a) 费米子单轨道**：$n \in \{0, 1\}$，巨配分函数为

$$\mathcal{Z}_F = \sum_{n=0}^{1} w^n = 1 + w = 1 + e^{-\beta(\varepsilon - \mu)}.$$

平均占据数（Fermi–Dirac 分布）：

$$\langle n\rangle_F = w\frac{\partial}{\partial w}\ln(1 + w) = \frac{w}{1 + w} = \frac{1}{e^{\beta(\varepsilon - \mu)} + 1}.$$

占据数方差：

$$\langle(\Delta n)^2\rangle_F = w\frac{\partial}{\partial w}\left(\frac{w}{1 + w}\right) = \frac{w}{(1 + w)^2} = \frac{w}{1 + w}\cdot\frac{1}{1 + w} = \langle n\rangle_F(1 - \langle n\rangle_F).$$

（也可直接由 $n^2 = n$ 一步看出：$\langle n^2\rangle_F - \langle n\rangle_F^2 = \langle n\rangle_F - \langle n\rangle_F^2$。）

**(b) 玻色子单轨道**：$n = 0, 1, 2, \dots$，巨配分函数是无穷等比级数：

$$\mathcal{Z}_B = \sum_{n=0}^{\infty} w^n = \frac{1}{1 - w} = \frac{1}{1 - e^{-\beta(\varepsilon - \mu)}}.$$

级数收敛的充要条件是 $w \lt 1$，即 $\mu \lt \varepsilon$（对多轨道系统，这意味着化学势必须严格低于最低单粒子能级 $\varepsilon_0$）。

平均占据数（Bose–Einstein 分布）：

$$\langle n\rangle_B = w\frac{\partial}{\partial w}\left[-\ln(1 - w)\right] = \frac{w}{1 - w} = \frac{1}{e^{\beta(\varepsilon - \mu)} - 1}.$$

占据数方差：

$$\langle(\Delta n)^2\rangle_B = w\frac{\partial}{\partial w}\left(\frac{w}{1 - w}\right) = \frac{w}{(1 - w)^2} = \frac{w}{1 - w}\left(1 + \frac{w}{1 - w}\right) = \langle n\rangle_B(1 + \langle n\rangle_B).$$

**(c) 物理对比与量子统计涨落**：
- **稀薄经典极限**（$w \ll 1$，即 $\langle n\rangle \ll 1$）：$1 \mp \langle n\rangle \approx 1$，费米子与玻色子均退化为经典 Poisson 涨落 $\langle(\Delta n)^2\rangle \approx \langle n\rangle$。
- **量子简并区**（$\langle n\rangle$ 不可忽略）：即使完全没有相互作用，**统计本身就产生有效关联**——费米子满足 $\langle(\Delta n)^2\rangle_F \lt \langle n\rangle_F$（亚泊松 / 反聚束，轨道填满 $\langle n\rangle_F \to 1$ 时涨落彻底归零）；玻色子满足 $\langle(\Delta n)^2\rangle_B \gt \langle n\rangle_B$（超泊松 / 聚束效应，对应光学中的 Hanbury Brown–Twiss 光子聚束）。
- **$\mu \to \varepsilon^-$ 极限**：玻色子轨道的平均占据数 $\langle n\rangle_B \simeq \frac{k_B T}{\varepsilon - \mu} \to +\infty$，相对涨落 $\frac{\sqrt{\langle(\Delta n)^2\rangle_B}}{\langle n\rangle_B} = \sqrt{1 + \frac{1}{\langle n\rangle_B}} \to 1$ 竟然不随粒子数增大而消失！对多轨道玻色气体的基态 $\varepsilon_0$，化学势在降温时逼近 $\varepsilon_0^-$，使宏观量级粒子涌入单一基态轨道——这正是第 14 章 **Bose–Einstein 凝聚**的直接数学征兆。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 7（Quantum Statistics，§7.1 巨正则系综、Gibbs 因子、巨配分函数与吸附实例是最直观的入门读本）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 4（The Grand Canonical Ensemble，重点 §4.1–4.5：热力学桥接、粒子数与能量涨落、临界点涨落与 NPT 系综见 §2.2 / §3.9）。
- Herbert B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Chapter 17（Grand Canonical Ensemble 与涨落理论的公理化视角）。
- 仓库上游关联：[第 4 章：热力学势与 Maxwell 关系](04-thermodynamic-potentials-maxwell.md)（化学势、Euler 关系、Gibbs–Duhem 关系与巨势 $\Phi_G$）、第 8 章（正则系综与系综等价）、第 9 章（经典理想气体与 Gibbs $1/N!$ 修正）。
- 仓库下游关联：本书第 11 章（量子系综与密度算符）、第 12 章（Fermi–Dirac 与 Bose–Einstein 分布）、第 14 章（Bose–Einstein 凝聚）、第 17 章（涨落理论）、第 24 章（临界现象）；以及[量子力学书 9s](../../quantum-mechanics/docs/09s-fermi-dirac-derivation.md)、[凝聚态书第 3 章](../../condensed-matter/docs/03-free-electron-gas.md)、[第 9 章](../../condensed-matter/docs/09-phase-transitions-criticality.md)与[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)。
