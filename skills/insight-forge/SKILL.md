---
name: insight-forge
description: Turns one long video or podcast into a bank of short, teachable posts, where every point traces to a real quote and timestamp in the transcript and nothing is invented. Produces takeaway threads and standalone posts as candidates for review, with a dry run by default. Use when the user shares a video link or transcript and says "forge this", "pull insights from this video", "make posts from this", "turn this into content", or "add this to the bank".
---

# Insight forge

Take a video someone made and turn what it teaches into posts the user can share as "here is what I learned". The aim is to teach: posts worth saving and passing on. One video should give up to about 10 candidates, a mix of threads and standalone posts, which go into a content bank for the user to pick from.

## The one rule that matters most

**Every point must trace to a real line in the transcript. Never invent a number, a statistic, or a claim the speaker did not say.**

For each insight, capture the source quote and its timestamp. That pair is the anchor. If the video does not give a number, the post does not have one. This is what keeps "what I learned today" honest.

## When to use

- The user shares a video or podcast and wants posts from it.
- The user is building a backlog of teaching posts from sources in their niche.

Do not use it to republish a video's script. The posts are the user's own words about what they learned, with the source credited in the first post and in the record.

The user is responsible for having the right to use the source material and for following the terms of the platform it comes from and the platform they post on.

## Inputs

1. A video or podcast link, or a transcript with timestamps.
2. The platform and its length limit.
3. Optional: the user's style guide, the register for this batch (calm or loud), and the list of hooks already used, so they are not repeated.

## Procedure

1. **Fetch the transcript.** Use the captions track where one exists (a caption downloader such as `yt-dlp` can pull it with no audio download). Fall back to speech to text only if the user agrees. Keep the timestamps. If there are no captions and no transcript, stop and say so.
2. **Record the source.** Title, speaker or channel, link, and length. The full record is stored with each candidate. The speaker or channel name and the video title also go in the first post of each candidate as a plain credit (see the credit rule below).
3. **Mine the insights.** Read the whole transcript. List each point that teaches something a reader could use: a method, a number the speaker gave, a mistake to avoid, a rule of thumb. For each one, copy the supporting quote and timestamp. Skip filler, stories with no lesson, and sponsor reads.
4. **Rank them.** Favor points that are specific, that someone could act on today, and that fit the user's audience. Drop anything you cannot anchor to a quote.
5. **Write the candidates.** Up to about 10, in two shapes:
   - **Takeaway thread.** An opening post that credits the source and gives the count ("5 things I learned from [speaker or channel]'s talk [video title]"), then one post per point. Each video should give at least one of these.
   - **Standalone post.** One insight, complete without the others, with the same plain credit in it.
   Write in the user's voice. Restate the idea in fresh words. Do not copy the speaker's sentences.
6. **Check each candidate against its anchors.** Every number and every factual claim in the post must appear in one of its quotes. If it does not, cut it or fix it.
7. **Run the integrity rules** (below). Then run any house copy gates the user has.
8. **Check for repeats.** Compare each opening line with the list of hooks already used. Rewrite any that repeat.
9. **Write the review document.** Dry run is the default: nothing is saved to the bank. The user reads the review document, checks the insights against the video, and then says which to bank.
10. **Bank on request.** Save the approved candidates to wherever the user keeps their backlog (a database, a spreadsheet, a folder of files), each with its full source record. Add their opening lines to the used hooks list.

## Integrity rules that stay on in every register

Register changes tone. These do not change.

- **No invented numbers or claims.** Trace every point to a transcript quote.
- **Anonymize third parties.** No names of private people or of the user's clients. When the speaker tells a story about a client or a company, say "a company the speaker worked with". Never retell the speaker's story as the user's own experience.
- **Credit the source in the first post.** The default is a plain credit: the speaker or channel name and the video, written as ordinary text in the first post of every candidate (the opening post of a thread, or the standalone post itself). Leave it out only if the user asks.
- **No tagging real people** in the post text unless the user asks. The credit names the source in plain text. It is not a tag or a mention.
- **The full source goes in the record.** Source title, speaker or channel, link, quotes, and timestamps are stored with every candidate.
- **House punctuation and banned phrases** from the user's style guide apply as written.

Length and capitalization only warn. The user can trim.

## Register

Ask once per batch, or read it from the user's settings.

- **Calm:** plain statements, no emoji, no capitals for emphasis.
- **Loud:** emoji, exclamation marks, capitals for emphasis, and strong opening lines are allowed. Claims stay specific and sourced. Loud changes how a claim is said, never what is claimed: each one still needs its anchor quote.

Tag every candidate with its register so results can be compared later.

## Output template

```
# Insight forge review: [video title]

Source: [channel or show] | [link] | Length: [h:mm] | Transcript: [captions / speech to text]
Register: [calm / loud] | Candidates: [n] | Ready to bank: [n] | Mode: DRY RUN

## Candidate 1: [thread / standalone]
[post text, or numbered posts for a thread]

Anchors:
- "[quote]" at [timestamp]
- "[quote]" at [timestamp]
Credit in first post: [the credit line as written / left out at the user's request]
Checks: anchors [pass / fail] | integrity [pass / fail] | repeat hook [no / yes] | warnings: [...]

## Dropped
- [insight]: [reason, for example "no supporting quote"]

## Caveat
[one honest note: a weak insight, an approximate timestamp, a section with poor captions]
```

After a run, tell the user four things: where the review document is, how many candidates there are and how many are ready to bank, one honest caveat, and one clear next question.

## What breaks this

- **Paraphrase that adds a number.** "Most people" becomes "80 percent" somewhere in the rewrite. Step 6 exists to catch it.
- **Auto captions trusted blindly.** Names and numbers are where captions fail most. If a number looks odd, flag it in the caveat.
- **Banking before review.** The dry run is the point. Someone checks the insights against the video before anything is saved.
- **Reposting the speaker's words.** The value is the user's own restatement, with credit to the source.
- **Ten posts from a thin video.** If the video has four real insights, return four.
- **Claiming a feature that is not there.** If the source has no captions and speech to text is not set up, say so and stop.

## Example

Source: a 50 minute talk on home coffee roasting, titled "Roasting Without Guesswork", from a channel called Kettle Lane. The title and channel are invented for this example.

Anchor: "I stop the roast about ninety seconds after first crack" at 18:42.

Standalone candidate (calm): "A small roasting rule I picked up from Kettle Lane's talk Roasting Without Guesswork: time from first crack, not from the start. The speaker stops about 90 seconds after. Easier to repeat than watching color."

Thread opening post (calm): "4 things I learned from Kettle Lane's talk Roasting Without Guesswork."

Dropped: "Light roasts have more caffeine". The speaker raised it as a question and never answered it, so there is no anchor.
