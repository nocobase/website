### 🚀 优化

- **[工作流]** 通过为 `executions(key, id)` 建立联合索引、将 `executions:list` 收窄为非 JSON 标量字段、去除画布执行历史多余的 `appends[]=workflow` 并跳过执行记录切换下拉框的 `COUNT` 查询，优化工作流执行历史的加载速度。 ([#12232](https://github.com/nocobase/nocobase/pull/12232))

### 🐛 修复

- **[client-v2]** 修复未开启全局界面配置时，审批表单的子表格弹窗中无法配置区块的问题。 ([#12233](https://github.com/nocobase/nocobase/pull/12233))

- **[cache]** 修复 Redis 缓存创建过多连接，以及 Redis 断开缓存连接时可能导致应用崩溃的问题。 ([#12260](https://github.com/nocobase/nocobase/pull/12260))

- **[自定义变量]** 仅在菜单和页面标签页的徽章编辑器中提供聚合变量的创建和选择入口。其他位置已保存的引用仍可正常使用。 ([#12174](https://github.com/nocobase/nocobase/pull/12174))

- **[数据表: SQL]** SQL 表预览和保存时会检查更多受限关键字，字段名、文本和注释中包含这些关键字也会被拦截。 ([#12190](https://github.com/nocobase/nocobase/pull/12190))

- **[部门]** 修复在部门管理中搜索并选中用户后，部门信息和成员数量显示异常的问题。 ([#12264](https://github.com/nocobase/nocobase/pull/12264))

