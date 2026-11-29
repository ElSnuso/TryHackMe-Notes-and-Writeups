## Stage 3: Delivery


### Examples

- **Phishing**: malicious attachments or links. File naming tricks matter,
  `invoice.pdf.exe` reads very differently from `program.exe` to someone
  not paying close attention
- **Spear phishing**: targeted version, spoofing a known/trusted sender
  (like spoofing the recipient's own manager)
- **Malicious web links**: exploit kits hosted on public sites, often with
  domain spoofing or URL shorteners to look less suspicious
- **File-sharing platforms**: relies on people trusting the platform itself
  (Dropbox, Google Drive, etc.)
- **Malvertising**: ads on legit sites that redirect to a malicious page
- **Smishing**: same idea as phishing, just over SMS
- **Social engineering**: just convincing someone to run it, no technical
  trick needed
- **Physical delivery**: USB drives left somewhere accessible, or a mailed
  disc with a convincing cover story (e.g. "product catalogue")



### Defenses
- User training: safe browsing, recognizing phishing/social engineering
- Email and web filtering (standard in most orgs)
- Web application firewalls (WAFs) to block malicious files served over the web
- Network monitoring and patch management to limit what delivered payloads
  can actually do once they land
