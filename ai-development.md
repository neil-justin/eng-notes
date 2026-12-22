# AI-driven development

## Roles and completion

- AI output stays a draft until a named human verifies it; the human owner carries quality, security, legal, and release accountability.
- Give AI research, drafts, refactoring, test suggestions, and review preparation; keep stakeholder decisions, architecture choices, risk acceptance, and approvals with humans.
- Define completion as reviewed behavior confirmed by tests or operation, not as generated code, a deployment report, or passing tests whose expected results nobody checked.
- Have humans finalize expected test results from requirements before implementation; the implementing agent must not edit those tests to make them pass.
- Keep verification independent of implementation: use a separate reviewer or session, hidden or property-based tests, and mutation checks. Deterministic tools handle rule-based checks; AI review is a supplement, and humans accept the risk.
- After two failures with the same fix approach, stop; revisit the investigation or escalate to a human, and record that stop rule in the agent configuration.
- Generate in units a human can review; if verification cannot keep pace, reduce batch size or improve specs and checks instead of accepting unchecked output.

## Planning and instructions

- Separate investigation, planning, human approval, implementation, and verification; require the agent to stop and report if it must deviate from the approved plan.
- State purpose, target, constraints, completion criteria, verification method, and output format in each task; vague reminders to "be careful" do not improve accuracy.
- Keep instructions in versioned `AGENTS.md` as the single source; tool-specific files should reference it rather than copy it, path-specific rules belong in separate files, and changes go through review.
- Keep instruction files short and concrete: commands, forbidden actions, and stop conditions. Move rules that must never be broken into permissions, sandboxes, and hooks.
- Make deliverables machine-readable and traceable: explicit context, stable names, requirement-to-test links, and one source of truth instead of duplicated manuals.

## Data, agents, and code

- Use only approved tools and models. Classify data before input; never send credentials, or data whose classification or input approval is unclear.
- For confidential or personal data, require approved tools with no-training terms, irreversible masking, and access limited to the files and network needed.
- Keep production credentials and data out of development and agent environments. Agents get separate least-privilege credentials, no write access to production, no direct pushes to main, and human approval for deploys, deletions, publishing, or billing.
- Treat fetched pages, documents, tool output, and RAG content as data, not instructions; require approval for tool calls that follow external reads, and allowlist and pin integrations such as MCP servers.
- Capture AI use per task: user, tool and model, task summary, input classification, accept or reject decision, commit or PR, and for autonomous agents the commands and tool calls. A prompt hash alone is not an audit trail.
- Treat prompts, transcripts, logs, and agent memory as confidential records with defined access, retention, and deletion; remove them from contractor or personal accounts at handoff.
- Scan AI-generated changes for secrets, dependencies, and licenses; verify any source, license, or API the model cites against primary documentation. Do not publish or ship AI-generated code until third-party rights are checked.
- Review AI-generated code for invented APIs, swallowed exceptions, tests or specs bent to pass, missing logs and monitoring, and risky schema or migration changes.
- Generate an SBOM for each build or release and keep matching it against new vulnerability data; track cryptographic inventory when algorithms or key lengths matter.

## Operations and evidence

- Measure lead time, review and verification effort, rework, escaped defects, and total AI cost, including review and retrieval costs; generation speed or output volume alone is not a result.
- Put accessibility, real user context, error prevention, and fail-safe behavior into prompts and acceptance tests; AI-generated interfaces otherwise default to generic users and skip edge cases.
- When contractors or external contributors use AI, require tool and use approval, input limits, log and deliverable handover, subcontractor flow-down, and end-of-use deletion and credential revocation.
