---
title: Vibe Coding and Connections
author: chgwan
tags: [Tutorial, Note]
media_subpath: "/assets/img/commons"
---

# 简化版 Vibe coding 的中转站使用手册

## 中转站账号

首先请联系管理员，获取你个人的 key。key 不要分享、提交到 Git 或在网络上公开。

### 基本信息

| 项目               | 值                                |
| ------------------ | --------------------------------- |
| Anthropic endpoint | `https://146.56.207.178:58808`    |
| OpenAI endpoint    | `https://146.56.207.178:58808/v1` |
| Gemini endpoint    | `https://146.56.207.178:58808`    |
| key                | `sk` 开头的字符串，由管理员发放   |

### 限额

1. 每人每周暂定 $250，如有需要，说明情况后可联系管理员提高。
2. GLM 相关 API 按半价计费，**推荐优先使用智谱的 API**：一方面支持国产，另一方面很多任务用不上很复杂的模型。
3. 非必要不要使用 `astra` 系列（`gpt-6.2-astra`、`gpt-6-astra`）和 `claude-fable` 系列（`claude-fable-5-2`、`claude-fable-5-1`、`claude-fable-5`），这些旗舰模型很贵，可能很快就会用完你的限额。
4. 用量查看：访问 <https://146.56.207.178:58809>，在 api-key-view 中粘贴个人 key 即可。

### 可用模型

该表不会持续更新，最新支持的模型列表请用自己的 key 查询：

```bash
curl -H "Authorization: Bearer your_api_key" https://146.56.207.178:58808/v1/models
```

截至 2026-12-04，各系列常用及最新模型分组如下。**请照抄 id，包括大小写**（GLM 系列大小写不统一，具体可用 id 与大小写请以 `/v1/models` 实时返回为准）：

| 分组        | model id                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| claude      | `claude-opus-5-5`、`claude-opus-5`、`claude-opus-4-8`、`claude-opus-4-7`、`claude-opus-4-6`、`claude-opus-4-5-20251101`、`claude-opus-4-1-20250805`、`claude-opus-4-20250514`、`claude-opus`、`claude-sonnet-5-5`、`claude-sonnet-5`、`claude-sonnet-4-6`、`claude-sonnet-4-5-20250929`、`claude-sonnet-4-20250514`、`claude-3-7-sonnet-20250219`、`claude-haiku-5-5`、`claude-haiku-4-5-20251001`、`claude-haiku`、`claude-3-5-haiku-20241022`、`claude-fable-5-2`、`claude-fable-5-1`、`claude-fable-5` |
| glm         | `GLM-4.5`、`GLM-4.5-Air`、`GLM-4.6`、`glm-4.7`、`GLM-5`、`GLM-5-Turbo`、`GLM-5.1`、`glm-5.2`、`glm-5.3`、`glm-5.3[1m]`、`glm-5.3-flash`、`glm-5.3-flash[1m]`、`glm-5.4`、`glm-5.4[1m]`                                                                                                                                                                                                                                                                                 |
| gemini      | `gemini-4-neon`（及 `-xhigh`/`-high`/`-medium`/`-low`）、`gemini-4-hydrogen`（及 `-xhigh`/`-high`/`-medium`/`-low`）、`gemini-4-carbon`（及 `-high`/`-medium`/`-low`）、`gemini-pro-orchestrator-neon`、`gemini-pro-orchestrator-argon`、`gemini-3.8-flash-tiered`、`gemini-3-flash`、`gemini-3.5-flash-lite`、`gemini-3.1-flash-lite`、`gemini-3.1-flash-image` |
| gpt / codex | `gpt-6.2-astra`、`gpt-6.2-sol`、`gpt-6.1-sol`、`gpt-6.1-terra`、`gpt-6-astra`、`gpt-6-luna`、`gpt-5.6-sol`、`gpt-5.6-luna`、`gpt-5.6-terra`、`gpt-5.5`、`gpt-image-2.5`、`gpt-image-2.5-flare`、`gpt-image-2.5-sunburst`、`gpt-image-2`、`gpt-image-1.5`、`codex-auto-review`                                                                                                                                                                                          |

> **重要要求（Gemini 系列写代码限制）**：使用 **Gemini 系列模型写代码（coding）仅支持 Antigravity Desktop 或 Antigravity CLI（`antigravity-cli` / `agy`）**，**不要使用其他 coding harness**（如 Claude Code、Codex、Gemini CLI、OpenCode 等）调用 Gemini 系列模型写代码。

除上述 Gemini 写代码限制外，中转站对 `glm`、`gpt`、`claude` 不区分接口，对应 model id 都可以填到下文各工具的模型设置里（如 `<claude_model>`、`<codex_model>`）。

**推荐优先使用 glm、gpt 和 gemini 系列**：

- **智谱 GLM（半价，首选）**：`glm-5.4`（或 `glm-5.4[1m]`、`glm-5.3`）。
- **OpenAI GPT**：`gpt-6.2-sol`（日常写代码主力）、`gpt-6.1-terra`、`gpt-6-luna`（轻量任务）。
- **Google Gemini（仅限 Antigravity Desktop / Antigravity CLI）**：`gemini-4-neon`（写代码主力）、`gemini-4-hydrogen`（快速轻量任务）、`gemini-4-carbon`（复杂架构与深度推理）。
- **Anthropic Claude**：最新为 `claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5`，非必要不建议使用。
- **高价模型提示**：`gpt-6.2-astra` / `gpt-6-astra` 和 `claude-fable` 系列（`claude-fable-5-2`、`claude-fable-5-1`、`claude-fable-5`）消耗极高，请不要高频使用。

### 支持的工具

- 本站支持所有 Z.AI 支持的工具，请参考 [Z.AI supported tools](https://docs.z.ai/devpack/tool/others#step-1-supported-tools)。
- 同样支持所有 CLIProxyAPI 支持的工具，请参考 [CLIProxyAPI supported tools](https://help.router-for.me/agent-client/claude-code.html)。
- **Gemini 系列写代码仅限使用 Antigravity Desktop 或 Antigravity CLI**，不要接入其他 coding harness。

## 工具推荐

按使用场景分为 CLI、VS Code 插件、通用配置管理、桌面端和手机端五类，地址和 key 见上面的「基本信息」。

| 分类         | 推荐工具                            | 适用场景                                                                               |
| ------------ | ----------------------------------- | -------------------------------------------------------------------------------------- |
| CLI          | Claude Code、Codex、Antigravity CLI | 在终端 / 服务器上写代码、跑任务，**vibe coding 首选**（Gemini 写代码仅限后者）         |
| VS Code 插件 | Claude Code、Codex                  | 在编辑器里写代码，可配合 Remote-SSH 使用（不用于 Gemini 系列）                         |
| 通用配置管理 | CC Switch                           | 图形界面统一管理 Claude Code、Codex 等工具的中转站配置，一键切换                       |
| 桌面端       | Antigravity Desktop、Cherry Studio  | Antigravity Desktop 用于 Gemini 系列写代码；Cherry Studio 用于日常聊天、查资料         |
| 手机端       | Cherry Studio、Chatbox、Agora       | 随手提问、查看回答                                                                     |

### CLI

#### Claude CLI

##### 安装

- **官方版本**：需要你有一定的网络技巧。该方法不提供任何支持，出现问题请自行排查。

  ```bash
  curl -fsSL https://claude.ai/install.sh | bash
  ```

  参考链接：<https://code.claude.com/docs/en/overview>

##### 配置

修改 `~/.claude/settings.json`，合并以下字段；没有该文件时请先创建 `~/.claude/` 目录和文件：

```json
{
  "env": {
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "1000000",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "API_TIMEOUT_MS": "3000000",
    "NO_PROXY": "localhost,127.0.0.1,::1",
    "ANTHROPIC_BASE_URL": "https://146.56.207.178:58808",
    "ANTHROPIC_AUTH_TOKEN": "your_api_key"
  },
  "model": "<claude_model>"
}
```

- `ANTHROPIC_BASE_URL` **不要添加 `/v1`**，客户端会自动补全 API 路径。
- `<claude_model>` 推荐填 `glm-5.4`（或 `glm-5.3`、`claude-sonnet-5-5`、`claude-opus-5-5` 等）；**不要在这里填 Gemini 系列模型**（Gemini 写代码请使用 Antigravity Desktop 或下文的 Antigravity CLI）。
- 请一定要设置 `"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"`，防止意外封号。
- 保存后退出已有会话，在新终端中运行 `claude`。

#### Codex CLI

##### 安装

- 安装方法与 Claude Code 类似，但更简单，具体参考 <https://developers.openai.com/codex/cli>。
- 注册一个免费的 ChatGPT 账号。打不开链接的话，需要自行解决网络问题。

##### 配置

先在 Codex 中使用任意 ChatGPT 账号登录，免费账号即可。然后修改 `~/.codex/config.toml`；没有该文件时请先创建 `~/.codex/` 目录和文件。顶层字段要放在 `[model_providers.WAN]` 之前：

```toml
model_provider = "WAN"
model = "<codex_model>" # 推荐 gpt-6.2-sol / glm-5.4，不要填 gemini 系列
model_reasoning_effort = "xhigh"

[model_providers.WAN]
base_url = "https://146.56.207.178:58808/v1"
experimental_bearer_token = "your_api_key" # 替换为在本组中转站中为 Codex 创建的 API Key
name = "WAN"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = true
```

保存后重新启动 `codex`。注意这里的 `base_url` **需要带 `/v1`**；推理强度应按所选模型的支持情况调整；**不要在 Codex 中使用 Gemini 系列模型**。

#### Antigravity CLI

> **硬性要求**：使用 Gemini 系列模型写代码时，**仅支持使用 Antigravity Desktop 或 Antigravity CLI（`agy`）**，禁止使用 Gemini CLI、Claude Code、Codex、OpenCode 等其他 harness 调用 Gemini 系列模型写代码。

##### 安装

- **macOS / Linux**：

  ```bash
  curl -fsSL https://antigravity.google/cli/install.sh | bash
  ```

- **Windows（PowerShell）**：

  ```powershell
  irm https://antigravity.google/cli/install.ps1 | iex
  ```

- 安装完成后运行 `agy --version` 验证。官方文档：<https://antigravity.google/docs/getting-started>

##### 配置

通过中转站使用 Antigravity CLI（`agy`）时，推荐使用**自定义模型网关模式（`AGY_LLM_GATEWAY_*`）**——无需登录 Google 账号，也无需在 `settings.json` 中手动配置 `modelProvider` 或 `customModelsConfig`。

1. 在 `~/.bashrc` 或 `~/.zshrc` 中添加以下环境变量并执行 `source` 使其生效：

   ```bash
   export AGY_LLM_GATEWAY_URL="https://146.56.207.178:58808"
   export AGY_LLM_GATEWAY_API_KEY="your_api_key"
   export AGY_LLM_GATEWAY_MODELS="gemini-4-neon-xhigh,gemini-4-neon-high,gemini-4-neon-medium,gemini-4-neon-low,gemini-4-hydrogen-xhigh,gemini-4-hydrogen-high,gemini-4-hydrogen-medium,gemini-4-hydrogen-low,gemini-4-carbon-high,gemini-4-carbon-medium,gemini-4-carbon-low,gemini-pro-orchestrator-neon,gemini-pro-orchestrator-argon,gemini-3.8-flash-tiered,gemini-3-flash,gemini-3.5-flash-lite,gemini-3.1-flash-lite"
   ```

   Windows（PowerShell）对应写法（可写入 `$PROFILE`）：

   ```powershell
   $env:AGY_LLM_GATEWAY_URL = "https://146.56.207.178:58808"
   $env:AGY_LLM_GATEWAY_API_KEY = "your_api_key"
   $env:AGY_LLM_GATEWAY_MODELS = "gemini-4-neon-xhigh,gemini-4-neon-high,gemini-4-neon-medium,gemini-4-neon-low,gemini-4-hydrogen-xhigh,gemini-4-hydrogen-high,gemini-4-hydrogen-medium,gemini-4-hydrogen-low,gemini-4-carbon-high,gemini-4-carbon-medium,gemini-4-carbon-low,gemini-pro-orchestrator-neon,gemini-pro-orchestrator-argon,gemini-3.8-flash-tiered,gemini-3-flash,gemini-3.5-flash-lite,gemini-3.1-flash-lite"
   ```

2. 在项目目录中运行 `agy` 启动（默认使用列表第一项 `gemini-4-neon-xhigh`）：

   - 会话内使用 `/model` 直接选择模型及思考强度（如 `Gemini 4 Neon (XHigh)`、`Gemini 4 Hydrogen (High)`、`Gemini 4 Carbon (High)`、`gemini-pro-orchestrator-neon` 等）。
   - 启动时也可直接指定模型，例如 `agy --model gemini-4-neon-xhigh` 或 `agy --model gemini-pro-orchestrator-neon`。
   - 运行 `agy models` 可查看当前网关模式下生效的模型列表。

- **不要使用**未在中转站配置裸名别名的后缀模型（如 `gemini-3.8-flash-high`）或已下线模型（如 `gemini-4-argon`、`gemini-pro-orchestrator`）。
- **不要使用 `GEMINI_API_KEY` + `"modelProvider": "gemini"` 模式**：该模式会发送中转站无法识别的默认模型 ID，且思考档位容易异常；如果之前配置过，请从 `~/.gemini/antigravity-cli/settings.json` 中移除 `modelProvider` 与 `customModelsConfig`。

### VS Code 插件

在 VS Code 扩展市场搜索安装 **Claude Code** 或 **Codex** 插件。插件与各自 CLI 共用同一份配置（`~/.claude/settings.json` / `~/.codex/config.toml`），按上面 CLI 部分配置好即可，无需重复设置。通过 Remote-SSH 连到所内服务器时，插件读取的是服务器上的配置。使用 Gemini 系列写代码时请直接使用 **Antigravity Desktop** 或 **Antigravity CLI**，不要在 Claude Code / Codex 或其他第三方插件中调用 Gemini 模型。

### 通用配置管理：CC Switch

不想手动改 `settings.json` / `config.toml` 的话，可以用 CC Switch。它是开源的桌面应用，在图形界面里统一管理 Claude Code、Claude Desktop、Codex 等工具的 provider，一键切换，并且只改 endpoint、key 和 model，不动 MCP、hooks 等其他设置。

CC Switch 只修改**本机**的配置文件。在服务器上使用 CLI 时，仍需按上面 CLI 部分手动配置。另外请注意，**不要通过 CC Switch 将 Gemini 系列模型配置到 Claude Code、Codex、Gemini CLI 或 OpenCode 中写代码**（Gemini 写代码仅支持 Antigravity Desktop / Antigravity CLI）。

#### 安装

- 项目主页：<https://github.com/farion1231/cc-switch>
- Windows：在 [Releases](https://github.com/farion1231/cc-switch/releases) 下载 `.msi` 安装包或便携版 `.zip`。
- macOS：`brew install --cask cc-switch`，或在 Releases 下载 `.dmg`。
- Linux：在 Releases 下载 `.deb`、`.rpm` 或 `.AppImage`（需要 Ubuntu 22.04+ / Debian 12+ 等较新的发行版）。

#### 添加中转站

1. 在左侧栏选择要配置的工具（如 Claude Code 或 Codex），点右上角 **+** 添加 provider，选择自定义配置。
2. 填写连接信息，API Key 填自己的 key，model 填「可用模型」中对应的 model id（推荐 `glm-5.4`、`gpt-6.2-sol` 等，**不要填 Gemini 系列**）：
   - Claude Code：endpoint 填 `https://146.56.207.178:58808`，**不要加 `/v1`**。
   - Codex：endpoint 填 `https://146.56.207.178:58808/v1`。
3. 编辑器会预览切换后的配置文件。对照上面 CLI 部分检查一遍，Claude Code 请确认 `env` 中有 `"CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1"`。
4. 选中该 provider 点 **Enable** 生效。Claude Code 立即生效；Codex 需要重启终端或 `codex`；Claude Desktop 需要完全退出后重新打开。

provider 卡片上的连通性检测只检查地址能否访问，不检查 key 和 model id 是否正确。

### 桌面端

#### Antigravity Desktop

使用 Gemini 系列模型写代码的桌面端方案（支持 macOS、Windows 和 Linux），与 **Antigravity CLI** 同为 Gemini 系列写代码唯二支持的客户端。

- **下载安装**：<https://antigravity.google/download>
- **官方文档**：<https://antigravity.google/docs/getting-started>
- **中转站接入**：支持自定义模型网关接入，Gemini endpoint 填 `https://146.56.207.178:58808`（不要加 `/v1` 或 `/v1beta`），API Key 填个人 key；如通过命令行 / 环境变量启动，可直接复用上面 Antigravity CLI 部分的 `AGY_LLM_GATEWAY_*` 配置（认证文档参考 <https://antigravity.google/docs/install>）。
- **模型选择**：支持 `Gemini 4 Neon`、`Gemini 4 Carbon`、`Gemini 4 Hydrogen` 及 `Orchestrator`（自动规划 + 执行协作模式），详见 <https://antigravity.google/docs/models>。

#### Cherry Studio

只聊天、不写代码的话，用 Cherry Studio 最快，支持 Windows、macOS 和 Linux。

##### 安装

- 下载安装：<https://cherryai.com.cn/>
- 官方教程：<https://docs.cherryai.com.cn/pre-basic/providers/providers>

##### 添加中转站

1. 左下角点击「设置」，进入 **Model Provider**，在供应商列表底部点 **+ Add Provider**。
2. 在弹出的 **Add Custom Provider** 里，Provider Name 填任意名字（例如 `WAN`），API Key 填自己的 key。
3. **Endpoint settings** 里填 **Anthropic** 一栏：`https://146.56.207.178:58808`，下方会提示 Request path 为 `.../v1/messages`；如果用 **OpenAI** 一栏，则填 `https://146.56.207.178:58808/v1`。
4. 点 **Add** 保存，回到该供应商页面，点右上角 **Sync models** 同步模型列表。
5. 点右上角 **Add all models** 添加全部模型。

##### 设置默认模型

在「默认模型 / Default Model」里选常用模型（如 `glm-5.4`、`gpt-6.2-sol`、`gemini-4-neon`）。**请不要选择 `Fable` 系列（`claude-fable-5-2`、`claude-fable-5` 等）和 `astra` 系列（`gpt-6.2-astra`、`gpt-6-astra` 等）作为默认模型**，这两类模型特别贵，消耗非常大；其他模型可以任意选择。

#### Codex / Claude 原生 App

两者均支持第三方 provider：Codex 的配置方法与上面 CLI 的 Codex 部分类似；Claude 可以参考[这篇教程](https://docs.qcode.cc/en/docs/ide/claude-desktop)。其他具体用法请自行搜索。

### 手机端

#### Cherry Studio

Cherry Studio 也有手机版，支持 iOS 和 Android，添加中转站的方法与桌面端类似。

- Google Play：<https://play.google.com/store/apps/details?id=com.cherryai.cherrystudio_app>
- App Store：<https://apps.apple.com/us/app/cherry-studio-ai-workstation/id6809783714>

#### Chatbox

Chatbox 支持 iOS 和 Android，可以添加自定义 API，适合在手机上随手提问，但体验一般。

1. 下载安装：<https://chatboxai.app/>，iOS 在 App Store 搜索 Chatbox，Android 从官网下载。
2. 进入「设置」→「模型提供方」，添加自定义提供方，API 模式选 **OpenAI API 兼容**。
3. API Host 填 `https://146.56.207.178:58808`，API Path 保持 `/v1/chat/completions`，API Key 填自己的 key。
4. 获取模型列表，或手动填入上面「可用模型」中的 model id，保存后即可使用。

#### Agora

Agora 是开源的 Android 客户端（仅 Android），自带密钥接入多家模型，自定义端点支持 OpenAI 兼容和 Anthropic 协议。

1. 下载安装（任选其一）：
   - Google Play：<https://play.google.com/store/apps/details?id=com.newoether.agora>
   - F-Droid：<https://f-droid.org/packages/com.newoether.agora/>
   - GitHub Releases：<https://github.com/newo-ether/Agora/releases>
2. 从对话侧栏打开「Settings」→「Providers」，添加自定义端点：
   - 选 **Anthropic** 协议时，Base URL 填 `https://146.56.207.178:58808`。
   - 选 **OpenAI 兼容** 协议时，Base URL 填 `https://146.56.207.178:58808/v1`。
   - API Key 填自己的 key。
3. 在「Models」里同步并启用需要的模型，**不要启用 `Fable` 系列和 `astra` 系列**。
4. 在聊天界面底栏选择模型，即可开始对话。
