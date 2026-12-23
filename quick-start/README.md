# Quick Start and Local Setup

[Repository overview](../README.md) · [Setup](../README.md#getting-started) · [Additional examples](additional-excerpts.md)

## Objective

Run your first Python program and confirm that your environment works.

## Before you begin

No extra packages. A browser Python playground from the book works for the short greeting, or use Codespaces/local Python.

**Where to run:** start from the repository root in the Codespaces terminal, macOS Terminal or Windows PowerShell/Command Prompt, with Python ready as described in [setup](../README.md#getting-started). Use `python` in Codespaces or an activated virtual environment. On macOS without a virtual environment, use `python3` if `python` is unavailable; on Windows use `py -3` if needed. Lines starting with `#` explain commands; in Windows Command Prompt, type only the command lines.

## Run the example

An online editor may show an input/output pane rather than a terminal. Use the complete greeting listing, press Run and inspect output. For Codespaces and local use, run the commands below.

```bash
# Enter this chapter's folder from the repository root.
cd quick-start
# Confirm Python can execute a local file.
python check.py
# Run the book's greeting program.
python hello.py
```

If you are already inside this chapter's folder, skip the `cd` command.

## Expected outcome and verification

Both commands should complete without error. Expected separate outputs:

```text
Local Python ready
Hello, Alex!
```

Change Alex to Sam in a practice copy and rerun; the greeting should change. The missing-quote example in the book intentionally causes a `SyntaxError`; correct the quote and rerun. Use a fresh example, not the output text, as code.

## Files

- [`check.py`](check.py)
- [`hello.py`](hello.py)

[Additional examples](additional-excerpts.md) contain the book's smaller excerpts, including output and intentional failures. Run only code appropriate to the exercise; some snippets build on earlier listings.

## If something goes wrong

If Python is unavailable or the file is not found, confirm the interpreter and working directory using [troubleshooting](../docs/troubleshooting.md).

Return to the repository root with `cd ..` before starting the next chapter.

[Next guide →](../chapter-01-data/README.md)
