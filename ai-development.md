# AI-driven development

## Set ownership and rules

- Before merging AI output, require a named human reviewer.
- The reviewer owns quality, security, legal, and release accountability.
- Keep stakeholder decisions, architecture choices, risk acceptance, and approvals with humans.
- Put shared agent rules in versioned `AGENTS.md`; keep it short and concrete.
```md
## Commands
`npm ci && npm test`
Never read `.env*`, push to `main`, or edit human-approved tests.
```
- Keep tool-specific and path-specific rule files referencing `AGENTS.md`, and send rule changes through review.
- Move rules that must never be broken into permissions, sandboxes, and hooks.
- Make deliverables traceable: explicit context, stable names, requirement-to-test links, and one source of truth.

## Run and verify tasks

- Do not mark work complete because code was generated or deployed.
- Require reviewed behavior confirmed by tests or operation.
- Before implementation, have humans finalize expected test results from requirements.
- Block the implementing agent from editing those tests to make them pass.
- Pair AI review with independent verification: a separate reviewer or session, hidden tests, or mutation checks.
- Let deterministic tools handle rule-based checks; keep human sign-off.
- After two failures with the same fix approach, stop, revisit the investigation, or escalate.
- Record the stop rule in the agent configuration.
- Size tasks to what a human can review.
- If review cannot keep pace, reduce the batch or improve checks instead of accepting unchecked output.
- Before edits, run investigation and planning as separate human-approved steps.
- The agent must stop and report if it deviates from the plan.
- In each task, state purpose, target, constraints, completion criteria, verification method, and output format.

## Control data, tools, and agents

- Before sending data, confirm the tool and model are approved and the classification allows it.
```ts
const input = z.object({ classification: z.enum(["public", "internal", "confidential"]) }).parse(req.body);
if (input.classification !== "public") return res.status(403).json({ code: "data_not_approved" });
```
- Never send credentials or data whose classification or approval is unclear.
- For confidential or personal data, use approved tools with no-training terms and irreversible masking.
- Limit agent file and network access to the task's needs.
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
- Capture AI use per task: user, tool and model, task summary, input classification, decision, and commit or PR.
- Capture the commands and tool calls of autonomous agents.
```ts
await prisma.aiTask.create({ data: { userId, model, taskSummary, inputClass, decision, commitSha } });
if (agentRun) await prisma.agentCommand.createMany({ data: commands });
```
- A prompt hash alone is not an audit trail.
- Treat prompts, transcripts, logs, and agent memory as confidential records with defined access, retention, and deletion.
- Remove them from contractor or personal accounts at handoff.
```ts
await prisma.aiTranscript.deleteMany({ where: { userId, createdAt: { lt: cutoff } } });
```

## Review, ship, and measure

- Scan AI-generated changes for secrets, dependencies, and licenses.
```bash
npx gitleaks detect --no-git
npm audit --audit-level=high
npx license-checker --summary
```
- Verify any cited source, license, or API against primary documentation.
- Do not ship AI-generated code until third-party rights are checked.
- Review generated code for invented APIs, swallowed exceptions, bent tests, missing logs, and risky schema changes.
- Generate an SBOM per build or release and match it against new vulnerability data.
```bash
syft . -o spdx-json > sbom.spdx.json
grype sbom:sbom.spdx.json --fail-on high
```
- Track cryptographic inventory when algorithms or key lengths matter.
- Measure lead time, review and verification effort, rework, escaped defects, and total AI cost.
- Generation speed or output volume alone is not a result.
- Put accessibility, real user context, error prevention, and fail-safe behavior into prompts and acceptance tests.
```ts
await user.click(screen.getByRole("button", { name: "Pay" }));
expect(await screen.findByRole("alert")).toHaveTextContent("Payment already submitted");
```
- When external contributors use AI, require approval, input limits, log and deliverable handover, flow-down, and end-of-use deletion and credential revocation.
