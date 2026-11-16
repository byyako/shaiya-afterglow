# Bot scenarios (piece A7 of 1.0.0): spec

**Specified 2026-11-16 from piece A6's sort; nothing built.** The sort of the live-test checklist into bot-checkable, covered by test and
client-only items is the last section of `docs/testing/live-test-solo.md` ("Bot-checkable and client-only, 2026-11-16 sort"). This page
says which of the bot-checkable items to build first, how a scenario runs, how its results reach the checklist page, what to build, and
what the maintainer decides (section 8).

## In short

- Of the checklist's 553 items, **392 are bot-checkable** (B), **100 are covered by an integration test** (T), **60 are client-only** (C)
  and one is not built (X). The live test (M2 of `docs/plans/1.0.0.md` section 4) is the 60, in three sittings (section 6 below).
- A scenario is a scripted run of one to three bots against a login and game server that the run starts itself, in process, on a
  scratch schema of `TEST_DATABASE_URL`, with the real world and definitions. Its proof is the answer packets the bots read and the rows
  in the scratch schema. It never touches `DATABASE_URL`, ports 30800 or 30810, or `config/game.toml`.
- Seventeen scenarios cover the 392. The first four are the plan's ten (login, move, fight, loot, shop, warehouse, relog, trade, party,
  duel); the rest are ranked by items per build session (section 4).
- Results go into the checklist page's results file as a `bot` record beside the person's result, shown as **Bot-checked**, never as
  Passed ("seen").

## 1. The sort, in numbers

| class | items | where they go |
|---|---|---|
| B, bot-checkable | 392 (4 of them shell drills, not bots) | the scenarios S1 to S17 below |
| T, covered by test | 100 | nothing to build; the test named in the sort's row is the evidence |
| C, client-only | 60 | the maintainer's live test (section 6) |
| X, not built | 1 (0.12, web registration) | Can't test (the web API is 1.x) |

B and T items with an "Eyes:" note have a part only the client shows (a window, a text, an effect). The sort does not send those to the
live test; decision 1 (section 8) says whether it should.

What made the numbers: an item that names the real world's data is B even when a test covers its mechanics (the tests run on a small
test world); an item is T only when a test covers its whole server side; the zone's unit tests are named as support but make nothing T
(decision 8). The bot also opens items the client could not do: the "modified client" and "packet tool" items 16.3, 19.4, 52.13, 54.1
and the "cannot be forced" sequence item 39.10 (the monster counter is set on the test schema).

## 2. What the bot has, and what it lacks

`crates/bot` today (`docs/plans/test-bots.md`, parts 1 to 4): the login through the login server, the game handshake and character
screen, entering with the account's first character, its own position and HP, MP, SP, speeds and skills, the players in view, attacks
and skills on players, death and rebirth, sitting and leaving, the counters and the report, `bot seed` and `bot swarm`. Its tests already
start an in-process login and game server on the test database
(`crates/bot/tests/swarm.rs`, `two_bots_log_in_through_a_login_server_to_a_game_server_on_the_same_database`).

What the scenarios need, by the words of the sort's last column (each is a module of the bot; the packets are those of the sort's
legend):

| capability | what to build | first needed by |
|---|---|---|
| harness | `bot scenario`, the in-process test server on a scratch schema, the guards, the fixtures, the captured log, the results file (section 3) | S1 |
| login | `login_and_select` returning the status byte as a value; a login that stops before the select; a second connection of one account | S1 |
| self | the burst's `0x0105` (level, experience, money, points), `0x0106` (bags), `0x0711` (warehouse) into a model of its own, kept up by `0x0213`, `0x0207`, `0x0508`, `0x051E`, `0x050B`, `0x0208`, `0x0204`, `0x0205`, `0x0206` | S1 |
| walk | paths around blocked cells with the server's own A* (`game_server::astar`) over the map's cells, at the bot's 0.9 of the speed; today the bot walks straight lines | S1 |
| mobs | monsters in view (`0x0601`, `0x0602`, `0x0603`, `0x0606`, `0x0305`, `0x0605`, `0x060B`, `0x0607`), the nearest of given ids, attacking (`0x0503`), chasing in reach | S1 |
| ground | `0x0401`, `0x0402` with the owner, picking up (`0x0205`) | S1 |
| npc | NPCs in view (`0x0E01` to `0x0E05`); shop (`0x0702`, `0x0703`, the goods' index from `World::shop`), warehouse moves | S1 (the rest of npc: S7 to S12) |
| pair | two or three bots in one task, each step waiting for the other's packet with a deadline; the trade (`0x0A01` to `0x0A09`) | S2 |
| party | `0x0B02` to `0x0B09`, the party's shares | S3 |
| social | friends (`0x2202` to `0x220E`), chat (`0x1101` to `0x1112`) | S3 |
| duel | `0x2401` to `0x240D` | S4 |
| items | `0x050A`, `0x0557`, `0x0559`, buffs (`0x050D`, `0x050E`, `0x010A`), casts (`0x0221`, `0x0222`), mounts | S3 (runes), S7 |
| skills | skills on monsters, on itself and its party; shapes (`0x0524`); learning | S5, S6 |
| staff | the staff commands as their opcodes, the answers (`0xF501`) | S5 (stones), S10 |
| tools | the `console` tool, `mall`, `data-editor` (draft, apply, undo, `ext`) and a rules file against the run's scratch schema | S11 |
| restart | stopping the in-process game server (as `shutting_down_saves_players_and_closes_every_connection` does) and starting it again on the same schema | S5 |
| guild, market, union, gambling | `0x0Dxx`, `0x25xx`; `0x23xx`, `0x1Cxx`; `0x0B0B` to `0x0B1A` and `0x0Cxx`; `0x31xx` | S12, S13, S14, S16 |

## 3. The harness

### 3.1 The command

```
bot scenario list                                        the scenarios, their items and their run times
bot scenario run <name>... | all [--long] [--results logs/bot-results.json] [--keep-schema]
```

`run` starts the servers (3.2), plays each scenario in order, writes the results file (section 5) and prints one line per item:
`0.4 bot-checked: five kills, 5 x 0x0207, exp 1,234 -> 1,734` or `0.5 FAILED: no drop in 30 kills`. Exit codes as the other commands:
0 every item checked, 1 an error or a failed item, 2 refused (the guards). `--long` lets the scenarios with waits over ten minutes run
(S5's blessing top, S12's ranking window, S15); without it they are skipped and say so. The same scenarios are cargo tests (section 7)
without `--long`'s parts.

### 3.2 The test server

- **The database.** `TEST_DATABASE_URL` only, read as the swarm tests do (`test_pool`); refused when it is unset, when it names the same
  host, port and database as `DATABASE_URL`, or when the database is `newshaiya`. Each run makes a scratch schema `bots_<8 hex>`, runs the
  migrations there (as `TestDb::create` in `crates/game-server/tests/postgres.rs`), and drops it at the end unless `--keep-schema`.
- **The world and definitions** are the test database's `world` and `defs` schemas, read and never written. Before the first scenario the
  harness checks them as `world_and_item_definitions_load` does (68 maps, 1,724 NPCs) and refuses otherwise (decision 7). `content` (the
  extensions' rows) is shared too: a scenario that enables an extension (S11) works on copies in its own schema, never on the shared one.
- **The servers.** A login server and a game server in this process, as `two_bots_log_in_through_a_login_server_to_a_game_server_on_the_same_database`
  starts them: on 127.0.0.1, port 0, never 30800 or 30810 (refused if a setting asks for either); the game server's id a random 100 to
  250, added to `game_servers` in the scratch schema; the bot's game port from the listener, as the swarm's `game_port`. The game
  server's `Config` is the defaults (the original's behaviour) plus what a scenario names (section 4), never a file.
- **The log.** The process installs one tracing subscriber whose layer keeps both servers' lines in memory; the "no errors" items read
  it (no ERROR, no panic; WARN only "slow statement", "time to acquire", "heartbeat failed").

### 3.3 The fixtures

Each scenario writes its own accounts and characters into the scratch schema before the servers load them: the account
(`login_server::accounts::PgAccountStore::create_account`, a fixed test password), `account_factions`, the character row (race, class,
level, experience, map, position, money, stats, HP, status of the account for staff), `character_items` (uids from `item_uid_seq`),
`character_skills`, `character_quick_slots`, `bank_items`, `character_quests`, guild rows. A `Fixture` builder in
`crates/bot/src/scenario/fixture.rs` does it with the names of the checklist (sefewfe, PISS, TestPriest, TestRanger, TestVail, ...), so the
`game_log` rows carry the names the items quote. Item ids are looked up in `defs.items` by type and type id, or by name where the
checklist names an item (the Short Bow); a lookup that finds nothing fails the scenario with the name, not a guess.

### 3.4 What a check is

A scenario is a list of steps; each step ends in one or more checks, each check names the items it proves (`0.4`, `1.3`) with a short
quote of the item's text (`"Fight (sefewfe)"`). A check passes only on the packets and rows it names, read within its deadline; on a
miss it records what it saw instead and the scenario goes on where it can (a failed shop step does not stop the warehouse step). An item
is bot-checked when every check that names it passed in the run.

## 4. The scenarios, ranked

The first four are the plan's ten, in its order. The rest by items per build session (a session as in `docs/plans/test-bots.md`
section 13: one builder's part with its tests); the effort counts the capabilities a scenario is the first to need.

| rank | scenario | B items | new capabilities | sessions | items a session | run time |
|---|---|---|---|---|---|---|
| 1 | S1 smoke-solo: login, move, fight, loot, shop, warehouse, relog | 15 | harness, login, self, walk, mobs, ground, npc (shop, warehouse) | 3.5 | 4 | 10 min |
| 2 | S2 smoke-pair: trade, the same account twice, the partner's relog | 12 | pair, trade | 1 | 12 | 5 min |
| 3 | S3 party and friends | 19 | party, social, items (runes) | 1 | 19 | 6 min |
| 4 | S4 duel | 18 | duel, buffs read | 1 | 18 | 5 min |
| 5 | S5 player kills (two factions) | 34 | skills on players (there), items, staff (stones), restart, a rules file | 1.5 | 23 | 15 min (`--long`: 25) |
| 6 | S6 skills on monsters and oneself | 22 | skills | 1 | 22 | 10 min |
| 7 | S15 the world: obelisks, bosses, instances, scripted monsters, guards, paths | 54 | staff kills, long waits | 2.5 | 22 | 60 min (`--long`) |
| 8 | S9 quests and quest drops | 21 | npc (quests) | 1 | 21 | 10 min |
| 9 | S12 guilds, the house, the ranking battle, the bank, wars | 63 | guild, guild war | 3 | 21 | 20 min (`--long`: 35) |
| 10 | S7 items, mounts, moves | 28 | items, mounts | 1.5 | 19 | 15 min |
| 11 | S11 the operator's tools | 27 | tools | 1.5 | 18 | 15 min |
| 12 | S10 staff commands | 16 | staff | 1 | 16 | 5 min |
| 13 | S13 personal shops and the auction house | 21 | market | 1.5 | 14 | 10 min |
| 14 | S8 the blacksmith | 13 | npc (blacksmith), statistics | 1 | 13 | 10 min |
| 15 | S16 edges: packets the client cannot send, the gambling house, a quiet log, a stuck player | 13 | gambling, raw packets | 1 | 13 | 10 min |
| 16 | S14 union | 12 | union | 1 | 12 | 5 min |
| 17 | S17 drills (shell, in A5's container) | 4 | none in the bot | 1 | 4 | 10 min |

In all about 25 sessions. Decision 2 (section 8) is how many of them 1.0.0 waits for.

### 4.1 S1, smoke-solo (items 0.1 to 0.7, 0.10, 0.11, 1.3, 1.4, 48.1, 48.8, 48.14, 48.15)

Fixtures, from the smoke list's table: the second player account with **sefewfe** (elf archer, level 10, Light, map 1 (565, 1818), the
Short Bow worn, 1,000,000 gold, 10 Apples (25/1) in bag 1 slot 0, 10 Small Ressurrection Runes (100/81) in slot 1, an empty warehouse)
and **TestPriest** (so the list has both names); a third character **Diver** on another account (level 15, experience above its level's
start, HP 5, map 1 beside the monkeys) for the death items, and one with a Hangul name for 48.14.

1. **Login** (0.1): a wrong password once, the status byte and the connection kept; the right one: the list, the select, the five records
   with sefewfe and TestPriest; `login_log` has both tries.
2. **Enter** (0.2, 48.1): sefewfe's burst against the fixture (map, position within 1, money, the bow, the Apples, the runes, HP at the
   maxima), the NPCs in view after `0x0201`, connected after 60 s; `game_log` 107 and 232 'Enter'.
3. **Move** (0.3): the path to (740, 1815) and half back, every step echoed, no `0x020B`, monkeys (2008, 2009) appearing.
4. **Fight** (0.4, 1.3): five kills with `0x0503`, a `0x0606` and a `0x0207` each, `characters.exp` after; one monkey left to hit
   (`0x0605`, HP down), then standing: `0x0505` gains.
5. **Loot** (0.5): kills until a drop of its own within 30 kills, the pick-up into the first free place or the money; `game_log` 111 or
   161. No drop in 30 kills fails the item with the count (the risk of section 7.4).
6. **Shop** (0.6): to (535, 1812); NPC 1/5's Long Sword (−100), sold (+10); NPC 1/8's two Pomegranates (−5,000); `characters.money` and
   `game_log` 113, 114.
7. **Warehouse** (0.7): at (491, 1785) the Apples in (fee 0), out (fee 11 to 13), the runes in; `bank_items`, `game_log` 121, 122.
8. **Relog** (0.10): sit, `0x0107` after 10 s, select: the burst equals the state before; quit (`0x010D`); log in again: the same; the
   runes taken out of the warehouse.
9. **Death** (1.4, 48.8): Diver lets a monkey kill it, `0x0553` 2: `0x0551` at the bind, 5 % of its level gone; a second death left to
   the 200 s timer (`--long`); `game_log` 102, 105, 106.
10. **The log** (0.11, 48.15) and the rows' times and names (48.14).

### 4.2 S2, smoke-pair (0.8, 0.9, 8.2 to 8.6, 14.4, 15.1, 15.2, 30.2, 63.8)

Fixtures: S1's sefewfe after S1 (or the same fixture again: the scenario does not need S1's leftovers) and **PISS** (the first player
account, human priest, level 1, map 1 (521, 1792), a staff, 0 gold, empty bags); for 8.6 a Fury character on map 42 and a Light one
beside it.

1. **Trade** (0.8): sefewfe walks within 10 of PISS, asks, PISS says yes; the Apples and 1,000 gold, both ready; both sides' packets,
   rows and `game_log` 116, 164, 115, 163. A second request closed by sefewfe: the cancel to both, nothing moved.
2. **What ends a trade** (8.2 to 8.5, 14.4, 15.2): one trade each ended by a step over 10, an item move, a pick-up, a sale, a death (PISS
   with HP 1 beside a monkey), a drop and a warehouse move; one with too little room; quest, equipped and bound items offered; a request
   left 30 s.
3. **Drops** (15.1): sefewfe drops an Apple; PISS's pick-up refused, 30 s later taken; another left: gone at 60 s.
4. **Factions** (8.6): refused off map 42, done on it.
5. **The same account twice** (0.9): PISS's client logs out; a new connection logs in as sefewfe's account while sefewfe is in the world:
   one "login accepted", the old game connection's `0x0004` 0 and close, the new one's character screen after the 10 s stay, sefewfe
   entering where it was with its gold.
6. **PISS relogs** (0.10's second half): the Apples and the 1,000 still there. The log (30.2).
7. 63.8 (pets, not a 1.0.0 gate) only with `--long` and the pets extension enabled in the scratch schema.

### 4.3 S3, party and friends (2.1 for another, 3.2, 3.7, 4.10, 7.1 to 7.5, 11.1 to 11.4, 13.6 to 13.8, 45.3, 48.9, 48.11, 56.9)

Fixtures: **TestPriest** (human priest, level 30, Healing 102, 116, 123, 103, 126 learnt, a Movement Rune, a Party Member Summon Stone, a
Target Resurrection Rune), **TestRanger** (elf ranger, level 30), a third Light character for 56.9; map 1 near (241, 1816) (monster 118,
the debuff for 3.7) and the monkeys.

Steps: invite and yes; kills within 100 and one member over 100 away (7.1, 7.2); 116 on the other, 123 for both (3.2, 7.3); the debuff
from monster 118, then 103 (3.7); 102 on the other (2.1); a death and the party wait, 30 s, beside the leader, and steps at full speed
right after (7.4, 45.3); 126 on a dead member (4.10); the three items (13.6 to 13.8); leader, kick, leave, logout (7.5); the loot rule in
turn with a member closing its connection at the kill (56.9); friends asked, refused, left 30 s, offline and online, removed, the party
search (11.1 to 11.4); chat of each kind and the `chat_log` rows, the party's 210 and 211 (48.9, 48.11).

### 4.4 S4, duel (23.1 to 23.11, 23.13, 26.3, 43.6, 50.1, 50.3, 50.4, 56.5)

Fixtures: **TestRanger** and **TestPriest** (Light, level 30, map 1 near (1001, 1616), 10,000,000 gold each, a few items in the bags; for
26.3 the lapis weapons and armour of checklist section 26; for 50.1 a Life Elixir and a stat potion; for 43.6 a Small Ressurrection
Rune).

Steps: ask and refuse, ask and leave 10 s (23.1, 23.2); accept, stakes on one side seen by the other, a change after ready (23.3); closes
by a close, a move and a step over 40 (23.4); both ready: stakes out of the rows, `0x2404` after 5 s, no blows before (23.5, 23.6); the
kill: the result, both stakes at the feet as the winner's, the loser's pick-up refused for 30 s, no loss, victories and defeats 1 and 1
(23.7, 56.5); give-up, out of the area, a monster's blow, each with stakes back on the ground (23.8 to 23.10); a party heal that does
not reach (23.11); a debuffed player asked (23.13); the lapis between them (26.3); the rune buttons after a duel death (43.6); the item
buffs kept and the class buff gone, after a relog with the time left, and gone at a monster's kill (50.1, 50.3, 50.4).

### 4.5 S5 to S17 in brief

Each scenario's items are those its number marks in the sort's last column; the fixtures are those of the checklist section the items
come from, written into the scratch schema.

- **S5, player kills.** A Light and a Fury bot of level 30 on map 1 near (1004, 1616) (the bot's fight loop as it is, with fixtures);
  a third for the party and area items; TestMage's Fire Thorns and Fire Wall and TestRanger's Trap for section 46; six Goddess
  Blessings; the stones made with `/imake` by a staff bot (58.1, 61.1); a rules file with `level-gap`, a `deny attack` rule for the run's
  hour and `market-no-pvp-gain` read at start (59.2 to 59.4); a restart for 22.9. The blessing top's ten minutes are `--long`.
- **S6, skills.** One bot per class with the section's skills learnt, next to the map 1 and map 2 monsters of checklist sections 3, 4
  and 6; the lapis weapons of section 26; Charge for 45.4; a second bot for the views (4.1, 4.3, 4.6).
- **S15, the world.** Level-60 bots on maps 18, 30, 47, 65, 45, 14, 17, 19, 20, 48, 49, 67, 64; a staff bot (`/mera`, `0xF704`) to kill
  the bosses whose HP a bot cannot take in a run; the waits (obelisks 3 and 10 minutes, the instance's 5.5, the boss chains) make it
  `--long` only.
- **S9, quests.** ProbeHero and sefewfe at the real quest NPCs of checklist sections 10 and 39; the monster id counter set below 16,001
  in the scratch schema before the start for 39.10.
- **S12, guilds.** TestPriest, TestMage, TestRanger with the guilds of checklist sections 9, 25 and 34 to 36 written as rows;
  `guild_party_size = 2`; `ranking_times` set to the run's hour and `ranking_update_delay_secs` 120 (existing settings, decision 6); a
  restart for 35.11 and 57.10.
- **S7, items.** The item lists of checklist sections 13, 14, 17, 18 and 43 as `character_items` rows; real monsters for the stun and
  the deaths; a second bot for the looks and the passenger.
- **S11, the operator's tools.** The `console` tool, `mall` and `data-editor` run as child processes against the scratch schema (their
  own `DATABASE_URL` set to it for the child only, never the shell's), the extensions enabled on copies of the content rows, restarts.
- **S10, staff.** TestVail at staff level 1 (status 16) beside TestRanger and TestPriest on map 1, as checklist sections 37 and 38.
- **S13, market.** ProbeHero, sefewfe and TestVail on map 42; the auctions' end times moved into the past in the scratch schema for
  40.11 and 56.13 instead of waiting 7 hours.
- **S8, the blacksmith.** The lapis, hammers, charms and Lapisia of checklist section 19 beside a blacksmith; the rates read over enough
  tries for a bound (300 links, 1,000 enchants a step for 62.4), with the bound and the count in the evidence.
- **S16, edges.** The bot sends what the client cannot: a repair and a link far from a blacksmith, a gambling sit far from the NPC, chat
  with a zero byte; the gambling house with `card_win_chances` all 1000 for 52.7 and a few thousand spins for 52.12; one bot that stops
  reading in the auction house while others trade (55.10).
- **S14, union.** TestRanger, TestPriest and a third Light bot, as checklist section 28.
- **S17, drills.** Shell steps in A5's container, never on the dev box: `kill -9` and the restart loop (55.9), the container's database
  stopped for seconds (56.16), the data editor's and the checklist page's Host checks on test ports (57.4, 57.5).

## 5. Recording the results

### 5.1 The bot's file

`bot scenario run` writes `logs/bot-results.json` (or `--results`):

```json
{"schema": 1,
 "run": {"at": "2026-11-20T10:00:00Z", "commit": "<git rev-parse HEAD>", "dirty": false, "scenarios": ["S1", "S2"],
         "database": "TEST_DATABASE_URL, schema bots_1a2b3c4d", "servers": "in process"},
 "items": [{"item": "0.4", "quote": "Fight (sefewfe)", "result": "checked", "scenario": "S1 smoke-solo",
            "evidence": "five kills: 5 x 0x0207, characters.exp 1234 -> 1734", "at": "2026-11-20T10:03:12Z"},
           {"item": "0.5", "quote": "Loot (sefewfe)", "result": "failed", "scenario": "S1 smoke-solo",
            "evidence": "no drop of its own in 30 kills", "at": "..."}]}
```

`result` is `checked`, `failed` or `skipped` (a `--long` part not run). The database is named by its variable and schema, never by its
URL (no password in a file).

### 5.2 Into the checklist page's file

`python3 tools/checklist_server.py --bot-results logs/bot-results.json` reads the file, finds each item by section and number as the page
counts them (`tools/checklist_page.py`'s `parse`, the same count as the sort's rows), checks that the quote is in the item's text
(whitespace and case aside) and refuses that entry loudly if not (a reworded or moved item), and writes into
`logs/live-test-results.json`, under the item's id:

```json
"s0-1a2b3c4d": {"status": "", "note": "", "at": "", "section": "0. Pre-launch smoke list", "item": "...",
                "bot": {"result": "checked", "at": "...", "scenario": "S1 smoke-solo", "commit": "...", "evidence": "..."}}
```

- The person's `status` and `note` are never written by it (decision 4). A `bot` record replaces an older `bot` record only.
- While the page server runs, the merge goes through it (a new `POST /api/bot`, loopback only, under its lock), so a tick on the page at
  the same moment is not lost; when it does not run, the merge writes the file with the server's own `save`.
- `PUT /api/results/<id>` (the page's tick) keeps the `bot` record it finds; today it replaces the whole entry.
- `checklist_server.py --report` prints a bot line after the person's: `0. Bot-checked (2026-11-20, S1): ...`, the failed ones as
  `0. Bot FAILED (...)`, and a "conflicts" list where a person's Passed meets a bot's failure or the other way round.
- The page (`tools/checklist_page.html`) shows "Bot-checked <date>" (or "Bot failed") as a tag on the item, a filter for each, and the
  count beside the others. An item with only a bot record counts as bot-checked, not as passed: the word "Passed" stays for what a
  person saw.

### 5.3 What the page must read first

- The 20 items of sections 61 to 63 are numbered lines (`1. [ ]`), which `parse` skips: they have no id and no row on the page. The
  parser takes `N. [ ]` as well as `- [ ]` (the file stays as written; they get ids for the first time, so no result is lost).
- Sections 59 to 66 have no line in `live-test-solo.md`'s "Every section"; the A6 sort covers them, the groups and sittings do not. The
  builder adds their lines (the group by the number of clients, as the other rows) so the page's filters see them.

## 6. The maintainer's live test (M2)

The 60 client-only items, in three sittings with the fewest changes. The bots or the tests have already proven the server half named in
each item's row, so each item here is a look. One client unless it says two; a bot can be the second player (decision 5).

1. **One client, map 1 and the gambling house** (a level-30 and a level-60 character): the smoke list walked once with the real client
   (G2: the bots have done its server side); 6.2 (debuff icons), 13.4 and 41.4 (the instructor's "chances left"), 16.1 (the character
   window with worn gear), 42.1 to 42.7 (chases without stops: map 1, map 47's crocodiles, the guards, a walking NPC, a Lua boss on map
   65), 44.1 (the premium line), 45.1, 45.5, 45.6 (running for minutes, on a mount, with lag; send the "move window" lines), 52.1, 52.6,
   52.8, 52.9 (the gambling house), 55.1 (everyday play), 64.1, 64.2, 64.4 (the login boxes, an empty character, a diagonal run), 57.3 (a
   16-character password typed in the client).
2. **Two clients, or one and a bot, with TestVail as staff and fixes.dll installed:** 37.1, 37.2 (does this client hide a shape-13
   player: known open), 49.2, 49.4, 49.7 (`/cwatch` through the DLL), 50.2 (the icons after a duel death), 51.3 (`.notice`'s `F106`),
   46.8 (what the client draws for Fire Thorns and fields), 64.3 (the kick box), 65.1 to 65.5 (staff moves and sets, `/cure` and
   cooldowns, the question window, a guild-bank drop onto a bound item, a rune after a skill), 36.1 (the guild bank window), 40.16 (the
   auction's level range), 66.1 to 66.3 (the mall's storage window and gifts); and in a browser 53.1, 53.9 (the data editor's page).
3. **With the client data patches** (only when they are installed; decision 10): 51.14 (patch 109), 61.2 to 61.4 (patch 110), 59.5, 62.1
   to 62.3 (an enchant jump and the enchant tables in the window and the tooltip), 63.1, 63.4 to 63.6 (patch 111, pets: not a 1.0.0
   gate).

Not walked: 3.4 (ticked already), 12.1 (needs a modified client), 38.11 (Korean input), 0.12 (not built). Decision 9 lists them as known
or can't test.

## 7. Build

### 7.1 Parts

Each part is one builder session as the ranking counts them, reviewed before the next; `cargo fmt --all`, clippy with `-D warnings` and
the crate's tests at the end of each, the workspace tests at the end of the piece. One cargo command at a time on the box.

1. **A7.1, the harness and S1** (3.5 sessions, split as the builder needs): section 3, the capabilities of S1, the results file, the
   merge into the page (section 5), the parser fix (5.3).
2. **A7.2, S2.** 3. **A7.3, S3.** 4. **A7.4, S4.** Then the ranking's order, as far as decision 2 says.

### 7.2 Files

| file | what |
|---|---|
| `crates/bot/src/main.rs` | `scenario list` and `scenario run` |
| `crates/bot/src/scenario/mod.rs` | the registry: each scenario's name, items, run time, `--long` parts |
| `crates/bot/src/scenario/harness.rs` | the guards, the scratch schema, the world check, the in-process servers, the restart, the log layer |
| `crates/bot/src/scenario/fixture.rs` | the `Fixture` builder (section 3.3) |
| `crates/bot/src/scenario/checks.rs` | a check, its items and quotes, the results file (section 5.1) |
| `crates/bot/src/scenario/smoke_solo.rs`, `smoke_pair.rs`, `party.rs`, `duel.rs`, ... | one file per scenario |
| `crates/bot/src/world.rs` and new `crates/bot/src/me.rs`, `mobs.rs`, `ground.rs`, `npc.rs`, `walk.rs` | the capabilities of section 2 (the world keeps routing packets; each part keeps its own state) |
| `crates/bot/src/login.rs` | the status byte as a value, a login without the select |
| `crates/bot/tests/scenarios.rs` | each built scenario as a test on `TEST_DATABASE_URL` (skipped without it) |
| `tools/checklist_server.py`, `tools/checklist_page.py`, `tools/checklist_page.html` | section 5.2 and 5.3 |
| `tools/test_checklist_bot.py` | the merge's tests (`python3 -m unittest tools/test_checklist_bot.py`) |
| `docs/testing/README.md`, `docs/testing/live-test-solo.md` | how to run the scenarios; the sort's rows marked with the scenario that now checks them; the "Every section" lines for 59 to 66 |
| `docs/plans/test-bots.md` | section 14's "bot-only scenarios" pointed here |

### 7.3 Tests by name

- `crates/bot` unit tests: `the_burst_gives_money_experience_bags_and_the_warehouse`, `purchases_pick_ups_and_moves_change_the_bags_and_the_money`,
  `monsters_enter_move_die_and_leave_the_view`, `ground_items_enter_and_leave_with_their_owner`, `a_path_goes_round_blocked_cells`,
  `the_login_status_is_a_value`.
- Harness: `the_harness_refuses_database_url_newshaiya_and_the_game_ports`, `a_scratch_schema_is_made_migrated_and_dropped`,
  `a_run_refuses_a_test_database_without_the_world`, `the_log_layer_sees_both_servers_errors`.
- Checks: `every_declared_item_is_in_the_checklist_with_its_quote` (reads `docs/testing/live-test-checklist.md` and counts items as the
  page does), `the_results_file_names_every_declared_item_once`.
- Scenarios (`crates/bot/tests/scenarios.rs`): `smoke_solo_logs_in_moves_fights_loots_shops_stores_and_relogs`,
  `smoke_pair_trades_and_logs_one_account_in_twice`, `party_and_friends_share_kills_buffs_and_part`,
  `a_duel_is_asked_staked_fought_and_ended`; one per later scenario, `--long` parts left out.
- Python (`tools/test_checklist_bot.py`): `test_merge_writes_bot_records_and_keeps_the_persons`, `test_a_moved_item_is_refused_by_its_quote`,
  `test_put_keeps_the_bot_record`, `test_report_lists_bot_lines_and_conflicts`, `test_numbered_items_get_ids`.

### 7.4 Risks

| risk | effect | answer |
|---|---|---|
| a scenario reaching the game the maintainer plays | the live game changed | the guards of 3.2, tested; `DATABASE_URL` never read; ports 30800 and 30810 refused; child tools get their `DATABASE_URL` set to the scratch schema |
| the test database's `world`, `defs` or `content` changed by a run | other tests and later runs differ | read only; the extensions on copies in the scratch schema; the world check before a run |
| the test database's import older than the live one | a real-data item passes on data the live game no longer has | the world check's counts; decision 7 |
| chance (drops, links, enchants, lapis procs, scripted monsters' marks) | a flaky failure | a bounded number of tries named in the check, the count in the evidence, fixed seeds where the server takes one; a failure says "not seen in N" rather than "broken" |
| the walk running into blocked cells or NPCs | refused steps that look like a move-check failure | the server's own A* over the map's cells (`walk`); a refused step is evidence, recorded with its position |
| the tracing subscriber per process | in `cargo test` the scenarios share one subscriber, so the log check cannot tell tests apart | the log items are checked by `bot scenario run` (one process a run); the cargo tests check packets and rows |
| long waits (obelisks, instances, the ranking window, blessings, the 200 s timer) | runs of an hour | `--long`; existing settings set for the run where they exist (decision 6); database rows for time (auctions) |
| a bot doing what no client does (paths, timing) | a pass the real client would not get | the bot's packets are the client's (`docs/plans/test-bots.md` section 4); the "Eyes:" parts and the C items stay with the maintainer |
| the box's memory (4 cores, 7.6 GB) | a run beside a build or the game | one cargo command at a time; a run is one process with two servers and up to three bots, far below the swarm's |

### 7.5 The reviewer's checklist

1. `bot scenario run` refuses with `TEST_DATABASE_URL` unset, equal to `DATABASE_URL`, or naming `newshaiya`, and with a port 30800 or
   30810 asked for; the tests show it.
2. Nothing in the diff reads `DATABASE_URL` except to compare it; no file under `config/` changes; no test or scenario starts a server
   outside the process.
3. Each built scenario's checks name the items the sort gives it, with quotes that `every_declared_item_is_in_the_checklist_with_its_quote`
   finds; no check passes on a log line where a packet or a row is the evidence.
4. The results file has no URL with a password; the merge never writes a person's `status` or `note`; a tick on the page keeps the
   `bot` record; `--report` shows bot lines and conflicts.
5. "Bot-checked" is never shown or counted as "Passed".
6. The page shows the 20 numbered items of sections 61 to 63 with ids; no existing item's id changed (compare the ids before and after
   for sections 0 to 60 and 64 to 66).
7. The scratch schema is dropped after a run and after a failed one (unless `--keep-schema`).
8. fmt and clippy clean, the workspace tests pass, `python3 tools/check_links.py` and `python3 -m unittest tools/test_checklist_bot.py`
   pass; commits staged by name, no trailer.

## 8. The maintainer's decisions

Each is marked; the recommendation follows it. Until a decision is taken the piece goes on with the recommendation's smaller side or
stops where the decision blocks it (`docs/plans/1.0.0.md` section 2).

1. **MAINTAINER DECISION: what a bot-checked item counts for at G4.** Recommendation: a bot-checked B item, like a T item, counts as "not
   known failing" and needs no live walk; its "Eyes:" note is looked at in passing during M2 if convenient, not walked. A bot failure is a
   known failing item until fixed or listed.
2. **MAINTAINER DECISION: how much of A7 1.0.0 waits for.** Recommendation: S1 to S4 (the plan's ten), then S5 and S6 (cheap, 56 items);
   stop there and report. S7 to S17 are 1.x pieces in the ranking's order; their items are "listed" for G4, not failing.
3. **MAINTAINER DECISION: the shape of a bot result in the page's file.** Recommendation: the `bot` record beside the person's result
   (section 5.2). The other way, a status value `bot` of its own, is simpler on the page but puts a bot's word where a person's goes.
4. **MAINTAINER DECISION: may a bot result replace a person's?** Recommendation: never; both are kept and a disagreement is listed in
   `--report`'s conflicts.
5. **MAINTAINER DECISION: bots against the game you play.** Recommendation: scenarios and their results only against the test server they
   start; a `bot partner` (`docs/plans/test-bots.md` section 14) that is the second player in M2 against the live server is a separate
   small piece, built only if you want bots in the sitting, and records nothing.
6. **MAINTAINER DECISION: timers in the test server.** Recommendation: no setting made for the tests; the existing ones set for the run
   where they exist (`ranking_times`, `ranking_update_delay_secs`, `card_win_chances`, `guild_party_size`), rows for time where the item
   is about an end pass (auctions), real waits behind `--long` for the rest.
7. **MAINTAINER DECISION: the test database's world and definitions.** Recommendation: the scenarios use the test database's `world` and
   `defs` as imported, refuse when the counts differ from the known import, and an agent never writes them; refreshing them from your
   import (with `tools/world/import.py` and `tools/defs/` pointed at the test database) is yours, or an agent's with your word.
8. **MAINTAINER DECISION: do the zone's unit tests make an item covered?** Recommendation: no (as sorted): they skip the socket, the
   dispatch and the real data; the bot's run is cheap once the capability is there. Saying yes would move most of the 47 B rows that
   name a unit test to T.
9. **MAINTAINER DECISION: the known and can't-test items for G4.** Recommendation: list as known issues 37.1 and 37.2 (this client draws a
   shape-13 player; a client limit unless fixes.dll changes it), and as can't test 0.12 (not built, 1.x), 12.1 (a modified client),
   38.11 (Korean input; the server side is tested).
10. **MAINTAINER DECISION: the items that need client data patches.** Recommendation: 63 (pets) outside the 1.0.0 gate, as decided for
    the pets; 51.14 and 61.2 to 61.4 walked only if patches 109 and 110 are installed for M2, else listed with the extensions' releases.
11. **MAINTAINER DECISION: where the four drills run.** Recommendation: in A5's container, as part of A5 or A10 (55.9, 56.16, 57.4,
    57.5); never on the dev box, where `tools/game-server.sh` and the data editor serve the game.
12. **MAINTAINER DECISION: the M2 sittings.** Recommendation: the three of section 6, the first with one client and no setup but the
    characters, the second with TestVail as staff and fixes.dll, the third only with the patches.
