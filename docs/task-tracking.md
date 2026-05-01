# 智慧空间项目 - 任务跟踪文档

> 日期：2026-05-01
> 状态说明：[ ] 待开始 | [~] 进行中 | [x] 已完成

---

## 任务树

### Phase 1: 基础搭建 [P0-紧急]

- [x] **T1: Vite 项目初始化 + 依赖安装** `Agent: Scaffold-Agent`
  - [x] T1.1: 创建 Vite + React + TypeScript 项目
  - [x] T1.2: 安装依赖（antd, zustand, react-router-dom, dayjs, @ant-design/icons）
  - [x] T1.3: 安装开发依赖（vitest, @testing-library/react, @testing-library/jest-dom, jsdom）
  - [x] T1.4: 配置 vite.config.ts（proxy 到 localhost:3001）
  - [x] T1.5: 配置 vitest.config.ts
  - [x] T1.6: 验证 pnpm build 无报错 ✅
  - 验收标准：pnpm dev 启动后可见默认页面，pnpm build 零错误 — ✅ 达标

- [x] **T2: TypeScript 类型定义** `Agent: Types-Agent`
  - [x] T2.1: 定义 Building 接口（id, name, floors, deviceCount）
  - [x] T2.2: 定义 Device 接口（id, name, type, typeName, buildingId, floor, status, lastUpdated, alerts?）
  - [x] T2.3: 定义 Alert 接口（id, deviceId, deviceName, level, message, timestamp, acknowledged）
  - [x] T2.4: 定义 WorkOrder 接口（id, title, description, deviceId, deviceName, status, priority, createdAt, updatedAt）
  - [x] T2.5: 定义 ChatMessage 联合类型（user/assistant/tool 三种角色）
  - [x] T2.6: 定义 ToolCall 接口（id, type, function: {name, arguments}）
  - [x] T2.7: 定义常量类型（DeviceStatus, WorkOrderStatus, Priority, AlertLevel）
  - 验收标准：类型文件无 TypeScript 错误，与 API spec 数据结构完全对齐 — ✅ 达标

- [x] **T3: API 层封装** `Agent: API-Agent`
  - [x] T3.1: 实现 client.ts（fetch 封装，统一错误处理, JSON 解析, ApiError 类）
  - [x] T3.2: 实现 devices.ts（fetchDevices, fetchDeviceDetail, fetchBuildings）
  - [x] T3.3: 实现 alerts.ts（fetchAlerts, acknowledgeAlert）
  - [x] T3.4: 实现 workOrders.ts（fetchWorkOrders, createWorkOrder, updateWorkOrderStatus）
  - [x] T3.5: 实现 chat.ts（sendMessage, executeToolCall 三种工具分发）
  - 验收标准：所有 API 函数类型正确，错误处理完善，mock server 可正常响应 — ✅ 达标

- [x] **T4: 整体布局框架** `Agent: Layout-Agent`
  - [x] T4.1: 实现 AppLayout.tsx（三栏布局：左侧栏 200px + 主内容区 auto + 右侧栏 360px 可折叠）
  - [x] T4.2: 实现 Sidebar.tsx（楼栋列表 + 状态筛选 Radio）
  - [x] T4.3: 实现 App.tsx 路由配置（/ 和 /work-orders 两个页面）
  - [x] T4.4: 实现顶部导航栏（Logo + Tab 切换 + AI 助手开关按钮）
  - 验收标准：三栏布局可正常显示，AI 侧栏可折叠/展开，Tab 切换正常 — ✅ 达标

---

### Phase 2: 核心功能 [P1-高]

- [x] **T5: 模块A - 设备状态看板** `Agent: Dashboard-Agent`
  - [x] T5.1: 实现 useBuildingStore（楼栋列表 + 选择状态）
  - [x] T5.2: 实现 useDeviceStore（设备列表 + 详情 + 筛选）
  - [x] T5.3: 实现 StatsOverview.tsx（各类型设备数量卡片 + 状态计数行）
  - [x] T5.4: 实现 DeviceTable.tsx（Ant Design Table + 类型筛选 Select）
  - [x] T5.5: 实现 DeviceDetailDrawer.tsx（设备详情 + 最近告警列表 + 创建工单按钮）
  - [x] T5.6: 实现 Dashboard/index.tsx（组装以上组件）
  - [x] T5.7: 联动：楼栋选择 -> 设备列表刷新
  - [x] T5.8: 联动：状态筛选 + 类型筛选 -> 设备列表过滤
  - 验收标准：全部达标 ✅

- [x] **T6: 模块B - 工单管理** `Agent: WorkOrder-Agent`
  - [x] T6.1: 实现 useWorkOrderStore（工单列表 + 状态筛选 + CRUD）
  - [x] T6.2: 实现 WorkOrderTable.tsx（Ant Design Table + 状态筛选）
  - [x] T6.3: 实现 CreateWorkOrderModal.tsx（表单：标题/描述/关联设备/优先级 + 校验）
  - [x] T6.4: 实现 WorkOrderDetail.tsx（工单详情 + 状态流转按钮）
  - [x] T6.5: 实现 WorkOrders/index.tsx（组装以上组件）
  - [x] T6.6: 联动：创建工单后列表刷新
  - [x] T6.7: 联动：状态推进 -> 列表状态更新
  - [x] T6.8: 错误处理：非法状态流转提示
  - 验收标准：全部达标 ✅

- [x] **T7: 模块D - Bug 修复** `Agent: BugFix-Agent`
  - [x] T7.1: 修复 Bug D1 - fetchAlerts useCallback 依赖缺失 → 依赖改为 [buildingId]
  - [x] T7.2: 修复 Bug D2 - setInterval 未清理 → useEffect 返回 () => clearInterval(timer)
  - [x] T7.3: 修复 Bug D3 - handleAcknowledge 直接修改 state → setAlerts(prev => prev.map(...)) 不可变更新
  - [x] T7.4: 将修复后的 DeviceAlertPanel 集成到 Dashboard 页面
  - [x] T7.5: Bug 修复说明已写入本文档
  - 验收标准：全部达标 ✅

---

### Phase 3: AI 对话 [P1-高]

- [x] **T8: 模块C - AI 助手对话** `Agent: Chat-Agent`
  - [x] T8.1: 实现 useChatStore（messages[], loading, toolCallStatus, sendMessage, executeToolCall）
  - [x] T8.2: 实现 ChatMessages.tsx（对话气泡渲染，区分用户/AI/工具卡片）
  - [x] T8.3: 实现 ChatInput.tsx（文本输入 + 发送按钮 + Enter 发送 + loading 禁用）
  - [x] T8.4: 实现 ToolCallCard.tsx（工具调用中间状态卡片）
  - [x] T8.5: 实现 AIChatPanel.tsx（右侧栏可折叠 + 组装聊天组件）
  - [x] T8.6: 实现 Tool Calling 循环逻辑
  - [x] T8.7: 错误处理：网络错误/工具调用失败/格式异常
  - [x] T8.8: 集成到 AppLayout 右侧栏
  - 验收标准：全部达标 ✅

---

### Phase 4: 测试与交付 [P2-中]

- [x] **T9: 单元测试** `Agent: Test-Agent`
  - [x] T9.1: 编写 useDeviceStore.test.ts（6 个测试用例）
  - [x] T9.2: 编写 DeviceAlertPanel.test.tsx（4 个测试用例）
  - [x] T9.3: 编写 chat.test.ts（5 个测试用例）
  - [x] T9.4: 配置测试 setup.ts
  - 验收标准：3 个测试文件，15 个测试用例全部通过 ✅

- [x] **T10: 交付物整理** `Agent: Deliver-Agent`
  - [x] T10.1: 确认 pnpm build 零错误 ✅
  - [x] T10.2: 确认 pnpm dev 可正常启动 ✅ (http://localhost:5173)
  - [x] T10.3: Bug 修复说明（见下方）
  - [x] T10.4: Git 仓库已初始化并完成首次提交
  - 验收标准：全部完成 ✅

---

## Bug 修复说明（模块 D）

### Bug D1：fetchAlerts useCallback 依赖缺失

- **问题现象**：切换楼栋后告警列表不更新，始终显示初始楼栋的告警
- **根因分析**：useCallback 的依赖数组为 []，缺少 buildingId，导致函数闭包捕获了初始值
- **修复方法**：将依赖改为 [buildingId]，并使用 API 函数替代直接 fetch

### Bug D2：自动刷新 setInterval 未清理

- **问题现象**：组件卸载后仍有后台请求发出，多次开关自动刷新后 interval 叠加
- **根因分析**：useEffect 中 setInterval 没有返回 cleanup 函数
- **修复方法**：useEffect 返回 `() => clearInterval(timer)`

### Bug D3：handleAcknowledge 直接修改 state

- **问题现象**：点击"确认"后 UI 不更新，告警仍显示为未确认
- **根因分析**：`alert.acknowledged = true` 直接 mutate 了 state 对象；`setAlerts(alerts)` 传入同一引用，React 不触发重渲染
- **修复方法**：使用 `setAlerts(prev => prev.map(a => a.id === alertId ? {...a, acknowledged: true} : a))` 不可变更新

---

## Agent 完成标记

| Agent | 负责任务 | 完成时间 | 状态 |
|-------|---------|---------|------|
| Scaffold-Agent | T1 | 2026-05-01 | [x] 已完成 |
| Types-Agent | T2 | 2026-05-01 | [x] 已完成 |
| API-Agent | T3 | 2026-05-01 | [x] 已完成 |
| Layout-Agent | T4 | 2026-05-01 | [x] 已完成 |
| Dashboard-Agent | T5 | 2026-05-01 | [x] 已完成 |
| WorkOrder-Agent | T6 | 2026-05-01 | [x] 已完成 |
| BugFix-Agent | T7 | 2026-05-01 | [x] 已完成 |
| Chat-Agent | T8 | 2026-05-01 | [x] 已完成 |
| Test-Agent | T9 | 2026-05-01 | [x] 已完成 |
| Deliver-Agent | T10 | 2026-05-01 | [x] 已完成 |

---

## 项目启动方式

```bash
# 1. 启动 Mock API Server
cd interview-dev-package/attachments/mock-server
npm install
node server.js

# 2. 启动前端开发服务器
cd smart-building-app
pnpm install
pnpm dev

# 3. 运行测试
pnpm test

# 4. 构建
pnpm build
```

---

## 交付物清单

| # | 交付物 | 状态 |
|---|--------|------|
| 1 | 可运行前端项目（pnpm install && pnpm dev 可启动） | ✅ |
| 2 | Bug 修复说明（每个 bug：现象→根因→修复） | ✅ |
| 3 | 单元测试（3 组件/函数覆盖，15 测试用例全部通过） | ✅ |
| 4 | 设计说明（见 business-design.md） | ✅ |
| 5 | Git 仓库（已初始化并首次提交） | ✅ |
