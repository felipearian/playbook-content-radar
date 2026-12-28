# Playbook Content Radar

Ferramenta interna da Playbook Lab para tocar o conteúdo do Victor Baggio do começo ao fim: garimpar ideias no LinkedIn, YouTube e Instagram, votar nas melhores, produzir com ajuda de bots, revisar, agendar e medir o resultado.

![Escolha de perfil](docs/images/escolher-perfil.png)

![React](https://img.shields.io/badge/React-app-61DAFB?logo=react&logoColor=black)
![Vite](https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Edge%20Functions-3FCF8E?logo=supabase&logoColor=white)
![Deno](https://img.shields.io/badge/Edge%20Functions-Deno-000000?logo=deno&logoColor=white)
![Vitest](https://img.shields.io/badge/testes-Vitest-6E9F18?logo=vitest&logoColor=white)
![Vercel](https://img.shields.io/badge/deploy-Vercel-000000?logo=vercel&logoColor=white)

No ar em https://playbook-content-radar.vercel.app. O código do app fica na pasta [`playbook-content-radar/`](playbook-content-radar/).

> Nos prints, posts de outros criadores aparecem borrados.

## Veja funcionando

O Victor entra pelo perfil dele, vota numa ideia do feed com um motivo e um comentário, marca outra como "Talvez" e passa pelo calendário editorial, pelas métricas e pelas metas. Gravado no app em produção com as gravações no banco bloqueadas: nenhum voto de teste entrou no Supabase. Os posts de outros criadores aparecem borrados.

![Votando ideias e navegando pelo calendário, métricas e metas](docs/images/gifs/votar-ideias.gif)

Na Sala de produção, os agentes do OpenBot (Showrunner, Carrossel Twitter, Cheat Sheet, Segundo Cérebro e outros) entregam roteiros, carrosséis, posts e capas, e o Victor revisa cada um: vê a prévia, escolhe a capa e aprova, pede ajuste ou reprova. Gravado no modo demonstração do app (`npm run dev` com `?demo=bots`), com dados falsos e sem chamar o Supabase.

![Sala de produção: carrossel do bot, capas, transacional, cheat sheet e Segundo Cérebro](docs/images/gifs/sala-de-producao.gif)

## Como funciona

Cada pessoa do time entra pelo próprio perfil e vê um menu diferente:

- **Victor** (curador): vota nas ideias do feed e revisa o que os bots produziram.
- **Felipe** (admin): dashboard, cadastro e listagem de ideias, produção, métricas, metas e área comercial.
- **Junior**: tarefas e notas do time.

O menu lateral segue o fluxo do conteúdo:

| Grupo | Telas |
|---|---|
| Ideias | Votar ideias, Minhas curadorias, Dashboard, Nova ideia, Listagem de ideias, Radar de conteúdo do YouTube, Radar Lifestyle |
| Aprovar | Instagram, Transacional, Fundo de funil, Cheat sheet, Repositórios da semana, Segundo Cérebro, YouTube |
| Produção | Lead magnet, Mídia, Desenvolvimento (quadro do Notion), Calendário editorial |
| Resultado | Métricas, Metas |
| Comercial | Prospecção, Leads ICP, Kanban |
| Time | Tarefas e notas, Dados / Exportar |

## O que faz

- **Feed de ideias com nota.** Cada referência ganha uma "Nota Playbook" de 0 a 100, calculada a partir de quanto combina com os posts do Victor, do gosto do time e da tração do post original. A tela mostra o post nosso mais parecido e um ângulo sugerido.
- **Votação.** Gostei, Talvez e Não gostei, com swipe no celular e no trackpad. Ideia votada não volta.
- **Coleta automática.** Edge Functions buscam posts no LinkedIn, YouTube e Instagram (via Apify), classificam com um LLM (OpenAI, com Gemini de reserva) e guardam no Supabase. Um cron roda as coletas todo dia.
- **Sala de produção.** Os bots entregam roteiro, Reels, carrossel, post em formato tweet e vídeo longo. O Victor aprova, pede ajuste ou reprova, e pode reescrever o texto, o que gera uma versão nova sem perder a do bot.
- **Calendário editorial.** O que está agendado e o que já saiu no LinkedIn, Instagram, YouTube e na comunidade, com a fila de pautas aprovadas esperando data.
- **Métricas de conteúdo** (`/content-dashboard`): histórico dos posts com filtros por período, plataforma, formato, tema e CTA, tendências mensais, rankings e subtelas por rede.
- **Metas** de seguidores por rede, com o progresso do mês e o resumo diário de cada coleta.
- **Exportação** em CSV (para o Google Sheets) e backup em JSON.

## Telas

| | |
|---|---|
| ![Votar ideias](docs/images/votar-ideias.png) <br> Votar ideias: o post de referência e a Nota Playbook | ![Dashboard do admin](docs/images/dashboard-admin.png) <br> Dashboard do admin: métricas do radar e aprovadas |
| ![Calendário editorial](docs/images/calendario-editorial.png) <br> Calendário editorial com a fila para agendar | ![Métricas de conteúdo](docs/images/metricas-de-conteudo.png) <br> Métricas de conteúdo publicado |
| ![Metas](docs/images/metas.png) <br> Metas do mês por rede | <img src="docs/images/mobile.png" alt="Celular" width="260"> <br> Entrada no celular |

## Arquitetura

```mermaid
flowchart LR
  subgraph Fontes
    LI[LinkedIn]
    YT[YouTube]
    IG[Instagram]
    NO[Notion]
    TA[Tally / Cal.com]
  end
  AP[Apify] --> EF
  LI --> AP
  YT --> AP
  IG --> AP
  NO --> EF
  TA --> EF
  EF[Supabase Edge Functions<br>coleta, classificação, produção] --> DB[(Supabase Postgres)]
  LLM[OpenAI<br>Gemini de reserva] <--> EF
  CRON[pg_cron + Vault] --> EF
  DB --> APP[App React<br>Vercel]
  BOTS[Bots de produção] -->|production-inbox| EF
```

## Estrutura

```
playbook-content-radar/
  src/
    main.jsx              app principal (perfis, feed, dashboard, telas de aprovação)
    appNav.jsx            menu lateral por perfil
    ideaScore.js          cálculo da Nota Playbook
    contentMetrics/       métricas de conteúdo e área comercial
    production/           sala de produção, revisão dos bots, mídia, agendamento
    youtubeRadar/         radar de conteúdo do YouTube
    lifestyleRadar/       radar lifestyle
    notionDevelopment/    quadro de desenvolvimento ligado ao Notion
    creators/             criadores de referência
    teamWorkspace/        tarefas e notas
    dataReliability/      testes que protegem o pipeline de dados
  supabase/
    functions/            Edge Functions (collect-*, classify-content, production-*, tally-sync, ...)
    migrations/           migrações do banco
    tests/                provas em SQL
  scripts/                importação do histórico, coleta via Apify, snapshot
  docs/                   setup e runbooks
```

## Rodar localmente

```bash
cd playbook-content-radar
npm install
npm run dev
```

O app abre no endereço que o Vite mostrar. Ele aponta para o Supabase do projeto; sem acesso, as métricas caem no snapshot local gerado por `npm run build:snapshot`.

Testes:

```bash
npm run test:run     # toda a suíte (Vitest)
npm run test:data    # só os testes do pipeline de dados
npm run build
```

### Edge Functions

As variáveis ficam em `supabase/functions/.env` (modelo em `supabase/functions/.env.example`, nunca commite valores reais):

- Apify: `APIFY_TOKEN` e, por rede, `APIFY_*_ACTOR_ID`, `APIFY_*_INPUT_JSON` e o limite de itens.
- LLM principal: `CLASSIFICATION_API_URL`, `CLASSIFICATION_API_KEY`, `CLASSIFICATION_MODEL`.
- LLM de reserva: `CLASSIFICATION_FALLBACK_API_URL`, `CLASSIFICATION_FALLBACK_API_KEY`, `CLASSIFICATION_FALLBACK_MODEL`.
- `COLLECTOR_SHARED_SECRET` para as chamadas internas.

O passo a passo completo (migrações, secrets, deploy das funções, Vault do cron e importação do histórico) está em [`playbook-content-radar/docs/content-dashboard-setup.md`](playbook-content-radar/docs/content-dashboard-setup.md). A sala de produção tem o próprio guia em [`docs/production-room.md`](playbook-content-radar/docs/production-room.md).

## Deploy

Vercel, a partir da pasta `playbook-content-radar/`. O `vercel.json` manda `/content-dashboard` e as subrotas para o `index.html`.
