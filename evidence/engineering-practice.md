# Engineering practice

How Agnes is built, checked and shipped, at the level an evaluator needs to judge maturity. The numbers behind it are in [scale.md](scale.md).

## Reviewed changes

- **Every change is reviewed.** Every change to the product, by an employee, an outside contributor or an AI coding agent working for an engineer, is proposed as a reviewed change; nothing reaches the main line unreviewed.
- **Automated and human review.** Each change is reviewed automatically against the project's written review rules (access control, audit, security, consistency across surfaces, documentation) and has a named engineer who owns it. Changes from outside contributors require a human approval.
- **Tested before merge.** A change merges only after its automated tests pass.
- **Documented changelog.** Each change that users can notice carries its own changelog entry, so release notes are complete.
- **Documentation moves with behaviour.** A change users can see updates the end-user and admin guide that ships inside every instance in the same change.

## Rules checked automatically

The project's engineering rules are checked automatically wherever possible, for example:

- Every API operation has an explicit authorization policy and audit behaviour.
- The same capability stays consistent across the web application, the REST API, the CLI and MCP.
- Nothing specific to one customer ships in the product.
- On-premises parity is decided explicitly for any feature that touches a cloud provider's service.
- Web pages follow a shared design system and are checked for accessibility and layout.
- Database schema changes upgrade live installations safely.
- New features that need staged enablement are tracked until they are fully released.

## Testing

- **Automated test suites** cover the server, the web application and the native clients; see [scale.md](scale.md) for counts and when they run.
- **End-to-end tests** start the complete product and drive it through its real entry points: the browser, the chat surfaces, sandboxed agent runs and MCP.
- **Formal models.** Concurrency- and safety-critical protocols, such as agent runs, sharing, approvals and payments, are specified as formal models and model-checked, in addition to tests.
- **Release regression.** Release candidates are exercised against a running instance before they are released, including cross-browser checks of the web application.
- **Verified by running it.** Changes are verified in a running instance, and the evidence is recorded with the change.

## Release and delivery

- **Staged release channels.** Instances choose a delivery channel: a rapid channel that follows the main line closely, a daily channel, or pinned numbered releases.
- **Tested releases.** Every released build is tested automatically; a build that fails is withdrawn and the channel returns to the previous good build.
- **Numbered releases** are cut several times a week, with release notes assembled from the changelog.
- **Managed and self-hosted installations take the same images.** Managed instances upgrade automatically from their channel; self-hosted operators choose when to follow.
- **Controlled supply chain.** Images come only from private registries under the vendor's control, dependencies are locked to exact versions, and dependency changes are reviewed.

## Security practice

- **A documented security model.** The product ships a security document, available to customers with the source, that states the trust model and what Agnes defends.
- **Security rules for untrusted input.** Engineers follow a security playbook for every place untrusted input enters (HTTP requests, uploads, connector data, marketplace content, chat messages, URLs).
- **Periodic structured security reviews.** The codebase is reviewed for security on a regular basis; each finding is fixed with a regression check and tracked until closed.
- **Security-focused automated checks** run with the rest of the test suite, including guards against credentials reaching places they must not, such as agent sandboxes.
- **Private vulnerability reporting.** Vulnerabilities are reported privately, and security fixes ship in the next release.

## Operating discipline

- **Configuration and secrets.** Settings and secrets are changed by administrators at run time through the product rather than by editing files on servers.
- **Bounded work per request.** Work that one request can trigger is bounded, so a single call cannot run away with compute or model spend.
- **Observability.** Structured logs, metrics and alerts on background jobs are part of the product, and incident runbooks exist for known failure modes.
