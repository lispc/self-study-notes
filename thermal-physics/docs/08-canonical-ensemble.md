# 正则系综：Boltzmann 因子、配分函数与系综等价性

> 路线图位置：第 2 部分（统计力学基础）· 第 8 章
> 前置知识：第 4 章（[热力学势与 Maxwell 关系](04-thermodynamic-potentials-maxwell.md)）、第 7 章（微正则系综，Boltzmann 熵 $S = k_B \ln \Omega$ 与热接触平衡）；本科量子力学基础（谐振子能谱、迹与演化算符，见[量子力学书](../../quantum-mechanics/README.md)）；多元微积分与 Laplace 鞍点近似。
> 学习目标：理解微正则系综的计算困境与热库接触下 Boltzmann 因子的严格推导；掌握正则配分函数 $Z(T,V,N)$ 到全部宏观热力学量（特别是 Helmholtz 自由能 $F = -k_B T \ln Z$）的完整字典；证明能量涨落–热容关系 $\langle (\Delta E)^2 \rangle = k_B T^2 C_V$ 及其 $1/\sqrt{N}$ 标度；通过 Laplace 变换与鞍点近似严格建立大 $N$ 极限下的系综等价性，并辨析长程引力系统负热容导致的系综不等价；完成一维量子谐振子的精确求解，并打通正则配分函数到虚时路径积分的接口。

---

**单位约定**：本书显式保留 Boltzmann 常数 $k_B$（不取 $k_B=1$ 自然单位），熵、温度与能量公式均以含 $k_B$ 的形式书写（$\beta \equiv 1/(k_B T)$）；涉及量子化时显式保留 $\hbar$（或 $h$）。

## 1. 一句话总结

**将系统从"能量锁死的孤立盒"放进"温度锁定的恒温热库"，微正则系综中令人窒息的硬约束 $E_1 + \dots + E_N = E$ 便被拉格朗日乘子 $\beta = 1/(k_B T)$ 软化为可因子分解的指数权重 $e^{-\beta E_n}$；全部微观信息被打包进单一函数——配分函数 $Z(T,V,N) = \sum_n e^{-\beta E_n}$，它在数学上是态密度 $\Omega(E)$ 的 Laplace 变换，在热力学极限下借由鞍点近似精确退化为微正则熵的 Legendre 变换 $F = -k_B T \ln Z = E^* - T S(E^*)$，从而把"微观求和"、"宏观热力学势"与"能量涨落响应"拧成同一根绳索。**

## 2. 为什么离开微正则？从大热库导出 Boltzmann 因子

### 2.1 微正则系综的计算困境

第 7 章建立的微正则系综逻辑上最朴素：孤立系统总能量被钉死在 $[E, E+\delta E]$ 内，所有可及微观态等概率。但在实际计算中，这条**硬能量约束**

$$E_1 + E_2 + \cdots + E_N = E$$

是一场组合噩梦：即便 $N$ 个子系统彼此完全没有相互作用，它们仍然被总能量守恒强行耦合在一起，求总微观态数 $\Omega(E)$ 必须做 $N$ 重卷积（或高维等能面面积积分）。而且在真实实验中，我们几乎不可能把一块晶体或一瓶气体完美绝热并精确设定其总能量 $E$；实验室里真正容易控制的，是把系统浸在恒温热浴中，固定温度 $T$、体积 $V$ 与粒子数 $N$。

### 2.2 小系统接触大热库：Boltzmann 分布的推导

考虑一个宏观或微观的**研究系统** $S$（固定 $V, N$），与一个远大于它的**热库** $R$（固定 $V_R, N_R$）通过透热壁弱接触，使二者可交换能量但界面相互作用能可忽略。复合系统 $S + R$ 整体孤立，总能量固定为 $E_{\mathrm{tot}} = E_S + E_R$，满足微正则系综的等概率原理。

设系统 $S$ 处于某个**特定的量子微观态** $n$，其能量本征值为 $E_n$（且满足 $E_n \ll E_{\mathrm{tot}}$）。此时热库的能量被唯一锁定为 $E_R = E_{\mathrm{tot}} - E_n$。因为系统 $S$ 仅占据一个确定微观态，复合系统对应的可及微观态总数就等于热库在能量 $E_{\mathrm{tot}} - E_n$ 下的微观态数 $\Omega_R(E_{\mathrm{tot}} - E_n)$。由等概率原理，系统 $S$ 处于微观态 $n$ 的概率严格正比于 $\Omega_R(E_{\mathrm{tot}} - E_n)$：

$$P_n = \frac{\Omega_R(E_{\mathrm{tot}} - E_n)}{\Omega_{\mathrm{tot}}(E_{\mathrm{tot}})} \propto \Omega_R(E_{\mathrm{tot}} - E_n).$$

这里有一个极易出错的数学关键点：**绝不能直接对 $\Omega_R(E_{\mathrm{tot}} - E_n)$ 做 Taylor 展开！** 因为微观态数随自由度指数增长（$\Omega_R \sim e^{O(N_R)}$），即便 $E_n$ 仅是几个 $k_B T$，$\Omega_R$ 的相对变化也高达 $e^{-E_n/(k_B T)} \sim O(1)$，线性展开完全失效。真正缓变的是它的对数——热库的微正则熵 $S_R(E_R) = k_B \ln \Omega_R(E_R)$：

$$\Omega_R(E_{\mathrm{tot}} - E_n) = \exp\!\left[\frac{S_R(E_{\mathrm{tot}} - E_n)}{k_B}\right].$$

对广延量 $S_R$ 在 $E_{\mathrm{tot}}$ 处作 Taylor 展开：

$$S_R(E_{\mathrm{tot}} - E_n) = S_R(E_{\mathrm{tot}}) - E_n \left(\frac{\partial S_R}{\partial E_R}\right)_{V_R,N_R} + \frac{1}{2} E_n^2 \left(\frac{\partial^2 S_R}{\partial E_R^2}\right)_{V_R,N_R} + \cdots.$$

回忆第 7 章温度的微观定义 $\left(\frac{\partial S_R}{\partial E_R}\right)_{V_R,N_R} = \frac{1}{T}$，并计算二阶导数：

$$\left(\frac{\partial^2 S_R}{\partial E_R^2}\right)_{V_R,N_R} = \frac{\partial}{\partial E_R}\left(\frac{1}{T}\right) = -\frac{1}{T^2}\frac{\partial T}{\partial E_R} = -\frac{1}{T^2 C_R},$$

其中 $C_R = (\partial E_R/\partial T)_{V_R,N_R}$ 是热库热容。由于热库趋于无穷大（$C_R \to \infty$），二阶项量级为 $\frac{E_n^2}{k_B T^2 C_R} \sim \frac{C_S}{C_R} \to 0$，所有高阶项同样严格消失。于是精确留下：

$$P_n \propto \exp\!\left[\frac{S_R(E_{\mathrm{tot}})}{k_B} - \frac{E_n}{k_B T}\right] \propto e^{-\beta E_n}, \qquad \beta \equiv \frac{1}{k_B T}.$$

利用归一化条件 $\sum_n P_n = 1$，得到**正则分布（Gibbs–Boltzmann 分布）**：

$$\boxed{\;P_n = \frac{e^{-\beta E_n}}{Z}, \qquad Z(T,V,N) \equiv \sum_n e^{-\beta E_n}\;}$$

其中 $e^{-\beta E_n}$ 称为 **Boltzmann 因子**，归一化常数 $Z(T,V,N)$ 称为**正则配分函数**（canonical partition function，德文 *Zustandssumme*，意为"态之和"）。

### 2.3 两个立刻要立住的直觉

第一，**区分微观态概率与能级概率**。上式中的 $n$ 遍历所有独立微观态，而不是能级。若能量 $E$ 具有简并度 $g(E)$，则系统处于能量 $E$ 的总概率是

$$P(E) = \frac{g(E)\,e^{-\beta E}}{Z}.$$

能量越高的单个微观态概率指数衰减，但简并度 $g(E)$ 通常随能量指数暴增；二者拔河的平衡点决定了宏观平衡能量。

第二，**独立子系统的彻底解耦**。若系统由两个无相互作用的可分辨子系统 $A, B$ 组成，$E_{n_A, n_B} = E_{n_A}^{(A)} + E_{n_B}^{(B)}$，则正则配分函数直接因子化：

$$Z_{A+B} = \sum_{n_A, n_B} e^{-\beta(E_{n_A}^{(A)} + E_{n_B}^{(B)})} = \left(\sum_{n_A} e^{-\beta E_{n_A}^{(A)}}\right)\left(\sum_{n_B} e^{-\beta E_{n_B}^{(B)}}\right) = Z_A Z_B.$$

能量硬约束彻底松绑！这就是正则系综在计算上碾压微正则系综的根本原因。

> **注（经典相空间极限）**：当热波长远小于粒子间距与势场尺度时，对量子态的求和过渡为经典相空间积分。对 $N$ 个全同经典粒子，配分函数写作 $Z(T,V,N) = \frac{1}{N!\,h^{3N}} \int \mathrm{d}^{3N}q\,\mathrm{d}^{3N}p\, e^{-\beta H(q,p)}$，其中 $h^{3N}$ 来自量子相格体积，而 $1/N!$ 修正全同粒子过计数（详见第 9 章 Gibbs 佯谬）。

## 3. 配分函数与全部热力学字典

配分函数 $Z(T,V,N)$ 绝不只是归一化分母——它是整个平衡态统计力学的"母函数"，一切宏观热力学量都藏在 $\ln Z$ 的偏导数里。

### 3.1 内能、广义力与 Helmholtz 自由能桥方程

**平均内能 $U = \langle E \rangle$**：直接对 $\ln Z$ 关于 $\beta$ 求偏导（保持 $V, N$ 不变，即所有能级 $E_n(V,N)$ 固定）：

$$U \equiv \langle E \rangle = \sum_n E_n P_n = \frac{\sum_n E_n e^{-\beta E_n}}{\sum_n e^{-\beta E_n}} = -\left(\frac{\partial \ln Z}{\partial \beta}\right)_{V,N} = k_B T^2 \left(\frac{\partial \ln Z}{\partial T}\right)_{V,N}.$$

**压强 $P$**：系统处于微观态 $n$ 时，缓慢改变体积 $V \to V + \mathrm{d}V$（绝热微扰下量子数不变），外力做功 $-\mathrm{d}E_n = P_n\,\mathrm{d}V$，故微观态 $n$ 对应的压强为 $P_n^{\mathrm{mic}} = -\left(\frac{\partial E_n}{\partial V}\right)_N$。取系综平均得宏观压强：

$$P = \sum_n P_n \left(-\frac{\partial E_n}{\partial V}\right)_N = \frac{1}{\beta Z}\sum_n \frac{\partial}{\partial V}\left(e^{-\beta E_n}\right) = \frac{1}{\beta}\left(\frac{\partial \ln Z}{\partial V}\right)_{\beta,N} = k_B T \left(\frac{\partial \ln Z}{\partial V}\right)_{T,N}.$$

**桥接熵与 Helmholtz 自由能**：固定粒子数 $N$，将 $\ln Z(\beta, V, N)$ 取全微分，代入上面刚证出的两式：

$$\mathrm{d}(\ln Z) = \left(\frac{\partial \ln Z}{\partial \beta}\right)_{V,N} \mathrm{d}\beta + \left(\frac{\partial \ln Z}{\partial V}\right)_{\beta,N} \mathrm{d}V = -U\,\mathrm{d}\beta + \beta P\,\mathrm{d}V.$$

利用乘积法则 $\mathrm{d}(\beta U) = \beta\,\mathrm{d}U + U\,\mathrm{d}\beta$，移项整理：

$$\mathrm{d}(\ln Z + \beta U) = \beta\,(\mathrm{d}U + P\,\mathrm{d}V) = \frac{\delta Q_{\mathrm{rev}}}{k_B T} = \frac{1}{k_B}\,\mathrm{d}S.$$

积分即得 $S = k_B (\ln Z + \beta U) + \text{const}$。为了确定积分常数，不妨检查正则分布的 **Gibbs–Shannon 熵** $-k_B \sum_n P_n \ln P_n$：

$$-k_B \sum_n P_n \ln P_n = -k_B \sum_n P_n (-\beta E_n - \ln Z) = k_B (\beta U + \ln Z).$$

在绝对零度（基态简并度 $g_0$）时 $P_n = 1/g_0$，上式精确给出 $S(0) = k_B \ln g_0$，与 Boltzmann 熵完全吻合，故积分常数为零！由 $S = k_B \ln Z + U/T$ 反解出 Helmholtz 自由能 $F \equiv U - T S$，立得正则系综最核心的**桥方程**：

$$\boxed{\;F(T,V,N) = -k_B T \ln Z(T,V,N)\;}$$

对照第 4 章的 $\mathrm{d}F = -S\,\mathrm{d}T - P\,\mathrm{d}V + \mu\,\mathrm{d}N$，全部宏观热力学量立刻一网打尽。更妙的是，独立子系统满足 $Z_{A+B} = Z_A Z_B$，取对数后自动保证自由能的广延可加性 $F_{A+B} = F_A + F_B$。

### 3.2 正则系综热力学字典汇总

| 宏观热力学量 | 以 $F(T,V,N)$ 表示 | 以配分函数 $Z(\beta,V,N)$ 表示 |
| :--- | :--- | :--- |
| Helmholtz 自由能 | $F(T,V,N)$ | $F = -k_B T \ln Z = -\frac{1}{\beta}\ln Z$ |
| 内能 $U = \langle E \rangle$ | $F - T\left(\frac{\partial F}{\partial T}\right)_{V,N} = \left(\frac{\partial (\beta F)}{\partial \beta}\right)_{V,N}$ | $-\left(\frac{\partial \ln Z}{\partial \beta}\right)_{V,N} = k_B T^2\left(\frac{\partial \ln Z}{\partial T}\right)_{V,N}$ |
| 熵 $S$ | $-\left(\frac{\partial F}{\partial T}\right)_{V,N}$ | $k_B \ln Z + \frac{U}{T} = -k_B \sum_n P_n \ln P_n$ |
| 压强 $P$ | $-\left(\frac{\partial F}{\partial V}\right)_{T,N}$ | $k_B T \left(\frac{\partial \ln Z}{\partial V}\right)_{T,N}$ |
| 化学势 $\mu$ | $\left(\frac{\partial F}{\partial N}\right)_{T,V}$ | $-k_B T \left(\frac{\partial \ln Z}{\partial N}\right)_{T,V}$ |
| 定容热容 $C_V$ | $-T\left(\frac{\partial^2 F}{\partial T^2}\right)_{V,N}$ | $k_B \beta^2 \left(\frac{\partial^2 \ln Z}{\partial \beta^2}\right)_{V,N}$ |

## 4. 能量涨落与热容：微观起伏锁死宏观响应

正则系综允许系统与热库交换能量，因此系统能量 $E$ 不再是常数，而是随机变量。这立刻引出一个尖锐的质疑：既然能量在涨落，为什么实验测得的恒温物体能量看起来完全确定？答案藏在 $\ln Z$ 的二阶导数里。

对 $\langle E \rangle = -\left(\frac{\partial \ln Z}{\partial \beta}\right)_{V,N}$ 再次关于 $\beta$ 求偏导：

$$\left(\frac{\partial^2 \ln Z}{\partial \beta^2}\right)_{V,N} = -\frac{\partial}{\partial \beta}\left(\frac{\sum_n E_n e^{-\beta E_n}}{Z}\right) = \frac{\sum_n E_n^2 e^{-\beta E_n}}{Z} - \left(\frac{\sum_n E_n e^{-\beta E_n}}{Z}\right)^2 = \langle E^2 \rangle - \langle E \rangle^2.$$

另一方面，用链式法则把对 $\beta = 1/(k_B T)$ 的导数换回对 $T$ 的导数：$\frac{\partial}{\partial \beta} = -k_B T^2 \frac{\partial}{\partial T}$。因此：

$$-\left(\frac{\partial \langle E \rangle}{\partial \beta}\right)_{V,N} = k_B T^2 \left(\frac{\partial U}{\partial T}\right)_{V,N} = k_B T^2 C_V.$$

两式合并，得到统计力学中第一条**涨落–响应恒等式**：

$$\boxed{\;\langle (\Delta E)^2 \rangle \equiv \langle E^2 \rangle - \langle E \rangle^2 = \left(\frac{\partial^2 \ln Z}{\partial \beta^2}\right)_{V,N} = k_B T^2 C_V\;}$$

这条简洁的恒等式蕴含三层深刻物理：

1. **热稳定性内嵌于正则系综**：由于方差满足 $\langle (\Delta E)^2 \rangle \ge 0$，只要系统处在正则系综，其定容热容**必然非负**（$C_V \ge 0$），且等号仅在系统能量完全锁定于单一能级（如 $T \to 0$ 冻结到基态）时取到。
2. **相对涨落的 $1/\sqrt{N}$ 标度**：对于短程相互作用的广延宏观系统，$U = \langle E \rangle \propto N$ 且 $C_V \propto N$，于是能量的均方根相对涨落为

   $$\frac{\Delta E}{\langle E \rangle} \equiv \frac{\sqrt{\langle (\Delta E)^2 \rangle}}{\langle E \rangle} = \frac{\sqrt{k_B T^2 C_V}}{U} \propto \frac{\sqrt{N}}{N} = \frac{1}{\sqrt{N}}.$$

   对于 $N \sim 10^{23}$ 的宏观样品，相对涨落只有 $\sim 10^{-11.5}$！换言之，尽管系统与热库之间时刻发生剧烈的微观热交换，宏观能量被死死钉在平均值周围极其狭窄的峰内（例如 1 mol 理想气体，$U = \frac{3}{2}Nk_B T$、$C_V = \frac{3}{2}Nk_B$，故 $\Delta E/U = \sqrt{\frac{2}{3N}}$）。
3. **从微观涨落读出宏观响应**：等式左边是平衡态下的自发能量起伏，右边是加热系统时的宏观热容响应。这正是第 17 章（涨落理论）与第 27 章（涨落–耗散定理）的雏形；它也说明当系统逼近二阶相变临界点（$C_V$ 发散）时，能量涨落会被急剧放大。

## 5. 系综等价性：Laplace 变换、鞍点近似与负热容反例

前面看到宏观系统的正则能量分布窄如刀锋，这暗示着：**固定能量 $E$ 的微正则系综与固定温度 $T$ 的正则系综在热力学极限下应该给出完全相同的热力学**。下面用数学把这层直觉打穿，并精确标出它失效的边界。

### 5.1 Laplace 变换与鞍点近似：导出 Legendre 变换

把配分函数按能量分组求和，在准连续谱下写作微正则态密度 $\Omega(E)$ 的 **Laplace 变换**：

$$Z(\beta) = \sum_n e^{-\beta E_n} = \int \mathrm{d}E\,\Omega(E)\,e^{-\beta E}.$$

引入微正则熵 $S_{\mathrm{mic}}(E) \equiv k_B \ln\bigl(\Omega(E)\,\delta E\bigr)$（其中能量窗宽 $\delta E$ 是微观常数，其对数 $\ln\delta E$ 相对 $O(N)$ 的熵可以忽略），上式化为指数形式：

$$Z(\beta) = \int \frac{\mathrm{d}E}{\delta E}\,\exp\!\left[-\beta\bigl(E - T S_{\mathrm{mic}}(E)\bigr)\right].$$

定义广延量 $\phi(E) \equiv E - T S_{\mathrm{mic}}(E) = N\bigl(e - T s(e)\bigr)$，其中 $e = E/N$、$s(e) = S_{\mathrm{mic}}/N$ 均为 $O(1)$ 的单粒子量。当 $N \to \infty$ 时，被积函数 $e^{-\beta N [e - T s(e)]}$ 极其尖锐地集中在 $\phi(E)$ 的全局极小值 $E^*$ 处。求 $\phi(E)$ 的一、二阶导数：

$$\phi'(E^*) = 1 - T \frac{\partial S_{\mathrm{mic}}}{\partial E}\Big|_{E^*} = 0 \implies \frac{\partial S_{\mathrm{mic}}}{\partial E}\Big|_{E^*} = \frac{1}{T},$$

$$\phi''(E^*) = -T \frac{\partial^2 S_{\mathrm{mic}}}{\partial E^2}\Big|_{E^*} = -T \frac{\partial}{\partial E}\left(\frac{1}{T_{\mathrm{mic}}(E)}\right)\Big|_{E^*} = \frac{1}{T\,C_V^{\mathrm{mic}}(E^*)}.$$

一阶驻点条件恰是微正则温度等于热库温度 $T_{\mathrm{mic}}(E^*) = T$！当微正则热容为正（$C_V^{\mathrm{mic}}(E^*) \gt 0$，即 $S_{\mathrm{mic}}(E)$ 局部上凸/凹函数 $S_{\mathrm{mic}}'' \lt 0$）时，$\phi''(E^*) \gt 0$，驻点 $E^*$ 是真极小值。在 $E^*$ 附近展开到二阶并作高斯积分（**鞍点近似 / Laplace 方法**）：

$$Z(\beta) \approx \frac{1}{\delta E}\,e^{-\beta\phi(E^*)} \int_{-\infty}^{\infty} \mathrm{d}(\Delta E)\,\exp\!\left[-\frac{(\Delta E)^2}{2 k_B T^2 C_V^{\mathrm{mic}}(E^*)}\right] = e^{-\beta [E^* - T S_{\mathrm{mic}}(E^*)]}\,\frac{\sqrt{2\pi k_B T^2 C_V^{\mathrm{mic}}(E^*)}}{\delta E}.$$

注意高斯积分的宽度恰好就是上一节的 $\Delta E = \sqrt{k_B T^2 C_V}$！两边取 $-k_B T \ln$：

$$F(T,V,N) = -k_B T \ln Z = \underbrace{E^* - T S_{\mathrm{mic}}(E^*)}_{O(N)} - \underbrace{\frac{1}{2}k_B T \ln\!\left(\frac{2\pi k_B T^2 C_V^{\mathrm{mic}}(E^*)}{(\delta E)^2}\right)}_{O(\ln N)}.$$

除以 $N$ 取热力学极限 $N \to \infty$，对数修正项 $O(\frac{\ln N}{N}) \to 0$，得到核心定理：

$$\boxed{\;\lim_{N\to\infty} \frac{F(T,V,N)}{N} = \inf_e \bigl[e - T s_{\mathrm{mic}}(e)\bigr] = e^* - T s_{\mathrm{mic}}(e^*)\;}$$

这揭示了一个惊人的数学统一：**微观统计中的 Laplace 变换（微正则 $\Omega(E) \to$ 正则 $Z(\beta)$），在热力学极限下经由鞍点近似，精确退化为宏观热力学中的 Legendre 变换（微正则熵 $S(E) \to$ Helmholtz 自由能 $F(T)$）！** 只要 $s_{\mathrm{mic}}(e)$ 是严格凹函数（短程相互作用、能量满足广延可加性），Legendre 变换是双射，微正则系综与正则系综给出完全等价的热力学。

### 5.2 反例：长程引力系统与负热容的系综不等价

上述鞍点证明藏着一个前提：**$S_{\mathrm{mic}}(E)$ 必须是凹函数，即 $C_V^{\mathrm{mic}} \gt 0$**。一旦相互作用是**长程不可屏蔽的**（例如 $1/r$ 牛顿引力），系统丧失可加性，这一前提轰然倒塌。

考虑由 $N$ 颗恒星组成的孤立自引力星团（或经典理想气体恒星）。由力学维里定理，束缚态的平均动能 $\langle K \rangle$ 与引力势能 $\langle V_g \rangle$ 满足 $2\langle K \rangle + \langle V_g \rangle = 0$，故总能量

$$E = \langle K \rangle + \langle V_g \rangle = -\langle K \rangle = -\frac{3}{2} N k_B T \implies C_V^{\mathrm{mic}} = \frac{\mathrm{d}E}{\mathrm{d}T} = -\frac{3}{2} N k_B \lt 0.$$

孤立自引力系统的热容是**负的**：向外辐射能量（$\mathrm{d}E \lt 0$）时，星团引力塌缩、动能上升，反而变得**更热**（$\mathrm{d}T \gt 0$）！此时微正则熵曲线 $S_{\mathrm{mic}}(E)$ 出现一段向下凹的"凸入侵"（$S_{\mathrm{mic}}''(E) \gt 0$）。在凸入侵区间的驻点处，$\phi''(E^*) = \frac{1}{T C_V^{\mathrm{mic}}} \lt 0$——它不是 $\phi(E)$ 的极小值，而是**极大值**！

如果强行把这套引力系统放进恒温热库（切换至正则系综），结果将截然不同：第 4 节已严格证明正则系综中 $C_V^{\mathrm{can}} = \langle (\Delta E)^2 \rangle / (k_B T^2) \ge 0$ 永不可违背。在数学上，$F(T)$ 的极小化 $\inf_e[e - T s_{\mathrm{mic}}(e)]$ 自动用一条公切线（凹包络）直接跨越整段凸入侵区间，表现为剧烈的一阶相变（引力热灾变，gravothermal collapse）。因此，**负热容平衡态真实存在于孤立的微正则系统（如球状星团、主序星、有限核团簇）中，却在正则系综中被彻底抹去**——微正则系综与正则系综不再等价。

## 6. 实战例：一维量子谐振子与虚时路径积分接口

### 6.1 一维量子谐振子的精确解与高低温极限

一维量子谐振子是正则系综最经典、也是连接固体声子与量子场论的基石模型。其能量本征值为 $E_n = \hbar\omega\left(n + \frac{1}{2}\right)$（$n = 0, 1, 2, \dots$，无简并）。单振子配分函数是一个简单的等比级数：

$$Z_1(\beta) = \sum_{n=0}^{\infty} e^{-\beta\hbar\omega(n + 1/2)} = \frac{e^{-\beta\hbar\omega/2}}{1 - e^{-\beta\hbar\omega}} = \frac{1}{2\sinh\!\left(\frac{\beta\hbar\omega}{2}\right)}.$$

代入第 3 节的热力学字典，一行一式直接读出全部热力学量：

- **Helmholtz 自由能**：

  $$F_1(T) = -k_B T \ln Z_1 = \frac{1}{2}\hbar\omega + k_B T \ln\!\left(1 - e^{-\beta\hbar\omega}\right).$$

- **平均能量**：

  $$\langle E \rangle = -\frac{\partial \ln Z_1}{\partial \beta} = \frac{1}{2}\hbar\omega + \frac{\hbar\omega}{e^{\beta\hbar\omega} - 1}.$$

  注意 $\langle n \rangle \equiv \frac{1}{e^{\beta\hbar\omega}-1}$ 恰好是零化学势玻色子的 Planck 分布（第 12–13 章将看到，电磁场与晶格振动的每个简正模正是这样一个量子谐振子）。

- **定容热容**：对 $T$ 求偏导（令 $x \equiv \beta\hbar\omega = \frac{\hbar\omega}{k_B T}$）：

  $$\boxed{\;C_V = \frac{\partial \langle E \rangle}{\partial T} = k_B x^2 \frac{e^x}{(e^x - 1)^2} = k_B \left(\frac{x/2}{\sinh(x/2)}\right)^2\;}$$

检查两个极限，量子与经典的分野一目了然：

1. **高温（经典）极限**（$k_B T \gg \hbar\omega$，即 $x \ll 1$）：展开 $e^x = 1 + x + \frac{1}{2}x^2 + \frac{1}{6}x^3 + \cdots$，得

   $$\langle E \rangle = k_B T\left(1 + \frac{x^2}{12} + O(x^4)\right) \to k_B T, \qquad C_V = k_B\left(1 - \frac{x^2}{12} + O(x^4)\right) \to k_B.$$

   正好恢复经典能量均分定理（动能与势能各分得 $\frac{1}{2}k_B T$）！作为对照，直接算经典相空间配分函数：

   $$Z_1^{\mathrm{cl}}(\beta) = \frac{1}{h}\int_{-\infty}^{\infty}\mathrm{d}x\int_{-\infty}^{\infty}\mathrm{d}p\,\exp\!\left[-\beta\left(\frac{p^2}{2m} + \frac{1}{2}m\omega^2 x^2\right)\right] = \frac{1}{h}\sqrt{\frac{2\pi m}{\beta}}\sqrt{\frac{2\pi}{\beta m \omega^2}} = \frac{1}{\beta\hbar\omega},$$

   正是 $Z_1(\beta) = [2\sinh(x/2)]^{-1}$ 在 $x \to 0$ 的领头项。

2. **低温（量子冻结）极限**（$k_B T \ll \hbar\omega$，即 $x \gg 1$）：$e^{-x}$ 指数小，得

   $$\langle E \rangle \simeq \frac{1}{2}\hbar\omega + \hbar\omega\,e^{-\beta\hbar\omega}, \qquad C_V \simeq k_B \left(\frac{\hbar\omega}{k_B T}\right)^2 e^{-\hbar\omega/(k_B T)} \xrightarrow{T \to 0} 0.$$

   由于能级之间存在离散能隙 $\hbar\omega$，当热能 $k_B T$ 不足以跨越能隙时，振子自由度被**指数冻结**在基态，热容趋于零——这彻底解决了经典统计中固体的热容反常（将 $3N$ 个同频独立振子相乘 $Z_{3N} = Z_1^{3N}$，立刻得到 Einstein 固体热容模型，晶格声子谱的深入处理见[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)）。对比第 7 章用微正则组合数费尽周折才算出的 Einstein 固体，正则系综只用了三行等比级数。

### 6.2 接口：从正则配分函数到虚时路径积分

用量子力学的算符语言，正则配分函数不依赖能量本征基的写法是求迹：

$$Z(\beta) = \sum_n \langle n \rvert e^{-\beta \hat H} \lvert n \rangle = \mathrm{Tr}\!\left(e^{-\beta \hat H}\right).$$

将其与量子力学的时间演化算符 $\hat U(t) = e^{-i\hat H t / \hbar}$ 并排对照，只需作一次 **Wick 转动**——把实时间解析延拓为虚时间 $t = -i\tau$，并取虚时间长度为 $\hbar\beta = \hbar/(k_B T)$，演化算符立刻变成未归一化的热密度算符：

$$e^{-i\hat H t / \hbar} \xrightarrow{\;t = -i\tau,\;\tau = \hbar\beta\;} e^{-\beta \hat H}.$$

在坐标表象下展开迹 $Z(\beta) = \int \mathrm{d}x\,\langle x \rvert e^{-\beta \hat H} \lvert x \rangle$，复用[路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)中的时间切片推导，得到**虚时（欧氏）路径积分表示**：

$$\boxed{\;Z(\beta) = \oint_{x(\hbar\beta) = x(0)} \mathcal{D}x(\tau)\,\exp\!\left(-\frac{1}{\hbar} S_E[x]\right), \qquad S_E[x] = \int_0^{\hbar\beta} \mathrm{d}\tau \left[\frac{1}{2}m\left(\frac{\mathrm{d}x}{\mathrm{d}\tau}\right)^2 + V(x)\right]\;}$$

求迹条件 $\langle x \rvert \cdots \lvert x \rangle$ 强制所有路径在虚时间方向满足**周期性边界条件** $x(\hbar\beta) = x(0)$（对费米场则是反周期边界条件）。这架起了统计力学与量子场论之间最深远的桥梁：**有限温度统计力学等价于在虚时间方向紧致化为圆周 $S^1_{\hbar\beta}$ 的欧氏量子场论**；温度越低（$T \to 0$），圆周周长 $\hbar\beta \to \infty$，有限温配分函数回到零温真空的欧氏生成泛函；温度越高（$\hbar\beta \to 0$），虚时涨落模式被压缩，量子路径缩成常数点 $x(\tau) \equiv x_0$，欧氏路径积分退化为经典 Boltzmann 积分 $\int \mathrm{d}x_0\,e^{-\beta V(x_0)}$。

## 小结

- **核心机制**：系统与无限大热库弱接触，对广延热库熵 $S_R(E_{\mathrm{tot}} - E_n)$ 作一阶展开（二阶项 $O(1/C_R) \to 0$）严格导出正则分布 $P_n = e^{-\beta E_n}/Z$，拆解了微正则硬约束，使无相互作用子系统满足 $Z_{A+B} = Z_A Z_B$。
- **桥方程与字典**：$F(T,V,N) = -k_B T \ln Z$ 是统计力学到热力学势的主桥梁；$U = -\partial\ln Z/\partial\beta$、$S = -(\partial F/\partial T)_{V,N} = -k_B \sum_n P_n \ln P_n$、$P = -(\partial F/\partial V)_{T,N}$。
- **涨落与等价性**：$\langle (\Delta E)^2 \rangle = \partial^2\ln Z/\partial\beta^2 = k_B T^2 C_V$ 保证正则系综 $C_V \ge 0$ 与 $\Delta E/U \propto 1/\sqrt{N}$；大 $N$ 极限下对 $Z(\beta) = \int \mathrm{d}E\,\Omega(E)e^{-\beta E}$ 做鞍点近似直接复现 Legendre 变换 $F = E^* - T S_{\mathrm{mic}}(E^*)$，但在长程引力等负热容（$S_{\mathrm{mic}}'' \gt 0$）系统中系综等价性失效。
- **下游接口**：下一章（第 9 章）用经典正则配分函数彻底解构理想气体与 Gibbs 佯谬；第 10 章把粒子数约束也软化为化学势，得到巨正则系综；第 11 章将 $e^{-\beta \hat H}/Z$ 升格为一般正则密度算符；固体声子应用进入[凝聚态书第 2 章](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)，欧氏路径积分对接[QFT 书路径积分笔记](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)。

## 自检问题

**1.** 考虑由 $N$ 个固定在晶格格点上（可分辨）、彼此无相互作用的自旋 $1/2$ 磁矩组成的顺磁体，置于外磁场 $B$ 中，每个自旋有两个能级 $\pm \epsilon$（$\epsilon = \mu_B B \gt 0$）。
(a) 求 $N$ 自旋系统的正则配分函数 $Z_N(T)$、Helmholtz 自由能 $F$、平均内能 $U$、熵 $S$ 与定容热容 $C_V$；
(b) 讨论高温（$k_B T \gg \epsilon$）与低温（$k_B T \ll \epsilon$）下 $S$ 与 $C_V$ 的渐近行为，指出 $C_V(T)$ 在何处出现极大峰（Schottky 反常）；
(c) 计算能量均方根相对涨落 $\Delta E / \lvert U \rvert$，验证热力学极限下的 $1/\sqrt{N}$ 标度。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 单个自旋的配分函数为

$$Z_1(\beta) = e^{\beta\epsilon} + e^{-\beta\epsilon} = 2\cosh(\beta\epsilon).$$

因 $N$ 个格点自旋可分辨且无相互作用，$Z_N(\beta) = Z_1(\beta)^N = \bigl[2\cosh(\beta\epsilon)\bigr]^N$。由此逐项套用热力学字典：

- 自由能：

  $$F(T) = -k_B T \ln Z_N = -N k_B T \ln\bigl[2\cosh(\beta\epsilon)\bigr].$$

- 平均内能：

  $$U = -\frac{\partial \ln Z_N}{\partial \beta} = -N\epsilon\tanh(\beta\epsilon).$$

- 熵：

  $$S = \frac{U - F}{T} = N k_B \Bigl\{\ln\bigl[2\cosh(\beta\epsilon)\bigr] - \beta\epsilon\tanh(\beta\epsilon)\Bigr\}.$$

- 定容热容（利用 $\frac{\mathrm{d}}{\mathrm{d}x}\tanh x = \operatorname{sech}^2 x$ 与 $\frac{\partial\beta}{\partial T} = -\frac{1}{k_B T^2}$）：

  $$C_V = \left(\frac{\partial U}{\partial T}\right)_B = N k_B (\beta\epsilon)^2 \operatorname{sech}^2(\beta\epsilon).$$

**(b)** 令 $x \equiv \beta\epsilon = \epsilon/(k_B T)$：

- **高温极限**（$x \ll 1$）：$\cosh x \simeq 1 + \frac{1}{2}x^2$、$\tanh x \simeq x$、$\operatorname{sech} x \simeq 1$，故

  $$S \simeq N k_B \left(\ln 2 - \frac{1}{2}x^2\right) \to N k_B \ln 2, \qquad C_V \simeq N k_B \left(\frac{\epsilon}{k_B T}\right)^2 \propto T^{-2} \to 0.$$

  因为能谱有上界，高温下两能级等概率占据（饱和态），再升温已几乎不能吸收能量，故 $C_V \propto T^{-2}$ 回落。
- **低温极限**（$x \gg 1$）：$\ln(2\cosh x) = x + \ln(1 + e^{-2x}) \simeq x + e^{-2x}$、$1 - \tanh x \simeq 2e^{-2x}$、$\operatorname{sech}^2 x \simeq 4e^{-2x}$，故

  $$S \simeq N k_B (1 + 2x) e^{-2x} \to 0, \qquad C_V \simeq 4 N k_B x^2 e^{-2x} \to 0.$$

  能隙 $2\epsilon$ 导致低温指数冻结。由于 $C_V \ge 0$ 且在 $T \to 0$ 与 $T \to \infty$ 两端都趋于零，它在 $k_B T \sim \epsilon$ 处必有一个极大峰（由 $\frac{\mathrm{d}}{\mathrm{d}x}(x\,\operatorname{sech} x) = 0 \implies x\tanh x = 1$ 解得 $x_{\max} \approx 1.20$，即 $k_B T_{\max} \approx 0.83\,\epsilon$），称为 **Schottky 峰**。

**(c)** 由涨落–热容关系 $\langle (\Delta E)^2 \rangle = k_B T^2 C_V = N\epsilon^2 \operatorname{sech}^2(\beta\epsilon)$，得

$$\frac{\Delta E}{\lvert U \rvert} = \frac{\sqrt{N}\,\epsilon\,\operatorname{sech}(\beta\epsilon)}{N\,\epsilon\,\tanh(\beta\epsilon)} = \frac{1}{\sqrt{N}\,\sinh(\beta\epsilon)}.$$

在任意固定有限温度下，$\Delta E / \lvert U \rvert \propto 1/\sqrt{N}$（仅在 $T \to \infty$ 时因 $U \to 0$ 导致相对涨落表观发散，而绝对涨落 $\Delta E = \sqrt{N}\,\epsilon$ 仍远小于能谱总宽度 $N\epsilon$）。

</details>

**2.** 在正则系综中，$\ln Z(\beta)$ 实际上是能量随机变量的**累积量生成函数**（cumulant generating function）。
(a) 证明三阶中心矩（偏度分子）满足 $\langle (\Delta E)^3 \rangle = -\left(\frac{\partial^3 \ln Z}{\partial \beta^3}\right)_{V,N}$；
(b) 将 $\langle (\Delta E)^3 \rangle$ 表示为 $T$、$C_V$ 与 $\left(\frac{\partial C_V}{\partial T}\right)_V$ 的组合；
(c) 求出无量纲偏度 $\gamma_1 \equiv \frac{\langle (\Delta E)^3 \rangle}{\langle (\Delta E)^2 \rangle^{3/2}}$ 随系统粒子数 $N$ 的标度行为，说明为何大 $N$ 极限下正则能量分布趋向对称的高斯分布。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 已知 $\frac{\partial^2 \ln Z}{\partial \beta^2} = \langle E^2 \rangle - \langle E \rangle^2$。再对 $\beta$ 求偏导，并利用一般平均值求导法则 $\frac{\partial \langle A \rangle}{\partial \beta} = -\langle A E \rangle + \langle A \rangle\langle E \rangle$（适用于与 $\beta$ 无关的观测量 $A$）：

$$\frac{\partial^3 \ln Z}{\partial \beta^3} = \frac{\partial \langle E^2 \rangle}{\partial \beta} - 2\langle E \rangle \frac{\partial \langle E \rangle}{\partial \beta} = \bigl(-\langle E^3 \rangle + \langle E^2 \rangle\langle E \rangle\bigr) - 2\langle E \rangle\bigl(-\langle E^2 \rangle + \langle E \rangle^2\bigr).$$

整理各项：

$$\frac{\partial^3 \ln Z}{\partial \beta^3} = -\langle E^3 \rangle + 3\langle E^2 \rangle\langle E \rangle - 2\langle E \rangle^3.$$

而直接展开三阶中心矩：

$$\langle (\Delta E)^3 \rangle = \langle (E - \langle E \rangle)^3 \rangle = \langle E^3 \rangle - 3\langle E^2 \rangle\langle E \rangle + 3\langle E \rangle^3 - \langle E \rangle^3 = \langle E^3 \rangle - 3\langle E^2 \rangle\langle E \rangle + 2\langle E \rangle^3.$$

两式相差一个整体负号，证得 $\langle (\Delta E)^3 \rangle = -\left(\frac{\partial^3 \ln Z}{\partial \beta^3}\right)_{V,N}$。

**(b)** 利用 $\frac{\partial^2 \ln Z}{\partial \beta^2} = k_B T^2 C_V$ 以及 $\frac{\partial}{\partial \beta} = -k_B T^2 \frac{\partial}{\partial T}$：

$$\langle (\Delta E)^3 \rangle = -\frac{\partial}{\partial \beta}\left(k_B T^2 C_V\right) = k_B T^2 \frac{\partial}{\partial T}\left(k_B T^2 C_V\right) = k_B^2 T^3 \left[2 C_V + T\left(\frac{\partial C_V}{\partial T}\right)_V\right].$$

**(c)** 对短程广延系统，$C_V \propto N$ 且 $(\partial C_V/\partial T)_V \propto N$，因此 $\langle (\Delta E)^3 \rangle \propto N$ 而 $\langle (\Delta E)^2 \rangle \propto N$。于是无量纲偏度满足

$$\gamma_1 = \frac{\langle (\Delta E)^3 \rangle}{\langle (\Delta E)^2 \rangle^{3/2}} \propto \frac{N}{N^{3/2}} = \frac{1}{\sqrt{N}} \xrightarrow{N \to \infty} 0.$$

类似地，四阶累积量 $\kappa_4 = \partial^4\ln Z/\partial\beta^4 \propto N$ 给出超额峰度 $\gamma_2 = \kappa_4/\kappa_2^2 \propto 1/N \to 0$。这正是中心极限定理在正则系综中的直接体现：所有高于二阶的标准化累积量均按 $N^{-(k-2)/2} \to 0$ 消失，能量分布趋近严格对称的高斯分布。

</details>

**3.** 用 $N$ 个无相互作用的一维**经典**谐振子（单振子哈密顿量 $H_1 = \frac{p^2}{2m} + \frac{1}{2}m\omega^2 x^2$，可分辨）具体检验微正则与正则的系综等价性及鞍点近似的精度。
(a) 已知 $2N$ 维单位球体积为 $V_{2N}(1) = \frac{\pi^N}{N!}$，求能量不超过 $E$ 的相空间态数 $\Phi(E) = \frac{1}{h^N}\int_{H \le E} \mathrm{d}^N x\,\mathrm{d}^N p$，进而求微正则态密度 $\Omega(E) = \frac{\mathrm{d}\Phi}{\mathrm{d}E}$；
(b) 直接计算 Laplace 变换 $Z_N(\beta) = \int_0^{\infty} \mathrm{d}E\,\Omega(E)\,e^{-\beta E}$，验证其与正则直接求积的 $Z_N = Z_1^N = (\beta\hbar\omega)^{-N}$ 完全一致；
(c) 对 $\int_0^{\infty} \mathrm{d}E\,\Omega(E)\,e^{-\beta E}$ 使用本文第 5.1 节的鞍点近似（对 $(N-1)!$ 保留 Stirling 精确领头因子 $(N-1)! \simeq \sqrt{2\pi(N-1)}\,(N-1)^{N-1}e^{-(N-1)}$），比较鞍点近似给出的自由能 $F_{\mathrm{saddle}}$ 与精确值 $F = N k_B T \ln(\beta\hbar\omega)$，观察 $O(\ln N)$ 项发生了什么！

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 做正则尺度变换 $\tilde x_i = \sqrt{\frac{m\omega^2}{2}} x_i$、$\tilde p_i = \frac{p_i}{\sqrt{2m}}$，每对坐标–动量的 Jacobian 为 $\mathrm{d}x_i\,\mathrm{d}p_i = \frac{2}{\omega}\,\mathrm{d}\tilde x_i\,\mathrm{d}\tilde p_i$。约束 $H \le E$ 化为 $2N$ 维超球 $\sum_{i=1}^N (\tilde x_i^2 + \tilde p_i^2) \le E$，半径 $R = \sqrt{E}$。因此

$$\Phi(E) = \frac{1}{h^N}\left(\frac{2}{\omega}\right)^N V_{2N}(1)\,(\sqrt{E})^{2N} = \frac{1}{h^N}\left(\frac{2\pi}{\omega}\right)^N \frac{E^N}{N!} = \frac{1}{N!}\left(\frac{E}{\hbar\omega}\right)^N.$$

对 $E$ 求导得微正则态密度：

$$\Omega(E) = \frac{\mathrm{d}\Phi}{\mathrm{d}E} = \frac{1}{(N-1)!}\,\frac{E^{N-1}}{(\hbar\omega)^N}.$$

**(b)** 作 Laplace 变换并代换 $u = \beta E$：

$$Z_N(\beta) = \int_0^{\infty} \mathrm{d}E\,\frac{1}{(N-1)!}\frac{E^{N-1}}{(\hbar\omega)^N}\,e^{-\beta E} = \frac{1}{(N-1)!\,(\beta\hbar\omega)^N}\int_0^{\infty} u^{N-1} e^{-u}\,\mathrm{d}u = \frac{\Gamma(N)}{(N-1)!\,(\beta\hbar\omega)^N} = \frac{1}{(\beta\hbar\omega)^N},$$

与正则系综直接给出的 $Z_1^N = (\beta\hbar\omega)^{-N}$ 严格恒等。

**(c)** 令 $M \equiv N - 1$，将 $\Omega(E)e^{-\beta E}$ 写成 $\frac{1}{M!\,(\hbar\omega)^N} e^{-\beta \tilde\phi(E)}$，其中 $\beta\tilde\phi(E) = \beta E - M \ln E$。求驻点与二阶导：

$$\frac{\mathrm{d}}{\mathrm{d}E}(\beta\tilde\phi) = \beta - \frac{M}{E^*} = 0 \implies E^* = \frac{M}{\beta} = (N-1)k_B T,$$

$$\frac{\mathrm{d}^2}{\mathrm{d}E^2}(\beta\tilde\phi)\Big|_{E^*} = \frac{M}{(E^*)^2} = \frac{\beta^2}{M}.$$

作鞍点高斯积分：

$$Z_{\mathrm{saddle}}(\beta) = \frac{1}{M!\,(\hbar\omega)^N}\,(E^*)^M e^{-M} \sqrt{\frac{2\pi}{\beta^2 / M}} = \frac{1}{(\beta\hbar\omega)^N}\,\frac{\sqrt{2\pi M}\,M^M e^{-M}}{M!}.$$

由 Stirling 渐近展开 $M! = \sqrt{2\pi M}\,M^M e^{-M}\bigl(1 + \frac{1}{12M} + O(M^{-2})\bigr)$，分母与分子中的 $\sqrt{2\pi M}$ 因子**精确相消**！于是

$$Z_{\mathrm{saddle}}(\beta) = \frac{1}{(\beta\hbar\omega)^N}\left(1 - \frac{1}{12 N} + O(N^{-2})\right) \implies F_{\mathrm{saddle}} - F_{\mathrm{exact}} = \frac{k_B T}{12 N} + O(N^{-2}).$$

结论极为漂亮：微正则熵中省略掉 $\sqrt{2\pi N}$ 产生的 $O(\ln N)$ 偏差，恰好被鞍点高斯涨落积分的 $\sqrt{2\pi k_B T^2 C_V}$ 精准补齐，使自由能总误差从 $O(\ln N)$ 直接压低到 $O(N^{-1})$！

</details>

**4.** 考察第 6.1 节的一维量子谐振子（$x \equiv \beta\hbar\omega$）。
(a) 由 $F_1(T)$ 显式推导出单个量子谐振子的熵 $S_1(T)$，验证其在 $T \to 0$ 时满足热力学第三定律（$S_1 \to 0$）并给出低温领头渐近式；
(b) 在高温经典极限 $x \ll 1$ 下，将 $F_1(T)$ 与 $S_1(T)$ 展开到 $O(x^2)$，观察零点能 $\frac{1}{2}\hbar\omega$ 如何从高温自由能与内能中神奇抵消，只在 $O(\hbar^2)$ 的量子修正中首次露面。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 已知 $F_1 = \frac{1}{2}\hbar\omega + k_B T \ln(1 - e^{-x})$，对 $T$ 求偏导（注意 $\frac{\partial x}{\partial T} = -\frac{x}{T}$）：

$$S_1(T) = -\frac{\partial F_1}{\partial T} = -k_B \ln(1 - e^{-x}) - k_B T \frac{e^{-x}}{1 - e^{-x}}\left(-\frac{x}{T}\right) = k_B \left[\frac{x}{e^x - 1} - \ln(1 - e^{-x})\right].$$

低温极限 $x \gg 1$ 时，$\frac{x}{e^x - 1} \simeq x e^{-x}$ 且 $-\ln(1 - e^{-x}) \simeq e^{-x}$，故

$$S_1(T) \simeq k_B (1 + x)\,e^{-x} = k_B\left(1 + \frac{\hbar\omega}{k_B T}\right)e^{-\hbar\omega/(k_B T)} \xrightarrow{T \to 0} 0,$$

严格满足热力学第三定律（基态非简并，$S_1(0) = k_B \ln 1 = 0$）。

**(b)** 高温极限 $x \ll 1$ 时，先展开 $1 - e^{-x} = x\left(1 - \frac{x}{2} + \frac{x^2}{6} - \frac{x^3}{24} + \cdots\right)$。取对数并利用 $\ln(1 + \delta) = \delta - \frac{\delta^2}{2} + O(\delta^3)$（这里 $\delta = -\frac{x}{2} + \frac{x^2}{6} + \cdots$）：

$$\ln(1 - e^{-x}) = \ln x + \left(-\frac{x}{2} + \frac{x^2}{6}\right) - \frac{1}{2}\left(-\frac{x}{2}\right)^2 + O(x^3) = \ln x - \frac{x}{2} + \frac{x^2}{24} + O(x^3).$$

代入 $F_1(T) = \frac{1}{2}\hbar\omega + k_B T \ln(1 - e^{-x})$，注意到 $k_B T \cdot \left(-\frac{x}{2}\right) = -\frac{1}{2}\hbar\omega$，与零点能**精确抵消**！得到

$$F_1(T) = k_B T \ln\!\left(\frac{\hbar\omega}{k_B T}\right) + \frac{(\hbar\omega)^2}{24 k_B T} + O(\hbar^4).$$

领头项 $k_B T \ln(\beta\hbar\omega)$ 正是经典谐振子的 Helmholtz 自由能（与第 3 题一致），而首次出现的量子修正是 $O(\hbar^2)$（这也是 Wigner–Kirkwood 半经典展开普遍只含 $\hbar^2$ 偶次幂的特例）。对 $T$ 求负偏导立得高温熵展开：

$$S_1(T) = -\frac{\partial F_1}{\partial T} = k_B\left[1 - \ln\!\left(\frac{\hbar\omega}{k_B T}\right)\right] + \frac{k_B}{24}\left(\frac{\hbar\omega}{k_B T}\right)^2 + O(x^4).$$

顺带看到：经典熵在 $T \to 0$ 时呈 $-\ln T \to -\infty$ 发散、违背第三定律，而正是量子化在 $k_B T \lesssim \hbar\omega$ 处截断了发散。

</details>

**5.** 考虑某具有长程相互作用的宏观模型，其微正则单粒子熵函数 $s(e)$ 连续二阶可微，在某个能量区间 $(e_1, e_2)$ 内出现"凸入侵"，使得存在临界温度 $T_c \gt 0$ 满足：直线 $\ell(e) = s(e_1) + \frac{e - e_1}{T_c}$ 在 $e_1$ 与 $e_2$ 两点与曲线 $s(e)$ 相切，而在区间 $(e_1, e_2)$ 内严格位于曲线上方（$s(e) \lt \ell(e)$），在区间外严格满足 $s''(e) \lt 0$。
(a) 证明在区间 $(e_1, e_2)$ 内至少存在一段子区间具有**负微正则热容** $C_V^{\mathrm{mic}} \lt 0$；
(b) 利用热力学极限公式 $f(T) = \inf_e [e - T s(e)]$，求正则系综在 $T$ 穿过 $T_c$ 时的自由能密度 $f(T)$ 行为，证明系统在 $T = T_c$ 处发生一阶相变，求出相变潜热 $\Delta e$，并说明为何 $(e_1, e_2)$ 内的所有微正则态在正则系综中都无法被实现。

<details markdown="1"><summary>点击显示答案</summary>

**(a)** 构造辅助函数 $g(e) \equiv s(e) - \ell(e) = s(e) - s(e_1) - \frac{e - e_1}{T_c}$。由相切条件知 $g(e_1) = g(e_2) = 0$ 且 $g'(e_1) = g'(e_2) = 0$，又由题设在 $(e_1, e_2)$ 内 $g(e) \lt 0$。因此连续函数 $g(e)$ 在开区间 $(e_1, e_2)$ 内必取得严格负的极小值 $e_m$。若在 $(e_1, e_2)$ 上处处有 $g''(e) = s''(e) \le 0$，则 $g(e)$ 为凹函数，必有 $g(e) \ge 0$，与 $g(e_m) \lt 0$ 矛盾！由 $s''(e)$ 的连续性，在 $e_m$ 附近必存在非空子区间满足 $s''(e) \gt 0$。结合微正则温度 $1/T_{\mathrm{mic}}(e) = s'(e)$，有

$$\frac{\mathrm{d}}{\mathrm{d}e}\left(\frac{1}{T_{\mathrm{mic}}}\right) = -\frac{1}{T_{\mathrm{mic}}^2\,c_V^{\mathrm{mic}}(e)} = s''(e) \gt 0 \implies c_V^{\mathrm{mic}}(e) \lt 0,$$

其中 $c_V^{\mathrm{mic}} = C_V^{\mathrm{mic}}/N$ 为单粒子微正则热容。

**(b)** 定义 $\psi_T(e) \equiv e - T s(e)$。考察 $T = T_c$ 时：

$$\psi_{T_c}(e) = e - T_c s(e) = \bigl[e_1 - T_c s(e_1)\bigr] - T_c \bigl[s(e) - \ell(e)\bigr].$$

因在 $(e_1, e_2)$ 内 $s(e) \lt \ell(e)$，在区间外因 $s'' \lt 0$ 也有 $s(e) \lt \ell(e)$，故 $\psi_{T_c}(e)$ 在 $e = e_1$ 与 $e = e_2$ 两点**同时取得全局极小值** $f(T_c) = e_1 - T_c s(e_1) = e_2 - T_c s(e_2)$，而在所有 $e \in (e_1, e_2)$ 上严格大于 $f(T_c)$！

再比较 $T$ 略低于或略高于 $T_c$ 时两个局域极小支 $f_1(T)$（由 $e \le e_1$ 分支给出）与 $f_2(T)$（由 $e \ge e_2$ 分支给出）的斜率。由包络定理 $f_i'(T) = -s(e_i^*(T))$，在 $T_c$ 处有

$$s(e_2) - s(e_1) = \ell(e_2) - \ell(e_1) = \frac{e_2 - e_1}{T_c} \gt 0 \implies f_2'(T_c) = -s(e_2) \lt -s(e_1) = f_1'(T_c).$$

因此：
- 当 $T \lt T_c$ 时，$f_1(T) \lt f_2(T)$，全局极小值落在低能支 $e^*(T) \le e_1$；
- 当 $T \gt T_c$ 时，$f_2(T) \lt f_1(T)$，全局极小值跳变至高能支 $e^*(T) \ge e_2$。

自由能 $f(T) = \min(f_1(T), f_2(T))$ 连续但一阶导数（熵）在 $T = T_c$ 处发生有限跳变 $\Delta s = s(e_2) - s(e_1) = (e_2 - e_1)/T_c$，正是典型的**一阶相变**，单粒子相变潜热为

$$\Delta e = T_c \Delta s = e_2 - e_1.$$

对于任意 $e \in (e_1, e_2)$，无论温度 $T$ 取何值，直线 $e' \mapsto \frac{e' - f(T)}{T}$ 都位于 $s(e)$ 的凹包络上方，永远无法在 $e$ 处支撑曲线 $s(e)$（即 $\psi_T(e) \gt f(T)$ 严格成立），故正则概率 $P(e) \sim \exp\bigl[-N\beta(\psi_T(e) - f(T))\bigr]$ 在 $N \to \infty$ 时指数归零。整段 $(e_1, e_2)$ 的微正则平衡态在正则系综中被完全跳过，构成严格的系综不等价。

</details>

## 参考

- Daniel V. Schroeder, *An Introduction to Thermal Physics*, Chapter 6（Boltzmann Statistics，重点 §6.1–6.5：Boltzmann 因子、配分函数与自由能）。
- R. K. Pathria & P. D. Beale, *Statistical Mechanics* (3rd/4th ed.), Chapter 3（The Canonical Ensemble，重点 §3.1–3.8：热库推导、能量涨落、谐振子与鞍点法）。
- Herbert B. Callen, *Thermodynamics and an Introduction to Thermostatistics* (2nd ed.), Chapter 16（Canonical Formalism，鞍点近似与 Legendre 变换对应关系）。
- Hugo Touchette, *Equivalence and Nonequivalence of Ensembles: Thermodynamic, Macrostate, and Measure Levels*, J. Stat. Phys. 159, 987 (2015)（长程系统、负热容与系综不等价的大偏差理论综述）。
- 仓库上游关联：[第 4 章：热力学势与 Maxwell 关系](04-thermodynamic-potentials-maxwell.md)（Helmholtz 自由能与 Legendre 变换）、第 7 章（微正则系综与 Boltzmann 熵）。
- 仓库下游关联：第 9 章（经典理想气体与 Gibbs 佯谬）、第 10 章（巨正则系综）、第 11 章（正则密度算符）、第 17 章（涨落理论）；[凝聚态书第 2 章：晶格振动与声子](../../condensed-matter/docs/02-lattice-vibrations-phonons.md)；[QFT 书：路径积分表述](../../qft-sm/docs/stage-04-qft-core/07-path-integral.md)（虚时 Wick 转动接口）。
