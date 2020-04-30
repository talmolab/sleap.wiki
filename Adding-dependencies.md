There are six files which control different aspects of our dependencies:

`environment.yml` is used by conda, `requirements.txt` is used by pip and setuptools (which creates the `sleap-label`, `sleap-train` and `sleap-track` entry-points), and `dev_requirements.txt` is used by pip for installing developer dependencies (e.g., `pytest`).

The files within the `.conda/` directory control how the conda package is *built*. The dependencies which can be downloaded from conda alongside the `sleap` conda package must be specified in `meta.yaml`. Anything that we need to install with `pip` *inside* the conda package should be specified in `build.sh` (for Linux/MacOS X) and `bld.bat` (for Windows).

# Files which list dependencies

`requirements.txt` -> this needs to include *all* requirements, whether installed by `conda` or `pip`. it's used by `setup.py` to get package requirements, and for `pip`-only installations (i.e., installing from source or PyPI  when you don't need Windows GPU support)

`environment.yml` -> used by `conda` when installing from source (`conda env create -n conda_dev -f environment.yml`)

`.conda/meta.yaml` -> conda installable requirements under `run`, these are run requirements for SLEAP conda package (so they'll be installed by conda when you do `conda install -c sleap sleap`

`.conda/build.sh` (for Linux and MacOS) and `.conda/bld.bat` (for Windows) -> scripts for building SLEAP conda package, these need to specify all `pip`-only packages which we want to pre-install into the SLEAP conda package

# Adding dependencies

If you are adding a package that can be installed via `conda` from the default anaconda channel (*not* conda-forge), then add it to `environment.yml`, `requirements.txt` (assuming it can *also* be installed via `pip` from PyPI, since otherwise we'll have a problem), and `.conda/meta.yaml`.

If you are adding a package that must be installed via `pip` from PyPI, then add it to `environment.yml` in the `pip` section, `requirements.txt`, `.conda/build.sh` and `.conda/bld.bat`.