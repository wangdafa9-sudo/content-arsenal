# 技能清单 · Skills Catalog

安装位置：`~/.workbuddy/skills/<技能名>/`（用户级，跨项目会话可用）。
安装方式：复制源仓库中对应技能目录（保留 `SKILL.md`、许可文件与配套资源），WorkBuddy 启动新会话时自动索引。
安装日期：2026-12-22

## 已安装

| 技能名 | 来源 | 一句话作用 | 典型触发 |
|---|---|---|---|
| `canvas-design` | anthropics/skills | 先立"设计哲学"，再用代码在画布上生成 PNG / PDF 视觉作品，附 60+ 开源字体（OFL 许可） | 「做一张海报 / 封面 / 艺术画」 |
| `algorithmic-art` | anthropics/skills | 用 p5.js 写生成艺术：流场、粒子、噪声，输出可交互 HTML + 种子可复现 | 「生成艺术 / 算法艺术 / 粒子动画」 |
| `theme-factory` | anthropics/skills | 10 套成品配色+字体主题（极简、森林、深海、科技等），可套到幻灯片 / 文档 / 落地页，也能现做新主题 | 「给这份 HTML/PPT 换主题」 |
| `doc-coauthoring` | anthropics/skills | 三阶段文档共创流程：收集上下文 → 逐节打磨 → 读者视角测试，专治长文 / 方案 / 规格书 | 「一起写个方案 / 文档 / 技术规格」 |
| `frontend-design` | anthropics/skills | 前端美学指导：配色、字体、版式的有意选择，避免"AI 模板脸" | 「做一个有设计感的页面」 |
| `taste-copywriting` | Leonxlnx/taste-skill | 界面与落地页文案规范：三秒读懂、按钮命名、错误提示、数据表述不编造 | 「写落地页文案 / 改按钮和报错文案」 |

## 安装前的安全审查

对每个技能目录做了可执行文件扫描（`*.sh *.bat *.ps1 *.py *.js *.mjs *.exe`）：

- `canvas-design`：仅 Markdown、字体 `.ttf` 与 OFL 许可文件，无可执行脚本
- `theme-factory`：仅 Markdown 与 1 个示例 PDF，无可执行脚本
- `doc-coauthoring`：仅 1 个 `SKILL.md`，无可执行脚本
- `frontend-design`：仅 `SKILL.md` + 许可文件，无可执行脚本
- `taste-copywriting`：仅 1 个 `SKILL.md`，无可执行脚本
- `algorithmic-art`：含 1 个 `templates/generator_template.js` —— 这是给生成艺术作品用的 p5.js 模板，不会被自动执行

## 暂未安装

- `design-taste-frontend`（Leonxlnx/taste-skill 的完整版）：依赖一整套 Node 脚本（`scripts/*.mjs` 做本地样式拟合与浏览器检查）和大量示例资产，且带 Claude Code 的 Stop hook 配置，与本环境不完全兼容；其纯文案部分已通过 `taste-copywriting` 吸收。后续需要再做完整移植。
- `anthropics/skills` 中的 `docx / pptx / xlsx / pdf` 等：WorkBuddy 内置同名的更完整技能（`workbuddy-docx`、`workbuddy-pptx` 等），避免路由冲突不重复装。

## 使用说明

- WorkBuddy 在新会话中会扫描技能列表；说出技能名或对应任务即可触发。
- 技能是"方法论 + 规范"，不会自行联网或调用外部 API；实际产出仍由会话中的工具完成。
- 要更新某个技能：重新从源仓库复制目录覆盖即可；要卸载：删除 `~/.workbuddy/skills/<技能名>/`。
