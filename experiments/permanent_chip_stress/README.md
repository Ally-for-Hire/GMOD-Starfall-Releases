# Permanent-chip stress fleet

This folder contains reusable stress fixtures for chips intended to remain spawned on a vehicle
or battlefield contraption. They deliberately exercise input churn, large arrays, long strings,
vectors, angles, entity references, and a bounded high-frequency update cadence.

## Fixtures

- `permanent_chip_stress_driver.txt` emits changing values every 15 ms by default. Wire its outputs
  to the inputs of one permanent chip under test. `ArraySize` is clamped to 512 and also scales the
  string payload to 4,096 characters at that maximum; `Interval` is clamped to 1-250 ms so the
  fixture itself cannot create an unbounded loop. `driver_max_inputs.json` contains the reproducible
  maximum-integrity controls.
- `permanent_chip_stress_sink.txt` consumes the same value set and reports sample count, observed
  array length/checksum, string length, entity validity, vector magnitude, and its own quota values.
  `sink_max_expectations.json` lists the minimum outputs for a valid 512-element integrity run.
- `permanent_chip_hook_stress.txt` is a co-spawned hook/timer fanout fixture. It runs up to eight
  `think` handlers and four timers with bounded arithmetic work, then yields when it reaches 70% of
  its own quota. Its counters show actual hook calls, timer calls, completed units, and quota skips.
  `heavy_hook_inputs.json` lists the reproducible maximum-control settings;
  `hook_expectations.json` lists the minimum activity counters for a valid run.
- `permanent_chip_client_stress.txt` is a zero-wire client fixture with bounded `think` arithmetic,
  192 HUD draw calls per frame, and a 512-draw burst every 120 frames. It never enables its own HUD;
  enable it through normal Starfall HUD activation so the test preserves production HUD semantics.

## Test cases

Run each permanent chip through these cases one target at a time. Wire the driver outputs only to
matching target inputs; keep the target and any quota monitor separate from the stress fixture so
their costs remain distinguishable.

1. Idle: driver disabled; confirm the target settles and does not retain a hot timer/hook path.
2. Normal spam: `Enable=1`, `Interval=0.015`, `ArraySize=256`.
3. Maximum integrity: `ArraySize=512` for at least 60 seconds; this emits a 512-element array and
   a 4,096-character string, matching `sink_max_expectations.json`.
4. Slow/fast edges: repeat at `Interval=0.001` and `Interval=0.250`.
5. Rewire churn: disconnect/reconnect the target inputs while the driver is running.
6. Hook contention: spawn `permanent_chip_hook_stress.txt` beside the target. Start with its
   defaults, then raise `ThinkHooks`, `TimerHooks`, and `WorkUnits` independently while watching
   both chips' profiler rows. A nonzero `SkippedCalls` means the fixture reached its safe cap; it is
   not evidence that the target itself is safe.
7. Fleet: run several target chips together only after each isolated case is clean.
8. Client/HUD: activate the client fixture normally, establish an unimpeded baseline, then repeat
   with isolated client-frame, server-frame, and network-receive pressure before combining them.
   Record measured-window target render-callback executions, both realm quota limits, frame p95/p99/max, and
   1% low FPS.

For a chip with diagnostic outputs, compare its final scalar outputs to the shipped expectation JSON
instead of treating an error-free console as success. A case fails when no compatible input updates
arrive, a Wire/Starfall error occurs, the actual quota limit is unavailable, a required output does
not progress, or a launched test process cannot be confirmed stopped. Never retain failed or partial
runs as benchmark history.

For automated driver/sink validation, co-spawn `permanent_chip_stress_driver.txt`, apply
`driver_max_inputs.json`, and bridge its same-name, same-type outputs into
`permanent_chip_stress_sink.txt` on each server `Think`. Require nonzero compatible targets and
updates, zero bridge errors, and every threshold in `sink_max_expectations.json`. This exercises the
shipped producer values rather than substituting a separately generated payload.

## Source lag simulation

Use [source_lag_profiles.md](source_lag_profiles.md) for the separate network, server-frame, and
client-render test axes. Native `net_fakelag`/`net_fakejitter`/`net_fakeloss` are useful private
test controls for incoming Source data, including loopback. They are not a full bidirectional WAN
emulator; use a traffic filter/emulator on separate client and server endpoints for asymmetric delay,
upload limits, burst loss, duplication, or reordering.

Use a separate Starfall quota monitor wired to the processor under test and record the target's
`getQuotaAverage()` and `getQuotaMax()` values. Report tail mean and CI95 only for a stable/usable
window; report p50, p95, and max for bursty/drifting workloads. The sink's `Quota*Us` outputs are
diagnostic only; the monitored target processor is the source of truth.

For client cases, use baseline, moderate/harsh receive impairment, server pressure, and client hitch
independently before combining them. The report must contain both realm rows, real quota limits,
registered hooks, measured-window target render-callback execution counts, active HUD state, continuous
frametime percentiles, 1%/0.1% low FPS, and confirmed cleanup of every launched process. Registered
hook names and nonzero Think quota do not prove a HUD callback executed.

## Acceptance bands

The existing Starfall budget remains the default: under 100 us is ideal, under 200 us is low
impact, under 400 us is the complete-vehicle medium budget, and over 500 us is acceptable only for
short loading/build bursts. A stress case fails if the target errors, stops updating, grows without
bound, or causes sustained quota over its agreed band. A single max-array spike is not a failure by
itself; sustained p95/max and the target's error state matter.

The hook fixture is deliberately not a production-budget example. Its maximum profile is designed
to consume a large bounded share of its own quota and report skipped calls, creating repeatable
contention without intentionally crashing the processor.
