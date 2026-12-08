# 秋风 pi 配置手册

在线地址：<https://pibook.akikaze.top/>

本仓库用于在多台设备上复刻同一套 pi 工作环境，覆盖 Windows 计算机、Linux 服务器与安卓手机。

复刻目标并非「安装一个可用的 pi」，而是保持一致的工作环境：

| 项目 | 内容 |
|---|---|
| 模型 | 默认 `deepseek-flash`，思考等级 `high`，含自定义 `models.json`（deepseek 自定义模型 + 阿里云百炼 MaaS） |
| 界面 | dark 主题、fullscreen TUI、隐藏思考块 |
| 扩展 | 5 个 npm 扩展（含 `pi-plan-mode`）+ 自写扩展 `timestamp` |
| 规划模式 | `/plan` 只读规划：禁编辑、可提问、计划审阅后才进入实现 |
| Skills | `officecli`、`browser-use`，仅 Windows 部署 |
| 联网工具 | `web_search` / `web_fetch`（Tavily 扩展，需 `TAVILY_API_KEY`） |
| 规范 | 全局 `AGENTS.md` 工作规范 |

手册以 Pi `1.8.0` 为安装基线，要求 Node.js `22.19.0` 或更高版本。

以下内容不参与迁移：会话记录（`sessions/`）、登录凭据（`auth.json`）、项目信任列表（`trust.json`）、设备标识和已读更新记录、`fd` 与 `rg` 可执行文件。

## 目标设备

| 设备 | 文档 | 前置条件 | 预计耗时 |
|---|---|---|---|
| Windows 10 / 11 | [windows.md](windows.md) | Node.js ≥ 22.19.0、Git | 约 20 分钟 |
| Linux 服务器（Ubuntu / Debian） | [linux.md](linux.md) | Node.js ≥ 22.19.0、sudo 权限、Git | 约 15 分钟 |
| 安卓手机（Termux） | [android.md](android.md) | Termux（F-Droid 发行版）、Node.js ≥ 22.19.0、Git | 约 20 分钟 |

三份文档采用统一结构：**前置准备 → 安装 fd 与 ripgrep → 安装 pi → 部署配置 → 补齐依赖 → 登录 → 验收**。出现异常时，参见各页「常见问题」章节。

平台差异：`browser-use` 和 `officecli` 只在 Windows 部署，Linux 和安卓均不部署这两个 skill；`powershell` 工具也只在 Windows 配置中启用。

## 仓库结构

```
pi-handbook/
├─ README.md                 # 本页
├─ windows.md / linux.md / android.md
├─ index.html                # docsify 站点入口
├─ _sidebar.md               # 站点左侧导航
├─ docsify/                  # 本地化的 docsify 运行时与主题，不依赖外部 CDN
├─ deploy/                   # 站点部署说明（Cloudflare Pages）
└─ config/
   ├─ settings.windows.json  # Windows 使用，defaultTools 含 powershell
   ├─ settings.unix.json     # Linux / Termux 使用，defaultTools 不含 powershell
   ├─ pi-plan-mode.windows.json   # Windows 的 /plan 配置，含 powershell
   ├─ pi-plan-mode.unix.json      # Linux / Termux 的 /plan 配置，已去掉 powershell
   └─ agent/                 # 目录结构对应 ~/.pi/agent/
      ├─ models.json
      ├─ pi-cc-extensions.json
      ├─ AGENTS.md
      ├─ extensions/         # timestamp.ts
      └─ skills/             # officecli、browser-use（仅 Windows 部署）
```

`config/agent/` 中的文件按相对路径部署到 `~/.pi/agent/`。各平台文档只复制该平台使用的文件，不整目录覆盖。

### 从旧版配置升级

1. 确认旧任务已结束，退出 Pi 并备份 `~/.pi/agent/`。如果已有仓库副本，先更新到新版，不用重新克隆。
2. 如果 `~/.pi/agent/extensions/work-mode.ts` 仍在，把它移出扩展目录。若 `pi list` 仍列出 `npm:@tintinweb/pi-tasks`，运行 `pi remove npm:@tintinweb/pi-tasks`；已经不在列表里就跳过。
3. 参照对应平台的模板，逐字段合并 `settings.json`：从 `packages` 移除 `vendor/pi-subagents`（Windows 旧版使用反斜杠），保留自己的模型、扩展和运行状态。把 `pi-cc-extensions.json` 的 `enableSubagentAutocomplete` 设为 `false`，并将 `AGENTS.md` 的旧工作模式与角色规则替换为新版的「验证」段，保留个人内容。其他文件按需对照合并，不要直接覆盖已定制的配置。
4. 重启 Pi，用 `pi list` 核对旧包已不在列表里，再确认 `/plan` 可用。旧 `subagents.json`、`tasks-config.json`、vendor 副本和附带的角色定义可以留作备份，不影响新版；不用清理会话或自行添加的角色。

## 三项前提

**一、凭据不入库。** 所有密钥都不在仓库里，需每台设备自行配置，共四项：

| 凭据 | 形式 | 作用范围 | 配置方式 |
|---|---|---|---|
| DeepSeek API Key | 交互登录，存 `auth.json` | 默认模型 `deepseek-flash` | 启动 `pi` 后 `/login` |
| OpenAI Codex | OAuth，存 `auth.json` | `gpt-6.2-sol`、`gpt-6.1-sol`、`gpt-6.1-terra` | `/login` 走浏览器授权 |
| `DASHSCOPE_API_KEY` | 环境变量 | 阿里云百炼两个模型 | 各平台文档「登录与环境变量」 |
| `TAVILY_API_KEY` | 环境变量 | `web_search`、`web_fetch` 两个联网工具 | 同上 |

未配置时仅对应能力不可用（模型列不出来、工具报错），不影响 pi 启动与其他功能。

**二、`settings.json` 分为两份。** Windows 版本的 `defaultTools` 多出 `powershell` 工具，Linux 与 Termux 环境不具备该工具。各平台文档已指明对应文件，请勿混用。

**三、两个环境变量需在目标设备自行设置。** `DASHSCOPE_API_KEY` 与 `TAVILY_API_KEY` 只以变量名形式出现在配置里（`models.json` 与 Tavily 扩展），具体值不入库。设置方法见各平台文档，切勿写进仓库或脚本。

## 配置变更后的同步流程

以仓库模板为起点，逐文件、逐字段合并 `~/.pi/agent/` 中需要跨设备复用的改动，不把本机文件整份覆盖进仓库：

- `settings.json`：只同步需要共享的偏好和 `packages` / `enabledModels` 条目。`deviceId`、`lastChangelogVersion` 和 `extensionChangelogVersions` 由 Pi 在各设备维护，不入库；已读版本也不等于扩展版本锁。
- `models.json`、`AGENTS.md` 和扩展配置：只合并通用设定，个人设备信息、个人模型（如本机单独使用的 OpenRouter 模型）和凭据留在本机。`extensions/` 与 `skills/` 按文件审查，仅同步明确需要发布的文件，不复制停用副本或整个目录。
- Windows 和 Unix 两份 `settings`、两份 `pi-plan-mode` 配置里的通用修改应同时更新；`powershell` 只留在 Windows 模板里。

提交前用 `git status --short` 和 `git diff` 检查实际改动，避免把私有配置、备份或已停用的扩展带入公开仓库。
