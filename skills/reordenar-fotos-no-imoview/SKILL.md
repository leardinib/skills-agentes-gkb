---
name: Reordenar fotos no Imoview
description: >-
  Use this when reordering property photos in Imoview Gerenciar fotos by
  click-and-drag. If the photos came from a numbered Drive folder (ad order),
  follow the numbers 1..N; otherwise sala → cozinha → quartos → banheiros →
  demais. Always click Salvar alterações (gallery limit 60 photos).
---
# Reordenar fotos no Imoview

Assumes signed in to Imoview CRM in Chrome.

## Inputs
- Property code `{codigo}` (or the Gerenciar fotos URL)
- Order source:
  - **Preferred:** if the photos were saved to a Drive folder numbered 1..N in the original ad order, use exactly that numeric order (1 first, N last). Do not regroup by room.
  - **Fallback** (no numbered source): sala → cozinha → quartos → banheiros → demais áreas (fachada/área comum, corredor, área de serviço etc. por último).

## Steps
1. Open `https://app.imoview.com.br/Imovel/GerenciarFotos/{codigo}` (or use the tab the user already left open).
2. Count the photos in **Fotos galeria**. The gallery only saves with **60 photos or fewer** (error: "Quantidade de fotos ultrapassou o limite permitido! (60 fotos)"). If there are more than 60, tell the user before reordering; never delete photos unless they ask. If they say just reorder and they will cut later, reorder anyway and warn that the order only persists once they trim to 60 and click Salvar on the same page without reloading.
3. Match each thumbnail to its source number/room (compare with the Drive folder images or file names).
4. Reorder by **click-and-drag on the whole photo card** (no separate handle). Zooming the browser out helps see more thumbs per row.
5. Click green **Salvar alterações** (order does not auto-save). Wait for the save overlay; the page may redirect to Detalhes.

## Notes
- Do not delete photos or write captions unless asked.
- If the save fails, the new order exists only in the open page; reloading loses it.

## Report
`{codigo}`, photo count, order source used (numeric 1..N or room order), whether Salvar alterações succeeded, and any limit issue.
