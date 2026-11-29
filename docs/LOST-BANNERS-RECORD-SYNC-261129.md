# Lost Banners record synchronization — 261129

Replacement files only. Extract into Cador-Table-Roller repository root after prior supplements. No ID counters or software changed. Based on the following archives in this order, plus the standalone corrected L-WB-007 (not replaced here):

- Eccentric-East-JSON-Records-261128.zip
- Eccentric-East-Illithid-Plot-and-Rumors-261128.zip
- Eccentric-East-Illithid-NPCs-and-Plot-Updates-261128.zip
- Eccentric-East-Location-Records-261129.zip
- Eccentric-East-Location-Corrections-261129.zip
- Eccentric-East-Secondary-Settlement-Records-261129.zip
- Eccentric-East-Secondary-Settlement-Plot-Job-Rumor-Updates-261129.zip
- Eccentric-East-Secondary-Settlement-Location-Backreferences-261129.zip
- Eccentric-East-Non-Settler-Location-Records-261129.zip
- Eccentric-East-Non-Settler-Record-Sync-261129.zip
- Eccentric-East-Lost-Banners-Hideout-Records-261129.zip

## Scope and decisions

- Six commanders: customary bases appended to current_location; previous operating regions retained. Cold Muster is intermittent, not a conventional permanent headquarters.
- Plot related_records only; P-010 included because its existing objectives explicitly name both Crowbar Company and Hollow Regiment. Pike's Yard is contextual only in P-001 and P-005. No new faction roles, plot progression, or developments.
- Job and rumor related_locations only: DM cross-references to possible destinations or relevant faction bases, not established locations of the events. All posting, objective, rumor, first_lead, employer and truth fields are unchanged. J-BV-016 has Rourke among candidate NPCs; its link is optional. R-TH-016 still refers directly to the Tattered Standard; R-BV-22 does not establish a sighting at Cold Muster. The Lost Ballantyre Payroll and Ferryman's Last Passage are not linked: no established connection to Blackwake headquarters.
- The Ragged Spur and Tattered Standard receive reciprocal references. Six approved hideout records have their proposal status and source references updated, reciprocal job/rumor links supplemented, and P-010 linked to Pike's Yard and Cold Muster. All original locations, lore, and established coordinates remain intact. New hideout coordinates remain empty.
- User-confirmed Legendarium additions are referenced without claiming a page number from an unavailable revised export. No Handbook or Player Guide edits needed. Local repository edits after these source archives must be reconciled before overwriting.

## Manifest

| ID | Name | Modified fields |
|---|---|---|
| J-BV-001 | MINERS TRAPPED! | related_locations |
| J-BV-002 | SIX TRAVELERS MISSING! | related_locations |
| J-BV-008 | BRIDGE BLASTED! | related_locations |
| J-BV-012 | PALE SOLDIERS ON THE RIDGE! | related_locations |
| J-BV-014 | WANTED: ASH-GREY KNIGHT! | related_locations |
| J-BV-016 | PAYROLL RIDERS NEEDED! | related_locations |
| J-RV-001 | WANTED! | related_locations |
| J-RV-008 | MISSING DROVERS! | related_locations |
| J-RV-013 | STAGECOACH OVERDUE! | related_locations |
| J-RV-018 | WITNESS NEEDS SAFE PASSAGE! | related_locations |
| J-TH-007 | MARQUESSA THREATENED! | related_locations |
| J-TH-008 | WINTER VILLAGE UNDER WARRANT! | related_locations |
| J-TH-009 | COURIER WANTED, NO QUESTIONS! | related_locations |
| J-TH-016 | ASH-GREY KNIGHT WANTED! | related_locations |
| J-TH-018 | FOREMAN MISSING! | related_locations |
| J-TH-020 | OLD NORTHERN BANNER RAISED! | related_locations |
| J-WB-002 | RIVER GUARDS WANTED! | related_locations |
| J-WB-003 | SMITHS SEEK THE SOURCE! | related_locations |
| J-WB-005 | STRONGBOX ESCORT! | related_locations |
| J-WB-008 | FERRYMAN MISSING! | related_locations |
| J-WB-014 | WANTED: THE FERRYMAN! | related_locations |
| J-WB-020 | MISSING KEELBOAT! | related_locations |
| L-BV-012 | Pike's Yard | related_plots, record_status, source_reference |
| L-BV-013 | Cold Muster | related_plots, record_status, source_reference |
| L-RV-005 | The Ragged Spur | related_records |
| L-RV-013 | Long Corral | related_records, record_status, source_reference |
| L-TH-003 | The Tattered Standard | related_records |
| L-TH-011 | Standfast | related_records, record_status, source_reference |
| L-TH-012 | Last Vigil | record_status, source_reference |
| L-WB-011 | Slackwater | related_records, record_status, source_reference |
| N-030 | Edric Vale | current_location |
| N-031 | Sabine Rourke | current_location |
| N-032 | Rellan Strake | current_location |
| N-033 | Bennet Pike | current_location |
| N-034 | Ysabet Crowthorne | current_location |
| N-035 | Merek Thorne | current_location |
| P-001 | The Iron Price | related_records |
| P-003 | The Bloodwood Concession | related_records |
| P-004 | The War of the Waters | related_records |
| P-005 | The Market in Flesh | related_records |
| P-006 | The Banner Unfurled | related_records |
| P-008 | The Frog King's Tribute | related_records |
| P-010 | The Breaking of the Anvil | related_records |
| P-011 | The Unseen Harvest | related_records |
| R-BV-22 | The Soldiers with No Fires | related_locations |
| R-TH-016 | The Last Colours' Burial Ground | related_locations |
