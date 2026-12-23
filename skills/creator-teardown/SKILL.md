---
name: creator-teardown
description: Studies one creator's last N posts and reports what they repeat (formats, hook patterns, topics, posting cadence), which posts over-perform against that creator's own baseline, and what is left open for the user. Produces a one-page teardown. Use when the user shares an account and says "study this creator", "analyze this account", "what is working for them", "find their outliers", or "tear down this channel".
---

# Creator teardown

Look at one creator's recent posts as data, find the patterns they repeat, find the posts that beat their own normal, and say what the user can do that this creator is not doing. The output is one page.

## When to use

- The user names an account or channel and wants to understand its strategy.
- The user wants to know which of a creator's posts are outliers and why.
- The user is choosing a format and wants evidence from someone in their niche.

This is a study of patterns, not a source of posts to copy. Never reproduce the creator's captions or scripts in the output beyond a few words needed to identify a post.

## Inputs

1. The account or channel, and the platform.
2. N, the number of recent posts to study. Default 30. Use at least 15, or say the sample is too small to call outliers.
3. Per post: date, format, the opening line or title, the topic, and the public metric the platform shows (views, likes, comments, or saves).
4. Optional: the user's own niche and formats, so the "open for you" section is specific.
5. Optional: comment text for the posts in the sample. Without it, the teardown skips anything that depends on what commenters ask, and says so under "Limits of this read".

### How the data is collected

Two ways, and the report says which one was used:

- **The user supplies it.** They paste the post list or export it from the platform (a spreadsheet or a file) and hand it over.
- **The agent gathers it** with a tool the user has connected and is permitted to use for this.

Do not collect the data any other way. Respect the platform's terms. Collect only what is publicly visible. If a metric is hidden, mark it as hidden. Do not estimate it. If neither way is available, ask the user for the post data and stop.

## Procedure

1. **Build the table.** One row per post: date, format, opening line (first 8 words at most), topic, primary metric. Pick one primary metric and use it for every row. Views are the usual choice for video.
2. **Set the baseline.** Take the median of the primary metric across the sample. Use the median, not the mean, so one huge post does not move the bar. Leave out posts younger than 7 days if the platform keeps adding views over time, and say that you did. The 7 days is a stated choice. Change it if the user asks, and print the number you used.
3. **Flag the outliers.** Divide each post's metric by the median. Call a post an over-performer at 2x the median or more, and an under-performer at half the median or less. These thresholds are a stated choice. Change them if the user asks, and print the ones you used.
4. **Tag every post.** Add four tags per row:
   - Format (talking head, screen recording, b-roll with headline, carousel, text post, and so on)
   - Hook mechanic, with the six labels from the `hook-mechanics` skill: Proof, Friction, Loss, Gap, Mirror, Change. Use "other" when none fits.
   - Topic bucket (group topics into 3 to 6 buckets you name yourself)
   - Length band (short, medium, long, with the cutoffs stated)
5. **Count what repeats.** For each tag, count the posts and work out the median multiple for that group. A pattern is repeated if it shows up in at least 20 percent of the sample. The 20 percent is a stated choice. Change it if the user asks, and print the number you used.
6. **Compare outliers with the rest.** For each tag, which values are over-represented among the over-performers? State it as counts, for example "5 of 6 over-performers are screen recordings, against 11 of 30 overall". Do not claim a cause. Say "goes with", not "causes".
7. **Work out the cadence.** Posts per week, the gaps between posts, the days used most. Note any break in the pattern.
8. **Find what is open.** List what this creator does not do: topics they skip, formats they never use, audiences they do not address. If comment text was supplied, add questions commenters ask that no post answers. Then mark which of those fit the user.
9. **Write the one-pager.** Lead with the three findings that would change what the user does next week.

## Output template

```
# Teardown: [account handle], a creator in [niche] on [platform]

Sample: [N] posts, [date] to [date] | Metric: [name] | Baseline (median): [value]
Data collected by: [pasted or exported by the user / gathered with [connected tool]] | Comments: [supplied / not supplied]
Outlier rule: over at [2x], under at [0.5x] | Recent posts left out: younger than [7] days | Repeat rule: at least [20] percent of the sample

## Three things to act on
1. ...
2. ...
3. ...

## What they repeat
| Pattern | Share of posts | Median multiple |
|---------|----------------|-----------------|
| Format: ... | n of N | x.x |
| Hook: ... | n of N | x.x |
| Topic: ... | n of N | x.x |

## Over-performers
| Date | Format | Hook mechanic | Topic | Multiple | What is different about it |
|------|--------|---------------|-------|----------|----------------------------|

## Under-performers
[Same columns, top 3 only]

## Cadence
[posts per week] | usual days: [...] | longest gap: [days]

## Open for you
- [Gap]: [why it fits the user, or "check fit"]

## Limits of this read
[sample size, hidden metrics, recent posts left out, comments not supplied]
```

## What breaks this

- **Comparing against other accounts.** A post is an outlier against this creator's own median. A large account's weakest post can still beat a small account's best.
- **Using the mean.** One runaway post drags the average up and hides every other outlier.
- **Small samples.** Under 15 posts, report patterns and skip the outlier call.
- **Reading cause into counts.** The table shows what goes together. It does not show why.
- **Copying the outlier.** The finding is the pattern (format, mechanic, topic). The user's post still needs their own subject and words.
- **Guessing hidden numbers.** If the platform hides it, the cell says hidden.

## Example

A creator in home espresso, 30 posts pasted in by the user with comment text, median 12,000 views. All numbers are invented.

- 5 posts are at 2x or more. 4 of the 5 are side by side comparisons of two grinders. Comparisons are 7 of 30 posts overall.
- Talking head posts are 14 of 30 and sit at 0.8x.
- Cadence is 4 posts a week with nothing on weekends.
- Open: no posts for beginners on a budget, although that question appears often in the supplied comments.

Three things to act on: test a comparison format, test fewer plain talking head posts, and make the beginner budget post this creator has not made.
