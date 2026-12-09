---
name: Ranking de vendas por corretor no Imoview
description: >-
  Use this when asked for a ranking of vendas (or the vendas of a period) in
  Imoview by corretor, or how many properties are in proposta now; read-only,
  counts only visita → proposta → Vendido.
---
# Ranking de vendas por corretor no Imoview (somente leitura)

## Regra de venda
Uma venda só conta quando a ficha mostra, nesta ordem:
1. uma **visita** registrada;
2. uma **proposta** (proposta ou "RESERVA gerada");
3. a mudança de situação para **Vendido** (auditoria: "NEGÓCIO REALIZADO para proposta N").

Ficha que só foi desativada como vendida ("Desativado - Vendido"), sem proposta, não conta.

## Acesso
- Use a sessão do Imoview já aberta no navegador do usuário. Leia por XHR same-origin em uma aba que não esteja ativa.
- Não ative janela nem aba, não mude o foco e não faça login a partir de outra máquina, porque isso derruba a sessão.
- Nada pode ser salvo, alterado ou registrado.
- Se a sessão ou a máquina cair, pare e informe o que já foi feito.

## Armadilha conhecida
A pesquisa de imóveis (`/Imovel/FiltrarDetalhado`) **esconde as fichas vendidas por negócio**. Por isso, não use essa pesquisa para contar vendas.

As páginas de Detalhes, Histórico, Auditoria e Indicadores de cada código continuam abrindo. As telas Negócios e Contratos de venda exigem permissão de gerente.

## Passos
1. **Base de fichas.** Reaproveite a base anterior, se houver (por exemplo um CSV de vendidos do ano). Some a ela:
   - as fichas com situação Vendido ou Desativado-Vendido que a pesquisa mostra;
   - as fichas de venda disponíveis;
   - códigos de levantamentos anteriores e códigos vizinhos aos vendidos recentes.
2. **Conferência ficha a ficha.** Em cada ficha, leia:
   - **Auditoria:** "RESERVA gerada", "NEGÓCIO REALIZADO para proposta N", a data da mudança para Vendido e o valor de venda ("valor alterado de X para Y");
   - **Histórico:** as atividades de visita, com data e autor (o título traz o nome do lead);
   - **Indicadores:** número de visitas, propostas e negócios, com as datas.
3. **Aplicar a regra.** Confira a ordem visita → proposta → Vendido.
   - Credite a venda ao corretor da **última visita antes da proposta**.
   - O valor é o de venda que aparece na mudança de status. Na falta dele, use o valor da ficha e marque que foi esse.
4. **Separar os casos.**
   - **Válidas.**
   - **Excluídas:** registre o motivo (sem visita, sem proposta ou ordem errada).
   - **Ambíguas:**
     - visita datada no dia seguinte ao da proposta;
     - mais de uma proposta antes da venda;
     - proposta sem negócio e ficha desativada como vendida depois.
5. **Vendas novas.** As propostas são numeradas em sequência. Procure números acima do maior já conhecido.
   - Sem acesso a Negócios, a lista pode ficar incompleta. Diga isso no relatório.
   - Não faça varredura em massa de códigos sem autorização explícita do usuário.
6. **Em proposta agora.** Procure atendimentos na fase Proposta (pelos Indicadores e pelo Radar) e reservas ativas não vencidas.
7. **Entrega.**
   - Ranking por volume em R$, com número de vendas e a posição do usuário em destaque.
   - Totais e comparação com o levantamento anterior.
   - Lista das vendas do período pedido.
   - Excluídas, ambíguas e limitações de acesso.
   - Planilha xlsx com as abas Ranking, Vendas válidas e Excluídas.
