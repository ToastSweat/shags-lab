**Final documentation-only closeout · Feature development finished · No client mods**

[Phase notes](Phase_Completion_Notes.md) · [Operator reference](PGN%20Operator%20Reference%20-%20Website,%20Discord.md) · [Function index](Function_Index.md)

[TOC]

## Release boundary and authority

Documentation-only closeout of the accepted working tree at `C:/PGN/staging/phase4-shortcodes-dev`. The checkpoint is `0f3746679fa46d83bd2613a5a0982af2caf0e5bd` plus accepted uncommitted Phases 5–8; do not reset, clean, replace or infer delivered scope from HEAD alone. The parent read-only acceptance receipt verifies 2,134/2,134 pinned members with no failures. This source-byte check is not a fresh application-health or installed-state check. [T1]

Phases 5–8 are accepted/live according to the canonical activation and subsequent resolution records; Phase9 remains deferred, Phase10 research is closed without custom-class implementation, and Phases11–12 are unstarted. The project owner calls the release done. No required or optional client mods, per-player weapon/native-hook delivery, or future-phase implementation is part of this handoff. [T2]

The Phase8 source checkpoint and economy README retain historical “not deployed”/adapter-blocked wording. Current source contains the real normal adapter, and later activation verifies its installation. The December 4, 2026 Coin Flip activation initially retained a pre-existing challenge hold; Calendar_Challenge_Record_Resolution reports RESOLVED_VERIFIED at December 5, 2026 04:17 UTC, superseding that hold without erasing the earlier failure. Do not replay deployment, migration, correction or registration. [T3] [T4] [T5]

Commands below describe source contracts or future separately authorized application verification. No application/maintenance command below was executed by this documentation task. No runtime configuration, credentials, database/player data, live API, game, native build, service, VM or network was accessed. The persisted inventories and their verification are static documentation artifacts, not synthetic API receipts.

## 1. Components and dataflow

```text
Admin-managed game/stat persistence (vendor-owned SQLite; PGN READ ONLY)
    -> manual recorded admission -> recorded.sqlite (PGN source-row UUIDs/facts/holds)
         -> manual XP processing -> progression.sqlite (XP, ownership, nickname actions)
         -> manual badge processing -> achievements.sqlite (distinct-match milestones)
         -> manual credit processing -> economy.sqlite (credits, frames, Coin Flip rounds)
Admin original UTC game-end recognition -> private durable outbox
    -> explicit challenge ingest + admitted-fact processing -> challenges.sqlite
Discord SDK/owner -> linking RPC -> links.sqlite -> current linked-self authority
Public static Svelte page -> same-origin PHP read-only UUID projections
Bridge -> fixed private PHP children; bounded envelopes; no public maintenance dispatcher
```

The arrows are dependency/authority boundaries, not an automatic pipeline. `ImportCore` is shared admission policy; `Identity` is a lab-only host and refuses non-synthetic construction. The actual accepted identity directory has three `src` files and two migrations only: no `pgn-recorded`, identity `bin`, or identity `production` directory exists here. Old canonical links describe historical writer release material, not runnable checkout commands. [T6] [T7]

| Component | Delivered code and responsibility | Boundary |
|---|---|---|
| Identity/recorded | namespace/source-row mappings, aliases, immutable receipts/membership/recorded metrics and holds; vendor native READONLY opens [T8] | No person/account proof, no source writes |
| Linking | typed private facade over LinkingEngine; schema3 short-code lifecycle, attestations, status, unlink/relink/recovery [T9] | Trusted SDK context, fixed guild/moderators, shared lease; no game-name authorization |
| Progression | prepare/profile/menu/select/clear; explicit initialize/process; combined XP+active nickname projection [T10] | One policy engine, typed production context, immutable base/unlocks and event-fold selection |
| Badges | independent lifetime milestones, public factories, explicit processing [T11] | Reads admitted ledger, not prior XP as earning truth |
| Challenges | independent calendar projection; explicit ingest/process against private evidence [T12] | Real original Admin notification UTC plus exact admitted membership; not simulation clock |
| Economy/Coin Flip | fictional credits/frame selection and explicit operator assistance/reviews [T13] | Current linked-self or configured moderator; Coin Flip uses same economy balance/store |
| Bridge ownership | real single owner/start/stop, runtime composition and close/hold guards [T14] | No optional module creates another Discord login/executor |
| Process transport | fixed script/argv, bounded child input/output, deadline/abort and real-close ownership [T15] | A timeout or lost reply is not evidence of rollback |
| Website | static Svelte output plus independent PHP projections; no production Node server [T16] | Public UUID reader only, no public earning/mutation/history endpoint |

Managed calendar integration is custom `NotificationClock.cs`, `DurableOutbox.cs`, `ProducerBootstrap.cs` plus the reviewed patched AdminCore/GameHandler/RconClient/SQLHandler sources. Recognition captures original UTC before scheduler queuing, then binds the original event to the closing game; shutdown is a distinct exclusion without a notification timestamp. The patched upstream files are architecture evidence, not vendor-stock function coverage or proof that documentation such as SetClassProperty is a runtime bridge. [T17] [T18] [T19]

## 2. Six PGN store families and schemas

The six project stores are recorded, linking, progression, achievements, challenges and economy. The vendor Admin database is a separate upstream source, not a seventh PGN-owned ledger. Coin Flip migration002 extends economy; it is not a separate balance database. SQLite sidecars belong to each role family and must not alias another role. [T20] [T21]

| Family / fixed filename | Tables defined by accepted schema | Role and lease |
|---|---|---|
| Recorded/identity / `recorded.sqlite` | `seasons`, `sources`, `players`, `source_players`, `aliases`, `receipts`, `holds`, `appearances`, `recorded_policies`, `recorded_seasons`, `recorded_matches`, `recorded_metrics`, `recorded_holds` [T22][T23] | Migration table is initialized by ImportCore; versions1/2 and exact checksums. Tuple mappings, aliases, seasons, immutable receipts/appearances/metrics and append-only source holds. Historical importer shared writer.lock; actual production writer host absent here |
| Linking / `links.sqlite` | `binding`, `claims`, `links`, `confirmations`, `audit`, `receipts`, `short_codes`, `observation_windows` [T24] | user_version3; binding, mutable claim/link/confirmation lifecycle, immutable receipts/audit, lifetime short-code digests and bounded observation-window state. state/writer.lock shared with recorded/progression/economy |
| XP/nicknames / `progression.sqlite` | `progression_metadata`, `xp_events`, `nickname_unlocks`, `nickname_actions` [T25] | schema1; immutable metadata; XP BASE/HOLD/CORRECTION/RESOLUTION events; immutable earned unlocks; append-only nickname actions. state/writer.lock; no nested acquisition |
| Lifetime badges / `achievements.sqlite` | `achievement_metadata`, `contributions`, `badge_holds`, `badge_unlocks` [T26] | schema1; pinned metadata, unique contributions, sticky badge_holds, immutable threshold unlocks. state/achievements-writer.lock |
| Calendar challenges / `challenges.sqlite` | `challenge_metadata`, `evidence`, `exclusions`, `input_files`, `coverage`, `challenge_bindings`, `contributions`, `completions`, `challenge_holds` [T27] | schema1; evidence/exclusions/input_files/coverage/bindings, unique contributions, immutable completions and challenge_holds. state/challenges-writer.lock; fixed state/challenge-outbox |
| Economy and Coin Flip / `economy.sqlite` | `economy_metadata`, `decisions`, `events`, `actions`, `holds`, `reviews`, `resolutions`, `coinflip_metadata`, `coinflip_controls`, `coinflip_rounds` [T28][T21] | schema1 credits tables decisions/events/actions/holds/reviews/resolutions+metadata; additive schema2 coinflip metadata/controls/rounds. state/writer.lock; stake/payout/round settle atomically in this store |

Recorded identity is `(source_instance_id, source_generation, vendor_player_id) -> pgn_id`; names are revisioned observations, never matching authority. Same-name distinct source rows and a new source generation stay distinct. Public recorded DTO uses `player.id`; newer feature DTOs use top-level `id`. Do not confuse those JSON field names with the database `pgn_id`. No cross-generation merge, historical human-identity assertion or name-based public finder ships. [T29] [T30]

Schema metadata, rule/catalog definitions, binding/config digests, file identity and append-only provenance are validated, not repaired on reads. Missing/unprocessed/held/corrupt feature data means unavailable, never fabricated zero. Recorded statistics intentionally retain accepted held facts; stricter earning projections withhold healthy success when their provenance is held. These are different contracts, not a contradiction. [T31] [T32] [T33]

### Vendor database policy

PGN admission opens the explicit vendor source with native PDO SQLite OPEN_READONLY and query_only; no fallback writable connection. It validates actual table/column metadata, bounds source rows and selects admitted projections. Legacy leaderboard also opens native READONLY, chooses the latest snapshot per player/game and does not mutate vendor data. Feature earning reads the admitted PGN ledger; source-path metadata validation is not a new vendor PDO reader. Never use UPDATE/DDL, VACUUM, WAL checkpoint, permission broadening or source replacement as troubleshooting. [T34] [T35] [T36]

Most typed modules refuse WAL headers/sidecars and dirty role families rather than checkpointing. Economy uniquely permits its own native rollback journal through validation for SQLite recovery under the existing lease; it still refuses WAL/SHM and aliases. Do not generalize that exception or manually delete journals/locks. [T37] [T38]

## 3. Identity, authority and mutation examples

The public UUID is a source-row continuity identifier. A short `!link WORD WORD` line is single-use rendezvous, not ownership proof. A valid observation becomes pending review; only a configured human moderator can attest `moderator_attested_current_session`. Replacement and unlink require their own explicit actor confirmation. Revocation/suspension denies later linked-self operations without erasing public XP, ownership or history. [T39] [T40]

SDK actor/guild/channel provenance must be captured by the actual owner. Public HTTP or chat text must never supply arbitrary actor/guild/target/configuration to a trusted mutator. `/credits` and `/nickname` resolve current active self association internally; `/coinflip` requires a private acknowledgement before writing and rechecks authority before delayed delivery. Configured moderator maintenance is a different capability, with explicit private reason and audited target. Discord default_member_permissions is advisory, not the authorization check. [T41] [T13] [T42]

Shape-only examples; all capitals below are placeholders, not identifiers to paste. Do not execute them from this handoff:

```json
{"action":"profile","id":"<CANONICAL_PUBLIC_UUIDV4>"}
{"action":"buy","actor":"<CAPTURED_SDK_ACTOR>","guild_id":"<CAPTURED_GUILD>","now":0,"request_id":"<UNIQUE_OPERATION>","frame":"bronze"}
{"action":"flip","actor":"<CAPTURED_SDK_ACTOR>","guild_id":"<CAPTURED_GUILD>","now":0,"request_id":"<UNIQUE_OPERATION>","choice":"heads"}
```

The first shape is read authority only. The latter shapes are valid only on their fixed trusted private process ports, with real SDK values and a usable attested association; they are not public JSON APIs. Extra target IDs/actor booleans/paths/RNG/clock callbacks/maintenance flags are refused. The `now` field is trusted observation metadata, not Coin Flip settlement time. Coin Flip draws native random_int and native server time; stake5, winning total payout10, cooldown30seconds, daily stakes100 in America/Chicago. [T43] [T44]

Exact replay is semantic, not “repeat the operation”: immutable earning identity prevents reissue under different operation labels; a mutation request ID is bound to actor/guild/current target/authority/kind/arguments. Current authority/integrity is checked again. Old show/hide/nickname receipts do not overwrite newer selection; Coin Flip exact replay returns its original settlement without another draw/debit, including while paused. A timeout/lost reply leaves an uncertain delivery, not proof of rollback or permission to use a fresh spending ID. [T45] [T44] [T40]

## 4. HTTP routes and contracts

Website route `/player/?id=<canonical-public-UUIDv4>` issues five independent public profile requests: recorded statistics, progression, achievements, challenges and economy. Each panel can fail independently; a static “Live” label is not a health probe. Vite preview cannot execute PHP. The compiled site is static Svelte plus same-origin Apache/PHP, not a production Node service. [T46] [T47]

| Route | Query/method and result | Failure behavior / boundary |
|---|---|---|
| `/api/player.php` | $_GET[id] string must be canonical UUID; source does not enforce raw-query uniqueness or GET method; No method guard in accepted source; intended public read via GET. Success: `ok, policy, player, lifetime, seasons`. [T16] | INVALID_ID→400; NOT_FOUND→404; UNAVAILABLE→503 |
| `/api/progression.php` | raw QUERY_STRING exactly `id=<UUID>`; ['GET']. Success: `ok, id, policy, xp, level, rank, seasons, earnedNicknames, activeNickname`. [T48] | INVALID_ID→400; NOT_FOUND→404; UNAVAILABLE→503; METHOD_NOT_ALLOWED→405 |
| `/api/achievements.php` | raw QUERY_STRING exactly `id=<UUID>`; ['GET']. Success: `ok, id, policy, ruleVersion, recordedMatches, earnedBadges`. [T49] | INVALID_ID→400; NOT_FOUND→404; UNAVAILABLE→503; METHOD_NOT_ALLOWED→405 |
| `/api/challenges.php` | raw QUERY_STRING exactly `id=<UUID>`; ['GET']. Success: `ok, id, ruleVersion, clockBasis, zone, asOfUtc, day, week, earned`. [T50] | INVALID_ID→400; NOT_FOUND→404; UNAVAILABLE→503; METHOD_NOT_ALLOWED→405 |
| `/api/economy.php` | raw QUERY_STRING exactly `id=<UUID>`; ['GET']. Success: `ok, id, policy, ruleVersion, balance, ownedFrames, activeFrame`. [T51] | INVALID_ID→400; NOT_FOUND→404; DISABLED→503; UNAVAILABLE→503; non-GET (body UNAVAILABLE)→405 |
| `/api/leaderboard.php` | season=configured season id; absent/empty chooses last active configured season, otherwise final configured season; No method guard in accepted source. Success: `ok, server, season, seasons, summary, leaders, updatedAt`. [T52] | unknown season→404; exception→500 |

New progression/achievements/challenges/economy routes require the raw query string to equal `id=<UUID>` exactly: arrays, duplicates, percent-encoded aliases, additional actor/config/path parameters and non-GET requests are rejected. All return JSON, no-store, nosniff and no-referrer; buffered unexpected config/callback output causes unavailable. Economy intentionally uses HTTP405 with `{ok:false,error:"UNAVAILABLE"}` rather than a new method error in its frozen public envelope. Disabled progression/badges/challenges map to unavailable, while economy can return DISABLED at HTTP503. [T48] [T49] [T50] [T51]

Do not overstate hardening: accepted `player.php` validates the parsed `$_GET[id]` but has no explicit method/raw-query uniqueness guard. Legacy leaderboard accepts parsed season, no explicit method guard, logs/returns raw exception messages and can leak detail; its missing-PDO message references nonexistent INSTALL.txt. Those are documented residuals, not fixes in this closeout. API config/examples and lib files must remain independently denied by deployed Apache rules; source `.htaccess` is not fresh runtime proof. [T16] [T52] [T53] [T54]

### Public DTO details

- **player**: {"keys": ["ok", "policy", "player", "lifetime", "seasons"], "policy": ["id", "label", "scope", "ledgerCreatedAt"], "player": ["id", "name"], "totals": ["matches", "points", "kills", "deaths", "kd"], "season": ["id", "name", "matches", "points", "kills", "deaths", "kd"], "notes": "NULL metrics fold to zero for legacy-compatible totals; kd null when deaths<=0 or kills<0. ledgerCreatedAt is ledger provenance, not coverage start. Existing held admitted facts remain included."} [T33]

- **progression**: {"keys": ["ok", "id", "policy", "xp", "level", "rank", "seasons", "earnedNicknames", "activeNickname"], "seasons": ["id", "xp"], "notes": "Production reader emits nine keys; HTTP allowlist can also project older eight-key reader without activeNickname. Immutable earned ownership is not current selection eligibility."} [T55]

- **achievements**: {"keys": ["ok", "id", "policy", "ruleVersion", "recordedMatches", "earnedBadges"], "badge": ["id", "label", "requiredMatches"], "notes": "recordedMatches 1..10000; catalog thresholds 1,10,50 in order. No public source pointers."} [T56]

- **challenges**: {"keys": ["ok", "id", "ruleVersion", "clockBasis", "zone", "asOfUtc", "day", "week", "earned"], "window": ["key", "startsAtUtc", "endsAtUtc", "count", "required", "complete"], "earned": ["kind", "key", "required", "earnedObservedUtc"], "notes": "America/Chicago; daily3/weekly10 distinct eligible admissions; day/week intervals derived from asOfUtc; earned at most512, ordered by kind+key; fractional observation UTC has seven digits."} [T57]

- **economy**: {"keys": ["ok", "id", "policy", "ruleVersion", "balance", "ownedFrames", "activeFrame"], "frame": ["id", "label", "cost"], "notes": "nonnegative safe integer balance; only Bronze (bronze, Bronze,100); activeFrame null or bronze if owned. Disabled explicitly surfaces DISABLED."} [T58]

No public endpoint exposes financial history, moderator reasons, link associations/claims, round audit, source namespace/vendor row or maintenance. Do not add public mutation grammar by wrapping `handle()`. Public UUID-only factory closures accept exactly one ID and capture/revalidate fixed configuration identity. [T59] [T12]

### Authenticated Admin client contracts

These are existing vendor POST interfaces consumed by custom `Swbf2AdminClient`, not new public project routes. Requests serialize per client, use fixed Basic authentication plus retained cookie, timeout after10000ms by default, and validate HTTP/JSON/response shape. `players_swap` is a native administrative side effect and is not an identity/linking proof or maintenance API. No request was made during closeout. [T60]

- `pollChat`: POST `/live/chat`, `Action=chat_update`; expects array.

- `sendChat`: POST `/live/chat`, `Action=chat_send, Message`; expects array.

- `getServerStatus`: POST `/live/dashboard`, `Action=status_get`; expects non-null non-array object.

- `getInstalledMaps`: POST `/settings/maps`, `Action=maps_installed`; expects array.

- `getPlayers`: POST `/live/players`, `Action=players_update`; expects array.

- `swapPlayer`: POST `/live/players`, `Action=players_swap, PlayerId integer0..255`; expects object with Ok=true.

## 5. Actual CLI entrypoints, actions, defaults and output boundaries

**Wire action notation:** labels such as `progression.process` identify a component plus its action in the inventory. The actual JSON `action` is `process`, not `progression.process`; the fixed executable selects the component. Likewise `coinflip.flip` sends `"action":"flip"`. Offline registration/hold CLI rows use their shown argv grammar, not JSON action labels.

Exact executable entrypoints below exist in this accepted tree. A PHP production facade file only defines methods; it is not a verb-style CLI. The actual adapters parse stdin JSON. Keep all production adapters/configuration outside served roots. Linking adapter notably has no explicit SAPI guard, so private placement is mandatory. [T61] [T62]

### `pgn-linking/production/pgn-linking-production.php`

`php <entry> --config <absolute-private-config> [--initialize | --migrate-schema2]` [T61]

- default: No maintenance by default; standalone exact prepare or normal linking handle

- stdin: one JSON object <=65536 bytes; json_decode depth32; no separate duplicate-member scanner at this adapter

- stdout: one JSON line <=65536 bytes including newline; exit0 ok=true, exit2 negative

- sapi: Adapter lacks explicit PHP_SAPI guard; must remain outside served roots

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `linking.prepare` | `action` | Trusted local private configuration/readiness; PREPARED, enabled,guild_id,channel_ids,moderator_ids,store_state,link_schema_version,assurance_model [T9] |
| `linking.link_start` | `action, request_id, actor, guild_id, now, pgn_uuid` | Trusted SDK actor/guild; self association/current source boundary; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.status` | `action, request_id, actor, guild_id, now` | Trusted SDK actor/guild; self association/current source boundary; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.chat_observe` | `action, request_id, actor, guild_id, now, challenge, player_sourced, game_actor, bridge_received_at, observation_id` | Trusted bridge observation: player_sourced=true, game_actor={Name}, receipt time and unique observation id; not moderator approval; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.review` | `action, request_id, actor, guild_id, now, claim_id` | Configured moderator and matching guild; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.moderate` | `action, request_id, actor, guild_id, now, claim_id, decision, attestation (required approve; optional reject)` | Configured moderator and matching guild; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.stats` | `action, request_id, actor, guild_id, now, pgn_uuid (optional; absence requires active self link)` | Trusted SDK actor/guild; self association/current source boundary; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.confirm_relink` | `action, request_id, actor, guild_id, now, claim_id, confirmed` | Trusted SDK actor/guild; self association/current source boundary; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.unlink_start` | `action, request_id, actor, guild_id, now` | Trusted SDK actor/guild; self association/current source boundary; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.unlink_confirm` | `action, request_id, actor, guild_id, now, confirmation_id, confirmed` | Trusted SDK actor/guild; self association/current source boundary; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.recover_revoke` | `action, request_id, actor, guild_id, now, target_actor, reason, confirmed, operation` | Configured moderator and matching guild; {ok,code,...action-specific bounded private result}; action-specific result: PROFILE contains the public recorded DTO, status carries association/pending state, and only a newly issued challenge contains the one-time game code [T39] |
| `linking.initialize` | `action, request_id, actor, guild_id, now, confirmed=true` / `--initialize` | Configured moderator; explicit process flag; migration requires disabled linking; INITIALIZED|ALREADY_INITIALIZED or SCHEMA_MIGRATED; schema2->3 additive and pending legacy claims superseded [T9] |
| `linking.migrate_schema2` | `action, request_id, actor, guild_id, now, confirmed=true` / `--migrate-schema2` | Configured moderator; explicit process flag; migration requires disabled linking; INITIALIZED|ALREADY_INITIALIZED or SCHEMA_MIGRATED; schema2->3 additive and pending legacy claims superseded [T9] |

### `pgn-progression/production/pgn-progression-production.php`

`php <entry> --config <absolute-private-config> [--maintenance initialize|process]` [T62]

- default: No maintenance by default

- stdin: one JSON object <=65536 bytes; depth32; duplicate/escaped-duplicate keys rejected by XpApproval::decode

- stdout: one JSON line; exit0 ok=true, exit2 negative; sanitized errors; <=65536 bytes including newline

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `progression.prepare` | `action` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T10] |
| `progression.profile` | `action, id` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T10] |
| `progression.menu` | `action, actor, guild_id, now, request_id` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU availableNicknames or APPLIED [T10] |
| `progression.select` | `action, actor, guild_id, now, request_id, nickname` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU availableNicknames or APPLIED [T10] |
| `progression.clear` | `action, actor, guild_id, now, request_id` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU availableNicknames or APPLIED [T10] |
| `progression.initialize` | `action` / `--maintenance initialize` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T62] |
| `progression.process` | `action, selection, operation` / `--maintenance process` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T62] |

### `pgn-achievements/production/pgn-achievements-production.php`

`php <entry> --config <absolute-private-config> [--maintenance initialize|process]` [T63]

- default: No maintenance by default

- stdin: one JSON object <=65536 bytes; depth32; duplicate/escaped-duplicate keys rejected by XpApproval::decode

- stdout: one JSON line; exit0 ok=true, exit2 negative; sanitized errors; <=65536 bytes including newline

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `achievements.prepare` | `action` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T11] |
| `achievements.profile` | `action, id` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T11] |
| `achievements.initialize` | `action` / `--maintenance initialize` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T63] |
| `achievements.process` | `action, selection, operation` / `--maintenance process` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T63] |

### `pgn-challenges/production/pgn-challenges-production.php`

`php <entry> --config <absolute-private-config> [--maintenance initialize|ingest|process]` [T64]

- default: No maintenance by default

- stdin: one JSON object <=65536 bytes; depth32; duplicate/escaped-duplicate keys rejected by XpApproval::decode

- stdout: one JSON line; exit0 ok=true, exit2 negative; sanitized errors; <=65536 bytes including newline

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `challenges.prepare` | `action` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T12] |
| `challenges.profile` | `action, id` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T12] |
| `challenges.initialize` | `action` / `--maintenance initialize` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T64] |
| `challenges.ingest` | `action` / `--maintenance ingest` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T64] |
| `challenges.process` | `action, selection, operation` / `--maintenance process` | Explicit trusted operator process invocation, not public or normal RPC; {ok,code}; process inserted,replayed,held [T64] |

### `pgn-economy/production/pgn-economy-production.php`

`php <entry> --config <absolute-private-config>` [T65]

- default: No maintenance by default

- stdin: one JSON object <=65536 bytes; depth32; duplicate/escaped-duplicate keys rejected by XpApproval::decode

- stdout: one JSON line; exit0 ok=true, exit2 negative; sanitized errors; <=65536 bytes including newline

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `economy.prepare` | `action` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T13] |
| `economy.profile` | `action, id` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T13] |
| `economy.menu` | `action, actor, guild_id, now, request_id` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU balance/ownership/selection; HISTORY transactions<=20; APPLIED/ALREADY_OWNED [T13] |
| `economy.buy` | `action, actor, guild_id, now, request_id, frame=bronze` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU balance/ownership/selection; HISTORY transactions<=20; APPLIED/ALREADY_OWNED [T13] |
| `economy.show` | `action, actor, guild_id, now, request_id, frame=bronze` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU balance/ownership/selection; HISTORY transactions<=20; APPLIED/ALREADY_OWNED [T13] |
| `economy.hide` | `action, actor, guild_id, now, request_id` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU balance/ownership/selection; HISTORY transactions<=20; APPLIED/ALREADY_OWNED [T13] |
| `economy.history` | `action, actor, guild_id, now, request_id` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; MENU balance/ownership/selection; HISTORY transactions<=20; APPLIED/ALREADY_OWNED [T13] |

### `pgn-economy/production/pgn-coinflip-production.php`

`php <entry> --config <absolute-private-config>` [T3]

- default: No maintenance by default

- stdin: one JSON object <=65536 bytes; depth32; duplicate/escaped-duplicate keys rejected by XpApproval::decode

- stdout: one JSON line; exit0 ok=true, exit2 negative; sanitized errors; <=65536 bytes including newline

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `coinflip.prepare` | `action` | Trusted local read; PREPARED readiness for prepare, or PROFILE envelope with public DTO for profile [T43] |
| `coinflip.flip` | `action, actor, guild_id, now, request_id, choice=heads&#124;tails` | Current usable moderator-attested linked-self, resolved internally under actual shared lease; UUID/name is not spending or selection authority; SETTLED with ruleVersion,round,limits; original receipt on exact replay [T43] |

### `pgn-economy/production/pgn-economy-maintenance.php`

`php <entry> --config <absolute-private-config> --operation <initialize|process|assist|adjust|correction>` [T66]

- default: No default operation

- stdin: one exact JSON object; action must match operation; <=65536 bytes, duplicate-member rejection

- stdout: one JSON line, exit0 success/exit2 negative; economy enforces65536 output cap, coinflip adapter has no explicit output-byte cap

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `economy.initialize` | `action` / `--operation initialize` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T66] |
| `economy.process` | `action, selection, operation, now` / `--operation process` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T66] |
| `economy.assist` | `action, kind, actor, guild_id, now, operation, player, frame, reason` / `--operation assist` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T66] |
| `economy.adjust` | `action, actor, guild_id, now, operation, player, delta, reason` / `--operation adjust` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T66] |
| `economy.correction` | `action, actor, guild_id, now, operation` / `--operation correction` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T66] |

### `pgn-economy/production/pgn-coinflip-maintenance.php`

`php <entry> --config <absolute-private-config> --operation <migrate|pause|resume|audit>` [T67]

- default: No default operation

- stdin: one exact JSON object; action must match operation; <=65536 bytes, duplicate-member rejection

- stdout: one JSON line, exit0 success/exit2 negative; economy enforces65536 output cap, coinflip adapter has no explicit output-byte cap

- sapi: explicit PHP_SAPI cli guard

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `coinflip.migrate` | `action, actor, guild_id, now, request_id` / `--operation migrate` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T67] |
| `coinflip.pause` | `action, actor, guild_id, now, request_id, reason` / `--operation pause` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T67] |
| `coinflip.resume` | `action, actor, guild_id, now, request_id, reason` / `--operation resume` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T67] |
| `coinflip.audit` | `action, actor, guild_id, now, request_id` / `--operation audit` | Trusted operator for initialize/process; actual configured moderator+guild for assist/adjust/correction and all Coin Flip controls/audit; {ok,code}; audit controls+round provenance is private; no public mutation or audit route [T67] |

### `discord-bridge/src/index.js`

`node src/index.js (npm start from discord-bridge)` [T68]

- default: Loads trusted configuration; constructs real Discord/Admin owner. Not a test or register/import entrypoint.

### `discord-bridge/bin/phase4-registration.js`

`node <entry> --help | --plan <absolute-input-json>` [T69]

- default: No default; exact ordered args; offline review only

- stdin: none; reads explicitly named canonical single-link plan file <=131072 bytes, duplicate JSON member rejection

- stdout: help text or JSON plan <=262144 bytes; exit0 success, exit2 INVALID_INPUT; no apply/network transport

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `registration.plan` | `--plan, ABS_INPUT_JSON` | Trusted offline reviewer, no mutation transport; Registration review plan, not live registration [T69] |
| `registration.help` | `--help` | None; Usage text only [T69] |

### `discord-bridge/src/phase4-recovery-cli.js`

`node <entry> inspect --file <file> | recover --file <file> --expected-sha256 <digest> --explicit-recovery --exclusion-confirmed --acknowledgement <text>` [T70]

- default: Closed ordered grammar; no environment, aliases or retries

- stdout: one JSON line; no explicit process.exitCode assignment in entry; inspect returned code, not exit0 alone

| Operation | Exact request fields / process gate | Authority / result |
|---|---|---|
| `hold.inspect` | `inspect, --file, FILE` | Explicit private hold path; Sanitized hold inspection [T70] |
| `hold.recover` | `recover, --file, FILE, --expected-sha256, DIGEST, --explicit-recovery, --exclusion-confirmed, --acknowledgement, REVIEWED_UNKNOWN_OUTCOMES` | Exact hash, explicit recovery/exclusion confirmation and literal REVIEWED_UNKNOWN_OUTCOMES; lowercase64hex SHA256 validated in hold-store; Recover only exact owner hold; not reset of import/economic history [T70] |

Source takes precedence over stale README details: progression README says protocol failures exit0, but its actual adapter exits2 when ok is false. Coin Flip normal adapter exists despite the older economy README approval-block note. Coin Flip maintenance has bounded input but no explicit adapter output-size check; do not claim a universal65536-byte output cap for that audit port. Recovery CLI serializes its result but does not set a failure exit code, so a process exit0 alone is not successful recovery. [T62] [T67] [T70]

Normal progression/achievement/challenge/economy/Coin Flip JSON decoding rejects duplicate member names, including escaped duplicates. Linking uses native json_decode without the same lexical duplicate scanner at its adapter; do not assert parity. All process consumers must check close, exit and exact JSON envelope rather than only process spawn/timeout or a banner. [T61] [T71] [T15]

### Discord and game command grammar

The sealed source definitions comprise nine linking slash commands plus nickname, credits and coinflip. Source permissions default to0; the later accepted activation records ordinary-member deployment override for Coin Flip. Definition presence is not live registration/delivery proof. The offline registration CLI can review a plan only, not apply it. [T42] [T72] [T73] [T74] [T69]

- `/link` `pgn_uuid`: Private ephemeral response routed to linking.link_start [T42]

- `/unlink` (no options): Private ephemeral response routed to linking.unlink_start [T42]

- `/unlink-confirm` `confirmation_id, confirmed`: Private ephemeral response routed to linking.unlink_confirm [T42]

- `/link-confirm` `claim_id, confirmed`: Private ephemeral response routed to linking.confirm_relink [T42]

- `/link-status` (no options): Private ephemeral response routed to linking.status [T42]

- `/link-review` `claim_id`: Private ephemeral response routed to linking.review [T42]

- `/link-approve` `claim_id, attestation`: Private ephemeral response routed to linking.moderate approve [T42]

- `/link-reject` `claim_id`: Private ephemeral response routed to linking.moderate reject [T42]

- `/link-revoke` `target_actor, reason, operation, confirmed`: Private ephemeral response routed to linking.recover_revoke [T42]

- `/nickname` `choice optional: Rookie|Pathfinder|Vanguard|Ironclad|Old Guard|Legend|clear`: Ephemeral bounded response; omitted->menu; clear->clear; preset->select [T72]

- `/credits` `choice optional: menu|buy|show|hide|history`: Ephemeral bounded response; omitted->menu; buy/show fixed bronze [T73]

- `/coinflip` `choice required: heads|tails`: Ephemeral bounded response; flip; private ACK before mutation; late delivery checks current authority [T74]

- `!stats` `canonical UUID (required except Discord !stats linked-self)`: Read-only recorded/progression/badge/challenge/economy summary; game xp/rank/awards/challenges/balance return Discord/profile guidance [T75]

- `!xp` `canonical UUID (required except Discord !stats linked-self)`: Read-only recorded/progression/badge/challenge/economy summary; game xp/rank/awards/challenges/balance return Discord/profile guidance [T75]

- `!rank` `canonical UUID (required except Discord !stats linked-self)`: Read-only recorded/progression/badge/challenge/economy summary; game xp/rank/awards/challenges/balance return Discord/profile guidance [T75]

- `!awards` `canonical UUID (required except Discord !stats linked-self)`: Read-only recorded/progression/badge/challenge/economy summary; game xp/rank/awards/challenges/balance return Discord/profile guidance [T75]

- `!challenges` `canonical UUID (required except Discord !stats linked-self)`: Read-only recorded/progression/badge/challenge/economy summary; game xp/rank/awards/challenges/balance return Discord/profile guidance [T75]

- `!balance` `canonical UUID (required except Discord !stats linked-self)`: Read-only recorded/progression/badge/challenge/economy summary; game xp/rank/awards/challenges/balance return Discord/profile guidance [T75]

- `!link WORD WORD` `two distinct vetted ASCII words`: PENDING_REVIEW or bounded refusal; code consumed before metadata refusal for exact valid issued code [T39]

- `!<friendly-map-command> (default !battle)` (no options): Friendly map announcement via existing paced chat, no native arbitrary command [T68]

Friendly-map command defaults to `!battle` but uses configured prefix/name/cooldown. In-game !stats requires explicit canonical UUID; Discord !stats without UUID uses only current linked self. !xp/!rank require progression and explicit UUID in Discord; game XP/rank/badge/challenge/balance paths give guidance, not name lookup or spending. !link is observed from actual player chat and suppressed from relay/log material. [T76] [T77]

## 6. Manual import and processing order; holds and idempotency

No ingestion/reward schedule is delivered. Future approved maintenance must first preserve the current coherent stores/config/source lineage, inspect retained state/holds and exclude concurrent writers. Existing initialization, migrations, source/season registration and live activation are completed historical actions, not setup steps to replay. The old Phase3 writer is absent from this checkout: seven historical verbs are documented in canonical notes only; no executable command here can be supplied honestly without its accepted release source. [T78] [T5]

Recommended dependency order for a separately reviewed manual batch (not a new orchestrator):

1. **Admit recorded facts first**, using the separately retained approved production writer/release, unchanged config/namespace/generation/season, existing shared writer lease and exact journal intent. Its historical contract is a source pass followed by receipt reconciliation, finite batches/budgets, no automatic retry/reset. This writer contract is canonical-note evidence, not freshly source-verified executable inventory. [T79]

2. **Wait for exact calendar observation+binding evidence and ingest explicitly** through challenges `--maintenance ingest`. A notification without a settled binding is pending/unknown, not zero. Shutdown/preactivation/baseline exclusions are exact evidence, not guessed timestamps; preserve original capture-started/baseline/gap/history. [T80] [T81]

3. **Process selected admitted player/game facts** through progression, achievements, challenges and economy, each explicitly and under its own correct lease. Progression/badges/economy have independent earning policies; challenge additionally requires ingested evidence. There is no reward dependency requiring one module to copy another module's totals. Each selection is <=100 distinct `{game,player}` items with exact admitted provenance; economy additionally takes explicit now. Do not initialize an absent store or silently backfill on read. [T62] [T63] [T64] [T66]

4. **Read the exact resulting public/private projections and compare intended scope**, with independently authorized readonly clients. A successful process envelope is not proof that every admitted game for the account is covered; partial processing can intentionally leave the feature unavailable. Do not touch unrelated people or infer health from a displayed zero. [T32] [T82] [T83] [T45]

Identity recorded import accepts1..100 explicit games, binds namespace/path/profile/season, projects complete bounded source facts before inserts, and deduplicates immutable accepted receipts/metrics. Changed/missing/ineligible accepted source or metrics append scoped recorded_holds rather than overwrite facts; replay cannot clear them. Latest reconnect row is selected for membership/metrics; aliases may append revisions without changing identity. [T84]

Quarantine is durable: preserve holds, claims, journals, UNKNOWN/failures and original facts. Restoring bytes does not automatically resolve downstream history. Badge source has no hold-repair API. Progression has exact approved internal correction and nickname moderation library capabilities but no production facade/CLI correction dispatcher. Economy correction is a separate explicit maintenance capability against fixed `config/economy-approved-corrections.json`: named unresolved holds, current ordinary readable digest, expectedBalance and compensating delta; it cannot bypass upstream holds or rewrite rewards/spend/ownership. A recurrence needs a fresh named review. [T82] [T40] [T71] [T45]

Coin Flip is settlement against the already healthy economy, not another backfill step. Its explicit migration retains v1 history and starts paused; resume is separately authorized. These already completed activation controls must not be replayed for closeout. Store-wide bounds are fail-closed, not a scalability guarantee: per-player financial events/decisions10000, rounds10000, controls10000; new resume reserves the final readable pause slot. [T44] [T4]

## 7. Configuration: environment NAMES only

This section inventories parser names only: no token, password, production ID or environment value was read. Runtime `.env` and operational PHP/JSON configs were excluded. Base loadConfig may load trusted dotenv only in actual startup; opt-in modules remain disabled unless explicitly selected through the existing Phase4 accepted target. Pure loader defaults are not deployed state. [T77] [T85]

```text
DISCORD_CHANNEL_ID
DISCORD_TOKEN
FRIENDLY_MAP_ANNOUNCEMENTS_ENABLED
FRIENDLY_MAP_ANNOUNCEMENT_INTERVAL_MS
FRIENDLY_MAP_ANNOUNCE_ON_CHANGE
FRIENDLY_MAP_COMMAND_COOLDOWN_MS
FRIENDLY_MAP_COMMAND_ENABLED
FRIENDLY_MAP_COMMAND_NAME
FRIENDLY_MAP_STATUS_POLL_INTERVAL_MS
GAME_COMMAND_PREFIX
GAME_MESSAGE_MAX_LENGTH
GAME_SEND_INTERVAL_MS
IGNORE_GAME_COMMANDS
PGN_ACHIEVEMENTS_CONFIG
PGN_ACHIEVEMENTS_ENABLED
PGN_ACHIEVEMENTS_PHP
PGN_CHALLENGES_CONFIG
PGN_CHALLENGES_ENABLED
PGN_CHALLENGES_PHP
PGN_COINFLIP_CONFIG
PGN_COINFLIP_ENABLED
PGN_COINFLIP_PHP
PGN_ECONOMY_CONFIG
PGN_ECONOMY_ENABLED
PGN_ECONOMY_PHP
PGN_PROGRESSION_CONFIG
PGN_PROGRESSION_ENABLED
PGN_PROGRESSION_PHP
PHASE4_CONFIG_PATH
PHASE4_ENABLED
PHASE4_HOLD_PATH
PHASE4_PHP_EXECUTABLE
PHASE4_TARGET_ACCEPTED
POLL_INTERVAL_MS
RELAY_DISCORD_TO_GAME
RELAY_GAME_TO_DISCORD
SWBF2ADMIN_PASSWORD
SWBF2ADMIN_URL
SWBF2ADMIN_USERNAME
TEAM_LOCK_ENABLED
TEAM_LOCK_POLL_INTERVAL_MS
TEAM_LOCK_RETRY_INTERVAL_MS
TEAM_LOCK_RULES
TEAM_LOCK_SETTLE_INTERVAL_MS
```

`schema-env-inventory.json` records every name occurrence and computed source line. Names such as PGN_*_CONFIG are runtime environment names in bridge settings; similarly spelled PHP endpoint constants are include guards, not additional environment inputs. Test-only environment names are listed separately below and must never be promoted to production bypasses.

Private JSON validators (names, not values) enforce exact keys and fixed role paths. Examples are disabled/nonoperational; copying one is not deployment authority:

- `pgn-linking/production/ProductionContext.php`: `version, mode, enabled, private_root, ledger_path, store_path, lock_path, site_roots, source_instance_id, source_generation, guild_id, channel_ids, moderator_ids`; optional `limits` with only capped named policy keys. [T86]

- `pgn-progression/production/ProductionContext.php`: `version, mode, enabled, private_root, ledger_path, store_path, lock_path, source_path, source_instance_id, source_generation, profile, policy, site_roots`. [T36]

- `pgn-achievements/production/ProductionContext.php`: `version, mode, enabled, private_root, progression_config, store_path, lock_path, rule_version, catalog_version`. [T87]

- `pgn-challenges/production/ProductionContext.php`: `version, mode, enabled, private_root, progression_config, store_path, lock_path, rule_version, activation_utc, outbox_path`. [T88]

- `pgn-economy/production/ProductionContext.php`: `version, mode, enabled, private_root, progression_config, store_path, lock_path, rule_version`. [T20]

- `pgn-economy/production/CoinFlipContext.php`: `version, mode, enabled, private_root, economy_config, rule_version`. [T89]

Read-only website shims are fixed adjacent `profile-config.php`, `progression-config.php`, `achievements-config.php`, `challenges-config.php`, `economy-config.php`; feature factories expose only enabled/readProfile. No request chooses a private file, executable or callback. Captured config bytes/file identity are rechecked; an approved config change requires rebuilding the trusted reader/owner context, not silent adoption. Ordinary economy does not load/require Coin Flip config. [T90] [T91] [T89] [T13]

## 8. Build and tests: future execution instructions, not new acceptance

No application build/test runner, PHP/Node application, registration, migration, game or VM was run for this handoff. Documentation verification used Python static extraction/coverage/hash checks and nine SELECT-example checks against authored in-memory SQLite rows. No real store was opened. [H04] Existing acceptance is point-in-time evidence; these future instructions do not refresh it or authorize installs/host access. Use already approved tools and an explicitly owned disposable lab; do not copy real configuration/player stores. Test-runner filenames containing “production” create production-shaped synthetic fixtures, not live activation. [T92] [T93]

| Working directory / harness | Actual command or entry | Prerequisites and interpretation |
|---|---|---|
| discord-bridge | `npm test` | package scripts is exactly node --test; Node>=20. npm start is node src/index.js and is NOT a test. [T94] |
| website/source | `npm run check; npm run build` | check=svelte-kit sync && svelte-check --tsconfig ./tsconfig.json; build=vite build. dev=vite; preview=vite preview cannot execute PHP. Lockfile install documented only for separate approved setup, never done here. [T95] |
| checkout | `php pgn-linking/test/short-codes.php all; php tests/native-entry-budget.php` | Creates new synthetic repo-local test/tmp stores; no installed/private inputs. Optional exact slice names in test README. [T96] |
| checkout | `php pgn-progression/test/progression.php all; php pgn-progression/test/fix1-regressions.php all; php pgn-progression/test/followup-regressions.php all` | Requires exact existing nonce-owned lab via child-only PGN_SWBFII_LAB. Evidence names refuse overwrite; preserve prior receipts. [T97] |
| checkout | `php pgn-progression/test/nicknames.php all; php pgn-progression/test/corrections.php all; php pgn-progression/test/production.php all` | Same owned lab and selected PGN_PHP where runner requires it. These are genuine synthetic admissions/linking, not arbitrary positive ledger SQL. [T98] |
| any directory | `python <checkout>/pgn-achievements/test/run-evidence.py <new-unique-label>; python <checkout>/pgn-achievements/test/run-native.py` | Harness sets exact lab and create-only evidence. Validates full group membership/summary; exit alone was historically insufficient. Native runner may relocate test-only copies; no live proof. [T99] |
| checkout | `php pgn-challenges/test/calendar.php; php pgn-challenges/test/persistence.php; node --test pgn-challenges/test/*.test.mjs` | Separate PHP/calendar/persistence and Node DTO/owner/runtime/web/native-owner slices; managed host fixture is not installed-binary/net8 build proof. See hardcoded lab/evidence roots before any future run. [T100] |
| checkout | `python pgn-challenges/test/run-evidence.py <label> -- <command> [args]` | Actual wrapper grammar is label, optional --expected, remainder command; it uses fixed historic lab/evidence roots, not a relocatable general runner. Do not invent a bare all-tests command. [T101] |
| checkout | `python pgn-challenges/test/run-managed.py <label>` | Reads pinned upstream/harness roots, compiles C# surface-lowered fixture with existing Framework compiler. Not an authorized fresh build and not full installed Admin proof. [T102] |
| checkout | `php pgn-economy/test/run.php [TEST-NAME]` | No all argument: omitted runs registered groups. Includes reviewed-changed-fact regression. Unknown name may run zero groups; require nonzero expected group count. [T103] |
| checkout | `php pgn-economy/test/phase8/run.php [TEST-NAME]` | Omitted runs all groups and included security/boundaries/native/limits/control-capacity slices. Expensive genuine 9999-event fixture; protected fixture descriptors/capability must stay private. No all argument. [T104] |
| checkout | `node --test tests/phase7-web/*.test.mjs; node --test tests/phase8-web/*.test.mjs` | Loopback real persisted HTTP/model/browser integration; helpers have explicit PHP/Edge/build paths. Browser helper is imported by combined test, not standalone self-running proof. [T105] |

Calendar and persistence PHP runners have no named/all selector: they iterate their full case registry. Persistence additionally reads a fixed pre-existing authored managed-fixture outbox; the pure calendar runner alone is not persistence/producer acceptance. [T106] [T107]

Use the chosen existing PHP executable explicitly rather than assume PATH. Website reproducibility guidance names `npm ci --no-audit --no-fund`, then check/build with committed lock; this is a **future setup reference only**, not permission to install under this task. Never edit generated `website/source/build`, treat historical live-deployment snapshot as current source, or transfer real api/config.php from a build. [T108]

Representative test-only environment NAMES from documented harnesses: `PGN_SWBFII_LAB`, `PGN_PHP`, `PGN_PROGRESSION_EVIDENCE_PREFIX`, `PGN_FIX1_ARTIFACT`, `PGN_FOLLOWUP_ARTIFACT`, `PGN_NICKNAME_ARTIFACT`, `PGN_CHALLENGE_BROWSER`, `PGN_CHALLENGE_BUILD`, `PGN_CHALLENGE_LATE`. These do not authorize production inputs or relaxing nonce/path guards. Fixed lab/pinned upstream dependencies in older runners may no longer be available; that is a prerequisite gap, not reason to reuse live data. [T97] [T101]

A complete future application test report must capture real stdout/stderr/exit/child-close, expected nonduplicate groups and final summary, exact source hashes, fixture ownership/role-family preservation and cleanup. Static source review is not OS-level no-open tracing; PHP stream wrappers do not observe native PDO opens. Browser mobile viewports are not physical-phone tests. Built-in PHP routing is not Apache denial/AllowOverride proof. Historical Phase8 web helper deliberately expects its absent synthetic calendar to return503; it is not a regression expectation for the later resolved live calendar. [T99] [T109]

## 9. Troubleshooting without broadening authority

| Symptom | Source interpretation | Safe next boundary |
|---|---|---|
| INVALID_ID / HTTP400 | Wrong case/version/variant, arrays, duplicate/raw-query mismatch or extra parameters on strict routes. | Correct only the public URL/request shape; never search by name/slot. [T48] |
| NOT_FOUND /404 | Canonical ID unknown to admitted ledger; no matching source-row mapping is implied. | Use the separately documented existing-readonly-client source-row SELECT procedure if already authorized; public output should show UUID, not private row references. [T33] |
| UNAVAILABLE /503, not zero | Missing/unprocessed/held/drifted feature state or strict config/parser failure; a valid zero requires complete history. | Preserve exact sanitized envelope and private evidence; inspect only approved fixed scope. Do not initialize/reprocess/reset as a generic fix. [T45] |
| LINKING_DISABLED / DENIED / NOT_LINKED | Opt-in/configured authority or current active-link/source context failed; role/name/public UUID is insufficient. | Use authorized status/review path; no actor spoof, forced link, manual association SQL or ephemeral/public reply downgrade. [T9] |
| SCHEMA_MIGRATION_REQUIRED / binding mismatch | Source and store schema/binding not recognized; migration is explicit, not prepare behavior. | Preserve source/store and old migration bytes. Completed live schema migrations are not commands to rerun. [T9] |
| WRITER_BUSY / transport timeout / reply lost | Another cooperative lease or unsettled child/commit may exist. | Wait for actual child close under owner discipline; preserve exact request/intent. No lock deletion, new mutation ID or automatic retry. [T15] |
| Dirty sidecar / unsupported WAL / alias refusal | Role-family/canonical/inode checks or unsupported journaling. | Stop; preserve all files. No symlink/hardlink workaround, journal deletion, WAL checkpoint or permissions widening. [T36] |
| PAUSED / COOLDOWN / DAILY_LIMIT / CLOCK_ROLLBACK | Coin Flip new-play control/limits/native settlement clock safeguard; exact prior receipts can remain readable. | No client-clock override, quota reset or manual payout. Resume only explicit authorized audited maintenance. [T44] |
| EVIDENCE_CONFLICT / pending calendar | Contradictory/missing/private evidence bindings or current coverage cannot support known progress. | Preserve originals; no baseline recapture, timestamp reinterpretation or generic hold clear. The historical named pair was already resolved; do not replay its correction. [T80] |
| Website panel/build passes but API fails | Vite serves frontend only; local fixture routing is not Apache/PHP deployment proof. | Check approved isolated server routing and exact build/API pairing; no live restart/config edit from this handoff. [T47] |
| Legacy leaderboard500/raw text | Legacy path/schema/PDO/season error; raw text can reveal private detail. | Retain diagnostics privately and sanitize before sharing. INSTALL.txt reference is a known missing document. [T52] |

A historical pure Phase9 controller verification is not delivered runtime integration; SetClassProperty documentation does not establish callable build-specific native plumbing or replication. Phase10 research checkpoint supplies no custom-class implementation. Do not turn either into a promised feature or a support prerequisite. [T110] [T111]

## 10. Coverage, material gaps and handoff artifacts

`api-cli-inventory.json` contains 83 operations, 11 actual process entrypoints and explicit authority/output/query/maintenance boundaries. Categories: public-http=6, private-php-rpc=29, private-php-maintenance=18, offline-node-cli=4, admin-http-client=6, discord-slash=12, bridge-text-utility=7, game-rendezvous=1. Operation counts include separate surfaces/verbs, not distinct business effects; slash buy and private buy remain separate interfaces. `schema-env-inventory.json` lists schema objects and 44 runtime environment names, without values.

`functions.json` contains 458 final indexed source symbols: 327 named PHP functions/methods, 116 explicit JS/TS exports, and 15 constructors/methods from the three authored C# producer files. The original PHP/JS inventory was 443 symbols. The separate [Function index](Function_Index.md) is generated from that JSON, not a manually curated subset; the final inventory also adds the three authored C# producer files. Scope excludes tests/fixtures, dependencies, generated/build output and vendor stock source. The original PHP/JS count is retained separately from the added C# appendix count. JS export bindings/classes/types/constants are labeled as such, not all claimed callable. Anonymous callbacks/object members/unexported JS internals are outside the explicit-export unit; PHP includes private methods and trait methods. No “all functions in every language” claim is made.

Material gaps: accepted identity snapshot lacks original production writer/CLI hosts; historical notes are not a substitute for executable-source verification. No runtime/environment versions or tool availability were refreshed. No fresh test/build/browser/Apache/Discord/game/deployed-state proof is claimed. Legacy HTTP quirks and old README divergences are preserved/documented, not repaired. The final function appendix covers the authored C# producer methods too; vendor-patched upstream classes are identified as integration sites rather than a blanket vendor-method index. No native/runtime work is needed for closeout. No remaining failed feature acceptance is inferred from older superseded records.


<a id="operator-profile-lookup"></a>
## Operator procedure: find and share a player profile

### Open the delivered profile form

Recorded public homepage: `https://helvete.pizza/swbfii/index.html`. Recorded profile form: `https://helvete.pizza/swbfii/player/`. Direct profile template:

```text
https://helvete.pizza/swbfii/player/?id=<CANONICAL_LOWERCASE_PGN_UUIDV4>
```

These addresses come from accepted deployment records, not a new DNS/HTTP test. A public ID is a source-row UUID, not a Discord account, Steam/GOG account, game slot, keyhash, IP address, selected nickname or vendor numeric player ID. The homepage leaderboard does not expose profile IDs or clickable player profiles. The profile form reloads a supplied UUID; it is not a name search. [H01][H02][H03]

### Moderator/operator lookup when the public ID is not already known

This is a **documented read-only fallback**, not an installed lookup utility or a new self-service website feature. Use an existing approved SQLite client on an authorized, consistent recorded-ledger copy. Do not make an ad-hoc copy of a busy database, read vendor/private fields, alter the source generation, initialize a replacement ledger, publish a directory or grant new access for this task. The protected live recorded-ledger binding is documented in the operations section; no private database was read to create this guide.

1. If the trusted registered source instance, source generation and vendor player row are known, bind all three parameters in `profile-lookup-by-source-row.sql`. This resolves that exact source tuple and its latest recorded alias; it does not conflate the same row number in another generation.
2. If only a current or historical **recorded game display name** is known, bind `:observed_name` in `profile-candidates-by-recorded-name.sql`. Matching is exact and case-sensitive. It searches retained aliases and returns each candidate's latest recorded name, so an old alias can find a renamed row. A selected PGN cosmetic nickname need not be an alias.
3. Candidate results contain only public `pgn_id` and `latest_recorded_name`. The name query is capped at 50 candidates and is not an exhaustive ownership directory. Several people/rows can share a name. Never select the first row automatically or merge them. Resolve ambiguity through the established configured-human current-session association/review process; matching a name is not ownership evidence.
4. No result means no matching row/candidate in that authorized copy, not permission to invent a UUID or create/import a player. Confirm the input and whether approved manual admission has occurred; stop rather than infer missing history.
5. Share only the chosen public ID or profile URL. Do not share the private source tuple, database/config paths, claim references, game codes, actor IDs, audit or ledger copy. Public profile reads do not require linking; private nickname/credit/wager operations still require their independent current attested association.

The accepted schema defines `source_players` and revisioned `aliases`; the recorded reader uses the same tuple and latest revision. Both supplied SELECT examples were executed only against authored in-memory rows with `query_only=ON`: nine checks cover renamed latest aliases, historical names, ambiguous identical names, generation isolation, case sensitivity and missing inputs. `total_changes` remained unchanged during all SELECTs. This is not a live lookup or current-player witness. [H02][H03][H04]

#### Exact source-row SELECT

```sql
-- DOCUMENTATION EXAMPLE ONLY: run with an existing read-only SQLite client
-- against an authorized consistent copy of the PGN recorded identity ledger.
-- Do not run against vendor tables, create a new identity ledger, or infer ownership.
-- Bind all three inputs from the configured source namespace and a trusted vendor row.
-- This SELECT emits only the public PGN ID and latest recorded display name.
SELECT s.pgn_id, a.observed_name AS latest_recorded_name
FROM source_players AS s
JOIN aliases AS a
  ON a.source_instance_id = s.source_instance_id
 AND a.source_generation = s.source_generation
 AND a.vendor_player_id = s.vendor_player_id
WHERE s.source_instance_id = :source_instance_id
  AND s.source_generation = :source_generation
  AND s.vendor_player_id = :vendor_player_id
  AND a.revision = (
    SELECT MAX(newer.revision)
    FROM aliases AS newer
    WHERE newer.source_instance_id = s.source_instance_id
      AND newer.source_generation = s.source_generation
      AND newer.vendor_player_id = s.vendor_player_id
  );
```

#### Exact current/historical recorded-name candidate SELECT

```sql
-- DOCUMENTATION EXAMPLE ONLY: operator-side candidate lookup on an authorized,
-- consistent PGN identity-ledger copy opened through an existing read-only client.
-- Bind :observed_name to an exact current OR historical recorded display name.
-- Results are possible profiles, NOT evidence of account/person ownership.
-- Do not automatically link, merge or select the first same-name result.
-- Up to 50 candidates; use the source-row query for a known registered source row.
SELECT s.pgn_id, latest.observed_name AS latest_recorded_name
FROM source_players AS s
JOIN aliases AS latest
  ON latest.source_instance_id = s.source_instance_id
 AND latest.source_generation = s.source_generation
 AND latest.vendor_player_id = s.vendor_player_id
WHERE latest.revision = (
    SELECT MAX(newer.revision)
    FROM aliases AS newer
    WHERE newer.source_instance_id = s.source_instance_id
      AND newer.source_generation = s.source_generation
      AND newer.vendor_player_id = s.vendor_player_id
  )
  AND EXISTS (
    SELECT 1
    FROM aliases AS matched
    WHERE matched.source_instance_id = s.source_instance_id
      AND matched.source_generation = s.source_generation
      AND matched.vendor_player_id = s.vendor_player_id
      AND matched.observed_name = :observed_name COLLATE BINARY
  )
ORDER BY s.pgn_id
LIMIT 50;
```

### Historical recorded-importer layout and seven verbs

The canonical accepted deployment contract preserves the importer outside the web root under `releases/<FROZEN_RELEASE_ID>/writer/production/pgn-production.php`, with its `writer/src` and `writer/migrations` siblings. The frozen release ID is `pgn-phase3-c1b539d97493c477`; this binding must not be changed merely because later website/private modules were overlaid. The permitted editable snapshot does not contain that historical production writer or original operator scripts. Their absence from this snapshot is not evidence of absence/deletion on the server. Use the protected accepted release/source records to verify the exact installed entry before any separately approved maintenance. Do not substitute the lab-only Identity host or invent a replacement CLI. [H05][O41][O42][O43]

The recorded historical verb set is `preflight`, `initialize`, `migrate`, `register-source`, `register-season`, `run-once`, `status`. Every verb requires the explicit `--production-activation --config <ABSOLUTE_PRIVATE_ACTIVATION_JSON>` acknowledgement/configuration pair and the selected host PHP/INI. Initialization/migration/registration are already complete and are **not routine steps**. Normal future manual admission is status inspection and one separately approved bounded run-once, with semantic cycle/hold/uncertainty handling—not automatic looping. This is canonical contract documentation, not freshly verified executable-source presence or permission to run it. [H05][H06][O43]

## Operations, deployment, recovery and evidence handoff

### Operations 1. Authority and reading rule

**Documentation only. No current-health verification was performed.** No live runtime/configuration, `.env`, credentials, player stores/records, services, tasks, game or VM was inspected or changed for this handoff. The only database opened was a new authored in-memory fixture for validating the documentation SELECTs. [H04] Paths below are established **record bindings**, not existence or health checks made now. Keep sanitized source/manifests separate from protected operational recovery material. IDs such as historic PIDs, sessions and task-engine lifetimes are evidence of an old observation, never targets for a new stop/start. [O01][O13][O18][O33]

The owner has closed feature development. Preserve delivered Phases 5–8 and earlier accepted foundations, original claims/journals/UNKNOWN, accepted facts/public UUIDs, credit history, evidence and backups. Phase 9 is indefinitely deferred; Phase 10 research is closed without classes; Phases 11–12 were never started and are closed out undelivered. No client mods, required or optional, no new hook branch, cleanup, shutdown or redeployment follows. Current canonical closeout sections override older “CURRENT” or pending-approval paragraphs; do not execute retained historical instructions. [O01][O02][O03][O36][O38]

`inventory.json` is the machine-readable surface index. `[E##]` refers to a record in `evidence.json`: exact source path, literal line range, raw-byte source hash and evidence category. A static contract is not activation proof; a later acceptance record supplies that separate level. No fresh runtime acceptance is claimed by recomputing documentation hashes. [O01][O46][O47]

### Operations 2. Recorded paths and ownership

| Surface | Established location / binding | Basis and limitation |
|---|---|---|
| Canonical project notes | `C:/PGN/SWBFII/docs/hermes` | Read authority for this task; preserve earlier records. [O01] |
| Accepted editable/source snapshot | `C:/PGN/staging/phase4-shortcodes-dev` | Frozen Phase 8 acceptance covers 2,134 source files. This is not a complete recovery checkout; see missing importer/tools below. [O32][O46] |
| Website editable source | `C:/PGN/staging/phase4-shortcodes-dev/website/source` | SvelteKit static build with PHP; no production Node web service. [O05][O46] |
| Accepted Phase 8 website artifact | `C:/PGN/staging/p8-coinflip-51dd7b77/parent-web-build-172de82c/source/build` | Sealed 35-file build mapped by payload manifest; do not use a stale default `build` folder. [O46][O32] |
| Actually served website | `C:/xampp/htdocs/helvete/swbfii` | Apache/PHP, public `https://helvete.pizza/swbfii/index.html`; profile route `/swbfii/player/?id=<PUBLIC_PGN_UUID>`. Do not edit generated deployment by hand. [O13][O14][O45] |
| Private application root | `C:/PGN/SWBFII-Recorded` | Outside served roots; configs, data, state/audit, releases, retained runtime and recovery material. No private material in docs bundles. [O13][O44] |
| Selected application/bot runtime | `C:/PGN/SWBFII-Recorded/phase5-runtime-20261122` | The folder name remains Phase5 even after Phase6–8 overlays. Selected bot entrypoint is `discord-bridge/src/index.js` below it, not the older historical bridge directory. [O19][O46][O51] |
| Native Admin | `C:/PGN/SWBFII/SWBF2Admin/SWBF2Admin.exe` | Canonical installed-compatibility record identifies path; Phase6 later installed the tested Framework4.8 producer/security build. Do not assume the original executable hash is current. [O61][O26][O63] |
| Native vendor statistics | `C:/PGN/SWBFII/SWBF2Admin/SWBF2Admin.sqlite` | Vendor source remains read-only to PGN features; not a fixture or backup to publish. [O13][O40] |
| Native game | Admin-managed `BattlefrontII` child | Preserve fresh actual native executable/command/cwd/environment/account and lineage from protected recovery preimages. Exact current game executable path is not established in the sanitized sources reviewed; do not guess a GOG install path. [O23][O33] |
| PHP | `C:/xampp/php/php.exe` | Accepted host PHP8.2.12 ZTS x64 / SQLite3.39.2; exact selected INI filename remains undocumented here. [O13][O44] |
| Operator repository tools | `C:/PGN/repos/swbfii-server/scripts` | This is the documented backup/operator tooling location, not the accepted source snapshot or permission to run an exporter over it. [O13][O22] |
| Encrypted recovery root | `C:/PGN/backups` | Established encrypted 7-Zip/header-encrypted/SHA-256 workflow; no second root/product, automatic deletion or retention job. [O15][O40][O44] |
| Phase8 protected recovery | `C:/PGN/SWBFII-Recorded/state/p8live-ca2e2608` | Private preimages/native/task/environment restoration mapping; referenced, not read or packaged. [O32][O33] |
| Challenge selection preservation | `C:/PGN/SWBFII-Recorded/state/chfix-169c6484` | Permanent full original records/decision, not a script to replay. [O35] |

#### Fixed data/config/state roles

All following paths are relative to `C:/PGN/SWBFII-Recorded`; these are **path/schema roles**, not copied private values. They are grounded in accepted typed source plus actual activation records. Do not open them in a public evidence collector. [O13][O24][O26][O29][O32]

| Authority | Store | Config and coordination |
|---|---|---|
| Recorded identities/statistics | `data/recorded.sqlite` | `config/production-activation.json`, `config/profile-reader.php`, `state/import-state.json`, retained `state/writer.lock`; frozen import release unchanged. [O41][O42][O44] |
| Private linking | `data/links.sqlite` | `config/discord-linking.json`; shared `state/writer.lock`; short-code linking schema3 was activated in Phase4. [O53][O17] |
| XP/nicknames | `data/progression.sqlite` | `config/progression.json`; same shared writer lease; schema1. [O54][O19] |
| Lifetime badges | `data/achievements.sqlite` | `config/achievements.json`, **separate** `state/achievements-writer.lock`. [O24][O55] |
| Calendar challenges | `data/challenges.sqlite` | `config/challenges.json`, **separate** `state/challenges-writer.lock`, immutable `state/challenge-outbox`; producer baseline/latch must remain intact. [O56][O26][O58] |
| Credits and Coin Flip | `data/economy.sqlite` | `config/economy.json` and independent `config/coinflip.json`; shared `state/writer.lock`. CoinFlip migration002 upgraded economy to schema2; there is no second settlement/balance store. [O59][O60][O32] |
| Current-site recovery pairing | No database | `config/backup-site-pairing.json`, separate from immutable importer release/config identity. [O22] |

#### Task, service and native-session context

- The exact task names in retained accepted operational source are **`\PGN SWBF2 Discord Bridge`** and **`\PGN SWBFII Dropbox Backup Upload`** (root task folder). This is a historical source binding, not a fresh task enumeration. Later actual acceptance restored the original policy/security and both enabled states, with one SYSTEM/session-0 bridge. Do not confuse these with Windows service names or re-install them. [O51][O50][O33]
- The bridge uses Node ESM and Discord.js14.27.0/dotenv17.4.2; package declares Node>=20. Historical host metadata selected Node24.11.1 and PHP8.2.12; these do not establish the current Node executable path or running version now. Package `version:1.3.0` is a baseline label, **not** a unique Phase8 release identity. [O52][O62]
- SWBF2Admin controls the game over its runtime/RCON integration; HK-47 uses authenticated local WebAdmin for relay/status/team enforcement, not a direct RCON client. Bot private PHP process ports and Apache public readers share fixed contracts, not an HTTP administration API. [O05][O54][O55][O57][O59]
- Preserve the approved native `admin` console/account/launch context and separate ordinary `RDC` administration. Session2 is a historical accepted observation, not a safe session target to hard-code. The game/Admin remain native applications, not a new service. Keep the retained native hosting processes alive; they were intentionally retained for application continuity, not abandoned workers to kill. Never run manual `start_bridge.bat` alongside the task-managed bridge. [O15][O23][O25][O33][O40]
- Apache was accepted as2.4.58/LocalSystem; no exact service name or complete alias inventory is provided in reviewed records. LocalSystem is an accepted privilege residual, not an ACL sandbox. No Apache restart was required for the earlier static/PHP site publication; later infrastructure changes still require their own scope. [O13][O14][O45]
- Admin's delivered producer remains .NET Framework4.8 with System.Data.SQLite1.0.119; the selected source is tag1.3.4 commit `b08bed0422066152a438725a6c93163fca6ab0c4`. The later accepted Bcl.Memory10.0.15 override preserved52original direct versions, making53direct. A .NET10 candidate or old same-version1.3.0.0 executable is not an interchangeable recovery artifact; no reproducible-build/publisher attestation is claimed. [O61][O26]

### Operations 3. Release and evidence identities

| Checkpoint | Accepted identity and evidence distinction |
|---|---|
| Phase3 initial owner acceptance | Package `PGN-SWBFII-Phase3-Host-Deployment-Review-v2-c1b539d97493.zip`; commit `c1b539d97493c477bc9ff32a17e5009bc51c0dc9`; package SHA256 `ea67800f1f198e48571db43da79e88c2f0044209ffa765c6265f9a55c72a3c5f`; release **`pgn-phase3-c1b539d97493c477`**. [O12] |
| Phase4 closeout | Current-at-closeout revision `0f3746679fa46d83bd2613a5a0982af2caf0e5bd`; real human cycle at `853ead6139229afa38252cc898440022a6f5959c`; original frozen `82ff0274a1f1838c61a817b339743d7d17572ef7` and import baseline `07d615208f6488ce9d4ff1fdd6ad3094d9b79b77` retain distinct provenance. These are not new rollback targets. [O16] |
| Phase5 current-site pairing | `pgn-phase5-site-20261122-bce52077`,33paired files; separate runtime folder above. [O22][O19] |
| Phase6 badges then challenges | Badge site `pgn-phase6-site-20261127-1b8f3d62`,42included files; challenge site `pgn-phase6-challenges-20261130-de56aa5c`,53members; activation `2026-11-30T16:14:17Z`. [O24][O26] |
| Phase7 live | `C:/PGN/staging/p7live-5ab01192`; current-site snapshot `pgn-phase7-economy-20261202-5ab01192`,63members; sealed35-file build, not default source build. [O30][O31] |
| Phase8 source and live | Source acceptance `C:/PGN/staging/p8-coinflip-51dd7b77`; live operation `C:/PGN/staging/p8live-ca2e2608`; current-site identity **`pgn-phase8-coinflip-20261203-ca2e2608`**,68members, prepared December3 and published December4. Exact56mapped payload paths:29writes,27identical no-writes.35build outputs are not the68member current-site snapshot. [O32][O46] |
| Post-Phase8 challenge resolution | `C:/PGN/staging/chfix-169c6484`; verified `2026-12-05 04:17 UTC`; supersedes the older challenge qualification, does not alter source seal or financial history. [O35] |
| Phase9 | `C:/PGN/staging/p9-pve-e68f961f/source` contains accepted pure-controller work; no runtime adapter/scheduler deployment. Final `p9-native-6e986486/ai-distinct-map-observation` negative adoption result, then indefinite deferral. [O36][O37] |
| Phase10 | `C:/PGN/staging/p10-classes-67c6096c/REPORT.md` retained; final `C:/PGN/staging/p10-vanilla-closeout-2b0f0c8a/CLOSEOUT.md`; research closed, no classes implemented. [O38][O39] |

**Never “update the release” by editing `production-activation.json`, field order/types, budgets or `import-state.json`.** Its durable identity binds those inputs, including the frozen Phase3 release. Mutable current-site pairing was introduced precisely to avoid breaking importer identity when a later website is deployed. [O22][O42]

### Operations 4. Daily read-only observation versus maintenance admission

This checklist is handoff guidance for an already authorized human operator, **not actions performed now and not a new monitoring schedule**. No new diagnostics, public administration endpoint, credential export or automatic repair is authorized. Observation failures should retain sanitized evidence and stop escalation at the applicable scope boundary. [O01][O40][O45]

#### Non-mutating observation checklist

1. Inspect existing task state/last result and exact current process lineage privately: expected one selected task-managed bridge, original uploader policy, Admin-managed native game. Do not start, stop, enable or “repair” a task based on stale PIDs or an old receipt. [O33][O50][O51]
2. Use normal public pages and **known moderator-supplied** profile links, not name matching or a fabricated UUID. Homepage static “Live” text is not a health probe. For a selected known profile, statistics, XP/nickname, badges, challenges and credits panels should independently show actual ready data or honest unavailable state. A 503 does not mean zero progress and does not justify reset/reimport. [O05][O18][O35][O54][O55][O58][O59]
3. If private operational read authority exists, use the established read-only status/prepare paths and authenticated Admin status, **not** a chat-poll operation that drains a queue. Native prepare verifies capability/state, not human delivery or a wager. Never send a test purchase, adjustment, CoinFlip or false attestation as a health check. [O23][O27][O31][O34][O57][O60]
4. Inspect existing sanitized backup/upload result summaries and archive/checksum presence privately. Distinguish “archive created/content verified” from “uploader copied” and “remote size check”; no one implies a full restore. Do not read/decrypt archives or launch the backup producer as a routine online check. [O15][O18][O33][O47]
5. Under existing read-only outbox permission, inspect count/bytes and gap/baseline/latch status without changing records. At each explicit maintenance, compare to10,002files/32MiB and256KiBper record; ingestion does not compact. Get reviewed capacity expansion before exhaustion; never purge, silently rotate or rebaseline. Historic3files/15,995bytes (Phase6) and286files/80,155bytes (Phase7) are stale snapshots, not today's counts. [O28][O31][O58]
6. Public malformed/unknown IDs have documented400/404 and private config/library paths403; never damage live config/database to test unavailable states. Any newly discovered privacy failure needs a separate bounded response, not an infrastructure rewrite. [O14][O30][O45]

#### Mutation admission is separate

Imports, ingestion, reward processing, migrations, pause/resume controls, configuration/site changes, registration and backup/native interruption are mutations or operational side effects. Each needs its applicable owner-approved scope, current target identity, writer/native/task exclusion, fresh protected preimages, backup and restoration readiness, bounded intent and clear stop conditions. Do not acquire one shared lease twice or assume it serializes separate badge/challenge writers or outbox publication. No automatic retries, new schedules, account/ACL changes, redeployments or old maintenance-runner replay. Unknown outcomes and existing holds are retained, not cleared. [O01][O25][O40][O43][O45][O47]

### Operations 5. Manual import and derived-feature processing

**There is no automatic import/processing feed.** Dropbox upload copies completed encrypted archives only; it neither creates backups nor imports games. Source importer, XP, badges, calendar evidence and economy are separate explicit steps. PGN never writes vendor data. Public GET/profile calls do not initialize, ingest or process anything. [O15][O23][O28][O29][O40][O57][O59]

#### Order for a future separately approved manual batch

This is a conservative dependency-aware handoff sequence, not a new orchestration tool or an assertion that XP must precede badges/economy. Those projections independently consume admitted recorded facts; calendar processing additionally needs validated notification evidence. Only explicitly admitted operations run. [O54][O55][O58][O59]

1. **Admit the operation, do not replay deployment.** Identify the existing accepted ledger/config/source generation/season, latest state and current writers; preserve exact pending intent and any unknown files. Initial initialize/migrate/register/history backfill are completed historical actions. No changing policy, new generation, re-registration, broad selections or silent hold clearing to make progress. [O42][O43][O44][O45]
2. **Recorded admission first.** Use the installed accepted production importer, selected host PHP and privately verified INI, fixed `config/production-activation.json`, and `--production-activation --config <absolute-file>` on every verb. `status` then one bounded `run-once` is the existing incremental contract. Do not invoke synthetic `pgn-identity/bin/*` CLIs against production. The allowed source snapshot here lacks the importer production directory and old scripts; the exact current installed CLI executable-file binding must be resolved from protected release records before execution. Do not substitute a new importer or guess it from a path template. [O41][O42][O43][G01]
3. **Inspect semantic results, not only exit0.** `CYCLE_BUDGET` is incomplete and allows only another explicitly decided bounded continuation; `CYCLE_COMPLETE` plus `cycle_complete:true` completes both frozen source and receipt passes. `CYCLE_PAUSED`/holds can return successful command status and still forbid admission. `CYCLE_IMPORT_UNCERTAIN`, missing acknowledgement/state-save or unknown `.next` requires preservation and reviewed exact-intent recovery, not a blind new run. Completed later cycles resweep old/lower IDs and late completions, not just append-follow. [O43][O45]
4. **XP/nicknames next, on admitted selections only.** Under the runtime's `pgn-progression/production/pgn-progression-production.php`, fixed `config/progression.json`, explicit `--maintenance process` receives `action,selection,operation`; selection is at most100distinct exact `{game,player}` items. Those private admitted source-game numbers and canonical UUIDs are chosen privately; no identifiers belong in public logs/docs. Do not initialize again. Replays must not duplicate BASE awards; changed/missing/held/unprocessed history stays unavailable. [O54][O19]
5. **Lifetime badges independently.** `pgn-achievements/production/pgn-achievements-production.php --config <fixed achievements config> --maintenance process` with `action,selection,operation`, at most100distinct admitted items. Serialize its separate achievements lease; do not rely solely on `writer.lock`. No stock-medal inference or gameplay grant. No badge hold-repair command exists. [O55][O24]
6. **Calendar evidence then challenge processing.** Preserve original UTC notification recognition/event/run/game binding and immutable activation/baseline/latch. For `pgn-challenges/production/pgn-challenges-production.php`, fixed challenges config: explicit `--maintenance ingest` takes only `{"action":"ingest"}`; then `--maintenance process` takes `action,selection,operation`. Recorded import and evidence arrival may occur in either order; successful challenge reads require genuine admission plus a complete validated evidence snapshot. Never date games by import day, guessed vendor timestamp or current clock. Shutdown/preativation exclusions are not fabricated normal ends. [O57][O58][O26]
7. **Economy after recorded admission.** Use the **separate** `pgn-economy/production/pgn-economy-maintenance.php --config <fixed economy config> --operation process`; input `action,selection,operation,now`, at most100admitted facts. Normal economy RPC has no maintenance flags. Every positive-point eligible player-match earns10credits once; NULL/nonpositive earns zero, not a hold bypass. No blanket historic replay, purchase, adjustment or wager is part of routine admission. [O59][O29]
8. **Read back exact effects and stop.** Compare bounded applied/replayed/held outcomes and current profile readiness without exporting private rows; retain operation intent and receipts. The XP/badge/challenge/economy projections are independent and cannot be substituted for each other. Refused/uncertain work is not a zero or permission to restart the whole pipeline. New observations may legitimately make an unprocessed projection temporarily unavailable. [O43][O54][O55][O58][O59]

These relative CLI paths are module interfaces beneath the retained runtime, not freshly verified live executable pins or turnkey commands. Use current protected release bindings and real private authority, never invented actor/guild/config values. The importer path gap specifically blocks a copy-and-run import recipe in this public handoff; the canonical implementation/runbook is the contract, not permission to run it. [O01][O41][O43][G01]

#### Financial and challenge maintenance controls

CoinFlip already migrated economy1→2 and was explicitly resumed during accepted activation. Do not migrate/resume/register it again. Its separate maintenance CLI `pgn-economy/production/pgn-coinflip-maintenance.php` admits exactly `migrate,pause,resume,audit`; these require genuine configured moderator/guild authority and unique immutable request identity, with private reason for pause/resume. Audit is private, not public history. Normal CoinFlip dispatch is only prepare/flip, native server RNG/time, stake5, win total payout10,30-second cooldown and100daily stakes in America/Chicago. No real money, transfers or cash-out. Never use a wager as a readiness probe. [O32][O60]

Corrections are reviewed append-only compensation/named resolutions under fixed private plans, not mutable-balance edits, new operation-ID retries or source-hold bypasses. Upstream unreadable/held facts cannot be repaired by economy review. The accepted one-match calendar record selection is already complete: do not execute its old script, discard originals or reclassify other matches by analogy. [O35][O59][O60]

### Operations 6. Backups and restore restrictions

#### Established workflow, not an online script to run

- Producer: `C:/PGN/repos/swbfii-server/scripts/Backup-PGNSWBF2Private.ps1`, accepted compatibility SHA256 `1df711784aa76c662b183dbc925d423372b5ee32133a73cd73e9d1804dddb299`. Actual producer source is outside this task's read authority; the canonical closeout and sanitized contract establish its known binding, not a fresh live hash. [O22][O47]
- Existing-state backups use **Ready** mode with actual approved PrivateRoot/SiteRoot/frozen ReleaseId and `BackupSitePairPath=C:/PGN/SWBFII-Recorded/config/backup-site-pairing.json`. The original Baseline/absence option is not valid for the existing ledger. Keep the Phase3 release/import identity fixed, while current-site pairing covers the actual served retained asset set. Host shims `api/config.php` and `api/profile-config.php` are excluded from site-equality comparison only; they are still private archive inputs. [O22][O44][O47]
- Before a new archive, explicitly approve native/bridge interruption and exclude all relevant writers/private RPC, game/Admin and uploader-publication overlap. Shared `writer.lock` alone is insufficient: separately quiesce/guard badges and challenges, and coordinate immutable producer/outbox publication under its actual contract. Dirty/uncertain SQLite families refuse; do not delete journals/WAL/SHM to appease a guard. The unchanged producer's static inventory is not proof of separate-writer serialization. [O25][O28][O47][O60]
- Preserve fresh exact native/task/context/preimages before shutdown, not old PIDs. Take locally masked private password input through the established owner channel, never chat/tool arguments/docs. Keep recovery mappings for the3Admin program changes and outside-root producer XML; vendor data/config backups alone do not contain those deployed program changes. Restore the matching reviewed program/dependency/XML set, not an arbitrary version1.3.0.0 EXE. [O23][O27][O31][O61]
- Verify actual ciphertext and checksum, native archive integrity/password test, unique decrypted membership, manifest and every required byte/hash; record whether all payloads or only selected members were checked. Later Phase7/8 proofs verified all payloads. Keep local archives. Restoring tasks/native applications means exact prior owner/session/command/cwd/environment/security and one selected bridge, with actual readback; archive success is not restoration. [O22][O25][O31][O33]
- Uploader task is the existing hourly **`PGN SWBFII Dropbox Backup Upload`**. It uploads already-completed archives/checksum sidecars; no new forced upload, retention policy, remote-SHA comparison or import schedule is implied. Earlier remote proof was size-only, not downloaded SHA verification. Do not describe encryption/integrity as AEAD or claim secure erasure. Privileged native password-argument exposure remains a documented residual. [O15][O18][O31][O40]

#### Most recent reviewed Phase8 archive receipts

| Snapshot | Recorded archive | Payload and ciphertext SHA256 |
|---|---|---|
| Prechange | `C:/PGN/backups/PGN-SWBFII-Private-2026-12-04_214852-4911bc68e73641cabc40610016b6c57a.7z` |21,524payloads +1manifest; `8CAB9CF96E5D31E3039F3D5E71FC8FA051D4B73E8ACEC0C41DF90ACB0C27617B`. [O48] |
| Postchange | `C:/PGN/backups/PGN-SWBFII-Private-2026-12-04_221710-55968d6e673d495dab493ebea5884cbe.7z` |21,708payloads +1manifest; `DD57D8396252E44FF2B479D096C90E7F46E7D539B41727D7E2CDB7BB597424C2`. [O49] |

Both receipts report all actual payload sizes/hashes and duplicate/missing/extra rejection. **Neither is a full application restore drill.** The postchange backup predates later startup/verification and the separate challenge intake selection; do not claim those later actions are inside it. Its original three challenge records were preserved and matched the selected operation's retained input hashes. No fresh archive/cloud transfer was created or inspected for this closeout. [O33][O35][O48][O49]

#### Recovery decisions

| Situation | Safe boundary for separately approved recovery |
|---|---|
| Website regression, healthy data | Prefer coherent website/assets/private-shim rollback with compatible reader; keep **newest healthy ledger, public UUIDs, all facts/holds/state/config identity and economy**. Do not rewind financial stores to undo HTML. [O45][O34] |
| Import acknowledgement/state uncertainty | Stop new admission; preserve exact pending IDs, season/config/order/types, stage/`.next`, receipts/holds and ledger. Missing ack does not prove rollback. Only reviewed exact-intent recovery; no skip/cursor edit/new generation. [O43][O45] |
| Held, corrupt, unknown or foreign state | Preserve before any attempt. No hold deletion, marker auto-clear, SQL repair, migration checksum edit, down-migration, reinitialization or assumed absence. Settled selected markers were recovered only for exact owned lifetimes after exclusion; never treat those examples as a generic clear-HOLD recipe. [O18][O23][O45] |
| Real PGN data loss | Preserve newest possible state first; separately review a coherent known-good code/config/data/state recovery, immutable migrations and UUID/fact compatibility before resume. A backup older than public UUIDs may cause new identities on reimport: do not resume or publish until reconciled. [O41][O45] |
| Vendor restore/reset | Same-lineage restore is not automatically a new generation; review immutable facts/holds. Genuine replacement/reset needs owner-approved new generation without merging old UUIDs or rewriting accepted PGN facts. PGN recovery and vendor recovery are distinct decisions. [O45][O40] |
| Challenge capacity/gap/conflict | Preserve every outbox/baseline/latch/history file; no compaction, purge, silent rotation or current-clock reinterpretation. The already resolved pair has no remaining hold, but does not grant a general repair interface. [O28][O35][O58] |
| Financial activity after cutover | Do not restore a prechange economy over legitimate newer activity. Use reviewed compensating history/targeted recovery; ownership, audit, idempotency and spent credits cannot be discarded as deployment rollback. [O34][O59][O60] |

### Operations 7. Acceptance caveats and unresolved handoff bindings

- Phase0–2A are local/source checkpoints, not independent live-feature acceptance. Phase3 production acceptance is owner-written evidence; later genuine installed-native/HTTP/Edge results are separately labelled. All are historical, not today's service check. [O04][O06][O09][O12][O19][O27][O30][O33]
- Phase4's owner-accepted negative/ambiguous/all-origin/pacing evidence and inconclusive SDK attribution stay qualified; linking is moderator-attested current session, not proven human/historical ownership. No self-service profile-ID finder or public identity directory was delivered. [O17][O18][O40]
- The Phase5 PHP backend review never completed; functional acceptance amendment remains explicit. `/nickname` retains restricted default visibility, not promised ordinary-member UI availability. Phase7/8 ordinary-member registration/readback does not prove human Discord delivery, physical phones or real-player settlement. [O20][O21][O31][O34]
- **Challenge qualification is resolved, not still open:** the original Phase8 report/seal remains unchanged; `Calendar_Challenge_Record_Resolution.md` is the later accepted source of status. Its “Phase9 unstarted” sentence is itself historical and superseded by Phase9's final indefinite deferral. [O34][O35][O36]
- **Missing/importer gap [G01]:** the permitted source snapshot has `pgn-identity/src` and migrations but no `pgn-identity/production/pgn-production.php`; it also lacks the original `scripts`, root recovery README, bridge startup/task installers and `website/live-deployment` tree. Canonical notes reference those historical/operator locations; absence in this snapshot does **not** prove absence on the host or deletion. No forbidden broader filesystem/runtime search was made. Resolve exact installed importer/INI and original operator-tool source from approved protected records before maintenance; do not fabricate, install or substitute missing source. [O41][O43][O44][G01]
- **Other undocumented current bindings [G02]:** exact current Node binary path, full native game executable path, Apache service name/complete aliases, task triggers/security descriptors and detailed protected launch arguments are not provided in the sanitized sources reviewed. Task **names** are historical source bindings plus later policy-restoration evidence, not newly enumerated tasks. Their absence from this public document is not an operational failure. Retain private records rather than printing environment or credentials. [O13][O18][O33][O51][O62][G02]
- No full application restore drill or independent remote SHA256 comparison is claimed. No new service, importer cadence, permission hardening, client mod, build/test, wager, Git publication or live action occurred. Final closeout preserves production, it does not authorize shutdown/deletion/redeployment. [O01][O02][O15][O33][O40]

## Developer source references


- [T1] `C:/PGN/staging/project-closeout-docs-20261206/verification/source-acceptance-check.json:1-10`

- [T2] `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/Roadmap_Phases_5_12.md:1-484`

- [T3] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/pgn-coinflip-production.php:1-14`

- [T4] `C:/PGN/SWBFII/docs/hermes/Phase_8_CoinFlip_Live_Activation.md:1-49`

- [T5] `C:/PGN/SWBFII/docs/hermes/Calendar_Challenge_Record_Resolution.md:1-25`

- [T6] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/src/Identity.php:11-28`

- [T7] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/src/ImportCore.php:8-10`

- [T8] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/src/ImportCore.php:1-512`

- [T9] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/production/ProductionLinking.php:1-207`

- [T10] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/production/ProductionProgression.php:1-33`

- [T11] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/production/ProductionAchievements.php:1-33`

- [T12] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/production/ProductionChallenges.php:1-20`

- [T13] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/ProductionEconomy.php:1-28`

- [T14] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-bridge-owner.js:1-163`

- [T15] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-json-client.js:1-33`

- [T16] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/player.php:1-37`

- [T17] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/producer/NotificationClock.cs:1-14`

- [T18] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/producer/DurableOutbox.cs:1-44`

- [T19] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/producer/ProducerBootstrap.cs:1-28`

- [T20] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/ProductionContext.php:1-48`

- [T21] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/migrations/002-coinflip.sql:1-9`

- [T22] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/migrations/001-foundation.sql:1-83`

- [T23] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/migrations/002-recorded-statistics.sql:1-61`

- [T24] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/schema.sql:1-24`

- [T25] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/migrations/001-progression.sql:1-72`

- [T26] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/migrations/001-achievements.sql:1-46`

- [T27] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/migrations/001-challenges.sql:1-25`

- [T28] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/migrations/001-economy.sql:1-21`

- [T29] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/migrations/001-foundation.sql:13-41`

- [T30] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/RecordedProfile.php:105-171`

- [T31] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/RecordedProgressionReader.php:1-75`

- [T32] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/Progression.php:1-148`

- [T33] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/RecordedProfile.php:1-173`

- [T34] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/src/ImportCore.php:158-181`

- [T35] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/leaderboard.php:140-183`

- [T36] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/production/ProductionContext.php:1-72`

- [T37] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/Storage.php:1-116`

- [T38] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/ProductionContext.php:30-47`

- [T39] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/src/LinkingEngine.php:1-378`

- [T40] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/Nicknames.php:1-193`

- [T41] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4.js:62-98`

- [T42] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-commands.js:1-25`

- [T43] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/ProductionCoinFlip.php:1-21`

- [T44] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/src/CoinFlip.php:1-84`

- [T45] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/src/Engine.php:1-215`

- [T46] `C:/PGN/staging/phase4-shortcodes-dev/website/source/src/routes/player/+page.svelte:1-354`

- [T47] `C:/PGN/staging/phase4-shortcodes-dev/website/source/README.md:1-66`

- [T48] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/progression.php:1-42`

- [T49] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/achievements.php:1-42`

- [T50] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/challenges.php:1-42`

- [T51] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/economy.php:1-42`

- [T52] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/leaderboard.php:1-236`

- [T53] `C:/PGN/staging/phase4-shortcodes-dev/website/source/README.md:34-36`

- [T54] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/.htaccess:1-11`

- [T55] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/ProgressionProfile.php:1-49`

- [T56] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/AchievementsProfile.php:1-23`

- [T57] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/ChallengesProfile.php:1-21`

- [T58] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/EconomyProfile.php:1-40`

- [T59] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/ProductionEconomy.php:11-13`

- [T60] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/swbf2-admin-client.js:1-110`

- [T61] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/production/pgn-linking-production.php:1-28`

- [T62] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/production/pgn-progression-production.php:1-22`

- [T63] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/production/pgn-achievements-production.php:1-22`

- [T64] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/production/pgn-challenges-production.php:1-22`

- [T65] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/pgn-economy-production.php:1-14`

- [T66] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/pgn-economy-maintenance.php:1-25`

- [T67] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/pgn-coinflip-maintenance.php:1-17`

- [T68] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/index.js:1-366`

- [T69] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/bin/phase4-registration.js:1-55`

- [T70] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-recovery-cli.js:1-23`

- [T71] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/XpHistory.php:1-89`

- [T72] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase5-nickname-commands.js:1-8`

- [T73] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase7-commands.js:1-7`

- [T74] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase8-commands.js:1-6`

- [T75] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4.js:1-329`

- [T76] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4.js:250-303`

- [T77] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/config.js:1-130`

- [T78] `C:/PGN/SWBFII/docs/hermes/Phase_3_Activation_Implementation.md:1-172`

- [T79] `C:/PGN/SWBFII/docs/hermes/Phase_3_Activation_Implementation.md:131-143`

- [T80] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/src/Evidence.php:1-58`

- [T81] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/README.md:15-37`

- [T82] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/src/Engine.php:1-127`

- [T83] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/src/Engine.php:1-90`

- [T84] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/src/ImportCore.php:347-439`

- [T85] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-settings.js:1-34`

- [T86] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/production/ProductionContext.php:1-81`

- [T87] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/production/ProductionContext.php:1-73`

- [T88] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/production/ProductionContext.php:1-75`

- [T89] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/CoinFlipContext.php:1-32`

- [T90] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/profile-config.example.php:1-13`

- [T91] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/progression-config.example.php:1-17`

- [T92] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/README.md:68-90`

- [T93] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/README.md:41-62`

- [T94] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/package.json:1-18`

- [T95] `C:/PGN/staging/phase4-shortcodes-dev/website/source/package.json:1-24`

- [T96] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/test/README.md:1-69`

- [T97] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/README.md:1-253`

- [T98] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/test/production.php:1-95`

- [T99] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/README.md:1-103`

- [T100] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/README.md:1-49`

- [T101] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/test/run-evidence.py:1-19`

- [T102] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/test/run-managed.py:1-26`

- [T103] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/test/run.php:1-145`

- [T104] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/test/phase8/run.php:1-59`

- [T105] `C:/PGN/staging/phase4-shortcodes-dev/tests/phase8-web/combined-native-web.test.mjs:1-48`

- [T106] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/test/calendar.php:1-59`

- [T107] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/test/persistence.php:1-98`

- [T108] `C:/PGN/staging/phase4-shortcodes-dev/website/source/README.md:5-23`

- [T109] `C:/PGN/staging/phase4-shortcodes-dev/tests/phase8-web/browser.mjs:1-34`

- [T110] `C:/PGN/SWBFII/docs/hermes/Phase_9_Controller_Verification.md:1-79`

- [T111] `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/Phase_10_Custom_Classes_Research_Checkpoint.md:1-25`

## Operations evidence references

- [O01] `C:/PGN/staging/project-closeout-docs-20261206/SCOPE.md:3-11`; SHA256 `5ad8a8bafa99c9994d0411209bdbeb01ec8872cbde077a21133d32f5c38f6fe5`.
- [O02] `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/Roadmap_Phases_5_12.md:3-9`; SHA256 `97563e868360aa1083fb558e7d3fae24bb2f3b4a81b824b1969d99663d080707`.
- [O03] `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/Roadmap_Phases_5_12.md:273-288`; SHA256 `97563e868360aa1083fb558e7d3fae24bb2f3b4a81b824b1969d99663d080707`.
- [O04] `C:/PGN/SWBFII/docs/hermes/Phase_0_Baseline.md:3-11`; SHA256 `e39d867fe60823b065770668c9745004016dfd32261e455f1cdfd6906269b195`.
- [O05] `C:/PGN/SWBFII/docs/hermes/Phase_0_Baseline.md:25-36`; SHA256 `e39d867fe60823b065770668c9745004016dfd32261e455f1cdfd6906269b195`.
- [O06] `C:/PGN/SWBFII/docs/hermes/Phase_0_Baseline.md:63-84`; SHA256 `e39d867fe60823b065770668c9745004016dfd32261e455f1cdfd6906269b195`.
- [O07] `C:/PGN/SWBFII/docs/hermes/Phase_1_Checkpoint.md:3-16`; SHA256 `d7c7583cd00130acaecca7caae084947b4e61168e850bd7ec3c5dd2ebceaa66d`.
- [O08] `C:/PGN/SWBFII/docs/hermes/Phase_1_Checkpoint.md:22-32`; SHA256 `d7c7583cd00130acaecca7caae084947b4e61168e850bd7ec3c5dd2ebceaa66d`.
- [O09] `C:/PGN/SWBFII/docs/hermes/Phase_2A_Checkpoint.md:3-7`; SHA256 `6fd92edb45421912aba9c7cebe3dfb012ad4dac24cb03d8434cc9b3ad2abfe6a`.
- [O10] `C:/PGN/SWBFII/docs/hermes/Phase_2A_Checkpoint.md:67-81`; SHA256 `6fd92edb45421912aba9c7cebe3dfb012ad4dac24cb03d8434cc9b3ad2abfe6a`.
- [O11] `C:/PGN/SWBFII/docs/hermes/Phase_2B_Checkpoint.md:3-9`; SHA256 `5bc160d1b7dd262f5e99d120810bc065818a26e45d65e83956abf9c8bb03979b`.
- [O12] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Acceptance_Checkpoint.md:3-17`; SHA256 `efa7f8c44ffca6e3dbf5aee4341f3d69b0e77e8e54ed849ceafac8f405e32ca6`.
- [O13] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Acceptance_Checkpoint.md:19-38`; SHA256 `efa7f8c44ffca6e3dbf5aee4341f3d69b0e77e8e54ed849ceafac8f405e32ca6`.
- [O14] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Acceptance_Checkpoint.md:69-83`; SHA256 `efa7f8c44ffca6e3dbf5aee4341f3d69b0e77e8e54ed849ceafac8f405e32ca6`.
- [O15] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Acceptance_Checkpoint.md:85-110`; SHA256 `efa7f8c44ffca6e3dbf5aee4341f3d69b0e77e8e54ed849ceafac8f405e32ca6`.
- [O16] `C:/PGN/SWBFII/docs/hermes/Phase_4_Current_Closeout_Checkpoint.md:3-16`; SHA256 `b4916a8cd9f11bb1ddeaf3dacf11bbb895c33d6439ab410cd95d18ec41f70a1b`.
- [O17] `C:/PGN/SWBFII/docs/hermes/Phase_4_Current_Closeout_Checkpoint.md:51-70`; SHA256 `b4916a8cd9f11bb1ddeaf3dacf11bbb895c33d6439ab410cd95d18ec41f70a1b`.
- [O18] `C:/PGN/SWBFII/docs/hermes/Phase_4_Current_Closeout_Checkpoint.md:72-86`; SHA256 `b4916a8cd9f11bb1ddeaf3dacf11bbb895c33d6439ab410cd95d18ec41f70a1b`.
- [O19] `C:/PGN/SWBFII/docs/hermes/Phase_5_Live_Activation_Checkpoint.md:19-37`; SHA256 `c11e19b209d270f76a4a75acd9da450750f8debb39c4a1547d1ce678978bd9a3`.
- [O20] `C:/PGN/SWBFII/docs/hermes/Phase_5_Live_Activation_Checkpoint.md:55-61`; SHA256 `c11e19b209d270f76a4a75acd9da450750f8debb39c4a1547d1ce678978bd9a3`.
- [O21] `C:/PGN/SWBFII/docs/hermes/Phase_5_Functional_Acceptance_Amendment.md:7-17`; SHA256 `0851f8e79c6edd13ab23defa465a7ac41cd14527f0904891518d7c1eda384f92`.
- [O22] `C:/PGN/SWBFII/docs/hermes/Phase_5_Backup_Closeout.md:3-26`; SHA256 `f8e967fded558ffa61e875227f07e99651fcf94a47e2ac084e6536e7a0b93c67`.
- [O23] `C:/PGN/SWBFII/docs/hermes/Phase_5_Backup_Closeout.md:28-46`; SHA256 `f8e967fded558ffa61e875227f07e99651fcf94a47e2ac084e6536e7a0b93c67`.
- [O24] `C:/PGN/SWBFII/docs/hermes/Phase_6_Lifetime_Badge_Live_Activation.md:13-29`; SHA256 `973519533bb5544fb932753f2f2dad8839632a9c8bb1dade2d4ad565dc95d610`.
- [O25] `C:/PGN/SWBFII/docs/hermes/Phase_6_Backup_Closeout.md:20-36`; SHA256 `1dec71cabcef181380305f85f3dfb117ba192804bf30bc5bc4fe4897e37202f4`.
- [O26] `C:/PGN/SWBFII/docs/hermes/Phase_6_Challenge_Live_Activation.md:3-12`; SHA256 `8f87b84853afb445c81e951b14fcce71fb94e1b24383e06fa073a17fe8a458f0`.
- [O27] `C:/PGN/SWBFII/docs/hermes/Phase_6_Challenge_Live_Activation.md:14-40`; SHA256 `8f87b84853afb445c81e951b14fcce71fb94e1b24383e06fa073a17fe8a458f0`.
- [O28] `C:/PGN/SWBFII/docs/hermes/Phase_6_Challenge_Live_Activation.md:42-53`; SHA256 `8f87b84853afb445c81e951b14fcce71fb94e1b24383e06fa073a17fe8a458f0`.
- [O29] `C:/PGN/SWBFII/docs/hermes/Phase_7_Credits_Live_Activation.md:3-27`; SHA256 `53961688e53355d9b33e849189859484cb6a3c8b03eb05d06bea337211a8d65b`.
- [O30] `C:/PGN/SWBFII/docs/hermes/Phase_7_Credits_Live_Activation.md:29-39`; SHA256 `53961688e53355d9b33e849189859484cb6a3c8b03eb05d06bea337211a8d65b`.
- [O31] `C:/PGN/SWBFII/docs/hermes/Phase_7_Credits_Live_Activation.md:41-64`; SHA256 `53961688e53355d9b33e849189859484cb6a3c8b03eb05d06bea337211a8d65b`.
- [O32] `C:/PGN/SWBFII/docs/hermes/Phase_8_CoinFlip_Live_Activation.md:3-18`; SHA256 `d34c42d10275c6a11bee14d5f1b9ab489cfec6685ee846ef99c004025893ea00`.
- [O33] `C:/PGN/SWBFII/docs/hermes/Phase_8_CoinFlip_Live_Activation.md:24-37`; SHA256 `d34c42d10275c6a11bee14d5f1b9ab489cfec6685ee846ef99c004025893ea00`.
- [O34] `C:/PGN/SWBFII/docs/hermes/Phase_8_CoinFlip_Live_Activation.md:39-49`; SHA256 `d34c42d10275c6a11bee14d5f1b9ab489cfec6685ee846ef99c004025893ea00`.
- [O35] `C:/PGN/SWBFII/docs/hermes/Calendar_Challenge_Record_Resolution.md:3-25`; SHA256 `90102ea76355a33e9b710a93b41d5a944770e698a0286fb5b68ec0cff29bf105`.
- [O36] `C:/PGN/SWBFII/docs/hermes/Phase_9_Controller_Verification.md:3-7`; SHA256 `d3209f74af22c7bc0178a7bdb76b0be0bd37affc3abf421999c30ef3e5afb214`.
- [O37] `C:/PGN/SWBFII/docs/hermes/Phase_9_Controller_Verification.md:47-59`; SHA256 `d3209f74af22c7bc0178a7bdb76b0be0bd37affc3abf421999c30ef3e5afb214`.
- [O38] `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/Phase_10_Custom_Classes_Research_Checkpoint.md:3-9`; SHA256 `7e094bd401305c1ebb5949b90f13532f743f6b980dfe0c754ce81d04950b90a0`.
- [O39] `C:/PGN/staging/p10-vanilla-closeout-2b0f0c8a/CLOSEOUT.md:9-34`; SHA256 `58d4f6959abc875d083b7c54af26bae94e0fade30d483918aad23bbac533642e`.
- [O40] `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/PGN-SWBFII-Server-Continuation.md:80-92`; SHA256 `387c28a07a1300a347a66135561c682f2d14817abdf4dab376e0a00cae9bae1d`.
- [O41] `C:/PGN/SWBFII/docs/hermes/Phase_3_Activation_Implementation.md:17-29`; SHA256 `4444e393a0cb0f5c0b55bacb971d8589fb27dad4cbe6e86999a39dde4e17caa1`.
- [O42] `C:/PGN/SWBFII/docs/hermes/Phase_3_Activation_Implementation.md:59-70`; SHA256 `4444e393a0cb0f5c0b55bacb971d8589fb27dad4cbe6e86999a39dde4e17caa1`.
- [O43] `C:/PGN/SWBFII/docs/hermes/Phase_3_Activation_Implementation.md:92-139`; SHA256 `4444e393a0cb0f5c0b55bacb971d8589fb27dad4cbe6e86999a39dde4e17caa1`.
- [O44] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Activation_Runbook.md:19-31`; SHA256 `45148d38af236c5346a6cdbc73ebcd0ed638bf4e25765608b8ab939f649cd3bb`.
- [O45] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Activation_Runbook.md:128-147`; SHA256 `45148d38af236c5346a6cdbc73ebcd0ed638bf4e25765608b8ab939f649cd3bb`.
- [O46] `C:/PGN/staging/p8live-ca2e2608/payload-mapping.json:23-41`; SHA256 `6fadee740801cf0dfe8be5fe3cc9c841ce4292c03fe283bdfad52824c9d65e42`.
- [O47] `C:/PGN/staging/p8live-ca2e2608/operation-contract.json:147-159`; SHA256 `2da6b343cd363ac490c452ceabb140acdc4fc8690a2b0ecbf54339a1bbd68886`.
- [O48] `C:/PGN/staging/p8live-ca2e2608/prechange-backup-complete.json:1-1`; SHA256 `dd8e97485e52f69e82b5c71712b4dd0d61421460fd53eff9553560fe1d87650d`.
- [O49] `C:/PGN/staging/p8live-ca2e2608/postchange-backup-complete.json:1-1`; SHA256 `1582a8978cda433158ecd35da18b3a875d32709479083b0372fe2a6fecdb4499`.
- [O50] `C:/PGN/staging/p8live-ca2e2608/tasks-restored.json:1-1`; SHA256 `4271778b57d885022398e71ccf6551ecc854cdb37705554508fe737996fe7125`.
- [O51] `C:/PGN/staging/phase4-shortcodes-dev/evidence/operational-task-control.ps1:1-14`; SHA256 `63566736ac4bf94892327bbc6de11a3675f0844817ad068af684787f1593bc37`.
- [O52] `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/package.json:1-18`; SHA256 `9425046c8b8f24d3b5bf317cf5d29eefad2f05c9ba0b55862fda204bad083595`.
- [O53] `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/production/ProductionContext.php:60-76`; SHA256 `066f5e871bd5bf52724bea5f9c3045325bc7cec62c36db2794865e348866ae1d`.
- [O54] `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/README.md:125-192`; SHA256 `64c31ea03b42b76431c5a38a62aa4382bb186aaa945efb12b4191966aa0bb17e`.
- [O55] `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/README.md:62-85`; SHA256 `32c8be7e21c62ff81642a50a3f6d63ef3064bb2e3be1e643feb8d9c0e9c3f69f`.
- [O56] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/production/ProductionContext.php:37-46`; SHA256 `f92f463ddcbfe389e649840f4eba8ebfb9ed53b94d532cfd50b97b3bce6a7ec9`.
- [O57] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/production/pgn-challenges-production.php:3-22`; SHA256 `9065f2ba5666ddbf2394c5a083d7c24dd31e559bb3a6b51bfa2f672befe36c85`.
- [O58] `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/README.md:5-33`; SHA256 `b4b6f905a1085cd2e7e4329434ab7ec705e25d264f64b7afd11c954166442534`.
- [O59] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/README.md:5-79`; SHA256 `1f371a59f847b1c211caf1f63f93eda7b8dcb6421294c6081e93f8a0bf7c1a27`.
- [O60] `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/README.md:129-149`; SHA256 `1f371a59f847b1c211caf1f63f93eda7b8dcb6421294c6081e93f8a0bf7c1a27`.
- [O61] `C:/PGN/SWBFII/docs/hermes/Phase_6_Admin_Framework48_Producer.md:17-41`; SHA256 `6807fb0ef84cf68312981eef3374e5940109d642d9601e1e5071ad5a7d009794`.
- [O62] `C:/PGN/SWBFII/docs/hermes/evidence/phase4-host-metadata-owner.json:1-1`; SHA256 `bd2a10d526da6c7311e83396075266a7dcf81675efdd47db583eb536368dd0a3`.
- [O63] `C:/PGN/SWBFII/docs/hermes/Phase_6_Admin_Installed_Compatibility.md:7-16`; SHA256 `b590abd0a150ac7ae95a85f95b9877ef3eb512e82fdaf90f22b3624318d3ae9d`.

## Handoff preparation references

- [H06] `C:/PGN/SWBFII/docs/hermes/Phase_3_Activation_Implementation.md:68-106` — Seven historical production-writer verbs and explicit acknowledgement/config/selected INI contract; SHA256 `4444e393a0cb0f5c0b55bacb971d8589fb27dad4cbe6e86999a39dde4e17caa1`.

- [H01] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Acceptance_Checkpoint.md:23-38` — Recorded public site and private path bindings; owner-attested initial acceptance; SHA256 `efa7f8c44ffca6e3dbf5aee4341f3d69b0e77e8e54ed849ceafac8f405e32ca6`.
- [H02] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/migrations/001-foundation.sql:13-40` — Source-row mapping and revisioned aliases; SHA256 `245270f3651820654550ae6083073916781403120902319280b2fe6e0c11441f`.
- [H03] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/RecordedProfile.php:104-124` — Canonical public UUID and mapped latest alias lookup; SHA256 `83141c32ca121eb139d877e66ab2e3030257daa162d3291cd857e3c28e401bf1`.
- [H04] `C:/PGN/staging/project-closeout-docs-20261206/verification/profile-lookup-example.json:1-22` — Nine authored in-memory SELECT example checks; no private data; SHA256 `036e3a74da8ad2c2832e9f93c86659a30e8873e31cd58a8affafdc2a6d5acad0`.
- [H05] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Activation_Runbook.md:35-44` — Recorded frozen writer/source/migration layout; see linked exact CLI contract; SHA256 `45148d38af236c5346a6cdbc73ebcd0ed638bf4e25765608b8ab939f649cd3bb`.
