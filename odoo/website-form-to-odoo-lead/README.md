# Website form to Odoo CRM lead, without duplicates

Every website enquiry becomes a clean lead in Odoo, with the right team and owner, a follow-up To-Do and a Google Chat message, within a few seconds. Someone who writes again lands on their open lead instead of creating a duplicate, and spam never reaches your CRM.

Import [`workflow.json`](workflow.json) into n8n. Tested on n8n 2.44.6 with Odoo 20.

![The owner's direct message in Google Chat](images/chat-dm-new.png)

## What happens to each enquiry

The canvas has five numbered sections, one per stage.

1. **Take in the form.** Your form posts to the webhook, as JSON or a plain HTML form. Field names are matched for you: `email`, `your-email`, `Work email`, `fields[email][value]` (Elementor), Webflow's `data` object and Tally's label/value pairs all work. Anything else the visitor typed is kept on the lead. The visitor gets an answer at once, before Odoo is touched: JSON for forms that post with JavaScript, a 303 redirect to your thank-you page for plain HTML forms, or a short page. A bad email address gets a 400 and a clear message.
2. **Screen out spam.** A hidden honeypot field, forms sent faster than a person could fill them in, messages full of links, floods from one browser and the same message sent twice in 30 minutes are all dropped quietly. Bots get the same "thank you" as people, so they learn nothing. Recent sends are remembered in an n8n Data table as hashes only, never as emails or messages.
3. **Pick the team and owner.** Keywords in the topic (or the message, if the form has no topic) choose a route: Support, Partners or everything else. Each route names an Odoo sales team and, optionally, an owner and tags. Without an owner, the team's leader gets the lead.
4. **Save it in Odoo.** If the same email has an open lead, the new message goes on it as a note. Otherwise a new lead is created with the message, page, campaign (UTM) details and tags. The owner gets a **To-Do**, due in business days (Monday to Friday, in your time zone).
5. **Tell the owner in Google Chat.** The owner gets a direct message with the details. Your team space gets a short post that @mentions them and holds no contact details. If Odoo can't be reached, the owner still gets the enquiry in Chat. With nobody to tell, the run fails, so it shows in n8n and your error workflow.

## What people see in Google Chat

| New lead (owner's DM) | New lead (team space) |
| --- | --- |
| ![New lead DM](images/chat-dm-new.png) | ![New lead in the space](images/chat-space-new.png) |
| **They wrote again (owner's DM)** | **They wrote again (team space)** |
| ![Repeat DM](images/chat-dm-repeat.png) | ![Repeat in the space](images/chat-space-repeat.png) |
| **Odoo unreachable (owner's DM)** | **Odoo unreachable (team space)** |
| ![Not saved DM](images/chat-dm-not-saved.png) | ![Not saved in the space](images/chat-space-not-saved.png) |

The space shows the company, or "Someone at Acme" from a business email, or "A website visitor". Web addresses the visitor typed are shown but not clickable, so a form can't plant a link in front of your team.

## Setup

1. **Data table.** Run **Run once to set up**. It creates the `form_recent_sends` table the spam checks use, and does nothing if the table already exists.
2. **Odoo API key.** In Odoo, open your avatar → My Preferences → Account Security → New API Key. Connect it in the Odoo steps (credential type **Odoo API (API Key)**: your Odoo address, the database name, the key). This uses Odoo's JSON-2 API, so it needs Odoo 19 or later; on Odoo Online it needs the Custom plan.
3. **Google Chat (OAuth2).** In Google Cloud, turn on the Google Chat API and, on its Configuration tab, set **Markup syntax** to **CHAT**. Connect the credential in **Open a chat with the owner**, **Send the owner a DM**, **Find the owner in the space** and **Post in the team space**. Messages come from the account you sign in with, so use a shared sales account, and make it a member of the team space.
4. **Settings and routes.** Fill in **Settings** (below), and in **Support route**, **Partners route** and **Everything else** put your own Odoo sales team names. To change which words pick a route, edit the rules in **Which team?**.
5. **Try it.** Run **Try it with a sample enquiry**, then check the lead in Odoo and the messages in Chat.
6. **Go live.** Publish the workflow and point your form at the webhook's production URL.

| Setting | What to put |
| --- | --- |
| `odooUrl` | Your Odoo address, for the "Open in Odoo" links, for example `https://acme.odoo.com`. |
| `tags` | Tags every lead gets, comma-separated. They must already exist in Odoo. Visitors can never pick tags. |
| `followUpBusinessDays` | Business days until the To-Do is due. 1 by default. |
| `followUpSummary` | The To-Do's title. |
| `timeZone` | Your time zone, for due dates and times, for example `Europe/London`. |
| `googleChatSpace` | The team space, as `spaces/AAAA…` (the part after `/chat/` in the space's address, with `spaces/` in front). Empty to skip the space post. |
| `fallbackOwnerEmail` | Who gets the Chat message when a route's team has no leader and no owner is set. |
| `thankYouUrl` | Where plain HTML forms go after sending. Empty to show a short "Thank you" page. |
| `honeypotField` | The name of a hidden field your form includes and people never fill in. `fax_number` by default. |
| `minSecondsToFill` | If the form sends `started_at` (the time the page loaded), sends faster than this are spam. 3 by default. |
| `maxLinksInMessage` | More links than this in the message is spam. 3 by default. |
| `maxPerHourPerIp` | Most enquiries per hour from one browser address (IPv6 is counted per /64 network). Posts relayed by a form service from its own server aren't counted. 10 by default. |

Each route step holds three fields: `team` (the sales team's name in Odoo), `owner` (an Odoo login or email; empty means the team's leader) and `tags` (extra tags for that route).

## Adding it to your form

Point the form's action at the webhook's production URL, `POST`. Add the honeypot and, optionally, the start time:

```html
<form action="https://your-n8n.example.com/webhook/website-enquiry" method="post">
  <input name="name" required> <input name="email" type="email" required>
  <input name="company"> <input name="phone">
  <select name="topic"><option>Pricing</option><option>Support</option></select>
  <textarea name="message"></textarea>
  <input name="fax_number" tabindex="-1" autocomplete="off" style="position:absolute;left:-9999px" aria-hidden="true">
  <input name="started_at" type="hidden" id="started_at">
  <button>Send</button>
</form>
<script>document.getElementById('started_at').value = Date.now();</script>
```

Form services that post JSON (Webflow, Tally, Typeform, Elementor webhooks) can use the same URL. [`sample-enquiry.json`](sample-enquiry.json) shows the fields read.

## Good to know

- Nothing is installed in Odoo, and no custom code runs there. Teams, users, tags and the To-Do type are found by name, so no ids are hard-coded.
- A lead is never linked to an existing contact: form emails aren't verified, and a linked lead would copy the form's phone onto the contact.
- Repeats are caught for 30 minutes. A repeat sent before the first run finishes can still make a second lead, so disable your form's button after the first click.
- If two copies of this workflow are published, change the webhook path in one of them.
- Your Odoo automation rules still run on the new leads, as they would for any lead.

## Want the whole pipeline in sync?

This template handles one step. For complete orchestration, with forms, Odoo, Chat, email and follow-ups kept in sync and no manual hand-offs between stages, book a free automation audit with Neureth Consultancy Services, part of Neureth Technologies Private Limited. The build is quoted, and once it's delivered it carries our Lifetime Free Maintenance Guarantee\*: defects fixed at our cost for as long as it runs as delivered (\*[terms](https://www.neureth.com/services/terms#maintenance-guarantee)).

- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
- **Follow our work:** [LinkedIn](https://www.linkedin.com/company/neureth-technologies) · [YouTube](https://www.youtube.com/@neureth)

## Licence

MIT. See [LICENSE](../../LICENSE).
