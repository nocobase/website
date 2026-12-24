## 写在开头

如果要在工单系统领域选一个最具代表性的产品，一定是 Zendesk。某种意义上就像 Salesforce 之于 CRM。

Zendesk 成立于 2007 年，并在很长一段时间里定义了现代客服工单系统的标准形态：邮件转工单、多渠道支持、SLA 管理、知识库与团队协作。

![Zendesk.PNG](https://static-docs.nocobase.com/Zendesk-vr5j27.PNG)

但进入 2026 年，企业对工单系统的期待似乎正在发生变化。

一方面，Zendesk 作为商业 SaaS 平台，在成本、深度定制和数据主权上逐渐显现出一定限制。

另一方面，**AI 正在改变工单系统的角色**。企业不再只需要自动回复，而是希望 AI 能在权限控制下访问真实数据、调用历史案例、触发工作流动作，让支持流程真正走向自动化。

在这篇文章中，我们将梳理最值得关注的 Zendesk 开源替代方案。其中既包括像 Zammad、osTicket 这样发展多年、能力成熟的经典项目，也包括一些如 NocoSupport 更强调扩展性、自动化，甚至开始与 AI 场景结合的新一代方案。

无论你希望快速替换 Zendesk，还是想为 AI 支持流程打下基础，都可以在下面的对比中找到适合自己的方向。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

## 开源 Zendesk 替代品

一个合格的 Zendesk 开源替代方案，至少需要回答以下问题：

* 工单是否足够成熟，能否承载日常客服工作？
* 是否具备知识库、自动化规则与权限体系？
* 是否支持扩展集成，能随着业务迭代？
* 在 AI 趋势下，是否具备进一步智能化的潜力？

下面是本文评估的开源替代品：

1. **NocoSupport**：基于 [NocoBase](https://www.nocobase.com/zh-CN/) 和 AI 开发的开源 B2B 客服系统，支持自托管、SLA 管理、AI Agent 和研发协作，也可通过 AI 编码工具进一步定制。
2. **Zammad**：成熟的开源 help desk，功能全面，典型的 Zendesk 替代方案之一
3. **FreeScout**：轻量级共享邮箱工单工具，适合中小团队快速上线
4. **osTicket**：经典的开源工单系统，覆盖核心支持流程，稳定但偏传统
5. **GLPI**：面向企业内部 IT 服务管理（ITSM）的工单与资产管理平台

如果你只想寻找一个成熟、直接可用的传统 Zendesk 开源替代方案，可以重点关注 **Zammad**；而如果你希望搭建一个能够与业务深度集成、并为 AI 支持流程打下基础的系统级底座，那么 **NocoSupport** 会更值得深入了解。

接下来让我为你详细介绍每一个开源替代方案。

💡 如果你正在从零选择工单系统，可以先看 **[6 个开源工单系统](https://www.nocobase.com/cn/blog/open-source-ticketing-systems)**，重点比较工单流转、权限管理和自动化等基础能力。

### NocoSupport

**官网**：[https://www.nocobase.com/zh-CN/solution-support/](https://www.nocobase.com/zh-CN/solution-support/)

**GitHub**：[https://github.com/nocobase/NocoSupport](https://github.com/nocobase/NocoSupport)

**在线体验**：[NocoSupport](https://solutions-cn.nocobase.com/support/)

NocoSupport 是一款基于 [NocoBase](https://www.nocobase.com/zh-CN/) 构建的**开源、支持自托管的客户支持工单系统**，目前处于 Beta 阶段，主要面向为企业客户提供技术支持和售后服务的 B2B 团队。

![01-NocoSupport-Ticket-workspace-dmregf.png](https://static-docs.nocobase.com/01-NocoSupport-Ticket-workspace-dmregf.png)

在 B2B 客户支持中，一张工单往往涉及客户购买的服务、产品版本、历史沟通记录以及研发团队的处理进度。客服人员需要在多个系统之间查找信息，并持续跟进问题的解决情况。

NocoSupport 将这些信息集中到工单中，并通过 AI Agent 协助客服完成分诊、问题调查和回复起草等工作。

例如，当多家企业客户反馈同一个产品 Bug 时，客服可以：

* 通过 AI Agent 查找并归组同类工单
* 根据各家客户购买的服务分别计算 SLA
* 将多张工单关联到同一个研发任务
* 在问题修复后分别通知相关客户，并将解决方案补充到知识库中

对于经常需要与研发团队协作，同时希望自主部署客服系统、选择 AI 模型和定制业务流程的企业，NocoSupport 是一个值得关注的开源 Zendesk 替代方案。

#### Email 工单

NocoSupport 支持通过多种渠道接收和管理客户请求，包括：

* 邮件、网页表单和客户工单中心
* Slack、Microsoft Teams、Discord 和飞书
* WhatsApp 和微信客服
* API 接入

接入客服邮箱后，客户发送的邮件会转为工单，后续邮件回复也会关联到原有工单。客服可以直接在工单中回复，客户仍然通过邮件接收消息。

![02-NocoSupport-Channel-integrations-d9d2uq.webp](https://static-docs.nocobase.com/02-NocoSupport-Channel-integrations-d9d2uq.webp)

对于通过 Slack、Teams 或飞书与客户沟通的 B2B 团队，还可以将群组或频道与客户公司绑定。客户在群内提交问题后，系统可以识别对应的客户公司，客服在工单中发送的回复也会回到原来的沟通渠道。

#### 知识库

NocoSupport 支持在系统中编写和管理知识库文章，也可以接入已有的外部产品文档，供 AI Agent 在调查问题和起草回复时参考。

当现有知识库无法回答客户的问题时，Agent 会将其记录为**知识缺口（Knowledge Gaps）**。

![03-NocoSupport-Knowledge-gaps-zi4p7s.webp](https://static-docs.nocobase.com/03-NocoSupport-Knowledge-gaps-zi4p7s.webp)

客服人员可以查看对应的原始工单，并让 Agent 根据已有的处理记录生成知识补充建议。例如，将某个软件 Bug 的出现原因、受影响的版本、临时解决方案及最终修复方式整理成一篇知识库文章。

后续遇到类似问题时，客服和 AI Agent 都可以直接参考这些内容。

#### 自动化与 SLA

NocoSupport 将 SLA 与客户实际购买的服务关联起来。企业可以在服务目录中配置不同的支持方案，并分别设置：

* 服务时间和工作日
* 不同工单优先级对应的首次响应时限
* 后续响应时限及解决时限
* 客户所购服务的生效时间和到期时间

![04-NocoSupport-Service-catalog-ua1s6i.png](https://static-docs.nocobase.com/04-NocoSupport-Service-catalog-ua1s6i.png)

例如，标准支持服务要求在 4 个工作小时内首次回复，高级支持服务要求在 1 个工作小时内首次回复。即使两家客户提交了相同的问题，系统也会按照各自生效的服务计算截止时间。

客服人员可以在工单列表中查看即将超时或已经超时的工单，并在详情页中查看各项 SLA 的完成情况。

此外，团队还可以通过分配规则和工作流配置自动分派、超时提醒、工单重新打开及自动关闭等操作。

#### RBAC

NocoSupport 提供基于角色的访问控制（RBAC），预置了客服和主管两种业务角色。

* **客服**：处理工单、回复客户、添加内部备注、管理客户信息、创建任务及发起审批。
* **主管**：在客服权限的基础上，管理客户购买的服务、业务配置、AI Agent 及相关数据分析。

![05-NocoSupport-Roles-and-permissions-ve0jge.png](https://static-docs.nocobase.com/05-NocoSupport-Roles-and-permissions-ve0jge.png)

例如，客服人员可以查看客户购买的服务及对应的 SLA，但修改服务内容和有效期需要主管权限。

对于有更复杂权限需求的企业，还可以基于 NocoBase 的权限体系进一步定制角色、数据访问范围和操作权限。

#### 扩展与集成

NocoSupport 支持将客户工单与研发任务、内部审批以及外部研发管理工具关联起来。

当多个客户反馈同一个问题时，客服可以创建一个研发任务，并将相关工单关联到该任务。研发任务完成后，各张工单的负责人都会收到通知，方便分别跟进客户反馈。

![06-NocoSupport-Linked-tickets-xfliyv.png](https://static-docs.nocobase.com/06-NocoSupport-Linked-tickets-xfliyv.png)

如果研发团队已经在使用 GitHub、Linear、Jira 或 NocoBase Studio，也可以关联已有的研发事项，跟进问题的处理进度。

NocoSupport 基于 NocoBase 构建。NocoBase 是一个面向 AI 开发的开源应用底座，提供身份认证、权限管理、工作流、文件管理和 AI 接入等基础能力。

企业可以使用 Claude Code、Codex 等 AI 编码工具，在现有源码的基础上进一步定制客服系统。例如，在工单详情页增加客户使用的产品版本及历史升级记录，或者与已有的 CRM、合同管理和资产管理系统集成。

#### AI 能力

NocoSupport 内置了多个参与日常客户支持工作的 AI Agent，覆盖从收到工单到调查问题、起草回复和完善知识库的多个环节。

* **工单分诊**：添加标签、判断优先级，并查找近 30 天内反馈相同问题的工单。
* **问题调查**：检索历史工单、知识库、关联任务及授权访问的 GitHub 仓库，整理调查结果和参考来源。
* **工单摘要**：总结客户诉求、当前处理进度及下一步需要完成的工作。
* **回复起草**：结合知识库、内部备注及调查结果生成回复草稿，供客服确认或修改。
* **自动回复**：针对知识库已有明确答案的问题，在完成试运行和评测后开启自动发送。
* **多语言翻译**：协助客服阅读客户消息，并将回复翻译成客户使用的语言。

![07-NocoSupport-AI-investigation-4c2kmo.png](https://static-docs.nocobase.com/07-NocoSupport-AI-investigation-4c2kmo.png)

例如，当客户反馈软件升级后无法正常登录时，调查 Agent 可以查找类似工单、相关 GitHub Issue、Pull Request 和版本发布记录，将调查结果整理成一条带有参考来源的内部备注，并为客服起草回复。

团队可以自行选择 AI 模型，修改 Agent 使用的 Skills，并通过评测用例检查更换模型或调整 Skills 后的实际表现。

![08-NocoSupport-Agent-evaluations-gere5c.png](https://static-docs.nocobase.com/08-NocoSupport-Agent-evaluations-gere5c.png)

更多功能可以参考 [NocoSupport 官方文档](https://docs.nocobase.com/zh-CN/apps/support/)。

📖 延伸阅读：[Chatwoot vs. NocoSupport：两款开源客服系统的功能与使用成本对比](https://www.nocobase.com/zh-CN/blog/chatwoot-vs-nocosupport/)

### Zammad

**官网**： [https://zammad.com/](https://zammad.com/)

**GitHub**： [https://github.com/zammad/zammad](https://github.com/zammad/zammad)

**GitHub Stars**：5.3k

Zammad 是一款成熟的**开源工单与客服支持系统**，发布于 2016 年。它可运行在自有服务器或 Docker 环境，提供统一的工单入口，将来自邮件、聊天、电话和社交渠道的请求集中管理。作为一个 AGPL-3.0 开源项目，Zammad 强调透明、可定制和长期可维护的帮助台解决方案。

![Zammad1.png](https://static-docs.nocobase.com/Zammad1-sshj01.png)

#### Email 工单

Zammad 原生支持**邮件转工单机制**，并且可以将来自各种渠道的客户请求（包括邮件、聊天消息）转换成结构化工单，让客服团队无需手工录入即可处理大量来信。

![Zammad2.png](https://static-docs.nocobase.com/Zammad2-ikwx76.png)

#### 知识库

Zammad 内置**知识库与文本模块**功能，支持团队创建常见问题回答、标准回复模板以及可查询的客户帮助内容。客服人员和最终用户均可从知识库中查找信息，从而减少重复工单提交。

![Zammad3.png](https://static-docs.nocobase.com/Zammad3-ln6l3a.png)

#### 自动化/SLA

Zammad 内建对 SLA 的支持，让团队可以为不同类型的请求定义明确的响应和解决时间目标。管理员可以根据工单类别、客户群体或优先级设置**首次响应时间、更新响应时间和最终解决时间**，并根据这些时间点自动追踪和升级工单状态。系统还会基于定义的业务时间进行 SLA 计算，并在临近或超过目标时通过通知提示相关人员，从而帮助团队按承诺及时处理客户请求。

![Zammad4.png](https://static-docs.nocobase.com/Zammad4-lmfbx5.png)

#### RBAC

Zammad 的权限控制是以 **Roles（角色）+ Groups（工单组）访问级别**为核心。角色本质上是一组权限集合，除了内置的 admin、agent、customer 角色外，也支持自定义角色，并为不同角色配置不同的权限项。

在工单层面，Zammad 通过 **Group Access Levels** 来控制代理在特定组内的可见范围与操作能力（例如只读、可修改、可创建/可分配等）。角色还可以包含组权限配置，使不同团队在不同工单组里的权限边界更清晰。

![Zammad5.png](https://static-docs.nocobase.com/Zammad5-181ish.png)

#### 扩展与集成

Zammad 提供全面的 **REST API**，你可以通过 API 与其他业务系统或自动化服务联动；**Webhook** 功能则让工单事件可以实时推送到第三方平台，实现跨系统数据联动。Zammad 也支持多种身份验证集成，例如将现有的 LDAP/Active Directory 与单点登录（SAML、OpenID Connect）接入，这让权限与访问控制可以与企业身份体系保持一致。

此外，一些内置集成（如 GitHub/GitLab 的 Issue 关联）也让开发团队能在帮助台中查看和操作代码仓库问题。

![Zammad6.png](https://static-docs.nocobase.com/Zammad6-blwrqc.png)

#### AI 能力

Zammad 没有内建 AI 代理或智能工单执行功能。AI 通常需要通过外部集成（如调用 LLM 接口或与自动化引擎配合）来实现智能辅助手段。

从当前产品状态看：

* Zammad 在原生架构中**不直接内置** AI 运行环境
* 可以借助 API 与外部智能服务结合，但需要额外配置与开发

### FreeScout

**官网**： [https://freescout.net/](https://freescout.net/)

**GitHub**： https://github.com/freescout-helpdesk/freescout

**GitHub Stars**：4k

FreeScout 是一个轻量级开源帮助台系统，定位为**开源 Help Scout 替代品**。它的核心目标是以最小成本提供一个可自托管的共享邮箱工单管理平台，尤其适合中小团队进行邮件支持与工单协作。

与一些传统工单系统不同，它的侧重点不是复杂工作流或企业级 SLA 管理，而是让团队可以快速开始和维护基础的支持流程。

![FreeScout1.png](https://static-docs.nocobase.com/FreeScout1-0qtoo9.png)

#### Email 工单

FreeScout 的核心功能之一就是**邮件转工单**：

* 支持从一个或多个邮箱自动拉取邮件
* 将邮件转换成可分配的支持工单
* 支持邮件与工单的双向回复同步

![FreeScout2.png](https://static-docs.nocobase.com/FreeScout2-whkj1v.png)

对于多数邮件驱动的支持流程，这是 FreeScout 的基础能力，且逻辑清晰、运行稳定。

#### 知识库

FreeScout 提供了**基础的知识库模块**，可以用来发布常见问题、标准答案和帮助文档，但与某些更成熟的帮助台系统相比，其内容管理能力相对简单：

* 支持标题、内容分类
* 可供客户自助查询常见问题

![FreeScout3.png](https://static-docs.nocobase.com/FreeScout3-6boq0u.png)

整体而言，它适合用作问题解答汇总，但不够强大或复杂。

#### 自动化/SLA

FreeScout 的自动化能力是基础级别的：

* 支持简单规则触发（如条件分配、自动回复模板）
* 支持一些扩展模块来增强自动化逻辑

![FreeScout4.png](https://static-docs.nocobase.com/FreeScout4-62bkh8.png)

但它不具备像企业级工单系统那样的细粒度 **SLA 管理、复杂条件判断与工作流链**。通常需要借助插件或外部自动化引擎来实现更复杂的流程需求。

#### RBAC

FreeScout 提供基础的**角色与权限控制**，让管理员可以管理用户在系统中的可见性和操作权限。

系统默认有管理员和普通用户两类角色，管理员可以在 “设置 → 权限（Settings → Permissions）” 中为不同用户分配不同权限。

#### 扩展与集成

FreeScout 的扩展主要通过官方的 [Modules 模块体系](https://freescout.net/modules/)实现，用户可以根据团队规模和支持流程启用不同模块，例如团队协作、客户门户、自动化规则、SSO 登录、Telegram 通知等。这种模块化设计让 FreeScout 保持了轻量和易部署的特点，也适合中小团队快速补齐所需功能。

![FreeScout5b.png](https://static-docs.nocobase.com/FreeScout5-prh0ab.png)

#### AI 能力

FreeScout 本身没有内置 AI 功能，也没有原生为 AI 场景设计的能力。

但由于 FreeScout 是开源的，从技术层面你可以借助 API、自定义插件等方式与第三方 AI 服务集成，这种方式能满足一些简单的智能辅助场景。

### osTicket

**官网**：[https://osticket.com/](https://osticket.com/)

**GitHub**：[https://github.com/osTicket/osTicket](https://github.com/osTicket/osTicket)

**GitHub Stars**：3.6k

osTicket 是一款经典的**开源工单系统。**它的设计理念是**简单、稳定、低维护成本。**用最少的复杂度满足核心支持需求。osTicket 将邮件、表单、Web 门户等多渠道请求转为结构化工单，并通过队列、分配和状态管理实现这些请求的处理流转。

![osTicket1.png](https://static-docs.nocobase.com/osTicket1-q0at15.png)

osTicket 的整体功能覆盖了常规支持团队所需的核心能力：

* **邮件工单收集**：可以自动将邮箱邮件转成工单并在系统内组织处理。
* **工单队列与流程管理**：支持多队列、多状态流转和工单分配，便于团队协作。
* **知识库（FAQ）**：提供基础的常见问题与标准回复模板管理。
* **权限体系**：基础的角色与访问控制，通常划分管理员、支持代理和访客角色。
* **扩展机制（插件/集成）**：osTicket 提供一些插件/扩展支持，不过整体生态不像现代平台那样丰富。

在界面设计和工作体验方面，osTicket 保持了它一贯的“实用优先”风格，虽然没有最新产品那种华丽或模块化的配置界面，但其稳定、清晰且经过长期社区验证的 workflow 支持，依然让它成为很多团队选择的经典开源方案。

需要注意的是，osTicket **不具备任何原生的 AI 能力**，无法直接实现智能回复、自动分类或基于上下文的智能辅助。

除了面向客服的工单系统之外，开源社区中也有不少面向其他[工单场景的项目](https://github.com/topics/ticketing)，例如 GLPI 和 Attendize。

### GLPI

**官网**：[https://glpi-project.org/](https://glpi-project.org/)

**GitHub**：[https://github.com/glpi-project/glpi](https://github.com/glpi-project/glpi)

**GitHub Stars**：5.5k

**GLPI** 更偏向企业内部的 IT 服务管理（ITSM），用于处理设备报修、权限申请、运维支持等内部服务请求。

![GLPI1.png](https://static-docs.nocobase.com/GLPI1-6jttq6.png)

## 总结

开源世界里并不缺 Zendesk 的替代品，但它们大致可以分成两类：

第一类是**成熟的开源 help desk**，例如 Zammad、osTicket、FreeScout。它们覆盖邮件转工单、知识库、SLA 和基础权限体系，适合希望快速摆脱 SaaS 成本、获得自托管能力的团队。

第二类则开始走向新的方向：工单系统不再只是“客服工具”，而是企业业务流程的一部分，并逐步进入 **AI 驱动的阶段**。以 NocoSupport 为代表的新一代方案，把工单放在数据模型、权限、工作流和 AI 员工的统一上下文中，使 AI 不只是生成回复，而是真正参与到分类、检索、流程推进和系统搭建中。

如果你的目标只是替换 Zendesk，一个成熟的开源 help desk 可能已经足够；但如果你希望工单系统未来能够与业务深度集成，并成为 AI 支持流程的基础，那么选择 NocoSupport 会更具长期价值。

❤️ 感谢你阅读到这里，如果你觉得这篇文章内容还不错，欢迎分享给更多朋友！

相关阅读：

* [4 个值得关注的开源业务数据管理工具 ](https://www.nocobase.com/cn/blog/4-open-source-data-management-tools-for-business-systems)
* [4个适合企业业务流程的轻量化软件（附真实案例）](https://www.nocobase.com/cn/blog/4-lightweight-enterprise-software-for-business-processes)
* [6 个替代 Excel 的企业内部管理软件](https://www.nocobase.com/cn/blog/6-enterprise-softwares-to-replace-excel-for-internal-operations)
* [开发者收藏！10 个减少重复 CRUD 的开源工具](https://www.nocobase.com/cn/blog/10-open-source-tools-developers-use-to-reduce-repetitive-crud)
* [GitHub Star 数量前 12 的 AI 工作流项目](https://www.nocobase.com/cn/blog/top-12-ai-workflows-projects-with-the-most-github-stars)
* [最适合外包交付的 6 个开源无代码与低代码](https://www.nocobase.com/cn/blog/6-open-source-no-code-low-code-tools-for-software-agencies)
* [GitHub 上星星数量前 10 的 AI CRM 开源项目 ](https://www.nocobase.com/cn/blog/top-10-open-source-ai-crm-projects-with-the-most-github-stars)
* [如何快速搭建一个替换 Excel 的系统？（完整指南）](https://www.nocobase.com/cn/blog/how-to-quickly-build-a-real-system-to-replace-excel)
* [GitHub Star 数量前 5 的开源 AI 内部工具](https://www.nocobase.com/cn/blog/top-5-open-source-ai-internal-tools-on-github)
