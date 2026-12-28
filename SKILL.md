---
name: daily-60s
description: "接 60s 免费公开接口：每日 60 秒读世界、微博/知乎/抖音热榜、油价金价汇率、天气、翻译等。要热点和行情快照时用。用户说「今天有什么新闻」时用。"
metadata:
  version: "today.1"
  today:
    category: news
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# daily-60s（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：「今天有什么大事」——每日 60s 新闻
- **用**：看热榜（微博/知乎等）
- **用**：查油价、金价、汇率、天气
- **不用**：深度分析或长篇报道
- **不用**：需要登录、下单、代购的事

## 怎么做

1. 用 Today 联网能力请求接口，如 `https://60s.viki.moe/v3/60s`（每日新闻）、`/v3/hot` 或对应榜单路径；不带 key。
2. 把结果按「日期 / 条目 / 来源」整理成中文简报，挑 5–10 条重点。
3. 接口不通就直说，不编新闻。

## 规则

- 只转述接口返回的内容；接口挂了或字段缺就说没取到。
- 热榜只报榜单本身，不推断真假，不引申。「热搜」≠事实。
