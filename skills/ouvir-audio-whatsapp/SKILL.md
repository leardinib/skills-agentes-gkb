---
name: ouvir-audio-whatsapp
description: >-
  Use this when you need to listen to, transcribe or understand a WhatsApp voice
  message (áudio) received through wacli on Breno's Macs.
---
# Ouvir (transcrever) áudio do WhatsApp

Os Macs têm o `wa-ouvir` (whisper.cpp + modelo large-v3-turbo, em português) em `~/.local/bin/wa-ouvir`. Use o MacBook Pro primeiro (machineId bfa737cf-cce2-4a6d-9ae2-a0404dc07f75; contas donizete, 947210393, familia, personal). Se ele estiver fora do ar, use o MacBook Air (2c94de9b-454c-466c-b2c1-05de56a6ca3c; contas donizete e breno).

## Passos
1. Encontre o áudio (JSON com ChatJID, MsgID, MediaType e Timestamp):
   `~/.local/bin/wacli --account <conta> --json messages search Audio --type audio --chat <jid> --limit 20`
   (sem `--chat`, a busca cobre todos os chats.)
2. Transcreva um áudio específico:
   `~/.local/bin/wa-ouvir --account <conta> --chat <jid> --id <msgid>`
   Para os N últimos áudios de um chat:
   `~/.local/bin/wa-ouvir --account <conta> --chat <jid> --ultimos N`
3. A transcrição sai no stdout; ignore as linhas de log do whisper no stderr. Um áudio de cerca de 15 s leva uns 20 s. O resultado fica em cache em `~/.local/share/wa-ouvir/<msgid>.txt`.
4. Se a mídia tiver expirado, o script já tenta `wacli media retry` sozinho. Se continuar falhando, avise que o áudio não está mais disponível.

## Regras
- Não pare nem reinicie os processos `wacli ... sync --follow`.
- Só leia. Nunca envie mensagens sem o OK do Breno.
- Resuma o áudio em português do Brasil e deixe claro que é uma transcrição automática, que pode ter erros.
