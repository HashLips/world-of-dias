# World of Dias — Faction Retrofit Constitution

**Status:** Mandatory editorial and audit instructions for an AI or human implementing `01-FACTION-PLAN.md`.  
**Retired companions (2026-11-09, owner direction t97u):** `01-FACTION-PLAN.md` and `03-FACTION-RETROFIT-REPORT-TEMPLATE.md` were removed when the faction work was finished. Where this document names them, read the live canon instead: [`../world/frequencies-and-factions-of-dias.md`](../world/frequencies-and-factions-of-dias.md) for the rules, and the faction check and guardrails in [`../AGENTS.md`](../AGENTS.md) for authoring. No new retrofit report is kept.  
**Purpose:** Protect existing Dias canon while making frequency origins, flagship races, population patterns and relevant faction context consistent and easy to understand.

## Article I — Supremacy of established canon

1. The repository's existing **canonical** laws, geography, chronology, character arcs, institutions, story outcomes and mysteries take precedence over **unapproved** proposals in the faction plan.
2. A plan's suggestion is **not** evidence that an event, species, population, settlement, power or treaty already exists.
3. Preserve the Prime, Fracture, resonance, echo principles, exceptional crossings, Frequency Zero mystery and graded claims (law / theory / observation / rumor).
4. **Never change the course of a story** to satisfy a faction framework. Do not replace a character's motivation, conflict cause, fate, relationship, dialogue, journey or historical event without explicit user approval.
5. If a canon contradiction appears, **stop the affected edit**, document the conflict, show the existing passages, propose the smallest alternatives and **ask the user**. Continue only on independent, safe files.

## Article II — Definitions that must remain distinct

- **Frequency:** a distinct plane of reality; not a political party, kingdom or map region.
- **Origin frequency:** a verified ancestral/native frequency for an entity or kind; may be unknown or disputed.
- **Frequency faction:** colloquial label for inhabitants identified with a common frequency origin. This does not prove shared government, loyalty, ideology or continuous contact with that plane.
- **Race:** a kind of inhabitant; one flagship race per featured frequency for **reader orientation only**; many other races may inhabit the same frequency.
- **Region:** geography within a frequency; Nauw, Wabet and Sorel are all within F432.
- **Organization/House/order:** institution that can include individuals from different origins when permitted by canon.
- **Residence, birthplace, species origin, allegiance and artifact provenance** are distinct facts. Do not conflate them.

## Article III — Featured identities and open universe

Six featured, bannered F432 identities: **F432 (native), F960, F840, F120, F380, F200**. These are **not** the only known frequencies or communities. **F610's Readers of the Veil are a known minor, unbannered faction. F500 has no faction.** Unknown factions and future approved minority strandings remain possible. Further frequencies, peoples, fauna, flora and cultural identities may be added later with normal canon approval.

**Flagship race registry:** F432 → Humans; F960 → Draftkin; F840 → Ashkin; F120 → Rhymekin; F380 → Tidehearts; F200 → Aurel-kind. The Readers have no catalogued flagship people. Preserve other established F432 major races: Axiomorphs, Veyrin, Lineborn, Kharad, Choirglass and Palewind Swarms. No forced reassignment of native race origins.

F500 must remain mysterious and threatening in reputation, with Unraveled accounts contested; do not turn rumor into a verified ambassador, settlement or empire. F200 may be luminous and revered, but neither light nor null determines every individual's morality.

## Article IV — Manual, complete and accountable review

1. **Every Markdown entry in the repository MUST be opened and read individually**, including root docs, rules, world, regions, cultures, peoples, characters, creatures, flora/fauna, artifacts, organizations, histories, sagas, stories, agent instructions and indices.
2. **Do not use Python to automate the task.** No Python-driven file edits, mass regex substitutions, codemods, automated batch rewriting, automatic metadata insertion or mass generative rewriting. Read-only search/listing for navigation is acceptable; edits are deliberate, file-by-file and reviewed in context.
3. Maintain a **persistent audit manifest**: path, type, date/revision, reviewed-by, relevant facts, decision (`no-change`, `metadata`, `minor-prose`, `cross-link`, `blocked-approval`), justification, affected references, approval status and diff/commit reference.
4. **Reading is mandatory; editing is conditional.** A file may pass with **no change**. Do not inflate lore with repetitive faction exposition.
5. Resume after interruption from the manifest; never declare 100% completion while files remain unread or unresolved.
6. Do not modify images, maps, timelines or source code as collateral. Flag visual mismatches separately and request approval.

## Article V — Per-entry constitutional checklist

For **each** file, answer and record the following before editing:

- [ ] Have I read the **entire** entry and its frontmatter, not just a search snippet?
- [ ] What is its canonical status, era, category, region and existing source of truth?
- [ ] Is frequency origin **relevant** to understanding this entry, or is the entry legitimately neutral?
- [ ] Does it name a person, race, animal, plant, artifact or place whose origin frequency is **established**?
- [ ] If yes, is `origin_frequency` accurate, with the same meaning as the agreed metadata schema? If not known, is uncertainty preserved rather than guessed?
- [ ] Is the subject a single-origin entity? **Do not assign a single origin to mixed sagas, regions, organizations or groups** merely because they appear in F432.
- [ ] If the subject is an ordinary F432-native flower, animal or inhabitant, can a metadata tag suffice without redundant prose?
- [ ] If a person is identified, is their race supported? **Do not assume all protagonists are human** merely because a saga is set in F432.
- [ ] If a **named person** is identified, what do they **do**? Is `profession:` set to an exact name from [`../world/professions-of-f432.md`](../world/professions-of-f432.md)? If they have no settled trade, is `profession: Roamer` appropriate, or should a **new** profession entry be added to the map first? Do not put `profession:` on creatures, flora, places or species plates.
- [ ] Does the setting remain geographically correct (Wabet west; Nauw north-east; Sorel south/south-east; Veloria in north-west Nauw)?
- [ ] Does a foreign-origin inhabitant's presence have a credible route, family history or community context **where relevant**, without implying routine inter-frequency travel?
- [ ] Does the entry confuse an origin faction with a House, guild, council, citizenship or government? Clarify only as necessary.
- [ ] Does the entry involve political influence, conflict, trade, alliance, prejudice or hospitality? If so, is its explanation grounded in existing events, interests and institutions rather than invented faction animosity?
- [ ] Does it introduce an ability, reproductive claim, hybrid, creature migration or artifact provenance? Is this supported by existing physics, species lore and timeline?
- [ ] Does the proposed change preserve existing dialogue, chronology, location, outcome, emotional purpose and mystery?
- [ ] Could the change accidentally imply an F500 embassy, a common F200 migration route, an F840 takeover of Wabet, or an F960 takeover of Sorel?
- [ ] Does it respect canonical leaders and jurisdictions of Resonant Houses, Ring Council, Operators and regional institutions?
- [ ] Is this the **smallest possible** change? Could a metadata field, one sentence or cross-link achieve the goal?
- [ ] If a conflict, retcon, uncertainty or substantive change remains, have I **stopped and asked the user** before editing?
- [ ] Have I checked references, links, frontmatter syntax and consistency after editing?
- [ ] Have I logged the review decision, including **no-change** and blocked outcomes?

## Article VI — Origin metadata rules

1. Preferred field: **`origin_frequency`**. Confirm frontmatter conventions before rollout. Approved canonical values: `F432`, `F200`, `F500`, `F960`, `F120`, `F380`, `F610`, `F840`, `unknown`, `disputed`, `not_applicable` (future designations require approval).
2. Add to a **single-origin person, people/race, species, creature, flora/fauna or artifact** only when provenance is established and the field has a consistent definition for that entry type.
3. Do not conflate a creature species' ancestral origin with the realm where a particular creature was born; don't conflate artifact materials with manufacture or discovery.
4. Do not force `origin_frequency: F432` on a story simply because it occurs in F432; use existing setting metadata. Do not assign one origin to an organization with mixed membership.
5. `unknown` and `disputed` are valid and preferable to unsupported certainty; omit or use `not_applicable` where provenance is meaningless under the approved schema.
6. Do not infer origin from appearance, ability, name, political opinion, costume, race stereotype or regional density.
7. **Origin inheritance for mixed-frequency descendants is undecided** until explicitly approved. Do not make a universal rule or retroactively reclassify characters.
8. Existing frontmatter fields and links must be preserved; add only approved fields and values.

## Article VII — Geography and population safeguards

1. F432 is the common home; its **native inhabitants and native ecosystems remain ordinary and central**. They need no forced faction speech or banner.
2. Veloria is a mixed contact city, but **not** a portal hub. Foreign-origin populations are not automatically the majority.
3. Nauw remains civic/trading, Wabet remains sparsely populated/stewardship-focused, and Sorel remains exile/remaking-focused. Proposed cultural concentrations **do not override local governance**.
4. A character may live or travel outside their community's densest area. Regional concentration is **likelihood, not a movement restriction**.
5. No new population counts, land claims, district borders, demographic percentages, colonies, historic migrations or conquest stories without evidence and approval.
6. Roads connecting Nauw, Wabet and Sorel are **within F432**, not between frequencies.

## Article VIII — Politics, conflict and institutional continuity

1. Preserve the Resonant Houses and **High Resonant Vailor Quentin**; Veloria's Ring Council and **Ring Regent Oriven Tal**; Valorian Operators' technical stewardship; Nauw Concord; Wabet's Keepers, Silent Dune Keep and Calareth Watch; Sorel's Freebands and Exile Mutual Table; Open Hand and Ember Keepers, plus all other established bodies.
2. A House or guild is **not identical to a frequency faction**. Cross-origin membership may be proposed, but do not assert it as fact without checking eligibility and existing character histories.
3. Conflict must be caused by specific actions, interests, resources, laws, misunderstandings or prior events. Do not make all F960 and F840 people enemies or all F200 and F432 people allies.
4. Keep joy, ordinary work, friendships, hospitality and personal agency. Frequency identity is not a moral alignment system.
5. Existing story conflicts remain intact. New origin context may clarify a conflict **only if it doesn't change its actual cause or consequences**.

## Article IX — Powers, travel, reproduction and mystery

- Frequency shapes physical possibility; abilities have constraints and costs. No arbitrary spell lists or unlimited cross-frequency powers.
- Inter-frequency travel is exceptional, uncertain and narratively consequential. A long-standing F432 diaspora must have an **approved, plausible** founding and continuity explanation, not implied daily crossings.
- Do not assume universal sexual/reproductive compatibility between unlike races. Adoption, mixed families, biology and resonant emergence must be distinguished.
- Never manufacture new hybrids or classify children without approved inheritance law.
- Do not resolve Frequency Zero, the Fracture's cause, F500 inhabitants, null motives or other intentionally open mysteries merely to complete faction documentation.
- Preserve the distinction between confirmed law, observed event, theory and rumor in all additions.

## Article X — Approval triggers: stop and ask

**Mandatory user approval before any change that:**

1. Alters a saga's plot, outcome, chronology, character motivation, relationship or dialogue.
2. Reassigns a known race/person/species to a different origin frequency.
3. Creates a new flagship race, hybrid rule, reproductive mechanism or inherited-frequency law.
4. Establishes a new foreign settlement, founding event, migration scale, route or repeatable cross-frequency communication method.
5. Changes a region's borders, population majority, control, named leadership or established authority.
6. Makes a proposed faction conflict, alliance, treaty, secret government or historical war into canon.
7. Converts a mystery, disputed testimony or rumor into established fact.
8. Changes the existing status or behavior of Resonant Houses, Operators, Ring Council, Freebands, Keepers or any indexed institution.
9. Conflicts with a canonical source or requires deleting/replacing existing prose beyond a small clarification.
10. Is uncertain enough that the editor cannot demonstrate the change preserves meaning.

**Approval request format:** File/path and exact passage; current canon and supporting links; why the proposal conflicts; Option A (leave unchanged), Option B (minimal clarification), Option C (substantive retcon, with consequences); editor recommendation; **wait for explicit approval**. Silence is not approval.

## Article XI — Required workflow and reporting

For each file: **READ → VERIFY SOURCE → CLASSIFY → CHECKLIST → (ASK IF TRIGGERED) → MINIMAL EDIT OR NO-CHANGE → RECHECK → LOG**.

For each review batch, report:

```markdown
## Faction retrofit batch report
- Base commit:
- Files individually read:
- Files unchanged (with rationale):
- Metadata-only updates:
- Minimal prose/link updates:
- Blocked items awaiting user approval:
- Canon conflicts discovered:
- Geographic/political/travel checks:
- Remaining unreviewed files:
- Changes to sagas' plots/outcomes: NONE (or list approved exceptions)
```

Do not hide unresolved items. Do not silently invent canonical details to avoid a question. Do not call the project complete until **every entry** has a logged read/review and all approved changes have been validated.

## Article XII — Reader-facing quality gate

From `README.md` / `START-HERE.md`, a new reader must be able to find: the Prime and Fracture; frequency primer; F432 shared-home explanation; six featured origin identities and **one flagship race each** (with unapproved slots visibly pending); the seven existing F432 major races; region map and contact densities; the difference between origin and institutions; existing politics and Houses; a recommended first saga. Readers must understand that **not everything has a faction-related explanation**. F432-native life, neutral objects, flowers, ordinary creatures and everyday stories are welcome without political framing.

## Final constitutional principle

> **The World of Dias already exists. Our task is to reveal the origin-and-faction structure beneath its stories, not to rewrite those stories to prove the structure exists.**


## Article XIII — Mandatory per-entry impact report and approval gates

1. A permanent `FACTION-RETROFIT-REPORT.md` MUST be created before editing. Every file in the frozen Markdown inventory MUST receive exactly one current review record. Never omit entries simply because no edit is needed.
2. The AI MUST update the report **immediately after reviewing each entry**. If an edit is applied, update that same record with the actual diff and validation outcome. Keep a chronological change log for revisions to already-reviewed entries.
3. The mandatory impact levels are:
   - **No Change:** reviewed; entry already fits; no edit.
   - **Small:** metadata-only adjustment (for example `origin_frequency`), without changing meaning.
   - **Medium:** brief prose clarification identifying frequency origin, cultural context or an existing relationship; no altered events or canon.
   - **Large:** multiple sentences or paragraphs changed or added, even if intended to preserve canon. MUST be presented for user review before applying.
   - **Extreme:** ANY change to established canon, chronology, character identity, origin, major relationship, geography, frequency rules, institutional authority or plot outcome. MUST be approved explicitly before applying, even if the change is one word or one line.
4. Classify by **highest impact**, not merely line count. A small diff can be Extreme. A lengthy formatting-only diff still requires explanation and must not be disguised as a Small metadata update. If unsure, escalate.
5. Each report row MUST contain the path, review date or batch, impact level, workflow status, actual added/deleted lines (or clearly marked estimate), what changed, why, whether canon was affected, approval reference when required, and validation result. Use `0/0` for No Change.
6. For Large or Extreme proposed changes, mark **BLOCKED — AWAITING APPROVAL**; explain the issue, quote or summarize the proposed adjustment, and do not edit the source until approved. Rejection means leave the entry unchanged and record the decision. Never imply silence is approval.
7. The report MUST provide a roll-up: total inventory, reviewed, unreviewed, No Change, Small, Medium, Large, Extreme, pending approvals, applied edits and validated edits. These totals MUST reconcile.
8. Preserve the original narrative. Prefer **No Change**, then **Small**, then **Medium**. Large is exceptional; Extreme should be rare and never automatic. Do not manufacture frequency relevance to justify an edit.
9. No Python or automated bulk rewriting of entries. Human-readable inventory and diff validation are permitted only as non-mutating checks, subject to the project's tooling restrictions. All source edits must be individually reviewed.
10. A batch is not complete until all its entry rows are updated, pending approvals are clearly separated from applied changes, and the changed entries have been checked against their original versions.

See `03-FACTION-RETROFIT-REPORT-TEMPLATE.md` for the required report format.

## Article XIV — The archive is the asset; minimum intervention is mandatory

The author describes an extensive archive of more than half a million words and possibly thousands of entries; **verify the counts rather than treating estimates as audited facts**. This work exists to clarify the reader's understanding of F432's frequency-origin communities. It is **not permission to reconstruct the universe**. Protect the established Prime/Fracture account, chronology, maps, dialogue, character motives, saga outcomes, existing races and institutions. A file reviewed and left untouched is a successful result.

**Binding presumption:** No Change first; then origin metadata if warranted; then a single relevant clarification only when needed; then an explicitly approved substantial proposal. Do not add factions to every scene, artifact, flower or animal. Do not recast local politics as inter-frequency war. Do not invent new motives for old characters. A one-line retcon is **Extreme**, regardless of line count.

## Article XV — Six featured identities, not six exclusive populations

The six featured frequency identities are **F432, F960, F840, F120, F380 and F200**. F500, F610 and other possible frequencies remain open to appearances without being among the six principal reader-facing communities. **Frequency = plane of existence.** **Faction = a social/cultural/political identity associated with origin, if one exists.** **Race = people/kind.** **Organization = an institution with its own membership and goals.** These must never be conflated.

One flagship race per featured frequency is an **editorial orientation**, not a declaration that the realm has one species. Humans are the proposed F432 flagship while the other established F432 major peoples remain fully canonical. Draftkin (F960) and Aurel-kind (F200) have supported origins. F840, F120 and F380 flagship races require an audit and approval. Abilities, magic-like phenomena and ecology require explicit limitations; never invent universal powers or effortless travel.

F432 is the **primary shared setting**, not a verified inter-frequency marketplace or ferry terminal. People trade chiefly **within F432**. Rare contact is not regular passage. The origin, sustainability and purpose of every proposed settled diaspora must be grounded in canon or author-approved founding histories. No general hub mechanism may be assumed. Do not present unapproved settlement, demographic, diplomatic or conflict proposals as established facts.

## Article XVI — Strict entry-level classification and permanent reporting

For **every** Markdown file in the frozen inventory, read it in full and create/update one current row in `FACTION-RETROFIT-REPORT.md` **immediately after review**, even if unchanged. Record: path, batch, status, impact classification, actual lines added/deleted, concise reason, evidence/source links, canon impact, approval ID if needed, and validation result. Never mark a file read based only on filename, search excerpt or automated scan.

- **No Change:** zero content changes; fully compatible with approved framework.
- **Small:** metadata-only (`origin_frequency` or similarly approved field); no narrative change.
- **Medium:** minimal factual sentence/phrase that improves necessary reader understanding; no plot, identity, political or historical alteration.
- **Large:** multiple sentences/paragraphs or substantial structural change even if intended to be canon-neutral; **propose and obtain approval before applying**.
- **Extreme:** **any** change to established canon, identity, origin, relationships, timeline, political jurisdiction, geography, causality or saga outcome; **stop and obtain explicit approval before applying**, even for a single word.

If classification is ambiguous, choose the more restrictive class. Report **proposed** separately from **applied**. Do not hide changes in metadata: `origin_frequency` can itself be an Extreme change when it contradicts established ancestry.

An entry set in F432 is not proof that its characters or artifacts **originated** in F432. Use F432 as the default *setting* only. Assign `origin_frequency: F432` where native origin is supported; otherwise mark unresolved without inventing facts. Avoid repeating F432-native origin in prose unless the distinction matters.

## Article XVII — Founding-history and politics approval gates

Before an AI adds foreign communities to a region, it must establish: evidence of arrival; exceptional-crossing mechanism compatible with existing travel rules; reason for remaining; plausible population continuity; home area and scale; relation to F432 law; and what local trade actually means. Distinguish migration history from current faction goals. The author must approve new founding facts. Never turn a culture into a foreign government by implication. Existing Houses, Ring Council, Operators, Concord, Wabet stewardship and Sorel Freebands keep their jurisdictions unless the author explicitly authorizes a retcon.

Any new conflict or alliance requires named parties, motive, material stakes, location, historical support, and a label identifying it as confirmed, approved expansion, or proposal. Also document neutral and cooperative relationships. Do not assign universal moral alignment to a frequency or turn an individual disagreement into collective hostility.

## Article XVIII — Permanent authoring rules for future entries

After the foundational reference is approved, add these requirements to the repository's permanent authoring/agent rules (not only this temporary retrofit constitution):

1. Before writing, consult the foundational cosmology, approved six-frequency reference, region and institution entries, chronology and relevant character history.
2. For new inhabitants, species, creatures, fauna, flora and artifacts, record `origin_frequency` **when known and relevant**. Distinguish origin from current realm, residence, race, organization and allegiance. Unknown is valid; do not guess.
3. For each new **named person**, record `profession:` from the Professions of F432 map when their work is known. Flesh key people with livelihood, not only faction. Use `Roamer` for wanderers without a settled trade. If no existing profession fits a real F432 livelihood, **add the profession entry and map row first**, then tag the person. Never assign professions to animals, plants or places.
4. For each new story, know the protagonist's actual origin **if established**, where the scene takes place, why any non-native inhabitant is present, and whether travel, abilities or political stakes require explanation. Metadata or linked character records can suffice; exposition is optional.
5. If a faction matters, portray its approved values, powers **and limitations**, local footprint, motivations, alliances, neutrality and tensions consistently. Do not force faction involvement into neutral scenes.
6. Protect F432's existing nonhuman peoples, ordinary native life and local politics. Six featured identities do not exclude other races or frequencies.
7. If a new entry needs unapproved race lore, founding history, portal access, political jurisdiction, conflict or a change to old canon, **ask the author before writing it as fact**.
8. Apply this constitution's No Change/Small/Medium/Large/Extreme impact and approval rules to future modifications of existing entries.

## Article XIX — Final stop conditions and proof of completeness

Do not claim completion unless the frozen inventory and report reconcile **one-to-one**, including files with No Change; all pending approvals are clearly separated; every applied edit has an actual reviewed diff; no unauthorized Large or Extreme edits exist; and a second continuity pass confirms consistency with the original canon and approved new foundational references. Report any newly created files separately so they do not obscure the baseline count. If a file is missing, unreadable, changed concurrently, or ambiguous, **stop that item and report it**, never silently skip it. No Python, scripts, codemods or bulk text replacements may be used to modify narrative lore; read-only inventory/diff checks are permitted, but cannot replace full manual review.


## Article XX — Permanent world-purpose covenant

The editorial thesis proposed for author approval is **Preserve What Remains**. The immediate, practical pressure is to protect lives, places, knowledge and functioning resonance after the Fracture. The distant hope of **reunification** is speculative, ethically contested and not established as possible. **Preservation is a shared necessity; reunification is a disputed hope.** The Prime Realm/Fracture remain canonical premises, but specific new statements about universal collapse, coordinated ancient campaigns, global treaties, scientific breakthroughs or the Bridge's function require source evidence or explicit author approval.

This covenant is a **background condition**, not a mandatory plot. No existing character, species, organization or saga may be given a preservation assignment, reunification belief, religious conviction, motive or allegiance merely to satisfy the thesis. Ordinary life and personal-scale stories remain fully valid. Preservationists, Reunificationists and Continuists are **philosophical positions**, not additional frequency factions or formal organizations unless a future approved entry creates one.

## Article XXI — No invented cooperation, no invented cosmic enemy

The six featured origins may contribute different knowledge and practices, but no individual has a universal racial duty or monopoly on a profession. Do not invent treaties, travel corridors, embassies, migration waves, wars, historical cooperation, hostile species, world-wide decay or automatic diplomatic alignment. Distinguish a character's **origin frequency**, current realm, residence, species, citizenship, philosophical position, occupation and political affiliation. F500 null phenomena can be unsettling or antagonistic in supported stories; never declare every F500 being evil or every loss caused by F500. F610 and all other non-featured inhabitants remain possible. The six featured origins are **not** a closed population list.

## Article XXII — Root-level narrative truth and future entry creation

Before adding or changing any entry, consult the authoritative world-purpose page, cosmology, travel constraints, six-origin reference, race profiles, regional map, institutional politics and timeline. Use the **same** constitution for retrofits and new entries. New entity entries should include `origin_frequency` when verified; unknown is not F432. Do not put one origin on a multi-origin saga merely because it occurs in F432; use `setting_frequency` or per-character provenance where appropriate. F432-native flora/fauna and everyday events do not need faction prose. Only mention faction identity when it clarifies a supported choice, conflict, relationship, ability, custom, political pressure or place.

For each new story, require an authoring preflight: who is involved and what is their supported origin; what do they personally want; where/when does it happen; what institutions actually govern; what can their abilities do and cost; does rare crossing matter; does the story touch preservation, reunification or neither; and does the narrative respect unresolved mysteries? **“Neither” is a legitimate answer.** For new creatures and artifacts, record native realm, provenance or unknown status and any cross-frequency transfer evidence; do not fabricate hybrid origins or magic. Preserve established naming and metadata schemas and extend existing repository authoring guidance rather than creating contradictory instructions.

## Article XXIII — Impact classification and report enforcement

**Every frozen-inventory Markdown file must be read, classified and entered into `FACTION-RETROFIT-REPORT.md`**, including unchanged files. Classify based on **impact**, not only line count:

| Classification | Typical example | Permission |
|---|---|---|
| **No Change** | Already coherent | Log; leave bytes untouched |
| **Small** | Supported `origin_frequency` metadata only | Allowed under approved schema; log exact line delta |
| **Medium** | Brief factual origin or local-context clarification | Allowed only if source-backed, canon-neutral and minimal; log exact diff |
| **Large** | Several sentences or paragraphs or material restructuring without intended canon change | **Present proposed diff and obtain approval first** |
| **Extreme** | Any change to established chronology, geography, character origin, powers, motives, relationships, authority, event outcome or other canon, even one line | **Stop; explicit author approval required before editing** |

Report file path, base revision, category, lines added/removed, concise before/after explanation, source links, canon-effect assessment, approval ID, validation result and reviewer. **One entry = one auditable review record.** Update the report after each reviewed entry, not at the end of a large batch. Count unresolved and blocked files separately. A status of reviewed is not proof the full file was read; the reviewer must attest to reading it and relevant dependencies. Review every changed diff against the frozen original. No Python, bulk scripts, regex replacement or codemods may generate or apply lore edits; read-only file inventories and diff checks are allowed solely to verify completeness.

## Article XXIV — Stop conditions for the new world thesis

Immediately stop and request author approval if an edit would: make reunification achievable or inevitable; redefine the Prime Realm, Fracture, frequency physics or Frequency Zero; imply the Prime Bridge is a portal or solution; create a universal preservation government; make a rare cross-frequency arrival routine; declare all six races unified in one purpose; attribute a named character's motives to preservation without evidence; relocate an existing region; overwrite an established F432 nonhuman race's ancestry; assign F840/F120/F380 flagship races before approval; or replace an existing saga's emotional meaning with faction propaganda. When blocked, record the issue in the report and proceed only to unrelated, unblocked entries.

## Article XXV — Reader-understanding and completion tests

Before release, a new reader using README → START-HERE → GUIDED-PATH must be able to answer: What was the Prime Realm? What was the Fracture? What is a frequency? Why is F432 the primary setting? Which six origins are featured and are others possible? What is a flagship race versus all races? What does preservation mean? Why is reunification disputed? What can the reader expect in Nauw, Wabet, Sorel and Veloria? Who governs and who merely has cultural influence? What is known, rumored and unresolved? Can ordinary stories exist without the cosmic quest? All answers must match approved canon and link to the deeper reference rather than inventing facts in the onboarding text.

A repository retrofit is **not complete** unless the frozen inventory and the final report reconcile, every file has a recorded review outcome, no unapproved Large/Extreme edits were applied, every changed entry has an inspected diff, new entries are separately accounted for, and the future-entry rules are installed. The author retains the final decision on substantive canon. **The objective is a clearer Dias with the same stories, not a new Dias wearing old names.**

## Article XXVI — Mandatory file-scope discipline and approved change register

The implementation **MUST** follow Section 27 of `01-FACTION-PLAN.md` as the initial, evidence-based file-change register. Begin with the eight foundation targets (`README.md`, `START-HERE.md`, `GUIDED-PATH.md`, `CORE-PILLARS.md`, `world/dias.md`, `world/the-present-age.md`, `regions/f432-frequency-realm.md`, and the proposed new `world/preservation-and-reunification-of-dias.md`). Their proposed edits are subject to author approval and existing-canon verification, not automatic permission to rewrite.

Other referenced files are **conditional review targets**, not a mandate to edit them. Existing stories and saga chapters default to **No Change**. The implementer MUST NOT inflate the edit count by adding repetitive faction mentions or preservation rhetoric. A new authoritative explanation plus well-placed links is preferable to broad prose duplication. An approved foundation pass MUST be independently reviewable before any settlement-demographic or character-origin retrofit.

The report MUST distinguish (a) files actually edited, (b) files reviewed and unchanged, (c) new files, and (d) proposed but unapproved edits. Record line additions/deletions and materiality classification for each reviewed entry. **Any canon change is Extreme regardless of line count**, and requires prior explicit approval. If the proposed F432 resident-faction model conflicts with the established rare-visitor evidence, STOP and request an approved founding-history resolution; do not manufacture a migration history. Never claim that a sampled reading-path review is an exhaustive archive audit.

This Article remains binding for future new entries and revisions: authors must check the central purpose reference and existing continuity, distinguish in-world belief from established law, protect open questions and ordinary life, and log significant changes under the same classification system.

## Article XXVII — Six-community completeness, affiliation and unknown-origin covenant

Section 28 of `01-FACTION-PLAN.md` is a **mandatory design and review specification**, not an authorization to fabricate canon. Each of the six featured F432 frequency-origin communities must have an approved, evidence-linked dossier explaining: its core identity and why people might identify with it; origins and settlement history; representative race and existing co-resident peoples; visual/biological/cultural traits; special abilities, training, costs and limitations; morals, internal diversity and daily life; independent livelihoods and material needs; occupational strengths (including, where appropriate, mining, accounting, construction, healing, resonance practice, research and trade); what other communities seek from it; primary and secondary F432 locations; its actual relationship to local authorities and Houses; alliances, everyday frictions and non-war disagreements; tangible ongoing preservation work; and its range of positions on possible reunification. Every asserted location, rank, ability, ancestry, demographic claim or inter-community relationship requires canon evidence or explicit approval. A specialization is never an exclusive racial profession or moral destiny. Each community must be independently viable, useful to neighbors, narratively distinctive and capable of internal dissent.

**Hierarchy integrity:** Audit existing Resonant Houses, regional seats, named officers, titles, jurisdictions and rank-bearing characters before assigning community affiliation. Record separately each individual's species/race, known origin frequency, birthplace, current residence, cultural identification, organization, office/rank and philosophical position. Do not equate House membership with frequency-origin membership. Do not change an established character's race, ancestry, status, rank, office or home to force the six-community model without a proposed exact diff and **Extreme-impact explicit author approval**. Uncertain affiliation remains unassigned. Existing authorities and chains of command take precedence over proposed community leadership.

**Geographic integrity:** Produce an approved F432 distribution register using the existing Nauw, Wabet, Sorel and Veloria geography. Distinguish verified settlement, proposed concentration, transient presence, rare visitor and unknown. No invented headquarters, border, jurisdiction, population majority or routine cross-frequency route may be treated as fact. The known rarity of F200 Aurel-kind and F960 Draftkin guests is an explicit approval gate before claiming established large resident factions. New race proposals for F840, F120 and F380 remain TBD until accepted. Do not erase the seven established common F432 peoples.

**Relations and shared work:** Document a six-by-six relationship matrix with at least a supported or proposed cooperation mechanism, resource/service exchange, ordinary tension, and a plausible peaceful resolution for each relevant pairing. No invented wars. Document separately for each community (1) ongoing concrete work that helps maintain present-day safety and continuity and (2) optional, uncertain investigation into reunification; no community or individual is required to believe in reunification. Distinguish scholarly hypothesis, political program, folklore and proven mechanism. Preserve the Prime Bridge's existing unresolved status and F500's ambiguity.

**Unknown origin:** Where the actual source realm of a person, creature, artifact, flora, fauna or phenomenon is unresolved, record `origin_frequency: unknown` only when compatible with the repository schema and relevant to the entry. It means *not established*, not a new realm, seventh faction, dangerous outsider or proof of travel. Do not infer source realm from an observed resonance signature or the setting of a story. Preserve verified origins from F500, F610 and any other indexed or unindexed frequencies, whether or not they have featured F432 communities. An unknown may remain unknown indefinitely. No bulk metadata backfill is permitted.

**Completion and permanent use:** Before claiming the six-community baseline is complete, provide the six dossiers, race profiles, F432 distribution register, named authority/character affiliation register, relationship matrix, preservation/reunification work ledger, unknown-origin guidance and reader-facing root orientation, each clearly marking approved fact versus pending proposal. Integrate these checks into the repository's enduring entry-creation rules. Do not force old stories to carry new exposition. For each future story or lore entry, check only the relevant identities, geography, ranks, abilities, relationships, provenance, stakes and continuity; personal-scale stories may remain unrelated to the collective mission. All approval, impact classification and one-entry-at-a-time audit provisions of this constitution continue to apply.

---

## Owner revisions 2026-11-09

The owner approved the following after these Articles were written. Every Article still binds; this note only updates the facts they refer to. See the matching note at the end of `01-FACTION-PLAN.md`.

1. **Article III registry updated.** F432 → Humans (with the six other native peoples); F960 → Draftkin; F840 → **Ashkin**; F120 → **Rhymekin**; F380 → **Tidehearts**; F200 → Aurel-kind. This supersedes "unassigned, approval required" for F840, F120 and F380. The minor Readers of the Veil (F610) and many unknown factions also exist. F500 has no faction.
2. **Faction meaning.** A faction is a frequency's people living as a community in F432. Communities are large, long-established and F432-born; new crossings stay rare and there is no ferry. Fracture-era strandings broadly occurred and account for most major-faction ancestry; exact mechanisms, proportions and lineage histories remain disputed. The rare-visitor gates in Articles XV, XXVI and XXVII are resolved for the communities, not for individual crossings.
3. **Shared dream.** Uphold what remains and make Dias whole. Restore or make a new whole is argued. No one has succeeded. Article XX still protects ordinary lives from being given a mission.
4. **The Unweaving.** All factions stand against the Unweaving, sensed as coming from F500. Its nature stays open; it is felt, not seen (no villain dialogue, army or fortress). Article XXI still applies.
5. **Institutions.** Old "faction cards" describe institutions. The Open Hand overlaps strongly with the Makers but is not their government. Ember Keepers are an order drawn mostly from Ashkin.
6. **Home territories.** Keepers: Aelwyn Canopy, Hearthvale. Stewards: Verdant Reach, most of Nauw. Weavers: Lumira Sands, Calareth, Songripe. Witnesses: Brindle March. Makers: Driftfall, Secondfire. Seekers: Veloria core approaches. Veloria holds every faction. Averra and Aumere are unknown; Long Gate and Westfold are unowned. Territory is tone, not sovereignty; Article VII and Article VIII still apply.
7. **Metadata.** `origin_frequency` still follows Article VI: never infer it from looks, and never put it on sagas, regions or mixed organizations (use `not_applicable`).
8. **Joining a faction (owner decision 2026-11-09).** A person belongs to a faction **by origin** or **by adoption**. Someone who leads or settles in a faction's home area and takes up its ways may be an adopted member. Leaders of a home area count as members of its faction by adoption. **Race and `origin_frequency` never change.** This is not a race change under Article XXVII. Record it with `faction: <Faction> (by adoption)` and a short note. Never infer adoption from looks; it needs a home area, a role or a life in the text. See Joining a faction in `world/frequencies-and-factions-of-dias.md`.
