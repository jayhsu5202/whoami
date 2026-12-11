# whoami

**Every AI you talk to meets you for the first time.**

`whoami` is a Claude skill that researches you through an interview — five questions to start, no question limit, skip now and fill in later, pause and resume anytime — and writes a portable, rolling-updated Markdown profile that any model can read. From then on, the advice you get is written for *you*: your hours, your constraints, what your skills can sell, your blind spots.

[繁體中文](README.md) ｜ [See an example profile](assets/example-profile.md) ｜ [Changelog](CHANGELOG.md)

![license](https://img.shields.io/badge/license-MIT-blue)
![version](https://img.shields.io/badge/version-0.2.0-green)
![works with](https://img.shields.io/badge/works%20with-Claude%20Code%20%7C%20Claude.ai%20%7C%20ChatGPT%20%7C%20Gemini-d97757)

---

## One-line install

Copy this into your AI agent (Claude Code, Cursor, Codex — any of them) and it will put the skill in the right place:

> Install this Claude skill: `git clone https://github.com/jayhsu5202/whoami.git ~/.claude/skills/whoami`
> Then verify `~/.claude/skills/whoami/SKILL.md` exists and tell me how to start.

Or just paste the link on its own:

```
https://github.com/jayhsu5202/whoami
```

## The problem

You've explained yourself to a new chat window a hundred times. And even when you do, the answer comes back generic — because the model doesn't know that you can only spare eight hours a week, that you won't put your face on camera, and that you close the tab at the words *"build your personal brand."*

Generic advice isn't wrong. It's just written for someone else.

## What you get

Three files.

**`profile.md`** — the full record and source of truth. It opens with a judgement summary, then nine sections (now / goals / resources / abilities / assets & monetization / work style / expression / tests / unsorted) plus an evidence appendix, where every line points back to something you actually said.

```markdown
## 0. Judgement summary

- **Execution depends entirely on external structure; the "planning" only holds at intent level.** `#E12` `#E13` `#E16`
  - > what this means for advice: anything built on self-discipline or habit-forming will fail here. Only features that supply an external deadline will work.

## 3. Resources & constraints

- **Time**: 35h/week contracting, max 8h more for content `[confirmed]` `#E6`
- **Hard limits**: cannot appear on camera; no rush jobs (kids at night) `[confirmed]` `#E10`
```

**`profile.lite.md`** — about 40 lines generated from the full profile, no evidence, no real names. This is the one you paste into whatever AI you're using today; if the two disagree, the full profile wins.

**`profile.private.md`** — real names, finances, health. Local only, never share.

## Install

### Claude Code

```bash
git clone https://github.com/jayhsu5202/whoami.git ~/.claude/skills/whoami
```

Open a new session, then type `/whoami` — or just say *"get to know me."*

### Claude.ai, ChatGPT, Gemini

None of these load the `SKILL.md` format, but the content is plain text and every platform has an equivalent slot.

| Platform | Where the rules go | Where the profile goes |
|---|---|---|
| Claude.ai | Project instructions (or Skills, if your plan has it) | Upload as a project file |
| ChatGPT | Project → Instructions, or a Custom GPT | Upload as a project file |
| Gemini | A Gem's instructions | Attach to the Gem |
| Anything else | Top of the conversation | Paste when relevant |

Outside Claude Code there are two cases: to just let an AI read it, `profile.lite.md` is enough; to have another AI **continue updating** it, take the whole package — `SKILL.md` + `references/` + `assets/` + `profile.md`. `SKILL.md` alone is half a skill; the schema and evidence rules live in `references/`.

## How it works

**Three modes.** It picks one before doing anything:

| Mode | When | What happens |
|---|---|---|
| `build` | No profile yet | Guided interview |
| `update` | Something new surfaces mid-task | Writes it back, one line of confirmation, keeps going |
| `apply` | You want planning or advice | Reads the profile, then answers |

**Three depths.** You can stop at any of them.

```
L0   5 questions, ~10 minutes   → a usable lite profile
L1   fill in each section       → incl. assets & monetization and an optional MBTI test; spans sessions and tools
L2   deep dive on one topic     → only when a real task pulls it

No question limit, skip-and-fill-later, rolling updates: the profile is always the version you've answered so far.
```

L0 is the whole point. It has to produce something useful fast, or nobody finishes.

## The two rules that make it different

Most "about me" documents are written *for* you, by a model, from a vague sense of who you seem like. That's how you end up with a paragraph that sounds right and is entirely invented.

`whoami` enforces two rules instead.

**1. Nothing exists without a source.**

Every line carries an evidence number pointing at a verbatim quote, a pasted document, or a test you actually took.

```markdown
- **Decision-making**: medium-slow; wants two or three precedents first `[confirmed]` `#E12`
```

If a line can't point at an `#E`, it gets deleted — not softened, not marked "maybe." Deleted.

**2. Inferences never cross from behavior to type.**

| Allowed | Forbidden |
|---|---|
| "Tends to defer when information is thin" | "You are introverted" |
| "Dislikes committing before the data is in" | "You are an INTJ" |

Type labels only enter the profile after an actual test — paste a result you already have, or let the skill run the free OEJTS scale (32 items, can be split across sittings). It's recorded as a test result: scores and strength, date, your own accuracy rating, supporting and contradicting evidence. A model that reads "INTJ" starts telling you about your inner life. A model that reads *"took the test in 2025-11, rated it 6/10, said the planning part was wrong"* doesn't.

## What it does not do

Honest limits, since the whole point is being trustworthy:

- **Personality tests are a preference reference, not a diagnosis.** Near-midpoint scores are marked uncertain instead of forcing a letter; labels never license inferences about traits you never mentioned.
- **It decays.** A profile untouched for a year is worse than none — it makes the next model confidently wrong. `update` mode exists for this; using it is on you.
- **No measurement.** There's no way to A/B whether the advice improved. You'll feel like it did. That isn't evidence.
- **The citation discipline costs you.** Citing every claim is more effort than free-associating. That's the trade.

## Example

[`assets/example-profile.md`](assets/example-profile.md) — a complete profile for a fictional freelance designer. It's the acceptance test: if your output looks like that, it worked. If it reads like a horoscope, it didn't.

## Files

| File | Purpose |
|---|---|
| `SKILL.md` | Entry point: modes, rules, interview protocol |
| `references/schema.md` | Field definitions and confidence markers |
| `references/evidence.md` | The evidence system and self-audit checklist |
| `references/interview.md` | Question scripts and follow-up rules |
| `references/mbti.md` | MBTI (OEJTS) administration and scoring |
| `references/handoff.md` | Handing the profile to another AI, packaging |
| `assets/profile.template.md` | Full template |
| `assets/profile.lite.template.md` | ~40-line template |
| `assets/profile.private.template.md` | Private template (never share) |
| `assets/example-profile.md` | Filled example |

## License

MIT — see [LICENSE](LICENSE). Exception: OEJTS test items are CC BY-NC-SA 4.0 and are not included in this repo; only the source link is referenced. See `references/mbti.md`.
