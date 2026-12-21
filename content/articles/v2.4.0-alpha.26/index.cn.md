### 🚀 优化

- **[client]** 经典客户端的「添加菜单项」下拉菜单中，页面选项统一显示为「页面」，点击后创建 v2 页面。 ([#12351](https://github.com/nocobase/nocobase/pull/12351))

- **[工作流]**
  - 通过为 `executions(key, id)` 建立联合索引、将 `executions:list` 收窄为非 JSON 标量字段、去除画布执行历史多余的 `appends[]=workflow` 并跳过执行记录切换下拉框的 `COUNT` 查询，优化工作流执行历史的加载速度。 ([#12232](https://github.com/nocobase/nocobase/pull/12232))

  - 桌面端和移动端打开「流程待办」时，如有「我的审批」菜单，默认进入其「待处理」列表，菜单顺序保持不变。 ([#12104](https://github.com/nocobase/nocobase/pull/12104))

- **[数据源管理]** 配置角色的数据表操作权限时，可按数据表标识或名称搜索，并按权限策略筛选。 ([#12106](https://github.com/nocobase/nocobase/pull/12106))

- **[工作流：自定义操作事件]** 新版界面支持为每个工作流的自定义操作事件单独配置允许触发的角色。 ([#12087](https://github.com/nocobase/nocobase/pull/12087))

### 🐛 修复

- **[client]**
  - 经典版隐藏无可访问子项的设置分组，并修复首个菜单为分组时设置首页可能空白的问题。 ([#12376](https://github.com/nocobase/nocobase/pull/12376))

  - 更新了前端流引擎内置的 LiquidJS 模板引擎，修复依赖漏洞 CVE-2026-45618。 ([#12147](https://github.com/nocobase/nocobase/pull/12147))

- **[client-v2]**
  - 修复未开启全局界面配置时，审批表单的子表格弹窗中无法配置区块的问题。 ([#12233](https://github.com/nocobase/nocobase/pull/12233))

  - V2 的链接按钮、事件流跳转、提交成功后跳转、Iframe 和自定义请求的 URL 不再提供加密环境变量选项。链接按钮、事件流跳转和 Iframe 的查询参数也遵循此规则。 ([#12182](https://github.com/nocobase/nocobase/pull/12182))

  - 修复手动展开树表节点后，无法拖拽调整同级子行顺序的问题。 ([#12094](https://github.com/nocobase/nocobase/pull/12094))

  - 修复应用切换器尚未配置时，无界面配置权限的用户打开 V2 页面可能遇到 403 错误的问题。 ([#12113](https://github.com/nocobase/nocobase/pull/12113))

- **[cache]** 修复 Redis 缓存创建过多连接，以及 Redis 断开缓存连接时可能导致应用崩溃的问题。 ([#12260](https://github.com/nocobase/nocobase/pull/12260))

- **[权限控制]**
  - 修复经典版和 V2 中系统功能权限分组勾选状态与子项实际授权不一致的问题。 ([#12387](https://github.com/nocobase/nocobase/pull/12387))

  - 修复经典版和 V2 中逐项勾选或取消子项后，系统功能权限分组的勾选状态与子项不一致的问题。 ([#12377](https://github.com/nocobase/nocobase/pull/12377))

  - 修复全选或取消全选插件设置时连带修改安装、激活和禁用插件权限的问题。 ([#12371](https://github.com/nocobase/nocobase/pull/12371))

  - 修复角色关闭「允许配置插件」时升级，之后重新勾选「数据源」仍无法恢复访问的问题。 ([#12366](https://github.com/nocobase/nocobase/pull/12366))

  - 修复迁移管理页签共用同一权限时，经典版显示重复授权开关的问题。 ([#12358](https://github.com/nocobase/nocobase/pull/12358))

  - 经典版和 V2 统一使用一个「UI 模板」权限。升级时按原版本的主项设置保留管理权限，适用于所有模板类型，包括经典版引用模板和继承模板。 ([#12357](https://github.com/nocobase/nocobase/pull/12357))

  - 修复角色中禁用引用模板管理后，仍可修改引用模板的问题。 ([#12356](https://github.com/nocobase/nocobase/pull/12356))

  - 修复旧版移动端菜单不可用时，在经典版取消全选系统功能权限后，V2 移动端仍可能保留访问权限的问题。 ([#12353](https://github.com/nocobase/nocobase/pull/12353))

  - 经典版和 V2 统一显示一个「验证码」权限选项。升级时自动清理废弃的权限标识，已有验证器管理权限保持不变。 ([#12352](https://github.com/nocobase/nocobase/pull/12352))

  - 修复经典版角色权限表在插件停用或未勾选插件管理时全选状态错误的问题。修复切回角色继续编辑时，先前的操作可能覆盖最新系统权限设置的问题。 ([#12342](https://github.com/nocobase/nocobase/pull/12342))

  - 升级时清理已废弃移动客户端（`/mobile`）的历史角色权限配置，保留现有移动端权限。 ([#12349](https://github.com/nocobase/nocobase/pull/12349))

  - 修复备份列表和设置无法独立授权的问题。禁用备份管理后，列表和设置均不可访问。 ([#12340](https://github.com/nocobase/nocobase/pull/12340))

  - 修复禁用存储管理权限后仍显示文件管理器入口的问题。 ([#12317](https://github.com/nocobase/nocobase/pull/12317))

  - 修复重新勾选 API 密钥后设置页仍被隐藏，以及旧权限记录影响批量取消授权的问题。 ([#12315](https://github.com/nocobase/nocobase/pull/12315))

  - 修复 V2 授权表中「AI 员工」子项缺失的问题，统一经典版和 V2 的 AI 员工管理权限。 ([#12323](https://github.com/nocobase/nocobase/pull/12323))

  - 修复关闭地图管理权限后仍显示设置入口的问题。 ([#12316](https://github.com/nocobase/nocobase/pull/12316))

  - 修复在经典版和 V2 之间切换配置权限后，翻译测试工具设置页的显示与授权不一致的问题。 ([#12339](https://github.com/nocobase/nocobase/pull/12339))

  - 修复公开表单列表与配置详情的权限显示不一致问题。 ([#12319](https://github.com/nocobase/nocobase/pull/12319))

  - 修复修改系统权限时可能覆盖同一角色其他配置的问题。 ([#12305](https://github.com/nocobase/nocobase/pull/12305))

  - 修复经典版和 V2 的变量和密钥设置权限不一致问题。 ([#12321](https://github.com/nocobase/nocobase/pull/12321))

  - 修复经典版和 V2 中数据源设置权限未正确生效的问题，包括重新开启「允许配置插件」后部分角色仍无法访问数据源设置的情况。 ([#12322](https://github.com/nocobase/nocobase/pull/12322))

  - 修复经典版和 V2 路由管理权限不一致的问题。桌面端和移动端路由管理页签统一使用「路由」开关。 ([#12341](https://github.com/nocobase/nocobase/pull/12341))

  - 修复禁用日志设置后仍可访问日志的问题。 ([#12320](https://github.com/nocobase/nocobase/pull/12320))

  - 修复修改一个布局的路由权限时影响其他布局授权的问题。 ([#12304](https://github.com/nocobase/nocobase/pull/12304))

  - 修复 V2 中取消子项权限后父级误显示为未勾选，导致点击父级可能重新授予已取消权限的问题。 ([#12333](https://github.com/nocobase/nocobase/pull/12333))

  - 修复禁用本地化管理权限后仍显示设置入口的问题。 ([#12318](https://github.com/nocobase/nocobase/pull/12318))

- **[AI 员工]**
  - 移除已废弃的 AI 数据源设置，修复经典版和 V2 之间切换时角色权限勾选状态不一致的问题。 ([#12355](https://github.com/nocobase/nocobase/pull/12355))
参考文档：[Built-in tables](https://github.com/nocobase/nocobase/blob/fix/acl-retire-ai-datasource-permission/docs/docs/cn/ops-management/migration-manager/built-in-tables.md)
  - 修复在经典版或 V2 中取消 AI 设置权限后，用户仍可查看和修改 AI 设置的问题。 ([#12335](https://github.com/nocobase/nocobase/pull/12335))

  - 更新了 AI 文档搜索引擎及其 XML 解析器，减小了 AI 插件的体积，并保持对 TypeScript 5.1 的兼容。 ([#12185](https://github.com/nocobase/nocobase/pull/12185))

  - 修复通过 Anthropic 使用 Claude Opus 5.5 和 Sonnet 5.5 时，试飞或对话返回 HTTP 400 的问题。 ([#12108](https://github.com/nocobase/nocobase/pull/12108))

  - 用户只能查看自己的 AI 会话详情以及分配给自己的工作流任务会话详情。 ([#12128](https://github.com/nocobase/nocobase/pull/12128))

- **[区块：iframe]** Iframe 的 HTML 编辑器已隐藏「变量和密钥」分组，仍可插入记录字段等其他支持的变量。 ([#12282](https://github.com/nocobase/nocobase/pull/12282))

- **[数据表: SQL]** SQL 表预览和保存时会检查更多受限关键字，字段名、文本和注释中包含这些关键字也会被拦截。 ([#12190](https://github.com/nocobase/nocobase/pull/12190))

- **[部门]** 修复在部门管理中搜索并选中用户后，部门信息和成员数量显示异常的问题。 ([#12264](https://github.com/nocobase/nocobase/pull/12264))

- **[自定义变量]** 仅在菜单和页面标签页的徽章编辑器中提供聚合变量的创建和选择入口。其他位置已保存的引用仍可正常使用。 ([#12174](https://github.com/nocobase/nocobase/pull/12174))

- **[文件管理器]**
  - 更新了 S3 存储使用的 AWS SDK，确保流式分片上传正常完成并准确记录文件大小。 ([#12183](https://github.com/nocobase/nocobase/pull/12183))

  - 腾讯云 COS 存储已升级至 SDK 3.0.0。使用自定义端点时，请配置存储桶专属域名并关闭路径式访问。 ([#12184](https://github.com/nocobase/nocobase/pull/12184))

  - 修复部分扫描版 PDF 预览时文字和图像显示不全的问题。 ([#12133](https://github.com/nocobase/nocobase/pull/12133))

- **[API 文档]** Swagger 文档列表和文档内容现在均受角色的「API 文档」功能权限控制。 ([#12171](https://github.com/nocobase/nocobase/pull/12171))
参考文档：[API 文档](https://docs.nocobase.com/cn/integration/api-doc/)
- **[操作：自定义请求]** 自定义请求仅在通过相对路径调用当前应用的 API 时自动携带当前用户的会话令牌。使用绝对地址访问受保护的接口时，请显式配置认证信息。 ([#11997](https://github.com/nocobase/nocobase/pull/11997))

- **[前端流引擎]** 修复无配置权限的用户发送自定义请求时可能丢失当前弹窗记录 ID 的问题。 ([#12109](https://github.com/nocobase/nocobase/pull/12109))

- **[数据源管理]** v2 角色权限列表中过长的数据表名称和标识现在会自动换行。 ([#12112](https://github.com/nocobase/nocobase/pull/12112))

- **[版本控制]** 版本列表和设置权限已分开。关闭版本控制后同时禁止列表和设置访问，顶栏仅加载快捷键。

- **[多空间]** 修复关闭角色的空间管理权限后，部分管理操作仍可使用的问题。

- **[迁移管理]** 迁移列表、规则和日志统一由迁移管理权限控制。

- **[文件存储：S3 (Pro)]**
  - S3 Pro 存储配置支持选择访问密钥或自动获取 AWS 凭证（支持 IAM 角色）。

  - 更新了 S3 Pro 使用的 AWS SDK，确保流式分片上传正常完成并准确记录文件大小。

