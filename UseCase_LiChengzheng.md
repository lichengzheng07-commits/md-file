# UC-04: Set up and manage my profile and support level (MINDS app)

> **Owner:** Li Chengzheng · **Feature:** Profile & Support Level Management
> **Client:** Dell × MINDS

---

## 1. Traceability

**Problem statement points addressed:**
- (5) Support different levels of independence, cognitive accessibility needs and changing support arrangements
- (4) Protect privacy, personal space and independence by limiting what is monitored, who can see it, and when escalation occurs
- (3) With consent, alert trusted supporters to real risks
- (2) Explain risk in simple, accessible ways

---

## 2. Actors and personas

| Actor (role) | Persona | Type |
|---|---|---|
| **PWID user** (account holder) | Ali, 24 | Primary, human |
| **Family Supporter** (a kind of Trusted Supporter) | Mdm Aminah, 53, Ali's mum | Secondary, human |
| **Professional Supporter** (a kind of Trusted Supporter, MINDS staff) | Mr Daniel, 35, job coach | Secondary, human |
| **Notification service** (email / SMS / push) | none (external system) | Secondary, external system |

**System under design:** the [Team project name] web app. It is the system being described, **not an actor**.

### A1. PWID user = Ali, 24 (primary actor)

| | Ali |
|---|---|
| **Who** | 24, mild intellectual disability; lives with his mum and younger sister; works part-time at a café through a supported employment programme |
| **Support level** | Some help |
| **Context of use** | His own smartphone, in a mobile browser; sets up the app on the bus home after work, in about 5 minutes |
| **Digital skills** | WhatsApp, YouTube and games every day; reads slowly; learns best from pictures |
| **Goal** | Set up the app **by himself** so it fits him, and keep his chats private |
| **Pain points** | • Settings pages full of long words confuse him and he gives up • People change things on his phone without asking • Feels "treated like a kid" when Mum checks his messages |
| **What he does in this use case** | Chooses **Some help** · **Pictures + Big text** · Helpers see **risk alerts only** · Tell Mum about **high risk only**; later views, changes or deletes his profile; approves or declines Mum's suggestions (UC-04b) |
| **Permissions** | The **only** person who can change what his helpers see, when they are alerted, or delete his account |
| **Quote** | *"I want the app to help me, but not treat me like a kid."* |
| **Scenario** | On Monday evening, after nearly replying to a fake "You won $500!" SMS, Ali agrees to try the app. On the bus home from work, he opens it, picks "Some help" from three picture cards, chooses pictures and big text, and checks that Mum **cannot** read his chats. He finishes in about 5 minutes and feels proud he did it himself. |

**Other PWID users (why one size doesn't fit all):**

**Mei Ling, 31 · Independent**
- Works an office admin job and manages her own money. Dislikes being monitored.
- Chooses: helpers see **nothing** · alerts **never** (she asks for help herself) · short words
- **Quote:** *"I can handle my own phone. I'll ask if I need help."*
- **Scenario:** Mei Ling sets up the app on her lunch break, picks "Independent" and turns off all helper alerts. She only wants the app to warn her, not tell anyone else.

**Jun, 19 · More help**
- Recently left a special education school and reads very little. Wants his parents' help with anything risky.
- Chooses: helpers see **risk alerts** · alert on **any risk** · pictures + read aloud + biggest text
- **Quote:** *"I don't know which messages are tricks. I want my dad to help me."*
- **Scenario:** At a MINDS session, Jun sets up the app with his job coach, Mr Daniel, beside him. He uses "Help me choose", which suggests "More help", and he taps "Use this".

### A2. Trusted Supporter (secondary actor; primary in UC-04b)

A person Ali has **added and given consent to** in the Supporter feature (UC-02). There are two kinds, with the **same permissions**:
- **What they do:** may sit beside Ali during setup (alternative flow 2a); get told when Ali changes his level or settings, if Ali has agreed (M2–M4); suggest changes (UC-04b).
- **Can:** see only what Ali allows; suggest a change.
- **Cannot:** change Ali's profile, privacy or alert settings directly; read Ali's messages; delete Ali's account.

#### A2a. Family Supporter = Mdm Aminah, 53

| | Mdm Aminah |
|---|---|
| **Who** | Ali's mum; works full-time as an administrative assistant; not very tech-savvy |
| **Context of use** | Her own smartphone; reads notifications during breaks at work |
| **Goal** | Be told about **real** risks only, and help Ali without taking over |
| **Pain points** | • The only way she knows about risks is by scrolling through Ali's WhatsApp and SMS after dinner<br>• Checking causes arguments; Ali has started hiding his phone and deleting chats, so she now knows **less**<br>• She finds out too late: she only saw the fake prize SMS by chance two days later<br>• She worries at work because she can't check during the day |
| **What she does in this use case** | Sits beside Ali during setup if he asks; receives updates when Ali changes his settings; suggests changes (UC-04b) |
| **Quote** | *"I want to help him, not control him."* |
| **Scenario** | Two weeks after setup, Mdm Aminah notices Ali is getting more prize messages. During her lunch break, she opens Ali's support page and suggests "Tell me about any risk", with the reason "So I can help faster". That evening, Ali taps "Yes". She is relieved she didn't have to take his phone. |

#### A2b. Professional Supporter = Mr Daniel, 35

| | Mr Daniel |
|---|---|
| **Who** | MINDS job coach who supports about 12 clients at their work placements |
| **Context of use** | Work phone and laptop, during working hours; checks alerts between client visits |
| **Goal** | Know when a client faces a real risk, and adjust support as clients become more independent |
| **Pain points** | • With 12 clients, low-priority alerts pile up and distract him during visits<br>• Hard to remember each client's support level and settings |
| **What he does in this use case** | Helps clients set up the app if they ask (alternative flow 2a); receives updates when a client changes their level; suggests changes (UC-04b) |
| **Quote** | *"I want my clients to become more independent, safely."* |
| **Scenario** | At a MINDS session, Mr Daniel sits beside Jun while Jun sets up the app. Mr Daniel explains the choices, but Jun taps the privacy choices himself. Six months later, Mr Daniel gets an update that Jun has moved to "Some help", so he reduces his check-ins. |

### A3. Notification service (secondary actor, external system)
- **What it is:** the email, SMS or push service the app uses to send short messages to supporters (simulated in the Week 9 prototype). It has no persona, because it is not a person.
- **What it does in this use case:** receives a recipient and a short message (e.g. *"Ali changed his support level."*) and returns **sent** or **failed** (see E8).

---

## 4. Use case UC-04

> Ali is used as the example PWID user, and Mdm Aminah as the example supporter. The same flow applies to every PWID user and supporter.

**Primary actor:** PWID user (Ali)
**Secondary actors:** Trusted Supporter (Mdm Aminah, Mr Daniel) · Notification service
**Goal:** Ali sets up a profile and support level that fit his abilities and privacy wishes, and changes them as his needs change
**Trigger:** Ali logs in for the first time, or later taps **Me → My profile**

**Preconditions:**
1. Ali has created an account and is logged in.
2. For first-time setup: Ali has no profile yet. For M1–M4: Ali's profile already exists.

**Main flow (first-time setup, Ali alone):**
1. System shows **"Let's set up your app. 4 short steps."** with **"Start"** and **"Set up with my helper"**.
2. Ali taps **"Start"**.
3. System shows **Step 1 of 4: About you**, with one field, **"What should we call you?"**, and **"Next"**.
4. Ali types **"Ali"** and taps **"Next"**.
5. System shows **Step 2 of 4: How much help do you want?** as three large picture cards:
   - **Independent:** *"I can check by myself. Just warn me."*
   - **Some help:** *"Help me check, and help me ask for help."*
   - **More help:** *"Please help me a lot. Tell my helper when it's risky."*
   - plus *"You can change this anytime."* and the buttons **"Help me choose"** and **"Read aloud"**
6. Ali taps **"Some help"**.
7. System shows **Step 3 of 4: How should we explain things?**: **Short words / Pictures / Read aloud** (pick any), **Text size: Normal / Big / Bigger** with a live preview, and **"Skip"** and **"Next"**.
8. Ali chooses **Pictures** and **Big**, then taps **"Next"**.
9. System shows **Step 4 of 4: Your privacy**, with the safe defaults for "Some help" already selected:
   - **"What can your helpers see?"** Nothing / **Only risk alerts** ✓ / My check history
   - **"When should we tell your helper?"** Never / **High risk only** ✓ / Any risk
   - a box: *"Mum will see: risk alerts ✓. Mum will NOT see: your messages ✗"*
   - the note *"Only you can change this."*
10. Ali keeps the defaults and taps **"Next"**.
11. System shows **"Is this right?"**: a summary of all four choices, each with **"Edit"**, and a **"Save"** button.
12. Ali taps **"Save"**.
13. System checks the inputs, saves Ali's profile, and applies his settings across the app: how strict the Safety Check warnings are (UC-01), which lessons appear in Learn (UC-05), and when Mum is alerted (UC-03).
14. System shows **"All set, Ali! 🎉"** and opens **Home**.

**Alternative flows:**
- **2a. Set up together with Mum or Mr Daniel**
  1. Ali taps **"Set up with my helper"** instead of "Start".
  2. Steps 3–11 continue on Ali's phone, with the helper beside him.
  3. At step 10, System asks **Ali** directly: *"Ali, are you OK with these privacy choices?"* Only Ali's **"Yes, that's OK"** continues. The helper cannot approve for him.
- **6a. "Help me choose" (Ali is unsure of his level)**
  1. Ali taps **"Help me choose"**.
  2. System asks 3 yes/no picture questions: *"Do you check messages before you click?"*, *"Do you like doing things by yourself?"*, *"Do you want your helper told when something is risky?"*
  3. System suggests a level: *"We suggest: Some help."*
  4. Ali taps **"Use this"** or picks another level. Continue at step 7.
- **8a. Skip the explanation step:** Ali taps **"Skip"**. System uses Short words and Normal text size. Continue at step 9.
- **12a. Edit from the summary:** Ali taps **"Edit"** beside a choice. System opens that step, then returns to the summary (step 11).
- **\*a. Read aloud (any step):** Ali taps **"Read aloud"** and System reads the screen text. The flow continues unchanged.
- **M1. View my profile (retrieve):** Ali taps **Me → My profile**. System shows his name, support level, explanation style, text size, privacy settings, his helpers and what each can see, and **"Recent changes"** (who changed what, and when).
- **M2. Change my support level (update)**
  1. Ali taps **"Change"** beside his support level.
  2. Ali picks **Independent**.
  3. System explains what will change in one sentence plus a picture (*"You will see fewer warnings for low-risk links."*) and asks **"Change it?"**
  4. Ali taps **"Yes"**. System saves the change, applies the new level across the app, and adds it to Recent changes.
  5. Because Ali has agreed to updates, the notification service tells Mum: *"Ali changed his support level."*
- **M3. Change privacy or alert settings (update):** Ali changes "What can your helpers see?" or "When should we tell your helper?" and taps **"Save"**. Only Ali can do this. The change is added to Recent changes, and Mum is told her access changed (no reason given).
- **M4. Delete my account (delete)**
  1. Ali taps **Me → Settings → "Delete my account"**.
  2. System explains: *"This deletes your profile, check history and lesson progress. Your helpers will be told you left. You can't undo this."*
  3. Ali taps **"Yes, delete"** and enters his PIN.
  4. System deletes Ali's data, removes his helpers' access, logs him out, and shows *"Your account is deleted."*

**Exception flows:**
- **E1. Name missing or invalid (step 4):** System shows *"Please type your name (up to 30 letters)."* under the field. Ali stays on step 3.
- **E2. Setup interrupted (steps 3–12, app closed or timed out):** System saves each finished step. When Ali returns, it shows *"Let's finish setting up!"* and continues from the last step. Until setup is finished, the safest settings apply: Some help · helpers see risk alerts only · alert on high risk only.
- **E3. Save fails (step 13):** System shows *"We couldn't save. Your choices are kept. Try again."* with **"Try again"**. Nothing is lost.
- **E4. Alerts chosen but no helper added yet (step 10 or M3):** System shows *"You haven't added a helper yet. Alerts will start after you add one."* with **"Add a helper"** (goes to UC-02) and **"Later"**.
- **E5. Settings don't fit together (step 10, e.g. "More help" + "Never tell my helper"):** System explains gently: *"With 'More help', most people let their helper know about high risks. Are you sure?"* **"Yes, I'm sure"** keeps Ali's choice (his decision is respected). **"Change it"** goes back to step 9.
- **E6. Wrong PIN when deleting (M4 step 3):** System shows *"That PIN doesn't match. Try again."* After 3 wrong tries, deleting is locked for 5 minutes and the account is **not** deleted.
- **E7. Read aloud not available (\*a):** System shows *"Turn on your sound to hear this."* The text stays on screen, so Ali can continue.
- **E8. Notification fails to send (M2–M4):** the notification service returns **failed**. System keeps Ali's change, tries once more, and shows the update to Mum the next time she opens the app. Ali's change is never blocked by a failed notification.

**Postconditions:**
- **Success (main flow):**
  - Ali's profile is saved with: name **Ali**, support level **Some help**, explanation **Pictures**, text size **Big**, helpers see **risk alerts only**, alert Mum on **high risk only**, and the date created.
  - His settings are applied to Safety Check (UC-01), Learn (UC-05) and Help alerts (UC-03).
  - Ali is on the Home screen.
- **Always guaranteed (any outcome, including exceptions):**
  - Ali's privacy is never more open than "open check history only" unless he chooses it.
  - No supporter can change Ali's privacy or alert settings without his approval.
  - Every change appears in Ali's "Recent changes".
  - Ali can change his level at any time.

---

# UC-04b: Mum suggests a change, and Ali approves or declines

**Primary actor:** Trusted Supporter (Mdm Aminah), who starts it
**Secondary actors:** PWID user (Ali), who decides · Notification service
**Goal:** Mdm Aminah suggests a settings change, and it only happens if Ali agrees
**Trigger:** Mdm Aminah taps **"Suggest a change"** on Ali's support page

**Preconditions:**
1. Ali has added Mdm Aminah as a helper and given consent (UC-02).
2. Ali has a profile (UC-04).

**Main flow:**
1. Mdm Aminah opens **Ali's support page** and taps **"Suggest a change"**.
2. System shows the settings she may suggest: support level and when she is alerted.
3. She chooses *"Tell me about any risk"* and adds a short reason: *"So I can help faster."*
4. She taps **Send suggestion** and confirms it's her with Face ID or fingerprint (passkey).
5. System sends the suggestion to Ali through the notification service, and tells her *"Sent. Ali will decide."*
6. Ali sees **"Mum suggests: Tell Mum about any risk."** with her reason, a picture explaining what it means, and the buttons **"Yes"**, **"No"** and **"Talk later"**.
7. Ali taps **"Yes"**.
8. System applies the change, adds it to Ali's Recent changes, and tells Mum *"Ali said yes."*

**Alternative flows:**
- **7a. Ali taps "No":** System keeps his setting and tells Mum *"Ali chose to keep his settings."* (neutral, no blame).
- **7b. Ali taps "Talk later":** System reminds Ali one day later. Mum sees *"Waiting for Ali."*

**Exception flows:**
- **E1. No answer within 7 days:** the suggestion ends, and both Ali and Mum are told *"This suggestion has ended."* Ali's setting stays the same.
- **E2. Mum tries to change a setting directly:** not possible. Her screen only shows **"Suggest a change"**.
- **E3. Ali removes Mum as a helper before answering:** the suggestion is cancelled automatically.
- **E4. Suggestion fails to send:** System shows Mum *"We couldn't send this. Try again."* Nothing changes for Ali.
- **E5. Mum's check fails:** the suggestion isn't sent. She sees "We couldn't confirm it's you."
- **E6.** The reason contains a link, phone number or code: System shows "Links and numbers can't be sent to Ali."


**Postconditions:**
- Ali's setting changes **only** if Ali said yes.
- Both Ali and Mum know the outcome.
- The decision appears in Ali's "Recent changes".

---

## AI collaboration record

- **AI tools used:** Claude; Figma AI (wireframes)
- **AI-assisted sections:** [list]
- **What I changed and why:** [e.g. made actors more specific after tutor feedback; merged actors and personas; added quotes and scenarios]
- **Self-check / peer review by:** Li Chengzheng, Afraz and Jia Xuan and Adam
