# ADR 0003 · Prevenção de loops em grupos

**Status:** aceita · **Data do registro:** dezembro de 2026

## Contexto

O bot repassa mensagens entre grupos vinculados e também envia em grupos onde ele mesmo está. Sem cuidado, uma mensagem repassada voltaria para a origem, ou o bot responderia a si mesmo.

## Decisão

Quebrar o ciclo na origem, com estes princípios:

- Mensagens do próprio bot são ignoradas na entrada, e o envio para o próprio número é bloqueado.
- O repasse segue um mapa direcionado de origem para destinos, e a mensagem repassada leva uma marca que impede reenviá-la de volta.
- Só grupos cadastrados são processados; o que nenhum fluxo reconhece termina como "ignorado" e nunca chega ao pipeline financeiro.
- Anúncios iguais (mesmo vendedor, produto e valor) em vários grupos são reconhecidos como duplicata.
- Reconexões usam espera exponencial, para não sobrecarregar o servidor do WhatsApp.

## Alternativas consideradas

- **Limitar só por taxa:** segura o volume, mas não impede o ciclo.
- **Listas manuais por mensagem:** frágil.

## Consequências

Impedir o ciclo pela origem (quem enviou, para onde vai e se já foi repassada) é mais barato e mais garantido do que tentar detectá-lo depois.
