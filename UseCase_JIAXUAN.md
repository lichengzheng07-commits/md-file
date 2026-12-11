# UC-3: Check a caller with our secret question (Safe Word Verifier)

| | |
|---|---|
| **Student** | Jia Xuan |
| **Team** | SafeStep (Afraz, Jia Xuan, Li Chengzheng, Adam) · IT1125 Web Development Project · Dell InnovateDash AY2026 S2 |
| **Client** | Dell Technologies × MINDS |
| **Feature** | Trusted Contact & Secret Verification Management (guidebook 2.3: Trusted Supporter & Consent Management), with full CRUD |

**In one line:** when someone who *sounds* like a trusted person asks for money, a code or personal details, Aisha pauses and checks them with a secret question agreed in person, then gets a safe next step.

---

## 1. How this use case links to the team

| Linked to | How |
|---|---|
| **UC-04 Profile & Support Level** (Li) | Aisha logs in with her UC-04 account. Her **support level** sets the answer mode (More help → picture choices by default). Her **privacy settings** decide if and when a helper is told. |
| **UC-1 Stop & Check** (Afraz) | If the request came as a text or link, she can also check the message itself (A7). |
| **UC-5 Think Before Paying** (Adam) | If the caller still wants money after a match, **"They want money"** opens UC-5 (step 7). |
| **Business needs** | **BN-3 Tell real family from fake voices** (main); BN-1 Stop scams at the risky moment (5-second pause); BN-2 Families help without taking over (consented alerts); BN-4 An app every PWID can use (choice mode, read aloud). |
| **Problem statement** | (1) Protective friction · (3) Easy help and consented alerts · (4) Privacy and independence · (5) Support levels and accessibility |

---

## 2. Actors and personas

| Actor (role) | Persona | Type |
|---|---|---|
| **PWID user** | Aisha Rahman, 24 | Primary, human |
| **Trusted Contact** (helper) | Mdm Salmah (Mum), Mr Rahman (Dad), Ms Priya (MINDS support worker) | Secondary, human |
| **Caller** | Unknown. Says they are Mum or another contact. May be a scammer using an AI-cloned voice. | Secondary, human (outside the app) |
| **Notification service** (SMS / push) | none (external system) | Secondary, external system |
| **Phone dialer** | none (the phone's own call app; simulated in the prototype) | Secondary, external system |

**System under design:** the SafeStep web app. It is the system being described, **not an actor**.

### A1. PWID user = Aisha, 24 (primary actor)

| | Aisha |
|---|---|
| **Who** | 24, mild intellectual disability. Lives with her mum and dad in Bedok. Works part-time packing orders through a MINDS employment programme. |
| **Characteristics** | Understands short sentences and icons best. Finds typing long answers tiring. Trusts familiar voices, so a caller who sounds like Mum makes her want to act fast. |
| **Needs and expectations** | A quick, calm way to know if a caller is really who they say. Clear next steps in plain words. To decide by herself, without anyone reading her messages. |
| **Support level** | Some help (set in UC-04): Short words + Pictures · helpers see risk alerts only · Mum told about high risk only |
| **Context of use** | Her own smartphone, in a mobile browser. Usually at work or on the bus, right after a call or voice note asks her for something. |
| **Digital skills** | Uses WhatsApp calls, voice notes and YouTube every day. Can type short words. Has never heard of "voice cloning". |
| **Quote** | *"If it sounds like Mum, I want to help. But I don't want to be tricked."* |
| **Scenario** | On Thursday at 3 pm, a voice that sounds exactly like Mum calls: "I'm in trouble, send me $300 now, don't tell Dad." Aisha remembers SafeStep and says, "I'll call you back." She opens the app, taps **Mum**, and waits 5 seconds. She calls back and asks, "What is our dog's name?" The caller says "Max". The app shows **Does not match**. She taps **Call Mum on her real number**. Mum is at work and never called. Aisha sends nothing and feels proud she checked. |
| **Permissions** | The **only** person who can add, change or delete her trusted contacts and secrets, and her verification history. |
| **What she does in this use case** | Picks who the caller claims to be, asks the secret question, enters what they said, reads the result, then calls the real number, asks a helper, calls ScamShield 1799 or taps Done. |

### A2. Trusted Contact = Mdm Salmah, Aisha's mum (secondary actor)
- **Who:** 52, works full-time in retail. Added by Aisha as a helper with her phone number (9123 4567) and a secret agreed **in person**.
- **What she does:** answers when Aisha calls her real number; gets an alert **only if** Aisha agreed (UC-04 privacy).
- **Can:** see that a check happened and its result (if Aisha agreed). **Cannot:** see the secret answer, read Aisha's messages, or change her settings.

---

## 3. Scenarios

| ID | Scenario | Covered by |
|---|---|---|
| **S1** (main) | A cloned "Mum" voice asks Aisha for $300. The answer is wrong. | Main flow → 6b |
| **S2** | A caller says she is Ms Priya (MINDS) and asks for a one-time code. The answer is right ("Pink"), but the app still reminds: never share codes. | Main flow → 6a |
| **S3** | An unknown "cousin" asks for help. He is not a saved contact. | A2 |
| **S4** | "This is Mum, I changed my number. Save this one." | A5 |

---

## 4. Use case UC-3

**Primary actor:** Aisha (PWID user)
**Secondary actors:** Caller · Trusted Contact (Mum) · Phone dialer · Notification service
**Goal:** Know if a caller is really a person she trusts before doing what they ask, and get a safe next step
**Trigger:** Aisha gets a call, voice note or message from someone who says they are a person she trusts, asking for **money, a code or personal details**

**Preconditions:**
1. Aisha has a SafeStep account and is logged in (UC-04, Part 1).
2. Aisha has a profile with a support level and privacy settings (UC-04).
3. Aisha has added at least one trusted contact (Section 5). For the main flow, a secret is saved for the chosen contact (otherwise E1).

**Postconditions:**
- **Success (match, 6a):** the check is logged with contact, result, action and time. Aisha has seen "This is probably Mum" and the reminder "Never share codes or passwords."
- **Success (no match, 6b):** the check is logged as "Does not match". Aisha has been told not to send money or codes, and has a safe next step.
- **Always guaranteed:**
  - The secret answer is never stored in plain text and never shown to anyone, including helpers.
  - The app never sends money, blocks the call or records the call. Aisha decides.
  - A helper is told only if Aisha agreed in UC-04, and never sees the answer.
  - Any lock state is saved.

**Main flow:**

| Step | Aisha | System |
|---|---|---|
| 0 | Tells the caller **"I'll call you back"** and hangs up. (For a voice note or message, she doesn't reply yet.) | — |
| 1 | Taps **"Someone is asking me for something"** on Home. | Shows **"Who says they are calling?"** with photo cards of her trusted contacts and a **"Someone else"** card. |
| 2 | Taps **Mum**. | Shows the pause screen in large text: **"Stop. Ask them your secret question first."** with her question *"What is our dog's name?"*. **"I asked"** stays off for 5 seconds. Links: **"They say they have a new number"** (A5), **"I forgot the answer"** (A1). |
| 3 | Calls the number back (or replies to the voice note by text) and asks the question. Then taps **"I asked"**. | Shows **"What did they say?"** with a text box (Some help), or 3 picture or word choices plus **"None of these"** (More help, A4). Also shows **"They won't answer"** (E3). |
| 4 | Types **"Max"** and taps **Check**. | Checks the box isn't empty (E5), normalises the answer (lowercase, spaces trimmed), and compares its hash with the stored hash. |
| 5 | — | Counts the attempt for this contact. |
| 6a | *(If it matches)* reads the result. | Green screen, tick icon: **"Matches. This is probably Mum."** plus *"Never share codes or passwords."*. Buttons: **Done** · **"They want money"** · **"Still unsure? Ask a helper"**. |
| 6b | *(If it doesn't match)* reads the result. | Red screen, cross icon: **"Does not match. Don't send money or share codes. Hang up."** Buttons: **"Call Mum on her real number"** · **"Ask a helper"** · **"Call ScamShield 1799"**. |
| 7 | Taps a button. | **Done** → Home ("Well done for checking!"). **Call Mum on her real number** → phone dialer opens Mum's **saved** number (E8 if it fails). **Ask a helper** → A6. **Call ScamShield 1799** → dialer opens 1799. **They want money** → UC-5 Think Before Paying. |
| 8 | — | Logs the check: contact, result, action, time (never the answer). If Aisha agreed in UC-04, tells her helper through the notification service (E9). |

Colour is never the only signal: every result also has an icon and words, and can be read aloud.

**Alternative flows:**

| ID | When | What happens |
|---|---|---|
| **A1** | Aisha forgot the answer (step 2) | System: *"That's okay. Call Mum on her real number, or ask a helper."* Shows the step 6b buttons. Logged as "Not verified". |
| **A2** | Caller isn't a saved contact: Aisha taps **"Someone else"** (step 1) | System: *"Hang up. Don't send money or codes."* Buttons: **Ask a helper** (A6) · **Call ScamShield 1799**. Logged as "Someone else". |
| **A3** | 30-day reminder is due | System: *"Time to change Mum's secret."* Aisha and Mum agree a new question and answer **in person**, never on a call or message. The old secret is replaced and the date updated. |
| **A4** | Aisha uses choice mode (step 3) | Shows the right answer mixed with 2 others, plus **"None of these"**. "None of these" counts as **no match** (6b). Choice mode is the default for **More help** (UC-04) and can be switched in the contact's settings. |
| **A5** | Caller says "I changed my number" (step 2) | Aisha taps **"They say they have a new number"**. System: *"Don't trust a new number. Call Mum on her saved number."* The number is never changed from a call. It can only be changed in Helpers with Mum present (Section 5). Logged as "New number". |
| **A6** | Aisha taps **Ask a helper** (6a, 6b, A1, A2, E2) | Shows her other helpers first (not the person the caller pretended to be), then a ready message: *"Someone said they were Mum and asked me for something. Can you help?"* She taps **Send** and the notification service delivers it. The message holds the result only, never the answer (E9 if it fails). |
| **A7** | The request came as a text message or link (trigger) | At step 3, Aisha sends the question by text. If the message has a link, she can also use **Stop & Check** (UC-1). |
| **A8** | Caller's number is hidden (step 3) | She can't call back. System skips to *"Call Mum on her saved number"* (6b buttons). |

**Exception flows:**

| ID | When | What happens |
|---|---|---|
| **E1** | No secret saved for that contact (step 2) | *"You and Mum don't have a secret yet."* Shows **Call Mum on her real number**. Offers **"Set one up later, together"** (Section 5). The check does not continue. |
| **E2** | 3 wrong answers for the same contact (step 5) | Locks checks for that contact for 10 minutes and shows a timer. Only **Call Mum on her real number**, **Ask a helper** and **Call ScamShield 1799** stay. Helper alerted only if Aisha agreed (E9). |
| **E3** | Caller won't or can't answer (step 3) | Aisha taps **"They won't answer"**. Treated as no match (6b): *"Real family can answer. Hang up."* |
| **E4** | The contact's saved number is missing or wrong (6b, A1, A5) | The call button is hidden. *"Update Mum's number in Helpers, with Mum there."* Only Aisha can change it (Section 5). |
| **E5** | Empty answer (step 4) | *"Please type or pick an answer."* No attempt counted. |
| **E6** | Wrong card or button tapped (steps 1–3) | **Back** on every screen. The contact can be changed before **Check**. No attempt counted until **Check**. |
| **E7** | The call ends or the app closes mid-check (steps 2–4) | Nothing is logged. Next time: *"Let's start again"* with **Start again**. Wrong attempts already counted are kept, so the lock can't be skipped. |
| **E8** | The call to the real number fails: no answer or no signal (step 7) | *"Mum didn't answer. Don't send anything yet."* Buttons: **Try again** · **Ask a helper** · **Call ScamShield 1799**. |
| **E9** | The helper alert or A6 message fails to send (step 8, A6) | The service returns **failed**. System tries once more, then shows it to the helper next time they open SafeStep. Aisha is never blocked. |
| **E10** | The log fails to save (step 8) | The result stays on screen and is still correct: *"We couldn't save this to your history."* |
| **E11** | Read aloud isn't available (any step) | *"Turn on your sound to hear this."* The words stay on screen. |

---

## 5. CRUD (trusted contacts, secrets and history)
| Operation | What it does | Validation |
|---|---|---|
| **Create** | Add a contact (name, relationship, photo, phone) with a secret question and hashed answer; log each check. | Required fields; valid Singapore number; max 5 contacts, one secret each; no duplicates; answer saved only as a hash (lowercase, trimmed) |
| **Retrieve** | View contacts, contact details and verification history (filter by contact or result). | Owner only |
| **Update** | Change the secret (A3), edit details or number (in person), switch typing or choice mode. | Same as Create |
| **Delete** | Remove a contact and its secret; delete a history entry. | Confirmation; owner only |

## 6. Design constraints
- Mobile 390×844, one main action per screen, 48px buttons, 16px text minimum, Read aloud on every screen.
- Short sentences (about 8 words per line), calm wording, never blaming ("Let's check together").
- Icon and text on every result, never colour alone. **Answer choices are never read aloud**, because the caller might hear them.

## 7. Out of scope
Voice or deepfake detection, call recording, and reading Aisha's messages. The app checks **identity with a shared secret**, not the audio.

---

## 8. AI collaboration record

| Item | Details |
|---|---|
| **AI tools used** | Claude (Anthropic) for drafting and review of the use case |
| **Sections AI-assisted** | Wording of flows and exceptions, persona table |
| **What the AI produced** | A first draft with personas and flows, then a review list of gaps against the Week 9 rubric |
| **What I changed or rejected, and why** | • Removed "System" as an actor; added Caller, Notification service and Phone dialer. • Widened the trigger to money, codes or personal details (S2). • Fixed preconditions that clashed with E1 and E4. • Added step 0 ("I'll call you back") so Aisha isn't pressured while using the app. • Gave every step 7 button a clear destination and linked UC-04, UC-1 and UC-5. • Added "None of these" (A4), the new-number scam (A5), ScamShield 1799, and E7–E11. • **Rejected** a "scan the caller's voice" screen: deepfake detection is out of scope and unreliable. |
| **Self-check** | ☑ Actors ☑ Scenarios ☑ Pre/postconditions ☑ Main, alternative and exception flows ☑ CRUD ☑ Traceable to business needs and team use cases |
| **Peer review** | Li Chengzheng (11 Dec 2026): checked links to UC-04, UC-1 and UC-5, and matching names and wording with the prototype<br>Afraz (11 Dec 2026): (1) Fixed E4 so only Aisha updates a number, matching Section 2. (2) Suggest saying whether a correct answer resets the wrong-answer count in E2, so the lock is predictable. |
