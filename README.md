# Client Onboarding Checklist

Structured client onboarding checklist for Malaysian agencies: handoff, kickoff, roles, access, metrics, 30/60/90 plan, risk log, and billing.

## What it does

The first two weeks after signature decide whether an engagement feels organised. Small
agencies often run this in a WhatsApp group and memory: access arrives late, the decision maker
is unclear, success was never defined, and the kickoff becomes a second pitch. This skill
produces a structured onboarding checklist covering handoff, kickoff, roles, secure access,
communication norms, success metrics, a 30/60/90 plan, a risk log, and billing setup.

## When to use

**Use when:**
- A new client has signed, or paid a deposit, and delivery is about to start.
- A retainer begins and the delivery rhythm must be set.
- Work is handed from sales to delivery.

**Do not use when:**
- Scope or terms are still being negotiated. Use `project-scope-and-sow`.
- The client is live and the need is the monthly update. Use `monthly-client-report`.
- The task is designing a partner program. Use `partner-program-designer`.
- The user wants contract advice; refer to a lawyer.

Trigger phrases: "onboarding checklist", "new client just signed", "kickoff plan", "first two
weeks", "handover from sales to delivery".

## Works with

Claude Code, OpenAI Codex, OpenCode, and any Agent Skills-compatible tool.

## Install

This is a text-only Agent Skill. It needs no API keys, scripts, or services.

| Tool | User-level install | Project-level install |
|---|---|---|
| Claude Code | `~/.claude/skills/client-onboarding-checklist` | `.claude/skills/client-onboarding-checklist` |
| OpenAI Codex | `~/.agents/skills/client-onboarding-checklist` | `.agents/skills/client-onboarding-checklist` |
| OpenCode | `~/.config/opencode/skills/client-onboarding-checklist` | `.opencode/skills/client-onboarding-checklist` |
| Other Agent Skills tools | your tool's skills directory | your project's skills directory |

### Claude Code

```bash
git clone https://github.com/Kohimedia/client-onboarding-checklist.git ~/.claude/skills/client-onboarding-checklist
```

### OpenAI Codex

```bash
git clone https://github.com/Kohimedia/client-onboarding-checklist.git ~/.agents/skills/client-onboarding-checklist
```

Older Codex builds read `~/.codex/skills/client-onboarding-checklist` instead. If Codex does not
detect the skill, enable skills in `~/.codex/config.toml`:

```toml
[features]
skills = true
```

### OpenCode

```bash
git clone https://github.com/Kohimedia/client-onboarding-checklist.git ~/.config/opencode/skills/client-onboarding-checklist
```

### Other agents

Place this folder wherever your agent loads `SKILL.md` files. The skill is
model-agnostic and follows the Agent Skills standard.

## Example

Labelled sections: Onboarding Summary; Contacts and Roles; Access and Security; Communications
and SLA; Success Metrics; First 30/60/90; Risk and Open Items; Billing Setup; Kickoff Recap;
Sign-off.

Worked example (fictional): **Lima Studio**, a Penang agency, onboards **Teratai Home Bakery**, a
fictional bakery in George Town, for a three-month social and e-commerce retainer.

| Day | Action | Owner | Done when |
|---|---|---|---|
| 0 | Internal handoff and scope check | Account lead | Delivery lead confirms |
| 3 | Roles and access plan | Delivery lead | Partner invites accepted |
| 4 | Kickoff held | Both | Decisions logged |
| 7 | Metrics and 30/60/90 | Strategist | Source and owner named |
| 14 | Recap and health check | Account lead | Open items closed or owned |

Access runs through client-owned Meta Business Suite and the e-commerce admin via partner
invites and least privilege, never a WhatsApp password. Billing follows the client's PO
process; the invoice contact is named and no card details are collected.

## What's inside

- `SKILL.md` — the skill instructions.
- `references/sources.md` — sources used, with dates.
- `examples/example-output.md` — a worked example.
- `evals/cases.yaml` — 10 evaluation cases.

## Evaluation

This skill ships with 10 cases: 6 normal, 2 edge, 2 adversarial. See
`evals/README.md` and `evals/results/summary.md`.

Status: passed 10/10 cases (mean score 95.8) on 2026-12-06.

## Regional notes

- RM, Malaysian dates, BM/EN. WhatsApp is common; keep it consent-first and move sensitive items
  to a secure channel.
- Minimise personal data; use role names and redact identifiers. Follow PDPA-aware handling; do
  not place client records into a third-party model without a lawful basis.
- Do not assert tax treatment; confirm SST and e-Invoice reporting with a qualified accountant
  and current LHDN guidance.
- Deposit norms and payment terms are commercial decisions; record them, do not assume defaults.
- Onboarding checklists are operational aids, not legal advice.

**Portability notes (SEA):** channels, privacy law, and billing conventions change by country.
Keep the structure; swap local channels, regulators, and payment practices.

## License

MIT. Maintained by Kohi Media (Kohimedia on GitHub).
