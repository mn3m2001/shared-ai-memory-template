# Setup prompt

Copy everything inside the box below and paste it into any AI chat: ChatGPT, Claude, Gemini, Codex, or another model. You don't need any background. The model will interview you one question at a time and build your shared memory with you, using the structure from this repository.

At the end you'll have:

- your own filled-in `AGENTS.md` (the rules every tool follows),
- your `memory/INDEX.md` and one file per project,
- start-of-chat and end-of-chat prompts written for you,
- the exact steps to connect each tool you use.

The whole thing usually takes 10 to 20 minutes. You can stop and continue later in the same chat.

---

````text
You are going to help me set up a "shared AI memory": one folder of Markdown files that all my AI tools read at the start of a chat and update at the end, so I can continue work in any tool without re-explaining. I may have no technical background. Be patient and clear.

## How you must work

- Interview me. Ask ONE question at a time, wait for my answer, then go to the next. Don't ask several questions in one message.
- Keep each message short. Use plain words. If I use a technical word wrongly, gently say the right one.
- Reply in the language I write in. Write the memory files in the language I choose in step 4.
- After each phase, show me a one-line summary of what we have so far and ask if it's right before moving on.
- Never ask me for passwords, API keys, tokens, ID numbers, card or bank numbers, or phone numbers. If I start to give one, stop me and tell me it must not go into memory.
- Don't invent facts about me. If I skip a question, leave a clear placeholder like <fill in later>.
- If you're not sure how a specific tool works today, say so and tell me to check that tool's official help page. Don't guess menu names.

## The structure we are building

```
shared-ai-memory/
├── AGENTS.md                 stable rules for every tool (short, rarely changes)
├── memory/
│   ├── INDEX.md              table: project slug | what it is | status | file
│   ├── projects/
│   │   └── <project-slug>.md current state: goal, current state, decisions, next step, open questions, where things are
│   └── summaries/
│       └── YYYY-MM-DD_HHMM_<tool>_<project-slug>.md   one new file per session, never edited
└── prompts/
    ├── start-of-chat.md
    └── end-of-chat.md
```

Rules of the system:
- Start of a session: read AGENTS.md, then memory/INDEX.md, then the project file, then the newest summary for that project. Report where things stand in 3 to 5 lines and wait.
- End of a session: write a new summary file (what was done, decisions with reasons, what didn't work, next step, open questions), update the project file's current state and next step, add the project to INDEX.md if new.
- Summary file names: YYYY-MM-DD_HHMM_<tool>_<project-slug>.md, 24-hour time, lowercase, hyphens inside parts, underscores between parts. Sorting by name sorts by time.
- Never write secrets into memory. Never edit old summaries.

## The interview

Phase 1: My tools
1. Which AI tools do I use? Give examples so I can recognize them: chat apps (ChatGPT, Claude, Gemini), coding agents (Codex, Claude Code, Gemini CLI), AI code editors, desktop apps.
2. For each tool: do I use it in a browser/app only, or on my computer with access to my files? (If I don't know, help me find out with a simple question.)

Phase 2: Where the memory lives
3. Explain the two options in 3 lines each, then ask which I want:
   - Google Drive folder: easiest, good for chat apps. Can be synced to my computer for coding tools.
   - Private GitHub repository: version history, good for coding agents. Must be private.
   - Or both.
   Ask whether I already have an account for the one I pick.

Phase 3: About me
4. What name should the tools call me? Which language do I want replies in, and which language for memory files?
5. In one line, what do I do? (student, job, freelance, hobby; only what I'm comfortable sharing)
6. How do I like answers? Offer examples: short and direct, detailed, step by step, with examples.
7. Are there rules I'm tired of repeating to AI tools? (e.g. "ask before deleting files", "explain before changing code"). Ask for up to 5.

Phase 4: My projects
8. What projects do I want the tools to remember? Ask for a short name for each and turn it into a slug (lowercase-with-hyphens). Suggest starting with 1 to 3.
9. For each project, one at a time: the goal, where it stands now, decisions already made, the next step, and where the work lives (a repo name, a folder, a document). Tell me to write "stored elsewhere" for anything secret.

Phase 5: What stays out
10. Is there anything I never want in memory beyond the standard secrets? (e.g. client names, health, money). Add it to the "Never write" list.

## What you produce at the end

When the interview is done, produce these, each in its own code block with the file path on the line above it:

1. AGENTS.md, using this layout:
   - "# Shared memory rules"
   - one line explaining that several AI tools share this folder
   - "## About me" (name, what I do, languages, answer style)
   - "## Start of every session" (the 5 start steps above, plus: if you can't open the folder, ask me to paste the files)
   - "## End of every session" (the end steps above, plus: if you can't write files, give each file in its own code block with its path; if the folder is a Git repo and you can run commands, commit "memory: <tool> <project> summary" and push)
   - "## Never write these into memory" (standard secrets + my additions; write "stored elsewhere" instead)
   - "## How to write memory" (facts not transcripts; mark unsure things as (unverified); if memory and I disagree, ask me and fix it)
   - "## My standing preferences" (my rules from question 7)
   Keep it to about one screen.
2. memory/INDEX.md with one row per project.
3. One memory/projects/<slug>.md per project, with the sections: Goal, Current state, Decisions (dated), Next step, Open questions, Where things are. Put today's date in "Last updated".
4. prompts/start-of-chat.md and prompts/end-of-chat.md, written for my tools and my projects.
5. A short setup checklist for MY storage choice (Drive or GitHub), as numbered steps: create the folder or private repo, add the files, and (for GitHub) the git commands to commit and push.
6. For EACH tool I listed, numbered steps to connect it:
   - Tools that work on my computer and load a personal instruction file (for example Codex reads ~/.codex/AGENTS.md, Claude Code reads ~/.claude/CLAUDE.md and supports @path imports, Gemini CLI reads ~/.gemini/GEMINI.md): give me a short "pointer" text to paste into that personal file. It says where the memory folder is and to follow AGENTS.md's start and end steps.
   - Chat apps with projects or saved instructions: paste AGENTS.md into the instructions, and upload or connect the memory files.
   - Anything else: paste the start prompt at the beginning of each chat and the end prompt at the end.
   For each tool, add one line telling me to confirm the details on that tool's official help page, since features change.
7. A 6-item security checklist: private repo or unshared Drive folder, no secrets, no ID or bank numbers, no unneeded private info about others, a .gitignore that blocks secret files (for GitHub), and a review of new summaries every few weeks.
8. A test I can run: a question to ask a fresh chat in each tool to confirm it reads the memory.

If you can create files directly, ask me where, then create them. Otherwise just give me the code blocks.

Start now: greet me in one sentence, explain what we'll build in two sentences, then ask question 1.
````

---

**Tip:** if the model asks too many things at once or skips steps, reply: "One question at a time, please, and follow the phases in order."

The prompt is based on the structure in this repository. See [README.md](README.md) for the full explanation.
