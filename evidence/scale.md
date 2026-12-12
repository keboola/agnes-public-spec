# Scale and maturity in numbers

Measured on 2026-12-12 from the product's source tree and version history by an automated script.
The numbers describe size and pace only; they do not reveal how the product is built.

| Metric | Value |
|---|---|
| REST API operations | 2,259 |
| MCP tools | 684 |
| CLI commands | 1,464 |
| Data and document connectors | 12 |
| Web application pages | 266 |
| User documentation pages | 122 |
| Automated test files | 5,107 |
| Formal models | 21 |
| Months in development | 9 |
| Commits on the main line | 50,722 |
| Merged pull requests, last 30 days | 2,002 |
| Active contributors, last 90 days | 33 |
| Versioned releases, last 90 days | 63 |
| Main-line builds, last 30 days | 1,240 |

## What each number means

- **REST API operations.** Distinct HTTP operations (method and path) the server exposes under its REST API. Every product capability is reachable programmatically, not only through the web interface.
- **MCP tools.** Built-in tools an MCP client (Claude Code, Cursor, VS Code, a cloud assistant) gets from one Agnes connector, before any third-party tools an instance adds. Agents can do almost everything a person can do in the web interface, under the same access control.
- **CLI commands.** Leaf commands of the command-line tool, for analysts, admins and automation. Headless and scripted operation is a first-class way to run the product.
- **Data and document connectors.** Built-in source connectors for warehouses, lakehouses, issue trackers, document systems and MCP servers. Each one feeds the same governed catalog, so access rules and audit apply to all of them alike.
- **Web application pages.** Distinct pages of the web application, each built from a shared set of page archetypes so pages of one kind look and behave alike.
- **User documentation pages.** End-user and admin guide pages shipped inside every instance and kept in step with the product in the same change that alters behaviour.
- **Automated test files.** Test files across the server (4,005), the web application (1,002) and the native clients (100). Server and web application tests run automatically on proposed changes before they merge; native-client tests run automatically when native-client code changes.
- **Formal models.** Formal specifications of concurrency- and safety-critical protocols (agent runs, sharing, approvals, payments), model-checked in addition to tests.
- **Months in development.** Time since the first commit (2026-03). The product has been built continuously, not assembled for a launch.
- **Commits on the main line.** Total commits reachable from the main line. Indicates the volume of reviewed change behind the current product.
- **Merged pull requests, last 30 days.** Changes that passed review and automated tests and were merged in the last 30 days. Shows the pace of active development.
- **Active contributors, last 90 days.** Distinct people who authored changes in the last 90 days, with automation accounts and duplicate identities removed. The product does not depend on one or two individuals.
- **Versioned releases, last 90 days.** Numbered releases cut in the last 90 days, about 4.9 per week. Self-hosted operators get a steady stream of small, documented upgrades.
- **Main-line builds, last 30 days.** Container images built from the main line in the last 30 days, each one tested automatically after it is published, with an automatic return to the previous good build when that test fails.

## How the numbers are counted

- Interface counts (REST, MCP, CLI) are read from the running application's own registries, not estimated from files. Retired tool names kept only for backward compatibility are excluded.
- Connectors count data and document sources only, not the product's internal telemetry or language-model clients.
- History counts use the main line only; side branches and experiments are excluded.
