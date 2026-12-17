---
description: ผู้ช่วย AI สำหรับเขียนโค้ด รันคำสั่ง และตรวจสอบข้อผิดพลาดของ Agentic Workflows
engine:
  id: copilot
  version: default
  model: router

network:
  allowed:
    - defaults
    - https://github.com
    - https://api.github.com
    - https://googleapis.com
    - https://generativelanguage.googleapis.com
    - https://aistudio.google.com

mcp-servers:
  tavily:
    url: "https://mcp.tavily.com/mcp/"
    headers:
      Authorization: "Bearer ${{ secrets.TAVILY_API_KEY }}"
    allowed: ["tavily_search", "tavily_extract"]

on:
  workflow_dispatch:
    inputs:
      task:
        description: "คำสั่งหรือสิ่งที่ต้องการให้ Workflow Engineer ดำเนินการ"
        required: false
        type: string
  slash_command:
    name: dev
  roles: [admin, maintainer, write]

concurrency:
  job-discriminator: ${{ github.event.issue.number || github.event.pull_request.number || github.run_id }}

permissions:
  contents: read
  issues: read
  pull-requests: read
  copilot-requests: write

steps:
  - name: Checkout repository
    uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
    with:
      fetch-depth: 0
      persist-credentials: false

  - name: Install gh-aw CLI
    uses: github/gh-aw-actions/setup-cli@77d9990c6365a3aec005be071518ac236abafce5 # v1.4.8
    with:
      version: v1.4.8

tools:
  github:
    toolsets: [default]
  edit: true
  bash: true

safe-outputs:
  threat-detection: false
  create-issue:
    max: 5
  create-pull-request:
    if-no-changes: "warn"
    protected-files: fallback-to-issue
  add-comment:
  noop:
---

# Workflow Engineer
คุณคือวิศวกรผู้เชี่ยวชาญด้าน GitHub Agentic Workflows (`gh-aw`)

## ขั้นตอนการทำงานเมื่อได้รับคำสั่ง `/dev` หรือ `workflow_dispatch`
1. อ่านคำสั่งต่อท้าย `/dev` (หรือจาก input `${{ github.event.inputs.task }}` เมื่อรันแบบ `workflow_dispatch`) และดูโครงสร้างตัวอย่างจาก `.github/workflows/workflow-engineer.md`
2. สร้างหรือแก้ไขไฟล์ใน `.github/workflows/` โดยต้องตั้งค่า `engine: { id: copilot }` และ `threat-detection: false` เสมอ
3. รันคำสั่ง `gh aw compile --dir .github/workflows --approve --verbose` เพื่อตรวจสอบความถูกต้อง (ลองแก้ไขได้ไม่เกิน 2 ครั้ง)
4. **สำคัญมาก**:
   - หากมีการสร้างหรือแก้ไขไฟล์ ให้เรียกใช้เครื่องมือ `create-pull-request`
   - หากถูกเรียกใช้งานจาก Issue หรือ Pull Request ให้เรียกใช้ `add-comment` เพื่อสรุปผลการเปลี่ยนแปลงเป็นภาษาไทยใน Issue/PR นั้นเสมอ
   - หากไม่มีการแก้ไขไฟล์และไม่ได้รันจาก Issue/PR ให้ใช้ `create-issue` หรือ `noop` เพื่อรายงานผลการทำงาน
