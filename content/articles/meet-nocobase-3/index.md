Many of you first met NocoBase as an open-source no-code and low-code platform: set up data models, pages, permissions, and workflows in the UI, and you had a working business system.

NocoBase has now moved on to NocoBase 3, an **open-source application foundation built for AI development**. The way you build changes with it. Instead of configuring everything by hand in the UI, you let coding agents such as Claude Code and Codex write the business code, while NocoBase provides the ready-made capabilities and the architecture they build on.

In this post, we'll walk you through the new NocoBase 3 and why it might be exactly what you need.

## What is NocoBase 3?

NocoBase 3 is the new generation of NocoBase: an open-source application foundation built for AI development.

![nocobase-3-home](https://static-docs.nocobase.com/img_v3_02188_ee1c0376-9af4-4bdf-9474-f95e1f76237g-pqfj1b.png)
*A new NocoBase 3 app. Describe what you need in plain words, and your coding agent builds it.*

### What's different


|                        | NocoBase 2                                                             | NocoBase 3                                                               |
| ---------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------------------------ |
| How you build          | You configure data models, pages, permissions, and workflows in the UI | Coding agents write the business code                                    |
| Building blocks        | Built into the platform                                                | Provided by the foundation and reused by agents                          |
| How complex it can get | Limited by preset components and configuration options                 | Standard source code, so complex business logic can be fully implemented |
| Where your code lives  | Configuration stored in the platform                                   | Source code in your own Git repository; apps run standalone              |

### Why you need it

If you already use AI to write code, you've probably noticed: it's fast, but building a reliable business system with it is another matter.

Permissions, approvals, and workflow engines are complex and full of edge cases, and when they break, the business feels it. If AI generates them from scratch for every project, you end up with a lot of code that's hard to verify. On top of that, a different developer, a different model, or even a new session can produce a different structure, and the system gets harder to maintain with every change.

NocoBase 3 takes that off your plate. The foundation provides these capabilities and keeps them maintained and upgraded. Your agents write only your business logic, and they all follow the same conventions.

To see how NocoBase compares with other approaches, watch this video or read two pages from our FAQ:

🎬 **Video:** [No-Code vs Low-Code vs Vibe Coding vs NocoBase 3: What's the Difference?](https://www.youtube.com/watch?v=DuJCUcHq6N0)

- [How is NocoBase different from low-code platforms?](https://docs.nocobase.com/faq/low-code/)
- [How is NocoBase different from vibe coding?](https://docs.nocobase.com/faq/vibe-coding/)

## What NocoBase 3 can do

### 30+ ready-made capabilities

Every new NocoBase app comes with these ready to use:

![nocobase-3-built-in-capabilities](https://static-docs.nocobase.com/img_v3_02188_8f6babcc-9530-407e-9191-81100135f27g-9lgerx.png)

- **Users and access**: password sign-in, enterprise SSO, two-factor authentication, user management, permissions for pages, actions, and data scopes, and API keys
- **Data and files**: tables and migrations on SQLite, PostgreSQL, MySQL, SQL Server, Oracle, and more; file upload, storage, and preview; contracts and quotes printed from Office templates
- **Workflows and approvals**: record states and transitions, workflow management, scheduled tasks, approvals, and personal to-dos
- **Notifications**: in-app messages, email, browser push, and group chat bots, with custom channels for tools like Slack or Microsoft Teams; plus sending and receiving email through linked personal mailboxes
- **AI and agents**: model connections, business agents, and AI knowledge bases
- **UI and operations**: a page framework and component library, languages and themes, and command-line deployment, upgrades, and rollbacks

Approvals and the task center are available in the commercial editions. See [Editions and pricing](https://www.nocobase.com/pricing/).

None of this has to be built and verified from scratch for each project. Agents write only the business layer, so testing and security reviews can focus on the new code.

![nocobase-3-roles-and-permissions](https://static-docs.nocobase.com/img_v3_02188_2f21bc71-a501-4d52-85a3-52897f6af22g-fd40se.png)
*Users, roles and permissions, sign-in, workflows, notifications, AI: it's all there in every new app.*

### One project structure, one set of conventions

Every new app has a fixed layout, with a set place for pages, APIs, data migrations, and tests. It also includes development rules (AGENTS.md) and development skills that ship with the foundation.

Claude Code, Codex, and OpenCode all read the same conventions before they start. So no matter who's working or which model they use, the code comes out in the same structure, and the system stays stable as it grows.

Learn more: [Project structure](https://docs.nocobase.com/core/developing-apps/project-structure/)

### AI built into your business systems

Systems built with NocoBase come with model connections, business agents, and AI knowledge bases.

Business agents work right inside the system, using the permissions of the person they work for. They take on everyday tasks like summarizing business data, checking work against company policies, and drafting proposals. Before any important action, they hand it to a person to confirm, with the supporting evidence attached. You can use cloud models or models running on your own servers.

Learn more: [Agents](https://docs.nocobase.com/core/using-plugins/agents-and-knowledge/agents/)

### What you can build

NocoBase is designed for business applications. Users and permissions, sign-in, approvals, notifications, files, and printing are things every internal system needs, and NocoBase has them ready.

That makes it a good fit for common business systems: CRM, inventory and order management, IT asset management, customer support and ticketing, procurement, quoting, contract management, project management, and HR and admin. And you're not limited to these. Your coding agents can build your company's own unique processes on NocoBase, too.

Sungrow, a global renewable energy company, used AI and NocoBase to build a quoting system that fits the way they work. The quoting module was in use within about two weeks, and once a design is settled, a quote takes just minutes.

🎬 **Video:** [How Sungrow Built a Quoting System for Large Power Plants with AI and NocoBase](https://www.youtube.com/watch?v=KlzNABrO_XM)

🔎 Learn more: [How a Renewable Energy Industry Leader Is Bringing AI into Its Business](https://www.nocobase.com/customers/sungrow/)

NocoBase also offers a set of open-source business apps. Install one and use it right away, or customize it for your business with your coding tools.

👉 [Browse all open-source apps](https://www.nocobase.com/solutions/)

## Already using NocoBase 2?

**NocoBase 2 is still maintained and updated.**

NocoBase 2 is an AI + no-code development platform, maintained alongside NocoBase 3. Systems already running on NocoBase 2 can keep running as they are.

**There's no direct upgrade path.**

The two generations are built and structured differently, so you can't upgrade by changing a version number or a Docker image. To move a system to NocoBase 3, rebuild it around your business needs, then import your data.

**You don't need NocoBase 2 to use NocoBase 3.**

NocoBase 3 is developed, deployed, and run on its own. Existing NocoBase 2 systems can integrate with new apps through APIs.

Learn more: [NocoBase 2 and NocoBase 3](https://docs.nocobase.com/faq/from-v2/)

NocoBase 2 website: [nocode.nocobase.com](https://nocode.nocobase.com/)

## Try NocoBase 3

If you're building business systems with AI, consider using NocoBase as your foundation:

- **More reliable**: Permissions, approvals, and workflows are ready to use and maintained by NocoBase, so AI doesn't have to write them from scratch for every project.
- **Faster**: AI writes only the business logic, so new systems go live sooner, and testing and reviews only need to cover the new code.
- **Easier to maintain**: With one project structure and one set of conventions, a new developer or a new model can pick up right where the last one left off.
- **Yours to control**: It's open source and self-hostable. The source code lives in your own repository, and you choose the models and coding tools.
- **AI in your daily work**: Business agents and knowledge bases are built in, so AI can take part in everyday work from day one.

## Links

- Website: [https://www.nocobase.com/](https://www.nocobase.com/)
- Docs: [https://docs.nocobase.com/](https://docs.nocobase.com/)
- Quickstart: [https://docs.nocobase.com/core/quickstart/](https://docs.nocobase.com/core/quickstart/)
- FAQ: [https://docs.nocobase.com/faq/](https://docs.nocobase.com/faq/)
- Open-source apps: [https://www.nocobase.com/solutions/](https://www.nocobase.com/solutions/)
- Editions and pricing: [https://www.nocobase.com/pricing/](https://www.nocobase.com/pricing/)
- GitHub: [https://github.com/nocobase/nocobase](https://github.com/nocobase/nocobase)
- Community forum: [https://forum.nocobase.com/](https://forum.nocobase.com/)
- NocoBase 2: [https://nocode.nocobase.com/](https://nocode.nocobase.com/)
