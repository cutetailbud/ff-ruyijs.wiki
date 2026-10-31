**English** · [中文](贡献与许可)

# Contributing and License

## Contributing

Bug reports, Firefox-parity findings, docs fixes and focused pull requests are all welcome. Before opening a PR, read [CONTRIBUTING.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/CONTRIBUTING.md) and the relevant owner record under [docs/owners/](https://github.com/cutetailbud/ff-ruyijs/tree/main/docs/owners).

### The architecture rules, in brief

- **One owner per API.** Every constructor, prototype, descriptor and global has exactly one production installer. Extend the existing owner; do not add a second implementation or an `if (!window.X)` fallback.
- **No JavaScript overlays.** Browser APIs are native C++ in their bounded context (`src/<context>/`). Do not generate or inject JS shims, and do not hard-code site-specific values.
- **Dependency direction.** Domain code has no SpiderMonkey, Python or C ABI dependency. Adapters translate; interfaces own only ABI and lifecycle. Python and the C ABI share one runtime assembly.
- **Realm-correct objects.** Realm objects are created by that realm's factory and never cloned from the main realm.
- **One browser API domain per change.** Any new single file over 200 lines needs a short responsibility and split rationale in the PR description.
- **Measure against Firefox.** Behaviour changes should cite real Firefox 159 output, and a difference that remains should be documented.

### Pull request checklist

- [ ] The owner record (bounded context, state source, factory, installer, tests) is updated for API changes
- [ ] When C++ changes, the shell is rebuilt (`js.exe` on Windows, `js` on macOS) together with the client library (`python -B tools/build.py ...`)
- [ ] Behaviour is checked through both Python and the C ABI
- [ ] Tests cover the owner, descriptors/prototypes, invalid receivers and realm behaviour, not just "it exists"
- [ ] The diff contains no build outputs, captures, logs, credentials or proxy details

Build instructions: [Build from Source](Build-from-Source).

### Reporting issues

Include the ruyijs version or commit; your Windows version, or your macOS version and Xcode version; the Firefox tag and which of the two donor objdirs the build used; a minimal script, the actual output and, where possible, what real Firefox returns for the same code. macOS reports also list the Python version ([docs/macos.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/docs/macos.md)).

### Security issues

ruyiJS executes untrusted third-party JavaScript and talks to the network. Do **not** open a public issue for a vulnerability — report it privately as described in [SECURITY.md](https://github.com/cutetailbud/ff-ruyijs/blob/main/SECURITY.md), with the affected version or commit, the impact and minimal reproduction steps.

- In scope: escapes from a page realm into the controller realm or the host, memory-safety bugs in ruyijs code, the named-pipe RPC and C ABI, TLS/certificate validation in the Necko transport, and leaks between contexts.
- Out of scope: vulnerabilities in upstream SpiderMonkey/Firefox (report them to [Mozilla](https://www.mozilla.org/security/)), and the expected ability of a page you choose to run to observe the configured environment.
- Only the latest release receives security fixes.

## License

ff-ruyijs is **dual-licensed**. You may use it under either:

1. **[AGPL-3.0-only](https://github.com/cutetailbud/ff-ruyijs/blob/main/LICENSE)** — free of charge, for any purpose including commercial use, as long as you comply: if you distribute ff-ruyijs or a modified version, **or offer it to users over a network** (a hosted service or API), you must publish the complete source of your version under the AGPL-3.0.
2. **[A commercial license](https://github.com/cutetailbud/ff-ruyijs/blob/main/COMMERCIAL-LICENSE.md)** from the author — for when the AGPL-3.0 terms do not fit.

You need a commercial license to ship ff-ruyijs, or a product that includes or is based on it, without releasing your source under the AGPL-3.0; to offer a network service built on a modified ff-ruyijs without publishing those modifications; or to obtain terms the AGPL-3.0 does not provide (warranty, indemnity, support, private fixes). If you comply with the AGPL-3.0, you do not need one.

**Scope.** The dual license covers the code the ff-ruyijs author wrote: the Python package, the C++ binding and browser subsystems, the build tools and the documentation. Third-party components keep their own licenses. The Mozilla Firefox / SpiderMonkey / Necko code is MPL-2.0 under either choice, and those files stay available under the MPL-2.0.

**Licensing history** ([NOTICE](https://github.com/cutetailbud/ff-ruyijs/blob/main/NOTICE)). Releases up to and including 0.1.8 were published under the MPL-2.0, and releases 0.1.9 through 0.2.1 under the ff-ruyijs Source Available License v1.0. Each published release remains available under the license it shipped with; later releases are AGPL-3.0-only or commercial.

**Contributions.** By submitting a contribution you agree that it is licensed under the AGPL-3.0, and you grant the project author a perpetual, worldwide, non-exclusive, royalty-free, irrevocable license to use, modify, sublicense and distribute it under other license terms, including commercial ones. You confirm that you have the right to grant this. Changes to Mozilla-derived files remain under the MPL-2.0.

### Third-party components

The binary and portable releases collect every license text under `licenses/`. From [NOTICE](https://github.com/cutetailbud/ff-ruyijs/blob/main/NOTICE):

| Component | License |
| --- | --- |
| Mozilla SpiderMonkey / Necko / Firefox | MPL-2.0 |
| HarfBuzz | Old MIT |
| encoding_rs | Apache-2.0 OR MIT |
| Brotli | MIT |
| CPython (embedded runtime) | PSF-2.0 |
| Python packages used by Necko (h2, hpack, hyperframe, cryptography, cffi, pycparser, certifi, idna, charset-normalizer, publicsuffixlist, brotli, requests, urllib3, zstandard) | their respective licenses |
| Microsoft Visual C++ runtime | Microsoft Visual Studio redistribution terms |

ruyijs is not affiliated with or endorsed by Mozilla. "Firefox" is a trademark of the Mozilla Foundation.

## Contact

Questions, permission requests, commercial licensing, or just to talk shop:

- **WeChat:** 如意 (the author)
- **WeChat group:** AI浏览器ruyijs过检测交流群3 — the group QR code in the README refreshes periodically; if it has expired, add the author on WeChat (如意) for an invite.
- **Commercial license:** contact the author on WeChat, or open an issue on [GitHub](https://github.com/cutetailbud/ff-ruyijs/issues) titled "Commercial license", describing your product, how ff-ruyijs is used in it, and how it is distributed or deployed.
- **Community:** [LinuxDO](https://linux.do/t/topic/3078486)

If ff-ruyijs saved you from reimplementing a browser, a star on [GitHub](https://github.com/cutetailbud/ff-ruyijs) helps others find it.
