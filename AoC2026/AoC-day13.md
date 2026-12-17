# Day 13: SOC, SIEM and logs (Wareville Watch)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/socfundamentals-aoc2026-ta70kvk9k1

## What today covered

Wareville loses power and McSkidy watches the whole town from the SOC (Security Operations Centre). Every device keeps records of what it does, and the SOC brings them together in one place so one analyst can see everything from one desk. Today was about how that works and how to handle an alert.

### Source and destination

In a network record the source is where the activity started and the destination is where it was going. The first record was `SCHOOL-LAPTOP-03` connecting to `school.wareville.local` at 08:02, with Action: Allowed. The action is the decision of whatever was in the path, here a firewall (a connection that breaks a rule would say Blocked). Normal records like this show what normal looks like, so odd ones stand out later.

### Logs and the SIEM

- **Event:** one thing that happened, like a login or a connection.
- **Log:** a stored record of events.
- **Host sources:** the devices themselves (laptops, servers). They tell what happened on a machine.
- **Network sources:** firewalls, proxies, DNS servers. They tell what travelled between machines.

An agent on each device sends its logs to one central platform, the SIEM (Security Information and Event Management). It collects them (ingestion), puts them in one format and stores them together. Then detection rules run over them, and when a rule matches the SIEM raises an **alert**. An **incident** is a problem that has been confirmed. So an alert is a question, not a verdict, and only investigation turns it into an incident or closes it.

### Working an alert

**Why:** An alert said "Generator controller accessed" from `MCSKIDY-SOC` to `HOUSE-GENERATOR` at 08:05, which sounds scary.

**Result:** The maintenance schedule had a daily generator status check at 08:05, and the time, source and destination all matched. The rule was right to flag it, but the context shows expected activity, so it gets closed with the reason written down. Closing an alert with a reason is a valid result too.

### The real one: grid controller

The alert was "Grid controller heartbeat lost" on `GRID-TRAIN-01` at 08:15. A heartbeat is a small regular message that says a device is still online. Timeline:

- 08:11 `GRID-TRAIN-01` to `updates.wareville.local`, allowed (approved destination, routine)
- 08:12 test account sign-in from `TBFC-LAPTOP-07` (context only, doesn't prove an unapproved action or who was at the keyboard)
- 08:13 `GRID-TRAIN-01` to `10.10.24.19`, three connections (not on the approved list)
- 08:14 heartbeat to `soc.wareville.local` stopped

**Result:** The suspicious part is a bare IP that isn't approved, contacted three times, followed right away by the heartbeat stopping. Closing it would throw away a real lead, but declaring a confirmed attack would claim more than the records show (not who or why). So the right call was to escalate for investigation.

### Hand-off

A good hand-off separates what I observed from what I concluded. I note the affected asset (`GRID-TRAIN-01`), the observation (unapproved destination contacted three times before the heartbeat stopped) and the next action (escalate). I don't name a cause for the blackout, because the evidence doesn't prove one. Guessing a culprit could send the next analyst after the wrong lead.

### Takeaway

An alert needs context before a decision: compare against the schedule and approved lists, then pick close, escalate or confirm. Same idea as the earlier log and traffic notes, just from the analyst's side.