# CTF Write-ups — OverTheWire: Natas

**Student:** Ahmed Javed
**Institute:** Boston Institute of Analytics — Cybersecurity & Ethical Hacking
**Certifications:** ISC2 CC | BIA Cybersecurity Diploma (In Progress)
**Platform:** OverTheWire Natas — Web Security CTF
**Levels Completed:** 0 → 5

---

## About Natas

Natas teaches web security vulnerabilities hands-on through a browser-based CTF. Each level exploits a real vulnerability category.

---

## Level 0 → 1 | HTML Source Code Disclosure

**Vulnerability:** Sensitive data exposed in page source
**How:** Right-click → View Page Source → password visible in HTML comment
**Key learning:** Never put passwords or sensitive data in frontend HTML. Always check page source first in any web pentest.
**Password:** `0nzCigAq7t2iALyvU9xcHlYN4MlkIwlq`

---

## Level 1 → 2 | Client-Side Restriction Bypass

**Vulnerability:** Right-click disabled but DevTools still accessible
**How:** Page blocked right-click. Used F12 to open DevTools instead. Found password in HTML source.
**Key learning:** JavaScript UI tricks (disabling right-click, hiding elements) are not security controls. Always bypassable.

---

## Level 2 → 3 | Directory Listing Exposed

**Vulnerability:** Web server directory listing enabled
**How:** Found `/files/pixel.png` reference in source → navigated to `/files/` → directory listing showed `users.txt` → opened it → found credentials
**URL:** `http://natas2.natas.labs.overthewire.org/files/`
**Key learning:** Disable directory listing in web server config. A single file reference can expose an entire folder.

---

## Level 3 → 4 | robots.txt Information Leakage

**Vulnerability:** Hidden path disclosed in robots.txt
**How:** Checked `robots.txt` → found `Disallow: /s3cr3t/` → navigated to that path → found `users.txt` with password
**URL:** `http://natas3.natas.labs.overthewire.org/s3cr3t/`
**Key learning:** robots.txt is publicly readable. Never use it to hide sensitive paths — it advertises them to attackers.

---

## Level 4 → 5 | HTTP Referer Header Spoofing

**Vulnerability:** Access control based on HTTP Referer header (bypassable)
**How:** Page only allowed access from natas5 domain. Used Burp Suite Intercept → modified Referer header to `http://natas5.natas.labs.overthewire.org/` → forwarded request → access granted
**Tool:** Burp Suite Community Edition
**Key learning:** HTTP headers can be freely modified by any attacker. Never use Referer for access control. First real use of Burp Suite request interception.

---

## Level 5 → 6 | Insecure Cookie Authentication

**Vulnerability:** Authentication state stored in client-side cookie
**How:** Page said "not logged in". Opened DevTools → Application → Cookies → found `loggedin=0` → changed to `loggedin=1` → refreshed → access granted
**Key learning:** Never trust client-side values for authentication. Use server-side session management.

---

## OWASP Top 10 Mapping

| Level | Vulnerability | OWASP 2021 |
|-------|--------------|------------|
| 0-1 | Info disclosure in source | A05 Security Misconfiguration |
| 2-3 | Directory listing / robots.txt | A05 Security Misconfiguration |
| 4 | HTTP header spoofing | A01 Broken Access Control |
| 5 | Insecure cookie auth | A07 Auth Failures |

## Tools Used
- Browser DevTools (F12)
- Burp Suite Community Edition
- curl

---
*Part of my cybersecurity portfolio → [github.com/YOUR_USERNAME](https://github.com/YOUR_USERNAME)*
