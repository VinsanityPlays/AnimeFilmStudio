# Provider-agnostic design and integration opportunities

> **Status: 📋 Hypothetical. Grok is not integrated into AnimeFilmStudio, and no integration has been built or tested.** This page shows only where an integration could fit, based on boundaries that already exist.

## Why the system is provider-agnostic

| Boundary | What crosses it | Why it helps |
|---|---|---|
| **Agent protocol** ✅ | Files, locks, handover fields, evidence entries | Any coding agent that can read and write the repository and follow the manual can join. Two different vendors' agents already work this way. |
| **Asset contract** ✅ | PNG with alpha, WAV masters, MP4 clips, listed in an inventory | The renderer and the gates don't care which model made an asset |
| **Timing contract** ✅ | One timing JSON per film | Picture, audio and checks are independent of the generation provider |
| **Spend boundary** ✅ | Agent-mediated paid calls pass the guard, the shared budget and the ledger | A new provider inherits the same approvals and cost accounting |
| **Review contract** ✅ | Storyboard acceptance criteria and gate reports | Any reviewer, human or model, checks against the same written criteria |

## Hypothetical integration opportunities

These are ideas, not commitments. They describe where a Grok product *could* plug into existing boundaries. They make no claim about any product's specific capabilities, and each one would need evaluation first.

| Idea | Where it would fit | Possible value | What would have to exist first |
|---|---|---|---|
| **Grok Build** as an additional engineering agent | Agent layer, under the same operating protocol | Another independent engineer or reviewer for tooling work | An entry in the operating manual and worktree registry; any paid tools routed through the spend guard |
| **Grok Imagine** as an asset provider | Behind the spend guard, feeding the asset inventory | Another image or video source, compared against the same acceptance criteria | A provider adapter that records cost in the ledger, and an explicit guard classification |
| **Grok Bot** as a conversational interface | The owner-facing layer | Status summaries and approval reminders in chat | Read-only access to state, and no ability to approve anything |
| **Multimodal models** for review | Verification layer, next to the deterministic gates | Advisory frame review against storyboard acceptance criteria | Outputs labelled as observations, never as approval |

## Design rule for any new provider

1. It is added behind the spend guard, with free and paid tools classified explicitly. Unknown tools require confirmation by default.
2. Its costs appear in the shared ledger.
3. Its outputs enter through the asset inventory and must pass the same gates.
4. It never gains authority over creative or budget decisions.
