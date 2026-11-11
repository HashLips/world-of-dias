# Life origin backfill — phased checklist

Agent-only execution record for `origin_frequency` on flora, animals, creatures and peoples. This is metadata work, not a new lore store.

## Rule

`origin_frequency` records established native or ancestral frequency. It does not record habitat, encounter location, faction, visual resemblance or resonance effect.

Allowed values: `F432`, `F200`, `F500`, `F960`, `F120`, `F380`, `F610`, `F840`, `unknown`, `disputed`, `not_applicable`.

- Read every entry before assigning a value.
- Use a known frequency only when the entry establishes ancestry.
- Use `unknown` when origin matters but evidence does not decide it.
- Use `disputed` only when sources actively disagree.
- Use `not_applicable` for constructs, mixed institutions and concepts without biological provenance.
- Never infer F500 ancestry from F500 habitat, null imagery or an Unraveled association.
- Hand-edit lore files one at a time. Scripts may report coverage but may not write lore.

## Status — 2026-11-11 (L.1–L.3 complete)

- `flora/`: **186** entries; **all tagged** (including four new faction-support plants).
- `inhabitants/`: **430** entries; **all tagged** (including four new faction-support animals).
- `nature: creature` / `nature: animal`: all carry origin values.
- Unknown values remain intentional findings, not placeholders to overwrite from location.

### Value snapshot (after enrichment)

| Corpus | F432 | F200 | F120 | F380 | F610 | F840 | F960 | unknown | disputed | not_applicable |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Flora | ~92 | ~7 | ~6 | ~7 | ~6 | ~5 | ~7 | ~54 | 0 | ~2 |
| Inhabitants | ~234 | ~14 | ~13 | ~14 | ~14 | ~13 | ~15 | ~94 | ~2 | ~17 |

Exact counts shift as new life is added; rebuild the dashboard after batches.

## Completed phases

### L.1 — Ordinary indexed flora

Ordinary F432 kitchen, road, orchard and habitat plants tagged `F432` where body text establishes local ecology. Omen, rumor, myth and anti-flora kept `unknown`. Festival constructs use `not_applicable`.

### L.2 — Flora outside / edge cases

Poetic Aelwyn vase flora treated as canopy growth (`F432`). Null/anti and unresolved omen flora kept `unknown`.

### L.3 — Remaining inhabitants

Named persons defaulted to stated ancestry only. Mixed institutions (`Valorian Operators`, Distant Companies) use `not_applicable`. Echoforms, Unraveled, Watching Absence and similar stay `unknown`. Veil Scribes / Window Shelf Timers / related F610 presence use `F610`. Maker-Hand Sol uses `F960`.

### Enrichment pass (same day)

Added faction-texture life without inventing new major banners or ferries:

| Entry | Kind | Origin | Supports |
| --- | --- | --- | --- |
| Afterline Ledger-Moss | flora | F120 | Witnesses |
| Unnamed Room Panefern | flora | F610 | Readers |
| Lattice Court Sunwort | flora | F200 | Seekers |
| Hostward Guest-Mint | flora | F432 | Stewards |
| Brindle Copy-Ravens | animal | F432 | Witnesses |
| Claimscar Seam-Foxes | animal | F960 | Makers |
| Hearthvale Banked-Hares | animal | F840 | Keepers |
| Lowvoice Consent-Finches | animal | F380 | Weavers |

## Remaining quality work (not blockers)

### L.4 — Atlas quality gate

- Rebuild dashboard after each enrichment batch.
- Spot-check that no value was copied mechanically from `region`.
- Confirm enums remain valid.
- Optional: add an Origin column to `Flora of Dias` master index when useful.
- Optional: re-read any `unknown` ordinary plants if later prose establishes native F432 ecology (do not bulk-promote).

## Completion condition

Every life entry has been manually reviewed. A completed review may still end in `unknown`, `disputed` or `not_applicable`. Atlas certainty must not exceed canon certainty.
