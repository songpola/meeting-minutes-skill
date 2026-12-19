# meeting-minutes skill

Agent Skill ที่เปลี่ยน transcript การประชุมจาก ASR (และ slide, รูปโน้ต, ภาพจากวิดีโอ ถ้ามี) ให้เป็นรายงานการประชุมภาษาไทยแบบ Markdown ที่วางลง Notion ได้

An Agent Skill that turns an ASR meeting transcript into Thai meeting minutes in Markdown.

ทำใน workshop "Everyone's AI Is the Same, Until You Teach It (Part 2)" วันที่ 19 ธ.ค. 2569

## ติดตั้ง

- **Claude.ai:** ดาวน์โหลด [`meeting-minutes.zip`](meeting-minutes.zip) แล้วอัปโหลดที่ Settings > Capabilities > Skills
- **Claude Code:** คัดลอกโฟลเดอร์ [`meeting-minutes/`](meeting-minutes/) ไปไว้ที่ `~/.claude/skills/` (ใช้ได้ทุกโปรเจกต์) หรือ `.claude/skills/` ในโปรเจกต์
- **Microsoft Teams (Microsoft 365 Copilot):** ดูหัวข้อ [ใช้กับ Teams Copilot](#ใช้กับ-teams-copilot)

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

**ถ้ามีแค่ไฟล์เสียงหรือวิดีโอ** skill จะถามว่าจะเอา transcript มาจากไหน แล้วเสนอทางเลือก (ดู [`references/no-asr.md`](meeting-minutes/references/no-asr.md)):
- **ASR API ของคุณเอง:** ให้ URL กับ API key แล้ว Claude ส่งไฟล์ไปถอดเสียงเอง (ต้องเปิด code execution และ server ต้องเข้าถึงได้จากอินเทอร์เน็ต)
- **วิดีโอ YouTube ที่มีคำบรรยาย:** ใช้คำบรรยายเป็น transcript ได้ (ทดสอบแล้วใช้ได้)
- **transcript จาก Meet, Zoom หรือ Teams**
- **Gemini หรือ AI ที่ฟังเสียงได้:** ถอดเสียงด้วย prompt สำเร็จรูปแล้วส่งกลับมา

## ได้อะไร

- หัวรายงาน ผู้เข้าร่วม สรุป 3 บรรทัด
- วาระ พร้อม slide หรือภาพจากวิดีโอแทรกตามหัวข้อ ทุกบรรทัดบอกแหล่งที่มา (`[ประชุม]` `[slide]` `[โน้ต]` `[AI]`)
- มติ, action items (ใคร, ทำอะไร, กำหนดส่ง, timestamp), ประเด็นค้าง
- คำถามถึงผู้ใช้ สำหรับสิ่งที่ไม่แน่ใจ เช่น ใครเป็นคนพูด

ไม่เดาชื่อผู้พูด คนรับงาน หรือกำหนดส่ง ถ้าไม่มีใน input จะเขียนว่า "ไม่ระบุ"

## ใช้กับ Teams Copilot

Microsoft 365 Copilot รองรับ Agent Skills รูปแบบเดียวกับ Claude จึงใช้ zip เดียวกันได้ (ยังไม่ได้ทดสอบบน Copilot)

**ต้องมี**
- license Microsoft Copilot (Premium) เพราะ Copilot Chat แบบ Basic ใช้ skill ไม่ได้
- tenant ที่ไม่ได้เปิด Purview Information Barriers

**ติดตั้ง**
1. เปิด Copilot (ใน Teams หรือ m365.cloud.microsoft) แล้วไปที่หน้าจัดการ skills
2. อัปโหลด `meeting-minutes.zip` (หรือไฟล์ `SKILL.md` อย่างเดียวก็ได้ แต่จะไม่มี glossary กับตัวอย่าง)
3. ถ้าจะใช้กับ agent ใน Copilot Studio ให้เพิ่ม skill ใน agent นั้น (skill ใช้ได้เฉพาะ agent ที่เพิ่มไว้)

**ใช้กับประชุมใน Teams**
1. เปิด Transcription ตอนประชุม Teams จะแยกชื่อผู้พูดจากบัญชีให้เอง
2. หลังประชุม ดาวน์โหลด transcript (.docx หรือ .vtt) จากแท็บ Recap
3. แนบ transcript, รายชื่อผู้เข้าร่วม และ slide (ถ้ามี) ใน Copilot แล้วขอรายงานการประชุม

**ข้อควรรู้**
- Teams มี Intelligent Recap อยู่แล้ว skill นี้ช่วยเพิ่มรูปแบบรายงานภาษาไทย, tag แหล่งที่มา, การแทรก slide และกฎไม่เดาคนรับงานหรือกำหนดส่ง
- Copilot ใช้โมเดลคนละตัวกับ Claude อาจทำตามกฎได้ไม่ครบ ควรตรวจชื่อผู้พูดและ action items ก่อนส่งต่อ

ที่มา: [Build skills for Microsoft 365 Copilot Chat](https://learn.microsoft.com/plugins/build-copilot-chat-skills), [Copilot Studio skills](https://learn.microsoft.com/microsoft-copilot-studio/agents-experience/skills-overview)

## ปรับให้เข้ากับทีม

แก้ [`references/glossary.md`](meeting-minutes/references/glossary.md) ใส่ชื่อคนในทีม ศัพท์เฉพาะ และคำที่ ASR มักถอดผิด

## ผลทดสอบ

ดู [RESULTS.md](RESULTS.md) (เทียบ Haiku กับ Sonnet, ข้อจำกัดที่ยังมี)
