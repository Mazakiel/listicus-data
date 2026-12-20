# listicus-data

Public data of [Listicus](https://listicus.eu), a Warhammer 40,000 list builder: a byte-for-byte copy of the files
served by the app, published by its sync script (`npm run export-data`, one `cdn-<date>` tag per release). Do not edit
by hand.

| Path | Content |
|---|---|
| `factions.json` | Factions (id, name, number of datasheets, source update date). |
| `catalogs/<faction>.json` | Datasheets (profiles, weapons, keywords, point costs), wargear options, names and costs of abilities, detachments, enhancements and stratagems. **Rule texts are not included** (empty fields, `locked: true`), except Core rules. |
| `targets.json` | Target profiles for the damage simulation. |
| `rules/<faction>.json` | Simulation rules encoded by hand (what each rule changes in an attack roll), with short notes in the author's own words. `hash` fingerprints the source text used when encoding; it does not contain it. |
| `assets/` | Faction symbols (SVG) and icons. |
| `manifest.json` | Format version and fingerprint (SHA-1, base64url, 16 characters) of each file. |

The app loads these files through the jsDelivr CDN at a pinned tag
(`https://cdn.jsdelivr.net/gh/Mazakiel/listicus-data@<tag>/<path>`), checks each file against the fingerprint announced by
its server, and falls back to its server otherwise.

## Licenses

- Data files and documentation: MIT (see `LICENSE`).
- `assets/factions`: icons from [Certseeds/wh40k-icon](https://github.com/Certseeds/wh40k-icon), CC BY-NC-SA 4.0
  (see `assets/factions/LICENSE.md`). Non-commercial use only; derivatives must keep that license.
- Warhammer 40,000, its factions, names and symbols are the property of Games Workshop Limited. This is an unofficial
  fan project, not affiliated with or endorsed by Games Workshop. Point costs are those of the official public documents.
- Game data comes from the [Wahapedia](https://wahapedia.ru/wh40k11ed/the-rules/data-export/) data export (powered by
  Wahapedia). Only structured data (profiles, costs, identifiers) is republished here.
