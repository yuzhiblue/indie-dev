---
title: 'MoonSemChunk — 纯 MoonBit 语义分块库，为 RAG 补上语义切分这一环'
description: '面向 RAG 与文档检索的语义分块库，当前 v0.2.2：按句子语义边界切分，提供 percentile、标准差、四分位距三种断点策略；embedder 以回调注入，零模型依赖、零 FFI、零文件 I/O。81 项测试全通过，内置确定性基准实验：语义分块边界 F1 与主题纯度均达 1.000，固定长度切分为 0。'
pubDate: 2026-11-20
updatedDate: 2026-12-19
tags: ['MoonBit', 'RAG', '语义分块', '开源', '向量检索', '算法']
featured: false
coverImage: '/projects/moon-semchunk/cover.png'
github: 'https://github.com/yuzhiblue/moon-semchunk'
lang: 'zh'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-semchunk'
draft: false
---

## RAG 的检索质量，从切分就决定了

做 RAG 的人常把注意力放在向量模型和检索排名上，却容易忽略最前面的一步：**文档是怎么切块的**。固定长度或按递归规则切分，很容易在一个话题说到一半的地方下刀——问题的题干和答案被分到两个块里，再好的模型也检索不回来。

语义分块（Semantic Chunking）的思路是：先把文档切成句子，算出相邻句子的语义差异，在差异明显跳升的地方断开。这样每个块内部话题连贯，跨主题噪声少，直接提升检索命中率。

MoonSemChunk 就是这个思路的**纯 MoonBit 实现**，当前版本 **0.2.2**。它从 2026 年 11 月 20 日开始，20 次提交里完成了核心算法、完整测试、基准实验与 CI，是一个可以直接 `moon add` 接入的独立基础件。

## 为什么 MoonBit 生态需要它

MoonBit 生态里并不缺切分器：`moonrag` 提供 Recursive / Token / Markdown / HTML 切分，`MoonRetrieve` 和 `moonnlp` 也有文档切分能力。但它们的共同点是**规则驱动或结构驱动**——按长度、按标点、按 Markdown 标题，没有一家基于 embedding 相似度做语义边界识别。

这就是 MoonSemChunk 补的空缺。它和现有库是互补关系：规则切分负责结构性文档，语义分块负责话题连续性要求高的语料；接口不依赖 `moonrag` / `MoonRetrieve` 的类型或运行时，可以挂进任意 RAG 流程。

## 核心链路：从句子到块

整条链路是：`split_sentences` → `embedder` 回调 → `cosine` 相似度 → `1 - similarity` 差异序列 → 断点检测 → 合并成 `Chunk`。

几个关键设计：

- **分句同时支持中英文**：识别中英文句末标点；小数点（`3.14`）、缩写内部与首字母缩略词（`Dr. Smith`、`e.g.`、`U.S.A.`）不会被误判为句末，句末常见缩写（`etc.`、`Inc.`、`p.m.`、`U.S.`）会在下一个大写词处正常断句，缩写后的逗号、右括号与连续缩写（`e.g.,`、`(Apple Inc.)`、`Co. Ltd.`）保持同句；连续标点（`...`、`?!`）作为单一终止符，纯标点句子直接丢弃。双语客服对话和中英混排的技术笔记可以直接切，不用维护两套规则。
- **embedder 是纯回调**：类型是 `(String) -> Array[Double]`，由调用方注入。库本身**不内置 embedding 模型、不调用任何 LLM 服务、不做向量存储与检索**，因此保持纯函数、零模型依赖，在任意后端可测、可复现。
- **三种断点策略**：`Percentile`（百分位）、`StandardDeviation`（标准差）、`Interquartile`（四分位距）。长篇文档与论文适合用后两种识别章节主题切换点。
- **配置式 API**：`chunk_with_options()` 支持 `buffer_size` 上下文感知嵌入、`max_chunk_size` 句子边界上的软上限、`overlap` 句子级重叠；另有 `chunk_stats()` 质量统计、`add_sentence_overlap()`、`drop_short_chunks()` / `drop_long_chunks()` 等后处理。

## 一个诚实的对照实验

为了量化「语义切分到底比规则切分好多少」，仓库 `bench/` 里放了一个纯 MoonBit、完全确定性的基准：用三种已知主题边界的合成文档（4×5、3×7、6×3，即主题数×每主题句数），embedder 按主题标签生成 one-hot 向量，主题内完全相同、主题间正交，不依赖模型和网络，`moon run cmd/bench --target wasm` 就能复现。

| 用例 | 方法 | 块数 | 边界 F1 | 主题纯度 |
| --- | --- | --- | --- | --- |
| 4 主题 × 5 句 | 语义分块 | 4 | 1.000 | 1.000 |
| 4 主题 × 5 句 | 固定 6 句 | 4 | 0.000 | 0.700 |
| 4 主题 × 5 句 | 固定 4 句 | 5 | 0.000 | 0.800 |
| 3 主题 × 7 句 | 语义分块 | 3 | 1.000 | 1.000 |
| 3 主题 × 7 句 | 固定 6 句 | 4 | 0.000 | 0.857 |
| 3 主题 × 7 句 | 固定 4 句 | 6 | 0.000 | 0.857 |
| 6 主题 × 3 句 | 语义分块 | 6 | 1.000 | 1.000 |
| 6 主题 × 3 句 | 固定 6 句 | 3 | 0.571 | 0.500 |
| 6 主题 × 3 句 | 固定 4 句 | 5 | 0.222 | 0.722 |

语义分块在三个用例里都精确还原了主题边界，固定长度切分则大量错切。README 也如实说明了局限：**one-hot 是理想化设置**，验证的是「算法能否还原已知边界」，不等于真实 embedding 下的检索质量提升——真实收益仍取决于你接入的 embedder。这种不夸大的表述，在当下的 AI 项目里反而难得。

基准还顺带暴露了一个真实边界条件：one-hot 让相邻差异只有 0 和 1 两种取值，默认的 `Percentile(95)` 在边界密集时会把阈值取到最大值本身，导致一个断点都找不到（6 主题用例中 17 个差异有 5 个为 1，`p80` 同样失效）；基准统一改用 `Percentile(70)` 保证确定性检出。这类细节只有真跑过才会发现。

## 工程质量与算法来源

`moon test --deny-warn --target wasm` 下 **81 个测试全部通过**：核心黑盒 53 项、白盒 19 项、golden 5 项、benchmark 4 项，覆盖分句边界（含小数点/缩写/连续标点）、相似度、三种断点策略、合并、一站式 API、配置式 API、上下文嵌入、预算控制（含重叠不超预算）、分块统计、数值回归与对照基准。CI 覆盖 check / build / test / 示例运行 / 基准运行。

算法参考 LangChain 的 `SemanticChunker` 与 LlamaIndex 的 `SemanticSplitterNodeParser`（均为 MIT 许可），是**算法移植与 MoonBit 原生重写**，不是源码复制：移植了统计阈值计算、相似度转差异值、相邻句断点检测的思路；没有移植 LangChain 的多模型适配层、LlamaIndex 的 token 预算与 LLM 改写逻辑；重写部分包括 MoonBit 纯函数 API、embedder 回调注入和 `Chunk` 数据结构。

## 快速上手

```
moon add yuzhiblue/moon-semchunk
```

```moonbit
fn embed(_s : String) -> Array[Double] { [1.0, 0.0] }
let chunks = @moon_semchunk.chunk(text, embed, @moon_semchunk.Percentile(95.0))
```

`moon run cmd/main --target wasm` 可运行示例，`moon run cmd/bench --target wasm` 可复现基准。仓库开源于 [github.com/yuzhiblue/moon-semchunk](https://github.com/yuzhiblue/moon-semchunk)，MIT 许可。

如果你也在使用 MoonBit 搭建 RAG 管线，而切分环节还在用固定长度硬切，这个项目值得试一试——它不绑定模型、不绑定存储，换个 embedder 就能接入你现有的流程。
