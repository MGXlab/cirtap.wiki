This is still shaping up. Packages are available on pypi and conda but these were put there mostly as a packaging test. To get the latest version you should use the main branch of the repo for now. If you want to mess with the code install in editable mode (option `-e` with pip.

```
$ git clone https://github.com/MGXlab/cirtap.git
$ cd cirtap

# Recommended: create a conda/virtual env
$ pip install -e .
```

## pip

```
$ pip install cirtap
```

## conda

The package is also available through the bioconda channel. 
Again, it is best practice to create a separate environment.

```
$ conda create -n cirtap -c bioconda cirtap==x.x
```

## Dependencies

cirtap has the following package dependencies.

- `biopython`
- `click >=8.0`
- `pandas`
- `ete3`