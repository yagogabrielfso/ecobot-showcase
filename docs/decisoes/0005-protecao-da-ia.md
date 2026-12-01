# ADR 0005 · Camada de proteção em volta da IA

**Status:** aceita · **Data do registro:** dezembro de 2026

## Contexto

Um modelo de linguagem pode "fingir" que executou algo ("pronto, registrei") sem ter executado, ou responder em tom de comando.

## Decisão

- Mensagens com cara de transação vão para o fluxo determinístico, não para a conversa livre.
- Respostas da IA que simulam execução ou soam como ordem são barradas.
- Toda ação financeira passa por um fluxo de código, nunca pela IA.

## Consequências

A IA ajuda a entender o usuário, mas o registro financeiro fica previsível e auditável.
