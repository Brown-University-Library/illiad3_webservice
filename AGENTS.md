# AGENTS.md — Repository Agent Instructions (Source of Truth)

This file defines the canonical coding directives for this repository.

Keep this `AGENTS.md` file at no more than 300 lines, including blank lines and the final `---`. Shorten repeated material first. Preserve repository-specific instructions and a useful project index.

Include shared coding conventions that help contributors who may have different global instructions.

If other instruction files exist (Copilot, IDE rules, contributor docs) and conflict with this file, follow this file and treat the others as stale.


## Table of contents

- [Project basics](#project-basics)
- [How to run code](#how-to-run-code)
- [Coding directives (Python)](#coding-directives-python)
- [Django architecture conventions](#django-architecture-conventions)
- [Front-end change guidance](#front-end-change-guidance)
- [Tests](#tests)
- [Change workflow expectations](#change-workflow-expectations)
- [Privacy and publication](#privacy-and-publication)
- [If instructions are missing or ambiguous](#if-instructions-are-missing-or-ambiguous)
- [Agent project index](#agent-project-index)


## Project basics

- Primary language: Python
- Target runtime: Python 3.12.16 or a later 3.12 patch, with `requires-python = ">=3.12.16,<3.13"` in `pyproject.toml`
- Django version: stay within the 5.2 series and use the latest compatible patch release when updating dependencies.
- Dependency / execution tool: `uv`
- Project-root is the directory containing this file (and `.git/`, and `.gitignore`).


## How to run code

- Run project scripts from the repository root with `uv run`. Do not invoke them directly with `python`. Use `uv run ./path_to_script.py --help` to see a script's options.
- Run `uv run ./run_tests.py` for the selected Django tests. The runner loads dummy settings from `.env.example`, uses an in-memory database, and blocks HTTP calls made with `requests`. It skips the outer `.env`.
- Run `uv run ./run_tests.py --check` for Django system checks only. Use `uv run ./run_tests.py --help` for options, including how to select individual tests.
- Run Django management commands with `uv run ./manage.py THE-COMMAND`. These use the application's settings. Some client tests can contact external services when run directly through Django.


## Coding directives (Python)

### Type hints and imports

- Use Python 3.12 type hints for functions and important variables.
- Prefer built-in generics such as `list[str]` and `dict[str, int]` and unions such as `str | None`. Import from `typing` or use `from __future__ import annotations` only when needed.
- Keep annotations simple and check explicitly for `None` where needed.

### Script structure

- Structure runnable modules as:
  - `def main() -> None: ...`
  - `if __name__ == '__main__': main()`
- Keep `main()` simple: parse args / orchestrate calls only.
- Put real logic into top-level helper functions and modules (no nested function definitions).
- Rarely use more than three levels of hierarchy: main() can call helper_A() which can call helper(B) which can, if necessary, can call helper(C) -- but that's it.

### Functions and control flow

- Prefer single-return functions (use local variables and a final return).
- Do not define functions inside other functions.
- Favor clarity and explicitness over cleverness.

### Settings

- Keep the existing split between `config/settings.py` for Django and `illiad_app/settings_app.py` for the application. The single `settings.py` convention applies to new projects. Do not import or inherit from a base settings file. Use a separate file for GitHub CI only if necessary.
- Set fixed, non-secret values in code. Load secrets and values that vary by environment from the outer `.env` through `config/settings.py`.
- Keep new settings to simple assignments. Read required values with `FOO = os.environ['FOO']` so a missing value raises `KeyError`. For JSON, use `FOO = json.loads(os.environ['FOO'])`. Put validation and other logic elsewhere.
- Group related settings under a short comment such as `## email settings`. Leave a blank line between groups.
- When a file contains both kinds of settings, put standard Django settings first and application settings second. Use these 50-character headers in order.

  ```python
  ## standard django settings ----------------------
  ## application settings --------------------------
  ```

### Logging

- When adding a log statement, when possible, format variable values as a label, followed by a comma and a space, with the value enclosed in double backticks.
- Prefer a label that matches the variable name. For example: ```log.debug(f'branch_and_commit, ``{branch_and_commit}``')```

### HTTP and networking

- Use `httpx` for new integrations. Use another HTTP library only if the repository already depends on it and the reason is documented.
- Keep `requests` for the existing ILLiad and bibliographic services to preserve their request handling. If you change or add an HTTP library, update `run_tests.py` to block outgoing calls through it too.

### Docstrings

- Use triple-quoted docstrings.
- Write docstrings in present tense, with triple-quotes on their own lines.
  - Good:
    ```
    """
    Parses ...
    """
    ```
  - Avoid: `"""Parse ..."""`
- The last line of non-test function-docstrings should be: `Called by: the_caller_function()` (or, if in another class/module, `Called by: module.Class.the_caller_function()`)
- Start test-function docstring-text with "Checks..."
- For header-comments, in functions, start the comment with two hashes (e.g., `## does this`).

### Additional coding directives

- Check `ruff.toml` for formatting rules, including `line-length` and `quote-style`.

### Markdown formatting

- Do not use hard line-breaks in markdown files; let paragraphs wrap naturally.
- When creating a Markdown file with more than three top-level `##` headings, add a table of contents near the top with links to those `##` headings.


## Django architecture conventions

### View-layer responsibilities

- Use function-based views for all application endpoints. Do not add class-based views.
- Keep only endpoint functions in `illiad_app/views.py`. Register each one in `config/urls.py` and route every application endpoint to one of those functions. The existing root redirect uses Django's built-in `RedirectView`.
- Views read query parameters, POST data, and files. They perform minimal validation, pass the inputs to `illiad_app/lib/`, and turn the results into an appropriate `HttpResponse`.

### Business logic placement

- Put business logic, integrations, and helpers shared by multiple endpoints in `illiad_app/lib/`.
- Prefer functions that accept plain Python values and are easy to test. Pass a Django request object only when the function needs it.

### Imports and dependencies

- In `views.py`, import only the Django utilities and application functions or classes needed by the views. Keep view helpers in `illiad_app/lib/`.


## Front-end change guidance

- When front-end changes are required, use JavaScript only where it is truly required.
- Prefer updates in CSS, Python code, or Django template code when those can satisfy the behavior or presentation need.


## Tests

- Use the standard library `unittest` framework (not pytest) for non-Django projects.
- Use Django's test framework for Django projects.
- New behavior should usually come with a focused test covering:
  - the happy path
  - at least one failure / edge case


## Change workflow expectations

When implementing a change (especially from an issue/task):

1. Read relevant surrounding code and match existing conventions.
2. Make the smallest correct change that satisfies the request.
3. Update relevant tests and run `uv run ./run_tests.py`.
4. If you cannot run tests in your environment, still write/adjust tests and state what you would run.
5. Before finishing Python changes, check all changed Python files with Ruff and Pylance, or Pyright if Pylance is unavailable. Use `ruff.toml`, the project interpreter in `.venv`, and the type-checking settings in `pyproject.toml`. Fix errors without suppressing diagnostics.

### Issue-based work and review

- Work from the current request. Authorized local work can proceed without an issue, template, label, preliminary discussion, or decision comment.
- When the user authorizes issue-based work, keep each issue focused on one outcome. For its file changes, create a branch whose name includes the issue number and a short description. Include the branch name in work reports.
- Save requested plans, documentation, and code locally for review. Preserve the user's manual edits during revisions. Leave changes uncommitted unless the user asks for a commit.
- Report which files changed, what you checked, and what still needs review. Say whether changes are local, committed, or pushed. Link relevant issues, commits, and pull requests. Leave the issue open for the user's review. Only the user can decide whether to accept the work.

### GitHub attribution

- Visibly identify Codex on every GitHub post or text edit, including issues, pull requests, comments, reviews, and discussions. The account name alone is insufficient.
- Start new issue descriptions with `Created by Codex at the user's request.` on a separate line. Start issue comments with `Codex response`. For other posts and edits, use an accurate credit such as `Posted by Codex` or `Edited by Codex`.
- Identify the author of quoted material separately from the person or agent posting it. Clearly label Codex's summaries, proposals, and reports.

### Issue bodies and user prompts

- Apply [Privacy and publication](#privacy-and-publication) first. Only reproduce text the user explicitly supplies for publication. Keep private conversation excerpts out of repository posts.
- If the user asks to post a supplied prompt as an issue, place the complete publishable prompt in the issue body after the separate attribution line. Preserve its wording, spelling, punctuation, Markdown, links, paragraph breaks, and order. Do not add criteria, rewrite it, or substitute a comment for the body.
- Mark any necessary privacy redactions explicitly and explain them outside the prompt without disclosing the omitted details. Put any authorized Codex interpretation or work report in a separately attributed comment.
- When asked to draft an issue, use **Goal**, **Context**, and **Tasks**. Specify whether the user wants advice, a plan, documentation, or implementation. Add **Completion criteria** only when observable checks help clarify the outcome.
- Use a structured body argument when available. With `gh`, pass a temporary file using `--body-file`. After posting or editing, fetch the issue and verify its body and attribution. Compare a supplied prompt with the original, allowing only marked privacy redactions. Return the issue link.

### GitHub issue comments

- Post only when authorized. A request to change local files grants no permission to create an issue or post a comment. A request to comment grants no permission to implement or commit changes.
- Read the issue, all its comments, and applicable `AGENTS.md` files before posting. Stay within the current request and follow newer maintainer guidance where comments conflict.
- Start with `Codex response` and identify the type, such as **answer**, **advice**, **proposal**, **prompt record**, or **implementation report**. Distinguish proposals from decisions the maintainer has accepted.
- For an authorized prompt record, follow [Privacy and publication](#privacy-and-publication). Start with `Codex response — **prompt record**`, identify the user's supplied prompt from the local session, and preserve the publishable wording in a Markdown blockquote. Mark any omissions explicitly and keep explanations outside the quotation.
- If the user authorizes ongoing prompt and work records, post at useful milestones within that scope. Report changes, checks, outstanding work or review, and whether changes are local, committed, or pushed.
- Use a structured comment body when available. With `gh`, pass multiline Markdown in a temporary file using `--body-file`. Verify the posted comment and return its direct link. If the result is unclear, check existing comments before retrying to avoid duplicates.

### Commit authorization

- Create or amend a commit only when the user explicitly asks Codex to commit the changes in question. This applies to Git, tools, and APIs.
- Requests to plan, implement, save, branch, report, or finish work do not authorize a commit. Neither do review approval, a suggested commit message, or the user saying they might commit.
- Apply permission only to the stated changes. Earlier permission does not automatically cover later revisions. Do not ask again if the current changes are clearly covered.
- If permission is missing or unclear, finish the authorized local work and report that it is uncommitted and ready for review. Do not pause to ask whether to commit.
- Follow the user's instructions separately for pushing, opening or merging a pull request, and closing an issue. Permission to commit covers none of those actions.

### Issue closure

- Leave issues open unless the user specifically asks Codex to close an identified issue. This applies even after review, tests, commits, pushes, or merges.
- Without that request, avoid both direct and automatic closure, including combined comment-and-close actions, links, and automation. Use ordinary references such as `Refs #123` or an issue URL. Avoid closing keywords such as `Closes`, `Fixes`, and `Resolves` with issue references in commit messages and pull requests.
- Before an authorized merge, check for links and instructions that would close issues automatically. If closure lacks permission, remove those links or instructions if authorized. Otherwise leave the merge pending and explain why.
- For planning work, save the plan locally and post a summary only if authorized. Leave the plan uncommitted and the issue open for review unless separately instructed.

### Commit messages

- Follow [Commit authorization](#commit-authorization) before applying these conventions.
- Group related files into focused commits. A separate commit for each file is unnecessary.
- Keep each commit message brief, with no more than fifteen words.
- Write messages in the present tense so they complete the phrase "This commit..." Begin with a fitting verb such as "Adds," "Implements," or "Updates."


## Privacy and publication

- Apply these rules to public and private repositories, including tracked files, agent notes, issue titles and bodies, comments, pull requests, commit messages, and attachments. Permission to investigate using conversation, local files, or tool output does not grant permission to publish that information.
- Do not publish server names, hostnames, IP addresses, private endpoints, credentials, tokens, cookies, session data, personal information, or unreviewed browser files. Replace full local and server paths with relative paths or variable names. Keep identifying details out of placeholders. Never include full server filesystem paths in documentation, examples, or agent notes.
- Keep sensitive working notes out of tracked files. Discuss known or suspected vulnerabilities privately with the user. Do not identify affected live systems or publish details that could help someone find or exploit a weakness. Describe only the general improvement and safe check results.
- Write fresh, brief summaries for repository posts. Never paste private conversation excerpts, raw logs, tracebacks, configuration, commands, or tool output.
- Before every repository post or edit, review the exact outgoing title, text, examples, links, screenshots, and attachments. Check combinations of details as well as individual values. Prior appearance in source code or a post does not grant permission to repeat anything sensitive.
- If posting is authorized and the content is clearly safe, proceed without asking again. If unsure, show the proposed sanitized text privately, explain the uncertainty without repeating sensitive values, and wait for confirmation of that exact text. Never ask about sensitive details in an issue or comment.
- Keep all server-deployment documentation outside READMEs, including any mention of deployment caller scripts. Creating the caller outside the Git repository remains part of tomlization.


## If instructions are missing or ambiguous

- Do not ask questions unless absolutely necessary to proceed.
- Make reasonable assumptions, state them explicitly, then implement.
- Never assume permission to commit or close an issue. If unclear, finish the authorized work locally, leave it uncommitted, and keep the issue open.
- If blocked, provide:
  - what you tried
  - what you found in the repo
  - a concrete next step (command, file to edit, or minimal decision needed)


## Agent project index

- `manage.py` and the WSGI entry point in `config/passenger_wsgi.py` both use `config/settings.py`. It locates the outer `.env` relative to `__file__`, independent of the working directory. No environment-file selector is needed.
- `config/__init__.py` registers PyMySQL as Django's MySQL driver.
- `config/urls.py` maps application endpoints to functions in `illiad_app/views.py`.
- `illiad_app/lib/` handles user checks, user creation, book and article request mapping, authentication, and information responses.
- `illiad_app/settings_app.py` reads application environment variables at import time, including legacy and test settings.
- `run_tests.py` selects local tests in `DEFAULT_TESTS`. See [How to run code](#how-to-run-code) for the runner's settings and options.
- `illiad_app/tests/` covers mapping, request handling, environment loading, and client calls. Some client tests contact external services when run directly through Django.
- `.env.example` supplies dummy local settings. Never put real operational values in tracked files.
- Use `pyproject.toml` and `uv.lock` for installation. `pyproject.toml` declares Django, requests, PyMySQL, python-dotenv, and `certifi>=2026.10.19`. The lockfile records exact versions. Preserve the Python `>=3.12.16,<3.13` and Django 5.2 bounds and do not lower the certifi minimum without an explicit request.

---
