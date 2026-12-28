[![Flathub](https://img.shields.io/flathub/v/rs.ilijaruzic.loopa)](https://flathub.org/apps/rs.ilijaruzic.loopa)
[![CDN](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcdn.ilijaruzic.rs%2Floopa%2Freleases%2Flatest.json&query=%24.version&label=cdn&prefix=v)](https://loopa.ilijaruzic.rs/whats-new)
[![License](https://img.shields.io/badge/license-proprietary-red)](https://loopa.ilijaruzic.rs/policies/license-agreement)

This repository contains the flatpak packaging manifest for Loopa, a cross-platform desktop application developed by Ilija Ruzic.

## Distribution

Loopa is proprietary software.

Redistribution of unmodified copies is permitted in accordance with the
End-User License Agreement.

## Building

```bash
flatpak-builder --user --install --force-clean build-dir rs.ilijaruzic.loopa.yaml
flatpak run rs.ilijaruzic.loopa
```
