# Changes to the project plan

30 December 2026

Keep this note alongside steps 1 to 4. Where the older plans differ, use the decisions here. The project still has ten main features. Account changes fit under registration and access, station setup fits under administration and the directory, and transfers fit under officer review.

## Police station and admin accounts

There are three account types. Civilians register themselves. Administrators can create police station accounts and admin accounts from the **Create account** page. Some police station and admin accounts are already set up when the application starts.

When a station joins, the administrator first checks the station directory. If the station is already listed, the administrator selects it. If it is missing, the administrator adds its name, district, thana and contact details, then creates a police account linked to it.

Each station has one police account. Officers at the same station share that login. The history shows which station handled a complaint, but the login alone can’t identify the officer who made a change.

Several devices could use the same station login in a connected system. Our offline demo uses local text files on one computer, so separate devices won’t automatically share updates.

## Profile and sign out

Every signed-in user can open **My profile** and sign out. A civilian sees their own account details. Officers see the station’s profile. Administrators see their own details and role. Police staff cannot use the profile page to look up a civilian.

Signing out returns the user to the public home page. Close private screens and clear the previous user’s information so the next person using the same computer cannot see it.

## Transferring a complaint

The civilian’s residential address determines which station receives a new complaint. After that, the police account at the station handling the complaint can transfer it to another station. Exactly one station owns the complaint at any time.

Suppose Mirpur receives a complaint and transfers it to Dhanmondi. After the transfer, the complaint disappears from Mirpur’s queue and appears in Dhanmondi’s. Mirpur staff can no longer open it, even if they know its tracking number. The civilian follows the same complaint and can see which station now handles it.

Keep the original report, replies, attachments, identity choice and status together. Any outstanding reminder follows the complaint to the new station. A transfer should never create a second complaint.

## Earlier decisions that differ from the original idea

1. All categories use the same complaint form. Only the suggested evidence above the attachments field changes. Civilians can submit without attachments and provide evidence later if requested.
2. A standard report includes the civilian’s identity details. Choosing anonymity hides them from police for that complaint. Administrators retain access.
3. Police can add confirmed scams to the watchlist and remove entries. Administrators can only remove entries. Neither role edits an entry in place.

## Suggested rules for the team to confirm

- Start with a view-only profile. Decide separately which details users may change.
- Before enabling a new station for automatic routing, check that its district and thana identify one destination. If two stations cover the same area, the team needs a routing rule.
- Allow transfers only for open complaints. Ask for a reason and show the destination before confirmation. Record both stations, the time and the reason.
- Reject a transfer to the same station or an unavailable station. If saving fails, the original station keeps the complaint.
- Keep the existing reminder schedule so a transfer cannot hide an overdue complaint.

## A quick test

Create a new station and its shared police account as an administrator. Sign out and check that the account creation page is no longer accessible. Transfer an anonymous complaint to the new station from its current station. Restart the application and check both police accounts. Only the receiving station should see the complaint. The civilian should still see the full history under the original tracking number, and the receiving station should see no civilian identity fields.
