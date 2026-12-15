### 🚀 优化

- **[工作流]** 桌面端和移动端打开「流程待办」时，如有「我的审批」菜单，默认进入其「待处理」列表，菜单顺序保持不变。 ([#12104](https://github.com/nocobase/nocobase/pull/12104))

- **[数据源管理]** 配置角色的数据表操作权限时，可按数据表标识或名称搜索，并按权限策略筛选。 ([#12106](https://github.com/nocobase/nocobase/pull/12106))

- **[工作流：自定义操作事件]** 新版界面支持为每个工作流的自定义操作事件单独配置允许触发的角色。 ([#12087](https://github.com/nocobase/nocobase/pull/12087))

### 🐛 修复

- **[client-v2]**
  - 修复应用切换器尚未配置时，无界面配置权限的用户打开 V2 页面可能遇到 403 错误的问题。 ([#12113](https://github.com/nocobase/nocobase/pull/12113))

  - 修复手动展开树表节点后，无法拖拽调整同级子行顺序的问题。 ([#12094](https://github.com/nocobase/nocobase/pull/12094))

- **[AI 员工]** 修复通过 Anthropic 使用 Claude Opus 5.5 和 Sonnet 5.5 时，试飞或对话返回 HTTP 400 的问题。 ([#12108](https://github.com/nocobase/nocobase/pull/12108))

- **[操作：自定义请求]** 自定义请求仅在通过相对路径调用当前应用的 API 时自动携带当前用户的会话令牌。使用绝对地址访问受保护的接口时，请显式配置认证信息。 ([#11997](https://github.com/nocobase/nocobase/pull/11997))

- **[数据源管理]** v2 角色权限列表中过长的数据表名称和标识现在会自动换行。 ([#12112](https://github.com/nocobase/nocobase/pull/12112))

- **[前端流引擎]** 修复无配置权限的用户发送自定义请求时可能丢失当前弹窗记录 ID 的问题。 ([#12109](https://github.com/nocobase/nocobase/pull/12109))

