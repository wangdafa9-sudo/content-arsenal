# 内容创作军火库 · content-arsenal

> 生成内容之前，先把技能库武装起来。
> 本仓库沉淀我在 WorkBuddy 上可复用的内容生产能力：**技能（Skills）、工具部署（Tools）、提示词模板（Prompts）**。

## 目录

| 路径 | 内容 |
|---|---|
| [`skills/CATALOG.md`](skills/CATALOG.md) | 已安装技能清单：来源、用途、触发时机、安全审查结论 |
| [`prompts/image-prompts.md`](prompts/image-prompts.md) | 可直接套用的出图提示词模板（封面 / 信息图 / 海报 / 产品） |
| [`tools/redink-setup.md`](tools/redink-setup.md) | 开源小红书图文生成器 RedInk 的本地部署记录与使用手册 |

## 当前状态（2026-12-22）

- **技能库**：已安装 6 个内容创作技能到 `~/.workbuddy/skills/`
  - 官方来源 `anthropics/skills`：`canvas-design`、`algorithmic-art`、`theme-factory`、`doc-coauthoring`、`frontend-design`
  - 社区来源 `Leonxlnx/taste-skill`：`taste-copywriting`
- **本地工具**：RedInk（小红书图文生成器）已拉取源码、装好前后端依赖、前端打包完成、后端启动验证通过（`/api/health` 200，26 个单元测试全过）；只差填入你的真实 API Key 就能出图
- **提示词**：沉淀了 4 类中文出图模板 + 风格词库

## 快速上手

```markdown
# 在任意会话里直接点名技能：
"用 canvas-design 帮我做一张关于夏天的海报"
"用 doc-coauthoring 跟我一起写一份产品方案"
"用 theme-factory 给这个 HTML 换一套森林主题"

# 部署好的工具：
cd RedInk && .venv/Scripts/python.exe -m backend.app   # → http://localhost:12398
```

## 选型原则

1. **先技能，后工具**：纯提示词的技能零成本、零依赖，立刻生效；需要 API Key 的重型工具只在确有产出需求时再配。
2. **安全审查前置**：任何第三方技能安装前先扫一遍可执行脚本，纯 Markdown / 资源文件优先。
3. **只留验证过的**：每个条目都实际跑过或读过源码，不收录"看起来能用"的东西。

## 参考链接

- [anthropics/skills](https://github.com/anthropics/skills) — 官方 Agent Skills 公开仓库
- [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) — 提升 AI 出品质感的社区技能
- [HisMax/RedInk](https://github.com/HisMax/RedInk) — 小红书图文生成器（CC BY-NC-SA 4.0，非商用）
- [jamez-bondos/awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images) — 出图案例与提示词灵感库
- [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) — 图像提示词图库 + CLI
- [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) — 一键短视频生成（待部署）
