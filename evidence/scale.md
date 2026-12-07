# Scale and maturity in numbers

Measured on 2026-12-07 from the product's source tree and version history by an automated script.
The numbers describe size and pace only; they do not reveal how the product is built.

| Metric | Value |
|---|---|
| REST API operations | 2,173 |
| MCP tools | 640 |
| CLI commands | 1,410 |
| Data and document connectors | 11 |
| Web application pages | 257 |
| User documentation pages | 114 |
| Automated test files | 4,975 |
| Formal models | 21 |
| Months in development | 8 |
| Commits on the main line | 46,569 |
| Merged pull requests, last 30 days | 1,814 |
| Active contributors, last 90 days | 34 |
| Versioned releases, last 90 days | 54 |
| Main-line builds, last 30 days | 1,155 |

## What each number means

- **REST API operations.** Distinct HTTP operations (method and path) the server exposes under its REST API. Every product capability is reachable programmatically, not only through the web interface.
- **MCP tools.** Built-in tools an MCP client (Claude Code, Cursor, VS Code, a cloud assistant) gets from one Agnes connector, before any third-party tools an instance adds. Agents can do almost everything a person can do in the web interface, under the same access control.
- **CLI commands.** Leaf commands of the command-line tool, for analysts, admins and automation. Headless and scripted operation is a first-class way to run the product.
- **Data and document connectors.** Built-in source connectors for warehouses, lakehouses, issue trackers, document systems and MCP servers. Each one feeds the same governed catalog, so access rules and audit apply to all of them alike.
- **Web application pages.** Distinct pages of the web application, each built from a shared set of page archetypes so pages of one kind look and behave alike.
- **User documentation pages.** End-user and admin guide pages shipped inside every instance and kept in step with the product in the same change that alters behaviour.
- **Automated test files.** Test files across the server (3,921), the web application (963) and the native clients (91). Server and web application tests run automatically on proposed changes before they merge; native-client tests run automatically when native-client code changes.
- **Formal models.** Formal specifications of concurrency- and safety-critical protocols (agent runs, sharing, approvals, payments), model-checked in addition to tests.
- **Months in development.** Time since the first commit (2026-03). The product has been built continuously, not assembled for a launch.
- **Commits on the main line.** Total commits reachable from the main line. Indicates the volume of reviewed change behind the current product.
- **Merged pull requests, last 30 days.** Changes that passed review and automated tests and were merged in the last 30 days. Shows the pace of active development.
- **Active contributors, last 90 days.** Distinct people who authored changes in the last 90 days, with automation accounts and duplicate identities removed. The product does not depend on one or two individuals.
- **Versioned releases, last 90 days.** Numbered releases cut in the last 90 days, about 4.2 per week. Self-hosted operators get a steady stream of small, documented upgrades.
- **Main-line builds, last 30 days.** Container images built from the main line in the last 30 days, each one tested automatically after it is published, with an automatic return to the previous good build when that test fails.

## How the numbers are counted

- Interface counts (REST, MCP, CLI) are read from the running application's own registries, not estimated from files. Retired tool names kept only for backward compatibility are excluded.
- Connectors count data and document sources only, not the product's internal telemetry or language-model clients.
- History counts use the main line only; side branches and experiments are excluded.
