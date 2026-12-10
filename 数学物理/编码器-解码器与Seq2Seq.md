
# 编码器-解码器
## 翻译任务和单 RNN 的局限
在[[循环神经网络#RNN 与语言任务]]中我们已经谈过，仅仅靠单个 RNN，文本分类、词性标注、生成下一词这三类语言任务已经是可以实现了的。
但是翻译问题与前三类任务都不相同。
1. 翻译的原句可能和译句的**语序**完全不相同。
2. 翻译的原句可能和译句的**长度**完全不相同。

翻译中的输出可能对应原文另一位置，也可能结合多个词。源语言词数、目标语言词数和分词粒度都能改变。
![[sequence-labeling-vs-seq2seq-translation-hd.png]]
早期的统计机器翻译（Statistical Machine Translation，SMT）靠的只是依次阅读各个词的含义，然后通过统计数据判断这个词与词表中哪个词意义最相近，然后直接替换，但是语序之类的问题都没有去纠正。
例如 [Chiang（2007，§1）](https://aclanthology.org/J07-2003.pdf#page=2)讨论的这句话：
```
原句：   澳 洲  是  与     北 韩      有    邦 交     的  少数   国家    之一  。
翻译：Australia is with North Korea have dipl.res. that few countries one of
```
不过至少在 2000 年代初，短语级统计机器翻译就已经能切分、翻译和重排短语，并用目标语言模型等给候选译文打分。[Koehn 等（2003，§2.1）](https://aclanthology.org/N03-1017.pdf#page=2)的模型就包含短语换序。遇到跨短语的修饰关系时，局部语序可以排得很顺，整句结构仍可能出错。
```
翻译：Australia has dipl. rels. with North Korea is one of the few countries.
```
虽然已经把「与朝鲜有外交关系」和「是少数国家之一」各自排成较自然的英语，但没把前一块放到 `countries` 后面作定语从句。Chiang 用这个例子说明，层次短语规则可以让一个短语包含子短语，从而处理这种跨短语换序。
读者还需要自行理解，才能知道`one of the few countries`指的是`Australia`。
因此，翻译需要处理整个输入序列与输出序列之间的对应：译文可以改变片段的位置和长度。这就不能靠`Seq to Word`这样的模式实现了，必须要有`Seq to Seq`。
## 编码器-解码器
2014 年，Bengio 等人提出用 RNN Encoder–Decoder 尝试将 SMT 的那种对应关系直接交给神经网络学习，这篇论文也是 GRU 所提出的地方。[原论文](https://aclanthology.org/D14-1179/)
他们设置了两个 GRU：
1. GRU 1（作为编码器）：读完源语言短语，将其压缩成一个固定维度向量。
2. GRU 2（作为解码器）：根据这个向量，逐步生成目标语言短语。

前一个GRU负责编码，后一个GRU负责解码，这就是 RNN Encoder-Decoder。它给短语对计算一个分数，再把分数交给原有的 SMT 系统，帮它从候选结果中选出更合适的翻译。
此时完整译文仍由SMT系统生成，Encoder-Decoder 只是其中的一个辅助打分模块。
当时谁也不知道，一个为 SMT 打分的辅助模块，后来在整个神经机器翻译时代都具有巨大作用。
## Seq2Seq
2014 年同年，来自谷歌的 Ilya Sutskever 等人沿用「先编码、再解码」的思路，把处理对象从短语扩展到了完整句子：相比 RNN Encoder–Decoder 的单层 GRU，编码器和解码器都改用 4 层 LSTM，编码器先读完整个源句，解码器再逐词生成译文——这套架构被称为序列到序列（Sequence-to-Sequence，Seq2Seq）。
为什么这里要堆叠 4 层的 LSTM？这实际上就像是堆叠 MLP 的层数一样，深度越深，模型更能够感知到深层的特征信息。下面图中展示了**横向随时间传递、纵向逐层加工**的结构。![[seq2seq-four-layer-lstm-hd.png]]
Seq2Seq 直接从双语句对中学习生成译文，将原本服务于 SMT 的辅助打分模块，推进为可以独立完成整句翻译的神经网络系统，证明了纯神经网络可以不依赖传统 SMT 独立完成机器翻译任务。
![[seq2seq-autoregressive-decoding-workflow-hd.png]]
Seq2Seq 的一次完整工作流程如下所示：
1. **编码**：读取全部输入 Token，得到最终上下文 \(c\)
2. **初始化**：用 \(c\) 初始化解码器状态 \(s_0\)
3. **起步**：接收 `<BOS>`（Begin of Sequence），预测第一个目标 Token
4. **接力**：预测结果作为下一步输入
5. **自回归**：不断重复，持续向后生成
6. **停止**：输出 `<EOS>` （End of Sequence）或达到长度上限

输入在编码器内部加工，输出在解码器内部推进——两条时间轴不必等长，也不必逐位置对齐。
```python
# 编码器：将输入序列压缩为固定维度的上下文向量
encoder_states, context = encoder(source_tokens)

# 用上下文向量初始化解码器的隐藏状态
decoder_state = init_decoder(context)

# 将当前 Token 初始化为起始符 <BOS>
token = BOS
outputs = []

# 自回归逐步生成，直到输出 <EOS> 或达到最大长度
while token != EOS and len(outputs) < max_length:
    # 解码器根据上一步 Token 和解码器隐藏状态，预测下一个 Token 的概率分布
    logits, decoder_state = decoder(token, decoder_state)

    # 解码策略：贪心（argmax）/ Beam Search / 采样等
    token = choose(logits)

    # 将生成的 Token 追加到输出序列
    outputs.append(token)
```
## Teacher-Forcing 机制
若训练始终使用模型自己的预测，第一个位置产生的错误会改变第二个位置的输入，后面的误差很快叠加，模型很难学到稳定的目标序列规律。
```
目标译文：我　喜欢　深度　学习
一路错下去：我　想　深入　反思
```

而在监督学习中，训练时我们**已经知道正确的翻译结果**——没有理由不用它。
![[seq2seq-autoregressive-error-propagation-hd.png]]

所谓Teacher-Forcing 机制指的就是，训练第$t$步时，无论模型在第$t-1$步预测了什么，都把**真实的$y_{{t-1}}$** 作为当前输入，也就是强行读入教师答案进行学习。实现上只需把目标序列整体右移一位作为解码器输入，原始目标序列作为监督标签。

```
解码器输入：<BOS>  我    喜欢  深度  学习
监督目标：  我     喜欢  深度  学习  <EOS>
```

| 解码器输入              | Label   |
| ------------------ | ------- |
| `<BOS>`            | 我       |
| `<BOS>` 我          | 喜欢      |
| `<BOS>` 我 喜欢       | 深度      |
| `<BOS>` 我 喜欢 深度    | 学习      |
| `<BOS>` 我 喜欢 深度 学习 | `<EOS>` |

每一个位置上，解码器实际学习的是**根据前面的真实 Token 预测下一个 Token**。
## 翻转句机制
早期 Seq2Seq 在输入原句的时候，其实会把原句翻转一遍再输入进来。
例如输入`I like deep learning`的时候，会依次输入`learning`、`deep`、`like`、`I`。这是因为当时的 RNN 的记忆性能即使有了门控机制，但仍然较差，所以把输入的第一个词最后输进去，输出的第一个词就能最大程度上保留对输入第一个词的记忆。
![[seq2seq-source-reversal-dependency-path-hd.png]]
