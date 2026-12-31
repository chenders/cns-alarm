# Alarm design and research comparisons

**Scope.** The [Rust source](../crates/cns-engine/src/lib.rs) defines Clear, Watch, Confirm and Klaxon tiers and separate assessment availability. The current engine can retain rise and critical timers across brief unavailable intervals. The required interruption behavior below remains an [open implementation issue](KNOWN-ISSUES.md). The [implementation plan](IMPLEMENTATION.md) describes the unfinished output path. This document sets review criteria for future work. It introduces no clinical thresholds.

## Device precedents

The [Radical-7 manual](https://techdocs.masimo.com/globalassets/techdocs/pdf/lab-5476l_master.pdf) describes averaging, an audible delay, adaptive thresholds relative to a patient baseline and a severe-desaturation override. A severe threshold crossing can bypass the configured alarm delay. It does not bypass the sensor's measurement delay. The [Nellcor PM100N manual](https://media.praxisdienst.com/praxident-prod-public-files/media/3f/35/62/1740922810/134457-nellcor-bedside-spo2-pm100n-covidien-operator-manual-pdf.pdf?ts=1752863766) describes SatSeconds, which considers depth and duration of desaturation. [SafetyNet's three notification levels](https://www.accessdata.fda.gov/cdrh_docs/reviews/DEN200011.pdf) include external responders. Our four internal tiers have no demonstrated equivalence to those levels.

## Project requirements

| Scenario | Expected behavior |
|---|---|
| Boot or power restoration | Output starts in a known electrical state. Show assessment unavailable until fresh primary evidence qualifies. Never restore a cached clear state as current evidence. |
| Valid primary deterioration | Require continuous observed support for escalation. Preserve a separately tested sustained critical SpO₂ path that works without a baseline, motion or a companion. |
| Missing, stale or ambiguous primary data | Invalidate the affected evidence and reset interrupted sustain. When no usable primary remains, indicate inability to assess, preserve an active warning and signal the equipment fault separately. Missing data alone cannot establish physiological deterioration. |
| Improvement | Require sustained, fresh primary recovery under reviewed clearance criteria. Acknowledgement, disconnection and renewed movement cannot establish recovery. |
| Detector stall or output failure | Independently supervise progress and exercise physical output. An accepted command or a process heartbeat cannot establish audibility. |

Only validated oxygen saturation or validated respiratory rate can confirm or clear risk. Pulse, heart-rate variability and motion may corroborate. A still sleeper and a detached device can both show no movement. Motion alone cannot suppress a warning. Freeze thresholds in the [reviewed configuration process](IMPLEMENTATION.md) and check cumulative delay across every smoothing and sustain step.

## Hypotheses to test separately

| Hypothesis | Evidence and limitation | Test |
|---|---|---|
| H1. Personal history improves timing or reduces nuisance alarms. | Adaptive thresholds exist in Radical-7. The value of longitudinal history here is unknown. | Compare the same detector with and without prior history. Include cold start and deteriorating baseline. Prevent active events from becoming the new normal. |
| H2. Loss of habitual small movements adds warning time. | [ED wearable study](https://pmc.ncbi.nlm.nih.gov/articles/PMC4996791/) observed movement changes after opioids. [Supervised-site reports](https://pubmed.ncbi.nlm.nih.gov/30577844/) document atypical movement during overdoses. Neither validates an inactivity trigger. | Add motion only after H1. Stratify by sleep, posture, placement, device removal and involuntary movement. |
| H3. Optical or torso movement can help identify respiratory instability. | [Wearable feasibility study](https://www.cs.cmu.edu/~justinc3/docs/injector.pdf) used two accelerometers and simulated apnea. [Postoperative review](https://pmc.ncbi.nlm.nih.gov/articles/PMC11734825/) describes intermittent and obstructive events. Effort can persist without airflow. | Compare each channel against independent airflow or ventilation measurements. Evaluate artifact and obstruction. Keep optical derivatives grouped with the same probe and outside primary decisions until validated. |

## Evaluation plan

Use a fixed-threshold comparator, the unmodified engine and one change at a time on the same labeled recordings. Split development and evaluation by participant. Construct personal baselines only from earlier observations. Treat an omitted or late warning as a separate outcome even if the intervention occurs before the alarm. Freeze models, event definitions, matching windows and thresholds before final scoring.

Report event sensitivity, missed and late events, false alarms per monitored hour, unknown time, equipment faults and time from first warning to independently adjudicated intervention. Report events with no warning and those without an intervention timestamp separately. Compare lead time at matched false-alarm burden and check whether missed events increased. Stratify by setting, sleep apnea, oxygen use, signal quality and placement. Preserve negative results.

A time advantage measured from a sensor crossing cannot establish a time advantage from onset of impaired ventilation. Use [Q2](SENSOR-QUALIFICATION.md) for engineering delay and [clinical comparators](REGULATORY-PRECEDENTS.md) for clinical questions.
