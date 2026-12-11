---
author: Tran Cuong
pubDatetime: 2026-12-11T10:10:00.000+07:00
modDatetime:
title: "Agent harnesses now: draw the boundary, set the gates, step aside"
featured: false
draft: false
tags: ["ai-agents", "llm", "claude-code"]
description: "Models now plan and check their own work. Keep boundaries, soft and hard gates, and review the harness fast"
---

Agent harnesses used to read like scripts: step 1, read this file; step 2, write a plan inside `<plan>` tags; step 3, double-check; IMPORTANT in every other line. That helped weaker models. Current models plan, check their own work and split tasks on their own, so the same script now caps what they can do.

I write agent harnesses differently now. I stop prescribing steps. I draw a boundary, set soft gates and hard gates, and let the LLM work inside that safe zone.

```mermaid
flowchart LR
  G["Goal, reasons, done criteria"] --> A
  subgraph B["Boundary: own worktree, allowed tools, no secrets"]
    A["Agent picks its own approach"] --> S{"Soft gate: style, skills, lint, review"}
    S -->|feedback| A
  end
  S --> H{"Hard gate: tests, type check, CI, hooks"}
  H -->|fail with reason| A
  H -->|fails N times| P["Human decides"]
  H -->|pass| D["Merge or publish"]
  D --> L["Log: which gate blocked, and why"]
  L --> R["Review the harness: drop stale rules, keep gates"]
  R -.-> G
```

### Why step-by-step control stopped paying off

Anthropic's [Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/) has numbers worth remembering. For Opus 5 and Fable 5, Claude Code removed over 80% of its system prompt, many fixed rules included, with no measurable loss on coding evals. On a support-desk benchmark, a reviewer checking every tool call raised cost per ticket by about 89% with no gain in accuracy. A single line, "Be extra careful on every ticket", added about 11%.

Every pre-written rule is a decision made before anyone has seen the problem. The old "avoid comments by default" rule was wrong for any codebase with detailed docstrings. Its replacement asks the model to match the surrounding code's comment density, naming and idiom.

### The three layers I keep

| Layer     | What it does                                     | Examples                                                                                             |
| --------- | ------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| Boundary  | What the agent cannot reach, even if it tries    | a worktree per task, secrets injected at call time so they never enter the context, a tool allowlist |
| Soft gate | Feedback the agent acts on; it does not block    | style guides, skills, lint warnings, review comments, goals with their reasons                       |
| Hard gate | Code outside the model that returns pass or fail | tests, type checks, pre-commit hooks, required CI checks                                             |

A boundary lives in the environment. The agent can't leak a secret that was never in its context, so the prompt doesn't need to warn it.

A hard gate should be small enough to read in one go. The commit guard in [wtguard](/posts/wtguard-parallel-agents/) is one pure function that decides block or allow:

```go
func Decide(r Rule) Decision {
	if r.BypassEnv {
		return Decision{Block: false, Reason: "bypass env set"}
	}
	if !slices.Contains(r.ProtectedList, r.Branch) {
		return Decision{Block: false, Reason: fmt.Sprintf("branch %q not protected", r.Branch)}
	}
	// ...
	case config.PolicyWorktreeActive:
		if r.Worktrees > 1 {
			return Decision{
				Block: true,
				Reason: fmt.Sprintf("%d active worktree(s) — commit there instead",
					r.Worktrees-1),
			}
		}
	// ...
}
```

The agent doesn't need to know this rule to behave. It commits, hits the gate, reads `Reason` and moves to the worktree. My short-video studio works the same way: the agent writes the script, picks the style and renders, and the publish command refuses to run if the render gate hasn't passed or the video changed after the gate ran. I go deeper on this kind of gate in [Nondeterministic LLMs need deterministic gates](/posts/nondeterministic-llms-deterministic-gates/).

### The harness needs review too

A rule that makes sense today can hold back the next model. The article has a case where a 6,000-token budget with a visible countdown made Claude stop early: it resolved 41% of the late-shift tickets, against 100% with a 40,000-token budget. Nothing enforced that limit. The countdown alone was enough.

So I treat the harness like code. It gets reviewed on a schedule, and the review has to be fast, or nobody will do it.

```mermaid
flowchart TD
  T["New model, or end of the week"] --> L["Read the gate log: what got blocked, how often"]
  L --> A["Run the audits: /doctor prompt-audit, /claude-api harness-audit"]
  A --> E["Eval before and after: score and cost"]
  E --> K{"Is the rule still worth it?"}
  K -->|no| X["Delete the rule"]
  K -->|yes| W["Write down when it applies and why"]
```

- **Every rule carries its reason and when it applies.** A rule without a reason is the first to go.
- **Drop soft gates the agent already meets unprompted.** "Double-check your work" is one: since Opus 5, Claude checks its own work without being told.
- **Keep hard gates as backstops**, even ones that haven't fired in months. They only need to return a specific error and cap the retries.
- **Let a machine audit first.** Claude Code has `/doctor prompt-audit` for `CLAUDE.md` and skills, and `/claude-api harness-audit` checks harness code. In Anthropic's test, the audits cut cost per ticket by about 23% and raised accuracy from 99.1% to 99.9%, though the eight anti-patterns were ones the team planted.
- **Run evals before and after every change**, comparing score and cost. Without them, deleting a rule is a guess.

The boundary and the gates are what I hold tight. For the rest, I let the model work and read what the gates logged.

_Phiên bản tiếng Việt: [Harness cho agent thời nay: vẽ boundary, đặt gate, rồi để model tự làm](/posts/harness-cho-agent-boundary-va-gate/)._
