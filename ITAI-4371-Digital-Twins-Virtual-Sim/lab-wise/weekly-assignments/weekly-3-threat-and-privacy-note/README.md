# Weekly 3: Cyber-Physical Threat and Privacy Note

**Week 13 | 10 points | Paired with [Lab 5](../../lab-5-world-models-and-security/)**

This note was reused in the capstone as the Responsible AI document.

## Summary

| Section | Key content |
|---|---|
| Data subjects | Customers (counted only), the barista (service-time data), the shift manager |
| Telemetry | POS timestamps over MQTT, IR break-beam counter at about 1 Hz, status display over WebSocket or REST |
| Leakage impact | Per-cashier service-time logs and time-of-day sales velocity |
| Threat vector | Telemetry spoofing and false data injection that hides the morning rush |
| Safeguards | VLAN zero-trust segmentation, mTLS device certificates, plausibility gating, data minimization, advisory-only human-in-the-loop control |

Full write-up: [submission.md](submission.md)

Final capstone version: [capstone/responsible-ai](../../capstone/responsible-ai/)

Week view: [week-13](../../../week-wise/week-13-world-models-and-security/weekly-3-threat-and-privacy-note/)
