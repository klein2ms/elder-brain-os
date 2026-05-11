# Markdown as the universal knowledge representation layer

Plain markdown files are the single knowledge representation format across the entire Elder Brain — Raw Content, Campaign History, World Snapshots, NPC profiles, Location notes, and Session Prep Briefs are all markdown. There is no database, no vector store, and no proprietary format. This was a deliberate choice over structured databases or note-taking tools (Obsidian, Notion): markdown is directly readable and writable by AI coding agents without a retrieval layer, it is natively Git-versionable so the DM gets full history and rollback, and it keeps the DM in full control of their data with no vendor lock-in. The trade-off is that querying across large knowledge bases requires either loading large context windows or a separate Ingestion step to generate World Snapshots — a performance cost accepted in exchange for simplicity and portability.

## Considered Options

- **Structured database (SQLite, Postgres):** Rich querying, but opaque to AI agents without an API layer; requires migrations; poor Git diff experience.
- **Obsidian vault:** Excellent UX for linking notes, but Obsidian-specific plugins create lock-in; graph features are unused by AI agents.
- **Vector store (ChromaDB, Pinecone):** Enables semantic search over large corpora, but requires infrastructure, embedding pipelines, and loses the human-readable/Git-versionable properties that make the Elder Brain DM-owned.

## Consequences

World Snapshots are the performance mitigation: rather than loading all Campaign History on every invocation, Skills load the relevant per-entity Snapshot. Ingestion Skills are responsible for keeping Snapshots current after new Raw Content is added.
