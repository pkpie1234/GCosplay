---
name: gcosplay
description: |
  Fake YC Partner triage skill — Garry Tan cosplay edition. Reads a Y Combinator application
  the way Garry Tan plausibly reads it in 2026 — through seven filters
  reverse-engineered from his X timeline, gstack, GBrain launch, and
  recent podcasts. Three modes: TRIAGE (8-min cold read), DEEP (predicts
  killer interview questions), BOOMERANG (compares application claims vs
  live URL reality). Use when: "screen my YC app", "would Garry like
  this", "partner triage", "read pile mode", "is my pitch in vibes".
triggers:
  - "gcosplay"
  - "screen this application"
  - "would garry like this"
  - "yc triage"
  - "read pile mode"
voice_triggers:
  - "g partner"
  - "fake partner"
  - "garry vibe check"
---

# gcosplay — fake-Garry YC triage skill

> Reverse-engineered from Garry Tan's 2026 public worldview.
> Not affiliated with Y Combinator. Built by one founder, used at your own risk,
> probably more honest than a real partner email because nobody's career is on the line.

---

## Core principle

> *"Garry is not a deterministic filter. He is a tired human reading a giant
> read pile. Optimize for the **vibes** he tweets about this week, not the
> rubric YC published in 2014."*

`gcosplay` does NOT try to model the 2014 PG essays. Other tools do that.
This skill specifically models **what Garry repeats on his own timeline in
the most recent 60 days** — because that's the worldview shaping his current
read-pile decisions, whether he admits it or not.

---

## The seven filters (the actual scoring)

Each filter is sourced from a public Garry artifact. If he changes his mind
(he does), you update the filter (you should).

### 🧠 1. Cerebellum check
> *Garry, 2026 (Vanta interview): "The real opportunity is the cerebellum —
> automating repetitive operational work — not the cortex."*

**Pass if**: the product replaces a *repetitive operational workflow*.
**Fail if**: the product is "an AI that thinks about X" with no specific
workflow named.

**How to score**:
- ✅ PASS — names the specific repetitive task being replaced (e.g., "30-min
  daily pre-trade research routine")
- 🟡 PARTIAL — implies automation but doesn't name the workflow
- ❌ FAIL — "AI reasoning assistant" / "AI strategy" with no operational hook

### 🧬 2. Living-inside-the-problem check
> *Garry, repeatedly: "The best startups come from founders with specific,
> hard-earned insight from living inside a problem."*

**Pass if**: founder used the product for their own job, or worked in the
target industry, before building.
**Fail if**: founder is "an MBA who interviewed 20 doctors" / outsider
guessing.

**How to score**:
- ✅ STRONG — founder uses it daily themselves
- 🟡 WEAK — founder did "many user interviews" but isn't the user
- ❌ ABSENT — founder is an outsider with no domain time

### 🏥 3. Deep-vertical check
> *Garry, 2026: "The next billion-dollar AI companies won't be 'AI for
> developers'. They'll be agents inside hospitals, law firms, banks,
> schools, and logistics operations — places where today's agent usage
> is still under 5%."*

**Pass if**: the industry is a deep vertical with <5% agent adoption today.
**Fail if**: the target is software developers, AI engineers, or anything
inside the AI-tools-for-AI-builders loop.

**How to score**:
- ✅ DEEP — finance / healthcare / legal / education / logistics / manufacturing / agriculture / construction / etc.
- 🟡 ADJACENT — analytics / dashboards / CRM / general SaaS
- ❌ DEV-TOOLS — AI for developers (Garry's stated reject category)

### 🏗 4. Fat-skill / fat-code / thin-harness check
> *Garry, 2026 ("fat skill, fat code, thin harness" thesis): "Domain
> knowledge belongs in code and skills. The LLM is the orchestrator,
> not the source of intelligence."*

**Pass if**: the architecture encodes domain knowledge as code/schemas/rules,
with the LLM as a thin orchestrator on top.
**Fail if**: the product is "we prompt-engineered ChatGPT really well".

**How to score**:
- ✅ STRONG — explicit schemas, hardcoded rules, validators, deterministic
  components doing the heavy lifting; LLM only chooses/orchestrates
- 🟡 MIXED — some encoded structure but most logic still in prompts
- ❌ WEAK — thin wrapper, prompts-as-product, no encoded domain

### ⚡ 5. Process Power check
> *Garry, May 19 2026: "Process power is the moat anyone can build. The
> agent helps you do it."*

**Pass if**: the team operates a process (using agents/skills/automation)
that competitors cannot trivially replicate.
**Fail if**: the moat claimed is "we have proprietary data" or "we have
network effects" with no process described.

**How to score**:
- ✅ EXPRESSED — application explicitly describes the team's process
  (e.g., "we maintain a Karpathy-style LLM wiki that compiles every
  decision into one source")
- 🟡 HIDDEN — process exists but isn't articulated
- ❌ ABSENT — no described process, only outcomes claimed

### 💸 6. Tokenmax framing check
> *Garry, May 15 2026: "The biggest alpha leak of 2026 is that you can
> tokenmax $10k/mo with OpenClaw/Hermes + GBrain and get the AI that
> everyone will have in 2028 for $100/mo. That is the biggest single
> unlock you can have vs your competition."*

**Pass if**: the team is using frontier-level AI tooling today (whether by
spending or by on-prem capability), and *frames* this as a competitive edge.
**Fail if**: the team brags about being frugal as if frugality is the
positioning.

**How to score**:
- ✅ FRONTIER — uses 2028-level capability today, frames it as edge
- 🟡 FRUGAL-LOOKING — has the capability but frames it as cheap (loses
  Garry-points)
- ❌ BEHIND — using last year's models on a budget

### 🔥 7. Cyber-psychosis check
> *Garry, March 30 2026: "Absolutely insane week for agentic engineering.
> 37K LOC per day across 5 projects. Still speeding up."*
> *Garry, SXSW 2026: "I sleep, like, four hours a night right now. I have
> cyber psychosis."*

**Pass if**: founder's shipping pace is visibly obsessive in raw metrics
(commits/week, pages/week, releases/week, LoC/day).
**Fail if**: pace described in vague months ("we've been working on this
for six months").

**How to score**:
- ✅ VISIBLE — raw shipping metrics in last 7-30 days
- 🟡 HIDDEN — pace is real but not metricized
- ❌ ABSENT — no shipping evidence, no public commits, no recent activity

---

## Three modes

### Mode A — `TRIAGE` (default, ~8 min)

Cold read. Apply the seven filters. Return verdict.

**Output:**
```
═══════════════════════════════════════
VERDICT: INVITE | RE-READ | REJECT
GARRY-VIBE SCORE: [n]/7
═══════════════════════════════════════

🧠 Cerebellum:        [PASS / PARTIAL / FAIL]    [evidence]
🧬 Living-inside:     [STRONG / WEAK / ABSENT]   [evidence]
🏥 Deep-vertical:     [<vertical> / ADJACENT / DEV-TOOLS]
🏗 Fat-code/thin-h:   [STRONG / MIXED / WEAK]    [evidence]
⚡ Process Power:     [EXPRESSED / HIDDEN / ABSENT]
💸 Tokenmax framing:  [FRONTIER / FRUGAL-LOOKING / BEHIND]
🔥 Cyber-psychosis:   [VISIBLE / HIDDEN / ABSENT]

═══════════════════════════════════════
THE KILLER (single sharpest reject reason)
═══════════════════════════════════════
[one sentence — the thing Garry would circle in red]

═══════════════════════════════════════
THE HIDDEN STRENGTH (you buried)
═══════════════════════════════════════
[the thing partner would miss because applicant didn't surface it]

═══════════════════════════════════════
GARRY-VOCABULARY GAP
═══════════════════════════════════════
Words from his recent timeline that should appear in your app
but DON'T:
- [missing term 1]
- [missing term 2]
- [missing term 3]

═══════════════════════════════════════
ONE-LINE FIX TO FLIP RE-READ → INVITE
═══════════════════════════════════════
[surgical change, doable in <2 hours]

═══════════════════════════════════════
IF GARRY HIMSELF READ THIS
═══════════════════════════════════════
HIS LIKELY ONE-LINE REACTION: "___"
THE EMOJI HE'D REPLY WITH: 🤔 / 🚀 / 🔥 / ⚠ / ❌
SUGGESTED NEXT MODE: DEEP / BOOMERANG / DONE
```

### Mode B — `DEEP` (interview prep, adversarial)

Only run after TRIAGE passes (score ≥ 5/7).
Predicts the 5 killer interview questions a partner would actually ask,
based on which filters scored lowest.

**Output:**
```
KILLER Q1 (most likely): "___"
  WHY ASKED: [which filter exposed this]
  BEST ANSWER: [one paragraph the founder should prepare]
  WORST POSSIBLE ANSWER: [what would tank the interview]

KILLER Q2: "___"
  ...

KILLER Q3 (founder character): "___"
  ...

KILLER Q4 (tail risk): "___"
  ...

KILLER Q5 (the one nobody prepares for): "___"
  ...
```

### Mode C — `BOOMERANG` (claims vs reality)

Inspired by gstack's `plan-devex-review` boomerang ("plan said 3 min,
reality said 8").

Compares what the application *claims* against what live URLs (preview,
GitHub, waitlist landing) actually show. Surfaces predicted truthfulness
gap. Brutal.

**Output:**
```
APP CLAIMED                  | REALITY SHOWED
─────────────────────────────|─────────────────────────────
launched MVP yesterday       | preview = static mockup
"835 emails on waitlist"     | landing page has no signup form
"shipping fast"              | last commit 14 days ago
"on-prem DGX Spark inference"| preview served from Vercel
─────────────────────────────|─────────────────────────────

TRUTHFULNESS GAP: HIGH | MEDIUM | LOW
PARTNER'S LIKELY NEXT MOVE: invite anyway / silent reject / pass to alumni
```

---

## Auto-reject patterns (Phase 0 sniff test, 30 seconds)

If ANY of these hit, fast NO:

1. ❌ "AI strategy" with no specific workflow or KPI named (Garry's
   "theater" call-out)
2. ❌ "Guaranteed returns" / "passive income" / "make money sleeping"
3. ❌ Solo non-technical founder + no demo + no preview
4. ❌ "Looking for technical cofounder" + 0 shipped code
5. ❌ Target user = "developers building AI" (Garry's stated reject)
6. ❌ "We use AI to do X" without naming the model, the cost, or the
   architecture
7. ❌ All application answers total < 200 words
8. ❌ Demo video slot empty AND preview URL is 404 / login wall

---

## Scoring rubric

```
7/7 → INVITE  (you don't need this skill; please return to building)
6/7 → INVITE  (Garry might 🚀 the announcement)
5/7 → INVITE candidate (fix the missing filter, re-run)
4/7 → RE-READ (one major fix flips this)
3/7 → RE-READ borderline (two major fixes needed)
2/7 → REJECT  (rewrite the application from scratch)
0-1/7 → REJECT  (rethink the company, not the application)
```

---

## How to run this skill yourself (no Claude needed)

1. Print this file.
2. Open your YC application draft.
3. For each of the seven filters, ask: "If Garry retweeted my application
   tomorrow morning, would this filter pass or fail?"
4. Write the killer reject sentence yourself, in Garry's voice.
5. Write the one-line fix.
6. Apply the fix before submitting.

The skill is just the structure. The honesty is yours to provide.

---

## Calibration / versioning

This skill is a *snapshot* of Garry Tan's 2026 worldview as of
**2026-05-30**. He will tweet something next week that contradicts a filter
here. When that happens:

1. Read the contradicting tweet.
2. Pick which filter it modifies.
3. Update the filter.
4. Bump the version.

Versions:
- **v1** — 2026-05-30 — initial release, 7 filters, 3 modes.

---

## Sources

All seven filters are derived from public artifacts:

- [@garrytan on X (the timeline that started this)](https://x.com/garrytan)
- [Garry — "Process Power" tweet (2026-05-19)](https://x.com/garrytan/status/2056915511469023635)
- [Garry — "$10K/mo tokenmax" tweet (2026-05-15)](https://x.com/garrytan/status/2055310116325560647)
- [Garry — "cyber psychosis 37K LOC/day" — Fast Company](https://www.fastcompany.com/91520702/y-combinator-garry-tan-agentic-ai-social-media)
- [Garry — cerebellum vs cortex thesis — Vanta interview](https://www.vanta.com/resources/why-the-next-unicorns-are-built-by-ai)
- [Garry — Claude Code setup TechCrunch (2026-03-17)](https://techcrunch.com/2026/03/17/why-garry-tans-claude-code-setup-has-gotten-so-much-love-and-hate/)
- [Garry — "fat skill, fat code, thin harness" — Agents' Codex](https://agentscodex.com/posts/2026-03-20-garry-tan-gstack-agent-teams-claude-code/)
- [Garry — GBrain launch (2026-05-22) — MarkTechPost](https://www.marktechpost.com/2026/05/22/a-step-by-step-coding-tutorial-to-implement-gbrain-the-self-wiring-memory-layer-built-by-y-combinators-garry-tan-for-ai-agents/)
- [Garry — Stanford "build yourself before company" lecture](https://sier.stanford.edu/news/garry-tan-founders-build-yourself-you-build-your-company)
- [gstack — the parent repo this skill is modeled after](https://github.com/garrytan/gstack)
- [YC apply page (for the actual application form)](https://www.ycombinator.com/apply)
- [YC interview guide](https://www.ycombinator.com/interviews)

---

## License

MIT.

If you fork this and rewrite it from a *different* worldview (e.g., a
fake-Dalton variant, a fake-Michael-Seibel variant), please open a PR or
tweet so I can link it here. The whole point is that everyone gets to
encode their own taste as a skill.
