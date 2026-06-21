<p align="center">
  <h1 align="center">ModelBox</h1>
  <p align="center">用于上下文调试、流量抓包与安全 Mock 的 OpenAI 协议代理</p>
</p>

<p align="center">
  <img alt="Node >=22" src="https://img.shields.io/badge/Node-%3E%3D22-339933?logo=node.js&logoColor=white">
  <img alt="OpenAI Compatible" src="https://img.shields.io/badge/OpenAI-Compatible-0EA5E9">
  <img alt="Modes" src="https://img.shields.io/badge/Modes-mock%20%7C%20passthrough-7C3AED">
</p>

## 为什么用 ModelBox

ModelBox 放在 Agent 和模型服务商之间，让你看到"真正送给模型的内容"。

- 全量请求/响应按 JSONL 落盘，并带 `traceId`
- `mock` 与 `passthrough` 运行时可切换，无需重启
- 保持 OpenAI 兼容接口，不用改客户端调用方式
- 调试上下文时不污染上游模型真实行为
- 内置 Web UI，可视化配置上游服务、浏览流量、查看接入指南

## 功能

| 能力 | 说明 |
|---|---|
| OpenAI 兼容接口 | `POST /v1/responses`、`POST /v1/chat/completions`、`GET /v1/models` |
| 运行时控制 | `GET/POST /admin/state` 动态切换模式、抓包、上游配置 |
| Web 管理界面 | 浏览器打开 `http://127.0.0.1:8787/` 即可使用 |
| 多 Profile 管理 | 保存多个上游服务配置，一键切换 |
| 结构化日志 | 请求/响应统一 JSONL，包含摘要与摘要哈希 |
| Mock 模式 | 固定返回 `DEBUG_CONTEXT_SUMMARY {...}` |
| 透传模式 | 无缝转发到真实上游模型服务 |

## 架构

```mermaid
flowchart LR
  A[Agent / App] -->|OpenAI API| B[ModelBox]
  B -->|passthrough| C[上游模型服务]
  B -->|JSONL 抓包| D[(logs/modelbox.jsonl)]
  E[Web UI / Admin API] -->|/admin/*| B
```

## 快速开始

### 1. Mock 模式启动

```bash
MODELBOX_MODE=mock npm start
```

默认监听：`127.0.0.1:8787`。浏览器打开 `http://127.0.0.1:8787/` 进入管理界面。

### 2. 透传模式启动

```bash
MODELBOX_MODE=passthrough \
MODELBOX_UPSTREAM_BASE_URL=https://api.openai.com \
MODELBOX_UPSTREAM_API_KEY="$OPENAI_API_KEY" \
npm start
```

注意：`MODELBOX_UPSTREAM_BASE_URL` 应该填服务根地址。OpenAI 场景请用 `https://api.openai.com`，不要带 `/v1`。

### 3. Gemini（OpenAI 兼容端点）

Gemini 的 OpenAI 兼容端点通常期望 `/chat/completions`（不带本地 `/v1` 前缀）。
通过 `MODELBOX_UPSTREAM_STRIP_PREFIX=/v1`，ModelBox 会把本地 `/v1/chat/completions` 转发为上游 `/chat/completions`。

```bash
MODELBOX_MODE=passthrough \
MODELBOX_UPSTREAM_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai \
MODELBOX_UPSTREAM_API_KEY="$GEMINI_API_KEY" \
MODELBOX_UPSTREAM_STRIP_PREFIX=/v1 \
npm start
```

## Web 管理界面

启动后浏览器打开 `http://127.0.0.1:8787/`，包含以下功能：

### 流量浏览

- 实时查看所有请求/响应记录
- 按 traceId、路径、模型搜索
- 按方向过滤（请求/响应）
- 点击记录查看完整 Payload（JSON 语法高亮）
- 每 5 秒自动刷新

### 模式切换

点击 Header 右侧模式指示按钮，弹出面板可切换：
- **Mock 模式** — 返回固定调试摘要，不调用上游
- **透传模式** — 转发请求到真实上游服务
- **抓包开关** — 控制是否记录请求/响应内容

### 上游服务配置（Profile）

在设置面板中管理多个上游服务配置：
- 添加/编辑/删除配置（名称、地址、API Key、模型、路径前缀剥离）
- 一键启用某个配置（自动切换到透传模式）
- 配置保存在本地 `modelbox.profiles.json`，重启后自动加载

### Agent 接入指南

点击 Header 右侧帮助图标，查看：
- Base URL 和 API Key（一键复制）
- OpenAI SDK / OpenClaw / cURL 接入示例

## 路径前缀剥离说明

`stripPrefix` 的作用是从请求路径中去除指定前缀后再拼接上游地址，避免路径重复。

**规则**：请求路径剥离 `stripPrefix` 后，拼接到 `upstreamBaseUrl` 的路径上。

| upstreamBaseUrl | stripPrefix | 请求路径 | 最终上游 URL |
|---|---|---|---|
| `https://api.openai.com` | _(留空)_ | `/v1/chat/completions` | `https://api.openai.com/v1/chat/completions` |
| `https://api.openai.com/v1` | `/v1` | `/v1/chat/completions` | `https://api.openai.com/v1/chat/completions` |
| `https://generativelanguage.googleapis.com/v1beta/openai` | `/v1` | `/v1/chat/completions` | `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions` |

简单判断：如果 `upstreamBaseUrl` 已包含 `/v1`，则 `stripPrefix` 填 `/v1`；如果不含，则留空。

## OpenClaw 接入

### 配置 provider

```bash
openclaw config set models.providers.modelbox --json '{
  "baseUrl": "http://127.0.0.1:8787/v1",
  "api": "openai-responses",
  "apiKey": "modelbox-local",
  "models": [
    {
      "id": "debug-model",
      "name": "debug-model",
      "reasoning": false,
      "input": ["text", "image"],
      "cost": { "input": 0, "output": 0, "cacheRead": 0, "cacheWrite": 0 },
      "contextWindow": 1000000,
      "maxTokens": 131072
    }
  ]
}'
```

### 在当前会话切换到 ModelBox

```bash
/model modelbox/debug-model
# 或
/new modelbox/debug-model
```

如果你启用了 `agents.defaults.models` 白名单，记得把 `modelbox/debug-model` 加进去，这样 `/model` 和会话覆盖才可用。

## 其他 Agent 通用接入

1. 把 base URL 指向 `http://127.0.0.1:8787/v1`
2. 保持现有 OpenAI SDK/客户端调用不变
3. 本地调试上下文用 `MODELBOX_MODE=mock`
4. 透明转发真实调用用 `MODELBOX_MODE=passthrough`

## 管理接口

### 查看当前状态

```bash
curl -s http://127.0.0.1:8787/admin/state
```

### 运行时更新状态

```bash
curl -s -X POST http://127.0.0.1:8787/admin/state \
  -H 'Content-Type: application/json' \
  -d '{
    "mode": "passthrough",
    "capture": true,
    "upstreamBaseUrl": "https://api.openai.com",
    "upstreamStripPrefix": "",
    "maxCaptureBytes": 4194304
  }'
```

### Profile 管理

```bash
# 获取所有配置
curl -s http://127.0.0.1:8787/admin/profiles

# 添加配置
curl -s -X POST http://127.0.0.1:8787/admin/profiles \
  -H 'Content-Type: application/json' \
  -d '{"action":"add","name":"OpenAI","upstreamBaseUrl":"https://api.openai.com","upstreamApiKey":"sk-...","model":"gpt-4o"}'

# 启用配置（自动切换到透传模式）
curl -s -X POST http://127.0.0.1:8787/admin/profiles \
  -H 'Content-Type: application/json' \
  -d '{"action":"activate","id":"<profile-id>"}'

# 更新配置
curl -s -X POST http://127.0.0.1:8787/admin/profiles \
  -H 'Content-Type: application/json' \
  -d '{"action":"update","id":"<profile-id>","upstreamApiKey":"sk-new-key"}'

# 删除配置
curl -s -X POST http://127.0.0.1:8787/admin/profiles \
  -H 'Content-Type: application/json' \
  -d '{"action":"delete","id":"<profile-id>"}'
```

如果设置了 `MODELBOX_ADMIN_TOKEN`，需要加：

```bash
-H 'Authorization: Bearer <token>'
```

## 环境变量

| 变量 | 默认值 | 说明 |
|---|---|---|
| `MODELBOX_BIND` | `127.0.0.1` | 监听地址 |
| `MODELBOX_PORT` | `8787` | 监听端口 |
| `MODELBOX_MODE` | `passthrough` | `mock` 或 `passthrough` |
| `MODELBOX_CAPTURE` | `true` | 是否开启 JSONL 抓包 |
| `MODELBOX_LOG_FILE` | `./logs/modelbox.jsonl` | 抓包日志文件 |
| `MODELBOX_MAX_CAPTURE_BYTES` | `2097152` | 响应抓包最大字节数 |
| `MODELBOX_UPSTREAM_BASE_URL` | 空 | 上游服务根地址（透传模式必填） |
| `MODELBOX_UPSTREAM_API_KEY` | 空 | 可选，上游 API Key 覆盖 |
| `MODELBOX_UPSTREAM_STRIP_PREFIX` | 空 | 可选，转发前剥离路径前缀（例如 `/v1`） |
| `MODELBOX_ADMIN_TOKEN` | 空 | 可选，管理接口鉴权令牌 |

抓包日志写入 `MODELBOX_LOG_FILE`（默认 `./logs/modelbox.jsonl`），相对路径按进程启动时的工作目录解析。

兼容说明：旧的 `SIDECAR_*` 变量仍然可用。

## 日志格式

每条 JSONL 记录会包含：

- `traceId`
- `direction`（`request` 或 `response`）
- `mode`（`mock` 或 `passthrough`）
- `path`、`method`、`status`
- `summary`（`messageCount`、`roles`、`toolsCount`、`imagesCount`、`promptChars`、`promptTokensApprox`）
- `body` 与 `bodySha256`

Mock 模式下输出文本是紧凑摘要：

```text
DEBUG_CONTEXT_SUMMARY {...}
```

## Prompt 拆解脚本

使用内置分析脚本可将一次请求切分为主要 Prompt 模块，并估算各模块 Token 成本。

```bash
npm run analyze:prompt -- --file logs/modelbox.jsonl
```

常用参数：

- `--traceId <id>`：按 traceId 精确分析
- `--index <n>`：按请求记录序号分析（`-1` 表示最新）
- `--json`：输出机器可读 JSON

## 进阶分析器（Python）

想要多条 record 总览、工具按 schema 体积排序、跨请求对比等进阶功能，可以用 [`tools/`](./tools/README.md) 下的 Python 分析器：

```bash
python3 tools/analyze.py logs/modelbox.jsonl            # 全部 record 总览
python3 tools/analyze.py logs/modelbox.jsonl tokens 0   # token 分布柱状图
python3 tools/analyze.py logs/modelbox.jsonl tools 0    # 工具按 schema 体积降序 + 占比
python3 tools/analyze.py logs/modelbox.jsonl diff 0 1   # 对比两条请求（前缀缓存命中检查）
python3 tools/analyze.py logs/modelbox.jsonl extract 0  # 把系统提示 / 消息 / 工具拆到文件
```

与 `summary.promptTokensApprox`（只统计 `messages`）不同，该分析器同时测量 `tools` 字段——现代 Agent 的 tools schema 经常和系统提示词体积相当甚至更大。完整命令与示例见 [`tools/README.md`](./tools/README.md)。
