Twenty 和 NocoCRM 都是支持自托管的开源 CRM，团队可以自主部署、管理数据，并根据业务需求进行定制。Twenty 提供可配置的 CRM、AI Agent 和工作流，NocoCRM 则内置多个专用销售 Agent，直接覆盖线索跟进、商机管理、任务准备及审批等销售场景。

## Twenty

Twenty 是一款具有 Notion 风格界面的开源 CRM，提供联系人、公司、商机和自定义对象管理，支持多种数据视图、API 和工作流引擎。团队可以通过 AI 对话、自定义 Agent 和工作流实现销售任务自动化，并根据自身业务需求配置 CRM。

- 官网：[https://twenty.com/](https://twenty.com/)
- GitHub：[https://github.com/twentyhq/twenty](https://github.com/twentyhq/twenty)
- 产品文档：[https://docs.twenty.com/](https://docs.twenty.com/)
- 部署方式：云端、自托管

![1-1-twenty-sales-dashboard-lxjffj.png](https://static-docs.nocobase.com/1-1-twenty-sales-dashboard-lxjffj.png)

## NocoCRM

NocoCRM 是一款基于 NocoBase 3 构建的开源 AI CRM，内置 6 个负责线索跟进、商机跟进、审批审核、任务准备、公司信号和表单整理的销售 Agent。Agent 根据业务指导和触发条件在后台执行任务，由销售人员确认相关建议和数据修改。团队还可以使用 Coding Agent 在源码层面定制业务逻辑、数据模型和界面。

- 官网：[https://www.nocobase.com/solution-crm/](https://www.nocobase.com/solution-crm/)
- GitHub：[https://github.com/nocobase/NocoCRM](https://github.com/nocobase/NocoCRM)
- 产品文档：[https://docs.nocobase.com/apps/crm/](https://docs.nocobase.com/apps/crm/)
- 部署方式：自托管

![1-2-nococrm-overview-rbglz8.png](https://static-docs.nocobase.com/1-2-nococrm-overview-rbglz8.png)

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---


| 对比维度        | Twenty                                                        | NocoCRM                                                |
| --------------- | ------------------------------------------------------------- | ------------------------------------------------------ |
| 核心界面与体验  | 现代化 CRM 界面，支持多种数据视图及快捷键操作                 | 围绕销售流程设计，内置 Agent 建议、收件箱及审批模块    |
| AI 与自动化能力 | AI 对话、自定义 Agent、智能工作流及 MCP 集成                  | 内置 6 个销售 Agent 和销售专家，支持事件触发与定时任务 |
| 沟通渠道集成    | Google、Microsoft 邮件与日历同步，支持第三方应用扩展          | 邮件、WhatsApp                                         |
| 审批与权限治理  | 支持角色权限，Organization 套餐提供自定义角色、字段及行级权限 | 内置销售审批及角色权限，支持基于业务规则的 AI 审批建议 |
| 可扩展性        | 自定义对象、字段、REST/GraphQL API 及 TypeScript 应用扩展     | 基于 NocoBase 3，支持 Coding Agent 在源码层面定制      |
| 部署方式        | 云端、自托管                                                  | 自托管                                                 |

## 核心功能与实际工作流

**Twenty** 提供联系人、公司、商机管理、销售管道看板和自定义仪表盘等常见 CRM 功能。系统支持表格、看板等数据视图，以及筛选、分组和排序。用户可创建自定义对象和字段，根据业务需求调整数据模型。连接 Google 或 Microsoft 账户后，邮件和日历活动可关联到相应的 CRM 记录。团队还可以通过仪表盘和图表查看销售收入、成交量等关键指标。

![2-1-twenty-create-company-workflow-cba4aw.png](https://static-docs.nocobase.com/2-1-twenty-create-company-workflow-cba4aw.png)

**NocoCRM** 覆盖线索、商机、客户、任务与审批等标准 CRM 模块，并将销售 Agent 融入各个业务环节。用户可以粘贴客户邮件、聊天记录等内容，由表单整理 Agent 提取信息、填充字段并识别潜在的重复记录，经用户确认后创建记录。

![2-2-nococrm-ai-lead-capture-tbyh1v.png](https://static-docs.nocobase.com/2-2-nococrm-ai-lead-capture-tbyh1v.png)

从线索建档、商机跟进到任务准备和审批，Agent 会根据业务事件或定时任务分析相关信息，并在对应的业务记录和收件箱中提供建议，供销售人员处理。

## 上手与使用体验

**Twenty** 的界面设计简洁，支持多种数据视图和键盘快捷键。新用户可通过官网注册并试用云服务，也可以自行部署开源版本。官方文档提供 CSV 数据导入及迁移指南。团队可以通过界面配置数据对象、字段和工作流，自托管用户则需要自行配置服务器及运行环境，官方提供相关部署文档和 Docker 部署方案。

![3-1-twenty-opportunities-kanban-3u37ct.png](https://static-docs.nocobase.com/3-1-twenty-opportunities-kanban-3u37ct.png)

**NocoCRM** 提供无需注册的在线演示，用户可以通过预置的销售数据了解 CRM 界面及各个 Agent 的工作方式。系统包含线索、商机、审批、任务和 Agent 配置等多个模块，新用户需要一定时间熟悉各模块之间的关系。

![3-2-nococrm-inbox-pending-task-spdsh1.jpg](https://static-docs.nocobase.com/3-2-nococrm-inbox-pending-task-spdsh1.jpg)

连接邮箱或 WhatsApp 后，团队可以在相关客户记录中查看沟通内容，Agent 也可以利用这些信息分析客户情况并提供跟进建议。管理员可以通过业务指导、指令和 Skills 调整 Agent 的行为，更深入的功能定制则可以借助 Coding Agent 完成。

![3-3-nococrm-lead-follow-up-agent-settings-s50am9.jpg](https://static-docs.nocobase.com/3-3-nococrm-lead-follow-up-agent-settings-s50am9.jpg)

## AI 能力与自动化

Twenty 和 NocoCRM 都支持 AI Agent 与销售流程自动化。Twenty 提供可配置的 AI Agent 和工作流，团队可以根据自身销售流程设计自动化任务；NocoCRM 则内置多个具有明确业务职责的销售 Agent，覆盖常见的 B2B 销售场景。

![4-1-twenty-quick-lead-workflow-83zumy.png](https://static-docs.nocobase.com/4-1-twenty-quick-lead-workflow-83zumy.png)

**Twenty** 提供 AI 对话、自定义 Agent 和智能工作流。用户可以通过自然语言查询 CRM 数据，例如了解当前商机进展、分析客户信息或生成后续任务。

团队还可以在工作流中使用 AI，完成线索分类、信息提取、字段补全和内容生成等任务。开发者还可以通过 Twenty 的应用开发工具定义 Agent 和 Skills，并通过 MCP 接口连接外部 AI 工具。

![4-2-twenty-ai-campaign-draft-0d0rwh.png](https://static-docs.nocobase.com/4-2-twenty-ai-campaign-draft-0d0rwh.png)

**NocoCRM** 的 AI 直接嵌在销售流程里，由 6 个各管一个环节的 Agent 和一个对话助手“销售专家”组成。Agent 在后台按事件或定时运行，结果以建议卡片的形式出现在记录和收件箱里，由销售决定是否采纳。

![4-3-nococrm-sales-agents-overview-6oxwcb.png](https://static-docs.nocobase.com/4-3-nococrm-sales-agents-overview-6oxwcb.png)

- 线索整理与跟进：把客户邮件或聊天记录贴进来，表单整理 Agent 会填好线索表单并提示可能重复的记录。线索创建后，线索跟进 Agent 先联网查这家公司，再判断是继续跟进、长期培育、转为商机还是无效，并给出下一步。

![4-4-nococrm-inbox-opportunity-suggestion-f7aj1d.png](https://static-docs.nocobase.com/4-4-nococrm-inbox-opportunity-suggestion-f7aj1d.png)

- 商机巡检与公司信号：公司信号 Agent 每天早上搜索客户公司的公开新闻（融资、高管变动、经营风险等）。商机跟进 Agent 随后巡检，遇到商机停滞、成交日期临近或客户有重要新闻，就建议推进、暂停或放弃。

![4-5-nococrm-opportunity-follow-up-zpsjcj.png](https://static-docs.nocobase.com/4-5-nococrm-opportunity-follow-up-zpsjcj.png)

- 邮件与 WhatsApp：客户回信或发来消息后，跟进 Agent 会读取往来内容并重新评估。需要回复时，它把邮件草稿写进待办任务，销售检查后自己点发送。

![4-6-nococrm-discount-approval-review-qpmosz.png](https://static-docs.nocobase.com/4-6-nococrm-discount-approval-review-qpmosz.png)

- 审批与任务准备：折扣等条款超出标准时，审批审核 Agent 为审批人给出通过、有条件通过或驳回的建议，并附上拟好的意见。通话或拜访之前，任务准备 Agent 会整理好目标、当前进展、要问的问题和风险点。

管理员可以在业务指导中设置产品信息、定价规则、折扣限制和跟进要求，并通过指令及 Skills 调整各个 Agent 的行为。Agent 在相应的数据权限范围内工作，生成的建议由相关销售人员或审批人确认。

![4-7-nococrm-business-guidance-42puur.jpg](https://static-docs.nocobase.com/4-7-nococrm-business-guidance-42puur.jpg)

## 定价、套餐与限制

**Twenty CRM** 提供免费开源的自托管核心版本，云服务采用按用户订阅的收费模式，主要提供三个商业套餐：

- Pro：9 美元/用户/月，支持自定义数据模型、邮件与日历同步、智能工作流及一定额度的 AI 使用。
- Organization：39 美元/用户/月，增加自定义角色、字段及行级权限、SSO、审计日志和更多 AI 使用额度。
- Enterprise：50,000 美元/年起，提供专用计算资源、独立租户环境及企业级技术支持。

以上 Pro 和 Organization 价格为按年付费的月均价格。自托管用户可以免费使用开源核心功能，部分商业功能需要额外购买授权，同时需要承担服务器、AI 模型及运维成本。

**NocoCRM** 是基于 NocoBase 3 构建的免费开源应用，采用自托管部署方式，不按用户数量收取 CRM 软件订阅费。团队需要自行承担服务器、AI 模型调用及部署维护费用。

如果企业需要高级审批、企业级 SSO、完整审计日志或高可用集群等能力，可以根据需求选择 NocoBase 3 的商业版本。商业版本采用一次性永久授权模式。

- Twenty 官方定价：[https://twenty.com/pricing](https://twenty.com/pricing)
- NocoBase 3 官方定价：[https://www.nocobase.com/pricing](https://www.nocobase.com/pricing)

## 开源与架构

**Twenty** 的核心代码主要采用 AGPL-3.0 协议，部分代码采用 MIT 或商业许可。前端使用 React，后端使用 NestJS，数据库使用 PostgreSQL，支持通过 Docker 自行部署。

![6-1-twenty-custom-data-model-mu2pdw.png](https://static-docs.nocobase.com/6-1-twenty-custom-data-model-mu2pdw.png)

团队可以在产品界面中配置自定义对象、字段和工作流，并通过 REST、GraphQL API 或 MCP 与其他系统及 AI 工具连接。需要更深入的定制时，开发者可以使用官方应用开发工具，以 TypeScript 编写业务逻辑、界面组件及 AI Agent 扩展。

**NocoCRM** 是基于 NocoBase 3 构建的完整应用，源码公开在 GitHub，采用 [NocoBase License Agreement（NocoBase 许可协议）](https://www.nocobase.com/license/)。前端使用 React，服务端基于 Node.js 和 Hono，支持 SQLite、PostgreSQL 和 MySQL 数据库。

![6-2-nococrm-database-schema-rfc1fy.png](https://static-docs.nocobase.com/6-2-nococrm-database-schema-rfc1fy.png)

登录认证、权限管理、Agent、邮件、通知及定时任务等通用能力由 NocoBase Core 提供，线索、商机、审批等业务功能则由 NocoCRM 自身的应用代码实现。

团队可以直接接入常用的 Coding Agent 修改应用源码，也可以通过 NocoBase Studio 管理开发任务、代码审查、测试和发布。

在定制开发方面，Twenty 提供可视化配置及应用扩展机制，团队可以在现有 CRM 的基础上增加功能。NocoCRM 则将 CRM 作为独立应用交付，团队可以在 NocoBase 3 的统一底座上直接修改和维护应用源码。

## 选型建议

Twenty 和 NocoCRM 都支持自托管和深度定制，但适合不同的销售管理需求。

### 哪些团队适合 Twenty？

- 希望使用具有现代化界面、可视化看板和灵活数据模型的 CRM。
- 已有明确的销售流程，希望自行配置工作流和 AI Agent。
- 需要与现有业务系统、第三方应用及外部 AI 工具集成。
- 希望在云服务和自托管部署之间灵活选择。

Twenty 提供了较为完整的 CRM 配置和应用扩展能力，团队可以根据自身需求逐步建立销售自动化流程。

### 哪些团队适合 NocoCRM？

- 希望减少线索整理、商机跟进和会议准备等日常销售工作。
- 需要多个专用销售 Agent 协同处理不同业务任务。
- 希望通过业务指导统一销售规则，并保留对关键业务操作的人工确认。
- 需要借助 Coding Agent 在源码层面定制 CRM。

NocoCRM 更适合希望将 AI Agent 直接融入 B2B 销售流程的团队。目前产品处于 Beta 阶段，企业在正式部署前应结合自身业务流程评估功能成熟度及部署维护成本。

你可以通过 [Twenty 官网](https://twenty.com/) 了解其 CRM 配置及扩展能力，也可以通过 [NocoCRM 在线演示](https://www.nocobase.com/solution-crm/) 了解销售 Agent 在实际业务流程中的工作方式。

如果你还在比较其他 AI CRM，也可以阅读我们的 [Clarify vs NocoCRM 产品对比](https://www.nocobase.com/zh-CN/blog/clarify-vs-nococrm)，进一步了解云端与自托管 AI CRM 的差异。

如果这篇文章对你有所帮助，也欢迎分享给正在进行 CRM 选型的同事和朋友。



**相关阅读**

* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
* [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
* [企业如何在现有系统中引入 AI？](https://www.nocobase.com/zh-CN/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [如何用 AI 和 NocoBase 构建真实的业务系统：以汽车租赁管理系统为例](https://www.nocobase.com/zh-CN/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [10 个适合企业使用的开源 AI Agent 平台：从自动化到内部应用](https://www.nocobase.com/zh-CN/blog/open-source-ai-agent-platforms-for-business/)
* [如何用 AI 搭建一套可投入生产的工单系统](https://www.nocobase.com/zh-CN/blog/build-production-ready-ticketing-system-with-ai/)
