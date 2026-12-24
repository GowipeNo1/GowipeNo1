# Prabhakaran S

Applied AI engineer and co-founder at Eldrion in Chennai, India. [LinkedIn](https://www.linkedin.com/in/prabhakaran-s-ai/)

I build software that lets people check what an AI system did. In Praxis, every rule has to match its source word for word. In Pulse, a model can read an invoice field, but only code can calculate the tax.

## Start here

| Project | Who it's for | How it works |
| --- | --- | --- |
| [WhimprFlow-Desk](https://github.com/GowipeNo1/WhimprFlow-Desk) | People who want to dictate into the app they're using | Whisper transcribes speech on the device. A language model cleans up the text before it lands at the cursor. An independent desktop prototype inspired by Wispr Flow. |
| [Praxis](https://github.com/GowipeNo1/praxis) and [Praxis CLI](https://github.com/GowipeNo1/praxis-cli) | Engineering teams using coding agents | Compiles project decisions into rules with exact quotes, source links and a named reviewer. The CLI connects the workspace to coding tools through MCP. |
| [Eldrion Pulse](https://github.com/GowipeNo1/eldrion-pulse) | Small businesses preparing GST invoices | Reads work orders, routes uncertain fields for review and calculates totals with exact decimals before sending invoices to ERPNext. |

## What I test

I tested how well Praxis picks out team rules from GitHub discussions. Precision measures the share of selected rules that were genuine. It was 0.750 on Ruff, the project I tuned it on, and 0.058 on Flask, a project it hadn't seen. The difference in how maintainers wrote their decisions mattered.

## More projects

- [EduAttend](https://github.com/GowipeNo1/Attendance-SRM) and [SATA](https://github.com/GowipeNo1/Sata-Solver) cover university attendance and scheduling. I used Google OR-Tools to generate timetables and built an editor that checks for clashes as lectures move.
- [Call review prototype](https://github.com/GowipeNo1/recovery-compliance-mvp) helps a reviewer check flagged passages against transcripts. A Hindi text matching bug led me to preserve Devanagari vowel signs when removing punctuation.
- [Eldrion architecture](https://github.com/GowipeNo1/eldrion-architecture) collects engineering decisions, diagrams and standards.

## Driver-assistance research

My work spans [lane detection and curvature estimation](https://github.com/GowipeNo1/Lane-Detection-ADAS), adaptive cruise control and steering control.

My co-authors and I used the last 10 detections to [track lanes through gaps in camera input](https://github.com/GowipeNo1/Building-Tracking-Resilience-in-ADAS-A-Memory-Based-Approach-using-LC-YOLO-and-Temporal-Buffers). In software testing, projected path accuracy was 91.4% during 500 ms with the camera view removed. Our paper was accepted at ICICDA 2026.

## Tools I use

Python, TypeScript, SQL and C++ for implementation. FastAPI, PostgreSQL, Next.js, Docker and Google Cloud Run for applications. PyTorch, TensorRT and Ollama for research and evaluation.
