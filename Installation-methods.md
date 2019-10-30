# Conda package

```
conda create -n sleap_env -c defaults -c sleap sleap python=3.6 -y
```

You'll get a conda environment named `sleap_env` from which you can run `sleap-label`.

# Development installation from repo

```
git clone https://github.com/murthylab/sleap.git
cd sleap
conda env create -n sleap_dev -f environment.yml
conda activate sleap_dev
pip install -r dev_requirements.txt
pip install --no-deps -e . 
```

You'll get a conda environment named `sleap_dev` from which you can run `python sleap/gui/app.py` (etc.)

# Pip installation from repo

On Windows you'll need to use conda to install `tensorflow-gpu` and `Shapely`:

```
conda env create -n sleap_env python=3.6 tensorflow-gpu=1.13 Shapely
conda activate sleap_env
```

You can then pip install inside this environment:

```
pip install git+https://github.com/murthylab/sleap.git
```

If you want to install a specific branch (e.g., develop), you can instead run:

```
pip install git+https://github.com/murthylab/sleap.git@develop
```

Either way, you'll end up with a `sleap_env` conda environment from which you can run `sleap-label`.