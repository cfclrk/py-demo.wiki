# Test and lint on every push

Should we use pylint?

# Release when tag is pushed

Releasing a python project should mean pushing a new version of the project to a
PyPI repository (either _the_ [PyPI][pypi] or a private PyPI repository).

In some cases, if you also choose to release a binary executable per OS (say,
using [pyinstaller][pyinstaller]), creating a new release would also involve
uploading the binaries somewhere.

## GitHub Release

First off: python projects usually shouldn't need GitHub Releases. A
[PyPI][pypi] repository should be the go-to mechanism distributing python
projects. The only reason to create a GitHub Release is to distribute executable
binaries if you are creating them.

### content-type

All assets included in a GitHub Release must specify a `content-type` which can
be any [MIME type][mime-type]. A MIME type is just a short string that helps to
indicate what sort of file something is (a zip? a text file? an image?) so that
clients might choose how to best deal with this file. In this sense, MIME types
are similar to [magic numbers][magic-number].

When _downloading_ a release asset from GitHub, the GitHub documentation
suggests setting the `Accept` header to [application/octet-stream][octet-stream]
(which is the most general content-type that exists).

### content-type for an executable binary

Appropriate MIME types for an executable binary might be any of:

- `application/octet-stream`: Stuff, could be anything
- `application/x-mach-binary`: A MacOS executable binary
- `application/x-executable`: A Linux executable binary

Some repositories just set the `content-type` to `application/octet-stream` for
every asset. This works, but I think it's best to narrow things down as much as
possible. Using more specific content types can be really helpful to programs
that attempt to discover and download assets.

For example, say you want to programmatically fetch a GitHub Release asset
suitable for my MacBook. You might write a script like this:

``` bash
RepoURL=https://api.github.com/repos/cfclrk/py-demo

Asset=$(curl -s $RepoURL/releases/latest \
            | jq '.assets[]
                  | select(.content_type == "application/x-mach-binary")
                  | .id')

curl -sSL \
     $RepoURL/releases/assets/$Asset \
     -o py-demo
```

Without being able to filter assets by their `content_type`, you have to invent
additional heuristics like: "does the asset's name contain `darwin-amd64` or
`darwin-x86_64`?"

[magic-number]: https://en.wikipedia.org/wiki/File_format#Magic_number
[mime-type]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types
[octet-stream]: https://kb.iu.edu/d/agtj
[pyinstaller]: https://pyinstaller.readthedocs.io/en/stable/
[pypi]: https://pypi.org/
