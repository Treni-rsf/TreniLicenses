# Treni — Licenses & Attributions

Derivative metro map artwork and transit data republished under the same
share-alike licenses as the originals they're based on.

Treni is an independent app and is not affiliated with, endorsed by, or
sponsored by any metro operator or transit authority.

## License

The artwork in [`Maps/`](Maps) is licensed under **Creative Commons
Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)**. See [`LICENSE`](LICENSE).

The transit data in [`Data/`](Data) is licensed under the **Open Database
License (ODbL) 1.0**. See [`LICENSE-ODbL`](LICENSE-ODbL).

Each map file also carries its own credit, license and modification notice in
its RDF `<metadata>` block, and each data file opens with its credit and
license, so the attribution travels with the work if it is ever separated
from this repository.

## Maps

### Madrid

**File:** [`Maps/Treni_Madrid_Metro.svg`](Maps/Treni_Madrid_Metro.svg)
* Adapted from: "Madrid Metro Map.svg" by Javitomad & contributors —
  https://commons.wikimedia.org/wiki/File:Madrid_Metro_Map.svg
* Original license: CC BY-SA (offered as 4.0 / 3.0 / 2.5 / 2.0 / 1.0, alongside GFDL 1.2+).
  We selected CC BY-SA 4.0 and carry no GFDL obligations. See [`LICENSE`](LICENSE)
* This derivative: CC BY-SA 4.0
* Modifications: redrawn/edited line geometry, station layout, and styling; stripped internal
  station identifiers; relabeled metro lines as L1–L12, LR and ML1–ML3.
* Prior modifications: the Commons file has been revised by contributors since Javitomad
  created it in 2007 — notably a 2022 redraw of most line shapes by Snooze123. The file
  history at the link above names everyone.

### Parla

**File:** [`Maps/Treni_Parla_Tram.svg`](Maps/Treni_Parla_Tram.svg)
* Adapted from: "Madrid Metro Ligero Line4.svg" by Andreuvv —
  https://commons.wikimedia.org/wiki/File:Madrid_Metro_Ligero_Line4.svg
* Original license: CC BY-SA 4.0, the only license offered. See [`LICENSE`](LICENSE)
* This derivative: CC BY-SA 4.0
* Modifications: accessory elements removed and the path lines simplified; relabeled the tram
  line as ML4.
* Prior modifications: none. Andreuvv uploaded and revised the file on 20 October 2022 and is
  its sole author; the file history at the link above confirms no later contributors.

### Milan

**File:** [`Maps/Treni_Milano_Metro.svg`](Maps/Treni_Milano_Metro.svg)
* Adapted from: "Milano - mappa rete metropolitana (schematica).svg" by Arbalete & contributors —
  https://commons.wikimedia.org/wiki/File:Milano_-_mappa_rete_metropolitana_(schematica).svg
* Original license: CC BY-SA 4.0, the only license offered. See [`LICENSE`](LICENSE)
* This derivative: CC BY-SA 4.0
* Modifications: hidden duplicate layer removed; line paths combined and labeled M1–M5; station
  markers grouped under a Stations layer.
* Prior modifications: Arbalete is named as the author, and the file has also been revised by
  Arrow303, Zio27 and Emanuele Lorenzo Corti. The file history at the link above names everyone.

## Data

### Barcelona

**File:** [`Data/Barcelona/Barcelona_transit.json`](Data/Barcelona/Barcelona_transit.json)
* Derived from: OpenStreetMap — © OpenStreetMap contributors, https://www.openstreetmap.org/copyright
* Original license: Open Database License (ODbL) 1.0. See [`LICENSE-ODbL`](LICENSE-ODbL)
* This derivative database: ODbL 1.0
* Data timestamp: 2026-11-14T00:44:48Z
* Modifications: metro and tram stops grouped into stations, interchanges and transfers; some
  stations separated, joined or renamed; our own ids added.
