## Stage 7: Actions on Objectives

The final stage, the attacker actually does whatever they were after this
whole time. Everything before this was just getting into position.

### Examples

Depends entirely on the attacker's motive:
- **Destruction**: deleting/corrupting data just to cause damage
- **Ransomware**: quick financial gain, encrypt everything and demand payment
- **Financial fraud**: quieter route, unauthorized wire transfers and similar
- **Data exfiltration**: stealing sensitive files, common in espionage-style
  attacks (industrial, political)
- **Lateral movement**: quietly compromising other systems on the network to
  expand access
- **ICS manipulation**: targeting industrial control systems specifically

Sometimes this stage happens right away, sometimes the attacker sits quietly
for a long time first and waits for the "right" moment.

### Defenses
- DLP (Data Loss Prevention) to catch and block unauthorized data leaving
  the network
- Solid backup/recovery plan, mainly to survive ransomware or destructive
  attacks without having to pay or lose everything
- Network segmentation, so a compromised system in one area can't freely
  reach everything else, limits lateral movement
- Least privilege / access controls, limit who can even reach sensitive
  systems in the first place
- User activity monitoring, catching weird behavior (e.g. DNS traffic at
  3am that doesn't match normal usage)
- EDR to catch endpoints doing suspicious things: encrypting files,
  touching sensitive data, opening unexpected connections