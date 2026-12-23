### 🚀 优化

- **[client]** 经典客户端的「添加菜单项」下拉菜单中，页面选项统一显示为「页面」，点击后创建 v2 页面。 ([#12351](https://github.com/nocobase/nocobase/pull/12351))

### 🐛 修复

- **[client-v2]** 修复关闭全局界面配置后，在审批表单中配置「子表格（弹窗编辑）」时表头缺少「字段」按钮的问题。 ([#12428](https://github.com/nocobase/nocobase/pull/12428))

- **[前端流引擎]** 修复在未刷新的编辑窗口中保存字段或布局设置，可能导致已删除的区块重新出现且字段缺失的问题。 ([#12413](https://github.com/nocobase/nocobase/pull/12413))

- **[操作：导入记录]** 导入 Excel 时数据库拒绝某一行，错误信息现在显示失败的行范围，而不是错误的行号。 ([#12290](https://github.com/nocobase/nocobase/pull/12290))

- **[AI 员工]** 修复了 AI 聊天框区块中点击报告无法打开预览的问题。同一区块生成新报告时保留当前选中的报告。修复了流式消息导致图表反复渲染、切换版本时短暂显示旧版 HTML 的问题。 ([#12451](https://github.com/nocobase/nocobase/pull/12451))

- **[版本控制]** 创建版本的默认快捷键改为 Windows 和 Linux 上的 Ctrl+Alt+V、macOS 上的 ⌘⌥V。除原默认组合外，已保存的自定义快捷键保持不变。
参考文档：[版本控制](https://github.com/nocobase/nocobase/blob/1664e2a2183bffe8fedfb536a0507b674aefd554/docs/docs/cn/ops-management/version-control/index.md)
- **[操作：导入记录 Pro]**
  - Excel 异步导入无法确定具体出错行时，现会显示失败批次的行号范围，并修正后续批次的起始行号。

  - 修复部分 XLSX 文件中工作表数据排在工作簿设置之前时，异步导入失败的问题。

- **[工作流：审批]** 从待办中心发起审批或新建草稿时，需要具备目标数据表的新增权限。审批通过后才保存数据的流程也适用此规则。
参考文档：[审批](https://github.com/nocobase/nocobase/blob/v2.2.63/docs/docs/cn/workflow/triggers/approval.md)
