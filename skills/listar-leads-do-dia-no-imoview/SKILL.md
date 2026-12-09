---
name: Listar leads do dia no Imoview
description: >-
  Use this when the user asks for today's (or a given day's) leads/atendimentos
  in Imoview, or which leads received today still have no contact.
---
# Listar leads do dia no Imoview

Assumes the browser is signed in to Imoview (https://app.imoview.com.br). Read-only: never change status, phase, interactions or assignments.

## Inputs
- {data}: day to list (default: today, format dd/mm/aaaa)
- {finalidade}: Venda (default) or Aluguel

## Steps
1. Open https://app.imoview.com.br/Atendimento (Listagem de atendimentos).
2. In **Filtros**: Unidade = Todas; Finalidade = {finalidade}; Situação = **Em atendimento**; Data **De** = {data} (leave "até" empty). Leave the other filters empty.
3. Click **Pesquisar** and scroll down to the results ("Exibindo 1 até N de N linhas").
4. For each card, read: Atendimento code, lead name, phone, e-mail, Fase atendimento, Mídia de origem, corretor, profile line (tipo, bairro, faixa de valor, quartos, vagas) and the Carrinho/Visitas/Proposta counters.
5. If the user wants to know who still has no contact: open https://app.imoview.com.br/Atendimento/Detalhes/{codigo} for each lead and check the field **1ª resposta** and the **Interações passadas** timeline. A lead with "1ª resposta" = "-" and only automatic interactions (IMOVIEW ROBÔ / portal) is **sem contato**. Fase "Pré-atendimento" is a strong hint of no contact.

## Report
One block per lead with the fields above, the verdict (contatado / sem contato), total count, and suggested next action for leads without contact.
