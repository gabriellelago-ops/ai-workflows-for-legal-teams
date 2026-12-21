# Workflow: FAQ from Client Questions

**Use when:** the team answers the same client questions over and over, by email, phone or social media comments.

**Time:** about 30 minutes to turn a month of questions into a reviewed FAQ draft, instead of several hours.

## Steps

1. Export or copy a month of client questions (emails, form submissions, comments). Remove names and identifiers.
2. Run the prompt below.
3. An attorney reviews and corrects every draft answer.
4. Publish the approved answers in the knowledge base and use them as templates for replies.
5. Repeat monthly. Questions that keep growing are candidates for a video, a web page or an automation.

## Prompt

```text
Below is a list of questions clients sent to a law firm. Build a draft FAQ.

1. Group questions that ask the same thing, even if worded differently.
2. Sort the groups by how many questions they contain, largest first.
3. For each group, give:
   - The question, written the way clients actually ask it
   - Number of questions in the group
   - Two or three original wordings, as examples
   - A draft answer of up to 100 words in plain language
   - "Needs attorney input" if the answer depends on the client's specific facts

Rules:
- Draft answers give general information only, never advice for a specific person.
- Do not state deadlines, fees or processing times as facts; write [CHECK: current fee] or [CHECK: current processing time] instead.
- If a question is unclear, put it under "Could not group" at the end.

Questions:
"""
[paste questions here, one per line]
"""
```

## What to check

- Groups really ask the same thing; split any that don't.
- Every `[CHECK: …]` is filled from the official source.
- Answers that depend on facts point the reader to a consultation instead of answering.
