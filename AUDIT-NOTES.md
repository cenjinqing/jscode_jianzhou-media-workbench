# 备份备注（见舟自媒体运营工作台）

> 本文件由备份流程自动添加，记录来源、审计结论与风险点，不代表安全背书。

## 基本信息

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/tangchengjiao/jianzhou-media-workbench |
| 备份仓库 | https://github.com/cenjinqing/jscode_jianzhou-media-workbench |
| 关系 | fork，默认分支 **master** |
| 许可证 | Apache-2.0（另有 `NOTICE`、`THIRD_PARTY_NOTICES.md`） |
| 星标 / fork | 305 / 91（2026-12-11 查询） |
| 体积 | 29.5 MB（293 个文件） |
| 语言 | Python（FastAPI 后端）＋ 单页前端 |
| 创建 / 最近推送 | 2026-10-24 / 2026-11-25 |

## 它是做什么的

**见舟自媒体运营工作台**：本地优先的自媒体运营工具，覆盖 AI 内容创作、视觉/封面制作、渠道运营与数据复盘。后端是 FastAPI，前端是单页应用，整机默认只监听本机。

## 目录结构

- `app.py` — 单一启动入口，默认 `http://127.0.0.1:8741`，可用 `JIANZHOU_PORT` / `JIANZHOU_HOST` 覆盖
- `app/` — 25 个模块：`api/`、`db.py`、`scheduler.py`、`jobs.py`、`providers.py`、`image_provider.py`、`wechat_official.py`、`radar_sources.py`、`datasource.py`、`benchmarks.py`、`secret_store.py`、`text_quality.py`、`cover_cache.py` 等
- `frontend/` — `index.html` + `assets/`
- `scripts/` — 20 个自检/审计/E2E 脚本
- `packaging/` — `pyinstaller.spec`、`build_windows.ps1`、`build_macos.sh`、`安装FFmpeg（可选）.cmd`、打包说明
- `docs/` — 大量界面与审计截图（121 张 png）
- `.github/workflows/build-macos.yml` — 仅 macOS 构建
- 根目录另有 `见舟工作台-新手教程包.zip`（2.9 MB）、`运行当前开发版.cmd`、`design-qa.md`

## 审计结论：未发现后门特征

1. **只在本机跑**：`app.py` 中 host 默认 `127.0.0.1`、端口默认 8741；未发现对外暴露逻辑或内网穿透代码。
2. **依赖清白**：`requirements.txt` 仅 `fastapi` / `uvicorn` / `pydantic` / `python-multipart` / `httpx` / `Pillow`；`requirements.lock.txt` 额外含 `pyinstaller` / `pefile` / `macholib` 等**打包工具链**，属构建依赖而非运行期上报组件。
3. **外发只有四个域名，且都是用户自备的 AI / 数据 API**：
   - `dashscope.aliyuncs.com`（阿里百炼，内容生成）
   - `api.openai.com`
   - `api.weixin.qq.com`（公众号渠道）
   - `api.tikhub.io`（第三方数据服务）
   `image_provider.py`、`secret_store.py` **不含任何域名**；未发现遥测、埋点或统计 SDK 的调用点。
4. **脚本只探自家服务**：`scripts/run_current_dev.ps1`、`release_acceptance.ps1`、`capture_release_manual.ps1` 全部只访问 `http://127.0.0.1:<port>/` 的 `healthz` 与页面，属验收/截图自检。
5. **打包走标准源**：`packaging/build_windows.ps1` 用 `pip install --index-url https://pypi.org/simple`，无第三方源替换。
6. **装 FFmpeg 是官方 winget 包**：`packaging/安装FFmpeg（可选）.cmd`（562 B）先 `where ffmpeg` 探测，再用 `winget install --id Gyan.FFmpeg.Essentials --exact --accept-package-agreements`，**不下载来路不明的二进制、不提权、不静默改动系统**。用户可完全跳过此步骤。
7. **日志不落敏感信息**：`app.py` 显式把 `httpx` / `httpcore` 日志级别压到 WARNING，注释说明是为了避免把微信短时 token 与 AppSecret 交换写进 `app.log`。这是有意做的安全处理。

## 风险与注意事项（非后门）

1. **凭据在本地**：`secret_store.py`（6.4 KB）负责存放用户自备的 API key / AppSecret。本机凭据安全取决于该存储实现，**未逐行通读**，按本地文件权限保护。
2. **仓库卫生一般**：根目录提交了 2.9 MB 的《新手教程包.zip》和 121 张审计截图，占了 29.5 MB 里的大部分。不影响安全，但更新时会一直携带。
3. **前端是否全本地化未核实**：`frontend/assets/` 中的 JS/CSS 是否引用外部 CDN 未逐文件核验；离线环境需自行确认。
4. **依赖四个外部 API**：不配 key 只能跑演示；配了 key 之后数据会流向对应厂商（这是产品设计，不是隐藏行为）。
5. **默认 `master` 分支**，与常见 `main` 不同，同步时注意。

## 未核实项（如实记录）

- 81 个 `.py` 未逐行通读，采用依赖/域名/脚本/入口四项定点审查；
- `secret_store.py` 的加密实现细节未展开；
- `app/api/` 各路由的鉴权逻辑未逐项验证；
- 仅静态审查，未实际运行。

## 与上游同步

```bash
git remote add upstream https://github.com/tangchengjiao/jianzhou-media-workbench.git
git fetch upstream && git merge upstream/master
```
