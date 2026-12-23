---
name: post-grader
description: Grades a draft social post with a reviewer that did not write it. Runs a cold reader check first, scores a rubric with stated weights, applies automatic fails, and returns a scorecard with up to three quoted fixes. Used to rank and improve drafts, not as a pass bar. Use when the user pastes a draft and says "grade this post", "is this any good", "score these drafts", "rank these", or "what is wrong with this draft", or when a writing step needs an independent check before a human sees the draft.
---

# Post grader

Score a draft post and say what to fix. The grader does not write or rewrite. It reads, scores, and points at specific lines.

Three ideas hold this together:

1. **The writer never grades their own draft.** Whoever wrote it, person or agent, knows what it was meant to say and scores the intention. Grading is done by a separate reviewer with no view of the writing session.
2. **Read cold first.** Before loading any brand context, read the post the way a stranger would.
3. **Rank, do not gate.** The score is a prediction. Use it to order drafts and to find fixes. Do not treat a fixed number as proof a post will work.

## When to use

- The user pastes a draft and asks for a grade.
- A batch of drafts needs ranking before a human reviews them.
- A writing workflow needs an independent check between drafting and approval.

If the grader is running in the same session that wrote the draft, say so in the output and recommend a fresh reviewer. When working as an agent, hand grading to a new subagent that receives the post text, the platform, this skill, and the style guide and facts file if they exist. It receives nothing from the writing session. The subagent reads the style guide and facts file only after it has finished the cold reader check.

## Inputs

1. The post text, and any text that appears on an attached image.
2. The platform and its limits.
3. Optional: the user's style guide, banned phrases, and a facts file (true numbers, stories, and claims the user stands behind).

## Procedure

1. **Cold reader check.** Before reading any brand or context file, read only the post. Write down:
   - In one sentence, what is this post saying or claiming?
   - Why would the intended reader care?
   - Any word, number, or name that cannot be understood without outside context.

   If you cannot answer the first two in plain words, or the third list contains something that blocks the point, the post fails the cold reader check. A list or framework also fails if its steps are only labels with no reason given.
2. **Load context.** Now, and not before, read the style guide and facts file, if they exist.
3. **Check the automatic fails.** Any one of these fails the draft, whatever its score:
   - It failed the cold reader check.
   - It states a checkable fact that is not in the facts file or the supplied source. A checkable fact is a number, a named entity (a person, company, product, or place), an outcome, or a quote. Minor color details (a pronoun, an everyday object in a scene) are not checkable facts. They never trigger this fail and they are not penalized in the score. If there is no facts file, list each checkable fact as "unverified" instead of failing.
   - It attacks a named person. Strong feeling aimed at a problem is fine.
   - It breaks a hard rule in the user's style guide.
4. **Score the rubric.** Score each dimension from 1 to 10. Give a one-line reason for any score under 8.

   | Dimension | Weight | What to look for |
   |-----------|--------|------------------|
   | Opening | 30% | Does the first line give a reason to read the second? Does it still work if the feed cuts it off early? As a rough guide, about the first 200 characters show on LinkedIn and about the first 125 on Instagram. These numbers are approximate and they change, so check the platform. |
   | Clear to a stranger | 25% | Uses the cold reader answers. One idea, no undefined terms, a reader can repeat the point back |
   | Specific and true | 20% | Concrete details in place of general claims. Score how concrete the draft is. An untraced checkable fact is an automatic fail (step 3), so do not also lower this score for it. Minor color details need no source |
   | Point of view | 15% | Says something a reader could agree or disagree with. Sounds like this author per the style guide. When there is no style guide, score the first clause only |
   | Fit for the platform | 10% | Length, layout, and one clear ask (or none) suited to where it will be posted |

   The weights are a stated choice, not a measured law. If the user supplies their own weights, use those and print them.
5. **Do the math in the open.** Overall score is the weighted sum. Show the arithmetic. Do not round up. Count characters with code, not by eye.
6. **Write up to three fixes,** in order of how much each would raise the score. For each: quote the exact line, say what it costs the post, and give a specific instruction or replacement line. "Make the opening stronger" is not a fix.
7. **Return the scorecard.** Do not rewrite the whole post.

### When grading in a loop

- After the writer applies fixes, grade again with a **new** reviewer.
- Cap rewrites (3 is a sensible default).
- Keep the **best scoring** version, which is not always the last one. Break ties in favor of the version with fewer unverified claims.
- Drop any draft with an automatic fail that survives the rewrites, and log why.
- Rank what remains by best score and hand the ranked list to the human.

### Calibration

Every few weeks, put the grader's scores next to real results for the posts that went out. If high scores do not go with better results, change the weights and write down what changed and why. Real results outrank the rubric.

## Output template

```
# Grade: [X.XX] / 10    [AUTOMATIC FAIL: reason]  (omit if none)

Graded by: [separate reviewer / same session as writer (less reliable)]
Platform: [...] | Characters: [n] of [limit]

## Cold reader
1. Claim: [one sentence]
2. Why care: [one sentence]
3. Cannot decode: [list, or "nothing"]
Result: [pass / fail]

## Scores
| Dimension | Weight | Score | Note |
|-----------|--------|-------|------|
| Opening | 30% | x | ... |
| Clear to a stranger | 25% | x | ... |
| Specific and true | 20% | x | ... |
| Point of view | 15% | x | ... |
| Fit for the platform | 10% | x | ... |

Math: (0.30 × a) + (0.25 × b) + (0.20 × c) + (0.15 × d) + (0.10 × e) = [X.XX]

## Claims
| Claim | In facts file / unverified |
|-------|----------------------------|

## Fixes, biggest first
1. Line: "[exact quote]"
   Cost: [...]
   Fix: [...]
```

## What breaks this

- **Self grading.** The writer scores what they meant, not what is on the page. Use a reviewer with no view of the drafting.
- **Reading context before the post.** Once you know the back story you cannot read as a stranger.
- **A fixed pass mark.** Drafts get tuned to the rubric instead of to readers. Rank and calibrate.
- **Keeping the last rewrite by default.** Rewrites can make a draft worse. Keep the best.
- **Generous scores.** An inflated grade costs more time than an honest low one.
- **Vague fixes.** No quoted line means the writer has nothing to act on.

## Example

Draft: "Consistency is everything in baking. Here is my framework: Measure. Rest. Bake."

Cold reader: the claim is that consistency matters. Why care: unclear. Cannot decode: what "Rest" means here. The list is labels only. Result: fail.

Scores: Opening 4, Clear to a stranger 3, Specific and true 3, Point of view 4, Fit 7. Math: 1.20 + 0.75 + 0.60 + 0.60 + 0.70 = 3.85. Automatic fail: cold reader.

First fix: Line: "Measure. Rest. Bake." Cost: three labels teach nothing. Fix: give each step its reason, for example what goes wrong when the dough is not rested.
