# n8n workflow templates

Workflow templates for [n8n](https://n8n.io), built and tested by Neureth Consultancy, a service of Neureth Technologies Private Limited. Every template here is free to import today. Two are already in the n8n template library, on [our creator page](https://n8n.io/creators/neureth-technologies/): the [AI phishing report desk](https://n8n.io/workflows/24617-triage-staff-reported-phishing-with-gmail-claude-virustotal-and-urlscanio/) and the [sign-in alert desk](https://n8n.io/workflows/24985-triage-sign-in-alerts-with-abuseipdb-claude-google-chat-and-workspace/). We're adding the others one at a time, as n8n reviews each one.

## What's here

| Folder | Templates about |
| --- | --- |
| [`security/`](security/) | Security operations: a [sign-in alert desk](security/signin-alert-desk/), an [AI phishing report desk](security/phishing-report-desk/), [phishing triage for Gmail](security/phishing-email-triage/) and a ["Was this you?" check in Google Chat](security/was-this-you-check/) |
| [`odoo/`](odoo/) | Odoo workflows: [website form to Odoo CRM lead, without duplicates](odoo/website-form-to-odoo-lead/) |

Each template folder holds:

- the workflow JSON, ready to import
- a short README with the setup steps and the n8n version it was tested on
- made-up sample input for testing

No real data, credentials or account IDs are stored here.

## Use a template

1. In n8n, create a new workflow and import the JSON file (or paste its contents onto the canvas).
2. Read the yellow sticky note in the top-left corner. It lists the credentials and values to set.
3. Run it once with the sample input before you switch it on.

## Licence

MIT. See [LICENSE](LICENSE).

## Contact

Want a workflow like these built end to end by Neureth Consultancy Services for your own stack, in your own cloud account, with no manual hand-offs between stages? It starts with a free automation audit; the build is quoted, and what we deliver carries our Lifetime Free Maintenance Guarantee\* (\*[terms](https://www.neureth.com/services/terms#maintenance-guarantee)).

- **Book the free audit (45 minutes):** [portal.neureth.com/book/free-audit](https://portal.neureth.com/book/free-audit?from=github)
- **Or write to us:** [www.neureth.com/contact](https://www.neureth.com/contact). We reply within one business day.
- **Follow our work:** [LinkedIn](https://www.linkedin.com/company/neureth-technologies) · [YouTube](https://www.youtube.com/@neureth)
