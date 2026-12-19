# Security operations templates

| Template | What it does |
| --- | --- |
| [Sign-in alert desk: check the facts, ask in Google Chat, lock out takeovers](signin-alert-desk/) | Triages sign-in alerts from Google Workspace, Microsoft Entra ID or Okta. Looks up AbuseIPDB, the Workspace directory and the person's usual places, lets Claude raise (never lower) the rules' route, closes known places quietly, asks the person in Google Chat only when it's safe, and gives your security space a one-click lock-out: sign out with a new password, or suspend. Learns each confirmed place. Ships with 12 labelled test alerts for n8n Evaluations. |
| [AI phishing report desk: staff forward it, Claude investigates, your security lead decides](phishing-report-desk/) | Checks every email staff forward as suspicious, groups copies into one case, investigates new ones with a Claude agent (VirusTotal, urlscan.io, domain age), asks your security lead in one click when unsure, answers every reporter and sends a weekly report. Ships with 13 labelled test emails for n8n Evaluations. |
| [Catch phishing in Gmail, and say exactly why](phishing-email-triage/) | Scores every new Gmail email for phishing with SPF, DKIM and DMARC checks, VirusTotal and Claude. Warns the reader with a clear email and alerts your security mailbox once per campaign. |
| [Ask "Was this you?" in Google Chat before you escalate](was-this-you-check/) | The simpler first version of the sign-in alert desk. Asks the person about a security alert in a Google Chat direct message, sends three reminder strikes in its thread, then marks the message resolved or escalated and emails the security team when needed. |

All are free to import from this repo. The sign-in alert desk and the AI phishing report desk are also in the n8n template library: [our creator page](https://n8n.io/creators/neureth-technologies/). We're adding the others one at a time, as n8n reviews each one.
