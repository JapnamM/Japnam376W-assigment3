# LogLens - find all your log problems fast

Using the local command in Python named LogLens, you can count how many items are in a CSV log. You can count all items, or you can count based on a specific log level. This will not locate problems in your CSV or attempt to solve them. This will read a file without making any edits and will not upload the data.

This documentation is for computer science students or new technical interns who already know how to use a terminal and are somewhat familiar with CSVs. For a guided walkthrough and troubleshooting, check out [Set up and run LogLens](docs/INSTALL.md).

## Things you'll need

- Python 3.10 or higher (you do not need to use `pip` to install any packages). Within LogLens, all code is from Python's standard library.
- Files from this repo (`loglens.py` and the sample CSV in `data/`)

## Get started

1. Click **Code → Download ZIP** on this repo's GitHub page. Once downloaded, unzip the zip.
2. Go to a terminal at the root of the downloaded repo (you should have `docs/`, `data/`, and `loglens.py` located here).
3. From the repository root, run:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   You should see:

   ```text
   Records matching ERROR: 2
   ```

Note: Within the examples, we use `python` to run this. If you use `py` or another launcher that can open Python 3.10 or higher, please use that instead. For questions regarding how to run this or how to find the root of this repo, check out the [detailed installation instructions](docs/INSTALL.md).

## Count number of records in a CSV

LogLens expects the presence of columns with the exact names: `timestamp`, `level`, and `message`. For an example of a CSV see the [sample CSV](data/sample_logs.csv). Use `--level` with one of the uppercase logging levels `INFO`, `WARN` or `ERROR` to filter on a specific level.

To count all records in the sample CSV from the root of the repo, run:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

The `--file` argument is required and should indicate the location of your CSV. The `--level` argument is optional and will filter results by the specified log level. To see all available arguments for the command run:

```bash
python loglens.py --help
```

See [Run your own file and troubleshoot](docs/INSTALL.md#run-your-own-file) for an example using your own CSV and troubleshooting common problems.

## Questions

If a command fails see the [troubleshooting guide](docs/INSTALL.md#problems-and-fixes). When filing an issue on GitHub be sure to include the command used, any errors that resulted and any environment details (avoid including private log data). If an example is needed include a small CSV that does not contain private dataincluding private log data). If an example is needed include a small CSV that does not contain private data.
