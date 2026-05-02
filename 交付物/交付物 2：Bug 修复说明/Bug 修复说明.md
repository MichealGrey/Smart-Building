## Bug 修复说明（模块 D）

修复后的文件位于smart-building-app/src/components/bugs/DeviceAlertPanel.tsx

### Bug D1：fetchAlerts useCallback 依赖缺失

- **问题现象**：切换楼栋后告警列表不更新，始终显示初始楼栋的告警
- **根因分析**：useCallback 的依赖数组为 \[]，缺少 buildingId，导致函数闭包捕获了初始值
- **修复方法**：将依赖改为 \[buildingId]，并使用 API 函数替代直接 fetch

### Bug D2：自动刷新 setInterval 未清理

- **问题现象**：组件卸载后仍有后台请求发出，多次开关自动刷新后 interval 叠加
- **根因分析**：useEffect 中 setInterval 没有返回 cleanup 函数
- **修复方法**：useEffect 返回 `() => clearInterval(timer)`

### Bug D3：handleAcknowledge 直接修改 state

- **问题现象**：点击"确认"后 UI 不更新，告警仍显示为未确认
- **根因分析**：`alert.acknowledged = true` 直接 mutate 了 state 对象；`setAlerts(alerts)` 传入同一引用，React 不触发重渲染
- **修复方法**：使用 `setAlerts(prev => prev.map(a => a.id === alertId ? {...a, acknowledged: true} : a))` 不可变更新

