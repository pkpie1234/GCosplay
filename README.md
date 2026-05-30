# GCosplay

> A Claude Code skill that **cosplays as a YC General Partner**.
> Reads your application like Garry Tan would, except Garry didn't
> actually write it — this is fan-fiction with a rubric.
>
> **Disclaimer first**: this is not an official Y Combinator tool.
> This is one founder's attempt to guess how YC partners might triage applications,
> built by reading [gstack](https://github.com/garrytan/gstack) carefully and then
> hate-refreshing [@garrytan](https://x.com/garrytan)'s timeline for two weeks.
>
> If you are a YC partner: hi, please don't sue, this is a love letter.
> If you are a founder: this will probably reject your application. Sorry in advance.

---

## What is this

A Claude Code skill that simulates a fake YC General Partner reading your
application at 2am with one eye on Twitter, the other on cyber psychosis,
and the read-pile counter at 14,000.

```
$ /gcosplay my-yc-app.txt

VERDICT: REJECT
GARRY-VIBE SCORE: 3/7
REASON: "Where's the cerebellum? Where's the demo? Why are
         you bragging about $172/yr opex like that's a flex?"
```

`gcosplay` runs your application through **seven filters built from Garry Tan's
actual 2026 X posts** — not the 2014 YC essays everyone else has read.

The name is literal: this skill is **cosplaying** as a partner. It is wearing
the wig. It is doing the voice. It is not the real thing. Please treat it
accordingly.

---

## Why this exists

The user this skill was built for noticed something:

> Garry Tan publishes [gstack](https://github.com/garrytan/gstack) — 23
> opinionated tools that encode his perspective as a CEO, Designer, Eng Manager,
> Release Manager, Doc Engineer, and QA into reusable Claude Code skills.
>
> So... statistically, the man almost certainly has a similar internal stack
> for triaging the 14,000 applications YC receives every batch.
>
> We can't see that stack. But we can reverse-engineer it from what he
> tweets, what he builds, and what he repeats on every podcast.

That reverse-engineered stack is `gcosplay`.

This is not a serious product. It is a serious **opinion** about Garry Tan's
2026 worldview, dressed up as a Claude Code skill, with a side of jokes
because writing a YC application is already painful enough.

---

## The seven filters

All seven are sourced from Garry's **public 2026 posts** (X timeline, podcasts,
launches, and gstack's own design). Sources are linked at the bottom of
[`SKILL.md`](./SKILL.md).

| # | Filter | One-liner test |
|---|---|---|
| 🧠 | **Cerebellum check** | Automates a repetitive workflow, not a reasoning chatbot. |
| 🧬 | **Living-inside-the-problem** | Founder used it for their own job today. |
| 🏥 | **Deep vertical** | Lives inside hospital / law / banks / schools / logistics — NOT "AI for developers". |
| 🏗 | **Fat-skill / fat-code / thin-harness** | Domain knowledge in code, LLM as orchestrator. |
| ⚡ | **Process Power** | Team has a process (using agents) competitors can't replicate. |
| 💸 | **Tokenmax framing** | Using 2028-level AI today, not bragging about being frugal. |
| 🔥 | **Cyber-psychosis** | Founder's shipping pace is visible and obsessive. |

Hit 5+ → maybe invite.
Hit 6+ → Garry might actually reply with 🚀.
Hit 7 → you don't need this skill, please return to building.

---

## Usage

### As a Claude Code skill

```bash
# Drop SKILL.md into ~/.claude/skills/gcosplay/
mkdir -p ~/.claude/skills/gcosplay
curl -fsSL https://raw.githubusercontent.com/<your-handle>/gcosplay/main/SKILL.md \
  -o ~/.claude/skills/gcosplay/SKILL.md

# Then in Claude Code:
/gcosplay path/to/your-yc-application.txt
```

### As a checklist (no Claude)

Read [`SKILL.md`](./SKILL.md), score yourself on the seven filters honestly,
and pretend Garry is reading your app while half-asleep at 4am.
You will know what's wrong.

---

## Modes

Same skill, three moods:

- **`TRIAGE`** — 8-minute cold read, returns verdict + one-line reject reason
- **`DEEP`** — predicts the 5 killer interview questions you'd get
- **`BOOMERANG`** — compares what your app *claims* with what your live URLs
  actually show. Brutal.

---

## Example output

See [`examples/z2h-screening.txt`](./examples/z2h-screening.txt) for a real
application run through all three modes. The applicant is the author of this
repo. The verdict is: RE-READ, which is one rung below the embarrassment of REJECT.

---

## What this skill is NOT

- ❌ Not endorsed by Y Combinator, Garry Tan, or anyone with a real opinion
- ❌ Not a substitute for actually talking to YC partners or alumni
- ❌ Not a guarantee — partners are humans, not deterministic filters
- ❌ Not free of bias — built by one solo founder reading one timeline

## What this skill IS

- ✅ A surprisingly opinionated checklist that *will* surface your weakest answer
- ✅ A way to read the 2026 YC zeitgeist in under 8 minutes
- ✅ A way to test if your application uses the right vocabulary for the
  current partner-class
- ✅ A joke that takes itself seriously enough to be useful

---

## Acknowledgments

- [Garry Tan](https://x.com/garrytan) for publishing his actual stack, his
  actual opinions, and his actual sleep schedule. The man is the source of
  truth for his own worldview, and this skill is downstream of his
  willingness to tweet through it.
- [gstack](https://github.com/garrytan/gstack) for the format, the
  vocabulary ("CEO mode", "review pile", "decision principles"), and the
  proof that "encoded perspective as a skill" is a thing you can actually
  ship.
- Every founder who has ever opened the YC application form, written
  "Searching internet" in the "How did you hear about YC" box, and then
  immediately regretted it.

---

## License

MIT. Fork it, rewrite it, disagree with it. If you build a better one,
tweet at me and I'll link it here.

---

*Built in one evening by a solo founder while procrastinating on actually
submitting his own YC application. The irony is not lost on the author.*
