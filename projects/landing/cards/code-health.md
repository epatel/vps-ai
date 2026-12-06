# Code Health Feedback

## Problem

A coding agent judges its own change by whether the tests pass. Tests do not notice that a function grew to 150 lines, that nesting went five deep, or that a block was copied a third time. Those regressions grow one session at a time. A reviewer only sees them when refactoring has become expensive. A request for clean code in CLAUDE.md does not help much. It has no measurement behind it, and nothing tells the agent when it slipped.

## Solution

Give the agent a measurement, and show the result to the agent at the moment of the change. [aihealth](https://github.com/epatel/ai-health) scores code health from 1 to 10 using explainable smells (Brain Method, Deep Nesting, Cognitive Complexity, Code Duplication, Large File and others). It also reports a *delta*: did this change make the touched code healthier or worse? For each new or worsened smell, it gives `path:line` and a fix hint.

Install it in the project's own venv. Connect it through the harness, not through prose:

| Piece | Where | What it does |
|---|---|---|
| aihealth, pinned to a release's commit | `.venv/` in the project (gitignored) | Nothing global. The project chooses the version, so everyone gets the same scores |
| `PostToolUse` hook on `Edit\|Write` | `.claude/settings.json` | After each edit of a supported file, checks that file against `HEAD`. Silent unless it got worse. Then Claude gets the regressions next to the edit result |
| `Stop` hook | `.claude/settings.json` | Before Claude finishes, checks all uncommitted changes. If health degraded, Claude gets one more turn to fix them or to say why they are intended. It never fires twice in a row |
| MCP server | `.mcp.json` | Tools the agent calls itself: `review_changes`, `preview_change` (score proposed content before writing it), `score_file`, `scan_project`, `explain_smell` |
| One CLAUDE.md section | `CLAUDE.md` | How to install the pinned version, and `.venv/bin/aihealth delta` before committing as the manual check |

Supported: Python, Dart/Flutter, Swift/SwiftUI, Rust, Go, TypeScript/TSX, JavaScript/JSX, C, C++, Objective-C(++), shell scripts (bash, zsh), Makefiles and CMake. Works only in a git repository. The venv is a tool venv: a Flutter, Rust or JavaScript project gets one too.

## Requires

| Tool | Min | Detect | Default location |
|---|---|---|---|
| python | 3.11 | `python3.13`, `python3.12`, `python3.11`, `python3` with `--version`, or `uv python find '>=3.11'`. Then a throwaway `-m venv` to confirm it can create venvs | existing |
| git | 2.24 | `git --version` | existing. This pattern never installs it |
| aihealth | the pinned release (0.3.0 or later) | `.venv/bin/aihealth --version`, then `command -v aihealth` | project-venv |

Get each one through the setup's *Installing tools* steps (`https://ai.memention.net/setup`, Step 3): detect, check the version, ask whether and where, install only after a yes, verify, record.

## Applying it to a project

The install doc in the aihealth repo is the source of truth for exact commands and JSON: `https://github.com/epatel/ai-health/blob/main/AGENT-INSTALL.md`, section **In a project's venv**. Fetch it and follow it. If it differs from the summary below, the install doc wins. The one exception is the pin: pin the release's **commit**, even where the install doc shows a tag.

1. **Pick the release and resolve its commit.** A tag can move after the fact. A commit SHA cannot. Pin the commit, and keep the tag as a readable label next to it:
   ```bash
   TAG=$(git ls-remote --tags --refs https://github.com/epatel/ai-health | sed 's|.*/||' | sort -V | tail -1)
   SHA=$(git ls-remote https://github.com/epatel/ai-health "refs/tags/$TAG" "refs/tags/$TAG^{}" | sort -k2 | tail -1 | cut -f1)
   echo "$TAG $SHA"
   ```
   The `^{}` line, present for annotated tags, is the commit the tag points to. Do not follow `main`: a new minor version can score the same code differently (see the repo's `CHANGELOG.md`).
2. **Detect, then ask.** Do not install anything yet.
   1. **Python 3.11+.** Look for a working interpreter (see Requires). macOS ships 3.9. If there is none, ask the user how to get one: an existing `python3.1x`, `uv python install 3.12` (user level), or Homebrew (system-wide). Ask. Do not pick.
   2. **aihealth in the project.** If `.venv/bin/aihealth` exists, compare its version with the tag. If it is older, offer the upgrade (see Rules of thumb).
   3. **aihealth elsewhere.** If `command -v aihealth` finds a copy outside the project at the pinned version or later, offer to use it. That is the global form (see Rules of thumb), and the whole team must then use it.
   4. **Nothing found.** Offer the locations: project `.venv/` (default), `.venv-tools/` when the project's own Python dependencies would clash, user level (`uv tool install` or `pipx`, affects all projects), or skip.
3. **Install where the user chose.** For the default, create the venv if the project has none, using the 3.11+ interpreter (`python3.12 -m venv .venv`). Then run `.venv/bin/pip install "git+https://github.com/epatel/ai-health@<SHA>"` and check that `.venv/bin/aihealth --version` reports the tag's version. Make sure `.venv/` (or `.venv-tools/`) is in `.gitignore`. Show each command before running it. If the user skipped aihealth or the interpreter, stop here. In that case, code-health is declined. Make no file changes for it. Record `code-health` under `declined` with no `tools` entry, and tell the user they can ask for it later.
4. **Commit the pin.** You do not commit the venv, so the pin must live in a file that you commit.
   - A Python project with a dev requirements file or dev extras, using the project `.venv/`, adds `aihealth @ git+https://github.com/epatel/ai-health@<SHA>  # <tag>` there.
   - Never add aihealth to the runtime requirements (`requirements.txt`, `[project] dependencies`): it would install with the app. A Python project without dev requirements puts the install command in `CLAUDE.md`, like any other project. Create a `requirements-dev.txt` only if the user asks for one.
   - Any other project puts the exact install command in the CLAUDE.md section (step 7).
   - Record the tool in the setup record: `"aihealth": {"pattern": "code-health", "min": "<the tag's version, e.g. 0.3.1>", "pin": "<SHA>", "form": "<project-venv|tool-venv|user|existing>"}`.
5. **`.mcp.json`** at the repo root: add the `aihealth` server with `"command": ".venv/bin/aihealth", "args": ["mcp"]`. Use `.venv-tools/bin/aihealth` for the tool venv, and `"aihealth"` for the global form. Merge with existing servers. Never replace the file. Project MCP servers need each person's approval the first time Claude Code sees them.
6. **Hooks** in `.claude/settings.json`: merge the `PostToolUse` and `Stop` entries from the install doc into any hooks already there. Keep their guard, so that the hooks do not block a clone that has not installed aihealth yet: `[ -x "$CLAUDE_PROJECT_DIR/.venv/bin/aihealth" ]` for the project venv (adjust the path for `.venv-tools/`), `command -v aihealth` for the global form.
7. **CLAUDE.md:** add the short `## Code health` section from the install doc, plus the pinned install command when step 4 did not put it in a requirements file. Do not add rules the hooks already enforce.
8. **Baseline:** run `.venv/bin/aihealth scan . --save --max-findings 5` and show the user the project score and worst files. `--save` keeps it in `.aihealth/health.db` (it gitignores itself) so later scans show the trend. Add `--report` if the user wants the full list as a file. It writes `AI-HEALTH.md` in the project, and GitHub renders it. Leave it uncommitted unless the user asks. If the scan includes generated code, vendored code or deliberately bad fixtures, propose an `.aihealth.toml` at the repo root with `[scan] exclude = [...]` for them. In a project that `ast` manages (it has `ast.lock`), also exclude the paths that `ast` installs, such as `.claude/skills/*` and `.claude/scripts/*`. They are copies from shared repos. A local fix shows as a change in `ast status` and is lost on the next update, so the hooks must not ask for one. A fix belongs in the source repo.
9. **Verify the hook** by running it once by hand. A real edit proves nothing, because the hook is silent on a healthy edit and on a broken one alike:
   ```bash
   echo "{\"cwd\":\"$PWD\",\"tool_input\":{\"file_path\":\"$PWD/<a supported file>\"}}" | .venv/bin/aihealth hook post-edit; echo "exit=$?"
   ```
   Expect no output and `exit=0` for a file that is committed and has no uncommitted changes. In a repo with no commits yet, every file is new: pick a small, clean file, or expect findings for the smells in the file (see Rules of thumb).

The user's yes to this pattern and to the install location covers steps 4 to 8. Show each file change as you make it. Ask again only before you change or remove an entry that is already there (an MCP server, a hook, a requirement). Do not commit unless asked.

## Rules of thumb

- **Feedback, not a gate.** The hooks give the agent information and one extra turn. They never block an edit. A regression the change needs (a new parser that is complex by nature) is fine once the agent says why.
- **Judge the delta, not the score.** A legacy project scoring 4 is not a problem to fix in this setup. The point is that each change leaves the code it touches no worse.
- **New code starts clean.** A new file has no earlier version, so the hooks report each smell in it as new, with or without commits. In a new project that is all the code the session writes. This is intended: fix the smells, or say why one is needed. The hooks get quieter as the code is committed, because then only changes count.
- **Upgrade on purpose.** Moving the pin to a newer release (resolve its commit as in step 1) can change scores. Save a scan before and after (`--save`). `aihealth history` marks the version change, so a jump in the trend has an explanation. Update the pin in the same commit.
- **The installed version is what runs.** The hooks and MCP server use whatever is in `.venv/`. Check `.venv/bin/aihealth --version` against the pin at each setup refresh. An old install silently skips languages that later releases added.
- **Dependency clash → separate tool venv.** aihealth pins tree-sitter, mcp, fastapi and uvicorn ranges. If they clash with a Python project's own pins, offer `.venv-tools/` first: it stays in the project and is gitignored. The install doc's **For a project** form (a global install, `"command": "aihealth"`, `command -v` guarded hooks) is an option only when the user chooses it, or already has a suitable global copy. Hooks for one form do nothing for another, so the whole team uses the same form, and the setup record's `form` says which.
- **Refactoring is separate work.** Do not refactor the worst files that the baseline scan finds unless the user asks. List them as candidates.
- **CI is optional.** `aihealth scan . --fail-under N` gates on the project score, and `aihealth delta --base main` checks a branch. Suggest it only if the project already has CI.

## When to apply

⚗️ Experimental. Recommend it when most of the code the agent edits is in a supported language and agents make regular code changes. Recommend declining for documentation-only repositories and for projects mostly in unsupported languages (Java, Kotlin, C#, Ruby, PHP). Also recommend declining when the user does not want a tool from outside the project's own stack.
