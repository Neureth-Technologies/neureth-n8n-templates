# Security operations templates

| Template | What it does |
| --- | --- |
| [Catch phishing in Gmail, and say exactly why](phishing-email-triage/) | Scores every new Gmail email for phishing with SPF, DKIM and DMARC checks, VirusTotal and Claude. Warns the reader with a clear email and alerts your security mailbox once per campaign. |
| [Ask "Was this you?" in Google Chat before you escalate](was-this-you-check/) | Asks the person about a security alert in a Google Chat direct message, sends three reminder strikes in its thread, then marks the message resolved or escalated and emails the security team when needed. |

Both are free to import from this repo. We're adding our templates to the n8n template library one at a time, as n8n reviews each one.
