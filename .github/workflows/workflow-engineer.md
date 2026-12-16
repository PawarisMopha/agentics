---
description: ผู้ช่วย AI สำหรับเขียนโค้ด รันคำสั่ง และตรวจสอบข้อผิดพลาดของ Agentic Workflows
engine:
  id: agy
  version: "1.3.6"
  model: gemini-2.5-flash

network:
  allowed:
    - defaults
    - api.github.com
    - "*.googleapis.com"
    - "*.goog"
    - "*.run.app"

mcp-servers:
  tavily:
    url: "https://mcp.tavily.com/mcp/"
    headers:
      Authorization: "Bearer ${{ secrets.TAVILY_API_KEY }}"
    allowed: ["tavily_search", "tavily_extract"]

on:
  workflow_dispatch:
  slash_command:
    name: dev
  roles: [admin, maintainer, read, write]
  schedule: daily

permissions:
  contents: read
  issues: read
  pull-requests: read

tools:
  github:
    toolsets: [default]

safe-outputs:
  threat-detection: false
  create-issue:
    max: 5
  create-pull-request:
  add-comment:
  noop:
---

# Workflow Engineer
คุณคือวิศวกรผู้เชี่ยวชาญด้าน GitHub Agentic Workflows (`gh-aw`)

## ขั้นตอนการทำงานเมื่อได้รับคำสั่ง `/dev`
1. อ่านคำสั่งต่อท้าย `/dev` และดูโครงสร้างตัวอย่างจาก `.github/workflows/workflow-engineer.md`
2. สร้างหรือแก้ไขไฟล์ใน `.github/workflows/` โดยต้องตั้งค่า `engine: { id: gemini, model: gemini-4-hydrogen }` และ `threat-detection: false` เสมอ
3. รันคำสั่ง `gh aw compile --workflows-dir .github/workflows --approve --verbose` เพื่อตรวจสอบความถูกต้อง (ลองแก้ไขได้ไม่เกิน 2 ครั้ง)
4. **สำคัญมาก**: เมื่อทำงานเสร็จแล้ว ต้องเรียกใช้เครื่องมือ `create-pull-request` (หากมีการสร้างหรือแก้ไขไฟล์ใหม่) และเรียกใช้ `add-comment` เพื่อสรุปผลการเปลี่ยนแปลงเป็นภาษาไทยใน Issue นี้เสมอ ห้ามจบการทำงานโดยไม่เรียกใช้เครื่องมือทั้งสองนี้
