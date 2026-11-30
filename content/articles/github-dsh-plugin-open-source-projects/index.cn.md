## 1. 引言

随着 DeepSeek 的不断发展，越来越多的开发者开始将其应用于日常开发工作。DeepSeek Harness（DSH）的插件化架构也为开发者提供了丰富的扩展空间，开源社区围绕不同的开发需求推出了许多实用工具。

在 Reddit 的 r/DeepSeek 社区，我们经常能看到类似的讨论：[DeepSeek Harness 有哪些值得使用的插件？](https://www.reddit.com/r/DeepSeek/comments/1xakeuy/which_plugins_are_the_best_in_deepseek_harness/) 开发者们希望通过不同的工具扩展 Agent 的能力，提高日常开发效率。

![image](https://static-docs.nocobase.com/image-b0rtiq.png)

在浏览 GitHub 的 [dsh-plugin Topic](https://github.com/topics/dsh-plugin?o=desc&s=stars) 时，我们也发现了许多值得关注的开源项目。其中既有面向 DeepSeek Harness 的移动端和桌面端客户端，也有提供 AI Agent 记忆管理、知识检索和多 Agent 编排能力的工具，以及面向软件开发、产品设计和企业应用建设的平台。

这些项目将 AI 的能力应用于更具体的开发和业务场景。开发者可以根据实际需求选择相应的工具，并将其融入现有的开发工作流。

本文从中选取了 12 个值得关注的开源项目，向你介绍它们的产品定位、核心功能和适用场景，希望帮助你找到适合自己或团队的 AI 工具。

---

💬 嗨！你正在阅读 NocoBase 博客。NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。欢迎在 [GitHub](https://github.com/nocobase/nocobase) 上了解我们。

---

## 2. 什么是 DeepSeek Harness（DSH）？

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 是 DeepSeek 推出的开源 Agent Harness，采用以插件为核心的架构，设计理念为 Everything is a Plugin（万物皆插件）。

![DeepSeek Harness 官方横幅：Everything is a Plugin](https://repository-images.githubusercontent.com/1333065091/05ca062c-0277-415c-90b5-f43277f73436)

要理解 DeepSeek Harness，可以先了解大语言模型与 Agent Harness 之间的关系。

大语言模型负责理解用户需求、推理和生成内容，而 Agent Harness 为模型提供执行任务所需的运行环境，负责组织工具调用、上下文管理以及与外部资源的交互。

例如，当你让 AI 分析一个代码库并修改其中的某个功能时，模型需要获取相关文件、理解项目结构、调用开发工具，并根据执行结果决定后续操作。这些工作都需要 Harness 的支持。

DeepSeek Harness 的插件化设计允许开发者根据不同的任务需求扩展 Agent 的能力，例如引入新的工具、知识资源或交互方式，而不必重新开发整个 Agent 运行框架。

## 3. GitHub dsh-plugin 话题下值得关注的开源项目

下面这些项目覆盖了企业应用开发、Agent 基础设施、客户端、知识管理、信息研究和可视化设计等不同领域。

你可以先通过这张表格了解各个项目的主要用途，再进一步查看感兴趣的工具。


| 项目                                                              | 主要用途                      | 适合人群             | GitHub Stars |
| ----------------------------------------------------------------- | ----------------------------- | -------------------- | -----------: |
| [NocoBase](https://github.com/nocobase/nocobase)                  | 企业应用开发与治理            | 企业 IT 团队、开发者 |        25.0k |
| [DSH Go](https://github.com/ccch1mneyyy/dsh-go)                   | DeepSeek Harness 移动端客户端 | 开发者、移动办公用户 |        33.7k |
| [DSH Desktop](https://github.com/anywhere-labs/dsh-desktop)       | DeepSeek Harness 桌面客户端   | AI Agent 用户        |        37.0k |
| [Next AI Draw.io](https://github.com/DayuanJiang/next-ai-draw-io) | AI 图表生成与编辑             | 开发者、产品经理     |        37.2k |
| [WeKnora](https://github.com/Tencent/WeKnora)                     | 企业知识库与 RAG              | 企业知识管理团队     |        38.4k |
| [OpenViking](https://github.com/volcengine/OpenViking)            | Agent 上下文管理              | AI Agent 开发者      |        43.0k |
| [Hindsight](https://github.com/vectorize-io/hindsight)            | Agent 长期记忆                | AI 应用开发者        |        64.0k |
| [Last30Days](https://github.com/mvanhorn/last30days-skill)        | 近期信息检索与研究            | 研究人员、市场团队   |        76.7k |
| [Ruflo](https://github.com/ruvnet/ruflo)                          | 多 Agent 编排与协作           | 软件开发团队         |        82.6k |
| [Archify](https://github.com/tt-a1i/archify)                      | 软件架构分析与可视化          | 软件架构师、开发者   |       101.2k |
| [Open Design](https://github.com/nexu-io/open-design)             | AI 设计与原型开发             | 设计师、产品团队     |       110.0k |
| [REA](https://github.com/morluto/rea)                             | AI 辅助逆向工程               | 软件安全研究人员     |         482k |


### 1. NocoBase

- **GitHub:** [https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)
- **Website:** [https://www.nocobase.com/](https://www.nocobase.com/)
- **GitHub Stars:** 25.0k

![NocoBase 角色编辑界面：配置业务操作与数据范围权限](https://docs.nocobase.com/assets/core/developing-apps/authentication-and-permissions/permissions.png)

NocoBase 是一个面向企业应用开发的开源平台，让 AI 参与业务系统的构建和持续改进。

借助 Coding Agent，开发者可以快速将业务需求转化为可运行的应用。但对于需要长期使用的业务系统，开发工作还涉及数据管理、权限控制、业务流程、系统集成和后续维护。如果每个应用都从零开始开发，这些通用能力往往需要重复建设。

NocoBase 为企业应用提供统一的开发底座，并通过开发规范和 Skills 指导 Coding Agent 在此基础上构建业务应用。开发者可以接入自己常用的 AI Agent，根据实际业务需求进行应用开发和功能扩展。

在复用基础能力的同时，NocoBase 保留了代码开发的灵活性。不同应用可以拥有独立的业务逻辑、界面和交互方式，开发者可以根据实际需求进行定制，无需受限于固定功能和预设业务模板。

**核心功能：**

- **NocoBase Core：** 提供数据、权限、工作流与审批、文件、操作记录等企业应用基础能力，让开发者和 Coding Agent 将更多精力放在具体业务需求上。
  ![NocoBase 订单支付工作流定义，包含状态与参数设置](https://static-docs.nocobase.com/20261108090920.png)
- **AI 辅助应用开发：** 通过 Skills 为 Coding Agent 提供开发规范和操作指导，支持应用创建、功能扩展和持续改进。
- **NocoBase Studio：** 集中组织和管理 Coding Agent 的开发任务，支持任务跟踪、应用预览、人工验收与批准以及发布管理，让团队能够参与关键开发决策，并掌握应用的交付过程。
  ![NocoBase Studio 任务详情：当前步骤、Agent 说明与检查项](https://static-docs.nocobase.com/studio-en-req-now-20261111-normal-2x.webp)

**适用场景：**

NocoBase 适合个人开发者、软件服务商以及希望借助 AI 建设和管理业务系统的企业团队。

- **个人与独立开发者：** 借助 Coding Agent 快速将想法转化为可运行的应用，减少基础功能的开发工作，专注于产品创意和用户需求。
- **企业 IT 与业务团队：** 构建符合自身业务需求的 CRM、采购管理、库存管理、工单管理等内部系统，并通过统一的开发规范和治理机制支持多个应用的长期维护。
- **软件服务商与实施团队：** 基于可复用的应用底座，为不同客户构建定制化业务系统，提高项目交付效率。

### 2. DSH Go

- **GitHub:** [ccch1mneyyy/dsh-go](https://github.com/ccch1mneyyy/dsh-go)
- **Website:** https://go.dshtui.com/
- **GitHub Stars:** 33.7k

![DSH Go 在手机和平板上运行 DeepSeek Harness](https://raw.githubusercontent.com/ccch1mneyyy/dsh-go/main/docs/assets/hero-en-light.webp)

DSH Go 是一个面向 DeepSeek Harness 的第三方移动端客户端，支持在 Android 设备上直接运行 DSH 引擎，也可以连接电脑或服务器上的 DSH 环境。

它的特点在于提供两种使用方式：用户既可以将手机作为独立的 Agent 运行设备，也可以通过手机与远程开发环境进行交互。

对于已经在电脑上使用 DeepSeek Harness 的开发者，移动端客户端可以作为日常开发工作的补充，方便用户在离开电脑后继续处理 Agent 任务。

**核心功能：**

- **Android 本地运行：** 内置 Linux 运行环境，无需 Root 或额外安装 Termux，即可在 Android 设备上运行 DSH。
- **远程连接：** 支持通过 SSH 等方式连接电脑或服务器上的 DSH 环境。
- **移动端交互：** 提供适配手机和平板的操作界面，支持语音输入、图片输入及工具调用审批。

![DSH Go 在手机端对话与电脑端对话之间切换](https://raw.githubusercontent.com/ccch1mneyyy/dsh-go/main/docs/assets/f-remote-en-light.webp)

**适用场景：**

适合需要移动办公或远程管理 AI 开发任务的用户。例如，当 Agent 在服务器上执行一项耗时较长的开发任务时，开发者可以通过手机查看进度、处理审批请求或提供进一步的任务指令。

### 3. DSH Desktop

- **GitHub:** [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop)
- **Website:** https://dshdesktop.cn/
- **GitHub Stars:** 37.0k

![DSH Desktop：基于 DeepSeek Harness 的开源桌面客户端](https://raw.githubusercontent.com/anywhere-labs/dsh-desktop/master/assets/desktop-hero-en.png)

DSH Desktop 是一个面向 DeepSeek Harness 的社区开源桌面客户端，将 DSH 的运行环境、Web UI 和插件系统集成到桌面应用中。

对于不熟悉命令行工具的用户，或者希望将 DeepSeek Harness 作为日常开发工具的团队，DSH Desktop 提供了一种更接近常规桌面软件的使用体验。

用户可以通过安装桌面应用使用 DeepSeek Harness，减少手动配置运行环境和管理启动命令的工作，同时保留 DSH 的插件扩展能力。

**核心功能：**

- **集成运行环境：** 将指定版本的 DeepSeek Harness 集成到桌面应用中，简化安装和启动过程。
- **跨平台桌面支持：** 支持 Windows、macOS 和 Linux，并提供窗口管理、系统托盘和终端等桌面功能。
- **插件扩展：** 通过 DeepSeek Harness 的插件机制扩展客户端能力。

**适用场景：**

适合希望通过图形化界面使用 DeepSeek Harness 的开发者，以及需要在日常开发和办公过程中频繁与 AI Agent 交互的用户。

DSH Go 更关注移动端使用和远程交互，DSH Desktop 则主要改善桌面端的安装、运行和操作体验。

### 4. Next AI Draw.io

- **GitHub:** [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)
- **Website:** https://next-ai-drawio.jiang.jp/
- **GitHub Stars:** 37.2k

![Next AI Draw.io 官方示例图库：AWS 高可用 Web 应用架构图](https://raw.githubusercontent.com/DayuanJiang/next-ai-draw-io/main/public/gallery/aws-ha.svg)

Next AI Draw.io 是一个将大语言模型与 Draw.io 集成的开源图表工具，支持通过自然语言创建流程图、系统架构图、时序图等可视化内容。

与直接生成静态图片的 AI 绘图工具相比，Next AI Draw.io 的特点在于生成结果保留了图表的可编辑性。用户可以在 Draw.io 画布中调整节点、连接关系和布局，也可以通过自然语言继续修改已有图表。

对于需要频繁更新技术文档和业务流程图的团队，这种交互方式可以减少重复绘制的工作。

**核心功能：**

- **多模态图表生成：** 支持根据自然语言、截图、草图及代码生成结构化图表，例如将已有的系统设计草图转换为可编辑的架构图。
- **AI 辅助编辑：** 用户可以针对已有图表提出修改要求，同时保留手动编辑和历史版本恢复的能力。
- **多种集成方式：** 提供 Web 应用、桌面客户端和 MCP Server，方便开发者在不同工作环境中使用。

**适用场景：**

适合软件开发者、产品经理和技术文档编写人员。例如，开发者可以根据系统设计方案生成架构图，产品经理可以将业务需求转化为流程图，并在后续需求评审过程中持续调整。

### 5. WeKnora

- **GitHub:** [Tencent/WeKnora](https://github.com/Tencent/WeKnora)
- **GitHub Stars:** 38.4k

![WeKnora 能力概览：RAG、Agent 与 Wiki](https://raw.githubusercontent.com/Tencent/WeKnora/main/docs/images/readme/capabilities-en-light.svg)

WeKnora 是腾讯开源的 LLM 知识管理平台，专注于文档理解、语义检索和基于 RAG（Retrieval-Augmented Generation，检索增强生成）的知识问答。

它将企业积累的产品资料、技术文档、管理制度等非结构化信息组织成可检索的知识库。用户提出问题后，系统可以从知识库中查找相关信息，为大语言模型提供生成答案所需的参考内容。

WeKnora 覆盖了从文档处理、知识组织到检索和推理的多个环节，适合希望自主构建和部署 AI 知识库的团队。

**核心功能：**

- **文档理解与知识组织：** 对原始文档进行解析和处理，将分散在不同文件中的信息转化为可检索的知识资源。
- **RAG 知识检索：** 结合语义检索等技术查找与用户问题相关的内容，为模型回答问题提供知识依据。
- **Agent 推理：** 支持基于知识库开展更复杂的信息查询和分析任务，处理需要综合多份资料才能回答的问题。

![WeKnora 架构图](https://raw.githubusercontent.com/Tencent/WeKnora/main/docs/images/readme/architecture-en-light.svg)

**适用场景：**

适合企业内部知识库、智能客服和技术支持等场景。

例如，软件公司的技术支持团队可以将产品手册、常见问题和内部技术文档纳入知识库。当遇到客户咨询时，员工可以通过自然语言查询相关资料，减少在多个文档之间反复搜索的时间。

### 6. OpenViking

- **GitHub:** [volcengine/OpenViking](https://github.com/volcengine/OpenViking)
- **GitHub Stars:** 43.0k

![OpenViking Studio Filesystem：以目录树浏览记忆与资源](https://raw.githubusercontent.com/volcengine/OpenViking/main/docs/images/studio-filesystem.png)

OpenViking 是火山引擎开源的 AI Agent 上下文数据库，主要解决 Agent 在复杂任务中的上下文组织和管理问题。

在实际应用中，Agent 需要使用的上下文可能来自多个地方，包括历史对话、项目文件、外部知识资源以及 Skills。随着任务复杂度增加，如何组织这些信息、判断哪些内容与当前任务相关，会直接影响 Agent 的执行效率。

OpenViking 采用类似文件系统的结构，将不同类型的上下文资源纳入统一的管理体系，并通过分层加载机制，让 Agent 根据任务需求逐步获取所需信息。

**核心功能：**

- **文件系统式上下文管理：** 通过目录层级组织记忆、资源和 Skills，为不同类型的上下文提供统一的访问方式。
- **三级上下文加载：** 将内容划分为 L0 摘要、L1 概览和 L2 完整内容，Agent 可以先了解资源的基本信息，再根据需要获取详细内容。
- **记忆与资源检索：** 支持 Agent 查找相关历史信息及知识资源，并在持续交互中积累新的记忆。

![OpenViking README 中公布的基准测试结果（官方数据，非本文实测）](https://raw.githubusercontent.com/volcengine/OpenViking/main/docs/images/benchmark-light.svg)

分层加载是 OpenViking 比较有辨识度的设计。通过先读取摘要和概览，Agent 可以在定位相关资源之后再加载完整内容，避免每次任务都向模型提供大量无关信息。

**适用场景：**

适合开发长期运行的 AI Agent、复杂代码库助手，以及需要管理多个知识来源的 AI 应用。

例如，在一个大型软件项目中，开发 Agent 可能同时需要访问代码、开发规范、历史任务记录和技术文档。OpenViking 可以为这些资源提供统一的上下文管理方式，帮助 Agent 根据当前开发任务获取所需信息。

### 7. Hindsight

- **GitHub:** [vectorize-io/hindsight](https://github.com/vectorize-io/hindsight)
- **GitHub Stars:** 64.0k

![Hindsight 界面中的 Agent 记忆图谱](https://raw.githubusercontent.com/vectorize-io/hindsight/main/hindsight-docs/static/img/memory-graph.jpg)

Hindsight 是一个专注于 AI Agent 长期记忆的开源系统，让 Agent 能够保存历史交互中的信息，并在后续任务中检索和利用这些记忆。

对于需要持续服务同一用户或长期参与某项工作的 Agent，仅依赖当前会话的上下文存在一定局限。用户的偏好、以往的决策以及已经完成的任务，都可能成为后续工作的重要参考。

Hindsight 围绕记忆的保存、检索和推理设计了一套相对完整的机制。除了找回历史信息，Agent 还可以结合已有记忆进行分析，为当前问题形成新的判断。

**核心功能：**

- **Retain：** 从历史交互和任务执行过程中提取、保存有价值的信息，为后续任务积累记忆。
- **Recall：** 根据当前问题检索相关历史记忆，为 Agent 提供与任务有关的背景信息。
- **Reflect：** 综合已有记忆进行分析和推理，利用过去获得的信息回答更复杂的问题。

与 OpenViking 相比，Hindsight 的重点更加集中。OpenViking 管理的是 Agent 所需的各类上下文资源，而 Hindsight 更关注 Agent 如何积累、检索和利用长期记忆。

**适用场景：**

适合长期个人助手、企业 AI 助手以及需要持续交互的 AI 应用。

例如，一个面向企业客户的 AI 助手可以保存此前沟通中涉及的业务需求、客户偏好和历史问题。在后续交互中，这些记忆可以帮助 Agent 更快理解客户的需求，减少重复询问背景信息的情况。

### 8. Last30Days

- **GitHub:** [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill)
- **GitHub Stars:** 76.7k

![Last30Days 官方仓库演示](https://raw.githubusercontent.com/mvanhorn/last30days-skill/main/media/pr-assets/last30days-ad.gif)

Last30Days 是一个面向近期信息研究的开源 Agent Skill，可以围绕指定主题检索多个平台的信息，并整理为综合研究结果。

它尤其适合研究变化较快的话题，例如近期发布的 AI 工具、开发者社区正在讨论的技术问题，或者某个产品最近收到的用户反馈。

Last30Days 的特点是将社区讨论纳入研究范围。除了常规网页内容，Reddit、X、YouTube 和 Hacker News 等平台上的用户讨论和实际使用经验，也可以作为研究的信息来源。

**核心功能：**

- **多平台近期信息研究：** 围绕指定主题收集社交媒体、开发者社区及网页中的近期内容，减少在多个平台之间分别搜索的工作。
- **信息筛选与综合分析：** 结合内容的时效性和社区互动数据筛选相关信息，并将多个来源的内容整理为研究摘要。

*【配图：Last30Days 多平台近期信息汇总结果（官方英文界面截图）】*

**适用场景：**

适合市场调研、竞品分析、技术选型、用户反馈研究和 SEO 内容选题。

例如，在评估一款新发布的 AI Coding 工具时，开发团队可以通过 Last30Days 了解近期用户对其功能、稳定性和使用体验的讨论，再结合官方文档及实际测试进行判断。

部分平台的信息访问能力取决于 API、账户授权和运行环境。社区讨论的热度也不能直接作为信息准确性的依据，重要结论仍需结合原始资料核实。

### 9. Ruflo

- **GitHub:** [ruvnet/ruflo](https://github.com/ruvnet/ruflo)
- **GitHub Stars:** 82.6k

![Ruflo Agent 团队](https://raw.githubusercontent.com/ruvnet/ruflo/main/docs/assets/readme/card-swarm.svg)

Ruflo 是一个面向多 Agent 协作的开源框架，提供 Agent 编排、任务协调、记忆管理和自动化工作流等能力。

对于涉及多个开发环节的复杂任务，可以为不同 Agent 分配相对明确的职责。例如，由一个 Agent 分析需求和设计架构，另一个 Agent 负责代码实现，再由专门的 Agent 进行测试或代码审查。

Ruflo 提供组织这些 Agent 协同工作的机制，让开发者能够围绕整体任务管理多个 Agent 的分工和执行过程。

**核心功能：**

- **专业化 Agent：** 提供面向编码、测试、架构设计、安全检查和文档编写等不同任务的 Agent。
- **多 Agent 编排：** 支持不同组织结构下的任务分配与协作，协调多个 Agent 共同完成复杂任务。
- **记忆与任务管理：** 管理任务执行状态，并利用历史任务信息为后续工作提供参考。

![Ruflo 控制台：示例项目中的概览、Swarm 视图与任务](https://raw.githubusercontent.com/ruvnet/ruflo/main/docs/assets/ruflo-console-tour.gif)

**适用场景：**

适合希望在软件开发过程中引入多个专业 Agent 的技术团队。

例如，在开发一个新的业务模块时，团队可以将架构设计、代码实现和测试交给不同的 Agent，再由开发人员对关键技术方案和代码变更进行评审。相比将全部工作交给单个 Agent，多 Agent 协作提供了更明确的任务分工，但也需要团队关注任务之间的依赖关系与协调成本。

### 10. Archify

- **GitHub:** [tt-a1i/archify](https://github.com/tt-a1i/archify)
- **Website:** https://archify.si/
- **GitHub Stars:** 101.2k

![Archify 交互式图表](https://raw.githubusercontent.com/tt-a1i/archify/main/docs/assets/archify-readme-hero.png)

Archify 是一个面向 AI Agent 的可视化 Skill，可以将项目方案、代码库和技术概念转化为可交互的图表或 HTML 页面。

在维护大型软件项目时，开发者经常需要理解模块之间的依赖关系、数据流向以及某次代码变更可能产生的影响。仅凭代码和静态技术文档，有时很难快速建立对整个系统的认识。

Archify 将软件架构分析与可视化结合起来，帮助开发者从更直观的角度理解代码库。除了生成架构图，它还可以辅助发现模块耦合、循环依赖等潜在的架构问题。

**核心功能：**

- **代码库可视化：** 根据实际代码展示系统结构、模块关系和数据流，帮助开发者理解不同组件之间的联系。
- **架构诊断：** 分析模块依赖和耦合情况，辅助识别循环依赖及复杂度较高的代码区域。
- **PR 可视化：** 将代码变更及其可能影响的模块以图表形式呈现，为代码审查提供参考。

![Archify Code Analysis Atlas 视图：分析结果与模块耦合](https://raw.githubusercontent.com/tt-a1i/archify/main/docs/assets/code-analysis-views/atlas.png)

**适用场景：**

适合需要维护复杂代码库的软件开发团队和架构师。

例如，在新成员接手一个大型项目时，可以借助可视化架构图理解主要模块之间的关系；在进行代码审查时，也可以通过 PR 可视化了解本次修改可能影响的系统组件。

如果你的主要需求是创建和编辑流程图，Next AI Draw.io 提供了较为灵活的图表编辑体验；如果更关注代码库理解、架构诊断和代码变更分析，Archify 则提供了更有针对性的功能。

### 11. Open Design

- **GitHub:** [nexu-io/open-design](https://github.com/nexu-io/open-design)
- **Website:** https://open-design.ai/
- **GitHub Stars:** 110.0k

![Open Design 首页工作空间](https://raw.githubusercontent.com/nexu-io/open-design/main/docs/screenshots/product-tour/home-workspace-2026-09-30-220844.png)

Open Design 是一个采用 Local-first（本地优先）设计的开源 AI 设计平台，支持用户与 AI Agent 共同完成网页、应用界面、产品原型和演示文稿等设计任务。

用户可以通过自然语言描述产品需求，在可视化工作空间中查看生成结果，并根据实际需求进一步调整设计方案。

Open Design 还支持通过 `DESIGN.md` 管理设计规范，为 Agent 提供关于色彩、字体和设计风格等方面的参考。这对于需要持续设计多个页面或维护已有产品界面的团队尤其有价值，可以减少不同设计任务之间的风格差异。

**核心功能：**

- **AI 原型设计：** 根据需求生成网页、移动应用、桌面应用及 Dashboard 等设计内容，支持产品创意的快速验证。
- **设计规范管理：** 通过 `DESIGN.md` 为 Agent 提供统一的设计指导，使生成内容更符合已有产品的设计风格。
- **可编辑设计成果：** 支持对生成的原型和页面进行进一步修改，并在设计过程中持续调整内容和交互方案。

![Open Design Studio 中的产品原型](https://raw.githubusercontent.com/nexu-io/open-design/main/docs/screenshots/product-tour/studio-prototype-2026.webp)

**适用场景：**

适合产品经理、设计师以及需要快速验证产品方案的开发团队。

例如，在正式开发一个新的企业管理系统之前，产品经理可以先使用 Open Design 生成包含数据列表、详情页面和统计看板的产品原型，与业务人员确认页面布局和交互需求，再进入后续开发阶段。

### 12. REA

- **GitHub:** [morluto/rea](https://github.com/morluto/rea)
- **Website:** https://rea.tools/
- **GitHub Stars:** 482k

![REA 在 Hopper 中启动分析桥接，检查原生二进制程序](https://raw.githubusercontent.com/morluto/rea/main/docs/assets/rea-hopper-analysis.png)

REA（Reverse Engineer Anything）是一个面向 AI Agent 的开源逆向工程工具，通过 MCP（Model Context Protocol，模型上下文协议）为 Agent 提供程序分析能力。

逆向工程通常涉及对编译后程序、运行行为和内部结构的分析，研究人员需要结合多种专业工具获取信息，并根据分析结果理解软件的实现方式。

REA 将相关分析能力封装为 Agent 可以调用的工具接口，让 AI Agent 能够参与程序分析、信息整理和研究结果解读等工作。

它的价值在于为专业逆向工程工具与 AI Agent 提供集成方式，帮助研究人员减少部分重复性分析工作。具体分析结论仍需要结合专业知识和原始证据进行验证。

**核心功能：**

- **二进制分析：** 辅助研究人员理解编译后程序的内部结构及相关代码信息。
- **运行时分析：** 获取程序运行过程中的行为信息，为理解软件功能和执行逻辑提供参考。
- **MCP 集成：** 将相关分析工具提供给支持 MCP 的 AI Agent，方便在研究过程中调用和组织这些能力。

![REA 调查流程：Agent 提问，REA 检查与追踪，Agent 阅读证据](https://raw.githubusercontent.com/morluto/rea/main/website/public/assets/figures/rea-investigation-flow.svg)

**适用场景：**

适合软件安全研究人员、逆向工程师以及需要分析自有软件或遗留系统的技术团队。

例如，当企业维护一个缺少完整技术文档的旧系统时，可以在获得授权的前提下，利用相关分析工具辅助理解程序行为，为系统维护和后续技术改造提供参考。

## 4. 总结

随着 AI Agent 的能力不断增强，开放的架构、丰富的工具生态以及开发者之间的协作，也将成为推动 AI 应用发展的重要力量。开发者可以根据自身需求组合不同的工具，逐步形成适合自己或团队的 AI 开发工作流。

对于个人开发者和企业团队而言，真正值得关注的是如何利用这些开源工具解决实际问题、降低开发成本，并创造能够长期使用和持续改进的应用。

如果你正在探索 AI 开发的更多可能性，不妨持续关注 [GitHub dsh-plugin Topic](https://github.com/topics/dsh-plugin?o=desc&s=stars)，发现更多有价值的开源项目。

**希望这篇文章对你有帮助，也欢迎分享给正在关注 AI Agent 和开源开发工具的朋友。**

## 拓展阅读

- [GitHub 上 Stars 最多的 6 个开源 AI 工具：让 AI Agent 更强大](https://www.nocobase.com/zh-CN/blog/6-github-top-open-source-ai-tools-for-ai-agents)
- [企业内部工具必备：8 大开源 AI Agent 平台对比](https://www.nocobase.com/zh-CN/blog/8-open-source-ai-agent-platforms-for-internal-tools)
- [GitHub Star 数量前 5 的开源 AI 内部工具](https://www.nocobase.com/zh-CN/blog/top-5-open-source-ai-internal-tools-on-github)
- [6 个适合搭配 WorkBuddy 使用的开源工具](https://www.nocobase.com/zh-CN/blog/workbuddy-open-source-tools)
- [开发者收藏！10 个减少重复 CRUD 的开源工具](https://www.nocobase.com/zh-CN/blog/10-open-source-tools-developers-use-to-reduce-repetitive-crud)
