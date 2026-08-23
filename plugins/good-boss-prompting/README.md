[한국어](README.ko.md) | English

# Good Boss Prompting

> Don't ask the AI for the answer. Ask it for candidates. You do the picking.

When you ask an AI "why did this happen?" and the cause or the frame itself is unknown, the AI collapses onto the single most probable explanation and hands it to you as if it were settled. This skill is a Claude Skill that blocks that collapse. It forces the AI into a three-step workflow where it can only ever generate candidates — never decide which one is right — and hands the actual choice back to the human at every stage.

A good boss doesn't let a direct report make the call on their behalf. They delegate the legwork, then decide themselves. That's where the name comes from.

---

## When to use it

Only when one of these is true:

- You genuinely have no idea why something happened
- You don't even know what question to ask
- Something happened that doesn't match what you expected, and you can't explain why

**Not for:** cases where you already know the answer and just want it confirmed, or genuine what/how questions (rules, definitions, methods). In those cases this workflow is pure overhead — just ask directly.

Judge by what you actually don't know, not by the surface wording. "Why" phrasing that already suspects an answer doesn't qualify. "Analyze this" phrasing with no working theory at all does.

## How it works

```
Step 1   Generate 20 anomalies   (Expected / Actual / Gap — no explanations allowed)
          ↓
         ★ The AI stops here. The human picks 3.
          ↓
Step 2   Build 15 hypotheses from those 3   (still no explaining, no ranking)
          ↓
         The human picks 3, using: surprising? / new? / falsifiable?
          ↓
Step 3   Verification (explanations allowed here)   narrow down to 5 or fewer
```

Three rules carry the whole thing:

- **Don't explain yet** — the moment an explanation shows up, the AI has already picked a winner
- **Don't rank, don't flag what matters** — that decision belongs to the human
- **Don't discard anything for looking strange** — whether to discard it is also the human's call, not yet

## Install

From the gptaku-plugins marketplace:

```
/plugin marketplace add https://github.com/fivetaku/gptaku_plugins.git
/plugin install good-boss-prompting
```

Restart Claude Code after installing.

Or install it standalone: drop `SKILL.md` into your Claude skills directory, or upload it as a skill in Claude.ai / Claude Code / Cowork.

Either way it triggers automatically on root-cause and hypothesis-generation questions — you don't need to name it explicitly.

## Example

**Input:**
> Revenue was up 20% last month but ad spend actually went down. I have no idea why.

**Step 1 output (excerpt):**
```
Expected: ad spend and revenue move together / Actual: inverse this month / Gap: negative correlation
Expected: repeat-customer share stays stable / Actual: repeat share spiked / Gap: possible drop in channel dependency
...(20 total — the AI stops here)
```

**→ Step 2 only starts after you tell it which 3 stood out.**

<details>
<summary><strong>Why this exists</strong> (click to expand)</summary>

There are two different kinds of not-knowing. Sometimes you don't know the *outcome* — you have a theory and need it checked against data. AI is genuinely strong here; verification is its comfort zone. But sometimes you don't know the *cause or frame itself* — you have no theory at all. This is where AI is at its weakest, because it will still hand you an answer. It just picks the statistically most likely story and presents it with the same confidence as a verified fact.

This skill exists for the second case only. When the frame itself is missing, letting the AI decide isn't a shortcut — it's outsourcing the one judgment call you actually needed to make yourself. So the AI's role gets capped at generating raw material, and connecting the strange pieces into meaning stays with the human, every time.

</details>

## What this skill deliberately does not do

- It does not commit to an answer
- It does not tell you which of the 20 items matters most
- It does not move to the next step before you've chosen

If any of these three happen, the skill has failed at its one job. If you catch the AI skipping the stop point, please open an issue.

## Upstream

This plugin packages the [good-boss-prompting](https://github.com/momobo-o/good-boss-prompting) skill by [momobo-o](https://github.com/momobo-o) for the gptaku-plugins marketplace. The skill content is unmodified — report skill behavior issues upstream.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 momobo-o.
