# AppVeyor

We use AppVeyor to

- run tests (including coverage reports sent to Coveralls)
- build and upload wheel to PyPI (on **tagged** commits, i.e., releases)
- build and upload conda package to anaconda (on **tagged** commits, i.e., releases)
- build and upload docs to github pages (on every commit to **master** branch)

Currently we just run a Windows instance on AppVeyor.

Passwords in `appveyor.yml` should be encrypted using:

`https://ci.appveyor.com/account/<username>/tools/encrypt` (e.g., [talmo](https://ci.appveyor.com/account/talmo/tools/encrypt))