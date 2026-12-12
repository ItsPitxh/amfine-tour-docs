---
description: Project context, SDLC stage caveats, folder map, and Markdown conversion rules for the A.M.T. Amfine Tour Reservation documentation repository.
---

# AGENTS.md — A.M.T. Amfine Project Documentation

## 1. Project Overview
- **Project Title (TH):** ระบบเว็บแอปพลิเคชันจองโปรแกรมทัวร์สำหรับบริษัทนำเที่ยว เอเอ็มที แอมไฟน์ จำกัด
- **Project Title (EN):** Online Tour Reservation Web Application for A.M.T. Amfine Co., Ltd.
- **Author:** นายพิชฌ์ สินธรสวัสดิ์ (Mr. Pich Sintornswat) · Student ID: `67543210061-7`
- **Advisor:** อาจารย์ นริศ กำแพงแก้ว
- **Program / Courses:** B.Eng. in Software Engineering, RMUTL (`ENGSE212` Software Engineering Project · `ENGSE601`, Semester `2/2569`)
- **Planned Architecture & Domain:**
  - **Tech Stack:** MERN Stack (MongoDB + GridFS for slip storage, Express.js, React/Vite + Tailwind CSS, Node.js), JWT + `bcrypt` authentication, hosted on Vercel / Render / MongoDB Atlas.
  - **External Integration:** LINE Messaging API + Webhook for near-realtime notifications to staff and customers; `.xlsx` / CSV spreadsheet export for sales and traveler reports.
  - **Core Business Workflows:**
    1. **Tour Announcement (`F-01`)** — Staff publish, edit, and manage tour programs, itineraries, full prices, and Early Bird deposit prices.
    2. **Tour Booking & Slip Upload (`F-02`)** — Customers browse/search tours, give PDPA consent, enter primary + group traveler details, pay externally (bank/PromptPay), and upload payment slips with duplicate-slip prevention.
    3. **Post-Booking Verification & Follow-up (`F-03`–`F-07`)** — Staff reconcile slips against the company bank app, approve/reject bookings, track Early Bird remaining balances 10 days before departure, receive/send LINE notifications, view/export reports, collect post-trip ratings/feedback, and enforce Role-Based Access Control (`Customer`, `Staff`, `Admin`) and PDPA protections.

## 2. Current SDLC Stage & Source-of-Truth Caveats
- **Current Stage:** **Requirements Analysis** (moving from initial planning into formal specifications and thesis draft preparation).
- **Caution on `SE-02` (`Project1/SE02/SE-02_Tour_thanit_signed.pdf`):**
  - `SE-02_Tour_thanit_signed.pdf` is the signed **planning-stage proposal** (`ENGSE211`). Use it to understand the baseline problem statement (AS-IS vs. TO-BE), business goals (`BR-01`–`BR-07`), initial 18 use cases, and 6 MongoDB collections (`staffs`, `tour_programs`, `customers`, `bookings`, `payments`, `feedbacks`).
  - **Do NOT treat `SE-02` as final or immutable.** Requirements, rules, and implementation details can evolve during Requirements Analysis and Design. Whenever a business rule or technical detail is not yet confirmed, record it explicitly as a `TBD` item (see Appendix ก in `Documents/SRS.md`) instead of hard-coding guesses.
- **Active Markdown Specifications:** Files inside `Documents/` (starting with `Documents/SRS.md`) are the active working drafts to read and edit for maximum efficiency.

## 3. Repository Structure
- `Documents/` — **Primary Markdown working directory.** Place all converted and drafted Markdown documents here:
  - `Documents/SRS.md` — Completed draft v1.0 converted from `ภาคผนวก/ภาคผนวก ก.docx` and completed using `ตัวอย่าง/SRS-T00.docx`.
- `assets/` — Extracted images and diagrams referenced by Markdown files in `Documents/` (e.g., `assets/srs/usecase-diagram.png`). Always link from `Documents/*.md` using relative paths (`../assets/...`) so previews work both locally and on GitHub.
- `บท/` — Draft Word chapters (`บทที่1.docx`–`บทที่5.docx`).
- `ภาคผนวก/` — Draft Word appendices (`ภาคผนวก ก.docx`, `ภาคผนวก ข.docx`).
- `ส่วนอื่น/` & `เนื้อหาส่วนอื่น/` — Front/back matter drafts (`ผู้จัดทำโครงงาน.docx`, `บรรณานุกรม.docx`) and media (`LOGO.png`, `photo.jpg`).
- `SRS.docx`, `SDD.docx`, `TestCases.docx` — Root-level `.docx` shells *(note: `SDD.docx`, `TestCases.docx`, `ภาคผนวก/ภาคผนวก ข.docx`, and `ส่วนอื่น/บรรณานุกรม.docx` currently contain placeholder headings copied from `บทที่5.docx` and will need proper structure when drafted)*.
- `ตัวอย่าง/` — **Official RMUTL SE templates, thesis manuals, and example files** (`SRS-T00.docx`, `บทที่1.docx`–`บทที่5.docx`, `ส่วนหน้า.docx`, `คู่มือปริญญานิพนธ์ วิศวกรรมซอฟต์แวร์.pdf`, `คู่มือปริญญานิพนธ์ 2568 (คณะวิศวกรรมศาสตร์).pdf`). Consult these whenever filling blank sections or checking required academic headings/tables.
- `Project1/` — Read-only archive of earlier proposal iterations (`SE01`, `SE02`, `SE03`), BPMN/ER/Use Case diagrams, and research papers. Do not modify files in `Project1/`.
- `master.docx` — Master thesis Word compilation file. **DO NOT edit or overwrite `master.docx` unless the user explicitly tells you to.**

## 4. Document Conversion & Authoring Rules
1. **Preserve Author Content & Remove Template Leftovers:** When converting a `.docx` file into `Documents/<Name>.md`, keep everything the user has already written for A.M.T. Amfine, fix obvious typos, and remove any leftover placeholder text copied from imaginary example cases (such as `SE LabBook` / `T00`).
2. **Fill Blank Sections via `ตัวอย่าง/`:** When a draft `.docx` has empty headings or incomplete tables, inspect the matching reference document in `ตัวอย่าง/` (and the thesis manuals if needed) to replicate the exact expected section structure, table columns, and academic Thai tone, tailored to the A.M.T. Amfine project.
3. **Maintain Cross-Document Consistency:** Keep requirement IDs (`BR-01`–`BR-07`, `FR-01.xx`–`FR-07.xx`, `BRL-01`–`BRL-07`, `DR-01`–`DR-05`, `UI-01`–`UI-05`, `SI-01`–`SI-02`, `NFR-01`–`NFR-11`, `UC-01`–`UC-18`, `TBD-01`+) and MongoDB collection/field names consistent with `Documents/SRS.md`.
4. **Media & Diagrams:** Extract embedded `.docx` diagrams into `assets/<doc-name>/` and reference them relatively. For newly drafted diagrams (context, state, sequence, architecture), use GitHub-compatible Mermaid code blocks with quoted node labels when special characters appear.
5. **Leave `master.docx` Untouched:** Never modify `master.docx` until the user explicitly instructs to do so.
6. **Git Hygiene:** Keep `.DS_Store`, `~$*` Office temporary lock files, and `*.tmp` excluded via `.gitignore`.

## 5. Current Handoff Status
- [x] Studied baseline context from `Project1/SE02/SE-02_Tour_thanit_signed.pdf` and workspace files.
- [x] Converted `ภาคผนวก/ภาคผนวก ก.docx` into `Documents/SRS.md` (filled blank sections following `ตัวอย่าง/SRS-T00.docx`, extracted `assets/srs/usecase-diagram.png`, and logged open items `TBD-01`–`TBD-06`).
- [x] Initialized Git repository (`main`) and pushed full workspace to `https://github.com/ItsPitxh/amfine-tour-docs.git`.
- [ ] Apply any user review edits to `Documents/SRS.md`.
- [ ] Convert remaining project documents (`บท/บทที่1..5.docx`, `ภาคผนวก/ภาคผนวก ข.docx`, `ส่วนอื่น/*`, `SDD`, `TestCases`) into Markdown inside `Documents/` using `ตัวอย่าง/` as structural references.
- [ ] Wait for explicit user instruction before touching `master.docx`.
