# Ask "Was this you?" in Google Chat before you escalate

Most account alerts turn out to be the person themselves: a new laptop, a trip, a VPN. This workflow asks them first, in a Google Chat direct message that is hard to miss, reminds them in the message's own thread, and involves your security team only when the answer, or the silence, calls for it.

Import [`workflow.json`](workflow.json) into n8n. Tested on n8n 2.44.6.

![The alert in Google Chat](images/chat-question.png)

## What happens to each alert

1. **An alert arrives** on the webhook from your identity provider, SIEM, EDR or any tool that can POST JSON. Common field names are read automatically (see the table below).
2. **The person is asked.** The workflow finds or opens a Google Chat direct message with them and posts a red **SECURITY ALERT · ACTION NEEDED** message: the cause, the severity, when, where, which device, and two answers, **Yes, it was me** and **No, it wasn't me**.
3. **Three strikes.** Each `minutesBetweenStrikes` (default 5) without an answer posts a strike in the message's thread: a reminder, then a last reminder, then a flag. Any answer stops them.
4. **The same message changes** to show the outcome, and its answer links close:
   - **Yes:** ✅ RESOLVED. Severities listed in `alwaysTellSecurityFor` (default `critical`) still go to security as a record.
   - **No:** 🔴 ESCALATED, with three things to do right now. Your security mailbox gets an escalation email.
   - **No answer** after the last strike (15 minutes by default): ⏱️ NO ANSWER. An email goes **to the person, with your security mailbox copied** and replies going to security.
   - **Nobody to ask** (no email in the alert, an address outside `ourDomains`, someone on `doNotAsk`, or Google Chat refused): your security mailbox gets the alert with the reason.
5. Escalations can also post to a Google Chat space, if you add its webhook.

The same alert sent twice within a day (tools retry webhooks) is asked about once.

## What the person sees

| The alert | Strikes in its thread | After "No, it wasn't me" | After "Yes, it was me" |
| --- | --- | --- | --- |
| ![Alert](images/chat-question.png) | ![Strikes](images/chat-strikes.png) | ![Escalated](images/chat-escalated.png) | ![Resolved](images/chat-resolved.png) |

Each answer link opens a short "Answer recorded" page in the browser.

## The emails

| Not them (to security) | No answer (to the person, security copied) | Not asked (to security) | Confirmed (critical only) |
| --- | --- | --- | --- |
| ![Not them](images/email-notThem.png) | ![No answer](images/email-noAnswer.png) | ![Not asked](images/email-notAsked.png) | ![Confirmed](images/email-confirmed.png) |

Subjects start with `[Not them]`, `[No answer]`, `[Not asked]` or `[Confirmed]`, so a mail filter can sort them.

## Setup

1. **Google Cloud project:** turn on the Google Chat API. On its **Configuration** tab, give the app a name, an avatar and a description, switch **Interactive features** off, and set **Markup syntax** to **CHAT**. New projects default to Markdown, which shows the answer links as raw addresses.
2. **Google Chat (OAuth2):** create one credential and use it in **Open a chat with them**, **Ask: was this you?**, **Post a strike in the thread** and **Show the answer in the question**. Messages come from the account you sign in with, so use a shared security account, not a person's own.
3. **Gmail:** connect it in **Email the security mailbox**.
4. **Webhook:** add a Header Auth credential to **Security alert comes in**, and send that header from your alert tool. One alert per request.
5. **Answer links must be reachable** by the people you ask. If your n8n sits behind a login (Cloudflare Access, a VPN, a reverse proxy), let `/webhook-waiting/` through, at every layer: Cloudflare Access checks can also sit on the tunnel itself. Each link carries n8n's own resume token and works only for its own waiting run.
6. **Settings:** fill in the values below.
7. Put your own address in **Sample alert**, run **Try it with a sample alert**, answer in Chat, then publish. Remembering repeated alerts only works in published runs.

| Setting | What to put |
| --- | --- |
| `ourDomains` | Your email domains, comma-separated. Only people in these domains are asked. |
| `securityMailbox` | Where escalations go, for example `security@example.com`. |
| `securityTeamName` | The name people see in messages and on the emails, for example `IT Security`. |
| `strikes` | How many strikes before the alert is flagged. 3 by default. |
| `minutesBetweenStrikes` | Minutes of silence per strike. 5 by default, so 3 strikes take 15 minutes. |
| `googleChatWebhookUrl` | A Google Chat space webhook for escalations. Leave empty to skip it. |
| `accountSecurityUrl` | The page linked in the "No" steps. `https://myaccount.google.com/security` for Google accounts. |
| `alwaysTellSecurityFor` | Severities that reach security even after a Yes. `critical` by default. |
| `doNotAsk` | Addresses never to message, for example service accounts. |
| `timeZone` | The time zone for times in messages, for example `Europe/London`. |

## The alert it expects

Send JSON like this. Only the email is required; anything missing is left out of the message.

```json
{
  "id": "alert-1042",
  "title": "Sign-in from a new country",
  "userEmail": "jane.doe@example.com",
  "userName": "Jane Doe",
  "time": "2026-12-05T08:30:00Z",
  "location": { "city": "Frankfurt", "country": "Germany" },
  "ip": "203.0.113.24",
  "device": "Chrome on Windows",
  "source": "Google Workspace",
  "severity": "high"
}
```

| Field | Also read from |
| --- | --- |
| `userEmail` | `email`, `user.email`, `user` (a string), `userPrincipalName`, `upn`, `actor.email`, `username` |
| `userName` | `user.name`, `user.displayName`, `displayName`, `actor.name`; otherwise built from the email |
| `title` | `alertName`, `alert`, `event`, `eventName`, `name`, `rule`, `ruleName`, `summary` |
| `time` | `timestamp`, `eventTime`, `createdDateTime`, `created_at`, `date`; ISO text or epoch seconds or milliseconds |
| `location` | an object with `city`, `region` or `state`, `country` or `countryOrRegion`; or text; or `city` + `country` |
| `ip` | `ipAddress`, `ip_address`, `sourceIp`, `src_ip`, `clientIp` |
| `device` | `deviceName`, `userAgent`, `user_agent`, `app`, `application`, `client` |
| `severity` | `priority`, `risk`, `riskLevel` (critical, high, medium and low get coloured marks) |
| `id` | `alertId`, `alert_id`, `eventId`, `uid` |

Alert text is cleaned before it reaches Chat or email: Chat formatting, angle brackets and quotes are removed, and web addresses are defanged (`hxxps://`), so nothing in an alert becomes a clickable link.

## Limits worth knowing

- **Google Chat allows buttons only in messages sent by a Chat app.** Messages sent as a person, which is how this workflow posts, can only be text, so the answers are bold links. They open a one-line confirmation page.
- **A Yes from a taken-over account is still a Yes.** If an attacker controls the person's Google account, they can answer too. Put your most serious severities in `alwaysTellSecurityFor` so security always sees them.
- Anyone Google Chat can't reach is reported to security as "not asked", with Google's reason in the email.
- One alert per request. A JSON array is accepted, but only its first alert is asked about.
- What leaves your n8n: the question and strikes go to Google Chat, the emails to Gmail. Nothing else is sent anywhere.

## Want the whole pipeline built for you?

This template is one stage of a larger job. **Neureth Consultancy Services**, part of Neureth Technologies Private Limited, builds security automation end to end: from your alert sources, through enrichment, triage and the user check, to response and the record in your ticketing tool, with no manual hand-offs between stages. Everything runs inside your own n8n and Google Workspace, documented and handed over to your team.

- **Start with a free automation audit.** We map how your alerts flow today and rank what to automate by the hours it returns. No fee, nothing to sign, and the audit is yours to keep. The build it recommends is quoted.
- **Lifetime Free Maintenance Guarantee\*.** Defects in what we deliver are fixed at our cost, for as long as it runs as delivered. \*[Terms](https://www.neureth.com/services/terms#maintenance-guarantee)
- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
- **Follow our work:** [LinkedIn](https://www.linkedin.com/company/neureth-technologies) · [YouTube](https://www.youtube.com/@neureth)

## Files

- [`workflow.json`](workflow.json): the template
- [`sample-alert.json`](sample-alert.json): a made-up alert to send to the webhook
- [`images/`](images/): what the person and the security mailbox see, with made-up example.com data
