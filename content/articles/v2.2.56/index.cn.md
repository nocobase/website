### 🚀 优化

- **[操作：导入记录]** Excel 导入表头校验失败时，会提示模板表头行号、缺少的列名，并提示重新下载 Excel 模板文件。 ([#11851](https://github.com/nocobase/nocobase/pull/11851))

- **[操作：导入记录 Pro]** Pro 同步和后台导入 Excel 时，表头校验失败会提示模板表头行号、缺少的列名，并提示重新下载 Excel 模板文件。

### 🐛 修复

- **[client]**
  - 修复单行和多行文本包含双花括号时，只读字段显示内容与编辑表单不一致的问题。 ([#11794](https://github.com/nocobase/nocobase/pull/11794))

  - 补全认证页面、弹窗子表格、导入和数据库错误提示以及部分插件设置的简体中文翻译。 ([#11920](https://github.com/nocobase/nocobase/pull/11920))

  - 修复菜单联动规则隐藏菜单项后，业务页面可能遮挡设置页面的问题。 ([#11878](https://github.com/nocobase/nocobase/pull/11878))

- **[权限控制]** 从角色中移除用户后，其角色列表和默认角色现在会立即刷新。 ([#11921](https://github.com/nocobase/nocobase/pull/11921))

- **[工作流：JavaScript 节点]** 多个工作流脚本参数引用同一循环对象的嵌套字段时，各参数的标签现在都能显示完整字段路径。 ([#11850](https://github.com/nocobase/nocobase/pull/11850))

