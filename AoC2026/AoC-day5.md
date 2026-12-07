# Day 5: OSINT (How the Phishing Email Got So Personal)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy

Today was about OSINT, basically how an attacker can build a detailed
profile on someone using nothing but public info. No hacking, no
passwords, nothing illegal. Ties right back into the phishing day, explains
why that email felt so personal to everyone in town.

## The chain

Started with the town newspaper's "Our Team" page, names, job titles, work
emails, all public and totally normal for a newspaper to publish. But it
instantly gives you the email format for the whole staff.

Then checked `robots.txt`, that file sites use to tell search engines
"please don't index this page." It's public, and not indexing something
isn't the same as hiding it. Found a `Disallow:` line pointing to a page
nobody linked anywhere, just typed the path in and it loaded fine.

That hidden page had an old PDF report sitting on it. Ran `exiftool` on it:

exiftool report.pdf

Files carry hidden metadata, author, software used, sometimes even GPS
coordinates on photos. The Author field here wasn't a real name, it was a
login username.

Last step: that username showed up again, right back on the same hidden
page, tied to a real name and a personal bio. People reuse the same
username everywhere, so one leak like this becomes a thread you can follow
across sites (tools like Sherlock automate exactly this).

## Why it matters

None of these four things (staff page, robots.txt, a PDF, a reused
username) were individually careless. None of it is something you can
"patch." The only real fix is just being careful about what you publish in
the first place and stripping metadata before uploading files.

## Takeaway

Good reminder that recon isn't only ports and services, public info about
actual people is just as valuable to an attacker, and usually a lot easier
to get