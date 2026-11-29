# Heliobridge für Home Assistant OS — frühere Verpackung (Archiv)

[English](README.md) · [Deutsch](README.de.md)

> **Die empfohlene Installation und die aktuelle Weiterentwicklung liegen inzwischen beim Originalprojekt.**
> Simon Eisenmann stellt dort jetzt selbst eine Home-Assistant-OS-App bereit. Bitte verwende diese Version anstelle der älteren Apps, die in diesem Repository enthalten sind.

**Aktuelles Projekt und Installationsanleitung:**  
[**longsleep/heliobridge — Running as a Home Assistant app**](https://github.com/longsleep/heliobridge#running-as-a-home-assistant-app)

Die HAOS-App des Originalprojekts unterstützt laut dessen Dokumentation 64-Bit-Home-Assistant-OS-Systeme mit `aarch64` und `amd64`. Sie verwendet das vom Originalprojekt veröffentlichte Release-Image und wird gemeinsam mit der Heliobridge-Software gepflegt.

## Status dieses Repositorys

Dieses Repository enthält eine frühere, unabhängige Home-Assistant-OS-Verpackung der Heliobridge-Software von Simon Eisenmann sowie eine separate Updater-App.

**Diese Verpackung ist nicht mehr der empfohlene Installationsweg und wird nicht aktiv weiterentwickelt.** Die enthaltenen App-Pakete und der Updater bleiben ausschließlich als historische Referenz verfügbar. Für eine neue Installation bitte nicht mehr verwenden, sondern die oben verlinkte App des Originalprojekts installieren.

Das aktuelle Originalprojekt findest du hier:

- Quellcode, Releases und aktuelle Dokumentation: [github.com/longsleep/heliobridge](https://github.com/longsleep/heliobridge)
- Installationsanleitung für die HAOS-App: [Running as a Home Assistant app](https://github.com/longsleep/heliobridge#running-as-a-home-assistant-app)
- Dokumentation der HAOS-App: [haos/DOCS.md](https://github.com/longsleep/heliobridge/blob/main/haos/DOCS.md)
- Fehler melden und Fragen stellen: [Issues beim Originalprojekt](https://github.com/longsleep/heliobridge/issues)

## Historische Inhalte

Die ursprünglichen Inhalte dieses Repositorys bleiben als Referenz erhalten:

- `heliobridge/` — frühere HAOS-Verpackung der Heliobridge-Anwendung
- `heliobridge-updater/` — separater Updater für diese frühere Verpackung
- `scripts/` und `.github/workflows/` — Synchronisierung des Upstream-Quellcodes für die frühere Verpackung

Die frühere Verpackung war ausschließlich für `amd64` gebaut. Die App des Originalprojekts dokumentiert inzwischen Unterstützung für `aarch64` und `amd64`.

## Ursprünglicher Autor und Abgrenzung

Die Heliobridge-Software stammt von Simon Eisenmann:

[https://github.com/longsleep/heliobridge](https://github.com/longsleep/heliobridge)

Dieses Repository enthielt lediglich eine unabhängige HAOS-Verpackung und einen Updater. Es ist weder ein offizielles Growatt-Produkt noch das Originalprojekt. Growatt und NEXA sind Marken ihrer jeweiligen Rechteinhaber.
