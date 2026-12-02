# Day 2: Password Security (MFA, Password Managers)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/passwordsecurity-aoc2026-vo0cxhha12

## What today covered

Password basics: what makes a password good, why MFA matters, what a
password manager actually does. Mostly conceptual/theory, the practical
part was a social-engineering-style password guessing exercise using info
pulled from a character's social media posts.

## Password guessing exercise

Given a fictional person's social media posts (pet name, birthday, favorite
things, etc.), had to guess their password using info from the posts. This
demonstrates exactly the "password guessing" attack type: real people
often build passwords from personal details that are publicly visible on
social media, making this an easy win for an attacker with zero technical
skill needed.

## MFA demo

Saw a basic demonstration of how MFA works in practice, logging in requires
the password plus a second factor (like a one-time code), so even a
correctly guessed password alone isn't enough to get in.

## Password manager demo

Saw how a password manager generates and stores strong, unique passwords
per site, removing the need to reuse or remember weak ones.

## Takeaway

Nothing technically new here, but a good practical illustration of
something already covered on the theory side in the Protocols and Servers 2
room (password attacks, MFA, passwordless/strong auth as mitigations).
This day basically showed the human side of that: how easily a weak,
personal-info-based password can be guessed, and why MFA + a password
manager are the simplest real-world defenses against it.