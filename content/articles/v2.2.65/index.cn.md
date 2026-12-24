### 🚀 优化

- **[评论（已弃用）]** 插件管理器将自定义变量和旧版评论标记为已弃用，仅在已启用相应插件的应用中显示。 ([#12479](https://github.com/nocobase/nocobase/pull/12479))
参考文档：[NocoBase 2.2 发布说明](https://www.nocobase.com/zh-CN/blog/2.2.0/)
### 🐛 修复

- **[server]** 已停用通过 Web API 安装和更新插件的功能。请使用命令行安装或更新插件。 ([#12489](https://github.com/nocobase/nocobase/pull/12489))
参考文档：[插件管理器 API 参考](https://github.com/nocobase/nocobase/blob/170f96a81612114bbd02b0dc2f01579a1f0ae47d/packages/core/server/src/swagger/pm.ts)
- **[用户认证]**
  - 经典版登录后，如果回跳路径无效，系统会跳转到站内备用页面。 ([#12560](https://github.com/nocobase/nocobase/pull/12560))

  - 密码登录时，账号或邮箱字段的类型不正确会返回参数校验提示。 ([#12562](https://github.com/nocobase/nocobase/pull/12562))

- **[区块：甘特图]** 修复了 V2 甘特图区块中无法手动输入自定义列宽的问题。 ([#12469](https://github.com/nocobase/nocobase/pull/12469))

- **[文件管理器]** 内置存储上传时必须提交文件。编辑或复制文件表的业务字段时，系统会忽略表单中的文件存储信息。 ([#12453](https://github.com/nocobase/nocobase/pull/12453))
参考文档：[兼容性说明](#compatibility-notes)
- **[AI 员工]** 修复在 AI 聊天框中逐个添加多个文件后发送消息时提示“无效的附件”的问题。 ([#12504](https://github.com/nocobase/nocobase/pull/12504))

- **[操作：自定义请求]** 修复 V2 自定义请求的请求头、参数和请求体中选择的加密环境变量可能解析为空的问题。 ([#12470](https://github.com/nocobase/nocobase/pull/12470))

- **[工作流：审批]** 在“数据保存前”模式下，有发起资格的用户即使没有业务表的新增权限，也能从待办中心发起审批或新建草稿。
参考文档：[审批](https://github.com/nocobase/nocobase/blob/v2.2.64/docs/docs/cn/workflow/triggers/approval.md)
