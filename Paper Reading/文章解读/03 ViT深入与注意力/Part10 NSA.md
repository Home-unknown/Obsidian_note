# 一. 原文 (NSA)

[[NSA.pdf]]
( _Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention_ )

# 二. 一句话概要

长上下文下 softmax attention 在 64k 解码时占 70–80% 延迟，而现有稀疏方法要么只在某一个阶段（prefill 或 decode）省算力、要么和 GQA/MQA 的共享 KV 结构冲突、要么含 k-means/SimHash 这类**不可导**算子所以只能推理不能训练。

NSA 的做法是给每个 query 三条并行分支——**块级压缩**（粗粒度全局）、**块级 Top-n 选择**（细粒度精确）、**滑窗**（局部）——再用一个 sigmoid 门控加权求和，并把选择粒度定在 64 大小的连续块上，使 kernel 能像 FlashAttention 一样做连续访存与 Tensor Core 计算。

结果：27B MoE（3B 激活）从零预训练，平均指标不降反升（0.456 vs 0.443），LongBench 0.469 vs 0.437，AIME 0.146 vs 0.092；64k 下 decode/forward/backward 加速 **11.6× / 9.0× / 6.0×**。

# 三. 背景与动机

## 3.1 长上下文里 attention 到底贵在哪：算术强度而非 FLOPs

论文没有停在"$O(t^2)$ 复杂度"这一层，而是用 **arithmetic intensity（计算量 / 访存量）** 区分了三个阶段：

| 阶段 | 主要瓶颈 | 稀疏策略该优化什么 |
| --- | --- | --- |
| 训练 / prefill | 矩阵乘密集、算术强度高 → **compute-bound** | 减少 FLOPs，且要能被 Tensor Core 高效执行 |
| 自回归 decode | 每步只生成 1 个 token 却要读整个 KV cache → **memory-bound** | 减少 KV cache 的**访存量**，而不只是减少乘加次数 |

这个区分是全文的立论基础：很多方法"理论 FLOPs 降了 10 倍，实测只快 1.2 倍"，原因就是降的是没人瓶颈的那一项。论文引用的估计是：64k 上下文解码时 attention 占端到端延迟的 **70–80%**。

## 3.2 现有稀疏注意力：三类方法各自缺一块

| 类别 | 代表 | 稀疏发生在 | 关键问题 |
| --- | --- | --- | --- |
| KV cache 驱逐 / 剪枝 | H2O、SnapKV、BUZZ、SepLLM | 只在 decoding 阶段 | prefill 仍要做全量 attention 图计算与索引构建，**阶段受限**，book summarization 这类 prefill 主导的负载拿不到加速 |
| 块级 KV 选择 | Quest、InfLLM、SeerAttention | 推理期，query-aware | Quest 每个 head 独立选 KV 子集，在 GQA 下实际访存量是**同组所有 head 选择的并集**，省了算力没省访存；且重要性打分不可导，只能靠辅助损失或启发式 |
| 采样 / 聚类 / 哈希 | ClusterKV（k-means）、MagicPIG（SimHash）、HashAttention | 推理期 | 离散算子切断计算图，**无法端到端训练**；token 粒度选择造成非连续访存，FlashAttention 那套块式 kernel 直接失效 |

论文对"可训练性"的论证很具体：(1) **性能退化**——post-hoc 加稀疏迫使模型偏离预训练轨迹，引 Chen et al. 的观察：top 20% attention 只覆盖总 score 的 70%，retrieval head 被剪就崩；(2) **训练效率**——长上下文还要 continued training 与 RL，只优化推理等于只解决一半；(3) **改造现有方法的两条路都失败**（Fig.7）：辅助损失式选择（类 SeerAttention）加开销且掉点，Quest 式无参启发式召回率低。

## 3.3 本文主张

> 稀疏不该是"给训好的稠密模型打补丁"，而应该是**预训练时就长在模型里的结构**；同时它的形状必须由硬件决定（连续块、按 GQA 组共享、能塞进 SRAM），否则省下的 FLOPs 换不成墙上时间。

# 四. 方法

## 4.1 统一框架：把 KV 重映射成三个分支再加权

标准 causal attention 是

$$o_t = \mathrm{Attn}(q_t, k_{:t}, v_{:t}) = \frac{\sum_{i=1}^{t}\alpha_{t,i}v_i}{\sum_{j=1}^{t}\alpha_{t,j}},\qquad \alpha_{t,i}=\frac{\exp(q_t^\top k_i/\sqrt{d_k})}{\sum_{j}\exp(q_t^\top k_j/\sqrt{d_k})}$$

NSA 不直接算它，而是先用 query 相关的映射把 $k_{:t},v_{:t}$ 压成一组更紧凑的表示：

$$\tilde{K}_t=f_K(q_t,k_{:t},v_{:t}),\qquad \tilde{V}_t=f_V(q_t,k_{:t},v_{:t})$$

$$o_t^{*}=\sum_{c\in\mathcal{C}} g_t^{c}\cdot \mathrm{Attn}\big(q_t,\tilde{K}_t^{c},\tilde{V}_t^{c}\big),\qquad \mathcal{C}=\{\mathrm{cmp},\mathrm{slc},\mathrm{win}\}$$

| 符号 | 含义 |
| --- | --- |
| $\mathcal{C}$ | 三条分支：compression（压缩）、selection（选择）、sliding window（滑窗） |
| $\tilde{K}^c_t,\tilde{V}^c_t$ | 第 $c$ 条分支自己的 key/value 集合 |
| $g^c_t\in[0,1]$ | 门控分数，由输入特征过 MLP + sigmoid 得到，三条分支的 $g$ 之和不必为 1（各路独立加权） |
| $N_t=\sum_{c}\mathrm{size}[\tilde{K}^c_t]$ | 该 query 实际参与计算的 KV 总数，论文要求 $N_t\ll t$ |

关键设计：**三条分支各有独立的 K/V 参数**（不是共享同一份投影），这样梯度不会在"局部模式"和"长程模式"之间互相干扰——论文明确说这是为了防止滑窗分支把压缩/选择分支"短路"掉（局部模式学得快，很容易 dominate）。

## 4.2 分支一：块级 token 压缩（粗粒度全局）

把连续 $l$ 个 key 压成 1 个：

$$\tilde{K}^{cmp}_t=f^{cmp}_K(k_{:t})=\Big\{\varphi\big(k_{id+1:\,id+l}\big)\ \Big|\ 0\le i\le \Big\lfloor \frac{t-l}{d}\Big\rfloor\Big\}$$

- $l$：压缩块长度（实现中 $l=32$）；$d$：相邻块滑动步长（$d=16$），$d<l$ 是为了减轻"信息被切碎"（相邻块有重叠）。
- $\varphi$：带**块内位置编码**的可学习 MLP，把 $l$ 个 key 映射成 1 个压缩 key；value 同理得 $\tilde{V}^{cmp}_t$。
- 压缩分支给出的是"整段上下文在说什么"的低分辨率视图，代价只有 $O(t/d)$ 个 KV，所以能覆盖全序列——这是 NSA 敢说"保留全局感知"的依据。

## 4.3 分支二：块级 Top-n 选择（细粒度精确）

只有压缩会丢细节（例如需要精确复制一个实体名、一个数字）。选择分支负责把最重要的原始 token 块捞回来。难点是"重要性打分不能太贵"，NSA 的巧处是**复用压缩分支已经算出的 attention score**：

$$p^{cmp}_t=\mathrm{Softmax}\big(q_t^\top \tilde{K}^{cmp}_t\big)$$

$p^{cmp}_t\in\mathbb{R}^{\lfloor (t-l)/d\rfloor+1}$ 本来是为压缩分支算的，现在直接当成"每个压缩块的重要性"。当压缩块与选择块切分一致（$l'=l=d$）时，$p^{slc}_t=p^{cmp}_t$；不一致时按空间重叠关系展开（$l\le l'$、$d\mid l$、$d\mid l'$）：

$$p^{slc}_t[j]=\sum_{m=0}^{l'/d-1}\ \sum_{n=0}^{l/d-1} p^{cmp}_t\Big[\frac{l'}{d}j-m-n\Big]$$

GQA/MQA 下同组 query head 共享 KV，所以选择也必须**按组一致**，否则访存量退化成并集：

$$p^{slc\prime}_t=\sum_{h=1}^{H}p^{slc,(h)}_t$$

$H$ 为组内 query head 数。然后取分数最高的 $n$ 个块：

$$\mathcal{I}_t=\{i\mid \mathrm{rank}(p^{slc\prime}_t[i])\le n\},\qquad \tilde{K}^{slc}_t=\mathrm{Cat}\big[\{k_{il'+1:(i+1)l'}\mid i\in\mathcal{I}_t\}\big]$$

实现中 $l'=64$、$n=16$，且这 16 个块里**固定包含第 1 个初始块和 2 个局部块**（保证 attention sink 与近邻不被选丢），真正"选"的只有 13 个。选择是离散的 top-n，但**重要性分数本身来自可微的 attention 计算**，梯度可以经 $p^{cmp}$ 回传——这是它能端到端训练的技术要点（对比 Quest 的 min-max 启发式、ClusterKV 的 k-means 都不可导）。

## 4.4 分支三：滑窗 + 门控

$$\tilde{K}^{win}_t=k_{t-w:\,t},\qquad \tilde{V}^{win}_t=v_{t-w:\,t},\qquad w=512$$

滑窗不是可有可无的补充：论文说局部模式"adapt 更快"，会把容量吃掉，所以必须给它一条专属分支，让压缩/选择分支专心学长程。三条分支输出经 $g^c_t$ 加权求和（式 5），门控由当前 token 的特征算出，因此**每个 query 的稀疏模式是动态的**，不是固定 pattern。

## 4.5 Kernel 设计：按 GQA 组加载 query，而不是按时间块

FlashAttention 的常规做法是把**时间上连续的一段 query** 装进 SRAM；但在稀疏选择下，同一段里不同 query 可能选中完全不相交的 KV 块，连续加载就白读了。NSA 的改法是：

1. **Group-centric data loading**：grid 循环按"位置 $t$ × GQA 组"切，一次把该组内所有 head 的 query $Q\in\mathbb{R}^{[h,d_k]}$ 装进 SRAM，它们共享同一份稀疏 KV 索引 $\mathcal{I}_t$。
2. **Shared KV fetching**：内层循环按 $\mathcal{I}_t$ 顺序加载连续 KV 块 $K\in\mathbb{R}^{[B_k,d_k]}$、$V\in\mathbb{R}^{[B_k,d_v]}$（$B_k\mid l'$），一次加载全组复用，消除冗余传输。
3. **Outer loop on grid**：不同 query 块的内层长度（$\propto n$）几乎相同，所以把 query/output 循环放到 Triton 的 grid scheduler，负载均衡。

压缩分支与滑窗分支本身就是规则的块状 attention，可直接复用 FlashAttention-2 kernel；只有选择分支需要这个专用 kernel。这解释了为什么它能同时拿到 prefill 与 decode 的加速，而不是只优化一头。

## 4.6 访存量：decode 为什么能快 11.6×

每个解码步只需读：至多 $\lceil (s-l)/d\rceil$ 个压缩 token、$nl'$ 个选中 token、$w$ 个近邻 token（$s$ 为已缓存长度）。代入 $l=32,d=16,l'=64,n=16,w=512$：

| 上下文长度 | 8k | 16k | 32k | 64k |
| --- | --- | --- | --- | --- |
| Full Attention 访存（等效 token 数） | 8192 | 16384 | 32768 | 65536 |
| NSA 访存（等效 token 数） | 2048 | 2560 | 3584 | 5632 |
| 预期加速比 | 4× | 6.4× | 9.1× | 11.6× |

加速比**随长度增长**：$s$ 越大，$s/d$ 与 $s$ 的差距越大，而 $nl'+w$ 是常数项——这就是"长上下文才体现价值"的量化来源。
