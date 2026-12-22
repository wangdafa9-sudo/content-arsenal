# RedInk（红墨）本地部署手册

> 开源小红书图文生成器：一句话 → 智能大纲 → 封面 + 内容页 + 标题/正文/标签。
> 上游：[HisMax/RedInk](https://github.com/HisMax/RedInk)（v1.4.x，25k+ star）
> 许可：**CC BY-NC-SA 4.0**，个人学习/非商业可用，商用需联系作者授权。

## 本地状态

| 项 | 值 |
|---|---|
| 代码位置 | 工作区 `RedInk/`（跳过上游 `images/` 截图目录，其余 158 个源文件齐全） |
| 运行环境 | Windows + 便携 Python 3.13（`.venv` 虚拟环境） |
| 后端依赖 | flask、flask-cors、python-dotenv、google-genai、pyyaml、requests、pillow |
| 前端 | Vue 3 + Vite 5，`frontend/` |
| 服务端口 | 12398（后端 Flask；存在 `frontend/dist` 时同时托管静态页面） |

## 启动

```bash
cd RedInk

# 1. 生成配置文件（首次）
cp text_providers.yaml.example text_providers.yaml
cp image_providers.yaml.example image_providers.yaml

# 2. 启动后端（Windows Git Bash 路径）
.venv/Scripts/python.exe -m backend.app
# → http://localhost:12398
```

前端开发模式（可选）：

```bash
cd RedInk/frontend
npm install && npm run build     # 产物在 frontend/dist，后端会自动托管，单端口访问
# 或 npm run dev → http://localhost:5173
```

## 需要配置的 API Key

项目本身是空壳，真正出图需要两类模型：

**文本模型**（`text_providers.yaml`）—— 生成大纲、文案、标签：

```yaml
active_provider: gemini            # 或 openai / 任意 OpenAI 兼容接口
providers:
  gemini:
    type: google_gemini
    api_key: AIza...               # ← 填你的 Google AI Studio Key
    model: gemini-2.5-flash        # 官方示例为 gemini-2.0-flash
  openai:
    type: openai_compatible
    api_key: sk-...                # 也可用通义千问/豆包/OneAPI 等兼容接口
    base_url: https://api.openai.com/v1
    model: gpt-4o
```

**图片模型**（`image_providers.yaml`）—— 生成封面与内容页：

```yaml
active_provider: gemini
providers:
  gemini:
    type: google_genai
    api_key: AIza...
    model: gemini-3-pro-image-preview   # Nano Banana Pro
    high_concurrency: false             # GCP 试用号务必 false，避免限流
```

也可以启动后直接在 Web 界面的**设置页**可视化配置（推荐，Key 会脱敏显示）。

## 使用流程

1. 打开页面输入一句话主题（如"秋冬通勤穿搭 5 套"）。
2. 等待 15–30 秒生成大纲 → 可逐页编辑文案、调整顺序、给每页写画面描述。
3. 一键生成封面 → 再批量生成内容页 → 单页不满意可单独重绘。
4. 自动生成标题、正文、标签，支持导出图片与历史记录。

## 已验证 / 待办

- [x] 源码拉取（GitHub API + jsDelivr 混合通道，绕开本地代理不稳）
- [x] 虚拟环境 `.venv`（Python 3.13）+ 后端依赖安装（阿里云 PyPI 镜像）
- [x] 前端 `npm install` + `vite build` 成功，产物在 `frontend/dist`（3.0 MB）
- [x] 后端启动成功：`/api/health` → `{"success": true}`，`/` 返回构建后的首页，`/api/config` 正常
- [x] 上游单元测试：26 passed in 4.04s
- [ ] 填入**真实** API Key，跑通一次完整生成（需要你提供 Key）

> 注意：启动日志里显示"API Key 已配置"只是因为模板里写着占位符 `sk-xxxx` / `AIza...`，不是真 Key。请到 Web 界面「设置」页替换成自己的，或直接改 `RedInk/text_providers.yaml`、`RedInk/image_providers.yaml`。

## 踩坑记录（Windows）

- 本地到 GitHub 的直连和代理都不稳定（`CONNECT tunnel failed, 502`），用 Python 走 `api.github.com` + `jsDelivr` CDN 混合拉取源码解决。
- 默认 PyPI 源解析大包（google-genai）极慢且超时，改用 `-i https://mirrors.aliyun.com/pypi/simple/`；npm 用 `--registry=https://registry.npmmirror.com`。

## 已知注意

- 上游 `start.bat` / `scripts/start-windows.bat` 两个启动脚本未取到（CDN 不提供），用上面的手动命令即可，效果相同。
- 生成的图片与历史记录写在 `RedInk/output/`、`RedInk/history/`（已在 `.gitignore` 规则中排除 Key 配置）。
- 本项目对 API 配额敏感，高并发开关默认关闭。
