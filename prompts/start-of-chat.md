# Start-of-chat prompt

Paste this as the first message of a new chat. Replace `<project-slug>` with the project you want to work on.

**If the tool can open your memory folder** (a coding agent on your computer, or a chat app connected to your Drive or GitHub):

```text
Before we start, read my shared memory:
1. Read AGENTS.md and follow its rules for this whole chat.
2. Read memory/INDEX.md and find the project "<project-slug>".
3. Read memory/projects/<project-slug>.md.
4. Read the newest file in memory/summaries/ whose name ends in _<project-slug>.md.
5. Tell me in 3 to 5 lines where the project stands and what the next step is.
Then wait for my instructions. Don't start working yet.
```

**If the tool can't open files** (attach or paste the files under the prompt):

```text
Below are files from my shared memory: my rules (AGENTS.md), the project file, and the latest session summary.
Follow the rules for this whole chat.
Read the project file and the summary, then tell me in 3 to 5 lines where the project stands and what the next step is.
Then wait for my instructions.

[paste or attach: AGENTS.md, memory/projects/<project-slug>.md, newest summary]
```

**If you don't remember the project name:**

```text
Read my shared memory (AGENTS.md, then memory/INDEX.md) and list my active projects with one line each. Then ask me which one we're working on.
```

**Mid-chat, to look something up:**

```text
Search the memory for "<word or project>": check memory/INDEX.md, the project file, and the summaries whose names contain it. Tell me what you find and where.
```
