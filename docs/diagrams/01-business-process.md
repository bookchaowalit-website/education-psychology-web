# 01 — Business process (As-Is / To-Be)

education-psychology-web คือหน้าอ่านฝั่ง browser (psychology.bookchaowalit.com) ที่มีบันทึกแนวคิดจิตวิทยา 5 รายการ ให้กรองตามธีม บันทึก prompt ที่ชอบและเขียนโน้ตส่วนตัวไว้ใน localStorage ของเครื่องผู้ใช้เท่านั้น

Last reviewed: 2026-11-28 · commit `efcf846`

## As-Is (จากโค้ดวันนี้)

```mermaid
flowchart TD
  PR["push or PR to main"] --> CI["GitHub Actions: shared ci-node + shared security scan"]
  MAIN["merge or push to main"] -->|"Vercel Git link, verified 2026-11-28 (separate from ci.yml, not gated by it)"| PROD["production = efcf846 via Vercel Git; main is ahead only by docs/ commits"]
  USER["visitor request"] --> PAGE["GET / : PsychologyView, theme = all"]
  PAGE --> LOAD["after mount: useStoredState reads psychology-saved-prompts-v1 and psychology-notes-v1, parseSaved and parseNotes validate"]
  LOAD -->|"missing, corrupt or storage blocked"| INIT["keep empty defaults, page still works"]
  LOAD -->|"valid saved prompts found"| MARGIN
  PAGE --> THEME["visitor picks a theme chip: conceptsForTheme"]
  THEME --> CARDS["each concept card: definition, everyday example, reflection prompt"]
  CARDS --> SAVE["Save this prompt: toggleSaved"]
  SAVE --> MARGIN["Your margin lists saved prompts, each with a note textarea (max 1000 chars, clipNote, blank removed)"]
  MARGIN --> PERSIST["effect writes JSON to localStorage, errors swallowed"]
  MARGIN --> REMOVE["Remove: toggleSaved off, only the saved-prompt list changes; the note text stays in localStorage and returns if the prompt is saved again"]
  MARGIN --> CLEAR["clearing the note textarea deletes that note"]
  PAGE -.->|"runtime error, only if NEXT_PUBLIC_SENTRY_DSN set"| SENTRY["Sentry, errors only, scrubEvent strips request, user, query strings"]
  PAGE --> SEO["robots.ts and sitemap.ts built from lib/site.ts, NEXT_PUBLIC_SITE_URL validated"]
```

Sources: `app/page.tsx`, `components/psychology-view.tsx`, `lib/concepts.ts`, `lib/use-stored-state.ts`, `lib/site.ts`, `lib/sentry.ts`, `next.config.ts`, `PRODUCT.md`

ข้อเท็จจริงจากโค้ด: ไม่มี network call ของตัวเอง ข้อมูลโน้ตไม่ออกจากเครื่อง (ข้อยกเว้นเดียวคือรายงานข้อผิดพลาดไป Sentry เมื่อกำหนด DSN, ตัด request/user/query string ตาม `scrubEvent`). หน้าแสดงทุกแนวคิดในธีมที่เลือกเป็นการ์ดพร้อมกัน; `nextConcept` ("Turn the page") มีใน `lib/concepts.ts` แต่ `components/psychology-view.tsx` ไม่เรียก ต่างจาก PRODUCT.md และ `docs/UPGRADE-PLAN.md` ที่เล่าถึง index และปุ่ม "Turn the page". production = efcf846 ผ่าน Vercel Git (ตรวจ 2026-11-28); main HEAD 64605db นำหน้าเฉพาะ commit ใน docs/.

## To-Be (docs/UPGRADE-PLAN.md §Backlog และ PRODUCT.md §Live URL)

```mermaid
flowchart TD
  PUSH["push to main"] --> CI["GitHub Actions: shared ci-node + shared security scan"]
  PUSH --> VERCEL["Vercel Git deploy to psychology.bookchaowalit.com"]
  VERCEL --> PAGE["GET / : PsychologyView"]
  PAGE --> THEME["theme filter"]
  THEME --> CARDS["more than 5 concepts, each with a source / further-reading line"]
  CARDS --> SAVE["Save prompt and private note in localStorage (unchanged)"]
  PAGE --> CRISIS["footer: pointer to local crisis-support services"]
  CI --> SMOKE["Playwright smoke test: theme, concept, save"]
```

Sources: `docs/UPGRADE-PLAN.md`, `PRODUCT.md`

## Gap

| ID | As-Is → To-Be | Status | Owner | Evidence |
|---|---|---|---|---|
| G1 | 5 แนวคิด ไม่มีบรรทัดแหล่งอ้างอิง → เพิ่มแนวคิดพร้อม source / further-reading ต่อรายการ (P1) | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog |
| G2 | footer ไม่มีลิงก์ช่วยเหลือยามวิกฤต → เพิ่ม pointer ไปบริการท้องถิ่น (P2) | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog |
| G3 | ไม่มี browser smoke test (มีแต่ Vitest) → Playwright smoke: theme, concept, save (P2) | todo | claude | `docs/UPGRADE-PLAN.md` §Backlog; `tests/` มีเฉพาะ Vitest |
| G4 | Vercel ไม่มี Git link, deploy ด้วย CLI → push to `main` deploy เอง | done | owner | `PRODUCT.md` §Live URL and deploy state (owner action D9); Vercel API 2026-11-28: project `bookchaowalit-psychology-frontend` Git link → `bookchaowalit-website/education-psychology-web`, production branch `main` |
| G5 | เอกสารบอกว่ามี index และ "Turn the page" แต่โค้ดแสดงทุกการ์ดและไม่เรียก `nextConcept` → แก้เอกสารให้ตรงโค้ด | todo | claude | `components/psychology-view.tsx`; `lib/concepts.ts` `nextConcept` |

## Open questions

- ไม่มีคำถามค้างเรื่อง deploy: production = efcf846 via Vercel Git; main HEAD 64605db is ahead only by docs/ commits (ตรวจกับ Vercel API 2026-11-28)
