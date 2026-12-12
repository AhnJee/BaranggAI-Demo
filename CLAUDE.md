# Ingat BarangAI: project context

## What this is
A clickable demo for our application to the UNDP–Tencent Youth AI4SDGs Impact Challenge 2027 (deadline 31 Dec 2026, Bangkok time). Team: Prince Gian B. Alicudo and Krystal Emerald A. Pedro, University of the Cordilleras, Baguio City. Live at https://ahnjee.github.io/BaranggAI/ (GitHub Pages, main branch, root).

## The product
A barangay disaster dashboard (typhoon and flood only; no heat) for people who can't receive or act on warnings alone: no phone, disability, very old, living alone.
- Registry: BHWs register people with consent. Each record: needs, phone access, language, hazard zone, address, access notes, what to bring, "how to tell them", optional family contact, direct-alert format.
- Responders: each purok has one assigned barangay responder (tanod, BHW or kagawad) plus a backup. Residents are assigned by purok. Family/neighbours are NOT helpers, only an optional contact.
- AI does three jobs: (1) reads the PAGASA/NDRRMC bulletin (signal, area, deadline); the officer marks each field ✓ Correct or ✗ Wrong; (2) ranks who goes first with an explainable score: priority = hazard × need × difficulty − support, need +1 if no phone; (3) sorts responders' SMS replies (Taglish/Ilocano, e.g. "Nena 2", "Corazon: di makalabas") into safe / evacuated / needs rescue / unclear. Urgency is never lowered automatically. An officer approves every step.
- Alerts: each responder gets ONE SMS with their ranked list. Residents with their own phone also get an automated direct alert by need: blind, low vision, can't read or memory loss → voice call; deaf or others → SMS; no own phone → none (responder tells them in person). No picture cards, no sign-language videos.
- Flow: START TYPHOON RESPONSE → ① Check bulletin → ② Who goes first → ③ Send alerts → ④ Replies → ⑤ Everyone safe? Rescue teams A/B/C are separate from responders and are assigned per person.
- Next phase (not built yet unless asked): an MDRRMO town view showing totals per barangay and only escalated rescues.

## Rules for any change
- index.html is a single self-contained file: no build step, no frameworks, no new libraries. Fonts from Google Fonts only.
- Keep the design: navy band (#2c4867), cool grey page, off-white cards, Oswald title, Courier Prime labels, Atkinson Hyperlegible body text.
- All people, places, bulletins and replies are made up and labelled as such. Never add real survey data, real names or the signed endorsement letter to this repo (it's public).
- Must work at 400px wide with no sideways scrolling, and on a laptop.
- Accessible: real buttons and labels, keyboard use, Escape closes sheets, colour never the only signal.
- Keep on-screen text short (one line per step); explanations belong in the pitch, not the UI.
- Keep the honesty notes: the demo uses pattern matching in place of the AI, and the Ilocano/Tagalog wording is a draft for native speakers to check.
- Plain English in the UI; Tagalog/Ilocano only in messages.
- After any change: check there are no console errors and the full flow still works, then commit with a short clear message. Ask before pushing.
- Do only what is asked. If you think something else should change, suggest it first and wait for a yes.
- Never remove the human checkpoints: the officer checks every bulletin field, approves before any alert is sent, and urgency is never lowered automatically. Simplify them, don't skip them.
- Keep the explainable priority score available (it can sit behind a "Show score" button). It is part of our responsible-AI pitch.
- No UI translations (Filipino/Ilocano) until a native speaker has checked them.
- Don't add accounts, logins or messages to residents beyond the direct alerts already described.
