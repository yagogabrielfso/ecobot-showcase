# Arquitetura do EcoBot

Visão de alto nível: componentes, como se comunicam e o caminho de uma mensagem. A lógica interna (regras de classificação, prompts e algoritmos) não é descrita aqui.

## Componentes

| Componente | Papel |
|---|---|
| **Canal oficial** (Meta WhatsApp Cloud API) | Recebe as mensagens individuais por webhook e envia as respostas pela API oficial |
| **Canal Baileys** (sessão dedicada) | Conexão WhatsApp Web usada para grupos e para envios transacionais |
| **Adaptadores de canal** | Convertem a mensagem de cada canal num formato interno único; o núcleo não sabe de onde ela veio |
| **Servidor HTTP** (Express) | Webhooks (Meta e pagamento), health check, página de privacidade e uma API interna de envio |
| **Núcleo de mensagens** | Identifica o usuário, checa autorização e limites, carrega o estado da conversa e passa a mensagem pelo pipeline |
| **Pipeline de fluxos** | Cerca de 40 fluxos especializados em ordem fixa (estados pendentes, renda, gasto, limites, cartão, investimento, consulta, interpretação por IA e fallback); o primeiro que reconhece a mensagem a consome |
| **Motor semântico local** | Normalização, sinônimos, similaridade de texto e classificação personalizada por usuário, sem IA |
| **Camada de IA** | Entra só quando o motor local não decide sozinho, sempre com proteções |
| **Áudio** | Fila de transcrição com worker local de reconhecimento de fala |
| **Persistência** | Google Sheets (uma planilha por usuário), PostgreSQL (cadastro e log de mensagens), arquivos JSON (estado e configurações), Redis (fila) |
| **Agendador** | Rotinas cron: relatórios, lembretes, onboarding, expiração de plano, limpeza e métricas |

```mermaid
flowchart LR
    subgraph Canais
        meta["Meta WhatsApp<br/>Cloud API"]
        baileys["Sessão Baileys<br/>(grupos)"]
    end
    meta -->|webhook| http["Servidor HTTP<br/>(Express)"]
    http --> adapt["Adaptadores<br/>de canal"]
    baileys --> adapt
    adapt --> core["Núcleo de<br/>mensagens"]
    core --> pipe["Pipeline<br/>~40 fluxos"]
    pipe <--> sem["Motor semântico<br/>local"]
    sem -. "só se incerto" .-> ia["Camada de IA<br/>(com proteções)"]
    pipe --> svc["Serviços<br/>gasto · cartão · investimento"]
    svc --> sheets[("Google Sheets<br/>do usuário")]
    core --> pg[("PostgreSQL")]
    audio["Fila de áudio<br/>(Redis) + worker"] --> core
    cron["Agendador"] --> core
```

## Caminho de uma mensagem de texto

```mermaid
sequenceDiagram
    actor U as Usuário
    participant M as Meta Cloud API
    participant H as Servidor HTTP
    participant N as Núcleo
    participant P as Pipeline
    participant S as Motor semântico
    participant IA as IA (nuvem)
    participant G as Google Sheets
    U->>M: "gastei 30 no mercado"
    M->>H: webhook
    H->>N: mensagem no formato interno
    N->>N: usuário, autorização, limites, estado
    N->>P: processa
    P->>S: interpreta localmente
    alt confiança local alta
        S-->>P: intenção + categoria
    else ainda ambíguo
        S->>IA: interpretação
        IA-->>P: intenção + nota de confiança
    end
    P->>G: grava o lançamento
    P-->>U: saldo do mês, limite da categoria, dica
```

## Áudio

O áudio chega pelo mesmo canal, é baixado e convertido para o formato do reconhecedor e entra numa fila (BullMQ sobre Redis). Um worker transcreve com whisper.cpp no próprio servidor. O bot mostra o que entendeu, e o texto segue o mesmo caminho de uma mensagem digitada. Os arquivos temporários são apagados em seguida. Detalhes em [ADR 0004](decisoes/0004-transcricao-de-audio-local.md).

## Grupos

A sessão Baileys recebe a mensagem, e o roteador de grupos verifica se o grupo está vinculado e qual regra vale para ele. O módulo do grupo (desapego, avisos agendados) responde ou repassa a mensagem pela mesma sessão. Os módulos de comunidade estão desligados no momento por configuração. Prevenção de loops em [ADR 0003](decisoes/0003-prevencao-de-loops-em-grupos.md).

## Operação

- Servidor Linux próprio, processo Node supervisionado pelo PM2; Redis no mesmo servidor; PostgreSQL por string de conexão.
- Servidor HTTP atrás de firewall; rotas administrativas exigem token e recusam tudo se o token não estiver configurado.
- Health check HTTP, logs pelo PM2, reconexão do WhatsApp com espera exponencial e tratamento global de erros que registra a falha sem derrubar o processo.
- Ficam fora de qualquer repositório: sessões do WhatsApp, dados de usuários, logs, credenciais e variáveis de ambiente.
