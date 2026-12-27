### 🐛 修复

- **[client-v2]**
  - 修复全高或指定高度的表格区块首次打开时重复创建数据行的问题。 ([#12599](https://github.com/nocobase/nocobase/pull/12599))

  - 修复刷新页面后，关联区块未按筛选表单中的数字和布尔值进行筛选的问题。 ([#12564](https://github.com/nocobase/nocobase/pull/12564))

- **[cli]** CLI 现使用 tar 8 解包插件和技能，并检查下载的 gzip 压缩包是否完整。 ([#12598](https://github.com/nocobase/nocobase/pull/12598))

- **[undefined]**
  - 工作流插件内置的 Joi 已升级至 17.13.9，MCP 服务端内置的 MCP SDK 已升级至 1.32.3。 ([#12596](https://github.com/nocobase/nocobase/pull/12596))

  - MCP 服务端插件内置的 `@hono/node-server` 已升级至 2.1.13，包含 HTTP 请求处理相关的安全修复。 ([#12603](https://github.com/nocobase/nocobase/pull/12603))

- **[AI 员工]** 限制登录用户只能通过按当前用户范围校验的任务操作访问 AI 工作流任务，防止通过通用创建/更新接口写入任意的用户关联。 ([#12594](https://github.com/nocobase/nocobase/pull/12594))

- **[前端流引擎]** 修复了含记录选择器的弹窗复制为模板后，刷新页面或通过链接访问时可能无法打开的问题。 ([#12565](https://github.com/nocobase/nocobase/pull/12565))

- **[数据源：主数据库]** 保存前校验数据表和字段配置中的标识符等参数值，保留原有 API 参数和自定义选项。 ([#12566](https://github.com/nocobase/nocobase/pull/12566))

- **[权限控制]** 修复 `firstOrCreate` 与 `updateOrCreate`，`filterKeys` 仅用于查找已有记录，不能再绕过嵌套关联字段权限检查。保存方式和接口均不再支持使用关系字段和大字段判断记录是否存在。 ([#12600](https://github.com/nocobase/nocobase/pull/12600))

- **[邮件管理]** 限制登录用户只能更新自己邮件的允许字段，防止通过邮件更新修改他人邮件或写入用户关联。

