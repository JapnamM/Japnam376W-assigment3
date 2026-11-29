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

1. From the main page of this repository click **Code → Download ZIP**
2. Unzip the downloaded file. Navigate to a terminal in the root of the unzipped repository (ie. the directory which contains `docs/`, `data/`, and `loglens.py`)

In that directory run the following commands. There is no LogLens package to install. Once you have downloaded the code you do not need an internet connection to run the code.

## Running a check

Start with the sample CSV provided. To count the number of `ERROR` lines in it:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

This should return:

```text
Records matching ERROR: 2
```

To count all lines in the sample CSV, omit the optional `--level` flag:

```bash
python loglens.py --file data/sample_logs.csv
```

This should return:

```text
Records matching ALL: 6
```

### Running your own CSV

Your CSV must contain columns called `timestamp`, `level`, and `message`. To search for a specific level, set the `level` column to `INFO`, `WARN`, or `ERROR` (in uppercase). From the root of the project, substitute your CSV path into the example:

```bash
python loglens.py --file "path/to/your-log.csv" --level WARN
```

The `--file` flag is mandatory and `--level` is optional. For a list of available flags, execute `python loglens.py --help`. LogLens will read your CSV, output a count, and make no changes or uploads to the file.

## Problems and fixes

- **No Python found or version is older than 3.10:** Run `python --version`. Consider using `py` or `python3` with an appropriate version if this command is available.
- **File not found or Python can’t open `loglens.py`:** Ensure that you are in the right directory (the root of this repository) and that the CSV file specified after `--file` actually exists. If your file path contains spaces, be sure to place it between quotation marks.
- **CSV must contain `timestamp`, `level`, and `message` columns:** Ensure that your file’s header row contains the correct column names. Compare it to the sample CSV. The names must match.
- **Invalid choice for `--level`:** Ensure that your choice is one of the following (in uppercase): `INFO`, `WARN`, `ERROR`.
- **Cannot read file:** Confirm that you are allowed to read the CSV file at the specified location.

When creating a public issue on GitHub, please include both the command and the error message. If appropriate, you may include a (sanitized) snippet of your CSV as an example. Please do not include any original CSVs containing sensitive or private log information.
