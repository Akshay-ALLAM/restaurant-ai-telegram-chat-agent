# Security Notes

This repository is sanitized for public GitHub sharing.

## Removed Or Redacted

- Telegram credential IDs
- Telegram webhook IDs
- Google Gemini credential IDs
- Google Sheets credential IDs
- Google Sheet document IDs
- Google Sheet tab IDs
- Gmail credential IDs
- Gmail recipient email
- n8n instance ID
- Private account details in screenshots

## Public Demo Data

The CSV files in `sample-data/` are test data for portfolio demonstration. Do not replace them with real customer data unless the repository is private and access controlled.

## Before Publishing Future Updates

Run a secret scan before every push:

```bash
gitleaks detect --source . --redact --verbose
```

Do not commit:

- `.env` files
- exported credentials
- API keys
- OAuth tokens
- live webhook URLs
- private Google Sheet IDs
- private Telegram bot IDs
- real customer emails or phone numbers

If a real secret is committed, revoke or rotate it first, then clean the repository history.
