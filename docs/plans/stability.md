# The stability freeze (1.0.0 piece A1): the inventory and the spec

**Status: spec, 2026-11-16; waits for the maintainer's decisions (section 9, item M6 of `docs/plans/1.0.0.md`).** Gate G6 of the 1.0.0
plan. The maintainer agreed (plan section 8, decision 4) that from 1.0.0 three things stop breaking: the **setting names and defaults**, the
**released database migrations**, and the **extension API**. Not frozen: game-behaviour fixes, packet internals, log text. A renamed
setting keeps its old name, with a warning, for a deprecation period.

This page lists what exists today, read from the code (where the docs disagree, the code is right and the doc is listed in section 6),
proposes what is frozen as it is, what is cleaned up once before the freeze, and what stays free; then it specifies the freeze checks
(piece A2) and the upgrade drill (piece A3). Every choice that is the maintainer's is marked **MAINTAINER DECISION** with a recommendation
and collected in section 9. Line numbers are of `main` at `9a527bb`.

## 1. What "frozen" means (the contract proposed)

| part | frozen from 1.0.0 means | may still happen in 1.x |
|---|---|---|
| a setting (file key or environment variable) | the name is accepted for all of 1.x; its default stays; a value valid in 1.0 stays valid (a range may widen, never narrow); its kind (flag, number, text) stays | new settings (default: the original's behaviour); a rename with the old name still read and a warning (section 1.1); a default corrected to the original's documented value, as a game-behaviour fix with a changelog line (D1) |
| `game-server config` | the subcommands `config`, `config --example`, `rules`, `rules --check [file]`; each output line is `name = value` valid TOML followed by `# <layer>` | the column widths, the comment's wording after the layer, new lines for new settings |
| a released migration | its file byte for byte (sqlx stores a checksum of each applied file and refuses to start on a mismatch, so a comment edit already breaks every database) | new migrations, numbered after the last |
| the schema the migrations build (`public`, `content`, `edits`) | additive only: no table or column of a released migration is dropped, renamed or narrowed (D9) | new tables, new columns with a default or nullable, new indexes, widened checks |
| the extension API | `extension.toml` format 1, `rows.toml`, the rule types, points and keys, the item effects and skill abilities with their parameters and defaults, Lua API 1 (`game.*`, the player handle, the events and points, the sandbox's libraries) | additions (a new effect, rule type, key, function, optional argument); a breaking change only as format 2 or API 2, with the old one still served |
| not frozen | game behaviour (fixes, the original's behaviour recreated), packets and the protocol's internals, log lines and the `stats` line's fields, player-visible default texts, sandbox limits upward (D13), developer tools (`tools/` other than the setup, the bot, the test variables) | anything, with a changelog line where an operator would notice |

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

**MAINTAINER DECISION D2 (the deprecation period).** Recommendation: an old name works, with the warning, **for all of 1.x** and is removed
no earlier than 2.0. A shorter period ("two minor releases") would make the removal itself a breaking change inside 1.x, which the freeze
is meant to rule out.

## 2. Settings

### 2.1 The game server's file settings (44)

The registry is `config::SETTINGS` (`crates/game-server/src/config.rs:156-387`); any other key is refused (`read_file`, line 691), every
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

(The same names were `GAME_<NAME>` environment variables in 0.1.0 and 0.2.0; 0.3.0 moved them to the file and refuses the old variables
with the lines to paste, `config.rs:548-570`.)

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
column name so that they survive a re-import. See D10.

## 4. The extension API

### 4.1 `extension.toml` (format 1)

Parsed by `data-editor/src/ext/manifest.rs` (`FORMAT = 1` at line 11; a higher format is refused with "needs a newer data-editor", line
138); unknown keys are refused at every level (`only_keys`, line 101).

| part | keys | where | first released |
|---|---|---|---|
| top level | `format`, `name` (`^[a-z][a-z0-9-]{1,39}$`), `version` (semver), `title`, `description` (required); `authors`, `license` (read, not stored apart); `server` (a version range); `ids`, `settings`, `rules`, `api`, `scripts`, `options`, `client` | `manifest.rs:143-175` | 0.3.0; `server` 0.4.0 |
| `[ids]` | `items`, `skills`, `monsters` (ranges as text) | `:178-193` | 0.3.0; `monsters` 0.4.0 |
| `[settings]` | any game setting (section 2.1), value as the file takes it | `:195-200` | 0.3.0 |
| `[rules.<name>]` | a rule (section 4.3), named `<extension>/<name>` in force | `:202-208` | 0.3.0 |
| `api`, `scripts` | `api` a whole number from 1 (this server: 1, `script/mod.rs:40`); `scripts` 1 to 64 paths `^[a-z0-9_-]+(/[a-z0-9_-]+)*\.lua$`, 256 KiB each, 1 MiB together; each needs the other | `:255-307`, limits `:13-16` | 0.3.0 |
| `[options.<key>]` | key `^[a-z][a-z0-9_]{0,39}$`, at most 64; spec keys `type`, `default` (required), `doc`, `min`, `max`; types `string`, `integer`, `float`, `boolean`, `maps`, `strings`, `integers`; only with `scripts` | `:288-310`, `game-server/src/script/options.rs:25`, `:72` | 0.3.0 |
| `[client]` | `features` (strings), `art` (a list of `{ member, file }`, the file inside the folder) | `:212-232` | 0.3.0 |
| the folder | `extension.toml`, `rows.toml` and other rows files, `migrations/NNNN_<what>.sql` (numbered without gaps, in the extension's own schema `ext_<name>`, checksummed in `content.ext_migrations`), the script files, the art files | `data-editor/src/ext/ops.rs:107-210`, `manifest.rs:59` | 0.3.0 |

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

### 4.6 Counts

44 file settings; 24 operator environment variables of the binaries (3 `GAME_`, 18 `LOGIN_`, 3 `EDITOR_`) besides `DATABASE_URL`,
`RUST_LOG`, `SHAIYA_PASSWORD`; 36 migrations (35 released); 6 rule types and 11 rule points (7 a `deny` names); 5 item effects and 1 skill
ability; Lua API 1 with 24 `game.*` functions, 3 `game.*` values, 21 player methods, 8 events and 8 points.

## 5. Candidate cleanups before the freeze (done once, in A2's first step)

| # | candidate | finding | recommendation |
|---|---|---|---|
| C1 | `stats_every` | the only duration not named `_secs` (`config.rs:202`); **never released** (added for 0.4.0) | **MAINTAINER DECISION D3.** Rename to `stats_secs` (as `heartbeat_secs`, also an interval) before the 0.4.0 tag, without an alias since no release had it; the changelog's 0.4.0 entry and `docs/plans/test-bots.md` follow |
| C2 | `log` | the most generic key in the file: `log = false` reads as "no logging", but it turns off the game log only (`config.rs:261`; the field is already `game_log`) | **MAINTAINER DECISION D4.** Rename to `game_log`, `log` read with the warning (section 1.1); keep `chat_log` and `log_days` (the latter covers both logs) |
| C3 | `market_maps` | about the **personal shop** (it makes `deny personal_shop`, `rules/resolve.rs:121`), while "market" is the auction house everywhere else (`0025_market.sql`, `market_pass`) | **MAINTAINER DECISION D5.** Rename to `personal_shop_maps`, `market_maps` read with the warning; the rule it makes becomes `setting.personal_shop_maps` |
| C4 | `LOGIN_FAILURE_LIMIT`, `LOGIN_FAILURE_WINDOW_SECS`, `LOGIN_LOCKOUT_SECS` | the per-address trio does not follow the pair and account trios (`LOGIN_PAIR_FAILURES`, `…_WINDOW_SECS`, `…_LOCKOUT_SECS`) | **MAINTAINER DECISION D6.** Keep: rarely set, clear in the docs' grouped row, and a rename would carry two names through 1.x |
| C5 | `NEWSHAIYA_PASSWORD`, `NEWSHAIYA_PSQL` | old names from before 0.2.0, read **silently** (`create_account.rs:21`, `tools/dbconn.py:83`, `tools/dbconn.sh`), unlike the freeze's "with a warning" | **MAINTAINER DECISION D7.** Remove at 1.0 with a "Removed" changelog line (renamed two releases ago); keep reading the old export format name `newshaiya-edits` (`data-editor/src/export.rs:18`), which is data, not a setting |
| C6 | `kill_boost_skills` | a shorthand that the Kill Boost Stones 1.1.0 no longer use (they carry abilities), kept "for a skill an extension does not own" | **MAINTAINER DECISION D8.** Keep, frozen: cheap, documented, tested |
| C7 | `ranking_times` | called "a test override" in its own documentation (`config.rs:325`, `settings.md`) | Part of **D8.** Keep, frozen; reword its doc line as an operator's override (the battle's times), which it is |
| C8 | unknown `LOGIN_…`/`EDITOR_…` variables | ignored silently, while a stray `GAME_` stops the game server | **MAINTAINER DECISION D17.** A warning at start naming the variable (not a stop: a variable of another program may share the prefix) |
| C9 | the environment variables read through inline closures | `login-server/src/config.rs:32-54` and `data-editor/src/main.rs:95`, `:206-208` have no list a test can read | Not a decision: A2 moves each into a `pub const` table (name, default) that the reader uses, as `config::SETTINGS` does |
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
| `docs/server/scripts.md` line 8 | "this page may change in the next releases" | API 1 is stable (link to `docs/server/stability.md`) |
| `docs/server/rules.md`, `effects.md`, `pets.md` | no stability statement | one line each, as above |

## 7. Build: piece A2, the freeze checks

**Goal.** A test fails when a frozen name, default, migration or extension API name changes, and when a new one appears without the
changelog saying so. Output: the cleanups of section 5 (as decided), the tests below, snapshot files, and `docs/server/stability.md`
(the operator's page: what is stable, what is not, how renames work, what a 2.0 would be). No server, database or config of the box is
touched; the PostgreSQL test uses `TEST_DATABASE_URL`.

### 7.1 The snapshot files

In `tests/stability/` at the repository root, next to `tests/fixtures/`. Plain text, one entry a line, sorted, each with the release it
first appeared in:

| file | a line |
|---|---|
| `settings.txt` | `check_ip = true  # 0.3.0` (the name, the default as `game-server config --example` writes it, since) |
| `environment.txt` | `login-server LOGIN_BIND = 0.0.0.0:30800  # 0.1.0` (binary, variable, default, since) |
| `migrations.txt` | `0001_accounts.sql 9f…  # 0.1.0` (file, SHA-256 of the bytes, since); only released migrations |
| `schema.txt` | `public.characters.fallen_at timestamptz null  # 0.1.0` (schema, table, column, type, nullability, since) for `public`, `content`, `edits` |
| `extension-api.txt` | `rule-type deny  # 0.3.0`, `rule-key deny point`, `rule-point capture  # 0.4.0`, `effect capture below = 30`, `lua game.spawn`, `lua-handle teleport`, `lua-event login`, `lua-point pvp_death`, `manifest-key server  # 0.4.0`, `rows-key item effect`, `option-type maps`, `format 1`, `api 1`, `export shaiya-afterglow-edits 1` |
| `renamed.txt` | `setting log -> game_log  # 0.4.0` (kind, old, new, since): the old names that must still be read |

The "since" of today's entries is computed once from the tags (sections 2 to 4 give it). Before the 0.4.0 tag, entries first released in
0.4.0 say `0.4.0`.

### 7.2 The tests (by name)

| test | crate, file | checks |
|---|---|---|
| `stability_settings_match_the_snapshot` | `game-server`, `tests/stability.rs` | `config::SETTINGS` against `settings.txt`: no line removed or changed; a new line only with `since` = this build's release (`version::running()`) |
| `stability_renamed_settings_still_resolve` | same | every `renamed.txt` setting: the old name in a file, an extension layer and an editor layer resolves to the new one with a warning; both names in one file is an error; `GAME_<OLD>` prints the new name |
| `stability_every_setting_is_documented` | same | each `SETTINGS` name and default is in the table of `docs/server/settings.md` and in `config/game.toml.example` (the existing `the_example_is_the_committed_file_and_reads_as_nothing_set`, `config.rs:1389`, keeps the example current) |
| `stability_every_environment_variable_is_listed` | same | every `env::var("…")` and `env::var_os("…")` in `crates/*/src/**/*.rs` is in `environment.txt` or in a short allowlist of test variables, and every `environment.txt` name is in `docs/server/settings.md` |
| `stability_login_variables_match_the_snapshot` | `login-server`, `src/config.rs` tests | the new `pub const` table of `LOGIN_*` against `environment.txt` |
| `stability_editor_variables_match_the_snapshot` | `data-editor`, `tests/stability.rs` | the new `pub const` table of `EDITOR_*` against `environment.txt` |
| `stability_released_migrations_are_unchanged` | `game-server`, `tests/stability.rs` | every `migrations.txt` file exists with the same SHA-256; no gap in the numbers; a file not listed has a higher number than every listed one |
| `stability_schema_is_additive` | `game-server`, `tests/postgres.rs` (needs `TEST_DATABASE_URL`, skips without) | after the migrations in a throwaway schema, `information_schema.columns` of `public`, `content`, `edits` against `schema.txt`: every line still there with the same type and nullability (a widening from not null to null allowed); a new column only with `since` = this release |
| `stability_rules_and_effects_match_the_snapshot` | `game-server`, `tests/stability.rs` | rule types, points, deny points, scope and type keys; effect and ability types with their parameters and defaults; against `extension-api.txt` |
| `stability_lua_api_matches_the_snapshot` | same | a dry-run Lua state (as `ext check` makes) lists the keys of `game` and of the handle's methods, the event and point names and the sandbox's globals; `API_VERSION`; against `extension-api.txt` |
| `stability_manifest_and_rows_match_the_snapshot` | `data-editor`, `tests/stability.rs` | the manifest's keys at each level, option types and spec keys, the rows files' entry kinds and keys, the extendable tables and their locked columns, `FORMAT`, the export file's format and version |
| `stability_new_entries_are_in_the_changelog` | `game-server`, `tests/stability.rs` | every snapshot line whose `since` is this build's release is named (in backticks) in the first section of `CHANGELOG.md` (`## <version> (unreleased)`); every `renamed.txt` line of this release is under a "Renamed" heading there |

The lists the parsers already use become `pub const`s that the snapshot tests read (the manifest's `only_keys` arrays, the rule types' own
keys and scope keys, each effect's parameter names, the rows entry keys, the environment tables of C9): one list in the code, never a
second copy in the test. A test that needs an opinion (does this key belong to the API?) reads the const, not the source text.

**Updating a snapshot.** `STABILITY_WRITE=1 cargo test -p <crate> --test stability` appends the new entries with `since` = this release
and refuses to rewrite or drop an existing line; the developer then adds the changelog line. A frozen line can only change by hand, and the
reviewer refuses that diff unless the line's `since` is this release (an entry not yet released).

**At a release** (`docs/plans/release.md` and A4's checklist): the migrations added since the last tag are appended to `migrations.txt`
before the tag; `release.yml` gains a step that fails when a file of `db/migrations/` is not in `migrations.txt`.

### 7.3 Order inside A2

1. The cleanups the maintainer accepted (section 5), with their changelog lines and the docs of section 6. The rename mechanism of
   section 1.1 comes first if any rename is accepted.
2. The `pub const` lists (C9 and the parsers' lists), with no change of behaviour.
3. The snapshot files and the tests; `docs/server/stability.md`.

A2 lands before A4, so its cleanups ship in 0.4.0.

### 7.4 The reviewer's checklist

- [ ] `git diff --stat` touches no released migration (`db/migrations/0001` to `0035`, and `0036` after the 0.4.0 tag).
- [ ] Every line of `tests/stability/*.txt` was produced by `STABILITY_WRITE=1`, not typed; spot-check five against the code.
- [ ] No snapshot line with an older `since` differs from what sections 2 to 4 of this page list.
- [ ] Each accepted rename: the old name works in all four layers and as `GAME_<OLD>`, with a warning naming the place; the data editor
      refuses to write the old name; `game-server config` prints the new one; the changelog names both.
- [ ] Remove a setting from `SETTINGS` locally, rename a rule type, change one byte of `0001_accounts.sql`: each makes its test fail
      with a message that says what to do (the reviewer runs these three, then restores).
- [ ] `stability_schema_is_additive` ran against `TEST_DATABASE_URL` (not skipped) and never against `DATABASE_URL`.
- [ ] `docs/server/settings.md`, `scripts.md`, `rules.md`, `effects.md` carry the stability line; `python3 tools/check_links.py` clean.
- [ ] fmt and clippy clean; the commits are local, no trailer.

### 7.5 Risks

| risk | answer |
|---|---|
| Snapshot churn makes developers bless without thinking | Only names, defaults and hashes are snapshotted, never the doc lines; the write mode cannot rewrite a frozen line |
| The changelog check is fragile on its heading | One regex, `^## (\d+\.\d+\.\d+) \(unreleased\)`, documented in `docs/server/stability.md`; the test says which heading it looked for |
| The source scan of `env::var` misses a variable read another way (`dotenvy::var`, a macro) | The scan also matches `var_os` and `dotenvy::var`; the C9 tables make the main readers explicit |
| A Lua dry-run state in an integration test needs internals | Add one `pub fn script::api_names()` that builds the state as `ext check` does and returns the sorted names |
| The schema test depends on PostgreSQL | It skips without `TEST_DATABASE_URL` like the others; CI has PostgreSQL (`.github/workflows/ci.yml`) and runs it |
| `0036` is frozen only from the tag | `migrations.txt` lists it with `since 0.4.0`; until the tag the test treats a `since` equal to this release as editable |

## 8. Build: piece A3, the upgrade drill from v0.3.0

**Goal.** A database made by the 0.3.0 release, holding a little of everything, upgraded by this build's binaries; the drill written as a
script and run; `docs/server/upgrade.md` written from it. The downgrade stated.

### 8.1 Where it runs (and what it must never touch)

- A **scratch database** on the test server (`TEST_DATABASE_URL`, port 5434): `CREATE DATABASE afterglow_upgrade_drill`, dropped at the
  end (a throwaway `postgres:16` container on `127.0.0.1:5440` if creating a database there is refused). Never `DATABASE_URL`
  (`newshaiya`), never the box's `.env`.
- A **drill folder** outside the checkout (for example `/tmp/afterglow-drill-<pid>/`) holding the v0.3.0 binaries, this build's binaries,
  its own `.env` (the scratch URL only) and its own `config/game.toml`. Every binary runs with that folder as its working directory and
  with a clean environment (`env -i PATH=… HOME=… DATABASE_URL=<scratch> …`): the servers read `.env` and `config/game.toml` from the
  working directory, so a binary started in the checkout would read the live game's files. Memory note "dbconn.sh env sticks": no tool
  of the checkout (`tools/dbconn.sh`, `tools/setup.sh`) is sourced in the drill's shell.
- Servers of the drill bind `127.0.0.1:31800` (login) and `127.0.0.1:31810` (game), never 30800 or 30810.
- The v0.3.0 binaries come from `tools/fetch-release.sh --keep <drill>/v0.3.0 v0.3.0` (no build). Only if that release cannot be
  downloaded: a `git worktree` of `v0.3.0` built with its own `CARGO_TARGET_DIR`, as the one cargo command running on the box.

### 8.2 The steps

1. **Make the 0.3.0 database.** v0.3.0's `data-editor` (it migrates to 0035 at its connect). Game data: copy `defs`, `world`,
   `original_defs`, `original_world` and `content.imports` from the test database when it has them (check first with a read-only query
   on `TEST_DATABASE_URL`); otherwise import from the operator's original files with v0.3.0's importers pointed at the scratch URL.
2. **Fill it as an operator of 0.3.0 would.** v0.3.0's `servers add`, `create_account` (two accounts); its game server started on the
   drill ports, and this build's `bot` (a client, the protocol is the same) entering, moving, picking up an item, putting gold in the
   warehouse and leaving, so the player tables hold real rows; v0.3.0's `data-editor ext install` of `kill-boost` and of a scripted
   extension (`welcome`) from the v0.3.0 tarball, one data editor edit (a drop chance), one setting override (`market_maps`), one rule
   value, one script value; a `config/game.toml` with three settings, one `[rules.*]` and one `[ext.*]` table. Stop the servers.
3. **Back up.** `pg_dump -Fc` of the scratch database (the downgrade's restore point) and a row count and `md5` per table
   (`data-editor content hashes`, plus the `public` tables).
4. **Upgrade.** Stop nothing else; start this build's `data-editor content status` (migrates to the last migration), then
   `game-server config` (resolves the 0.3.0 file and layers: renamed settings warn, nothing fails), then the game and login servers on the
   drill ports.
5. **Check.** `_sqlx_migrations` holds every migration, all `success`, with the checksums of the files; the `public` row counts and hashes
   equal step 3's except tables a migration changed; `data-editor content check` names no row changed by hand; `ext list` shows both
   extensions (marked `needs server …` only if their range leaves this build out); the bot logs in with the same account, finds its
   character, item and gold, and relogs; `console 1 reload` succeeds and `scripts` shows `welcome` running.
6. **The downgrade.** Start v0.3.0's `data-editor` against the upgraded database: it is expected to refuse (sqlx refuses a database with
   migrations it does not have, its default); record the message. Restore step 3's dump into a second scratch database and start v0.3.0's
   game server on it: it works. That is the downgrade: restore the backup taken before the upgrade.
7. **Clean up.** Stop the drill's servers, drop the scratch databases (or remove the container), delete the drill folder.

### 8.3 What `docs/server/upgrade.md` says

The order (back up the `public`, `edits`, `content` schemas and the game data; stop the game server, then the login server; install
**all** the binaries together, since each one migrates at start and an older one refuses a newer database; start the login server, then
the game server); what the first start prints (renamed settings, extensions written for another server version); the upgrade from 0.3.0
step by step as the drill ran it; and the downgrade (restore, nothing else).

### 8.4 Risks

| risk | answer |
|---|---|
| A drill binary reads the live `.env` or `config/game.toml` | Clean environment and the drill folder as working directory (8.1); the script prints `pwd` and `DATABASE_URL`'s database name before step 1 and stops unless the name is the scratch one |
| The box's memory (7.6 GB, the game running) | No build if the release downloads; one drill server pair; the container fallback only when needed |
| Game data for the scratch database | Copied from the test database, else imported; the drill says which |
| The extensions of 0.3.0 have no `server` range | They load (nothing is checked without the key); the drill installs them from the v0.3.0 tarball, not from `../shaiya-afterglow-extensions` |

## 9. The maintainer's decisions (M6)

| # | decision | recommendation |
|---|---|---|
| D1 | **What a frozen setting means.** The name read for all of 1.x; the default kept, except corrected to the original's documented value as a game-behaviour fix with a changelog line; ranges may widen, never narrow; the kind kept; `game-server config` keeps its subcommands and the `name = value  # layer` line | Yes, as section 1 |
| D2 | **The deprecation period** of a renamed name | The old name works, with a warning, for all of 1.x; removed no earlier than 2.0 |
| D3 | `stats_every` → `stats_secs` (never released) | Yes, before the 0.4.0 tag, no alias |
| D4 | `log` → `game_log` | Yes, `log` read with the warning |
| D5 | `market_maps` → `personal_shop_maps` (and its rule `setting.personal_shop_maps`) | Yes, `market_maps` read with the warning |
| D6 | The login server's per-address lockout trio (`LOGIN_FAILURE_LIMIT`, `LOGIN_FAILURE_WINDOW_SECS`, `LOGIN_LOCKOUT_SECS`) | Keep the names |
| D7 | `NEWSHAIYA_PASSWORD`, `NEWSHAIYA_PSQL` (read silently today) | Remove at 1.0 with a "Removed" changelog line; keep reading the old export format name |
| D8 | `kill_boost_skills` and `ranking_times` | Keep both, frozen; reword `ranking_times`'s doc line |
| D9 | **The schema** of `public`, `content`, `edits` | Released migration files byte-frozen; the schema additive-only in 1.x (no drop, rename or narrowing) |
| D10 | **The imported schemas** (`defs`, `world`, `original_*`, `client`) | Not frozen as files (a change is an upgrade step with a re-import, in the changelog); the column names of `defs.items`, `defs.skills`, `defs.mob_items` frozen, since `rows.toml` and the edits name them |
| D11 | **The pets' parts in the core** (effects `capture`, `pet_egg`; rule points `capture`, `pet`; `[ids] monsters`; `[[monster_look]]`; `character_pets`), although pets are not core | Freeze them with the rest: the `pets` extension already depends on them, and an "experimental" corner would weaken the promise |
| D12 | The script point name `pvp_death` | Keep |
| D13 | **Not frozen:** the default refusal texts (`rules/parse.rs:92-104`), the `stats` line's fields, the sandbox's limits | Not frozen; the limits may rise, never fall |
| D14 | **The extensions' `server` range after 1.0.** All ten manifests of `../shaiya-afterglow-extensions` say `server = ">=0.4.0, <0.5.0"`, so `ext check`, `install` and `upgrade` will refuse every one of them on 1.0.0 | Extensions written for the frozen API say `>=1.0.0, <2.0.0`; the extensions repository publishes a release with those ranges together with the 1.0.0 tag (an M1 follow-up) |
| D15 | **Operator commands** (the binaries' subcommands, `console` words, the data editor's target names) | Freeze the commands the README and `docs/server/deploy.md` teach (names and arguments), not their output |
| D16 | **The edits export file** (`shaiya-afterglow-edits`, version 1) | 1.x reads every version-1 file |
| D17 | Unknown `LOGIN_…`/`EDITOR_…` variables | A warning at start, not a stop |
| D18 | **The defaults that differ from the original** (`check_ip`, `smooth_chase`, `mini_game`, `kick_notice_secs`, `handshake_wait_secs`, the audit limits `max_per_ip`, `connects_per_minute`, `write_timeout_secs`, `outbox_limit`, `chat_per_sec`, `packets_per_sec`, and the `LOGIN_` limits) | Freeze them as they are; each is in `docs/server/deviations.md` |
