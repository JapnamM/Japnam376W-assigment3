# LogLens - find all your log problems fast

A local Python command-line script called LogLens counts records in a CSV log file. All records (or any log level) may be counted. It doesn't identify failures and fix your CSV. Reads the file with no changes made, and doesn't upload the data.

This guide is intended for computing students, and for new technical interns who are familiar with using a terminal and have some background knowledge about CSV files. See [Set up and run LogLens](docs/INSTALL.md) for a step-by-step setup and troubleshooting guide.

## Requirements and things
Python 3.10 or higher. No packages need to be installed via pip. All code in LogLens is from the standard library in Python.

The files in this repo (loglens.py and sample CSV in data/)


## Get started
On the GitHub page for this repo, click Code → Download ZIP and then unzip the ZIP.

Navigate to a terminal in the root of the repo you just downloaded (where loglens.py, data/, and docs/ are present).
   
    From the repository root, run:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

Note: Examples use python but if you instead use py, python3 or another launcher that can launch Python 3.10 or later just use that. If you have questions about what command you are using or how to determine the root directory of this repo see the [detailed installation instructions](docs/INSTALL.md)

## Count number of records in a CSV
LogLens expects the presence of columns with the exact names: timestamp, level, and message. For an example of a CSV see the [sample CSV](data/sample_logs.csv). Use --level with one of the uppercase logging levels INFO, WARN or ERROR to filter on a specific level.
To count all records in the sample CSV from the root of the repo, run:

python loglens.py --file data/sample_logs.csv

Expected output:

Records matching ALL: 6
The --file argument is required and should indicate the location of your CSV. The --level argument is optional and will filter results by the specified log level. To see all available arguments for the command run:
python loglens.py --help
See [Run your own file and troubleshoot](docs/INSTALL.md#run-your-own-file) for an example using your own CSV and troubleshooting common problems.

## Questions
If a command fails see the [troubleshooting guide](docs/INSTALL.md#troubleshooting). When filing an issue on GitHub be sure to include the command used, any errors that resulted and any environment details (avoid including private log data). If an example is needed include a small CSV that does not contain private data.
