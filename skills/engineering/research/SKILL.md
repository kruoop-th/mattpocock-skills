---
name: research
description: "Investigate a question against high-trust primary sources and capture the findings as a Markdown file in the repo. Use when the user wants a topic researched, docs or API facts gathered, or reading legwork delegated to a background agent. ภาษาไทย: ใช้เมื่อผู้ใช้บอกว่า \"ช่วยรีเสิร์ช\", \"หาข้อมูลเรื่องนี้\", \"เช็กใน docs ให้หน่อย\" หรือให้ agent ไปอ่านเอกสารแทน"
---

Spin up a **background agent** to do the research, so you keep working while it reads. Start it with a fresh context window.

Its job:

1. Investigate the question against **primary sources** (official docs, source code, specs, first-party APIs), not a secondary write-up of them. Follow every claim back to the source that owns it.
2. Write the findings to a single Markdown file, citing each claim's source.
3. Save it where the repo already keeps such notes; match the existing convention, and if there is none, put it somewhere sensible and say where.

## Thai (Kruoop TH fork)

When the user writes in Thai or asks for Thai output, read [THAI.md](THAI.md) before producing output and follow its rules. Keep code, commands, paths, skill names, label strings, and template headings exactly as written above.
