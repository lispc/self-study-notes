# 混沌与 KAM 定理：决定论的边界与环面的存亡

> 路线图位置：第 3 部分（深入与现代）· 第 14 章
> 前置知识：第 10 章（正则变换、辛结构与刘维尔定理）、第 11 章（Hamilton–Jacobi 方程与作用量–角变量）、第 13 章（可积性与三体问题）。
> 学习目标：理解决定论与长期可预测性的本质区别；会用 Poincaré 截面将连续相流降维为保面积离散映射（以 Chirikov 标准映射为例）；掌握 Lyapunov 指数的定义及辛结构导致的"正负配对"约束；会做近可积系统的正则微扰并理解小分母问题的根源；掌握 KAM 定理的三个核心条件（光滑性、非退化性、丢番图条件）与 Arnold 扩散的维数判据；理解 KAM 如何改写统计力学的各态历经图像。

---

**单位约定**：本篇为经典力学，默认采用通常单位制；在标准映射、受驱振子与微扰推导中按惯例做无量纲化（首次出现时说明）。作用量–角变量采用约定 $I_i = \frac{1}{2\pi}\oint p_i\,\mathrm{d}q^i$ 与 $\theta_i \in [0,2\pi)$，使角频率为 $\omega_i = \partial H_0/\partial I_i$（与第 11 章的 $J_i = 2\pi I_i$ 仅差 $2\pi$ 因子）。

## 1. 一句话总结

**经典力学的决定论只保证轨道唯一，不保证长期可预测——非线性与有界相空间结合，通过"拉伸与折叠"把指数级放大的初值误差撒满相空间；但在微扰离开可积系统时，相空间并非瞬间崩塌为彻底混沌，KAM 定理证明绝大多数满足丢番图条件的无理不变环面依然存活，只在有理共振带中撕开混沌薄层（且当自由度 $n \ge 3$ 时经由 Arnold 扩散连通全局），这正是统计力学"孤立系统为何以及何时能够热化"的动力学前传。**

## 2. 决定论不等于可预测性：非线性振子与初值敏感性

### 2.1 Laplace 妖的幻灭

常微分方程的 Picard–Lindelöf 定理保证：给定足够光滑的哈密顿量与精确初值 $z(0)=(q(0),p(0))$，未来轨道 $z(t)$ 唯一存在。这就是**决定论（determinism）**。Laplace 曾据此设想，只要知晓宇宙此刻全部粒子的位置与动量，便能算出一切过去与未来。

然而物理测量永远存在有限误差 $\delta_0 \gt 0$。若邻近轨道的偏离按多项式增长（如可积系统的剪切断裂 $\delta(t) \sim \delta_0\,t$），把初值精度提高 10 倍，可预测时间也延长约 10 倍；若偏离按**指数增长**：

$$\delta(t) \approx \delta_0\,e^{\lambda t},\qquad \lambda \gt 0,$$

则轨道误差达到系统特征尺度 $\Delta$ 的**可预测视界（predictability horizon）**仅为

$$\boxed{\;t_{\text{pred}} \approx \frac{1}{\lambda}\ln\frac{\Delta}{\delta_0}.\;}$$

将初值测量精度提升 $10^{10}$ 倍，只能把可预测时间线性延长 $\frac{10\ln 10}{\lambda}$，而无法推至无穷。**决定论描述的是精确点演化，可预测性描述的是误差球的演化**；当 $\lambda \gt 0$ 且运动被限制在有界区域时，确定性方程照样产生无法长期预测的**确定性混沌（deterministic chaos）**。

### 2.2 三个原型模型与维数门槛

并非所有非线性系统都能混沌。二维自治常微分方程的轨道不能自交，Poincaré–Bendixson 定理指出其有界渐近行为只能是不动点或极限环。因此，连续流出现混沌需要至少**三维相空间**；对于自治哈密顿系统（能量守恒把运动限制在 $(2n-1)$ 维等能面上），$n=1$ 时等能面是一维曲线，永远可积，**混沌至少从 $n=2$（或 $n=1$ 加周期外驱，即 $1.5$ 自由度）开始**：

1. **Duffing 振子（双势阱受驱阻尼振子）**：
   $$\ddot x + \gamma\dot x - \alpha x + \beta x^3 = F\cos(\Omega t)\qquad (\alpha,\beta,\gamma \gt 0).$$
   引入相位 $\phi = \Omega t \bmod 2\pi$，状态空间为三维柱面 $(x,\dot x,\phi)$。粒子在两个势阱 $x = \pm\sqrt{\alpha/\beta}$ 之间受周期驱动，鞍点 $x=0$ 附近的同宿轨道在弱外驱下破裂，使粒子在左右两阱间做不可预测的随机跳跃。
2. **受驱阻尼摆**：
   $$\ddot\theta + \gamma\dot\theta + \omega_0^2\sin\theta = F\cos(\Omega t).$$
   增大驱动幅度 $F$ 时，周期轨道经历一连串周期倍增分岔（Feigenbaum 路径）进入混沌，摆锤在顺时针翻滚、逆时针翻滚与往复摆动之间不规则切换。
3. **双摆（$n=2$ 自治哈密顿系统）**：
   相空间为四维，等能面为三维。低能量下展开为两个弱耦合谐振子，运动近乎准周期；高能量下三角函数耦合导致强非线性，两个初始夹角仅差 $10^{-4}\ \text{rad}$ 的双摆在数秒内便走出截然不同的轨迹。

混沌的几何机制可以概括为两个动作：**局部拉伸**（指数分离邻近轨道，制造对初值的敏感依赖）与**全局折叠**（有界能量面或吸引域迫使拉伸后的相流折返重叠，保证运动不逃逸到无穷远）。

## 3. Poincaré 截面与保面积映射：Chirikov 标准映射

### 3.1 从连续流到离散回归映射

直接观察四维相空间或三维等能面里的曲线极难分辨规则与混沌。Poincaré 提出一个天才的降维手段：在 $n=2$ 的三维等能面 $\mathcal{E} = \{H(q,p)=E\}$ 中切取一个横截于相流的二维曲面 $\Sigma$（例如固定 $q_2=0$，要求穿行方向 $p_2 \gt 0$，此时 $p_2$ 由 $H(q_1,0,p_1,p_2)=E$ 唯一解出），只记录轨道每次正向穿过 $\Sigma$ 的交点序列 $x_0, x_1, x_2, \dots \in \Sigma$。这定义了 **Poincaré 回归映射（Poincaré map）**：

$$P:\Sigma \to \Sigma,\qquad x_{m+1} = P(x_m).$$

若系统是非自治周期驱动的（如周期 $T=2\pi/\Omega$ 的 Duffing 振子或受驱摆），只需按频闪时刻 $t_m = mT$ 采样，即得**频闪映射（stroboscopic map）**。

对自治哈密顿系统，相流保持辛形式 $\omega = \mathrm{d}p_1\wedge\mathrm{d}q^1 + \mathrm{d}p_2\wedge\mathrm{d}q^2$。在截面 $q_2=0$ 上 $\mathrm{d}q^2=0$，因此 Poincaré 映射严格保持诱导辛 2-形式：

$$P^*\left(\mathrm{d}p_1\wedge\mathrm{d}q^1\right) = \mathrm{d}p_1\wedge\mathrm{d}q^1.$$

当 $n=2$ 时，这就是**保面积性**：$\det(DP) = 1$。在二维 Poincaré 截面上，不同动力学形态一目了然：

- **周期轨道** $\longrightarrow$ 有限个离散点（不动点或周期 $q$ 点）；
- **准周期轨道**（缠绕在二维不变环面 $\mathbb{T}^2$ 上）$\longrightarrow$ 光滑闭合曲线；
- **混沌轨道** $\longrightarrow$ 不再落在任何一维曲线上，而是像墨滴一样填满一块二维"混沌海"。

### 3.2 原型映射：受击转子与 Chirikov 标准映射

研究哈密顿混沌的标准"氢原子"是**受击转子（kicked rotor）**：一个自由转子（转动惯量取 $1$，角度 $\theta\in[0,2\pi)$，角动量 $I$）每隔单位时间受到一次周期脉冲踢击，哈密顿量为

$$H(I,\theta,t) = \frac{I^2}{2} + K\cos\theta \sum_{m=-\infty}^{\infty}\delta(t - m),$$

其中 $K \ge 0$ 是无量纲踢击强度（脉冲周期取 $1$）。运动方程为

$$\dot\theta = I,\qquad \dot I = K\sin\theta \sum_{m=-\infty}^{\infty}\delta(t - m).$$

取频闪截面 $t_m = m^-$（每次脉冲到来前的瞬间）：跨过 $t=m$ 的 $\delta$ 脉冲时，$\theta$ 连续而 $I$ 跃变 $\Delta I = K\sin\theta_m$；随后在 $(m^+, (m+1)^-)$ 内自由匀速转动 $\Delta\theta = I_{m+1}$。于是得到 **Chirikov 标准映射（standard map）**：

$$\boxed{\;I_{m+1} = I_m + K\sin\theta_m,\qquad \theta_{m+1} = \theta_m + I_{m+1} \pmod{2\pi}.\;}$$

计算单步雅可比矩阵（注意第二式用 $I_{m+1}$ 而非 $I_m$，这正是辛欧拉离散化的核心）：

$$DP(I_m,\theta_m) = \frac{\partial(I_{m+1},\theta_{m+1})}{\partial(I_m,\theta_m)} = \begin{pmatrix} 1 & K\cos\theta_m \\ 1 & 1 + K\cos\theta_m \end{pmatrix},$$

其行列式恒为 $\det(DP) = 1 + K\cos\theta_m - K\cos\theta_m = 1$，精确保面积！

随着参数 $K$ 增大，标准映射完整上演了哈密顿系统从可积走向混沌的全部剧目：

1. **$K = 0$（可积极限）**：$I_m = I_0$ 守恒，相空间被水平不变直线（环面截面）完全叶状分解，每条线的旋转数（winding number）为 $I_0/(2\pi)$。
2. **$0 \lt K \ll 1$（混合相空间）**：有理旋转数对应的不变线破裂，按 **Poincaré–Birkhoff 定理**分裂成交替排列的偶数个周期点——**椭圆点**（周围包裹封闭的共振岛链）与**双曲点**（其稳定流形与不稳定流形无穷次横截相交，形成**同宿缠结 homoclinic tangle** 与薄混沌层）。但大多数无理不变曲线（KAM 曲线）依然横贯 $\theta\in[0,2\pi)$，像堤坝一样把混沌层锁在各自共振带内，$I$ 无法大幅漂移。
3. **$K = K_c \approx 0.9716$（全局混沌阈值）**：最顽强的最后一条横贯 KAM 曲线（旋转数为黄金分割数 $\frac{\sqrt{5}-1}{2}$，最难被有理数逼近）破裂为带缝隙的"康托环"（cantorus）。堤坝决口，原先孤立的混沌带连通成一片，角动量 $I$ 开始无界扩散（**全局随机性**）。

## 4. Lyapunov 指数与辛结构的约束

### 4.1 切空间演化与 Lyapunov 谱

要定量刻画"对初值的敏感依赖"，考虑参考轨道 $z(t) = (q(t),p(t))$ 附近的无穷小偏离 $\delta z(t)$。把哈密顿方程 $\dot z = J\nabla H(z)$ 线性化（$J = \begin{pmatrix}0 & \mathbf{1}_n \\ -\mathbf{1}_n & 0\end{pmatrix}$ 为标准辛矩阵）：

$$\frac{\mathrm{d}}{\mathrm{d}t}\delta z(t) = J\,D^2 H\bigl(z(t)\bigr)\,\delta z(t),$$

其中 $D^2 H$ 是哈密顿量的 $2n\times 2n$ 海森矩阵。记该线性变分方程的基本解矩阵为切映射 $M(t) = \partial z(t)/\partial z(0)$，满足 $M(0) = \mathbf{1}_{2n}$ 与 $\delta z(t) = M(t)\delta z(0)$。沿初始方向 $\delta z_0$ 的 **Lyapunov 指数**定义为平均指数发散率：

$$\boxed{\;\lambda(z_0, \delta z_0) \equiv \lim_{t\to\infty}\frac{1}{t}\ln\frac{\lVert M(t)\,\delta z_0\rVert}{\lVert\delta z_0\rVert}.\;}$$

由 **Oseledec 乘性各态历经定理**，对于几乎所有初始点 $z_0$（相对于不变测度），极限对称正定矩阵

$$\Lambda(z_0) \equiv \lim_{t\to\infty}\bigl(M(t)^T M(t)\bigr)^{1/(2t)}$$

存在，其特征值 $e^{\lambda_1}, e^{\lambda_2}, \dots, e^{\lambda_{2n}}$ 给出完整的 **Lyapunov 谱** $\lambda_1 \ge \lambda_2 \ge \dots \ge \lambda_{2n}$。一般地，几乎任意随机选取的初始微扰 $\delta z_0$ 都会在最大方向上具有非零分量，因而测得最大 Lyapunov 指数 $\lambda_1$；$\lambda_1 \gt 0$ 便是轨道混沌的定量标志。

### 4.2 刘维尔定理与正负配对律

哈密顿系统的切映射 $M(t)$ 不是普通矩阵，它每时每刻都是**辛矩阵**（第 10 章）：

$$M(t)^T J M(t) = J,\qquad \det M(t) = 1.$$

由此立刻导出两条刚性约束：

1. **相体积守恒（刘维尔定理）**：$2n$ 维无穷小误差椭球的体积以 $\det M(t) = \exp\!\left(t\sum_{i=1}^{2n}\lambda_i\right) = 1$ 演化，故
   $$\sum_{i=1}^{2n}\lambda_i = 0.$$
   在某个方向把误差拉伸了多少，就必须在另一些方向压缩同样多。
2. **辛对称性（成对相反）**：由 $M^T J M = J$ 易证对称正定矩阵 $S(t) = M(t)^T M(t)$ 本身也是辛矩阵（详见自检 2），从而 $S(t)^{-1} = J^{-1} S(t) J$ 与 $S(t)$ 相似。这意味着若 $\mu$ 是 $S(t)$ 的特征值，则 $\mu^{-1}$ 必以相同重数出现。取 $\frac{1}{2t}\ln(\cdot)$ 并令 $t\to\infty$，得到哈密顿系统 Lyapunov 谱的**严格正负配对律**：
   $$\boxed{\;\lambda_{2n+1-i} = -\lambda_i \qquad (i = 1,2,\dots,n).\;}$$

此外，对自治哈密顿系统，沿有界非平衡轨道的切矢量 $\delta z = \dot z$ 满足变分方程且范数有界不趋于零，故对应的 Lyapunov 指数为零；由正负配对律，与能量面法向 $\nabla H$ 对应的另一指数也为零。更一般地，**每存在一个独立的对合第一积分，就锁死一对零 Lyapunov 指数**。特别地：

- 完全可积系统的 $n$ 个第一积分锁死全部 $n$ 对指数，所有 $\lambda_i = 0$（线性剪切断裂只给多项式增长，对数除以 $t$ 为零）；
- $n=2$ 自治哈密顿系统的 Lyapunov 谱只能形如 $(\lambda, 0, 0, -\lambda)$。

### 4.3 保守混沌与耗散混沌的对照

耗散系统（如 Duffing 振子、受驱阻尼摆、Lorenz 方程）的相流散度 $\nabla\cdot\mathbf{v} \lt 0$，相空间体积以指数速率坍缩到零测集上。把两类混沌放在一起对照，最能看清辛结构的深刻地位：

| 性质 | 哈密顿系统（保守） | 耗散系统（有阻尼） |
|---|---|---|
| 相空间体积 | 严格守恒（$\sum \lambda_i = 0$） | 指数收缩（$\sum \lambda_i \lt 0$） |
| Lyapunov 谱约束 | 严格成对 $\lambda_{2n+1-i} = -\lambda_i$ | 无配对约束，仅要求最大 $\lambda_1 \gt 0$ |
| 长期渐近几何对象 | 无吸引子；混合相空间（KAM 环面 + 混沌海） | 吸引子：不动点、极限环或分形**奇异吸引子** |
| 渐近集合维数 | 混沌海占据正测度（与等能面同维） | 零体积但具非整数分形维（Kaplan–Yorke 维数） |
| 对初值的依赖 | 不同初值可永久停留在不同环面或混沌带 | 吸引盆内不同初值共享同一吸引子与统计分布 |

## 5. 正则微扰论与小分母问题

### 5.1 近可积哈密顿量与同调方程

在作用量–角变量 $(I,\theta)\in \mathbb{R}^n\times\mathbb{T}^n$ 下，考察一个加了微小扰动的可积系统（例如太阳系中行星间的微弱引力摄动，或弱非谐振子链）：

$$H(I,\theta) = H_0(I) + \varepsilon H_1(I,\theta),\qquad \varepsilon \ll 1,$$

其中 $H_1$ 对每个角变量 $\theta_i$ 以 $2\pi$ 为周期。未扰系统的轨道是环面 $I=\text{const}$ 上的匀速流：$\theta(t) = \theta(0) + \boldsymbol{\omega}(I)\,t$，角频率为 $\omega_i(I) = \partial H_0/\partial I_i$。

古典微扰论（Poincaré–von Zeipel 方法）试图寻找一个接近恒等的正则变换 $(I,\theta) \mapsto (I',\theta')$，把扰动中的角变量全部消掉，使新哈密顿量 $K(I')$ 只依赖新作用量 $I'$。采用第二类生成函数（第 10 章）：

$$F_2(\theta, I') = \theta\cdot I' + \varepsilon S_1(\theta, I') + \varepsilon^2 S_2(\theta, I') + \cdots,$$

则 $I = \partial_\theta F_2 = I' + \varepsilon\,\partial_\theta S_1(\theta,I') + O(\varepsilon^2)$。代入哈密顿量并按 $\varepsilon$ 展开：

$$H\bigl(I' + \varepsilon\partial_\theta S_1 + \cdots,\,\theta\bigr) = H_0(I') + \varepsilon\left[\boldsymbol{\omega}(I')\cdot\frac{\partial S_1}{\partial\theta} + H_1(I',\theta)\right] + O(\varepsilon^2) \stackrel{!}{=} K_0(I') + \varepsilon K_1(I') + O(\varepsilon^2).$$

零阶给出 $K_0(I') = H_0(I')$；一阶给出**同调方程（homological equation）**：

$$\boxed{\;\boldsymbol{\omega}(I')\cdot\frac{\partial S_1(\theta,I')}{\partial\theta} + H_1(I',\theta) = K_1(I').\;}$$

### 5.2 傅里叶求解与小分母灾难

因为 $H_1$ 与 $S_1$ 在环面 $\mathbb{T}^n$ 上周期，作多重傅里叶展开：

$$H_1(I',\theta) = \sum_{\mathbf{k}\in\mathbb{Z}^n} h_{\mathbf{k}}(I')\,e^{\mathrm{i}\mathbf{k}\cdot\theta},\qquad S_1(\theta,I') = \sum_{\mathbf{k}\in\mathbb{Z}^n\setminus\{\mathbf{0}\}} s_{\mathbf{k}}(I')\,e^{\mathrm{i}\mathbf{k}\cdot\theta}.$$

代入同调方程，逐模态比较系数：

- **$\mathbf{k} = \mathbf{0}$ 模态**：左侧第一项为零，故必须吸收进新的可积哈密顿量：
  $$K_1(I') = h_{\mathbf{0}}(I') = \frac{1}{(2\pi)^n}\int_{\mathbb{T}^n} H_1(I',\theta)\,\mathrm{d}^n\theta \equiv \langle H_1\rangle_\theta.$$
  也就是说，一阶能量修正就是扰动在未扰环面上的平均（这与量子力学一阶微扰论 $E^{(1)} = \langle n\rvert H_1\lvert n\rangle$ 完全对应！）。
- **$\mathbf{k} \neq \mathbf{0}$ 模态**：形式解出生成函数的傅里叶系数：
  $$\boxed{\;s_{\mathbf{k}}(I') = \frac{\mathrm{i}\,h_{\mathbf{k}}(I')}{\mathbf{k}\cdot\boldsymbol{\omega}(I')}.\;}$$

灾难就此爆发。分母 $\mathbf{k}\cdot\boldsymbol{\omega}(I')$ 引发了经典力学中最著名的**小分母问题（small denominator problem）**：

1. **精确共振发散**：只要存在非零整数矢量 $\mathbf{k}\in\mathbb{Z}^n\setminus\{\mathbf{0}\}$ 满足**共振条件**
   $$\mathbf{k}\cdot\boldsymbol{\omega}(I') = \sum_{j=1}^n k_j\omega_j(I') = 0,$$
   对应的 $s_{\mathbf{k}}$ 直接发散（若 $h_{\mathbf{k}} \neq 0$）。物理上，共振频率的微扰长期同相叠加，无法被平均掉，而是系统性地把轨道推离原环面。
2. **共振面的稠密性**：哪怕某一作用量 $I'$ 的频率 $\boldsymbol{\omega}(I')$ 分量之间无理不可公度（$\mathbf{k}\cdot\boldsymbol{\omega} \neq 0$），在任意小的邻域内都**稠密地分布着无穷多有理共振面**！即使固定非共振的 $\boldsymbol{\omega}$，只要取足够大的整数矢量 $\mathbf{k}$，由 Dirichlet 逼近定理，$\lvert\mathbf{k}\cdot\boldsymbol{\omega}\rvert$ 依然可以任意逼近零。高阶微扰中这些小分母反复连乘，使整个微扰级数几乎处处发散。

Poincaré 在研究三体问题时（第 13 章）正是据此证明了一般近可积系统**不存在全局解析的额外第一积分**——微扰级数最多只是渐近级数。

### 5.3 共振带上发生了什么：共振岛

面对单个共振 $\mathbf{k}_0\cdot\boldsymbol{\omega}(I_r) = 0$，我们不能用全局正则变换消去它，而应做**局部共振分析**：切换到慢角变量 $\psi = \mathbf{k}_0\cdot\theta$（在共振面 $I_r$ 处 $\dot\psi \approx 0$），对其余快角平均后，展开 $H_0$ 到 $\Delta I = I - I_r$ 的二阶。有效哈密顿量恰好退化为一个**单摆**（具体推导见自检 3）：

$$H_{\text{eff}}(\Delta I, \psi) \approx \frac{1}{2}M_{\text{eff}}^{-1}(\Delta I)^2 + 2\varepsilon\lvert h_{\mathbf{k}_0}\rvert\cos\psi.$$

单摆的分界线（separatrix）在相空间中围出宽度 $\Delta I \sim O(\sqrt{\varepsilon})$ 的**共振岛（resonance island）**，而原先未扰环面上的单调转动在共振带内变成了围绕椭圆点的天平动（libration）。加入其余非共振傅里叶项后，单摆的分界线在双曲鞍点处分裂并产生同宿缠结，形成包裹在共振岛边缘的薄混沌层。

## 6. KAM 定理与 Arnold 扩散

### 6.1 问题：共振稠密，环面会全军覆没吗？

既然有理共振面在作用量空间中处处稠密，人们在 20 世纪上半叶曾普遍猜想（Fermi 1923 年甚至试图证明）：任意微小的一般微扰 $\varepsilon H_1$ 都会摧毁全部不变环面，使轨道跑遍整个等能面（各态历经）。

1954 年 Kolmogorov 提出惊人的反直觉构想，随后由 Arnold（1963，解析情形）与 Moser（1962，光滑扭转映射情形）严格证明，形成了现代哈密顿力学的丰碑——**KAM 定理**。

### 6.2 KAM 定理的三个条件与结论

考虑近可积哈密顿系统 $H(I,\theta) = H_0(I) + \varepsilon H_1(I,\theta)$，满足以下三条核心条件：

1. **足够光滑性**：$H_0, H_1$ 为实解析函数（Moser 证明可放宽到有限高阶可微 $C^r$，$r \gt 2n$）。解析性保证傅里叶系数随 $\lVert\mathbf{k}\rVert_1 = \sum_j \lvert k_j\rvert$ 呈**指数衰减**：$\lvert h_{\mathbf{k}}\rvert \le M\,e^{-\rho\lVert\mathbf{k}\rVert_1}$（$\rho \gt 0$）。
2. **Kolmogorov 非退化条件（非谐性 / 扭转条件）**：
   $$\boxed{\;\det\left(\frac{\partial^2 H_0}{\partial I_i\,\partial I_j}\right) = \det\left(\frac{\partial \omega_i}{\partial I_j}\right) \neq 0.\;}$$
   物理意义：频率映射 $I \mapsto \boldsymbol{\omega}(I)$ 局部可逆，即系统具有**非谐性**（频率随振幅变化）。纯线性耦合谐振子 $H_0 = \boldsymbol{\omega}_0\cdot I$ 的海森矩阵恒为零，属于退化情形——频率被锁死，无法在微扰中微调作用量来保住目标无理频率。非退化性保证：一方面，共振面是余维 1 的薄曲面而非整块开集；另一方面，受微扰的环面可以通过微小调整 $I$ 来锁定原频率。
3. **丢番图无理数条件（Diophantine condition）**：频率矢量 $\boldsymbol{\omega}$ "足够远离所有有理共振"，即存在常数 $\gamma \gt 0$ 与指数 $\tau \gt n-1$，使对一切 $\mathbf{k}\in\mathbb{Z}^n\setminus\{\mathbf{0}\}$ 成立：
   $$\boxed{\;\lvert\mathbf{k}\cdot\boldsymbol{\omega}\rvert \ge \frac{\gamma}{\lVert\mathbf{k}\rVert_1^\tau}.\;}$$

**KAM 定理（核心陈述）**：在条件 1 与 2 下，当微扰强度 $\varepsilon$ 足够小（$\varepsilon \lt \varepsilon_0(\gamma)$）时，未扰系统中**所有满足丢番图条件（3）的不变环面都不会被摧毁**，而只是发生 $O(\varepsilon)$ 量级的光滑形变，成为微扰系统的不变环面，其上的运动仍以原频率 $\boldsymbol{\omega}$ 做准周期演化。并且，被共振破坏掉的相空间体积不超过 $O(\sqrt{\varepsilon})$——当 $\varepsilon \to 0$ 时，**存活环面构成一个正勒贝格测度的康托集，且占据几乎全部相空间体积**！

为什么微扰论的发散被 Kolmogorov 克服了？两大支柱缺一不可：

- **解析指数衰减对抗多项式小分母**：在丢番图频率上，$\lvert s_{\mathbf{k}}\rvert \le \frac{M}{\gamma}\lVert\mathbf{k}\rVert_1^\tau e^{-\rho\lVert\mathbf{k}\rVert_1}$，指数衰减轻松压倒任意幂次 $\lVert\mathbf{k}\rVert_1^\tau$，单步同调方程绝对收敛！
- **超收敛牛顿迭代**：Kolmogorov 不把生成函数展开成固定 $\varepsilon$ 的幂级数（每步误差按 $\varepsilon \to \varepsilon^2 \to \varepsilon^3$ 缓慢推进，小分母累积为阶乘发散），而是每一步把已消去的微扰吸收进新的 $H_0^{(m)}$ 再重新求解同调方程，使第 $m$ 步剩余微扰按**二次收敛**缩小：$\varepsilon_m \sim \varepsilon^{2^m}$。这种双指数级别的收敛速度彻底碾压了反复求解同调方程带来的小分母积累。

此外，一个反直觉的测度论事实（自检 4 将严格证明）支撑了"大多数环面存活"：虽然有理共振面稠密，但只要取 $\tau \gt n-1$，违反丢番图条件的频率集之勒贝格测度总和仅为 $O(\gamma)$（对应微扰尺度 $\gamma \sim \sqrt{\varepsilon}$）。**拓扑上稠密，不等于测度上庞大**——相空间像一块布满无数极细针孔的瑞士奶酪，针孔处处稠密，但奶酪实体仍占了绝大部分体积。

### 6.3 维数拓扑与 Arnold 扩散（$n \ge 3$）

KAM 环面是否能把混沌轨道彻底关进笼子？答案出人意料地取决于自由度 $n$！

在 $(2n-1)$ 维等能面 $\mathcal{E}^{2n-1}$ 中，每个存活的 KAM 环面 $\mathbb{T}^n$ 是 $n$ 维子流形，其**余维数（codimension）**为

$$\operatorname{codim}_{\mathcal{E}}(\mathbb{T}^n) = (2n - 1) - n = n - 1.$$

- **当 $n = 2$ 时，余维数为 $1$**：二维环面 $\mathbb{T}^2$ 在三维等能面 $\mathcal{E}^3$ 中像封闭气球表面一样，把空间严格分隔成"内部"与"外部"。夹在两个 KAM 环面之间的混沌轨道永远无法穿越它们！因此，$n=2$ 近可积系统的作用量 $I(t)$ 满足**永久稳定性**：对一切时间 $t\in\mathbb{R}$，$\lvert I(t) - I(0)\rvert = O(\sqrt{\varepsilon})$。
- **当 $n \ge 3$ 时，余维数 $n-1 \ge 2$**：正如三维空间中的一维曲线挡不住旁边的蚂蚁绕行，三维环面 $\mathbb{T}^3$ 无法把五维等能面 $\mathcal{E}^5$ 隔开！各个共振带周围的薄混沌层相互交错，在等能面上织成一张处处稠密且全局连通的**Arnold 网（Arnold web）**。1964 年 Arnold 构造显式例子证明：即使 $\varepsilon$ 任意小，也存在轨道沿着共振网发生 $O(1)$ 量级的缓慢漂移，称为 **Arnold 扩散（Arnold diffusion）**。

不过，Arnold 扩散极其缓慢。**Nekhoroshev 定理**指出，在满足陡峭性（如凸性）条件的解析近可积系统中，作用量在指数长的时间内仍保持近乎不变：

$$\lvert I(t) - I(0)\rvert \le c_1\,\varepsilon^{b}\qquad \text{对一切}\quad \lvert t\rvert \le t_0 \exp\!\left(c_2\,\varepsilon^{-a}\right),$$

其中 $a, b \gt 0$ 是依赖自由度 $n$ 的常数。太阳系是一个 $n \ge 3$ 的近可积系统，尽管数学上存在 Arnold 扩散导致轨道长期不稳定的可能，但其典型扩散时间尺度可达数十亿年量级，这解释了行星轨道在地质时间尺度上的近似稳定与长期混沌的微妙共存。

## 7. 物理意义与热统接口：从 FPUT 佯谬到各态历经

### 7.1 打破朴素各态历经幻想：FPUT 数值实验

统计力学的微正则系综假设系统在等能面上均匀分布，经典辩护是 Boltzmann 的**各态历经假说（ergodic hypothesis）**：只要多体系统存在哪怕极微弱的非线性耦合，轨道就会忘掉一切多余守恒量，均匀扫过整个等能面，从而实现能量均分与热平衡。

1955 年，Fermi、Pasta、Ulam 与 Tsingou（**FPUT 实验**）用早期电子计算机 MANIAC 首次检验了这一信念。他们模拟了一条含 $N=32$（或 $64$）个质点的一维弱非谐晶格链：

$$H = \sum_{j=1}^{N}\frac{p_j^2}{2} + \frac{1}{2}\sum_{j=0}^{N}(q_{j+1}-q_j)^2 + \frac{\alpha}{3}\sum_{j=0}^{N}(q_{j+1}-q_j)^3,$$

把全部初始能量注入最低阶简正模（$k=1$），原以为非线性项 $\alpha$ 会迅速把能量均匀分配给所有 $N$ 个简正模。结果令所有人震惊：能量只传给最初几个低频模后，竟几乎完整地**回归（recurrence）**到初始的 $k=1$ 模，反复循环，完全没有热化！

今天我们从两个互补视角理解 FPUT 佯谬：其一，弱非线性、低能量下系统处于 **KAM 区域**，大量变形的不变环面阻止了轨道在相空间中漫游（同时其连续极限逼近完全可积的 KdV 方程与 Toda 晶格，孤子行为带来了近周期回归）；其二，只有当能量密度（或非线性强度）超过**随机性阈值（stochasticity threshold）**，使邻近共振岛大幅重叠（Chirikov 重叠判据），KAM 环面大面积碎裂，系统才迅速迈入混沌与能量均分。

### 7.2 通往热统计物理的桥梁

KAM 定理迫使统计力学告别了"微小微扰立刻带来各态历经"的粗糙叙事，把动力学系统按无序程度排列成清晰的**各态历经层级（ergodic hierarchy）**：

$$\text{完全可积} \;\subset\; \text{KAM 混合相空间} \;\subset\; \text{各态历经（时间平均=系综平均）} \;\subset\; \text{混合（相液滴弥散全空间）} \;\subset\; \text{强混沌（正 Lyapunov 指数）}.$$

为什么现实宏观物体（$N \sim 10^{23}$）仍然如此可靠地趋向热平衡？关键在于两个大自由度机制的合力：

1. **高维混沌化**：在许多实际多体模型中，KAM 环面能承受的临界微扰强度 $\varepsilon_c(N)$ 随自由度 $N$ 增大而急剧衰减，同时 $N \ge 3$ 的 Arnold 网使全局连通成为常态，宏观能量密度几乎总处在随机性阈值之上。
2. **高维典型性（Khinchin 思想）**：即便整个高维相空间未严格各态历经，宏观可观测量（如压强、局部动能）只依赖大量粒子的对称平均，在 $2N$ 维等能面上，它们在几乎全部体积内都紧紧集中在微正则平均值附近。

在量子世界里，相空间轨道与不变环面不再直接存在，经典可积与经典混沌的二分将升华为**能级统计（Poisson 分布 vs 随机矩阵能级排斥）**与**本征态热化假说（ETH）**——这正是我们将在[热统书第 18 章：平衡的起源与 ETH](../../thermal-physics/docs/18-origin-of-equilibrium-eth.md)中接续展开的故事。

---

## 小结

| 核心概念 | 关键判据 / 公式 | 物理图像与意义 |
|---|---|---|
| 确定性混沌 | $\delta(t) \sim \delta_0 e^{\lambda t}$，$t_{\text{pred}} \sim \frac{1}{\lambda}\ln(\Delta/\delta_0)$ | 决定论不等于长期可预测；拉伸 + 折叠 |
| Poincaré 截面 | $P^*\omega_\Sigma = \omega_\Sigma$；标准映射 $\det DP = 1$ | 连续相流降维为保面积映射；直视环面、岛链与混沌海 |
| 哈密顿 Lyapunov 谱 | $\lambda_{2n+1-i} = -\lambda_i$，$\sum \lambda_i = 0$ | 辛结构强制正负配对；无奇异吸引子，守恒量锁死零指数对 |
| 正则微扰与小分母 | $s_{\mathbf{k}} = \mathrm{i}h_{\mathbf{k}}/(\mathbf{k}\cdot\boldsymbol{\omega})$ | 共振面 $\mathbf{k}\cdot\boldsymbol{\omega}=0$ 处处稠密导致微扰级数发散 |
| KAM 定理 | $\det(\partial^2 H_0/\partial I_i\partial I_j)\neq 0$；$\lvert\mathbf{k}\cdot\boldsymbol{\omega}\rvert \ge \gamma\lVert\mathbf{k}\rVert_1^{-\tau}$ | 大多数无理不变环面存活（正测度康托集）；破坏朴素各态历经幻想 |
| Arnold 扩散 | $\operatorname{codim}_{\mathcal{E}}(\mathbb{T}^n) = n-1$ | $n=2$ 环面隔断混沌；$n \ge 3$ 共振网连通，呈指数慢漂移 |

**下游接口**：本章收束了有限自由度经典力学的现代图景。向下一章（第 15 章经典场引子）走，自由度从离散 $N$ 迈向连续场；向[热统书第 18 章](../../thermal-physics/docs/18-origin-of-equilibrium-eth.md)走，KAM、FPUT 与混沌海直接过渡到各态历经、混合、高维典型性与量子热化（ETH）。

---

## 自检问题

**1.** 从受击转子哈密顿量 $H(I,\theta,t) = \frac{1}{2}I^2 + K\cos\theta\sum_{m=-\infty}^{\infty}\delta(t-m)$ 出发，积分推导出 Chirikov 标准映射；验证其保面积性，并分析不动点 $(I=0,\theta=0)$ 与 $(I=0,\theta=\pi)$ 随 $K \gt 0$ 变化的线性稳定性（求出失稳临界值）。

<details markdown="1"><summary>点击显示答案</summary>

正则方程为

$$\dot\theta = \frac{\partial H}{\partial I} = I,\qquad \dot I = -\frac{\partial H}{\partial \theta} = K\sin\theta\sum_{m=-\infty}^{\infty}\delta(t-m).$$

取截面时刻 $t_m = m^-$（第 $m$ 次脉冲前瞬间），记 $I_m = I(m^-)$、$\theta_m = \theta(m^-)$。

1. 跨过脉冲 $t \in [m^-, m^+]$：角速度 $I$ 有界，故 $\theta$ 在无穷小时间间隔内无跃变，$\theta(m^+) = \theta_m$；对 $\dot I$ 积分得
   $$I(m^+) - I(m^-) = \int_{m^-}^{m^+} K\sin\theta(t)\,\delta(t-m)\,\mathrm{d}t = K\sin\theta_m,$$
   即 $I(m^+) = I_m + K\sin\theta_m$。
2. 在自由演化区间 $t \in (m^+, (m+1)^-)$ 内无脉冲，$\dot I = 0$，故 $I_{m+1} = I(m^+) = I_m + K\sin\theta_m$；对 $\dot\theta = I_{m+1}$ 积分单位时长 $1$，得
   $$\theta_{m+1} = \theta_m + I_{m+1} \pmod{2\pi}.$$

**保面积性**：单步雅可比矩阵为

$$M(I_m,\theta_m) = \begin{pmatrix} \partial I_{m+1}/\partial I_m & \partial I_{m+1}/\partial \theta_m \\ \partial \theta_{m+1}/\partial I_m & \partial \theta_{m+1}/\partial \theta_m \end{pmatrix} = \begin{pmatrix} 1 & K\cos\theta_m \\ 1 & 1 + K\cos\theta_m \end{pmatrix}.$$

故 $\det M = 1\cdot(1 + K\cos\theta_m) - K\cos\theta_m\cdot 1 = 1$，映射严格保面积。

**不动点稳定性**：$2\times 2$ 保面积矩阵（$\det M = 1$）的特征方程为 $\mu^2 - (\operatorname{tr}M)\mu + 1 = 0$。当 $\lvert\operatorname{tr}M\rvert \lt 2$ 时两特征值共轭位于单位圆上（线性稳定的**椭圆点**）；当 $\lvert\operatorname{tr}M\rvert \gt 2$ 时两特征值为互为倒数的实数（不稳定的**双曲点**）。此处 $\operatorname{tr}M = 2 + K\cos\theta$：

- 对 $(I=0,\theta=0)$：$\operatorname{tr}M = 2 + K \gt 2$（因 $K \gt 0$），特征值为实数且一大于 $1$、一小于 $1$，故对一切 $K \gt 0$ 都是**双曲不稳定点**。
- 对 $(I=0,\theta=\pi)$：$\operatorname{tr}M = 2 - K$。当 $0 \lt K \lt 4$ 时，$\operatorname{tr}M \in (-2, 2)$，为**椭圆稳定点**（构成主共振岛中心）；当 $K = 4$ 时，$\operatorname{tr}M = -2$，双特征值穿过 $-1$，发生**周期倍增分岔**；当 $K \gt 4$ 时，$\operatorname{tr}M \lt -2$，变为反射双曲不稳定点。$\square$

</details>

**2.** 设哈密顿系统的切映射矩阵 $M(t)$ 满足辛条件 $M^T J M = J$（其中 $J^T = -J$、$J^2 = -\mathbf{1}_{2n}$）。证明对称正定矩阵 $S = M^T M$ 也是辛矩阵，由此严格导出哈密顿系统 Lyapunov 指数的正负配对律 $\lambda_{2n+1-i} = -\lambda_i$；并说明为何自治哈密顿系统在有界非平衡轨道上至少有一对零 Lyapunov 指数。

<details markdown="1"><summary>点击显示答案</summary>

先证 $M^T$ 也是辛矩阵：由 $M^T J M = J$ 两边取逆，得 $M^{-1} J^{-1} M^{-T} = J^{-1}$。利用 $J^{-1} = -J$ 消去负号，即 $M^{-1} J M^{-T} = J$，再左乘 $M$、右乘 $M^T$ 得到

$$M J M^T = J.$$

接下来验证 $S = M^T M$ 满足辛条件 $S^T J S = J$。因为 $S^T = S$：

$$S^T J S = (M^T M)\,J\,(M^T M) = M^T (M J M^T) M = M^T J M = J.$$

故 $S = M^T M$ 是对称正定辛矩阵。将 $S J S = J$ 改写为

$$J^{-1} S J = S^{-1}.$$

这说明 $S$ 与 $S^{-1}$ 相似，因而具有完全相同的特征值集合（含代数重数）。设 $S(t)$ 的正特征值按降序排为 $\mu_1(t) \ge \mu_2(t) \ge \dots \ge \mu_{2n}(t) \gt 0$。由于 $S(t)^{-1}$ 的特征值为 $\mu_{2n}(t)^{-1} \ge \dots \ge \mu_1(t)^{-1}$ 且与 $S(t)$ 特征值集合相同，必逐一对应相等：

$$\mu_{2n+1-i}(t) = \frac{1}{\mu_i(t)} \qquad (i = 1,2,\dots,2n).$$

取对数并除以 $2t$，令 $t\to\infty$，由 $\lambda_i = \lim_{t\to\infty}\frac{1}{2t}\ln\mu_i(t)$ 即得

$$\lambda_{2n+1-i} = \lim_{t\to\infty}\frac{1}{2t}\ln\frac{1}{\mu_i(t)} = -\lambda_i.$$

**至少一对零指数**：对自治哈密顿系统 $\dot z = J\nabla H(z)$，对时间求导得

$$\frac{\mathrm{d}}{\mathrm{d}t}\dot z(t) = J\,D^2 H\bigl(z(t)\bigr)\,\dot z(t),$$

说明切矢量 $\delta z(t) = \dot z(t)$ 本身就是变分方程的一个精确解，即 $\dot z(t) = M(t)\dot z(0)$。在有界且不含平衡点的轨道上，速度范数 $\lVert\dot z(t)\rVert$ 存在正的上下界 $0 \lt c_1 \le \lVert\dot z(t)\rVert \le c_2 \lt \infty$，因此

$$\lambda(z_0,\dot z(0)) = \lim_{t\to\infty}\frac{1}{t}\ln\frac{\lVert\dot z(t)\rVert}{\lVert\dot z(0)\rVert} = 0.$$

这给出至少一个零 Lyapunov 指数；再由上面的正负配对律（且偶数维 $2n$ 下零特征值必成对出现），必有至少**一对**零 Lyapunov 指数（另一零指数对应垂直于等能面的能量微扰方向 $\nabla H$）。$\square$

</details>

**3.** 考虑 $n=2$ 近可积哈密顿量 $H(I_1,I_2,\theta_1,\theta_2) = \frac{1}{2}(I_1^2 + I_2^2) + \varepsilon\cos(\theta_1 - 2\theta_2)$（$\varepsilon \gt 0$）。(a) 用一阶正则微扰求出 $K_1(I')$ 与生成函数 $S_1(\theta,I')$，并指出共振线；(b) 通过正则变换引入共振角 $\psi = \theta_1 - 2\theta_2$，精确化简哈密顿量并求出共振岛在作用量空间中的半宽（证明其与 $\sqrt{\varepsilon}$ 成正比）。

<details markdown="1"><summary>点击显示答案</summary>

**(a) 一阶正则微扰**：未扰哈密顿量 $H_0(I) = \frac{1}{2}(I_1^2 + I_2^2)$，频率为 $\omega_1 = I_1$，$\omega_2 = I_2$（非退化：$\det(\partial^2 H_0/\partial I_i\partial I_j) = 1 \neq 0$）。微扰项 $H_1 = \cos(\theta_1 - 2\theta_2)$ 仅含 $\mathbf{k} = \pm(1,-2)$ 两个非零傅里叶模态，无 $\mathbf{k}=\mathbf{0}$ 项，故

$$K_1(I') = \langle H_1\rangle_\theta = 0.$$

一阶同调方程为

$$I'_1\frac{\partial S_1}{\partial\theta_1} + I'_2\frac{\partial S_1}{\partial\theta_2} + \cos(\theta_1 - 2\theta_2) = 0.$$

设 $S_1 = A\sin(\theta_1 - 2\theta_2)$，代入得 $A(I'_1 - 2I'_2)\cos(\theta_1 - 2\theta_2) + \cos(\theta_1 - 2\theta_2) = 0$，故

$$S_1(\theta, I') = -\frac{\sin(\theta_1 - 2\theta_2)}{I'_1 - 2I'_2}.$$

当 $I'_1 - 2I'_2 = 0$（即 $\omega_1 = 2\omega_2$ 的直线）时分母为零，微扰解发散。

**(b) 共振角变换与单摆岛宽**：用第二类生成函数 $F_2(\theta_1,\theta_2,J_1,J_2) = (\theta_1 - 2\theta_2)J_1 + \theta_2 J_2$ 作线性正则变换：

$$\psi = \frac{\partial F_2}{\partial J_1} = \theta_1 - 2\theta_2,\qquad \phi = \frac{\partial F_2}{\partial J_2} = \theta_2,$$

$$I_1 = \frac{\partial F_2}{\partial\theta_1} = J_1,\qquad I_2 = \frac{\partial F_2}{\partial\theta_2} = -2J_1 + J_2.$$

代入原哈密顿量（此时竟然完全精确，甚至无需平均！）：

$$H = \frac{1}{2}J_1^2 + \frac{1}{2}(J_2 - 2J_1)^2 + \varepsilon\cos\psi = \frac{5}{2}J_1^2 - 2J_2 J_1 + \frac{1}{2}J_2^2 + \varepsilon\cos\psi.$$

因为 $\phi$ 是循环坐标，$J_2$ 严格守恒！对 $J_1$ 配完全平方，令共振中心 $J_{1r} = \frac{2}{5}J_2$（恰对应 $I_1 = 2I_2$），记 $\Delta J_1 = J_1 - J_{1r}$：

$$H = \underbrace{\frac{5}{2}(\Delta J_1)^2 + \varepsilon\cos\psi}_{H_{\text{pend}}(\Delta J_1,\psi)} + \frac{1}{10}J_2^2.$$

这就是一个等效质量 $m_{\text{eff}} = 1/5$ 的标准单摆！其稳定平衡点在 $\psi = \pi$（$H_{\text{pend}} = -\varepsilon$），不稳定鞍点在 $\psi = 0$（$H_{\text{pend}} = +\varepsilon$）。分界线方程为

$$\frac{5}{2}(\Delta J_1)^2 + \varepsilon\cos\psi = \varepsilon \;\Longrightarrow\; \Delta J_1 = \pm\sqrt{\frac{2\varepsilon}{5}(1 - \cos\psi)}.$$

在岛的最宽处 $\psi = \pi$，得共振岛半宽：

$$\Delta J_{1,\max} = \sqrt{\frac{4\varepsilon}{5}} = 2\sqrt{\frac{\varepsilon}{5}} \propto \sqrt{\varepsilon}.$$

（注：单个共振项本身可积，不会混沌；若再加入第二个不可公度共振项如 $\varepsilon\cos\theta_1$，两个单摆分界线便会破坏并产生混沌层。）$\square$

</details>

**4.** 设 $n$ 自由度系统的频率矢量取值于单位超立方体 $\Omega = [0,1]^n$。给定 $\gamma \gt 0$ 与 $\tau \gt n-1$，证明违反丢番图条件 $\lvert\mathbf{k}\cdot\boldsymbol{\omega}\rvert \ge \gamma\lVert\mathbf{k}\rVert_1^{-\tau}$ 的所有共振带之并集 $B_\gamma \subset \Omega$ 的勒贝格测度满足 $\operatorname{meas}(B_\gamma) \le C(n,\tau)\,\gamma$，并说明为何 $\tau \gt n-1$ 不可或缺。

<details markdown="1"><summary>点击显示答案</summary>

对每个固定的非零整数矢量 $\mathbf{k}\in\mathbb{Z}^n\setminus\{\mathbf{0}\}$，定义共振条带

$$B_{\gamma,\mathbf{k}} \equiv \left\{\boldsymbol{\omega}\in [0,1]^n : \lvert\mathbf{k}\cdot\boldsymbol{\omega}\rvert \lt \frac{\gamma}{\lVert\mathbf{k}\rVert_1^\tau}\right\}.$$

该集合夹在两张平行超平面 $\mathbf{k}\cdot\boldsymbol{\omega} = \pm\gamma\lVert\mathbf{k}\rVert_1^{-\tau}$ 之间，两平面间的欧氏法向垂直距离为

$$d_{\mathbf{k}} = \frac{2\gamma}{\lVert\mathbf{k}\rVert_2\,\lVert\mathbf{k}\rVert_1^\tau}.$$

超平面与单位超立方体 $[0,1]^n$ 的截面积最大不超过 $\sqrt{n}$（或更简便地：挑出 $\mathbf{k}$ 中绝对值最大的分量 $k_j$，因 $\lvert k_j\rvert \ge \lVert\mathbf{k}\rVert_1/n$，固定其余 $n-1$ 个坐标后，$\omega_j$ 被限制在长度不超过 $\frac{2\gamma}{\lvert k_j\rvert\lVert\mathbf{k}\rVert_1^\tau} \le \frac{2n\gamma}{\lVert\mathbf{k}\rVert_1^{\tau+1}}$ 的区间内）。因此每个共振条带的 $n$ 维勒贝格测度满足

$$\operatorname{meas}(B_{\gamma,\mathbf{k}}) \le \frac{2n\gamma}{\lVert\mathbf{k}\rVert_1^{\tau+1}}.$$

利用测度的次可加性，对所有 $\mathbf{k}\in\mathbb{Z}^n\setminus\{\mathbf{0}\}$ 求和，并按 $L^1$ 范数 $m = \lVert\mathbf{k}\rVert_1 \in \{1,2,3,\dots\}$ 分壳层：

$$\operatorname{meas}(B_\gamma) \le \sum_{\mathbf{k}\neq\mathbf{0}} \operatorname{meas}(B_{\gamma,\mathbf{k}}) \le 2n\gamma \sum_{m=1}^{\infty} \frac{N_n(m)}{m^{\tau+1}},$$

其中 $N_n(m) = \#\{\mathbf{k}\in\mathbb{Z}^n : \lVert\mathbf{k}\rVert_1 = m\}$ 是半径为 $m$ 的 $L^1$ 球面上的整点数。由于坐标有 $n$ 个、受总和为 $m$ 的一个约束（加符号选择），其渐近阶满足 $N_n(m) \le 2^n \binom{m+n-1}{n-1} \le A_n\,m^{n-1}$（其中 $A_n$ 仅依赖维数 $n$）。代回级数得

$$\operatorname{meas}(B_\gamma) \le 2n A_n\,\gamma \sum_{m=1}^{\infty} \frac{m^{n-1}}{m^{\tau+1}} = 2n A_n\,\gamma \sum_{m=1}^{\infty} \frac{1}{m^{\tau - n + 2}}.$$

该 $p$-级数收敛的充要条件是幂次大于 $1$：

$$\tau - n + 2 \gt 1 \;\Longleftrightarrow\; \tau \gt n - 1.$$

记收敛和乘以 $2n A_n$ 为常数 $C(n,\tau) \lt \infty$，即证 $\operatorname{meas}(B_\gamma) \le C(n,\tau)\,\gamma$。当 $\gamma \to 0$ 时 $\operatorname{meas}(B_\gamma) \to 0$，这意味着在勒贝格测度意义下，**几乎所有频率矢量都满足某个 $\gamma \gt 0$ 的丢番图条件**（当 $\tau \le n-1$ 时上界级数发散，实际上由 Khinchin 丢番图逼近定理，此时几乎所有频率都落入共振带，无法得到正测度存活集）。$\square$

</details>

**5.** 用 Chirikov 共振重叠判据估算标准映射 $I_{m+1} = I_m + K\sin\theta_m$、$\theta_{m+1} = \theta_m + I_{m+1} \pmod{2\pi}$ 出现全局混沌的临界参数 $K_c$：把标准映射近似为相邻两个主共振（$I=0$ 与 $I=2\pi$）上的单摆，求出单摆共振岛半宽并令两岛相切；再说明为什么该粗略估计高于精确数值阈值 $K_c \approx 0.9716$，以及 $n=2$ 与 $n \ge 3$ 自治系统在全局扩散拓扑上的根本差异。

<details markdown="1"><summary>点击显示答案</summary>

**Chirikov 共振重叠估算**：将受击转子哈密顿量的 $\delta$ 脉冲串作泊松求和展开：

$$\sum_{m=-\infty}^{\infty}\delta(t-m) = 1 + 2\sum_{r=1}^{\infty}\cos(2\pi r t),$$

于是

$$H(I,\theta,t) = \frac{I^2}{2} + K\cos\theta + K\sum_{r=1}^{\infty}\bigl[\cos(\theta - 2\pi r t) + \cos(\theta + 2\pi r t)\bigr].$$

各共振项的稳相条件为 $\dot\theta = I = 2\pi r$（$r\in\mathbb{Z}$），即主共振分别位于 $I_r = 2\pi r$，相邻主共振间距为 $\Delta I_{\text{sep}} = 2\pi$。

只保留单个主共振（如 $r=0$ 附近的 $I=0$），忽略其余高频振荡项，得到有效单摆哈密顿量：

$$H_0^{\text{eff}}(I,\theta) = \frac{I^2}{2} + K\cos\theta.$$

单摆分界线能量为 $E_{\text{sep}} = +K$，在 $\theta = \pi$ 处达到最大半宽 $\Delta I_{\text{half}}$：

$$\frac{1}{2}(\Delta I_{\text{half}})^2 - K = K \;\Longrightarrow\; \Delta I_{\text{half}} = 2\sqrt{K}.$$

平移对称性给出 $I = 2\pi$ 处主共振岛的半宽同样为 $2\sqrt{K}$。**Chirikov 重叠判据**认为，当相邻两个主共振岛的半宽之和等于其中心间距时，夹在中间的 KAM 曲线被彻底压碎，混沌带连通实现全局扩散：

$$2\sqrt{K} + 2\sqrt{K} = 2\pi \;\Longrightarrow\; 4\sqrt{K} = 2\pi \;\Longrightarrow\; K_c^{\text{est}} = \frac{\pi^2}{4} \approx 2.47.$$

**为何高于精确值 $K_c \approx 0.9716$**：上述估算忽略了两点关键效应：(1) 两个主共振之间存在无穷多高阶次级共振岛（如旋转数 $1/2, 1/3, 2/3, \dots$），它们占据了相当宽度；(2) 共振岛边缘包裹着有限厚度的混沌层，且外扰会使主岛形变展宽。因此实际上早在主岛几何相切之前，次级岛与混沌层的重叠就已将最后的黄金分割 KAM 曲线扯断，将阈值压低至 $K_c \approx 0.9716$。

**维数拓扑差异**：标准映射等价于 $1.5$ 自由度（或 $n=2$ 自治等能面的二维截面），其中 KAM 环面在等能面中的余维数为 $n-1=1$，因此只要 $K \lt K_c$ 还留有哪怕一条横贯 KAM 曲线，就能把混沌区完全阻隔，$I$ 无法全局扩散；而当自治系统自由度 $n \ge 3$ 时，KAM 环面余维数 $n-1 \ge 2$，无法分隔等能面，于是**无需等到主要 KAM 环面破裂（哪怕 $\varepsilon$ 任意小）**，微细共振层也能交织成 Arnold 网，引发指数慢的 Arnold 扩散。$\square$

</details>

---

## 参考

- V. I. Arnold, *Mathematical Methods of Classical Mechanics*（第 2 版），第 10 章（微扰论）与附录 8（KAM 理论与小分母问题）。
- A. J. Lichtenberg & M. A. Lieberman, *Regular and Chaotic Dynamics*（第 2 版），第 1–4 章（Poincaré 截面、标准映射、KAM 定理、Chirikov 重叠判据、Arnold 扩散）。
- H. Goldstein, C. Poole & J. Safko, *Classical Mechanics*（第 3 版），第 11 章（经典混沌）与第 12 章（正则微扰论）。
- M. Tabor, *Chaos and Integrability in Nonlinear Dynamics*，第 3–4 章（可积到混沌的过渡与 KAM 理论）。
- S. H. Strogatz, *Nonlinear Dynamics and Chaos*，第 9–10 章（耗散混沌、Lyapunov 指数与奇异吸引子对照）。
- 本仓库关联笔记：第 10 章 [正则变换与辛结构](10-canonical-transformations-symplectic.md)、第 11 章 [Hamilton–Jacobi 方程](11-hamilton-jacobi.md)、第 13 章 [可积性与三体问题](13-integrability-and-three-body.md)、热统书第 18 章 [平衡的起源与 ETH](../../thermal-physics/docs/18-origin-of-equilibrium-eth.md)。
