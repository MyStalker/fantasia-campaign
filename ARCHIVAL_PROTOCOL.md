# Archival & Recovery Protocol — Portia's Fantasia Campaign

> Workflow specification. The source of truth for fiction is confirmed DM canon and finalized RP exchanges, not this document or assistant drafts.

## Objective

Keep months-long roleplay resumable across ChatGPT conversations without pasting huge transcripts or polluting active context. Preserve established history, meaningful dialogue, mechanical outcomes, relationships, and secrets, while minimizing context loaded per turn.

## Layer A: Active checkpoint

**File:** [RP_ACTIVE_CONTEXT.md](RP_ACTIVE_CONTEXT.md)

Update after a confirmed exchange or significant scene transition, not after an unsent assistant draft. Keep it short and actionable:
- Exact latest **DM-sent final** and **Portia reply**, or concise quoted excerpts where long, with a precise chronicle pointer
- Current location, actors, environment, positions, dialogue, stakes, and pending decisions
- Relevant motivations and each character's available knowledge
- Confirmed HP, conditions, slots/resources, injuries, and time-sensitive effects where relevant
- Unresolved questions; mark unknowns explicitly

When scene changes, retire stale details instead of accumulating a giant running log.

## Layer B: Session chronicle

**Location:** Prefer `history/rp-session-YYYY-MM-DD.md` for new session records, or a suitably named scene file when actual session date is uncertain. Never invent an in-world date or a play date; record 'date not established' as needed.

Append confirmed events in chronological order. Include identifiers such as **DM sent (final)**, **Portia replied**, **roll/ruling**, and **consequences**. Preserve key lines of dialogue that affect later characterization and relationships. For long exchanges, keep a faithful summary plus pivotal dialogue rather than loading full transcripts by default.

Do not write a session as having occurred until actual finalized posts have been supplied. Apply the [DM/Ket confirmation rules](RP_PROTOCOL.md#when-the-dm-provides-posts), including verbatim retention when an unambiguous Ket-only reply confirms an unchanged draft. Keep unsent drafts, discarded alternatives, raw SillyTavern output, simulations, and planned encounters out of campaign history.

For a confirmed BATTLEBOARD exchange, record the handoff ID and covered event range with the chronicle entry. Use the ID to recover interrupted writes and avoid duplicate entries. Update the active checkpoint under the [shared BATTLEBOARD handoff protocol](BATTLEBOARD_PROTOCOL.md).

## Layer C: Persistent world canon

Edit existing focused files within `characters/`, `canon/`, `history/`, `quests/`, `mechanics/`, and `encounters/` as appropriate. Record durable facts, updated relationships, timeline milestones, significant decisions, rule changes, NPC motivations, and open threads. Keep DM-only secrets labeled and separate from text intended for Portia.

Use established repository organization and links in `README.md`. Avoid unnecessary rewrites and duplicate canon. Flag conflicts, retain relevant previous history, and obtain DM approval before substantial changes.

## Source authority

1. Explicit DM corrections / canon declarations.
2. DM's **final text actually sent** to Portia, and Portia's actual reply.
3. Confirmed dice and mechanic outcomes given by the DM.
4. Previously confirmed canonical repository records.
5. Uncertain recollections / ideas are labeled and never promoted to fact without approval.

A model-generated RP draft is **not canonical**, even if realistic or detailed. If the DM edits it, the revised sent text entirely replaces it as evidence.

## Update cadence and GitHub hygiene

- Read `README.md` and the relevant files before updates.
- Update the compact checkpoint promptly after meaningful confirmed turns; batch minor exchanges when safe.
- At scene breaks or important reveals, append the session chronicle and update any impacted persistent records.
- Keep commits small, coherent, and targeted; check current file content before editing.
- Do not quietly resolve disputed facts or rename canonical entities.
- After a successful GitHub write, report completion when useful; if permissions, commits, or merge requirements block the update, say so and keep a clear unsaved-changes summary.
- Never claim a write or merge has succeeded without confirmation.

## Recovering RP in another conversation

1. Read `README.md`, `RP_PROTOCOL.md`, and `RP_ACTIVE_CONTEXT.md`.
2. Follow the checkpoint's pointer to recent chronicle entries.
3. Retrieve only NPC, quest, rule, and scene files relevant to the current turn.
4. Find the last **DM-sent final** and last **Portia reply**.
5. Continue from the reply, checking unresolved mechanics or continuity gaps in brief OOC.
6. Never assume a planned boss encounter or an assistant draft already happened.

At the start of each RP session, fetch the current [prose](RP_PROTOCOL.md#prose-and-pacing) and [fusion](RP_PROTOCOL.md#sillytavern-dialogue-fusion) guidance, the active checkpoint, and relevant character records. Refresh when the DM reports a change or continuity requires verification. If GitHub is unavailable, use verified conversation context and the project instructions, and state any access limits that affect the work.

Avoid loading entire multi-month RP transcripts. Selectively fetch older history when needed.

## Special handling

- **Dice:** Store actual rolls and adjudicated outcomes, never fabricated ones.
- **Resources:** Update only from confirmed expenditures, heals, loot, conditions, and rests.
- **Potential changes:** Keep separate as proposed additions until approved.
- **Multiple simultaneous scenes:** Create a clearly labeled checkpoint for each if necessary; designate which is active before resuming.
- **Chronology unclear:** Preserve supplied order and mark ambiguity; do not invent connective events.

Related: [RP Protocol](RP_PROTOCOL.md), [Active RP Context](RP_ACTIVE_CONTEXT.md), [Archive Index](README.md).
