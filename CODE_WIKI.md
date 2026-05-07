# DeerFlow 代码维基

## 目录
1. [项目概述](#项目概述)
2. [系统架构](#系统架构)
3. [核心模块](#核心模块)
4. [API 文档](#api-文档)
5. [配置说明](#配置说明)
6. [开发指南](#开发指南)
7. [部署指南](#部署指南)

---

## 项目概述

### 项目简介
DeerFlow 是一个基于 LangGraph 构建的开源超级代理工具，它可以协调子代理、管理记忆、并使用沙箱执行环境来完成各种任务。该项目采用可扩展的技能系统，支持多种语言模型和工具集成。

### 核心特性
- **技能与工具系统**：内置多种技能，支持自定义技能扩展
- **子代理架构**：支持动态创建和调度子代理
- **沙箱执行**：提供安全的代码执行环境
- **上下文工程**：智能的上下文管理和摘要
- **长期记忆**：持久化的用户上下文和知识记忆
- **多渠道集成**：支持 Telegram、Slack、Feishu、WeChat 等即时通讯平台
- **多模型支持**：兼容 OpenAI、Anthropic、DeepSeek、Gemini 等多种模型

### 技术栈
- **后端**：Python 3.12+, FastAPI, LangGraph, LangChain
- **前端**：React 19+, Next.js 16+, Tailwind CSS
- **数据库**：SQLite（默认），支持 PostgreSQL
- **容器**：Docker, Docker Compose

---

## 系统架构

### 整体架构图
```
┌─────────────────────────────────────────────────────────────┐
│                         客户端（浏览器）                      │
└─────────────────────────────┬───────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                   Nginx（端口 2026）                         │
│              统一反向代理和请求分发                          │
├─────────────────────────────────────────────────────────────┤
│  /api/langgraph/*  →  LangGraph Server（2024）               │
│  /api/*            →  Gateway API（8001）                    │
│  /*                →  Frontend（3000）                       │
└─────────────────────────────┬───────────────────────────────┘
                              │
         ┌────────────────────┼────────────────────┐
         ▼                    ▼                    ▼
┌──────────────────┐  ┌──────────────────┐  ┌──────────────────┐
│ LangGraph Server │  │  Gateway API     │  │    Frontend      │
│   （Port 2024）   │  │   （Port 8001）  │  │   （Port 3000）  │
│                  │  │                  │  │                  │
│ - 代理运行时     │  │ - 模型管理       │  │ - Next.js 应用   │
│ - 线程管理       │  │ - MCP 配置       │  │ - React UI       │
│ - SSE 流         │  │ - 技能管理       │  │ - 聊天界面       │
│ - 检查点存储     │  │ - 文件上传       │  │                  │
└──────────────────┘  └──────────────────┘  └──────────────────┘
         │                    │
         └────────┬───────────┘
                  ▼
         ┌──────────────────┐
         │ 共享配置         │
         │ - config.yaml    │
         │ - extensions.json│
         └──────────────────┘
```

### 代理架构
```
┌─────────────────────────────────────────────────────────────┐
│                    make_lead_agent(config)                   │
└─────────────────────────────┬───────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                      中间件链                                 │
├─────────────────────────────────────────────────────────────┤
│ 1. ThreadDataMiddleware  - 初始化工作区/上传/输出            │
│ 2. UploadsMiddleware     - 处理上传文件                      │
│ 3. SandboxMiddleware     - 获取沙箱环境                      │
│ 4. SummarizationMiddleware - 上下文压缩（如果启用）          │
│ 5. TitleMiddleware       - 自动生成标题                      │
│ 6. TodoListMiddleware    - 任务追踪（如果是计划模式）        │
│ 7. ViewImageMiddleware   - 视觉模型支持                      │
│ 8. ClarificationMiddleware - 处理澄清请求                   │
└─────────────────────────────┬───────────────────────────────┘
                              ▼
┌─────────────────────────────────────────────────────────────┐
│                        代理核心                               │
├──────────────────┬──────────────────┬────────────────────────┤
│     模型         │      工具        │    系统提示（含技能）  │
│  （从工厂获取）  │  （配置 + MCP + 内置）│                      │
└──────────────────┴──────────────────┴────────────────────────┘
```

### 沙箱架构
```
┌─────────────────────────────────────────────────────────────┐
│                     SandboxProvider（抽象）                   │
│                 - acquire()                                  │
│                 - get()                                      │
│                 - release()                                  │
└─────────────────────────┬───────────────────────────────────┘
                          │
         ┌────────────────┼────────────────┐
         ▼                                 ▼
┌──────────────────┐          ┌──────────────────┐
│LocalSandboxProvider│      │ AioSandboxProvider│
│  （本地沙箱）     │      │  （Docker 沙箱） │
│ - 单例实例       │      │ - 基于容器       │
│ - 直接执行       │      │ - 隔离容器       │
│ - 开发使用       │      │ - 生产使用       │
└──────────────────┘      └──────────────────┘

┌─────────────────────────────────────────────────────────────┐
│                        Sandbox（抽象）                        │
│               - execute_command()                            │
│               - read_file()                                  │
│               - write_file()                                 │
│               - list_dir()                                   │
└─────────────────────────────────────────────────────────────┘
```

### 虚拟路径映射
| 虚拟路径 | 物理路径 |
|---------|---------|
| `/mnt/user-data/workspace` | `backend/.deer-flow/threads/{thread_id}/user-data/workspace` |
| `/mnt/user-data/uploads` | `backend/.deer-flow/threads/{thread_id}/user-data/uploads` |
| `/mnt/user-data/outputs` | `backend/.deer-flow/threads/{thread_id}/user-data/outputs` |
| `/mnt/skills` | `deer-flow/skills/` |

---

## 核心模块

### 1. LangGraph Server（代理运行时）

#### 主要职责
- 管理代理的生命周期和执行流程
- 处理线程状态和消息历史
- 执行中间件链
- 协调工具调用
- 通过 SSE 流式传输响应

#### 核心文件
- `backend/packages/harness/deerflow/agents/lead_agent/agent.py` - 主代理工厂
- `backend/packages/harness/deerflow/agents/middlewares/` - 中间件集合
- `backend/langgraph.json` - LangGraph 服务器配置

#### 线程状态（ThreadState）
```python
class ThreadState(AgentState):
    messages: list[BaseMessage]  # 消息历史
    sandbox: dict               # 沙箱环境信息
    artifacts: list[str]        # 生成的文件路径
    thread_data: dict           # {workspace, uploads, outputs} 路径
    title: str | None           # 自动生成的会话标题
    todos: list[dict]           # 任务追踪（计划模式）
    viewed_images: dict         # 视觉模型图像数据
```

### 2. Gateway API（FastAPI 网关）

#### 主要职责
- 提供 REST API 接口
- 管理模型配置
- 处理文件上传
- 管理 MCP 服务器
- 提供技能管理
- 处理记忆系统
- 管理即时通讯频道

#### 核心文件
- `backend/app/gateway/app.py` - FastAPI 应用主入口
- `backend/app/gateway/routers/` - 路由模块
- `backend/app/gateway/auth/` - 认证系统

#### 主要路由
| 路由 | 功能 |
|-----|------|
| `GET /api/models` | 列出可用模型 |
| `GET/PUT /api/mcp/config` | 管理 MCP 配置 |
| `GET/PUT /api/skills` | 管理技能 |
| `GET /api/memory` | 获取记忆数据 |
| `POST /api/threads/{id}/uploads` | 上传文件 |
| `GET /api/threads/{id}/artifacts/{path}` | 提供文件 |

### 3. 中间件系统

中间件按严格顺序执行，每个负责特定的关注点：

| 序号 | 中间件 | 功能 |
|-----|--------|------|
| 1 | ThreadDataMiddleware | 为每个线程创建隔离的目录（工作区、上传、输出） |
| 2 | UploadsMiddleware | 将新上传的文件注入会话上下文 |
| 3 | SandboxMiddleware | 获取沙箱执行环境 |
| 4 | SummarizationMiddleware | 在接近令牌限制时减少上下文（可选） |
| 5 | TodoListMiddleware | 在计划模式下追踪多步骤任务（可选） |
| 6 | TitleMiddleware | 首次交互后自动生成会话标题 |
| 7 | MemoryMiddleware | 将会话排队等待异步记忆提取 |
| 8 | ViewImageMiddleware | 为视觉模型注入图像数据（条件） |
| 9 | ClarificationMiddleware | 拦截澄清请求并中断执行（必须是最后一个） |

### 4. 沙箱系统

#### 沙箱提供商
1. **LocalSandboxProvider**
   - 直接在主机上执行
   - 适用于开发环境
   - 默认禁用主机 bash（安全考虑）

2. **AioSandboxProvider**
   - 在 Docker 容器中执行
   - 适用于生产环境
   - 提供更好的隔离性

#### 沙箱工具
- `bash` - 执行 shell 命令
- `ls` - 列出目录内容
- `read_file` - 读取文件
- `write_file` - 写入文件
- `str_replace` - 安全的字符串替换

### 5. 子代理系统

#### 主要特性
- 异步任务委派，支持并行执行
- 内置代理类型
- 可配置的超时和最大轮次
- 后台线程池执行

#### 内置代理
- `general-purpose` - 完整工具集
- `bash` - 命令执行专家

### 6. 记忆系统

#### 功能
- 自动从对话中提取用户上下文、事实和偏好
- 结构化存储
- 防抖更新以最小化 LLM 调用
- 系统提示注入

#### 配置
```yaml
memory:
  enabled: true
  storage_path: memory.json
  debounce_seconds: 30
  max_facts: 100
  fact_confidence_threshold: 0.7
  injection_enabled: true
  max_injection_tokens: 2000
```

### 7. 技能系统

#### 技能目录结构
```
skills/
├── public/                    # 公共技能（提交到版本控制）
│   ├── academic-paper-review/
│   ├── bootstrap/
│   ├── chart-visualization/
│   └── ...
└── custom/                    # 自定义技能（git 忽略）
    └── user-installed/
```

#### 技能文件格式（SKILL.md）
```markdown
---
name: 技能名称
description: 技能描述
license: MIT
allowed_tools:
  - read_file
  - write_file
---

# 技能说明
此处是注入到系统提示中的内容...
```

### 8. 模型工厂

#### 支持的提供商
- OpenAI (`langchain_openai:ChatOpenAI`)
- Anthropic (`langchain_anthropic:ChatAnthropic`)
- DeepSeek (`deerflow.models.patched_deepseek:PatchedChatDeepSeek`)
- Gemini (`langchain_google_genai:ChatGoogleGenerativeAI`)
- 其他通过 LangChain 集成的模型

#### 模型配置示例
```yaml
models:
  - name: gpt-4o
    display_name: GPT-4o
    use: langchain_openai:ChatOpenAI
    model: gpt-4o
    api_key: $OPENAI_API_KEY
    supports_vision: true
    supports_thinking: false
```

### 9. MCP 集成

#### 支持的传输方式
- stdio - 标准输入/输出
- SSE - 服务器发送事件
- HTTP - HTTP API

#### 配置示例
```json
{
  "mcpServers": {
    "github": {
      "enabled": true,
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {"GITHUB_TOKEN": "$GITHUB_TOKEN"}
    }
  }
}
```

### 10. 即时通讯频道

#### 支持的平台
- Telegram - 使用 Bot API（长轮询）
- Slack - Socket Mode
- Feishu/Lark - WebSocket
- WeChat - 腾讯 iLink（长轮询）
- WeCom - WebSocket
- DingTalk - 流推送（WebSocket）

#### 频道配置示例
```yaml
channels:
  langgraph_url: http://localhost:8001/api
  gateway_url: http://localhost:8001
  
  telegram:
    enabled: true
    bot_token: $TELEGRAM_BOT_TOKEN
    allowed_users: []
```

#### 智能体模型配置
每个自定义智能体可以配置使用不同的 LLM 模型。在创建智能体时，你可以选择一个特定的模型，该智能体将始终使用这个模型进行对话。

**配置示例**（在智能体的 `config.yaml` 中）：
```yaml
name: sales-agent
description: Sales assistant agent
model: minimax  # 指定使用 minimax 模型
```

**模型解析优先级**：
1. 请求级别的模型指定（通过 API 参数传入）
2. 智能体配置中的模型（`model` 字段）
3. 全局默认模型（在 `config.yaml` 中配置）

#### 多机器人绑定智能体配置（以 WeCom 为例）
现在你可以配置多个同类型的 IM 机器人，并将每个机器人绑定到不同的智能体：

```yaml
channels:
  langgraph_url: http://localhost:8001/api
  gateway_url: http://localhost:8001
  
  # 销售机器人 - 绑定到 sales-agent
  wecom-sales:
    type: wecom
    enabled: true
    bot_id: $WECOM_SALES_BOT_ID
    bot_secret: $WECOM_SALES_BOT_SECRET
    session:
      assistant_id: sales-agent
      context:
        thinking_enabled: true
  
  # 客服机器人 - 绑定到 support-agent
  wecom-support:
    type: wecom
    enabled: true
    bot_id: $WECOM_SUPPORT_BOT_ID
    bot_secret: $WECOM_SUPPORT_BOT_SECRET
    session:
      assistant_id: support-agent
      context:
        thinking_enabled: true
```

**说明**：
- 使用 `type` 字段显式指定通道类型，实例名（如 `wecom-sales`）可以任意定义
- 每个机器人实例可以有独立的 `session` 配置来绑定到不同的智能体
- 当用户与 `wecom-sales` 机器人对话时，消息将路由到 `sales-agent`
- 当用户与 `wecom-support` 机器人对话时，消息将路由到 `support-agent`

#### 配置说明
- `type`：可选，显式指定通道类型（如 `wecom`、`telegram`、`feishu` 等）。如果未指定，将使用配置键作为类型。
- `session.assistant_id`：指定该通道绑定的智能体名称
- 其他通道类型（Telegram、Feishu、Slack、WeChat、DingTalk）也支持同样的多实例配置方式

---

## API 文档

### 健康检查

#### `GET /health`
检查服务健康状态

**响应示例**
```json
{
  "status": "healthy",
  "service": "deer-flow-gateway"
}
```

### 模型管理

#### `GET /api/models`
获取可用模型列表

### MCP 配置

#### `GET /api/mcp/config`
获取当前 MCP 配置

#### `PUT /api/mcp/config`
更新 MCP 配置

### 技能管理

#### `GET /api/skills`
获取技能列表

#### `PUT /api/skills`
更新技能配置

### 记忆管理

#### `GET /api/memory`
获取记忆数据

#### `POST /api/memory/reload`
强制重新加载记忆

#### `GET /api/memory/config`
获取记忆配置

#### `GET /api/memory/status`
获取记忆状态（配置 + 数据）

### 文件上传

#### `POST /api/threads/{id}/uploads`
上传文件到线程

**请求**
- Content-Type: `multipart/form-data`
- Body: 文件

**响应示例**
```json
{
  "files": [
    {
      "filename": "document.pdf",
      "path": ".deer-flow/threads/xxx/user-data/uploads/document.pdf",
      "virtual_path": "/mnt/user-data/uploads/document.pdf",
      "artifact_url": "/api/threads/xxx/artifacts/mnt/.../document.pdf"
    }
  ]
}
```

#### `GET /api/threads/{id}/uploads/list`
列出线程上传的文件

#### `DELETE /api/threads/{id}`
删除线程数据（LangGraph 删除后）

### 文件提供

#### `GET /api/threads/{id}/artifacts/{path}`
提供生成的文件

### 认证 API

#### `POST /api/v1/auth/login`
用户登录

#### `POST /api/v1/auth/register`
用户注册

#### `GET /api/v1/auth/me`
获取当前用户信息

---

## 配置说明

### 主配置文件（config.yaml）

配置文件位于项目根目录。所有以 `$` 开头的值会从环境变量中解析。

#### 主要配置项

##### 1. 日志配置
```yaml
log_level: info  # debug, info, warning, error
```

##### 2. 令牌使用统计
```yaml
token_usage:
  enabled: false
```

##### 3. 模型配置
```yaml
models:
  - name: 模型名称
    display_name: 显示名称
    use: 提供商类路径
    model: 模型标识
    api_key: $API_KEY_ENV_VAR
    supports_thinking: false
    supports_vision: true
```

##### 4. 工具配置
```yaml
tool_groups:
  - name: web
  - name: file:read
  - name: file:write
  - name: bash

tools:
  - name: web_search
    group: web
    use: deerflow.community.ddg_search.tools:web_search_tool
    max_results: 5
```

##### 5. 工具搜索配置
```yaml
tool_search:
  enabled: false
```

##### 6. 上传配置
```yaml
uploads:
  max_files: 10
  max_file_size: 52428800    # 50 MiB
  max_total_size: 104857600  # 100 MiB
  auto_convert_documents: false
  pdf_converter: auto  # auto, pymupdf4llm, markitdown
```

##### 7. 沙箱配置
```yaml
sandbox:
  use: deerflow.sandbox.local:LocalSandboxProvider
  allow_host_bash: false
  bash_output_max_chars: 20000
  read_file_output_max_chars: 50000
  ls_output_max_chars: 20000
  # mounts:
  #   - host_path: /path/on/host
  #     container_path: /path/in/sandbox
  #     read_only: true
```

##### 8. 子代理配置
```yaml
subagents:
  timeout_seconds: 900  # 15 分钟
  # max_turns: 120
  # agents:
  #   general-purpose:
  #     timeout_seconds: 1800
  #     max_turns: 160
```

##### 9. 技能配置
```yaml
skills:
  # path: /absolute/path/to/skills
  container_path: /mnt/skills
```

##### 10. 标题生成配置
```yaml
title:
  enabled: true
  max_words: 6
  max_chars: 60
  model_name: null
```

##### 11. 摘要配置
```yaml
summarization:
  enabled: true
  model_name: null
  trigger:
    - type: tokens
      value: 15564
  keep:
    type: messages
    value: 10
```

##### 12. 记忆配置
```yaml
memory:
  enabled: true
  storage_path: memory.json
  debounce_seconds: 30
  model_name: null
  max_facts: 100
  fact_confidence_threshold: 0.7
  injection_enabled: true
  max_injection_tokens: 2000
```

##### 13. 数据库配置
```yaml
database:
  backend: sqlite  # sqlite, postgres
  sqlite_dir: .deer-flow/data
  # postgres_url: $DATABASE_URL
```

##### 14. 运行事件配置
```yaml
run_events:
  backend: memory  # memory, db, jsonl
  max_trace_content: 10240
  track_token_usage: true
```

##### 15. 频道配置
```yaml
channels:
  langgraph_url: http://localhost:8001/api
  gateway_url: http://localhost:8001
  # telegram:
  #   enabled: true
  #   bot_token: $TELEGRAM_BOT_TOKEN
```

### 扩展配置文件（extensions_config.json）

管理 MCP 服务器和技能状态。

```json
{
  "mcpServers": {
    "server-name": {
      "enabled": true,
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "package-name"],
      "env": {"VAR": "$ENV_VAR"}
    }
  },
  "skills": {
    "skill-name": {"enabled": true}
  }
}
```

### 环境变量

主要环境变量：
- `DEER_FLOW_PROJECT_ROOT` - 项目根目录
- `DEER_FLOW_CONFIG_PATH` - 配置文件路径
- `DEER_FLOW_HOME` - 运行时数据目录
- `DEER_FLOW_SKILLS_PATH` - 技能目录
- `OPENAI_API_KEY` - OpenAI API 密钥
- `ANTHROPIC_API_KEY` - Anthropic API 密钥
- `DATABASE_URL` - 数据库 URL（PostgreSQL）
- `LANGSMITH_TRACING` - 启用 LangSmith 追踪
- `LANGFUSE_TRACING` - 启用 Langfuse 追踪

---

## 开发指南

### 前置要求
- Python 3.12+
- Node.js 22+
- uv (Python 包管理器)
- pnpm (Node.js 包管理器)
- Docker（可选，用于沙箱）

### 安装步骤

1. 克隆仓库
```bash
git clone https://github.com/bytedance/deer-flow.git
cd deer-flow
```

2. 运行设置向导
```bash
make setup
```

3. 安装依赖
```bash
make install
```

4. （可选）预拉取沙箱镜像
```bash
make setup-sandbox
```

5. 启动开发服务器
```bash
make dev
```

### 开发命令

| 命令 | 说明 |
|-----|------|
| `make setup` | 交互式设置向导 |
| `make doctor` | 检查配置和系统要求 |
| `make config` | 生成本地配置文件 |
| `make config-upgrade` | 升级配置文件 |
| `make check` | 检查所需工具是否安装 |
| `make install` | 安装所有依赖 |
| `make dev` | 启动开发服务器（热重载） |
| `make dev-daemon` | 后台启动开发服务器 |
| `make start` | 启动生产服务器 |
| `make stop` | 停止服务器 |
| `make clean` | 清理临时文件 |

### Docker 开发命令

| 命令 | 说明 |
|-----|------|
| `make docker-init` | 初始化 Docker |
| `make docker-start` | 启动 Docker 开发环境 |
| `make docker-stop` | 停止 Docker 开发环境 |
| `make docker-logs` | 查看 Docker 日志 |

### 项目结构

```
deer-flow/
├── backend/                    # 后端代码
│   ├── app/                   # Gateway API 应用
│   │   ├── channels/          # 即时通讯频道
│   │   └── gateway/           # FastAPI 网关
│   ├── packages/              # Python 包
│   │   └── harness/           # DeerFlow 核心库
│   │       └── deerflow/      # 主要代码
│   │           ├── agents/    # 代理系统
│   │           ├── sandbox/   # 沙箱系统
│   │           ├── tools/     # 工具系统
│   │           └── ...
│   ├── docs/                  # 文档
│   ├── tests/                 # 测试
│   ├── pyproject.toml         # Python 依赖
│   └── Dockerfile             # 后端 Dockerfile
├── frontend/                  # 前端代码
│   ├── src/
│   │   ├── app/               # Next.js 应用路由
│   │   ├── components/        # React 组件
│   │   ├── core/              # 核心业务逻辑
│   │   └── ...
│   ├── tests/                 # 测试
│   ├── package.json           # Node.js 依赖
│   └── Dockerfile             # 前端 Dockerfile
├── skills/                    # 技能目录
│   ├── public/                # 公共技能
│   └── custom/                # 自定义技能
├── docker/                    # Docker 配置
├── scripts/                   # 辅助脚本
├── config.example.yaml        # 配置示例
├── Makefile                   # Make 命令
└── README.md                  # 项目说明
```

### 代码规范

- 使用 `ruff` 进行 Python 代码格式化和 lint
- 使用 `prettier` 进行前端代码格式化
- Python 使用类型注解
- 提交前运行测试

---

## 部署指南

### 推荐的部署规模

| 部署目标 | 最低配置 | 推荐配置 | 说明 |
|---------|---------|---------|------|
| 本地评估/开发 | 4 vCPU, 8 GB RAM, 20 GB SSD | 8 vCPU, 16 GB RAM | 适合单个开发者或轻量会话 |
| Docker 开发 | 4 vCPU, 8 GB RAM, 25 GB SSD | 8 vCPU, 16 GB RAM | 需要更多空间用于镜像和容器 |
| 长期运行服务器 | 8 vCPU, 16 GB RAM, 40 GB SSD | 16 vCPU, 32 GB RAM | 适合共享使用、多代理运行 |

### Docker 生产部署

1. 构建并启动
```bash
make up
```

2. 访问应用
```
http://localhost:2026
```

3. 停止服务
```bash
make down
```

### 本地生产部署

```bash
make start
```

### 安全建议

⚠️ **重要**：DeerFlow 设计为在本地可信环境中运行（仅通过 127.0.0.1 访问）。如果需要在不受信任的环境中部署，请务必：

1. 使用 IP 白名单
2. 配置认证网关
3. 实施网络隔离
4. 保持软件更新

### Docker Compose 配置

生产环境使用 `docker/docker-compose.yaml`。

主要服务：
- `gateway` - FastAPI 网关
- `langgraph` - LangGraph 服务器
- `frontend` - Next.js 前端
- `nginx` - 反向代理
- `provisioner` - 沙箱配置器（可选）

---

## 附录

### 常用链接
- [项目 GitHub](https://github.com/bytedance/deer-flow)
- [官方网站](https://deerflow.tech)
- [后端文档](./backend/docs/)
- [前端 README](./frontend/README.md)

### 参考文档
- [配置指南](./backend/docs/CONFIGURATION.md)
- [架构文档](./backend/docs/ARCHITECTURE.md)
- [API 参考](./backend/docs/API.md)
- [文件上传](./backend/docs/FILE_UPLOAD.md)
- [MCP 服务器](./backend/docs/MCP_SERVER.md)
- [沙箱模式](./backend/docs/CONFIGURATION.md#sandbox)
- [安全指南](./SECURITY.md)
- [贡献指南](./CONTRIBUTING.md)
