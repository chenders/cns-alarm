# US regulatory and clinical precedents

**Scope as reviewed 2026-12-30.** The cited decisions apply to named devices and indications. CNS Alarm is an experimental project. Its classification, evidence needs and appropriate pathway depend on its eventual intended use. This is a comparison for design review.

## Closest identified US precedent

The [March 31, 2023 De Novo order DEN200011](https://www.accessdata.fda.gov/cdrh_docs/pdf20/DEN200011.pdf) describes Masimo SafetyNet Opioid System for continuous monitoring of people aged 15 and older in home and hospital settings. FDA's [QVT classification entry](https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPCD/classification.cfm?id=211) lists Class II, 21 CFR 868.2250 and 510(k) submission type. The order covers oxygenation impairment. It provides no validation for this project, an unattended outdoor environment, a broader mixed-depressant claim or a ventilation diagnosis.

**A material difference for this project.** Special control 7(iv–vi) calls for warnings about confounding conditions such as obstructive sleep apnea, reliance on the device, and the need for supervision and knowledge of overdose countermeasures. A local-only design for a person who is alone leaves a response gap. Treat that gap as an unresolved intended-use and safety question even if every bench test passes.

### What the performance data show

The [FDA decision summary, Tables 2–4](https://www.accessdata.fda.gov/cdrh_docs/reviews/DEN200011.pdf) describes 641 participants in the opioid analysis. The following are FDA's reported overall percentages and its separate timing results in 17 illicit-opioid rescue cases. Timing is in minutes. The rows represent alarm levels, not separate clinical trials.

| Comparator or level | Sensitivity | Specificity | Injection to alarm | Alarm to intervention |
|---|---:|---:|---:|---:|
| Fixed threshold | 99.2% | 80.6% | 3.14 | 2.69 |
| Halo 1 | 100.0% | 93.9% | 3.42 | 2.40 |
| Halo 2 | 100.0% | 97.5% | 4.60 | 1.22 |
| Halo 3 | 79.2% | 99.5% | 4.80 | 1.06 |

The fixed comparator alerted earlier on average in that small rescue subset. The overall analysis reports higher specificity for all Halo levels and lower sensitivity for Level 3. Neither the rescue timing nor specificity estimates give a field false-alarm rate per night. The timing intervals include physiology and human intervention. They cannot set the module latency budget.

### Evidence to collect

The order's special controls motivate the following project work. This table is a planning crosswalk, not a compliance determination.

| FDA control | Project evidence still needed |
|---|---|
| 1. Clinical performance | Independent event reference, representative populations, relevant subgroups and settings, simulated use and limitations. For machine learning, separate clinical validation data from training data. Include the [alarm comparisons](ALARM-DESIGN.md). |
| 2. Software and hazards | Traceable input-quality rules, threshold rationale, hazards, verification and validation of every safety-relevant path. |
| 3. Bench performance | Matched sensor accuracy and integration testing under anticipated conditions. See [Q1–Q4](SENSOR-QUALIFICATION.md). |
| 4. Usability | Demonstrate placement, recognition of faults and an actionable response. Include sleeping users, bystanders and lack of connectivity where relevant. |
| 5–6. Contact and hardware | Skin compatibility, electrical, mechanical, thermal and electromagnetic testing. Assess wireless coexistence for relevant configurations and document actual radio hardware. |
| 7. Labeling | Review full control text for performance reporting, limitations, interference, overdose response information and instructions. Do not promise rescue. |

## How far OEM evidence carries

[FDA pulse oximeter guidance](https://www.fda.gov/regulatory-information/search-fda-guidance-documents/pulse-oximeters-premarket-notification-submissions-510ks-guidance-industry-and-food-and-drug) treats the sensor, cable and monitor as a system. It describes circumstances in which evidence from a legally marketed OEM system for the same intended use can support accuracy, with the clearance numbers for each matched combination and tests showing that transmission to the host preserves SpO₂ and pulse values. Availability of a serial module, prior clearance of another device or a similar probe does not establish those conditions.

[APSF's recommendations](https://www.apsf.org/article/monitoring-for-opioid-induced-respiratory-depression/) concern postoperative monitoring and distinguish oxygenation from ventilation. They provide clinical context for supplemental oxygen and responder availability. They do not establish safe alarm limits for unsupervised use. Review the intended claims and study oversight before clinical evaluation.
