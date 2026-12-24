# Checklist: fs-kernel-settings

- [ ] M1 (24.12.) The words crate is now `fs-kernel-words` 0.17.1 and stays a dependency for the TEXTS (declared_texts, texts, scoped_view). What is left of M1 is only `WEEK_START_CHOICES` (standard.rs), which the words crate also uses in `with_week_start` (one truth): moving it is a cut with the owner of the words crate and the types home, not a local edit here.
- [ ] M2 Delete `XdgFiles` (feature `xdg-files`); `MemoryStore` stays as the test store, behind a fake/test feature if possible.
- [ ] M3 The first commits are a pure move and rename; every behaviour change is its own commit.
- [ ] M4 Update `fs-tool-release/data/security-list.toml` to this crate and repo name in the same wave (write_rules, lock, profile, access are security).
- [ ] Texts: the doc comments that named the crate now say `fs-kernel-settings` (24.12.). Left on purpose: the program and the rpc client keep their names (`fs-settings`, `fs-settings-rpc`; the client becomes `fs-kernel-settings-rpc` in its own wave), the owner label string `"fs-settings"` in `standard.rs` (`CatalogFile::parse(DATA, ...)`, it is data in messages: decide with the tests that read it), the DRAFT header of `settings.capnp`, and the README history line.
- [ ] First landing: standard files done; manifest and CI callers still to add (first-landing step of the tool).
- [ ] Switch wave: components (render, app, notification), starter (git tag pin to registry), fs-module-setting; no pointer crate, no re-export.
- [ ] 23.12. The repo main holds one old commit (51ca80a, 17.11.): a broken snapshot of the crate fs-settings (workspace-inherited fields, no workspace root, git dependency on the old org). It is the born home of this crate; the first landing of the real crate replaces the snapshot and brings the standard files. Until then main has no green check, which is expected.
