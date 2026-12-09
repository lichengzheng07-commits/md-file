# Use Case: Safe Word Verifier

**Student:** [Your Name]  
**Team / Module:** [Team name], IT1125 Web Development Project, Dell InnovateDash AY2026 S2  
**Problem-statement points addressed:** (1) Protective friction at high-risk moments, (3) Easy help requests and consented alerts to trusted supporters  
**Supporting points:** (4) Privacy and independence, (5) Support levels and cognitive accessibility

---

## Main Feature
**Safe Word Verifier** is a Trusted Contact and Secret Verification Management feature. It lets a PWID save trusted people with a shared secret question, check a caller's identity against that secret before acting, and get a safe next step if the check fails. It is a full CRUD feature (contacts and secrets, plus verification history), and it connects to the team's supporter and help-request features through the "Ask a helper" action.

## 1. Summary
Someone calls or sends a voice note pretending to be a person the PWID trusts (e.g. an AI-cloned voice of their mum) and asks for money, codes or personal details. The app makes the PWID **pause and verify** the caller with a pre-agreed secret question before acting, and guides them to a safe next step if verification fails.

**Scenarios covered:**
- **S1 (main):** A voice sounding like Mum asks Aisha for money. Covered by the main flow.
- **S2:** A caller claiming to be her MINDS support worker asks for a one-time code. Same flow with a different contact.
- **S3:** An unknown person claims to be a relative. Covered by A2 ("Someone else").

## 2. Persona
**Aisha, 24.** Mild intellectual disability. Works part-time and uses WhatsApp daily on her phone. Understands short sentences and icons best, and finds typing long answers tiring. Her mum has warned her about scams, but a caller who sounds like Mum would still pressure her. She wants to stay independent and does not want people reading her messages.

## 3. Actors
| Actor | Role |
|---|---|
| PWID (Aisha) | Primary. Starts the verification and sets up her own phrases. |
| Trusted Contact (Mum, Dad, MINDS support worker) | Secondary. Agrees the secret with the PWID. Can be called through the app. |
| System | Compares answers, applies friction and locks, logs events. |

## 4. Preconditions
1. PWID is logged in.
2. PWID has at least one Trusted Contact with a saved phone number.
3. A secret question and answer has been agreed and saved for that contact (see Section 10, CRUD).

## 5. Postconditions
- **Success:** The event (contact, result, timestamp) is logged. The PWID has seen the result and a recommended next step.
- **Failure or exit:** No action is taken on the caller's request. Any lock state is saved.
- A supporter is notified only if the PWID has consented to it (see Rules).

## 6. Business Rules
| # | Rule |
|---|---|
| R1 | Secret answers are stored as a **hash** after normalising (lowercase, trimmed). They are never shown to anyone, including supporters. |
| R2 | After **3 wrong attempts** for the same contact, verification locks for **10 minutes**. |
| R3 | The "I asked" button is enabled after a **5-second pause** on the friction screen. |
| R4 | Each PWID can have up to **5 Trusted Contacts**, each with **one active** secret. |
| R5 | The app reminds the PWID to **rotate** each secret every **30 days**. |
| R6 | Supporters see only that "a verification happened" and its result, and only if the PWID has consented. They never see the answer. |
| R7 | A match is never treated as proof of safety. The result screen always reminds: "Never share codes or passwords." |

## 7. Main Flow
Trigger: Aisha receives a call or voice note asking her for money.

| Step | PWID action | System response |
|---|---|---|
| 1 | Taps the home button **"Someone is asking me for something"**. | Shows "Who says they are calling?" with photo cards of trusted contacts and a **"Someone else"** card. |
| 2 | Taps **"Mum"**. | Shows friction screen in large text: **"Stop. Ask them your secret question first."** Displays Aisha's question (e.g. "What is our dog's name?"). Button "I asked" is disabled for 5 seconds (R3). |
| 3 | Taps **"I asked"**. | Shows answer entry: a text box, or 3 picture or word choices if she set up choice mode. Prompt: "What did they say?" |
| 4 | Enters or picks the answer and taps **"Check"**. | Validates input, normalises it, and compares the hash with the stored hash. |
| 5a | (If match) Views result. | Green screen with a tick icon and the text **"Matches. This is probably Mum."** Reminder (R7). Buttons: "Done" and "Still unsure? Ask a helper". |
| 5b | (If no match) Views result. | Red screen with a cross icon and the text **"Does not match. Do not send money or share codes."** Buttons: **"Call Mum on her real number"** (one tap to stored number) and "Ask a helper". |
| 6 | Taps a button. | Logs the event (contact, result, time, action taken). |

Colour is never the only signal: every result also uses an icon and text.

## 8. Alternate Flows
| ID | Trigger | Behaviour |
|---|---|---|
| A1 | PWID forgot the answer (taps "I forgot"). | System shows "That's okay. Ask another helper" and opens the help request flow (a separate feature). Logged as "Not verified". |
| A2 | Caller is not a saved contact (taps "Someone else"). | Shows "Hang up and ask a helper before doing anything." Offers "Ask a helper". Logged. |
| A3 | 30-day rotation reminder is due. | PWID and contact agree a new question and answer. Old secret is replaced and the date is updated. |
| A4 | PWID prefers picture or word choices. | Setup lets her record the right answer among 3 options. Answer entry then shows choices instead of typing. |

## 9. Exception Flows
| ID | Condition | System handling |
|---|---|---|
| E1 | No secret set for the chosen contact. | Shows "No secret yet" and walks PWID through setting one up with that contact. Verification does not proceed. |
| E2 | 3 wrong attempts (R2). | Locks the check for 10 minutes. Screen shows only "Call Mum on her real number" and "Ask a helper". Supporter is alerted only if the PWID consented. |
| E3 | Caller refuses or cannot answer. | PWID taps **"They won't answer"**. System treats it as a mismatch (5b): "Real people can answer. Hang up." |
| E4 | Contact's saved number is missing or outdated. | Hides the call button. Shows "Ask a helper to update Mum's number." |
| E5 | Empty or invalid answer input. | Gentle message: "Please type or pick an answer." No attempt is counted. |
| E6 | PWID taps the wrong card or button. | A "Back" button is on every screen. Choosing the wrong contact can be changed before checking, and no attempt is counted until "Check". |

## 10. CRUD Operations
| Operation | What it does |
|---|---|
| **Create** | Add a Trusted Contact pairing (name, relationship, photo, phone number) with a secret question and hashed answer. Log a verification event. |
| **Retrieve** | View the contact list, contact details, and verification history (filterable by contact or result). |
| **Update** | Rotate the secret question and answer. Edit contact details or number. Switch typing or choice mode. |
| **Delete** | Remove a contact and its secret. Delete individual history entries. |

All forms validate required fields, phone format (Singapore numbers), maximum of 5 contacts, and no duplicate contacts.

## 11. Design Constraints
- Short sentences (about 8 words or fewer per line), large text, one main action per screen.
- Calm, non-judgemental wording. Never blame ("Let's check together", not "You made a mistake").
- Icons and photos alongside text. Minimum touch target 48px.

## 12. Traceability
| Problem-statement point | Where it is met |
|---|---|
| 1. Protective friction | 5-second pause (R3), friction screen, lockout (R2) |
| 3. Help requests and consented alerts | "Ask a helper" (A1, A2, 5b), consented lock alert (E2) |
| 4. Privacy and independence | Hashed secrets (R1), supporter visibility limits (R6), PWID-owned setup |
| 5. Support levels and accessibility | Choice mode (A4), large text and icons (Section 11) |

## 13. Out of Scope
Voice or deepfake detection, call recording, and reading the PWID's messages. The app verifies **identity through a shared secret**, not audio analysis.

---

## 14. LLM Prompt Block (paste into Figma AI or an LLM)

> Design mobile wireframes for a Flask web app called "Safe Word Verifier", for persons with intellectual disabilities (persona: Aisha, 24, reads short sentences, prefers icons). Use the use case above. Produce these screens: (1) Home with a large "Someone is asking me for something" button; (2) Who is calling, as photo cards plus "Someone else"; (3) Friction screen with the secret question and an "I asked" button disabled for 5 seconds; (4) Answer entry, as a text box or 3 choices; (5) Match result, in green with a tick; (6) Mismatch result, in red with a cross and a "Call Mum on her real number" button; (7) Lockout screen; (8) Contact list with add, edit and delete; (9) Secret setup and rotate screen; (10) Verification history. Rules: large text, one main action per screen, icon plus text for every status (never colour alone), a Back button on every screen, calm and non-blaming wording. Follow the flows and exceptions in the use case.

---

## 15. AI Collaboration Record *(complete as you go)*
| Item | Details |
|---|---|
| AI tool(s) used | [e.g. Figma AI, Claude] |
| Sections AI-assisted | [e.g. wording of flows, wireframe screens] |
| What the AI produced | [summary or link to the draft] |
| What I changed or rejected, and why | [e.g. removed an extra "scan caller voice" screen as out of scope] |
| Self-check and peer review notes | [your notes, plus 2 teammates' annotations] |
