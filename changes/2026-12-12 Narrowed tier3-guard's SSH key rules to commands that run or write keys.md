---
date: 2026-12-12
type: config
system:
- '[[ClaudeCode (VM)]]'
project:
- "[[Narrow tier3-guard's ssh-keygen and authorized_keys rules to commands that run or write them]]"
- '[[Build a Tier 3 guard mod for Claude Code]]'
commit: https://github.com/aaronspriggs/spriggs-homelab/commit/23c460d5e24024b0ab1a04dac22e2a94a8163464
---

# Narrowed tier3-guard's SSH key rules to commands that run or write keys

## What changed

`tier3-guard` holds `ssh-keygen` and `ssh-copy-id` only where they run. That means at the start of a simple command: the start of the line, or after a newline, `;`, `&`, `|` or `$(`. It also covers runs after `do`, `then`, `else`, `if`, `while`, `until`, `!`, `{` or `(` in those positions, behind `sudo`, `env`, `exec`, `xargs`, `timeout` or `VAR=x`, and as the remote command of `ssh <options> <host>`, quoted or not. A path prefix such as `/usr/bin/` still counts. `ssh-keygen` keeps its read-only exemption: `-l`, `-F` and usage run freely.

`authorized_keys` is no longer held on any mention. A Bash command is held when it writes the file. That covers a write under `.ssh/` (as before) and a bare `authorized_keys` that is the target of a redirect, `tee`, `cp` and the like, for example `cd ~/.ssh && … >> authorized_keys`. It doesn't cover a note filename that only contains the word. The Edit and Write tools hold a path under `/.ssh/`, or one whose last component is `authorized_keys` or `authorized_keys2`.

## Why

There were eleven false holds between 2026-11-15 and 2026-12-11, logged on the [backlog note](<../projects/Narrow tier3-guard's ssh-keygen and authorized_keys rules to commands that run or write them.md>). In every case, a command only named the program or the file: a `cat` of a note, a `stat`, a `grep` pattern, or a heredoc writing vault notes. On 2026-11-15 the fix was set to ship with the next guard change. On 2026-12-11 Aaron asked for it on its own, after 1c17.

Rejected:

- Holding on any mention, as before: each false hold costs a retry and Aaron's approval, and it teaches Claude to route around the guard.
- Treating a bare `(` as the start of a command: prose writes "(ssh-keygen)". Now `(` counts only directly after a real command start.

## How

Claude edited `hooks/register.ts` and `tests/guard.test.ts` in repo `claudecode-vm/mods/tier3-guard`. The tests went from 89 to 127. The new tests cover:

- all eleven logged false holds, as passes;
- the true cases, held: `sudo`, `xargs`, `timeout`, loops and `if !`, `ssh host 'sudo ssh-keygen -A'`, `ssh-copy-id`, and writes to `authorized_keys` by redirect, `tee`, `cp`, `sed -i` and Python `open(…,'a')`.

Before the deploy, all 1,640 Bash, Edit and Write calls recorded in this VM's transcripts were replayed through the old and new guard. 25 went from held to passing, all of them reads or vault-note writes. Nothing the old guard let through is held now. Three calls are still held: the heredocs that wrote the test file, because they contain literal `sudo ssh-keygen` lines. The old guard held them too.

As with every guard change, Aaron ran the commit, the push, the `install -m 644` of `register.ts` into `~/.claude/mods/tier3-guard/hooks/` and `make check` over SSH (commit 23c460d). Sessions started after that have the new rules.

## Verify / roll back

Verified 2026-12-12: `origin/main` is at 23c460d, and `make check` shows no drift. A live check, such as `stat ~/.ssh/authorized_keys` running without a hold, needs a session started after the deploy. The session that wrote this note still runs the old copy, which held these vault edits twice. Aaron approved both. 1918 ran a script that failed before it wrote anything, and 83d1 wrote the notes.

Not caught, accepted: `bash -c '…'` and similar wrappers, and a key path held in a variable and written later. The old guard didn't catch those either.

To roll back, revert 23c460d and copy `register.ts` back. Aaron runs both, because the copy into `~/.claude/mods` is itself held.
