conda is currently the easiest way to install C extensions for Pyston. Pyston certainly supports compiling from source and using other tools such as pip, but if you want to use an essentially-impossible-to-compile-yourself library such as Tensorflow, our pre-built conda packages may be your best option for now.

The easiest way to get started using Pyston with conda is to use our [installer for x86_64](https://github.com/pyston/pyston/releases/download/pyston_2.3.5/PystonConda-2.3.5-Linux-x86_64.sh) or [ARM64](https://github.com/pyston/pyston/releases/download/pyston_2.3.5/PystonConda-2.3.5-Linux-aarch64.sh).

We offer a docker image with this installer pre-installed, so you can just run:
```
docker run -it pyston/conda bash
```

You can also do the following in an existing conda installation:

```
conda create -n pyston_env  # create an empty environment
conda activate pyston_env
echo 'channels: [pyston,conda-forge]' | conda config --env --stdin
conda install pyston # add whatever other packages you want
```

## Error messages

If you see error messages complaining about the version of `python` or `python_abi`, the underlying issue is typically that we are missing a the right version of one of the libraries you are trying to install. (You get these error messages because conda decides to install the CPython library and then tries to install CPython as well.)

These are a bit hard to debug, so feel free to give us the logs and we'll figure it out and get the right version uploaded.

If you'd like to do the investigation yourself, or are just curious, the process I use is to iteratively remove packages from the install request until it starts working again. Sometimes the removed package is the one that causes the issue, but often it is a dependency of that package. Sometimes you'll get lucky and conda will directly complain about the version of the problematic library, but sometimes you have to manually dig through the dependencies and try installing them independently.