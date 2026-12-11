# Phishing Email Analysis Report

## Sample
| Field | Value |
|---|---|
| Subject | CLIENTE PRIME - BRADESCO LIVELO: Seu cartão tem 92.990 pontos LIVELO expirando hoje! |
| Meaning | "Your card has 92,990 LIVELO points expiring today!" |
| From | BANCO DO BRADESCO LIVELO <banco.bradesco@atendimento.com.br> |
| Return-Path | root@ubuntu-s-1vcpu-1gb-35gb-intel-sfo3-06 |
| Sender IP | 137.184.34.4 |
| Date | 19 Sep 2023, 18:35:49 UTC |

## Indicators found

### 1. Sender
- The display name claims to be Bradesco, but the domain is `atendimento.com.br` ("atendimento" means "customer service"), not a Bradesco domain.
- The Return-Path is a `root` account on a server with a default-looking cloud hostname. A bank would not normally send customer mail this way.

### 2. Headers
| Check | Result | Meaning |
|---|---|---|
| SPF | temperror | Could not be checked (DNS timeout) |
| DKIM | none | Message was not signed |
| DMARC | temperror | Could not be evaluated |
| compauth | fail (reason=001) | Microsoft's overall authentication check failed |

- The first server (`Received` line) shows the mail was created by Postfix as user ID 0 (root).
- Microsoft rated it SCL 5 (spam) and BCL 9 (high bulk-complaint level).

Header analyzer used: Google Admin Toolbox Messageheader.

![Header analysis](screenshots/header-analysis.png)

### 3. Links
- "Clique aqui" (Click here) and "Resgatar Agora" (Redeem now) both lead to `hxxps://blog1seguimentmydomaine2bra[.]me/`.
- The button text hides the address, and the domain has no connection to Bradesco or Livelo.

### 4. Urgency and social engineering
- Says the points expire **today** and warns the reader to avoid losing them.
- Offers rewards: air miles and up to 35% off the card bill.
- Asks the reader to click to view images, another way to get a click.

### 5. Spelling and grammar (Portuguese)
| In the email | Problem |
|---|---|
| "aereas", "ate", "premios", "Catalogo" | Missing accents: aéreas, até, prêmios, Catálogo |
| "Você Clientes Banco do Bradesco acumulam" | Broken grammar (mixes "you" and "customers") |
| "92.990 MIL PONTOS" | Means about 93 million points, contradicting the subject's 92,990 |

### 6. Attachments
None.

## Summary
The email impersonates a bank, fails composite authentication, comes from a suspicious server, links to an unrelated domain, creates false urgency and contains language errors. Together these show it is phishing.

## Recommended action
Do not click or reply. Report it, then delete it. If details were already entered, change the password from the real website, enable MFA and contact the bank.

## Limitations
The link was not opened, so what the landing page does is unknown. SPF and DMARC returned temporary errors, which are not the same as a "fail".