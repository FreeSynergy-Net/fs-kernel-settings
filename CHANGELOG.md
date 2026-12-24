# Changelog

## Unreleased

- Changed (AI-assisted by Claude Sonnet 5.5; carried from the components copy `crates/fs-settings` at v0.18.0, commit 1c0e9bc1): the kernel interfaces requirement is 0.9.0 (was 0.8.6) and the tests build the connection caller with `fs_kernel_way::Caller::made_up` (dev-dependency `fs-kernel-way` 0.15.1, feature `fake`), as the 0.9.0 `Caller::Connection` holds the way crate's caller. Every other difference between the copy and this crate is the new name, the removed `XdgFiles`, or comments. Honest note for the first release notes: components v0.18.0 still carried a `fs-settings` crate, so "the old name gets no further release" of 0.17.0 was not true; the new name starts its own version line and replaces `fs-settings` <= 0.18.0.

## 0.17.0

The crate `fs-settings` (components 0.16.0) continues here as `fs-kernel-settings`; the history is kept.

- Breaking: new crate name and path; the old name gets no further release.
- Removed (breaking): `XdgFiles` and the feature `xdg-files` (the old file store); `MemoryStore` stays as the test store.
- Changed: the text and message crates are `fs-kernel-words` and `fs-kernel-mf2` 0.17.1 (0.17.0 of both was never released; were `fs-components-words` and `fs-components-mf2`); use lines and dependency lines only, no behaviour change.
