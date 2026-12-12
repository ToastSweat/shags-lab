[Phase notes](Phase_Completion_Notes.md) · [Technical handoff](Technical_Handoff.md) · [Function index](Function_Index.md)

Final operator reference. Readable without a development background; source-pinned for handoff. It is not a deployment, health check, data export or authorization to run maintenance.

**Contents:** [Status](#status) · [Quick start](#quick-start) · [Routes/profile finding](#urls) · [Website controls](#website) · [Profile panels](#profile-panels) · [Public APIs](#public-api) · [Discord permissions](#discord-permissions) · [Linking commands](#linking) · [Nickname/credits/CoinFlip](#cosmetic-slash) · [Prefix utilities](#prefix) · [In-game commands](#game-commands) · [Earning rules](#earning) · [Bridge functions](#bridge) · [Private maintenance](#maintenance) · [Failures](#support) · [Not delivered](#not-delivered) · [Limits/questions](#questions) · [Coverage](#coverage) · [Sources](#sources)

<a id="status"></a>
## 1. What is delivered, and what this reference proves

The owner closed feature development. Phases 5–8 are delivered/accepted; earlier website/statistics/linking and bridge foundations remain. Phase 9 dynamic PvE is indefinitely deferred, Phase 10 research is closed with **no custom classes delivered**, and Phases 11–12 were not started and are excluded from the closed release. Award-weapon/native-hook work is dropped. There are no required **or optional** client mods in any phase. Closing documentation does not shut down services, delete source/evidence, or authorize another experiment. [U001:3-9] [U001:273-288]

This reference separates **accepted historical deployment evidence** from **behavior supported by the inspected source**. No live HTTP, Discord, Admin, database, game or process operation was performed for this reference. Historical ready panels, balances, command registration and backup checks are point-in-time observations, not current health guarantees. Imports and every later earning/ingestion/processing pass remain manual. Source defaults are not evidence of current runtime settings. [U002:17-25] [U003:57-71]

The old challenge hold in the Phase 8 activation report is **superseded**, not still pending: the owner-selected interrupted/shutdown record contributes no calendar progress; the contradictory unaccepted completion pair was retired from active intake with original evidence retained. The resolution reports working challenge/native/HTTPS/browser reads without reward replay, database changes or balance changes. Do not re-run the correction or treat the old report as a current instruction. [U002:3-25] [U004:39-49]

The parent independently checked the accepted source manifest: 2,134 accepted members, 2,134 matching, zero failures. That receipt verifies accepted checkout bytes, not installed/live state; it is not represented as a fresh re-run of those application tests here. [U005:1-10]

Local citation format is `[Unnn:start-end]`: the generated Sources section maps each source ID to an absolute local path and raw-byte SHA-256. `source-reference-catalog.json` keeps the bundled source paths, line ranges and hashes; `reference-inventory.json` keeps stable UI/command IDs, source ranges and document anchors. Full literal-source excerpts remain in the owned working closeout records, not a player-data dump in this bundle. No private records or actual player examples are included.

<a id="quick-start"></a>
## 2. Player and moderator quick start

1. A player launches the unmodified classic 2005 Steam/GOG game, opens Multiplayer → Join and looks for the PGN server. The homepage provides joining instructions, not a launcher or connect button.
2. Ask a moderator for the correct **public PGN ID/profile URL**. Do not search by display name or click leaderboard names expecting profile links.
3. Open `<PUBLIC_SITE_BASE>/player/?id=<PGN_PUBLIC_UUIDV4>` or enter the public ID on the profile form. Public statistics/progression/badges/challenges/balance reads do not require Discord linking.
4. If private self-service is needed, use `/link pgn_uuid:<PGN_PUBLIC_UUIDV4>` in an allowed Discord guild/channel, type only the returned two-word `!link` line in the game, and privately give the distinct claim reference to a configured moderator. Wait for review and explicit approval; check `/link-status`.
5. Read public summaries with `!stats`, `!xp`, `!rank`, `!awards`, `!challenges`, `!balance` as described below. Only `!stats` has an omitted-ID linked-self mode. Private `/credits` and `/coinflip` need an active usable association. `/nickname` exists but its accepted registration is restricted, not ordinary-member enabled. [U006:40-54] [U006:215-242] [U007:82-86] [U008:250-298] [U009:55-61]

<a id="urls"></a>
## 3. Routes, URLs and finding a player profile

`<PUBLIC_SITE_BASE>` means `https://helvete.pizza/swbfii`, the public base in the accepted deployment record. The recorded homepage is `https://helvete.pizza/swbfii/index.html`; the profile form is `https://helvete.pizza/swbfii/player/`. These recorded addresses were not newly contacted for documentation. If the owner later moves the site, retain the deployment prefix and substitute its newly approved base. [H01] The relative static build supports deployment beneath a prefix. Keep the actual `player/` trailing slash: the source deliberately resolves profile APIs via `../api/...`. Do not put secrets, claim references or Discord actor IDs into these public URLs. [U010:5-16] [U011:1-1] [U012:39-59]

| Public destination | Exact template / purpose |
|---|---|
| Home | `<PUBLIC_SITE_BASE>/` |
| Home sections | `<PUBLIC_SITE_BASE>/#top`, `<PUBLIC_SITE_BASE>/#intel`, `<PUBLIC_SITE_BASE>/#join`, `<PUBLIC_SITE_BASE>/#standings` |
| Blank recorded-profile form | `<PUBLIC_SITE_BASE>/player/` |
| Recorded profile and its five independent panels | `<PUBLIC_SITE_BASE>/player/?id=<PGN_PUBLIC_UUIDV4>` |
| Leaderboard JSON | `<PUBLIC_SITE_BASE>/api/leaderboard.php`; optional `?season=<CONFIGURED_SEASON_ID>`; home adds `_` timestamp |
| Profile JSON | `<PUBLIC_SITE_BASE>/api/player.php?id=<PGN_PUBLIC_UUIDV4>` |
| XP/nickname JSON | `<PUBLIC_SITE_BASE>/api/progression.php?id=<PGN_PUBLIC_UUIDV4>` |
| Lifetime badges JSON | `<PUBLIC_SITE_BASE>/api/achievements.php?id=<PGN_PUBLIC_UUIDV4>` |
| Calendar challenges JSON | `<PUBLIC_SITE_BASE>/api/challenges.php?id=<PGN_PUBLIC_UUIDV4>` |
| Fictional credits/frame JSON | `<PUBLIC_SITE_BASE>/api/economy.php?id=<PGN_PUBLIC_UUIDV4>` |

Route construction: [U006:79-111] [U012:39-149] [U013:52-76]. These are the only authored page routes in the inspected route tree; APIs are JSON resources, not additional pages.

<a id="profile-finding"></a>
### Finding and sharing the correct public ID

The delivered player onboarding path is **moderator-provided ID or profile URL**. The homepage leaderboard name is plain text, with no public UUID field and no link construction. The profile form accepts a UUID; it is not a name search or a self-service ID finder. No public identity directory, name-match ownership check, alias merge, or public moderator lookup form is delivered. For the trusted moderator, the technical handoff includes `profile-lookup-by-source-row.sql`: a documentation-only SELECT for an existing read-only SQLite client against an **authorized consistent copy** of the recorded identity ledger. Bind the known registered `:source_instance_id`, `:source_generation` and trusted `:vendor_player_id`; the SELECT returns only `pgn_id` and `latest_recorded_name` using the same namespace and latest alias revision. That source-row query does not query by name, invent a new identity, prove ownership or require a new lookup CLI. Use the approved protected lookup procedure in the final technical handoff, then share only the public ID/profile URL. If only a recorded display name is known, the technical handoff also supplies `profile-candidates-by-recorded-name.sql`: an exact current-or-historical-name candidate SELECT, limited to 50 results. It returns public IDs and their latest recorded names, not ownership. An old name can find a renamed row, and one name can return several distinct profiles; never select the first row automatically, merge identities or approve a link from a name match. An authorized moderator must resolve the candidate using the established current-session review process. A selected PGN nickname is not necessarily a recorded game alias. See [Technical handoff — profile lookup](Technical_Handoff.md#operator-profile-lookup). [H02][H03][H04] This reference did not run the SELECT on any real database. [U014:1-21] [U006:4-12] [U006:332-344] [U015:188-201] [U012:163-177] [U007:82-86]

**Identifier rule:** use the canonical lowercase public UUIDv4, exactly 36 characters, with the version-4 and UUID variant bits: `xxxxxxxx-xxxx-4xxx-[89ab]xxx-xxxxxxxxxxxx`, where each `x` is a lowercase hexadecimal digit. Bracket notation here describes the allowed variant digit, not literal URL input. Do not substitute a game slot, vendor numeric player ID, Steam/GOG identity, Discord ID, nickname or a name. The public ID follows a recorded source row, not a verified human/account; linking is only a moderator-attested current-session association. [U008:11-14] [U012:163-174] [U007:53-56]

<a id="website"></a>
## 4. Every website page, form, navigation and visible control

<a id="web-home"></a>
### Homepage /

Public read-only landing page. It contains the PGN branding, Intel/settings section, standard-client joining instructions, event-password contact guidance, and Top 10 season standings. The “Server is operational / Live” transmission and settings are **static authored text**, not a current uptime/status feed. Listed settings are Conquest + Space Assault, 32 slots, 250 reinforcements, 15-minute rounds, 32 AI per team/Normal, heroes disabled; do not treat those labels as a fresh settings query. The landing page has no login, account creation, administration, player search, purchase, nickname, voting or wager form. [U006:40-54] [U006:153-189] [U006:114-361]

<a id="web-profile"></a>
### Recorded player profile /player/

Public read-only static shell with a public-ID GET form, a home link, recorded statistics and four independently loaded companion panels. With no ID it prompts for one and does not fetch a profile. JavaScript is required to retrieve data. On mount it captures the URL ID once, starts separate reads, verifies response identity, and aborts on teardown; editing the field does not silently change an in-flight identity. Submit the form to reload all panels for a new ID. There is **no periodic profile refresh** in this source: reload after an authorized manual processing pass. A failure in one panel does not mean the other panels failed or that its values are zero. No public edit/delete/link/buy/flip controls. [U012:39-151] [U012:154-328]

<a id="web-profile-form"></a>
### PGN public player ID → View profile

**Field:** `id`, label “PGN public player ID”, text, required, maximum 36 characters, autocomplete off, spellcheck false; displayed placeholder is an illustrative UUID shape, not an assigned ID. **Submit:** “View profile”; method GET, action `./`, `data-sveltekit-reload` forces a real reload of `/player/?id=...`. No client `pattern` validation is declared: a 36-character arbitrary string can reach the server and be refused. Missing ID leaves a blank prompt. Invalid canonical format gives the fixed lowercase-UUID guidance; 404 says no recorded profile; other/transport/mismatched responses say temporarily unavailable. Side effect is only navigation/reading, not a stored identity change. [U012:51-76] [U012:170-178]

<a id="web-season"></a>
### Leaderboard Season selector

Shown after a successful leaderboard response. Single select, accessible name “Leaderboard season”. Every option is returned by `leaderboard.seasons`: value `season.id`, label `season.name`, with “ · Active” if active; options are not hardcoded in the form. Selection sets `selectedSeason`, starts a reload and requests `api/leaderboard.php?season=<CONFIGURED_SEASON_ID>&_=<TIMESTAMP>`. It does not update a season parameter in the homepage URL or change recorded/import rules. [U006:79-105] [U006:254-272]

<a id="web-retry"></a>
### Leaderboard Retry connection button

Available in the “Leaderboard offline / Statistics link unavailable” error panel; invokes the same read function with the current season. It sends no mutation. A failure displays the endpoint/transport message, and a later success clears it. This legacy homepage renders the API error string; unlike the recorded profile panel it does not convert every server error to a fixed generic message. There is no separate profile retry button. [U006:79-99] [U006:279-293]

<a id="web-nav-home"></a>
### PGN logo → top

Anchor navigation to `#top` on the same homepage; no form submission, data write, identity lookup or new page.  [U006:124-127]

<a id="web-nav-intel"></a>
### Intel navigation

Anchor navigation to `#intel` on the same homepage; no form submission, data write, identity lookup or new page.  [U006:130-130]

<a id="web-nav-standings"></a>
### Standings navigation

Anchor navigation to `#standings` on the same homepage; no form submission, data write, identity lookup or new page.  [U006:131-131]

<a id="web-nav-join"></a>
### How to join

Anchor navigation to `#join` on the same homepage; no form submission, data write, identity lookup or new page.  [U006:148-148]

<a id="web-nav-view-standings"></a>
### View standings

Anchor navigation to `#standings` on the same homepage; no form submission, data write, identity lookup or new page.  [U006:149-149]

<a id="web-nav-profile-home"></a>
### Profile → PGN server home

Relative link `../` returns to the deployment-prefix homepage; no stored state change. [U012:162-162]

**Leaderboard success/empty/failure:** first load and season changes show “Receiving battlefield data…”. Success shows tracked-player, completed-battle, recorded-points and elimination summaries, then rank, player name, points, kills, deaths, K/D, games and last-seen date. Empty leaders show “No records yet”. Failed load shows the error/retry panel. A timer reads again every 60 seconds; this is a **read refresh**, not an import or processing scheduler. Homepage K/D uses infinity for positive kills/zero deaths and `0.00` for zero/zero, while the recorded-profile K/D intentionally uses an unavailable dash when deaths are nonpositive or kills are negative. [U006:61-111] [U006:279-351] [U012:191-215]

<a id="profile-panels"></a>
## 5. What each player-profile panel means

<a id="panel-statistics"></a>
### Recorded statistics and recorded seasons

Loading, fixed error, ready and blank states are distinct. Ready shows the recorded source alias, public UUID, policy label, ledger creation time; lifetime matches/points/kills/deaths/K/D; and each recorded season with the same totals. No seasons is a separate empty state. Signed counters are retained; K/D is “—” if deaths are not positive or kills negative. This is **PGN-recorded imported-season history**, not full all-time human history. The name is the most recent retained alias for the mapped source row, not a person-authentication result. Public ID/name and statistics do not expose private linking state. Bronze decoration is shown only if the independently loaded economy says `activeFrame === bronze`. [U016:104-170] [U012:180-225]

<a id="panel-progression"></a>
### PGN progression and earned nickname history

Shows lifetime XP, level, rank, active PGN nickname (or None selected), earned preset ownership history and explicit-season XP. Levels/ranks are lifetime, not reset by a season. Earned history is not the same as currently selectable: moderation or a correction can make an owned preset unavailable. The panel can be unavailable while recorded stats remain available. It does not grant gameplay upgrades or set an external Discord/game nickname. [U017:12-23] [U017:47-60] [U012:227-259]

<a id="panel-badges"></a>
### PGN recorded-match badges

Shows the eligible processed recorded-match count and earned custom badge labels. Catalog is First recorded match at 1, 10 recorded matches at 10, and 50 recorded matches at 50. These are custom PGN milestones, not native medals or complete all-time history, and confer no XP or gameplay weapon grants. Refresh follows explicit import and processing. Missing/unprocessed/held data is unavailable, not zero badges. [U018:24-36] [U012:260-279]

<a id="panel-challenges"></a>
### PGN daily / weekly challenges

Shows current day key/count out of 3, Monday-week key/count out of 10, and retained earned cosmetic period history. Periods use America/Chicago including DST. UTC is captured when Admin recognizes the game-end notification, not exact simulation time: a notification received after midnight belongs to the new period. Imports processed later retain that original notification day/week. No completed periods is a legitimate empty state only after a valid processed response. Unavailable does not mean zero. No XP, credits, money, nickname or weapon reward. [U019:12-22] [U012:280-302]

<a id="panel-credits"></a>
### PGN fictional credits, Bronze frame and Coin Flip notice

Shows fictional-credit balance, permanent Bronze ownership and currently shown/hidden frame. Ownership does not automatically select display. Explains 10 credits per eligible positive-point completed player-match; Bronze costs 100. The Coin Flip paragraph is an informational notice only; there is no wager UI or public settlement API. Purchases, display selection and private history use authorized bot interactions. Disabled, invalid-ID, not-found and unavailable are separate messages; none is a zero balance. Reads do not spend, earn or process credits. No real-money purchase, cash-out, transfers, expiry or gameplay benefit. [U013:49-76] [U012:303-327]

<a id="public-api"></a>
## 6. Public read endpoints (not admin pages)

The four newer optional profile endpoints (progression, achievements, challenges, economy) require **GET and the exact raw query `id=<canonical UUID>`**. Extra fields such as `action`, duplicate keys, arrays or extra cache-busters are refused; do not append the homepage `_` parameter. All return JSON with no-store, nosniff and no-referrer. A valid error is not a successful empty profile. These files only call fixed configured readers; they expose no actor or maintenance selectors. Public/include-only configuration examples and libraries are deliberately denied by Apache rules and/or endpoint guards, not additional public pages. [U020:3-42] [U021:3-42] [U022:3-42] [U023:3-42] [U024:1-11]

<a id="api-leaderboard"></a>
### GET api/leaderboard.php

**Input:** optional `season` from configured season IDs, plus ignored homepage `_` timestamp. Default selects the last active season, or last configured season when none is active. Unknown explicit season → 404; configuration/SQLite/query error → 500 with error message. **Success:** server name/game, selected season and all seasons, summary, bounded leaders, updatedAt. It reads the uploaded vendor-statistics snapshot read-only, picks latest snapshot ID per player/match, includes completed games in the selected inclusive-start/exclusive-end season and ranks by points descending, kills descending, deaths ascending, then case-insensitive name. Default limit 10, configured bounds 1–100. It does **not** return a PGN public UUID or profile URL. This source has no explicit GET-only method rejection; do not wrongly promise the newer 405 contract here. Read-only access does not mean every error is privacy-normalized. [U015:4-13] [U015:54-236]

<a id="api-player"></a>
### GET api/player.php

**Input:** public `id`. Invalid lowercase UUIDv4 → 400 INVALID_ID; unknown ID → 404 NOT_FOUND; unavailable reader/config/store → 503 UNAVAILABLE; success → 200 public recorded profile. Native read-only ledger access and public projection are separately guarded. Unlike the newer four, this file validates `$_GET[id]` but has no exact-query or explicit GET-only gate; do not infer 405 or extra-query refusal for it. **Effects:** read only, no auto-link, processing or write. [U016:81-115] [U025:1-37]

<a id="api-progression"></a>
### GET api/progression.php

**Input:** exactly `id=<PGN_PUBLIC_UUIDV4>`, no additional fields. **Success (200):** XP, level, rank, explicit-season XP, earned nicknames and optional active nickname. **Failures:** invalid query/ID → 400; not found → 404; unavailable → 503. Non-GET → 405 METHOD_NOT_ALLOWED with Allow: GET. Disabled/unavailable reader states map to HTTP 503; the UI does not assume zero. No mutation or processing is available on this route. [U020:1-42]

<a id="api-achievements"></a>
### GET api/achievements.php

**Input:** exactly `id=<PGN_PUBLIC_UUIDV4>`, no additional fields. **Success (200):** policy/rule version, recorded match count and earned badge objects. **Failures:** invalid query/ID → 400; not found → 404; unavailable → 503. Non-GET → 405 METHOD_NOT_ALLOWED with Allow: GET. Disabled/unavailable reader states map to HTTP 503; the UI does not assume zero. No mutation or processing is available on this route. [U021:1-42]

<a id="api-challenges"></a>
### GET api/challenges.php

**Input:** exactly `id=<PGN_PUBLIC_UUIDV4>`, no additional fields. **Success (200):** rule/clock/zone/as-of UTC, day/week windows/count/required/complete, retained earned periods. **Failures:** invalid query/ID → 400; not found → 404; unavailable → 503. Non-GET → 405 METHOD_NOT_ALLOWED with Allow: GET. Disabled/unavailable reader states map to HTTP 503; the UI does not assume zero. No mutation or processing is available on this route. [U022:1-42]

<a id="api-economy"></a>
### GET api/economy.php

**Input:** exactly `id=<PGN_PUBLIC_UUIDV4>`, no additional fields. **Success (200):** policy/rule version, fictional balance, owned frame objects and activeFrame. **Failures:** invalid query/ID → 400; not found → 404; unavailable → 503. For non-GET methods, HTTP 405 with Allow: GET uses the existing UNAVAILABLE body, not a new METHOD_NOT_ALLOWED error. Disabled is HTTP 503 with DISABLED, rendered separately by the website. The exact public projection excludes private transaction/audit history. [U026:14-38] No mutation or processing is available on this route. [U023:1-42]

<a id="discord-permissions"></a>
## 7. Discord access, visibility and delivery rules

Every source slash definition is a guild chat-input command (`type: 1`), `contexts: [0]`, `integration_types: [0]`, and **source** `default_member_permissions: "0"`. These are not DM/user-install commands; no subcommands, modals or buttons are defined. Definition files do not register themselves. Dispatch still checks the configured guild, allowed channel IDs, non-bot actor and no webhook; a Discord role/name or a platform permission is not authorization. SDK ingress only proceeds after a genuine private/ephemeral acknowledgement, with mention parsing disabled in replies. On acknowledgement failure it does not execute the coordinator action. [U027:8-25] [U028:1-8] [U029:1-7] [U030:1-6] [U031:17-70] [U008:28-50]

**Accepted registration versus source defaults:** nine linking commands were retained; `/nickname` was the tenth and remains restricted by permission 0 (no ordinary-member override). Phase 7 added `/credits` with the separately approved **deployment payload** default permission null, leaving the ten prior objects unchanged. Phase 8 added `/coinflip` similarly ordinary-member enabled at deployment, leaving eleven unchanged: **twelve total**, with heads/tails required. This reference derives all twelve names/schemas below, rather than inventing names from the count. Current Discord permission overrides were not queried, so do not promise universal member UI visibility. [U007:60-60] [U009:55-61] [U003:31-37] [U004:18-22]

Private slash failures are intentionally generic. Wrong scope/bot/webhook, duplicate events, malformed options, expired acknowledgements, exhausted queue, disabled/held transport or changed authority may yield a refusal or no useful reply; do not treat silence as success. Public prefix replies are ordinary channel replies, **not ephemeral**. Mention suppression stops pings; it does not make a public prefix reply private. Source utility limits are at most five accepted calls per actor per 30 seconds and sixty globally per minute (can be lower), and excess calls are consumed silently. Game utilities share a game-chat bucket. A timeout does not mean a mutation was rolled back. [U008:24-37] [U008:303-327] [U032:1-33] [U033:200-237]

<a id="linking"></a>
## 8. All nine private linking slash commands and the human workflow

Linking grants only **moderator-attested current-session association**, not cryptographic identity, exclusive historical account ownership, gameplay/admin authority or permission to correlate private identities. Public lookup/earning stays independent of a link. Moderator-only commands require an exact configured moderator actor ID in both bot/backend checks, not merely a Discord role. The selected profile and observed game display name are intentionally separate evidence. Reject duplicate names, stale context or ambiguity rather than matching names automatically. [U008:137-208] [U034:249-265] [U007:53-56]

**Schema notation:** required string fields in the nine linking definitions have minimum length 1; their declared maximum is 32 unless explicitly stated below. Required boolean means the option must exist; runtime confirmation/attestation additionally requires **true**. `claim_id`, `confirmation_id` and `target_actor` are private opaque references, not public UUIDs. A created claim/confirmation reference is 32 hex characters; never type it into the game. Core may accept wider bounded opaque strings, but the registered schema is the practical Discord limit. [U027:9-24] [U008:144-155]

<a id="slash-link"></a>
### /link

**Options:** `pgn_uuid` — required string, 1–36 characters; runtime requires exactly the canonical 36-character lowercase UUIDv4.

Any eligible human caller in the permitted Discord scope can request a challenge for an existing selected public profile; an active prior link is not required. On success it privately returns only the game-entry line, exact expiry/countdown and a separate Discord-only moderator claim reference. **Next:** type exactly the returned `!link <word-one> <word-two>` line in the game; privately share the claim reference with a configured moderator. Code entry is single use and does not itself activate a link. Same already-linked target, unavailable/missing profile, suspended actor, conflicting target association, pending/rate/capacity/storage failures or bad ID can produce the generic unable-to-complete reply; ALREADY_LINKED is not a new challenge. Starting creates a durable pending claim/digest/audit, not a profile or XP reward. [U008:51-60] [U034:207-225] [U027:14-14]

<a id="slash-unlink"></a>
### /unlink

**Options:** No options.

Caller requests a private unlink confirmation for their own association. Success returns `confirmation_id` and instructs `/unlink-confirm` with `confirmed:true` within two minutes. **No link is removed by `/unlink` alone.** A missing link or capacity/storage failure gives the generic failure. Prior pending confirmations are cancelled when a new one is created. [U008:137-212] [U034:170-177] [U027:15-15]

<a id="slash-unlink-confirm"></a>
### /unlink-confirm

**Options:** `confirmation_id` — required string 1–32; `confirmed` — required boolean and must be true.

Only the same caller can use their still-pending confirmation. Success removes that association and rejects its pending challenge/review/replacement claims, but retains statistics, earnings and audit/history. A wrong/expired reference, false confirmation, changed association or store problem refuses. It is not deletion of a player profile or financial ledger. [U008:137-212] [U034:179-193] [U027:16-16]

<a id="slash-link-confirm"></a>
### /link-confirm

**Options:** `claim_id` — required string 1–32; `confirmed` — required boolean and must be true.

The actor who initiated a replacement privately confirms the moderator-approved replacement within its two-minute window. The caller’s old link remains until confirmation; this is not a way to seize a profile already associated with another actor. Success changes the active association. Wrong actor/reference/state, expiry, false confirmation or conflict refuses. [U008:137-212] [U034:158-168] [U027:17-17]

<a id="slash-link-status"></a>
### /link-status

**Options:** No options.

Private read for the caller: active public UUID or “No active usable private association.” Pending states may explain entry still needed, observation received/waiting for approval, or replacement waiting for caller confirmation, with expiry. Observation/review is not active association. This command does not approve, extend a code, renew a link or resolve another person by name. [U008:137-212] [U034:299-324] [U027:18-18]

<a id="slash-link-review"></a>
### /link-review

**Options:** `claim_id` — required string 1–32.

Configured-human moderator only. Read-only private review shows selected public name/UUID, authenticated Discord actor, separately observed session display name, challenge issued/expiry/consumption, bridge receipt time, review expiry, observation/claim references and assurance text. Roster is unavailable/advisory, not a gate. Link-shaped values are withheld and long display fields shortened/escaped. Moderator must personally resolve ambiguity; review is not approval and does not provide a public roster/identity directory. [U008:137-212] [U034:130-141] [U027:19-19]

<a id="slash-link-approve"></a>
### /link-approve

**Options:** `claim_id` — required string 1–32; `attestation` — required boolean and must be true.

Configured-human moderator only; explicitly attests **current session**, never historical ownership. A valid pending review links the claimant if no prior link, or moves a replacement to waiting-for-claimant-confirmation. No automatic code/name approval. False/missing attestation, expired/non-review claim, stale context, target conflict or backend refusal does not associate. Successful approval and its assurance are audited. [U008:137-212] [U034:142-156] [U027:20-20]

<a id="slash-link-reject"></a>
### /link-reject

**Options:** `claim_id` — required string 1–32.

Configured-human moderator only. Rejects a pending review, terminally marking that claim rejected while retaining its evidence/audit; a consumed code is not recycled. It is not revocation of an already active link; use the separately confirmed recovery command where authorized. Missing/expired/wrong-state claims refuse. [U008:137-212] [U034:130-147] [U027:21-21]

<a id="slash-link-revoke"></a>
### /link-revoke

**Options:** `target_actor` — required string 1–32; `reason` — required string 1–13 with exact choices `owner_request`, `security`, `restore`, `other`; `operation` — required string 1–7 with `revoke` or `suspend`; `confirmed` — required boolean, must be true.

Configured-human moderator recovery only, not linked-self. `revoke` removes the target association; `suspend` keeps it unusable/suspended. Both reject pending target claims and cancel pending confirmations, and record the bounded reason/operation. Requires an existing target link. A false confirmation, unconfigured actor, wrong target/scope/reason/operation or store failure refuses. `restore` here is a **reason label**, not a restore operation; no `/link-restore` is defined. [U008:137-212] [U034:195-205] [U027:22-22]

**Entry and deadlines:** the backend generates two distinct vetted words, full line at most 17 ASCII characters; the Discord challenge response instructs manual entry, not clipboard paste. Entry expires at 1,800 seconds (30 minutes), unaffected by death/respawn. After a valid player-sourced observation there is a separate review window with a source maximum of 900 seconds; confirmation windows have maximum 120 seconds. Except for the fixed challenge lifetime, bounded configuration may lower limits; use the returned timestamps rather than assuming a fresh full window. Only complete plausible vetted-word guesses enter global sliding limits (5/minute, 20/hour); the old per-claim five-failure rule is obsolete. Source claim ceilings: one pending per actor, 32 global, 3 starts/actor/hour, 20 global/hour (config may lower). Do not brute force or recycle codes. [U034:78-125] [U035:13-21] [U035:46-53] [U007:53-55]

**Privacy and observation:** code-like material is suppressed from both relays even when linking is disabled or held, including malformed/embedded/legacy secret patterns and relevant display-name/attachment fields. This does not make the player’s actual game chat private from other game participants. Never post a private claim/reference/receipt publicly. A fully valid exposed short code can be consumed before metadata validation and then refused; silence does not make it reusable. Discord text never supplies a player-sourced consuming observation. Poll and send-return batches share privacy handling; only ordinary poll ingress can execute utilities or the battle response. [U036:1-24] [U008:214-248] [U008:303-306] [U037:6-32] [U034:227-245]

<a id="cosmetic-slash"></a>
## 9. The remaining three private slash commands

<a id="slash-nickname"></a>
### /nickname

**Options:** optional string `choice`, minimum 1/maximum 10 characters; exact case-sensitive choices `Rookie`, `Pathfinder`, `Vanguard`, `Ironclad`, `Old Guard`, `Legend`, `clear`. Omit it for a private text menu, not an interactive select component. **Permissions:** allowed guild/channel and current active linked-self backend authority; restricted source/default live registration remains permission 0. Ordinary players may not see it; no permission expansion is implied. **Success:** omitted choice lists currently available earned presets; preset choice records active selection; clear records no selected preset without removing ownership. Selection/clear responds “Private nickname request completed.” **Failure:** unearned, no longer level-eligible, revoked/suspended/retired preset, bad actor/link/scope, disabled/held/failed backend or replay mismatch returns generic private unable-to-complete (or ingress refusal). No automatic selection when earned, no arbitrary free-text nickname, no Discord guild/game/external rename. Choices do not create ownership or change XP. Mutations have operation-key replay checks and append-only actions. [U038:1-43] [U008:117-135] [U039:142-187] [U009:55-61] [U028:1-8]

<a id="slash-credits"></a>
### /credits

**Options:** optional string `choice`; exact choices `menu`, `buy`, `show`, `hide`, `history`, with no min/max length fields declared in this schema. Omitted is `menu`. There is no amount, target-player, item-selector or reason option. **Permissions:** active usable linked-self in allowed guild/channel, not public-ID spending. Source default 0 was changed to null only in the accepted registration payload for ordinary members.

- `menu`: read balance, Bronze cost/ownership/display and usage guidance.
- `buy`: spend exactly 100 fictional credits for permanent Bronze ownership; already-owned does not charge again; buying does not automatically show. Insufficient funds refuses without a purchase.
- `show`: show owned Bronze; unowned refuses; no credit cost.
- `hide`: clear active display without losing ownership/refund; no credit cost.
- `history`: read up to the latest 20 ledger transactions in chronological order (sequence, kind, signed delta, balance-after, Unix timestamp); long display can withhold further rows. Kinds include match rewards, frame purchase, admin adjustment, CoinFlip stake/payout. Does not expose private authority/audit/provenance.

Successful mutations use the deliberately generic “Private credits request completed.” This is not a claim about the current balance/selection after replay. Non-success (DENIED, DISABLED, NOT_FOUND, UNAVAILABLE, INSUFFICIENT_FUNDS, REQUEST_MISMATCH) is a generic private unable-to-complete reply. Exact same request replay does not double-charge; a new invocation is a new operation. Uncertain delivery is not permission to repeat a write. [U040:42-84] [U008:98-115] [U041:197-214] [U003:31-37] [U029:1-7]

<a id="slash-coinflip"></a>
### /coinflip

**Options:** required string `choice`, exactly `heads` or `tails`; no amount/target and no min/max length fields declared. **Permissions:** current active linked-self, allowed guild/channel, non-bot/non-webhook, enabled and resumed backend; private acknowledgement is mandatory before the mutation. Accepted deployment uses ordinary-member default null while source remains 0.

**Rules:** fixed stake 5 fictional credits; native `random_int(0,1)` gives heads/tails; matching side pays 10 total (net +5), loss pays 0 (net −5). Stake/payout/round settle atomically in the existing credit ledger; no overdraft. Cooldown is 30 seconds per recorded player. America/Chicago calendar day limits total stakes to 100 credits; losses and wins both consume stake quota. The backend uses its settlement clock, not a caller-supplied date. **Receipt:** chosen side, outcome, win/loss, stake, payout, net and “BALANCE AFTER THIS PLAY”, explicitly a saved settlement receipt, not guaranteed current balance. Same request replay returns the stored settlement without a new draw, debit or quota charge; a new slash invocation is a new wager, not a safe receipt lookup.

**Refusals:** denied, disabled, not found/unavailable, insufficient funds, request mismatch, cooldown, daily limit, paused, clock rollback or bounded-log capacity may all produce the generic private Coin Flip failure. Bot rechecks the active association before displaying successful receipt details; a link change after settlement can withhold the details. A timeout, disconnect or missing receipt does not prove no committed wager; reconcile through private history/audit before considering any new action. No public bot-game history command, retry button, `/coinflip-pause` slash command, website bet form, XP/gameplay effect, real-money purchase or cash-out. [U042:3-39] [U008:62-96] [U043:35-58] [U004:18-22] [U030:1-6]

<a id="prefix"></a>
## 10. All six Discord prefix utilities

These are **literal `!` text commands**, not registered slash commands. Case-sensitive parsing differs from the friendly game battle matcher. Text must fit the utility parser’s 128-character bound; use the exact forms below with canonical UUIDs. Targeted public reads require no link; `!stats` alone can resolve only the authenticated caller’s currently active association. Do not post a private claim instead of a public UUID. Replies are channel-visible, escaped, mention-disabled and display-capped. The message event runs only in the configured relay channel when Discord-to-game ingress is enabled; the coordinator additionally enforces its allowed guild/channel policy. There are no defined `/stats`, `/xp`, `/rank`, `/awards`, `/challenges`, `/balance`, `!nickname`, `!credits` or `!coinflip` aliases. Unrecognized text may follow ordinary relay behavior; do not assume an invented administrative command is safely consumed. [U008:250-298] [U008:303-327] [U044:322-332]

<a id="prefix-stats"></a>
### !stats

**Syntax:** `!stats [<PGN_PUBLIC_UUIDV4>]`. No argument: linked-self only in Discord. Explicit ID: public recorded profile independent of linking. Shows name, imported recorded matches, signed points/kills/deaths and K/D; does not resolve display names or return a profile-link finder. Invalid target → UUID usage guidance. No usable self-link or invalid/mismatched profile → recorded profile unavailable; transport error → temporarily unavailable. No writes.  [U008:284-298]

<a id="prefix-xp"></a>
### !xp

**Syntax:** `!xp <PGN_PUBLIC_UUIDV4>`. Explicit ID required; no implicit linked self, name search, season option or XP grant. Returns UUID, lifetime XP, level, rank, earned preset history, active nickname when present and imported-season policy. Invalid ID → usage guidance; failed optional reader/invalid DTO → progression unavailable, not zero. No writes. [U045:24-48] [U008:275-281]

<a id="prefix-rank"></a>
### !rank

**Syntax:** `!rank <PGN_PUBLIC_UUIDV4>`. With the delivered progression capability, returns the **same progression summary as !xp**, not the player’s leaderboard place. Explicit UUID required. If progression capability is absent, source falls back to the legacy Phase-5-unavailable guidance rather than inventing rank. Bad ID/read failure behaves like !xp. No writes. [U045:24-48] [U008:275-283]

<a id="prefix-awards"></a>
### !awards

**Syntax:** `!awards <PGN_PUBLIC_UUIDV4>`. Explicit ID required. Shows recorded match count and earned custom PGN 1/10/50 badges, not stock medals or weapon awards. Missing reader/invalid response → recorded badges unavailable, never assumed zero. Bad target → combined awards/challenges canonical-ID guidance. No writes. [U018:24-36] [U008:266-273]

<a id="prefix-challenges"></a>
### !challenges

**Syntax:** `!challenges <PGN_PUBLIC_UUIDV4>`. Explicit ID required. Shows current Chicago daily count/3 and weekly count/10, period keys, number of retained cosmetic completions and notification-observed/imported-history caveat. Missing/held/unprocessed/bad reader response → unavailable, not zero. The source retains an old unverified-clock fallback if no challenge reader is wired; that is a fallback string, not the current accepted deployment status. No writes. [U019:12-22] [U008:266-273]

<a id="prefix-balance"></a>
### !balance

**Syntax:** `!balance <PGN_PUBLIC_UUIDV4>`. Explicit ID required, not linked-self shorthand or name lookup. Returns fictional-credit balance and Bronze owned/not-owned, shown/hidden summary. Invalid UUID → usage guidance; missing/disabled/invalid reader → credits unavailable, not a zero balance. Does not show private transactions or allow spending/transfers. No writes. [U040:24-41] [U008:258-265]

<a id="game-commands"></a>
## 11. Existing in-game command counterparts (not Discord commands)

<a id="game-link"></a>
### `!link <word-one> <word-two>`

Use **only** the single-use line returned privately by `/link`; placeholders are not usable words. Manual player-sourced game entry is consumed and held for configured-human review, not automatically linked. The shorter generated line and server-side vetted distinct-word validation are stronger than the broader privacy filter/bridge grammar. No UUID or moderator claim is entered in game. Normal relay suppresses link-shaped material. Success is checked later through private status/review; there is no promised public success message. [U008:214-248] [U034:227-245] [U034:88-110]

<a id="game-stats"></a>
### Game !stats

Requires an explicit canonical public UUID; omitted ID says game !stats requires explicit UUID and no names are resolved. Returns compact ASCII recorded totals when they fit, otherwise directs to Discord; no self identity is inferred from a game display name. A reply is server chat prefixed `[PGN]`, ASCII-normalized and bounded; only player messages on ordinary poll ingress execute utilities, under the shared limiter. Command recognition does not create a scheduled import or processing pass. [U008:232-237] [U008:300-302] [U037:14-22] [U008:284-298]

<a id="game-xp"></a>
### Game !xp

Does not query a person or grant rewards in game. Returns guidance to Discord/public profile for the relevant imported-record status. A reply is server chat prefixed `[PGN]`, ASCII-normalized and bounded; only player messages on ordinary poll ingress execute utilities, under the shared limiter. Command recognition does not create a scheduled import or processing pass. [U008:232-237] [U008:300-302] [U037:14-22] [U008:275-281]

<a id="game-rank"></a>
### Game !rank

Does not query a person or grant rewards in game. Returns guidance to Discord/public profile for the relevant imported-record status. The delivered progression-aware !rank is guidance, not leaderboard placement. A reply is server chat prefixed `[PGN]`, ASCII-normalized and bounded; only player messages on ordinary poll ingress execute utilities, under the shared limiter. Command recognition does not create a scheduled import or processing pass. [U008:232-237] [U008:300-302] [U037:14-22] [U008:275-283]

<a id="game-awards"></a>
### Game !awards

Does not query a person or grant rewards in game. Returns guidance to Discord/public profile for the relevant imported-record status. A reply is server chat prefixed `[PGN]`, ASCII-normalized and bounded; only player messages on ordinary poll ingress execute utilities, under the shared limiter. Command recognition does not create a scheduled import or processing pass. [U008:232-237] [U008:300-302] [U037:14-22] [U008:266-273]

<a id="game-challenges"></a>
### Game !challenges

Does not query a person or grant rewards in game. Returns guidance to Discord/public profile for the relevant imported-record status. A reply is server chat prefixed `[PGN]`, ASCII-normalized and bounded; only player messages on ordinary poll ingress execute utilities, under the shared limiter. Command recognition does not create a scheduled import or processing pass. [U008:232-237] [U008:300-302] [U037:14-22] [U008:266-273]

<a id="game-balance"></a>
### Game !balance

Does not query a person or grant rewards in game. Returns guidance to Discord `!balance <PGN public ID>`; no game balance lookup. A reply is server chat prefixed `[PGN]`, ASCII-normalized and bounded; only player messages on ordinary poll ingress execute utilities, under the shared limiter. Command recognition does not create a scheduled import or processing pass. [U008:232-237] [U008:300-302] [U037:14-22] [U008:258-265]

<a id="game-battle"></a>
### Game !battle (configured prefix/name)

Default exact no-argument game command is `!battle`; command prefix and name can be configured. Matcher normalizes whitespace/case and requires `IsSystem === false`; adding arguments does not match. Returns `NOW: <FRIENDLY_CURRENT_MAP> | NEXT: <FRIENDLY_NEXT_MAP>` to game chat, not a Discord status slash command and not a map-change/vote action. Per-lowercased-display-name cooldown defaults to 5 seconds; default name/prefix are source defaults, not current-config readback. Uses installed-map catalog with PGN stock-name overrides; catalog load failure falls back to stock labels, unknown parsed codes show code/mode, absent map is Unknown. Admin error is logged/retried by the existing path, not fabricated status. [U044:106-149] [U046:100-128] [U047:49-93] [U047:91-99]

<a id="earning"></a>
## 12. Progression, badges, challenges and credits — actual earning rules

<a id="feature-xp"></a>
### Lifetime XP / level / rank rules

For each admitted uniquely processed player-match, XP is `min(500, max(0, recorded_points))`; null is unscorable/zero XP and nonpositive points give zero. No kill bonus, link bonus, challenge bonus or native medal award is declared. Total XP threshold for level L is `50*L*(L-1)`; begin at level 1, cap displayed level at 50 but retain XP beyond the cap. Lifetime XP sums the explicit original receipt seasons; season views do not reset lifetime ranks. Exact-once identity/source/game/player earning keys and immutable rule/catalog definitions prevent reconnect/import replay from granting again. Changed/held facts require reviewed correction rather than automatic rebuilding or silent reward replay.

| Minimum level | Rank | Preset earned at that level |
|---|---|---|
| 1 | Recruit | none |
| 2 | Trooper | Rookie |
| 5 | Corporal | Pathfinder |
| 10 | Sergeant | Vanguard |
| 20 | Lieutenant | Ironclad |
| 35 | Captain | Old Guard |
| 50 | Commander | Legend |

XP/level/rank/presets are not gameplay weapons or custom-class entitlements. [U048:7-75]

<a id="feature-nicknames"></a>
### Nickname ownership, selection and moderation

Earned presets are fixed catalog names, not arbitrary aliases. Ownership history and active selection are separate; nothing auto-selects on earning. Current selectable menu is earned ∩ level-eligible minus blocked/retired entries. An active public profile selection is a PGN display attribute only. Authorized private library methods also implement moderator-assisted select/clear, per-player revoke/suspend/restore, global retire/reactivate, and exact predeclared XP correction/resolution. Those are **not extra registered Discord commands or web forms**; the normal production RPC exposes only prepare/profile/menu/select/clear. Revoke/suspend/retire clears the affected selection; restore/reactivate removes blocks without auto-selecting it. XP correction can lower eligibility and append an explicit clear instead of resurrecting stale selections; ownership history remains. Configured-human, guild, nonblank reason and operation-key guards apply to moderator functions. [U039:151-187] [U017:47-60] [U049:15-32] [U039:67-149]

<a id="feature-badges"></a>
### Lifetime recorded-match badge processing

One valid admitted player-game contributes once, across imported seasons; reconnect snapshots and duplicate processing replay rather than increment. Catalog is exactly 1/10/50 matches; it is not point-based XP or proof of native medal events. Contributions and immutable unlock receipts are checked against current admitted facts; changed/missing/held/malformed facts persist holds or refuse reads. A profile read refuses empty/unprocessed/incomplete history rather than claiming zero earned badges. Initial history/backfill activation does not install a future scheduler. [U050:23-27] [U050:78-125]

<a id="feature-calendar"></a>
### Prospective calendar challenges and evidence

Eligible admitted matches need the separately validated Admin notification witness bound to the **same game**, plus accepted evidence coverage and manual ingestion/processing. Historical baseline games, selected shutdown/interrupted games and preactivation notifications are excluded. Genuine capture activation is November 30, 2026 at 16:14:17 UTC. Days start Chicago midnight, weeks Monday midnight, start inclusive/end exclusive with real DST. Daily target 3, weekly 10; counts may exceed the threshold, completion is recorded once per period, retained history is not erased at reset. A match advances both periods as applicable; late imports use the original notification time. Missing facts/witnesses are pending, bad/changed facts hold, duplicate bindings replay. A new conflict must stay unavailable; the prior one resolved in the canonical correction is not a standing hold. Do not replace notification UTC with import time, raw legacy marker guesses or claimed simulation-exact time. No bonus economy/progression reward. [U051:11-33] [U052:1-12] [U002:5-25] [U053:20-88]

<a id="feature-economy"></a>
### Fictional-credit earning and shared financial history

10 fictional credits per admitted completed player-match with positive recorded points; null/zero/negative gives a zero-award decision. Existing eligible admitted history was credited once at accepted activation, not all vendor all-time history. Balance is folded from append-only events; safe integers and no overdraft apply. Bronze is one permanent cosmetic item costing 100; selection is independent of purchase. CoinFlip uses this **same balance**, not a separate purse. Source supports audited moderator adjustments and exact reviewed corrections, but no public arbitrary-grant, transfer, refund, cash-out or real-money feature. Held/changed/incomplete histories refuse a balance rather than silently recomputing or showing zero. Do not rewind an older economy snapshot after legitimate wagers/purchases. [U041:35-117] [U041:172-214] [U003:7-27] [U004:45-49] [U041:124-145]

<a id="bridge"></a>
## 13. Existing bridge functions and limitations

<a id="bridge-game-discord"></a>
### Game → Discord chat relay

Reads game chat through Admin and relays only ordinary player messages when enabled and the channel exists. System/blank messages are excluded; command-prefix messages are normally ignored when the configured flag is true. Format is `🎮 <PLAYER_DISPLAY_NAME>: <MESSAGE>`, single-line, capped at 1,900 characters. Discord mentions are disabled. This is chat display, not identity verification or an administrative command gateway. Privacy filters reject link-shaped material before ordinary relay, including in player names. [U054:32-47] [U037:6-23] [U044:90-104]

<a id="bridge-discord-game"></a>
### Discord → game chat relay and attachments

Accepts non-bot, non-webhook messages only from the configured relay channel while Discord-to-game is enabled. Private/utility ingress gets first chance to consume them. Ordinary relay chooses member display name, global name or username; uses trimmed text, or `[attachment: <FIRST_ATTACHMENT_NAME>]` if no text. It does **not** upload attachments to the game or copy binary contents. Format `[Discord] <DISPLAY_NAME>: <TEXT>` is normalized to printable ASCII, name capped at 28, whole message bounded (source default 120 characters, allowed 40–240). Queue/pacer preserves spacing (default 1,250 ms) rather than sending unbounded concurrent chat. Link-shaped display/text/filename is suppressed. Unknown command-like ordinary text can relay; there is no arbitrary raw-admin/RCON execution. [U054:10-29] [U046:126-128] [U044:259-332]

<a id="bridge-map-announcements"></a>
### Friendly current / next map announcements

Optional status polling emits the same friendly NOW/NEXT game-chat line on first usable status, on current/next map-key change when enabled, or after the configured interval. Source defaults: enabled, announce-on-change true, status poll 10 seconds, interval 960,000 ms. This timer does not change maps, vote, import records or dynamically adjust AI. Invalid/unknown current map suppresses announcement. The installed-map lookup is attempted once and stock overrides fix names. Admin failures are warning/retry paths, not a Discord outage-notification feature. [U055:5-27] [U046:104-120] [U047:49-93] [U044:152-194]

<a id="bridge-team-lock"></a>
### Configured human faction/team lock

When explicitly enabled, polls current Admin status and player roster and requests a **player team swap** for valid opposing stock-faction slots. This is the principal gameplay-affecting existing bridge function; it is unrelated to linking, XP or credits. Source default off; accepted roadmap describes working era Republic/Empire defaults, but actual rule values were not read in this task. Rules support `c=<FACTION>` / `g=<FACTION>` and exact `<MAP_ERA_MODE>=<FACTION>` overrides, with clone-era Rep/CIS and civil-war ALL/IMP validation, duplicate refusal and exact-map precedence. No active matching rule/non-running status clears enforcement.

Guarded by map/faction context, settle time after context/round transitions (counter reset or return to waiting), valid integer slot 0–255, known opposing faction only, retry delay and disappearance cleanup. Players already on target, waiting/non/blank, or on an unknown special-mode faction are not blindly toggled. Identity key is the existing roster key-hash or slot/name fallback **inside this enforcer**, not a PGN public identity-link proof. Source default poll 4 seconds, retry 20 seconds, settle 10 seconds. It neither changes AI difficulty/population nor implements Phase 9. [U056:25-98] [U056:117-213] [U046:69-73] [U046:121-125] [U001:387-410] [U044:214-257]

<a id="bridge-admin-port"></a>
### Bounded internal SWBF2Admin client

Existing internal methods are pollChat/chat_update and sendChat/chat_send on `<ADMIN_BASE>/live/chat`; getServerStatus/status_get on `/live/dashboard`; getInstalledMaps/maps_installed on `/settings/maps`; getPlayers/players_update and swapPlayer/players_swap with PlayerId on `/live/players`. These are authenticated internal POST seams, **not public website routes or Discord commands**. No exposed general command executor, kick/ban, AI setter, map selector or weapon grant appears in this client. Requests serialize, retain the Admin session cookie, use a default 10-second timeout and validate JSON response shapes; invalid player slot refuses before dispatch. Transport/auth/error messages do not prove the action was undone; errors containing link material are genericized. Credentials are intentionally not read or included here. [U057:60-109] [U057:3-57]

<a id="bridge-owner"></a>
### Private runtime admission, pacing, hold and safe fallback

Opt-in private capability composition owns SDK interactions, all-origin chat privacy and send-return ingress. Failed optional progression/badge/challenge/economy/CoinFlip preparation does not manufacture a successful empty profile; source warns and keeps available ordinary features. A hold detaches private interaction admission and uses privacy-preserving legacy ingress; existing ordinary relay/battle work can remain. Utility execution is poll-only, preventing send-return batches from recursively issuing commands. Dispatched uncertain write/chat operations can hold private runtime; deadlines do not free a still-live operation or authorize automatic mutation retry. Startup/shutdown states are implementation controls, not public operator slash commands. Existing shutdown attempts a bounded owner/queue drain; a log/ready marker is not a full settlement proof. Do not clear retained safety markers or restart as routine documentation cleanup. [U058:111-149] [U033:179-264] [U044:337-349] [U033:16-118]

<a id="maintenance"></a>
## 14. Supported private maintenance is not a web/Discord control

This is a **capability reference**, not an executable maintenance playbook. No commands below were run; all actual config paths, actor IDs, selections, reasons and private state must come from the protected approved runbook. No credential or live configuration is included. Do not invoke initialize/migrate/backfill on an already activated store, restore old financial stores, purge evidence, rebaseline capture, re-register commands, add timers or resume an old maintenance runner as a “refresh.” Imports and processing require their existing independent approvals/exclusion/lease/backups and evidence checks. [U004:45-49] [U052:48-53] [U001:3-9]

<a id="maintenance-progression"></a>
### Progression manual initialize / process

CLI-only fixed entry takes `--config <PRIVATE_CONFIG_PATH>`; `--maintenance initialize|process` explicitly enables maintenance. Initialize request has only `action`; process has `action`, explicit `selection` and `operation`. Selection is a bounded list of approved game/player pairs; not a website query. Normal RPC exposes prepare/profile/menu/select/clear only and cannot invoke maintenance. Expected result is JSON then exit 0 for ok, 2 for failure. Use only under an approved operational scope; reloading the website never triggers this. [U049:15-32] [U059:3-22]

<a id="maintenance-achievements"></a>
### Badge manual initialize / process

CLI-only with explicit `--config <PRIVATE_CONFIG_PATH> --maintenance initialize|process`. Initialize has `action`; process has `action`, `selection`, `operation`. Domain selection is nonempty, at most 100 unique `{game, player}` pairs, canonical public player UUID and positive safe game number; process returns inserted/replayed/held. Normal profile/prepare is not processing. JSON result, exit 0/2; no new schedule. [U050:70-114] [U060:3-22]

<a id="maintenance-challenges"></a>
### Challenge manual initialize / ingest / process

CLI-only with explicit `--config <PRIVATE_CONFIG_PATH> --maintenance initialize|ingest|process`. Initialize/ingest request only `action`; process adds explicit `selection`, `operation`. Ingest validates and retains outbox manifest/witness/exclusion coverage; process admits bounded unique game/player pairs and reports inserted/replayed/held/pending/excluded. Capture does not itself import the recorded ledger or process challenges. Preserve baseline, latch and every accepted outbox record; ingestion does not compact them. Source/accepted operational bound is 10,002 files/32 MiB, 256 KiB per record; expansion/retention needs reviewed scope before exhaustion, not arbitrary deletion. [U053:24-46] [U053:62-78] [U052:48-52] [U061:3-22]

<a id="maintenance-economy"></a>
### Economy initialize / process / assist / adjust / correction

Private CLI `--config <PRIVATE_CONFIG_PATH> --operation <MODE>`, JSON on stdin; not normal player RPC. Exact mode request keys:

| Mode | Required JSON keys |
|---|---|
| initialize | action |
| process | action, selection, operation, now |
| assist | action, kind, actor, guild_id, now, operation, player, frame, reason |
| adjust | action, actor, guild_id, now, operation, player, delta, reason |
| correction | action, actor, guild_id, now, operation |

`action` equals mode. `assist` is only buy/show/hide on the fixed Bronze item (frame null for hide), still with balance/ownership constraints, configured-human authority and recorded reason. `adjust` appends an audited signed delta, never permits overdraft. `correction` selects an exact fixed-path, predeclared approved correction plan bound to actor/guild/player/game/digest/hold IDs/expected balance and decision reference, not arbitrary caller SQL or auto-recalculation. Process selection is at most 100 unique game/player pairs and gives inserted/replayed/held. Supplied actor is trusted only at this private boundary and still checked against configured authority. JSON exit 0/2; the public website cannot select these modes. [U041:147-195] [U062:3-25]

<a id="maintenance-coinflip"></a>
### CoinFlip migrate / pause / resume / audit

Private CLI `--config <PRIVATE_CONFIG_PATH> --operation migrate|pause|resume|audit`; exact JSON keys `action`, `actor`, `guild_id`, `now`, `request_id`, plus `reason` for pause/resume. No public parameter, slash command or website control selects these operations. Requires configured moderator/guild authority even for audit. Migration upgrades the existing economy to schema 2 and writes an **initial paused** control; no fresh initialization or reward replay. Pause/resume append audit controls with unique operation IDs; audit is read-only. Exact replay receipts do not imply the current effective paused/resumed state: later controls may exist. A final readable control slot is reserved for pause; refusal at capacity is deliberate, not an invitation to delete logs. Only explicit resumed state admits new wagers. Never re-run completed migration or a historical resume to bypass a current pause. [U043:59-83] [U063:3-17]

<a id="support"></a>
## 15. Failure interpretation and escalation without inventing features

| Symptom | Meaning / safe next step |
|---|---|
| Cannot find own profile from standings | Delivered onboarding limitation. Get moderator-provided public ID/URL; do not scrape names into an identity match. |
| 400 / lowercase-ID guidance | Recheck canonical public UUID and exact API query. Do not repair a different identifier into a guessed UUID. |
| 404 profile | Public reader did not find that ID; not a zero-stat/zero-balance account. |
| Only one panel unavailable | Readers/processing are independent; keep successful panels and investigate the named reader under separate approved scope. |
| New match not reflected after profile reload | Import/earning/ingestion/processing may not have run; webpage timer/reload does not run it. Held/pending coverage must not be treated as zero. |
| No nickname selection despite ownership | Current level/moderation/catalog may block it; ownership history is not automatic active selection. |
| Slash command absent | Source schema/registration/default visibility differ. `/nickname` is restricted; do not change permissions/register again without scope. |
| Link code typed but not linked | Single-use observation requires explicit human review/approval. Read private status/expiry; do not publish or brute force the code. |
| Generic private credits/flip failure or missing reply | Can be authority/scope/limits/transport/runtime uncertainty; do not infer no debit. Read authorized history and, if separately approved, private audit before another action. |
| Old report still says challenge conflict held | Use Calendar_Challenge_Record_Resolution.md and current closeout precedence; preserve the old report. A new conflict still needs its own investigation. |
| Team lock appears idle | Source requires enabled matching rule, running status, settled context, valid opposing faction/slot and retry allowance. Not evidence that Phase 9 exists. |

These explanations follow the documented guards, not a newly executed health test. [U008:51-212] [U012:39-151] [U040:60-84] [U042:3-39] [U002:17-25] [U056:89-171]

<a id="not-delivered"></a>
## 16. Explicitly not delivered / not exposed here

- **No self-service profile finder/name directory**; no leaderboard player links; no identity-by-name merge.
- **No website mutations**: login/link/nickname/credit purchase/frame selection/wager/admin/import/voting forms do not exist in the authored routes.
- **No extra registered commands** for XP grants, credit transfers, leaderboard rank, map votes, kick/ban, AI difficulty, weapons, custom classes, campaign or CoinFlip controls.
- **No automated imports or earning cadence**. The existing chat/status polling and backup uploader are not match-processing schedulers.
- **No real money**: no cash purchase, monetary value, cash-out, transfers or pay-to-win/gameplay unlock from credits/CoinFlip.
- **No native medal/weapon delivery**, no per-player award-pistol/rifle hook; dropped scope is not implemented scope.
- **No effective dynamic PvE delivery**: Phase 9 remains indefinitely deferred even though isolated controller research/source exists. Existing team-lock swaps are a different feature.
- **No custom classes**: Phase 10 research closed; limited author-reported stock tweaks remain unvalidated, not a delivered class system. No optional/required client modifications in any phase.
- **No persistent campaign or Phase 12 sidequests**; proposed outage notifications/events/voting/richer website/retention automation remain future/unstarted.
- **No claim to document all third-party SWBF2Admin/vendor screens or vanilla game administrative commands.** Only the actual owned bridge client’s bounded internal methods are identified; a vendor capability or historical plan is not a delivered PGN web/Discord control.

Boundaries: [U001:3-9] [U001:273-288] [U001:470-484] [U057:18-52] [U006:332-344] [U012:170-178]

<a id="questions"></a>
## 17. Explicit unresolved questions / evidence limits

**Profile onboarding is moderator-assisted.** The technical handoff provides a source-row lookup and a current/historical recorded-name candidate lookup for an authorized consistent copy. Neither is a shipped public finder or ownership proof. The correct player/candidate and authority remain operational inputs; no private player records were read. [H02][H03][H04]

**Recorded public base is resolved:** `https://helvete.pizza/swbfii`, from the accepted deployment binding. This resolves the draft's placeholder-only question without a new live request. It does not verify today's DNS/availability or later unpublished changes. [H01]

**Q-LIVE-STATE — What are current Discord visibility/overrides, runtime flags, latest processed coverage, balances and service health?** Not verified in documentation-only scope. Source/default behavior and historical accepted activation are documented separately. No network/private store/runtime configuration/process access was performed for documentation.

**Q-HUMAN-WITNESS — Was actual ordinary-member private nickname/credits/CoinFlip delivery or real-player settlement witnessed?** Retain existing acceptance qualifications; not a new blocker or human-test request. Phase5/7/8 notes distinguish source/native/registration/browser proofs from unobserved human Discord delivery and live settlement. Do not label registration or synthetic source tests as actual human use.

**Q-BACKEND-REVIEW — Did the historical incomplete Phase5 independent backend review later pass?** Not claimed. Owner accepted functional evidence; the incomplete review remains incomplete, not silently passed. This does not reopen a review request or development phase.

Evidence for retained qualifications: [U009:37-61] [U064:11-24] [U003:63-71] [U004:45-49]

<a id="coverage"></a>
## 18. Persisted coverage inventory and verification

Inventory totals are derived from the persisted item list, not summed mentally. A command is counted once by name; `/credits` choices are options, not five slash commands. In-game counterparts are counted separately from Discord utilities. Navigation counts individual rendered link instances. A profile panel is not a separate page and a JSON endpoint is not a form.

| Category | Count |
|---|---:|
| bridge_function | 6 |
| discord_prefix | 6 |
| discord_slash | 12 |
| feature_rules | 5 |
| game_command | 8 |
| private_maintenance | 5 |
| public_api | 6 |
| website_control | 2 |
| website_form | 1 |
| website_navigation | 6 |
| website_page | 2 |
| website_panel | 5 |
| workflow | 1 |
| **Total inventory entries** | **65** |

Authored-route/control scan: 2 page components; 1 literal HTML form; 1 select; 2 buttons (the profile submit belongs to its form); 6 navigation link instances. Static schema parsing derives 12 slash names; utility-parser inspection derives 6 Discord prefix names. This is a static documentation coverage check, not an app test or a live registration query.

| Stable ID | Category | Covered item | Source evidence |
|---|---|---|---|
| `profile-finding` | workflow | [Finding and sharing the correct public ID](#profile-finding) | [U007:82-86] |
| `web-home` | website_page | [Homepage /](#web-home) | [U006:114-361] |
| `web-profile` | website_page | [Recorded player profile /player/](#web-profile) | [U012:154-328] |
| `web-profile-form` | website_form | [PGN public player ID → View profile](#web-profile-form) | [U012:170-178] |
| `web-season` | website_control | [Leaderboard Season selector](#web-season) | [U006:254-272] |
| `web-retry` | website_control | [Leaderboard Retry connection button](#web-retry) | [U006:279-293] |
| `web-nav-home` | website_navigation | [PGN logo → top](#web-nav-home) | [U006:124-127] |
| `web-nav-intel` | website_navigation | [Intel navigation](#web-nav-intel) | [U006:130-130] |
| `web-nav-standings` | website_navigation | [Standings navigation](#web-nav-standings) | [U006:131-131] |
| `web-nav-join` | website_navigation | [How to join](#web-nav-join) | [U006:148-148] |
| `web-nav-view-standings` | website_navigation | [View standings](#web-nav-view-standings) | [U006:149-149] |
| `web-nav-profile-home` | website_navigation | [Profile → PGN server home](#web-nav-profile-home) | [U012:162-162] |
| `panel-statistics` | website_panel | [Recorded statistics and recorded seasons](#panel-statistics) | [U012:180-225] |
| `panel-progression` | website_panel | [PGN progression and earned nickname history](#panel-progression) | [U012:227-259] |
| `panel-badges` | website_panel | [PGN recorded-match badges](#panel-badges) | [U012:260-279] |
| `panel-challenges` | website_panel | [PGN daily / weekly challenges](#panel-challenges) | [U012:280-302] |
| `panel-credits` | website_panel | [PGN fictional credits, Bronze frame and Coin Flip notice](#panel-credits) | [U012:303-327] |
| `api-leaderboard` | public_api | [GET api/leaderboard.php](#api-leaderboard) | [U015:54-236] |
| `api-player` | public_api | [GET api/player.php](#api-player) | [U025:1-37] |
| `api-progression` | public_api | [GET api/progression.php](#api-progression) | [U020:1-42] |
| `api-achievements` | public_api | [GET api/achievements.php](#api-achievements) | [U021:1-42] |
| `api-challenges` | public_api | [GET api/challenges.php](#api-challenges) | [U022:1-42] |
| `api-economy` | public_api | [GET api/economy.php](#api-economy) | [U023:1-42] |
| `slash-link` | discord_slash | [/link](#slash-link) | [U027:14-14] |
| `slash-unlink` | discord_slash | [/unlink](#slash-unlink) | [U027:15-15] |
| `slash-unlink-confirm` | discord_slash | [/unlink-confirm](#slash-unlink-confirm) | [U027:16-16] |
| `slash-link-confirm` | discord_slash | [/link-confirm](#slash-link-confirm) | [U027:17-17] |
| `slash-link-status` | discord_slash | [/link-status](#slash-link-status) | [U027:18-18] |
| `slash-link-review` | discord_slash | [/link-review](#slash-link-review) | [U027:19-19] |
| `slash-link-approve` | discord_slash | [/link-approve](#slash-link-approve) | [U027:20-20] |
| `slash-link-reject` | discord_slash | [/link-reject](#slash-link-reject) | [U027:21-21] |
| `slash-link-revoke` | discord_slash | [/link-revoke](#slash-link-revoke) | [U027:22-22] |
| `slash-nickname` | discord_slash | [/nickname](#slash-nickname) | [U028:1-8] |
| `slash-credits` | discord_slash | [/credits](#slash-credits) | [U029:1-7] |
| `slash-coinflip` | discord_slash | [/coinflip](#slash-coinflip) | [U030:1-6] |
| `prefix-stats` | discord_prefix | [!stats](#prefix-stats) | [U008:284-298] |
| `prefix-xp` | discord_prefix | [!xp](#prefix-xp) | [U008:275-281] |
| `prefix-rank` | discord_prefix | [!rank](#prefix-rank) | [U008:275-283] |
| `prefix-awards` | discord_prefix | [!awards](#prefix-awards) | [U008:266-273] |
| `prefix-challenges` | discord_prefix | [!challenges](#prefix-challenges) | [U008:266-273] |
| `prefix-balance` | discord_prefix | [!balance](#prefix-balance) | [U008:258-265] |
| `game-link` | game_command | [`!link <word-one> <word-two>`](#game-link) | [U034:88-110] |
| `game-stats` | game_command | [Game !stats](#game-stats) | [U008:284-298] |
| `game-xp` | game_command | [Game !xp](#game-xp) | [U008:275-281] |
| `game-rank` | game_command | [Game !rank](#game-rank) | [U008:275-283] |
| `game-awards` | game_command | [Game !awards](#game-awards) | [U008:266-273] |
| `game-challenges` | game_command | [Game !challenges](#game-challenges) | [U008:266-273] |
| `game-balance` | game_command | [Game !balance](#game-balance) | [U008:258-265] |
| `game-battle` | game_command | [Game !battle (configured prefix/name)](#game-battle) | [U047:91-99] |
| `feature-xp` | feature_rules | [Lifetime XP / level / rank rules](#feature-xp) | [U048:7-75] |
| `feature-nicknames` | feature_rules | [Nickname ownership, selection and moderation](#feature-nicknames) | [U039:67-149] |
| `feature-badges` | feature_rules | [Lifetime recorded-match badge processing](#feature-badges) | [U050:78-125] |
| `feature-calendar` | feature_rules | [Prospective calendar challenges and evidence](#feature-calendar) | [U053:20-88] |
| `feature-economy` | feature_rules | [Fictional-credit earning and shared financial history](#feature-economy) | [U041:124-145] |
| `bridge-game-discord` | bridge_function | [Game → Discord chat relay](#bridge-game-discord) | [U044:90-104] |
| `bridge-discord-game` | bridge_function | [Discord → game chat relay and attachments](#bridge-discord-game) | [U044:259-332] |
| `bridge-map-announcements` | bridge_function | [Friendly current / next map announcements](#bridge-map-announcements) | [U044:152-194] |
| `bridge-team-lock` | bridge_function | [Configured human faction/team lock](#bridge-team-lock) | [U044:214-257] |
| `bridge-admin-port` | bridge_function | [Bounded internal SWBF2Admin client](#bridge-admin-port) | [U057:3-57] |
| `bridge-owner` | bridge_function | [Private runtime admission, pacing, hold and safe fallback](#bridge-owner) | [U033:16-118] |
| `maintenance-progression` | private_maintenance | [Progression manual initialize / process](#maintenance-progression) | [U059:3-22] |
| `maintenance-achievements` | private_maintenance | [Badge manual initialize / process](#maintenance-achievements) | [U060:3-22] |
| `maintenance-challenges` | private_maintenance | [Challenge manual initialize / ingest / process](#maintenance-challenges) | [U061:3-22] |
| `maintenance-economy` | private_maintenance | [Economy initialize / process / assist / adjust / correction](#maintenance-economy) | [U062:3-25] |
| `maintenance-coinflip` | private_maintenance | [CoinFlip migrate / pause / resume / audit](#maintenance-coinflip) | [U063:3-17] |

<a id="sources"></a>
## Sources (local, raw-byte pinned)

**U001** — `C:/PGN/staging/project-closeout-docs-20261206/before-final-closeout-pointers/Roadmap_Phases_5_12.md`

Raw-byte SHA-256: `97563e868360aa1083fb558e7d3fae24bb2f3b4a81b824b1969d99663d080707`. Cited lines: 3–9, 273–288, 387–410, 470–484.

**U002** — `C:/PGN/SWBFII/docs/hermes/Calendar_Challenge_Record_Resolution.md`

Raw-byte SHA-256: `90102ea76355a33e9b710a93b41d5a944770e698a0286fb5b68ec0cff29bf105`. Cited lines: 3–25, 5–25, 17–25.

**U003** — `C:/PGN/SWBFII/docs/hermes/Phase_7_Credits_Live_Activation.md`

Raw-byte SHA-256: `53961688e53355d9b33e849189859484cb6a3c8b03eb05d06bea337211a8d65b`. Cited lines: 7–27, 31–37, 57–71, 63–71.

**U004** — `C:/PGN/SWBFII/docs/hermes/Phase_8_CoinFlip_Live_Activation.md`

Raw-byte SHA-256: `d34c42d10275c6a11bee14d5f1b9ab489cfec6685ee846ef99c004025893ea00`. Cited lines: 18–22, 39–49, 45–49.

**U005** — `C:/PGN/staging/project-closeout-docs-20261206/verification/source-acceptance-check.json`

Raw-byte SHA-256: `2737734392359dd44fb7f3ec29479dd96cf90216c8c3f815b3171906bd89351d`. Cited lines: 1–10.

**U006** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/src/routes/+page.svelte`

Raw-byte SHA-256: `fd6a5094e61257baf00fc4f4e3e81470baa7fb3dc594e046026dd741eaa480fa`. Cited lines: 4–12, 40–54, 61–111, 79–99, 79–105, 79–111, 114–361, 124–127, 130–130, 131–131, 148–148, 149–149, 153–189, 215–242, 254–272, 279–293, 279–351, 332–344.

**U007** — `C:/PGN/SWBFII/docs/hermes/Phase_4_Current_Closeout_Checkpoint.md`

Raw-byte SHA-256: `b4916a8cd9f11bb1ddeaf3dacf11bbb895c33d6439ab410cd95d18ec41f70a1b`. Cited lines: 53–55, 53–56, 60–60, 82–86.

**U008** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4.js`

Raw-byte SHA-256: `91adde60afe4ece8647349360e7df4bd9e23bdb32ccc85e38ea6b26e2f0887ee`. Cited lines: 11–14, 24–37, 28–50, 51–60, 51–212, 62–96, 98–115, 117–135, 137–208, 137–212, 144–155, 214–248, 232–237, 250–298, 258–265, 266–273, 275–281, 275–283, 284–298, 300–302, 303–306, 303–327.

**U009** — `C:/PGN/SWBFII/docs/hermes/Phase_5_Live_Activation_Checkpoint.md`

Raw-byte SHA-256: `c11e19b209d270f76a4a75acd9da450750f8debb39c4a1547d1ce678978bd9a3`. Cited lines: 37–61, 55–61.

**U010** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/svelte.config.js`

Raw-byte SHA-256: `e408433ef9beaa9d56a1224a92d359f03c96ce6fd8ca367ce5025098d0f1f14a`. Cited lines: 5–16.

**U011** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/src/routes/player/+page.ts`

Raw-byte SHA-256: `460dc4572925ba7b06f65b3528bc50a48821462ff0af31fc44b0e88dfcb0be9d`. Cited lines: 1–1.

**U012** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/src/routes/player/+page.svelte`

Raw-byte SHA-256: `f65a5b8b75348400373221459f4667476fe5245c8bb8ae59531c96b4a0f6c446`. Cited lines: 39–59, 39–149, 39–151, 51–76, 154–328, 162–162, 163–174, 163–177, 170–178, 180–225, 191–215, 227–259, 260–279, 280–302, 303–327.

**U013** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/src/lib/economy.ts`

Raw-byte SHA-256: `3eb431785ed3e415d834298c7028bfb6cb44a560a93f8731d40cfbfd6ab3ad26`. Cited lines: 49–76, 52–76.

**U014** — `C:/PGN/staging/project-closeout-docs-20261206/profile-lookup-by-source-row.sql`

Raw-byte SHA-256: `37b721dbc95d3db7b6da17a6e4a62d043691fd1199608749a812d0345bd7f3a2`. Cited lines: 1–21.

**U015** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/leaderboard.php`

Raw-byte SHA-256: `33b8993813f8471f6858e7c3b04b1c4ec8dcc63a22b704cace07a0d68de107d3`. Cited lines: 4–13, 54–236, 188–201.

**U016** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/RecordedProfile.php`

Raw-byte SHA-256: `83141c32ca121eb139d877e66ab2e3030257daa162d3291cd857e3c28e401bf1`. Cited lines: 81–115, 104–170.

**U017** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/NicknameProfile.php`

Raw-byte SHA-256: `77b7a8c8d4f8709f68b30365246c55e53e3a861ec5f5164c75e27e942159d949`. Cited lines: 12–23, 47–60.

**U018** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase6-achievements.js`

Raw-byte SHA-256: `3edf1b78f51d739cb43fdb18614d457a0ba7ee789a8fb010afad040928b5792a`. Cited lines: 24–36.

**U019** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase6-challenges.js`

Raw-byte SHA-256: `8064f843d325ab62bcc76940780128da9a79acf9a25139d31b183d0deec2cab3`. Cited lines: 12–22.

**U020** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/progression.php`

Raw-byte SHA-256: `91b895295340fead8972e7431ad54ec7ed6c8215a5233c4a735a578bf2c9803b`. Cited lines: 1–42, 3–42.

**U021** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/achievements.php`

Raw-byte SHA-256: `c77468993df704a59f41cd963e434080b7ad935b97e0990c3387472bfdc395f2`. Cited lines: 1–42, 3–42.

**U022** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/challenges.php`

Raw-byte SHA-256: `86538b2b88e1e26c73dcf9eeb9e1cc047ef37de9a2963289b9ba79ea18fe3460`. Cited lines: 1–42, 3–42.

**U023** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/economy.php`

Raw-byte SHA-256: `aaf1bf18ed5074763f6b28f2cc8d86ad3889b2819c94f859613308f19db9dc2f`. Cited lines: 1–42, 3–42.

**U024** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/.htaccess`

Raw-byte SHA-256: `1640e1d0643c711aabb2c73b7d095e3d0d50ba1a271e1f64309782add4d038cf`. Cited lines: 1–11.

**U025** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/player.php`

Raw-byte SHA-256: `3af946a47782bc46e51957eec1d994acc29cb38a6b110b2639158e55b70ab2da`. Cited lines: 1–37.

**U026** — `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/EconomyProfile.php`

Raw-byte SHA-256: `d2193cbf36299a0aad7c9bb30717ef8f2b0983310f0312d41851121a389c15e8`. Cited lines: 14–38.

**U027** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-commands.js`

Raw-byte SHA-256: `5b79b57962978823ab158a0d74bd56b20384c59599b44867c9cad1174e388fce`. Cited lines: 8–25, 9–24, 14–14, 15–15, 16–16, 17–17, 18–18, 19–19, 20–20, 21–21, 22–22.

**U028** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase5-nickname-commands.js`

Raw-byte SHA-256: `0a6b3f9eb3c8653bbf89c2fab9e5a4ef6f4ed4bced1fab59bdbd99f578afa5e0`. Cited lines: 1–8.

**U029** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase7-commands.js`

Raw-byte SHA-256: `c7b4572114e17997e9cf13073169503dfe770c99240d7b3e12e93761c3fe9501`. Cited lines: 1–7.

**U030** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase8-commands.js`

Raw-byte SHA-256: `6a5f9ca9924fd978ed015c3bccde25ffad71ea5e134a9ff4859c1974bb71d9ca`. Cited lines: 1–6.

**U031** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-sdk.js`

Raw-byte SHA-256: `b726f82575647dba5036744b4adffe4c501d1727d7da87a262d3229dc3ed27dd`. Cited lines: 17–70.

**U032** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-guards.js`

Raw-byte SHA-256: `e4eed90ff20785d58219f509ab291a20e10317432d7dfa17a57991dad4455ff9`. Cited lines: 1–33.

**U033** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-runtime.js`

Raw-byte SHA-256: `b4bcb67b0db3f504eb7096dd34c8a93a1f82e34fab7cadb7ba8a8d5463d53f37`. Cited lines: 16–118, 179–264, 200–237.

**U034** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/src/LinkingEngine.php`

Raw-byte SHA-256: `e7a846a5b184a5de03e53d31c35b5004b6165172810cc30d423fdddfdf8d3ff7`. Cited lines: 78–125, 88–110, 130–141, 130–147, 142–156, 158–168, 170–177, 179–193, 195–205, 207–225, 227–245, 249–265, 299–324.

**U035** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-linking/src/Linking.php`

Raw-byte SHA-256: `1197810f1af0e0f8fbb28fd169e00e237a4423c9dbeede233254e9c5440756ec`. Cited lines: 13–21, 46–53.

**U036** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-short-code.js`

Raw-byte SHA-256: `9ca7d7a75c06114b16c994558c5d22b144f61c3413ecab8016f793b0d363420c`. Cited lines: 1–24.

**U037** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase4-ingress.js`

Raw-byte SHA-256: `cf15de18d7d477946f2769860295898dd1c24aed4e82d62b75537e3d3d9f5c09`. Cited lines: 6–23, 6–32, 14–22.

**U038** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase5-nicknames.js`

Raw-byte SHA-256: `714281fee9f7727cdb517fb6d78e9b7bdf829569719a0226ba231f5048c37bd0`. Cited lines: 1–43.

**U039** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/Nicknames.php`

Raw-byte SHA-256: `a6ef542f30f28746a9d89435c27637bfa90993c0791bd841c98c88256706d06f`. Cited lines: 67–149, 142–187, 151–187.

**U040** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase7-economy.js`

Raw-byte SHA-256: `8fbb075746cf0d7f0c3aa4086abf0ac26a88e98e860681704bfc130f5ce3ddf3`. Cited lines: 24–41, 42–84, 60–84.

**U041** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/src/Engine.php`

Raw-byte SHA-256: `c3654ab0d68e3caaaa2d1a7e9b50b32bd185008197fcae122c78f18dbea8a49c`. Cited lines: 35–117, 124–145, 147–195, 172–214, 197–214.

**U042** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase8-coinflip.js`

Raw-byte SHA-256: `a7224aa89df1c3de9f701126df01469360d2b5c821eb90fb968f6feb5206c6cc`. Cited lines: 3–39.

**U043** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/src/CoinFlip.php`

Raw-byte SHA-256: `a99ea7e38b3280ac46f8fc43453a6ac676de877ad2c600e1779fc3f11940cb1b`. Cited lines: 35–58, 59–83.

**U044** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/index.js`

Raw-byte SHA-256: `b1ea719fe502c8e26ef2aebe22c955bcc298d64486f39650edf804aa02bf21fe`. Cited lines: 90–104, 106–149, 152–194, 214–257, 259–332, 322–332, 337–349.

**U045** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase5-progression.js`

Raw-byte SHA-256: `f1e7905b364472435f7c95be09b5062cec598836bd79ec1dd769e8fb8006f2a8`. Cited lines: 24–48.

**U046** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/config.js`

Raw-byte SHA-256: `08e33e76f30a13961bfc465fb2eedbdec98dfd9d2bd69832fd6da4045860696c`. Cited lines: 69–73, 100–128, 104–120, 121–125, 126–128.

**U047** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/map-labels.js`

Raw-byte SHA-256: `c6b70e7a8103e02595bc6224d31d56e2c9bcd7ca6e0fd058363133a56382c56e`. Cited lines: 49–93, 91–99.

**U048** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/src/XpPolicy.php`

Raw-byte SHA-256: `2c47abe8a923d1d0e82c412f24065c13c624f5a5687c5c90910d1ca79aa7a2c9`. Cited lines: 7–75.

**U049** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/production/ProductionProgression.php`

Raw-byte SHA-256: `8591880463c331c987c69aac54d0645c8672748913aace37c192e24a403133c6`. Cited lines: 15–32.

**U050** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/src/Engine.php`

Raw-byte SHA-256: `77ae42943c03625f3eae720c8ad8dc5f78b4e2abd85c276675500273afeb5f1c`. Cited lines: 23–27, 70–114, 78–125.

**U051** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/src/Calendar.php`

Raw-byte SHA-256: `6d51679ffa86d8328a63b134d9c467186af72c20bc39cb197ed695e45b5e3a90`. Cited lines: 11–33.

**U052** — `C:/PGN/SWBFII/docs/hermes/Phase_6_Challenge_Live_Activation.md`

Raw-byte SHA-256: `8f87b84853afb445c81e951b14fcce71fb94e1b24383e06fa073a17fe8a458f0`. Cited lines: 1–12, 48–52, 48–53.

**U053** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/src/Engine.php`

Raw-byte SHA-256: `0ef43ed8da4e6ba0753a8bf574af93a0d31cf698ea42257428370776b84b7911`. Cited lines: 20–88, 24–46, 62–78.

**U054** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/sanitize.js`

Raw-byte SHA-256: `ddcec095730e3f438b8f9ad299f8623b990f8924750884283ec4836d774b516c`. Cited lines: 10–29, 32–47.

**U055** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/friendly-map-announcements.js`

Raw-byte SHA-256: `27b3cfd38d43cc29721181866993a397ee254a510d7c8446e6b6016a4b5e8bcc`. Cited lines: 5–27.

**U056** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/team-lock.js`

Raw-byte SHA-256: `5af371f665ec35fcb3b0e7572dfaed3b2b393a5632de4fd8ce5d6d9c0d0f77d5`. Cited lines: 25–98, 89–171, 117–213.

**U057** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/swbf2-admin-client.js`

Raw-byte SHA-256: `638a26eb38df8accdbf449886d8b9f1fbf5ea2f2f4b0784fd469475e1e2ae90a`. Cited lines: 3–57, 18–52, 60–109.

**U058** — `C:/PGN/staging/phase4-shortcodes-dev/discord-bridge/src/phase5-start.js`

Raw-byte SHA-256: `0db0a9c3d62f500d73aaffe23276c5d68bdc01824ca29518063b526d7af29051`. Cited lines: 111–149.

**U059** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-progression/production/pgn-progression-production.php`

Raw-byte SHA-256: `256dfeac3c527115646fd1689da36c3d95cee30273d7d58f4411b342534c9440`. Cited lines: 3–22.

**U060** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-achievements/production/pgn-achievements-production.php`

Raw-byte SHA-256: `20ed301a83bb2307d9c00817d59aab8c948cd6371463c49dc9bebef68f49ccdf`. Cited lines: 3–22.

**U061** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-challenges/production/pgn-challenges-production.php`

Raw-byte SHA-256: `9065f2ba5666ddbf2394c5a083d7c24dd31e559bb3a6b51bfa2f672befe36c85`. Cited lines: 3–22.

**U062** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/pgn-economy-maintenance.php`

Raw-byte SHA-256: `81f823567d5a9939262df0e85d1ab6302a829f2df7fad4b35e80cef9d142c993`. Cited lines: 3–25.

**U063** — `C:/PGN/staging/phase4-shortcodes-dev/pgn-economy/production/pgn-coinflip-maintenance.php`

Raw-byte SHA-256: `a45b08dcfca0e3528bb4a35dccf4b38a2b0d1f644b5a861ae6617c30d261fa0e`. Cited lines: 3–17.

**U064** — `C:/PGN/SWBFII/docs/hermes/Phase_5_Functional_Acceptance_Amendment.md`

Raw-byte SHA-256: `0851f8e79c6edd13ab23defa465a7ac41cd14527f0904891518d7c1eda384f92`. Cited lines: 11–24.

## Handoff preparation references

- [H01] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Acceptance_Checkpoint.md:23-38` — Recorded public site and private path bindings; owner-attested initial acceptance; SHA256 `efa7f8c44ffca6e3dbf5aee4341f3d69b0e77e8e54ed849ceafac8f405e32ca6`.
- [H02] `C:/PGN/staging/phase4-shortcodes-dev/pgn-identity/migrations/001-foundation.sql:13-40` — Source-row mapping and revisioned aliases; SHA256 `245270f3651820654550ae6083073916781403120902319280b2fe6e0c11441f`.
- [H03] `C:/PGN/staging/phase4-shortcodes-dev/website/source/static/api/lib/RecordedProfile.php:104-124` — Canonical public UUID and mapped latest alias lookup; SHA256 `83141c32ca121eb139d877e66ab2e3030257daa162d3291cd857e3c28e401bf1`.
- [H04] `C:/PGN/staging/project-closeout-docs-20261206/verification/profile-lookup-example.json:1-22` — Nine authored in-memory SELECT example checks; no private data; SHA256 `036e3a74da8ad2c2832e9f93c86659a30e8873e31cd58a8affafdc2a6d5acad0`.
- [H05] `C:/PGN/SWBFII/docs/hermes/Phase_3_Production_Activation_Runbook.md:35-44` — Recorded frozen writer/source/migration layout; see linked exact CLI contract; SHA256 `45148d38af236c5346a6cdbc73ebcd0ed638bf4e25765608b8ab939f649cd3bb`.
