# ADR 0004 · Transcrição de áudio local, com fila

**Status:** aceita · **Data do registro:** dezembro de 2026

## Contexto

Muita gente prefere falar o gasto. Transcrição paga custa por minuto, envia o áudio para fora e trava a conversa enquanto processa.

## Decisão

- O áudio é baixado, convertido (ffmpeg) e colocado numa **fila (BullMQ sobre Redis)**; um worker transcreve com **whisper.cpp local**, modelo small.
- O bot mostra ao usuário o que entendeu, e o texto entra no mesmo pipeline de uma mensagem digitada.
- Os arquivos temporários são apagados em seguida.

## Alternativas consideradas

- **API de transcrição na nuvem:** mais precisa em áudio ruim, mas tem custo e envia dados para fora.
- **Transcrição síncrona:** mais simples, mas um áudio longo travaria o atendimento.

## Consequências

- Custo zero por áudio, e a voz não sai do servidor.
- A fila protege o processo principal.
- Mostrar o texto entendido deixa o usuário corrigir antes de errar a planilha.
