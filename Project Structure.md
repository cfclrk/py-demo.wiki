# Why a src directory?

Some good blogs that explain this:

- <https://blog.ionelmc.ro/2014/05/25/python-packaging/>
- <https://hynek.me/articles/testing-packaging/>
- <http://andrewsforge.com/article/python-new-package-landscape/>
- <https://docs.pytest.org/en/latest/goodpractices.html#choosing-a-test-layout-import-rules>

The `setuptools` documentation itself has some info:

- <https://setuptools.readthedocs.io/en/latest/userguide/declarative_config.html#using-a-src-layout>

# Packaging

## Use a pyproject.toml?

Yes! At least eventually; it's just a question of when (now?).

[PEP517][pep517] **A build-system independent format for source trees** should
eventually let us get rid of all the `pip install -U pip setuptools` stuff in
the GitHub Actions workflows (not to mention local development).

As of python 3.9, the [official documentation][distributing] still recommends
using `setuptools`, `wheel`, and `twine`:

 > The currently recommended build and distribution tools can be installed by
 > invoking the pip module at the command line:
 >
 >     python -m pip install setuptools wheel twine

The python packaging landscape is pretty full with tools trying to be compatible
with the `pyproject.toml`.

- [build][pypa-build]

  Adopted into [PyPA][pypa]. This tool is currently recommended on the
  [setuptools
  site](https://setuptools.readthedocs.io/en/latest/build_meta.html).

  > To build the package, use [PyPA build][pypa-build]

- [pep517][pep517-tool]

  This project used to be a CLI program but is currently reposition itself as
  only a library. For folks who want a CLI, it is currently (April 2021)
  pointing people to [build][pypa-build]. See:
  https://github.com/pypa/pep517/issues/91

- [poetry][poetry]

- [pipenv][pipenv]

  Recommended by [PyPA][pypa]. Uses a (non-standard) `Pipfile` and
  `Pipfile.lock`. Pipenv poineered some great ideas in the Python ecosystem. A
  lot of people love Pipenv because it forces everyone into roughly the same
  workflow.

  **Opinion**: Personally I avoid pipenv because, I think, it tries to do too
  much, and ends up creating as many problems for me as it solves. I think the
  folks over at [PyPA][pypa] have done a disservice by recommending pipenv in
  their [Tool Recommendations][pypa-tools] and their guide on [Managing
  Application Dependencies][pypa-deps]. It's telling that they do not use pipenv
  in their guide on [Packaging and distributing projects][pypa-dist], nor in
  their [sample project][pypa-sample].

  Mostly, pipenv clashes the ethos of programming that I try to follow, which is
  one of [Programming with Hand Tools][hand-tools]. Pipenv is not a simple,
  composable tool; you either go all-in (and force everyone else you work with
  to do so as well), or you don't use it at all. Pipenv might be a great choice
  for you; I just don't think it's difinitively "the winner", and it should not
  be publicized as such by [PyPA][pypa].

[pep517]: https://www.python.org/dev/peps/pep-0517/
[pypa]: https://packaging.python.org
[pep517-tool]: https://pypi.org/project/pep517
[poetry]: https://python-poetry.org
[pypa-build]: https://github.com/pypa/build
[distributing]: https://docs.python.org/3/distributing/index.html
[pipenv]: https://github.com/pypa/pipenv
[pypa-tools]: https://packaging.python.org/guides/tool-recommendations
[pypa-deps]: https://packaging.python.org/tutorials/managing-dependencies
[pypa-dist]: https://packaging.python.org/guides/distributing-packages-using-setuptools
[pypa-sample]: https://github.com/pypa/sampleproject
[hand-tools]: https://youtu.be/ShEez0JkOFw
