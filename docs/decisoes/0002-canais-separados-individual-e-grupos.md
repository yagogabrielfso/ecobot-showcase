# ADR 0002 · Canais separados: API oficial para conversas individuais, Baileys para grupos

**Status:** aceita · **Data do registro:** dezembro de 2026

## Contexto

Duas sessões Baileys no mesmo número entravam num ciclo de desconexão e pedidos de QR code. Atendimento individual e grupos têm requisitos diferentes: estabilidade e conformidade de um lado, recursos de grupo do outro.

## Decisão

- **Individual:** Meta WhatsApp Cloud API oficial, por webhook. É estável, não depende de sessão no celular e segue as regras da plataforma.
- **Grupos e envios transacionais:** uma única sessão Baileys dedicada, já que a API oficial não atende grupos.
- Os dois canais passam por **adaptadores** que produzem o mesmo formato interno de mensagem e de cliente de envio; núcleo e fluxos são os mesmos.
- Módulos extras reaproveitam o mesmo socket e não abrem sessão nova.

## Alternativas consideradas

- **Tudo no Baileys:** mais simples, mas instável e sem garantias da plataforma.
- **Tudo na API oficial:** sem suporte a grupos.
- **Um processo por canal:** mais isolamento, mas lógica de negócio duplicada.

## Consequências

- Uma conexão por função elimina o conflito de sessão.
- Os adaptadores evitam duplicar regra de negócio.
- O canal Baileys continua não oficial: troca de aparelho ou bloqueio exige novo QR code.
