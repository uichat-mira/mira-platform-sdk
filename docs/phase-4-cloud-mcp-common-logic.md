# Mira Phase 4 — 第一方云 MCP 应用共有逻辑清单

状态：**调研记录 / SDK 设计输入，尚非批准的 SDK API 或实施合同**

记录日期：2026-12-02

本次产品拷问将狐邮 Who You 与观澜 Guanlan 视为 Mira 云 MCP 的第一方标准应用。两者已经采用同一 Mira ID V1 接入契约及标准 MCP，但分别实现大量通用逻辑。本记录补充 [Phase 4 SDK 初稿](phase-4-platform-sdk-draft.md) 的服务端候选范围，不替代已有平台契约，不授权实施、迁移或发布。原初稿明确排除狐邮 Owner/admin 登录；这里将两个应用共有的 Owner 机制列为**待重新裁决的候选范围**，不是默默扩大已批准范围。

## 1. 已核实的共性与差异

源码基线：狐邮 prod `417bf414c92732fe95669d263f3ba0e103e49a9e`，观澜 prod `ab787d8848cd027a9eb60ac392544a26652f5318`。这是分支源码比较，不是部署版本证明或真实 OAuth/MCP 联验。

| 共有逻辑 | 当前事实及差异 | SDK 候选责任 |
| --- | --- | --- |
| 应用实例配置 | 两者独立稳定 APP_ID、HTTPS Origin、资源 URL、manifest revision、issuer/JWKS；实例 ID 的实际格式不同 | 配置类型、精确 URL 和身份约束校验；不生成第二套身份 |
| 应用 manifest | 同一 `/.well-known/mira-application`，schemaVersion 1，应用/服务独立身份；狐邮已有 iconUrl，观澜缺失 | 声明构建、校验、应用品牌元信息、服务/工具引用与 revision 语义；不复制工具 schema |
| 登记验证 | 同源 `POST /mira/verify-registration`，验证 APP_ID + AppSecret；均拒绝错误凭据 | 统一请求解析、输入限制、来源/资源约束、验证结果及错误；不负责 Cloud Auth 所有权台账 |
| AppSecret 生命周期 | 两者均支持轮换、当前凭据校验及旧凭据失效。狐邮保留部署 bootstrap Secret，轮换后存加盐摘要；观澜 bootstrap 和轮换后存 SHA-256 摘要 | 安全随机生成、摘要验证、原子轮换语义、只在明确授权响应中披露新 Secret；存储接口与 bootstrap 策略待裁决 |
| Mira ID OAuth PKCE | 两者使用授权码 + S256、state、回调和 token 交换、application-session 在线复核；狐邮封装加密 flow Cookie，观澜使用独立 state/verifier Cookie | 共享授权请求、PKCE、回调解析、身份与期限校验；适配宿主 Cookie/网络 |
| Web 会话 | 两者 Secure/HttpOnly/SameSite=Lax、AES-GCM 密封、按上游会话复核。狐邮直接导入 32 字节密钥；观澜 HKDF 域分离，并绑定 app/origin/revision/issuer | 统一会话 codec、期限、密钥格式/用途域隔离、Cookie 处理、退出；每实例独立密钥，禁止跨应用复用密钥 |
| Web 会话错误与撤销 | 均通过 application-session / logout 接口处理；狐邮在线复核以 boolean 表达，观澜区分上游暂不可用和授权失效 | 统一结果类型、超时、错误分类、fail-closed；不将网络失败误作已撤销 |
| Owner 初始化与密码认证 | 均有独立本地管理员、首次强制改密、PBKDF2-HMAC-SHA256 100000 轮、凭据版本及登录节流。狐邮允许默认初始密码并支持部署覆盖，观澜要求独立初始密码 | **待裁决扩展**：通用 Owner 状态机、密码摘要/版本、原子初始化与节流；需防公网抢先初始化，不能以默认弱密码替代控制权证明 |
| Owner 会话 | 狐邮密封 Cookie + D1 凭据版本，8h；观澜随机 opaque token + D1 会话摘要，15min，支持服务端删除单一会话；均可通过改密失效旧会话 | **待裁决扩展**：统一生命周期、注销语义、有效期、独立身份；评估存储/撤销与运行成本，非新增面向用户的会话管理页 |
| 资源服务器 JWT 验证 | 两边均自行实现 createCloudAuthVerifier：jose、EdDSA、remote JWKS、精确 iss/aud/resource/app_id/service_id、sub/device_id、iat/nbf/exp、最长 600s、封闭 claims；狐邮仅 whoyou.read，观澜允许 read/write 集合且要求 read | 优先提取通用 V1 verifier；scope 由应用声明，统一拒绝保留 Owner 主体；对时钟、JWKS 缓存、错误有共同测试 |
| 业务身份映射 | 两边将已验证 sub 映射为账号与默认 consumer；Owner 使用独立 local-owner 命名空间，狐邮 ID 由 appId 派生，观澜随机 ID | 统一可信 principal 类型与身份来源；账号/消费者实际开户、数据库及查询仍归业务 |
| 官方 MCP SDK 接线 | 两边使用 @modelcontextprotocol/server 2.4.0、createMcpHandler、legacy: reject、AuthInfo 适配、请求限制和标准 /mcp | 可共享 Mira 鉴权到官方 SDK AuthInfo 的薄适配；不重写 MCP transport、tools/list、tools/call 或 schema |
| 工具权限治理 | 狐邮通过 visibleToolNames / registrar 按凭据 scopes 注册工具；观澜三个工具均注册、decide 执行时独立检查 write。现行 V1 news 声明 read+write，不能假定平台支持按次选择 scope 子集 | 声明/可见性/执行授权一致性的辅助函数和契约测试；业务权限由资源端决定，保留执行时纵深校验；不要求客户端拦截 |
| 共用 HTTP 安全与配置检查 | Cookie 唯一性、安全响应头、同源请求保护、受限输入解析、明确失败、密钥不进源码/日志，两边分别处理 | 基础安全工具、配置诊断及测试 fixture；不强制统一页面框架或数据库 |

## 2. 需要解决的实现分歧（不是已批准的迁移决定）

- 两份 MCP JWT verifier 结构高度相似，属于最有证据的服务端共享候选；不要为各服务复制 claim 约束与签名规则。狐邮缺少观澜显式的 local-owner 前缀拒绝，需与身份发行方契约核对，不据此断言已有可利用漏洞。
- Web OAuth 握手及会话有不同 Cookie 结构、密钥名/格式、AAD、长度边界与故障语义；先对照真实 Cloud Auth 契约和浏览器限制，再选统一行为。现有加密 Cookie 不能假设跨实现兼容。
- Owner 与 AppSecret 采用不同存储格式、初始化和轮换方式。不要复制默认弱密码策略，不要让 SDK 自动轮换真实凭据，不要为了统一内部表示更换现有 APP_ID、账号 ID 或重建授权。
- 工具发现与执行的 scope 约束应一致；狐邮的可见性注册机制可作为参考，观澜现有写操作防御不能删除。区分平台可签发的权限集合、服务声明与业务调用时检查。
- `who-you/src/web/cloud-auth.ts` 当前约 1843 行，混合了平台认证、Owner、页面渲染及邮箱 OAuth；观澜已拆 application、manage、owner。应按责任提取，不搬运整个文件或把邮箱业务耦合进 SDK。

## 3. 拟议边界

- Mira ID：唯一身份、应用所有权、服务授权和凭据签发方；SDK 不维护第二份授权台账。
- Mira Platform SDK 服务端候选：实例声明/登记验证、应用 OAuth 和 Web 会话、资源凭据验证、可信 principal 与官方 MCP 接线、工具授权辅助、共通错误；Owner/登记凭据的通用实现和存储边界单独裁决。
- 产品：狐邮的邮箱提供商授权/凭据/同步/邮件；观澜的来源准入/订阅/采集/消费账本；各自的数据库、业务身份空间、业务策略、工具 schema、工具调用及 UI。
- 标准 MCP：仍由官方 SDK 实现。Mobile/Desktop 使用授权目录和标准 MCP，不因新增服务增加观澜或狐邮专属接入分支。
- 部署：应用独立 Worker、独立密钥、独立数据，不新建运行中的共享认证中心。部署脚本、基础设施资源和发布策略不在本轮共享清单中强行统一。

拟议优先序（非任务排期）：先共享协议类型与 V1 资源凭据验证/conformance，再评估 manifest/登记、OAuth/Web 会话；最后裁决 Owner、AppSecret 生命周期及可选工具治理辅助。抽象应有两个真实使用者和可验证收益。

## 4. 后续证据与未决问题

1. 对照 Cloud Auth 现行 V1 合同及实际发行响应：claims、scope、revision、会话有效期、撤销、错误类型。
2. 为两份现有 verifier 建立相同正反例，覆盖身份、资源、scope、过期、保留主体、JWKS 轮换/故障；真实发行方签发和标准 MCP Client 联验。
3. 验证 OAuth state/PKCE、回调、Cookie 篡改/重复/超长、会话过期、撤销及短时网络故障；区分产品本地测试与跨仓真实链路。
4. 若批准 Owner 通用化，先裁决公网安全初始化、会话 TTL、单会话撤销、并发改密/首次初始化、节流与 D1/Worker 成本。
5. 若批准 AppSecret 统一，证明并发轮换和旧凭据失效，保留原 APP_ID/ownership/既有用户授权；评估现存摘要与密钥格式迁移，禁止自动轮换。
6. SDK 是否包含独立服务端入口、适配器、通用 UI 组件或仅共享契约类型，需单独裁决；当前不预设包拓扑和版本策略。

## 5. 可回溯证据

固定源码链接（对应本记录基线）：

| 模块 | 狐邮 | 观澜 |
| --- | --- | --- |
| 应用实例 | [instance.ts](https://github.com/uichat-mira/who-you/blob/417bf414c92732fe95669d263f3ba0e103e49a9e/src/application/instance.ts) | [instance.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/application/instance.ts) |
| OAuth / Web 会话 | [cloud-auth.ts](https://github.com/uichat-mira/who-you/blob/417bf414c92732fe95669d263f3ba0e103e49a9e/src/web/cloud-auth.ts) | [oauth.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/application/oauth.ts), [session.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/manage/session.ts) |
| Owner | [owner-auth.ts](https://github.com/uichat-mira/who-you/blob/417bf414c92732fe95669d263f3ba0e103e49a9e/src/web/owner-auth.ts) | [credentials.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/owner/credentials.ts) |
| AppSecret | [app-secret.ts](https://github.com/uichat-mira/who-you/blob/417bf414c92732fe95669d263f3ba0e103e49a9e/src/application/app-secret.ts) | [secret.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/owner/secret.ts) |
| JWT verifier | [auth.ts](https://github.com/uichat-mira/who-you/blob/417bf414c92732fe95669d263f3ba0e103e49a9e/src/mcp/auth.ts) | [auth.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/mcp/auth.ts) |
| MCP 注册/接线 | [server.ts](https://github.com/uichat-mira/who-you/blob/417bf414c92732fe95669d263f3ba0e103e49a9e/src/mcp/server.ts) | [server.ts](https://github.com/uichat-mira/cloud-mcp-guanlan/blob/ab787d8848cd027a9eb60ac392544a26652f5318/src/mcp/server.ts) |

相关现行合同：[狐邮 Mira Application V1](https://github.com/uichat-mira/who-you/blob/prod/docs/engineering/mira-application-v1.md)、[观澜 GLN-015 #28](https://github.com/uichat-mira/cloud-mcp-guanlan/issues/28)。正式运行验收、消费者迁移、包发布均不属于本记录。
