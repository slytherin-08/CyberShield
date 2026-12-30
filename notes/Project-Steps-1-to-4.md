# Cybercrime reporting and management system

## Step 1. What problem are we solving?

A student pays Tk 2,500 through bKash for a pair of earphones. A week later, the order still hasn’t arrived. The seller has blocked the student, and the shop’s page is nowhere to be found.

The student has a payment receipt but doesn’t know what else the police might need. Should they wait until they find the shop’s profile? If they report the incident today and find the profile tomorrow, how will they get it to the officer handling the complaint?

We want civilians in Bangladesh to be able to report what happened with whatever information they have. The complaint form suggests useful evidence for the type of incident they select. They can submit it without attachments, follow the complaint using a tracking number and add details later. Anyone uncomfortable sharing their identity with the police can choose to hide it for that particular complaint.

The system sends the complaint to the station serving the civilian’s residential area. Police staff can ask questions, record progress and transfer the complaint if another station needs to take over. Keeping the conversation in one place lets both sides see what has happened and who needs to respond next. Reminders help staff spot complaints that have gone too long without attention.

Administrators manage police station and admin accounts, handle misuse and keep public information up to date. Anyone can look up a station, read reporting advice or check whether a shop appears on the scam watchlist.

We’ll demonstrate the whole process on one computer using Java Swing and fictional records. No information goes to a real police station, payment provider or government service.

## Step 2. What will the application do?

### 1. Registration and access

Civilians register with their national identity number, name and date of birth. We’ll check these against the fictional records in `nid.txt`. They also provide a phone number, login details and their current residential address, including district, thana and street.

There are three account types. Civilians register themselves. Administrators can create police station accounts and admin accounts from the **Create account** page. Some police station and admin accounts are already set up when the application starts.

Each station has one police account. Officers at the same station share that login. The history shows which station handled a complaint, but the login alone can’t identify the officer who made a change.

Several devices could use the same station login in a connected system. Our offline demo uses local text files on one computer, so separate devices won’t automatically share updates.

Everyone who signs in can open their own profile and sign out. Officers see the station’s profile when they sign in. Signing out closes private screens and returns the user to the home page.

**Try it.** Register once, then try the same identity number again. The second attempt should fail. A birth date that doesn’t match should also fail. If the identity file is missing, explain why registration is unavailable and keep the public pages open. After signing out, check that the next user can’t return to the previous user’s profile.

### 2. Guided complaints

Everyone uses the same form. It asks for the category, incident date and description. The civilian can also choose to hide their identity and attach files.

Selecting a category changes only the guidance above the attachments field. For shopping fraud, the student would see this message.

> **Suggested evidence (optional)**
>
> If you have them, include the payment service, amount, transaction number, recipient’s phone number, seller’s profile and receipt.

The student can attach one file, several files or none at all. If an officer needs something specific, they can ask for it later.

**Try it.** Write a description, then switch from shopping fraud to harassment. The suggestions should change and the description should stay. Try submitting with zero, one and several attachments. All three should work. A blank description should prompt the civilian to complete it without clearing the form.

### 3. Automatic routing

The system looks up the civilian’s residential district and thana in the station directory. A student who lives in Mirpur and makes a payment while visiting Dhanmondi would initially report to Mirpur. The student never has to choose a station.

Once the complaint is saved, the student sees a tracking number, the station name and the current status. Moving house later doesn’t move an existing complaint.

**Try it.** Check the Mirpur example. Then try an address that matches no station and one that matches two. In either case, keep the form open and explain why the system can’t choose a station. Issue a tracking number only after a successful save.

### 4. Police review and transfers

Police staff can review complaints belonging to their station, ask for more information, record progress and explain the outcome.

If another station needs to take over, the current station can transfer the complaint. **Each complaint belongs to exactly one station at a time.** Once the transfer succeeds, the receiving station can open it and the previous station loses access. The civilian keeps the same tracking number.

**Try it.** Have Mirpur ask for the shop’s profile, then transfer the complaint to Dhanmondi. Check that Dhanmondi can see the question and that Mirpur can no longer open the complaint, even with the tracking number.

### 5. Tracking and follow-up

Civilians can see their own complaints after signing in. While a complaint is open, they can answer questions, correct a mistake or add evidence. Each addition has a date so everyone can tell what changed and when. The original account stays intact.

**Try it.** Add the missing shop profile the next day. Check that the original description and the reply are both visible. Sign in as another civilian and search for the same tracking number. The complaint should stay private.

### 6. Complaint lists

Civilians see their own complaints, police staff see their station’s complaints and administrators see all complaints. Search and sort work within those limits. Each page shows up to 20 complaints. Finished complaints remain available to read.

**Try it.** With 21 visible complaints, check that the first page shows 20 and the second shows one. Reverse the date order and check both pages. An inaccessible complaint should never appear in the results or affect the count.

### 7. Administration and moderation

When a station joins, the administrator looks it up in the directory. If it’s missing, the administrator adds its name, district, thana and contact details. They then create the station’s shared police account if it doesn’t already have one.

Administrators can also update public information, close abusive complaints with a reason and suspend accounts for repeated misuse. The complaint history remains available for review.

**Try it.** Create a police account for a station. Try adding a second one for the same station and check that the application refuses it. Try closing an abusive complaint without a reason. The application should ask for one before closing it. Check that police staff can’t suspend an account.

### 8. Scam watchlist

Once an investigation confirms fraud, police staff can choose **Add to watchlist**. The entry becomes searchable immediately. Resolving a complaint alone doesn’t put anyone on the list.

Police staff can add and remove entries. Administrators can only remove them. Nobody edits an entry in place. Anyone can search by shop name or phone number. Public results leave out the complainant’s identity, private messages and evidence.

**Try it.** Try adding a shop while the allegation is still under review. The application should refuse. After confirmation, add the shop and find it while signed out. Test removal by police and by an administrator on separate entries. Both original complaints should remain intact.

### 9. Inactivity alerts

A reminder tells police staff that a complaint needs attention. It measures how long someone has been waiting for a response. An investigation can take longer than the reminder interval.

We’re considering the following schedule.

| Situation | When to show a reminder |
|---|---|
| Nobody has started reviewing the complaint | After 48 hours |
| Review or investigation is underway | After seven days without a recorded police update |
| Police have asked the civilian a question | Pause reminders until the civilian replies |
| The complaint has ended | Stop reminders |

A background task would check once at startup and every minute after that. Opening the complaint wouldn’t count as progress. A recorded update or a reply to a request would start a fresh follow-up interval.

**Try it.** Check a pending complaint just before and just after 48 hours. Only one reminder should appear on the first check after it becomes due. Ask for information, then reply as the civilian. The old reminder should stay cleared after a restart.

### 10. Awareness and contacts

Visitors can read reporting instructions, common questions, prevention advice and legal information. They can also find helplines and search the directory for a station’s phone number and email address.

**Try it.** Find a station while signed out, then search for a station that doesn’t exist. The page should say when there’s no match. Choosing to file a complaint should take a signed-out visitor to civilian sign-in.

### What happens when we close the application?

A second background task periodically saves changes to text files. The application saves any remaining changes on exit and reloads them at startup. This includes accounts, suspensions, station details, complaint history, ownership, privacy choices, reminder times, watchlist entries and public information.

If a save fails, the user should be able to retry without typing everything again. The application should never show a receipt for a complaint it couldn’t save.

## Step 3. Who can do what?

A visitor is someone who hasn’t signed in. An anonymous complaint still belongs to a registered civilian. The same person can file one complaint openly and another anonymously.

| Action | Visitor | Civilian | Police station | Administrator |
|---|---|---|---|---|
| Read public information and search the watchlist | Yes | Yes | Yes | Yes |
| Register as a civilian | Yes | No | No | No |
| View own profile and sign out | No | Yes | Yes | Yes |
| Create police station or admin accounts or add stations | No | No | No | Yes |
| Submit a complaint and choose anonymity | No | Yes | No | No |
| Read, search and sort complaints | No | Own only | Current station only | All |
| See identity details on a standard report | No | Own only | Current station only | Yes |
| See identity details on an anonymous report | No | Own only | No | Yes |
| Open a civilian’s account | No | Own only | No | For moderation |
| Add a reply, correction or evidence | No | Own open complaints | No | No |
| Start review, request details or record progress | No | No | Own station’s open complaints | No |
| Transfer a complaint | No | No | Current station only | No |
| Resolve or reject a complaint | No | No | Current station only | No |
| Close an abusive complaint or suspend an account | No | No | No | Yes |
| Add a watchlist entry | No | No | Confirmed fraud only | No |
| Remove a watchlist entry | No | No | Yes | Yes |
| Update public guidance and contacts | No | No | No | Yes |

Nobody can rewrite the original statement, edit a watchlist entry in place or reopen a finished complaint.

### What police staff see

A standard report includes the civilian’s name, national identity number, date of birth, phone number, account identifier and home address. Police staff can read those details in the report. They can’t open the civilian’s account.

If the civilian chooses anonymity, hide all six details from police staff throughout the application, including searches, reminders, replies and transferred complaints. Use the tracking number to identify the complaint. Administrators can still identify the account.

Before submission, remind civilians that their own words or attachments could reveal who they are.

## Step 4. Follow one complaint from start to finish

The student from Mirpur chooses to remain anonymous. They describe the payment and submit the complaint without attachments. The application gives them tracking number `C-001`.

The following walkthrough uses working names for the complaint stages.

| Current status | What happens | Next status | What the student sees |
|---|---|---|---|
| Draft | The student submits the form and the application saves it | Pending | The tracking number and Mirpur station |
| Pending | Mirpur staff start reviewing it | Under review | Review has started |
| Under review | An officer asks for the seller’s profile | Awaiting civilian reply | The officer’s question |
| Awaiting civilian reply | The student finds the profile and adds the link | Under review | The dated reply beside the original complaint |
| Under review | Mirpur transfers the complaint to Dhanmondi | Under review | The new station and the same tracking number |
| Under review | Dhanmondi starts investigating | Investigating | The investigation has started |
| Investigating | An officer records progress | Investigating | A new update in the history |
| Investigating | The officer records the outcome and explains it | Resolved | The outcome and the full history |

In this example, the investigation confirms fraud. The officer adds the shop to the watchlist. A visitor can now find the shop without seeing who reported it.

### What if things go differently?

| Current status | What happens | Result |
|---|---|---|
| Draft | The address has no unique station match or saving fails | The form stays open. No tracking number is issued. |
| Pending | No officer is available | The complaint stays with its station. A reminder appears when due. |
| Pending | An officer tries to resolve it immediately | It stays pending until review begins. |
| Investigating | The officer asks another question | Reminders pause. The investigation resumes when the civilian replies. |
| Under review or investigating | An officer explains why the complaint can’t proceed | The student sees the reason and the status changes to rejected. |
| Any open stage | An administrator records why the submission is abusive | The student sees the reason and the status changes to closed by administrator. |
| Any finished stage | Someone tries to add evidence or change the outcome | The application refuses the change and preserves the history. |

### What we still need to agree on

- **Profiles.** Should profiles be view-only at first?
- **Station coverage.** If two stations serve the same district and thana, what extra address detail should decide where a new complaint goes?
- **Transfers.** We suggest allowing only open complaints to move. Ask for a reason, confirm the destination and record both stations and the time. Keep any existing reminder. Refuse a transfer to the same station or an unavailable one. If saving fails, the original station should keep the complaint.
- **Attachments.** The course requires text-only storage. One option is to save file names and local paths. The files would stay on the demonstration computer. If someone moves a file, the application should explain that it’s unavailable and still show the complaint.
- **Timing and status names.** Confirm the proposed reminder intervals in step 2 and the stage names in the walkthrough before drawing the diagrams.

### One last check

Restart the application. The student should still see the full history under `C-001`. Dhanmondi should see the report without the student’s identity details. Mirpur should no longer have access. The resolved complaint should have no reminder, and the public watchlist should still show the shop.
