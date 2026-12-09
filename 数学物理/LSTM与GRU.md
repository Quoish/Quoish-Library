---
title: LSTM与GRU
aliases:
  - 长短期记忆网络
  - 门控循环单元
tags:
  - 机器学习
  - 人工智能
category:
  - 机器学习和深度学习
status: 完成
created: 2026-10-25
updated: 2026-11-02
---
# RNN 的局限性
RNN 虽然开创性的奠定了序列数据的处理模式，但仍然面临许多棘手的问题。
1. **表示容量**
不管序列多长，RNN 每一步都要把**当前输入**和**全部过去**重新压缩进同一个固定维度的隐藏状态里。这意味着**序列越长，压缩比越高**。
- 5 个 token → $h \in \mathbb{R}^{128}$
- 50 个 token → $h \in \mathbb{R}^{128}$
- 500 个 token → $h \in \mathbb{R}^{128}$

右侧容器始终一样大——这就是瓶颈所在。短句中，这份摘要**可能足够**；序列变长后，早期信息更容易被后续输入**覆盖**。
2. **优化路径**
以 $\tanh$ 的基础 RNN 为例，在每一步的状态雅可比矩阵为 $J_t=\operatorname{diag}(1-h_t^2)W_{hh}$。若损失来自第 $t$ 步，它对早先状态 $h_s$ 的梯度为
$$
\nabla_{h_s}\ell_t = J_{s+1}^T J_{s+2}^T\cdots J_t^T\nabla_{h_t}\ell_t,\quad s<t.
$$
若沿传播方向的乘子长期小于 1，远处的梯度会衰减。若反复放大，梯度可能爆炸。标量情况下，跨 10 步重复乘 0.5 得到约 $0.00098$，重复乘 1.2 得到约 $6.19$。多维情形由一串雅可比矩阵及其作用方向共同决定，$\tanh$ 进入饱和区还会使 $1-h_t^2$ 接近零。
3. **计算效率。**
同一序列的 $h_{t+1}$ 要等 $h_t$ 算完，时间轴上形成长度随 $T$ 增长的依赖链。批内不同序列及单步矩阵运算仍可并行。基础 RNN 的瓶颈在于一条序列内的状态必须逐步形成。
![[rnn-forward-backward-gradients-hd.png]]
针对前两个问题的解决，正是 LSTM 和 GRU 的诞生背景。
# 改善 RNN 的长期记忆
## LSTM
LSTM（Long Short-Term Memory）即长短时记忆网络在 1997 年被提出，并在2000年后持续改进。![[lstm-unrolled-and-cell-hd.png]]
LSTM 在进行时同时维护**细胞状态** $c_t$ 和**隐藏状态** $h_t$两个状态量。
- $c_t$ 承载可在多步间保留的内容，负责把需要保留的信息向后续时间步传递。
- $h_t$ 是当前时间步给任务头的对外表示，也参与下一步的门值计算。

若输入向量 $x_t$ 为 $D$ 维，两个状态均为 $H$ 维，一次更新中会输入 $x_t,h_{t-1},c_{t-1}$，输出 $h_t,c_t$。
令 $u_t=[h_{t-1};x_t]\in\mathbb R^{H+D}$，分号在公式中表示向量拼接。用 $\sigma$ 表示 sigmoid，$\odot$ 表示逐元素乘法，LSTM 进而定义了三个门：
1. 遗忘门：负责决定遗忘上一细胞状态$c_{t-1}$中的多少内容$$f_{i}=\sigma(W_{f}[h_{t-1},x_{t}]+b_{f})$$
2. 输入门：负责决定记住本次候选记忆$\tilde{c}_{t}$中的多少内容$$i_t = \sigma(W_iu_t+b_i)$$
3. 输出门：负责决定当前细胞态$c_{t}$有多少用于输出$$o_t = \sigma(W_ou_t+b_o)$$各门都是 $H$ 维向量，每一维是 $(0,1)$ 范围内的比例。

此外基于三个门，LSTM 定义了三种更新机制
1. 候选记忆更新：负责决定将新的输入信息转为新的候选记忆$$\tilde c_t = \tanh(W_cu_t+b_c)$$
2. 细胞状态更新：负责决定本轮细胞状态应该采用多少旧状态和多少新状态$$\boxed{c_t = f_t\odot c_{t-1}+i_t\odot\tilde c_t,}$$
3. 隐藏状态更新：负责决定细胞状态如何输出为隐藏状态$$h_t = o_t\odot\tanh(c_t).$$

遗忘门和输入门各自计算，两个门值的和可以大于或小于 1。于是同一维可以同时保留旧信息并累加新信息，也可以保留旧状态、暂缓写入。在输出端，一个分量即使当下几乎未出现在 $h_t$ 中，也可以沿 $c_t$ 保留下来供后续使用。
关注细胞状态更新式，为何加法更新可以改善梯度传播？
因为旧状态先乘遗忘门，再与写入量相加。只沿这条直接路径并暂固定门值与候选，有

$$
\left.\frac{\partial c_t}{\partial c_{t-1}}\right|_{\text{直接路径}}
 = \operatorname{diag}(f_t).
$$

若连续多步的某个遗忘门分量接近 1，且写入量很小，该维状态可以接近原值地传下去。反向时，这条路径每步的缩放也接近 1。
这与[[残差网络]]的思路非常接近，**让模型学习当前需要相比过去校正多少，而不是让模型一步到位**。
## GRU
GRU 可以说是 LSTM 的简化形式，也通过引入门控机制，选择性地保留过去与现在的内容。![[gru-cell-information-flow-hd.png]]
GRU 只设置了两个门：
1. 更新门：负责决定遗忘多少、保留多少$$z_t = \sigma(W_zu_t+b_z)$$
2. 重置门：负责决定旧的隐藏状态多少进入新的隐藏状态$$r_t = \sigma(W_ru_t+b_r)$$

然后是两个更新机制：
1. 候选隐藏状态更新：$$\tilde h_t = \tanh\bigl(W_h[r_t\odot h_{t-1};x_t]+b_h\bigr)$$
2. 当前隐藏状态更新：$$\boxed{h_t = z_t\odot h_{t-1}+(1-z_t)\odot\tilde h_t}$$

可以见到，当前隐藏状态更新的机制和 LSTM 的细胞状态更新没多大差别，只是系数进行了归一化，更类似于平滑滤波的效果。
# 两类门控网络的比较
## 功能的比较
LSTM 和 GRU 都利用门控机制，选择性地吸收了过去时刻的信息，并通过加法连接成功缓解了梯度消失与爆炸的问题。
不同之处仅仅在于，LSTM 遗忘、写入、输出分工明确，状态控制更细、表达更灵活，参数与计算通常更多；而 GRU 靠重置与更新完成门控，状态统一、结构更紧凑，常以更少计算取得接近效果。
具体任务中谁更合适，仍需通过验证集判断。
## 参数的比较
固定输入维度 $D$、隐藏维度 $H$，按 PyTorch 单层、单向、带偏置的实现，每组仿射变换包括 $HD$ 个输入权重、$H^2$ 个循环权重和两组长度为 $H$ 的偏置。记一组参数量为 $N=HD+H^2+2H$，则基础 RNN 为 $N$，GRU 为 $3N$，LSTM 为 $4N$。
参数规模大小排列为$$\text{RNN}<\text{GRU}<\text{LSTM}$$
## 使用的比较
实际使用中，二者基本上可以说是大同小异。
同样是分类器，LSTM 写为：
```python
class LSTMClassifier(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_dim, num_classes):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.encoder = nn.LSTM(
            input_size=embed_dim,
            hidden_size=hidden_dim,
            batch_first=True,
        )
        self.classifier = nn.Linear(hidden_dim, num_classes)
        
    def forward(self, token_ids):
	    # x: [batch, seq_len, embed_dim]
	    x = self.embedding(token_ids)
	
	    # states: [batch, seq_len, hidden_dim]
	    # h_n 和 c_n: [1, batch, hidden_dim]
	    _, (h_n, _) = self.encoder(x)
	    h_last = h_n[-1]
	    return self.classifier(h_last)
```
而 GRU 写为：
```python
class LSTMClassifier(nn.Module):
    def __init__(self, vocab_size, embed_dim, hidden_dim, num_classes):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embed_dim)
        self.encoder = nn.LSTM(
            input_size=embed_dim,
            hidden_size=hidden_dim,
            batch_first=True,
        )
        self.classifier = nn.Linear(hidden_dim, num_classes)
        
    def forward(self, token_ids):
	    # x: [batch, seq_len, embed_dim]
	    x = self.embedding(token_ids)
	
	    # h_n: [1, batch, hidden_dim]
	    _, h_n = self.encoder(x)
	    h_last = h_n[-1]
	    return self.classifier(h_last)
```
二者仅仅是返回参数的不同。

| 循环层  | 返回值                         |
| ---- | --------------------------- |
| LSTM | $(\text{states},(h_n,c_n))$ |
| GRU  | $(\text{states},h_n)$       |

设置 `batch_first=True` 后，普通张量的逐步输出形状是 $(B,T,H)$。单向情形下，末状态形状是 $(\text{层数},B,H)$，`h_n[-1]` 取的是层轴上的最后一层。若输入是直接右补齐的张量，短句的这个状态已经历填充步骤。可以将输入按真实长度打包，让最终状态停在各自的最后一个有效 token。若使用双向循环层，则需要分别处理最终层的两个方向。
# 门控思想与残差连接
**沿序列长度的门控思想**值得与**沿网络深度的捷径思想**放在一起比较。
2015 年针对 FNN 深层网络的梯度爆炸问题，Highway Network 用变换门 $T(x)$ 在变换 $H(x)$ 与原表示 $x$ 之间分配比例。[Highway Networks](https://arxiv.org/abs/1505.00387)$$y = T(x)\odot H(x)+(1-T(x))\odot x$$
同年提出的 ResNet 的恒等捷径块直接把 $x$ 加回主分支 $F(x)$。[ResNet](https://arxiv.org/abs/1512.03385)$$y = x+F(x)$$
二者都给已有表示提供了一条绕过复杂变换的捷径，与 LSTM 和 GRU 沿序列长度提供捷径连接的思想是相似的。