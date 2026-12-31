# Oximetry module comparison

**Procurement research, 2026-12-30.** Prices are USD listing snapshots before freight, duties and accessories. All performance claims below are device precedents or vendor specifications. No candidate has passed the [hardware requirements](HARDWARE-REQUIREMENTS.md).

## Shortlist

| Candidate | Role and evidence | Main unresolved question |
|---|---|---|
| Nonin Xpod LP with compatible 8000SX soft sensor | Reference instrument. [Manual, formats 1 and 2, accessories and response time](https://www.nonin.com/wp-content/uploads/2018/09/Xpod-Operators-Manual.pdf) documents 75 packets/s in format 2, different averaging paths, disconnect, tracking and perfusion flags. | Obtain exact model, connector, approved sensor size, output format and price. A comparator can have its own bias and lag. |
| [Best Modules BMH83M101A](https://www.bestmodulescorp.com/en/bmh83m101a.html) | First bench purchase candidate at $12.48. BMH08101 with a five-pin cable, 3.3 V UART, 38,400 baud and continuous packets every 12 ms. | Verify contact material, fit, allowable wear duration, low-perfusion behavior and in-session delay. |
| [BerryMed YS3000](https://www.shberrymed.com/products/ys3000-external-oem-pulse-oximeter-module) | Second candidate. [Module sample](https://berrymedical.en.made-in-china.com/product/fBjmWDcGJVpr/China-Berry-New-External-Oximetry-Optical-OEM-Pulse-Oximeter-Module-for-Medical-Monitoring-Equipment.html) $22 and [silicone sensor sample](https://berrymedical.en.made-in-china.com/product/axErHwhJHZVd/China-SpO2-Sensor-Soft-Neonate-Wrap-Adult-Probes-for-Oximeter-Bio-Sensor-Oximeter-Sensor.html) $10. | Request a matched quote. The sample listings do not establish inclusion, compatibility or delivered price. |

### What to check before connecting

**Best Modules.** The [datasheet, pp. 3–4 and 9–13](https://www.bestmodulescorp.com/en/amfile/file/download/file/2693/product/1430/) describes separate red and infrared PPG fields, LED currents, gain, PI, a 16-bit packet count and four statuses (fault, absent finger, acquiring, complete). Use the [vendor library](https://github.com/BestModules-Libraries/BMH08101) as an interoperability reference. Confirm rollover, packet integrity checks, scaling and any filtering. The datasheet's protocol table gives different endpoints from its performance section. Capture boundary and sentinel behavior before coding validity rules. Do not assume optical fields are unprocessed ADC values or interpret the HRV field without its definition.

The [listing](https://www.bestmodulescorp.com/en/bmh83m101a.html) reports about 15 seconds for initial stabilization. In-session response remains unknown. Its stated SpO₂ accuracy applies at 70–100% and PI ≥0.5%. Accuracy below 70% is unspecified. The listed environment is 10–40 °C and below 80% relative humidity. Outdoor cold and poor perfusion are material gaps for this project. The drawing shows a sleeve shape but does not establish overnight suitability.

**BerryMed.** The [English page](https://www.shberrymed.com/products/ys3000-external-oem-pulse-oximeter-module) lists 3.6–5.5 V while the [Chinese page](https://www.berry-med.com/product-21.html) and [sample listing](https://berrymedical.en.made-in-china.com/product/fBjmWDcGJVpr/China-Berry-New-External-Oximetry-Optical-OEM-Pulse-Oximeter-Module-for-Medical-Monitoring-Equipment.html) list 3.3 V ±0.5 V. Get written confirmation of the exact revision, supply, UART logic levels and pinout before power-up. The [generic OEM guide](https://www.shberrymed.com/info-detail/embedded-spo2-nibp-sensor-modules-oem-guide) describes 60 packets/s and a five-byte format. Confirm the actual packet layout, PI resolution and failure flags with the supplier. A low-perfusion stability claim cannot be compared directly to another vendor's accuracy condition. The same guide lists the YS2000A as an embedded alternative with no matched quote here.

**Nonin.** Record which output the host uses. The manual distinguishes four- and eight-beat averaging with two beats of specified latency. Its illustrative ramp at 75 bpm gives responses of 1.5 and 3 seconds. Replicate the stated stimulus before comparing those results. Neither number is a universal deadline.

## Other integration evidence

- [EMAY manual](https://www.emaycare.com/blogs/get-started/sleepo2-wrist-pulse-oximeter) and [project notes](reference/hardware/EMAY_OXIMETER.md) distinguish internal recording from a live feed. Test live recovery independently.
- [PC-60F/FW manual](https://www.merkala.nl/media/bss/productattachment/Gebruiksaanwijzing_Vingerpulsoximeter_PC-60F_1.pdf) describes spot checking and cautions against prolonged placement. Check the [actual KS-60FWB label](reference/hardware/WELLUE_KS60F.md) before assuming compatibility.
- The [ChoiceMMed project](https://github.com/crcctcpr/choicemmed-md300cn358r) and [500E-B issue](https://github.com/crcctcpr/choicemmed-md300cn358r/issues/1) report different waveform formats. [Zacurate](https://zacurate.com/products/b077zj1zkz-2024-innovo-ip900bp-bluetooth-fingertip-pulse-oximeter-blood-oxygen-monitor-with-free-app-plethysmograph-and-perfusion-index-snowy-white) advertises respiration rate. The proposed byte interpretation and shared hardware identity remain unverified. Neither establishes an independent respiratory reference.

Request the exact averaging window, response to falling and rising saturation, maximum hold time, firmware revision policy, probe wear instructions, low-signal validation and access to the serial specification with every quote.
