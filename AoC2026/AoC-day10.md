# Day 10: Login bypass with SQL injection

Event: Advent of Cyber 2026
Room: https://tryhackme.com/room/sqli-aoc2026-doaxahxvpp

## What today covered

The GET Bandits hit the Bank of Wareville's admin portal with their signature move: an authentication bypass that walks straight past the login with no valid password. McSkidy uses the same trick to get in after them.

### Authentication bypass

Any trick that gets someone past a login without real credentials. It's one of the first things attackers try, because one login skipped can mean a whole admin account laid bare (this is OWASP's "Broken Authentication" category). A few classic ways in:

- default/weak creds left over (`admin`/`admin`)
- logic flaws (a page that forgets to check login state, or a tampered value like `isAdmin=false`)
- session/token tricks (guessing, replaying, forging a cookie)
- SQL injection: rewriting the database query behind the login so it approves you anyway (today's focus)

### SQL injection, the idea

Apps usually drop what you type straight into a query, like:

```sql
SELECT * FROM users WHERE username = 'mcskidy' AND password = 'letmein';
```

If the input isn't sanitized (cleaned/checked so it can't act as code), I can smuggle my own SQL into it. Typing `' OR 1=1 --` as the username turns the query into:

```sql
SELECT * FROM users WHERE username = '' OR 1=1 -- ' AND password = '';
```

Breaking that down:
- the `'` I typed closes the username string early, leaving it empty
- `OR 1=1` is always true, and `OR`-ing it in makes the whole condition true no matter what
- `--` starts a SQL comment, so everything after it (including the password check) gets ignored

So "find the user where username AND password both match" becomes "find any row where username is empty OR 1=1", which matches everything. The app sees a row come back and assumes the login worked.

### Finding the payload

**Why:** The portal had a Query Preview panel that shows the live SQL query as I type, which is basically a cheat sheet for where my input lands and what quotes surround it.

**Action:** Typed ordinary text first to see where it sits in the query, then tried breaking out of the quotes with a tautology (`OR 1=1`) and commenting out the rest with `--`.

**Result:** Got into the admin dashboard with no valid password, flag captured (not repeating it here per my notes rule). Inside was a log of other endpoints the GET Bandits had already hit: Town Hall Records (SQLi on login) and TBFC HR Portal (SQLi on search), both successful, and the Bank of Wareville attempt.

### The fix: parameterized queries

**Vulnerable:**

```python
query = "SELECT * FROM users WHERE username = '" + username + "' AND password = '" + password + "'"
cursor.execute(query)
```

**Secure:**

```python
query = "SELECT * FROM users WHERE username = %s AND password = %s"
cursor.execute(query, (username, password))
```

The vulnerable version glues my input directly into the query string, so anything I type can become part of the SQL logic. The secure version (parameterized queries / prepared statements) always treats user input as data, never as code, the database engine never interprets it as part of the query structure. This single change fully prevents this class of injection.
