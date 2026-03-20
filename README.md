# SuiFrontier Sentinel (SFS)

一个 EVE Frontier 的企业级 Web3 游戏资产自动化和分析平台。

SuiFrontier Sentinel 是一款专为 EVE Frontier 玩家设计的资产哨兵平台。它通过 Go 高性能索引器 监控 Sui 链上动态，利用 NestJS 微服务 处理复杂的资产估值建模，为指挥官提供实时、自动化的资产管理决策支持。

## 系统架构

- 前端 ：Next.js 14（App Router）+ Tailwind CSS + Radix UI
- **业务后端** ：NestJS (Node.js) + Prisma ORM + PostgreSQL
- **Data Engine**: Golang + GORM + Sui-Go-SDK (用于高并发链上监听)
- **通信方式** ：Redis（发布/订阅）和 gRPC
- **Web3 堆栈** ：@mysten/sui.js、@mysten/dapp-kit、SIWE（Sui 版）

## 内容规划

为了体现 EVE Frontier 的硬核科幻感，全站采用 **Deep Space Dark (深空黑)** 主题。

### 1. Landing Page (落地页)  1. 落地页（落地页）

- **Hero Section**: 动态背景（星云/网格），展示核心价值：*“监控、分析、自动化——掌握你的星际资产”*。
- **Stats Bar**: 实时滚动 Sui 链上 EVE 资产的总成交额与活跃玩家数。
- **Login**: 支持 Sui Wallet / OKX Wallet 一键签名登录。

### 2. Dashboard (主控制台) - **重点开发**

- **布局**: 左侧窄边导航，上方资产统计卡片，中间核心图表，右侧实时事件流。
- **资产快报 (Cards)**:
  - `Total Net Worth`: 实时计算所有 NFT 和代币的 SUI/USD 总值。
  - `Asset Distribution`: 饼图显示飞船、土地、资源的配比。
- **资产列表 (Table)**: 详细列出每一架飞船的等级、耐久度、当前市场估值及盈亏百分比。

### 3. Analytics & Markets (深度分析页)

- **价值曲线**: 使用 Recharts 绘制特定类型飞船（如：Frigate）在过去 7 天的价格波动。
- **链上记录**: 抓取 Go 引擎提供的原始交易记录，展示该资产的“前世今生”（铸造、转手、修理记录）。

### 4. Sentinel Automation (自动化哨兵配置)

- **策略编辑器**: 用户通过 UI 配置：`IF [Asset: Ship_A] Price < [Input: 10 SUI] THEN [Action: Browser Notification]`。
- **监控列表**: 管理所有正在运行的监听任务。



## 🚀 核心功能清单 (Features)

- [ ] **Web3 签名登录**: 基于 Sui 钱包的去中心化身份验证。
- [ ] **多维索引引擎 (Go)**: 毫秒级同步 Sui 链上 Move Event。
- [ ] **资产估值建模 (NestJS)**: 自动根据最近交易价对非同质化资产进行估值。
- [ ] **WebSocket 实时推送**: 资产变动或价格预警无需刷新页面即可感知。
- [ ] **企业级日志与监控**: 完整的后端异常捕获与任务队列管理。



**Career guide   职业指南**

## Career guide said

这是一个非常聪明的做法。在黑客松和企业级开发中，**README 驱动开发 (RDD)** 能帮你理清所有逻辑漏洞。

这份 `README.md` 不仅是项目的脸面，更是你的**开发路标**。我为你特别增加了 **UI/UX 布局规划**，确保 Next.js 前端开发时有据可依。

---

# **🛰️ SuiFrontier Sentinel (SFS)**

> **Enterprise-grade Web3 Game Asset Automation & Analytics Platform for EVE Frontier.**  
> **适用于 EVE Frontier 的企业级 Web3 游戏资产自动化和分析平台。**

SuiFrontier Sentinel 是一款专为 **EVE Frontier** 玩家设计的资产哨兵平台。它通过 **Go 高性能索引器** 监控 Sui 链上动态，利用 **NestJS 微服务** 处理复杂的资产估值建模，为指挥官提供实时、自动化的资产管理决策支持。

---

## **🏗️ 技术架构 (System Architecture)**  
**🏗️ 技术架构（系统架构）**

项目采用异构微服务架构，以应对 Web3 高频数据解析与复杂业务逻辑并存的挑战：

- **Frontend**: Next.js 14 (App Router) + Tailwind CSS + Radix UI  
**前端** ：Next.js 14（App Router）+ Tailwind CSS + Radix UI
- **Business Backend**: NestJS (Node.js) + Prisma ORM + PostgreSQL  
**业务后端** ：NestJS (Node.js) + Prisma ORM + PostgreSQL
- **Data Engine**: Golang + GORM + Sui-Go-SDK (用于高并发链上监听)
- **Communication**: Redis (Pub/Sub) & gRPC  
**通信方式** ：Redis（发布/订阅）和 gRPC
- **Web3 Stack**: @mysten/sui.js, @mysten/dapp-kit, SIWE (Sui版)  
**Web3 堆栈** ：@mysten/sui.js、@mysten/dapp-kit、SIWE（Sui 版）

---

## **📱 页面布局与内容规划 (UI/UX Blueprint)**

为了体现 EVE Frontier 的硬核科幻感，全站采用 **Deep Space Dark (深空黑)** 主题。

### **1. Landing Page (落地页)  1. 落地页（落地页）**

- **Hero Section**: 动态背景（星云/网格），展示核心价值：*“监控、分析、自动化——掌握你的星际资产”*。
- **Stats Bar**: 实时滚动 Sui 链上 EVE 资产的总成交额与活跃玩家数。
- **Login**: 支持 Sui Wallet / OKX Wallet 一键签名登录。

### **2. Dashboard (主控制台) - 重点开发**

- **布局**: 左侧窄边导航，上方资产统计卡片，中间核心图表，右侧实时事件流。
- **资产快报 (Cards)**:
  - `Total Net Worth`: 实时计算所有 NFT 和代币的 SUI/USD 总值。
  - `Asset Distribution`: 饼图显示飞船、土地、资源的配比。
- **资产列表 (Table)**: 详细列出每一架飞船的等级、耐久度、当前市场估值及盈亏百分比。

### **3. Analytics & Markets (深度分析页)**

- **价值曲线**: 使用 Recharts 绘制特定类型飞船（如：Frigate）在过去 7 天的价格波动。
- **链上记录**: 抓取 Go 引擎提供的原始交易记录，展示该资产的“前世今生”（铸造、转手、修理记录）。

### **4. Sentinel Automation (自动化哨兵配置)**

- **策略编辑器**: 用户通过 UI 配置：`IF [Asset: Ship_A] Price < [Input: 10 SUI] THEN [Action: Browser Notification]`。
- **监控列表**: 管理所有正在运行的监听任务。

---

## **🚀 核心功能清单 (Features)**

- [ ] **Web3 签名登录**: 基于 Sui 钱包的去中心化身份验证。
- [ ] **多维索引引擎 (Go)**: 毫秒级同步 Sui 链上 Move Event。
- [ ] **资产估值建模 (NestJS)**: 自动根据最近交易价对非同质化资产进行估值。
- [ ] **WebSocket 实时推送**: 资产变动或价格预警无需刷新页面即可感知。
- [ ] **企业级日志与监控**: 完整的后端异常捕获与任务队列管理。

---

## **🛠️ 本地开发指南 (Quick Start)**

### **环境依赖**

- Node.js v20+ / Go 1.21+
- PostgreSQL 15+ / Redis 7+
- Docker & Docker Compose  Docker 和 Docker Compose

### **启动步骤**

1. **基础环境**: `docker-compose up -d` (启动 DB 和 Redis)
2. **Go 引擎**: `cd services/indexer && go run main.go`  **Go 引擎** : `cd services/indexer && go run main.go`
3. **NestJS 后端**: `cd services/api && npm install && npm run start:dev`  
**NestJS 后端** : `cd services/api && npm install && npm run start:dev`
4. **Next.js 前端**: `cd apps/web && npm install && npm run dev`  
**Next.js 前端** ： `cd apps/web && npm install && npm run dev`

