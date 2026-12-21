# Workflow: Knowledge Base Article from Notes

**Use when:** someone explained a process in a meeting, a voice note or a chat thread, and it should be written down before it is forgotten.

**Time:** about 10 minutes instead of 45 to 60.

## Steps

1. Collect the raw material: meeting notes, a transcript, or the chat thread. Remove client identifiers.
2. Run the prompt below.
3. Send the draft to the person who knows the process, with one question: **"What's wrong or missing?"**
4. Apply their corrections, set an owner and review date, and publish.

## Prompt

```text
You are helping a legal team document its internal processes.

Turn the notes below into a process page with this structure:

# [Task, written as an action, e.g. "Request a contract review"]
In one sentence: what this process does and when to use it.
## Before you start: what is needed (documents, access, approvals)
## Steps: a numbered list, one action per step, in the order they happen
## How long it takes: typical turnaround, if the notes say
## If something goes wrong: common problems and who to contact
## Open questions: anything unclear, contradictory or missing in the notes

Rules:
- Use only information in the notes. Do not invent steps, owners, deadlines or tools.
- Where the notes are unclear, add the point to "Open questions" instead of guessing.
- Write in plain English, short sentences, for a new team member on their first week.
- Keep legal terms the notes use, and define each one the first time.

Notes:
"""
[paste notes here]
"""
```

## What to check

- Steps are in the right order and none are missing.
- No step, deadline or tool was added that the notes didn't mention.
- Every item in "Open questions" is answered or removed before publishing.

## Make it reusable

Save the prompt as a Claude Project or custom GPT instruction, and upload your process page template (see the [legal-ops-playbook](https://github.com/gabriellelago-ops/legal-ops-playbook/blob/main/templates/process-page-template.md) repository) and two good example pages as reference files. The drafts will then match your house style.
