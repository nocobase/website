### 🎉 新特性

- **[client-v2]** 移动端页面支持添加「设置」区块，用户可以在页面内切换可用角色和注销登录。 ([#11952](https://github.com/nocobase/nocobase/pull/11952))
参考文档：[移动端布局](https://docs.nocobase.com/cn/interface-builder/ui-layout/mobile)
### 🚀 优化

- **[undefined]**
  - 改进英文文档中关于升级 NocoBase、配置 SQL 数据表和跨区块筛选记录的说明。 ([#12067](https://github.com/nocobase/nocobase/pull/12067))
参考文档：[筛选表单](https://nocode.docs.nocobase.com/cn/interface-builder/blocks/filter-blocks/form) · [SQL 数据表](https://nocode.docs.nocobase.com/cn/data-sources/collection-sql/)
  - 来自 fork 的 PR 上跳过客户端文档部署步骤，不再因缺少密钥而报失败 ([#10497](https://github.com/nocobase/nocobase/pull/10497))

  - 飞书 / Lark 插件简介新增德语、西班牙语、法语、印度尼西亚语、日语、葡萄牙语和越南语版本。 ([#12059](https://github.com/nocobase/nocobase/pull/12059))
参考文档：[飞书 / Lark](https://github.com/nocobase/nocobase/blob/develop/docs/docs/cn/plugins/@nocobase/plugin-feishu/index.md)
  - 更新了 v2 文档助手的本地启动说明。 ([#11837](https://github.com/nocobase/nocobase/pull/11837))

- **[client]** 客户端新增波斯语，客户端和多个插件新增欧洲葡萄牙语。繁体中文、韩语、日语和法语界面补充并改进了多处标签和提示。 ([#12062](https://github.com/nocobase/nocobase/pull/12062))
参考文档：[Locale index](https://github.com/nocobase/nocobase/blob/374755fbe2f190cee41a0f5fc2bf47c28b7510f4/locales/README.md)
- **[AI 员工]** 日语界面中的 AI 对话、工作流、表单和设置减少了英文回退，操作提示更清晰。 ([#12060](https://github.com/nocobase/nocobase/pull/12060))

- **[数据表：连接外部数据（FDW）（已弃用）]** 数据表插件「连接外部数据（FDW）」已弃用，仅在已启用该插件的应用中显示。 ([#11974](https://github.com/nocobase/nocobase/pull/11974))
参考文档：[连接外部数据（FDW）](https://docs-cn.nocobase.com/handbook/collection-fdw)
- **[AI: 知识库]**
  - 知识库设置补充了日语说明，多空间的日语提示明确移除成员只影响当前空间。

  - 商业插件的设置和提示信息新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[工作流：Webhook 触发器]** 工作流 Webhook新增欧洲葡萄牙语翻译。

- **[工作流：子流程]** 子流程新增欧洲葡萄牙语翻译。

- **[迁移管理]**
  - 日语界面补充了迁移环境检查、备份警告和缺失插件提示。

  - 迁移管理新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[文件存储：S3 (Pro)]** S3 存储设置新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[模板打印]** 模板打印新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[认证：OIDC]** OIDC 登录新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[历史记录]**
  - 记录历史设置和分行显示的快照同步警告新增日语翻译。

  - 记录历史新增欧洲葡萄牙语翻译。

- **[工作流：审批]**
  - 工作流审批新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

  - 审批表单、任务卡片和界面迁移提示补充了日语说明。

- **[数据源：外部 Oracle]** Oracle 数据源新增欧洲葡萄牙语翻译。

- **[审计日志]** 审计日志新增欧洲葡萄牙语翻译。

- **[邮件管理]**
  - 邮件管理新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

  - 优化了日语界面的发件地址、别名可用状态和邮件同步进度提示。

- **[应用监管器]** 多应用管理、数据库选项和登录设置补充了日语提示。

- **[认证：OAuth2]** OAuth2 登录、登出和重定向设置新增日语标签和说明。

- **[企业微信]** 企业微信登录新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[钉钉]**
  - 钉钉登录设置和通知卡片选项增加了日语标签和说明。

  - 钉钉登录新增欧洲葡萄牙语翻译。

- **[认证：LDAP]** LDAP 登录新增欧洲葡萄牙语翻译，并补充了韩语界面译文。

- **[飞书 / Lark]** 飞书和 Lark 的登录、回调设置和消息选项新增日语翻译。

### 🐛 修复

- **[acl]**
  - 修复创建权限中取消勾选全部可填写字段后仍能写入字段值的问题，同时修复「全部权限」下的字段合并结果。 ([#12041](https://github.com/nocobase/nocobase/pull/12041))
参考文档：[角色并集](https://docs.nocobase.com/cn/users-permissions/acl/union)
  - 修复角色在一张表继承全局权限、在另一张表配置独立权限时，切换到「全部权限」后部分操作消失的问题。 ([#12005](https://github.com/nocobase/nocobase/pull/12005))
参考文档：[角色并集](https://docs.nocobase.com/cn/users-permissions/acl/union)
- **[client]** 修正 iframe 支付权限提示，明确浏览器在策略禁止当前文档使用 Payment Request API 时抛出 SecurityError。 ([#12065](https://github.com/nocobase/nocobase/pull/12065))

- **[数据源：主数据库]** 修复查看和编辑继承表记录时可以选择无关数据表的问题。目标表可以不传，传入时必须是有效表名，空值或相互冲突的表名会被拒绝。 ([#12044](https://github.com/nocobase/nocobase/pull/12044))

- **[区块：评论]** 韩语界面中的 Actions 标签统一显示为「작업」，包括 AI 设置中的操作列。 ([#12064](https://github.com/nocobase/nocobase/pull/12064))

- **[文件管理器]** 修复阿里云 OSS 存储空间要求 V4 签名时，文件上传和签名下载失败的问题。 ([#12040](https://github.com/nocobase/nocobase/pull/12040))
参考文档：[OSS V4 签名升级指引](https://help.aliyun.com/zh/oss/developer-reference/guidelines-for-upgrading-v1-signatures-to-v4-signatures/)
- **[数据源管理]** 数据源列表中的主数据源默认名称现已按当前语言显示。 ([#12003](https://github.com/nocobase/nocobase/pull/12003))

- **[日历]** 修正工作流示例、审计日志中的应用重启操作名和 API 文档中的 UI Schema 排序索引示例。 ([#12068](https://github.com/nocobase/nocobase/pull/12068))
参考文档：[工作流节点开发](https://nocode.docs.nocobase.com/cn/workflow/development/node) · [审计日志](https://nocode.docs.nocobase.com/cn/security/audit-logger/)
- **[AI 员工]** 修复启用 AI 插件时，在 PostgreSQL 上覆盖还原 MCP 客户端失败的问题。 ([#11928](https://github.com/nocobase/nocobase/pull/11928))

- **[工作流]** 新版移动端底部导航支持添加流程待办，显示待处理数量，并可分别查看待处理和已完成的审批。 ([#11927](https://github.com/nocobase/nocobase/pull/11927))

- **[UI 模板]** 修复区块模板和弹窗模板列表只能查看第一页的问题。 ([#12000](https://github.com/nocobase/nocobase/pull/12000))

- **[数据表: SQL]** 修复修改数据表配置或同步字段时可能意外更改已保存 SQL 语句的问题。 ([#11976](https://github.com/nocobase/nocobase/pull/11976))

- **[用户]** 修复记录的创建人和最后修改人可能显示错误的问题，并保留自动化工作流中指定的用户。 ([#11978](https://github.com/nocobase/nocobase/pull/11978))

- **[前端流引擎]** 修复关系字段下拉选择将已加载的记录保存到页面配置中的问题 ([#11923](https://github.com/nocobase/nocobase/pull/11923))

- **[Office 文件预览]** 在 V2 附件预览中，可以点击「新窗口打开」查看当前 Office 文档。 ([#12001](https://github.com/nocobase/nocobase/pull/12001))

- **[数据表字段：加密]** 修复更新记录时，加密字段的值未变化仍触发监听该字段的工作流的问题。

- **[已废弃，不要使用！]** 多应用和版本控制的韩语界面现将 Actions 显示为「작업」。

- **[工作流：审批]**
  - 审批详情可按移动预览框的实际宽度展示，处理状态和审批进度均可完整查看。

  - 修复保存审批节点时转签和加签的人员范围被清空的问题。

  - 优化了发起人名单较大时删除审批工作流的性能。

- **[邮件管理]** 邮件管理的韩语界面现将 Actions 显示为「작업」。

