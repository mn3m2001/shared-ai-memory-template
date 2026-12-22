# Shared AI Memory

![Shared AI Memory: one memory folder for every AI tool](assets/mn3m-ai-memory-linkedin.png)

One memory folder that all your AI tools read from and write to, so you can stop a piece of work in one tool and pick it up in another without explaining everything again.

It is plain Markdown files in a folder. No server, no database, no paid service. You keep the folder in Google Drive or in a private GitHub repository (or both), and each tool reads it at the start of a chat and adds a short summary at the end.

By Abdelmonem Mohamed ([mn3m2001](https://github.com/mn3m2001)).

> **Fastest way to start:** open [`PROMPT.md`](PROMPT.md), copy the prompt inside it, and paste it into any AI chat (ChatGPT, Claude, Gemini, Codex, and so on). The model will ask you a few questions, one at a time, and walk you through building your own shared memory with this structure.

---

## Contents

1. [The problem](#the-problem)
2. [The idea](#the-idea)
3. [How the files are organized](#how-the-files-are-organized)
4. [Quick start: Google Drive](#quick-start-google-drive)
5. [Quick start: GitHub](#quick-start-github)
6. [Point each tool at the memory](#point-each-tool-at-the-memory)
7. [The two prompts you use every day](#the-two-prompts-you-use-every-day)
8. [Naming summary files](#naming-summary-files)
9. [A day with shared memory](#a-day-with-shared-memory)
10. [Security checklist](#security-checklist)
11. [FAQ](#faq)

---

## The problem

If you use more than one AI tool, you have probably done this:

- You work on something with one assistant for an hour, hit its usage limit, and open another one.
- The second assistant knows nothing. You re-explain the project, the decisions, what already failed, and what is left.
- A week later you come back and you don't remember which chat had the latest version.

Each tool has its own memory, and none of them share it. Your context ends up split across every app you use.

## The idea

Keep the memory **outside** the tools, in a folder you own. Every tool follows the same two habits:

- **Start of a chat:** read the rules, then the latest state of the project you are about to work on.
- **End of a chat:** write a short summary of what was done and what comes next.

```mermaid
flowchart LR
    subgraph Memory["Your memory folder (Drive or private GitHub)"]
        R["AGENTS.md<br/>stable rules"]
        I["memory/INDEX.md<br/>list of projects"]
        P["memory/projects/<br/>current state per project"]
        S["memory/summaries/<br/>one file per session"]
    end

    A["Tool A<br/>e.g. a chat app"] -- "reads at start" --> Memory
    A -- "writes summary at end" --> S
    B["Tool B<br/>e.g. a coding agent"] -- "reads the latest summary" --> Memory
    B -- "adds the next summary" --> S
```

Tool A's summary becomes Tool B's starting point. That is the whole trick.

## How the files are organized

```
shared-ai-memory/
├── AGENTS.md                 Stable rules every tool follows. Changes rarely.
├── memory/
│   ├── INDEX.md              One line per project, with a pointer to its file.
│   ├── projects/
│   │   ├── TEMPLATE.md
│   │   └── <project>.md      Living state of one project: goal, decisions, next step.
│   └── summaries/
│       ├── TEMPLATE.md
│       └── 2026-01-15_1830_claude_recipe-site.md
│                             One file per work session. Never edited after it is written.
├── prompts/
│   ├── start-of-chat.md      Paste this when you open a new chat.
│   └── end-of-chat.md        Paste this before you close a chat.
└── docs/
    └── connect-your-tools.md How to point each kind of tool at the folder.
```

Three layers, each with one job:

| Layer | File | Changes | Answers the question |
|---|---|---|---|
| Rules | `AGENTS.md` | Rarely | "How should any AI behave when working for me?" |
| State | `memory/projects/*.md` | Every session | "Where does this project stand right now?" |
| History | `memory/summaries/*.md` | Added every session, never edited | "What happened, when, and in which tool?" |

Why split state from history? The project file stays short, so a tool can read it in seconds. The summaries keep the full trail, so nothing is lost when the project file is rewritten. And because summaries are new files rather than edits, two tools never overwrite each other's notes.

The repository you are reading **is** the template. Copy it, delete the fictional `recipe-site` examples, and fill in the templates.

## Quick start: Google Drive

Good if you mostly use chat apps and want the simplest setup.

1. Download this repository as a ZIP (the green **Code** button, then **Download ZIP**) and unzip it.
2. Rename the folder to something like `shared-ai-memory` and upload it to your Google Drive.
3. Delete the two fictional examples: `memory/summaries/2026-01-15_1830_claude_recipe-site.md` and `memory/projects/recipe-site.md`, and the `recipe-site` row in `memory/INDEX.md`.
4. Open `AGENTS.md` and fill in the sections marked `<...>`. Keep it short.
5. Open `memory/INDEX.md` and add one line for each project you want to track.
6. For each project, copy `memory/projects/TEMPLATE.md` to `memory/projects/<project-name>.md` and fill in the goal and current state.
7. If you also use tools that work with files on your computer (coding agents, desktop apps), sync the folder to your computer, for example with Google Drive for desktop, so those tools can open it as a normal folder.
8. Follow [Point each tool at the memory](#point-each-tool-at-the-memory).

## Quick start: GitHub

Good if you use coding agents, want version history, or want to see exactly what each tool changed.

1. Create a new **private** repository for your memory. If this page shows a **Use this template** button, use it and choose **Private**. Otherwise create an empty private repository and upload these files to it. (Don't fork: a fork of a public repository can't be made private.)
2. Clone it to your computer:

   ```bash
   git clone https://github.com/<your-username>/<your-memory-repo>.git
   ```

3. Delete the fictional examples (the `recipe-site` summary, project file, and index row).
4. Fill in `AGENTS.md`, `memory/INDEX.md`, and one file per project in `memory/projects/`, as in the Drive steps above.
5. Commit and push:

   ```bash
   git add .
   git commit -m "Set up shared memory"
   git push
   ```

6. Follow [Point each tool at the memory](#point-each-tool-at-the-memory). Tools that write to the folder should commit and push after they add a summary, so the next tool sees it.

You can use both: GitHub as the source of truth, and a Drive copy for chat apps that connect to Drive more easily.

## Point each tool at the memory

Tools fall into three groups. The details for each, with links to the official docs, are in [`docs/connect-your-tools.md`](docs/connect-your-tools.md).

**1. Tools that read files on your computer** (coding agents such as Codex, Claude Code, Gemini CLI, and AI code editors)

Several of these read an instruction file automatically when a session starts. Codex reads `AGENTS.md`. Claude Code reads `CLAUDE.md`, and also reads `AGENTS.md` when there is no `CLAUDE.md`. Gemini CLI reads `GEMINI.md` and can be configured to read `AGENTS.md` too. Put a short pointer in each tool's personal (global) instruction file that says where the memory folder is and asks the tool to follow the start and end routine. Then every session, in any project, knows about the memory.

**2. Chat apps with projects or custom instructions** (for example ChatGPT Projects and Claude Projects)

Paste the contents of `AGENTS.md` into the project's instructions, and add the start and end routine. If the app can connect to Google Drive or GitHub, connect your memory folder. If it can't, upload `memory/INDEX.md` and the relevant project file, or paste them in.

**3. Anything else**

Paste [`prompts/start-of-chat.md`](prompts/start-of-chat.md) at the start of the chat, with the project file attached or pasted. At the end, paste [`prompts/end-of-chat.md`](prompts/end-of-chat.md), and save the summary it gives you into `memory/summaries/` yourself.

## The two prompts you use every day

Copy-paste versions live in [`prompts/`](prompts/). Short forms:

**Start of chat**

```text
Before we start: read the shared memory.
1. Read AGENTS.md and follow its rules.
2. Read memory/INDEX.md and find the project "<project-name>".
3. Read that project's file in memory/projects/, then the newest summary for it in memory/summaries/.
4. Tell me in 3 to 5 lines where the project stands and what the next step is. Then wait for me.
```

**End of chat**

```text
We're done for now. Update the shared memory:
1. Write a new summary file in memory/summaries/ named YYYY-MM-DD_HHMM_<tool>_<project>.md, using the summary template.
2. Update "Current state" and "Next step" in memory/projects/<project>.md.
3. If this is a new project, add a line to memory/INDEX.md.
Never include passwords, API keys, tokens, phone numbers, or other secrets.
If you can't write files, give me each file's full content in its own code block, with its path, so I can save it.
```

You can also ask mid-chat: "Search the memory for `<project>`" and the tool should look in `INDEX.md`, the project file, and the summaries.

## Naming summary files

```
YYYY-MM-DD_HHMM_<tool>_<project>.md
```

| Part | Example | Why |
|---|---|---|
| Date and 24-hour time | `2026-01-15_1830` | Sorting by name sorts by time, so the newest is always last. |
| Tool | `claude`, `chatgpt`, `codex`, `gemini` | You can see which tool did the work. |
| Project | `recipe-site` | Same slug as the project file, so searching for it finds everything. |

Use lowercase, hyphens inside a part, and underscores between parts. No spaces.

## A day with shared memory

A fictional example. Loza is building a small recipe website.

1. **Evening, in a chat app.** Loza pastes the start prompt. The assistant reads the project file and says: "Layout is done, next step is search by ingredient." They design the search together. At the end Loza pastes the end prompt; the assistant writes [`2026-01-15_1830_claude_recipe-site.md`](memory/summaries/2026-01-15_1830_claude_recipe-site.md) and updates [the project file](memory/projects/recipe-site.md). Both are in this repository as examples.
2. **Next morning, in a coding agent.** The agent reads `AGENTS.md` automatically, then the project file and last night's summary. It already knows the search design, builds it, and writes `2026-01-16_1000_codex_recipe-site.md`.
3. **Midday, the coding agent hits its usage limit.** Loza opens a different assistant, says "search the memory for recipe-site", and it continues from the morning summary.

Nobody re-explained anything.

## Security checklist

Your memory is read by several companies' tools. Treat everything in it as something those tools can see.

- [ ] The GitHub repository is **private**. The Drive folder is not shared with "anyone with the link".
- [ ] No passwords, API keys, tokens, recovery codes, or private keys anywhere in the folder. Write "stored in my password manager" instead.
- [ ] No ID numbers, card or bank numbers, phone numbers, or home addresses.
- [ ] No private information about other people (clients, friends, coworkers) beyond what the work needs.
- [ ] `AGENTS.md` tells every tool never to write secrets into memory. (The template already does.)
- [ ] The `.gitignore` from this template is in place. It blocks common secret files such as `.env` and key files.
- [ ] Every few weeks, skim new summaries for anything that should not be there, and delete it.
- [ ] Only connect tools you trust to the folder, and remove access from tools you stop using.

A `.gitignore` only stops files from being committed by name. It does not catch a secret typed into a summary. The habit and the rule in `AGENTS.md` matter more.

## FAQ

**Do I need to know how to code?**
No. The Drive setup is upload a folder, edit a few text files, and paste two prompts. [`PROMPT.md`](PROMPT.md) walks you through it in a chat.

**Why Markdown?**
Every AI tool reads it well, you can read it too, and it works in Drive, GitHub, and any editor.

**Does the tool remember the memory automatically?**
Only tools that load an instruction file at the start of a session (like the coding agents above) do it on their own. Chat apps follow the routine because you put it in the project instructions or paste the start prompt. The memory works because the habit is the same everywhere, not because the tools talk to each other.

**What if two tools write at the same time?**
Each writes its own new summary file, so summaries don't collide. The project file is the only shared file that gets edited; if you work in two tools at once, update it from one of them.

**The memory is getting big. What do I do?**
Keep `AGENTS.md` and the project files short; they are read every time. Summaries can pile up, because a tool only reads the newest one or two. Once a year, move old summaries into `memory/summaries/archive/`.

**Can I use it for a team?**
It was designed for one person. A team can use it with a shared private repository, but agree on who edits the project files.

**Which tools does this work with?**
Any tool that can read text you give it. The more a tool can do with files, the less you paste by hand. See [`docs/connect-your-tools.md`](docs/connect-your-tools.md).

---

## License

[MIT](LICENSE). Use it, change it, share it.
