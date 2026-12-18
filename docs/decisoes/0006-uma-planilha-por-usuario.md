# ADR 0006 · Uma planilha Google por usuário

**Status:** aceita · **Data do registro:** dezembro de 2026

## Contexto

O usuário precisa confiar onde estão os dados dele e conseguir vê-los fora do bot.

## Decisão

Cada usuário recebe uma cópia de uma planilha-modelo, compartilhada com ele. O bot escreve e lê nela; cadastro e log de mensagens ficam no PostgreSQL.

## Consequências

- A pessoa é dona dos dados e já tem painel e fórmulas prontos.
- A cota da API do Google limita o volume por usuário.
- O estado fica dividido entre planilha, PostgreSQL e arquivos JSON; consolidar no PostgreSQL está nos próximos passos.
