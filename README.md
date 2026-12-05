# Smith Micro-Home Twin — ITAI-4371 Capstone Portfolio

**Jonathan Smith — Digital Twins and Virtual Simulation, Fall 2026**

## The one question

One 3D concrete print station prints one wall panel, Wall_01 (3.0 m long, 0.25 m thick, 2.4 m high), for a single story 3D printed micro home. The question this twin answers: if concrete material delivery is delayed by 30 minutes, does the panel still finish printing inside the scheduled print window?

The print operator and site lead use the answer. If the twin shows the panel will miss the window, the operator pauses the print before the curing window closes or reschedules the pour, instead of finding out after a layer has already cured wrong.

## What is in this repo

- `slides/` — the 7 slide talk deck (PDF), 5 to 7 minute talk
- `model/` — AnyLogic model link and run notes (baseline vs fault)
- `assets/` — Wall_01 OpenUSD asset (`.usda`) and the Blender source (`.blend`)
- `docs/` — the design document (PDF, all 6 sections) and the Responsible AI note
- `labs/` — one README per lab: Lab 1, Lab 2, Lab 3, Lab 4, Lab 5
- `final-reflection.md` — what the term built, and what I would do differently

## The five capstone deliverables

1. **Slides** — 7 slides, 5 to 7 minute talk, hard stop at 7 minutes.
2. **Model** — AnyLogic TwinCheckpoint model: Source, Queue, Seize, Delay, Release, Sink. Batches every 30 minutes, one layer set about 20 minutes, 480 minute runs. Baseline vs fault (arrivals 30 to 60 minutes), one parameter changed.
3. **Asset** — Wall_01.usda plus Lab3_Smith_Jonathan.blend, built in Blender at real metric size.
4. **Responsible AI** — the Weekly 3 note: telemetry spoofing threat, four layer safeguards, human in the loop.
5. **Portfolio** — this repo.

## The Twin Checkpoint

The Twin Checkpoint (Nov 15) is the first half of this capstone: the same AnyLogic model, the same Wall_01 asset, and the same design document. The checkpoint was missed, but the work carried straight into the capstone. Nothing in the model was rebuilt. It was finished here.
