# End-of-chat prompt

Paste this before you close a chat, or when you're about to hit a usage limit. Replace `<tool>` and `<project-slug>`.

```text
We're stopping here. Update my shared memory:

1. Create a new summary file:
   memory/summaries/YYYY-MM-DD_HHMM_<tool>_<project-slug>.md
   Use today's date and the current 24-hour time. Follow memory/summaries/TEMPLATE.md:
   what was done, decisions made (with reasons), what didn't work, next step, open questions.
   Facts only, no transcript, under 40 lines.

2. Update memory/projects/<project-slug>.md:
   rewrite "Current state" and "Next step", add any new decisions with today's date,
   and set "Last updated" to today and <tool>.

3. If this project isn't in memory/INDEX.md yet, add one line for it.

Rules:
- Never write passwords, API keys, tokens, phone numbers, ID or card numbers, or other secrets. Write "stored elsewhere" instead.
- Don't edit or delete any older summary.
- Mark anything you're not sure of as (unverified).
- If you can't write files, give me the full content of each new or changed file in its own code block, with its path on the line above, so I can save them myself.
- If the folder is a Git repository and you can run commands, commit with the message "memory: <tool> <project-slug> summary" and push.
```

**Quick version** (when the tool already has `AGENTS.md` loaded):

```text
Update the memory for <project-slug> following the end-of-session rules in AGENTS.md.
```
