# Developing eider-http

```sh
sh scripts/build.sh     # fetch the dependencies, check every module
sh scripts/test.sh      # build, then run tests/*.ei against their .out files (and under TSan)
EIDER_TOOLCHAIN=../eider-lang sh scripts/test.sh   # the same, against an eider-lang checkout
```

The scripts use the toolchain [`eider`](https://github.com/eider-lang/eider-lang/blob/main/docs/site/tooling/eider.md)
picks: `$EIDER_TOOLCHAIN` (an installed toolchain's directory, or an eider-lang checkout for
unreleased work), else the installed release for `eider.toml`'s `eider = "0.12"` (what
`eider toolchain show` prints here). Install `eider` and the latest toolchain with
eider-lang's `install.sh --toolchain` (from its latest release); without either, the
scripts stop with exit 2 and say so. The toolchain's `VERSION` must have this package's
MAJOR.MINOR (the `eider` field of `eider.toml`), else they stop with exit 2 and say which
release to use. eiderc and eider-pkg run through `eider` (`eider eiderc ...`, `eider eider-pkg
...`, with that toolchain), or directly when `eider` is not on the PATH.

The dependencies, eider-json, eider-logging, eider-compression and eider-tls (crypto is the toolchain's), are git packages. To build offline or against a checkout with
uncommitted changes, eider-pkg's `EIDER_PKG_OVERRIDE=json=<dir>` takes it from a local
directory; `scripts/env.sh` sets it for you to `$EIDER_JSON`, else `../eider-json` when that
checkout exists, else the pinned release `.vendor/json` of an eider-lang checkout used as the toolchain
(fetched there and hash-checked on first use by its `scripts/vendor.sh`), else its repository
(network). eider.lock keeps the git source either way (a library doesn't commit its lock). eider-logging, eider-compression
and eider-tls are found the same way (`$EIDER_TLS`, `../eider-tls`, ...). `crypto` is the toolchain's own package
(an eider-lang checkout with `packages/crypto` works). `scripts/test.sh` also runs `tests/tls_interop.sh` (openssl, curl; `skip` without them).

eider-lang's `scripts/verify.sh` builds and tests this repository against its own checkout
when it is next to it (`scripts/check-tools.sh`).

## Versions

`VERSION` and `eider.toml` hold this package's version (semver). Before 1.0 its MAJOR.MINOR
follows the Eider toolchain it goes with (`eider = "0.12"`) and its PATCH is its own;
CHANGELOG.md lists the releases. A release is tagged `v<version>`.
