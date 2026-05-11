# Campaign History is append-only; World Snapshots are derived

Campaign History — the collection of Session recaps, NPC notes, Location notes, and story notes — is treated as an append-only event log. Entries are never edited or deleted; changes to entity state are expressed as new entries. World Snapshots are derived documents, regenerated from Campaign History when needed, that represent the current state of a specific entity.

This mirrors event sourcing in ledger systems: the log is the source of truth, and materialized views (Snapshots) are performance shortcuts. We chose this over a mutable-file model (where the DM just edits an NPC's markdown file in place) because: the history of how an entity changed is as valuable as its current state — a DM needs to know that the tavern keeper turned against the Party three sessions ago, not just that they're now hostile; it prevents silent loss of story context when things change; and it enables replaying the full story evolution when needed.

## Consequences

- Raw Session notes and recaps added to Campaign History are never modified after the fact
- If a DM adds new information about an NPC, it's a new entry in Campaign History — not an edit to the previous entry
- World Snapshots must be regenerated (via an Ingestion Skill) after significant new Campaign History is added; the Snapshot is a shortcut, not the source of truth
- Skills that need current entity state should read the Snapshot; Skills that need the full narrative arc should read Campaign History
