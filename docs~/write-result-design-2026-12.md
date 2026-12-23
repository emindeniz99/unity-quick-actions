# How should a write report its outcome? (0.9.0 design notes, 2026-12-22)

**Status: undecided.** The owner asked for these notes and will choose later.
Nothing here is implemented. Every line reference is to `main` at `817cab1`.
The analysis read the code; it ran no tool, test or device.

## The question

`QuickActions` writes (`Add`, `AddList`, `Update`, `Remove`, `RemoveById`,
`SetList`, `RemoveAll`) report a `bool` or nothing, plus the
`IsRateLimitingActive` property. Should 0.9.0 tell the caller **why** a write
failed, and how much may break to do it? Breaking changes are acceptable before
1.0.

## The options

| | EVEN SIMPLER | HYBRID (judge's pick) | KISS | KISS + Java reply (runner-up) | FULL |
|---|---|---|---|---|---|
| Return types | `bool` | `bool`; `AddList` and `RemoveAll` become `bool` | `bool` | `bool` | `QuickActionResult` enum; per-item batch result |
| `IsRateLimitingActive` | kept | kept | removed | removed or `[Obsolete]` for one release | removed |
| Reason property | none | none (can be added later, additively) | `LastError` enum | `LastError` enum with honest members | in the return value |
| Java bridge reply | unchanged | unchanged | unchanged | `{status, applied, conflict, capped}` | `{status, applied, removed, cap, conflict}` |
| `SetList` | one write | validate all first, then one write | one write | one write | one write |
| `RemoveAll` | `SetList([])` | `SetList([])` that reuses today's no-read path | `SetList([])` | `SetList([])` without the read | `SetList([])` |
| Re-read after a refused write | yes | **no** (already lazy) | yes | only for user writes | state machine |
| Size (estimate) | ~+150/−100 | ~+180/−100, ~6 files | ~+350/−150, ~10 files | more than KISS (Java + smoke tests) | ~+1600/−800, 15–20 files |
| What breaks | `SetList` rejects input it skipped | the same, plus `void`→`bool` breaks method-group uses such as `AddListener(QuickActions.RemoveAll)` | `IsRateLimitingActive` users; `SetList` behaviour | the same as KISS | every `if (QuickActions.Add(...))`, the bridge interface and its ~14 test fakes, the Java protocol |

KISS, as first proposed: keep `bool`; replace `IsRateLimitingActive` with
`QuickActions.LastError` {None, RateLimited, LimitReached, IdConflict, Invalid,
NotFound, OsError}, set by every write on the main thread; re-read the list once
after any refused write; `SetList` one write, nothing changes if any item is
invalid; `RemoveAll` = `SetList([])`.

FULL, as first proposed: every write returns a ~10-member `QuickActionResult`;
`SetList` returns a per-item batch result; the Java bridge replies with JSON;
two explicit state machines — membership {Unloaded, Synced, Suspect} and
relabel {Current, Due, RetryArmed, GaveUp}.

## What the code says

### 1. Today's C# cannot tell most failures apart

- **Android collapses every write failure into one `null`**: no activity or
  manager (`QuickActionsBridge.java:112-114`), a JSON or `buildShortcut` error
  (`:133`), a rate-limited `addDynamicShortcuts` (`:264-267`), and any
  `RuntimeException`, such as a locked profile (`:270-273`). The C# bridge also
  maps a JNI exception or an unparseable reply to `null`
  (`AndroidQuickActionsBridge.cs:126-138`). So **RateLimited and OsError look
  the same**.
- **A cap trim and an id conflict look the same.** Java filters colliding ids
  (manifest, host dynamic, foreign pinned, `:184-200`), trims to its own budget
  (`:208-216`), and replies with the applied ids only. It knows the cause of
  each drop and discards it, so the facade can only log "cap reached or id
  owned by another publisher" (`QuickActions.cs:586, 644, 786, 792`).
- **A drop is not a refusal.** The push succeeds, `Push()` prunes the dropped
  items and returns `true` (`QuickActions.cs:942` onward). `AddList` is `void`
  and can lose several items for different reasons; one `LastError` value
  cannot describe that mixed result.
- **Below API 25** the bridge returns an empty accepted list
  (`AndroidQuickActionsBridge.cs:119`). A naive `LastError` would read
  LimitReached there. An `Unsupported` member is missing from KISS.
- **iOS writes have no failure channel.** `_QuickActions_SetShortcuts` and
  `_QuickActions_RemoveAll` are `void` (`QuickActions.mm`), the C# bridge
  accepts every item, and the 4-item cap is not enforced. On iOS only None,
  Invalid, NotFound and Duplicate can ever be reported, all computed in C#.

So **a truthful KISS `LastError` needs a Java reply change**, just as FULL does.
Without it, LimitReached and IdConflict merge into one `Dropped`, and
RateLimited can only be guessed by asking `isRateLimitingActive()` after the
`null` (racy).

### 2. The most common `false` is harmless

README's usage sample calls `Add` and `AddList` in `Awake` on every launch and
ignores the result (`README.md:497-505`; also `README.md:82`, `AGENTS.md:72`,
`Examples~/Testbed2022/Assets/Integration/ShortcutSetup.cs:31`). From the
second launch on, `Add` returns `false` only because the id already exists
(`QuickActions.cs:559-563`). The KISS enum has no `AlreadyAdded` member. The
Demo labels every `false` from `Add` "already added"
(`Samples~/Demo/QuickActionsDemo.cs:71`), including throttle, cap and read
failures, and logs "Removed all" after the `void` `RemoveAll` even when it was
refused (`:75-79`). Better samples (use `SetList` at startup) remove most
confusion more cheaply than an enum.

### 3. The real hazard is `SetList`

`SetList` clears, then adds (`QuickActions.cs:685-698`). If the add is refused
the set is left **empty** (test `SetList_WhenTheAddIsRefused`,
`Tests/Editor/QuickActionsApiTests.cs:182`). One write fixes that gap with no
new API. Every option includes it.

### 4. "One write" is still not atomic on Android

Java removes and disables stale shortcuts (`QuickActionsBridge.java:241-242`)
before the add that a rate limit can refuse (`:264`). A refused write can leave
a strict subset of the old set, or an empty one if the old and new ids are
disjoint. Stale-pin disables are not undone. "Nothing changes" holds only for
validation failures caught before the push. A Java guard — check
`isRateLimitingActive()` before any remove when an add will follow — narrows
the window but stays racy, and must not block pure removals (`RemoveById`),
which are never rate limited.

### 5. The eager re-read (KISS item 3) adds risk, not value

- A refused write already sets `_loaded = false`
  (`QuickActions.cs:575, 635, 777, 831`), so the next access re-reads anyway.
- The re-read can find stale labels and push a relabel while still rate
  limited (`QuickActions.cs:136, 176-184`).
- Applied to relabel pushes it **recurses without bound**: refused relabel →
  reload → still stale → relabel → refused. The comment at
  `QuickActions.cs:143-147` already says a relabel refusal must not drop
  `_loaded`. If kept, it must live in one helper used only by user-initiated
  writes, with a test that uses a permanently refusing bridge and stale labels.

### 6. Where `LastError` would be set matters

Writes also happen inside reads: the locale relabel and its retry run from
`EnsureLoaded` (`QuickActions.cs:105-161, 205-213`), reached by `GetAll`,
`IsAdded`, `RequestPin` and `ReportUsed`. If `LastError` were set in `Push`,
those would overwrite it. It must be assigned only at the exit of public write
methods, after any reconcile. `RemoveById` already returns `true` after a
refused write when the id is gone (`:831-838`), which needs a defined
`LastError`. Whether the `Locale` setter counts as a write is open. With the
main-thread rule enforced (`:982-986`), a stale `LastError` needs an `await` or
another write in between — less racy than reading `IsRateLimitingActive` after
the fact.

### 7. `RemoveAll` must keep working without a read

`RemoveAll` needs no successful read today (`QuickActions.cs:850-866`);
`SetList` refuses on an unreadable set (`:680-684`). A literal
`RemoveAll = SetList([])` would make clearing fail where it works now. Java
already treats both alike (`removeAll` calls `replaceOurShortcuts` with an empty
list, which skips the add and so cannot be rate limited, `:345-352`). One
difference: with a null `ShortcutManager`, `removeAll` returns `true` and
`setShortcuts` returns `null`.

### 8. FULL's state machines mostly rename existing state

Membership is `_loaded` + `_loading` (`QuickActions.cs:39-40`); "Suspect"
behaves like "Unloaded" today (both re-read, `_items` kept). Relabel is
`_refreshRetryArmed` (`:50`) plus a local stale count (`:92`); "Current" and
"GaveUp" are indistinguishable today and nothing in the proposal uses the
difference. FULL's JSON reply would be unverified headlessly:
`AndroidQuickActionsBridge` compiles only under `UNITY_ANDROID && !UNITY_EDITOR`
and `JsonUtility` is inert in the stub harness.

### 9. Test and caller impact

- `QuickActionsApiTests.cs`: 77 tests; ~45–52 assertions check a write's `bool`
  directly — all change under FULL. ~14 fake bridges implement
  `IQuickActionsBridge`, so any interface change touches each.
- Tests that change under a one-write, all-or-nothing `SetList`:
  `SetList_ReplacesTheWholeSet` (`:130`, passes a duplicate and an invalid item
  and expects `true`), `SetList_WhenTheClearIsRefused` (`:162`),
  `SetList_WhenTheAddIsRefused` (`:182`); and, if `RemoveAll` routes through
  `SetShortcuts`, `RemoveAll_WhenBridgeReportsFailure` (`:243`) and
  `RemoveAll_WhenBridgeThrows` (`:972`).
- The Java smoke test has 32 `setShortcuts`/`removeAll` call sites, many
  asserting `== null`; FULL's always-non-null reply invalidates most of them.
- In-repo callers that read the `bool`: `QuickActionsDemo.cs:71,73` and the two
  `QuickActionsRuntimeSeeder.cs:62` testbed scripts. FULL breaks them; KISS
  and HYBRID do not.
- `IsRateLimitingActive` shipped in 0.8.0 (2026-09-19; `QuickActions.cs:310`,
  `README.md:554`). Removing it breaks an API about three months old.

### 10. What can be added later without a second break

New enum members, a `LastError` property, a `LastDropped`-style property, the
richer Java reply and any internal state machine. **Enum return types cannot**:
changing `bool` to an enum later breaks every `if (QuickActions.Add(x))` a
second time. If enum returns are ever wanted, 0.9.0 is the time — the signature
alone, without the batch type, state machines or new protocol.

## A caller's view of the failures

| Failure | What a game can do |
|---|---|
| Rate limited, set unreadable, OS error | retry on next foreground or launch |
| Limit reached | drop or reprioritise an item (`MaxShortcutCount`) |
| Id conflict, invalid item | a data bug in the game; `item.IsValid` and the logs already cover it |
| Already added | use `Update` or `SetList` |
| Not found | use `Add` |

At runtime this reduces to **retry later** versus **do not retry**.

## If an enum is added now or later

The judge's suggested members: `None`, `Invalid` (including a duplicate within
one input), `AlreadyAdded`, `NotFound`, `RateLimited` (documented
Android-only), `Dropped` (cap or conflict, until Java says which), `Unavailable`
(replaces `OsError`: failed read or write), `Unsupported` (below API 25).

## The judge's recommendation: HYBRID

1. Keep `bool` returns and `IsRateLimitingActive`.
2. `SetList` validates everything first; any null, invalid or duplicate item
   returns `false` with nothing touched. Then one `Push`, restoring the previous
   list on refusal.
3. `SetList([])` delegates to today's `RemoveAll` path, which needs no
   successful read.
4. `AddList` and `RemoveAll` return `bool`.
5. Drop the eager re-read.
6. README and Demo use `SetList` at startup.

**Given up:** a `false` still mixes "already added", "retry later" and "never";
`AddList` can return `true` while the OS dropped some ids; `SetList` is
all-or-nothing only for bad input (document it, promise no atomicity).

**Runner-up (KISS + Java reply):** pre-1.0 with breaks allowed is the cheapest
time to get diagnostics right. `IsRateLimitingActive` is read after the fact
and cannot explain a cap drop, a conflict or a locked profile. A Java reply of
`{status, applied, conflict, capped}` would let `LastError` tell the truth on
Android. Choose this if users report unexplained `false`s.

The three lenses leaned: caller → EVEN SIMPLER plus `bool` on `AddList` and
`RemoveAll`; platform → KISS surface plus the minimal Java reply and the
rate-limit guard; cost → items 3–5 plus a smaller, honest-only `LastError`,
keeping `IsRateLimitingActive`.

## Questions for the owner

1. Has any user actually needed to know why a write failed?
2. Are enum **return types** wanted before 1.0? (Only now is it a single break.)
3. A duplicate id inside `SetList`: reject the call, or keep skipping it?
4. Should `SetList` return `false` when the OS trims some items? It returns
   `true` today.
5. Is the Java rate-limit guard before removals wanted?
6. Are `bool` returns on `AddList` and `RemoveAll` worth the method-group break?
