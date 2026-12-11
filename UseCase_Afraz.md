# Use Case – Stop & Check (Afraz)

**Feature:** Stop & Check, a link, message and QR code safety check.
A PWID pastes a message or link, or scans a QR code, before acting on it. SafeStep checks it straight away and shows a plain-language result (Safe / Looks risky / Very risky) with reasons and what to do next. Each check is saved so they can look back at it, add a note or delete it.

**Contents**
1. Personas
2. UC-1: Check a suspicious message
3. UC-2: Check a QR code
4. CRUD operations
5. Design flaws
6. Traceability
7. AI collaboration record

---

## 1. Personas

**Sam Lim (primary user, PWID)**
- 24, mild intellectual disability, lives with his mum in Jurong West, works part-time at a café.
- Uses WhatsApp and his phone camera daily. Often scans QR codes for menus, parcels and event sign-ups.
- Reads short sentences best; prefers icons and voice.
- Pain point: panics at "urgent" messages, and can't tell where a link or QR code really goes.
- Goal: "I just want to know if it's a trick before I open it, by myself."

---

## 2. UC-1: Check a suspicious message

| | |
|---|---|
| **Actors** | Sam (primary), System |
| **Goal** | Know if a message or link is safe before acting, and understand why |
| **Trigger** | Sam gets an urgent or strange message or link |

**Scenario:** On his way to work, Sam gets an SMS saying his parcel is on hold and he must pay S$1.50 in 10 minutes. He feels rushed, so he opens SafeStep and pastes the message before tapping the link.

### Preconditions
1. Sam has a SafeStep account and is logged in.
2. Sam has received a message or link he is unsure about.
3. The red-flag word list and lookalike-site list are loaded in the system.

### Postconditions
- **Success:** A new check is saved with the message, source, risk level, reasons and action taken. Sam sees the result and what to do next.
- **Failure:** Nothing is saved, and Sam sees a friendly message telling him what to do.

### Main flow
1. Sam taps **Stop & Check** on Home, then **Check a message**.
2. System shows a box: "Paste or type the message you got".
3. Sam pastes: "Your parcel is on hold. Pay S$1.50 within 10 min: bit.ly/sg-parcel" and taps the source **SMS**.
4. System checks the message is 1–2,000 characters.
5. System shows a short calm pause: "Take a breath. Checking for you…"
6. System scans for red-flag words ("within 10 min", "pay"), a shortened link (bit.ly) and lookalike website names → **Very risky** 🔴.
7. System shows the result with up to 3 plain reasons (e.g. "It says you must act in 10 minutes. Scammers rush you.") and a 🔊 **Listen** button.
8. System shows actions: **Don't click, delete it** / **I'm still not sure**.
9. Sam taps **Don't click, delete it**.
10. System saves the check and shows "Well done for checking! 👍".

### Alternate flows
- **A1 – Safe (step 6):** No red flags → green ✅ "Looks safe. If they ask for money or a code, check again." Check saved.
- **A2 – Looks risky (step 6):** Some warning signs → yellow ⚠️ "Looks risky" with reasons. Continue from step 8.
- **A3 – Still not sure (step 9):** System shows 3 simple tips (e.g. "Real companies never rush you to pay in minutes"), then offers **Call ScamShield 1799**.
- **A4 – Voice input (step 3):** Sam taps 🎤 and reads the message aloud; text appears and he confirms it.
- **A5 – User who needs more help (step 7):** For a user like Ali, who reads less, the result is read aloud straight away and only one big button is shown: **Don't open it**.

### Exception flows
- **E1 – Empty or too long (step 4):** "Please paste the message first" / "Paste only the part that worries you." Nothing saved.
- **E2 – Already clicked (step 8):** Sam taps **I already clicked** → System shows simple steps: don't type in any more details, close the page, call ScamShield 1799.
- **E3 – Save fails (step 10):** "We couldn't save this check, but the result is still correct."

---

## 3. UC-2: Check a QR code

| | |
|---|---|
| **Actors** | Sam (primary), System, Link-check service (third-party safe-browsing API, secondary) |
| **Goal** | Know where a real-life QR code leads before opening it, and keep track of his scans |
| **Trigger** | Sam sees a QR code on a poster, flyer, lift notice, parcel slip, restaurant menu or event sign-up |

**Scenario:** Sam sees a poster in his lift at Blk 12: "Free $50 NTUC voucher – scan now!". He wants the voucher but isn't sure the poster is real, so he scans it with SafeStep instead of his normal camera.

### Preconditions
1. Sam is logged in.
2. Sam's phone has a camera, or he has a photo of the QR code.
3. The lookalike-site list and red-flag rules are loaded in the system.

### Postconditions
- **Success (scan):** A new scan is saved with the link, where it leads, risk level, reasons and date. The link is **not** opened unless Sam chooses to.
- **Success (view):** Sam sees his past scans and the full details of the one he picked.
- **Success (update):** The note or location is saved on the scan.
- **Success (delete):** The scan is permanently removed from his list.
- **Failure:** Nothing is saved or changed, and Sam sees why.

### Main flow
1. Sam taps **Stop & Check** on Home, then **Check a QR code**.
2. System asks to use the camera and shows a square: "Point at the QR code".
3. Sam points his phone at a QR code on a lift poster: "Free $50 NTUC voucher – scan now!".
4. System reads the QR code and finds a link. It does **not** open it.
5. System follows the link's redirects without opening the page for Sam, asks the link-check service, and checks: shortened link, lookalike website, page asking for personal info (IC number) or a download.
6. System finds the link goes to "ntuc-vouchers-sg.xyz" (not the real site) and the page asks for an IC number → **Very risky** 🔴.
7. System shows in plain words: "This goes to **ntuc-vouchers-sg.xyz**. This is not the real NTUC website." with up to 3 reasons (e.g. "It asks for your IC number. A free voucher should not need this.") and a 🔊 **Listen** button.
8. System shows actions: **Don't open it** / **Open anyway**.
9. Sam taps **Don't open it**.
10. System saves the scan and shows "Well done for checking! 👍" with **Add a note**.
11. Sam taps **Add a note** and types "Lift poster, Blk 12".
12. System checks the note is under 100 characters and saves it on the scan.

### Alternate flows
- **A1 – Safe (step 6):** Link goes to a known, real website and asks for nothing personal → green ✅ "This goes to **www.mcdonalds.com.sg**. Looks safe." with **Open it**.
- **A2 – Looks risky (step 6):** Shortened link or a page that asks to download an app → yellow ⚠️ "Looks risky" with reasons. Continue from step 8.
- **A3 – Upload a photo (step 2):** Sam taps **Use a photo** and picks a picture of the QR code from his gallery. Continue from step 4.
- **A4 – Sticker on top (step 6):** Sam taps **This QR was stuck on top of another one**, or the system sees two QR codes in the photo → result is at least **Looks risky** with the reason "Scammers paste fake QR stickers over real ones. Ask the shop staff."
- **A5 – Plain text, no link (step 4):** "This QR code has only words, not a website" and shows the text. Scan saved as **Safe** (no link).
- **A6 – Duplicate scan (step 4):** Same QR scanned before → "You checked this on 3 Dec. It was Very risky." with **See old check** / **Check again**.
- **A7 – See past scans:** Sam taps **My QR scans** → list, newest first: risk colour, where it leads, note, date. He can type to search (e.g. "Blk 12") or tap a colour chip to filter. He taps one to see the full result.
- **A8 – Delete a scan (A7):** Sam taps **Delete** → "Delete this scan? You can't get it back." → **Yes, delete** removes it; **No, keep it** goes back.
- **A9 – Re-scan (A6 or A7):** Sam taps **Check again** → System re-checks the same link and updates the risk level, reasons and date on the existing scan (no duplicate is made).
- **A10 – Open anyway (step 8):** Sam taps **Open anyway** → "Are you sure? Don't type your IC number or password." → **Yes, open** opens the link; scan saved with action "Opened".

### Exception flows
- **E1 – Blurry or unreadable QR (step 4):** "We can't read this QR code. Move closer and hold still." with **Scan again**. Nothing saved.
- **E2 – Camera blocked (step 2):** Sam said no to the camera → "SafeStep needs the camera to scan. Turn it on in Settings, or use a photo instead." with **Use a photo** (A3).
- **E3 – Can't reach the link (step 5):** Website doesn't load → "We couldn't check where this goes. Don't open it for now." Scan saved as **Looks risky** so Sam can **Re-scan** later.
- **E4 – Note too long (step 12):** "Keep it under 100 letters." Note not saved.
- **E5 – Scan not found (A7):** Already deleted or not Sam's → "We can't find this scan", back to the list.

---

## 4. CRUD operations

| Operation | Use case | What it does | Validation |
|---|---|---|---|
| **Create** | UC-1, UC-2 steps 3–10 | Saves a new message check, or a new QR scan: link, where it leads, risk level, reasons, action | Message 1–2,000 chars; source from list; QR must be readable; link must start with http/https (else saved as text, A5); same link for the same user is not saved twice (A6) |
| **Read** | UC-1 result, UC-2 steps 6–7, A6, A7 | Shows the result and reasons; lists Sam's past QR scans (search and filter) and one scan in full | Only Sam can view his own checks and scans |
| **Update** | UC-2 steps 11–12, A9, E3 | Adds or edits a note/location (e.g. "lift poster, Blk 12"), or re-checks a scan and updates its result | Note ≤ 100 chars; risk level only Safe / Looks risky / Very risky; owner only |
| **Delete** | UC-2 A8 | Permanently removes a scan | Confirmation required; owner only |

**Data saved (for the Flask + SQLite build)**
- `MessageCheck`: id, user_id, message, source, risk_level, reasons, action, created_at
- `QRScan`: id, user_id, raw_content, is_link, final_url, risk_level, reasons, note, action, scanned_at, updated_at
- QR is read in the browser (e.g. html5-qrcode); Flask follows redirects with `requests` (no page is shown) and calls a safe-browsing API.

---

## 5. Design flaws

| Flaw | Impact | How we reduce it |
|---|---|---|
| Sam must remember to open SafeStep instead of his normal camera | He may scan and open a link before thinking of SafeStep | Big Home button, home-screen shortcut, practise the habit in MINDS sessions |
| Red-flag rules and lookalike list can miss new scam sites | A risky link may show "Safe" | "Safe" still reminds him not to type his IC number or password |
| False alarms on real links (e.g. real shortened links) | Sam may stop trusting the app | Always show where it leads and why, in plain words |
| A fake sticker over a real QR can lead to a real-looking page | System may not spot the sticker from the photo | "Stuck on top" button (UC-2 A4) and tip to ask shop staff |
| Delete is permanent | He may lose proof of a scam poster to report | Clear warning before deleting |

---

## 6. Traceability

Links each part of this feature back to the problem statement and the team's business needs (BN).

| Requirement | Problem statement point | Business need | Where it is met |
|---|---|---|---|
| Calm pause and "Don't open it" before any link opens | Protective friction at high-risk moments | BN-1 | UC-1 step 5; UC-2 steps 4, 8, A9 |
| Show where a QR code really leads before opening it | Protective friction | BN-1 | UC-2 steps 4–7, A4 |
| Plain-word reasons, icons and Listen button | Explain risk simply, without blame | BN-2 | UC-1 step 7, A4; UC-2 step 7 |
| Safe / Looks risky / Very risky result | Explain risk simply | BN-2 | UC-1 step 6, A1, A2; UC-2 step 6, A1, A2 |
| Sam checks by himself; only he sees, edits or deletes his scans | Privacy and independence | BN-4 | UC-2 A7, A8; CRUD Read/Delete |
| Notes, search and re-scan help Sam spot repeat scam posters | Explain risk simply | BN-2 | UC-2 steps 11–12, A6, A7, A9 |
| Simpler result for a user who needs more help | Changing support needs | BN-5 | UC-1 A5 |

| Use case | Persona | CRUD | Design flaw it relates to |
|---|---|---|---|
| UC-1 | Sam (Ali in A5) | Create, Read | Remembering to open the app; missed scams; false alarms |
| UC-2 | Sam | Create, Read, Update, Delete | Remembering to use SafeStep; fake stickers; permanent delete |

---

## 7. AI collaboration record

| Item | Details |
|---|---|
| **AI tools used** | Claude (Anthropic) for drafting and reviewing the use cases; Figma for the clickable prototype |
| **Sections AI-assisted** | Persona, wording of UC-1 and UC-2 flows and exceptions, CRUD validation, design flaws, traceability |
| **What the AI produced** | A first draft with personas, flows and CRUD, then a review against the Week 9 use case rubric that listed gaps (missing scenarios, an external actor, re-scan, search and filter, scan not found) |
| **What I changed or rejected, and why** | • Replaced the 3 questions in UC-1 with an instant Safe / Looks risky / Very risky check, to match the prototype. • Swapped the DBS example for a fake parcel SMS, and removed Ask Mum and Call DBS, so my feature does not overlap teammates' bank, supporter and alert features. • Removed Mdm Lim and Sam's bank details from the persona for the same reason. • **Rejected** "Manage my past checks" as UC-2 because it was too simple, and replaced it with "Check a QR code". • **Rejected** AI ideas for UC-2 (scam report board, practice drills, safe senders, red-flag word list) because they overlapped the Learning, Help/Alert or teammates' contact features. • Added the fake QR sticker design flaw and left BN-3 out of traceability because it belongs to a teammate. • Removed the screen list, user journey table and wireframe prompt because the team said they were not needed. |
| **Self-check** | ☑ Actors ☑ Scenarios ☑ Pre/postconditions ☑ Main, alternate and exception flows ☑ CRUD with validation ☑ Traceable to business needs |
| **Peer review** | Li Chengzheng (9 Dec 2026): (1) UC-1 still described the 3 questions, but the prototype uses an instant checker → **Done (11 Dec):** UC-1 now uses the instant check. (2) Add an alternate flow for a user who needs more help, such as Ali → **Done (11 Dec):** UC-1 A5. |
