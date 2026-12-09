# Day 7: Web Basics (Taking apart the phishing URL)

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/webbasics-aoc2026-hap1rzb4an

## What today covered

Day 6 was about the email that sent everyone in Wareville on holiday.
Today McSkidy goes after the link inside it, `tbfc-holiday-2026.thm/confirm`,
to see how the page works and who might be behind it. The attackers took
the real site down, but a copy was saved in the TBFC office, so we could
open it and look inside.

### The three pieces of a web page

The browser builds every page from three things:

- **HTML** is the structure: text, buttons, images, all wrapped in tags
  like `h1`, `p` and `img`. The whole page goes inside the `html` tag,
  which has a `head` (styles, scripts) and a `body` (what I actually
  see).
- **CSS** is the looks: colors, fonts, sizes, alignment. It uses rules
  instead of tags, for example `h1 { color: red; }`, and can live in a
  `style` tag. Without it every site would look the same.
- **JavaScript** is the interactive part: animations, pop-ups,
  notifications. Modern apps like TryHackMe can't work without it, but
  this simple phishing page doesn't need any.

I tried it myself by saving a small HTML file and opening it in the
browser, then adding some CSS to change the background and heading color.

### What the phishing page was for

This is the first tab of the site, what the victims saw after clicking
the link:

![phishing page](images/day-7-01-phishing-page.png)

Once someone clicked Confirm, whatever they typed was sent to the site's
owners: the tools employees use, the security software installed and
their roles. So the attackers wanted a map of TBFC's setup, probably to
prepare an attack while McSkidy is home alone.

The second tab shows the code the browser reads to build the page:

### The GET Bandits

The duo behind the email, the site and the whole operation: the green
Echo and the red Techo. Their name comes from their focus on web
applications, which fits today's topic.

### How the browser finds and gets a website

1. I open the URL, for example `https://tbfc-holiday-2026.thm/confirm`
2. The browser uses **DNS** to turn the domain name into an IP address.
   Machines only understand IPs, and this happens on every site visit.
3. It connects to that IP
4. It asks for the page, here `/confirm`, using **HTTP**
5. The website answers with the HTML, CSS and JavaScript for that page

HTTPS is the same thing, just encrypted, so nobody in between can read
the traffic.

### HTTP requests and responses

Every request has a **method** that says what I want to do:

- **GET** to open a page
- **POST** to send data, like logging in or submitting a form
- **DELETE** to remove something, like a comment

On the phishing site opening the page was a GET, and clicking the button
was a POST that sent the victim's data to the attackers' server.

A request also carries **headers**, for example `User-Agent`, which
describes my browser and OS. The response has its own headers and a
**status code**: 200 means OK, 404 means Not Found. Status codes are
useful to tell if a login worked, and later for spotting attacks in logs.

The third tab, The Request, shows this for the site:

![the request tab](images/day-7-03-request.png)

### Takeaway

Everything a phishing page shows and sends is just HTML and an HTTP
request, so once I can read those I can see exactly what a page steals.
Today was only the basics, web and HTTP will come back many times in the
next days.