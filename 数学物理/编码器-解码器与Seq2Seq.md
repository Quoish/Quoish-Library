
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
# 迷你中英翻译模型
### 1. 数据集：反转源句，加上 BOS 与 EOS

```python
class TranslationDataset(Dataset):
    def __init__(
        self,
        pairs: list[tuple[list[str], list[str]]],
        source_vocab: Vocab,
        target_vocab: Vocab,
        reverse_source: bool = True,  # 是否反转源句（英文），默认开启
    ):
        self.pairs = pairs                # （英文分词列表，中文分词列表）的句对
        self.source_vocab = source_vocab  # 英文词表：Token <-> ID 的映射
        self.target_vocab = target_vocab  # 中文词表
        self.reverse_source = reverse_source

    def __len__(self) -> int:
        return len(self.pairs)  # 数据集大小 = 句对数量

    def __getitem__(self, index: int) -> tuple[torch.Tensor, torch.Tensor]:
        source, target = self.pairs[index]

        # 反转源句：复现早期 Seq2Seq 缩短依赖路径的做法，
        # 让英文句首（对应中文句首）离解码器更近。
        if self.reverse_source:
            source = list(reversed(source))

        # 源句只需编码成 ID 序列，不加任何特殊 Token
        source_ids = self.source_vocab.encode(source)
        # 目标句首尾分别加 <BOS> 和 <EOS>：
        # <BOS> 给解码器提供第一步输入，<EOS> 教会模型「在哪里停」
        target_ids = [
            self.target_vocab.token_to_id[BOS],
            *self.target_vocab.encode(target),
            self.target_vocab.token_to_id[EOS],
        ]
        return torch.tensor(source_ids), torch.tensor(target_ids)
```

### 2. Encoder、Decoder 与 Seq2Seq

```python
class Encoder(nn.Module):
    def __init__(self, vocab_size: int, embedding_dim: int, hidden_dim: int, pad_id: int):
        super().__init__()
        # padding_idx 让 <PAD> 的词向量恒为 0 且不参与梯度更新
        self.embedding = nn.Embedding(vocab_size, embedding_dim, padding_idx=pad_id)
        # 单层 GRU；batch_first=True 表示输入形状为 [B, S, embedding_dim]
        self.gru = nn.GRU(embedding_dim, hidden_dim, batch_first=True)

    def forward(self, source: torch.Tensor, source_lengths: torch.Tensor) -> torch.Tensor:
        # Token ID -> 词向量 -> GRU 逐步读入，outputs: [B, S, hidden_dim]
        outputs, _ = self.gru(self.embedding(source))

        # Padding 后的最后一列不一定是真实句尾，因此按真实长度取最后一个有效状态。
        # 索引 = 长度 - 1，先扩展成 gather 需要的形状 [B, 1, hidden_dim]
        last_indices = (source_lengths - 1).view(-1, 1, 1)
        last_indices = last_indices.expand(-1, 1, outputs.size(-1))
        # 沿时间维取出每个句子的最后有效状态 -> [B, hidden_dim]
        final_hidden = outputs.gather(1, last_indices).squeeze(1)
        # 加回 num_layers 维 -> [1, B, hidden_dim]，可直接作为解码器 GRU 的初始隐藏状态
        return final_hidden.unsqueeze(0)


class Decoder(nn.Module):
    def __init__(self, vocab_size: int, embedding_dim: int, hidden_dim: int, pad_id: int):
        super().__init__()
        self.embedding = nn.Embedding(vocab_size, embedding_dim, padding_idx=pad_id)
        self.gru = nn.GRU(embedding_dim, hidden_dim, batch_first=True)
        # 输出层：把每个时间步的隐藏状态映射为整个中文词表上的打分
        self.output = nn.Linear(hidden_dim, vocab_size)

    def forward(
        self, target_input: torch.Tensor, hidden: torch.Tensor
    ) -> tuple[torch.Tensor, torch.Tensor]:
        # hidden 是编码器传来的上下文向量（或上一步的解码状态）
        # 训练时 target_input 是整段右移的真实序列，推理时是单个 Token
        outputs, hidden = self.gru(self.embedding(target_input), hidden)
        # 返回 logits [B, T, vocab_size] 和更新后的隐藏状态（推理时继续传递）
        return self.output(outputs), hidden


class Seq2Seq(nn.Module):
    def __init__(self, encoder: Encoder, decoder: Decoder):
        super().__init__()
        self.encoder = encoder
        self.decoder = decoder

    def forward(
        self,
        source: torch.Tensor,
        source_lengths: torch.Tensor,
        target_input: torch.Tensor,
    ) -> torch.Tensor:
        # 编码：整句英文压缩为一个固定上下文向量 [1, B, hidden_dim]
        hidden = self.encoder(source, source_lengths)
        # 解码：Teacher Forcing 下所有时间步可一次并行计算
        logits, _ = self.decoder(target_input, hidden)
        return logits


model = Seq2Seq(
    Encoder(len(source_vocab), embedding_dim=64, hidden_dim=128, pad_id=source_pad_id),
    Decoder(len(target_vocab), embedding_dim=64, hidden_dim=128, pad_id=target_pad_id),
).to(device)
```

3. 训练循环：同一个 `target` 错开一位

```python
# ignore_index: <PAD> 位置不计入损失，补齐部分不产生梯度
criterion = nn.CrossEntropyLoss(ignore_index=target_pad_id)
optimizer = torch.optim.Adam(model.parameters(), lr=3e-3)


def run_epoch(loader: DataLoader, training: bool) -> float:
    # 训练/验证共用一个函数，靠 training 开关区分
    model.train(training)
    total_loss = 0.0
    total_tokens = 0
    # 验证阶段用 no_grad 关闭梯度计算，省显存也更快
    gradient_context = torch.enable_grad() if training else torch.no_grad()

    with gradient_context:
        for source, lengths, target in loader:
            source = source.to(device)
            lengths = lengths.to(device)
            target = target.to(device)

            # Teacher Forcing 的核心：同一个 target 错开一位，
            # target[:, :-1]（去掉最后一个）作为解码器输入，
            # target[:, 1:]（去掉 <BOS>）作为监督目标。
            logits = model(source, lengths, target[:, :-1])
            labels = target[:, 1:]
            # CrossEntropyLoss 要求二维输入：把 [B, T, V] 展平成 [B*T, V]
            loss = criterion(
                logits.reshape(-1, logits.size(-1)),
                labels.reshape(-1),
            )

            if training:
                optimizer.zero_grad()  # 清空上一步的梯度
                loss.backward()        # 反向传播
                # 梯度裁剪：防止 RNN 训练中的梯度爆炸
                nn.utils.clip_grad_norm_(model.parameters(), max_norm=1.0)
                optimizer.step()       # 更新参数

            # 按有效 Token 数（排除 <PAD>）加权累计损失
            token_count = int((labels != target_pad_id).sum().item())
            total_loss += loss.item() * token_count
            total_tokens += token_count

    # 返回整个 epoch 的平均每 Token 损失
    return total_loss / total_tokens
```

4. 推理：让模型接回自己的输出

```python
@torch.no_grad()  # 推理不需要梯度
def translate(
    source_tokens: list[str],
    max_length: int = 12,  # 生成长度上限，防止模型一直不输出 <EOS>
    return_trace: bool = False,
):
    model.eval()

    # 训练时反转了源句，推理时必须采用相同预处理。
    reversed_source = list(reversed(source_tokens))
    # 编码成 [1, S] 的张量（Batch 大小为 1）
    source = torch.tensor([source_vocab.encode(reversed_source)], device=device)
    lengths = torch.tensor([len(reversed_source)], device=device)
    # 编码器输出固定上下文向量，作为解码器的初始隐藏状态
    hidden = model.encoder(source, lengths)

    # 解码器的第一个输入是 <BOS>
    current = torch.tensor([[target_vocab.token_to_id[BOS]]], device=device)
    generated_ids = []
    trace = [BOS]

    # 自回归循环：一次只生成一个 Token
    for _ in range(max_length):
        # 与训练不同：解码器输入是上一步「自己的输出」，而非真实答案
        logits, hidden = model.decoder(current, hidden)
        # 贪心解码：直接取词表上打分最高的 Token
        next_id = int(logits[:, -1].argmax(dim=-1).item())

        # 模型输出 <EOS>，说明它自己决定「翻译结束」
        if next_id == target_vocab.token_to_id[EOS]:
            trace.append(EOS)
            break

        generated_ids.append(next_id)
        trace.append(target_vocab.id_to_token[next_id])
        # 本步输出作为下一步输入，闭环接回自身
        current = torch.tensor([[next_id]], device=device)

    # 把 ID 序列还原成中文 Token
    prediction = target_vocab.decode(generated_ids)
    return (prediction, trace) if return_trace else prediction
```