# COSC-651 Labs

Student notebooks, unfinished implementation functions, supplied tools, and synthetic public data for COSC-651: Agentic AI at Maryville University.

Start from this repository before Week 1. Keep your work in your individual course repository and give the instructor access. The assigned lab, submission requirements, and course rubric in Canvas define the work to complete.

The shared Python support is in `src/maintenance_course/`. Public cases, CSV fixtures, versioned policies, and scoring labels are in `data/`. Use expected labels for evaluation, outside model requests. The tests check supplied infrastructure; passing them does not complete an assignment.

| Week | Notebook | Student implementation |
| --- | --- | --- |
| 1 | [Three prompt versions](week-01/week-01.ipynb) | Prompt replies and comparisons in the notebook or your chosen files |
| 2 | [A support agent that reads policy](week-02/COSC-651-Week-02-B.ipynb) | A policy tool |
| 3 | [An agent that reviews its replies](week-03/COSC-651-Week-03-B.ipynb) | A critic and a review loop |
| 4 | [Choosing tools for an agent](week-04/COSC-651-Week-04-B.ipynb) | Tools for the store's systems and a shortlist |
| 5 | [An agent that remembers](week-05/COSC-651-Week-05-B.ipynb) | An MCP server that keeps notes |
| 6 | [Finding out how good your agent is](week-06/COSC-651-Week-06-B.ipynb) | A grader, one improvement and a judge |
| 7 | [An agent that plans before it acts](week-07/COSC-651-Week-07-B.ipynb) | Plan checks and the code that carries out a plan |
| 8 | [A support team](week-08/COSC-651-Week-08-B.ipynb) | Triage, research, drafting and review agents |

Weeks 2 through 8 build one support agent for a store that sells event tickets, so keep each week's code. Each of those weeks also has a notebook ending in `A`, which is a demonstration and isn't graded. The store's data is in `data/store/`.

## Run the supplied checks

Use the configured course Python environment. From this checkout's root:

```bash
python -m pip install -e ".[course]"
python -m pytest
python -m maintenance_course.cli run --case D01 --output artifacts/readiness.json
```

Open the notebook for the assigned week from either the repository root or that week's folder. The notebook locates the shared sources in this checkout. Keep unfinished student functions disabled until you implement them.

Google Colab and local Jupyter use the same source files and assignment requirements. Colab needs the checkout in its runtime filesystem; opening a notebook from GitHub alone does not transfer its companion files. After placing your checkout there, use `%pip` for the installation command above. Save source changes and evidence before the runtime disconnects.

Fixture mode is the default. Its scripted responses check software behavior, not model quality. Follow the course setup guide before enabling live requests, and keep the model and settings fixed within each comparison. Never commit credentials.
