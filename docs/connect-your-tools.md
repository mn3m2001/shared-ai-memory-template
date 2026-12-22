# Connect your tools to the memory

Every tool needs to know two things: **where the memory folder is**, and **the start and end routine** in [`AGENTS.md`](../AGENTS.md). How you tell it depends on what the tool can do.

Tool features change often. Each section links to the official page it is based on (checked in December 2026). If something here doesn't match what you see, trust the official page.

In the examples below, the memory folder is at `~/shared-ai-memory`. Replace that with your own path (on Windows, something like `C:/Users/<you>/shared-ai-memory`).

---

## The pointer text

Coding agents and editors that load a personal instruction file can all use the same short pointer. Copy it and fix the path:

```markdown
## Shared memory

My shared AI memory is in the folder ~/shared-ai-memory.
All memory paths below are relative to that folder.
At the start of every session, read ~/shared-ai-memory/AGENTS.md and follow its
start-of-session steps. When I say we're done, follow its end-of-session steps.
```

Put it in the tool's **personal (global)** instruction file, not in a project's file, so it applies to every project and doesn't end up in someone else's repository.

Coding agents often ask before reading or writing outside the folder you opened them in. Allow it for the memory folder, or open the agent inside the memory folder when you only want to update memory.

---

## Codex

Codex reads `AGENTS.md` files before it starts work. It looks for a global one in its home folder (`~/.codex/AGENTS.md`, or the folder set by `CODEX_HOME`), then one per folder from the project root down to the folder you're working in. Files read later take precedence. By default it stops adding files after 32 KiB combined, and it reads them once per run, so restart Codex after you change them.

**Set up:**

1. Open or create `~/.codex/AGENTS.md`.
2. Paste the pointer text above.
3. Start a new Codex session and ask: "Where is my shared memory, and what are its rules?" It should answer from the pointer.

Official docs: [Custom instructions with AGENTS.md](https://developers.openai.com/codex/guides/agents-md)

## Claude Code

Claude Code reads `CLAUDE.md` files at the start of a session. Your personal one is `~/.claude/CLAUDE.md` and applies to all projects. A `CLAUDE.md` can pull in another file with `@path`, including paths in your home folder like `@~/shared-ai-memory/AGENTS.md`. Recent versions also read a project's `AGENTS.md` when there is no `CLAUDE.md`.

**Set up:**

1. Open or create `~/.claude/CLAUDE.md`.
2. Paste the pointer text above, and add this line under it so the rules are loaded directly:

   ```markdown
   @~/shared-ai-memory/AGENTS.md
   ```

3. Start a new session and run `/context all`, then look under **Memory files** to check that both files loaded.

On Windows, write the import path with forward slashes, for example `@C:/Users/you/shared-ai-memory/AGENTS.md`.

Official docs: [How Claude remembers your project](https://code.claude.com/docs/en/memory)

## Gemini CLI

Gemini CLI loads `GEMINI.md` files and sends them with every prompt: a global one at `~/.gemini/GEMINI.md`, plus any in your project folders. You can tell it to read other file names, including `AGENTS.md`, with the `context.fileName` setting in `settings.json`.

**Set up:**

1. Open or create `~/.gemini/GEMINI.md`.
2. Paste the pointer text above.
3. Optional: if your projects already use `AGENTS.md`, add this to your `settings.json` so Gemini CLI reads those too:

   ```json
   {
     "context": {
       "fileName": ["AGENTS.md", "GEMINI.md"]
     }
   }
   ```

Official docs: [Provide context with GEMINI.md files](https://google-gemini.github.io/gemini-cli/docs/cli/gemini-md.html)

## Other coding agents and AI editors

Most have a rules or instructions file, often a global one in your user settings. Paste the pointer text there. If a tool has none, paste [`prompts/start-of-chat.md`](../prompts/start-of-chat.md) at the start of each session.

---

## ChatGPT (Projects)

A ChatGPT project can hold its own chats, files, and instructions. Project instructions apply to every chat in that project and take priority over your general custom instructions. A project can also be set to use project-only memory.

**Set up (one project per real project, or one project called "Shared memory"):**

1. Create a project.
2. Open the project menu (•••), choose **Project settings**, and paste the contents of your `AGENTS.md` into **Instructions**.
3. Add the memory files the project needs: upload `memory/INDEX.md` and the project file, or connect Google Drive or GitHub if your plan offers it and point it at your memory folder.
4. At the end of a chat, paste [`prompts/end-of-chat.md`](../prompts/end-of-chat.md). If ChatGPT can't write to your folder, it will give you the files as code blocks. Save them into the folder yourself, and re-upload the updated project file next time.

Official docs: [Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

## Claude (Projects in the Claude app)

A Claude project has project instructions, used in every chat in that project, and project knowledge, which is files you add for Claude to use as context.

**Set up:**

1. Create a project.
2. Click **Set project instructions** and paste the contents of your `AGENTS.md`.
3. Add `memory/INDEX.md` and the relevant project file to the project knowledge. If your account can connect Google Drive or GitHub, you can add files from there instead of uploading copies.
4. End each chat with [`prompts/end-of-chat.md`](../prompts/end-of-chat.md) and save the files it gives you, unless Claude can write to your folder directly.

Official docs: [How can I create and manage projects?](https://support.claude.com/en/articles/9519177-how-can-i-create-and-manage-projects)

## Gemini app and other chat apps

If the app lets you save instructions (for a custom assistant, a project, or your account), paste `AGENTS.md` there. If it can attach files from Google Drive, attach the memory files from your Drive folder. Otherwise, paste the start prompt with the files at the start of the chat, and the end prompt at the end.

---

## Checking that it works

In any tool, after setup, open a fresh chat and ask:

```text
What are the rules in my shared memory, and what is the next step for <project-slug>?
```

If the answer matches your `AGENTS.md` and the project file, that tool is connected. If not, the tool didn't load the files: check the path, restart the tool, or fall back to pasting the start prompt.
