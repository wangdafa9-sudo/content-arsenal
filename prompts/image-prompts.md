# 出图提示词模板 · Image Prompts

配套技能：`canvas-design`（设计哲学）、`frontend-design`（版式）、`taste-copywriting`（文字不编造）。
用法：复制模板，替换 `{}` 中的内容，配合 WorkBuddy 的生图能力直接生成；也可用于 RedInk / GPT-Image / Nano Banana 等模型。

## 通用骨架

```
{主体}，{构图/视角}，{风格/媒介}，{光与色}，{文字排版要求}，{画幅比例}
```

三条铁律：
1. **文字单独写清楚**：中文标题用「」，标明字体气质（如「粗黑体标题"三步搞定"」），并声明"文字必须准确清晰、无错字"。
2. **一张图只讲一个主体**：元素越多越容易崩，装饰性元素用"少量""克制"限定。
3. **正面描述代替否定词**：写"画面干净留白"比"不要杂乱"更有效。

---

## 1. 小红书封面（3:4 竖版）

```
为一篇讲「{主题}」的小红书笔记生成封面图，3:4 竖版。
画面：{场景描述，如 清晨书桌一角，阳光透过百叶窗}，{人物或主体}自然入镜，生活感、真实摄影质感。
文字：顶部大标题「{6-10字钩子标题}」，粗体无衬线，颜色与背景形成强对比；下方小字副标题「{补充信息}」，字号明显小于主标题。
配色：{色系，如 奶油白 + 焦糖棕}，整体统一；画面干净，留白充足，文字准确清晰无错字。
```

## 2. 知识卡片 / 信息图（3:4 或 1:1）

```
一张极简信息图卡片，主题「{主题}」，知识科普风格。
布局：顶部为标题区「{标题}」，主体竖向排列 {3-5} 个编号要点，每个要点由「短标题 + 一行解释」组成，要点之间用细线或色块分隔。
风格：扁平矢量插画 + 清晰的网格排版，配色不超过 3 种（主色 {#色值}、辅色 {#色值}、背景 {#色值}）。
文字必须准确可读、无错字；中文排版对齐工整；留白充足。
```

## 3. 海报（2:3 竖版，配合 canvas-design）

```
一张 {主题/活动名称} 的概念海报，2:3 竖版。
设计哲学：{一句话定调，如「用冷暖撞色表达理性与冲动的拉扯」}。
构图：{大留白 + 底部压重心 / 对角线构图 / 中心放射}，只保留一个视觉主体：{主体意象}。
媒介与质感：{丝网印刷颗粒感 / 金属渐变 / 手工剪纸 / 素描写实}。
文字：主标题「{标题}」，{字号与位置}；副信息「{时间/地点/一句话}」放在角落，克制不抢戏。
整体高级、克制、有记忆点，避免元素堆砌。
```

## 4. 产品 / 功能展示图（16:9 或 4:3）

```
{产品名称} 的产品展示图，{角度，如 45° 侧俯视}，置于 {场景或纯色台面} 上。
光线：柔光箱主光 + 侧面轮廓光，材质细节清晰；景深浅，背景干净虚化。
风格：商业摄影质感，高级低饱和；构图三分法，主体偏左/偏右留出文案空间。
右下角可放小字标识「{品牌/一句话}」，字号克制。
```

## 5. 社交媒体配图 · 氛围向（1:1）

```
表达「{情绪/概念，如 周日下午的松弛感}」的氛围图，1:1。
场景：{具体生活场景}，无人物正面出镜 / 背影入镜；胶片颗粒，柔和暖调，轻微过曝边缘。
情绪关键词：{松弛、安静、怀旧}；画面留出 {上/下}方干净区域用于叠加文案。
```

---

## 风格词库（替换「风格」一项即可换肤）

| 风格 | 检索词 |
|---|---|
| 极简杂志 | editorial minimal, generous whitespace, grid layout, Helvetica |
| 日系生活 | soft daylight, film grain, low saturation, candid, Fuji color |
| 粗野主义海报 | brutalist poster, heavy grotesk type, high contrast, raw texture |
| 复古印刷 | risograph, screen-print texture, limited 2-color palette, halftone |
| 3D 质感 | clean 3D render, soft studio light, clay / glass material, bento grid |
| 国潮新中式 | ink wash accent, vermilion + ink black + gold, paper texture, seal stamp |
| 蒸汽波 / Y2K | chrome gradient, blurry glow, purple-pink, retro UI elements |
| 手账拼贴 | paper cut-out, washi tape, doodle arrows, scrapbook collage |

## 相关资源

- [jamez-bondos/awesome-gpt4o-images](https://github.com/jamez-bondos/awesome-gpt4o-images)：大量案例 + 原始提示词，适合找灵感后按上面骨架改写
- [wuyoscar/GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill)：GPT-Image 提示词图库与命令行
- [Evolink-AI/awesome-gpt-image-2-API-Prompts](https://github.com/Evolink-AI/awesome-gpt-image-2-API-Prompts)：提示词合集
- [HisMax/RedInk](https://github.com/HisMax/RedInk) 的 `backend/prompts/`：小红书大纲 / 正文 / 封面图的完整提示词写法，值得对照
