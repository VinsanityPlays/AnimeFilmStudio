# Production workflow

This page describes two things:

1. **AnimeFilmStudio's internal pipeline**: what the system itself implements and has tested.
2. **The current ZANSHIN workflow**: how the published channel is actually made, including outside contributors.

Each stage ends at a gate: either an owner approval or an automated check. Work doesn't advance past a failed gate.

## Current ZANSHIN workflow

| Stage | Who | Notes |
|---|---|---|
| Research, reference analysis, editorial guidelines | AnimeFilmStudio (Claude Code, research subagents) | Evidence reports and claim checks; techniques studied, never copied |
| Creative development and script refinement | Human director with ChatGPT | The narration is written for first-hearing comprehension |
| Claim check | AnimeFilmStudio | Every factual line is mapped to its source before voicing |
| Visual direction and generation prompts | Human director with ChatGPT | Based on a canonical character reference |
| Illustrations and visual assets | Magnific, operated by Claude in Spaces | Character-consistent; agent-run work goes through the spend guard |
| Narration | ElevenLabs | Run by the director; never sped up |
| Production planning and handover | AnimeFilmStudio | Storyboard, timing, reference artwork, acceptance criteria and gates, in a hashed package |
| Asset preparation, compositing, animation, word-level sync, sound design, **final render** | **Instinct**, an external AI production agent | Works from the supplied assets, narration and detailed assembly instructions |
| Quality review and approvals | Human director | At every important stage, including the final cut and publishing |

## Internal pipeline

```mermaid
flowchart LR
  A[Research and<br/>creative direction] --> B[Script and<br/>claim check]
  B --> G1{{Owner: script}}
  G1 --> C[Narration<br/>voice and master]
  C --> D[Word-level<br/>alignment]
  D --> E[Storyboard and<br/>timing file]
  E --> G2{{Owner: style<br/>and animatic}}
  G2 --> F[Asset generation<br/>behind spend guard]
  F --> H[Composition<br/>and render]
  H --> Q[Automated gates<br/>pacing · readability<br/>exposure · contrast]
  Q --> G3{{Owner: final cut}}
  G3 --> P[Publish]
  Q -. fail: add time<br/>or cut content .-> E
```

## Stages

| # | Stage | What happens | Output | Status |
|---|---|---|---|---|
| 1 | **Research and creative direction** | Agents study storytelling techniques (never copying characters, scripts, music or title cards) and gather scientific evidence. The owner chooses a direction from labelled options. | Concept directions, evidence report | ✅ |
| 2 | **Script and claim check** | The narration is written for first-hearing comprehension. Every factual line is mapped to the primary source that supports it. | Final narration, claim-check table | ✅ |
| 3 | **Narration** | A voice is generated from the approved text and assembled into a master. Speed is never increased to fit a duration. | WAV master and phrase timing | ✅ |
| 4 | **Alignment** | Word timestamps are extracted and reviewed. Corrected onsets are fingerprinted against the exact master audio. | Reviewed word-onset file | ✅ |
| 5 | **Storyboard and timing** | Each composition gets its layout, character, motion, text, sound, intent and acceptance criterion. It is exported as machine-readable events, with an asset inventory. | Storyboard, events JSON, inventory | ✅ |
| 6 | **Asset generation** | Images, clips and audio come from approved providers. Agent-run generation goes through the spend guard; manual runs by the director need explicit approval. A canonical character reference keeps the protagonist consistent. Transparent derivatives are produced for compositing. | Masters, alpha derivatives, masks | ✅ |
| 7 | **Composition and render** | An authored edit binds each visual cue to a spoken word. The compiler builds a manifest, and the renderer outputs the picture and a separate text matte. Tested on internal films and fixtures; for ZANSHIN, this stage is currently done by Instinct. | Picture MP4, matte MP4 | ✅ |
| 8 | **Verification** | Gates run before and after rendering (see [Safeguards](SAFEGUARDS.md)). Evidence is logged. | Gate reports, evidence entry | ✅ |
| 9 | **Review and publishing** | The owner reviews the cut. Passing technical gates is never treated as creative approval. | Published episode | ✅ |

## Narration synchronisation in detail (internal engine)

1. The approved master audio sets the timeline. The picture follows the voice, never the other way round.
2. Word timestamps are extracted and corrected by review. The correction file stores SHA-256 fingerprints of the master and of the timeline.
3. In the edit, a cue names a composition event and the word it belongs to, including which occurrence of a repeated word. A visual keeps its intended lead or lag relative to that word.
4. The compiler refuses to apply corrections if the audio fingerprint doesn't match, so a re-recorded line can't silently drift out of sync.
5. The compiler emits an audit of every referenced word, the bound cue offsets, the timing file used by the gates and the render manifest.

## Portable handover packages ✅

When an external agent such as Instinct produces part of an episode, the system builds a self-contained package. It holds the renderer, the gates, the corrected timing, the reference artwork and the acceptance criteria, with relative paths only and a hash for every file. The receiving side can verify the package before working on it.
