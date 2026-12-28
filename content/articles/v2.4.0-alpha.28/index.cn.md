### 🚀 优化

- **[评论（已弃用）]** 插件管理器将自定义变量和旧版评论标记为已弃用，仅在已启用相应插件的应用中显示。 ([#12479](https://github.com/nocobase/nocobase/pull/12479))
参考文档：[NocoBase 2.2 发布说明](https://www.nocobase.com/zh-CN/blog/2.2.0/)
### 🐛 修复

- **[cli]**
  - 修复了使用从 npm 下载的模板创建门户时失败的问题。 ([#12634](https://github.com/nocobase/nocobase/pull/12634))

  - CLI 现使用 tar 8 解包插件和技能，并检查下载的 gzip 压缩包是否完整。 ([#12598](https://github.com/nocobase/nocobase/pull/12598))

- **[undefined]**
  - MCP 服务端插件内置的 `@hono/node-server` 已升级至 2.1.13，包含 HTTP 请求处理相关的安全修复。 ([#12603](https://github.com/nocobase/nocobase/pull/12603))

  - 工作流插件内置的 Joi 已升级至 17.13.9，MCP 服务端内置的 MCP SDK 已升级至 1.32.3。 ([#12596](https://github.com/nocobase/nocobase/pull/12596))

- **[client-v2]**
  - 修复全高或指定高度的表格区块首次打开时重复创建数据行的问题。 ([#12599](https://github.com/nocobase/nocobase/pull/12599))

  - 修复刷新页面后，关联区块未按筛选表单中的数字和布尔值进行筛选的问题。 ([#12564](https://github.com/nocobase/nocobase/pull/12564))

- **[server]** 已停用通过 Web API 安装和更新插件的功能。请使用命令行安装或更新插件。 ([#12489](https://github.com/nocobase/nocobase/pull/12489))
参考文档：[插件管理器 API 参考](https://github.com/nocobase/nocobase/blob/170f96a81612114bbd02b0dc2f01579a1f0ae47d/packages/core/server/src/swagger/pm.ts)
- **[AI 员工]**
  - 限制登录用户只能访问按当前用户范围校验的 AI 会话操作，防止导出等通用操作读取他人的会话数据。 ([#12615](https://github.com/nocobase/nocobase/pull/12615))

  - 限制登录用户只能通过按当前用户范围校验的任务操作访问 AI 工作流任务，防止通过通用创建/更新接口写入任意的用户关联。 ([#12594](https://github.com/nocobase/nocobase/pull/12594))

  - 修复在 AI 聊天框中逐个添加多个文件后发送消息时提示“无效的附件”的问题。 ([#12504](https://github.com/nocobase/nocobase/pull/12504))

  - 修复了 AI 聊天框区块中点击报告无法打开预览的问题。同一区块生成新报告时保留当前选中的报告。修复了流式消息导致图表反复渲染、切换版本时短暂显示旧版 HTML 的问题。 ([#12451](https://github.com/nocobase/nocobase/pull/12451))

- **[文件管理器]**
  - 文件表不再支持 `firstOrCreate` 和 `updateOrCreate`，调用时返回 HTTP 400。带有附件字段的普通数据表仍支持这两个操作。 ([#12609](https://github.com/nocobase/nocobase/pull/12609))
参考文档：[兼容性说明](#compatibility)
  - 内置存储上传时必须提交文件。编辑或复制文件表的业务字段时，系统会忽略表单中的文件存储信息。 ([#12453](https://github.com/nocobase/nocobase/pull/12453))
参考文档：[兼容性说明](#compatibility-notes)
- **[授权设置]** 通过授权设置接口校验授权或提交授权密钥时，现需具备“授权设置”权限。 ([#12611](https://github.com/nocobase/nocobase/pull/12611))

- **[权限控制]** 修复 `firstOrCreate` 与 `updateOrCreate`，`filterKeys` 仅用于查找已有记录，不能再绕过嵌套关联字段权限检查。保存方式和接口均不再支持使用关系字段和大字段判断记录是否存在。 ([#12600](https://github.com/nocobase/nocobase/pull/12600))

- **[用户认证]**
  - 经典版登录后，如果回跳路径无效，系统会跳转到站内备用页面。 ([#12560](https://github.com/nocobase/nocobase/pull/12560))

  - 密码登录时，账号或邮箱字段的类型不正确会返回参数校验提示。 ([#12562](https://github.com/nocobase/nocobase/pull/12562))

- **[数据源：主数据库]** 保存前校验数据表和字段配置中的标识符等参数值，保留原有 API 参数和自定义选项。 ([#12566](https://github.com/nocobase/nocobase/pull/12566))

- **[前端流引擎]** 修复了含记录选择器的弹窗复制为模板后，刷新页面或通过链接访问时可能无法打开的问题。 ([#12565](https://github.com/nocobase/nocobase/pull/12565))

- **[操作：自定义请求]** 修复 V2 自定义请求的请求头、参数和请求体中选择的加密环境变量可能解析为空的问题。 ([#12470](https://github.com/nocobase/nocobase/pull/12470))

- **[区块：甘特图]** 修复了 V2 甘特图区块中无法手动输入自定义列宽的问题。 ([#12469](https://github.com/nocobase/nocobase/pull/12469))

- **[迁移管理]** 修复迁移进度表格过长时超出弹窗范围、无法看清当前步骤和状态的问题。

- **[工作流：审批]**
  - 在“数据保存前”模式下，有发起资格的用户即使没有业务表的新增权限，也能从待办中心发起审批或新建草稿。
参考文档：[审批](https://github.com/nocobase/nocobase/blob/v2.2.64/docs/docs/cn/workflow/triggers/approval.md)
  - 从待办中心发起审批或新建草稿时，需要具备目标数据表的新增权限。审批通过后才保存数据的流程也适用此规则。
参考文档：[审批](https://github.com/nocobase/nocobase/blob/v2.2.63/docs/docs/cn/workflow/triggers/approval.md)
- **[邮件管理]** 限制登录用户只能更新自己邮件的允许字段，防止通过邮件更新修改他人邮件或写入用户关联。

