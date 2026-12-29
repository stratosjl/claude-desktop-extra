# Windows build: decisions and handover

For whoever picks up this fork next, person or Claude session. State as of 2026-12-29. How the build works: [windows.md](windows.md). Working rules: [CLAUDE.md](../CLAUDE.md).

## State on 2026-12-29

- **Released:** [windows-v19.39161.8](https://github.com/stratosjl/claude-desktop-extra/releases/tag/windows-v19.39161.8), x64 and arm64, built from `41b897f`. It is Anthropic's current Windows version.
- **Sync:** master contains all of upstream (v20.3155.2) and changes no upstream file.
- **Checks:** the last [Upstream Sync run](https://github.com/stratosjl/claude-desktop-extra/actions/runs/52487571046) synced, built, booted both packages on Windows and published. No issues or pull requests were open.
- **Version gap:** Linux is on 20.3155.2 while Windows is on 19.39161.8. Anthropic took Windows back from 20.3155.1, so the patches have to match both.

## What runs by itself

| What | When | Does |
|---|---|---|
| Upstream Sync (`upstream-sync.yml`) | every 6 hours | syncs master, builds, boots and publishes when something moved; opens the issue "Automatic update failed" when it fails |
| "Weekly upstream and build review" (a scheduled task on the owner's Claude account) | Mondays 14:23 Athens time | a new Claude session checks the sync and the builds, repairs what broke, merges and publishes its own fixes once they are green |

Switched off in this repository's Actions settings: **Version Check** and **Weekly install test**. Both are for the Linux packages, which this fork does not publish.

## Decisions

"Owner" is the owner's own choice. "Session" was decided while doing the work, for the reason given.

### Scope and delivery

| Date | Decision | By | Why |
|---|---|---|---|
| 2026-10-23 | A portable zip built by CI, for Windows 11 | Owner | no installer or store package to maintain |
| 2026-10-23 | Start with custom models and profiles, then port the other upstream extras | Owner | #1, then #3 |
| 2026-10-23 | The app is shipped as `app.zip` inside the download | Session | Explorer hit Windows' 260-character path limit |
| 2026-10-23 | No code signing for now | Session proposed, owner agreed | it costs money, only partly helps, and puts the signer's name on a modified Anthropic app |
| 2026-10-23 | Offer Windows fixes to upstream | Owner | upstream took patrickjaja/claude-desktop-extra#295 and #296 |
| 2026-11-16 | Add the Jira tracker and the archive delay; leave out "Escape stops Computer Use" | Session | the zip ships no Computer Use bridges (#15) |
| 2026-12-28 | Remove Panel tabs and Diff view modes | Session | upstream deleted both patches (patrickjaja/claude-desktop-extra#406, #407) |

### Automation

| Date | Decision | By | Why |
|---|---|---|---|
| 2026-10-23 | Never edit upstream files; keep the edits in an overlay applied at build time | Owner | the sync cannot conflict (#2) |
| 2026-10-23 | A plain workflow does the daily work, Claude only repairs; the daily Claude task was removed | Owner | cheaper and predictable |
| 2026-10-23 | `SYNC_TOKEN` secret added | Owner | the default token may not push upstream's workflow changes |
| 2026-10-29 | Sync every 6 hours, and retry while the failure issue is open | Session | Version Check is off, so nothing else notices a new Windows version (#7) |
| 2026-12-20 | CI skips upstream's `test-cu-escape-abort` | Session | Linux-only and unreliable on these runners (#24) |
| 2026-12-28 | Custom models accept the older and the newer code shape, exactly one match | Session | Windows went back to 19.39161.8 (#28) |
| 2026-12-29 | The overlay test compares changes, not line positions | Session | an upstream commit that only moved lines would have stopped the build (#28) |
| 2026-12-29 | Switch off Weekly install test and close #27 | Owner | it can never pass on this fork |
| 2026-12-29 | The weekly review starts a new session each time | Session | tied to one thread, it would have stopped when that thread was closed |
| 2026-12-29 | Merge #25 by Peetso, with two test corrections (#29) | Owner | the installer survives a helper or file still in use |

### The weekly review's authority

Set by the owner on 2026-12-28 and 2026-12-29:

- It repairs problems without asking, and alerts the owner only when something needs them.
- It **may** merge and publish its own fixes when build and smoke test are green on x64 and arm64.
- It **asks first** for pull requests from other people, dropping a feature upstream still ships, repository settings, workflow switches, secrets, and anything else that is not a build fix.
- It never gets a check green by skipping or loosening a test.

## When the build breaks

1. Read the failed job of the Upstream Sync run. The usual cause is that the overlay no longer applies.
2. Re-fit it in a prepared copy (see [CLAUDE.md](../CLAUDE.md)). To carry it over with conflict markers, copy the current sources to a scratch git repository that can read this repository's objects (`.git/objects/info/alternates`), then run `git apply --3way` there. Leave out files upstream deleted with `--exclude`.
3. Run `scripts/windows/build-windows.sh` for both architectures as well. In December the overlay failure hid a second one: custom models no longer matched the Windows bundle.
4. `scripts/tests/windows/test-windows-v19-layout.mjs` also checks the real app when `CDB_WIN_APP` and `CDB_ION_DIST` point to an extracted package.
5. Merge the newest `upstream/master` into the fix branch first, so CI tests what will be published.
6. After the merge, run Upstream Sync on master. It publishes the release and closes the failure issue.

A new Windows harness needs the `+ 8` in the overlay's `run-feature-tests.sh` hunk raised.

## Known limits and open points

- The weekly review's sessions start without this repository until the owner adds it on the scheduled task's page. Not confirmed yet; its first run is on 2027-01-04.
- `Build & Release / check-version` is always red here: the fork has no Linux releases.
- The boot test proves that the app starts and each feature loads. It opens no Code session, so a broken custom-models route would not show; that happened in October.
- PCs with Smart App Control on block the app, because it is not validly signed.
- `SYNC_TOKEN` is a personal access token and may expire. The sync then fails as soon as upstream changes a workflow file. Its expiry date is only visible in the owner's GitHub settings.
- When Windows moves to 20.x, the older custom-models shape in the overlay can go.
- Moving the whole Windows build upstream was discussed in October. This file has no record of an outcome.
