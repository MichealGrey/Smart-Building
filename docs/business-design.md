# 智慧空间设备监控与 AI 工单助手 - 业务概要设计文档

> 项目代号：Smart-Building
> 版本：v1.0
> 日期：2026-05-01
> 状态：待确认

---

## 1. 项目概述

### 1.1 业务背景

"星汇智慧产业园"拥有 5 栋楼宇、约 150 台受监控设备（电梯、空调、水泵、照明、消防等）。运维团队需要一个 Web 管理系统来实时查看设备状态、处理告警、管理维修工单，并通过 AI 助手用自然语言快速查询设备信息和创建工单。

### 1.2 项目目标

| 目标 | 描述 |
|------|------|
| 设备实时监控 | 提供按楼栋维度的设备状态查看、筛选、详情查看能力 |
| 工单全生命周期管理 | 支持工单创建、状态流转（待派单-已派单-处理中-已完成） |
| AI 智能助手 | 通过自然语言交互，自动调用工具查询设备/告警/创建工单 |
| 代码质量保障 | Bug 修复能力验证 + 单元测试覆盖关键逻辑 |

### 1.3 技术选型

| 项目 | 选择 | 理由 |
|------|------|------|
| 前端框架 | React 18 + TypeScript | 题目强制要求 |
| UI 组件库 | Ant Design 5 | 表格/表单/弹窗/抽屉开箱即用，与线框图高度匹配 |
| 状态管理 | Zustand | 极简 API、零 Provider、TS 友好、Bundle 小 |
| 构建工具 | Vite | 题目推荐，HMR 极快 |
| 包管理器 | pnpm | 题目推荐 |
| 测试框架 | Vitest + React Testing Library | 与 Vite 原生集成，零配置 |
| Mock API | Express（已提供） | 题目附件，开箱即用 |

---

## 2. 系统架构

### 2.1 整体架构

```
+-------------------------------------------------------------+
|                    Frontend (React)                          |
|  +----------+  +----------+  +---------------------+       |
|  |Dashboard |  |WorkOrder |  |   AI Chat Panel     |       |
|  |  Page    |  |  Page    |  | (Tool Calling)      |       |
|  +----+-----+  +----+-----+  +--------+------------+       |
|       |              |                  |                    |
|  +----v--------------v------------------v---------------+   |
|  |              Zustand Stores                           |   |
|  |  buildingStore | deviceStore | woStore | chatStore   |   |
|  +---------------------+--------------------------------+   |
|                        |                                    |
|  +---------------------v--------------------------------+   |
|  |              API Layer (client.ts)                     |   |
|  +---------------------+--------------------------------+   |
+------------------------+------------------------------------+
                         | HTTP
+------------------------v------------------------------------+
|              Mock API Server (Express:3001)                 |
|  /api/buildings  /api/devices  /api/alerts                 |
|  /api/work-orders  /api/chat                               |
+-------------------------------------------------------------+
```

### 2.2 前端分层

| 层次 | 职责 | 目录 |
|------|------|------|
| Pages | 页面级组件，组装子组件 | src/pages/ |
| Components | 通用/业务组件 | src/components/ |
| Stores | 状态管理（Zustand） | src/stores/ |
| API | 后端接口封装 | src/api/ |
| Types | TypeScript 类型定义 | src/types/ |
| Utils | 常量与工具函数 | src/utils/ |

---

## 3. 项目结构

```
smart-building-app/
+-- src/
|   +-- api/
|   |   +-- client.ts              # fetch 封装
|   |   +-- devices.ts             # 设备相关 API
|   |   +-- alerts.ts              # 告警相关 API
|   |   +-- workOrders.ts          # 工单相关 API
|   |   +-- chat.ts                # Chat API + Tool Calling
|   +-- stores/
|   |   +-- useBuildingStore.ts    # 楼栋选择 + 筛选
|   |   +-- useDeviceStore.ts      # 设备列表 + 详情
|   |   +-- useWorkOrderStore.ts   # 工单列表 + CRUD
|   |   +-- useChatStore.ts        # AI 对话历史
|   +-- components/
|   |   +-- Layout/
|   |   |   +-- AppLayout.tsx      # 三栏整体布局
|   |   |   +-- Sidebar.tsx        # 左侧栏
|   |   |   +-- AIChatPanel.tsx    # 右侧栏 AI 助手
|   |   +-- StatusTag/index.tsx    # 状态标签
|   +-- pages/
|   |   +-- Dashboard/
|   |   |   +-- index.tsx          # 设备看板页面
|   |   |   +-- StatsOverview.tsx  # 统计概览
|   |   |   +-- DeviceTable.tsx    # 设备列表
|   |   |   +-- DeviceDetailDrawer.tsx  # 设备详情
|   |   +-- WorkOrders/
|   |   |   +-- index.tsx          # 工单管理页面
|   |   |   +-- WorkOrderTable.tsx # 工单列表
|   |   |   +-- CreateWorkOrderModal.tsx  # 创建工单
|   |   |   +-- WorkOrderDetail.tsx      # 工单详情
|   |   +-- Chat/
|   |       +-- ChatMessages.tsx   # 对话消息列表
|   |       +-- ChatInput.tsx      # 输入框
|   |       +-- ToolCallCard.tsx   # 工具调用卡片
|   +-- components/bugs/
|   |   +-- DeviceAlertPanel.tsx   # 修复后的告警面板
|   +-- types/index.ts            # 全局类型定义
|   +-- utils/constants.ts        # 常量
|   +-- App.tsx
|   +-- main.tsx
+-- __tests__/
|   +-- stores/useDeviceStore.test.ts
|   +-- components/DeviceAlertPanel.test.tsx
|   +-- api/chat.test.ts
|   +-- setup.ts
+-- index.html
+-- vite.config.ts
+-- tsconfig.json
+-- package.json
+-- vitest.config.ts
```

---

## 4. 模块设计

### 4.1 模块 A：设备状态看板

#### 功能清单

| 功能 | 组件 | 描述 |
|------|------|------|
| 楼栋选择器 | Sidebar | 左侧栏列出 5 栋楼，点击切换当前楼栋 |
| 状态筛选 | Sidebar | Radio 组：全部/正常/告警/故障/离线 |
| 类型筛选 | DeviceTable | Select 下拉：全部/电梯/空调/水泵/照明/消防 |
| 统计概览 | StatsOverview | 顶部 5 张卡片，显示各类型设备数量及状态计数 |
| 设备列表 | DeviceTable | Ant Design Table，展示名称/楼层/类型/状态 |
| 设备详情 | DeviceDetailDrawer | Ant Design Drawer，展示设备信息 + 最近告警 |

#### 数据流

```
用户选择楼栋 -> useBuildingStore.setSelectedBuildingId("B1")
    -> useDeviceStore.fetchDevices(buildingId, status, type)
    -> API: GET /api/devices?buildingId=B1
    -> 更新 deviceList / statsOverview
```

#### 关键交互

- 选择楼栋 -> 设备列表立即刷新
- 状态/类型筛选 -> API 参数过滤
- 点击设备行 -> Drawer 打开，调用 GET /api/devices/:id 获取详情+告警
- 详情页"创建工单"按钮 -> 跳转工单管理，预填关联设备

---

### 4.2 模块 B：工单管理

#### 功能清单

| 功能 | 组件 | 描述 |
|------|------|------|
| 工单列表 | WorkOrderTable | Ant Design Table：编号/标题/状态/优先级/时间 |
| 状态筛选 | WorkOrderTable | Select 下拉：全部/待派单/已派单/处理中/已完成 |
| 创建工单 | CreateWorkOrderModal | Modal 弹窗表单：标题/描述/关联设备/优先级 |
| 工单详情 | WorkOrderDetail | 展开行或 Drawer，含状态流转按钮 |
| 状态推进 | WorkOrderDetail | 按钮触发 PATCH /api/work-orders/:id |

#### 状态流转规则

```
pending -> assigned -> in_progress -> completed
```

- 只允许推进到下一状态，不允许跳步或回退
- 非法流转时 API 返回 422，前端展示错误提示

#### 表单校验规则

| 字段 | 规则 |
|------|------|
| 标题 | 必填，1-100 字符 |
| 描述 | 选填，最大 500 字符 |
| 关联设备 | 必填，下拉选择 |
| 优先级 | 必填，默认"中" |

---

### 4.3 模块 C：AI 助手对话

#### 功能清单

| 功能 | 组件 | 描述 |
|------|------|------|
| 聊天界面 | AIChatPanel | 右侧栏，可折叠（默认收起），约 360px 宽 |
| 消息列表 | ChatMessages | 对话气泡，区分用户/AI/工具调用卡片 |
| 输入框 | ChatInput | 文本输入 + 发送按钮，Enter 发送 |
| 工具卡片 | ToolCallCard | 展示调用工具名/参数/返回结果数 |
| Tool Calling | chat.ts | 核心循环逻辑 |

#### Tool Calling 流程

```
用户输入 -> POST /api/chat { messages }
    |
收到响应
    +-- content 有值 -> 直接展示文本回复
    +-- content 为 null + tool_calls -> 进入工具调用循环
            |
        展示 ToolCallCard（正在查询...）
            |
        根据 function.name 分发：
        +-- query_devices      -> GET /api/devices?...
        +-- query_alerts       -> GET /api/alerts?...
        +-- create_work_order  -> POST /api/work-orders
            |
        将工具结果追加为 role:tool 消息
            |
        再次 POST /api/chat { messages + tool_calls + tool.result }
            |
        收到最终文本回复 -> 展示给用户
```

#### 错误处理策略

| 场景 | 处理方式 |
|------|---------|
| Chat API 网络错误 | 展示"请求失败，请稍后重试"红色提示 |
| 工具调用 API 失败 | 将错误信息作为 tool result 发回 LLM |
| LLM 返回格式异常 | try-catch 捕获，展示"AI 回复异常" |
| 快速连续发送 | 请求期间禁用发送按钮，防止竞态 |

---

### 4.4 模块 D：Bug 修复

#### Bug D1：fetchAlerts 的 useCallback 依赖缺失

- **问题现象**：切换楼栋后告警列表不更新，始终显示初始楼栋的告警
- **根因分析**：useCallback 的依赖数组为 []，缺少 buildingId，导致函数闭包捕获了初始值
- **修复方法**：将依赖改为 [buildingId]

#### Bug D2：自动刷新 setInterval 未清理

- **问题现象**：组件卸载后仍有后台请求发出，多次开关自动刷新后 interval 叠加
- **根因分析**：useEffect 中 setInterval 没有返回 cleanup 函数
- **修复方法**：返回 () => clearInterval(timer)

#### Bug D3：handleAcknowledge 直接修改 state

- **问题现象**：点击"确认"后 UI 不更新，告警仍显示为未确认
- **根因分析**：alert.acknowledged = true 直接 mutate 了 state 对象；setAlerts(alerts) 传入同一引用，React 不触发重渲染
- **修复方法**：使用 setAlerts(prev => prev.map(...)) 不可变更新

---

## 5. API 接口映射

| 前端 Store | API 端点 | 方法 | 用途 |
|-----------|---------|------|------|
| buildingStore | /api/buildings | GET | 获取楼栋列表 |
| deviceStore | /api/devices | GET | 设备列表（含筛选） |
| deviceStore | /api/devices/:id | GET | 设备详情 + 告警 |
| deviceStore | /api/alerts | GET | 告警列表 |
| deviceStore | /api/alerts/:id/ack | POST | 确认告警 |
| woStore | /api/work-orders | GET | 工单列表 |
| woStore | /api/work-orders | POST | 创建工单 |
| woStore | /api/work-orders/:id | PATCH | 更新工单状态 |
| chatStore | /api/chat | POST | AI 对话 |

---

## 6. 状态管理设计

### 6.1 Store 划分

| Store | 状态域 | 关键 State | 关键 Actions |
|-------|--------|-----------|-------------|
| useBuildingStore | 楼栋选择 | selectedId, buildings[] | fetchBuildings, selectBuilding |
| useDeviceStore | 设备+告警 | devices[], currentDevice, alerts[] | fetchDevices, fetchDeviceDetail, fetchAlerts |
| useWorkOrderStore | 工单 | workOrders[], statusFilter | fetchWorkOrders, createWorkOrder, advanceStatus |
| useChatStore | AI 对话 | messages[], loading, toolCallStatus | sendMessage, executeToolCall, appendMessage |

### 6.2 Zustand 选型理由

1. **零 Provider**：不需要在 App 根组件包裹 Provider，直接 useStore() 调用
2. **按需渲染**：通过 selector 订阅，只有选中 state 变化时才触发重渲染
3. **独立 Store**：4 个业务域天然独立，避免 Context 嵌套和重渲染问题
4. **中间件支持**：可选用 devtools 中间件调试状态变化
5. **Bundle 小**：约 1KB gzipped，对项目零负担

---

## 7. UI/UX 设计要点

### 7.1 整体布局（贴合 wireframes.md）

```
+-------------------------------------------------------------+
|  星汇智慧空间    [设备看板] [工单管理]           [AI助手]     |
+----------+------------------------------+-------------------+
|          |                              |                   |
| 200px    |        auto                  |   360px (可折叠)  |
| 楼栋选择  |    主内容区                   |   AI 助手         |
| 状态筛选  |                              |                   |
+----------+------------------------------+-------------------+
```

- 顶部导航栏：Logo + Tab 切换 + AI 助手开关按钮
- 左侧栏固定 200px：楼栋列表 + 状态筛选 Radio
- 主内容区自适应
- AI 右侧栏默认收起，点击展开 360px
- 最小支持宽度 1280px

### 7.2 状态标签配色

| 状态 | Ant Design Tag 颜色 | 标签文本 |
|------|---------------------|---------|
| normal | green | 正常 |
| warning | orange | 告警 |
| fault | red | 故障 |
| offline | default | 离线 |

### 7.3 优先级标签配色

| 优先级 | Ant Design Tag 颜色 | 标签文本 |
|--------|---------------------|---------|
| high | red | 高 |
| medium | orange | 中 |
| low | blue | 低 |

---

## 8. 非功能需求

| 需求 | 标准 |
|------|------|
| 构建无报错 | pnpm build 零错误 |
| TypeScript 严格模式 | strict: true，无 any |
| 测试覆盖 | 至少 3 个组件/函数，测试场景有意义 |
| 最小宽度 | 1280px |
| 响应式 | 不要求移动端适配 |
| 错误处理 | API 失败不白屏/不静默 |

---

## 9. 交付物清单

| # | 交付物 | 说明 |
|---|--------|------|
| 1 | 可运行前端项目 | git 仓库，pnpm install && pnpm dev 可启动 |
| 2 | Bug 修复说明 | 每个 bug：现象-根因-修复 |
| 3 | 单元测试 | 3+ 组件/函数覆盖 |
| 4 | 设计说明 | 项目结构/状态管理/Tool Calling/权衡 |
| 5 | AI 工具使用记录 | 对话日志或使用总结 |
