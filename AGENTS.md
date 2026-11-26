# AGENTS.md — truck-gps

A parametric Garmin OTR620 mount for the upper cubby of a **2022 Volvo VNL 860**, with electronics, printed on an Ender-3 Neo (220 × 220 mm bed). Work proceeds as versioned STL checkpoints in `src/stl/vX.Y/` with caliper fit-test coupons before any full print.

## Shared context

Read the shared agent context first: `soul.md` and `memory.md` (especially §8) in the [agents repo](https://github.com/nuniesmith/agents).

## Standing state

- **Current checkpoint: v0.6 caliper fit tests.** Jordan's confirmed measurements are authoritative: **170 mm clear inside width, 98 mm front height, 80 mm height below the rear notch** (cased AirPods 64 × 49 × 24 mm). Design to those numbers, not to the nominal cubby size.
- The v0.5 full insert and rear electronics layout **need revision** — its fan and carrier exceed the confirmed rear height. v0.5 is archived as the electronics prototype reference.
- Control plan is **Pico first, Linux Zero later** (supersedes the earlier Zero-only plan). `src/pi/` is a simulation-only Python package — no live GPIO, firmware, power or telemetry. Don't describe it as working hardware.
- Nothing prints without Jordan's word for that print (standing rule, 2026-11-17 — see memory.md §8).
- Note: Jordan has a new Volvo coming at some point; fit is specific to the 2022 cab. Flag it before investing in a redesign.
