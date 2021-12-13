This modules creates a gzipped archive of selected ids, provided in a simple `.txt` file (one id - one line).

## Usage

```
$ cirtap pack -h
  Create a gzipped tar archive from a list of genome ids in a file

  For now the output specified is a tar.gz file, even if you don't name it as
  such.

Options:
  -g, --genomes-dir PATH  Path to the genomes directory containing all data
                          [required]
  -i, --input-list PATH   Single column file containing one genome id per line
                          [required]
  -o, --output PATH       Output gzipped file to write. For now only gzip
                          compression is supported  [required]
  --loglevel TEXT         Define loglevel  [default: INFO]
  --logfile TEXT          Write logging information in this file
  -h, --help              Show this message and exit.
```