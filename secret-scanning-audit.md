# Secret Scanning Audit — Personal GitHub Repositories

In November 2026, SAP confirmed a security incident where attackers reportedly obtained employee authentication tokens, letting them access and alter source code on GitHub, without ever cracking a password. This is a common real-world pattern: a credential or token gets accidentally left inside a project's code (or its history), and anyone who finds it can act as if they were a legitimate user.

I wanted to check whether any of my own public projects had this same problem, so I ran a secret-scanning audit against them.

## What I Did

I used **GitLeaks**, a free, open-source tool that scans a project's entire commit history (not just the current files) for patterns that look like API keys, passwords, or access tokens.

**Command used:**
```
gitleaks detect --source . -v
```

**Repositories scanned:**
- `prompt-injection-scanner`
- `rural-health-monitor`
- `my-security-lab`
- `avyana-auv`

## Result

**No leaks found** in any repository, no hardcoded credentials, API keys, or tokens in current files or past commits.

## Why This Matters

Credential exposure in version control is one of the most common real-world attack vectors; it doesn't require breaking encryption or guessing passwords, just finding a secret someone forgot to remove. This is the exact category of issue behind the SAP incident above. Checking for it takes a few minutes and costs nothing, and it's a habit worth running before every push to a public repo.

## Takeaway

Established secret-scanning as a routine pre-push check across all portfolio repositories.
