# Penguin Interpreter releases

This repo holds the published builds of the Penguin Interpreter. It holds
no code. Each release carries:

- the deb and the rpm of the host kit, and the kit tarball
- `SHA256SUMS` for every file of the release
- the complete source as `penguin-interpreter-source-dev.tar.gz`, under
  AGPL-3.0-or-later

The `dev` release always holds the newest dev build, under file names that
never change. Each build also stays on its own release,
`dev-<yyyymmdd>-<commit>`, which is never changed after upload.

The dev channel is not signed. Check each download against `SHA256SUMS`
from the same release: `sha256sum -c --ignore-missing SHA256SUMS`. The
release text names the container image the packages run, pinned by digest.
