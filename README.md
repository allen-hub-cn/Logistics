# SaaS 国际货代管理系统 — 系统设计文档

> 版本：2.0
> 日期：2026-05-16
> 技术栈：Spring Boot 4.0.2 / Vue 3 + Element Plus / PostgreSQL / JDK 25 LTS+
> 业务定位：基于 SYSTRANS 国际货运代理业务体系的 SaaS 化产品

---

## 目录

1. [项目概述](#1-项目概述)
2. [系统架构设计](#2-系统架构设计)
3. [多租户与订阅设计](#3-多租户与订阅设计)
4. [功能模块设计](#4-功能模块设计)
5. [数据库设计](#5-数据库设计)
6. [API 接口设计](#6-api-接口设计)
7. [前端架构设计](#7-前端架构设计)
8. [安全设计](#8-安全设计)
9. [部署与运维方案](#9-部署与运维方案)
10. [技术选型明细](#10-技术选型明细)
11. [缓存策略设计](#11-缓存策略设计)

---

## 1. 项目概述

### 1.1 产品定位

面向国际货运代理（货代）企业的 SaaS 化业务管理平台，覆盖**海运、空运、陆运、多式联运**全业务类型，支持**出口（O）/进口（I）**双向作业、**整箱（FCL）/拼箱（LCL）**双模式。系统在沿用 SYSTRANS 业务管理体系的同时，采用**独立数据库（Database-per-Tenant）**多租户架构，确保租户间数据完全物理隔离。

### 1.2 核心目标

| 目标 | 说明 |
|------|------|
| 多租户隔离 | 每个货代企业租户拥有独立 PostgreSQL Database，数据物理隔离 |
| 业务全覆盖 | 覆盖订单、财务结算、客户、报表、系统设置全流程 |
| 灵活订阅 | 支持按用户数、订阅时长组合计费，支持升降级 |
| 开箱即用 | 租户订阅后自动初始化独立数据库与基础数据（港口、币种、费用项等） |
| 多角色协作 | 业务员、单证员、财务人员协同作业，按角色控制数据可见范围 |
| 多币种闭环 | 多币种应收/应付、自动汇率折算、账单—付款—往来账—核销—发票完整闭环 |

### 1.3 技术栈总览

| 层次 | 技术选型 | 版本 |
|------|----------|------|
| 前端框架 | Vue 3 + Composition API | 3.5+ |
| UI 组件库 | Element Plus | 2.9+ |
| 构建工具 | Vite | 6.x |
| 状态管理 | Pinia | 3.x |
| HTTP 客户端 | Axios | 1.x |
| 图表 | ECharts + vue-echarts | 5.x / 6.x |
| 后端框架 | Spring Boot | 4.0.2 |
| 安全框架 | Spring Security | 6.4+ |
| ORM | MyBatis-Plus | 3.5.9+ |
| 数据库 | PostgreSQL | 17+ |
| JDK | Oracle/OpenJDK | 25 LTS+ |
| 缓存 | Redis | 7.x |
| 消息队列 | RabbitMQ | 4.x |
| 对象存储 | MinIO | 最新 |

---

## 2. 系统架构设计

### 2.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────┐
│                          客户端层                                    │
│  ┌─────────────┐  ┌─────────────┐  ┌──────────────┐                │
│  │  PC Web端    │  │  移动H5端   │  │  开放API调用  │                │
│  │ Vue3+EP     │  │ Vue3+EP     │  │  REST API    │                │
│  └──────┬──────┘  └──────┬──────┘  └──────┬───────┘                │
│         └────────────────┼────────────────┘                         │
│                          │ HTTPS                                    │
├──────────────────────────┼──────────────────────────────────────────┤
│                        Nginx                                        │
│                   (反向代理 / SSL / 静态资源)                         │
├──────────────────────────┼──────────────────────────────────────────┤
│  ┌───────────────────────▼───────────────────────────────────────┐  │
│  │                    Spring Boot 应用层                          │  │
│  │                                                               │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────────────┐ │  │
│  │  │ 租户管理  │ │ 订阅管理  │ │ 用户认证  │ │ 动态数据源路由    │ │  │
│  │  │ 模块     │ │ 模块     │ │ 授权模块  │ │ (DataSource      │ │  │
│  │  │          │ │          │ │          │ │  Router)         │ │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────────────┘ │  │
│  │                                                               │  │
│  │  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐        │  │
│  │  │ 业务管理  │ │ 客户管理  │ │ 报表统计  │ │ 财务结算  │        │  │
│  │  │ 模块     │ │ (模块)   │ │  (模块)   │ │          │        │  │
│  │  └──────────┘ └──────────┘ └──────────┘ └──────────┘        │  │
│  │                                                               │  │
│  │  ┌──────────┐                                                 │  │
│  │  │ 系统设置  │                                                 │  │
│  │  │ 模块     │                                                  │  │
│  │  └──────────┘                                                 │  │
│  └───────────────────────────────────────────────────────────────┘  │
│                                                                     │
│  ┌────────────┐  ┌────────────┐  ┌─────────────────────────────┐   │
│  │   Redis    │  │ RabbitMQ   │  │       PostgreSQL 集群        │   │
│  │  缓存/会话  │  │  消息队列   │  │                             │   │
│  │            │  │            │  │  ┌────────┐ ┌────────┐      │   │
│  │            │  │            │  │  │主数据库 │ │租户DB-1│      │   │
│  │            │  │            │  │  │(平台库) │ │租户DB-2│      │   │
│  │            │  │            │  │  │        │ │租户DB-N│      │   │
│  │            │  │            │  │  └────────┘ └────────┘      │   │
│  └────────────┘  └────────────┘  └─────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────────┘
```

### 2.2 分层架构

```
┌─────────────────────────────────────────────┐
│              Controller 层                   │  接收请求、参数校验、路由
├─────────────────────────────────────────────┤
│              Service 层                      │  业务逻辑、事务控制
├─────────────────────────────────────────────┤
│              Mapper 层 (MyBatis-Plus)        │  数据访问、SQL映射
├─────────────────────────────────────────────┤
│              DataSource Router 层            │  动态数据源切换
├─────────────────────────────────────────────┤
│              PostgreSQL                      │  持久化存储
└─────────────────────────────────────────────┘
```

### 2.3 请求处理流程

```
客户端请求 → Nginx → Spring Boot
    │
    ▼
Spring Security Filter Chain
    │
    ├── JWT Token 解析 → 获取 userId + tenantId
    │
    ▼
TenantContextInterceptor (拦截器)
    │
    ├── 从 Token / Header 提取 tenantId
    ├── 设置 TenantContext (ThreadLocal)
    │
    ▼
DynamicDataSourceRouter
    │
    ├── 根据 TenantContext.tenantId 查找数据源映射
    ├── 切换到对应租户数据源
    │
    ▼
Controller → Service → Mapper → 租户数据库
    │
    ▼
响应返回 → 清理 TenantContext
```

---

## 3. 多租户与订阅设计

### 3.1 多租户架构选型

| 方案 | 优点 | 缺点 | 本项目选择 |
|------|------|------|-----------|
| 独立数据库 | 数据完全物理隔离、安全性高、可独立备份恢复 | 运维成本高、连接池管理复杂 | ✅ 选择 |
| 共享数据库独立Schema | 隔离性中等、运维成本适中 | 跨Schema查询复杂、迁移困难 | ❌ |
| 共享数据库共享表 | 成本最低、最简单 | 隔离性差、需每条SQL加租户条件 | ❌ |

**选择理由**：货代业务涉及客户商业机密、提单数据、费用结算等敏感信息，物理隔离是合规刚需。

### 3.2 订阅套餐定义

| 套餐代码 | 套餐名称 | 用户数上限 | 存储空间 | 月单价(元) | 年单价(元) |
|----------|----------|-----------|---------|-----------|-----------|
| STARTER | 启航版 | 5 | 5 GB | 299 | 2,990 |
| PROFESSIONAL | 专业版 | 20 | 20 GB | 799 | 7,990 |
| ENTERPRISE | 企业版 | 50 | 50 GB | 1,999 | 19,990 |
| ULTIMATE | 旗舰版 | 不限 | 200 GB | 4,999 | 49,990 |

### 3.3 订阅状态机

```
                    ┌──────────┐
                    │  TRIAL   │  试用中（7天免费试用）
                    └────┬─────┘
                         │ 付费订阅
                         ▼
                    ┌──────────┐
            ┌──────│  ACTIVE  │──────┐
            │      └────┬─────┘      │
            │ 到期未续费  │ 续费成功   │ 主动取消
            ▼           │            ▼
       ┌──────────┐    │       ┌──────────┐
       │ EXPIRED  │◄───┘       │CANCELLED │
       └────┬─────┘            └──────────┘
            │ 重新订阅
            ▼
       ┌──────────┐
       │  ACTIVE  │
       └──────────┘
```

### 3.4 租户数据库自动初始化流程

```
租户订阅支付成功
    │
    ▼
[RabbitMQ] 发布消息：tenant.created
    │
    ▼
[TenantInitConsumer] 消费消息
    │
    ├── 1. 创建 PostgreSQL Database
    │       CREATE DATABASE freight_{tenant_id} ENCODING 'UTF8';
    │
    ├── 2. 执行 Schema 初始化脚本（Flyway）
    │
    ├── 3. 插入租户基础数据
    │       - 默认角色（管理员、业务员、单证员、财务）
    │       - 港口（Port）、币种（Currency）、费用项（ChargeItem）
    │       - 包装种类、承运条款、付款方式
    │       - 公司信息、银行账号
    │       - 创建租户管理员账号
    │
    ├── 4. 注册动态数据源
    │
    ├── 5. 缓存租户信息至 Redis
    │
    └── 6. 发送欢迎邮件 / 站内通知
```

---

## 4. 功能模块设计

### 4.1 模块总览

```
┌─────────────────────────────────────────────────────────────────┐
│                  SaaS 国际货代管理系统                            │
├─────────────┬─────────────┬─────────────┬───────────────────────┤
│  平台管理域  │  核心业务域  │  辅助业务域  │     系统支撑域         │
├─────────────┼─────────────┼─────────────┼───────────────────────┤
│ 租户管理     │ 业务管理     │ 客户管理     │ 系统设置              │
│ 订阅管理     │ 财务结算     │ 报表统计     │ (用户/权限/基础数据)   │
│ 套餐管理     │             │             │                       │
│ 平台监控     │             │             │                       │
└─────────────┴─────────────┴─────────────┴───────────────────────┘
```

### 4.2 订单管理模块

面向国际货代订单全生命周期管理，覆盖海运/空运/陆运/多式联运。

| 子功能 | 描述 |
|--------|------|
| 浏览订单 | 分页列表，支持按订单号/客户/业务类型/进出口/状态/日期等条件筛选，数据范围受角色权限控制 |
| 新增/编辑订单 | 录入订单基本信息（客户、业务类型、进出口、船名航次、MBL/HBL、港口路线等）、货物信息、集装箱信息 |
| 提单管理 | 提单打印模板，支持提单信息查看与打印（PDF） |
| 订单委托 | 业务员可将订单委托给其他用户处理，支持取消委托 |
| 订单复制 | 基于已有订单快速创建新订单（需指定新 MBL 号） |
| 附件管理 | 上传/下载/预览/删除订单相关附件 |
| 状态流转 | 草稿（draft）→ 处理中（processing）→ 已放行（released）→ 已完成（completed，费用提交后自动完成）；任意非完成状态可取消（cancelled）|
| 订单统计 | 订单数量、利润、月度订单、客户货物统计 |

**订单状态机**：

```
                    ┌──────────┐
                    │  draft   │  草稿（新建订单默认状态）
                    └────┬─────┘
                         │ 提交
                         ▼
                    ┌──────────┐
            ┌──────│processing│──────┐
            │      └────┬─────┘      │
            │ 取消      │ 放行        │ 取消
            ▼           │            ▼
       ┌──────────┐    │       ┌──────────┐
       │cancelled │    │       │cancelled │
       └──────────┘    │       └──────────┘
                       ▼
                  ┌──────────┐
          ┌──────│ released  │──────┐
          │      └────┬─────┘      │
          │ 取消      │ 费用提交    │ 取消
          ▼           │            ▼
     ┌──────────┐    │       ┌──────────┐
     │cancelled │    │       │cancelled │
     └──────────┘    │       └──────────┘
                     ▼
                ┌──────────┐
                │completed │  已完成（费用提交后自动完成，不可取消）
                └──────────┘
```

**状态流转规则**：

| 当前状态 | 允许流转 | 触发条件 |
|----------|----------|----------|
| draft | processing | 业务员提交订单 |
| draft | cancelled | 业务员取消订单 |
| processing | released | 单证员确认放行 |
| processing | cancelled | 业务员取消订单 |
| released | completed | 费用提交到财务后自动完成 |
| released | cancelled | 业务员取消订单（需确认无已提交费用） |
| completed | — | 终态，不可回退 |
| cancelled | draft | 重新打开（可选，需业务审批） |

**订单港口路线**：POR（收货地）→ POL（装货港）→ 中转港 → POD（卸货港）→ FPOD（最终交货地）

**业务类型**：海运（sea）/ 空运（air）/ 陆运（land）/ 多式联运（multimodal）

**箱型支持**：

| 尺寸 | 类型 |
|------|------|
| 20尺 | GP（普通箱）、HQ（高箱）、RF（冷藏箱）、RH（冷藏高箱）、OT（开顶箱）、TK（罐箱）、FR（框架箱） |
| 40尺 | 同上 |
| 45尺 | 同上 |

**整箱/拼箱**：full（FCL 整箱）/ less（LCL 拼箱），在集装箱明细级别标记，支持同一订单混合整箱与拼箱；订单级别 `container_type` 为主模式标识（自动推断或手动指定）

### 4.3 财务结算模块

完全沿用 SYSTRANS 财务体系，支持多币种闭环：**费用录入 → 账单生成 → 付款申请 → 往来账 → 核销 → 发票**。

#### 4.3.1 费用录入与账单

| 子功能 | 描述 |
|--------|------|
| 费用项管理 | 按订单录入应收/应付费用项，支持多币种、自动汇率折算 |
| 费用汇总 | 自动计算订单应收合计、应付合计、利润 |
| 提交到财务 | 费用确认后提交，自动生成财务账单，订单状态变为已完成 |
| 账单记录 | 查看所有财务账单，支持退回编辑、更新银行账号 |
| 批量操作 | 批量创建费用项、启用/停用费用项 |
| 对账标记 | 费用项支持对账标记（reconciled），支持批量对账/取消对账 |

**汇率锁定规则**：

| 时机 | 行为 | 说明 |
|------|------|------|
| 费用录入时 | 自动获取实时汇率并写入 `exchange_rate` 字段 | 从 `base_exchange_rate` 取最新汇率，或由用户手动指定 |
| 费用保存时 | 锁定汇率，写入 `converted_amount` | `converted_amount = amount × exchange_rate`，保存后汇率不再随市场变动 |
| 费用提交后 | 汇率不可修改 | 费用提交到财务后，`exchange_rate` 和 `converted_amount` 均为只读 |
| 账单退回编辑 | 允许重新锁定汇率 | 退回后可修改费用项，此时可选择保留原汇率或刷新为最新汇率 |

**原则**：汇率在费用录入时锁定，确保财务数据的一致性和可追溯性；提交后不可修改，避免历史数据失真。

#### 4.3.2 往来账管理

| 子功能 | 描述 |
|--------|------|
| 往来账明细 | 记录每笔收支（收入/支出/转入/转出/结算/调整），关联银行账户和往来单位 |
| 凭证号自动生成 | LED + 年月 + 5位序号 |
| 往来账结算 | 标记应收应付的核销，支持部分结算和全额结算 |
| 往来单位余额 | 按客户汇总应收/应付余额 |

#### 4.3.3 核销管理

| 子功能 | 描述 |
|--------|------|
| 核销记录 | 创建应收/应付核销记录，关联费用项和往来单位（编号 WOF + 年月 + 5位序号） |
| 核销匹配 | 将往来账收支与核销记录进行匹配，支持批量匹配 |
| 核销凭证 | 全额核销后自动生成核销凭证号（HXV + 年月 + 5位序号） |
| 核销状态 | 待核销 → 部分核销 → 全额核销 |

#### 4.3.4 付款申请

| 子功能 | 描述 |
|--------|------|
| 创建申请 | 基于应付费用项创建付款申请（编号 PAY + 年月 + 5位序号），支持多费用项明细 |
| 审批流程 | 待审核 → 待付款（审批通过）/ 已驳回 → 已付款 |
| 付款信息 | 记录开户银行、银行账号、计划付款日期 |

#### 4.3.5 发票管理

| 子功能 | 描述 |
|--------|------|
| 发票录入 | 录入销项/进项发票（编号 INV + 年月 + 5位序号），关联费用项、订单、账单 |
| 发票类型 | 增值税专用发票、增值税普通发票、电子发票、其他 |
| 发票状态 | 草稿 → 已开票 → 已作废 / 已红冲 |
| 附件管理 | 上传/删除发票扫描件附件 |
| 未开票费用 | 查询尚未开票的费用项 |

#### 4.3.6 汇率管理

| 子功能 | 描述 |
|--------|------|
| 汇率维护 | 手动录入或通过第三方 API 更新汇率 |
| 汇率类型 | 中间价、买入价、卖出价、现钞买入价、现钞卖出价、即期汇率、远期汇率、平均汇率 |
| 汇率来源 | 央行、第三方 API、手动 |
| 历史记录 | 记录汇率变更历史，含变更原因 |
| 银行账号 | 维护开户行、币种、账号、户名、余额、状态（活跃/停用/冻结） |

### 4.4 客户管理模块

| 子功能 | 描述 |
|--------|------|
| 浏览客户 | 分页列表，支持按名称/类型/状态/业务员筛选 |
| 新增/编辑客户 | 录入客户基本信息（中文名、英文名、简称、税号、国家代码、业务员、操作员） |
| 客户类型 | 一个客户可同时拥有多种类型标签（PostgreSQL ArrayField） |
| 联系人管理 | 每个客户可维护多个联系人，支持设置主要联系人，记录姓名、电话、邮箱、职位 |
| 货物信息 | 按客户维度维护常发货物信息 |
| 状态管理 | 活跃（active）/ 停用（inactive）/ 暂停（suspended） |
| 公开/私有 | is_public 字段控制客户数据可见范围（详见下方说明） |

**客户可见性规则**：

| is_public | 可见范围 | 说明 |
|-----------|----------|------|
| true（公开客户） | 同一租户下所有用户可见 | 适用于船公司、航空公司、报关行等公共资源型客户，任何用户均可查看和引用 |
| false（私有客户） | 仅创建人、分配的业务员/操作员、管理员可见 | 适用于有商业保密需求的客户，防止跨业务员泄露客户资源 |

**与 DataScope 的交互**：DataScope 控制订单等业务数据的可见范围，`is_public` 控制客户主数据的可见范围，两者独立生效。查询客户列表时，SQL 层自动追加可见性过滤条件：

```sql
-- 客户列表查询的可见性过滤
WHERE (is_public = true
       OR created_by = #{currentUserId}
       OR salesperson_id = #{currentUserId}
       OR operator_id = #{currentUserId}
       OR EXISTS (SELECT 1 FROM sys_user_role ur JOIN sys_role r ON ur.role_id = r.role_id
                  WHERE ur.user_id = #{currentUserId} AND r.role_code = 'ADMIN'))
```

**客户类型列表**：

| 类型 | 说明 |
|------|------|
| customer | 普通客户 |
| shipper | 发货人 |
| shipping_company | 船务公司 |
| airline | 航空公司 |
| transport_company | 运输公司 |
| forwarder | 货代公司 |
| customs_broker | 报关行 |
| consignee | 收货人 |
| notify_party | 通知人 |

### 4.5 报表统计模块

| 报表 | 描述 |
|------|------|
| 订单仪表板 | 订单总数、在途订单、已完成订单、本月利润等 KPI 卡片 + 图表 |
| 订单数量统计 | 按业务类型/进出口/月份维度统计订单数 |
| 利润统计 | 按订单/客户/业务员维度的利润分析 |
| 月度订单统计 | 按月度趋势图展示订单量与收入 |
| 客户货物统计 | 按客户维度统计货量、件数、重量、体积 |
| 客户费用报表 | 按客户汇总费用，支持导出 Excel/PDF |
| 订单费用报表 | 按订单维度汇总费用 |
| 业务报表 | 业务综合报表，支持生成绩效奖金 |
| 财务对账 | 费用项对账标记，支持批量对账/取消对账，导出 Excel/PDF |
| 数据导出 | 所有报表支持 Excel（ExcelJS）/ PDF（jsPDF）导出 |

### 4.6 系统设置模块

#### 4.6.1 基础数据维护

| 数据类型 | 描述 |
|----------|------|
| 港口（Port） | 港口中英文名、代码、国家、城市、类型、状态 |
| 船舶（Vessel） | 船名、船东、运营商、船旗、呼号、IMO 号 |
| 费用项目（ChargeItem） | 费用中英文名、代码、默认币种 |
| 包装种类（PackageType） | 包装中英文名、代码 |
| 承运条款（CarrierTerm） | 条款代码、中英文名称 |
| 码头（BerthTerminal） | 码头名称、关联港口、位置 |
| 船代（ShippingAgent） | 船代名称、地址、联系人、电话、邮箱 |
| 付款方式（PaymentMethod） | 付款方式代码、名称 |
| 币种（Currency） | 币种代码、名称、符号、是否基准币、小数位、是否可交易 |
| 汇率（ExchangeRate） | 源/目标币种、汇率、类型、生效日期、来源 |
| 公司信息（CompanyInfo） | 公司中英文名、地址、电话、传真、税号 |
| 银行账号（BankAccount） | 开户行、币种、账号、户名、余额、状态 |
| 国家代码（CountryCode） | 国家中英文名、代码、代码类型 |

#### 4.6.2 用户与权限管理

| 子功能 | 描述 |
|--------|------|
| 用户管理 | 用户列表、创建/编辑/删除用户、分配角色和权限 |
| 角色管理 | 角色列表、创建/编辑/删除角色、分配权限 |
| 权限管理 | 按应用查看权限列表、分配对象级权限 |
| 菜单管理 | 树形菜单结构管理、角色-菜单权限分配 |
| 数据范围 | 按角色设置数据可见范围（全部 / 本人业务员 / 本人单证员 / 本人业务员或单证员 / 自定义） |
| 单证员业务员映射 | 配置单证员与业务员的对应关系 |
| 在线用户 | 查看当前在线用户列表（15分钟内活跃） |
| 登录日志 | 记录用户登录/登出行为，含 IP、UA、登录结果、失败原因 |
| 操作日志 | 记录所有写操作（增/改/删/审批/状态流转/导入导出），支持按模块、操作人、时间、关键词检索 |
| 日志详情 | 查看操作前后数据快照（JSONB before/after），定位变更内容 |
| 日志导出 | 按筛选条件导出 Excel，便于审计 |
| 日志清理 | 定时任务按租户保留策略归档/清理（默认保留 180 天，可配置） |

**操作日志覆盖范围**：

| 模块 | 关键审计动作 |
|------|--------------|
| 业务管理 | 订单创建/编辑/删除、状态流转、订单委托、订单复制、附件上传/删除、集装箱信息变更 |
| 财务结算 | 费用项增删改、费用提交、账单退回、付款申请审批、核销/取消核销、发票开具/作废/红冲、汇率维护 |
| 客户管理 | 客户增删改、状态变更、联系人变更、客户类型调整 |
| 系统设置 | 用户增删改、角色/权限分配、菜单权限调整、数据范围变更、基础数据维护 |
| 认证 | 登录成功/失败、登出、密码修改、Token 刷新、强制下线 |

#### 4.6.3 数据导入

支持租户从旧系统或 Excel 模板批量导入数据，适用于新租户初始化和历史数据迁移场景。

| 子功能 | 描述 |
|--------|------|
| 模板下载 | 按数据类型下载标准 Excel 导入模板（含字段说明、校验规则、示例数据） |
| 数据导入 | 上传 Excel 文件，异步解析并导入，支持以下数据类型 |
| 导入进度 | 通过 WebSocket / 轮询查看导入进度（总行数、成功数、失败数） |
| 导入结果 | 导入完成后生成结果报告，可下载失败明细（含行号、字段、错误原因） |
| 回滚机制 | 导入失败超过阈值（默认 30%）时自动回滚本次全部导入数据 |

**支持导入的数据类型**：

| 数据类型 | 模板 Sheet | 必填字段 | 说明 |
|----------|-----------|----------|------|
| 港口 | Port | code, name, name_en, country | 支持增量导入，已存在的按 code 更新 |
| 客户 | Customer | name, customer_type, salesperson_id | 联系人信息在子 Sheet 中 |
| 客户联系人 | Contact | customer_name, name, tel | 关联客户通过 name 匹配 |
| 费用项目 | ChargeItem | code, name, default_currency_id | 支持增量导入 |
| 币种 | Currency | code, name, symbol | 支持增量导入 |
| 历史订单 | Order | order_number, customer_name, business_type, import_export | 仅导入基础信息，不含费用和集装箱明细 |

**导入流程**：

```
下载模板 → 填写数据 → 上传 Excel
    │
    ▼
[RabbitMQ] 发布消息：data.import
    │
    ▼
[DataImportConsumer] 异步消费
    │
    ├── 1. 解析 Excel（EasyExcel），逐行校验
    │       - 必填字段检查
    │       - 数据类型校验（日期格式、数字范围、枚举值）
    │       - FK 关联校验（客户名是否存在、业务员是否存在）
    │       - 唯一性校验（code/order_number 不重复）
    │
    ├── 2. 写入数据库（批量 INSERT，每 500 行一批）
    │
    ├── 3. 生成导入结果记录
    │       - 总行数、成功数、失败数
    │       - 失败明细（行号 + 字段 + 错误原因）
    │       - 失败率超过 30% → 事务回滚
    │
    └── 4. 通知用户导入完成（站内通知 + 结果报告下载链接）
```

**导入限制**：
- 单次导入最大 10,000 行
- 文件大小不超过 20MB
- 同一数据类型并发导入互斥（防止重复写入）
- 导入操作记录到操作日志（action: import）

### 4.7 通知模块

系统级通知服务，支持站内信和邮件两种渠道，覆盖业务关键节点的自动通知和人工发送通知。

#### 4.7.1 通知功能

| 子功能 | 描述 |
|--------|------|
| 站内信列表 | 分页查看当前用户的通知列表，支持按已读/未读、类型筛选 |
| 标记已读 | 单条标记已读 / 全部标记已读 |
| 通知详情 | 查看通知内容，关联业务对象（如订单、账单）可点击跳转 |
| 通知偏好 | 用户可配置各通知类型的通知渠道（站内信/邮件/关闭） |
| 未读计数 | 顶部导航栏显示未读通知数量（WebSocket 推送实时更新） |
| 管理员发送 | 管理员可向指定用户/角色/全员发送通知 |

#### 4.7.2 自动通知场景

| 场景 | 通知对象 | 通知渠道 | 说明 |
|------|----------|----------|------|
| 订单委托 | 被委托单证员 | 站内信 | 订单被委托时自动通知 |
| 订单状态变更 | 订单业务员/单证员 | 站内信 | 状态流转时通知相关人员 |
| 费用提交到财务 | 财务角色用户 | 站内信 + 邮件 | 新账单待处理通知 |
| 付款申请审批 | 审批人 | 站内信 + 邮件 | 待审批付款申请通知 |
| 付款审批结果 | 申请人 | 站内信 | 审批通过/驳回通知 |
| 订阅即将到期 | 租户管理员 | 站内信 + 邮件 | 到期前 7/3/1 天提醒 |
| 数据导入完成 | 导入发起人 | 站内信 | 导入结果摘要 + 报告链接 |
| 系统公告 | 全员 | 站内信 | 管理员发布的系统公告 |

#### 4.7.3 通知模板

| 模板代码 | 标题模板 | 内容模板 |
|----------|----------|----------|
| ORDER_DELEGATED | 订单委托通知 | 订单 {orderNumber} 已由 {delegatedByName} 委托给您处理 |
| ORDER_STATUS_CHANGED | 订单状态变更 | 订单 {orderNumber} 状态已变更为 {statusName} |
| FEE_SUBMITTED | 新账单待处理 | 订单 {orderNumber} 的费用已提交，请及时处理 |
| PAYMENT_PENDING_APPROVAL | 付款申请待审批 | 付款申请 {applicationNumber} 待您审批，金额 {amount} {currency} |
| PAYMENT_APPROVED | 付款申请已通过 | 付款申请 {applicationNumber} 已审批通过 |
| PAYMENT_REJECTED | 付款申请已驳回 | 付款申请 {applicationNumber} 已驳回，原因：{rejectReason} |
| SUBSCRIPTION_EXPIRING | 订阅即将到期 | 您的订阅将于 {expiredAt} 到期，请及时续费 |
| IMPORT_COMPLETED | 数据导入完成 | {dataType} 导入完成：成功 {successCount} 条，失败 {failCount} 条 |
| SYSTEM_ANNOUNCEMENT | 系统公告 | {content} |

---

## 5. 数据库设计

### 5.1 数据库分布策略

```
PostgreSQL 实例
├── freight_master            ← 平台主库（全局唯一）
│   ├── sys_tenant            ← 租户信息
│   ├── sys_subscription      ← 订阅记录
│   ├── sys_plan              ← 套餐定义
│   ├── sys_platform_user     ← 平台管理员
│   ├── sys_payment           ← 支付记录
│   └── sys_datasource_config ← 租户数据源配置
│
├── freight_T001              ← 租户1独立数据库
│   ├── 业务表（biz_*）         ← 订单、费用、账单、往来账等
│   ├── 基础数据表（base_*）    ← 港口、船舶、币种、费用项等
│   ├── 客户表（cust_*）       ← 客户、联系人
│   └── 系统表（sys_*）        ← 用户、角色、权限、菜单、日志
│
├── freight_T002              ← 租户2独立数据库（结构同上）
└── freight_TN                ← 租户N独立数据库（结构同上）
```

### 5.2 平台主库表（与原 SaaS 设计一致）

| 表名 | 说明 |
|------|------|
| sys_tenant | 租户表（含 db_name/db_host/contact 等） |
| sys_plan | 套餐表（STARTER/PROFESSIONAL/ENTERPRISE/ULTIMATE） |
| sys_subscription | 订阅记录表（user_limit/billing_cycle/status/expired_at） |
| sys_payment | 支付记录表 |
| sys_datasource_config | 数据源配置表（db_url/加密密码/连接池配置） |
| sys_platform_user | 平台管理员账号 |

### 5.3 租户库核心业务表

#### 5.3.1 biz_order（订单表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| order_id | VARCHAR(32) | PK | 订单ID |
| order_number | VARCHAR(100) | UNIQUE NOT NULL | 订单号，唯一 |
| customer_id | VARCHAR(32) | NOT NULL | 客户 FK |
| business_type | VARCHAR(20) | NOT NULL | 业务类型：sea/air/land/multimodal |
| import_export | CHAR(1) | NOT NULL | 进出口：O/I |
| salesperson_id | VARCHAR(32) | NOT NULL | 业务员 FK → sys_user |
| documentary_staff_id | VARCHAR(32) | | 单证员 FK → sys_user（委托后填写） |
| status | VARCHAR(20) | NOT NULL DEFAULT 'draft' | 状态：draft/processing/released/completed/cancelled |
| vessel_id | VARCHAR(32) | | 船舶 FK |
| voyage | VARCHAR(50) | | 航次 |
| mbl_number | VARCHAR(100) | | 主提单号（不加 UNIQUE 约束；不同船公司可能重号，应用层按 vessel_id + mbl_number 组合校验唯一性） |
| hbl_number | VARCHAR(100) | | 分提单号 |
| container_type | VARCHAR(10) | | 整箱/拼箱主模式：full/less（仅作订单级标识，实际以集装箱表为准；为空时自动根据集装箱明细推断） |
| danger_label | VARCHAR(10) | DEFAULT 'no' | 危险品标识：yes/no |
| por_port_id | VARCHAR(32) | | 收货地 FK |
| pol_port_id | VARCHAR(32) | | 装货港 FK |
| transshipment_port_id | VARCHAR(32) | | 中转港 FK |
| pod_port_id | VARCHAR(32) | | 卸货港 FK |
| fpod_port_id | VARCHAR(32) | | 最终交货地 FK |
| shipper_id | VARCHAR(32) | | 发货人 FK → cust_customer |
| consignee_id | VARCHAR(32) | | 收货人 FK → cust_customer |
| notify_party_id | VARCHAR(32) | | 通知人 FK → cust_customer |
| shipping_agent_id | VARCHAR(32) | | 船代 FK |
| payment_method_id | VARCHAR(32) | | 付款方式 FK |
| eta | TIMESTAMP | | 预计到港 |
| etd | TIMESTAMP | | 预计离港 |
| delegated_by | VARCHAR(32) | | 委托人（订单委托来源用户） |
| delegated_at | TIMESTAMP | | 委托时间 |
| remark | TEXT | | 备注 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.3.2 biz_order_container（订单集装箱表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| container_id | VARCHAR(32) | PK | 集装箱ID |
| order_id | VARCHAR(32) | NOT NULL | FK → biz_order |
| container_no | VARCHAR(20) | | 箱号（建议加 UNIQUE 约束，但同一箱号可能跨订单复用） |
| seal_no | VARCHAR(30) | | 铅封号 |
| container_type | VARCHAR(10) | NOT NULL | 整箱/拼箱：full/less（每箱独立标记，支持同一订单混合整箱与拼箱） |
| size | VARCHAR(10) | NOT NULL | 尺寸：20/40/45 |
| type | VARCHAR(10) | NOT NULL | 类型：GP/HQ/RF/RH/OT/TK/FR |
| gross_weight | DECIMAL(12,2) | | 毛重(kg) |
| volume | DECIMAL(10,3) | | 体积(m³) |
| package_count | INTEGER | | 件数 |
| package_type_id | VARCHAR(32) | | 包装种类 FK |
| cargo_description | TEXT | | 货物描述 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

#### 5.3.3 biz_order_attachment（订单附件表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| attachment_id | VARCHAR(32) | PK | 附件ID |
| order_id | VARCHAR(32) | NOT NULL | FK |
| file_name | VARCHAR(200) | NOT NULL | 文件名 |
| file_path | VARCHAR(500) | NOT NULL | MinIO 对象路径 |
| file_size | BIGINT | NOT NULL | 大小(byte) |
| content_type | VARCHAR(100) | | MIME 类型（image/jpeg, application/pdf 等） |
| uploaded_by | VARCHAR(32) | NOT NULL | 上传人 |
| uploaded_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 上传时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.3.4 cust_customer（客户表）

| 字段 | 类型 | 说明 |
|------|------|------|
| customer_id | VARCHAR(32) | PK |
| customer_type | TEXT[] | 客户类型数组（ArrayField，可多选） |
| name | VARCHAR(255) | 中文名 |
| name_en | VARCHAR(255) | 英文名 |
| short_name | VARCHAR(100) | 简称 |
| tax_number | VARCHAR(50) | 税号 |
| salesperson_id | VARCHAR(32) | 业务员 FK |
| operator_id | VARCHAR(32) | 操作员 FK |
| country_code_id | VARCHAR(32) | 国家代码 FK |
| status | VARCHAR(20) | active/inactive/suspended |
| is_public | BOOLEAN | | 是否公开客户（true=同一租户下所有用户可见；false=仅创建人/业务员/操作员/管理员可见） |
| address | VARCHAR(500) | | 地址 |
| tel | VARCHAR(30) | | 电话 |
| email | VARCHAR(100) | | 邮箱 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.5 cust_contact（联系人表）

| 字段 | 类型 | 说明 |
|------|------|------|
| contact_id | VARCHAR(32) | PK |
| customer_id | VARCHAR(32) | FK → cust_customer |
| name | VARCHAR(50) | 姓名 |
| tel | VARCHAR(30) | 电话 |
| phone | VARCHAR(30) | 手机 |
| email | VARCHAR(100) | 邮箱 |
| position | VARCHAR(50) | 职位 |
| is_primary | BOOLEAN | | 是否主要联系人 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.6 biz_order_fee_item（费用项表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| fee_item_id | VARCHAR(32) | PK | 费用项ID |
| order_id | VARCHAR(32) | NOT NULL | FK → biz_order |
| fee_type | VARCHAR(20) | NOT NULL | receivable（应收）/ payable（应付） |
| charge_item_id | VARCHAR(32) | | 费用项目 FK → base_charge_item |
| category | VARCHAR(100) | | 费用类别（冗余自 charge_item，便于直接查询） |
| amount | DECIMAL(15,2) | NOT NULL | 金额 |
| currency_id | VARCHAR(32) | NOT NULL | 币种 FK |
| exchange_rate | DECIMAL(15,6) | NOT NULL | 汇率（费用录入时锁定，保存后不再随市场变动；提交后不可修改） |
| converted_amount | DECIMAL(15,2) | NOT NULL | 折算金额（amount × exchange_rate，自动计算） |
| quantity | INTEGER | DEFAULT 1 | 数量 |
| unit_price | DECIMAL(15,2) | | 单价（= amount / quantity，可空表示整笔费用） |
| billing_unit | VARCHAR(50) | | 计费单位：per_container/per_ton/per_cbm/lump_sum |
| receivable_unit_id | VARCHAR(32) | | 应收单位 FK → cust_customer |
| payable_unit_id | VARCHAR(32) | | 应付单位 FK → cust_customer |
| reconciled | BOOLEAN | DEFAULT FALSE | 是否已对账 |
| locked | BOOLEAN | DEFAULT FALSE | 是否锁定（提交后锁定不可编辑） |
| status | VARCHAR(20) | NOT NULL DEFAULT 'draft' | 状态：draft/saved/submitted |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.7 biz_order_fee_summary（费用汇总表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| summary_id | VARCHAR(32) | PK | 汇总ID |
| order_id | VARCHAR(32) | UNIQUE NOT NULL | FK（1:1 关联订单） |
| receivable_total | DECIMAL(15,2) | DEFAULT 0 | 应收合计（折算后） |
| payable_total | DECIMAL(15,2) | DEFAULT 0 | 应付合计（折算后） |
| profit | DECIMAL(15,2) | DEFAULT 0 | 利润（receivable - payable） |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| submitted_by | VARCHAR(32) | | 提交人 |
| submitted_at | TIMESTAMP | | 提交时间（NULL=未提交） |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.3.8 biz_finance_bill（财务账单表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| bill_id | VARCHAR(32) | PK | 账单ID |
| bill_number | VARCHAR(50) | UNIQUE NOT NULL | 账单编号，唯一 |
| order_id | VARCHAR(32) | UNIQUE NOT NULL | FK（1:1 关联订单） |
| order_fee_summary_id | VARCHAR(32) | UNIQUE NOT NULL | FK 1:1 |
| receivable_total | DECIMAL(15,2) | NOT NULL | 应收合计 |
| payable_total | DECIMAL(15,2) | NOT NULL | 应付合计 |
| profit | DECIMAL(15,2) | NOT NULL | 利润 |
| company_info_id | VARCHAR(32) | NOT NULL | 公司信息 FK |
| returned_reason | TEXT | | 退回原因（退回编辑时填写） |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | 状态：pending/processing/paid/cancelled |
| paid_at | TIMESTAMP | | 付款完成时间 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.8.1 biz_bill_bank_account（账单-银行账号关联表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | 关联ID |
| bill_id | VARCHAR(32) | NOT NULL | 账单 FK → biz_finance_bill |
| bank_account_id | VARCHAR(32) | NOT NULL | 银行账号 FK → base_bank_account |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

#### 5.3.9 biz_ledger_entry（往来账明细表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| entry_id | VARCHAR(32) | PK | 明细ID |
| entry_number | VARCHAR(50) | UNIQUE NOT NULL | 凭证号（LED + YYMM + 5位序号） |
| entry_type | VARCHAR(20) | NOT NULL | income/expense/transfer_in/transfer_out/settlement/adjustment |
| account_id | VARCHAR(32) | NOT NULL | 银行账户 FK |
| counterparty_id | VARCHAR(32) | NOT NULL | 往来单位 FK → cust_customer |
| amount | DECIMAL(15,2) | NOT NULL | 金额 |
| currency_id | VARCHAR(32) | NOT NULL | 币种 FK |
| exchange_rate | DECIMAL(15,6) | NOT NULL | 汇率 |
| converted_amount | DECIMAL(15,2) | NOT NULL | 折算金额 |
| balance_after | DECIMAL(15,2) | | 变动后余额（在事务内严格维护：写入时 SUM 计算当前余额并写入，与 SUM 查询结果一致；用于快速展示，无需每次聚合查询） |
| entry_date | DATE | NOT NULL | 入账日期 |
| order_id | VARCHAR(32) | | 关联订单 FK（可选） |
| finance_bill_id | VARCHAR(32) | | 关联账单 FK（可选） |
| write_off_id | VARCHAR(32) | | 关联核销记录 FK（结算时填写） |
| reference_no | VARCHAR(100) | | 外部参考号（银行流水号等） |
| remark | TEXT | | 备注 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | pending/confirmed/cancelled |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| confirmed_by | VARCHAR(32) | | 确认人 |
| confirmed_at | TIMESTAMP | | 确认时间 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.10 biz_invoice（发票表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| invoice_id | VARCHAR(32) | PK | 发票ID |
| invoice_number | VARCHAR(50) | UNIQUE NOT NULL | 发票代码（INV + YYMM + 5位序号） |
| invoice_code | VARCHAR(50) | | 发票号码 |
| direction | VARCHAR(20) | NOT NULL | output（销项）/ input（进项） |
| invoice_type | VARCHAR(20) | NOT NULL | special/general/electronic/other |
| status | VARCHAR(20) | NOT NULL DEFAULT 'draft' | draft/issued/cancelled/red_flushed |
| counterparty_id | VARCHAR(32) | NOT NULL | 往来单位 FK |
| order_id | VARCHAR(32) | | 关联订单 FK |
| amount | DECIMAL(15,2) | NOT NULL | 含税价 |
| tax_rate | DECIMAL(5,2) | NOT NULL | 税率(%) |
| tax_amount | DECIMAL(15,2) | NOT NULL | 税额（= amount × tax_rate / (1 + tax_rate)） |
| net_amount | DECIMAL(15,2) | | 不含税金额（= amount - tax_amount） |
| currency_id | VARCHAR(32) | NOT NULL | 币种 FK |
| exchange_rate | DECIMAL(15,6) | | 汇率 |
| red_flush_invoice_id | VARCHAR(32) | | 红冲原发票 FK → self |
| issued_date | DATE | | 开票日期 |
| remark | TEXT | | 备注 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.11 biz_payment_application（付款申请表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| application_id | VARCHAR(32) | PK | 申请ID |
| application_number | VARCHAR(50) | UNIQUE NOT NULL | 申请编号（PAY + YYMM + 5位序号） |
| order_id | VARCHAR(32) | NOT NULL | FK |
| finance_bill_id | VARCHAR(32) | NOT NULL | FK |
| payable_unit_id | VARCHAR(32) | NOT NULL | 付款对象 FK |
| amount | DECIMAL(15,2) | NOT NULL | 申请金额 |
| currency_id | VARCHAR(32) | NOT NULL | 币种 FK |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | pending/approved/rejected/paid/cancelled |
| applied_by | VARCHAR(32) | NOT NULL | 申请人 |
| applied_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 申请时间 |
| approved_by | VARCHAR(32) | | 审批人 |
| approved_at | TIMESTAMP | | 审批时间 |
| reject_reason | TEXT | | 驳回原因 |
| planned_pay_date | DATE | | 计划付款日期 |
| actual_pay_date | DATE | | 实际付款日期 |
| payment_remark | TEXT | | 付款备注 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.12 biz_fee_writeoff（核销记录表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| write_off_id | VARCHAR(32) | PK | 核销ID |
| write_off_number | VARCHAR(50) | UNIQUE NOT NULL | 核销编号（WOF + YYMM + 5位序号） |
| fee_type | VARCHAR(20) | NOT NULL | receivable/payable |
| counterparty_id | VARCHAR(32) | NOT NULL | 往来单位 FK |
| currency_id | VARCHAR(32) | NOT NULL | 币种 FK |
| total_amount | DECIMAL(15,2) | NOT NULL | 核销总金额 |
| written_off_amount | DECIMAL(15,2) | NOT NULL DEFAULT 0 | 已核销金额 |
| remaining_amount | DECIMAL(15,2) | NOT NULL | 未核销金额（= total - written_off） |
| voucher_number | VARCHAR(50) | UNIQUE | 核销凭证号（HXV + YYMM + 5位序号，全额核销后生成） |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | pending/partial/full/cancelled |
| remark | TEXT | | 备注 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 最后修改人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.13 biz_writeoff_fee_item（核销-费用项关联表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | 关联ID |
| write_off_id | VARCHAR(32) | NOT NULL | 核销记录 FK → biz_fee_writeoff |
| fee_item_id | VARCHAR(32) | NOT NULL | 费用项 FK → biz_order_fee_item |
| write_off_amount | DECIMAL(15,2) | NOT NULL | 本次核销金额 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

#### 5.3.14 biz_payment_application_detail（付款申请明细表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| detail_id | VARCHAR(32) | PK | 明细ID |
| application_id | VARCHAR(32) | NOT NULL | 付款申请 FK → biz_payment_application |
| fee_item_id | VARCHAR(32) | NOT NULL | 费用项 FK → biz_order_fee_item |
| amount | DECIMAL(15,2) | NOT NULL | 明细金额 |
| remark | TEXT | | 备注 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

#### 5.3.15 biz_invoice_fee_item（发票-费用项关联表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | 关联ID |
| invoice_id | VARCHAR(32) | NOT NULL | 发票 FK → biz_invoice |
| fee_item_id | VARCHAR(32) | NOT NULL | 费用项 FK → biz_order_fee_item |
| amount | DECIMAL(15,2) | NOT NULL | 关联金额 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

#### 5.3.16 biz_invoice_attachment（发票附件表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| attachment_id | VARCHAR(32) | PK | 附件ID |
| invoice_id | VARCHAR(32) | NOT NULL | 发票 FK → biz_invoice |
| file_name | VARCHAR(200) | NOT NULL | 文件名 |
| file_path | VARCHAR(500) | NOT NULL | MinIO 对象路径 |
| file_size | BIGINT | NOT NULL | 大小(byte) |
| content_type | VARCHAR(100) | | MIME 类型 |
| uploaded_by | VARCHAR(32) | NOT NULL | 上传人 |
| uploaded_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 上传时间 |

#### 5.3.17 biz_settlement（往来账结算表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| settlement_id | VARCHAR(32) | PK | 结算ID |
| settlement_number | VARCHAR(50) | UNIQUE NOT NULL | 结算编号（STL + YYMM + 5位序号） |
| settlement_type | VARCHAR(20) | NOT NULL | receivable/payable |
| counterparty_id | VARCHAR(32) | NOT NULL | 往来单位 FK → cust_customer |
| account_id | VARCHAR(32) | NOT NULL | 银行账户 FK → base_bank_account |
| amount | DECIMAL(15,2) | NOT NULL | 结算金额 |
| currency_id | VARCHAR(32) | NOT NULL | 币种 FK |
| exchange_rate | DECIMAL(15,6) | NOT NULL | 汇率 |
| converted_amount | DECIMAL(15,2) | NOT NULL | 折算金额 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'pending' | pending/confirmed/cancelled |
| remark | TEXT | | 备注 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| confirmed_by | VARCHAR(32) | | 确认人 |
| confirmed_at | TIMESTAMP | | 确认时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |
| version | INTEGER | NOT NULL DEFAULT 1 | 乐观锁版本号 |

#### 5.3.18 sys_notification（站内通知表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| notification_id | VARCHAR(32) | PK | 通知ID |
| template_code | VARCHAR(50) | NOT NULL | 通知模板代码 FK → sys_notification_template |
| recipient_id | VARCHAR(32) | NOT NULL | 接收人 FK → sys_user |
| title | VARCHAR(200) | NOT NULL | 通知标题（模板渲染后） |
| content | TEXT | NOT NULL | 通知内容（模板渲染后） |
| business_type | VARCHAR(50) | | 关联业务对象类型（Order/FinanceBill/PaymentApplication 等） |
| business_id | VARCHAR(64) | | 关联业务对象ID |
| business_no | VARCHAR(100) | | 关联业务对象编号 |
| channel | VARCHAR(20) | NOT NULL DEFAULT 'in_app' | 通知渠道：in_app/email |
| is_read | BOOLEAN | NOT NULL DEFAULT FALSE | 是否已读 |
| read_at | TIMESTAMP | | 已读时间 |
| email_sent | BOOLEAN | DEFAULT FALSE | 邮件是否已发送 |
| email_sent_at | TIMESTAMP | | 邮件发送时间 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

#### 5.3.19 sys_notification_template（通知模板表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| template_id | VARCHAR(32) | PK | 模板ID |
| template_code | VARCHAR(50) | UNIQUE NOT NULL | 模板代码（如 ORDER_DELEGATED） |
| template_name | VARCHAR(100) | NOT NULL | 模板名称 |
| title_template | VARCHAR(200) | NOT NULL | 标题模板（支持 {variable} 占位符） |
| content_template | TEXT | NOT NULL | 内容模板（支持 {variable} 占位符） |
| default_channels | VARCHAR(50) | NOT NULL DEFAULT 'in_app' | 默认通知渠道（逗号分隔：in_app,email） |
| enabled | BOOLEAN | NOT NULL DEFAULT TRUE | 是否启用 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.3.20 sys_notification_preference（通知偏好表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| user_id | VARCHAR(32) | NOT NULL | 用户 FK → sys_user |
| template_code | VARCHAR(50) | NOT NULL | 模板代码 FK → sys_notification_template |
| channels | VARCHAR(50) | NOT NULL | 用户选择的通知渠道（逗号分隔：in_app,email；空字符串表示关闭） |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

### 5.4 租户库基础数据表

| 表名 | 关键字段 |
|------|----------|
| base_port | name, name_en, code, country, city, type, status |
| base_vessel | name, owner, operator, flag, call_sign, imo_number |
| base_charge_item | name, name_en, code, default_currency_id |
| base_package_type | name, name_en, code |
| base_carrier_term | code, name, name_en |
| base_berth_terminal | name, name_en, code, port_id |
| base_shipping_agent | name, name_en, code, contact_person, contact_phone, address |
| base_payment_method | code, name, name_en |
| base_currency | code, name, symbol, is_base, decimal_places, is_trading_allowed |
| base_exchange_rate | from_currency_id, to_currency_id, rate, rate_type, effective_date, source |
| base_company_info | name, name_en, address, phone, fax, tax_number |
| base_bank_account | company_info_id, bank_name, currency_id, account_number, balance, status |
| base_country_code | name, name_en, code, code_type, is_active |

### 5.5 租户库系统表

| 表名 | 说明 |
|------|------|
| sys_user | 租户用户 |
| sys_role | 角色 |
| sys_user_role | 用户角色关联 |
| sys_permission | 权限 |
| sys_role_permission | 角色权限关联 |
| sys_menu | 树形菜单 |
| sys_role_menu_permission | 角色菜单权限 |
| sys_data_scope | 数据范围（all / self_salesperson / self_documentary / self_salesperson_or_documentary / custom） |
| sys_documentary_salesperson_mapping | 单证员-业务员映射 |
| sys_user_activity | 用户活动（在线状态判定） |
| sys_login_log | 登录日志（详见 5.5.1） |
| sys_operation_log | 操作日志（详见 5.5.2） |

#### 5.5.0 系统核心表字段定义

**sys_user（用户表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| user_id | VARCHAR(32) | PK | 用户ID |
| username | VARCHAR(50) | UNIQUE NOT NULL | 用户名 |
| password | VARCHAR(200) | NOT NULL | 密码（BCrypt 加密） |
| real_name | VARCHAR(50) | | 真实姓名 |
| email | VARCHAR(100) | | 邮箱 |
| phone | VARCHAR(30) | | 手机号 |
| avatar | VARCHAR(500) | | 头像URL |
| status | VARCHAR(20) | NOT NULL DEFAULT 'active' | active/disabled/locked |
| last_login_at | TIMESTAMP | | 最后登录时间 |
| last_login_ip | VARCHAR(50) | | 最后登录IP |
| password_changed_at | TIMESTAMP | | 密码最后修改时间 |
| locked_until | TIMESTAMP | | 锁定截止时间（登录失败锁定） |
| failed_login_count | INTEGER | DEFAULT 0 | 连续登录失败次数 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |
| deleted_at | TIMESTAMP | | 软删除时间（NULL=未删除） |

**sys_role（角色表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| role_id | VARCHAR(32) | PK | 角色ID |
| role_code | VARCHAR(50) | UNIQUE NOT NULL | 角色编码（如 ADMIN/SALESPERSON/DOCUMENTARY/FINANCE） |
| role_name | VARCHAR(100) | NOT NULL | 角色名称 |
| description | VARCHAR(200) | | 角色描述 |
| sort_order | INTEGER | DEFAULT 0 | 排序 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'active' | active/disabled |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

**sys_permission（权限表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| permission_id | VARCHAR(32) | PK | 权限ID |
| permission_code | VARCHAR(100) | UNIQUE NOT NULL | 权限编码（如 order:create/fee:submit） |
| permission_name | VARCHAR(100) | NOT NULL | 权限名称 |
| resource_type | VARCHAR(20) | NOT NULL | menu/button/api |
| parent_id | VARCHAR(32) | | 父权限ID |
| sort_order | INTEGER | DEFAULT 0 | 排序 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

**sys_menu（菜单表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| menu_id | VARCHAR(32) | PK | 菜单ID |
| parent_id | VARCHAR(32) | | 父菜单ID（NULL=顶级） |
| menu_name | VARCHAR(100) | NOT NULL | 菜单名称 |
| menu_name_en | VARCHAR(100) | | 英文名称 |
| menu_type | VARCHAR(20) | NOT NULL | directory/menu/button |
| path | VARCHAR(200) | | 路由路径 |
| component | VARCHAR(200) | | 前端组件路径 |
| icon | VARCHAR(50) | | 图标 |
| sort_order | INTEGER | DEFAULT 0 | 排序 |
| visible | BOOLEAN | DEFAULT TRUE | 是否可见 |
| status | VARCHAR(20) | NOT NULL DEFAULT 'active' | active/disabled |
| permission | VARCHAR(100) | | 权限标识 |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

**sys_user_role（用户角色关联表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| user_id | VARCHAR(32) | NOT NULL | 用户 FK |
| role_id | VARCHAR(32) | NOT NULL | 角色 FK |

**sys_role_permission（角色权限关联表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| role_id | VARCHAR(32) | NOT NULL | 角色 FK |
| permission_id | VARCHAR(32) | NOT NULL | 权限 FK |

**sys_role_menu_permission（角色菜单权限表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| role_id | VARCHAR(32) | NOT NULL | 角色 FK |
| menu_id | VARCHAR(32) | NOT NULL | 菜单 FK |
| permission_ids | JSONB | | 菜单下按钮权限ID列表 |

**sys_data_scope（数据范围表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| role_id | VARCHAR(32) | UNIQUE NOT NULL | 角色 FK |
| scope_type | VARCHAR(50) | NOT NULL | all/self_salesperson/self_documentary/self_salesperson_or_documentary/custom |
| custom_user_ids | JSONB | | 自定义用户ID列表（scope_type=custom时使用） |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |
| updated_by | VARCHAR(32) | | 更新人 |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

**sys_documentary_salesperson_mapping（单证员-业务员映射表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| documentary_staff_id | VARCHAR(32) | NOT NULL | 单证员 FK → sys_user |
| salesperson_id | VARCHAR(32) | NOT NULL | 业务员 FK → sys_user |
| created_by | VARCHAR(32) | NOT NULL | 创建人 |
| created_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 创建时间 |

**sys_user_activity（用户活动表）**

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| id | VARCHAR(32) | PK | ID |
| user_id | VARCHAR(32) | NOT NULL | 用户 FK |
| last_active_at | TIMESTAMP | NOT NULL | 最后活跃时间 |
| ip_address | VARCHAR(50) | | 最后活跃IP |
| updated_at | TIMESTAMP | NOT NULL DEFAULT CURRENT_TIMESTAMP | 更新时间 |

#### 5.5.1 sys_login_log（登录日志表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| log_id | VARCHAR(32) | PK | 日志ID |
| user_id | VARCHAR(32) | FK → sys_user | 用户ID（登录失败时可空） |
| username | VARCHAR(50) | NOT NULL | 登录用户名（冗余存储） |
| login_type | VARCHAR(20) | NOT NULL | 类型：login / logout / refresh / force_logout |
| login_status | SMALLINT | NOT NULL | 0-失败 1-成功 |
| failure_reason | VARCHAR(200) | | 失败原因（密码错误/账号锁定/验证码错误等） |
| ip_address | VARCHAR(50) | | 客户端 IP |
| ip_location | VARCHAR(100) | | IP 归属地（解析） |
| user_agent | VARCHAR(500) | | 浏览器 UA |
| device_type | VARCHAR(20) | | 设备类型：pc/mobile/api |
| session_id | VARCHAR(64) | | 会话ID |
| login_at | TIMESTAMP | NOT NULL | 操作时间 |

#### 5.5.2 sys_operation_log（操作日志表）

| 字段 | 类型 | 约束 | 说明 |
|------|------|------|------|
| log_id | VARCHAR(32) | PK | 日志ID |
| trace_id | VARCHAR(64) | | 链路追踪ID（关联同一请求的多条日志） |
| user_id | VARCHAR(32) | FK → sys_user | 操作人ID |
| username | VARCHAR(50) | NOT NULL | 操作人用户名（冗余） |
| real_name | VARCHAR(50) | | 操作人真实姓名（冗余） |
| module | VARCHAR(50) | NOT NULL | 业务模块：order/finance/customer/system/auth |
| sub_module | VARCHAR(50) | | 子模块：fee_item/bill/ledger/invoice 等 |
| action | VARCHAR(50) | NOT NULL | 操作类型：create/update/delete/submit/approve/reject/cancel/red_flush/import/export/login/logout |
| action_desc | VARCHAR(200) | | 操作描述（人类可读，如"提交订单 SO20260516001 费用到财务"） |
| business_type | VARCHAR(50) | | 业务对象类型：Order/FeeItem/FinanceBill/Invoice/Customer/User... |
| business_id | VARCHAR(64) | | 业务对象主键ID |
| business_no | VARCHAR(100) | | 业务对象编号（订单号/账单号/发票号等，便于检索） |
| request_method | VARCHAR(10) | | HTTP 方法：GET/POST/PUT/DELETE |
| request_uri | VARCHAR(300) | | 请求路径 |
| request_params | JSONB | | 请求参数（敏感字段已脱敏） |
| before_data | JSONB | | 变更前数据快照（更新/删除时） |
| after_data | JSONB | | 变更后数据快照（创建/更新时） |
| result_status | SMALLINT | NOT NULL | 结果：0-失败 1-成功 |
| error_code | VARCHAR(20) | | 失败错误码 |
| error_message | VARCHAR(500) | | 失败错误信息 |
| ip_address | VARCHAR(50) | | 客户端 IP |
| user_agent | VARCHAR(500) | | 浏览器 UA |
| execution_ms | INTEGER | | 执行耗时(ms) |
| operated_at | TIMESTAMP | NOT NULL | 操作时间 |

**实现要点**：

- 通过 Spring AOP `@OperationLog` 注解 + 切面拦截，自动采集模块/动作/参数
- before_data / after_data 通过反射对比实体差异生成，仅记录发生变化的字段
- 异步写入：日志事件投递至 RabbitMQ `log.operation` 队列，由独立消费者落库，避免影响主业务性能
- 多租户隔离：日志写入对应租户库，平台管理员日志写入主库 `sys_platform_operation_log`
- 敏感字段脱敏：password / token / id_card / bank_account 等字段在 JSONB 中以 `***` 替代

### 5.6 关键索引

```sql
-- =====================
-- 业务表索引
-- =====================

-- 订单表索引
CREATE INDEX idx_order_number ON biz_order(order_number);
CREATE INDEX idx_order_status ON biz_order(status);
CREATE INDEX idx_order_customer ON biz_order(customer_id);
CREATE INDEX idx_order_salesperson ON biz_order(salesperson_id);
CREATE INDEX idx_order_mbl ON biz_order(mbl_number) WHERE mbl_number IS NOT NULL;
CREATE UNIQUE INDEX idx_order_vessel_mbl ON biz_order(vessel_id, mbl_number) WHERE vessel_id IS NOT NULL AND mbl_number IS NOT NULL;
CREATE INDEX idx_order_business_type ON biz_order(business_type, import_export);
CREATE INDEX idx_order_created_at ON biz_order(created_at DESC);
-- 复合索引：按业务员+状态+时间筛选（常用查询场景）
CREATE INDEX idx_order_salesperson_status_date ON biz_order(salesperson_id, status, created_at DESC);
-- 软删除过滤索引
CREATE INDEX idx_order_active ON biz_order(customer_id, created_at DESC) WHERE deleted_at IS NULL;

-- 集装箱表索引
CREATE INDEX idx_container_order ON biz_order_container(order_id);
CREATE INDEX idx_container_no ON biz_order_container(container_no) WHERE container_no IS NOT NULL;

-- 附件表索引
CREATE INDEX idx_attachment_order ON biz_order_attachment(order_id, uploaded_at DESC);

-- 费用项索引
CREATE INDEX idx_fee_order ON biz_order_fee_item(order_id);
CREATE INDEX idx_fee_type_status ON biz_order_fee_item(fee_type, status);
CREATE INDEX idx_fee_reconciled ON biz_order_fee_item(reconciled) WHERE reconciled = FALSE;
-- 按应收/应付单位查询
CREATE INDEX idx_fee_receivable_unit ON biz_order_fee_item(receivable_unit_id) WHERE receivable_unit_id IS NOT NULL;
CREATE INDEX idx_fee_payable_unit ON biz_order_fee_item(payable_unit_id) WHERE payable_unit_id IS NOT NULL;

-- 费用汇总表索引
CREATE INDEX idx_summary_order ON biz_order_fee_summary(order_id);

-- 财务账单索引
CREATE INDEX idx_bill_number ON biz_finance_bill(bill_number);
CREATE INDEX idx_bill_order ON biz_finance_bill(order_id);
CREATE INDEX idx_bill_status ON biz_finance_bill(status);

-- 账单-银行账号关联索引
CREATE INDEX idx_bill_bank_account_bill ON biz_bill_bank_account(bill_id);
CREATE INDEX idx_bill_bank_account_bank ON biz_bill_bank_account(bank_account_id);

-- 往来账索引
CREATE INDEX idx_ledger_entry_no ON biz_ledger_entry(entry_number);
CREATE INDEX idx_ledger_counterparty ON biz_ledger_entry(counterparty_id, entry_date DESC);
CREATE INDEX idx_ledger_account ON biz_ledger_entry(account_id, entry_date DESC);
CREATE INDEX idx_ledger_date_type ON biz_ledger_entry(entry_date, entry_type);
-- 按核销关联查询
CREATE INDEX idx_ledger_writeoff ON biz_ledger_entry(write_off_id) WHERE write_off_id IS NOT NULL;

-- 发票索引
CREATE INDEX idx_invoice_number ON biz_invoice(invoice_number);
CREATE INDEX idx_invoice_counterparty ON biz_invoice(counterparty_id);
CREATE INDEX idx_invoice_status ON biz_invoice(status, direction);
CREATE INDEX idx_invoice_order ON biz_invoice(order_id) WHERE order_id IS NOT NULL;
CREATE INDEX idx_invoice_issued_date ON biz_invoice(issued_date);

-- 付款申请索引
CREATE INDEX idx_payapp_number ON biz_payment_application(application_number);
CREATE INDEX idx_payapp_status ON biz_payment_application(status, applied_at DESC);
CREATE INDEX idx_payapp_order ON biz_payment_application(order_id);
CREATE INDEX idx_payapp_payable_unit ON biz_payment_application(payable_unit_id);

-- 核销记录索引
CREATE INDEX idx_writeoff_number ON biz_fee_writeoff(write_off_number);
CREATE INDEX idx_writeoff_counterparty ON biz_fee_writeoff(counterparty_id, status);
CREATE INDEX idx_writeoff_status ON biz_fee_writeoff(status, currency_id);
CREATE INDEX idx_writeoff_voucher ON biz_fee_writeoff(voucher_number) WHERE voucher_number IS NOT NULL;

-- 核销-费用项关联索引
CREATE INDEX idx_wo_fee_writeoff ON biz_writeoff_fee_item(write_off_id);
CREATE INDEX idx_wo_fee_feeitem ON biz_writeoff_fee_item(fee_item_id);

-- 付款申请明细索引
CREATE INDEX idx_payapp_detail_app ON biz_payment_application_detail(application_id);
CREATE INDEX idx_payapp_detail_fee ON biz_payment_application_detail(fee_item_id);

-- 发票-费用项关联索引
CREATE INDEX idx_inv_fee_invoice ON biz_invoice_fee_item(invoice_id);
CREATE INDEX idx_inv_fee_feeitem ON biz_invoice_fee_item(fee_item_id);

-- 发票附件索引
CREATE INDEX idx_inv_att_invoice ON biz_invoice_attachment(invoice_id);

-- 结算表索引
CREATE INDEX idx_settlement_number ON biz_settlement(settlement_number);
CREATE INDEX idx_settlement_counterparty ON biz_settlement(counterparty_id, status);
CREATE INDEX idx_settlement_account ON biz_settlement(account_id, settlement_type);
CREATE INDEX idx_settlement_status ON biz_settlement(status);

-- 客户表索引（GIN 用于 ArrayField）
CREATE INDEX idx_customer_type ON cust_customer USING GIN(customer_type);
CREATE INDEX idx_customer_salesperson ON cust_customer(salesperson_id);
CREATE INDEX idx_customer_status ON cust_customer(status);
CREATE INDEX idx_customer_name ON cust_customer(name, short_name);

-- 通知表索引
CREATE INDEX idx_notification_recipient ON sys_notification(recipient_id, is_read, created_at DESC);
CREATE INDEX idx_notification_template ON sys_notification(template_code);
CREATE INDEX idx_notification_business ON sys_notification(business_type, business_id);
CREATE INDEX idx_notification_created_at ON sys_notification(created_at DESC);

-- 通知模板索引
CREATE INDEX idx_notif_template_code ON sys_notification_template(template_code);

-- 通知偏好索引
CREATE INDEX idx_notif_pref_user ON sys_notification_preference(user_id, template_code);
CREATE UNIQUE INDEX idx_notif_pref_user_template ON sys_notification_preference(user_id, template_code);

-- =====================
-- 日志表索引
-- =====================

-- 登录日志索引
CREATE INDEX idx_login_log_user ON sys_login_log(user_id, login_at DESC);
CREATE INDEX idx_login_log_username ON sys_login_log(username, login_at DESC);
CREATE INDEX idx_login_log_status ON sys_login_log(login_status, login_at DESC);
CREATE INDEX idx_login_log_ip ON sys_login_log(ip_address, login_at DESC);

-- 操作日志索引
CREATE INDEX idx_op_log_user ON sys_operation_log(user_id, operated_at DESC);
CREATE INDEX idx_op_log_module ON sys_operation_log(module, sub_module, operated_at DESC);
CREATE INDEX idx_op_log_action ON sys_operation_log(action, operated_at DESC);
CREATE INDEX idx_op_log_business ON sys_operation_log(business_type, business_id);
CREATE INDEX idx_op_log_business_no ON sys_operation_log(business_no);
CREATE INDEX idx_op_log_trace ON sys_operation_log(trace_id);
CREATE INDEX idx_op_log_operated_at ON sys_operation_log(operated_at DESC);
-- 按月分区（PostgreSQL 声明式分区，便于归档清理）
-- 建议启用按月分区，创建语句如下：
-- CREATE TABLE sys_operation_log (
--     log_id VARCHAR(32) NOT NULL,
--     ... (同上字段定义)
-- ) PARTITION BY RANGE (operated_at);
--
-- 自动创建下月分区（pg_cron 或应用定时任务）：
-- CREATE TABLE sys_operation_log_202606 PARTITION OF sys_operation_log
--     FOR VALUES FROM ('2026-06-01') TO ('2026-07-01');
--
-- 过期分区归档（默认保留 180 天）：
-- ALTER TABLE sys_operation_log DETACH PARTITION sys_operation_log_202512;
-- 归档后可导出为压缩文件并删除分区
```

### 5.7 数据库设计优化建议

#### 5.7.1 约束与数据完整性

| 优化项 | 建议 |
|--------|------|
| 唯一约束 | `order_number`、`bill_number`、`entry_number`、`invoice_number`、`application_number`、`write_off_number`、`settlement_number` 均已加 UNIQUE；`mbl_number` 不加 UNIQUE（见 5.3.1 说明），改为 `vessel_id + mbl_number` 部分唯一索引 |
| 外键约束 | 建议在数据库层面添加 FK 约束（而非仅应用层），确保数据一致性 |
| CHECK 约束 | 详见下方 CHECK 约束 DDL |
| NOT NULL | 核心业务字段均加 NOT NULL，可选字段允许 NULL |
| DEFAULT | 金额字段 DEFAULT 0，状态字段 DEFAULT 初始状态，时间字段 DEFAULT CURRENT_TIMESTAMP |

**CHECK 约束 DDL**：

```sql
-- =====================
-- 业务表 CHECK 约束
-- =====================

-- 订单表
ALTER TABLE biz_order ADD CONSTRAINT chk_order_business_type
    CHECK (business_type IN ('sea', 'air', 'land', 'multimodal'));
ALTER TABLE biz_order ADD CONSTRAINT chk_order_import_export
    CHECK (import_export IN ('O', 'I'));
ALTER TABLE biz_order ADD CONSTRAINT chk_order_status
    CHECK (status IN ('draft', 'processing', 'released', 'completed', 'cancelled'));
ALTER TABLE biz_order ADD CONSTRAINT chk_order_container_type
    CHECK (container_type IS NULL OR container_type IN ('full', 'less'));
ALTER TABLE biz_order ADD CONSTRAINT chk_order_danger_label
    CHECK (danger_label IN ('yes', 'no'));

-- 集装箱表
ALTER TABLE biz_order_container ADD CONSTRAINT chk_container_size
    CHECK (size IN ('20', '40', '45'));
ALTER TABLE biz_order_container ADD CONSTRAINT chk_container_type
    CHECK (type IN ('GP', 'HQ', 'RF', 'RH', 'OT', 'TK', 'FR'));
ALTER TABLE biz_order_container ADD CONSTRAINT chk_container_container_type
    CHECK (container_type IN ('full', 'less'));

-- 费用项表
ALTER TABLE biz_order_fee_item ADD CONSTRAINT chk_fee_item_fee_type
    CHECK (fee_type IN ('receivable', 'payable'));
ALTER TABLE biz_order_fee_item ADD CONSTRAINT chk_fee_item_status
    CHECK (status IN ('draft', 'saved', 'submitted'));
ALTER TABLE biz_order_fee_item ADD CONSTRAINT chk_fee_item_amount
    CHECK (amount >= 0);
ALTER TABLE biz_order_fee_item ADD CONSTRAINT chk_fee_item_exchange_rate
    CHECK (exchange_rate > 0);

-- 费用汇总表
ALTER TABLE biz_order_fee_summary ADD CONSTRAINT chk_summary_receivable
    CHECK (receivable_total >= 0);
ALTER TABLE biz_order_fee_summary ADD CONSTRAINT chk_summary_payable
    CHECK (payable_total >= 0);

-- 财务账单表
ALTER TABLE biz_finance_bill ADD CONSTRAINT chk_bill_status
    CHECK (status IN ('pending', 'processing', 'paid', 'cancelled'));

-- 往来账明细表
ALTER TABLE biz_ledger_entry ADD CONSTRAINT chk_ledger_entry_type
    CHECK (entry_type IN ('income', 'expense', 'transfer_in', 'transfer_out', 'settlement', 'adjustment'));
ALTER TABLE biz_ledger_entry ADD CONSTRAINT chk_ledger_status
    CHECK (status IN ('pending', 'confirmed', 'cancelled'));
ALTER TABLE biz_ledger_entry ADD CONSTRAINT chk_ledger_amount
    CHECK (amount > 0);
ALTER TABLE biz_ledger_entry ADD CONSTRAINT chk_ledger_exchange_rate
    CHECK (exchange_rate > 0);

-- 发票表
ALTER TABLE biz_invoice ADD CONSTRAINT chk_invoice_direction
    CHECK (direction IN ('output', 'input'));
ALTER TABLE biz_invoice ADD CONSTRAINT chk_invoice_type
    CHECK (invoice_type IN ('special', 'general', 'electronic', 'other'));
ALTER TABLE biz_invoice ADD CONSTRAINT chk_invoice_status
    CHECK (status IN ('draft', 'issued', 'cancelled', 'red_flushed'));
ALTER TABLE biz_invoice ADD CONSTRAINT chk_invoice_tax_rate
    CHECK (tax_rate >= 0 AND tax_rate <= 100);

-- 付款申请表
ALTER TABLE biz_payment_application ADD CONSTRAINT chk_payapp_status
    CHECK (status IN ('pending', 'approved', 'rejected', 'paid', 'cancelled'));
ALTER TABLE biz_payment_application ADD CONSTRAINT chk_payapp_amount
    CHECK (amount > 0);

-- 核销记录表
ALTER TABLE biz_fee_writeoff ADD CONSTRAINT chk_writeoff_fee_type
    CHECK (fee_type IN ('receivable', 'payable'));
ALTER TABLE biz_fee_writeoff ADD CONSTRAINT chk_writeoff_status
    CHECK (status IN ('pending', 'partial', 'full', 'cancelled'));
ALTER TABLE biz_fee_writeoff ADD CONSTRAINT chk_writeoff_amounts
    CHECK (written_off_amount >= 0 AND written_off_amount <= total_amount);

-- 结算表
ALTER TABLE biz_settlement ADD CONSTRAINT chk_settlement_type
    CHECK (settlement_type IN ('receivable', 'payable'));
ALTER TABLE biz_settlement ADD CONSTRAINT chk_settlement_status
    CHECK (status IN ('pending', 'confirmed', 'cancelled'));
ALTER TABLE biz_settlement ADD CONSTRAINT chk_settlement_amount
    CHECK (amount > 0);
ALTER TABLE biz_settlement ADD CONSTRAINT chk_settlement_exchange_rate
    CHECK (exchange_rate > 0);

-- 客户表
ALTER TABLE cust_customer ADD CONSTRAINT chk_customer_status
    CHECK (status IN ('active', 'inactive', 'suspended'));

-- 用户表
ALTER TABLE sys_user ADD CONSTRAINT chk_user_status
    CHECK (status IN ('active', 'disabled', 'locked'));

-- 角色表
ALTER TABLE sys_role ADD CONSTRAINT chk_role_status
    CHECK (status IN ('active', 'disabled'));

-- 菜单表
ALTER TABLE sys_menu ADD CONSTRAINT chk_menu_type
    CHECK (menu_type IN ('directory', 'menu', 'button'));
ALTER TABLE sys_menu ADD CONSTRAINT chk_menu_status
    CHECK (status IN ('active', 'disabled'));
```

#### 5.7.2 主键 ID 生成策略

所有表主键类型为 `VARCHAR(32)`，采用 **Snowflake ID** 算法生成，理由如下：

| 方案 | 有序性 | 性能 | 分布式唯一 | 适用场景 |
|------|--------|------|-----------|---------|
| UUID v4 | ❌ 无序 | B-tree 索引性能差（随机写入） | ✅ | 非索引主键 |
| **Snowflake ID** | ✅ 时间有序 | ✅ 顺序写入，索引友好 | ✅ | **本项目选择** |
| ULID | ✅ 时间有序 | ✅ | ✅ | 替代方案 |
| 数据库自增 | ✅ | ✅ | ❌ 单点 | 单库场景 |

**Snowflake ID 结构**（64 bit → 转为 19 位数字字符串，VARCHAR(32) 足够容纳）：

```
0 | 0000000000000000000000000  | 0000000000  | 000000000000
符号  |     41 bit 时间戳(ms)     | 10 bit 机器  |  12 bit 序列
      | (约 69 年)                | (1024 节点)  | (4096/ms)
```

**实现方式**：

```java
@Component
public class SnowflakeIdGenerator {

    private final long workerId;
    private final long datacenterId;

    public SnowflakeIdGenerator(@Value("${snowflake.worker-id:1}") long workerId,
                                @Value("${snowflake.datacenter-id:1}") long datacenterId) {
        this.workerId = workerId;
        this.datacenterId = datacenterId;
    }

    public String nextId() {
        return String.valueOf(snowflakeIdWorker.nextId());
    }
}
```

**注意事项**：
- 每个应用实例配置独立的 `worker-id`，防止集群内 ID 冲突
- 时钟回拨检测：若检测到系统时钟回退超过 5ms，抛出异常拒绝生成 ID，避免重复
- ID 以数字字符串存储（如 `"1897432567890123456"`），VARCHAR(32) 预留充足空间
- 关联表主键同样使用 Snowflake ID，保持全局一致

#### 5.7.3 审计字段规范

所有业务表统一包含以下审计字段：

```sql
created_by     VARCHAR(32)  NOT NULL,    -- 创建人 ID
created_at     TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP,
updated_by     VARCHAR(32),              -- 最后修改人 ID
updated_at     TIMESTAMP    NOT NULL DEFAULT CURRENT_TIMESTAMP
```

**字段说明**：

| 字段 | 说明 |
|------|------|
| `created_by` | 记录创建时的操作用户 ID（登录用户），**NOT NULL** |
| `created_at` | 记录创建时间，自动填充 `CURRENT_TIMESTAMP` |
| `updated_by` | 最后一次修改该记录的用户 ID，可为 NULL（首次创建时与 created_by 相同） |
| `updated_at` | 最后一次修改时间，每次 UPDATE 时自动更新 |

**实现方式**：

通过 MyBatis-Plus `MetaObjectHandler` 自动填充，无需业务代码手动设置：

```java
@Component
public class AuditMetaObjectHandler implements MetaObjectHandler {
    @Override
    public void insertFill(MetaObject metaObject) {
        this.strictInsertFill(metaObject, "createdBy", String.class, TenantContext.getCurrentUserId());
        this.strictInsertFill(metaObject, "createdAt", LocalDateTime.class, LocalDateTime.now());
        this.strictUpdateFill(metaObject, "updatedBy", String.class, TenantContext.getCurrentUserId());
        this.strictUpdateFill(metaObject, "updatedAt", LocalDateTime.class, LocalDateTime.now());
    }

    @Override
    public void updateFill(MetaObject metaObject) {
        this.strictUpdateFill(metaObject, "updatedBy", String.class, TenantContext.getCurrentUserId());
        this.strictUpdateFill(metaObject, "updatedAt", LocalDateTime.class, LocalDateTime.now());
    }
}
```

**已覆盖的表**（共 12 张业务表）：

| 表 | created_by | updated_by |
|----|-----------|------------|
| biz_order（订单） | ✅ | ✅ |
| biz_order_container（集装箱） | ✅ | ✅ |
| biz_order_attachment（附件） | ✅（uploaded_by） | — |
| biz_order_fee_item（费用项） | ✅ | ✅ |
| biz_order_fee_summary（费用汇总） | ✅ | — |
| biz_finance_bill（财务账单） | ✅ | ✅ |
| biz_ledger_entry（往来账） | ✅ | ✅ |
| biz_invoice（发票） | ✅ | ✅ |
| biz_payment_application（付款申请） | ✅ | ✅ |
| biz_fee_writeoff（核销记录） | ✅ | ✅ |
| cust_customer（客户） | ✅ | ✅ |
| cust_contact（联系人） | ✅ | ✅ |

#### 5.7.4 软删除设计

所有业务表统一使用 `deleted_at TIMESTAMP` 字段实现软删除，`NULL` 表示未删除，查询时统一添加 `WHERE deleted_at IS NULL` 条件。

| 表 | 策略 |
|----|------|
| biz_order | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_order_container | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_order_attachment | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_order_fee_item | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_finance_bill | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_invoice | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_payment_application | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_fee_writeoff | `deleted_at TIMESTAMP`，NULL=未删除 |
| biz_settlement | `deleted_at TIMESTAMP`，NULL=未删除 |
| cust_customer | `deleted_at TIMESTAMP`，NULL=未删除（status 仅用于业务状态流转，不混用为删除标记） |
| cust_contact | `deleted_at TIMESTAMP`，NULL=未删除 |
| 基础数据表 | 通过 `is_active BOOLEAN` 或 `status` 控制（基础数据不物理删除） |
| 日志表 | 不软删除，按时间归档清理 |
| 关联表（writeoff_fee_item 等） | 不软删除，随主表业务逻辑级联处理 |

**实现方式**：通过 MyBatis-Plus `@TableLogic` 注解 + 全局配置自动处理：
```java
@TableLogic(value = "NULL", delval = "CURRENT_TIMESTAMP")
private LocalDateTime deletedAt;
```

#### 5.7.5 业务编号生成策略

| 编号类型 | 格式 | 生成方式 |
|----------|------|----------|
| 订单号 | SO + YYYYMMDD + 4位序号 | Redis INCR |
| 账单号 | BILL + YYMM + 5位序号 | Redis INCR |
| 发票代码 | INV + YYMM + 5位序号 | Redis INCR |
| 付款申请号 | PAY + YYMM + 5位序号 | Redis INCR |
| 核销编号 | WOF + YYMM + 5位序号 | Redis INCR |
| 核销凭证号 | HXV + YYMM + 5位序号 | Redis INCR（全额核销时生成） |
| 往来账凭证号 | LED + YYMM + 5位序号 | Redis INCR |
| 结算编号 | STL + YYMM + 5位序号 | Redis INCR |

**统一方案**：使用 Redis INCR + 月份 Key，月初自动从 1 开始，无需 pg_cron：

```java
@Component
public class BusinessNumberGenerator {

    @Autowired
    private StringRedisTemplate redisTemplate;

    public String generate(String prefix, LocalDate date) {
        String monthKey = date.format(DateTimeFormatter.ofPattern("yyMM"));
        String redisKey = "seq:" + prefix.toLowerCase() + ":" + monthKey;
        Long seq = redisTemplate.opsForValue().increment(redisKey);
        redisTemplate.expire(redisKey, 90, TimeUnit.DAYS);
        String seqStr = String.format("%0" + (prefix.equals("SO") ? "4" : "5") + "d", seq);
        if ("SO".equals(prefix)) {
            return prefix + date.format(DateTimeFormatter.ofPattern("yyyyMMdd")) + seqStr;
        }
        return prefix + monthKey + seqStr;
    }
}
```

**注意事项**：
- Redis Key 设置 90 天过期，避免历史 Key 无限累积
- 序号在月份内严格递增，不保证连续（删除/作废后序号不回收）
- 多租户隔离：Key 中包含 tenantId，如 `seq:so:T001:20260516`

#### 5.7.6 金额计算字段

| 字段 | 计算方式 | 是否存储 |
|------|----------|----------|
| fee_item.converted_amount | amount × exchange_rate | ✅ 存储（锁定汇率快照） |
| fee_summary.receivable_total | SUM(fee_item.converted_amount) WHERE fee_type='receivable' | ✅ 存储（冗余，避免重复计算） |
| fee_summary.profit | receivable_total - payable_total | ✅ 存储 |
| invoice.tax_amount | amount × tax_rate / (1 + tax_rate) | ✅ 存储 |
| invoice.net_amount | amount - tax_amount | ✅ 存储 |
| writeoff.remaining_amount | total_amount - written_off_amount | ✅ 存储 |

**原则**：计算字段冗余存储，避免报表查询时重复计算，同时保留计算逻辑便于对账。

#### 5.7.7 JSONB 字段使用场景

| 表 | 字段 | 用途 |
|----|------|------|
| sys_operation_log | request_params | 请求参数（脱敏后） |
| sys_operation_log | before_data / after_data | 数据变更快照 |
| sys_role_menu_permission | permission_ids | 菜单下按钮权限ID列表 |
| sys_data_scope | custom_user_ids | 自定义用户ID列表（scope_type=custom时使用） |
| sys_login_log | （无） | 不需要 JSONB，字段固定 |

**注意**：JSONB 字段不适合高频查询条件，仅用于存储和展示。如需基于 JSONB 内容查询，应使用 PostgreSQL 的 JSONB 索引：
```sql
CREATE INDEX idx_op_log_params ON sys_operation_log USING GIN(request_params);
```

#### 5.7.8 多租户数据库初始化注意事项

租户数据库初始化时，除表结构外，还需预置以下数据：

| 数据类型 | 说明 |
|----------|------|
| 基础数据 | 常用港口列表、常用币种（CNY/USD/EUR/JPY/HKD）、常用费用项目 |
| 系统配置 | 默认角色（管理员/业务员/单证员/财务）、默认数据范围、默认菜单权限 |
| 公司信息 | 租户公司名称、地址、税号（注册时录入） |
| 银行账号 | 初始为空，租户自行维护 |

---

## 6. API 接口设计

### 6.1 接口规范

| 项目 | 规范 |
|------|------|
| 协议 | HTTPS |
| 风格 | RESTful |
| 版本 | URL路径版本 /api/v1/ |
| 认证 | Bearer Token (JWT)，携带 tenantId |
| 字符集 | UTF-8 |
| 时间格式 | ISO 8601 |
| 分页参数 | page(从1开始), size(默认20, 最大100) |

#### 6.1.1 统一响应格式

**成功响应**：

```json
{
  "code": 200,
  "message": "success",
  "data": {},
  "timestamp": "2026-05-16T10:00:00Z"
}
```

**分页响应**：

```json
{
  "code": 200,
  "message": "success",
  "data": {
    "content": [],
    "totalElements": 100,
    "totalPages": 5,
    "page": 1,
    "size": 20
  },
  "timestamp": "2026-05-16T10:00:00Z"
}
```

**错误响应**：

```json
{
  "code": "ERROR_CODE",
  "message": "人类可读的错误描述",
  "details": {},
  "traceId": "链路追踪ID",
  "timestamp": "2026-05-16T10:00:00Z"
}
```

**错误码规范**：

| 错误码 | HTTP状态码 | 说明 |
|--------|-----------|------|
| AUTH_FAILED | 401 | 认证失败 |
| ACCESS_DENIED | 403 | 权限不足 |
| NOT_FOUND | 404 | 资源不存在 |
| VALIDATION_ERROR | 400 | 参数校验失败 |
| DUPLICATE_KEY | 409 | 唯一约束冲突 |
| TENANT_EXPIRED | 403 | 租户订阅已过期 |
| TENANT_DB_UNAVAILABLE | 503 | 租户数据库不可用 |
| BUSINESS_ERROR | 422 | 业务逻辑错误 |
| CONCURRENT_CONFLICT | 409 | 乐观锁冲突（版本号不匹配） |
| IDEMPOTENT_DUPLICATE | 200 | 幂等重复请求（返回首次结果） |
| RATE_LIMITED | 429 | 请求频率超限 |
| INTERNAL_ERROR | 500 | 服务器内部错误 |

### 6.2 平台管理接口（主库）

#### 6.2.1 租户与订阅

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/v1/platform/tenants | 创建租户 |
| GET | /api/v1/platform/tenants | 租户列表 |
| GET | /api/v1/platform/plans | 套餐列表 |
| POST | /api/v1/platform/subscriptions | 创建订阅 |
| PUT | /api/v1/platform/subscriptions/{id}/upgrade | 升级 |
| POST | /api/v1/platform/subscriptions/{id}/renew | 续费 |
| POST | /api/v1/platform/payments | 发起支付 |

### 6.3 认证与用户管理 `/api/v1/auth`

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/v1/auth/login | 登录，返回 JWT |
| POST | /api/v1/auth/logout | 登出 |
| POST | /api/v1/auth/refresh | 刷新 Token |
| GET | /api/v1/auth/user | 获取当前登录用户信息 |
| GET/PUT | /api/v1/auth/profile | 查看/更新个人资料 |
| POST | /api/v1/auth/change-password | 修改密码 |
| GET | /api/v1/auth/online-users | 在线用户列表 |
| GET/POST | /api/v1/auth/users | 用户列表/创建 |
| GET/PUT/DELETE | /api/v1/auth/users/{id} | 用户详情/更新/删除 |
| GET/PUT | /api/v1/auth/users/{id}/groups | 用户角色管理 |
| GET/POST | /api/v1/auth/users/{id}/permissions | 用户权限管理 |
| GET/POST/DELETE | /api/v1/auth/users/{id}/object-permissions | 对象级权限 |
| GET/POST | /api/v1/auth/groups | 角色列表/创建 |
| GET/POST | /api/v1/auth/groups/{id}/permissions | 角色权限管理 |
| GET | /api/v1/auth/permissions | 权限列表 |

### 6.4 订单管理 `/api/v1/order`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/order/orders | 订单列表/创建订单 |
| GET/PUT/PATCH/DELETE | /api/v1/order/orders/{id} | 订单详情/更新/删除 |
| POST | /api/v1/order/orders/{id}/copy | 复制订单 |
| POST | /api/v1/order/orders/{id}/update-status | 更新订单状态 |
| POST | /api/v1/order/orders/delegate | 批量委托订单 |
| POST | /api/v1/order/orders/cancel-delegation | 取消委托 |
| GET | /api/v1/order/orders/statistics | 订单统计 |
| GET | /api/v1/order/orders/dashboard | 仪表板数据 |
| GET | /api/v1/order/orders/profit-statistics | 利润统计 |
| GET | /api/v1/order/orders/monthly-order-statistics | 月度订单统计 |
| GET | /api/v1/order/orders/customer-cargo-statistics | 客户货物统计 |
| GET | /api/v1/order/attachments | 附件列表 |
| POST | /api/v1/order/attachments/upload | 上传附件 |
| DELETE | /api/v1/order/attachments/{id} | 删除附件 |
| GET | /api/v1/order/attachments/{id}/download | 下载/预览附件 |

### 6.5 财务结算 `/api/v1/finance`

#### 6.5.1 费用与账单

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/finance/fee/items | 费用项列表/创建 |
| GET | /api/v1/finance/fee/items/by-order | 按订单查询费用项 |
| GET/PUT/PATCH/DELETE | /api/v1/finance/fee/items/{id} | 费用项详情/更新/删除 |
| POST | /api/v1/finance/fee/items/bulk-create | 批量创建费用项 |
| POST | /api/v1/finance/fee/items/{id}/toggle-active | 启用/停用 |
| GET/POST | /api/v1/finance/fee/summaries | 费用汇总列表/创建 |
| GET | /api/v1/finance/fee/summaries/by-order | 按订单查询汇总 |
| POST | /api/v1/finance/fee/summaries/{id}/submit | 提交费用到财务 |
| POST | /api/v1/finance/fee/summaries/submit-by-order | 按订单提交 |
| GET | /api/v1/finance/bills | 账单列表 |
| GET | /api/v1/finance/bills/{id} | 账单详情 |
| POST | /api/v1/finance/bills/{id}/update-status | 更新状态 |
| POST | /api/v1/finance/bills/{id}/return-to-edit | 退回编辑 |
| POST | /api/v1/finance/bills/{id}/update-bank-account | 更新银行账号 |

#### 6.5.2 往来账与结算

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/finance/accounts | 银行账户列表/创建 |
| GET | /api/v1/finance/accounts/active-list | 活跃账户 |
| GET | /api/v1/finance/accounts/summary | 账户汇总 |
| GET/POST | /api/v1/finance/ledger-entries | 往来账明细列表/创建 |
| GET/PUT | /api/v1/finance/ledger-entries/{id} | 明细详情/更新 |
| POST | /api/v1/finance/ledger-entries/{id}/confirm | 确认明细 |
| POST | /api/v1/finance/ledger-entries/{id}/delete | 删除明细 |
| GET | /api/v1/finance/ledger-entries/counterparty-balances | 往来单位余额 |
| GET/POST | /api/v1/finance/settlements | 结算列表/创建 |
| POST | /api/v1/finance/settlements/{id}/cancel | 取消结算 |

#### 6.5.3 核销

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/finance/write-offs | 核销列表/创建 |
| POST | /api/v1/finance/write-offs/{id}/delete | 取消核销 |
| POST | /api/v1/finance/write-offs/{id}/generate-voucher | 生成核销凭证 |
| GET | /api/v1/finance/write-offs/summary | 核销汇总 |
| GET/POST | /api/v1/finance/write-off-matches | 核销匹配列表/创建 |
| POST | /api/v1/finance/write-off-matches/{id}/cancel | 取消匹配 |
| POST | /api/v1/finance/write-off-matches/batch-create | 批量匹配 |

#### 6.5.4 付款申请

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/finance/payment-applications | 付款申请列表/创建 |
| GET/PUT/DELETE | /api/v1/finance/payment-applications/{id} | 详情/更新/删除 |
| POST | /api/v1/finance/payment-applications/{id}/approve | 审批通过 |
| POST | /api/v1/finance/payment-applications/{id}/reject | 驳回 |
| POST | /api/v1/finance/payment-applications/{id}/pay | 确认付款 |

#### 6.5.5 发票

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/finance/invoices | 发票列表/创建 |
| GET/PUT | /api/v1/finance/invoices/{id} | 发票详情/更新 |
| POST | /api/v1/finance/invoices/{id}/cancel | 作废 |
| POST | /api/v1/finance/invoices/{id}/red-flush | 红冲 |
| GET | /api/v1/finance/invoices/summary | 发票汇总 |
| GET | /api/v1/finance/invoices/uninvoiced-fee-items | 未开票费用项 |
| GET | /api/v1/finance/invoices/{id}/attachments | 发票附件列表 |
| POST | /api/v1/finance/invoices/{id}/attachments/upload | 上传发票附件 |
| DELETE | /api/v1/finance/invoices/{id}/attachments/{aid} | 删除发票附件 |

#### 6.5.6 汇率

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/v1/finance/currencies | 币种列表 |
| GET | /api/v1/finance/exchange-rates | 汇率列表 |
| GET | /api/v1/finance/exchange-rates/latest | 最新汇率 |
| GET | /api/v1/finance/exchange-rates/by-month | 按月查询 |
| GET/PUT/DELETE | /api/v1/finance/exchange-rates/{id} | 详情/更新/删除 |

### 6.6 客户管理 `/api/v1/customer`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/customer/customers | 客户列表/创建 |
| GET | /api/v1/customer/customers/active-list | 活跃客户列表（不分页） |
| GET/PUT/DELETE | /api/v1/customer/customers/{id} | 客户详情/更新/删除 |
| GET/POST | /api/v1/customer/customers/{id}/contacts | 联系人列表/创建 |
| PUT/DELETE | /api/v1/customer/contacts/{id} | 联系人更新/删除 |

### 6.7 报表统计 `/api/v1/report`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/v1/report/customer-fee-report | 客户费用报表 |
| GET | /api/v1/report/customer-fee-report/summary | 客户费用汇总 |
| GET | /api/v1/report/order-report | 订单报表 |
| GET | /api/v1/report/order-report/summary | 订单报表汇总 |
| GET | /api/v1/report/business-report | 业务报表 |
| GET | /api/v1/report/business-report/summary | 业务报表汇总 |
| POST | /api/v1/report/business-report/generate-bonus | 生成绩效奖金 |
| GET | /api/v1/report/reconciliation | 财务对账 |
| GET | /api/v1/report/reconciliation/summary | 对账汇总 |
| POST | /api/v1/report/reconciliation/toggle | 批量对账/取消对账 |
| GET | /api/v1/report/dashboard | 仪表板数据 |
| GET | /api/v1/report/salespersons | 业务员列表 |
| GET | /api/v1/report/export/excel | 通用 Excel 导出 |
| GET | /api/v1/report/export/pdf | 通用 PDF 导出 |

### 6.8 通知管理 `/api/v1/notification`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/v1/notification/notifications | 当前用户通知列表（分页，支持 is_read/type 筛选） |
| GET | /api/v1/notification/notifications/unread-count | 未读通知数量 |
| GET | /api/v1/notification/notifications/{id} | 通知详情 |
| POST | /api/v1/notification/notifications/{id}/mark-read | 标记已读 |
| POST | /api/v1/notification/notifications/mark-all-read | 全部标记已读 |
| GET/PUT | /api/v1/notification/preferences | 当前用户通知偏好 |
| GET | /api/v1/notification/templates | 通知模板列表（管理员） |
| PUT | /api/v1/notification/templates/{id} | 更新通知模板（管理员） |
| POST | /api/v1/notification/send | 管理员发送通知（指定用户/角色/全员） |

### 6.9 系统设置 `/api/v1/system`

| 方法 | 路径 | 说明 |
|------|------|------|
| GET/POST | /api/v1/system/ports | 港口列表/创建 |
| GET/POST | /api/v1/system/vessels | 船舶列表/创建 |
| GET/POST | /api/v1/system/charge-items | 费用项目列表/创建 |
| GET | /api/v1/system/charge-items/active-list | 活跃费用项目 |
| GET/POST | /api/v1/system/package-types | 包装种类列表/创建 |
| GET/POST | /api/v1/system/carrier-terms | 承运条款列表/创建 |
| GET/POST | /api/v1/system/berth-terminals | 码头列表/创建 |
| GET/POST | /api/v1/system/shipping-agents | 船代列表/创建 |
| GET/POST | /api/v1/system/payment-methods | 付款方式列表/创建 |
| GET/POST | /api/v1/system/currencies | 币种列表/创建 |
| GET/POST | /api/v1/system/exchange-rates | 汇率列表/创建 |
| GET/POST | /api/v1/system/company-info | 公司信息 |
| GET | /api/v1/system/menus | 菜单列表 |
| GET | /api/v1/system/menus/tree | 菜单树 |
| GET | /api/v1/system/menus/user-menus | 当前用户菜单 |
| GET | /api/v1/system/menus/role-menus | 角色菜单 |
| GET | /api/v1/system/role-menu-permissions | 角色-菜单权限 |
| POST | /api/v1/system/role-menu-permissions/assign | 分配菜单权限 |
| GET/POST | /api/v1/system/data-scopes | 数据范围 |
| GET | /api/v1/system/data-scopes/by-role | 按角色查询 |
| POST | /api/v1/system/data-scopes/batch-save | 批量保存 |
| GET/POST | /api/v1/system/documentary-salesperson-mappings | 单证员业务员映射 |
| GET | /api/v1/system/login-logs | 登录日志列表（按用户/状态/IP/时间筛选） |
| GET | /api/v1/system/login-logs/{id} | 登录日志详情 |
| DELETE | /api/v1/system/login-logs/clean | 清理指定日期前的登录日志（管理员） |
| GET | /api/v1/system/operation-logs | 操作日志列表（按用户/模块/动作/业务对象/时间筛选） |
| GET | /api/v1/system/operation-logs/{id} | 操作日志详情（含 before/after 数据快照） |
| GET | /api/v1/system/operation-logs/by-business | 按业务对象查询关联日志（business_type + business_id） |
| GET | /api/v1/system/operation-logs/export | 导出操作日志 Excel |
| DELETE | /api/v1/system/operation-logs/clean | 清理指定日期前的操作日志（管理员） |
| GET | /api/v1/system/operation-logs/statistics | 操作日志统计（按模块/动作/用户聚合） |
| GET | /api/v1/system/data-import/templates/{type} | 下载导入模板（type: port/customer/contact/charge_item/currency/order） |
| POST | /api/v1/system/data-import/upload | 上传 Excel 文件发起导入（参数：type, file） |
| GET | /api/v1/system/data-import/tasks/{taskId} | 查询导入任务进度 |
| GET | /api/v1/system/data-import/tasks/{taskId}/result | 下载导入结果报告（含失败明细） |
| GET | /api/v1/system/data-import/tasks | 导入任务列表 |

### 6.10 JWT Token 设计

```
Token 结构 (JWT Payload):
{
  "sub": "userId",
  "tid": "tenantId",
  "username": "zhangsan",
  "roles": ["SALESPERSON"],
  "type": "access",
  "iat": 1747353600,
  "exp": 1747357200
}

策略:
  - Access Token 有效期: 30分钟（财务系统需缩短有效期以降低 Token 泄露风险）
  - Refresh Token 有效期: 7天
  - 签发算法: RS256
  - Token 中携带 tenantId，用于数据源路由
  - 登录限流: 5次/分钟（基于 IP）
```

### 6.11 幂等性设计

财务关键操作（费用提交、付款审批、核销、发票开具等）必须保证幂等性，防止网络重试或用户双击导致重复操作。

**实现方案**：

| 项目 | 说明 |
|------|------|
| 幂等Key | 客户端在请求头中传递 `X-Idempotency-Key`（UUID 格式） |
| 服务端校验 | 基于 Redis 存储幂等Key，Key 格式 `idempotent:{tenantId}:{key}` |
| 有效期 | 幂等Key 保留 24 小时后自动过期 |
| 重复请求 | 相同Key的重复请求直接返回首次执行结果（HTTP 200 + IDEMPOTENT_DUPLICATE） |
| 适用范围 | 所有 POST 写操作（创建订单、提交费用、审批付款、核销匹配、开具发票等） |

**Redis 幂等校验流程**：

```
客户端请求（携带 X-Idempotency-Key）
    │
    ▼
服务端 SETNX idempotent:{tenantId}:{key} {result_json} EX 86400
    │
    ├── SETNX 成功（首次请求）→ 执行业务 → 存储结果 → 返回
    │
    └── SETNX 失败（重复请求）→ 读取已存储结果 → 返回 IDEMPOTENT_DUPLICATE
```

---

## 7. 前端架构设计

### 7.1 项目结构（关键节选）

```
freight-web/
└── src/
    ├── api/
    │   ├── platform/         ← 平台管理接口
    │   └── business/
    │       ├── auth.ts
    │       ├── order.ts          ← 订单管理
    │       ├── finance.ts        ← 财务结算
    │       ├── customer.ts       ← 客户管理
    │       ├── report.ts         ← 报表统计
    │       └── system.ts         ← 系统设置
    │
    ├── views/business/
    │   ├── order/                ← 订单管理页面
    │   ├── finance/              ← 财务结算页面
    │   │   ├── fee-item/
    │   │   ├── bill/
    │   │   ├── ledger/
    │   │   ├── write-off/
    │   │   ├── payment-application/
    │   │   ├── invoice/
    │   │   └── exchange-rate/
    │   ├── customer/
    │   ├── report/
    │   └── system/
    │
    └── components/
        ├── order/
        │   ├── OrderForm.vue
        │   ├── ContainerInput.vue
        │   ├── PortRoute.vue
        │   └── BillOfLadingPrint.vue   ← 提单打印
        └── finance/
            ├── FeeItemTable.vue
            └── ExchangeRateSelector.vue
```

### 7.2 权限控制三层体系

```
1. 路由级权限：登录后根据用户菜单动态注册路由
2. 菜单级权限：根据 RoleMenuPermission 过滤侧边栏
3. 按钮级权限：v-permission="['order:create','fee:submit']"
4. 数据范围：后端按 DataScope 过滤
   - all 全部数据
   - self_salesperson 本人业务员
   - self_documentary 本人单证员
   - self_salesperson_or_documentary 本人业务员或单证员
   - custom 自定义
```

### 7.3 关键依赖

| 依赖 | 用途 |
|------|------|
| element-plus | UI 组件库 |
| vue-echarts + echarts | 仪表板/报表图表 |
| ExcelJS | 报表 Excel 导出 |
| jsPDF + jsPDF-AutoTable | 提单/报表 PDF 导出 |
| html2canvas | 打印截图 |

---

## 8. 安全设计

### 8.1 认证与授权

| 安全层面 | 实现方案 |
|----------|----------|
| 认证方式 | JWT (RS256) + Refresh Token |
| 密码存储 | BCrypt（强度 12） |
| 密码策略 | 最少8位，必须包含大小写字母+数字+特殊字符；90天强制更换；不能与最近5次密码相同 |
| 登录保护 | 5 次失败锁定 30 分钟 + 限流 5次/分钟 |
| 会话管理 | Redis 存储 Token 黑名单，支持强制下线 |
| Token有效期 | Access Token 30分钟（财务系统缩短），Refresh Token 7天 |
| JWT Key轮换 | RS256 密钥对每季度轮换，旧密钥保留7天过渡期 |
| 接口鉴权 | Spring Security + 自定义权限注解 |
| 数据权限 | MyBatis-Plus 拦截器，按 DataScope 过滤 |
| 对象级权限 | 自研 ObjectPermission（参考 django-guardian） |
| 多因素认证 | 财务关键操作（付款审批、费用提交）支持 TOTP 二次验证 |

### 8.2 多租户安全

| 安全层面 | 实现方案 |
|----------|----------|
| 数据隔离 | 独立数据库物理隔离 |
| 数据源安全 | 租户 DB 密码 AES-256 加密存储 |
| 连接校验 | 每次请求校验 X-Tenant-Id 与 Token 中 tid 一致 |
| 越权防护 | TenantContextInterceptor 校验用户归属租户 |
| 数据库账号 | 每租户独立 PostgreSQL 角色，最小权限原则 |

### 8.3 业务数据安全

| 安全层面 | 实现方案 |
|----------|----------|
| 敏感数据加密存储 | 客户税号、银行账号使用 AES-256-GCM 加密存储，脱敏展示 |
| 脱敏规则 | 税号显示前3后4位（如 913***1234），银行账号显示后4位（如 ****5678） |
| 文件上传 | MinIO 存储，类型白名单（pdf/jpg/png/xlsx/docx）+ 单文件最大 20MB |
| 财务数据 | 关键字段（金额、汇率）变更记录审计，变更需二次确认 |
| 操作日志 | OperationLog 记录所有写操作 |
| 日志防篡改 | 操作日志 JSONB 数据计算 HMAC-SHA256 摘要，定期校验完整性 |
| CORS 策略 | 仅允许已配置的域名访问，生产环境禁止 `*` |
| 数据导出 | 报表导出需审计记录，敏感字段脱敏后导出 |

### 8.4 通用防护

| 防护类型 | 实现方案 |
|----------|----------|
| XSS | 前端输出编码 + CSP Header |
| CSRF | SameSite=Lax Cookie + Header 校验 |
| SQL注入 | 参数化查询 |
| DDoS | Nginx 限流 + CDN |

### 8.5 数据加密与密钥管理

| 项目 | 方案 |
|------|------|
| 传输加密 | 全站 HTTPS (TLS 1.3)，HSTS Header |
| 存储加密 | 敏感字段 AES-256-GCM 加密，密钥由 KMS 管理 |
| 密钥管理 | 独立密钥管理服务（KMS），密钥不与代码同库存储 |
| 密钥轮换 | 数据加密密钥每年轮换，使用密钥版本号标识 |
| 数据库连接 | SSL 连接 PostgreSQL，密码 AES-256 加密存储在数据源配置表 |
| 租户DB密码 | 每租户独立密码，存储在主库 sys_datasource_config（AES-256 加密） |
| 备份加密 | 数据库备份文件 AES-256 加密后存储 |

---

## 9. 部署与运维方案

### 9.1 部署架构

```
┌─────────────────────────────────────────────────────────────┐
│                        CDN / OSS                            │
│                   (前端静态资源)                              │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                      Nginx 集群                              │
└─────────────────────────┬───────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────┐
│                  Spring Boot 应用集群                         │
│              ┌──────┐  ┌──────┐  ┌──────┐                   │
│              │ App1 │  │ App2 │  │ AppN │                   │
│              └──────┘  └──────┘  └──────┘                   │
└────┬──────────────────┬──────────────────┬──────────────────┘
     │                  │                  │
┌────▼─────┐   ┌───────▼──────┐   ┌───────▼──────┐  ┌──────────┐
│  Redis   │   │  RabbitMQ    │   │  PostgreSQL  │  │  MinIO   │
│ Sentinel │   │   Cluster    │   │  主从+Patroni│  │  对象存储 │
└──────────┘   └──────────────┘   └──────────────┘  └──────────┘
```

### 9.2 环境规划

| 环境 | 用途 | 配置 |
|------|------|------|
| DEV | 开发调试 | Docker Compose |
| TEST | 功能测试 | 单机 + 独立 DB |
| STAGING | 预发布验证 | 与生产同架构 |
| PROD | 生产环境 | 集群高可用 |

### 9.3 PostgreSQL 运维

| 项目 | 方案 |
|------|------|
| 高可用 | 主从复制 + Patroni 自动切换 |
| 备份 | 全量(每日) + WAL归档(实时) |
| 备份保留 | 增量 7 天 / 全量 30 天 |
| 连接池 | 应用侧 HikariCP per tenant + PgBouncer 代理 |
| 监控 | pg_stat_statements + Prometheus + Grafana |
| 存储 | 按租户独立表空间，便于配额管理 |

### 9.4 租户数据库运维

| 操作 | 方案 |
|------|------|
| 新建租户DB | RabbitMQ 异步触发 Flyway 迁移 |
| Schema升级 | Flyway 版本化，按租户滚动升级 |
| 数据迁移 | pg_dump/pg_restore |
| 容量监控 | 定时查 pg_database_size，超限告警 |
| 过期租户处理 | 30 天后自动归档（压缩备份后删 DB） |
| 连接池回收 | 空闲超过 1 小时的租户连接池自动销毁 |

### 9.5 租户初始化消息可靠性保障

| 项目 | 方案 |
|------|------|
| 消息确认 | 手动 ACK，业务处理成功后确认 |
| 重试策略 | 首次重试 10s，第二次 30s，第三次 1min，最多 3 次 |
| 死信队列 | 3 次重试失败后进入 DLQ，人工介入处理 |
| 幂等消费 | 基于 tenant_id 做幂等校验，重复消息不重复初始化 |
| 消息持久化 | Queue 和 Message 均设置 durable=true |
| 补偿机制 | 定时扫描订阅成功但数据库未初始化的租户，触发补偿初始化 |
| 人工介入 | DLQ 消息告警通知平台管理员，提供手动重试入口 |

### 9.6 监控告警

| 监控项 | 工具 | 告警条件 |
|--------|------|----------|
| 应用健康 | Actuator + Prometheus | 健康检查失败 |
| JVM | Micrometer | 堆内存 > 85%, GC > 500ms |
| API响应 | Grafana | P99 > 3s |
| 数据库连接 | HikariCP Metrics | 活跃 > 80% |
| 租户数据库 | 自定义指标 | 存储超限、连接池耗尽 |
| 订阅到期 | 定时扫描 | 到期前 7/3/1 天告警 |

### 9.6.1 性能指标与 SLA

| 指标 | 目标值 | 说明 |
|------|--------|------|
| API P95 响应时间 | < 500ms | 常规业务接口 |
| API P99 响应时间 | < 3s | 包含复杂报表查询 |
| 系统可用性 | 99.9% | 年度停机 < 8.76 小时 |
| RPO（恢复点目标） | < 5 分钟 | 基于 WAL 实时归档 |
| RTO（恢复时间目标） | < 30 分钟 | 基于 Patroni 自动切换 |
| 数据库查询 | < 200ms | 单表查询（非报表） |
| 租户连接池 | 单租户最大 20 连接 | 防止资源耗尽 |

### 9.7 测试策略

| 测试类型 | 覆盖范围 | 工具 |
|----------|----------|------|
| 单元测试 | Service 层核心逻辑，覆盖率 ≥ 80% | JUnit 5 + Mockito |
| 集成测试 | API 端到端测试，含多租户场景 | Testcontainers + REST Assured |
| 多租户测试 | 数据源切换、租户隔离、跨租户越权 | 自定义测试框架 |
| 性能测试 | 关键接口 P95/P99、并发用户数 | JMeter / k6 |
| 安全测试 | OWASP Top 10、SQL注入、XSS、越权 | OWASP ZAP |
| 财务对账 | 金额计算精度、汇率折算、核销闭环 | 自动化对账脚本 |

### 9.8 灾备方案

| 项目 | 方案 |
|------|------|
| 高可用 | Patroni 自动主从切换（RTO < 30s） |
| 跨区域灾备 | 异步流复制到备机房，延迟 < 5s |
| 数据恢复 | 全量恢复（pg_restore）+ 时间点恢复（PITR） |
| 灾备演练 | 每季度一次灾备切换演练 |
| 租户级恢复 | 单租户可独立从备份恢复，不影响其他租户 |
| 配置灾备 | 应用配置、Nginx 配置、Flyway 脚本纳入 Git 版本管理 |

---

## 10. 技术选型明细

### 10.1 后端依赖清单

| 依赖 | 版本 | 用途 |
|------|------|------|
| spring-boot-starter-web | 4.0.x | Web 框架 |
| spring-boot-starter-security | 4.0.x | 安全框架 |
| spring-boot-starter-data-redis | 4.0.x | Redis |
| spring-boot-starter-amqp | 4.0.x | RabbitMQ |
| spring-boot-starter-validation | 4.0.x | 参数校验 |
| spring-boot-starter-actuator | 4.0.x | 健康监控 |
| mybatis-plus-spring-boot3-starter | 3.5.9+ | ORM |
| postgresql | 42.7.x | PG 驱动 |
| flyway-core | 10.x | 数据库迁移 |
| jjwt-api | 0.12.x | JWT |
| hutool-all | 5.8.x | 工具类库 |
| mapstruct | 1.6.x | 对象映射 |
| easyexcel | 4.x | Excel 导入导出 |
| openpdf | 2.x | 提单/报表 PDF 生成 |
| minio | 8.x | 对象存储客户端 |
| springdoc-openapi | 2.x | API 文档 |
| micrometer-registry-prometheus | 1.14.x | 指标采集 |

### 10.2 前端依赖清单

| 依赖 | 版本 | 用途 |
|------|------|------|
| vue | 3.5+ | 前端框架 |
| vue-router | 4.x | 路由 |
| pinia | 3.x | 状态管理 |
| element-plus | 2.9+ | UI 组件 |
| axios | 1.x | HTTP |
| @vueuse/core | 12.x | 组合式工具 |
| echarts + vue-echarts | 5.x / 6.x | 图表 |
| exceljs | 4.x | Excel 处理 |
| jspdf + jspdf-autotable | 最新 | PDF 生成 |
| html2canvas | 1.x | 截图打印 |
| dayjs | 1.x | 日期 |
| nprogress | 0.2.x | 进度条 |
| sass | 1.x | 样式预处理 |
| typescript | 5.x | 类型 |
| vite | 6.x | 构建 |

### 10.3 中间件清单

| 中间件 | 版本 | 用途 |
|--------|------|------|
| PostgreSQL | 17+ | 主数据库 |
| Redis | 7.x | 缓存/会话/限流 |
| RabbitMQ | 4.x | 异步租户初始化、消息通知 |
| Nginx | 1.26+ | 反向代理/负载均衡 |
| MinIO | 最新 | 订单附件、提单附件、发票扫描件存储 |

---

## 11. 缓存策略设计

### 11.1 缓存对象与 TTL

| 缓存对象 | Redis Key 格式 | TTL | 说明 |
|----------|---------------|-----|------|
| 租户信息 | `tenant:{tenantId}:info` | 24h | 租户基础信息、订阅状态 |
| 用户权限 | `tenant:{tenantId}:user:{userId}:perms` | 30min | 用户权限列表（菜单+按钮） |
| 用户角色 | `tenant:{tenantId}:user:{userId}:roles` | 30min | 用户角色列表 |
| 数据范围 | `tenant:{tenantId}:role:{roleId}:scope` | 30min | 角色数据范围配置 |
| 港口列表 | `tenant:{tenantId}:ports` | 24h | 港口基础数据（变更少） |
| 币种列表 | `tenant:{tenantId}:currencies` | 24h | 币种基础数据 |
| 最新汇率 | `tenant:{tenantId}:rate:{from}:{to}` | 1h | 汇率缓存 |
| 费用项目 | `tenant:{tenantId}:charge-items` | 24h | 费用项目基础数据 |
| 在线用户 | `tenant:{tenantId}:online:{userId}` | 15min | 用户在线状态（心跳续期） |
| Token黑名单 | `auth:blacklist:{jti}` | Token剩余有效期 | 强制下线/登出 |
| 编号序列 | `seq:{prefix}:{tenantId}:{monthKey}` | 90d | 业务编号自增序列 |
| 幂等Key | `idempotent:{tenantId}:{key}` | 24h | 幂等性校验 |

### 11.2 缓存一致性策略

| 策略 | 适用场景 | 说明 |
|------|----------|------|
| Cache-Aside | 基础数据（港口、币种、费用项） | 读时缓存，写时删除缓存 |
| Write-Through | 用户权限、角色 | 更新时同步写缓存+DB |
| 定时刷新 | 汇率数据 | 定时任务更新缓存 |

### 11.3 缓存防护

| 风险 | 防护方案 |
|------|----------|
| 缓存穿透 | 布隆过滤器 + 空值缓存（TTL 5min） |
| 缓存击穿 | 热点数据互斥锁（Redis SETNX） |
| 缓存雪崩 | TTL 加随机偏移（±10%），多级缓存 |
| 缓存预热 | 租户初始化时预加载基础数据缓存 |

---

> 文档结束。本文档基于 SYSTRANS 国际货运代理业务模型，整合 SaaS 多租户/订阅体系，作为系统设计阶段产出，后续开发中可根据实际情况调整。
