# Tutor Profile Page — Handoff Notes
# Last worked on: 2026-03-06 (sessions 3 & 4)
# File: tutor-profile-full.html (attached separately)

## WHAT THIS IS
A standalone HTML/CSS/JS single-file tutor profile page.
It has 6 tabs. The main one we were building is "Teaching Experience".

## CURRENT STATE OF THE FILE
The attached tutor-profile-full.html is ~90% reconstructed from transcripts.
It works but a few session-4 features may be incomplete or missing.

---

## TEACHING EXPERIENCE TAB — ARCHITECTURE

### How it works
- User clicks "Add Teaching Position"
- Each position block has: Country selector → conditional USA or India UI
- Multiple positions can be added

### USA flow
1. Select state(s) taught → each state shows its standard (from USA_STATE_STANDARDS)
2. IB toggle → shows IB programme selector if checked
3. Cambridge toggle → shows Cambridge programme selector if checked
4. AP toggle → shows AP courses selector (MAY BE INCOMPLETE in current file)
5. Subject(s) taught per state

### India flow
1. Toggle: "I worked with a national curriculum" (e.g. NCERT, CBSE, IB, Edexcel)
   - If YES → shows national curriculum selector + optional state board selector
   - If NO → shows state board only selector
2. Each row has: curriculum/board name + years of experience → generates a badge

---

## KEY DATA STRUCTURES (all in the <script> block)

### USA_STATE_STANDARDS
All 50 states with:
- `standard`: full name of the state's framework
- `ccss`: boolean (does it align with Common Core)
Example: `"Georgia": { standard: "Georgia Standards of Excellence (GSE)", ccss: false }`

### TE_DATA
```javascript
TE_DATA = {
  USA: { states: [...all 50 states...] },
  India: {
    nationalCurricula: ["CBSE", "CISCE/ICSE", "NIOS", "IB PYP/MYP/DP", "Cambridge IGCSE", ...],
    stateBoards: ["Andhra Pradesh — BSEAP", "Bihar — BSEB", ... all 30 boards ...]
  }
}
```

### USA_OVERLAY_PROGRAMS (may be in file, may need adding)
```javascript
const USA_OVERLAY_PROGRAMS = [
  { group: "International Programmes", items: ["IB PYP", "IB MYP", "IB DP", "Cambridge IGCSE", "Cambridge AS & A Level", ...] },
  { group: "Advanced / College-Level Courses", items: ["College Board AP", "Dual Enrolment"] },
  { group: "Test Prep Frameworks", items: ["SAT / ACT Prep", "PSAT"] },
]
```

---

## KEY FUNCTIONS

| Function | What it does |
|---|---|
| `teAddSubject()` | Adds a new teaching position block |
| `teHandleCountry(id)` | Shows USA or India section based on country selection |
| `teAddUSAState(id)` | Adds a state row with curriculum dropdown |
| `teToggleIB(id)` | Shows/hides IB programme section |
| `teToggleCambridge(id)` | Shows/hides Cambridge programme section |
| `teAddIBProgramme(id)` | Adds IB programme row |
| `teAddCambridgeProgramme(id)` | Adds Cambridge programme row |
| `teHandleNational(id)` | India: shows national vs state-board-only flow |
| `teAddNationalBoard(id)` | India: adds a national curriculum row |
| `teAddStateBoard(id, section)` | India: adds a state board row |
| `teBoardBadge(rowId)` | Updates the summary badge for a board row |
| `teShow(id, show)` | Utility: add/remove 'visible' class |

---

## WHAT'S CONFIRMED WORKING
- India section — full national + state board logic with badges
- USA section — state selector, state standard display
- IB toggle + programme selector
- Cambridge toggle + programme selector
- USA_STATE_STANDARDS data (all 50 states)
- Add/remove rows for all board types

## WHAT MAY NEED FIXING / COMPLETING
1. **AP toggle** — was added in the last session but patches may not have applied cleanly.
   Should be a toggle like IB/Cambridge: "I taught AP courses" → shows AP subject list
2. **US Teacher Certification dropdown** — was being added at end of session 4.
   Should show certification types (state license, PRAXIS, edTPA etc.)
3. **One unclosed `<div>`** — minor structural issue, find and fix if anything looks off
4. **USA curriculum display** — when a state is selected, should show the state standard name
   as a label/badge. Check `teUpdateBadge()` is wired up correctly.

---

## HOW TO CONTINUE IN A NEW CHAT
1. Upload `tutor-profile-full.html`
2. Say: "Continue building this tutor profile page — see TUTOR_PROFILE_HANDOFF.md for context"
3. Paste this .md file content or upload it
4. Describe what's broken or what to add next

## THINGS TO ADD AFTER FIXING
- AP courses toggle (like IB/Cambridge toggles)
- US teacher certification dropdown  
- Possibly: "years of experience" for each state row
- Possibly: export/preview of the full profile summary
