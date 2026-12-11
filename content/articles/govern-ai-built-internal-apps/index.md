## TL;DR

To keep internal enterprise systems built with Claude Code or Codex running reliably over the long term, teams need three mechanisms:

1. **A shared application foundation:** Reuse common capabilities such as authentication, role-based permissions, approval workflows, and operation logs so Coding Agents can focus on developing and improving business features.
2. **Unified business permissions:** Manage data access permissions and approval rules centrally, ensuring that employees and business Agents perform operations only within their authorized scope.
3. **A unified development and release process:** Manage ongoing application changes through isolated workspaces, project development rules, code review, human acceptance, and pre-release backups.

NocoBase provides a shared application foundation with more than 30 built-in capabilities, including permissions, authentication, workflows, and approvals. Teams can use Coding Agents such as Claude Code and Codex to build business applications using a consistent project structure, development rules, and Skills, reducing the complexity of development and long-term maintenance.

NocoBase currently maintains two generations in parallel: NocoBase 2 is an AI-powered no-code development platform for building business systems through visual configuration; NocoBase 3 is an open-source application foundation designed for AI development, allowing Coding Agents to write business application source code directly.

![01-nocobase-core-studio-overview-bgsvov.png](https://static-docs.nocobase.com/01-nocobase-core-studio-overview-bgsvov.png)

---

💬 Hi there! You are reading the NocoBase blog. NocoBase is an open-source platform for enterprise application development that lets AI take part in building and continuously improving business systems. Come and find us on [GitHub](https://github.com/nocobase/nocobase).

---

## Why Do AI-Built Internal Systems Become Difficult to Control as They Evolve?

In Reddit's r/CRM community, a user with nearly 15 years of experience in the CRM industry started a discussion: [How are teams building CRMs with vibe coding managing data security?](https://www.reddit.com/r/CRM/comments/1ygjils/those_vibe_coding_crms_how_are_you_managing/)

![02-reddit-crm-security-discussion-i5ksg7.png](https://static-docs.nocobase.com/02-reddit-crm-security-discussion-i5ksg7.png)

The user frequently uses vibe coding themselves, but has found that many companies eventually abandon their custom-built CRM systems in favor of mature commercial products because of maintenance costs, resource requirements, security, and extensibility concerns.

Developers in the comments also pointed out that having AI write authentication, role-based permissions, and API endpoints from scratch could introduce unauthorized access and data permission vulnerabilities. Others suggested regular third-party security audits and penetration testing.

![03-reddit-crm-security-comments-z07ryo.png](https://static-docs.nocobase.com/03-reddit-crm-security-comments-z07ryo.png)

With Claude Code or Codex, teams can build internal applications quickly. But as features accumulate and more developers and Agents participate, the original architecture and development standards may not be consistently followed. Without a shared foundation and development process, differences in permission management, data structures, and operations across applications can grow over time.

In practice, teams often encounter four problems:

1. **Repeated development of foundational features:** Each internal tool built with Claude Code or Codex may require authentication, role-based permissions, and approval workflows to be implemented again. As the number of applications grows, maintaining consistent security standards becomes difficult.
2. **Changes that are difficult to trace:** When a business rule fails, teams may struggle to identify which code change modified a database constraint, affected an approval workflow, or altered an underlying interface.
3. **Data migration risks:** Adding fields, changing data models, or modifying workflows in a system with existing business data is much more complicated than creating a new application. Agent-generated code may introduce destructive schema changes or fail to preserve compatibility with historical data.
4. **Inconsistent deployment and operations:** Applications may use different deployment methods, environment configurations, and backup strategies. Some may lack effective backups altogether, increasing the cost of upgrades, troubleshooting, and rollbacks.

Vibe coding helps teams quickly validate business requirements and build prototypes. But when applications begin handling real business data and daily work, teams need to consider who can access data, how existing features can be changed, and how to recover when something goes wrong. Appropriate governance mechanisms need to be established from the beginning.

Recommended reading: [Building Internal Tools with Codex: 6 Open-Source Projects for Developers](https://www.nocobase.com/blog/building-internal-tools-with-codex/)

## How Can Teams Keep Internal Systems Built by Coding Agents Maintainable?

Common capabilities such as authentication, role-based access control (RBAC), approval engines, and operation logs should not be rebuilt by Coding Agents for every project. Teams can provide these capabilities through a shared foundation and establish consistent deployment, backup, and recovery mechanisms, leaving Coding Agents to focus on business features such as data models, page views, business rules, and external integrations.

To keep AI-built internal systems maintainable over the long term, teams can follow six principles:

1. **Use a shared application foundation:** Reuse authentication, role-based permissions, operation logs, and other foundational capabilities to reduce duplicated development and establish consistent security standards across internal applications.
2. **Give Agents isolated workspaces:** Let different Agents develop and test in isolated environments, limit direct access to production data, and reduce code conflicts during parallel development.
3. **Standardize project development rules:** Use version-controlled rule files such as `AGENTS.md` or `CLAUDE.md` to define coding standards, permitted changes, and testing requirements so different Agents follow the same development standards.
4. **Cross-review critical changes:** Use different AI models for development and code review, focusing on business logic, permission vulnerabilities, and edge cases to support human review.
5. **Require human acceptance before release:** Agents prepare development plans and write code. Business or technical owners verify functionality and workflows in a preview environment and approve deployment only after confirming that requirements are met.
6. **Establish pre-release backups:** Include automated database and system configuration backups in the release process, and establish tested rollback and data recovery mechanisms to reduce the risk of failed updates.

## How to Configure Role-Based Permissions and Approval Workflows for Applications Built with Claude Code

When building internal enterprise systems with Claude Code, avoid repeatedly writing permission checks such as `if (user.role === 'manager')` across different frontend and backend files. As business rules grow, scattered permission checks increase maintenance costs.

For example, a company might require CRM quotations with discounts exceeding 15% to be approved by a regional director before being sent to customers, with a record of every discount change. Relying solely on frontend buttons and approval statuses may not effectively prevent users or business Agents from modifying data through APIs.

A better approach is to use NocoBase 3 Core as the application foundation, reusing its existing role-based permissions, workflows, and approval capabilities so Coding Agents can focus on implementing specific business rules:

1. **Data access and operation permissions:** Centrally configure which roles can view, create, and edit quotations, restrict modification of the `approved_discount` field, and enforce permission checks on the server side.

   ![04-nocobase-core-role-permissions-pncblo.png](https://static-docs.nocobase.com/04-nocobase-core-role-permissions-pncblo.png)

   *Figure: Role and data access permission settings in NocoBase 3 Core*
2. **A unified approval workflow:** When a quotation discount exceeds 15%, automatically trigger an approval workflow and send the approval task to the regional director's to-do list. Allow the quotation to be sent only after approval, and retain discount change records and approval records.
3. **Business Agent permission management:** When a company introduces a business Agent to help salespeople draft quotations, the Agent reads and modifies business data within its authorized scope and follows the system's permission and approval rules.

Recommended reading: [How to Build a Production-Ready CRM with AI and NocoBase](https://www.nocobase.com/blog/build-production-ready-crm-with-ai-and-nocobase/)

## A Seven-Step Release Process for AI-Built Applications

Adding approval rules, adjusting data models, or changing workflows can affect a running system. Changes involving existing business data in particular need testing, review, and human acceptance before release.

Using a change to CRM quotation approval rules as an example, a complete application change can be divided into seven steps:

1. **Define requirements:** A business or IT owner defines the objective and business requirements, such as requiring regional director approval when a CRM quotation discount exceeds 15%.
2. **Approve the plan:** A Coding Agent prepares a development plan identifying the affected data models, pages, business rules, and workflows. Development begins after human confirmation.
3. **Develop and test:** The Coding Agent implements the changes in an isolated workspace and verifies features and business workflows using test data.
4. **Review changes:** Use automated tests, project rule checks, and code review to verify permission controls, data migrations, business logic, and compatibility with the foundation version.
5. **Human acceptance:** A business or technical owner verifies the actual functionality in a preview or test environment and approves release after confirming that business requirements are met.

   ![05-nocobase-studio-human-acceptance-kssob1.png](https://static-docs.nocobase.com/05-nocobase-studio-human-acceptance-kssob1.png)

   *Figure: Development collaboration and human acceptance in NocoBase Studio*
6. **Pre-release backup:** Automatically back up the database and necessary system configurations before updating production, according to the predefined backup policy.
7. **Controlled release:** Deploy approved changes to production, retain version, approval, and deployment records, and provide tested rollback and data recovery procedures.

## Comparing Four Approaches to AI Application Development

The right development approach depends on business complexity, technical team capabilities, long-term maintenance costs, and requirements for permissions, auditing, and private deployment. Here is a comparison of four common approaches:


| Development approach                                                                           | Main advantages                                                                                                                                                    | Additional considerations                                                                                                                     | Long-term maintenance                                                                                                      |
| ---------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Direct use of Coding Agents (e.g., Claude Code, Codex, Cursor)                                 | Fast development, freedom to choose the technology stack, source-level customization                                                                               | Build or integrate authentication, role-based permissions, approval workflows, and operation logs; establish testing, deployment, and backups | Internal engineering teams handle development, deployment, and ongoing maintenance                                         |
| AI application generators                                                                      | Quickly generate applications from natural language; suitable for prototyping and relatively independent business scenarios                                        | Support for complex business logic, data permissions, private deployment, and source code management varies by platform                       | Teams improve business features; infrastructure maintenance depends on the platform and deployment method                  |
| Internal tool platforms (e.g., Retool, NocoBase 2, ToolJet, Windmill, Superblocks, Power Apps) | Prebuilt UI components, data source connectors, and permission management reduce foundational development work                                                     | Complex requirements may require additional development; consider extensibility, licensing, and long-term costs                               | Shared maintenance by platform administrators, IT teams, and application developers                                        |
| Coding Agents + shared foundation (e.g., Claude Code or Codex + NocoBase 3)                    | Reuse authentication, role-based permissions, approval workflows, and other common capabilities while supporting AI coding and source-level business customization | Define business requirements and development standards; establish code review, testing, and release management                                | IT teams and business owners jointly maintain applications through unified development collaboration and release processes |

Combining Coding Agents with a shared foundation is an AI development approach based on a consistent application architecture. The foundation provides common capabilities such as authentication, role-based permissions, and workflows. Coding Agents develop and maintain specific business features, while teams manage application changes through shared development standards, code review, and release processes.

Recommended reading: [From AI Coding to Application Governance: How Can Enterprises Manage a Growing Number of Internal Apps?](https://www.nocobase.com/zh-CN/blog/from-ai-coding-to-application-governance/)

## Develop and Govern AI-Built Enterprise Applications with NocoBase

NocoBase is an open-source application foundation designed for AI development. Its latest generation, NocoBase 3, provides more than 30 foundational capabilities, including authentication, role-based permissions, workflows, approvals, file storage, and AI integration. Teams can use Coding Agents such as Claude Code, Codex, and OpenCode to develop enterprise business systems.

Using a consistent project structure, development rules, and Skills, Coding Agents can implement business features directly in the application source code without repeatedly developing and validating existing foundational capabilities. Even when developers, AI models, or development sessions change, teams can continue improving applications according to the same architectural standards.

![07-nocobase-core-plugins-0kiit9.png](https://static-docs.nocobase.com/07-nocobase-core-plugins-0kiit9.png)

Unlike NocoBase 2, the earlier AI-powered no-code platform based on visual configuration, NocoBase 3 allows Coding Agents to write business application source code directly, and applications run independently after release. Both generations remain under active maintenance.

For development projects involving multiple people and Agents, teams can also use Studio, a separate development collaboration tool, to manage development tasks, isolated workspaces, code review, application previews, human acceptance, and version releases through a unified development, review, and release process.

![08-nocobase-studio-agents-9qyqrh.png](https://static-docs.nocobase.com/08-nocobase-studio-agents-9qyqrh.png)

NocoBase supports self-hosting, allowing companies to deploy business applications themselves and manage application source code, business data, and runtime environments. When integrating external AI models or third-party services, companies still need to configure data access permissions and data transfer scopes according to their business requirements.

For advanced approvals, audit logs, and release management features available in different editions, see the [NocoBase pricing page](https://www.nocobase.com/pricing).

### Getting Started with NocoBase 3

If you already use Claude Code, Codex, or Cursor, install the NocoBase 3 application creation Skill and let your Coding Agent create and start an application locally.

With Node.js 24 or later and pnpm 11 installed, run the following command (Windows users need to use WSL):

```bash
npx skills@latest add nocobase/skills-v3 --skill nocobase-create-app -g
```

Once installed, reopen your Coding Agent and enter the following prompt:

```text
Create a NocoBase 3 application using SQLite in the my-app directory. Start it and tell me the access URL and login credentials.
```

After creating the application, you can continue using the Coding Agent to develop data models, pages, and business workflows while reusing Core's foundational capabilities, including authentication and role-based permissions. For further installation and development instructions, see the [NocoBase 3 Quickstart guide](https://docs.nocobase.com/core/quickstart/).

When an application requires collaborative development or ongoing iteration, use Studio to manage development tasks, code review, human acceptance, and version releases.

For instructions on configuring these capabilities, see [Build Reliable Enterprise Apps with NocoBase 3](https://docs.nocobase.com/guides/build-reliable-enterprise-apps/).

If you found this article helpful, feel free to share it with colleagues or teams using AI coding to build internal enterprise systems.


**Further Reading**

* [Twenty vs. NocoCRM: Open-Source AI CRM Comparison ](https://www.nocobase.com/blog/twenty-vs-nococrm/)
* [7 Open-Source and Self-Hosted AI Platforms for Secure Business AI](https://www.nocobase.com/blog/secure-ai-platforms-for-business/)
* [24 Open Source AI Platforms for Individuals and Teams](https://www.nocobase.com/blog/open-source-ai-platforms-individuals-teams/)
* [10 Open-Source Enterprise AI Platforms You Can Self-Host](https://www.nocobase.com/blog/open-source-enterprise-ai-platforms-github/)
* [From AI Coding to Application Governance: Managing Internal Apps at Scale](https://www.nocobase.com/blog/from-ai-coding-to-application-governance/)
* [How to Start Using AI Without Replacing Existing Business Systems](https://www.nocobase.com/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [How to Build a Real-World Business System with AI and NocoBase: A Car Rental Management Example](https://www.nocobase.com/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [10 Open-Source AI Agent Platforms for Business: From Automation to Internal Apps](https://www.nocobase.com/blog/open-source-ai-agent-platforms-for-business/)
* [How to Build a Production-Ready Ticketing System with AI](https://www.nocobase.com/blog/build-production-ready-ticketing-system-with-ai/)
