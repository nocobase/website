## TL;DR

要让 Claude Code 或 Codex 开发的企业内部系统长期稳定运行，团队需要建立三项机制：

1. **统一系统底座：** 复用登录认证、角色权限、审批流程和操作日志等通用能力，让 Coding Agent 专注于业务功能的开发和迭代。
2. **统一业务权限：** 集中管理数据访问权限和审批规则，确保员工与业务 Agent 均在授权范围内执行业务操作。
3. **统一开发与发布流程：** 通过独立工作区、项目开发规范、代码审查、人工验收和发布前备份，管理应用的持续迭代。

NocoBase 为此提供了统一的应用底座，内置权限、登录认证、工作流、审批等 30 多项基础能力。团队可以使用 Claude Code、Codex 等 Coding Agent，基于统一的项目结构、开发规范和 Skills 开发业务应用，降低系统开发和长期维护的复杂度。

目前，NocoBase 有两个并行维护的版本：NocoBase 2 是 AI + 无代码开发平台，支持通过可视化配置搭建业务系统；NocoBase 3 是面向 AI 开发的开源应用底座，支持 Coding Agent 直接编写业务源码。

![01-nocobase-core-studio-overview-bgsvov.png](https://static-docs.nocobase.com/01-nocobase-core-studio-overview-bgsvov.png)

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

## 为什么 AI 开发的内部系统在后续迭代中容易失控？

在 Reddit 的 r/CRM 社区，一位拥有近 15 年 CRM 行业经验的用户发起了一场讨论：[使用 Vibe Coding 开发 CRM 的团队，如何保障系统的数据安全？](https://www.reddit.com/r/CRM/comments/1ygjils/those_vibe_coding_crms_how_are_you_managing/)

![02-reddit-crm-security-discussion-i5ksg7.png](https://static-docs.nocobase.com/02-reddit-crm-security-discussion-i5ksg7.png)

这位用户本身也经常使用 Vibe Coding，但他发现，不少企业最终因为维护成本、资源投入、安全性和扩展能力等问题，放弃了自行开发的 CRM 系统，转而使用成熟的商业产品。

评论区也有开发者指出，让 AI 从头编写身份认证、角色权限和 API 接口，可能引入越权访问和数据权限漏洞。还有用户建议，企业应定期进行第三方安全审计和渗透测试。

![03-reddit-crm-security-comments-z07ryo.png](https://static-docs.nocobase.com/03-reddit-crm-security-comments-z07ryo.png)

使用 Claude Code 或 Codex，团队可以快速完成一个内部应用的开发。但随着功能不断增加、参与开发的人员和 Agent 越来越多，原有的架构和开发规范未必能够得到持续遵守。如果缺少统一的系统底座和开发流程，不同应用在权限管理、数据结构和运维方式上的差异也会逐渐扩大。

在实际使用中，团队容易遇到以下四个问题：

1. **基础功能重复开发：** 每次使用 Claude Code 或 Codex 创建内部工具，都可能需要重新开发登录认证、角色权限和审批流程。随着应用数量增加，企业很难维持统一的安全标准。
2. **系统变更难以追溯：** 当某条业务规则出现问题时，团队难以快速定位是哪一次代码变更修改了数据库约束、影响了审批流程或调整了底层接口。
3. **数据迁移风险：** 在已有业务数据的系统中新增字段、调整数据模型或修改业务流程，远比开发一个全新应用复杂。Agent 生成的代码可能存在破坏性的数据结构变更，或遗漏对历史数据的兼容处理。
4. **缺少统一的部署与运维机制：** 不同应用采用不同的部署方式、环境配置和备份策略，部分应用甚至缺少有效的备份机制，导致后续升级、故障排查和版本回滚的成本不断增加。

Vibe Coding 可以帮助团队快速验证业务需求和搭建应用原型。但当应用开始承载真实的业务数据和日常工作时，团队就需要考虑谁可以访问数据、如何修改已有功能，以及系统出现问题后如何恢复。这些都需要在应用开发之初建立相应的管理机制。

推荐阅读：[别让 Codex 从零生成应用：6 个可组合的开源项目](https://www.nocobase.com/cn/blog/building-internal-tools-with-codex)

## 如何让 Coding Agent 开发的内部系统长期可维护？

登录认证、基于角色的访问控制（RBAC）、审批引擎和操作日志等通用能力，不应该由 Coding Agent 在每个项目中从头开发。团队可以通过共用底座提供这些能力，并建立统一的部署、备份和恢复机制，让 Coding Agent 专注于数据模型、页面视图、业务规则和外部集成等业务功能的开发。

为了保证 AI 开发的内部系统能够长期维护，团队可以遵循以下六项原则：

1. **使用统一的系统底座：** 复用登录认证、角色权限和操作日志等基础能力，减少重复开发，并为各个内部应用建立统一的安全标准。
2. **为 Agent 提供独立工作区：** 让不同的 Agent 在隔离的环境中进行开发和测试，限制对生产数据的直接访问，减少并行开发中的代码冲突。
3. **统一项目开发规范：** 通过 `AGENTS.md` 或 `CLAUDE.md` 等纳入版本管理的规则文件，明确代码规范、允许修改的范围和测试要求，使不同的 Agent 遵循统一的开发标准。
4. **对关键变更进行交叉审查：** 使用不同的 AI 模型进行代码开发和审查，重点检查业务逻辑、权限漏洞及边界条件，辅助人工评审。
5. **发布前进行人工验收：** Agent 负责制定开发方案和编写代码，由业务或技术负责人在预览环境中验证功能及业务流程，确认符合需求后再批准上线。
6. **建立发布前备份机制：** 在发布流程中设置数据库与系统配置的自动备份任务，并建立经过验证的版本回滚和数据恢复机制，降低系统更新失败带来的风险。

## 如何为 Claude Code 开发的应用配置角色权限和审批流程？

在使用 Claude Code 开发企业内部系统时，应尽量避免在不同的前后端文件中重复编写 `if (user.role === 'manager')` 这样的权限判断逻辑。随着业务规则不断增加，分散的权限判断也会增加系统的维护成本。

例如，在 CRM 系统中，企业可能要求折扣超过 15% 的报价单必须经过区域总监审批后才能发送给客户，并保留所有折扣修改记录。如果仅通过前端按钮和审批状态控制操作，可能无法有效限制用户或业务 Agent 通过 API 修改数据。

更好的方式是使用 NocoBase 3 Core 作为应用底座，复用已有的角色权限、工作流和审批能力，让 Coding Agent 专注于具体业务规则的开发：

1. **数据访问与操作权限：** 统一配置不同角色对报价单的查看、新建和编辑权限，限制 `approved_discount` 字段的修改权限，并在服务端执行权限校验。

   ![04-nocobase-core-role-permissions-pncblo.png](https://static-docs.nocobase.com/04-nocobase-core-role-permissions-pncblo.png)

   *图：NocoBase 3 Core 中的角色与数据访问权限配置界面*
2. **统一审批流程：** 当报价单折扣超过 15% 时，自动触发审批流程，将审批任务发送至区域总监的待办列表。审批通过后才允许发送报价单，并保留折扣修改记录及审批记录。
3. **业务 Agent 权限管理：** 当企业接入业务 Agent 协助销售人员起草报价单时，Agent 在授权范围内读取和修改业务数据，并遵守系统设置的权限和审批规则。

推荐阅读：[如何用 AI 和 NocoBase 搭建一套可投入生产的 CRM](https://www.nocobase.com/cn/blog/build-production-ready-crm-with-ai-and-nocobase)

## AI 开发应用的七步发布流程

新增审批规则、调整数据模型或修改业务流程，都可能影响正在运行的系统。尤其是涉及已有业务数据的变更，需要在发布前完成测试、审查和人工验收。

以 CRM 报价审批规则的调整为例，一次完整的应用变更可以分为以下七个步骤：

1. **提出需求：** 由业务或 IT 负责人明确变更目标及业务要求，例如 CRM 报价单折扣超过 15% 时，需要经过区域总监审批。
2. **方案确认：** Coding Agent 根据需求制定开发方案，明确涉及的数据模型、页面、业务规则及流程，经人工确认后开始开发。
3. **开发与测试：** Coding Agent 在独立工作区中完成代码开发，并使用测试数据验证功能及业务流程。
4. **变更审查：** 通过自动化测试、项目规则检查和代码审查，重点验证权限控制、数据迁移、业务逻辑及底座版本的兼容性。
5. **人工验收：** 业务或技术负责人在预览环境或测试环境中验证实际功能，确认符合业务需求后批准发布。

   ![05-nocobase-studio-human-acceptance-kssob1.png](https://static-docs.nocobase.com/05-nocobase-studio-human-acceptance-kssob1.png)

   *图：NocoBase Studio 中的开发协作与人工验收界面*
6. **发布前备份：** 根据预设的备份策略，在生产环境更新前自动备份数据库及必要的系统配置。
7. **受控发布：** 将经过审批的变更发布至生产环境，保留版本记录、审批记录及部署记录，并提供经过验证的版本回滚和数据恢复方案。

## 四种 AI 应用开发方式对比

选择哪种开发方式，取决于企业的业务复杂度、技术团队能力、长期维护成本，以及对权限管理、审计和私有部署的要求。以下是四种常见开发方式的对比：


| 开发方式                                                                          | 核心优势                                                                        | 需要额外考虑的问题                                                                   | 长期维护方式                                            |
| --------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------------------- |
| 直接使用 Coding Agent（如 Claude Code、Codex、Cursor）                            | 开发效率高，可自主选择技术栈，支持源码级定制                                    | 需要自行开发或集成登录认证、角色权限、审批流程、操作日志，并建立测试、部署和备份机制 | 由内部研发团队负责开发、部署及持续维护                  |
| AI 应用生成工具                                                                   | 通过自然语言快速生成应用，适合原型验证及相对独立的业务场景                      | 复杂业务逻辑、数据权限、私有部署及源码管理能力因平台而异                             | 团队负责业务功能迭代，基础设施维护取决于平台及部署方式  |
| 内部工具平台（如 Retool、NocoBase 2、ToolJet、Windmill、Superblocks、Power Apps） | 提供预置界面组件、数据源连接器及权限管理等能力，减少基础功能开发工作            | 复杂业务需求可能需要额外开发，同时需要考虑平台扩展能力、授权方式及长期使用成本       | 由平台管理员、IT 团队及应用开发人员共同维护             |
| Coding Agent + 共用底座（如 Claude Code、Codex + NocoBase 3）                     | 复用登录认证、角色权限、审批流程等通用能力，同时支持 AI Coding 和源码级业务定制 | 需要明确业务需求、制定开发规范，并建立代码审查、测试及发布管理机制                   | IT 团队与业务负责人通过统一的开发协作和发布流程共同维护 |

Coding Agent + 共用底座是一种基于统一应用架构的 AI 开发方式。系统底座负责提供身份认证、角色权限、工作流等通用能力，Coding Agent 负责开发和维护具体的业务功能，团队则通过统一的开发规范、代码审查和发布流程管理应用变更。

推荐阅读：[从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)

## 使用 NocoBase 开发和管理 AI 构建的企业应用

NocoBase 是面向 AI 开发的开源应用底座，最新版本是 NocoBase 3。它提供登录认证、角色权限、工作流、审批、文件存储及 AI 接入等 30 多项基础能力，支持团队使用 Claude Code、Codex、OpenCode 等 Coding Agent 开发企业业务系统。

Coding Agent 可以基于统一的项目结构、开发规范和 Skills，直接在应用源码中开发业务功能，无需重复开发和验证已有的基础能力。即使更换开发人员、AI 模型或开发会话，团队也可以遵循统一的架构规范持续迭代应用。

![07-nocobase-core-plugins-0kiit9.png](https://static-docs.nocobase.com/07-nocobase-core-plugins-0kiit9.png)

与早期采用可视化配置方式的 AI + 无代码开发平台 NocoBase 2 不同，NocoBase 3 由 Coding Agent 直接编写业务源码，应用发布后独立运行。目前两代产品均在持续维护。

对于涉及多人、多 Agent 协作的开发项目，团队还可以使用独立的开发协作工具 Studio，管理开发任务、独立工作区、代码审查、应用预览、人工验收和版本发布，建立统一的开发、审查和发布流程。

![08-nocobase-studio-agents-9qyqrh.png](https://static-docs.nocobase.com/08-nocobase-studio-agents-9qyqrh.png)

NocoBase 支持自托管，企业可以自主部署业务应用，并管理应用源码、业务数据及运行环境。接入外部 AI 模型或第三方服务时，企业仍需根据实际业务需求配置数据访问权限和传输范围。

不同版本支持的高级审批、审计日志及发布管理功能，可参考 [NocoBase 定价页面](https://www.nocobase.com/pricing)。

### 从 NocoBase 3 开始上手

如果你已经在使用 Claude Code、Codex 或 Cursor，可以安装 NocoBase 3 的应用创建 Skill，让 Coding Agent 帮你在本地创建并启动应用。

准备好 Node.js 24 或更高版本及 pnpm 11 后，执行以下命令（Windows 用户需在 WSL 环境中操作）：

```bash
npx skills@latest add nocobase/skills-v3 --skill nocobase-create-app -g
```

安装完成后，重新打开 Coding Agent，输入以下指令：

```text
帮我在 my-app 目录中创建一个使用 SQLite 的 NocoBase 3 应用，启动后告诉我访问地址和登录账号。
```

创建应用后，你可以继续使用 Coding Agent 开发数据模型、页面和业务流程，并复用 Core 提供的登录认证、角色权限等基础能力。更多安装及开发说明，请参考 [NocoBase 3 快速开始指南](https://docs.nocobase.com/core/quickstart/)。

当应用需要由多人共同开发或持续迭代时，可以进一步使用 Studio 管理开发任务、代码审查、人工验收及版本发布。

关于如何配置这些能力，可以参考[使用 NocoBase 3 构建可靠的企业应用](https://docs.nocobase.com/guides/build-reliable-enterprise-apps/)。

如果你觉得这篇文章有帮助，欢迎分享给正在使用 AI Coding 开发企业内部系统的同事或团队。



**相关阅读**

* [Twenty vs. NocoCRM：开源 AI CRM 功能、自动化与定价对比](https://www.nocobase.com/zh-CN/blog/twenty-vs-nococrm/)
* [企业如何安全地使用 AI？7 款开源与自托管平台推荐](https://www.nocobase.com/zh-CN/blog/secure-ai-platforms-for-business/)
* [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
* [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
* [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
* [企业如何在现有系统中引入 AI？](https://www.nocobase.com/zh-CN/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [如何用 AI 和 NocoBase 构建真实的业务系统：以汽车租赁管理系统为例](https://www.nocobase.com/zh-CN/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [10 个适合企业使用的开源 AI Agent 平台：从自动化到内部应用](https://www.nocobase.com/zh-CN/blog/open-source-ai-agent-platforms-for-business/)
* [如何用 AI 搭建一套可投入生产的工单系统](https://www.nocobase.com/zh-CN/blog/build-production-ready-ticketing-system-with-ai/)
