---
title: "Support"
date: 2026-11-26
description: "A medium Linux box owned entirely through its web app: brute-forcing the staff login, forging an admin cookie, an IDOR in the user API, a path-traversal leak of the master password in config.php, and command injection hidden in a date feature."
category: ctf
platform: TryHackMe
difficulty: medium
status: solved
tools: [nmap, gobuster, burpsuite]
tags: [web, brute-force, idor, path-traversal, command-injection, cookies, enumeration]
---

A staff support portal, taken from the login page to a shell without ever touching SSH. The whole box is a chain of small web flaws, each one handing over the piece the next one needs: a weak staff password got me in, a cookie that was just `md5("false")` flipped me to an admin view, an unprotected user API named the real administrator, a skin parameter that trusted user input leaked the master password out of `config.php`, and a "pick a date format" control turned out to run shell commands.

> [!note] The box IP changed between sessions.
> TryHackMe reassigns the address on each deploy, so the screenshots below show more than one IP. The commands use whichever address the box had at the time.

## 1. Recon

### Service scan

```bash title="Service and version scan"
nmap -sV 10.49.152.115
```

Only two ports: SSH (OpenSSH 9.6p1) on 22 and Apache 2.4.58 on 80. With no obvious SSH way in, the web app is the target.

![[support-01-nmap.png|Nmap: SSH and HTTP open]]

### Directory enumeration

```bash title="Brute-force paths, with a .php extension"
gobuster dir -u http://10.49.152.115 -w /home/kali/Downloads/directory-list-2.3-medium.txt -x php
```

This mapped the whole application: `index.php`, `info.php`, `footer.php`, the `skins/`, `includes/`, `layout/` and `js/` directories, and the interesting trio `api.php`, `config.php` and `dashboard.php`. The `dashboard.php` and `api.php` paths both redirected (302) to `index.php`, so they are gated behind a login.

![[support-02-gobuster.png|Gobuster: the application's files and directories, including api.php, config.php and dashboard.php]]

## 2. Breaking into the portal

The front page is an **Employee Authentication** form, with the corporate email `help@support.thm` already filled in. Nothing is reachable without a session, so the only way forward is to guess the password for that account.

![[support-03-login.png|The Employee Authentication login form]]

I captured the login `POST` with Burp Suite, sent it to **Intruder**, pinned the email to `help@support.thm`, and set the password as the payload position with `rockyou.txt` as the wordlist. One payload stood out: it returned a `302` redirect to `dashboard.php` and set an `isITUser` cookie, while every other guess returned `200` and stayed on the login page.

![[support-04-intruder.png|Burp Intruder: the correct password returns a 302 to dashboard.php and sets a cookie]]

> [!flag] Staff login password
> The password that brute forced `help@support.thm` into the dashboard.

## 3. The dashboard and the cookie

The dashboard greets me as **Helpdesk User** with a "Ticket management system" box and a "Select Theme" control — nothing privileged yet.

![[support-05-dashboard.png|The helpdesk dashboard after logging in]]

The login had set two cookies. `PHPSESSID` is the normal session, but `isITUser` was a 32-character hex string — an MD5 hash. Running it through a hash identifier confirmed MD5, and the value turned out to be `md5("false")`. The application was deciding whether I was an IT user by trusting a cookie I control.

![[support-06-cookies.png|The isITUser cookie holds md5("false")]]

So I generated the MD5 of `true` and swapped the cookie value for it.

![[support-07-md5-true.png|Generating md5("true") to forge the cookie]]

With `isITUser` set to `md5("true")`, the dashboard grew a new **IT Admin Panel** card with a **View API** button.

![[support-08-admin-panel.png|The forged cookie unlocks the IT Admin Panel]]

## 4. The internal user API

The View API button leads to an **Internal User API**. It tells me, as a helpdesk user, that I can query my own profile at `/user/3`, and `GET /user/3` returns my record: `admin: false`.

![[support-09-user-api.png|The user API returns my own profile, admin: false]]

The `/user/{id}` path is a classic IDOR — nothing stops me querying other IDs. Walking the low numbers turned up a very different account: **`specialadmin@support.thm`** with `admin: true`. That is the account I actually need, and the master password is what unlocks it.

![[support-10-specialadmin.png|A lower user ID leaks the real administrator: specialadmin, admin: true]]

## 5. Leaking config.php

`config.php` was in the gobuster output but returns nothing useful on its own. The app loads page themes through a `skin` parameter, so I pointed it at the config file with a path-traversal payload:

```text title="Treat config.php as a 'skin'"
http://10.49.156.63/dashboard.php?skin=../config
```

The page looked blank — but viewing the **page source** showed the raw PHP, because the file was included as markup rather than executed. Right at the top sat the credential the admin panel wants:

```php title="Leaked out of config.php (in the page source)"
$MASTER_PASSWORD = '••••••••••';
$SITE_VER  = '1.0';
$SITE_NAME = 'support_portal';
```

![[support-11-skin-traversal.png|The skin parameter pointed at ../config]]

![[support-12-config-source.png|Viewing the page source leaks $MASTER_PASSWORD out of config.php]]

> [!flag] Master password
> The `$MASTER_PASSWORD` value leaked from `config.php`.

## 6. Administrator access

Submitting the master password flips the dashboard into **Administrator Access Confirmed** — "You have successfully authenticated as an administrator" — with the first flag, and a new **Date** control appears in the footer next to "Select Theme".

![[support-13-admin-confirmed.png|Administrator access confirmed, with the first flag]]

> [!flag] Administrator flag
> Shown in the "Administrator Access Confirmed" box above.

## 7. Command injection in the date feature

That new **Date** dropdown is the only admin-only feature, so it is the obvious next thing to break. Capturing its request in Burp showed why: the selected option is sent as `sys=date +"%H:%M:%S"`, and the response prints the formatted date. The server is passing my input straight to a shell `date` command.

![[support-14-date-param.png|The date control sends sys=date +"%H:%M:%S" to the server]]

If the value is run by a shell, I can chain my own command after it. In Repeater I changed the parameter to run `date` and then read the user flag:

```text title="Command injection in the sys parameter"
sys=date +; cat /home/ubuntu/user.txt
```

The response printed the date as usual, then the contents of `user.txt` underneath it.

![[support-15-command-injection.png|Repeater: date output followed by the user flag]]

> [!flag] User flag
> Printed below the date output from `cat /home/ubuntu/user.txt`.

## What I learned

- **Never trust a client-side flag.** `isITUser = md5("false")` put the authorisation decision in a cookie the user owns. The fix is a server-side session that records the role; hashing `"false"` adds zero security, because the user can hash `"true"` just as easily.
- **IDOR turns "my profile" into "everyone's profile".** `GET /user/3` was fine; the bug was that `GET /user/1` was not blocked. An ID in a URL is not authorisation — the server has to check that the caller owns the record.
- **Path traversal leaks source, not just files.** Because `skin=../config` was included as markup, the PHP never ran and its source — including the master password — was handed back in the page body. Secrets belong in files the web root can't reach, and file paths should never be built from user input.
- **"Harmless" features run real commands.** A date-format picker became a shell when its value was concatenated into a `date` command. Any input that reaches a shell has to be passed as a fixed argument, never built into the command string.
- **Chain the small things.** No single step here was a CVE. Brute force → cookie forge → IDOR → traversal → injection; each weak link only mattered because it unlocked the next.

## Explanation of each command

| Command | What it does |
| --- | --- |
| `nmap -sV 10.49.152.115` | Scans the target and reports the service and version on each open port. |
| `gobuster dir -u http://10.49.152.115 -w directory-list-2.3-medium.txt -x php` | Brute-forces directory and file names from a wordlist, adding a `.php` extension to each guess. |
| Burp Suite → Intruder | Replays the login `POST` with each wordlist entry as the password, so the one correct guess stands out by its `302` response. |
| forge `isITUser` cookie | Replaces `md5("false")` with `md5("true")` so the app treats the session as an IT user. |
| `GET /user/1` | Queries other user IDs on the API (IDOR) to find the real administrator account. |
| `dashboard.php?skin=../config` | Abuses the theme `skin` parameter as path traversal to load `config.php` as markup and leak its source. |
| view page source | Reveals the raw PHP — including `$MASTER_PASSWORD` — that the browser did not render. |
| `sys=date +; cat /home/ubuntu/user.txt` | Command injection: ends the `date` command, then runs `cat` to read the user flag. |
