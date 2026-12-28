# AllEars.Vet

Connects Claude to [AllEars.Vet](https://allears.vet), the veterinary practice app that records consultations and turns them into medical records. With it, a veterinarian can look up and update their own patients, guardians, consultations, prescriptions, documents, reminders, agenda and finances by asking in plain language.

## What is inside

- **A remote MCP server**, `https://api.allears.vet/mcp/vet`, run by AllEars.Vet. You sign in with your AllEars.Vet account (OAuth) and choose which workspace the connection can see: your personal profile or one of your clinics.
- **Skills**: static guides on how the server's tools fit together (editing records, linking consultations, using ids and links, looking up the drug and breed reference).

The plugin runs no local code, hooks or commands. The only place it sends data is the server above, which uses other AI services for some tools (see below).

## Requirements

An AllEars.Vet account, on any plan (there is a free one).

## Examples

- "Which consultations did I have today?"
- "Summarize Thor's history and list his current medications."
- "Create a reminder for Luna's V10 booster on March 15."
- "How much did the clinic receive this month?"

## Good to know

- Finance tools only keep records in AllEars.Vet (a charge, a payment already received, a bill already paid). They never move money. If automatic invoicing is on in AllEars.Vet, a charge recorded as fully paid also issues its service invoice (NFS-e).
- Another AI model writes the text of medical records, prescriptions, documents and document templates created or changed through the connection: AllEars.Vet sends that request to OpenAI, with Anthropic as backup, through OpenRouter.
- Prescriptions are created as drafts. The veterinarian reviews and signs them in AllEars.Vet.
- Appointments and reminders can sync to your Google Calendar and send the guardian the automatic WhatsApp reminder, following your AllEars.Vet settings.
- Guardians' tax ids (CPF) are never sent through the connection.
- Clinical reference content supports the veterinarian and does not replace their judgment.
- Turn off editing and deleting, change the workspace or revoke access in AllEars.Vet, under Settings → Integrations.

## Help

Guide: https://allears.vet/en/help/chatgpt-e-claude · Support: support@allears.vet · Privacy: https://allears.vet/privacy/
