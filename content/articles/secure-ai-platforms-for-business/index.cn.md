在 Reddit 的 [r/mlops](https://www.reddit.com/r/mlops/comments/1v4e9nm/why_is_ai_agent_governance_in_the_enterprise_so/) 中，有位用户分享了团队在部署企业 AI Agent 时遇到的问题。

他们最初只是使用简单的 AI 聊天机器人，后来逐渐让 AI 读取内部客户数据、创建和更新 IT 工单，调用企业内部服务。公司原本已经有安全策略、身份管理和日志系统，但随着 AI 参与的业务越来越多，这些机制也开始暴露出一些问题。

![Image](https://internal-api-drive-stream.feishu.cn/space/api/box/stream/download/authcode/?code=M2Q5ZWVlZGQ2NTBlMzlhOGQwNGM1ZTQxNDE1MGUyOWFfYWZiYzE1NTY0NmQ4YTBjZDMyMDJhZGUxMGNmNDlmMDZfSUQ6NzcxNTEwNjY1MDc1MDc0OTcxOV8xNzk2NDAxOTExOjE3OTY0ODgzMTFfVjM)

多个 Agent 共用访问凭证，执行记录又分散在不同系统中。一旦出现问题，团队往往需要花不少时间才能弄清楚 AI 以什么身份访问了哪些数据，又执行了哪些操作。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

**对于企业来说，选择 AI 平台时，除了关注模型能力，还需要考虑平台能否有效管理数据访问权限、控制 AI 的操作范围，并在出现问题时追溯整个执行过程。**

如果你的团队也在考虑如何将 AI 安全地引入企业业务，可以从一些支持自托管的开源平台入手。

本文整理了 7 款开源 AI 平台，重点介绍它们在安全与治理方面的特点，以及各自适合的业务场景，希望可以帮助你判断哪些平台更适合自己的业务需求。

## 01｜企业选择 AI 平台时，需要关注哪些安全能力？

自托管能够帮助企业掌握部署环境和数据，但即使将 AI 应用部署在自己的服务器上，调用外部模型、连接第三方工具或执行自动化任务时，仍然可能涉及数据传输和权限管理。因此，在选择企业 AI 平台时，可以重点关注以下几个方面。


| **安全维度**            | **核心关注内容**                   | **实际业务场景**                            |
| ----------------------- | ---------------------------------- | ------------------------------------------- |
| **私有部署与数据隐私**  | 部署环境、数据存储、外部数据传输   | 客户资料和财务数据是否会离开企业环境        |
| **身份认证与访问权限**  | 用户认证、角色权限、数据访问范围   | 销售人员只能通过 AI 查询自己负责的客户      |
| **AI Agent 与执行控制** | Agent 权限、工具调用、业务操作范围 | AI 可以查询库存，但不能未经授权修改库存     |
| **人工干预与审批**      | 人工确认、审批工作流、关键决策     | AI 生成采购订单，由负责人审批后执行         |
| **审计与运行监控**      | 操作日志、执行记录、异常追踪       | 追踪 AI 修改了哪些数据、调用了哪些工具      |
| **模型与基础设施控制**  | 本地模型、多模型接入、API 管理     | 根据数据敏感程度选择本地或商业模型          |
| **应用变更治理**        | 代码评审、版本管理、测试与发布     | AI 修改业务系统后，经过检查再发布到生产环境 |

## 02｜7 款开源与自托管 AI 平台推荐

### 1. NocoBase

- **GitHub：** [https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)
- **官网：** [https://www.nocobase.com/](https://www.nocobase.com/)
- **GitHub Stars：** 25.1k
- **相关文档：** [https://docs.nocobase.com/core/](https://docs.nocobase.com/core/)

**产品介绍**

NocoBase 是一个让企业使用 AI 构建、运行和持续改进业务系统的开源平台。

NocoBase 3 提供两个核心产品：

- [**NocoBase Core**](https://www.nocobase.com/core/)：面向 AI 开发的开源应用底座，提供数据模型、角色权限、身份认证、工作流、审批和 AI 集成等基础能力，让 Agent 专注于企业自身的业务逻辑，无需反复开发通用模块。
- [**NocoBase Studio**](https://www.nocobase.com/studio/)：面向人与 Agent 协同开发的商业治理平台，将需求、开发、代码评审、测试、验收和发布纳入统一流程，让团队能够持续管理 AI 开发的业务系统。

![nocobase-01-core-business-application-m1x2jt.png](https://static-docs.nocobase.com/nocobase-01-core-business-application-m1x2jt.png)

企业可以使用 NocoBase 构建 CRM、采购管理、IT 资产管理和工单等业务系统，并自主掌握业务源码、数据及运行环境。

![nocobase-02-studio-development-c9iast.png](https://static-docs.nocobase.com/nocobase-02-studio-development-c9iast.png)

[NocoBase 2](https://nocode.nocobase.com/) 主要采用无代码、低代码的开发方式，通过可视化配置搭建数据模型、页面、权限和工作流。NocoBase 3 则进一步面向 AI 驱动的软件开发，采用基于源码的开发方式，让 Agent 负责业务功能的开发，由人确定需求并作出关键决策。

**安全与治理亮点**

- **开发阶段：让 AI 生成的代码和系统变更处于可控的开发流程中。** NocoBase Core 提供统一的应用架构和经过持续维护的基础模块，减少 AI 重复编写权限、审批等复杂功能所带来的安全风险。通过 NocoBase Studio，团队还可以对 Agent 的开发过程进行管理，将代码评审、跨模型审查、自动化测试、人工验收和发布审批纳入开发流程，避免未经验证的变更直接进入生产环境。

![nocobase-03-development-governance-0oiw3k.png](https://static-docs.nocobase.com/nocobase-03-development-governance-0oiw3k.png)

- **运行阶段：让 AI 在明确的权限和业务规则下参与工作。** 基于 NocoBase Core 构建的业务系统，可以通过角色权限、数据访问范围、工具授权、审批工作流和执行记录管理 AI 的业务行为。例如，AI 销售助手按照所属用户的权限查询客户信息，AI 采购助手可以协助生成采购订单，但关键操作仍需按照企业设定的审批规则执行。团队也可以通过工作流、审批和 Agent 执行记录追踪相关业务操作。

![nocobase-04-core-role-permissions-qrjaht.png](https://static-docs.nocobase.com/nocobase-04-core-role-permissions-qrjaht.png)

**适用场景**

希望使用 AI 构建和持续改进企业业务系统，并在系统开发、上线及日常运行过程中，对代码变更、数据访问、业务权限和 AI 执行行为进行统一管理的企业。

### 2. Sim

- **GitHub：** [https://github.com/simstudioai/sim](https://github.com/simstudioai/sim)
- **官网：** [https://www.sim.ai/](https://www.sim.ai/)
- **GitHub Stars：** 30.2k
- **相关文档：** [https://docs.sim.ai/platform/enterprise/access-control](https://docs.sim.ai/platform/enterprise/access-control)

**产品介绍**

Sim 是一个面向团队的 AI Agent 与工作流开发平台。通过可视化编辑器，用户可以将大语言模型、数据库、API、MCP 和第三方应用连接起来，构建能够执行多步骤任务的 AI Agent。Sim 支持自托管部署，团队可以在自己的运行环境中开发、测试和管理 AI 工作流。

![sim-01-agent-workflow-33wj8j.png](https://static-docs.nocobase.com/sim-01-agent-workflow-33wj8j.png)

**安全与治理亮点**

- **集中管理 AI Agent 可以使用的模型和工具。** Sim 支持通过权限组限制成员可以使用的模型供应商、工作流节点及外部工具。例如，企业可以允许普通员工构建文档处理流程，但限制他们使用特定模型或连接涉及敏感数据的业务工具。

![sim-02-connected-tool-permissions-kz6v49.png](https://static-docs.nocobase.com/sim-02-connected-tool-permissions-kz6v49.png)

- **统一管理团队协作与工作流配置。** 企业可以通过组织、工作区和成员权限管理不同团队的协作范围，并结合企业版提供的单点登录、成员同步及审计日志等能力，管理人员访问和追踪配置变更。

**适用场景**

需要多个部门共同开发和运行 AI Agent，并希望集中管理工作流、模型使用和外部工具访问权限的企业。

### 3. Onyx

- **GitHub：** [https://github.com/onyx-dot-app/onyx](https://github.com/onyx-dot-app/onyx)
- **官网：** [https://www.onyx.app/](https://www.onyx.app/)
- **GitHub Stars：** 33.6k
- **相关文档：** [https://github.com/onyx-dot-app/documentation/blob/main/security/architecture/access_controls.mdx](https://github.com/onyx-dot-app/documentation/blob/main/security/architecture/access_controls.mdx)

**产品介绍**

Onyx（原 Danswer）是一个面向企业的 AI 搜索与知识助手平台，可以连接 Google Drive、Confluence、Slack、Salesforce 等企业数据源，让员工通过自然语言检索内部信息、分析文档和获取业务相关答案。Onyx 支持自托管和多模型接入，企业可以在自己的基础设施中建立统一的 AI 知识入口。

![onyx-01-enterprise-knowledge-assistant-xnoz58.png](https://static-docs.nocobase.com/onyx-01-enterprise-knowledge-assistant-xnoz58.png)

**安全与治理亮点**

- **让 AI 检索遵循原有的文档访问权限。** 企业内部不同部门通常拥有不同的信息访问范围。Onyx 支持对部分数据源同步原有的文档权限。例如，即使财务文件和普通业务文档都进入同一个知识检索平台，普通员工也只能检索其有权访问的内容。数据源权限同步属于企业版功能。
- **在增加 AI 知识访问入口时保留权限边界。** Onyx 可以通过用户、用户组和数据源访问设置管理知识资源。企业通过 MCP 接入其他 AI 客户端时，也可以使用与访问凭证所属用户相对应的文档权限，避免因为增加新的 AI 访问入口而直接开放全部知识资源。

![onyx-02-group-permissions-rksw1t.png](https://static-docs.nocobase.com/onyx-02-group-permissions-rksw1t.png)

**适用场景**

拥有大量分散在不同平台中的内部文档，希望建立统一的企业 AI 搜索和知识助手，同时保留现有文档访问权限的团队。

### 4. LibreChat

- **GitHub：** [https://github.com/LibreChat-AI/LibreChat](https://github.com/LibreChat-AI/LibreChat)
- **官网：** [https://www.librechat.ai/](https://www.librechat.ai/)
- **GitHub Stars：** 41.9k
- **相关文档：** [https://www.librechat.ai/docs/features/access_control](https://www.librechat.ai/docs/features/access_control)

**产品介绍**

LibreChat 是一个支持多种大语言模型的开源 AI 聊天与助手平台。它提供统一的对话界面，并支持自定义 Agent、文件检索、MCP 工具和多模型切换。企业可以通过自托管方式部署 LibreChat，为员工提供统一的 AI 使用入口，而不必让每个员工分别注册和管理不同的 AI 服务。

![librechat-01-ai-assistant-5e4wf5.png](https://static-docs.nocobase.com/librechat-01-ai-assistant-5e4wf5.png)

**安全与治理亮点**

- **将员工的 AI 使用纳入企业身份与权限管理。** LibreChat 支持 OAuth、OIDC、SAML、LDAP 等身份认证方式，并可以通过用户、用户组和角色配置不同的功能权限。例如，企业可以允许普通员工使用已有的 AI Agent，同时仅向特定团队开放 Agent 创建、MCP 工具配置和资源共享功能。
- **控制 AI Agent 和内部资源的共享范围。** LibreChat 为 Agent、提示词和 MCP 服务器等资源提供访问控制机制。企业可以决定哪些资源仅限个人使用，哪些可以向指定部门开放，以及哪些成员拥有编辑和共享权限。

![librechat-02-agent-sharing-permissions-x12vpd.png](https://static-docs.nocobase.com/librechat-02-agent-sharing-permissions-x12vpd.png)

**适用场景**

希望为员工提供统一的企业 AI 助手，并集中管理用户身份、AI 功能、模型配置和团队资源共享的企业。

### 5. ToolJet

- **GitHub：** [https://github.com/ToolJet/ToolJet](https://github.com/ToolJet/ToolJet)
- **官网：** [https://tooljet.com/](https://tooljet.com/)
- **GitHub Stars：** 38.3k
- **相关文档：** [https://docs.tooljet.com/docs/user-management/role-based-access/access-control/](https://docs.tooljet.com/docs/user-management/role-based-access/access-control/)

**产品介绍**

ToolJet 是一个用于构建企业内部工具和业务应用的开发平台，支持连接数据库、API 和第三方服务，并通过可视化开发、AI 应用生成、Agent 和工作流等能力搭建内部管理系统。企业可以利用 ToolJet 构建运营看板、数据管理工具、后台管理系统及 AI 辅助业务应用，并根据需求进行自托管部署。

![tooljet-01-visual-app-builder-k1i4pm.png](https://static-docs.nocobase.com/tooljet-01-visual-app-builder-k1i4pm.png)

**安全与治理亮点**

- **分别管理应用访问权限与数据源权限。** ToolJet 支持对应用、数据源和模块配置细粒度访问权限。例如，运营人员可以通过内部工具查询订单和处理业务，但不一定拥有修改应用、配置数据库连接或创建数据查询的权限。企业可以根据岗位职责分别设置应用使用者和开发者的访问范围。

![tooljet-02-data-source-permissions-74bx6x.png](https://static-docs.nocobase.com/tooljet-02-data-source-permissions-74bx6x.png)

- **通过环境管理和审计机制降低应用变更风险。** ToolJet 支持开发、测试和生产环境管理，并提供 GitSync、审计日志等治理能力。团队可以在独立环境中构建和测试应用，再将经过验证的版本发布到生产环境，同时通过审计记录追踪权限和配置变更。部分功能需要商业版本授权。

**适用场景**

需要快速开发企业内部工具、数据操作界面和 AI 业务应用，同时希望管理数据源访问、开发权限及应用发布流程的团队。

### 6. AnythingLLM

- **GitHub：** [https://github.com/Mintplex-Labs/anything-llm](https://github.com/Mintplex-Labs/anything-llm)
- **官网：** [https://anythingllm.com/](https://anythingllm.com/)
- **GitHub Stars：** 64.6k
- **相关文档：** [https://docs.anythingllm.com/features/security-and-access](https://docs.anythingllm.com/features/security-and-access)

**产品介绍**

AnythingLLM 是一个以本地运行和私有 AI 使用为主要方向的开源平台，集成了多模型聊天、文档知识库、RAG 和 AI Agent 等能力。它提供桌面版和 Docker 部署方式，既可以用于个人本地 AI 助手，也可以作为企业内部的多用户知识库和 AI 工作空间。

![anythingllm-01-private-document-workspace-fr3muq.png](https://static-docs.nocobase.com/anythingllm-01-private-document-workspace-fr3muq.png)

**安全与治理亮点**

- **支持将完整的 AI 知识处理过程部署在本地。** AnythingLLM 可以连接本地大语言模型、Embedding 模型及向量数据库。当这些组件和相关工具均部署在本地时，企业可以在不依赖外部模型 API 的情况下处理内部文档、构建知识库和开展 AI 对话。这对于不希望敏感文件离开内部环境的团队尤其有价值。
- **通过工作空间管理不同团队的知识访问范围。** AnythingLLM 的 Docker 版本支持多用户模式及工作空间访问管理。企业可以为财务、人力资源、销售等部门分别建立知识工作空间，并根据用户角色分配访问权限，让不同团队在共享 AI 基础设施的同时管理各自的知识资源。

![anythingllm-02-docker-multi-user-mode-6sptr6.png](https://static-docs.nocobase.com/anythingllm-02-docker-multi-user-mode-6sptr6.png)

**适用场景**

希望在本地环境中处理内部文档、搭建私有知识库和 AI 助手，并对数据隐私及外部服务依赖有较高要求的企业。

### 7. LiteLLM

- **GitHub：** [https://github.com/BerriAI/litellm](https://github.com/BerriAI/litellm)
- **官网：** [https://www.litellm.ai/](https://www.litellm.ai/)
- **GitHub Stars：** 64k
- **相关文档：** [https://docs.litellm.ai/docs/proxy/virtual_keys](https://docs.litellm.ai/docs/proxy/virtual_keys)

**产品介绍**

LiteLLM 是一个用于统一管理大语言模型访问的开源 AI Gateway。它可以通过统一接口连接不同商业模型和本地模型，为企业内部应用、开发团队和 AI Agent 提供集中管理的模型访问服务。当企业同时使用多个模型供应商时，可以通过 LiteLLM 统一处理模型接入、API Key、调用成本和使用记录。

**安全与治理亮点**

- **集中管理不同团队和应用的模型访问权限。** LiteLLM 支持通过虚拟 API Key 为不同用户、团队和应用分配模型访问范围、调用预算及有效期。例如，企业可以规定某个处理敏感数据的应用只能调用指定的内部模型，同时允许其他应用使用经过批准的商业模型。开发团队也不需要分别持有各个模型供应商的原始 API Key。

![litellm-01-gateway-usage-dashboard-xlywz2.jpg](https://static-docs.nocobase.com/litellm-01-gateway-usage-dashboard-xlywz2.jpg)

- **在模型调用层统一实施安全规则与运行监控。** LiteLLM 支持配置 Guardrails、模型调用日志及使用情况监控。企业可以根据所接入的 Guardrails 对敏感信息、模型输入和输出实施检查，并集中查看不同应用的调用情况。部分高级审计和身份管理能力属于企业版功能。

![litellm-02-virtual-key-model-access-iswd8q.png](https://static-docs.nocobase.com/litellm-02-virtual-key-model-access-iswd8q.png)

**适用场景**

已经在多个部门、业务系统或 AI 应用中使用不同模型，希望集中管理模型访问权限、API Key、安全规则及调用记录的企业。

## 结语

不同企业使用 AI 的方式不同，对应的安全要求也有所不同。你可以根据以下几个实际需求选择合适的平台：


| 如果你的企业需要……                                                               | 推荐平台                         |
| ---------------------------------------------------------------------------------- | -------------------------------- |
| **构建和持续改进 AI 驱动的业务系统**，并管理数据权限、业务审批、操作审计和应用变更 | NocoBase、ToolJet                |
| **开发 AI Agent 和自动化工作流**，并管理模型、工具调用及任务执行范围               | NocoBase、Sim                    |
| **建立企业内部知识库与 AI 搜索能力**，并管理不同用户的知识访问权限                 | Onyx、NocoBase、AnythingLLM      |
| **为员工构建私有 AI 助手**，并集中管理用户身份、模型选择和资源访问权限             | LibreChat、AnythingLLM、NocoBase |
| **统一管理多个 AI 应用的模型访问**，包括 API Key、模型权限、调用成本和安全规则     | LiteLLM                          |

随着 AI 参与企业业务的程度加深，企业需要管理的也不仅是数据和模型，还包括业务权限、执行过程以及系统本身的变更。因此，在选择 AI 平台时，除了考虑当前的使用需求，也可以进一步评估平台是否支持未来的业务扩展、持续开发与安全管理。

如果这篇文章对你有帮助，也欢迎分享给正在探索企业 AI 应用和安全治理的同事或朋友。


**相关阅读**

- [24 个开源 AI 平台盘点：个人开发、团队协作与企业部署](https://www.nocobase.com/zh-CN/blog/open-source-ai-platforms-individuals-teams/)
- [企业 AI 转型：10 个支持自托管的开源项目推荐](https://www.nocobase.com/zh-CN/blog/open-source-enterprise-ai-platforms-github/)
- [从 AI Coding 到应用治理：企业如何管理不断增长的内部应用？](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)
- [企业如何在现有系统中引入 AI？](https://www.nocobase.com/zh-CN/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
- [如何用 AI 和 NocoBase 构建真实的业务系统：以汽车租赁管理系统为例](https://www.nocobase.com/zh-CN/blog/build-car-rental-management-system-with-ai-and-nocobase/)
- [10 个适合企业使用的开源 AI Agent 平台：从自动化到内部应用](https://www.nocobase.com/zh-CN/blog/open-source-ai-agent-platforms-for-business/)
- [如何用 AI 搭建一套可投入生产的工单系统](https://www.nocobase.com/zh-CN/blog/build-production-ready-ticketing-system-with-ai/)
- [如何用 AI 和 NocoBase 在 2 小时内搭建一套企业 IT 运维系统](https://www.nocobase.com/zh-CN/blog/build-it-operations-system-with-ai-nocobase/)
