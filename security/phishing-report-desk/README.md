# AI phishing report desk: staff forward it, Claude investigates, your security lead decides

When staff forward a suspicious email to IT, someone has to check it, decide, and write back. Most teams answer late or not at all, and the tenth report of the same campaign gets checked from scratch. This workflow runs that desk in n8n: it checks every reported email, investigates new ones with a Claude agent, asks your security lead only when it isn't sure, and answers every person who reported it.

Import [`workflow.json`](workflow.json) into n8n, or get it from [the n8n template library](https://n8n.io/workflows/24617-triage-staff-reported-phishing-with-gmail-claude-virustotal-and-urlscanio/), where it was published on 11 Dec 2026. Tested on n8n 2.44.6.

![The decision email your security lead gets](images/decision-email.png)

## What happens to each report

1. **A report arrives.** Staff forward the suspicious email **as an attachment** to your report address. Reports from outside your domains are dropped. One report can carry several emails; each is handled on its own.
2. **Free checks.** The original email is unpacked and scored, with a plain reason for every point:
   - SPF, DKIM and DMARC as your mail server recorded them
   - look-alike domains (`rnicrosoft`, `paypa1`), masked links, Reply-To tricks
   - display names that copy your colleagues or brands you name
   - HTML attachments that hide a sign-in form or obfuscated script
   - links wrapped by Gmail, Microsoft Safe Links or Proofpoint are unwrapped first, so the real site is checked
3. **One case per campaign.** Copies of the same email (same sender domain and subject) share one case in an n8n Data table. A repeat report is answered in seconds from the case, with no paid lookups.
4. **Claude investigates new cases.** An AI Agent looks up the sender's and links' domains on VirusTotal, earlier urlscan.io scans and RDAP domain age, then returns a verdict, the attack type, a summary and up to five pieces of evidence. Guardrails flags hidden text written to steer the AI. The agent can add points to the rule score but never remove them, so a phishing email cannot talk its way to "safe".
5. **The decision desk.** Each case is handed to a separate execution of the same workflow, so one slow decision never holds up other reports:
   - clear phishing (score 85+ and Claude agrees) and clearly safe mail (verified sender, score 10 or less, Claude agrees) close automatically, and the lead gets a note
   - everything else goes to the security lead with **Confirm phishing** and **Mark safe** buttons
   - no answer within `leadHours` (4): the security team is asked; no answer within `teamHours` (24): the case stays open and shows in the weekly report
6. **Close and answer.** Everyone who reported the email gets a reply in their own thread, naming the email and saying what to do. If you set an all-staff address, confirmed phishing also warns everyone.
7. **Weekly report.** Every Monday at 9:00: reports, cases, outcomes, who decided and how long it took.

| Reply to the reporter | Weekly report |
| --- | --- |
| ![Reporter reply](images/reporter-answer.png) | ![Weekly report](images/weekly-report.png) |

## Measure it before you trust it

The workflow ships with 13 labelled test emails (8 phishing, 5 real-looking but safe: a DocuSign request, a newsletter, a colleague's lunch invite, a marketing offer and a Google sign-in alert). Run them from n8n's **Evaluations** tab: each one goes through the same checks and investigation, and the verdict is compared with the right answer. Test runs never touch your case table or send email. On our test instance all 13 were classified correctly.

## Setup

1. Import the workflow and run **Run once to set up**. It creates two Data tables (`phishing_cases`, `phishing_test_emails`) and loads the 13 test emails from [`test-emails.json`](test-emails.json) in this folder. Then pick `phishing_test_emails` in **When running a test** and **Record the test result**.
2. Connect credentials:
   - **Gmail** for the mailbox that receives reports. Keep **Simplify** off in the trigger.
   - **Anthropic** for the investigator (Claude Sonnet 5.5 by default).
   - **VirusTotal.** The free public key is for personal use; use a premium key for business mail.
   - **urlscan.io.** A free account key works; the workflow only searches earlier scans.
3. Put your report address in the trigger's search (`to:report-phishing@yourcompany.com`) and fill in **Settings**: your domains, the security lead and security mailbox, trusted domains, the brands and people attackers copy, and the score and time limits.
4. Open **Evaluations** and run the test set.
5. Publish. Ask staff to use **Forward as attachment** (Gmail: ⋮ → Forward as attachment; Outlook: Ctrl+Alt+F).

## Settings

| Setting | Default | What it does |
| --- | --- | --- |
| `ourDomains` | example.com | Your domains. Only staff on these can report; mail claiming them but unverified scores high. |
| `securityLead` / `securityMailbox` | placeholders | Who decides first, and who is asked if they don't. |
| `allStaffAddress` | empty | A group address to warn everyone when phishing is confirmed. Leave empty to skip. |
| `trustedDomains`, `protectedNames`, `protectedPeople` | examples | Domains never flagged as look-alikes; brands and people attackers pretend to be. |
| `mailServerId` | mx.google.com | Whose Authentication-Results header to trust. Use `*` on Microsoft 365. |
| `phishingScore` / `reviewScore` | 60 / 30 | Verdict thresholds. Claude saying phishing also counts from `reviewScore`. |
| `autoConfirmScore` / `autoCloseScore` | 85 / 10 | When nobody needs to be asked. |
| `leadHours` / `teamHours` | 4 / 24 | How long each person has to decide. |
| `maxDomainsToCheck` | 5 | Domains the agent may look up per email. |

## Good to know

- Forwarding **as an attachment** keeps the original headers. An inline forward still works, but SPF, DKIM and DMARC can't be read, so those cases always go to a person.
- Outlook `.msg` files can't be read; the reporter is asked to forward again.
- Text the sender wrote is defanged (`example[.]com`, `hxxp`) and HTML-escaped in every email the workflow sends, so nothing in an alert is clickable.
- Mail the report mailbox sends itself is ignored, so the workflow never reacts to its own replies.

## How it was tested

On n8n 2.44.6: 13 of 13 test emails classified correctly; a live end-to-end run with 12 reports covering automatic decisions, lead and team decisions, escalation with no answer, repeat reports while a case was waiting and after it closed, two emails in one report, inline forwards, `.msg` files and a report with nothing attached; and the weekly report.

---

**Want this across your organisation, wired to your own mail system and SIEM?** Neureth Consultancy Services, part of Neureth Technologies Private Limited, builds it end to end in your own n8n and cloud account, with no manual hand-offs between stages. It starts with a free automation audit; the build is quoted, and what we deliver carries our Lifetime Free Maintenance Guarantee\* (\*[terms](https://www.neureth.com/services/terms#maintenance-guarantee)).

- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
