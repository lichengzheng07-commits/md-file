# Use Case – Stop & Check (Afraz)

**Feature:** Stop & Check, a link and message safety check.
A PWID pastes a suspicious message into the app, takes a short calm pause, answers 3 yes/no questions, and gets a plain-language result with what to do next. Each check is saved so they can look back at it, update it or delete it.

**Contents**
1. Personas
2. UC-1: Check a suspicious message
3. UC-2: Manage my past checks
4. CRUD operations
5. Design flaws
6. Traceability
7. AI collaboration record

---

## 1. Personas

**Sam Lim (primary user, PWID)**
- 24, mild intellectual disability, lives with his mum in Jurong West, works part-time at a café.
- Uses WhatsApp, PayNow and the DBS app daily. Manages his own savings (about S$2,000).
- Reads short sentences best; prefers icons and voice.
- Pain point: panics at "urgent" messages and can't tell which are real.
- Goal: "I don't want Mum to check my phone. I just want to know if it's a trick."

**Mdm Lim (supporter)**
- 56, Sam's mum, works full-time, can't watch his phone during the day.
- Goal: keep Sam safe without taking away his independence.
- Only sees a check if Sam chooses to send it to her.

---

## 2. UC-1: Check a suspicious message

| | |
|---|---|
| **Actors** | Sam (primary), Mdm Lim (only if Sam asks), System |
| **Goal** | Know if a message is safe before acting, and understand why |
| **Trigger** | Sam gets an urgent or strange message, link, or request for money or a code |

### Preconditions
1. Sam has a SafeStep account and is logged in.
2. Sam has received a message, link or call he is unsure about.
3. The red-flag word list is loaded in the system.

### Postconditions
- **Success:** A new check is saved with the message, source, answers, risk level, reasons and action taken. Sam sees the result and what to do next.
- **Success (Ask Mum):** Mdm Lim is notified about this one check only.
- **Failure:** Nothing is saved, and Sam sees a friendly message telling him what to do.

### Main flow
1. Sam taps **Stop & Check** on Home.
2. System shows a box: "Paste or type the message you got".
3. Sam pastes: "Your DBS account is locked. Verify within 10 min: bit.ly/dbs-verify" and taps the source **SMS**.
4. System checks the message is 1–2,000 characters.
5. System shows a **5-second calm pause**: "Take a breath. You are safe." Next is disabled until it ends.
6. System asks 3 questions, one per screen, each with **Yes / No / Not sure**:
   - Is it telling you to hurry? → Sam: Yes
   - Is it asking for money, a code (OTP) or a password? → Sam: Yes
   - Do you know who sent this for sure? → Sam: No
7. System scans for red-flag words ("verify within", "10 min", "bit.ly") and combines them with Sam's answers → **Looks risky** 🟠.
8. System shows the result with up to 3 plain reasons (e.g. "It says you must act in 10 minutes. Scammers rush you.") and a 🔊 **Listen** button.
9. System shows actions: **Don't click, delete it** / **Call DBS using the number on your card** / **Ask Mum** / **I'm still not sure**.
10. Sam taps **Don't click, delete it**.
11. System saves the check and shows "Well done for checking! 👍".

### Alternate flows
- **A1 – Looks okay (step 7):** Few red flags and safe answers → green ✅ "Looks okay. If they ask for money or a code, check again." Check saved.
- **A2 – Be careful (step 7):** Some warning signs → yellow ⚠️ "Be careful" with reasons. Continue from step 9.
- **A3 – Ask Mum (step 10):** Sam taps **Ask Mum** → System shows "Mum will see this check only" → Sam taps **Send** → Mdm Lim is notified, check saved as "Asked for help".
- **A4 – Still not sure (step 10):** System shows 3 simple tips (e.g. "Banks never ask for your OTP"), then offers **Ask Mum** or **Call ScamShield 1799**.
- **A5 – Voice input (step 3):** Sam taps 🎤 and reads the message aloud; text appears and he confirms it.

### Exception flows
- **E1 – Empty or too long (step 4):** "Please paste the message first" / "Paste only the part that worries you." Nothing saved.
- **E2 – Already clicked or paid (step 9):** Sam taps **I already clicked / paid** → System shows urgent steps: call your bank's 24-hour hotline, don't share more codes, call ScamShield 1799, **Ask Mum now**.
- **E3 – Save fails (step 11):** "We couldn't save this check, but the result is still correct."

---

## 3. UC-2: Manage my past checks

| | |
|---|---|
| **Actors** | Sam (primary), System |
| **Goal** | Look back at old checks, record what happened, delete ones he doesn't need |
| **Trigger** | Sam wants to review a check or note what happened after it |

### Preconditions
1. Sam is logged in.
2. Sam has done at least one check (UC-1). If not, see A1.

### Postconditions
- **Success (view):** Sam sees his checks and the full details of the one he picked.
- **Success (update):** "What happened" and the note are saved on the check with today's date.
- **Success (delete):** The check is permanently removed from his list.
- **Failure:** No change is made, and Sam sees why.

### Main flow
1. Sam taps **My Checks** on Home.
2. System lists his checks, newest first: risk colour, source, first few words, date.
3. Sam taps "Your DBS account is locked…".
4. System shows the full check (message, answers, risk level, reasons) with **Add what happened** and **Delete**.
5. Sam taps **Add what happened**, picks **I blocked the sender** and types "They sent again today".
6. System checks the choice is valid and the note is under 300 characters, then saves.
7. System shows "Saved! 👍" with the update on the check.

### Alternate flows
- **A1 – No checks yet (step 2):** "You haven't checked anything yet" with a **Stop & Check** button (goes to UC-1).
- **A2 – Search or filter (step 2):** Sam types "DBS" or taps the **Looks risky** chip; the list filters instantly.
- **A3 – Change what happened (step 5):** If an outcome already exists, it's pre-filled and Sam edits it.
- **A4 – Delete (step 5):** Sam taps **Delete** → "Delete this check? You can't get it back." → **Yes, delete** removes it; **No, keep it** goes back.

### Exception flows
- **E1 – Invalid input (step 6):** "Please tap what happened" / "Keep it under 300 letters." Nothing saved.
- **E2 – Check not found (step 3):** Deleted or not Sam's → "We can't find this check", back to the list.

---

## 4. CRUD operations

| Operation | Use case | What it does | Validation |
|---|---|---|---|
| **Create** | UC-1 | Saves a new check: message, source, 3 answers, risk level, reasons, action | Message 1–2,000 chars; source from list; all 3 questions answered |
| **Retrieve** | UC-1 result, UC-2 list, search, filter, details | Shows Sam's checks and one check in full | Only Sam can view his checks (Mdm Lim only sees ones he sends) |
| **Update** | UC-2 steps 5–7 | Adds or changes "what happened" and a note | Outcome from list; note ≤ 300 chars; owner only |
| **Delete** | UC-2 A4 | Permanently removes a check | Confirmation required; owner only |

---

## 5. Design flaws

| Flaw | Impact | How we reduce it |
|---|---|---|
| Sam must remember to open the app; a web app can't catch SMS or WhatsApp messages | He may click before thinking of SafeStep | Big Home button, home-screen shortcut, practise the habit in MINDS sessions |
| Red-flag words can miss new or subtle scams | A risky message may show "Looks okay" | Sam's answers also count; "Looks okay" still reminds him to check again if asked for money |
| False alarms on real messages | Sam may stop trusting the app | Show reasons, and offer "Call the bank using the number on your card" |
| Sam may answer questions wrongly | Risk level could be off | "Not sure" counts as a warning sign; icons and Listen on every question |
| Delete is permanent | He may lose proof needed for the bank or police | Clear warning before deleting |

---

## 6. Traceability

Links each part of this feature back to the problem statement and the team's business needs (BN).

| Requirement | Problem statement point | Business need | Where it is met |
|---|---|---|---|
| Forced calm pause before acting | Protective friction at high-risk moments | BN-1 | UC-1 step 5 |
| 3 simple questions about hurry, money/code, sender | Protective friction | BN-1 | UC-1 step 6 |
| Plain-word reasons, icons and Listen button | Explain risk simply, without blame | BN-2 | UC-1 step 8, A5 |
| "Looks okay" / "Be careful" / "Looks risky" result | Explain risk simply | BN-2 | UC-1 step 7, A1, A2 |
| Ask Mum with one tap | Easy help, consented alerts | BN-3 | UC-1 A3, E2 |
| Mum sees only the check Sam sends | Privacy and independence | BN-4 | UC-1 A3, CRUD Retrieve |
| Sam can update or delete his own checks | Privacy and independence | BN-4 | UC-2 steps 5–7, A4 |
| Searchable history to learn from | Explain risk simply | BN-2 | UC-2 A2 |

| Use case / part | Personas | CRUD | Design flaw it relates to |
|---|---|---|---|
| UC-1 | Sam, Mdm Lim | Create, Retrieve | Remembering to open the app; false alarms; wrong answers |
| UC-2 | Sam | Retrieve, Update, Delete | Permanent delete |

---

## 7. AI collaboration record

**AI tool used:** Claude (Anthropic), as a drafting partner.
Wireframe tool: _to be added once Figma work starts_.

| Section | AI-assisted? | What AI produced | How it was evaluated, changed or rejected |
|---|---|---|---|
| Personas | Yes | Sam and Mdm Lim, based on the project guidebook and business needs | Cut a third persona (admin) and shortened details to keep the file focused on the user and supporter |
| UC-1 | Yes | Main flow with 11 steps, 5 alternate flows, 3 exception flows, pre/postconditions | Trimmed extras (phone-call and session flows); kept steps one line each; checked step numbers match the alternate and exception flows |
| UC-2 | Yes | Main flow with 7 steps, 4 alternate flows, 2 exception flows, pre/postconditions | Reduced to what the CRUD needs: view, update, delete |
| CRUD | Yes | Table of the four operations with validation | Dropped the admin rule table because the check uses a built-in word list |
| Design flaws | Yes | 9 flaws with impact and fix | Reduced to the 5 strongest and most relevant |
| Traceability | Yes | Mapping to problem statement and BN-1 to BN-4 | Left out BN-5 because this feature does not address it |
| Removed on request | – | Screen list, user journey table and wireframe prompt | Removed because the team said they were not needed |

**Self-check:** ☐ Actors ☐ Pre/postconditions ☐ Main, alternate and exception flows ☐ CRUD ☐ Traceable to business needs
**Peer review by:** ____________ and ____________ (comments and date)
