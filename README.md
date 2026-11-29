# LogLens - find all your log problems fast

A local Python command-line script called LogLens counts records in a CSV log file. All records (or any log level) may be counted. It doesn't identify failures and fix your CSV. Reads the file with no changes made, and doesn't upload the data.

This guide is intended for computing students, and for new technical interns who are familiar with using a terminal and have some background knowledge about CSV files. See [Set up and run LogLens](docs/INSTALL.md) for a step-by-step setup and troubleshooting guide.

## Requirements and things

- Python 3.10 or newer. LogLens uses only the Python standard library; there is no package to install with pip.
- The files in this repository, including loglens.py and the sample CSV in data/.

## Get started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
