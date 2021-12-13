Packages are available on pypi and conda. 
To get the latest version you should use the main branch of the repo for now. 
If you want to mess with the code install in editable mode (option `-e` with pip).

## From source

```
$ git clone https://github.com/MGXlab/cirtap.git
$ cd cirtap

# Recommended: create a conda/virtual env
$ pip install -e .
```

## PyPI - pip

```
# Recommended: Use a separate virtual environment
$ pip install cirtap
```

## bioconda - conda

The package is also available through the bioconda channel. 
It is best practice to create a separate environment to avoid any collision with existing packages

```
$ conda create -n cirtap -c bioconda cirtap==x.x
```

## Dependencies

`cirtap` has the following package dependencies.

- `biopython`
- `click >=8.0`
- `pandas`
- `ete3`