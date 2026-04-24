# Session Rules For This Directory

## 1. Purpose

This file defines a minimal, reusable workflow for maintaining a Geant4 project.
It answers three questions:

- What to read before continuing work
- How to keep code, macros, scripts, and documentation consistent while editing
- How to finish a work session cleanly and cooperate with Git

Data naming and archival details belong in `DATA_RULES.md`.

## 2. Before Starting Work

Before continuing any Geant4 project, check context in this order:

1. `README.md`
   - Confirm project goal, directory layout, build method, and runtime entry points.
2. `SESSION_RULES.md`
   - Confirm maintenance workflow and documentation rules.
3. `CHANGELOG.md`
   - Review the latest important changes to avoid repeating old work.
4. `DATA_RULES.md`
   - If the task affects outputs, logs, or archives, confirm naming and archival rules.
5. Task-related source, macro, and script files
   - Geometry tasks: read detector construction first
   - Source tasks: read primary generator first
   - Physics tasks: read physics list first
   - Scoring tasks: read run / event / stepping / stacking actions first
   - Runtime configuration tasks: read macros and messenger classes first

Before editing, confirm:

- Whether this task changes source code, macros, scripts, docs, or only post-processing
- Whether geometry, materials, physics, source terms, scoring logic, or outputs will change
- Whether new UI commands or macro parameters are needed
- Whether new long-term result files will be generated

## 3. File Management Rules

### 3.1 Source And Scripts

- Keep implementation files in `include/` and `src/`.
- Keep helper scripts in `scripts/`.
- If a file is retained only for reference and is not used by the main executable, state that in `README.md`.
- If the responsibility of a class, script, or directory changes, update `README.md`.

### 3.2 Macro Files

- Macro names should state their purpose directly.
- Separate production macros, test macros, visualization macros, and scan macros.
- Each production macro should preferably state its purpose, key parameters, and expected output near the top.

### 3.3 Documentation

- `README.md` explains what the project currently is.
- `SESSION_RULES.md` explains how the project is maintained.
- `DATA_RULES.md` explains how outputs are managed.
- `CHANGELOG.md` records important changes.
- `RESULTS.md` indexes reusable result files when needed.
- Reports, analysis notes, and paper drafts should live in separate documents.

## 4. Documentation Update Rules

Before ending a session, update documentation if any of the following happened:

- Files were added
- Files were removed
- File responsibilities changed
- UI commands or macro parameters changed
- Output format or data meaning changed
- New long-term result files were generated

Minimum documentation requirements:

- If behavior changed, update `README.md`.
- If workflow rules changed, update `SESSION_RULES.md`.
- If output management rules changed, update `DATA_RULES.md`.
- If the change is independently meaningful, add an entry to `CHANGELOG.md`.
- If new formal results were produced, add parameter notes or a result index entry.

## 5. Git Workflow

Recommended minimum workflow:

1. Run `git status` before starting.
2. Run `git diff` after changes and confirm nothing unrelated was modified.
3. Update the relevant documentation.
4. Run `git status` again before finishing.
5. Make each commit describe one clear purpose.

Recommended commit message form:

```text
<type>: <summary>
```

Suggested types:

- `feat`
- `fix`
- `docs`
- `data`
- `refactor`

Do not commit large build artifacts, logs, or temporary outputs unless the repository is explicitly meant to archive them.

## 6. End-Of-Session Checklist

Before finishing, check:

- New files are described in `README.md`
- Behavior changes are documented correctly
- New results follow `DATA_RULES.md`
- `git diff` contains only task-related changes
- `CHANGELOG.md` has been updated if needed

At the end of a session, the repository should make it easy to answer:

- What changed
- Why it changed
- Whether the simulation meaning changed
- Whether new data was produced
- What should be read first next time
