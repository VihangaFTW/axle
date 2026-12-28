---
name: implement
description: "Implement a piece of work based on a spec."
disable-model-invocation: true
---

Implement the work described in the spec that the user names. If the user names none, use the spec from this conversation. If there is none, look in `.axle/specs/` and ask which one to implement when it is not clear.

Before you change anything, note the current commit with `git rev-parse HEAD`.

Use /tdd where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch. Then use /code-review to review it, with the commit that you noted as the fixed point. The review reads only committed changes.

If the review leads to fixes, commit them too.
