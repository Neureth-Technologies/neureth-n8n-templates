# Sign-in alert desk: check the facts, ask in Google Chat, lock out takeovers

Most sign-in alerts are the person themselves: a trip, a new phone, a VPN. Asking them about every one wears them out, and asking them is unsafe when the account may already be taken over, because whoever holds the account can answer. This desk looks up the facts first, closes the alerts it recognises without bothering anyone, asks the person only when that helps, remembers every place they confirm, and gives your security team a one-click lock-out when the answer, the silence or the evidence says it wasn't them.

Import [`workflow.json`](workflow.json) into n8n, or get it from [the n8n template library](https://n8n.io/workflows/24985-triage-sign-in-alerts-with-abuseipdb-claude-google-chat-and-workspace/), where it was published on 18 Dec 2026. Tested on n8n 2.44.6. The canvas reads in eight numbered sections, and only one step, **Read the alert**, is code.

## What it adds to the template library

n8n's library has templates that enrich a login alert and notify a channel (#1993 *Suspicious Login Detection*, #19996 for Microsoft Entra ID). None of them asks the person and waits, learns from the answer, or ends with an approved lock-out. This one does all three, and ships with 12 labelled test alerts so you can score its routing in n8n's Evaluations before you trust it.

## What happens to each alert

1. **Take in the alert.** Any tool that can POST JSON sends one alert to the webhook. Google Workspace, Microsoft Entra ID and Okta field names are read as they come. A repeated alert ID is dropped. Alerts about people outside your domains are logged and posted to security, unasked.
2. **Gather the facts.** AbuseIPDB (abuse score, Tor, hosting network, country), the person's Google Workspace directory record (admin? 2-step verification?), the places they confirmed before, and their past alerts.
3. **Apply the rules, then ask Claude.** The rules set a route. Claude reads the facts, can pull the person's recent Google sign-ins and check other IPs, and may **raise** the route, never lower it. If Claude is unavailable, the rules decide.
4. **Route the case**, in its own run so it can wait for hours:

| Route | When | What happens |
| --- | --- | --- |
| **Close quietly** | A place (country and network) the person confirmed within `rememberDays`, a clean IP, not an admin | Logged. Nobody is disturbed. |
| **Ask them** | Anything else that the person could plausibly have done | A Google Chat direct message: "Was this you?" with Yes and No links, Claude's one-line description of what was seen, and a reminder in its thread after each silent wait. |
| **Straight to security** | A Tor exit node, an abuse score at or over `abuseLimit`, a severity in `straightToSecurityFor`, an admin from a new place, a "not me" in the last 14 days, someone on `doNotAsk`, or Claude found more (impossible travel, text in the alert aimed at the AI) | The person is not asked. The security space decides. |

5. **Security decides.** A No, no answer after the last strike, a failed ask, or a straight-to-security case posts a card to your security Chat space with the facts, the risk, Claude's evidence and why it's there. **Decide** opens a form: sign them out everywhere and force a new password, suspend the account, or no action, with a note. The workflow runs the lock-out through the Google Workspace Admin API.
6. **Learn their usual places.** A Yes from a clean network (abuse score under 25, not Tor) is remembered. The next alert from the same country and network closes quietly.
7. **Close the case.** Every case ends in the `signin_alerts` Data table and in the security space, with the answer and the action taken.
8. **Weekly report.** Every Monday at 9:00 the security space gets the week: alerts, how many closed quietly, answers, lock-outs, places learned, the median time to close an asked alert, and who had the most alerts.

## Setup

1. **Run "Run once to set up".** It creates three Data tables (`signin_alerts`, `signin_places`, `signin_test_alerts`) and loads the 12 test alerts. Then pick `signin_test_alerts` in **When running a test** and **Record the test result**.
2. **Google Chat (OAuth2).** In Google Cloud, turn on the Google Chat API. On its **Configuration** tab, give the app a name and an avatar, switch **Interactive features** off and set **Markup syntax** to **CHAT**. Create one credential with a shared security account and select it in every Chat step. That account must be a member of your security space.
3. **Google Workspace Admin (OAuth2).** Turn on the Admin SDK API in the same project. Create the credential as a super admin, switch on custom scopes, keep the defaults and add `https://www.googleapis.com/auth/admin.directory.user.security` (sign-out) and `https://www.googleapis.com/auth/admin.reports.audit.readonly` (recent sign-ins). Select it in **Look them up in the directory**, **Recent Google sign-ins**, **Sign them out everywhere**, **Force a new password** and **Suspend the account**.
4. **AbuseIPDB.** A free account checks 1,000 IPs a day. Create a **Header Auth** credential with the name `Key` and your API key as the value, and select it in **Check the IP on AbuseIPDB** and **Check another IP**.
5. **Anthropic.** Select your Anthropic credential in **Claude**. Each alert costs one Claude call with up to six tool steps.
6. **Webhook.** Add a Header Auth credential to **Sign-in alert comes in** and send that header from your alert tool.
7. **Settings and Report settings.** Fill in the values below. Your security space ID is the part after `/room/` in the space's address, written `spaces/…`.
8. **Answer links must be reachable** by the people you ask and by your security team. If your n8n sits behind a login, let `/webhook-waiting/` through.
9. **Score it**, then try it: run **When running a test** from the Evaluations tab, then put your own address in **Sample alert** and run **Try it with a sample alert**.

| Setting | What to put |
| --- | --- |
| `ourDomains` | Your email domains, comma-separated. Required: only people in these domains are handled. |
| `securitySpace` | The Google Chat space that decides on lock-outs, as `spaces/…`. |
| `securityTeamName` | The name people see in messages, for example `IT Security`. |
| `strikes`, `minutesBetweenStrikes` | Reminders before the question goes to security. 3 × 5 minutes by default. |
| `decisionHours` | How long the security form waits. 4 by default; after that the case stays open as "needs a decision". |
| `abuseLimit` | AbuseIPDB score (0–100) that sends an alert straight to security. 50 by default. |
| `rememberDays` | How long a confirmed place stays trusted. 90 by default. |
| `adminsGoToSecurity` | Admins from a new place go straight to security. On by default. Admins are never closed quietly. |
| `straightToSecurityFor` | Severities that skip the person. `critical` by default. |
| `doNotAsk` | Addresses never to message, for example executives or service accounts. Their alerts go to security. |
| `accountSecurityUrl` | The page linked in the "No" steps. `https://myaccount.google.com/security` for Google accounts. |
| `timeZone` | The time zone for times in messages, for example `Europe/London`. |

## Score it before you trust it

`test-alerts.json` holds 12 alerts, each with the facts the lookups would return and the route a security lead would pick: two usual places to close, three to ask, and seven for security, including impossible travel (a confirmed sign-in in Jaipur 35 minutes before one in São Paulo) and an alert whose device name tries to talk the AI into closing it. Test runs replace the lookup results with those facts and stop before anything is written or sent. n8n's **categorization** metric reports how many routes match.

## The alert it expects

Send JSON like this, or send Microsoft Entra ID risk detections, Okta System Log events or Google Workspace Alert Center alerts as they come. Only the email is required.

```json
{
  "id": "alert-1042",
  "title": "Sign-in from a new country",
  "userEmail": "jane.doe@example.com",
  "time": "2026-12-05T08:30:00Z",
  "location": { "city": "Frankfurt", "country": "DE" },
  "ip": "203.0.113.24",
  "device": "Chrome on Windows",
  "source": "Google Workspace",
  "severity": "medium"
}
```

| Field | Also read from |
| --- | --- |
| `userEmail` | `email`, `user.email`, `user` (a string), `userPrincipalName`, `upn`, `actor.email`, `actor.alternateId`, `data.email`, `username` |
| `userName` | `userDisplayName`, `user.name`, `user.displayName`, `displayName`, `actor.displayName`, `actor.name`; otherwise built from the email |
| `title` | `alertName`, `alert`, `displayMessage`, `riskEventType`, `event`, `eventName`, `type`, `name`, `rule`, `ruleName`, `summary` |
| `time` | `timestamp`, `eventTime`, `detectedDateTime`, `activityDateTime`, `createdDateTime`, `published`, `createTime`, `startTime`, `data.loginDetails.loginTime`, `created_at`, `date`; ISO text or epoch seconds or milliseconds |
| `location` | an object with `city`, `region` or `state`, `country`, `countryOrRegion` or `countryCode` (also `client.geographicalContext`); or text; or `city` + `country` |
| `ip` | `ipAddress`, `ip_address`, `sourceIp`, `src_ip`, `clientIp`, `client.ipAddress`, `data.loginDetails.ipAddress` |
| `device` | `deviceName`, `userAgent`, `user_agent`, `client.userAgent.rawUserAgent`, `app`, `application`, `client` (text) |
| `severity` | `priority`, `risk`, `riskLevel` |
| `id` | `alertId`, `alert_id`, `eventId`, `uid`, `uuid` |

Alert text is cleaned once, in **Read the alert**: Chat formatting, angle brackets, braces and quotes are removed and web addresses are defanged (`hxxps://`), so nothing in an alert becomes a link, formats a message or passes as an expression. Claude's own text is cleaned again before anyone sees it.

## Limits worth knowing

- **Google Chat allows buttons only in messages sent by a Chat app.** This workflow posts as a person, so the answers are links that open a short "Answer recorded" page. The security form opens in the browser.
- **A Yes is only as safe as the account.** That is why risky alerts skip the person, why only a Yes from a clean network is learned, and why places must be confirmed again after `rememberDays`.
- **Sign-out needs an extra Admin scope** (`admin.directory.user.security`). Without it, that step reports the failure in the case and the security space, and the case stays "needs a decision".
- A suspended user can't read Chat. Tell them another way.
- One alert per request. A JSON array is accepted, but only its first alert is handled.
- **Claude never learns who the alert is about.** Its prompt carries places, networks, times and devices, but no name or email address, and any address inside the alert's own text is masked.
- What leaves your n8n: the IP address to AbuseIPDB, the alert's facts (without the person) to Anthropic, messages to Google Chat, and Admin API calls to Google. Nothing else is sent anywhere.

## Want the whole pipeline built for you?

This template is one stage of a larger job. **Neureth Consultancy Services**, part of Neureth Technologies Private Limited, builds security automation end to end: from your alert sources, through enrichment, triage and the user check, to response and the record in your ticketing tool, with no manual hand-offs between stages. Everything runs inside your own n8n and Google Workspace, documented and handed over to your team.

- **Start with a free automation audit.** We map how your alerts flow today and rank what to automate by the hours it returns. No fee, nothing to sign, and the audit is yours to keep. The build it recommends is quoted.
- **Lifetime Free Maintenance Guarantee\*.** Defects in what we deliver are fixed at our cost, for as long as it runs as delivered. \*[Terms](https://www.neureth.com/services/terms#maintenance-guarantee)
- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
- **Follow our work:** [LinkedIn](https://www.linkedin.com/company/neureth-technologies) · [YouTube](https://www.youtube.com/@neureth)

## Files

- [`workflow.json`](workflow.json): the template
- [`test-alerts.json`](test-alerts.json): the 12 labelled test alerts that **Run once to set up** loads
