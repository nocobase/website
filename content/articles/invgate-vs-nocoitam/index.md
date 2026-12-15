InvGate and NocoITAM are both IT asset management (ITAM) systems that help IT teams manage devices, software licenses, and procurement costs. However, they focus on different aspects of ITAM.

InvGate Asset Management is a commercial IT asset management product with strengths in automated network device discovery and software license compliance. It can also work alongside InvGate's service desk product.

NocoITAM is an open-source, self-hosted IT asset management system built on NocoBase. Its built-in AI agents provide recommendations during procurement approvals, mobile device management (MDM) data reconciliation, employee onboarding, and other processes. IT staff confirm the recommended actions before they are carried out.

---

💬 Hi there! You are reading the NocoBase blog. NocoBase is an open-source platform for enterprise application development that lets AI take part in building and continuously improving business systems. Come and find us on [GitHub](https://github.com/nocobase/nocobase).

---

## InvGate

**InvGate offers two products: InvGate Asset Management and InvGate Service Management.** They are sold as separate subscriptions. This article primarily compares Asset Management, but also covers Service Management where relevant, since that product provides the approval and employee onboarding and offboarding features built into NocoITAM. Asset Management handles asset discovery, hardware and software inventories, license compliance, contract and vendor management, and a configuration management database (CMDB), which records IT components and their dependencies. Service Management is a service desk product for tickets, service catalogs, approvals, and automated workflows.

![1-1-invgate-asset-profile-wvctdb.jpg](https://static-docs.nocobase.com/1-1-invgate-asset-profile-wvctdb.jpg)

- Website: [https://invgate.com/](https://invgate.com/)
- Pricing: [https://invgate.com/pricing](https://invgate.com/pricing)
- Deployment: Cloud SaaS; on-premises deployment (Enterprise plan only)

## NocoITAM

**NocoITAM is an open-source IT asset management system built on NocoBase. It is currently in beta and licensed under the Apache License 2.0.**

NocoBase is an open-source application foundation designed for AI-driven development. The current version is NocoBase 3, while its predecessor, NocoBase 2, is an AI-powered no-code development platform that remains under active maintenance. Enterprises can build on NocoITAM's existing features and use coding tools such as Claude Code and Codex to customize the system for their asset management requirements.

NocoITAM brings devices, accessories, consumables, components, and software licenses together in one system, covering the entire lifecycle from procurement and receiving to assignment, loans, maintenance, inventory audits, and disposal.

The system includes three AI agents: a conversational Asset Steward, an Approval Assistant that works in the background, and an MDM Discrepancy Follow-up agent that also operates in the background. Enterprises can choose their own AI models or connect models they host themselves.

![2-1-nocoitam-to-dos-v9tqvo.png](https://static-docs.nocobase.com/2-1-nocoitam-to-dos-v9tqvo.png)

- Website: [https://www.nocobase.com/solution-itam/](https://www.nocobase.com/solution-itam/)
- GitHub: [https://github.com/nocobase/NocoITAM](https://github.com/nocobase/NocoITAM)
- Documentation: [NocoITAM documentation](https://docs.nocobase.com/zh-CN/apps/itam/)
- Deployment: Open-source, self-hosted

The following comparison covers six areas: asset discovery and inventory, procurement and approvals, MDM integrations, onboarding and offboarding, AI capabilities, and pricing and deployment.

## Asset Discovery and Inventory

**Automated discovery is one of InvGate's core strengths.** It offers collection agents for Windows, macOS, Linux, and Android, as well as agentless network device scanning via SNMP, WMI, and SSH. It can also discover cloud resources in AWS and Azure and devices in Apple Business Manager. On top of discovery, it provides software inventories, software name normalization, usage statistics, license compliance reports, contract and vendor management, depreciation estimates, warranty reminders, and a visual CMDB. This is a major advantage for organizations with large, geographically distributed device fleets that need to know exactly what is on their networks.

![3-1-invgate-discovery-results-mlvhm9.jpg](https://static-docs.nocobase.com/3-1-invgate-discovery-results-mlvhm9.jpg)

**NocoITAM does not scan networks.** Device information comes from manual registration, CSV imports, procurement receiving, and synchronization with Microsoft Intune and Jamf Pro. Its asset inventory covers individually tracked devices, quantity-based accessories, consumables and components, and software licenses:

- Device records include ownership (owned, leased, borrowed, or employee-owned), warranty, depreciation method, and book value. The system automatically recalculates depreciation every month.
- Software licenses are divided into perpetual licenses and subscriptions. Seats can be assigned to people or devices, and the system checks for over-allocation and excessive numbers of unassigned subscription seats.
- Repairs, inventory audits, and disposals have separate records, each retaining a complete history.

![3-2-nocoitam-disposals-zokbzt.png](https://static-docs.nocobase.com/3-2-nocoitam-disposals-zokbzt.png)

Both products support asset lifecycle management. The main differences lie in how they collect asset information and manage it afterward. InvGate discovers devices automatically and manages them alongside software usage and license compliance information. NocoITAM uses its asset register as the foundation for connecting procurement, inventory, employee assignments, and device reconciliation workflows.

## Procurement and Approvals

**InvGate** includes purchase orders in the Pro and Enterprise plans of Asset Management. According to InvGate's blog, purchase orders move through statuses such as draft, approved, ordered, partially received, received, and closed. Asset records can be created from individual line items. Enterprises that want to submit procurement requests through a service catalog and configure multi-level, parallel, or conditional approvals can subscribe to InvGate Service Management separately.

![4-1-invgate-purchase-order-l6lnnn.png](https://static-docs.nocobase.com/4-1-invgate-purchase-order-l6lnnn.png)

**NocoITAM** handles procurement and approvals in the same system. Submitted purchase orders enter an approval process, orders are placed after approval, incoming goods are received into inventory by line item, and devices are automatically assigned asset IDs. When a purchase order is submitted for approval, the **Approval Assistant** checks the following on behalf of the approver:

- Whether stock or idle devices of the same model or category are available for immediate assignment.
- Historical purchase prices for the model.
- How similar requests were approved in the past.
- Whether the request includes a complete explanation.

After these checks, the Approval Assistant makes a recommendation and drafts approval comments. For example, if a department requests five computers and three suitable devices of the same model are already in stock, the assistant can recommend using those three devices first and purchasing only the remaining two.

![4-2-nocoitam-approval-inbox-2tex7m.png](https://static-docs.nocobase.com/4-2-nocoitam-approval-inbox-2tex7m.png)

Approvers can use this information to decide whether to approve the request, reducing duplicate purchases caused by a lack of visibility into existing inventory.

## MDM Integrations

**InvGate** integrates with device management platforms such as Microsoft Intune, Jamf, SOTI MobiControl, and SCCM, as well as identity platforms including Entra ID, Okta, and Google Workspace. According to its pricing page, these integrations are available on all plans. Synchronized data feeds into the asset inventory and CMDB, where it is used alongside automated discovery results.

![5-1-invgate-discovery-sources-intune-hn0ua1.jpg](https://static-docs.nocobase.com/5-1-invgate-discovery-sources-intune-hn0ua1.jpg)

**NocoITAM** currently integrates with Microsoft Intune and Jamf Pro, synchronizing data every night and reconciling it against the asset register by serial number. After synchronization, the **MDM Discrepancy Follow-up agent** organizes identified discrepancies into an action plan and assigns them to the appropriate people:

- If the assigned user differs from the asset register, the device owner is asked to update the record based on MDM data.
- Devices present in MDM but missing from the register are assigned to the asset administrator for registration.
- Devices that have been offline for a long time and whose return status cannot be determined are marked as requiring manual handling, with an explanation.

Responsible staff can review each recommended action and its rationale in their inbox, select the actions to perform, and confirm them for batch processing. Items that require further verification or action within the MDM platform are listed separately and handed to the relevant staff.

![5-2-nocoitam-mdm-review-s9cmeg.png](https://static-docs.nocobase.com/5-2-nocoitam-mdm-review-s9cmeg.png)

InvGate integrates with a wider range of device management platforms, while NocoITAM goes further in turning reconciliation results into actionable recommendations and assigning them to the people responsible.

## Employee Onboarding and Offboarding

**InvGate's onboarding and offboarding workflow templates are provided by Service Management, which requires a separate subscription.** Onboarding starts with a manager completing a form, followed by HR approval, account creation in Azure AD, Google Workspace, or Okta, and device preparation by IT. Devices are then linked to the new employee in Asset Management. Offboarding covers exit interviews, revoking physical access, deactivating accounts, having an IT manager confirm device returns, and recording asset condition. The strength of this approach is cross-departmental coordination and automated account provisioning and deprovisioning.

![6-1-invgate-offboarding-workflow-wi377x.png](https://static-docs.nocobase.com/6-1-invgate-offboarding-workflow-wi377x.png)

**NocoITAM** centers its onboarding and offboarding processes on assets. Administrators define **onboarding configurations** by department and job role, specifying the devices, accessories, and software seats that new employees should receive.

Once a new employee's department, role, and start date have been entered, the system lists the devices, accessories, and software seats required by the onboarding configuration. It prioritizes available devices at the employee's office location with longer remaining warranty periods.

![6-2-nocoitam-devices-7p0o1w.png](https://static-docs.nocobase.com/6-2-nocoitam-devices-7p0o1w.png)

If inventory is insufficient, the system also checks purchase orders expected to arrive before the start date and devices expected to be returned by departing employees. If a shortage remains, it displays the missing quantity and the latest date to place an order, helping IT staff plan procurement.

![6-3-nocoitam-purchase-order-detail-21l2bj.png](https://static-docs.nocobase.com/6-3-nocoitam-purchase-order-detail-21l2bj.png)

When an employee leaves, the system lists their assigned devices, accessories, and license seats, as well as records such as inventory audits they are responsible for. It tracks each return and handover until everything is complete.

## AI Capabilities

The AI features in **InvGate Asset Management** primarily support asset queries, information enrichment, and risk identification.

- **Smart search:** Query asset data using natural language.
- **Smart recommendations:** Highlight matters requiring priority attention, such as hardware that needs upgrading, unassigned licenses, high-value assets without an owner, and warranties nearing expiration.
- **Atlas:** Enrich device records with end-of-life and end-of-support dates. Administrators can configure individual fields for automatic filling, review before acceptance, or disabled enrichment.
- **MCP integration:** Query asset information through external AI assistants such as Claude and Copilot. Access is currently read-only.

![7-1-invgate-dashboard-smart-search-cj3d5o.jpg](https://static-docs.nocobase.com/7-1-invgate-dashboard-smart-search-cj3d5o.jpg)

InvGate Service Management also offers service desk AI features such as a virtual service assistant, ticket classification, and intelligent routing, with a separate subscription required.

**NocoITAM** includes three AI agents that participate in different asset management tasks.


| AI Agent                  | How It Works                           | Main Responsibilities                                                                                                             |
| ------------------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Asset Steward             | Conversational interaction             | Query asset information and recommend actions that are executed after user confirmation                                           |
| Approval Assistant        | Triggered upon submission for approval | Check inventory, idle devices, historical prices, and similar requests; draft approval comments                                   |
| MDM Discrepancy Follow-up | Triggered after a full synchronization | Analyze discrepancies between device management platforms and the asset register, recommend actions, and assign responsible staff |

![7-2-nocoitam-ai-agents-chat-i23wkz.png](https://static-docs.nocobase.com/7-2-nocoitam-ai-agents-chat-i23wkz.png)

Beyond these three agents, NocoITAM provides AI features on certain business pages. For example, users can paste a supplier quotation or delivery note and have AI extract the information and populate a purchase order form for review and submission.

![7-3-nocoitam-purchase-capture-9wgeqx.png](https://static-docs.nocobase.com/7-3-nocoitam-purchase-capture-9wgeqx.png)

Administrators can use **business guidance** to specify company budget standards, device configuration standards, and replacement cycles for agents to reference when handling tasks.

Enterprises can choose their own AI models and service providers, including locally hosted models. The actual scope of data transmission depends on the models, external services, and configurations in use.

## Pricing and Deployment


| Item          | InvGate Asset Management                                                                                                              | NocoITAM                                                                                    |
| ------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Licensing     | Commercial subscription, billed annually                                                                                              | Open source, Apache License 2.0                                                             |
| Pricing unit  | Per IP device, with an allowance of two non-IP devices per IP device                                                                  | No per-device or per-user fees                                                              |
| Software fees | Starter: $1,499/year, including 500 IP devices; Pro: $5/IP device/year, starting at $2,500/year; Enterprise: starting at $12,000/year | Free                                                                                        |
| Service desk  | Service Management requires a separate subscription, billed per service desk seat, starting at $1,499/year                            | No standalone service desk system included                                                  |
| Deployment    | Cloud SaaS or on-premises (Enterprise only)                                                                                           | Self-hosted                                                                                 |
| Other costs   | Depend on deployment and selected services                                                                                            | Servers, deployment and maintenance, AI model usage, and potential custom development costs |
| Trial         | 30-day free trial                                                                                                                     | Online demo or self-hosted deployment; currently in beta                                    |

InvGate features such as software license management, vendor management, and purchase orders are available only on Pro and higher plans. NocoITAM is free to deploy and use, but enterprises must cover their own server, ongoing maintenance, and AI model costs.

## How to Choose

**If your team needs to automatically discover and centrally manage a large number of IT assets, InvGate is worth considering first.**

For enterprises with large and geographically distributed device fleets that need centralized software license compliance management, InvGate provides a fairly comprehensive set of asset discovery and management capabilities. If the enterprise also needs a service desk for tickets, service requests, and cross-departmental onboarding and offboarding, InvGate Service Management can be used alongside it.

**If your team is more concerned with asset utilization, procurement costs, and workflow flexibility, consider NocoITAM.**

For example, your team may want to use existing inventory and idle devices before making new purchases, regularly reconcile Intune and Jamf records with the asset register, or prepare devices and software licenses in advance for frequent new hires.

NocoITAM supports self-hosting, allows enterprises to choose their own AI models, and lets them customize asset management processes on NocoBase using coding tools such as Claude Code and Codex. NocoITAM is currently in beta, so evaluate it against your actual business requirements and your team's ability to deploy and maintain it.

Explore the [NocoITAM online demo](https://solutions-cn.nocobase.com/itam/) to see how its workflows operate, or read the [product documentation](https://docs.nocobase.com/zh-CN/apps/itam/) to deploy and evaluate it in your own environment.

If you found this article useful, feel free to share it with colleagues and friends who are choosing an IT asset management system.


**Further Reading**

* [How to Keep Enterprise Internal Systems Built with Coding Agents Secure, Governable, and Maintainable ](https://www.nocobase.com/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM: Open-Source AI CRM Comparison](https://www.nocobase.com/blog/twenty-vs-nococrm/)
* [7 Open-Source and Self-Hosted AI Platforms for Secure Business AI](https://www.nocobase.com/blog/secure-ai-platforms-for-business/)
* [24 Open Source AI Platforms for Individuals and Teams](https://www.nocobase.com/blog/open-source-ai-platforms-individuals-teams/)
* [10 Open-Source Enterprise AI Platforms You Can Self-Host](https://www.nocobase.com/blog/open-source-enterprise-ai-platforms-github/)
* [From AI Coding to Application Governance: Managing Internal Apps at Scale](https://www.nocobase.com/blog/from-ai-coding-to-application-governance/)
* [How to Start Using AI Without Replacing Existing Business Systems](https://www.nocobase.com/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [How to Build a Real-World Business System with AI and NocoBase: A Car Rental Management Example](https://www.nocobase.com/blog/build-car-rental-management-system-with-ai-and-nocobase/)
* [10 Open-Source AI Agent Platforms for Business: From Automation to Internal Apps](https://www.nocobase.com/blog/open-source-ai-agent-platforms-for-business/)
* [How to Build a Production-Ready Ticketing System with AI](https://www.nocobase.com/blog/build-production-ready-ticketing-system-with-ai/)
