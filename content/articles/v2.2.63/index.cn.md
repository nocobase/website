### 🐛 修复

- **[client]** 经典版隐藏无可访问子项的设置分组，并修复首个菜单为分组时设置首页可能空白的问题。 ([#12376](https://github.com/nocobase/nocobase/pull/12376))

- **[权限控制]**
  - 修复经典版和 V2 中系统功能权限分组勾选状态与子项实际授权不一致的问题。 ([#12387](https://github.com/nocobase/nocobase/pull/12387))

  - 升级时清理已废弃移动客户端（`/mobile`）的历史角色权限配置，保留现有移动端权限。 ([#12349](https://github.com/nocobase/nocobase/pull/12349))

  - 修复经典版角色权限表在插件停用或未勾选插件管理时全选状态错误的问题。修复切回角色继续编辑时，先前的操作可能覆盖最新系统权限设置的问题。 ([#12342](https://github.com/nocobase/nocobase/pull/12342))

  - 修复角色关闭「允许配置插件」时升级，之后重新勾选「数据源」仍无法恢复访问的问题。 ([#12366](https://github.com/nocobase/nocobase/pull/12366))

  - 修复角色中禁用引用模板管理后，仍可修改引用模板的问题。 ([#12356](https://github.com/nocobase/nocobase/pull/12356))

  - 修复经典版和 V2 中逐项勾选或取消子项后，系统功能权限分组的勾选状态与子项不一致的问题。 ([#12377](https://github.com/nocobase/nocobase/pull/12377))

  - 修复备份列表和设置无法独立授权的问题。禁用备份管理后，列表和设置均不可访问。 ([#12340](https://github.com/nocobase/nocobase/pull/12340))

  - 修复全选或取消全选插件设置时连带修改安装、激活和禁用插件权限的问题。 ([#12371](https://github.com/nocobase/nocobase/pull/12371))

  - 修复旧版移动端菜单不可用时，在经典版取消全选系统功能权限后，V2 移动端仍可能保留访问权限的问题。 ([#12353](https://github.com/nocobase/nocobase/pull/12353))

  - 修复经典版和 V2 中数据源设置权限未正确生效的问题，包括重新开启「允许配置插件」后部分角色仍无法访问数据源设置的情况。 ([#12322](https://github.com/nocobase/nocobase/pull/12322))

  - 经典版和 V2 统一使用一个「UI 模板」权限。升级时按原版本的主项设置保留管理权限，适用于所有模板类型，包括经典版引用模板和继承模板。 ([#12357](https://github.com/nocobase/nocobase/pull/12357))

  - 修复修改一个布局的路由权限时影响其他布局授权的问题。 ([#12304](https://github.com/nocobase/nocobase/pull/12304))

  - 修复迁移管理页签共用同一权限时，经典版显示重复授权开关的问题。 ([#12358](https://github.com/nocobase/nocobase/pull/12358))

  - 修复在经典版和 V2 之间切换配置权限后，翻译测试工具设置页的显示与授权不一致的问题。 ([#12339](https://github.com/nocobase/nocobase/pull/12339))

  - 修复经典版和 V2 路由管理权限不一致的问题。桌面端和移动端路由管理页签统一使用「路由」开关。 ([#12341](https://github.com/nocobase/nocobase/pull/12341))

  - 修复 V2 授权表中「AI 员工」子项缺失的问题，统一经典版和 V2 的 AI 员工管理权限。 ([#12323](https://github.com/nocobase/nocobase/pull/12323))

  - 经典版和 V2 统一显示一个「验证码」权限选项。升级时自动清理废弃的权限标识，已有验证器管理权限保持不变。 ([#12352](https://github.com/nocobase/nocobase/pull/12352))

  - 修复关闭地图管理权限后仍显示设置入口的问题。 ([#12316](https://github.com/nocobase/nocobase/pull/12316))

  - 修复经典版和 V2 的变量和密钥设置权限不一致问题。 ([#12321](https://github.com/nocobase/nocobase/pull/12321))

  - 修复重新勾选 API 密钥后设置页仍被隐藏，以及旧权限记录影响批量取消授权的问题。 ([#12315](https://github.com/nocobase/nocobase/pull/12315))

  - 修复禁用日志设置后仍可访问日志的问题。 ([#12320](https://github.com/nocobase/nocobase/pull/12320))

  - 修复修改系统权限时可能覆盖同一角色其他配置的问题。 ([#12305](https://github.com/nocobase/nocobase/pull/12305))

  - 修复禁用本地化管理权限后仍显示设置入口的问题。 ([#12318](https://github.com/nocobase/nocobase/pull/12318))

  - 修复 V2 中取消子项权限后父级误显示为未勾选，导致点击父级可能重新授予已取消权限的问题。 ([#12333](https://github.com/nocobase/nocobase/pull/12333))

  - 修复禁用存储管理权限后仍显示文件管理器入口的问题。 ([#12317](https://github.com/nocobase/nocobase/pull/12317))

  - 修复公开表单列表与配置详情的权限显示不一致问题。 ([#12319](https://github.com/nocobase/nocobase/pull/12319))

- **[AI 员工]**
  - 移除已废弃的 AI 数据源设置，修复经典版和 V2 之间切换时角色权限勾选状态不一致的问题。 ([#12355](https://github.com/nocobase/nocobase/pull/12355))
参考文档：[Built-in tables](https://github.com/nocobase/nocobase/blob/fix/acl-retire-ai-datasource-permission/docs/docs/cn/ops-management/migration-manager/built-in-tables.md)
  - 修复在经典版或 V2 中取消 AI 设置权限后，用户仍可查看和修改 AI 设置的问题。 ([#12335](https://github.com/nocobase/nocobase/pull/12335))

- **[区块：iframe]** Iframe 的 HTML 编辑器已隐藏「变量和密钥」分组，仍可插入记录字段等其他支持的变量。 ([#12282](https://github.com/nocobase/nocobase/pull/12282))

- **[多空间]** 修复关闭角色的空间管理权限后，部分管理操作仍可使用的问题。

- **[版本控制]** 版本列表和设置权限已分开。关闭版本控制后同时禁止列表和设置访问，顶栏仅加载快捷键。

- **[迁移管理]** 迁移列表、规则和日志统一由迁移管理权限控制。

