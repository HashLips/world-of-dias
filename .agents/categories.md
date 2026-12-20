# Categories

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
