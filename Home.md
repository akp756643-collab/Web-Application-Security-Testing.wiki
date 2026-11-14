Welcome to the Web-Application-Security-Testing wiki!

Summary of Findings
Critical (CVSS 9.8) — SQL Injection Authentication Bypass (POST /rest/user/login): Exploited unsanitized SQL string concatenation via admin@juice-sh.op'-- to obtain an administrative JWT token.

High (CVSS 7.1) — DOM-Based Cross-Site Scripting (GET /#/search?q=): Verified arbitrary JavaScript execution via <iframe src="javascript:alert('XSS_Verified')">.

Medium (CVSS 6.5) — Exposed Sensitive Directory (/ftp): Identified unauthenticated directory listing exposing backup and internal markdown files.

Medium (CVSS 5.3) — Missing HTTP Security Headers & Wildcard CORS: Confirmed absence of CSP, X-Frame-Options, and X-Content-Type-Options.
