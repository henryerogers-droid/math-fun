---
name: youtube-skill
description: Turn a YouTube video into a summary, key points, quotes, and ready-to-use content. Use when the user shares a YouTube link or asks to summarize, analyze, or repurpose a video, hearing, webinar, or interview.
---

# YouTube Skill

Use this skill when the user gives a YouTube URL or asks about a video.

## Step 1: Get the content

1. Pull the video title, channel, publish date, and length.
2. Get the transcript. Try, in order:
   - The page itself (Firecrawl scrape of the video URL).
   - A transcript the user pastes in.
3. If no transcript is available, say so in one line. Do not guess at what was said.

## Step 2: Pick the output

Ask nothing. Infer the output from the request. Default to the Standard Summary.

### Standard Summary
- **Title, channel, date, length**
- **Bottom line:** two sentences.
- **Key points:** 5 to 8 bullets. Short sentences. Active voice.
- **Notable quotes:** up to 3. Exact words only, with timestamps.
- **Action items or follow-ups:** only if they exist.

### Policy and Hearing Brief
Use for legislative hearings, agency meetings, and public comment.
- Bill numbers, agencies, and speakers named
- Positions by stakeholder (support, oppose, neutral)
- Votes, amendments, and next steps
- Why it matters for California clients

### Content Repurposing
Use when asked for posts, emails, or talking points.
- LinkedIn post (under 150 words)
- Short email draft
- Three talking points for a client call

## Style rules

- Friendly, familiar, slightly professional tone.
- Short sentences. Active voice.
- No em dashes. No stock AI phrasing.
- Put quotation marks only around exact transcript words.
- Cite timestamps like [12:45] for every claim that matters.

## Guardrails

- Never state what a speaker said without transcript support.
- Never send, post, or publish anything. Drafts only. Henry reviews and approves first.
- Flag anything that looks outdated, one-sided, or unverified.

## Output

Deliver ready to use. Keep review burden low. End with one line offering the most useful next step.
