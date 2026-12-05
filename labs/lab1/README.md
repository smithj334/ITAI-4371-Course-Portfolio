# Lab 1 — Industrial Digital Twin Architectural Mapping

This lab maps the five tier architecture of the capstone digital twin: one 3D concrete printing arm printing a single wall panel, Wall_01, for a single-story 3D-printed micro-home. The panel is 3.0 m long, 0.25 m thick, and 2.4 m high, with a shell, a door opening, and a utility core junction. The twin answers one question: if concrete material delivery is delayed by 30 minutes, does the panel still finish printing within the scheduled print window?

The five tiers, mapped to this print station:

1. Physical Asset: the print station itself, the robotic arm and print head, and the Wall_01 panel it is printing.
2. Sensing Layer: a curing timer tracking each layer's cure state, and a thermal check on the curing wall. In a live system these would be temperature and cure sensors on the wall. In this build they are timers standing in for sensors.
3. Data Pipeline: sensor readings travel to the virtual model through a broker (MQTT, OPC-UA, or HTTP). In this build the pipeline is modeled, not live. The numbers are stated assumptions standing in for sensor feeds.
4. Virtual Model: an AnyLogic discrete-event model (Source, Queue, Seize, Delay, Release, Sink) for how the print behaves over time. The print station is a Seize, Delay, Release sequence standing in for a single Service block, because this AnyLogic editor has no Service block. The Wall_01 OpenUSD asset carries the panel's shape and size.
5. Control / Feedback Loop: the model answers the one question, and the operator acts on it: pause the print or reschedule the pour. In a live twin this loop would close on its own. Here the operator stays in the loop and makes the call.

Tool: draw.io. The map is the architecture the rest of the term builds on, and the same five tiers structure the capstone design document.
