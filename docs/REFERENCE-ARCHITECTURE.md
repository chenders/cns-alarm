# CNS Alarm reference architecture

**Decision under review.** Can a battery-powered alarm detect concerning oxygenation changes locally with one wired finger probe, without a phone, a separate ECG strap or internet access? The first comparison is against a documented clinical oximetry module. No candidate has passed qualification.

The [implementation plan](IMPLEMENTATION.md) still targets Linux on a Pi Zero 2 W. The [Rust engine](../crates/cns-engine/src/lib.rs) and replay harness are the current starting point. A radio-free microcontroller is a design option. These documents change no runtime behavior or deployment target. Do not rely on this prototype for care or emergency response.

## How to read the evidence

| Label | What it supports |
|---|---|
| Clinical guidance | A recommendation for a specified population and setting |
| Device precedent | A feature or result for the named system, configuration and dataset |
| Study finding | An observation under the study conditions |
| Project requirement | A proposed condition for accepting our implementation |
| Hypothesis | A claim that still needs a comparison capable of disproving it |

## What the reference systems actually do

**Clinical guidance.** [APSF's postoperative monitoring consensus](https://www.apsf.org/article/monitoring-for-opioid-induced-respiratory-depression/) recommends continuous pulse oximetry for patients without supplemental oxygen and suggests monitoring ventilation, for example by capnography, for those receiving it. Oxygenation can decline late relative to inadequate ventilation. Hospital recommendations assume someone can respond. An unattended local alarm cannot assume that.

**Device precedent.** The [FDA review of Masimo SafetyNet Opioid System, device description and Table 1](https://www.accessdata.fda.gov/cdrh_docs/reviews/DEN200011.pdf) describes a finger wrap wired to a wrist unit, a wireless hub, software using SpO₂, pulse and perfusion trends, and escalating notifications. The oxygenation signals motivate a minimal input set. Removing the responder network removes a safety function. An alarm being audible does not prove anyone received it.

**Device precedent.** [Nonin Xpod, serial formats and Equipment Response Time](https://www.nonin.com/wp-content/uploads/2018/09/Xpod-Operators-Manual.pdf) separates measurement variants and signal quality. [Nellcor PM100N, section 4.7.1](https://media.praxisdienst.com/praxident-prod-public-files/media/3f/35/62/1740922810/134457-nellcor-bedside-spo2-pm100n-covidien-operator-manual-pdf.pdf?ts=1752863766) distinguishes fast and normal oxygen response. [Masimo Radical-7, SpO₂ Settings and Adaptive Threshold Alarm](https://techdocs.masimo.com/globalassets/techdocs/pdf/lab-5476l_master.pdf) distinguishes smoothing, audible delay and severe-event override. These are separate products. No evidence here establishes how Opioid Halo implements its proprietary classifier.

## Proposed local path

1. A matched probe, cable and processor produce oxygenation, pulse, quality and contact observations. The adapter preserves source identity, sequence, acquisition time if available, receipt time, and invalid states.
2. A quality check rejects stale, uncertain or unusable measurements. It reports which signal failed and when. The detector receives bounded observations and explicit time.
3. Valid primary evidence drives the [alarm policy](ALARM-DESIGN.md). The planned motion channel can mark context and artifacts. It cannot veto a severe event.
4. A separate supervisor monitors acquisition, detector progress, power and physical output. Recording and export may fail without blocking local detection. The design assumes no automatic dispatch.

## Research decisions

- The [custom pulse oximetry roadmap](RESEARCH-ROADMAP.md) defines the experiments and decision to develop optical hardware.
- [Hardware requirements](HARDWARE-REQUIREMENTS.md) define what must survive cost reduction.
- [OEM comparison](OEM-COMPARISON.md) records supplier claims and missing evidence.
- [Sensor qualification](SENSOR-QUALIFICATION.md) specifies reproducible tests, including measurement delay.
- [Regulatory precedents](REGULATORY-PRECEDENTS.md) separates reference results from claims requiring new evidence.
- [Cost reduction](COST-REDUCTION.md) records savings, tradeoffs and reasons to reverse a decision.

**Hypothesis.** Personal history and movement may increase useful warning time at a fixed false-alarm burden. The [comparison plan](ALARM-DESIGN.md) tests this separately from the cost of the sensor. Neither an opioid-specific cause nor adequate ventilation can be inferred from oxygenation alone.
