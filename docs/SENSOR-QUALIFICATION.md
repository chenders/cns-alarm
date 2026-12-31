# Sensor qualification protocol

**Status: no passing hardware run.** This is a project bench plan. It complements [PR #1](https://github.com/chenders/cns-alarm/pull/1) and the existing [field evidence checklist](KNOWN-ISSUES.md). It can be used independently of that PR. It does not demonstrate clinical effectiveness.

## Freeze the test before measuring

Assign a run ID. Record the [requirement IDs](HARDWARE-REQUIREMENTS.md), exact components and settings, host commit, fixture and calibration, environment, power state, reference uncertainty, scenarios and repeat count. Version the expected outcomes, matching rule, timeouts, missing-data policy, allowed loss, delay limits and rationale before evaluating the candidate. Missing criteria leave a test **open**. Preserve failures and inconclusive trials.

### Q1. Interface and provenance

Use a compatible optical simulator for probe-level tests and synthetic bytes for parser tests. Verify units, status codes, frame boundaries, malformed frames, counter wrap, duplicate handling and field scaling against independent reference captures. Confirm that SpO₂ and pulse arrive unchanged at detector input. Map all derived signals to their shared physical source.

### Q2. Characterize delay

For SpO₂, use a timestamped optical stimulus. For respiratory rate, use a compatible breathing simulator and a synchronized independent reference for the measured quantity. A digital input injected downstream qualifies only the segment it exercises. Use a common monotonic timebase. Bound trigger and synchronization uncertainty, including the simulator's own delay. Record the following marks per trial.

| Mark | Observable event |
|---|---|
| t0 | Reference stimulus crosses the predefined criterion at the probe |
| t1 | Host receives the complete corresponding frame |
| t2 | First validated detector input meeting the matching criterion becomes available |
| t3 | Detector requests the relevant alarm |
| t4 | Independent instrument observes sound or vibration |

Report t2 − t0 for measurement delay, t2 − t1 for host handling, t3 − t2 for decision and sustain, t4 − t3 for actuation, and t4 − t0 directly for full-path trials. Keep missing marks explicit. If the module hides its estimator, t1 − t0 combines internal averaging, artifact suppression, processing, buffering and UART or BLE delivery. Do not invent separate estimates.

Repeat steps and ramps in both directions at different pulse rates and phases of the reporting cycle. Measure startup, steady-state tracking and reacquisition separately. Repeat under expected host load, motion and reduced perfusion. Report counts, median, p95, observed maximum and uncertainty per condition, plus every invalid response, timeout and missed event. Report denominators even if no usable response arrives. Compare worst observed timing including uncertainty to the agreed budget. A finite test maximum is not a guaranteed bound. Demonstrate how the adapter detects excessive age at runtime, including any undocumented device hold. If it cannot bound age, the reading remains unknown. No successful-only distribution can excuse a failed loss criterion.

Use [Xpod's example ramp](https://www.nonin.com/wp-content/uploads/2018/09/Xpod-Operators-Manual.pdf) as one reproducibility check. [PM100N section 4.7.1](https://media.praxisdienst.com/praxident-prod-public-files/media/3f/35/62/1740922810/134457-nellcor-bedside-spo2-pm100n-covidien-operator-manual-pdf.pdf?ts=1752863766) lists 2–4 seconds fast and 5–7 seconds normal. These response definitions are device-specific. A replay bypassing the probe cannot pass Q2.

### Q3. Signal loss and recovery

Inject finger removal, unplugged cable, low signal, motion, stuck samples with advancing counters, dropped frames, radio loss where applicable, queued old values and adapter restart. Include stable valid plateaus as a control. Matching numbers alone do not prove a freeze. Measure fault indication and recovery separately. Verify no invalid value clears a warning or bridges a sustain window. Record any indistinguishable faults as limitations.

Exercise ordinary escalation, critical escalation and clearance separately with fixed timestamps. Interrupt a nearly complete sustain window with explicit loss, then resume inside the configured maximum gap. A fresh sample must start a new window even when the elapsed time since the first sample would otherwise qualify. Repeat with a longer gap and a source restart. Verify the existing alarm survives loss. Run `cargo test -p cns-engine --locked interrupted` for explicit interruption cases. Verify [adapter loss reporting](KNOWN-ISSUES.md) separately on hardware.

### Q4. Wear and measurement validity

Review safe contact duration, sizes, inspection intervals, biocompatibility, cleaning, cable snag risk and environmental limits before wear studies. Use bench fixtures for temperature and motion challenges. A simulator cannot establish human accuracy across pigmentation, perfusion, placement or movement. Require appropriate independent clinical evidence. No deliberate respiratory compromise or drug exposure belongs in this bench protocol.

### Q5. Power and output

Test battery depletion, brownout, reboot, loss of connectivity, blocked detector, output disconnection and a mechanically obstructed actuator. Verify independent fault indication, alarm reserve and actual output under load. Test whether intended users can distinguish equipment faults from danger signals in realistic noise and sleeping conditions under an appropriate usability protocol.

### Q6. Replay and decision record

Replay synchronized, labeled data through the [alarm comparisons](ALARM-DESIGN.md). Separate bench acceptance from clinical and usability evidence. Store synthetic fixtures and reproducible analysis commands with versions, exit codes, trace references, exclusions, residual risks, reviewer and disposition for each requirement. Keep identifiable recordings out of Git.

**Pass** requires every predeclared criterion to be met for the exact configuration. **Fail** records a violated criterion. **Open** covers missing evidence, unresolved timing uncertainty or unsupported conditions. Requalify affected tests after a probe, firmware, transport, algorithm or host change. Hardware acceptance alone never authorizes field use.
