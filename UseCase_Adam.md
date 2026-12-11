# Use Case – Trusted Payee Management (Adam)

**Feature:** Trusted Payee Management, a check on **who** the PWID is about to pay.
The PWID keeps a short list of **Safe people** he knows and trusts (e.g. his brother, his boss), each with a limit, agreed with his helper. Before sending money, he opens the app and picks who he is paying. If the person is on the list, he can go ahead. If the person is **new**, he gets a calm pause, a simple risk score, a plain-language result and a safe next step: wait, ask a helper, call ScamShield, or cancel. New people can only join the Safe list after a wait or a helper's OK, depending on the PWID's support level.

---

## 1. Personas

| Actor (role) | Persona | Type |
|---|---|---|
| **PWID user** | John Tan, 27 | Primary, human |
| **Family Supporter** | Ben Tan, 32, John's older brother | Secondary, human (primary in UC-5b) |
| **PWID user who needs more help** | Hafiz, 24 | Primary, human (appears in UC-5 A6) |
| **Notification service** | Sends alerts and replies between John and his helper | Secondary, external system |
| **ScamShield** | Singapore's 24/7 scam helpline (1799) | Secondary, external service |

### P1. PWID user = John Tan, 27 (primary actor)

| | John |
|---|---|
| **Who** | 27, mild intellectual disability; lives with his brother in Tampines; works part-time at a bakery and earns about S$1,200 a month |
| **Support level** | Some help |
| **Context of use** | His own smartphone, in a mobile browser; opens the app on the bus or at home after work, right after someone asks him for money |
| **Digital skills** | Uses Instagram, WhatsApp and PayNow every day; reads short sentences best; prefers icons and voice |
| **Goal** | Pay the people he knows **without being tricked by strangers**, and decide for himself |
| **Pain points** | • Hates saying no, so he acts before thinking when a friend sounds in trouble<br>• Can't always tell a real friend from someone who only chats online<br>• Feels embarrassed and "treated like a kid" when his brother checks his phone |
| **What he does in this use case** | Adds the people he trusts to his Safe list; picks who he is paying; reads the result; chooses to wait, ask Ben, call ScamShield or cancel; comes back after the wait to decide |
| **Permissions** | The **only** person who chooses his Safe people and their limits (new people follow his support level rules), who is told about his pauses, and what Ben can see |
| **Quote** | *"I want to help my friends, but I don't want to lose my money."* |
| **Scenario** | On a Friday night, his online friend "Jason" of 3 months messages: "I'm stuck, please PayNow me S$300 today." John feels bad for him and opens his banking app, then remembers the SafeStep button on his home screen. He taps it, types 300 and looks for Jason in his Safe people, but Jason isn't there. He taps **Someone new**, types "Jason" and picks **Online only**. The app says **Looks risky** and shows "Jason is not on your Safe list. You only met online." John taps **Wait 24 hours**. The next day he cancels, and feels proud he stopped himself. |

### P2. Family Supporter = Ben Tan, 32 (secondary actor; primary in UC-5b)

A person John has **added and given consent to** as a supporter.
- **Can:** see only the amount, who John is paying, the risk level and the reasons for a pause John sends or agreed to share; reply with a short message; say OK or not yet when John wants to add a new Safe person.
- **Cannot:** read John's chats, block or move money, or change John's settings.

| | Ben |
|---|---|
| **Who** | John's older brother; works shifts as a nurse; not very tech-savvy |
| **Context of use** | His own smartphone; reads notifications during breaks at the hospital |
| **Goal** | Stop John losing his savings **without taking over his accounts** |
| **Pain points** | • He finds out about scams only after the money is gone<br>• Checking John's phone causes arguments, and John has started hiding things<br>• He can't watch John's phone during the day because of his shifts |
| **What he does in this use case** | Gets an alert when John is about to pay a new person; reads the short summary; replies "Please wait", "OK, looks fine" or "Call John"; says OK or not yet to a new Safe person; asks John for more detail if needed |
| **Quote** | *"I want to help him, not control him."* |
| **Scenario** | During a night shift break, Ben gets a notification: "John is about to pay a new person. Looks risky." He sees S$300, "Jason (new person, met online only)" and two plain reasons, but not the chat. He taps **Please wait** with the message "Let's talk tonight." John sees it, cancels, and Ben is relieved he didn't need to take John's phone. |

### P3. PWID user who needs more help = Hafiz, 24

| | Hafiz |
|---|---|
| **Who** | 24, intellectual disability; lives with his parents and his older brother Farid in Woodlands; works part-time packing items at a warehouse |
| **Support level** | More help |
| **Context of use** | His own smartphone, in a mobile browser; uses it at home in the evenings while playing online games |
| **Digital skills** | Uses WhatsApp and online games every day; reads very little, so he relies on pictures, big buttons and read-aloud; has never used internet banking on his own |
| **Goal** | Play and chat with online friends **without being tricked into paying**, and have Farid check anything new with him |
| **Pain points** | • Can't tell a real request from a trick, especially when it comes from a "teammate"<br>• Players push him with "buy it now or you lose the game"<br>• Gets nervous reading long messages, so he clicks through quickly |
| **What he does in this use case** | Picks who he is paying using photos; picks what they want using pictures; waits for Farid's reply; cannot continue a risky payment or add a new Safe person until Farid says OK |
| **Permissions** | Farid (his helper) is told about every Be careful and Looks risky pause, and must say OK before Hafiz can continue a risky payment or add a Safe person. Hafiz agreed to this when he chose More help. Only Hafiz can change who his helper is. |
| **Quote** | *"I don't know which requests are tricks. I want my brother to check first."* |
| **Scenario** | During a game, a player called "Coach" messages Hafiz: "Buy me S$50 of gift cards now or your team is out." Hafiz opens the app, picks **Someone new**, types "Coach", picks **Online only** and then **Gift cards**. The app shows a red cross, **Looks risky**, and reads it aloud: "Real people don't ask for gift cards." It says "Your helper needs to say OK first." Hafiz taps **Ask Farid**. Farid replies **Please wait** and they talk it through that night. |

### P4. Notification service (secondary actor, external system)
- Sends the alert to the helper and the helper's reply back to the PWID.
- Returns **sent** or **failed** to the System. It never reads the contents of the pause beyond the short summary it is given.

### P5. ScamShield (secondary actor, external service)
- Singapore's 24/7 scam helpline, **1799**. The app only opens a call to 1799. Nothing from the pause is sent to ScamShield.

---

## 2. UC-5: Check who I'm paying

| | |
|---|---|
| **Actors** | John (primary), Ben (only if John agreed or asks), Notification service, ScamShield (only if John calls), System |
| **Goal** | Know whether the person he is about to pay is someone he trusts, and know what to do next |
| **Trigger** | Someone asks John to send money, buy gift cards or share bank details |

### Preconditions
1. John has a SafeStep account and is logged in.
2. John has a support level in his profile.
3. John has added the people he trusts to his Safe list (see S1). If the list is empty, only **Someone new** is shown.
4. For asking a helper: a helper (Ben) is added as a supporter with John's consent.

### Postconditions
- **Success:** The pause is saved with the amount, who John is paying, whether they are new, where he met them, what they want, risk score, wait time and what John decided. John has seen a result and a next step.
- **Success (helper told):** Ben is told about this one pause only.
- **Failure or exit:** John's progress is kept as a draft (see E3) and John sees a friendly message. The app never moves or blocks money. The choice stays with John.

### Main flow
1. John taps **I'm about to pay someone** on Home.
2. System shows a **5-second calm pause**: "Stop. Take a breath. Your money is safe." Next is disabled until it ends.
3. System asks "How much?" John types **300**. System checks it is a number from 1 to 10,000.
4. System asks **"Who are you paying?"** with photo cards of John's Safe people and a **Someone new** card. John taps **Someone new**, types **Jason**, and picks where he met him from icons: **Online only** / **Work** / **Family or friend in person**. John picks **Online only**.
5. System asks **"What do they want?"** with 3 picture cards: **Money**, **Gift cards**, **Bank details**. John picks **Money**.
6. System does **3 checks** and adds up the **risk score** (see the scoring table). Jason is not on the list (1 point), met only online (1 point), and wants money (0 points) → score **2** → **Looks risky** 🔴.
7. System shows the result with up to 3 plain reasons (e.g. "Jason is not on your Safe list." "You only met online.") and a 🔊 **Listen** button. If the amount is more than the person's limit, System adds "This is more than your limit of S$50."
8. System shows actions: **Wait 24 hours** / **Ask Ben** / **Cancel. I won't pay.** The button says **Ask (helper's name)** when John has a helper, and **Ask my helper** when he does not. A smaller link says **I think it's a scam**.
9. John taps **Wait 24 hours**.
10. System starts a 24-hour timer and shows "Good choice. We will remind you tomorrow." Because John's level is Some help and the result is Looks risky, System asks the Notification service to tell Ben (John agreed to this in his settings).
11. System saves the pause and shows "Well done for stopping! 👍"
12. Next day, System shows "Time is up. Do you still want to pay?" with **No, cancel** / **Ask Ben** / **I still want to pay**. John taps **No, cancel**.
13. System updates the pause to Cancelled and shows "You kept your money safe."

**Risk scoring (step 6)**

| Check | Points |
|---|---|
| Is the person on John's Safe list? | No → 1 |
| Did John meet them only online? (asked for new people only) | Yes → 1 |
| What do they want? | Bank details → 1 · Money → 0 |

| Score | Result |
|---|---|
| 0 | Safe person ✅ |
| 1 | Be careful ⚠️ |
| 2 or 3 | Looks risky 🔴 |

Special cases: **Gift cards** is always Looks risky (A5). **Bank details**, or an amount over the person's limit, is at least Be careful (A2, A5).

**How the wait depends on support level (used in steps 8 to 10)**

| Support level | Be careful | Looks risky |
|---|---|---|
| Independent | 1-hour wait, can skip | 24-hour wait, can skip |
| Some help | 24-hour wait | 24-hour wait, helper told |
| More help | 24-hour wait, helper told | Helper must say OK first |

### Alternate flows
- **A1 – Safe person within limit (step 6):** Score 0 → green ✅ "Sam is on your Safe list. OK to pay S$40." No wait. Reminder: "Never share codes or passwords." Pause saved.
- **A2 – Be careful (step 6):** Score 1, or a Safe person with an amount over their limit → yellow ⚠️ with reasons. Wait time follows the table above. Continue from step 8.
- **A3 – Ask my helper (step 9):** John taps **Ask Ben** → System shows "Ben will see this pause only" → John taps **Send** → Notification service sends it to Ben (see UC-5b). Pause saved as "Asked for help".
- **A4 – Voice input (step 3):** John taps 🎤 and says the amount. The number appears and he confirms it. If it isn't understood, see E9.
- **A5 – Gift cards or bank details (step 5):**
  - John picks **Gift cards** → the result is always **Looks risky**, whatever the score, with the reason "Real people don't ask for gift cards."
  - John picks **Bank details** → 1 point is added and the result is at least **Be careful**, with the reason "Never share bank details, codes or passwords."
- **A6 – More help level, Hafiz (step 8):** Hafiz sees "Your helper needs to say OK first." with a picture button **Ask Farid**. The **I still want to pay** button is hidden until Farid replies OK.
- **A7 – Independent level (step 10):** John can tap **I decide myself** to skip the wait. The choice is saved and no helper is told unless he asked.
- **A8 – I think it's a scam (step 8):** John taps **I think it's a scam** → System shows "Don't reply. Don't click. Block them." with a big **Call ScamShield 1799** button (one tap) and **Ask Ben**. Pause saved as "Thinks it's a scam".
- **A9 – I already paid (any step):** John taps **I already paid** → System shows calm urgent steps in this order:
  1. **Call your bank now** (24-hour hotline) and ask them to stop the payment.
  2. **Call the police** (1800-255-0000, or 999 if urgent) or report online.
  3. **Call ScamShield 1799** for advice.
  4. "Don't send more money." and **Ask Ben now**.

  Pause saved as "Already paid".
- **A10 – No helper added (step 8):** John has no supporter, so the button says **Ask my helper**. He taps it → "You haven't added a helper yet." Buttons: **Add a helper** or **Call ScamShield 1799**.
- **A11 – I still want to pay (step 12):** John taps **I still want to pay** → System shows "Are you sure? Money sent to a scammer may not come back." with **Yes, I decide** / **No, wait more**.
  - **Yes, I decide:** System saves the pause as "Paid by choice", shows "Never share codes or passwords." and tells Ben only if John agreed to be told after payments.
  - **No, wait more:** System adds another 24 hours and goes back to step 12 when it ends.
  - For a More help user like Hafiz, this button only shows after his helper has said OK (A6).
- **A12 – Add to my Safe people (step 7):** John has checked someone new he now trusts and taps **Add Jason to my Safe people** → System opens S1 with the name already filled in. The adding rules for his support level apply.

### Small flow
- **S1 – John adds a Safe person (first use, or Me → My Safe people):**
  1. John opens **Me → My Safe people** and taps **Add a person**. On first use, System asks him to add his first person.
  2. System asks for a **name**, an optional **photo**, a **mobile number** and a **limit** ("How much do you usually pay them?", S$50 is filled in).
  3. John fills it in and taps **Save**.
  4. System checks the name is not empty, the number is an 8-digit Singapore mobile number, the limit is from 1 to 10,000, and the list has fewer than 10 people.
  5. System applies the rule for John's level: **Independent** is saved now; **Some help** tells Ben and saves after 24 hours; **More help** saves only after the helper says OK (see UC-5b A5). The person shows as "Waiting" until then.
  6. System shows "Saved." or "Waiting for Ben."

  The limit does **not** change the risk score. It adds a reminder line on the result (step 7) and makes the result at least Be careful if the amount is over it (A2).

### Exception flows
- **E1 – Invalid amount (step 3):** The box is empty, zero, negative or over 10,000. System shows "Please type how much, like 50." John stays on step 3. Nothing is saved.
- **E2 – Name missing (step 4):** John picks **Someone new** but leaves the name empty. System shows "Please type their name." John stays on step 4.
- **E3 – John leaves halfway (steps 3 to 7):** The app is closed or times out. System **saves John's progress as a draft** (the answers so far). When John returns within 24 hours, System shows "Welcome back. Carry on?" with **Carry on** / **Start again**. After 24 hours the draft is deleted. A draft is never shown to Ben.
- **E4 – Notification fails (step 10 or A3):** The Notification service returns failed. System keeps John's pause and timer, tries once more, and shows the alert to Ben the next time he opens the app. John is never blocked.
- **E5 – Save fails (step 11):** System shows "We couldn't save this, but the result is still correct." The timer still runs while the app is open.
- **E6 – Timer ends while the app is closed (step 12):** System shows the "Time is up" reminder the next time John opens the app. The app takes no money action.
- **E7 – Wrong card or button tapped (steps 3 to 5):** A **Back** button is on every screen, so John can pick the right person again. Nothing is scored until step 6.
- **E8 – Listen not available (step 7):** System shows "Turn on your sound to hear this." The text stays on screen, so John can continue.
- **E9 – Voice not understood or microphone blocked (A4):** System shows "Sorry, I didn't hear that. Try again or type it." The typing box stays on screen. If the microphone is blocked, System shows "Turn on the microphone, or type the amount."
- **E10 – Call can't start (A8, A9):** The phone can't open a call. System shows the number (1799, or the bank or police number) in big text, with "Ask someone to call for you" and **Ask Ben**.
- **E11 – Invalid Safe person details (S1 step 4):** The name is empty, the number is not a Singapore mobile number, the limit is not from 1 to 10,000, or the list already has 10 people. System shows a short message (e.g. "Please type 8 numbers" or "You have 10 people. Remove one first.") and keeps what John typed.

---

## 3. UC-5b: Supporter replies to a pause

| | |
|---|---|
| **Actors** | Ben (primary), John, Notification service, System |
| **Goal** | Help John think it through without taking control or reading his chats |
| **Trigger** | Ben gets an alert about one of John's pauses, or a request to add a Safe person |

### Preconditions
1. Ben is logged in to the application.
2. Ben is added as John's supporter and John agreed to share pause alerts.
3. John has a pause that is Looks risky for his level, or he tapped Ask Ben (UC-5 A3), or he asked to add a Safe person (UC-5 S1).

### Postconditions
- **Success:** John sees Ben's reply on his pause. Ben sees "Sent."
- **Always:** Ben never sees John's chat, and cannot block or move money. John decides.

### Main flow
1. Notification service sends Ben a notification: "John is about to pay a new person. Looks risky."
2. Ben opens it. System shows only the **amount (S$300)**, **who John is paying (Jason, new person, met online only)**, the **risk level** and up to 3 reasons. No chat is shown.
3. System shows replies: **Please wait** / **OK, looks fine** / **Call John**.
4. Ben taps **Please wait** and picks a short message: "Let's talk tonight."
5. System sends it to John through the Notification service as "Ben says: please wait" with an icon, and adds it to the pause.
6. System shows Ben "Sent. John will decide."

### Alternate flows
- **A1 – OK, looks fine (step 4):** John sees "Ben says OK. You decide." For a More help user like Hafiz, this also unlocks **I still want to pay**.
- **A2 – Call John (step 4):** System opens a call to John's saved number. No reply is sent unless Ben chooses one.
- **A3 – Ben wants more detail (step 2):** He taps **Ask John to show more**. John sees "Ben would like to see more. Show him?" with **Yes, show** / **No**. If **No**, Ben sees "John chose not to share more." (neutral, no blame)
- **A4 – No reply in 24 hours (after step 1):** System reminds Ben once. John sees "Ben hasn't replied. You can call ScamShield 1799 or ask someone else."
- **A5 – Add a Safe person (step 1):** Ben gets "John wants to add Jason to his Safe people." He sees the name and limit only. He taps **OK, add** or **Not yet**. John sees "Ben says OK. Jason is saved." or "Ben says not yet."

### Exception flows
- **E1 – Pause no longer exists (step 2):** John deleted the pause before Ben opened it. System shows "This pause is no longer there." and goes back to Ben's home.
- **E2 – Consent removed (step 2):** John has removed Ben as a supporter or turned off alerts. System shows "You can't see this any more." Nothing about the pause is shown.
- **E3 – Reply fails to send (step 5):** System shows Ben "We couldn't send this. Try again." His reply is kept, retried once, and John sees it the next time he opens the app.
- **E4 – No phone number saved (A2):** The call button is hidden. System shows "No number saved for John. Ask John to add it."
- **E5 – John already decided (step 4):** John cancelled or paid before Ben replied. System shows Ben "John already decided." and still lets him send a short message, labelled as late.
- **E6 – Ben's login has expired (step 2):** System asks Ben to log in, then opens the same pause. Nothing is shown before he logs in.

---

## 4. Traceability

Links each part of this feature back to the problem statement and the business needs in the business needs document.

| Requirement | Problem statement point | Business need | Where it is met |
|---|---|---|---|
| Forced 5-second calm pause before paying | Protective friction at high-risk moments | BN-1 | UC-5 step 2 |
| Pick who he is paying from a Safe list; 3 checks and a risk score; new people mean a 24-hour wait; the app slows John down but never blocks money | Protective friction | BN-1 | UC-5 steps 4 to 6, 9 to 12, A5, S1 |
| Plain-word reasons, icons, Listen button, calm wording | Explain risk simply, without blame | BN-2 | UC-5 step 7, E8 |
| Call ScamShield 1799 if John thinks it's a scam; bank, police and ScamShield if he already paid | Easy help requests | BN-3 | UC-5 A8, A9 |
| Ask Ben with one tap; Ben alerted only about real risks and only with John's consent | Easy help, consented alerts | BN-3 | UC-5 step 10, A3, UC-5b main flow |
| Ben sees only amount, who John is paying, risk and reasons, never the chat | Privacy and independence | BN-4 | UC-5b step 2 |
| John chooses his own Safe people and limits; Ben can only reply; John makes the final choice, including "I still want to pay" | Privacy and independence | BN-4 | UC-5 S1, A11, UC-5b A1, A5 |

| Use case / part | Personas | Business needs |
|---|---|---|
| UC-5 main flow | John | BN-1, BN-2 |
| UC-5 A3, A8, A9 | John, Ben, Notification service, ScamShield | BN-3 |
| UC-5 S1, A11 | John | BN-4 |
| UC-5b | Ben, John, Notification service | BN-3, BN-4 |

---

## 5. AI collaboration record

**AI tool used:** Claude (Anthropic), as a drafting partner.
Wireframe tool: _to be added once Figma work starts_.

| Section | AI-assisted? | What AI produced | How it was evaluated, changed or rejected |
|---|---|---|---|
| Personas | Yes | Helped with their details and scenarios, using the same persona template as the team | Checked that they relate to the problem statement and the use case |
| UC-5 | Yes | Main flow with 13 steps, 12 alternate flows, 1 small flow, 11 exception flows, scoring and support-level tables | Checked that the step numbers match the alternate and exception flows |
| UC-5b | Yes | Main flow with 6 steps, 5 alternate flows, 6 exception flows | Checked that the step numbers match the alternate and exception flows; checked that Ben only sees the amount, risk and reasons, never John's chat |
| Traceability | Yes | A table linking the key parts to the problem statement and business needs | Checked each row points to a real step and a business need |

**Improvements made (after review):**
- Changed the feature to Trusted Payee Management, which checks who John is paying against his Safe list, so that there is no overlap of features and everyone in the group has a unique feature
- Added exception flows to UC-5 and UC-5b
- Added more detail and a scenario to each persona, using the same template as the team
- Saved John's progress as a draft when he leaves halfway
- Added the "What do they want?" question (Money, Gift cards, Bank details)
- Added ScamShield (1799) when John thinks it's a scam, and bank and police steps if he already paid
- Added a risk score to the main flow, worked out from 3 simple checks
- Added an alternate flow for "I still want to pay"
- Added the Notification service and ScamShield as secondary actors
- Button now says "Ask (helper's name)", or "Ask my helper" if there is no helper
- Added exception flows for voice input
- Added "Ben is logged in" to the UC-5b preconditions
- Added a small flow for John to add a Safe person and set their limit
- Added traceability to the problem statement and business needs

**Self-checked and peer reviewed by:** Adam, Jia Xuan, Chengzheng and Afraz
