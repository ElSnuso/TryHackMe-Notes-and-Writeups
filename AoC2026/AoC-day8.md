# Day 8: Directory Brute-Forcing (Finding the hidden door)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp

## What today covered

The GET Bandits always go after websites, and their next target looks like
the Wareville Gazette, the town newspaper. Before they get there, McSkidy
wants to check the site herself. Today is about the trick they use to find
pages nobody was supposed to find.

### Hidden doesn't mean gone

A website is like a filing cabinet: the homepage is one file, and pages
like About or Contact are other folders on the same server. Developers
don't link everything for visitors. Think of a school where every room has
a sign, except a staff supply closet. The door still opens if I try the
handle. A website can have the same kind of closet: an admin login, a
folder with backups, a settings file somebody forgot to delete. Nothing on
the homepage links to them, but the address works if I type it in.

### Directory brute-forcing

Guessing addresses by hand (`/admin`, `/backup`...) takes forever. The
bandits' trick is a tool that tries thousands of common names in seconds
and reports which ones exist. It's like handing a friend a list of common
closet names and having them try every door in the hallway.

There are two kinds of guessing:

- **Dictionary attack**: try the most likely names first, from a wordlist.
  Fast, and works often enough. This is what Gobuster does.
- **Pure brute-force**: try every possible combination in order, like
  0000 to 9999 on a bike lock. Slow, but guaranteed to get there
  eventually. Only worth it when the dictionary comes up empty.

### Step 1: Look at the site normally

The Gazette homepage looks harmless: news articles and a search bar, no
link to a login or admin panel.

![Gazette homepage](images/day-8-01-gazette-homepage.png)

### Step 2: Find hidden folders with Gobuster

**Why:** every site needs a way for staff to publish articles, so a hidden
admin door must exist somewhere.

**Tool:** [Gobuster](../Jr%20Penetration%20Tester/Tools.md#gobuster), it needs a target and a wordlist (a text file with one
name guess per line).

`gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt`

- `dir` searches for hidden folders and files
- `-u` is the website to check
- `-w` is the wordlist to try

**Result:**

```
/.hta                 (Status: 403)
/.htpasswd            (Status: 403)
/.htaccess            (Status: 403)
/admin                (Status: 301) [--> http://<TARGET_IP>/admin/]
/index.html           (Status: 200)
/server-status        (Status: 403)
```

Status codes to know today:

- **200**: found and open, a real page I can visit
- **301**: found, but redirects somewhere, still worth a look
- **403**: found but locked, interesting but I can't get in

The one that stands out is `/admin` with a 301. Visiting it gave me the
login page of the Gazette's admin panel, the page nobody was supposed to
find.

![admin login page](images/day-8-02-admin-login.png)

### Step 3: Find the key, exposed files

Finding the door is only half of it, I still need a password. This time I
look for files, because developers sometimes leave settings files in the
open by mistake.

`gobuster dir -u http://<TARGET_IP> -w /usr/share/wordlists/dirb/common.txt -x env`

`-x env` makes Gobuster also try every name with `.env` on the end. These
files store things like database logins and admin passwords so the site's
code can read them. They're never meant to be opened by a visitor, but if
one sits in a public folder, nothing stops anyone from opening it.

**Result:** one new line that the first scan couldn't find, because it's a
file and not a folder:

```
/config.env           (Status: 200) [Size: 76]
```

Opening `http://<TARGET_IP>/config.env` in the browser showed the raw
contents in plain text, no login needed. It had lines like
`CMS_USERNAME=` and `CMS_PASSWORD=`:

![leaked config file](images/day-8-03-config-env.png)

### Step 4: Getting in

Back on the admin login page, I used the username `admin` and the
password from the file (`<REDACTED>`). It worked, and I landed on the
Gazette's admin dashboard, the door the bandits were counting on nobody
finding.

![admin dashboard](images/day-8-04-admin-dashboard.png)

### What I'd fix

- Never rely on a page being "hidden" as protection. If it exists, someone
  will find it.
- Put a proper login in front of anything sensitive like an admin panel,
  so finding the page isn't the same as getting in.
- Remove leftover config and backup files, don't leave them in a public
  folder.
- Watch for this kind of scanning. A directory brute-force makes a clear
  pattern of rapid requests that a defender can spot in the logs.

### Takeaway

The whole attack chain was: hidden page, exposed config file, leaked
password, admin access. Nothing fancy, just two Gobuster runs and a
mistake nobody cleaned up. This ties back to the web basics from Day 7:
it's all normal HTTP requests, just a lot of them, and the status codes
tell me what exists.