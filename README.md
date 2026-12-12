# carcanvas-build

Unsigned build of upstream CarCanvas 3.0.0 with the iOS 27.3 RC container-access fix
(vendored hotd0g Photos traversal, no App Group requirement).

A push to `main` clones the patched source, builds on `macos-26`, and commits
`CarCanvas-unsigned.ipa` back to the repository.
