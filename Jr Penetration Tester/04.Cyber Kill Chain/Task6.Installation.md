## Stage 5: Installation

Once exploitation works, the attacker needs persistence, a way back in
without doing all the exploitation work again.

### Examples

- Scheduled tasks (Windows) or cron jobs (Linux) that quietly keep running
- Modifying startup scripts or config files
- Installing a new service/daemon, makes persistence more reliable
- Malware, backdoors, rootkits
- Using the system's own legitimate tools against it (LOLBins), since
  built-in binaries are less likely to get flagged
- Deploying a web shell after exploiting a web app, which is exactly what I
  did in Guided Pentest: Web. Running it over HTTPS is smart since it blends
  into normal traffic instead of standing out

### Defenses
- Monitor new processes/services and actually check their parent process
  and context, not just that something new appeared
- EDR (Endpoint Detection and Response): watches for weird process creation,
  file changes in sensitive spots, unexpected network connections
- Regular audits against a known-good baseline, catch new accounts/services
  that shouldn't be there
- Application allowlisting: only approved software can run at all
