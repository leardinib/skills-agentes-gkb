---
name: Pedir placa no Imoview
description: >-
  Use this when Breno asks to pedir/solicitar placa (VENDE) no Imoview for a
  property whose owner authorized the placa: registers a 'Coment.' activity for
  Simone to schedule the installation.
---
# Pedir placa no Imoview

Registrar no imóvel uma atividade avisando que a placa foi autorizada, para a Simone agendar com o plaqueiro.

## Passos
1. Abrir o imóvel pela referência: `https://app.imoview.com.br/Imovel/Detalhes/<código>` (ex.: 54585).
2. Ir na aba **Histórico** e ler o que já existe, para entender o contexto (proprietário, notas anteriores, placa já pedida, vendido etc.). Se houver algo que conflite (placa já pedida, imóvel vendido/suspenso), avisar Breno antes de registrar.
3. No quadro Históricos, clicar na aba **Nova atividade**.
4. Em **Tipo da atividade**, escolher **Coment.**
5. **Título da atividade:** `Placa VENDE autorizada - Breno`
6. **Notas:** `pfr agendar com o plaqueiro a instalação`
   - Exceção: se for faixa (ou outro caso especial), Breno avisa o texto — usar o que ele disser.
7. **Convidados:** apenas **Simone Dizarro** (não adicionar Breno).
   - **Notificar no sistema:** ligado.
   - **Notificar por e-mail:** ligado.
   - **Atividade realizada:** desligado.
   - Antecedência da notificação: **1** (minuto).
8. Clicar no botão **Nova atividade** para registrar.
9. Conferir no histórico que a atividade apareceu uma única vez (sem duplicar) e reportar a Breno.

## Regras
- Seguir exatamente o título e a nota acima; qualquer texto diferente precisa de OK do Breno antes.
- Nunca mencionar QuintoAndar no histórico.
- Se usar o Chrome do Mac de Breno, só com autorização dele e em segundo plano.
