# meeting-minutes skill

Agent Skill ที่เปลี่ยน transcript การประชุมจาก ASR (และ slide, รูปโน้ต, ภาพจากวิดีโอ ถ้ามี) ให้เป็นรายงานการประชุมภาษาไทยแบบ Markdown ที่วางลง Notion ได้

An Agent Skill that turns an ASR meeting transcript into Thai meeting minutes in Markdown.

ทำใน workshop "Everyone's AI Is the Same, Until You Teach It (Part 2)" วันที่ 19 ธ.ค. 2569

## ติดตั้ง

- **Claude.ai:** ดาวน์โหลด [`meeting-minutes.zip`](meeting-minutes.zip) แล้วอัปโหลดที่ Settings > Capabilities > Skills
- **Claude Code:** คัดลอกโฟลเดอร์ [`meeting-minutes/`](meeting-minutes/) ไปไว้ที่ `~/.claude/skills/` (ใช้ได้ทุกโปรเจกต์) หรือ `.claude/skills/` ในโปรเจกต์

## วิธีใช้

แนบไฟล์แล้วพิมพ์ เช่น "ช่วยทำรายงานการประชุมจาก transcript นี้"

| Input | จำเป็นไหม |
|---|---|
| transcript จาก ASR (มี timestamp) | บังคับ |
| รายชื่อผู้เข้าร่วม | บังคับ |
| หัวข้อ, วันที่, วาระ | ไม่บังคับ |
| slide (รูปหรือ PDF) | ไม่บังคับ |
| รูปโน้ต | ไม่บังคับ |
| ภาพจากวิดีโอ `frame-MM-SS.jpg` | ไม่บังคับ |

ถ้ามีแค่ไฟล์เสียงหรือวิดีโอ ต้องถอดเสียงก่อน skill อธิบายทางเลือกไว้ (transcript จาก Meet/Zoom/Teams หรือใช้ Gemini พร้อม prompt สำเร็จรูป)

## ได้อะไร

- หัวรายงาน ผู้เข้าร่วม สรุป 3 บรรทัด
- วาระ พร้อม slide หรือภาพจากวิดีโอแทรกตามหัวข้อ ทุกบรรทัดบอกแหล่งที่มา (`[ประชุม]` `[slide]` `[โน้ต]` `[AI]`)
- มติ, action items (ใคร, ทำอะไร, กำหนดส่ง, timestamp), ประเด็นค้าง
- คำถามถึงผู้ใช้ สำหรับสิ่งที่ไม่แน่ใจ เช่น ใครเป็นคนพูด

ไม่เดาชื่อผู้พูด คนรับงาน หรือกำหนดส่ง ถ้าไม่มีใน input จะเขียนว่า "ไม่ระบุ"

## ปรับให้เข้ากับทีม

แก้ [`references/glossary.md`](meeting-minutes/references/glossary.md) ใส่ชื่อคนในทีม ศัพท์เฉพาะ และคำที่ ASR มักถอดผิด

## ผลทดสอบ

ดู [RESULTS.md](RESULTS.md) (เทียบ Haiku กับ Sonnet, ข้อจำกัดที่ยังมี)
