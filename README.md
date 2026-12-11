# Task 2: Phishing Email Analysis

Cyber Security Internship, Elevate Labs. Prepared by Dhruv Solanki.

## What I did
I analyzed a public phishing sample that impersonates Bradesco / Livelo reward points (Portuguese). I checked the sender, headers, links, language and spelling without visiting the link.

**Verdict: phishing (high confidence).**

## Files
- `report.md`: phishing indicators found
- `interview_questions.md`: answers to the 8 questions
- `evidence/headers.txt`: original headers of the sample
- `evidence/email_body_defanged.txt`: decoded email body, link made unclickable
- `screenshots/`: header analyzer result

## Source
`email/sample-1.eml` from https://github.com/rf-peixoto/phishing_pot
