# Axle

[![npm](https://img.shields.io/npm/v/@vm2/axle)](https://www.npmjs.com/package/@vm2/axle)

Axle is my take on a coding agent for the terminal. It combines the features I found most
useful in popular harnesses into one package, tuned for my daily workflow.

Axle runs fully locally. Your sessions, images and API keys stay on your computer,
and your prompts go straight to the model provider you choose. If you choose a local model, your
prompts go to your own model server instead.

> [!WARNING]
> Web searches go to a search provider. This is Tavily by default, or Exa or Firecrawl if you add
> a key for one of them. To stop this, turn off **Web search** in `/preferences`.

![Axle](assets/cli.png)

Two things to know upfront:

- **Axle is not a commercial product.** It is free to use without restrictions, and it does not
  compete with any other harness. Its features and UI might therefore not suit your workflow
  in the way that OpenCode or Pi do.
- **Axle is not open source.** I built it from scratch as an internal tool inside a large
  monorepo. I put a lot of time into it and do not want LLM bots to scrape the code, so I have
  no plans to open source it soon.

Proper documentation is on the way. Until then, this README covers the main features. If you
would like to see features, please
[open an issue](https://github.com/VihangaFTW/axle/issues).

## Demo

Here is Axle fixing some errors in a simple C++ codebase for a 2D platform game. The recording
is sped up 3x.

https://github.com/user-attachments/assets/e09ebb59-b14f-4dbc-92fb-6512714ef422


## Getting Started

### Install

```bash
npm install -g @vm2/axle@latest
```

Then run `axle` in any project directory. Axle runs on Linux, macOS and Windows.

### First time setup

You don't need to sign up for anything. Axle uses either your own API key for a cloud model or a local model that you have set up on your machine.

On first launch, a short setup helps you pick a cloud model, add your keys and choose your preferences. You can change them later with `/models`, `/connect` and `/preferences`.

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

- **Plan workflow:** Spec-driven development inspired by Matt Pocock's "grill-me" workflow. In this, Axle interviews you, documents design decisions and writes a specification document before implementation.
- **Files, shell and web:** Axle edits files, runs commands, searches the web and fetches pages.
  Web search works without a key, up to a low limit.
- **PDFs and images:** attach them with `@`, paste them or drop them onto the terminal. Axle can
  also read PDFs from the web.
- **Background tasks:** You can send dev servers or long builds to keep running in the background while Axle works. The model is notified when these tasks end so you don't have to remind it.

### Staying in control

- **Send a message mid-turn:** queue your next messages, or send one at
  once and correct the agent while it works.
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
- **Long conversations:** Axle summarizes older messages before the context fills up. Run
  `/compact` to do it earlier.
- **Prompt history and suggestions:** you can reuse an earlier prompt, or `tab` to accept a suggested next one.

### Extending Axle

- **Project instructions:** Axle follows the `AGENTS.md` files in your project.
- **Subagents:** hand work to the built-in `@explore`, `@adversary` and `@general`, or write your
  own. Up to five run at the same time in a session.
- **Skills:** type `$` to use a built-in skill for planning, design, testing or code review, or
  add your own. The built-in ones are in the [skills](skills) folder.
- **Works with your existing files:** skills, subagents, permissions and MCP servers load from
  `.axle`, `.agents` and `.claude` directories.
- **MCP servers:** connect local and online servers, including ones that need a browser login.
  Support is experimental. See [MCP](#mcp).

### Scripting

Run a single prompt without the UI and pipe text into it:

```bash
git diff | axle -p "review this change"
```

Add `--json` to get the answer, cost and session ID as JSON. Run `axle --help` for every option.

### Making it yours

Pick from more than 30 themes in `/preferences`, resize or hide the side panels, and turn off
anything you do not need.

Type `/` in Axle for the full command list.

## Permissions

Out of the box Axle works freely inside the current project directory. It asks for
permission before it goes outside that directory, calls an MCP tool or fetches from a
private network address.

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
