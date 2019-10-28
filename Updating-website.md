Any commit to `master` will rebuild the website (including documentation pages) from the files in the [docs directory](https://github.com/murthylab/sleap/tree/master/docs) of `master`.

If you want to build docs locally (i.e., to preview changes), then you need to do the following:
1. In the parent directory of the cloned sleap repo, create a folder called `sleap-docs`.
2. On the command line, activate your conda environment, make sure sphinx is installed (dev_requirements.txt)
3. `cd sleap/docs`
4. Run `make html`

That will build the docs locally in `../../sleap-docs`, outside the repo. When things look like you want, just pull to master and it should update the website after a successful build.