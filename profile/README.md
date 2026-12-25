# Enterprise Systems 2026

**COMP70047 · MSc group project · Prescription Management System**

We’re designing a prototype to help pharmacy staff verify a customer, process a prescription and track stock across stores. The project is in **system analysis and planning**. All demonstrations will use fictional records.

## Repository map

| Area | Repository | Purpose |
| --- | --- | --- |
| Documentation | [Project documents and diagrams](https://github.com/EnterpriseSystems-2026/prescription-management-docs/tree/dev) | Assignment guide, analysis, sprint plan, editable models and testing strategy. |
| Backend | [prescription-management-api](https://github.com/EnterpriseSystems-2026/prescription-management-api) | Planned ASP.NET Core Web API on .NET 10, business rules and EF Core Code First migrations. |
| Frontend | [prescription-management-web](https://github.com/EnterpriseSystems-2026/prescription-management-web) | Staff screens for customer lookup, ID checks, inventory and reporting. |
| Database | [prescription-management-db](https://github.com/EnterpriseSystems-2026/prescription-management-db) | MySQL 8.4 data model, setup notes and fictional datasets. The API will own schema migrations. |
| Playwright | [prescription-management-e2e](https://github.com/EnterpriseSystems-2026/prescription-management-e2e) | TypeScript browser tests covering staff workflows across the frontend, API and database. |

[Branching, pull requests and Jira guidance](https://github.com/EnterpriseSystems-2026/.github/blob/dev/CONTRIBUTING.md)

## First end-to-end scenario

A staff member at Store A verifies a customer’s ID and confirms one item. Stock falls from **10 to 9**, triggering a low-stock warning. Store B’s balance stays at **24**. Retrying the same confirmation should leave one completed record and no further deduction.

## Delivery plan

[AS-IS BPMN](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/03-system-design/as-is/README.md) · [TO-BE BPMN](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/03-system-design/to-be/README.md)

[KAN-17 system context diagram and editable draw.io source](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/03-system-design/system-context/README.md)

[Design plan and diagram backlog](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/03-system-design/Design-plan.md)

[Scrum workflow and Gantt chart](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/01-project-management/Scrum-and-release-plan.md) · [Project wiki](https://github.com/EnterpriseSystems-2026/prescription-management-api/wiki)

We plan to work in two-week Scrum sprints using Jira. Our target architecture places the frontend and API on separate Azure App Service apps. Only the API connects to Azure Database for MySQL Flexible Server. GitHub Actions will run automated checks.

[System analysis and sprint plan](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/02-system-analysis/System-Analysis-and-Sprint-Plan.md) · [Testing strategy](https://github.com/EnterpriseSystems-2026/prescription-management-docs/blob/dev/04-testing/Testing-Strategy.md)
