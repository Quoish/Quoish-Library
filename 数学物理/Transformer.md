---
title: Transformer
aliases:
  - 变换器架构
  - Encoder-Decoder Transformer
tags:
  - 机器学习
  - 人工智能
category:
  - 机器学习和深度学习
status: 完成
created: 2026-10-25
updated: 2026-11-02
---
# Attention Is All You Need
## 从串行走向并行
[[注意力机制]]早在 2014/2015 就已经提出，但编码器-解码器结构始终是按时间串行计算的 RNN，Attention 虽然能改善二者之间信息的传递方式，但是并没有改动循环结构本身。
但在 Luong Attention 中已经可以看到摆脱 RNN 思想的萌芽。Attention 是独立于 RNN 的，**它能够独立理解句义**，且并非是按着顺序阅读来理解的，而是靠各个词的位置来理解的。既然解码器能直接访问编码器的任意位置，如果每个词都能靠直接关注其他不同位置的词来获取信息，模型是否还必须依靠 RNN 按时间顺序逐步传递状态？
2017 年 Google 的 [Attention Is All You Need](https://arxiv.org/abs/1706.03762) 正式踢掉了 RNN 这架梯子，完全以注意力机制为核心构建模型，这也就是所谓“All You Need”的意思，你“只需要这个”。
论文最初要解决的仍然是自然语言处理中的一个经典问题：如何把一个序列转换成另一个序列。
其有两层重大创新意义：
1. 摆脱RNN时序依赖，通过一次Self-Attention序列所有Token直接建立联系，模型更容易建模长距离依赖。
2. 模型训练变成了并行计算，更容易利用大规模数据和计算资源不断扩展。

此后 Transformer 逐渐成为自然语言处理的基础架构，BERT、GPT、T5都建立在它之上，并进一步影响了计算机视觉、语音和多模态等领域。
## 模型整体架构
![[Transformer模型架构.png]]
Transformer 的原始架构由左侧的 Encoder 和右侧的 Decoder 组成，两者内部又堆叠了注意力、残差连接、归一化和前馈神经网络等模块。
所有结构同时出现在一张图中，很容易让人陷入局部细节，看不清整体的数据流向。
接下来先暂时忽略内部细节，从 Encoder-Decoder 框架出发，沿着数据流逐步点亮各个模块，观察 Transformer 如何读取输入、理解源序列并生成输出。
Transformer 与 Seq2Seq 一样，仍然采用 Encoder–Decoder 架构

1. **转换输入 · Embedding**：源序列的 Token 经过 Input Embedding，转换成向量表示，然后再经过位置编码。
2. **理解源序列 · Encoder**：为每个输入 Token 生成包含上下文信息的表示。
3. **生成目标表示 · Decoder**：读取 Encoder 输出，结合已生成的目标前缀，产生当前位置的隐藏表示。
4. **映射到词表 · Linear**：把隐藏表示映射到词表空间，为每个候选 Token 打分。
5. **转换为概率 · Softmax**：把分数转换成总和为 1 的概率分布。
6. **预测下一个 Token · 自回归**：选出的 Token 加入目标前缀，经 Output Embedding 再次输入 Decoder，重复直到生成 `<EOS>`。

> 整体流程与 Seq2Seq 没有本质区别，真正发生变化的是 Encoder 和 Decoder **内部生成上下文表示的方式**。
# 注意力机制
Transformer 架构中注意力机制发挥了什么作用？即是把彼此分离、孤立存在的词嵌入向量转换成彼此交融的信息网络。
![[attention-before-after-hd.png]]前一代带[[注意力机制]]的 Seq2Seq 仍然拘泥于 RNN 框架内，先让两个 RNN 分别组织源句和译文前缀的上下文，再通过注意力从源端读取信息。
而 Transformer 的注意力机制发挥着更加核心的作用，它把源句内部、目标句内部以及两句之间的读取都交给了注意力。
## QKV 矩阵
![[qkv-linear-projections-hd.png]]
注意力模块的输入是经过词嵌入与位置编码的输入矩阵（假设词嵌入维度 $d_{\text{model}}=512$，输入了 4 个Token，那么输入矩阵为$X \in \mathbb{R}^{4 \times 512}$）。
输入矩阵会经过三个可学习的投影矩阵$W_{Q},W_{K},W_{V}$，分别生成 Q、K、V 矩阵。
$$Q=XW_Q,\quad K=XW_K,\quad V=XW_V.$$
$W_Q,W_K$ 的形状是 $512\times d_k$，$W_V$ 为 $512\times d_v$。同一个位置 $i$ 得到 $q_i,k_i,v_i$ 三个投影。
这三个矩阵的含义是什么？见下表

| 角色  | 含义       | 承担的功能       | 提供的判断    | 例子           |
| --- | -------- | ----------- | -------- | ------------ |
| $Q$ | Query 查询 | 我需要什么信息？    | 判断应该关注什么 | 语法要求、文势、句感   |
| $K$ | Key 索引   | 我能提供什么样的查询？ | 判断是否值得关注 | 语法功能、词性、指代匹配 |
| $V$ | Value 内容 | 我能提供什么信息？   | 判断具体内容   | 语义、情感、状态描述   |
这就像图书馆里的索引与书籍内容：
- Query 是检索条件。
- Key 是书名、关键词、分类索引。
- Value 是书籍中实际包含的内容。

关于 KV 分离的问题可以见[[注意力机制#与现代注意力机制的联系]]。
## 缩放点积注意力
Transformer 的注意力评分被称为*缩放点积注意力*（Scaled Dot-Product Attention）。![[自注意力机制.png]]
其核心公式为$$\boxed{\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left( \frac{QK^T}{\sqrt{ d_{k} }} \right)V}$$
该运算可以分为 4 步：
1. **点积打分。** 计算一个单词的 Query 与所有单词的 Key 的点积，来衡量该单词与各个单词之间的相关性。分数越高，相关性越强。这与余弦相似度的思想类似，只不过余弦相似度还需要除以模长。$$\vec{a}_{i}与\vec{a}_{j}的相关性=\vec{q}_{i}\cdot \vec{k}_{j}$$
2. **缩放。** 将分数除以 $\sqrt{d_k}$。这是因为若各项独立、$\mathbb{E}(q_{i})=\mathbb{E}(k_{i})=0$且$\mathrm{Var}(q_{i})=\mathrm{Var}(k_{i})=1$（通常在 Norm 层都会这样归一化），则$$\mathrm{Var}(\vec{q}\cdot \vec{k})=\sum_{i=1}^{d_{k}}\mathrm{Var}(q_{i}k_{i})=\sum_{i=1}^{d_{k}}\mathrm{Var}(q_{i})\mathrm{Var}(k_{i})=d_{k}$$这时标准差为 $\sqrt{d_k}$。为了防止分数随维数增大而过度拉开的现象，这一步缩放也相当于是在做归一化，使它标准差变为 1。
3. **归一化。** 对每个 Query 所能读取的 Key 做 Softmax。每行各自归一化，行和为 1。
4. **加权读取。** 按图中给出的示意权重，输出为 $h=0.10v_I+0.20v_{\rm love}+0.45v_{\rm deep}+0.25v_{\rm learning}$。一个查询由此生成一行新的向量。

![[self-attention-learning-example-hd.png]]
## 自注意力与交叉注意力
在 Encoder 和 Decoder 的第一个注意力中使用的都叫做*自注意力*（Self-Attention）。
所谓“自”，指的就是计算时采用的 QKV 矩阵都来自于同一个输入矩阵$$Q=XW_Q,\quad K=XW_K,\quad V=XW_V.$$
而在 Decoder 的第二个注意力中使用的注意力则是*互注意力*（Cross-Attention）。
这是因为此时使用的 QKV 矩阵的来源不相同，Decoder 的第二个注意力中，KV 矩阵来自于 Encoder 的输出$X_{E}$，Q 矩阵则来自 Decoder 的第一个注意力输出 $H_{D}$，即$$Q=H_{D}W_Q,\quad K=X_{E}W_K,\quad V=X_{E}W_V.$$为什么要这样安排后续讲 Decoder 架构的时候会提。
## 掩码自注意力
掩码自注意力相比普通的自注意力就是增添了一个掩码矩阵$M$，即$$\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(  \frac{QK^T +M}{\sqrt{ d_{k} }}   \right)$$具体来说，$M$矩阵是一个上三角全部为负无穷的方阵，维度是句子长度（以之前的例子$Q,K \in \mathbb{R}^{4\times d_{k}},M \in \mathbb{R}^{4\times {4}}$）。![[Pasted image 20261212173733.png]]
为什么 Decoder 需要加这层掩码？因为训练时，在 Teacher Forcing 下，Decoder 得到的直接是完整的句子，若是模型提前就知道了下一个句子是什么，那训练其实是毫无意义的。
在训练翻译“I love deep ”的时候，Decoder是将 Teacher 序列`<BOS>我 喜欢 深度 学习`经过投影和因果掩码，得到$qk^T$意义上的`<BOS>`、`<BOS>我`、`<BOS>我喜欢`、`<BOS>我爱你`评分矩阵。
这些评分经过同一个系统（共享同一批参数）得到 4 个预测字，然后再和`我`、`喜欢`、`深度`、`学习`、`<EOS>`计算出 5 个交叉熵损失，然后再将 5 个损失做平均得到最终的损失。
之所以可以这样并行训练，是因为**因果系统并非必然是递推系统**。非递归的因果系统例如$$y[n]=x[n]+x[n-1]$$在知道$x[0],x[1],x[2],x[3]$的情况下是可以同时计算$y[1],y[2],y[3],y[4]$的。
![[Pasted image 20261212172448.png]]
而在推理阶段，因为没有 Teacher 提供标准答案了，只能将上一次自己输出的序列当做这一轮的输入，这就是所谓*自回归*。
![[transformer-autoregressive-decoding-hd.png]]
## KV Cache
KV Cache 指的是：在自回归推理过程中，历史 Token 的 K 和 V 会被后续 Token 反复使用，因此可以通过缓存 KV 矩阵的信息来节省运算量。
![[transformer-kv-cache-comparison-hd.png]]
可以被复用的 KV 矩阵包含：
- **掩码自注意力。** 在固定推理参数、相同前缀及因果可见范围下，追加一个词不会改写前面位置的状态。各层把新位置的 Key、Value 追加到缓存，生成一步只需算新增位置的投影。读取的历史长度仍在增长，缓存也占用随序列增长的显存。
- **交叉注意力。** 同一源句只需编码一次。每层可以预先将编码结果投影为本层的 Key 和 Value，后续解码反复读取。不同层有各自的投影参数。

以翻译「I love deep learning」为例，假设 Decoder 正在逐步生成：$$ [\text{BOS},\text{我},\text{喜欢},\text{深度},\text{学习}]$$
我们关注在 Decoder 内交叉注意力中发生的事：在自回归推理过程中，随着序列增长，注意力评分矩阵也会不断扩大。
1. 输入 `<BOS>`，预测「我」：$$S^{(1)}=\frac{1}{\sqrt{ d_{k} }} \begin{pmatrix} q_1k_1^\mathsf T \end{pmatrix}$$
2. 输入 `<BOS> 我`，预测「喜欢」：$$S^{(2)}=\frac{1}{\sqrt{ d_{k} }} \begin{pmatrix} q_1k_1^\mathsf T&-\infty\\ q_2k_1^\mathsf T&q_2k_2^\mathsf T \end{pmatrix}$$
3. 输入 `<BOS> 我 喜欢`，预测「深度」：$$S^{(3)}=\frac{1}{\sqrt{ d_{k} }} \begin{pmatrix} q_1k_1^\mathsf T&-\infty&-\infty\\ q_2k_1^\mathsf T&q_2k_2^\mathsf T&-\infty\\ q_3k_1^\mathsf T&q_3k_2^\mathsf T&q_3k_3^\mathsf T \end{pmatrix}$$

可以发现，每增加一个 Token，原来矩阵中的有效评分都不会发生变化，只会新增一行有效评分。
因为因果掩码禁止历史 Token 访问未来 Token，所以历史位置的输出也不会因为新 Token 的加入而改变，所以**实际上只需要计算最后一行**。
以第 4 步为例，真正需要计算的只有：$$ \mathbf s_4= \frac{q_5 \begin{bmatrix} k_1^\mathsf T& k_2^\mathsf T& k_3^\mathsf T& k_4^\mathsf T \end{bmatrix}} {\sqrt{d_k}}$$随后再聚合 V$$\mathbf{a}_{4}=\mathrm{softmax}(\mathbf{s}_{4}),\quad z_4= \sum_{j=1}^{4}a_{4j}v_j $$观察上面两个公式就能看出，**当前 Token 生成时需要向所有历史 Token 的 K 和 V，但不需要历史 Q。**
因此若将历史 KV 储存起来：$$ z_t= \operatorname{Softmax} \left( \frac{q_tK_{\mathrm{cache}}^\mathsf T}{\sqrt{d_k}} \right) V_{\mathrm{cache}} $$就能节省大量运算，这是一种用空间换时间的策略。
无 KV Cache 时，生成$N$个 Token 的累计注意力复杂度为$O(n^3)$，而有了 KV Cache，会降到$O(N^2)$。
## 多头注意力
![[多头注意力.png]]
在原版 Transformer 中，实际上使用的并不是单个注意力，而是*多头注意力*（Multi-Head Attention）。所谓多头指的就是同一套输入矩阵，会经过 8 次投影为相互独立的 QKV 矩阵。
假设词嵌入的维度是$d_{\text{model}}=512$，输入的语句有 4 个 Token，经过词嵌入以后，输入矩阵即是$X \in \mathbb{R}^{4 \times 512}$。在形成多头注意力前，会把输入矩阵拆成$h=8$份，每一份为$X_{i} \in \mathbb{R}^{4 \times 64}$，然后经过$h=8$个不同的线性变换，得到$Q_{i},K_{i},V_{i} \in \mathbb{R}^{4 \times 64}$，计算每一个$Q_{i},K_{i},V_{i}$的注意力，这被称作一个头
$$\mathrm{head}_{i}=\mathrm{Attention}(Q_{i},K_{i},V_{i})$$
各个头的形状为$\text{head}_{i} \in \mathbb{R}^{4 \times 64}$。这每一个头都会捕捉词与词之间不同的相互关系，比如一个头可能专注于捕捉语法关系，另一个头可能专注于捕捉指代关系。就类似于[[卷积神经网络]]里对不同特征图的提取过程。
为了使得输出与输入一样都是$\mathbb{R}^{4 \times 512}$，就需要将这些头拼接起来$$\mathrm{MultiHead}(Q,K,V)=\mathrm{Concat}(\mathrm{head}_{1},\dots,\mathrm{head}_{h})W^O$$单纯拼起来仍然衔接的不够自然，所以再添加了一个可学习的输出映射$W_{O} \in \mathbb{R}^{512 \times 512}$，将各个特征更加平滑地融合在一起，最终输出$O \in \mathbb{R}^{4 \times 512}$。
![[transformer-multi-head-attention-hd.png]]
# 位置编码
自然语言存在位置信息。“狗咬人”和”人咬狗“的词嵌入信息相似，但仅仅是因为顺序的不同就导致语义大相径庭。
在 RNN 中，因为网络串行计算的过程天然包含着先后关系的位置信息。
而 Transformer 的 Self-Attention 机制存在一个根本缺陷：它天然是置换不变的。如果将输入序列中单词的顺序打乱，Self-Attention 层计算出的输出在内容上不会有任何变化（只是顺序也随之打乱）。因为 Attention 的计算是集合操作，它对输入元素的顺序不敏感。
模型必须知道单词的位置信息才能理解语言的语义和语法结构。因此必须手动将单词在序列中的位置信息注入到模型中，这就需要*位置编码*（Positional Encoding）。
## 三角编码
在原版 Transformer 中，位置编码的方式是直接加和：$$\text{Input}=\text{TokenEmbedding}+\text{PositionalEncoding}$$
为什么使用的是加和而不是拼接？这是因为若采用拼接，会另外多出一些维度，导致后面的 QKV 维度也会发生变化，造成很麻烦的情况。
同时，这样的加和同时暗示了一种归纳偏置，即认为相信词信息和位置信息是同等重要、可以线性叠加的，并且存在于同一个语义空间中。如果采用拼接，则暗示它们是两种截然不同的、需要独立处理的信息。
位置编码应该如何取？最简单的想法就是按照序列顺序依次填上 1,2,3,...。这样的问题非常明显，因为它是无界的，很有可能到后面位置编码的信号因为太大会把原有的词向量信号给淹没。
我们希望位置编码能实现各分量有界、提供多种变化速度，并让点积能直接利用位置差。原版 Transformer 使用的是一种*三角编码*。
对于序列中处于位置 $\text{pos}$ 的单词，其位置编码是一个 $d_{\text{model}}$ 维的向量（与词嵌入的维度相同）。这个向量第 $i$ 个维度的值计算公式如下（$0\leq i < d_{\text{{model}}}/2$）：$$\text{PE}_{(\text{pos},2i)}=\sin\left( \frac{\text{pos}}{10000^{2i/d_{\text{model}}}} \right)$$
$$\text{PE}_{(\text{pos},2i)}=\cos\left( \frac{\text{pos}}{10000^{2i/d_{\text{model}}}} \right)$$
即，位置编码向量的偶数维度（0, 2, 4, ...）使用正弦函数，奇数维度（1, 3, 5, ...）使用余弦函数。每个维度对应一个不同频率的正弦/余弦曲线。随着维度索引 $i$ 的增大，频率在几何地减小。
下面的图展示了$d_{\text{model}}=8,\text{pos}=3$的情况。
![[positional-encoding-light 1.png]]
这相当于是一个不同频率的波形，它可以表示高频或低频的信号。比如说低维代表“词语间的临近”，高维代表“句子间的临近”。
使用三角函数编码还有个好处是：对于任意固定的偏移量 $k$，位置 $pos + k$ 的位置编码可以表示为位置 $pos$ 的位置编码的线性函数。
$$
    \begin{bmatrix}
    \text{PE}_{(\text{pos}+k, 2i)} \\
    \text{PE}_{(\text{pos}+k, 2i+1)}
    \end{bmatrix}
    =
    \begin{bmatrix}
    \cos(k \cdot \omega_i) & \sin(k \cdot \omega_i) \\
    -\sin(k \cdot \omega_i) & \cos(k \cdot \omega_i)
    \end{bmatrix}
    \cdot
    \begin{bmatrix}
    \text{PE}_{(\text{pos}, 2i)} \\
    \text{PE}_{(\text{pos}, 2i+1)}
    \end{bmatrix}
    $$

这是一个不依赖于 $pos$ 的线性变换矩阵，模型可以学会这个变换，从而轻松理解“偏移 $k$”这个概念。
## RoPE 编码
原版 Transformer 的位置编码方式被称为*绝对位置编码*（Absolute Position Embedding），它是直接与位置向量与词向量相加。$$q_{i}=W_{Q}(x_{i}+p_{i}),\quad k_{j}=W_{K}(x_{j}+p_{j})$$展开注意力评分$$\begin{align}q_{i}^{T}k_{j}&=x_{i}^TW_{Q}^TW_{K}x_{j}&内容与内容 \\
&+x_{i}^TW_{Q}^TW_{K}p_{j}&内容与位置 \\
&+p_{i}^TW_{Q}^TW_{K}x_{j}&位置与内容 \\
&+p_{i}^TW_{Q}^TW_{K}p_{j}&位置与位置
\end{align}$$这种结构允许网络学习位置关系，但没有从数学结构上保证位置因素仅依赖于相对距离 $i-j$。
然而，**在语言中，真正有意义的并不是词语绝对的位置，而是词语之间相对的位置**。
还有一些研究直接在注意力评分中引入相对位置，这被称为*相对位置编码*（Relative Position Embedding），例如：$$s_{ij} =  q_i^ T k_j + q_i^T r_{i-j}$$这种方式具有更加明确的相对位置含义，但某些实现需要针对每一对 Token 单独引入位置项，难以兼容线性注意力的计算结构。

| 方法        | 代表模型或研究     | 基本思想        |
| --------- | ----------- | ----------- |
| 固定绝对位置编码  | Transformer | 正弦、余弦位置向量   |
| 可学习绝对位置编码 | BERT、GPT    | 学习位置嵌入表     |
| 相对位置编码    | Shaw 等      | 引入相对位置向量    |
| 相对位置偏置    | T5          | 根据相对距离修改评分  |
| 旋转位置编码    | RoFormer    | 旋转 Q、K 特征向量 |
2021 年，苏剑林团队在[RoFormer 论文](https://arxiv.org/abs/2104.09864)中提出了*RoPE*（Rotary Position Embedding，旋转位置编码），当代的许多大模型使用的位置编码都已经是这个了。
作者希望找到两个函数$$q_{i}=f_{q}(x_{i},i),\quad k_{j}=f_{k}(x_{j},j)$$使得它们的内积满足$$\langle q_{i},k_{j} \rangle=g(x_{i},x_{j},i-j) $$
以二维向量为例，旋转矩阵刚好可以满足这样的要求$$R_{i}=\begin{pmatrix}
\cos i\theta & -\sin i\theta \\
\sin i\theta & \cos i\theta
\end{pmatrix}$$于是$$(R_{i}q_{i})^T(R_{j}k_{j})=q_{i}^TR_{i-j}k_{j}$$对于高维空间（必须是偶数维空间）来说，拥有正交性的旋转矩阵即是分块对角矩阵：
$$
 R_i= \begin{pmatrix} R(i\theta_0)&0&\cdots&0\\ 0&R(i\theta_1)&\cdots&0\\ \vdots&\vdots&\ddots&\vdots\\ 0&0&\cdots&R(i\theta_{d/2-1}) \end{pmatrix}$$

在自然语言中，相对位置往往比绝对位置更具有语义价值。RoPE 编码天然地可以表达相对位置，三角编码虽然也具有这种性质，但 RoPE 使得内容关系与位置关系之间的分离变得更加地直观。
此外，RoPE 不改变向量模长，模型将更容易学习位置特征。
# 编码器结构
接下来从整体来观察 Transformer 架构。
## 词嵌入与位置编码
![[embedding-position-hd.png]]
每个 token 经词嵌入和位置编码得到一行向量，叠在一起就是
$$
X^{(0)}=E+P\in\mathbb R^{N\times d_{\rm model}} .
$$
以原论文基础模型为例，$d_{\rm model}=512$，上图对应 $11\times512$。
若一次处理 $B$ 个样本，按批维在前记录为 $(B,N,512)$。位置编码在相同位置上可跨样本广播。
## 多头注意力
![[multi-head-self-attention-hd.png]]
观察`it`开始时它带有自身词义和位置。自注意力根据`it`的查询从 `animal`、`was`、`tired` 等位置读取内容，经过分头计算、拼接和投影后仍回到原来的行，各个信息来源就混合在一起了。
## 残差连接和归一化
![[transformer-add-norm-hd.png]]
多头注意力后经过残差和归一化，使得训练更稳定。见[[残差网络]]、[[参数初始归一正则化]]。
## FFN 先升维再降维
![[position-wise-ffn-hd.png]]
先通过升维让模型学习到更多的特征，然后再降维把形状变回来不让参数过度膨胀。
以行向量为例，$W_1$ 为 $512\times2048$，$W_2$ 为 $2048\times512$。第一层为特征组合提供更宽的中间空间，激活函数引入非线性，第二层投回残差相加所需的宽度。若两次线性变换之间省去非线性，它们可以合并成一个仿射变换。
## 编码器堆叠
实际编码器往往是多层堆叠的，为了提取更深层的特征。
![[encoder-layers-cross-attention-hd.png]]
# 解码器结构
解码器在训练阶段是在 Teacher Forcing 下并行训练的。
![[decoder-prefix-growth-hd.png]]
## 掩码多头注意力
![[decoder-masked-attention-hd.png]]掩码自注意力先整理目标前缀
## 交叉注意力
![[cross-attention-hd.png]]
交叉注意力中，Encoder 提供 KV，Decoder 提供 Q。
## 解码器的堆叠
实际的解码器往往是多层堆叠，为了提取更深层的特征。
![[decoder-layers-encoder-reuse-hd.png]]
## 隐藏表示到词
![[decoder-logits-hd.png]]
设末层输出为 $X_D$，词表大小为 $|\mathcal V|$，则

$$
Z_{\rm vocab}=X_DW_{\rm vocab}+b,\quad
W_{\rm vocab}\in\mathbb R^{d_{\rm model}\times|\mathcal V|}.
$$

从 $T\times d_{\rm model}$ 得到 $T\times|\mathcal V|$ 的 logits，每一行的每一列都对应一个候选 token。图中只列出最后一行得分较高的候选，例如「累」「疲惫」「困」「劳累」「饿」。这一行向量经过词表 Softmax 得到下一个 token 的分布，选择策略才决定把哪个词接回前缀。
## Temperature、Top-P、Top-K
在得到最终输出的词之前，词的筛选策略也会有影响。
**温度控制分布的集中程度**。假设两个词的分数相差 1，$\tau=1$ 时概率比约为 2.72，$\tau=0.5$ 时约为 7.39。可见**降低温度会拉大概率差距，升高温度使候选更接近**。
正温度保持排序，所以在贪心策略时结果是相同。
实现中温度为 0 常表示直接贪心选择，计算时应跳过除零。
![[decoder-sampling-hd.png]]
除了贪心以外，还有两种选词策略。

| 方法             | 怎样选词                |
| -------------- | ------------------- |
| 贪心             | 直接选中概率最大的           |
| Top-K，$K=3$    | 选择概率大小排名前$K$名中随机一个  |
| Top-P，$p=0.85$ | 选择顺序累计概率达到阈值的词中随机一个 |
## 批次训练的填充问题

# 核心图景：位置之间交流，再逐位置加工

Transformer 块的两个主要工作是：**注意力让不同位置交换信息，前馈网络对每个位置的表示做非线性加工**。残差连接保留原有表示，归一化组织信号尺度，位置机制补充顺序信息。

整条数据路线可以记为：词元编号 → 嵌入与位置 → 多个计算块 → 任务输出头。它仍然是通过损失与梯度训练的网络，不是仅靠一个注意力公式就自动工作的系统。

# 问题域与提出背景

机器翻译等任务既要处理长距离关系，也要有效利用并行计算。RNN／LSTM 按时间递推，同一序列的下一状态要等上一状态；早期注意力缓解了固定摘要瓶颈，但循环计算仍然存在。

2017年的[Attention Is All You Need](https://arxiv.org/abs/1706.03762)用注意力组织序列交互，提出编码器—解码器 Transformer。它改变了位置之间传递信息的方式。前馈网络、残差和归一化等组件也共同参与工作。

后来仅编码器、仅解码器等结构分别服务于理解、表征与生成。原始翻译架构和生成式语言模型采用的结构，需要明确区分。

# 嵌入之后，为什么还需要位置

词元编号查表得到$d$维向量。将$T$个位置按行堆叠，得到$T\times d$矩阵。只依赖内容的注意力不会自动知道“谁先谁后”，而语序往往影响含义。

原始正弦位置编码为

$$
\operatorname{PE}(p,2i)=\sin\left(p/10000^{2i/d}\right),\quad
\operatorname{PE}(p,2i+1)=\cos\left(p/10000^{2i/d}\right).
$$

$p$是位置，$i$编号一对正弦／余弦分量。不同频率描述不同尺度的位置变化。例如首对分量在位置0为$[0,1]$，位置1约为$[0.841,0.540]$。

原始模型将缩放后的词嵌入与位置向量相加。相加保持隐藏维度固定，是需要模型在训练中利用的一种融合安排；不能据此保证任意两类向量都能被唯一分离。

学习式位置嵌入直接训练位置表；RoPE 对查询和键作与位置有关的旋转。后者并不等于在输入端简单相加。下方微型项目使用学习式位置表，属于具体变体。

# 用一次形状追踪看懂多头注意力

先在每个头里用三组可训练矩阵投影输入：$Q=XW_Q$、$K=XW_K$、$V=XW_V$。Q 表示每个位置用来寻找信息的查询，K 表示供匹配的线索，V 表示匹配后实际汇入的内容。自注意力的三者来自同一个输入表示，但投影参数通常不同。

一个头的计算是

$$
H=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}+M\right)V.
$$

$d_k$是查询／键的维数，$M$是可选掩码，Softmax 沿每个查询对应的候选位置归一化。先得到位置间的权重，再对内容向量加权求和；具体手算见[[注意力机制]]。

假设序列有4个词元，隐藏维度8，使用2个头，每头查询／键／值维度均为4，暂时省略批次维：

| 步骤 | 形状变化 |
|---|---|
| 输入表示 | $4\times8$ |
| 每头投影 Q/K/V | 各为$4\times4$ |
| 每头计算$QK^T$ | $4\times4$的位置关系矩阵 |
| 行 Softmax 后乘 V | 每头输出$4\times4$ |
| 拼接两个头 | $4\times8$ |
| 输出投影 | 仍为$4\times8$ |

注意力矩阵的两条轴都对应序列位置，不能把它与8维隐藏特征混为一谈。保留多个头，使网络可以在多种投影下组织关系。

# 前馈网络为什么放在注意力后面

注意力已经汇入其他位置的信息，还需要对每个位置的新内容做特征组合。常见前馈形式为

$$
\operatorname{FFN}(x)=\phi(xW_1+b_1)W_2+b_2.
$$

例如隐藏维度8、中间维度32：先8→32，经过 ReLU／GELU 等非线性，再32→8。每个位置独立执行同一组权重，因此它负责位置内的非线性变换，位置间的交流主要由注意力承担。

升维提供更多可训练的组合容量，不保证仅因处于高维就更容易学好。降回8维还使输出可以与原输入相加。

# 残差与归一化怎样拼成一个块

忽略 Dropout 等细节，原始典型 Post-LN 写成

$$
U=\operatorname{LN}(X+\operatorname{MHA}(X)),\quad
Y=\operatorname{LN}(U+\operatorname{FFN}(U)).
$$

常见 Pre-LN 形式则为

$$
U=X+\operatorname{MHA}(\operatorname{LN}(X)),\quad
Y=U+\operatorname{FFN}(\operatorname{LN}(U)).
$$

两者都包含残差相加，但归一化位置不同，优化行为也可能不同。LayerNorm 在典型文本块中对每个位置的隐藏特征维计算统计；具体作用见[[神经网络优化与泛化]]。

下方例程采用 Pre-LN。对照公式时，应先定位子层前后的归一化与相加位置，而不能只根据模块名称推定顺序。

# 三种架构怎样对应任务

| 架构      | 可见信息与计算                | 常见用途          |
| ------- | ---------------------- | ------------- |
| 仅编码器    | 输入内可双向交流               | 分类、上下文表示、检索编码 |
| 仅解码器    | 因果自注意力，只看当前及过去         | 下一词元生成        |
| 编码器—解码器 | 编码器处理源输入，解码器因果生成并查询源表示 | 翻译、摘要等条件生成    |

交叉注意力中，查询来自解码器当前表示，键和值来自编码器输出。源长和目标长可以不同，注意力矩阵形状相应为“目标位置数×源位置数”。各层通常拥有自己的可训练投影。

# 为什么训练能并行，生成仍常逐步进行

训练时，完整参考序列已经给出。把输入与目标错开一位，再加因果掩码，可以一次计算所有位置的下一词元损失。并行的是**已知输入位置的计算**，掩码仍限制了每个位置的信息。

生成时，新的词元还没有产生，需要先选出下一个，再追加到前缀。KV cache 保存各层过去位置的键和值，减少反复计算，但不会把尚未生成的未来变成已知。

# 长距离交互的收益与代价

单层注意力允许两个远位置直接建立联系，减少了像 RNN 那样沿很多步传递的路径。普通密集注意力同时需要两两打分，其核心计算随$T^2d$增长，分数矩阵规模随$T^2$增长；投影和前馈也有额外成本。

更长窗口、较短交互路径或更大模型，都不自动保证事实性、推理可靠性和无限记忆。训练目标、数据与位置处理仍然重要。

下方项目用形状与因果性断言核对结构，并完成一次下一词元反向传播。完整的微型训练与生成流程见[[大语言模型的训练与生成]]。

# 可复原例程

实现一个带学习式位置嵌入的 Pre-LN 因果 Transformer 块。检查多头权重形状、未来掩码、前缀不变性，并完成一次下一词元损失的反向传播。

## 项目目录

```text
Transformer-demo/
├── runtime.py  # 统一处理项目路径、随机种子、CPU线程与计算设备
├── model.py  # 实现带学习式位置嵌入和 Pre-LN 残差块的微型因果 Transformer
├── main.py  # 检查 Transformer 的形状、因果前缀与一次下一词元训练更新
└── outputs/  # 运行时自动生成，无须手工创建
```

## 环境与文件

先按[[机器学习与人工智能#统一运行环境|统一运行环境]]建立 `ml-ai-notes` 环境。以下每个代码块均为所标文件的完整内容，文件名和大小写应与目录一致。

### `runtime.py`

```python
"""统一处理项目路径、随机种子、CPU线程与计算设备。"""

# 标准库
from pathlib import Path
import argparse
import random

# 第三方库（由统一环境提供）
import numpy as np
import torch

# 1. 路径统一从 runtime.py 所在目录出发，复制项目后无须改绝对路径。
ROOT = Path(__file__).resolve().parent

# outputs/ 存放本项目的图像、指标与模型权重；不存在时自动创建。
OUT = ROOT / "outputs"
OUT.mkdir(exist_ok=True)


def setup():
    """初始化运行环境并返回 torch.device。

    命令行参数只有 --cpu；ROOT、OUT 是导入时建立的项目路径。
    """

    # 2. 读取命令行选项：--cpu 允许在有显卡的机器上仍强制使用 CPU。
    parser = argparse.ArgumentParser()
    parser.add_argument("--cpu", action="store_true")
    args = parser.parse_args()

    # 3. 固定 Python、NumPy 和 PyTorch 的随机种子；跨设备仍不保证逐位相同。
    random.seed(7)
    np.random.seed(7)
    torch.manual_seed(7)

    # 小型教学网络限制 CPU 线程数，避免线程调度开销过大。
    torch.set_num_threads(2)

    # 4. 仅当 CUDA 可用且没有指定 --cpu 时使用 GPU；调用方负责移动模型和数据。
    device = torch.device(
        "cuda" if torch.cuda.is_available() and not args.cpu else "cpu"
    )
    print("device:", device)

    # 返回 torch.device；各入口脚本共用相同的设备选择规则。
    return device
```

### `model.py`

```python
"""实现带学习式位置嵌入和 Pre-LN 残差块的微型因果 Transformer。"""

# 第三方库（由统一环境提供）
import torch
from torch import nn


class TinyTransformer(nn.Module):
    """实现带学习式位置嵌入和 Pre-LN 残差块的微型因果 Transformer。"""

    def __init__(self, vocab=16, dim=32, heads=4, max_length=32):
        """vocab 为词表大小；dim 为隐藏维度；heads 为头数；max_length 限制位置表长度。"""

        super().__init__()

        # 1. 词元编号映射为 dim 维向量；位置表具有相同维度，可以逐元素相加。
        self.token = nn.Embedding(vocab, dim)
        self.position = nn.Embedding(max_length, dim)

        # 2. 两个 LayerNorm 分别位于注意力和前馈子层之前，即 Pre-LN。
        self.norm1, self.norm2 = nn.LayerNorm(dim), nn.LayerNorm(dim)

        # 多头自注意力内部完成 Q/K/V 投影；dim 必须能被 heads 整除。
        self.attn = nn.MultiheadAttention(dim, heads, dropout=0, batch_first=True)

        # 前馈网络逐位置共享：dim → 64 → dim，以便与残差相加。
        self.ffn = nn.Sequential(
            nn.Linear(dim, 64),
            nn.GELU(),
            nn.Linear(64, dim),
        )

        # 3. 最后归一化并投影到词表，为每个位置产生下一词元 logits。
        self.final_norm = nn.LayerNorm(dim)
        self.head = nn.Linear(dim, vocab)

    def forward(self, ids):
        """输入整数编号 (B, T)，返回每位置词表 logits 与各头注意力权重。"""

        # 输入 ids 为 (B, T)；位置索引按序列长度创建，不在批次之间分别学习。
        length = ids.shape[1]

        # 词元和位置向量广播相加，得到 (B, T, dim)。
        x = self.token(ids) + self.position(torch.arange(length, device=ids.device))

        # 布尔上三角屏蔽未来；此处 True 的含义是该位置禁止被关注。
        mask = torch.ones(length, length, device=ids.device, dtype=torch.bool).triu(1)

        # 4. 先归一化，再用同一序列构造 Q、K、V。
        normalized = self.norm1(x)

        # 保留各个头的权重，形状 (B, heads, T, T)，便于可视化或掩码检查。
        mixed, weights = self.attn(
            normalized,
            normalized,
            normalized,
            attn_mask=mask,
            need_weights=True,
            average_attn_weights=False,
        )

        # 第一条残差连接：注意力只提供对原表示的增量。
        x = x + mixed

        # 第二条残差连接：前馈变换仍保持隐藏维度不变。
        x = x + self.ffn(self.norm2(x))

        # 最终返回 (B, T, vocab) logits 和全部头的注意力矩阵。
        return self.head(self.final_norm(x)), weights
```

### `main.py`

```python
"""检查 Transformer 的形状、因果前缀与一次下一词元训练更新。"""

# 标准库
import json

# 第三方库（由统一环境提供）
import torch
from torch import nn

# 本项目模块
from model import TinyTransformer
from runtime import setup, OUT


def main():
    """检查 Transformer 的形状、因果前缀与一次下一词元训练更新。

    按分段注释依次准备数据、执行计算并保存结果。
    """

    # 1. 初始化模型，词表默认包含16个词元编号。
    device = setup()
    model = TinyTransformer().to(device)

    # 2. 构造两个长度6的序列，形状 (2, 6)，元素必须是合法词元编号。
    ids = torch.tensor([[1, 2, 3, 4, 5, 6], [2, 4, 6, 8, 10, 12]], device=device)

    # 复制序列后只修改第4、5号位置，前4个词元保持不变。
    changed = ids.clone()
    changed[:, 4:] = 15

    # 切换到评价模式；若含 Dropout／BatchNorm，其行为随之切换。
    model.eval()

    # 不记录这一段的求导图；适用于评价、参数初始化或手动更新。
    with torch.no_grad():
        # 3. 先在评价模式检查：改变未来词元不能影响前4个位置的 logits。
        before, weights = model(ids)
        after, _ = model(changed)

    # 前缀输出最大差异应在浮点容差内；不检查已经被修改的位置。
    difference = (before[:, :4] - after[:, :4]).abs().max().item()
    assert difference < 1e-5

    # 检查每个头的严格上三角权重都为零，直接验证掩码方向。
    assert (
        weights[..., torch.ones(6, 6, dtype=torch.bool, device=device).triu(1)]
        .abs()
        .max()
        .item()
        < 1e-6
    )

    # 4. 切回训练模式，进行一次真实的梯度更新。
    model.train()
    optimizer = torch.optim.Adam(model.parameters(), lr=0.001)

    # 清除上一轮梯度；PyTorch 的 backward 默认会累加到 .grad。
    optimizer.zero_grad()

    # 输入取前5个词元，目标取后5个词元，形成相差一个位置的预测任务。
    logits, _ = model(ids[:, :-1])

    # 将批次和时间维合并为样本维，交叉熵仍以16类词表 logits 为输入。
    loss = nn.functional.cross_entropy(logits.reshape(-1, 16), ids[:, 1:].reshape(-1))

    # 沿计算图计算参数梯度；此时参数数值尚未更新。
    loss.backward()

    # 优化器根据当前梯度真正更新可训练参数。
    optimizer.step()

    # 5. 保存形状、前缀差异、单步损失及权重；一次更新不表示已经学会序列规律。
    report = {
        "logits_shape": list(before.shape),
        "attention_shape": list(weights.shape),
        "prefix_difference": difference,
        "one_step_loss": loss.item(),
    }
    print(report)
    (OUT / "metrics.json").write_text(json.dumps(report, indent=2), encoding="utf-8")
    torch.save(model.state_dict(), OUT / "transformer.pt")


if __name__ == "__main__":
    main()
```

## 运行步骤

在 VS Code 中打开项目根目录，选择 `ml-ai-notes` 的 Python 解释器，再在终端执行：

```powershell
# 先激活环境，让下面的 python 使用指定解释器和依赖。
conda activate ml-ai-notes

# 从项目根目录执行主入口，结果将写入本项目的 outputs/。
python main.py
```

所有相对输出路径均以代码所在目录为基准；运行生成的文件位于 `outputs/`。

## 结果与解释

logits 形状应为 `(2, 6, 16)`，四头注意力权重为 `(2, 4, 6, 6)`，前缀差异应接近0。一次反向传播仅验证结构与损失连接正确，不表示模型已经掌握序列规律。完整微型语言模型训练见下一篇。

## 实测记录

2026-10-25，在[[机器学习与人工智能#统一运行环境|统一运行环境]]中从上述代码块还原项目进行验证。数值与生成结果会受硬件和随机过程影响，不能要求逐位一致。

| 入口 | CPU | CUDA |
|---|---|---|
| `main.py` | 运行通过（12.1秒） | 运行通过（12.0秒） |

CPU 运行的主要观测：logits 形状 [2, 6, 16]，注意力权重形状 [2, 4, 6, 6]；前缀差异 0，下一词元损失完成反向传播。

## 小实验

- 修改头数为2或8，检查形状；隐藏维度必须能被头数整除。
- 移除位置嵌入，比较模型对顺序的表达。
- 将 Pre-LN 改为 Post-LN，逐行对照公式。

# 关联阅读

- [[注意力机制]]
- [[残差网络]]
- [[大语言模型的训练与生成]]

# 参考资料

- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [PyTorch：MultiheadAttention](https://pytorch.org/docs/2.2/generated/torch.nn.MultiheadAttention.html)
- [RoFormer：旋转位置编码](https://arxiv.org/abs/2104.09864)
