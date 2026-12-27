---
packages:
  licensor: patch
---

### macOS support caveat

Removed macOS from the listed supported native targets in the README. macOS binaries are still published with releases, but they are not covered by CI tests because macOS runners are scarce and most runs fail after hanging, so these builds should be considered less stable. The test matrix no longer includes macOS.
