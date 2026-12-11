很多人认识的 NocoBase，是一个开源的无代码、低代码平台：在界面里建数据表、配页面、配权限和工作流，就能搭起一套业务系统。

现在，NocoBase 已经升级到 NocoBase 3，成为一个**面向 AI 开发的开源应用底座**。开发业务系统的方式也随之改变：不再由人在界面上逐项配置，而是由 Claude Code、Codex 等编码工具直接编写业务代码，NocoBase 提供现成的基础能力和统一的架构。

今天用这篇文章，带大家认识全新的 NocoBase 3，也聊聊你为什么需要它。

## NocoBase 3 是什么

NocoBase 3 是全新一代的 NocoBase，一个面向 AI 开发的开源应用底座。

![nocobase-3-home](https://static-docs.nocobase.com/01-%E9%A6%96%E9%A1%B5-devfgq.png)

*新建的 NocoBase 3 应用首页：用平常的话说出需求，交给编码工具来开发*

### 和以前有什么不同


|            | NocoBase 2                               | NocoBase 3                                |
| ---------- | ---------------------------------------- | ----------------------------------------- |
| 怎么开发   | 人在界面上配置数据表、页面、权限和工作流 | 编码工具（Agent）直接编写业务代码         |
| 基础能力   | 平台内置                                 | 底座现成提供，Agent 直接复用              |
| 能做多复杂 | 受预设组件和配置方式限制                 | 产出标准源码，复杂业务也能完整实现        |
| 代码在哪里 | 配置保存在平台里                         | 源码在企业自己的 Git 仓库，发布后独立运行 |

### 为什么你需要它

如果你已经在用 AI 写代码，可能已经发现：它写得很快，但要用它做一套可靠的业务系统，并不简单。

权限、审批、工作流引擎这类底层模块复杂度高、边界情况多，一旦出错就会直接影响业务。如果每个项目都让 AI 从零生成，很难逐一验证。另外，换一个人、换一个模型，甚至换一次会话，AI 写出来的结构都可能不一样，系统会越改越难维护。

现在你可以把这些交给底座：基础能力由 NocoBase 提供，并持续维护和升级；Agent 只写企业自己的业务部分，并且按同一套规范来写。

想进一步了解 NocoBase 和其他做法的区别，可以看这支视频，以及两篇文档：





🎬 视频：[无代码、低代码、Vibe Coding 和 NocoBase 3 有什么区别？](https://www.bilibili.com/video/BV19qCqz9EtK/?spm_id_from=888.80997.embed_other.whitelist&bvid=BV19qCqz9EtK)

* [NocoBase 和低代码平台有什么区别？](https://docs.nocobase.com/zh-CN/faq/low-code/)
* [NocoBase 和 Vibe Coding 有什么区别？](https://docs.nocobase.com/zh-CN/faq/vibe-coding/)

## NocoBase 3 能做什么

### 30 多项现成的基础能力

新建一个 NocoBase 应用，下面这些能力就已经就绪：

![nocobase-3-built-in-capabilities](https://static-docs.nocobase.com/02-%E5%86%85%E7%BD%AE%E8%83%BD%E5%8A%9B-w55i2b.png)

* **用户与权限**：账号密码登录、企业 SSO、双因素认证，用户管理，页面、操作和数据范围的权限，API Key
* **数据与文件**：数据表和迁移，支持 SQLite、PostgreSQL、MySQL、SQL Server、Oracle 等数据库；文件上传、存储和预览；按 Office 模板打印合同、报价单
* **流程与审批**：记录的状态和流转、流程管理、定时任务、审批、个人待办
* **消息通知**：站内信、邮件，飞书和钉钉群机器人，浏览器推送，关联个人邮箱收发邮件
* **AI 与 Agent**：模型接入、业务 Agent、AI 知识库
* **界面与运维**：页面框架和组件库，多语言和主题，命令行部署、升级与回滚

这些模块不必每个项目都由 AI 从零开发和验证。Agent 只写业务部分，测试和安全审查也可以集中在新写的代码上。

![nocobase-3-roles-and-permissions](https://static-docs.nocobase.com/03-%E8%A7%92%E8%89%B2%E4%B8%8E%E6%9D%83%E9%99%90-7a0kbf.png)

*用户、角色与权限、身份认证、流程、通知、AI 等系统设置，新建应用就有*

### 统一的项目结构和开发规范

新建的应用自带固定的目录，页面、接口、数据迁移和测试各有位置。应用里还有一份开发规则（AGENTS.md），以及随底座一起发布的开发技能。

Claude Code、Codex、OpenCode 开工前，都会先读同一套规范。所以不同的人、不同的模型写出来的，都是同一种结构，系统可以长期稳定地迭代。

详见文档：[项目结构](https://docs.nocobase.com/zh-CN/core/developing-apps/project-structure/)

### 业务系统自带 AI

用 NocoBase 开发的业务系统，内置模型接入、业务 Agent 和 AI 知识库。

业务 Agent 可以直接入驻系统，按负责人的权限处理日常工作，比如汇总业务数据、对照公司制度做检查、起草处理方案。遇到关键操作，它会附上依据交给人确认，全程有记录。模型可以用云端大模型，也可以用企业本地部署的模型。

详见文档：[Agent](https://docs.nocobase.com/zh-CN/core/using-plugins/agents-and-knowledge/agents/)

### 能做哪些系统

NocoBase 是为企业应用设计的。用户和权限、登录认证、审批、消息通知、文件和打印，这些都是企业开发内部系统时绕不开的功能，在 NocoBase 里已经现成可用。

所以常见的企业系统，比如 CRM、进销存、IT 资产管理、客户支持和工单、采购、报价、合同管理、项目管理、人事行政，都很适合用 NocoBase 来开发。但也不限于这些：企业自己独有的业务流程，同样可以让编码工具在 NocoBase 上开发出来。

全球新能源企业阳光电源，用 AI 和 NocoBase 搭建了一套贴合自己流程的报价系统。大约两周，报价模块就投入使用；方案定下来以后，几分钟就能出一份报价。

🎬 视频：[在大型集团企业里，AI 怎么真正落地？](https://www.bilibili.com/video/BV13xkCzYEwj/?spm_id_from=888.80997.embed_other.whitelist&bvid=BV13xkCzYEwj)

🔎 查看更多：[新能源行业龙头，如何把 AI 用进自己的业务？](https://www.nocobase.com/zh-CN/customers/sungrow/)

NocoBase 还提供一系列开源业务应用，装上即可使用，也可以用编码工具按自己的业务继续定制。

👉 [查看全部开源应用](https://www.nocobase.com/zh-CN/solutions/)

## NocoBase 2 用户看这里

**NocoBase 2 会继续维护和更新。**

NocoBase 2 是 AI + 无代码开发平台，和 NocoBase 3 并行维护。已经运行在 NocoBase 2 上的系统，可以放心继续使用。

**两者不能直接升级。**

两代产品的开发方式和应用结构不同，不能通过更换版本号或镜像升级。如果要用 NocoBase 3 做新系统，需要按业务需求重新开发，再导入数据。

**用 NocoBase 3 不需要先安装 NocoBase 2。**

NocoBase 3 可以独立开发、部署和运行。已有的 NocoBase 2 系统，可以通过 API 和新应用集成。

详见文档：[NocoBase 2 与 NocoBase 3](https://docs.nocobase.com/zh-CN/faq/from-v2/)

NocoBase 2 官网：[nocode.nocobase.com](https://nocode.nocobase.com/)

## 写在最后

如果你正在用 AI 开发业务系统，不妨试试把 NocoBase 作为底座：

* **更可靠**：权限、审批、流程这些底层模块现成可用，并由 NocoBase 持续维护，不用每个项目都让 AI 从零写。
* **更快**：AI 只写业务部分，新系统能更快用起来，测试和审查也只需要盯新写的代码。
* **好维护**：统一的项目结构和开发规范，换人、换模型，也能在同一套结构上接着改。
* **自己掌握**：开源，可以私有部署，源码在你自己的仓库里，模型和编码工具自己选。
* **业务里直接用 AI**：系统自带业务 Agent 和知识库，开发出来就能让 AI 参与日常工作。

## 相关链接

官网：[https://www.nocobase.com/zh-CN/](https://www.nocobase.com/zh-CN/)

文档：[https://docs.nocobase.com/zh-CN/](https://docs.nocobase.com/zh-CN/)

快速开始：[https://docs.nocobase.com/zh-CN/core/quickstart/](https://docs.nocobase.com/zh-CN/core/quickstart/)

常见问题：[https://docs.nocobase.com/zh-CN/faq/](https://docs.nocobase.com/zh-CN/faq/)

开源应用：[https://www.nocobase.com/zh-CN/solutions/](https://www.nocobase.com/zh-CN/solutions/)

版本与价格：[https://www.nocobase.com/zh-CN/pricing/](https://www.nocobase.com/zh-CN/pricing/)

Github：[https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)

交流：[https://forum.nocobase.com/](https://forum.nocobase.com/)

NocoBase 2：[https://nocode.nocobase.com/](https://nocode.nocobase.com/)
