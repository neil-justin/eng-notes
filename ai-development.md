# AI-driven development

## Set up the work

- Before merging AI output, require a named human reviewer; that person owns quality, security, legal, and release accountability.
- Route work by risk: give AI research, drafts, refactoring, test suggestions, and review preparation; keep stakeholder decisions, architecture choices, risk acceptance, and approvals with humans.
- Put shared agent rules in versioned `AGENTS.md`; tool-specific files reference it, path-specific rules live separately, and changes go through review.
```md
# AGENTS.md

## Commands
- Install: `npm ci`
- Test: `npm test`
- Lint: `npm run lint`

## Rules
- Stop and ask if the same fix fails twice.
- Never read `.env*` or push to `main`.
- Do not change tests whose expected results a human approved.
```
- Keep instruction files short and concrete: commands, forbidden actions, and stop conditions. Move rules that must never be broken into permissions, sandboxes, and hooks.
- Make deliverables traceable: explicit context, stable names, requirement-to-test links, and one source of truth instead of duplicated manuals.

## Run and verify tasks

- Do not mark work complete because code was generated or deployed; require reviewed behavior confirmed by tests or operation.
- Before implementation, have humans finalize expected test results from requirements; block the implementing agent from editing those tests to make them pass.
- Pair AI review with independent verification: a separate reviewer or session, hidden or property-based tests, and mutation checks. Let deterministic tools handle rule-based checks; keep human sign-off.
- After two failures with the same fix approach, stop; revisit the investigation or escalate to a human, and record that stop rule in the agent configuration.
- Size tasks to what a human can review; if review cannot keep pace, reduce the batch or improve specs and checks instead of accepting unchecked output.
- Before edits, run investigation and planning as separate steps; require human approval, and tell the agent to stop and report if it must deviate from the plan.
- In each task, state purpose, target, constraints, completion criteria, verification method, and output format; vague reminders to "be careful" do not improve accuracy.

## Control data, tools, and agents

- Before sending data, confirm the tool and model are approved and the data classification allows it; never send credentials or data whose classification or approval is unclear.
- For confidential or personal data, use approved tools with no-training terms, irreversible masking, and access limited to the files and network the task needs.
- Keep production credentials and data out of development and agent environments. Give agents separate least-privilege credentials, no production write access, no direct pushes to main, and human approval for deploys, deletions, publishing, or billing.
- Treat fetched pages, documents, tool output, and RAG content as data, not instructions; require approval for tool calls that follow external reads, and allowlist and pin integrations such as MCP servers.
- Capture AI use per task: user, tool and model, task summary, input classification, accept or reject decision, commit or PR, and for autonomous agents the commands and tool calls. A prompt hash alone is not an audit trail.
- Treat prompts, transcripts, logs, and agent memory as confidential records with defined access, retention, and deletion; remove them from contractor or personal accounts at handoff.

## Review, ship, and measure

- Scan AI-generated changes for secrets, dependencies, and licenses; verify any source, license, or API the model cites against primary documentation. Do not publish or ship AI-generated code until third-party rights are checked.
- Review AI-generated code for invented APIs, swallowed exceptions, tests or specs bent to pass, missing logs and monitoring, and risky schema or migration changes.
- Generate an SBOM for each build or release and keep matching it against new vulnerability data; track cryptographic inventory when algorithms or key lengths matter.
- Measure lead time, review and verification effort, rework, escaped defects, and total AI cost, including review and retrieval costs; generation speed or output volume alone is not a result.
- Put accessibility, real user context, error prevention, and fail-safe behavior into prompts and acceptance tests; AI-generated interfaces otherwise default to generic users and skip edge cases.
- When contractors or external contributors use AI, require tool and use approval, input limits, log and deliverable handover, subcontractor flow-down, and end-of-use deletion and credential revocation.
