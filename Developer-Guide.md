# Style guide (automated)
All code committed must be passed through [black](https://black.readthedocs.io/en/stable/).

Options include running it through an IDE plugin or through [pre-commit](https://pre-commit.com/) ([here's a guide](https://ljvmiranda921.github.io/notebook/2018/06/21/precommits-using-black-and-flake8/) for black specifically).

For reference, `black` attempts to satisfy [pycodestyle](http://pycodestyle.pycqa.org/en/latest/intro.html) rules.

# Naming conventions and docstrings
Since [pycodestyle](http://pycodestyle.pycqa.org/en/latest/intro.html) does not deal with naming conventions or docstrings, those should follow the [Google Style Guide](http://google.github.io/styleguide/pyguide.html).

Specifically, all modules, classes, methods and function docstrings should follow conventions in [section 3.8](http://google.github.io/styleguide/pyguide.html#38-comments-and-docstrings).

Naming of all modules, classes, methods, functions, attributes, variables and exceptions should follow conventions in [section 3.16](http://google.github.io/styleguide/pyguide.html#316-naming).

Linters can help, but these are easy rules to remember and should not conflict with `black` conventions.

The main exception to these rules is Qt-specific GUI modules, which should follow [Qt naming convention](https://wiki.qt.io/Qt_Coding_Style#Declaring_variables).

# Coverage and tests
We run CI through [AppVeyor](https://ci.appveyor.com/project/talmo/sleap).

We use [Coveralls](https://coveralls.io/) with [coveralls-python](https://coveralls-python.readthedocs.io/en/latest/) and [coverage.py](https://coverage.readthedocs.io/en/latest/) integration for coverage reporting.