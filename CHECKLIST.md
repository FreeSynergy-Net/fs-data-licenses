# Checklist: fs-data-licenses

- [ ] 29.12. Name the licence of the SPDX list data (SPDX legal page) in NOTICE.md and set the repo licence file to match, before the first tag. Checked 29.12.: the README of `license-list-data` v3.29.0 names no licence for the data (a claim of CC0-1.0 is NOT confirmed by it); find the statement in the SPDX legal pages or ask the SPDX legal team (from the user's own profile), then write it.
- [ ] 29.12. Fixed update rhythm: a workflow or tool step that fetches the newest upstream release, copies `json` over `spdx/` unchanged and rewrites `SOURCE.toml` (follow upstream, never stay on an old list).
- [ ] 29.12. Size: `spdx/` is 23 MB (740 license files, 86 exception files); check the data gates and the package size ceilings; drop nothing, ask the tool owner for a ceiling if one bites.
- [ ] 29.12. A test in `fs-object-license-expression` or `fs-module-licenses` that every id the foreign `spdx` crate knows has a file here and the other way round (the crate and this list may be on different list versions).

Prepared with the help of an AI assistant (Claude).
