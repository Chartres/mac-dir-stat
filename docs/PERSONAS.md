# PERSONAS.md — MacDirStat

Personas with concrete journeys, built by the flywheel recipe
(`flywheel/docs/standards/persona-journeys.md`). Each one is a trigger, a constraint and a
finish line. They are the script for the persona pass and the lens for feature selection: a
change names the journey and the step it improves, or it waits for a new persona with
evidence.

**Evidence.** The README, `docs/SIGNATURE.md`, `FOUNDER-CASES.md` (cases drafted from the
repo's history, none confirmed yet) and the portfolio record
(`flywheel/data/products/mac-dir-stat.json`: 19 downloads of v0.5.1 and 0 stars on
2026-06-28; the telemetry showed no events then). No user has filed an issue, so the users
behind those downloads are unknown. P5 and P6 are the founder's own use on the Mac mini
(founder cases 8 and 9); P1 to P4 come from what the README and the signature say the app
is for. Six personas.

**Automation.** The GUI is egui, and there is no click-through harness. What runs:
- `cargo test` on macOS CI: `tests/*.rs` include four journey tests that drive `App` state
  (`journey_*` below), the server tests that call the REST and MCP endpoints over HTTP, and
  the move rules in `src/relocate.rs`.
- `cargo run --example screenshots` renders the real `App::update` headless over a made-up
  home folder into `docs/screenshots/` (committed). It is run by hand; CI does not run it.
- Everything that touches the real disk, Finder, the Trash or Full Disk Access is manual.

---

## P1 · "Your startup disk is almost full" (anchor)

A Mac owner gets the macOS warning, or an update refuses to install for lack of space. Does
not know what `node_modules` or DerivedData is; wants the space back without losing
anything.

- **Trigger:** a system warning; urgent and rare.
- **Constraint:** fear of deleting the wrong thing; no knowledge of what is safe.
- **Journey (partial — `journey_open_inventory_tick_one_rule_confirm`,
  `journey_hovering_a_row_marks_that_folder_for_the_map`, shots `main-light.png`,
  `inventory.png`, `closing-account.png`; the real disk is manual):**
  1. Open the app: it scans the whole disk on launch; the Full Disk Access prompt appears
     once.
  2. Read the folder ledger: the largest rows by bar length; hover one and the map outlines
     it.
  3. Open Cleanup: left column "can be rebuilt", right column "only you have these" (Photos,
     Documents, Movies, Music, Mail), sizes only and no checkboxes.
  4. Tick one rebuildable rule, confirm once.
  5. The closing account says what went to the Trash, how much was rebuildable, and that the
     Trash is not emptied.
- **Done:** the update installs, and nothing they meant to keep is gone.
- **Watch for:** space only comes back after emptying the Trash, which the app does not do
  (the closing account must say so); folders the app cannot read show as
  `<Hidden / Skipped>` when Full Disk Access is refused; nothing in Cleanup is pre-ticked
  (`docs/SIGNATURE.md` §2).

## P2 · A developer whose build caches ate the disk

Xcode, Node and Rust projects; DerivedData, `node_modules`, `target`, Docker images. Knows
these rebuild; wants to know which ones and what it costs to get them back.

- **Trigger:** a build fails with "no space left on device".
- **Constraint:** must not delete a cache he needs before a deadline, or Docker volumes with
  data in them.
- **Journey (partial — `tests/cleanup_tests.rs`, `tests/inventory_tests.rs`; manual on a
  real dev machine):**
  1. ⌘O → scan `~`.
  2. Cleanup: rows grouped per rule (Xcode DerivedData, `node_modules`, `target`, Cargo,
     Docker, …), each with what it takes to get it back and when it last changed.
  3. Tick DerivedData and every `node_modules` untouched for months; leave this week's
     project.
  4. Confirm; read the closing account.
- **Done:** the build runs again, and the next `npm install` is the only cost.
- **Watch for:** `.Trash`, the scan root and iCloud Drive are not candidates (founder cases 4
  and 5); suffix rules match whole path components, so `/x/MyLibrary/Caches` is not a cache
  (case 3); the Gradle, Maven and Docker warnings stay visible.

## P3 · Came from WinDirStat on Windows

Used WinDirStat for years and wants the same picture on a Mac, free.

- **Trigger:** a new Mac, a habit carried over (README "Compared to").
- **Constraint:** expects WinDirStat's layout: folder list, file-type list, treemap.
- **Journey (partial — `tests/navigation_tests.rs`, `tests/ledger_tests.rs`, `tests/tree_tests.rs`;
  install manual):**
  1. `brew install --cask chartres/mac-dir-stat/mac-dir-stat`; open from Applications
     without a Gatekeeper override.
  2. Expand a folder by its triangle; sort cycles Size · Name · Items · Recent.
  3. File-type list: click `.mov`; every other file dims on the map.
  4. Right-click a block → Reveal in Finder.
- **Done:** he finds the 40 GB of old screen recordings in one look, as he would on Windows.
- **Watch for:** keyboard navigation in the list (↑ ↓ → ←) matches the README table; the
  Homebrew tap and the release links still name the old `Chartres` owner.

## P4 · "What grew since last time?"

Cleaned the disk three months ago; it is filling again.

- **Trigger:** the disk is low a second time.
- **Constraint:** one scan says nothing about direction; needs the change.
- **Journey (e2e on state — `journey_open_history_sees_one_panel_per_scan`, shot
  `history.png`):**
  1. Scan the same folder as before.
  2. **History…**: up to six small treemaps of past scans, blocks in the same order, each
     panel as tall as the space used.
  3. Spot the block that grew and zoom into it.
- **Done:** she knows which folder grew and deals with that one only.
- **Watch for:** history keeps only totals and top folders, never file lists, and stays in
  `~/Library/Application Support/mac-dir-stat/history.json`; a scan with the clock set back
  is still kept.

## P5 · The founder — offload to an external disk, keep a link

On the Mac mini, a folder must leave the internal disk but stay reachable at its path.

- **Trigger:** internal disk full of data that is not rebuildable but is not needed daily.
- **Constraint:** the copy must be verified before the original goes; exFAT has limits.
- **Journey (manual — founder case 9; rules unit-tested in `src/relocate.rs`):**
  1. Right-click a 4.5 MB scratch folder with three files → **Move to External Disk…**.
  2. Pick `ADATA SD810` (exFAT), tick "leave a link".
  3. Approve.
- **Done:** the copy sits at `MacDirStat Offload/<original path>`, its md5 matches through
  the symlink, the original is in the Trash, and no `.mds-partial-*` folder is left.
- **Watch for:** refusals with the reason shown for symlinks, app bundles and `._*` names on
  exFAT (case 10), protected paths in any letter case (case 6), and too little space plus
  1 GiB.

## P6 · The founder — ask an AI to clean the mini, approve from the phone

`mac-dir-stat serve` on the Mac mini, an AI client on the MCP endpoint, Pavol on his phone
over Tailscale.

- **Trigger:** the mini is low on space and he is not at it.
- **Constraint:** the AI may propose, never delete.
- **Journey (e2e — `tests/server_tests.rs`: `mcp_token_can_read_and_propose_but_not_approve`,
  `plans_run_only_when_approved`, `mcp_plan_touching_your_own_folders_is_refused`):**
  1. `mac-dir-stat serve --bind <tailscale ip>`; add the MCP server with `mcp-token`.
  2. The AI calls `cleanup_suggestions`, then `propose_plan` for three `node_modules`
     folders.
  3. On the phone, the web UI lists the plan with sizes and destinations; he presses
     **Approve**.
- **Done:** the plan ends `done` and the space is free, with no step he did not approve.
- **Watch for:** approve and reject with the MCP token return 403 (case 8); a plan touching
  Documents, Photos or another own folder is refused by name; over SSH, Full Disk Access
  needs the Remote Login setting.

---

## Journey ↔ automation map

| Persona | Journey | Where it runs |
|---------|---------|---------------|
| P1 disk-full owner | scan → ledger → inventory → closing account | `inventory_tests.rs`, `ledger_tests.rs` journeys + shots; real disk manual |
| P2 developer | rebuildable rules → selective trash | `cleanup_tests.rs`, `inventory_tests.rs`; manual on a dev machine |
| P3 WinDirStat user | brew install → list, types, reveal | `navigation_tests.rs`, `ledger_tests.rs`; install manual |
| P4 what grew | history small multiples | `history_tests.rs` journey + `history.png` |
| P5 founder offload | move to exFAT with link | `src/relocate.rs` unit tests; the move itself manual (case 9) |
| P6 founder via AI | MCP propose → phone approve | `server_tests.rs` |

## Gaps

- No known user besides the founder; P1 to P3 are inferred from the README and the
  signature.
- Founder cases are all unconfirmed, so none is binding yet.
- No CI step renders the screenshots, so `docs/screenshots/` can drift from the app.
