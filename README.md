Module 3 — Elderly Fall Detection: Edge Inference
Student: Juveriya Tasneem · USN 1NC23CI024
Live demo: https://module-3-elderly-fall-detection-rne4s2.freebuff.site/
A single self-contained HTML file: open `index.html` in any browser (or double-click it).
No build step, no dependencies, no internet required.
What the demo shows
Accelerometer stream from a wearable node, processed on the edge
Threshold + state-machine detection: free-fall below 0.55 g, impact above 2.2 g
Detection states (idle / free-fall / impact / alert) with the decision log
Alert latency measured on the node, and false-alarm handling
Privacy benefit of edge inference: raw motion data stays on the device,
only the alert event is sent out
Open it
Live: https://module-3-elderly-fall-detection-rne4s2.freebuff.site/
Locally: double-click `index.html`
