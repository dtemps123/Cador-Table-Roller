# Secondary settlement integration — 261129

25 replacement JSON records (8 plots, 10 jobs, 7 rumors). No new identifiers. No campaign events are advanced.

## Installation

From Cador-Table-Roller, review local changes first, then extract with unzip -o. Archive contains only replacement records and this README. Do not overwrite newer locally edited copies without merging.

## Scope

Plot: append potential intersections to adventure_intersections; append settlement IDs to related_records. Job: append optional DM-facing leads to objective; append settlement IDs to related_locations. Rumor: append optional leads to first_lead; append settlement IDs to related_locations. Existing player-facing wording, NPC lists, boards, circulation locations, sources, progression, statuses and other fields unchanged. Added related_locations IDs are candidate staging/lead sites, not necessarily the actual incident sites. NPC IDs are in the new notes, not the existing NPC pools. No new fixed employers, encounters, or underlying truths.

Source: approved settlement scaffolds and latest available JSON archives. The later illithid supplements take precedence for P-005, P-010, and P-011.

## Changed records

| ID | Title | Added settlement(s) | Source archive |
|---|---|---|---|
| P-001 | The Iron Price | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| P-002 | The Fencing of the Redwash | Hollis (L-RV-007) | Eccentric-East-JSON-Records-261128.zip |
| P-004 | The War of the Waters | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| P-005 | The Market in Flesh | Hollis (L-RV-007) | Eccentric-East-Illithid-NPCs-and-Plot-Updates-261128.zip |
| P-007 | The Price of the Long Road | Sixpence (L-BV-007), Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| P-008 | The Frog King's Tribute | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| P-010 | The Breaking of the Anvil | Sixpence (L-BV-007) | Eccentric-East-Illithid-NPCs-and-Plot-Updates-261128.zip |
| P-011 | The Unseen Harvest | Hollis (L-RV-007) | Eccentric-East-Illithid-Plot-and-Rumors-261128.zip |
| J-BV-001 | MINERS TRAPPED! | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-BV-010 | OLD GATE FOUND! | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-BV-011 | MINERS' MEETING TONIGHT! | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-BV-020 | SMOKE FROM A SEALED SHAFT! | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-RV-002 | STOLEN HERD! | Hollis (L-RV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-RV-004 | OLD TRAIL BLOCKED! | Hollis (L-RV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-RV-011 | HORSE FAIR PEACEKEEPERS! | Hollis (L-RV-007) | Eccentric-East-JSON-Records-261128.zip |
| J-WB-006 | CHANNEL CLOSED! | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| J-WB-007 | ROYAL INVITATION! | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| J-WB-008 | FERRYMAN MISSING! | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| R-BV-001 | The Singing Mine | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| R-BV-003 | The Golden Mule | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| R-BV-011 | The Blackpick King's Tomb | Sixpence (L-BV-007) | Eccentric-East-JSON-Records-261128.zip |
| R-RV-014 | The Last Camp of the Bannerless | Hollis (L-RV-007) | Eccentric-East-JSON-Records-261128.zip |
| R-WB-005 | The Crown of Mudcrown | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| R-WB-008 | The Reed King's Tomb | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |
| R-WB-015 | The Forgotten Lockworks | Dry Boots (L-WB-008) | Eccentric-East-JSON-Records-261128.zip |

## Validation

All 25 files round-trip as JSON; original keys, value types and IDs preserved. Exactly two fields per record were changed, by appending only. Added settlement and NPC IDs verified against the approved settlement archive. No files outside the requested record types, no counters, no software, and no document exports modified. Existing location and geography backreferences remain for separate synchronization. Local repository changes after the source archives are not available.
