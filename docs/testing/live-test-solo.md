# Live tests: what one tester can do

The items of sections 1 to 58 of `docs/testing/live-test-checklist.md`, sorted by who can test them (section 0, the smoke list, is drawn from
them). The group counts below are those of this sort when the sections held 490 items with the 11 ticked; they hold 493 now. Sections 59
to 66 are not in this sort yet; they are, with every other item (553 in all), in the A6 sort at the end of this page. The checklist
page (`tools/checklist-server.sh`) reads this file: it filters by group and sitting, and lists any open item missing from it. Item numbers
count the `- [ ]` and `- [x]` lines from the top of each section, ticked ones included (the checklist page shows them in the same order).

| group | meaning | items |
|---|---|---|
| **A. One client** | one character at a time; switching characters or accounts in between is fine | 267 |
| **B. Two clients, by yourself** | two accounts logged in at once, the maintainer switching windows; every step is ask/answer or one side standing still | 193 (2.1 is in A and B: the self heal and healing another) |
| **C. Hard alone** | three clients or more, or two players acting at the same moment | 10 |
| **D. Skip** | needs a modified client or a packet tool, Korean input, or a game state that cannot be forced | 10 |

Group B assumes two clients can run at once, as in the first sittings (the party and the trade between TestPriest and TestRanger). It is slow
by hand; the test bots (shelved, the roadmap's "Frozen") would take the second side of these; for now a second player does. Some A items
end with "a second client sees it": the A part is tested alone and the rest waits for B.

Character moves, gold, items and database settings for a sitting are the server side's to set up (ask; it needs the server stopped).

## Group A in sittings

Grouped by place and setup so each sitting needs one set of changes. Order within a sitting as in the checklist.

1. **Map 1 basics** (setup below). 1 (all; for the 5 % loss set `exp` above the level's start first), 2 (the self heal), 3.1, 3.3,
   3.5, 3.6, 3.8, 4.5, 4.7, 4.8, 6.1, 6.2, 6.4, 6.5, 10 (all but 3), 13.1 to 13.5, 13.9, 14 (all), 15.2, 16.1, 16.2, 16.4, 20 (all), 32
   (all), 42.1, 42.3, 42.4, 42.6, 42.8, 45 (all), 52 (all but 2 and 13; any gambling NPC).
2. **At a blacksmith with the lapis items** (TestRanger or TestPriest, section 19's bag): 19 (all), 26.1, 26.2, 26.4.
3. **Items given in the database:** 21.10 (the kill steps set first), 17 (all; the stones, scrolls and wheels), 18.1 to 18.4 (a mount), 43 (all but 6; ProbeHero and
   PISS), 50.4 (a Life Elixir), 44 (all but 5; the `mall` tool from a shell).
4. **A strong character** (raise one to about level 60, or TestVail as staff): 27 (all), 29 (all but 7; maps 45 and 47), 42.2, 47 (all),
   22.6 to 22.8 (TestVail and six new Goddess Blessings: the first six were used on 10-19).
5. **Guild houses, TestMage:** 34 (all), 35 (all but 6; inside a ranking window, `ranking_times` moved to suit), 36.1 to 36.8,
   36.12 to 36.14.
6. **Quest drops, ProbeHero and sefewfe one after the other:** 39.1 to 39.4, 39.8, 39.11.
7. **Auction House, ProbeHero and sefewfe one after the other** (registering, then logging the other in): 24.1 (the shop setup
   window), 40.1 to 40.5, 40.9, 40.11 (an
   auction left 7 hours), 40.12 to 40.14, 40.16, 40.17.
8. **Staff alone (TestVail):** 37.7, 37.14, 38.15, 41.4, 41.7, 41.10, 41.11, 41.13, 49.7, 49.8, 51 (1 to 4, 6, 10 to 13; the "not seen
   by a second client" half of 51.1 and "also on another map" in 51.3 wait for B), 58.1 to 58.4.
9. **TestVail at the Light guards, staff level set back to 0** (guards ignore staff): 33.2, 33.3, 42.5.
10. **The data editor, TestVail on map 2 (and map 0 for the obelisk):** 53 (all; the page, the `console` tool and the game side by side).
11. **Log checks:** 30.2; 48 (all but 6, 9, 11, 12): ordinary play, the next session reads the rows.
12. **The audit fixes, any character, with a shell on the server beside the client:** 55 (1, 2, 4, 7, 8, 9), 56 (7, 8, 10, 13, 14,
    16; 10 with TestMage, as sitting 5), 57 (all but 8).

## Every section

| § | A, one client | B, two clients | C, hard alone | D, skip | ticked |
|---|---|---|---|---|---|
| 1 | 1–5 | | | | |
| 2 | 1 (self heal) | 1 (heal another) | | | |
| 3 | 1, 3, 5, 6, 8 | 2, 7 | | | 4 |
| 4 | 5, 7, 8 (and casting 1, 3) | 1, 2, 3, 4, 6, 10 | | | 9 |
| 6 | 1, 2, 4, 5 | | | | 3 |
| 7 | | 1–5 | | | |
| 8 | | 1–6 | | | |
| 9 | | 1–9 | | | |
| 10 | 1, 2, 4–9 | 3 | | | |
| 11 | | 1–4 | | | |
| 12 | | | | 1 (modified client) | |
| 13 | 1–5, 9 | 6, 7, 8 | | | |
| 14 | 1–6 (the trade half of 4: B) | | | | |
| 15 | 2 (the trade half: B) | 1 | | | |
| 16 | 1, 2, 4 | | | 3 (modified client) | |
| 17 | 1–5 (others seeing the looks in 3: B) | | | | |
| 18 | 1–4 (others seeing it in 1: B) | 5 (two on one mount; the third viewer is C) | | | |
| 19 | 1–11 | | | | |
| 20 | 1, 2 | | | | |
| 21 | 10 | 1–6, 8, 9 | 7 (three clients) | | |
| 22 | 6, 7, 8 | 1, 2, 4, 5, 9 | 3 (three clients) | | |
| 23 | | 1–13 | | | |
| 24 | 1 | 2–12 | | | |
| 25 | | 1–11 (11: ask sefewfe, not ProbeHero, which shares TestRanger's account) | | | |
| 26 | 1, 2, 4 | 3 | | | |
| 27 | 1–8 (the other country's messages in 2 and 4: B) | | | | |
| 28 | | 1–5, 7, 9–12 | 6, 8 (a third player) | | |
| 29 | 1–6, 8, 9 | | 7 (two players on one monster at once) | | |
| 30 | 2 | | | | 1 |
| 31 | | 1–12 (the second client only has to be in the party; most items are one character inside) | | | |
| 32 | 1–6 | | | | |
| 33 | 2, 3 | | | 4 (no spot exists) | 1, 5 |
| 34 | 1, 2, 4–13 | | | | 3 |
| 35 | 2–5, 7, 8, 9, 11 | 6 | | | 1, 10, 12 |
| 36 | 1–8, 12, 13, 14 | 9, 10, 11 | | | |
| 37 | 7, 14 | 1–6, 8–13 | | | |
| 38 | 15 | 1–5, 7–10, 12, 13, 14 | 6 (three clients) | 11 (Korean input) | |
| 39 | 1–4, 8, 11 | 5, 6, 7 | | 10 (cannot be forced) | 9 |
| 40 | 1–5, 9, 11–14, 16, 17 | 6, 7, 8, 10, 15 | | | |
| 41 | 4, 7, 10, 11, 13 | 1, 2, 3, 5, 6, 8, 9 (a third watcher in 1 and 6 is optional) | | 12 (no item uses it) | |
| 42 | 1–6, 8 | 7 (map 65 needs a party) | | | |
| 43 | 1–5, 7, 8, 9 | 6 | | | |
| 44 | 1–4, 6–13 | 5 | | | |
| 45 | 1–6 | | | | |
| 46 | | 1–8 | | | |
| 47 | 1–12 | | | | |
| 48 | 1–5, 7, 8, 10, 13, 14, 15 | 6, 9, 11, 12 | | | |
| 49 | 7, 8 | 1–6 | | | |
| 50 | 4 | 1, 2, 3, 5 | | | |
| 51 | 1–4, 6, 10–13 | 5, 7, 8, 9 | | 14 (after client data patch 109 is installed) | |
| 52 | 1, 3–12, 14, 15 | 2 | | 13 (modified client) | |
| 53 | 1–10 | | | | |
| 54 | | | | 1 (raw chat: a packet tool or a test client) | |
| 55 | 1, 2, 4, 7, 8, 9 | 5, 10 | 3 (eight clients on one address) | 6 (the real client sends its keepalive) | |
| 56 | 7, 8, 10, 13, 14, 16 | 1–6, 11 | 9, 12, 15 (acting at the same moment; seven players for a guild) | | |
| 57 | 1–7, 9, 10 | 8 (two staff accounts) | | | |
| 58 | 1–4 | | | | |

## Sitting 1 setup (applied)

Log in with the accounts of the checklist's "Test setup", pick the character, and go through the sitting's items in any order; the page's
"Sitting 1" filter shows them.

| character | account | where | for |
|---|---|---|---|
| TestPriest (human priest, 30) | the second player account | map 1 (615, 1758), by the human start's guard | most items: heals, buffs, debuffs, Evolution, the human quests, items, repair |
| TestRanger (elf ranger, 30) | the first player account | map 1 (1640, 1768), by the elf start's guard | the ranger skills, the death loss (1.4), quest 3 (10.2), Stealth on a hit (6.4) |
| ProbeHero (human fighter, 60) | the first player account | map 1 (1301, 1650) | Charge (45.4) |
| TestVail (Fury ranger, 60) | the GM account | map 2 (290, 840) | section 6's two map 2 monsters (202 at (174, 828), 2102 at (1577, 1728)) |

- **TestPriest:** experience 1,972,000, 300 short of level 31, so the first kill levels up (1.2). Learnt: Healing 144 (level 2), 123 (2),
  37 (3), Evolution 127 (1), 132 (2), the low-HP passive 28 (2), and for the two-client items later 102 (3), Dispel 103 (2), 116 (2);
  34 skill points left. Bag 1: slot 7 a Light Staff at quality 500 of 1200 (below half: half its attack, 16.1), slot 8 one at 100 (below
  a tenth: none), slot 9 a Small Eternal Endurance (16.4). Bag 2 slot 6: a quest item, Skull of Lupers (27/10), for 14.4 and 15.2.
  Section 13's items are in bag 2.
- **TestRanger:** experience 1,800,000, 121,300 into level 30: a death costs 5 % of the level, 14,680 (1.4). Learnt besides its
  earlier skills: Stop 61 (2), 120 (2), damage over time 135 (2), Scout 100 (1), the low-HP passive 26 (2); 442 points left. Section
  13's items are in bag 2 (Small Increase EXP and both charms for 13.3). Bags 1 and 2 are full: drops go into bag 3.
- **The free skill reset (13.4):** do it last, with TestPriest (bag 3 and up empty): it unlearns the skills above. TestRanger keeps its
  free reset for 41.4.
- **TestVail** is not staff for now (`accounts.status` 0; monsters and guards ignore staff). Sitting 8 makes it staff again.
- **Where things are on map 1:** the gambling NPC (52) at (976, 829); a blacksmith (16.2) at (540, 1816); the warehouse keeper (14) at
  (491, 1785); section 6's monsters, section 10's quest NPCs and section 32's spots are in those sections.

## Bot-checkable and client-only, 2026-11-16 sort

Piece A6 of `docs/plans/1.0.0.md`: every item of `live-test-checklist.md` (sections 0 to 66, 553 items counting the 11 ticked ones and
the 20 numbered ones of sections 61 to 63) sorted by what can prove it without the real client. The checklist page does not read this
section (it reads only "Every section" and the sittings above). The bot scenarios that are to check the B items are specified in
[docs/plans/bot-scenarios.md](../plans/bot-scenarios.md) (piece A7).

| class | meaning | items |
|---|---|---|
| **B**, bot-checkable | what the item asks is the server's answer and what it stores: a bot (`crates/bot/`, a protocol-level client) can drive it against a test server started on `TEST_DATABASE_URL` and the answer packets and database rows prove it. Also the few "no eyes" checks that are a shell step, not a bot (marked "drill", 4 of them) | 397 |
| **T**, covered by test | the same, and an integration test (`crates/*/tests/`) already drives those packets and asserts the result; the test is named | 95 |
| **C**, client-only | the item asks what the client draws, plays, prints, lets you type or sends by itself; where a test or a bot proves the server half, the row says which, so the live test only looks | 60 |
| **X**, not testable | not built | 1 |

How the rows were decided:

- **Real data.** The integration tests run on the small test world of `crates/game-server/tests/common/mod.rs` (map 1's start, two merchants,
  a keeper, a smith, test quests and monsters). An item that names the real world's data (an NPC at a spot, a monster id, a quest id, an
  item's price) is **B** even when a test covers the mechanics: the bot runs on the real `world` and `defs` of the test database. The row
  names the test as "mechanics".
- **Partly tested.** An item is **T** only when the test covers its whole server side; otherwise **B**, with the covered part named
  ("partly").
- **Unit tests** (`crates/game-server/src/zone/tests.rs` and the modules' own) are named as support ("unit") but do not make an item T:
  they drive the zone without the socket, the dispatch and the real data.
- **Eyes.** "Eyes:" names the part of a B or T item that only the client shows. As `docs/plans/1.0.0.md` section 8 decided ("what needs
  eyes is listed for live testing"), those parts are listed for the live test with the C items, to be seen in passing
  (`docs/plans/bot-scenarios.md` section 6).
- **Server halves of C items.** Where a C row says a scenario proves the server half (for example "S8's"), that scenario declares the
  C item as a server half; it does not make the item done, and until the scenario is built the half is unproven
  (`docs/plans/bot-scenarios.md` section 6 lists which).
- **Ticked items** are sorted too (marked "ticked"); their result stays as it is.

**What the bot has today** (`crates/bot/src/`): the login through the login server (key exchange, `0xA102`, the list, `0xA202`), the
game handshake and character screen, entering the world with the account's first character, its own position, HP, MP and SP, speeds
and skill list, the players in view (`0x0201`, `0x0202`, `0x0303`, `0x051D`, steps, `0x020B`), attacks and skills on players (`0x0502`,
`0x0511`), the hits it takes from area skills and monsters (`0x0513`, `0x0605`: the `AreaHit` and `MobHit` events; it does not keep the
monsters themselves), a monster shape only as far as it clears a player's hidden flag (`0x0524`), deaths and rebirth (`0x0504`, `0x0553`, `0x0551`), sitting and leaving (`0x0506`, `0x0107`), the counters and the report, and
`bot seed` (level-60 PvP characters). Its tests start an in-process login and game server on the test database
(`crates/bot/tests/swarm.rs`, `two_bots_log_in_through_a_login_server_to_a_game_server_on_the_same_database`), but that game server
has the small test world, a game log in memory and none of the background tasks: the real start-up is in the game server's `main.rs`
and has to become a library function first (`docs/plans/bot-scenarios.md` section 7, part A7.0).

**What it lacks**, the words in the last column (every B row also needs the scenario harness and its fixtures,
`docs/plans/bot-scenarios.md` section 3, so they are not repeated):

| word | the bot needs |
|---|---|
| self | its own money, experience, level, points, bags and warehouse from the burst (`0x0105`, `0x0106`, `0x0711`) and their changes (`0x0213`, `0x0207`, `0x0508`, `0x051E`, `0x050B`, `0x0208`, `0x0204`, `0x0205`, `0x0206`) |
| mobs | tracking the monsters in view (`0x0601`, `0x0602`, `0x0603`, `0x0606`, `0x0305`), their skills and debuffs on the bot (`0x060B`, `0x0607`), attacking one (`0x0503`), chasing it; a monster's blow on the bot (`0x0605`) it reads already |
| ground | items on the ground (`0x0401`, `0x0402`) and picking up (`0x0205`) |
| npc | NPCs in view (`0x0E01` to `0x0E05`) and their requests: shop (`0x0702`, `0x0703`), warehouse moves (`0x0204` with bank places), blacksmith (`0x0554`, `0x0801` to `0x0808`), gatekeeper (`0x020C`), portal (`0x020A`, `0x0227`), quests (`0x0901` to `0x0908`), the guild NPCs (`0x0D23` to `0x0D35`) |
| items | using items (`0x050A`, `0x0557`, `0x0559`), buffs (`0x050D`, `0x050E`, `0x010A`), casts (`0x0221`, `0x0222`), mounts (`0x0216` to `0x021E`) |
| skills | skills on monsters and on itself and its party (`0x0510`, `0x0511`, `0x0516` to `0x0519`; area hits on the bot, `0x0513`, it reads already), the shape a player takes (`0x0524` kept as a look, not only as "not hidden"), learning (`0x0209`) |
| pair | two or more bots in one scenario, one waiting for the other's packet: trade (`0x0Axx`), party (`0x0Bxx`), union (`0x0B0B` to `0x0B1A`, `0x0Cxx`), duel (`0x24xx`), guild (`0x0Dxx`), guild war (`0x25xx`), friends (`0x22xx`), personal shop (`0x23xx`), auction (`0x1Cxx`) |
| chat | sending and reading chat (`0x1101` to `0x1112`, `0xF101` to `0xF10A`) |
| staff | a staff bot's commands (`0xF6xx` to `0xFAxx`) and their answers (`0xF501`) |
| tools | the operator tools against the test server: the `console` tool, `mall`, `data-editor` (draft, apply, undo, `ext`), `game-server config`, a rules file and `reload`. Always the test build's own binaries in a cleared environment from a temporary directory, never `target/release` and never the repository's `.env` (`docs/plans/bot-scenarios.md` section 3.5). The rows that change `content`, `world`, `defs`, `edits` or the data editor's other schemas, and those that need the scripts running (whose stored values go into `content.script_values`; every scenario runs with `scripts = false`), wait for decision 13 (`docs/plans/bot-scenarios.md` sections 3.2 and 8): those schemas are shared by the whole test database, a scratch schema does not separate them |
| restart | stopping and starting the test server on the same schema inside one scenario |
| wait | a real wait (the minutes given), or a setting of the test server named in the row |
| login | the login answers as values (the status byte), not only as an error text; two connections of one account |

The scenarios (S1 to S17) are those of `docs/plans/bot-scenarios.md` section 4. Test names are from `crates/game-server/tests/game_flow.rs`
unless another file is named (login_flow: `crates/login-server/tests/login_flow.rs`; postgres: `crates/game-server/tests/postgres.rs`;
store_memory: `crates/game-server/tests/store_memory.rs`; data-editor: `crates/data-editor/tests/`).

| item | class | what proves it (packets, rows) | scenario and needs; tests; eyes |
|---|---|---|---|
| 0.1 Login | B | the wrong password: `0xA102` answered with the bad-credentials status and the connection kept for a retry; the right one: status 0, `0xA201` list, `0xA202` 0; `0xA301` success and the five `0x0101` records naming sefewfe and TestPriest; `login_log` rows for both | S1; login. Mechanics: login_flow `wrong_password_and_unknown_user_look_the_same_and_allow_retry`, `login_server_list_and_server_selection`; `handshake_opens_an_empty_character_screen`. Eyes: no error box |
| 0.2 Enter the world | B | `0x0104` success; the burst: `0x0105` (map 1 about (565, 1818), 1,000,000 gold, HP/MP/SP at the maxima), `0x0106` (the bow worn, the Apples bag 1 slot 0, the runes slot 1), `0x0711`; after `0x0201` the NPCs (`0x0E01`) in view; still connected after a minute; `game_log` 232 'Enter' | S1; self, npc. Mechanics: `select_enters_the_world` |
| 0.3 Move | B | every step to (740, 1815) and half back echoed (`0x0501`), no `0x020B` on itself; the monkeys' `0x0601` arrive as the view moves; no "move refused" in the captured log | S1; mobs. Mechanics: `moving_sitting_and_leaving_to_the_character_screen`, `walking_too_fast_goes_back_to_the_windows_start` |
| 0.4 Fight | B | `0x0503` on a monkey (2008, 2009), `0x0212`, the results with damage, `0x0606`, `0x0207` for each of five kills (`characters.exp` after); a monkey's `0x0605` lowers HP (`0x0521`), `0x0505` gains out of combat | S1; mobs, self. Mechanics: `killing_a_monster_gives_experience_and_a_level`; unit `players_and_monsters_recover` |
| 0.5 Loot | B | `0x0401` where a monkey died; the bot's `0x0205` answer puts the item in the first free place, or gold in the money (`0x0213`), no refusal; `game_log` 111 per item, 161 for gold (value1, value2) | S1; mobs, ground, self. Mechanics: `picking_up_gold_and_items` |
| 0.6 Shop | B | at NPC 1/5 `0x0702` Long Sword, money −100; `0x0703` +10; at 1/8 two Pomegranates −5,000; `characters.money` equals the last answer's; `game_log` 113, 114 | S1; npc, self. Mechanics: `buying_and_selling_at_a_merchant` |
| 0.7 Warehouse | B | `0x0204` of the Apples into the bank (fee 0, money unchanged), out with fee 12 (11 to 13 allowed), the runes left in; `bank_items` rows; `game_log` 121, 122 (value8 the fee) | S1; npc, self. Mechanics: `using_the_warehouse` |
| 0.8 Trade | B | `0x0A01`, `0x0A02` yes, `0x0A03` to both, `0x0A06` the Apples, `0x0A08` 1,000, `0x0A05` both, `0x0A04` the end; both sides' `character_items` and `characters.money`; `game_log` 116 and 164 (sefewfe), 115 and 163 (PISS); the second request closed by sefewfe: `0x0A04` with the cancel codes to both, nothing moved | S2; pair, self. Mechanics: `two_players_trade_items_and_money` |
| 0.9 The same account twice | B | one "login accepted" for the second login (`login_log`); the first game connection gets `0x0004` 0 and is closed; the second waits out the 10 s stay, then its character screen; entering: the same position and gold | S2; login. Mechanics: `a_newer_login_ends_the_older_connection`, `a_lost_connection_leaves_the_character_in_the_world_for_a_while`; login_flow `a_newer_login_replaces_the_session_and_the_older_one_cannot_select`. Eyes: no box on the second client |
| 0.10 Relog | B | sit (`0x0506`), `0x0107` after 10 s, select again: the burst equals what was before (map, position, gold, experience, the bags, the runes in `0x0711`); quit: `0x010D`; PISS's Apples and 1,000 after its relog; the rows (`characters`, `character_items`, `bank_items`) agree | S1, S2; self. Mechanics: `moving_sitting_and_leaving_to_the_character_screen` |
| 0.11 The logs are clean | B | the run's captured log of both servers: no ERROR, no panic, WARN only the known ones | S1 (every scenario checks it) |
| 0.12 Web registration | X | not built (the web API is 1.x, `docs/plans/1.0.0.md` section 8) | mark Can't test |
| 1.1 Gear changes the maxima and speeds | B | the `0x0204` answer of an equip and an unequip, then `0x050B` (or `0x051F`) and `0x051C` | S7; self, items. Partly `moving_and_equipping_items` (`0x0507` only). Eyes: the character window |
| 1.2 Kill experience, level-up, points | T | | `killing_a_monster_gives_experience_and_a_level`. Eyes: the level-up effect |
| 1.3 A monster hits back, recovery | B | `0x0605` on the bot, HP in `0x0521`; out of combat a `0x0505` gain each tick | S1; mobs. Unit `monsters_fight_back_and_kill`, `players_and_monsters_recover` |
| 1.4 Death, rebirth, 5 % | B | own `0x0504`; `0x0553` 2; `0x0551` at the map's bind; `characters.exp` 5 % of the level lower (exp set above the level's start); `game_log` 105, 106 | S1; mobs, self. Unit `death_costs_five_percent_of_the_level_above_level_ten`; `the_death_windows_resurrection_runes`. Eyes: the window |
| 1.5 Skills and quick slots after a relog | T | | `learning_skills_and_saving_quick_slots` |
| 2.1 Self heal, heal another | B | `0x0511` with caster and target, HP up in `0x0521` (own) and `0x0302` (the other) | S6 (self), S3 (another); skills, pair. Unit `heals_and_sacrifices` |
| 3.1 Self buff, 300 s | B | `0x050D` (skill, time), the stat or maxima packets, `0x050E` at 300 s | S6; skills, wait (300 s). Unit `buffs_apply_refresh_cancel_and_end`. Eyes: the icon |
| 3.2 Buff on another player | B | `0x050D` to the target bot | S3; pair, skills |
| 3.3 Party buff with no party | B | the skill's `0x0513` names only the caster; a bot beside it gets no `0x050D` | S6; skills, pair |
| 3.4 Cancel by right-click (ticked) | C | what the client offers to cancel (the note: only hiding, shapes and types 94, 95) | |
| 3.5 Debuff on a monster | B | `0x0517` on it; no `0x0603` and no `0x0605` from it for the duration | S6; mobs, skills. Unit `three_second_effects` |
| 3.6 Damage over time on a monster | B | a tick every 3 s (`0x0305`); a kill by a tick: `0x0606`, `0x0207`, drops | S6; mobs, skills |
| 3.7 Dispel | B | a player's debuff from a monster (`0x0607`), then `0x0511` 103 and the debuff's `0x050E` | S3; pair, mobs, skills |
| 3.8 Low-HP passive | B | under the threshold the passive's effect is sent (`0x050B` or the stat packets), above it gone | S6; skills, mobs |
| 4.1 Stealth | B | `0x051D` 13 to a bot of the other faction; no `0x0605` from monsters while hidden; after an attack `0x051D` 0 | S6; pair, skills, mobs. Unit `hiding_shows_and_ends_by_attacking_but_evolution_stays` |
| 4.2 Detect | B | the hidden bot's `0x051D` 0 to the detecting one | S5; pair, skills. Unit `detect_finds_hidden_enemies_close_by` |
| 4.3 Illusion | B | `0x0524` (the monster's look) to the view; after an attack the plain shape | S6; pair, skills. Unit `disguises_and_illusions_show_other_looks` |
| 4.4 Disguise | B | the view gets the enemy's looks for the disguised bot | S5; pair, skills |
| 4.5 Evolution | B | `0x0524`, still there after attacking | S6; skills, mobs |
| 4.6 A newcomer sees the shape | B | a bot entering the view gets `0x0201`, then `0x051D` or `0x0524` | S6; pair. Eyes: drawn as the shape |
| 4.7 Fire Wall, Trap on monsters | B | `0x0519` area hits on the monsters inside the field each tick, none outside | S6; skills, mobs. Unit `fields_hit_the_monsters_around` |
| 4.8 Scout | B | `0x0558` with the monster's data | S6; skills, mobs. Eyes: the info window |
| 4.9 Return 192 (ticked) | B | the 10 s cast (`0x0510`), then `0x020B` at the bind | S6; skills. Unit `resurrection_scouting_and_return` |
| 4.10 Resurrection 126 | B | the dead bot's `0x0551` at the priest's position, then its steps accepted | S3; pair, skills |
| 6.1 The six monster skills | B | at each spot (real data): `0x060B` or `0x060D` on the bot and the effect: a stun refuses its steps (`0x020B`) and attacks, a debuff `0x0607` and lower stats, damage every 3 s, a stop refuses steps but not skills | S6; mobs, wait. Unit `monsters_use_skills_and_debuff_players`, `monster_debuffs_hold_and_strike_at_the_end` |
| 6.2 Debuff icons | C | the icons (the server's `0x0607` on and the end are 6.1's) | |
| 6.3 A hit breaks a cast (ticked) | B | a `0x0510` cast never ends after a monster's `0x0605` | S6; mobs, skills |
| 6.4 A hit ends Stealth | B | `0x051D` 0 after a monster's blow | S6; mobs, skills |
| 6.5 Death by damage over time | B | `0x0504` (killer kind monster), `0x0553`, `0x0551` | S6; mobs |
| 7.1 Killing together | B | both bots' `0x0207` at their own level; the item into a member's bag in turn with the party loot message, gold split in each `0x0213`, no `0x0401` | S3; pair, mobs, self. Unit `a_party_kill_is_shared_near_the_killer` |
| 7.2 A member too far | B | no `0x0207` and no share for the one over 100 away | S3; pair, mobs |
| 7.3 Party buff reaches the member | B | `0x050D` to the member in range | S3; pair, skills. Unit `party_buffs_reach_the_members_near` |
| 7.4 Waiting for the party when dead | B | `0x0553` with the party kind, `0x0551` beside the leader 30 s later; leader away: at the bind | S3; pair, mobs, wait (30 s) |
| 7.5 Leader, kick, leave, logout | B | `0x0B07`, `0x0B06`, `0x0B05`; a party of two ends for both; a logout leaves | S3; pair. Partly `two_players_make_a_party_talk_and_part`; unit `parties_form_change_leaders_and_break_up` |
| 8.1 Closing cancels for both | T | | `two_players_trade_items_and_money`. Eyes: the texts |
| 8.2 What ends a trade | B | `0x0A04` with its reason after a step over 10, an item move, a pick-up, a purchase or sale, a death | S2; pair, ground, npc, mobs. Partly `two_players_trade_items_and_money` (the step) |
| 8.3 No room in the bags | B | the short side's refusal at the end, no row changes | S2; pair, self |
| 8.4 Items that cannot be put in | B | `0x0A06` of a quest item, an equipped item and a bound one answers nothing | S2; pair. Partly `two_players_trade_items_and_money` (equipped, bound) |
| 8.5 An unanswered request lapses | B | 30 s with no answer, then a new `0x0A01` from either works | S2; pair, wait (30 s) |
| 8.6 The other faction | B | a Light and a Fury bot: `0x0A01` busy off map 42, the trade works on 42 | S2; pair. Unit `trades_need_the_same_faction_except_where_allowed`. Eyes: whether the client offers the menu |
| 9.1 Create a guild in a party | B | with `guild_party_size = 2`: `0x0D21`, `0x0D22` to both, the formed answer, −1,000 gold, `guilds` and `guild_members` rows (TestPriest master), the name in a third bot's `0x0303` | S12; pair. Partly `a_guild_is_created_joined_talked_in_and_left` (alone) |
| 9.2 A no, or no answer | B | the rejection to both; 30 s: the failure; no row | S12; pair, wait (30 s) |
| 9.3 A taken name, a quote, no party | B | `0x0D01` with each code | S12 |
| 9.4 Relog: the guild and its members | B | the burst's `0x0D0D` to `0x0D0E` with the members and their states; `0x0D0C` 104 and 105 to the other at login and logout | S12; pair |
| 9.5 Kick | B | `0x0D0A` to both, the row gone, the view's `0x0303` without the guild | S12; pair |
| 9.6 Invite | B | `0x0D05`, `0x0D06` yes (a rank-9 row) and no; a rank-9 member's invite refused | S12; pair. Partly `a_guild_is_created_joined_talked_in_and_left` (yes) |
| 9.7 Join request | B | `0x0D07`; the master's `0x0D16` to `0x0D18`; accepted joins, refused gets the message | S12; pair |
| 9.8 Leave | B | `0x0D09`; the master refused while others remain, allowed as the last, the guild closed | S12; pair. Partly `a_guild_is_created_joined_talked_in_and_left` |
| 9.9 Disband | B | `0x0D03`, `0x0D11` to the members, the guild gone from `0x0D2F` | S12; pair. Storage: postgres `guilds_are_created_changed_and_disbanded` |
| 10.1 Kill quest, human start | B | quest 1 at the guard (622, 1756): `0x0902`, five `0x0905`, `0x0903` with 100 experience (`0x0207`) and 330 gold at (622, 1751); quest 2 offered there | S9; npc, mobs, self. Mechanics: `quests_are_taken_counted_handed_in_and_given_up`. Eyes: the sound, the window |
| 10.2 Kill quest, elf start | B | quest 3 at (1649, 1774), handed in at (1623, 1696) | S9; npc, mobs, self |
| 10.3 A party kill counts for the quest | B | the other member's `0x0905` within 100 | S9; pair, mobs. Unit `a_party_members_quest_counts_and_the_item_stays_on_the_ground` |
| 10.4 Talk quest 1239 | B | `0x0902` and `0x0903` at the same NPC, 20 experience, 100 gold | S9; npc, self |
| 10.5 Reward choice, quests 160 and 161 | B | `0x0907` choice, the item in the bag (`0x0903`) | S9; npc, mobs, self. Eyes: the choice window |
| 10.6 Bring items with a choice, quest 9 | B | five 27/2 picked up, the choice made, the five taken | S9; npc, mobs, ground |
| 10.7 Time limit, quest 166 | B | the time left in `0x0901` before and after a relog; 10 or 15 kills give the bigger result | S9; npc, mobs. Eyes: the window's time |
| 10.8 Give a quest up | T | | `quests_are_taken_counted_handed_in_and_given_up` |
| 10.9 Full bags refuse a quest item | B | every usable place taken: the start or the reward refused with its code; with room, it works | S9; npc, self |
| 11.1 Add a friend | B | `0x2202` to the other, `0x2203` yes (both `0x2204`), no (the refusal), 30 s nothing then a new request works | S3; pair, wait (30 s). Partly `friends_are_asked_accepted_blocked_and_kept` (yes) |
| 11.2 Friends online and offline | B | the state change to the other at logout and login; the relog's `0x2201` with the states | S3; pair. Partly `friends_are_asked_accepted_blocked_and_kept` (offline) |
| 11.3 Remove a friend | B | `0x2205`; the remover's `character_friends` row gone, the other keeps it and sees offline | S3; pair |
| 11.4 Party search | B | `0x220C`, `0x220D` within 5 levels on one map; after a party join the search finds nobody | S3; pair. Partly `friends_are_asked_accepted_blocked_and_kept` |
| 12.1 A refused stat point | C | the client's reaction (a modified client only); the server's zeros: `spending_stat_points` | skip |
| 13.1 Stun Cure, Perfect Cure | B | monster 2051's stun (`0x0607`), `0x050A` Stun Cure, its `0x050E`; Perfect Cure ends every debuff | S7; mobs, items |
| 13.2 Scroll Protected Faint | B | `0x050D`; the first stunning skill misses, once | S7; mobs, items |
| 13.3 Health Remedy, EXP stone, charms | B | `0x050D`, max HP +500 (`0x050B`); a second Small Increase EXP and the Blue Dragon after the Red Phoenix: `0x050A` failure, kept | S7; items |
| 13.4 The free skill reset's menu | C | the menu says "0 chances left"; the server: `using_items_and_resets` (once, then refused; the free stat reset refused); the Skill Reset Stone leaving the count (`0x021B` next burst) is S7 | |
| 13.5 Recall runes | B | Bootleggery and Arena: `0x0221` cast, a step cancels (`0x0222` 0), `0x020B` to maps 42 and 40, the rune used | S7; items. Partly `using_items_and_resets` (the Capital rune) |
| 13.6 Movement Rune | B | `0x0557` on the member, 5 s, `0x020B` to where it stood, also on another map | S3; pair, items |
| 13.7 Party Member Summon Stone | B | `0x0223` to the member, `0x0224` yes moves it, no or 35 s: the refusal to the summoner | S3; pair, items, wait |
| 13.8 Target Resurrection Rune | B | the dead member's `0x0551` at the user's position | S3; pair, items, mobs |
| 13.9 A quest started by an item | B | if the data has one (start type 4): `0x050A`, then `0x0902` | S9; items |
| 14.1 Into the warehouse, relog | T | | `using_the_warehouse`; postgres `the_warehouse_belongs_to_the_account_on_its_server` |
| 14.2 Out of the warehouse, the fee | T | | `using_the_warehouse`. Eyes: the window's gold |
| 14.3 Moves inside the warehouse | B | `0x0204` inside the bank: to an empty slot, a combine leaving the overflow in the source, a swap | S7; npc. Partly `using_the_warehouse` |
| 14.4 A quest item; an item offered in a trade | B | a quest item into the bank answers nothing; moving an offered item: the answer and `0x0A04` | S2; pair, npc |
| 14.5 Warehouse Recall Rune | B | away from the keeper: ignored; the rune's `0x050D`, moves answered for 5 minutes, then ignored | S7; items, wait (5 min) |
| 14.6 The second page | B | slot 120 and up ignored, then accepted with Double Warehouse; after its end taking out works | S7; items, wait. Partly `using_the_warehouse`, `premium_and_the_billing_storage` |
| 15.1 Another player's drop | B | the other bot's `0x0205` refused for 30 s, then taken; left alone: `0x0402` at 60 s | S2; pair, ground, wait (60 s). Unit `drops_lie_on_the_ground_for_their_owner_first` |
| 15.2 Items that cannot be dropped | B | a quest item's drop answers nothing; a drop during a trade: `0x0A04` | S2; pair, ground. Partly `dropping_items_on_the_ground` (equipment) |
| 16.1 Worn gear's attack and defence | C | the character window; the rule (`stats::compute`) has unit tests, the blows' size is a bot check (S8) | |
| 16.2 Repair one, repair all | T | | `repairing_at_the_blacksmith`. Eyes: the price shown |
| 16.3 Repair away from a blacksmith | B | `0x0554` far from every blacksmith: no answer, gold and quality unchanged | S16 (a packet the client cannot send) |
| 16.4 Eternal Endurance | B | with ability 36 applied, `character_items.quality` unchanged after blows taken and given | S7; mobs, items |
| 17.1 Save a position | B | `0x0220` in a field map accepted, in a dungeon refused (zeros); the relog's `0x0225` | S7; items. Partly `saved_positions_and_body_changes`. Eyes: the window |
| 17.2 Use a saved position | B | `0x0221`; a step cancels; at the end `0x020B` at the spot and the stone gone; an empty slot: the item error | S7; items |
| 17.3 Appearance Change Scroll | B | `0x0226` to the user and to a second bot at once; after a relog the `0x0101` record has the new looks | S7; pair, items. Partly `saved_positions_and_body_changes` |
| 17.4 Sex Change Scroll | B | with sex-bound equipment (special 64, 65) `0x0228` | S7; items. Partly `saved_positions_and_body_changes` |
| 17.5 Experience wheels | B | on map 18 or 30 past half: `0x050D` and the experience at the level's start; below half or on another map: the error | S7; items, self |
| 18.1 Summon a mount | B | `0x0217` to the user and a second bot; after 5 s (3 s) the mounted state; again within 10 or 20 s refused | S7; pair, items. Partly `summoning_a_mount_and_getting_off` |
| 18.2 What stops a summon | B | a step or a monster's blow cancels it | S7; mobs, items. Partly `summoning_a_mount_and_getting_off` (sitting, no mount) |
| 18.3 Riding | B | mounted: `0x0502`, `0x0511` and item skills refused, a potion used; a blow, taking the mount off, or the summon key again: on foot | S7; mobs, items, skills |
| 18.4 Mounts and map changes | B | after a gatekeeper or portal to a field map still mounted in the zone entry; into a dungeon on foot | S7; npc, items |
| 18.5 Two on one mount | B | `0x021D`, `0x021E` yes, both mounted to a third bot; `0x021C`; a hit puts both down; the refusals; 30 s lapse | S7; pair, wait. Unit `two_ride_one_mount_and_a_hit_puts_both_down`, `leaving_puts_a_passenger_down_and_tells_an_asker` |
| 19.1 Link a lapis | B | `0x0801`: 4,095 less VG/10 taken, the lapis used; the success rate over many links (about 41 % + level/20, a hammer's percentage, at most 50 %); the gem in `character_items`, also after a relog | S8; npc, self. Partly `linking_at_the_blacksmith_and_cloak_badges`. Eyes: the character window |
| 19.2 Operator's Exclusive | B | every link succeeds, the Max Craft Lapis too | S8; npc |
| 19.3 A lapis that does not fit | B | a wrong lapis, the same twice, no room: no answer, no change | S8; npc. Partly `linking_at_the_blacksmith_and_cloak_badges` (the cloak) |
| 19.4 Linking away from a blacksmith | B | `0x0801` far from every blacksmith: no answer | S16 |
| 19.5 A dangerous lapis | B | failing without a charm: `0x0206`, the row gone; with a Lucky Charm one charm used instead, also on success | S8; npc |
| 19.6 Extract | B | `0x0802` is 33 bytes with the right gold; on success the gems in the places it names (`character_items`); failure loses them; no free places: nothing | S8; npc, self |
| 19.7 Enchant | B | `0x0805`: 2,500,000 taken; step 0 to 1 at about 70 % (weapons) and 99 % (armour) over many tries; the craft name +1 in `character_items`; a second bot's `0x0507` shows it; no material: nothing; the dangerous Lapisia destroys on failure | S8; npc, pair |
| 19.8 Absorption | B | `0x0525` with the value; the HP lost is the blow less it, at least 1 | S8; mobs |
| 19.9 Recreation Rune | B | new craft stats in `character_items`, the enchant kept, the rune gone; on a quest reward refused | S8; items |
| 19.10 Cloak badge | T | | `linking_at_the_blacksmith_and_cloak_badges`. Eyes: others see it |
| 19.11 Remake | B | `0x0807`: three of one item become one; the same item named three times: nothing | S8; npc |
| 20.1 Craft stats on monster drops | B | a monster's gear picked up (`0x0205`) with craft stats; `character_items` the same after a relog, enchant 0; worn: the maxima packets | S8; mobs, ground, self |
| 20.2 No craft stats on bought gear | B | bought gear without; the Recreation Rune works; `0x0808` and remake refused | S8; npc, items |
| 21.1 Blows between the factions | B | `0x0502` results both ways; a same-country target refused; out of reach: result 5 | S5; pair (the bot has the rest today) |
| 21.2 The kill | B | `0x0504` killer kind player, `0x0207` 2,160 to the killer, `characters.kills` 50 and `deaths` 50, the view's kill-count packet (`0x020E`) | S5; pair, self |
| 21.3 The victim's loss | B | `0x0401` at the victim's feet, the killer's; the victim's `0x0205` refused, the killer's taken; gold now and then; the victim's `character_items` after a relog | S5; pair, ground |
| 21.4 The victim's experience | B | `0x0551`; `characters.exp` 5 % of the level lower | S5; pair, self |
| 21.5 A monster's kill of record | B | the monster did most: `0x0504` names it, kills and deaths unchanged, nothing dropped; the other way round: the player's kill | S5; pair, mobs. Unit `the_killer_of_record_did_the_most_damage` |
| 21.6 Full HP clears the record | B | after full HP a monster's kill is the monster's | S5; pair, mobs, items |
| 21.7 A party's player kill | B | three bots: both members' `0x0207` and kill, the item into a member's bag, the gold split | S5; pair (three). Unit `a_party_shares_a_player_kill_and_what_the_victim_loses` |
| 21.8 No player kills on maps 40 and 42 | B | `0x0502` refused between the factions there | S5; pair |
| 21.9 The reward panels | B | `0x0218`; the kill reward (`0x0219`): `stat_point` +1, then +2, then nothing; the death reward (`0x021A`): 100, 200, nothing; the steps after a relog | S5; pair, self. Storage: postgres and store_memory `pvp_rewards_and_the_stat_reset_are_saved_with_their_steps`. Eyes: the panel |
| 21.10 A Stat Reset Stone and the steps | B | the kill steps back to the first (the next `0x0218`), the death steps kept | S5; items |
| 22.1 An attack skill on a player | B | `0x0511` 134 on the enemy hits; on a same-country player: the wrong-target result | S5; pair (the bot has skills on players). Unit `skills_hit_enemy_players` |
| 22.2 A debuff, damage over time | B | skill 61: the victim's steps refused for the time, its `0x050D`; 135: HP every 3 s | S5; pair, skills. Eyes: the icon |
| 22.3 An area skill | B | `0x0513` to the enemy, `0x0519` on the monster, nothing to the same-country bot inside | S5; pair (three), mobs, skills |
| 22.4 A kill by a skill | B | as 21.2; the attacker's attack ends | S5; pair |
| 22.5 Blows go on after a skill | B | after `0x0502` and a skill, `0x0502` results keep coming with no new request | S5; pair (the bot today asks again; this scenario must not) |
| 22.6 No skills on map 42 | B | every `0x0511` refused there, buffs on oneself too; on a monster it works | S5; mobs, skills |
| 22.7 Goddess Blessing | B | the item used (`0x050A`); every Fury bot `0x020F` 750; the user's maxima +6 %; after a relog `0x0211` 750 | S5; pair, items, self |
| 22.8 The other five, the top | B | the counts to 12,288; Light 0; further blessings refused and kept; 10 minutes later Fury 0 and the maxima back | S5; items, wait (10 min). Eyes: the countdown |
| 22.9 Each player kill counts | B | `faction_kill_counts` +1 for the killer's faction; kept through a restart | S5; pair, restart. Partly `kill_count_false_survives_loading_the_saved_counts`; postgres `faction_kill_counts_are_kept_per_server` |
| 23.1 Ask, refuse | B | `0x2401` to the target; `0x2402` no: the rejection to the asker | S4; pair |
| 23.2 No answer | B | 10 s: the no-response result to both | S4; pair, wait (10 s) |
| 23.3 The stakes window | B | `0x2402` yes: `0x2407` to both; stakes (`0x240A`, `0x240C`) shown to the other (`0x240D`); a change after `0x2409` clears both | S4; pair. Partly `staking_an_item_and_moving_it_closes_the_stakes_window_and_nothing_is_taken`; unit `a_duel_is_asked_answered_staked_and_fought` |
| 23.4 What closes the window | B | `0x2408` to both after a close, an item move, a step over 40 | S4; pair. Partly the same test (a move); unit `the_stakes_window_closes_on_trade_ends_and_steps_away` |
| 23.5 Both ready | B | the window closed, the stakes out of `character_items` and `characters.money`, the countdown, `0x2404` 5 s later | S4; pair, self |
| 23.6 No blows before the start | B | `0x0502` refused before, landing after (one faction) | S4; pair |
| 23.7 The kill ends it | B | `0x2405`; both stakes `0x0401` at the two feet, the winner's; the loser's `0x0205` refused for 30 s; kills, deaths, items and experience unchanged; `victories` and `defeats` 1 and 1 | S4; pair, ground, self |
| 23.8 Giving up | B | the give-up answered to both; each own stake on the ground at its feet; the counts unchanged | S4; pair, ground |
| 23.9 Out of the area | B | a step over 40 from the centre ends it; stakes back on the ground | S4; pair. Unit `a_step_out_of_a_duel_area_ends_the_duel` |
| 23.10 A monster's blow | B | a monster's blow on one ends it; stakes back | S4; pair, mobs |
| 23.11 No heals between duellists | B | a party heal or buff's `0x0513` does not name the partner | S4; pair, skills |
| 23.12 Leaving during the fight | T | | `stakes_leave_with_their_owner_in_one_save_or_all_on_the_ground` |
| 23.13 A debuffed player cannot be asked | B | the refusal code to the asker | S4; pair, skills |
| 24.1 The setup window | B | on map 42, sitting: `0x2301`, `0x2305` the Apples at 100; a bound or quest item: no answer | S13; pair. Partly `a_personal_shop_sells_part_of_a_stack` (equipment). Eyes: the window |
| 24.2 Open, the sign | T | | `a_personal_shop_sells_part_of_a_stack` (opened, `0x0523` to the other). Eyes: the sign drawn |
| 24.3 The sign for a newcomer | B | a bot entering the view (or relogging nearby) gets `0x0523` after `0x0201` | S13; pair |
| 24.4 The visit window | T | | `a_personal_shop_sells_part_of_a_stack` |
| 24.5 Buying 4 on map 42 | B | 400 off the buyer, 380 to the seller with the commission message, the seller's stack 6; the rows the same after both relog | S13; pair, self. Partly `a_personal_shop_sells_part_of_a_stack` (no commission off map 42) |
| 24.6 Buying the rest | B | the seller's shop place and bag place empty; the visitor's list empty | S13; pair |
| 24.7 More than is left, too little gold | T | | `a_personal_shop_sells_part_of_a_stack` |
| 24.8 Closing the market | B | back to setup: the closed message, `0x0523` down, the visitor's `0x230C` | S13; pair |
| 24.9 What ends the shop | B | standing, a blow, an item move, an item use: the shop ends, the sign goes, the visitor's window closes | S13; pair, mobs, items. Partly `a_personal_shop_sells_part_of_a_stack` (standing) |
| 24.10 No party with a shop | B | a party invite to or from the seller: code 1 | S13; pair. Unit `a_player_with_a_shop_is_busy_for_parties` |
| 24.11 A trade request ends the shop | B | `0x2302` first, then the trade | S13; pair |
| 24.12 A visitor back from another map | B | `0x2309` works again (deviation 4) | S13; pair. Unit `leaving_the_map_takes_the_visitor_off_the_sellers_list` |
| 25.1 Before a war | B | `0x0502` between the two same-country masters refused | S12; pair |
| 25.2 The request, no answer | B | `0x2501` to the target; 10 s: the no-response to the asker | S12; pair, wait |
| 25.3 Refused | B | `0x2502` no: the rejection | S12; pair |
| 25.4 Accepted, the countdown | B | `0x2504` to both, the start about 5 s after; blows accepted during the countdown | S12; pair. Eyes: the sound |
| 25.5 Fighting | B | blows and skills land both ways | S12; pair, skills |
| 25.6 No duel during a war | B | `0x2401` ignored | S12; pair |
| 25.7 Out of the area | B | a step over 40 from the point: the out-of-area result, Rangers lose (`0x2505` to both) | S12; pair. Unit `a_step_out_of_a_war_area_takes_the_player_out_of_the_war` |
| 25.8 A kill in the war | B | the defeat and win results; no experience lost, `kills` and `deaths` unchanged, nothing dropped | S12; pair, self |
| 25.9 Leaving during the war | B | logout: disconnected; a map change: out of area; then the other's win | S12; pair |
| 25.10 No heals between them | B | heals and buffs do not name the other | S12; pair, skills |
| 25.11 Asking a player without a guild | B | the refusal code | S12; pair |
| 26.1 Lapis skills on normal hits | B | after hits (not misses, not the killing blow), `0x0517` of skills 1 and 205 on the monster at about their rates; a hit wakes a sleeping one | S6; mobs. Unit `weapon_lapis_strike_the_monster_hit_and_armour_lapis_the_monster_hitting` |
| 26.2 Lapis skills on a skill's hit | B | the lapis `0x0517` before the `0x050C` costs | S6; mobs, skills. Unit `a_skill_hit_sets_off_the_weapon_lapis_before_the_costs` |
| 26.3 Lapis skills between players | B | in a duel: the weapon lapis on the target, the armour sleep back, once more, no further | S4; pair. Unit `armour_lapis_strike_back_at_players_until_both_guards_are_set` |
| 26.4 No errors, one set per hit | B | the captured log; one set of lapis skills per hit | S6; mobs |
| 27.1 The obelisk on map 18 | B | `0x2101` after the weather; the obelisk and its guards `0x0601`, no `0x0603` | S15; mobs. Eyes: the minimap mark |
| 27.2 Light kills it | B | its guards `0x0602` at once; `0x2103` to Light bots, nothing to a Fury bot; `0x2102` to the map; `0x020F` +1,366 to every Light bot | S15; pair, mobs |
| 27.3 Light's obelisk rises | B | about 3 min 10 s later its `0x0601` with Light's guards; a Light bot's attack on it refused | S15; mobs, wait (4 min) |
| 27.4 Fury takes it | B | the counts (Light −1,366, its grade down), the two messages by faction, Fury's obelisk 3 minutes later | S15; pair, mobs, wait |
| 27.5 A guard's respawn | B | a killed guard back after its respawn time, one at a time | S15; mobs, wait |
| 27.6 A restart | B | the obelisk rises as `obelisk_owners` says | S15; restart. Unit `saved_owners_raise_their_obelisks_and_a_capture_takes_the_guards` |
| 27.7 The top grade | B | every obelisk and guard `0x0602`, `0x2102` back to the base, nothing for 10 minutes, then the base countries' | S15; items, wait (10 min). Unit `obelisks_fall_to_their_killer_rise_with_guards_and_reset` |
| 27.8 No errors | B | the captured log | S15 |
| 28.1 Create a union | B | the union request in a party: 6532 to both with the union list (`0x0B0B`), TestPriest sub-leader | S14; pair. Unit `unions_form_take_members_and_break_up` |
| 28.2 The union window's data | B | `0x0C0C` to `0x0C13` for the other member (HP, buffs, death, position, level) | S14; pair. Eyes: the window |
| 28.3 Kills in a union | B | each `0x0207` 73 % of the party-of-two figure; gold shared; gear to the leader with `0x0C14`; potions and lapis on the ground as the killer's | S14; pair, mobs, ground. Unit `a_union_led_for_loot_hands_the_leader_its_items` |
| 28.4 Config Union, random | B | `0x0B0F`: 6517 to both, sub-leader and groups kept; loot to a random member near | S14; pair, mobs |
| 28.5 Move Group | B | `0x0B12` shown to both; party buffs and the party heal still reach (deviation 6); a heal without the caster does not | S14; pair, skills |
| 28.6 `/join` | B | a third bot's `0x0B11`: joined (207) and its own `0x0B0C`; its party chat reaches the union; auto-join off: 6536 | S14; pair (three), chat |
| 28.7 Delegate | B | `0x0B13`, `0x0B17`: 6514, 6515, 307, 308 | S14; pair |
| 28.8 Invitations | B | `0x0B14` and `0x0B18`: the question, yes joins, no nothing | S14; pair |
| 28.9 Kick | B | `0x0B1A`: 6533 to the kicked, 6534 to the others; with two the union ends | S14; pair |
| 28.10 Leave, dismantle | B | `0x0B0D`, `0x0B16`: 305 and 6531; nobody in a party afterwards | S14; pair |
| 28.11 Union chat | B | the leader's `/raid` (`0xF10A`) to every member, a plain member's to nobody; `/p` to every member | S14; pair, chat. Eyes: pink in the centre |
| 28.12 No errors | B | the captured log | S14 |
| 29.1 Crocodiles, `AI` 11 | B | on map 47 no move until within 24; then blows; at half HP about 1.5 times the damage; the monsters within 10 start on the bot | S15; mobs (a level-60 bot) |
| 29.2 Helltooth, `AI` 13 | B | at 15 % HP the bot's blows do much less (statistics) | S15; mobs |
| 29.3 Named scorpions, `AI` 17 | B | the opening line (`0x1109`, `0x110A`); at 25 % a cast (`0x060B`), maybe a run (`0x0603`), a cast again | S15; mobs |
| 29.4 Scorpion guards, `AI` 16 | B | at 20 % a run to an idle monster; the monsters within 7 start on the bot | S15; mobs |
| 29.5 Female scorpions, `AI` 19 | B | at 10 % random runs; the monsters within 10 come; fighting again 20 from where it began | S15; mobs |
| 29.6 Too far: home and full HP | B | over 45 away: home and full (`0x0305`); attacked again: the script starts over, the line again | S15; mobs |
| 29.7 Two players on one | B | the monster's blows turn to the second bot; it still casts at its marks; one bot killed: it goes on without its opening line | S15; pair, mobs |
| 29.8 Misses at 50 % | B | an `AI` 17 at 50 %: every blow and skill a miss for about 5 s | S15; mobs |
| 29.9 No errors | B | the captured log | S15 |
| 30.1 B picks the server at once (ticked) | T | | `a_lost_connection_leaves_the_character_in_the_world_for_a_while`, `a_newer_login_ends_the_older_connection` |
| 30.2 No errors | B | the captured log | S2 |
| 31.1 Portal 6 alone | B | `0x020A` answered 8042, no move | S15; npc. Mechanics: `portals_check_faction_and_map_and_move_players` |
| 31.2 Into map 65 as a party | B | both `0x020B` to map 65 (313, 29, 341), each sees the other (`0x0201`), monsters 2460 to 2463 in view; "instance zone made" once | S15; pair, mobs. Unit `party_instance_zones_take_a_party_count_its_players_and_go_when_empty` |
| 31.3 The summoner 2471 | B | within 6: its line (`0x1109`, `0x110B`); every blow a miss | S15; mobs. Eyes: pink in the centre |
| 31.4 "Guards! Kill them!" | B | two of 2464 to 2467 `0x0601` at (220, 180); 2471 `0x0603` to about (173, 179), then `0x0602` with no `0x0606` | S15; mobs. Unit `a_lua_monster_speaks_summons_walks_off_and_opens_its_zones_portal` |
| 31.5 "Section 4" | B | portal 1 answers nothing before a floor boss dies; after one dies it moves the bot to (87.5, 33, 180) | S15; mobs, staff (a staff kill of the 197,874-HP boss) |
| 31.6 Portals 2 and 0 | B | portal 2 to (221, 31, 180), portal 0 to map 67 | S15; npc |
| 31.7 Out of the party on map 65 | B | the bot stays; portal 2 then refused | S15; pair |
| 31.8 Relog on map 65 | B | the burst on map 47 at about (125.6, 10, 454.1) | S15 |
| 31.9 Death on map 65 | B | `0x0551` on map 47 at that spot | S15; mobs |
| 31.10 The zone released | B | both out: "instance zone released" about 5.5 minutes later; in again: 2471 in place, portal 1 closed; back before: the old zone, a fresh 5.5 minutes | S15; pair, wait (6 min) |
| 31.11 Map 64's hours | B | outside the hours: 6600; inside with a party of two: 6601 (the run's clock decides which half) | S15; pair |
| 31.12 No errors | B | the captured log, no "Lua error" | S15 |
| 32.1 Round a blocked patch | B | map 1's dwarf bandits (2023) at (497, 1137): after the hit its `0x0603` steps go round the blocked cells and its blow reaches the bot at (502, 1128); the Kloth dwarf warriors (118) the same | S15; mobs. Eyes: short straight runs |
| 32.2 Running off sideways | B | each `0x0603` run heads for where the bot was when the run began | S15; mobs |
| 32.3 Out of reach | B | the steps stop, the monster idles; "monster steps in the last minute" keeps coming | S15; mobs |
| 32.4 Home blocked | B | lured round a corner, past 45 from home: its path home retraces its steps | S15; mobs |
| 32.5 Map 65 after the change | B | 2471 still walks off; the floor bosses' full steps 400 ms sooner | S15; mobs |
| 32.6 No errors | B | the captured log | S15 |
| 33.1 A guard's one blow (ticked) | B | a Fury bot within 20 of a Light guard: `0x0E03` runs, `0x0E05` one blow, `0x0504` killer kind 3 | S15; npc |
| 33.2 The absorption armour | B | the first `0x0E05` leaves 1 HP with `0x0525` 20; the next kills | S15; npc, items |
| 33.3 A guard gives up | B | over 30 from its post the guard's `0x0E03` go home | S15; npc |
| 33.4 Guards and monsters | B | a staff bot makes a monster (`0xF704`) within a guard's reach: `0x0E06`, `0x0606` with kind 3 (no shipped spot does) | S15; staff, npc. Unit `guard.rs` |
| 33.5 No errors (ticked) | B | the captured log | S15 |
| 34.1 The house portal before buying | B | `0x0D28` reason 6, no move | S12; npc |
| 34.2 Buying the house | B | `0x0D34`: 50,000,000 off, `guilds.buy_house`; again: 8029 | S12; npc. Storage: postgres `an_etin_return_and_the_house_purchase_are_each_one_transaction_for_a_member_and_the_master` |
| 34.3 Return Etin (ticked) | B | `0x0D35`: both stacks gone, `guilds.etin` 5050 | S12; npc |
| 34.4 Into the house | B | portal 2 to map 51 (491, 42, 328), the house NPCs in view (`0x0E01`); "guild house zone made" | S12; npc. Unit `guild_houses_open_one_zone_per_guild` |
| 34.5 Upgrade the gatekeeper | B | `0x0D25` to level 1: Etin 4050 (`0x0D24`); to 3: 8004; after a relog `0x0D24` level 1; `guild_npc_levels` | S12; npc |
| 34.6 Upgrade the weapons merchant | B | Etin 3950 | S12; npc |
| 34.7 The house's weapons merchants | B | `0x0702` at 195 for 95 % (90 % after the upgrade); 198: 8027, nothing bought; after the upgrade 196 sells | S12; npc |
| 34.8 The potion merchant | B | 203 at 90 % | S12; npc |
| 34.9 The house's gatekeepers | B | `0x020C` at 36 costs nothing; 38 refused | S12; npc |
| 34.10 The house's blacksmith | B | repair at 99 %, link and extract at 90 % (the gold deltas) | S12; npc |
| 34.11 Relog in the house, the stone | B | the burst on map 53 at (50, 7, 87); the Guild House Teleport Stone: 5 s later in the house, one stone gone | S12; items |
| 34.12 The house zone released | B | all out: "instance zone released" about 2.5 minutes later; in again: a new zone with the same `0x0D24` levels | S12; wait (3 min) |
| 34.13 No errors | B | the captured log | S12 |
| 35.1 The portal question (ticked) | B | after the start (`ranking_times` set to the run's hour) the bot's `0x020A` at portal 0 is answered with the question (`0x020A` reason 5); no: nothing; yes (the client's `0x0227` with the portal): map 50, the guild's zone, "ranking battle entry" | S12; npc |
| 35.2 No guild | B | 8038, no question | S12; npc |
| 35.3 Map 50's portals | B | they move inside the zone with no question | S12; npc |
| 35.4 Kills on map 50 | B | no gold on the ground, items as usual; `0x0D27` points (2 or 3 low, 1 high) | S12; mobs, ground |
| 35.5 Death or relog on map 50 | B | back on map 53; the portal then 8040 | S12; mobs |
| 35.6 Two members | B | each enters once; after the update the guild's points above its kill points alone (`guild_ranking`) | S12; pair, wait |
| 35.7 The closing notices | B | `0x0D26` at end −10 and −1 minute; at the close everyone inside `0x020B` to map 53, "ranking battle closed moved=…" | S12; wait (the window) |
| 35.8 The update | B | two minutes later the notice, `0x0D37` with the ranking and points, the `guild_ranking` row; guilds without points 31 | S12; wait |
| 35.9 The house's upkeep | B | with Etin above the keep: `guilds.etin` down by 2,000 and the upkeep, the house open; without: closed (`0x0D28`) | S12 |
| 35.10 No points (ticked) | B | unranked, the house closed (reason 3) | S12 |
| 35.11 A restart before the update | B | "a ranking update was left due", the update at start | S12; restart |
| 35.12 No errors (ticked) | B | the captured log | S12 |
| 36.1 The window at the keeper | C | what the window shows (the server's `0x0D29` is S12's) | |
| 36.2 Into the guild bank | B | `0x0D31` twice, no gold, `guild_bank_items` rows | S12; npc. Storage: postgres `the_guild_bank_moves_items_with_the_money_and_loads_with_the_guilds` |
| 36.3 A combine in the bank | B | one stack of 10 | S12; npc |
| 36.4 Bound food | B | no answer | S12; npc |
| 36.5 The copperbar | B | in and out with no gold | S12; npc |
| 36.6 Out, the fee | B | `0x0D32`: 55 gold | S12; npc |
| 36.7 The slots past 40 | B | refused with the message; after the upgrade (200 Etin) up to 80 accepted | S12; npc |
| 36.8 After a relog | B | `0x0D29` has the item | S12; npc |
| 36.9 A rank-9 member | B | `0x0D29` lists the items; its `0x0D31` refused (not authorized) | S12; pair, npc |
| 36.10 Promoted to rank 3 | B | its item goes in and the master's open window gets it at once; out, onto a taken slot, inside moves: refused | S12; pair, npc |
| 36.11 The master's moves seen | B | a take-out leaves the member's window; a move inside follows there | S12; pair, npc |
| 36.12 Onto bound food, onto the apple | B | onto the bound food nothing; onto the Green Apple a swap and the fee | S12; npc |
| 36.13 Disband with a full bank | B | refused, the guild kept | S12 |
| 36.14 No errors | B | the captured log | S12 |
| 37.1 Invisible at login | C | whether the other client draws TestVail (open: this client draws shape 13, section 37's note); the server half: `staff_come_in_hidden_and_show_themselves_on_request`; the guards leaving it alone is S10's | |
| 37.2 `/char off`, `/char on` | C | drawn or not; the server half: `staff_come_in_hidden_and_show_themselves_on_request` | |
| 37.3 `/recallitem` | B | `0xF703` answered, the Apple's row gone, the player's bag place emptied | S10; staff |
| 37.4 `/warning`, `/watch` | B | `/warning` is tested (`staff_come_in_hidden_and_show_themselves_on_request`); `0xFA08`: the answer with the map and position | S10; staff |
| 37.5 `/stopon`, `/stopoff` | B | `0xFA0F` from the staff bot: the player's steps refused (`0x020B`) until the minute ends or `0xFA10` | S10; staff, pair. Partly `a_timed_move_ban_ends_by_itself_in_the_world` (the ban's end, put in through the zone's order queue, not as the staff packet, and no step checked) |
| 37.6 `/amove` | B | `0xFA09`: the GM's `0x020B` at the player | S10; staff (the test covers `0xFA0A` only) |
| 37.7 `/guildrank`, `/gmove`, `/guildpoint` | B | `0xFA14`, `0xFA12` into map 51 with `use_house` 1, `0xFA15`: the `guilds` rows | S10; staff. Storage: postgres `operator_commands_read_and_write_accounts_guilds_quests_and_events` |
| 37.8 `/server off`, `/server on` | T | | `server_off_refuses_new_connections_until_on`. Eyes: fixes.dll sends `F707` |
| 37.9 `/apower`, `/apowercan` | B | `0xF601` 2: `accounts.status` 32 and the player told; `0xF602`: 0 | S10; staff. Partly `a_staff_member_moved_to_another_level_loses_the_console_at_once`. Eyes: the client's message |
| 37.10 `/aban`, `/abancan` | T | | `account_bans_notify_and_disconnect_and_can_be_lifted`; login_flow `blocked_accounts_get_their_message_only_with_the_right_password` |
| 37.11 `/pvpoff`, `/pvpon` | B | with `/char off` and `/attack off`: the player's `0x0502` refused, the guards' `0x0E05` still come; `/pvpon`: blows land | S10; staff, pair, npc |
| 37.12 `/questoff`, `/queston` | T | | `a_closed_quest_cannot_be_started_until_opened_and_event_tags_are_kept`; postgres `operator_commands_read_and_write_accounts_guilds_quests_and_events` |
| 37.13 `/eventadd`, `/eventrem` | T | | `a_closed_quest_cannot_be_started_until_opened_and_event_tags_are_kept` |
| 37.14 No errors | B | the captured log | S10 |
| 38.1 `/request GM`, `/UQCOUNT`, `/UQGET` | T | | `players_ask_the_staff_and_staff_take_and_answer_the_questions` |
| 38.2 The fourth button | T | | `players_ask_the_staff_and_staff_take_and_answer_the_questions` |
| 38.3 Four questions, the first three buttons | T | | `players_ask_the_staff_and_staff_take_and_answer_the_questions` |
| 38.4 A taken question after a relog and a restart | T | | `a_staff_member_leaving_gives_its_question_back`; postgres `user_questions_are_stored_taken_answered_and_loaded_open` |
| 38.5 `/event on`, `/event off` | B | `/event on`: the player's HP at its maximum (`0x0521`) and the whisper; `/event off` with a skill buff and an item buff on: the skill buff's `0x050E`, the item buff that survives death kept, the whisper | S10; staff, pair, items. Partly `staff_cure_players_on_their_map_and_not_the_ones_nobody_has` (the answers and whispers) |
| 38.6 `/partysummon` with a party | B | `0xF90C`: both members `0x020B` to the spot | S10; staff, pair. Partly `staff_summon_players_to_a_spot` (no party) |
| 38.7 `/gmnotice`, `/notice` | T | | `staff_notices_reach_who_they_name_and_repeat_until_stopped` |
| 38.8 `/cnotice` | T | | `staff_notices_reach_who_they_name_and_repeat_until_stopped` |
| 38.9 `/wnotice`, `/znotice` | T | | `staff_notices_reach_who_they_name_and_repeat_until_stopped` |
| 38.10 Repeats stop when the GM leaves | B | `/znotice 15`, then the GM's logout: no repeat afterwards | S10; staff, wait |
| 38.11 `/bnotice` | C | Korean input in the client; the server's `/bnotice`: `staff_notices_reach_who_they_name_and_repeat_until_stopped` | skip |
| 38.12 `/iclear`, `/eclear` | T | | `staff_empty_the_bags_and_the_equipment_and_kick`. Eyes: the looks |
| 38.13 Staff protection | T | | `staff_are_protected_from_lower_ranked_staff` |
| 38.14 `/akick` | T | | `staff_are_protected_from_lower_ranked_staff` |
| 38.15 No errors | B | the captured log | S10 |
| 39.1 No quest item without the quest | B | ten or more kills of 2015: no `0x0401` of 27/2 | S9; mobs, ground |
| 39.2 With quest 9 | B | about 60 % of kills leave a 27/2; five `0x0205` | S9; npc, mobs, ground |
| 39.3 Handing quest 9 in | B | `0x0903`, the five taken, the choice; afterwards no 27/2 | S9; npc, mobs |
| 39.4 Given up | B | after `0x0908` no 27/2 | S9; mobs |
| 39.5 The pick-up refusal | B | in a party, only one with the quest: the other's `0x0205` refused (unavailable quest item), the item stays, the owner takes it | S9; pair, ground |
| 39.6 A party kill | B | the one without the quest kills: the 27/2 on the ground, the one with it takes it | S9; pair, ground |
| 39.7 A member on another map | B | no 27/2 from ten or more kills | S9; pair, mobs |
| 39.8 A quest-starting item | B | monster 108's 27/248 drops for a bot with no quest; any bot may take it | S9; mobs, ground |
| 39.9 The id counter after a restart (ticked) | T | | postgres `the_monster_id_counter_is_kept_per_server` |
| 39.10 Sequence items | B | forced on the test server: the monster id counter placed (through the context in memory, or before the start allowing for the start-up spawns on all 68 maps) so that within N spawns an object id lands on a monster near the bot that carries gold (`def.money != 0`), has a level of 1 to 99, and whose level tens have a non-zero grade in the **first** group, in group order, whose sequence divides the id (a 0 there ends the search: a later group is not asked); the bot watches the object ids of `0x0601`, kills that monster, and its drop has the sequence item, taken with `0x0205`; the id, the group and the grade are the evidence (`drops.rs`, `sequence_item`). `pick` gives nothing for a limited item, so a bounded number of qualifying kills (named in the check) and "not seen in N" | S9; mobs, ground (group D until now: a bot can force it) |
| 39.11 No errors | B | the captured log | S9 |
| 40.1 Outside map 42 | T | | `the_auction_house_registers_sells_and_pays_out` |
| 40.2 Registering, the fee | T | | `the_auction_house_registers_sells_and_pays_out` |
| 40.3 Refused registrations | B | `0x1C08` of the bound stone: 7117; a minimum of 400: 7117 | S13 |
| 40.4 Searching | B | `0x1C01` by part of the name in another case, by category; `0x1C02` same item | S13; pair |
| 40.5 Paging | B | 18 auctions: `0x1C03` pages of 17, newest first, next and back | S13; pair |
| 40.6 Bids | T | | `the_auction_house_registers_sells_and_pays_out` |
| 40.7 A second bid, a bid at the buy-now | B | 7109; at or over the buy-now: no answer | S13; pair |
| 40.8 Buy now | T | | `the_auction_house_registers_sells_and_pays_out` |
| 40.9 Collecting | T | | `the_auction_house_registers_sells_and_pays_out` |
| 40.10 Cancel | B | `0x1C09` with a bid on it: the item to collect (7119), the deposit kept; the bidder's 7134 and its bid to collect | S13; pair |
| 40.11 The end of an auction | B | with `market_auctions` end times moved into the past on the test schema and the server restarted (the auction house is loaded into memory at start, `load_market`): within a minute 7131, 7133, 7130 and the rows (no 7-hour wait) | S13; pair, restart |
| 40.12 The interest list | B | `0x1C15` to `0x1C17`: 7125 up to 10, twice 7127, an 11th 7128, a sold one 7126, remove, clear 7129 | S13; pair |
| 40.13 After a restart | B | the auctions, the items and gold to collect, the interest list | S13; restart. Storage: postgres `the_market_moves_items_and_gold_between_bags_auctions_and_rows` |
| 40.14 `/auctionsearch` | B | `0xFA1A` on map 42: the list; off map 42: the failure | S13; staff |
| 40.15 `/auctionrecall` | B | `0xFA19` with a bid on it: the seller disconnected, the item to the GM's collect, 7134 and the bid back to the bidder, the 120 deposit to the seller (deviation 3); id 0 recalls all | S13; staff, pair |
| 40.16 A level range from the client | C | what the client sends for a level range | |
| 40.17 No errors | B | the captured log | S13 |
| 41.1 `/kick` | T | | `kick_and_ban_notices_are_held_before_the_close` |
| 41.2 `/aban`'s notice | T | | `kick_and_ban_notices_are_held_before_the_close` |
| 41.3 `/server off` twice, on twice | T | | `server_off_refuses_new_connections_until_on` |
| 41.4 The instructor's reset counts | C | the menu's "0 chances left" and "1 chances left"; the server's `0x021B` flags after a use and a relog are S7's | |
| 41.5 Invisible staff in the packet log | T | | `staff_come_in_hidden_and_show_themselves_on_request` (`0x0201` kind 2, then `0x051D` 13; `/char off` 0). The drawing is 37.1 |
| 41.6 Message To Server | T | | `message_to_server_sends_the_next_normal_line_to_everyone`. Eyes: how the line looks |
| 41.7 `/town` | T | | `town_moves_to_the_bind_position_after_standing_still` |
| 41.8 Another player's equipment | T | | `equipment_vg_and_the_priest`; unit `equipment_is_shown_to_the_same_country_only_and_never_for_staff`. Eyes: the window |
| 41.9 The link window's price, VG | B | `0x0555` with the VG; the link's gold delta; after `/set` VG 1000 it is 100 lower | S8; staff, npc. Eyes: the price shown |
| 41.10 The Name Change Stone | B | the guild's member list (`0x0D0D` to `0x0D0E`) and the friend's list (`0x2201`) with the new name after the relogs | S12; pair. Partly `the_name_change_stone_allows_one_rename_at_the_character_screen` and postgres `renames_are_allowed_by_the_stone_and_made_with_the_old_name_kept` (the stone, the rename, `character_renames`) |
| 41.11 The Priest | T | | `equipment_vg_and_the_priest`. Eyes: whether an NPC menu offers it |
| 41.12 `0x0559` kinds 1 and 2 | T | | `item_skills_hit_only_what_may_be_attacked_within_range` (the test sends what no US item makes the client send) |
| 41.13 No errors | B | the captured log | S10 |
| 42.1 An ordinary monster's chase | C | the run without stops as the client draws it; the server half (a `0x0603` every 100 ms step, none late) is a bot check in S15 | |
| 42.2 The crocodiles | C | as 42.1 | |
| 42.3 Giving up without a jump | C | shown home where the server has it (the server's last `0x0603` is S15's) | |
| 42.4 A slowed monster | C | as 42.1 | |
| 42.5 Guards | C | as 42.1 (`0x0E03`) | |
| 42.6 A walking NPC | C | as 42.1 (`0x0E03`) | |
| 42.7 A Lua boss | C | as 42.1 | |
| 42.8 No errors | B | the captured log | S15 |
| 43.1 EXP stone, charm | B | `0x0207` doubled by the stone (tested), 2.2 times with a charm | S7; mobs, items. Partly `an_exp_stone_and_a_gold_item_raise_kills_and_gold` |
| 43.2 Gold drop, charms | B | the gold doubled and one's own drop unchanged (tested); +20 % with the White Tiger, +50 % with the Red Phoenix | S7; mobs, ground, items. Partly `an_exp_stone_and_a_gold_item_raise_kills_and_gold` |
| 43.3 Charms refused, the Red Phoenix's warehouse | B | a weaker or equal charm: `0x050A` failure; the Red Phoenix opens slot 120 and up | S7; items, npc |
| 43.4 Death loss and protections | B | deaths above level 10: `characters.exp` −5 %, −1 % with the White Tiger or the Blue Dragon, nothing with the Red Phoenix or Prevent Of EXP Drop | S7; mobs, items |
| 43.5 The rune buttons | T | | `the_death_windows_resurrection_runes` |
| 43.6 Runes after a duel or a PvP death | B | the rune kinds use no rune: full HP at the bind | S4; pair, items |
| 43.7 PISS, ultimate | B | the plain return uses the Small Ressurrection Rune (half, bind, nothing lost); without a rune: fallen, `deleted_at` and `fallen_at` set, back in the list after the SQL | S7; mobs, items. Partly `an_ultimate_death_without_a_rune_falls` (the fall) |
| 43.8 The 3Hr Continous Res Rune | B | an ultimate character back at half, nothing lost, nothing used | S7; mobs, items |
| 43.9 The log lines | B | "back to life by a resurrection item", "fallen", no errors | S7 |
| 44.1 The premium line at login | C | what the client prints for `0xB103` (the server's `0xB103`: `premium_and_the_billing_storage`) | |
| 44.2 Buying in the mall | T | | `buying_in_the_item_mall`. Eyes: the history tab |
| 44.3 Buying with full bags | B | `0x2602` with too few free places: the full answer, the points unchanged | S11; self |
| 44.4 Too few points | T | | `buying_in_the_item_mall` |
| 44.5 A gift | T | | `gifts_and_the_storages`. Eyes: the storage window |
| 44.6 Gifts refused | T | | `gifts_and_the_storages` |
| 44.7 A gift while logged out | T | | `gifts_and_the_storages` |
| 44.8 Points added in the world | T | | `buying_in_the_item_mall` |
| 44.9 The billing storage | T | | `premium_and_the_billing_storage`. Eyes: the teller's menu entry |
| 44.10 Premium 2 | B | `0x0207` 1.5 times (2 with a stone), quality unchanged, slot 120 and up, the link rate 1.5 times (statistics) | S11; mobs, items, npc |
| 44.11 Premium 1 | T | | `premium_and_the_billing_storage` |
| 44.12 Premium taken away | B | the test build's `mall premium <user> 0` against the scratch schema (section 3.5 of the spec), relog: no premium in `0xB103`, experience as usual, slot 120 and up refused | S11; tools, npc |
| 44.13 The log lines | B | "item mall purchase", "item mall gift", "storage item taken", no errors | S11 |
| 45.1 Normal running is never put back | C | the real client's own pacing on foot and mounted (the bots' runs say nothing of it) | |
| 45.2 After a portal, a gatekeeper, `/town`, a Return | B | steps at full speed (5 a second, 35 at most) right after each: no `0x020B` | S7; npc, items |
| 45.3 After a rebirth | B | the same after `0x0551` at the bind and beside the leader | S3; pair, mobs |
| 45.4 After Charge | B | Charge 56 on a monster about 20 away, then steps: no refusal | S6; mobs, skills |
| 45.5 Lag | C | the real client's stuttering connection | |
| 45.6 The client's real speeds | C | the real client's "move window" averages (needed for deviation 4) | |
| 46.1 Fire Thorns on an enemy | B | a hit on the enemy every 3 s, none on the Light bot beside the mage | S5; pair (three), skills. Unit `fire_thorns_hit_enemy_players` |
| 46.2 A Fire Thorns kill | B | `0x0504` by the mage, its `kills` +1, the usual rewards | S5; pair, skills. Unit `fire_thorns_kill_a_player_without_stopping_the_attack` |
| 46.3 Fire Wall | B | a hit each second inside, none to Light, none outside | S5; pair, skills. Unit `fields_hit_enemy_players` |
| 46.4 A Fire Wall kill | B | the mage's kill while it stands near | S5; pair, skills |
| 46.5 Trap | B | 15 % of the current HP once, the trap gone | S5; pair, skills. Unit `a_trap_takes_a_player_once_whatever_its_state` |
| 46.6 A hidden victim | B | `0x051D` 0, then the hit | S5; pair, skills |
| 46.7 Maps 42 and 40 | B | no hit from either | S5; pair, skills |
| 46.8 What the client draws | C | the hit's number and animation | |
| 47.1 `/mera` on an obelisk | B | it and its guards `0x0602`, no `0x2102`; about 3 minutes later `0x0601` again | S15; staff, wait. Unit `mera_takes_an_obelisk_away_and_it_rises_again` |
| 47.2 `/mera t` | B | `0x2102` back to the base; it rises 3 minutes later as the base's | S15; staff, wait |
| 47.3 Cloron and Fantasma | B | map 14's 871 at (203.6, 619.96): its death opens portal 1 (`0x020A` moves); "boss due" about 12 h ± 1 h; map 17's 901 the same | S15; staff, npc |
| 47.4 Bosses with followers and chests | B | 872 and its 8 followers: the death takes them, 10 chests (1970) in view; map 17's 902, 11 chests | S15; staff, mobs |
| 47.5 The dragons | B | map 19's 1974; 5 s after its death 1977 and 14 followers; 1977's death: followers gone, 16 chests, portal 8 to map 48; map 20 for Fury | S15; staff, mobs, npc |
| 47.6 Map 48's doors | B | each kill opens its door (1001 to 1007); 1714 and 1700 have a second stage; map 49 the same | S15; staff, mobs, npc |
| 47.7 Map 67 | B | 2469's death makes 2470 | S15; staff, mobs |
| 47.8 Map 64 | B | 2414 not standing; its first "boss due" 45 minutes to 60 hours away; nothing errors | S15 |
| 47.9 The ranking map's bosses | B | three bosses in the guild's zone; 1855's death opens portal 3 of that zone only | S15; staff, npc (S12's ranking setup) |
| 47.10 `/mera` on a boss | B | its followers gone, the next stage after its respawn ("boss due"); a last stage: the door and the chests | S15; staff, mobs. Unit `mera_on_a_boss_moves_its_chain_on` |
| 47.11 A restart | B | every chain starts afresh | S15; restart |
| 47.12 No errors | B | the captured log | S15 |
| 48.1 Entering and leaving | B | 107 (T1 the address, T2 money, bank and cash, T3 points, T4 stats) and 232 'Enter'; 108 (T2 `firstmoney`) and 232 'Leave' | S1 |
| 48.2 Picking up | T | | `picking_up_gold_and_items` |
| 48.3 Buying and selling | T | | `buying_and_selling_at_a_merchant` |
| 48.4 The warehouse | T | | `using_the_warehouse` |
| 48.5 Dropping and picking up | T | | `dropping_items_on_the_ground` |
| 48.6 A trade | T | | `two_players_trade_items_and_money` |
| 48.7 Skills, stats, levels | B | 141 at learning; 151 to 156 (tested in `spending_stat_points`) and 146 (tested in `killing_a_monster_gives_experience_and_a_level`) | S6; skills |
| 48.8 Deaths | B | a death to a monster: 102 (V1 the monster, T1 its name), 105, 106 (V2 1); the 200 s timer: 106 with V2 5 | S1; mobs, wait (200 s). Partly `the_death_windows_resurrection_runes` |
| 48.9 Chat rows | B | `chat_log` types 1, 2 (tested in `two_players_see_each_other`), 3, 4, 6; an apostrophe kept as one | S3; pair, chat |
| 48.10 Quests | B | 131 and 133 (tested in `quests_are_taken_counted_handed_in_and_given_up`); the reward's 111 with T2 `ItemCreate` | S9; npc |
| 48.11 Party and guild | B | 210 and 211 with the party's number; 175, 178 for both, 179 with V2 1 | S3, S12; pair |
| 48.12 The mall and the auction house | B | 113 with T2 `PointItem`; 216, 218 and the seller's 222 with one unique id | S11, S13; pair |
| 48.13 Staff | T | | `staff_make_items_into_their_own_bags` |
| 48.14 Times and names | B | the rows' times are the actions'; names with an apostrophe or Hangul as typed | S1. Partly postgres `the_game_log_writes_action_and_chat_rows` |
| 48.15 No dropped rows | B | no "game log could not be written", no "game log queue is full" | S1 |
| 49.1 `/cwatch` answers | B | `0xFA0B`: 272; a name nobody has online: 2017 | S10; staff |
| 49.2 The `[Listen]` line | C | how the DLL shows the copies; the copies (`0xF502`): `a_listening_gm_gets_copies_of_the_players_lines_until_it_stops` | |
| 49.3 Every channel's copy | B | copies of whisper, party, guild, shout, trade and zone lines with their kinds; none for lines received; none for refused lines | S10; staff, pair, chat. Partly `a_listening_gm_gets_copies_of_the_players_lines_until_it_stops` |
| 49.4 `<` and colour codes | C | what the DLL shows | |
| 49.5 `/cwatch off` | T | | `a_listening_gm_gets_copies_of_the_players_lines_until_it_stops` |
| 49.6 The watched player relogs | B | no more copies; `0xFA0C` then 2018 | S10; staff, pair |
| 49.7 Other features through the DLL | C | auctions, mail and the time through the wrapped handler | |
| 49.8 The log and the rows | B | "gm command" for `FA0B`, `FA0C`, "gm listens to a player's chat", `game_log` 180 with T1 `FA0B`, `FA0C` | S10 |
| 50.1 Item buffs through a duel death | B | a Life Elixir (207) and a stat potion `0x050D`, a class buff; after the duel death no `0x050E` for the two, maxima still raised; the class buff's `0x050E` | S4; pair, items, skills. Unit `a_duel_death_keeps_the_item_buffs` |
| 50.2 The icons after the death | C | do the client's icons stay | |
| 50.3 After a relog | B | the burst's `0x010A` lists them with the time left; `character_applied_skills` | S4; items |
| 50.4 A monster's kill | B | the elixir's `0x050E` | S4; mobs, items |
| 50.5 A guild-war death | B | the elixir kept; no errors | S12; pair, items |
| 51.1 `.help`, `.info` | T | | `a_level_one_gm_types_console_commands_with_a_dot` |
| 51.2 After a chat colour | B | `.info` with the leading colour marker still answered by the console | S11; staff, chat |
| 51.3 `.notice` | C | how the client shows `F106`; reaching everyone: `a_level_one_gm_types_console_commands_with_a_dot` | |
| 51.4 `.exp` | B | the same monster's `0x0207` doubled with `.exp 2`, back with `off`, none with 0 | S11; staff, mobs |
| 51.5 `.killrate` | B | `characters.kills` +2 after a player kill, the faction +1 | S11; staff, pair |
| 51.6 `.shop` | T | | `buying_in_the_item_mall` (the console's `shop off`, `shop silent`) |
| 51.7 `.killcount` | B | `faction_kill_counts` still after a kill with `off`, moving with `on` | S11; staff, pair |
| 51.8 `.close`, `.open`, `.maxusers` | B | `.close`: the login server's `0xA201` shows the server closed, a game login refused; `.open`; `.maxusers 1`: a second connection refused | S11; staff, login. Login side: login_flow `a_closed_game_server_is_listed_closed_and_cannot_be_selected`, `a_full_server_refuses_players_but_lets_staff_in` |
| 51.9 `.kick` | B | by char, user, userid, charid: the bot's connection closed, the character saved where it stood; an unknown one: not found | S11; staff |
| 51.10 `.zones`, `.map`, `.allout` | B | the counts; `.allout` closes every bot, the server goes on | S11; staff |
| 51.11 `.quit` | T | | `restart_counts_down_like_quit_and_cancel_ends_either`, `a_level_one_gm_types_console_commands_with_a_dot` |
| 51.12 The `console` tool | B | the test build's `console` against the test server: `info`; a server id that does not exist: "no answer"; `exp -1`: the usage | S11; tools |
| 51.13 A level-5 GM's `.info` | T | | `a_higher_level_gms_dot_line_is_ordinary_chat` |
| 51.14 Kill Boost with patch 109 | C | the names, the icon, the texts; the 2, 5 and 10 times are S5's with the stones | |
| 52.1 The gambling NPC | C | drawn with its model and name, the table selector | |
| 52.2 Sitting leaves the view | T | | `a_player_gambles_at_a_table_stands_up_and_enters_the_zone_again` |
| 52.3 The reels, lines, refusals | B | the `0x3103` answers' nine cells never the card back; a ninth line refused; too little gold refused | S16; npc. Eyes: the highlight |
| 52.4 After a loss | B | the next bet paid (the gold in the answer), taking it back returns it; too little for the re-bet: the `short` byte, the bet cleared | S16; npc. Partly `a_player_gambles_at_a_table_stands_up_and_enters_the_zone_again` |
| 52.5 After a win | B | `0x3105`, `0x3104`, `0x3107` guesses at ×2, ×4, `0x3109` stop; a loss gives back a fifth (the gold fields) | S16; npc |
| 52.6 The bet after the card game | C | whether the window clears the selected lines (the server clears its bet) | |
| 52.7 Card round five | B | with `card_win_chances` all 1000 on the test server: the fifth win pays and returns to the slots | S16; npc |
| 52.8 The gold the window shows | C | the window works most of it out itself; the server's numbers and the 192 rows are S16's | |
| 52.9 Seated: chat, moving | C | the scene's chat and camera | |
| 52.10 Standing up | T | | `a_player_gambles_at_a_table_stands_up_and_enters_the_zone_again`. Eyes: the map reload |
| 52.11 Logging out at the table | T | | `a_game_still_open_is_closed_by_entering_the_zone_and_by_a_lost_connection` |
| 52.12 The odds | B | thousands of one-line spins at table 0: the return near the payout setting's figure | S16; npc |
| 52.13 Refused sittings | B | dead, trading, a shop open, a duel or a war, far from the NPC: `0x3101` 0 | S16; pair, npc. Unit `a_gambling_table_is_refused_while_busy` |
| 52.14 The rows 190 to 194 | B | 194 per guess, level and experience 0; 190 to 193 are tested | S16; npc. Partly `a_player_gambles_at_a_table_stands_up_and_enters_the_zone_again` |
| 52.15 The log lines | B | "sat at a gambling table", "stood up from a gambling table", no errors | S16 |
| 53.1 The page | C | map 2 drawn with its layers, the drop list; the API: data-editor `maps_and_one_map_with_everything_on_it`, `monsters_grades_items_and_the_one_item_helper` | |
| 53.2 An edited drop in game | B | `data-editor draft add` for monster 200's entry 1, `apply-draft -m`, console `reload`: the next kills drop it; undo and reload: gone | S11; tools, mobs, ground. Game side: `reload_puts_new_drops_in_force_and_a_failed_one_changes_nothing` Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.3 A monster's stats live | B | `defense` or `attack1` edited, reload: a standing monster's blows and the bot's damage change; HP only for new spawns | S11; tools, mobs. Game side: `reload_puts_a_new_attack_in_force` Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.4 A moved spawn area | B | moved and applied, restart: the monsters' `0x0601` in the new place | S11; tools, restart, mobs Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.5 A new spawn area | B | added with a monster, restart: there; removed, restart: gone | S11; tools, restart, mobs. Storage: data-editor postgres `spawn_areas_can_be_added_removed_and_brought_back` Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.6 A portal's destination | B | `to_map` and the spot changed, restart: the portal takes the bot there; undo | S11; tools, restart, npc Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.7 An obelisk guard count | B | the group's `count`, restart: that many guards for a neutral obelisk | S11; tools, restart, mobs Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.8 The one-item helper | B | applied and reloaded: only that monster drops the item | S11; tools, mobs, ground. API: data-editor `monsters_grades_items_and_the_one_item_helper` Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 53.9 A background picture | C | the picture under the areas, the slider | |
| 53.10 Refusals, History, Undo | T | | data-editor `the_draft_apply_history_and_undo_round_trip`, `bad_lines_never_reach_the_draft`, `undo_reverses_a_change_set_and_is_refused_after_a_later_change`. Eyes: the page's wording |
| 54.1 Chat with a zero byte | B | `<<005c01`, a zero, `hello`: no `0x1101` to the other bot; `<<005c01hello` relayed; plain text and the other kinds work | S16; pair, chat (the bot sends what the client cannot). Related: `two_players_see_each_other` |
| 55.1 Everyday play feels the same | C | the feel | |
| 55.2 Chat rates | T | | `a_burst_of_chat_lines_is_relayed_five_at_a_time_and_the_rest_dropped`, `trade_chat_has_a_level_and_a_cooldown` |
| 55.3 Eight connections from one address | T | | `the_ninth_connection_from_one_address_is_closed`, `new_connections_are_limited_per_address_and_minute`. Eyes: the client's box |
| 55.4 A pulled cable | T | | `a_client_that_stops_reading_is_disconnected_after_the_write_deadline`, `a_lost_connection_leaves_the_character_in_the_world_for_a_while` |
| 55.5 A frozen client | T | | `a_client_that_stops_reading_is_disconnected_after_the_write_deadline`, `a_kick_reaches_a_client_that_stopped_reading_at_once` |
| 55.6 A silent client | T | | `a_silent_client_in_a_busy_area_is_still_idled_out` (the real client's keepalive is a client fact) |
| 55.7 The login screen left open | T | | login_flow `silent_connections_are_still_dropped`, `a_player_who_types_slowly_is_not_disconnected` |
| 55.8 A quiet log | B | bots walking into a blocked cell and spamming chat: at most one log line per kind per 10 s | S16; chat |
| 55.9 The restart loop | B | drill (A5's container, never the dev box, where `tools/game-server.sh` runs the game): `kill -9` restarts it, five within a minute stop the loop, the console's `restart` | S17. Unit `supervise.rs` |
| 55.10 A stuck player in a busy place | B | one bot stops reading in the auction house; the others' bids, collects, guild bank and shop actions answered in time | S16; pair (three) |
| 56.1 A normal trade | T | | `two_players_trade_items_and_money` |
| 56.2 A trade and a duel exclude each other | T | | `a_trade_cannot_open_inside_a_stakes_window_nor_a_duel_inside_a_trade`; unit `a_personal_shop_excludes_a_duel` |
| 56.3 A staked item moved | B | a staked item sold (`0x0703`), dropped (`0x0401`) or used (`0x050A`): `0x2408` to both, then ready takes nothing from either bag | S4; pair, npc, ground, items. Partly `staking_an_item_and_moving_it_closes_the_stakes_window_and_nothing_is_taken` (moved) |
| 56.4 The dead and trades | T | | `a_dead_player_neither_asks_for_a_trade_nor_answers_one` |
| 56.5 A duel end to end | B | as S4's 23.3 to 23.9 | S4; pair. Unit `a_duel_is_asked_answered_staked_and_fought` |
| 56.6 Leaving during a duel | T | | `stakes_leave_with_their_owner_in_one_save_or_all_on_the_ground` |
| 56.7 The rewards once | B | each `0x0219` and `0x021A` step once; again: the next step only; the stat reset item: the kill steps back | S5; pair, items. Storage as 21.9 |
| 56.8 Buff items, blessings, moves | B | the EXP stone and the gold item (tested in `an_exp_stone_and_a_gold_item_raise_kills_and_gold`); the Goddess Blessing; the recall rune (tested), the teleportation stone and the movement rune move after 5 s with the item gone at the arrival | S7; items, pair |
| 56.9 Party loot as a member leaves | B | in turn: the item to a member's bags; a member closing its connection at that moment: the drop on the ground; a gone member's gold share at its feet | S3; pair (three), mobs, ground. Unit `a_party_drop_handed_to_a_leaving_member_goes_on_the_ground`, `party_gold_for_a_member_whose_connection_is_gone_lies_on_the_ground` |
| 56.10 Etin and the house | B | at the house NPC: every Etin item handed in (`guilds.etin`), special 0 kept; a guildless bot loses nothing; the house bought once | S12; npc. Storage: postgres and store_memory `an_etin_return_and_the_house_purchase_are_each_one_transaction_for_a_member_and_the_master` |
| 56.11 Disbanding with a bank item | B | refused, also when the item came in after the vote began | S12; pair, npc |
| 56.12 A founder frozen at the last yes | B | the founder's bot stops reading (or leaves); within 30 s another guild action works for the others | S12; pair (three) |
| 56.13 An auction past its end | B | `market_auctions` end time past and the server restarted (the market is read at start), then before the end pass: bid and buy-now refused (closed) | S13; pair, restart |
| 56.14 A reward choice | B | the chosen reward given (10.5) | S9; npc |
| 56.15 Two gifts at once | T | | postgres `gifts_between_the_same_two_accounts_at_once_do_not_deadlock` |
| 56.16 The database away for seconds | B | drill (A5's container: its database stopped while bots chat and change friends and ranks): "a queued database write failed; trying again", the writes made afterwards; a clean stop writes the queue | S17. Related: `a_value_a_command_set_is_read_after_a_relog`, `shutting_down_saves_players_and_closes_every_connection` |
| 57.1 The login guard | T | | login_flow `five_wrong_passwords_wait_that_address_out_for_that_account_only`, `an_account_is_blocked_from_every_address_after_enough_wrong_passwords` |
| 57.2 Four wrong, then right | T | | login_flow `wrong_password_and_unknown_user_look_the_same_and_allow_retry` |
| 57.3 Password lengths | C | the real client and a 16-character password; the server reads 16 (login_flow `a_password_is_read_to_sixteen_characters_and_a_username_to_twelve`, `a_sixteen_character_password_with_no_zero_after_it_is_read_whole`); `create_account`'s lengths are a drill in A5's container (S17's fifth step; it writes an account, so never on the dev box) | |
| 57.4 The data editor's address | B | drill (A5's container only: a data editor started on the dev box reads `.env` and so the game's database): bound to 127.0.0.1, `Host: evil.example` 403, the status answered | S17 |
| 57.5 The checklist page's Host check | B | drill: a checklist server on a test port with a scratch `--results` file (never `logs/live-test-results.json`) answers 403 to `Host: evil.example` and the page by an address | S17 |
| 57.6 A shop title with markup | T | | `a_shop_title_with_a_bad_colour_marker_or_a_control_byte_does_not_open_the_shop` |
| 57.7 Heights | B | steps, `0x0220`, `/go` and `/summon` with heights near 10,000 accepted, past it refused | S10; staff, items |
| 57.8 Console demotion | B | moved to 11 (a player): a player's `/request GM` afterwards sends it nothing and the `user_questions` row stays open for the staff; moved to another staff level instead, it still gets them | S10; staff, pair. Partly `a_staff_member_moved_to_another_level_loses_the_console_at_once` (the `.info` half) |
| 57.9 The Lua monsters | B | the instance bosses' lines and summons (31.3, 31.4); no "Lua script did not load", no "instruction limit" | S15; mobs |
| 57.10 A restart with a guild bank | B | no "guild bank count fix" error; `0x0D29` with the same items | S12; restart, npc |
| 58.1 The stones as an extension | B | `0xF702` stones (100/212 to 214); each `0x050D` for an hour; a player kill counts 2, 5 and 10 times (`characters.kills`) | S5; staff, items, pair. Eyes (patch 109): the names |
| 58.2 The extension off and on | B | `data-editor ext disable kill-boost`, restart: the buff works, a kill adds 1; enable, restart: 2 | S11; tools, restart, pair. CLI: data-editor `disable_and_enable_flip_the_flag_and_leave_the_rows`, `kill_boost_moves_from_its_setting_to_abilities_without_touching_defs_or_the_client_rows` Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 58.3 Settings from the file | B | from the test server's file: a guild by a party of two; the payouts and card chances; shops on 35, 36, 42 only; cross-faction trades on 42 only | S11; pair, npc (each check lives in its own scenario) |
| 58.4 A setting through the data editor | B | `draft add set setting guild_party_size value 3`, apply, restart: `game-server config` names the layer; two cannot found a guild, three can; undo, restart | S11; tools, restart, pair (three). CLI: data-editor `a_setting_is_drafted_applied_and_taken_over_the_file_by_resolve` Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 59.1 No rules, nothing changed | B | trade chat below 10 silent, a shop off the market maps refused, cross-faction trades only on 42; `.rules` lists the three `setting.…` rules | S11; staff, chat, pair. Partly `deny_rules_for_trade_chat_and_a_personal_shop_whisper_their_message` |
| 59.2 `level-gap` | B | attacks both ways refused, the whisper once in 10 s, skills and area skills skip the protected player; a duel across the gap works | S5; pair. Partly `a_rule_refuses_an_attack_and_the_server_says_why`; unit `level_gap_protects_both_ways`, `a_duel_and_a_guild_war_still_fight_across_the_gap_and_the_rules`, `an_area_skill_skips_a_protected_victim_and_hits_the_others` |
| 59.3 A `deny attack` rule by the hour | B | refused with the message; areas, thorns and walls do not hit players; off the hours or on another map they do | S5; pair, skills. Unit `a_deny_attack_rule_refuses_on_its_map_only`, `thorns_and_fields_skip_a_protected_victim_even_after_the_owner_left` |
| 59.4 `market-no-pvp-gain` | B | a kill there: no `0x0207`, no kill, faction or quest step, no death count; on another map all of them | S5; pair |
| 59.5 `enchant-jumps` | C | whether the client shows a jump of more than one step (the server's three steps are S8's) | |
| 59.6 A rule through the data editor | T | | `reload_puts_new_rules_in_force_and_a_broken_one_changes_nothing` |
| 59.7 `.reload` in the game | T | | `reload_puts_new_rules_in_force_and_a_broken_one_changes_nothing` (the console line), `a_level_one_gm_types_console_commands_with_a_dot` (the dot path) |
| 60.1 `welcome` | T | | `the_welcome_extension_welcomes_and_answers_its_commands`, `the_welcome_extensions_adverts_go_out_on_a_timer`. Eyes: the banner (research entry 22) |
| 60.2 `kill-streak` | T | | `the_kill_streak_extension_announces_pays_bounties_and_takes_players_gold`, `the_same_victim_within_repeat_secs_does_not_count` |
| 60.3 `boss-rewards` | T | | `the_boss_rewards_extension_gives_each_player_near_a_boss_kill_its_reward` |
| 60.4 `monster-madness` | T | | `the_monster_madness_extension_spawns_around_staff_and_stops` |
| 60.5 A typo in a script | T | | data-editor `a_script_that_does_not_compile_or_load_refuses_check_and_install_naming_file_and_line`, `ext_scripts_replaces_the_scripts_and_refuses_everything_else`; `reload_swaps_scripts_and_a_broken_one_changes_nothing` |
| 60.6 `.scripts`, `game-server config` | B | `.scripts` names the four with their state; the test build's `game-server config` with a scratch `GAME_CONFIG` and no `.env` lists the options and their layers | S11; staff, tools. Needs the scripts running (`.scripts`): waits for decision 13, as every scenario runs with `scripts = false` |
| 60.7 A failing script | T | | `a_failing_script_is_disabled_and_the_server_carries_on` |
| 60.8 Stored values | B | `!streak` after a relog (tested in `a_value_a_command_set_is_read_after_a_relog`), after `ext disable` and `enable` with reloads; `ext remove` drops it (`content.script_values`) | S11; tools, chat Changes the shared `content`, `world` or `edits` schemas: waits for decision 13 |
| 60.9 `monster-madness` by an item | B | the item's use starts a madness around the user and uses one up | S11; items. Mechanism: `an_item_a_script_took_over_is_used_kept_refused_or_left_to_the_core`. Needs the scripts running: waits for decision 13, as every scenario runs with `scripts = false`. Eyes: "keep" in the client |
| 61.1 The Kill Boost Stones after the upgrade | B | a kill counts 2, 5 and 10 times | S5; staff, items, pair |
| 61.2 `level-stones` | C | research entry 25 (does the client send the use of a special-0 item) and the tooltip; the server: `a_level_stone_raises_the_level_with_the_points_of_a_level_up`, `a_stone_to_a_level_gives_every_level_between_and_is_refused_at_or_above_it`, `the_level_stones_folder_raises_a_level_one_character_and_a_level_twenty_one` | patch 110 |
| 61.3 `perfect-lapisia` | C | entry 26 (the enchant window takes it), the tooltip; the server: `a_perfect_lapisia_always_succeeds_and_jumps_by_its_own_table`, `the_perfect_lapisia_folder_enchants_a_weapon_every_time` | patch 110 |
| 61.4 `stat-runes` | C | entry 27 (the recreation window); the server: `the_stat_runes_folder_redraws_one_number_and_refuses_an_item_without_it` | patch 110 |
| 61.5 A `deny item_use` rule | T | | `a_rule_refuses_an_item_use_before_the_reuse_time_is_taken` |
| 61.6 Disabled again | T | | `a_stone_whose_extension_is_disabled_is_refused_and_kept` |
| 62.1 +3 to +4: the window and the blows | C | the character window against the blows (the blows' rise is S8's; the table: postgres `enchant_tables_load`) | |
| 62.2 The tooltip | C | | |
| 62.3 An armour step | C | the tooltip's "Absorption" (the `0x0525` value per step is S8's) | |
| 62.4 The chances | B | thousands of enchants per step on the test server: the success rates of the file's rows | S8; npc |
| 63.1 Patch 111 changes nothing else | C | the monsters' looks; a filler id spawned | pets: not a 1.0.0 gate |
| 63.2 Catch | T | | `a_net_on_a_weakened_monster_makes_an_egg_and_the_monster_vanishes`, `a_missed_catch_uses_the_net_up_and_the_monster_fights_on` |
| 63.3 Refusals | T | | `a_net_is_kept_when_there_is_nothing_to_catch`, `a_net_is_kept_when_the_bags_are_full_or_a_rule_refuses_it`; unit `only_a_normal_monster_of_a_spawn_area_can_be_caught` |
| 63.4 Summon and dismiss | C | the pet's size, the egg's tooltip, the click (the server: `an_egg_calls_the_pet_and_sends_it_back_and_the_egg_stays`) | |
| 63.5 Following | C | how it follows and hides (unit `a_pet_follows_walks_runs_and_snaps`, `a_pet_is_hidden_while_its_owner_is_dead_or_invisible_and_comes_back`) | |
| 63.6 What others see | C | the name and animations (unit `a_summoned_pet_shows_as_a_monster_record_to_everyone_in_view`) | |
| 63.7 Auto-loot | T | | `a_pet_fetches_the_owners_drops_into_the_bags_and_the_gold_into_the_money`, `a_pet_leaves_a_drop_that_does_not_fit_on_the_ground_and_the_owner_hears_once` |
| 63.8 Relog, the egg traded | B | the relog is tested (`the_pet_comes_out_again_on_a_new_map_and_at_the_next_login`); the egg traded away: the pet's `0x0602` at once, the other bot calls the same monster | S2; pair, items (pets: not a 1.0.0 gate) |
| 63.9 Rules | T | | `a_deny_pet_rule_refuses_the_summon_and_the_egg_stays`, `a_net_is_kept_when_the_bags_are_full_or_a_rule_refuses_it` |
| 63.10 Off | T | | `with_the_extension_disabled_the_egg_is_refused_and_nothing_comes_out`. Eyes: `base = 0` on a client without patch 111 |
| 64.1 The login boxes take 19 | C | the client's input boxes | |
| 64.2 A character with no items | C | the client's `Log.txt` (no "Packet Underflow"); the server half (S1's character Bare enters with empty bags and nothing worn: `0x0106` with 0, the zone entry ends, the connection stays) is S1's | |
| 64.3 The kick box | C | the box's text | |
| 64.4 A diagonal run | C | the real client's speeds | |
| 65.1 Staff moves and sets | C | who sees what, the landing, the level-up effect | |
| 65.2 `/cure` and cooldowns | C | the client's own skill timer | |
| 65.3 The question window | C | the window's time, count and clearing | |
| 65.4 A guild-bank take-out onto a bound item | C | whether the client lets the drop happen | |
| 65.5 A rune right after a skill | C | whether the animation is cut | |
| 66.1 A gift with the storage open | C | the open window's rows | |
| 66.2 A delivery while in the world | C | whether the window lists new rows before a relog | |
| 66.3 Offline-gift notices | C | "You got a new present." once per gift | |

Two findings for the page, left for A7 (`docs/plans/bot-scenarios.md` section 5): the 20 items of sections 61 to 63 are written as
numbered lines (`1. [ ]`), which `tools/checklist_page.py` does not read, so the page has no row and no result for them; and sections 59
to 66 have no line in "Every section" above. Adding those lines alone would make the page list every one-client item among them as "a
one-client item in no sitting", so their one-client items go into a new sitting at the same time (the spec says how).
