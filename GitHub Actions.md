# Releases

PyPI hosts python packages excellently, so there is really no reason to create a
GitHub Release for a python project unless you are creating and distributing
executable binaries.

## content-type

All assets included in a GitHub Release must specify a `content-type` which can
be any [MIME type][mime-type]. A MIME type is just a short string that helps to
indicate what sort of file something is (a zip? a text file? an image?) so that
clients might choose how to best deal with this file. In this sense, MIME types
are similar to [magic numbers][magic-number].

When _downloading_ a release asset from GitHub, the GitHub documentation
suggests setting the `Accept` header to [application/octet-stream][octet-stream]
(which is the most general content-type that exists).

## content-type for an executable binary

Appropriate MIME types for an executable binary might be any of:

  - `application/octet-stream`: Stuff, could be anything
  - `application/x-mach-binary`: A MacOS executable binary
  - `application/x-executable`: A Linux executable binary

Some repositories choose just set `content-type` to `application/octet-stream`
for every asset. This works, but I think it's best to narrow things down as much
as possible. Using more specific content types can be really helpful to programs
that attempt to discover and download assets.

For example, say I want to programmatically fetch a GitHub Release asset
suitable for my MacBook. I might write a script like this:

    repoUrl=https://api.github.com/repos/cfclrk/py-demo

    assetId=$(curl -s $repoUrl/releases/latest \
        | jq '.assets[] | select(.content_type == "application/x-mach-binary").id')

    curl -sSL -H "Accept: application/octet-stream" \
        $repoUrl/releases/assets/$assetId \
        -o py-demo

Without being able to filter assets by their `content_type`, I would have to
invent heuristics like "is this asset's name something like blah-darwin-amd64 or
balh-darwin-x86_64?"

[octet-stream]: https://kb.iu.edu/d/agtj
[mime-type]: https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types/Common_types
[magic-number]: https://en.wikipedia.org/wiki/File_format#Magic_number
