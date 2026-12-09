# Free n8n workflow: inquiry form with Claude, Google Sheets and Gmail

A free n8n workflow to import. A web form collects customer inquiries. Claude summarizes each one, rates the urgency, picks a category and drafts a reply. Every inquiry is logged in Google Sheets, urgent ones get a separate email.

File: `inquiry-form-claude-sheets-gmail-en.json`

## What it does
1. **n8n Form Trigger**: name, email, optional phone, request.
2. **Settings**: your inbox and business name (placeholders, fill them in).
3. **Basic LLM Chain + Anthropic Chat Model + Structured Output Parser**: returns `summary` (max. 2 sentences), `urgency` (low / medium / high), `category` (quote request, support, complaint, appointment, other) and `suggestedReply`.
4. **Google Sheets**: one row per inquiry.
5. **If → Gmail**: urgency high sends an email marked `[URGENT]`, everything else a normal summary email.

Nothing is sent to the customer. The suggested reply is a draft for you to check.

## Requirements
- n8n (cloud or self-hosted, current version). Standard nodes only.
- Anthropic API key with some credit (set a monthly spending limit in the Anthropic console).
- Google account for Google Sheets and Gmail.

## Setup
1. In n8n: new workflow → "…" → **Import from File** → `inquiry-form-claude-sheets-gmail-en.json`.
2. Select your Anthropic, Google Sheets and Gmail credentials on the nodes with a warning.
3. In **Settings**, enter your inbox and business name.
4. Create a sheet with the headers `receivedAt, name, email, phone, request, summary, urgency, category, suggestedReply` and select it in **Log inquiry in Google Sheets**.
5. Test with "Test workflow", then activate. The form URL is in the form trigger (Production URL).

## Limits
- Validated with the n8n workflow SDK and imported. Not tested with live customer data.
- AI can misjudge urgency. Read the original text before you reply.
- Form content goes to n8n, Anthropic and Google. Mention this in your privacy policy.

## Simple version
`inquiry-form-ai-summary-en.json` (English) and `anfrage-formular-ki-zusammenfassung-de.json` (deutsche Prompts): form → Claude summary → one email. No Google Sheets.

## More workflows
Paid pack (19 EUR, one-time) with 5 workflows: email assistant (classifies Gmail, creates reply drafts, sends nothing automatically), website chatbot (answers only from your company info), invoice PDF to Google Sheets (with net + tax = gross check), inquiry form, error alert.

- English: https://whop.com/wealthwise-coaching-courses-7899/5-ready-made-n8n-workflows-for-the-office-import-and-run/
- Deutsch: https://whop.com/wealthwise-coaching-courses-7899/5-fertige-n8n-workflows-furs-buro-deutsch-zum-importieren/

## License
MIT. Use and change it freely.
