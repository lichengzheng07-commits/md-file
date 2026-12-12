# UC-4: Create my account and set up my profile and support level (SafeStep)

| | |
|---|---|
| **Owner** | Li Chengzheng |
| **Team** | SafeStep (Afraz, Jia Xuan, Li Chengzheng, Adam) · IT1825 Web Development Project · Dell InnovateDash AY2026 S2 |
| **Client** | Dell Technologies × MINDS |
| **Feature** | Profile & Support Level Management (guidebook 2.3, feature 4), with secure sign-up and full CRUD |
| **Prototype** | Team Figma file, section "UC-4", plus the live demo SafeStep_prototype.html (screens are labelled with the step numbers below) |

**In one line:** Ali creates a secure account and chooses, by himself, how much help he gets and what his helpers may see. Every other SafeStep feature then follows his choices.

---

## 1. Traceability

## How UC-4 links to the team and the business needs

| Linked to | How UC-4 connects |
|---|---|
| **UC-1 / UC-2** (Afraz) | The **support level** sets how results are shown (Short words, Pictures, Read aloud; More help reads results aloud at once). The **privacy settings** decide if a helper is told about a *Looks risky* result (result only, never the message). |
| **UC-3 Safe Word Verifier** (Jia Xuan) | Uses the account from Part 1. **More help** makes picture choices the default answer mode. The **Helpers** page (UC-3 section 5) holds the helpers used here and in UC-4b. |
| **UC-5 Check who I'm paying** (Adam) | The **support level** sets the wait time and whether a helper must say OK first. Privacy decides if Ben is told. **Safe people** (UC-5) is a separate list from **Helpers**. |
| **BN-1** act before recognising the danger | The second check keeps strangers out of the account; the support level sets how much friction UC-1, UC-3 and UC-5 add. |
| **BN-2** warnings in plain words | Short words / Pictures / Read aloud, text size, language, one action per screen, "I'm stuck". |
| **BN-3** easy help, consented alerts | Alerts only as Ali allows (M2, M3); "I'm stuck" reaches a helper or MINDS; helper invitation. |
| **BN-4** privacy and independence | Only Ali changes his settings; Mum can only **suggest** (UC-4b); Recent changes log. |
| **BN-5** support needs differ and change | Three levels, **Help me choose**, change any time (M2); a MINDS job coach can sit beside a client (2a). |

**Problem statement points addressed:**
- (5) Support different levels of independence, cognitive accessibility needs and changing support arrangements
- (4) Protect privacy, personal space and independence by limiting what is monitored, who can see it, and when escalation occurs
- (3) With consent, alert trusted supporters to real risks
- (2) Explain risk in simple, accessible ways

---

## 2. Actors and personas

| Actor (role) | Persona | Type |
|---|---|---|
| **Primary PWID user** | Ali, 24 | Primary, human |
| **Other PWID user** (other personas) | Mei Ling, 31 (S3), Jun, 19 (S4) | Primary in their scenarios |
| **Trusted Supporter** (Family) | Mdm Aminah, 53, Ali's mum | Secondary (primary in UC-4b) |
| **Trusted Supporter** (Professional, MINDS) | Mr Daniel, 35, job coach | Secondary, human |
| **Identity provider** | Google / Apple sign-in, and the phone's Face ID / Touch ID | Secondary, external system |
| **Notification service** | SMS / push messages (sign-in codes, helper updates) | Secondary, external system |

**System under design:** the SafeStep web app. It is the system being described, **not an actor**.

### A1. PWID user = Ali, 24 (primary actor)

| | Ali |
|---|---|
| **Who** | 24, mild intellectual disability. Lives with his mum and younger sister. Works part-time at a café through a supported employment programme. |
| **Characteristics** | Reads slowly and learns best from pictures. Gives up on settings pages full of long words. Nearly replied to a fake "You won $500!" SMS last week. |
| **Needs and expectations** | Set up the app **by himself** in a few minutes; keep his chats private; a safe account that strangers can't open; be told plainly what each choice means. |
| **Support level** | Some help: Pictures + Big text · helpers see risk alerts only · Mum told about high risk only |
| **Context of use** | His own iPhone, in a mobile browser, on the bus home after work (about 5 minutes). |
| **Digital skills** | WhatsApp, YouTube and games every day. Has a Gmail account. Has never set up two-step sign-in. |
| **Quote** | *"I want the app to help me, but not treat me like a kid."* |
| **Scenario** | S1 (main), S2 (main), S5, S6, S7 |
| **Permissions** | The **only** person who can change his level, language, what helpers see, when they are told, or delete his account. |
| **What he does in this use case** | Signs up with Google, saves his phone number, stores his Gmail and password safely, adds Face ID, picks his language, level, explain style and privacy, then later views or changes them and answers Mum's suggestions. |

### A2. Other PWID users (why one size doesn't fit all)

| | **Mei Ling, 31 · Independent** | **Jun, 19 · More help** |
|---|---|---|
| **Who** | Office admin assistant in Tampines; lives with her older sister. | In a MINDS employment training programme in Ang Mo Kio; lives with his dad and grandmother. |
| **Characteristics** | Reads well if sentences are short; manages her own POSB account. | Moderate intellectual disability; reads very little; panics when rushed. |
| **Needs and expectations** | Fast setup with no forced helper; adult tone; nothing shared. | Pictures and Read aloud everywhere; his dad told quickly about risks. |
| **Support level** | Independent · helpers see Nothing · tell a helper Never · Short words | More help · helpers see risk alerts · tell on Any risk · Pictures + Read aloud · Bigger text |
| **Context of use** | Android phone, at work during lunch. | His first iPhone, at a MINDS session with his job coach. |
| **Digital skills** | WhatsApp, PayLah!, Carousell daily. Speaks Mandarin at home. | Voice messages, YouTube and photos. Taps links people send him. |
| **Quote** | *"I can handle my own phone. I'll ask if I need help."* | *"I don't know which messages are tricks. I want my dad to help me."* |
| **Scenario** | See S3. | See S4. |
| **Permissions** | Same as Ali. | Same as Ali; consent comes from **his own tap**, never his coach's. |
| **What they do in this use case** | Signs up with email on Android, picks 中文, Independent, saves in under 3 minutes. | Sets up with Mr Daniel beside him, uses Help me choose, and falls back to an SMS code when Face ID fails. |

### A3. Trusted Supporters (secondary actors; Mdm Aminah is primary in UC-4b)

| | **Mdm Aminah, 53 · Ali's mum** | **Mr Daniel, 35 · MINDS job coach** |
|---|---|---|
| **Who** | Full-time administrative assistant; not very tech-savvy. | Supports about 12 clients at their work placements. |
| **Characteristics** | Used to scroll through Ali's WhatsApp after dinner, which caused arguments; Ali started hiding his phone. | Low-priority alerts pile up and distract him during visits. |
| **Needs and expectations** | Be told about **real** risks only, and help without taking over. | Know when a client faces a real risk; reduce support as clients grow more independent. |
| **Support level** | Not applicable: sees only what Ali allows. | Not applicable: sees only what each client allows. |
| **Context of use** | Her own smartphone, during work breaks. | Work phone, between client visits. |
| **Digital skills** | WhatsApp and notifications; unsure about app settings. | Comfortable with apps and work laptops. |
| **Quote** | *"I want to help him, not control him."* | *"I want my clients to become more independent, safely."* |
| **Scenario** | See S2 (main), S6 | See S4. |
| **Permissions** | **Can:** see what Ali allows; suggest a change, but only if Ali saved her phone number in Helpers. **Cannot:** change Ali's settings, read his messages, see his password or delete his account. | Same as Mdm Aminah. |
| **What they do in this use case** | Gets updates when Ali changes settings (if he agreed); suggests changes (UC-4b). | Sits beside a client during setup (2a); reads the screens out but never taps the client's privacy choices. |

---

## 3. Scenarios (each one is tested by a flow below)

### Main scenarios (one per use case)

| ID | Use case | Scenario | Flows |
|---|---|---|---|
| **S1** | UC-4 | On Monday, 6 pm on the bus, Ali taps **Start**, then **Continue with Google**. He types his phone number on the phone keyboard and hears "Keep your Gmail and password safe". He ticks that he wrote them in his notebook, holds the phone up for Face ID, sees "Face ID confirmed" and taps Continue. He keeps English, picks **Some help**, **Pictures** and **Big**, keeps the privacy defaults and saves in about 5 minutes. | UC-4 main flow |
| **S2** | UC-4b | Mdm Aminah wants to know sooner. She opens Ali's support page, taps **Suggest a change**, picks **Tell me about any risk** and writes "So I can help faster." Ali sees "Mum suggests: Tell Mum about any risk. Either way, Mum can't read your messages." He taps **Yes**. | UC-4b main flow |

### Supporting scenarios

| ID | Scenario | Flows |
|---|---|---|
| **S3** | At lunch, Mei Ling taps **Sign up with email** on her Android phone, adds Touch ID, picks **中文** from the language list, **Independent**, Short words, helpers see **Nothing**, **Never** tell. | 4b, 11a, 16, E2 |
| **S4** | At a MINDS session, Mr Daniel sits beside Jun, who taps **Set up with my helper**. Face ID fails 3 times because Jun moves the phone, so it locks and he uses an **SMS code** from the pop-up. He uses **Help me choose** and gets **More help**. Jun taps "Yes, that's OK" on the privacy screen himself. | 2a, 11b, E5, 18a |
| **S5** | Ali gets a new phone. He logs in with Google and must do the second check again before Home opens. | 2b |
| **S6** | Mdm Aminah suggests "Let me see Ali's check history" with the reason "So I can help you learn". Ali reads it, taps **No**, and keeps "risk alerts only". | 4b-2a, 4b-7a |
| **S7** | Ali taps "I'm stuck" on the second-check screen. He has no helper yet, so he sees **Call someone you trust** and **Call MINDS**. | \*c |

---

## 4. Use case UC-4

**Primary actor:** Ali (PWID user)
**Secondary actors:** Identity provider · Notification service · Trusted Supporter (Mdm Aminah, Mr Daniel)
**Goal:** Ali creates a secure account, then sets up a profile and support level that fit his abilities and privacy wishes, and changes them as his needs change
**Trigger:** Ali opens SafeStep for the first time, or later taps **Me → My profile**

**Preconditions:**
1. Ali has SafeStep open in a mobile browser on his own phone, which can receive SMS.
2. For first-time setup: Ali has no SafeStep account. For 2b: his Google account and profile already exist.

**Main flow (first-time sign-up and setup, Ali alone on an iPhone):**

*Part 1: Create a secure account*
1. System shows **Welcome to SafeStep** with 3 pictures ("Check messages and calls before you act", "Your helper knows about risks, only if you say yes", "SafeStep can read everything out loud"), read aloud, and **Start**, **Set up with my helper** and **I already have an account: Log in**.
2. Ali taps **Start**.
3. System shows **Make your account** with the progress line **"Step 1 of 9 · Great start!"**: **Continue with Google**, **Continue with Apple**, then **Sign up with email** as the backup.
4. Ali taps **Continue with Google**.
5. The identity provider shows Google's account picker; Ali taps **ali.rahman@gmail.com**.
6. Google shows what SafeStep may see (name, picture, email; *"SafeStep can't read your Gmail"*). Ali taps **Continue** and the identity provider returns **confirmed**.
7. System shows **Your phone number** (Step 2 of 9). Ali types **9123 4567** on the phone keyboard and taps **Next**.
8. System checks it is a Singapore mobile number, then shows **Keep your Gmail and password safe** (Step 3 of 9) with his Gmail and phone number, and **reads it aloud automatically**: *"Write your Gmail and password in a notebook you keep at home, or ask a helper you trust to keep a copy. Never tell your password to anyone who calls or messages you. SafeStep will never ask for your password."* **Next** stays off.
9. Ali taps **I stored them somewhere safe**, then **Next**.
10. System shows **Add a second check** (Step 4 of 9). On iPhone: **Face ID** (tagged *Best*) and **Get a code by SMS** (tagged *Not recommended*, because scammers may ask for the code).
11. Ali taps **Face ID**.
12. System shows **Get ready** with a picture: *"Hold your phone in front of your face. Look at the screen."* and *"Your face stays on your phone. SafeStep never sees it."* (read aloud).
13. Ali taps **I'm ready** and looks at the phone.
14. System shows the Face ID icon pulsing while the phone checks. The identity provider returns **confirmed**, and System shows **"Face ID confirmed. Well done! It's you."** with **Continue**. It does not move on until Ali taps **Continue**.
15. System creates the account with the second check turned on and shows **Making your account…** for about a second.

*Part 2: Set up my profile*

16. System shows **Your account is ready!** and **Which language do you want?** (Step 5 of 9) as a **dropdown list** of 13 languages. Each choice plays a short spoken sample. Ali keeps **English** and taps **Next**. From this step on, every screen's words and the Read aloud voice use the chosen language (for example, 中文 gives Chinese text and a Chinese voice).
17. System shows **What should we call you?** (Step 6 of 9) with an empty box. Ali types **Ali** and taps **Next**.
18. System shows **How much help do you want?** (Step 7 of 9 · *"Almost done: 2 more steps"*) as 3 picture cards (Independent / Some help / More help), with **Help me choose** and **Do this later**. Ali taps **Some help**, then **Next**.
19. System shows **How should we explain things?** (Step 8 of 9): **Short words / Pictures / Read aloud** (none pre-ticked), text size **Normal / Big / Bigger** with a live preview, **Skip** and **Next**. Ali picks **Pictures** and **Big**, then **Next**.
20. System shows **Your privacy** (Step 9 of 9 · *"Last step!"*) with safe defaults for Some help: helpers see **Only risk alerts**; tell a helper **High risk only**; the box *"Mum will see: risk alerts ✓ · Mum will NOT see: your messages ✗"*. Ali keeps them and taps **Next**.
21. System shows **Is this right?** listing language, name, help level, explain style and privacy, each with **Change**, and **Save**.
22. Ali taps **Save**.
23. System checks and saves the profile, applies it to Stop & Check (UC-1), Safe Word (UC-3) and Check who I'm paying (UC-5), and shows **"All set, Ali! 🎉"**, then **Home**.

**Alternative flows:**

*Starting and signing in*
- **2a. Set up with my helper:** Ali taps **Set up with my helper**. A banner says *"A helper is helping you set up. You make the choices."* At step 8 the helper is asked to say the reminder too, but **Ali types his own password**. At step 20 System asks Ali directly, *"Are you OK with these privacy choices?"*, and only Ali's tap continues.
- **2b. Log in (returning user):** Ali taps **Log in**. The page shows **Continue with Google**, **Continue with Apple** and **Log in with Face ID** first, and **Use email and password instead** as the backup. On a new phone, after 60 days, or before M5, System asks for the second check (steps 10–14). Then Home opens.
- **4a. Continue with Apple:** Apple's sheet shows Ali's name and **Share my email** / **Hide my email**. On iPhone, Ali confirms with Face ID (steps 12–14). Continue at step 7; the reminder at step 8 is about his **Apple ID and password**.
- **4b. Sign up with email:** Ali types his email, a password and the password again (with **Show password**). System checks: email format; at least 8 letters or numbers with 1 number; not his email; both the same (E1, E2). The password is stored only in scrambled (hashed) form. Continue at step 7; the reminder is about his **email and password**.
- **11a. Touch ID (Android only):** On Android, step 10 shows **Face ID**, **Touch ID** and the SMS code. If Ali picks Touch ID, step 12 says *"Put your finger on the sensor. Keep it still."* and step 14 shows the fingerprint icon.
- **11b. SMS code (not recommended):** Ali taps **Get a code by SMS**. The notification service sends 6 numbers to **+65 •••• 4567**. After about 4 seconds a phone notification appears: **"SafeStep code: 550007"** / **"Don't share this code with anyone."** Ali types it on the number keypad. It works for 5 minutes. Continue at step 15 (E6).

*Profile setup*
- **18a. Help me choose:** 3 yes/no picture questions; System suggests a level (*"We suggest: Some help"*). Ali taps **Use this** or picks another. Continue at step 19.
- **19a. Skip:** Ali taps **Skip**. System uses **Normal words** and **Normal** text. Short words is only used if Ali picked it. Continue at step 20.
- **21a. Change from the summary:** Ali taps **Change** beside a choice; System opens that step, then returns to step 21.

*Any step*
- **\*a. Read aloud:** Ali taps **Read aloud** and System reads the screen. The flow continues unchanged (E14).
- **\*b. Do this later (steps 18–20):** Ali taps **Do this later**. System keeps anything he already chose and uses the safe settings for the rest (Some help, risk alerts only, high risk only, as in E10; Normal text). It shows *"You can change these any time in Me → My profile"*, then **Home**. **Me** shows a **Finish setting up** card. Alerts start only after he adds a helper (E12).
- **\*c. I'm stuck (sign-up screens):** if Ali has a helper with a phone number, System shows the helper's card with **Call** and **Message** (*"Can you help me with SafeStep?"*, with nothing about his password). If not, it shows **Call someone you trust**, **Call MINDS**, and *"You can add a helper after setup, in Helpers."* Calls are simulated in the prototype.

*Manage my profile (CRUD)*
- **M1. View (retrieve):** **Me → My profile** shows name, language, level, explain style, text size, privacy, **Your account** (sign-in method, Gmail, phone, second check), his helpers, and **Recent changes**. Each setting has a **Change** button.
- **M2. Change my support level (update):** Ali taps **Change** and picks **Independent**. System explains in one sentence with a picture (*"You will see fewer warnings for low-risk links."*) and asks **"Change it?"**. Ali taps **Yes**. The change is saved, applied across the app and added to Recent changes. If Ali agreed, the notification service tells Mum *"Ali changed his support level."* (E15).
- **M3. Change privacy or alerts (update):** Ali changes what helpers see or when they are told and taps **Save**. Only Ali can do this. It is added to Recent changes, and Mum is told her access changed only if Ali's privacy setting allows, with no reason given.
- **M4. Change my language (update):** Ali picks a new language from the dropdown and taps **Save** (E16).
- **M5. Delete my account (delete):** System explains *"This deletes your profile and check history. Your helpers will be told you left. You can't undo this."* Ali taps **Yes, delete**, then passes the second check (steps 10–14 or 11b). System deletes his data, removes his helpers' access and logs him out.

**Exception flows:**

*Sign-up and login*
- **E1. Email already has an account (4b):** *"This email already has an account. Log in instead?"* with **Log in instead** (goes to 2b).
- **E2. Email or password not valid (4b):** the message appears under the box (*"Please type an email like name@email.com."*, *"Use at least 8 letters or numbers, with 1 number."*, *"Your password can't be your email."*, *"The two passwords are not the same."*). Ali stays on the screen.
- **E3. Phone number not valid (step 7):** *"Please type a Singapore mobile number, like 9123 4567."* Ali stays on step 7.
- **E4. Password not stored yet (step 9):** **Next** stays off and says *"Tick the box first"*. **Hear it again** repeats the reminder.
- **E5. Face ID or Touch ID fails (step 14):** *"We couldn't confirm it's you. You have 2 more tries."* with **Try again** and **Get a code by SMS**. After **3 failures**, Face ID / Touch ID is locked for 5 minutes and only the SMS code is offered. The account is not created until a check succeeds.
- **E6. Wrong or expired SMS code (11b):** *"That code is wrong. Try again."* After 3 wrong codes, or after 5 minutes, Ali must tap **Send a new code**.
- **E7. Wrong password when logging in (2b):** *"That password doesn't match."* After 5 wrong tries, login locks for 15 minutes. **Forgot your password?** sends a reset link to his email, and the reset also needs the second check.
- **E8. Google or Apple sign-in cancelled or fails (steps 5–6, 4a):** *"We couldn't connect. Try again, or sign up with email."* Nothing is saved.

*Setup and profile*
- **E9. Name missing (step 17):** *"Please type your name (up to 30 letters)."* Ali stays on step 17.
- **E10. Setup interrupted (steps 16–22):** each finished step is saved. Next time: *"Let's finish setting up!"* from the last step. Until then the safest settings apply (Some help, risk alerts only, high risk only).
- **E11. Save fails (step 23):** *"We couldn't save. Your choices are kept. Try again."* Nothing is lost.
- **E12. Alerts chosen but no helper yet (step 20, M3):** *"You haven't added a helper yet. Alerts will start after you add one."* with **Add a helper** (Helpers, shared with UC-3) and **Later**.
- **E13. Settings don't fit together (step 20, e.g. More help + Never tell):** *"With More help, most people let their helper know about high risks. Are you sure?"* **Yes, I'm sure** keeps Ali's choice; **Change it** returns to step 20.
- **E14. Read aloud not available (\*a, steps 1, 8, 12):** *"Turn on your sound to hear this."* The words stay on screen.
- **E15. Notification fails to send (M2–M5, UC-4b):** the service returns **failed**. System keeps Ali's change, tries once more, and shows the update to Mum next time she opens SafeStep. Ali is never blocked.
- **E16. No voice for the chosen language (step 16, M4):** *"This phone has no voice for this language yet. The words stay on screen."* The language is still saved.

**Postconditions:**
- **Success (main flow):**
  - Ali has an account with a **second check (Face ID) turned on**. Any password is stored only in hashed form, and nobody (helpers or SafeStep staff) can see it.
  - Ali heard the reminder and confirmed he stored his Gmail and password safely.
  - His phone number, Gmail and sign-in method are shown the same way in My profile.
  - His profile is saved (English · Ali · Some help · Pictures · Big · risk alerts only · high risk only) and applied to Afraz, Adam and Jia Xuan use cases. He is on Home.
- **Always guaranteed:**
  - No helper can see more than Ali allows, and no helper can change his settings without his **Yes** (UC-4b).
  - Every change appears in Recent changes.
  - A new phone or deleting the account always needs the second check.

---

# UC-4b: Mum suggests a change, and Ali approves or declines

**Primary actor:** Mdm Aminah (Trusted Supporter) · **Secondary actors:** Ali, who decides · Notification service
**Goal:** Mdm Aminah suggests a settings change; it happens only if Ali agrees
**Trigger:** Mdm Aminah taps **Suggest a change** on Ali's support page

**Preconditions:**
1. Ali has added Mdm Aminah as a helper **with her mobile number** and given consent. Without her number, the button is off and says *"Ali must add your phone number in his Helpers."*
2. Ali has a profile. Mdm Aminah is logged in to her own SafeStep account with a second check.

**Main flow:**
1. Mdm Aminah opens **Ali's support page**. It shows only what Ali allows: his level, what she sees, when she is told.
2. She taps **Suggest a change**. System asks *"What do you want to change?"*: **When I'm told** · **What I can see** (including **his check history**) · **Support level**.
3. She picks **When I'm told** → **Tell me about any risk**, and types a reason: *"So I can help faster."*
4. She taps **Send suggestion** and confirms it's her with her second check.
5. The notification service delivers it. Mdm Aminah sees *"Sent. Ali will decide."*
6. Ali sees **"Mum suggests: Tell Mum about any risk."**, her reason, a *Now / If you say yes* picture, *"Either way, Mum can't read your messages"*, and **Yes / No / Talk later**.
7. Ali taps **Yes**.
8. System applies the change, adds *"Mum suggested, you said yes"* to Recent changes, and tells Mum *"Ali said yes."*

**Alternative flows:**
- **2a. Suggest "What I can see":** the options are *See nothing*, *See risk alerts only*, or *See their check history too* (*"I could look back at their past checks to help them learn"*). The rest is the same (S6).
- **7a. Ali taps No:** his setting stays; Mum sees *"Ali chose to keep his settings."* (neutral, no blame).
- **7b. Ali taps Talk later:** reminded one day later; Mum sees *"Waiting for Ali."*

**Exception flows:**
- **E1. No answer within 7 days:** the suggestion ends; both are told; nothing changes.
- **E2. Mum tries to change a setting directly:** not possible. She only sees **Suggest a change**.
- **E3. Ali removes Mum as a helper before answering:** the suggestion is cancelled.
- **E4. Suggestion fails to send:** *"We couldn't send this. Try again."* Nothing changes for Ali.
- **E5. Mum's second check fails:** nothing is sent; *"We couldn't confirm it's you."*
- **E6. The reason contains a link, phone number or code:** *"Links and numbers can't be sent to Ali."* This stops a hacked helper account from phishing him.

**Postconditions:** Ali's setting changes **only** if he said yes. Both know the outcome. The decision is in Recent changes.

---

## 5. AI collaboration record

| Item | Details |
|---|---|
| **AI tools used** | Claude (drafting and review of this use case; coded demo prototype); Figma AI (wireframes from SCUBA_Prompts_UC-4_LiChengzheng.md) |
| **AI-assisted sections** | Persona tables, flow wording, exception list, traceability table, SCUBA prompts |
| **What I changed or rejected, and why** | • Added Part 1 (secure sign-up with a second check), because Ali needs an account that strangers can't open. • Put Google / Apple and Face ID first, with email as the backup, because passwords are hard for many PWIDs. • Showed SMS codes as "Not recommended". • Removed Touch ID on iPhone and kept it on Android, to match each phone. • **Rejected** asking for camera permission: the phone does Face ID and SafeStep never sees the face; added the "Get ready" screen instead. • Made the scan wait on "Face ID confirmed" instead of jumping ahead. • Set the lockout to 3 failures. • Added the phone-number step, the language dropdown, the progress line, the phone keyboard and "I'm stuck". • Stopped Short words being used unless Ali picks it. • Changed "Edit" to "Change". • Let Mum suggest check-history access, but only if Ali saved her phone number. • **Rejected** adding 3 extra features before Week 9, to keep the flow complete and testable in a 5-minute demo. |
| **Self-check** | ☑ Actors ☑ Scenarios ☑ Pre/postconditions ☑ Main, alternative and exception flows ☑ CRUD (M1–M5) ☑ Traceable to Jia Xuan, Afraz, Adam use cases, business needs and problem statement ☑ Matches prototype screens |
| **Peer review** | Afraz, Jia Xuan and Adam (team review, 11 Dec 2026) |
