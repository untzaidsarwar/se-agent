# Full Spec: Patchwork

**Team:** Zaid Sarwar, Bhargav Gondesi, Ishwar Jha  **Date:** Thu Nov 19, 2026  **Revised:** Sun Nov 29, 2026, after the instructor's Full Spec evaluation of Fri Nov 27 (Section 12 lists every change)  **Committer:** Zaid Sarwar

**Roles:** Product Owner Zaid Sarwar | Process lead Ishwar Jha | Architect Bhargav Gondesi | Quality lead Ishwar Jha | Prompt engineer Zaid Sarwar

---

## 0. The idea (Chapter 1)
- The single main problem, and for whom (one sentence): A student or developer with a small Python project has a test that just started failing and wants a small, test-checked fix suggested without an AI service. This semester the tool is approved for instructor-approved sample projects only (R14), inside the course container (R17).
- Who is harmed if this app fails, is wrong, or leaks data? The user, if Patchwork saves a patch that passes every test and is still wrong, or if it changes their original files. Anyone who later uses that code is harmed too if the user merges a bad diff without reading it. Passing tests is evidence that a patch works. It is not proof, so every patch is saved for human review and is never called correct.
- Anything the app must never do (privacy, safety, legal): Patchwork's own code must not write to the original folder, open a network connection, call an AI model or start any process except pytest, and it must refuse any project that is not on the approved list. It must not report a candidate as a plausible patch unless the named test passes and every test that passed before still passes, and it must not call any patch "correct" or "proven". These are statements about Patchwork's own code. What the project's test code does while pytest runs is outside Patchwork's control, and the container in R17 is what limits it.
- Patchwork is **not a secure sandbox.** Running pytest executes the project's own code (tests, fixtures and imported modules) with whatever access the process has. Copying the project, filtering environment variables and blocking Python sockets do not make a sandbox (instructor's evaluation, Nov 27). So two rules apply everywhere in this spec and in the Run Brief, in the same words: (1) Patchwork runs only on instructor-approved sample projects listed in `approved_projects.json` (R14); (2) it runs only inside the course container, which has no network, no personal information, no credentials, no confidential code and a read-only mount of the sample project (R17). Running on arbitrary repositories and public deployment are not approved and are out of scope.
- pytest still runs in a reduced environment (R16): its home and temp folders point to a throwaway folder, variables that hold keys or tokens are removed, and Python socket connections are blocked. These guard against honest mistakes in our own sample code. They are not a security control, and we make no security claim from them. The isolation comes from the container, and a container is only as strong as its settings (Section 8).

## 1. Process and plan (Chapters 2 and 3)  Owner: Ishwar Jha
- Process model we chose (plan-driven, incremental, or agile) and **why it fits this app** (2 sentences): We use an incremental, agile process with three short sprints, which Sommerville (Chapters 2 and 3) recommends when requirements are clear enough to start but the team needs working software early to learn from. Patchwork splits into filters that each work on their own, so every sprint can end with a tool that runs end to end, and the seeded-bug table tells us after each sprint whether the last change helped.
- Practices we actually use: sprints (three), a board (GitHub Issues in the team fork), code review on every pull request, tests on every change (`uv run pytest` must pass before merge), and a short retrospective at the end of each sprint in the team GroupMe. We do not hold daily stand-ups, because we meet in person only on Thursdays; we post a one-line status in GroupMe instead.
- **Definition of Done** (checklist, 4 or more items):
  - [ ] The change has a unit test that fails without it and passes with it.
  - [ ] `uv run pytest` passes on a clean clone.
  - [ ] Every new function has a docstring, and its test checks what the docstring promises.
  - [ ] Another team member reviewed and approved the pull request.
  - [ ] The original sample project folder is unchanged after running the tool (checked by test).
  - [ ] The requirement-to-test map in Section 6 names the new test.
  - [ ] The tests were run inside the course container (R17), never directly on a personal laptop.
- Sprint plan (what is working at the end of each sprint):

| Sprint | Working software at the end | se-agent run? |
|---|---|---|
| 1 | The course container (Dockerfile and one run script), the approved list, and the minimum working version: `patchwork <folder> <test>` checks the approved list, copies the project, runs pytest twice, stops with a message if the named test passes or the two runs differ, ranks lines with Ochiai, tries one template (bound shift by 1) and accepts a candidate only when the full suite passes twice. Sample project with the first 5 seeded bugs, sent to the instructor for approval. Two measurements: the edit-location test cases in Section 5, and seconds per traced suite run. | Yes, run 1 (cheap model): records for Chapters 2 to 9 plus a code draft of the minimum working version, which we review against this spec |
| 2 | The other five fix templates, the 200-candidate limit, the 120-second stop and the 10-second kill, and the diff plus report files. Sample project grows to 10 seeded bugs (re-approved, because its hash changes). | Yes, run 2: code for the other five templates and the evaluation script, checked against our tests |
| 3 | Evaluation script printing the 10-bug results table, README steps tested on a clean machine, and the demo. Should-do items only if time is left. | Optional run 3, only if run 2 left gaps |

- Biggest schedule risk and what we will do about it: The coverage step (recording which lines each test runs with only the standard library and pytest) could take longer than planned. We build it first in Sprint 1, test it on a three-function example before anything else depends on it, and if it is still not working by the middle of Sprint 1 we narrow it to the copied project's own files only, which keeps the trace small.
- AI contribution: Claude (Opus 5.5) drafted this section from our Project Brief. The process choice, the three-sprint length and the Thursday-only meeting constraint come from the team. On Nov 29 Claude revised the Definition of Done and the sprint table for the container, the approved list and the two Sprint 1 measurements.

## 2. Requirements (Chapter 4)  Owner (Product Owner): Zaid Sarwar
**Stakeholders and what each wants:**

| Stakeholder | Wants |
|---|---|
| Student in this course (end user) | A plausible patch for one failing test in an approved sample project, with a diff they can read before applying it |
| Course instructor (Cliff Whitworth) | A working app built through the Sommerville process, with requirements traced to tests, an honest account of AI use, and no execution outside approved sample projects in an isolated environment |
| Team (Zaid, Bhargav, Ishwar) | A scope three people can finish before the end of the semester, with each part owned by one person |
| Anyone who later uses the user's code | No silent behavior changes from an unreviewed patch |

**User stories** (as a ___, I want ___, so that ___), each with acceptance criteria:
1. As a student, I want to give Patchwork an approved sample project folder and the name of the failing test, so that I do not have to search the code by hand. Acceptance: with the sample project and the test for "average() crashes on an empty list," the tool prints a ranked list of lines with scores.
2. As a student, I want the original folder left alone, so that a bad candidate does not change it. Acceptance: a checksum of every file in the original folder is the same before and after a run.
3. As a developer, I want a fix to count only when every test that passed before still passes, so that I do not trade one bug for another. Acceptance: on a seeded bug where a template makes the named test pass but breaks another test, the tool rejects that candidate and keeps searching.
4. As a developer, I want a diff and a short report, so that I can review the change before I apply it. Acceptance: after a successful run, the output folder holds one unified diff file and one report listing the ranked lines, the template used, the candidates tried, the stop reason, the seconds taken and the line "passes the tests; not proven correct".
5. As a student, I want the tool to stop and still tell me what it tried, so that a hard bug does not hang my terminal. Acceptance: on a seeded bug no template covers, the tool starts no candidate after 200 candidates or 120 seconds, prints "not fixed," and saves its report with the stop reason.
6. As the team, we want an evaluation script, so that we can show how many seeded bugs the templates patch. Acceptance: the script prints a table with one row per seeded bug: bug ID, plausible patch or not, matches the known fix or not, passes the hidden tests or not, template, candidates, seconds.
7. As the instructor, I want the tool to refuse anything that is not an approved sample project in the isolated environment, so that no personal or confidential code is ever executed. Acceptance: a folder that is not on the approved list, or a run outside the container, ends with a refusal message before pytest starts.

**Requirements table**

| ID | Type (F = functional, NF = non-functional) | Requirement (one testable sentence) | Priority (Must/Should) | Acceptance test (input -> expected result) |
|---|---|---|---|---|
| R1 | F | The tool takes the path of an approved sample project folder and a pytest test name, plus an optional note of 300 characters or fewer that is copied into the report. | Must | Approved folder, valid test name, 40-character note -> run starts and the note appears in the report; a 301-character note -> error message, nothing runs |
| R2 | F | Patchwork's own code works on a copy of the project, does not write inside the original folder, and compares the original's checksums at the start and end of the run. In the container the original is mounted read-only, and that mount is what stops test code from changing it. | Must | Any normal run -> checksums of the original folder match before and after; with the end-of-run comparison fed a changed checksum -> the run ends with "original folder changed" and no patch is saved; in the container, a sample test that writes to the original path -> the write raises an error |
| R3 | F | The tool runs the suite twice with tracing and stops with a clear message if the named test does not fail, if pytest cannot run the suite at all, or if the two baseline runs differ in any test result or any recorded line. | Must | Name of a passing test -> message "test does not fail" and exit code 1; a sample project with a syntax error in a test file -> message "pytest could not run the tests" and exit code 2; a runner double that returns two different baselines -> message "tests are not deterministic" and exit code 3; no candidates tried in any of the three cases |
| R4 | F | The tool records the lines each test runs and scores every line with the Ochiai formula; lines no failing test runs score 0 and are skipped, and ties sort by file name, then line number. | Must | Sample project, average() bug -> the line with the division ranks first or second; hand-worked example in Section 5 -> scores match to 3 decimals |
| R5 | F | The tool tries six templates (comparison swap, arithmetic swap, bound shift by 1, condition negation, and/or swap, empty-or-None guard) on the 20 highest-ranked lines, one AST node change at a time, following the exact rules and the edit-location method in Section 5. It skips any candidate that does not parse or whose parsed tree is not exactly the intended tree. | Must | Seeded off-by-one bug -> the bound-shift template produces the accepted candidate; a line with `"<"` inside a string -> no candidate changes the string; each edit-location case in Section 5 -> the candidate's `ast.dump` equals the intended tree's |
| R6 | F | Every candidate starts from the unchanged copy (any file a test run changed or added is put back first), and it is accepted only when the named test passes and every test that passed before still passes, in two suite runs in a row. | Must | Candidate that fixes the named test but breaks another -> rejected, and the next candidate's file matches the copy except for its own one change; a test that writes a data file inside the copy -> the file is gone before the next candidate; a runner double that passes once and then fails -> rejected |
| R7 | F | The tool saves a unified diff and a report with ranked lines and scores, template used, candidates tried, candidates that did not parse, timeouts, the stop reason, seconds taken, whether the result may not repeat (R13), and the line "passes the tests; not proven correct". | Must | Successful run -> output folder holds patch.diff and report.txt with those fields |
| R8 | F | An evaluation script runs the tool on the approved sample project with 10 seeded bugs and prints one row per bug: bug ID, plausible patch or not, matches the known fix or not, passes the hidden tests or not, template, candidates, seconds, plus a summary line with the share of each. | Must | `uv run python evaluate.py` -> table with 10 rows and seven columns, then the summary line |
| R9 | NF (performance) | The search stops after 200 candidates. No candidate starts after 120 seconds of elapsed time, so a run can end later than 120 seconds by the candidate in progress (two test runs of at most 10 seconds each) plus cleanup. Each pytest run is started in its own process group, and the whole group is killed at 10 seconds; a run that is killed, crashes or cannot collect the tests counts as a rejected candidate, and the report is still saved. These are limits Patchwork enforces. They are not a promise about how long a run takes on a given machine; measured seconds go in the evaluation table. | Must | Seeded bug no template covers -> "not fixed", a saved report and the stop reason "candidate limit" or "time limit"; a candidate that turns a loop infinite -> the process group is killed at 10 seconds and the search continues; a candidate that makes pytest exit with an error and no results -> rejected, search continues |
| R10 | NF (usability) | All output is plain text, readable by a screen reader, and every error message says what to do next. | Must | Missing folder -> one line naming the path and the fix ("check the folder path") |
| R11 | NF (Patchwork's own behavior) | Patchwork's own code starts no process except pytest, contains no network code and writes only inside the copy and the output folder; pytest is started with an environment that passes no variables whose names contain KEY, TOKEN, SECRET or PASSWORD. This requirement describes Patchwork's code. It says nothing about the test code pytest runs (R17 covers that). | Must | A code search finds one subprocess call, to pytest, and no import of socket, urllib, http or ssl outside `netguard.py`; a test fixture that prints the environment -> no such variables appear |
| R12 | NF (cost) | The tool calls no AI model and needs no API key, so each use costs $0. | Must | Run with no `.env` file and no key -> completes normally |
| R13 | NF (reliability) | For a run with no timeout and no time-limit stop, on the same approved project with the same Python and pytest versions, the ranked lines, candidate order, chosen template and diff are the same; elapsed seconds may differ. A run that had a timeout or stopped on the 120-second limit is marked "may not repeat" in the report, because its outcome depends on machine speed. Patchwork fixes the hash seed and the test order, sorts every listing and compares two baseline runs (R3). That lowers the chance of nondeterministic test behavior and cannot rule it out. | Must | Run the same input twice with no timeouts -> identical patch.diff and identical report lines except the seconds line; force a time-limit stop -> the report says "time limit; may not repeat" |
| R14 | NF (safety) | Patchwork runs only on instructor-approved sample projects. `approved_projects.json` lists each approved project's name, the SHA-256 of its file manifest and where the instructor's approval is recorded, and the tool refuses any folder whose hash is not listed. Arbitrary or untrusted repositories and public deployment are not approved. | Must | Approved sample folder -> run starts; the same folder with one byte changed -> "project is not on the approved list", exit code 4, pytest never starts; README check -> the rule is in the first screen of the Usage section |
| R15 | F | Removed Nov 29 (was: open a pull request on a new branch). It needs network access and a token, and the container has neither (R17). | Removed | None |
| R16 | NF (mistake guard) | pytest runs with its working directory set to the copy, its home and temp folders pointed at a throwaway folder that is deleted after the run, PYTHONHASHSEED=0, `-p no:cacheprovider`, and Python socket connections blocked while tests run. These guard against honest mistakes and are not a security control. | Must | A sample test that tries to open a socket -> the connection raises an error and that test fails; a sample test that writes to the home folder -> the file lands in the throwaway folder |
| R17 | NF (safety) | Patchwork, its own test suite and every sample test run only inside the course container: no network (`--network none`), a non-root user, no host home folder, the sample project mounted read-only, and no personal information, credentials or confidential code in the image. The tool refuses to start unless PATCHWORK_ISOLATED=1, which only the container image sets. That variable is a tripwire against running on a laptop by mistake; the container is the boundary. | Must | Run with the variable unset -> "run Patchwork inside the course container", exit code 5, pytest never starts; in the container, a sample test that connects to an outside address -> network unreachable; `id -u` in the container is not 0 |

**Traceability and dependencies** (Run Brief Must-do -> requirements -> what must exist first):

| Must-do | Requirements | Depends on |
|---|---|---|
| 1. Refuse unless approved and isolated | R14, R17 | none |
| 2. Work on a copy | R2 | Must-do 1 |
| 3. Baseline twice; stop if the named test passes, pytest cannot run or the runs differ | R3, R10, R13 | R2 (copy) |
| 4. Rank lines by Ochiai | R4, R13 | R2 (copy), R3 (baseline runs with coverage) |
| 5. Six templates, one change at a time | R5, R13 | R4 (ranked lines) |
| 6. Accept only if no earlier pass is lost, twice | R6 | R3 (baseline results), R5 (a candidate) |
| 7. Diff and report | R7 | R6 (an outcome) |
| 8. Limits and "not fixed" | R9, R13 | R5, R6 |
| 9. Evaluation script | R8 | all of the above, plus the approved sample project |
| Templates, Edits, Constraints | R1, R5, R10, R11, R12, R16 | apply to every step |

**Out of scope** (so nobody builds it by accident):
- Any project that is not on the approved list: arbitrary, untrusted or personal repositories, and any repository with real personal information, API keys or confidential code.
- Public deployment, and running outside the course container.
- Languages other than Python; projects with no tests.
- Bugs that need more than one change; more than one failing test per run.
- Writing the failing test for the user.
- A web or chat interface.
- Any AI model at run time.
- Opening pull requests (R15, removed Nov 29).

**Requirements we removed as unnecessary, and why:**
- AI-generated patches. Bhargav's first version was an AI agent. Zaid changed it on Nov 11 to rule-based templates, because an AI call would add cost, a key and output that changes between runs (it would break R12 and R13).
- Growing the sample project from 10 to 15 seeded bugs. Moved to "Should do," because 10 already covers every template and two uncovered cases.
- R15, opening a pull request (removed Nov 29). The container has no network and no token, and public deployment is not approved.
- The "trusted projects" wording (removed Nov 29). The Nov 19 spec said "our sample project" in some places and "trusted projects" in others. Both now say approved sample projects only (R14).

**Open questions** (better listed than guessed):
- How many of the 10 seeded bugs get a plausible patch, how many of those match the known fix and how many pass the hidden tests. The evaluation table answers it at the end of Sprint 2.
- TODO: whether per-test tracing is fast enough on the sample project for two baseline runs and a useful number of candidates before the 120-second stop. We will time it in Sprint 1.
- Decided Nov 29: the empty-or-None guard tries the fixed list in Section 5 (return 0, return None, return an empty list, raise ValueError), in that order, and the tests choose. Still open: whether that list covers the seeded bugs. We check in Sprint 2.
- TODO: whether 10 seconds per test run is enough for every sample test. We will time the full suite before Sprint 2.
- TODO: confirm the exact rewrite lists in Section 5 (which operator each template swaps to) against the seeded bugs. We wrote them before the sample project exists.
- TODO: whether blocking sockets and moving the home folder (R16) breaks any sample test. None should need either one. We check when the sample project is written in Sprint 1.
- Decided Nov 29 (safety), replacing the Nov 19 decision: Patchwork runs only inside a container (R17). The Nov 19 spec chose no container because of the standard-library constraint. That constraint is about what Patchwork's code imports, and a container is where the code runs, so both hold.
- TODO: get the sample project approved by the instructor and record where (a GitHub issue link in `approved_projects.json`). Owner: Zaid, before any run.
- TODO: confirm every team member can run Docker. If one cannot, that member does not run Patchwork or its tests locally.
- TODO: the edit-location cases in Section 5 must pass before the other templates are built (Sprint 1).
- TODO: confirm the gpt-6-luna prices in `prices.json` (Section 9).

**Check:** We replaced "fast" with the 200-candidate limit, the 120-second stop and the 10-second kill (R9), "same output" with the exact fields that must match and the conditions under which they do (R13), and "easy to read" with plain text and next-step error messages (R10). We no longer use "secure" or "safe" for anything Patchwork does by itself: R11 states what Patchwork's own code does, R16 lists mistake guards, and the isolation claim rests on the approved list and the container (R14, R17).
- AI contribution: Claude drafted the stakeholder table, the user stories, the acceptance tests and the traceability table from our brief and the instructor's proposal feedback. The no-AI rule, the limits and the out-of-scope list are the team's (Zaid, Nov 11). On Nov 19 Claude added R16, the crash rule in R9 and the restore rule in R6 from the same feedback. On Nov 29 Claude drafted R17, the rewrites of R2, R3, R6, R7, R8, R9, R11, R13, R14 and R16, and the removal of R15, from the instructor's Nov 27 evaluation. The team must be able to explain each one without the AI.

## 3. Models (Chapter 5)  Owner (Architect): Bhargav Gondesi
**Context model** (what is inside the system, what is outside, what crosses the boundary):

```mermaid
flowchart LR
  U[User at the terminal] -->|folder path, test name, note| P[Patchwork]
  P -->|checks the manifest hash| A[(approved_projects.json)]
  P -->|reads, never writes| O[(Approved sample project, mounted read-only)]
  P -->|copies to, edits| C[(Working copy)]
  P -->|runs| T[pytest]
  T -->|pass or fail per test, lines run| P
  P -->|patch.diff, report.txt| R[(Output folder)]
```

Inside the system: the command line, the approval check, the workspace, the test runner and coverage collector, the fault localizer, the patch generator, the validator and the reporter. Outside: the user, the approved list, the original folder, pytest and the output folder. Everything in the diagram sits inside the course container (R17). Patchwork's own code sends nothing to the network, and the container has no network, which also covers the test code.

**Use cases or a sequence model for the most important story:**

```mermaid
sequenceDiagram
  actor User
  participant CLI
  participant Approval
  participant Workspace
  participant Runner
  participant Tracer
  participant Localizer
  participant Patcher
  participant Validator
  participant Reporter
  User->>CLI: patchwork folder test_name
  CLI->>Approval: check(folder)
  Approval-->>CLI: approved or refused
  CLI->>Workspace: make_copy(folder)
  CLI->>Runner: run_suite(copy, trace=True), two times
  Runner->>Tracer: record_lines(test_id)
  Tracer-->>Runner: lines per test
  Runner-->>CLI: two baselines, lines per test
  CLI->>Localizer: rank_lines(results)
  Localizer-->>CLI: top 20 lines with scores
  loop each line and template, until fixed or limit
    CLI->>Patcher: make_candidate(line, template)
    Patcher-->>CLI: candidate or skipped (did not parse)
    CLI->>Validator: check(candidate, baseline)
    Validator->>Runner: run_suite(copy)
    Runner-->>Validator: results, timed out or crashed
    Validator->>Runner: run_suite(copy) again if the first run passed
    Runner-->>Validator: second results
    Validator->>Workspace: restore_copy()
    Validator-->>CLI: accepted or rejected
  end
  CLI->>Reporter: write_report(outcome)
  Reporter-->>User: patch.diff and report.txt
```

**Class or data model** (main entities and how they relate):

```mermaid
classDiagram
  class RunRequest {
    folder
    test_name
    note
  }
  class TestResult {
    test_id
    passed
    lines_run
  }
  class RankedLine {
    file
    line_no
    score
  }
  class FixTemplate {
    name
    applies_to(line)
    apply(line)
  }
  class Candidate {
    line
    template
    diff
  }
  class Outcome {
    fixed
    candidates_tried
    seconds
    stop_reason
    may_not_repeat
  }
  RunRequest "1" --> "*" TestResult
  TestResult "*" --> "*" RankedLine
  RankedLine "1" --> "*" Candidate
  FixTemplate "1" --> "*" Candidate
  Outcome "1" --> "0..1" Candidate : accepted
```

**State model** (only if the app has modes; otherwise write "no modes"):

```mermaid
stateDiagram-v2
  [*] --> Approving
  Approving --> Refused: not on the approved list or not in the container
  Approving --> Copying: approved
  Copying --> Baseline
  Baseline --> Stopped: named test passes, pytest cannot run or the two runs differ
  Baseline --> Ranking: named test fails in both runs
  Ranking --> Trying
  Trying --> Checking
  Checking --> Confirming: all earlier passes still pass
  Confirming --> Fixed: second run agrees
  Confirming --> Trying: second run differs
  Checking --> Trying: candidate rejected, timed out or crashed
  Trying --> NotFixed: 200 candidates or time limit
  Fixed --> Reported
  NotFixed --> Reported
  Refused --> [*]
  Stopped --> [*]
  Reported --> [*]
```

**Consistency check:** R13 (same input, same output) appeared in no model at first. We resolved it in the sequence model by fixing the order: lines sorted by score, then by file name and line number, and templates always tried in the order listed in R5. R9's 10-second limit was missing from the state model, so Checking now also returns to Trying when a test run is killed. The note in RunRequest is needed by R1 and R7 only, so it is not passed to the search. The crash case in R9 was missing from the state and sequence models, so both now name it. Nov 29: R14 and R17 appeared in no model, so the context model now shows the approved list, the sequence model starts with the approval check, and the state model has Approving and Refused. R3's second baseline run and R6's confirming run were missing, so the sequence model shows both and the state model has Confirming. Outcome now carries the stop reason and the may-not-repeat flag that R7 and R13 need.
- AI contribution: Claude drafted the four diagrams from our brief. The team checked that every participant in the sequence diagram is a module in Section 5. On Nov 29 Claude added the approval, second-baseline and confirming steps to the diagrams.

## 4. Architecture (Chapter 6)  Owner (Architect): Bhargav Gondesi
- Pattern we chose (layered, MVC, client-server, pipe-and-filter, other): Pipe and filter, with each filter in its own module: approval check -> workspace (copy) -> test runner -> coverage collector -> fault localizer -> patch generator -> validator -> reporter. Sommerville (Chapter 6) describes pipe and filter as a fit for data-processing systems where each step transforms its input, and that is what Patchwork does. Keeping each filter separate means each one can be unit-tested with a fixed input and output, without running the others.
- Which non-functional requirements drove it (name the R-numbers): R13 (repeatable output) and R9 (stop at the limit and still report) both need a fixed order of steps with clear handoffs. R2 and R11 are easier to check when only the workspace and the patch generator write files, and only the test runner starts a process. R14 and R17 follow Sommerville's advice (Chapter 6) to keep safety-related operations in one component or a small number of them: `approval.py` is the only module that decides whether a run may start, and `runner.py` is the only module that starts a process and sets the test environment.
- Alternatives we rejected, and why: Layered, because a command-line tool with no stored data gains little from layers. Client-server, because R11 rules out network use. A repository pattern, because the steps pass small results forward and do not need a shared store.
- **If the app uses an AI model:** Patchwork does not use an AI model (R12). No fallback is needed, and the cost per use is $0.

**Decisions log**

| # | Decision | Alternatives | Reason (tie to an R-number) | Consequence |
|---|---|---|---|---|
| D1 | Rule-based fix templates, no AI at run time | An AI agent that writes patches (Bhargav's first idea) | R12 and R13: $0 per use and repeatable output | Fixes are limited to the six templates; two seeded bugs are expected to stay "not fixed" |
| D2 | Ochiai scoring for line ranking | Tarantula; ranking by recent edits | R4 names Ochiai, and it needs only pass or fail per test and the lines each test ran | Needs line coverage per test, which costs one traced run of the suite |
| D3 | Every candidate is checked by rerunning the full suite | Rerun only the named test | R6: a fix must keep every earlier pass | Slower search, held in check by R9's limits |
| D4 | Work only on a temporary copy | Edit in place and undo with git | R2: Patchwork's own edits must not reach the original folder | Disk use doubles for the length of the run (fine for a small sample project). The copy is not a security boundary; the read-only mount in R17 is what protects the original from test code |
| D5 | Find edit targets with the `ast` module. For templates 1 to 5, copy the tree, change one node, and replace the source span of the smallest enclosing expression with `ast.unparse` of the changed expression. Then require `ast.dump` of the new file to equal `ast.dump` of the intended tree | Plain text search and replace on the line; finding the operator's own characters with `tokenize` between the two operands | R5: operator nodes such as `ast.Lt` and `ast.Add` carry no line or column, so there is no "exact span" of an operator to replace. The enclosing expression does have a span, and the tree comparison shows the edit is the one intended change and nothing else | Formatting inside the one rewritten expression is normalized by `ast.unparse`, so the diff can show spacing or parenthesis changes inside that expression. A span that contains a comment is skipped, so no comment is lost. The `tokenize` alternative keeps formatting but needs special cases for parentheses, `not in`, `is not` and line breaks |
| D6 | Start each pytest run in its own process group and kill the whole group after 10 seconds; count it as a rejected candidate | Wait for the 120-second stop only; kill only the pytest process | R9: a template can turn a loop infinite, one hang must not use the whole budget, and a child process a test started must not outlive the run | A slow but valid test could be rejected; we time the sample suite before Sprint 2 (open question). Any timeout marks the run "may not repeat" (R13) |
| D7 | Keep the reduced test environment (throwaway home and temp folders, scrubbed variables, Python sockets blocked) as mistake guards only | Drop it now that there is a container; treat it as the sandbox (the Nov 19 position) | R16: it catches an honest mistake in our own sample tests early and costs a few lines | It is not a security control and is never described as one. Code that avoids Python's `socket` module, or writes by absolute path, is not stopped by it |
| D8 | Run Patchwork and every test only inside a container with no network, a non-root user, a read-only mount of the sample project and no personal data (R17) | The reduced environment alone (the Nov 19 decision, which the instructor's evaluation found does not establish a sandbox); a full virtual machine; a GitHub Codespace | R17 and the instructor's conditional approval: an isolated environment with no personal information, credentials or confidential code. A Codespace has network access and a GitHub token, so it does not meet that. A virtual machine meets it and takes longer to set up | Every team member needs Docker. A container shares the host's kernel, so it is weaker than a virtual machine; we accept that because the only code that runs is our own approved sample project. The original folder is protected by the read-only mount, not by Patchwork |
| D9 | Allow only projects whose manifest hash is in `approved_projects.json` | A warning in the README (the Nov 19 position); a trusted-projects rule the user applies | R14: the Full Spec and the Run Brief disagreed about which projects may run, and a rule in a README is not enforced | Any change to the sample project changes its hash and needs a new entry and a new approval. That is slower, and it is the point |
| D10 | Promise repeatable output only for runs with no timeout and no time-limit stop; make the candidate count the main stop; run the baseline twice and confirm an accepted candidate with a second run | Promise identical output for every run (the Nov 19 R13); drop the time limits | R13 and R9: a stop that depends on the clock depends on machine speed, and a test that passes or fails by chance breaks any promise | A run that hits a time limit is reported honestly as "may not repeat". Two baseline runs and a confirming run cost three extra suite runs. Flaky tests can still slip through two runs |
| D11 | The empty-or-None guard tries a fixed list of conditions and bodies (Section 5) and lets the tests choose | Guess the return value from the function's other return statements or its type hints | R5 and R13: a fixed list is simple to state, test and repeat | Up to eight candidates per parameter. A guard that returns a default can hide a bug instead of fixing it, so the report flags every guard patch for review |
| D12 | Report "plausible patch" (passes the visible tests), "matches the known fix" and "passes the hidden tests" as three separate facts, and never use "correct" | One "fixed" column and one "correct" column (the Nov 19 spec) | R7, R8 and Dijkstra's point that tests show the presence of errors, never their absence | The evaluation table has one more column, and the headline number is smaller and more honest |

- AI contribution: Claude drafted the alternatives and the decisions table. D1 is Zaid's ruling from Nov 11; the Ochiai and seeded-bug ideas are Bhargav's. D7 was added on Nov 19 from the instructor's recommendation to run tests in an isolated environment. On Nov 29 Claude rewrote D5, D6 and D7 and drafted D8 to D12 from the instructor's Nov 27 evaluation; each owner has to confirm them and be ready to defend them.

## 5. Design and implementation (Chapter 7)  Owner: Bhargav Gondesi
- Modules, and the owner of each:

| Module | Owner | Responsibility |
|---|---|---|
| `cli.py` | Zaid Sarwar | Reads and checks the arguments (R1, R10), calls the approval check first, runs the filters in order, enforces the 200-candidate limit and the 120-second stop (R9), prints the outcome |
| `approval.py` | Zaid Sarwar | Refuses to continue unless PATCHWORK_ISOLATED=1 and the folder's manifest hash is in `approved_projects.json` (R14, R17). The only module that decides whether a run may start |
| `workspace.py` | Ishwar Jha | Makes the temporary copy and the throwaway home folder, computes folder checksums, and puts the copy back to its baseline after each candidate (R2, R6, R16) |
| `runner.py` (test runner) | Bhargav Gondesi | Runs pytest on the copy in the reduced environment, in its own process group with a 10-second kill, and turns a hang, a crash or a failed collection into one "rejected" result (R3, R9, R11, R16) |
| `tracer.py` (coverage collector) | Bhargav Gondesi | The pytest plugin that records the lines each test runs (R4) |
| `netguard.py` | Bhargav Gondesi | A second pytest plugin that makes Python socket connections raise an error while tests run. A mistake guard, not a security control (R16) |
| `localizer.py` (fault localizer) | Bhargav Gondesi | Ochiai score per line, tie order and the top 20 (R4, R13) |
| `templates.py` (patch generator) | Zaid Sarwar | The six fix templates, one function each, using `ast` to find and change one node (R5) |
| `validator.py` | Ishwar Jha | Compares a candidate's results with the baseline: named test passes and no earlier pass is lost (R6) |
| `reporter.py` | Ishwar Jha | Writes patch.diff and report.txt (R7) |
| `evaluate.py` and `sample_project/` | Ishwar Jha | The 10 seeded bugs, their known fixes and hidden tests, and the results table (R8) |
| `Dockerfile` and `run_in_container.sh` | Zaid Sarwar (team to confirm) | The course container: Python 3.12 and pytest only, a non-root user, PATCHWORK_ISOLATED=1, started with `--network none` and the sample project mounted read-only (R17) |

**How fault localization works (R4)**
- Collecting coverage: `runner.py` starts pytest on the copy with our coverage collector, `tracer.py`, loaded as a pytest plugin with `-p`. Around each test, the plugin turns on `sys.settrace`, records every (file, line) it runs inside the copy, and writes one JSON file mapping each test ID to its lines and its pass or fail result. This uses only the standard library and pytest. The baseline is collected twice, and the tool stops with "tests are not deterministic" if the two JSON files differ (R3).
- Scoring: for each line, ef = failing tests that run it, nf = failing tests that do not, ep = passing tests that run it. Ochiai score = ef / sqrt((ef + nf) x (ef + ep)).
- Worked example: the sample project has one failing test (average of an empty list) and four passing tests. The division line in `average()` is run by the failing test and by one passing test: 1 / sqrt((1 + 0) x (1 + 1)) = 0.707. The `return` line in a helper that all five tests run scores 1 / sqrt(1 x 5) = 0.447. A line only passing tests run has ef = 0, so it scores 0 and is skipped. The division line ranks first.
- Ties and no coverage: equal scores sort by file name, then line number (R13). Lines no test runs never enter the list.

**How a candidate is made, and exactly where the edit goes (R5, R6)**

The Nov 19 spec said each template "replaces only that node's exact span". That does not work for operators, and the instructor's evaluation asked for the location method to be investigated. In Python's `ast`, expression nodes such as `Compare`, `BinOp` and `Constant` carry `lineno`, `col_offset`, `end_lineno` and `end_col_offset`. Operator nodes such as `ast.Lt`, `ast.Add` and `ast.And` carry no position at all, so there is no span of "the operator" to replace. The method below replaces the expression that owns the operator.

1. Read the file as bytes and parse it with `ast.parse`. A node is a target when its `lineno` equals the ranked line and it is one of the node types in the template table. Nodes inside an f-string (`JoinedStr`) are skipped.
2. Deep-copy the tree and change one node in the copy: one entry of `Compare.ops`, the `op` of a `BinOp` or `BoolOp`, the value of a `Constant`, a bound `e` wrapped as `e + 1` or `e - 1`, or a test wrapped in `not`. The copy is the intended tree.
3. The edit span is the span of the expression that owns the change: the `Compare`, `BinOp` or `BoolOp` node itself, the `Constant` or bound expression for template 3, the test expression for template 4. `col_offset` and `end_col_offset` are UTF-8 byte offsets, not character counts, so the cut is made on the encoded bytes of the line.
4. The replacement text is `ast.unparse` of the changed expression, wrapped in parentheses unless it is a single constant. Parentheses are always valid around an expression, so the surrounding code cannot regroup it.
5. The new file is parsed, and `ast.dump` of it must equal `ast.dump` of the intended tree (the dump leaves out positions). If the file does not parse, or the dumps differ, the candidate is skipped and counted. This check is what shows the edit is the one intended change and nothing else.
6. If `tokenize` finds a comment inside the edit span, the candidate is skipped, because `ast.unparse` would drop the comment.

Template 6 inserts lines instead of replacing a span: the `if` block goes before the first statement of the function body that is not the docstring, indented with the same leading whitespace as that statement. The same `ast.dump` comparison is applied, against a tree with the parsed `if` node inserted.

Edit-location cases that must pass in Sprint 1 before any other template is built (`tests/test_templates.py::test_edit_location_cases`):

| Case | Source line | Expected |
|---|---|---|
| Simple comparison, no spaces | `if a<b:` | One candidate per rewrite; dumps match |
| Chained comparison | `if a < b <= c:` | Each of the two operators is its own target, left to right |
| Parenthesized operand | `x = (a + b) * c` | Changing `+` rewrites only `a + b`; changing `*` rewrites the whole product |
| Operator inside a call | `f(x - 1, y)` | Only `x - 1` is rewritten |
| Non-ASCII text before the target | `s = "é"; n = a + b` | Byte offsets are used, and the string is unchanged |
| Operator inside a string | `s = "a < b" if a < b else ""` | The string is unchanged; only the real comparison changes |
| Two targets on one line | `if a < b and c > d:` | Candidates in left-to-right order |
| Multi-line expression with a comment inside | a call split over three lines | Skipped and counted |
| Expression inside an f-string | `f"{a + b}"` | Skipped |
| Statement that starts on an earlier line | a ranked line in the middle of a multi-line expression | Sub-expressions that start on the ranked line are targets; the rest are not. This is a known limit |

Until these cases pass, the method is a plan and not an established fact.

- Because targets are AST nodes, text inside strings and comments is never a target.
- A candidate that does not parse is counted under "did not parse" in the report, and one that fails the dump comparison under "edit check failed".
- `workspace.py` keeps the copy's original text in memory; `templates.py` writes one candidate, `validator.py` runs the suite through `runner.py`, and `workspace.py` writes the original text back, and undoes any other file change in the copy, before the next candidate, so a rejected change never affects later tests.

**The six templates as exact rules (R5, R13)**

Templates are tried in the order below. On one line, targets go left to right by start column. For one target, rewrites go in the order listed. A candidate whose file text matches one already tried is skipped.

| # | Template | AST target on the ranked line | Rewrites, in order |
|---|---|---|---|
| 1 | Comparison swap | Each operator in a `Compare` node | `<` to `<=`, `<=` to `<`, `>` to `>=`, `>=` to `>`, `==` to `!=`, `!=` to `==`. Then the mirrored direction for the four ordering operators (`<` to `>`, `<=` to `>=`, `>` to `<`, `>=` to `<=`). `is`, `in` and their negations are left alone |
| 2 | Arithmetic swap | The operator of a `BinOp` node | `+` to `-`; `-` to `+`; `*` to `/`; `/` to `*`, then to `//`; `//` to `/`. `%` and `**` are left alone |
| 3 | Bound shift by 1 | An integer constant used as a bound (in a comparison, a `range()` call, an index or a slice), or a `range()` or slice bound that is not a constant | A constant `n` to `n + 1`, then `n - 1`. Any other bound `e` to `e + 1`, then `e - 1` |
| 4 | Condition negation | The test of an `if`, a `while` or a conditional expression | `cond` to `not (cond)` |
| 5 | and/or swap | A `BoolOp` node | `and` to `or`, or `or` to `and`, for the whole node |
| 6 | Empty-or-None guard | The function that contains the ranked line, once per parameter `p` in signature order, skipping `self`, `cls`, `*args` and `**kwargs` | Insert one `if` block as the first statement of the body, after the docstring if there is one. Two conditions, in order: `p is None`; then `p is not None and hasattr(p, "__len__") and len(p) == 0`. For each condition, four bodies, in order: `return 0`, `return None`, `return []`, `raise ValueError("p is empty")` with the parameter's name in place of p. At most eight candidates per parameter |

The guard is the one template that adds a statement. It is still one change: one inserted `if` block. Details the Nov 19 spec left open, decided Nov 29:
- The second condition uses `hasattr(p, "__len__")` so that a number or another value with no length passes through the guard instead of raising `TypeError` inside it.
- The guard is skipped for generator functions (a `return` value means something else there), for `async` functions, and for functions whose body is on the same line as `def`.
- A candidate whose file text matches one already tried is skipped, so a function that already starts with the same guard produces nothing new.
- Which body is right is decided only by the tests, and that is weak evidence: `return 0` can make a crash test pass while hiding the real fault. So every accepted guard patch carries one more report line: "guard patch: returns a default or raises on empty input; check that this is the intended behavior".
- Still to confirm against the seeded bugs in Sprint 2: whether the four bodies are enough, and whether the order should change.

**What happens when a test run goes wrong (R2, R6, R9, R16)**

| Case | How Patchwork notices | What it does |
|---|---|---|
| A test run hangs | pytest is started with `subprocess.Popen(..., start_new_session=True)` and `communicate(timeout=10)` raises `TimeoutExpired` | Kills the whole process group with `os.killpg`, so child processes the test started end too. Counts the candidate as rejected, adds one to the timeout count, marks the run "may not repeat" (R13), restores the copy and moves on |
| pytest crashes or cannot collect the tests | The exit code is not 0 (all passed) or 1 (some failed), or the results file is missing | Same as a hang. On the baseline run, the tool stops with "pytest could not run the tests" (R3) |
| A test changes files inside the copy | After each candidate, `workspace.py` compares the copy's checksums with the baseline | Puts back every file that differs and deletes files that were added, so the next candidate starts clean (R6) |
| A test writes to the home or temp folder | Those paths point to the throwaway folder: `runner.py` sets HOME, USERPROFILE, TMPDIR, TEMP and TMP (R16) | The folder is deleted at the end of the run |
| A test tries to use the network | `netguard.py` replaces `socket.socket.connect` and `connect_ex` with a function that raises `OSError` (R16) | That test fails at the connection line. Code that reaches the network without Python's `socket` module is not stopped by this guard; the container has no network (R17), and that is the control |
| A test changes the original folder | Checksums of the original at the start and end of the run (R2) | Ends with "original folder changed", lists the files and saves no patch. In the container the original is mounted read-only, so the write fails first |
| A test writes somewhere else on the disk by absolute path | Patchwork cannot see this | Not prevented by Patchwork. In the container the process is not root, there are no personal files, and the container is thrown away after the run, so the damage stays inside it |
| The two baseline runs differ | `runner.py` compares the two results files (R3) | Stops with "tests are not deterministic" and exit code 3; no candidates are tried |
| An accepted candidate fails its confirming run | `validator.py` runs the suite a second time (R6) | Rejected, counted as "not confirmed", search continues |
| The folder is not on the approved list | `approval.py` compares the manifest hash (R14) | Refuses with "project is not on the approved list" and exit code 4, before pytest starts |
| Patchwork is started outside the container | `approval.py` finds PATCHWORK_ISOLATED unset (R17) | Refuses with "run Patchwork inside the course container" and exit code 5 |

- Where the logic lives **apart from the display** (so it can be unit-tested): All logic is in the modules above, as small functions with one or two inputs and outputs. Only `cli.py` prints to the terminal, so every other function can be unit-tested without capturing output.
- Why the modules are this small (Sommerville): Chapter 6 ties maintainability to fine-grain, self-contained components, so each filter is its own module and can be replaced without touching the others. Chapter 7 names reuse, configuration management and host-target development as the implementation issues to plan for. Ours are the reuse list and the branching rule below, and the host is also the target, because Patchwork is built and run on the same laptops.
- Design patterns we will use, and where (or "none yet"): Strategy, in `templates.py`: each template has the same two operations (`applies_to(line)` and `apply(line)`), so `cli.py` loops over a list of templates and adding one never touches the others.
- Code or libraries we will reuse, with their licenses: Python 3.12 standard library (PSF License: `ast`, `tokenize`, `difflib`, `hashlib`, `shutil`, `tempfile`, `subprocess`, `sys.settrace`) and pytest (MIT). Patchwork itself is MIT, like se-agent. The container uses Docker and the official `python:3.12-slim` image as the place the code runs; neither is imported by Patchwork. TODO (human check): the license terms of Docker Desktop for student use on each member's machine.
- Branching and review rule (for example: pull request, one approval, tests green): One branch per issue, a pull request into main, one approval from another member, and `uv run pytest` green before merge. Nobody pushes straight to main after Sprint 1 starts.
- Technical debt we are knowingly accepting: Coverage through `sys.settrace` is slower than a coverage library; we accept that to keep the standard-library-only constraint. Templates work on one line at a time, so multi-line bugs are out of scope. `ast.unparse` normalizes spacing and parentheses inside the one rewritten expression, so a diff can show more characters changed than the one operator (D5). Every change to the sample project needs a new approved hash (D9).
- AI contribution: Claude proposed the module split and the Strategy pattern, following the instructor's feedback to separate the runner, coverage collector, fault localizer, patch generator, validator and reporter. Module owners are the team's choice. On Nov 19 Claude drafted the template rules table and the went-wrong table. On Nov 29 Claude drafted the edit-location method and its test cases, the guard details, `approval.py`, the container row and the new went-wrong rows from the instructor's Nov 27 evaluation. None of it has been run yet. The team still has to confirm the rewrite lists and pass the edit-location cases (open questions in Section 2).

## 6. Testing (Chapter 8)  Owner (Quality lead): Ishwar Jha
**Requirement-to-test map** (every Must-do needs at least one):

| Requirement | Test (file::name) | Type (unit / component / system / user) | How we will check it can fail |
|---|---|---|---|
| R1 | tests/test_cli.py::test_note_over_300_chars_rejected | unit | Raise the limit to 400 in the code; the test must fail |
| R2 | tests/test_workspace.py::test_original_folder_unchanged, ::test_reports_original_folder_changed | system | Make the search write to the original path once; the checksum test must fail. Skip the end-of-run comparison; the second test must fail |
| R3 | tests/test_runner.py::test_stops_when_named_test_passes, ::test_stops_when_pytest_cannot_run, ::test_stops_when_baselines_differ | component | Name a test that fails; the test must fail because candidates start. Read a failed collection as an ordinary test failure; the second test must fail. Run the baseline once only; the third test must fail |
| R4 | tests/test_localizer.py::test_ochiai_known_values | unit | Uses the worked example in Section 5 (0.707 and 0.447); swap the formula's denominator and the scores must not match |
| R5 | tests/test_templates.py::test_each_template_one_change, ::test_string_literal_untouched, ::test_rewrites_in_listed_order, ::test_edit_location_cases, ::test_guard_candidates_in_order | unit | Make one template change two nodes, use plain text replace, reverse a rewrite list, cut the line by characters instead of bytes, or swap two guard bodies; the one-change, string, order, dump or guard assertion must fail |
| R6 | tests/test_validator.py::test_rejects_fix_that_breaks_other_test, ::test_confirming_run_required, tests/test_workspace.py::test_copy_restored_after_candidate | component | Check only the named test; the seeded case must then wrongly report a patch. Accept after one passing run; the pass-then-fail double must then be accepted. Skip the restore; the leftover file must be found |
| R7 | tests/test_reporter.py::test_report_fields_present | unit | Remove the stop reason or the "not proven correct" line; the test must fail |
| R8 | tests/test_evaluate.py::test_table_has_ten_rows_and_seven_columns | system | Remove one seeded bug, or merge the known-fix and hidden-test columns; the count must fail |
| R9 | tests/test_cli.py::test_stops_at_candidate_limit, ::test_no_candidate_after_time_stop, tests/test_runner.py::test_hanging_test_killed, ::test_child_process_killed_with_group, ::test_crashed_run_is_rejected | component | Set the limit to 201, start a candidate after the stop, remove the 10-second timeout, kill only the parent, or read a crash as a pass; the counter, timing, process or outcome assertion must fail |
| R10 | tests/test_cli.py::test_missing_folder_message | unit | Change the message text; the assertion must fail |
| R11 | tests/test_runner.py::test_only_pytest_is_run, ::test_env_is_scrubbed, tests/test_docs.py::test_no_network_imports | unit | Add a second subprocess call, pass the full environment, or import `urllib` in a module; the mock, the environment check or the import scan must fail |
| R12 | tests/test_cli.py::test_runs_without_env_or_key | system | Import an AI client at start; the run must error without a key |
| R13 | tests/test_cli.py::test_same_input_same_diff, ::test_time_stop_marked_may_not_repeat | system | Shuffle tied lines randomly; two runs must give different diffs or candidate orders. Drop the flag on a time-limit stop; the report line must be missing |
| R14 | tests/test_approval.py::test_unlisted_hash_refused, tests/test_docs.py::test_readme_states_approved_projects_only | unit | Skip the hash comparison; the changed folder must then start a run. Delete the rule from the README; the test must fail |
| R16 | tests/test_runner.py::test_socket_blocked, ::test_home_is_throwaway | component | Unload the guard plugin, or pass the real home folder; the sample test's connection or write then succeeds and the assertion must fail |
| R17 | tests/test_approval.py::test_refuses_without_isolation_flag; `run_in_container.sh --check` (network unreachable, user is not root, sample mount is read-only) | unit, plus a scripted container check | Remove the flag check; the run must then start. Start the container without `--network none`; the check must report the network as reachable |

**The three most important tests, in plain language** (input -> expected result):
1. Sample project and the failing test for "average() crashes on an empty list" -> a ranked list, a plausible guard patch and a diff where all tests pass in two runs.
2. A seeded bug where one template fixes the named test but breaks another -> that candidate is rejected and the report lists it as tried.
3. The same folder and test run twice, with no timeouts in either run -> two byte-for-byte identical diff files, and the original folder's checksums unchanged.

- Why these levels (Sommerville, Chapter 8): development testing has three levels, unit, component and system, and the map above uses all three. User testing is the fourth entry, with a classmate. The map is our verification: each requirement is checked against this spec. The classmate's run is our validation: we find out whether the report is something a user would trust. Sommerville also repeats Dijkstra's point that testing can show errors are present but not that none are left. That applies to Patchwork's output and to Patchwork itself. A candidate that passes every visible test is reported as a "plausible patch" and nothing stronger. Matching the known fix and passing the hidden tests are reported beside it as more evidence. None of the three is proof, and we do not use the word "correct" for a patch. In the same way, our own tests passing shows that the checks we thought of hold. It does not show Patchwork is correct.
- Regression rule: every seeded-bug run in `evaluate.py` and every acceptance criterion in the Run Brief is also a pytest system test, so `uv run pytest` reruns them after every change. A pull request that turns any of them red is not merged (Definition of Done). Inside Patchwork, R6 is the same idea: a candidate that loses any earlier pass is a regression and is rejected.
- Edge cases we will try to break each Must-do with (zero, negative, empty, huge, missing): an empty note and a note of exactly 300 characters; a missing folder; a folder that is not on the approved list; the approved folder with one byte changed; the isolation flag unset; a test name that does not exist; a line ranked with a score of zero; a bug no template covers; a test that takes longer than 10 seconds on its own; a test that starts a child process and hangs; a test that passes on one run and fails on the next.
- Passing tests versus a right fix: a candidate can make every available test pass and still be wrong, and the hidden tests only lower that risk. For each seeded bug we keep the known fix and two extra hidden tests that the tool never sees. The evaluation script reports three separate columns: "plausible" (all visible tests pass twice), "matches known fix" (the candidate's tree equals the known fix's tree) and "passes hidden tests". It also reports the share of each, candidates tried, candidates that did not parse and timeouts. A patch that passes the hidden tests without matching the known fix is listed for a person to read; the table does not judge it.
- User testing: one classmate outside the team who uses Python but has not seen Patchwork. They run it on the sample project from the README alone, and we want to learn whether the report tells them what changed and whether they would trust the diff.
- What we are deliberately **not** testing, and why: multi-line bugs (out of scope); running directly on Windows or macOS (Patchwork runs only in the Linux container); the strength of the container itself (we use Docker's defaults with the settings in R17 and do not test for escapes); behavior on projects that are not on the approved list beyond the refusal.
- Test command: `uv run pytest`
- AI contribution: Claude drafted the map and the edge cases. The "how we will check it can fail" column follows Whitworth's in-class rule that every function gets a docstring and a unit test of what the docstring says. On Nov 19 Claude added the R16 row, the extra tests for R2, R3, R5, R6 and R9, and the Sommerville paragraph. On Nov 29 Claude added the R17 row, the new tests for R3, R5, R6, R9, R11, R13 and R14, and the evidence-not-proof wording, from the instructor's Nov 27 evaluation.

## 7. Evolution (Chapter 9)  Owner: Zaid Sarwar
- The most likely future change: Adding new fix templates once the evaluation table shows which seeded bugs stay "not fixed" (for example, swapping a function's argument order or changing a wrong variable name).
- Impact analysis: modules, models, requirements and tests that would change, and about how long: `templates.py` gets one new function; `localizer.py`, `validator.py` and the other modules do not change. R5 changes from six templates to seven, the class model gains nothing new (the template is another FixTemplate), `tests/test_templates.py` gets one test, and the sample project may gain one seeded bug. About two to three hours per template.
- What design choice today would make that change easier: Keeping every template behind the same two operations (Section 5, Strategy pattern) and keeping the template list in one place, so the search never names a template directly.
- How this fits Sommerville (Chapter 9): he sorts maintenance into fault repairs, environmental adaptation and functionality addition. A new template is functionality addition, the type that takes the largest share of maintenance effort, so the design keeps it to one file and one test. A Python release that changes `ast` or `sys.settrace` would be environmental adaptation, and it would touch `templates.py` and `tracer.py` only. If the list grows past about ten templates, we would refactor `templates.py` into one file per template first. Sommerville treats refactoring as preventive maintenance.
- Limits that later versions inherit: bug classes no template covers (a change on more than one line, a wrong variable name, a missing statement) end as "not fixed". A valid candidate whose tests need more than 10 seconds is rejected (D6). A "plausible patch" has passed the visible tests, which is evidence and not proof (Section 6). Repeatable output is promised only for runs with no timeout (R13). Use on anything other than approved sample projects in the container would need a real sandbox design and the instructor's approval first (R14, R17).
- AI contribution: Claude drafted the impact analysis. Choosing template growth as the likely change came from the seeded-bug evaluation idea (Bhargav). On Nov 19 Claude added the Sommerville and limits bullets. On Nov 29 Claude revised the limits bullet.

## 8. Decisions we are least sure about
(Prepare to be asked about these.)
- Whether `sys.settrace` coverage is fast enough for two baseline runs plus the search inside the 120-second stop (D2, R9). Not measured yet.
- Whether rerunning the full suite for every candidate is too slow with 20 lines times six templates (D3). If it is, we will order templates by how often they patched seeded bugs, which still keeps R13.
- Whether two uncovered seeded bugs out of 10 is the right share to show the tool's limits honestly.
- Whether the edit-location method (D5) holds on real source: byte offsets, chained comparisons, multi-line expressions and f-strings. It is specified and has test cases; none have been run.
- Whether two baseline runs and one confirming run are enough to catch nondeterministic tests (D10). They catch a test that changes between two runs. They do not catch one that fails once in fifty runs.
- Whether the fixed guard list (D11) is right, and whether a guard that returns a default hides more bugs than it fixes.
- Whether the container settings in R17 are enough. We identified the risk that pytest runs project code with the process's access, and we reduced it with the approved list and the container. We have not removed it: a container shares the host's kernel, and our evidence that the settings work is the scripted check in Section 6, nothing more. That is acceptable only because the code that runs is our own approved sample project with fictional data.
- Whether the run cost in Section 9 is right. The prices come from a third-party listing in `prices.json`, and the estimate assumes reply sizes we have not measured.

## 9. Run plan and cost (se-agent)  Owner (Prompt engineer): Zaid Sarwar
- Prompts in `prompts/` we will use, in order: ch02_software_processes, ch03_agile_development, ch04_requirements_engineering, ch05_system_modeling, ch06_architectural_design, ch07_design_implementation, ch08_software_testing, ch09_software_evolution, implementer. The router picks the order from each prompt's Role and Task; this is the order we expect. None of the first eight writes code files, so the ninth, `prompts/implementer.md` (added Nov 29, 8-section template, one fenced `python` block per file with a bare file name on the first line), writes the code draft and one test file per module. What is verified about it: it has all eight headings, the repo's own checks pass with it in place (`uv run pytest`, 143 passed), and its output rules match how `prompt_router.py` saves files (bare names, `python` blocks). What is not verified: it has never been run on a model, so the checklist item "tested on `examples/water-tracker.md` with the cheap model" is still open and needs the instructor's account or a free provider.
- Model (use `gpt-6-luna` for iteration; ask before using a stronger one): gpt-6-luna for every run.
- What the coding agent should build first, and how we check it: run 1 asks for the minimum working version only (approval, workspace, runner, tracer, localizer, one template, validator, reporter). Before we merge any of it, we check: every file has a docstring and a unit test, `uv run pytest` passes, the Ochiai unit test matches the worked example in Section 5, and running it on seeded bug 1 leaves the original folder's checksums unchanged. Anything that fails a check becomes an issue for the owner in Section 5, and nothing the agent wrote is merged without the same review as human code. Run 2 adds the other five templates and the evaluation script, checked the same way.
- Planned runs (default: one per sprint):

| Run | Sprint | Prompts | Model | Estimated cost (`uv run python cost_estimate.py docs/RUN_BRIEF.md`) |
|---|---|---|---|---|
| 1 | 1 | The eight chapter prompts plus `implementer.md` | gpt-6-luna | $0.01 light (4 steps, 66,448 tokens), $0.02 typical (6 steps, 134,228 tokens), $0.04 heavy (8 steps, 274,865 tokens). Rerun Sun Nov 29 with all nine prompts and the 3,989-character Run Brief |
| 2 | 2 | ch07, ch08 and `implementer.md`, with run 1's records as prior work | gpt-6-luna | $0.01 light (61,820 tokens), $0.02 typical (127,568 tokens), $0.04 heavy (266,174 tokens). Run Sun Nov 29 with `--prompts` pointed at a folder holding those three files |

- What these estimates do and do not establish: `cost_estimate.py` never calls a model. It assumes 3,500-token replies and at most 8 steps. Run 1 has nine prompts, the router allows 12 steps, and a code-writing reply can be far longer than 3,500 tokens (the limit is 16,000). The upper bound by our own arithmetic, at 12 steps, the 60,000-token input budget and 16,000-token replies, plus 4,000-token router replies: 720,000 input and 240,000 output tokens, about $0.19 at the listed $0.10 and $0.50 per million. That is about 960,000 tokens, close to the run guard of 1,000,000, so a worst-case run would be stopped by the token guard long before the $2.00 guard. The prices in `prices.json` are dated 2026-10-20 and marked "third-party listing, verify on OpenAI's pricing page"; we have not verified them. The real cost of a run is the `usage.json` the instructor posts back, and we will record it here after run 1.

- Before we request a run, we confirmed: `uv run pytest` passes (143 passed, Nov 29) / Run Brief is 4,000 characters or fewer (3,989) / each prompt follows the 8-section template (all nine). Not yet confirmed: `implementer.md` tested on the example brief; the sample project approved by the instructor.

## 10. Run Brief
The Run Brief is `docs/RUN_BRIEF.md`. It was rewritten on Sun Nov 29 from the instructor's Full Spec evaluation, which found that it disagreed with this spec about which projects may run and that it left out repair-template details the agents need. It now states the same restriction as this spec (approved sample projects only, inside the container), carries the six templates as exact rules (targets, rewrite order, the guard's conditions and bodies), has an Edits section with the location method, and states the conditions for repeatable output and the evidence-not-proof rule. Its nine Must-dos match the traceability table in Section 2.

- Characters in our Run Brief: 3,989
- What we cut to fit, and why it was safe to cut: the Users section became one sentence; the Should-do section (R15 was removed); the long Quality paragraph (the module names stay); "Unapproved folder: refused" and "Original unchanged" from Acceptance (Must-dos 1 and 2 already say both); the open questions about the guard and the sandbox (both decided); the detail of how coverage is stored. Still only in this Full Spec: the edit-location test cases, the went-wrong table, the exit codes, stakeholders, process, the models, the decisions log and the test map. The agents get every Must-do, every template rule, every limit and the acceptance checks in the Run Brief.

## 11. Presentation notes (six beats; every member speaks)
| Beat | Who | One sentence we will say |
|---|---|---|
| 1. Problem, user, Must-dos (Ch 4) | Zaid Sarwar | Patchwork suggests a rule-based patch for one failing Python test, with no AI, and this semester it runs only on instructor-approved sample projects inside an isolated container. |
| 2. Process choice and Definition of Done (Ch 2, 3) | Ishwar Jha | We worked in three sprints, and nothing counted as done until it had a test that could fail and another member's approval. |
| 3. Context model and one more model (Ch 5) | Bhargav Gondesi | The context model shows Patchwork checks the approved list first and only runs pytest, and the state model shows every run ends in a refusal, a stop message or a saved report. |
| 4. One architecture decision: chosen, rejected, which requirement forced it (Ch 6) | Bhargav Gondesi | We chose a container over our earlier filtered environment, because pytest runs project code with the process's access and R17 needs real isolation; we name the risk that is left. |
| 5. Three most important tests, and how we know they can fail (Ch 8) | Ishwar Jha | Our key tests check that the original folder is unchanged, that a patch which breaks another test is rejected, and that two runs with no timeouts give the same diff; each fails when we break that rule on purpose, and passing them is evidence, not proof. |
| 6. Likely change, Run Brief, cost plan (Ch 9, 4) | Zaid Sarwar | A new template touches one file and one test, our Run Brief is 3,989 characters, and a run is estimated at one to four cents on gpt-6-luna, to be confirmed by the first real usage report. |

## 12. Response to the Full Spec evaluation (instructor, Fri Nov 27, 2026)
Provisional grade 82/100, with 4 presentation points pending. This revision was made on Sun Nov 29 for the final project. It does not change the submitted Assignment 2.

| # | Concern in the evaluation | What changed | Where | What is still open |
|---|---|---|---|---|
| 1 | pytest runs project code with access to the host; a copy, filtered variables and blocked sockets are not a sandbox | Patchwork and its tests run only in a container with no network, a non-root user, a read-only sample mount and no personal data. The reduced environment is kept and renamed a mistake guard | Section 0, R16, R17, D7, D8 | The container has to be built and its check run; every member needs Docker |
| 2 | The Full Spec and the Run Brief disagreed about which projects may run | One rule in both documents: instructor-approved sample projects only, enforced by a hash list. "Trusted projects" is gone from both | Section 0, R1, R14, D9, Run Brief Must-do 1 and Out of scope | The instructor has to approve the sample project |
| 3 | Deterministic output cannot be guaranteed with time-based stops and nondeterministic tests | R13 now promises repeatable output only for runs with no timeout and no time-limit stop. The candidate count is the main stop, the baseline runs twice, an accepted candidate is confirmed by a second run, and other runs are marked "may not repeat" | R3, R6, R9, R13, D10 | Two runs do not catch a rarely flaky test |
| 4 | The exact source-location strategy for AST operators needs investigation | Operators have no position in `ast`, so the method replaces the owning expression's byte span with `ast.unparse` output and checks the result with `ast.dump`. Ten test cases are listed | Section 5, D5, Run Brief Edits | The cases have not been run. They are the first Sprint 1 task for `templates.py` |
| 5 | The empty-input repair template was underspecified | Two conditions and four bodies in a fixed order, the insertion point, the skip rules and a report flag | Section 5 template 6, D11, Run Brief T6 | Whether the list fits the seeded bugs |
| 6 | Passing visible and hidden tests is evidence, not proof | "Fixed" and "correct" are replaced by three separate facts: plausible patch, matches known fix, passes hidden tests. The report says "not proven correct" | Section 0, R7, R8, D12, Section 6 | None |
| 7 | Security and performance guarantees exceeded what the implementation can establish | R11 now describes Patchwork's own code only. R9 states limits Patchwork enforces, not how long a run takes. "Never", "always" and "secure" claims about test code were removed | Section 0, R2, R9, R11, R16, Section 2 Check, Section 11 | Timing is unmeasured until Sprint 1 |
| 8 | The implementation prompt and the final cost estimates require verification | `prompts/implementer.md` now exists and passes the repo's checks. The estimates were rerun with it, and an upper bound and the unverified price source are stated | Section 9 | The prompt has not been run on a model; prices are unverified; real cost comes from the first `usage.json` |
| 9 | Repair-template details were absent from the Run Brief | The Run Brief now holds all six templates as exact rules and the edit method, in 3,989 characters | `docs/RUN_BRIEF.md`, Section 10 | None |
| Conditional approval | Proceed only with instructor-approved sample projects in an isolated environment with no personal information, credentials or confidential code; no arbitrary repositories, no public deployment | Adopted as R14 and R17 and as Out of scope items | Section 0, Section 2 | Approval of the sample project has to be requested and recorded |

- What each member should be ready to explain without notes: the Ochiai formula and the worked example (Bhargav); why operators have no span and how the dump check works (Zaid); why two baseline runs and a confirming run, and what they miss (Ishwar); why the container, and what it does not protect against (all three).
- AI contribution: Claude (Fable 5.2) drafted this section and the Nov 29 changes it lists, from the instructor's evaluation. Zaid reviewed them. Bhargav and Ishwar have not yet reviewed the changes to their sections.
