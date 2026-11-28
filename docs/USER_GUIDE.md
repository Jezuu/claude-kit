# Claude Kit user guide

Claude Kit **builds the `CLAUDE.md` and the `.claude/` folder of any project** without writing them by hand: rules, commands, skills,
subagents, hooks, MCP servers… You assemble the project in the browser, it saves itself, and you **download** it (ZIP or TAR) to drop it into
the root of your code.

> Everything the app generates for Claude is written **in English**, even if you use the Spanish interface. The interface itself comes in
> Spanish and English (selector at the top right). This guide is also inside the app: the **?** button in the top bar.

Contents: [Getting started](#getting-started) · [My projects](#my-projects) · [Creating a project](#creating-a-project) · [The editor](#the-editor) ·
[Adding things](#adding-things-the-new-menu) · [Templates](#templates) · [Download and use](#download-and-use-the-result) ·
[Accounts](#accounts-and-sign-in) · [Data and backups](#data-and-backups) · [Troubleshooting](#troubleshooting)

---

## Getting started

1. Open Claude Kit in your browser.
2. **Create your account** with email and password (or with Google / GitHub, if they are enabled). See [Accounts](#accounts-and-sign-in).
3. Press **New project**, give it a name and description, pick a starting point, and you are in the editor.

![Sign-in screen](img/en/login.png)

---

## My projects

The home screen: the list of **your** projects (each person only sees their own).

![My projects](img/en/projects.png)

- **New project** opens the creation dialog (so does the dashed tile at the end).
- **Three views** (top right): *Cards*, *List* and *Compact*. Your choice is remembered.
- **Open**: click the name, the *Open* button or anywhere on the card.
- Each project has three icons:
  - **Download** → a menu with ZIP, TAR or compressed TAR (`.tar.gz`).
  - **Duplicate** → makes a copy with “(copy)” in the name.
  - **Delete** → asks for confirmation. It cannot be undone from the app.
- If a description is long and gets cut, hovering shows it in full.
- Top right, under the bar: **Templates** ([manage them](#templates)), **Import** and **Backup** ([see data](#data-and-backups)).

---

## Creating a project

The dialog asks for:

- **Name** and **Short description** (both required). They go into the header of `CLAUDE.md`. Claude reads what you write here, so a clear
  sentence, preferably in English, is best.
- **Starting point**. Pick one:

| Option | What it includes |
|---|---|
| **Blank** | Only `CLAUDE.md` with the name and description. Nothing else. |
| **Minimal** | Base (honesty, English names) and sessions (`/start-session`, `/close-session`, one note per day). |
| **Personal project** | Minimal + a `CLAUDE.md` skeleton (architecture, commands, conventions), tasks in `TODO.md`, safe git and verification. |
| **Team with GitLab** | GitLab issues with `glab`, no Claude attribution in commits, commands proposed before they run, safe git and verification. |
| **Sensitive data** | Read-only database, secure defaults, files protected by a hook and nothing without your OK. |
| *Your templates* | The ones you created ([see Templates](#templates)). |

Everything can be changed afterwards: the starting point just saves work.

> Some features include `<<…>>` blanks (for example `<<verification command>>`) for details the app cannot know: your test command, your
> repository… Fill them in the editor.

---

## The editor

![Editor](img/en/editor.png)

**Header.** `‹ Projects / Name ✎` (goes back to the list; the pencil changes name and description), and on the right the **save status** and **Undo**.

**File list** (left): `CLAUDE.md` first, then the sections of the project.
- Each section **expands and collapses** (arrow or name). Empty ones start collapsed; your choice is remembered.
- The **ⓘ** icon explains what the folder is for (hover; click to open the box, which for your own folders lets you edit or remove its description).
- The **+** of a section creates something right there.
- **FILES +** (top) opens the [New](#adding-things-the-new-menu) menu.
- At the bottom, **Download**.

**Text editor** (center): line numbers, colors by file type (Markdown, JSON, Python, shell) and, in JSON, **underlined errors** as you type.
Top right of the file: **Copy**, **Rename** and **Delete**. `CLAUDE.md` is freely editable but cannot be renamed or deleted (the project needs it).

**Automatic saving.** There is no save button:
- It saves half a second after you stop typing, and also when you close or hide the tab.
- The indicator next to Undo: *spinning* = saving; **✓ Saved** for a few seconds and then just the ✓ (hover: “All changes saved”); **red** = something failed or there is a conflict.
- **Conflict**: if you open the same project in two tabs and save in one, the other notices and **does not overwrite** what was saved. Reload that tab.

**Undo** reverts the last thing you did: first what you typed in the open file (step by step, like any editor) and, when there is no text left to revert, structural
changes (adding a feature, deleting a file…). What you undo is saved too. `Ctrl+Z` inside the editor does the same for text.

---

## Adding things: the “New” menu

The **+** button next to FILES opens the menu. Hover an option for a short description.

| Option | What it creates | What it asks |
|---|---|---|
| **Ready-made feature** | Rules in `CLAUDE.md` and files from a list of ready pieces (sessions, tasks, security…). It does not overwrite files you already have. | Pick the feature. |
| **Command** | `.claude/commands/<name>.md`: a shortcut run with `/name`. | Name, what it is for, and *optionally* a script it runs (the text fills itself in). |
| **Skill** | `.claude/skills/<name>/SKILL.md`: instructions Claude applies when relevant. | Name, when to use it, whether it only runs with `/name`, and which tools it may use without asking. |
| **Subagent** | `.claude/agents/<name>.md`: a specialized assistant. | Name, when to delegate, allowed tools, model and instructions. |
| **MCP server** | `.mcp.json` at the root: external tools for Claude. | Name and either a **URL** (remote) or a **command** with arguments (local). |
| **Hook** | An entry in `.claude/settings.json`: runs something automatically when an event happens. | Event, tools (for `PreToolUse`/`PostToolUse`) and the script or command. |
| **Script** | `.claude/scripts/<name>`: a program (`.sh`, `.py`…) with execute permission. | The file name. |
| **File** | An empty file wherever you want. | The path (or just the name, if you create it from a folder’s **+**). |
| **Folder** | Your own folder, explained with ⓘ. | Path, what it will contain and whether you want a `README.md`. |

![New menu](img/en/add-menu.png)

### Hook events
`PreToolUse` (before Claude uses a tool; if the script exits with code 2 the action is blocked), `PostToolUse` (after),
`UserPromptSubmit` (every message you send), `SessionStart`, `Stop` (when Claude finishes replying) and `Notification`.
Scripts are referenced with `$CLAUDE_PROJECT_DIR`, so they work from any folder.

### The `.claude/settings.json` section
At the end of the list, with its own **+**. It shows what is already there (hooks, plugins, permissions, variables) and lets you add:
- **Hook** and **Plugin** (turns on a plugin from a marketplace for the project; each person installs it the first time).
- **Tool permission**: `allow` (no prompt), `ask` (prompt) or `deny` (forbid), with a pattern such as `Bash(npm test)` or `Read(./.env)`.
- **Environment variable** (do not store passwords there).

### The `.mcp.json` section
Lists the project’s MCP servers and lets you add more with its **+**. Claude Code asks you to approve a server from `.mcp.json` the first time it uses it.

---

## Templates

From **My projects → Templates**:

- **Built-in**: you can **Delete** the ones you do not want to see when creating a project (it asks for confirmation, like any delete). They come with the app, so
  **Restore built-in** brings them all back. *Blank* is always available. **Copy to edit** puts a copy in your templates under another name.
- **My templates**: **+ New template** (name, description and the features it includes), **Edit** (name and description) and **Delete**.
- Your changes are saved in your account and show up in **Creating a project**.

![Manage templates](img/en/templates.png)

---

## Download and use the result

The **Download** button (bottom left in the editor, or the card icon) offers:

- **ZIP**: opens anywhere.
- **TAR**: uncompressed; keeps execute permissions.
- **Compressed TAR (`.tar.gz`)**: the usual choice on Linux and macOS.

Scripts keep their execute permission. If any `.json` in the project is invalid, it **does not download** and takes you to that file.

Extract the archive **into the root of your project** (where your code is). You will see `CLAUDE.md` and `.claude/`; open Claude Code in that folder.

---

## Accounts and sign-in

- **Email and password** (minimum 10 characters). If you see the **Google** or **GitHub** buttons, you can sign in with them too.
- **Everyone has their own space**: their own projects, templates and preferences. Nobody sees anyone else’s.
- Your account is in the menu at the top right (with **Sign out**).
- After several failed attempts, access is blocked for a few minutes.

---

## Data and backups

Your projects are saved **on the server, not in your browser**: you can open them from any device by signing in with your account. Closing the tab or the
browser loses nothing.

- **Backup** (My projects): downloads a JSON with all your projects, templates and preferences.
- **Import**: restores a backup (or an exported project). It does not overwrite what you have: it adds.

---

## Troubleshooting

| Problem | What to do |
|---|---|
| “An account with that email already exists” | Sign in with that account. Google/GitHub accounts are separate from password accounts. |
| I forgot my password | The app does not send emails, so there is no password recovery. |
| I cannot delete or rename `CLAUDE.md` | It is required; edit it freely. |
| Red “conflict” notice | Another tab with the same project saved first. Reload this one. |
| It will not let me download | A `.json` in the project is invalid (for example `settings.json`): it takes you to it. |
