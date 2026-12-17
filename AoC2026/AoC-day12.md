# Day 12: Race conditions (Wareville Incident Review Portal)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/raceconditions-aoc2026-k7m4qz9x2p

## What today covered

The GET Bandits abused a timing flaw in the Wareville Incident Review Portal. The portal reviews suspicious reports and can issue a temporary investigation token, and the rule is one token per report. A single report ended up with several valid tokens, which is a race condition.

### What a race condition is

Think of one cookie and two elves who ask for it at almost the same moment. The system checks "is the cookie still there?" for both before it records that the first elf took it, so both get a yes. In a web app it's the same pattern: check if an action is allowed, do it, then save the new state. If requests slip in between the check and the save, something meant to happen once happens many times.

The portal's backend does exactly that: 1) check if the report already has a token, 2) generate the token, 3) mark the report as processed. The AI reviewer only recommends "issue token", the backend decides, so the bug is not in the AI part.

### Looking at the portal

**Why:** I wanted to see the normal behaviour first.

**Result:** The report was classified as high risk. Clicking Issue Investigation Token once created a token and changed "Token issued" from No to Yes. Clicking again got rejected, so one request at a time the rule works. Reset Lab put it back to the start.

### Finding the sensitive request

The button sends `POST /api/reports/12/issue-token`. POST means it changes data, `12` is the report ID, and the response holds the new token. That's the request worth hammering.

### Sending concurrent requests

**Why:** Clicking fast isn't enough, so I sent several requests at once to hit the gap between the check and the update.

A short Python script with `ThreadPoolExecutor` (10 workers) that POSTs to `http://<TARGET_IP>/api/reports/12/issue-token`.

**Result:** After refreshing the report, the Token History showed more than one valid token for the same report. Several requests passed the check before the report was marked as processed.

### Takeaway

The backend has to enforce the rule itself, even when requests arrive together. The fixes mentioned: do check and update as one atomic operation, use database locking, use transactions with a uniqueness constraint (one token per report), and make repeated requests idempotent so they don't create extra tokens.