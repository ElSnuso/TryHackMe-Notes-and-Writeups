## Stage 1: Reconnaissance

Gathering info about the target to find entry points. Term's from the
military, makes sense in cyber too.

Two types:

**Passive** - no direct interaction with the target, so it's quiet, nothing
to detect on their end. Examples: WHOIS (domain owner, registration dates,
contact info, unless hidden behind a privacy add-on), DNS lookups (reveals
DNS servers, public IPs), crawling/scraping a website, social media recon,
and Google dorking (using search engines to dig up stuff that was never meant
to be public).

**Active** - requires some interaction, so it's noisier and detectable.
Examples: port scanning (find live hosts and running services, exactly what
I did with Nmap in both guided pentests), vulnerability scanning, social
engineering against staff, and even physical recon (literally showing up to
check entry points and how security behaves).

### Defenses
- Minimize what's publicly exposed: trim info on websites/social media, use
  WHOIS privacy services so domain registration doesn't leak names/addresses
- Monitor network traffic and logs actively, since port scans and probing
  leave traces if someone's actually watching for them