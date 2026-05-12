---
name: stephen-king-editor
description: >
  Edits prose using principles from Stephen King's *On Writing*: cut adverbs,
  prefer active voice, choose strong specific verbs, and remove every unnecessary
  word. Works on any passage — NPC backstories, lore entries, location
  descriptions, session recaps — with no external knowledge base required. Use
  when you have a draft that needs to be tightened, made more vivid, and cut to
  equal or shorter length than the original. Outputs the revised text plus brief
  inline reasoning for significant changes.
---

# Stephen King Editor

## Quick start

Paste your prose and say: **"Edit this with the Stephen King Editor."**
The agent returns the revised passage followed by a short changelog.

## Workflow

1. **Read once for sense.** Understand what the passage is trying to do.
2. **Hunt adverbs.** Flag every -ly adverb. Either cut it or replace the verb
   with one strong enough to stand alone.
3. **Flip passive voice.** Find every "was/were + past participle" construction.
   Rewrite to put the actor first unless the actor is genuinely unknown.
4. **Strengthen verbs.** Replace weak verb + modifier combos with a single
   precise verb (e.g., *walked slowly* → *shuffled*).
5. **Cut throat-clearing.** Delete any sentence that warms up to the point
   without making it. Start where the action starts.
6. **Tighten sentences.** Remove every word that does no work. Read aloud — if
   you stumble, cut.
7. **Check pace via paragraphs.** Break long paragraphs to raise tension; let
   long ones breathe during reflection. Do not pad to restore length.
8. **Verify length.** The output must be ≤ the input in character count.
9. **Write the changelog.** For each significant change, one line:
   *Original phrase* → *revised phrase* — reason.

## Principles

| King's rule | Application |
|---|---|
| Adverbs are the road to hell | Cut or replace with a stronger verb |
| Active voice | Actor + verb + object — always |
| Show, don't tell | Concrete detail over emotional label |
| Strong verbs | One precise verb beats verb + adverb |
| Kill your darlings | No sentence survives just because you like it |
| No throat-clearing | First sentence must earn its place |
| Paragraphs = pace | Short = tension; long = reflection |

## Output format

```
[Edited passage — ≤ original length]

---
**Changes**
- "was struck by the arrow" → "the arrow struck him" — active, 2 words shorter
- "walked very slowly" → "shuffled" — stronger verb, eliminates adverb
- Removed opening sentence — throat-clearing; passage works without it
```

Only log changes that meaningfully affect meaning, voice, or structure.
Omit punctuation tweaks and whitespace fixes.

## Example

**Invocation**

> Edit this with the Stephen King Editor:
> "The village had been attacked by the raiders very suddenly, and the people
> were extremely frightened by what they witnessed that terrible night."

**Output**

Raiders hit the village without warning. The people who witnessed it never
forgot.

---
**Changes**
- "had been attacked by the raiders very suddenly" → "Raiders hit the village
  without warning" — active voice, cut 3 adverbs/qualifiers, stronger verb
- "were extremely frightened by what they witnessed" → "who witnessed it never
  forgot" — shows effect instead of labelling emotion; cuts "extremely"
- "that terrible night" → cut — "never forgot" carries the dread implicitly
