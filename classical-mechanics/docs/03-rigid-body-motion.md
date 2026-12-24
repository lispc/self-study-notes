# 刚体运动：SO(3)、惯量张量与陀螺

> 路线图位置：理论力学书 · 第 0 部分（牛顿力学的重审）· 第 3 章
> 前置知识：[第 1 章（牛顿力学回顾与批判）](01-newtonian-mechanics-review.md)（König 定理、约束与广义坐标）、线性代数（实对称矩阵正交对角化、正交群 $\mathrm{SO}(3)$）。
> 学习目标：理解刚体位形空间为何是 $\mathbb{R}^3 \times \mathrm{SO}(3)$，会从 $R^T\dot{R} \in \mathfrak{so}(3)$ 严格导出角速度矢量与体坐标系导数公式；掌握惯量张量的实对称性、主轴对角化及角动量与角速度不共线的物理后果；会用 ZXZ 欧拉角写出体坐标系角速度分量；能完整推导刚体欧拉动力学方程，分析自由对称陀螺的规则进动、完整证明网球拍定理（中间轴不稳定性），并用循环坐标与有效势求解重对称陀螺的进动与章动。

---

**单位与记号约定**：本篇采用通常单位制。为避免记号冲突，记转动矩阵为 $R(t) \in \mathrm{SO}(3)$，质心位置矢量为 $\mathbf{X}(t)$，拉格朗日量为 $\mathcal{L} = T - V$，总角动量为 $\mathbf{L}$，总外力矩为 $\mathbf{N}$；质点指标用希腊字母 $\alpha$，笛卡尔分量指标用 $i,j,k \in \{1,2,3\}$，重复的拉丁指标默认按 Einstein 求和约定求和。

## 1. 一句话总结

**刚体把 $N$ 个质点的无穷多距离约束压缩成了 6 个自由度：3 个质心平动坐标加上三维转动群 $\mathrm{SO}(3)$ 的 3 个取向参数。转动矩阵的时间导数 $R^T\dot{R}$ 天然落在反对称李代数 $\mathfrak{so}(3)$ 里，由此生出角速度矢量 $\boldsymbol{\omega}$、非惯性旋转导数 $\boldsymbol{\omega}\times$ 与欧拉动力学方程；一旦把惯量张量沿主轴对角化，自由刚体的全部奇异行为（角动量与角速度错位、对称陀螺进动、非对称刚体的网球拍翻转）以及重对称陀螺的进动与章动，都归结为 $\mathrm{SO}(3)$ 对称性与能量–角动量守恒的几何后果。**

## 2. 刚体运动学：自由度与 $\mathrm{SO}(3)$ 李代数

### 2.1 六个自由度与位形空间 $\mathbb{R}^3 \times \mathrm{SO}(3)$

刚体是内部任意两质点间距保持不变的质点系：$\lvert\mathbf{r}_\alpha - \mathbf{r}_\beta\rvert = \text{const}$。按[第 1 章](01-newtonian-mechanics-review.md)的约束计数：前三个不共线质点有 $3\times 3 = 9$ 个直角坐标和 3 条两两距离约束，剩 6 个自由度；此后每增加一个质点带来 3 个坐标，同时它到前三个不共线质点的距离给出 3 条独立约束，净增自由度为零。因此，任意三维刚体（$N \ge 3$）恰有 **6 个自由度**：3 个平动自由度与 3 个转动自由度。

为描述刚体位形，建立两套右手正交坐标系：

- **惯性系（空间坐标系）**：固定在实验室中，基矢 $\{\mathbf{e}_1, \mathbf{e}_2, \mathbf{e}_3\}$；
- **体坐标系（随体坐标系）**：固结在刚体上，原点取在质心（或刚体的固定点 $O$），基矢 $\{\mathbf{e}'_1(t), \mathbf{e}'_2(t), \mathbf{e}'_3(t)\}$ 随刚体一起转动。

刚体上任一质点 $\alpha$ 在体坐标系中的坐标列向量 $\mathbf{r}'_\alpha = (x_{\alpha 1}, x_{\alpha 2}, x_{\alpha 3})^T$ 是**不随时间变化的常量**。它在惯性系中的位置列向量写作

$$\mathbf{r}_\alpha(t) = \mathbf{X}(t) + R(t)\,\mathbf{r}'_\alpha,$$

其中 $\mathbf{X}(t) \in \mathbb{R}^3$ 是体坐标系原点在惯性系中的位置，$R(t)$ 是 $3\times 3$ 实矩阵，其第 $j$ 列正是体基矢 $\mathbf{e}'_j(t)$ 在惯性系中的分量：$R_{ij}(t) = \mathbf{e}_i \cdot \mathbf{e}'_j(t)$。由于两套基矢都是右手正交归一基，矩阵 $R(t)$ 必满足

$$R^T R = I, \qquad \det R = +1,$$

即 $R(t) \in \mathrm{SO}(3)$。正交性保证刚体长度不变，$\det R = +1$ 排除镜像反射（手性不能连续翻转）。因此，自由刚体的位形空间不是欧氏空间 $\mathbb{R}^6$，而是直积流形 $\mathbb{R}^3 \times \mathrm{SO}(3)$。

### 2.2 角速度矢量：从 $R^T\dot{R} \in \mathfrak{so}(3)$ 导出

以下聚焦纯转动部分（令 $\mathbf{X}(t) = \mathbf{0}$，或将质心平动与绕质心转动按 König 定理分离）。对 $\mathbf{r}_\alpha(t) = R(t)\mathbf{r}'_\alpha$ 求时间导数（$\dot{\mathbf{r}}'_\alpha = \mathbf{0}$）：

$$\dot{\mathbf{r}}_\alpha = \dot{R}\,\mathbf{r}'_\alpha = R\bigl(R^T\dot{R}\bigr)\mathbf{r}'_\alpha.$$

对正交条件 $R^T R = I$ 两端求导，得

$$\dot{R}^T R + R^T\dot{R} = 0 \implies \bigl(R^T\dot{R}\bigr)^T = -R^T\dot{R}.$$

可见 $\Omega \equiv R^T\dot{R}$ 是一个 $3\times 3$ 实反对称矩阵，恰好属于 $\mathrm{SO}(3)$ 的**李代数 $\mathfrak{so}(3)$**。三维实反对称矩阵只有 3 个独立矩阵元，与三维矢量存在唯一的线性同构（通过 Levi-Civita 张量 $\epsilon_{ijk}$）：

$$\Omega \equiv R^T\dot{R} = \begin{pmatrix} 0 & -\omega_3 & \omega_2 \\ \omega_3 & 0 & -\omega_1 \\ -\omega_2 & \omega_1 & 0 \end{pmatrix} = \omega_k J_k, \qquad (J_k)_{ij} = -\epsilon_{ijk}.$$

这里的三个分量 $\boldsymbol{\omega}' = (\omega_1, \omega_2, \omega_3)^T$ 就是**瞬时角速度矢量在体坐标系中的分量**。直接矩阵乘法立得：对任意体坐标系列向量 $\mathbf{v}'$，有 $\Omega\mathbf{v}' = \boldsymbol{\omega}' \times \mathbf{v}'$。再由于 $\det R = +1$ 保持叉积不变，即 $R(\mathbf{a}\times\mathbf{b}) = (R\mathbf{a})\times(R\mathbf{b})$，代回质点速度公式便得到熟悉的刚体速度场：

$$\boxed{\;\dot{\mathbf{r}}_\alpha = R\bigl(\boldsymbol{\omega}' \times \mathbf{r}'_\alpha\bigr) = \bigl(R\boldsymbol{\omega}'\bigr) \times \bigl(R\mathbf{r}'_\alpha\bigr) = \boldsymbol{\omega} \times \mathbf{r}_\alpha,\;}$$

其中 $\boldsymbol{\omega} = R\boldsymbol{\omega}'$ 是同一个角速度矢量在惯性系中的分量，对应右不变反对称矩阵 $\dot{R}R^T = R(R^T\dot{R})R^T = [\boldsymbol{\omega}]_\times$。

这一步直接打通了经典刚体与量子角动量的桥梁：反对称基矩阵 $J_k$ 满足李代数对易关系

$$[J_a, J_b] = \epsilon_{abc} J_c,$$

绕固定轴 $\hat{\mathbf{n}}$ 转角 $\theta$ 的有限转动矩阵是 $R(\theta\hat{\mathbf{n}}) = \exp(\theta\,\hat{n}_k J_k)$。令厄米算符 $\hat{J}_k \equiv \mathrm{i}\hbar J_k$，便立刻得到量子力学角动量对易关系 $[\hat{J}_a, \hat{J}_b] = \mathrm{i}\hbar\epsilon_{abc}\hat{J}_c$（详见[量子力学书第 02 篇](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)）。可见角速度 $\boldsymbol{\omega}$ 并非凭空拼凑的"轴矢量"，而是位形曲线 $R(t) \subset \mathrm{SO}(3)$ 拉回到群单位元切空间 $\mathfrak{so}(3)$ 里的切矢量。

### 2.3 惯性系与体坐标系的时间导数关系

设 $\mathbf{A}(t)$ 是任意随时间变化的矢量，在惯性系和体坐标系中的分量列向量满足 $\mathbf{A}(t) = R(t)\mathbf{A}'(t)$。对时间求导：

$$\dot{\mathbf{A}} = \dot{R}\mathbf{A}' + R\dot{\mathbf{A}}' = R\Bigl(\dot{\mathbf{A}}' + R^T\dot{R}\,\mathbf{A}'\Bigr) = R\bigl(\dot{\mathbf{A}}' + \boldsymbol{\omega}'\times\mathbf{A}'\bigr).$$

写成不依赖基矢的矢量形式，即得旋转参考系求导法则：

$$\boxed{\;\left(\frac{\mathrm{d}\mathbf{A}}{\mathrm{d}t}\right)_{\text{惯}} = \left(\frac{\mathrm{d}\mathbf{A}}{\mathrm{d}t}\right)_{\text{体}} + \boldsymbol{\omega}\times\mathbf{A}.\;}$$

一个立刻有用的推论：取 $\mathbf{A} = \boldsymbol{\omega}$，由于 $\boldsymbol{\omega}\times\boldsymbol{\omega} = \mathbf{0}$，角加速度在惯性系和体坐标系中完全相等：$(\mathrm{d}\boldsymbol{\omega}/\mathrm{d}t)_{\text{惯}} = (\mathrm{d}\boldsymbol{\omega}/\mathrm{d}t)_{\text{体}}$。

## 3. 转动动能、惯量张量与主轴

### 3.1 动能分解与惯量张量的定义

取体坐标系原点位于质心 $\mathbf{X}$，则 $\sum_\alpha m_\alpha \mathbf{r}_\alpha = \mathbf{0}$（以下 $\mathbf{r}_\alpha$ 均指相对质心的位矢）。由 König 定理（[第 1 章](01-newtonian-mechanics-review.md)），总动能严格拆为质心平动动能与绕质心转动动能之和：

$$T = \frac{1}{2}M\dot{\mathbf{X}}^2 + T_{\text{rot}}, \qquad T_{\text{rot}} = \frac{1}{2}\sum_\alpha m_\alpha (\boldsymbol{\omega}\times\mathbf{r}_\alpha)^2,$$

其中 $M = \sum_\alpha m_\alpha$ 为刚体总质量。（若刚体有一点 $O$ 固定不动，则直接取原点在 $O$，$\dot{\mathbf{X}} = \mathbf{0}$，全动能就是 $T_{\text{rot}}$。）

利用矢量恒等式 $(\boldsymbol{\omega}\times\mathbf{r}_\alpha)^2 = \omega^2 r_\alpha^2 - (\boldsymbol{\omega}\cdot\mathbf{r}_\alpha)^2 = \omega_i\omega_j(r_\alpha^2\delta_{ij} - x_{\alpha i}x_{\alpha j})$，转动动能写成关于角速度的二次型：

$$T_{\text{rot}} = \frac{1}{2}I_{ij}\omega_i\omega_j = \frac{1}{2}\boldsymbol{\omega}^T I\,\boldsymbol{\omega},$$

其中**惯量张量**（inertia tensor）定义为

$$\boxed{\;I_{ij} \equiv \sum_\alpha m_\alpha\bigl(r_\alpha^2\delta_{ij} - x_{\alpha i}x_{\alpha j}\bigr).\;}$$

对连续质量分布 $\rho(\mathbf{r})$，把求和换成体积分 $\int \rho(\mathbf{r})(r^2\delta_{ij} - x_i x_j)\,\mathrm{d}^3 r$ 即可。对角元（如 $I_{11} = \sum_\alpha m_\alpha(x_{\alpha 2}^2 + x_{\alpha 3}^2)$）是绕坐标轴的转动惯量，非对角元（如 $I_{12} = -\sum_\alpha m_\alpha x_{\alpha 1}x_{\alpha 2}$）称为惯量积。

### 3.2 实对称矩阵的对角化：惯量主轴与主转动惯量

在惯性系中，坐标 $x_{\alpha i}(t)$ 随刚体转动不断变化，$I_{ij}(t)$ 是时间的复杂函数；**切入体坐标系后，$x_{\alpha i}$ 全是常量，$I_{ij}$ 变成常矩阵**——这就是我们宁愿承受非惯性项 $\boldsymbol{\omega}\times$、也要搬到体坐标系里做动力学的原因。

不仅如此，$I_{ij}$ 具有两条极强的代数性质：

1. **实对称性**：$I_{ij} = I_{ji} \in \mathbb{R}$；
2. **半正定性**：对任意非零矢量 $\boldsymbol{\omega}$，$\boldsymbol{\omega}^T I\boldsymbol{\omega} = \sum_\alpha m_\alpha \lvert\boldsymbol{\omega}\times\mathbf{r}_\alpha\rvert^2 \ge 0$（只要所有质点不共线，便严格正定）。

由线性代数的实对称矩阵谱定理，**总存在一组固结于刚体的正交归一基（惯量主轴，principal axes），使惯量张量完全对角化**：

$$I = \mathrm{diag}(I_1, I_2, I_3), \qquad I_1, I_2, I_3 \ge 0.$$

本征值 $I_1, I_2, I_3$ 称为**主转动惯量**。它们不能任意取值，必须满足**三角不等式**：

$$I_1 + I_2 = \sum_\alpha m_\alpha\bigl(x_{\alpha 1}^2 + x_{\alpha 2}^2 + 2x_{\alpha 3}^2\bigr) = I_3 + 2\sum_\alpha m_\alpha x_{\alpha 3}^2 \ge I_3,$$

以及其余两项轮换不等式。等号 $I_1 + I_2 = I_3$ 成立当且仅当所有质点落在 $x_3 = 0$ 平面内（平面刚体的**垂直轴定理**）。若刚体具有几何对称性，对称轴必是主轴，对称面的法线也必是主轴，往往无需解特征方程就能直接认出主轴方向。

### 3.3 角动量、平行轴定理与刚体分类

绕质心（或固定点 $O$）的角动量为

$$\mathbf{L} = \sum_\alpha m_\alpha \mathbf{r}_\alpha \times (\boldsymbol{\omega}\times\mathbf{r}_\alpha) = \sum_\alpha m_\alpha\bigl[r_\alpha^2\boldsymbol{\omega} - (\mathbf{r}_\alpha\cdot\boldsymbol{\omega})\mathbf{r}_\alpha\bigr] \implies L_i = I_{ij}\omega_j.$$

在主轴坐标系中，角动量与转动动能都极简：

$$L_1 = I_1\omega_1, \quad L_2 = I_2\omega_2, \quad L_3 = I_3\omega_3, \qquad T_{\text{rot}} = \frac{1}{2}\bigl(I_1\omega_1^2 + I_2\omega_2^2 + I_3\omega_3^2\bigr) = \frac{1}{2}\boldsymbol{\omega}\cdot\mathbf{L}.$$

此处有一个颠覆普物直觉的关键事实：**一般而言，角动量 $\mathbf{L}$ 与角速度 $\boldsymbol{\omega}$ 并不平行！** 只有当 $\boldsymbol{\omega}$ 恰好沿某条主轴方向（或刚体满足 $I_1 = I_2 = I_3$）时，$\mathbf{L}$ 才与 $\boldsymbol{\omega}$ 共线。强迫刚体绕非主轴匀速转动时，$\mathbf{L}$ 会绕着 $\boldsymbol{\omega}$ 扫出圆锥，轴承必须持续提供旋转的动反力矩（见自检问题 3）。

当原点从质心平移至点 $O$（$\mathbf{r}_\alpha = \mathbf{r}_\alpha^{\text{cm}} + \mathbf{a}$，其中 $\mathbf{a} = \mathbf{X} - \mathbf{r}_O$），利用 $\sum_\alpha m_\alpha \mathbf{r}_\alpha^{\text{cm}} = \mathbf{0}$ 展开即得张量形式的**平行轴定理（Steiner 定理）**：

$$I_{ij}(O) = I_{ij}(\text{cm}) + M\bigl(a^2\delta_{ij} - a_i a_j\bigr).$$

按三个主转动惯量的简并度，刚体分为三类：

| 刚体类型 | 主转动惯量关系 | 典型例子 |
| --- | --- | --- |
| 球陀螺（spherical top） | $I_1 = I_2 = I_3$ | 均匀球、均匀正立方体、正四面体分子（$\mathrm{CH}_4$） |
| 对称陀螺（symmetric top） | $I_1 = I_2 \neq I_3$ | 圆柱、圆锥、旋转椭球、对称分子（$\mathrm{NH}_3$）；$I_3 = 0$ 为线性转子 |
| 非对称陀螺（asymmetric top） | $I_1 \lt I_2 \lt I_3$ | 砖块、网球拍、水分子（$\mathrm{H}_2\mathrm{O}$） |

## 4. 欧拉角与体坐标系角速度

### 4.1 ZXZ 欧拉角 $(\phi,\theta,\psi)$ 的群分解

为了用 3 个广义坐标显式参数化 $\mathrm{SO}(3)$，采用 Landau 与 Goldstein 共同使用的 **ZXZ 欧拉角** $(\phi, \theta, \psi)$：从与惯性系重合的初始姿态出发，连续执行三次**随体（内禀）转动**得到当前姿态：

1. 绕 $z$ 轴（$\mathbf{e}_3$）转动进动角 $\phi \in [0, 2\pi)$，将原 $x$ 轴转至**节线**（line of nodes，即体 $12$ 平面与空间 $xy$ 平面的交线）；
2. 绕节线（当前 $x'$ 轴）转动章动角 $\theta \in [0, \pi]$，将 $z$ 轴倾斜至体 $3$ 轴 $\mathbf{e}'_3$；
3. 绕体 $3$ 轴（$\mathbf{e}'_3$）转动自转角 $\psi \in [0, 2\pi)$，完成体 $1, 2$ 轴在最终平面内的定位。

随体（内禀）连续转动对应矩阵的**右乘**，因此体坐标系到惯性系的转动矩阵分解为

$$\boxed{\;R(\phi,\theta,\psi) = R_z(\phi)\,R_x(\theta)\,R_z(\psi),\;}$$

其中标准单轴转动矩阵为

$$R_z(\alpha) = \begin{pmatrix} \cos\alpha & -\sin\alpha & 0 \\ \sin\alpha & \cos\alpha & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad R_x(\theta) = \begin{pmatrix} 1 & 0 & 0 \\ 0 & \cos\theta & -\sin\theta \\ 0 & \sin\theta & \cos\theta \end{pmatrix}.$$

检验体 $3$ 轴在惯性系中的方向：$\mathbf{e}'_3 = R\mathbf{e}_3 = R_z(\phi)R_x(\theta)(0,0,1)^T = (\sin\phi\sin\theta, -\cos\phi\sin\theta, \cos\theta)^T$，与 $\mathbf{e}_3$ 的夹角恰为 $\theta$，且 $\mathbf{e}_3 \times \mathbf{e}'_3 = \sin\theta\,(\cos\phi, \sin\phi, 0)^T$ 准确指向节线方向。

### 4.2 从 $R^T\dot{R}$ 直接导出 $\omega_1, \omega_2, \omega_3$

传统教材常在三维透视图里做三次投影求角速度分量，容易丢符号；直接利用 $\Omega = R^T\dot{R}$ 做代数计算既严格又零失误。注意到 $\dot{R}_z(\alpha) = R_z(\alpha)\dot\alpha J_3$ 与 $\dot{R}_x(\theta) = R_x(\theta)\dot\theta J_1$，展开 $\dot{R}$ 后左乘 $R^T = R_z(\psi)^T R_x(\theta)^T R_z(\phi)^T$：

$$R^T\dot{R} = R_z(\psi)^T R_x(\theta)^T \bigl(\dot\phi J_3\bigr) R_x(\theta) R_z(\psi) + R_z(\psi)^T \bigl(\dot\theta J_1\bigr) R_z(\psi) + \dot\psi J_3.$$

利用共轭恒等式 $U^T[\mathbf{v}]_\times U = [U^T\mathbf{v}]_\times$（对任意 $U \in \mathrm{SO}(3)$ 成立），立刻读出体坐标系角速度矢量：

$$\boldsymbol{\omega}' = \dot\phi\, R_z(\psi)^T R_x(\theta)^T \mathbf{e}_3 + \dot\theta\, R_z(\psi)^T \mathbf{e}_1 + \dot\psi\,\mathbf{e}_3.$$

逐项代入矩阵乘积：$R_x(\theta)^T\mathbf{e}_3 = (0, \sin\theta, \cos\theta)^T$，再左乘 $R_z(\psi)^T$ 得 $(\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)^T$；而 $R_z(\psi)^T\mathbf{e}_1 = (\cos\psi, -\sin\psi, 0)^T$。合并即得刚体运动学核心公式：

$$\boxed{\;\begin{aligned} \omega_1 &= \dot\phi\sin\theta\sin\psi + \dot\theta\cos\psi, \\ \omega_2 &= \dot\phi\sin\theta\cos\psi - \dot\theta\sin\psi, \\ \omega_3 &= \dot\phi\cos\theta + \dot\psi. \end{aligned}\;}$$

顺手算出垂直分量平方和（对称陀螺的动能会反复用到）：

$$\omega_1^2 + \omega_2^2 = \dot\phi^2\sin^2\theta + \dot\theta^2.$$

### 4.3 坐标奇点（万向节死锁）与 $\mathrm{SO}(3)$ 的全局拓扑

观察上述三式在 $\theta = 0$ 或 $\theta = \pi$ 处的行为：此时 $\sin\theta = 0$，体 $3$ 轴与空间 $z$ 轴重合，$\omega_3 = \dot\phi \pm \dot\psi$，唯有组合 $\phi \pm \psi$ 具有几何意义，而单独的 $\phi$ 与 $\psi$ 不确定——这就是工程上臭名昭著的**万向节死锁（gimbal lock）**。

它不是物理奇点，而是**坐标奇点**，就像球坐标 $(\theta,\varphi)$ 在南北极失效一样。其深层根源在于 $\mathrm{SO}(3)$ 作为三维紧致流形（拓扑上同胚于三维实射影空间 $\mathbb{R}P^3$，基本群 $\pi_1(\mathrm{SO}(3)) = \mathbb{Z}_2$）不能被单一无奇点的全局坐标卡覆盖。避开坐标奇点时，数值计算往往改用四元数（等价于 $\mathrm{SU}(2)$ 矩阵），正是[量子力学书第 02 篇](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)双重覆盖故事的经典工程注脚。

## 5. 刚体欧拉动力学方程

### 5.1 欧拉方程的推导

在惯性系中，刚体绕质心（或固定点 $O$）的角动量定理为（[第 1 章](01-newtonian-mechanics-review.md)）

$$\left(\frac{\mathrm{d}\mathbf{L}}{\mathrm{d}t}\right)_{\text{惯}} = \mathbf{N},$$

其中 $\mathbf{N}$ 是全部外力对质心（或固定点 $O$）的总力矩。代入第 2.3 节的体坐标系导数公式：

$$\left(\frac{\mathrm{d}\mathbf{L}}{\mathrm{d}t}\right)_{\text{体}} + \boldsymbol{\omega}\times\mathbf{L} = \mathbf{N}.$$

选择体坐标系与**惯量主轴**重合，于是 $I_1, I_2, I_3$ 为常数，且 $L_i = I_i\omega_i$，从而 $(\mathrm{d}L_i/\mathrm{d}t)_{\text{体}} = I_i\dot\omega_i$。展开叉积 $(\boldsymbol{\omega}\times\mathbf{L})_1 = \omega_2 L_3 - \omega_3 L_2 = (I_3 - I_2)\omega_2\omega_3$ 及轮换项，即得**刚体欧拉动力学方程**：

$$\boxed{\;\begin{aligned} I_1\dot\omega_1 + (I_3 - I_2)\omega_2\omega_3 &= N_1, \\ I_2\dot\omega_2 + (I_1 - I_3)\omega_3\omega_1 &= N_2, \\ I_3\dot\omega_3 + (I_2 - I_1)\omega_1\omega_2 &= N_3. \end{aligned}\;}$$

值得留意这套方程的精妙分工：它是一个关于 $(\omega_1,\omega_2,\omega_3)$ 的一阶非线性常微分方程组，**形式上不显含欧拉角**。当外力矩 $\mathbf{N} = \mathbf{0}$（自由刚体）或 $\mathbf{N}$ 只依赖 $\boldsymbol{\omega}$ 时，方程组完全封闭，可先解出 $\boldsymbol{\omega}(t)$，再代回第 4.2 节的运动学方程求刚体在空间中的取向 $(\phi(t),\theta(t),\psi(t))$。但若外力矩依赖空间取向（如重力矩），$N_i$ 会显含欧拉角，此时往往直接用拉格朗日方程更省力（第 7 节）。

### 5.2 自由刚体的两个守恒量与 Poinsot 几何图像

当 $\mathbf{N} = \mathbf{0}$ 时，虽然角动量 $\mathbf{L}$ 在惯性系中是常矢量，但在随体主轴系中各分量 $L_i = I_i\omega_i$ 随时间演化。直接用欧拉方程验证，有两个标量组合严格守恒：

1. **转动动能** $E = \frac{1}{2}(I_1\omega_1^2 + I_2\omega_2^2 + I_3\omega_3^2)$：将三式分别乘以 $\omega_1, \omega_2, \omega_3$ 相加，
   $$\frac{\mathrm{d}E}{\mathrm{d}t} = -\bigl[(I_3 - I_2) + (I_1 - I_3) + (I_2 - I_1)\bigr]\omega_1\omega_2\omega_3 = 0.$$

2. **角动量模方** $L^2 = I_1^2\omega_1^2 + I_2^2\omega_2^2 + I_3^2\omega_3^2$：将三式分别乘以 $I_1\omega_1, I_2\omega_2, I_3\omega_3$ 相加，
   $$\frac{1}{2}\frac{\mathrm{d}(L^2)}{\mathrm{d}t} = -\bigl[I_1(I_3 - I_2) + I_2(I_1 - I_3) + I_3(I_2 - I_1)\bigr]\omega_1\omega_2\omega_3 = 0.$$

在体坐标系的角动量空间 $(L_1, L_2, L_3)$ 中，这两条守恒律把 $\mathbf{L}(t)$ 的末端锁死在两个曲面的交线上：

$$L_1^2 + L_2^2 + L_3^2 = L^2 \quad (\text{半径为 } L \text{ 的球面}), \qquad \frac{L_1^2}{2I_1} + \frac{L_2^2}{2I_2} + \frac{L_3^2}{2I_3} = E \quad (\text{半轴为 } \sqrt{2I_i E} \text{ 的能量椭球}).$$

若排列主转动惯量使 $I_1 \le I_2 \le I_3$，交线存在当且仅当椭球最小半轴不大于球半径且最大半轴不小于球半径，即

$$\frac{L^2}{2I_3} \le E \le \frac{L^2}{2I_1}.$$

这幅几何图像（与 Poinsot 惯量椭球等价）不解微分方程就能看穿自由刚体的全部定性行为——球陀螺 $I_1 = I_2 = I_3$ 时两曲面退化为同一球面，此时 $\dot{\boldsymbol{\omega}} = \mathbf{0}$，任何轴都是稳定定轴转动；而更丰富的现象出现在对称陀螺和非对称刚体中。

## 6. 自由刚体的两个经典现象：规则进动与网球拍定理

### 6.1 自由对称陀螺的规则进动

设刚体不受外力矩（$\mathbf{N} = \mathbf{0}$）且为对称陀螺：$I_1 = I_2 \neq I_3$。欧拉方程立刻大幅简化：

$$I_3\dot\omega_3 = 0 \implies \omega_3 = \text{const},$$

$$I_1\dot\omega_1 + (I_3 - I_1)\omega_3\omega_2 = 0, \qquad I_1\dot\omega_2 - (I_3 - I_1)\omega_3\omega_1 = 0.$$

定义体坐标系内的角频率

$$\Omega_b \equiv \frac{I_3 - I_1}{I_1}\omega_3,$$

引入复组合 $\omega_+ \equiv \omega_1 + \mathrm{i}\omega_2$，前两式合写为 $\dot\omega_+ = \mathrm{i}\Omega_b\omega_+$，通解立得

$$\omega_1(t) = \omega_\perp\cos(\Omega_b t + \delta), \qquad \omega_2(t) = \omega_\perp\sin(\Omega_b t + \delta), \qquad \omega_3 = \text{const}.$$

**物理图像（体坐标系）**：瞬时角速度 $\boldsymbol{\omega}$ 的大小 $\sqrt{\omega_\perp^2 + \omega_3^2}$ 及与对称轴 $\mathbf{e}'_3$ 的夹角都保持恒定，$\boldsymbol{\omega}$ 绕对称轴 $\mathbf{e}'_3$ 以角速度 $\Omega_b$ 做匀速圆周运动（体极锥）。

**物理图像（惯性系）**：在惯性系中 $\mathbf{L}$ 是固定不变的常矢量。取空间 $z$ 轴沿 $\mathbf{L}$ 方向，则 $\mathbf{L}$ 在体坐标系中的分量为 $L_i = L(\mathbf{e}_3\cdot\mathbf{e}'_i)$，即

$$L_1 = L\sin\theta\sin\psi, \qquad L_2 = L\sin\theta\cos\psi, \qquad L_3 = L\cos\theta.$$

由于 $L_3 = I_3\omega_3$ 为常数，对称轴 $\mathbf{e}'_3$ 与角动量 $\mathbf{L}$ 的夹角 $\theta$ 恒定（$\dot\theta = 0$）。把 $\dot\theta = 0$ 代入第 4.2 节的欧拉角速度公式，得 $\omega_1 = \dot\phi\sin\theta\sin\psi$、$\omega_2 = \dot\phi\sin\theta\cos\psi$；再对照 $L_1 = I_1\omega_1$ 与 $L_2 = I_1\omega_2$（$\sin\theta \neq 0$），立刻读出**空间规则进动角速度**与自转角速度：

$$\boxed{\;\dot\phi = \frac{L}{I_1}, \qquad \dot\psi = \omega_3 - \dot\phi\cos\theta = -\frac{I_3 - I_1}{I_1}\omega_3 = -\Omega_b.\;}$$

此外，$\mathbf{L} = I_1\boldsymbol{\omega} + (I_3 - I_1)\omega_3\mathbf{e}'_3$ 表明 $\mathbf{L}$、$\boldsymbol{\omega}$ 与对称轴 $\mathbf{e}'_3$ 始终共面，且后两者以同一角速度 $\dot\phi = L/I_1$ 绕固定方向 $\mathbf{L}$ 匀速旋转。一个著名实例是地球的自由章动：地球近似为扁球对称陀螺，$(I_3 - I_1)/I_1 \approx 1/305$，按刚体模型自转轴绕对称轴的体进动周期应为 $T_b \approx 305$ 天（实际观测到的 Chandler 摆动周期约 433 天，差值来自地球弹性形变与海洋流动）。

### 6.2 自由非对称刚体的网球拍定理（中间轴不稳定性）

考虑自由非对称刚体，三个主转动惯量严格不等：$I_1 \lt I_2 \lt I_3$。显然，纯绕任意一条主轴的匀速转动都是欧拉方程的定态解（例如 $\boldsymbol{\omega} = (\Omega_0, 0, 0)$），但它们是否稳定？

**1. 绕最小主轴（1 轴）的线性稳定性**：设 $\omega_1 = \Omega_0 + \delta\omega_1$，$\omega_2 = \delta\omega_2$，$\omega_3 = \delta\omega_3$，其中 $\lvert\delta\omega_i\rvert \ll \lvert\Omega_0\rvert$。对自由欧拉方程保留到微扰一阶项：

$$I_1\delta\dot\omega_1 = 0, \qquad I_2\delta\dot\omega_2 + (I_1 - I_3)\Omega_0\,\delta\omega_3 = 0, \qquad I_3\delta\dot\omega_3 + (I_2 - I_1)\Omega_0\,\delta\omega_2 = 0.$$

对第二式求导并代入第三式消去 $\delta\dot\omega_3$：

$$\delta\ddot\omega_2 + \lambda_1^2\,\delta\omega_2 = 0, \qquad \lambda_1^2 \equiv \frac{(I_3 - I_1)(I_2 - I_1)}{I_2 I_3}\Omega_0^2 \gt 0.$$

因 $I_3 - I_1 \gt 0$ 且 $I_2 - I_1 \gt 0$，系数 $\lambda_1^2$ 严格为正，微扰做有界简谐振荡——**绕最小主轴的转动稳定**。

**2. 绕最大主轴（3 轴）的线性稳定性**：由指标对称性，互换 $1 \leftrightarrow 3$，微扰 $\delta\omega_1, \delta\omega_2$ 满足

$$\delta\ddot\omega_1 + \lambda_3^2\,\delta\omega_1 = 0, \qquad \lambda_3^2 \equiv \frac{(I_3 - I_1)(I_3 - I_2)}{I_1 I_2}\Omega_0^2 \gt 0.$$

因 $I_3 - I_1 \gt 0$ 且 $I_3 - I_2 \gt 0$，微扰同样做有界简谐振荡——**绕最大主轴的转动也稳定**。

**3. 绕中间主轴（2 轴）的线性不稳定性**：设 $\omega_2 = \Omega_0 + \delta\omega_2$，$\omega_1 = \delta\omega_1$，$\omega_3 = \delta\omega_3$。线性化欧拉方程：

$$I_2\delta\dot\omega_2 = 0, \qquad I_1\delta\dot\omega_1 + (I_3 - I_2)\Omega_0\,\delta\omega_3 = 0, \qquad I_3\delta\dot\omega_3 + (I_2 - I_1)\Omega_0\,\delta\omega_1 = 0.$$

对第二式求导并代入第三式：

$$\boxed{\;\delta\ddot\omega_1 = +\gamma^2\,\delta\omega_1, \qquad \gamma \equiv \lvert\Omega_0\rvert\sqrt{\frac{(I_3 - I_2)(I_2 - I_1)}{I_1 I_3}} \gt 0.\;}$$

正号彻底改变了命运：通解为 $\delta\omega_1(t) = A e^{\gamma t} + B e^{-\gamma t}$，几乎任何微小扰动都会以速率 $\gamma$ **指数放大**——**绕中间主轴的转动不稳定！**

回到第 5.2 节的球面–椭球交线图，原因一目了然：

- 在最小轴极点 $\pm L\mathbf{e}'_1$（$E = L^2/(2I_1)$）和最大轴极点 $\pm L\mathbf{e}'_3$（$E = L^2/(2I_3)$）附近，交线是紧绕极点的小闭合椭圆（椭圆不动点 / 中心），微扰永远被圈在极点邻域内；
- 在中间轴极点 $\pm L\mathbf{e}'_2$（$E = L^2/(2I_2)$）处，球面与椭球相交成两条在 $\pm L\mathbf{e}'_2$ 交叉的**分界线（separatrix）**，极点是双曲鞍点。微扰一旦偏离极点，角动量矢量在体坐标系中就会沿着分界线一路滑向对跖极点 $-L\mathbf{e}'_2$，再滑回 $+L\mathbf{e}'_2$（严格非线性解见自检问题 4）。

因为惯性系中 $\mathbf{L}$ 方向不变，体坐标系中 $\mathbf{L}$ 从 $+\mathbf{e}'_2$ 翻到 $-\mathbf{e}'_2$ 意味着**整个刚体在空中干净地翻转 $180^\circ$**。把网球拍（或手机）绕中间轴抛起旋转，每次落地柄面都会莫名翻面；空间站失重环境下飞旋的蝶形螺母周期性原地翻转（**贾尼别科夫效应**，Dzhanibekov effect），正是同一条网球拍定理的生动上演。

## 7. 重对称陀螺：循环坐标、有效势与进动–章动

### 7.1 拉格朗日量与两个循环坐标

现在加上重力：一质量为 $M$ 的对称陀螺（$I_1 = I_2 \neq I_3$），其对称轴上一点 $O$ 固定在均匀重力场 $\mathbf{g} = -g\mathbf{e}_3$ 中，质心距固定点 $O$ 的距离为 $\ell$（$I_1, I_3$ 均相对固定点 $O$ 计算，由 Steiner 定理有 $I_1 = I_1^{\text{cm}} + M\ell^2$、$I_3 = I_3^{\text{cm}}$）。

此处顺理成章引入拉格朗日语言（[第 5 章](05-least-action-principle.md)与[第 6 章](06-noether-theorem.md)将系统建立这套对称性框架）：把第 4.2 节的 $\omega_i$ 代入 $T = \frac{1}{2}I_1(\omega_1^2 + \omega_2^2) + \frac{1}{2}I_3\omega_3^2$，重力势能为 $V = Mg\ell\cos\theta$，得到拉格朗日量：

$$\mathcal{L}(\theta,\dot\phi,\dot\theta,\dot\psi) = \frac{1}{2}I_1\bigl(\dot\theta^2 + \dot\phi^2\sin^2\theta\bigr) + \frac{1}{2}I_3\bigl(\dot\psi + \dot\phi\cos\theta\bigr)^2 - Mg\ell\cos\theta.$$

审视对称性：$\mathcal{L}$ **不显含 $\phi$**（绕竖直空间 $z$ 轴的 $\mathrm{SO}(2)$ 对称性），**不显含 $\psi$**（绕陀螺对称轴 $\mathbf{e}'_3$ 的 $\mathrm{SO}(2)$ 对称性），也**不显含时间 $t$**。两个**循环坐标**（cyclic coordinates）$\psi, \phi$ 立刻给出两个守恒的广义动量：

$$p_\psi = \frac{\partial\mathcal{L}}{\partial\dot\psi} = I_3\bigl(\dot\psi + \dot\phi\cos\theta\bigr) = I_3\omega_3 = L_3 = \text{const},$$

$$p_\phi = \frac{\partial\mathcal{L}}{\partial\dot\phi} = I_1\dot\phi\sin^2\theta + I_3\bigl(\dot\psi + \dot\phi\cos\theta\bigr)\cos\theta = I_1\dot\phi\sin^2\theta + p_\psi\cos\theta = L_z = \text{const}.$$

它们的物理身份清清楚楚：$p_\psi = L_3$ 是角动量沿体对称轴的分量（重力矩沿节线垂直于 $\mathbf{e}'_3$，故 $N_3 = 0$），$p_\phi = L_z$ 是角动量沿空间竖直轴的分量（重力矩水平，故 $N_z = 0$）。再加上能量守恒

$$E = \frac{1}{2}I_1\dot\theta^2 + \frac{1}{2}I_1\dot\phi^2\sin^2\theta + \frac{1}{2}I_3\omega_3^2 + Mg\ell\cos\theta = \text{const},$$

3 个自由度配齐 3 个独立的对合守恒量，重对称陀螺是完全可积系统（Lagrange 陀螺）。

### 7.2 降维到一维有效势

由 $p_\phi$ 解出进动角速度：

$$\dot\phi = \frac{p_\phi - p_\psi\cos\theta}{I_1\sin^2\theta}.$$

代回能量公式，并把常量自转能量 $\frac{p_\psi^2}{2I_3}$ 吸收到约化能量 $E' \equiv E - \frac{p_\psi^2}{2I_3}$ 中，三维刚体运动便像[第 2 章 Kepler 问题](02-central-force-kepler.md)一样彻底降维为一维等效粒子运动：

$$E' = \frac{1}{2}I_1\dot\theta^2 + V_{\mathrm{eff}}(\theta),$$

$$\boxed{\;V_{\mathrm{eff}}(\theta) = \frac{(p_\phi - p_\psi\cos\theta)^2}{2I_1\sin^2\theta} + Mg\ell\cos\theta.\;}$$

### 7.3 章动、三种进动形态与规则进动条件

在一般情况（$p_\phi \neq \pm p_\psi$）下，当 $\theta \to 0$ 或 $\theta \to \pi$ 时，$\sin^2\theta \to 0$ 使有效势 $V_{\mathrm{eff}}(\theta) \to +\infty$。因此 $V_{\mathrm{eff}}(\theta)$ 在 $(0,\pi)$ 上必存在唯一极小值点 $\theta_0$。对给定能量 $E' \gt V_{\mathrm{eff}}(\theta_0)$，方程 $V_{\mathrm{eff}}(\theta) = E'$ 在 $(0,\pi)$ 内有两个转折点 $\theta_1 \lt \theta_0 \lt \theta_2$：

- **章动（nutation）**：倾斜角 $\theta(t)$ 在两个平行纬圈 $\theta_1$ 与 $\theta_2$ 之间周期往复"点头"；
- **进动的三种形态**：与此同时，进动速率 $\dot\phi = \frac{p_\phi - p_\psi\cos\theta}{I_1\sin^2\theta}$ 的符号取决于临界值 $\cos\theta_* \equiv p_\phi / p_\psi$ 与区间 $[\cos\theta_2, \cos\theta_1]$ 的相对位置：
  1. $\cos\theta_* \notin [\cos\theta_2, \cos\theta_1]$：$\dot\phi$ 永不变号，对称轴末端在单位球面上画出波浪形单向进动曲线；
  2. $\cos\theta_* = \cos\theta_1$（典型初态：给高速旋转的陀螺一个初始倾角 $\theta_1$，从 $\dot\theta = \dot\phi = 0$ 静止释放）：在最高点 $\theta_1$ 处 $\dot\phi = 0$，轨迹形成向上的**尖点（cusps）**；
  3. $\cos\theta_2 \lt \cos\theta_* \lt \cos\theta_1$：$\dot\phi$ 在上下转折点之间反号，轨迹画出打结的**回环（loops）**。

当 $E' = V_{\mathrm{eff}}(\theta_0)$ 时，陀螺静止在有效势谷底 $\theta \equiv \theta_0$，章动消失，做纯粹的**规则进动**（$\dot\theta = 0$，$\dot\phi = \text{const}$）。求 $V'_{\mathrm{eff}}(\theta_0) = 0$：

$$V'_{\mathrm{eff}}(\theta_0) = \frac{(p_\phi - p_\psi\cos\theta_0)p_\psi}{I_1\sin\theta_0} - \frac{(p_\phi - p_\psi\cos\theta_0)^2\cos\theta_0}{I_1\sin^3\theta_0} - Mg\ell\sin\theta_0 = 0.$$

将 $p_\phi - p_\psi\cos\theta_0 = I_1\dot\phi\sin^2\theta_0$ 与 $p_\psi = I_3\omega_3$ 代入，约去非零因子 $\sin\theta_0$，即得规则进动角速度 $\dot\phi$ 满足的二次方程：

$$\boxed{\;I_1\cos\theta_0\,\dot\phi^2 - I_3\omega_3\,\dot\phi + Mg\ell = 0.\;}$$

当 $\theta_0 \lt \pi/2$（陀螺斜向上）时，实数解存在的条件是判别式非负：

$$I_3^2\omega_3^2 \ge 4 I_1 Mg\ell\cos\theta_0.$$

可见自转必须足够快，才能在倾角 $\theta_0$ 处稳住规则进动。在**快陀螺极限**（$I_3^2\omega_3^2 \gg 4I_1 Mg\ell\cos\theta_0$）下，两个实根清晰分离：

- **慢进动根**：$\dot\phi_- \approx \dfrac{Mg\ell}{I_3\omega_3}$——这正是日常看到的陀螺缓慢水平进动，用角动量定理近似可直觉读作 $\dot\phi_- \approx \dfrac{N_{\text{重力}}}{L_3\sin\theta_0}$；
- **快进动根**：$\dot\phi_+ \approx \dfrac{I_3\omega_3}{I_1\cos\theta_0}$——重力几乎可以忽略，退化为第 6.1 节的自由对称陀螺进动 $\dot\phi = L/I_1$。

当 $\theta_0 = 0$（陀螺竖直直立旋转，即**睡眠陀螺**）时，必须满足 $\lvert\omega_3\rvert \gt 2\sqrt{I_1 Mg\ell}/I_3$ 才能克服重力倾倒保持稳定（完整推导见自检问题 5）。

## 小结

| 层次 | 核心对象与方程 | 本质与物理洞见 |
| --- | --- | --- |
| 运动学 | $R \in \mathrm{SO}(3)$，$\Omega = R^T\dot{R} \in \mathfrak{so}(3)$，$\dot{\mathbf{r}} = \boldsymbol{\omega}\times\mathbf{r}$ | 角速度是群流形切矢量；旋转系求导附加 $\boldsymbol{\omega}\times$ |
| 惯量几何 | $I_{ij} = \sum_\alpha m_\alpha(r_\alpha^2\delta_{ij} - x_{\alpha i}x_{\alpha j})$，$L_i = I_{ij}\omega_j$ | 实对称矩阵必可正交对角化；一般 $\mathbf{L} \nparallel \boldsymbol{\omega}$ |
| 欧拉角 | $R = R_z(\phi)R_x(\theta)R_z(\psi)$，$\omega_1 = \dot\phi\sin\theta\sin\psi + \dot\theta\cos\psi$ 等 | 参数化 $\mathrm{SO}(3)$；$\theta = 0,\pi$ 坐标奇点反映全局拓扑 |
| 动力学 | $I_1\dot\omega_1 + (I_3 - I_2)\omega_2\omega_3 = N_1$（及轮换） | 自由刚体沿球面–椭球交线运动；中间轴是双曲鞍点 |
| 重对称陀螺 | $V_{\mathrm{eff}}(\theta) = \frac{(p_\phi - p_\psi\cos\theta)^2}{2I_1\sin^2\theta} + Mg\ell\cos\theta$ | 两个 $\mathrm{SO}(2)$ 对称性降维至一维，给出章动与快/慢进动 |

**通向下游的接口**：

- 本章重对称陀螺已抢先展示了循环坐标与对称性的威力——[第 5 章](05-least-action-principle.md)与[第 6 章](06-noether-theorem.md)将把这套手法提炼为最小作用量原理与 Noether 定理；
- 刚体动能的二次型对角化在[第 7 章小振动](07-small-oscillations.md)中化身为广义本征值问题与简正模；
- $\mathrm{SO}(3)$ 与 $\mathfrak{so}(3)$ 在[量子力学书第 02 篇](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)中升格为角动量算符与 $\mathrm{SU}(2)$ 双重覆盖，而刚体转动哈密顿量 $H = \frac{\hat{L}_1^2}{2I_1} + \frac{\hat{L}_2^2}{2I_2} + \frac{\hat{L}_3^2}{2I_3}$ 直接决定双原子与多原子分子的转动光谱（并进入[热统书](../../thermal-physics/README.md)的分子配分函数）。

## 自检问题

**1.** 考虑一块质量为 $M$、边长为 $a$ 的均匀正方形薄板，放在 $xy$ 平面内，四个顶点位于 $(0,0)$、$(a,0)$、$(a,a)$、$(0,a)$。以原点 $(0,0,0)$ 为体坐标系原点，求该薄板在此坐标系下的惯量张量矩阵 $I_{ij}$，再将其正交对角化求出主转动惯量与主轴方向，并用平行轴定理与垂直轴定理交叉检验结果。

<details markdown="1"><summary>点击显示答案</summary>

薄板面密度 $\sigma = M/a^2$，所有质点满足 $z = 0$。逐项积分：

$$I_{xx} = \int_0^a\int_0^a \sigma y^2\,\mathrm{d}x\,\mathrm{d}y = \frac{M}{a^2}\cdot a \cdot \frac{a^3}{3} = \frac{1}{3}Ma^2, \qquad I_{yy} = \int_0^a\int_0^a \sigma x^2\,\mathrm{d}x\,\mathrm{d}y = \frac{1}{3}Ma^2,$$

$$I_{zz} = \int_0^a\int_0^a \sigma(x^2 + y^2)\,\mathrm{d}x\,\mathrm{d}y = \frac{2}{3}Ma^2,$$

$$I_{xy} = I_{yx} = -\int_0^a\int_0^a \sigma xy\,\mathrm{d}x\,\mathrm{d}y = -\frac{M}{a^2}\left(\frac{a^2}{2}\right)^2 = -\frac{1}{4}Ma^2, \qquad I_{xz} = I_{yz} = 0.$$

故惯量张量矩阵为

$$I = Ma^2 \begin{pmatrix} 1/3 & -1/4 & 0 \\ -1/4 & 1/3 & 0 \\ 0 & 0 & 2/3 \end{pmatrix}.$$

$z$ 轴已与其他两轴解耦，给出主转动惯量 $I_3 = \frac{2}{3}Ma^2$，对应主轴 $\hat{\mathbf{u}}_3 = (0,0,1)^T$。对左上 $2\times 2$ 块求解特征方程：

$$\left(\frac{1}{3} - \lambda\right)^2 - \left(-\frac{1}{4}\right)^2 = 0 \implies \lambda = \frac{1}{3} \pm \frac{1}{4} = \frac{7}{12}, \;\frac{1}{12}.$$

于是另外两个主转动惯量与归一化主轴为：

- $I_1 = \dfrac{1}{12}Ma^2$，代入 $\left(\frac{1}{3} - \frac{1}{12}\right)v_x - \frac{1}{4}v_y = 0 \implies v_x = v_y$，主轴为 $\hat{\mathbf{u}}_1 = \dfrac{1}{\sqrt{2}}(1, 1, 0)^T$（沿过原点与质心的对角线）；
- $I_2 = \dfrac{7}{12}Ma^2$，代入得 $v_x = -v_y$，主轴为 $\hat{\mathbf{u}}_2 = \dfrac{1}{\sqrt{2}}(-1, 1, 0)^T$（垂直于该对角线）。

**交叉检验**：
1. 垂直轴定理：$I_1 + I_2 = \frac{1}{12}Ma^2 + \frac{7}{12}Ma^2 = \frac{8}{12}Ma^2 = \frac{2}{3}Ma^2 = I_3$，成立；
2. 平行轴定理：绕质心 $(a/2, a/2, 0)$ 的平面内任意轴转动惯量均为 $I_{\text{cm}} = \frac{1}{12}Ma^2$。主轴 $\hat{\mathbf{u}}_1$ 正好穿过质心（垂直距离 $d_1 = 0$），故 $I_1 = \frac{1}{12}Ma^2$；主轴 $\hat{\mathbf{u}}_2$ 到质心的垂直距离为 $d_2 = \sqrt{(a/2)^2 + (a/2)^2} = a/\sqrt{2}$，故 $I_2 = \frac{1}{12}Ma^2 + M(a/\sqrt{2})^2 = \frac{7}{12}Ma^2$，完全一致。

</details>

**2.** 模仿正文第 4.2 节的代数方法，从右不变矩阵 $\dot{R}R^T \in \mathfrak{so}(3)$ 与 $R = R_z(\phi)R_x(\theta)R_z(\psi)$ 直接导出角速度矢量在**惯性系（空间坐标系）**中的三个分量 $\omega_x, \omega_y, \omega_z$；检验 $\omega_x^2 + \omega_y^2 + \omega_z^2 = \omega_1^2 + \omega_2^2 + \omega_3^2$，并结合结果说明 $\theta = 0$ 时为何发生万向节死锁。

<details markdown="1"><summary>点击显示答案</summary>

对 $R = R_z(\phi)R_x(\theta)R_z(\psi)$ 求导后右乘 $R^T = R_z(\psi)^T R_x(\theta)^T R_z(\phi)^T$，利用 $\dot{R}_z(\phi) = \dot\phi J_3 R_z(\phi)$（$J_3$ 与 $R_z$ 可交换）、$\dot{R}_x(\theta) = \dot\theta J_1 R_x(\theta)$ 与 $\dot{R}_z(\psi) = \dot\psi J_3 R_z(\psi)$：

$$\dot{R}R^T = \dot\phi J_3 + R_z(\phi)\bigl(\dot\theta J_1\bigr)R_z(\phi)^T + R_z(\phi)R_x(\theta)\bigl(\dot\psi J_3\bigr)R_x(\theta)^T R_z(\phi)^T.$$

利用共轭恒等式 $U[\mathbf{v}]_\times U^T = [U\mathbf{v}]_\times$，惯性系角速度列向量为

$$\boldsymbol{\omega}_{\text{惯}} = \dot\phi\,\mathbf{e}_3 + \dot\theta\,R_z(\phi)\mathbf{e}_1 + \dot\psi\,R_z(\phi)R_x(\theta)\mathbf{e}_3.$$

逐项计算：

$$R_z(\phi)\mathbf{e}_1 = \begin{pmatrix} \cos\phi \\ \sin\phi \\ 0 \end{pmatrix}, \qquad R_z(\phi)R_x(\theta)\mathbf{e}_3 = R_z(\phi)\begin{pmatrix} 0 \\ -\sin\theta \\ \cos\theta \end{pmatrix} = \begin{pmatrix} \sin\phi\sin\theta \\ -\cos\phi\sin\theta \\ \cos\theta \end{pmatrix}.$$

合并即得空间坐标系角速度分量：

$$\omega_x = \dot\theta\cos\phi + \dot\psi\sin\theta\sin\phi, \qquad \omega_y = \dot\theta\sin\phi - \dot\psi\sin\theta\cos\phi, \qquad \omega_z = \dot\phi + \dot\psi\cos\theta.$$

检验模方不变性：

$$\omega_x^2 + \omega_y^2 + \omega_z^2 = \bigl(\dot\theta^2 + \dot\psi^2\sin^2\theta\bigr) + \bigl(\dot\phi + \dot\psi\cos\theta\bigr)^2 = \dot\theta^2 + \dot\phi^2 + \dot\psi^2 + 2\dot\phi\dot\psi\cos\theta,$$

而体坐标系模方为

$$\omega_1^2 + \omega_2^2 + \omega_3^2 = \bigl(\dot\theta^2 + \dot\phi^2\sin^2\theta\bigr) + \bigl(\dot\psi + \dot\phi\cos\theta\bigr)^2 = \dot\theta^2 + \dot\phi^2 + \dot\psi^2 + 2\dot\phi\dot\psi\cos\theta,$$

两者恒等（反映 $\boldsymbol{\omega}_{\text{惯}} = R\boldsymbol{\omega}'$ 且 $R$ 保范数）。

当 $\theta = 0$ 时，$\omega_x = \dot\theta\cos\phi$、$\omega_y = \dot\theta\sin\phi$、$\omega_z = \dot\phi + \dot\psi$。此时把 $(\dot\phi, \dot\theta, \dot\psi)$ 映射到 $(\omega_x, \omega_y, \omega_z)$ 的雅可比矩阵行列式为 $\det = -\sin\theta = 0$，映射降秩：第一个转动轴 $\mathbf{e}_3$ 与第三个转动轴 $\mathbf{e}'_3$ 重合，无法靠 $(\dot\phi, \dot\theta, \dot\psi)$ 的微小变化沿垂直于节线的水平方向产生角速度（除非 $\phi$ 发生跳变），即万向节死锁。

</details>

**3.** 一根质量为 $M$、长度为 $2\ell$ 的均匀细直杆（截面半径可忽略），中心固定在一根刚性转轴上，杆与转轴的夹角恒为 $\alpha$。电机驱动该转轴以恒定角速度 $\boldsymbol{\omega}$ 旋转。利用欧拉动力学方程求转轴必须施加给细杆的外力矩 $\mathbf{N}$（给出在体主轴系中的各分量与大小），并说明此力矩何时为零。

<details markdown="1"><summary>点击显示答案</summary>

取体主轴系原点在杆的质心，$\mathbf{e}'_3$ 沿细杆方向，$\mathbf{e}'_1$ 选在由细杆与 $\boldsymbol{\omega}$ 张成的平面内，使 $\mathbf{e}'_2$ 垂直于该平面。

细杆的主转动惯量为

$$I_1 = I_2 = \int_{-\ell}^{\ell} \frac{M}{2\ell}z^2\,\mathrm{d}z = \frac{1}{3}M\ell^2, \qquad I_3 = 0.$$

由于转轴以恒定角速度转动且杆与转轴夹角固定，$\boldsymbol{\omega}$ 在体主轴系中的分量是常数：

$$\omega_1 = \omega\sin\alpha, \qquad \omega_2 = 0, \qquad \omega_3 = \omega\cos\alpha, \qquad \dot\omega_1 = \dot\omega_2 = \dot\omega_3 = 0.$$

直接代入刚体欧拉动力学方程：

$$N_1 = I_1\dot\omega_1 + (I_3 - I_2)\omega_2\omega_3 = 0,$$

$$N_2 = I_2\dot\omega_2 + (I_1 - I_3)\omega_3\omega_1 = I_1\omega^2\sin\alpha\cos\alpha = \frac{1}{6}M\ell^2\omega^2\sin(2\alpha),$$

$$N_3 = I_3\dot\omega_3 + (I_2 - I_1)\omega_1\omega_2 = 0.$$

因此外力矩为 $\mathbf{N} = \frac{1}{6}M\ell^2\omega^2\sin(2\alpha)\,\mathbf{e}'_2$，大小恒为 $\frac{1}{6}M\ell^2\omega^2\lvert\sin(2\alpha)\rvert$，方向始终垂直于细杆和转轴所决定的平面（在惯性系中随细杆以角速度 $\omega$ 旋转）。

物理上，角动量 $\mathbf{L} = (I_1\omega\sin\alpha, 0, 0)$ 垂直于细杆而不平行于 $\boldsymbol{\omega}$，随杆旋转时 $\mathbf{L}$ 不断改变方向，需外力矩 $\mathbf{N} = \boldsymbol{\omega}\times\mathbf{L}$ 维持。当且仅当 $\alpha = 0$（转轴沿 $\mathbf{e}'_3$）或 $\alpha = \pi/2$（转轴在 $\mathbf{e}'_1\mathbf{e}'_2$ 主平面内）时，$\sin(2\alpha) = 0$，$\boldsymbol{\omega}$ 沿主轴方向，动反力矩为零（机械工程中的动平衡条件）。

</details>

**4.** 针对第 6.2 节的自由非对称刚体（$I_1 \lt I_2 \lt I_3$，$\mathbf{N} = \mathbf{0}$），考察恰好落在中间轴分界线（separatrix）上的非线性运动，即能量与角动量满足 $2E = L^2/I_2 \equiv I_2\Omega_0^2$（$\Omega_0 \gt 0$）。利用两条守恒律消去 $\omega_1, \omega_3$，推导出 $\omega_2(t)$ 满足的一阶常微分方程并求其精确解，借此从非线性角度解释网球拍的 $180^\circ$ 翻转。

<details markdown="1"><summary>点击显示答案</summary>

将 $2E = I_2\Omega_0^2$ 与 $L^2 = I_2^2\Omega_0^2$ 写成关于 $\omega_1^2, \omega_3^2$ 的线性方程组：

$$I_1\omega_1^2 + I_3\omega_3^2 = I_2\bigl(\Omega_0^2 - \omega_2^2\bigr),$$

$$I_1^2\omega_1^2 + I_3^2\omega_3^2 = I_2^2\bigl(\Omega_0^2 - \omega_2^2\bigr).$$

第一式乘以 $I_3$ 减去第二式，解得 $\omega_1^2$；第二式减去第一式乘以 $I_1$，解得 $\omega_3^2$：

$$\omega_1^2 = \frac{I_2(I_3 - I_2)}{I_1(I_3 - I_1)}\bigl(\Omega_0^2 - \omega_2^2\bigr), \qquad \omega_3^2 = \frac{I_2(I_2 - I_1)}{I_3(I_3 - I_1)}\bigl(\Omega_0^2 - \omega_2^2\bigr).$$

因 $I_1 \lt I_2 \lt I_3$，右侧系数均为正，且要求 $\lvert\omega_2\rvert \le \Omega_0$。将 $\omega_1\omega_3$ 代入第二条自由欧拉方程 $I_2\dot\omega_2 = (I_3 - I_1)\omega_1\omega_3$：

$$I_2\dot\omega_2 = \pm(I_3 - I_1)\cdot \frac{I_2\sqrt{(I_3 - I_2)(I_2 - I_1)}}{(I_3 - I_1)\sqrt{I_1 I_3}}\bigl(\Omega_0^2 - \omega_2^2\bigr).$$

分子分母的 $I_2$ 与 $(I_3 - I_1)$ 恰好全部约去，得

$$\dot\omega_2 = \pm\frac{\gamma}{\Omega_0}\bigl(\Omega_0^2 - \omega_2^2\bigr), \qquad \gamma \equiv \Omega_0\sqrt{\frac{(I_3 - I_2)(I_2 - I_1)}{I_1 I_3}}.$$

分离变量并积分：

$$\int \frac{\mathrm{d}\omega_2}{\Omega_0^2 - \omega_2^2} = \frac{1}{2\Omega_0}\ln\left(\frac{\Omega_0 + \omega_2}{\Omega_0 - \omega_2}\right) = \pm\frac{\gamma}{\Omega_0}(t - t_0).$$

解出 $\omega_2(t)$，即得精确的异宿轨道解：

$$\omega_2(t) = \pm\Omega_0\tanh\bigl[\gamma(t - t_0)\bigr].$$

此处 $\gamma$ 正是正文线性化分析得到的指数不稳定增长率。取正号为例：当 $t \to -\infty$ 时 $\omega_2 \to -\Omega_0$（近似绕 $-\mathbf{e}'_2$ 旋转），在 $t \approx t_0$ 附近跨越 $\omega_2 = 0$（翻转时间尺度 $\sim \gamma^{-1}$），当 $t \to +\infty$ 时渐近趋于 $+\Omega_0$（绕 $+\mathbf{e}'_2$ 旋转）。对稍微偏离分界线的真实初始扰动，轨道紧贴两条异宿轨道循环往复（用 Jacobi 椭圆函数表示），于是刚体在空间中周期性地完成 $180^\circ$ 翻转。

</details>

**5.** 考察第 7 节的重对称陀螺有效势 $V_{\mathrm{eff}}(\theta) = \dfrac{(p_\phi - p_\psi\cos\theta)^2}{2I_1\sin^2\theta} + Mg\ell\cos\theta$。
（a）对于竖直直立的**睡眠陀螺**（$\theta = 0$，故 $p_\phi = p_\psi = I_3\omega_3$），将 $V_{\mathrm{eff}}(\theta)$ 在 $\theta = 0$ 附近泰勒展开至 $O(\theta^2)$，导出直立姿态稳定的临界自转角速度；
（b）对于一般的规则进动状态 $\theta_0 \in (0,\pi)$（满足 $V'_{\mathrm{eff}}(\theta_0) = 0$），严格计算二阶导数 $V''_{\mathrm{eff}}(\theta_0)$，证明所有规则进动对小章动都是稳定的，并求快陀螺慢进动极限下的小章动圆频率 $\Omega_{\text{nut}}$。

<details markdown="1"><summary>点击显示答案</summary>

**（a）睡眠陀螺的稳定阈值**：当 $p_\phi = p_\psi = I_3\omega_3$ 时，利用三角恒等式 $1 - \cos\theta = 2\sin^2(\theta/2)$ 与 $\sin\theta = 2\sin(\theta/2)\cos(\theta/2)$：

$$V_{\mathrm{eff}}(\theta) = \frac{p_\psi^2\bigl(2\sin^2\frac{\theta}{2}\bigr)^2}{2I_1\bigl(4\sin^2\frac{\theta}{2}\cos^2\frac{\theta}{2}\bigr)} + Mg\ell\cos\theta = \frac{p_\psi^2}{2I_1}\tan^2\frac{\theta}{2} + Mg\ell\cos\theta.$$

对小角度 $\theta$ 展开，$\tan(\theta/2) = \frac{\theta}{2} + O(\theta^3)$，$\cos\theta = 1 - \frac{\theta^2}{2} + O(\theta^4)$：

$$V_{\mathrm{eff}}(\theta) = Mg\ell + \frac{1}{2}\left(\frac{p_\psi^2}{4I_1} - Mg\ell\right)\theta^2 + O(\theta^4).$$

$\theta = 0$ 为势能极小值（直立稳定）当且仅当二次项系数严格为正：

$$\frac{I_3^2\omega_3^2}{4I_1} \gt Mg\ell \iff \lvert\omega_3\rvert \gt \frac{2\sqrt{I_1 Mg\ell}}{I_3}.$$

当摩擦使自转速率降到此临界值以下时，$\theta = 0$ 失稳变为极大值，睡眠陀螺开始倾倒并进入章动。

**（b）规则进动的稳定性与小章动频率**：记 $u(\theta) \equiv p_\phi - p_\psi\cos\theta$，则 $u'(\theta) = p_\psi\sin\theta$。由一阶导数

$$V'_{\mathrm{eff}}(\theta) = \frac{u p_\psi}{I_1\sin\theta} - \frac{u^2\cos\theta}{I_1\sin^3\theta} - Mg\ell\sin\theta$$

再对 $\theta$ 求导：

$$\begin{aligned} V''_{\mathrm{eff}}(\theta) &= \frac{u' p_\psi}{I_1\sin\theta} - \frac{u p_\psi\cos\theta}{I_1\sin^2\theta} - \frac{2uu'\cos\theta}{I_1\sin^3\theta} + \frac{u^2\sin\theta}{I_1\sin^3\theta} + \frac{3u^2\cos^2\theta}{I_1\sin^4\theta} - Mg\ell\cos\theta \\ &= \frac{p_\psi^2}{I_1} - \frac{3u p_\psi\cos\theta}{I_1\sin^2\theta} + \frac{u^2(1 + 2\cos^2\theta)}{I_1\sin^4\theta} - Mg\ell\cos\theta. \end{aligned}$$

在规则进动点 $\theta = \theta_0$ 处，有 $u(\theta_0) = I_1\dot\phi_0\sin^2\theta_0$ 以及规则进动方程 $Mg\ell = p_\psi\dot\phi_0 - I_1\dot\phi_0^2\cos\theta_0$。代入整理：

$$\begin{aligned} V''_{\mathrm{eff}}(\theta_0) &= \frac{p_\psi^2}{I_1} - 3p_\psi\dot\phi_0\cos\theta_0 + I_1\dot\phi_0^2(1 + 2\cos^2\theta_0) - \bigl(p_\psi\dot\phi_0 - I_1\dot\phi_0^2\cos\theta_0\bigr)\cos\theta_0 \\ &= \frac{p_\psi^2}{I_1} - 4p_\psi\dot\phi_0\cos\theta_0 + I_1\dot\phi_0^2(1 + 3\cos^2\theta_0) \\ &= \frac{\bigl(p_\psi - 2I_1\dot\phi_0\cos\theta_0\bigr)^2}{I_1} + I_1\dot\phi_0^2\sin^2\theta_0 \gt 0. \end{aligned}$$

末行写成平方和形式，严格大于零，因此任何规则进动平衡点都是 $V_{\mathrm{eff}}(\theta)$ 的稳定极小点。围绕 $\theta_0$ 的微幅章动满足 $I_1\delta\ddot\theta + V''_{\mathrm{eff}}(\theta_0)\delta\theta = 0$，圆频率为 $\Omega_{\text{nut}} = \sqrt{V''_{\mathrm{eff}}(\theta_0)/I_1}$。

在快陀螺慢进动极限下，$\dot\phi_0 \approx Mg\ell/p_\psi \ll p_\psi/I_1$，上式中第一项 $p_\psi^2/I_1$ 占绝对主导，故

$$\Omega_{\text{nut}} \approx \sqrt{\frac{p_\psi^2}{I_1^2}} = \frac{I_3\lvert\omega_3\rvert}{I_1}.$$

这正是高速旋转陀螺在缓慢水平进动之上叠加高频微小颤动（章动）的定量原因。

</details>

## 参考

- Landau & Lifshitz, *Mechanics*（力学，理论物理学教程卷 1），第 VI 章 §§31–37（主线推导：角速度、惯量张量、欧拉角、欧拉方程与重对称陀螺）。
- H. Goldstein, C. Poole & J. Safko, *Classical Mechanics*（3rd ed.），第 4–5 章（转动矩阵、欧拉角细节、Poinsot 几何图像与陀螺进动分类）。
- V. I. Arnold, *Mathematical Methods of Classical Mechanics*，第 6 章（刚体作为 $\mathrm{SO}(3)$ 上的左不变测地流，进阶几何视角）。
- 本仓库上游：[第 1 章：牛顿力学回顾与批判](01-newtonian-mechanics-review.md)、[第 2 章：中心力场](02-central-force-kepler.md)。
- 本仓库下游：[第 5 章：最小作用量原理](05-least-action-principle.md)、[第 6 章：对称性与守恒律](06-noether-theorem.md)、[量子力学书第 02 篇：SO(3)/SU(2) 与角动量的关系](../../quantum-mechanics/docs/02-so3-su2-and-angular-momentum.md)。
