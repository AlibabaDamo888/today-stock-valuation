---
name: stock-valuation
description: "美股估值：用收入/利润/EPS 增速、利润率趋势、DCF 三层逻辑估一个合理区间——假设与敏感性要写出来，结论是「贵 / 合理 / 低估」加一句为什么。用户说「这只股贵吗」时用。"
metadata:
  version: "today.1"
  today:
    category: finance
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, WebFetch"
---

# stock-valuation（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「这个价格贵不贵」「按 DCF 算算值多少」
- **用**：「这和同行比估值怎么样」
- **不用**：A 股（重点关注美股）
- **不用**：精确目标价、保证收益

## 怎么做

1. 列基础数据：现价、市值、收入与 EPS 增速、利润率、现金流、负债、股数（你贴或联网取）。
2. DCF：保守 / 中性 / 乐观三档，写明增速、折现率、终值假设，并给敏感性表（增速×折现率）。
3. 相对估值：与 3–5 个同行的 PE/PS/PEG 比；给「哪个假设最容易被推翻」。

## 规则

- 每个关键假设必须可见、可改。
- 不下「买卖」指令。
