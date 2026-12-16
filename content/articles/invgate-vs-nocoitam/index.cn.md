InvGate 和 NocoITAM 都是 IT 资产管理（ITAM）系统，可以帮助 IT 团队管理设备、软件授权和采购成本，但两者的侧重点有所不同。

InvGate Asset Management 是一款商业 IT 资产管理产品，擅长自动发现网络中的设备、管理软件许可合规，并可以与 InvGate 的服务台产品配合使用。

NocoITAM 是一款基于 NocoBase 构建的开源、自托管 IT 资产管理系统。除了内置 AI Agent，企业还可以将现有的 NocoITAM 系统作为起点，使用 Claude Code、Codex 等 Coding Agent 修改和扩展系统功能，使其更贴合自身的资产管理需求。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

## InvGate

**InvGate 由 InvGate Asset Management 和 InvGate Service Management 两款产品组成。** 两者分别订阅、分别收费。本文主要对比 Asset Management；NocoITAM 自带的审批和入职离职功能，在 InvGate 中由 Service Management 提供，所以这两部分也会提到它。Asset Management 负责资产发现、硬件与软件清单、许可合规、合同与供应商管理以及 CMDB（配置管理数据库，记录 IT 组件及其依赖关系）；Service Management 是服务台产品，负责工单、服务目录、审批和自动化流程。

![1-1-invgate-asset-profile-wvctdb.jpg](https://static-docs.nocobase.com/1-1-invgate-asset-profile-wvctdb.jpg)

- 官网：[https://invgate.com/](https://invgate.com/)
- 价格：[https://invgate.com/pricing](https://invgate.com/pricing)
- 部署方式：云端 SaaS；本地部署（仅限 Enterprise 版）

## NocoITAM

**NocoITAM 是一款基于 NocoBase 构建的开源 IT 资产管理系统，目前处于 Beta 阶段，采用 Apache License 2.0。**

NocoBase 是面向 AI 开发的开源应用底座，当前版本为 NocoBase 3，早期的 NocoBase 2 是 AI + 无代码开发平台，目前仍在维护。企业可以在 NocoITAM 现有功能的基础上，使用 Claude Code、Codex 等编码工具，根据自身的资产管理需求进行定制开发。

NocoITAM 将设备、配件、耗材、组件和软件授权统一管理，覆盖采购、到货入库、分配、借用、维修、盘点和报废的全过程。

系统内置三个 AI Agent，包括可以对话的资产管家，以及在后台工作的审批助手和 MDM 差异跟进。企业可以自行选择 AI 模型，也可以接入自己部署的模型。

![2-1-nocoitam-to-dos-v9tqvo.png](https://static-docs.nocobase.com/2-1-nocoitam-to-dos-v9tqvo.png)

- 官网：[https://www.nocobase.com/solution-itam/](https://www.nocobase.com/solution-itam/)
- GitHub：[https://github.com/nocobase/NocoITAM](https://github.com/nocobase/NocoITAM)
- 产品文档：[https://docs.nocobase.com/zh-CN/apps/itam/](https://docs.nocobase.com/zh-CN/apps/itam/)
- 部署方式：开源自托管

下面从资产发现与台账、采购与审批、MDM 对接、入职与离职、AI 能力以及价格与部署六个方面对比两者。

## 资产发现与台账

**InvGate 的核心能力是自动发现。**它提供可安装在 Windows、macOS、Linux 和 Android 上的采集代理，也支持通过 SNMP、WMI、SSH 等方式无代理扫描网络设备，并能发现 AWS、Azure 中的云资源和 Apple 商务管理中的设备。在此基础上，它提供软件清单、软件名称规范化、使用情况统计和许可合规报告，以及合同与供应商管理、折旧估算、保修提醒和可视化的 CMDB。对于设备数量多、分布广、需要掌握网络中“到底有什么”的组织，这是 InvGate 的主要优势。

![3-1-invgate-discovery-results-mlvhm9.jpg](https://static-docs.nocobase.com/3-1-invgate-discovery-results-mlvhm9.jpg)

**NocoITAM 不做网络扫描**，设备信息来自人工登记、CSV 导入、采购到货入库，以及与 Microsoft Intune、Jamf Pro 的同步。它的台账覆盖逐台管理的设备，按数量管理的配件、耗材和组件，以及软件授权：

- 设备记录所有权（自有、租赁、借用或员工自带）、保修、折旧方式和账面价值，系统每月自动重算折旧；
- 软件授权分为永久授权和订阅，席位可以按人员或按设备分配，系统会检查席位是否超量，以及订阅中未分配的席位是否过多；
- 维修、盘点和报废各有独立的单据，每条记录都保留完整历史。

![3-2-nocoitam-disposals-zokbzt.png](https://static-docs.nocobase.com/3-2-nocoitam-disposals-zokbzt.png)

两者都支持资产全生命周期管理，差异主要在于资产信息的获取和后续管理方式。InvGate 可以自动发现网络中的设备，并结合软件使用情况和许可合规进行管理。NocoITAM 则以资产台账为基础，将采购、库存、人员分配和设备核对等业务流程关联起来。

## 采购与审批

**InvGate** 的采购单功能包含在 Asset Management 的 Pro 和 Enterprise 版中；根据 InvGate 博客的介绍，采购单会经过草稿、已批准、已下单、部分到货、已到货和关闭等状态，并可以按明细创建资产记录。如果企业希望通过服务目录提交采购申请，并配置多级审批、并行审批或条件审批等流程，可以另外订阅 InvGate Service Management。

![4-1-invgate-purchase-order-l6lnnn.png](https://static-docs.nocobase.com/4-1-invgate-purchase-order-l6lnnn.png)

**NocoITAM** 把采购与审批放在同一个系统中：采购单提交后进入审批，批准后下单，到货时按明细入库，设备自动生成资产编号。采购单提交审批时，**审批助手**会替审批人核对：

- 同型号、同分类中有没有可以直接分配的库存设备或闲置设备；
- 这个型号以往的采购单价是多少；
- 过去类似的申请是怎么批的；
- 申请说明是否完整。

核对完成后，审批助手会给出建议并起草审批意见。例如，某部门申请采购 5 台电脑，库存中已有 3 台符合要求的同型号设备，审批助手就可以建议优先使用现有库存，只采购剩余的 2 台。

![4-2-nocoitam-approval-inbox-2tex7m.png](https://static-docs.nocobase.com/4-2-nocoitam-approval-inbox-2tex7m.png)

审批人可以根据这些信息决定是否批准申请，减少因不了解库存情况而产生的重复采购。

## MDM 对接

**InvGate** 支持 Microsoft Intune、Jamf、SOTI MobiControl、SCCM 等设备管理平台，以及 Entra ID、Okta、Google Workspace 等身份平台。根据其价格页，这些对接在所有版本中都可以使用。同步来的数据进入资产清单和 CMDB，与自动发现的结果一起使用。

![5-1-invgate-discovery-sources-intune-hn0ua1.jpg](https://static-docs.nocobase.com/5-1-invgate-discovery-sources-intune-hn0ua1.jpg)

**NocoITAM** 目前对接 Microsoft Intune 和 Jamf Pro，每晚同步一次，按序列号与台账核对。同步之后，**MDM 差异跟进**会把核对出的差异整理成一份处理方案，并分给对应的人：

- 使用人与台账不一致，交给设备负责人，按 MDM 更新；
- MDM 中有、台账中没有的设备，交给资产管理员登记；
- 长时间未上线、无法判断是否已归还的设备，标为“需人工处理”，并写明理由。

负责人可以在收件箱中查看每项差异的处理建议及原因，勾选需要执行的操作，确认后批量处理。对于需要进一步核实或在 MDM 平台中操作的事项，系统会单独列出，交由相关人员处理。

![5-2-nocoitam-mdm-review-s9cmeg.png](https://static-docs.nocobase.com/5-2-nocoitam-mdm-review-s9cmeg.png)

InvGate 支持对接更多设备管理平台，NocoITAM 则进一步将核对结果整理为具体的处理建议，并分配给相应的负责人。

## 入职与离职

**InvGate 的入职和离职流程模板由 Service Management 提供，需要另外订阅。** 入职流程从经理填写表单开始，经人事审批后，在 Azure AD、Google Workspace 或 Okta 中创建账号，再由 IT 准备设备，并在 Asset Management 中把设备关联到新员工。离职流程则涵盖离职面谈、取消门禁、停用各类账号、由 IT 经理确认设备归还，并记录资产状况。这套流程的优势在于跨部门协作和账号的自动开通与停用。

![6-1-invgate-offboarding-workflow-wi377x.png](https://static-docs.nocobase.com/6-1-invgate-offboarding-workflow-wi377x.png)

**NocoITAM** 的入职与离职围绕资产展开。管理员按部门和职位设置**入职配置**，规定新人应该领到哪些设备、配件和软件席位。

录入新员工的部门、职位和入职日期后，系统会根据入职配置列出需要准备的设备、配件和软件席位，并优先推荐与新人办公地点一致、剩余保修期较长的库存设备。

![6-2-nocoitam-devices-7p0o1w.png](https://static-docs.nocobase.com/6-2-nocoitam-devices-7p0o1w.png)

如果库存不足，系统还会检查入职前能够到货的采购单，以及其他员工离职时预计归还的设备。仍有缺口时，系统会显示缺少的数量和最晚下单日期，方便 IT 人员安排采购。

![6-3-nocoitam-purchase-order-detail-21l2bj.png](https://static-docs.nocobase.com/6-3-nocoitam-purchase-order-detail-21l2bj.png)

员工离职时，系统列出其名下的设备、配件和授权席位，以及他负责的盘点等记录，逐项跟踪收回与移交，直到全部完成。

## AI 能力

**InvGate Asset Management** 的 AI 功能主要用于资产查询、信息补全和风险识别。

- **智能搜索**：使用自然语言查询资产数据。
- **智能推荐**：提示需要优先处理的事项，例如需要更新的硬件、未分配的许可、没有负责人的高价值资产和即将到期的保修。
- **Atlas**：补充设备的停产和停止支持日期，管理员可以为不同字段设置自动填写、等待审核或关闭。
- **MCP 集成**：支持通过 Claude、Copilot 等外部 AI 助手查询资产信息，目前提供只读访问能力。

![7-1-invgate-dashboard-smart-search-cj3d5o.jpg](https://static-docs.nocobase.com/7-1-invgate-dashboard-smart-search-cj3d5o.jpg)

另外，InvGate Service Management 还提供虚拟服务助手、工单分类和智能分派等面向服务台的 AI 功能，需要单独订阅。

**NocoITAM** 内置三个 AI Agent，分别参与不同的资产管理工作。


| AI Agent     | 工作方式       | 主要职责                                                   |
| ------------ | -------------- | ---------------------------------------------------------- |
| 资产管家     | 对话交互       | 查询资产信息，提出操作建议，由用户确认后执行               |
| 审批助手     | 提交审批后触发 | 核对库存、闲置设备、历史价格和同类申请，起草审批意见       |
| MDM 差异跟进 | 完整同步后触发 | 分析设备管理平台与台账之间的差异，生成处理建议并分配负责人 |

![7-2-nocoitam-ai-agents-chat-i23wkz.png](https://static-docs.nocobase.com/7-2-nocoitam-ai-agents-chat-i23wkz.png)

除了上述三个 Agent，NocoITAM 还在部分业务页面中提供 AI 功能。例如，用户可以粘贴供应商的报价单或送货单，由 AI 提取信息并填入采购单表单，再由用户核对和提交。

![7-3-nocoitam-purchase-capture-9wgeqx.png](https://static-docs.nocobase.com/7-3-nocoitam-purchase-capture-9wgeqx.png)

管理员可以通过**业务指导**设置公司的预算标准、设备配置标准和更换周期，供 Agent 在处理业务时参考。

企业可以自行选择 AI 模型及服务提供商，也可以接入本地部署的模型。实际的数据传输范围取决于所使用的模型、外部服务及相关配置。

## 价格与部署


| 项目     | InvGate Asset Management                                                                                           | NocoITAM                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------- |
| 许可方式 | 商业订阅，按年付费                                                                                                 | 开源，Apache License 2.0                              |
| 计价单位 | 按 IP 设备计价，每个 IP 设备包含 2 个非 IP 设备额度                                                                | 不按设备或用户数量收费                                |
| 软件费用 | Starter：1,499 美元/年，包含 500 个 IP 设备；Pro：5 美元/IP 设备/年，2,500 美元/年起；Enterprise：12,000 美元/年起 | 免费                                                  |
| 服务台   | Service Management 单独订阅，按服务台坐席计费，1,499 美元/年起                                                     | 不包含独立的服务台系统                                |
| 部署方式 | 云端 SaaS、本地部署（仅 Enterprise）                                                                               | 自托管                                                |
| 其他成本 | 根据部署方式和所选服务而定                                                                                         | 服务器、部署维护、AI 模型调用及可能产生的定制开发费用 |
| 试用方式 | 30 天免费试用                                                                                                      | 在线体验或自行部署，目前处于 Beta 阶段                |

InvGate 的软件许可管理、供应商管理和采购单等功能仅在 Pro 及以上版本中提供。NocoITAM 可以免费部署和使用，企业需要自行承担服务器、日常维护及 AI 模型的相关成本。

## 如何选择

**如果你的团队需要自动发现和集中管理大量 IT 资产，可以优先考虑 InvGate。**

对于设备数量多、分布广，需要统一管理软件许可合规的企业，InvGate 提供了比较完整的资产发现和管理功能。如果还需要通过服务台处理工单、服务申请及跨部门的入离职流程，也可以搭配 InvGate Service Management 使用。

**如果你的团队更关注资产利用率、采购成本和业务流程的灵活性，可以考虑 NocoITAM。**

例如，希望在采购前优先利用现有库存和闲置设备，定期核对 Intune、Jamf 与资产台账之间的差异，或者为频繁入职的员工提前准备设备和软件授权。

NocoITAM 支持自托管，企业可以自主选择 AI 模型，也可以基于 NocoBase，使用 Claude Code、Codex 等编码工具定制自己的资产管理流程。目前 NocoITAM 处于 Beta 阶段，建议结合实际业务需求和团队的部署维护能力进行评估。

你可以通过 [NocoITAM 在线体验](https://solutions-cn.nocobase.com/itam/)了解具体的操作流程，或阅读 [产品文档](https://docs.nocobase.com/zh-CN/apps/itam/)，在自己的环境中部署和评估。

如果这篇文章对你有所帮助，也欢迎分享给正在选择 IT 资产管理系统的同事和朋友。

**相关阅读**

* [如何让 Coding Agent 开发的企业内部系统长期安全、可控、可维护](https://www.nocobase.com/zh-CN/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：开源 AI CRM 功能、自动化与定价对比](https://www.nocobase.com/zh-CN/blog/twenty-vs-nococrm/)
* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
* [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
* [企业如何在现有系统中引入 AI？](https://www.nocobase.com/zh-CN/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [如何用 AI 和 NocoBase 构建真实的业务系统：以汽车租赁管理系统为例](https://www.nocobase.com/zh-CN/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [10 个适合企业使用的开源 AI Agent 平台：从自动化到内部应用](https://www.nocobase.com/zh-CN/blog/open-source-ai-agent-platforms-for-business/)
* [如何用 AI 搭建一套可投入生产的工单系统](https://www.nocobase.com/zh-CN/blog/build-production-ready-ticketing-system-with-ai/)
