---
name: writing-comments
description: Use when writing a new comment on a function, class or non-obvious block, when revising
  or shortening an existing one ("this comment is too long", "make it clearer", "update this
  comment"), or when a comment must be rewritten because code moved or a reference went stale.
---

# The shape

A comment is a brief, then core, detail, parameters and notes, then a date. The brief and the date
are always present; every other section appears only when it has something to say.

    /*!
     * @brief Reads up to `n` bytes from the handle and stores them in the caller's buffer.
     *
     * Core:
     *   - Waits until data arrives.
     *   - Is atomic with respect to other operations on the same handle.
     *   - The buffer must stay valid until the call returns.
     *
     * Detail:
     *   - A null buffer is refused before the handle is touched, so a bad call consumes no data.
     *
     * @param fd   The handle to read from.
     * @param buf  Where the bytes are stored; at least `n` bytes long.
     * @param n    The most bytes to read.
     *
     * @return How many bytes were stored, 0 at end of input, or -1 on error.
     *
     * @note Fewer than `n` bytes is not an error: the call answers with what was available.
     *
     * @date 2026-09-08 06:54
     */

A comment that fits in about four lines skips the sections and keeps the stamp inline:

    /*! Unrefs whatever is currently held, if anything. @date 2026-09-08 06:54 */

In a file without doxygen tags, the sections keep the same order under plain labels (`Params:`,
`Note:`), in the comment style the file already has.

# The sections

- **Brief** is one line, two at most. It names the action the target makes possible for the module
  around it, and nothing else. "Reads n bytes into a user buffer" is a brief; "after checking the
  buffer is not null" is a detail that crept into one.
- **Core** is what the target is for: the reason it exists, the promises it makes, and what the
  caller must guarantee. It also ties the target to the core ideas around it. It is kept succinct.
- **Detail** is how the job happens to be done today: quirks, edge cases, strange inputs. Each
  detail states its reason, which is what goes wrong if it changes.
- **Parameters and returns** cover everything a user of the target touches: parameters, return
  values, template parameters, fields the user is expected to set.
- **Notes** hold what would surprise a user of the code, and an example when one helps. A promise
  is never a note, and a note is never a promise.
- **Date** is `@date YYYY-MM-DD HH:MM`, on the last line. A rewritten comment takes the date of the
  rewrite, so a reader can compare the comment's age with the last change to the target. Trailing
  one-line comments on members or enumerators, and bare TODOs, take no stamp.

# Core or detail

One question sorts a statement: would it survive any rewrite of the body?

- If it would, it is core.
- If a rewrite could make it false while the target still does its job, it is detail.
- If it could go either way, ask the user. Where it lands says what the target is, and that is the
  author's to decide.

# Size

- Write the comment in full first and shrink it afterwards. A comment composed straight to a small
  size was never researched, and nobody can tell which sections were considered and cut.
- When a size is asked for, cut in this order: notes, detail, parameters, core. Finish with one
  section before touching the next.
- Drop a section whole before thinning it into something that no longer says anything.
- The brief and the date are never dropped.
- A cut that reaches core means the size is wrong for this target, or the statement was never
  core. Say which, instead of quietly obeying the number.

# Checking against the code

A comment is checked against what the code does, never against what the previous comment said.

1. List what the target does that can be observed from outside: what it changes, what it gives
   back, what it refuses to do, what it leaves behind.
2. Make every item appear in a section, or leave it out on purpose.
3. Refile any behaviour that no section wanted. The caller can see it, so it is not a detail; if it
   is not a promise either, it belongs in parameters or notes.

A comment that describes three of five behaviours is worse than one that describes none: it reads
as complete, so the reader stops looking.

# Revising an existing comment

A comment is not edited in place. Trimming words keeps the shape, which is usually the defect, and
cannot find a fact that was missing.

1. Take the facts out: one item per fact, ignoring the order they were written in. Duplicates
   collapse.
2. Keep or drop each fact. Drop what the code already says and general knowledge that is not about
   this code. Reduce a discovery story to the finding and its date. Restate or remove a reference
   to anything outside the repository.
3. Sort what survives into the sections, as if writing the comment for the first time.
4. Check the result against the code, as above.
5. Report what was dropped to whoever asked. Shrinking a comment throws knowledge away quietly.
