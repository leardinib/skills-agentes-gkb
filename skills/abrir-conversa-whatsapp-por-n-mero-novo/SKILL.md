---
name: Abrir conversa WhatsApp por número novo
description: >-
  Use this when starting a WhatsApp Web (Business) chat with a phone number that
  is not already in chats/contacts — main search finds nothing; open Nova
  conversa instead.
---
# Abrir conversa WhatsApp por número novo

Assumes signed in to **WhatsApp Web / WhatsApp Business** at `https://web.whatsapp.com`. Read or send only what the user asked; confirm with the user before sending any message.

## Inputs
- `{telefone}`: Brazilian mobile number (with or without `+55` / DDD). Example shapes: `+55 11 99948-4811`, `11999484811`, `99948-4811`.

## Normalize the number
1. Keep digits only, then rebuild:
   - If it starts with `55` and has 12–13 digits → country `+55`, DDD = next 2 digits, local = rest.
   - If it has 10–11 digits → assume Brazil DDD+local (no country prefix typed).
2. Build:
   - `{completo}` = `+55 {DDD} {local with hyphen before last 4}` (e.g. `+55 11 99948-4811`)
   - `{local}` = local part only, **without** `+55` and **without** DDD (e.g. `99948-4811`)

## Steps
1. Open `https://web.whatsapp.com` (WhatsApp Business is fine).
2. In the **main** chat-list search (“Pesquisar ou começar uma nova conversa”), try `{completo}` first.
3. If the result is **“Nenhuma conversa, contato ou mensagem encontrada”** (or only unrelated chats), do **not** keep typing only in that bar — it only searches existing chats/saved contacts.
4. Copy `{local}` (local number without country/DDD).
5. Click the **Nova conversa** icon (square with pencil) at the top of the left panel.
6. In the Nova conversa search (“Pesquisar nome, número ou @nomedeusuário”), paste `{local}`.
7. Under **“Não está na sua lista de contatos”**, click the row that shows `{completo}` (or the matching `+55 …` result).
8. The empty chat opens on the right, ready for messages.

## Notes
- Pasting the full `+55 …` into Nova conversa often also works; the demo used `{local}` after the main search failed.
- If Nova conversa still finds nothing, the number may be invalid or not on WhatsApp — report that and stop.
- **Sending messages is confirm-with-the-user-first** unless they already approved the exact text and recipients.

## Report
Whether the chat opened, which form of the number worked (`{completo}` vs `{local}`), and if send was requested: confirmation that messages went out (do not invent delivery).
