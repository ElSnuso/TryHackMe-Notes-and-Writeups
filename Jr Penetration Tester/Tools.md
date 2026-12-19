# Tools

Short descriptions of the tools I use in these notes.

## Nmap
Network scanner. Finds open ports on a host and identifies the services
and versions behind them. Used at the start of almost every engagement.

Flags I use:
- `-p-` scan all 65535 ports
- `-sV` detect service versions, needs the full TCP handshake, so it can't be stealth.
- `-sC` runs Nmap's default scripts, pulling extra details (banners, auth methods, etc.)
- `-oN ("file.name")` saves the output to a file, good habit for reporting later
- `-sL` list targets that would be scanned, without scanning them
- `-n` skip reverse-DNS resolution
- `-iL <file>` read targets from a file
- `-sn` ping scan only, no port scan
- `-PR` ARP ping (same-subnet host discovery)
- `-PE` ICMP echo ping (classic ping-based discovery)
- `-PP` ICMP timestamp ping (fallback when echo is blocked)
- `-PM` ICMP address mask ping (older, often unanswered now, but worth trying)
- `-PS<ports>` TCP SYN ping (any reply = host up)
- `-PA<ports>` TCP ACK ping (needs privileged mode)
- `-PU<ports>` UDP ping (relies on ICMP port-unreachable from closed ports)
- `-sT` TCP connect scan (full handshake, works without privileges)
- `-F` fast mode, scan only top 100 ports instead of 1000
- `-r` scan ports in consecutive order instead of randomized
- `-sS` TCP SYN scan (half-open, default for privileged users, quieter 
  than `-sT`)
  - `-p<ports>` specify ports (list, range, or `-` for all 65535)
- `-T<0-5>` timing template (0=paranoid/slowest, 5=insane/fastest, default 3)
- `--min-rate` / `--max-rate <n>` control packets per second
- `--min-parallelism` / `--max-parallelism <n>` control concurrent probes
- `-sN` Null scan (no flags, works against stateless firewalls)
- `-sF` FIN scan (FIN flag only)
- `-sX` Xmas scan (FIN+PSH+URG, same logic as Null/FIN)
- `-sM` Maimon scan (FIN+ACK, only works on some BSD-derived systems)
- `-sA` ACK scan (ACK only, maps firewall rules, not open ports)
- `-sW` Window scan (like ACK but reads TCP Window field in RST replies)
- `--scanflags <FLAGS>` Custom scan, set any TCP flag combo (e.g. RSTSYNFIN)
- `-S <IP>` Spoof the source IP (only useful if you can capture the replies)
- `-e <iface>` Choose the network interface
- `-Pn` Skip host discovery, treat the host as up
- `--spoof-mac <MAC>` Spoof the source MAC (same local network only)
- `-D <IP,IP,ME>` Decoy scan, hide your IP among fake ones (`RND` = random IP, `ME` = your real IP)
- `-sI <ZOMBIE_IP>` Idle (zombie) scan, scan through an idle host so your IP never reaches the target
- `--reason` Show why Nmap decided a host is up or a port is in a given state
- `-v` / `-vv` More verbose output (`-vv` shows each discovered port and scan phases)
- `-d` / `-dd` Debugging output, much more detail than `-vv`
- `--version-intensity <0-9>` How hard `-sV` tries to identify the version (0 lightest, 9 most complete)
- `--version-light` Same as intensity 2
- `--version-all` Same as intensity 9
- `-O` OS detection (needs root; result is a guess, can be "No exact OS matches")
- `--traceroute` Show the routers between you and the target (starts with a high TTL and decrements, opposite of normal traceroute)
- `--script "<NAME>"` Run a specific NSE script or a pattern (e.g. `"ftp*"`), or a whole category (e.g. `--script=vuln`)
- `-oG <FILE>` Save in grepable format (one line per host, easy to `grep`)
- `-oX <FILE>` Save in XML format (for processing in other programs)
- `-oA <NAME>` Save in all three formats at once (normal, grepable, XML)
- `-oS <FILE>` Script kiddie format (just for fun, not useful)
- `-A` Aggressive shortcut, same as `-sV -O -sC --traceroute` (loud, not for stealth)



## Gobuster
Brute-force tool for web paths. Takes a wordlist, requests each word as a URL
and reports the ones that exist. Used to find hidden pages and directories.

Flags I use:
- `dir` directory mode
- `-w` wordlist
- `-x <ext>` Also try each wordlist name with this file extension (e.g. `-x env` finds `config.env`)
- `-u <URL>` target URL (required)
- `dns` / `vhost` modes: subdomain and virtual host enumeration
- `-t <n>` number of threads (default 10, more is faster)
- `-o <file>` save results to a file
- `--delay <time>` wait between requests (for rate-limited servers)
- `-r` follow redirects
- `-k` skip TLS certificate verification
- `-s <codes>` only show certain status codes (e.g. `-s 200,301`)
- `-d <domain>` target domain (dns mode)
- `-i` show IPs the subdomains resolve to (dns mode)
- `-r <server>` use a custom DNS resolver (dns mode)
- `--wildcard` keep going even when wildcard DNS is detected (dns mode)
- `--domain <domain>` target domain (vhost mode)
- `--append-domain` add the domain after each wordlist word (vhost mode)
- `--exclude-length <range>` hide responses of a given size, to cut false positives (vhost mode)
- `-x <ext1,ext2>` append extensions to each wordlist entry (e.g. `-x bak,txt`)

## curl
Command-line HTTP client. Sends a request to a URL and shows the raw response,
without a browser hiding the details. Used to check headers, test endpoints
and send custom requests.

Flags I use:
- `-I` headers only
- `-s` silent mode, hides the progress output
- `-b "NAME=value"` send a cookie, so the request is made as a logged-in user
- `-v` verbose output, shows the request and response headers
- `-I` headers only (HEAD request), useful for fingerprinting
- `-c <file>` save cookies to a file
- `-b <file>` send cookies from a file
- `-X <METHOD>` set the HTTP method (GET, POST, etc.)
- `-H "<header>"` add a custom header
- `-d '<data>'` send request body data (e.g. JSON with `-H "Content-Type: application/json"`)
- `--path-as-is` send the URL exactly as typed, without normalizing sequences like ../ or %2e (needed for path traversal payloads)
- `--data '<data>'` as POST body (also sends the request as POST automatically)
- `-sI` quiet + HEAD request combined: headers only, no progress bar, no body
- `python3 -m json.tool` : pipe JSON output into it to pretty-print (e.g. `curl -s <url> | python3 -m json.tool`)
- `-X OPTIONS` : ask the server which HTTP methods it supports (WebDAV check, grep for `Allow:` / `DAV:`)
- `-w "%{http_code}"` with `-o /dev/null` : print only the status code
- `--ntlm` — use NTLM authentication (challenge-response handshake, doesn't send the password in plaintext)
- `-T <file>` — upload a file via PUT to the target URL
- `-G` — force GET with `--data-urlencode` (instead of POST)
- `--data-urlencode 'key=value'` — add a parameter to the URL, auto-encoded


## grep
Searches text for lines that match a pattern. I pipe the output of other
commands into it to keep only the lines I care about.

Example:
- `curl -s <URL> | grep "fw-semibold"` shows only the lines that contain the profile data

## Netcat (nc)
Simple tool for reading and writing data over network connections. Used here
as a listener to catch an incoming reverse shell.

Flags I use:
- `-l` listen mode (wait for a connection instead of making one)
- `-v` verbose, prints connection info
- `-n` skip DNS resolution (use IPs only, faster)
- `-p` port to listen on

Note: the listener and the command that triggers the shell must run in two
separate terminals. The listener blocks the terminal it's running in while it waits.


## searchsploit
Command-line tool to search Exploit-DB's offline database of public exploits
and vulnerability disclosures. Faster than Googling when you already roughly
know what you're looking for, and works without internet access since the
database is stored locally.

Usage:

`searchsploit <keyword>`

## Metasploit (msfconsole)
Framework for finding, configuring and running exploits, without writing the
exploit code yourself. Has a console (`msfconsole`) with modules for specific
vulnerabilities, plus payloads to choose what happens after exploitation.

Commands I use:
- `search <keyword>` find modules matching a service/vulnerability
- `use <#>` or `use <module path>` select a module
- `show options` see what needs to be configured
- `show payloads` list payloads compatible with the selected exploit
- `set <OPTION> <value>` configure a required option
- `exploit` (or `run`) launch the configured module

## find
Searches the filesystem for files/directories matching criteria (name, type,
permissions, etc). Useful for hunting down config files, credentials, or
anything with a telling name.

Usage:
`find <path> -name <pattern>`

Flags I use:
- `-name` match by filename (supports wildcards, e.g. `password*`)
- `/` as the path searches the whole filesystem

## Redirecting errors (2>/dev/null)
Not a tool, but a shell trick worth remembering. `2>` redirects stderr
(error output) separately from normal output (stdout). Sending it to
`/dev/null` throws errors away instead of printing them, which is handy
with commands like `find /` that generate a lot of "permission denied" noise.

Example:
`find / -name password* 2>/dev/null`

## ssh
Secure Shell, used to log into a remote machine over an encrypted connection.

Usage:
`ssh <user>@<host>`

Flags I use:
- `-p` port
- `-i` specific private key
- `-J` jump host
- `-L` local port forwarding
- `-D` SOCKS proxy

## sftp
SSH-based file transfer, FTP-like interface over an encrypted SSH connection.

Usage:
`sftp user@host`

## scp
Secure copy over SSH. Being phased out in favor of sftp, but still common.

Usage:
`scp file user@host:/path/` or `scp user@host:/path/file ./`

## ssh-keygen
Generates an SSH key pair (private + public key).

Usage:
`ssh-keygen -t ed25519 -C "comment"`

## rsync
Syncs files/directories, only transferring changed parts. Often paired
with SSH for secure, efficient large transfers.

Usage:
`rsync -avz -e ssh /local/ user@host:/remote/`

## whois
Command-line client for querying domain registration info (registrar,
dates, name servers, status) from WHOIS servers.

Usage:
`whois <domain>`

## jq
Command-line JSON processor. Formats and filters JSON output so it's
readable, instead of one unbroken line.

Usage:
`<command> | jq .`

## dig
Modern DNS lookup tool. Queries a specified (or default) DNS server for
records of a given type, shows TTL by default, cleaner output than nslookup.

Usage:
`dig [@server] <domain> [type]`

## nslookup
Older DNS lookup tool. Still common in older docs and on Windows.

Usage:
`nslookup -type=<type> <domain> [server]`

## DNSDumpster
Free web tool (dnsdumpster.com) that aggregates public DNS data (search
engine caches, zone transfer databases, certificate records) to find
subdomains without brute-forcing or touching the target. Also graphs
relationships between subdomains, IPs, and mail servers.

## crt.sh
Free web search over Certificate Transparency logs. Every SSL/TLS cert
issued gets logged publicly, and each one lists the domains it covers.
Searching `%.domain.com` (the `%` is a wildcard) reveals subdomains, often
far more than DNSDumpster alone. Fully passive, real-time.

## Shodan
Search engine for internet-connected devices (servers, IoT, cameras,
routers, ICS, etc). Indexes banners and open ports/services collected from
continuous internet-wide scanning. Free basic searches, account needed for
some result panels.

Useful filters:
- `hostname:<domain>`
- `org:"<name>"`
- `port:<n> country:<code>`
- `http.component:"<tech>"`


## ping
Sends ICMP Echo Request packets to test if a host is reachable, and gets
round-trip time back. First, lightweight check before deeper scanning.

Usage:
`ping -c <count> <host>` (Linux/macOS), `ping -n <count> <host>` (Windows)

Flags I use:
- `-c` / `-n` number of packets to send
- `-4` / `-6` force IPv4/IPv6
`-s` sets the size of the data carried by the ICMP echo request


## traceroute
Maps the hop-by-hop path to a target by exploiting the IP TTL field, each
router along the way reveals itself when it drops a packet whose TTL hit 0.

Usage:
`traceroute <host>` (`tracert` on Windows)

Flags I use:
- `-T` use TCP instead of UDP (bypasses some UDP filters)
- `-I` use ICMP instead

## mtr
"My Traceroute." Combines traceroute with continuous ping-like stats per
hop (loss, latency), live instead of a one-time snapshot.

Usage:
`mtr <host>`


## telnet
Old remote-administration protocol/client (port 23), sends everything in
cleartext. Mostly obsolete for actual use (SSH replaced it), but the client
is still useful for manually connecting to any TCP port and reading the
server's response (banner grabbing).

Usage:
`telnet <host> <port>`


# netcat (nc)
Flexible networking tool, works as a TCP/UDP client or server. Used for
banner grabbing (like telnet, but more flexible), port probing, simple
file transfers, and basic client-server communication.

Usage:
`nc <host> <port>` (client), `nc -lp <port>` (listen as server)

Flags I use:
- `-l` listen mode
- `-p` port (must precede the number directly)
- `-n` skip DNS resolution
- `-v` / `-vv` verbose output
- `-k` keep listening after disconnect
- `-6` listen on IPv6


## ftp
Command-line FTP client. Logs into an FTP server and handles the
dual-connection architecture (control + data channel) that a plain tool
like telnet can't manage for actual file transfers.

Usage:
`ftp <host>`

Commands I use:
- `USER` / `PASS` login
- `ls` list files
- `get <file>` download a file
- `ascii` / `binary` switch transfer mode
- `quit` / `bye` exit


## tcpdump
CLI packet capture tool. Reads raw network traffic, can filter by port/
host and show packet contents in ASCII.

Usage:
`sudo tcpdump port <port> -A`

Flags I use:
- `-A` show packet contents in ASCII (readable cleartext)
- `-w <file>` write capture to a file
- `-r <file>` read a saved capture

Useful tcpdump filters:

sudo tcpdump port 110 -A # specific port
sudo tcpdump host <IP> -A # specific host
sudo tcpdump port 80 -A # HTTP (POST data can leak creds)
sudo tcpdump port 21 -A # FTP
sudo tcpdump -w capture.pcap # save to file
tcpdump -r capture.pcap -A # read a saved capture


## Hydra
Fast password-attack tool for network services (FTP, SSH, POP3, IMAP,
SMTP, HTTP, and more). Tries usernames/passwords from a list against a
live service.

Usage:
`hydra -l <user> -P <wordlist> <target> <service>`

Flags I use:
- `-l` / `-L` single username / username list
- `-p` / `-P` single password / password wordlist
- `-s` non-default port
- `-V` / `-vV` verbose
- `-t` thread count
- `-f` stop after first valid password found
- `-w` wait time between connections

## Masscan
Very fast port/host scanner, similar idea to Nmap's discovery probes but
built for scanning huge ranges quickly via an aggressive packet rate.

Usage:
`masscan <targets> -p<port(s)>`


## Basic Linux navigation
- `pwd` print current directory
- `ls` list directory contents (`-l` detailed, `-a` show hidden files)
- `cd <dir>` change directory
- `cat <file>` print a file's contents
- `less <file>` scroll through a file (q to quit)
- `whoami` current user
- `hostname` machine's network name
- `uptime -p` how long the system has been running, human-readable
- `lsb_release -a` Linux distro/version info
- `free -h` memory usage (human-readable)
- `df -h` disk usage (human-readable)
- `systemctl status [service]` service status (system-wide, or one specific service)
- `|` (pipe) sends one command's output into another as input


## Browser DevTools

Built-in developer tools in the browser (open with F12, or right-click and Inspect). I use them to look at a page in detail without any extra software.

Parts I use:
- Inspector: live view of the page's HTML/CSS, where I can edit elements and styles (changes are local only, a refresh resets them).
- Debugger (called Sources in Chrome): shows all JS files the page loads. Pretty Print (`{ }` icon) un-minifies a file so it's readable. Click a line number to set a breakpoint, which pauses the script there when the page runs. 
- Network: lists every request the page makes (files, AJAX calls). Click a request to see its URL, headers, cookies and response. The trash can icon clears the list. 
- Storage (Application in Chrome): shows what the site saves in my browser: Local Storage, Session Storage, Cookies, Cache Storage. For cookies I check the `HttpOnly`, `Secure` and `SameSite` flags.


Things I do with it:
- Right-click an element, Inspect, then click a CSS value (like `display: block`) to change it, for example to `none` to hide a blocker.
- `view-source:<URL>` in the address bar shows the raw page source.

## Google dorks

Advanced Google search operators for finding content indexed from a target.

Operators I use:
- `site:<domain>` limit results to one domain
- `inurl:<word>` word in the URL
- `filetype:<ext>` specific file type
- `intitle:<word>` word in the page title
- `intext:<word>` word in the page body
- `cache:<domain>` Google's cached version of a page

## Wappalyzer

Browser extension (and online tool) that identifies the technologies a website uses: frameworks, CMS, CDN, analytics, and often version numbers. Handy for finding known vulnerabilities for a specific version.

## Wayback Machine

Internet archive (web.archive.org) with snapshots of sites over time. I use it to find old or removed pages, login forms and endpoints.

## Next.js fingerprints

Signals that an app runs Next.js (App Router):
- X-Powered-By: Next.js header
- window.__next_f in a script tag (App Router only)
- static files under /_next/static/chunks/
- x-middleware-next / x-middleware-rewrite headers
- a protected route redirecting with 307 to /login
- Express fingerprint: `X-Powered-By: Express` header, no `Server` header, JSON responses


## Django fingerprints

Signals that an app runs Django:
- Server: WSGIServer/0.2 CPython/X.X.X header
- csrftoken cookie
- X-Frame-Options: DENY, X-Content-Type-Options: nosniff, Referrer-Policy: same-origin together (SecurityMiddleware)
- hidden csrfmiddlewaretoken field in POST forms
- /admin/ panel reachable by default

### Nikto
Web server scanner, checks known misconfigs, outdated software, missing headers. Loud, not for stealth.
Flags I use:
- `-h <target>` : target host/URL
- `-nointeractive` : suppress prompts, run unattended
- `-Tuning <codes>` : restrict which check categories run (codes are concatenated, not comma-separated), e.g. `-Tuning 123` for a quick common-findings scan

## Python HTTP server

Built-in one-command file server (`python3 -m http.server <port>`), often left running by accident. No auth, no access control, serves the whole directory including dotfiles. I check for directory listings, `.env` files and stray archives.


### Nginx
Reverse proxy / load balancer / static file server, common in front of app servers.
- `server_tokens off;` : config directive to stop leaking version in headers and error pages
- `autoindex on;` : config directive that turns on directory listing for a location
- `/nginx_status` (stub_status module) : live connection metrics, should be localhost-only
- Config lives in `/etc/nginx/sites-available/` on Ubuntu


### PowerShell one-liner reverse shell
Not a separate tool, just a command pattern — uses TCPClient plus a read/write loop over the byte stream to get an interactive PowerShell session through a reverse connection. Flags: `-NoP` (skip profile), `-NonI` (non-interactive), `-W Hidden` (hide window), `-Exec Bypass` (override script execution policy).


## Burp Suite

Proxy-based tool for testing web apps. It sits between the browser and the site, so I can see, change and resend the requests.

**Flags I use** 
- Proxy → intercept: catch a request before it reaches the server
- `Ctrl + R` / right-click → *Send to Repeater*: send a captured request to Repeater
- Repeater → Send: send the (edited) request again and read the response
- Repeater history arrows: go back and forward through my edits


### Burp Collaborator (inside Burp Suite)

A Burp feature that gives me a unique domain and logs every DNS or HTTP request made to it. I use it to catch callbacks for out-of-band attacks, for example out-of-band SQL injection where the database sends data to my domain.

How I use it: copy the Collaborator domain into the payload, send the request, then check the Collaborator tab for incoming DNS/HTTP hits.

### Interactsh

A free tool from ProjectDiscovery that does the same job as Burp Collaborator: it gives me a unique domain and shows any DNS/HTTP requests made to it. It can also be self-hosted. I use it as an alternative when I want to catch out-of-band callbacks without Burp.