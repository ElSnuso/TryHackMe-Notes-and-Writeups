# Day 4: Linux Basics (Finding "ECTO1")

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg

## What today covered

Basic Linux navigation and investigation commands, wrapped in a story:
McSkidy finds an old forgotten test machine of her own and has to figure
out what it is and what it's running.

## Orienting yourself on a new machine

```
pwd
ls
whoami
hostname
uptime -p
```

- `pwd`: where am I right now in the filesystem
- `ls`: what's in this directory (`-l` for detail, `-a` for hidden files)
- `whoami`: which user am I logged in as
- `hostname`: what's this machine actually called
- `uptime -p`: how long has it been running, in plain English

Found the machine had been running untouched for **397 days**, and the
hostname (`ECTO1-WEB`) turned out to be something the character herself
had built and forgotten about.

## Reading a file

```
cat notes.txt
```

`cat` just dumps a file's full contents to the terminal, good for short
files. For longer ones, `less` lets you scroll instead.

The notes file told the backstory: an old personal project, an AI-ish
chatbot thing called "ECTO1", including a line about "leaving everything
running before the holidays."

## Basic system health check

```
lsb_release -a
free -h
df -h
```

- `lsb_release -a`: shows exactly which Linux distro/version is installed
- `free -h`: RAM usage, `-h` makes it human-readable (MB/GB instead of raw bytes)
- `df -h`: disk usage, same `-h` idea

Found disk space nearly full (88% used), a sign of a forgotten machine
with logs that were never rotated.

## Checking running services

```
systemctl status
systemctl status apache2
```

Running with no arguments shows the whole system's service status
(degraded, failed units, etc). Pointing it at a specific service
(`apache2`) shows just that one: whether it's active, since when, PID,
memory/CPU use. If it drops into a scrollable view instead of returning to
the prompt, `q` exits it.

Found Apache had been running the whole time, serving something nobody
remembered was there.

## Finding what the web server was actually doing

```
cd /var/www/
ls
cd ecto1
ls
```

`cd` moves between directories. Apache's default content folder is
`/var/www/`, a natural place to look for whatever a web server is serving.
Found a non-standard folder (`ecto1`) alongside the default `html` one,
containing a script rather than a normal webpage.

## Reading a script

```
cat call-ecto1.sh | less
```

The `|` (pipe) sends the output of one command into another, here, piping
`cat`'s output into `less` so it's scrollable instead of dumping
everything at once.

Turned out to be a bash script (`.sh`), a dual CLI/CGI tool that just does
keyword pattern-matching, not real AI, and  has secrets
hardcoded in it.

## Takeaway

Nothing technical here was new to me exactly, but a good reminder of the
basic "first five minutes on an unfamiliar machine" checklist: where am I,
who am I, what's this machine, how long's it been up, what's running, and
what's actually in the web root. Good habit to run through early on any
box during a pentest, not just in a story context.