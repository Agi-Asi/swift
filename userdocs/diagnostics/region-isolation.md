# Region isolation (RegionIsolation)

## Overview

The Swift compiler uses *region-based isolation* to prevent data races on
values that are not `Sendable`. A *region* is a conservative approximation of
an object graph: values in the same region might be reachable from one another,
so they must not be accessed from more than one concurrency domain at a time.

A region is either non-isolated (disconnected from any actor or task) or
isolated to a single concurrency domain — an actor, a global actor, or the
current task. A region is never isolated to more than one domain at once.
Sending a non-`Sendable` value across an isolation boundary merges regions or
transfers a disconnected region to a new domain. The checker diagnoses
operations that would let the same non-`Sendable` object graph be used from two
domains concurrently.

These errors are an error in the Swift 6 language mode, and a warning under
complete concurrency checking in earlier language modes. The diagnostic
includes a documentation link of the form `[#RegionIsolation]`.

## Common situations

Typical region-isolation errors include:

- Passing or returning a non-`Sendable` value across an isolation boundary,
  for example from an actor-isolated context to a `nonisolated` `async`
  function, or the reverse.
- Using an `inout sending` or `sending` parameter in a way that leaves it
  reachable from the current isolation domain when the caller assumes it can
  be sent elsewhere.
- Returning a non-`Sendable` result from a function whose isolation does not
  match the caller's.

For example, capturing an actor-isolated non-`Sendable` value in a `@MainActor`
closure requires sending that value to the main actor while the actor can still
use it:

```swift
class NS {}

actor A {
    let ns = NS()

    func doThing() -> NS { self.ns }

    func test() async {
        let fn1: @MainActor () async -> Void = { _ = await self.doThing() }
        // error: sending 'self'-isolated value of non-Sendable type 'NS'
        //        risks causing data races [#RegionIsolation]
        _ = fn1
    }
}
```

## How to resolve these errors

Make the transferred type conform to `Sendable` when its state is safe to share.
Otherwise, keep the value in a single isolation domain:

- Perform the work in an isolated method on the actor (or global actor) that
  already protects the value, instead of extracting the value and using it
  elsewhere.
- Isolate the caller and callee to the same actor so the value never leaves
  its domain.
- Use a `sending` parameter or result only when the value is disconnected —
  nothing in the current isolation domain can still reach it after the send.

## Related diagnostic groups

`RegionIsolation` is the parent group for more specific region-based isolation
diagnostics:

- [Sending value risks causing data races (SendingRisksDataRace)](sending-risks-data-race.md)
- [Sending closure risks causing data races (SendingClosureRisksDataRace)](sending-closure-risks-data-race.md)
- [Cross-isolation data race (RegionIsolationCrossIsolationDataRace)](region-isolation-cross-isolation-data-race.md)
- [Region isolation history (RegionIsolationIsolationHistory)](region-isolation-isolation-history.md)
- [Unknown region isolation pattern (RegionIsolationUnknownPattern)](region-isolation-unknown-pattern.md)

See also [Getting non-Sendable values out of actors (NonSendableExitingActor)](getting-non-sendable-values-out-of-actors.md).
