# Skills For Real Engineers ฉบับภาษาไทย (Kruoop TH Fork)

สกิล AI สำหรับงานวิศวกรรมซอฟต์แวร์ของจริง (ไม่ใช่ vibe coding) จาก **Matt Pocock** เวอร์ชัน Fork ที่อัปเกรดให้ **เข้าใจคำสั่งภาษาไทยและเขียนผลลัพธ์ภาษาไทยได้แม่นขึ้น** ทั้ง 27 สกิลหลัก ใช้ได้กับ Claude Code, Codex, Cursor, GitHub Copilot, Gemini CLI และ agent อื่นที่รองรับมาตรฐาน Agent Skills

> **เครดิตต้นทาง (Upstream Attribution):**
> พัฒนาต้นทางโดย **Matt Pocock** ([AI Hero](https://www.aihero.dev)) ที่ [mattpocock/skills](https://github.com/mattpocock/skills) · สัญญาอนุญาต **MIT License** (ดู [LICENSE](LICENSE))
> เวอร์ชันนี้เป็น **Thai-Enhanced Fork** โดยทีม **BoomBigNose / Kruoop** ([kruoop.com/skills](https://kruoop.com/skills/mattpocock-skills-thai)) ที่ [kruoop-th/mattpocock-skills](https://github.com/kruoop-th/mattpocock-skills)
> README ต้นฉบับภาษาอังกฤษ: [README.en.md](README.en.md)

---

## สิ่งที่อัปเกรดในเวอร์ชันภาษาไทย

1. **วลีไทยใน `description` ของทุกสกิล** เช่น "ดีบักให้หน่อย", "เขียนเทสก่อน", "รีวิวโค้ด", "ทำต้นแบบ", "ซักฉัน" ทำให้ agent หยิบสกิลที่ถูกตัวมาใช้เองเมื่อเราสั่งเป็นภาษาไทย (ต้นฉบับมีแต่วลีอังกฤษ)
2. **คู่มือ `THAI.md` ประจำทุกสกิล** อธิบายเป็นไทยว่าสกิลทำอะไร ใช้ตอนไหน วิธีเรียก และตัวอย่างคำสั่งไทย 3 แบบ พร้อมบรรทัดใน `SKILL.md` ที่สั่งให้ agent อ่านไฟล์นี้ทุกครั้งที่ผู้ใช้คุยไทย
3. **กติกาเขียนผลลัพธ์ภาษาไทย** เช่น คงศัพท์ dev เป็นอังกฤษ (commit, PR, seam), ไม่แปลหัวข้อเทมเพลตที่สกิลอื่นอ่านต่อ (`## Blocked by`), commit message แบบ `fix(cart): แก้ส่วนลดคิดซ้ำ`, user story รูปแบบไทย, ลบข้อมูลส่วนบุคคลตาม PDPA ใน `/handoff`
4. **HTML ภาษาไทยไม่เพี้ยน** สำหรับรายงาน `/improve-codebase-architecture`, บทเรียน `/teach` และ `/prototype`: ตั้ง `lang="th"`, ฟอนต์ Noto Sans Thai / IBM Plex Sans Thai / Sarabun, `line-height` 1.6 ขึ้นไป และห้าม `letter-spacing` ที่ทำให้สระ/วรรณยุกต์ลอย
5. **`/wait-what` อธิบายใหม่เป็นไทยง่าย ๆ** แทน Simplified Technical English เมื่อผู้ใช้คุยไทย และ **`/setup-matt-pocock-skills` ถามภาษาของเอกสาร** แล้วจดไว้ที่ `docs/agents/language.md` ให้ทุกสกิลใช้ภาษาเดียวกัน

โค้ด คำสั่ง สคริปต์ และขั้นตอนการทำงานของต้นฉบับ **ไม่ได้ถูกแก้** ทุกอย่างทำงานเหมือนเดิม

---

## วิธีติดตั้ง

เลือก **วิธีเดียวต่อ agent** และ **อย่าติดตั้งคู่กับชุดต้นฉบับ** `mattpocock-skills` เพราะชื่อสกิลซ้ำกัน จะได้ทุกสกิลมาสองชุด

### Claude Code

```text
/plugin marketplace add kruoop-th/mattpocock-skills
/plugin install mattpocock-skills-thai@kruoop-th
```

### Codex

```bash
codex plugin marketplace add kruoop-th/mattpocock-skills
codex plugin add mattpocock-skills-thai@kruoop-th
```

### GitHub Copilot (CLI)

```bash
copilot plugin marketplace add kruoop-th/mattpocock-skills
copilot plugin install mattpocock-skills-thai@kruoop-th
```

### Gemini CLI (อัปเดตเอง)

```bash
gemini skills install https://github.com/kruoop-th/mattpocock-skills.git --path skills/engineering
gemini skills install https://github.com/kruoop-th/mattpocock-skills.git --path skills/productivity
```

### Cursor, Windsurf, OpenCode, Amp, Pi และ agent อื่น ๆ (อัปเดตเอง)

```bash
npx skills@latest add kruoop-th/mattpocock-skills -a <agent>
```

ตอนตัวติดตั้งถามว่าจะเอาสกิลไหน ให้ติ๊ก `setup-matt-pocock-skills` ด้วย อัปเดตด้วย `npx skills@latest update`

### หลังติดตั้ง: รัน `/setup-matt-pocock-skills` หนึ่งครั้งต่อ repo

agent จะถามว่าใช้ issue tracker อะไร (GitHub, GitLab, ไฟล์ในเครื่อง หรืออื่น ๆ), ใช้ label อะไรตอน triage, เก็บเอกสารไว้ที่ไหน และ (เพิ่มในฉบับไทย) เอกสารจะเขียนภาษาอะไร

---

## เริ่มจากตรงไหนดี

- **มีไอเดียอยากให้ agent สร้าง:** `/grill-with-docs` ให้ซักจนเคลียร์ → `/to-spec` → `/to-tickets` → `/implement` (ข้างในใช้ `/tdd` และปิดด้วย `/code-review`)
- **มีบั๊กยาก ๆ:** พิมพ์ว่า "ช่วยดีบักหน่อย ..." แล้ว agent จะใช้ `diagnosing-bugs` เอง
- **issue ค้างเต็ม tracker:** `/triage`
- **งานใหญ่ยังมองไม่เห็นทาง:** `/wayfinder`
- **ไม่แน่ใจ:** `/ask-matt` แล้วเล่าสถานการณ์เป็นภาษาไทย

## ตัวอย่างคำสั่งภาษาไทย

- `/grill-with-docs อยากเพิ่มระบบคูปองส่วนลดในร้านออนไลน์ ซักให้เคลียร์ก่อนเริ่ม`
- `ช่วยดีบักหน่อย กดปุ่มชำระเงินแล้วบางครั้งเด้ง error 500`
- `ทำแบบ TDD: เพิ่มฟังก์ชันคำนวณค่าส่งตามน้ำหนักและจังหวัดปลายทาง`
- `รีวิวโค้ดตั้งแต่ branch main เทียบกับ spec ใน #50 สรุปเป็นภาษาไทย`
- `/teach สอน TypeScript สำหรับคนที่เขียน JavaScript เป็นแล้ว`

---

## รายการสกิล

แต่ละสกิลมีไฟล์คำสั่งหลัก `SKILL.md` (ต้นฉบับ + บรรทัดชี้ไปคู่มือไทย) และคู่มือไทย `THAI.md`

### Engineering: งานโค้ดประจำวัน

**ผู้ใช้เรียกเอง (User-invoked)**: พิมพ์ `/ชื่อสกิล`

- **[ask-matt](./skills/engineering/ask-matt/SKILL.md)** ([คู่มือไทย](./skills/engineering/ask-matt/THAI.md)): ถามว่าควรใช้สกิลไหน
- **[grill-with-docs](./skills/engineering/grill-with-docs/SKILL.md)** ([คู่มือไทย](./skills/engineering/grill-with-docs/THAI.md)): ซักไอเดียให้คม พร้อมจดศัพท์และ ADR
- **[triage](./skills/engineering/triage/SKILL.md)** ([คู่มือไทย](./skills/engineering/triage/THAI.md)): คัดแยก issue และ PR ให้พร้อมส่งต่อ agent
- **[improve-codebase-architecture](./skills/engineering/improve-codebase-architecture/SKILL.md)** ([คู่มือไทย](./skills/engineering/improve-codebase-architecture/THAI.md)): หาจุดปรับโครงสร้างโค้ดให้ลึกขึ้น
- **[setup-matt-pocock-skills](./skills/engineering/setup-matt-pocock-skills/SKILL.md)** ([คู่มือไทย](./skills/engineering/setup-matt-pocock-skills/THAI.md)): ตั้งค่า repo ก่อนใช้สกิลสายวิศวกรรม
- **[to-spec](./skills/engineering/to-spec/SKILL.md)** ([คู่มือไทย](./skills/engineering/to-spec/THAI.md)): สรุปบทสนทนาเป็น spec แล้วลง issue tracker
- **[to-tickets](./skills/engineering/to-tickets/SKILL.md)** ([คู่มือไทย](./skills/engineering/to-tickets/THAI.md)): แตกงานเป็น ticket แบบ tracer bullet
- **[wayfinder](./skills/engineering/wayfinder/SKILL.md)** ([คู่มือไทย](./skills/engineering/wayfinder/THAI.md)): วางแผนงานใหญ่ที่หมอกยังลง
- **[implement](./skills/engineering/implement/SKILL.md)** ([คู่มือไทย](./skills/engineering/implement/THAI.md)): ลงมือทำงานตาม spec หรือ ticket
- **[implement-spec](./skills/engineering/implement-spec/SKILL.md)** ([คู่มือไทย](./skills/engineering/implement-spec/THAI.md)): ทำทั้ง spec ในรอบเดียวด้วย subagent ขนาน
- **[retro](./skills/engineering/retro/SKILL.md)** ([คู่มือไทย](./skills/engineering/retro/THAI.md)): ทบทวนหลังจบ session เพื่อปรับสภาพแวดล้อมของ agent

**agent เรียกเองได้ (Model-invoked)**: agent หยิบมาใช้เองเมื่อเจองานที่ตรง หรือพิมพ์เรียกก็ได้

- **[diagnosing-bugs](./skills/engineering/diagnosing-bugs/SKILL.md)** ([คู่มือไทย](./skills/engineering/diagnosing-bugs/THAI.md)): ไล่หาสาเหตุบั๊กยากอย่างมีวินัย
- **[tdd](./skills/engineering/tdd/SKILL.md)** ([คู่มือไทย](./skills/engineering/tdd/THAI.md)): เขียนเทสก่อน ทีละสไลซ์ แดง-เขียว-รีแฟกเตอร์
- **[prototype](./skills/engineering/prototype/SKILL.md)** ([คู่มือไทย](./skills/engineering/prototype/THAI.md)): ทำต้นแบบทิ้งได้ เพื่อตอบคำถามดีไซน์
- **[research](./skills/engineering/research/SKILL.md)** ([คู่มือไทย](./skills/engineering/research/THAI.md)): หาข้อมูลจากแหล่งต้นทาง แล้วสรุปเป็นไฟล์อ้างอิง
- **[domain-modeling](./skills/engineering/domain-modeling/SKILL.md)** ([คู่มือไทย](./skills/engineering/domain-modeling/THAI.md)): สร้างและเกลาภาษากลางของโปรเจกต์
- **[codebase-design](./skills/engineering/codebase-design/SKILL.md)** ([คู่มือไทย](./skills/engineering/codebase-design/THAI.md)): ภาษากลางสำหรับออกแบบ deep module
- **[code-review](./skills/engineering/code-review/SKILL.md)** ([คู่มือไทย](./skills/engineering/code-review/THAI.md)): รีวิวโค้ดสองแกน มาตรฐาน + ตรง spec
- **[pr](./skills/engineering/pr/SKILL.md)** ([คู่มือไทย](./skills/engineering/pr/THAI.md)): เขียนคำอธิบาย Pull Request ให้เห็นภาพ
- **[wizard](./skills/engineering/wizard/SKILL.md)** ([คู่มือไทย](./skills/engineering/wizard/THAI.md)): สร้าง bash wizard พาคนทำขั้นตอนที่ agent ทำแทนไม่ได้

### Productivity: เครื่องมือทำงานทั่วไป

**ผู้ใช้เรียกเอง (User-invoked)**: พิมพ์ `/ชื่อสกิล`

- **[grill-me](./skills/productivity/grill-me/SKILL.md)** ([คู่มือไทย](./skills/productivity/grill-me/THAI.md)): ให้ AI ซักถามแผนจนเคลียร์
- **[handoff](./skills/productivity/handoff/SKILL.md)** ([คู่มือไทย](./skills/productivity/handoff/THAI.md)): สรุปบทสนทนาเพื่อส่งต่อให้ agent ตัวถัดไป
- **[teach](./skills/productivity/teach/SKILL.md)** ([คู่มือไทย](./skills/productivity/teach/THAI.md)): ให้ AI สอนเรื่องใหม่แบบต่อเนื่องหลาย session
- **[to-questionnaire](./skills/productivity/to-questionnaire/SKILL.md)** ([คู่มือไทย](./skills/productivity/to-questionnaire/THAI.md)): แปลงเรื่องที่ตอบเองไม่ได้เป็นแบบสอบถาม
- **[wait-what](./skills/productivity/wait-what/SKILL.md)** ([คู่มือไทย](./skills/productivity/wait-what/THAI.md)): งง! อธิบายใหม่แบบง่าย ๆ

**agent เรียกเองได้ (Model-invoked)**: agent หยิบมาใช้เองเมื่อเจองานที่ตรง หรือพิมพ์เรียกก็ได้

- **[grilling](./skills/productivity/grilling/SKILL.md)** ([คู่มือไทย](./skills/productivity/grilling/THAI.md)): สัมภาษณ์ซักจี้ทีละรอบจนเข้าใจตรงกัน
- **[writing-for-agents](./skills/productivity/writing-for-agents/SKILL.md)** ([คู่มือไทย](./skills/productivity/writing-for-agents/THAI.md)): เขียนเอกสารให้ agent อ่าน (สกิล, AGENTS.md)

สกิลในโฟลเดอร์ `skills/misc/`, `skills/in-progress/` และ `skills/deprecated/` คงไว้ตามต้นฉบับ (ยังไม่แปล และไม่อยู่ในปลั๊กอิน)

---

## ข้อควรทราบ

- ไฟล์คำสั่งหลัก (`SKILL.md`) ยังเป็นภาษาอังกฤษตามต้นฉบับ เพื่อให้พฤติกรรมของ agent เหมือนต้นฉบับทุกอย่าง ส่วนภาษาไทยเพิ่มผ่าน `description` และ `THAI.md`
- เอกสารประกอบใน `docs/` ยังเป็นภาษาอังกฤษตามต้นฉบับ
- คุณภาพผลลัพธ์ขึ้นอยู่กับโมเดล AI ที่ใช้
- แจ้งปัญหาของฉบับไทยได้ที่ [kruoop.com/skills](https://kruoop.com/skills/mattpocock-skills-thai) ส่วนปัญหาของตัวสกิลต้นฉบับ แจ้งที่ [mattpocock/skills](https://github.com/mattpocock/skills/issues)
