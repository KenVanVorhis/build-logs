---
id: BL-20261206-03
date: 2026-12-06
entity: [Ken Van Vorhis, Prometheus Exotics]
system: google-workspace
status: shipped
builds_on: []
video: https://www.youtube.com/watch?v=uLsZGSIt8nk
articles:
  linkedin:
  x:
---

# One Google login split into an account for each brand, inside one Workspace

## What was built

One Google account used to sit under everything I run. It carried my personal brand's address and my rental agency's address as aliases, so all the mail landed in 1 inbox and every tool was signed up under the same login. On December 6, 2026 that account was split, and on December 8 the accounts were sorted by company. It all stays inside the 1 Google Workspace I already had.

- **The operator account.** The original account, renamed to my personal brand's address. It's the account I act through, and it still holds about 28 tool sign-ins.
- **A brand account for the rental agency and one for a third brand.** Each has its own login and its own inbox. I'm not naming the third brand yet.
- **A backup administrator.** A spare account that keeps admin rights.
- **The shared inboxes.** General, bookings, billing and press addresses are groups, and each group is now owned by its own brand's account.
- **An organizational unit for each company.** Each unit holds that company's accounts.
- **A record of the whole Workspace.** One note lists every user, alias, role, domain, group and license, and every later change is checked against it.

## How the pieces connect

1. The operator account owns the tool logins. Renaming it changed its address and nothing else, because the logins are tied to the account and the address is a label on it.
2. Each brand's mail goes to a group, and the group delivers to that brand's account. The operator account is in none of the rental agency's groups, so a rental inquiry lands only in the rental inbox.
3. Accounts are sorted by organizational unit, and shared inboxes are sorted by domain, because a unit can hold users and devices and can't hold a group.
4. The backup administrator sits at the top level, outside every company's unit.
5. The record note is updated in the same session as any change, so it always shows the Workspace as it stands.

## Steps

1. Audit everything the main account owns before touching it. Read only, nothing changed.
2. Take the brand addresses off the main account as aliases, so they're free to become users of their own.
3. Create the 2 brand users.
4. Remove 2 accounts nobody was using, and move their files to the main account.
5. Rename the main account to my personal brand's address. The old address stays on it as an alias.
6. Change the Workspace's primary domain to match the operator.
7. Add each brand account to its brand's shared inboxes and read the member lists back.
8. Make the brand account the owner of those inboxes and take the operator out of them. This was done the next day.
9. On December 8, rename the unit that already existed for the rental company, create the other 2 units, and move each account into its company's unit.
10. Create the third brand's first 2 shared inboxes, a general one and a support one, open to outside senders and joined by invitation only.
11. Send a test email from an outside account to both new inboxes and confirm it arrives in the brand's account.

## What broke and how it got fixed

- **Licenses attach to every user automatically.** The settings page that controls it wouldn't open, so removing the 2 unused accounts was the only way to add 2 brand accounts and keep the bill flat.
- **The admin console asks for the password again in the middle of a session.** An AI can't type it, so the last group change waited until I typed it myself the next day.
- **I changed my mind about which account should be the operator.** The spare account was renamed first and then renamed back within half an hour, once I decided the main account should stay the one I act through.
- **Groups can't be put into organizational units.** I asked for each shared inbox to sit in its company's unit. Google doesn't support that, so the accounts went into the units and the inboxes stay split by domain.
- **The group form slipped a stray character into the first new address.** It was caught and corrected before the group was created.
- **An existing unit was renamed instead of creating a second one.** The rental company already had a unit under an older name.

## The design choice worth copying

Rename the account that owns everything, and don't migrate it. A Workspace account is an object with a fixed ID, and its address is a label. So the account that holds every tool login keeps them when the label changes, and the brand addresses become new accounts beside it. The other half is to keep 1 Workspace. Each brand gets an account, an inbox and a unit, and I still manage all of them from one admin console.

## Not proven yet

The sign-ins on the outside tools still have to be tested one by one after the rename. The brand accounts haven't been added to the analytics and search tools, which still sit with the operator account. No unit has rules of its own yet, so every unit behaves the same today. Every new user adds a license until the automatic assignment can be turned off. My AI reads mail through a connector that reaches 1 Google account, so it no longer sees the brand inboxes, and how it will read them isn't settled. A Google Cloud project now exists for each brand, and nothing has been measured from that yet.

## Tools

Claude, Google Workspace.
