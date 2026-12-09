---
name: Buscar S/Q/L no SIGA Santo André
description: >-
  Use this when looking up lot measurements, owner name and IPTU for a Santo
  André address on SIGA ("siga iptu"). Lean flow, target under 1 minute: 3rd
  left-toolbar icon (#search_sql), read measurements off the map, then go
  straight to the IPTU Capa (fallback: Certidão de Valor Venal by S/Q/L when the
  IPTU site hangs); fixed report format for houses.
---
# SIGA + IPTU Santo André (fluxo enxuto)

Target: under 1 minute. Do ONLY these steps. No extra windows, re-checks, screenshots or detours. Public site, no login.

## Inputs
- `{logradouro}` street name (type it with the correct accents)
- `{numero}` house number

## Steps
1. Open `https://sigamapa.santoandre.sp.gov.br/` and dismiss **Plano Diretor** (green OK) if it appears.
2. Far-left toolbar, **3rd icon from the top** (magnifier with lines, `#search_sql`, opens **Busca por Classificação Fiscal**). Not the binoculars or the zoom icons.
3. Radio **Logradouro Oficial Santo André**, type the street with accents, then pick the official autocomplete.
4. **Selecione o número de porta**, pick `{numero}`. The label carries the Class Fiscal (S/Q/L). Click **Buscar**.
5. Read the lot measurements (**frente, fundos, lateral esquerda, lateral direita**) directly from the map image. Do NOT open the Detalhes window.
6. Open the IPTU Capa for that S/Q/L and the current year (`https://www.santoandre.sp.gov.br/PortalServico/SegundasVias/Iptu/IptuCapa.aspx`, or the Carnê `IptuCarne.aspx` first if needed). In ONE pass, read the owner's full name (Proprietário / Contribuinte responsável), address, bairro, CEP, área do terreno, área construída and imposto predial. Then stop.
7. **If the IPTU page hangs, keeps loading or shows "The operation has timed out"**: don't keep retrying other years. Go to `https://www.santoandre.sp.gov.br/PortalServico/Certidoes/ValorVenal.aspx`, enter the same S/Q/L (setor, quadra, lote) and read the same fields from that page.

## Report for a house (exactly this, nothing else)
Endereço: {Rua}, {número}, {Bairro}, Santo André, CEP {cep}
Terreno: {área} m², com {frente} m de frente, {fundos} m de fundos e {lat. esq.} m / {lat. dir.} m nas laterais
Construção: {área construída} m²
Imposto predial: R$ {anual} por ano (R$ {anual/12} por mês)
Proprietário: {nome completo}

## Notes
- Never invent measurements, names or values. If a field isn't visible, say it wasn't shown.
- Say which source the IPTU fields came from (Capa/Carnê or Valor Venal).
- Saving a PDF is not the deliverable.
