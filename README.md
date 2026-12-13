# HeBeRack Konfigurator

Web-Konfigurator für HeBeRack, ein werkzeugfreies 19"-Racksystem zum 3D-Drucken.

**Online:** https://leximaker.github.io/heberack-konfigurator/

Rack aus Modulen zusammenklicken, Teileliste mit Verbinder-Klipps, Filamentfarben, 3D-Ansicht und Export als Bambu-Studio-3MF für den gewählten Drucker. Die Seite besteht aus zwei statischen Dateien: `index.html` (Oberfläche, Frontansichten, Druckerprofile) und `meshes.bin` (3D-Daten, werden nach dem Anzeigen nachgeladen). Lokal geöffnet per Doppelklick fehlen 3D-Ansicht und Export; dann über einen kleinen Webserver öffnen, z. B. `python3 -m http.server`.

Diese Datei wird automatisch aus dem (privaten) HeBeRack-Projekt erzeugt; Änderungen bitte dort, nicht hier.

## Hinweise

- Die eingebetteten Druckerprofile stammen aus Bambu Studio (https://github.com/bambulab/BambuStudio, AGPL-3.0).
- Bambu Lab, Mac mini und Neutrik sind Marken ihrer Inhaber; HeBeRack ist kein offizielles Produkt dieser Firmen.
