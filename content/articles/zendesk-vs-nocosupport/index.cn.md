之前我们在《[开源 Zendesk 替代，自部署 AI 工单系统](https://www.nocobase.com/zh-CN/blog/open-source-zendesk-alternatives-self-hosted-ai-ticketing-systems/)》中，介绍了几款可以自主部署的开源工单系统，并从工单管理、权限、扩展性和 AI 能力等方面进行了比较。

这一次，我们将结合具体的 B2B 客户支持场景，对比 Zendesk 和 NocoSupport。

[Zendesk](https://www.zendesk.com/) 是一款商业化的客户服务平台，提供工单管理、在线聊天、电话客服、知识库、AI Agent 和第三方应用集成等功能。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

[NocoSupport](https://github.com/nocobase/NocoSupport) 是一款基于 NocoBase 构建的开源客户支持工单系统，目前处于 Beta 阶段，主要面向 B2B 客户支持团队，支持自托管。

**对于一家为企业客户提供技术支持的软件公司来说，这两款客服系统有什么区别？**

我们以一家 ERP 软件公司为例。

假设它的客户「北湾食品」购买了标准支持服务，服务时间为工作日 9:00–18:00，高优先级工单需要在 4 个工作小时内首次回复。

周四下午两点，北湾食品的财务主管在双方共用的 Slack 频道中反馈了一个问题：

> 月结时导出的发票金额和总账对不上。

从收到这条消息，到研发团队修复 Bug，再到客服通知客户并关闭工单，我们来看看 Zendesk 和 NocoSupport 分别如何处理，以及一个 10 人的客户支持团队需要承担多少使用成本。

## 1. 客户如何提交问题？

在 B2B 客户支持中，企业经常通过 Slack、Microsoft Teams 或飞书群与客户保持沟通。客户在群里提出的问题，如何转为一张可以持续跟进的工单？

**Zendesk** 提供邮件、网页表单、在线聊天、WhatsApp、电话等多种客户沟通渠道。

对于使用 Slack 的团队，可以安装官方提供的 [Slack for Zendesk Support 集成](https://support.zendesk.com/hc/en-us/articles/4408843621530-Using-the-Slack-for-Zendesk-Support-integration)。配置完成后，北湾食品的财务主管可以在 Slack Connect 共享频道中通过 `@zendesk` 创建工单。

![1-1-zendesk-slack-ticket-61yfen.png](https://static-docs.nocobase.com/1-1-zendesk-slack-ticket-61yfen.png)

**NocoSupport** 支持将 Slack、Microsoft Teams、Discord、飞书等渠道中的群组或频道与客户公司绑定，也支持邮件、WhatsApp、微信客服和客户工单中心等渠道。

技术支持团队可以提前将 Slack 共享频道绑定到北湾食品。客户在频道中 @ 机器人提交问题后，系统会创建对应的工单，客服在工单中发送的回复也会回到原来的频道。

![1-2-nocosupport-slack-channel-binding-t468cc.png](https://static-docs.nocobase.com/1-2-nocosupport-slack-channel-binding-t468cc.png)

如果企业还需要网站实时聊天、电话客服等功能，Zendesk 提供的渠道选择更加丰富。

## 2. 如何根据客户购买的服务计算 SLA？

根据北湾食品购买的标准支持服务，这张周四下午 2 点提交的高优先级工单，最晚需要在当天 6 点前首次回复。

如果客户在下午 5 点提交同样的问题，当天只剩下 1 个工作小时，其余 3 个小时将顺延至下一个工作日，首次响应截止时间为周五中午 12 点。

Zendesk 和 NocoSupport 都可以管理这类 SLA（Service Level Agreement，服务级别协议），但配置方式有所不同。

### Zendesk

Zendesk 通过组织（Organization）管理企业客户及其联系人，支持根据邮箱域名自动将用户归入相应的组织。

企业可以通过组织标签、自定义字段及业务规则记录客户的服务等级。例如，为北湾食品添加 `standard` 标签，再根据相应的条件配置 SLA 策略。

Zendesk 支持为不同优先级的工单设置首次回复时间、后续回复时间、定期更新频率和解决时间等指标，并按照设定的工作时间或自然时间计算。

![2-1-zendesk-first-reply-targets-zff4x5.png](https://static-docs.nocobase.com/2-1-zendesk-first-reply-targets-zff4x5.png)

需要注意的是，Zendesk 的 SLA 依赖系统提供的工单优先级字段。如果工单没有设置优先级，相应的 [SLA 策略](https://support.zendesk.com/hc/en-us/articles/4408829459866-Defining-SLA-policies)将无法生效。

### NocoSupport

NocoSupport 将客户公司、联系人和所购服务关联起来。企业可以在服务目录中为不同的服务等级设置工作时间，以及不同优先级对应的首次响应、后续响应和解决时限。

![2-2-nocosupport-service-catalog-cjf72u.png](https://static-docs.nocobase.com/2-2-nocosupport-service-catalog-cjf72u.png)

客户购买服务后，可以在客户公司下直接记录服务名称、生效时间和到期时间。

![2-3-nocosupport-customer-services-v7ugji.png](https://static-docs.nocobase.com/2-3-nocosupport-customer-services-v7ugji.png)

由于北湾食品的 Slack 频道已经与客户公司绑定，工单创建后，系统可以识别其当前生效的标准支持服务，并根据工单优先级计算处理时限。如果客户没有生效中的服务，则按照默认服务计算。

客服人员可以在工单列表中查看即将超时或已经超时的工单，也可以在工单详情中查看各项 SLA 的完成情况。

更多配置方式可以参考 [NocoSupport 服务与 SLA 文档](https://docs.nocobase.com/zh-CN/apps/support/services-and-sla/)。

## 3. 如何分配工单和处理同类问题？

月结期间，另外两家企业也反馈了发票导出金额与总账不一致的问题。虽然三家企业分别提交了工单，但这些问题可能来自同一个程序 Bug。

**Zendesk** 可以通过业务规则将工单分配给相应的团队或客服人员。使用 Copilot 的[智能分诊功能](https://support.zendesk.com/hc/en-us/articles/4964463770650-About-intelligent-triage)后，还可以根据客户消息识别问题主题、语言、情绪和自定义实体，辅助工单分类和分配。

![3-1-zendesk-tickets-by-intent-w6jz25.png](https://static-docs.nocobase.com/3-1-zendesk-tickets-by-intent-w6jz25.png)

对于多个客户反馈的同一问题，客服可以创建一张问题工单（Problem），将相关的事件工单（Incident）关联到这张问题工单。当问题工单被标记为已解决时，关联的事件工单也会同步标记为已解决。

![3-2-zendesk-linked-incidents-xqffya.png](https://static-docs.nocobase.com/3-2-zendesk-linked-incidents-xqffya.png)

**NocoSupport** 的分诊 Agent 会为新工单添加标签、判断优先级，并查找近 30 天内反馈相同问题的工单。

如果 Agent 发现其他客户也遇到了相同的发票导出问题，会将这些工单归为一组。客服可以查看相关工单，确认它们是否由同一个 Bug 引起，也可以调整 Agent 的分组结果。

![3-3-nocosupport-similar-tickets-h0qqg6.webp](https://static-docs.nocobase.com/3-3-nocosupport-similar-tickets-h0qqg6.webp)

## 4. AI Agent 能为客服团队做什么？

面对发票金额与总账不一致的问题，客服通常需要确认客户使用的 ERP 版本、此前是否出现过类似问题，以及研发团队是否已经提供了解决方案。

Zendesk 和 NocoSupport 都提供 AI Agent，但 AI 参与客户支持工作的方式有所不同。


| 比较维度     | Zendesk                                          | NocoSupport                                              |
| ------------ | ------------------------------------------------ | -------------------------------------------------------- |
| 工单分诊     | 识别问题主题、语言、情绪和自定义实体             | 添加标签、判断优先级、识别同类工单                       |
| 问题调查     | 结合知识库、业务流程及已配置的外部工具获取信息   | 查询历史工单、知识库、关联任务及授权的 GitHub 仓库       |
| 客服辅助     | Copilot 提供回复及下一步操作建议                 | 生成调查备注、工单摘要、下一步建议和回复草稿             |
| 自动回复     | 根据知识库及配置的业务流程处理客户问题           | 经过试运行和质量评估后，可针对符合条件的问题开启自动回复 |
| 外部系统操作 | 通过配置动作和外部工具查询数据、执行相应业务操作 | 内置 Agent 主要负责工单分诊、调查、回复等客户支持任务    |
| AI 定制      | 配置业务流程、指令及相关动作                     | 修改 Skills、自主选择模型、运行技能评测                  |

以北湾食品的工单为例。

**Zendesk** 可以通过预先配置的业务流程和外部工具，协助客服查询客户使用的产品版本及服务信息。Copilot 的 Auto Assist 可以向客服推荐回复内容和下一步操作，管理员也可以将部分操作设置为预批准，允许系统自动执行。

![4-1-zendesk-auto-assist-efo6hc.png](https://static-docs.nocobase.com/4-1-zendesk-auto-assist-efo6hc.png)

**NocoSupport** 的调查 Agent 会查找该客户此前提交的工单、其他客户遇到的类似问题、知识库、关联任务及授权访问的 GitHub 仓库。

![4-2-nocosupport-investigation-log-k2xt58.png](https://static-docs.nocobase.com/4-2-nocosupport-investigation-log-k2xt58.png)

如果已有相关的 Issue、Pull Request 或版本发布记录，Agent 会将调查结果及参考来源整理成一条内部备注，并起草回复，供客服确认或修改。

![4-3-nocosupport-draft-review-4imq72.png](https://static-docs.nocobase.com/4-3-nocosupport-draft-review-4imq72.png)

团队还可以根据自身的产品和服务规范修改 Agent 使用的 Skills。在更换 AI 模型或修改 Skills 后，可以通过已有的[评测用例](https://docs.nocobase.com/zh-CN/apps/support/evaluations/)检查分诊、调查和回复等任务的表现。

![4-4-nocosupport-skill-evaluations-xnunjb.png](https://static-docs.nocobase.com/4-4-nocosupport-skill-evaluations-xnunjb.png)

## 5. 如何与研发团队协作？

经过进一步排查，技术支持团队确认，发票导出金额与总账不一致，是由于 ERP 系统在导出发票和汇总总账时采用了不同的四舍五入规则。

这个问题需要研发团队修改代码。在正式修复之前，客服还需要与相关负责人确认是否可以向客户提供临时解决方案。

**Zendesk** 可以通过 [Jira 集成](https://support.zendesk.com/hc/en-us/articles/4408827996058-Using-the-Zendesk-Support-for-Jira-integration)，让客服直接在工单中创建新的 Issue，或者关联已有的 Issue，跟进研发团队的处理进度。

![5-1-zendesk-jira-linked-tickets-y2sp84.png](https://static-docs.nocobase.com/5-1-zendesk-jira-linked-tickets-y2sp84.png)

客服还可以通过侧边对话（Side Conversations）邀请其他部门的同事参与讨论。如果临时解决方案需要主管确认，也可以通过审批功能提交申请。

![5-2-zendesk-approval-request-d3qj4j.png](https://static-docs.nocobase.com/5-2-zendesk-approval-request-d3qj4j.png)

**NocoSupport** 可以直接创建一个研发任务，并将北湾食品和其他两家客户提交的工单关联到同一个任务。

![5-3-nocosupport-linked-tickets-cajcqm.png](https://static-docs.nocobase.com/5-3-nocosupport-linked-tickets-cajcqm.png)

如果研发团队已经在使用 GitHub、Linear、Jira 或 NocoBase Studio，也可以关联已有的研发事项，或者创建新的事项并跟进处理进度。

任务完成后，系统会在每张关联工单的时间线上记录任务完成情况，并通知相应的工单负责人。客服可以分别联系三家客户，确认问题是否已经解决。

对于需要内部确认的临时解决方案，客服也可以在工单中[发起审批](https://docs.nocobase.com/zh-CN/apps/support/tasks-and-approvals/)，保留相关的申请及审批记录。

![5-4-nocosupport-approval-history-yz4uml.png](https://static-docs.nocobase.com/5-4-nocosupport-approval-history-yz4uml.png)

## 6. 问题解决后，如何更新知识库？

研发团队发布修复版本后，客服在原来的 Slack 频道中通知北湾食品重新导出发票。财务主管确认金额与总账一致，工单关闭。

**Zendesk** 的 Admin Copilot 可以分析近期工单中的常见问题，与已有的知识库内容进行比较，识别尚未覆盖的问题，并提供新建或更新文章的建议。

![6-1-zendesk-knowledge-recommendations-o7q7r6.png](https://static-docs.nocobase.com/6-1-zendesk-knowledge-recommendations-o7q7r6.png)

**NocoSupport** 会将 Agent 起草回复时无法从知识库中找到答案的问题记录为「[知识缺口](https://docs.nocobase.com/zh-CN/apps/support/knowledge-gaps/)」。

客服可以查看对应的原始工单，并让 Agent 生成补充建议，将本次问题的原因、受影响的 ERP 版本、临时解决方案和修复版本整理到知识库中，供后续查询和使用。

![6-2-nocosupport-knowledge-gaps-31jal2.png](https://static-docs.nocobase.com/6-2-nocosupport-knowledge-gaps-31jal2.png)

## 部署方式与定制开发

**Zendesk** 采用 SaaS 模式，企业无需自行部署和维护底层服务器。对于有定制需求的团队，Zendesk 提供自定义字段、业务规则、API 和[应用市场](https://www.zendesk.com/marketplace/)，可以与现有的业务系统集成。

**NocoSupport** 支持自托管，企业可以自行部署和管理应用、数据库及相关运行环境，也可以获取源码进行定制开发。

NocoSupport 基于 [NocoBase](https://www.nocobase.com/zh-CN/) 构建。

**NocoBase 是面向 AI 开发的开源应用底座。** 权限、登录认证、流程、文件、AI 接入等 30 多项基础能力现成可用，直接用 Claude Code、Codex 等编码工具，就能在统一架构上开发业务系统。

企业可以在 NocoSupport 现有功能的基础上，使用 AI 编码工具，根据自身的客户支持流程进行定制开发。

例如，前面提到的 ERP 软件公司可以在工单详情页增加客户使用的产品版本、已购买的功能模块和历史升级记录，或者将客户支持系统与现有的 CRM、合同管理系统及研发管理系统集成。

## Zendesk 与 NocoSupport 的使用成本对比

假设这家 ERP 软件公司拥有 10 名客户支持人员，需要使用工单管理、SLA、跨部门协作和 AI 辅助客服功能。

以 Zendesk Suite Professional 搭配 Copilot 为例，按照官方公开的年付价格计算：


| 费用项目              | Zendesk                      | NocoSupport                    |
| --------------------- | ---------------------------- | ------------------------------ |
| 计费方式              | 按客服坐席订阅               | 应用本身免费，不按坐席收费     |
| 基础软件费用          | $115/坐席/月                 | 免费                           |
| AI 客服辅助           | Copilot $50/坐席/月          | Agent 功能免费                 |
| 10 人团队每月软件费用 | $1,650                       | $0                             |
| 10 人团队每年软件费用 | $19,800                      | $0                             |
| AI 模型及额外用量     | 根据套餐和实际使用量计算     | 自行承担模型调用或本地运行费用 |
| 服务器及基础设施      | SaaS 服务包含基础运行环境    | 企业自行承担                   |
| 部署与维护            | Zendesk 负责平台基础设施维护 | 企业自行负责                   |

Zendesk 的实际使用成本还可能包括额外的 AI 自动解决量、电话服务、第三方应用及定制开发费用。

NocoSupport 采用 [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt)，应用本身不按客服坐席数量收费，实际使用成本主要来自服务器、AI 模型、第三方服务及系统部署维护。如果需要额外的商业功能，还需考虑相应的授权费用。

## Zendesk 和 NocoSupport，应该如何选择？

如果企业希望使用成熟的 SaaS 客服平台，需要同时管理邮件、在线聊天、电话和社交媒体等多个渠道，并希望通过现有的应用市场和第三方集成扩展客服系统，可以优先考虑 **Zendesk**。

如果企业主要提供 B2B 技术支持，需要根据客户购买的服务管理 SLA，经常与研发团队共同处理客户问题，同时希望自主部署系统、选择 AI 模型，或者使用 AI 编码工具进一步定制业务流程，可以优先考虑 **NocoSupport**。

目前，NocoSupport 仍处于 Beta 阶段。你可以通过[在线体验](https://www.nocobase.com/zh-CN/solution-support/)了解工单管理、AI 调查和研发协作的实际处理方式，也可以从 [GitHub](https://github.com/nocobase/NocoSupport) 获取源码，自行部署和测试。

如果你也在考虑其他开源客服系统，可以继续阅读《[Chatwoot vs. NocoSupport：两款开源客服系统的功能与使用成本对比](https://www.nocobase.com/zh-CN/blog/chatwoot-vs-nocosupport/)》，进一步了解以客户对话为中心和以工单处理为中心的两款客服系统，在多渠道沟通、SLA 管理、AI Agent 和自托管成本上的区别。

如果这篇文章对你有所帮助，也欢迎分享给正在进行客服系统选型的同事和朋友。



**相关阅读**

* [Chatwoot vs. NocoSupport：两款开源客服系统的功能与使用成本对比](https://www.nocobase.com/zh-CN/blog/chatwoot-vs-nocosupport/)
* [ServiceNow ITAM vs. NocoITAM：企业级与开源 IT 资产管理系统对比](https://www.nocobase.com/zh-CN/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs. NocoITAM：两款开源 IT 资产管理系统的功能与 AI 对比](https://www.nocobase.com/zh-CN/blog/snipe-it-vs-nocoitam/)
* [InvGate vs. NocoITAM：商业 IT 资产管理平台与开源 Agent 资产管理的对比](https://www.nocobase.com/zh-CN/blog/invgate-vs-nocoitam/)
* [如何让 Coding Agent 开发的企业内部系统长期安全、可控、可维护](https://www.nocobase.com/zh-CN/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：开源 AI CRM 功能、自动化与定价对比](https://www.nocobase.com/zh-CN/blog/twenty-vs-nococrm/)
* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
* [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
