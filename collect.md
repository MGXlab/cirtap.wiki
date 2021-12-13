This module facilitates the collection of data across all genome paths.
Currently, there are two sets of data that can be gathered
  - `proteins`: Protein sequences from the `.PATRIC.faa` sequence files (e.g. to create a blastp database)
  - `SSU` : 16S ribosomal gene sequences from the `.frn` files. (e.g. to create a blastn database)

## Usage

```
$ cirtap collect -h
Usage: cirtap collect [OPTIONS] GENOMES_DIR OUTPUT_PATH

  Create sequence sets based on the installed files

  Only 16S rRNA seqs and proteins are supported for now.

  **ATTENTION** Due to the way things are implemented any jobs number you
  supply will be multiplied by 4.

Options:
  -i, --index-path PATH           [required]
  -t, --target-set [SSU|proteins]
                                  Sequence set to create. One of `SSU` (based
                                  on .PATRIC.frn) and `proteins` (based on
                                  .PATRIC.faa)
  -j, --jobs INTEGER              Parallel jobs to run  [default: 1]
  --cleanup                       Remove all intermediate files produced
  --loglevel TEXT                 Define loglevel  [default: INFO]
  --logfile TEXT                  Write logging information in this file
  -h, --help                      Show this message and exit.
```

## Description

The input files are collected from the provided index and are processed in parallel for speeding things up.
Fasta entries in the input are checked for validity, i.e. they need to have a length larger than 1.
This is to avoid some weird artifacts that come from the server side with fasta sequences looking like this

```
>fig|1891241.366.peg.4   Uncharacterized chaperone protein YegD   [Betaproteobacteria bacterium strain Inc-BW-H-2-M_MAG61 | 1891241.366]
1
```

## Output

The output path will contain all intermediate files that were used to collect the data during parallel processing and the final fasta file with all sequences concatenated.
The `--cleanup` flag will remove all the intermediates.