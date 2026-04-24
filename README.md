# Geant4 Project Template

## 0. Document Roles

This template separates project information by responsibility:

- `README.md`
  - Explains what the current Geant4 project is, how it is organized, and how to build and run it.
- `SESSION_RULES.md`
  - Defines the maintenance workflow, update rules, and Git collaboration conventions.
- `DATA_RULES.md`
  - Defines how result files, logs, and interrupted outputs are named and archived.
- `CHANGELOG.md`
  - Records important project changes.
- `RESULTS.md`
  - Indexes archived result files when the project starts accumulating reusable outputs.
- analysis/report documents
  - Record problem-specific physics background, methods, plots, and conclusions.

## 1. Project Purpose

Replace this section with a concise description of the current Geant4 project.

Recommended minimum content:

- What physical problem the project models
- Which Geant4 example or legacy code it was derived from
- What the executable produces
- What the main observable or output file is

Example placeholders:

- Geometry:
  - `<describe detector / target / world>`
- Source:
  - `<describe primary particle, energy, spatial distribution>`
- Physics:
  - `<describe physics list and any special options>`
- Output:
  - `<describe ROOT / CSV / ntuple / scorer output>`

## 2. Current Behavior Summary

Summarize only the current implemented behavior.

Suggested subsections:

### 2.1 Geometry And Materials

- World volume: `<...>`
- Main target or detector: `<...>`
- Material definitions: `<...>`
- Runtime-adjustable geometry parameters: `<...>`

### 2.2 Primary Generator

- Primary particle: `<...>`
- Energy: `<...>`
- Position sampling: `<...>`
- Direction sampling: `<...>`
- Number of primaries per event: `<...>`

### 2.3 Physics Configuration

- Main physics list: `<...>`
- Extra registered physics: `<...>`
- Special process or model switches: `<...>`
- Any retained but currently unused physics code: `<...>`

### 2.4 Scoring And Output

- Event-level quantities: `<...>`
- Run-level quantities: `<...>`
- Output file name(s): `<...>`
- Output tree / ntuple columns: `<...>`

### 2.5 Runtime Limits Or UI Commands

List any important macro commands or built-in limits, for example:

- `/detector/...`
- `/source/...`
- `/analysis/...`
- `/run/...`

Explain what each one changes.

## 3. Directory Structure

Document only files and folders that are actually part of this project.

### 3.1 Root Directory

- `CMakeLists.txt`
  - CMake build entry.
- `GNUmakefile`
  - Optional legacy Geant4 make entry, if still kept.
- `*.mac`
  - Runtime macros. Split by purpose such as production, test, visualization, and scan.
- main program source
  - Run manager setup, detector registration, physics registration, and UI / batch entry.
- `README.md`
  - Project overview and structure.
- `SESSION_RULES.md`
  - Maintenance workflow.
- `DATA_RULES.md`
  - Data naming and archival rules.
- `CHANGELOG.md`
  - Important changes.
- `RESULTS.md`
  - Result index, if used.

### 3.2 `include/`

List major classes and their responsibilities:

- detector construction
- messenger classes
- primary generator
- event / run / stepping / stacking actions
- physics list
- analysis backend selection

### 3.3 `src/`

List source files matching the headers above and summarize what each one implements.

### 3.4 Runtime Directories

- `build/`
  - Build output and temporary run output.
- `run_time/`
  - Archived formal results.
- `logs/`
  - Background run logs, status files, PID files, and failure records.
- `scripts/`
  - Batch scripts, helper scripts, cleanup tools, and post-processing helpers.

## 4. Build And Run

Fill in the actual commands used in this repository.

Typical CMake flow:

```bash
mkdir -p build
cd build
cmake ..
make -j
```

Typical batch run:

```bash
cd build
./<executable> ../run1.mac
```

Typical interactive run:

```bash
cd build
./<executable>
```

## 5. Maintenance Notes

Use this file to describe the current project.
Do not duplicate change history or detailed data archival rules here.
