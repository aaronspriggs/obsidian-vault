---
type: task
status: done
priority: low
system:
- '[[ClaudeCode (VM)]]'
- '[[Claude Code (Remote Control service)]]'
parent: '[[Build a Tier 3 guard mod for Claude Code]]'
completed: 2026-12-12
---

## Outcome

Done 2026-12-12 ([commit 23c460d](https://github.com/aaronspriggs/spriggs-homelab/commit/23c460d5e24024b0ab1a04dac22e2a94a8163464)). Follow-up from the [setup review](<Review and tune the Claude Code setup on the ClaudeCode VM.md>). `ssh-keygen` and `ssh-copy-id` are held only where a command runs them. `authorized_keys` is held only where a command writes it. Eleven false holds were logged between 2026-11-15 and 2026-12-11: a `cat`, `stat` or `grep` that named the program or file, heredocs writing vault notes, and this note's own filename. All eleven now pass, and the true cases are still held. Details, the transcript replay and accepted gaps are in [the change note](<../changes/2026-12-12 Narrowed tier3-guard's SSH key rules to commands that run or write keys.md>).

## Decisions

- **2026-11-15: bundle with the next guard change, not a deploy of its own.** A false hold costs one retry, and each guard deploy is a Tier 3 step for Aaron. The natural partner is [Let tier3-guard skip deletes of items Claude created in the same session](<Let tier3-guard skip deletes of items Claude created in the same session.md>). Aaron can ask for it sooner.
- **2026-12-11 (Aaron): ship it now, on its own.** After the 1c17 false hold he asked for the fix ahead of the bundle. The delete-skip change is still in the backlog.
- **2026-12-12: a command start includes shell keywords and `xargs`/`timeout`, but not a bare `(`.** Without the keywords, `for h in …; do ssh-keygen -R $h; done` would have passed, and the old guard held it. A bare `(` matched prose like "(ssh-keygen)", so it counts only right after a real start.

## Links

![[Changes.base#For this project]]
