# Web Application Security Labs

Hands-on web application penetration testing practice against OWASP Juice Shop, a deliberately vulnerable app made for this kind of training, run entirely on my own computer (`127.0.0.1:3000`, inside Docker). No real or third-party systems were touched.

## Scope and setup

- **Target:** OWASP Juice Shop, official Docker image, bound to localhost only.
- **Tools:** Burp Suite Community (proxy, Repeater, Intruder), curl, ffuf.
- **Legal note:** every test here was against an app I own and run locally, built specifically to be tested. I only test systems I own or have explicit written permission to test.

## Findings

| # | Finding | Severity (my estimate) | What I did | Why it matters |
|---|---|---|---|---|
| 1 | Authentication bypass via SQL injection | High | Logged in as admin using `' OR 1=1--` in the email field of the login form | The login query was not parameterized, so user input was executed as SQL logic instead of being treated as data |
| 2 | Reflected XSS in search | Medium | Injected `<iframe src="javascript:alert('XSS')">` into the search parameter and had it execute in the browser | User input was rendered without sanitization; a real attacker could use this to steal a victim's session, not just pop an alert on their own browser |
| 3 | Sensitive data exposure via JWT | Medium | Decoded the JWT issued after login (base64, no tool needed) and found the user's MD5 password hash stored inside the token payload | A JWT is not encrypted, only encoded — anything inside it should be assumed readable by anyone who intercepts it |
| 4 | Broken Object Level Authorization (BOLA/IDOR) | High | Sent `GET /rest/basket/2` with my own valid `Authorization: Bearer` token and received another user's basket contents (200 OK) | The endpoint checked that *a* valid token was present, but never checked that the token's owner matched the basket ID being requested |
| 5 | Inconsistent authorization across API endpoints | Low/Medium | Fuzzed `/api/` with a small custom wordlist using ffuf; endpoints like `Products`, `Feedbacks`, `Quantitys`, `SecurityQuestions` returned data with no token, while `Users` correctly returned 401 without one | Shows the API doesn't apply authorization consistently — easy to miss one endpoint when securing many |
| 6 | Information disclosure: unlisted products via direct API access | Low | Called `/api/Products` directly and found out-of-stock/unreleased products (e.g. ID 10+) that are hidden from the storefront UI but still returned by the API | Hiding something from the UI is not the same as restricting access to it; the backend must enforce what the frontend hides |

## Things I tried that did not work (and what that tells me)

Not every test is a success, and I think it's worth recording the ones that failed, since knowing *why* something is blocked is part of the exercise:

- **Stored XSS:** tried several payloads in the comment/feedback fields; all were sanitized or rejected by the app. No working stored XSS found in this session.
- **Union-based SQL injection:** attempted on a search parameter; blocked with a 400 response.
- **Command injection:** tried pipe (`|`) and semicolon (`;`) payloads in an order-tracking ID field; input was sanitized, no execution.
- **JWT forgery:** attempted to forge a `superadmin` token using a guessed weak signing secret (`"secret"`); the server rejected it. Likely either the real secret is different, or the token uses an algorithm (RS256) that a guessed HMAC secret can't forge.
- **Brute force via Burp Intruder:** attempted a password brute force against a known username with a short custom wordlist; all attempts returned 401, but this was inconclusive — I hit what looks like rate limiting rather than confirming the password wasn't in my list.
- **Directory traversal on `/ftp`:** worked once in an earlier session against a fresh container, returned 403 on a later run. I haven't confirmed whether this was a container reset, a version difference, or something I did differently — noted as unresolved rather than claimed either way.

## What I'd do next

- Re-run the Intruder brute-force test properly: confirm the rate-limit behavior first, then either slow the attack down or confirm with a known-correct password that the detection logic actually works.
- Work through PortSwigger's Web Security Academy labs to test these same bug classes against apps I haven't seen the answers for.
- Learn Nmap and basic network scanning as a complement to this application-layer work.

## Tools reference

- `ffuf -w <wordlist> -u http://localhost:3000/FUZZ -mc 200,301,302,403 -fs 9984` — directory fuzzing, filtering out the SPA's default page size to cut noise.
- Burp Suite Repeater — manually resending and modifying individual HTTP requests.
- Burp Suite Intruder — automating repeated requests with a payload list (e.g. password attempts).
