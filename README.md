# Content Skills

Seven small skills for Claude Code and other agents that read `SKILL.md` files. They cover the parts of making short-form content that I kept redoing by hand: studying what works, writing from it without copying, and checking drafts before they go out.

## Research

| Skill | What it fixes |
|---|---|
| [video-to-script-framework](skills/video-to-script-framework/SKILL.md) | You like a video but cannot say why it works. This extracts its hook, timed beats, retention devices, payoff, and call to action as a skeleton with slots. If you ask for one, it then writes a new script on your topic without reusing its wording. |
| [creator-teardown](skills/creator-teardown/SKILL.md) | "Study this account" comes back as vague praise. This takes a creator's last N posts (pasted or exported by you, or gathered with a tool you have connected and are permitted to use), tables them, finds what they repeat, flags outliers against their own median, and lists what is open for you, on one page. |
| [creator-style-guide](skills/creator-style-guide/SKILL.md) | Drafts do not sound like you. This measures your own past writing or transcripts and turns it into rules with evidence and a checklist a draft can pass or fail. |

## Writing

| Skill | What it fixes |
|---|---|
| [insight-forge](skills/insight-forge/SKILL.md) | One good video should feed a week of posts, but summaries drift and invent numbers. This turns a transcript into a bank of teaching posts where every point traces to a quote and timestamp. |
| [hook-mechanics](skills/hook-mechanics/SKILL.md) | Opening lines come out as stock templates. This picks a hook mechanic your real material can support, writes three variations from your specifics, and tests each with a cut-off check. |

## Quality gates

| Skill | What it fixes |
|---|---|
| [deterministic-copy-gates](skills/deterministic-copy-gates/SKILL.md) | A rule stated in the prompt still gets broken. This moves the checkable rules (banned phrases, length, untraced numbers, one call to action) into a `copy-gates.yml` rules file and one script that reads it, split into gates that block and gates that warn. |
| [post-grader](skills/post-grader/SKILL.md) | A writer grading their own draft tends to score it too high. This grades with a separate reviewer, reads cold first, shows the weighted math, and ranks drafts instead of passing them on a fixed bar. |

## Install

Copy the skill folders you want into your skills directory.

```bash
git clone https://github.com/adeamos83/content-skills.git
```

```bash
cp -r content-skills/skills/post-grader ~/.claude/skills/
```

Use `~/.claude/skills/` for every project, or `.claude/skills/` inside one project. Restart your agent session so it picks the skill up.

## Using them

**video-to-script-framework.** Share a video link or transcript and say "turn this video into a scripting framework". You get the skeleton. If you also want a script, ask for one and give your topic and your real facts.

**creator-teardown.** Name an account and a platform, say "study this creator", and paste or export the post data (date, format, opening line, topic, public metric). If you have connected a tool you are permitted to use for this, the agent can gather the data with it. Follow the platform's terms either way. Default sample is 30 posts.

**creator-style-guide.** Share at least 10 of your own posts or transcripts and say "build my style guide". Correct the guide once, and corrections are logged as rules.

**insight-forge.** Share a video link and say "forge this". It runs as a dry run and writes a review document. Nothing is banked until you say so. Each candidate credits the source in its first post. You are responsible for having the right to use the source material.

**hook-mechanics.** Say "give me a hook for this" with the topic and what you have that is true: a number, an opinion, a mistake, a before and after.

**deterministic-copy-gates.** Give it your banned list and length limits once. It writes them to a `copy-gates.yml` rules file in your project (an example is in the skill's `references` folder) and writes one script that reads that file. After that, say "run the gates" on any draft. The skill ships no script of its own.

**post-grader.** Paste a draft and say "grade this post". For a fair grade, run it in a fresh session or a subagent that did not write the draft.

## How they fit together

Research feeds writing, and writing goes through the gates.

1. `creator-teardown` and `video-to-script-framework` tell you what to make.
2. `creator-style-guide` tells the agent how you sound.
3. `insight-forge` and `hook-mechanics` produce drafts.
4. `deterministic-copy-gates` checks the facts that code can check.
5. `post-grader` handles the judgment that code cannot.

Each skill also works alone.

## Notes

- These skills study structure and patterns. They do not copy anyone's wording, and they will not invent numbers to fill a gap.
- Rubric weights and outlier thresholds are stated choices. Change them to match your own results.
- None of the skills post or publish anything.

## License

MIT. See [LICENSE](LICENSE).
