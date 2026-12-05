# Website form to Odoo CRM lead, without duplicates

Every website enquiry becomes a clean lead in Odoo, with the right team and owner, a follow-up To-Do and a Google Chat message, within a few seconds. Someone who writes again lands on their open lead instead of creating a duplicate, and spam never reaches your CRM.

Import [`workflow.json`](workflow.json) into n8n. Tested on n8n 2.44.6 with Odoo 20.

![The owner's direct message in Google Chat](images/chat-dm-new.png)

## What happens to each enquiry

1. **Your form posts to the webhook**, as JSON or a plain HTML form. Field names are matched for you: `email`, `your-email`, `Work email`, `fields[email][value]` (Elementor), Webflow's `data` object and Tally's label/value pairs all work. Anything else the visitor typed is kept on the lead.
2. **Spam is dropped quietly**: a hidden honeypot field, forms sent faster than a person could fill them in, messages full of links, floods from one browser, and the same message sent twice in 30 minutes. Bots get the same "thank you" as people, so they learn nothing.
3. **The visitor gets an answer at once**, before Odoo is touched: JSON for forms that post with JavaScript, a 303 redirect to your thank-you page for plain HTML forms, or a short page.
4. **Odoo is checked by email.**
   - An **open lead** from the same person gets the new message as a note, plus a To-Do. No duplicate.
   - A **contact** with the same email is named on the lead, but not linked: form emails aren't verified, and a linked lead would copy the form's phone onto the contact.
   - Otherwise a **new lead** is created with the message, page, campaign (UTM) details, tags and source.
5. **Team and owner** come from your routes, matched on keywords in the topic. The owner gets a **To-Do**, due in business days (Monday to Friday, in your time zone).
6. **Google Chat**: the owner gets a direct message with the details. Your team space gets a short post that @mentions them and holds no contact details.
7. **If Odoo can't be reached**, the owner still gets the enquiry in Chat. With nobody to tell, the run fails, so it shows in n8n and your error workflow.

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

1. **Odoo API key.** In Odoo, open your avatar → My Preferences → Account Security → New API Key. Connect it in the ten Odoo steps (credential type **Odoo API (API Key)**: your Odoo address, the database name, the key). This uses Odoo's JSON-2 API, Odoo 19 or later; on Odoo Online it needs the Custom plan. On Odoo 14–18, switch the Odoo steps to **Username & Password** (not tested here).
2. **Google Chat (OAuth2).** In Google Cloud, turn on the Google Chat API and, on its Configuration tab, set **Markup syntax** to **CHAT**. Connect the same credential in **Open a chat with the owner**, **Send the owner a DM**, **Find the owner in the space** and **Post in the team space**. Messages come from the account you sign in with; use a shared sales account. That account must be a member of the team space.
3. **Settings:** fill in the values below. Set an owner: they get unrouted leads and the "Odoo unreachable" messages.
4. Run **Try it with a sample enquiry**, check the lead in Odoo and the messages in Chat, then publish and point your form at the webhook's production URL.

| Setting | What to put |
| --- | --- |
| `odooUrl` | Your Odoo address, for the "Open in Odoo" links, for example `https://acme.odoo.com`. |
| `defaultTeam` | The sales team for enquiries no route matches, as named in Odoo (CRM → Configuration → Sales Teams). |
| `defaultOwnerLogin` | The Odoo login or email of the person who owns unrouted leads. |
| `routes` | One route per line or `;`: `keywords => Team => owner login or email => tags`. Keywords are comma-separated and match the start of a word in the topic (or the message, if the form has no topic). Owner and tags are optional; a route without an owner goes to the team's leader. Example: `support, bug => Support => sue@acme.com => Support request` |
| `tags` | Tags every lead gets, comma-separated. They must already exist in Odoo. Visitors can never pick tags. |
| `sourceName` | A UTM source to set, such as `Website`. Create it in Odoo first; leave empty to skip. |
| `leadType` | `lead`, `opportunity`, or empty to let Odoo decide (it uses leads when the Leads setting is on). |
| `followUpBusinessDays` | Business days until the To-Do is due. 1 by default. |
| `followUpSummary` | The To-Do's title. |
| `timeZone` | Your time zone, for due dates and times, for example `Europe/London`. |
| `dmTheOwner` | Send the owner a direct message. On by default. |
| `googleChatSpace` | The team space, as `spaces/AAAA…` (the part after `/chat/` in the space's address, with `spaces/` in front). Empty to skip. |
| `thankYouUrl` | Where plain HTML forms go after sending. Empty to show a short "Thank you" page. |
| `honeypotField` | The name of a hidden field your form includes and people never fill in. `fax_number` by default. |
| `minSecondsToFill` | If the form sends `started_at` (the time the page loaded), sends faster than this are spam. |
| `maxLinksInMessage` | More links than this in the message is spam. |
| `maxPerHourPerIp` | Most enquiries per hour from one browser address (IPv6 is counted per /64 network). Posts relayed by a form service from its own server aren't counted. |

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

- Nothing is installed in Odoo, and no custom code runs there. Lookups find users, teams, tags, sources and the To-Do type by name, so no ids are hard-coded.
- Remembering repeated sends and floods works only in published runs. A repeat sent before the first run finishes can still make two leads, so disable your form's button after the first click.
- If two copies of this workflow are published, change the webhook path in one of them.
- Your Odoo automation rules still run on the new leads, as they would for any lead.

## Want the whole pipeline in sync?

This template handles one step. For complete orchestration, with forms, Odoo, Chat, email and follow-ups kept in sync and no manual hand-offs between stages, book a free automation audit with Neureth Consultancy Services, part of Neureth Technologies Private Limited. The build is quoted, and once it's delivered it carries our Lifetime Free Maintenance Guarantee\*: defects fixed at our cost for as long as it runs as delivered (\*[terms](https://www.neureth.com/services/terms#maintenance-guarantee)).

- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
- **Follow our work:** [LinkedIn](https://www.linkedin.com/company/neureth-technologies) · [YouTube](https://www.youtube.com/@neureth)

## Licence

MIT. See [LICENSE](../../LICENSE).
