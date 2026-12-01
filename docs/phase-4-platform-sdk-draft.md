# Mira Phase 4 — Platform SDK 总体设计草案

状态：**方向已明确 / 详细设计待验证 / 尚未授权实施**

初稿：2026-11-27；范围修订：2026-12-02。

维护者本轮裁决：Mira Platform SDK 不仅是 Cloud Auth API Client，而是 Mira 生态的标准应用开发套件。对与产品业务无关、接入生态所必需的通用逻辑，应尽可能提供完整抽象，而非只提供零散 helper。官方 MCP SDK 集成、APP_ID/AppSecret 生命周期、管理员及会话管理均纳入总体设计方向。具体 API、存储格式、策略默认值与迁移合同尚未批准。

本文件是 SDK 设计方向的唯一主文档；[第一方云 MCP 共有逻辑清单](phase-4-cloud-mcp-common-logic.md) 保留源码证据及差异。当前仓库仍仅存设计文档，不授权新增运行时代码、依赖、迁移或发布。

## 1. 问题与设计目标

Mobile、Desktop 已重复实现 Mira ID OAuth/PKCE、应用与服务发现、短期凭据获取、平台错误解释及宿主适配。狐邮、观澜作为第一方标准云 MCP 应用，又分别实现了实例登记、Secret、Web OAuth、管理员、资源凭据验签与 MCP 接线。实际共性和差异见上述调研清单。

核心衡量标准：开发第三个 Mira 云 MCP 应用时，开发者是否可以只声明应用、提供业务存储与业务 Tools，而不重新实现任何通用平台接入逻辑。

抽象以完整能力为单位：SDK 提供默认可运行的标准接入、可组合的底层模块以及官方 MCP SDK 原生接口；宿主提供运行环境和必要配置。不能为了避免过度设计，把已反复出现的通用责任重新交还给每个产品。也不为假想功能构建复杂框架。

## 2. 总体架构

```text
应用服务端（狐邮 / 观澜 / 新应用）
    声明应用、品牌、服务、Tools、业务策略及数据
                         |
                Cloud application SDK
    实例初始化 / APP_ID / AppSecret / 管理员 / Web OAuth
    Manifest / 登记验证 / Web 会话 / HTTP 安全
    资源凭据验签 / principal / 工具治理 / MCP 集成
                         |
                  官方 MCP Server SDK
                         |
                  标准 MCP transport
                         |
                  官方 MCP Client SDK
                         |
                    Mira client SDK
    Mira ID 登录 / 授权目录 / 服务凭据 / 连接生命周期
                         |
             Mobile / Desktop / OMM 等终端

Mira ID 是唯一身份、应用所有权、服务授权与凭据发行方。
各应用独立部署，独立持有密钥、数据及业务权限。
```

工作名称保留 `uichat-mira/mira-platform-sdk`，可能的包名为 `@uichat-mira/platform-sdk`。上图为责任边界，不意味着所有运行时必须打包同一依赖。

## 3. 应用服务端抽象（本轮明确纳入范围）

| 模块 | SDK 负责 | 应用提供或保留 |
| --- | --- | --- |
| 实例身份 | 首次初始化、稳定 APP_ID 生成/校验/持久化、实例配置与恢复、并发初始化 | 产品标识、正式 origin、已有实例 ID 导入 |
| 登记凭据 | AppSecret 安全生成、摘要持久化、验证、原子轮换、旧值立即失效、一次性明文交付、状态查询 | 受保护的管理入口与实例存储 |
| 密钥基础设施 | CSPRNG、Web 会话密钥生成/加载、用途域分离、格式及版本校验、加密 Cookie codec、存储适配 | 独立实例的受控 Secret 存储、宿主配置 |
| 应用声明与登记 | manifest 构建、公开品牌 iconUrl、应用/服务身份、revision 语义、同源登记验证 endpoint | 名称、Logo 资产、服务配置、实际工具声明 |
| Mira ID 应用登录 | PKCE、state、回调、交换、会话确认、退出、错误分类、Cookie 生命周期 | 业务开户钩子与登录后页面 |
| 本地管理员 | 安全首次初始化、admin 登录、首次改密、密码摘要、节流、凭据版本、会话签发/验证/撤销、注销 | 部署方控制权证明、持久存储及管理员业务权限 |
| 可信身份 | 区分本地 Owner 与 Mira ID，校验 sub、构建 principal、提供幂等开户生命周期接口 | 业务账号/消费者表及隔离查询 |
| 服务端 MCP | 集成官方 MCP SDK、resource metadata、标准 transport、请求路由、JWT verifier、JWKS、AuthInfo、工具注册 | 工具 schema、handler、业务权限及确认机制 |
| 权限与披露 | 按授权 scopes 处理工具可见性和执行检查，校验服务声明与实际工具一致性，检验风险扩展字段的配置完整性 | 每个工具的权限、风险提示与业务效果 |
| 标准管理 UI | 可选的登录、改密、账户、应用实例与 AppSecret 管理视图及通用控制逻辑 | 品牌和主题、业务页面、自定义渲染 |
| 通用运行时 | 存储适配、迁移接口、HTTP 安全、错误与脱敏日志、诊断、测试 fixture/conformance | 业务数据库、宿主资源、发布策略 |

不是要求应用使用一个黑盒。每项能力应既可由高层入口自动装配，也可通过公开模块组合、替换与扩展。对通用模块不得再要求业务项目复制一份默认实现。

### 3.1 实例身份、Secret 与初始化

- 新实例使用 SDK 的初始化流程生成稳定 APP_ID 和高熵 AppSecret；已有实例通过显式导入保留原 ID、ownership、账号与授权。重启、重新部署、换云供应商不得重生身份。
- 初始化必须原子、幂等、可恢复，不能因一次读取失败擅自创建新身份或凭据。SDK 管理通用持久化结构与适配器，应用无需编写相同的实例表和轮换状态机。
- 登记 AppSecret 与 OAuth 凭据、MCP bearer、Owner 密码、会话密钥严格分离。AppSecret 默认仅持久化单向摘要；生成/轮换明文仅在明确授权操作中交付，遗失通过显式轮换解决。旧实现 bootstrap 明文绑定的迁移策略待定。
- AppSecret 轮换原子化，校验当前版本，旧值不可再登记；不得改变 APP_ID、删除所有权或撤销已有应用/用户授权。任何真实凭据轮换需要明确授权，不作为升级副作用。
- 会话密钥通过 SDK 提供的生成/加载流程放入每实例独立的受控 Secret 存储，不需要业务开发者自行实现生成与加密；不得假设所有宿主都可直接写入平台 Secret，必要时由部署 adapter 或受保护初始化命令完成。不得写到源码、日志、公开 manifest 或普通业务配置。
- 明确初始化状态与就绪诊断，避免缺少 secret 时出现只有部署者才能猜懂的故障。未初始化的公开实例不得被陌生访问者抢先认领。

### 3.2 管理员、Mira ID 会话与通用管理界面

- 提供统一管理员入口和 Owner 初始化、改密、限速、有效期及服务端撤销策略。用户所熟悉的初始登录体验需与公网控制权证明结合，不能仅靠公开默认弱密码后首次改密来保护初始化。初始凭据方案、会话 TTL、密码 work factor 与存储成本在详细设计中明确。
- 管理员属于本实例，不是 Mira ID 用户，不获得其他账号或 MCP 授权；改密使旧会话失效，注销语义应清晰并可验证。
- Mira ID 应用登录、应用 session 与 MCP 服务授权区分；遵循现行 V1 OAuth/PKCE、回调及在线 session 复核，失效与上游不可用分别处理。登录后账号初始化通过幂等业务 hook 实现，SDK 不拥有业务表。
- 标准页面/组件可选，包含登录、首次改密、管理员账户和当前应用实例管理（APP_ID、AppSecret 操作）。界面可按产品 token 定制，不新增面向用户的品牌陈列页、无业务必要的会话管理页或伪授权状态。业务 UI、邮箱配置和新闻订阅仍由应用自行实现。

### 3.3 官方 MCP SDK 是集成依赖，不是外部留给开发者的接线工作

- 服务端入口负责组合官方 MCP Server SDK、标准 Streamable HTTP transport、资源服务器 metadata、路由和已验证 principal。标准版本和依赖由平台 SDK 管理；保持官方 SDK 的协议行为和原生扩展能力。当前两个参考应用使用官方 2.4.0，未来版本按兼容验证决定。
- 客户端入口集成官方 MCP Client SDK，使用 Mira ID 目录和凭据连接标准 resource，提供连接、发现、调用、凭据更新、错误及关闭生命周期。不能要求每个宿主重复建立同一接线流程，也不能把 Mira 平台授权变成自创 MCP 协议。
- SDK 对通用 V1 JWT 的 issuer、aud/resource、app_id/service_id、sub/device_id、时间、scope、JWKS 负责；拒绝保留 Owner 主体，按现行平台能力签发/验证，不虚构按次 scope 子集。
- 业务工具通过统一 registrar 声明 schema、annotations、权限及 handler。可见性和执行授权由资源端保障；Mira 客户端消费服务端真实发现结果，不按产品名做特例拦截。
- MCP tools/list、tools/call、transport wire format 和协议协商始终由官方 SDK 实现。允许应用访问官方 SDK 实例及原生扩展接口；不分叉、不重写协议、不将标准能力强行限制在 Mira 私有 API 内。

### 3.4 开发体验示例（概念形态，非已发布 API）

```ts
const app = createMiraCloudApplication({
  projectId: "guanlan",
  name: "观澜 Guanlan",
  iconUrl: "/brand/icon.png",
  origin: config.publicOrigin,
  identity: config.miraId,
  storage: d1PlatformAdapter(env.DB),
  secrets: hostSecretAdapter(config),
  services: [newsService],
  onAccountReady: provisionNewsAccount,
});

app.registerTool(newsToolDeclaration, async (input, context) => {
  return newsBusiness.read(context.principal, input);
});

export default app.handler;
```

以上代表期望减少的应用胶水代码，不是承诺最终函数签名。初始化与轮换由受控流程执行，handler 不因访问请求自动生成/轮换真实密钥。现有产品 ID 和密钥可以导入，不要求新建身份。应用应可接入原生 MCP 工具注册/扩展接口，同时维持权限约束。

### 3.5 风险声明检验与生态评级基础（2026-12-02 补充方向）

维护者明确：SDK 必须检验工具是否配置风险相关扩展字段，并为未来生态评级提供统一、可复用的检查能力。生态评级引擎也可由 SDK 提供；这是待进一步设计的方向，不代表评级规则或分数已经确定。

#### 声明检验器

以 [Mira ID 开放平台 V1 §5.2](https://github.com/uichat-mira/cloud-auth/blob/prod/docs/open-platform-protocol-v1.md#52-mira-外层服务声明与治理信息) 和实际标准 MCP ToolAnnotations 为契约来源，不复制、私改标准 schema。统一检查以下内容：

- 对每个实际注册/发现的工具，检查官方 annotations 的 readOnlyHint、destructiveHint、idempotentHint、openWorldHint，以及 Mira 外层 toolGovernance、riskHints、confirmationHint 的存在性、合法值、类型和引用完整性。区分字段缺失、显式空集合、合法声明、非法声明、未知扩展值与无法验证；缺失不能被解释成无风险。
- riskHints 当前 V1 固定维度：sensitive-data-read、external-side-effect、irreversible、credential-use、code-execution、financial-action。confirmationHint 当前只允许 recommended。selectionWeightHint 另行检查范围及归属，不作为风险评级或授权证明。具体规则从协议版本化契约维护，不在多个产品硬编码独立规则。
- 按 APP_ID + serviceId + MCP tool name 精确关联，绑定 manifestRevision 和实际 resource；检查悬空/重复引用、跨实例错配、未配置治理声明的工具。实际 tools/list 应使用相应权限上下文进行全页发现；不能把某个 scope 下合法不可见的工具误判为不存在。
- 提供一致性诊断：例如只读标记不代表不敏感，写工具也可能返回私密数据；字段配置和实际风险语义分别验证。静态检验不能证明业务行为真实安全，语义证据由 handler、业务约束、权限测试和必要的运行链路验证补足。不能为填满字段自动生成低风险结论，也不要求每个工具填满六个风险标签或强制建议确认。
- 检验器应可用于注册/构建阶段、CI 契约测试、应用自检及授权目录与真实 MCP discovery 的对照；输出结构化、可定位到工具和字段的报告，包含规则版本、证据范围、缺项、非法项及待核实项。原生 MCP SDK 扩展入口也应纳入同一审计视图，避免绕过 registrar 的工具逃逸检查。
- 当前 V1 治理字段是可选的。SDK 发现缺项应明确报告，不擅自改变 V1 线协议、拒绝合法标准 MCP 工具或自动阻断运行。第一方 SDK 完整性标准、发布门禁严重度、豁免规则须在后续详细设计中明确；不因检验失败引入客户端产品专属拦截。

#### 统一生态评级引擎（后续设计）

建议将检验器与评级引擎拆成独立逻辑层：检验器生成证据，评级引擎按版本化生态策略消费证据，而不是各产品自行计算评分。共享规则实现可供 SDK、CI、Mira ID 或生态评估流程复用；是否由 SDK 直接提供完整评级引擎、最终评级发布与信任权威归属，留待明确。

可能的评级维度包括风险声明覆盖与完整性、规范符合度、声明与真实工具目录一致性、权限与风险语义证据、验证覆盖及证据时效。必须区分发布者自报、自动检验、独立验证和未知证据，评级结果可追溯到应用实例、服务、工具、manifestRevision、SDK/规则版本和证据时间。不能将自报或字段齐全直接当作安全认证，不能通过少填风险标签获得更优评级，也不能因诚实报告真实高风险而简单降低质量评级。

评级属于生态应用的合规与可信程度评估，与单次工具调用风险判断、授权、用户确认、结果披露策略相互独立。现行 V1 明确不定义 R0–R4 等单轴工具风险等级；未来生态评级不应被冒充为该协议字段或成为授权凭据。评级模型、权重、等级、阈值、强制门禁及治理权威尚未确定，不在本草案固化。 

参考案例：观澜 prod 的三个工具均提供四项 MCP annotations；manifest 对 whoami 和 news_recent 声明 sensitive-data-read，news_decide 缺少治理条目，且其返回可能包含私有决策原因及成果链接。这是完整性检验和后续语义核查的具体输入，不是运行时漏洞或评级结论。参见[源码调研清单](phase-4-cloud-mcp-common-logic.md)。

## 4. 客户端平台抽象

保留 11-27 初稿已提出的消费端职责，并与服务端 SDK 形成可验证的闭环：

- Mira ID：authorization request、PKCE、callback、state/issuer 校验、code exchange、现行合同支持的会话/退出行为。
- 应用服务目录：按 APP_ID 聚合，区分应用与 service 名称、图标、资源、scope、revision；不在端内硬编码狐邮或观澜。
- 服务凭据：类型化请求/响应、resource/expected-revision 约束、更新和撤销/冲突错误；按宿主安全存储。
- MCP Client 集成：官方 SDK 原生能力与标准 transport，授权目录到连接的装配、调用生命周期；不引入代理协议或第二套 Tool schema。
- 平台适配：网络、openExternal、secureStore、随机数、回调接收、连接和安全存储边界。Electron、React Native、Browser、Node/Worker 不强制共享不兼容运行时代码。
- 共通错误：认证需要、授权拒绝/撤销、服务删除/不可用、revision 冲突、网络暂不可用、配置错误、协议不兼容；精确 wire 映射需核实现行平台契约。

## 5. 工程结构与适配

以可组合能力划分，以下仅为逻辑模块草图，不锁定 npm 包拓扑：

```text
core/                  平台类型、配置、错误、身份、安全原语
application/           实例、APP_ID、Secret、manifest、登记
auth/                  Mira ID OAuth、Web session、Owner
mcp/server/            官方 Server SDK 集成、verifier、registrar
mcp/client/            官方 Client SDK 集成、连接生命周期
client/                Mira ID 客户端、授权目录、服务凭据
adapters/              Worker/D1、Secret 存储、Node、Electron、RN
management-ui/         可选标准页面/组件
governance/            声明完整性检验、结构化证据、候选统一评级引擎
testing/               共享 conformance、fixture、运行时验证
```

通用数据由 SDK 提供明确 schema 与迁移接口，按实例隔离；业务表与生命周期由业务负责。宿主适配器不得暴露明文凭据给不必要的运行环境。按入口隔离 server/client/UI 依赖，避免移动端引入 Worker 或管理 UI，避免纯服务端引入客户端宿主依赖。

包数量、版本策略、依赖兼容矩阵、可选 UI 技术栈及具体存储接口仍需详细设计。先支持真实参考应用使用的 Worker/D1 环境，而非为每一种数据库编写无证据的实现。

## 6. 明确不做

- 不重新发行 Mira ID 身份、OAuth 凭据或 MCP 服务票据；不建设第二套中心化授权台账。
- 不重写或私有化标准 MCP，不复制工具 schema 到平台声明作为第二真相源。
- 不接管狐邮邮箱、邮件凭据、同步、发信、观澜来源、采集、订阅、消费账本等业务。
- 不把产品权限决策、产品数据库、业务 UI 或特有工作流塞入平台 SDK；不引入 Desktop Remote Host、Cloud Relay 业务或 Mobile Local Provider 业务。
- 不混用各实例 Secret、账号或数据；不自动执行真实凭据轮换、所有权变更、生产部署。
- 不以设计文档为实施许可，不迁移现有消费者或发布包。

## 7. 验证与实施前未决问题

统一 conformance 必须覆盖实例重复启动/并发初始化/已有 ID 导入、AppSecret 原子轮换、密钥隔离、Owner 改密/注销、真实 Mira ID 登记与 OAuth/PKCE、会话撤销及上游故障、JWT/JWKS 负例、权限与工具可见性、官方 MCP Client/Server 互操作、多账号隔离、运行成本。风险治理 conformance 还须覆盖缺失/空值/未知/非法字段、悬空引用、原生 SDK 扩展工具、按 scope 发现与分页、声明修订及语义证据不足；未来评级引擎须验证相同证据与规则得到一致结果、证据不足不被当成安全。对两参考应用分别保留真实业务链路回归。不能用 mock 发行方宣称跨仓真实验收。

后续需要明确：现行 Cloud Auth 精确 wire contract；MCP 版本兼容；初始化控制权证明与凭据策略；会话 TTL 和撤销成本；已有身份/摘要/Cookie 无损迁移；D1 schema 及其他 adapter 需求；包拓扑、版本政策、首个采用者及实施顺序。

成功标准不是共享函数数量，而是以第三个应用的最小样板和狐邮/观澜对照证明：只声明业务与配置即可完成平台接入，没有重复实例管理、加密、登录、验签、协议胶水；性能、资源成本与安全边界仍可验证。

## 8. 当前决策状态

已明确设计方向：面向客户端与服务端的标准应用开发套件；尽可能抽象通用接入；集成官方 MCP SDK；包含完整实例 ID/Secret、管理员、会话及应用管理能力；采用独立业务与运行时适配边界；统一风险扩展字段完整性检验纳入 SDK 职责，统一生态评级引擎作为后续设计方向。

尚未批准：具体 API/目录为兼容契约、包名与拓扑、默认认证参数、凭据/数据迁移方式、首批施工范围、发布计划、生态评级模型与评分规则、评级权威及发布门禁。仍属第四期设计材料，任何代码施工须另有明确授权。
