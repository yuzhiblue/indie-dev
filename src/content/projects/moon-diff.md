---
title: 'MoonDiff — MoonBit 文本 diff & patch 库'
description: '纯 MoonBit 实现的文本 diff/patch 库：LCS、Myers、Patience、Histogram、Hirschberg 五种算法，unified patch 应用（含模糊/反向）、3-way merge、语义化 JSON diff 与 RFC 6902 patch 应用、Unicode 感知分词高亮、多文件树 diff，零依赖。'
pubDate: 2026-10-27
updatedDate: 2026-12-19
tags: ['MoonBit', '开源', 'Diff', '算法', '库']
featured: false
coverImage: '/projects/moon-diff/cover.png'
github: 'https://github.com/yuzhiblue/moon-diff'
lang: 'zh'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-diff'
draft: false
---

## 简介

MoonDiff 是一个用 MoonBit 编写的文本 diff & patch 库，为 2026 MoonBit 开源大赛 · 8 月黑客松而写。

**零依赖**、泛型设计，任何满足 `Eq` 的类型都可以直接比较。从经典的 LCS 到 Myers 最小编辑脚本，从 unified patch 回放到 3-way merge，再到 RFC 6902 JSON diff / patch 与多文件树 diff，一站配齐。当前版本 **0.2.5**，含 63 项测试（41 单元 + 12 模糊 + 10 边界），在 `wasm` 与 `wasm-gc` 两个目标上全绿，并已适配 MoonBit 1.0 RC 工具链。

## 安装

```bash
moon add yuzhiblue/moon-diff@0.2.5
```

```moonbit
import yuzhiblue/moon-diff/src/diff
```

> 注意：MoonBit 1.0 起库包路径为 `yuzhiblue/moon-diff/src/diff`，旧版的 `yuzhiblue/moon-diff/diff` 路径已不再适用；模块清单也从 `moon.mod.json` 迁移到了 `moon.mod`。

## 功能特性

- **5 种 diff 算法**：经典 LCS、Myers O(ND)、Patience diff、Histogram diff、线性空间 Hirschberg（仅 O(n+m) 内存）；`diff_algorithm` 分派前先裁公共首尾行，大输入显著加速
- **Unified diff**：`to_unified` 输出 GNU `diff -u` 风格，兼容标准 patch 工具；`to_unified_stat` 输出 `git diff --stat` 风格摘要
- **Patch 应用**：精确应用、fuzz 容错应用（`apply_unified_fuzzy`）、反向应用（`apply_unified_reverse`，即 `patch -R`）、翻转 +/-（`reverse_unified`）
- **Git 风格**：`git_diff_text`、Git blob SHA-1、二进制 diff，附自实现并完整测试的 SHA-1
- **3-way merge**：diff3 风格冲突标记，支持 `ours` / `theirs` 解析策略
- **语义化 JSON diff + patch 应用**：`json_diff_text` 输出 RFC 6902 JSON Patch（对象顺序无关），`apply_json_patch` / `apply_json_patch_text` 把 patch 回放到文档，闭环可逆；已修复 JSON Pointer 转义、hunk 体中 `---`/`+++`、省略计数的 hunk 头、git 路径前缀等边界问题
- **多文件树 diff**：`diff_trees` / `render_tree_patch` / `apply_tree_patch` 支持重命名检测的目录级 diff 与 patch 应用
- **行内高亮**：`word_diff` / `word_diff_html` 生成 `<del>/<ins>` 对比；Unicode 感知分词 `tokenize_unicode` / `diff_tokens_unicode` / `word_diff_html_unicode` 让中日韩文本逐字符比较，中英混排不再被当成一整块
- **字符 / token 级 diff**：`diff_chars`、`diff_tokens`、`diff_lines_ignore`（忽略行尾空白与大小写，仍渲染与 patch 真实内容）
- **相似度比率**：`ratio(a, b)` 返回 [0,1] 相似度，类似 Python `difflib.ratio`，CJK 文本同样可用
- **HTML 渲染**：`unified_to_html` 把 unified diff 渲染成 HTML 表格，`diff_html_page` 直接产出带内联样式的完整页面

## 快速上手

```moonbit
import yuzhiblue/moon-diff/src/diff

let a = ["apple", "banana", "cherry"]
let b = ["apple", "blueberry", "cherry"]

let changes = diff(a, b)
// [Equal("apple"), Delete("banana"), Insert("blueberry"), Equal("cherry")]
to_new(changes)  // ["apple", "blueberry", "cherry"]
to_old(changes)  // ["apple", "banana", "cherry"]

// unified diff 渲染 + patch 回放
let patch = to_unified(diff_lines(old_text, new_text), "old.txt", "new.txt", 3)
let result = apply_unified(old_text, patch)  // result == new_text
```

自带 CLI（包路径为 `src/cli`），可直接体验 diff / patch / merge / json / jsonapply / ratio / algo / selftest 全部能力：

```bash
moon run src/cli -- diff "line1\nline2" "line1\nLINE2" --stat
moon run src/cli -- diff "a b" "A  B" --ignore-whitespace --ignore-case
moon run src/cli -- merge "base" "ours" "theirs" --ours
moon run src/cli -- jsonapply '{"a":1}' '[{"op":"replace","path":"/a","value":2}]'
moon run src/cli -- ratio "我爱北京" "我爱南京"
moon run src/cli -- algo "old text" "new text"
```

## 工程与兼容性

CI 在每次 push/PR 上跑 build/test、CLI 示例与基准，另有每周工具链兼容性任务；仓库内 `docs/bench_results.md` 收录了与 Python `difflib` 的基准对比。2026-11-27 实测 MoonBit 1.0 RC（`moonc v1.0.0-rc1`）通过，`native` / `js` / `llvm` 不在支持矩阵内。

## 链接

- GitHub 仓库：https://github.com/yuzhiblue/moon-diff
- mooncakes 包页：https://mooncakes.io/package/yuzhiblue/moon-diff
- 在线 API 文档：https://mooncakes.io/docs/yuzhiblue/moon-diff@0.2.5

## 开源协议

Apache-2.0
