### 🎉 新特性

- **[通知：站内信]** 移动端布局现可添加“消息”标签，查看未读数、按已读状态筛选频道，并打开消息详情。 ([#11838](https://github.com/nocobase/nocobase/pull/11838))

- **[认证：OIDC]** 管理员可以为单个 OIDC 认证器启用「登录时选择账号」。

### 🚀 优化

- **[操作：导入记录]** Excel 导入表头校验失败时，会提示模板表头行号、缺少的列名，并提示重新下载 Excel 模板文件。 ([#11851](https://github.com/nocobase/nocobase/pull/11851))

- **[前端流引擎]** 优化界面模型树的复制性能，加快复制包含表单和详情页的审批流程版本。 ([#11841](https://github.com/nocobase/nocobase/pull/11841))

- **[操作：导入记录 Pro]** Pro 同步和后台导入 Excel 时，表头校验失败会提示模板表头行号、缺少的列名，并提示重新下载 Excel 模板文件。

### 🐛 修复

- **[client]**
  - 修复单行和多行文本包含双花括号时，只读字段显示内容与编辑表单不一致的问题。 ([#11794](https://github.com/nocobase/nocobase/pull/11794))

  - 修复菜单联动规则隐藏菜单项后，业务页面可能遮挡设置页面的问题。 ([#11878](https://github.com/nocobase/nocobase/pull/11878))

  - 补全认证页面、弹窗子表格、导入和数据库错误提示以及部分插件设置的简体中文翻译。 ([#11920](https://github.com/nocobase/nocobase/pull/11920))

- **[client-v2]** 关闭界面编辑器后，详情区块中可见操作按钮与字段之间的间距现在与编辑时一致。 ([#11846](https://github.com/nocobase/nocobase/pull/11846))

- **[权限控制]** 从角色中移除用户后，其角色列表和默认角色现在会立即刷新。 ([#11921](https://github.com/nocobase/nocobase/pull/11921))

- **[工作流：JavaScript 节点]** 多个工作流脚本参数引用同一循环对象的嵌套字段时，各参数的标签现在都能显示完整字段路径。 ([#11850](https://github.com/nocobase/nocobase/pull/11850))

- **[工作流]** 复制工作流或复制到新版本超过 1 秒时，会显示加载弹窗，并用全屏遮罩阻止其他操作。 ([#11840](https://github.com/nocobase/nocobase/pull/11840))

- **[工作流：审批]** 修复审批转签、加签使用「查询用户」限定人员范围时，无法选择符合条件的用户的问题。

