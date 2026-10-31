**English** · [中文](安装)

# Installation

## Requirements

- **Windows x64** (64-bit). The package metadata lists Windows 10 and Windows 11.
- **Python 3.10 or newer**, verified on Python 3.10 – 3.14.
- Nothing else. The wheel brings its own runtime: no browser download, and no third-party Python dependencies on Windows.

macOS arm64 does not use the PyPI wheel (see [macOS arm64](#macos-arm64) below). Linux is not supported.

## Install

```sh
python -m pip install ruyijs
```

## Upgrade

```sh
python -m pip install --upgrade ruyijs
```

## Verify

```python
import ruyijs
print(ruyijs.__version__)          # 0.2.1
print(ruyijs.get_runtime_path())   # runtime root that contains dist/ and vendor/
```

Then run one line of JavaScript:

```python
from ruyijs import Context

with Context() as context:
    print(context.eval("navigator.userAgent"))   # a Firefox user agent
```

With a clone of the repository you can also run the offline smoke test that CI runs against an installed wheel. It checks evaluation, value conversion, JS exceptions, page loading with offline resources, the event loop and the Firefox identity the engine reports, and ends with `all smoke checks passed`:

```sh
python ci/smoke_test.py
```

## What the wheel bundles

The Windows wheel ships a SHA256-pinned runtime of about 42 MB:

- `js.exe` — the SpiderMonkey shell (Firefox 159) linked with the ruyiJS browser environment, plus its runtime libraries;
- Necko — Firefox's network stack (HTTP/1.1, HTTP/2, HTTP/3, with TLS done by NSS);
- the embedded CPython and the Python packages the Necko helper uses (listed in [NOTICE](https://github.com/cutetailbud/ff-ruyijs/blob/main/NOTICE)).

Local scripts run offline right after installation. The pinned archive — its name, size, SHA-256, the shell and inventory hashes, and the release URL — is recorded in [`runtime.json`](https://github.com/cutetailbud/ff-ruyijs/blob/main/runtime.json). When `setup.py` builds a wheel, `tools/wheel_runtime.py` downloads that archive and verifies it against `runtime.json`.

## How the runtime is found

`Context` and `get_runtime_path()` never download anything. The shell is chosen in this order:

1. `Context(shell=...)`, if given;
2. the `RUYIJS_SHELL` environment variable — the path of an existing `js.exe` (`js` on macOS); the runtime root is two levels above it;
3. `dist/js.exe` in a source checkout, when the package is imported from the repository's `python/` folder;
4. the runtime bundled in the installed package (`ruyijs/_runtime`).

If none exists, a `FileNotFoundError` lists the paths that were searched.

## Using a source checkout without compiling

GitHub releases carry the prebuilt runtime as `ruyijs-runtime-<version>-win-amd64.zip` (`dist/js.exe`, runtime libraries, Necko). Unzip it and either set `RUYIJS_SHELL=<unzip-dir>\dist\js.exe`, or place it at the repository root so that `dist/js.exe` and `vendor/necko-derived` exist; `python/ruyijs` then finds it. To compile `js.exe` yourself, see [Build from Source](Build-from-Source).

## macOS arm64

macOS arm64 is not served by the PyPI wheel. There are two routes, both described in [docs/macos.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/macos.md):

- **Source build** with Python 3.12 and two official Firefox donor trees kept outside the repository — see [Build from Source](Build-from-Source#macos-arm64).
- **Fork-release wheel**: the macOS maintainer's fork release [`v0.2.1`](https://github.com/Facetomyself/ff-ruyijs/releases/tag/v0.2.1) carries a `macosx_26_0_arm64` wheel and `ruyijs-runtime-macos-arm64.zip` (`runtime.json` records that zip under `macos`). It is not on PyPI.

On macOS the package depends on `requests`, `brotli` and `zstandard`. Network coverage on macOS is narrower than on Windows: docs/macos.md lists what was verified (direct HTTPS over HTTP/2, the HTTP/1.1 and HTTP/3 paths) and what was not (the proxy path, for example, was not retested).

## Linux

Not supported. On any platform other than Windows x64 and macOS arm64, `get_runtime_path()` raises `OSError: ruyijs requires Windows x64 or macOS arm64`.

---

Next: [Quick Start](Quick-Start)
