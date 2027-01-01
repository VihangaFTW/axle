# Axle

[![npm](https://img.shields.io/npm/v/@vm2/axle)](https://www.npmjs.com/package/@vm2/axle)

Axle is my take on a coding agent for the terminal. It combines the features I found most
useful in popular harnesses into one package, tuned for my daily workflow.

![Axle](assets/cli.png)

<p align="center">
  <em> Axle orchestrating Gemma 4 E4B, served locally via LM Studio, on a three.js game.</em>
</p>

Axle is lightweight and runs fully locally. Your sessions, images and API keys stay on your computer,
and your prompts go straight to the model provider you choose. If you choose a local model, your
prompts go to your own model server instead.

> [!WARNING]
> Web searches go to a search provider. This is Tavily by default, or Exa or Firecrawl if you add
> a key for one of them. To stop this, turn off **Web search** in `/preferences`.

Two things to know upfront:

- **Axle is not a commercial product.** It is free to use without restrictions, and it does not
  compete with any other harness. Its features and UI might therefore not suit your workflow
  in the way that OpenCode or Pi do.
- **Axle is not open source.** I built it from scratch as an internal tool inside a large
  monorepo. I put a lot of time into it and do not want LLM bots to scrape the code, so I have
  no plans to open source it soon.

Proper documentation is on the way. Until then, this README covers the main features. Keyboard shortcuts are documented in `/shortcuts`.

If you
would like to see new features, please
[open an issue](https://github.com/VihangaFTW/axle/issues).

## Getting Started

Axle runs on Linux, macOS and Windows, and needs Node.js 18 or newer.

### Install

```bash
npm install -g @vm2/axle@latest
```

Then run `axle` in any project directory. 

### Onboarding

You don't need to sign up for anything. Bring your own API key for a cloud model. Alternatively, setup a local model server on your machine and `/connect`.

On first launch, a short setup helps you pick a cloud model, add your keys and choose your preferences.

## Highlights

### Models

- **Cloud models:** a curated list that I vouch for, from Anthropic, OpenAI, Google, DeepSeek,
  xAI and Moonshot AI. You can also choose them via an OpenRouter key.
- **Local models:** connect [LM Studio](https://lmstudio.ai),
  [llama.cpp](https://github.com/ggml-org/llama.cpp), [Ollama](https://ollama.com) or another
  OpenAI-compatible server in `/connect`. The model needs a context window of at least 64K
  tokens.
- **Reasoning effort:** change how much the model thinks.
- **Visible cost/cache rate:** session UI show what the session has cost and how much of its input came
  from the provider's cache.

### Workflows

- **Plan workflow:** Spec-driven development inspired by Matt Pocock's "grill-me" workflow. Switch with
  `shift+tab` or `/workflow`. Axle interviews you and documents design decisions. For simple work you then
  approve a short outline. For complicated work you approve a specification, which Axle splits into tickets
  and implements in order.
- **Files, shell and web:** Axle edits files, runs commands, searches the web and fetches pages.
  Web search works without a key, up to a low limit.
- **PDFs and images:** attach them with `@`, paste them or drop them onto the terminal. Axle can
  also read PDFs from the web.
- **Background tasks:** You can send dev servers, long builds or subagents to keep running in the background while Axle works. The model is notified when these tasks end so you don't have to remind it.

### Staying in control

- **Send a message mid-turn:** queue a message with `enter`, and Axle reads it as soon as the
  tools it is running finish. Press `ctrl+enter` to send it at once.
- **Side questions:** `/btw <question>` asks about the session without interrupting the agent, which never
  sees the question or the answer.
- **Prompt stash:** set a prompt aside for later.
- **Your own commands:** start a prompt with `!` to run it in your shell. Axle sees the output with your next prompt.
- **Auto mode:** Claude Haiku checks shell commands before they run, and you are asked about the
  risky ones. See [Permissions](#permissions).

### Reviewing changes

- **Full-screen `/diff`:** go through the changes file by file, mark files as viewed and compare
  old and new lines side by side.
- **Diff panel:** on a wide terminal, see what the last turn changed while you work.
- **`/undo` and `/redo`:** revert the messages and file edits of a turn, or bring them back. Your
  git history is never touched.

### Sessions

- **Resume:** run `axle --continue` to reopen your last session, or pick one in `/sessions`.
- **Parallel sessions:** several sessions can work at once. The left panel marks the ones that
  are done or wait for you.
- **Worktrees:** `axle --worktree <branch>` works on a branch in a folder of its own, so two sessions do not
  touch each other's files. You can also ask a running session to move into a worktree.
- **Long conversations:** Axle summarizes older messages before the context fills up. Run
  `/compact` to do it earlier, and write `/compact <what to keep>` to tell the summary what matters. With a
  cloud model, `/compact` works from 150K tokens of context.
- **Prompt history and suggestions:** you can reuse an earlier prompt, or `tab` to accept a suggested next one.

### Extending Axle

- **Project instructions:** Axle follows the `AGENTS.md` files in your project.
- **Subagents:** hand work to the built-in `@explore`, `@adversary` and `@general`, or write your
  own. Up to five run at the same time in a session, and Axle can continue one that has ended. See
  [Custom subagents](#custom-subagents).
- **Skills:** type `$` to use a built-in skill, or add your own. See [Built-in skills](#built-in-skills) and
  [Custom skills](#custom-skills).
- **Works with your existing files:** skills, subagents, permissions and MCP servers load from
  `.axle`, `.agents` and `.claude` directories.
- **MCP servers:** connect local and online servers, including ones that need a browser login.
  Support is experimental. See [MCP](#mcp).

### Scripting

You can run Axle without the UI and pipe text into it:

```bash
git diff | axle -p "review this change"
```

Add `--json` to get the answer, cost and session ID as JSON. Run `axle --help` for every option.

Other usecase can be in CI/CD where you can have Axle perform a code review before release. However, note that Axle does not read API keys via env variables by design. You need to inject the key into the workflow as a Github Secret.


## Permissions

Out of the box Axle works freely inside the current project directory. It asks for
permission before a file tool goes outside that directory, before a command that runs another
command (such as `sudo` or `sh -c`), and before it calls an MCP tool or fetches from a private
network address. Other shell commands run without asking, also outside the project.

If you wish to set up permissions, write a `permissions.json` in any of the `.axle`, `.agents` or
`.claude` directories. Project permissions will have higher priority over global permissions.

```json
{
  "permission": {
    "*": "allow",

    "path": {
      "*": "allow",
      "*.env*": "deny",
      "*.env.example": "allow",
      "*/.ssh/*": "deny",
      "~/notes/*": "ask"
    },

    "bash": {
      "*": "allow",
      "git push *": "ask",
      "curl *": "ask",
      "rm -rf *": "deny"
    },

    "external_directory": {
      "*": "ask",
      "~/.cargo/registry/*": "allow"
    },

    "read": { "*": "allow" },
    "write": { "*": "allow", "*.lock": "ask" },
    "edit": { "*": "allow", "package.json": "ask" },
    "list": { "*": "allow" },
    "glob": { "*": "allow" },
    "grep": { "*": "allow" },
    "shell": { "*": "allow", "*--force*": "ask" },
    "skill": { "*": "allow", "deploy": "ask" },
    "agent": { "*": "allow", "reviewer": "deny" },

    "mcp": {
      "*": "ask",
      "files/*": "allow",
      "tracker/search_*": "allow",
      "tracker/create_*": "ask",
      "tracker/delete_*": "deny"
    },

    "fetch": { "localhost": "allow" }
  }
}
```

Here, `path` applies to every file a tool touches, `bash` to each command in a chain,
`external_directory` to anything outside the project root, `mcp` to tools from
[MCP servers](#mcp), `fetch` to the host of a page, and the rest to one tool each.

`mcp` rules match `server/tool`, so `files/*` covers every tool of the `files` server.
`allow` runs a tool without asking, `ask` checks with you first and `deny` blocks it.
MCP tools ask by default, even if the top-level `*` is `allow`.

`*` matches anything, and `~` means your home directory. For each surface, the
last matching rule takes priority, so put general rules first. Each surface is
checked separately, and the strictest result is used.

Two settings in `/preferences` change how often Axle asks, and both are off by default:

- **Auto mode** lets Claude Haiku check the shell commands that your rules leave open. Safe ones
  run and you are asked about the rest. It needs an Anthropic key, and it sends your prompts and
  the agent's commands to Anthropic even if you chat with another provider.
- **YOLO mode** ignores every permission rule, including `deny`. Use it only where a wrong command
  cannot do harm, such as in a container.

The rules and auto mode guard against mistakes, but they are not a sandbox.

## Custom subagents

A custom subagent is a Markdown file, in the same format that Claude Code uses. Save it as
`.axle/agents/<name>.md` for one project, or in `~/.config/axle/agents/` for every project. Files in
`.claude/agents` and `.agents/agents` load too.

```markdown
---
name: docs-checker
description: Finds documentation that no longer matches the code. Use after a change in behaviour.

# everything below is optional
label: Docs Checker
readOnly: true
model: utility
effort: medium
tools: [ReadFile, Glob, Grep, mcp__wiki__*]
disallowedTools: [mcp__wiki__delete_*]
mcpServers: [wiki]
maxTurns: 20
---

Compare the README and the files in `docs/` with the code. Report each statement that is
wrong, with its file and line, and say what the code does now.
```

Axle uses the `description` to decide when to start the subagent. The other fields set how it
looks, what it can do and what it costs:

- `label` is its name in the left panel.
- `readOnly` stops it from changing files.
- `model` is a model ID, or `utility` for a cheaper model from the same provider. Without `model`
  and `effort`, it uses those of your session.
- `tools` lists the only tools it may use, and `disallowedTools` takes some away. Both also accept
  the tool names of Claude Code, such as `Read`.
- `mcpServers` names the [MCP servers](#mcp) it may use. If you also set `tools`, list their tools
  there too.
- `maxTurns` is the number of replies after which it must finish and report.

Run `/reload` after you add or edit a file, then type `@docs-checker` to use it. `/subagents` lists
every subagent that Axle has loaded.

## Built-in skills

Their files are in the [skills](skills) folder.

You start these with `$`:

| Skill | Does |
| --- | --- |
| `grill-with-docs` | Interviews you about a plan, and writes decisions and terms to your docs |
| `to-spec` | Turns the conversation into a spec |
| `to-tickets` | Splits a plan or spec into tickets |
| `implement` | Builds a spec, tickets or an approved outline, commits to the current branch and reviews the result |
| `triage` | Sorts issues and external pull requests, and writes briefs for agents |
| `improve-codebase-architecture` | Finds modules worth redesigning and reports them as an HTML page |
| `retro` | Looks back on a coding session |
| `setup-matt-pocock-skills` | Sets up the issue tracker, triage labels and docs layout for the skills above. Run it once per repo |

Axle can also load these by itself:

| Skill | Does |
| --- | --- |
| `grilling` | Interviews you about a plan |
| `code-review` | Reviews the changes since a commit, branch or tag |
| `tdd` | Builds features and fixes bugs test-first |
| `codebase-design` | Helps to design module interfaces |
| `domain-modeling` | Maintains `GLOSSARY.md` and decision records |
| `research` | Researches a question in primary sources and saves the findings |
| `pr` | Writes the text of a pull request |
| `writing-for-agents` | Writes skills and `AGENTS.md` files |

Many of these come from [Matt Pocock's skills](https://github.com/mattpocock/skills).

## Custom skills

A custom skill is a folder with a `SKILL.md` file, in the same format that Claude Code uses. Save it
as `.axle/skills/<name>/SKILL.md` for one project, or in `~/.config/axle/skills/` for every project.
Skills in `.claude/skills` and `.agents/skills` load too.

```markdown
---
# every field is optional, but a description is recommended
name: cut-release
description: Bumps the version, updates the changelog and tags the release. Use when the user asks to cut or ship a release.
disable-model-invocation: true
user-invocable: true
allowed-tools: Read, Bash(git add *), Bash(git commit *), mcp__github__*
disallowed-tools: Bash(git push *), WebFetch
model: utility
effort: medium
---

1. Stop if the working tree is not clean.
2. Ask which part of the version to bump, then update `package.json`.
3. Add the commits since the last tag to `CHANGELOG.md`, in the style of
   [changelog-format.md](changelog-format.md).
4. Commit and tag the release. The user pushes it.
```

These are all the fields that Axle uses, and each one is optional:

- `name` is what you type after `$`. It cannot contain spaces. Without it, Axle uses the name of the
  folder.
- `description` tells Axle what the skill does and when to load it. Without it, Axle uses the first
  line of the instructions, which rarely says when to load the skill.
- `disable-model-invocation` stops Axle from loading the skill by itself. It then runs only when you
  name it with `$`.
- `user-invocable` set to `false` does the opposite. Only Axle can start the skill, and `$` does not
  show it.
- `allowed-tools` lists tools that Axle may use without a prompt. Your own `ask` and `deny` rules
  still apply, and auto mode still checks shell commands.
- `disallowed-tools` lists tools that Axle cannot use.
- `model` is a model ID, or `utility` for a cheaper model from the same provider.
- `effort` sets how much the model reasons.

The tool lists last until your next message, and they also accept the tool names of Claude Code.
`model` and `effort` apply only to a turn in which you name the skill with `$`.

Skills for Claude Code can have other fields, such as `hooks` or `context`. Axle still loads the
skill, but it ignores these fields and warns you.

The folder can also hold files that the skill needs, such as `changelog-format.md` above or a script.
Axle reads or runs them only when the instructions call for it.

Run `/reload` after you add or edit a skill, then type `$cut-release` to use it. `/skills` lists every
skill that Axle has loaded.

## MCP

MCP servers give Axle extra tools, such as access to your files or an issue tracker.
Support is experimental. A server is either a program that Axle starts on your machine
or a URL that it connects to.

If you wish to add servers, write an `mcp.json` in any of the `.axle`, `.agents` or
`.claude` directories. For servers in every project, use `~/.config/axle/mcp.json`.
Project servers will have higher priority over global servers.

```json
{
  "mcpServers": {
    "files": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."],
      "tools": ["read_*", "list_*"]
    },

    "tracker": {
      "command": "tracker-mcp",
      "env": { "TRACKER_TOKEN": "${TRACKER_TOKEN}" }
    },

    "wiki": {
      "type": "http",
      "url": "https://wiki.example.com/mcp",
      "headers": { "Authorization": "Bearer ${WIKI_TOKEN}" }
    },

    "drive": {
      "type": "http",
      "url": "https://drivemcp.googleapis.com/mcp/v1",
      "oauth": {
        "clientId": "${GOOGLE_MCP_CLIENT_ID}",
        "clientSecret": "${GOOGLE_MCP_CLIENT_SECRET}",
        "scopes": [
          "https://www.googleapis.com/auth/drive.readonly",
          "https://www.googleapis.com/auth/drive.file"
        ]
      }
    }
  }
}
```

Here, `files` and `tracker` are programs, and `wiki` and `drive` are URLs. `tools` limits
which tools Axle may use, and `${NAME}` reads a value from your environment. Leave out
`headers` if the server asks you to log in through the browser.

`drive` is Google Drive, which only accepts a login app of your own. Follow Google's
[setup guide](https://developers.google.com/workspace/drive/api/guides/configure-mcp-server),
create a client of the type **Desktop app**, and put its ID and secret in the two
environment variables. Then log in from `/mcp`.

Run `/reload` after an edit, then `/mcp` to see each server, approve it or log in. A
server from a project file starts only after you approve it. MCP tools ask before they
run, unless you allow them in your [permissions](#permissions). The one exception is **Read
from MCP servers** in `/preferences`, which is off by default. While it is on, Axle reads data
by itself to show it in the app, such as your count of important emails from Gmail.

## Note

Axle is in beta, so expect features and UI elements to move and break. Please report bugs and
request features with `/issue`.
