# SuiFrontier Sentinel

## 项目定义

一个针对 EVE Frontier 游戏生态的、基于微服务架构的 Web3 资产自动化管理与数据分析平台。

## 一、技术架构

为了展示你对全栈和微服务的掌控力，系统采用异构微服务模式：

### 1. 整体架构图

- **前端 (Next.js 14)**：负责 SSR 渲染、钱包交互（`@mysten/dapp-kit`）及数据可视化。
- **业务后端 (NestJS)**：处理用户逻辑、鉴权 (JWT/SIWE)、资产聚合计算及 WebSocket 推送。
- **数据引擎 (Go)**：高性能 Sui 链上事件监听器 (Indexer) 与 EVE API 抓取器。
- **基础设施**：Redis (消息队列/缓存)、PostgreSQL (持久化存储)、gRPC (内部通信)。

### 2. 核心技术栈选择

- **前端** ：Next.js（应用程序路由）、TailwindCSS、Shadcn UI、Recharts/轻量级图表。
- **业务逻辑** ：NestJS、Prisma ORM（TypeScript 强类型支持）。
- **数据平面** ：Go (Gin/Echo)、GORM、Go-Sui-SDK。
- **Communication**: Redis Pub/Sub (异步解耦), gRPC (同步指令).

## 二、核心功能清单



### 1. 资产实时监控 (Data Indexing) - **Go 负责**

- **实时解析**：监听 Sui 链上 `Move Event`，实时提取 EVE 飞船 NFT 的交易、升级、损毁事件。
- **多维抓取**：并发对接 EVE Frontier 官方 REST API，同步游戏内非链上资源数据。
- **数据归一化**：将链上 Hex 数据转换为 NestJS 易读的 JSON 格式存入 DB。



### 2. 智能看板与盈亏分析(Analytics) - **NestJS + Next.js**

- **资产估值**：结合 DEX 价格数据，实时计算钱包内资产的总价值（ETH/SUI 计价）。
- **历史溯源**：展示资产变动时间线，分析每一笔交易的成本与当前溢价。
- **响应式 UI**：适配 EVE 风格的深色工业风界面，支持多钱包平滑切换。



### 3. 自动化策略与预警 (Automation) - **NestJS + Redis**

- **阈值提醒**：用户设置“飞船价格低于 X”或“资源储备低于 Y”时触发提醒。
- **实时推送**：通过 WebSocket 实现秒级浏览器弹窗通知。



## 三、数据库设计

### 作为全栈开发，Schema 设计是核心竞争力。


|                      |                                                                                                                          |                         |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------ | ----------------------- |
| **表名**               | **关键字段**                                                                                                                 | **说明**                  |
| **Users 用户**         | `id`, `address` (unique), `last_login` `id` 、 `address` （唯一）、 `last_login`                                               | 以太坊/Sui 地址作为唯一标识        |
| **Assets 资产**        | `id`, `owner_id`, `type` (NFT/Token), `metadata`, `status` `id` 、 `owner_id` 、 `type` （NFT/Token）、 `metadata` 、 `status` | 存储飞船、土地等详细属性            |
| **Market_Data 市场数据** | `asset_id`, `price_sui`, `timestamp` `asset_id` 、 `price_sui` 、 `timestamp`                                              | 由 Go 定时写入，供 NestJS 计算趋势 |
| **Alert_Rules 警报规则** | `user_id`, `condition_type`, `threshold`, `is_active` `user_id` 、 `condition_type` 、 `threshold` 、 `is_active`           | 用户定义的监控规则               |


