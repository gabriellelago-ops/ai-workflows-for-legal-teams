# Workflow: Email Thread Summary

**Use when:** you are taking over a request, covering for a colleague, or need to brief an attorney on a long back-and-forth.

**Time:** about 3 minutes instead of 20.

## Steps

1. Copy the thread (oldest to newest). Replace client names and identifiers with placeholders unless your tool is approved for them.
2. Run the prompt below.
3. Open the original thread and check every decision and date the summary lists.

## Prompt

```text
Summarize the email thread below for a legal team member who is taking it over.

Use exactly these sections:
1. In one sentence: what this thread is about and where it stands now.
2. Decisions made: who decided what, and when. Quote the exact words for any commitment or deadline.
3. Open questions: what is still unanswered, and who is expected to answer.
4. Deadlines: every date mentioned, what it is for, and whether it has passed.
5. Next step: the single most useful thing the new owner should do first.

Rules:
- Use only what is in the thread. If something is unclear, say so.
- Do not give legal advice or assess the merits.
- If people in the thread disagree, show both positions.
- Keep the whole summary under 250 words.

Thread:
"""
[paste thread here]
"""
```

## What to check

- Every deadline matches the original email, including the time zone.
- "Decisions made" lists only actual decisions, not suggestions.
- Nothing from attachments is described unless you pasted it.
