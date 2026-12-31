# Research roadmap: custom pulse oximetry

**Proposed research, 2026-12-30.** Ground Effect Software is investigating whether owning the optical acquisition and estimation pipeline gives CNS Alarm earlier, more reliable evidence than a wired OEM module at an affordable total cost. The first decision is whether to prototype a custom board. No custom sensor, clinical study, collaboration or performance result is established here.

Keep the [current alarm implementation](IMPLEMENTATION.md) and [OEM qualification](OEM-COMPARISON.md) moving independently. Keep experimental signals in offline analysis, outside alarm escalation, suppression and clearance. Any future integration needs a separate review of provenance, hazards and the [hardware requirements](HARDWARE-REQUIREMENTS.md).

## Three parallel paths

| Path | Question | Evidence to produce |
|---|---|---|
| Existing EMAY and replay | Can we exercise the acquisition and alarm software while hardware evolves? | [EMAY](reference/hardware/EMAY_OXIMETER.md) interruption traces and deterministic replay fixtures. Consumer readings are comparisons, never calibration truth. |
| Wired OEM | How much timing and quality information can we recover without a custom board? | A reproducible capture and fault report for the exact probe, module, settings and firmware. |
| Custom optics | Does controlling light timing, detector gain and filtering address a demonstrated gap? | An independently reviewed circuit and a matched comparison against the OEM path, with explicit stop criteria. |

## Milestones and decisions

### 1. Characterize the OEM ceiling

Start with the [BMH83M101A and its linked datasheet](https://www.bestmodulescorp.com/en/bmh83m101a.html). Acquire timestamped red and infrared photoplethysmography (PPG) fields, gain, LED drive, contact state, packet count, pulse, perfusion index and SpO₂ where supported. Verify units, counter wrap and filtering. Mark any unknown processing. A 12 ms packet interval cannot establish the age of an oxygen estimate.

Run [Q1–Q3](SENSOR-QUALIFICATION.md) on a compatible fixture. Separate signal acquisition, device hold, transport and detector delay where observable. Preserve missing and rejected responses. **Deliverable:** versioned capture schema, synthetic fixtures, reproducible analysis and a list of questions the OEM interface cannot answer. Keep participant recordings out of Git.

### 2. Test signal processing before designing hardware

Compare OEM output against an offline estimator using the same captured optical channels. First evaluate pulse timing, clipping, motion contamination and time to recognize bad contact. Mark exploratory oxygen estimates uncalibrated. Freeze evaluation criteria, processing windows and test cases before comparing variants.

**Decision:** proceed to a board only if the OEM path leaves a material gap, such as hidden smoothing, unavailable optical samples or unreliable signal-loss reporting. If software alone meets the reviewed bench goals, retain the OEM module and document why.

### 3. Prototype the minimum custom signal chain

Evaluate a matched transmissive soft finger probe, an analog front end and a microcontroller. The [TI AFE4490](https://www.ti.com/product/AFE4490) provides programmable LED timing, a receiver, conversion and fault diagnostics. It does not supply a validated SpO₂ algorithm. Compare its evaluation hardware before committing to a PCB.

Document probe wavelengths and tolerances, cable pinout, detector range, ambient-light subtraction, gain changes, sample synchronization, power and optical drive limits. Seek biomedical optics and electrical safety review before wear testing. **Deliverable:** schematic, bill of materials, firmware revision and bench traces under the same stimuli as the OEM module.

### 4. Decide whether to invest in calibration

Compare delay distributions, dropped or held values, false-valid readings during faults, recovery, battery demand and [total cost](COST-REDUCTION.md). Include test equipment, probe replacement, manufacturing variation, calibration, independent evaluation and engineering time. Reject apparent speed gains from accepting more artifacts. Retain the OEM fallback if improvement is absent, uncertain or unaffordable.

If warranted, scope a professionally supervised calibration and independent validation study with qualified investigators and appropriate oversight. Freeze the optical configuration and algorithm. Separate calibration and evaluation participants. Plan reference co-oximetry, agreement and bias by saturation range, uncertainty, unavailable readings and subgroup performance. Simulator results alone cannot establish accuracy in people. Do not induce desaturation or change medication for this project outside an approved clinical study.

### 5. Evaluate the warning hypothesis separately

**Hypothesis:** shorter measurement delay or better artifact detection improves useful warning time at a matched false-alarm burden. Test with the [alarm comparison plan](ALARM-DESIGN.md), including missed events and time without usable evidence. A better oxygen measurement cannot establish ventilation, drug exposure or rescue benefit. Respiratory features derived from the same probe share its failure modes. Validate them against an independent respiratory reference before considering clinical use.

## Research and design precedents

- [FDA pulse oximeter guidance, section 4](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/pulse-oximeters-premarket-notification-submissions-510ks-guidance-industry-and-food-and-drug) treats the sensor, cable and monitor as a system. Reassess changes to any of them.
- [Eleven-device study with quantified skin pigmentation](https://pubmed.ncbi.nlm.nih.gov/38458110/) found differences across devices and pigmentation groups. Include objective pigmentation measures and report subgroup uncertainty. [Systematic review of poor perfusion](https://pubmed.ncbi.nlm.nih.gov/35119597/) motivates testing low-signal conditions independently.
- [FDA review of Masimo SafetyNet, DEN200011](https://www.accessdata.fda.gov/cdrh_docs/reviews/DEN200011.pdf) describes an oxygenation warning system using pulse, saturation and perfusion trends. Its results apply to that system. See [clinical and regulatory limits](REGULATORY-PRECEDENTS.md).
- [GliaX pulseox](https://github.com/GliaX/pulseox) documents an open hardware and calibration effort. Its cost target is a goal. Review its design as background only. The project identifies AGPLv3 software and TAPR OHL hardware terms. Keep this repository MIT licensed and independently implement any new work.

## Potential collaborators

These are outreach leads. Availability, eligibility, costs and data or IP terms remain unconfirmed.

| Lead | First request |
|---|---|
| [OTRADI / Oregon Bioscience Incubator BioMentoring](https://www.otradi.org/mentoring/) | Request an Oregon mentor match for optical instrumentation, low-noise electronics and medical-device manufacturing. Bring the OEM gap report to the initial one or two pro bono meetings. |
| [OTRADI BioBuild](https://www.otradi.org/biobuild/) | Ask about future cohorts and review the make-or-buy decision. The inaugural 2027 application window was closed at review. This is commercialization mentoring, not contracted engineering. |
| [OHSU OCTRI innovation and entrepreneurship](https://www.ohsu.edu/octri/innovation-and-entrepreneurship) | Ask which programs accept outside founders and whether an investigator introduction or small-business research funding consultation is possible. |
| [OpenOximetry community](https://openoximetry.org/community/) and [contact](https://openoximetry.org/contact/) | Ask for comparable public protocols, data-access conditions and feedback on bias and missing-data reporting. |
| [UCSF Hypoxia Lab sponsored research](https://hypoxialab.com/sponsored-research/) | Request feasibility, minimum prototype readiness, independent testing options, timeline and a budget for motion, low-perfusion and accuracy studies. |

**First review packet:** one-page intended-use statement, signal-chain diagram, one reproducible synthetic failure, proposed comparator, open risks and cost ceiling. Record a dated proceed, revise or stop decision at each milestone with evidence links and an owner.
