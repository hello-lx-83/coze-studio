# Coze Studio Code Wiki

## 目录

- [1. 项目概述](#1-项目概述)
- [2. 整体架构](#2-整体架构)
  - [2.1 技术栈概览](#21-技术栈概览)
  - [2.2 项目目录结构](#22-项目目录结构)
- [3. 后端架构详解](#3-后端架构详解)
  - [3.1 领域驱动设计(DDD)架构](#31-领域驱动设计ddd架构)
  - [3.2 应用层(Application)](#32-应用层application)
  - [3.3 领域层(Domain)](#33-领域层domain)
  - [3.4 跨域层(Crossdomain)](#34-跨域层crossdomain)
  - [3.5 基础设施层(Infra)](#35-基础设施层infra)
  - [3.6 API层](#36-api层)
- [4. 前端架构详解](#4-前端架构详解)
  - [4.1 Monorepo结构](#41-monorepo结构)
  - [4.2 包层级管理](#42-包层级管理)
  - [4.3 核心包说明](#43-核心包说明)
- [5. 关键模块详细说明](#5-关键模块详细说明)
  - [5.1 工作流(Workflow)](#51-工作流workflow)
  - [5.2 知识库(Knowledge)](#52-知识库knowledge)
  - [5.3 插件系统(Plugin)](#53-插件系统plugin)
  - [5.4 会话系统(Conversation)](#54-会话系统conversation)
  - [5.5 应用(App)](#55-应用app)
  - [5.6 单体Agent(SingleAgent)](#56-单体agentsingleagent)
- [6. 基础设施服务](#6-基础设施服务)
  - [6.1 事件总线(EventBus)](#61-事件总线eventbus)
  - [6.2 存储服务(Storage)](#62-存储服务storage)
  - [6.3 缓存服务(Cache)](#63-缓存服务cache)
  - [6.4 搜索引擎(Elasticsearch)](#64-搜索引擎elasticsearch)
  - [6.5 向量数据库(Vector DB)](#65-向量数据库vector-db)
- [7. 依赖关系](#7-依赖关系)
  - [7.1 后端Go依赖](#71-后端go依赖)
  - [7.2 服务依赖](#72-服务依赖)
- [8. 项目运行方式](#8-项目运行方式)
  - [8.1 环境要求](#81-环境要求)
  - [8.2 Docker部署](#82-docker部署)
  - [8.3 开发模式](#83-开发模式)
  - [8.4 构建命令](#84-构建命令)
- [9. IDL与代码生成](#9-idl与代码生成)
- [10. 测试策略](#10-测试策略)

---

## 1. 项目概述

Coze Studio 是一站式 AI Agent 开发平台，源自字节跳动的 Coze 开发平台。该项目完全开源，提供了从开发到部署的完整 AI Agent 开发环境。

**核心特性：**
- 模型服务管理：集成 OpenAI、Volcengine 等多种模型服务
- Agent 构建：支持配置工作流、知识库等资源
- 应用构建：通过工作流构建业务逻辑
- 插件系统：支持自定义插件开发
- OpenAPI：提供聊天、工作流等 API 接口

---

## 2. 整体架构

### 2.1 技术栈概览

| 层级 | 技术选型 |
|------|----------|
| 后端框架 | Go + Hertz (字节跳动开源 HTTP 框架) |
| 前端框架 | React 18 + TypeScript |
| 前端构建 | Rsbuild (基于 Rspack) |
| 包管理 | Rush.js (Monorepo) |
| 数据库 | MySQL 8.4+ |
| 缓存 | Redis 8.0+ |
| 搜索引擎 | Elasticsearch 8.x |
| 向量数据库 | Milvus v2.5+ / OceanBase Vector |
| 对象存储 | MinIO / TOS / S3 |
| 消息队列 | NSQ / NATS / RocketMQ / Pulsar |
| AI 框架 | Eino (字节跳动开源) |

### 2.2 项目目录结构

```
coze-studio/
├── backend/                    # Go 后端服务
│   ├── main.go                # 应用入口
│   ├── api/                   # HTTP 接口层
│   │   ├── middleware/        # 中间件
│   │   └── router/           # 路由注册
│   ├── application/          # 应用服务层
│   │   ├── app/              # 应用管理
│   │   ├── conversation/     # 会话管理
│   │   ├── knowledge/        # 知识库
│   │   ├── memory/           # 记忆/变量
│   │   ├── modelmgr/         # 模型管理
│   │   ├── plugin/           # 插件
│   │   ├── workflow/         # 工作流
│   │   └── ...
│   ├── domain/               # 领域层
│   │   ├── workflow/         # 工作流领域
│   │   ├── permission/       # 权限
│   │   └── ...
│   ├── crossdomain/          # 跨域实现
│   │   ├── agent/
│   │   ├── app/
│   │   ├── conversation/
│   │   ├── knowledge/
│   │   ├── plugin/
│   │   ├── workflow/
│   │   └── ...
│   ├── infra/                # 基础设施层
│   │   ├── cache/            # 缓存
│   │   ├── storage/          # 存储
│   │   ├── eventbus/         # 事件总线
│   │   ├── es/               # ES客户端
│   │   ├── orm/              # ORM
│   │   └── ...
│   ├── bizpkg/               # 业务包
│   ├── pkg/                  # 公共工具包
│   ├── types/                # 类型定义
│   └── conf/                 # 配置文件
├── frontend/                  # React 前端
│   ├── apps/                # 应用入口
│   │   └── coze-studio/     # 主应用
│   ├── packages/             # 业务包 (135+)
│   │   ├── arch/            # 架构基础设施
│   │   ├── components/       # 通用组件
│   │   ├── agent-ide/        # Agent IDE
│   │   ├── workflow/         # 工作流
│   │   ├── studio/          # Studio 功能
│   │   └── ...
│   ├── config/               # 配置包
│   └── infra/               # 基础设施
├── idl/                      # 接口定义语言 (Thrift)
├── docker/                   # Docker 配置
├── docs/                     # 文档
├── scripts/                  # 脚本
└── helm/                     # Helm Charts
```

---

## 3. 后端架构详解

### 3.1 领域驱动设计(DDD)架构

后端采用 DDD（领域驱动设计）架构，分为以下几层：

```
┌─────────────────────────────────────────────────────────┐
│                     API Layer                           │
│                  (HTTP Handlers)                        │
├─────────────────────────────────────────────────────────┤
│                  Application Layer                      │
│              (Application Services)                     │
├─────────────────────────────────────────────────────────┤
│                    Domain Layer                          │
│          (Entities, Value Objects, Interfaces)          │
├─────────────────────────────────────────────────────────┤
│                  Crossdomain Layer                      │
│           (Domain Service Implementations)              │
├─────────────────────────────────────────────────────────┤
│                 Infrastructure Layer                    │
│       (DB, Cache, Storage, EventBus, External APIs)     │
└─────────────────────────────────────────────────────────┘
```

### 3.2 应用层(Application)

应用层负责协调领域对象，处理业务用例。核心服务通过分层初始化：

**服务分层结构** (`backend/application/application.go`)：

```go
// 基础服务 - 仅依赖基础设施
type basicServices struct {
    infra           *appinfra.AppDependencies
    eventbus        *eventbusImpl
    modelMgrSVC    *modelmgr.ModelmgrApplicationService
    connectorSVC   *connector.ConnectorApplicationService
    userSVC         *user.UserApplicationService
    promptSVC       *prompt.PromptApplicationService
    templateSVC     *template.ApplicationService
    openAuthSVC     *openauth.OpenAuthApplicationService
    uploadSVC       *upload.UploadService
    permissionSVC   *permission.PermissionApplicationService
}

// 主服务 - 依赖基础服务
type primaryServices struct {
    basicServices  *basicServices
    pluginSVC       *plugin.PluginApplicationService
    memorySVC       *memory.MemoryApplicationServices
    knowledgeSVC    *knowledge.KnowledgeApplicationService
    workflowSVC     *workflow.ApplicationService
    shortcutSVC     *shortcutcmd.ShortcutCmdApplicationService
    appSVC          *app.APPApplicationService
}

// 复杂服务 - 依赖主服务
type complexServices struct {
    primaryServices   *primaryServices
    singleAgentSVC    *singleagent.SingleAgentApplicationService
    appSVC            *app.APPApplicationService
    searchSVC         *search.SearchApplicationService
    conversationSVC   *conversation.ConversationApplicationService
}
```

**服务初始化顺序**：
1. `initBasicServices` - 初始化基础设施依赖服务
2. `initPrimaryServices` - 初始化业务主服务
3. `initComplexServices` - 初始化复杂业务服务

### 3.3 领域层(Domain)

领域层定义核心业务概念和规则：

**关键接口** (`backend/domain/workflow/interface.go`)：

```go
// Service 接口 - 定义工作流服务契约
type Service interface {
    ListNodeMeta(ctx context.Context, nodeTypes map[entity.NodeType]bool) (map[string][]*entity.NodeTypeMeta, []entity.Category, error)
    Create(ctx context.Context, meta *vo.MetaCreate) (int64, error)
    Save(ctx context.Context, id int64, schema string) error
    Get(ctx context.Context, policy *vo.GetPolicy) (*entity.Workflow, error)
    MGet(ctx context.Context, policy *vo.MGetPolicy) ([]*entity.Workflow, int64, error)
    Delete(ctx context.Context, policy *vo.DeletePolicy) (ids []int64, err error)
    Publish(ctx context.Context, policy *vo.PublishPolicy) (err error)
    // ... 更多方法
}

// Repository 接口 - 定义数据访问契约
type Repository interface {
    CreateMeta(ctx context.Context, meta *vo.Meta) (int64, error)
    GetMeta(ctx context.Context, id int64) (*vo.Meta, error)
    // ... 更多方法
}
```

### 3.4 跨域层(Crossdomain)

跨域层实现领域服务，提供跨模块调用能力：

**跨域模块列表**：
- `agent` - Agent 跨域服务
- `agentrun` - Agent 运行跨域服务
- `app` - 应用跨域服务
- `conversation` - 会话跨域服务
- `database` - 数据库跨域服务
- `knowledge` - 知识库跨域服务
- `message` - 消息跨域服务
- `permission` - 权限跨域服务
- `plugin` - 插件跨域服务
- `search` - 搜索跨域服务
- `upload` - 上传跨域服务
- `user` - 用户跨域服务
- `variables` - 变量跨域服务
- `workflow` - 工作流跨域服务

### 3.5 基础设施层(Infra)

基础设施层提供技术实现，支撑上层业务：

**核心基础设施** (`backend/application/base/appinfra/app_infra.go`)：

```go
type AppDependencies struct {
    DB                       *gorm.DB              // 数据库
    CacheCli                 cache.Cmdable         // 缓存客户端
    IDGenSVC                 idgen.IDGenerator     // ID生成器
    ESClient                 es.Client             // Elasticsearch客户端
    ImageXClient             imagex.ImageX         // 图片服务
    OSS                      storage.Storage       // 对象存储
    ResourceEventProducer    eventbus.Producer     // 资源事件生产者
    AppEventProducer         eventbus.Producer     // 应用事件生产者
    KnowledgeEventProducer   eventbus.Producer     // 知识事件生产者
    CodeRunner               coderunner.Runner     // 代码执行器
    ParserManager            parser.Manager        // 文档解析器
    SearchStoreManagers     []searchstore.Manager // 搜索存储管理
    Reranker                 rerank.Reranker       // 重排序服务
    Rewriter                 messages2query.MessagesToQuery  // 查询改写
    NL2SQL                   nl2sql.NL2SQL         // 自然语言转SQL
    WorkflowBuildInChatModel modelbuilder.BaseChatModel // 内置聊天模型
}
```

### 3.6 API层

API 层处理 HTTP 请求和响应：

**中间件链** (`backend/main.go`)：

```go
// 中间件顺序很重要
s.Use(middleware.ContextCacheMW())      // 1. 上下文缓存
s.Use(middleware.RequestInspectorMW())  // 2. 请求检查
s.Use(middleware.SetHostMW())           // 3. 设置主机
s.Use(middleware.SetLogIDMW())         // 4. 设置日志ID
s.Use(corsHandler)                      // 5. CORS
s.Use(middleware.AccessLogMW())        // 6. 访问日志
s.Use(middleware.OpenapiAuthMW())      // 7. OpenAPI认证
s.Use(middleware.SessionAuthMW())      // 8. 会话认证
s.Use(middleware.I18nMW())             // 9. 国际化
```

---

## 4. 前端架构详解

### 4.1 Monorepo结构

前端采用 Rush.js 管理 Monorepo，包含 135+ 个包：

**项目配置文件** (`rush.json`)：
- Rush 版本：5.147.1
- pnpm 版本：8.15.8
- Node 版本要求：>=21

### 4.2 包层级管理

前端包按依赖层级分为 4 级：

| 层级 | 说明 | 覆盖率要求 |
|------|------|----------|
| Level 1 | 核心基础设施 | 80% 覆盖率, 90% 增量 |
| Level 2 | 共享组件/工具 | 30% 覆盖率, 60% 增量 |
| Level 3 | 业务功能模块 | 无要求 |
| Level 4 | 应用入口 | 无要求 |

### 4.3 核心包说明

**架构基础设施包 (arch/)**：
- `@coze-arch/utils` - 工具函数
- `@coze-arch/i18n` - 国际化
- `@coze-arch/logger` - 日志
- `@coze-arch/bot-api` - Bot API 客户端
- `@coze-arch/fetch-stream` - 流式请求

**业务包**：
- `@coze-agent-ide/*` - Agent IDE 功能
- `@coze-workflow/*` - 工作流相关
- `@coze-studio/*` - Studio 功能
- `@coze-project-ide/*` - 项目 IDE

**Adapter 模式**：
项目广泛使用 Adapter 模式解耦：
- `-adapter` 后缀：适配层
- `-base` 后缀：基础实现
- 例：`bot-hooks-adapter`, `bot-hooks-base`

---

## 5. 关键模块详细说明

### 5.1 工作流(Workflow)

工作流是 Coze Studio 的核心模块，支持可视化流程编排。

**核心接口** (`backend/domain/workflow/interface.go`)：

```go
// 可执行接口
type Executable interface {
    SyncExecute(ctx context.Context, config workflowModel.ExecuteConfig, input map[string]any) (*entity.WorkflowExecution, vo.TerminatePlan, error)
    AsyncExecute(ctx context.Context, config workflowModel.ExecuteConfig, input map[string]any) (int64, error)
    StreamExecute(ctx context.Context, config workflowModel.ExecuteConfig, input map[string]any) (*schema.StreamReader[*entity.Message], error)
    Cancel(ctx context.Context, wfExeID int64, wfID, spaceID int64) error
    // ...
}

// 作为工具使用
type AsTool interface {
    WorkflowAsModelTool(ctx context.Context, policies []*vo.GetPolicy) ([]ToolFromWorkflow, error)
    WithMessagePipe() (compose.Option, *schema.StreamReader[*entity.Message], func())
    // ...
}

// 对话流角色
type ChatFlowRole interface {
    CreateChatFlowRole(ctx context.Context, role *vo.ChatFlowRoleCreate) (int64, error)
    UpdateChatFlowRole(ctx context.Context, workflowID int64, role *vo.ChatFlowRoleUpdate) error
    // ...
}
```

**节点类型**：
- 代码节点 (Code)
- LLM 节点
- 知识检索节点
- 插件节点
- 条件节点
- 变量节点
- 数据库节点

### 5.2 知识库(Knowledge)

知识库提供 RAG（检索增强生成）能力。

**核心功能**：
- 文档解析：支持 PDF、Word、Excel、Markdown 等
- 分块策略：多种分块方式
- 向量存储：Milvus、Elasticsearch、OceanBase Vector
- 检索策略：混合检索、重排序

**关键服务** (`backend/application/knowledge/knowledge.go`)：

```go
type KnowledgeApplicationService struct {
    DomainSVC    *knowledge.DomainService
    // ...
}
```

### 5.3 插件系统(Plugin)

插件系统允许扩展 Agent 能力。

**插件类型**：
- API 插件：调用外部 API
- 工作流插件：封装工作流为工具
- 自定义插件

**关键文件**：
- `backend/application/plugin/plugin.go` - 插件服务
- `backend/crossdomain/plugin/` - 插件跨域实现
- `backend/conf/plugin/` - 插件配置

### 5.4 会话系统(Conversation)

会话系统管理用户与 Agent 的交互。

**关键概念**：
- Conversation：会话
- Message：消息
- AgentRun：Agent 运行

**事件流**：
```
User Message → AgentRun → LLM → Tools → Response
                ↓
           EventBus (异步通知)
```

### 5.5 应用(App)

应用是 Agent 和工作流的容器。

**核心功能**：
- 应用编排
- 连接器管理
- 变量管理
- 事件发布

### 5.6 单体Agent(SingleAgent)

单体 Agent 是完整的 AI Agent 实现。

**核心能力**：
- Prompt 管理
- 插件集成
- 知识库集成
- 记忆管理
- 工作流集成

---

## 6. 基础设施服务

### 6.1 事件总线(EventBus)

事件总线支持多种消息队列实现：

**支持的实现**：
- NSQ (默认)
- NATS
- RocketMQ
- Pulsar
- Kafka

**事件类型**：
- ResourceEvent - 资源事件
- AppEvent - 应用事件
- KnowledgeEvent - 知识事件

### 6.2 存储服务(Storage)

支持多种对象存储：

**实现**：
- MinIO
- TOS (字节火山引擎)
- S3 (AWS/兼容)
- ImageX (图片服务)

### 6.3 缓存服务(Cache)

基于 Redis 的缓存实现：

```go
type Cmdable interface {
    Set(ctx context.Context, key string, value any, expiration time.Duration) *StatusCmd
    Get(ctx context.Context, key string) *StringCmd
    // ...
}
```

### 6.4 搜索引擎(Elasticsearch)

用于全文检索和混合搜索：

```go
type Client interface {
    Search(ctx context.Context, index string, query map[string]any) (*Response, error)
    Index(ctx context.Context, index string, doc map[string]any) error
    // ...
}
```

### 6.5 向量数据库(Vector DB)

支持多种向量数据库：

**实现**：
- Milvus
- OceanBase Vector
- Elasticsearch (带向量支持)
- VikingDB

---

## 7. 依赖关系

### 7.1 后端Go依赖

**核心框架**：
```go
github.com/cloudwego/hertz v0.10.2    // HTTP框架
github.com/cloudwego/eino v0.4.8      // AI Agent框架
```

**模型集成**：
```go
github.com/cloudwego/eino-ext/components/model/openai
github.com/cloudwego/eino-ext/components/model/ark
github.com/cloudwego/eino-ext/components/model/claude
github.com/cloudwego/eino-ext/components/model/deepseek
github.com/cloudwego/eino-ext/components/model/qwen
github.com/cloudwego/eino-ext/components/model/gemini
github.com/cloudwego/eino-ext/components/model/ollama
```

**数据层**：
```go
gorm.io/gorm v1.25.11                 // ORM框架
gorm.io/driver/mysql v1.5.7           // MySQL驱动
github.com/redis/go-redis/v9 v9.7.3   // Redis客户端
```

**消息队列**：
```go
github.com/nsqio/go-nsq v1.1.0        // NSQ
github.com/nats-io/nats.go v1.34.1    // NATS
github.com/apache/rocketmq-client-go/v2 // RocketMQ
github.com/apache/pulsar-client-go v0.16.0 // Pulsar
```

### 7.2 服务依赖

通过 Docker Compose 部署：

```yaml
services:
  mysql:         # MySQL 8.4.5
  redis:         # Redis 8.0
  elasticsearch: # ES 8.18.0
  milvus:        # Milvus v2.5.10
  minio:         # 对象存储
  nsq:           # 消息队列
    - nsqlookupd
    - nsqd
    - nsqadmin
  etcd:          # 配置中心
```

---

## 8. 项目运行方式

### 8.1 环境要求

**最低配置**：
- CPU: 2 Core
- 内存: 4 GB
- Docker & Docker Compose

**软件要求**：
- Go >= 1.23.4 (后端开发)
- Node.js >= 21 (前端开发)
- Rush.js (Monorepo 管理)

### 8.2 Docker部署

```bash
# 克隆代码
git clone https://github.com/coze-dev/coze-studio.git
cd coze-studio

# 复制环境配置
cd docker
cp .env.example .env

# 启动所有服务
docker compose up -d

# 访问 http://localhost:8888
```

### 8.3 开发模式

**后端开发**：
```bash
# 启动中间件服务
make middleware

# 启动 Go 服务
make server

# 或完整开发环境
make debug
```

**前端开发**：
```bash
# 安装依赖
cd frontend
rush update

# 启动开发服务器
cd apps/coze-studio
npm run dev
```

### 8.4 构建命令

**Makefile 命令**：
```bash
make web          # 构建前端 + Docker
make fe           # 仅构建前端
make build_server # 构建 Go 服务
make middleware   # 启动中间件
make sync_db      # 同步数据库
make dump_db      # 导出数据库
make sql_init     # 初始化 SQL 数据
```

**Rush 命令**：
```bash
rush build           # 构建所有包
rush test            # 运行测试
rush lint            # 代码检查
rush update          # 更新依赖
```

---

## 9. IDL与代码生成

项目使用 Thrift IDL 定义 API 接口：

**IDL 目录结构** (`idl/`)：
```
idl/
├── api.thrift           # 基础 API
├── app/                 # 应用相关
│   ├── bot_common.thrift
│   ├── intelligence.thrift
│   └── ...
├── conversation/        # 会话相关
│   ├── conversation.thrift
│   ├── message.thrift
│   └── ...
├── data/               # 数据相关
│   ├── database/
│   ├── knowledge/
│   └── variable/
├── plugin/             # 插件相关
├── workflow/           # 工作流相关
└── ...
```

**代码生成**：
- 后端：使用 Hertz 生成的 Go 代码
- 前端：使用 `@coze-arch/idl2ts-*` 包生成 TypeScript 类型

---

## 10. 测试策略

### 测试框架

**后端**：
- Go 标准测试库
- `go test ./...`
- MockGen 生成 mock 代码

**前端**：
- Vitest 单元/集成测试
- `rush test`
- 覆盖率要求按层级区分

### 覆盖率要求

| 包层级 | 覆盖率要求 | 增量要求 |
|--------|----------|---------|
| Level 1 | 80% | 90% |
| Level 2 | 30% | 60% |
| Level 3-4 | 无要求 | 无要求 |

---

## 附录

### A. 关键配置文件

| 文件 | 说明 |
|------|------|
| `backend/conf/model/model_meta.json` | 模型元数据配置 |
| `backend/conf/workflow/config.yaml` | 工作流配置 |
| `docker/.env.example` | 环境变量模板 |
| `rush.json` | Monorepo 配置 |

### B. 重要环境变量

| 变量 | 说明 |
|------|------|
| `APP_ENV` | 应用环境 |
| `LISTEN_ADDR` | 服务监听地址 |
| `LOG_LEVEL` | 日志级别 |
| `USE_SSL` | 是否启用 SSL |
| `MAX_REQUEST_BODY_SIZE` | 最大请求体大小 |

### C. 联系方式

- GitHub Issues: https://github.com/coze-dev/coze-studio/issues
- 贡献指南: CONTRIBUTING.md
- 许可证: Apache 2.0
