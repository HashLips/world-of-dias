# Classify Dias entries by subject

**Always use the Story Architect skill for every new Dias entry**, from the first canon check through filing. Read and follow the Cursor skill **story-architect** (`SKILL.md` and its `references/`) as required by the [contributor guide](contributor-start.md#non-negotiable-story-architect).

1. **Canon comes first.** Read the relevant entries and check that the proposal neither changes nor contradicts established rules, numbers or history. If it does, stop work on that entry, cite the conflicting sources and ask HashLips to decide before proceeding. Never silently resolve a conflict.
2. Identify what the subject **is** in plain words.
3. Choose the established entry type that fits the subject. **Never default to `artifact`**, even when the last entry was an object.
4. Run the entry through the full Story Architect workflow before filing it. Apply the schema and category template, and verify naming, metadata, links and folder placement.
5. **Rebuild the dashboard at the end of the session.** After filing all entries and updating any links or map pins, run `python3 scripts/build_story_dashboard.py` from the repo root. Check the reported lore and map references. Fix or report any unresolved references before handing off.

If the canon check finds an entry for the same subject, enrich it rather than creating a duplicate. If several subjects deserve independent entries, classify each separately and connect them by exact `related` names.

- A physical object people make, keep or use → `artifact` in `artifacts/`. A sign or motif considered for its meaning → `symbol` in `symbols/`.
- An actual person, people or creature, including fauna → `inhabitant` in `inhabitants/`, with the appropriate `nature`. A plant or growth → `flora` in `flora/`.
- A place → `region` in `regions/`. A world-scale framework or overview → `world` in `world/`.
- An observed occurrence or recurring effect → `phenomenon` in `phenomena/`. An established world law or defined protocol → `rule` in `rules/`. A community, household practice, belief or local custom → `culture` in `cultures/`. Do not turn an unsettled custom into a law.
- An episode or narrative → `story` in `stories/`. A legend told as a cultural tradition → `myth` in `myths/`.
- A creative work or depiction → `artwork` in `artworks/`. Link its actual media in `assets/` when available. The asset is the file, not a second lore entry. Never invent a missing asset.

Rumour describes the truth of a claim, not its folder. Use `status: rumor` for an unconfirmed subject in its proper category. A documented disagreement can be canonical without making either explanation true.

For example, Banner Moths are inhabitants, a brush used to lift one is an artifact, and Mira's encounter is a story. A recurring change in colour would be a phenomenon only if that were the subject being documented.

For other subjects, follow the repository's registered categories and Story Architect. Do not invent a folder to match a convenient label. Before saving, check that the subject, `category`, template and folder agree.

## Voice of the entry

Write every lore entry as if someone inside Dias wrote it. Describe only the world: people, places, practices, objects and events. Keep collaboration notes, session process and out-of-world attributions out of the entry body, frontmatter notes, filenames and folder names. Put process guidance in agent docs, not in a lore file whose only job is to state that guidance.
