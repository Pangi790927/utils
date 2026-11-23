# claude-helpers

These tools read and shrink Claude Code conversations, so that a session can keep working past its
context limit. This file says what each tool does, how to use it, and what was learned building
them. Rewritten 23-11-2026; a date inside the text says when that finding was made.

## The idea

A session is a growing list of turns. When it gets too large, Claude Code compacts it: the whole
conversation becomes one small summary and only the last few messages survive, so the recent
working detail is lost.

The half-keep trim is finer. It splits the conversation in the middle, summarizes only the older
half, and keeps the recent half word for word. The summarizer sees the whole conversation, so the
summary knows what the older part led to. Repeated, this lets a session go on without ever losing
its recent work.

## What is here

- `cst/` trims the session it is run from and brings that session back by itself.
- `cdt/` drops the reasoning from a session and keeps every other word.
- `statusline/` is a status line that shows the context in use and what cst or cdt is doing.
- `ctxtrim.py` is the half-keep trim itself, for a session no claude is writing to.
- `transcript.py` renders a session file as a readable, 100-column conversation. It never edits
  its input.

## Everyday use

Inside a session:

    ! cst [--model M] [--keep 0.5]     trim this session and resume it
    ! cdt [--dry]                      drop this session's reasoning and resume it

On a session nobody is writing to:

    cdt SESSION.jsonl|ID [--dry]
    python ctxtrim.py SESSION.jsonl [--keep 0.5] [--dry-run]
    python transcript.py SESSION.jsonl

Do not type in a session while cst or cdt switches it.

Setting up a machine:

- Linux: link `cst/cst` and `cdt/cdt` into `~/.local/bin/`, and source `cst/cst.bash` from
  `~/.bashrc`. Without that hook cst and cdt refuse to run in a terminal.
- Windows: the launchers `cst.cmd` and `cdt.cmd` go on the PATH (`~/workspace/claude-utils/`).
- Status line: `python3 statusline/install.py` on Linux, `python statusline/windows/install.py`
  on Windows.

## cst: trim the session you are in

`! cst` starts a detached helper and returns at once. The helper then:

1. summarizes the older half while the session stays open;
2. waits until the session is idle, and ends it;
3. trims the file in place with ctxtrim, under the same session id;
4. brings the session back where it was shown.

What a user should know:

- cst finds its session from `CLAUDE_CODE_SESSION_ID` and `CLAUDE_PID`. It refuses to run without
  them and never guesses a session by file times.
- Nothing is thrown away. The older half stays in the file as a log that resume no longer loads.
- The session comes back at the effort it ran at, not at the one in the settings. A level picked
  with `/effort` holds for one session only, so cst reads it from the session file and passes it
  on. `CLAUDE_EFFORT` is only the fallback (05-11-2026: a session at max came back at xhigh
  before this).
- A trim lands lower than half. The summary changes the history, which invalidates the thinking of
  the kept half too, so with `--keep 0.5` a session that thinks a lot lands near 0.35 of its
  size (14-10-2026).
- The log is `cst/cst.log`. An idea for adding Claude Code's own compact summary is in
  `cst/feature-compact.md`.

The code is split by system:

- `cst/cst.py` is the summary, the trim and the command.
- `cst/common.py` is the switch (idle, end, rewrite, back) and everything both systems share.
- `cst/driver_linux.py` and `cst/driver_windows.py` end a session and bring it back.
- `cst/system_linux.py` and `cst/system_windows.py` know about processes and where the status
  files live.

## cdt: drop the reasoning

On Opus 5.5 earlier thinking stays in the context, and at high effort it is most of it. cdt removes
every thinking block from what `claude --resume` loads, and nothing else. No model is asked
anything, so it is instant and free.

- `! cdt` does it to the session it is run from, through the same switch cst uses.
- `--dry` only reports: how many blocks, about how many tokens, how much of that the API drops
  already, and where the next turn would start.
- The file as it was is kept as `<session>.jsonl.cdt-bak`. Putting it back is safe only before the
  next turn.
- The log is `cdt/cdt.log`.

How the drop is done:

- A record holding only thinking is deleted, and whatever pointed at it is re-pointed onto its
  parent. Claude Code joins the records of one answer by message id, so a record merely cut out of
  the chain could come back.
- A record with thinking beside other blocks keeps the other blocks.
- The rewrite is checked before it is written: resume must reach the same root and load the same
  records, less the thinking.
- The estimate takes a signature's ~900-character floor out, then counts ~4 characters a token.

Measured 15-10-2026: a max-effort reviewer session stood at 681K tokens, about 375K of them
reasoning, and `cdt --dry` put its next turn at about 307K.

## How a session is ended and brought back

cst and cdt share this switch. A session counts as idle when its file has not been written for
8 s, its last message is a finished answer, and `claude agents --json` shows it idle.

### Linux, in a terminal

Nothing can type into another terminal on Linux: TIOCSTI is off from kernel 6.2, and Yama keeps
ptrace and the pty master out of reach. So the helper ends the session with SIGTERM, which Claude
Code takes as a clean shutdown, and the terminal's own shell starts it again.

- `cst/cst.bash`, sourced from `~/.bashrc`, makes the shell able to do that. It leaves a marker
  naming the shell and adds a function to `PROMPT_COMMAND`.
- Before ending the session, the helper leaves that shell a request holding the arguments to run
  claude with: the session's own options plus `--resume <id>` and `--effort`. A prompt given on
  the command line and any option that picks, forks or backgrounds a session are left out.
- At the first prompt after claude has exited, the hook waits for the rewrite to finish (180 s at
  most) and runs claude again. It loops, so a session ended twice comes back twice.
- In a shell already open, Ctrl+Z, `. cst/cst.bash` and `fg` give the hook to a claude that is
  already running there.
- The markers and requests live in `$XDG_RUNTIME_DIR/cst/`.

### Linux, in the background

A `claude --bg` session runs under a daemon and is shown only while a terminal runs
`claude attach <id>`.

- The helper ends it with `claude stop <id>` and brings it back with
  `claude --bg --resume <session id>`. That keeps the short id and the saved options, effort among
  them. A flag given there would start a copy under a new id.
- A terminal that was attached gets a request, and its shell runs `claude attach` again by itself.
- `claude respawn <id>` is no shortcut: it stops and starts in one step, so the rewrite cannot
  come between the two (27-10-2026).

### Windows

The helper types into the console of the process that started claude: `/exit`, then the launch
command with `--resume <id>`.

- That only works when the process is a cmd or PowerShell prompt that reads the console again
  once claude has exited. Otherwise cst and cdt refuse, saying why.
- Refused are a claude started directly by another program (a Windows Terminal profile), and one
  started by `cmd /c`, `powershell -Command` without `-NoExit`, or a wrapper script. Git Bash is
  refused as untried.
- A background session comes back as on Linux, and a console that was attached gets
  `claude attach <id>` typed into it.

## statusline

The status line shows one of these:

- `60k/1.0M (6%)` is the context in use as of the last reply: blue under 60%, yellow under 85%,
  red above.
- `cst: summarizing… 0:32`, in magenta, means cst or cdt is working on the session, at that step
  for that long.
- `cst: trimmed, waiting for a reply` or `cdt: thinking dropped, …`, in cyan, means the session
  came back and the model has not replied since.
- `cst: nothing changed, see cst.log`, in red, means cst or cdt stopped without changing the
  session. It shows for a minute.

Installing:

- The installer sets the status line in `~/.claude/settings.json` (or under `CLAUDE_CONFIG_DIR`)
  to a command named by its absolute path in this checkout, refreshed every second.
- Every other setting stays as it was, and a second run changes nothing. After the checkout moves,
  a new run points the entry at the new place.
- A status line set by something else is replaced only with `--replace`, and the old file is kept
  as `settings.json.bak`. `--dry` prints the result and writes nothing.

How it works:

- The helper writes its state to `$XDG_RUNTIME_DIR/cst/status.<session id>` on Linux and to
  `%LOCALAPPDATA%\cst\status.<session id>` on Windows.
- A "running" state whose helper has exited counts as none. A "back" state goes once the model
  has replied, and a "failed" one after a minute.
- On Linux `statusline.py` makes every line. On Windows `windows/statusline.sh` does it in bash
  alone, and starts Python (`windows/running.py`) only while a helper is running.
- The reason for that split: on Windows, starting Python every second made typing in Claude Code
  freeze for up to a second (28-10-2026). The bash script refreshes in about 94 ms.
- Claude Code's own compaction is left alone, since it shows its own progress.

## transcript.py

It renders a session `.jsonl` as text. Each line starts with a three-character prefix. The third
character is the direction: `#` into the agent from outside, `>` within the agent's own turn.

- `###` is a prompt a human typed.
- `>>#` is a harness wrapper inside a user turn: a slash command, local output or a paste.
- `///` is a block the harness knows (system prompt, environment, tools), defined once at the top
  and referenced by id where it recurs.
- `@@#` is injected context, raw (only with `--full-attachments`).
- `$$>` is the agent speaking.
- `>>>` is a tool call the agent made.
- `<<>` is what that tool returned.
- `**>` marks that the agent thought. The reasoning text is never stored.
- `~~~` is a divider: a mode change, a system event or a compaction.

Flags: `--no-tools` collapses tool bodies to one marker, `--no-attachments` drops context records,
`--full-attachments` dumps them raw, and `--truncate N` caps each tool body (`0` means no cap).

## ctxtrim.py

Run it only on a session no claude is writing to. A running Claude works from memory, so a trim
counts only once the session resumes; cst exists to make that happen.

1. It splits the conversation near the point that keeps `--keep` of it (by characters, 0.5 by
   default). The split falls only at a human prompt, so a tool call and its result stay together.
2. It renders the whole conversation through `transcript.py`, with a marker line at the split.
3. It asks a headless agent (`claude -p` on `--model`) for one structured summary of the part
   above the marker. The part below is context it must not summarize. `--cli glm` asks GLM
   through `claude-glm.cmd` instead.
4. It puts the summary in as a new root just before the first kept prompt. Every other line stays
   byte for byte, so the older half remains in the file as a log, and thinking signatures survive.
   The summary records the prompt's old parent in `trimParentUuid`, so a trim can be undone by
   hand.
5. It rewrites the file in place by one rename, and only after checking that resume, walking back
   from the last message, reaches the summary.

`--dry-run` prints the summary and writes nothing. Running ctxtrim by hand writes into
`~/.claude/projects`, which needs a permission rule the user adds to a settings file; prefer a
project-scoped rule over `~/.claude/settings.json`, which applies to every session on the machine.

## What we learned

About session files:

- A thinking block stores its `signature` and an empty `thinking` text. A resume needs the
  signature intact, so kept assistant turns are copied byte for byte.
- Claude Code's compaction is three records: a `system` record with `subtype: compact_boundary`
  and no parent, a `user` record with `isCompactSummary: true`, and the last few turns
  re-attached.
- A hand-built history resumes and is used: a fact that lived only in a summary was recalled.
- A running session works from memory. Editing its file changes nothing for it, but the next
  `--resume` of that id reads the edited file.
- A `claude` started from inside another Claude session inherits `CLAUDE_CODE_CHILD_SESSION` and
  saves no transcript. Start it with the `CLAUDE_CODE_*` variables removed.
- After a trim, the next turn loads the CLAUDE.md files again, since the first load lies in the
  part resume no longer reads (15-10-2026).
- From Claude Code 2.1.300 a session file also holds `api-request` records. Resume still loads the
  conversation from the user and assistant chain, so the trim and the drop work as before.
- From 2.1.303 Claude Code answers a `!` command's output with a turn of its own, so that output
  alone no longer means the session is idle.
- "API Error: The response stopped arriving" is a `<synthetic>` record written when the stream
  goes dead, in practice after the machine slept with an agent mid-turn.
- Claude Code compacts a session left idle before its prompt cache expires, and says so in the
  transcript. `"idleCompaction": false` turns that off (27-10-2026).

About thinking and the API:

- From Fable 5.1 on, the API checks a returned thinking block against the history before it. When
  that history changed, the block and every later one are invalid, and they are dropped unbilled.
- A trim's summary changes the history, so the kept half loses its thinking too: one session went
  from 70% to 16%, not to about half (15-10-2026).
- Thinking may be removed oldest first, from the end, or all of it. A gap in the middle
  invalidates what follows, and a removed block must not come back.
  https://platform.claude.com/docs/en/build-with-claude/preserved-thinking

About Windows:

- Windows can refuse for a moment to rename a file over a session ("Access is denied"), most
  likely because a virus scanner holds it open. The writes of ctxtrim and of the status file
  retry for a few seconds (15-10-2026).
- A Python whose console was closed while it started can stay stuck, using no CPU. Four of them
  made every process start take 263 ms instead of 67 ms until they were stopped (28-10-2026).
- Long typed bursts reach Claude Code in 2,048-character blocks, and without bracketed-paste
  markers a window may keep only the last block. `paired/inject.ps1` sends a message as one paste.
- The "trust this folder?" dialog preselects "No, exit", so a blind Enter closes the session.

About the half-keep trim in practice (1M window, 08-10-2026):

- Two trims, at 60% and 63%, landed near 24% and 29%. The older half shrank to a 2-3k token
  summary, and the kept half lost its thinking.
- Continuity held both times: the first turns after each trim were on task, and a summary of a
  summary kept the role, the ground rules, the architecture and the owner's directives. Old
  detail dropped out but still lives on disk.
- Against `/compact`, continuity is far better, at the cost of larger contexts per turn and a
  thinner record of old history.

## Test record

- 10-10-2026, Windows: cst on a throwaway session came back in about 20 s with a Haiku summary,
  every early fact still known.
- 15-10-2026: cdt on hand-made sessions and on a real Opus 5.5 one. The resume worked, the context
  fell by the thinking, and earlier answers were recalled.
- 24-10-2026, Linux, Claude Code 2.1.310: cst and cdt, each on a terminal session and on a
  background one. Each came back by itself 15 to 18 s after the `!` command.
- 27-10-2026, Linux, 2.1.311, with the shell hook: cst twice in a row, a shell without the hook
  (refused, then fixed with Ctrl+Z, source and `fg`), cdt, and cst inside an attached background
  session. Each came back in 13 to 17 s. The status line showed each step.
- 28-10-2026, Windows, 2.1.311: the console check passed a claude under a PowerShell prompt and
  refused `cmd /c`, `powershell -Command`, Python and Git Bash. The status line and its installer
  were checked on scratch settings.
- Not tested: the switch of a background session has not run live on Windows, no `! cst` or
  `! cdt` has run on Windows since 22-10-2026, and the Linux path was not run after the code was
  split by system on 28-10-2026 (it was compared function by function instead).

## Open ideas

- Ask the summarizer for a size (say 30-60k tokens), so a trim keeps more old rationale and lands
  nearer 40-50%.
- Write a `compact_boundary` record, so Claude Code's interface shows a trim as a compaction.
