The Windows conda package is automatically built and uploaded whenever a [new release](https://github.com/murthylab/sleap/releases) is published.

If you need to manually build a conda package (e.g., for another platform or for testing), make sure you're inside a conda environment that has `conda-build` and run:

```
set GIT_DESCRIBE_TAG=v<X>.<Y>.<Z>
set GIT_DESCRIBE_NUMBER=1
conda build .conda
```
(replace `<X>.<Y>.<Z>` with the appropriate version number. If you're using a unix-like shell, you may need `export` instead of `set`.)

If the build is successful, conda-build will print a file path such as `D:\Anaconda3\conda-bld\win-64\sleap-0.1.1-py36_1.tar.bz2`. You can upload the package to conda by running:

```
anaconda upload --force D:\Anaconda3\conda-bld\win-64\sleap-0.1.1-py36_1.tar.bz2
```

(You'll need the sleap channel credentials.)

You can confirm that the file is available (and check download statistics) [here](https://anaconda.org/sleap/sleap).

There's also a recipe in `.conda-cpu/` to make a version of the package with `tensorflow` rather than `tensorflow-gpu`. The build recipe applies a patch to modify the requirements before building (this patch may need to be revised if we modify the files it patches). Build this package by running:

```
conda build .conda-cpu
```

# Modifying dependencies

There are six files which control different aspects of our dependencies:

`environment.yml` is used by conda, `requirements.txt` is used by pip and setuptools (which creates the `sleap-label`, `sleap-train` and `sleap-track` entry-points), and `dev_requirements.txt` is used by pip for installing developer dependencies (e.g., `pytest`).

The files within the `.conda/` directory control how the conda package is *built*. The dependencies which can be downloaded from conda alongside the `sleap` conda package must be specified in `meta.yaml`. Anything that we need to install with `pip` *inside* the conda package should be specified in `build.sh` (for Linux/MacOS X) and `bld.bat` (for Windows).

# Known Issues

The package `.tar.bz2` file should be relatively large (~200MB). If it's fairly small, the pip packages weren't included. The conda build script (`.conda/build.bat` on Windows, `.conda/build.sh` on Linux/Mac) is supposed to care of this, but it's a bit hacky so it's possible this may break (especially on newer versions of conda-build).

## Windows

We've had problems with conda-build 3.18 on Windows, so if this doesn't work, try using conda-build 3.17 (that's what AppVeyor is set to use [here](https://github.com/murthylab/sleap/blob/4470f9a51e0228e92a112b2c18e617297de3fdaf/appveyor.yml#L35)). These issues are related to the fact that we're using pip to install packages that we want included within the conda package. See [issue #156](https://github.com/murthylab/sleap/issues/156).

## Mac

We've similarly had problems on MacOS X when conda tries to re-link some packages installed by pip. Specifically, it was failing to re-link Pillow, which was installed by pip as an imgaug dependency. The solution was to add Pillow to the list of conda dependencies so it wouldn't be installed by pip.

The build process is *very* slow (e.g., over 3 hours).