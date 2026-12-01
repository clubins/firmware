# ADR 0001: Architecture decision — v5-hsm is the firmware architecture

- **Status:** Accepted
- **Date:** 2026-12-01
- **Decides:** Which of the eight parallel architecture variants becomes the single firmware architecture going forward.
- **Supersedes:** The original 17-PR build DAG (`docs/plan/build-dag.md`) as the execution plan. The DAG assumed one root crate (`hardware-firmware/`) built PR by PR; instead, an eight-way architecture tournament was run and its scaffolds and capability waves merged under `variants/`. The DAG document remains as historical context and no longer reflects the actual plan.

## Context

The full-feature-flagged build spec (`docs/spec/clubins-firmware-full-feature-flagged-build-spec.html`) defines 15 public capability flags, 7 sensor families, HTTP+MQTT transports, mTLS, OTA, BLE provisioning and deep sleep. Rather than committing to one architecture up front, eight parallel variants of the same 15-flag spec were built and merged as scaffolds under `variants/` (5 Rust crates) and `variants-c/` (2 ESP-IDF trees). Until now, no document selected a winner, so every further capability PR would have multiplied the work across five live Rust candidates.

All five Rust variants declare the identical 15 public flags plus 5 plumbing flags (default `["sensor-decibel","transport-http","ops-status"]`; `driver-i2c/uart/gpio`, `net-wifi`, `proto-v2` as internal flags), verified in each `variants/*/Cargo.toml [features]`. The choice is therefore about architecture and maturity, not feature coverage.

## Evidence (measured on `main` @ 54f2185, 2026-12-01)

Reifegrad per Rust variant (test counts = `#[test]` occurrences in `tests/` + `src/`; stub counts = occurrences of "stub" in `src/`):

| Variant | PR (scaffold) | Tests | Stubs | Real driver families | Real capability PRs merged |
|---|---|---|---|---|---|
| v3 embassy-async | #2 (merged) | 125 | ~0 | 5/7 (BME280, SHT4x, SCD4x, PMS5003, PIR) | Event channels + session sequencing (#12), 3-tier config (#19), sensor task framework (#24), async I2C drivers (#28), UART/GPIO PMS5003+PIR (#32) |
| **v5 HSM** | **#5 (merged)** | **169** | 161 sites | **6/7 (BME280, SHT4x, SCD4x, PMS5003, BH1750, PIR; decibel stubbed)** | Measurement model + HTTP JSON codec (#11), config (#16), dispatcher contract (#20), BME280/SHT4x (#25), SCD4x/PMS5003 (#29), BH1750/PIR (#30) |
| v6 dataflow | #8 (merged) | 135 | ~0 | 0/7 (all 7 sensor files are placeholders; BME280/SHT4x pending in open PR #27) | DMA handoff mechanism (#22), codec (#13), config (#17) |
| v7 dual-core | #9 (merged) | 48 | 137 sites | 0/7 | Scaffold + boundary/mailbox only; no task PRs |
| v8 declarative | #7 (merged) | 131 | ~0 | 2/7 (BME280, SHT4x) | Engine/runtime (#26), config (#15), codec (#10), BME280/SHT4x over bus seam (#31) |

ESP-IDF variants (`variants-c/flags` from PR #6, `variants-c/workspace` from PR #23) are C-side reference builds; they are not candidates for the Rust firmware architecture and stay archived as tournament evidence.

Cross-variant gaps on `main` (true for every variant): `sensor-decibel` DSP, all transports (HTTP client, MQTT, mTLS), Wi-Fi/SNTP, ops-status, OTA, BLE provisioning and deep sleep are stubs or documented gaps everywhere. What exists everywhere is the contract foundation: codecs with golden-fixture tests against the Go ingest structs, layered config, and the 15-flag scaffold with flag-matrix CI checks.

## Decision

**v5-hsm (hierarchical state machines, event-driven) is the firmware architecture.** All future feature PRs target `variants/v5-hsm/`.

Rationale, ranked by the evidence above:

1. **Driver coverage:** 6 of 7 sensor families are real, tested code — more than any other variant (v3: 5/7, v8: 2/7, v6: 0/7 pending PR #27, v7: 0/7).
2. **Test mass:** 169 host tests, the largest suite of any variant.
3. **Contract completeness:** measurement model, HTTP JSON codec, layered config and the dispatcher contract are all implemented and tested — the same contract foundation every variant shares, but here it is integrated with the most drivers.
4. **Known debt is explicit:** the 161 stub sites (decibel DSP, all transports, ops) are concentrated in `src/stubkit.rs` two-state machines and clearly marked — a bounded, well-understood backlog rather than hidden gaps.

The price of v5: its event-driven HSM style is less idiomatic for modern esp-rs async work than v3's Embassy approach. If a future capability (notably deep sleep or Wi-Fi reconnection flows) fights the HSM model, the escape hatch is to adopt v3's async device layer (`variants/embassy-async/src/device/`) behind v5's driver traits — a targeted port, not a re-architecture. That tradeoff is accepted for now; reversing this decision later would cost the accumulated v5 driver and test investment.

## Consequences

- **Winner:** `variants/v5-hsm/` is the single architecture. New capability PRs land there, in the order: `transport-http` (Wi-Fi STA + HTTPS-POST + backoff + offline buffer; the codec and golden tests are reusable), `sensor-decibel` DSP (per `implementation_notes/decibel.md`), missing drivers (BH1750 is already done; decibel is the flagship gap), `ops-status` (heartbeat + boot lifecycle, required by both contracts and always-on per spec), then `transport-mqtt` (v2 protobuf + conformance fixtures), `transport-mtls`, `ota`, `provisioning`, `deep-sleep`, `logging-defmt`, and a final flag-matrix verification PR (DAG PR #17 scope).
- **Losers archived as tournament evidence:** v3, v6, v7, v8 stay under `variants/` read-only, referenced by this ADR as comparison material. No further feature work targets them. The two ESP-IDF trees under `variants-c/` are archived the same way. A follow-up cleanup PR may remove them (and their CI workflows) once this decision is confirmed; that removal is deliberately not part of this ADR.
- **Open scaffold PRs resolve against this ADR:** PR #1 (original root-crate scaffold, superseded — no merged variant uses `hardware-firmware/`), PR #3 (v4 cyclic executive, never merged, no capability PRs) and PR #4 (v2 workspace crate, never merged, no capability PRs) are closed with a reference to this document.
- **PR #27 (v6 drivers) is not closed by this decision** — it is unreviewable until a `ci-v6` workflow exists on `main` (v2, v4, v6, v7 have no CI; PR #27 shows no checks). Adding that workflow is the next step before PR #27 is judged on its merits.
- **Docs debt:** `README.md` and `docs/plan/build-dag.md` still describe the 17-PR DAG as the plan; a follow-up docs PR should align them with this ADR.

## References

- Spec: `docs/spec/clubins-firmware-full-feature-flagged-build-spec.html`
- Original plan: `docs/plan/build-dag.md`
- Audit with the full variant comparison: project artifact "Audit: clubins/firmware — DAG-Stand, Scaffolds, Lücken" (art_d0UZqPQG)
- Open PRs at decision time: #1 (superseded root crate), #3 (v4 scaffold), #4 (v2 scaffold), #27 (v6 drivers, awaiting ci-v6)
