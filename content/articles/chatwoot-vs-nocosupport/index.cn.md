如果你正在为企业寻找一款可以自托管的开源客服系统，Chatwoot 和 NocoSupport 都值得了解。

两款产品都支持邮件、WhatsApp 等多种沟通渠道，也都提供 AI 辅助客服功能，但在客户沟通、问题跟进和内部协作方面有着不同的设计。

- **[Chatwoot](https://www.chatwoot.com/)** 是一款开源的多渠道客服平台，也是 Intercom 等商业客服软件的开源替代方案。它以**实时对话**为中心，将网站在线聊天、邮件、WhatsApp 和社交媒体等渠道的客户消息集中到同一个收件箱中。
- **[NocoSupport](https://www.nocobase.com/zh-CN/solution-support/)** 是一款基于 [NocoBase](https://www.nocobase.com/zh-CN/) 构建的开源客户支持工单系统，目前处于 Beta 阶段，主要面向 B2B 客户支持团队。它以**工单**为中心，根据客户购买的服务管理 SLA，并提供内部审批、研发任务协作和 AI Agent 等功能。

两款产品都可以免费部署在自己的服务器上，但免费版本提供的功能有明显差异。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

Chatwoot 社区版提供多渠道收件箱，Captain AI、SLA 和 SAML SSO 等功能需要付费订阅。NocoSupport 免费提供工单管理、SLA 和 AI Agent 等功能，但目前不提供类似 Chatwoot 的网站实时聊天组件。

## Chatwoot 与 NocoSupport 核心功能对比


| 比较维度     | Chatwoot                                              | NocoSupport                                                       |
| ------------ | ----------------------------------------------------- | ----------------------------------------------------------------- |
| 产品定位     | 开源多渠道客服平台                                    | 开源 B2B 客户支持工单系统                                         |
| 核心管理对象 | 客户会话                                              | 客户工单                                                          |
| 网站实时聊天 | 支持                                                  | 暂不提供内置实时聊天组件                                          |
| 消息渠道     | 邮件、WhatsApp、Facebook、Instagram、Telegram、短信等 | 邮件、WhatsApp、Slack、Microsoft Teams、Discord、飞书、微信客服等 |
| 客户管理     | 联系人、客户属性、历史会话                            | 客户公司、联系人、所购服务及有效期                                |
| 客户自助服务 | 帮助中心、知识库                                      | 客户工单中心、帮助中心、知识库                                    |
| 团队协作     | 会话分配、团队管理、内部备注                          | 工单分配、内部备注、关联任务、业务审批                            |
| SLA 管理     | 通过自动化规则应用 SLA 策略，自托管 Enterprise 版提供 | 根据客户购买的服务及工单优先级计算处理时限                        |
| 研发协作     | 通过 Linear 等集成创建或关联 Issue                    | 内置任务管理，支持与 GitHub、Jira、Linear 联动                    |
| AI 功能      | Captain AI Assistant、Copilot 等                      | 工单分诊、问题调查、回复起草、自动回复、翻译等                    |
| AI 使用条件  | 自托管付费版本提供，需配置模型服务                    | 免费提供 Agent 功能，自行接入 AI 模型                             |
| 部署方式     | 云端 SaaS、自托管                                     | 自托管                                                            |
| 开源协议     | MIT 与企业专有许可                                    | NocoBase License                                                  |
| GitHub       | Chatwoot                                              | NocoSupport                                                       |

## 客户沟通与工单管理

### Chatwoot

Chatwoot 将分散在不同渠道的客户消息集中到同一个收件箱中。

例如，一家跨境电商企业的客户可能通过网站在线聊天咨询产品规格，通过 Instagram 询问促销活动，也可能通过 WhatsApp 查询订单进度。

使用 Chatwoot 后，客服人员无需在多个社交媒体和聊天工具之间切换，就可以集中处理这些咨询，查看客户的历史沟通记录，将会话分配给其他团队，或通过内部备注与同事交流。

![1-1-chatwoot-conversation-inbox-pede25.png](https://static-docs.nocobase.com/1-1-chatwoot-conversation-inbox-pede25.png)

企业还可以设置自动化规则，根据消息来源、客户属性等条件自动分配会话或添加标签。

![1-2-chatwoot-team-routing-sekyy1.png](https://static-docs.nocobase.com/1-2-chatwoot-team-routing-sekyy1.png)

### NocoSupport

NocoSupport 主要面向为企业客户提供技术支持和售后服务的团队。

客户通过邮件、工单中心或即时通讯工具提交的问题，会进入统一的工单列表。客服可以在工单中处理问题，并通过客户原来的沟通渠道回复。

例如，一家软件公司的客户反馈，升级系统后部分员工无法正常登录。客服可能需要先确认客户使用的产品版本、购买的服务以及此前是否出现过类似问题，再与研发团队一起排查原因。

在 NocoSupport 中，客户的沟通记录、内部备注、处理任务、审批记录和 AI Agent 的调查结果都可以关联到同一张工单。

![1-3-nocosupport-ticket-workspace-oju274.png](https://static-docs.nocobase.com/1-3-nocosupport-ticket-workspace-oju274.png)

客户也可以登录工单中心，查看自己提交的问题、补充相关信息并跟进处理进度。

![1-4-nocosupport-customer-portal-iyh9pj.png](https://static-docs.nocobase.com/1-4-nocosupport-customer-portal-iyh9pj.png)

## SLA 与跨部门协作

对于 B2B 客户支持团队来说，不同客户购买的服务往往有所不同，对响应时间和问题解决时间的要求也可能不同。

例如，一家软件企业同时提供标准支持和高级支持两种服务。购买标准支持的客户可以在工作时间内获得技术支持，而购买高级支持的客户可以获得 7×24 小时服务，并享有更短的响应时间。

两款产品都提供 SLA（Service Level Agreement，服务级别协议）管理功能，但配置和应用 SLA 的方式有所不同。

### SLA 管理

**Chatwoot**

Chatwoot 支持设置首次响应时间（FRT）、后续响应时间（NRT）和解决时间（RT）三类 SLA 指标。管理员可以创建不同的 SLA 策略，并通过自动化规则将其应用到符合条件的会话。

![2-1-chatwoot-sla-policy-zijbti.png](https://static-docs.nocobase.com/2-1-chatwoot-sla-policy-zijbti.png)

例如，当会话被分配给某个技术支持团队时，系统可以自动应用相应的 SLA 策略。客服人员可以查看会话的剩余处理时间，管理人员也可以通过 SLA 报表了解团队的履约情况。

![2-2-chatwoot-sla-report-6hq2ap.png](https://static-docs.nocobase.com/2-2-chatwoot-sla-report-6hq2ap.png)

根据 [Chatwoot 官方 SLA 文档](https://app.chatwoot.com/hc/user-guide/articles/1713167310-service-level-agreemtns)，SLA 策略创建后无法直接修改，应用到会话后也无法移除。

在 Chatwoot 的自托管版本中，SLA 策略属于 Enterprise 版功能。

**NocoSupport**

NocoSupport 的 SLA 与客户购买的服务直接关联。

企业可以在服务目录中设置不同的服务等级，为每项服务配置工作时间、时区，以及不同工单优先级对应的首次响应时间、后续响应时间和解决时间。

![2-3-nocosupport-service-catalog-9h24b6.png](https://static-docs.nocobase.com/2-3-nocosupport-service-catalog-9h24b6.png)

例如，企业可以按照以下方式设置两种服务：


| 服务类型 | 服务时间               | 紧急工单首次响应时间 | 紧急工单解决时间 |
| -------- | ---------------------- | -------------------- | ---------------- |
| 标准支持 | 周一至周五 9:00–18:00 | 1 小时               | 1 个工作日       |
| 高级支持 | 7×24 小时             | 15 分钟              | 4 小时           |

*以上为示例配置，企业可以根据实际服务合同自行调整。*

当客户购买服务后，企业可以在客户公司下记录所购服务及其生效和到期时间。

![2-4-nocosupport-customer-service-dates-xm6ou2.png](https://static-docs.nocobase.com/2-4-nocosupport-customer-service-dates-xm6ou2.png)

客户提交工单时，系统会根据当前生效的服务、工单优先级和工作时间计算处理时限。如果客户没有生效中的服务，则按照默认服务计算。

客服人员可以在工单列表中查看即将超时或已经超时的工单，并在工单详情中查看各项 SLA 的完成情况。

更多配置方式可以参考 [NocoSupport 服务与 SLA 文档](https://docs.nocobase.com/zh-CN/apps/support/services-and-sla/)。

### 研发任务与内部审批

客户支持过程中，有些问题可以由客服直接解决，有些则需要研发、产品、销售或财务等部门参与。

例如，三家客户分别通过邮件、Slack 和飞书反馈了同一个产品 Bug。研发团队只需要修复一次，但客服团队需要分别向三家客户反馈处理进度和最终结果。

在 **Chatwoot** 中，客服可以通过内部备注和会话分配与其他成员协作。对于需要研发处理的问题，也可以通过 [Linear 集成](https://app.chatwoot.com/hc/user-guide/articles/1739949089-how-to-track-issues-and-features-with-linear-integration)，直接在会话中创建新的 Issue，或者关联已有的 Issue。

![3-1-chatwoot-linear-issue-muxzls.png](https://static-docs.nocobase.com/3-1-chatwoot-linear-issue-muxzls.png)

在 **NocoSupport** 中，客服可以直接创建一个研发任务，并将三张工单关联到同一个任务。研发任务完成后，每张工单的负责人都会收到通知，再分别回复对应的客户。

![3-2-nocosupport-linked-tickets-soashc.png](https://static-docs.nocobase.com/3-2-nocosupport-linked-tickets-soashc.png)

如果研发团队已经在使用 GitHub、Jira 或 Linear，也可以将任务同步到现有的研发管理工具中。

除了研发协作，NocoSupport 还提供业务审批功能。

例如，客户因产品问题申请退款，或者希望获得额外的服务折扣，客服可以在工单中发起审批，由相应负责人审核。审批结果与客户沟通记录保留在同一张工单中，方便后续查询。

![3-3-nocosupport-discount-approval-rim2au.png](https://static-docs.nocobase.com/3-3-nocosupport-discount-approval-rim2au.png)

## AI Agent 与自动化

Chatwoot 和 NocoSupport 都提供 AI 辅助客服功能，可以帮助团队处理常见问题、查找资料和起草回复。

两者的差异主要体现在 AI 如何参与日常客服工作，以及可以使用哪些业务信息。

### Chatwoot：Captain AI

Chatwoot 提供的 [Captain AI](https://app.chatwoot.com/hc/user-guide/articles/1738101283-captain-_-introduction) 包括面向客户的 AI Assistant 和面向客服人员的 Copilot。

**AI Assistant** 可以接入企业的知识库和相关业务资料，根据管理员设置的指令和规则回答客户问题。当遇到无法处理的问题时，可以将会话转交给人工客服。

![4-1-chatwoot-captain-handoff-wz2iaz.png](https://static-docs.nocobase.com/4-1-chatwoot-captain-handoff-wz2iaz.png)

**Captain Copilot** 则在客服处理会话的过程中提供帮助，包括：

- 总结较长的客户会话。
- 查找相关知识库内容。
- 根据上下文起草回复。
- 调整回复的语气和措辞。
- 翻译客户消息及回复内容。

![4-2-chatwoot-copilot-draft-84bw9w.png](https://static-docs.nocobase.com/4-2-chatwoot-copilot-draft-84bw9w.png)

客服人员可以将 Copilot 生成的内容放入回复框，确认或修改后再发送给客户。

### NocoSupport：工单分诊、调查与回复

以前面提到的系统升级后部分员工无法登录为例。

收到工单后，AI Agent 可以根据客户描述进行分诊，并查找与问题相关的资料，包括：

- 该客户此前提交的工单。
- 其他客户遇到的类似问题。
- 企业内部知识库和公开帮助文档。
- 关联的研发任务及授权访问的 GitHub 仓库。

Agent 会将调查结果及参考来源记录在工单中，并根据已有信息起草回复。客服可以查看调查结果，确认或修改回复后再发送给客户。

![4-3-nocosupport-ticket-investigation-52d7q3.png](https://static-docs.nocobase.com/4-3-nocosupport-ticket-investigation-52d7q3.png)

**自动回复与人工确认**

团队可以先通过试运行评估 Agent 的回复质量。系统会记录客服对回复草稿的实际采用情况，达到相应条件后，团队可以开启自动回复。

人工客服回复工单后，Agent 不再自动回复。

![4-4-nocosupport-trial-reply-2uruvg.png](https://static-docs.nocobase.com/4-4-nocosupport-trial-reply-2uruvg.png)

**Agent 配置与评测**

企业可以为 Agent 提供产品信息、服务政策和业务背景，也可以查看和修改 Agent 使用的 Skills。

![4-5-nocosupport-agent-background-09yzvi.png](https://static-docs.nocobase.com/4-5-nocosupport-agent-background-09yzvi.png)

在修改 Skills 或更换 AI 模型后，团队可以通过已有的评测用例，检查工单分诊、回复起草、自动回复和翻译等任务的表现。

![4-6-nocosupport-agent-evaluations-bpemly.png](https://static-docs.nocobase.com/4-6-nocosupport-agent-evaluations-bpemly.png)

## 开源协议与使用成本

Chatwoot 和 NocoSupport 都支持免费自托管，但企业需要使用 SLA、AI Agent、自定义权限等功能时，两款产品的使用成本有所不同。

### Chatwoot

Chatwoot 采用混合许可模式。除 `enterprise/` 目录及适用其他许可的第三方组件外，其余代码采用 MIT 许可证。

企业可以免费部署和修改社区版。`enterprise/` 目录中的代码采用企业专有许可，在生产环境中使用这些代码需要购买覆盖相应坐席数量的有效授权。

目前，Chatwoot 的自托管版本分为以下三种：


| 比较维度          | Community Edition | Premium Support | Enterprise Edition |
| ----------------- | ----------------- | --------------- | ------------------ |
| 每坐席每月价格    | 免费              | $19             | $99                |
| 10 个坐席月均费用 | $0                | $190            | $990               |
| 多渠道收件箱      | ✅                | ✅              | ✅                 |
| Captain AI        | ❌                | ✅              | ✅                 |
| 语音通话          | ❌                | ✅              | ✅                 |
| 自定义品牌        | ❌                | ✅              | ✅                 |
| 客服接待容量管理  | ❌                | ✅              | ✅                 |
| 自定义角色与权限  | ❌                | ✅              | ✅                 |
| SAML SSO          | ❌                | ❌              | ✅                 |
| SLA 策略          | ❌                | ❌              | ✅                 |
| 审计日志          | ❌                | ❌              | ✅                 |

以一个拥有 10 名客服的团队为例，如果需要使用 Captain AI，每月软件订阅费用为 190 美元。如果还需要使用 SLA 策略、SAML SSO 和审计日志等功能，每月软件订阅费用则为 990 美元。

此外，自托管使用 Captain AI 还需要配置 AI 模型服务，并承担相应的模型调用费用。

相关资料：

- [Chatwoot 自托管定价](https://www.chatwoot.com/pricing/self-hosted-plans)
- [Chatwoot 开源许可](https://github.com/chatwoot/chatwoot/blob/develop/LICENSE)
- [Chatwoot 企业许可](https://github.com/chatwoot/chatwoot/blob/develop/enterprise/LICENSE)

### NocoSupport

NocoSupport 采用 [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt)，社区版基于 Apache License 2.0 并附有补充条款，允许企业商用、修改源码及为客户开发和交付应用。

使用社区版时，需要保留规定的 NocoBase 声明及链接。对于面向公众提供 AI 应用开发平台或 Agent 开发平台类 SaaS/PaaS 服务，以及公开发布与商业版功能相同或实质相似的扩展，许可协议另有相应限制。

NocoSupport 的工单管理、多渠道接入、SLA、业务审批和 AI Agent 等功能均可免费使用，应用本身不按客服坐席数量收费。

企业可以自行选择和接入 AI 模型，包括 OpenAI、Claude、Gemini、DeepSeek、通义千问等，也可以通过 Ollama 接入本地模型。

实际使用成本主要来自服务器、AI 模型、第三方消息渠道及系统部署维护。如果需要额外的 NocoBase 商业功能，还需考虑相应的授权费用。

## 部署方式与定制开发

### 自托管部署


| 比较维度 | Chatwoot                            | NocoSupport                       |
| -------- | ----------------------------------- | --------------------------------- |
| 部署方式 | Linux、Docker、Kubernetes 等        | Docker、源码部署                  |
| 前端技术 | Vue.js                              | React                             |
| 后端技术 | Ruby on Rails                       | Node.js、Hono                     |
| 数据库   | PostgreSQL                          | PostgreSQL、MySQL、SQLite         |
| 运行依赖 | Ruby、Node.js、PostgreSQL、Redis 等 | 源码运行需要 Node.js 24+、pnpm 11 |
| 部署文档 | Chatwoot 部署指南                   | NocoSupport 安装指南              |

对于选择自托管的企业，两款产品都需要自行负责系统升级、数据备份、安全维护和服务器扩容。

### 定制开发

Chatwoot 提供 API、Webhooks 和第三方应用集成，企业可以将客服系统与现有的 CRM、电商平台或其他业务系统连接，也可以在相应许可范围内修改源码。

NocoSupport 基于 NocoBase 构建。

**[NocoBase](https://www.nocobase.com/zh-CN/)**（当前版本 NocoBase 3）是面向 AI 开发的开源应用底座。权限、登录认证、流程、文件、AI 接入等 30 多项基础能力现成可用，直接用 Claude Code、Codex 等编码工具，就能在统一架构上开发业务系统。

企业可以在 NocoSupport 现有功能的基础上，使用 AI 编码工具，根据自身的客户支持流程继续开发。例如：

- 在工单详情页增加客户的产品版本、合同信息和历史订单。
- 根据客户等级和退款金额设置不同的审批流程。
- 将客户支持系统与现有的 CRM、ERP 或项目管理系统集成。

## Chatwoot 和 NocoSupport，应该如何选择？

如果你的团队主要通过网站在线聊天、WhatsApp、Facebook、Instagram 等渠道处理售前咨询和售后沟通，希望在同一个收件箱中管理客户消息，可以优先考虑 **Chatwoot**。对于基础的多渠道客服需求，免费社区版已经提供了比较完整的功能。

如果你的团队主要为企业客户提供技术支持，需要根据客户购买的服务管理 SLA，处理内部审批，并与研发团队共同跟进客户问题，可以优先考虑 **NocoSupport**。

对于希望自主选择 AI 模型，或者计划使用 Claude Code、Codex 等编码工具进一步定制客服系统的企业，NocoSupport 也值得了解。

目前，NocoSupport 仍处于 Beta 阶段。你可以通过[在线体验](https://www.nocobase.com/zh-CN/solution-support/)了解实际的工单处理流程，也可以从 [GitHub](https://github.com/nocobase/NocoSupport) 获取源码，自行部署和测试。

如果这篇文章对你有所帮助，也欢迎分享给正在进行客服系统选型的同事和朋友。


**相关阅读**

* [ServiceNow ITAM vs. NocoITAM：企业级与开源 IT 资产管理系统对比](https://www.nocobase.com/zh-CN/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs. NocoITAM：两款开源 IT 资产管理系统的功能与 AI 对比](https://www.nocobase.com/zh-CN/blog/snipe-it-vs-nocoitam/)
* [InvGate vs. NocoITAM：商业 IT 资产管理平台与开源 Agent 资产管理的对比](https://www.nocobase.com/zh-CN/blog/invgate-vs-nocoitam/)
* [如何让 Coding Agent 开发的企业内部系统长期安全、可控、可维护](https://www.nocobase.com/zh-CN/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：开源 AI CRM 功能、自动化与定价对比](https://www.nocobase.com/zh-CN/blog/twenty-vs-nococrm/)
* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
* [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
* [企业如何在现有系统中引入 AI？](https://www.nocobase.com/zh-CN/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
