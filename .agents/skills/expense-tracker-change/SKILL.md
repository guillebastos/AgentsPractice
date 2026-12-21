---
name: expense-tracker-change
description: >-
  Guide implementation and review of behaviour changes to the expense-tracker
  Python CLI application. Use when fixing bugs or adding features to
  expense_tracker/ or tests/. Do not use for documentation-only edits (such as
  README.md, markdown notes, or report files when no Python code changes).
---

# Expense Tracker Change Review

## Before changing code

1. Identify the affected requirements in `requirements.md` and design boundaries in `implementation-plan.md`.
2. Inspect the relevant modules under `expense_tracker/` and their test files under `tests/`.
3. Read [references/lessons-learned.md](./references/lessons-learned.md) for the three verified project findings from `v1.0.0`–`v1.1.0` that this workflow prevents.

## Development workflow

Follow GitFlow for all application changes:
- Create a `feature/<short-name>` branch off `develop` (never commit code directly to `main` or `develop`; use `hotfix/*` only for a real defect on a released tag in `main`).
- If behaviour or requirements change, update `requirements.md` and `implementation-plan.md` and commit those doc updates first.
- Stop before merging into `develop` so the diff and test output can be reviewed; merge with `git merge --no-ff` only after review, and delete the merged local feature branch when done.

Apply these three project-specific rules whenever their trigger matches:

### Rule 1 — Keep domain math, validation, and filtering out of `cli.py`
- **Trigger**: Adding or modifying any CLI subcommand, filter flag, query, or `ExpenseService` method (`expense_tracker/cli.py`, `expense_tracker/service.py`, `expense_tracker/filters.py`).
- **Action**:
  - Implement new expense filters as `ExpenseFilter` subclasses in `expense_tracker/filters.py` and compose them with `CompositeFilter` so `ExpenseService` stays closed for modification (OCP).
  - Keep all totals, aggregations, and return contracts in `expense_tracker/service.py` aligned with `implementation-plan.md` (for example, `list_expenses` returns `tuple[list[Expense], Decimal]`).
  - Keep `expense_tracker/cli.py` restricted to argument parsing, filter construction, calling `ExpenseService`, and formatting text. Do not sum amounts, import `ZERO_MONEY`, or filter lists inside `cli.py`.
- **Check**: Inspect `git diff expense_tracker/cli.py` to confirm zero arithmetic or list-filtering logic in `cli.py`, verify `expense_tracker/service.py` has 0 lines changed when adding a new filter, and run `python -m unittest tests.test_service tests.test_cli -v`.

### Rule 2 — Support UTF-8 with BOM on CSV reads and test atomic rejection
- **Trigger**: Modifying `expense_tracker/csv_io.py` or any CSV import/export behaviour.
- **Action**:
  - Open CSV files for reading with `encoding="utf-8-sig"` so UTF-8 files with a leading BOM (such as PowerShell 5.1 or Excel exports) parse cleanly, while keeping BOM-free `encoding="utf-8"` for writing.
  - Validate the header and every row in memory before mutating stored expenses.
  - Ensure tests cover: (a) a valid UTF-8 BOM CSV, (b) a valid BOM-free UTF-8 CSV, (c) a missing or invalid header, and (d) an invalid numeric or date value on a later row, asserting the exact failing line number and confirming stored data is unchanged on failure.
- **Check**: Run `python -m unittest tests.test_csv_io tests.test_cli -v` and confirm the suite includes a UTF-8 BOM test covering both valid import and atomic rejection.

### Rule 3 — Echo normalized CLI values and verify boundary inputs
- **Trigger**: Adding or changing any CLI argument, file path option, or user-facing output in `expense_tracker/cli.py`.
- **Action**:
  - Pass the normalized/validated value returned by helpers (such as `_require_file_path`, `parse_category`, or `parse_money`) to both I/O operations and `stdout` messages; never print raw unstripped `args.*` strings after trimming them for disk access.
  - Add or update unit/CLI tests covering at least one valid case, one invalid case, and one boundary case (e.g., whitespace-padded paths or boundary numeric values).
- **Check**: Run `python -m unittest tests.test_cli -v` and run a real CLI smoke check with `python -m expense_tracker --storage <temp.json> ...` on valid, invalid, and boundary inputs, confirming trimmed output, exit code `0` on valid inputs, exit code `1` with `Error:` on `stderr` (no traceback) on invalid inputs, and unchanged storage after rejections. Delete temporary files afterward.

## Verification

Run these commands from the repository root and record the actual outputs:

1. **Full local unit test suite**:
   ```powershell
   python -m unittest discover -s tests -v
   ```
   Expected: all tests pass (`OK`, exit code `0`).
2. **Independent CLI acceptance and regression checks**:
   Run at least one valid example, one invalid/boundary example, and two existing behaviours that could regress using a temporary `--storage` JSON file, then remove the temporary file.
3. **Docker build, test suite, and persistence check**:
   ```powershell
   docker build -t expense-tracker:dev .
   docker run --rm --entrypoint python expense-tracker:dev -m unittest discover -s tests -v
   ```
   If persistence or CLI subcommands changed, verify data survives container replacement using a temporary Docker volume (`docker volume create expense-data-check`, two separate `docker run --rm -v expense-data-check:/data expense-tracker:dev ...` calls, then `docker volume rm expense-data-check`). If Docker is unavailable in the environment, report it explicitly as blocked rather than claiming it passed.

## Completion

Report:
1. Changed files (`git diff --stat`) and branch/commit status (`git status --short --branch`).
2. Exact verification commands executed and their real results (local tests, acceptance/regression checks, Docker checks).
3. Any unresolved issues, skipped checks, or manual interventions needed.
