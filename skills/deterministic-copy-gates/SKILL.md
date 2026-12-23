---
name: deterministic-copy-gates
description: Runs fixed pass or fail checks on copy before it ships (banned words, length limits, every number has a source, one call to action, formatting rules) in code or as a checklist, kept separate from taste judgments. Splits checks into hard gates that block and soft gates that warn. Use when the user says "lint this copy", "run the gates", "check this before it goes out", "set up copy rules", "enforce the style rules in code", or when a rule stated in a prompt keeps getting broken.
---

# Deterministic copy gates

Some copy rules are facts, not opinions. The text either contains a banned phrase or it does not. Those rules belong in code, where they cost nothing and give the same answer every time. Taste (is the hook good, is the tone right) stays with a person or a grader. This skill sets up and runs the first kind and keeps it apart from the second.

## When to use

- Copy is about to be published or handed to a client.
- A rule has been stated in a prompt more than once and the output still breaks it.
- The user wants a written set of house rules turned into something that can be run.

If a rule needs judgment to apply, it is not a gate. Leave it to the grader.

## Where the rules live

Two files in the user's project, so every run reads the same rules and gives the same answer:

- **`copy-gates.yml`** (or `copy-gates.json`) at the project root. It holds every list and number: banned phrases, banned characters, the do-not-name list, length limits per content type, the ask phrases, the reading-level target, the regex patterns, the self-test strings, and which soft gates each register may waive. Rules are changed here and nowhere else. See `references/copy-gates-example.yml` for an invented example to copy and edit.
- **One script file** (for example `copy_gates.py` or `copy-gates.js`, in whatever language the project already uses) that reads the rules file and runs the gates. This skill does not ship a script. Write it once in the user's project, following the contract below, and reuse it on every run.

Script contract:

- **Inputs:** the path to the rules file, the copy text (a file path or standard input), the declared content type, an optional path to source material, and an optional register name for waives.
- **Outputs:** a JSON report on standard output with the result (`BLOCKED`, `PASSED WITH WARNINGS`, or `PASSED`), the self-test result, and three lists: hard failures, warnings, and gates not run. Each failure carries the gate name, the offending text, and its position. Exit code 0 for a pass (with or without warnings), 1 for blocked, 2 when the rules file is missing or the self test fails.
- **No rules in the script.** A phrase or a number typed into the script instead of the rules file will drift from the file.

If there is no rules file yet, create it from the user's rules in step 1 and show it to the user before the first run. If the agent cannot run code in this session, apply the same rules file by hand as a checklist and say in the report that the gates were not run in code.

## The model

**Hard gates** block. Copy that trips one is repaired or returned to the writer. Use them for integrity: things that are wrong whatever the tone or format (a banned phrase, a name that must not appear, a number with no source, a draft label left in).

**Soft gates** warn. The copy moves forward with the warning attached. Use them for things that are real but cheap to fix, or that depend on the style or format of the piece (length, layout, how many asks a post carries).

Keeping the two apart matters. If every gate blocks, good drafts die over a line that is 6 characters too long. If nothing blocks, the rules are suggestions.

### Suggested starting set

Adjust the lists to the user's own rules. The split is the part to keep.

| Gate | Type | What it checks |
|------|------|----------------|
| `banned-phrase` | Hard | Any phrase from the user's banned list, matched without regard to case as a whole word or whole phrase ("unlock" does not match "unlocked" unless "unlocked" is listed) |
| `banned-character` | Hard | Characters the house style forbids (for example the em dash, U+2014, or the en dash, U+2013) |
| `real-name` | Hard | Names from a do-not-name list (clients, partners, private people), matched the same way as banned phrases |
| `untraced-number` | Hard | A number token in the copy that does not appear as a whole token in the source material supplied with it. Digits only. Spelled-out numbers (three) are out of scope |
| `leaked-label` | Hard | An internal label or draft marker left in the text ("Option 2:", "DRAFT"), matched by regex |
| `cta-count` | Soft | More asks than the limit. An ask is one match of an ask phrase ("sign up", "message me", "dm me"). A link in the same sentence as a matched phrase is part of that ask. A link in a sentence with no matched phrase is one ask. Soft because the right number of asks depends on the format |
| `length` | Soft | Over the limit for the declared type. For a thread or carousel, measure each block on its own |
| `capitalization` | Soft | First character is lowercase. Judge only the first token |
| `first-line-alone` | Soft | The second line is not blank, where the format needs the first line to stand by itself |
| `reading-level` | Soft | A Flesch-Kincaid grade level, computed in code, more than 0.5 above the target. The target grade is a stated choice set in the rules file, not a standard |
| `pattern` family | Soft | Regex checks for habits the user wants flagged (hashtags, engagement bait, stock openers). Each pattern reports its own name |

### Exact rules

A gate is only mechanical if two scripts written from the rules file give the same answer. The rules file states each of these, and the script follows them as written:

- **Phrase matching** (`banned-phrase`, `real-name`, ask phrases): case-insensitive, whole word or whole phrase. A match may not touch a letter, digit, or underscore on either side. A space in a phrase matches any run of spaces or tabs.
- **Regex gates** (`leaked-label`, the `pattern` family): each pattern has a `regex` and a `flags` key. `m` is multiline (`^` and `$` match at the start and end of every line) and `i` is case-insensitive. The default when `flags` is left out is `"mi"`. Set `flags: "m"` to keep a pattern case-sensitive, for example so "DRAFT" matches and "first draft" does not. Keep patterns to syntax that works the same in the script's language. In Ruby, `^` and `$` are always multiline, so do not map `m` to Ruby's own `m` option.
- **`untraced-number`**: tokens come from one digit regex in the rules file (digits, optional leading `$`, comma groups, decimals, optional suffix `%`, `x`, `k`, or `m`). Normalize each token (strip commas, lowercase the suffix), then compare whole tokens against the set of tokens from the source. So 6 does not match 2026, and `$40` does not match a bare 40. Four-digit years are skipped only when the rules file sets `exclude_years: true`. Spelled-out numbers (three, forty) are out of scope. This gate does not see them, so the grader or a person checks those.
- **`cta-count`**: split the copy into sentences with the regex in the rules file. In each sentence, count the matched ask phrases. If a sentence has none, count its links. Warn when the total is above `max`.
- **`reading-level`**: Flesch-Kincaid grade = 0.39 × (words / sentences) + 11.8 × (syllables / words) - 15.59. Words are runs of letters. Sentences use the same split as `cta-count`. Syllables per word: count the groups of consecutive vowels (a, e, i, o, u, y), subtract 1 if the word ends in "e" after a consonant, minimum 1. Warn only when the grade is above `max_grade` + `margin` (0.5 in the example), so copy that sits right at the target does not trip the gate.
- **`length`**: characters are Unicode code points and words are runs of non-whitespace, counted after trimming trailing whitespace. A thread or carousel is split on the `block_separator` in the rules file.

## Procedure

1. **Collect the rules.** Read `copy-gates.yml` if it exists. If it does not, read the user's style rules, banned list, and platform limits, ask for anything missing (the banned list, the do-not-name list, the length limit for each content type), and write the rules file.
2. **Sort each rule.** Can code decide it with no judgment? If not, it goes to the grader, not here. If it can, is it integrity (hard) or style (soft)? Record the answer by putting the rule under `hard` or `soft` in the rules file.
3. **Write each gate as a small function in the one script file.** Input: the text, its declared type, and any source material. Output: a list of failures, each with the gate name, the offending text, and its position. One gate, one name, so a repair step knows what to fix.
4. **Add a self test.** For each gate keep at least one string that must fail and one that must pass, stored in the rules file. The example file has both for all eleven gates, and for each pattern in the `pattern` family. Each entry runs only its own gate, and can carry a `type` and a `source` when the gate needs them. When you add a gate or a pattern, add its two strings in the same edit. Run the self test before trusting any result. A gate that has never been seen to fail is not known to work.
5. **Run the gates on the copy.** Count characters and words in code. Do not ask a model to count.
6. **Triage.** Split the failures into hard and soft. Apply the waive list (see below). Then decide:
   - Any hard failure: repair if the repair is mechanical, otherwise return the copy to the writer with the gate names.
   - Soft failures only: pass with warnings attached.
7. **Repair in code where the fix is mechanical.** Stripping a forbidden character or trimming trailing spaces does not need a model. Keep each repair in one shared function so a fix lands everywhere at once. Run the gates again after any repair.
8. **Report.** Use the template below. Do not rewrite the copy as part of the report.

### Waiving

A style or register can waive named soft gates. A loud promotional register might waive an exclamation mark gate. A waive list that names a hard gate is ignored for that gate, and the report says so. This is what stops a rule being turned off by asking nicely.

### Notes from running this

- Measure length per block for multi-part content. A total length check passes threads that have one block over the limit.
- Check capitalization on the first token only, and only when that token starts with a letter. A line that opens with a price or a count has no first letter to judge. The gate should pass it, not skip ahead and judge the first word that follows.
- A single spaced dash is usually a sentence break. A pair of dashes around a clause is a parenthetical. A repair that treats both the same way produces broken sentences, so handle the pair first.
- `untraced-number` needs the source material passed in with the copy. With no source, report the gate as "not run", not as a pass.

## Output template

```
# Gate report: [content id or first 6 words]

Rules file: [path, for example copy-gates.yml] | Run by: [script name / by hand as a checklist]
Type: [post / thread / email / ...] | Gates run: [n] | Self test: [passed / failed]
Waived: [gate names, or "none"] | Waive requests ignored: [hard gates named, or "none"]

Result: [BLOCKED / PASSED WITH WARNINGS / PASSED]

## Hard failures
| Gate | Offending text | Position | Repairable in code |
|------|----------------|----------|--------------------|

## Warnings
| Gate | Offending text | Position |
|------|----------------|----------|

## Not run
[gate]: [reason, for example "no source material supplied"]

## Repairs applied
[gate]: [what changed] (gates were run again after repair: [yes / no])
```

## What breaks this

- **Asking a model to enforce a mechanical rule.** It will follow the rule most of the time. Code follows it every time.
- **Every gate set to block.** Good drafts get discarded over trivial, fixable problems.
- **No self test.** A regex with a typo passes everything in silence.
- **Taste dressed up as a gate.** "Hook is weak" is not a gate. If two careful people could disagree, it belongs with the grader.
- **Reporting "not run" as "passed".** A gate with missing inputs has told you nothing.
- **Hard gates that can be waived.** Then they are soft gates.

## Example

Rules file (`copy-gates.yml`): banned phrases "game changer" and "unlock", 280 characters per post, at most 1 call to action. Source material says the test covered 40 loaves.

Copy: "This oven trick is a game changer. We tested 50 loaves. Sign up here. Follow for more."

Report: BLOCKED. Hard failures: `banned-phrase` ("game changer") and `untraced-number` ("50", source says 40). Warning: `cta-count` (2 asks, limit 1). Neither hard failure can be repaired in code, so the copy goes back to the writer with the two gate names and the warning attached.
