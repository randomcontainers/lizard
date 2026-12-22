# lizard

Container images with [Lizard](https://github.com/terryyin/lizard), which measures the cyclomatic complexity (CCN), length, token count and parameter count of every function in C, C++, Java, Python, JavaScript, Go, Rust and over 20 other languages, and fails when a function goes over the limits you set. `latest` also includes [Cppcheck](https://cppcheck.sourceforge.io/), for finding bugs in the same C and C++ code. Lizard is installed from PyPI into a virtual environment on Ubuntu or Alpine, for `linux/amd64` and `linux/arm64`, and the images are rebuilt when Lizard publishes a release and when the base image changes.

This is an unofficial build, not affiliated with or endorsed by the Lizard project. Report problems with the image in this repository and problems with Lizard itself in the [Lizard issue tracker](https://github.com/terryyin/lizard/issues).

## Quick start

Report every function in the current directory and below:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/lizard .
```

The report lists each function with its NLOC (lines of code without comments and blank lines), CCN, token count, parameter count, length and location, then a summary per file and the functions that exceed a threshold. Without arguments the image prints `lizard --help`.

To use Lizard as a check in CI, set the limits and print only the functions that exceed them, one `file:line: warning: ...` line each, in the format compilers use:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" ghcr.io/randomcontainers/lizard -C 10 -L 60 -a 5 -w .
```

`-C` is the CCN limit (default 15), `-L` the length limit in lines (default 1000) and `-a` the parameter limit (default 100). `-T <field>=<n>` sets a limit for another field, such as `-T nloc=50`. Lizard exits with 1 when more functions exceed a limit than `-i` allows (default 0) and with 0 otherwise.

## Choosing files

Lizard walks the paths you give it, `.` in the examples above, and reads the files whose extension belongs to a language it knows. Options that change which files it reads:

- `-l <language>` keeps only that language, for example `-l cpp` for C and C++ or `-l python`. Repeat it for several. `lizard --help` lists the names.
- `-x <pattern>` excludes paths that match a shell pattern. The pattern is matched against the path as Lizard builds it from the argument, so with `.` the paths start with `./`: `-x './tests/*'`.
- Lizard reads the `.gitignore` of the first path on the command line that has one and applies it, with the usual gitignore syntax, to all the files it finds. `--no-gitignore` turns that off. `.gitignore` files in subdirectories are not read.
- Files with the same content are counted once.

To accept known exceptions, list the function names in `whitelizard.txt` in the working directory, one per line, or put a `#lizard forgives` comment in the function (`// #lizard forgives` in C). The [Lizard documentation](https://github.com/terryyin/lizard/blob/master/docs/extensions-and-warnings.rst) describes both.

## Reports

| Option | Output |
|---|---|
| none | the table described under [Quick start](#quick-start) |
| `-w` | one warning per function over a limit, in the clang/GCC format |
| `--warning-msvs` | the same in the Visual Studio format |
| `--csv` | one CSV line per function: NLOC, CCN, tokens, parameters, length, location, file, name, full name, first and last line |
| `--xml` | cppncss-style XML, which the Jenkins cppncss plugin reads |
| `--checkstyle` | Checkstyle XML with one entry per function, for CI servers that read Checkstyle reports |

`-o <file>` writes the report to a file and picks the format from its name when no format option is given: `.csv`, `.xml` (cppncss) or `.checkstyle.xml`. The CSV and XML reports always exit with 0, so run Lizard twice when a CI job needs both the report and a failing exit code:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint sh ghcr.io/randomcontainers/lizard \
  -c 'lizard -o lizard.checkstyle.xml src && lizard -C 10 -w src'
```

The HTML report (`--html`, or `-o` with a `.html` file) is not available. It needs jinja2, which Lizard does not list as a dependency and the image does not have, so Lizard stops with exit code 2 and the message `HTML Output depends on jinja2`.

`-t <n>` reads files in `n` worker processes, which helps on large trees: `-t "$(nproc)"`.

## Extensions

Extensions add metrics or change how Lizard counts. Load them with `-E<name>`:

- `-m` (or `-Emodified`) counts a whole `switch` as one decision instead of one per `case`.
- `-ENS` counts nested control structures and adds a `--NS` limit; `-END` reports the nesting depth with an `--ND` limit.
- `-Ecognitive` adds Cognitive Complexity, `-Ehalstead` the Halstead metrics.
- `-Eduplicate` reports duplicated code.
- `-Ecpre` ignores the code in `#else` branches of the C preprocessor.

The [list of extensions](https://github.com/terryyin/lizard/blob/master/lizard_ext/README.md) in the Lizard repository has the rest. `-Ewordcount` writes its tag cloud to `codecloud.html` in the working directory; the image has no web browser to open it.

## What is in the image

| | slim | default |
|---|---|---|
| Lizard and its Python dependencies Pygments and pathspec, installed from `requirements.lock` | yes | yes |
| Cppcheck, with its addons and `cppcheck-htmlreport` | no | yes |

`lizard` is in `/usr/local/bin`, linked from a virtual environment in `/usr/local/lib/lizard` that uses the distro's `python3`. pip and Pygments' `pygmentize` stay in the virtual environment. Lizard reads C and C++ files without running a preprocessor, so it needs no compiler or headers.

Cppcheck in `latest` is the [randomcontainers/cppcheck](https://github.com/randomcontainers/cppcheck) build. Run it by replacing the entrypoint:

```sh
docker run --rm --user "$(id -u):$(id -g)" -v "$PWD:/work" --entrypoint cppcheck \
  ghcr.io/randomcontainers/lizard --enable=warning --error-exitcode=1 src
```

## Default or slim

The default image (`latest`) has Lizard and Cppcheck and is recommended for general use: one image measures the complexity of C and C++ code and checks it for bugs, and the two write XML reports that CI servers can show side by side. Use `slim`, which has Lizard only, as the base when you build your own image, or when you do not check C or C++ code.

The default image is also published as `ghcr.io/randomcontainers/lizard-cppcheck`, built in the [lizard-cppcheck](https://github.com/randomcontainers/lizard-cppcheck) repository with the same contents and a different digest.

## Tags

`<version>` is a Lizard release such as `1.26.1`. `<minor>` and `<major>` are its shorter forms, `1.26` and `1`, and follow the newest release in that series.

| Default (with Cppcheck) | Slim | Base |
|---|---|---|
| `latest`, `<version>`, `<minor>`, `<major>` | `slim`, `<version>-slim`, `<minor>-slim`, `<major>-slim` | Ubuntu |
| `ubuntu`, `<version>-ubuntu`, `<minor>-ubuntu`, `<major>-ubuntu` | `slim-ubuntu`, `<version>-slim-ubuntu`, `<minor>-slim-ubuntu`, `<major>-slim-ubuntu` | Ubuntu |
| `<version>-ubuntu26.04` | `<version>-slim-ubuntu26.04` | Ubuntu 26.04 |
| `alpine`, `<version>-alpine`, `<minor>-alpine`, `<major>-alpine` | `slim-alpine`, `<version>-slim-alpine`, `<minor>-slim-alpine`, `<major>-slim-alpine` | Alpine |
| `<version>-alpine3.24` | `<version>-slim-alpine3.24` | Alpine 3.24 |

The images are currently built on Ubuntu 26.04 and Alpine 3.24. Tags without a distro version move to the next distro release when the project does; tags ending in `ubuntu26.04` or `alpine3.24` stay on that release and are no longer rebuilt once the project moves to the next one. Every tag of the current Lizard version, including the exact version, is rebuilt in place (see [Updates](#updates)), so pin a digest when you need the same bytes every time.

## Platforms

`linux/amd64` and `linux/arm64`, for both Ubuntu and Alpine. Both are built natively on GitHub-hosted runners, without emulation. Lizard, Pygments and pathspec are pure Python, so the same wheels from `requirements.lock` are installed on all four combinations of distro and architecture.

## Files and permissions

The working directory is `/work`. The image runs as UID 1000, and any other UID works too: `HOME` is then `/`, and caches go to `/cache`, which anyone can write to. Lizard reads only the files its UID has access to and writes nothing unless you pass `-o` or `-Ewordcount`, so without them the mount can be read-only (`-v "$PWD:/work:ro"`). To read your files and get report files owned by you, run it as your own user:

| Runtime | Flag |
|---|---|
| Docker on Linux (rootful), GitHub Actions | `--user "$(id -u):$(id -g)"` |
| Rootless Podman | `--userns=keep-id` |
| Rootless Docker | `--user 0:0` (root in the container is your user on the host) |
| Docker Desktop on macOS or Windows | none, file ownership is mapped for you |

Lizard builds the paths in its reports from its arguments, so relative arguments such as `.` or `src` give paths that match your checkout.

## Extending the slim image

Use a `slim` tag as the base for your own image. `slim`, `slim-ubuntu` and `slim-alpine` follow new Lizard releases and are rebuilt when its locked Python dependencies or the distro change. Lizard runs from a virtual environment in `/usr/local/lib/lizard`; the `python3` on `PATH` is the distro's interpreter and cannot import Lizard. The distro packages Lizard needs are listed in `/usr/local/share/randomcontainers/lizard/runtime-deps`. Switch to root to install more, then back:

```dockerfile
FROM ghcr.io/randomcontainers/lizard:slim-ubuntu@sha256:...
USER root
RUN apt-get update \
 && apt-get install -y --no-install-recommends git \
 && rm -rf /var/lib/apt/lists/*
USER 1000:1000
```

On Alpine, use `apk add --no-cache git`. The entrypoint is `["tini", "--", "lizard"]`; set your own `ENTRYPOINT` if your image runs a script. To pick up new Lizard releases and base image fixes, let Dependabot or Renovate update the digest in your `FROM` line.

## Verifying

Each image has a build provenance attestation from this repository's GitHub Actions run, signed by the shared build workflow in `randomcontainers/ci`:

```sh
gh attestation verify oci://ghcr.io/randomcontainers/lizard:latest \
  --repo randomcontainers/lizard --signer-repo randomcontainers/ci
```

Images published since November 2026 also have a keyless cosign signature from the same workflow, for admission controllers that check cosign signatures. Tags last built before then have only the attestation.

```sh
cosign verify ghcr.io/randomcontainers/lizard:latest \
  --certificate-identity https://github.com/randomcontainers/ci/.github/workflows/build.yml@refs/tags/v1 \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com \
  --certificate-github-workflow-repository randomcontainers/lizard
```

Images from `ghcr.io/randomcontainers/lizard-cppcheck` are built in [randomcontainers/lizard-cppcheck](https://github.com/randomcontainers/lizard-cppcheck), so use `randomcontainers/lizard-cppcheck` in `--repo` and `--certificate-github-workflow-repository`.

Each platform image also carries an SPDX SBOM that lists the distro and Python packages in it with their versions:

```sh
docker buildx imagetools inspect ghcr.io/randomcontainers/lizard:latest --format '{{ json .SBOM }}'
```

Lizard and its Python dependencies are installed from [`requirements.lock`](requirements.lock), which pins every package to a version and its SHA-256 hashes, and pip refuses anything else. The URL and hash of each installed wheel are in `/usr/local/share/randomcontainers/lizard/source`, and the installed versions in `buildinfo` next to it.

## Updates

The project checks [Lizard on PyPI](https://pypi.org/project/lizard/) several times a day. A release is picked up once it is 24 hours old and PyPI holds a provenance attestation showing it was published from the [terryyin/lizard](https://github.com/terryyin/lizard) repository. The new version and a regenerated `requirements.lock` are then committed together and the images are rebuilt. Only the newest release is built; tags of older versions stay as they were last built. Dependency versions in the lock must have been on PyPI for at least a day. The lock is also regenerated weekly at the same Lizard version, so new Pygments and pathspec releases reach the current tags between Lizard releases.

The images of the current version are also rebuilt when the Ubuntu or Alpine base image changes, the default ones when a new Cppcheck image is published, and all of them at least every 7 days, so distro security fixes reach the current tags.

## Building

```sh
docker build -f Dockerfile.ubuntu --target slim --build-arg VERSION=<version> -t lizard:local .
```

Use `Dockerfile.alpine` for the Alpine image. `<version>` must be the version pinned in `requirements.lock`; the build stops otherwise. The default image is generated from the `combos` section of `package.yml` by [randomcontainers/ci](https://github.com/randomcontainers/ci) and layers this image onto the Cppcheck image.

The command that produced `requirements.lock` is on its second line; it resolves for Python 3.14, the version on both bases. To regenerate the lock at the version in `package.yml`, run `rc lock requirements.lock` in this directory. `rc` is the command-line tool of randomcontainers/ci, and it needs uv on `PATH`.

## Licenses

Lizard is released under the [MIT license](https://github.com/terryyin/lizard/blob/master/LICENSE.txt). The header of its main module, `lizard.py`, names the Apache License 2.0 (Apache-2.0), and the image's license label includes that term. Lizard is pure Python, so the installed files are its source, and the wheel it was installed from is named in `/usr/local/share/randomcontainers/lizard/source`. The image adds Pygments (BSD-2-Clause), pathspec (MPL-2.0) and pip (MIT), which includes packages under the Apache-2.0, BSD-2-Clause, BSD-3-Clause, ISC, MIT, MPL-2.0 and PSF-2.0 licenses. The complete SPDX expression is in the image's `org.opencontainers.image.licenses` label, and each package's license files are in `/usr/local/share/randomcontainers/lizard/licenses/`.

`latest` also contains Cppcheck, licensed under GPL-3.0-or-later, with libraries it compiles in under the Zlib, BSD-2-Clause and 0BSD licenses. Its license files and corresponding source are described in the [cppcheck repository](https://github.com/randomcontainers/cppcheck#licenses).

The files in this repository are available under the MIT license, see [LICENSE](LICENSE).

## Requesting a tool

To suggest another tool, use the [Request a tool](https://github.com/randomcontainers/.github/issues/new?template=tool-request.yml) form.
