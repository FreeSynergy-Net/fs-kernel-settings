# Changelog

## 0.17.0

The crate `fs-settings` (components 0.16.0) continues here as `fs-kernel-settings`; the history is kept.

- Breaking: new crate name and path; the old name gets no further release.
- Removed (breaking): `XdgFiles` and the feature `xdg-files` (the old file store); `MemoryStore` stays as the test store.
- Changed: the text and message crates are `fs-kernel-words` and `fs-kernel-mf2` 0.17.1 (0.17.0 of both was never released; were `fs-components-words` and `fs-components-mf2`); use lines and dependency lines only, no behaviour change.
