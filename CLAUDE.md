# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

This repo is public, and students clone it. Anything committed here is visible to them.

## Commands

Labs has no venv of its own. Use the course master's, which has this checkout installed editable with the `course` extra:

```powershell
$py = "..\master\.venv\Scripts\python.exe"
& $py -m pytest tests -q
& $py -m pytest -q tests/test_runtime.py::test_malformed_reports_return_errors
& $py -m ruff check .
& $py -m maintenance_course.cli run --case D01 --output artifacts/readiness.json
```

The CLI runs in fixture mode unless given `--mode live`. It also takes `--workflow direct|fixed`, `--student MODULE:FUNCTION` and the `mcp`, `flow` and `crew` subcommands. `artifacts/` is gitignored. Set `PYTHONIOENCODING=utf-8` when piping CrewAI output.

## Layout

- `week-NN/COSC-651-Week-NN-B.ipynb`: the lab notebook for each week. These use `cosc-651-core` from PyPI. Week 1 also has `week-01.ipynb`, which uses the maintenance runtime in this checkout.
- `src/maintenance_course/`: the synthetic maintenance runtime behind Week 1's prompt comparison and the supplied checks: fixture and live models, an MCP client and server, a CrewAI bridge and a review browser.
- `data/`: public fixtures, prompts and cases. `data/store/` matches `cosc651_core/data/store/` in `../core`; change both together.
- `student_work/`: where students' implementations go. It ships with only `__init__.py`.
- `demonstrations/week-NN.html`: standalone `cosc-notebook-demo` replays. Their source recordings and private histories stay in `../master`.
- `solutions/`: gitignored. Craig's local instructor solutions, with their own `AGENTS.md`.
