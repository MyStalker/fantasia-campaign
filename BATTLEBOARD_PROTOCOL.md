# BATTLEBOARD handoff protocol

BATTLEBOARD resolves Fantasia combat with the DM and keeps one board per encounter. Between player decisions, report brief mechanical results and accumulate DM-adjudicated events. When those actions are resolved and the next meaningful decision belongs to Ket, publish **one consolidated handoff** for the DM. Include everything newly resolved through that decision boundary, including the end of combat when applicable. Portia RP writes one player-facing draft from it. The DM reviews and sends the final post.

## Encounter startup

For the Hall of False Victories, follow the [Nightvale startup checklist](encounters/nightvale-professors-startup.md) to load the four combatants and reconcile current resources with the DM before initiative.

## Shared record

Use `encounters/BATTLEBOARD_HANDOFF.md` as the DM-only shared record. Keep a separate entry for each encounter, retaining its checkpoint and any open handoff when switching boards or chats. Save and verify each change in GitHub.

- **Encounter ID and board** — assign a unique, persistent Fantasia encounter ID and record its board ID. Reuse the mapping when resuming.
- **Handoff ID** — use `FANTASIA-<encounter>-H001` for the first handoff, then `H002` and so on within that encounter. Record the status and the preceding confirmed handoff ID (or none).
- **Source and coverage** — record the board revision checked, the exclusive starting cursor, and the inclusive last included mechanical event ID or log cursor. Use a stable, ordered event log scoped to the encounter. On the first handoff, start at the log's beginning. For a combat already narrated under the old workflow, establish the starting checkpoint with the DM from the board and archive before creating its first tracked handoff.
- **Payload** — include the confirmed event range in order, the current mechanical state and consequences, and the next decision for Ket. Keep proposals and hidden information clearly marked as DM-only. Player-facing text and images use only what Ket may know.
- **Encounter checkpoint** — retain the last confirmed handoff ID, its ending cursor, and its chronicle reference. A pending range starts exactly at that confirmed cursor. Account for every adjudicated event through the chosen boundary once, even when several events become one sentence. An empty range keeps the same cursor.

## State and retries

1. **Pending.** BATTLEBOARD saves the complete range at the decision boundary. Keep at most one unconfirmed handoff per encounter. Resolve missing or ambiguous log coverage with the DM before drafting. Verify the encounter, range, and current board revision before using the record. If the board changed, reconcile the range and state under the same ID before drafting. If a draft may already have been sent, establish what was sent before revising its coverage.
2. **Drafted.** On **Continue from BATTLEBOARD**, Portia RP follows the [RP protocol](RP_PROTOCOL.md#battleboard-and-combat-handoff) and records the exact provisional draft with its handoff ID, revision, and range so it can be recovered. A retry with the same inputs returns the existing draft. A requested revision or reconciled unsent draft uses the same ID. Drafting leaves the confirmation checkpoint unchanged.
3. **Confirmed.** Apply the [DM/Ket rules](RP_PROTOCOL.md#when-the-dm-provides-posts). Paired `DM:` and `Ket:` supply the exact sent post and actual reply. `Ket:` alone confirms the exact unchanged draft only when its reference is unambiguous. Ask the DM when the handoff identity, sent text, or mechanical coverage is unclear. If a sent edit changes which events were covered, reconcile with the DM and advance only through the verified contiguous range. Preserve the remaining events for the next handoff. Archive the exchange under this handoff ID, then mark it Confirmed and advance the checkpoint to its ending cursor. Only then allocate the next ID.

Read the latest shared record before every write and use its current file version. On a write conflict, reload and reconcile before retrying. After an interrupted confirmation, look up the handoff ID in the chronicle and finish any missing checkpoint update using the verified archived exchange. A repeated confirmation of the same exchange reuses that entry, without replaying events, appending a duplicate, or moving the checkpoint backward.

Follow the [archival protocol](ARCHIVAL_PROTOCOL.md) for the chronicle, active RP checkpoint, and durable canon. The handoff record tracks workflow. Finalized exchanges, adjudicated mechanics, and explicit DM corrections retain their existing authority.
