# Deadfall Creek / Serevyn — record and table synchronization (261129)

Common name: Deadfall Creek. Elven name: Serevyn. Both denote the same tributary of the Storbruhn flowing through Thornhollow. Replaces the obsolete working name Alder Run.

Seven replacement files, using repository-relative paths. Six contain direct renames and one adds the canonical hydronym to the geographical reference. No new records, IDs, coordinates, table entries, or plot developments. Job and rumor text uses the Common name; the town region description and geographical reference document both names. The rumor title becomes The Witch of Deadfall Creek, preserving its existing ID and first lead. Table rows and dice ranges remain unchanged.

## Manifest
- `job-and-rumor-records/base-jobs/J-TH-013.json`: posting
- `job-and-rumor-records/base-jobs/J-TH-017.json`: posting
- `adventure-location-records/L-TH-000.json`: region_detail, points_of_interest, discovery
- `job-and-rumor-records/base-rumors/R-TH-015.json`: title, rumor
- `jobs-and-rumors-tables/job-board-thornhollow.json`: results
- `jobs-and-rumors-tables/rumor-mill-thornhollow.json`: results
- `lore-reference/geography.json`: source, features

## Source and validation

Merged the consolidated 261128 archive and subsequent location, illithid, secondary settlement, non-settler, and Lost Banners supplements through Lost-Banners-Record-Sync-261129; checked the standalone subterranean encounter table as well. No old-name matches remain in the merged JSON library after this patch. All seven JSON files parse, retain their top-level schema, and keep record IDs and coordinates unchanged. Job/rumor table results match the corresponding revised record text. Local repository edits not provided here are not audited.

The broader geography reference update (including the obsolete general coordinates status) remains deferred to final reconciliation; this patch only adds the new waterway and source note. No documents, map, software, or ID counters are modified.

Install from the repository root using `unzip -o ~/Downloads/Eccentric-East-Deadfall-Creek-Record-Sync-261129.zip`, then review `git diff`.
