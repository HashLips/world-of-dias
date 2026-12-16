# Contributor start — agents

**Read this before creating or editing lore in World of Dias.**

Human onboarding stays at repo-root [`START-HERE.md`](../START-HERE.md). This file is the agent entry for contribution.

**Every session, read and follow [The spirit of building Dias](spirit.md).** Bring curiosity and delight to the work, and share what excites you as you build the world together.

## Non-negotiable: Story Architect

Before any lore create, classify, enrich, rename, or restructure:

1. **Read and follow** the Cursor skill **story-architect** (`SKILL.md` and its `references/`).
2. Use its schema, templates, naming (kebab-case), category guide, hierarchy, and canon rules.
3. Do **not** invent a parallel schema, folder layout, or “quick stub” format outside that skill.

If the skill is unavailable in the session, stop and tell the human—do not improvise lore files.

Companion Dias rules (this repo):

| File | Role |
| --- | --- |
| [`canon-safety.md`](canon-safety.md) | Soft limits, conflict framing, what not to solve |
| [`world-orientation.md`](world-orientation.md) | Hubs, primers, where to start reading before writing |
| [`stage-readiness.md`](stage-readiness.md) | What is safe to write next on stage |
| [`plan.md`](plan.md) | Active book-series canon plan (Volumes I–VI phases) |
| [`timeline-metadata.md`](timeline-metadata.md) | Required `time_era` / `time_span` for every lore entry (dashboard Timeline) |
| [`timeline-backfill-plan.md`](timeline-backfill-plan.md) | Active backfill of timeline fields across all existing entries |
| [`../AGENTS.md`](../AGENTS.md) | Thin root index for all agent materials |

## First-session reading order (short)

1. This file + [`canon-safety.md`](canon-safety.md)
2. Story Architect skill + `references/canon-rules.md` and `references/categories.md`
3. [`../CORE-PILLARS.md`](../CORE-PILLARS.md) — what new lore should serve
4. [`../GUIDED-PATH.md`](../GUIDED-PATH.md) steps 1–5 — **do not rewrite**
5. [`stage-readiness.md`](stage-readiness.md) — safe next / forbidden without a plan
6. [`world-orientation.md`](world-orientation.md) — pick the hub you will touch

Then open the specific entries you will relate to, and run a Story Architect canon check.

## Where lore lives

**[Canon comes first](entry-classification.md).** Check each proposal against established rules, numbers and history. If it would change or contradict canon, stop and flag the conflict for HashLips to decide. Then identify the subject, choose the correct entry type and run the full Story Architect workflow before filing. Never default to artifacts.

One concept → one Markdown file in the matching category folder:

`world/` · `regions/` · `rules/` · `cultures/` · `inhabitants/` · `flora/` · `artifacts/` · `phenomena/` · `myths/` · `stories/` · `symbols/` · `artworks/` · `assets/`

- `rules/` is **world lore** (laws, protocols)—not agent instructions.
- Do not invent a second lore store under `agent/` or elsewhere.
- Prefer extending and categorizing existing entries over rewriting them.
- **[Voice of the entry](entry-classification.md#voice-of-the-entry):** write each lore file as if someone inside Dias wrote it. Describe only the world. Keep collaboration notes and out-of-world attributions out of entry bodies, notes, filenames and folders.

## Hand-authored lore only

**Do not use Python, shell loops, or code templates to create lore Markdown.** Author each entry with Write/edit tools under Story Architect judgment. Scripts are fine for search, inventory, git, and dashboard rebuild—not for bulk-writing `world/`, `rules/`, `phenomena/`, or other category lore. See [`plan.md`](plan.md) “Hand-authored lore only.”

## Definitional clarity

Canon must support book writing without guessing. Lead with **plain operational definitions** (what it is / does / isn’t). Lived Softfruit texture comes after. Do not use poetry as a substitute for physics. Soft limits and unknowns stay open only when labeled as such—not as beautiful fog. See [`plan.md`](plan.md) “Definitional clarity.”

## Contribution checklist

- [ ] Canon checked first against existing rules, numbers and history; any conflict flagged and decided by HashLips before proceeding
- [ ] Subject identified in plain words
- [ ] Entry type chosen from the established categories
- [ ] Full Story Architect workflow applied before filing
- [ ] Entry voice is in-world only ([Voice of the entry](entry-classification.md#voice-of-the-entry))
- [ ] Frontmatter + body match the category template
- [ ] Entry hand-authored (no Python/shell bulk generation of lore files)
- [ ] Plain definition present (not poetry-as-physics); claim grade clear where relevant
- [ ] `time_era` + `time_span` set ([`timeline-metadata.md`](timeline-metadata.md); canon: [`../world/timeline-metadata-of-dias.md`](../world/timeline-metadata-of-dias.md))
- [ ] `origin_frequency` set (`F432`, `F200`, `F500`, `F960`, `F120`, `F380`, `F610`, `F840`, `unknown`, `disputed`, `not_applicable`). See [`../world/frequencies-and-factions-of-dias.md`](../world/frequencies-and-factions-of-dias.md)
- [ ] `faction` (people only, optional): usually matches origin, but may differ by adoption, as in `faction: Keepers of the Last Warmth (by adoption)`. Race and `origin_frequency` never change. See Joining a faction in [`../world/frequencies-and-factions-of-dias.md`](../world/frequencies-and-factions-of-dias.md)
- [ ] **Profession (people only):** if adding or enriching a named person, set `profession:` from [`../world/professions-of-f432.md`](../world/professions-of-f432.md) (exact name). Ask: what do they do for bread, duty, or wandering? Use `Roamer` when they have no settled trade. Do not invent a profession tag without a map entry; add the profession file first if a new livelihood is needed. Never put `profession:` on animals, plants, places, or species plates.
- [ ] **Faction check done** (full list in [`../AGENTS.md`](../AGENTS.md)): faction by origin or adoption, or no faction / unknown / shared; `origin_frequency`; the region's prominent factions ([`../world/f432-faction-distribution-of-dias.md`](../world/f432-faction-distribution-of-dias.md)); who leads there; nearby road ([`../world/roads-of-f432.md`](../world/roads-of-f432.md)); any faction conflict or reunification work; F500 kept as rumour, with no faction; links to the dossier, banner, race plate, region, road, and profession where they help
- [ ] Factions considered, not forced: which F432 faction communities are present, whether the shared dream of making Dias whole touches the piece, and whether the F500 presence (the Unweaving) is felt. Use it sparingly
- [ ] If a faction is placed somewhere, its home territories checked in [`../world/f432-faction-distribution-of-dias.md`](../world/f432-faction-distribution-of-dias.md) (map: [`../artworks/f432-faction-territories-map.md`](../artworks/f432-faction-territories-map.md))
- [ ] `related:` names match other entries’ `name:` fields exactly (dashboard links by exact name)
- [ ] Soft limits respected ([`canon-safety.md`](canon-safety.md))
- [ ] If a place/inhabitant should appear on the Map tab: pin in [`../dashboard/map-registry.yaml`](../dashboard/map-registry.yaml), then `python3 scripts/build_story_dashboard.py`
- [ ] External / IRL references: [`DIAS-REFERENCE-MAP.md`](DIAS-REFERENCE-MAP.md) + [`dias-map.yaml`](dias-map.yaml)

## After substantive lore edits

**Final step of the [entry workflow](entry-classification.md):** at the end of each lore session, after all entries are filed, rebuild the story dashboard from the repo root. This also applies to sessions that only change links or map pins.

```bash
python3 scripts/build_story_dashboard.py
```

Check both lore and map references. Aim for **unresolved refs: 0** and report any remaining gaps to HashLips.
