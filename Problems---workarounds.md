# Qt

Because we use `PySide2`, you can't also install `PyQt`. (Further discussion in [issue #220](https://github.com/murthylab/sleap/issues/220).) The sleap conda package will prevent you from installing anything that requires `PyQt`, but the error message is not helpful.

Note that `jupyter` requires `PyQt` but `jupyterlab` does not. You should install `jupyterlab` if you want to use Jupyter.

## Qt xcb plugin on Linux

*Problem*: You're trying to run `sleap-label` on Linux and get an error saying

`qt.qpa.plugin: Could not load the Qt platform plugin "xcb" in "" even though it was found.`
(plus lots of other things).

This problem usually occurs because Qt/xcb needs the `libxkbcommon-x11.so` library. This library was bundled with PySide2 before 5.12.1 but isn't included any more.

*Solution*: either manually install `libxkbcommon-x11` (e.g., run `sudo apt-get install libx11-xcb1` if you're using Ubuntu and have sudo rights) or manually install PySide2 5.12.0 by running `pip install PySide2==5.12.0` (inside your SLEAP conda environment if you installed in a conda environment as recommended).

(Further discussion in [issue #351](https://github.com/murthylab/sleap/issues/351).)

# Packages from system install

Sometimes Python will use packages from the system install rather than the conda environment. This is a [known issue](https://github.com/conda/conda/issues/7173) with conda, and the [easiest solution](https://stackoverflow.com/questions/52655887/how-to-prevent-anaconda-environment-from-reading-libraries-installed-in-local) is to add `-s` when you run Python, e.g.,
```
python -s sleap/gui/app.py
```

# Conda-Forge

We've had problems with some of the packages on Conda-Forge, so you should make sure that you're not using the conda-forge channel when installing sleap. In most cases this is addressed by adding `-c defaults` when you create the sleap conda environment, i.e.,
```
conda create -n sleap_env -c defaults -c sleap sleap python=3.6 -y
```

If this still doesn't work (because your default conda channel isn't right), then try:
```
conda config --add channels https://repo.anaconda.com/pkgs/main
```