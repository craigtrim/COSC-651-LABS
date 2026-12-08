# COSC-651 Labs

Student notebooks, unfinished implementation functions, supplied tools, and synthetic public data for COSC-651: Agentic AI at Maryville University.

Start from this repository before Week 1. Keep your work in your individual course repository and give the instructor access. The assigned lab, submission requirements, and course rubric in Canvas define the work to complete.

The [cosc-651-core package](https://pypi.org/project/cosc-651-core/) supplies the Claude Pro adapter and bundled public resources for the LangChain notebooks. The separate maintenance runtime is in `src/maintenance_course/`, with its fixtures in `data/` and checks in `tests/`. Use expected labels for evaluation, outside model requests. The tests check supplied infrastructure; passing them does not complete an assignment.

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

Weeks 2 through 8 build one support agent for a store that sells event tickets, so keep each week's code. Each of those weeks also has a notebook ending in `A`, which is a demonstration and isn't graded. Those notebooks read the store's cases and policies from `cosc-651-core`.

## Run the Claude Pro notebooks

Open a weekly A/B notebook in Colab or local Jupyter and run its setup cells in order. Week 1 A tests the Claude Code login directly. Week 1 B and the Weeks 2 through 8 notebooks install the latest course package:

```python
%pip install -q --upgrade "langchain>=1,<2" cosc-651-core
```

Each notebook also installs the libraries needed that week. Its adapter and bundled resources work without cloning this repository or downloading companion files. Claude Code installation, your Claude Pro login, and the course API key remain in the notebook setup where needed.

See the [package documentation](https://craigtrim.github.io/cosc-651-core/) for adapter and resource examples. Save your code and run outputs before a Colab runtime disconnects.

## Run the supplied checks

Use the configured course Python environment. From this checkout's root:

```bash
python -m pip install -e ".[course]"
python -m pytest
python -m maintenance_course.cli run --case D01 --output artifacts/readiness.json
```

The separate Week 1 prompt-comparison notebook, `week-01/week-01.ipynb`, uses the maintenance runtime in this checkout. Open it from the repository root or its week folder. Keep unfinished student functions disabled until you implement them.

For that notebook and the maintenance checks, Colab needs the checkout in its runtime filesystem. Opening the notebook from GitHub alone does not transfer those maintenance sources. After placing your checkout there, use `%pip` for the editable installation command above.

Fixture mode is the default. Its scripted responses check software behavior, not model quality. Follow the course setup guide before enabling live requests, and keep the model and settings fixed within each comparison. Never commit credentials.
