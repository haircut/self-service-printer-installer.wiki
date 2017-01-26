In this repository's parent directory, you'll find `generator.py`. This script will process your CSV of printer queues (See: [Creating Printer Queue Definitions](https://github.com/haircut/self-service-printer-installer/wiki/Creating-Printer-Queue-Definitions)) and output a usable `printer-installer.py` script, which you will upload to your JSS.

## Running `generator.py`

1. `cd` to the repository's parent directory
2. Execute `python generator.py /path/to/printers.csv`, substituting the actual path to your printer CSV file

The CSV will be read in, converted to a JSON document, saved as a JSON file to the `output/` directory for reference, then injected into a template Python script. This results in `printer-installer.py` being created (or updated) in the `output/` directory.

> Note: If you run `printer-installer.py` locally to test, make sure you do so via sudo. The call to the `jamf` binary therein requires root privileges.