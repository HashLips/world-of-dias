---
category: world
name: F432 Map Catalog of Dias
origin_frequency: not_applicable
related:
  - F432 (frequency realm)
  - F432 Map V3
  - F432 Map V2
  - F432 Faction Territories Map
  - F432 Faction Distribution of Dias
  - F432 Major Regions of Dias
  - Traveler Hubs of F432
  - Roads of F432
  - F432 Journey Routes of Dias
  - Atlas Map Levels of Dias
  - Geographical Hierarchy of Dias
  - Frequencies and Factions of Dias
  - Wabet
  - Nauw
  - Sorel
  - Veloria City
  - Velorian Basin
  - Aelwyn Canopy
  - Verdant Reach
  - Lumira Sands
  - Isle of Calareth
  - Songripe Isles
  - Brindle March
  - Glasswater Fields
  - Nauw Outer Rim Seas
  - Averra Isle
  - Hearthvale
  - Driftfall
  - Claimscar Yard
  - Flagweek Strip
  - Secondfire
  - Long Gate
  - Westfold Toll
  - Stewards of the Living Ground
  - Makers of the Unfinished
  - Keepers of the Last Warmth
  - Witnesses of Recurrence
  - Weavers of the Hearttide
  - Seekers of Coherence
  - Readers of the Veil
  - Unknown Factions of F432
themes:
  - cartography
  - atlas catalog
  - hubs
  - factions
  - coordinates
status: canonical
time_era: present
time_span: ongoing
---

# F432 Map Catalog of Dias

## Name

F432 Map Catalog of Dias

## Overview

**F432 Map Catalog of Dias** is the single drawing sheet for F432: major regions, faction home areas, famous roads, and traveler hubs with **atlas coordinates**. Use it to lay out a proper map. Deep lore stays in the linked entries; this file answers *where things sit* and *who sets the tone*.

Pin source of truth: [`dashboard/map-registry.yaml`](../dashboard/map-registry.yaml) (0–100 grid, top-left origin). Hub purpose index: [Traveler Hubs of F432](traveler-hubs-of-f432.md). Faction depth: [F432 Faction Distribution of Dias](f432-faction-distribution-of-dias.md). Chart art: [F432 Map V3](../artworks/f432-map-v3.md) (current), [F432 Map V2](../artworks/f432-map-v2.md) (prior), [F432 Faction Territories Map](../artworks/f432-faction-territories-map.md).

## Core Premise

### Coordinate system (for artists)

| Rule | Meaning |
| --- | --- |
| **Grid** | `x` and `y` from **0 to 100** |
| **Origin** | **Top-left** (`0,0` = northwest corner of the atlas frame) |
| **x** | West → east (higher = farther east) |
| **y** | North → south (higher = farther south) |
| **Mainland feel** | Wabet west · Nauw north-east · Sorel south / south-east · Veloria in north-west Nauw |

These are **dashboard atlas pins**, not surveyed kilometres. Distances and road lengths stay in [Roads of F432](roads-of-f432.md) and [F432 span and travel distances](../rules/f432-span-and-travel-distances.md).

### How to read a hub row

| Column | Meaning |
| --- | --- |
| **x, y** | Pin for map drawing |
| **Job** | Why travelers aim here |
| **Faction tone** | Everyday manners majority (pockets always exist) |
| **Road / water** | Corridor the place serves |

---

## Global Lore

### 1. Macro regions (draw these first)

| Region | Seat on map | Job | Faction picture | Polygon (registry, closed) |
| --- | --- | --- | --- | --- |
| **[Wabet](../regions/wabet.md)** | Full west | Chosen calm: wilderness, fruit source, silence manners | Three home areas: Keepers (Aelwyn), Stewards (Verdant), Weavers (Lumira / coasts / isles) | `(8,14) (38,12) (40,48) (38,78) (28,80) (12,68) (6,42) → (8,14)` |
| **[Nauw](../regions/nauw.md)** | North-east / trade heart | Crowded heart: markets, rings, gates, fruit hunger | Stewards majority; Witnesses in Brindle; every faction in Veloria | `(38,12) (62,8) (88,12) (94,28) (90,42) (40,42) → (38,12)` |
| **[Sorel](../regions/sorel.md)** | South / south-east | Second beginning: exile roads, salvage, Freebands | Keepers (Hearthvale), Makers (Driftfall); mixed Flagweek / Second Crossing | `(40,42) (90,42) (92,48) (88,68) (72,82) (48,86) (38,78) → (40,42)` |

**Veloria City** sits inside Nauw at **(58, 24)** in the [Velorian Basin](../regions/velorian-basin.md) **(58, 28)**—every faction, Ring Council, not a fourth macro region.

### 2. Faction home territories (tone, not hard borders)

| Home area | Approx pin | Primary faction | Notes for the map |
| --- | --- | --- | --- |
| [Aelwyn Canopy](../regions/aelwyn-canopy.md) | 20, 22 | Keepers of the Last Warmth | North Wabet canopy |
| [Verdant Reach](../regions/verdant-reach.md) | 24, 44 | Stewards of the Living Ground | Orchard heart; Fruit Road start |
| [Lumira Sands](../regions/lumira-sands.md) | 24, 72 | Weavers of the Hearttide | South Wabet dunes + hush |
| [Isle of Calareth](../regions/isle-of-calareth.md) | 40, 57 | Weavers | Isle polygon on registry; Hallow Bay 40, 56 |
| [Songripe Isles](../regions/songripe-isles.md) | 4, 52 | Weavers | Far-west islet chain |
| [Brindle March](../regions/brindle-march.md) | 50, 34 | Witnesses of Recurrence | Nauw middle corridor |
| [Glasswater Fields](../regions/glasswater-fields.md) | 66, 34 | Stewards (+ Weavers) | East Nauw farm calm |
| [Nauw Outer Rim Seas](../regions/nauw-outer-rim-seas.md) | 72, 10 | Stewards (+ Weavers; Keepers at Cinder Nook) | North coast / raft rings |
| [Hearthvale](../regions/hearthvale.md) | 50, 54 | Keepers of the Last Warmth | West Sorel rebuild |
| [Driftfall](../regions/driftfall.md) | 72, 70 | Makers of the Unfinished | East Sorel salvage |
| [Flagweek Strip](../regions/flagweek-strip.md) | 58, 60 | Mixed Makers / Keepers | Contested middle Sorel |
| [Secondfire](../regions/secondfire.md) | 48, 58 | Makers (inside Keeper country) | Kiln town exception |
| [Long Gate](../regions/long-gate.md) | 48.5, 46 | Shared (unowned) | Witnesses north mouth; Keepers south |
| [Westfold Toll](../regions/westfold-toll.md) | 40, 50 | No faction | Wabet ↔ Hearthvale border |
| [Averra Isle](../regions/averra-isle.md) | 54, 44 | Unknown (on purpose) | Keep obscure; no tourist hub district |
| Veloria rings / core | 58, 24 | Every faction | Seekers strongest at core approaches; Readers small pockets |

Banner plate: [Faction Banners of F432](../artworks/faction-banners-of-f432.md).

### 3. Famous roads (midpoint pins)

Draw corridors through these midpoints; ends are the hubs in §4.

| Road | Runs (plain) | Mid pin | Main users |
| --- | --- | --- | --- |
| [Eastbound Fruit Road](../regions/eastbound-fruit-road.md) | Verdant → Brindle / Basin / Veloria | 42, 38 | Stewards |
| [The Concord Road](../regions/the-concord-road.md) | Basin → Glasswater → Outer Rim | 66, 22 | Stewards |
| [The Ember Thread](../regions/the-ember-thread.md) | Aelwyn → Verdant → Westfold → Hearthvale | 32, 47 | Keepers |
| [The Canopy Road](../regions/the-canopy-road.md) | Aelwyn → Green Garden → Fruit Road | 33, 28 | Keepers |
| [The Ledger Road](../regions/the-ledger-road.md) | Veloria → Span → Brindle → Long Gate N | 50, 38 | Witnesses |
| [The Exile Road](../regions/the-exile-road.md) | Long Gate → Emberslope → First-Bowl | 47, 47 | No faction (exiles) |
| [The Turncloth Road](../regions/the-turncloth-road.md) | Hearthvale → Flagweek → Claimscar → Driftfall | 63, 63 | Makers / Keepers (contested) |
| [The Kilnway](../regions/the-kilnway.md) | Hearthvale → Secondfire | 47, 56.5 | Makers |
| [The Unlit Way](../regions/the-unlit-way.md) | Claimscar → Good Trade → Salt Ledger | 76, 65 | Unknown factions |
| [Saltwhisper Road](../regions/saltwhisper-road.md) | Across Lumira | 28, 64 | Weavers |
| [The Tidewalk](../regions/the-tidewalk.md) | Lumira → Ribbon → Open Hand / Fruit | 33, 52 | Weavers |
| [The Hearttide Lane](../regions/the-hearttide-lane.md) | Songripe ↔ Calareth ↔ Lumira coast (sea) | 6, 66 | Weavers |
| [The Core Way](../regions/the-core-way.md) | DEB Gate → rings → core | 58.8, 24.8 | Seekers |
| [Long Gate](../regions/long-gate.md) | Nauw ↔ Hearthvale span | 48.5, 46 | Shared |
| [Westfold Toll](../regions/westfold-toll.md) | Hearthvale ↔ Wabet | 40, 50 | No faction |

Full road table: [Roads of F432](roads-of-f432.md).

### 4. Traveler hubs (draw as settlement dots)

Settlement-scale stops. Detail: linked region files. Purpose list: [Traveler Hubs of F432](traveler-hubs-of-f432.md).

#### Veloria City / Basin (Nauw)

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Veloria City](../regions/veloria-city.md) | 58 | 24 | Capital destination | Every faction | All roads end |
| [DEB Gate of Veloria](../regions/deb-gate-of-veloria.md) | 56 | 23 | Gate clearance | Stewards | Core Way start |
| [Hostward Hall](../regions/hostward-hall.md) | 56.5 | 23.5 | Arrival soup / lodging | Stewards (all pass) | Outer ring |
| [Softfruit Table Hall](../regions/softfruit-table-hall.md) | 58 | 24.5 | Joy / shared table | Stewards host; all sit | City |
| [Softfruit Ladle Court](../regions/softfruit-ladle-court.md) | 58.2 | 24.7 | Outdoor ladle yard | Stewards host | Beside hall |
| [Twopass Hall](../regions/twopass-hall.md) | 57.5 | 25 | Open ledger | Witnesses | Second ring |
| [Ringwash Baths](../regions/ringwash-baths.md) | 57.8 | 25.2 | Wash / soft gossip | Mixed | Second ring |
| [Calibration Row](../regions/calibration-row.md) | 57 | 26 | Measure / Operator spill | Mixed craft | Third ring |
| [Basin Master Resonance Yard](../regions/basin-master-resonance-yard.md) | 57 | 26.5 | Resonance foundation train | Stewards / Seekers watch | Near Row |
| [The Seamyards](../regions/the-seamyards.md) | 57.2 | 26.8 | Maker mend / scaffold | Makers | Third ring |
| [The Lattice Court](../regions/the-lattice-court.md) | 58.5 | 24.2 | Seeker consult | Seekers | Core seam |
| [Farstock](../regions/farstock.md) | 56.4 | 25.6 | Outer-ring goods | Stewards / Makers | Outer ring |
| [Mercer Shed](../regions/mercer-shed.md) | 60.2 | 28.3 | Distribution shed | Stewards / Makers | Basin edge |

#### Brindle / Ledger / Long Gate north

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Brindle March](../regions/brindle-march.md) | 50 | 34 | Witness home corridor | Witnesses | Ledger / Fruit |
| [Brindle Thank-You Lean](../regions/brindle-thank-you-lean.md) | 50 | 35 | Load-share chalk | Witnesses | March |
| [Span Toll](../regions/span-toll.md) | 52 | 30 | Toll / fruit-rank | Witnesses | Ledger / Fruit |
| [The Copy Stones](../regions/the-copy-stones.md) | 50.5 | 36.5 | Milestone copy desk | Witnesses | Ledger MID |
| [Long Gate North Mouth](../regions/long-gate-north-mouth.md) | 48 | 42 | Exile book / last Nauw | Witnesses | Ledger → Gate |
| [Long Gate](../regions/long-gate.md) | 48.5 | 46 | Span threshold | Shared | Nauw ↔ Sorel |
| [Long Gate Rest Niche](../regions/long-gate-rest-niche.md) | 48.5 | 45 | Unowned rest niches | Shared | On span |

#### Concord / Glasswater / Outer Rim (shore)

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Tubehold](../regions/tubehold.md) | 68 | 32 | Dam town MID | Stewards | Concord |
| [Redmile Bell Rest](../regions/redmile-bell-rest.md) | 69 | 22 | Bell convoy MID | Stewards | Concord redmile |
| [Hollowmere](../regions/hollowmere.md) | 70 | 14 | Loft-hail shore END | Stewards / Weavers | Concord / Rim |
| [Cinder Nook](../regions/cinder-nook.md) | 64 | 16 | Smoke-rack shore pocket | Keepers | Outer Rim |
| [Rim-Rest](../regions/rim-rest.md) | 76 | 15 | Raft rings | Stewards / Unknown | Outer Rim |
| [Ferrylie Joke Pier](../regions/ferrylie-joke-pier.md) | 72 | 12 | Joke-ferry pier (local boats) | Stewards | Rim |

#### Wabet — Verdant / Fruit / Ember

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Verdant Muster Yard](../regions/verdant-muster-yard.md) | 26 | 42 | Orchard muster END | Stewards | Fruit start |
| [Fruit-Road Waystation Seven](../regions/fruit-road-waystation-seven.md) | 34 | 40 | Convoy MID-west | Keepers run; Steward convoys | Fruit |
| [Open Hand Way](../regions/open-hand-way.md) | 36 | 40 | Reciprocity stop | Stewards / Keepers | Fruit / Tidewalk join |
| [Fruit-Road East Lean](../regions/fruit-road-east-lean.md) | 46 | 34 | Convoy MID-east | Stewards / Witnesses | Fruit → Span |
| [Tinlight Lodge](../regions/tinlight-lodge.md) | 30.5 | 46.5 | Coal relay MID | Keepers on Steward ground | Ember Thread |
| [Westfold Toll](../regions/westfold-toll.md) | 40 | 50 | Border crossing | No faction | Ember / Exile edge |

#### Wabet — Aelwyn / Canopy

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Softfall Path Junction](../regions/softfall-path-junction.md) | 22 | 26 | Seasonal path hub | Keepers | Canopy / Ember |
| [Canopy Road Gate Lodge](../regions/canopy-road-gate-lodge.md) | 33 | 30 | Relief before Fruit join | Keepers | Canopy Road |

#### Wabet — Lumira / Tide / Hearttide (shore)

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Quiet Well](../regions/quiet-well.md) | 22 | 68 | Silence oasis (landmark-scale) | Weavers | Lumira |
| [Listening Heat Rest](../regions/listening-heat-rest.md) | 28 | 64 | Saltwhisper MID | Weavers | Saltwhisper |
| [Sallow Strand](../regions/sallow-strand.md) | 33 | 78.5 | Working shore hamlet | Weavers | Hearttide / Lumira coast |
| [Low Bell Cove](../regions/low-bell-cove.md) | 24 | 76.5 | Drift-ashore signal cove | Weavers | Lumira coast |
| [Ribbon Landing](../regions/ribbon-landing.md) | 38.5 | 55 | Boat wait for Calareth | Weavers (all wait) | Tidewalk |
| [Hallow Bay](../regions/hallow-bay.md) | 40 | 56 | Calareth guest shore | Weavers | Hearttide |
| [Bay-Ribbon Guest Hall](../regions/bay-ribbon-guest-hall.md) | 40.2 | 56.2 | Ribbon-law beds | Weavers | Hallow Bay |
| [Songripe Tide Pier](../regions/songripe-tide-pier.md) | 4 | 52 | Hearttide west END | Weavers | Hearttide Lane |
| [Hushline Posts](../regions/hushline-posts.md) | 34.5 | 78.8 | Local Lumira rod posts | Weavers / Steward fishers | Lumira shore |
| [West Wabet Peg Shore](../regions/west-wabet-peg-shore.md) | 7.5 | 48 | Local peg-hole fishing | Mixed Wabet | West shore |
| [Canopy North Peg Cove](../regions/canopy-north-peg-cove.md) | 16 | 13.2 | Local north cove fishing | Keepers | Aelwyn coast |

#### Sorel — Hearthvale / Exile / Kiln

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Long Gate South Mouth](../regions/long-gate-south-mouth.md) | 49 | 50 | Keeper welcome | Keepers | Gate → Exile |
| [Hearthvale](../regions/hearthvale.md) | 50 | 54 | Rebuild town | Keepers | Exile / Turncloth / Kiln |
| [Hearthvale First-Bowl Hall](../regions/hearthvale-first-bowl-hall.md) | 50.2 | 54.2 | First bowl / belonging | Keepers | Hearthvale |
| [Secondfire](../regions/secondfire.md) | 48 | 58 | Kiln remake | Makers | Kilnway |

#### Sorel — Turncloth / Driftfall / Unlit (shore east)

| Hub | x | y | Job | Faction tone | Corridor |
| --- | --- | --- | --- | --- | --- |
| [Second Crossing Yard](../regions/second-crossing-yard.md) | 60 | 58 | Contested rest | Makers / Keepers | Turncloth MID |
| [Flagweek Strip](../regions/flagweek-strip.md) | 58 | 60 | Allegiance market | Mixed | Turncloth |
| [Claimscar Yard](../regions/claimscar-yard.md) | 74 | 68 | Yard claim / cookfire | Makers | Turncloth / Unlit |
| [Driftfall](../regions/driftfall.md) | 72 | 70 | Salvage territory | Makers | East Sorel |
| [Driftfall Piers](../regions/driftfall-piers.md) | 72.5 | 71 | Salvage shore social | Makers | Shore |
| [No-Captain Hour Pier](../regions/no-captain-hour-pier.md) | 73 | 70.5 | Rank-pause pier | Makers | Shore |
| [Mountain of Majestic Good Trade](../regions/mountain-of-majestic-good-trade.md) | 70 | 64 | Quiet trade MID | Unknown | Unlit Way |
| [The Salt Ledger](../regions/the-salt-ledger.md) | 76 | 72 | Unlit endstop | Unknown / mixed | Unlit END |
| [Keel-Salt Quay](../regions/keel-salt-quay.md) | 74.2 | 71.8 | Driftfall fish quay | Makers / Steward fishers | Salvage shore |
| [Shelf-Inside Lines](../regions/shelf-inside-lines.md) | 72.2 | 81.2 | Local Saltjaw hand lines | Mixed | Inside shelf line |
| [Rim Fog Pegs](../regions/rim-fog-pegs.md) | 73.2 | 14.2 | Fog-day near-shore pegs | Stewards | Outer Rim |
| [Mirror Channel Stakes](../regions/mirror-channel-stakes.md) | 68.5 | 36.5 | Glasswater supper fishing | Stewards | Farm channels |

#### Averra (thin — do not densify)

| Place | x | y | Map note |
| --- | --- | --- | --- |
| [Averra Isle](../regions/averra-isle.md) | 54 | 44 | Offshore; faction unknown; no academy hub |

### 5. Suggested draw order for a proper map

1. Coast / mainland outline and isle polygons (Averra, Calareth, Songripe).  
2. Macro fills: Wabet, Nauw, Sorel.  
3. Home-territory labels (faction tone).  
4. Road spines (Fruit, Concord, Ember, Canopy, Ledger, Exile, Turncloth, Kilnway, Unlit, Saltwhisper, Tidewalk, Hearttide sea).  
5. Hub dots from §4 (larger for Veloria, Driftfall, Hearthvale, Hollowmere, Verdant Muster).  
6. Gate / toll special marks: DEB, Span, Long Gate, Westfold.  
7. Optional landmarks later (Quiet Well, Glasswake Rock, Rope Tree, Copy Stones already listed where they serve routes).

### 6. Who leads where (map labels, short)

| Place | Leader / body | Main faction of place |
| --- | --- | --- |
| Nauw | Serik Dovant / Nauw Concord | Stewards |
| Veloria City | Oriven Tal / Ring Council | Every faction |
| Verdant Reach | Maes Thorn | Stewards |
| Aelwyn Canopy | Oryn Pell | Keepers |
| Lumira Sands | Iskar Lüm / Silent Dune Keep | Weavers |
| Isle of Calareth | Coris Vale / Calareth Watch | Weavers |
| Brindle March | Bren Holloway | Witnesses |
| Hearthvale | Alwen Rusk | Keepers |
| Driftfall | Vexra Coil | Makers |
| Claimscar Yard | Garen Scar | Makers |
| Flagweek Strip | Mir Weekly | Mixed / no single faction |
| Long Gate | None (shared) | Witnesses N / Keepers S |

Full table: [F432 Faction Distribution of Dias](f432-faction-distribution-of-dias.md) — Who Leads Where.

### 7. Soft limits for the drawn map

- No road or pier is a **band ferry**. Local boats only (Hearttide, Rim, Calareth windows).  
- Do not invent Averra ownership or a Readers capital.  
- Unknown-faction ground (Unlit Way, raft rings) stays unmarked by the six banners.  
- Coordinates may be refined in `map-registry.yaml`; update this catalog in the same change when pins move.

## Notes

This catalog is for **map making and journey planning**. Operational hub loops live in each region file. If a pin and a prose distance disagree, prefer the road entries for travel time and the registry for relative placement—then reconcile deliberately.
