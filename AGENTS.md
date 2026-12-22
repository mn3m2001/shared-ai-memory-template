# Shared memory rules

<!--
TEMPLATE. Fill in every <...> and delete lines that don't apply.
Keep this file short (one screen is ideal). Every tool reads it at the start of every session.
Stable rules only. Anything about the current state of a project goes in memory/projects/.
-->

You are one of several AI tools I use. We share this memory folder so that any of you can continue work another one started. Follow these rules in every session.

## About me

- Name I go by: <name>
- What I do: <one line, e.g. "student and freelance web developer">
- Language: reply in <language>. Write memory files in <language>.
- How I like answers: <e.g. "short, answer first, then details">

## Start of every session

1. Read this file.
2. Read `memory/INDEX.md` and find the project I am talking about. If I haven't said, ask me which one.
3. Read that project's file in `memory/projects/`.
4. Read the newest summary for that project in `memory/summaries/` (the last file by name that ends in `_<project>.md`).
5. Tell me in 3 to 5 lines where the project stands and what the next step is. Then wait for me.

If you can't open the folder yourself, ask me to paste or attach the files you need.

## End of every session (when I say we're done, or ask you to update the memory)

1. Create a new file in `memory/summaries/` named `YYYY-MM-DD_HHMM_<tool>_<project>.md`. Use 24-hour time, lowercase, no spaces. Follow `memory/summaries/TEMPLATE.md`.
2. Update **Current state**, **Decisions**, and **Next step** in `memory/projects/<project>.md`. Keep that file short; details belong in the summary.
3. If the project is new, create its file from `memory/projects/TEMPLATE.md` and add one line to `memory/INDEX.md`.
4. Never edit or delete an existing summary.
5. If you can't write files, give me each file's full content in its own code block, with its path on the line above, so I can save it.
6. If the folder is a Git repository and you can run commands, commit with a message like `memory: <tool> <project> summary` and push.

## Never write these into memory

- Passwords, API keys, tokens, recovery codes, private keys, or connection strings.
- ID numbers, card or bank details, phone numbers, home addresses.
- Private details about other people that the work doesn't need.

If something like that comes up, write "stored elsewhere" in its place.

## How to write memory

- Facts and decisions, not chat transcripts.
- Mark anything you are unsure of as `(unverified)`.
- If memory and what I tell you now disagree, ask me which is right, then fix the memory.
- Prefer updating the project file over creating new files, except for summaries.

## My standing preferences

<!-- Rules you'd otherwise repeat in every chat. Examples: -->
- <e.g. "Ask before deleting files or sending anything to anyone.">
- <e.g. "Explain code changes in plain words before making them.">
