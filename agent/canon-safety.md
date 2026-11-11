# Canon safety — World of Dias

Dias-specific guardrails for agents. Use with Story Architect’s `references/canon-rules.md` (status values, progressive enrichment, conflict framing).

## Protect existing canon

- Read before you write. Prefer **new files** or **additive enrichment** over rewriting established prose.
- Only fill empty / `unknown` / placeholder metadata unless the human explicitly asks to revise.
- Prefer additive updates to `related` and `themes`.
- On conflict: report it; keep the old record; frame the new idea as `rumor`, `myth`, `unknown`, or `contradicted`—do not silently overwrite.

## Soft limits (do not “solve” casually)

These stay open or constrained unless the human gives a deliberate plan:

| Topic | Rule of thumb |
| --- | --- |
| **Frequency Zero** | Clues and pressure only—do not close or explain it away |
| **Band ferries / subways** | Understanding a band ≠ a ticket there. Keep No-Ferry ethics; no present public ferry. Exceptional visitors are real contact, not proof of transit infrastructure. Do not invent unearned passage solutions; later controlled crossings need a deliberate discovery path |
| **Frederick Lumens–class crossings** | Do not invent easy passage solutions |
| **Distant Companies / Horizon-Nulls / Unraveled** | Do not promote to confirmed taxonomy without a plan |
| **Caliburn haunt signs** | Do not spam new slit variants; thicken carefully |
| **War as default weather** | Prefer wonder, manners, craft, mystery over turning Dias into a war setting |
| **The Unweaving (F500 presence)** | Shared perception is canonical. Nature, motive and reach stay theory or rumor. Never give it dialogue, an army or a fortress. Do not make it the proven cause of the Fracture, explain Frequency Zero or the bleed source with it, or unlock the Horizon-Nulls through it |
| **Reunification of Dias** | The shared dream of every faction. Show progress, setbacks and argument, never final success, without a deliberate plan |
| **Faction scale vs No-Ferry** | Faction communities are large and mostly F432-born. Fracture-era strandings broadly occurred and account for most major-faction ancestry; exact mechanisms, proportions and lineage histories stay disputed. Newcomers crossing from home bands remain rare |
| **F500 as a faction** | F500 has no faction in F432. Do not create an F500 community or treat unknown factions as null-origin |
| **Major and minority factions** | Six communities hold the major banners: Stewards plus five large frequency factions. Readers are a minor unbannered F610 faction. Unknown and future approved minority strandings remain possible; do not turn one into a new major banner without owner approval |
| **Faction wars** | Factions quarrel, with no open wars. All stand against the Unweaving |
| **Home territories** | Check [`../world/f432-faction-distribution-of-dias.md`](../world/f432-faction-distribution-of-dias.md) before placing a faction. A home territory is where a faction sets the tone, not sovereignty. Veloria holds every faction; Long Gate is unowned but shared (Witnesses at the north mouth, Keepers at the south); Westfold is unowned; Averra and Aumere stay unknown |

See also [`stage-readiness.md`](stage-readiness.md) “Do not do next without deliberate plan.”

## Origin metadata (owner direction 2026-11-09)

Every new lore entry carries `origin_frequency` (`F432`, `F200`, `F500`, `F960`, `F120`, `F380`, `F610`, `F840`, `unknown`, `disputed`, `not_applicable`). It records established ancestry, not residence, region or institution. Never infer origin from appearance or ability. The heritage of mixed-origin children is undecided, so use `unknown` or `disputed`. Ground rules: [`../world/frequencies-and-factions-of-dias.md`](../world/frequencies-and-factions-of-dias.md).

## Faction preflight (owner direction 2026-11-09)

Before writing, decide and say in the entry whether it belongs to a faction (by origin or adoption), to no faction, to an unknown faction, or is shared. Never guess a faction or an origin from looks. Never give F500 a faction. Never make an institution a faction's government. Leaders of a home area are members of its faction by adoption, and race never changes. Full checklist: "Faction check for every new entry" in [`../AGENTS.md`](../AGENTS.md).

## Stable human paths

- Do **not** rewrite [`../GUIDED-PATH.md`](../GUIDED-PATH.md) steps 1–5.
- Keep [`../START-HERE.md`](../START-HERE.md) onboarding flow stable; grow lore in category folders.
- New saga journeys: add a reading path, then list in [`../SAGAS.md`](../SAGAS.md)—not the reverse.

## Quality over bulk

Stage leveling (categories ≥100) is **done**. Do not chase counts with stubs.

- Full template sections for the category (e.g. phenomena: Conditions + Cultural Interpretations; rules: who follows / breaks / what happens; symbols: Meaning / Usage / Lore Connection).
- Echo-aware / resonant tech framing—not Earth phones, app stores, or generic AI assistants as lore.
- Exact `name:` matching in `related:` lists so the dashboard graph stays clean.

## Protected external IDs

Files listed in [`dias-map.yaml`](dias-map.yaml) are externally referenced (`DIAS-{UUID}`).

- Never delete or reuse a Dias GUID.
- Never change a GUID’s meaning.
- Update the map in the same change if a mapped path moves.
- Prefer marking superseded canon over deleting mapped Markdown.

Spec: [`DIAS-REFERENCE-MAP.md`](DIAS-REFERENCE-MAP.md). Always-on rule: [`.cursor/rules/dias-reference-map.mdc`](../.cursor/rules/dias-reference-map.mdc).

## Secrets

Author-only staging: [`secrets-pointer.md`](secrets-pointer.md). Use for secret *pressure*, not spoiler bible dumps into public lore.

## When unsure

Ask one minimal, targeted question—or leave status as `unknown` / `rumor` and link existing hubs—rather than inventing a Forced-Final answer.
