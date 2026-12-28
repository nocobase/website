现在，越来越多的客服系统都提供 AI 自动回复、工单分诊、知识库检索和回复起草等功能，但 AI 在实际客户支持工作中承担的任务有所不同。

**[Intercom](https://www.intercom.com/)** 更强调由 AI Agent 独立解决客户问题。企业可以为 [Fin AI Agent](https://fin.ai/) 配置知识库、业务流程和外部工具，让它直接回答客户问题、查询业务数据，甚至执行部分业务操作。

2026 年，Intercom 将公司名称更改为 Fin，旗下客服平台继续使用 Intercom 的名称。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

**[NocoSupport](https://www.nocobase.com/zh-CN/solution-support/)** 是一款基于 NocoBase 构建的开源客户支持工单系统，目前处于 Beta 阶段，主要面向 B2B 客户支持团队，支持自托管。

NocoSupport 以工单为中心管理客户公司、所购服务、SLA 和研发任务。AI Agent 负责工单分诊、问题调查和回复起草，团队也可以根据需要开启自动回复。

如果用两种设计思路来概括，Intercom 更偏向「**AI 优先**」，NocoSupport 则更偏向「**工单优先**」。

这两种设计在实际使用中有什么区别？企业又该如何选择？

## AI Agent 可以独立完成哪些工作？

假设一位客户希望修改订单的收货地址。除了告诉客户如何修改，AI 能否直接查询订单状态、判断是否允许修改，并完成地址变更？

### Intercom：让 Fin 独立处理客户请求

Fin 支持通过 [Procedures](https://fin.ai/procedures) 配置多步骤业务流程。企业可以使用自然语言描述处理规则，设置条件分支、嵌入代码、调用外部数据连接器，并在需要时加入人工审批或转交人工客服。

![1-1-intercom-fin-procedure-branches](https://static-docs.nocobase.com/1-1-intercom-fin-procedure-branches-5s7kvk.png)

例如，在接入订单管理系统后，企业可以为 Fin 配置以下处理流程：

1. 获取客户的订单信息。
2. 查询订单当前的发货状态。
3. 判断是否符合地址修改条件。
4. 调用订单系统更新收货地址。
5. 向客户确认修改结果。

如果订单已经发货，或者客户提出的请求超出预设规则，则可以转交人工客服处理。

上线前，团队还可以通过 Simulations 批量模拟多轮客户对话，检查业务流程在不同情况下的执行结果。修改流程后，也可以重新运行已有的测试用例。

![1-2-intercom-fin-simulations](https://static-docs.nocobase.com/1-2-intercom-fin-simulations-ozb8tz.png)

### NocoSupport：协助客服调查和解决问题

如果客户反馈的是软件升级后部分功能无法使用，客服往往需要查找历史工单、产品文档、客户使用的版本以及研发团队此前的处理记录。

NocoSupport 的调查 Agent 可以查询同一家公司的历史工单、其他客户遇到的类似问题、知识库、关联任务及授权访问的 GitHub 仓库，并将调查结果和参考来源整理成一条内部备注。

在此基础上，Agent 可以生成工单摘要、下一步建议和回复草稿，供客服确认或修改。

![1-3-nocosupport-investigation-run](https://static-docs.nocobase.com/1-3-nocosupport-investigation-run-jguf1e.png)

对于适合自动处理的常见问题，团队可以先通过试运行评估回复质量，达到相应条件后再开启[自动回复](https://docs.nocobase.com/zh-CN/apps/support/auto-reply/)。

![1-4-nocosupport-trial-reply](https://static-docs.nocobase.com/1-4-nocosupport-trial-reply-58xyux.png)

团队还可以根据自身的产品和服务规范修改 Agent 使用的 Skills。在更换 AI 模型或修改 Skills 后，可以通过已有的[评测用例](https://docs.nocobase.com/zh-CN/apps/support/evaluations/)检查分诊、调查和回复等任务的表现。

![1-5-nocosupport-agent-evaluations](https://static-docs.nocobase.com/1-5-nocosupport-agent-evaluations-wlqnpg.png)

### AI Agent 能力对比


| 比较维度      | Intercom（Fin）                              | NocoSupport                                        |
| ------------- | -------------------------------------------- | -------------------------------------------------- |
| AI 的主要工作 | 自动处理客户咨询及执行预设业务流程           | 工单分诊、问题调查、回复起草及客户支持协作         |
| 自动回复      | 支持                                         | 支持，需经过试运行并满足相应条件                   |
| 问题调查      | 结合知识库、业务流程及外部数据连接器获取信息 | 查询历史工单、知识库、关联任务及授权的 GitHub 仓库 |
| 外部业务操作  | 可以通过 Procedures 和数据连接器执行         | 内置 Agent 主要围绕工单处理开展工作                |
| 人工介入      | 可配置人工审批及转人工规则                   | 回复草稿由客服确认，自动回复单独配置               |
| AI 测试       | Simulations 多轮对话模拟与回归测试           | Skills 评测集及执行结果对比                        |
| 语音客服      | 支持 Fin Voice                               | 暂不提供                                           |
| 模型选择      | 使用 Fin 提供的 AI 服务                      | 自主选择模型，支持接入本地模型                     |

## 如何管理企业客户与服务合同？

对于 B2B 客户支持团队来说，同一家客户公司可能有多名联系人，不同公司购买的服务等级、服务期限和响应要求也可能不同。

例如，一家软件企业为客户提供两种技术支持服务：

- **标准支持**：工作日提供服务，高优先级工单需要在 4 小时内首次回复。
- **高级支持**：提供 7×24 小时服务，高优先级工单需要在 30 分钟内首次回复。

**Intercom** 提供公司（Companies）管理功能，企业可以通过自定义属性记录客户的服务等级、合同到期时间等信息，并结合 Workflows 配置相应的 SLA（服务级别协议）策略。

![2-1-intercom-company-contacts](https://static-docs.nocobase.com/2-1-intercom-company-contacts-etq9hg.png)

例如，当客户购买了高级支持服务时，可以通过工作流为其会话应用 30 分钟内首次回复的 SLA 策略。

![2-2-intercom-workflow-sla](https://static-docs.nocobase.com/2-2-intercom-workflow-sla-ch2tm4.png)

在 Intercom 中，SLA 功能需要订阅 Expert 方案。

**NocoSupport** 将客户公司、联系人和所购服务关联起来。企业可以在服务目录中为不同的服务等级设置工作时间，以及不同优先级对应的首次响应、后续响应和解决时限。

![2-3-nocosupport-service-sla](https://static-docs.nocobase.com/2-3-nocosupport-service-sla-bc2jys.png)

客户购买服务后，可以在客户公司下直接记录服务名称、生效时间和到期时间。

![2-4-nocosupport-purchased-service](https://static-docs.nocobase.com/2-4-nocosupport-purchased-service-grkmhn.png)

工单创建后，系统会根据客户当前生效的服务和工单优先级计算处理时限。如果客户没有生效中的服务，则按照默认服务计算。

客服人员可以在工单列表中查看即将超时或已经超时的工单，并在工单详情中查看各项 [SLA](https://docs.nocobase.com/zh-CN/apps/support/services-and-sla/) 的完成情况。

![2-5-nocosupport-ticket-sla](https://static-docs.nocobase.com/2-5-nocosupport-ticket-sla-akl7wf.png)

## 如何处理研发协作与内部审批？

如果多家客户同时反馈了同一个产品 Bug，客服团队需要记录受影响的客户，跟进研发进度，并在问题修复后分别通知客户。

**Intercom** 提供 [Tracker 工单](https://www.intercom.com/help/en/articles/8300295-when-to-use-tracker-tickets)，可以将多个与同一问题相关的客户会话或工单关联起来。

![3-1-intercom-tracker-reports](https://static-docs.nocobase.com/3-1-intercom-tracker-reports-9hgpps.png)

客服团队可以集中跟进问题的处理进度，并通过 Messenger 或邮件向受影响的客户批量发送更新。企业还可以通过 Jira、Linear 等集成与研发团队协作。

![3-2-intercom-tracker-bulk-reply](https://static-docs.nocobase.com/3-2-intercom-tracker-bulk-reply-5wmm7l.png)

**NocoSupport** 的分诊 Agent 可以识别近 30 天内反馈相同问题的工单。客服确认后，可以创建一个研发任务，同时关联多张客户工单。

![3-3-nocosupport-similar-tickets](https://static-docs.nocobase.com/3-3-nocosupport-similar-tickets-zj3scf.webp)

如果研发团队已经在使用 GitHub、Linear、Jira 或 NocoBase Studio，也可以关联已有的研发事项，或者创建新的事项并跟进处理进度。

任务完成后，系统会在每张关联工单的时间线上记录任务完成情况，并通知相应的工单负责人。

![3-4-nocosupport-linked-tickets](https://static-docs.nocobase.com/3-4-nocosupport-linked-tickets-5tywfw.png)

## 支持哪些客户沟通渠道？

Intercom 在网站和 App 内的客户沟通方面提供了丰富的功能，也支持邮件、WhatsApp、Slack 等渠道。NocoSupport 则更关注 B2B 团队日常使用的客户共享群、邮件和工单中心。

![4-1-intercom-messenger-settings](https://static-docs.nocobase.com/4-1-intercom-messenger-settings-63n7r4.png)


| 比较维度              | Intercom（Fin）                | NocoSupport                  |
| --------------------- | ------------------------------ | ---------------------------- |
| 网站及 App 内实时聊天 | 支持                           | 暂不提供内置实时聊天组件     |
| 邮件                  | 支持                           | 支持                         |
| WhatsApp              | 支持                           | 支持                         |
| Slack、Slack Connect  | 支持                           | 支持共享频道接入             |
| Discord               | 支持                           | 支持                         |
| Microsoft Teams       | 支持部署 Fin                   | 支持频道接入                 |
| 飞书                  | 可通过第三方工具集成           | 原生支持                     |
| 微信                  | 可通过第三方应用接入           | 支持微信客服（基于企业微信） |
| 语音客服              | 支持                           | 暂不提供                     |
| 部署方式              | 云端 SaaS                      | 自托管                       |
| 源码定制              | 通过 API、工作流和应用集成扩展 | 开放源码，支持定制开发       |

在 NocoSupport 中，企业可以将 Slack、Microsoft Teams、Discord、飞书等渠道中的群组或频道与客户公司绑定。

![4-2-nocosupport-group-bindings](https://static-docs.nocobase.com/4-2-nocosupport-group-bindings-ggvbe1.webp)

例如，一家软件公司为每个企业客户建立了专门的飞书群。客户在群里 @ 机器人提交问题后，系统可以创建对应的工单，识别客户所属公司及当前生效的服务。客服在工单中发送的回复也会回到原来的群里。

## 部署方式与定制开发

**Intercom** 采用 SaaS 模式，企业无需自行部署和维护底层服务器，可以通过自定义属性、Workflows、API 和应用市场扩展现有的客户支持流程。

**NocoSupport** 支持自托管，企业可以自行管理应用、数据库及相关运行环境，也可以自主选择 DeepSeek、OpenAI、Claude、Gemini、通义千问等 AI 模型，或接入自行部署的模型。使用外部模型时，相关数据的处理范围取决于实际配置及模型服务商的数据政策。

![5-1-nocosupport-agent-model](https://static-docs.nocobase.com/5-1-nocosupport-agent-model-zs820e.png)

NocoSupport 所基于的 [NocoBase](https://www.nocobase.com/zh-CN/)（当前版本 NocoBase 3）是面向 AI 开发的开源应用底座，提供权限、登录认证、流程、文件和 AI 接入等 30 多项基础能力。

企业可以直接在 NocoSupport 现有功能的基础上，使用 Claude Code、Codex 等 AI 编码工具进行定制开发。

例如，在工单详情页增加客户使用的产品版本、已购买的功能模块和历史升级记录，或者将客户支持系统与现有的 CRM、ERP 及研发管理系统集成。

## Intercom 与 NocoSupport 的使用成本对比

Intercom 的使用成本主要由客服坐席订阅、Fin AI Agent 使用量和可选的附加功能组成。

![6-1-intercom-fin-outcomes](https://static-docs.nocobase.com/6-1-intercom-fin-outcomes-rl8ssl.png)

### Fin 如何收费？

Fin 按成果（Outcome）计费，普通数字渠道每次成果收费 **0.99 美元**，Fin Voice 每次语音成果收费 **1.99 美元**。

以下情况可能产生一次计费成果：

- 客户确认 Fin 已经解决了问题。
- Fin 提供答案后，客户在首次回答后的 48 小时内没有继续寻求帮助。
- Fin 成功完成一条预先配置的业务流程，并按照流程要求转交人工或其他工作流。

同一次对话最多收取一次成果费用。Fin 无法回答而直接转交人工，与完成预设流程后转交人工，适用的计费规则有所不同。

具体规则可以参考 [Fin 官方成果计费说明](https://fin.ai/help/en/articles/13975800-fin-pricing-outcomes)。

### 一个 10 人客户支持团队需要多少钱？

假设一家企业拥有 10 名客服人员，需要使用 SLA，并为每名客服购买不限使用次数的 Copilot，每月由 Fin 产生 1,000 次普通数字渠道的计费成果。

按照官方公开的年付价格计算：


| 费用项目                   | Intercom                  | NocoSupport                |
| -------------------------- | ------------------------- | -------------------------- |
| 基础软件费用               | Expert，$132/坐席/月      | 应用本身免费               |
| AI 客服辅助                | Copilot，$29/坐席/月      | Agent 功能免费             |
| 10 人团队每月固定软件费用  | $1,610                    | $0                         |
| 每月 1,000 次 Fin 计费成果 | $990                      | 不按成果收费，模型费用另计 |
| 每月软件及上述 AI 服务费用 | $2,600                    | 按实际模型用量计算         |
| 每年软件及上述 AI 服务费用 | $31,200                   | 按实际模型用量计算         |
| 服务器及基础设施           | SaaS 服务包含基础运行环境 | 企业自行承担               |
| 部署与维护                 | 平台负责基础设施维护      | 企业自行负责               |

NocoSupport 采用 [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt)，应用本身不按客服坐席数量或 AI 处理成果收费，实际使用成本主要来自服务器、AI 模型调用或本地运行、第三方服务及系统部署维护。

## Intercom 和 NocoSupport，应该如何选择？

如果你的团队每天需要处理大量重复性的客户咨询，希望 AI 可以直接回答问题、查询订单、执行预设的业务流程，并通过网站、App 或语音等渠道与客户沟通，可以优先考虑 **Intercom 和 Fin AI Agent**。

如果你的团队主要为企业客户提供技术支持，需要根据客户购买的服务管理 SLA，经常与研发团队共同解决客户问题，同时希望自主部署系统、选择 AI 模型，或者使用 AI 编码工具进一步定制业务流程，可以优先考虑 **NocoSupport**。

目前，NocoSupport 仍处于 Beta 阶段。你可以通过[在线体验](https://www.nocobase.com/zh-CN/solution-support/)了解实际的工单处理流程，也可以从 [GitHub](https://github.com/nocobase/NocoSupport) 获取源码，自行部署和测试。

如果这篇文章对你有所帮助，也欢迎分享给正在进行客服系统选型的同事和朋友。



**相关阅读**

* [Zendesk vs NocoSupport：B2B 客户支持全流程与成本对比](https://www.nocobase.com/zh-CN/blog/zendesk-vs-nocosupport/)
* [Chatwoot vs. NocoSupport：两款开源客服系统的功能与使用成本对比](https://www.nocobase.com/zh-CN/blog/chatwoot-vs-nocosupport/)
* [ServiceNow ITAM vs. NocoITAM：企业级与开源 IT 资产管理系统对比](https://www.nocobase.com/zh-CN/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs. NocoITAM：两款开源 IT 资产管理系统的功能与 AI 对比](https://www.nocobase.com/zh-CN/blog/snipe-it-vs-nocoitam/)
* [InvGate vs. NocoITAM：商业 IT 资产管理平台与开源 Agent 资产管理的对比](https://www.nocobase.com/zh-CN/blog/invgate-vs-nocoitam/)
* [如何让 Coding Agent 开发的企业内部系统长期安全、可控、可维护](https://www.nocobase.com/zh-CN/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM：开源 AI CRM 功能、自动化与定价对比](https://www.nocobase.com/zh-CN/blog/twenty-vs-nococrm/)
* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
