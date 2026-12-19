---
title: 'MoonDiff — Text Diff & Patch Library for MoonBit'
description: 'A pure MoonBit text diff/patch library: five algorithms (LCS, Myers, Patience, Histogram, Hirschberg), unified patch apply (fuzzy and reverse), 3-way merge, semantic JSON diff with RFC 6902 patch apply, Unicode-aware inline highlighting and multi-file tree diff — zero dependencies.'
pubDate: 2026-10-27
updatedDate: 2026-12-19
tags: ['MoonBit', 'Open Source', 'Diff', 'Algorithms', 'Library']
featured: false
coverImage: '/projects/moon-diff/cover.png'
github: 'https://github.com/yuzhiblue/moon-diff'
lang: 'en'
applicationCategory: 'DeveloperApplication'
operatingSystem: 'Cross-platform'
i18nKey: 'moon-diff'
draft: false
---

## Overview

MoonDiff is a text diff & patch library written in MoonBit, created for the 2026 MoonBit Open Source Competition · August Hackathon.

**Zero dependencies**, fully generic — any type satisfying `Eq` can be compared directly. From the classic LCS to Myers' minimal edit script, from unified patch replay to 3-way merge, and on to RFC 6902 JSON diff / patch and multi-file tree diff, it's all in one package. Current version **0.2.5** ships 63 tests (41 unit + 12 fuzz + 10 edge cases), green on both `wasm` and `wasm-gc`, and adapts to the MoonBit 1.0 RC toolchain.

## Installation

```bash
moon add yuzhiblue/moon-diff@0.2.5
```

```moonbit
import yuzhiblue/moon-diff/src/diff
```

> Since MoonBit 1.0 the library package is `yuzhiblue/moon-diff/src/diff`; the old `yuzhiblue/moon-diff/diff` path no longer applies. The module manifest also moved from `moon.mod.json` to `moon.mod`.

## Features

- **5 diff algorithms**: classic LCS, Myers O(ND), Patience diff, Histogram diff, and linear-space Hirschberg (only O(n+m) memory); `diff_algorithm` trims common prefixes/suffixes before dispatching, speeding up large inputs
- **Unified diff**: `to_unified` produces GNU `diff -u` style output compatible with the standard patch tool; `to_unified_stat` produces `git diff --stat` style summaries
- **Patch application**: exact apply, fuzzy apply (`apply_unified_fuzzy`), reverse apply (`apply_unified_reverse`, like `patch -R`), and +/- flipping (`reverse_unified`)
- **Git-style**: `git_diff_text`, Git blob SHA-1, binary diff — with a from-scratch, fully tested SHA-1
- **3-way merge**: diff3-style conflict markers, with `ours` / `theirs` resolution strategies
- **Semantic JSON diff + apply**: `json_diff_text` emits RFC 6902 JSON Patch (object order-independent), and `apply_json_patch` / `apply_json_patch_text` replay a patch back onto a document, closing the round trip; fixed edge cases in JSON Pointer escaping, `---`/`+++` hunk bodies, omitted-count hunk headers and git path prefixes
- **Multi-file tree diff**: `diff_trees` / `render_tree_patch` / `apply_tree_patch` produce and consume Git-style multi-file patches with rename detection
- **Inline highlighting**: `word_diff` / `word_diff_html` produce `<del>/<ins>` comparisons; Unicode-aware `tokenize_unicode` / `diff_tokens_unicode` / `word_diff_html_unicode` compare CJK text character by character instead of as one opaque blob
- **Character / token-level diff**: `diff_chars`, `diff_tokens`, `diff_lines_ignore` (ignore trailing whitespace and case while still rendering and patching the real content)
- **Similarity ratio**: `ratio(a, b)` returns a [0,1] score, similar to Python's `difflib.ratio`, works on CJK text too
- **HTML rendering**: `unified_to_html` renders a unified diff as an HTML table; `diff_html_page` produces a full standalone page with inline CSS

## Quick Start

```moonbit
import yuzhiblue/moon-diff/src/diff

let a = ["apple", "banana", "cherry"]
let b = ["apple", "blueberry", "cherry"]

let changes = diff(a, b)
// [Equal("apple"), Delete("banana"), Insert("blueberry"), Equal("cherry")]
to_new(changes)  // ["apple", "blueberry", "cherry"]
to_old(changes)  // ["apple", "banana", "cherry"]

// unified diff rendering + patch replay
let patch = to_unified(diff_lines(old_text, new_text), "old.txt", "new.txt", 3)
let result = apply_unified(old_text, patch)  // result == new_text
```

The bundled CLI (package `src/cli`) lets you try every capability — diff, patch, merge, json, jsonapply, ratio, algo and selftest:

```bash
moon run src/cli -- diff "line1\nline2" "line1\nLINE2" --stat
moon run src/cli -- diff "a b" "A  B" --ignore-whitespace --ignore-case
moon run src/cli -- merge "base" "ours" "theirs" --ours
moon run src/cli -- jsonapply '{"a":1}' '[{"op":"replace","path":"/a","value":2}]'
moon run src/cli -- ratio "我爱北京" "我爱南京"
moon run src/cli -- algo "old text" "new text"
```

## Engineering & Compatibility

CI runs build/test, CLI example checks and the benchmark on every push/PR, plus a weekly toolchain-compatibility run; `docs/bench_results.md` records a benchmark against Python `difflib`. Verified on 2026-11-27 with MoonBit 1.0 RC (`moonc v1.0.0-rc1`); `native`, `js` and `llvm` are not part of the supported matrix.

## Links

- GitHub repository: https://github.com/yuzhiblue/moon-diff
- mooncakes package page: https://mooncakes.io/package/yuzhiblue/moon-diff
- Online API docs: https://mooncakes.io/docs/yuzhiblue/moon-diff@0.2.5

## License

Apache-2.0
