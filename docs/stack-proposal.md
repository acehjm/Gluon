# Gluon 技术栈与实施提案 v4

整理日期：2026-12-05。本版替代 v3，依据《Agent Capability Gateway 架构设计》（`docs/agent-capability-gateway-architecture-final.html`，版本 1.1）更新。

标注：**【已核实】** 来自官方文档或本地代码；**【调研】** 来自搜索结果，未打开原始页面复核；**【建议】** 是待确认的判断。

---

## 1. 产品范围

Gluon 是企业内部的 Agent 能力开放与治理网关，单一组织独立部署。它把业务 API、原生工具和下游 MCP 服务整理成可发现、可授权、可调用的能力，通过一个统一的 MCP 入口提供给各自的 Agent 平台。

依据架构文档，系统由三部分组成：

| 部分 | 内容 |
| --- | --- |
| 管理面 | 管理控制台与管理 API：应用、接入方与凭证、MCP Server、Tool、Skill、授权策略、审计、身份提供方与映射 |
| MCP 接入与执行面 | 对外的 `/mcp` 入口：协议会话、身份校验、授权判定、限流与审计，以及把调用转发到原生工具、业务 API 或下游 MCP 服务 |
| 能力来源 | 原生 Tool、由业务 API 包装的 API Tool、下游 Remote MCP |

不在范围内：模型管理与路由、Agent 运行时、对话记忆、工作流编排、通用任务调度、知识库建设。

---

## 2. 已确认的决策

| 事项 | 决策 |
| --- | --- |
| UI 交互层 | 只使用 UI SDK，不做兼容，接受随版本成长的风险 |
| 管理控制台登录 | 自研 JWT + RBAC |
| API 契约 | OpenAPI，管理 API 使用 Huma v2（Gin 适配器） |
| 部署 | Linux 服务器，模块化单体：管理面与数据面在同一服务进程和同一数据库 |
| 项目内的 agent 配置 | 只保留 `AGENTS.md`，开发角色由 Orca 中的机器人承担 |

---

## 3. 技术栈

### 3.1 前端：管理控制台

| 关注点 | 选型 |
| --- | --- |
| 基础 | React 19、TypeScript、Vite、Tailwind v4 |
| 交互层 | `@ui-sdk/react` + `@ui-sdk/core`；带样式的组件由 shadcn 生成，base 为 `ui-sdk` |
| 路由 / 服务端状态 | TanStack Router、TanStack Query |
| 表格 / 图表 | TanStack Table（项目内封装 DataTable）、TanStack Charts |
| 状态 / 表单 | Zustand；表单用 form store + Zod `safeParse` |
| API 类型 | 由 OpenAPI 文档生成（`openapi-typescript`） |
| HTTP | axios + 拦截器（JWT 刷新、统一错误提示） |
| 图标 | hugeicons，经 `@/components/icons` 适配 |
| 校验与格式化 | Biome |

不引入：Base UI、Radix、cmdk、vaul、react-day-picker、next-themes、dnd-kit、React Hook Form、ESLint、Prettier。

控制台按管理 API 的资源划分为 8 个模块：应用、接入方与凭证、MCP Server、Tool（校验、版本、发布）、Skill（上传、版本、发布、回滚）、授权策略与授权关系、审计（查询、导出）、身份提供方与映射。

初始化命令：

```bash
npx shadcn@latest init --base ui-sdk --preset <code> --template vite --name gluon-web --no-monorepo -y
```

### 3.2 后端

| 关注点 | 选型 | 说明 |
| --- | --- | --- |
| 架构 | Go、DDD 分层（Handler / Service / Repository）、依赖注入、Gin | 沿用 Aurora |
| 管理 API | Huma v2，通过 `github.com/danielgtaylor/huma/v2/adapters/humagin` 挂载到 Gin，生成 OpenAPI 3.1 **【已核实】** | 仅管理 API 经过 Huma |
| MCP 入口 | 官方 Go SDK `github.com/modelcontextprotocol/go-sdk`，路径 `/mcp`，直接挂在 Gin 路由上 **【调研】** | 同一个 SDK 也用于连接下游 MCP 服务 |
| API Tool 调用 | 标准库 `net/http` 调用业务 API | |
| 数据访问 | GORM，只支持 PostgreSQL | 沿用 Aurora |
| 迁移 | `db/migrations` 成对 up/down SQL，生产环境不启用 AutoMigrate | 沿用 Aurora |
| 管理面认证 | 自研 JWT（访问、刷新、黑名单）+ RBAC | 沿用 Aurora |
| 数据面认证 | 客户端凭证（OAuth 2.0 Client Credentials、私钥 JWT）；用户身份来自客户身份提供方签发的令牌 | 具体库待选型 |
| 文件存储 | S3 兼容对象存储，沿用 Aurora 的 minio-go 与 `pkg/storage` | |
| 密钥保存 | 沿用 Aurora `internal/core/secret` 的加密方式；Tool 与下游 MCP 只保存密钥引用 | |
| 链路追踪 | 每次请求生成 Trace ID，贯通管理面、MCP 入口和下游调用 | OpenTelemetry 是否接入待定 |
| 治理 | 按 Tool、接入方、下游服务配置超时、并发上限、限流和熔断 | 库待选型 |
| 日志 | Zap + 请求 ID | 沿用 Aurora |

---

## 4. 设计体系

| 层 | 位置 | 内容 |
| --- | --- | --- |
| 设计语言 | `docs/design/` | 设计语言、页面模式、组件契约（含控件选择表）、验证方式 |
| token 与样式映射 | `web/DESIGN.md`、`web/src/styles/globals.css` | 字阶、配色、间距、密度 |
| 组件 | `web/src/components/ui` | shadcn 生成并按 token 调整样式，交互全部来自 UI SDK |

设计语言从 Aurora 的 4 份现行文档提炼：`design-language.md`、`ui-patterns.md`、`component-contracts.md`、`verification.md`，`control-selection.md` 并入组件契约。提炼时只保留与组件库无关的原则，示例重写为 UI SDK 的写法。

### 4.1 UI SDK 规则

以下条款写入前端开发文档：

1. 交互组件只能来自 UI SDK。业务代码从 `@/components/ui` 导入，`@ui-sdk/*` 只出现在这个目录。
2. 从各组件的入口导入，如 `@ui-sdk/react/select`。
3. 组件组合用 `render`。
4. 弹层就地渲染，进入 top layer：不加 `z-index`，包裹层的子选择器用 `:not([[popover]])` 排除弹层。
5. 状态样式只针对 `data-slot` 和状态属性；布尔状态属性是空字符串，Tailwind 变体写成 `data-[selected]:`。
6. 全局样式首行是 `@layer ui-sdk;`，位于 `@import "tailwindcss"` 之前。
7. shadcn 未提供的交互组件，用 `@ui-sdk/core` 的行为构建，放在 `components/ui`；无交互的组件（如 Card、Badge）直接用 Tailwind 写。
8. 写组件前先读 `web/node_modules/@ui-sdk/react/docs/llms.txt` 索引到的对应文档。

---

## 5. 项目内的 agent 配置：只保留 AGENTS.md

项目内不维护 rules、skills、子 agent、命令和 hook。

`AGENTS.md` 控制在一页以内，只写：

- **项目定位**：Agent 能力网关，技术栈见本文。
- **硬性边界**：交互组件只用 UI SDK；Handler / Service / Repository 职责不穿透；管理 API 通过 Huma 注册并进入 OpenAPI；用户身份只来自可信令牌，不信任调用方自报的身份；保留字段由服务端注入；凭证不落明文、不写日志；数据库只用 PostgreSQL。
- **按任务阅读**：一张表，指向下面对应的文档。
- **必须提问和必须验证的场景**：沿用 Aurora `AGENTS.md` 中这两节的精简版。

代码约束从 Aurora 的 3 个 rules 精简为 3 份开发文档，人与机器人共用：

| 文档 | 内容来源 | 去掉的内容 |
| --- | --- | --- |
| `docs/dev/frontend.md` | Aurora `rules/frontend.md`、`frontend-feature` skill | Base UI、Radix、Coss、已被替换的依赖、React Hook Form 的沿革说明 |
| `docs/dev/backend.md` | Aurora `rules/backend.md`、`backend-feature`、`api-endpoint` | Swagger 注解、OAuth2 策略、弱电工程业务示例 |
| `docs/dev/database.md` | Aurora `rules/database.md`、`db-migration` | `biz_` 业务表前缀等与网关无关的内容 |

规则只在一处维护：`AGENTS.md` 写边界和入口，开发文档写具体约束，设计文档写设计内容，三者不互相复制。Orca 中机器人的提示词只写角色职责，项目规则一律引用 `AGENTS.md`。

---

## 6. 目标目录结构

```
Gluon/
├── AGENTS.md
├── CLAUDE.md                 # 指向 AGENTS.md
├── cmd/server/
├── internal/
│   ├── core/                 # 配置、日志、数据库、认证、密钥
│   ├── domain/               # 领域模型与 DTO
│   ├── features/             # 管理面：application、client、server、tool、skill、policy、audit、identity、file
│   ├── gateway/              # 数据面：mcp 入口、鉴权、tool router、执行器、治理
│   └── router/
├── db/migrations/
├── docs/
│   ├── design/               # 设计语言 4 份文档，以及代码级设计 implementation.md
│   ├── dev/                  # frontend、backend、database
│   ├── agent-capability-gateway-architecture-final.html
│   └── stack-proposal.md
└── web/
    ├── DESIGN.md
    ├── components.json       # base: ui-sdk
    └── src/
        ├── components/ui
        ├── components/shared
        ├── components/icons
        ├── features/
        └── styles/globals.css
```

---

## 7. 实施顺序

实施阶段沿用架构文档第 12 节的划分。

| 步骤 | 内容 | 验收重点 |
| --- | --- | --- |
| 1. 脚手架 | `AGENTS.md`、3 份开发文档、前端初始化、后端骨架（Gin + Huma + GORM）、Git 仓库 | 前后端能启动，OpenAPI 文档能导出 |
| 2. 阶段一：基础网关 | 接入方管理、凭证、身份提供方接入、应用、MCP 标准 Tools、API Tool、基础授权与审计 | 一个自建 Agent 和一个第三方 MCP 客户端接入，并调用一个真实的业务 API Tool |
| 3. 阶段二：能力管理完善 | Tool 版本、原生与下游 MCP、Skill 管理与分发、渐进式发现、授权策略；控制台 8 个模块的页面 | 多个应用和接入方可独立授权；Skill 可按需读取 |
| 4. 阶段三：文件与运行治理 | 文件上传下载、限流、并发、熔断、链路追踪、完整审计 | 大文件链路可控；越权和异常流量有防护 |
| 5. 阶段四：生产强化 | 安全评估、压力测试、备份恢复、监控告警 | 通过组织内部验收 |

第一次交给机器人的范围是步骤 1 和步骤 2。

---

## 8. 需要确认的契约问题

架构文档与 Aurora 的现有约定有几处不同，需要确定以哪个为准。

| 问题 | 架构文档 | Aurora 现有约定 | 建议 |
| --- | --- | --- | --- |
| 分页 | `limit`、`cursor`，返回 `items`、`next_cursor` | `page`、`pageSize`，返回 `list`、`total`、`page`、`pageSize` | 控制台列表需要总数和跳页，用页码分页；审计导出这类大批量读取用游标 |
| 路径前缀 | `/api/v1/...` | `/api/...` | 跟随架构文档 |
| 并发控制 | `ETag` / `If-Match` | 更新请求带 `version` 字段 | 跟随架构文档；Huma 对 `If-Match` 的支持需要在实现时确认 |
| 写操作幂等 | `Idempotency-Key` | 无 | 跟随架构文档 |
| 错误码 | `GW_` 前缀的网关错误码 | `apperror` 错误码体系 | 沿用 `apperror` 的机制，错误码按架构文档命名 |
| 认证 | 数据面用 OAuth 客户端凭证和身份提供方的用户令牌 | 自研 JWT | 两者并存：自研 JWT 只用于控制台登录，MCP 入口按架构文档 |

### MCP 协议版本

**【调研】** 架构文档 6.1 节的 `initialize` 握手和 `notifications/initialized` 是 2026-07-28 之前的协议流程。搜索结果显示：

- 2026-07-28 版协议取消了握手，改为无状态：每个请求在 `_meta` 中携带协议版本和客户端能力，并新增了 `server/discover`。
- Go SDK 只在 `StreamableHTTPOptions.Stateless = true` 时接受 2026-07-28 版的请求。
- 2026-07-28 版的 Streamable HTTP 不定义客户端到服务端的通知，架构文档中"接收取消通知"的处理需要重新确认。

需要确定网关支持哪些协议版本，以及是否同时兼容旧版握手的客户端。这应作为代码级设计的第一项内容。

---

## 9. 机器人分工

| 机器人 | 是否参与 | 负责的内容 | 介入时机 |
| --- | --- | --- | --- |
| 项目编排 | 参与，作为总入口 | 拆解任务、按依赖调度其他机器人、汇总产出、把需要用户决定的事项上报 | 实现全程 |
| 系统架构 | 参与，最先开始 | 代码级设计，写入 `docs/design/implementation.md`：模块边界与目录、数据表、MCP 协议版本与 SDK 用法、第 8 节各问题的方案 | 软件开发之前 |
| 软件开发 | 参与 | 步骤 1 的脚手架，然后按步骤 2 的范围逐块实现；每完成一块，向代码审查请求审查 | 代码级设计确认之后 |
| 代码审查 | 参与 | 审查每次交付。重点是：用户身份不可由调用方自报、保留字段由服务端注入、凭证不泄露、业务代码不直接导入 `@ui-sdk/*` | 每次交付之后 |
| 产品经理 | 暂不参与 | 架构文档已经确定了范围。进入各模块的控制台页面开发时，再为页面定义需求和验收标准 | 阶段二起按需 |

### 9.1 交给项目编排的任务说明

```text
目标：按 docs/stack-proposal.md 和 docs/agent-capability-gateway-architecture-final.html 初始化 Gluon 项目，并完成架构文档中的阶段一（基础网关）。

步骤：
1. 交给系统架构，产出代码级设计，写入 docs/design/implementation.md。内容包括：模块边界与目录、数据表、MCP 协议版本与 SDK 用法、管理 API 约定。stack-proposal.md 第 8 节列出的待确认问题，先给出建议方案。
2. 代码级设计确认后，交给软件开发。先搭脚手架：AGENTS.md、三份开发文档、前端初始化、后端骨架。再按阶段一的范围逐块实现。每完成一块，向代码审查请求审查。
3. 汇总每次交付的审查结论和未解决的问题。需要我决定的事项，集中告诉我。

完成标准：一个 MCP 客户端能用客户端凭证连接 /mcp，调用一个已发布的 API Tool，并在审计中查到这次调用。

约束：交互组件只用 UI SDK。动手前先读 /Users/majhdkl/Documents/code/Gluon/docs/stack-proposal.md。
```

### 9.2 交派之前要处理的事

- **机器人的提示词里目前没有 `## Never` 段。** 五个 `SOUL.md` 都是用新稿整体替换的，机器人的修改权限只取决于 Orca 的授权设置。交派时在任务里写明允许做什么，或者先把 `## Never` 补回。
- **Gluon 目录还不是 Git 仓库。** 代码审查需要对比变更，应先 `git init` 并做一次初始提交。
- **`docs/orca-bot-souls.md` 不属于项目文档。** 建仓时把它移出目录。
- **每个机器人都新开会话。** 新的提示词在新会话中才生效。

---

## 10. 未核实事项

- MCP Go SDK 和 2026-07-28 版协议的信息来自搜索结果。本次无法打开 GitHub 和规范网站，没有读到原始页面。
- 架构文档引用的 SEP-2640（Skills 扩展）和文件上传下载扩展草案的状态，本次没有复核。
- Huma 的具体版本号、对 `ETag` / `If-Match` 的支持，以及不启动服务导出 OpenAPI 文档的命令。
- 数据面认证、治理和链路追踪的库没有做选型。
- 没有实际运行 shadcn `ui-sdk` base 的初始化，可用组件清单需初始化后查看。

## 参考来源

- [UI SDK 文档](https://ui-sdk.dev/docs)、[组件目录](https://ui-sdk.dev/docs/components)、[Style a Component](https://ui-sdk.dev/docs/core/kernel/style-a-component)、[Installation](https://ui-sdk.dev/docs/react/installation)
- [vercel-labs/ui](https://github.com/vercel-labs/ui)、[ui-sdk SKILL.md](https://github.com/vercel-labs/ui/blob/main/packages/core/skills/ui-sdk/SKILL.md)
- [shadcn MCP frameworks and bases](https://www.shadcn.io/mcp/frameworks)、[shadcn ui-sdk rules](https://github.com/shadcn-ui/ui/blob/main/skills/shadcn/rules/ui-sdk.md)
- [Huma OpenAPI Generation](https://huma.rocks/features/openapi-generation/)、[Huma Bring Your Own Router](https://huma.rocks/features/bring-your-own-router/)
- [MCP Go SDK releases](https://github.com/modelcontextprotocol/go-sdk/releases)、[MCP Go SDK protocol docs](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/protocol.md)、[MCP Go SDK LifeCycle](https://go.sdk.modelcontextprotocol.io/protocol/)、[go-sdk streamable.go](https://github.com/modelcontextprotocol/go-sdk/blob/main/mcp/streamable.go)
- [MCP 2026-07-28 Streamable HTTP spec](https://github.com/modelcontextprotocol/modelcontextprotocol/blob/main/docs/specification/2026-07-28/basic/transports/streamable-http.mdx)
