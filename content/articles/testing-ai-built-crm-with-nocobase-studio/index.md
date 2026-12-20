[NocoCRM](https://www.nocobase.com/solution-crm/) is an open-source CRM we built on [NocoBase 3](https://www.nocobase.com/). Sales teams use it to manage leads, accounts, contacts, deals, tasks, and approval requests. We've integrated several AI agents into the sales workflow, and teams can set permissions down to the individual record.

AI coding agents wrote most of the code for NocoCRM. We primarily used Claude Opus 5.5 and Codex with GPT-6.3 Astra.

We first pushed the code to [GitHub](https://github.com/nocobase/NocoCRM) in mid-September 2026. After nearly two months of intensive development, we spent the next few weeks refining the application. By December 17, the day we ran the tests described here, we'd made 819 commits and shipped 65 beta releases. The repository had grown to roughly 230,000 lines of code, with about 180,000 lines of application code and nearly 50,000 lines of tests.

Our team designed the business data model and decided who could access which records. We also identified parts of the app that were awkward to use and decided what to improve next.

We'd used the best models we could get and stayed involved at every stage. But by then, the codebase was too large for anyone on the team to review line by line. How could we tell whether NocoCRM was reliable enough to put into production?

We already had 1,096 automated tests that ran on every commit. But the agents that implemented the features also wrote most of the tests. If an agent misunderstood a business rule, it could make the same mistake in the implementation and the test. The entire suite could pass even if the software did the wrong thing. And if the agent overlooked a scenario entirely, there'd be no test for it.

On December 17, we used the [quality module](https://docs.nocobase.com/studio/quality/overview/) in [NocoBase Studio](https://www.nocobase.com/studio/) to run a separate round of tests across the entire project. Here's how we tested it, what we found, and why we expected to finish all 33 follow-up tasks that same day.

## Running six checks in parallel

In our usual testing process, developers reviewed the code and QA designed and ran the functional tests. We had to arrange separate reviews for access control, security, and performance. It was hard to fit all of that into a single round of testing.

Studio comes with [testing standards](https://docs.nocobase.com/studio/quality/standards/) and specialized tools for each type of check. We selected NocoCRM in Studio and started a project test. Six AI agents started working in parallel, each handling a different check.

Each agent that needed a running copy of NocoCRM started its own instance in an isolated environment. That way, one agent's actions wouldn't interfere with another's tests. The code review agent worked entirely from the source code. During the run, the agents documented their findings and created follow-up tasks. They made no changes to the application code.

It took about 1.7 hours from the start of the run to the completed report. With our previous process, we'd have struggled to get through all six checks on a codebase this size in that time.

## What each agent checked

**Functionality.** The agent first explored the application, then worked out which tasks a user would need to complete. For example, a sales rep searching for a lead by phone number should find it even if they format the number differently. Once a rep claims a lead from the shared pool, that rep should be its sole owner.

The agent identified 250 core scenarios across 31 features. For scenarios covered by existing automated tests, it checked the test results. For the rest, it worked through the steps a user would take in the test environment.

**Permissions.** A sales rep can view every account but can edit only the ones they own. A manager can edit any account but can delete only the ones they created. Only the person who created a draft approval request can edit it. The agent signed in as different users and called the API to read, update, and delete records. It compared each response with the applicable rule.

**Security and performance.** The security agent scanned production dependencies for known vulnerabilities and ran standard web security checks against a running instance of NocoCRM. The performance agent measured initial page load times and API response times and looked for slow queries.

**Code quality and user experience.** The code review began with automated checks for overly complex functions, duplicate code, circular dependencies, and dead code. An agent then reviewed the source. The UX agent went through the application page by page, checking whether text had enough contrast, whether buttons were easy to tap on a phone, and whether users got feedback after taking an action.

Studio combined the results of all six checks into a single [test report](https://docs.nocobase.com/studio/quality/reports/).


| Check           | Result                                                                                                                                           |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| Functionality   | Of 250 scenarios, 208 passed, none failed, and 42 remained unverified.                                                                           |
| Permissions     | The run covered 318 of 561 endpoints. Of those 318, 214 passed and 104 remained unverified. We observed no unauthorized access.                  |
| Security        | The scan found 30 high-severity and 14 medium-severity vulnerabilities in production dependencies.                                               |
| Performance     | All measured API response times were within budget. Initial page loads were generally slow. The report flagged six high-risk performance issues. |
| Code quality    | The review flagged 435 issues and classified 38 as severe.                                                                                       |
| User experience | Across 78 pages, 14 required checks either failed (8) or remained unverified (6). Most of the issues involved text contrast.                     |

![image-01-vr78bl.png](https://static-docs.nocobase.com/image-01-vr78bl.png)

Two findings are worth a closer look.

**Code review caught a permissions bug the API tests missed.** We saw no unauthorized access in the requests we sent to those 318 endpoints. But the agent reviewing the code found that one aggregation query skipped a field-level permission check when the results were grouped a certain way. None of the API tests had used that particular grouping.

**The agent also investigated why tests failed.** Although none of the 250 core scenarios failed, seven tests failed when we reran our existing suite of 1,096 automated tests. The agent traced three failures to the test environment. Two tests were flaky, and two needed updating. None of the seven failures pointed to a product bug. That saved us from going through the logs for each failure to see whether it could affect users in production.

## Why so many results were marked "unverified"

We were more concerned about the 42 scenarios and 104 endpoints marked "unverified" than about the issues we'd already found. Two things accounted for most of the gaps.

**Some scenarios depended on external services.** Our isolated test environments had no connections to AI models, email, or WhatsApp. Studio tagged the affected scenarios so we could distinguish a missing service from a gap in test coverage. For example, any scenario that involved sending an email got a "requires email" tag. Once we've set up a test mailbox, connected a model, and configured a WhatsApp number, we can use those tags to rerun the relevant tests.

**The harder problem was missing test data.** Testing permissions and workflows takes more than a manager's account and a sales rep's account. You need records with different owners and in different states. To test a rep's access to leads, for example, you need a lead assigned to that rep and another assigned to a colleague. To test the workflows, you also need unclaimed leads in the shared pool, converted leads, and both draft and completed approval requests.

At the time, NocoCRM had no dedicated test dataset. Each agent had to prepare its own data. The functional testing agent alone spent **27 minutes and 30 seconds** setting up records and still couldn't cover every case. Without a completed approval request, for instance, it couldn't test the endpoints used only after the approval process ends.

The dataset was also too small for us to draw firm conclusions about performance. And with different data on each run, it was hard to tell whether a change in the results meant the application had improved.

We didn't want to start from scratch every time we ran the tests. That same day, we added a list of scenarios and the corresponding test data to the NocoCRM repository, following Studio's conventions.

## Keeping test scenarios and data in the repository

### 1. A list of core scenarios

We merged a pull request containing all 250 core scenarios the functional testing agent had identified. Each entry describes what the user does and what they should see afterward, along with any relevant tags such as "requires email" or "permissions."

We can now work through the list on every regression run. As we develop new features, we add the corresponding scenarios so the list stays in sync with the application.

![image-02-saqlpf.png](https://static-docs.nocobase.com/image-02-saqlpf.png)

### 2. Test data and a permissions manifest

When we start NocoCRM with `APP_TEST_DATA=quality`, the app seeds the database with a standard set of test records and generates a permissions manifest. The manifest tells the test agent which account to sign in with, which records to test, and who can read, edit, comment on, or delete each record.

We set up test accounts for an administrator, a manager, a sales rep, and a user with no business role. The seed data includes companies, contacts, leads, deals, tasks, and approval requests for each record owner.

To guard against accidentally seeding a production database, the app first checks that the database is local and empty and that demo mode is off. The manifest gets its permissions directly from the application settings, so we don't have to enter them by hand. It contains no passwords or real business data.

## Testing the test data

Suppose the manifest says an administrator can edit someone else's approval request. If the application correctly rejects the edit, the agent will flag that behavior as a bug.

We added a test for the manifest itself. It signs in with each account in turn, tries to read, edit, comment on, and delete individual records, then compares the API responses with the manifest.

Take deletion as an example. If an account lacks permission to delete a record, the API must reject the request. If the account has permission, the test creates a fresh copy of the record and verifies that the user can delete it.

Initially, we'd checked the manifest against just one lead. The first time we checked every record, we found **20 discrepancies**. All 20 came from the same mistake in the code that generated the manifest.

The generator assumed managers and administrators could edit other people's approval requests. In fact, only the person who created a request can edit it, and only while it's still a draft or after they've withdrawn it.

The manifest also listed a nonexistent endpoint for uploading attachments to a comment. The API could only list the attachments already on a comment.

When an AI agent misunderstands a business rule, that mistake can show up in the test data and the permissions manifest just as easily as in the application code. Checking the manifest against the actual API before a full test run helps us catch mistakes that would otherwise lead to false bug reports.

## How the findings became 33 follow-up tasks

Studio automatically creates tasks for the issues it finds. It checks for duplicates first, then records the priority, the location of the problem, and a suggested fix for each task. This run generated 33 tasks in all.


| Area                              | Tasks |
| --------------------------------- | ----- |
| Security and permissions          | 5     |
| Functional bugs                   | 10    |
| Performance                       | 3     |
| User experience                   | 8     |
| Test maintenance and code cleanup | 7     |

Once we move a task to "In progress" in Studio, a coding agent picks it up. Several agents can work on fixes and open pull requests in parallel. Our team reviews the proposed approach at key points and verifies the results.

We tackled the highest-priority issues first, including the high-severity vulnerabilities in production dependencies, the missing field-level permission check, and a batch of functional bugs. By the time we took the screenshot of the scenario list above, we'd finished a third of the 33 tasks and had 22 left. We were working through the performance and usability issues in batches and expected to finish all 33 tasks by the end of the day.

In the past, someone had to schedule each fix, take it on, and make the code changes. It was hard to get through that much work on the day we found the problems.

The scenario list and test data should also speed up future runs. Agents can refer to the scenarios to understand the business rules, and reusing the test data should save us nearly half an hour of setup per run. With the same data, we can compare results directly across runs.

We'll add more test data for unclaimed leads, completed approval requests, email, and AI conversations so we can verify more of the scenarios we missed. Studio's [daily tests](https://docs.nocobase.com/studio/quality/runs/) will let us keep running all six checks as development continues.

## How do we know when the system is ready for production?

Most discussions about AI coding focus on how much faster we can write software. For a team getting ready to ship, the harder question is how to tell whether that software is reliable enough to use.

With NocoCRM, we kept this round of testing separate from development and used several ways to check the same behavior. The code review caught a permissions bug that the API tests missed. We put the scenarios and test data under version control and added a check to validate the permissions manifest before each run. When the tests turned up problems, Studio created tasks that coding agents could pick up right away.

As agents write more of our code, we'll keep refining how we test it based on what we find in each project.

NocoCRM is open source. You can find the scenario list, the test data flag, and the changes described here in the [NocoCRM repository on GitHub](https://github.com/nocobase/NocoCRM). If you're using AI to write software, we'd love to hear how you test it.


**Further Reading**

* [ServiceNow ITAM vs. NocoITAM: Enterprise vs. Open-Source IT Asset Management ](https://www.nocobase.com/blog/servicenow-itam-vs-nocoitam/)
* [Snipe-IT vs. NocoITAM: Open-Source IT Asset Management Comparison](https://www.nocobase.com/blog/snipe-it-vs-nocoitam/)
* [InvGate vs NocoITAM: IT Asset Management Features, AI, and Pricing Compared](https://www.nocobase.com/blog/invgate-vs-nocoitam/)
* [How to Keep Enterprise Internal Systems Built with Coding Agents Secure, Governable, and Maintainable](https://www.nocobase.com/blog/govern-ai-built-internal-apps/)
* [Twenty vs. NocoCRM: Open-Source AI CRM Comparison](https://www.nocobase.com/blog/twenty-vs-nococrm/)
* [7 Open-Source and Self-Hosted AI Platforms for Secure Business AI](https://www.nocobase.com/blog/secure-ai-platforms-for-business/)
* [24 Open Source AI Platforms for Individuals and Teams](https://www.nocobase.com/blog/open-source-ai-platforms-individuals-teams/)
* [10 Open-Source Enterprise AI Platforms You Can Self-Host](https://www.nocobase.com/blog/open-source-enterprise-ai-platforms-github/)
* [From AI Coding to Application Governance: Managing Internal Apps at Scale](https://www.nocobase.com/blog/from-ai-coding-to-application-governance/)
* [How to Start Using AI Without Replacing Existing Business Systems](https://www.nocobase.com/blog/add-ai-to-existing-enterprise-systems-with-nocobase/)
* [How to Build a Real-World Business System with AI and NocoBase: A Car Rental Management Example](https://www.nocobase.com/blog/build-car-rental-management-system-with-ai-and-nocobase/)
