---
name: Cadastrar imóvel no Imoview
description: >-
  Use this when cadastrando casa/sobrado no Imoview a partir de anúncio +
  conferência SIGA/IPTU Santo André (fluxo ensinado por Breno).
---
# Cadastrar imóvel no Imoview (casa/sobrado)

Imoview login is two steps on `https://app.imoview.com.br/Login/LogOn`: email then **Continuar**, then password (company DONIZETE IMOVEIS pre-selected) then **Acessar sistema**. Ask the user for each step with an in-chat form (one form per step); never store or echo the password.

## Inputs
- Listing URL `{anuncio}`
- Owner `{cpf}` / `{nome}` / `{telefone?}` when provided
- Address: street, número, complemento, CEP
- Lot data (terreno, construção, testada/medidas, IPTU anual). If the user or the research agent already has these, use them and skip the pre-check.

## Pre-check: SIGA + carnê IPTU (only when lot data is missing)
Follow [Buscar S/Q/L no SIGA Santo André](sand-workflow:buscar-s-q-l-no-siga-santo-andr), then generate the carnê / capa:
1. SIGA for S/Q/L + Testada Principal
2. Carnê IPTU; if no lançamento, Capa IPTU
3. Collect IPTU anual, áreas, testada, proprietário

## Imoview rules
- After login go to `https://app.imoview.com.br/Imovel/Incluir` (or Alterar when completing an existing código)
- Address: paste CEP first and wait for autocomplete; then número / complemento. Região/sub-região may stay blank if the CEP lookup doesn't return them.
- **Dados principais** (casa/sobrado): Destinação Residencial; Finalidade Venda; Tipo Sobrado; Tipo complemento Casa; Local das chaves Proprietário; Identificador de chaves PROPRIETÁRIO; leave other fields in that block blank
- Enable **Aceita financiamento**; Placa/Faixa = Sem placa; leave exclusivo/ocupado/alugado/permuta/na planta off; permite animais only if the listing says so
- **Ponto de referência**: a well-known place very near the property
- Características internas + amenity toggles + Lazer + external toggles: fill/enable only what appears in `{anuncio}` (real labels: Armário cozinha, Armário banheiro, Box banheiro, Área serviço, Lavanderia, Varanda gourmet, Churrasqueira, Edícula)
- **Valores**: venda = listing price; comissão = 6%; IPTU anual from carnê/IPTU; IPTU mensal = anual ÷ 12; avaliação = venda × 0,90 rounded
- **Metragem**: área interna = construída; área lote/terreno = IPTU; M. frente = testada; M. fundo = fundos (or same testada); M. direito e M. esquerdo = laterais (or área terreno ÷ testada)
- **Vagas**: count from listing; Tipo de vaga always COBERTA; Total unidades always 1
- **Owner name**: use the name the user gives, even if the IPTU carnê shows another name.

## Title
`{Sobrado|Casa} à venda no {bairro} em Santo André`

Always write **à venda** and **à vista** with a crase. No crase only when "a venda" means the act of selling ("a venda foi fechada").

## Description
Write **3–4 short flowing paragraphs** that sound like a human realtor, not AI.

**Do:**
- Paragraph 1: internals in natural prose (layout, rooms, finish, feel), direct, no fluff
- Paragraph 2: outside, parking, yard/condo amenities in prose
- Paragraph 3: neighborhood with real nearby place names
- Paragraph 4: always the Donizete institutional close (verbatim below)

**Don't:**
- Semicolon or comma feature dumps
- Bullet-like stacks, headings, or numbered sections inside the ad text
- Generic AI filler ("excelente oportunidade para quem busca…", "ideal para famílias que valorizam…")

Institutional close (exact):

Com sede em Santo André, a Donizete Imóveis está presente em todo ABC há mais de 30 anos, ajudando pessoas a realizarem o sonho de conquistar o seu primeiro imóvel. Conheça nossa imobiliária, nós temos mais de cinco mil imóveis ativos cadastrados em nosso banco de dados e corretores profissionais especializados na região para te ajudar a encontrar o seu imóvel ideal.

## Relacionamentos
1. Unidade / Filial = **DONIZETE IMOVEIS**
2. Owner search: type the owner's **PHONE** (not the CPF) in the proprietário search field and wait ~3s. If someone appears, select that person. If nothing appears, click **+ Incluir pessoa** and create them with name, CPF and phone (phone needs a type; mobile numbers = Celular).
3. Porcentagem 100, then green **+**
4. Captador **BRENO LEARDINI** 100, then green **+**
5. The wizard advances with **Próximo**; click **Salvar** on the last step (Anotações). Confirmation: "Imóvel 'NNNNN' incluído com sucesso!"; new listings start as "Em moderação".

## Report
código, URL, S/Q/L (if looked up), IPTU used, venda vs avaliação, owner found (by phone) or created, fields left blank.
