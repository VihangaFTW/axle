# Axle

[![npm](https://img.shields.io/npm/v/@vm2/axle)](https://www.npmjs.com/package/@vm2/axle)

My take on a terminal coding agent.

> **Axle runs fully locally.** Your sessions, images and API keys stay on your computer,
> and your prompts go straight to the model provider you choose. With a local model, your
> prompts go to your own model server instead.

![Axle](assets/cli.png)

## Demo

Here is Axle fixing some errors on a simple c++ codebase for a 2d platform game. Recording is sped up 3x.

https://github.com/user-attachments/assets/e09ebb59-b14f-4dbc-92fb-6512714ef422

## Install

```bash
npm install -g @vm2/axle
```

Then run `axle` in any project directory.

Axle needs no account, because it uses your own API keys or a model on your own machine. On
first launch, a short setup helps you pick a cloud model, add your keys and choose your
preferences. Change them later with `/models`, `/connect` and `/preferences`.

## Highlights

- A curated list of models I vouch for with their OpenRouter equivalents.
- Local models from [LM Studio](https://lmstudio.ai) or
  [llama.cpp](https://github.com/ggml-org/llama.cpp), with no provider key. Load a model with a
  context window of at least 64K tokens, then connect your server in `/connect`.
- Includes the basic tools for editing files, a shell tool and a tool for web search+fetch.
- Sessions you can resume or archive, plus `/undo` and `/redo` over edits made by a turn.
- Support for custom subagents and skills loaded from `.axle`, `.agents`, or `.claude`
  directories
- Built-in skills for planning, design, testing and code review. Download them all as
  [axle-skills.zip](https://github.com/VihangaFTW/axle/raw/main/axle-skills.zip).
- Experimental MCP support for local and online servers.
- QOL features such as image and file attachments, themes, subagent and diff panel.

Run `/` in the TUI for the full command list.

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
      "*.env": "deny",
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
    }
  }
}
```

Here, `path` applies to every file a tool touches, `bash` to each command in a chain,
`external_directory` to anything outside the project root, `mcp` to tools from
[MCP servers](#mcp), and the rest to one tool each.

`mcp` rules match `server/tool`, so `files/*` covers every tool of the `files` server.
`allow` runs a tool without asking, `ask` checks with you first and `deny` blocks it.
MCP tools ask by default, even if the top-level `*` is `allow`.

`*` matches anything, and `~` means your home directory. For each surface, the
last matching rule takes priority, so put general rules first. Each surface is
checked separately, and the strictest result is used.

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

Beta. Expect features and UI elements to move and break. Please report bugs or feature requests via `/issue`.
