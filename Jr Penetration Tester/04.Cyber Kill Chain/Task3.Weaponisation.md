## Stage 2: Weaponization

Taking what recon found and actually building the attack tool: a payload
tailored to a specific weakness. Could be a ready-made exploit, a modified
one, or something built from scratch. Attackers use obfuscation/encryption
to dodge detection, and often hide the payload inside something that looks
harmless, like a Word doc or PDF.

### Examples

Exploit kits are a big one, automated platforms bundling exploits for
various vulnerabilities, making it easy to package a payload into an
executable or document. Office macros are the classic delivery mechanism:
if macros are enabled, opening the document runs whatever instructions are
saved in it.

End goal of this stage is just having the weaponized file ready, how it
actually reaches the target (phishing email, hosted web page, USB drive) is
the next stage, delivery.

### Defenses
- User training is the big one: be suspicious of attachments, know how to
  check email source/legitimacy, and treat "here's a password-protected zip,
  use this password" as a massive red flag instead of just curiosity bait
- Reduce attack surface: disable macros by default (or only allow signed/
  trusted ones), remove unnecessary software and browser plugins, enforce via
  group policy
