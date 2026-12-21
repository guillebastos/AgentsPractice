# Lessons Learned from Agents Practice (`v1.0.0`–`v1.1.0`)

Baseline commit before Skills Practice work:
- `main`: `ea2c768` (`Merge docs/evidence into main`, tagged releases `v1.0.0` and `v1.1.0`)
- `develop`: `99077b0` (`Merge docs/evidence into develop`)
- Clean baseline test command: `python -m unittest discover -s tests -v` (58 tests, `OK`).

---

## Finding 1 — Business calculation leaked into `cli.py` (SRP & planned signature drift)

1. **Expected behaviour and actual result**:
   - *Expected*: `implementation-plan.md` specified `ExpenseService.list_expenses(expense_filter)` returning `tuple[list[Expense], Decimal]` so totals stay in `service.py` and `cli.py` only formats text.
   - *Actual*: During initial implementation of Steps 3–5, `service.py` returned only `list[Expense]` and `cli.py._format_expense_list` imported `ZERO_MONEY` and accumulated `total += expense.amount`. All 56 generated tests passed because the tests were written to match the simplified signature.
2. **Evidence**:
   - Commits `46e0a39` and `a018f77` on `feature/service-csv-and-cli`; pre-merge review fix commit `b24f4bb`.
   - Full diff archived in `evidence/02-review-finding-b24f4bb.txt` (lines 23–47 of `cli.py` and lines 65–78 of `service.py` in the diff).
3. **Cause**:
   - *Demonstrated*: Implementing Steps 3, 4, and 5 in one agent turn caused signature drift in `service.py` that the agent silently compensated for in `cli.py`, and agent-written tests mirrored the drifted signature instead of `implementation-plan.md`.
4. **Preventive instruction and check**:
   - Encoded as **Rule 1** in `SKILL.md`: keep new filters in `filters.py` (OCP), keep totals/contracts in `service.py`, ban math/filtering in `cli.py`, and verify via `git diff expense_tracker/cli.py` and `tests/test_service.py`.

---

## Finding 2 — UTF-8 BOM breaks CSV import on Windows (encoding & test blind spot)

1. **Expected behaviour and actual result**:
   - *Expected*: R7 requires `import-csv` to accept valid UTF-8 CSV files with header `date,category,amount,description` and reject invalid rows atomically with `Error: Line <N>: ...`.
   - *Actual*: A CSV written in PowerShell 5.1 (`Set-Content -Encoding UTF8`) failed on line 1 with `Error: Line 1: Invalid CSV header. Expected 'date,category,amount,description'.` even though the header text was valid. Writing the exact same CSV without a BOM produced the expected `Error: Line 3: Amount must be greater than 0.` and kept storage empty.
2. **Evidence**:
   - `expense_tracker/csv_io.py` line 17 (`CSV_ENCODING = "utf-8"`) and line 33 (`csv_path.open(mode="r", encoding=CSV_ENCODING, newline="")`).
   - Independent check log in `evidence/04-independent-acceptance-checks.txt`, sections 5a and 5b (lines 61–71).
3. **Cause**:
   - *Demonstrated*: PowerShell 5.1 and Excel prepend a UTF-8 BOM (`U+FEFF`). Opening with `"utf-8"` leaves `\ufeff` attached to `"date"`, breaking the header equality check. Agent-written tests in `tests/test_csv_io.py` only created BOM-free files via Python.
4. **Preventive instruction and check**:
   - Encoded as **Rule 2** in `SKILL.md`: open CSV files for reading with `"utf-8-sig"` (keep `"utf-8"` on write) and require tests covering BOM-encoded valid and invalid CSVs plus atomic rejection checks.

---

## Finding 3 — Unstripped `--file` path echoed on `stdout` (normalization mismatch & untested CLI edge case)

1. **Expected behaviour and actual result**:
   - *Expected*: When `--file` contains leading or trailing whitespace, `export-csv` and `import-csv` should use and report the same normalized path.
   - *Actual*: `cli.py` stripped `args.file_path` via `_require_file_path` before opening the file on disk, but echoed the raw unstripped `args.file_path` to `stdout` (`Exported 1 expense(s) to  ...\trimmed.csv  `).
2. **Evidence**:
   - `expense_tracker/cli.py` lines 216–225 (`csv_path = _require_file_path(args.file_path)` followed by `return f"Exported {count} expense(s) to {args.file_path}"` and `return f"Imported {count} expense(s) from {args.file_path}"`).
   - Independent edge probe in `evidence/04-independent-acceptance-checks.txt`, section 7 (lines 89–93).
3. **Cause**:
   - *Demonstrated*: `cli.py` interpolated the raw `argparse` string instead of `csv_path`, and `tests/test_cli.py` did not include a whitespace-padded `--file` boundary test.
4. **Preventive instruction and check**:
   - Encoded as **Rule 3** in `SKILL.md`: echo normalized values from helpers rather than raw `args.*` strings, and run explicit boundary CLI checks before completion.
