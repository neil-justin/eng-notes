# AI-driven development

## Set ownership and rules

- Name the human reviewer who owns quality, security, legal, and release accountability before AI output is merged; keep architecture, risk acceptance, and approvals with humans.
- Keep shared agent rules in versioned `AGENTS.md`; tool-specific files reference it, path rules live separately, and changes go through review.
```md
# AGENTS.md
- Install: `npm ci` | Test: `npm test` | Lint: `npm run lint`
- Stop and ask if the same fix fails twice.
- Never read `.env*` or push to `main`.
- Do not edit tests whose expected results a human approved.
```
- Put hard limits in permissions, sandboxes, and hooks rather than prompt wording; give agents separate least-privilege credentials and no production write access.
```json
{
  "permissions": {
    "deny": ["Read(./.env*)", "Bash(git push *)", "Bash(kubectl *--context=*prod*)"]
  }
}
```

## Run tasks with verification

- Require investigation and a plan before edits; a human approves the plan, and the agent stops if it must deviate or fails twice with the same fix.
- Define completion as reviewed behavior verified by test or operation, not generated code; humans finalize expected results and the implementing agent must not edit those tests.
```ts
it("rejects an expired session", async () => {
  const res = await request(app).get("/me").set("Authorization", `Bearer ${expiredToken}`);
  expect(res.status).toBe(401);
});
```
- Size tasks to what a human can review; pair AI review with a separate reviewer, hidden tests, or mutation checks instead of relying on self-review.

## Control data and agents

- Approve the tool and model before input, classify data first, and reject credentials or unapproved classification.
```ts
const AiInput = z.object({
  classification: z.literal("public"),
  content: z.string().min(1),
});
const input = AiInput.parse(req.body); // rejects unapproved classification
```
- For confidential or personal data, use approved no-training tools, irreversible masking, and access limited to the files and network the task needs.
- Treat fetched pages, tool output, and RAG content as data, not instructions; require approval for tool calls after external reads and allowlist MCP integrations.
- Log each task with model, input class, decision, commit, and agent tool calls; treat prompts, transcripts, logs, and agent memory as confidential records with retention and deletion.
```ts
await prisma.aiUsage.create({
  data: { userId, model, taskSummary, inputClass, decision, commitSha },
});
```

## Review, ship, and measure

- Scan generated changes for secrets, dependencies, and licenses; review for invented APIs, swallowed exceptions, spec-bending tests, missing logs, and risky migrations.
```bash
npm audit --audit-level=high
syft dir:. -o spdx-json > sbom.spdx.json
```
- Measure lead time, review effort, rework, escaped defects, and total AI cost; generation speed and output volume are not outcomes.
```ts
const metrics = await prisma.aiUsage.aggregate({
  where: { createdAt: { gte: monthStart } },
  _avg: { reviewMinutes: true },
  _sum: { reworkCount: true },
});
```
- Put accessibility, real user context, error prevention, and fail-safe behavior into prompts and acceptance tests; keep contractor approval, handover, and end-of-use deletion requirements.
