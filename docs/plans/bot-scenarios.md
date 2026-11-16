# Bot scenarios (piece A7 of 1.0.0): spec

**Specified 2026-11-16 from piece A6's sort, revised the same day after two reviews; nothing built.** The sort of the live-test checklist
into bot-checkable, covered by test and client-only items is the last section of `docs/testing/live-test-solo.md` ("Bot-checkable and
client-only, 2026-11-16 sort"). This page says which of the bot-checkable items to build first, how a scenario runs, how its results reach
the checklist page, what the maintainer's live test keeps, what to build, and what the maintainer decides (section 8).

## In short

- Of the checklist's 553 items, **397 are bot-checkable** (B), **95 are covered by an integration test** (T), **60 are client-only** (C)
  and one is not built (X). The maintainer's live test (M2 of `docs/plans/1.0.0.md` section 4) walks 57 of the 60 C items and looks at the
  "Eyes:" parts of 47 B and T items, in three sittings (M2 sittings 1 to 3, section 6).
- A scenario is a scripted run of one to three bots against a login and game server that the run starts itself, in process, on a
  scratch schema of `TEST_DATABASE_URL`, with the real world and definitions and the real start-up of the game server (which first has
  to become a library function: part A7.0). Its proof is the answer packets the bots read and the rows in the scratch schema. It never
  touches the live PostgreSQL (refused by what sqlx would dial, by an allow-list that is 127.0.0.1:5434 unless configured, and by a
  check that the server holds no `newshaiya` database: section 3.2), ports 30800, 30810, 30880 or 30890, `config/game.toml`,
  `logs/live-test-results.json`, the repository's `.env` or `target/release`.
- A scratch schema separates the players' tables only: `content`, `world`, `defs`, `edits` and the other schemas the data editor names
  are shared by the whole test database. The scenarios that change them (the operator's tools, S11) wait for decision 13, and every
  scenario runs with `scripts = false` (the scripts' stored values are written into the shared `content`), so the script items wait too.
- Seventeen scenarios cover the 397. The first four are the plan's ten (login, move, fight, loot, shop, warehouse, relog, trade, party,
  duel); the rest are ranked by items per build session (section 4).
- Results go into the checklist page's results file as a `bot` record beside the person's result, shown as **Bot-checked**, never as
  Passed ("seen").

## 1. The sort, in numbers

| class | items | where they go |
|---|---|---|
| B, bot-checkable | 397 (4 of them shell drills, not bots) | the scenarios S1 to S17 below |
| T, covered by test | 95 | nothing to build; the test named in the sort's row is the evidence |
| C, client-only | 60 | the maintainer's live test (section 6); 3 of them are not walked |
| X, not built | 1 (0.12, web registration) | Can't test (the web API is 1.x) |

What made the numbers: an item that names the real world's data is B even when a test covers its mechanics (the tests run on a small
test world); an item is T only when a test covers its whole server side (five rows first sorted T were moved to B on review for that
rule: 37.5, 38.5, 41.10, 56.3, 57.8); the zone's unit tests are named as support but make nothing T (decision 8). The bot also opens
items the client could not do: the "modified client" and "packet tool" items 16.3, 19.4, 52.13, 54.1 and the "cannot be forced" sequence
item 39.10.

## 2. What the bot has, and what it lacks

`crates/bot` today (`docs/plans/test-bots.md`, parts 1 to 4): the login through the login server, the game handshake and character
screen, entering with the account's first character, its own position and HP, MP, SP, speeds and skills, the players in view, attacks
and skills on players, the hits it takes from area skills and monsters (`0x0513` and `0x0605`, its `AreaHit` and `MobHit` events), a
monster shape on a player only as far as it clears the hidden flag (`0x0524`), death and rebirth, sitting and leaving, the counters and
the report, `bot seed` and `bot swarm`. Its tests start an in-process login and game server on the test database
(`crates/bot/tests/swarm.rs`, `two_bots_log_in_through_a_login_server_to_a_game_server_on_the_same_database`), but **that game server is
not the real one**: it has the small test world of `crates/game-server/tests/common/mod.rs` (`..data()`, map 1 only), a game log in
memory and none of the background tasks. Its helpers (`config()`, `start`, `LOGIN_KEYS`) live in the game server's `tests/common`, which
`crates/bot/src` cannot use.

What the scenarios need, by the words of the sort's last column (each is a module of the bot; the packets are those of the sort's
legend):

| capability | what to build | first needed by |
|---|---|---|
| server | part A7.0: the game server's real start-up as a public library function (section 7.1) | everything |
| harness | `bot scenario`, the test server on a scratch schema, the guards, the dial, the child tools' environment, the fixtures, the captured log, the results file (section 3) | S1 |
| login | `login_and_select` returning the status byte as a value; a login that stops before the select; a second connection of one account | S1 |
| self | the burst's `0x0105` (level, experience, money, points), `0x0106` (bags), `0x0711` (warehouse) into a model of its own, kept up by `0x0213`, `0x0207`, `0x0508`, `0x051E`, `0x050B`, `0x0208`, `0x0204`, `0x0205`, `0x0206` | S1 |
| walk | paths around blocked cells with the server's own A* (`game_server::astar`) over the map's cells, at the bot's 0.9 of the speed; today the bot walks straight lines | S1 |
| mobs | tracking the monsters in view (`0x0601`, `0x0602`, `0x0603`, `0x0606`, `0x0305`) with their object ids, their skills and debuffs on the bot (`0x060B`, `0x0607`), the nearest of given ids, attacking (`0x0503`), chasing in reach. The blow on the bot (`0x0605`) it reads already | S1 |
| ground | `0x0401`, `0x0402` with the owner, picking up (`0x0205`) | S1 |
| npc | NPCs in view (`0x0E01` to `0x0E05`); shop (`0x0702`, `0x0703`, the goods' index from `World::shop`), warehouse moves | S1 (the rest of npc: S7 to S12) |
| pair | two or three bots in one task, each step waiting for the other's packet with a deadline; the trade (`0x0A01` to `0x0A09`) | S2 |
| party | `0x0B02` to `0x0B09`, the party's shares | S3 |
| social | friends (`0x2202` to `0x220E`), chat (`0x1101` to `0x1112`) | S3 |
| duel | `0x2401` to `0x240D` | S4 |
| items | `0x050A`, `0x0557`, `0x0559`, buffs (`0x050D`, `0x050E`, `0x010A`), casts (`0x0221`, `0x0222`), mounts | S3 (runes), S7 |
| skills | skills on monsters, on itself and its party (`0x0510`, `0x0511`, `0x0516` to `0x0519`), a player's shape kept as a look (`0x0524`), learning | S5, S6 |
| staff | the staff commands as their opcodes, the answers (`0xF501`) | S5 (stones), S10 |
| tools | the test build's `console`, `mall`, `data-editor` and `game-server config` as child processes (section 3.5), a scratch rules file | S11 |
| restart | stopping the game server through A7.0's handle and starting it again on the same schema | S5 |
| guild, market, union, gambling | `0x0Dxx`, `0x25xx`; `0x23xx`, `0x1Cxx`; `0x0B0B` to `0x0B1A` and `0x0Cxx`; `0x31xx` | S12, S13, S14, S16 |

## 3. The harness

### 3.1 The command

```
bot scenario list                                        the scenarios, their items and their run times
bot scenario run <name>... | all [--long] [--results logs/bot-results.json] [--keep-schema]
```

`run` starts the servers (3.3), plays each scenario in order, writes the results file (section 5) and prints one line per item:
`0.4 bot-checked: five kills, 5 x 0x0207, exp 1,234 -> 1,734` or `0.5 FAILED: no drop in 30 kills`. Exit codes as the other commands:
0 every item checked, 1 an error or a failed item, 2 refused (the guards). `--long` lets the scenarios with waits over ten minutes run
(S5's blessing top, S12's ranking window, S15); without it they are skipped and say so. The same scenarios are cargo tests (section 7)
without `--long`'s parts. `bot scenario run` refuses to run from `target/release` (section 3.5).

### 3.2 The database

- **Which.** `TEST_DATABASE_URL` only, read as the swarm tests' `test_pool` does (`crates/bot/tests/support/mod.rs`), **never with the
  `DATABASE_URL` fallback of `TestDb::create`** (`crates/game-server/tests/postgres.rs`) or of the data editor's test helper
  (`crates/data-editor/tests/common/mod.rs`), which with `TEST_DATABASE_URL` unset would make and migrate a scratch schema in
  `newshaiya`. One public function of the game server's library reads it and applies the refusals below
  (`game_server::server::start::test_database_url`, section 7.2); the harness and A7.0's own tests both use it. Host, port and
  database are never taken from the URL's text: both URLs are parsed with `sqlx::postgres::PgConnectOptions::from_str` and compared by
  `get_host`, `get_port`, `get_socket` and `get_database`, which is what sqlx will dial. (sqlx-postgres 0.9 lets the query parameters
  `host`, `hostaddr`, `port` and `dbname` override the URL's, `options/parse.rs`, so `...@127.0.0.1:5434/shaiya?port=5433` reaches
  5433; and it fills a missing host or port from `PGHOST`, `PGHOSTADDR`, `PGPORT`, or a socket directory, `options/mod.rs`.) Refused:
  - when `TEST_DATABASE_URL` is unset;
  - when it carries a `host`, `hostaddr`, `port` or `dbname` query parameter (only `options`, for the `search_path`, and the TLS ones
    are taken), or when `PGHOST`, `PGHOSTADDR` or `PGPORT` is set in the process's environment;
  - when it parses to a socket (`get_socket` is some) or to no host: which server it reaches cannot be told;
  - when its host is a container-bridge address (172.16.0.0/12): the live container `newshaiya-postgres` sits on the default docker
    bridge, and its 172.17.x.x:5432 is reachable from the box while being neither 127.0.0.1:5433 nor one of the box's own addresses;
  - when it reaches the same PostgreSQL server as `DATABASE_URL`, **whatever the database name**: the same port on the same host, with
    the hosts resolved first (`localhost`, `127.0.0.1`, `::1` and the box's own addresses are one host). `DATABASE_URL` is read only to
    compare, from the environment or from the repository's `.env` found with `dotenvy::dotenv_iter` (or `dotenvy::from_path_iter` on
    the repository root's `.env`, which the harness finds from its own executable's path, not the working directory), never with
    `dotenvy::dotenv()`, which would load the whole `.env` into the process (section 3.5's note);
  - when its host and port are not on the allow-list, which is 127.0.0.1:5434 only (the dev box's test database) when nothing else is
    configured; `BOT_TEST_SERVERS` (a `host:port` list, compared after the same parsing) replaces it, as A5's container does for its
    own. So 127.0.0.1:5433 is refused also when no `DATABASE_URL` is found (dotenv's search covers only the working directory and its
    parents), and the comparison with `DATABASE_URL` above is a second line, not the only one;
  - when the database (`get_database`) is `newshaiya`;
  - **the backstop, independent of addresses:** on the first connection to the test URL, before `CREATE SCHEMA`, when
    `SELECT EXISTS (SELECT 1 FROM pg_database WHERE datname = 'newshaiya')` is true, or the same for `DATABASE_URL`'s database name
    when one is known: a server that holds the live database is never a test server, whatever address reached it. **The builder's first
    step** (read only, before writing any code) is to confirm that the test cluster on 127.0.0.1:5434 has no `newshaiya` database
    (`SELECT datname FROM pg_database` there); if it has one, the builder stops and asks the maintainer instead of weakening the check.
- **The scratch schema.** Each run makes `bots_<8 hex>`, runs the migrations there with `search_path` set (as `TestDb::create` does,
  less its fallback), and drops it at the end unless `--keep-schema`. The scratch schema's `accounts` id sequence starts at a random
  offset above 1,000,000: the login server's `account_login` NOTIFY is database-wide, so a user id another run or test also has would
  be kicked by it. The scenario tests run one at a time (a process-wide lock in `crates/bot/tests/scenarios.rs`).
- **What it does not separate.** The migrations write the schema names `content`, `world`, `defs` and `edits` into their objects
  (0030 to 0036), and the server reads `content.extensions`, `content.setting_values`, `content.ext_*`, `defs.*` and `world.*` by those
  names; the data editor uses `Schemas::default()` (`crates/data-editor/src/registry.rs`), which names `defs`, `world`, `edits`,
  `content`, `original_defs`, `original_world`, `client` and each extension's own `ext_<name>` schema, and its `ext` commands read and
  write them. `search_path` does not redirect any of them. So all of those are the test database's own, shared by every run and every
  test: **every scenario sees the extensions enabled in the test database's `content`** (their settings, rules, item effects and skill
  abilities), and a scenario that changes them (S11's `data-editor` apply, undo, `ext enable`, `disable`, `remove`, a setting through the
  editor) changes the shared test database. Those items wait for decision 13.
- **The scripts write the shared `content` too.** The real start-up's script values writer (`script_writer`, through
  `crates/game-server/src/pg/admin.rs`) writes `content.script_values` and `content.script_globals`; the kill-streak script
  (`tests/fixtures/extensions/kill-streak/main.lua`) sets the killer's values on every `pvp_kill` and clears the victim's on every death.
  And `content.script_values.character_id` references `characters (id)` (0033, line 26) as that name resolved when the table was first
  made: the `characters` of whichever schema came first on that migration's `search_path`, not the scratch schema's. A write for a
  scratch character id then breaks that reference (or names another schema's character), and the writer's error fails the "no errors"
  items. So **every scenario runs with `scripts = false`** in its scratch file (section 3.3), and the items that need the scripts running
  (60.6, whose `.scripts` names the four scripts with their state; 60.8; 60.9) wait for decision 13 with S11's writing items. With
  the scripts off the game server writes nothing outside the scratch schema (the script values writer is its only writer of `content`,
  `world`, `defs` or `edits`); the child tools' writes are S11's (above).
- **The world and definitions** are read only. Before the first scenario the harness checks them as `world_and_item_definitions_load`
  does (68 maps, 1,724 NPCs) and refuses otherwise (decision 7).

### 3.3 The servers and the dial

- **The game server** is started by part A7.0's public function, the same start-up `main.rs` runs (the settings' layers, the rules,
  the scripts' options, the world, obelisks, bosses, monster AI and Lua, quests, kill status, products, the game log to the database,
  the monster id counter, closed quests, questions, the market, the supervised tasks, and the account notifications), on a listener
  the harness binds at 127.0.0.1 port 0. Its four inputs come from A7.0's split of `Config::read` (section 7.1, part 0),
  `Config::load_from(&startup, file, true)` with `startup` =
  `Startup { bind: <the listener's address>, database_url: <the test URL with the scratch search_path>, server_id, config: Some(<scratch TOML>) }`
  and `file` = `read_config_file(Some(<scratch TOML>))`, which returns
  `(Config, Vec<Resolved>, RuleSources, ScriptSources)` with the database layers read from the scratch URL exactly as
  `Config::load` reads them from `DATABASE_URL` (the extensions' settings in `content.ext_settings`, the editor's values in
  `content.setting_values`, the extensions' and the editor's rules, the scripts' sources); the migrations it runs are a no-op on the
  migrated scratch schema. Never `Config::load()` or `Config::inspect()`, which read the environment (`Startup::from_env`, so
  `DATABASE_URL` and `GAME_CONFIG`) and `config/game.toml`.
- **The scratch TOML, always.** Every scenario writes one into a temporary directory, even when it sets nothing else, and passes its
  path as `Startup.config`: it becomes `Config.config_path`, which the console's `reload` reads again
  (`crates/game-server/src/server/console.rs`, `read_everything`). With `config: None`, `reload` would read `config/game.toml` relative to
  the working directory, the repository's live file when `bot scenario run` starts there; `reload` is among the tools and 53.2, 53.3
  and 53.8 use it. The file holds `scripts = false` (section 3.2) and the scenario's settings and rules (S5's rules file for 59.2 to
  59.4, 58.3's settings). Never `config/game.toml`, never the shell's `GAME_CONFIG`. Because the editor layer (`content.setting_values`)
  lies above the file, after `load_from` the harness checks that each setting its file names resolved to the file layer
  (`Resolved.layer`), and refuses with the layer that won otherwise, so a value someone set in the shared `content` cannot change a run
  unseen.
- **The login server** in process as the swarm test starts it (`login_server::server::serve`), on 127.0.0.1 port 0, with the game
  server's id a random 100 to 250 added to the scratch schema's `game_servers`. Its `login_server::config::Config` is a struct literal as
  `crates/bot/tests/swarm.rs` builds it (`bind: 127.0.0.1:0`, the pool given), **never `Config::from_env`**, which reads `DATABASE_URL`
  and binds `LOGIN_BIND` or `0.0.0.0:30800` by default.
- **The dial.** The login server's select answer gives an address and the bot adds port 30810 (`bot::login::GAME_PORT`): with the test
  server listed at 127.0.0.1 that is the live game server. So the harness owns every game connection: it always replaces the port with
  the current listener's (after every restart too), refuses to dial a refused port whatever the answer says, and refuses a setting or a
  bind of one. The refused ports are the live game's: 30800 (login), 30810 (game), 30880 (the checklist page, `tools/checklist_server.py`)
  and 30890 (the data editor's `DEFAULT_BIND`, `crates/data-editor/src/serve.rs`). Scenario code never uses `GAME_PORT`.

### 3.4 The log

The process installs one tracing subscriber whose layer keeps both servers' lines in memory; the "no errors" items read it (no ERROR, no
panic; WARN only "slow statement", "time to acquire", "heartbeat failed").

### 3.5 The child tools

`console`, `mall`, `data-editor` and `game-server config` call `dotenvy::dotenv()`: with only `DATABASE_URL` set, the repository's `.env`
fills the rest, including `EDITOR_EXPORT_FILE=db/edits/edits.json`, which the data editor writes after every apply and undo (the live
game's export), and `game-server config` reads `config/game.toml`. So each child is started with:

- `env_clear()` and an allowlist only: `PATH`, `DATABASE_URL` = the test URL with `options=-csearch_path%3Dbots_<hex>`, `GAME_CONFIG` =
  the scenario's scratch TOML, `RUST_LOG`;
- its working directory a fresh temporary directory, so that dotenv (which searches the directory and its parents) finds no `.env`;
- the test build's own binaries: those next to the running test or `bot` binary in its profile directory (`target/debug`); never
  `target/release` (the live build), never a `cargo build --release`. `cargo test -p bot` builds none of them (`console` and `mall` are
  `login-server`'s binaries, `data-editor` and `game-server` their crates'), so a missing or old one would be picked up as it is. The
  build step is named and comes first, as its own cargo command: `cargo build -p login-server -p data-editor -p game-server` (debug);
  `docs/testing/README.md` and the refusal's message say so. A child binary is refused when it is missing, or when it is older than the
  newest file under its crate and the workspace crates it depends on (`crates/login-server`, `crates/shaiya-proto` and
  `crates/shaiya-crypto` for `console` and `mall`; `crates/game-server` and those two for `game-server`; `crates/data-editor` and the
  game server's for `data-editor`), `db/migrations` or `Cargo.lock`: the message names the build command;
- never `data-editor serve`: a child with a cleared environment would bind the live editor's 127.0.0.1:30890 (or fail on it), and no
  B item needs the page (53.1 and 53.9 are C, 57.4 is a drill in A5's container). `children.rs` refuses the `serve` word.

`child_tools_get_a_clean_environment_and_no_dotenv` (section 7.3) proves it: a child started this way sees only the allowlist and the
repository's `.env` values are absent; `a_stale_or_missing_child_binary_and_serve_are_refused` the rest.

**The bot's own process.** `dotenvy::dotenv()` loads the whole repository `.env` into the process that calls it (`DATABASE_URL`,
`EDITOR_EXPORT_FILE`, the rest); the bot's `main.rs` calls it in `connect`, `run_seed` and `run_swarm`, and the swarm tests'
`test_pool` calls it. The scenario paths do not: `bot scenario` uses none of those three, the scenario tests reach the database only through
`test_database_url` (no `test_pool`), and the comparison reads `.env` with `dotenv_iter` or `from_path_iter`, which hand back the lines
without setting them. Nothing in process reads those variables anyway (the game server's `Config` comes from `load_from`, the login
server's from a struct literal, section 3.3; children start with a cleared environment), and `the_scenario_process_has_no_dotenv_values`
checks that `DATABASE_URL` and `EDITOR_EXPORT_FILE` are not in the environment of a scenario run unless the shell set them.

### 3.6 The fixtures

Each scenario writes its own accounts and characters into the scratch schema before the servers load them: the account
(`login_server::accounts::PgAccountStore::create_account`, a fixed test password), `account_factions`, the character row (race, class,
level, experience, map, position, money, stats, HP, the account's status for staff), `character_items` (uids from `item_uid_seq`),
`character_skills`, `character_quick_slots`, `bank_items`, `character_quests`, guild rows. A `Fixture` builder in
`crates/bot/src/scenario/fixture.rs` does it with the names of the checklist (sefewfe, PISS, TestPriest, TestRanger, TestVail, ...), so the
`game_log` rows carry the names the items quote. Item ids are looked up in `defs.items` by type and type id, or by name where the
checklist names an item (the Short Bow); a lookup that finds nothing fails the scenario with the name, not a guess.

### 3.7 What a check is

A scenario is a list of steps; each step ends in one or more checks, each check names the items it proves (`0.4`, `1.3`) with a short
quote of the item's text (`"Fight (sefewfe)"`). A check passes only on the packets and rows it names, read within its deadline; on a
miss it records what it saw instead and the scenario goes on where it can. An item is bot-checked when every check that names it passed
in the run. A check may also name a C item as a **server half** (the C items whose row in the sort points at a scenario, section 6): its
record says so and never makes the item done.

## 4. The scenarios, ranked

The first four are the plan's ten, in its order. The rest by items per build session (a session as in `docs/plans/test-bots.md`
section 13: one builder's part with its tests); the effort counts the capabilities a scenario is the first to need.

| rank | scenario | B items | new capabilities | sessions | items a session | run time |
|---|---|---|---|---|---|---|
| 0 | A7.0 the real game server as a library | 0 | server | 1 | | |
| 1 | S1 smoke-solo: login, move, fight, loot, shop, warehouse, relog | 15 (and 64.2's server half) | harness, login, self, walk, mobs, ground, npc (shop, warehouse) | 3.5 | 4 | 10 min |
| 2 | S2 smoke-pair: trade, the same account twice, the partner's relog | 12 | pair, trade | 1 | 12 | 5 min |
| 3 | S3 party and friends | 19 | party, social, items (runes) | 1 | 19 | 6 min |
| 4 | S4 duel | 19 | duel, buffs read | 1 | 19 | 5 min |
| 5 | S5 player kills (two factions) | 34 | skills on players (there), items, staff (stones), restart, a scratch rules file | 1.5 | 23 | 15 min (`--long`: 25) |
| 6 | S6 skills on monsters and oneself | 22 | skills | 1 | 22 | 10 min |
| 7 | S15 the world: obelisks, bosses, instances, scripted monsters, guards, paths | 54 | staff kills, long waits | 2.5 | 22 | 60 min (`--long`) |
| 8 | S9 quests and quest drops | 21 | npc (quests) | 1 | 21 | 10 min |
| 9 | S12 guilds, the house, the ranking battle, the bank, wars | 64 | guild, guild war | 3 | 21 | 20 min (`--long`: 35) |
| 10 | S10 staff commands | 19 | staff | 1 | 19 | 5 min |
| 11 | S7 items, mounts, moves | 28 | items, mounts | 1.5 | 19 | 15 min |
| 12 | S13 personal shops and the auction house | 21 | market | 1.5 | 14 | 10 min |
| 13 | S11 the operator's tools | 27 | tools, the isolation of decision 13 | 2 | 13.5 | 15 min |
| 14 | S8 the blacksmith | 13 | npc (blacksmith), statistics | 1 | 13 | 10 min |
| 15 | S16 edges: packets the client cannot send, the gambling house, a quiet log, a stuck player | 13 | gambling, raw packets | 1 | 13 | 10 min |
| 16 | S14 union | 12 | union | 1 | 12 | 5 min |
| 17 | S17 drills (shell, in A5's container) | 4 | none in the bot | 1 | 4 | 10 min |

In all about 27 sessions. Decision 2 (section 8) is how many of them 1.0.0 waits for.

### 4.1 S1, smoke-solo (items 0.1 to 0.7, 0.10, 0.11, 1.3, 1.4, 48.1, 48.8, 48.14, 48.15; 64.2's server half)

Fixtures, from the smoke list's table: the second player account with **sefewfe** (elf archer, level 10, Light, map 1 (565, 1818), the
Short Bow worn, 1,000,000 gold, 10 Apples (25/1) in bag 1 slot 0, 10 Small Ressurrection Runes (100/81) in slot 1, an empty warehouse)
and **TestPriest** (so the list has both names); on another account **Diver** (level 15, experience above its level's start, HP 5, map 1
beside the monkeys) for the death items, a character with a Hangul name for 48.14, and **Bare** (no items at all, nothing worn) for
64.2's server half.

1. **Login** (0.1): a wrong password once, the status byte and the connection kept; the right one: the list, the select, the five records
   with sefewfe and TestPriest; `login_log` has both tries.
2. **Enter** (0.2, 48.1): sefewfe's burst against the fixture (map, position within 1, money, the bow, the Apples, the runes, HP at the
   maxima), the NPCs in view after `0x0201`, connected after 60 s; `game_log` 107 and 232 'Enter'.
3. **Move** (0.3): the path to (740, 1815) and half back, every step echoed, no `0x020B`, monkeys (2008, 2009) appearing.
4. **Fight** (0.4, 1.3): five kills with `0x0503`, a `0x0606` and a `0x0207` each, `characters.exp` after; one monkey left to hit
   (`0x0605`, HP down), then standing: `0x0505` gains.
5. **Loot** (0.5): kills until a drop of its own within 30 kills, the pick-up into the first free place or the money; `game_log` 111 or
   161. No drop in 30 kills fails the item with the count.
6. **Shop** (0.6): to (535, 1812); NPC 1/5's Long Sword (−100), sold (+10); NPC 1/8's two Pomegranates (−5,000); `characters.money` and
   `game_log` 113, 114.
7. **Warehouse** (0.7): at (491, 1785) the Apples in (fee 0), out (fee 11 to 13), the runes in; `bank_items`, `game_log` 121, 122.
8. **Relog** (0.10): sit, `0x0107` after 10 s, select: the burst equals the state before; quit (`0x010D`); log in again: the same; the
   runes taken out of the warehouse.
9. **Death** (1.4, 48.8): Diver lets a monkey kill it, `0x0553` 2: `0x0551` at the bind, 5 % of its level gone; a second death left to
   the 200 s timer (`--long`); `game_log` 102, 105, 106.
10. **Bare** (64.2, server half): enters with `0x0106` holding 0 items, the zone entry ends with its `0x0521`, the connection stays.
11. **The log** (0.11, 48.15) and the rows' times and names (48.14).

### 4.2 S2, smoke-pair (0.8, 0.9, 8.2 to 8.6, 14.4, 15.1, 15.2, 30.2, 63.8)

Fixtures: sefewfe as in S1 and **PISS** (the first player account, human priest, level 1, map 1 (521, 1792), a staff, 0 gold, empty
bags); for 8.6 a Fury character on map 42 and a Light one beside it.

1. **Trade** (0.8): sefewfe walks within 10 of PISS, asks, PISS says yes; the Apples and 1,000 gold, both ready; both sides' packets,
   rows and `game_log` 116, 164, 115, 163. A second request closed by sefewfe: the cancel to both, nothing moved.
2. **What ends a trade** (8.2 to 8.5, 14.4, 15.2): one trade each ended by a step over 10, an item move, a pick-up, a sale, a death (PISS
   with HP 1 beside a monkey), a drop and a warehouse move; one with too little room; quest, equipped and bound items offered; a request
   left 30 s.
3. **Drops** (15.1): sefewfe drops an Apple; PISS's pick-up refused, 30 s later taken; another left: gone at 60 s.
4. **Factions** (8.6): refused off map 42, done on it.
5. **The same account twice** (0.9): PISS logs out; a new connection logs in as sefewfe's account while sefewfe is in the world: one
   "login accepted", the old game connection's `0x0004` 0 and close (through A7.0's account notifications), the new one's character
   screen after the 10 s stay, sefewfe entering where it was with its gold.
6. **PISS relogs** (0.10's second half): the Apples and the 1,000 still there. The log (30.2).
7. 63.8 (pets, not a 1.0.0 gate) only with `--long` and the pets extension already enabled in the test database (S2 does not enable it:
   decision 13).

### 4.3 S3, party and friends (2.1 for another, 3.2, 3.7, 4.10, 7.1 to 7.5, 11.1 to 11.4, 13.6 to 13.8, 45.3, 48.9, 48.11, 56.9)

Fixtures: **TestPriest** (human priest, level 30, Healing 102, 116, 123, 103, 126 learnt, a Movement Rune, a Party Member Summon Stone, a
Target Resurrection Rune), **TestRanger** (elf ranger, level 30), a third Light character for 56.9; map 1 near (241, 1816) (monster 118,
the debuff for 3.7) and the monkeys.

Steps: invite and yes; kills within 100 and one member over 100 away (7.1, 7.2); 116 on the other, 123 for both (3.2, 7.3); the debuff
from monster 118, then 103 (3.7); 102 on the other (2.1); a death and the party wait, 30 s, beside the leader, and steps at full speed
right after (7.4, 45.3); 126 on a dead member (4.10); the three items (13.6 to 13.8); leader, kick, leave, logout (7.5); the loot rule in
turn with a member closing its connection at the kill (56.9); friends asked, refused, left 30 s, offline and online, removed, the party
search (11.1 to 11.4); chat of each kind and the `chat_log` rows, the party's 210 and 211 (48.9, 48.11).

### 4.4 S4, duel (23.1 to 23.11, 23.13, 26.3, 43.6, 50.1, 50.3, 50.4, 56.3, 56.5)

Fixtures: **TestRanger** and **TestPriest** (Light, level 30, map 1 near (1001, 1616), 10,000,000 gold each, a few items in the bags; for
26.3 the lapis weapons and armour of checklist section 26; for 50.1 a Life Elixir and a stat potion; for 43.6 a Small Ressurrection
Rune; a merchant in reach for 56.3).

Steps: ask and refuse, ask and leave 10 s (23.1, 23.2); accept, stakes on one side seen by the other, a change after ready (23.3); closes
by a close, a move and a step over 40 (23.4); a staked item sold, dropped and used, each closing the window with nothing taken at ready
(56.3); both ready: stakes out of the rows, `0x2404` after 5 s, no blows before (23.5, 23.6); the kill: the result, both stakes at the
feet as the winner's, the loser's pick-up refused for 30 s, no loss, victories and defeats 1 and 1 (23.7, 56.5); give-up, out of the
area, a monster's blow, each with stakes back on the ground (23.8 to 23.10); a party heal that does not reach (23.11); a debuffed player
asked (23.13); the lapis between them (26.3); the rune buttons after a duel death (43.6); the item buffs kept and the class buff gone,
after a relog with the time left, and gone at a monster's kill (50.1, 50.3, 50.4).

### 4.5 S5 to S17 in brief

Each scenario's items are those its number marks in the sort's last column; the fixtures are those of the checklist section the items
come from, written into the scratch schema. Where a C item's row names the scenario for its server half, the scenario declares it
(section 3.7); those are listed here.

- **S5, player kills.** A Light and a Fury bot of level 30 on map 1 near (1004, 1616) (the bot's fight loop as it is, with fixtures);
  a third for the party and area items; TestMage's Fire Thorns and Fire Wall and TestRanger's Trap for section 46; six Goddess
  Blessings; the stones made with `/imake` by a staff bot (58.1, 61.1); the run's scratch TOML (section 3.3) with `level-gap`, a
  `deny attack` rule for the run's hour and `market-no-pvp-gain`, read at start through `RuleSources` (59.2 to 59.4); a restart for
  22.9. With `scripts = false` the kill-streak script stays out of its kills. The blessing top's ten minutes are `--long`.
  Server half of 51.14 (the stones' 2, 5, 10 times).
- **S6, skills.** One bot per class with the section's skills learnt, next to the map 1 and map 2 monsters of checklist sections 3, 4
  and 6; the lapis weapons of section 26; Charge for 45.4; a second bot for the views (4.1, 4.3, 4.6). Server half of 6.2 (6.1's
  `0x0607` and its end).
- **S15, the world.** Level-60 bots on maps 18, 30, 47, 65, 45, 14, 17, 19, 20, 48, 49, 67, 64; a staff bot (`/mera`, `0xF704`) to kill
  the bosses whose HP a bot cannot take in a run; the waits (obelisks 3 and 10 minutes, the instance's 5.5, the boss chains) make it
  `--long` only. Server halves of 42.1 to 42.7 (a `0x0603` or `0x0E03` every 100 ms step, none late, the last one where the monster stays).
- **S9, quests.** ProbeHero and sefewfe at the real quest NPCs of checklist sections 10 and 39. For 39.10 the start-up spawns monsters on
  all 68 maps and uses up object ids, so a counter set below 16,001 before the start is passed long before the bot's monster appears.
  What makes a sequence item (`crates/game-server/src/drops.rs`, `sequence_item` and the drop's caller): the monster carries gold
  (`def.money != 0`) and has a level of 1 to 99; the grade comes from the **first** group, in group order, whose sequence divides the
  object id, and a grade of 0 for the monster's level tens in that group ends the search (a later group that would give a grade is not
  asked); `pick` can still give nothing, for a limited item of the grade. So the harness places the counter (in memory through the
  context, or before the start allowing for the start-up's spawn count) so that within N spawns an id lands on a monster near the bot
  that meets all of it, judged against the first dividing group; the bot watches the object ids of `0x0601`, kills that monster, picks
  up the item, and records the id, the group and the grade as evidence. Because of the limited items it tries a bounded number of
  qualifying kills (named in the check, say 10) and fails as "not seen in N" rather than "broken".
- **S12, guilds.** TestPriest, TestMage, TestRanger with the guilds of checklist sections 9, 25 and 34 to 36 written as rows;
  `guild_party_size = 2`; `ranking_times` set to the run's hour and `ranking_update_delay_secs` 120 (existing settings, decision 6); a
  restart for 35.11 and 57.10; the guild and friend lists after a rename (41.10). Server half of 36.1 (`0x0D29`).
- **S10, staff.** TestVail at staff level 1 (status 16) beside TestRanger and TestPriest on map 1, as checklist sections 37 and 38;
  `/stopon` as the staff packet with a step refused (37.5), `/event on` and `off` on HP and buffs (38.5), a staff member moved to 11 no
  longer getting questions (57.8). Server half of 37.1 (the guards leave the hidden staff member alone: TestVail beside a guard of the
  other faction gets no `0x0E05`).
- **S7, items.** The item lists of checklist sections 13, 14, 17, 18 and 43 as `character_items` rows; real monsters for the stun and
  the deaths; a second bot for the looks and the passenger. Server halves of 13.4 (the Skill Reset Stone leaves the free reset's count:
  `0x021B` in the next burst) and 41.4 (`0x021B` after a use and a relog).
- **S13, market.** ProbeHero, sefewfe and TestVail on map 42. For 40.11 and 56.13 the auctions' end times are moved into the past in the
  scratch schema **and the server restarted**, because the auction house is loaded into memory at start (`load_market`); no 7-hour wait.
- **S11, the operator's tools.** The test build's `console`, `mall`, `data-editor` and `game-server config` as children (section 3.5)
  against the scratch schema; restarts. Its items that change `content`, `world` or `edits` (53.2 to 53.8, 58.2, 58.4, 60.8) and those
  that need the scripts running (60.6, 60.9; section 3.2), 12 of its 27, are not built until decision 13; the other 15 (44.3, 44.10,
  44.12, 44.13, 48.12, the eight of section 51, 58.3, 59.1) do not need it.
- **S8, the blacksmith.** The lapis, hammers, charms and Lapisia of checklist section 19 beside a blacksmith; the rates read over enough
  tries for a bound (300 links, 1,000 enchants a step for 62.4), with the bound and the count in the evidence. Server halves of 16.1 (the
  blows with worn gear), 59.5 (the three-step jump), 62.1 (the blows' rise at +4) and 62.3 (`0x0525` per armour step).
- **S16, edges.** The bot sends what the client cannot: a repair and a link far from a blacksmith, a gambling sit far from the NPC, chat
  with a zero byte; the gambling house with `card_win_chances` all 1000 for 52.7 and a few thousand spins for 52.12; one bot that stops
  reading in the auction house while others trade (55.10). Server half of 52.8 (the gold in the answers and the 192 rows).
- **S14, union.** TestRanger, TestPriest and a third Light bot, as checklist section 28.
- **S17, drills.** Shell steps in A5's container, never on the dev box: `kill -9` and the restart loop (55.9), the container's database
  stopped for seconds (56.16), the data editor's Host check (57.4), the checklist page's Host check on a test port with a scratch
  `--results` file (57.5); and a fifth step, 57.3's server half: `create_account` refusing 5 characters and taking 6 and 16 (it writes an
  account, so only there).

## 5. Recording the results

### 5.1 The bot's file

`bot scenario run` writes `logs/bot-results.json` (or `--results`):

```json
{"schema": 1,
 "run": {"at": "2026-11-20T10:00:00Z", "commit": "<git rev-parse HEAD>", "dirty": false, "scenarios": ["S1", "S2"],
         "database": "TEST_DATABASE_URL, schema bots_1a2b3c4d", "servers": "in process"},
 "items": [{"item": "0.4", "quote": "Fight (sefewfe)", "part": "item", "result": "checked", "scenario": "S1 smoke-solo",
            "evidence": "five kills: 5 x 0x0207, characters.exp 1234 -> 1734", "at": "2026-11-20T10:03:12Z"},
           {"item": "64.2", "quote": "A character with no items enters", "part": "server half", "result": "checked", "...": "..."}]}
```

`result` is `checked`, `failed` or `skipped` (a `--long` part not run); `part` is `item` or `server half` (a C item). The database is named
by its variable and schema, never by its URL (no password in a file).

### 5.2 Into the checklist page's file

`python3 tools/checklist_server.py --bot-results logs/bot-results.json` reads the file, finds each item by section and number as the page
counts them (`tools/checklist_page.py`'s `parse`, the same count as the sort's rows), checks that the quote is in the item's text
(whitespace and case aside) and refuses that entry loudly if not (a reworded or moved item), and writes into
`logs/live-test-results.json`, under the item's id, **only the `bot` key**:

```json
"s0-1a2b3c4d": {"bot": {"result": "checked", "part": "item", "at": "...", "scenario": "S1 smoke-solo", "commit": "...", "evidence": "..."}}
```

**When.** The first merge into the real `logs/live-test-results.json` comes after decisions 3 and 4 (section 8) are taken, and the
maintainer runs it (or names who may); a builder never does, and runs the merge only on temporary files, as its tests do.

- It never writes `status`, `note`, `at`, `section` or `item`: an entry it creates has the `bot` key alone, and an entry a person made
  keeps its own keys untouched (decision 4). A `bot` record replaces an older `bot` record only.
- The page computes an item's status as `results.get(id)?.status ?? (done ? "pass" : "")` (`tools/checklist_page.html`); an entry with
  `"status": ""` would turn a ticked item (`- [x]`, "Passed (in the file)") unmarked. Besides writing no `status`, the page and
  `--report` treat a missing or empty `status` as "no person result" and fall back to the ticked state, so a bot record on the ticked B
  items (4.9, 6.3, 33.1, 33.5, 34.3, 35.1, 35.10, 35.12) leaves them passed.
- The live page server runs on 30880 and serves `logs/live-test-results.json` (`tools/checklist_server.py`, `--bind` and `--results`;
  no pid or lock file says which file a running server has). So the merge contacts a page server **only when its own `--results` is
  the default `logs/live-test-results.json`**: then it goes through the server when one answers (a new `POST /api/bot`, loopback only,
  under its lock, so a tick on the page at the same moment is not lost), and the POST carries the target path, which the server refuses
  unless it is its own results file. With any other `--results` (a builder's merge, `tools/test_checklist_bot.py`) the merge never opens
  a connection and writes that file itself with the server's own `save`; so does the default case when no server answers. The Python
  tests assert that no connection is made for a temporary file (`socket.socket` patched to fail the test) and that the server (started
  by the test on a free port with a temporary results file, never 30880) refuses a POST naming another path.
- `PUT /api/results/<id>` (the page's tick) keeps the `bot` record it finds; today it replaces the whole entry.
- `checklist_server.py --report` prints a bot line after the person's: `0. Bot-checked (2026-11-20, S1): ...`, the failed ones as
  `0. Bot FAILED (...)`, server halves as `64.2. Server half bot-checked (...)`, and a "conflicts" list where a person's Passed meets a
  bot's failure or the other way round. Its list of results whose item is gone shows orphaned bot records too (today it lists only
  entries with a status).
- The page (`tools/checklist_page.html`) shows "Bot-checked <date>" (or "Bot failed", or "Server half bot-checked") as a tag on the item,
  a filter for each, and the count beside the others. An item with only a bot record counts as bot-checked, not as passed: the word
  "Passed" stays for what a person saw.

### 5.3 What the page must read first

- The 20 items of sections 61 to 63 are numbered lines (`1. [ ]`), which `parse` skips: they have no id and no row on the page. The
  parser takes `N. [ ]` as well as `- [ ]` (the file stays as written; they get ids for the first time, so no result is lost).
- Sections 59 to 66 have no line in `live-test-solo.md`'s "Every section". Adding those lines alone would make the page list every
  one-client item among them as "a one-client item in no sitting". So the builder adds, in one change, their "Every section" lines (the
  group by the number of clients, as the other rows) and a new one-client sitting, "13. Extensions and the client facts", naming their A
  items with the setup their sections give; `parse` must then report no problem.

## 6. The maintainer's live test (M2)

`docs/plans/1.0.0.md` section 8 (decision 8) says what needs eyes is listed for live testing. The list is the C items and the "Eyes:"
parts of B and T items: of the 60 C items **57 are walked** and 3 are not (3.4, ticked already; 12.1, a modified client; 38.11, Korean
input), and the 47 "Eyes:" parts are looked at in passing (decision 1). One client unless it says two; a bot can be the second player
(decision 5).

**What is proven before the sitting.** A C item's server half is proven by a T test where its row names one, or by a scenario where its
row names one (section 4.5). With decision 2's recommendation (S1 to S6 built before M2), these server halves are proven: 64.2 (S1),
51.14 (S5), 6.2 (S6). These are **not**, and are walked with the server side unproven (a failure seen could be either side): 13.4's stone
part and 41.4 (S7), 16.1, 59.5, 62.1, 62.3 (S8), 37.1's guard part (S10), 36.1 (S12), 42.1 to 42.7 (S15), 52.8 (S16), 57.3's
`create_account` part (S17). Likewise an "Eyes:" item whose B scenario is not built by then (S7 to S17) is walked whole, as the
checklist writes it.

The sittings are named "M2 sitting 1" to "M2 sitting 3", apart from the twelve sittings of `live-test-solo.md` (and its sitting 13 of
section 5.3).

1. **M2 sitting 1: one client, map 1, a blacksmith and the gambling house** (a level-30 and a level-60 character): the smoke list
   walked once with the real client (G2; the bots have done its server side); C items 6.2, 13.4, 41.4, 16.1, 42.1 to 42.7 (map 1, map
   47's crocodiles, the guards, a walking NPC, a Lua boss on map 65), 44.1, 45.1, 45.5, 45.6, 52.1, 52.6, 52.8, 52.9, 55.1, 57.3, 64.1,
   64.2, 64.4; the "Eyes:" of 0.1, 1.1, 1.2, 1.4, 3.1, 4.8, 10.1, 10.5, 10.7, 14.2, 16.2, 17.1, 19.1, 24.1, 27.1, 32.1, 41.9, 41.11,
   44.2, 44.9, 52.3, 52.10, and in a browser 53.10.
2. **M2 sitting 2: two clients, or one and a bot, with TestVail as staff and fixes.dll installed:** C items 37.1, 37.2, 49.2, 49.4,
   49.7, 50.2, 51.3, 46.8, 64.3, 65.1 to 65.5, 36.1, 40.16, 66.1 to 66.3, and in a browser 53.1, 53.9; the "Eyes:" of 0.9, 4.6, 8.1,
   8.6, 19.10, 21.9, 22.2, 22.8, 24.2, 25.4, 28.2, 28.11, 31.3, 37.8, 37.9, 38.12, 41.6, 41.8, 44.5, 55.3.
3. **M2 sitting 3: with the client data patches and the extensions turned on** (only when they are installed; decision 10): C items
   51.14, 61.2 to 61.4, 59.5, 62.1 to 62.3, 63.1, 63.4 to 63.6 (pets: not a 1.0.0 gate); the "Eyes:" of 58.1, 60.1, 60.9, 63.10.

Decision 9 lists the three not walked, and 0.12 (not built), as known or can't test.

## 7. Build

### 7.1 Parts

Each part is one builder session as the ranking counts them, reviewed before the next; `cargo fmt --all`, clippy with `-D warnings` and
the crate's tests at the end of each, the workspace tests at the end of the piece. One cargo command at a time on the box.

0. **A7.0, the real game server as a library** (1 session).
   - **The inputs.** `Config::load` returns `(Config, Vec<Resolved>, RuleSources, ScriptSources)` and `main.rs` uses all four:
     `ctx.set_settings(&settings)`, `rules::resolve(&config, &rule_sources)`, `script::sources::resolve_options(&script_sources)` and
     `script::load_at_start(&ctx, &script_sources)`. `config::resolve` alone gives only the first two and drops the database layers, so
     the library takes all four. `Config::read` (`crates/game-server/src/config.rs`) is split: a new public
     `Config::load_from(startup: &Startup, file: Option<FileLayer>, migrate: bool)` does everything `read` does after
     `Startup::from_env()` and `read_config_file` (the connection, the migrations when asked, the extensions' and the editor's settings,
     the rule layers, the script sources, the resolve, the rules' setting layers), and `read(migrate)` becomes `Startup::from_env()`,
     `read_config_file(startup.config.as_deref())` and `load_from`. `load` and `inspect` do what they did.
   - **The start.** The start sequence of `crates/game-server/src/main.rs` (about 160 lines, 70 to 230, from the "setting not at its
     default" lines and `rules::resolve` after `Config::load` to the account notifications: the rules, the scripts' options, the
     extensions for other server versions, `load_world`, obelisks, bosses, monster AI and Lua, quests, kill status, products, the
     game log to the database, the scripts, `load_mob_id`, `load_closed_quests`, questions, `load_market`, the guilds, friends and saves, the eight supervised
     tasks and the stats line) and its private `account_notifications` move into a public function of `game_server::server` (a new
     `crates/game-server/src/server/start.rs`, declared in `crates/game-server/src/server.rs`) that takes the four values of
     `load_from`, a pool and a bound listener and returns a handle (the context, the listener's address, the tasks, a stop). `main.rs`
     keeps `Config::load`, builds the pool as now, binds the listener and calls it, then waits as now for `serve`, the signal or the
     console's countdown. The bind moves before the world load (a connection during the load waits in the backlog instead of being
     refused); the "game server listening" line stays where it was, logged by the function with the listener's address, so the
     start-up log lines are the same, in the same order. Nothing else in the game server's behaviour changes.
   - **The stop.** The handle's stop ends `serve` (no longer accepting, as `main.rs`'s `select!` does by leaving it) and runs
     `main.rs`'s shutdown path as it is, moved into the library and called by both: `shut_down`, `flush_saves`,
     `script::flush_script_values`, `flush_writers`, `save_mob_id`, `game_log.flush`, each with `SHUTDOWN_GRACE` and its
     warning. It then ends the supervised tasks and the account notifications: `supervise` returns the outer task's `JoinHandle`,
     and aborting that leaves the inner task it spawned for each run going, so A7.0 makes the abort reach the inner task too (a guard
     that aborts it when the outer task ends, or a stop signal the loop checks). It also ends the unsupervised writer tasks the start
     spawns, each of which holds an `Arc<Context>` that owns its own queue's sender and so waits forever once idle: the guild writer
     (`start_guilds`, `crates/game-server/src/server/tasks.rs`), the friends' writer (`start_friends`), the saves queue (`start_saves`),
     the game log's `write_loop` (`GameLog::spawn`, `crates/game-server/src/game_log.rs`) and the scripts' tasks. After their flush the
     stop closes each queue (drops or closes the sender it holds, so the loop's `recv` ends) or aborts the task, and keeps their handles
     to wait for. Only then does "no task of a stopped start runs on" hold (the monster id saver of the first start would otherwise write
     the same server's counter beside the second's, and the first context would never be freed). It never calls
     `std::process::exit(RESTART_STATUS)`: `main.rs` keeps that, after the stop, when `ctx.restart` is set.
   - The harness calls the same function with `Config::load_from` on the scratch URL and file (section 3.3).
1. **A7.1, the harness and S1** (3.5 sessions, split as the builder needs): section 3, the capabilities of S1, the results file, the
   merge into the page (section 5), the parser and "Every section" fixes (5.3).
2. **A7.2, S2.** 3. **A7.3, S3.** 4. **A7.4, S4.** Then the ranking's order, as far as decision 2 says.

### 7.2 Files

| file | what |
|---|---|
| `crates/game-server/src/server/start.rs`, `crates/game-server/src/server.rs`, `crates/game-server/src/main.rs`, `crates/game-server/src/config.rs` (`load_from`), `crates/game-server/src/supervise.rs` (the abort that reaches the inner task) | A7.0 |
| `crates/game-server/src/server/start.rs` (`test_database_url`) | the one reader of `TEST_DATABASE_URL` with the refusals of section 3.2, for the harness and for A7.0's tests |
| `crates/game-server/tests/library_start.rs` | A7.0's tests, on `test_database_url` only (never `TestDb::create` of `tests/postgres.rs`, which falls back to `DATABASE_URL`); every listener they bind is 127.0.0.1:0 |
| `crates/bot/src/main.rs` | `scenario list` and `scenario run` |
| `crates/bot/src/scenario/mod.rs` | extend it (today it declares `pvp_battle`): the registry of each scenario's name, items, run time, `--long` parts |
| `crates/bot/src/scenario/harness.rs` | the guards, the scratch schema, the world check, the servers through A7.0, the dial, the restart, the log layer |
| `crates/bot/src/scenario/children.rs` | the child tools' environment (section 3.5) |
| `crates/bot/src/scenario/fixture.rs` | the `Fixture` builder (section 3.6) |
| `crates/bot/src/scenario/checks.rs` | a check, its items, quotes and parts, the results file (section 5.1) |
| `crates/bot/src/scenario/smoke_solo.rs`, `smoke_pair.rs`, `party.rs`, `duel.rs`, ... | one file per scenario |
| `crates/bot/src/world.rs` and new `crates/bot/src/me.rs`, `mobs.rs`, `ground.rs`, `npc.rs`, `walk.rs` | the capabilities of section 2 (the world keeps routing packets; each part keeps its own state) |
| `crates/bot/src/login.rs` | the status byte as a value, a login without the select; `GAME_PORT` kept for `probe` and `swarm` only |
| `crates/bot/tests/scenarios.rs` | each built scenario as a test on `TEST_DATABASE_URL` (skipped without it, never falling back), one at a time |
| `tools/checklist_server.py`, `tools/checklist_page.py`, `tools/checklist_page.html` | section 5.2 and 5.3 |
| `tools/test_checklist_bot.py` | the merge's tests (`python3 -m unittest tools/test_checklist_bot.py`), on a temporary results file, never `logs/live-test-results.json` |
| `docs/testing/README.md`, `docs/testing/live-test-solo.md` | how to run the scenarios (the build step of section 3.5 first); the sort's rows marked with the scenario that now checks them; the "Every section" lines for 59 to 66 and sitting 13 |
| `docs/plans/test-bots.md` | section 14's "bot-only scenarios" pointed here |

### 7.3 Tests by name

- A7.0 (`crates/game-server/tests/library_start.rs`, through `test_database_url` only, so skipped without `TEST_DATABASE_URL` and refused
  on the live server: with the fallback of `TestDb::create`, the kick test would `pg_notify('account_login', ...)` on `newshaiya` and
  the live server's listener would kick the live player of that user id, and a console notification would reach it the same way). The
  port guard of section 3.3 is the bot harness's, so these tests keep to it by hand: every listener they bind is `127.0.0.1:0`, never
  `config.bind` from a default and never 30800, 30810, 30880 or 30890, and each `Startup` they make has a scratch `config`:
  `the_library_start_loads_what_main_loads_and_runs_its_tasks`, `load_from_reads_the_database_layers_as_load_does` (an extension's
  setting, an editor value, an extension rule, a file rule and a script source given in the scratch schema all reach the four values),
  `the_library_start_kicks_an_account_logged_in_again_through_its_notifications`,
  `reload_reads_the_scratch_file_never_config_game_toml` (a start with `Startup.config` a scratch file: `Config.config_path` names it,
  and a rule written into it afterwards is in force after the console's `reload`),
  `the_stop_ends_every_task_and_a_second_start_runs_alone` (no line or write of the first start's tasks after its stop),
  `test_database_url_refuses_what_section_3_2_refuses` (each refusal of section 3.2 on its own: unset; `?port=5433`, `?host=`,
  `?hostaddr=` and `?dbname=` on an allowed URL; `PGHOST`, `PGHOSTADDR` or `PGPORT` set; a socket or no host; a 172.17.0.2:5432 host;
  127.0.0.1:5433 with another database name and no `DATABASE_URL` found; the same server as `DATABASE_URL` with another name and
  `localhost` against `127.0.0.1`; `newshaiya`; a server whose `pg_database` lists `newshaiya`, refused before any `CREATE SCHEMA`; and
  127.0.0.1:5434 accepted).
- `crates/bot` unit tests: `the_burst_gives_money_experience_bags_and_the_warehouse`, `purchases_pick_ups_and_moves_change_the_bags_and_the_money`,
  `monsters_enter_move_die_and_leave_the_view`, `ground_items_enter_and_leave_with_their_owner`, `a_path_goes_round_blocked_cells`,
  `the_login_status_is_a_value`.
- Harness: `the_harness_refuses_database_url_newshaiya_and_the_game_ports` (`bot scenario run` refuses each URL of
  `test_database_url_refuses_what_section_3_2_refuses` with exit code 2 before any connection but the `pg_database` check, and accepts
  127.0.0.1:5434 beside a `DATABASE_URL` of 127.0.0.1:5433; a bind of 30800, 30810, 30880 or 30890, and a dial to any of them whatever
  the select answer says), `the_login_server_is_built_from_a_literal_on_127_0_0_1_0`, `the_scenario_process_has_no_dotenv_values`,
  `the_dial_always_uses_the_listeners_port_also_after_a_restart`,
  `every_scenario_has_a_scratch_file_with_scripts_off_and_its_settings_in_the_file_layer` (and a setting the editor layer overrides is
  refused), `child_tools_get_a_clean_environment_and_no_dotenv`, `a_stale_or_missing_child_binary_and_serve_are_refused`,
  `a_scratch_schema_is_made_migrated_and_dropped`,
  `the_scratch_accounts_start_at_a_random_offset`, `a_run_refuses_a_test_database_without_the_world`, `the_log_layer_sees_both_servers_errors`.
- Checks: `every_declared_item_is_in_the_checklist_with_its_quote` (reads `docs/testing/live-test-checklist.md` and counts items as the
  page does), `the_results_file_names_every_declared_item_once`.
- Scenarios (`crates/bot/tests/scenarios.rs`): `smoke_solo_logs_in_moves_fights_loots_shops_stores_and_relogs`,
  `smoke_pair_trades_and_logs_one_account_in_twice`, `party_and_friends_share_kills_buffs_and_part`,
  `a_duel_is_asked_staked_fought_and_ended`; one per later scenario, `--long` parts left out.
- Python (`tools/test_checklist_bot.py`, temporary results files): `test_merge_writes_only_the_bot_key`,
  `test_a_bot_record_keeps_a_ticked_item_passed`, `test_a_moved_item_is_refused_by_its_quote`, `test_put_keeps_the_bot_record`,
  `test_report_lists_bot_lines_conflicts_and_orphaned_bot_records`, `test_a_temporary_results_file_opens_no_connection`,
  `test_the_server_refuses_a_bot_post_for_another_file`, `test_numbered_items_get_ids`,
  `test_every_section_and_sitting_13_leave_no_problem`.

### 7.4 Risks

| risk | effect | answer |
|---|---|---|
| a scenario reaching the game the maintainer plays | the live game changed | the database guards (3.2: host and port as sqlx parses them, no overriding query parameter or `PG*` variable, no bridge address, the allow-list, the same server as `DATABASE_URL` refused whatever the database, and the `pg_database` backstop), the dial and the refused ports (3.3), the child tools' environment and no `serve` (3.5), each tested; `DATABASE_URL` never read but to compare; A7.0's tests through the same guard |
| a test or a scenario reading `config/game.toml` | the live file's settings and rules in a test server | `Startup.config` always a scratch file, so `reload` reads it (3.3) |
| a child tool reading the repository's `.env` | the data editor overwrites the live game's export (`EDITOR_EXPORT_FILE`), `game-server config` reads `config/game.toml` | cleared environment, a temporary working directory, the test build's binaries (3.5) |
| the bot dialling 30810 after the login server's answer | a scenario plays on the live game server | the harness owns the dial and refuses the four live ports, 30800, 30810, 30880 and 30890 (3.3) |
| a merge into the live results file | bot records written into `logs/live-test-results.json` by a builder's run or a test | the merge contacts a page server only for the default file, the server refuses another path, the tests patch `socket` (5.2) |
| the shared `content`, `world`, `defs`, `edits` and the data editor's other schemas | a run changes the test database for every other run and test | read only outside S11; S11's writing items wait for decision 13 |
| the scripts' stored values | every player kill and death writes `content.script_values` (shared, its `characters` reference not the scratch schema's), and the errors fail the log items | `scripts = false` in every scenario's file; the script items (60.6, 60.8, 60.9) wait for decision 13 |
| a stale debug build of a child tool | a pass or a failure of old code | the build step named first; a child older than its sources refused (3.5) |
| the test database's import older than the live one | a real-data item passes on data the live game no longer has | the world check's counts; decision 7 |
| two runs or tests at once | the database-wide `account_login` NOTIFY kicks another run's user of the same id | random account offsets, scenario tests one at a time |
| chance (drops, links, enchants, lapis procs, scripted monsters' marks, sequence ids) | a flaky failure | a bounded number of tries named in the check, the count in the evidence; a failure says "not seen in N" rather than "broken" |
| the walk running into blocked cells or NPCs | refused steps that look like a move-check failure | the server's own A* over the map's cells (`walk`); a refused step is evidence, recorded with its position |
| the tracing subscriber per process | in `cargo test` the scenarios share one subscriber, so the log check cannot tell tests apart | the log items are checked by `bot scenario run` (one process a run); the cargo tests check packets and rows |
| A7.0 changing the game server's start | a regression in the live server | a move, not a rewrite: `main.rs` calls the function; the start-up log lines compared before and after; the workspace tests |
| long waits | runs of an hour | `--long`; existing settings set for the run where they exist (decision 6); database rows plus a restart for time (auctions) |
| a bot doing what no client does (paths, timing) | a pass the real client would not get | the bot's packets are the client's (`docs/plans/test-bots.md` section 4); the C items and the "Eyes:" parts stay with the maintainer |
| the box's memory (4 cores, 7.6 GB) | a run beside a build or the game | one cargo command at a time; a run is one process with two servers and up to three bots, far below the swarm's |

### 7.5 The reviewer's checklist

1. Host, port and database are compared as `PgConnectOptions::from_str` gives them (`get_host`, `get_port`, `get_socket`,
   `get_database`), never from the URL's text. `bot scenario run` and `test_database_url` refuse: `TEST_DATABASE_URL` unset; a `host`,
   `hostaddr`, `port` or `dbname` query parameter; `PGHOST`, `PGHOSTADDR` or `PGPORT` set; a socket or no host; a 172.16.0.0/12 host; a
   host and port off the allow-list (127.0.0.1:5434 unless `BOT_TEST_SERVERS` is set); the same server as `DATABASE_URL` whatever its
   database (with `localhost` and `127.0.0.1` taken as one host); `newshaiya`; and, on the first connection before `CREATE SCHEMA`, a
   server whose `pg_database` holds `newshaiya` (or `DATABASE_URL`'s database). The builder's first, read-only step confirmed that the
   test cluster on 5434 has no `newshaiya`. `DATABASE_URL` is read with `dotenv_iter` or `from_path_iter`, never `dotenv()`. The
   harness refuses a bind of, and a dial to, port 30800, 30810, 30880 or 30890; A7.0's tests bind only 127.0.0.1:0; the login server is a
   struct literal, never `from_env`; `bot scenario run` refuses to run from `target/release`; the tests show each, and show
   127.0.0.1:5434 accepted.
2. Nothing in the diff reads `DATABASE_URL` except to compare it; no code path falls back from `TEST_DATABASE_URL` to `DATABASE_URL`, and
   A7.0's tests reach the database only through `test_database_url` (no `TestDb::create` in them); no file under `config/` changes;
   `Config::load()` and `Config::inspect()` are not called by the harness, which uses `Config::load_from` with a scratch URL and a
   scratch file; every `Startup` the harness and the tests make has `config: Some(..)`; scenario code never uses `GAME_PORT`.
3. Every child tool is started through `children.rs` with a cleared environment, a temporary working directory and a binary from the
   test build's profile directory, refused when missing or older than its sources; `serve` is refused; the build step is named in
   `docs/testing/README.md`; no `target/release` path and no `cargo build --release` anywhere in the diff.
4. No scenario built writes `content`, `world`, `defs`, `edits` or another schema of the data editor's `Schemas` unless decision 13 has
   been taken and its answer built; every scenario's scratch file has `scripts = false` and its settings resolve to the file layer.
5. A7.0 moves code without changing it: `main.rs`'s start-up log lines are the same; the library takes the four values of
   `Config::load_from`, a pool and a listener; `account_notifications` is reached from the library; the stop runs main's shutdown path,
   ends the inner tasks of `supervise` too, and never calls `process::exit`, which stays in `main.rs`.
6. Each built scenario's checks name the items the sort gives it (and the server halves of section 4.5), with quotes that
   `every_declared_item_is_in_the_checklist_with_its_quote` finds; no check passes on a log line where a packet or a row is the evidence.
7. The results file has no URL with a password; the merge writes only the `bot` key; a ticked item with a bot record still shows
   Passed; a tick on the page keeps the `bot` record; `--report` shows bot lines, conflicts and orphaned bot records; the Python tests use
   temporary files; `logs/live-test-results.json` is not in the diff and was not merged into (the first merge is the maintainer's, after
   decisions 3 and 4); the merge opens a connection only when its `--results` is the default file, the POST names its target and the
   server refuses another path, and `test_a_temporary_results_file_opens_no_connection` and
   `test_the_server_refuses_a_bot_post_for_another_file` show both.
8. "Bot-checked" is never shown or counted as "Passed".
9. The page shows the 20 numbered items of sections 61 to 63 with ids, and `parse` reports no problem with the new "Every section" lines
   and sitting 13; no existing item's id changed (compare the ids before and after for sections 0 to 60 and 64 to 66).
10. The scratch schema is dropped after a run and after a failed one (unless `--keep-schema`).
11. fmt and clippy clean, the workspace tests pass, `python3 tools/check_links.py` and `python3 -m unittest tools/test_checklist_bot.py`
    pass; commits staged by name, no trailer.

## 8. The maintainer's decisions

Each is marked; the recommendation follows it. Until a decision is taken the piece goes on with the recommendation's smaller side or
stops where the decision blocks it (`docs/plans/1.0.0.md` section 2).

1. **MAINTAINER DECISION: the "Eyes:" parts at M2.** `docs/plans/1.0.0.md` section 8 (decision 8) already says what needs eyes is listed
   for live testing. Recommendation: as that says, the 47 "Eyes:" parts are listed in the M2 sittings (section 6) and seen in passing,
   unless you say otherwise; a bot-checked B item, like a T item, otherwise counts as "not known failing" at G4. A bot failure is a known
   failing item until fixed or listed.
2. **MAINTAINER DECISION: how much of A7 1.0.0 waits for.** Recommendation: A7.0 and S1 to S4 (the plan's ten, 65 items), then S5 and S6
   (cheap, 56 items); stop there and report. S7 to S17 are 1.x pieces in the ranking's order; their items are "listed" for G4, not
   failing, and the C items whose server half they hold are walked with it unproven (section 6).
3. **MAINTAINER DECISION: the shape of a bot result in the page's file.** Recommendation: the `bot` record beside the person's result,
   written alone (section 5.2). The other way, a status value `bot` of its own, is simpler on the page but puts a bot's word where a
   person's goes.
4. **MAINTAINER DECISION: may a bot result replace a person's?** Recommendation: never; both are kept and a disagreement is listed in
   `--report`'s conflicts.
5. **MAINTAINER DECISION: bots against the game you play.** Recommendation: scenarios and their results only against the test server they
   start; a `bot partner` (`docs/plans/test-bots.md` section 14) that is the second player in M2 against the live server is a separate
   small piece, built only if you want bots in the sitting, and records nothing.
6. **MAINTAINER DECISION: timers in the test server.** Recommendation: no setting made for the tests; the existing ones set for the run
   where they exist (`ranking_times`, `ranking_update_delay_secs`, `card_win_chances`, `guild_party_size`), rows plus a restart for time
   where the item is about an end pass (auctions), real waits behind `--long` for the rest.
7. **MAINTAINER DECISION: the test database's world and definitions.** Recommendation: the scenarios use the test database's `world` and
   `defs` as imported, refuse when the counts differ from the known import, and an agent never writes them; refreshing them from your
   import (with `tools/world/import.py` and `tools/defs/` pointed at the test database) is yours, or an agent's with your word.
8. **MAINTAINER DECISION: do the zone's unit tests make an item covered?** Recommendation: no (as sorted): they skip the socket, the
   dispatch and the real data; the bot's run is cheap once the capability is there. Saying yes would move most of the 52 B rows that
   name a unit test to T.
9. **MAINTAINER DECISION: the known and can't-test items for G4.** Recommendation: list as known issues 37.1 and 37.2 (this client draws a
   shape-13 player; a client limit unless fixes.dll changes it), and as can't test 0.12 (not built, 1.x), 12.1 (a modified client),
   38.11 (Korean input; the server side is tested); 3.4 stays ticked.
10. **MAINTAINER DECISION: the items that need client data patches.** Recommendation: 63 (pets) outside the 1.0.0 gate, as decided for
    the pets; 51.14 and 61.2 to 61.4 walked only if patches 109 and 110 are installed for M2, else listed with the extensions' releases.
11. **MAINTAINER DECISION: where the drills run.** Recommendation: in A5's container, as part of A5 or A10 (55.9, 56.16, 57.4, 57.5 and
    57.3's `create_account` step); never on the dev box, where `tools/game-server.sh` and the data editor serve the game.
12. **MAINTAINER DECISION: the M2 sittings.** Recommendation: M2 sittings 1 to 3 of section 6, the first with one client and no setup but
    the characters, the second with TestVail as staff and fixes.dll, the third only with the patches.
13. **MAINTAINER DECISION: S11, the scripts and the shared schemas.** S11's items 53.2 to 53.8, 58.2, 58.4 and 60.8 change `content`,
    `world` or `edits`, and 60.6, 60.8 and 60.9 need the scripts running, whose stored values the game server writes into
    `content.script_values` and `content.script_globals`; a scratch schema separates none of it (section 3.2). Either (a) those items run
    on a **scratch database** made on the test cluster for the run (`CREATE DATABASE`, needing that right on the test cluster): the
    migrations run there, so that `content.script_values` refers to that database's own `characters`, and the data of every schema the
    data editor's `Schemas` names (`defs`, `world`, `edits`, `content`, `original_defs`, `original_world`, `client` and each `ext_<name>`,
    with their definitions where the migrations do not make them) is copied in from the test database; it is dropped at the end; or
    (b) they run **alone under an advisory lock** on the test database (no other scenario or test at the same time) and undo or restore
    everything they changed (the change sets undone, the extensions' flags and rows put back, the script values and globals deleted),
    with a check at the end that those schemas equal a snapshot taken at the start; (b) leaves the `characters` reference of
    `content.script_values` tied to another schema's table, so its script items could still fail on it. Recommendation: (a): it cannot
    leave the shared database changed when a run fails half way, and the scripts' writes meet their own `characters`, at the cost of a
    copy (a few minutes) per run. Until decided, S11 builds only its items that need neither, and every scenario runs with
    `scripts = false`.
