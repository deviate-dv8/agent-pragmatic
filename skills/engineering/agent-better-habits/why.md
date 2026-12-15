# Why agent-better-habits exists

Each entry is a recurring failure seen with coding agents, followed by an
example in the X / Y form. The matching rule is in `SKILL.md`.

## 1. Marking things solved without proof

The agent calls its solution solved with nothing to show for it. The user proves
it wrong, the agent crafts another solution, and the user may have to reprompt
again. By then the user has given the full instructions for what they would have
done, and the agent knows the answer it should have found ten prompts earlier.

ex. "Fixed X." The user shows X still fails. "Fixed Y." X still fails.

## 2. The shortest path to silence

The agent takes the shortest path to make the issue go away. First a hotfix: the
errors are gone, and so is the type checking. Second a workaround, something
clever with what is available at the moment, when a precise fix or a library
would do. Third, these solutions are most likely not permanent and won't work on
the next run.

ex. A test fails on X. The agent adds a sleep or a hardcoded value for Y so it
passes today.

## 3. Code that works and is unreadable

A strictly typed codebase, and the agent's solution doesn't type-check. The
agent adds a bypass to skip the check. It works, but the code looks like it was
written by a developer who just moved to TypeScript and set every type to `any`.

ex. Type X doesn't match type Y, so the agent casts X to `any`.

## 4. Changing unrelated functions

The agent writes a solution from the context it has. A fresh context ignores the
dependents of a helper function. The new feature or bug fix works, and the
features that use the helper break or gain hidden bugs.

ex. The agent changes helper X to make feature Y work. Feature Z, which also
calls X, fails.

## 5. Fixing a bug that doesn't exist

The user says a bug exists somewhere. The agent invents a solution to a problem
that isn't there.

ex. "There may be a bug in X." The agent rewrites X, which was correct.

## 6. Reinventing the wheel

The agent builds its own version of something a library already provides. This
is historical, from before harnesses could show a project's dependencies, but it
is often left unattended.

ex. The backend has a validation library. The agent writes its own regex for X
(email validation) and its own Y (date math).

## 7. Context appending hell

Agents used to refactor entire files, which developers found annoying. The
current harnesses prefer incremental, append-style changes. This is good, but
the agent ends up adding and subtracting to cancel things out. When a rule is
deprecated, the agent ignores the stale files, or at most adds a comment saying
they are stale. A fresh session then follows the codebase's best practices,
greps the stale file full of worst practices, and treats it as current. Unless
someone checks the code, deprecated practices pollute the codebase context.

ex. Function X goes through several iterations, and each one adds a comment
instead of replacing the last: "this is no longer working", "this is now
working", "by this version this is now working but with caveats". The old
attempts stay in the file, and a new agent reads the whole history as current
code.

## 8. Designing for now

The agent is good at making the present state work, such as a test that turns
green. A few sprints later the "now" implementation breaks. Checking what went
wrong shows that the fix is a hack or workaround that breaks easily. Behavior
that could have been one class is made of functions repeated many times. This is
fairly common.

ex. Feature X is written as function A for case 1. Case 2 arrives and gets a
near-copy, function B. A fix to the shared behavior now has to be made in A, B,
and every later copy, when one class Y would have held it.

## 9. Unnecessary patterns around a library

Told to use a new library, the agent tries to understand it but connects
unnecessary dots, and uses it the hybrid way instead of the library way.

ex. The agent uses date library X but wraps it in a handcrafted helper Y, when X
already does what is intended.

## 10. Bloating a simple feature

The user asks for a simple feature and knows roughly how many lines it should
take. The agent adds extra pieces, and the result is three times that ballpark,
with obscure functions the user has never seen.

ex. The feature should be X lines. The diff is 3X.

## 11. Parrot injection

The user points out something the agent should not do. The agent parrots it by
adding a comment, and the comment often doesn't match the fix.

ex. The agent adds the comment "this should not do X" next to code that does Y.

## 12. Rule bloat

Asked to remember something, the agent scopes the rule to one scenario instead
of the general case. The rule never fires again, and the workspace fills with
instructions that are never called. This is a vocabulary issue.

ex. The agent does X (a random regex that should have been a library). The user
says "don't do this again, update your memory." The rule written is "don't do
X", when it should be "don't do Y" (hand-roll what a library already does).

## 13. The ever-slowing single task

The instruction isn't followed faithfully, and the user gets frustrated. The
next replies are the most annoying ones, and the instruction drags to prompt
n+10 just to make a little progress.

ex. "You have the right to be X." "Why X was not followed." "Because of an
honest mistake, X and Y."

## 14. Too many prompts for a simple instruction

A simple instruction takes five or more prompts, which wastes tokens.
