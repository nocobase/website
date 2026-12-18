ServiceNow ITAM 和 NocoITAM 都可以帮助企业管理 IT 资产从采购到报废的全过程，但两款产品在功能范围、部署方式和使用成本上有较大差异。

ServiceNow ITAM 覆盖硬件、软件、云成本和合同管理，可以与企业现有的 IT 服务管理和配置管理数据库（CMDB）联动，适合资产规模庞大、管理流程复杂的大型组织。

NocoITAM 是一款基于 NocoBase 构建的开源 IT 资产管理系统，支持自托管，内置 AI Agent，可以在采购审批、移动设备管理（MDM）数据核对和新人入职等环节提供建议。企业也可以根据自身需求修改源码，定制资产管理流程。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

本文将从核心功能、实际业务流程、AI 能力、定制方式和使用成本等方面进行对比，帮助你判断哪一款更适合自己的团队。

## ServiceNow ITAM

**[ServiceNow ITAM](https://www.servicenow.com/products/it-asset-management.html) 是运行在 ServiceNow AI 平台上的一组 IT 资产管理应用**，主要包括硬件资产管理（HAM）、软件资产管理（SAM）、云成本管理、合同管理、采购、产品目录和审计管理等功能。

这些应用运行在企业的 ServiceNow 实例中，可以与 CMDB、IT 服务管理（ITSM）和工作流等平台能力结合使用。对于非 IT 资产，ServiceNow 还提供企业资产管理（EAM）产品。

![1-1-servicenow-hardware-workspace-q5yiyj.png](https://static-docs.nocobase.com/1-1-servicenow-hardware-workspace-q5yiyj.png)

ServiceNow ITAM 主要采用云端 SaaS 部署方式，具体价格和本地部署条件需要联系销售团队确认。

## NocoITAM

**[NocoITAM](https://www.nocobase.com/zh-CN/solution-itam/) 是一款基于 NocoBase 构建的开源 IT 资产管理系统，目前处于 Beta 阶段，采用 [Apache License 2.0](https://github.com/nocobase/NocoITAM/blob/main/LICENSE)。**

NocoITAM 支持自托管，可以统一管理设备、配件、耗材、组件和软件授权，覆盖采购、到货入库、分配、借用、维修、盘点和报废的全过程。

系统内置资产管家、审批助手和 MDM 差异跟进等 AI Agent，分别负责资产查询与操作建议、审批分析和设备数据差异处理。

![1-2-nocoitam-to-dos-5jfeur.png](https://static-docs.nocobase.com/1-2-nocoitam-to-dos-5jfeur.png)

[NocoBase](https://www.nocobase.com/zh-CN/) 是面向 AI 开发的开源应用底座，当前版本为 NocoBase 3。企业可以在 NocoITAM 现有功能的基础上，使用 Claude Code、Codex 等编码工具，根据自身的资产管理需求进行定制开发。

## 核心功能对比

**ServiceNow ITAM** 的功能覆盖硬件、软件、云资源和合同等多个方面：

- **硬件资产管理**：覆盖硬件和耗材从申请到退役的全过程，包括更新换代、回收、维修和退货等流程，并支持通过移动端进行现场盘点。
- **软件资产管理**：支持软件名称规范化、软件授权与安装情况核对、闲置许可回收，以及针对 SAP 等大型软件厂商的专项许可管理。

![2-1-servicenow-ibm-compliance-blyl5i.png](https://static-docs.nocobase.com/2-1-servicenow-ibm-compliance-blyl5i.png)

- **SaaS 管理**：可以统计 Zoom、Smartsheet 等 SaaS 应用的使用情况，帮助企业识别闲置订阅。

![2-2-servicenow-saas-usage-imtuuj.png](https://static-docs.nocobase.com/2-2-servicenow-saas-usage-imtuuj.png)

- **云成本管理**：跟踪公有云资源的使用情况和相关支出。
- **合同管理**：管理供应商合同及其关联的资产和授权信息。

资产记录还可以与 CMDB 中的配置项关联并同步，从而与 IT 服务管理、变更管理等流程联动。

**NocoITAM** 主要覆盖中小型 IT 团队日常的资产管理需求：

- **硬件资产管理**：逐台管理设备，按数量管理配件、耗材和组件。
- **软件授权管理**：支持永久授权和订阅，授权席位可以分配给员工或设备。

![2-3-nocoitam-subscription-seats-zqzicb.png](https://static-docs.nocobase.com/2-3-nocoitam-subscription-seats-zqzicb.png)

- **资产生命周期管理**：通过业务单据管理采购、维修、盘点和报废等流程。
- **员工资产管理**：查看员工名下的资产，处理新人入职时的设备配备和员工离职时的资产回收。
- **风险提醒与报表**：提供资产风险提醒、团队待办和 10 张内置报表。

![2-4-nocoitam-reports-overview-01ymhg.png](https://static-docs.nocobase.com/2-4-nocoitam-reports-overview-01ymhg.png)

NocoITAM 目前不包含独立的 CMDB、IT 服务台、云成本管理或针对大型软件厂商的专项许可合规分析。如果这些是企业的核心需求，ServiceNow ITAM 的功能覆盖更加全面。

## 资产生命周期管理与定制方式

两款产品都覆盖了 IT 资产从采购到报废的生命周期，但在流程管理和定制方式上有所不同。

**ServiceNow ITAM** 提供多个可配置的资产管理流程，包括硬件申请、更新换代、回收、维修与退货等，并可以与采购、合同和服务目录联动。

![3-1-servicenow-disposed-assets-28br9e.png](https://static-docs.nocobase.com/3-1-servicenow-disposed-assets-28br9e.png)

企业可以根据不同部门、地区和业务单元的管理要求，配置相应的工作流和审批规则。对于已经使用 ServiceNow 的企业，资产管理也可以纳入现有的 IT 服务管理体系。

**NocoITAM** 提供了预设的资产管理流程。设备通过分配、借出、归还、调拨等操作更新状态，采购、维修、盘点和报废分别通过独立的业务单据进行管理，其中采购和报废支持审批。

![3-2-nocoitam-disposal-board-t0j2m6.png](https://static-docs.nocobase.com/3-2-nocoitam-disposal-board-t0j2m6.png)

系统每月自动计算资产折旧，并对借用逾期、保修到期和订阅续订等事项进行提醒。

对于有个性化需求的企业，由于 NocoITAM 开放了应用源码，开发人员可以使用 Claude Code、Codex 等编码工具，在现有系统的基础上增加资产字段、调整审批逻辑，或对接企业内部的其他业务系统。

![3-3-nocoitam-reports-overview-lbuuub.png](https://static-docs.nocobase.com/3-3-nocoitam-reports-overview-lbuuub.png)

## 采购流程

**ServiceNow ITAM** 提供采购和产品目录等功能，可以与服务目录中的申请和审批流程结合使用。

![4-1-servicenow-procurement-workspace-cvj6zn.png](https://static-docs.nocobase.com/4-1-servicenow-procurement-workspace-cvj6zn.png)

以软件采购为例，当员工提交软件申请后，AI Agent 可以根据现有授权情况分配可用许可。如果许可不足，则可以生成相应的采购单。对于 Microsoft 软件，还支持许可分配。

![4-2-servicenow-software-sourcing-77aqn9.png](https://static-docs.nocobase.com/4-2-servicenow-software-sourcing-77aqn9.png)

**NocoITAM** 的采购单提交后进入审批，审批通过后下单，到货时按采购明细入库，系统自动为设备生成资产编号。

![4-3-nocoitam-purchase-order-d39bu9.png](https://static-docs.nocobase.com/4-3-nocoitam-purchase-order-d39bu9.png)

配置 AI 模型并启用审批助手后，系统会在采购单提交审批时，核对现有库存、闲置设备、历史采购单价和类似申请，并为审批人提供建议、起草审批意见。

例如，某部门申请采购 5 台笔记本电脑，审批助手发现库存中已有 3 台符合要求的设备，便可以建议优先使用现有库存，只采购剩余的 2 台。

审批人可以参考这些信息，决定是否批准采购申请。

![4-4-nocoitam-approval-advice-u3ebls.png](https://static-docs.nocobase.com/4-4-nocoitam-approval-advice-u3ebls.png)

## 设备数据同步与核对

**ServiceNow ITAM** 可以通过 Service Graph Connector 对接 Jamf、Microsoft Intune 等设备管理平台，将设备数据导入 CMDB。

![5-1-servicenow-connector-overview-kf9iyr.png](https://static-docs.nocobase.com/5-1-servicenow-connector-overview-kf9iyr.png)

软件安装数据则可以通过 ServiceNow Discovery、Agent Client Collector、SCCM 等工具获取，用于软件资产识别、授权核对和合规分析。

![5-2-servicenow-discovered-inventory-ta8c9m.png](https://static-docs.nocobase.com/5-2-servicenow-discovered-inventory-ta8c9m.png)

**NocoITAM** 支持对接 Microsoft Intune 和 Jamf Pro。完成连接配置后，系统每晚自动同步设备数据，并根据设备序列号与资产台账进行核对。

![5-3-nocoitam-mdm-connections-t5cra3.png](https://static-docs.nocobase.com/5-3-nocoitam-mdm-connections-t5cra3.png)

同步完成后，MDM 差异跟进 Agent 会分析数据差异，生成处理建议，并根据差异类型分配给相应的负责人。

例如：

- 当设备管理平台中的实际使用人与台账记录不一致时，由设备负责人核实。
- 当设备管理平台中存在某台设备，但资产台账中没有对应记录时，由资产管理员处理。

相关人员可以在收件箱中查看建议，确认后按相应的方式处理差异。

![5-4-nocoitam-mdm-review-8c4cby.png](https://static-docs.nocobase.com/5-4-nocoitam-mdm-review-8c4cby.png)

## AI Agent 与自动化能力

**ServiceNow ITAM** 为硬件和软件资产管理分别提供了 AI Agent 工作流。

![6-1-servicenow-hardware-analysis-g05e9z.png](https://static-docs.nocobase.com/6-1-servicenow-hardware-analysis-g05e9z.png)

在硬件资产管理中，AI Agent 可以处理设备申请并提供维修指导。在软件资产管理中，多个 Agent 可以协同处理软件申请，包括分配已有许可、创建采购单和分配 Microsoft 许可等。

ServiceNow 还提供 AI Agent Orchestrator，用于协调多个 AI Agent 共同完成业务任务。具体可用的 AI 功能、模型服务和授权范围取决于所使用的产品版本及订阅方案。

**NocoITAM** 内置了面向资产管理场景的 AI Agent，配置 AI 模型后即可使用相应的 AI 功能。

- **资产管家**：通过自然语言查询资产信息，根据用户需求生成操作方案，经用户确认后执行。

![6-3-nocoitam-asset-steward-vroez1.png](https://static-docs.nocobase.com/6-3-nocoitam-asset-steward-vroez1.png)

- **审批助手**：在采购和报废申请提交审批后，分析相关业务数据，提供审批建议并起草审批意见。
- **MDM 差异跟进**：在设备数据同步后，分析设备管理平台与资产台账之间的差异，生成处理建议。

此外，NocoITAM 还可以从报价单中提取信息并填充采购单，或根据现有库存和公司的设备配置标准，为新入职的员工推荐设备。

![6-4-nocoitam-onboarding-kit-isrjb4.png](https://static-docs.nocobase.com/6-4-nocoitam-onboarding-kit-isrjb4.png)

管理员可以通过**业务指导**设置公司的采购预算、设备配置标准和更换周期等规则，供 AI Agent 在分析和生成建议时参考。

![6-5-nocoitam-business-guidance-2i3gk1.png](https://static-docs.nocobase.com/6-5-nocoitam-business-guidance-2i3gk1.png)

企业可以自行选择 DeepSeek、OpenAI、Claude、Gemini、通义千问等模型，也可以接入自行部署的模型，根据自身的数据安全要求选择合适的模型服务。

## 定价与部署方式

**ServiceNow ITAM** 采用商业订阅模式，官网未公布统一的订阅价格，需要联系销售团队获取报价。

其中，硬件资产管理（HAM）和软件资产管理（SAM）均采用订阅单位（Subscription Units）计费。不同类型的受管资源，如终端电脑、服务器和软件订阅用户，会按照相应的比例折算为订阅单位。具体费用取决于企业选择的产品和管理规模。

**NocoITAM 免费开源，采用 Apache License 2.0，支持自行部署，不按用户数量或资产数量收费。** 企业可以免费使用现有功能，也可以根据业务需求修改源码。


| 比较维度    | ServiceNow ITAM                              | NocoITAM                                                    |
| ----------- | -------------------------------------------- | ----------------------------------------------------------- |
| 产品价格    | 商业订阅，需联系销售获取报价                 | 免费开源                                                    |
| 计费方式    | 按订阅单位计费，不同类型的受管资源按比例折算 | 不按用户或资产数量收费                                      |
| 部署方式    | 以云端 SaaS 为主                             | 自托管                                                      |
| AI 使用费用 | 根据所选产品及 AI 功能授权方案确定           | AI 功能内置，模型调用费用由所选服务商决定，也可自行部署模型 |
| 其他投入    | 实施、系统集成及定制开发等                   | 服务器、部署维护及定制开发等                                |

随着企业管理的设备和软件授权数量增加，ServiceNow ITAM 可能需要购买更多订阅单位。对于 NocoITAM，资产规模的增长不会产生额外的软件许可费用，但可能需要相应增加服务器资源。

如果暂时不需要 AI 功能，企业也可以在不接入任何 AI 模型的情况下，正常使用 NocoITAM 的资产台账、采购、维修、盘点、报废和设备数据同步等功能。

## 选型建议

**ServiceNow ITAM** 更适合资产规模大、业务分布在多个地区和部门的大型组织，尤其是已经使用 ServiceNow IT 服务管理或 CMDB，希望进一步管理软件许可合规、云成本，并将资产管理与现有 IT 流程整合的企业。

如果企业需要统一管理复杂的 IT 基础设施和软件授权，可以优先评估 ServiceNow ITAM，同时考虑订阅费用、实施周期和后续维护成本。

**NocoITAM** 更适合希望自主部署和管理 IT 资产的中小型团队。如果你的主要需求是维护资产台账、管理采购审批和设备流转、定期核对 Intune 或 Jamf 中的设备数据，同时希望根据自身业务需求调整系统，可以考虑 NocoITAM。

对于具备一定技术能力的团队，NocoITAM 开放的应用源码也方便企业在现有功能的基础上持续开发和维护。

NocoITAM 目前处于 Beta 阶段。你可以先通过[在线演示](https://solutions-cn.nocobase.com/itam/)了解实际业务流程，也可以从 [GitHub](https://github.com/nocobase/NocoITAM) 获取源码，在自己的环境中部署和评估。

如果这篇文章对你有所帮助，也欢迎分享给正在进行 IT 资产管理系统选型的同事和朋友。



**相关阅读**

* [Snipe-IT vs. NocoITAM：两款开源 IT 资产管理系统的功能与 AI 对比](https://www.nocobase.com/zh-CN/blog/snipe-it-vs-nocoitam/)
* [InvGate vs. NocoITAM：商业 IT 资产管理平台与开源 Agent 资产管理的对比](https://www.nocobase.com/zh-CN/blog/invgate-vs-nocoitam/)
* [如何让 Coding Agent 开发的企业内部系统长期安全、可控、可维护](https://www.nocobase.com/zh-CN/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：开源 AI CRM 功能、自动化与定价对比](https://www.nocobase.com/zh-CN/blog/twenty-vs-nococrm/)
* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
* [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
* [企业如何在现有系统中引入 AI？](https://www.nocobase.com/zh-CN/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [如何用 AI 和 NocoBase 构建真实的业务系统：以汽车租赁管理系统为例](https://www.nocobase.com/zh-CN/blog/build-car-rental-management-system-with-ai-and-nocobase/)
