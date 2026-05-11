# Elder Brain content repository is separate from elder-brain-os

The DM's campaign content (Campaign Settings, Campaigns, NPCs, Sessions, World Snapshots, Campaign History) lives in a dedicated personal repository called the Elder Brain, not inside elder-brain-os. elder-brain-os is a distributable Skills library; the Elder Brain is the DM's private knowledge base.

We chose separation over a fork model (where the DM forks elder-brain-os and content lives alongside Skills) because: content and tooling have different lifecycles — the DM's world grows continuously while elder-brain-os Skills are updated and improved independently; a fork couples the DM's private campaign data to a public upstream, making updates and sharing difficult; and keeping the Elder Brain content-only means Skills in elder-brain-os can be improved and re-installed without touching the DM's data.

## Consequences

The DM operates out of two repositories: elder-brain-os (installed into their AI coding assistant as a Skills source) and their Elder Brain (where they do all their day-to-day work). The Scaffold Skill initializes the Elder Brain. Skills read from and write to the Elder Brain at invocation time.
