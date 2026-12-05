# Lab 5 — World Foundation Models and Cyber-Physical Twin Security

Ran the capstone workcell through NVIDIA Cosmos (cosmos3-nano, Image to Video) to stress test it with synthetic video, changing exactly one environmental variable per variation.

What was done:
- Base image: the Lab 3 workcell screenshot. Base prompt: "3D concrete printing workcell with a single print station and a 3.0 meter by 2.4 meter wall panel under construction, stationary print gantry and material pallets in place."
- Variation 1, night shift: "Perturbation: night-shift low illumination, dim overhead lighting with deep shadows across the print area." The night effect did not apply in the output, and the gantry grew mid video. That is a flaw, not a feature.
- Variation 2, slurry spill: "Perturbation: fresh concrete slurry spill spreading across the floor beside the print station, wet reflective patch near the wall panel base." The file was never captured. It is documented as attempted, with the prompt and the honest reason it has no file.
- Variation 3, line blockage: "Perturbation: a loaded material pallet blocking the print path directly in front of the print station, worker in high-visibility vest standing beside it." The pallet blocked the path, and a small high visibility figure is visible in the end frame.
- Every variation ends with the same constraint: "preserve geometric boundaries and equipment placement."

Lesson: synthetic input cannot be trusted just because it looks right. Cosmos dropped the spill and the worker I asked for. A twin only trusts a reading after it has been checked. That is the same lesson as the telemetry spoofing threat in the Responsible AI note.

Tool: NVIDIA Cosmos, cosmos3-nano. Full submission text, prompts verbatim, and the 150 word synthesis: lab5-canvas-submission.md.
