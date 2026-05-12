---
name: scaffold
description: >
  Initialises a new Elder Brain — the DM's personal Git-backed content repository — by
  interviewing the DM about their Campaign Setting and first Campaign, then generating the
  full directory structure with a CONTEXT.md and placeholder README files. Use when a DM is
  setting up their Elder Brain for the first time or adding a brand-new Campaign Setting to an
  existing one. Running this Skill produces a clean, navigable repository structure that all
  downstream elder-brain-os Skills (Prep, Recap, World Building, Player Aids) expect to find.
  Do not run this Skill inside the elder-brain-os repository itself — it targets the DM's
  separate Elder Brain repository.
---

# Scaffold

## Quick start

Interviews the DM for a Campaign Setting name, type, and first Campaign name, then generates
the full Elder Brain directory structure with `CONTEXT.md` and per-directory `README.md`
placeholders.

---

## Interview

**Ask the DM all three questions before generating anything.** Do not proceed until you have
confirmed answers.

1. **Campaign Setting name** — What is the name of this Campaign Setting?
   _(Examples: "Ravenloft", "Forgotten Realms", "The Shattered Expanse")_

2. **Campaign Setting type** — Is this a published Module or a homebrew Campaign Setting?
   _(Answer: "published" or "homebrew")_

3. **First Campaign name** — What is the name of the first Campaign you will run in this
   Campaign Setting?
   _(Examples: "Curse of Strahd", "The Sunken City Arc")_

From the answers, derive two slugs using lowercase kebab-case (replace spaces and special
characters with hyphens, strip punctuation):

- `{setting-slug}` — derived from the Campaign Setting name
  _(e.g., "Ravenloft" → `ravenloft`, "The Shattered Expanse" → `the-shattered-expanse`)_
- `{campaign-slug}` — derived from the Campaign name
  _(e.g., "Curse of Strahd" → `curse-of-strahd`)_

Confirm the two derived slugs with the DM before generating files.

---

## What to generate

Create the following directory tree. Every path is relative to the Elder Brain repository root
(the directory the DM is working in, **not** the elder-brain-os Skills library).

```
elder-brain/
├── CONTEXT.md
└── campaign-settings/
    └── {setting-slug}/
        ├── README.md
        ├── npcs/
        │   └── README.md
        ├── locations/
        │   └── README.md
        ├── factions/
        │   └── README.md
        ├── lore/
        │   └── README.md
        └── campaigns/
            └── {campaign-slug}/
                ├── README.md
                ├── pcs/
                │   └── README.md
                ├── sessions/
                │   └── README.md
                ├── snapshots/
                │   └── README.md
                └── raw/
                    └── README.md
```

Use the exact `CONTEXT.md` content from the **CONTEXT.md template** section below.
Use the exact `README.md` content from the **Directory README templates** section below,
substituting the DM's actual Campaign Setting name, Campaign name, and slugs wherever
placeholders appear.

Do **not** create any other files, dotfiles, or system artifacts.

---

## CONTEXT.md template

Place this file at `elder-brain/CONTEXT.md`. Substitute `{Setting Name}` with the DM's
Campaign Setting name, `{Campaign Setting type}` with "published Module" or "homebrew", and
`{Campaign Name}` with the first Campaign name.

```markdown
# Elder Brain

This is my personal Elder Brain — a Git-backed content repository for Dungeon Masters, scaffolded
by the elder-brain-os Skills library. It stores my Campaign Settings, Campaigns, NPCs, Locations,
Factions, Lore, Session recaps, World Snapshots, and all Raw Content waiting for Ingestion.

The Elder Brain is DM-only. Players receive Handouts; they do not have access to this repository.

## Current Contents

- **Campaign Setting:** {Setting Name} ({Campaign Setting type})
- **First Campaign:** {Campaign Name}

## Language

This repository uses the elder-brain-os domain vocabulary. All contributors (human and AI) must
use these terms exactly as defined.

### Core Terms

**Campaign Setting** — The fictional setting in which Campaigns take place (e.g., Ravenloft,
Forgotten Realms, or a homebrew world). Not "world", not "setting" alone.

**Campaign** — A story arc run within a Campaign Setting, consisting of multiple Sessions.
Not "adventure" or "storyline".

**Session** — One D&D game night. Not an AI agent session; never use this term for tooling
sessions.

**Story Arc** — The DM's intended narrative trajectory for a Campaign.

**Encounter** — A specific planned event within a Session, tied to a Location.

**Module** — A published D&D sourcebook. Never a software module.

**NPC** (Non-Player Character) — Controlled by the DM. Has exactly one Quirk and zero or more
Secrets.

**PC** (Player Character) — Controlled by a player. The DM tracks narrative ownership, not stats.

**Party** — The group of PCs adventuring together in a Campaign.

**Quirk** — A visibly perceivable NPC trait players always have access to, no roll required.

**Secret** — A story element known to the DM but not yet revealed to the Party.

**Location** — Any named place at any scale. Recursive: a Location can contain child Locations.

**Faction** — A group of NPCs with shared goals and standing in the Campaign Setting.

**Lore** — Historical or background knowledge about the Campaign Setting. A first-class entity;
may be anchored to a Location, NPC, or Faction, or exist independently.

**Campaign History** — The append-only collection of Session recaps and notes that serves as the
source of truth for how the Campaign Setting has evolved. Entries are never mutated; new entries
reflect changes.

**World Snapshot** — A per-entity derived document representing the current state of an NPC,
Location, Faction, or PC. Built by replaying Campaign History. Never edited directly — always
regenerated.

**Raw Content** — Unstructured source material (markdown, scanned notes, Module text) dropped
into `raw/` for Ingestion.

**Ingestion** — The process of parsing Raw Content into structured knowledge base entries.

**Session Prep Brief** — The cheat-sheet output of a Prep Skill workflow.

**Handout** — A formatted, player-facing document generated by a Player Aid Skill.

**Elder Brain** — This repository. The DM's personal content store.

**elder-brain-os** — The Skills library repository. Not this repository.

**Skill** — A markdown context file loaded into an AI agent's context window to shape its
behaviour for a specific DM task.

## Relationships

- A **Campaign Setting** hosts one or many **Campaigns**.
- A **Campaign** consists of many **Sessions** and has one intended **Story Arc**.
- A **Session** contains one or many **Encounters** at one or many **Locations**.
- A **Location** can contain zero or many child **Locations**.
- An **NPC** belongs to a **Campaign Setting**; its state is shaped by **Campaign** events; it
  may belong to one or more **Factions**.
- A **PC** belongs to a **Campaign**; their backstory is anchored in the **Campaign Setting**.
- Every **NPC** has exactly one **Quirk** and zero or more **Secrets**.
- A **Secret** can belong to an **NPC**, **Location**, **Story Arc**, **PC**, or **Lore** entry.
- **Lore** can be anchored to a **Location**, **NPC**, or **Faction**, or exist independently.
- A **World Snapshot** is derived from **Campaign History** and is never edited directly.
- **Skills** operate on **Campaign History** and **World Snapshots** as context.
- **Raw Content** is transformed into structured knowledge base entries via **Ingestion**.

## Conventions

- File names use lowercase kebab-case slugs (e.g., `strahd-von-zarovich.md`, `village-of-barovia.md`).
- Campaign History entries are append-only — create new files, never edit existing ones.
- World Snapshots are derived — regenerate them via a Skill, do not edit them by hand.
- Raw Content lives in `raw/` until it has been processed by Ingestion.
```

---

## Directory README templates

### `elder-brain/campaign-settings/{setting-slug}/README.md`

```markdown
# {Setting Name}

This directory contains all DM-owned content for the **{Setting Name}** Campaign Setting
({Campaign Setting type}). NPCs, Locations, Factions, and Lore that belong to the setting as a
whole live here, shared across all Campaigns run within it.

Each Campaign has its own subdirectory under `campaigns/`.

Naming convention: use lowercase kebab-case slugs (e.g., `strahd-von-zarovich.md`,
`castle-ravenloft.md`).
```

---

### `elder-brain/campaign-settings/{setting-slug}/npcs/README.md`

```markdown
# NPCs — {Setting Name}

One file per NPC in the **{Setting Name}** Campaign Setting. Each file documents the NPC's
Quirk (always visible to players, no roll required) and any Secrets (unrevealed story elements).

Naming convention: `{npc-slug}.md` (e.g., `strahd-von-zarovich.md`).

NPC state evolves as Campaign events occur; reflect changes by updating the NPC's World Snapshot
(under the relevant Campaign's `snapshots/` directory), not by editing Campaign History entries.
```

---

### `elder-brain/campaign-settings/{setting-slug}/locations/README.md`

```markdown
# Locations — {Setting Name}

One file per named Location in the **{Setting Name}** Campaign Setting. Locations are recursive —
a Location can contain child Locations (e.g., a city file can reference district files).

Naming convention: `{location-slug}.md` (e.g., `village-of-barovia.md`, `castle-ravenloft.md`).

Include any Secrets and Lore anchored to the Location. Well-known Lore is player-accessible;
obscure Lore requires investigation.
```

---

### `elder-brain/campaign-settings/{setting-slug}/factions/README.md`

```markdown
# Factions — {Setting Name}

One file per Faction in the **{Setting Name}** Campaign Setting. A Faction is a group of NPCs
with shared goals and collective standing in the setting.

Naming convention: `{faction-slug}.md` (e.g., `order-of-the-silver-dragon.md`).

Track the Faction's current relationship with the Party in the relevant Campaign's World
Snapshots, not here.
```

---

### `elder-brain/campaign-settings/{setting-slug}/lore/README.md`

```markdown
# Lore — {Setting Name}

Historical and background knowledge about the **{Setting Name}** Campaign Setting. Lore can stand
alone or be anchored to a Location, NPC, or Faction.

Naming convention: `{lore-slug}.md` (e.g., `fall-of-the-amber-temple.md`).

Well-known Lore is available to any player. Obscure Lore requires investigation (a roll, a quest,
a sage). Lore not yet revealed to the Party should be wrapped in a Secret.
```

---

### `elder-brain/campaign-settings/{setting-slug}/campaigns/{campaign-slug}/README.md`

```markdown
# {Campaign Name}

This Campaign is run within the **{Setting Name}** Campaign Setting. It consists of multiple
Sessions, each documented under `sessions/`, and has an intended Story Arc that shapes — but does
not rigidly determine — its progression.

Subdirectories:
- `pcs/` — Player Characters in this Campaign
- `sessions/` — Session recaps and notes (append-only Campaign History)
- `snapshots/` — World Snapshots derived from Campaign History
- `raw/` — Unstructured Raw Content waiting for Ingestion
```

---

### `elder-brain/campaign-settings/{setting-slug}/campaigns/{campaign-slug}/pcs/README.md`

```markdown
# PCs — {Campaign Name}

One file per Player Character in the **{Campaign Name}** Campaign. The DM tracks narrative
ownership — story elements, Secrets, and backstory implications — not stats (those belong to the
player).

Naming convention: `{pc-slug}.md` (e.g., `thorin-ironmantle.md`).
```

---

### `elder-brain/campaign-settings/{setting-slug}/campaigns/{campaign-slug}/sessions/README.md`

```markdown
# Sessions — {Campaign Name}

One file per Session in the **{Campaign Name}** Campaign. Sessions are the atomic units of
Campaign History and are **append-only** — create a new file for each Session recap; never edit
an existing Session file.

Naming convention: `session-{NNN}-{slug}.md` (e.g., `session-001-arrival-in-barovia.md`).

Session files feed the Recap Skill and form the source of truth for World Snapshots.
```

---

### `elder-brain/campaign-settings/{setting-slug}/campaigns/{campaign-slug}/snapshots/README.md`

```markdown
# World Snapshots — {Campaign Name}

Per-entity derived documents representing the current state of NPCs, Locations, Factions, and
PCs in the **{Campaign Name}** Campaign. World Snapshots are built by replaying Campaign History
via a Skill — never edit them directly.

Naming convention: `{entity-slug}.md` (e.g., `strahd-von-zarovich.md`, `village-of-barovia.md`).

Regenerate a Snapshot after each Session to keep it current. Downstream Skills (Prep, Player
Aids) read Snapshots rather than replaying all Campaign History.
```

---

### `elder-brain/campaign-settings/{setting-slug}/campaigns/{campaign-slug}/raw/README.md`

```markdown
# Raw Content — {Campaign Name}

Unstructured source material for the **{Campaign Name}** Campaign: Module text converted to
markdown, scanned DM notes, external sourcebook excerpts, or any other content not yet structured
into the knowledge base.

Drop files here freely. Run the Ingestion Skill to parse Raw Content into Campaign History
entries, NPC profiles, Location notes, and Lore.

Naming convention: any descriptive name is fine — Raw Content is transient staging material.
```

---

## After generation

**HITL checkpoint — do not proceed until the DM has reviewed the output.** ✋

Once the files are created:

1. Show the DM the full generated file tree (e.g., with `find elder-brain -type f | sort`).
2. Ask the DM to confirm the structure looks correct and the slugs are right.
3. Remind them:
   - `CONTEXT.md` is the vocabulary contract for all AI agents working in this Elder Brain.
   - Campaign History (sessions/) is **append-only** — never edit existing Session files.
   - World Snapshots (snapshots/) are **derived** — regenerate via a Skill, never hand-edit.
   - Raw Content (raw/) is a staging area — run Ingestion to promote it to structured knowledge.
4. Suggest next steps: run the World Building Skill to populate NPCs and Locations, or run the
   Prep Skill to generate a Session Prep Brief for the first Session.
