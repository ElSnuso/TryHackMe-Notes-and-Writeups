# Cyber Kill Chain

Room: https://tryhackme.com/room/cyberkillchain

Theory room by Lockheed Martin (2011), inspired by military kill chains.
Breaks an attack into 7 stages, the idea being: if defenders understand each
stage, they can break the chain at any point and stop the attack before it
succeeds.

## The 7 stages

1. **Reconnaissance** - gathering info about the target (basically what I did
   in Recon for Guided Pentest: Web and Infrastructure)
2. **Weaponization** - building or modifying a payload to exploit a specific
   vulnerability found in recon
3. **Delivery** - getting that payload to the target (email, upload, etc.)
4. **Exploitation** - the payload actually triggers the vulnerability
5. **Installation** - attacker installs a backdoor/malware to keep access
   (persistence)
6. **Command & Control (C2)** - attacker remotely controls the compromised
   system through that backdoor
7. **Actions on Objectives** - the actual goal: data exfiltration, pivoting
   to other systems, whatever the attacker was after

## Why it matters

Breaking the chain at any single stage stops the whole attack. Defenders
don't need to catch everything, catching the attacker at recon or delivery
is just as effective as catching them at C2. This is basically the
theoretical backbone behind defense-in-depth.
