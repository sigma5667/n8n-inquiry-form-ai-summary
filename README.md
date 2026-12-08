# Free n8n workflow: inquiry form with AI summary (Claude)

A free n8n workflow to import. A web form collects customer inquiries, Claude summarizes each request in 2 sentences and rates the urgency (low / medium / high), and you get an email.

German version included (`anfrage-formular-ki-zusammenfassung-de.json`, deutsche Prompts).

## What it does
1. **n8n Form Trigger** – form with name, email or phone, request.
2. **Basic LLM Chain + Anthropic Chat Model** – summary in max. 2 sentences plus urgency.
3. **Gmail** – email to you with the summary, the contact and the original text.

## Requirements
- n8n (cloud or self-hosted, current version). Standard nodes only.
- Anthropic API key with some credit (set a monthly spending limit in the Anthropic console).
- Gmail account.

## Setup
1. In n8n: new workflow → "…" → **Import from File** → `inquiry-form-ai-summary-en.json`.
2. Select your Anthropic and Gmail credentials on the nodes with a warning.
3. In "Email to you" replace `YOUR-ADDRESS@example.com` with your address.
4. Test with "Test workflow", then activate. The form URL is in the form trigger (Production URL).

## Limits
- AI can misjudge urgency. Read the original text before you reply.
- Form content goes to n8n, Anthropic and Google. Mention this in your privacy policy.

## More workflows
This is 1 of 5 workflows in a paid pack (19 EUR, one-time): email assistant (classifies Gmail, creates reply drafts, sends nothing automatically), website chatbot (answers only from your company info), invoice PDF to Google Sheets (with net + tax = gross check), inquiry form, error alert.

- English: https://whop.com/wealthwise-coaching-courses-7899/5-ready-made-n8n-workflows-for-the-office-import-and-run/
- Deutsch: https://whop.com/wealthwise-coaching-courses-7899/5-fertige-n8n-workflows-furs-buro-deutsch-zum-importieren/

## License
MIT. Use and change it freely.
