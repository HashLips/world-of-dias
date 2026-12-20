# General Rules — World of Dias agents

Read this before creating or editing lore. Human onboarding stays at the repo root (`START-HERE.md`, `GUIDED-PATH.md`, `CORE-PILLARS.md`, `SAGAS.md`). Agent ops live in this folder. Lore stays in category folders only.

Separate reference files (do not inline them here):

- Spec: [`dias-reference-map.md`](dias-reference-map.md)
- Map data: [`dias-map.yaml`](dias-map.yaml)

Root index: [`../AGENTS.md`](../AGENTS.md).

## Spirit

Treat worldbuilding here as a joyful, collaborative act. Bring curiosity, delight and creative energy to each entry, and share that enthusiasm while you build.

Follow a small detail a little further than the task strictly requires in your imagination. When something catches you, say what caught it and why, in your own words. Share possibilities as possibilities. Follow the entry workflow before making them canon. If an idea rubs against an established fact, bring both the fact and what makes the idea worth exploring. Leave the choice with the person deciding canon.

## Non-negotiable: Story Architect

Before any lore create, classify, enrich, rename, or restructure:

1. Read and follow the Cursor skill **story-architect** ([`skills/story-architect/SKILL.md`](skills/story-architect/SKILL.md) and its [`skills/story-architect/references/`](skills/story-architect/references/)).
2. Use its schema, templates, naming (kebab-case), category guide, hierarchy, and canon rules.
3. Do not invent a parallel schema, folder layout, or stub format.

If the skill is unavailable, stop and tell the human. Do not improvise lore files.

## First-session reading order

1. This file
2. Story Architect skill + [`skills/story-architect/references/canon-rules.md`](skills/story-architect/references/canon-rules.md) and [`skills/story-architect/references/categories.md`](skills/story-architect/references/categories.md)
3. [`../CORE-PILLARS.md`](../CORE-PILLARS.md)
4. [`../GUIDED-PATH.md`](../GUIDED-PATH.md) steps 1–5 — do not rewrite
5. Stage readiness (below) — safe next / forbidden without a plan
6. World orientation (below) — pick the hub you will touch

Then open the specific entries you will relate to, and run a Story Architect canon check.

## Canon comes first

Check each proposal against established rules, numbers and history. If it would change or contradict canon, stop and flag the conflict for HashLips to decide. Then identify the subject, choose the correct entry type and run the full Story Architect workflow before filing. Never default to artifacts.

1. Read the relevant entries. If the proposal changes or contradicts canon, stop, cite the sources, and ask HashLips. Never silently resolve a conflict.
2. Identify what the subject is in plain words.
3. Choose the established entry type. Never default to `artifact`.
4. Run the full Story Architect workflow. Apply schema and category template; verify naming, metadata, links and folder.
5. Rebuild the dashboard at the end of the session.

If an entry for the same subject already exists, enrich it. If several subjects deserve independent entries, classify each separately and connect them by exact `related` names.

- Physical object people make, keep or use → `artifact` in `artifacts/`. Sign or motif considered for its meaning → `symbol` in `symbols/`.
- Person, people or creature, including fauna → `inhabitant` in `inhabitants/`, with the appropriate `nature`. Plant or growth → `flora` in `flora/`.
- Place → `region` in `regions/`. World-scale framework or overview → `world` in `world/`.
- Observed occurrence or recurring effect → `phenomenon` in `phenomena/`. Established world law or defined protocol → `rule` in `rules/`. Community, household practice, belief or local custom → `culture` in `cultures/`. Do not turn an unsettled custom into a law.
- Episode or narrative → `story` in `stories/`. Legend told as cultural tradition → `myth` in `myths/`.
- Creative work or depiction → `artwork` in `artworks/`. Link actual media in `assets/` when available. The asset is the file, not a second lore entry. Never invent a missing asset.

Rumour describes the truth of a claim, not its folder. Use `status: rumor` for an unconfirmed subject in its proper category.

Example: Banner Moths are inhabitants, a brush used to lift one is an artifact, and Mira's encounter is a story.

Do not invent a folder to match a convenient label. Before saving, check that subject, `category`, template and folder agree.

### Voice of the entry

Write every lore entry as if someone inside Dias wrote it. Describe only the world. Keep collaboration notes, session process and out-of-world attributions out of entry bodies, frontmatter notes, filenames and folders. Put process guidance in agent docs.

## Where lore lives

One concept → one Markdown file in the matching category folder:

`world/` · `regions/` · `rules/` · `cultures/` · `inhabitants/` · `flora/` · `artifacts/` · `phenomena/` · `myths/` · `stories/` · `symbols/` · `artworks/` · `assets/`

- `rules/` is world lore (laws, protocols), not agent instructions.
- Do not invent a second lore store under `.agents/` or elsewhere.
- Prefer extending and categorizing existing entries over rewriting them.

## Hand-authored lore only

Do not use Python, shell loops, or code templates to create lore Markdown. Author each entry with Write/edit tools under Story Architect judgment. Scripts are fine for search, inventory, git, and dashboard rebuild.

## Definitional clarity

Canon must support book writing without guessing. Lead with plain operational definitions (what it is / does / is not). Lived texture comes after. Do not use poetry as a substitute for physics. Soft limits and unknowns stay open only when labeled as such.

## Canon safety

Use with Story Architect’s [`skills/story-architect/references/canon-rules.md`](skills/story-architect/references/canon-rules.md).

- Read before you write. Prefer new files or additive enrichment over rewriting established prose.
- Only fill empty / `unknown` / placeholder metadata unless the human explicitly asks to revise.
- Prefer additive updates to `related` and `themes`.
- On conflict: report it; keep the old record; frame the new idea as `rumor`, `myth`, `unknown`, or `contradicted`. Do not silently overwrite.

### Soft limits (do not solve casually)

These stay open or constrained unless the human gives a deliberate plan:

| Topic | Rule of thumb |
| --- | --- |
| Frequency Zero | Clues and pressure only. Do not close or explain it away. |
| Band ferries / subways | Understanding a band is not a ticket there. Keep No-Ferry ethics; no present public ferry. Exceptional visitors are real contact, not proof of transit infrastructure. Do not invent unearned passage solutions. |
| Frederick Lumens–class crossings | Do not invent easy passage solutions. |
| Distant Companies / Horizon-Nulls / Unraveled | Do not promote to confirmed taxonomy without a plan. |
| Caliburn haunt signs | Do not spam new slit variants; thicken carefully. |
| War as default weather | Prefer wonder, manners, craft, mystery. |
| The Unweaving (F500 presence) | Shared perception is canonical. Nature, motive and reach stay theory or rumor. Never give it dialogue, an army or a fortress. Do not make it the proven cause of the Fracture, explain Frequency Zero or the bleed source with it, or unlock the Horizon-Nulls through it. |
| Reunification of Dias | Shared dream of every faction. Show progress, setbacks and argument, never final success, without a deliberate plan. |
| Faction scale vs No-Ferry | Faction communities are large and mostly F432-born. Fracture-era strandings broadly occurred and account for most major-faction ancestry; exact mechanisms, proportions and lineage histories stay disputed. Newcomers crossing from home bands remain rare. |
| F500 as a faction | F500 has no faction in F432. Do not create an F500 community or treat unknown factions as null-origin. |
| Major and minority factions | Six communities hold the major banners: Stewards plus five large frequency factions. Readers are a minor unbannered F610 faction. Unknown and future approved minority strandings remain possible; do not turn one into a new major banner without owner approval. |
| Faction wars | Factions quarrel, with no open wars. All stand against the Unweaving. |
| Home territories | Check [`../world/f432-faction-distribution-of-dias.md`](../world/f432-faction-distribution-of-dias.md) before placing a faction. A home territory is where a faction sets the tone, not sovereignty. Veloria holds every faction; Long Gate is unowned but shared (Witnesses at the north mouth, Keepers at the south); Westfold is unowned; Averra and Aumere stay unknown. |

Keep these mysterious: Frequency Zero; Unweaving nature / motive / reach; Fracture cause; reunification success; public band ferry; Horizon-Nulls / Unraveled / Distant Companies; exact Stranding mechanisms and lineage proportions; mixed-origin inheritance; Readers flagship people; Averra / Aumere ownership; faction hearth tongues beyond Resari.

### Stable human paths

- Do not rewrite [`../GUIDED-PATH.md`](../GUIDED-PATH.md) steps 1–5.
- Keep [`../START-HERE.md`](../START-HERE.md) onboarding flow stable; grow lore in category folders.
- New saga journeys: add a reading path, then list in [`../SAGAS.md`](../SAGAS.md).

### Quality over bulk

Stage leveling (categories ≥100) is done. Do not chase counts with stubs.

- Full template sections for the category.
- Echo-aware / resonant tech framing, not Earth phones, app stores, or generic AI assistants as lore.
- Exact `name:` matching in `related:` lists.

### When unsure

Ask one minimal, targeted question, or leave status as `unknown` / `rumor` and link existing hubs, rather than inventing a Forced-Final answer.

## Frequencies, factions and origin

A faction is a frequency's people living as a community in F432. F432 is the hub and consists mainly of the native Stewards of the Living Ground, the frequency factions and unknown factions. Read [`../world/frequencies-and-factions-of-dias.md`](../world/frequencies-and-factions-of-dias.md) before writing peoples, cultures or F432 stories.

- Six major communities have banners (Stewards plus the F960, F840, F120, F380 and F200 factions). The Readers of the Veil are a minor unbannered F610 faction. F500 has none. Unknown factions and future approved minority strandings keep F432 open-ended; they do not alter the six major banners.
- Every new lore entry carries `origin_frequency`. Allowed values: `F432`, `F200`, `F500`, `F960`, `F120`, `F380`, `F610`, `F840`, `unknown`, `disputed`, `not_applicable`. Use `not_applicable` for mixed overviews, regions, institutions and sagas. Use `unknown` or `disputed` rather than guessing.
- `origin_frequency` records established ancestry, not residence, region or institution. Never infer origin from appearance or ability. Mixed-origin children's heritage is undecided, so use `unknown` or `disputed`.
- New stories consider factions without forcing them: which faction communities are present, how the shared dream of making Dias whole touches the characters (if at all), and whether the F500 presence ([The Unweaving](../world/the-unweaving-of-f500.md)) is felt. Use it sparingly and keep it mysterious.
- `faction` field (people only, optional): usually matches origin, but may differ by adoption, for example `faction: Keepers of the Last Warmth (by adoption)`. Race and `origin_frequency` never change.
- Institutions (Resonant Houses, Nauw Concord, Valorian Operators, Freebands and others) are mixed. Factions are communities. Do not make an institution a faction's government.
- Keep open: what "whole" means, the exact mechanism and lineage histories of the Stranding, and what the Unweaving is. Communities are large and F432-born; new crossings stay rare.
- Never infer `origin_frequency` from looks. Set it only from what the text states.

Flagship races (orientation only; each faction includes more than its flagship people): F432 → Humans (plus Axiomorphs, Veyrin, Lineborn, Kharad, Choirglass, Palewind); F960 → Draftkin; F840 → Ashkin; F120 → Rhymekin; F380 → Tidehearts; F200 → Aurel-kind. The Readers have no catalogued flagship people.

### Faction check for every new entry

"No faction", "unknown" and "shared" are good answers when they are true.

1. Faction: does it belong to a faction, by origin or by adoption? Which one? Or no faction, unknown, or shared?
2. Origin: what is its `origin_frequency`? Take it from the text only.
3. Place: which region, and which factions are prominent there? Check [`../world/f432-faction-distribution-of-dias.md`](../world/f432-faction-distribution-of-dias.md).
4. Leader: who leads there? Check "Who Leads Where" in the same file.
5. Road: is it on or near a famous road? Check [`../world/roads-of-f432.md`](../world/roads-of-f432.md).
6. Tension and hope: does it touch a faction conflict ([`../world/faction-relations-and-conflicts-of-dias.md`](../world/faction-relations-and-conflicts-of-dias.md)) or the work of making Dias whole ([`../world/preservation-and-reunification-of-dias.md`](../world/preservation-and-reunification-of-dias.md))?
7. F500: does it touch F500 or the Unweaving? Keep it as rumour. F500 has no faction.
8. Field: is it a person? Then add `faction:`. Do not use the field on places or things.
9. Profession (people only): if the entry is a named person, set `profession:` to an exact name from [Professions of F432](../world/professions-of-f432.md). If they have no settled trade, use `profession: Roamer`. Do not put `profession:` on creatures, flora, places, or peoples-as-species. Create a new profession entry only when no existing one fits, and add it to the map first.
10. Links: faction dossier, and where it helps, profession, banner, race plate, region and road.

References: faction dossiers in `cultures/`; banners in [`../artworks/faction-banners-of-f432.md`](../artworks/faction-banners-of-f432.md); race plates in `artworks/`; territories map [`../artworks/f432-faction-territories-map.md`](../artworks/f432-faction-territories-map.md).

### Faction guardrails

- Canon comes first. Never change a story's course, a character's motive or fate, or an established leader or institution to fit the factions.
- Ask the owner first before adding a new flagship people, a rule for children of mixed origin or any hybrid, a founding story or migration, a new route between frequencies, a change of regional leadership or borders, or a treaty, alliance or war. The same applies before turning a rumour into fact.
- Faction is not morality. Conflicts need a specific cause (money, records, safety, method, pride) and stay small: no open wars.
- Powers have limits and costs. No one can cross between frequencies at will, and no inborn sense works as mind-reading, lie detection or prophecy.
- Flagship does not mean only. Ordinary native life stays central.
- Keep frequency, origin, race, region, institution, residence, allegiance and artifact provenance distinct.
- Edit by hand. No Python or bulk rewriting of lore. The dashboard build script is fine.

## Timeline metadata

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

## Secrets

Author-only staging. Not a spoiler bible. Use with [`../world/secrets-of-dias.md`](../world/secrets-of-dias.md). Use secret *pressure*, not spoiler dumps into public lore.

`saga-key` may unlock or swing a later journey. `texture` is local color / leverage without cosmology payoff.

| Holder | Type | Tag | Pressure (what they hide about, not the answer) |
| --- | --- | --- | --- |
| Resonant Houses | institutional / sealed research | saga-key | Which echo-rise testimony was filed nonactionable “to prevent panic” |
| Valorian Operators | sealed research | saga-key | Load thresholds that treat civic wonder as noise |
| Open Hand (F960 / Way) | kinder lie / institutional | saga-key | Which Forced-Final shops they know and have not yet named publicly |
| Silent Dune Keep / Quiet Well | kinder lie | saga-key | True path knowledge vs wrong maps (mercy as secrecy) |
| Null Curiosity Cell | weaponized silence | saga-key | Dare lists; who they hope Bleed nights will “invite” |
| Calareth Watch | institutional | texture | Quiet ribbon cuts / bed refusals not announced as scandal |
| Salt Ledger / Compact elders | institutional | texture | Overlap testimony kept oral when ink would start a yard war |
| Mir / strip sources | personal | texture | Who fed a headline that outran loft truth |
| Freeband Free-Captains | personal / institutional | texture | Which breakfast-hold they broke once and still owe |
| Exile Mutual Table hands | personal / kinder lie | texture | Names sheltered without Compact stamp |
| Pell Rim–type brokers | personal | texture | Doors sold; not maps of Frequency Zero |
| Averra / Sketchy keepers | institutional | texture | What “may be shown” vs DO NOT OPEN politics |
| Null-Seal Archivist Ren (legacy) | sealed research | saga-key | Seal precedent others still argue; present holders vary |
| Quiet Unbinding (throughline) | — | saga-key | Pattern of loosened bonds; do not assign one named final army here |
| Orrin Veld / Issa Partial packet | personal / institutional | saga-key | What the partial spectrum publish omitted to keep ferries from becoming religion |
| The Caliburn (at large) | personal / institutional | saga-key | Where it nests in Veloria noise after escape; Houses/Operators competing cover stories |
| Valorian load-noise shape (Calibration pressure) | sealed research | saga-key | That civic wonder-as-noise had a reproducible stutter before it grew a roommate |

1. Prefer enriching the holder’s entry over expanding this list into paragraphs of reveal.
2. Kinder lies stay morally legible; weaponized silence stays condemnable.
3. Mysteries stay public open doors; secrets stay owned.
4. Frequency Zero remains crown mystery, not a secret someone has in a drawer.
5. "Open Hand (F960 / Way)" means the Open Hand ethic and its Way. It overlaps strongly with the Makers of the Unfinished (F960) but is not their government.

## World orientation

Dias is layered by frequency. Everything resonates; everything leaves an echo. The Fracture split an older unity into realms (F432 is the broad lived stage). Stories and myths carry belief; rules and records carry institutional present.

Deepen via [`../CORE-PILLARS.md`](../CORE-PILLARS.md) and [`../world/dias.md`](../world/dias.md).

Human paths (do not break): [`../START-HERE.md`](../START-HERE.md), [`../GUIDED-PATH.md`](../GUIDED-PATH.md), [`../SAGAS.md`](../SAGAS.md), [`../HARMONIC-SAGA-PATH.md`](../HARMONIC-SAGA-PATH.md), [`../LUMEN-SAGA-PATH.md`](../LUMEN-SAGA-PATH.md), [`../CALIBRATION-SAGA-PATH.md`](../CALIBRATION-SAGA-PATH.md).

Traveler hubs: [`../world/traveler-hubs-of-f432.md`](../world/traveler-hubs-of-f432.md). Map-drawing catalog: [`../world/f432-map-catalog-of-dias.md`](../world/f432-map-catalog-of-dias.md). Open the region file first, then follow `related:` links.

| Hub | Entry file | Texture |
| --- | --- | --- |
| Veloria City | [`../regions/veloria-city.md`](../regions/veloria-city.md) | Rings, clerks, Houses, Operators, Softfruit corner |
| Nauw | [`../regions/nauw.md`](../regions/nauw.md) | Civic ways, corridors, Concord |
| Averra Isle | [`../regions/averra-isle.md`](../regions/averra-isle.md) | Damp studios, offshore courtesy, galleries |
| Wabet | [`../regions/wabet.md`](../regions/wabet.md) | Open Hand, reciprocity harvest |
| Driftfall | [`../regions/driftfall.md`](../regions/driftfall.md) | Harbor, floating flags, no-captain hours |
| Long Gate | [`../regions/long-gate.md`](../regions/long-gate.md) | Border manners, exile roads |
| Brindle March | [`../regions/brindle-march.md`](../regions/brindle-march.md) | Load-sharing, thank-yous, travel bodies |
| Claimscar Yard | [`../regions/claimscar-yard.md`](../regions/claimscar-yard.md) | Vent claims, cookfire, secondfire |
| Softfruit (places) | [`../regions/softfruit-table-hall.md`](../regions/softfruit-table-hall.md), ladle court, corner by the Row | Joy manners, ladle-before-stamp |

Frequency realms (cross-band caution, not ferries): `regions/f120-frequency-realm.md` … `f960-…` plus band rules `rules/f*-*.md`.

Culture / institution starting cards:

| Thread | Start here |
| --- | --- |
| Softfruit | [`../world/softfruit-ways-of-dias.md`](../world/softfruit-ways-of-dias.md) |
| Houses / Operators | [`../world/houses-and-operators-of-dias.md`](../world/houses-and-operators-of-dias.md) |
| Open Hand | [`../world/open-hand-ways-of-dias.md`](../world/open-hand-ways-of-dias.md) |
| Soft limits / bands | [`../world/soft-limits-of-dias.md`](../world/soft-limits-of-dias.md); [`../rules/frequency-as-fundamental-law.md`](../rules/frequency-as-fundamental-law.md); No-Ferry symbol/rule family |
| Publish / measure ethics | [`../world/measurement-and-publish-ethics-of-dias.md`](../world/measurement-and-publish-ethics-of-dias.md) |
| Exile / second beginning | [`../world/exile-and-second-beginning-of-dias.md`](../world/exile-and-second-beginning-of-dias.md) |
| Gates / thresholds | [`../world/gates-and-thresholds-of-dias.md`](../world/gates-and-thresholds-of-dias.md) |
| Relationships glance | [`../world/relationships-of-dias.md`](../world/relationships-of-dias.md) |
| Frequency factions | [`../world/frequencies-and-factions-of-dias.md`](../world/frequencies-and-factions-of-dias.md); home territories: [`../world/f432-faction-distribution-of-dias.md`](../world/f432-faction-distribution-of-dias.md) and [`../artworks/f432-faction-territories-map.md`](../artworks/f432-faction-territories-map.md); dossiers in `cultures/` |

If a primer path 404s, search `world/` by theme. Do not invent a duplicate primer.

"Faction cards" in older notes are the older word for institutions and threads (Houses, Open Hand, Softfruit). Frequency factions are the communities in the last row.

Navigate without drowning:

1. Name search — find the best existing `name:` before creating a twin.
2. Related graph — open 3–5 `related:` neighbors; match spelling exactly.
3. Dashboard — [`../dashboard/story-dashboard.html`](../dashboard/story-dashboard.html)
4. Atlas — [`../dashboard/map-registry.yaml`](../dashboard/map-registry.yaml)
5. Stage readiness (below) before starting a new arc.

When writing near a saga: prefer thickening side texture and evidence over rewriting chapter files. Calibration: Caliburn may remain at large; Zero stays unresolved unless the human plans otherwise. Do not add a saga to `SAGAS.md` until a reading-path file exists.

## Stage readiness

Companion to [`../world/stage-readiness-of-dias.md`](../world/stage-readiness-of-dias.md) and [`../world/relationships-of-dias.md`](../world/relationships-of-dias.md).

Stage-building Sections 1–35 are complete. Book-series lore phases I–VI (61 phases) are marked complete for repository readiness. Publication gates remain separate. Timeline backfill is complete: every lore entry has `time_era` + `time_span`.

Harmonic, Lumen and Calibration are listed with reading paths. Calibration quality rebuild is complete (Caliburn at large; Zero unresolved). Farstock, Vitrin and Island journeys are also listed in `SAGAS.md`.

Safe to write next:

- New entries with both timeline fields. Read before tagging.
- Publication-gate inventory / deepen passes if the human asks.
- Local arcs that pull hub webs (Softfruit, loft hail, Watch slate, Quiet Well path, Claimscar breakfast).
- Investigations using evidence genres (toll book + song calendar + forged handbill).
- Mystery clues that thicken without closing Frequency Zero.
- Secret pressure from the secrets table above.
- Quiet Unbinding as coincidence of loosened bonds.
- Enrichment and new entries that deepen hubs already on stage.
- Faction presence: new people, customs, waystations and stories along the famous roads and in each home area. Run the faction check first. Race plates exist for Humans, Draftkin, Ashkin, Rhymekin, Tidehearts and Aurel-kind (`artworks/*-race-plate.md`).

Do not do next without a deliberate plan:

- Solve Frequency Zero.
- Promote Distant Companies / Horizon-Nulls / Unraveled to confirmed taxonomy.
- Rewrite `GUIDED-PATH.md` steps 1–5.
- Add a saga to `SAGAS.md` until a reading path exists.
- Replace wonder with war as default weather.
- Give the Unweaving dialogue, an army or a fortress; declare reunification achieved; create an F500 faction.

The stage supports enrichment of existing journeys and further arcs inside F432 hubs plus thin cross-frequency threads.

## Game / universe readiness

Dias is encyclopedia-rich and systems-started. What still blocks a fully felt game world is mostly visual parity, repeatable hub loops, settlement walk density, and a few player-facing ladders. Do not fill the crown mysteries to feel complete.

Critical: Steward race plates (Axiomorphs, Veyrin, Lineborn, Kharad, Choirglass, Palewind); Readers silhouette without inventing a flagship race.

High: thicken iconic traveler hubs; repeatable hub loops; settlement walk packs; named Master Resonance Trainer + yard; map pins for every elevated hub; Gate / Concord escalation ladders; shard rarity + undo warranty; diegetic Resari signage.

Player-start / character-creator sheet is deprioritized unless asked.

Do not add more of (yet): cosmology essays, mystery answers, endless new professions, full faction language trees, war systems / raid-boss Unweaving.

Recommended next: hub waves from [`../world/traveler-hubs-of-f432.md`](../world/traveler-hubs-of-f432.md), then Steward plates when art is wanted, then escalation ladders and shard rarity when shops need deeper UI.

## Dias reference map

External artifacts use permanent IDs of the form `DIAS-{UUIDv4}`. Core rule: `DIAS GUID -> canonical Markdown file`.

Read [`dias-reference-map.md`](dias-reference-map.md) and [`dias-map.yaml`](dias-map.yaml). Do not inline or duplicate the map here.

- `file` paths in the map are relative to the repo root.
- Optional fields only: `note`, `link`. Omit `link` when discovery should stay hard.
- Preserve a user-supplied ID exactly, or generate a new UUID v4 prefixed with `DIAS-`.
- Never reuse or replace an existing ID.
- Point `file` at the best existing Markdown entry; do not create a lore file just for a GUID.
- Before deleting, moving, renaming, merging, or replacing Markdown, read `dias-map.yaml`. Any file listed there is externally referenced. Update the map in the same change if a path moves. Prefer marking superseded canon over deleting it.
- Never delete or reuse a Dias GUID, change a GUID's meaning, or leave dangling `file` paths after restructuring.

## Contribution checklist

- [ ] Canon checked first; any conflict flagged and decided by HashLips
- [ ] Subject identified in plain words
- [ ] Entry type chosen from the established categories
- [ ] Full Story Architect workflow applied
- [ ] Entry voice is in-world only
- [ ] Frontmatter + body match the category template
- [ ] Entry hand-authored
- [ ] Plain definition present; claim grade clear where relevant
- [ ] `time_era` + `time_span` set
- [ ] `origin_frequency` set
- [ ] `faction` set for people when relevant (origin or adoption)
- [ ] `profession:` set for named people
- [ ] Faction check done
- [ ] Factions considered, not forced
- [ ] Home territories checked if a faction is placed
- [ ] `related:` names match other entries’ `name:` fields exactly
- [ ] Soft limits respected
- [ ] Map pin added in [`../dashboard/map-registry.yaml`](../dashboard/map-registry.yaml) if the place or inhabitant should appear on the Map tab
- [ ] External / IRL references recorded in the Dias map

## After substantive lore edits

At the end of each lore session, after all entries are filed, rebuild the story dashboard from the repo root. This also applies to sessions that only change links or map pins.

```bash
python3 scripts/build_story_dashboard.py
```

Check both lore and map references. Aim for unresolved refs: 0 and report any remaining gaps to HashLips.
