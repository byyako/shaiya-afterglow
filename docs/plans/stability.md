# The stability freeze (1.0.0 piece A1): the inventory and the spec

**Status: spec, 2026-11-16; waits for the maintainer's decisions (section 9, item M6 of `docs/plans/1.0.0.md`).** Gate G6 of the 1.0.0
plan. The maintainer agreed (plan section 8, decision 4) that from 1.0.0 three things stop breaking: the **setting names and defaults**, the
**released database migrations**, and the **extension API**. Not frozen: game-behaviour fixes, packet internals, log text. A renamed
setting keeps its old name, with a warning, for a deprecation period.

This page lists what exists today, read from the code (where the docs disagree, the code is right and the doc is listed in section 6),
proposes what is frozen as it is, what is cleaned up once before the freeze, and what stays free; then it specifies the freeze checks
(piece A2) and the upgrade drill (piece A3). Every choice that is the maintainer's is marked **MAINTAINER DECISION** with a recommendation
and collected in section 9. Line numbers are of `main` at `9a527bb`. The tables and what each migration does are listed here; the
per-table column list is deferred to A2's schema snapshot (`tests/stability/schema.txt`, section 7.1), generated from a migrated database
rather than typed.

## 1. What "frozen" means (the contract proposed)

| part | frozen from 1.0.0 means | may still happen in 1.x |
|---|---|---|
| a setting (file key or environment variable) | the name is accepted for all of 1.x; its default stays; a value valid in 1.0 stays valid (a range may widen, never narrow); its kind (flag, number, text) stays | new settings (default: the original's behaviour); a rename with the old name still read and a warning (section 1.1); a default corrected to the original's documented value, as a game-behaviour fix with a changelog line (D1) |
| `game-server config` | the subcommands `config`, `config --example`, `rules`, `rules --check [file]`; each output line is `name = value` valid TOML followed by `# <layer>` | the column widths, the comment's wording after the layer, new lines for new settings |
| a released migration | its file byte for byte (sqlx stores a checksum of each applied file and refuses to start on a mismatch, so a comment edit already breaks every database) | new migrations, numbered after the last |
| the schema the migrations build (`public`, `content`, `edits`) | additive only: no table or column of a released migration is dropped, renamed or narrowed (D9) | new tables, new columns with a default or nullable, new indexes, widened checks |
| the extension API | `extension.toml` format 1, `rows.toml`, the rule types, points and keys, the item effects and skill abilities with their parameters and defaults, Lua API 1 (`game.*`, the player handle, the events and points, the sandbox's libraries) | additions (a new effect, rule type, key, function, optional argument); a breaking change only as format 2 or API 2, with the old one still served |
| operator commands | the commands of section 4.9 (names and arguments; D15) | new commands and options; the output text |
| save formats in the database | every row a 1.0 server wrote stays readable by 1.x (section 4.8; D21) | new fields, new formats beside the old |
| not frozen | game behaviour (fixes, the original's behaviour recreated), packets and the protocol's internals, log lines and the `stats` line's fields, player-visible default texts, sandbox limits upward (D13), the data editor's HTTP API, and the project's own development aids: the test variables, the `bot` (its command line and its use of `SHAIYA_PASSWORD`), and the tools of `tools/` that section 4.9 does not list (the importers, `sdata/`, `balance/`, the checklist server and the other developer tools, with their variables) | anything, with a changelog line where an operator would notice |

### 1.1 Renames and the deprecation period

A rename after 1.0 (and the cleanups of section 5, done once before) keeps the old name working everywhere a name is read, with a warning
that names the place and the new name:

- the config file (`config/game.toml line 4: "log" is now "game_log"; the old name works until 2.0`), with both names in one file an
  error;
- an extension's `[settings]` (`content.ext_settings`) and the data editor's overrides (`content.setting_values`, `edits.fields`): read and
  resolved to the new name with the warning naming the layer; the data editor refuses to *write* an old name (`"log" was renamed to
  "game_log"`) but keeps showing, undoing and exporting the rows it has;
- a stray `GAME_<OLD>` environment variable: the start-up message prints the line with the new name;
- a renamed environment variable of the login server, the data editor or the tools: the old one read when the new one is not set, with a
  warning on standard error.

**The mechanism (one list in the code).** `config::RENAMED`, a `pub const` of `(old, new, since)` next to `SETTINGS`
(`("stats_every", "stats_secs", "0.4.0")`); `renamed.txt` (7.1) is written from it, and nothing else holds the old names.
`config::setting(name)` (`config.rs:390`) stays the lookup of current names only; a new `config::lookup(name)` returns the setting and,
for an old name, its `RENAMED` row. Each reader of a name, as the code is today:

- the file: `read_file` refuses an unknown name with `setting(name)` (`config.rs:691`); it uses `lookup`, and an old name gives a warning
  with the file and line; both names in one file stay an error;
- the extensions' `[settings]` and the editor's `content.setting_values`: `resolve` finds the slot by name (`config.rs:707-709`); it maps
  an old name through `lookup` first and adds a warning naming the layer (`extension kill-boost`, `data editor (change set 12)`);
- the stray `GAME_` check (`Startup::from_vars`, `config.rs:550-570`) calls `setting()` on the name after `GAME_` (line 558); it uses
  `lookup`, so `GAME_STATS_EVERY=10` prints the line `stats_secs = "10"` padded to 40 columns (`{line:<40}`, line 561), then `# was
  GAME_STATS_EVERY`;
- how the warnings leave: `config.rs` has no warnings today, and `Config::load` and `Config::inspect` (lines 797, 803) return a
  `Vec<String>` of them with what they return now. The server's start logs each with `tracing::warn!`; `game-server config` prints each
  to standard error as `warning: …`, beside the options' warnings it already prints (`main.rs:40-42`);
- the data editor: `settings::key` (`data-editor/src/settings.rs:38-51`) calls `game_server::config::setting`, through
  `Target::key_text` (`registry.rs:606-614`), from the two paths that put a line in the draft (`store.rs:645`, `draft_add`;
  `api.rs:497`, `draft_put`). That is where the write is refused: `key` keeps `setting` and, for an old name, answers `"stats_every" was
  renamed to "stats_secs"`. Rows already in `edits.fields` keep their key; whatever reads them (show, history, undo, export, apply) must
  not pass them through the strict check, and where one does, A2 makes it use `lookup`.

A renamed environment variable gets the same kind of row in the C9 table of its binary (section 5), read the same way.

**MAINTAINER DECISION D2 (the deprecation period).** Recommendation: an old name works, with the warning, **for all of 1.x** and is removed
no earlier than 2.0. A shorter period ("two minor releases") would make the removal itself a breaking change inside 1.x, which the freeze
is meant to rule out.

## 2. Settings

### 2.1 The game server's file settings (44)

The registry is `config::SETTINGS` (`crates/game-server/src/config.rs:156-387`); any other key is refused (`read_file`, line 631; the
refusal at line 691), every
value goes through the setting's parser (`check_setting`, line 414), and `Config::from_values` (lines 739-792) turns them into the fields
the server uses. All 44 are used outside `config.rs` (column "used at"); none is dead. All 44 are in the table of
`docs/server/settings.md` with the same default. Since v0.3.0 (the first release with the file) one was added, `stats_every`; nothing was
renamed or removed.

| setting | default | registry | used at | first released |
|---|---|---|---|---|
| `check_ip` | `true` | 158 | `server.rs:880` | 0.3.0 |
| `heartbeat_secs` | `5` | 164 | `server/tasks.rs:215` | 0.3.0 |
| `handshake_secs` | `30` | 166 | `server.rs:771` | 0.3.0 |
| `idle_secs` | `600` | 173 | `server.rs:952` | 0.3.0 |
| `max_per_ip` | `8` | 179 | `server.rs:241` | 0.3.0 |
| `connects_per_minute` | `30` | 181 | `server.rs:241` | 0.3.0 |
| `write_timeout_secs` | `20` | 188 | `server.rs:416` | 0.3.0 |
| `outbox_limit` | `4194304` | 195 | `server.rs:1327` | 0.3.0 |
| `stats_every` | `0` | 202 | `main.rs:223` | **not yet (0.4.0)** |
| `chat_per_sec` | `3` | 209 | `server.rs:1417` | 0.3.0 |
| `chat_burst` | `5` | 215 | `server.rs:1417` | 0.3.0 |
| `packets_per_sec` | `100` | 217 | `server.rs:787` | 0.3.0 |
| `db_pool` | `24` | 223 | `main.rs:78` | 0.3.0 |
| `db_acquire_secs` | `10` | 224 | `main.rs:78` | 0.3.0 |
| `delete_delay_secs` | `7200` | 226 | `main.rs:170` | 0.3.0 |
| `logout_secs` | `10` | 233 | `server.rs:2363` | 0.3.0 |
| `linger_secs` | `10` | 240 | `server.rs:1467` | 0.3.0 |
| `kick_notice_secs` | `3` | 247 | `server.rs:518` | 0.3.0 |
| `move_check` | `true` | 253 | `server.rs:1800` | 0.3.0 |
| `smooth_chase` | `true` | 255 | `zone.rs:3355` | 0.3.0 |
| `log` | `true` | 261 | `main.rs:174` (field `game_log`) | 0.3.0 |
| `chat_log` | `true` | 263 | `game_log.rs:339` (field `game_chat_log`) | 0.3.0 |
| `log_days` | `0` | 270 | `game_log.rs:341` (field `game_log_days`) | 0.3.0 |
| `item_mall` | `true` | 276 | `main.rs:169` | 0.3.0 |
| `town_secs` | `10` | 278 | `server.rs:2901` | 0.3.0 |
| `handshake_wait_secs` | `15` | 285 | `server.rs:887` | 0.3.0 |
| `trade_chat_min_level` | `10` | 292 | `rules/resolve.rs:127` (rule `setting.trade_chat_min_level`) | 0.3.0 |
| `trade_chat_cooldown_secs` | `5` | 298 | `server.rs:2615` | 0.3.0 |
| `cross_faction_trade_maps` | empty | 300 | `rules/resolve.rs:118` (rule `setting.cross_faction_trade_maps`) | 0.3.0 |
| `market_maps` | empty | 307 | `rules/resolve.rs:121` (rule `setting.market_maps`, a `deny personal_shop`) | 0.3.0 |
| `guild_party_size` | `7` | 314 | `server.rs:2110` | 0.3.0 |
| `kill_count` | `true` | 320 | `server.rs:248` | 0.3.0 |
| `ranking_times` | empty | 322 | `main.rs:118` | 0.3.0 |
| `ranking_update_delay_secs` | `1800` | 329 | `server/tasks.rs:129` | 0.3.0 |
| `exp_rate` | `1` | 336 | `switches.rs:34` | 0.3.0 |
| `kill_rate` | `1` | 343 | `switches.rs:42` | 0.3.0 |
| `kill_boost_skills` | empty | 350 | `main.rs:110` | 0.3.0 |
| `mini_game` | `true` | 357 | `main.rs:117` | 0.3.0 |
| `slot_payout_percent` | `100` | 364 | `server/mini_game.rs:15` | 0.3.0 |
| `card_win_chances` | `400,200,100,50,10` | 371 | `server/mini_game.rs:15` | 0.3.0 |
| `console_level` | `1` | 377 | `server/script.rs:95` | 0.3.0 |
| `max_connections` | `5000` | 378 | `server.rs:240` | 0.3.0 |
| `scripts` | `true` | 379 | `main.rs:190` | 0.3.0 |
| `script_memory_mb` | `16` | 381 | `server/script.rs:213` | 0.3.0 |

(Most of these names were `GAME_<NAME>` environment variables in 0.1.0 and 0.2.0; `scripts` and `script_memory_mb` first appear in 0.3.0.
0.3.0 moved them to the file and refuses the old variables with the lines to paste, `config.rs:550-570`.)

The settings' neighbours, frozen with them: the four layers and their order (`config.rs:701-735`; built-in, enabled extensions'
`[settings]`, the file, the data editor's `setting` target); the `[rules.<name>]` and `[ext.<extension>]` tables of the file
(`config.rs:642-688`); the flag spelling (`1`, `true`, `yes`, `on`, any case; `config.rs:1141`); a list written as an array or a
comma-separated string (`config.rs:581-598`); a `setting.` rule name reserved (`rules/mod.rs:63`); settings at the next start, rules and
script options at `reload`.

### 2.2 The environment variables

Read with `std::env::var` in the crates (searched in `crates/*/src` and `crates/*/tests`) and in the tools, `compose.yaml` and the run
scripts:

| variable | default | read at | documented in `settings.md` |
|---|---|---|---|
| `DATABASE_URL` | none (required) | `game-server/src/config.rs:573`; `login-server/src/config.rs:35`; `bin/create_account.rs:31`, `bin/servers.rs:32`, `bin/mall.rs:25`, `bin/console.rs:36`; `data-editor/src/lib.rs:24`; `bot/src/main.rs:20`; `tools/dbconn.py:53`, `tools/dbconn.sh` | yes |
| `GAME_BIND` | `0.0.0.0:30810` | `game-server/src/config.rs:572` | yes |
| `GAME_SERVER_ID` | `1` | `config.rs:574` | yes |
| `GAME_CONFIG` | unset (`config/game.toml`) | `config.rs:575`, `game-server/src/main.rs:52` (`rules --check`), `tools/game-server.sh:29` | yes |
| any other `GAME_…` | — | refused at start, `config.rs:550-570` | yes |
| `RUST_LOG` | `info` (run scripts: `info,<crate>=debug`) | every binary's `tracing_subscriber`; `tools/*-server.sh`, `tools/data-editor.sh` | yes |
| `LOGIN_BIND` | `0.0.0.0:30800` | `login-server/src/config.rs:34` | yes |
| `LOGIN_HEARTBEAT_SECS` | `15` | `:36` | yes |
| `LOGIN_KEY_TIMEOUT_SECS` | `30` | `:37` | yes |
| `LOGIN_IDLE_SECS` | `600` | `:38` | yes |
| `LOGIN_CHECK_VERSION` | `false` | `:39` | yes |
| `LOGIN_MAX_PER_IP` | `20` | `:41` | yes |
| `LOGIN_CONNECTS_PER_MINUTE` | `30` | `:42` | yes |
| `LOGIN_FAILURE_LIMIT` | `20` | `:43` | yes |
| `LOGIN_FAILURE_WINDOW_SECS` | `600` | `:44` | yes |
| `LOGIN_LOCKOUT_SECS` | `600` | `:45` | yes |
| `LOGIN_PAIR_FAILURES` | `5` | `:46` | yes |
| `LOGIN_PAIR_WINDOW_SECS` | `900` | `:47` | yes |
| `LOGIN_PAIR_LOCKOUT_SECS` | `900` | `:48` | yes |
| `LOGIN_ACCOUNT_FAILURES` | `30` | `:49` | yes |
| `LOGIN_ACCOUNT_WINDOW_SECS` | `3600` | `:50` | yes |
| `LOGIN_TRACKED_ACCOUNTS` | `100000` | `:51` | yes |
| `LOGIN_KEY_POOL` | `8` | `:53` | yes |
| `LOGIN_MAX_CONNECTIONS` | `5000` | `:54` | yes |
| `EDITOR_BIND` | `127.0.0.1:30890` | `data-editor/src/main.rs:206`, `serve.rs:31`, `tools/data-editor.sh:22` | yes |
| `EDITOR_EXPORT_FILE` | unset | `data-editor/src/main.rs:95`, `:207` | yes |
| `EDITOR_HOSTS` | unset | `data-editor/src/main.rs:208` | yes |
| `SHAIYA_PASSWORD` | unset (reads standard input) | `login-server/src/bin/create_account.rs:21`; `bot/src/main.rs:26`, `:63` (every bot account's password, required) | yes for `create_account`; the bot's use only in `docs/plans/test-bots.md` |
| `NEWSHAIYA_PASSWORD` | old name of the above, read silently | `create_account.rs:21` | yes ("still read") |
| `SHAIYA_PSQL` | `auto` | `tools/dbconn.py:83`, `tools/dbconn.sh` | yes |
| `NEWSHAIYA_PSQL` | old name of the above, read silently | `tools/dbconn.py:83`, `tools/dbconn.sh` | yes ("still read") |
| `PG_PASSWORD` | none | `compose.yaml:18` | yes |
| `MSSQL_SA_PASSWORD` | none | `compose.yaml:32`, `tools/setup.sh:112`, `tools/restore_backups.sh:7` | **no** (only `.env.example`) |
| `PG_CONTAINER`, `MSSQL_CONTAINER` | `shaiya-afterglow-postgres`, `shaiya-afterglow-mssql` | `compose.yaml:12`, `:27`; `tools/dbconn.py:48-49` | yes |
| `PG_PORT`, `MSSQL_PORT` | `5433`, `14333` | `compose.yaml:20`, `:35` | yes |
| `PG_VOLUME`, `MSSQL_VOLUME` | `shaiya-afterglow-pgdata`, `shaiya-afterglow-mssql-data` | `compose.yaml:43`, `:45` | yes |
| `PSM_DATA_DIR` | `./PSM_Data` | `compose.yaml:37` | yes |
| `COMPOSE_PROJECT_NAME` | the folder's name | docker compose | yes |
| `TEST_DATABASE_URL` | unset | every PostgreSQL test first (`game-server/tests/postgres.rs:28`, `:2194`; `login-server/tests/postgres.rs:23`; `data-editor/tests/common/mod.rs:69`, `:229`; `data-editor/tests/ext.rs:776`), then `DATABASE_URL`; the bot's tests only it (`bot/tests/seed.rs:36`, `bot/tests/support/mod.rs:38`) | **no** (the "Tests" table names only `DATABASE_URL`; README and CONTRIBUTING have it) |
| `PROPTEST_CASES` | `5000` | `game-server/tests/fuzz_dispatch.rs:622`, `login-server/tests/fuzz_login.rs:225` | yes |
| `FUZZ_LOG`, `FUZZ_TRACE` | unset | `fuzz_dispatch.rs:486`, `:663` | yes |
| `SWARM_TEST_BOTS` | `20` | `bot/tests/swarm.rs:84` | **no** |
| `CHECKLIST_BIND`, `CHECKLIST_HOSTS`, `CHECKLIST_RESULTS`, `CLIENT_ORIGINALS`, `PARSEC_SEEDCONSTANTS`, `PS_GAME_EXE` | various | `tools/checklist_server.py:29`, `:164-165`; `tools/sdata/load_client.py:44-46`; `tools/server-patches/test_patch_ps_game.py:30` | no (developer tools; in `tools/README.md` and `docs/plans/release.md`) |

**Proposed frozen:** `DATABASE_URL`, `GAME_*` (the three and the refusal of the others), `RUST_LOG`, every `LOGIN_*`, every `EDITOR_*`,
`SHAIYA_PASSWORD` (for `create_account`), the setup's and `compose.yaml`'s variables (`PG_*`, `MSSQL_*`, `PSM_DATA_DIR`,
`SHAIYA_PSQL`). **Not frozen:** the test variables (`TEST_DATABASE_URL`, `PROPTEST_CASES`, `FUZZ_*`, `SWARM_TEST_BOTS`), the bot's use of
`SHAIYA_PASSWORD`, and the developer tools' variables: they serve the project's own work, not an operator's server.

The game server's start-up variables are not read with `env::var("…")`: `Startup::from_vars` takes the whole environment
(`std::env::vars_os`, `config.rs:543`) and looks the names up with `get("GAME_BIND")` and so on (lines 549-575), so a source scan for
`env::var("…")` does not see `GAME_BIND` or `GAME_SERVER_ID` (C9 makes them a `pub const` table). The variables of `compose.yaml`,
`.env.example`, the shell scripts and the Python tools are outside the crates altogether (section 7.2 says how they are checked).

**Asymmetry worth knowing:** a misspelt `GAME_` variable stops the game server; a misspelt `LOGIN_` or `EDITOR_` variable is ignored
silently (`login-server/src/config.rs:32` reads by name with a default). See D17.

## 3. Migrations

`db/migrations/` holds 36 files; every binary that opens the database runs them at start (`sqlx::migrate!`: `game-server/src/config.rs:817`,
`login-server/src/main.rs:27`, `bin/mall.rs:27`, `bin/servers.rs:34`, `bin/create_account.rs:33`, `data-editor/src/lib.rs:26`; the
`game-server config` and `rules` subcommands do not). Each file has exactly one commit (`git log -- <file>`): **no released migration has
ever been edited.** Releases: `v0.1.0` (`ea9f6c0`, 2026-11-01) has 0001 to 0030, `v0.2.0` (`773bda0`, 2026-11-02) the same 30, `v0.3.0`
(`fce0415`, 2026-11-06) 0001 to 0035. `git diff v0.3.0 HEAD -- db/migrations` adds 0036 and changes nothing else.

| migration | what it does | added in | first release |
|---|---|---|---|
| 0001_accounts | `accounts`, `login_log` | `ea9f6c0` | 0.1.0 |
| 0002_privilege_player_default | `accounts.privilege` default 11 | `ea9f6c0` | 0.1.0 |
| 0003_status | `accounts.status` replaces `privilege` | `ea9f6c0` | 0.1.0 |
| 0004_game_servers_and_sessions | `game_servers`, `sessions` | `ea9f6c0` | 0.1.0 |
| 0005_characters | `account_factions`, `characters` | `ea9f6c0` | 0.1.0 |
| 0006_character_items | `character_items` | `ea9f6c0` | 0.1.0 |
| 0007_character_items_deferrable_slot | its primary key deferrable | `ea9f6c0` | 0.1.0 |
| 0008_character_skills | `character_skills`, `character_quick_slots` | `ea9f6c0` | 0.1.0 |
| 0009_character_applied_skills | `character_applied_skills` | `ea9f6c0` | 0.1.0 |
| 0010_guilds | `guilds`, `guild_members` | `ea9f6c0` | 0.1.0 |
| 0011_character_quests | `character_quests` | `ea9f6c0` | 0.1.0 |
| 0012_character_friends | `character_friends`, `character_blocks` | `ea9f6c0` | 0.1.0 |
| 0013_free_skill_reset | `characters.free_skill_reset_used` | `ea9f6c0` | 0.1.0 |
| 0014_bank_items | `bank_items` | `ea9f6c0` | 0.1.0 |
| 0015_character_save_points | `character_save_points` | `ea9f6c0` | 0.1.0 |
| 0016_kill_steps | `characters.kill_level`, `dead_level` | `ea9f6c0` | 0.1.0 |
| 0017_faction_kill_counts | `faction_kill_counts` | `ea9f6c0` | 0.1.0 |
| 0018_obelisk_owners | `obelisk_owners` | `ea9f6c0` | 0.1.0 |
| 0019_guild_house | `guilds` ranking, points, etin…; `guild_npc_levels` | `ea9f6c0` | 0.1.0 |
| 0020_guild_ranking | `guild_ranking` | `ea9f6c0` | 0.1.0 |
| 0021_guild_bank | `guild_bank_items` | `ea9f6c0` | 0.1.0 |
| 0022_gm_commands | `closed_quests`, `character_events` | `ea9f6c0` | 0.1.0 |
| 0023_user_questions | `user_questions` | `ea9f6c0` | 0.1.0 |
| 0024_mob_id | `game_servers.mob_id` | `ea9f6c0` | 0.1.0 |
| 0025_market | `market_auctions`, `market_result_items`, `market_result_money`, `market_interest` | `ea9f6c0` | 0.1.0 |
| 0026_rename | `characters.rename_count`, `old_name` (drops `rename_allowed`); `character_renames` | `ea9f6c0` | 0.1.0 |
| 0027_fallen | `characters.fallen_at` and its index | `ea9f6c0` | 0.1.0 |
| 0028_item_mall | `point_log`, `point_items`, `point_gift_notices`, `billing_items` | `ea9f6c0` | 0.1.0 |
| 0029_game_log | `game_log`, `chat_log` | `ea9f6c0` | 0.1.0 |
| 0030_data_edits | schema `edits`: `change_sets`, `fields`, `rows`, `log`, `draft`, `map_images`, `map_names` | `ea9f6c0` | 0.1.0 |
| 0031_content | schema `content`: `imports`, `extensions`, `ext_ranges`, `ext_rows`, `ext_settings`, `ext_migrations`, `ext_client`, `ext_log`, `client_items`, `client_skills`, `server_only`, `client_patches`, `client_patch_files`, `setting_values` | `fa3e2ff` | 0.3.0 |
| 0032_rules | `content.ext_rules`, `content.rule_values` | `cd52b4c` | 0.3.0 |
| 0033_scripts | `content.ext_scripts`, `ext_options`, `script_values`, `script_globals` | `7b4c207` | 0.3.0 |
| 0034_effects | `content.ext_item_effects`, `ext_skill_abilities` | `5a7aba3` | 0.3.0 |
| 0035_item_enchant | `world.item_enchant`, only when the schema `world` exists | `e9ae177` | 0.3.0 |
| 0036_pets | `content.client_monsters`, the `monster` kind of `content.ext_ranges`, `character_pets` | `60b5457` | **not yet (0.4.0)** |

0001 to 0029 are not guarded; 0030 onwards are (`IF NOT EXISTS`), because the tests of other binaries run all migrations again inside
throwaway schemas of one database (comment in 0030 and 0031).

**Proposed frozen:** 0001 to 0035 now, 0036 from the 0.4.0 tag (plan decision 5: 0.4.0 comes first). The columns of each table are not
listed here; A2's schema snapshot (section 7.2) records them.

**Not migrations.** Four schemas are built by the importers from the operator's original files, not by migrations: `defs`
(`db/defs/schema.sql`, `tools/defs/load_into_postgres.py`), `world` (`db/world/schema.sql`, `tools/world/import.py`), their frozen copies
`original_defs` and `original_world`, and `client` (`db/client/schema.sql`, `tools/sdata/load_client.py`, a developer's box only). They can
be rebuilt from the originals (`tools/setup.sh --reset`, `data-editor content rebuild`), so a change to them is an upgrade step, not lost
data. Since v0.3.0 only `client` changed (`client.monsters`, for the pets; `load_client.py` adds it to an older import). Two things tie
them to the frozen surface all the same: an extension's `rows.toml` names the columns of `defs.items`, `defs.skills` and `defs.mob_items`
in `set` and `copy.columns` (`data-editor/src/ext/tables.rs:19-41`, `rows.rs:179-204`), and the data editor's `edits.fields` keep edits by
column name so that they survive a re-import (section 4.7). See D10 and D19.

## 4. The extension API

### 4.1 `extension.toml` (format 1)

Parsed by `data-editor/src/ext/manifest.rs` (`FORMAT = 1` at line 11; a higher format is refused with "needs a newer data-editor", lines
138-139); unknown keys are refused at every level (`only_keys`, line 101).

| part | keys | where | first released |
|---|---|---|---|
| top level | `format`, `name` (`^[a-z][a-z0-9-]{1,39}$`), `version` (semver), `title`, `description` (required); `authors`, `license` (read, not stored apart); `server` (a version range); `ids`, `settings`, `rules`, `api`, `scripts`, `options`, `client` | `manifest.rs:143-175` | 0.3.0; `server` 0.4.0 |
| `[ids]` | `items`, `skills`, `monsters` (ranges as text) | `:178-193` | 0.3.0; `monsters` 0.4.0 |
| `[settings]` | any game setting (section 2.1), value as the file takes it | `:195-200` | 0.3.0 |
| `[rules.<name>]` | a rule (section 4.3), named `<extension>/<name>` in force | `:202-208` | 0.3.0 |
| `api`, `scripts` | `api` a whole number from 1 (this server: 1, `script/mod.rs:40`); `scripts` 1 to 64 paths `^[a-z0-9_-]+(/[a-z0-9_-]+)*\.lua$`, 256 KiB each, 1 MiB together; each needs the other | `:255-307`, limits `:13-16` | 0.3.0 |
| `[options.<key>]` | key `^[a-z][a-z0-9_]{0,39}$`, at most 64; spec keys `type`, `default` (required), `doc`, `min`, `max`; types `string`, `integer`, `float`, `boolean`, `maps`, `strings`, `integers`; only with `scripts` | `:288-310`, `game-server/src/script/options.rs:25`, `:72` | 0.3.0 |
| `[client]` | `features` (strings), `art` (a list of `{ member, file }`, the file inside the folder) | `:212-232` | 0.3.0 |
| the folder | `extension.toml`, `rows.toml` and other rows files, `migrations/NNNN_<what>.sql` (numbered without gaps, in the extension's own schema `ext_<name>`, checksummed in `content.ext_migrations`), the script files, the art files | `data-editor/src/ext/ops.rs:107-210`, `manifest.rs:60-63` | 0.3.0 |

### 4.2 `rows.toml`

`data-editor/src/ext/rows.rs`. A rows file holds `[[item]]`, `[[skill]]`, `[[drop]]` and `[[monster_look]]` entries (line 489; 0.3.0 had
the first three). An entry's keys: `id` (required), `copy` (`from`, `columns`), `set` (a table of columns), `client` (`"keep"` or a table
of `name`, `description`, `look` and the kind's client fields), `server_only` (a reason, excludes `client`), `note`; `effect` on an
`[[item]]`, `abilities` on a `[[skill]]` (lines 163-241, 243-253). A `[[monster_look]]` has `of`, `base`, `day`, `set`, `note` (line 401;
0.4.0). The tables an entry may change are `defs.items`, `defs.skills`, `defs.mob_items`, with their key columns locked
(`tables.rs:19-41`).

### 4.3 Rules

`crates/game-server/src/rules/`; documented in `docs/server/rules.md` (which matches the code).

| part | names | where | first released |
|---|---|---|---|
| rule types (6) | `deny`, `level_gap`, `cross_faction_trade`, `pvp_gain`, `exp`, `enchant` | `rules/parse.rs:12`, parser `:241-315` | 0.3.0 |
| rule points (11) | `attack`, `trade`, `personal_shop`, `trade_chat`, `exp`, `pvp_kills`, `pvp_deaths`, `enchant`, `item_use`, `capture`, `pet` | `rules/mod.rs:99-131` | 0.3.0; `capture`, `pet` 0.4.0 |
| points a `deny` names (7) | `attack`, `trade`, `personal_shop`, `trade_chat`, `item_use`, `capture`, `pet` | `parse.rs:146-157` | 0.3.0; `capture`, `pet` 0.4.0 |
| keys every rule takes | `type`, `enabled` (`{ enabled = false }` alone turns off a lower layer's rule) | `parse.rs:241-250` | 0.3.0 |
| scope keys | `maps`, `level`, `kills` (not on `pvp_gain`), `faction` (`"light"`, `"fury"`), `days`, `hours`, `who` (`"either"`, `"both"`, `"actor"`, `"target"`; two-player points only); a list may be `{ not = […] }` | `rules/scope.rs:203-247` | 0.3.0 |
| type keys | `deny`: `point`, `items` (at `item_use`: `"type"`, `"type/type_id"`, `"type/low-high"`), `message`; `level_gap`: `gap`, `message`; `pvp_gain`: `exp`, `kills`, `deaths`; `exp`: `factor`, `sources` (`"mob"`, `"party"`, `"quest"`); `enchant`: `jumps`, `items` (`"weapons"`, `"armour"`, `"both"`) | `parse.rs:88`, `:159-238`, `:251-298` | 0.3.0 |
| names | `^[a-z0-9][a-z0-9-]{0,39}$`, `<extension>/<name>` for an extension's, `setting.<name>` reserved for the settings that make rules | `rules/mod.rs:56-77` | 0.3.0 |
| where they live | the file's `[rules.<name>]`, the data editor's `rule` target (`content.rule_values`), an extension's `[rules.<name>]` (`content.ext_rules`); `reload` puts them in force | `config.rs:667-687`, `config.rs:938-985` | 0.3.0 |

The internal point name `pvp_deaths` (`rules/mod.rs:124`) is not written by an operator (no rule type takes it as a key); the default
refusal texts (`parse.rs:92-104`) are player-visible text, proposed not frozen (D13).

### 4.4 Item effects and skill abilities

`crates/game-server/src/effects.rs`; documented in `docs/server/effects.md` (matches). Written as `effect = { type = …, … }` on an
`[[item]]` and `abilities = [{ type = …, … }]` (at most 4, line 22) on a `[[skill]]`.

| type | parameters (default) | parser | first released |
|---|---|---|---|
| `level_up` | exactly one of `levels` (1 to 59), `to` (2 to 60); `max` (2 to 60) | `effects.rs:456-468` | 0.3.0 |
| `enchant` | `rate` (1 to 1,000,000; 1,000,000), `jumps` (`[[steps, weight], …]`), `safe` (`false`); at least one | `:469-485` | 0.3.0 |
| `recreate` | `stats` (1 to 9 of `str`, `dex`, `rec`, `int`, `wis`, `luc`, `hp`, `mp`, `sp`; required), `value` (`"random"`, `"max"`; `"random"`) | `:486-509` | 0.3.0 |
| `capture` | `egg` (required), `below` (1 to 100; 30), `chance` (`[c0, c1]`; `[10, 60]`), `range` (1 to 60; 15), `levels_above` (0 to 255), `except` | `:510-531` | 0.4.0 |
| `pet_egg` | `base` (required), `monsters` (required), `loot` (`true`), `loot_range` (5 to 30; 15), `gold` (`true`) | `:532-546` | 0.4.0 |
| ability `kill_boost` | `times` (1 to 100; required) | `:661-668` | 0.3.0 |

`EFFECT_TYPES` (line 18) and `ABILITY_TYPES` (line 20) are the lists; 5 item effects and 1 ability.

### 4.5 Lua (API version 1)

`crates/game-server/src/script/`; documented in `docs/server/scripts.md` (matches the code, including `p:has_feature`, always `false`).
`API_VERSION = 1` (`script/mod.rs:40`). **The Lua API is unchanged since v0.3.0** (`git diff v0.3.0 HEAD -- crates/game-server/src/script`
is empty).

| part | names | where |
|---|---|---|
| `game.*` values (3) | `api`, `extension`, `options` (read-only; `maps` as a set, lists as arrays) | `script/api.rs:199-201`, `script/options.rs:247-300` |
| `game.*` functions (24) | `now`, `log` (also the global `print`), `on`, `command` (options `staff`, `help`), `on_item`, `every`, `after`, `cancel` | `api.rs:202-427` |
| | `player`, `find`, `online`, `online_count`, `item_name`, `mob_name`, `commands`, `notice_all`, `notice_faction`, `notice_map`, `banner`, `spawn` (options `radius`, `lifetime`, `exp`, `drops`), `despawn`, `alive`, `get`, `set` | `script/act.rs:184-347`, `:434-447` |
| player handle (2 fields, 21 methods) | `p.id`, `p.name`; `level`, `faction`, `map`, `position`, `kills`, `job`, `staff`, `guild`, `online`, `party`, `has_feature`, `message`, `notice`, `get`, `set`, `give_item`, `take_item`, `give_gold`, `take_gold`, `add_buff`, `teleport`; handles compare by character (`__eq`) | `act.rs:115-116`, `:349-563` |
| events (8) | `login`, `logout`, `map_enter`, `map_leave`, `kill`, `boss_kill`, `pvp_kill`, `death` (and the `mob` table's fields `id`, `uid`, `name`, `level`, `map`, `x`, `z`, `boss`, `spawned`) | `script/mod.rs:65`, `act.rs:145-155`, `script/event.rs:13-26` |
| points (8) | `trade`, `personal_shop`, `trade_chat`, `chat` (channels `normal`, `whisper`, `zone`, `shout`, `party`, `guild`, `union`, `all`), `exp` (sources `mob`, `party`, `quest`, `pvp`), `pvp_kills`, `pvp_death`, `enchant` | `script/mod.rs:92`, `script/points.rs` |
| item takeover answers | `"use"`, `"keep"`, `false[, text]`, nothing | `docs/server/scripts.md` section "Points" |
| the sandbox | Lua 5.1; `math`, `string` (no `dump`), `table`, `os.time`/`date`/`difftime`/`clock`, the base library without `dofile`, `loadfile`, `load`, `loadstring`, `require`, `module`, `getfenv`, `setfenv`, `newproxy`, `coroutine`; `collectgarbage("count")` only | `script/sandbox.rs` |
| stored values | keys `^[a-z0-9_.:-]{1,64}$`; booleans, finite numbers, strings up to 1,000 bytes; 200 keys per character per extension, 10,000 global | `script/store.rs` |
| option values in the file / editor | `[ext.<extension>]` with `<key> = <value>`; the editor's `ext.<extension>.<key>` of the `setting` target | `config.rs:642-665`, `data-editor/src/settings.rs` |

`scripts.md` already promises the rule this page proposes: "version 1 may gain functions and optional arguments, never lose or change one".

### 4.6 The settings' and options' editor keys

The data editor's `setting` target holds a game setting by its name, and an extension option as `ext.<extension>.<key>`
(`data-editor/src/settings.rs:30`); its one field is `value`. The `rule` target holds a rule by its name, field `rule`. Both are in 4.7's
table.

### 4.7 The data editor's edits (what an operator's edits are written in)

Every edit an operator makes lives in `edits.fields` (`target`, `key`, `field`, `value` jsonb, `original` jsonb, `change_set`;
`db/migrations/0030_data_edits.sql:21-31`) and `edits.rows` (rows added or removed), with the history in `edits.change_sets` and
`edits.log`. `data-editor apply` writes them back into `defs` and `world` after every import, by target, key and field; the export file
(`data-editor/src/export.rs`, format `shaiya-afterglow-edits` version 1, lines 16-19) is `to_jsonb` of those rows. So the vocabulary below
is data an operator keeps across upgrades: a target, key format or field that disappears orphans the operator's edits. The registry is
`data-editor/src/registry.rs:373-551` (`TARGETS`), the fields at lines 194-335.

| target | table | key (as written) | fields |
|---|---|---|---|
| `mob` | `defs.mobs` | `mobid` | the columns of `MOB_FIELDS` (`registry.rs:194`: `exp`, `ai`, `money1`, `money2`, `questitemid`, `hp`, `sp`, `mp`, `dex`, `wis`, `luc`, `day`, `size`, `attrib`, `defense`, `magic`, `resiststate1` to `10`, …) |
| `mob_drop` | `defs.mob_items` | `mobid/itemorder` (`2/1`; `itemorder` 1 to 9 only, `parse_key`, `registry.rs:626-627`) | `grade`, `droprate` (`:265`) |
| `item_grade` | `defs.items` | `itemid` | `grade` (`:266`) |
| `spawn_area` | `world.mob_areas` | `map/seq` | `SPAWN_AREA_FIELDS` (`:271`) |
| `spawn_mob` | `world.mob_area_mobs` | `map/area seq/seq` | `mob_id`, `count` (`:279`) |
| `portal` | `world.map_portals` | `map/seq` | `PORTAL_FIELDS` (`:281`) |
| `obelisk` | `world.obelisks` | `seq` | `OBELISK_FIELDS` (`:291`) |
| `obelisk_guard` | `world.obelisk_guards` | `obelisk seq/seq` | `OBELISK_GUARD_FIELDS` (`:301`) |
| `boss_group` | `world.boss_groups` | `seq` | `BOSS_GROUP_FIELDS` (`:312`) |
| `boss_follower` | `world.boss_followers` | `group seq/seq` | `BOSS_FOLLOWER_FIELDS` (`:323`) |
| `setting` | `content.setting_values` | a setting's name, or `ext.<extension>.<key>` | `value` (`:268`) |
| `rule` | `content.rule_values` | a rule's name | `rule` (`:269`) |

The field names are the column names of those tables, so this section and D10 overlap: freezing the edit vocabulary freezes those
columns' names in `defs` and `world` too. The command line that writes edits (`data-editor draft add set <target> <key> <field> <json>`)
is in 4.9. **MAINTAINER DECISION D19.**

### 4.8 Save formats inside the database

Rows whose *content* is a format, not just a column type: a 1.x server must read every row a 1.0 server wrote.

| where | holds | read at |
|---|---|---|
| `content.extensions.manifest` (jsonb) | the manifest as read | `game-server/src/pg.rs:611` (`manifest->>'server'`), `data-editor ext show` |
| `content.ext_rows.row` (jsonb) | an extension's row as installed | `data-editor content rebuild`, `ext remove` |
| `content.ext_settings.value`, `content.setting_values.value` (text) | a setting's value as its parser reads it | `config.rs:825-839` |
| `content.ext_rules.rule`, `content.rule_values.rule` (jsonb) | a rule as written (section 4.3) | `config.rs:959-983` |
| `content.ext_item_effects.effect`, `content.ext_skill_abilities.abilities` (jsonb) | as written in `rows.toml` (section 4.4) | `pg::load_item_effects`, `pg::load_skill_abilities` (`main.rs:107-108`) |
| `content.ext_options.spec` (jsonb) | an option's spec | `config.rs:896-908` |
| `content.script_values.value`, `content.script_globals.value` (jsonb) | the scripts' stored values (booleans, numbers, strings) | `script/store.rs`, `config.rs:909-918` |
| `content.client_monsters.fields` (jsonb) | an added monster record's fields by the names of `MONSTER_FIELDS` (`tools/sdata/client_sdata.py:32`) and `name` | `tools/sdata/client_patch.py` |
| `character_pets.egg` (text) | the egg's craft name (the monster in it) | `game-server/src/pg/character.rs` |
| `character_items`, `bank_items`, `guild_bank_items`, `market_*` (`craft_name`, `gems` bytea of 6) | the original's item formats | the item code |
| `edits.fields.value`, `.original`, `edits.log.before`, `.after` (jsonb) | an edit's values (4.7) | `data-editor apply`, History, Undo, export |
| `content.imports.files`, `.tables` (jsonb) | the SHA-256 of every imported file and table | the importers, `content status` |
| `content.client_patches`, `content.client_patch_files` | the ledger of generated client patches (numbers from 109; 109 and 110 generated, 111 due for the pets) | `tools/sdata/client_patch.py` (D20) |

**MAINTAINER DECISION D21.** A3's step 5 proves that 0.3.0's rows of these kinds still read.

### 4.9 Operator commands

What the README, `docs/server/deploy.md` and the setup teach an operator to type. Where a usage text is a constant, it is named.

| command | words and arguments | source |
|---|---|---|
| `tools/setup.sh` | `[--sqlserver] [--no-account] [--reset] [--extension <folder>]... <PSM_Data folder \| exported definitions folder> <PS_Game/Data folder>` | `tools/setup.sh:26` (`usage`) |
| `tools/game-server.sh`, `tools/login-server.sh`, `tools/data-editor.sh` | `start\|stop\|restart\|status\|logs` | `tools/game-server.sh:3`, `:47`; `login-server.sh:3`, `:33`; `data-editor.sh:3`, `:34` |
| `tools/fetch-release.sh` | `[--keep DIR] [tag]` | its header, line 3 |
| `tools/restore_backups.sh` | none (copied into the SQL Server container and run there; reads `/backups` and `MSSQL_SA_PASSWORD`) | its header, lines 2-6 |
| `tools/patch_client_ip.py` | `<game.exe> <output.exe> <ipv4>`, or `<client folder or game.exe> <ipv4>` | its docstring, lines 4-5 (`usage:` and the indented line after it) |
| `game-server` | none, or `config [--example]`, `rules [--check [file]]` | `game-server/src/main.rs:62` |
| `data-editor` | the commands of `USAGE` | `data-editor/src/main.rs:11-47` |
| `servers` | `list \| add <id> <name> <ipv4> [capacity] [version] \| remove <id> \| enable <id> \| disable <id> \| heartbeat <id> [players] [--every <seconds>]` | `login-server/src/bin/servers.rs:21` |
| `create_account` | `<username> [status]` (password from `SHAIYA_PASSWORD` or standard input) | `login-server/src/bin/create_account.rs:18` |
| `mall` | `show <user> \| points <user> add\|take\|set <n> \| premium <user> <type 0 to 3> [<days>] \| deliver <user> <product code>` | `login-server/src/bin/mall.rs:16-17` |
| `console <server id> <command>` and the in-game `.command` | 20 words and `?`, with their arguments: `help [command]`, `info`, `notice <text>`, `quit [minutes] \| quit cancel`, `restart [minutes]`, `reload`, `rules`, `scripts`, `allout`, `close`, `open`, `maxusers <0-29999>`, `kick user <account> \| userid <n> \| char <name> \| charid <n>`, `exp <factor> \| exp off`, `killrate <1-100>`, `shop on \| off \| silent`, `killcount on \| off`, `zones`, `stats`, `map <id>` | the words and usages: `game-server/src/console.rs:59-150` (`TABLE`, private today); the parser `:212-293` (`parse`); `login-server/src/bin/console.rs:20` |

Not frozen (proposed): the `bot` command line (`bot/src/main.rs:11`, a development tool) and the data editor's HTTP API behind
`data-editor serve` (its page is the only client). **MAINTAINER DECISION D15.**

### 4.10 Counts

44 file settings; 24 operator environment variables of the binaries (3 `GAME_`, 18 `LOGIN_`, 3 `EDITOR_`) besides `DATABASE_URL`,
`RUST_LOG`, `SHAIYA_PASSWORD`; 36 migrations (35 released); 6 rule types and 11 rule points (7 a `deny` names); 5 item effects and 1 skill
ability; Lua API 1 with 24 `game.*` functions, 3 `game.*` values, 21 player methods, 8 events and 8 points; 12 data editor targets; 20
console words.

## 5. Candidate cleanups before the freeze (done once, in A2's first step)

| # | candidate | finding | recommendation |
|---|---|---|---|
| C1 | `stats_every` | the only duration not named `_secs` (`config.rs:202`); **never released** (added for 0.4.0) | **MAINTAINER DECISION D3.** Rename to `stats_secs` (as `heartbeat_secs`, also an interval) before the 0.4.0 tag, **and read `stats_every` with the warning** like D4 and D5 (a row of `config::RENAMED`, section 1.1; the mechanism costs nothing more once it exists). Without the alias the rename would stop the maintainer's own server at its next start if its file or the editor holds `stats_every` (an unknown name stops the start, `config.rs:691` and `resolve`, line 711); with it, nobody needs to look at the live database first. The docs that teach `stats_every = 10` follow: `docs/testing/load-pvp.md:16`, `docs/server/deploy.md:154`, `docs/plans/test-bots.md`, and the 0.4.0 changelog entry |
| C2 | `log` | the most generic key in the file: `log = false` reads as "no logging", but it turns off the game log only (`config.rs:261`; the field is already `game_log`) | **MAINTAINER DECISION D4.** Rename to `game_log`, `log` read with the warning (section 1.1); keep `chat_log` and `log_days` (the latter covers both logs) |
| C3 | `market_maps` | about the **personal shop** (it makes `deny personal_shop`, `rules/resolve.rs:121`), while "market" is the auction house everywhere else (`0025_market.sql`, `market_pass`) | **MAINTAINER DECISION D5.** Rename to `personal_shop_maps`, `market_maps` read with the warning; the rule it makes becomes `setting.personal_shop_maps`. The box's own `config/game.toml` sets `market_maps`: A2 does not edit that file (it is the maintainer's); renaming the line there is on the maintainer's list (section 9.1), and until then the server starts with the warning |
| C4 | `LOGIN_FAILURE_LIMIT`, `LOGIN_FAILURE_WINDOW_SECS`, `LOGIN_LOCKOUT_SECS` | the per-address trio does not follow the pair and account trios (`LOGIN_PAIR_FAILURES`, `…_WINDOW_SECS`, `…_LOCKOUT_SECS`) | **MAINTAINER DECISION D6.** Keep: rarely set, clear in the docs' grouped row, and a rename would carry two names through 1.x |
| C5 | `NEWSHAIYA_PASSWORD`, `NEWSHAIYA_PSQL` | old names from before 0.2.0, read **silently** (`create_account.rs:21`, `tools/dbconn.py:83`, `tools/dbconn.sh`), unlike the freeze's "with a warning" | **MAINTAINER DECISION D7.** Remove at 1.0 with a "Removed" changelog line (renamed in 0.2.0); keep reading the old export format name `newshaiya-edits` (`data-editor/src/export.rs:18`), which is data, not a setting. If D7 is declined, both old names need a line, or `stability_every_environment_variable_is_listed` fails on the `env::var("NEWSHAIYA_PASSWORD")` of `create_account.rs:21`: `create_account` has no C9 table, so each goes in `environment-hand.txt` as a rename row (`create_account NEWSHAIYA_PASSWORD -> SHAIYA_PASSWORD`, `dbconn NEWSHAIYA_PSQL -> SHAIYA_PSQL`), carried into `renamed.txt`, and gets the warning of section 1.1 |
| C6 | `kill_boost_skills` | a shorthand that the Kill Boost Stones 1.1.0 no longer use (they carry abilities), kept "for a skill an extension does not own" | **MAINTAINER DECISION D8.** Keep, frozen: cheap, documented, tested |
| C7 | `ranking_times` | called "a test override" in its own documentation (`config.rs:325`, `settings.md`) | Part of **D8.** Keep, frozen; reword its doc line as an operator's override (the battle's times), which it is |
| C8 | unknown `LOGIN_…`/`EDITOR_…` variables | ignored silently, while a stray `GAME_` stops the game server | **MAINTAINER DECISION D17.** A warning at start naming the variable (not a stop: a variable of another program may share the prefix) |
| C9 | the environment variables read without a list | `login-server/src/config.rs:32-54` and `data-editor/src/main.rs:95`, `:206-208` read through inline closures; the game server's start-up variables through `get("…")` over the whole environment (`config.rs:549-575`) | Not a decision: A2 moves each into a `pub const` table (name, default) that the reader uses, as `config::SETTINGS` does: `LOGIN_VARS`, `EDITOR_VARS`, `config::STARTUP_VARS` (`DATABASE_URL`, `GAME_BIND`, `GAME_SERVER_ID`, `GAME_CONFIG`) |
| C10 | `script_memory_mb`'s parser | carries the doc comment of `console_level` (`config.rs:1076`, "The staff level the console is open to") | Not a decision: move the comment |
| C11 | script point `pvp_death` | next to `pvp_kills`; the rules' internal name is `pvp_deaths` | **MAINTAINER DECISION D12.** Keep: `pvp_kills` answers a count, `pvp_death` a yes or no, and an alias would add a second name to API 1 for nothing |

Documented but dead: none (every setting and every documented variable is read). Read but undocumented: `MSSQL_SA_PASSWORD`,
`TEST_DATABASE_URL`, `SWARM_TEST_BOTS` (section 6).

## 6. Documentation to correct with the cleanups

| page | now | correct |
|---|---|---|
| `docs/server/settings.md`, "Tests" | only `DATABASE_URL`; `SWARM_TEST_BOTS` missing | `TEST_DATABASE_URL` first, then `DATABASE_URL`; the bot's tests `TEST_DATABASE_URL` only; `SWARM_TEST_BOTS` (default 20, at least 20) |
| `docs/server/settings.md`, "Tools" | no `MSSQL_SA_PASSWORD` | its row (the SQL Server container's `sa` password, 8 characters with upper and lower case and a digit; only for `--sqlserver`) |
| `docs/server/settings.md`, top | nothing about the freeze | one paragraph: the names and defaults are stable in 1.x, renames keep the old name with a warning (link to `docs/server/stability.md`) |
| `docs/server/scripts.md` lines 8-9 | "The extension system is still being built (pets are next), so this page may change in the next releases" | API 1 is stable (link to `docs/server/stability.md`); the pets are released |
| `docs/server/rules.md`, `effects.md`, `pets.md` | no stability statement | one line each, as above |
| `docs/testing/load-pvp.md:16`, `docs/server/deploy.md:154`, `docs/plans/test-bots.md` | `stats_every` | the new name, if D3 is taken |
| every page that names `log` or `market_maps` as a setting | the old names | the new ones, if D4 and D5 are taken (`grep -rn` over `docs/`, `README.md`, `config/game.toml.example` is regenerated) |

## 7. Build: piece A2, the freeze checks

**Goal.** A test fails when a frozen name, default, migration, schema object, extension API name, edit vocabulary entry or operator
command changes, and when a new one appears without the changelog saying so. Output: the cleanups of section 5 (as decided), the docs of
section 6, the tests below, the snapshot files, and `docs/server/stability.md` (the operator's page: what is stable, what is not, how
renames work, what a 2.0 would be). No server, live database or config of the box is touched: A2 edits no `config/game.toml`, and its
PostgreSQL test runs on the box against `TEST_DATABASE_URL` only.

### 7.1 The snapshot files

In `tests/stability/` at the repository root, next to `tests/fixtures/`. Plain text, one entry a line, sorted, each ending with
`# <since>`, the release the entry first appeared in. **One rule for every file:** a line whose `since` is an earlier release than this
build's (`version::running()`, `0.4.0` for `0.4.0-dev`) is frozen; a line whose `since` is this build's release is not released yet and
may still change. `STABILITY_WRITE=1` adds new lines with `since` = this release, may rewrite or drop lines of this release, and never
rewrites or drops a line of an earlier release (it stops and names it); the one exception is a widening in `schema.txt`, which it records
as a new line beside the frozen one (below). After a tag, the next `-dev` version makes that release's lines frozen by itself; nothing is
appended at the tag.

| file | a line |
|---|---|
| `settings.txt` | `check_ip = true  # 0.3.0` (the name, the default as `game-server config --example` writes it) |
| `environment.txt` | `login-server LOGIN_BIND = 0.0.0.0:30800  # 0.1.0` (binary or tool, variable, default), for the variables section 2.2 proposes frozen. The write mode takes them from three places: the C9 tables (`LOGIN_VARS`, `EDITOR_VARS`, `config::STARTUP_VARS`); `compose.yaml`, parsed for its `${NAME:-default}` and `${NAME:?message}` forms (lines 12-45; the second is written `= required`), which gives `PG_*`, `MSSQL_*` with `MSSQL_SA_PASSWORD`, and `PSM_DATA_DIR`; and a small committed hand list, `tests/stability/environment-hand.txt`, for the variables only a script, a tool or a binary without a table reads: `SHAIYA_PSQL` (`tools/dbconn.py:83`, `tools/dbconn.sh:53`), `SHAIYA_PASSWORD` (`create_account.rs:21`), `RUST_LOG`. The hand list is the only typed input, and 7.4 checks it by hand |
| `migrations.txt` | `0001_accounts.sql 9f…  # 0.1.0` (file, SHA-256 of the bytes): **every** file of `db/migrations/`; 0036 says `0.4.0` until the 0.4.0 tag freezes it |
| `schema.txt` | for the schemas `public`, `content`, `edits`: `column public.characters.fallen_at timestamptz null  # 0027 0.1.0`, `constraint public.character_items character_items_pkey PRIMARY KEY (…) DEFERRABLE  # 0007 0.1.0` (`pg_get_constraintdef`), `index …` (`pg_indexes.indexdef`), `sequence public.item_uid_seq  # 0006 0.1.0` (`pg_sequences`: for example also `market_id_seq` and `market_money_id_seq` of 0025, and the sequences behind the `serial` and identity columns of 0001, 0004, 0005, 0010, 0023, 0026, 0028 to 0031); `_sqlx_migrations` left out. The migrations create no views, functions or types. Each line names the migration that made it, found as below |
| `extension-api.txt` | `rule-type deny  # 0.3.0`, `rule-key deny point`, `rule-point capture  # 0.4.0`, `effect capture below = 30  # 0.4.0`, `lua game.spawn`, `lua-handle teleport`, `lua-event login`, `lua-point pvp_death`, `manifest-key server  # 0.4.0`, `rows-key item effect`, `option-type maps`, `format 1`, `api 1` |
| `edits.txt` | `target mob defs.mobs key mobid  # 0.1.0`, `field mob exp`, `export shaiya-afterglow-edits 1` (from `registry.rs` and `export.rs`) |
| `commands.txt` | `data-editor ext install [--skip-installed] <folder>`, `console reload`, `setup --reset`, `game-server.sh restart`, … (section 4.9) |
| `renamed.txt` | `setting log -> game_log  # 0.4.0` (kind, old, new): the old names that must still be read, written from `config::RENAMED` (section 1.1) and the C9 tables' rename rows |

**How the schema lines are attributed.** The write mode does not migrate in one go: it takes the files from `sqlx::migrate!`'s
`Migrator::iter()` in order and executes each one's SQL by itself on the scratch database (section 7.2), reading the catalog after each. An
object that appears is attributed to that file, and an object that a later file changes or drops is attributed to that later file. When both
files are of one release, only the final state is written (0033 drops and re-adds 0031's `content.ext_log` `ext_log_action_check`, both
0.3.0: one line, `# 0033 0.3.0`; 0026 drops a column of 0005, both 0.1.0: no line). When the changed object's line is of an earlier release,
that line stays and the change is a new **widened** line attributed to the later file. Across releases this happens once today: 0031 makes
`content.ext_ranges.ext_ranges_kind_check` as `CHECK (kind IN ('item', 'skill'))` (`0031_content.sql:40`, frozen 0.3.0) and 0036 drops and
re-adds it with `'monster'` (`0036_pets.sql:18-19`), so `schema.txt` holds both:

```
constraint content.ext_ranges ext_ranges_kind_check CHECK ((kind = ANY (ARRAY['item'::text, 'skill'::text])))  # 0031 0.3.0
widened constraint content.ext_ranges ext_ranges_kind_check CHECK ((kind = ANY (ARRAY['item'::text, 'skill'::text, 'monster'::text])))  # 0036 0.4.0
```

(the definitions as `pg_get_constraintdef` prints them). A widening is one of: a column from not null to null; a `varchar(n)` or `numeric`
made longer; a `CHECK` of the form `x = ANY (ARRAY[…])` whose new list holds every old value; a `CHECK` whose `BETWEEN`, `>=` or `<=` bound
only moves outwards; a `CHECK` constraint dropped (written `widened constraint <table> <name> dropped`). The writer records a widened line
only for one of these, and refuses any other change to a frozen object (it names the line): a change that is not on this list is a narrowing
or is not provably a widening, which the freeze rules out for 1.x. The test accepts the chain: the object's live definition equals its last
line, and each step from one line to the next is a widening of the list.

**The `since` of today's lines** is set once, when A2 first writes the files. **Where sections 2.1, 3 and 4.1 to 4.4 give a release, that
release decides** (every file setting 0.3.0 except `stats_every`; each migration's first release; each manifest key, rule type, point and
effect, and each rows entry kind, with its 0.3.0 or 0.4.0). For the rest (sections 2.2, 4.5 to 4.7 and 4.9) it is the first of `v0.1.0`,
`v0.2.0`, `v0.3.0` at which the name appears **as a quoted literal** in the file that defines it, `git grep -F '"<name>"' <tag> -- <file>`,
never a whole-word search (`git grep -w` matches comments, struct fields and other identifiers: `pub check_ip: bool` of the `GAME_` era is
in v0.1.0's `config.rs:16`, and v0.3.0's `manifest.rs` names `server` in comments). The file: a variable's reader, or `${<name>` in
`compose.yaml`; a target's `name: "<target>"` or a field's literal in `data-editor/src/registry.rs`, and a field's line is never older than
its target's (the `setting` target is 0.3.0, so its `value` is too); a command's word or argument only **inside its usage text** at the tag
(`git show <tag>:<file>`, the text taken as the commands test takes it), not the whole file; a schema line by its migration (`git ls-tree
<tag> db/migrations`). Not found: this release. The write mode's first run computes the grep for every line; where its answer differs from
what the sections above give, A2 writes the section's release on that line and lists each such line in its commit message (the only typed
`since`s; 7.4 checks them). Every later write gives a new line this release.

**The box's own database already holds 0036.** The live game runs `main`'s binaries (built 2026-11-12 and 2026-11-15, after 0036 landed
in `60b5457` on 2026-11-07), each of which migrates at start, so `newshaiya` has 0036 applied with its checksum. 0036 is "not frozen" by
the rule above, but editing it would stop the live game at its next restart; in practice A2 leaves every file of `db/migrations/` alone
(7.4).

### 7.2 The tests (by name)

| test | crate, file | checks |
|---|---|---|
| `stability_settings_match_the_snapshot` | `game-server`, `tests/stability.rs` | `config::SETTINGS` against `settings.txt` under 7.1's rule |
| `stability_renamed_settings_still_resolve` | same | every `renamed.txt` setting: the old name in a file, an extension layer and an editor layer resolves to the new one with a warning; both names in one file is an error; `GAME_<OLD>` prints the new name |
| `stability_every_setting_is_documented` | same | each `SETTINGS` name and default is in the settings table of `docs/server/settings.md`. The test parses the table **as it is written**: a row may hold several settings (`` `handshake_secs`, `idle_secs` `` with `` `30`, `600` ``, lines 99, 100, 104, 106, 119) and an empty default is written `empty`; the docs are not reformatted to suit the test. (`config/game.toml.example` is kept current by the existing `the_example_is_the_committed_file_and_reads_as_nothing_set`, `config.rs:1389`) |
| `stability_every_environment_variable_is_listed` | same | every `env::var("…")`, `env::var_os("…")` and `dotenvy::var("…")` in `crates/*/src/**/*.rs`, plus the C9 tables (which cover the `get("…")` reads of the game server), is in `environment.txt` or in a short allowlist of test variables; every `${NAME…}` of `compose.yaml` is in `environment.txt` with the same default; every `environment.txt` name is in `docs/server/settings.md`. **Checked by hand** (the reviewer, 7.4): `environment-hand.txt`, `.env.example`, the shell scripts and the Python tools, which the scan cannot read reliably |
| `stability_login_variables_match_the_snapshot` | `login-server`, `tests/stability.rs` (the crate has a `lib.rs`, so `cargo test -p login-server --test stability` works) | `LOGIN_VARS` against `environment.txt` |
| `stability_editor_variables_match_the_snapshot` | `data-editor`, `tests/stability.rs` | `EDITOR_VARS` against `environment.txt` |
| `stability_released_migrations_are_unchanged` | `game-server`, `tests/stability.rs` | every file of `db/migrations/` is in `migrations.txt` and the reverse; the SHA-256 of each frozen line matches; numbers without gaps |
| `stability_schema_is_additive` | `game-server`, `tests/postgres.rs` (PostgreSQL; `TEST_DATABASE_URL`, else `DATABASE_URL`, as the other tests there, so CI, which sets only `DATABASE_URL` at `ci.yml:30`, runs it; skips without either) | migrates a **scratch database** (`CREATE DATABASE stability_<hex>`, dropped after) and reads `information_schema.columns`, `pg_constraint`, `pg_indexes` and `pg_sequences` of `public`, `content`, `edits` against `schema.txt`: every object of a frozen line is still there (unless its chain ends with a `dropped` `CHECK`); its type, nullability or definition equals the last line of its chain (the frozen line, then any **widened** lines, 7.1), and each step of the chain is a widening of 7.1's list; an object with no line fails with "run `STABILITY_WRITE=1`". The write mode uses the same scratch database and the per-file replay of 7.1. Not the existing `TestDb` (`tests/postgres.rs:25-50`): it puts the `public` tables in a `test_<hex>` schema, while `content` and `edits` are fixed-name schemas shared by every test run of that database. If `CREATE DATABASE` is refused on the box, the test compares `test_<hex>` as `public` and says that `content` and `edits` were read as shared |
| `stability_rules_and_effects_match_the_snapshot` | `game-server`, `tests/stability.rs` | rule types, points, deny points, scope and type keys; effect and ability types with their parameters and **defaults**; against `extension-api.txt` |
| `stability_lua_api_matches_the_snapshot` | same | a dry-run Lua state (as `ext check` makes) lists the keys of `game` and of the handle's methods, the event and point names and the sandbox's globals; `API_VERSION`; against `extension-api.txt` |
| `stability_manifest_and_rows_match_the_snapshot` | `data-editor`, `tests/stability.rs` | the manifest's keys at each level, option types and spec keys, the rows files' entry kinds and keys, the extendable tables and their locked columns, `FORMAT`, against `extension-api.txt`; the edit targets, their tables, key names and fields (`registry.rs` `TARGETS`), the export file's format and version, against `edits.txt` |
| `stability_commands_match_the_snapshot` | `game-server`, `tests/stability.rs` | **read as source text**, since the `USAGE` constants are private constants of binaries in other crates (and `data-editor` depends on `game-server`, not the reverse): the test `include_str!`s each file and takes the string literal after `const USAGE: &str =`, with any whitespace or line break before the opening quote (`mall.rs` has the `=` on line 16 and the literal on line 17), up to its closing `";` (`data-editor/src/main.rs:11-47`, a literal over many lines without escapes; `servers.rs:21`, `mall.rs:16-17`, `login-server/src/bin/console.rs:20`; A2 turns the inline usages of `create_account.rs:18` and `game-server/src/main.rs:62` into such constants); the console's `TABLE` (`console.rs:59-150`, made `pub`: the 20 words and each one's `usage`, which carries the frozen arguments: `kick user\|userid\|char\|charid`, `shop on\|off\|silent`, `killcount on\|off`, `quit cancel`, `exp off`, …; `parse` already answers wrong arguments from it); the usage lines of `tools/setup.sh`, the three run scripts and `tools/fetch-release.sh` (the line with `usage:` in each), of `tools/patch_client_ip.py` (its `usage:` line 4 and the indented line 5 after it), and `tools/restore_backups.sh` as a name only (it takes no arguments; the test checks the file is there and `tools/setup.sh` still copies it by that name); all against `commands.txt`: no frozen word or argument removed |
| `stability_new_entries_are_in_the_changelog` | `game-server`, `tests/stability.rs` | every snapshot line of this release is covered (below) in the section of `CHANGELOG.md` for this release: the heading `## <version>` followed by ` (unreleased)`, a date such as ` (2026-11-06)`, or nothing (`0.1.0`'s heading has neither), whose version equals `version::running()` (`0.4.0` for `0.4.0-dev`), so the test still passes on A4's release commit that gives the heading its date. When there are lines of this release and no such section, it fails with "add a `## <version> (unreleased)` section"; every `renamed.txt` line of this release is in a paragraph that starts **Renamed** (the changelog has no `###` headings, only bold leads such as **The stats line**) naming the old and the new name in backticks |

**What covers what** (for the changelog test). A name covers a line when it appears inside a backticked span of the section as a whole
word. A setting or variable is covered by its own name; a migration's line and every `schema.txt` line it made (widened lines included)
by the words `Migration NNNN` **in plain text, backticks or not** (the changelog writes "Migration 0036" without backticks,
`CHANGELOG.md:35`); an effect's or rule type's parameter lines by the effect's or type's name; a rule point by its
name; a Lua name by `game.<name>` or `p:<name>` or the bare name; a manifest or rows key by the key; an edit target or field by the target's
name; a command by its command word. The test must pass on its first day: A2 runs it against today's 0.4.0 entry and adds what is
missing to the changelog, never weakens the test.

The lists the parsers already use become `pub const`s that the snapshot tests read: the manifest's `only_keys` arrays, the rule types' own
keys and scope keys, the rows entry keys, the C9 environment tables, `config::RENAMED`, the console's `TABLE` (already the one list; made
`pub`), and **each effect's parameters with their
defaults** (today inline, such as `map_or(30, …)` for `capture`'s `below` and `map_or(15, …)` for its `range`, `effects.rs:514`, `:526`):
the parser takes its defaults from the const, so there is one source. One list in the code, never a second copy in the test.

### 7.3 Order inside A2

1. The cleanups the maintainer accepted (section 5), with their changelog lines (a **Renamed** paragraph) and the docs of section 6. The
   rename mechanism of section 1.1 (`config::RENAMED`, `lookup`, the warnings out of `Config::load` and `Config::inspect`, the data
   editor's write check) comes first if any rename is accepted.
2. The `pub const` lists, with no change of behaviour.
3. The snapshot files (`STABILITY_WRITE=1`), the tests, `docs/server/stability.md`.

A2 lands before A4, so its cleanups ship in 0.4.0.

### 7.4 The reviewer's checklist

- [ ] `git diff --stat` touches no file of `db/migrations/` (0036 included: the box's database already holds it, 7.1) and no
      `config/game.toml`.
- [ ] Every line of `tests/stability/*.txt` except `environment-hand.txt` was produced by `STABILITY_WRITE=1`, not typed (the `since`s
      the commit message lists as set from this page excepted); spot-check five against the code. `environment-hand.txt` checked line
      by line against section 2.2 and the code that reads each variable.
- [ ] Every line whose release sections 2.1, 3 or 4.1 to 4.4 give carries that release (in particular `stats_every`, the manifest
      keys `server` and `monsters`, `[[monster_look]]`, the rule points `capture` and `pet`, the effects `capture` and `pet_egg` say
      `0.4.0`, and the file settings `0.3.0`). The `since` of five other lines, from different files (one of `environment.txt`,
      `edits.txt` and `commands.txt` among them), checked the way 7.1 finds it: `git grep -F '"<name>"' v0.1.0 -- <file>`, then `v0.2.0`,
      `v0.3.0`, a command inside its usage text only.
- [ ] `schema.txt` has the one widened line of 7.1 (`ext_ranges_kind_check`, 0036) and its frozen 0031 line.
- [ ] Each accepted rename: the old name works in all four layers and as `GAME_<OLD>`, with a warning naming the place; the data editor
      refuses to write the old name; `game-server config` prints the new one; the changelog's **Renamed** paragraph names both.
- [ ] Remove a setting from `SETTINGS` locally, rename a rule type, change one byte of `0001_accounts.sql`: each makes its test fail with
      a message that says what to do (the reviewer runs these three with `cargo test`, then restores with `git checkout -- <file>`).
      **While `0001_accounts.sql` is changed, no `cargo build --release`**: `target/release` is the live game's, and `build.rs` compiles
      the migrations folder into the binary.
- [ ] `stability_schema_is_additive` ran **on the box against `TEST_DATABASE_URL`** (`grep -c '^TEST_DATABASE_URL=' .env` is 1 first) and
      was not skipped; it never ran against the live `DATABASE_URL`.
- [ ] By hand: the variables of `.env.example`, the shell scripts and the Python tools against `environment.txt` and
      `docs/server/settings.md` (`compose.yaml`'s are parsed by the write mode and the test).
- [ ] `docs/server/settings.md`, `scripts.md`, `rules.md`, `effects.md` carry the stability line; `python3 tools/check_links.py` shows no
      new error.
- [ ] fmt and clippy clean; the commits are local, no trailer.

### 7.5 Risks

| risk | answer |
|---|---|
| Snapshot churn makes developers bless without thinking | Only names, defaults, definitions and hashes are snapshotted, never doc lines; the write mode cannot rewrite a frozen line, and adds a widened schema line only for a change on 7.1's list |
| The changelog test breaks at the release commit | It takes the section by version, dated or not (7.2) |
| The changelog test fails on its first day | "What covers what" above; A2 fixes the changelog's 0.4.0 entry, not the test |
| The source scan of environment variables misses a read | The C9 tables make every binary's reads explicit; the scan is a second net; the files outside the crates are checked by hand |
| A Lua dry-run state in an integration test needs internals | One `pub fn script::api_names()` that builds the state as `ext check` does and returns the sorted names |
| The schema test depends on PostgreSQL and `CREATE DATABASE` | It skips without a URL like the others; CI's PostgreSQL user owns its server and may create databases; the fallback of 7.2 on the box |
| A rename lands while the maintainer's files use the old name | The alias (section 1.1) keeps the server starting; the lines to rename are on the maintainer's list (9.1) |

## 8. Build: piece A3, the upgrade drill from v0.3.0

**Goal.** A database made by the 0.3.0 release, holding a little of everything, upgraded by this build's binaries; the drill written as a
script and run; `docs/server/upgrade.md` written from it. The downgrade stated.

### 8.1 Where it runs, and what it must never touch

The box runs the live game from this checkout: `target/release/` holds its binaries (and `tools/game-server.sh` restarts them), `.env` holds
the live `DATABASE_URL` (`newshaiya`), `PG_CONTAINER`, `EDITOR_EXPORT_FILE` and more, `config/game.toml` is the live server's file, and
ports 30800, 30810 and 30890 are taken by the live servers. Hence:

- **Never run the checkout's `tools/setup.sh`, `tools/fetch-release.sh`, `tools/game-server.sh`, `tools/login-server.sh`,
  `tools/data-editor.sh`, `tools/dbconn.sh` or `tools/dbconn.py`.** Each resolves the checkout as its root, reads its `.env`, and runs or
  installs into `target/release/`: `fetch-release.sh` installs the tarball's binaries into `$root/target/release/` even with `--keep`
  (lines 39-45); `dbconn.py` loads `ROOT/.env` for every variable not set (lines 27-45), so the live `PG_CONTAINER` makes its `auto` mode
  run `psql` inside the live container, whatever `env -i` cleared.
- **Never `docker exec` into the live or the test database's container.** No pg tool is installed on the host (`pg_dump`, `psql`,
  `pg_restore` are not on the PATH), and the obvious substitute is the pattern `docs/server/deploy.md:66` teaches, `docker exec
  shaiya-afterglow-postgres pg_dump …`: that container does not exist on this box, and the one an operator would put in its place is
  `PG_CONTAINER` of the live `.env`, `newshaiya-postgres`, the live database.
  The test database (`127.0.0.1:5434`) is another container, `shaiya-afterglow-ext1`. Every PostgreSQL client command of the drill runs in
  a throwaway `postgres:16` container (the image is on the box, and both servers are PostgreSQL 16): against the test database by its URL
  with `docker run --rm --network host postgres:16 …` (a container on the drill network cannot reach the host's `127.0.0.1:5434`), and
  against `drill-db` with `docker exec -i drill-db …`. The drill script refuses any command naming `$PG_CONTAINER` or
  `newshaiya-postgres`.
- **Its own network.** The drill runs in a docker network of its own, created with
  `docker network create --internal -o com.docker.network.bridge.gateway_mode_ipv4=isolated afterglow-drill`, with **no published
  ports**. `--internal` alone is not enough: it takes away the route out, but on a default bridge (Docker 29.9.1 on this box) the host
  still holds the gateway address, traffic to it is the host's own input, and the live login and game servers bind `0.0.0.0:30800` and
  `0.0.0.0:30810`, so `drill-run` could reach them at the gateway. `gateway_mode_ipv4=isolated` gives the bridge no address on the host.
  If the box's Docker refuses the option, the drill **stops and reports**; it does not fall back to a network without it. The drill
  needs no internet (downloads and image builds happen on the host, before). On it:
  a throwaway `postgres:16` container (`drill-db`, database `drill`, user `postgres`) and one Debian container (`drill-run`, the same Debian
  release as the host, so that binaries built on the host run) that holds the binaries and runs the servers and the bot. Inside it the
  servers use **30800 and 30810**, because the client and the bot always connect to the game server on 30810 (`bot/src/login.rs:15`,
  `GAME_PORT`; the login server sends an address only, `login-server/src/backend.rs:15`): a drill game server on another port would be
  unreachable, and a bot on the host would reach the live one. A5 needs such an image anyway; A3 may build the first version of it.
- **The drill folder** is outside the checkout, because `dotenvy` looks for `.env` in the working folder and its parents, and the servers
  read `config/game.toml` from the working folder; and on disk, not in `/tmp`, which on this box is a 3.8 GB tmpfs (memory) while the folder
  holds a release build (the checkout's `target/release` is 1.9 GB) next to the live game on a 7.6 GB box. The folder is
  `/media/drive0/afterglow-drill-<pid>/` (ext4, 1.2 TB free; checked 2026-11-16: no `.env` in `/media/drive0`, `/media` or `/` for `dotenvy`
  to find). It holds the two sets of binaries, the drill's own `.env` (only `DATABASE_URL=postgres://…@drill-db/…`) and its own
  `config/game.toml`, and is mounted into `drill-run`, which runs as the box's user (`--user "$(id -u):$(id -g)"`, step 7). Every command
  inside runs with a clean environment (`env -i PATH=… HOME=… DATABASE_URL=… SHAIYA_PASSWORD=…`: `bot seed` requires `SHAIYA_PASSWORD`,
  `bot/src/main.rs:26`, and `create_account` reads it or standard input; the live `.env` also sets `EDITOR_EXPORT_FILE`, which would make
  the drill's data editor write the operator's export file).
- **The 0.3.0 binaries**: download `shaiya-afterglow-v0.3.0-linux-x86_64.tar.gz` and its `.sha256` by hand with `curl` from
  `https://github.com/byyako/shaiya-afterglow/releases/download/v0.3.0/` into the drill folder, `sha256sum -c`, untar there. (Or run a
  copy of `fetch-release.sh` placed under `<drill>/tools/`, so that its root is the drill folder.)
- **This build's binaries**: `CARGO_TARGET_DIR=<drill>/target cargo build --release --workspace` as the one cargo command running on the box
  (free memory at least 2 GB first), or a copy of a build the maintainer made. Never a plain `cargo build --release` in the checkout,
  whose `target/release/` is the live game.
- **No `data-editor serve`** in the drill (the live one holds 30890 on the host; inside the network it is not needed either).
- **The guard.** The drill script starts by checking, and refuses to go on otherwise: its working folder is the drill folder, outside
  the checkout, and not on a tmpfs (`findmnt -n -o FSTYPE --target <drill>` is not `tmpfs`); `DATABASE_URL`'s host is `drill-db`;
  `PG_CONTAINER` and `GAME_CONFIG` are unset or point inside the drill; `TEST_DATABASE_URL` (read from the checkout's `.env` by that one
  line, `grep '^TEST_DATABASE_URL='`) has host `127.0.0.1` and port **5434**; the network `afterglow-drill` is internal
  (`docker network inspect -f '{{.Internal}}'` is `true`) and isolated (`docker network inspect -f
  '{{index .Options "com.docker.network.bridge.gateway_mode_ipv4"}}'` is `isolated`); `docker ps` shows the drill's containers on the
  drill network with no published ports. It prints these before step 1. **The probe**, before any drill server starts: from `drill-run`,
  a TCP connect to the network's gateway (`docker network inspect -f '{{(index .IPAM.Config 0).Gateway}}' afterglow-drill`) on 30800
  and on 30810 must **fail** (for example `timeout 3 bash -c '</dev/tcp/<gateway>/30800'` exits non-zero); if either connects, the drill
  stops, since it would be talking to the live servers.

### 8.2 The steps

1. **Make the 0.3.0 database.** The game data comes **from the test database only**, never the live one, with the commands of 8.1
   (`T` is `TEST_DATABASE_URL`, checked by the guard; the files land in the drill folder):

   ```bash
   # check first, read-only, that the test database has the game data
   docker run --rm --network host postgres:16 psql "$T" -Atc \
     "SELECT nspname FROM pg_namespace WHERE nspname IN ('defs','world','original_defs','original_world') ORDER BY 1;
      SELECT count(*) FROM content.imports;"
   docker run --rm --network host postgres:16 pg_dump "$T" -Fc -n defs -n world -n original_defs -n original_world > <drill>/gamedata.dump
   docker run --rm --network host postgres:16 pg_dump "$T" -Fc --data-only -t content.imports > <drill>/imports.dump
   ```

   If the four schemas or the imports are missing, **stop and report** (an M item: the maintainer provides an import or allows one);
   the drill runs no importer. Then start `drill-db` on the drill network and restore in this order: the four schemas
   (`docker exec -i drill-db pg_restore -U postgres -d drill --no-owner --no-privileges < <drill>/gamedata.dump`); v0.3.0's
   `data-editor content status` inside `drill-run`, which migrates to 0035 (0035 finds `world` and adds `world.item_enchant` only if the
   dump lacks it; 0031 makes `content.imports`); then the imports' rows (`docker exec -i drill-db pg_restore -U postgres -d drill
   --data-only < <drill>/imports.dump`).
2. **Fill it as an operator of 0.3.0 would**, inside `drill-run`: v0.3.0's `servers add 1 drill 127.0.0.1`, `create_account` (one GM
   account); v0.3.0's login and game servers started on 30800 and 30810; this build's `bot seed --count 2` (it writes accounts, factions,
   characters with their starting items, skills and quick slots straight into the database: tables unchanged since 0.3.0, 0036 only adds
   `character_pets`), and `bot probe 127.0.0.1:30800 <user> <password> 1 create <name>` for one more character through the servers (a
   client: the protocol is the same); then, with the servers stopped, SQL on the drill URL gives the characters an item in the bags, an item
   and gold in the warehouse, a friend, a quest row and a guild. The bot cannot pick up items or use the warehouse yet (those are A7's
   scenarios). Then v0.3.0's `data-editor ext install` of `kill-boost` and of the scripted `welcome` from the v0.3.0 tarball's
   `extensions/`, one edit (a drop chance, `draft add set mob_drop 2/1 droprate …`, `apply-draft -m "drill edit"`: the message is required,
   `data-editor/src/main.rs:139`), one setting override (`market_maps`), one rule value, one script value (`content.script_values` by SQL);
   a drill `config/game.toml` with three settings (one of them `log`, if D4 is taken), one `[rules.*]` and one `[ext.welcome]` table. Start
   and stop the game server once more so that it has read everything.
3. **Back up.** `docker exec drill-db pg_dump -U postgres -Fc drill > <drill>/before.dump` (the downgrade's restore point) and a row count
   and `md5` per table (`data-editor content hashes`, plus the `public` tables).
4. **Upgrade.** This build's `data-editor content status` (migrates to the last migration), then `game-server config` (resolves the 0.3.0
   file and layers: renamed settings warn, nothing fails), then the login and game servers.
5. **Check**, which also proves that 0.3.0's saved formats (section 4.8) still read: `_sqlx_migrations` holds every migration, all
   successful, with the files' checksums; the `public` row counts and hashes equal step 3's except tables a migration changed;
   `data-editor content check` names no row changed by hand; `ext list` and `ext show` read both manifests; `game-server config` and
   `game-server rules` show the extension's and the editor's layers; `data-editor history`, `show` and `export` read the edit; `bot probe`
   logs in with the same accounts and lists the characters; SQL finds the items, the gold, the friend, the guild; `console 1 reload`
   succeeds and `console 1 scripts` shows `welcome` running with its stored value.
6. **The downgrade.** Start v0.3.0's `data-editor` against the upgraded database: it is expected to refuse (sqlx refuses a database with
   migrations it does not have, its default); record the message. Restore step 3's dump into a second drill database (`docker exec drill-db
   createdb -U postgres drill_restore`, then `docker exec -i drill-db pg_restore -U postgres -d drill_restore < <drill>/before.dump`) and
   start v0.3.0's game server on it: it works. That is the downgrade: restore the backup taken before the upgrade.
7. **Clean up.** Stop the drill's servers, remove both containers and the network, delete the drill folder. `drill-run` runs as the
   box's user (`docker run --user "$(id -u):$(id -g)" …`), so everything it writes in the mounted drill folder is that user's and the
   folder deletes without `sudo`; `drill-db` keeps its data in its own container storage, not in the folder.

**The setup's upgrade step.** The plan's row for A3 says "the migrations and the setup's upgrade step". From 0.3.0 nothing that
`tools/setup.sh` does is needed: it imports nothing new (the imports are recorded and skipped), installs no extension unless told, and
keeps `config/game.toml`; the migrations do the rest. So `docs/server/upgrade.md` says "running `tools/setup.sh` again is not needed from
0.3.0, and does no harm", and the drill proves the first half with step 5's clean `content check`. Drilling a re-run of `setup.sh` itself
would need docker inside the drill (it starts PostgreSQL through `compose.yaml`) and its own `PG_CONTAINER`, `PG_VOLUME`, `PG_PORT` and
`COMPOSE_PROJECT_NAME` in a separate git worktree: that belongs to A5's container drill, if the maintainer wants it (D22).

### 8.3 What `docs/server/upgrade.md` says

The order (back up the `public`, `edits` and `content` schemas and the game data; stop the game server, then the login server; install
**all** the binaries together, since each one migrates at start and an older one refuses a newer database; start the login server, then
the game server); what the first start prints (renamed settings, extensions written for another server version); that re-running the setup
is not needed from 0.3.0; the upgrade from 0.3.0 step by step as the drill ran it; and the downgrade (restore, nothing else).

### 8.4 Risks

| risk | answer |
|---|---|
| A drill tool or binary reads the live `.env`, `config/game.toml`, `target/release` or container | 8.1's rules: no checkout tool, the drill folder outside the checkout, a clean environment, the guard |
| A drill client reaches the live server | Everything runs inside the drill network, nothing published, the bot inside `drill-run` |
| The box's memory (7.6 GB, the game running) | One PostgreSQL container, one server pair, the build (if any) alone; `free -m` at least 2 GB before each step |
| Game data for the drill database | From the test database only, else stop and report |
| A dump or a query reaches the live database | No `docker exec` into `$PG_CONTAINER` or `newshaiya-postgres`; the test database by URL from a throwaway `postgres:16` container; the guard checks the URL's port is 5434 |
| The build fills memory | The drill folder is on disk (`/media/drive0`), not on the `/tmp` tmpfs; the guard checks |
| This build's `bot seed` against a 0.3.0 schema | It writes `accounts`, `account_factions`, `characters`, `character_items`, `character_skills`, `character_quick_slots` (`bot/src/seed.rs:601-732`), unchanged since 0.3.0; if it fails, the characters are made only through `bot probe … create` |
| Host-built binaries in the container | The container uses the host's Debian release; else build inside it |

## 9. The maintainer's decisions (M6)

| # | decision | recommendation |
|---|---|---|
| D1 | **What a frozen setting means.** The name read for all of 1.x; the default kept, except corrected to the original's documented value as a game-behaviour fix with a changelog line; ranges may widen, never narrow; the kind kept; `game-server config` keeps its subcommands and the `name = value  # layer` line | Yes, as section 1 |
| D2 | **The deprecation period** of a renamed name | The old name works, with a warning, for all of 1.x; removed no earlier than 2.0 |
| D3 | `stats_every` → `stats_secs` (never released) | Yes, before the 0.4.0 tag, with `stats_every` still read with the warning (the box's own docs and possibly its file use it) |
| D4 | `log` → `game_log` | Yes, `log` read with the warning |
| D5 | `market_maps` → `personal_shop_maps` (and its rule `setting.personal_shop_maps`) | Yes, `market_maps` read with the warning |
| D6 | The login server's per-address lockout trio (`LOGIN_FAILURE_LIMIT`, `LOGIN_FAILURE_WINDOW_SECS`, `LOGIN_LOCKOUT_SECS`) | Keep the names |
| D7 | `NEWSHAIYA_PASSWORD`, `NEWSHAIYA_PSQL` (read silently today; renamed in 0.2.0) | Remove at 1.0 with a "Removed" changelog line; keep reading the old export format name |
| D8 | `kill_boost_skills` and `ranking_times` | Keep both, frozen; reword `ranking_times`'s doc line |
| D9 | **The schema** of `public`, `content`, `edits` | Released migration files byte-frozen; the schema additive-only in 1.x (no drop, rename or narrowing of a column, constraint, index or sequence) |
| D10 | **The imported schemas** (`defs`, `world`, `original_*`, `client`) | Not frozen as files (a change is an upgrade step with a re-import, in the changelog); the column names that `rows.toml` (`defs.items`, `defs.skills`, `defs.mob_items`) and the data editor's targets (D19) name are frozen |
| D11 | **The pets' parts in the core** (effects `capture`, `pet_egg`; rule points `capture`, `pet`; `[ids] monsters`; `[[monster_look]]`; `character_pets`), although pets are not core | Freeze them with the rest: the `pets` extension already depends on them, and an "experimental" corner would weaken the promise |
| D12 | The script point name `pvp_death` | Keep |
| D13 | **Not frozen:** the default refusal texts (`rules/parse.rs:92-104`), the `stats` line's fields, the sandbox's limits | Not frozen; the limits may rise, never fall |
| D14 | **The extensions' `server` range after 1.0.** All ten manifests of `../shaiya-afterglow-extensions` say `server = ">=0.4.0, <0.5.0"`, so `ext check`, `install` and `upgrade` will refuse every one of them on 1.0.0 | Extensions written for the frozen API say `>=1.0.0, <2.0.0`; the extensions repository publishes a release with those ranges together with the 1.0.0 tag (an M1 follow-up) |
| D15 | **Operator commands** (section 4.9: `tools/setup.sh` and its flags, the three run scripts, `fetch-release.sh`, `restore_backups.sh`, `patch_client_ip.py`, `game-server`, `data-editor`, `servers`, `create_account`, `mall`, the console words) | Freeze their names and arguments (additions allowed), checked by `stability_commands_match_the_snapshot`; not their output. Not frozen: the `bot` command line and the data editor's HTTP API |
| D16 | **The edits export file** (`shaiya-afterglow-edits`, version 1) | 1.x reads every version-1 file |
| D17 | Unknown `LOGIN_…`/`EDITOR_…` variables | A warning at start, not a stop |
| D18 | **The defaults that differ from the original** (`check_ip`, `smooth_chase`, `mini_game`, `kick_notice_secs`, `handshake_wait_secs`, the audit limits `max_per_ip`, `connects_per_minute`, `write_timeout_secs`, `outbox_limit`, `chat_per_sec`, `packets_per_sec`, and the `LOGIN_` limits) | Freeze them as they are; each is in `docs/server/deviations.md` |
| D19 | **The data editor's edit vocabulary** (section 4.7: the 12 targets, their key formats, their fields) | Frozen: an operator's edits are kept by these names and replayed after every import; additions allowed |
| D20 | **The client patch ledger** (`content.client_patches`, `content.client_patch_files`; patch numbers from 109) | The ledger frozen as data (1.x reads it, a number is never reused, numbering continues); `tools/sdata/client_patch.py` itself not frozen (a developer's tool) |
| D21 | **The save formats inside the database** (section 4.8) | Frozen for reading: every row a 1.0 server wrote stays readable by 1.x; a format may gain fields, never lose or change one |
| D22 | **The setup's upgrade step** | Not part of the upgrade from 0.3.0 (8.2); a re-run of `setup.sh` on an existing install is drilled in A5's container, if wanted |

### 9.1 For the maintainer to do (not decisions)

- After A2, if D3, D4 or D5 is taken: rename `stats_every`, `log` and `market_maps` in the box's own `config/game.toml` (and in the data
  editor's overrides, if any); until then the server starts and warns. No agent edits that file.
- With the 1.0.0 tag: the extensions repository's release with the new `server` ranges (D14).
