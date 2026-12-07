Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/llmfundamentals-aoc2026-2plxn2049t

## What today covered

Why the phishing email from Day 3 felt so personalized at scale, and the
mechanics behind the LLM that wrote it. Then, hands-on practice using an
LLM for two real security tasks: analyzing a phishing email and doing
quick security research on an unfamiliar topic.

## Why a human couldn't have written those emails

Hundreds of emails, each perfectly personalized by name, role, manager,
all at once. Writing one convincing phishing email by hand is already
work, doing it at that volume and precision isn't something a person does,
it's what an LLM does.

## How LLMs actually generate text

Same basic idea as phone autocomplete, just at a massive scale. Trained on
billions of sentences, so it's learned which words tend to follow which
other words, what a professional HR email sounds like, how people sign off
company announcements. It's not thinking or understanding anything, it's
predicting.

**Next-token prediction**: a token is roughly a word (short common words
can share a token, longer ones split into pieces). The model reads
everything written so far, picks the single most probable next token,
appends it, re-reads the whole thing, picks the next token, repeats until
done. That's the entire mechanism, one token at a time.

**The transformer**: unlike older left-to-right systems, a transformer
reads the whole input at once and considers every word in relation to
every other word simultaneously. That's why each phishing email stayed
coherent from the opening line to the sign-off, name, role, and manager
all consistent throughout, instead of drifting partway through.

Every modern chatbot (ChatGPT, Claude, Copilot, Gemini) is built on this
same transformer-based LLM architecture.

## Trying it myself (ELF)

Asked ELF: "Write a short out-of-office message for the Christmas period."
Got back fluent, naturally structured text, exactly what next-token
prediction produces: text matching the pattern of thousands of similar
messages it learned from.

**Hallucination**: since the model predicts plausible text rather than
looking up facts, it can confidently produce something that sounds
completely right but isn't, a fake phone number, a policy that was never
written, a made-up statistic. Not a bug to be patched, just an inherent
side effect of how the technology works. Fluent and confident is not the
same as accurate.

## Using an LLM for actual security tasks (AIDE)

### Task 1: phishing email analysis

Prompted: "I will send you an email. Analyse whether it is phishing and
explain why." Then pasted the Day 3 Wareville email.

Got back a clear breakdown of red flags, exactly matching what I'd already
learned to spot manually in Day 3: sender/domain mismatch
(`warevile.thm` vs the real domain), suspicious link, urgency + reward
combo. Nice to see the same five red flags confirmed by an LLM instead of
just my own eyes, this is the kind of thing real security teams use to
triage large volumes of email automatically.

### Task 2: security research, step by step

Simulated needing to secure something unfamiliar (Wareville Harbour) by
asking progressively deeper questions instead of jumping straight to
"how do I secure this":
1. "What is Wareville Harbour?" (basic context)
2. "What services are most critical to protect there?" (narrows scope)
3. "How can attackers exploit each of these services?" (actionable steps)

Multi-stage prompting like this matters because it builds understanding
first, which makes it much easier to catch the LLM confidently stating
something wrong (hallucinating) later on. Jumping straight to the final
question without understanding the topic first is exactly how you'd end
up blindly trusting a hallucinated answer.

### How AIDE gets its knowledge

LLMs are trained on huge amounts of text (including malicious email
examples), can search the web for current info, and can be connected to
internal tools (Google Drive, Gmail, Teams) to pull in an organization's
own documentation when integrated that way.

## Takeaway

This day connects directly back to Day 3 (phishing) and Day 5 (OSINT):
same attack, now explained from the attacker's tooling side instead of the
target's side. Also a genuinely useful practical skill: using an LLM to
triage phishing emails and to ramp up quickly on an unfamiliar security
topic through staged questions rather than one big ask.