# Backlog
Status: In progress

The one living record of open work. Rows move to Done with the commit that closed them and are
never deleted. Evidence is file + symbol, never a line number. `Verified` is the date the row was
last checked against the tree — not when it was opened.

## Open

| ID | Opened | Verified | Pri | Finding | Evidence | Effort | Acceptance |
|---|---|---|---|---|---|---|---|
| W5 | 2026-12-31 | 2026-12-31 | Low | The wenmarks page writes a path tag as `dev/web`; wenmarks 0.4.0 writes `/dev/web` and refuses `dev/web` when typed. Whether 0.4.0 is deployed was not checked | `src/content/productions/wenmarks.md` Overview; wenmarks `README.md` and commit `7e8bac9` | S | The page shows `/dev/web`, and the live app is 0.4.0 or later |

## Pending verification

| Item | Closed by | Verifies when | Fallback |
|---|---|---|---|

## Awaiting external

| Item | Blocked on | Ready when |
|---|---|---|

## Watching

| Item | Why not now | Trigger | Re-read |
|---|---|---|---|
| Adopt the `taganize-design` 4.0.0 model (path tags, tag tree, stacked filters); evaluated 2026-12-31: the owner chose not to adopt it and to shorten the productions tag filter instead | 10 productions and 1 post. 14 of the 21 production tags have one member. In a trial mapping to `/lang`, `/interface` and `/platform`, `/lang` and `/interface` held the same 9 productions, so a tree would not narrow the list. Path tags also break the one-segment route `/blog/tags/[tag]` | About 30 productions or 50 posts, or one tag name needed with two meanings | At the trigger |

## Done

| ID | Finding | Closed by |
|---|---|---|
| W1 | Install commands on production pages failed (renamed gist scripts; sshi and wenv not on crates.io) | `CHANGELOG.md` 2026-12-30, feat: refresh productions |
| W2 | Six of seven production pages showed an old version; wappman text was outdated | `CHANGELOG.md` 2026-12-30, feat: refresh productions |
| W3 | The version was never fetched at build | `CHANGELOG.md` 2026-12-30, feat: refresh productions |
| W4 | New public projects had no page; the owner chose tagy, wenmarks and wensdev on 2026-12-30 (confyg, wens-tui-lab and sshdr stay off for now) | `CHANGELOG.md` 2026-12-30, feat: refresh productions |
