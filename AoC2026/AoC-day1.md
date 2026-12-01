# Day [1]: Insider Threat (Local Users, Groups, Event Viewer)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/useraccounts-aoc2026-cynuneio91

## What this day covered

A Windows host investigation: finding who has access, spotting a suspicious
new account, and figuring out which one doesn't belong, using built-in GUI
tools (Local Users and Groups, Event Viewer) instead of the command line.

### Step 1-2: Who has access, who's admin

Opened **Local Users and Groups** on the desktop. The Users folder lists
every account on the machine, Groups > Administrators shows who actually
has admin rights, the accounts that matter most if compromised.

![Local Users and Groups - Administrators](images/day-1-01-admin-group.png)

### Step 3: Spotting new accounts

Opened **Event Viewer** > Security log, filtered on Event ID `4720`
(account creation). Each event's details pane shows who created which
account.

![Event Viewer filtered on 4720](images/day-1-02-event-4720.png)

**Result:** got a list of newly created accounts to treat as suspects.

### Step 4: Who logged in overnight

Filtered again on Event ID `4624` (logon). Checked for logins between
18:00 on 30 Nov (when the building emptied) and 08:00 on 1 Dec (when the
legitimate user logged in).

![Event Viewer filtered on 4624](images/day-1-03-event-4624.png)

Note: dates in this lab are day/month, so `01/12/2026` is 1 December, not
12 January. Easy to misread if you're used to month/day.

### Step 5: Checking alibis

Went through each suspect from steps 3-4 and checked the Notice Board and
Mail for any mention of them, a reason they'd be around, a shift, a task,
anything explaining their account or login.

Most of them had something: an email, a notice, some kind of reason. One
name had nothing at all, no mail, no notice board post, nothing explaining
why that account existed or logged in overnight. That's the one with no
alibi, so that's the intruder.

### Step 6: Locking the account out

Back in Local Users and Groups, opened the suspicious account's General
tab, ticked **Account is disabled**, applied.

![Disabling the suspicious account](images/day-1-04-disable-account.png)

**Result:** correctly identified and disabled the unauthorized account.

## Takeaway

Good reminder that not every investigation needs fancy tools, Windows Event
Viewer with the right Event IDs (4720 for creation, 4624 for logon) plus
basic alibi-checking got the job done. Filtering logs down to just the
relevant event type instead of scrolling through everything made this
manageable.
