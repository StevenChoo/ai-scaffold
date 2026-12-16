# Getting started

From a repository with no agent guidance to one a coding agent can work in, in three steps: write a description of the project, run `init`, and let your agent
finish what `init` could not know. The result is two commits, the scaffold exactly as the tool wrote it and the agent's work on top, so the second one can be
reviewed on its own.

## Before you start

- Node 22.13 or newer, for `npx`.
- The project is a git repository. Run `git init` first in a new one.
- A coding agent that reads `AGENTS.md`. Claude Code reads `CLAUDE.md` instead, and `init` creates one that points at `AGENTS.md`.

A repository that already has agent files, such as an older `AGENTS.md` or a `.cursor/` folder, is better set up by an agent from the start. Use the prompt in
[Scaffolding with a coding agent](docs/scaffold-with-an-agent.md) instead of this page.

## 1. Write the project description

`init` asks one open question: **What is the project about?** Your answer becomes the first thing an agent reads about the project, so it is worth a minute.

The prompt below writes that answer for you. Paste it into whichever session knows the project best: a chat where you explored the idea, or an agent opened in
an existing repository. It explains what `ai-scaffold` is, so the session needs no other context.

```text
I am about to set up this project with ai-scaffold. ai-scaffold gives a repository a structure
that AI coding agents read before they work in it: an AGENTS.md entry point and a folder of project
context. It asks one question, "What is the project about?", and puts the answer in the project
context file, where every later agent session reads it.

Write that answer from what you know about the project: our conversation so far, and the
repository if you can read it. Say what the project is, who it is for, and what it should do. If
it belongs to something larger, such as an organization or a platform, say what conventions it
follows. Do not invent anything; ask me if a point is unclear.

Keep it to one paragraph of plain prose, under 150 words, with no headings, lists or blank lines.
Reply with only the paragraph, in a code block.
```

The paragraph has no blank lines because pressing Enter on an empty line submits the answer. Read it before you use it: an agent takes it as settled fact.

## 2. Run `init`

From the root of the repository:

```sh
npx @stevenchoo/ai-scaffold init
```

Paste the description at **What is the project about?** and press Enter twice. For the other questions, the defaults are a reasonable first choice;
[`docs/configuration.md`](docs/configuration.md) explains each one. To answer without the menus, pass the description as a flag:

```sh
npx @stevenchoo/ai-scaffold init -y --about "$(cat about.txt)"
```

Leave the result uncommitted, or commit it yourself without changing it. Either way, the scaffold must reach git exactly as the tool wrote it.

## 3. Let your agent finish the setup

Open your coding agent in the repository and ask it to read `AGENTS.md`. A newly scaffolded `AGENTS.md` has a section, _First session: finish the scaffold_,
which tells the agent to do this before anything else:

1. Commit the scaffold unchanged, as the baseline, if you have not committed it already.
2. Fill every placeholder from facts in the repository, and ask you about what the repository cannot answer.
3. Mark each finished context file `Current`, and delete the section.
4. Commit that work as a second commit, and report what it filled in and what is still open.

Review the second commit on its own, since it holds everything the agent decided:

```sh
git show HEAD
```

A placeholder the agent could not fill stays in place, and `grep -rn '<placeholder>' .ai` lists the ones left for you.
