---
name: 'Captar casas QuintoAndar com número, Imoview e Notion'
description: >-
  Use when Breno asks to pick recent QuintoAndar houses for sale in Santo André
  (price floor, photo count or amenity filter such as churrasqueira), find the
  correct house number (facade or Street View), check Imoview, and add the new
  ones to the top of a Notion page while skipping ones already listed.
---
# Captar casas QuintoAndar com número, Imoview e Notion

Reusable flow for Santo André house capture lists. Run on the box computer (curl/Python + `__NEXT_DATA__`, box browser for Street View / Imoview / SIGA when needed). Do not use the user's Mac unless they explicitly ask.

## Inputs
- QuintoAndar source URL or filters (city, type `casa`, amenity such as churrasqueira, minimum price, minimum photos or "com legenda nas fotos")
- Notion page id/URL to update
- How many new options to insert at the top (default 50)
- Optional: Imoview check (venda, situação Todos)

## Steps

### 1. Existing items on Notion
Fetch the Notion page. Grep every `quintoandar.com.br/imovel/<id>` and save ids. Those are ignored (do not re-insert).

### 2. Gather candidates from QuintoAndar
Prefer reading server-rendered pages with curl/Python and `__NEXT_DATA__` (no login). Start from the given listing URL (e.g. `https://www.quintoandar.com.br/comprar/imovel/santo-andre-sp-brasil/casa/churrasqueira`) and/or neighborhood crawl scripts under shared QuintoAndar helpers.

Keep listings that are:
- city Santo André
- `casa` for sale
- price above the minimum (default R$ 900 mil)
- meet photo rules (count and/or legend/subtitle on photos)
- sort by most recent first (`firstPublicationDate` or highest id)

Write full sale URLs: `https://www.quintoandar.com.br/imovel/<id>/comprar/casa-...` (never the short `/imovel/<id>` rental form).

### 3. House number for each candidate (required)
For every candidate, find the correct house number before Notion/Imoview:

1. **Facade photo first:** extract listing photos from `__NEXT_DATA__`, zoom the facade shot and read the number on the building.
2. **If no number on the ad:** Google Maps Street View. Walk only a few meters forward and backward, rotate the camera, and zoom until the facade number is visible. Do **not** walk the whole street. If not found in a few meters, mark as no number and move on.

Record: street, number (or "sem número"), confidence notes.

### 4. Imoview check (when requested)
For houses with a confirmed number, search Imoview property list (`https://app.imoview.com.br/Imovel`):
- Finalidade: Venda
- Situação: Todos
- Filters: Endereço + Nº

Classify each as already registered (any status) or not registered. Do not create or edit Imoview records in this skill unless the user explicitly asks another agent/flow to cadastrar.

### 5. Notion insert
Insert **N new** options at the **top** of the page (skip ids already on the page). Group or label by status when useful (e.g. not in Imoview / already in Imoview / no number).

Line format (match existing page style):
`- [ ] {emoji?} **{Rua}, {número}** · {bairro} · R\$ {preço} · {area} m² · {q}q/{b}b/{v}v · [anúncio]({URL completa})`
Plus optional indented SIGA/IPTU block if that run collected it.

Heading example: `## Novos — DD/MM/AAAA`.

Use `notion-update-page` with `insert_content` at start, or a careful replace that preserves older sections below. Escape dollars as `R\$`.

### 6. Report
Short pt-BR report: how many inserted, date range (newest to Nth), how many skipped as already on Notion, how many with number found vs none, how many already in Imoview vs not, link to the page. Do not message other agents unless the user asked.

## Notes
- Comparing by street alone fails for houses; number is mandatory when possible.
- Street View: few meters each side only.
- Gallery/Imoview photo limits and Drive folders are out of scope unless a separate cadastrar/fotos job is requested.
- SIGA/IPTU for green/not-registered houses is a follow-on step, not required to insert the Notion list unless asked.
