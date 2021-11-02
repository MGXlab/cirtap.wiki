# Index

This creates a `tsv` file that contains presence/absence of files.
The index file is used by other subcommands, mainly `collect`, to generate lists of files.
Having the list beforehand, removes the requirement of having to iterate over all hundreds of thousands of dirs and specifically checking for file presence for a given genome id.

## Usage

Two positional arguments are required:
  - the path to a local genomes dir that holds all genome directories
  - the path of the output tsv file

```
$ cirtap index -j 8 path/to/patric/genomes my_index.tsv
```

## Contents

- Columns

```
     1	genome_id
     2	patric_genome
     3	patric_features
     4	patric_proteins
     5	patric_patwhays
     6	patric_functions
     7	patric_rnas
     8	patric_annotations
     9	patric_spgenes
    10	patric_subsystems
    11	refseq_cds
    12	refseq_proteins
    13	refseq_features
    14	refseq_functions
    15	refseq_rnas
    16	refseq_genbank
    17	refseq_annotations
    18	refseq_patwhays
    19	refseq_rna_tab
```

- Columns prefixed with `patric_` represent `.PATRIC.` files (e.g. `12345.67.PATRIC.frn`) and those prefixed with `refseq_` RefSeq ones.

Any type of scripting language can be used to generate some array of genome ids that are of interest. 
