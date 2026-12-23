# Chapter 7 — Work with Files and JSON

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Write and read text and JSON; observe persistent data shared by programs.

## Before you begin

Use a writable chapter folder in Codespaces or locally. Scripts use relative paths and overwrite the named output files; preserve any edited data first.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

Run the four programs in the order shown so each read has a corresponding write.

```bash
# Enter this chapter's folder from the repository root.
cd chapter-07-files-json
# Create or overwrite the chapter's greeting.txt file.
python write_text.py
# Read the generated text file.
python read_text.py
# Write three employee dictionaries to employees.json.
python save_employees.py
# Load the saved JSON and print the employee salaries.
python load_employees.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

The text reader prints `Hello from the Employee Directory`. The JSON writer prints `Saved 3 employees to employees.json` and the reader prints:

```text
Loaded 3 employees
Alice: £42,000.00
Sam: £38,000.00
Priya: £45,000.00
```

Open the generated `greeting.txt` and `employees.json` in the editor. Both are written in the current folder; changes to the Python process do not persist unless saved. Keep `employees.json` if you plan to do the optional S3 bonus.

## Files

- [`write_text.py`](write_text.py)
- [`read_text.py`](read_text.py)
- [`save_employees.py`](save_employees.py)
- [`load_employees.py`](load_employees.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If a file is missing, check the working directory and run its writer before its reader.

Retain generated files for later exercises, or remove only the named generated files when finished. Return to the repository root with `cd ..` before starting the next chapter.

[← Previous guide](../chapter-06-errors/README.md) · [Next guide →](../chapter-08-sqlite/README.md)
