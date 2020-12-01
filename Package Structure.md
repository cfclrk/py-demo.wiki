# Why a src directory?

See:

- https://blog.ionelmc.ro/2014/05/25/python-packaging/
- https://hynek.me/articles/testing-packaging/
- http://andrewsforge.com/article/python-new-package-landscape/
- https://docs.pytest.org/en/latest/goodpractices.html#choosing-a-test-layout-import-rules

setuptools doc:

- https://setuptools.readthedocs.io/en/latest/setuptools.html#using-a-src-layout

# Packaging

## Use a pyproject.toml?

It's not a question of _whether_ we should use the `pyproject.toml`, but _when_.

Theoretically PEP517 should let us get rid of all the "pip install -U pip
setuptools" stuff in the GitHub Actions workflows (not to mention local
development).

As of python 3.9, the [official documentation][distributing] still recommends
using `setuptools`, `wheel`, and `twine`.

The python packaging landscape is pretty full with tools trying to be compatible
with the `pyproject.toml`.

- [pep517][pep517-tool] which you can currently use like:

  ```bash
  python -m pep517.build path/to/source
  ```

  Recommended on the setuptools site:
  https://setuptools.readthedocs.io/en/latest/build_meta.html

  This project is currently working to discourage people from using it from the
  CLI, and will instead only be a library. It will likely point people to
  [python-build][python-build] as a CLI. See:
  https://github.com/pypa/pep517/issues/91

- [poetry][poetry]

- [python-build][python-build]: Adopted into PyPA.

- [pipenv][pipenv]: Recommended by the PyPA. Uses a non-standard `Pipfile`.

[pep517-tool]: https://pypi.org/project/pep517/
[poetry]: https://python-poetry.org/
[python-build]: https://github.com/pypa/build
[distributing]: https://docs.python.org/3/distributing/index.html
[pipenv]: https://github.com/pypa/pipenv
