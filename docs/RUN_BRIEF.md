# Run Brief: Patchwork

## What we want
A command-line tool, with no AI model, that suggests a fix for one bug in an approved sample Python project. Given a failing pytest test, it ranks suspicious lines, tries rule-based fixes and saves the first candidate that passes every test as a diff for review. Passing tests is evidence, not proof. Users: students in this course, on an instructor-approved sample project inside the course container. Plain-text output.

## Must do
1. Refuse to start unless PATCHWORK_ISOLATED=1 and the folder's SHA-256 manifest is in approved_projects.json.
2. Work on a copy. Never write to the original.
3. Run the suite twice with tracing. Stop if the named test passes, pytest cannot run, or the runs differ ("tests not deterministic").
4. Rank lines by Ochiai = ef / sqrt((ef + nf) * (ef + ep)). Skip score 0. Ties: file name, then line.
5. On the top 20 lines, try T1 to T6 in order, one change per candidate.
6. Accept a candidate only if the named test passes and no earlier pass is lost, in two suite runs in a row.
7. Save patch.diff and report.txt: ranked lines, template, candidates, parse failures, timeouts, stop reason, seconds, and "passes the tests; not proven correct".
8. Stop after 200 candidates. Start no candidate after 120 seconds and report that stop as "time limit; may not repeat".
9. evaluate.py: 10 seeded bugs, one row each: ID, plausible, matches known fix, passes hidden tests, template, candidates, seconds.

## Templates
Targets left to right on the ranked line; rewrites in listed order.
- T1 Compare operator: < to <=, <= to <, > to >=, >= to >, == to !=, != to ==; then < to >, <= to >=, > to <, >= to <=. Leave is and in.
- T2 BinOp operator: + to -, - to +, * to /, / to * then //, // to /. Leave % and **.
- T3 Bound: integer constant n in a comparison, range(), index or slice: n + 1, then n - 1. Non-constant range or slice bound e: e + 1, then e - 1.
- T4 Test of an if, while or conditional expression: cond to not (cond).
- T5 BoolOp: and to or, or to and.
- T6 Guard: for each parameter p of the enclosing function (signature order; skip self, cls, *args, **kwargs), insert one if block first in the body, after the docstring. Conditions: `p is None`, then `p is not None and hasattr(p, "__len__") and len(p) == 0`. Bodies, in order: return 0, return None, return [], raise ValueError("p is empty"). Skip generators and one-line bodies.

## Edits
T1 to T5: copy the tree, change one node, then replace the source span (lineno, col_offset, end_lineno, end_col_offset; UTF-8 byte offsets) of the smallest enclosing expression with ast.unparse of it. Skip it if the span holds a comment, the file does not parse, or ast.dump of the new file differs from the intended tree. Restore the copy after every candidate.

## Constraints
- Python 3.12, standard library plus pytest. No AI, key or network code. Coverage: a pytest plugin using sys.settrace.
- Each pytest run: own process group, killed after 10 seconds. Hang, crash or collection error: rejected.
- pytest runs with PYTHONHASHSEED=0, -p no:cacheprovider, no KEY, TOKEN, SECRET or PASSWORD variables, HOME and temp in a throwaway folder, sockets blocked. These are mistake guards, not security.
- Isolation comes from the container: no network, non-root, read-only original.
- A rerun gives the same diff only if no timeout or time-limit stop happened.

## Out of scope
Unapproved or untrusted repositories, public deployment, running outside the container, other languages, multi-line fixes, several failing tests, pull requests.

## Quality
Modules: cli, approval, workspace, runner, tracer, netguard, localizer, templates, validator, reporter. Each function has a docstring and a unit test.

## Acceptance
- average() empty-list bug: a diff that passes all tests twice.
- No timeouts: two runs give the same diff.
- Bug no template covers: "not fixed", report saved.

## Open questions
Share of seeded bugs with a plausible patch. Is sys.settrace fast enough?
