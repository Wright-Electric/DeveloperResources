# Fixes on this fork, waiting to go upstream

This branch holds notes only. It shares no history with `main` and is never merged or proposed upstream: the fixes
themselves are on the branches named below. Written 2026-12-23.

## Where things are

- **This fork:** `wright-integration` (f84f43e) is upstream `main` (cbbccf6) with PR #32, #38 and #39 and the five fixes
  below. Our product pins it.
- **Upstream**, OpenDDS/DeveloperResources, on 2026-12-23: #32 (open since 2026-10-26), #38 and #39 (since 2026-12-14) are
  open, from this fork, not reviewed yet. Also open there: #34 and #37.
- **Decided 2026-12-23:** the open pull requests first. The five fixes wait on branches of their own here, ready.

## When to open them

1. **The trigger:** the open pull requests are being reviewed: a review, a comment or a merge on #32, #38 or #39, or an
   answer to an issue. Until then, at most a polite reminder on #32 (mid-January).
2. **The order**, the smallest and safest first. One issue each, then its pull request with "Fixes #N":
   1. TimerHandler: the delete order (a crash at shutdown)
   2. TimerHandler: a timeout for an unknown timer (a null pointer)
   3. Handshaking after `delete_all_entities()`
   4. ControllerSelector: NoControllers. Its branch sits on #39's: open it once #39 is merged (rebased onto `main` then),
      or offer it as part of #39 if #39 is being reviewed and that is welcome.
   5. Handshaking: the ownership strength. A small new API: the issue first, so that the maintainers can shape it, then the
      pull request.
3. **The pace:** one or two at a time; the next once the last has had attention.
4. **Before each pull request:** rebase the branch onto upstream `main` as it is then and build the TMS project (upstream's
   CI builds it on Linux, Windows and macOS). The commit message serves as the description, with "Fixes #N" added.
5. **Once upstream has them:** move our pin back towards upstream `main`; this fork keeps only what upstream does not have.

## The five

Each branch is at https://github.com/Wright-Electric/DeveloperResources/tree/<branch>. Each was compiled on 2026-12-23
(every `common/*.cpp`, g++ 13, OpenDDS c33f4af6bd, `-Wall -Wextra`: no error, no warning, as upstream `main`), and the same
code has run in our tests on `wright-integration`.

### 1. `fix/timer-handler-delete-order`

Commit d5b2e5b, on `main` (cbbccf6); `common/TimerHandler.h`, 3 lines.

**Issue title:** TimerHandler deletes its timer queue before the reactor that uses it

> A TimerHandler constructed without a reactor creates its own `ACE_Reactor`, with an `ACE_Timer_Hash` as its timer queue
> (`own_reactor_`). Its destructor deletes `timer_queue_` first, then `reactor_`. Deleting the reactor closes the timer queue
> it was given, so it calls into the queue that was just deleted (a use after free), which can crash the program as it
> shuts down.
>
> The fix deletes the reactor first, then the timer queue. It is on a branch of our fork,
> `Wright-Electric/DeveloperResources:fix/timer-handler-delete-order`; I can open a pull request whenever you like.

### 2. `fix/timer-handler-unknown-timer`

Commit 009a38a, on `main` (cbbccf6); `common/TimerHandler.h`, 1 line.

**Issue title:** TimerHandler::handle_timeout goes on with a null timer for a key it does not know

> `handle_timeout()` called with a key that has no active timer (a timer cancelled just as it came due) logs "timer key ...
> does NOT exist", then goes on: `active_timers_[key]` inserts an empty entry for that key, and the empty timer is handed to
> `any_timer_fired()` (a null pointer).
>
> The fix returns after the warning. It is on `Wright-Electric/DeveloperResources:fix/timer-handler-unknown-timer`; I can
> open a pull request whenever you like.

### 3. `fix/handshaking-deleted-entities`

Commit 8756d68, on `main` (cbbccf6); `common/Handshaking.cpp`, 6 lines.

**Issue title:** Handshaking keeps using its topics, writers and heartbeats after delete_all_entities()

> `Handshaking::delete_all_entities()` deletes the participant but keeps the topics and data writers made in it, and the
> heartbeats keep running. A later `create_publishers()` or `create_subscribers()` then uses a null participant, and each
> heartbeat is written with a deleted data writer.
>
> The fix stops the heartbeats and drops those references: each is refused until `join_domain()` and `create_publishers()`
> make them again. It is on `Wright-Electric/DeveloperResources:fix/handshaking-deleted-entities`; I can open a pull request
> whenever you like.

### 4. `feature/handshaking-ownership-strength`

Commit c518c50, on `main` (cbbccf6); `common/Handshaking.h` and `.cpp`, 19 lines.

**Issue title:** Handshaking: a way to set OWNERSHIP_STRENGTH, so that a device restarted with the same identity is heard

> Every TMS topic has EXCLUSIVE ownership, and the QoS profiles give every writer a strength of 1. A device whose power is cut
> does not leave DDS: its peers count its old participant as present until the lease is over (300 s by default), and that
> participant's writers keep owning the device's DeviceInfo and Heartbeat instances. When the device is back with the same
> identity, as a new participant, its peers drop what it sends: its Heartbeats until the old one has missed its deadline,
> and its DeviceInfo, which is sent once, for good.
>
> Proposal: `Handshaking::set_ownership_strength()`, called before `create_publishers()`, gives the two data writers another
> strength. A device that uses a greater one at each start (a start counter, say) is heard at once. The strength is not
> matched between writers and readers, so every peer still matches. A change that does this is on
> `Wright-Electric/DeveloperResources:feature/handshaking-ownership-strength`; I am happy to shape the API as you prefer
> before opening a pull request.

### 5. `fix/controller-selector-no-controllers`

Commit 9c0b783, on #39's branch `fix/controller-selector-heartbeats` (c928641), which it needs; `common/ControllerSelector.h`
and `.cpp`, 10 lines in, 22 out.

**Issue title:** ControllerSelector does not report NoControllers after some losses

> NoControllers is started in one place only, when the selected controller misses its heartbeat deadline, and only if no
> other controller was heard in the 3 s before; any known controller's heartbeat cancels it for good. So a device never
> reports that no controller is heard:
>
> - when a backup is lost together with the selected controller and its last heartbeat came a moment after the selected
>   one's: about half the time when the network goes;
> - when one late heartbeat arrives after the last controller was lost (a fading radio link): it cancels NoControllers, and
>   is too old to be selected on 3 s later;
> - when a controller is heard, but never long enough to be selected.
>
> The fix: each heartbeat from any known controller puts NoControllers off until a heartbeat deadline and
> `no_controllers_delay` (3 s and 10 s) after it. It fires once, 13 s after the last heartbeat of any of them, as it did for a
> device that loses its only controller. It builds on #39; it is on
> `Wright-Electric/DeveloperResources:fix/controller-selector-no-controllers`. Related, but a different problem: #35.
