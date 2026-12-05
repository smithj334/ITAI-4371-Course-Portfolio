# Responsible AI and Cyber-Physical Security — Capstone Note
**Jonathan Smith, ITAI-4371.** This note is the Weekly 3 submission, reused as the capstone Responsible AI deliverable. Same system, same threat, same safeguards.

## Weekly 3: Cyber-Physical Threat and Privacy Note

System: the Smith Micro Home Twin. One 3D concrete print station prints one wall panel, Wall_01, 3.0 m long, 0.25 m thick, and 2.4 m high, for a single story 3D printed micro home. The question this twin answers is simple. If concrete material delivery is delayed by 30 minutes, does the panel still finish inside the scheduled print window?

## 1. DATA SUBJECTS & HUMAN EXPOSURE

Two groups of people touch this twin. The first is the print crew on site: the print operator and the site lead. The second is the homeowner, whose design data lives in the model: the Wall_01 panel shape, the door opening, and the utility core junction. The workcell is a controlled area with no public foot traffic during a print, so no one outside these two groups is in scope.

The crew is briefed before the print and agrees to location tracking limited to the workcell and limited to the print itself. The homeowner gives written consent for their design data to live in the twin, and that data is not shared outside the project.

Passive monitoring can still feel like workplace surveillance, so I keep the collection narrow on purpose. The camera watches the panel and the print path, not the people, and the crew can see what the twin collects.

## 2. TELEMETRY INGESTION PROFILE

Six feeds send data to the twin: an RFID scanner at receiving, which tags each batch and logs its arrival time; a flow meter on the material line; a thermal probe on the curing wall; a vibration sensor on the gantry; an optical camera over the print station; and network logs from the broker.

In this checkpoint the 30 minute batch arrival is a timer standing in for the RFID scan, the 60 minute curing timer stands in for the thermal probe, and the flow is implied by the batch timer, not measured. The vibration sensor is specified for the full build, and the visual reference is the Lab 3 render, not a live camera feed. None of these numbers are measured data from a real pour. They are stated assumptions from the proposal.

Batches arrive every 30 minutes, each layer set takes about 20 minutes, and each curing check runs every 60 minutes. Readings travel through a broker, MQTT first, with OPC-UA as the fallback for station hardware and HTTP as the second fallback. At the controller level the print station speaks Modbus to its own hardware. The twin itself is an AnyLogic model (Source, Queue, Seize, Delay, Release, Sink) plus the Wall_01 OpenUSD asset for the panel shape and size.

## 3. INFORMATION LEAKAGE & IMPACT ANALYSIS

If the twin repository or the broker is compromised, three things leak. First, the live telemetry: batch arrival times, layer set times, and curing check times. Anyone who can see that can work out the full print schedule and the crew working pattern for the whole shift. Second, the homeowner design data: the panel dimensions, the door opening, and the utility core layout. Those are the plans for someone home, and once they are out they cannot be taken back. Third, the network logs: device addresses and the broker layout, which show an attacker how the system is put together.

Three groups are harmed. The crew loses privacy when their location and work pattern are exposed. The homeowner loses control of the plans for their own home. The project loses in two more ways: competitive intelligence, since the print method and schedule are the work of this build, and sabotage, since an attacker who knows the schedule knows exactly when the twin depends most on the next batch, and that is the moment a fake reading does the most damage.

## 4. CYBER-PHYSICAL THREAT VECTOR (Select ONE)

Telemetry Spoofing / False Data Injection.

The attack is simple. Forged readings are fed into the twin. A spoofed curing reading says a layer has cured when it has not. A spoofed temperature reading says the wall is fine when it is not. The twin then answers the one question wrong. It says the panel will finish inside the window when it will not, and the operator trusts that wrong answer. The physical result is a layer that cures wrong, which is the exact failure this twin exists to prevent.

Lab 5 showed the same lesson from the other side. Cosmos animated my screenshot and dropped the spill and the worker I asked for, so a synthetic or spoofed input cannot be trusted just because it looks right. The twin only trusts a reading after it has been checked.

## 5. ENGINEERING SAFEGUARDS & DEFENSE-IN-DEPTH

Four layers, in order. If a fake reading gets past one layer, the next layer catches it.

First, anomaly detection rules. Every reading is checked before it enters the model. Range checks reject values that are impossible. Cross checks between sensors mean one bad reading cannot steer the twin on its own. Rate of change limits flag a temperature jump that no real cure could produce.

Second, mTLS cryptographic sessions. Every device proves who it is before it can send a reading, and the twin proves who it is back. All telemetry is encrypted in transit, so readings cannot be read or changed on the wire.

Third, zero-trust network segmentation. No device or user is trusted by default, including devices already on the site network. The print control network is separate from the office network, so a breach on one side does not reach the printer.

Fourth, a human stays in the loop. The twin advises, and the operator decides whether to pause or reschedule. The twin never closes the loop on its own.
