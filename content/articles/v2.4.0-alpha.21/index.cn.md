### 🚀 优化

- **[undefined]**
  - v2 文档助手支持结合上文追问，并可从回复中直接打开参考文档。 ([#11833](https://github.com/nocobase/nocobase/pull/11833))

  - Not applicable. ([#10611](https://github.com/nocobase/nocobase/pull/10611))

  - 各语言的附件字段文档现已统一标明该字段已废弃，并说明创建步骤适用于旧版界面。 ([#11736](https://github.com/nocobase/nocobase/pull/11736))
参考文档：[附件](https://nocode.docs.nocobase.com/cn/data-sources/file-manager/field-attachment)
### 🐛 修复

- **[client]**
  - 客户端的 25 条界面文案现已显示为土耳其语，日语界面中的“Tag”已更正为“タグ”。 ([#11800](https://github.com/nocobase/nocobase/pull/11800))

  - 经典页面的数据选择器中，树表关联列在配置后和重新打开时均显示当前节点的标题。 ([#11703](https://github.com/nocobase/nocobase/pull/11703))

  - 旧版插件管理器现已隐藏工具栏的“添加和更新”按钮和插件卡片上的“更新”入口。 ([#11789](https://github.com/nocobase/nocobase/pull/11789))

- **[undefined]** 日语界面中的标签现显示为「タグ」。 ([#11790](https://github.com/nocobase/nocobase/pull/11790))

- **[client-v2]**
  - 表格的 JS 字段菜单现在与普通字段菜单一致，隐藏树形数据表的内置子记录关联字段。 ([#11730](https://github.com/nocobase/nocobase/pull/11730))

  - 后台首页和嵌套菜单分组会打开第一个可见页面。联动规则隐藏子页面后，侧栏仍可展开父分组。 ([#11746](https://github.com/nocobase/nocobase/pull/11746))

- **[server]** WebSocket 连接丢弃无效消息后，仍可继续接收后续的有效消息。 ([#11714](https://github.com/nocobase/nocobase/pull/11714))

- **[备份管理器]** 通过备份管理恢复 PostgreSQL 时，如果应用环境的 pg_dump 版本不兼容，系统会在解压备份文件和修改数据前提示并退出。 ([#11727](https://github.com/nocobase/nocobase/pull/11727))

- **[AI 员工]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。 ([#11797](https://github.com/nocobase/nocobase/pull/11797))

- **[操作：导入记录]** Excel 导入按允许的表格列和数据表默认值写入记录，已移除导入器的 `rowDefaultValues` 参数。 ([#11731](https://github.com/nocobase/nocobase/pull/11731))

- **[用户认证]** 修复企业微信登录成功后偶尔提示“未认证”并返回登录页的问题。 ([#11617](https://github.com/nocobase/nocobase/pull/11617))

- **[数据表：树]** 修复移动菜单或其他树节点后，树中其他条目可能消失的问题。 ([#11732](https://github.com/nocobase/nocobase/pull/11732))

- **[数据可视化]** 图表按纯日期筛选时返回所选日期的数据。 ([#11430](https://github.com/nocobase/nocobase/pull/11430))

- **[数据源：主数据库]** 创建关系时自动新增的 UUID 外键，在未填写可选关联时会保留为空。 ([#11796](https://github.com/nocobase/nocobase/pull/11796))

- **[操作：导入记录 Pro]** 专业版 Excel 同步导入已移除 `rowDefaultValues` 参数，涵盖自动模式下的小文件导入。

- **[AI: 知识库]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[工作流：子流程]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[迁移管理]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[文件存储：S3 (Pro)]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[模板打印]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[认证：OIDC]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[历史记录]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[数据源：外部 Oracle]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[工作流：审批]**
  - 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

  - 修复在新版界面打开审批表单时，已有附件可能无法显示的问题。

  - 从「相关审批」办理任务时，关系字段的快速创建弹窗会显示在审批处理表单上方。

- **[审计日志]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

- **[邮件管理]** 插件译文与集中语言文件对齐，保留更新后的措辞和界面仍在使用的标签。

