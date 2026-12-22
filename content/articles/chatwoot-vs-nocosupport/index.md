If you're looking for an open-source customer support system you can host yourself, Chatwoot and NocoSupport are both worth exploring.

Both support multiple channels, including email and WhatsApp, and offer AI assistance. They differ in how teams communicate with customers, follow up on issues, and collaborate internally.

- **[Chatwoot](https://www.chatwoot.com/)** is an open-source multichannel support platform and an alternative to commercial tools like Intercom. It centers on **real-time conversations**, bringing messages from website live chat, email, WhatsApp, and social media into one inbox.
- **[NocoSupport](https://www.nocobase.com/solution-support/)** is an open-source support ticketing system built on [NocoBase](https://www.nocobase.com/). Currently in beta, it primarily serves B2B support teams. It centers on **tickets**, manages SLAs based on the services customers purchase, and supports internal approvals, collaboration on engineering tasks, and AI agents.

You can host either product on your own servers for free, but the free editions differ considerably in what they include.

---

💬 Hi there! You are reading the NocoBase blog. NocoBase is an open-source platform for enterprise application development that lets AI take part in building and continuously improving business systems. Come and find us on [GitHub](https://github.com/nocobase/nocobase).

---

Chatwoot Community Edition includes a multichannel inbox. Captain AI, SLAs, and SAML SSO require a paid subscription. NocoSupport offers ticket management, SLAs, and AI agents for free, but currently lacks a website live chat widget like Chatwoot's.

## Chatwoot vs NocoSupport at a Glance


| Feature                   | Chatwoot                                                                  | NocoSupport                                                                                 |
| ------------------------- | ------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Product type              | Open-source multichannel support platform                                 | Open-source B2B support ticketing system                                                    |
| Primary unit of work      | Customer conversations                                                    | Support tickets                                                                             |
| Website live chat         | Supported                                                                 | No built-in widget yet                                                                      |
| Channels                  | Email, WhatsApp, Facebook, Instagram, Telegram, SMS, and more             | Email, WhatsApp, Slack, Microsoft Teams, Discord, Feishu, WeChat Customer Service, and more |
| Customer records          | Contacts, customer attributes, conversation history                       | Companies, contacts, services purchased, coverage dates                                     |
| Customer self-service     | Help center, knowledge base                                               | Customer ticket portal, help center, knowledge base                                         |
| Team collaboration        | Conversation assignment, team management, internal notes                  | Ticket assignment, internal notes, linked tasks, internal approvals                         |
| SLA management            | Automation rules apply SLA policies in the self-hosted Enterprise Edition | Deadlines depend on services purchased and ticket priority                                  |
| Engineering collaboration | Create or link issues through integrations such as Linear                 | Built-in task management with GitHub, Jira, and Linear integrations                         |
| AI features               | Captain AI Assistant, Copilot, and more                                   | Ticket triage, investigation, reply drafting, automatic replies, translation, and more      |
| AI requirements           | Paid self-hosted plans with a model provider configured                   | Free agent features with a model you connect yourself                                       |
| Deployment                | Cloud SaaS, self-hosted                                                   | Self-hosted                                                                                 |
| License                   | MIT and proprietary enterprise licenses                                   | NocoBase License                                                                            |
| GitHub                    | Chatwoot                                                                  | NocoSupport                                                                                 |

## Customer Communication and Ticket Management

### Chatwoot

Chatwoot brings customer messages from different channels into a single inbox.

For example, customers of a cross-border retailer might ask about product specifications via live chat, promotions on Instagram, or order status on WhatsApp.

With Chatwoot, support agents can handle these inquiries, review past conversations, assign conversations to other teams, and exchange internal notes with colleagues without switching between social media and messaging apps.

![1-1-chatwoot-conversation-inbox-pede25.png](https://static-docs.nocobase.com/1-1-chatwoot-conversation-inbox-pede25.png)

Teams can also set automation rules to assign conversations or add tags based on the message source, customer attributes, and other criteria.

![1-2-chatwoot-team-routing-sekyy1.png](https://static-docs.nocobase.com/1-2-chatwoot-team-routing-sekyy1.png)

### NocoSupport

NocoSupport is designed primarily for teams providing technical support and after-sales service to businesses.

Issues submitted by email, through the ticket portal, or via messaging apps appear in a single ticket list. Agents work on each issue in its ticket and reply through the channel the customer originally used.

Suppose a software company's customer reports that some employees can't log in after an upgrade. Support staff may first need to check the product version, the customer's service plan, and any similar incidents in the past before investigating with engineering.

In NocoSupport, the same ticket can hold customer correspondence, internal notes, tasks, approval records, and the AI agent's findings.

![1-3-nocosupport-ticket-workspace-oju274.png](https://static-docs.nocobase.com/1-3-nocosupport-ticket-workspace-oju274.png)

Customers can also sign in to the ticket portal to review their requests, add information, and track progress.

![1-4-nocosupport-customer-portal-iyh9pj.png](https://static-docs.nocobase.com/1-4-nocosupport-customer-portal-iyh9pj.png)

## SLAs and Cross-Team Collaboration

B2B support teams often serve customers on different plans, each with its own response and resolution targets.

A software company might offer standard and premium support. Standard customers get technical support during business hours, while premium customers get 24/7 coverage and faster responses.

Both products support service level agreement (SLA) management, but they differ in how teams configure and apply SLAs.

### SLA Management

**Chatwoot**

Chatwoot supports three SLA metrics: first response time (FRT), next response time (NRT), and resolution time (RT). Administrators can create multiple SLA policies and use automation rules to apply them to matching conversations.

![2-1-chatwoot-sla-policy-zijbti.png](https://static-docs.nocobase.com/2-1-chatwoot-sla-policy-zijbti.png)

For example, assigning a conversation to a particular technical support team can trigger the appropriate SLA policy. Agents can see how much time remains, and managers can track compliance in SLA reports.

![2-2-chatwoot-sla-report-6hq2ap.png](https://static-docs.nocobase.com/2-2-chatwoot-sla-report-6hq2ap.png)

According to [Chatwoot's SLA documentation](https://app.chatwoot.com/hc/user-guide/articles/1713167310-service-level-agreemtns), you can't edit an SLA policy directly after creating it or remove it from a conversation once applied.

For self-hosted Chatwoot, SLA policies require Enterprise Edition.

**NocoSupport**

NocoSupport ties SLAs directly to the services a customer purchases.

In the service catalog, companies can define service tiers, set business hours and time zones for each service, and specify first response, next response, and resolution times for each ticket priority.

![2-3-nocosupport-service-catalog-9h24b6.png](https://static-docs.nocobase.com/2-3-nocosupport-service-catalog-9h24b6.png)

Here's how a company might configure two service tiers.


| Service tier     | Coverage hours                | First response for urgent tickets | Resolution time for urgent tickets |
| ---------------- | ----------------------------- | --------------------------------- | ---------------------------------- |
| Standard support | Monday to Friday, 9:00–18:00 | 1 hour                            | 1 business day                     |
| Premium support  | 24/7                          | 15 minutes                        | 4 hours                            |

*These are sample settings. Companies can adjust them to match their service contracts.*

When a customer purchases a service, the provider can record the service and its start and expiration dates on the customer's company record.

![2-4-nocosupport-customer-service-dates-xm6ou2.png](https://static-docs.nocobase.com/2-4-nocosupport-customer-service-dates-xm6ou2.png)

When a customer submits a ticket, the system calculates deadlines based on the active service, ticket priority, and business hours. If the customer has no active service, the default service applies.

Agents can spot tickets nearing or past their deadlines in the ticket list and check each SLA target in the ticket details.

For more configuration options, see [NocoSupport's guide to services and SLAs](https://docs.nocobase.com/apps/support/services-and-sla/).

### Engineering Tasks and Internal Approvals

Support agents can resolve some issues on their own. Others require help from engineering, product, sales, or finance.

Suppose three customers report the same bug by email, Slack, and Feishu, respectively. Engineering only needs to fix it once, but support needs to update each customer on progress and the outcome.

In **Chatwoot**, agents can collaborate through internal notes and conversation assignments. For issues that need engineering input, the [Linear integration](https://app.chatwoot.com/hc/user-guide/articles/1739949089-how-to-track-issues-and-features-with-linear-integration) lets agents create a new issue or link an existing one directly from the conversation.

![3-1-chatwoot-linear-issue-muxzls.png](https://static-docs.nocobase.com/3-1-chatwoot-linear-issue-muxzls.png)

In **NocoSupport**, an agent can create one engineering task and link all three tickets to it. When the task is complete, each ticket owner receives a notification and can reply to the corresponding customer.

![3-2-nocosupport-linked-tickets-soashc.png](https://static-docs.nocobase.com/3-2-nocosupport-linked-tickets-soashc.png)

If the engineering team already uses GitHub, Jira, or Linear, it can sync tasks with those tools.

NocoSupport also supports internal approvals.

For example, if a customer requests a refund for a product issue or asks for an additional service discount, the agent can submit the request for review from the ticket. The approval decision stays on the same ticket as the customer correspondence for future reference.

![3-3-nocosupport-discount-approval-rim2au.png](https://static-docs.nocobase.com/3-3-nocosupport-discount-approval-rim2au.png)

## AI Agents and Automation

Both Chatwoot and NocoSupport use AI to help support teams handle common questions, find information, and draft replies.

The main differences lie in how AI fits into everyday support work and what business information it can access.

### Chatwoot: Captain AI

Chatwoot's [Captain AI](https://app.chatwoot.com/hc/user-guide/articles/1738101283-captain-_-introduction) includes an AI Assistant for customers and a Copilot for support agents.

**AI Assistant** can draw on the company's knowledge base and other business materials to answer questions according to the administrator's instructions and rules. It can hand the conversation over to a human agent when it can't resolve an issue.

![4-1-chatwoot-captain-handoff-wz2iaz.png](https://static-docs.nocobase.com/4-1-chatwoot-captain-handoff-wz2iaz.png)

**Captain Copilot** helps agents during conversations in several ways.

- Summarize long conversations.
- Find relevant knowledge base articles.
- Draft replies based on the conversation.
- Adjust the tone and wording of replies.
- Translate customer messages and replies.

![4-2-chatwoot-copilot-draft-84bw9w.png](https://static-docs.nocobase.com/4-2-chatwoot-copilot-draft-84bw9w.png)

Agents can insert Copilot's draft into the reply box, review or edit it, and send it to the customer.

### NocoSupport: Ticket Triage, Investigation, and Replies

Consider the earlier example of employees who couldn't log in after a system upgrade.

When a ticket arrives, an AI agent can triage it based on the customer's description and look for relevant information in several places.

- Previous tickets from the same customer.
- Similar issues reported by other customers.
- The internal knowledge base and public help documentation.
- Linked engineering tasks and GitHub repositories it has permission to access.

The agent records its findings and sources in the ticket and drafts a reply based on the available information. Support staff can review the findings and approve or edit the draft before sending it.

![4-3-nocosupport-ticket-investigation-52d7q3.png](https://static-docs.nocobase.com/4-3-nocosupport-ticket-investigation-52d7q3.png)

**Automatic Replies and Human Review**

Teams can start with a trial run to assess reply quality. The system tracks how often support staff use the drafts. Once the criteria are met, the team can enable automatic replies.

Once a human agent replies to a ticket, the AI agent stops sending automatic replies on that ticket.

![4-4-nocosupport-trial-reply-2uruvg.png](https://static-docs.nocobase.com/4-4-nocosupport-trial-reply-2uruvg.png)

**Agent Configuration and Evaluation**

Companies can provide product information, service policies, and business context, and review and edit the agent's Skills.

![4-5-nocosupport-agent-background-09yzvi.png](https://static-docs.nocobase.com/4-5-nocosupport-agent-background-09yzvi.png)

After editing Skills or switching AI models, teams can run existing evaluation cases to check performance on ticket triage, reply drafting, automatic replies, translation, and other tasks.

![4-6-nocosupport-agent-evaluations-bpemly.png](https://static-docs.nocobase.com/4-6-nocosupport-agent-evaluations-bpemly.png)

## Licensing and Costs

You can self-host both products for free. Costs differ when you need features such as SLAs, AI agents, and custom permissions.

### Chatwoot

Chatwoot uses a mixed licensing model. The MIT License covers the code except for the `enterprise/` directory and third-party components subject to other licenses.

Companies can deploy and modify Community Edition for free. Code in the `enterprise/` directory is proprietary. Production use requires a valid enterprise license covering the relevant number of seats.

Chatwoot currently offers three self-hosted plans.


| Plan comparison                   | Community Edition | Premium Support | Enterprise Edition |
| --------------------------------- | ----------------- | --------------- | ------------------ |
| Monthly price per seat            | Free              | $19             | $99                |
| Average monthly cost for 10 seats | $0                | $190            | $990               |
| Multichannel inbox                | ✅                | ✅              | ✅                 |
| Captain AI                        | ❌                | ✅              | ✅                 |
| Voice calls                       | ❌                | ✅              | ✅                 |
| Custom branding                   | ❌                | ✅              | ✅                 |
| Agent capacity management         | ❌                | ✅              | ✅                 |
| Custom roles and permissions      | ❌                | ✅              | ✅                 |
| SAML SSO                          | ❌                | ❌              | ✅                 |
| SLA policies                      | ❌                | ❌              | ✅                 |
| Audit logs                        | ❌                | ❌              | ✅                 |

For a team of 10 agents, a subscription that includes Captain AI costs $190 per month. If the team also needs SLA policies, SAML SSO, and audit logs, the subscription costs $990 per month.

Self-hosted Captain AI also requires a configured AI model service, and model usage incurs separate charges.

Further reading

- [Chatwoot self-hosted pricing](https://www.chatwoot.com/pricing/self-hosted-plans)
- [Chatwoot open-source license](https://github.com/chatwoot/chatwoot/blob/develop/LICENSE)
- [Chatwoot enterprise license](https://github.com/chatwoot/chatwoot/blob/develop/enterprise/LICENSE)

### NocoSupport

NocoSupport uses the [NocoBase License](https://github.com/nocobase/NocoSupport/blob/main/LICENSE.txt). The community edition is based on the Apache License 2.0 with additional terms. Companies can use it commercially, modify the source code, and develop and deliver applications to clients.

Users of the community edition must retain the required NocoBase notices and links. Additional restrictions apply to offering AI application or agent development platforms to the public as SaaS or PaaS, and to publicly releasing extensions with functionality identical or substantially similar to that of the commercial edition.

NocoSupport includes ticket management, multichannel access, SLAs, internal approvals, and AI agents for free. The application itself has no per-seat fees.

Companies can connect their choice of AI models, including those from OpenAI, Claude, Gemini, DeepSeek, and Qwen. They can also use Ollama to connect local models.

The main costs are servers, AI models, third-party messaging channels, deployment, and maintenance. Companies that need additional commercial NocoBase features should also budget for the corresponding licenses.

## Deployment and Customization

### Self-Hosting


| Category             | Chatwoot                                   | NocoSupport                                      |
| -------------------- | ------------------------------------------ | ------------------------------------------------ |
| Deployment options   | Linux, Docker, Kubernetes, and more        | Docker or from source                            |
| Frontend             | Vue.js                                     | React                                            |
| Backend              | Ruby on Rails                              | Node.js, Hono                                    |
| Databases            | PostgreSQL                                 | PostgreSQL, MySQL, SQLite                        |
| Runtime dependencies | Ruby, Node.js, PostgreSQL, Redis, and more | Node.js 24+ and pnpm 11 when running from source |
| Documentation        | Chatwoot deployment guide                  | NocoSupport installation guide                   |

When you self-host either product, you're responsible for upgrades, data backups, security maintenance, and scaling your servers.

### Custom Development

Chatwoot offers APIs, webhooks, and third-party integrations to connect support with an existing CRM, e-commerce platform, or other business systems. Companies can also modify the source code under the applicable license.

NocoSupport is built on NocoBase.

**[NocoBase](https://www.nocobase.com/)** (currently NocoBase 3) is an open-source application platform for AI-assisted development. It provides over 30 built-in capabilities, including permissions, authentication, workflows, file management, and AI integration. Teams can use coding tools such as Claude Code and Codex to build business systems on a shared architecture.

Companies can use AI coding tools to extend NocoSupport to fit their support processes. Here are a few examples.

- Add the customer's product version, contract details, and order history to the ticket details page.
- Set up different approval workflows based on customer tier and refund amount.
- Integrate the support system with an existing CRM, ERP, or project management system.

## Which Should You Choose, Chatwoot or NocoSupport?

Consider **Chatwoot** if your team mainly handles presales inquiries and after-sales support through website live chat, WhatsApp, Facebook, or Instagram and wants to manage messages in one inbox. The free Community Edition covers most basic multichannel support needs.

Consider **NocoSupport** if your team primarily provides technical support to businesses, manages SLAs based on the services customers purchase, handles internal approvals, and works with engineering to follow up on issues.

NocoSupport is also worth considering if you want to choose your own AI models or customize your support system further with tools such as Claude Code or Codex.

NocoSupport is still in beta. You can [try it online](https://www.nocobase.com/solution-support/) to see how tickets are handled or get the source code from [GitHub](https://github.com/nocobase/NocoSupport) to deploy and test it yourself.

If you found this article helpful, feel free to share it with colleagues and friends who are evaluating customer support systems.



**Further Reading**

* [ServiceNow ITAM vs. NocoITAM: Enterprise vs. Open-Source IT Asset Management](https://www.nocobase.com/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs. NocoITAM: Open-Source IT Asset Management Comparison](https://www.nocobase.com/blog/snipe-it-vs-nocoitam/)
* [InvGate vs NocoITAM: IT Asset Management Features, AI, and Pricing Compared](https://www.nocobase.com/blog/invgate-vs-nocoitam/)
* [How to Keep Enterprise Internal Systems Built with Coding Agents Secure, Governable, and Maintainable](https://www.nocobase.com/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM: Open-Source AI CRM Comparison](https://www.nocobase.com/blog/twenty-vs-nococrm/)
* [7 Open-Source and Self-Hosted AI Platforms for Secure Business AI](https://www.nocobase.com/blog/secure-ai-platforms-for-business/)
* [24 Open Source AI Platforms for Individuals and Teams](https://www.nocobase.com/blog/open-source-ai-platforms-individuals-teams/)
* [10 Open-Source Enterprise AI Platforms You Can Self-Host](https://www.nocobase.com/blog/open-source-enterprise-ai-platforms-github/)
* [From AI Coding to Application Governance: Managing Internal Apps at Scale](https://www.nocobase.com/blog/from-ai-coding-to-application-governance/)
* [How to Start Using AI Without Replacing Existing Business Systems](https://www.nocobase.com/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
