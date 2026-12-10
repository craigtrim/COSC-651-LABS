# Student lab sources

This public repository contains the supplied support and unfinished student work for COSC-651. Weekly assignment instructions and the course rubric are delivered separately in Canvas.

## Local repository relationships

Craig's checkout is `D:\git\cosc\651\content\labs`, origin `https://github.com/craigtrim/COSC-651-LABS.git` (public). Read the parent workspace and course `AGENTS.md` files. Authored assignment pages, the shared rubric, and private instructor evidence belong in `../master`. The package students install is developed in `../core`. The private term record is `../../terms/2027-sp2`.

Use the shared Python 3.11 interpreter at `../master/.venv/Scripts/python.exe` for local infrastructure checks; this checkout has no separate virtual environment. Master installs this repository editable as `../labs[course]`. Approved store data under `data/store/` is also bundled in `../core/src/cosc651_core/data/store/`; keep intended public-data changes consistent. These paths describe Craig's source workspace, not a requirement to bootstrap student notebooks from sibling checkouts.

## Notebook and runtime rules

- Keep shared support in `src/maintenance_course/`, public data in `data/`, tests in `tests/`, and unfinished weekly functions in `student_work/`. Each `week-NN/` contains its maintained notebook.
- Preserve function signatures, case identifiers, scoring labels, tool boundaries, and decision budgets. Do not fill student TODOs during infrastructure maintenance.
- Keep supplied baselines and scripted fixtures distinct from assessed student implementations and actual model runs.
- Expected public labels belong in evaluation, outside model requests. Never track or publish reserved cases, instructor solutions, grading records, or private worked answers. Craig's local instructor solutions belong in `solutions/week-NN/`; ignore the entire `/solutions/` folder at the repository root.
- Instructor solutions must be standalone Colab notebooks with the complete implementation in their cells. Use Markdown between code cells; do not make a Python script, a `__main__` driver, or another private solution file a prerequisite.
- Edit authored notebook cells and documentation directly. Do not generate or overwrite their content from scripts or templates. Preserve existing prompts and saved evidence.
- Put notebook instructions and explanations in concise Markdown cells immediately before the relevant code cells. Use plain headings, paragraphs, and lists. Keep code cells free of comments. Use blank lines to separate setup, message preparation, loop steps, tool execution, and output.
- Demonstrations use `cosc-notebook-demo` only. Deliver standalone HTML under `demonstrations/week-NN.html`; do not create or restore separate A demonstration notebooks. Keep assessed lab notebooks and their TODOs intact. Source recordings, editable diagrams and build sources live in the corresponding local demo project; private histories and retired notebook snapshots belong in the course master's private instructor and errata folders.
- Fixture mode is the default. Live model calls require explicit selection and configured access. Preserve failures and disclose fixture, live, browser-assisted, and replay evidence accurately.
- Keep credentials, environments, generated caches, and scratch artifacts out of Git.
- Install the latest published `cosc-651-core` with `--upgrade` and no version pin in notebooks. Preserve compatibility bounds for other dependencies.
- Use `cosc651_core` for the Claude Pro adapter and its bundled public resources. Do not restore local adapter copies or clone/path bootstrapping for the LangChain notebooks. Keep student-authored servers and run outputs local to the notebook workspace.
- Lab outcomes must be independent of the actual run date. Use date-format questions without calendar dates, and calculate deadlines from supplied case/reference dates rather than the computer's current date.
- Run `python -m pytest` for supplied infrastructure changes. Execute notebook checks into separate temporary copies; keep intentional student work disabled.
