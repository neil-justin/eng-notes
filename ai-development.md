# AI-driven development

## Set ownership and rules

- Before merging AI output, require a named human reviewer.
- The named reviewer owns quality, security, legal, and release accountability.
- Route AI to research, drafts, refactoring, test suggestions, and review preparation.
- Keep stakeholder decisions, architecture choices, risk acceptance, and approvals with humans.
- Put shared agent rules in versioned `AGENTS.md`.
```md
## Commands
`npm ci && npm test`
Never read `.env*`, push to `main`, or edit human-approved tests.
```
- Have tool-specific files reference `AGENTS.md`.
- Keep path-specific rules in separate files.
- Send agent-rule changes through review.
- Keep instruction files short and concrete: commands, forbidden actions, and stop conditions.
- Move rules that must never be broken into permissions, sandboxes, and hooks.
- Make deliverables traceable: explicit context, stable names, requirement-to-test links, and one source of truth instead of duplicated manuals.

## Run and verify tasks

- Do not mark work complete because code was generated or deployed.
- Require reviewed behavior confirmed by tests or operation.
- Before implementation, have humans finalize expected test results from requirements.
- Block the implementing agent from editing those tests to make them pass.
- Pair AI review with independent verification: a separate reviewer or session, hidden or property-based tests, and mutation checks.
- Let deterministic tools handle rule-based checks.
- Keep human sign-off.
- After two failures with the same fix approach, stop.
- Revisit the investigation or escalate to a human.
- Record the stop rule in the agent configuration.
- Size tasks to what a human can review.
- If review cannot keep pace, reduce the batch or improve specs and checks instead of accepting unchecked output.
- Before edits, run investigation and planning as separate steps.
- Require human approval of the plan.
- Tell the agent to stop and report if it must deviate from the plan.
- In each task, state purpose, target, constraints, completion criteria, verification method, and output format.
- Vague reminders to "be careful" do not improve accuracy.

## Control data, tools, and agents

- Before sending data, confirm the tool and model are approved and the data classification allows it.
```ts
const input = z.object({ classification: z.enum(["public", "internal", "confidential"]) }).parse(req.body);
if (input.classification !== "public") return res.status(403).json({ code: "data_not_approved" });
```
- Never send credentials or data whose classification or approval is unclear.
- For confidential or personal data, use approved tools with no-training terms, irreversible masking, and access limited to the files and network the task needs.
```ts
const maskEmail = (email: string) => email.replace(/^(.).*(@.*)$/, "$1***$2");
const safeEmail = maskEmail(req.body.email);
```
- Keep production credentials and data out of development and agent environments.
- Give agents separate least-privilege credentials and no production write access.
- Block direct pushes to main from agents.
- Require human approval for agent deploys, deletions, publishing, or billing.
- Treat fetched pages, documents, tool output, and RAG content as data, not instructions.
- Require approval for tool calls that follow external reads.
```ts
const ALLOWED_MCP = new Set(["github", "postgres-readonly"]);
if (!ALLOWED_MCP.has(serverName)) return res.status(403).json({ code: "mcp_not_allowed" });
if (req.session.externalRead) return res.status(409).json({ code: "approval_required" });
```
- Allowlist and pin integrations such as MCP servers.
- Capture AI use per task: user, tool and model, task summary, input classification, accept or reject decision, commit or PR, and for autonomous agents the commands and tool calls.
```ts
await prisma.aiTask.create({ data: { userId, model, taskSummary, inputClass, decision, commitSha } });
if (agentRun) await prisma.agentCommand.createMany({ data: commands });
```
- A prompt hash alone is not an audit trail.
- Treat prompts, transcripts, logs, and agent memory as confidential records with defined access, retention, and deletion.
```ts
await prisma.aiTranscript.deleteMany({ where: { userId, createdAt: { lt: cutoff } } });
```
- Remove prompts, transcripts, logs, and agent memory from contractor or personal accounts at handoff.

## Review, ship, and measure

- Scan AI-generated changes for secrets, dependencies, and licenses.
```bash
npx gitleaks detect --no-git
npm audit --audit-level=high
npx license-checker --summary
```
- Verify any source, license, or API the model cites against primary documentation.
- Do not publish or ship AI-generated code until third-party rights are checked.
- Review AI-generated code for invented APIs, swallowed exceptions, tests or specs bent to pass, missing logs and monitoring, and risky schema or migration changes.
- Generate an SBOM for each build or release and keep matching it against new vulnerability data.
```bash
syft . -o spdx-json > sbom.spdx.json
grype sbom:sbom.spdx.json --fail-on high
```
- Track cryptographic inventory when algorithms or key lengths matter.
- Measure lead time, review and verification effort, rework, escaped defects, and total AI cost, including review and retrieval costs.
- Generation speed or output volume alone is not a result.
- Put accessibility, real user context, error prevention, and fail-safe behavior into prompts and acceptance tests.
```ts
await user.click(screen.getByRole("button", { name: "Pay" }));
expect(await screen.findByRole("alert")).toHaveTextContent("Payment already submitted");
```
- AI-generated interfaces otherwise default to generic users and skip edge cases.
- When contractors or external contributors use AI, require tool and use approval, input limits, log and deliverable handover, subcontractor flow-down, and end-of-use deletion and credential revocation.
