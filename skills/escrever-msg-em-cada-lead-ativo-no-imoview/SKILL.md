---
name: Escrever MSG em cada lead ativo no Imoview
description: >-
  Use this when Breno asks to write/register "MSG" (or another short text) as an
  interaction on each active lead (atendimento) in Imoview.
---
# Escrever MSG em cada lead ativo no Imoview

Learned from Breno's demonstration (28/09/2026). Assumes the box browser is signed in to Imoview as Breno Leardini. Run via a computerUse subagent. Breno asking for the batch counts as approval for exactly that batch (text + set of leads).

## Inputs
- {texto}: interaction text (default `MSG`)
- {data}: today's date dd/mm/aaaa, used to skip leads that already have {texto}
- optional expected count (e.g., "81 faltantes") — use as sanity check

## Steps
1. Open https://app.imoview.com.br/Atendimento (Listagem de atendimentos). Filters: Situação = Em atendimento, Unidade = Todas, no date filters. Click **Pesquisar** and read the total ("Exibindo 1 até N de N linhas"); page through all results.
2. For each lead, open https://app.imoview.com.br/Atendimento/Detalhes/{codigo}.
3. Scroll to **Interações** > tab **Interações passadas**. Check the timeline: if there is already a {texto} interaction (any case) dated {data}, skip.
4. Click in the **Nova interação** rich-text editor, type {texto}.
5. Click the green **+ Nova interação** button (below the thermometer circles). Do not touch the thermometer, phase, status or assignee.
6. Confirm the new interaction "Breno Leardini criou interação: {texto}" appears at the top of the timeline. Close the tab / go to the next lead.

## Stop rules
- If the number of leads needing {texto} is far from the expected count, stop and report before writing.
- If any popup would send a message to the client (WhatsApp/e-mail/SMS), stop and report.
- Never write twice on the same lead on the same day.

## Report
Filters and total listed; codes + names where written; codes skipped (already had it); failures.
