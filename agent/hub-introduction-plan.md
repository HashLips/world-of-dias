# Hub introduction plan — World of Dias

Agent-only plan. Owner direction (2026-11-11): flesh **iconic hubs** (loops, streets, traveler destinations)—not a player-start sheet. Hub lore must be **extremely detailed** when written; no one-liner stubs.

**Status (2026-11-11):** **Main hubs shipped.** New settlement hubs authored (Basin Master Resonance Yard + Tovin Ashrule, Redmile Bell Rest, Verdant Muster Yard, Fruit-Road East Lean, Softfall Path Junction, Canopy Road Gate Lodge, Listening Heat Rest, Songripe Tide Pier, Long Gate North/South Mouths). Existing main hubs thickened with **Purpose**, **What Inhabitants and Travelers Do**, **Hour Rhythm**, **Loop**, **Pressure**, and **Traveler Script**. Index: [`../world/traveler-hubs-of-f432.md`](../world/traveler-hubs-of-f432.md). Map pins added; dashboard unresolved refs 0. Landmark / Prime-remnant wave still open.

**Not this batch:** `Ashen Rest Relay` is **F840 Ashen Hearthline**—annotated in-file; Ember Thread south MID remains **Tinlight**; territory porch text added lightly to **`hearthvale.md`**. Waves **H.1–H.7** still need owner spot-check, map pin refresh, and dashboard rebuild per hub. Do not mass-create new hub files without wave approval.

---

## Why introduce hubs

Major regions and famous roads already exist. What is thin is the **middle scale**: places travelers *aim at* between orchards and capital, between gate and yard—places with a daily job, a look, and a reason to return.

Hubs exist so that:

1. **Journeys have beats.** A 1,400 km Fruit Road needs memorable stops, not only endpoints.
2. **Systems have rooms.** Resonance training, Softfruit joy, ledgers, salvage claims, silence assent, kiln work, and exile welcome need *places*, not only primers.
3. **Factions have porches.** Home territories stay large; hubs are where manners meet strangers without inventing new governments.
4. **Art and story can lock a camera.** Dense description (sound, smell, hour rhythm, who works there) lets a hub be envisioned and operated.

Hubs are **not** a second atlas of every village. Prefer thickening named places already on stage over inventing twins.

---

## Two scales: hubs vs landmarks

Owner direction: **main hubs are lived places**—big enough for houses, camps, halls, stalls, and a close-knit settlement feel—so travelers can find *nice things* there (people, food, work boards, rooms, beasts, small drama). **Landmarks** sit beside that: smaller iconic spots people know and visit, without needing a full village.

Aligns with [`../world/geographical-hierarchy-of-dias.md`](../world/geographical-hierarchy-of-dias.md) and [`../world/place-type-vocabulary-of-dias.md`](../world/place-type-vocabulary-of-dias.md).

| Scale | What it is | Typical `place_type` | What you find | Detail bar |
| --- | --- | --- | --- | --- |
| **Main hub** | Settlement or settlement-sized waystation / yard / shore town | `city`, `town`, `waystation` (lodge-scale), yard/hall cluster | Houses or sleeping lofts, cookfires/camps, stalls, beasts, named workers, a loop | Full hub contract (streets / hour rhythm / traveler script) |
| **Landmark** | Iconic known place; visit, photograph-in-words, omen, or short stop | `landmark`, niche, cove, tree, stone, pier-point, well | One strong image + one custom; maybe a keeper, not a street grid | Shorter but still vivid—not a one-liner stub, not a fake town |

**Rule of thumb:** if someone could *live there for a week* (beds, food, work), it is a hub. If people *point at it from the road* and stop for an hour, it is a landmark.

Hubs may **contain** landmarks (Claimscar contains the Cookfire Circle; Softfruit contains the Ladle Court; Sallow Strand sits by Low Bell Cove). Prefer nesting landmarks under a parent hub/region rather than promoting every famous rock into a town.

### What a main hub must support

When elevating a main hub, the write-up should leave room for:

- **Homes / lofts / tents** — someone sleeps here year-round or on relay
- **Camps or cart yards** — travelers and beasts have a place to stand
- **At least one public room or circle** — hall, kettle, pier loft, muster yard
- **Discoverables** — a stall, notice board, Resari sign, local specialty, small tension
- **Close-knit social texture** — who knows whom; not a nameless crossroads

Veloria hubs can be **district- or hall-scale** inside the city (still “big enough” for scenes). Road and shore hubs should read as **villages, yards, or lodge settlements**.

### Landmark tier (alongside hubs)

Landmarks are **not** a failure to make a hub. They are the second product of this plan: iconic places on routes and shores that travelers name in directions (“meet me at the Copy Stones,” “east of Low Bell”).

| Landmark role | Examples already on stage |
| --- | --- |
| Milestone / record | Copy Stones; Brindle Thank-You Lean; First-Lane Milestone Rest |
| Threshold niche | Long Gate Rest Niche; DEB Gate as bone (gate ≠ city) |
| Silence / omen | Quiet Well; Glasswake Rock; Listening Heat Rest *(if kept small)* |
| Shore signal / drift | Low Bell Cove; Ferrylie Joke Pier *(if kept pier-scale)* |
| Faction / nature icon | Rope Tree; open-ring cairns; doorstones; bare posts on Unlit Way |
| **Prime remnant** | Statues, fused monuments, bridge fragments, lanterns-in-stone attributed to the **Prime Age / Prime Realm**—see below |
| City room-as-landmark | Softfruit Second-Ladle Shelf; Sketchy Gallery corner—only if not expanded into full hub |

#### Prime remnant landmarks (statues and kin)

Some landmarks are **things left from before the Fracture**—or believed to be. Canon already has this flavour ([Prime Relics](../artifacts/prime-relics.md), [Glasswake Lantern](../artifacts/glasswake-lantern.md) at Glasswake Rock, Prime Bridge talk). Hubs and routes should leave room for a few of these as visitables:

| Form | Traveler feel | Placement tip |
| --- | --- | --- |
| **Statue / figure** | Roadside or plaza figure people touch, argue about, leave ribbons | Near a hub approach or mid-road lean—not a museum wing |
| **Fused monument** | Stone and metal grown through each other; Fracture scar made visible | Shore rocks, gate approaches, Unlit Way quiet ground |
| **Bridge / arch fragment** | Half-span or echo-arch that is not a ferry | Basin overlooks, Long Gate sightlines—omen, not transit |
| **Signal relic** | Lantern, bell, mark that still “answers” sometimes | Coasts and silence roads (Glasswake pattern) |

**Soft limits (do not break):**

- Attribution may be **disputed** (Prime / later copy / unknown). Do not turn every statue into proven Prime fact.
- Remnants are **clues and atmosphere**, not a solved tour of the Prime Realm or a restore-the-Prime button.
- No remnant unlocks band ferry, Frequency Zero, or Unweaving motive.
- Prefer a **handful** of strong Prime landmarks across F432 over a statue on every corner.

When writing a hub wave, ask: *does this route deserve one Prime remnant landmark?* If yes, nest it near the hub (parent_region = hub or road) with look, local custom, and argued origin—same vivid bar as other landmarks, still not a town.

**Writing waves:** ship **main hubs first**. Add or thicken landmarks (including occasional Prime statues/remnants) in the same wave when they sit on that route (e.g. H.5: Sallow Strand hub + Low Bell Cove + Glasswake-class remnant). Do not flood the atlas with landmark-only waves before hubs feel lived-in.

---

## What a hub is (working definition)

A **main hub** is a named **settlement-scale** place (town, yard, lodge, shore settlement, or city hall-district) that:

- people travel *to* for a clear job (rest, trade, train, dispute, celebrate, repair, record, silence, salvage, welcome);
- sits on or beside a known road, sea lane, or city ring;
- can host a **repeatable loop** (weekly or daily bread, not only a saga climax);
- is **big enough** for houses/camps/public rooms and discoverable texture (see above);
- can be pinned on the dashboard Map tab with **exact `x` / `y`** (0–100 grid in [`dashboard/map-registry.yaml`](../dashboard/map-registry.yaml)).

A **landmark** shares the pin and “people know it” test, but not the settlement-size test.

### Hub kinds (traveler lens)

| Kind | Traveler job | Dias flavour |
| --- | --- | --- |
| **Arrival** | Orient, eat once, find lodging / faction porch | Hostward pattern |
| **Joy / social** | Softfruit, Valhop, baths, kettle talk | Softfruit / Ringwash |
| **Record** | Toll, copy, open ledger, census return | Twopass / Span / Copy Stones |
| **Train** | Master hours, tree specialty, civic basics | Resonance yard (mostly Veloria; Averra rumour only) |
| **Trade / kit** | VEL, satchel goods, fruit muster, scrap | Farstock, Open Hand, Mountain Good Trade |
| **Repair / remake** | Kiln, salvage, secondfire, hull join | Secondfire, Driftfall piers |
| **Threshold** | Exile manners, border speech, boat wait | Long Gate, Westfold, Ribbon Landing |
| **Silence / assent** | Soft voice, Listening Heat rest, guest hall | Quiet Well, Lumira stops |
| **Claim / belonging** | Yard claim, first bowl, Flagweek cloth | Claimscar, First-Bowl, Flagweek |

One hub may wear two kinds (e.g. Tinlight = rest + relay). Name the **primary** job in the plan so entries do not blur. If a named stop cannot honestly hold houses/camps, file it as a **landmark** next to a hub—not as a fake village.

---

## Placement rules

1. **Thicken first.** If a place already has a `regions/` file and a map pin, deepen it before creating a neighbour with the same job.
2. **Route triad.** Every main road/route needs **End A + Mid + End B** *hubs* (settlement-scale). Short roads may share Mid with an end. Landmarks decorate the triad; they do not replace a missing mid hub.
3. **Shoreline parity.** Sea lanes and coasts need pier/cove/raft *hubs* (lived shore settlements) plus optional shore landmarks. Local ferry ≠ band ferry.
4. **Hub vs landmark honesty.** Do not inflate a well, stone, or niche into a town. Do not leave a “main hub” as a single building with no camp/house texture.
5. **Faction check** on every hub ([`AGENTS.md`](../AGENTS.md)): origin_frequency `not_applicable` for places; who is majority / who passes; leader of the containing region; road; conflict or reunification touch; F500 only as rumour.
6. **Coordinates required.** New or upgraded hubs *and* route landmarks get `map-registry.yaml` pins in the same change.
7. **No Averra tourist district.** Averra / Aumere stay obscure; at most approach texture, no dense training city.
8. **No band ferry hubs.** Local boats and isle waits are fine; public frequency transit is not.
9. **Hand-authored only.** No bulk stubs. Wave = few hubs at full depth (+ their nearby landmarks).

---

## Main roads and routes (hub coverage matrix)

Canon roads: [`../world/roads-of-f432.md`](../world/roads-of-f432.md). Journey constraints: [`../world/f432-journey-routes-of-dias.md`](../world/f432-journey-routes-of-dias.md).

**Role:** `END` = destination / home-area porch · `MID` = between destinations · `SHORE` = coastline, pier, raft, or sea-lane stop.

| Route | From → To | END hubs | MID hubs | SHORE? | Coverage note |
| --- | --- | --- | --- | --- | --- |
| **Eastbound Fruit Road** (~1,400 km) | Verdant orchards → Brindle / Basin / Veloria | Verdant Muster Yard; Hostward / Basin markets | Waystation Seven; Open Hand Way; **Fruit-Road East Lean** *(gap—new or thicken First-Lane Milestone Rest)*; Span Toll (late mid) | no | Long haul needs **two** mids (west + east), not only Seven |
| **The Concord Road** (~1,060 km) | Velorian Basin → Glasswater → Outer Rim | Basin side (Veloria grain yards); Hollowmere / Rim-Rest | Tubehold; **Redmile Bell Rest** *(gap—new)* between Tubehold and coast | **yes** at north end | Redmile is lonely by design—still needs one bell-hub |
| **The Ember Thread** (~1,900 km) | Aelwyn → Verdant → Westfold → Hearthvale | Softfall Path Junction (Aelwyn); First-Bowl / Hearthvale | Tinlight Lodge; Westfold Toll (threshold mid); Ashen Rest Relay (south) | no | Tinlight is the model mid-corridor hub |
| **The Canopy Road** (~1,700 km) | Aelwyn → Green Garden → Fruit Road → Veloria | Softfall / Canopy start; Veloria via Fruit | Canopy Road Gate Lodge; then Fruit Road mids | no | Joins Fruit Road; do not invent a second capital arrival |
| **The Ledger Road** (~650 km) | Veloria → Span → Brindle → Long Gate N | Twopass / Veloria; Long Gate North Mouth | Span Toll; Copy Stones; March Thank-You leans | no | Short; mids already strong |
| **The Exile Road** (~500 km) | Long Gate → Emberslope → First-Bowl | Long Gate South Mouth; First-Bowl Hall | Emberslope / Ashen Rest Relay | no | Threshold + belonging |
| **Long Gate** (span) | Nauw ↔ Hearthvale | North Mouth; South Mouth | Long Gate Rest Niche | no | Unowned crossing; niches are the mid |
| **Westfold Toll** | Hearthvale ↔ Wabet | (toll *is* the place) | — | no | Border hub, not a town chain |
| **The Kilnway** (~160 km) | Hearthvale → Secondfire | First-Bowl / Hearthvale; Secondfire | optional (short) | no | Destination pair is enough |
| **The Turncloth Road** (~1,100 km) | Hearthvale → Second Crossing → Flagweek → Claimscar → Driftfall | Hearthvale; Driftfall Piers | Second Crossing Yard; Flagweek Strip; Claimscar (late mid / yard end) | **yes** at Driftfall | Contested spine; pennant manners |
| **The Unlit Way** (~580 km) | Claimscar → Mountain Good Trade → Salt Ledger | Claimscar; Salt Ledger | Mountain of Majestic Good Trade | **yes** at Salt Ledger / Driftfall edge | Unknown-faction quiet track |
| **Saltwhisper Road** | Across Lumira Sands | Quiet Well / Lumira hamlets; Tidewalk join | Listening Heat Rest | approaches shore | Silence assent mid |
| **The Tidewalk** (~1,000 km) | Lumira edge → Ribbon Landing → Open Hand / Fruit | Lumira coast; Open Hand | Ribbon Landing (boat wait = mid + shore) | **yes** | Weaver host road |
| **The Hearttide Lane** (sea) | Songripe ↔ Calareth ↔ Lumira coast | **Songripe Tide Pier** *(gap)*; Hallow Bay / Bay-Ribbon; Sallow Strand | boat hours / Low Bell Cove (drift ashore) | **yes — primary** | Sea lane must not be land-only thinking |
| **The Core Way** | DEB Gate → rings → Core Approach | Hostward / DEB; Lattice Court | Softfruit, Twopass, Calibration / Master Yard (city mids) | no | Urban corridor |
| **Outer Rim local water** | Hollowmere ↔ Rim-Rest ↔ raft rings | Hollowmere; Rim-Rest | Cinder Nook (Keeper shore pocket); Ferrylie Joke Pier | **yes — primary** | Concord Road’s coastal finish |
| **Averra local rumour boats** | Mainland talk ↔ Averra | — | Mainland Averra rumour pier only | thin shore | Keep obscure; no academy |

### Mid-corridor gaps to close (explicit)

| Gap | On route | Proposed fix |
| --- | --- | --- |
| Fruit Road east mid | Fruit Road between Open Hand / Brindle and Span | **Fruit-Road East Lean** — thicken [`First-Lane Milestone Rest`](../regions/first-lane-milestone-rest.md) if it fits, else new waystation |
| Concord redmile mid | Tubehold → Hollowmere scrub | **Redmile Bell Rest** — new; bell-ring convoy stop, Fair Bed, grain/fish swap board |
| Songripe shore end | Hearttide Lane west | **Songripe Tide Pier** — thicken Songripe into an operable pier/song-calendar hub (not a Nauw market clone) |
| Lumira working shore | Hearttide / Shelf Set | Elevate **Sallow Strand** + **Low Bell Cove** as paired shore hubs (hamlet + drift-ashore cove) |

### Shoreline hub register

Coast and isle places travelers actually aim at (local boats / rafts / tide waits only):

| Shore hub | Water body | Role | Action |
| --- | --- | --- | --- |
| **Hollowmere** | Nauw Outer Rim Seas | Loft-hail cove town; fish south on Concord | thicken |
| **Rim-Rest** | Outer Rim raft rings | Raft social; unknown enclaves; pier manners | thicken |
| **Cinder Nook** | Outer Rim (sheltered) | Smoke racks; Keeper pocket | thicken |
| **Ferrylie Joke Pier** | Outer Rim / Concord finish | Joke-ferry culture without band ferry | light thicken |
| **Driftfall Piers / No-Captain Hour Pier** | Sorel salvage shore | Salvage tide; Maker majority | thicken |
| **The Salt Ledger** | Sorel quiet shore/end | Unlit Way endstop; salt + book | thicken |
| **Ribbon Landing** | Facing Calareth | Tidewalk boat wait; mixed factions | thicken |
| **Hallow Bay + Bay-Ribbon Guest Hall** | Calareth | Guest / heal manners; Hearttide stop | thicken |
| **Sallow Strand** | Lumira coast | Working hamlet + letter house | thicken |
| **Low Bell Cove** | Lumira coast | Drift-ashore / low-tide signal cove | thicken |
| **Songripe Tide Pier** *(working name)* | Songripe Isles | Hearttide west end; song calendar over harvest | new / thicken Songripe |
| **Mainland Averra rumour pier** | Averra approaches | Rumour only | optional light |

---

## Detail contract (when writing a hub)

Every hub entry must be usable as a visual and operational brief. Minimum depth when elevating a hub:

| Section need | Must cover |
| --- | --- |
| **Look** | Materials, silhouette, colour, banners/markers, Resari signage where it helps |
| **Sense** | Sound, smell, weather feel, crowd density by hour |
| **Plan** | Approach roads, doors, main rooms, yards, where beasts wait, where carts unload |
| **People** | Who works here day to day; 1–3 named faces (or clear roles); profession tags on persons |
| **Factions** | Majority manners + who passes; link dossiers / markers |
| **Traveler script** | What you do on arrival, what you pay or owe, what you leave with |
| **Loop** | One repeatable weekly or daily pattern (case, haul, ledger hour, kettle dispute, Master hour…) |
| **Pressure** | One small tension (money, records, safety, method, pride)—not war |
| **Map** | `parent_region`, road links, `x`/`y` pin |

Forbidden: overview-only paragraphs that could fit any inn on any road.

Suggested filing: keep hubs as `regions/` with honest `place_type` (`town`, `waystation`, `hall`, `landmark`, etc.). Optional later: a thin `world/` index map of hubs (after several waves ship).

---

## Existing spine (do not duplicate)

Already named and often pinned—candidates to **elevate**, not replace:

| Place | Approx pin | Primary job today |
| --- | --- | --- |
| Veloria City / DEB Gate / Hostward | 58,24 / 56,23 | Destination + arrival |
| Softfruit Table Hall / Ladle Court | (city-scale) | Joy |
| Twopass Hall / Calibration Row | city / 57,26 | Record / measure |
| Span Toll / Copy Stones | 52,30 / 50.5,36.5 | Toll / ledger mile |
| Tinlight Lodge | 30.5,46.5 | Ember Thread relay |
| Fruit-Road Waystation Seven | (needs pin if missing) | Convoy rest |
| Open Hand Way | 36,40 | Reciprocity stop |
| Ribbon Landing | 38.5,55 | Tidewalk boat wait |
| Quiet Well | 22,68 | Silence landmark |
| Long Gate | (corridor) | Exile threshold |
| Westfold Toll | 40,50 | Border crossing |
| Claimscar Yard | 74,68 | Yard claim / cookfire |
| Hearthvale / First-Bowl | 50,54 | Second beginning |
| Secondfire | 48,58 | Kiln town |
| Flagweek Strip | 58,60 | Allegiance weather |
| Driftfall / Salt Ledger / Mountain Good Trade | 72,70 / 76,72 / 70,64 | Salvage / Unlit trade |
| Hollowmere / Cinder Nook / Rim-Rest / Tubehold | Outer Rim / Glasswater | Coast & dam life |

---

## Proposed hubs by region

Priorities: **P1** = first writing waves (highest journey value); **P2** = next; **P3** = later texture.  
**Action:** *thicken* = deepen existing file; *new* = create only if gap stays after thicken check.

Suggested map coords are planning targets on the existing 0–100 atlas (refine when writing).

### Veloria City / Velorian Basin (Nauw)

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Hostward Hall** | Arrival | thicken | First soup, lodging board, optional arrivals book; every road ends here | ~56.5, 23.5 (by DEB Gate) |
| **Softfruit Table Hall + Ladle Court** | Joy | thicken | Case-of-the-week, ladle pace, shared table manners | city interior (~58, 24.5) |
| **Twopass Hall** | Record | thicken | Open Ledger Hour; anyone may read; Witness porch | second ring (~57.5, 25) |
| **Basin Master Resonance Yard** *(working name)* | Train | new (or attach to Calibration Row) | Civic basics + Master hours; trees specialize elsewhere; **named Master** lives here | near Calibration Row (~57, 26.5) |
| **The Seamyards** | Repair / trade | thicken | Maker scaffold mile, kit mend, unfinished work boards | third ring |
| **Lattice Court** | Consult | thicken | Seeker instruments, core-approach manners (not prophecy) | core seam |
| **Ringwash Baths** | Social recovery | thicken | After-road wash, gossip without Softfruit formality | second ring |
| **Farstock / Mercer Shed** | Trade | thicken | Outer-ring goods, profession kits, satchel norms | outer ring (~56, 24) |
| **Lastwarm / Lowvoice / Unnamed Rooms** | Faction porch | light thicken | Keep as faction colour, not all as mega-hubs | second / third ring |

### Brindle March / Ledger Road / Long Gate north (Nauw)

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Span Toll** | Record / threshold | thicken | Payment speech, fruit-rank manners, crowd pressure | 52, 30 |
| **The Copy Stones** | Record | thicken | Milestone copy desk, toll-book handoff, Readers inspection rumour | 50.5, 36.5 |
| **March Thank-You Lean cluster** | Social / record | thicken | Chalk tallies, load-share thank-yous; Witness home manners for strangers | Brindle (~48–52, 34–38) |
| **Long Gate North Mouth** | Threshold | thicken / split if needed | Exile book, Witness chalk, last Nauw manners before the span | ~48, 42 |
| **Long Gate Rest Niche** | Rest | thicken | Unowned niches; Fair Bed honesty without claiming the Gate | on Long Gate |

### Glasswater / Outer Rim / Concord Road (Nauw)

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Tubehold** | Vigilance / trade | thicken | Dam town, night-watch logs; **MID** Basin↔Rim on Concord | 68, 32 |
| **Redmile Bell Rest** *(working name)* | Convoy rest | **new** | Lonely Concord scrub **MID**; bell-ring stop; Fair Bed; grain↔fish board | ~69, 22 (Tubehold→Hollowmere) |
| **Hollowmere** | Joy / **SHORE** | thicken | Net-loft stage, loft hail; Concord **END** on the sea | 70, 14 |
| **Cinder Nook** | Rest / Keepers / **SHORE** | thicken | Wind-sheltered smoke racks; Keeper pocket on Steward coast | 64, 16 |
| **Rim-Rest** | Raft social / **SHORE** | thicken | Raft rings, unknown enclaves, pier manners | 76, 15 |
| **Ferrylie Joke Pier** | Social / omen / **SHORE** | light | Ferry jokes without band ferry; coastal colour | Concord / rim |

### Averra approaches (Nauw offshore — keep thin)

| Hub idea | Kind | Action | Why | Pin |
| --- | --- | --- | --- | --- |
| **Mainland Averra rumour pier** *(if needed)* | Threshold rumour | optional light only | Boat talk, not a studio district; no Master academy roster | near Averra bearing (~54, 44 water-side) |

Do **not** hub-ify damp studios, Quiet Cloister, or Gray Post into tourist stops.

### Wabet — Verdant Reach / Fruit Road / Ember Thread

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Verdant Muster Yard** *(working name)* | Trade | new | Orchard **END**/start; fruit rank, ox barns, Steward doorstones | Verdant Reach (~26, 42) |
| **Fruit-Road Waystation Seven** | Convoy rest | thicken + pin | **MID-west**; shade, trough, seed, handbill board | ~34, 40 |
| **Open Hand Way** | Gift / rest | thicken | Reciprocity stop; Tidewalk join | 36, 40 |
| **Fruit-Road East Lean** *(working name)* | Convoy rest | new or thicken First-Lane Milestone Rest | **MID-east** before Span/Basin; ox lean, thank-you chalk, peel sweetness | ~46, 34 |
| **Tinlight Lodge** | Relay / rest | thicken to full contract | Ember Thread **MID**; coal tin; Fair Bed; Marta Coalgrave | 30.5, 46.5 |
| **Westfold Toll** | Border | thicken | Hearthvale ↔ Wabet speech; supervised crossing | 40, 50 |

### Wabet — Aelwyn Canopy / Canopy Road

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Softfall Path Junction** *(working name)* | Seasonal / rest | new or thicken Path of the Season | Keeper seasonal path hub; green lintels; take-only-needed manners | Aelwyn (~22, 26) |
| **Canopy Road Gate Lodge** *(working name)* | Rest / relief | new | Relief teams and canopy goods before Fruit Road join | Canopy→Fruit join (~33, 30) |

### Wabet — Lumira / Saltwhisper / Tidewalk / isles (**shore-heavy**)

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Quiet Well** | Silence | thicken | Soft-voice approach; Weaver assent; not a market shout | 22, 68 |
| **Listening Heat Rest** *(working name)* | Silence / rest | new | Saltwhisper **MID**; speech thins; Keep assent | ~28, 64 |
| **Sallow Strand** (+ Letter House) | Working **SHORE** / record | thicken | Lumira coast **END** for Hearttide; hamlet + archive | map ~Sallow |
| **Low Bell Cove** | Drift **SHORE** | thicken | Low-tide signal; Shelf Set ashore; waiting cove | map ~Low Bell |
| **Ribbon Landing** | Boat wait / **SHORE** | thicken | Tidewalk wait for Calareth; every faction on the pier | 38.5, 55 |
| **Hallow Bay + Bay-Ribbon Guest Hall** | Guest / **SHORE** | thicken | Calareth Hearttide stop; heal manners | ~40, 56 |
| **Songripe Tide Pier** *(working name)* | Song / **SHORE** | new / thicken Songripe | Hearttide west **END**; song calendar, rope bridges, boat hours | Songripe (~4, 52 pier) |

### Sorel — Hearthvale / Kilnway / Exile Road south

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Long Gate South Mouth** | Threshold / welcome | thicken | Keeper meet-arrivals; first kindness after exile weather | ~49, 50 |
| **Hearthvale First-Bowl Hall** | Belonging | thicken | First bowl, shelter-first; second beginning porch | Hearthvale (~50, 54) |
| **Secondfire** | Repair / Clash hearth | thicken | Maker kiln town in Keeper country; stove / brick / forge-call practice | 48, 58 |
| **Ashen Rest Relay** *(if exists / thicken)* | Ember Thread south | thicken | Southern coal / letter handoff into Hearthvale | Ember Thread south |

### Sorel — Turncloth / Flagweek / Claimscar / Driftfall / Unlit Way

| Hub idea | Kind | Action | Why / traveler interaction | Suggested pin |
| --- | --- | --- | --- | --- |
| **Second Crossing Yard** | Contested rest | thicken | Maker–Keeper pennant weather; Turncloth manners | Turncloth mid (~60, 58) |
| **Flagweek Strip** | Allegiance social | thicken | Cloth-weather market; rotating loyalty pressure | 58, 60 |
| **Claimscar Yard** | Claim / kettle | thicken hard | Breakfast caller, cookfire circle, secondfire ring, seam foxes; yard law | 74, 68 |
| **Driftfall Piers / No-Captain Hour Pier** | Salvage social | thicken | Floating flags, salvage tide, Maker majority + unknowns | 72, 70 |
| **Mountain of Majestic Good Trade** | Trade (unknown) | thicken | Unlit Way quiet trade; bare posts; no faction claim | 70, 64 |
| **The Salt Ledger** | Record / endstop | thicken | Quiet track’s salt-and-book end; unknown-faction texture | 76, 72 |

---

## Traveler interaction model (use when writing)

For any journey A → B, name the **route**, then the hub chain (**END → MID → END**, plus **SHORE** if water). Answer:

1. **Where do I sleep honestly?** (Fair Bed / Hostward / lodge board / pier loft)
2. **Where do I eat without starting a fight?** (Softfruit / first bowl / convoy share / loft kettle)
3. **Where do I pay or prove?** (Span, DEB, Westfold, Copy Stones, Outer Rim Line Answer)
4. **Where do I mend kit, hull, or animal?** (Seamyards, Claimscar, Secondfire, Farstock, Driftfall)
5. **Where do I learn or hire resonance?** (Basin Master Yard; tree specialists; Averra = rumour)
6. **Where do I cool conflict?** (Weaver guest hall, Softfruit, Gate Steward—not war)
7. **Where does news move?** (Pot-signal, loft hail, Mir leaf, chalk boards, bell boards)
8. **If I need a boat inside F432?** (Ribbon, Rim-Rest, Hearttide ends—not a band ferry)

If a famous road cannot answer 1–3 **mid-corridor**, or a sea lane has no shore hub at each home coast, that route still needs a hub wave.

---

## Recommended writing waves

Do not write all hubs at once. Suggested order (land mids and shores interleaved on purpose):

| Wave | Focus | Hubs |
| --- | --- | --- |
| **H.1** | Capital loops | Softfruit walk + Hostward + Twopass (thicken) + **Basin Master Resonance Yard** (new) |
| **H.2** | Fruit Road spine (END + 2 MIDs) | Verdant Muster + Waystation Seven + Open Hand + **Fruit-Road East Lean** + pins |
| **H.3** | Exile / remake | Long Gate both mouths + Rest Niche + First-Bowl + Claimscar walk pack |
| **H.4** | Contested south → salvage **SHORE** | Second Crossing + Flagweek + Secondfire + Driftfall Piers |
| **H.5** | Silence + Hearttide **SHORE** | Quiet Well + Listening Heat + Ribbon Landing + Sallow Strand + Low Bell Cove + **Songripe Tide Pier** |
| **H.6** | Ember / canopy | Tinlight (full contract) + Softfall Path Junction + Canopy Gate Lodge + Westfold |
| **H.7** | Concord → Outer Rim **SHORE** + Unlit | Tubehold + **Redmile Bell Rest** + Hollowmere + Cinder Nook + Rim-Rest + Mountain Good Trade + Salt Ledger |

After each wave: map pins, `related` links from **the road entry** + parent regions, dashboard rebuild, update this plan’s coverage matrix.

---

## Explicit non-goals (this plan)

- Player-start / character-creator sheet  
- Solving Averra ownership, Readers race, Zero, Unweaving, band ferry  
- Full dialect trees or a second common tongue  
- Stubbing 40 hubs in one pass  
- War capitals or F500 fortresses  

---

## Done when

1. Every row in the **coverage matrix** has END + MID filled with **settlement-scale hubs** (or an explicit short-road exception).  
2. Every **SHORE** route has operable lived shore hubs (Outer Rim, Driftfall, Hearttide three coasts), plus known shore landmarks where useful.  
3. Capital has distinct hub rooms for joy, arrival, record, and resonance training.  
4. Each elevated **hub** meets the detail contract (houses/camps/public room/discoverables) and has an `x`/`y` pin.  
5. Route **landmarks** are nested/linked, vivid, and not pretending to be towns.

---

## Index

Link from [`AGENTS.md`](../AGENTS.md). Companion readiness: [`game-universe-readiness.md`](game-universe-readiness.md). Roads: [`../world/roads-of-f432.md`](../world/roads-of-f432.md). Map pins: [`../dashboard/map-registry.yaml`](../dashboard/map-registry.yaml).
