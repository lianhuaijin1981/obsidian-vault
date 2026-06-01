# Transformer 核心极简实现 + 逐行原理详解

基于 **PyTorch** 实现，只保留 Transformer 最核心模块：**多头注意力、前馈网络、编码器层、解码器层、完整 Transformer**，代码精简可运行，逐段 + 逐行拆解设计原理。

## 一、完整核心代码（可直接运行）

python

运行

```
import torch
import torch.nn as nn
import torch.nn.functional as F

# -------------------------- 1. 多头注意力模块 核心 --------------------------
class MultiHeadAttention(nn.Module):
    def __init__(self, embed_dim, num_heads):
        super().__init__()
        self.embed_dim = embed_dim      # 词嵌入总维度
        self.num_heads = num_heads      # 注意力头数
        self.head_dim = embed_dim // num_heads  # 单个头维度

        # 约束：总维度必须整除头数
        assert self.head_dim * num_heads == embed_dim, "嵌入维度需整除注意力头数"

        # 三层线性层：分别映射 Q/K/V
        self.w_q = nn.Linear(embed_dim, embed_dim)
        self.w_k = nn.Linear(embed_dim, embed_dim)
        self.w_v = nn.Linear(embed_dim, embed_dim)
        
        # 输出融合线性层
        self.out_proj = nn.Linear(embed_dim, embed_dim)

    def forward(self, q, k, v, mask=None):
        batch_size = q.shape[0]

        # 1. 线性映射 + 分头: [bs, seq_len, embed_dim] -> [bs, num_heads, seq_len, head_dim]
        q = self.w_q(q).view(batch_size, -1, self.num_heads, self.head_dim).transpose(1, 2)
        k = self.w_k(k).view(batch_size, -1, self.num_heads, self.head_dim).transpose(1, 2)
        v = self.w_v(v).view(batch_size, -1, self.num_heads, self.head_dim).transpose(1, 2)

        # 2. 缩放点积注意力核心公式：Q·K^T / √d_k
        attn_score = torch.matmul(q, k.transpose(-2, -1)) / torch.sqrt(torch.tensor(self.head_dim, dtype=torch.float32))

        # 3. 掩码（解码器防止看未来token）
        if mask is not None:
            attn_score = attn_score.masked_fill(mask == 0, -1e9)

        # 4. Softmax归一化注意力权重
        attn_weight = F.softmax(attn_score, dim=-1)

        # 5. 注意力加权V
        attn_out = torch.matmul(attn_weight, v)

        # 6. 多头拼接 + 输出映射
        attn_out = attn_out.transpose(1, 2).contiguous().view(batch_size, -1, self.embed_dim)
        output = self.out_proj(attn_out)

        return output

# -------------------------- 2. 前馈神经网络 FFN --------------------------
class FeedForward(nn.Module):
    def __init__(self, embed_dim, hidden_dim, dropout=0.1):
        super().__init__()
        self.fc1 = nn.Linear(embed_dim, hidden_dim)
        self.fc2 = nn.Linear(hidden_dim, embed_dim)
        self.dropout = nn.Dropout(dropout)

    def forward(self, x):
        # 升维 -> 激活 ->  dropout -> 降维
        x = self.fc1(x)
        x = F.relu(x)
        x = self.dropout(x)
        x = self.fc2(x)
        return x

# -------------------------- 3. 编码器单层 --------------------------
class EncoderLayer(nn.Module):
    def __init__(self, embed_dim, num_heads, hidden_dim, dropout=0.1):
        super().__init__()
        self.self_attn = MultiHeadAttention(embed_dim, num_heads)
        self.ffn = FeedForward(embed_dim, hidden_dim, dropout)
        
        # 层归一化 & Dropout
        self.norm1 = nn.LayerNorm(embed_dim)
        self.norm2 = nn.LayerNorm(embed_dim)
        self.dropout1 = nn.Dropout(dropout)
        self.dropout2 = nn.Dropout(dropout)

    def forward(self, x, src_mask=None):
        # 自注意力 + 残差连接 + 层归一化
        attn_x = self.self_attn(x, x, x, src_mask)
        x = self.norm1(x + self.dropout1(attn_x))

        # FFN + 残差连接 + 层归一化
        ffn_x = self.ffn(x)
        x = self.norm2(x + self.dropout2(ffn_x))
        return x

# -------------------------- 4. 解码器单层 --------------------------
class DecoderLayer(nn.Module):
    def __init__(self, embed_dim, num_heads, hidden_dim, dropout=0.1):
        super().__init__()
        # 掩码自注意力 + 交叉注意力 + FFN
        self.masked_attn = MultiHeadAttention(embed_dim, num_heads)
        self.cross_attn = MultiHeadAttention(embed_dim, num_heads)
        self.ffn = FeedForward(embed_dim, hidden_dim, dropout)

        self.norm1 = nn.LayerNorm(embed_dim)
        self.norm2 = nn.LayerNorm(embed_dim)
        self.norm3 = nn.LayerNorm(embed_dim)
        self.dropout1 = nn.Dropout(dropout)
        self.dropout2 = nn.Dropout(dropout)
        self.dropout3 = nn.Dropout(dropout)

    def forward(self, tgt, memory, tgt_mask=None, src_mask=None):
        # 1. 解码器掩码自注意力（不能看未来）
        attn1 = self.masked_attn(tgt, tgt, tgt, tgt_mask)
        tgt = self.norm1(tgt + self.dropout1(attn1))

        # 2. 交叉注意力：Query来自解码器，K/V来自编码器输出
        attn2 = self.cross_attn(tgt, memory, memory, src_mask)
        tgt = self.norm2(tgt + self.dropout2(attn2))

        # 3. 前馈网络
        ffn_x = self.ffn(tgt)
        tgt = self.norm3(tgt + self.dropout3(ffn_x))
        return tgt

# -------------------------- 5. 完整Transformer骨架 --------------------------
class Transformer(nn.Module):
    def __init__(self, embed_dim, num_heads, hidden_dim, enc_layers, dec_layers, dropout=0.1):
        super().__init__()
        # 堆叠多层编码器、解码器
        self.encoder = nn.ModuleList([EncoderLayer(embed_dim, num_heads, hidden_dim, dropout) for _ in range(enc_layers)])
        self.decoder = nn.ModuleList([DecoderLayer(embed_dim, num_heads, hidden_dim, dropout) for _ in range(dec_layers)])

    def forward(self, src, tgt, src_mask=None, tgt_mask=None):
        # 编码器前向：提取源文本全局特征
        memory = src
        for enc_layer in self.encoder:
            memory = enc_layer(memory, src_mask)
        
        # 解码器前向：结合编码器特征，逐一生成目标文本
        output = tgt
        for dec_layer in self.decoder:
            output = dec_layer(output, memory, tgt_mask, src_mask)
        
        return output
```

---

## 二、逐模块 + 逐行 作用 & 设计原理详解

### 1. 多头注意力 `MultiHeadAttention`

#### 设计核心原理

单头注意力**长距离依赖建模能力弱、特征单一**；

**多头注意力**：拆分特征为多个子空间，并行学习不同语义关联（语法、语义、语序），最后拼接融合，大幅提升全局建模能力。

python

运行

```
def __init__(self, embed_dim, num_heads):
    super().__init__()
    self.embed_dim = embed_dim      # 总嵌入维度，固定特征维度
    self.num_heads = num_heads      # 注意力头数量，并行注意力分支
    self.head_dim = embed_dim // num_heads  # 每个头独立维度
```

- 原理：特征均分，每个头独立学习一种注意力模式

python

运行

```
self.w_q = nn.Linear(embed_dim, embed_dim)
self.w_k = nn.Linear(embed_dim, embed_dim)
self.w_v = nn.Linear(embed_dim, embed_dim)
```

- 作用：**线性投影**，将输入向量映射为独立的 Query/Key/Value
- 原理：Q 代表「当前要查询的内容」，K 代表「待检索内容」，V 代表「内容实际特征」

python

运行

```
q = self.w_q(q).view(...).transpose(1, 2)
```

- 作用：分头操作，把 `[批次,序列长度,总维度]` 转为 `[批次,头数,序列长度,单头维度]`
- 原理：维度变换实现多头并行计算，不增加参数量、只增强特征表达

python

运行

```
attn_score = torch.matmul(q, k.transpose(-2, -1)) / torch.sqrt(...)
```

- 核心公式：\(\text{Attention}(Q,K,V) = \text{softmax}(\frac{QK^T}{\sqrt{d_k}})V\)
- 作用：计算 token 之间的相似度
- 原理：除以\(\sqrt{d_k}\)**防止维度越高点积值越大**，避免 softmax 梯度消失

python

运行

```
if mask is not None:
    attn_score = attn_score.masked_fill(mask == 0, -1e9)
```

- 作用：掩码屏蔽无效位置 / 未来位置
- 原理：负无穷经过 softmax 后权重趋近于 0，彻底屏蔽无关 token

python

运行

```
attn_weight = F.softmax(attn_score, dim=-1)
```

- 作用：将相似度转为**概率分布**，权重总和为 1
- 原理：归一化注意力权重，实现全局信息加权聚合

python

运行

```
attn_out = torch.matmul(attn_weight, v)
```

- 作用：用注意力权重加权 Value，聚合全局上下文信息
- 原理：权重越高，代表两个 token 关联越强，特征融合越多

python

运行

```
attn_out.transpose().contiguous().view()
```

- 作用：合并多头特征，还原原始维度
- 原理：将多个子空间注意力特征拼接，融合多维度语义

---

### 2. 前馈网络 `FeedForward`

python

运行

```
self.fc1 = nn.Linear(embed_dim, hidden_dim)
self.fc2 = nn.Linear(hidden_dim, embed_dim)
```

- 作用：**先升维、后降维**
- 原理：注意力是**全局空间建模**，FFN 是**单 token 特征非线性变换**，补充局部特征表达；升维增加非线性拟合能力

python

运行

```
x = F.relu(x)
```

- 原理：引入非线性，解决线性模型表达能力不足问题

---

### 3. 编码器层 `EncoderLayer`

#### 结构设计：**自注意力 + 残差 + 归一化 + FFN**

python

运行

```
attn_x = self.self_attn(x, x, x, src_mask)
x = self.norm1(x + self.dropout1(attn_x))
```

- 作用：**编码器自注意力**，源序列每个 token 互相看见全局上下文
- 关键：`x + attn_x` 残差连接
- 原理：
    
    1. 残差连接：解决深层网络梯度消失
    2. 层归一化：稳定训练分布，加速收敛
    3. 前置归一化（Post-LN）：Transformer 原生设计
    

---

### 4. 解码器层 `DecoderLayer`

三层结构：

1. **掩码自注意力**：`tgt_mask` 遮挡未来 token，生成时只能看已生成内容
2. **交叉注意力 Cross-Attention**：Q 来自解码器、K/V 来自编码器
    
    - 原理：让生成的目标序列，感知源序列全局信息（翻译 / 摘要核心）
    
3. 前馈网络：特征变换

---

### 5. 整体 Transformer 架构

python

运行

```
# 编码器堆叠
memory = src
for enc_layer in self.encoder:
    memory = enc_layer(memory, src_mask)
```

- 编码器作用：**理解输入序列**，输出全局上下文特征 memory

python

运行

```
# 解码器堆叠
output = tgt
for dec_layer in self.decoder:
    output = dec_layer(output, memory, tgt_mask, src_mask)
```

- 解码器作用：**基于上下文逐一生成输出序列**
- 设计逻辑：编码理解、解码生成，双向并行注意力替代 RNN 时序依赖

---

## 三、核心设计思想总结

1. **完全基于注意力**：抛弃 RNN/LSTM 时序循环，**全局并行计算**，训练效率大幅提升
2. **残差 + 层归一化**：支撑数十层深层堆叠，保证梯度有效回传
3. **多头拆分**：多空间语义建模，提升长文本、复杂语义理解
4. **编码 - 解码分离**：
    
    - 编码器：双向自注意力，全局理解
    - 解码器：单向掩码 + 交叉注意力，可控生成
    
5. **缩放点积**：解决高维点积数值不稳定问题

需要我给你补一段**位置编码**代码（Transformer 绝对核心，上面代码省略了）+ 原理讲解吗？