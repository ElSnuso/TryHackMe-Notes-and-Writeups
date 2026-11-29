## Stage 6: Command & Control (C2)

With persistence in place, the attacker needs a reliable, hard-to-spot way to
talk to the compromised system remotely. That's C2: a covert communication
channel back to the attacker's own infrastructure.

### Examples

- Using common protocols (HTTP, HTTPS, DNS, SMTP) so traffic blends in with
  normal stuff, instead of something obviously weird
- Encrypted channels (HTTPS) specifically to dodge network monitoring
- DNS tunneling: hiding data inside DNS requests to slip past firewalls
- Using legit platforms for commands or exfiltration, like social media DMs
  or cloud storage (Dropbox, Google Docs), piggybacking on services that are
  already trusted
- Resilience tricks so the C2 can't just get taken down by blocking one
  domain/IP:
  - **DGA (Domain Generation Algorithms)**: generate huge lists of possible
    domains (tens of thousands), only register a tiny fraction, malware
    tries them until it finds a live one
  - **Fast Flux**: one domain tied to hundreds/thousands of IPs, rotating
    every few minutes, often through compromised IoT devices as proxies. One
    IP gets blocked, it just moves to the next

### Defenses
- Network monitoring (firewalls, IDS, IPS): watch for weird traffic patterns
  and known-bad IPs
- DNS monitoring: unusually long queries or high volume to sketchy domains
  is a red flag, since DNS tunneling abuses exactly this
- Web traffic monitoring and content filtering, relevant since web shells
  talk over HTTP/HTTPS too
- Inspecting encrypted traffic (decrypt and check) since HTTPS alone can hide
  C2 just as easily as it hides normal browsing
- Honeypots: bait systems to catch and study C2 attempts