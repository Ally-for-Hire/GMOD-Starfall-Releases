# Source lag profiles

## What each layer proves

Source network lag, server frame stalls, and client render stalls are separate failure modes. Run
them separately before combining them, or a bad result cannot be assigned to a root cause.

1. Native Source receive impairment validates prediction, interpolation, stale snapshots, and
   client handling of delayed/lost server updates.
2. The hook-stress fixture validates how a target behaves while server-side Starfall work competes
   for tick time.
3. A directional packet emulator validates delayed client commands, asymmetric links, rate limits,
   burst loss, duplication, and reordering. This is the closest practical match to a real WAN.
4. A client-render test validates HUD/render degradation. It cannot be proven with a headless server.

## Native private-server baseline

These Source/GMod controls are cheat-protected; use them only on a private test server. Start with
the target, stress driver, hook stress fixture, and a separate Starfall quota monitor. Turn on the
net graph before adding impairment:

```text
sv_cheats 1
net_graph 4
net_graphshowlatency 1
net_graphshowinterp 1
net_fakelag 75
net_fakejitter 15
net_fakeloss 1
```

`net_fakelag` delays incoming data, including loopback, by milliseconds. `net_fakeloss` is a percent
(negative values request a deterministic one-in-N drop). `net_fakejitter` varies fake-lag timing;
the exposed GMod description does not document its distribution, so record the net graph and treat
the visible latency spread as the actual calibration. Reset each after a case with `net_fakelag 0`,
`net_fakejitter 0`, and `net_fakeloss 0`.

This is intentionally a receive-path test: it does not give a reliable symmetric round-trip model or
delay outgoing client commands. Use it to expose client prediction/interpolation and stale
server-to-client data failures, not to claim full WAN coverage.

## Reproducible profile definitions

Apply native receive controls independently at the client and server. Keep server-frame stalls and
client render-thread CPU hitches as separate axes so each failure has one likely cause.

The receive profiles set incoming impairment at both endpoints: moderate is 75 ms delay, 10 ms
jitter, and 1% loss per direction; harsh is 200/30/3 per direction. Because each value is incoming
one-way delay, applying it at both endpoints approximately doubles the configured delay in the RTT.
Set each endpoint explicitly when asymmetry matters.

`server-pressure` stalls the server for 18 ms every four ticks. `client-hitch` stalls the client
render thread for 12 ms every 30 frames. These are deterministic CPU contention probes, not GPU
timers and not packet-emulator substitutes. The report records actual endpoint cvar values, client
ping, server frametime, client frametime p95/p99/max, 1%/0.1% low FPS, registered Starfall hooks,
and both realm quota rows so each failure can be attributed.

The frame meters use wall-clock `SysTime()` deltas on every server `Think` and client `PostRender`.
Do not estimate frame pacing by sampling `FrameTime()` at the quota sampler's 10 Hz cadence:
`FrameTime()` is game-time based and a low-rate observer misses short hitches. The client also logs
`engine.ServerFrameTime()` as its view of server health, but the dedicated-server `Think` meter is
the direct server cadence record for the run.

A requested 1 ms Starfall timer is still serviced by Source's simulation cadence in ordinary use;
it is a fastest-setting edge case, not proof of a true 1000 Hz workload. Likewise, the injected
client hitch measures main/render-thread CPU resilience, not GPU saturation. Use a deliberately
expensive render fixture plus an external GPU frame profiler when GPU-bound behavior itself matters.

## Directional WAN baseline

For realistic bidirectional impairment, place the test client and dedicated server on separate
endpoints and impair each direction independently. On Windows, Clumsy uses WinDivert to delay, drop,
throttle, duplicate, and reorder packets system-wide, including localhost; restrict its filter to the
test server traffic so it does not affect unrelated applications. On a Linux router, VM bridge, or
server endpoint, `tc netem` supports delay distribution, correlated/burst loss, duplication,
reordering, and rate limits. Apply it to both directions when modeling RTT.

Example Linux egress profile, to be paired with a corresponding ingress/reverse-direction policy:

```text
tc qdisc replace dev eth0 root netem delay 60ms 15ms distribution normal loss 1% 25% rate 5mbit
```

That profile has 60 ms base one-way delay, 15 ms variation, 1% loss correlated at 25%, and a 5 Mbit
rate cap. It is a starting point, not a universal player profile. Keep the random seed/profile and
the direction in the report so a failure can be reproduced.

Native fake lag remains the reproducible first gate when the test runner resets it and records the
actual cvar state at both endpoints. Use Clumsy or `tc netem` for the final realism gate when the
claim depends on upload saturation, asymmetric command delay, burst/correlated loss, duplication,
or reordering; those effects are outside the native incoming-only controls.

## Recommended case ladder

1. Baseline: no impairment, normal driver spam, target-isolated profiler.
2. Native moderate: 75 ms fake receive lag, small jitter, 1% loss.
3. Native harsh: 200 ms fake receive lag, visible jitter, 2-3% loss.
4. Server pressure: baseline network plus hook stress; increase one hook/timer/work control at a time.
5. WAN asymmetric: 40/120 ms directional delay, 0.5/2% directional loss, and a constrained upload.
6. Burst loss: a correlated-loss profile rather than a larger independent-loss percentage.
7. Combined: only after the target passes each single-axis case; record net graph and target quota
   p50/p95/max alongside functional errors or stale-state symptoms.

## Sources

- Facepunch GMod Wiki, `ConVars In Garrysmod` - current `net_fakelag`, `net_fakejitter`,
  `net_fakeloss`, `net_graph`, and loopback controls.
- Facepunch GMod Wiki, `Prediction` - prediction demonstration using `net_fakelag`.
- Facepunch GMod Wiki, `engine.TickInterval`, `engine.ServerFrameTime`, `FrameTime`, `GM:Tick`, and
  `GM:PostRender` - tick cadence and the timing surfaces used by the automated meters.
- `jagt/clumsy` README - Windows WinDivert-based packet impairment capabilities.
- `tc-netem(8)` - Linux directional network emulation and correlated-loss model.
