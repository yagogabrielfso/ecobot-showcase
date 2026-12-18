# EcoBot · assistente de finanças pessoais no WhatsApp

Controle financeiro para quem não abre aplicativo de finanças nem mantém planilha em dia. A pessoa manda **"gastei 30 no mercado"**, por texto ou por áudio. O bot entende, classifica, grava numa **planilha Google que pertence à própria pessoa** e responde com o saldo do mês e quanto ainda cabe em cada categoria.

![Node.js](https://img.shields.io/badge/Node.js-22-339933) ![Express](https://img.shields.io/badge/Express-5-000000) ![WhatsApp](https://img.shields.io/badge/WhatsApp-Cloud%20API%20%2B%20Baileys-25D366) ![IA](https://img.shields.io/badge/IA-OpenAI%20%C2%B7%20Claude%20%C2%B7%20whisper.cpp-6E56CF) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Prisma-4169E1) ![Redis](https://img.shields.io/badge/Redis-BullMQ-DC382D)

> **Sobre este repositório.** O EcoBot é um produto em operação e o **código-fonte é privado**. Este repositório é uma vitrine técnica: o problema, as decisões de arquitetura e os resultados, sem código, prompts ou dados de usuários. Posso mostrar o código numa conversa técnica, mediante pedido.

---

## Sumário

- [O que ele faz](#o-que-ele-faz)
- [Arquitetura](#arquitetura)
- [Decisões técnicas](#decisões-técnicas)
- [Números](#números)
- [Stack](#stack)
- [Operação](#operação)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Autor](#autor)

---

## O que ele faz

**Finanças, em conversa individual**
- Registra gastos e rendas em linguagem natural: "30 mercado", "gastei 15,50 na padaria", "uber 22 ontem", "recebi 2000 de salário".
- Aceita **áudio** no lugar do texto: transcreve, mostra o que entendeu e registra.
- **Classifica automaticamente** por categoria e aprende as correções de cada usuário; as escolhas mais comuns entre usuários viram sugestão padrão.
- **Limites por categoria**, com dica quando um gasto passa do limite.
- **Cartão de crédito** (compras parceladas, escolha do cartão, fatura), **investimentos** (aportes, resgates, saldos) e **objetivos financeiros**.
- Resumos sob demanda e link para o painel na planilha; correção e exclusão de lançamentos.
- **Planilha compartilhada** entre duas pessoas, como um casal.
- Onboarding guiado, tutorial e **fluxo de LGPD** com exclusão de dados a pedido.
- **Plano premium** com pagamento via Pix ou Mercado Pago, ativado por webhook.

**Rotinas automáticas:** relatório diário e resumo semanal, lembretes, expiração de plano, limpeza de inativos, reclassificação de categorias e exportação de métricas.

**Grupos:** o mesmo motor atende automações de comunidade, como anúncios de desapego validados e repassados entre grupos e avisos agendados. Esses módulos estão desligados no momento, por configuração.

## Arquitetura

```mermaid
flowchart LR
    U(("Usuário")) --> meta["Meta WhatsApp<br/>Cloud API"]
    G(("Grupos")) --> baileys["Sessão<br/>Baileys"]
    meta -->|webhook| adapt["Adaptadores<br/>de canal"]
    baileys --> adapt
    adapt --> core["Núcleo +<br/>pipeline (~40 fluxos)"]
    core <--> sem["Motor semântico<br/>local"]
    sem -. "só se ambíguo" .-> ia["IA com<br/>proteções"]
    core --> sheets[("Planilha Google<br/>do usuário")]
    core --> pg[("PostgreSQL")]
    audio["Áudio: fila Redis +<br/>whisper.cpp local"] --> core
```

Os dois canais de WhatsApp passam por adaptadores que geram o mesmo formato interno, então o núcleo e os fluxos não sabem de onde a mensagem veio. Componentes, sequência completa de uma mensagem, áudio e grupos em **[docs/arquitetura.md](docs/arquitetura.md)**.

## Decisões técnicas

| Decisão | Resumo |
|---|---|
| [Escada de decisão de IA](docs/decisoes/0001-escada-de-decisao-ia.md) | Regras e motor semântico local primeiro; IA de nuvem (gpt-4o-mini) só para o ambíguo, e só age com confiança alta; Claude para organizar anúncios; modelo local em uso experimental |
| [Canais separados](docs/decisoes/0002-canais-separados-individual-e-grupos.md) | API oficial da Meta para conversas individuais, Baileys só para grupos, adaptadores para não duplicar regra de negócio |
| [Prevenção de loops em grupos](docs/decisoes/0003-prevencao-de-loops-em-grupos.md) | O ciclo é quebrado na origem: ignora o próprio bot, mapa direcionado de repasse, marca de mensagem repassada, detecção de duplicatas |
| [Áudio local com fila](docs/decisoes/0004-transcricao-de-audio-local.md) | whisper.cpp no próprio servidor, fila BullMQ: custo zero por áudio e a voz não sai do servidor |
| [Proteção da IA](docs/decisoes/0005-protecao-da-ia.md) | A IA interpreta, mas nunca executa uma operação financeira; respostas que simulam execução são barradas |
| [Uma planilha por usuário](docs/decisoes/0006-uma-planilha-por-usuario.md) | O usuário é dono dos dados e tem painel pronto; o custo é a cota da API do Google |

## Números

Medidos em dezembro de 2026, salvo indicação.

| Métrica | Valor |
|---|---|
| Ativações registradas (jan a nov de 2026) | **297** |
| Usuários ativos com planilha | **27** |
| Fluxos no pipeline de mensagens | cerca de **40** |
| Tamanho do código | cerca de **470 arquivos JS**, **55 mil linhas** |
| Testes automatizados (Jest) | **140** |
| Custo de transcrição por áudio | zero (local) |

Latência, mensagens por dia e o percentual resolvido sem IA ainda não são medidos; isso está nos próximos passos.

## Stack

| Área | Tecnologias |
|---|---|
| Runtime e API | Node.js 22 (ES Modules), Express 5, zod, helmet, express-rate-limit |
| WhatsApp | Meta WhatsApp Cloud API (Graph API v20.0), Baileys 7 |
| IA | OpenAI SDK (gpt-4o-mini para interpretação e conversa), Claude, Ollama (experimental), whisper.cpp local |
| Dados | Google Sheets e Drive (googleapis), PostgreSQL com Prisma, Redis |
| Filas e rotinas | BullMQ, node-cron |
| Pagamentos | Mercado Pago, Pix |
| Testes | Jest |
| Operação | Linux, PM2, ffmpeg |

## Operação

Servidor Linux próprio, com o processo supervisionado pelo PM2 e o Redis na mesma máquina. Rotas administrativas protegidas por token (recusam tudo se o token não estiver configurado), health check HTTP, reconexão do WhatsApp com espera exponencial e tratamento global de erros que registra a falha sem derrubar o processo.

## Limitações e próximos passos

- [ ] **Medir** latência, mensagens por dia e o percentual resolvido sem IA, para ter números de custo.
- [ ] **Consolidar o estado no PostgreSQL**, deixando a planilha como visão do usuário (hoje o estado se divide entre JSON em disco, PostgreSQL e planilha).
- [ ] **CI** com os testes automatizados e correção das suítes que falham no ambiente de teste.
- [ ] **Containerizar** (Docker Compose com app, Redis e PostgreSQL) para deploy reproduzível.
- [ ] Passar o Claude da CLI para o SDK e reavaliar o uso dele como reserva da interpretação.
- [ ] Testar um modelo local menor, ou com GPU, para tirar dados financeiros da nuvem também na interpretação.
- [ ] Reativar os módulos de comunidade nos grupos.

## Autor

**Yago Gabriel França Oliveira**: Desenvolvedor Backend Sênior (.NET · DevOps · IA e Automação)
[LinkedIn](https://linkedin.com/in/yagofranca) · [GitHub](https://github.com/yagogabrielfso)

---

© 2026 Yago Gabriel França Oliveira. Todos os direitos reservados. O conteúdo deste repositório é documentação; o código do EcoBot não é distribuído.
