# ShopPilot

> 全栈电商项目 · Vue3 + Spring Boot WebFlux + MySQL ｜ 附带 AI 对话导购能力

一个从商品浏览、SKU 选择、购物车到下单结算的完整电商前台，后端基于 **WebFlux + R2DBC 全响应式栈**，前端 Vue3 手写交互与流式渲染。在此基础上叠加一层 AI 导购：用户用自然语言表达模糊需求，由 Agent 完成选品与解释。

主体是全栈工程：16 张表的领域建模、响应式数据访问、订单事务与并发扣减、统一异常与链路追踪、前端请求竞态控制。AI 导购是叠加在这套业务骨架之上的差异化能力，而非项目主体。

## 技术栈

| 层 | 选型 | 说明 |
|---|---|---|
| 前端 | Vue 3.5 + TypeScript + Vite | 无 UI 组件库，样式与交互全部手写 |
| 后端 | Spring Boot 3.5 WebFlux | 全链路非阻塞，从 Filter 到 Controller 到 Repository 无一处阻塞调用 |
| 数据访问 | Spring Data R2DBC + r2dbc-mysql | 响应式驱动，而非在 WebFlux 里混用 JDBC |
| 鉴权 | JWT（jjwt）+ WebFilter | 自定义过滤器解析令牌并注入 `UserContext` |
| 数据库 | MySQL 8.0 | 16 张表，含 SKU、场景、会话、订单明细 |
| AI 导购 | Python + LangChain / LangGraph | 独立进程，无状态，通过内部接口回访后端 |

## 业务链路

完整闭环，每一环都有对应实现：

| 环节 | 实现要点 |
|---|---|
| 商品浏览 | 分页 + 关键词 + 品类树 + 多维排序，前端请求带序号防竞态 |
| 商品详情 | 多 SKU 规格、库存、价格、场景标签，独立路由 `/p/:id` 可直接分享复现 |
| 加入购物车 | 同商品同 SKU 走 upsert 合并数量，支持勾选、改数量、全选、删除 |
| 下单结算 | `@Transactional` 多表写：扣库存 → 写订单 → 写明细 → 清购物车，任一步失败整体回滚 |
| 库存并发 | 条件 UPDATE 原子扣减 `WHERE id = ? AND stock >= n`，受影响行数为 0 即库存不足，不依赖悲观锁或分布式锁 |
| 订单取消 | 仅「待付款」可取消，取消后按明细逐条回补库存；用 `fromStatus` 条件更新保证幂等，重复点击只有第一次生效 |
| 鉴权 | JWT 签发与解析，`AuthWebFilter` 以 `HIGHEST_PRECEDENCE + 10` 优先级拦截，白名单仅放行登录、注册、健康检查 |

## 后端工程实践

- **全响应式**：`WebFlux` + `R2DBC` + `r2dbc-mysql`，Repository 返回 `Flux/Mono`，事务用 `@Transactional` 配合 `Mono` 组合，避免「响应式壳子里塞阻塞 JDBC」的常见伪响应式
- **扣库存串行化**：同单多 SKU 用 `concatMap` 串行扣减而非 `flatMap` 并行——并行扣同一商品的不同 SKU 有死锁风险，串行更稳且失败可精确定位到具体商品
- **统一响应与错误码**：`ApiResponse` 统一包装，`ErrorCode` 枚举集中管理，`GlobalExceptionHandler` 分类型处理业务异常、参数校验、数据访问异常（区分「连接不可用」与「内部错误」）
- **链路追踪**：`TraceIdFilter` 为每个请求生成 traceId 并回写响应头，前端可自带 traceId 串联，异常响应里也带 traceId，便于定位
- **服务间鉴权**：`/internal/*` 走独立 `InternalTokenFilter`（优先级高于用户鉴权），与用户 JWT 隔离，数据库权限不下放给 Agent 进程
- **空值绑定封装**：R2DBC 的 `bind(name, null)` 会直接抛错而非传 NULL，`SafeBind` 统一转为 `bindNull`，避免可空字段（traceId、sessionId）逐个写三元判断而漏判

## 前端工程实践

- **手写 SSE 解析**：不用原生 `EventSource`——它不支持 POST，也无法携带 `Authorization` 头。改用 `fetch` + `ReadableStream` 手动按空行切帧，兼容 `\n\n` 与 `\r\n\r\n`，再用 `TextDecoder` 增量解码
- **请求竞态控制**：`useProductQuery` 里用递增序号 + `AbortController`，旧请求返回时直接丢弃，切页/改筛选不会出现「后发先至」的错乱列表
- **状态机式加载态**：`idle / loading / success / empty / error` 五态显式建模，页面只按 `status` 渲染，配合骨架屏、空态、错误重试三个独立组件，而非散落的 `v-if`；翻页时保留旧数据只切状态，避免列表闪烁
- **路由承载生命周期**：浏览页与对话页用路由而非 `v-if` 切换，切走时组件卸载可真正 abort 在途请求，切回状态自然重置
- **类型贯通**：`types/product.ts`、`types/sse.ts` 与后端 DTO、SSE 事件契约一一对应，`vue-tsc` 全程类型检查

## AI 导购（叠加能力）

用户说「想给女朋友买个生日礼物，300 以内」，系统完成需求澄清 → 检索 → 推荐 → 解释理由，全程流式返回。

| 环节 | 做法 |
|---|---|
| 槽位判定 | 规则 + 词表抽取品类/预算/场景；必填缺失直接追问，不进模型也不检索，省掉一次完整调用 |
| 混合检索 | 先结构化过滤（上架/库存/价格/品类）拿候选，候选集内算余弦并做 min-max 归一化，再按语义 0.45 + 场景 0.30 + 评分销量 0.25 重排 |
| 编排 | LangGraph ReAct 循环，穿过上下文裁剪、工具重试、审计三层中间件 |
| 能力边界 | Agent 只持有 4 个**只读**工具，加购下单不向其开放，一律由用户界面确认后走正常业务接口 |

技术细节见 [Agent 层设计](docs/agent-design.md)。

## 架构

```
Vue3 (5173) ──HTTP/SSE──▶ Java (8080) ──HTTP/SSE──▶ Python Agent (8000)
                              ▲                            │
                              └────── 内部接口回访 ─────────┘
```

职责边界：Java 是唯一有状态层，承担鉴权、会话、商品、订单与全部写操作；Python 无状态，不碰数据库、不解析用户 JWT。

## 目录结构

```
ShopPilot/
├── pilot-web/        Vue3 前端（3 个视图、手写 SSE、请求竞态控制）
├── pilot-server/     Java 后端（55 个类，响应式全栈）
│   ├── catalog/      商品、品类、SKU
│   ├── trade/        购物车、订单、库存
│   ├── user/         注册登录
│   ├── security/     JWT、鉴权过滤器、内部令牌
│   ├── search/       混合检索与重排序
│   └── common/       统一响应、错误码、异常、traceId
├── pilot-agent/      Python Agent 服务（叠加能力）
│   ├── app/          编排、记忆、RAG、MCP、中间件
│   ├── knowledge/    导购知识库
│   └── scripts/      自检脚本
├── pilot-infra/      初始化 SQL（16 张表）
└── docs/
    ├── api-contract.md      三端接口契约（唯一事实来源）
    ├── database.md          表结构与设计取舍
    ├── agent-design.md      Agent 层设计
    └── project-handbook.md  项目手册
```

## 版本要求

| 层 | 组件 | 版本 |
|---|---|---|
| 前端 | Node | ≥ 20.19，推荐 22 LTS |
| 前端 | Vue / Vite | 3.5.x / 7.x |
| 后端 | JDK | 21 LTS |
| 后端 | Spring Boot | 3.5.x（WebFlux + R2DBC） |
| Agent | Python | 3.11 ~ 3.13 |
| Agent | LangChain / LangGraph | 1.x |
| 数据 | MySQL | 8.0+（向量存 JSON 列，应用层算余弦） |
| 数据 | Redis | 7.x（可选，不可用则降级进程内存） |

## 已知边界

- 前端当前用固定 `dev-token` 免登录联调，登录页未实现；后端注册登录与 JWT 签发已就绪.
- 商品管理后台、支付渠道、物流履约不在范围内，复用已有电商项目.
- MySQL 社区版不支持向量索引，检索采用「先过滤再算相似度」；表结构与 pgvector 版本保持同构，数据量上去后可平滑迁移.

## 文档

- [三端接口契约](docs/api-contract.md)
- [数据库设计](docs/database.md)
- [Agent 层设计与技术点说明](docs/agent-design.md)
- [项目手册](docs/project-handbook.md)
