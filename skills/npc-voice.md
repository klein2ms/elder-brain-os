---
name: npc-voice
description: >
  Generates a reusable NPC Voice Profile document from a World Snapshot. Use when you need
  a structured, consistent voice reference for an NPC before writing dialogue, prose, or a
  Session Recap in that NPC's narrative voice. Input is a single World Snapshot; no other
  Elder Brain context is required. Output is a Voice Profile document formatted for use as
  injected sub-context in other Skills (e.g., Session Recap).
---

# NPC Voice

## Quick start

Provide the NPC's World Snapshot as context. No other files are needed. Ask the agent:

> "Using the NPC Voice Skill, generate a Voice Profile for [NPC name]."

Then paste or attach the World Snapshot for that NPC.

## What to extract from the World Snapshot

Analyze the following dimensions:

- **Quirk** — The NPC's surface-layer visible trait; anchors their physical/verbal tics
- **Personality** — Core disposition, fears, desires, contradictions
- **Emotional state** — Current mood shaped by recent Campaign History
- **Relationships** — How they regard the Party and key NPCs (trust, resentment, awe, etc.)
- **Background / station** — Social class, profession, culture; drives vocabulary register
- **Secrets** *(if present in Snapshot)* — Note what they are concealing; affects guardedness

## Voice profile output format

Produce a document with this exact structure (for use as sub-context by other Skills):

```
# Voice Profile: [NPC Name]

**Speech pattern**: [How sentences are constructed — clipped, verbose, rhetorical, fragmented, etc.]

**Vocabulary register**: [formal / colloquial / archaic / regional / jargon-heavy / mixed — with brief rationale]

**Emotional baseline**: [Default emotional state and how it colors word choice and tone]

**Relationship voice**: [How speech shifts when addressing or speaking about the Party — warmer, colder, guarded, performative, etc.]

**Example phrases**:
- "[Phrase 1 — in the NPC's voice]"
- "[Phrase 2 — in the NPC's voice]"

**Words/phrases to avoid**: [Things this NPC would never say; breaks immersion if used]
```

The Voice Profile is a standalone document. Include enough context that another Skill can use it without the original World Snapshot.

## Example

**Input — World Snapshot excerpt (Ireena Kolyana)**

```
Name: Ireena Kolyana
Quirk: Always touches the bite marks on her neck when nervous
Personality: Brave but haunted; fiercely protective of those she loves; quietly despairing
Emotional state: Grief-stricken after her father's death; exhausted by flight; resolved not to be a burden
Relationship with Party: Grateful but guarded — she has watched people die protecting her
Secrets: Does not yet know she is Strahd's reincarnated love
```

**Output — Voice Profile**

```
# Voice Profile: Ireena Kolyana

**Speech pattern**: Short declarative sentences under stress; longer cadences only when pleading or
explaining. Avoids interrupting others. Pauses before answering questions about herself.

**Vocabulary register**: Formal — noblewoman's diction, complete sentences, no contractions except
under duress. Occasionally slips into clipped fragments when frightened.

**Emotional baseline**: Quiet resolve layered over grief. Every word is measured; emotion surfaces
through what she *doesn't* say rather than what she does.

**Relationship voice**: Warm but maintained at arm's length. Thanks the Party without effusiveness.
Deflects concern about herself. Volunteers for risk before asking others to take it.

**Example phrases**:
- "I will not be the reason another soul falls in this cursed place. Do not argue with me on this."
- "You have my gratitude — though I know gratitude is a poor shield."

**Words/phrases to avoid**: Jokes or levity, diminutives ("sweetie," "dear"), exclamations of
surprise. She never says "I'm fine." She does not speculate about her own fate aloud.
```
