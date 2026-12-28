# today-daily-60s

```yaml
skill: daily-60s
repo: https://github.com/AlibabaDamo888/today-daily-60s
for: Today (todayai.cn) local skill
category: news
what: "接 60s 免费公开接口：每日 60 秒读世界、微博/知乎/抖音热榜、油价金价汇率、天气、翻译等。要热点和行情快照时用。"
use_when:
  - "「今天有什么大事」——每日 60s 新闻"
  - "看热榜（微博/知乎等）"
  - "查油价、金价、汇率、天气"
not_for:
  - "深度分析或长篇报道"
  - "需要登录、下单、代购的事"
triggers:
  - "今天有什么新闻"
  - "今日 60 秒"
  - "微博热搜看看"
  - "金价多少"
  - "今天天气"
skill_path: ~/.today/skills/user/daily-60s/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-daily-60s.git ~/.today/skills/user/daily-60s
commands:
  - "联网取 https://60s.viki.moe/v3/60s"
  - "读 references/upstream-skill.md 的接口清单"
input: "无（或想看的榜单/城市/货币对）"
output: "中文简报（新闻 10 条内，或榜单/行情数字 + 时间）"
runtime: "纯提示词 + Today 联网取公开接口（接口文档见 references/upstream-skill.md）"
upstream: https://github.com/vikiboss/60s
upstream_stars: "6,058"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [vikiboss/60s](https://github.com/vikiboss/60s)（2026-12-28：6,058 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-daily-60s.git ~/.today/skills/user/daily-60s
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词（不给脚本）；接口 `https://60s.viki.moe/v3/60s` 实测可通（返回日期 + 新闻列表）。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[vikiboss/60s](https://github.com/vikiboss/60s)

## 许可证

MIT，见 `LICENSE`。
