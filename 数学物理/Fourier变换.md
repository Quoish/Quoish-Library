---
title: Fourier变换
aliases:
  - 傅里叶变换
tags:
  - 信号处理
  - 数理方法
category:
  - 数学物理方法
  - 信息与信号
status:
created: 2025-11-16
updated: 2026-10-14
---
# 记号与整体结构
## 记号约定
- **连续时域**：$t$。
- **离散时域**：$nT$，其中$n\in\mathbb{Z}$，$T$为采样间隔。
- **连续频域**：$\omega$。
- **离散频域**：$k\Omega$，其中$k\in\mathbb{Z}$，$\Omega$为相邻频率样点的间隔；$\Omega$的具体取值由相应的周期决定。
- **$N$点离散变换**：总观测时长为$NT$，频率间隔为$$\Omega=\frac{2\pi}{NT}$$
- **周期函数**：在函数符号上加波浪号。$\tilde f$表示时域周期函数，$\tilde F$表示频域周期函数。
## 变换算子
- **连续时间Fourier变换**：
  $$\mathcal{F}\{f(t)\}=F(j\omega),\quad \mathcal{F}^{-1}\{F(j\omega)\}=f(t)$$
- **离散时间Fourier变换**：
  $$\mathrm{DTFT}\{f(nT)\}=\tilde F(j\omega),\quad \mathrm{DTFT}^{-1}\{\tilde F(j\omega)\}=f(nT)$$
- **离散Fourier变换**：
  $$\mathrm{DFT}\{f(nT)\}=F(jk\Omega),\quad \mathrm{DFT}^{-1}\{F(jk\Omega)\}=f(nT)$$

## 五类Fourier的关系
![[五类 Fourier 对应关系.png]]
# Fourier级数
## 复指数形式
设$\tilde f(t)$的周期为$T_0$，并在本节记
$$\Omega=\frac{2\pi}{T_0}$$
其Fourier级数为
$$\boxed{\tilde f(t)=\sum_{k=-\infty}^{\infty}F(jk\Omega)e^{jk\Omega t}}$$
$$\boxed{F(jk\Omega)=\frac{1}{T_0}\int_{t_0}^{t_0+T_0}\tilde f(t)e^{-jk\Omega t}\,\mathrm{d}t}$$
积分区间可以取任意一个完整周期。

## 三角形式
$$\tilde f(t)=\frac{a_0}{2}+\sum_{k=1}^{\infty}\left[a_k\cos(k\Omega t)+b_k\sin(k\Omega t)\right]$$
$$a_k=\frac{2}{T_0}\int_{t_0}^{t_0+T_0}\tilde f(t)\cos(k\Omega t)\,\mathrm{d}t$$
$$b_k=\frac{2}{T_0}\int_{t_0}^{t_0+T_0}\tilde f(t)\sin(k\Omega t)\,\mathrm{d}t$$
- 复指数形式与三角形式的关系：$$F(0)=\frac{a_0}{2}$$$$F(jk\Omega)=\frac{a_k-jb_k}{2},\quad F(-jk\Omega)=\frac{a_k+jb_k}{2},\quad k>0$$
## 对称性与谐波筛选
- **偶函数**：若$\tilde f(-t)=\tilde f(t)$，则$b_k=0$，只含余弦分量。
- **奇函数**：若$\tilde f(-t)=-\tilde f(t)$，则$a_k=0$，并且$a_0=0$，只含正弦分量。
- **半波反对称**：若$\tilde f(t+T_0/2)=-\tilde f(t)$，则只含奇次谐波。
- **半周期重复**：若$\tilde f(t+T_0/2)=\tilde f(t)$，则原先标作$T_0$的周期并非最小周期；按$\Omega$编号时只出现偶次谐波。
- **实信号**：正、负频率系数共轭对称$$F(-jk\Omega)=F^*(jk\Omega)$$幅度谱为偶函数，相位谱为奇函数
$$|F(-jk\Omega)|=|F(jk\Omega)|,\quad \arg F(-jk\Omega)=-\arg F(jk\Omega)$$

## 收敛与Gibbs现象
- 若$\tilde f(t)$在一个周期内分段光滑或具有有界变差，则其Fourier级数在$t$处收敛到$$\frac{\tilde f(t^+)+\tilde f(t^-)}{2}$$在连续点处，上式就是$\tilde f(t)$；在跳跃间断点处，它是左右极限的平均值。

在跳跃点附近，部分和会出现振铃。阶数增加时，振铃区域变窄，但最大过冲趋近于跳变量的约$8.95\%$，这就是*Gibbs现象*。
![[傅里叶级数逼近方波与Gibbs现象.png]]
对平方可积函数，Fourier部分和至少在均方意义下收敛。对连续周期函数，Fejér平均一致收敛；普通Fourier部分和要获得一致收敛通常需要更强的光滑性条件。

常用的关于Fourier级数收敛的充分条件包括：
- **Dirichlet–Jordan条件**：函数在一个周期内具有有界变差。
- **Dini条件**：局部连续模满足相应的可积性条件。
- **Hölder条件**：存在$L>0$和$0<\alpha\leq1$，使$$|\tilde f(t_1)-\tilde f(t_2)|\leq L|t_1-t_2|^\alpha$$
## 运算性质
设$\tilde f(t)$、$\tilde g(t)$的Fourier系数分别为$F(jk\Omega)$、$G(jk\Omega)$。

- **时移**：
  $$\tilde f(t-t_1)\longleftrightarrow e^{-jk\Omega t_1}F(jk\Omega)$$
- **时间反转**：
  $$\tilde f(-t)\longleftrightarrow F(-jk\Omega)$$
- **微分**：若逐项微分合法，则
  $$\frac{\mathrm{d}^m\tilde f}{\mathrm{d}t^m}\longleftrightarrow(jk\Omega)^mF(jk\Omega)$$
- **周期积分**：若$F(0)=0$，令$\tilde g(t)$为$\tilde f(t)$的周期原函数，则
  $$G(jk\Omega)=\frac{F(jk\Omega)}{jk\Omega},\quad k\neq0$$
- **时域乘积**：若$\tilde h(t)=\tilde f(t)\tilde g(t)$，则
  $$H(jk\Omega)=\sum_{m=-\infty}^{\infty}F(jm\Omega)G(j(k-m)\Omega)$$
- **圆卷积**：周期函数的定义域可视为首尾相接的圆。采用归一化定义
  $$(\tilde f\circledast\tilde g)(t)=\frac1{T_0}\int_{t_0}^{t_0+T_0}\tilde f(\tau)\tilde g(t-\tau)\,\mathrm{d}\tau$$
  若$\tilde h=\tilde f\circledast\tilde g$，则
  $$H(jk\Omega)=F(jk\Omega)G(jk\Omega)$$
  若定义中不含$1/T_0$，右端应相应多出因子$T_0$。

## Parseval等式
取前$N$阶部分和
$$S_N(t)=\sum_{k=-N}^{N}F(jk\Omega)e^{jk\Omega t}$$
它是在相应有限维三角函数空间中对$\tilde f(t)$的最佳均方逼近。

- **Bessel不等式**：
  $$\sum_{k=-\infty}^{\infty}|F(jk\Omega)|^2\leq\frac{1}{T_0}\int_{t_0}^{t_0+T_0}|\tilde f(t)|^2\,\mathrm{d}t$$
- **Parseval等式**：当Fourier函数系完备时，
  $$\boxed{\frac{1}{T_0}\int_{t_0}^{t_0+T_0}|\tilde f(t)|^2\,\mathrm{d}t=\sum_{k=-\infty}^{\infty}|F(jk\Omega)|^2}$$
  对实信号也可写成
  $$\frac{1}{T_0}\int_{t_0}^{t_0+T_0}|\tilde f(t)|^2\,\mathrm{d}t=\frac{a_0^2}{4}+\frac12\sum_{k=1}^{\infty}(a_k^2+b_k^2)$$

## 周期信号的连续Fourier变换
周期信号通常不可绝对积分，但可在分布意义下作Fourier变换：
$$\boxed{\mathcal{F}\{\tilde f(t)\}=F(j\omega)=2\pi\sum_{k=-\infty}^{\infty}F(jk\Omega)\delta(\omega-k\Omega)}$$
因此，Fourier级数系数就是连续频谱中各条谱线的权重。

# 连续时间Fourier变换
## 定义

$$\boxed{F(j\omega)=\mathcal{F}\{f(t)\}=\int_{-\infty}^{\infty}f(t)e^{-j\omega t}\,\mathrm{d}t}$$
$$\boxed{f(t)=\mathcal{F}^{-1}\{F(j\omega)\}=\frac{1}{2\pi}\int_{-\infty}^{\infty}F(j\omega)e^{j\omega t}\,\mathrm{d}\omega}$$
记为
$$f(t)\longleftrightarrow F(j\omega)$$

- 若$f\in L^1(\mathbb{R})$，积分按通常意义存在，$F(j\omega)$连续并在$|\omega|\to\infty$时趋于零。
- 若$f\in L^2(\mathbb{R})$，Fourier变换可按均方极限定义，并保持能量。
- 常数、周期函数、阶跃函数等不属于$L^1$，但可在缓增分布意义下变换；此时会自然出现Dirac函数和主值分布。相关定义见[[广义函数]]。

写成
$$F(j\omega)=|F(j\omega)|e^{j\varphi(\omega)}$$
其中$|F(j\omega)|$为*幅度谱*，$\varphi(\omega)$为*相位谱*。
若$f(t)$为实函数，则
$$F(-j\omega)=F^*(j\omega)$$
从而
$$|F(-j\omega)|=|F(j\omega)|,\quad \varphi(-\omega)=-\varphi(\omega)$$

## 运算性质
- **线性**：
  $$af(t)+bg(t)\longleftrightarrow aF(j\omega)+bG(j\omega)$$
- **时移**：
  $$f(t-t_0)\longleftrightarrow e^{-j\omega t_0}F(j\omega)$$
- **频移**：
  $$e^{j\omega_0t}f(t)\longleftrightarrow F(j(\omega-\omega_0))$$
  因而实正弦调制满足
  $$f(t)\cos(\omega_0t)\longleftrightarrow\frac12\left[F(j(\omega-\omega_0))+F(j(\omega+\omega_0))\right]$$
  $$f(t)\sin(\omega_0t)\longleftrightarrow\frac{1}{2j}\left[F(j(\omega-\omega_0))-F(j(\omega+\omega_0))\right]$$
- **尺度变换**：对实数$a\neq0$，
  $$f(at)\longleftrightarrow\frac{1}{|a|}F\left(\frac{j\omega}{a}\right)$$
- **时间反转**：
  $$f(-t)\longleftrightarrow F(-j\omega)$$
- **复共轭**：
  $$f^*(t)\longleftrightarrow F^*(-j\omega)$$
- **时域微分**：若边界项消失，
  $$\frac{\mathrm{d}^mf}{\mathrm{d}t^m}\longleftrightarrow(j\omega)^mF(j\omega)$$
- **时域乘幂**：
  $$t^mf(t)\longleftrightarrow j^m\frac{\mathrm{d}^mF(j\omega)}{\mathrm{d}\omega^m}$$
- **频域微分**：
  $$-jt\,f(t)\longleftrightarrow\frac{\mathrm{d}F(j\omega)}{\mathrm{d}\omega}$$
- **卷积**：
  $$f(t)*g(t)\longleftrightarrow F(j\omega)G(j\omega)$$
- **乘积**：
  $$f(t)g(t)\longleftrightarrow\frac{1}{2\pi}\left[F(j\omega)*G(j\omega)\right]$$
- **对偶性**：若$f(t)\longleftrightarrow F(j\omega)$，再令$g(t)=F(jt)$，则
  $$G(j\omega)=2\pi f(-\omega)$$
- **Parseval–Plancherel等式**：
  $$\int_{-\infty}^{\infty}f(t)g^*(t)\,\mathrm{d}t=\frac{1}{2\pi}\int_{-\infty}^{\infty}F(j\omega)G^*(j\omega)\,\mathrm{d}\omega$$
  特别地，
  $$\int_{-\infty}^{\infty}|f(t)|^2\,\mathrm{d}t=\frac{1}{2\pi}\int_{-\infty}^{\infty}|F(j\omega)|^2\,\mathrm{d}\omega$$
- **相关定理**：若
  $$R_{fg}(\tau)=\int_{-\infty}^{\infty}f^*(t)g(t+\tau)\,\mathrm{d}t$$
  则
  $$R_{fg}(\tau)\longleftrightarrow F^*(j\omega)G(j\omega)$$
  自相关函数的Fourier变换为能量谱密度$|F(j\omega)|^2$。
- **Hilbert变换**：若
  $$\mathcal{H}\{f\}(t)=f(t)*\operatorname{PV}\frac{1}{\pi t}$$
  则
  $$\mathcal{H}\{f\}(t)\longleftrightarrow-j\operatorname{sgn}(\omega)F(j\omega)$$

## 积分特性与主值分布
若
$$g(t)=\int_{-\infty}^{t}f(\tau)\,\mathrm{d}\tau$$
则在分布意义下
$$G(j\omega)=\operatorname{PV}\frac{F(j\omega)}{j\omega}+\pi F(0)\delta(\omega)$$
其中$\operatorname{PV}$表示Cauchy主值（是有待积分的，积分之后就是按照Cauchy主值积分）。$\delta$项记录积分结果中可能保留下来的直流分量。

从Laplace变换逼近虚轴时，常用*Sokhotski–Plemelj公式*
$$\boxed{\lim_{\sigma\to0^+}\frac{1}{\sigma+j(\omega-\omega_0)}=\pi\delta(\omega-\omega_0)+\operatorname{PV}\frac{1}{j(\omega-\omega_0)}}$$
因此，不能在$e^{-\alpha t}\varepsilon(t)$的变换中直接令$\alpha=0$而忽略Dirac函数项。

## 常用Fourier变换公式
- **Dirac函数与多项式**：
  - $$\delta(t)\longleftrightarrow1$$
  - $$\delta(t-t_0)\longleftrightarrow e^{-j\omega t_0}$$
  - $$\delta^{(m)}(t)\longleftrightarrow(j\omega)^m$$
  - $$1\longleftrightarrow2\pi\delta(\omega)$$
  - $$t^m\longleftrightarrow2\pi j^m\delta^{(m)}(\omega)$$
- **指数衰减与Gaussian函数**：
  - 对$\operatorname{Re}\alpha>0$，
    $$e^{-\alpha t}\varepsilon(t)\longleftrightarrow\frac{1}{\alpha+j\omega}$$
  - 对$\alpha>0$，
    $$e^{-\alpha|t|}\longleftrightarrow\frac{2\alpha}{\alpha^2+\omega^2}$$
  - 对$\operatorname{Re}\alpha>0$，
    $$e^{-\alpha t^2}\longleftrightarrow\sqrt{\frac{\pi}{\alpha}}e^{-\omega^2/(4\alpha)}$$
- **矩形、三角形与Sa函数**：
  - 定义宽度为$\tau$的门函数
    $$\operatorname{gate}_\tau(t)=\begin{cases}1,&|t|<\tau/2\\0,&|t|>\tau/2\end{cases}$$
    则
    $$\operatorname{gate}_\tau(t)\longleftrightarrow\tau\operatorname{Sa}\left(\frac{\omega\tau}{2}\right)$$
  - 定义
    $$\Lambda_\tau(t)=\begin{cases}1-|t|/\tau,&|t|<\tau\\0,&|t|>\tau\end{cases}$$
    则
    $$\Lambda_\tau(t)\longleftrightarrow\tau\operatorname{Sa}^2\left(\frac{\omega\tau}{2}\right)$$
  - 对$B>0$，
    $$\operatorname{Sa}(Bt)\longleftrightarrow\frac{\pi}{B}\operatorname{gate}_{2B}(\omega)$$
    其中频域门函数在$|\omega|<B$内为$1$。
- **符号函数与阶跃函数**：
  - $$\operatorname{sgn}(t)\longleftrightarrow2\operatorname{PV}\frac{1}{j\omega}$$
  - $$\varepsilon(t)\longleftrightarrow\pi\delta(\omega)+\operatorname{PV}\frac{1}{j\omega}$$
  - 采用使常数项为零的有限部约定时，
    $$|t|\longleftrightarrow-2\operatorname{Pf}\frac{1}{\omega^2}$$
    其中$\operatorname{Pf}$表示Hadamard有限部。
- **单频信号**：
  - $$e^{j\omega_0t}\longleftrightarrow2\pi\delta(\omega-\omega_0)$$
  - $$\cos(\omega_0t)\longleftrightarrow\pi\left[\delta(\omega-\omega_0)+\delta(\omega+\omega_0)\right]$$
  - $$\sin(\omega_0t)\longleftrightarrow\frac{\pi}{j}\left[\delta(\omega-\omega_0)-\delta(\omega+\omega_0)\right]$$
- **Dirac梳状函数**：令$\Omega_s=2\pi/T$，则
  - $$\sum_{n=-\infty}^{\infty}\delta(t-nT)\longleftrightarrow\Omega_s\sum_{k=-\infty}^{\infty}\delta(\omega-k\Omega_s)$$
  - 等价地，
    $$\sum_{k=-\infty}^{\infty}e^{jk\Omega_st}=T\sum_{n=-\infty}^{\infty}\delta(t-nT)$$
  - Poisson求和公式（初级版）
    $$\sum_{n=-\infty}^{\infty}e^{-j\omega nT}=\Omega_s\sum_{k=-\infty}^{\infty}\delta(\omega-k\Omega_s)$$

## 计算思路
- 从少量基本变换对出发，优先使用时移、频移、尺度、微分和卷积性质。
- 先利用奇偶性、实信号共轭对称性判断频谱结构，可以减少一半计算。
- 对单边信号，可用
  $$\varepsilon(t)=\frac{1+\operatorname{sgn}(t)}{2}$$
  分解。例如
  $$\cos(\omega_0t)\varepsilon(t)=\frac12\cos(\omega_0t)+\frac12\cos(\omega_0t)\operatorname{sgn}(t)$$
- 对衰减信号，可先求Laplace变换，再在收敛域允许的情况下令$s\to j\omega$。
- 遇到常数、阶跃、周期信号或无衰减振荡时，应使用分布公式并检查是否遗漏$\delta$项。

## Poisson求和公式
设连续信号$f(t)$的Fourier变换为$F(j\omega)$，以间隔$T_{s}$采样。采样后的冲激串为
$$g(t)=\sum_{n=-\infty}^{\infty}f(nT_{s})\delta(t-nT_{s})$$
其频谱为
$$G(j\omega)=\frac{1}{T_{s}}\sum_{k=-\infty}^{\infty}F(j(\omega-k\Omega_s)),\quad \Omega_s=\frac{2\pi}{T_{s}}$$
另一方面，直接对$g(t)$作连续时间Fourier变换得到
$$G(j\omega)=\sum_{n=-\infty}^{\infty}f(nT)e^{-j\omega nT}=\tilde F(j\omega)$$
于是得到*Poisson求和公式*
$$\boxed{\sum_{n=-\infty}^{\infty}f(nT_{s})e^{-j\omega nT_{s}}=\frac{1}{T_{s}}\sum_{k=-\infty}^{\infty}F(j(\omega-k\Omega_s))}$$
它同时说明：时域离散化会在频域产生周期复本。采样定理、混叠和理想重构见[[连续时间信号的采样]]。

# 离散时间Fourier变换
## 定义与周期性
离散序列记为$f(nT)$。其频谱为周期函数，所以记作$\tilde F(j\omega)$：
$$\boxed{\tilde F(j\omega)=\mathrm{DTFT}\{f(nT)\}=\sum_{n=-\infty}^{\infty}f(nT)e^{-j\omega nT}}$$
逆变换可在任意长度为$2\pi/T$的频率区间上进行：
$$\boxed{f(nT)=\mathrm{DTFT}^{-1}\{\tilde F(j\omega)\}=\frac{T}{2\pi}\int_{\omega_0}^{\omega_0+2\pi/T}\tilde F(j\omega)e^{j\omega nT}\,\mathrm{d}\omega}$$
由于
$$e^{-j(\omega+2\pi/T)nT}=e^{-j\omega nT}$$
所以
$$\tilde F\left(j\left(\omega+\frac{2\pi}{T}\right)\right)=\tilde F(j\omega)$$
离散时间频谱在连续频率$\omega$上定义，但具有周期性。

## 基本性质
- **线性**：
  $$af(nT)+bg(nT)\longleftrightarrow a\tilde F(j\omega)+b\tilde G(j\omega)$$
- **离散时移**：
  $$f((n-m)T)\longleftrightarrow e^{-j\omega mT}\tilde F(j\omega)$$
- **频移**：
  $$e^{j\omega_0nT}f(nT)\longleftrightarrow\tilde F(j(\omega-\omega_0))$$
- **时间反转**：
  $$f(-nT)\longleftrightarrow\tilde F(-j\omega)$$
- **序列卷积**：若
  $$(f*g)(nT)=\sum_{m=-\infty}^{\infty}f(mT)g((n-m)T)$$
  则
  $$(f*g)(nT)\longleftrightarrow\tilde F(j\omega)\tilde G(j\omega)$$
- **序列乘积**：
  $$f(nT)g(nT)\longleftrightarrow\frac{T}{2\pi}\int_{\omega_0}^{\omega_0+2\pi/T}\tilde F(j\nu)\tilde G(j(\omega-\nu))\,\mathrm{d}\nu$$
  频域卷积按周期$2\pi/T$理解。
- **Parseval等式**：
  $$\sum_{n=-\infty}^{\infty}|f(nT)|^2=\frac{T}{2\pi}\int_{\omega_0}^{\omega_0+2\pi/T}|\tilde F(j\omega)|^2\,\mathrm{d}\omega$$
- **一阶差分**：
  $$f(nT)-f((n-1)T)\longleftrightarrow(1-e^{-j\omega T})\tilde F(j\omega)$$

## 常用离散时间变换公式
- **单位样值序列**：令$\delta_n=1$仅在$n=0$成立，则
  - $$\delta_n\longleftrightarrow1$$
  - $$\delta_{n-m}\longleftrightarrow e^{-j\omega mT}$$
- **单边指数序列**：令$u_n=1$对$n\geq0$成立。当$|a|<1$时，
  $$a^nu_n\longleftrightarrow\frac{1}{1-ae^{-j\omega T}}$$
- **有限长常数序列**：若$f(nT)=1$仅在$0\leq n\leq N-1$成立，则
  $$\tilde F(j\omega)=e^{-j\omega T(N-1)/2}\frac{\sin(N\omega T/2)}{\sin(\omega T/2)}$$
  其中比值按连续延拓解释。
- **离散单频序列**：
  $$e^{j\omega_0nT}\longleftrightarrow\Omega_s\sum_{k=-\infty}^{\infty}\delta(\omega-\omega_0-k\Omega_s),\quad \Omega_s=\frac{2\pi}{T}$$

# 离散Fourier级数
设$\tilde f(nT)$关于$n$以$N$为周期，即$\tilde f((n+N)T)=\tilde f(nT)$。总时间周期为$NT$，频率间隔为
$$\Omega=\frac{2\pi}{NT}$$
离散Fourier级数的时域和频域都是周期函数：
$$\boxed{\tilde f(nT)=\frac1N\sum_{k=0}^{N-1}\tilde F(jk\Omega)e^{jk\Omega nT}}$$
$$\boxed{\tilde F(jk\Omega)=\sum_{n=0}^{N-1}\tilde f(nT)e^{-jk\Omega nT}}$$
时域和频域指标都以$N$为周期：
$$\tilde f((n+N)T)=\tilde f(nT),\quad \tilde F(j(k+N)\Omega)=\tilde F(jk\Omega)$$

# 离散Fourier变换
## 定义
对长度为$N$的有限序列$f(nT)$，$n=0,1,\ldots,N-1$，定义
$$\boxed{F(jk\Omega)=\mathrm{DFT}\{f(nT)\}=\sum_{n=0}^{N-1}f(nT)e^{-jk\Omega nT}}$$
$$\boxed{f(nT)=\mathrm{DFT}^{-1}\{F(jk\Omega)\}=\frac{1}{N}\sum_{k=0}^{N-1}F(jk\Omega)e^{jk\Omega nT}}$$
其中
$$\Omega=\frac{2\pi}{NT},\quad k=0,1,\ldots,N-1$$

DFT有两种等价理解：

- 它是有限序列的DTFT $\tilde F(j\omega)$在$\omega=k\Omega$处的$N$个等间隔样值。
- 它把离散Fourier级数的一个时域主值区间与一个频域主值区间对应起来。把两端作$N$点周期延拓后，就得到$\tilde f(nT)$与$\tilde F(jk\Omega)$。

## 常用性质
- **圆周时移**：若$g(nT)=f(\langle n-m\rangle_NT)$，其中$\langle\cdot\rangle_N$表示模$N$取值，则
  $$G(jk\Omega)=e^{-jk\Omega mT}F(jk\Omega)$$
- **频率移位**：
  $$e^{jk_0\Omega nT}f(nT)\longleftrightarrow F(j\langle k-k_0\rangle_N\Omega)$$
- **圆卷积**：
  $$f(nT)\circledast g(nT)\longleftrightarrow F(jk\Omega)G(jk\Omega)$$
- **时域乘积**：
  $$f(nT)g(nT)\longleftrightarrow\frac1N\left[F(jk\Omega)\circledast G(jk\Omega)\right]$$
- **Parseval等式**：
  $$\sum_{n=0}^{N-1}|f(nT)|^2=\frac1N\sum_{k=0}^{N-1}|F(jk\Omega)|^2$$
- **实序列的共轭对称性**：
  $$F(j(N-k)\Omega)=F^*(jk\Omega)$$
- **用圆卷积计算线卷积**：若两序列长度分别为$N_1,N_2$，至少补零到
  $$N\geq N_1+N_2-1$$
  则$N$点圆卷积与线卷积一致。卷积本身的定义和图解法见[[卷积]]。

## 频率编号与负频率
DFT结果通常按$k=0,1,\ldots,N-1$存放。对应的物理频率可解释为

- $0\leq k\leq\lfloor N/2\rfloor$：$\omega_k=k\Omega$。
- $\lfloor N/2\rfloor<k\leq N-1$：$\omega_k=(k-N)\Omega$，对应负频率。
- 若$N$为偶数，$k=N/2$对应Nyquist频率$\pi/T$，其正、负频率表示重合。

# 快速Fourier变换
FFT是计算DFT的算法。它不改变DFT的定义和结果，只利用复指数的周期性与对称性减少运算量。

令
$$W_N=e^{-j2\pi/N}$$
对偶数$N$，把偶数样值序列和奇数样值序列分别记作$g$和$h$，其$N/2$点DFT分别记作$G(jk\Omega)$和$H(jk\Omega)$，则
$$F(jk\Omega)=G(jk\Omega)+W_N^kH(jk\Omega)$$
$$F(j(k+N/2)\Omega)=G(jk\Omega)-W_N^kH(jk\Omega)$$
递归分解后，运算复杂度由直接计算的$O(N^2)$降为$O(N\log N)$。基2 FFT通常要求$N=2^m$；混合基和Bluestein算法可处理其他长度。

## 基 2 蝶形单元

按时间下标的奇偶拆分的算法称为*时间抽取型 FFT*。设当前要计算的是长度为$L$的DFT，令$W_L=e^{-j2\pi/L}$。取偶数支路和奇数支路的两个$L/2$点DFT在同一个编号$k$处的结果$A_k$和$B_k$。由于这两个小DFT的频谱都以$L/2$为周期，而$W_L^{k+L/2}=-W_L^k$，一次合并就能同时算出两个频点

$$
\begin{aligned}
q_k &= W_L^k B_k,\\
X_k &= A_k+q_k,\\
X_{k+L/2} &= A_k-q_k,\qquad 0\le k<L/2.
\end{aligned}
$$

这就是一个*蝶形单元*。从左向右读图，$A_k$直接分送到两个输出，$B_k$先乘以旋转因子得到$q_k$，再分送到两个输出。上端求和，下端求差，因此两个结果共用同一次乘法。两条横线与两条交叉线围成一对蝶翼，形状像蝴蝶张开的翅膀。

![[FFT蝶形单元.png]]

对$N=2^m$，先拆到单点，再逐级合并，每一级的合并长度$L$依次为$2,4,\ldots,N$。一级里有$N/L$组长度为$L$的合并，每组有$L/2$个蝶形，所以每一级共有$N/2$个蝶形，整个变换需要$(N/2)\log_2N$个蝶形。

## 例题：用两级蝶形计算 4 点 DFT

设$x_n=f(nT)$，输入序列为$(x_0,x_1,x_2,x_3)=(1,2,3,4)$。输出记作$F_k=F(jk\Omega)$，其中$\Omega=2\pi/(4T)$。下图从左到右依次给出输入重排、第一级蝶形的中间值、第二级蝶形的输出。图中的$+$和$-$分别表示对进入该节点的两支路求和与求差。求差时，用每一对中上方支路的值减去下方支路乘旋转因子之后的值。

![[4点FFT蝶形计算例题.png]]

**第一级：对偶数样值和奇数样值各做一次 2 点 DFT。** 把输入排成$(x_0,x_2,x_1,x_3)=(1,3,2,4)$，就可以直接对相邻的两对样值做蝶形。每个蝶形只有$k=0$，旋转因子$W_2^0=1$，所以只需求和、求差

$$
\begin{aligned}
G_0 &= 1+3=4, & G_1 &= 1-3=-2,\\
H_0 &= 2+4=6, & H_1 &= 2-4=-2.
\end{aligned}
$$

**第二级：把相同编号的中间值配成一对。** 第一对使用$(G_0,H_0)$，旋转因子$W_4^0=1$，所以$q_0=6$。第二对使用$(G_1,H_1)$，旋转因子$W_4^1=-j$，所以$q_1=(-j)(-2)=2j$。每一对分别给出编号相差$L/2=2$的两个频点

$$
\begin{aligned}
F_0 &= G_0+q_0=4+6=10, & F_2 &= G_0-q_0=4-6=-2,\\
F_1 &= G_1+q_1=-2+2j, & F_3 &= G_1-q_1=-2-2j.
\end{aligned}
$$

按频率编号排列，得到

$$
\boxed{(F_0,F_1,F_2,F_3)=(10,\,-2+2j,\,-2,\,-2-2j)}.
$$

4 点例题的输入重排$(0,2,1,3)$也可以通过*位倒序*得到。将原下标写作$00,01,10,11$，逐个反转二进制位后得到$00,10,01,11$。对$N=2^m$，递归按奇偶拆分时，先按最低位分组，再依次按更高位分组。位倒序把递归树的叶节点按这个顺序排好，便于从相邻的两个数开始，自底向上逐级计算。

# 短时Fourier变换
## 定义
Fourier变换给出整个信号的总体频谱，但不保留某个频率在何时出现的信息。短时Fourier变换用移动窗截取局部片段，对每一片分别作Fourier变换。

连续频率形式可写成
$$F(\tau,j\omega)=\sum_{n=-\infty}^{\infty}f(nT)w(nT-\tau)e^{-j\omega nT}$$
实际计算通常取长度为$M$的窗、帧移为$H$个样值，并作$N$点DFT：
$$\boxed{F(rHT,jk\Omega)=\sum_{m=0}^{M-1}f((rH+m)T)w(mT)e^{-jk\Omega mT}}$$
$$\Omega=\frac{2\pi}{NT},\quad N\geq M$$
其中$rHT$是帧的时间位置，$k\Omega$是离散频率。若$N>M$，其余位置补零。

## 常用窗函数
以下均取$n=0,1,\ldots,M-1$。

- **矩形窗**：
  $$w(nT)=1$$
- **Bartlett窗**：
  $$w(nT)=1-\left|\frac{n-(M-1)/2}{(M-1)/2}\right|$$
- **Hann窗**：
  $$w(nT)=0.5-0.5\cos\left(\frac{2\pi n}{M-1}\right)$$
- **Hamming窗**：
  $$w(nT)=0.54-0.46\cos\left(\frac{2\pi n}{M-1}\right)$$
- **Blackman窗**：
  $$w(nT)=0.42-0.5\cos\left(\frac{2\pi n}{M-1}\right)+0.08\cos\left(\frac{4\pi n}{M-1}\right)$$

Hann、Hamming和Blackman窗都属于余弦和窗。它们与Bartlett窗的形状可见：
![[布莱克曼窗族和巴特利特窗.png]]

## 加窗造成的频谱变化
时域相乘对应频域卷积，因此窗函数会把理想谱线卷积成具有主瓣和旁瓣的形状。

- **主瓣宽度**决定相近频率能否分开。窗越长，主瓣通常越窄，频率分辨能力越高。
- **旁瓣高度**决定强频率成分对远处弱分量的污染程度。低旁瓣窗有利于观察弱分量。
- **频谱泄漏**来自有限时间截断。当信号频率没有恰好落在$k\Omega$上时，能量会分散到相邻频率样点。
- **栅栏效应**来自只观察离散频率$k\Omega$。真实谱峰可能位于两个频率样点之间，使测得峰值偏低。
- **补零**可以减小$\Omega$，让DTFT曲线被采得更密，便于估计峰值位置；它不会缩窄由实际窗长决定的主瓣，因此不会提高真正的频率分辨率。
- **时间—频率折中**：长窗有较好的频率分辨能力，短窗有较好的时间定位能力。

加窗前后的典型变化见：
![[加窗前后序列的频谱.png]]

常用窗的主瓣宽度和旁瓣幅度见：
![[常用窗函数主瓣宽度和旁瓣相对幅度.png]]

线性调频信号的频率随时间变化，适合用短时Fourier变换表示：
![[线性调频信号的短时傅里叶变换.png]]

# 多维Fourier变换
在偏微分方程和场论中，常对空间变量作Fourier变换。为了与$e^{j(\omega t-\vec{k}\cdot\vec{r})}$的相位约定一致，空间变换取
$$F(\vec{k})=\int_{\mathbb{R}^d}f(\vec{r})e^{j\vec{k}\cdot\vec{r}}\,\mathrm{d}^d\vec{r}$$
$$f(\vec{r})=\int_{\mathbb{R}^d}F(\vec{k})e^{-j\vec{k}\cdot\vec{r}}\frac{\mathrm{d}^d\vec{k}}{(2\pi)^d}$$
于是

- **梯度**：
  $$\nabla f\longleftrightarrow-j\vec{k}F(\vec{k})$$
- **Laplacian**：
  $$\nabla^2f\longleftrightarrow-|\vec{k}|^2F(\vec{k})$$
- **卷积**：
  $$(f*g)(\vec{r})\longleftrightarrow F(\vec{k})G(\vec{k})$$

# Pontryagin对偶
Fourier变换中，时域与频域之间存在一种对偶关系，被称为*Pontryagin对偶*，这个关系可以推广到局部紧Abel群。
## 特征标与对偶群
设$G$是局部紧Abel群，群运算用加法表示。
复平面上的单位圆为$\mathbb T=\{z\in\mathbb C:|z|=1\}$，其群运算是复数乘法。
若存在从$G$到$\mathbb T$的连续群同态$\chi$，满足
$$
\chi(t+d)=\chi(d)\chi(t),\qquad \chi(0)=1\qquad t,d \in G
$$
则称$\chi$为*特征标*。

这意味着$t$每次平移同样的距离$d$，$t$的特征标都会乘上同样的相位因子。
以$\mathbb R$为例，其特征标为$\chi_\omega(t)=e^{j\omega t}$，满足$\chi_\omega(t+a)=e^{j\omega a}\chi_\omega(t)$，其中$\omega$给出相位随$t$变化的速率。

所有特征标在逐点复数乘法下可以组成一个对偶群
$$\widehat G=\operatorname{Hom}(G,\mathbb T),\qquad(\chi_1\chi_2)(x)=\chi_1(x)\chi_2(x).
$$例如$\chi_{\omega_1}\chi_{\omega_2}=\chi_{\omega_1+\omega_2}$，所以特征标相乘对应频率相加。
这里的$G$和$\widehat{G}$之间的关系，就相当于时域和频域之间的关系，有$$\boxed{\widehat{\hat{G}}\cong G}$$这说明了时域和频域互为对偶。
对偶群采用紧开拓扑，也就是在原群的每个紧集上一致收敛所定义的拓扑。

表中列出的是特征标$\chi$，正变换使用它的复共轭$\overline{\chi}$作为变换核。$\mathbb R/a\mathbb Z$表示把相差整数倍$a$的实数视为同一点，因此是一个圆周群。

| 时域群$G$                 | 频域群$\widehat G$             | 特征标$\chi$                            | 对应的Fourier变换 |
| ---------------------- | --------------------------- | ------------------------------------ | ------------ |
| $\mathbb R$            | $\mathbb R$                 | $\chi_\omega(t)=e^{j\omega t}$       | CFT          |
| $\mathbb R/T\mathbb Z$ | $\mathbb Z$                 | $\chi_k([t])=e^{jk\Omega t}$         | CFS          |
| $T\mathbb Z$           | $\mathbb R/\Omega\mathbb Z$ | $\chi_{[\omega]}(nT)=e^{j\omega nT}$ | DTFT         |
| $\mathbb Z/N\mathbb Z$ | $\mathbb Z/N\mathbb Z$      | $\chi_{[k]}([n])=e^{j2\pi kn/N}$     | DFS          |

时域周期化对应频率离散化、时域离散化对应频域周期化，这一规律在群论中可以用零化子来描述。
离散化意味着从群$G$中取了一个子群$H$，周期化意味着把群$G$替换成了一个商空间$G /H$。
对于闭子群$H \subseteq G$，定义*零化子*为$$H^{\circ }=\{ \chi \in \widehat{G}:\forall h \in H,\chi(h)=1 \}$$
零化子和线性空间中正交补的概念关系密切。设$V$是一个线性空间，$W$是子空间，那么其正交补定义为$$W^{\perp}=\{ v \in V|\forall w \in W,\langle v,w \rangle =0\}$$于是正交补$W^{\perp}$的对偶空间$(W^{\perp})^*$中，就充斥着形如$\langle w^{\perp},\cdot \rangle,w^{\perp}\in W^{\perp}$的泛函，它会把所有$W$中的向量都映射成0（单位元），也就是说，$(W^{\perp})^*$事实上就是相对于$W$的零化子$$(W^{\perp})^*=W^{\circ }$$
换到局部紧Abel群也是一样的，只不过因为复数圆采用的是乘法，所以用的单位元是1而不是0。
假如特征标$\chi \in H^{\circ}\subseteq \widehat{G}$（取子集的操作，相当于离散化），那么$\forall h \in H$，$$\chi(g+h)=\chi(g)\chi(h)=\chi(g)\cdot1=\chi(g)$$因此特征标将无法区分$g$和$g+h$，这意味着它可以被定义在商群$G /H$上。
故而$$\boxed{\widehat{G /H}\cong H^{\circ }}$$**这就是离散化对应周期化的根源**。
对于具体的$\mathbb{R}$群如何，可以根据零化子等于1的条件计算出$$\widehat{\mathbb{R} / T\mathbb{Z}}\cong \Omega\mathbb{Z},\quad \widehat{\mathbb{R} / \Omega \mathbb{Z}}\cong T\mathbb{Z}$$其中$\Omega T=2\pi$。
## 抽象Fourier变换
为了引入Fourier变换，单有对偶关系还不够，我们还需要引入测度。
设$G$是一个局部紧的Hausdorff拓扑群，采用乘法记号，对于可测集合$A\subseteq G$，定义左平移$$gA=\{ ga:a \in A \}$$可以对比[[Lie群和Lie代数#左平移与左不变矢量场]]。
如果一个非零的正则Borel测度$\mu$满足：$$\mu(gA)=\mu(A),\quad \forall g \in G$$并且在所有紧集上取有限值，则称它为*左Haar测度*。
另外还有*右Haar测度*，但在这里我们讨论的是Abel群，所以可以合称为Haar测度。
可以证明：**任意局部紧 Hausdorff 拓扑群都存在左 Haar 测度，并且在相差一个正常数倍的意义下唯一。**
对于紧群，由于整个群的测度有限，可以要求$$\mu(G)=1$$这就是归一化Haar测度，故必然是唯一的。

| 群$G$                            | 对称性     | Haar测度                                                                                                            | 变换    |
| ------------------------------- | ------- | ----------------------------------------------------------------------------------------------------------------- | ----- |
| 实数加法群$\mathbb R$                | 连续平移不变性 | Lebesgue测度$\int_{\mathbb{R}}f(t)\mathrm{d}\mu(t)=\int_{\mathbb{R}}f(t)\mathrm{d}t$                                | CFT   |
| 整数加法群$\mathbb{Z}$               | 离散平移不变性 | 计数测度$\int_{\mathbb{Z}}f(n)\mathrm{d}\mu(n)=\sum_{n \in \mathbb{Z}}f(n)$                                           | DTFT  |
| 单位圆群$\mathbb T$                 | 连续旋转不变性 | 归一化圆周测度$\int_{\mathbb{T}}f(\theta)\mathrm{d}\mu(\theta)=\frac{1}{2\pi}\int_{\mathbb{T}}f(\theta)\mathrm{d}\theta$ | FS    |
| 有限循环群$\mathbb{Z}_{N}$           | 离散旋转不变性 | 归一化计数测度$\int_{\mathbb{Z}_{N}}f(n)\mathrm{d}\mu(n)=\frac{1}{N}\sum_{n\in\mathbb{Z}_{N}}f(n)$                       | DFS   |
| 正数乘法群$\mathbb{R}_{>0}^{\times}$ | 连续伸缩不变性 | $\int_{\mathbb{R}_{>0}^{\times}}f(t)\mathrm{d}\mu(t)=\int_{\mathbb{R}_{>0}^{\times}}f(t) \frac{\mathrm{d}t}{t}$   | Melin |
接下来便可定义抽象Fourier变换：
>设$G$是局部紧Abel群，$\widehat{G}=\operatorname{Hom}(G,\mathbb T)$是其Pontryagin对偶群，$\chi \in \widehat{G}$是其特征标，$\mathrm{d}\mu_{G}$是与群运算相容的Haar测度，$\forall g \in G$，定义*抽象Fourier正变换*（$\mathscr{f}[f]=F$）为$$
F(\chi)=\int_G f(g)\overline{\chi(g)}\,\mathrm{d}\mu_{G}(g),\qquad f\in L^1(G,\mu_{G}).
$$*抽象Fourier反变换*为$$f(g)=\int_{\widehat{G}}F(\chi)\chi(g)\mathrm{d}\mu_{\widehat{G}}(\chi)),\qquad f\in L^1(\widehat{G},\mu_{\widehat{G}}).$$

特征标依然会把时域卷积变成频域乘法，$$\mathscr{f}[f*g](\chi)=\mathscr{f}[f]\cdot \mathscr{f}[g]$$这与[[卷积#幺半群特征标与幺半群变换]]中的性质相通。