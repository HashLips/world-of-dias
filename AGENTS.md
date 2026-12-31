# Agent Guidance — World of Dias

Thin root entry for agents and authoring tools.

**Human orientation** stays at the repo root (`START-HERE.md`, `GUIDED-PATH.md`, `CORE-PILLARS.md`, `SAGAS.md`, and related paths).  
**Agent-only ops** live under [`.agents/`](.agents/).  
**Always-on agent rules** live in [`.agents/general-rules.md`](.agents/general-rules.md).

Lore stays in category folders. Do not invent a second lore store.

## Before you contribute (required)

Any agent that creates or edits lore must:

1. Read [`.agents/general-rules.md`](.agents/general-rules.md).
2. **Always use the Story Architect skill** — read [`.agents/skills/story-architect/SKILL.md`](.agents/skills/story-architect/SKILL.md) and its [`.agents/skills/story-architect/references/`](.agents/skills/story-architect/references/) (schema, templates, naming, categories, canon rules) before writing files. Do not invent a parallel format or stub schema.
3. Follow [`.agents/canon-safety.md`](.agents/canon-safety.md) (soft limits, conflict framing, GUID protection).
4. Orient with [`.agents/general-rules.md`](.agents/general-rules.md), then check [`.agents/general-rules.md`](.agents/general-rules.md) for what is safe to write next.
5. [Canon comes first](.agents/categories.md). Check rules, numbers and history; stop and flag conflicts for HashLips to decide. Then identify the subject, choose the correct entry type and run the full Story Architect workflow before filing. Never default to artifacts.

Always-on reminder: [`.agents/general-rules.md`](.agents/general-rules.md).

## Layers (opt-in only)

Layers are optional. Consult [`.agents/layers.md`](.agents/layers.md) only when the user explicitly asks to **use the layers**. Then create at least one entry per layer, from the biggest layer down to the most granular, and still follow canon, Story Architect, and category rules.

Without that request, create entries freely as usual. Layers do not limit normal entry creation.

## Editor souls

Editor souls live under [`.agents/editors/`](.agents/editors/). Each soul is `soul.md` in its folder. Creative editors create and contribute within specialty and may add anything in the categories defined in [`.agents/categories.md`](.agents/categories.md). The World Director holds the brief. The Canon Guardian reviews shared proposals.

| Editor | Soul | Specialty |
| --- | --- | --- |
| World Director | [`.agents/editors/world-director/soul.md`](.agents/editors/world-director/soul.md) | Creative brief, coherence, connective lore |
| Canon Guardian | [`.agents/editors/canon-guardian/soul.md`](.agents/editors/canon-guardian/soul.md) | Continuity review of shared proposals |
| Mystery Architect | [`.agents/editors/mystery-architect/soul.md`](.agents/editors/mystery-architect/soul.md) | Mysteries, rumors, clues, secrets |
| Institutional Architect | [`.agents/editors/institutional-architect/soul.md`](.agents/editors/institutional-architect/soul.md) | Institutions, civic systems, trade, law |
| Chronicler | [`.agents/editors/chronicler/soul.md`](.agents/editors/chronicler/soul.md) | People and local stories |
| Metaphysician | [`.agents/editors/metaphysician/soul.md`](.agents/editors/metaphysician/soul.md) | Frequency, echo, extraordinary effects |
| Scholar | [`.agents/editors/scholar/soul.md`](.agents/editors/scholar/soul.md) | Knowledge, measurement, practical process |
| Artisan | [`.agents/editors/artisan/soul.md`](.agents/editors/artisan/soul.md) | Craft, objects, making |
| Anthropologist | [`.agents/editors/anthropologist/soul.md`](.agents/editors/anthropologist/soul.md) | Cultures, customs, social life |
| Naturalist | [`.agents/editors/naturalist/soul.md`](.agents/editors/naturalist/soul.md) | Flora, fauna, ecology |
| Cartographer | [`.agents/editors/cartographer/soul.md`](.agents/editors/cartographer/soul.md) | Places, roads, maps |
| Historian | [`.agents/editors/historian/soul.md`](.agents/editors/historian/soul.md) | History, records, timelines |
| Mariner | [`.agents/editors/mariner/soul.md`](.agents/editors/mariner/soul.md) | Seas, currents, marine life, ports, sea routes |
| Cosmologist | [`.agents/editors/cosmologist/soul.md`](.agents/editors/cosmologist/soul.md) | Sky lore, stars, seasons, celestial belief |
| Delver | [`.agents/editors/delver/soul.md`](.agents/editors/delver/soul.md) | Ruins, caves, underground places, what lies beneath |
| Generalist | [`.agents/editors/generalist/soul.md`](.agents/editors/generalist/soul.md) | Fallback across all categories when no specialist fits |

## Frequencies, factions and origin (required, owner direction 2026-11-09)

- **A faction is a frequency's people living as a community in F432.** F432 is the hub and consists mainly of the native Stewards of the Living Ground, the frequency factions and unknown factions. Read [`world/frequencies-and-factions-of-dias.md`](world/frequencies-and-factions-of-dias.md) before writing peoples, cultures or F432 stories.
- **Count clearly:** six major communities have banners (Stewards plus the F960, F840, F120, F380 and F200 factions). The Readers of the Veil are a minor unbannered F610 faction. F500 has none. Unknown factions and future approved minority strandings keep F432 open-ended; they do not alter the six major banners.
- **Every new lore entry carries `origin_frequency`.** Allowed values: `F432`, `F200`, `F500`, `F960`, `F120`, `F380`, `F610`, `F840`, `unknown`, `disputed`, `not_applicable`. Use `not_applicable` for mixed overviews, regions, institutions and sagas. Use `unknown` or `disputed` rather than guessing.
- **New stories consider factions without forcing them:** which faction communities are present in the scene, how the shared dream of making Dias whole touches the characters (if at all), and whether the F500 presence ([`The Unweaving`](world/the-unweaving-of-f500.md)) is felt. Use it sparingly and keep it mysterious.
- **`faction` field (people only, optional):** usually matches origin, but may differ **by adoption**, for example `faction: Keepers of the Last Warmth (by adoption)`. Race and `origin_frequency` never change. See Joining a faction in the frequencies entry.
- Institutions (Resonant Houses, Nauw Concord, Valorian Operators, Freebands and others) are **mixed**, and factions are **communities**. Do not make an institution a faction's government.
- **Home territories:** check [`world/f432-faction-distribution-of-dias.md`](world/f432-faction-distribution-of-dias.md) and the [territories map](artworks/f432-faction-territories-map.md) before placing a faction. Veloria holds every faction; Long Gate is unowned but shared (Witnesses at the north mouth, Keepers at the south); Westfold is unowned; Averra and Aumere are unknown.
- **Keep these open:** what "whole" means (restore the Prime or make a new whole), the exact mechanism and lineage histories of the Stranding, and what the Unweaving is. Fracture-era strandings broadly occurred and account for most major-faction ancestry; later additions and individual family histories remain uncertain. The Unweaving is felt, not seen: no villain speeches, armies or fortresses. Communities are large and F432-born; new crossings stay rare.
- **Never infer `origin_frequency` from looks.** Set it only from what the text states.

## Faction check for every new entry (required, owner direction 2026-11-09)

Dias has factions everywhere in F432. Before you write any new entry, answer these questions. "No faction", "unknown" and "shared" are good answers when they are true.

1. **Faction:** does it belong to a faction, by origin or by adoption? Which one? Or is it no faction, unknown, or shared?
2. **Origin:** what is its `origin_frequency`? Take it from the text only. Use `not_applicable` for regions, roads, overviews and institutions.
3. **Place:** which region is it in, and which factions are prominent there? Check [`world/f432-faction-distribution-of-dias.md`](world/f432-faction-distribution-of-dias.md).
4. **Leader:** who leads there? Check "Who Leads Where" in the same file.
5. **Road:** is it on or near a famous road? Check [`world/roads-of-f432.md`](world/roads-of-f432.md).
6. **Tension and hope:** does it touch a faction conflict ([`world/faction-relations-and-conflicts-of-dias.md`](world/faction-relations-and-conflicts-of-dias.md)) or the work of making Dias whole ([`world/preservation-and-reunification-of-dias.md`](world/preservation-and-reunification-of-dias.md))?
7. **F500:** does it touch F500 or the Unweaving? Keep it as rumour. F500 has no faction.
8. **Field:** is it a person? Then add `faction:` (for example `faction: Makers of the Unfinished` or `faction: Weavers of the Hearttide (by adoption)`). Do not use the field on places or things.
9. **Profession (people only):** if the entry is a named person (`nature: person` or clear individual), ask **what do they do?** Set `profession:` to an exact name from [Professions of F432](world/professions-of-f432.md). If they truly have no trade (wanderer, child without a path yet, mystery figure), use `profession: Roamer` or omit only when the text forbids assigning work. Do **not** put `profession:` on creatures, flora, places, or peoples-as-species. Link the profession entry in `related:` when useful. Create a new profession entry only when no existing one fits and the livelihood is real in F432—then add it to the map first.
10. **Links:** link the faction dossier, and where it helps, the profession entry, the faction's banner, the race plate, the region and the road.

**References:** faction dossiers in `cultures/` (for example [`cultures/keepers-of-the-last-warmth.md`](cultures/keepers-of-the-last-warmth.md)); banners in [`artworks/faction-banners-of-f432.md`](artworks/faction-banners-of-f432.md); race plates in `artworks/` ([Humans](artworks/humans-race-plate.md), [Draftkin](artworks/draftkin-race-plate.md), [Ashkin](artworks/ashkin-race-plate.md), [Rhymekin](artworks/rhymekin-race-plate.md), [Tidehearts](artworks/tidehearts-race-plate.md), [Aurel-kind](artworks/aurel-kind-race-plate.md)); roads in [`world/roads-of-f432.md`](world/roads-of-f432.md); the [territories map](artworks/f432-faction-territories-map.md).

**Faction guardrails (kept from the retired faction plan, 2026-11-09):**

- **Canon comes first.** Never change a story's course, a character's motive or fate, or an established leader or institution to fit the factions. If something contradicts canon, stop and ask the owner.
- **Ask the owner first** before you add a new flagship people (for example for the Readers of the Veil or any "not yet catalogued" lineage), a rule for children of mixed origin or any hybrid, a founding story or migration, a new route between frequencies, a change of regional leadership or borders, or a treaty, alliance or war. The same applies before turning a rumour into fact.
- **Faction is not morality.** No faction is all good or all bad. Conflicts need a specific cause (money, records, safety, method, pride) and stay small: no open wars.
- **Powers have limits and costs.** No one can cross between frequencies at will, and no inborn sense works as mind-reading, lie detection or prophecy.
- **Flagship does not mean only.** Each faction includes more than its flagship people. The Stewards are seven native peoples, and ordinary native life stays central.
- **Edit by hand.** No Python or bulk rewriting of lore. The dashboard build script is fine.

## Human docs agents should also read

| File | Role |
| --- | --- |
| [`START-HERE.md`](START-HERE.md) | Fast entry |
| [`README.md`](README.md) | Repo purpose and sharing notice |
| [`CORE-PILLARS.md`](CORE-PILLARS.md) | World identity pillars and exemplars |
| [`GUIDED-PATH.md`](GUIDED-PATH.md) | Stable reading path through canon |
| [`SAGAS.md`](SAGAS.md) | Saga index |
| [`HARMONIC-SAGA-PATH.md`](HARMONIC-SAGA-PATH.md) | Main narrative journey |
| [`LUMEN-SAGA-PATH.md`](LUMEN-SAGA-PATH.md) | Second narrative journey |
| [`CALIBRATION-SAGA-PATH.md`](CALIBRATION-SAGA-PATH.md) | Third narrative journey (spectrum / Caliburn) |
| [`FARSTOCK-SAGA-PATH.md`](FARSTOCK-SAGA-PATH.md) | Fourth narrative journey (Farstock / Sorel road) |
| [`VITRIN-SAGA-PATH.md`](VITRIN-SAGA-PATH.md) | Fifth narrative journey (Vitrin / lent strip) |
| [`ISLAND-SAGA-PATH.md`](ISLAND-SAGA-PATH.md) | Sixth narrative journey (Island / Saltjaw–Wabet letter) |

## Agent-only materials

| File | Role |
| --- | --- |
| [`.agents/general-rules.md`](.agents/general-rules.md) | **First stop** for contributing agents; Story Architect gate, orientation, stage readiness, timeline fields, secrets, and checklist |
| [`.agents/editors/`](.agents/editors/) | Editor souls (`soul.md` in each folder); see Editor souls above |
| [`.agents/canon-safety.md`](.agents/canon-safety.md) | Soft limits, canon-safe enrichment, GUID protection |
| [`.agents/categories.md`](.agents/categories.md) | Canon first, category choice, voice of the entry |
| [`.agents/layers.md`](.agents/layers.md) | Opt-in only: seven layers, used when the user asks to use the layers |
| [`.agents/dias-reference-map.md`](.agents/dias-reference-map.md) | External GUID bridge (IRL / Arweave / social / physical) |
| [`.agents/dias-map.yaml`](.agents/dias-map.yaml) | Permanent `DIAS-{UUID}` → Markdown index |
| [`.agents/skills/story-architect/`](.agents/skills/story-architect/) | Story Architect skill ([`.agents/skills/story-architect/SKILL.md`](.agents/skills/story-architect/SKILL.md) and [`.agents/skills/story-architect/references/`](.agents/skills/story-architect/references/)) |
| [`world/resari-common-tongue-of-f432.md`](world/resari-common-tongue-of-f432.md) | **Resari** — F432 common tongue (no in-world English) |
| [`symbols/resari-script-glyphs.md`](symbols/resari-script-glyphs.md) | Resari script plate + transliteration |
| [`world/traveler-hubs-of-f432.md`](world/traveler-hubs-of-f432.md) | Index of main traveler hubs (purpose + region links) |
| [`world/f432-map-catalog-of-dias.md`](world/f432-map-catalog-of-dias.md) | Map-drawing catalog: regions, factions, hub coordinates |
| [`dashboard/map-registry.yaml`](dashboard/map-registry.yaml) | 2D atlas pin/land positions for the Map tab |

## Lore folders

Canon entries live in: `world/`, `regions/`, `rules/`, `cultures/`, `inhabitants/`, `flora/`, `artifacts/`, `phenomena/`, `myths/`, `stories/`, `symbols/`, `artworks/`, `assets/`.

Note: `rules/` is **world lore** (laws, protocols). Agent instructions are **not** stored there. `flora/` holds plant species and growth entries; [`world/flora-of-dias.md`](world/flora-of-dias.md) is the index.

## External references

When capturing something outside this repo (artwork, letter, Arweave, social post, NFC, Easter egg, and so on):

1. Read [`.agents/dias-reference-map.md`](.agents/dias-reference-map.md).
2. Add or update an entry in [`.agents/dias-map.yaml`](.agents/dias-map.yaml).
3. Point `file` at an existing canonical Markdown entry when possible (paths are relative to the **repo root**).
4. Treat mapped Markdown files as protected during moves, renames, and cleanup.

Core rule: **DIAS GUID → Markdown file**. The map is a bridge, not a lore database.

## How to grow the world

Follow [`.agents/general-rules.md`](.agents/general-rules.md) and Story Architect first. Then:

1. Prefer extending and categorizing existing entries over rewriting them.
2. Use [`CORE-PILLARS.md`](CORE-PILLARS.md) when deciding what new lore should serve.
3. Keep [`GUIDED-PATH.md`](GUIDED-PATH.md) steps 1–5 stable; add saga journeys via [`SAGAS.md`](SAGAS.md).
4. Create a Dias ID only when something must be independently referenceable outside normal Markdown lore.
5. When adding a place or inhabitant that should appear on the atlas Map tab, add an `x`/`y` pin (0–100) in [`dashboard/map-registry.yaml`](dashboard/map-registry.yaml).
6. At the end of each lore session, after filing all entries, run `python3 scripts/build_story_dashboard.py` from the repo root and check for unresolved lore and map references.
