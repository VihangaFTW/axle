---
name: implement
description: "Implement a piece of work based on a spec, a set of tickets or an approved outline."
disable-model-invocation: true
---

Implement the work described by the user in the spec, the tickets or the approved outline.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Given several tickets, build them one at a time, blockers first. Commit after each one and name the ticket in its commit message. Tick off the acceptance criteria of a ticket that is a local file and set its status to `done`. Leave issues on a tracker open and list the finished ones in your final message.

Before you change behaviour, call the Skill tool with "tdd".

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch, including the glossary and ADR changes that planning made for it.

Then call the Skill tool with "code-review" to review all commits made in this session, once for the whole work and not for each ticket. The fixed point is the commit before the first of them, and the spec, tickets or outline are the spec source. Commit any fixes on top.
