# Catch phishing in Gmail, and say exactly why

Every new email in a Gmail inbox gets a phishing score from 0 to 100, and every point comes with a plain reason. When an email looks like phishing, the person who received it gets a clear warning, and your security mailbox gets one alert per campaign. Everything else stays quiet.

Import [`workflow.json`](workflow.json) into n8n. Tested on n8n 2.44.6.

![The warning the reader receives](images/email-warning.png)

## What happens to each email

1. **Free checks.** SPF, DKIM and DMARC results, Reply-To tricks, look-alike domains, disguised links, risky attachments, and display names that copy your colleagues or brands you trust.
2. **Paid checks, only when needed.** If an email has a warning sign, an attachment or links to other sites, its links go to VirusTotal and Claude rates the wording. Verified mail with no warning signs skips both, so most everyday mail costs nothing.
3. **A verdict.**
   - **Likely phishing (60 or more):** the reader gets the warning above, with a button that opens the exact email. Your security mailbox gets an alert, and so does a Google Chat space if you set one. Copies of the same email count as one campaign: one alert, and each new person is warned once.
   - **Escalation:** the alert is marked as an escalation when the email pretends to be one of your people, asks for a payment, a bank change or gift cards, reaches 3 or more people, or scores 90 or more.
   - **Second look (30 to 59):** listed in one summary email at 6 pm. Nobody is warned.
   - **Clean:** nothing at all.

Mail the inbox sends itself (including this workflow's own alerts) is skipped, so alerts never loop.

## The three emails it sends

| Warning, to the reader | Alert, to your security mailbox | Summary, at 6 pm |
| --- | --- | --- |
| ![Warning](images/email-warning.png) | ![Alert](images/email-alert.png) | ![Summary](images/email-summary.png) |

Anything the sender wrote is shown defanged (`example[.]com`, `hxxp://`), so nothing in an alert can be clicked by mistake.

## How the score adds up

| Sign | Points |
| --- | --- |
| DMARC failed | 25 |
| SPF fail or softfail | 10 |
| DKIM failed | 10 |
| Your mail server left no authentication result | 5 |
| Gmail's own phishing header, when a routing rule adds it (spam header: 10) | 30 |
| Reply-To goes to another domain | 15 |
| The display name is one of `protectedPeople` or `protectedNames`, on an untrusted domain | 25 |
| The display name shows an address on another domain | 15 |
| The sender's domain imitates one of your trusted domains | 25 |
| A link's text shows a different site from where it goes | 15 |
| A link hides its real address after an `@` | 10 |
| A link to a bare IP address | 10 |
| A link through a URL shortener | 5 |
| A link to a domain that imitates one of your trusted domains | 20 |
| A risky attachment type (`.html`, `.svg`, `.iso`, `.exe`, `.js`, macro Office files and others) | 20 |
| VirusTotal: 2 or more vendors flag a link as malicious | 40 |
| VirusTotal: 1 malicious or 2 or more suspicious flags (one scanner alone is often wrong) | 5 |
| Claude's wording score (0 to 100) × 0.4 | 0 to 40 |

The total is capped at 100. Claude's points can only raise a score, never lower one, so a message written to talk its way past the check gains nothing.

## Setup

1. **Gmail:** connect the inbox in **New email in a protected mailbox** and keep **Simplify** off. To protect another inbox, copy the trigger, connect that Gmail account and link it to **Read sender, links and attachments**. The three send steps use one Gmail account, the one alerts come from.
2. **Anthropic:** connect it in **Claude chat model**.
3. **VirusTotal:** connect it in **Look up link on VirusTotal**. VirusTotal's free key is for personal use: its terms say the free public API must not be used in commercial products or business workflows. For business mail, use a premium key, or set `maxLinksToCheck` to 0 and deactivate that node.
4. **Settings:** fill in the values below.
5. Send yourself a test email, check the warning and the alert, then **publish**. Campaign memory and the evening summary only work in published runs, because n8n saves workflow memory only there.

| Setting | What to put |
| --- | --- |
| `ourDomains` | Your email domains, comma-separated. Only these addresses are warned. |
| `securityMailbox` | Where alerts and the summary go, for example `security@example.com`. |
| `securityTeamName` | The sender name on the emails, for example `IT Security`. |
| `googleChatWebhookUrl` | A Google Chat space webhook. Leave empty to skip Chat. |
| `trustedDomains` | Domains your people really get mail from. Look-alikes of these score high. |
| `protectedNames` | Brands people might fake, for example your company name and your suppliers. |
| `protectedPeople` | Names of people who might be impersonated, for example your CEO and finance lead. |
| `alertScore`, `reviewScore`, `escalateScore` | 60, 30 and 90 by default. |
| `escalateRecipients` | How many people must receive one campaign before it escalates. 3 by default. |
| `maxLinksToCheck` | Links per email sent to VirusTotal. 4 by default; 0 turns VirusTotal off. |
| `mailServerId` | The server whose authentication result counts. `mx.google.com` for Gmail. |

## Limits worth knowing

- One Gmail trigger watches one inbox. Covering every mailbox in an organisation means one trigger per mailbox.
- Mail Gmail has already put in Spam is not scanned.
- With a free VirusTotal key, lookups are spaced 16 seconds apart (its limit is 4 a minute and 500 a day). Answers are reused for 24 hours.
- If Claude fails or times out, the email is still scored by the other checks; it just can't gain the wording points.
- What leaves your n8n: the sender, subject and first 3,000 characters of the body go to Anthropic for paid checks; link addresses go to VirusTotal. Nothing else is stored outside n8n.

## Customization

Thresholds live in **Settings**. Points live in **Check sender, links and attachments**. Alert subjects start with `[Phishing]` or `[Escalation]`, so a Gmail filter can label them in the security mailbox.

## Want the whole pipeline built for you?

This template is one stage of a larger job. **Neureth Consultancy Services**, part of Neureth Technologies Private Limited, builds security automation end to end: from every mailbox and alert source, through scoring, enrichment and triage, to warnings, response and the record in your ticketing tool, with no manual hand-offs between stages. Everything runs inside your own n8n and Google Workspace, documented and handed over to your team.

- **Start with a free automation audit.** We map how your alerts flow today and rank what to automate by the hours it returns. No fee, nothing to sign, and the audit is yours to keep. The build it recommends is quoted.
- **Lifetime Free Maintenance Guarantee\*.** Defects in what we deliver are fixed at our cost, for as long as it runs as delivered. \*[Terms](https://www.neureth.com/services/terms#maintenance-guarantee)
- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
- **Follow our work:** [LinkedIn](https://www.linkedin.com/company/neureth-technologies) · [YouTube](https://www.youtube.com/@neureth)

## Files

- [`workflow.json`](workflow.json): the template
- [`sample-trigger-output.json`](sample-trigger-output.json): a made-up email in the shape the Gmail trigger returns
- [`images/`](images/): the three emails, rendered with made-up example.com data
