# Lab 3 — Capstone Asset Pipeline and Generative 3D Analysis

Built the Wall_01 panel in Blender at real metric size, from primitive volumes, and exported it as OpenUSD.

What was done:
- Panel built at true size: 3.0 m long, 0.25 m thick, 2.4 m high.
- Transforms applied so scale reads 1.0, 1.0, 1.0.
- Parts use hierarchical names so the twin can address each part on its own: Wall_01_ShellPanel, Wall_01_OpeningDoor, Wall_01_CoreUtility.
- Exported as OpenUSD ASCII (Wall_01.usda) and inspected the schema: the prim hierarchy, the transforms, and the part tokens survived the export.
- Two screenshots: the Blender viewport with the Outliner expanded, and the .usda schema in a text editor.

Tool: Blender 3.6.23. Files: Lab3_Smith_Jonathan.blend, Wall_01.usda (in `assets/`).

Lesson from this lab: the build was solid, but the write-up needed a distinct Technical Abstract section. Every write-up since then gets checked against the rubric line by line before it goes in.
