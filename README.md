# Calpaper site (old address)

The current website lives at https://calpaper.app; its source is `Website/` in the app repository.

- `index.html`, `support/`, `privacy/`: redirect directly to the corresponding page on calpaper.app, preserving queries and anchors.
- `shortcut.json`: read by installed apps to find the shared shortcut. Keep this endpoint available and its contents unchanged during website migrations.

Published from this private app repository (`Site/`, via `Scripts/publish-site.sh`) to `dgarhdez/calpaper-site`. Edit the source here, not the public copy.
