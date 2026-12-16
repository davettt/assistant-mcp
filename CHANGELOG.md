# Changelog

## [Unreleased]

## [0.12.0] - 2026-12-16

### Added

- Due Again: `due_again_update_item` takes `archived` (true or false), so the assistant can archive an item that is finished with, such as a cancelled subscription, and bring it back. Archiving keeps the item and its history; archived items stay out of `due_again_items` and `whats_on` unless `status: archived` is asked for. The tool description and the Due Again line in the server instructions say so. Works with every supported Due Again version (1.1.0 or later), whose update route already accepted the flag. End-to-end test added.

### Changed

- README: the LM Studio section now gives two ways to send fewer tools: `TIONGCREATIVE_APPS`, or the AI app's own per-tool switches where it has them (LM Studio shows a checkbox beside each tool). The example `mcp.json` no longer sets `TIONGCREATIVE_APPS`.
- `.nvmrc` pinned to Node 24.24.0, the policy's current security release.
- Security: `cross-spawn` updated from 7.0.6 to 7.1.2 (lockfile only), past GHSA-ghv9-86vm-4v8m and GHSA-m6qr-m48x-3xhh. It comes in through the MCP SDK and ESLint.

## [0.11.0] - 2026-11-22

### Added

- `TIONGCREATIVE_APPS` setting: a comma-separated list of app ids (`due-again`, `gift-keeper`, `client-manager`, `lists-and-notes`, `budget-planner`, `diagramsnap`) set in the AI app's server `env` loads only those apps' tools, instructions and routines, so a local model with a small context (for example in LM Studio) can use the assistant. Unset or empty loads every app, so existing setups are unchanged. With only `client-manager`, the server sends 18 tools and about 16,000 characters of tool definitions and instructions, down from 68 tools and about 81,000.
- The shared tools follow the setting: `whats_on`, `open_app`, `feedback` and `routine` cover only the loaded apps. `assistant_info` adds `appsSetting` (the value and the installed apps it leaves out, kept apart from `notInstalled`), `whats_on` notes the apps left out, and the server instructions add one line naming them so the assistant can say they are switched off on this connection.
- An id that names no app stops the server with a message listing the valid ids, rather than starting with fewer tools.
- Tests for the setting (`tests/selection.test.js`), including a server started with only Client Manager.
- End-to-end tests with a stub server for a matching app id (connects), a different app id (refused, access token never sent) and no app id (accepted for now).
- Unit tests for recognising an app's main process, and an end-to-end test that a closed app is reported as not open.

### Fixed

- A closed app was reported as having assistant access turned off, and the assistant told the user to turn on the setting instead of offering to open the app. The apps remove their assistant file both on quit and when the switch is off. The server now checks whether the app is running: running with no file means the switch is off, and closed means not running, so the assistant offers `open_app`.

### Changed

- Hardening: before sending an app's access token, the server checks that the app answering on the recorded port is the one that wrote its `assistant.json`. If the app's `/api/health` reply names a different app, the token is not sent and the app is reported unavailable with a new reason, `mismatch`; the message tells the assistant to ask the user before calling `open_app`. A health reply with no app id is still accepted until every app reports one.
- Code comments and CLAUDE.md now say the server instructions are sent once, when the AI app connects, and the client keeps them in context, where they previously said they were resent every turn; nothing the server does has changed.
- `.nvmrc` pinned to Node 24.22.3 to match the build policy.
- `.github/dependabot.yml` synced with the shared template: 7-day cooldown with `@tiongcreative/*` exempt, and grouped Electron and shared-package updates.
- New `BACKLOG.md` records two follow-ups: require the app id in `/api/health` once every app sends it, and move `dataRoot()` into `@tiongcreative/platform` once that package exists.

## [0.10.0] - 2026-11-07

### Added

- A `feedback` tool. When the user reports a problem or wishes the apps or assistant did more, the assistant offers it: it drafts a note with the server, Node and app versions filled in, and returns an email link that opens the note ready to send, plus the contact page as the other way. It sends nothing itself. Before, the feedback details sat inside `assistant_info`, and an assistant told "I wish there were more prompts" did not think to offer them.
- Six more routines, as prompts and through the `routine` tool: "What can you do with my apps?" (a short tour of the connected apps and routines), "Add things from an email or message" (works out which app each thing belongs in and checks for duplicates before proposing), "Who owes me money" (Client Manager, with a draft follow-up per client, optional client), "Plan my client week" (Client Manager reminders, tasks and overdue invoices), "What's coming up this month" (Due Again, by week with expected costs) and "Turn a note into a diagram" (needs both Lists & Notes and DiagramSnap, optional note title).

### Changed

- The `routine` tool takes each routine's own options (days, client, note), not only `days`.
- The server instructions name the `feedback` tool and the new routines.

## [0.9.1] - 2026-11-07

### Added

- A `routine` tool returns the same steps as the prompts (check a statement, review the month, plan gifts, tidy notes, what needs attention this week), and the server instructions tell the assistant to call it for those jobs. ChatGPT and Codex do not show MCP prompts, so there the assistant fetches the steps itself; Claude Desktop shows both.
- `assistant_info` lists the routines (the `routine` tool's jobs, also offered as prompts), so asking for it shows what this server offers in clients that do not show prompts.

### Changed

- The MCP SDK is updated to 1.32.2, a patch release with typing fixes and a fix for registering tools after the server has connected. Nothing changes in how the tools behave.

## [0.9.0] - 2026-11-07

### Added

- Prompts: starters the user picks from the AI app's menu (in Claude Desktop, the + button), each offered only when the apps it uses are installed. "What needs my attention this week" (all apps), "Check a statement against my budget" and "Review this month's budget" (Budget Planner), "Plan gifts for upcoming occasions" (Gift Keeper, takes how many days ahead) and "Tidy my notes" (Lists & Notes). Each one says which tools to call in what order, and to show proposed changes and wait for the user's OK before writing. "Check a statement" reads an attached bank or card statement (screenshots, a PDF, a CSV export or pasted text), matches it against the existing expenses, and proposes amount changes from the statement's dates, new recurring charges, end dates for cancelled ones and account balances.
- `assistant_info` gives where to send feedback or report a problem (the Tiong Creative contact page, topic "Product support", or email), and the server instructions tell the assistant to draft the note for the user to send. The server sends nothing itself.
- `budget_planner_update_expense` takes `estimate` (true or false) to switch an existing expense between Estimate (spread evenly over the months) and Fixed (counted on its payment dates). It applies to all dates, like correcting the type in the app, and switching to Fixed clears the estimate's worked-out basis, as the app does. No newer Budget Planner needed: the app's expense route already accepted the type.

### Changed

- The server instructions gain a rule across all apps: before several changes from one source (a statement, a document, a pasted list), show the proposed changes and wait for the user to agree.
- `assistant_info` adds `latestVersion`: the server checks nothing online, so it says so and gives the npm page to compare against, for the user or an assistant that can browse.
- Fixed: an assistant could add an annual bill or subscription as an Estimate, so it showed a twelfth of the cost every month instead of the full amount in its month, and had no way to correct it. The `estimate` description on `budget_planner_add_expense` now says it is only for spending with no set day (groceries, fuel, eating out) and to leave it off for bills paid on a date, annual ones included. `budget_planner_expenses` says what `estimate: true` means, and the Budget Planner instructions line names `update_expense` for the switch.
- The pre-commit hook and the `deps:check` / `deps:verify` scripts find the shared build policy from the repository's own git folder, so they also run inside agent worktrees (synced from the shared template).

## [0.8.2] - 2026-10-31

### Added

- Archiving and unarchiving: `lists_and_notes_move` takes `archived` (true or false) for a list or a note, and its `category` is now optional; `lists_and_notes_update_note` takes `archived` too. An archived list or note keeps its category, so unarchiving puts it back there. Needs Lists & Notes 1.25.0; older versions get a reply saying to move it to the archive category instead.

### Changed

- `lists_and_notes_lists` and `lists_and_notes_notes` leave archived lists and notes out by default, as the Lists & Notes app does since 1.25.0 (an `archived` flag on the list or note). A new `scope` input takes `current` (default), `archive` or `all`. When a search leaves out matching archived items, the reply carries a `hint` saying how many.
- Archived lists and notes show `archived: true` and `archivedAt` wherever they appear. Looking one up by name (`lists_and_notes_lists` with `name`, `lists_and_notes_note`, and the write tools) still finds it.
- `lists_and_notes_categories` counts only current lists and notes per category, adds an `archived` count where there are any, and no longer shows an `archive` category.
- Older Lists & Notes versions, which filed archived items under an `archive` category, are treated the same way, so their archive is hidden too.
- The Lists & Notes line in the server instructions and the tool descriptions say how archived items are handled.
- Fixed: with Lists & Notes 1.25.0, which hides the archive category, moving a note or list to "archive" failed with "No category called archive", so archiving through the assistant stopped working. Asking for the archive category now archives it. A list or note archived the old way, with no category to go back to, asks for one before it is unarchived.

## [0.8.1] - 2026-10-29

### Added

- `gift_keeper_promote_idea`: turns a gift idea into a tracked gift for an occasion (by occasion name or id), as the app's Promote button does. The gift is for the idea's person unless another is named; `keepIdea` leaves the idea in the pool. Refuses an idea already promoted, and lists the occasions or people when a name does not match.
- `gift_keeper_add_store`: adds a store (shop or website) by name, with optional link, location, phone and notes; refuses a name already there.
- A `store` field (by name) on `gift_keeper_add_idea`, `gift_keeper_update_idea`, `gift_keeper_promote_idea` and `gift_keeper_update_gift`; `null` clears it on updates. A name that does not match lists the stores. A store on ideas needs Gift Keeper 1.5.0; older versions get a reply saying so. Promoting an idea carries its store to the gift unless another is named.

### Changed

- `gift_keeper_ideas` marks ideas already promoted (`promoted: true`), and the ideas and `update_idea` descriptions and the server instructions point to the new tool.
- `gift_keeper_ideas` and `gift_keeper_gifts` show each item's store.

## [0.8.0] - 2026-10-27

### Added

- `assistant_info` tool: the server's version, the Node version, each installed app with its version, whether it can be reached, its tools, and any app that needs a newer version. The server instructions point to it.
- Budget Planner `budget_planner_add_scenario`: adds a new scenario, or a copy of an existing one (`copyFrom`) with only the given fields changed.
- Budget Planner `budget_planner_update_scenario` takes `expenses`: add, change, rename or remove the scenario's own costs (strata, council rates, water, one-off costs such as stamp duty), matched by name.
- Budget Planner `budget_planner_update_balances`: sets several account balances at once by account name, with an `asOf` date. Needs Budget Planner 2.3.0; older versions get a reply saying so.
- Client Manager `client_manager_add_invoice`: records an invoice made elsewhere (Square, Xero) with its own number and total, linked to a job and, for a recurring job, the renewal period it pays for. It can also record the invoice as paid. Refuses a number already in use and lists the job's valid periods when the period is wrong.
- Due Again `due_again_update_item` changes an item's advance reminders (the list given replaces the existing one), and item summaries show the reminders.

### Changed

- `client_manager_client` gives each job in full: description, location, tags, amount paid and, for recurring jobs, the recurrence, billing in advance or arrears, the current period, the next renewal, the last three periods, and the invoices on the job with the period each covers.
- `client_manager_invoices` shows the jobs and period each invoice covers, whether it came from another system, and its link.
- The app version check is shared in `src/connection.js`; Lists & Notes, Gift Keeper and Budget Planner export `needs` lists that `assistant_info` reports.
- The help tool, resources and prompts move to 0.9.0.

## [0.7.1] - 2026-10-25

### Fixed

- The assistant stopped starting in Claude Desktop and ChatGPT after a Node upgrade under nvm. `install` recorded the npx path inside the versioned Node folder (e.g. `~/.nvm/versions/node/v24.20.0/bin/npx`), which nvm removes on upgrade. `install` now writes a stable entry point: under nvm, `~/.nvm/nvm-exec npx -y @tiongcreative/assistant-mcp` with `NODE_VERSION=default` (runs whichever Node the default alias names); under Volta, `~/.volta/bin/npx`; otherwise the npx beside node as before (Homebrew, official installer).
- `install chatgpt` refused to replace its own entry once the recorded npx path differed ("already exists"), and `uninstall chatgpt` refused too ("does not match"), so the only way out was `codex mcp remove`. Entries this package wrote are now recognised by their args and replaced; an unrelated entry named tiongcreative is still left alone.

### Added

- `status` and `status chatgpt` report when the entry points at a program that is no longer on the Mac, and say to run install again.
- Tests: launcher choice for nvm, Volta and plain installs; repairing a stale entry in both clients.

## [0.7.0] - 2026-10-24

### Added

- `lists_and_notes_update_note` takes an optional `category`: a note can be moved to another existing category in the same call as appending, replacing text or renaming. An unknown category returns the category list. Needs Lists & Notes 1.23.0, like the other writes.
- Server instructions: the server sends an MCP `instructions` text on connect (`src/instructions.js`) with the common rules (check all of an app's tools before saying something cannot be done; start with `whats_on`; closed apps are reported and `open_app` runs only after the user agrees; nothing deletes; names match ignoring case) and one line per installed app saying which tool does which job. Each app module exports its own `instructions` line.
- Unit tests (`tests/instructions.test.js`): every tool name in the instructions and in sibling-tool references inside descriptions must exist; each installed app has a line; uninstalled apps are left out.
- End-to-end Lists & Notes test covers moving a note via `update_note` and the instructions reaching the client.
- Gift Keeper (needs Gift Keeper 1.4.0; older apps get an "update the app" reply):
  - `gift_keeper_add_occasion` takes an optional `startYear` (year born or married) for a yearly birthday, anniversary or wedding; refused for other occasions.
  - `gift_keeper_upcoming` shows `years` (age being turned, or years married) and `milestone` (birthdays 18/21/30/40/50/60/70/80/90/100, anniversaries 1/10/25/40/50/60) when the start year is known; the app lists milestones up to 180 days ahead.
  - New `gift_keeper_update_idea`: change an idea by id (name, person by name or null to unassign, notes, price, link, priority; null clears notes, price or link).
- Gift Keeper end-to-end test passes the checkout's version to the app server (`APP_VERSION`) and covers start years, milestones past the usual 90-day window, recurrence stored as annual, and `update_idea`.

### Changed

- Tool descriptions point to each other: `lists_and_notes_update_items` names `lists_and_notes_move`, and `lists_and_notes_move` notes that `update_note` can also move a note. Added because an assistant read `update_note`'s description as the full list of what it could do and missed `lists_and_notes_move`.
- `.nvmrc` bumped from 24.20.0 to 24.22.1.
- body-parser 2.3.0 to 2.4.0 (through the MCP SDK's Express) for GHSA-27r3-jxmh-p828. The server runs over stdio and never loads it.

### Fixed

- `gift_keeper_add_occasion` sent `recurrence: 'yearly'`, but Gift Keeper only repeats occasions marked `'annual'`, so yearly occasions added through the assistant since 0.2.0 were not treated as yearly by the app. It now sends `'annual'`. Occasion types are sent lower case so "Birthday" still gets milestones. Existing occasions saved as 'yearly' need fixing on the Gift Keeper side.

## [0.6.0] - 2026-10-21

### Added

- DiagramSnap (needs DiagramSnap 0.7.0, which adds assistant access). Reads: `diagramsnap_list` (diagrams and decks, newest first, with shape and slide counts), `diagramsnap_diagram` (one diagram's diagramData and updatedAt, and a picture of it in the chat), `diagramsnap_deck` (a deck's slides with titles and notes, or one slide's diagramData and picture; pictures of the first 10 slides on request). Writes: `diagramsnap_create_diagram`, `diagramsnap_update_diagram` (rename, or replace the whole diagramData), `diagramsnap_create_deck`, `diagramsnap_add_slide` and `diagramsnap_update_slide` (title, notes or drawing). The assistant sends the app's diagramData description and DiagramSnap lays it out and draws it; the pictures are the PNG previews the app's window draws, returned as MCP image content, and a write waits up to 15 seconds for the new picture. A drawing change must send the updatedAt it read (baseModified) and is never retried after a clash, since it was built on the old version; renames, titles, notes and added slides re-read and retry once. An edit that would remove things drawn by hand on the canvas is refused until the user agrees (discardDrawn). No delete tools, and the app's own AI is never used.
- Tools can attach images to their reply (`withImages` in `src/connection.js`); `ApiError` keeps the app's whole error reply as `body`.
- End-to-end test against the flowsketch (DiagramSnap) server, standing in for the window's preview drawing.

## [0.5.0] - 2026-10-20

### Added

- Lists & Notes category tools: `lists_and_notes_categories` (each category with how many lists and notes are in it), `lists_and_notes_add_category` (subcategories as "parent/child", missing parent created), `lists_and_notes_rename_category` (lists, notes and subcategories follow the rename), and `lists_and_notes_move` (move one list or note to an existing category, with the same baseModified re-read-and-retry as the other change tools). Adding and renaming categories need Lists & Notes 1.24.0 and reply with an update message on older versions; moving works from 1.23.0. There is still no delete tool.
- End-to-end test covering the four category and move tools against the list-manager server.
- Budget Planner (needs Budget Planner 2.2.0, which adds assistant access): `budget_planner_budget` (income, expenses, surplus and per-category and per-expense amounts for a week, fortnight, month or financial year, past or future), `budget_planner_upcoming` (expense payments due in the next N days; also feeds `whats_on`), `budget_planner_expenses` (the recurring items with current amount and coming amount changes), `budget_planner_accounts` (open accounts and net worth), `budget_planner_scenarios` (list, or one or several scenarios' results for review and comparison: loan repayment, interest, LVR, surplus before and after, cash check, when affordable, net worth change). Writes: `budget_planner_add_expense`, `budget_planner_update_expense` (a new amount starts on a date, so earlier months keep the old one; rename, recategorise, set an end date) and `budget_planner_update_scenario` (loan rate, price, deposit, term, repayment frequency, target date, keep-aside, name; replies with the new results). All figures come from the app's `/api/figures` routes, which run the app's own maths. No delete tools.
- End-to-end test against the budget-planner server.

## [0.4.0] - 2026-10-19

### Added

- One-command setup, status and removal for ChatGPT desktop on the same Mac. ChatGPT runs the existing local assistant server; app access still depends on each app's assistant setting.

## [0.3.0] - 2026-10-19

### Added

- Lists & Notes can now be changed, with Lists & Notes 1.23.0 or later: `lists_and_notes_add_items`, `lists_and_notes_update_items` (tick, untick, reword or annotate items named by their text), `lists_and_notes_add_list`, `lists_and_notes_add_note` and `lists_and_notes_update_note` (append, replace or rename). Changes to an existing list or note send the `modified` stamp last read; if the user changed it in the meantime the app refuses, and the tool re-reads and retries once. Item ids are always sent back. An older Lists & Notes gets a message saying which version writes need. No delete tool. End-to-end test against the real 1.23.0 server.

## [0.2.0] - 2026-10-19

### Added

- `npx @tiongcreative/assistant-mcp install` sets the assistant up in Claude Desktop: adds one entry to its config file with the full path to npx (a desktop app cannot see the shell's PATH), keeps a backup, refuses to touch a file it cannot parse, and prints the next steps. `uninstall` removes the entry; `status` reports it. `--allow-fresh` passes npm's release-age override into the entry for Macs that refuse packages younger than a few days. Unit tests cover create, merge, idempotence, corrupt files and removal.

### Changed

- README setup is now the one-command path.

## [0.1.1] - 2026-10-19

### Changed

- Release workflow stages each tagged version on npm instead of publishing it; the developer promotes it on npmjs.com with 2FA, so the workflow alone can never publish. First release through the trusted publisher; 0.1.0 was published by hand.

## [0.1.0] - 2026-10-18

### Fixed

- Gift Keeper dates came out a day early east of UTC: the occasion date is local midnight as an ISO timestamp and was cut to its UTC day; it is now formatted in local time (found on real data, 2026-10-18)
- `package.json` version set back to 0.1.0: a Gift Keeper version bump had been run in this folder by mistake and committed as 1.3.0; nothing was published under that number

### Added

- MCP server over stdio (`src/index.js`) for Claude Desktop and Claude Code, with tools `whats_on` (upcoming items across every available app), `open_app` (opens an app only after the user agrees), and Due Again tools `due_again_items`, `due_again_history`, `due_again_add_item` (category given by name; a miss returns the category list) and `due_again_complete`.
- Gift Keeper reads `gift_keeper_ideas` (the ideas pool, including ideas not tied to an occasion) and `gift_keeper_gifts` (every tracked gift by stage), both filterable by person. Found in use: asking what gifts were available only showed gifts already attached to an occasion.
- Change tools so every app can be edited, not only added to: Due Again `update_item`, `reschedule`, `skip`; Gift Keeper `update_gift`, `add_person`, `add_occasion`, `complete_occasion`; Client Manager `add_client`, `add_job`, `update_job`. Each returns the changed record and refuses a call with nothing to change.
- Tools are registered only for apps installed on this Mac (app bundle in Applications, or a data folder), checked at start-up. An installed app with the switch off still says so; an app the user does not have is simply absent, so the assistant never tells them to enable it. `whats_on` says which apps it works with when none are installed.
- Client Manager: `client_manager_update_task` (move the due date, change status, edit title or notes) and `client_manager_update_reminder` (complete, snooze, move or edit; completing a recurring reminder lets the app create the next one). Found in use: the assistant could add a task but not move an overdue one to today.
- Lists & Notes tools, read-only: `lists_and_notes_lists` (all lists, or one by name with its items), `lists_and_notes_notes` (search titles, previews, summaries and tags) and `lists_and_notes_note` (the full markdown of one note by title). End-to-end test against a real Lists & Notes server.
- Client Manager tools: `client_manager_reminders`, `client_manager_tasks`, `client_manager_invoices` (with totals and balance from `?totals=1`), `client_manager_client`, `client_manager_add_reminder`, `client_manager_add_task`, `client_manager_log_activity`; reminders, dated tasks and invoices owing appear in `whats_on`. End-to-end test against a real Client Manager server. Apps may name their token file (`tokenFile`) when it is not under `local_data`.
- Gift Keeper tools: `gift_keeper_upcoming`, `gift_keeper_people`, `gift_keeper_add_idea` (person given by name; a miss returns the people list) and `gift_keeper_mark_gift_given`; Gift Keeper occasions appear in `whats_on`. End-to-end test against a real Gift Keeper server (`tests/gift-keeper.test.js`).
- App discovery and auth (`src/connection.js`): reads each app's per-launch `local_data/assistant.json` (port, pid, token) under `~/Library/Application Support` (or `TC_DATA_ROOT`), checks the process and `/api/health`, and calls the app's API on 127.0.0.1 with a Bearer token; no network listener of its own.
- Tests: `tests/due-again.test.js` runs a real Due Again server on a temp data folder and drives this server through the SDK stdio client (tool listing, not-enabled state, reads, a completion, the app's validation error, revocation); `tests/dates.test.js`.
- Release workflow (`.github/workflows/publish.yml`): on a `v*` tag, validates, tests and stages the version on npm through trusted publishing with automatic provenance; the developer promotes it on npmjs.com with 2FA. The tag must match `package.json`. `publishConfig.access` set to public for the scoped name.
- Project scaffold from build-policy (CI, husky, allowlist, lint, prettier), MIT licence.
