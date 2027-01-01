### 🐛 修复

- **[client-v2]** 移除 V2 子表单设置中的“字段联动规则”入口，新增和编辑表单仍保留该入口。 ([#12672](https://github.com/nocobase/nocobase/pull/12672))
参考文档：[子表单](https://github.com/nocobase/nocobase/blob/main/docs/docs/cn/interface-builder/fields/specific/sub-form.md#联动规则)
- **[auth]** 修复了在 Node.js 25 及以上版本中加载认证模块时可能导致服务启动失败的问题。 ([#12759](https://github.com/nocobase/nocobase/pull/12759))

- **[备份管理器]** 修复了备份管理器在恢复备份时可能卡在解压阶段的问题。 ([#12757](https://github.com/nocobase/nocobase/pull/12757))

- **[数据源管理]** 修复了多节点部署中删除数据表后，其他节点可能仍保留角色权限并报同步错误的问题。 ([#12750](https://github.com/nocobase/nocobase/pull/12750))

- **[AI 员工]**
  - MCP 设置支持 HTTP 和 SSE 远程服务。文件管理的 Stdio 服务支持 `$env` 变量。历史 Stdio 服务升级后自动停用，迁移完成后需手动启用。 ([#12668](https://github.com/nocobase/nocobase/pull/12668))
参考文档：[MCP 接入](https://github.com/nocobase/nocobase/blob/a445f2a6750d24d38a133c92ebfc3042d9251c47/docs/docs/cn/ai-employees/features/mcp.md)
  - AI 员工加载专属技能、自定义技能或使用相关工具时，系统会同时检查员工的技能分配和当前任务设置。 ([#12665](https://github.com/nocobase/nocobase/pull/12665))

  - 修复了查询 AI 聊天历史时可能返回无关用户资料和 AI 员工内部配置的问题。 ([#12673](https://github.com/nocobase/nocobase/pull/12673))

  - 已移除停用的内置 AI 员工 Orin 及其数据建模工具。通用数据查询和元数据技能仍可使用。 ([#12666](https://github.com/nocobase/nocobase/pull/12666))
参考文档：[快速开始](https://github.com/nocobase/nocobase/blob/45015f413fe277d566f7b3024a84654af66df6ff/docs/docs/cn/ai-employees/quick-start.md) · [技能使用](https://github.com/nocobase/nocobase/blob/45015f413fe277d566f7b3024a84654af66df6ff/docs/docs/cn/ai-employees/features/skills.md)
- **[工作流：审批]** 修复审批处理后子表单和子表单列表只显示关联记录标题、其他字段不可见的问题。

