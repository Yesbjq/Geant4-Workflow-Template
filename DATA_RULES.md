# Data Rules

## 1. Purpose

This file defines a minimal data management convention for Geant4 projects.
It covers result files, logs, and interrupted outputs so that files remain traceable and reusable.

The main goals are to avoid:

- unnamed or context-free output files
- temporary and formal outputs mixed together
- inconsistent file naming across similar runs
- archived results that cannot be traced back to parameters

## 2. Directory Responsibilities

### 2.1 `build/`

`build/` is the build and temporary runtime directory.

Suitable contents:

- compiled executables
- CMake-generated files
- output from the latest temporary run
- temporary post-processing scripts

Not suitable for long-term storage:

- undocumented historical outputs
- multiple generations of formal archived results

Rules:

- Treat newly generated files in `build/` as temporary by default.
- If a result should be kept, rename it and move it out of `build/`.
- `build/` should normally be ignored by Git.

### 2.2 `run_time/`

`run_time/` is the formal result archive directory.

Suitable contents:

- reusable outputs from confirmed parameter sets
- results that support figures, reports, or comparisons
- archived outputs intended for later post-processing

Rules:

- Files placed in `run_time/` must carry recognizable parameter information.
- If the filename does not fully describe the run, add a note in `RESULTS.md` or another index document.
- Large binary result files should normally stay out of Git.

### 2.3 `logs/`

`logs/` stores runtime logs and execution state.

Suitable contents:

- background run logs
- `.status` files
- `.pid` files
- `.current` or progress files
- failure records

Rules:

- Log names should identify the corresponding task or script.
- Status files should distinguish `running`, `completed`, `interrupted`, and `failed`.
- Logs are for debugging and execution tracking, not for formal scientific archiving.

## 3. Result Naming Rules

General principles:

- Put the physical observable first.
- Follow with key parameters in a consistent order.
- Use `p` instead of `.` inside decimal parameters.
- Add explicit tags for debug, partial, or failed outputs.

Recommended format:

```text
<observable>_<key1>_<key2>_<tag>.root
```

Examples:

```text
neutron_population_11p2cm.root
dose_2mm_1e6.root
spectrum_14mev_5cm_test.root
hits_11p2cm_1000ns_1e6_partial.root
hits_11p2cm_1000ns_1e6_failed_exit1.root
```

Recommended parameter forms:

- Length: `10cm`, `11p5cm`, `2mm`
- Time: `200ns`, `1us`
- Event count: `1e5`, `1e6`
- Model tag: `qgsp_bic_hp`, `nowendt`
- State tag: `test`, `debug`, `partial`, `failed`

## 4. Minimum Metadata Requirements

Every formal result worth keeping should be traceable to:

- source macro name
- key geometry parameters
- key runtime limits
- event count
- physics list or special physics options
- generation date

If the filename alone is not enough, add an entry to `RESULTS.md`.

## 5. Recommended Result Index

When archived outputs accumulate, maintain `RESULTS.md`.
Each result entry should at least include:

- file name
- parameter set
- purpose
- source macro
- whether it was used in plots, reports, or publications

## 6. Archival Workflow

After a run:

1. Check whether the output in `build/` is only a temporary test artifact.
2. If it should be kept, rename it according to the naming rules.
3. Move it into `run_time/`.
4. Record meaningful data-generation changes in `CHANGELOG.md` if relevant.
5. Add it to `RESULTS.md` if it becomes part of the formal result set.

If a long task was interrupted:

1. Check `logs/*.status`, `logs/*.pid`, and `logs/*.current`.
2. Read the matching log file before trusting any remaining output.
3. Rename unfinished outputs with tags such as `partial` or `failed_exit<code>`.
4. Do not treat interrupted outputs as formal results until verified.
