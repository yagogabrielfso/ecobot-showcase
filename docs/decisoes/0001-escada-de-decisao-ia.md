# ADR 0001 · Escada de decisão: regras locais, IA de nuvem, Claude e modelo local

**Status:** aceita · **Data do registro:** dezembro de 2026

## Contexto

A maioria das mensagens é curta e repetitiva ("30 mercado"). Mandar tudo para uma IA seria caro, mais lento e enviaria dados financeiros para fora sem necessidade. Uma regra fixa, por outro lado, não entende frases livres.

## Decisão

Uma escada, do mais barato e previsível para o mais caro:

1. **Regras e motor semântico local primeiro.** Padrão número + descrição, sinônimos, similaridade de texto e o histórico de classificação do próprio usuário. Com confiança local alta, a decisão é determinística e nenhuma IA é chamada.
2. **IA de nuvem só para o ambíguo.** O gpt-4o-mini, escolhido pelo menor custo e latência, interpreta a intenção e conversa quando a mensagem não é um comando. Ele devolve uma intenção com nota de confiança; só uma nota acima do mínimo vira ação, e abaixo disso nada é executado.
3. **Claude onde a qualidade do texto pesa mais que a latência:** validar e organizar anúncios de desapego nos grupos. Se a chamada falha, o bot volta para a heurística local.
4. **Modelo local (Ollama, llama3) só em funções experimentais e de baixo risco.** Fora do caminho principal: sem GPU, a resposta é lenta demais para conversa.

## Alternativas consideradas

- **IA em toda mensagem:** custo e latência altos, comportamento menos previsível.
- **Só regras:** não entende frases livres.
- **Modelo local no caminho principal:** mais privado e com custo marginal zero, mas lento sem GPU.
- **Claude como reserva da interpretação:** testado; desligado porque a chamada pela CLI era lenta para tempo real.

## Consequências

- O caminho comum fica rápido, gratuito e privado; a IA entra só onde agrega.
- A IA nunca executa sozinha uma operação financeira ([ADR 0005](0005-protecao-da-ia.md)).
- Ainda não há medição do percentual resolvido sem IA; está nos próximos passos.
