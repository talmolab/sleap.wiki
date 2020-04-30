# Files which list dependencies

`requirements.txt` -> this needs to include *all* requirements, whether installed by `conda` or `pip`. it's used by `setup.py` to get package requirements, and for `pip`-only installations (i.e., installing from source or PyPI  when you don't need Windows GPU support)

`environment.yml` -> used by `conda` when installing from source (`conda env create -n conda_dev -f environment.yml`)

`.conda/meta.yaml` -> conda installable requirements under `run`, these are run requirements for SLEAP conda package (so they'll be installed by conda when you do `conda install -c sleap sleap`

`.conda/build.sh` (for Linux and MacOS) and `.conda/bld.bat` (for Windows) -> scripts for building SLEAP conda package, these need to specify all `pip`-only packages which we want to pre-install into the SLEAP conda package

# Adding dependencies

If you are adding a package that can be installed via `conda` from the default anaconda channel (*not* conda-forge), then add it to `environment.yml`, `requirements.txt` (assuming it can *also* be installed via `pip` from PyPI, since otherwise we'll have a problem), and `.conda/meta.yaml`.

If you are adding a package that must be installed via `pip` from PyPI, then add it to `environment.yml` in the `pip` section, `requirements.txt`, `.conda/build.sh` and `.conda/bld.bat`.