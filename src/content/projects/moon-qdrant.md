---
title: 'MoonQdrant — Qdrant 向量数据库 MoonBit 客户端'
description: 'Qdrant 向量数据库的 MoonBit 客户端库，当前 v0.8.4：REST 端点 1:1 覆盖、命名向量、类型化过滤 DSL、Query API、分片集群与快照管理，并新增客户端侧多租户检索层（RRF 融合、租户隔离、去重、分页写），为 MoonBit 生态补上 RAG 基建的一环。'
pubDate: 2026-10-27
updatedDate: 2026-12-19
tags: ['MoonBit', '开源', '向量数据库', 'RAG', '客户端库']
featured: false
coverImage: '/projects/moon-qdrant/cover.png'
github: 'https://github.com/yuzhiblue/moon-qdrant'
lang: 'zh'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-qdrant'
draft: false
---

## 简介

MoonQdrant 是 Qdrant 向量数据库的 MoonBit 客户端库，当前版本 **0.8.4**。

Qdrant 是 RAG 和向量搜索领域最常用的向量数据库之一。MoonBit 生态里如今已有若干向量相关包，但本项目的定位是**服务端覆盖最全、并带客户端侧检索语义**的那一层：API 小而明确，与 Qdrant REST 端点 1:1 对应，HTTP 传输基于 `gaato/mttp`（HTTP/1.1，带重试、超时与透明压缩）。目标平台为 `native`。

## 生态定位

README 明确列出了与相邻项目的边界，不重复造轮子：`lexchb/moon_vector`（Qdrant REST v2 + 本地后端）、`moonbitstack/moonqdrant`（作为 moonrag 的 VectorStore）、`MoonRetrieve`（零 FFI 分词 + BM25 + RRF）、`vcdb`（向量数据库服务端）等各有侧重。剔除重叠后，本项目的净贡献是：

- **Qdrant 运维端点覆盖**：集群/分片、写锁、快照、别名、facet、分组与批量搜索、payload 索引、Query API、服务信息——其他 Qdrant 包通常只暴露 7–11 个 store 方法
- **租户安全信封 `TenantScope`**：既注入强制 `tenant_id` 条件，又校验返回 payload，防止服务端静默忽略过滤造成跨租户泄漏
- **稳定的跨通道结果契约 `RankedHit`**：全序、按 payload 业务键 join、每个通道只贡献一次 RRF、id/score/payload 同源配对，以及 `dedupe_hits` 业务键去重
- **有界 I/O**：`chunk_points`、`scroll_all` 带显式页上限与重复 offset 检测
- **精确 u64 线格式**：点 id 与 peer id 超过 2^53 时用 `Int64` 与文本 `repr` 精确往返

词法通道刻意不内置——分词与 BM25 已在 `MoonRetrieve` 实现，示例里的字面打分器只演示外部通道如何接入 `RankedHit` 契约。

## 安装

```bash
moon add yuzhiblue/moon-qdrant
```

用 Docker 启动一个本地 Qdrant 服务即可开玩：

```bash
docker run -p 6333:6333 qdrant/qdrant
```

## 快速上手

```moonbit
let client = QdrantClient::new("http://localhost:6333")

// 健康检查 / 集合列举
let ok = client.health()
let names = client.list_collections()

// 创建 4 维余弦相似度集合
client.create_collection(
  "demo",
  CollectionConfig::new(VectorParams::new(4, Distance::Cosine)),
)

// 写入点（id 为 Int64，超过 2^53 也能精确往返）
client.upsert_points("demo", [
  PointStruct::new(1, [0.1, 0.2, 0.3, 0.4], { "tag": "alpha" }),
  PointStruct::new(9007199254740993L, [0.2, 0.3, 0.4, 0.5], { "tag": "big" }),
])

// 相似度搜索 + 条件过滤
let hits = client.search_points("demo", [0.1, 0.2, 0.3, 0.4], limit=2)
let filtered = client.search_points(
  "demo", [0.1, 0.2, 0.3, 0.4], limit=2,
  filter={ "must": [{ "key": "tag", "match": { "value": "alpha" } }] },
)
```

## 核心能力

- **完整端点覆盖**：健康检查、集合管理、点读写、搜索、批量操作、scroll 分页、count，30+ REST 端点全部实现
- **命名向量**：一个点存多套向量（如 text / image），`using_vector` 或 `NamedVector` 指定搜索通道；支持命名向量配置与批量写入
- **高级搜索**：分数阈值、分页 offset、HNSW 调优 / 精确搜索、批量搜索（一次往返）、分组搜索
- **Query API**：最近邻查询、正负例推荐（recommend）、facet 按 payload 字段计数
- **类型化过滤 DSL**：`Filter::new().must(Condition::match_keyword("tag", "alpha"))`，告别手拼 JSON
- **Payload 管理**：设置 / 覆盖 / 按键删除，配合 payload 索引描述符加速过滤
- **集群运维**：集群状态、分片复制与副本操作、服务写锁、快照管理、集合别名、服务版本信息
- **客户端侧检索语义**（`retrieval.mbt`）：`rrf_fuse` 跨通道 RRF 融合、`dedupe_hits` 业务键去重、`TenantScope` 租户注入与校验、`chunk_points` 有界批量、`scroll_all` 全页累积
- **可扩展**：统一的 `VectorProvider` trait，后续可适配其他向量服务

## 工程质量

- 单元测试覆盖模型与 JSON 转换；CI 中启动真实 Qdrant 容器（`v1.15.5` 与 `v1.20.2` 双版本）跑集成测试，端到端断言所有客户端方法；`/locks` 相关断言按版本门控（Qdrant 1.16 已移除该端点）
- 提供 `REPRODUCIBILITY.md`，环境搭建、演示复跑、预期输出、故障排查全流程可复现
- `examples/rag_case` 给出多租户混合检索实例：语义通道 + 词法通道 → RRF 融合 → 租户校验 → 去重 → 分页导出，分数来自真实 Qdrant 1.20.2 运行

## 链接

- GitHub 仓库：https://github.com/yuzhiblue/moon-qdrant

## 开源协议

Apache-2.0
