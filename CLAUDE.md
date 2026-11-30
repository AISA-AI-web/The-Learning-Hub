# CLAUDE.md

Notes for future sessions on The Learning Hub.

## Redesign: one design system for every page — 10 November 2026

Brandon: the Hub "looks outdated, the menu bars are not unified, some of the buttons are just random"; he wanted it to look
like a flagship company's site. Before this, each section had its own colour (indigo PD, teal Tools, pink Media, orange
Library and Orientation, navy home), its own hero, its own buttons, Poppins + Inter on 44 pages and DM Sans on 7, and
emoji as icons.

- **`auth/hub.css`** is the design system, linked in the `<head>` of every page (just before `gate.js`): tokens
  (`--lh-*`: purple `#21076C` for structure, gold `#D8B664` for emphasis, white surfaces, `--lh-tint` `#F2EFFA`), DM Sans
  everywhere (Cairo for Arabic), and the components every page uses: `.lh-hero` (the page header: eyebrow, title,
  lede, actions, on full-bleed purple), `.lh-btn` (`--primary`, `--gold`, `--secondary`, `--ghost`, `--on-dark`),
  `.lh-card` (+ `--link`), `.lh-icon`, `.lh-chip`, `.lh-grid`, `.lh-section-head`, `.lh-footer`. Every class starts
  `lh-`, so nothing clashes with Tailwind or a page's own styles. **A new page:** copy `index.html`'s or `pd.html`'s
  header, use these classes, and link `hub.css`; `tests/topbar-test.js` fails if a page with `gate.js` does not.
- **`auth/tw-brand.js`**, loaded right after each Tailwind page's own `tailwind.config` script, folds the brand into
  that config: indigo, violet, purple, blue, sky, cyan, teal, fuchsia and pink become the AISA purple scale, yellow the
  gold scale. **Green, amber, orange and red are left alone: they mean a status** (done, needs attention, required,
  problem) and nothing else. A new Tailwind page needs the same `<script src="…auth/tw-brand.js?v=1">` after its config.
- **The top bar (`menu.js?v=26`, so `gate.js?v=44`)** is rebuilt: the seal and "Learning Hub" on the left; the nav
  (My Dashboard, PD Modules, AI Literacy, Tools, Media, More ▾, and Admin ▾ for admins) with the page's section marked
  by a gold underline and `aria-current`; search, language, bell and an account button (initials) on the right. The
  account menu holds My Dashboard, Request or report, the admin pages (admins) and Sign out. The Back and Home buttons
  and the coloured My Dashboard / Admin / Analytics pills are gone (the browser has Back; the logo is Home; Admin and
  Analytics are in the Admin menu). Below 1100px (`NAV_MIN`) the nav moves into the drawer, grouped You / Learn /
  Resources (+ Admin). `NAV`, `MORE`, `ADMIN` and `DRAWER` at the top of `menu.js` are the one list of where things
  are: **a new section goes there**, with a `match` for its folder. The drawer is `visibility:hidden` when closed (its
  shadow used to show as a grey band down the left edge of every page). The bar is still 60px (`BAR_HEIGHT`), so the
  sticky bars at `top: 3.75rem` are unchanged.
- **`tests/topbar-test.js`** checks the bar fits its row at 30 widths from 320 to 1600px for staff and an admin in both
  languages, the current section, More, the account and Admin menus, the drawer, the greeting, the language switch,
  and that every page links `hub.css`. It supersedes the measuring by hand in *Top bar — too wide for admins*.
- **The home page** (`index.html`) no longer uses Tailwind: a purple header that greets the person by first name
  ("Good morning, Ada."), *What's new* beside it (the Digital Lion issue, PD Day, the survey; the newsletter swap is
  still `issue-release.js`'s `data-dl-show/hide/preview`), the three main places (PD Modules, AI Literacy, Tools), the
  newsletter and Orientation, then Media, Committees, Library and the Secondary Hub. Leo the emoji lion is gone from
  the home page (Orientation has its own card); `.leo-mascot` in `FAB_AVOID` is now harmless.
- **The sign-in screen** (`gate.js`) is on the brand too: purple, the seal, DM Sans.
- Section pages, guides and modules have the standard header and the brand palette (see the pull request for the page
  by page list). Newsletter issues (`Media Hub/<mon><day>.html`) keep their own designed look, like an email, and
  `ai-literacy-scope-and-sequence.html` (a standalone reference document) is unchanged.

## Moving to Supabase — started 30 October 2026

The Hub's data and backend are moving off the spreadsheet and Apps Script to the school's Supabase
project. The plan, the server (`learning-hub` edge function), the database (schema `learning_hub`)
and the step-by-step prompts live in **AISA-AI-web/AI-Lessons**: `learning-hub/README.md` and
`supabase/SETUP-PROMPTS.md` (prompts 19–21, the copy, the switch). The new server speaks this
backend's language exactly – same actions, fields and error codes – and a test there runs this
backend's own code beside it and compares every answer and every email.

- **`auth/apps-script/91_bridge.gs`** is the bridge, copied from AI-Lessons
  (`learning-hub/bridge/91_bridge.gs`, the source: change it there first). It does nothing until
  the Script property `MOVED_TO` is set (`bridgeSwitch`); then `doPost`/`doGet` pass every
  request on to the new server, and `bridgeRun` (every minute) sends the queued emails.
- **Until the switch, a change to the backend here must also go to the new server**
  (`supabase/functions/learning-hub/core.mjs` in AI-Lessons, and a fresh copy of the `.gs` files in
  its `learning-hub/old/`, so its parity test compares the two again). A new survey: its spec in
  `SURVEY_SPECS` in both.
- **Since the switch `API_URL` in `auth/gate.js` is the new server**,
  `https://kttgudordfvhdrkcancp.supabase.co/functions/v1/learning-hub?forceFunctionRegion=eu-central-1`
  (`forceFunctionRegion` keeps it in Frankfurt and adds no CORS pre-check; `?v=36`). The Apps
  Script web app's address is `APPS_SCRIPT_URL` beside it: nothing calls it, but it is the
  bridge's home and the deployment `deploy.mjs` updates, and it still passes on any request that
  reaches it. The new server queues an email for the bridge rather than sending it while the
  person waits, and answers `queued: n`; `countQueuedAsSent()` in `gate.js` counts those as sent,
  so the pages' "n sent" and "on its way" read as before. A failure after that shows in
  `bridgeCheck` (`mail_failed`), not on the page.
- **Later**, the pages move to Cloudflare Pages; the 31 MB station-guides zip is over its 25 MB
  limit per file and has to be split or linked from Drive first.
- **Hub Analytics (3 Nov 2026) was mirrored there** on AI-Lessons' branch
  `claude/focused-cerf-0p87pf`: the `notifications` and `usage` parts in `core.mjs`, the two changed
  `.gs` files in `learning-hub/old/`, parity-test calls, and one read-only SQL function,
  `supabase/migrations/20261103120000_learning_hub_usage.sql` (`srv_hub_usage`), which a person
  applies after the merge (AI-Lessons' CLAUDE.md, *Changing the database*).

## Request or report: trainings, problems and ideas from staff — added 9 November 2026

Brandon: staff and admins should be able to **request a training**, and report **bugs and things they'd like more of**, through a
form that gathers as much context as possible, so a request can be handed straight to an AI assistant to build or fix,
without him auditing the site for improvements.

- **`request.html`** (+ `request.js?v=1`), for everyone: choose *Request a training*, *Report a problem* or *Share an idea*; each
  has its own questions (`?type=training|bug|idea` opens one). The questions are in **`request-spec.js?v=1`**, shared with the
  inbox, which labels the answers and writes the prompt from them. *Required* there must match `REQUEST_KINDS` in AI-Lessons'
  `supabase/functions/learning-hub/core.mjs` (training: title, why, audience, outcomes; problem: title, what happened, and
  where on the page only; idea: title, problem). A draft is kept on the device (`aisa_request_draft_v1`, per person and kind)
  until it is sent. Below the form, *Your requests* (`my_requests`) shows each one's status and the team's note.
- **What goes with it** (shown in *What else is sent with it* before sending): the page they came from (`?from=`, which the menu
  link fills in, or the referrer), browser, system, screen, language, Hub language and time zone; and for a problem, if the box
  stays ticked, **the errors `gate.js` noticed on that tab** (`aisaAuth.recentErrors()`: script errors, unhandled rejections and
  server calls that failed for good, at most eight, in `sessionStorage` `aisa_recent_errors_v1`; messages, file names and pages
  only, never a token or anything typed).
- **The way in:** a floating **Request or report** button at the bottom right of every page (`.aisa-fab`, built by `menu.js`,
  so on all 53 pages; Brandon asked for it on 9 Nov 2026, in place of the first version's link at the foot of the menu
  drawer). A purple pill with a gold ring; on phones (640px and below) a circle with the icon only. It is left off
  `request.html` itself and out of print. Its link carries the page and hash at the moment of the click (`?from=`). It sits
  at layer 1000: above the page, below the menu's own layers and any pop-up (the readiness notice is 10000, the Anti-Bullying
  preview gate higher), which cover it as they should. **`FAB_AVOID` in `menu.js`** lists what already sits in that corner,
  and `placeFab()` lifts the button above whichever is there, on scroll, resize and clicks: a module's Previous/Next bar
  (`.aisa-train-nav`; AI & Assessment's own `.aia-nav-bar`), the Committees shortcuts button, Return to School's Gem helper,
  Leo on the home page (phones), and Tools & Resources' own *Request a Tool or Resource* button. **Anything new fixed in the
  bottom-right corner needs its selector there, or `data-fab-avoid`.** Checked on all 53 pages at 1280 and 390px, scrolled to
  the top, middle and bottom: it covers no floating control. Also: search entries, the admin drawer's *Requests inbox*, and
  the admin dashboard's Tools menu.
- **`admin-requests.html`** (+ `admin-requests.js?v=2`), admins only (`admin_requests` checks the `admins` table): every request,
  newest first, opening on the open ones (new, planned, in progress), with the person's job, department and division from the
  staff list, an *Urgent* chip (urgent, cannot finish, really needed), filters by status and kind, and a search through every
  answer. **Copy AI prompt** writes a request up for an AI assistant (`promptFor()`): what the Hub is, where the pages and the
  server are, the rules (this repository is public, so no names; CLAUDE.md; branch and pull request; the `?v=N` cascade; the
  brand; [TO CONFIRM] rather than inventing), the request in full, what was sent with it, and what to do with that kind
  (a training: a module like the others, listed everywhere modules are listed; a problem: reproduce, fix the cause, test; an
  idea: the smallest useful version, or a plan). Tick several for one prompt. **Keep `promptFor()` in step with the Hub** when
  where modules are listed, or the conventions, change. Setting a status and a note tells the person in their bell (unless
  unticked) and shows on their request page. `#r<id>` opens one request, whatever its status (the email links there).
- **The server** (AI-Lessons, `learning-hub/README.md`, *Requests from staff*): `submit_request`, `my_requests`, `admin_requests`,
  `admin_request_update`, table `learning_hub.requests`, migration `20261109160000_learning_hub_requests.sql`. A new request puts
  a bell notification, and an email when the bridge can send, to `LEARNING_HUB_REQUEST_NOTIFY` (default bbaki@). At most 10 a
  person and 400 in all a day. Until the function is deployed and the migration applied the form says "the Hub's server is not
  ready for requests yet" and keeps the draft, and the inbox says so.
- **`gate.js?v=42`** on all 53 pages (`request.html` and `admin-requests.html` are the 52nd and 53rd): `aisaAuth.submitRequest`,
  `myRequests`, `adminRequests`, `adminRequestUpdate`, `recentErrors`; `menu.js?v=24`, `search-index.js?v=20`. The floating
  button took `menu.js?v=25` and so `gate.js?v=43`.
- **Personal data:** a request is a named member of staff writing about their work: read by admins only on the server, never put
  in this repository (the prompt says so twice). The form asks for no student details and says so.
- **Test:** `node tests/requests-test.js` runs the real `gate.js` and `menu.js` in Chromium, signed in as a made-up person, with
  the server answered at the network: the floating button (bottom right, not on the form itself, the page in its link), the errors remembered (never the token), required answers, a draft surviving
  a reload, what is sent (lists, "Other", ticks, role, page, errors in or out), *Your requests*, the inbox (filters, search,
  the prompt's rules and answers, several at once, saving a status), a teacher refused, 390px, no console errors.

## Readiness module: "is this required for me?" pop-up — added 5 November 2026

Brandon: as soon as a teacher opens the AI Literacy: Teacher Readiness module, a pop-up says whether the training is
required of them, so the staff who are not in the cohort do not spend an hour on it (5 teachers were still to finish).

- `PD Modules/readiness-notice.js?v=1`, loaded at the end of `ai-curriculum-readiness-module.html`. Self-contained: it
  does **not** touch `gate.js`, so there is no `?v=N` cascade. Same check as the newsletter's *Do you have to do the
  training?* card: the signed-in address, lower-cased and hashed, against the cohort's truncated SHA-256 hashes.
- Four answers: **Required** (in the cohort, not finished: "Start the training"), **Already complete** (in the cohort and
  `get_completions` has the module: "nothing more to do"), **Not required** (everyone else: "Back to the AI Literacy Hub" or
  "Look through it anyway"), **Couldn't check** (no address, or no `crypto.subtle`). If the completions list is slow (2.5 s)
  it says Required, which is still true.
- Shown once per tab session (`sessionStorage`, so a reload mid-module does not bring it back), closes with Escape, keeps
  Tab inside, English and Arabic (both in the markup, CSS shows the one that matches `body.lang-ar`; the page's dictionary
  translator never sees it). Nothing is stored or sent. It decides what a card says; it is **not a permission gate**: the
  module stays open to everyone.
- **The cohort now lives in three places**: `ai-literacy-cohort.js` (the truth since 9 Nov 2026, loaded by the admin
  dashboard, as `AI_LITERACY_COHORT`, and by Hub Analytics), and the hashes in
  `Media Hub/sep18.html` and `readiness-notice.js`. `node tests/readiness-notice-test.js` fails when they differ, and
  drives the real module page in Chromium (if Playwright is installed). Change the cohort, regenerate both lists (the
  recipe is in each file's comment), and bump `readiness-notice.js?v=` in the module page.

## Roster tab — added 4 November 2026

A fourth tab on `admin-dashboard.html` (**Roster**, `#panel-roster`, script `admin-roster.js?v=1`): the staff list
(`roster` tab: add, edit name and groups, remove, groups for several people at once, CSV upload with a preview, CSV
download and template), the admins (`admins` tab; school accounts only, not yourself, never the last), and **Mark a
module complete** for someone on the roster who cannot sign in (a personal Gmail account cannot: sign-in needs the
school's Google domain). That writes a `completed` event, version `admin`, `marked by <admin>` in its user agent.

- Backend: the Supabase `learning-hub` function only (AI-Lessons' `supabase/functions/learning-hub/core.mjs`, seven
  admin-only actions, and a migration a person applies: `learning-hub/README.md` there). The Hub went live on it on
  4 Nov 2026, so the Apps Script project is just the bridge and has no copy of these actions. Until that function is
  deployed and the migration applied, the tab shows "server_error".
- `gate.js` gained `aisaAuth.adminRoster(action, payload)` (a whitelist) and `admin_roster_list` as an idempotent read:
  that is the cascade to **`?v=37`** (36 was the switch, #122).
- The tab loads the first time it is shown, so it never queues behind the dashboard's own request. Names go on the page
  with `textContent` only and are kept nowhere; the CSV download prefixes cells that start `= + - @`.
- A CSV's blank name or groups cell keeps what the person has, so groups cannot be cleared by upload: edit the person.

## Roster tab: check against the school's staff list — added 5 November 2026

Brandon was given HR's current staff list (an .xlsx: Employee Number, Employee Name, Email; 229 school addresses) and asked
for anyone not on the Hub to be invited, and anyone on the Hub who is not on the list to be removed, **without deleting what
they did**, and for any admin to be able to do it, so it never depends on one person. A card at the top of the Roster tab
(`admin-roster.js?v=2`, `gate.js?v=38`):

- **Input:** the HR file as it arrives (`.xlsx` is read in the browser: `fromXlsx` unzips with `DecompressionStream`, no
  library), a CSV, or pasted columns. `mapColumns` knows "Employee Name".
- **Check** (`admin_staff_check`, read-only): who to invite (on the list, not on the staff list, never signed in), who is
  added to the staff list, who was removed before and is on the list again (restored), and who is **flagged** (on the Hub,
  not on the list). Admins and non-school addresses are never flagged; a list under 20 addresses is refused.
- **Apply** (`admin_staff_sync`): one button, after a confirm that says what will happen. Each flagged person has a
  tick-box (all ticked); the server only removes people the check flags. Invitations are emails queued for the bridge, so
  "Send the invitation email" is greyed out while the bridge cannot send; the rest still works.
- **Removal is soft:** the person goes into `learning_hub.removed`, comes off the staff list and their sign-ins end. Nothing
  else is deleted. They are left out of the tracker, audiences and newsletter; signing in again, or **Restore** in the
  *Removed from the staff list* card, brings them back.
- **Same person (5 Nov 2026, `admin-roster.js?v=3`):** HR's address can differ from the Hub's for the same person (a middle
  name added: Jacolien du Ployy / Jacolien Francis du Ployy). Matching is by address, so each flagged row has a *Same person
  as* dropdown of the newcomers, pre-filled when the names fit; choosing one moves the old address's records to the new
  address (`merge: [{from, to}]` in `admin_staff_sync`) instead of removing and inviting. Never guess silently: the admin
  confirms in the review.
- **Designation, department, division and a fuller merge (5 Nov 2026, `admin-roster.js?v=4`):** HR's file's *Designation* and
  *Department* columns are read (`mapColumns`) and kept on the staff list (shown, editable, and a Division filter on the
  Roster tab). The admin tracker (`admin-dashboard.html`) gets **Division / Department / Designation** selects (hidden until
  anyone on the list has a department): `inGroup()` narrows the table, the summary cards, the per-module bars, "Remind
  outstanding" and the CSV together; *Elementary* is Early Years + Primary. Divisions come from the server
  (`_divisionOf`): Early Years / Primary / Secondary, else the department itself. Groups (tags) are deliberately left alone.
  *Same person as* now lists **everyone on HR's list** (pre-chosen when a name fits, typos allowed), and merging into an
  address that already has records **combines** them instead of refusing.
- Backend: AI-Lessons' `learning-hub/README.md` (*Checking the staff list*) and migration `20261105120000_learning_hub_staff_check.sql`
  (a person applies it before deploying). Until then the card shows "server_error" or "unknown_action"; the rest of the tab works.

## Hub Analytics — added 3 November 2026

Brandon asked for "an analytics button for anyone who is an admin", more
detailed and visual than a 13-page report he had made by hand from the
spreadsheet (*AISA Learning Hub Analytics, 3 Nov 2026*: KPI tiles, what is
working and what is in the way, newsletter readership, Sustainability,
opened vs finished, weekly activity, busy hours, devices, pain points,
notices, goals), with filters by date and by teacher.

- **The page:** `admin-analytics.html` (markup and styles),
  `admin-analytics.js` (the model, the filters, every section) and
  `admin-analytics-charts.js` (a small SVG/HTML chart kit, no library).
  AISA purple and gold, DM Sans, like the report. Sections: overview
  tiles (sparkline, and a change on the period before when the dates
  are bounded) and insights, engagement, PD modules, a module spotlight
  (any module, default Sustainability), the newsletter, the bell, AI
  Literacy readiness, teacher goals, and a staff explorer (sort, search,
  CSV). Picking one person turns the page into their profile.
- **The filters** scope every section: dates (presets or custom), group
  (roster tags; hidden while the spreadsheet has no `roster` tab, which
  it did not on 3 Nov), people (a searchable picker; a name in the staff
  table or a "still to finish" list does the same), and "Leave out test
  accounts" (`bbaki@`, `hodai@`, on by default, as in the report).
  Nothing is fetched again when a filter changes. The page remembers the
  date range, group and spotlight on the device (`aisa_analytics_view_v1`),
  never the people.
- **The button:** an admin-only purple **Analytics** pill beside the amber
  Admin pill in `menu.js`'s top bar (shown the same way, `.show`, hidden
  on the page itself and on screens 480px wide or less, where the bar has
  no room for it), a drawer entry, the palette and `search-index.js`
  entries, and the Admin Actions card on the admin dashboard. The admin
  dashboard's headline cards now deep-link into it. That set off the
  cascade to `?v=34`.
- **`admin-charts.html` is a redirect** to it, mapping its old anchors
  (`#hours`, `#completion`, `#engagement` → `#modules`; `#activity` →
  `#engagement`). Its four charts are all in the new page, filterable
  (PD hours is the *PD hours* toggle on *Modules finished over time*).

**The data is one request:** `admin_dashboard` with
`parts=overview,dwell,module_responses,survey,notifications,usage`.
`notifications` (= `admin_notification_stats`) and `usage` are new parts,
sent only when asked for by name, so the admin dashboard's own request
is unchanged. `usage` (`adminUsage()` in `21_admin_dashboard.gs`) is
every page view, tagged click, module event and sign-in as compact rows,
plus the roster with tags. Dictionary-encoded (people, pages, referrer
hosts, labels) so it stays small: the 3 Nov spreadsheet (7,200 page
views) is well under a megabyte. **A referrer is sent as its host only**
(no path, no query), and a session's token is never read. Cached for
`CACHE_TTL.usage` (10 min); module events and sign-ins bump it, page
views and clicks wait for the TTL or Refresh, like dwell.

**Checked against the report on the live spreadsheet** (3 Nov, read in a
session and deleted after; nothing committed): every headline number the
report gives came out the same: 192 staff, 63% back on 5+ days, 5,903
page views, 14% on phones or tablets, 881 modules (4.6 each), 65% of
staff (124 of 192) finished Sustainability, 84 newsletter readers, the
Sep 18 issue at 57, 108 never/51 once, 11 staff with all 14 modules,
AI Literacy lowest at 62%, 24 of 92 reminded finished within a day, 498
alerts from 48 teachers, the peak week of 24 Aug at 151 staff, devices
117/52/23, and days active 9/22/40/78/43. Keep the definitions that made
that true (the page's footer states them): a "Hub user" has any page
view, sign-in or event; "active" is a page view or module event in the
dates; a "day active" is a day with a page view; a completion is a
person's first for that module; "opened" is a view of the module's page.

**Keep in step:** `MODULES` in `admin-analytics.js` (with `group` and
`hours`) alongside the dashboards' arrays; `KNOWN_ISSUES` for each new
Digital Lion issue (an unlisted `Media Hub/<mon><day>.html` is still found
and dated from its name); `TEST_ACCOUNTS` if the AI team changes. Pins:
`admin-analytics.js?v=1`, `admin-analytics-charts.js?v=1` in the page.

**Until the backend is redeployed** the request's `usage` and
`notifications` parts are simply absent: an amber banner says so, the
engagement and newsletter sections step aside, and the rest (modules,
spotlight, readiness, goals, staff) draws from what the backend already
sends. A backend from before `admin_dashboard` gets the separate
endpoints. `not_admin` is the only thing that shows "Admin access
required"; any other failure says what went wrong and offers *Try again*.

**Tests:** `tests/apps-script-sim.js` checks the usage part (only when
asked, emails lower-cased, never a token, referrer host only, devices,
times as instants whatever the cell, rows without a time or an address
left out, cached, a completion visible at once, a page view after the
TTL or Refresh, a teacher refused). The page's own browser checks are not
in the repo (they need Chromium and generated data): what they covered is
no sideways scroll at 390 px, every section drawn without a console
error, the filters, the person view, and the no-`usage` fallback.

**Personal data:** who viewed what is personal data like the free text.
The page is admin-only on the server (`admin_dashboard` checks the
`admins` tab); none of it goes in browser storage; the CSV starts with a
warning row.

## Apps Script backend — fifteen files since 13 October 2026

`auth/apps-script.gs`, one 3,339-line file, is now **`auth/apps-script/`**:
fifteen `.gs` files grouped by job, and a `README.md` that is the deploy
guide and the map of what is where. Apps Script loads every file of a
project into one shared scope, so nothing calls anything differently.
Done at Brandon's request: "it shouldn't just be one page".

**The first deploy after the split is a one-time switch.** From a terminal it
is one command, `node auth/apps-script/deploy.mjs` (see below). By hand it
is written out step by step in that README: replace `Code.gs` in the editor
with `00_settings.gs`, add the other fourteen, Run → `checkHubInstall`, then
a new version of the existing deployment. Until Brandon does it, the live
backend is whatever was last deployed from the old single file. That is
fine: the fifteen files behave exactly as that file's final version did,
bar the dwell-migration fix below. Point Brandon at the README rather than
re-explaining it, and never suggest "New deployment".

**Behaviour did not change, and that was proved, not assumed.** The code
moved verbatim: a script cut the old file into its 189 declarations and
placed each exactly once. The tidy-up after it (`_sheet()`, `_rowFrom()`,
the `ACTIONS` table, a shared mail loop) was checked with the simulator's
`--strict` comparison against the old file: every response byte for byte,
every cell, every email, the cache contents, and every sheet read and
write, across all scenarios. Tab names, column lists and cache keys are
untouched, so the new code reads and writes exactly the cells the old one
did, and even the live cache stays valid across the switch.

The one deliberate behaviour change is a bug fix: `migrateDwellToPerModule()`
compared timestamps as text and could write `"Sun Sep 20 2026 …"` into the
dwell tab. It now goes through `_tsMs`/`_isoOut` like every other reader.

**Rules for the files** (`node tests/apps-script-sim.js` fails on each):

- **No top-level code reads a name from another file.** The editor decides
  the load order, and a person pasting by hand decides the editor's order.
  Top level is literal constants and function declarations; `ACTIONS` in
  `02_router.gs` is allowed because its handlers only run on a request.
  The simulator loads each file alone, then all of them reversed and
  shuffled, and demands identical results.
- **No name declared twice across files.** Apps Script then refuses to load
  the project. This is also why the old `Code.gs` must be replaced, not
  kept beside the new files: the simulator checks that combination fails
  to load at all, rather than running half-old, half-new.
- **Every file ends with `function endOf_<file>_() {}`** (trailing
  underscore keeps it out of the Run menu) and has a line in `_hubFiles()`
  in `02_router.gs`. `checkHubInstall()` and `doGet()` use them to name a
  file that is missing or was cut short while pasting; opening the `/exec`
  URL shows `"files":"all 15 present"`. A new file needs both, plus a line
  in the tables in the README and at the top of `00_settings.gs`.
- **Rows by column name.** Write with `_rowFrom(HEADERS, {...})`, which
  throws on a misspelt column rather than writing a blank cell. Read with
  `_dataRows()` and `_colIndex()`. Never `row[5]`.
- **Who may call what is the `ACTIONS` table** in `02_router.gs`: `admin`,
  `newsletter` and `fresh` flags per action. A new endpoint is one line
  there; the simulator's permissions section checks a teacher is refused
  every admin-only action, so add new ones to `ADMIN_ONLY` in the test.
- **Editor-run functions all live in `90_editor_tools.gs`** —
  `checkHubInstall`, `authorizeMail`, `auditHubData`, `flushHubCache`,
  `warmHubCache`, `migrateDwellToPerModule` — so opening that one file
  gives a clean Run menu.

`auth/gate.js` used to say `auth/apps-script.gs` in two comments. Fixed
on 3 November 2026, riding the Hub Analytics cascade (`?v=34`).

### Deploying from a terminal: `node auth/apps-script/deploy.mjs`

Added the same day, when Brandon asked for a terminal command instead of
pasting fifteen files. It drives clasp (Google's Apps Script CLI) at a
pinned version through npx, so nothing is installed globally. It is the
recommended route in the README, with the editor route kept as the fallback,
for example if the school's Workspace admin ever blocks clasp's sign-in.
What it must never stop doing, all held by `node tests/deploy-sim.js`:

- **Never create a deployment.** It runs `update-deployment` on the ID taken
  from `API_URL` in `auth/gate.js`, which makes a new version and keeps the
  URL. `create-deployment`/`deploy` would mint a new URL: the `http_404`
  whole-Hub outage described below.
- **Refuse a project that does not own that deployment.** That is how a
  wrong Script ID is caught before anything is uploaded.
- **Upload the live project's own `appsscript.json`, unchanged.** It holds
  the web app's `executeAs`/`access`. A guessed manifest could quietly turn
  "Anyone" into something the Hub cannot call.
- **Run `tests/apps-script-sim.js` first; back up first; verify after.** The
  backup in `~/aisa-hub-backend-backups/` is a complete clasp project that
  can be pushed back. After the push it downloads the project again and
  compares it file by file before deploying anything.
- **`--rollback N`** points the deployment back at version N. HEAD (what the
  editor shows) keeps the new files, and the next deploy moves forward again.

clasp's `push` uploads every file in one `projects.updateContent` call,
which replaces the project. So the old `Code.gs` vanishes in the same
instant the new files land, which is why there is no half-pasted state on
this route. One quirk: it only uploads when some local file is new or
changed, so it cannot remove a stray file on its own; the script says so
and stops.

The Script ID is remembered per computer in `auth/apps-script/.deploy.json`
(gitignored). Bumping `CLASP_VERSION` means re-reading the new clasp's
`--help`: version 3 renamed half its commands. `tests/fake-clasp.js` imitates
3.4.1 and will not notice a rename. Each command form was checked against
the real 3.4.1 binary, signed out, to make sure it parses.

## Apps Script — pending redeploy

The backend in `auth/apps-script/` (see above) has uncommitted-on-Google
changes from recent commits that need to be pasted into the Apps Script
project and redeployed (Deploy → Manage deployments → New version). The
URL in `gate.js` stays the same. Until the redeploy happens, the new
endpoints fail silently and the dependent UIs stay empty:

- **Abu Dhabi timezone:** `nowIsoLocal()` writes `+04:00` instead of
  UTC `Z` for all new rows. Existing rows untouched.
- **Per-module dwell tracking** (per-chapter version collapsed for sheet
  size): `dwell` sheet now stores one row per (email × module) with
  total_seconds, chapters_seen, avg_secs_per_chapter. After redeploying
  the new code, run `migrateDwellToPerModule()` **once** from the Apps
  Script editor (Run → migrateDwellToPerModule). It snapshots the
  existing per-chapter rows into a `dwell_legacy_backup_<timestamp>`
  sheet, then rewrites `dwell` with the new headers. Until you run it,
  the admin engagement section shows a yellow "needs migration" banner
  and refuses writes so no data ever lands in the wrong shape.

- **Performance-review round-trip workflow** — two new sheets, four new
  endpoints. Backend creates them lazily on first access; one piece of
  manual setup is needed:
  1. After redeploy, open the spreadsheet and find the new
     `line_managers` tab (or create it if it didn't auto-spawn). Headers:
     `email | name | division`. Add the line managers staff can pick
     from the "Send to line manager" dropdown on each eval form.
     **Intentionally separate from the `admins` tab** — a TA's line
     manager isn't usually SLT.
  2. The `form_submissions` tab will auto-fill as staff submit forms.
     No setup required.
  3. Endpoints added: `get_line_managers`, `submit_form`,
     `get_form_submission`, `complete_form`, `list_my_submissions`.
     Notifications fire automatically via the existing `notifications`
     sheet when forms move between stages.

- **Reminder emails from the training tracker** — the admin dashboard's
  "Remind outstanding" button can now send a real, AISA-branded email as
  well as the in-app bell. This rides on the existing `post_notification`
  action (no new endpoint, no new sheet): it accepts optional
  `send_email`, `email_link` and `email_link_label`, and replies with an
  `email: { sent, failed, skipped }` summary. `MailApp.sendEmail` is used,
  so the send-mail scope has to be granted once by running
  `authorizeMail()` from the editor as the account that owns the script
  — clicking the button in the Hub will never prompt for it. One
  personalised message per recipient (first name pulled from
  the `sessions` and `roster` tabs), `replyTo` set to the admin who sent
  it, and sends stop short of both the daily mail quota and the 6-minute
  execution cap, reporting anything unsent as `skipped`.
  Unlike the items above this one does **not** fail silently: until the
  redeploy, the tracker posts the bell notification and then warns the
  admin in red that no emails went out.

- **Newsletter mail-out** — two new endpoints, `newsletter_status` and
  `send_newsletter`. No new sheet: recipients are the `roster` tab plus
  everyone in `sessions`, filtered to `@aisa.sch.ae`.

  **Run `authorizeMail()` once from the Apps Script editor** (Run →
  authorizeMail), signed in as the account that owns the script. It
  mails that account and logs the remaining quota. This is not optional
  and it is easy to miss: **a web app never shows an authorisation
  prompt to the person clicking a button in the Hub**, so until the
  owner grants the send-mail scope from the editor, every `MailApp`
  call fails — including `getRemainingDailyQuota()`. The same grant
  covers the reminder emails and the goal-form copies.

  Note that `sendNewsletter` cannot usefully be run from the editor:
  it takes the signed-in user and the page's payload, so run
  `authorizeMail()` instead. It returns `not_callable_from_editor`
  rather than throwing, to say so.

  **Who can send is `NEWSLETTER_SENDERS` in `auth/apps-script/00_settings.gs`**
  — currently `bbaki@` and `hodai@`. Deliberately **not** the `admins`
  tab: every SLT admin can post a bell notification, but mailing the
  whole school is a bigger button. Edit that array to change it. The
  send bar on the newsletter page hides itself for everyone else, but
  that is cosmetic — `send_newsletter` re-checks server-side, which is
  the check that matters, because the sign-in gate is client-side and
  this repo is public.

  Guard rails: a real send needs `confirm: '1'`, `test_only: '1'` mails
  only the sender, and the loop stops short of the daily mail quota and
  the 6-minute execution cap, reporting the remainder as `skipped` so
  the sender knows to run it again rather than assuming everyone got it.
  The email link is whatever `url` the page passes, and the page passes
  its own `location.origin + location.pathname` — **so no production
  host is hardcoded anywhere.** Keep it that way.

  Until the redeploy this does **not** fail silently: `gate.js` maps
  `unknown_action` through, and the bar reports "the Apps Script backend
  has not been redeployed yet" in red. It names the other failures too —
  missing mail permission, exhausted daily quota, hitting the 6-minute
  cap — and each says what to do next.

  **Never collapse a thrown quota read into a quota of zero.** Both
  mailers read the quota through `_mailQuota()`, which keeps "the script
  may not send mail" apart from "no sends left today", because the two
  need opposite advice and the first one shipped once disguised as the
  second: a test send to one person came back "0 sent, 1 skipped (quota
  or time limit)" when the real problem was that the scope had never
  been granted.

- **Module free-text capture** — three new endpoints
  (`save_module_response`, `get_module_response`,
  `admin_module_responses`) and one new sheet, `module_responses`,
  created lazily on first write. No manual setup needed. Backs the
  AI Literacy Teacher Readiness module, which is the first thing on the
  Hub to store a teacher's typed answers server-side.

  Unlike the other pending items this one does **not** fail silently:
  `gate.js` maps `unknown_action` to a visible red banner telling the
  teacher the backend hasn't been updated and to report it. That was
  deliberate — a silently-dropped delivery plan is worse than an error.

  **Privacy:** `module_responses` rows are personal data under UAE
  Federal Decree-Law No. 45 of 2021 — named staff writing about what
  they're unsure of. Reads are admin-gated; a teacher can only ever
  read back their own row. Don't widen that, and don't mirror this
  sheet anywhere public — **the GitHub repo is public**, and the
  sign-in gate is client-side only, so anything committed is
  world-readable regardless of what `gate.js` renders.

- **Surveys — the Secondary Teacher Personal Goal form.** Three new
  endpoints (`save_survey_response`, `get_survey_response`,
  `admin_survey_responses`) and one new sheet, `survey_responses`,
  created lazily on first write. No manual setup needed.

  The form is `Tools and Resources/secondary-teacher-goal.html`
  (+ `-goal.js`); the admin view is the *Personal goals · secondary
  2026–27* section on the admin dashboard, under the **Survey Data**
  tab (`admin-dashboard.html#goals`).

  Like the module capture above this one does **not** fail silently:
  until the redeploy the form shows the teacher a red banner saying the
  backend isn't switched on, and the admin section shows its own red
  banner instead of rendering empty.

  **Required entries are enforced twice** — in the page, and again in
  `SURVEY_SPECS` in `auth/apps-script/41_surveys.gs`. That double check is the entire
  reason this stopped being a Google Form, so if you add a question that
  must be answered, add its key to `required` there too. Otherwise it is
  only a suggestion. The ten focus-area names are pinned in
  `SURVEY_SPECS.choices.focus_area` and must stay character-for-character
  identical to `FOCUS_AREAS` in `secondary-teacher-goal.js`, or
  submissions start bouncing with `missing_required`.

  **Two pieces of optional setup**, both safe to skip:
  1. `SURVEYS_SPREADSHEET_ID` in `auth/apps-script/00_settings.gs` is empty,
     so survey rows land in the spreadsheet the script is bound to.
     Paste a spreadsheet ID there to move **only** the survey data into
     its own workbook — worth doing if secondary SLT should see the goal
     responses without being handed the whole analytics sheet. A bad ID
     silently falls back to the bound spreadsheet rather than throwing,
     so check the rows actually moved.
  2. Tag secondary staff `secondary` in the `roster` tab. The admin
     section's "still to submit" list is the roster minus whoever has
     submitted, narrowed by tag, and it auto-selects `secondary` when
     that tag exists. Without tags it falls back to the whole roster;
     staff not on the roster at all never appear as outstanding.

  The form is six steps. A seventh — a returning-teacher look-back page
  shown only to staff who were here last year — was removed on 16 Sept
  2026 as pointless: it asked nothing and only told people to go and
  re-read last year's appraisal. Nothing in the form is conditional any
  more; the `when` predicate that made a step optional went with it.
  **"Were you at AISA last year?" stays** even though it no longer
  branches to anything — it is still required, and it drives the "New to
  AISA" badge on the admin cards and a column in the CSV. Don't tidy it
  away as unused.

  One row per (email × survey), upserted — a teacher reopening the form
  edits their goal rather than filing a second one, and `revision`
  counts the edits while `submitted_at` stays at the first commitment.
  Submitting emails them a copy (`MailApp`, same authorisation scope as
  the reminder emails — approve it once).

  **Privacy:** `survey_responses` rows are personal data under UAE
  Federal Decree-Law No. 45 of 2021 — named staff writing about what
  they want to get better at, feeding an appraisal conversation. Same
  rule as `module_responses`: reads are admin-gated, a teacher can only
  ever read back their own row, and nothing from this sheet goes in the
  repo, which is public.

- **Session `last_used` is no longer written on every request.**
  `verifySessionToken()` runs before every action and used to
  `setValue()` the `last_used_iso` cell each time, so every read the Hub
  does carried a spreadsheet *write* in front of it. It now only writes
  when the stored value is older than `LAST_USED_WRITE_INTERVAL_MS`
  (5 minutes). `last_seen` on the admin tracker loses nothing but
  five minutes of precision. This is the one change here that actually
  makes the backend faster; until it is redeployed the admin dashboard
  stays slow, and the client-side work described below only stops it
  *lying* about why.

- **Hub Analytics (3 November 2026).** `admin_dashboard` answers two
  more parts when asked: `notifications` and `usage` (see *Hub
  Analytics* above). No new action, sheet or permission, and the admin
  dashboard's own request is unchanged. Until the redeploy the
  analytics page shows an amber banner and leaves out its page-view
  charts; it does not fail.

- **The bilingual newsletter email (29 October 2026).** `send_newsletter`
  now takes optional Arabic copy (`issue_ar`, `headline_ar`, `intro_ar`,
  `items_ar`, `link_label_ar`, `signoff_ar`), a `signoff` and a
  `logo_url`, and with them sends the AISA bilingual design instead of the
  English-only one. See *The email* under Issue No. 6 below. No new
  endpoint, sheet or permission. Until the redeploy the old backend
  ignores the Arabic and sends English only, and the issue's mail bar
  says so in red after the test send rather than failing silently.

- **Read cache + one-request admin dashboard (23 September 2026).** The
  backend now answers most reads from `CacheService` and has a new
  `admin_dashboard` endpoint — see *Data loading — audited 23 September
  2026* below. Redeploy the usual way (**Manage deployments → ✏️ →
  Version: New version**, never *New deployment*, which changes the URL).
  No new sheet, no data migration, and **no new permission**:
  `CacheService` needs no authorisation, so the redeploy asks for nothing.

  Until the redeploy it does **not** fail: `admin_dashboard` answers
  `unknown_action`, and the dashboard and charts fall back to the
  separate endpoints they always used — same data, same speed as before.
  The browser-side half (analytics no longer blocking the page, the admin
  check and the bell no longer asked on every page view, the saved copy
  that draws the dashboard instantly) works from the moment it is pushed.

  Two optional extras, both safe to skip:
  1. **Keep it warm.** Triggers (clock icon) → Add Trigger → function
     `warmHubCache` → Time-driven → Minutes timer → **Every 5 minutes**.
     Then the first admin load of the day is as quick as the second. It
     reads only, and does nothing outside 06:00–20:00 Abu Dhabi.
  2. **After editing the spreadsheet by hand**, either press **Refresh**
     on the dashboard, or run `flushHubCache()` from the editor to make the
     whole Hub re-read everything at once (it also re-checks every
     session, so a session row you deleted stops working immediately).
     Otherwise a hand edit shows up when its cache entry expires — see
     the TTL table below.

## Admin dashboard — "takes forever, then says I'm not an admin"

Reported and fixed 18 September 2026. The message was a lie: the boot
code did

```js
auth.adminOverview().then(render).catch(function () { showState('state-denied'); });
```

so **every** failure — a timeout, a 500, an Apps Script quota trip, a
network blink, an HTML error page that `r.json()` choked on — rendered
*Admin access required*. Only the backend's own `not_admin` actually
means that. There is now a separate `state-error` panel that names what
went wrong and offers a retry, and `state-denied` is reserved for a real
`not_admin`. **Don't collapse those two states back together.**

The slowness behind it had three parts:

1. **Six requests fired at once on page load** — `record_pageview`
   (gate.js), `whoami` (menu.js's `isAdmin()`), then `admin_overview`,
   `admin_dwell`, `admin_module_responses` and `admin_survey_responses`.
   Apps Script gives one script very little parallelism, so they queued
   on Google's side where the browser could neither see nor time them
   out.
2. **Every one of them wrote to the spreadsheet before doing any work**,
   via `verifySessionToken()` — see the redeploy note above.
3. **`fetch()` had no timeout**, so a request the backend never answered
   left the page spinning indefinitely.

`apiCall()` in `gate.js` now wraps all of that:

- **A concurrency limit** (`MAX_INFLIGHT`, currently 2) queues calls in
  the browser instead. Above 1 on purpose — `record_pageview` and
  `whoami` are quick and shouldn't sit behind a 30-second
  `admin_overview`.
- **A 60-second timeout** via `AbortController`, surfaced as
  `request_timeout`. Generous deliberately: a full-sheet admin read is
  genuinely slow and a tight timeout would make things worse.
- **Non-JSON responses** are read as text and reported as `bad_response`
  or `http_<status>` instead of a bare `SyntaxError`, because an
  over-quota or crashed Apps Script answers with an HTML page.
- **One retry** on the failures a second attempt can fix.
  `busy_try_again` is always retried (the backend never took the lock, so
  it wrote nothing); the unknown-outcome failures are retried **only for
  the read-only actions in `IDEMPOTENT_ACTIONS`**. Keep that list
  read-only — `post_notification` sends real email, and a retry there
  would send it twice.

**Run `node tests/gate-smoke.js` after touching `gate.js`.** No
dependencies, no runner, exits non-zero on failure. It loads the real
file in a stubbed browser as a returning signed-in visitor and checks
that a request actually reaches `fetch`. `node --check` would not have
caught the outage below — that file was valid syntax throughout. Only
running it did.

**The transport block has to stay above `var existing = readSession()`
in `gate.js`.** It shipped below it on 18 Sept 2026 and took the whole
Hub's backend down for every signed-in visitor: a returning visitor
takes the early return a few lines after that call, so every `var`
declared further down the file is hoisted but never assigned.
`MAX_INFLIGHT`, `queued` and `IDEMPOTENT_ACTIONS` were all `undefined`
by the time `wireAutoTracking()` fired the first request, and every API
call on every page died with *Cannot read properties of undefined
(reading 'push')*. The admin dashboard then reported that as the backend
refusing to answer, which is what made it look like a server problem.
Function declarations hoist and were fine; only the values were not.
There is a comment to this effect above the block — keep new transport
state there, not beside whatever uses it.

`state-error` now separates a page crash from a backend failure: a
backend error is a `lower_snake_case` code, anything else is this page
throwing, and it says so rather than blaming Apps Script.

### `http_404` means the deployment is gone, not that the backend is busy

Reported again 22 September 2026, this time as a hard failure rather than
slowness. `http_404` had no entry in the message map, so it fell through
to *“The backend refused the request. Trying again may help.”* — which is
wrong twice over: nothing refused anything, and retrying is the one thing
that cannot work.

**Tell these two apart.** `unknown_action` is a live script answering in
JSON: the deployed *version* is old. An `http_*` code is the deployment
answering *before any of our code ran*, so the version is not the
question. A 404 on the `/exec` URL means `API_URL` in `gate.js` no longer
names a live deployment at all.

The usual cause is a redeploy made as **Deploy → New deployment**, which
mints a fresh `/exec` URL, instead of **Manage deployments → ✏️ → Version:
New version**, which keeps it. That is why the redeploy note at the top of
this file says the URL stays the same — it is an instruction, not an
observation. Fix it by restoring that deployment or by pasting the new URL
into `gate.js` (which is a `gate.js` change, so it triggers the `?v=N`
cascade across every page).

**A 404 is a whole-Hub outage, and everywhere except this dashboard it is
silent.** Every other caller — `record_pageview`, `get_completions`, the
teacher dashboard, the AI Literacy status strip — handles a failure with a
bare `console.warn`. While the URL is dead, staff can finish a module and
have the completion dropped with nothing on screen to say so. The admin
dashboard is the only page that admits anything is wrong, which is why
this looked like an admin-only problem for as long as it did.

The dashboard's two free-text sections (`#responses`, `#goals`) no longer
fetch at all: since 23 September 2026 they take their part of the page's
one `admin_dashboard` answer through `window.aisaAdminData.on(fn)`, first
load and every Refresh (see *Data loading* below). `window.aisaAdminGate`
now resolves `'bundle'`, `'legacy'` or `false`, and the sections fetch
for themselves only on `'legacy'` — a backend that hasn't been redeployed.
**This is not the lazy-loading that the three-tabs note forbids** — the
data still arrives on page load, whichever tab is open.

## Data loading — audited 23 September 2026

Reported as: the admin dashboard "sometimes loads quickly and other times
loads extremely slowly or not at all". The Apps Script was up to date.
**The cause was the whole Hub, not the dashboard.**

- **Every request re-read the entire `sessions` tab** just to learn who was
  asking (`verifySessionToken`). That tab grows by a row per sign-in per
  device and is never pruned, so everything got slower as the year went on.
- **Every page view cost 3–4 executions per member of staff**:
  `record_pageview`, `whoami` (the menu's admin check, asked on every page
  even when already known), `get_notifications` (notifications + the
  whole `notification_reads` tab + roster) and, on module and hub pages,
  `get_completions` (the whole `events` tab). pd.html and menu.js each
  asked `whoami`, so twice.
- **All of them run as the script owner**, so they share one execution
  quota and one spreadsheet with the admin dashboard, and Apps Script
  queues them where the browser can't see. The dashboard's own five or six
  full-sheet reads waited behind everybody else's — quick when school was
  quiet, slow or timing out when it was busy (a PD session in the gym is
  the worst case). That is the variability.

### The backend: a read cache that only ever holds copies

`auth/apps-script/04_cache.gs` is the read cache. `CacheService.getScriptCache()`
is shared by every execution and answers in milliseconds. The rules, which
`tests/apps-script-sim.js` enforces:

1. **Copies only.** Nothing goes in that isn't already in a sheet; every
   read falls back to the sheet on a miss or any cache error; every entry
   expires (6 h at most). Losing the cache costs speed, never data. **No
   write path changed what it writes or where.**
2. **Every new sheet read goes through `_cachedRead(key, ttl, compute)`**,
   keyed by `_dataKey(name, [domains])`.
3. **Every write bumps its domain with `_bump(domain)` — after the sheet
   write, never before.** Readers key their entries by generation, so the
   Hub's own writes show on the very next read, and a reader that raced
   the write can only file its result under the old generation.
4. **Row hints are hints.** Remembered row numbers (session, dwell,
   module-response and survey rows) are always read back and checked —
   right token, right email and module — before anything is written there.
   Rows move: `sign_out` deletes one, and people sort sheets by hand.
5. **Hand edits** are invisible to generations. They show when the TTL
   runs out, on the dashboard's **Refresh** (`fresh: '1'`, honoured only on
   admin reads, after the admin check), or after `flushHubCache()`.

| Cached | Invalidated by | TTL |
|---|---|---|
| a session, per token | `sign_out`; `flushHubCache()` | 1 h |
| `admins` tab | hand edits only → TTL | 10 min |
| `roster` tab | hand edits only → TTL | 15 min |
| who has signed in + last seen | new session / sign-out | 10 min |
| completions index (`events`) | `record_event` | 1 h |
| dwell rows | TTL only (written every 30 s) | 10 min |
| `module_responses` | `save_module_response` | 1 h |
| `survey_responses` | `save_survey_response` | 1 h |
| notifications | post / delete / system notifications | 1 h |
| one person's read receipts | that person marking read | 30 min |

`last_seen` on the tracker can therefore lag by up to ~15 minutes (it
already lagged 5, and the tracker shows a date). `generated_at` on the
overview is the *as-of* time of the oldest part that can drift, so the
dashboard's "Updated 10:32" is honest.

**Personal data:** module and survey responses sit in the script's own
cache for at most an hour — private to this script, inside the same Google
account as the spreadsheet — and only admin requests read them. They are
**never** put in browser storage.

`admin_dashboard` returns `overview`, `dwell`, `module_responses` and
`survey` in one execution (`parts=` narrows it; charts ask for two). Each
part fails on its own as `{ ok:false, error }`. The survey's `outstanding`
is the whole roster minus submitters **with each person's tags**, so the
cohort dropdown filters in the page — it used to cost a second request on
every load just to switch to `secondary`.

A thrown exception is now `{ error: 'server_error', message }`. It used to
be the exception text itself, which the dashboard (rightly) reads as its
own crash because it isn't `lower_snake_case`.

Measured in the simulator: the same scenario does 62 sheet reads instead
of 184, and a warm dashboard load reads **no sheet at all**.

### The browser: `gate.js`

- **Two lanes.** `record_pageview`, `record_click`, `record_dwell` and
  `whoami` are background and get one of the two slots at most, so
  whatever the page is waiting on never queues behind analytics.
- **Shared reads.** Identical read-only calls in flight share one request.
  Re-auth retries call `sendApiCall`, not `apiCall` — going back through
  `apiCall` would find the call in `inflightReads` and wait on itself.
- **Fewer questions.** The admin flag is re-checked every 30 minutes, not
  every page view; the bell's list is reused for 90 seconds per tab and
  cleared by anything that changes it.
- **The dashboard's saved copy.** `aisa_admin_snapshot_v1` holds the last
  good overview + dwell (never free text), for 7 days, cleared on sign-out.
  The dashboard and charts draw it instantly, say it is a saved copy, then
  replace it with the live read. If the live read fails, the data stays
  and an amber line says why and offers *Try again* — the error page is
  only for when there is nothing to show.

**Two latent bugs of the 18 September kind were in `gate.js` all along:**
`COMPLETIONS_CACHE_KEY` and `pendingReAuthResolvers` were declared below
`var existing = readSession()`. For every returning visitor the completions
cache has lived at `localStorage["undefined"]` (now `aisa_completions_v2`;
the stray key is removed on load), and a session the server revoked threw
*Cannot read properties of undefined (reading 'push')* instead of showing
the sign-in screen. Both declarations now sit with the transport state.
**All state in `gate.js` goes above that line.**

### Tests

```
node tests/apps-script-sim.js                                # after touching auth/apps-script/
node tests/apps-script-sim.js --baseline <old> --strict      # a change meant to alter nothing
node tests/apps-script-sim.js --baseline <old>               # lenient: a backend from before the cache
node tests/gate-smoke.js                                     # after touching gate.js
node tests/deploy-sim.js                                     # after touching auth/apps-script/deploy.mjs
```

The simulator runs the real backend files against a fake spreadsheet,
cache and MailApp, each request in a fresh copy of the script (Apps Script
keeps no globals between requests; a test that did would hide the bugs
worth finding). Four scenarios — main, edge cases (every validation error,
every refusal, every way mail fails), an empty spreadsheet, and the editor
tools — run with the cache working and with it throwing on every call, and
must give identical responses and an identical final spreadsheet. It also
checks the file rules above, the permissions, and the dwell migration.

`<old>` is a file or a folder. For the folder at the last commit:
`mkdir /tmp/old && git archive HEAD auth/apps-script | tar -x -C /tmp/old`,
then `--baseline /tmp/old/auth/apps-script`. For the backend before the
split, `git show 2419114:auth/apps-script.gs > /tmp/old.gs`. `--strict`
forgives nothing (responses byte for byte, cells, emails, cache contents,
sheet reads and writes); it caught each of four planted one-character
changes. Without a baseline, both test files still break loudly when a
planted bug — a missing `_bump`, an unchecked row hint — is put in.

## First-login popups — removed 17 September 2026

`auth/onboarding.js` is gone. It was two full-screen overlays shown on
every page load until you cleared them: a four-slide "welcome tour"
about the Hub, and a **blocking** gate demanding the AI & Innovation
Survey be self-attested before the rest of the site would open. Both
were annoying and the survey gate in particular held the whole Hub
hostage to a Google Form. Removed at Brandon's request.

What went with it: the file itself, its entry in the helper-script list
in `gate.js` (`loadOnboarding()` is now `loadAuxScripts()`), and the
*Onboarding* card pair on `dashboard.html` — with nothing left to write
those events, they could only ever have read "Outstanding" in amber
with no way to clear them.

**Deliberately left in place:** the `survey` and `tutorial` columns in
`EXTRA` on `admin-dashboard.html`. Those are the historical record of
who attested before the removal, and nothing new will ever land in
them. They are outside `MODULES`, so they never counted toward the
headline numbers and dropping them later changes nothing but the
tracker's column count.

The `aisa_onboarding_v1` localStorage key is orphaned on staff devices.
Harmless — nothing reads it.

Note the cache-busting convention: `gate.js` is included as
`auth/gate.js?v=N` by **51 pages**, so **changing `gate.js` means bumping
`N` on every one of them** or returning visitors keep running the
cached copy. That change took it to `?v=19`; the September 18
newsletter took it to `?v=20`, the newsletter mail-out to `?v=21`, and
the request-transport rework to `?v=22`, the fix for the outage it
caused to `?v=23`, the AI Literacy Hub to `?v=24`, and the data-loading
audit (23 September 2026) to `?v=25`, and the Sustainability release
(7 October 2026) to `?v=26`, the PD Day page (19 October 2026) to
`?v=27`, its per-session search entries (the same day) to `?v=28`,
the Data to Action session's entry to `?v=29`, and the station-guide
download with MagicSchool and Chalkie leaving Tools & Resources
(20 October 2026) to `?v=30`, and the Flint Master Guide (29 October
2026) to `?v=31`, which also made it 50 pages. Issue No. 6 of the
Digital Lion made it 51, and its bilingual email (29 October 2026) took
it to `?v=32`, and the search-result overflow fix (30 October 2026) to
`?v=33`, and the Hub Analytics page and its top-bar button (3 November
2026) to `?v=34`. That added `admin-analytics.html` and turned
`admin-charts.html` into a redirect with no `gate.js`, so it is still
51 pages. The admin top-bar fit, the same day, took it to `?v=35`, and the switch
to the new server on Supabase to `?v=36`. The admin notes (9 November 2026) took it to `?v=41`, and Request or report, merged after it, to `?v=42` (both branches had taken 41).

**Use each number once.** On 3 November 2026 the Supabase switch
(still an open pull request) and Hub Analytics had both taken `?v=34`.
Two branches that make the same `33` → `34` edit merge without a
conflict, so a different `gate.js` would sit behind a URL that
browsers had already cached. The top-bar fit took 35 for that reason.
Before bumping, check open pull requests and recent branches for the
next free number. When a merge conflicts on the pin, resolve it to a
number that has never been on `main`, not to either side's.

The same trap sits one level down. `gate.js` pulls its helpers with
their own pins — `certificate.js?v=7`, `search-index.js?v=18`,
`menu.js?v=23`, `dwell.js?v=2` — so **editing one of those helpers
means bumping its pin inside `gate.js`, which is itself a change to
`gate.js`, which means bumping `?v=N` on all 51 pages again.** Adding a
page to the menu or the search index is enough to trigger the whole
cascade. Skip it and returning staff keep the cached helper and never
see the new entry.

The count is easy to get wrong by hand. From the repo root:

```
grep -rl 'gate\.js?v=' --include='*.html' . | wc -l
grep -rn 'gate\.js?v=' --include='*.html' . | grep -o 'v=[0-9]*' | sort -u
```

The second command should print exactly one version. Two means a page
was missed.

## Search results — text ran under the type chip, fixed 30 October 2026

In the Ctrl+K overlay a long description ran on under the result's type
chip and was cut off by the card edge, with its last letters showing
beyond the chip, and the title and description shared one line. The CSS
already had `min-width:0` on `.body` and `overflow:hidden` +
`text-overflow:ellipsis` on `.tt`/`.dd`; none of it ever applied,
because `.tt` and `.dd` are `<span>`s. Only `.body` is blockified (it is
the flex item), so its children stayed **inline, where `overflow` and
`text-overflow` do nothing** while `white-space:nowrap` still applies.
`.tt` is now `display:block` (one line, ellipsis) and `.dd` a two-line
clamp, the same pattern as the bell's `.nb`. Checked at 1280 px and
390 px, left-to-right and right-to-left.

Same commit: five `search-index.js` entries had a literal `&amp;`, which
`menu.js` escapes, so the overlay printed "&amp;". **Write a plain `&` in
`search-index.js`**; `menu.js` is its only reader and escapes every field.

## Top bar — too wide for admins, fixed 3 November 2026

The `menu.js` bar did not fit its row for admins at two ranges of
width. Staff fit at both.

- **Phones, 381 to 413px**, and 360px and below. The Admin pill was
  one button too many: 405px of content at 390px, 361px at 360px, with
  the logo half off the right edge (the left edge in Arabic). This was
  so before Hub Analytics.
- **641 to about 840px**, iPad portrait included. Above 640px the pills
  carry their labels, and *My Dashboard*, *Admin* and *Analytics*
  together needed 836px at 768px. Before Hub Analytics added its pill,
  this range was 641 to about 730px.

What changed, for admins only:

- **At 480px and below, the logo goes.** The Home button next to it
  goes to the same page, so nothing is lost.
- **Below 1024px, the three pills are icons**, as everyone's are at
  640px and below. The cut is 1024 rather than 840, because just over
  840px the labels fit only by squeezing the search pill to a 29px
  stub.

Both rules are keyed to `.aisa-tb-is-admin` on the bar.
`revealAdminIfAllowed()` adds that class beside the pills' `.show`, so
staff keep the logo and the labels, and their bar is unchanged to the
pixel. The admin bar now fits at every width from 1100px down to 320px,
in English and in Arabic.

**A new top-bar button needs room found for it, at every width.**
Measure in Chromium: `document.querySelector('.aisa-topbar-inner')`
must have `scrollWidth <= clientWidth`, for an admin and for staff, in
both languages, across the whole range rather than at a few phone
widths. The 641px range was missed at first by checking only phones.
Stub the session and `aisa_is_admin_v1` in localStorage. The purple
Analytics pill hides itself at 480px and below. There is no room for a
third admin pill on a phone.

Still open, from before this fix: **staff overflow at 320px** by about
6px, and the logo touches the edge. iPhone SE with Display Zoom is
320px wide.

## Logo — sharpened 26 September 2026

`AISA_logo.png` was a 224 px navy seal on an opaque white square: soft on
high-DPI screens, and a white box in every dark footer. It is now a 256 px
navy seal on transparent, generated from the originals Brandon supplied,
which live in `assets/brand/` with a README saying which file goes where.
Same filename, so the top bar, drawer, certificates, forms and PD cards
picked it up with no markup change and **no `?v=` cascade**.

The 20 dark footers (`h-8 w-8 opacity-90`) now point at
`assets/brand/aisa-seal-white.png`. **A white logo must never have
`AISA_logo` in its filename** — `certificate.js` takes the first
`img[src*="AISA_logo"]` on the page, and white on the cream certificate is
invisible.

## Reading timestamps out of the sheets

**Never compare a timestamp cell as a string.** Put it through `_tsMs()`
and compare numbers; return it through `_isoOut()`. Two separate things
make raw cells untrustworthy:

1. Google Sheets decides for itself whether an ISO string we wrote is
   text or a date. Date-formatted cells come back as **Date objects**,
   and `String(date)` is `"Mon Mar 02 2026 ..."` — so `a > b` between two
   of them sorts by the English **weekday name** (Fri, Mon, Sat, Sun,
   Thu, Tue, Wed). "Latest wins" then picks essentially at random.
2. Rows written before the Abu Dhabi timezone change end in `Z`, newer
   ones in `+04:00`. Those do not sort lexicographically either:
   `2026-06-18T02:00:00+04:00` sorts after `2026-06-17T23:00:00Z` but is
   an hour earlier.

This bit `getCompletionsFor()` and `adminOverview()` (both the
"latest completion per person x module" pick and `last_seen`), so the
tracker could show a stale completion date and a wrong last-seen. Fixed
16 Sept 2026. `migrateDwellToPerModule()` had the same bug and kept it
until 13 Oct 2026; the simulator now feeds it a `Z` row, a `+04:00` row
and a date-typed cell. `_isDate()` uses `Object.prototype.toString`, not
`instanceof` — `instanceof Date` is false for a Date from another realm.

The same class of bug hits the client: sort by `Date.parse(...)`, never
`localeCompare` on a timestamp.

`getCompletionsFor()` also matched emails with a case-sensitive `!==`
while `adminOverview()` lowercased them, so a teacher's own dashboard
and the admin tracker could disagree about the same completion. Both
lowercase now.

## Diagnosing "the dashboard doesn't match the spreadsheet"

Run **`auditHubData()`** from the Apps Script editor (open
`90_editor_tools`, then Run → auditHubData). Reads only, changes nothing,
prints a report. It covers the three things that cause a silent mismatch:

1. **Header drift.** Every reader in the backend addresses columns
   **by position**, using the `*_HEADERS` constants as the map. Insert,
   delete or reorder a column by hand in the spreadsheet and every read
   after it silently returns the wrong field — no error, just wrong
   numbers. The audit compares each sheet's real header row against its
   constant and names the offending columns.
2. **Timestamp cell types** — how many cells per sheet are text vs
   date-typed, and how many end `Z` vs `+04:00`.
3. **Recomputed totals** — staff tracked, and completions per
   `module_id` straight from the events sheet, to read side by side with
   the tracker. Also flags duplicate roster emails.

A `module_id` in that list which the dashboard's `MODULES` array does
not name is **invisible** on the tracker; anything `MODULES` names that
is missing from the list reads 0% forever. `sustainability` used to be
knowingly in the first category; it was released on 7 October 2026 and
is now in all three `MODULES` arrays (`admin-dashboard.html`,
`dashboard.html`, and `admin-analytics.js` since Hub Analytics replaced
`admin-charts.html`).

Remember that **adding a module to `MODULES` moves the headline
numbers**: "fully complete" needs every listed module, "required done"
needs every `required: true` one, and the avg-modules denominator and PD
hours both change. Releasing AI Literacy as required on 16 Sept 2026 did
exactly that, which looks like a regression and is not one.

## Admin dashboard — redesigned 9 November 2026

Brandon's plan (an overhaul in three phases, all done in one pull request): a slim header ("Data as of 9 Nov, 12:02 ·
Refresh" and a **Tools ▾** menu), then five plain tabs, each with its own address. The page is `admin-dashboard.html`
(markup, styles, and still `MODULES`, `EXTRA` and `AI_LITERACY_COHORT`), `admin-dashboard.js?v=3` (everything but the
People tab) and `admin-roster.js?v=5` (the People tab). No Tailwind any more: the page has its own style sheet on the
brand (DM Sans, purple `#21076C`, gold `#D8B664`, tokens on `:root`), like Hub Analytics.

- **Overview** (`#overview`, the landing tab): *Needs attention* (each item with its one button: Remind on a required
  module under 90%, "n required modules under 60%", people on the staff list who never signed in → People › Sync with HR,
  goals outstanding → the goal reminder, skimmers → Engagement), the required-training headline (% of staff with every
  required module, then the five bars) and the recommended modules as one small neutral list. A *Showing* picker narrows
  the tab to a division. The tab's badge is the number of items.
- **Training** (`#training`): *By person* (staff × required modules, ✓ / ✗ / – for not assigned; "All modules" is an
  option) and *By training* (one module, with the date). Defaults to required modules, **not completed**. 25 to a page,
  sticky header, a tick-box per row and select-all (every page) → *Remind selected*; Division, Department and Designation
  are under *More filters*. Export CSV exports the view, every page.
- **Engagement** (`#engagement`): a row per module (people, median time, median per chapter, **its own skim threshold**,
  % skimmed), then *By person*, flagged only by default. The default threshold is a third of the module's median seconds
  per chapter, between 10 and 120 (30 with fewer than 5 people); an admin can change one, remembered on that device only
  (`aisa_admin_skim_v1`).
- **Surveys & forms** (`#surveys/goals`, `/innovation`, `/readiness`): a list on the left. Personal goals (focus chart at
  the top, each goal one line that opens), the AI & Innovation Survey (a completion, module id `survey`; "see who hasn't"
  opens the tracker) and AI Literacy readiness, **archived** (deadline 21 Sept 2026: the numbers, the answers behind a click;
  "Started" counts the 62 in the cohort only, as the bar does).
- **People** (`#people/staff`, `/admins`, `/sync`, `/removed`; was Roster): rows of about 48px, actions in a ⋯ menu, a
  bulk bar when rows are ticked, 50 to a page. "Mark a module complete" is a fold under the staff list (the ⋯ menu opens it).

**Old addresses still work**: `#goals`, `#responses`, and the old tab names `#pd`, `#survey`, `#actions` and `#roster`
(and the last tab remembered on the device, `aisa_admin_tab`). Any element's id in the address opens its tab, so a new
section needs no wiring. The four Admin Actions cards are the Tools menu: adding a destination is a link there plus an
entry in `search-index.js` with `adminOnly: true`.

**Rules the design keeps:** green, amber and red mean a status and nothing else (bars: green 90%+, amber 60–89%, red
under 60%, `statusOf()`); line icons (an SVG sprite at the top of the page), no emoji; section titles 18px with a count;
numbers right-aligned; `scrollbar-gutter: stable` so the page does not jump; on a phone the stat cards go two to a row
and every table becomes a card list (`.ad-table.cards` and `td[data-label]`).

**Still one request** (`admin_dashboard`, shared through `window.aisaAdminData`), and every panel stays in the DOM, so
switching tabs costs nothing; no section may measure layout during setup (a hidden panel has no size). The People tab
loads its own data the first time it is shown, as before.

**Test:** `node tests/admin-dashboard-test.js` serves the repository, stands in for `gate.js` with made-up staff
(@school.example) and checks the tabs and addresses, the overview's items and colours, the tracker (defaults, pages,
select-all → remind, both views), the thresholds, the surveys list, the People sub-tabs and ⋯ menu, no sideways scroll at
390px, and no console errors. `SHOTS=<folder>` saves a picture of each tab. It skips without Playwright.

## Division groups and teams — added 9 November 2026

The admin dashboard's Division filter (Overview's *Showing* and the tracker's *More filters*) listed 19 raw divisions:
`_divisionOf` gives Early Years / Primary / Secondary, else the HR department, so one group of people was split across
HR's spellings. It now lists three headings (`fillDivisionSelect()` and `inDivision()` in `admin-dashboard.js`):

- **Teaching staff:** all, KG & Primary, Secondary. A teacher is a designation with "teacher" and not "assistant", or
  Primary Learning Support (`isTeacher`); Teacher Assistants, counsellors, librarians and coordinators are not. The phase is
  the division, else how the designation starts (`phaseOf`), which puts Learning Support teachers in the right one.
- **Groups:** the **SLT** (designation contains "principal", plus `SLT_EMAILS`: atorris@ and aturabi@, decided by Brandon),
  Elementary (Early Years + Primary), and `DIVISION_GROUPS`: Administration & finance, Maintenance, cleaning & transport,
  Hallway & bus monitors. **Edit the groups in `DIVISION_GROUPS`**, one place. The SLT are left out of every other group and
  division (not the teaching options), so Leadership shows the rest.
- **Divisions:** every division no group takes, so a new one in HR's data still appears. Names match trimmed and
  case-insensitively; option values for groups start `__`; empty options are left out; a count is the filter's own predicate.

**Team or grade level** (a second select under *More filters*, the tracker only): KG1–Grade 5, the elementary specialists and
Arabic team, the MS and HS departments, VAPA, PE, Secondary Arabic, Student Services, Library, Curriculum and the permanent
subs, an "all homeroom teams" / "all MS" / "all HS" option, and *Team leaders* (GLLs, HODs, the Head of Inclusion). The data is
**`admin-teams.js`** (`?v=1` in the page), from the 2026–27 faculty list Brandon gave on 9 Nov 2026: **names, teams and leads
only**, no rooms, extensions or courses, because this repo is public. A member's email is given only where it was already in
the repo (the AI Literacy cohort, and staff named elsewhere); the rest are matched by name in the browser (`matchTeams()`:
surname or a near spelling, plus the first name, its first letters or a shortened form; a surname alone only when it is
distinctive, unique and the initial agrees). Names that match no one are listed under the filter: add an email for them in
`admin-teams.js`. **The People tab uses the same two filters** (`rs-div`, `rs-team`, `admin-roster.js?v=6`), through
`window.aisaStaffGroups` in `admin-dashboard.js`, counted on the staff list, plus "No division" for people HR's list has not
reached; it redraws when the dashboard's data arrives (`aisa:staff-groups`).

**Two filters, not four (9 Nov 2026, `admin-dashboard.js?v=4`, `admin-teams.js?v=2`).** Division, Team, Department and
Designation overlapped (a division is made from the department; the support groups were the same in two lists), so *More
filters* is now:

- **Staff group** (`tracker-division`, and the Overview's *Showing*, `inDivision()`): Teaching staff (all / KG & Primary /
  Secondary); **Leadership**: All leadership (SLT + LLT), SLT, LLT, Team leaders (GLLs, HODs, from `admin-teams.js`);
  Everyone in a phase (Early Years & Primary, Secondary: by division or department); Support staff (`DIVISION_GROUPS`, by
  division or department); Other (any division no group takes). **SLT** is `isSLT` (designation "principal", plus
  `SLT_EMAILS`); **LLT** is everyone else in HR's *Leadership* division, plus `LLT_EMAILS` (aturabi@ is on both, decided by
  Brandon). Leadership is left out of the phase, support and other groups; the teaching options go by job title.
- **Grade or team** (`tracker-team`, `inTeam()`): the faculty list's teams by area, **each also taking in HR's department
  for it** (a homeroom team its grade, so "Primary - Grade 3" is Grade 3 with its teacher assistants; any other team the
  departments in its `depts`), then any HR grade or subject department no team takes, marked "(HR department)".

Department and Designation are gone as filters; the CSV still has both columns, and both are edited on People › Staff list.

## AI Literacy cohort shared with Hub Analytics — 9 November 2026

Hub Analytics measured AI Literacy: Teacher Readiness against every Hub user ("36% complete, 147 still to finish") while it is
required of the 62 in the cohort only, all of whom had finished. The cohort moved out of `admin-dashboard.html` into
**`ai-literacy-cohort.js`** (`window.AISA_AI_LITERACY_COHORT`, `?v=1`), loaded by both pages, so there is one list.
`admin-analytics.js?v=3` gives the module its `cohort`: the tile, the headline, the spotlight (its donut, "still to finish",
with cohort teachers never seen on the Hub listed as "never opened the Hub"), the "in the way" item and the opened-vs-finished
rate count those 62 only, and "finished every module" means every module that applies to the person. With a person or group
filter on, only the cohort members it picks count. `tests/readiness-notice-test.js` reads the cohort from the new file and
checks both pages load it; the regeneration recipes in `readiness-notice.js` and `sep18.html` read it too.

## Admin notes, and roles edited in the app — added 9 November 2026

**Notes** (`admin-notes.js?v=1`): a *Notes* button on Hub Analytics (beside Save as PDF, with the number of open notes) opens a
side panel. An admin writes a note about the page or one of its sections (the mount's `data-topics`); every admin reads every
note; the writer edits or deletes their own; anyone marks one done or open again. **"Check notes"**: a Claude session reads the
open notes from the database with the Supabase connector, acts on them, and marks each done with a short reply that shows under
the note (the procedure is in AISA-AI-web/AI-Lessons' CLAUDE.md, *"Check notes"*). Notes can name staff: **never copy one into
this repository** (it is public), a PR or a commit message. Server: AI-Lessons' `learning-hub` function (`admin_notes_list`,
`admin_note_save`, `admin_note_status`, `admin_note_delete`; migration `20261109150000_learning_hub_admin_notes.sql`); until it is
deployed the panel says so. The four actions joined `gate.js`'s admin allow-list (`ROSTER_ACTIONS`; the list read is
idempotent): the cascade to **`?v=41`**. To put notes on another admin page: a button with `data-admin-notes-open`, a
`<div hidden data-admin-notes="<page>" data-topics="A|B">` (the page must be in `NOTE_PAGES` on the server: `analytics`,
`dashboard`), and the script. `tests/admin-notes-test.js` checks the panel in Chromium.

**Roles in groups** (`admin-dashboard.js?v=6`, `admin-roster.js?v=7`): a person's staff-list groups can carry `team:<id>` (a team
in `admin-teams.js`), `gll`, `hod`, `slt` and `llt`. **Once anyone has one, the groups are the truth** for SLT, LLT, team leaders
and teams (`ROLES_FROM_TAGS`; HR's grade departments still add to the homeroom teams), and any admin changes them on People ›
Staff list › ⋯ › Edit (a Team picker and GLL / HOD / SLT / LLT boxes; the free-text groups box no longer shows role groups, and
role groups show as gold chips). Until then the code's rules decide (`isSLTRule`, `isLLTRule`, the faculty list by name), and
the role controls are locked, because one edited person would otherwise switch everyone else's roles off. **People › Sync with
HR › Teams and roles › "Move roles to the staff list"** writes those rules' answer as groups in one `admin_roster_import`
(their other groups kept), listing who could not be moved (not on the staff list, or not found). The dashboard loads the
staff list's groups after its own request (`admin_roster_list`) and again whenever the People tab saves (`aisa:roster`). A CSV
upload with a groups column keeps each person's role groups unless the file names roles. After the move, `admin-teams.js`
only names the teams (labels, areas, `depts`); its member lists are no longer read.

## Anti-Bullying Policy: Teacher Awareness — PREVIEW, built 7 October 2026

`PD Modules/anti-bullying-module.html`, module id `anti-bullying`. Built
from two documents **Joel Hunter** supplied: the AISA Anti-Bullying
Policy (revised May 2026) and a one-page training outline. Joel asked for
it, and the module thanks him in section 1, in the footer, and in the
launch email. Keep those credits.

**It is not released. Only three people can see it:** `bbaki@`,
`jhunter@` and `aturabi@aisa.sch.ae`. That allowlist lives in **two
places, and they must match**:

- `PREVIEW_EMAILS` in the page's script. Anyone else gets a "Coming soon"
  overlay, and the chapters are hidden too, not just covered: `dwell.js`
  counts time on whichever chapter is visible, overlay or not.
- `data-preview-for` on the card in `pd.html`. This is a new per-person
  version of `data-admin-only`, handled in `runSync()`. The card stays
  `display:none` and out of the pill counts for everyone else.

Both checks run in the browser only, and the repo is public. They hide
the module; they do not protect it.

On purpose, it is **in no `MODULES` array, `menu.js` or
`search-index.js`** yet. Adding it to `MODULES` now would show every
member of staff as behind on required training they cannot open.
Leaving it out of menu and search also means **no `?v=` cascade** for
this commit.

**Structure:** nine topic sections, one per outline row. Each has a
scenario, the key points, a "📘 In the policy" line naming the policy
heading, and a one-question quick check. Then a scored ten-question
**Final check (8/10 to pass)**, then the "What I do next" job aid (it
prints on its own) and the policy acknowledgement. Certificate: 1.25 h,
the outline's 75 minutes.

**The 80% pass mark is built in the page, not in `training.js`.** A
`.aisa-quiz` accepts retries until you get it right, so it cannot carry a
pass mark. The final check is ordinary radio buttons, scored by the page.
On a pass, the page clicks a hidden one-option `.aisa-quiz`
(`#quiz-final-gate`). That opens Next, and `training.js` saves the pass,
so a reload does not demand a re-sit. In `QUESTIONS`, **option 0 is
always the right answer**; the page shuffles them on screen.

**The policy PDF is not in the repo, and must not be.** Every page of it
is marked *Confidential*. The module paraphrases it. `POLICY_URL` at the
top of the page script is empty. Set it to a Drive copy shared with
`@aisa.sch.ae` only, with any `ouid=` stripped, and every "In the policy"
line becomes a link.

**Cross-file facts.** The cyberbullying section points to
`safeguarding-module.html` rather than copying the Safeguarding Leads'
names, so there is no third copy to drift. The 24-hour escalation
(ADEK CPU + MoI-CPC, Wadeema's Law) is quoted from the policy.

**The launch email** is the same mail bar as Sustainability's. It shows
for `NEWSLETTER_SENDERS` only, so Joel and aturabi@ never see it. **"Email
all staff" is locked while `PREVIEW_ONLY` is true**, because a launch
email would send the whole school to "Coming soon". "Send me a test"
works now. The copy is `COPY` in the page's last script.

### Releasing it

1. In the page, set `PREVIEW_ONLY = false`, and move `SENT_LOCK_AFTER`
   to about three weeks after release. It is a placeholder,
   30 November 2026.
2. In `pd.html`, remove `data-preview-for` and `style="display:none;"`
   from the card, and drop its amber *Preview* pill.
3. Add it to `MODULES` in `admin-dashboard.html` and `dashboard.html`:
   `required: true`, `hours: 1.25`; and in `admin-analytics.js`, with
   `group: 'whole'` and its page file (`admin-analytics.js?v=N` in
   `admin-analytics.html` then needs bumping). No `cohort`
   means it applies to all staff. This **moves the headline numbers**,
   as Sustainability did.
4. Add it to `menu.js` and `search-index.js`. That bumps their pins in
   `gate.js`, which means bumping `gate.js?v=N` on every page (the
   cascade).
5. Send yourself a test, then email all staff.

### Open questions, not yet answered

- **Audience.** The outline says *Teacher* Awareness, and the email
  currently says "required for every member of staff". The Hub cannot
  tell teachers from other staff without a cohort list. If it should be
  teachers only, it needs one (see AI Literacy's `cohort`), and the email
  copy must change too.
- **Joel's job title.** The credits name him but give no role.
- **The Anonymous Online Reporting Form** is named but not linked. No URL
  was supplied.
- **"Repeated annually."** A Hub completion is permanent. To re-run it
  next year, the module needs a new id (e.g. `anti-bullying-2027`) and a
  new `MODULES` entry. Otherwise last year's completion counts for ever.

## PD Day material — October 2026, added 19 October 2026

`PD Day/october-2026.html` holds the material from the PD days of 19–20
October 2026. Brandon asked for "a section of the hub" for it. Four
sessions so far, in page order:

| id | session | presenter | material |
|---|---|---|---|
| `ai-adventure` | Choose your own AI adventure | Brandon Baki | slides (.pptx + PDF), the PD Arcade, 7 station guides (online, and a .zip of PDFs) |
| `oracy` | Getting the Room to Think (Aloud!) | Amira El Turabi | slides (PDF only), Mon 19 Oct |
| `differentiation` | Small Changes, Big Reach: Proactive Differentiation | Amira El Turabi | slides (PDF only), Mon 19 + Tue 20 Oct |
| `data-to-action` | Data to Action (data literacy) | Quitney Price | slides (PDF only), tracker to copy, Mon 19 Oct |

**More sessions are coming.** Brandon said on 19 October 2026 that
several PDs will be placed here, so the page is built for many sessions:
one page per PD day, a **Sessions** index of cards under the hero, then
one `<section class="session">` per session, each ending with *↑ All
sessions*. A grey rule separates consecutive sessions.

**Adding a session:**

1. **Deck, if any.** Read it first, speaker notes too: once committed
   it is public (see *The deck is public now* below). Then run
   `python3 "PD Day/render-deck.py" deck.pptx "PD Day/assets/october-2026/<id>" --name <id>-slides`
   (a `.pdf` works too, e.g. a Google Slides export). It writes
   `slides/`, `thumbs/` and the downloads, and prints a `DECKS` entry
   whose captions and alt text come from the slides' own words. Read
   them, fix the order, and add the Arabic session name. It stops if
   the deck uses a font that isn't installed (see DM Sans below);
   `SOFFICE` names the LibreOffice command if `soffice` alone hangs, as
   it does in Claude's sandbox.
2. **`DECKS` in the page script** gets that entry, keyed by `<id>`.
3. **A section** after the last one, copied from the existing session:
   `id="<id>"`, the header, whatever links it needs, and
   `<div class="mt-4" data-sv="<id>"></div>` where the viewer goes. The
   script builds a viewer into every `[data-sv]`; each one runs on its
   own, so keys only move the one that has focus. An unknown key warns
   in the console and leaves the placeholder empty.
4. **A card** in `#sessions`, in the same order, with `href="#<id>"`.
5. **Analytics:** name every `data-track` in the section
   `pd-day:<id>:<thing>`, and the card `pd-day:index:<id>`.
6. **Search:** every session has a `search-index.js` entry, type
   `"PD Session"`, `url: "PD%20Day/october-2026.html#<id>"`, so staff
   can search "oracy" and land on it. A new one is a change to
   `search-index.js`, so it means the full `?v=` cascade; batch
   several sessions into one cascade when you can. The page's own
   entry and the `menu.js` palette line are generic now, so they only
   need the new title added to the page entry's description.

The page's tests are not in the repo (they need Chromium and a local
Tailwind build). What they checked is worth repeating after a change:
every card points at a session and every session has a card, two
viewers on one page don't interfere, no sideways scroll at 390 px, and
the Arabic view shows no English spans.

**It is linked from three places, and they move together:**

- The **home page**, as a gold banner beside the survey banner. The two
  share one row on `sm+` so the fit-to-screen grid keeps its height (the
  checks at 1024×880, 1280×900 and 1536×960 all still fit). Repoint it at
  the next PD day, or remove it once this stops being news. With it gone,
  the survey banner needs nothing back: the row's `sm:mr-20` is what
  reserves Leo's corner now.
- `menu.js`: the drawer (*PD Day · Oct 2026*) and the fallback palette.
- `search-index.js`: the page, one entry per session, and the arcade
  itself as an external entry.

Those last two set off the cascade to `gate.js?v=27`. Amira's
sessions (with the per-session search entries) took it to `?v=28`, and
Quitney's search entry to `?v=29`.

**The station guides as PDFs, added 20 October 2026.**
`assets/october-2026/ai-adventure/AISA-AI-PD-Station-Guides.zip` holds
every station guide on paper, in an `English` and an `Arabic` folder
(14 PDFs, 31 MB): the arcade repo's printouts, made there with
`node print/build.js zip`. When a guide changes, rebuild it there and
replace this file; nothing here needs editing unless the size changes,
which both links mention. It is offered in two places: the button under
*The seven stations* in the session, and a card in Tools & Resources
(*AI Teaching Assistants*, format *Guide*) with a search entry pointing
there. The same day Brandon took **MagicSchool** (not renewed after
20 October) and **Chalkie** off Tools & Resources and out of the search
index. The Chalkie PD module stays (pd.html, the menu, the dashboards),
"in case anyone decides to buy it for themselves". Those search changes
took the cascade to `?v=30`.

**The slides** are a viewer on the page (arrows, arrow keys, swipe,
thumbnails, *Present* for full screen), plus the original `.pptx` and a
PDF to download. The viewer is pinned `dir="ltr"`, because the slides are
English and run left to right in either language. The images are
rendered from the `.pptx`, so **edit the deck, then re-run
`render-deck.py`** into the same folder (it clears the old slides first,
so a shorter deck leaves none behind) and update that deck's entry in
`DECKS`. Two renders of the same deck differ by a pixel here and there,
so don't re-render just to "refresh".

**Install the decks' fonts first.** `render-deck.py` stops on a
missing one. So far:

- **DM Sans** (Brandon's deck): static Regular, Bold and Italic from
  Google Fonts. The variable font only gave LibreOffice the regular
  weight. Without it LibreOffice substitutes a wider font, and slide 3's
  title runs into its paragraph.
- **Material Icons** (Amira's decks): `font/MaterialIcons-Regular.ttf`
  from the `google/material-design-icons` repo. It is an icon font
  driven by ligatures, so without it every icon renders as its name:
  "psychology", "record_voice_over". Those names also leak into the
  script's draft alt text, so take them out by hand.
- **Montserrat** (Quitney's deck): static Regular, Bold and Italic from
  Google Fonts, the same way as DM Sans.

A 16:9 deck gets `is-169` on its viewer and fills the frame with
`object-fit: cover`; with `contain`, a white slide showed a sub-pixel
seam of the dark frame along its edge. Other shapes keep `contain` and
letterbox.

**Hidden slides are left out**, as LibreOffice does by default, which
matches what was presented. `render-deck.py` names them. Amira hid one
in each deck: oracy's "What does good oracy sound/look like?" (deck
slide 5) and differentiation's "Plan something you will actually teach"
(deck slide 10).

Two things in the deck are as Brandon supplied it and were left alone:
slide 5 is titled *Six stations* but lists seven, and the seventh card
runs off the bottom edge of the slide.

**The arcade is a separate repo, `AISA-AI-web/arcade`** (GitHub Pages at
`aisa-ai-web.github.io/arcade`): the *pD-Day 2026* game with Leo, and
`stations.html`, the plain list of guides. Both read `?lang=en|ar`, so
every arcade link on the page carries `data-lang-href` and the page
appends the Hub's current language, again on `aisa:lang-change`. Station
6 is the Data Anonymizer (another repo) and station 7 is this Hub's own
`ai-and-assessment.html`.

**The station list is a copy** of `stations.html` in that repo, English
and Arabic both. If a station is renamed, added or moved there, change it
here too.

**The exit ticket and the meeting log** are the Google Forms the QR codes
on slides 12 and 13 open (decoded from the deck). Neither URL carries an
`ouid`. If either is replaced, strip it again: this repo is public.

**The MagicSchool notice** (from slide 3) carries `data-show-until` and
hides itself once 20 October has passed. Nothing else on the page is
dated.

**The deck is public now**, speaker notes included, like everything in
this repo: the survey figures, the MagicSchool decision, Brandon's
address. None of it is personal data. Check that again before putting any
later session's deck here.

**Amira El Turabi's two workshops, added 19 October 2026.** Credited
on the cards and in each section as *Amira El Turabi · Curriculum,
Teaching & Learning*. The department comes from her decks' footer; no job
title was given. Things that are deliberate:

- **PDF only, no .pptx** (`render-deck.py --no-pptx`). The originals are
  12 MB and 20 MB, almost all animated GIFs. The oracy deck's speaker
  notes are facilitator notes, and the first one cites an inspection
  finding about oracy, which should not be published from a public repo.
  If an editable copy is wanted, link a Drive copy shared with
  `@aisa.sch.ae` only, as `POLICY_URL` does for anti-bullying.
- **The "Take it to your planning" boxes quote her slides word for
  word**: oracy's five questions, and differentiation's four prompts plus
  the line from its six-habits slide. If she revises a deck, re-check
  them.
- **Both use the same Professional Meeting Log form** as Brandon's
  session (her QR codes open `tinyurl.com/ycycht85`, which leads to the
  same form). The meeting names carry the day, so the card prints them
  exactly as on her slides. Differentiation ran on both days, so it
  lists two names.
- **Ahmed, Zayed and Sultan** on differentiation slide 7 are cartoon
  personas, not pupils. The classroom pictures on oracy slide 6 are
  illustrations. Both were checked before committing.
- **Differentiation's exit ticket** was a FlexiQuiz live quiz that only
  worked during the session, so the page doesn't link it.

**Quitney Price's *Data to Action*, added 19 October 2026.** The
meeting log calls it **Data Literacy (Monday Oct. 19)**, which is what
Brandon called it too, so the session is titled as the deck is and
labelled "Data literacy", and the meeting name is printed as on her
slide. No job title was given, so she is credited by name only.

- **The tracker is the main thing on it.** It is her Google Sheet, linked
  as `…/spreadsheets/d/<id>/copy`, which makes every teacher their own
  copy (Brandon asked for exactly that link). `/copy` needs the sheet to
  be viewable by whoever clicks, and it is shared "anyone with the
  link". So it works for staff, and because the link is in this public
  repo, for anyone. If she narrows the sharing to `@aisa.sch.ae`, staff
  can still copy it.
- **Its sample rows use made-up names** (*Friends* characters in the
  Class Tracker tab), checked before linking. The page tells teachers to
  clear them, and quotes her slide 8 guardrails: use student names only
  when needed and keep student information secure.
- **The slides went in a day later, on 20 October 2026,** from a .pptx
  Brandon attached: 20 slides, PDF only (`--no-pptx`). In Drive her deck
  (`AISA_Data_to_Action_PD`) is shared with Brandon and Amira alone, so
  the editable file stays out of the repo. The speaker notes are
  ordinary facilitator notes, and the PDF carries none of them. Until
  then the section had a "slides to follow" box, because this container
  can't fetch Google's slide images and the connector's export is base64
  too large to pass through. **For a private Google Slides deck, ask
  for a file** rather than trying the connector.
- **Two things in the deck are as she made it.** Slide 3's title sits
  hard against the top-left corner, and four slides carry Pear Deck's
  "Students, write your response!" bar. The PDF keeps her two links:
  slide 14 to the Common Core standard, and slide 16's title to the
  tracker's `/copy` link. Slide 7's class grid uses the same made-up
  *Friends* first names as the tracker.

**Arabic.** The station names and descriptions are the arcade's own
Arabic. The rest of the page's Arabic was written fresh for it and has
not been checked by an Arabic speaker yet. That includes Amira's name
(أميرة الترابي), Quitney's (كويتني برايس), and the Arabic titles of
their sessions.

## Sustainability at AISA — RELEASED to all staff, 7 October 2026

`PD Modules/sustainability-module.html` is live and **required of every
member of staff** (no `cohort`, so it applies to everybody). It was built
on 3 September 2026 behind an admin-only gate from the Sustainability
Team's outline; the gate, the "Admin preview" ribbon, the pd.html
`data-admin-only` flag and the `adminOnly` search entry are all gone.

It was **requested and resourced by Ms Nastassia van Jaarsveldt**, Chair
of the Sustainability Committee, and the module credits her twice — a
"With thanks" card in section 1 and the footer. Keep that credit.

Making it required **moved the headline numbers** on release day: every
member of staff dropped out of "required done" and "fully complete" until
they finish it, and the PD-hours denominator rose by 0.5 (`hours: 0.5`,
matching the certificate's `data-cert-hours`). That is expected, not a
regression. It is in `MODULES` in `admin-dashboard.html`, `dashboard.html`
and (now) `admin-analytics.js`, carries `data-required="true"` on pd.html, and
is listed in `menu.js` and `search-index.js` (pins `?v=17` / `?v=11`).

**The launch email** is a mail bar at the bottom of the module page,
the same component as the AI Literacy Hub's: hidden for everyone but
`NEWSLETTER_SENDERS`, rides `send_newsletter` (no backend change), links
to the module's own URL, and thanks Ms van Jaarsveldt by name. The copy
is `COPY` in the page's last script. It locks itself after
`SENT_LOCK_AFTER` (31 October 2026) so a stray click later cannot
re-announce a launch; to send a reminder, rewrite `COPY` first.

## AI & Assessment Design — Arabic added 18 October 2026

`PD Modules/ai-and-assessment.html` is now fully bilingual, done at
Brandon's request. It uses the same engine as the other Arabic modules
(`onboarding-i18n.js`), with every string in
**`ai-and-assessment-ar.js`**, which is the only file to edit for
wording. Like the readiness module's dictionary, it has two halves:
`AR_DICT` for whole text nodes, and `AR_BLOCKS` for sentences broken up
by `<strong>`/`<em>`/`<a>`. **Edit an English string and its key must
change too**, or that string silently stays English in Arabic (block
misses warn in the console by name). Bump `ai-and-assessment-ar.js?v=N`
in the page after any edit.

**The only language switch is the Hub menu bar's**, at Brandon's request
(18 October 2026): there is no button on the page itself. The engine
normally adds a floating one to any page without its own, so the page's
`<body>` carries `data-lang-toggle="menu"`, an opt-out added to
`onboarding-i18n.js` for this. The engine still follows the menu bar's
`aisa:lang-change` event and the shared `aisa-newsletter-lang` key, so
the menu button translates the page and a saved choice applies on load.

Things that are deliberate:

- **The APA and MLA example citations stay English** (`data-no-translate`).
  A translated citation would no longer be a correct APA or MLA
  reference. Product and researcher names stay in Latin script.
- **The page's own script still writes English** (quiz feedback, planner
  status, Next/Finish, the progress and module counters). The engine's
  observer translates it as it lands, so those strings are keys in
  `AR_DICT`. `Module n of m` and `n% Done` are patterns added to
  `onboarding-i18n.js`. They are inert on pages without that text, which
  is why only this page's engine pin moved (now `?v=5`, with the
  toggle opt-out above).
- **Textarea placeholders and the tab title are swapped by the page**,
  not the engine. The engine skips everything on a `<textarea>` and only
  walks `<body>`.
- **Planner `<option value>`s stay English**, so a draft saved in one
  language reloads in the other.
- Answer badges read أ/ب/ج. The shuffle finds them by `.quiz-letter`,
  not by their text.

The same commit fixed a phone-width bug that predated the Arabic: the
mobile grid was `1fr`, so the nowrap module-tab row made every module
about 1,080px wide and cut off its text. It is `minmax(0, 1fr)` now,
the same trap as the AI Growth Test guide's jump strip.

No change to `gate.js`, `menu.js` or `search-index.js`, so **no `?v=`
cascade**.

## AI Literacy Hub — added 20 September 2026

`AI Literacy Hub/ai-literacy-hub.html` is the front door for everything
AI Literacy. It is **linked from the home page card grid, in the cell
the paused Wired Wednesdays card used to hold** — that card is gone from
`index.html` and recoverable from git history if those sessions ever come
back. The Wired Wednesdays page and logo are untouched and still
delisted from the nav and search.

It is a **hub page, not a module**: no chapters, no quiz, no completion
event, no certificate, and it is in no `MODULES` array, so it moves no
compliance numbers. Everything on it links out.

What it carries, in order: a training-status strip, the three Start-here
cards (training / Scope & Sequence / assessment tracker), InstrucTwin,
the delivery model, the AI Growth Test, Level 1 AI Foundations,
responsible use and safeguarding, and who to ask.

**The assessment tracker is `TRACKER_URL`**, the one constant at the top
of the page's own script. Set, the third Start-here card is a live link,
loses its dashed border and flips its badge from *Link coming* to
*Open*, and an "opens in Google Sheets" note appears; emptied, it goes
back to saying the link is coming. Nothing else changes either way, and
that fallback is the honest state — never substitute a guessed URL.

It was wired on 20 September 2026 to the Google Sheet Brandon shared.
**The `ouid` parameter was stripped** — Google appends the owner's
account id to a share URL, and **this repo is public**, so anything in
that file is world-readable whatever the sign-in gate renders. Strip it
again if the link is ever replaced. For the same reason the page is not
what keeps the sheet private: anyone who views source has the link, so
the sheet's own Google sharing setting has to be restricted to
`@aisa.sch.ae` — that is the control that matters, and it lives in
Drive, not here.

**The status strip reads the teacher's own completion record** for
`ai-curriculum-readiness` through `getCompletionsCached()` then
`getCompletions()`, and settles on one of four states: complete (with
the date), nothing recorded, not available (backend unconfigured), or
could-not-check. A cached "complete" is never overwritten by a failed
refresh. There is also a 20-second fallback, because `aisaReady` polls
for a minute and then gives up *silently* — without it a visitor whose
session never materialises would watch "Checking…" for ever. Timestamps
go through `Date.parse`, never string comparison, for the reason in
*Reading timestamps out of the sheets*.

**Two facts on the page are copies and will drift if edited alone:**

- The **InstrucTwin caveat** (staff accounts not showing assigned
  grades, chasing it is the AI Lead's job) is the same statement as
  segment 4 of `ai-curriculum-readiness-module.html` and the training
  section of `Media Hub/sep18.html`. When grades become visible, all
  three change together. Note the wording now differs on purpose — see
  *The page names the role, not the person* below — so compare the
  substance, not the sentence.
- The **safeguarding contacts and the 24-hour timescale** come from
  `safeguarding-module.html` by way of the readiness module's segment 6.
  Three files now, not two.

**The InstrucTwin address is settled: `adek.instructwin.com`.** ADEK
confirmed on 21 September 2026 that this is where the curriculum is
released, so the page names it outright and the old hedge is gone. Until
then two were in circulation — the module used `schools.instructwin.com`
and ADEK's correspondence said `www.adek.instructwin.com` — and the page
offered both rather than presenting a guess as fact.

The **href keeps ADEK's own `www.` form** while the label drops it,
because that is what a teacher types. If `www.` ever turns out to matter,
the label is the thing to change, not the link.

`schools.instructwin.com` is gone from the module, from its Arabic
dictionary and from the hub, bar one line telling anyone who bookmarked
it to replace it — the 62 were pointed at it for several days.

**Changing that URL means changing four places, not one.** The module's
English, the matching **key** in `ai-curriculum-readiness-ar.js` (the key
*is* the English string — change one without the other and the console
warns and that paragraph silently stays English), the Arabic value, and
the hub. And **bump `ai-curriculum-readiness-ar.js?v=N` in the module**,
or returning staff keep the cached dictionary and the old address with
it. That pin went to `?v=2` here; it is per-page and separate from the
`gate.js` helper pins.

The AI Growth Test portal (`instructwin.com/aigt`) is a third, genuinely
separate sign-in and is listed as such — it did not change.

**The face-to-face session** is the first section on the page
(`#session`), added 21 September 2026 when the audience changed. It runs
**3:10–4:25 pm in the Secondary Gym**, and who has to attend is **all
secondary teaching staff, plus KG and Elementary homeroom teachers** —
wider than the original "anyone who received the email", and the block
says so in as many words, because staff who read the first email were
told something narrower. Teaching staff, note, not all secondary staff.

**The Secondary Gym and the Big Gym are the same room.** Issue No. 5 went
out naming the Big Gym and the reminder names the Secondary Gym, so both
pages now say "aka the Big Gym" once, rather than leaving
staff to work out whether there are two venues.

Date, time and venue are static text so they stay true in print and after
the day. Only the small pill beside the badge is computed, and it carries
`.no-print`, which `build-pdf.mjs` strips — otherwise every PDF would
freeze a "today" that stops being today.

`SESSION` and `COPY` at the top of the page's session script are the two
things to change when the session moves.

**The session's audience is deliberately wider than the module's, and
they are not the same list.** The readiness module is still required only
of the teachers on the ADEK Implementation Form — the 62 in
`AI_LITERACY_COHORT`. The face-to-face went school-wide across secondary
so the whole division could pick the curriculum up if timetabling or
staffing shifts later in the year; it is contingency, not a new teaching
assignment, and the page says as much so nobody reads attendance as
being added to the roster.

**So do not "fix" the mismatch by widening the cohort.** Changing
`AI_LITERACY_COHORT` moves the compliance tracker, the "required done"
and "fully complete" headline numbers, and the newsletter's
*Do you have to do the training?* card — it would start telling several
dozen secondary teachers they are behind on required training they were
never assigned. The hub's "Before you come" step is written to match:
finish the module if you are teaching AI Literacy, and if you are not it
is not required of you, though the session builds on it.

**The mail bar on this page sends the reminder** through the same
`send_newsletter` endpoint the newsletter uses, held to
`NEWSLETTER_SENDERS` server-side. Two things about it:

- **It mails everyone on the roster**, not just the people who have to
  attend — the Hub has no way to mail a subset. The subject and the
  first line therefore say who the session is for, and the confirm
  dialog says so too before anything goes out.
- **It locks itself once `SESSION.end` has passed** and says to update
  `SESSION` and `COPY` first. Without that, a click months later mails
  the whole school a reminder for a meeting that already happened —
  which is exactly the trap the newsletter note describes, made worse by
  the fact that this page is not obviously an "issue".

Everything the bar can fail with is named on screen with the fix: no
redeploy (`unknown_action`), no mail scope (`mail_not_authorized`, the
one that bites first), not a sender, no recipients, quota.

**The page names the role, not the person.** Every reference that was
*Brandon*, *me* or *I* reads **the AI Lead** (Arabic: *قائد الذكاء
الاصطناعي*), changed 21 September 2026 at Brandon's request so the page
survives a change of postholder. The contact card is the post — *The AI
Lead · Head of AI & Innovation, AISA* — with `bbaki@aisa.sch.ae` as the
route; **that mailbox is the one thing to change if the role changes
hands**, and nothing else on the page names anyone.

The two **Safeguarding Leads are still named** and must stay named: you
report a concern to a person, not to a job title.

`ai-curriculum-readiness-module.html` and `Media Hub/sep18.html` still
say *Brandon* and still speak in the first person — they were not part
of that request. That is a knowing divergence, not drift. If the same
treatment is wanted there, the module's segment 4 and the newsletter's
training section are where it lives.

**The PDFs.** `build-pdf.mjs` renders **three** documents, all into
`AI Literacy Hub/` beside the script:

| target | output | what it is |
|---|---|---|
| `hub` | `ai-literacy-hub-en.pdf`, `-ar.pdf` | the hub, both languages |
| `aigt` | `ai-growth-test-guide.pdf` | the AI Growth Test guide, every role |
| `module` | `ai-teacher-readiness-training.pdf` | the readiness training, all 8 segments |

```
NODE_PATH=$(npm root -g) node "AI Literacy Hub/build-pdf.mjs"
NODE_PATH=$(npm root -g) node "AI Literacy Hub/build-pdf.mjs" --only module --png
```

The last two were built for **ADEK evidence folders**, which is why they
are rendered *unfiltered and ungated*: a guide showing one role's steps,
or a module showing whichever segment you happen to be on, evidences
nothing. `aigt` drops the role filter so every step prints; `module`
loads with `?preview=1` and forces all eight chapters visible.

**Neither carries anybody's answers.** The build stubs `aisaAuth` so no
saved response is ever fetched, and `prepare()` additionally blanks every
textarea, text input and select before rendering. Keep both: the stub is
the guarantee, the blanking is the belt. An evidence PDF must show the
instrument, never a named teacher's writing — those rows are personal
data under UAE Federal Decree-Law No. 45 of 2021.

**Two print stylesheets fight back, and both had to be beaten:**

- The module's own `@media print` is built for the teacher's one-pager:
  `body > *:not(#onepager) { display: none !important }`. That hides the
  chapters' *ancestor*, so no rule on `[data-chapter]` can undo it — the
  override has to work at the same level, and must exclude `script`,
  `style` and `link` or forcing them to `block` prints their source.
- The guide's own print rules already hide its sidebar and buttons,
  which is wanted; only the role filter needed removing on top.

It **renders the real page** rather than carrying its own copy of the
words, which is the whole point: edit the page, re-run it, and the PDF
follows. Nothing in it needs editing when the content changes. It loads
`ai-literacy-hub.html` from disk, drops the other language's spans, the
status strip (personal and dynamic) and the jump strip, restyles what is
left for print, and appends an index of every link. `--png` also writes
a full-height layout proof, which is how you check it without a PDF
viewer — the container this was built in had none.

The print CSS hooks onto the **Tailwind class names in the markup**
(`[class*="rounded-2xl"]`) rather than on Tailwind itself, which is a
CDN script the build deliberately does not load. Those class names are
in the source file, so they hold whether or not the CDN answers. Rename
a utility on a card and the print styling of that card goes with it.

**`SITE_BASE` in that script is the only production host in the repo,
and it has to be.** Every link on the page is relative so the Hub works
wherever it is served from; a PDF in Google Drive has no origin, so its
links must be absolute. Same exception the newsletter note records for
an emailed issue. It defaults to the GitHub Pages URL and takes
`--base`. Re-run the build if the Hub ever moves.

Fonts come from Google Fonts on first run and are cached in
`.fontcache/` (gitignored) — that is what gives the Arabic PDF real
Cairo shaping instead of the boxes a system fallback produces. The
`--png` proofs are gitignored too; the PDFs are committed.

**Bilingual**, using the site-wide `.lang-en` / `.lang-ar` span pattern
and the global toggle in `menu.js` — there is no page-local toggle, only
the small inline script that applies the saved choice before `menu.js`
arrives, so Arabic readers get no flash of English. Every English string
has an Arabic sibling; if you add one, add both or the sentence vanishes
for half the staff. (Unlike the module, there is no `-ar.js` dictionary:
the translations are inline, because this page is links and short prose
rather than curriculum content.)

Two layout rules the page depends on, both scars from elsewhere in this
repo: `[hidden] { display: none !important; }` is declared because a
class beats the `hidden` attribute's UA `display:none` — the tracker
link is `inline-flex`, so without that rule it would show while still
marked hidden. And the status strip's "complete" tint is a declared
`.is-done` class rather than a Tailwind utility swapped in from script,
since a utility that appears nowhere in the served HTML is not something
to make the CDN's JIT responsible for.

Listed in `auth/menu.js` (drawer nav + fallback palette, which also
gained the Scope & Sequence) and `auth/search-index.js`. That is what
triggered the `?v=` cascade to `?v=24`.

## AI Literacy module — RELEASED to staff, 16 September 2026

`PD Modules/ai-curriculum-readiness-module.html` is live and visible to
every signed-in member of staff. The admin gate, the `data-admin-only`
card flag and the `adminOnly` search entry are all gone, and it is
listed in pd.html, dashboard.html, menu.js, admin-dashboard.html and
admin-analytics.js (it was admin-charts.html before Hub Analytics).

Bear in mind the repo is public with Pages enabled, so the HTML is
readable by anyone with the URL regardless of the sign-in gate. Don't
put anything in a module page that would be a problem to publish.

**Answers are required.** Twelve fields carry `data-required`, and
`training.js` now gates Next on them the same way it gates on
`.aisa-quiz` — the nav hint says how many are outstanding. The Finish
button re-checks and lists what is missing by label, for anyone who
resumed part-way. `?preview=1` lifts the gate for review.

Deliberately optional: **line 6** ("what you need from Brandon"),
because most teachers need nothing and a forced box fills the one
answer that should mean something with "n/a"; and the InstrucTwin
**blocked** checkbox, which reports a problem rather than answering a
question.

`data-required` is opt-in, so the modules that predate it are
unaffected.

**The cohort is per-module, and it cuts both ways.** A module carrying a
`cohort` only counts for people in it:

- Nobody outside the 62 is expected to complete AI Literacy, so it is
  skipped in their "required done" and "fully complete". Without that
  guard every other member of staff would read as permanently behind on
  required training the moment this module was marked required.
- Everyone inside the 62 is chased **even if they have never signed in**.
  Scope the tracker to AI Literacy and it shows all 62 rows, stubbing in
  anyone the Hub has never seen — that is precisely the person you need
  to find before a deadline, and a plain roster filter would hide them.
- The module bar reads "*n* of 62 assigned teachers", not "*n* of all
  staff", and the readiness section counts started/not-started against 62.

Other modules are untouched: no cohort means it applies to everybody.

**Reading what teachers wrote:** admin dashboard → *AI Literacy
readiness · what teachers wrote* (`#responses`). One card per teacher,
people who asked for something or are blocked on InstrucTwin sorted to
the top, filters, and a CSV export that doubles as the ADEK evidence
file. Backed by `admin_module_responses`; if the endpoint is missing the
section says so in red rather than rendering empty.

**Arabic:** the module is bilingual. `ai-curriculum-readiness-ar.js`
holds every translation and is the only file to edit for wording.
It has two halves — `AR_DICT` for whole text nodes, and `AR_BLOCKS` for
sentences broken up by inline `<strong>`/`<em>`/`<a>`, which are stamped
onto elements as `data-ar` and swapped whole so Arabic word order
survives. If an English string is edited and its AR_BLOCKS key stops
matching, the console warns by name — it does not silently stay English.

Videos follow the language: a slot's `data-src-ar` is used in Arabic and
falls back to `data-src` when there is no Arabic cut. Segments 1 and 3
have both cuts; segment 4 has neither.

**⚠ The ADEK framework terminology in the Arabic is not official.** Phase
names, strand names and the proficiency tiers are faithful translations,
not ADEK's published Arabic. ADEK issues this curriculum in Arabic too —
check these before releasing to Arabic-reading staff. The header of the
`-ar.js` file repeats this warning.

Two additions were made to the shared `onboarding-i18n.js` for this, both
opt-in and inert for the modules that predate them: `data-ar` block
translation, and a whitespace-normalised dictionary fallback so keys can
be written on one line.

**Reviewing the content:** add `?preview=1` to the module URL. Every
chapter unlocks and the knowledge-check answers and feedback are
revealed, so the whole module reads end to end without working through
it. Without the flag it behaves normally.

**Scope & Sequence reference.**
`PD Modules/ai-literacy-scope-and-sequence.html` is the full KG–Grade 12
curriculum map (Brandon's own build: 43 tables, progression map,
end-of-phase expectations, vertical strand progression). It is a
**standalone page, deliberately not inlined** into the module — it
carries its own design system (Atkinson Hyperlegible, a teal palette,
dark mode) and its CSS styles bare `body`, `table`, `p` and `a`, so
pasting it into the module would wreck the module's styling.

The module reaches it three ways: a floating button present on every
chapter, a callout beside the grade focus in segment 4, and a line in
segment 2. The button is anchored **under the Hub topbar**, not above
the chapter nav — that nav is sticky at `bottom:1rem`, so it slides
between its stuck and natural positions as you scroll and no fixed
bottom offset clears it at both ends. It flips to the left edge in
Arabic.

**Segment 2's time-allocation card carries both numbers.** ADEK's
entitlement (one period a week for KG–5, two for Grades 6–12) and, below
it, how AISA actually delivers that: Grades 6–12 get **one timetabled
period a week with the remainder asynchronous**, elementary is unchanged.
Added 18 Sept 2026, when the secondary model was decided — before that
the card showed ADEK's two periods alone, which would have told every
secondary teacher something their timetable contradicts. Keep both: the
entitlement is what ADEK audits against, the delivery is what teachers
plan around. Each paragraph is a separate `AR_BLOCKS` key, so editing
either English string means editing its key in
`ai-curriculum-readiness-ar.js` to match, or that paragraph silently
falls back to English in the Arabic view.

**Segment 4 does not depend on InstrucTwin.** A teacher picks their
grade and sees that grade's Conceptual / Technical / Creation / Ethics
focus — ADEK's own Scope and Sequence, held bilingually in the `GRADES`
object in the module script — then writes the six-line plan against it.
InstrucTwin comes after, framed as "when you have access", because
platform access has already proved unreliable and the plan is the part
that has to survive that. The grade is captured as `lesson.grade`; it
replaced a free-text band question in segment 2, so the admin dashboard
and the CSV read `lesson.grade`, not `architecture.band`.

**Gotcha worth remembering:** `training.js` inserts the Previous/Next
bar immediately before `#completion-banner`, so that banner has to live
*outside* every `[data-chapter]` section. Nested inside one, the nav
inherits `display:none` on every other chapter and the module cannot be
advanced at all. This module shipped with exactly that bug once.

Outstanding before it can be announced to staff:

1. ~~The escalation route~~ — written 15 Sept 2026. Segment 6 names both
   Safeguarding Leads (Alia Nejdawi / elementary, Savvas Largatzis /
   secondary) with their emails, the 24-hour reporting timescale, and a
   first-ten-minutes worked example built on ADEK's "Unexpected Response"
   scenario. **Wording and contacts are copied from
   `safeguarding-module.html` rather than written fresh** — if the DSLs
   or the timescale change, update both files together or they will
   drift.
2. ~~The Apps Script redeploy~~ — done 14 Sept 2026. If the readiness
   section in the admin dashboard ever shows its red "no endpoints"
   banner, the deployed version has been rolled back.
3. **Videos** — segments 1 and 3 are done, in English and Arabic. Only
   segment 4 (the InstrucTwin screencast) is still unrecorded, and it
   stays optional. Self-wiring: each slot names the file it
   expects under `PD Modules/assets/ai-literacy/`, probes for it, and
   keeps its "to follow" note until the file actually loads. Dropping a
   file in is the only step — no code change. `data-embed` on a slot
   renders an iframe instead, for anything hosted outside the repo.
   See that folder's README, which also covers why a screencast of
   InstrucTwin may not belong in a public repo. The written content
   stands alone, so shipping without videos is fine.
4. ~~Confirm the cohort~~ — done 18 Sept 2026. The 62 teachers named on
   AISA's ADEK Implementation Form are in `AI_LITERACY_COHORT` at the top
   of the `MODULES` block in `admin-dashboard.html`. **Edit that list to
   change the cohort**; matching is by lower-cased email, the names are
   only for display.

**Resolved 15 Sept 2026:** `safeguarding-module.html` had the wrong
elementary nurse — it listed Jothi Vinod, who is secondary. Corrected to
**Dinesh Muragan · Kaviya Sasikumar** for elementary; secondary stays
**Jothi Vinod · Kaviya Sasikumar**. Both teams previously shared one
Arabic dictionary key because the English strings were identical;
`safeguarding-ar.js` now has a separate key for each, so changing one
team's nurses again means adding its key there too or the Arabic view
silently falls back to English.

Content sourced verbatim from ADEK's Train-the-Trainer Day 1 deck and
Participant Worksheet Packet — the Ms Hana case in segment 3 is
Worksheet 3 unaltered, including its Grade 7 setting.

## Flint Master Guide — pilot, added 29 October 2026

`Tools and Resources/flint-guide.html` is Brandon's *Flint Master Guide*
for Flint (`app.flintk12.com`), the AI platform AISA started piloting in
October 2026. Brandon asked for it on the Hub "for teachers to access".
He supplied one self-contained HTML file (DM Sans, AISA purple and gold,
its own dark mode) with 19 screenshots inlined as base64. Those are now
18 files in `Tools and Resources/assets/flint/` (760 KB), because
`activities-page.jpg` appears twice. **The words are his and unchanged.**

It is reached from:

- a card, first in *AI Teaching Assistants* on `tools.html`. The card
  opens the guide, and its *Pilot · Open Flint* strip opens Flint;
- `search-index.js` (type *Guide*);
- the fallback palette in `menu.js`.

The last two set off the cascade to `?v=31`. Like the AI Growth Test
guide, it is **not a PD module**: it is in no `MODULES` array and has no
completion or certificate.

**What was changed to fit it into the Hub.** Re-apply all of this if
Brandon sends a new version:

- the `gate.js` include, and a back link to Tools & Resources in the
  cover;
- `--topbar` (menu.js's 60px bar) in the sticky index's `top` and in
  every `scroll-margin-top`;
- `dir="ltr"` on the cover, the shell and the footer, because it is
  English only and the menu's Arabic toggle sets `rtl` on `<html>`;
- its bare element rules (`a`, `p`, `h1`–`h4`, the focus ring), scoped
  to its own blocks with `:where()`, which keeps their specificity;
- `.open` (the *Open in Flint* pills) and `.tag`, scoped to `.tool`.
  **menu.js puts a bare `open` class on its search overlay, drawer and
  menu button**, and the guide's pill style turned the whole search
  overlay into a bordered ellipse. Before using a generic class name
  unscoped in a self-contained page, grep `classList.add(` in
  `auth/*.js`;
- the Claude-artifact meta tag, `viewport-fit=cover` and a `body::before`
  safe-area strip, all removed (the Hub's topbar owns the top edge);
- a short script that tags every link into Flint as
  `flint-guide:open:<what>` and every Copy button as
  `flint-guide:copy:<tool or template>-<prompt>`. The clicks sheet then
  shows which tools and prompts the pilot teachers actually use.

The screenshots were pulled out in order with a few lines of Python,
which decode each `data:image/jpeg;base64` URI and name it by what it
shows. Do the same for a new version, then diff its text against this
page.

**All 18 screenshots were checked before committing.** They show
demonstration content only: a Grade 7 photosynthesis activity and a
simulated preview student. The only name in any of them is Brandon's
own, from his Flint account: the Home greeting, the sidebar, *Brandon
Baki created*, and the preview session greeting him. His name is
already public throughout this repo. No student or other member of staff
appears. **Check any replacement screenshot the same way**, because the
repo is public.

The `?tool=<uuid>` links open Flint's own tool templates, which are the
same for every school. They carry no AISA or personal identifier.

What was tested (the scripts need Chromium and are not in the repo):

- no sideways scroll at 390 px;
- the section index sticks under the topbar;
- every anchor lands clear of the bars;
- the Arabic Hub setting leaves it LTR;
- Hub search finds it;
- the menu's search and drawer have the same computed styles here as on
  the AI Growth Test guide.

**The pilot is open to all teachers** (Brandon, 29 October 2026), so
the guide needs no line saying who it is for. Student rostering was
still in progress that day; since 10 November 2026 there is **no central
rostering**: teachers create their classes and add their students
themselves (see *Flint Class Setup guide* below).

## AI Growth Test guide — added 18 September 2026

`Tools and Resources/ai-growth-test-guide.html` is ADEK's *AI Growth Test
— AI Lead & Proctor User Guide* (v1.0, 12 Sept 2026) rebuilt as a
screen-first reference. Reached from the **Assessment & Test Prep**
category on `tools.html`, from `menu.js`, and from `search-index.js`.

**It is deliberately not a PD module.** It is an operational runbook for
a live assessment window, with no chapters, no quiz, no completion event
and no certificate. It is *not* in any `MODULES` array, so it does not
move the headline compliance numbers — keep it that way unless someone
decides proctor training is itself PD.

**The window dates are in the page, not in a sheet.** `OPEN` and `CLOSE`
in the page script (`2026-09-14` / `2026-10-04`, Abu Dhabi offset) drive
the banner, which recomputes on every load and flips through
*opens in N days* → *window open, N days left* → *window closed*. When
ADEK moves the window, change those two dates and the prose in the hero
strip and the key-dates line; nothing else reads them.

**Step numbers track section numbers** — Phase 1 is section 2, so its
steps are 2.1–2.6. Cross-references ("see 2.4", "read section 4.3") are
written out by hand. Reorder the sections and every one of them is
wrong, so renumber both together.

**Screenshots.** The 16 figures in `Tools and Resources/assets/aigt/`
were extracted from ADEK's PDF (~940 KB total). Every one shows
demonstration data only — "Test Student One", `test9900101@example.com`,
`ailead@instructwin.com` — and was checked individually before being
committed; no real student or staff name appears in any of them. They
are still **ADEK's screenshots in a public repo**, so if ADEK would
rather they weren't republished, deleting the folder and the
`<figure class="shot">` blocks leaves the guide complete — the written
steps stand alone.

**English only.** There is no `-ar.js` and no `data-ar` markup. The
global language toggle in `menu.js` sets `html[dir="rtl"]` on *every*
page, which would mirror this one, so the content wrapper pins
`dir="ltr"`. That is scoped to `.layout`, not `<body>`, so the Hub
topbar still flips normally.

**A `guide` type was added to `tools.html`** for this card. Since the
browse-bar rebuild (below) the type chips are gone, so it now lives in
just two places: the `.type-badge-guide` rule and the `<option
value="guide">` in the Format select. Counts are derived from the DOM,
so there is no third list to forget.

Interactive bits, all client-side and all optional: a role filter
(Everyone / AI Lead / Proctor / Student) that hides the steps that
aren't yours, tick-off checklists, a copyable student briefing script,
and click-to-enlarge figures. State lives in one localStorage key,
`aisa_aigt_v1` (chosen role + ticked boxes) — per device, never sent
anywhere, and carrying no names, which is what keeps this page outside
the personal-data rules that govern `module_responses` and
`survey_responses`.

**Grid gotcha worth remembering:** the mobile jump strip is two
`overflow-x:auto` rows, and the layout's mobile rule was
`grid-template-columns:1fr`. A `1fr` track floors at its content's
*min-content* width, and a `nowrap` flex row's min-content width is the
entire row — so the page laid out 1578px wide and scrolled sideways on
every phone. It is `minmax(0,1fr)` now. Any future scrolling strip in a
grid column needs the same treatment.

## Digital Lion — Issue No. 5, 18 September 2026

`Media Hub/sep18.html`, the AI Literacy rollout issue. Bilingual like
may18 and jun17, same house style (Poppins/Inter/Cairo, navy `#0b2545`,
cyan, amber) — **deliberately not the AISA purple-and-gold brand**, so
that the newsletter series stays internally consistent. Listed as the
latest issue on `media.html`, and in `menu.js` and `search-index.js`.

Nine sections, each labelled with who it is for: the AI Specialists
thank-you, Monday's building meeting, the readiness module (the big
one), how often the curriculum is taught, the AI Growth Test, Level 1
for new staff, Level 1 certificates, the secondary goal form, and the
student-data reminder.

It is the **latest-newsletter card on `index.html`** as well as the
Media Hub listing — that card already existed and pointed at jun17; it
is pointed at each new issue rather than duplicated. Updating an issue
means four places: `media.html` (promote, and archive the previous
one), `index.html` (href, badge, date, summary, CTA), `menu.js` and
`search-index.js`.

It opens with a **"Do you have to do the training?" card** that checks the
signed-in address against the AI Literacy cohort, shows a spinner, then
settles on *Required*, *Not required*, or *Couldn't check*. It sits above
everything else because that is the first question every reader has.

**The cohort is duplicated there and must be kept in step.** The card
holds the 62 addresses as **truncated SHA-256 hashes**, not as addresses:
this is the most forwardable page on the Hub and it should not carry a
copy-pasteable list of who is on ADEK's Implementation Form. Change
`AI_LITERACY_COHORT` in `admin-dashboard.html` and the hashes have to be
regenerated, or the newsletter tells someone the opposite of what the
tracker does. The regeneration recipe is in the comment above `COHORT`
in the page's own script.

Treat the hashing as tidiness, not security: the addresses are
first-initial-plus-surname, so anyone determined could hash their way
through them. **It is not a permission gate and must never be used as
one** — it decides what a card says, nothing more.

Two things that bit while building it. The checking row is `display:flex`,
and a class beats the `hidden` attribute's UA `display:none`, so the
spinner stayed on screen underneath the verdict until
`#status-card [hidden] { display:none }` was added. And the verdict is
held back to a 650ms floor (`MIN_SPIN`) because hashing is instant and an
unannounced flip reads as a glitch rather than a check.

It carries a **mail-out bar** for the addresses in `NEWSLETTER_SENDERS`
(see the pending-redeploy section). The copy the email sends is the
`ISSUE`/`HEADLINE`/`INTRO`/`ITEMS` block in the page's own script, not
scraped from the article — the email is the trailer, the page is the
newsletter, and the trailer should stay blunter and shorter. A new issue
needs that block rewritten or it will mail the previous issue's summary.

**Every link out of it is relative** (`../PD%20Modules/…`), so the page
does not hardcode a production host and keeps working wherever the Hub
is served from. If this is ever re-cut as an email, those links have to
become absolute — that is the one thing an email version needs that the
page does not.

**There is no page-local language toggle**, and there should not be:
`menu.js` injects the canonical Hub-wide toggle into the topbar and owns
the shared `aisa-newsletter-lang` key. The small inline script at the
bottom only applies the saved choice on load, before `menu.js` arrives,
so Arabic readers never get a flash of English. jun17 and may18 do the
same thing — their `.lang-toggle` CSS and `#lang-toggle` lookup are
leftovers from before the global toggle existed and match no element.

**InstrucTwin is deliberately absent from this issue**, and that is not
an oversight to be tidied up. As of 18 Sept 2026 staff accounts do not
show the grades a teacher is assigned to, so sending anyone to the
platform to open "their" Monday lesson would send the whole cohort to a
dead end. The training section instead says the materials are coming and
that chasing them is Brandon's job, and the Level 1 section names the
course and the 30 September deadline without naming the platform. Two
things had to be true before InstrucTwin went back in: grade
assignments visible in staff accounts, and the URL confirmed. **The URL
is now confirmed** — ADEK settled it as `adek.instructwin.com` on 21
September 2026 — but grades are still not showing, so InstrucTwin stays
out of this issue. One condition down, one to go.

**The module still names InstrucTwin, softened.** Segment 4 used to say
"open your lesson before Monday", which no one could do; on 18 Sept 2026
it was reworded to say that staff accounts are not yet showing assigned
grades, that chasing it is Brandon's job, and to read the lesson against
the plan *when it opens*. The "when you have access" steps and the
"could not get into InstrucTwin" checkbox are unchanged and still worth
keeping — the checkbox is the only signal of who tried. Put the
"before Monday" urgency back only once grades are actually visible.

**Corrected on the day, 21 September 2026.** The Monday session section
and the key-dates row said *anyone who received the email*, which was
wrong by the morning of the session. They now read **all secondary
teaching staff · KG & Elementary homeroom teachers**, give the full
**3:10–4:25 pm**, carry "bring your device, charged", and the line
telling people without the email to ignore it is gone. The issue's own
`ITEMS` mail-out summary was updated to match, or a re-send would have
mailed the old audience.

The room is named **Secondary Gym** here and on the hub, with "the same
room as the Big Gym" alongside it — the venue did not move, it is the
same hall under two names, and the issue had already gone out using the
other one.

This is the exception to "the next issue, not an edit to this one":
that rule is about *new* material. A published fact that has since
changed, about something happening today, on the most forwarded page on
the Hub, is a correction — leave it and the newsletter actively
misdirects people. New material still waits for the next issue.

Two facts in it came from Brandon rather than the repo. The **secondary
delivery model** is one timetabled period a week for Grades 6–12 with
the remainder asynchronous. And on the **AI Growth Test**, the only
proctoring that is settled is **Grades 4 and 5, by the class’s own
homeroom teacher** — Grades 6–12 are still open, and K–3 do not sit the
test at all. That section links the AI Lead & Proctor guide but still
carries **no AISA test dates**, deliberately: Brandon announces those
himself, and the guide’s own banner is driven by ADEK’s window
(`OPEN`/`CLOSE` in its page script), not by AISA’s. When the secondary
arrangement and the dates land, both belong in the next issue rather
than as an edit to this one.


## Flint Class Setup guide — added 10 November 2026

`Tools and Resources/flint-class-setup.html` is Brandon's *Flint Class
Setup* guide: nine steps for a teacher to create a Flint class for each
section and get students in (class link, join code, or emails / CSV), as
a stepper with an *All steps* view. He supplied one self-contained HTML
file with 7 screenshots inlined as base64; they are now files in
`Tools and Resources/assets/flint/class-setup/` (named by the keys of the
page's `IMG` object). **The words are his and unchanged.** The
screenshots show only Flint's placeholders (*10th grade World History*,
*Your Name*, code *ABC123*, example emails) — no student or staff.

It is reached from a card right after the Flint Master Guide on
`tools.html`, a callout at the end of the Master Guide's *Classes*
section, and the Flint box in Issue No. 6 (`Media Hub/oct30.html`, EN and
AR). **Students are not rostered into Flint centrally** (Brandon, 10
November 2026): teachers add their own, with this guide. So that box,
which said "Students aren't in Flint yet … until I tell you they're
ready, use Preview", was corrected to *Add your own students* with the
link (a changed fact, as with Issue No. 5's session audience). Not in
`search-index.js` or `menu.js` yet (that is the `?v=` cascade; add it
with the next one). Not a PD module.

Fitted into the Hub as the Master Guide was: since the redesign (merged
before it) the standard `.lh-hero` header with crumbs, `hub.css`, no dark
scheme; the `gate.js` include, `dir="ltr"` on its wrapper, the artifact meta and safe-area
padding removed (menu.js owns the top), and **every rule scoped to
`.fcs`** — its `header`, `footer`, `.card`, `.btn`, `.nav`, `.tabs` and
`figure` rules were bare. Its arrow-key stepping ignores keys typed in
an input (the Hub search). Clicks are tagged `flint-class-setup:open:*`
and `flint-class-setup:view:*`. If Brandon sends a new version, redo the
same and diff the text.

## Digital Lion — Issue No. 6, held for release (written 29 October 2026)

`Media Hub/oct30.html`, dated Friday 30 October 2026. Brandon asked for an
issue he could release the next day, visible only to `bbaki@` and `hodai@`
until he pressed a release button. Sources: this repo, Brandon's own task
list and weekly agenda, his sent mail, and the other AISA-AI-web repos
(`AI-Lessons` holds the launcher, the Activity Hub, AI Lessons and the
Assessment Calendar; `data-anonymizer`; `map-data-tool`).

In it: MagicSchool ended and the Flint pilot (lead), AISA Tools
(`aisa-tools.pages.dev`), the Activity Hub, the Data Anonymizer, AI Lessons'
new address and home-language lessons, the Assessment Calendar, the MAP
Dashboard (added the same day at Brandon's request), the PD Day material,
a Sustainability reminder, NotebookLM ⇄ Drive sync, and six smaller
items. Deliberately left out: anything not aimed at AISA staff,
the Anti-Bullying module (still preview), and internal planning that
staff have not been told about.

### How the release works: the bell notification is the switch

`Media Hub/issue-release.js` is shared by the issue, `media.html` and
`index.html`. An issue counts as released when **any active bell
notification links to its page** (`Media%20Hub/oct30.html`). Until then:

- the issue shows a "not out yet" panel to everyone but the senders, who
  see it with a *Preview* ribbon and a tools bar at the bottom;
- `media.html` and the home page keep Issue No. 5 as the latest, and show
  Issue No. 6 (with a *Preview* badge) only to the senders.

**Release** in the tools bar posts a broadcast notification whose body
links to the page. Within about 90 seconds (the bell's cache) the issue,
the Media Hub card and the home-page card switch for everyone. **Email
all staff** stays locked until then, so nobody is mailed a link they
cannot open. **Undo release** deletes the notification and switches it
all back.

So **deleting that notification from Send Notifications un-releases the
issue.** Don't tidy it away.

Why the bell rather than a flag of its own: it needs no backend change,
no redeploy and no `gate.js` cascade, so it works on the backend that is
live today; the menu already fetches the bell on every page; and staff
should be told when an issue is out anyway.

Two details that matter:

- Releasing is `post_notification`, which the backend allows to the
  `admins` tab, not to `NEWSLETTER_SENDERS`. If `hodai@` is not an admin,
  it can preview and email but not release; the bar says so.
- `SENDERS` in `issue-release.js` mirrors `NEWSLETTER_SENDERS` in
  `00_settings.gs`. It only decides what the page shows. The page itself
  is public on GitHub either way, so nothing unpublishable goes in an
  unreleased issue.

A failed bell read never hides an issue this browser has already seen
released (`aisa_dl_released_v1` in localStorage); otherwise the page says
it could not check and offers *Try again*.

The next issue can reuse all of this: give its page the same gate, bar
and `ISSUE_KEY`, and add its key to the `data-dl-*` attributes on
`media.html` and `index.html`.

### The email: bilingual, in the AISA design

Brandon's first test send came back English-only and plain, and he asked
for it bilingual "with the AISA logo and all". The newsletter email is
built by the backend (`31_email.gs`), so:

- **`send_newsletter` takes Arabic copy.** With any of `headline_ar`,
  `intro_ar` or `items_ar`, it sends `_newsletterHtmlBilingual()`: a purple
  header with the white AISA seal and the issue in both languages, the
  headline in both, then English on the left and Arabic on the right, each
  with a gold *In this issue* card, its own button and the sign-off. The
  plain-text part is English, a rule, then Arabic. It is the design of
  Brandon's other bilingual emails (the `aisa-bilingual-email` skill):
  `background-color` plus `bgcolor`, never the `background:` shorthand,
  which Gmail strips. On a phone the columns stack, English first.
- **The seal comes from the issue's own site.** The page passes
  `logo_url`, and the backend uses it only when it is https on the same
  host as the issue's `url`, so no page can put another site's image in a
  school-wide email. Served over plain http (a local test), the seal is
  left out.
- **Without Arabic, nothing changed.** The English-only email the other
  mail bars send (Sustainability, the AI Literacy Hub, Anti-Bullying) is
  byte for byte what it was: checked with the simulator's `--strict`
  comparison against the previous backend.
- **The reply says `bilingual: true`.** The issue's bar needs a test send
  before *Email all staff* unlocks, and if the test comes back without
  that flag it says in red that the backend has not been redeployed, and
  the confirm dialog repeats it.
- `gate.js` passes the new fields through (`ar`, `signoff`, `logoUrl` on
  `sendNewsletter`), which took the cascade to `?v=32`.

The Arabic in the email uses Western digits, as Brandon's bilingual emails
do; the page itself keeps the Eastern digits of the newsletter series.
`issue-template.html` carries the same `AR` block, so the next issue's
email is bilingual too.

### After Issue No. 6 is released (done 30 November 2026)

It was released on 30 October (its bell notification). The rest waited until
Issue No. 7's pull request: it is in `menu.js` and `search-index.js` (with the
Flint Class Setup guide, which was also waiting for a cascade), so
`search-index.js?v=21`, `menu.js?v=27` and `gate.js?v=45` on all 55 pages;
`past-issues/06-oct30.md` is generated and the reference pack's ledger,
*Open threads* and *Shipped since* are moved on.
3. Once it has been out a while, the gate can stay. It costs nothing,
   and the bell notification keeps it open.

### Facts to recheck before reusing them

- The Sustainability credit says **Ms Nastassia van Jaarsveldt**, as the
  module does. Her email signature reads *Nastassia Enslin*,
  *Sustainability Coordinator*. Worth confirming which name
  she wants.
- Flint: there is no central rostering; teachers add their own students
  (corrected in the issue on 10 November 2026, with the Class Setup guide).
- The Arabic was written for this issue and has not been checked by an
  Arabic speaker.

`check-issue.py` now fails only on links to the Hub's own production host
(`github.io/The-Learning-Hub`). The Data Anonymizer, the MAP Dashboard and
the arcade live on `github.io` too, and an absolute link is the only way
to reach them.

## Digital Lion — Issue No. 7, held for release (written 30 November 2026)

`Media Hub/dec1.html`, dated Tuesday 1 December 2026, so it goes out before the
National Day break. Built from Issue No. 6's page (the same gate, bar, email and
`ISSUE_KEY` pattern, key `dec1`). Drafted by Brandon's Claude in Chrome from his
mail, Drive, Brandon's Desk and the Lion's Link, then given a *New in our own
tools* section here from the AISA-AI-web repos (the Data Anonymizer's text, Word and
many-file re-identification; the Teacher's Toolkit; the Assessment Calendar in
Arabic; the Hub's new look, safeguarding rename and Request or report) and a
paragraph on the lesson games in the AI Lessons item. It is No. 7 because a
9 November draft never went out.

In it: Flint feedback survey (lead; closes Mon 7 Dec, trial ends Fri 11 Dec),
Gemini's new models, Lightspeed coming to student devices (what families were told
on 30 Nov), AI Lessons (students see what they still need to finish; finish by
11 Dec; AI01 marked Compliant; the lesson games), Level 1 certificates on
InstrucTwin, our tools, and *Worth knowing*. Left out on purpose: Tidy Up (an
Elementary pilot), Lion Tracks (leads and SLT only), Flint pricing, vendor pitches,
the Sustainability reminder (in No. 6).

**Release works as No. 6's did**: `index.html` and `media.html` show No. 6 until a
bell notification links to `dec1.html`, then No. 7 (`applyListing('dec1')`).
Issue No. 5's blocks are gone from both, since No. 6 is out; No. 6 is now under
*Previous issues* once No. 7 is out. Hub Analytics knows it (`KNOWN_ISSUES`,
`admin-analytics.js?v=4`).

**Things Brandon confirms before pressing Release** (they were CHECK comments in
the draft): Hydrogen and Neon show on a standard teacher account, not only a paid
plan; the Lightspeed pilot timing with IT; nothing about staff devices until SLT
decides; happy to share AI01 with all staff; Flint's grade passback works with
AISA's Classroom classes. The Arabic, including the tools section written here, has
not been checked by an Arabic speaker. The page names the IT helpdesk mailbox (a
team address, kept on purpose; the checker warns).

### After Issue No. 7 is released

1. Add it to `menu.js` (fallback palette) and `search-index.js`, and do the
   cascade (left out so it does not show before release).
2. Run `build-past-issues.py` (without `dec1.html` as an argument), then update
   the reference pack: ledger, clear the **In No. 7** rows of *Shipped since*,
   *Open threads* (the Flint decision, Lightspeed pilot dates, Gemini models).

## Newsletter harvester — added 13 October 2026

`Media Hub/newsletter-harvester/` holds a weekly Claude Code routine that
**writes the next issue**. It gathers from the commit log, Gmail, Calendar,
Drive and the web, and fills `issue-template.html` (built from
`sep18.html`). It runs `check-issue.py`, then leaves the page as an
**attachment on a Gmail draft** to Brandon, with editor's notes in the
body. It never sends, publishes, commits or pushes. The folder's README
covers setup and how to publish a draft.

**The Google connectors are on `bbaki@aisa.sch.ae`.** Brandon switched
them from his personal account on 13 October 2026. The prompt still
checks each connector's account before using it and skips any that
isn't the school one. Google Chat has no connector, so it is not a
source.

**The draft page stays out of the repo until Brandon publishes it.** An
unreviewed issue pushed to any branch is world-readable on GitHub.

- `system-prompt.md` is the task's prompt.
- `reference-pack.md` is its sense of what matters: tiers, what to leave
  out, open threads, and what has shipped since the last issue.
- `issue-template.html` and `check-issue.py`: if an issue changes the
  house style, rebuild the template from it. The checker fails on
  missing Arabic, leftover placeholders, dead links, links to preview or
  admin-only modules, a stale `gate.js` pin, and a mail-out block that
  disagrees with the page. Run it on a published issue to sanity-check
  it. `sep18.html` passes.
- `past-issues/` is generated by `build-past-issues.py` from the issue
  pages. Don't edit it by hand.

**When an issue goes out, the pack has to move with it,** on top of the
four places listed under Issue No. 5:

1. Re-run `build-past-issues.py`.
2. Add the issue to the pack's ledger.
3. Clear the pack's *Shipped since* table.
4. Update its *Open threads*.

Skip this and the harvester re-suggests what the last issue already said.

**The list below is the harvester's top-priority input.** It ranks every
item here above anything it finds by itself.

The editor's notes summarise internal and ADEK email, so they must never
be committed here. The prompt forbids that, and nothing in the folder
needs them.

## Next Digital Lion Newsletter — items to include

Nothing at the moment. NotebookLM ⇄ Google Drive auto-sync, held back
from Issue No. 5, went into Issue No. 6.

## Browse bar — pd.html + tools.html, 18 September 2026

`PD Modules/pd.html` and `Tools and Resources/tools.html` were the two
"index" pages staff use to find anything, and both had grown a stack of
controls with no page title above them. `tools.html` was the worst: a
*filter command bar* (search + seven type chips + an active-filter
strip) sitting directly on top of a separate sticky *"Jump to"* nav
whose pills looked identical but **scrolled** instead of filtering. Two
rows of pills, two taxonomies, two behaviours, no labels.

Both pages now share one component, **the browse bar** — teal on tools,
indigo on PD, otherwise identical:

```
page header (eyebrow · H1 · one-line lede [· progress strip on PD])
browse bar   (sticky, top:3.75rem)
  row 1: search  ·  secondary control  ·  "n of N"  ·  Reset
  row 2: ONE row of pills
content
```

**The one rule: one row of pills.** Anything that is not the page's
primary taxonomy goes in row 1 as a *differently shaped* control, never
as a second pill row. On tools that secondary axis is the **Format**
`<select>` (gem / web / module / guide / form / login); on PD it is the
**"Hide completed"** checkbox. Add a second pill row and you have
rebuilt exactly the thing this replaced.

The bar sticks at `top: 3.75rem` because the `menu.js` topbar is
`BAR_HEIGHT = 3.75rem` (60px). The old quick-jump bar used
`top-[68px] md:top-[76px]`, which matched nothing.

`.browse-pills` and `.browse-inner` both carry **`min-width: 0`**, and
`.browse-bar input, select, button` carry **`box-sizing: border-box`**.
Both are load-bearing: a `nowrap` flex row's min-content width is the
whole row, and the padded pill-shaped input is 128px wider than its
parent without border-box. Either one missing and the whole page
scrolls sideways on a phone. Same trap as the AI Growth Test guide's
jump strip.

### tools.html specifics

- The pill row **is** the six `<section class="tool-category">`
  headings, so the control and the content share one taxonomy. Pills
  filter in place: `All` shows every section, one category shows just
  that section (headings kept — they give context), and search or a
  Format choice flattens matches into `#tools-search-grid`.
- Cards cross-listed into a second category carry
  `data-canonical="false"`. They are dropped from the count and from
  results **only when the category is `All`**, where they would repeat.
  Inside a single category the cross-listed copy is that category's only
  copy of the tool — dropping it there made *Assessment & Test Prep +
  Gems* return nothing even though the IB Exam Format Generator sits in
  that very section.
- So "21 cards on screen, 18 tools" is correct and intended: three Gems
  appear twice.
- `#cat-*` in the URL now **selects that pill**, not just scrolls —
  `Media Hub/may11.html` links to `tools.html#cat-gems`. The router
  hashes (`#module-map`, `#module-twinkl`, …) are untouched and still
  open their detail sections.
- The "Request a Tool or Resource" CTA moved to **bottom**-right. At
  `top-24` it sat inside the sticky bar and covered the result count.

### pd.html specifics

- `data-category` is now a pure **topic** (`ai-digital`, `teaching`,
  `safety`, `essentials`) and **`data-required="true"`** is a separate
  flag. They used to be one attribute, so "Required" swallowed the
  topic: AI Literacy was `required` and therefore absent from `AI
  Tools`. The `Required` pill is amber and divided off from the four
  subject pills because it is a status, not a subject.
- **The required list must match `MODULES` in `admin-dashboard.html`** —
  currently `ai-curriculum-readiness`, `ai-ethics`, `return-to-school`,
  `safeguarding`, `sustainability`. Before this it did not: Safeguarding was tagged
  `orientation` so it never appeared under Required, while Sustainability
  (unreleased, not in `MODULES` at all) did. Change one, change both.
- The old topic name `orientation` is gone. It collided with the
  separate Orientation Hub in the main nav and had become a grab-bag of
  five unrelated modules.
- **Completed modules stay visible.** The old filter hid them from every
  chip except a `Completed` one that was itself hidden until you had
  finished something — so a module you had just passed silently vanished
  from "All modules". Progress belongs in the header strip; the grid
  shows what exists. "Hide completed" is opt-in.
- **Pill counts are totals, not remainders.** They used to subtract
  completed modules, so the numbers shrank as you worked and disagreed
  with the grid.
- Counts and the progress strip are computed **from the DOM on load**,
  before any network call — they only ran inside the completion sync
  before, so a signed-out or offline visitor saw every pill reading `0`.
  The progress strip itself stays hidden until `applyCompletions()` has
  run (`window.__pdCompletionsKnown`), so nobody is told "0 of 13" while
  the request is still in flight.

### Not touched

No change to `gate.js`, `menu.js` or `search-index.js`, so **no `?v=N`
cascade** — at the time, the pages kept `auth/gate.js?v=21`. (They are
on `?v=24` now; the AI Literacy Hub triggered the cascade in September.)
Keep out of the shared helpers where you can: this was a two-file change
precisely because it did.

`Committees/committees.html` still has its own older `.filter-chip`
styling and was left alone. If the browse bar is rolled out further,
that page and the Library / Media / Orientation hubs are the candidates.

## Pending completions — added 5 November 2026 (`gate.js?v=39`)

A completion whose POST failed (offline, a blocking network, the tab closed too soon) was only retried if the person
reopened that same module on that same device. `gate.js` now writes every completion to `localStorage`
(`aisa_pending_completions_v1`, per email) before sending it and removes it once the server has it; any page of any
module sends what is left about 3 seconds after load and whenever the browser comes back online
(`flushPending`). It never opens the sign-in gate. Applies to every module that uses `wireModule`/`recordEvent`.
The cascade is `?v=39`.

## Drug prevention guide in the Safeguarding training — added 6 November 2026

`PD Modules/safeguarding-module.html` has a chapter, **Drug Prevention in Schools** (chapter 14; the acknowledgment
chapter is now the 15th), on the UAE Ministry of Interior's *Guide to Drugs Prevention at School Environment*
(First Edition 2021, with the Ministry of Education; a public government publication, so it is in the repo:
`PD Modules/assets/Guide-to-Drugs-Prevention-in-School-Environment.pdf`, 4.7 MB). It has a download button, a short
do / don't summary and a required tick box, *I have read the Guide to Drugs Prevention at School Environment*
(`#drug-guide-read`, `data-required`, so Next is blocked until it is ticked).

**It must never change anything for people who had already completed the training.** How that holds:

- The module id (`safeguarding`) and its `completed` event are unchanged, so every completion, certificate, PD hour
  and tracker number stays as it was. The tick is a **separate event**, `drug_guide_read` (version `v2`), on the same
  module; new completions are recorded as version `v2` too (`wireModule({ version: 'v2' })`).
- The wizard keeps its saved progress by chapter id. The new chapter has the fixed id `drug-prevention`
  (`data-chapter-id`) and the last chapter keeps `ch14` although it is now the 15th: **do not renumber or rename these
  ids**. A small script in the page brings a device's older saved progress up to date before the wizard reads it
  (finished → the new chapter counts as done; part-way → the last chapter is locked until the new one is passed).
- Anyone the server has as complete (`get_completions`) sees the box ticked and a "you're already covered" note, and the
  page sends nothing for them. They are recorded once, in the database, as `drug_guide_read` version `covered`, dated
  when they completed, by AISA-AI-web/AI-Lessons `supabase/migrations/20261106120000_learning_hub_drug_guide_covered.sql`
  (**applied by Claude with the Supabase connector after this is merged**; see `learning-hub/README.md` there).
- A tick that could not reach the server is kept (`aisa_drug_guide_pending_<email>` in localStorage) and retried.
- `auth/gate.js`, `auth/training.js` and the server are untouched, so no `gate.js?v=N` cascade. The Arabic is in
  `safeguarding-ar.js` (`?v=3`).

To list who has read it: events with `module_id = 'safeguarding'` and `event = 'drug_guide_read'`. To make the guide
part of next year's run, the module needs a new id like any other annual re-run (see *Repeated annually* above).

## Safeguarding training renamed — 9 November 2026

The training's name is now **Child Protection, Safeguarding, and Drug Prevention** (was *Child Safeguarding &
Protection*), with the Arabic حماية الطفل ورعايته والوقاية من المخدرات: on the dashboard, the PD and Orientation
pages, the module page, its certificate (new downloads), the admin tracker, Hub Analytics, the menu and search.
The module id stays `safeguarding` and its short label stays *Safeguarding* (tracker columns, CSV headers, charts),
so no completion, certificate record or number moves. Pins: `safeguarding-ar.js?v=4`, `orientation-nav.js?v=3`,
`admin-analytics.js?v=2`, `search-index.js?v=19` in `gate.js`, and so `gate.js?v=40` on all 51 pages. Request or report (9 Nov 2026) took it to `?v=42` on 53 pages, and its floating button to `?v=43`.
