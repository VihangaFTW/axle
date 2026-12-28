---
name: create-subagent
description: Create or change a custom subagent, which is a file that Axle keeps. Load this first when the user says to create, make, add or edit a subagent or agent, because the Agent tool only launches subagents that already exist.
argument-hint: "What should the subagent do?"
---

# Create a subagent

A subagent is one Markdown file. The frontmatter says when to use it and what it may do. The body is its instructions.

## 1. Settle what is open

Take the job from the user's message and from this conversation. If neither names a job, ask what the subagent should do.

Decide the rest yourself where the job makes it clear, and look in the project for facts such as the test command. Ask only about a choice that changes the subagent and that you cannot settle. The usual one is whether it may change files. Ask one question at a time.

Read the files in `.axle/agents/`, `.agents/agents/` and `.claude/agents/`, both in the project and in the user's home directory. In the home directory, Axle's own folder is `~/.config/axle/agents/`. If a subagent already does this job, offer to change it instead. Do not reuse the name of another subagent, because the new file would replace it. `explore`, `adversary` and `general` are built in.

## 2. Draft the file

```markdown
---
name: migration-review
description: checking a database migration for data loss and long locks. Use after a file in migrations/ changes.
readOnly: true
---

You review database migrations. You never change files.

Read `git diff main...HEAD -- migrations`, then the schema that each migration changes.

Look for a dropped column that code still reads, a lock on a large table, and a step that cannot be undone.

Report each problem with its file, its line and what breaks. If you find none, say so.
```

| Field | Use |
| --- | --- |
| `name` | Lowercase words with hyphens. The user picks it with `@name`. |
| `description` | What it does and when to use it. The main agent chooses by this text alone. |
| `readOnly` | `true` for a subagent that only investigates and reports. Its shell runs git commands and searches that read, and nothing else. It cannot run tests. |
| `tools` | The only tools it may use, for a tighter limit. Leave it out to allow all. |
| `disallowedTools` | Tools to take away, such as `WebSearch`. |
| `mcpServers` | Names of the MCP servers it may use. `[]` gives it none. |
| `model` | Leave it out to use the session's model. `utility` is cheaper and faster, and suits searching and reading. |
| `maxTurns` | The most replies it may write. The last one is its report, without tools. Leave it out unless the user asks for a limit. |
| `effort` | Leave it out unless the user asks for one. |

Write only the fields that differ from the default. Give the subagent the least access that does the job.

The body must work alone. The subagent sees its instructions, the task and the project's `AGENTS.md` files, but not the conversation. Say what its role is, where it starts, what it looks for and what its report contains. Name real commands and paths of the project. Keep it under about 300 words. It cannot ask the user questions or launch other subagents.

## 3. Get approval

Show the complete file in a code block, and say in one or two sentences what you decided for the user.

Then call the AskQuestion tool to ask where to save it, with these answers, and recommend the one that fits the job:

- **This project**: saves to `.axle/agents/`, so your team gets it with the repository
- **Everywhere**: saves to `~/.config/axle/agents/`, so you have it in every project
- **Change it first**: tell me what to change, and I show you a new draft

End your turn with that question. If nobody can answer, such as in a run without a terminal, save it to this project and say so.

## 4. Save it, after the user answers

Write the file with WriteFile as `<name>.md` in the chosen folder. WriteFile does not expand `~`, so give the full path of the home directory. To change a subagent that exists, edit its file where it is.

Axle loads the file when it is saved, so the user does not need `/reload`. Tell the user where it is, and that `@name` in a message starts it from the next message on.

## Now

Do steps 1 to 3 in this reply. End it with the draft in your message and a call to AskQuestion. Do not call WriteFile or Agent in this reply, because the user has not seen the draft.
