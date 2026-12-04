# Day 3: Phishing (Spotting Fake Emails)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/phishing-aoc2026-o2380uhfet

## What this day covered

How phishing works, the red flags that give it away, and then a hands-on
inbox simulation where I had to decide for each email: real or phishing.

## Phishing is persuasion, not hacking

It doesn't break a firewall or crack any code, it tricks a person into
clicking a link, typing a password, or approving a payment. That makes it
social engineering: attacking human judgment instead of software.

Phishing emails usually pull on three levers at once:
- **Authority**: looks like it's from your employer or someone in charge
- **A tempting offer**: something nice and unexpected, which lowers your guard
- **Urgency**: act now, so you react instead of checking

Real examples from the room: a fake supplier invoice scheme that got
millions out of two huge tech companies, and a fake "Google security alert"
that led to a campaign staffer's mailbox being leaked. Neither involved
breaking into anything, just persuading someone.

AI makes this worse: attackers can generate thousands of unique,
personalized emails in one campaign, so "everyone got the same email" is
no longer a giveaway. Spam filters catch a lot, but not everything, so the
reader is the last line of defense.

## The five red flags

1. **Real sender vs display name**: the name is just a label anyone can
   set, check the actual address behind it
2. **Lookalike domains**: swapped letters (a capital `I` instead of a
   lowercase `l`), extra words, a missing letter
3. **Masked links**: the text on a button can point anywhere
4. **Urgency and pressure**: real organizations rarely demand action in
   the next few minutes
5. **Generic greetings**: "Dear Customer" often means a mass mailing

Also: bad grammar is no longer a reliable sign, AI writes flawless emails.

**Checking a link safely:** hover over it (desktop) or long-press (phone)
to see the real destination without visiting it. If it doesn't match what
the text promises, don't click. For unexpected requests, confirm through a
second channel you already trust, not contact details from the email itself.

## Hands-on: the inbox simulation

Went through a simulated inbox one email at a time. For each one I:
1. Expanded the sender and read the real address
2. Hovered over the links to see where they actually went
3. Looked at the greeting, the urgency, and the offer
4. Made the call: real or phishing

![Wareville inbox simulation](images/day-3-01-inbox.png)

After each answer the simulation shows which red flags were in the email
and explains the verdict, so a wrong call is a cheap lesson rather than a
real problem.

Two twists worth remembering:
- **Not every scary email is a scam.** A genuine message can use alarming
  wording and demand quick action and still be real. Judge the sender and
  the destination, not the mood.
- **Some phishing comes from a real, correct address**, because the
  sender's own mailbox was stolen first. If the request is unexpected,
  confirm it separately even when the sender and link look fine.

Passed the threshold and got the room's completion flag.

## Takeaway

One habit to keep: verify the source, then the destination, then the
request, and if anything fails, don't click, report it. Sender and link
usually expose a scam long before the tone or spelling does.

This connects to the Cyber Kill Chain notes: phishing is a classic
**delivery** method, and the SMTP notes explain why it works at all, since
the protocol never verifies who the sender really is.