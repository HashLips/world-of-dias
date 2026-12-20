# Timeline metadata

Companion to [`../world/timeline-metadata-of-dias.md`](../world/timeline-metadata-of-dias.md). Every lore Markdown entry in category folders must include:

```yaml
time_era: <value>
time_span: <value>
```

No exceptions for “timeless” concepts. Use `present` + `ongoing` or `unknown` honestly. Do not add `time_start` / `time_end` unless the schema is extended on purpose.

`time_era` (oldest → newest): `prime`, `fracture`, `settling`, `formative`, `present`, `near`, `unknown`.

`time_span`: `point` (one event), `ongoing` (still true), `recurring` (cyclic / seasonal).

Defaults: flora, animals, peoples, cultures, settlements, ordinary tech → `present` + `ongoing`. Festivals and civic seasons → `present` + `recurring`. Founding myths / early institutions → `formative` + `point` (or `ongoing` if still practiced). Fracture events → `fracture` + `point`. Prime Age cosmology / origin relics → `prime` + `point`. Recent observational pressure → `near` + `ongoing` or `recurring`.

Place by what the entry is about, not every era it brushes. Read the entry before tagging. Do not use Python or scripts to assign times. Do not invent numbered Fracture years or Earth-style centuries. Do not use timeline fields to solve Frequency Zero.

The dashboard Timeline tab reads these fields. Rebuild after timeline tags: `python3 scripts/build_story_dashboard.py`.
