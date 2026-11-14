# Hall of False Victories — confirmed combat-event ledger (DM-only)

**Campaign:** Portia's Fantasia (Pathfinder 1e). **Encounter ID:** `0ce7b031-fb1b-4e53-b38b-214a64a57d49`. **Live board revision last verified:** 218.  
**Log policy:** Append only DM-approved events; distinguish setup and rules corrections from spent combat actions. This event log is the chronological source for the single consolidated `BATTLEBOARD_HANDOFF.md` entry at the next meaningful decision belonging to Ket. No handoff published yet.

| Event cursor | Stage | Confirmed mechanical event |
|---|---|---|
| HV-0001 | Setup | Ket (griffon, Medium) at (3.5,1.5,z0), HP 71/71, ki 7/7, Hero Points 3/3, level-3 spell slots two available, ward off. Silverspoon at (4.5,1.5,z0), HP 50/50, ward off. Tilly (11.5,7.5,z10), HP 85/85 ward off. Aldric (11.5,4.5,z0), HP 105/105 ward off. Dais and teleport circles placed manually by DM; preserve their live state. |
| HV-0002 | Initiative | Battleboard roll: Ket 17+6=23; Aldric 18+2=20; Tilly 9+7=16; Silverspoon 11+3=14. Round 1 order Ket, Aldric, Tilly, Silverspoon. |
| HV-0003 | Precombat | DM confirmed Silverspoon administered Barkskin (CL5, +2 enhancement natural armor; +1 net for Ket because of +1 enhancement amulet) and Resist Energy (fire 10), expending one level-2 herbal preparation each. Both effects last 50 minutes from precombat application. |
| HV-0004 | Ket R1 | Ket cast Shield on himself (standard action; CL5, +4 shield AC for five minutes, one level-1 Shield preparation expended) and flew to (9.5,7.5,z10) (move action); no attack. Ward remained off. Turn ended, Aldric next. |
| HV-0005 | DM ruling / AC correction | Ket's current AC corrected from 24 to 26 by DM ruling attributing an additional effective +2 non-touch AC to Nightowl; working breakdown original griffon AC19 + Barkskin net1 + Shield4 + Nightowl adjustment2 =26; touch AC17. Do not recalculate size adjustment contrary to DM's ruling. Board revision 215. |
| HV-0006 | Aldric R1 | Swift: Bulwark physical ward activated, 0/20 shield HP (first refresh and 8-real-HP cost at next active turn start). Move: fly (11.5,4.5,z0) to (11.5,6.5,z10), near Tilly. Standard: force bolt ranged touch at Ket, 1d20 12 +7 =19 vs touch AC17, hit; 2d6 rolls 4+6 =10 force damage, not reduced by Resist Energy(fire). Ket HP 71→61. DM declined Windy Escape reaction; no reaction used. Aldric turn ended; next Tilly. Applied atomically, board revision 216. |

| HV-0007 | Tilly R1 | Swift: manually activated physical Mirage ward, 0/14 shield HP (6-real-HP recharge begins start of next active turn). Standard: Mirror Image CL5, rolled d4=1, +1 = **2 duplicates**, 1 of 2 castings used. Five-foot step east to (12.5,7.5,z10); HP stays 85/85. Tilly turn complete; Silverspoon next. Board revision 217. |
| HV-0008 | Silverspoon R1 | Move: flew from (4.5,1.5,z0) to (8.5,7.5,z10), adjacent to Ket; approximately 40-ft horizontal travel with 10-ft climb, within 60-ft fly allowance. Standard: administered Cure Light Wounds to Ket; Battleboard die 1d8=2 +5 = **7 healed**, Ket real HP 61→68/71. Level-1 cure-light preparations 2→1 remaining. Ward remains off, Silverspoon stays 50/50 HP. Round 1 complete, Round 2 Ket to act. Board revision 218. |

## Verified live checkpoint (revision 218)
- **Initiative:** Round 2, current turn **Ket (Sky)**. Ket 23; Aldric 20; Tilly 16; Silverspoon 14. Board's legacy `elapsed_rounds` metadata reads 4; initiative round is authoritative.
- **Ket:** (9.5,7.5,z10), **68/71 HP**, **AC26 (touch17)**, physical/basic ward **off** and shield 0. Active: Barkskin (CL5; +1 net AC), Resist Energy (fire10, CL5), Shield (CL5, +4 shield AC). Ki7, Hero Points3; two level-3 slots available; one level-1 Shield preparation expended, other lower-level availability unconfirmed.
- **Silverspoon:** (8.5,7.5,z10), **50/50 HP, AC16**, ward **off**, shield0. Precombat Barkskin and Resist Energy doses used; during R1 Cure Light Wounds x1 used, **one cure-light dose remains**. Other encounter loadout unchanged.
- **Aldric:** (11.5,6.5,z10), **105/105 HP, AC23**, physical Bulwark ward **on**, shield **0/20** until start of next turn; full first-turn action set spent. Tilly remains protected nearby.
- **Tilly:** (12.5,7.5,z10), **85/85 HP, AC19**, physical Mirage ward **on**, shield **0/14** until start of next turn. Mirror Image **two duplicates**, one of two castings remains; CL5 five-minute effect.
- **Remaining unknowns:** Ket lower-level slots apart from spent Shield, ward attunement for Ket/Silverspoon, unconfirmed conduits/cover/upper lanes. No unapproved terrain edits have been applied.
- **Handoff boundary:** Ket's next meaningful decision at Round 2 start. Range **HV-0001 through HV-0008**, ending cursor **HV-0008**. Consolidate in `encounters/BATTLEBOARD_HANDOFF.md` with pending status; no player-facing RP post assumed sent.
