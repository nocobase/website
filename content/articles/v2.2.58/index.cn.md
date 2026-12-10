### 🎉 新特性

- **[client-v2]** 移动端页面支持添加「设置」区块，用户可以在页面内切换可用角色和注销登录。 ([#11952](https://github.com/nocobase/nocobase/pull/11952))
参考文档：[移动端布局](https://docs.nocobase.com/cn/interface-builder/ui-layout/mobile)
### 🚀 优化

- **[数据表：连接外部数据（FDW）（已弃用）]** 数据表插件「连接外部数据（FDW）」已弃用，仅在已启用该插件的应用中显示。 ([#11974](https://github.com/nocobase/nocobase/pull/11974))
参考文档：[连接外部数据（FDW）](https://docs-cn.nocobase.com/handbook/collection-fdw)
### 🐛 修复

- **[工作流]** 新版移动端底部导航支持添加流程待办，显示待处理数量，并可分别查看待处理和已完成的审批。 ([#11927](https://github.com/nocobase/nocobase/pull/11927))

- **[数据表: SQL]** 修复修改数据表配置或同步字段时可能意外更改已保存 SQL 语句的问题。 ([#11976](https://github.com/nocobase/nocobase/pull/11976))

- **[前端流引擎]** 修复关系字段下拉选择将已加载的记录保存到页面配置中的问题 ([#11923](https://github.com/nocobase/nocobase/pull/11923))

- **[AI 员工]** 修复启用 AI 插件时，在 PostgreSQL 上覆盖还原 MCP 客户端失败的问题。 ([#11928](https://github.com/nocobase/nocobase/pull/11928))

- **[工作流：审批]** 审批详情可按移动预览框的实际宽度展示，处理状态和审批进度均可完整查看。

