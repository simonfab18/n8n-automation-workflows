# n8n Automation Workflows

A collection of production-ready [n8n](https://n8n.io) workflow exports for CRM, lead generation, e-commerce recovery, and customer support automation.

## Workflows

| File | Description |
|------|-------------|
| `workflows/real-estate-crm-lead-qualification-booking.json` | AI-powered real estate CRM with lead validation, qualification, and booking automation |
| `workflows/b2b-lead-scraping-contact-enrichment-ai-outreach.json` | B2B lead scraping, contact enrichment, and AI-driven outreach |
| `workflows/shopify-abandoned-checkout-recovery.json` | Shopify abandoned checkout recovery automation |
| `workflows/hubspot-crm-lead-capture-qualification.json` | HubSpot CRM lead capture and AI qualification |
| `workflows/ai-customer-support-triage-response.json` | AI customer support triage and automated response system |

## Import into n8n

1. Open your n8n instance.
2. Go to **Workflows** → **Import from File**.
3. Select the JSON file you want to use.
4. Configure credentials and environment variables referenced in the workflow before activating.

## Notes

- These files are n8n workflow exports. Node credentials are not included and must be set up in your n8n instance after import.
- Review each workflow for required integrations (HubSpot, Shopify, email, AI providers, etc.) before enabling in production.
