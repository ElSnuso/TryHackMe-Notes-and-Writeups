# Day 9: IDOR (the coat check that doesn't look up)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v

## What today covered

McSkidy suspects the GET Bandits hit the Gazette's subscriber portal, so she logs in with her own account to test it before they can do more damage.

### What an IDOR is

IDOR = Insecure Direct Object Reference. Sites often store your data in numbered slots and put that number straight into the URL so the page knows what to fetch, like a coat check ticket. It becomes a problem when the site hands back whatever number you ask for without checking it's actually yours. The number sits right there in the address bar, free to edit.

### Finding it

Logged into the portal as `mcskidy` and landed on her account page. The URL looked like:

```
http://<TARGET_IP>/account.php?user_id=54
```

Everything before `?` is the page, everything after is a parameter (name=value) telling that page what to show. `user_id=54` is McSkidy's slot number, and the page shows her account because of that number, not because she's logged in as herself.

**Action:** changed `54` to a different number in the address bar and hit enter.

**Result:** another subscriber's account loaded: their name, address, private notes. That's the whole attack, no tools, nothing that would look unusual in a log, just asking for a different number.

### How far it goes

Accounts are created in order, so low numbers are the oldest accounts. Working down to `user_id=1` landed on the Gazette's head of security, whose notes had the flag plus notes about what's been happening in Wareville.

Trying every number by hand doesn't scale, but a short script looping from 1 upward and saving each response (enumeration) could empty a database of 50,000 subscribers in a couple of minutes. That's how real breaches of huge customer databases have happened.

### Why it worked

Two separate checks matter here:

- **Authentication**: who are you? (answered by logging in)
- **Authorization**: are you allowed to have *this specific thing*? (the site has to check this itself, every time)

The portal only did the first check. Once logged in as somebody, it trusted the URL's number completely and never asked whether that account belonged to the logged-in user.

### Why "fixes" that aren't

- **Base64-encoding the ID** (`user_id=NTQ=` instead of `54`): just a disguise. Base64 isn't encryption, it decodes instantly with `base64 -d` or a tool like CyberChef. Costs an attacker about ten seconds.
- **Random long IDs instead of 1, 2, 3...**: genuinely harder to guess, worth doing, but still not a real fix. If an attacker gets a valid ID some other way (a shared link, a forwarded email), the site hands it over just as happily.

The only real fix: the server checks, every single time, that the account requested actually belongs to the logged-in user, before returning anything. That check has to live server-side, since anything the browser is trusted to enforce can be bypassed.

### What I'd fix

- Add a server-side ownership check on every request that returns user-specific data: confirm `user_id` in the request matches the logged-in session, not just that *a* valid session exists.
- Don't rely on obscuring IDs (Base64, long random strings) as the only protection; it reduces guessability but doesn't stop someone who obtains a valid ID another way.