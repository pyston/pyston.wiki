wip notes

```
$ conda index -c pyston release/conda_pkgs/
$ conda create -n pyston_env pyston -c `pwd`/release/conda_pkgs/ -c conda-forge --override-channels
$ conda activate pyston_env
```

```
(pyston_env)$ conda install --override-channels -c conda-forge -c `pwd`/release/conda_pkgs/ attrs
(pyston_env)$ python -c "import attr"
Numpy:

(pyston_env)$ conda install --override-channels -c conda-forge -c `pwd`/release/conda_pkgs/ numpy
(pyston_env)$ python -c "import numpy as np; print(np.identity(5))"
```