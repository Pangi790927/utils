# ai

Everything AI-related is kept here, in the same repo as the work it came from. It is not tied to
any one subject: conventions and tooling both live here, whatever they happen to be about.

## Contents

- `skills/writing-comments/` is a Claude Code skill. It gives the structure of a comment (brief,
  core, detail, parameters, notes, date), how a comment is checked against the code, how an
  existing one is revised, and what is dropped first when a size is asked for.
- `claude-helpers/` holds tools for reading, trimming and driving Claude Code conversations, so
  that work can continue past the context limit. `claude-helpers/desc.md` describes them.

## Using a skill

A skill is a folder with a `SKILL.md`. Claude Code loads it only when its `description` matches the
task at hand, so it costs nothing until it is relevant. To make one available on a machine, copy or
link its folder into `~/.claude/skills/`.

## Adding something

A convention Claude should follow unprompted goes in `skills/`, as a folder of its own. Anything
else gets its own directory and a line under Contents saying what it is and how it is meant to be
used.
