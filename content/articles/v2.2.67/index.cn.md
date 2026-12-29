### 🚀 优化

- **[ai]** AI 现在可以读取 PPTX 组合图形中的文字，并将演讲者备注放在对应的幻灯片正文之后。 ([#12633](https://github.com/nocobase/nocobase/pull/12633))

### 🐛 修复

- **[database]** 将 MariaDB 驱动升级至 3.5.6，保留数值字段的精度和类型，并避免批量创建记录后关联到错误的 ID。 ([#12651](https://github.com/nocobase/nocobase/pull/12651))

- **[UI 布局]** 修复了在展开的折叠屏手机或平板上打开移动端页面时误入电脑预览模式的问题。 ([#12670](https://github.com/nocobase/nocobase/pull/12670))

- **[AI 员工]** 限制登录用户只能访问按当前用户范围校验的 AI 会话操作，防止导出等通用操作读取他人的会话数据。 ([#12615](https://github.com/nocobase/nocobase/pull/12615))

- **[工作流：自定义操作事件]** 修复了自定义操作事件可能将用户昵称、记录标题以及普通角色名和字段名误收集到翻译列表的问题。 ([#12652](https://github.com/nocobase/nocobase/pull/12652))

- **[授权设置]** 通过授权设置接口校验授权或提交授权密钥时，现需具备“授权设置”权限。 ([#12611](https://github.com/nocobase/nocobase/pull/12611))

- **[文件管理器]** 文件表不再支持 `firstOrCreate` 和 `updateOrCreate`，调用时返回 HTTP 400。带有附件字段的普通数据表仍支持这两个操作。 ([#12609](https://github.com/nocobase/nocobase/pull/12609))
参考文档：[兼容性说明](#compatibility)
