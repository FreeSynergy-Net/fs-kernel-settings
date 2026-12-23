# Checklist: fs-kernel-settings

- [ ] M1 Cut the `fs-components-words` dependency: the week-start choices become catalog data or a value list in fs-kernel-types.
- [ ] M2 Delete `XdgFiles` (feature `xdg-files`); `MemoryStore` stays as the test store, behind a fake/test feature if possible.
- [ ] M3 The first commits are a pure move and rename; every behaviour change is its own commit.
- [ ] M4 Update `fs-tool-release/data/security-list.toml` to this crate and repo name in the same wave (write_rules, lock, profile, access are security).
- [ ] Texts, doc comments and the owner label `fs-settings` (standard.rs, tests/suite.rs) still carry the old crate name: decide per place (program name vs crate name).
- [ ] First landing: standard files done; manifest and CI callers still to add (first-landing step of the tool).
- [ ] Switch wave: components (render, app, notification), starter (git tag pin to registry), fs-module-setting; no pointer crate, no re-export.
- [ ] 23.12. The repo main holds one old commit (51ca80a, 17.11.): a broken snapshot of the crate fs-settings (workspace-inherited fields, no workspace root, git dependency on the old org). It is the born home of this crate; the first landing of the real crate replaces the snapshot and brings the standard files. Until then main has no green check, which is expected.
