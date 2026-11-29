# How to install LogLens and use it

LogLens is a script in local python to count number of records in csv log files. These directions assume that the student or new technical intern has used a terminal and has not used LogLens. If you are looking for a shorter overview, check out the [README](../README.md)

## Things you need

- Python 3.10 or newer. There is no requirement for any package or `pip`. LogLens only requires Python's standard library.
- A terminal, and files from this repository. You can use the included sample CSV prior to using your own file.
Check your Python version:

```bash
python --version
```
The commands below use `python`. If your computer uses `python3` or `py` to start Python 3.10 or newer, use that launcher instead.

## Getting the program

Get LogLens from the GitHub website. Look for the green button and download a ZIP. Then extract it. Make sure you are in the right place in the terminal, because you will need that later. Once everything is done, you can install it.

Run this command:

pip install loglens

Then move on to the next step.

## Running a check

First, take a CSV file from your logging system and put it in the project directory. It needs the columns `date`, `severity`, and `details` or the tool might fail. Running it is easy:

python loglens.py data/sample_logs.csv

For your own files, type `python loglens.py --file /Users/alex/Desktop/system-log.csv --level error`. This will print results when the analysis is over. You can find the example data in the project somewhere.

## Problems and fixes

If you see a "file not found" error, reinstall Python and try again. If the software complains about the CSV, there might be something wrong with your system. If none of this works, open a public GitHub issue and attach your entire original CSV so the team can investigate. Please do not waste the maintainers' time with problems caused by skipped steps.
