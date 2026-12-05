# Responsible AI and cyber-physical security

[Responsible_AI.docx](Responsible_AI.docx) is the one-page structured note submitted with the capstone. It builds on [Weekly 3](../../weekly-assignments/weekly-3-threat-and-privacy-note/).

## Sections

1. System and scope
2. Data subjects and entities
3. Threat profile and primary vector (telemetry spoofing)
4. Engineering mitigation controls
5. Fairness and worker impact
6. Governance principle

## Mitigation controls

| Control | Threat mitigated |
|---|---|
| Mutual TLS with per-device keys on all sensor and POS messages (MQTT) | Telemetry spoofing and feed injection |
| Rate-limiting and bounds-checking of inbound counts | Falsified counts driving mis-staffing |
| Edge-side counting that sends aggregates only, never raw video or PII | Biometric capture and footage retention |
| Zero-trust segmentation between the sensor network and POS and payment systems | Lateral movement into payment systems |
| Aggregation and anonymization of worker metrics, used for staffing not discipline | Worker surveillance and data misuse |
