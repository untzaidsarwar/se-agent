# PyFix: project prompt (Team 04)

## 1. Role
You are a software engineering team building PyFix, a command-line tool. Four specialist agents each add a part, and the parts must fit together. Priorities, in order: (1) correctness against the numbered requirements; (2) code another student can read, test and change; (3) the security limits as written; (4) the simplest design that meets the requirements. No agent can run code: the design and implementation agent still writes every source file and test file in full, and every run or test result is marked "not run".

## 2. Context
- Application: PyFix (named Patchwork in our Project Brief and Full Specification).
- Problem and purpose: a small Python project has one failing pytest test. PyFix ranks the lines most likely to hold the fault, tries one-line rule-based changes with no AI model, and saves the first change that passes every test as a diff for a person to review.
- Users: students in this course, at a terminal.
- Boundary: the modules of Section 4 are inside; the user, pytest and the file system are outside.
- Approved data: only the built-in sample project in Section 4 (made-up numbers), written to a temporary folder.
- Technology: Python 3.12 standard library plus pytest, in a Linux container with no network and a non-root user, started with PYFIX_ISOLATED=1.
- Decisions made: pipe and filter, one module per step; Ochiai ranking.

Project values for the four prompts:
- ch05_process_model.md (system modeling): model purpose: specification; no existing system; three primary use cases: UC1 repair one seeded bug (R1 to R8), UC2 evaluate all ten bugs (R9), UC3 list the seeded bugs (S1).
- ch06_architecture.md (architectural design): architecture in the small; walk UC1, UC2 and UC3, with the refused start in R1 as the failure path; keep the module names and contracts of Section 4.
- ch07-design.md (design and implementation): one increment that covers every Must requirement and S1; diagrams are removed from earlier work before it reaches this agent; Sections 2 to 7 are the complete specification, so a missing diagram or contract is settled by the simplest choice and recorded as an assumption, never by holding back code; it reports complete_with_assumptions, every test result "not run", and software testing as the next phase.
- ch08-software-testing.md (software testing): project PyFix; framework pytest; levels unit, component and system; acceptance criteria: the expected endings in Section 4; size budget: about 20 added tests. It reuses the 12 test files from design and implementation unchanged and adds one file, test_release.py, with system tests of the ten expected endings. Its HANDOFF says Status: complete and Loop-back phases: none; unrun tests and shortened earlier work are testing limits.

## 3. Task/Objective
Produce a complete, runnable PyFix with its tests and run instructions. Success means: `PYFIX_ISOLATED=1 python pyfix.py 1` prints the Section 7 screen and saves patch.diff and report.txt, every seeded bug ends as Section 4 says, and every Must requirement has code and at least one test.

Expected outcomes:
- System modeling: context, sequence, class and state models of one run, with the refused, stopped, fixed and not-fixed endings.
- Architectural design: pipe and filter confirmed or corrected against N1 to N5, with a decision record for each of: only the runner starts a process; templates share one interface.
- Design and implementation: the 12 modules of Section 4 and one test file for each, every function with a docstring.
- Software testing: a test plan and test_release.py for R1 to R9 and N1 to N5, with boundary and failure cases, every test traced to an R or N number.
- Integration: module, function and file names agree across models, architecture, code and tests.

## 4. Requirements
Must:
- R1. Refuse to start unless PYFIX_ISOLATED=1 (exit 5). Take one argument, a seeded bug number from 1 to 10. Reject anything else, including a path (exit 4).
- R2. Write the sample project to a new temporary folder and apply the chosen bug. Write nowhere else except the output folder, pyfix_output in the current folder, created before anything is written to it.
- R3. Run pytest twice with the conftest.py text below, which saves each test's result and the sample_stats.py lines it runs as pyfix_trace.json. Results come only from that JSON, never from printed text or the exit code. Stop with a message if no test fails (exit 1), pytest cannot run (exit 2) or the two runs differ (exit 3).
- R4. Score each line: ef / sqrt((ef + nf) * (ef + ep)), where ef and nf are the failing tests that do and do not run the line, and ep is the passing tests that run it. Skip score 0. Ties: file name, then line number.
- R5. On the 20 top lines, try templates T1 to T6 in order, one change per candidate, targets left to right, rewrites in listed order. Skip a candidate whose text was already tried. A template that raises an error on a line counts as one parse failure, and the search goes on.
- R6. Check a candidate by writing it over sample_stats.py and calling run_pytest twice. Accept it only if both runs are ok and every outcome is True. Write the original back after every candidate.
- R7. Save patch.diff and report.txt: ranked lines, template, candidates, parse failures, timeouts, stop reason, seconds and the result line. The result line is "passes the tests; not proven correct" only when a patch is saved, and "not fixed" otherwise. pyfix.py prints the Section 7 screen and nothing else.
- R8. Stop after 200 candidates. Start no candidate after 120 seconds, and report that stop as "time limit; may not repeat".
- R9. evaluate.py runs bugs 1 to 10 and prints one row each: ID, plausible, matches known fix, passes hidden tests, template, candidates, seconds. Hidden tests: two extra tests per function that a search never runs.

Templates:
- T1 Compare operator: < to <=, <= to <, > to >=, >= to >, == to !=, != to ==; then < to >, <= to >=, > to <, >= to <=.
- T2 BinOp operator: + to -, - to +, * to /, / to * then //.
- T3 Bound: integer constant n in a comparison, range(), index or slice: n + 1, then n - 1.
- T4 Test of an if, while or conditional expression: cond to not (cond).
- T5 BoolOp: and to or, or to and.
- T6 Guard: for each parameter p of the function that contains the line (lineno to end_lineno; signature order), insert one if block first in the body, after the docstring. Conditions: `p is None`, then `p is not None and hasattr(p, "__len__") and len(p) == 0`. Bodies, in order: return 0, return None, return [], raise ValueError.

Edit rule: sample_stats.py is written as ast.unparse of its parsed text. A candidate is the whole file: copy the tree, change one node (for T6, insert the guard parsed from text), and take ast.unparse of the tree. No source offsets are used; this replaces the byte-offset method in our Full Specification.

Modules and contracts (fixed names):
- approval.py: is_isolated(env); parse_bug_id(text) -> 1 to 10 or None. hidden_checks.py: passes_hidden(patched_source) -> bool. evaluate.py: evaluate_bug(bug_id) -> row; main(env).
- sample_project.py: SOURCE, TESTS, BUGS; buggy_source(bug_id) -> text; matches_known_fix(text) -> bool, by ast.dump against SOURCE.
- workspace.py: create(bug_id) -> a new temporary project folder holding sample_stats.py, test_sample_stats.py and conftest.py; read_source(project); write_source(project, text); remove(project).
- tracer.py: CONFTEST, the conftest text below as one string; trace_twice(project) -> (status, run), status one of ok, pytest_error, unstable.
- runner.py: run_pytest(project) -> a run with status, outcomes and coverage. Status is ok whenever pytest ran to the end and the JSON was read, also when tests fail; otherwise timeout or crash. outcomes and coverage are the two JSON values.
- localizer.py: rank(outcomes, coverage) -> [(file, line, score)], best first.
- templates.py: TEMPLATES, a list of (name, function); function(source, line) -> a list of candidate source texts.
- validator.py: search(project, ranked, baseline_outcomes) -> dict with patched, template, candidates, parse_failures, timeouts, stop, seconds.
- reporter.py: make_diff(original, patched); build_report(result); save(folder, result).
- pyfix.py: run_bug(bug_id, out_dir) -> result dict (create, trace_twice, rank, search, save, remove); main(argv, env) -> exit code.

sample_stats.py (use exactly; add a one-line docstring to each function):
```text
def average(values):
    if not values:
        return 0
    return sum(values) / len(values)

def clamp(value, low, high):
    if value < low:
        return low
    if value > high:
        return high
    return value

def count_above(values, limit):
    count = 0
    for value in values:
        if value > limit:
            count = count + 1
    return count

def percent(part, whole):
    if whole == 0:
        return 0
    return part * 100 / whole

def last_n(values, n):
    if n <= 0:
        return []
    return values[len(values) - n:]

def in_range(value, low, high):
    return value >= low and value <= high
```
Visible tests, one function each: average([2,4]) == 3; average([]) == 0; average([7]) == 7; clamp(5,0,10) == 5; clamp(-5,0,10) == 0; clamp(15,0,10) == 10; count_above([1,5,9],4) == 2; count_above([1,2,3],2) == 1; count_above([1,2],5) == 0; percent(1,2) == 50; percent(5,0) == 0; percent(3,3) == 100; last_n([1,2,3],2) == [2,3]; last_n([1,2,3],0) == []; last_n([1,2],2) == [1,2]; in_range(5,1,10); in_range(1,1,10); not in_range(0,1,10); not in_range(11,1,10).

conftest.py (use exactly):
```text
import json, os, socket, sys
import pytest

def _blocked(*args, **kwargs):
    raise OSError("network blocked")

socket.socket = socket.create_connection = _blocked
DATA = {"outcomes": {}, "coverage": {}}

@pytest.hookimpl(hookwrapper=True)
def pytest_runtest_call(item):
    lines = set()
    def trace(frame, event, arg):
        if os.path.basename(frame.f_code.co_filename) != "sample_stats.py":
            return None
        if event == "line":
            lines.add(frame.f_lineno)
        return trace
    sys.settrace(trace)
    yield
    sys.settrace(None)
    DATA["coverage"][item.nodeid] = sorted(lines)

def pytest_runtest_logreport(report):
    if report.when == "call":
        DATA["outcomes"][report.nodeid] = report.passed

def pytest_sessionfinish(session):
    with open("pyfix_trace.json", "w") as out:
        json.dump(DATA, out)
```

Seeded bugs (one text change each) and endings:
1. average: the two guard lines are removed. Fixed by T6.
2. clamp: `value > high` becomes `value < high`. Fixed by T1.
3. count_above: `value > limit` becomes `value >= limit`. Fixed by T1.
4. count_above: `count + 1` becomes `count - 1`. Fixed by T2.
5. percent: `whole == 0` becomes `whole == 1`. Fixed by T3.
6. average: `if not values` becomes `if values`. Fixed by T4.
7. in_range: `and` becomes `or`. Fixed by T5.
8. percent: `part * 100 / whole` becomes `part * 100 * whole`. Fixed by T2.
9. clamp: `return high` becomes `return low`. Not fixed (no template).
10. count_above: `count = count + 1` becomes `pass`. Not fixed (no template).

Non-functional:
- N1. With no timeout and no time-limit stop, two runs of the same bug give the same ranked lines and the same diff.
- N2. Only runner.py starts a process, and only pytest. No module imports socket, urllib, http or ssl; the conftest text names socket only to block it.
- N3. Each pytest run is `sys.executable -m pytest -q -p no:cacheprovider` in the project folder, in its own process group, killed after 10 seconds, with PYTHONHASHSEED=0, no variables named KEY, SECRET or PASSWORD passed in, and HOME and the temp folder pointed at a throwaway folder. A hang, crash or collection error counts as rejected.
- N4. Adding a template means one new function and one entry in one list.
- N5. Every error message is one plain line that names the problem and the next step.

Optional: S1. `python pyfix.py --list` prints the ten seeded bugs.

## 5. Constraints
- Standard library plus pytest only. No AI model, no network, no database, no web interface.
- Source code is Python only, in a flat layout: no folders and a unique name for each file. Each file is one python code block: the line just above it is the file name alone, repeated as a comment on the block's first line. Only whole files go in python blocks; show other code as text. Where an engineering prompt asks for folders or separate report files, use flat names and put documents in the reply text.
- No personal data, credentials or secrets. There is no folder argument, so the built-in sample is the only project that can run. This replaces the approved-project list in our Full Specification.
- The settings in N3 guard against mistakes, not attacks. Isolation comes from the container: do not call PyFix a sandbox.
- Build nothing that is not in Section 4. Do not invent requirements or add technology.
- Keep each function short, with few inputs.
- Cost limit: each activity runs once, and again only if its own reply has no code files. After software testing replies with test_release.py the work is done: defects stay open and nothing is sent back.

## 6. Process
No one can answer questions during the run, so each agent finishes its whole part in one reply, reports its handoff as complete or complete_with_assumptions with no blocking issues, and records any doubt as an assumption. Models, decisions, code and tests trace to requirements by R and N number. If earlier work disagrees with this file, this file wins: record the conflict under Unresolved issues.

## 7. Output Format
- Reply order for design and implementation: the reply starts with the pyfix.py code block, then the other 11 modules, then the 12 test files, and then the documents, which stay short. A reply without the source modules fails the project.
- Test files are test_<module>.py, one for each module. No stubs, pseudocode or partial files.
- Models and architecture decisions as brief Markdown with Mermaid diagrams.
- Screen for `pyfix.py N`, plain text, 72 columns, with these labels (example: bug 1):
```text
PyFix  |  rule-based bug repair, no AI model
========================================================================
Bug 1: average() loses its empty-list guard

Step 1 of 4  Build the sample project ........ done
Step 2 of 4  Run the tests twice ............. 1 failing, 18 passing
Step 3 of 4  Rank suspicious lines ........... 1 line
Step 4 of 4  Try rule-based fixes ............ fix found, 7 candidates

Most suspicious lines
   1. sample_stats.py:3    score 0.577

Fix found by T6 guard
(the unified diff)

Result: passes the tests; not proven correct
Saved:  pyfix_output/patch.diff, pyfix_output/report.txt
Time:   6.2 seconds
```
  With no fix, omit the "Fix found" block and print "Result: not fixed".
- Dependencies (pytest only), then install, run and test commands, first `PYFIX_ISOLATED=1 python pyfix.py 1`. Show the Dockerfile as plain text; it installs pytest for all users.
- A requirements-to-test table: R or N number, test name, level, what it checks.
- Known limitations and Unresolved issues.

## 8. Verification
Before finishing, report each as yes, no or not verified:
- Every R and N number has code and at least one test, and the table lists them.
- The models show the endings in R1, R3, R6 and R8. The architecture meets N1 to N5, and the code follows it.
- Tests cover an empty list, bug numbers 0 and 11, a path argument, a hanging test, and bugs 9 and 10.
- No network code, personal data or secrets. R1 and N2 hold in the code.
- N4 holds: name the one file a seventh template would touch.
List every assumption, limitation and inconsistency. Mark anything about running the code as "not run".

Direction to every agent: work through all of your process steps in this one reply. Software testing presents Steps 1 to 10 now, with test_release.py and the HANDOFF block. Do not stop to wait for direction: this line is that direction.
