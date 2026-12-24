# Changelog

## 0.19.0

The crate `fs-settings` (components 0.16.0, and its copy in components up to 0.18.0) continues here as `fs-kernel-settings`; the history is kept. This is the first release of the new name. The number 0.19.0 has no semver tie to `fs-settings`: it says that this crate REPLACES the `fs-settings` line up to 0.18.0. The workspace number 0.17.0 that stood here before was never released (no tag, no index entry). Honest note: the `fs-settings` crate was still in components v0.18.0, so the earlier line "the old name gets no further release" was not true; from now on the old name gets none, and the copy in components is deleted in the switch wave of components 0.19.0 (no pointer crate, no re-export).

- Breaking: new crate name and path; the old name gets no further release.
- Removed (breaking): `XdgFiles` and the feature `xdg-files` (the old file store); `MemoryStore` stays as the test store.
- Changed: the text and message crates are `fs-kernel-words` and `fs-kernel-mf2` 0.17.1 (0.17.0 of both was never released; were `fs-components-words` and `fs-components-mf2`); use lines and dependency lines only, no behaviour change.
- Changed (AI-assisted by Claude Sonnet 5.5; carried from the components copy `crates/fs-settings` at v0.18.0, commit 1c0e9bc1): the kernel interfaces requirement is 0.9.0 (was 0.8.6) and the tests build the connection caller with `fs_kernel_way::Caller::made_up` (dev-dependency `fs-kernel-way` 0.15.1, feature `fake`), as the 0.9.0 `Caller::Connection` holds the way crate's caller. Every other difference between the copy and this crate is the new name, the removed `XdgFiles`, or comments. Honest note for the first release notes: components v0.18.0 still carried a `fs-settings` crate, so "the old name gets no further release" of 0.17.0 was not true; the new name starts its own version line and replaces `fs-settings` <= 0.18.0.
- Changed: the doc comments name the crate `fs-kernel-settings` (comments only). Left on purpose and listed in `CHECKLIST.md`: the program and the rpc client keep their names (`fs-settings`, `fs-settings-rpc`), the owner label string in `standard.rs`, the DRAFT header of `settings.capnp`.
- Sits on the kernel interfaces family 0.9.0. The raise to 0.10.0 is a normal later (breaking) release together with the cut of the week-start choices from the words crate (card M1).
