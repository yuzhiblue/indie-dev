---
title: 'MoonWatermark — MoonBit 图像水印库'
description: '纯 MoonBit 实现的图像水印库：可见水印（文本/点阵/Logo/平铺）与不可见溯源水印（LSB/DCT 亮度域），提供 embed/extract/verify/trace 全链路 API 与 CLI。当前 v0.1.23 采用二值对照 + 连续局部暗信号 + 自标定三判据，内置中文点阵字形。'
pubDate: 2026-10-27
updatedDate: 2026-12-19
tags: ['MoonBit', '开源', '水印', '图像处理', '信息安全']
featured: false
coverImage: '/projects/moon-watermark/cover.png'
github: 'https://github.com/yuzhiblue/moon-watermark'
lang: 'zh'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-watermark'
draft: false
---

## 简介

MoonWatermark 是一个用 MoonBit 编写的图像水印算法库，同时覆盖**可见水印**与**不可见溯源水印**两大类场景，当前版本 **0.1.23**，142 项测试全过并适配 MoonBit 1.0。

- **可见水印**：文本 / 随机点阵 / Logo / 全幅平铺；16×16 中文点阵（Cjk16，GB2312 一级字 3755 个 + ASCII/符号 96 个）支持中文标语 + 英文标识 + 时间戳混合渲染
- **不可见溯源水印**：LSB（最低有效位，仅写 RGB 三通道、不碰 Alpha）与 DCT（亮度域 8×8 分块 DCT-II，中频系数 QIM 嵌入），后者抗 JPEG 压缩

提供 embed / extract / verify / trace 全链路 API，配置支持 JSON 序列化，并通过 `GlyphProvider` 接口扩展自定义字体。

## 典型场景

- 电商防搬运、素材预览防盗、图片版权确权
- 内部资料泄密溯源：按接收者分发 seed，出事后用 `trace_dots` 定位泄露来源
- API 图片追踪、直播画面防去重盗播；`embed_all` 面向逐帧复用，可见通道先嵌、不可见通道最后

## 选型速记

| 需求 | 推荐 |
| --- | --- |
| 看得见的震慑 | 可见水印（文本/平铺） |
| 看不见的取证 | LSB |
| 图片要过 JPEG/压缩链 | DCT（`delta=48` 抗更强压缩） |
| 要能定位泄露人 | 点阵 + 按接收者分发 seed，`trace_dots` 溯源 |

## 安装

```bash
moon add yuzhiblue/moon-watermark@0.1.23
```

## 快速上手

```moonbit
let img = @lib.RgbaImage::new(320, 240, 0xFFFF_FFFF)

// 组合嵌入：文本（45° 斜向）+ 点阵（seed=接收者 ID）+ LSB（用户 ID）
// v0.1.23 起 EmbedOptions 新增 tiled_cfg 字段，embed_all 返回 Result
let tcfg = @lib.TextConfig::with_font("LIVE", 8, 200, 2, 0.6, 0xFF00_00FF, "ascii5x7", angle=45.0)
let opts : @lib.EmbedOptions = {
  text_cfg: Some(tcfg),
  dot_cfg: Some(@lib.DotConfig::default()),
  tiled_cfg: None,
  lsb_payload: Some(@utf8.encode("UID-001")),
  lsb_key: Some(42L),
  dct_payload: None,
  dct_delta: 24,
}
let marked = match img.embed_all(opts) {
  Ok(m) => m
  Err(e) => { println("embed failed: \{e}"); abort() }
}

// 溯源判定：二值对照 + 连续局部暗信号 + 自标定三判据
let ok = @lib.verify_dots(marked, @lib.DotConfig::default())
```

```bash
# CLI 体验：嵌入文本 + 点阵 + LSB
moon run cmd/main -- embed in.png out.png --text "LIVE 2026-10-03" --font cjk16 --lsb "UID-001" --key 42

# 只嵌 DCT 域水印（抗 JPEG）
moon run cmd/main -- embed in.jpg out.jpg --dct "UID-001" --delta 48

# 验证
moon run cmd/main -- verify-dots out.png
moon run cmd/main -- verify-lsb out.png --key 42
moon run cmd/main -- verify-dct out.png --delta 48
```

> v0.1.23 起 `--lsb` 与 `--dct` 互斥（同时给出直接报错且不写文件），因为 DCT 重写亮度分会破坏 LSB；`--tiled` 也不再覆盖不可见水印。

## 核心能力

- **确定性点阵水印**：由 DotConfig（含 seed）完全决定，同 seed 完全可复现 → 可提取、可溯源
- **三判据溯源判定（v0.1.23 现行默认）**：`verify_dots` 要求三条独立判据全部达标——① 二值多对照信号 `dot_contrast ≥ 0.4`；② 连续局部暗信号 `dot_signal_contrast ≥ 25`（点位 5×5 核心窗最暗像素均值减紧邻环带均值，±1 对齐取最强，识别「孤立暗斑」结构）；③ 图像自标定显著性检验（须高于本图 8 个 null seed 本底 + 余量）。`calibrated` 默认 `true`，与 `trace_dots` 对齐
- **实测标定（`cmd/calibrate` 可复现）**：1024 张干净结构图虚警——单对照 9 例（0.9%）→ 多对照 4 例（0.4%）→ 现行三判据 **0 例**；已嵌入图真阳性 47/80，其中非几何退化 **47/48**（JPEG q85 16/16、缩放一半 15/16；旋转/裁切属已文档化拒绝域）
- **歧义不误锁**：`trace_dots` 返回 ≥0 表示唯一强指向候选，`-1` 无候选达标，`-2` 候选歧义转人工复核；输出是统计证据，最终归属应结合分发台账核验
- **盲检测**：`detect_lsb` / `detect_dct` 不依赖 key 即可回答"是否被标记"；带 key 混淆的 LSB 帧无 key 检不出（已文档化语义）
- **不可见性**：LSB 实测 PSNR 76.98dB，DCT 50.9dB（`delta=24`）/ 45.3dB（`delta=48`），均 >40dB 肉眼不可察
- **鲁棒性**：DCT 水印经 JPEG q60 重压后仍可提取；点阵水印支持缩放后提取；`embed_all` 返回 `Ok` 前从最终图像回读校验载荷，确保「载荷确实可取回」

## 设计边界（诚实声明）

- 不提供强加密/防伪认证——知道算法者可提取或覆盖水印，需鉴权场景由上层管理嵌入参数
- 不可见水印不抗几何攻击（裁剪/旋转/缩放）；点阵通道在背景暗像素占比 >60%、高频二值纹理（噪声图/密集文字截图）下为拒绝域，应改走 DCT/LSB
- 载体格式支持 PNG / JPEG；`embed_text` 对 >512 字符返回 Err（资源保护）

## 相关产品

作者基于同一方向做了在线版产品：[直播贴片水印工具](/projects/watermark-kaizdo/)——面向直播主的贴片水印 SaaS，OBS 浏览器源即插即用，支持动态取证变量与 21 种行为特效，无需写代码。

## 链接

- GitHub 仓库：https://github.com/yuzhiblue/moon-watermark
- mooncakes 包页：https://mooncakes.io/package/yuzhiblue/moon-watermark
- 在线 API 文档：https://mooncakes.io/docs/yuzhiblue/moon-watermark@0.1.23

## 开源协议

主体代码 Apache-2.0；Cjk16 字形数据派生自 Noto Sans CJK（SIL OFL 1.1）。
