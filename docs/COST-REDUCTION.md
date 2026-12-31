# Cost reduction without losing fault detection

**Project proposal, USD, 2026-12-30.** Compare acquisition cost and evidence gaps separately. No configuration has demonstrated safe unattended monitoring. See [OEM comparison](OEM-COMPARISON.md) for the underlying claims and [hardware requirements](HARDWARE-REQUIREMENTS.md) for acceptance criteria.

## One prototype

| Component | Best Modules path | BerryMed path |
|---|---:|---:|
| [BMH83M101A with cable](https://www.bestmodulescorp.com/en/bmh83m101a.html) | $12.48 | — |
| [YS3000 sample](https://berrymedical.en.made-in-china.com/product/fBjmWDcGJVpr/China-Berry-New-External-Oximetry-Optical-OEM-Pulse-Oximeter-Module-for-Medical-Monitoring-Equipment.html) and [sensor sample](https://berrymedical.en.made-in-china.com/product/axErHwhJHZVd/China-SpO2-Sensor-Soft-Neonate-Wrap-Adult-Probes-for-Oximeter-Bio-Sensor-Oximeter-Sensor.html) | — | $22 + $10 |
| [XIAO nRF52840 Sense](https://www.seeedstudio.com/Seeed-XIAO-BLE-Sense-nRF52840-p-5253.html) including motion sensing | $15.90 | $15.90 |
| Battery and protection allowance | $8.00 | $8.00 |
| Sound and vibration with drivers | $6.00 | $6.00 |
| Independent supervisor allowance | $3.00 | $3.00 |
| Controls, indicators and wiring | $4.00 | $4.00 |
| Housing and strap | $6.00 | $6.00 |
| **Estimated parts subtotal** | **$55.38** | **$74.90** |

Only the first three rows use supplier prices. The $27 common allowance is an engineering estimate. Confirm probe inclusion and matching, any voltage conversion, connectors and order minimums before buying. Freight, duties, assembly, test equipment, reference units, spare probes, validation and development are excluded. Neither subtotal establishes an $80 delivered price or production cost.

## Tradeoffs and reversal criteria

| Change under consideration | What is lost or newly exposed | Condition for retaining the change |
|---|---|---|
| Use a wired probe and shared power | Cable strain and single supply failure | Pass removal, snag, low-battery, reserve and brownout tests. Provide a local equipment fault. |
| Omit phone, hub and cloud | No automatic remote responder or delivery confirmation | Limit claims to local indication. Evaluate the intended response chain. If no one can respond, an audible alarm cannot substitute for rescue. |
| Omit the ECG strap | No independent ECG or ECG-derived HRV | Test the primary path without corroboration. Keep optical pulse variability experimental. |
| Replace Linux with firmware | Less memory, storage and diagnostics | Demonstrate bounded queues, repeatable replay decisions, safe restart and independent supervision under load. |
| Reduce the display and logging | Less visible context and fewer records | Verify accessible fault recognition and retain bounded, privacy-preserving evidence of failures. |
| Substitute a cheaper oximeter | Different lag, artifact rejection and wear limits | Repeat [qualification](SENSOR-QUALIFICATION.md) for that exact system. Revert if required evidence is missing or performance fails. |

A wired measurement path eliminates BLE delivery from that path. The proposed XIAO still contains radio hardware. A physically radio-free design needs a different board or custom PCB.

Do not cut sensor-quality checks, critical escalation, alarm reserve, output verification or skin and electrical safety to reach a price target. The [reference architecture](REFERENCE-ARCHITECTURE.md) explains which functions have clinical or device precedents. Record any rejected option, failure trace and replacement cost alongside the decision.
