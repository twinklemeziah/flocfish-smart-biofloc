# FlocFish – Smart Biofloc Aquaculture System

![Achievement](https://img.shields.io/badge/selected-23%20teams%20%7C%20%E2%82%B92%20lakh-success)
![Domain](https://img.shields.io/badge/domain-IoT%20%26%20Smart%20Aquaculture-blue)

**FlocFish** is a smart biofloc aquaculture solution designed for small and marginal fish farmers, combining water-quality monitoring, threshold alerts, fish health logs, and nutrient reuse.

---

## Problem Statement

Small-scale aquaculture farmers face:
- Water-quality fluctuations and delayed fault detection
- Limited continuous monitoring
- Fish health issues and feed wastage
- High operational costs

## Proposed 4-Layer Architecture

```mermaid
flowchart TD
    S["Layer 1: Sensing — Temp, pH, DO, Water Level, Ammonia"] --> P["Layer 2: Embedded Processing — Data & Threshold Checks"]
    P --> C["Layer 3: Communication — Measurements & Alerts"]
    C --> U["Layer 4: User Interface — Readings, Alerts, Health Logs"]
```

## Earlier Cost Estimates

| Configuration | Estimated Cost |
| :--- | :--- |
| Without ammonia ISE sensor | **₹35,000 – ₹55,000** |
| With ammonia ISE sensor | **₹70,000 – ₹1,20,000** |

> The ammonia ion-selective electrode (ISE) significantly increases cost due to the sensing probe and conditioning electronics.

## Repository Structure

```text
flocfish-smart-biofloc/
├── firmware/       # Microcontroller sensor-reading & alert code
├── hardware/       # Sensor schematics, conditioning circuits, BOM
├── app-dashboard/  # Monitoring UI, health logs, alert history
├── docs/           # Interview prep, pitch deck, funding docs
├── LICENSE
└── README.md
```

## Pending Details to Add

- [ ] Final selected sensor models & calibration procedures
- [ ] Final microcontroller and power budget
- [ ] Communication protocol (Wi-Fi / LoRa / GSM / MQTT)
- [ ] Species-specific alarm threshold table
- [ ] Nutrient-reuse design details and prototype field-test results

## License

Released under the [MIT License](LICENSE).
