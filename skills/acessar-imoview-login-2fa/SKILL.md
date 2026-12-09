---
name: acessar-imoview-login-2fa
description: >-
  Use this when you need to sign in to Imoview (app.imoview.com.br) and it asks
  for login, password or the 'Autenticação 2 Fatores' e-mail code.
---
# Entrar no Imoview (login + código 2FA)

## Login
1. Abra https://app.imoview.com.br/Login/LogOn no navegador do computador do agente.
2. Use o login salvo no Vault "app.imoview.com.br" (id 2569854). Passe ao subagente as referências exatas `vault_2569854_username` e `vault_2569854_password`. Nunca peça a senha ao Breno no chat.
3. Preencha o usuário e clique em **Continuar**. Depois preencha a senha, mantenha o Convênio padrão e clique em **Acessar sistema**.
4. Se o Imoview disser que a senha está inválida ou que a troca é obrigatória, pare e avise o Breno. Só ele troca a senha, e ele atualiza o Vault pelo formulário seguro.

## Código de 2 fatores
1. Na tela “Autenticação 2 Fatores”, o código chega por e-mail para breno@donizeteimoveis.com, que é encaminhado ao Gmail b.leardini@gmail.com.
2. Busque pelo conector do Gmail: `search_emails` com a query `from:contato@imoview.com.br subject:"Autenticação 2 fatores" newer_than:1h`.
3. Use o e-mail **mais recente**, enviado depois que você clicou em Acessar sistema. O código vem depois de “Código acesso:” e tem 5 caracteres, que podem ter letras (ex.: 8B2A9). Se o e-mail ainda não chegou, espere uns 30 s e busque de novo.
4. Digite o código no campo e confirme. Se der código inválido ou expirado, peça um novo e repita a busca.

## Regras
- Não mostre o código nem a senha no chat.
- Não traga a aba do Imoview para a frente no Chrome do MacBook Pro do Breno.
- No Imoview, só mexa em fichas em que o Breno é o captador. Qualquer histórico ou nota precisa da aprovação prévia do texto pelo Breno.
