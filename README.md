# LogLens - find all your log problems fast

A local Python command-line script called LogLens counts records in a CSV log file. All records (or any log level) may be counted. It doesn't identify failures and fix your CSV. Reads the file with no changes made, and doesn't upload the data.

This guide is intended for computing students, and for new technical interns who are familiar with using a terminal and have some background knowledge about CSV files. See [Set up and run LogLens](docs/INSTALL.md) for a step-by-step setup and troubleshooting guide.

## Requirements and things
  1.Python 3.10 or newer. LogLens requires nothing more than the Python standard library and there is
  no package that can be installed using pip.
  
  2.The files of this repository, such as loglens.py and the sample CSV in data/.

## Get started
  1.On the GitHub page of this repository click Code → Download ZIP and unzip the file.
  
  2. Link the extracted repository to the current location using the link button on the right.4. In the extracted repository, in the root folder, that is the folder that contains loglens.py, data/, and docs/, open a terminal.
  2. From the repository root, run:

   ```bash
   python loglens.py --file data/sample_logs.csv --level ERROR
   ```

   Expected output:

   ```text
   Records matching ERROR: 2
   ```

The examples use `python` as the command to start Python. If your computer uses `python3` or `py` to start Python 3.10 or newer, use that command instead. For help finding the repository root, see the [detailed setup instructions](docs/INSTALL.md).
The examples employ the python language. Use the Python launcher python3 or py if your computer has python3 or py as its launcher, and the version is 3.10 or above. If you need assistance finding the repository root or running a command, see the [detailed setup instructions](docs/INSTALL.md).

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
