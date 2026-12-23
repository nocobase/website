### 🐛 修复

- **[client-v2]**
  - 设置中心搜索改用 Ctrl+K（macOS 上为 ⌘K），可以继续用 Ctrl+F（macOS 上为 ⌘F）在当前页面查找文字。 ([#12420](https://github.com/nocobase/nocobase/pull/12420))
参考文档：[版本控制](https://github.com/nocobase/nocobase/blob/7602d14235295cc0d908c400bdbd0a8cf6e4c7c5/docs/docs/cn/ops-management/version-control/index.md)
  - 修复关闭全局界面配置后，在审批表单中配置「子表格（弹窗编辑）」时表头缺少「字段」按钮的问题。 ([#12428](https://github.com/nocobase/nocobase/pull/12428))

- **[操作：导入记录]** 导入 Excel 时数据库拒绝某一行，错误信息现在显示失败的行范围，而不是错误的行号。 ([#12290](https://github.com/nocobase/nocobase/pull/12290))

- **[前端流引擎]** 修复在未刷新的编辑窗口中保存字段或布局设置，可能导致已删除的区块重新出现且字段缺失的问题。 ([#12413](https://github.com/nocobase/nocobase/pull/12413))

- **[操作：导入记录 Pro]**
  - Excel 异步导入无法确定具体出错行时，现会显示失败批次的行号范围，并修正后续批次的起始行号。

  - 修复部分 XLSX 文件中工作表数据排在工作簿设置之前时，异步导入失败的问题。

- **[版本控制]** 创建版本的默认快捷键改为 Windows 和 Linux 上的 Ctrl+Alt+V、macOS 上的 ⌘⌥V。除原默认组合外，已保存的自定义快捷键保持不变。
参考文档：[版本控制](https://github.com/nocobase/nocobase/blob/1664e2a2183bffe8fedfb536a0507b674aefd554/docs/docs/cn/ops-management/version-control/index.md)
