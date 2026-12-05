# Weekly 3 Submission: Cyber-Physical Threat and Privacy Note

## 1. DATA SUBJECTS & HUMAN EXPOSURE

Human actors: customers in the order line (including walk-aways), the barista/cashier at the register, and the shift manager reading the twin to make the staffing call.

The twin captures the cashier's per-transaction service times (individual productivity data) and arrival/queue counts at the counter edge. Because the counter uses a break-beam sensor, no faces or images are recorded, only counts and timestamps, which sharply limits customer exposure.

Consent: customers are not asked to consent to queue monitoring (signage at most); the cashier's only consent is the blanket employment agreement, which does not cover continuous per-second performance logging. Passive service-time capture is therefore a real workplace-surveillance concern, as it can be repurposed for pace-setting or discipline well beyond the twin's staffing purpose.

## 2. TELEMETRY INGESTION PROFILE

The 3D asset (CoffeeCounter_01.usda; metersPerUnit = 1, Z-up) supplies the spatial frame, and each register sub-part stays independently addressable for data binding. Sensors feeding the twin:

- POS register (Register_02): transaction start/end timestamps (giving service time) and item count; published over MQTT to a local broker; event-driven (per transaction).
- Counter-edge IR break-beam counter: arrival count and live line length; published over MQTT to a local broker; event-driven or about 1 Hz.
- Status display (Register_02_Monitor): outbound live queue-state render; WebSocket or REST; about 1 Hz.

## 3. INFORMATION LEAKAGE & IMPACT ANALYSIS

If the twin repository or MQTT broker is compromised, the following could leak: per-cashier service-time logs (worker-privacy loss, surveillance and discipline risk) and traffic or sales-velocity curves by time of day (competitive intelligence that exposes peak-revenue windows to rivals). Because the feed is counts and timestamps only, with no names, images, or payment data, direct customer harm is low; the primary harm falls on the barista (productivity surveillance) and the operator (competitive and reputational loss).

## 4. CYBER-PHYSICAL THREAT VECTOR: Telemetry Spoofing / False Data Injection

An adversary with a foothold on the shop LAN injects forged readings into the twin. Suppressed people-counter arrivals or fabricated short service times make the morning rush look mild, so the twin reports walk-aways below the roughly 2 per hour threshold and the shift manager never opens the second register, quietly bleeding real sales; conversely, inflated arrivals force wasteful overstaffing. Because the manager trusts the twin as ground truth and the spoofed values stay physically plausible, the manipulation evades notice and converts a pure data-integrity breach into bad floor decisions and lost revenue.

## 5. ENGINEERING SAFEGUARDS & DEFENSE-IN-DEPTH

- **Zero-trust network segmentation:** put the POS and IR counter on their own VLAN, isolated from twin-compute and guest Wi-Fi; deny default lateral traffic so a compromised customer network cannot reach the sensors or the MQTT broker.
- **mTLS sensor authentication:** the POS terminal and IR counter each present a unique client certificate; the broker rejects unauthenticated or rogue publishers, directly defeating spoofed-identity injection.
- **Input validation and plausibility gating:** bound service times and arrival rates to physical limits and cross-check POS transaction counts against the independent IR-counter total, so divergence flags injected data before it reaches the model.
- **Data minimization and k-anonymity:** the twin ingests only aggregate counts and timestamps (never names or images), and service times are bucketed so no single transaction singles out the cashier, limiting surveillance misuse by design.
- **Human-in-the-loop, out-of-band control:** the twin is advisory only and issues no control commands; the shift manager manually opens the second register, so even a fully poisoned model cannot actuate the floor on its own, decoupling digital compromise from physical operation.
