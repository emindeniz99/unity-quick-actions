# CLAUDE.md — rules for AI agents in this repo

This repo **is** the Unity package `com.emindeniz99.quick-actions`
(`package.json` at the root). Human-facing detail lives in
[`CONTRIBUTING.md`](./CONTRIBUTING.md) — read it when you need the *why*. The
rules below are non-negotiable.

## Before you push — always

```bash
tools~/verify.sh        # must end with: VERIFY: PASS
```

It checks `.meta` completeness, compiles the C# in 11 configs against Unity
stubs, runs the NUnit suite, compiles + smoke-tests the Android Java plugin, and
runs three more checks: the frozen device strings
(`tools~/check_frozen_strings.py`), `package.json` / top `CHANGELOG.md` heading /
install-pin coherence (`tools~/release_notes.py`), and the generated Android
icons (`tools~/gen_builtin_icons.py --check` — regenerate, never hand-edit
`Editor/Android/QuickActionsBuiltInIcons.cs`).
`tools~/setup.sh` installs the toolchain once. Never report a change as done on a
red or unrun verify; say what failed.

**Never push to a PR branch while its `unity` workflow run is still pending.**
The `pull_request` `paths` filter is matched against the PR's *whole* diff, not
the pushed commits, so even a docs-only push cancels the in-flight run
(concurrency group per ref) and restarts every Unity job from scratch. Wait for
the run to finish — read its result — then push.

## Unity discipline

- **Every asset needs a committed `.meta`.** After adding/renaming/moving files,
  run `python3 tools~/gen_meta.py` and `git add` the `.meta` next to the asset.
  `verify.sh` fails if it had to generate one.
- **`Samples~/`, `store~/`, `dist~/`** — folders ending in `~` are invisible to
  Unity; the folders themselves get no `.meta`. Everything under `Samples~/`
  (`Demo/`, `AndroidIcons/`) does have `.meta`s, because a sample is copied into
  `Assets/` on import — gen_meta walks that one `~` folder explicitly, and gives
  a `*.androidlib` a single `PluginImporter` `.meta` for the folder and none for
  the files inside it — leave them.
- **Never commit a `.unitypackage`.** It is a build output; `dist~/` is
  gitignored, `tools~/pack_unitypackage.py` produces it, CI attaches it to the
  GitHub Release (first one: `v0.4.0`).
- The package is opt-in behind the `QUICKACTIONS_ENABLED` scripting define, and
  the test assembly is constrained on it plus `UNITY_INCLUDE_TESTS`. A consuming
  project also needs `"testables": ["com.emindeniz99.quick-actions"]` in its
  `Packages/manifest.json` or the tests never show in the Test Runner.
- Quick actions cannot be observed in the Editor, but they **do** work on the
  iOS Simulator — verified on Unity 6.3 / iOS 26.5, where static and
  runtime-added shortcuts appeared on the Simulator home screen and a tap
  cold-launched the app and delivered the id to `Performed`. That run's editor
  patch was never recorded and its exported `Info.plist` was never inspected, so
  it is NOT established which iOS path delivered the tap. The **UIScene** path
  (Unity 2022.3.72f1+ / 6000.0.68f1+ / 6000.3.8f1+, where `Info.plist` names
  `UnityScene` as the scene delegate and Apple stops calling the app-delegate
  quick-action selector) is exercised on the iOS Simulator by CI's
  `ios-simulator-coex` leg on Testbed6 (6000.3.21f1): scene hooks installed on
  `UnityScene` through each of the three routes — the configuration wrapper on a
  fresh install, the restored session on a shadowed relaunch, the notification
  fallback on a shadowed fresh install (all three seen in run 152) — and the
  cold launch item and a warm tap each queued once, through synthetic sends.
  CI's `ios-springboard` job adds the real thing on the
  Simulator: an XCUITest bundle (`tools~/ios-ui`) long-presses the icon on
  SpringBoard's home screen and taps the `daily_reward` row, and run 77
  (2026-09-15) saw that tap cold-start both exports — 2022.3.62f3 / iOS 18.6
  (app-delegate lifecycle) and 6000.3.21f1 / iOS 26.5 (scene manifest) — and
  `daily_reward` reach `Performed` (the testbed's marker file) 35–54 s after
  the touch. Since run 94 (2026-09-16) the job taps a **second** row per leg,
  `runtime_add`, which `QuickActions.Add` published while the app ran (the
  testbed seeds it on request) rather than `Info.plist` baking it: `PASS` on
  both supported legs, 5 s after the tap, with all four rows — three static,
  one runtime — in the one menu SpringBoard opened. Since run 110 (2026-09-18) a
  **third** pass per leg taps `daily_reward` on an app that is already running:
  `PASS` on both supported legs, the id reaching `Performed` **1 s** after the
  tap, with the app's pid identical before and after (2022.3: 28398; unity6:
  32706) — so that tap was a re-entry, not a relaunch. That pid comparison is
  the evidence, not XCUITest's `app.state`: on run 109 the same check asked
  `app.state` instead and got `.runningForeground` on both legs fifteen seconds
  after the Home press, with SpringBoard's home screen covering the app.
  **Warm delivery is therefore established on the Simulator, and only there.**
  The `unity6-xcode27` canary
  used to be the exception: on iOS 27.0 the `runtime_add` id never arrived. The
  2026-10-03 diagnostics showed why: UIKit restored the scene session on that
  relaunch and never asked for a configuration, so the hooks came only from the
  notification fallback, after `UnityScene` had consumed the item. The package
  now also installs the hooks from `application.openSessions` in
  `didFinishLaunching` (route `session`). Run 152 (2026-12-22, a
  `workflow_dispatch` on the fix branch) passed all three taps on that canary —
  Xcode 27.1, iOS **27.2** simulator, `runtime_add` 11 s after the tap in a
  process that logged `via session`. That is one run, on 27.2 rather than the
  27.0 that failed. Still never on a device. Say exactly that; do not describe
  device behaviour as verified. (Android has no simulator equivalent. The
  2021.3 line has never had a Simulator run: Unity ships only an x86_64
  simulator runtime there. x86_64-only 2022.3 and Unity 6 exports did run on
  the macOS 15 and 26 runners' simulators — runs 77/78 — though the iOS 27
  simulator refuses them; so "untried", not "impossible".)
  **Physical hardware is partly covered**: Android runs on a Moto G Play 2024 /
  Android 14 confirmed static shortcuts on a cold install, runtime `Add`, the
  static/dynamic id-collision rule, and — 2026-09-17 — a tap on the
  runtime-added `daily` row arriving as `Performed`. That tap did not record
  whether the app had been force-stopped, so **cold and warm are not
  distinguished on hardware**. Any
  iPhone run is still unverified. Do not claim real-device behaviour you did not run;
  the static harness cannot reach it.

## Commits

Conventional Commits, **scope mandatory and area-based**:

```
<type>(<scope>): <subject>
```

- Scopes: `runtime`, `editor`, `ios`, `android`, `tools`, `docs`, `ci`, `tests`,
  `repo`. The old project-name scope `quick-actions-unity` is retired — do not
  use it.
- Types: `feat`, `fix`, `docs`, `refactor`, `perf`, `test`, `chore`, `build`,
  `ci`, `revert`.
- Imperative mood, lowercase subject, no trailing period, header ≤ 72 chars.
- Body only when the diff does not explain *why*. Don't paste tool output.
- One commit = one reason. Split unrelated work into separate commits.
- Breaking change: `!` after the scope **and** a `BREAKING CHANGE:` footer.

Stage explicitly (`git commit --only -m "…" -- <paths>` or `git add <paths>`).
Never `git add -A`. Never `--no-verify`, never `--amend` a pushed commit, never
force-push, unless the owner asks.

## Attribution

Every commit you write carries a trailer naming **the model that actually wrote
it** — the real model/agent id, never a fixed string copied from this file:

```
Co-Authored-By: <the model that wrote it> <noreply@anthropic.com>
```

The same trailer goes on AI-drafted PR bodies and substantive PR comments. Do
**not** add an emoji "Generated with …" footer. Never post a PR, comment, or
push on the owner's behalf without being asked.

## Sub-agents

Sub-agents, workflow agents and review fan-outs never run on the top model
tier — that tier is for the main session only. Judging, refuting and code
review go to the mid tier; mechanical stages (log parsing, fetching, listing,
summarising) to the small tier. The owner pays per token; default to the
cheaper tier whenever the task does not clearly need the stronger one.

## Merging

Always a **real merge commit**: `merge_method: "merge"` / `git merge --no-ff`.
**Never squash. Never rebase-merge.** The per-commit history is the record of
how this package was built; on `main` collapsing it is irreversible. The only
exception is the owner explicitly asking for a squash on one specific PR. Don't
ask "merge or squash?" — the answer is merge.

## Docs

Prefer relative links between files in this repo (`./GETTING_STARTED.md`) so
they resolve on GitHub *and* in the Unity Package Manager — but only between
files that ship together (the `files` list in `package.json`). A link from a
shipped doc to something that does not ship (`~` folders, `.verify/`,
`.github/`, the maintainer docs) is an absolute
`https://github.com/emindeniz99/unity-quick-actions/blob/main/…` URL, so no
package install ever carries a dangling link. Install URL is
`https://github.com/emindeniz99/unity-quick-actions.git` — `package.json` is at
the repo root, so the URL carries no subfolder query suffix. Pin a version with
`#v0.8.0`. Tags are plain semver; `v0.4.0` was the first one.

Don't invent status claims. If a doc asserts something you cannot verify, leave
it as it is rather than "improving" it.
