# fs-data-licenses

The SPDX license list as data: every license and exception (SPDX id, name, text, OSI and FSF marks, deprecation) exactly as the upstream data repository publishes it. No code here.

1. `spdx/` holds the upstream `json` folder unchanged (`licenses.json`, `exceptions.json`, `details/`, `exceptions/`); `spdx/SOURCE.toml` names the upstream tag, commit and list version.
2. The list is updated in a fixed rhythm by copying the next upstream release over `spdx/` and changing `SOURCE.toml`; we never edit an upstream file. Our own notes on a license are separate objects of the module `fs-module-licenses`.
3. The reader of the files and the license check live in other repos (`fs-object-license-expression`, `fs-module-licenses`, `fs-operator-code`).

Prepared with the help of an AI assistant (Claude).
