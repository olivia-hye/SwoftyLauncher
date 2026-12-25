# Syncing this fork with upstream

This checkout is a fork of [Swofty-Developments/SwoftyLauncher](https://github.com/Swofty-Developments/SwoftyLauncher)
that carries one feature on top of upstream. Everything below keeps that feature
and picks up upstream's releases.

| Remote | Repository |
|---|---|
| `origin` | `https://github.com/olivia-hye/SwoftyLauncher` (the fork) |
| `upstream` | `https://github.com/Swofty-Developments/SwoftyLauncher` |

## What this fork adds

`updates.importer`, a config switch that separates the Simplified Importer's
release check from the launcher's own update check, so either can be turned off
alone. It touches:

```
packages/core/src/session/mod.rs      UpdateConfig { check, importer }
packages/core/src/session/tests.rs    the update settings test
apps/launcher/src/features/update.rs  tick(), update_bar()
apps/launcher/src/shell/prefs.rs      Prefs::update_check, Prefs::importer_check
apps/launcher/src/shell/reload.rs     their values after a library reload
docs/reference/cli.md                 the "updates" key table
.github/workflows/build-windows.yml   the fork's own manual Windows build (upstream ships none)
```

Plus two housekeeping entries that are not part of the feature:
`.github/workflows/ci.yml` and `pages.yml` are deleted in the fork, and
`packages/core/src/game_folder/entitlement.rs` carries a local edit.

`config.json` keeps working for upstream too: `importer` defaults to `true`, so
a config without it behaves exactly like upstream.

## Where these live now

Upstream restructured the tree in 1.8.23 and again in 1.10.x. If a path above
does not exist, find it with:

```sh
git grep -n "pub struct UpdateConfig" upstream/main
git grep -n "update_check\|update_bar" upstream/main -- apps/launcher
```

History so far:

| Was | Now (1.13.44) |
|---|---|
| `apps/launcher/src/shell.rs` (pre-1.8.23) | `apps/launcher/src/shell/` (module) |
| `apps/launcher/src/update.rs` | `apps/launcher/src/features/update.rs` |
| `Shell::update_check` in `shell/mod.rs` | `Prefs::update_check` in `shell/prefs.rs` |
| `packages/core/src/update.rs` | `packages/core/src/updates/` |
| `UpdateConfig` in `update.rs` | `packages/core/src/session/mod.rs` |
| `packages/core/src/entitlement.rs` | `packages/core/src/game_folder/entitlement.rs` |
| `packages/core/src/store.rs` | `packages/core/src/store/mod.rs` |

Do not resurrect a deleted path. Move the change to the module that holds it
now: the `Prefs` field is set in `Prefs::from_config` (used at startup) and in
`shell/reload.rs`, exactly where `update_check` is.

1.10.101 added `games/`, `installer/` and multi-game support, but the launcher
and CLI package names (`swofty-launcher`, `swofty-cli`) and the paths above did
not change. 1.13.44 kept those paths too. Two things moved inside the files:

- `UpdateConfig` gained the redesign fields (`old_design`, `design_seconds`,
  `design_answered`) beside `check`; keep them, and put `importer` (default
  `true`) next to `check`. The serialized default is still
  `{"check":true,"importer":true}` because the redesign fields are skipped
  when unset.
- `Updates::tick` gained `manual`: a click on **Check for updates** forces the
  launcher check only, and `switch_now` bypasses `updates.check` for a line
  switch. Apply the fork's switch as
  `addon_due = importer_check && !manual && u.addon.probe_due(now)` and leave
  the upstream launcher terms (`manual || ((check_updates || u.switch_now) && ...)`)
  alone. `launcher_notices()` stays keyed to `update_check`; `update_bar()`
  still shows when either prefs switch is on.

1.13.44's release zip (`swofty-launcher-v<version>-windows-x86_64.zip`) is
built by upstream's `release.yml`/`release-binaries.yml` and now carries
`cores/`, `native/f1_manager_24/`, the native C++ `loader/`, `dxc/` and
`bin/swofty-ui.exe` as well as the two Rust binaries. This fork's
`build-windows.yml` still builds only `swofty.exe` and `swofty-launcher.exe`;
take the rest from the official zip.

## Before you sync

1. Be on `main`, with nothing half-finished:

   ```sh
   git switch main
   git status
   ```

2. Keep the last synced tip, in case the sync needs undoing:

   ```sh
   git tag pre-sync-<version> main
   ```

3. Park local changes you do not want to commit or push:

   ```sh
   git stash push -u -m "before upstream sync"
   ```

   `-u` includes untracked files. Anything left in the working tree during a
   rebase will block it.

## Fetch upstream

This clone is **full**, not shallow: `git rev-parse --is-shallow-repository`
prints `false`. Keep it that way. A shallow clone makes rebases onto new
upstream commits unreliable, because the fetched tip has no ancestry and git
cannot find a merge base. If this ever becomes shallow again, unshallow once:

```sh
git fetch --unshallow upstream
```

That downloads upstream's full history one time.

Then fetch the branch:

```sh
git fetch upstream main
```

## Rebase the fork onto upstream

```sh
git rebase upstream/main
```

- Conflicts will almost certainly be in `features/update.rs`, `session/mod.rs`
  or `shell/prefs.rs` if upstream reworks the update code. Re-apply the intent,
  not the old lines: `updates.check` gates launcher releases, `updates.importer`
  gates the importer check, the update bar shows when either is on and the
  build runs from a release.
- If upstream moves a file again, git reports a modify/delete conflict on the
  old path. Delete it, then put the change wherever the surrounding code lives
  now (see the table above), guided by `git grep -n update_check`.
- Abort and start over at any point:

  ```sh
  git rebase --abort
  ```

- Prefer `rebase` over `merge` here: it keeps the fork at "upstream plus your
  commits", which is what makes the next sync a fast-forward for everything but
  your own changes.

### When the rebase is more conflict than sync

A large upstream restructure can turn the rebase into a rewrite (1.10.53 moved
the whole update and entitlement code). The clean way through is to start from
upstream and re-apply the switch:

```sh
git tag -f pre-sync-<version> main
git reset --hard upstream/main
# edit the new locations listed above, then
git add -A
git commit -m "feat(launcher): give the Simplified Importer its own update switch"
```

This is a squash of the fork's own commits onto upstream, which is fine: the
fork's history before upstream's tip carries no information upstream does not
already have.

Confirm only your files differ:

```sh
git diff --stat upstream/main HEAD
```

Expect your files and nothing else - with upstream 1.13.44 that is 11 entries:

- the feature: `packages/core/src/session/mod.rs`, `session/tests.rs`,
  `apps/launcher/src/features/update.rs`, `apps/launcher/src/shell/prefs.rs`,
  `apps/launcher/src/shell/reload.rs`, `docs/reference/cli.md`
- `.github/workflows/build-windows.yml` as an **addition** (upstream has no
  manual Windows build) and `SYNCING.md`
- `.github/workflows/ci.yml` and `pages.yml` as **deletions** (you deleted them)
- `packages/core/src/game_folder/entitlement.rs` (your own edit, not part of
  this feature)

If upstream appears in that list, the rebase kept an upstream file's old
version — stop and inspect it before pushing.

## Push

The rebase rewrites `main`, so the push is forced. Fetch first, or the lease
check reports `stale info`:

```sh
git fetch origin main
git push --force-with-lease origin main
```

Never force-push `upstream` — it is read-only for you.

If you push through a token URL instead of the `origin` remote, `--force-with-lease`
has no tracking information and is rejected; name the old tip explicitly:

```sh
git push --force-with-lease=main:<old-origin-main-sha> <url> main:main
```

## Rebuild and reinstall

Pushing to `main` runs nothing here: this fork deleted `ci.yml` and `pages.yml`,
so only the manual Windows build is left — **Build Windows binaries** →
**Run workflow** on `main`, or:

```sh
curl -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Accept: application/vnd.github+json" \
  https://api.github.com/repos/olivia-hye/SwoftyLauncher/actions/workflows/build-windows.yml/dispatches \
  -d '{"ref":"main"}'
```

Then, with the launcher closed, install the official release zip for the same
version into the install root (merge it in: `bin/`, `loader/`, `dxc/`,
`cores/`, `native/f1_manager_24/`; back up the install root and the data
folder first), and replace the two binaries from the `windows-binaries`
artifact:

```
<install>\bin\swofty.exe
<install>\bin\swofty-launcher.exe
```

The build bakes in the log and usage addresses. It does **not** set
`SWOFTY_ADS_URL`, so fork builds show no ads (upstream's code leaves them out
when that variable is missing). Leave `loader\`, `dxc\`, `cores\`,
`native\`, and `bin\swofty-ui.exe` from the official zip alone: only
`swofty.exe` and `swofty-launcher.exe` are produced here. If the release notes
mention a new loader or UI, install the official release zip first and then
overlay these two files, as above.

## Restore your local changes

```sh
git stash pop
```

If `config.json` lives in a data folder outside the repo (for example
`W:\SteamLibrary\steamapps\common\Swofty\config.json`), a sync does not touch
it. But upstream can raise `DATA_VERSION` (`packages/core/src/store/mod.rs`),
which migrates the data folder on first start — back the data folder up before
running a newly built launcher.
