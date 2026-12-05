# Lab 4 — Make the Job Shop Move

Built a JobShop model in AnyLogic and ran it twice, changing exactly one variable between runs. This lab was the practice run for the capstone model: same Source, Queue, Service, Sink shape, time in minutes.

What was done:
- Model: pallets arrive at the receiving dock, move to storage, wait, get retrieved by forklift, and leave through the Sink.
- Baseline: 5 forklifts. Fault: 1 forklift. One variable changed. Arrival spacing, delay, run length, and seed all stayed the same.
- Root cause found and fixed during the build: in this model the number inside exponential() acts as an arrival rate, not a wait time, so the Source reads exponential(0.2) for one pallet every 5 minutes.

Real run numbers (180 simulated minutes, seed 1):

| | Baseline (5 forklifts) | Fault (1 forklift) |
|---|---|---|
| Forklift utilization | 5% | 26% |
| Storage at end of run | 7 pallets | 5 pallets |
| Sink throughput | 34 | 38 |
| Pallets generated | 41 | 43 |

The hypothesis was half confirmed: utilization rose about five times, but the queue did not back up, because one forklift kept up with the slow arrival rate. For a real warehouse twin, that supports spending capital on storage space instead of a second forklift, and staffing one operator for this dock at this arrival rate.

Tool: AnyLogic Cloud. Full write-up: lab4-writeup.md.
