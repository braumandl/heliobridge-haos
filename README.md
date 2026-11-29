# Heliobridge for Home Assistant OS — archived packaging

[English](README.md) · [Deutsch](README.de.md)

> **The recommended installation and current development have moved to the original project.**
> Simon Eisenmann now provides an official Home Assistant OS app directly in the upstream repository. Please use that version rather than the older apps described in this repository.

**Current project and installation instructions:**  
[**longsleep/heliobridge — Running as a Home Assistant app**](https://github.com/longsleep/heliobridge#running-as-a-home-assistant-app)

The upstream Home Assistant app supports 64-bit Home Assistant OS systems with `aarch64` and `amd64`, uses the release image published by the upstream project, and is maintained alongside the Heliobridge software itself.

## Status of this repository

This repository contains an earlier, independent Home Assistant OS packaging of Simon Eisenmann's Heliobridge software, together with a separate updater app.

**This packaging is no longer the recommended installation path and is not actively maintained.** The bundled app packages and updater are retained here for historical reference only. Do not install them for a new setup; use the upstream app linked above.

The upstream project is maintained at:

- Source code, releases and current documentation: [github.com/longsleep/heliobridge](https://github.com/longsleep/heliobridge)
- HAOS app instructions: [Running as a Home Assistant app](https://github.com/longsleep/heliobridge#running-as-a-home-assistant-app)
- HAOS app documentation: [haos/DOCS.md](https://github.com/longsleep/heliobridge/blob/main/haos/DOCS.md)
- Issues and bug reports: [upstream issue tracker](https://github.com/longsleep/heliobridge/issues)

## Historical contents

The original contents of this repository are kept available for reference:

- `heliobridge/` — earlier HAOS packaging of the Heliobridge application
- `heliobridge-updater/` — separate updater written for that earlier packaging
- `scripts/` and `.github/workflows/` — upstream source synchronization used by the earlier packaging

The older packaging was built for `amd64` only. The upstream app now documents support for `aarch64` and `amd64`.

## Attribution

The Heliobridge software is Simon Eisenmann's work:

[https://github.com/longsleep/heliobridge](https://github.com/longsleep/heliobridge)

This repository only contained an independent HAOS packaging and updater. It is not an official Growatt product and is not the upstream project. Growatt and NEXA are trademarks of their respective owners.
