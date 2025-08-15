# README — Chatbot Typebot (Fluxo Completo + Integrações)

## Visão Geral

Este projeto contém:

- Fluxo completo de chatbot criado no Typebot
- Exportação JSON do fluxo
- Documentação detalhada com mapa de ramificações
- Integração com ChatGPT via proxy seguro
- Integrações mínimas para captura de leads, envio de e-mails e mensagens WhatsApp

## Estrutura do Repositório

```
/
├── chatbot-flow.json      # Exportação JSON do Typebot
├── docs/                  # Documentação e fluxos
│   ├── mapa-fluxo.md
│   └── comentarios.md
├── proxy/                 # Código do proxy para ChatGPT
│   └── handler.js
├── webhooks/              # Endpoints para integrações (Node.js/Express)
│   ├── save-lead.js
│   ├── send-email.js
│   └── send-whatsapp.js
├── .env.example           # Variáveis de ambiente necessárias
└── README.md              # Este arquivo
```

## Pré-requisitos

- Conta no Typebot
- Conta na OpenAI com chave de API
- Servidor Node.js para hospedar proxy e webhooks
- Conta de e-mail transacional (ex.: SendGrid, SMTP)
- Conta para API de WhatsApp (ex.: Twilio, 360dialog)

## Configuração

1. Clone o repositório.
2. Copie `.env.example` para `.env` e preencha as chaves.
3. Suba o proxy (`proxy/handler.js`) em um serviço serverless (Vercel, Netlify Functions, etc).
4. Suba os webhooks (`webhooks/`) em um servidor Node.js.
5. No Typebot, importe `chatbot-flow.json` e configure as URLs do proxy e webhooks.

## Execução Local

```bash
npm install
npm run dev
```

O proxy ficará disponível em `http://localhost:3000`.

## Deploy

- **Proxy:** Hospede em serviço serverless.
- **Webhooks:** Hospede em servidor Node.js ou container Docker.
- **Typebot:** Configure endpoints no fluxo importado.

## Fluxo no Typebot

- Entrada principal: `welcome`
- Caminhos: Vendas, Suporte, Outra
- Captura de lead com nome, e-mail, telefone
- Envio para integrações via webhooks

## Segurança

- Proteja proxy e webhooks com autenticação/token
- Habilite CORS restrito
- Não exponha chaves da OpenAI diretamente no Typebot

## Próximos Passos (V2)

- Integração com CRM (Pipedrive, HubSpot)
- Painel de visualização de leads
- Respostas personalizadas por produto usando contexto histórico

---
**Autor:** Teobaldo Machado Batista Ribeiro
