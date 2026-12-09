---
name: Captar casas recentes do QuintoAndar no Notion
description: >-
  Use this when asked to pick the N most recent QuintoAndar houses for sale in a
  city (above a price, with more than X photos), skip the ones already on a
  Notion page, and add them to the top of that page.
---
# Captar casas recentes do QuintoAndar no Notion

Don't page through the site's "Mais recentes" list in a browser. That list mixes in nearby cities, and browser agents stall around page 12. Read QuintoAndar's server-rendered pages directly with curl or Python. They carry `__NEXT_DATA__` JSON, and no login is needed.

Helper scripts and seed pages are in `/home/box/agent-data/shared-scripts/quintoandar/`. Copy them to a fresh `/workspace/<pasta>` and run from there. They are set up for Santo André, `casa`, R$ 900k+. Change the city slug, the type and the price range in the URLs if the request is different.

## Inputs
- city (slug such as `santo-andre`, city name such as `Santo André`), property type (`casa`), minimum price, minimum photo count, how many (N)
- Notion page id of the target list

## Steps
1. **Existing items.** Fetch the Notion page with `notion-fetch` (write_to_file), grep every `quintoandar.com.br/imovel/<id>` and save the ids to `existing.txt`.
2. **Gather candidates.** Run `crawl.py`. It fetches `https://www.quintoandar.com.br/comprar/imovel/<bairro>-<city>-sp-brasil/<tipo>/de-<min>-a-20000000-venda` for every neighborhood it finds, starting from seeds and following footer links. It keeps listings whose `address.city` is the target city and that are `forSale`, and writes `sa_ids.json`, which maps id to price. Then run `crawl2.py`, which adds `?pagina=2..5` per neighborhood for more coverage. Expect about 900 ids in roughly 1.5 minutes.
3. **Candidates.** Keep price ≥ minimum and ids not in `existing.txt`. Sort by id, highest first (higher id means newer), and write the top ~350 to `ids.txt`.
4. **Details and ranking.** Run `proc.py`. It opens `https://www.quintoandar.com.br/imovel/<id>/comprar`, which redirects to the full sale URL. It reads `houseInfo` (city, salePrice, number of photos, area, rooms, IPTU, suites, amenities marked SIM, `listings[].firstPublicationDate`). It filters city, price and more than X photos, sorts by `firstPublicationDate` newest first, and writes the top N lines to `lines.txt`. It takes about 3–4 minutes.
5. **Line format** (same as the existing Notion lists):
   `- [ ] {Rua}, {Bairro}, {Cidade} · CEP {cep} · R\$ {preço} · {área} m² · {q}q/{b}b/{v}v · IPTU R\$ {iptu} · {n} fotos · {destaques} · [Casa à venda – {Rua}]({URL completa de venda})`
   Always use the full sale URL (`/imovel/<id>/comprar/casa-...`). The short `/imovel/<id>` link opens the rental page.
6. **Notion.** Put the heading `## Novos — DD/MM/AAAA` above the lines and insert at the top with `notion-update-page`, `insert_content`, position `start`, passing the file as `$file:/path/notion.md`.
7. **Report.** Give the count inserted, the date range (newest to the Nth), and a link to the page.

## Notes
- Check that there are no duplicate ids and no other cities before inserting.
- If a listing page fails to load, skip it; there are plenty of candidates.
