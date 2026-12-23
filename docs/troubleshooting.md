# Troubleshooting your Python examples

[Repository overview](../README.md) · [Getting started](../README.md#getting-started)

| Symptom | Check and smallest fix | Verify |
|---|---|---|
| `python` not recognised | Check installation, or use `python3` on macOS or `py -3` on Windows outside an activated environment. | Run the Quick Start greeting. |
| Cannot open file / file not found | Check the terminal's current folder. On macOS/PowerShell use `pwd`; in Windows Command Prompt use `cd` without arguments. List files with `ls` or `dir`. | The script and any needed inputs are in the expected folder. |
| `ModuleNotFoundError: No module named 'flask'` or `sklearn` | Activate the intended environment; use `python -m pip install` with the dependency named in the chapter. | Run the example with the same Python interpreter. |
| `SyntaxError` or `TypeError` | Read the final line of the traceback and locate the first relevant source line. Chapter 6 deliberately demonstrates errors. | A corrected practice copy produces the expected output; deliberate failure is identified as such. |
| JSON file missing or invalid | Complete the write step in Chapter 7, then read the exact generated file. Back up edited data first. | Three records load correctly. |
| SQLite reports missing table | Check the directory and initialise the chapter's own database before querying it. | The verification prints Alice, Sam and Priya. |
| Flask connection refused or port already in use | Start the development server, keep its terminal open, check the printed address and stop any previous lab server. In Codespaces use the private forwarded port. | The home route returns HTTP 200. |
| AWS permission or missing credentials | Only for the optional bonus; inspect the authorised profile, Region, role and dedicated bucket/key before retrying. | Identity and exact object metadata match the practice project. |

**Read the observed error before changing anything.** Keep example source files intact; experiment in a separate copy. Do not delete entire folders, credentials or databases to hide an error.
