## Purpose

This file gives concise, repository-specific guidance for automated coding agents (Copilot-style agents) to be immediately productive in this workspace.

---

## Repo snapshot (discoverable facts)

- Repository name: `Data-Scientist`
- Branch: `main`
- Files present: `README.md` (contains only the project title)

There is no source code, no tests, no CI workflows, and no packaging/requirements files in the repository at the time of inspection.

---

## High-value first actions for an agent

1. Create a minimal, explicit project scaffold before writing non-trivial code. Typical scaffold to propose and create:
   - `pyproject.toml` or `requirements.txt` (pick one; prefer `pyproject.toml` if building a package)
   - `src/<project_name>/` for library code
   - `notebooks/` for exploratory work (name notebooks like `01-explore-data.ipynb`)
   - `data/` (git-ignored by default) and `data/README.md` describing expected input files
   - `tests/` with at least one pytest test
   - `.github/workflows/ci.yml` for CI (basic Python test matrix)

2. Update `README.md` with a short ``Quick start`` showing how to install/run the scaffold (tools, Python version).

3. Add a minimal `LICENSE` file if the repo owner hasn't provided one and the user asks for it.

Note: The scaffold above is a recommendation derived from typical data-science repo layouts; an agent should only create files after confirming with the human user or when explicitly asked to implement a feature.

---

## Concrete conventions and examples to follow when creating code

- Python: target modern CPython (3.10+) unless the user requests otherwise.
- Put importable library code under `src/<project_name>/` and keep notebooks for analysis only.
- Tests: use `pytest`. Example test path: `tests/test_smoke.py` with a simple import and function smoke test.
- Notebooks: keep outputs cleared before committing. Use descriptive filenames with numeric prefixes for ordering.
- Data: do not commit raw data. Add `.gitignore` entries and create `data/README.md` describing expected shapes/formats.

Examples (these are file names/paths agents should create or reference):
- `pyproject.toml` (tool.poetry or PEP 621 project metadata)
- `src/data_scientist/__init__.py`
- `notebooks/01-exploration.ipynb`
- `tests/test_basic.py`
- `.github/workflows/ci.yml`

---

## Merge strategy for existing `.github/copilot-instructions.md`

If this file already exists in the repo, preserve any repository-specific sections and append a short `Repository snapshot` section that lists discovered files and dates. Do not overwrite maintainers' written policies. If a conflict exists, surface both versions in the PR with a brief note.

When adding guidance, keep instructions concise (20–50 lines) and prefer actionable items (exact filenames, commands, and examples).

---

## Quick run / developer workflow suggestions (what to write into the scaffold)

- Installation (example to include in README):

  - Create a virtual environment and install deps: `python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt` (or use `pip install .` for `pyproject.toml`).

- Tests: `pytest -q`

- Lint/format (optional): `black src tests && ruff check src tests` (agents should add these tools to `dev-deps` in `pyproject.toml`).

---

## What NOT to assume

- There is no existing code style, test framework, or CI config in this repository to copy — do not overwrite user-maintained files elsewhere.
- Don't invent domain-specific datasets or credentials. If needed, provide placeholder `data/sample.csv` and document it in `data/README.md`.

---

If any section here is unclear or you want different conventions (for example, R-based notebooks, Conda environments, or Docker-first workflows), tell me which direction to prefer and I will update this file accordingly.
