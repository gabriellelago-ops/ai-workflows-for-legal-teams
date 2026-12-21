# Workflow: Plain-Language Rewrite

**Use when:** a client letter, FAQ, form instruction or web page is accurate but hard to understand.

**Time:** about 10 minutes instead of 40, plus attorney review.

## Steps

1. Paste the original text. Note who will read it (for example: "a first-time visa applicant who reads English as a second language").
2. Run the prompt below.
3. Compare the rewrite with the original, sentence by sentence, using the change list the prompt produces.
4. An attorney confirms the legal meaning is unchanged before it is used.

## Prompt

```text
Rewrite the text below in plain language for this reader: [describe the reader].

Goals:
- About an 8th-grade reading level.
- Sentences under 20 words. Active voice. "You" for the reader.
- Answer first: start with what the reader needs to know or do.
- Use headings and numbered steps where they help.

Rules:
- Keep the legal meaning exactly the same. Do not add, remove or soften any obligation, deadline, condition or warning.
- Keep official names of forms, agencies and documents, and explain each one in a few words the first time.
- If a sentence cannot be simplified without changing its meaning, keep it and mark it with [ATTORNEY CHECK].

After the rewrite, add a section "Changes made" listing every place where you reorganized, merged or dropped wording, so a reviewer can confirm nothing changed in meaning.

Text:
"""
[paste text here]
"""
```

## What to check

- Every deadline, condition and warning from the original is still there.
- Nothing became a promise ("we will", "you will get") that wasn't one before.
- Every `[ATTORNEY CHECK]` is resolved.
