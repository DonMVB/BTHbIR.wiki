# Anchoring Keywords (Beginning, End, Middle of Lines)

Beginning of Line (^) -  Find lines starting with "Failed"

grep "^Failed" /var/log/auth.log

Find lines starting with a timestamp pattern

grep "^Aug 28" /var/log/syslog

Find log entries starting with ERROR

grep "^ERROR" /var/log/application.log

End of Line ($) - Find lines ending with "ssh2"

grep "ssh2$" /var/log/auth.log

Find lines ending with specific status codes

grep "404$" /var/log/apache2/access.log

Find processes that died/exited

grep "died$" /var/log/messages

Keyword Surrounded by Spaces (Word Boundaries) - find exact word "root" (not "grootuser" or "chrootjail")

grep "\broot\b" /var/log/auth.log

Find exact word "admin" surrounded by word boundaries

grep "\badmin\b" /var/log/apache2/access.log

Alternative using spaces (less precise)

grep " root " /var/log/auth.log

Find IP addresses as complete words

grep "\b192\.168\.1\.100\b" /var/log/firewall.log

# FQDN (Fully Qualified Domain Names)
Basic FQDN Pattern - Simple FQDN pattern (domain.tld format)

grep -E "[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}" /var/log/dns.log

More comprehensive FQDN pattern

grep -E "\b[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?(\.[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?)*\.[a-zA-Z]{2,}\b" /var/log/proxy.log

Practical FQDN Examples - Find suspicious domains in DNS logs (assuming that you actually log DNS traffic, of course...)

grep -E "\b[a-zA-Z0-9.-]+\.(tk|ml|ga|cf)\b" /var/log/dns.log

Find specific 'suspicious' domains (well, OK, this really is keyword searching...)

grep -E "(malware|phishing|suspicious).*\.[a-zA-Z]{2,}" /var/log/proxy.log

Extract all FQDNs from web logs

grep -oE "\b[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}\b" /var/log/apache2/access.log | sort -u

You might just find a C2 domains (common pattern: random.domain.com)

grep -E "\b[a-zA-Z0-9]{8,}\.([a-zA-Z0-9.-]+\.[a-zA-Z]{2,})\b" /var/log/dns.log

# Character Classes: \d, \D, \w, \W
Note: Standard grep uses POSIX regex. For Perl-style regex (\d, \w), use grep -P or egrep

Using grep -P for Perl Regex - \d = digits (0-9)

grep -P "\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}" /var/log/auth.log    # IP addresses

grep for \D = non-digits

grep -P "user\D+\d+" /var/log/auth.log                              # "user" followed by non-digits then digits

grep using \w = word characters (letters, digits, underscore)

grep -P "\w+@\w+\.\w+" /var/log/mail.log                           # Email-like patterns

grep using \W = non-word characters

grep -P "password\W+failed" /var/log/auth.log                       # "password" followed by non-word chars then "failed"
POSIX Equivalents (Standard Grep)

Instead of \d, use [0-9] or [[:digit:]]

grep "[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}" /var/log/auth.log

Instead of \D, use [^0-9] or [^[:digit:]]

grep "user[^0-9]*[0-9]" /var/log/auth.log

Instead of \w, use [a-zA-Z0-9_] or [[:alnum:]_]

grep "[a-zA-Z0-9_]*@[a-zA-Z0-9_]*\.[a-zA-Z0-9_]*" /var/log/mail.log

Instead of \W, use [^a-zA-Z0-9_] or [^[:alnum:]_]

grep "password[^a-zA-Z0-9_]*failed" /var/log/auth.log

# Practical Character Class Examples

Find process IDs (digits in brackets)

grep -P "\[\d+\]" /var/log/syslog

Find hexadecimal values (common in malware analysis)

grep -P "0x[0-9a-fA-F]+" /var/log/system.log

Find base64-like patterns (incident response)

grep -P "[A-Za-z0-9+/]{20,}={0,2}" /var/log/web.log

Find credit card patterns (PCI compliance)

grep -P "\b\d{4}[\s-]?\d{4}[\s-]?\d{4}[\s-]?\d{4}\b" /var/log/app.log

# HTTP Verbs in W3C Logs (GET, POST, etc.)

Basic HTTP Verb Matching - Find specific HTTP method

grep "GET " /var/log/apache2/access.log

Find multiple HTTP methods using OR (or, the pipe symbol, see what I did there?)

grep -E "(GET|POST|PUT|DELETE)" /var/log/apache2/access.log

Case-insensitive HTTP methods

grep -iE "(get|post|put|delete|head|options)" /var/log/apache2/access.log

## A little more advanced HTTP Verb Analysis

Find dangerous HTTP methods

grep -E "(PUT|DELETE|TRACE|CONNECT)" /var/log/apache2/access.log

Extract HTTP methods with request paths

grep -E "(GET|POST)" /var/log/apache2/access.log | awk '{print $6, $7}'

Find POST requests (often used for attacks)

grep "POST " /var/log/apache2/access.log

Find unusual or custom HTTP methods

grep -vE "(GET|POST|HEAD|PUT|DELETE|OPTIONS|TRACE|CONNECT)" /var/log/apache2/access.log | grep -E "^[A-Z]+ "

## W3C Extended Log Format Examples

Standard W3C format: date time s-ip cs-method cs-uri-stem ...

Find GET requests to admin paths

grep "GET.*admin" /var/log/iis/u_ex*.log

Find POST requests with error codes

grep "POST " /var/log/apache2/access.log | grep -E " [45][0-9][0-9] "

Extract method and URI from W3C logs

awk '$4=="GET" || $4=="POST" {print $4, $5}' /var/log/iis/u_ex*.log

Find suspicious HTTP method combinations

grep -E "(GET|POST).*\.\.(\\|/)" /var/log/apache2/access.log  # Directory traversal attempts

Incident Response HTTP Patterns

SQL injection attempts in GET/POST

grep -iE "(GET|POST).*('|union|select|drop|insert)" /var/log/apache2/access.log

XSS attempts (well, these aren't the best, I haven't seen this very often myself)

grep -iE "(GET|POST).*(script|javascript|onload|onerror)" /var/log/apache2/access.log

File upload attempts via POST

grep "POST.*upload" /var/log/apache2/access.log

Brute force login attempts

grep "POST.*login" /var/log/apache2/access.log | grep -E " [45][0-9][0-9] "

Command injection patterns

grep -iE "(GET|POST).*(cmd=|exec|system|shell)" /var/log/apache2/access.log

Combining Patterns for Advanced Detection

Find failed root SSH attempts from external IPs

grep -E "^[A-Z][a-z]+ [0-9]+ [0-9:]+.*Failed.*root.*from [^192\.168\.].*ssh2$" /var/log/auth.log

Find suspicious FQDN requests with error codes

grep -E "(GET|POST).*[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}.* [45][0-9][0-9] " /var/log/apache2/access.log

Find process crashes at specific times
grep -P "^Aug 28 2[0-3]:\d{2}:\d{2}.*died$" /var/log/messages

Extract C2 traffic patterns
grep -P "(GET|POST).*\b[a-zA-Z0-9]{8,}\.[a-zA-Z]{2,3}\b.*\d{3}" /var/log/proxy.log

# Quick Reference Card

| Pattern | Meaning | Example |
|---|---|---|
|^	|Start of line	|^ERROR|

|$	|End of line	|ssh2$|

|\b	||Word boundary	|\broot\b|

|\d	|Digit (with -P)	|\d{1,3}|

|[0-9]	|Digit (POSIX)	|[0-9]+|

|\w	|Word char (with -P)	|\w+@\w+

|[a-zA-Z0-9_]	|Word char (POSIX)	|[a-zA-Z0-9_]+

| pipe character |	OR operator	|(GET|POST)|

|.*	|Any character, any amount	|Failed.*ssh2|

|.+	|Any character, at least one	|user.+failed|

