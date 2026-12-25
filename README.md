<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/horizon-dark.svg">
  <img src="assets/horizon-light.svg" width="100%" alt="Prabhakaran S | Applied AI Engineer and co-founder at Eldrion | Chennai, India">
</picture>

I build AI tools that show their evidence. In **Praxis**, every rule has to match its source word for word. In **Pulse**, AI reads work orders and ordinary code calculates every rupee.

[LinkedIn](https://www.linkedin.com/in/prabhakaran-s-ai/) · [All repositories](https://github.com/GowipeNo1?tab=repositories) · [Engineering decisions](https://github.com/GowipeNo1/eldrion-architecture)

## Selected builds

<table>
  <tr>
    <td width="64" align="center"><img src="assets/voice.svg" width="44" alt=""></td>
    <td><strong><a href="https://github.com/GowipeNo1/WhimprFlow-Desk">WhimprFlow-Desk</a></strong><br>Hold a key, speak and release it to type at the cursor. Whisper transcribes on the device, then a language model cleans up the draft. An independent desktop prototype inspired by Wispr Flow.</td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/rules.svg" width="44" alt=""></td>
    <td><strong><a href="https://github.com/GowipeNo1/praxis">Praxis</a></strong><br>I built this after repeatedly explaining the same decisions to coding agents. It turns discussions and code into rules with source links and a named reviewer. <a href="https://github.com/GowipeNo1/praxis-cli">Explore the CLI →</a></td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/invoice.svg" width="44" alt=""></td>
    <td><strong><a href="https://github.com/GowipeNo1/eldrion-pulse">Eldrion Pulse</a></strong><br>Turns work orders into GST invoices for small businesses. Uncertain fields go to a person. Failed ERPNext postings are saved for another attempt.</td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/calendar.svg" width="44" alt=""></td>
    <td><strong><a href="https://github.com/GowipeNo1/Attendance-SRM">EduAttend</a></strong><br>One sighting at a classroom door is too little evidence to mark attendance. EduAttend checks the period and a second sighting. <a href="https://github.com/GowipeNo1/Sata-Solver">SATA</a> builds timetables and checks clashes as lectures move.</td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/calls.svg" width="44" alt=""></td>
    <td><strong><a href="https://github.com/GowipeNo1/recovery-compliance-mvp">Call review prototype</a></strong><br>Matches AI flags to transcript evidence for a human reviewer. A bug in Hindi text matching taught me why stripping punctuation needs to preserve Devanagari vowel signs.</td>
  </tr>
  <tr>
    <td width="64" align="center"><img src="assets/lane.svg" width="44" alt=""></td>
    <td><strong><a href="https://github.com/GowipeNo1/Lane-Detection-ADAS">Lane detection</a></strong><br>Transforms a camera frame into an overhead view, then follows lane markings to estimate road curvature and lateral position.</td>
  </tr>
</table>

## What changed on an unfamiliar project

I tested how well Praxis picks team rules out of GitHub discussions. Precision measures the share of selected rules that were genuine.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/precision-dark.svg">
  <img src="assets/precision-light.svg" width="100%" alt="Praxis precision was 0.750 on Ruff, the tuning project, and 0.058 on Flask, an unseen project.">
</picture>

On **Ruff**, where I tuned the system, precision was **0.750**. On **Flask**, a project it had never seen, it was **0.058**. Ruff maintainers tended to spell out rules in full sentences. Flask discussions were more conversational.

## Half a second without a camera

My co-authors and I kept the last **10 lane detections** in memory. In software testing, projected path accuracy was **91.4%** during a **500 ms** gap with the camera view removed.

[Read the lane-tracking implementation →](https://github.com/GowipeNo1/Building-Tracking-Resilience-in-ADAS-A-Memory-Based-Approach-using-LC-YOLO-and-Temporal-Buffers) · Paper accepted at ICICDA 2026

## Tools I work with

**Applications** &nbsp; `Python` `TypeScript` `FastAPI` `Next.js` `PostgreSQL`<br>
**AI and vision** &nbsp; `MCP` `Ollama` `PyTorch` `TensorRT` `C++`<br>
**Testing and deployment** &nbsp; `pytest` `Playwright` `Docker` `Cloud Run`
