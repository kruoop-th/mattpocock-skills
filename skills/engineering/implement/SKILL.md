---
name: implement
description: "Implement a piece of work based on a spec or set of tickets. ภาษาไทย: ลงมือเขียนโค้ดตาม spec หรือ ticket โดยใช้ /tdd และปิดด้วย /code-review ก่อน commit"
disable-model-invocation: true
---

Implement the work described by the user in the spec or tickets.

If the user passes a ticket reference, fetch it (and its spec, if any) from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, commit your work to the current branch.

Then call the Skill tool with "code-review" to review the work. Commit any fixes on top.

## Thai (Kruoop TH fork)

When the user writes in Thai or asks for Thai output, read [THAI.md](THAI.md) before producing output and follow its rules. Keep code, commands, paths, skill names, label strings, and template headings exactly as written above.
