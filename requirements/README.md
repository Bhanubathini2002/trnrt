# Locked requirements

CI installs nothing unpinned (OpenSSF Scorecard's Pinned-Dependencies check,
issue #35): every `pip install` in `.github/workflows/` and `docker/Dockerfile`
reads a hash-locked file with `--require-hashes`, except the two that install
only the local checkout (`pip install -e .` in `ci.yml`, `pip install /opt/trnrt`
in the Dockerfile), which download nothing.

| File | Used by | Contents |
| --- | --- | --- |
| `ci-tools.txt` | `ci.yml` (lint, test, package), `release.yml` (build) | pre-commit, mypy, build, twine |
| `test.txt` | `ci.yml` (test) | CPU torch, transformers, tokenizers, trnrt's runtime and test dependencies |
| `image.txt` | `docker/Dockerfile` | transformers, tokenizers only |

`test.txt` and `image.txt` are deliberately minimal about what they install.
`test.txt` leaves trnrt itself out: the test job installs the checkout with
`pip install --no-deps --no-build-isolation -e .` after the locked file, so no
unpinned build download happens. `image.txt` holds only the two packages the
image upgrades over its base, and the Dockerfile installs it with `--no-deps`:
the base already holds their shared dependencies (transformers 5.17.0's base
requirements are the same names as 5.15.0's, the version in the base image),
so no base package is reinstalled.

## Regenerating

With Python 3.13 (the version CI runs) and pip-tools installed:

```bash
pip-compile --generate-hashes requirements/ci-tools.in
pip-compile --generate-hashes --allow-unsafe requirements/test.in
```

`test.in` pins setuptools explicitly (it is otherwise left out as an
"unsafe" package), so `--allow-unsafe` is needed to lock it.

`test.txt` needs one manual step after compiling: delete pip-compile's
`-e file://...` line for trnrt itself (the package is installed separately,
as above). `image.txt` is not compiled: its two wheels are hashed by hand,
because pip-compile would pin the base image's transitive dependencies too
and installing those would reinstall base packages. To re-hash it, download
the wheels pip would install for CPython 3.13 on Linux x86_64 and hash them:

```bash
pip download --no-deps --dest /tmp/image-wheels \
  --python-version 3.13 --only-binary=:all: \
  transformers==5.17.0 tokenizers==0.23.3
pip hash /tmp/image-wheels/*.whl
```

then put each `sha256:` value on its package's line in `image.txt`.

Dependabot's pip ecosystem (`.github/dependabot.yml`) watches this directory,
so the locks get update PRs weekly like `pyproject.toml` does.
