# today-stock-valuation

```yaml
skill: stock-valuation
repo: https://github.com/AlibabaDamo888/today-stock-valuation
for: Today (todayai.cn) local skill
category: finance
what: "美股估值：用收入/利润/EPS 增速、利润率趋势、DCF 三层逻辑估一个合理区间——假设与敏感性要写出来，结论是「贵 / 合理 / 低估」加一句为什么。"
use_when:
  - "「这个价格贵不贵」「按 DCF 算算值多少」"
  - "「这和同行比估值怎么样」"
not_for:
  - "A 股（重点关注美股）"
  - "精确目标价、保证收益"
triggers:
  - "这只股贵吗"
  - "估值多少合理"
  - "帮我做个 DCF"
  - "和同行比贵不贵"
skill_path: ~/.today/skills/user/stock-valuation/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-stock-valuation.git ~/.today/skills/user/stock-valuation
commands:
  - "读 references/upstream-skill.md 的完整流程（yennanliu/InvestSkill）"
input: "股票代码 + 基础数据（或联网取）"
output: "估值区间 + 假设表 + 结论句"
runtime: "纯提示词 + Today 联网"
upstream: https://github.com/yennanliu/InvestSkill
upstream_stars: "309"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [yennanliu/InvestSkill](https://github.com/yennanliu/InvestSkill)（2026-12-28：309 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-stock-valuation.git ~/.today/skills/user/stock-valuation
```

说「帮我给 NVDA 做个估值」，再贴或让它联网查数据。

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词（上游为 Markdown 文档）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[yennanliu/InvestSkill](https://github.com/yennanliu/InvestSkill)

## 许可证

MIT，见 `LICENSE`。
