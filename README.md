# PortSwigger Web Security Academy — Lab Notes

A structured reference of **114 labs completed** across the [PortSwigger Web Security Academy](https://portswigger.net/web-security). Each entry documents the vulnerability class, injection context, working payload, and — critically — **why it works**: the server-side flaw that makes exploitation possible.

This isn't a cheat sheet. It's a lab journal built for long-term retention and real-world application. Every payload is paired with the reasoning behind it, so the technique transfers beyond the lab environment.

## What's Inside

Each topic file in [`payloads/`](payloads/) follows the same structure:

| Column | Purpose |
|--------|---------|
| **Lab** | Which PortSwigger lab the payload solves |
| **Context / sink** | Where user input lands (parameter, cookie, header, DOM sink) |
| **Payload** | The exact injection string |
| **Why it works** | The underlying flaw — what the server does wrong and why the payload exploits it |

Most files include a **Notes** section with cross-cutting observations: detection patterns, bypass strategies, and mistakes to watch for during real assessments.

## Progress

**114 / 240+** labs completed across **20 vulnerability classes**.

### Injection & Server-Side

| Topic | Labs | |
|-------|:----:|-|
| [SQL Injection](payloads/sql-injection.md) | **15** | UNION, blind boolean/time-based, error-based, out-of-band |
| [XSS](payloads/xss.md) | **22** | Reflected, stored, DOM-based, filter bypass, sandbox escape |
| [SSRF](payloads/ssrf.md) | **4** | Basic, with blacklist/whitelist bypass, blind via out-of-band |
| [XXE Injection](payloads/xxe.md) | **3** | Classic, blind, via file upload |
| [OS Command Injection](payloads/os-command-injection.md) | **3** | Inline, blind with time delays and out-of-band |
| [SSTI](payloads/ssti.md) | **4** | FreeMarker, ERB, Tornado, Handlebars sandbox escape |
| [NoSQL Injection](payloads/nosql-injection.md) | — | Upcoming |

### Client-Side

| Topic | Labs | |
|-------|:----:|-|
| [CSRF](payloads/csrf.md) | **9** | Token bypass, SameSite, Referer validation |
| [Clickjacking](payloads/clickjacking.md) | **5** | Basic, with form prefill, multi-step |
| [DOM-Based Vulnerabilities](payloads/dom-based.md) | **5** | document.write, innerHTML, open redirect, cookie manipulation |
| [CORS](payloads/cors.md) | **2** | Null origin, trusted subdomain |
| [WebSockets](payloads/websockets.md) | **1** | XSS via WebSocket messages |

### Authentication & Access Control

| Topic | Labs | |
|-------|:----:|-|
| [Access Control](payloads/access-control.md) | **13** | IDOR, privilege escalation, method/referer-based bypass |
| [Authentication](payloads/authentication.md) | **9** | Brute-force, 2FA bypass, stay-logged-in cookie, password reset poisoning |
| [OAuth](payloads/oauth.md) | — | Upcoming |
| [JWT Attacks](payloads/jwt.md) | — | Upcoming |

### Application Logic & Infrastructure

| Topic | Labs | |
|-------|:----:|-|
| [Path Traversal](payloads/path-traversal.md) | **6** | Absolute path, traversal sequences, null byte, double encoding |
| [Business Logic](payloads/business-logic.md) | **5** | Price manipulation, workflow bypass, race conditions |
| [File Upload](payloads/file-upload.md) | **2** | Web shell via content-type bypass |
| [API Testing](payloads/api-testing.md) | **4** | Mass assignment, server-side parameter pollution |
| [HTTP Host Header Attacks](payloads/host-header.md) | **1** | Password reset poisoning via Host override |
| [Information Disclosure](payloads/information-disclosure.md) | **1** | Debug pages, error messages |

### Advanced (In Progress)

| Topic | Status |
|-------|--------|
| [HTTP Request Smuggling](payloads/request-smuggling.md) | Upcoming |
| [Web Cache Poisoning](payloads/web-cache-poisoning.md) | Upcoming |
| [Web Cache Deception](payloads/web-cache-deception.md) | Upcoming |
| [Insecure Deserialization](payloads/insecure-deserialization.md) | Upcoming |
| [Prototype Pollution](payloads/prototype-pollution.md) | Upcoming |
| [GraphQL](payloads/graphql.md) | Upcoming |
| [Race Conditions](payloads/race-conditions.md) | Upcoming |
| [Web LLM Attacks](payloads/llm-attacks.md) | Upcoming |

## Example Entry

From [`sql-injection.md`](payloads/sql-injection.md):

| Lab | Context / sink | Payload | Why it works |
|-----|----------------|---------|--------------|
| Blind with conditional errors | `TrackingId` cookie, no visible diff | `'\|\|(SELECT CASE WHEN (SUBSTR(password,1,1)='a') THEN TO_CHAR(1/0) ELSE '' END FROM users WHERE username='administrator')\|\|'` | True → divide-by-zero error; error vs no-error is the oracle |

## Why This Exists

Doing the lab is the easy part. The hard part is remembering *why* a payload worked six months later when you're on an actual engagement or in an interview. This repo is built to be the reference I come back to — structured for lookup, not just completion.

## License

Personal reference material. Use it to study, not to skip labs — the learning is in the doing.
