# Hardware acceptance requirements

These are **project requirements** for a proposed offline prototype. They are open until supported by an exact-configuration [qualification record](SENSOR-QUALIFICATION.md). A vendor claim or nominal packet rate alone cannot close one. See [known issues](KNOWN-ISSUES.md).

| ID | Required behavior | Verification |
|---|---|---|
| HW-01 | Identify module, probe size and part number, cable, firmware, host build and settings. Document supply and logic levels, current limits, interface, integrity checks or their absence, and invalid encodings. Block unknown combinations. | Q1 |
| HW-02 | Receive continuous SpO₂ and pulse locally without an app or network. Establish contact, tracking and low-signal status. Distinguish unusable data from valid extremes. Mark ambiguous causes unknown. | Q1, Q3 |
| HW-03 | Bound measurement age and response delay per primary signal under expected load. Include internal averaging, artifact handling, delivery and validation. | Q2 |
| HW-04 | Detect stalled or repeated transport, loss, restart and backlog. Reconnect automatically where supported. Otherwise indicate loss locally and document recovery. Require fresh measurements after every interruption. | Q2, Q3 |
| HW-05 | Establish accuracy and usability for the claimed population, perfusion, movement and environment. Obtain evidence for intended wear duration, skin contact, probe sizing, strain relief, cleaning and inspection. | Q4 |
| HW-06 | Maintain local operation through loss of optional hosts. Demonstrate battery endurance with alarm reserve, brownout handling and visible inability to monitor after reboot. | Q5 |
| HW-07 | Verify physical output under load and detect a failed detector or output path independently. Make equipment faults distinguishable from risk warnings without relying on color or a screen. | Q5 |
| HW-08 | Record which values share a sensor or processing path. An optional input must not silently replace missing primary evidence. | Q1, Q6 |

## Interface contract

For each field, preserve units, source, status, and the time basis of the sample. Document whether the device reports a new estimate, a held display value or an invalid sentinel. A number without known semantics is unavailable. Do not clamp out-of-range values into plausibility or turn probe removal into zero oxygen.

A waveform, numerical perfusion index (PI), gain and packet counter are useful diagnostic channels. They are not universal protocol fields. Alternatives must demonstrate equivalent fault detection for the intended use. A PI value alone does not establish measurement accuracy. A reporting interval does not establish estimator latency.

## Evidence boundaries

[Nonin's Xpod manual](https://www.nonin.com/wp-content/uploads/2018/09/Xpod-Operators-Manual.pdf) gives examples of separate tracking and perfusion flags. [FDA pulse oximeter guidance, section 4.1](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/pulse-oximeters-premarket-notification-submissions-510ks-guidance-industry-and-food-and-drug) discusses testing the probe, cable and monitor together. The precise requirements above are our design choices.

A single oxygenation path limits claims to the phenomenon it can measure. A claim about ventilation needs an independently validated respiratory reference and an appropriate study. No threshold or maximum delay becomes a production limit by appearing in a vendor manual. Define limits in reviewed, versioned configuration before scoring a run.
