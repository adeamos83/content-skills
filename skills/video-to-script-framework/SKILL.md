---
name: video-to-script-framework
description: Extracts the structure of a video that worked (hook type, timed beats, retention devices, payoff, call to action) into a reusable skeleton with slots and, when the user wants one, writes a new script on a different topic from that skeleton without copying any wording. Use when the user shares a video link, file, or transcript and says "turn this video into a scripting framework", "break down this video", "why did this video work", "make a script in this style", or "write my version of this".
---

# Video to script framework

Take one video that performed well, pull out how it is built, and save that build as a skeleton the user can fill with their own topic. Writing a new script from the skeleton is a second, optional part. The skeleton holds structure only. The words, facts, and examples in the new script all come from the user.

## When to use

- The user gives a video (link, file, or transcript) and wants a reusable framework from it.
- The user already has a skeleton and wants a new script written from it.
- The user asks why a specific video held attention.

Do not use this to rewrite or paraphrase someone else's script. That is copying with extra steps.

## Inputs

1. The source video or its transcript. If only a transcript is available, say so in the output, because visual devices will be missing.
2. Why the user thinks it worked (views, saves, comments, or their own judgment). Record what they said. Do not invent numbers.
3. For the new script: the user's topic, their real facts and examples, the target length, and the platform.

If the topic or the facts are missing, ask. Never fill a slot with an invented fact.

## Procedure

### Part 1: Extract the skeleton

1. **Get the material.** Watch the video if you can (frames plus audio or captions). Otherwise read the transcript with timestamps. Note which one you had.
2. **Mark the beats.** Go through in order. Start a new beat each time the job of the content changes: hook, context, turn, point, proof, payoff, call to action. Give every beat a start time, an end time, and a one-line job.
3. **Classify the hook.** Say which mechanic the first line uses, with the six labels from the `hook-mechanics` skill: Proof (a result), Friction (a claim people will argue with), Loss (a mistake and its cost), Gap (an open question), Mirror (a named audience), or Change (a before and after). Use those labels and no others. Note what is on screen during the hook, not only what is said.
4. **List the retention devices.** For each one give the timestamp and what it does. Look for:
   - Open loops (a question raised now and answered later)
   - Pattern changes (a cut, a zoom, a new location, a graphic, a change in pace)
   - Stakes (what is lost or gained if the viewer leaves)
   - Proof moments (a screen capture, a number, a demo)
   - Signposts ("three things", "the second one matters most")
5. **Find the payoff.** Where does the video deliver what the hook promised? Note the timestamp and how far into the video it lands as a share of total length.
6. **Record the call to action.** What it asks for, where it sits, and how many asks there are.
7. **Measure the pacing.** Total length, number of beats, average beat length, words per beat where you have a transcript.
8. **Turn it into slots.** Rewrite each beat as an instruction with a slot in brackets. A slot names the kind of content needed, never the original content. "State [a result with a number] in under 8 words" is a slot. A sentence from the video with one word swapped is not.

### Part 2: Write the new script (only if the user wants one)

Part 1 is complete without Part 2. If the user asked only for a breakdown or a framework, stop after step 8 and deliver the skeleton. Go on only when the user asks for a script and has given a topic and their own facts.

9. **Fill each slot from the user's material.** One slot at a time, in order. If the user has nothing true to put in a slot, flag the slot instead of inventing.
10. **Keep the timing, change the words.** Match the beat order and rough beat lengths. Write every line fresh.
11. **Run the copy check.** Compare the new script with the source transcript. No shared sentence. No shared phrase longer than four words, apart from ordinary function words. The four-word limit is a stated choice, not a legal test. Change it if the user asks, and print the limit you used. If a line fails, rewrite it.
12. **Mark what to shoot.** Next to each beat, note the visual the skeleton calls for (talking head, screen capture, b-roll, text on screen).

## Output template

Always produce the skeleton. Produce the script as a second document only when Part 2 was run, and keep it in its own document so the user can find it.

```
# Skeleton: [short name for the structure]

Source: [title or link] | Length: [m:ss] | Input: [watched / transcript only]
Why it worked, per the user: [their words, or "not stated"]

## Hook
Mechanic: [Proof / Friction / Loss / Gap / Mirror / Change, as defined in hook-mechanics]
On screen: [what the viewer sees]
Slot: [instruction with brackets]

## Beats
| # | Time | Job | Slot | Visual |
|---|------|-----|------|--------|
| 1 | 0:00 to 0:04 | Hook | ... | ... |

## Retention devices
| Time | Device | What it does |
|------|--------|--------------|

## Payoff
At [time], [share] of the way in. Slot: [...]

## Call to action
[What it asks] at [time]. Asks: [count]

## Pacing
Beats: [n] | Average beat: [s] | Words per beat: [n or "no transcript"]
```

```
# Script: [user's topic]

Built on: [skeleton name] | Target length: [m:ss] | Platform: [...]

| # | Time | Line | Visual |
|---|------|------|--------|

Unfilled slots: [list, or "none"]
Copy check: [passed / lines rewritten: n] | Limit used: no shared phrase longer than [4] words
```

## What breaks this

- **Paraphrasing instead of abstracting.** If a slot still contains the source's nouns or numbers, it is not a slot yet.
- **Transcript only, treated as complete.** Many retention devices are visual. Say what you could not see.
- **Invented proof.** A skeleton that calls for a number tempts the writer to make one up. An empty slot is better than a false one.
- **One video treated as a law.** A skeleton is a pattern from one example. If the user has three videos of the same type, extract all three and keep only the beats they share.
- **Copying a named person's teaching framework.** If the source video is someone teaching their own scripting method, do not package that method. Extract the structure of the video itself, or decline.

## Example

Source: a 42 second video on fixing a slow laptop. Extracted skeleton, shortened:

| # | Time | Job | Slot |
|---|------|-----|------|
| 1 | 0:00 to 0:03 | Hook (Gap) | Name [a common frustration] and say it has [one cause] |
| 2 | 0:03 to 0:10 | Context | Show [the wrong fix most people try] |
| 3 | 0:10 to 0:28 | Point | Walk through [the real fix] in [3 steps], one screen capture each |
| 4 | 0:28 to 0:38 | Payoff | Show [the before and after measurement] |
| 5 | 0:38 to 0:42 | Call to action | One ask: [save or follow] |

The user then asks for a script, so Part 2 runs. New topic from the user: sourdough that will not rise. Beat 1 becomes "Your sourdough is flat for one reason", written fresh, with the user's own kitchen test as the proof in beat 4.
