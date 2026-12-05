# GEMINI.md — Contexto do projeto FestDecor3D

> Este arquivo é para o **Gemini** (Gemini CLI, Gemini Code Assist ou Google AI Studio) entender e verificar
> tudo o que foi feito no projeto. Leia-o inteiro antes de alterar qualquer arquivo.

## 1. Origem: todo o sistema veio da plataforma do Google

- O app nasceu no **Google AI Studio** como o projeto "Personalizador de Festas e Painéis"
  (`metadata.json`, capacidade `MAJOR_CAPABILITY_SERVER_SIDE_GEMINI_API`).
- A base original é **React 19 + Vite + TypeScript + Express**, com IA pelo SDK **`@google/genai`**
  (modelos `gemini-3.5-flash` para texto e `gemini-3.1-flash-lite-image` para estampas).
- O código foi exportado do AI Studio em ZIP (`personalizador-de-festas-e-painéis.zip`) e versionado neste
  repositório. A branch `main` guarda o estado vindo do AI Studio; a evolução está na branch
  **`claude/zen-hawking-i6r0uv`**.
- Os componentes principais criados no AI Studio foram **preservados**, não reescritos:
  `src/components/PartyMockup.tsx` (palco/maquete), `src/components/ImageSearch.tsx` (ferramentas e catálogo)
  e `src/components/ClientProposal.tsx` (orçamento/apresentação).
- A hospedagem escolhida pelo proprietário é o **Google Cloud** (ver seção 8).

## 2. Objetivo do produto

Ferramenta simples, em português do Brasil, para **decoradoras de festas**:
**Projetos → Montar cenário → Orçamento → Enviar ao cliente**, no computador e no celular (PWA e APK Android).

## 3. O que foi feito, por etapa (histórico de commits)

| Etapa | Commit | Resumo |
|---|---|---|
| Base AI Studio | `c4fe571` e anteriores | Editor rico, catálogo, orçamento, login Google/demo, tudo só em memória |
| 2 — SaaS vertical | `e76ff1c` | Banco SQLite, usuários/organizações, sessões seguras, projetos e propostas persistidos, lixeira, autosave, desfazer/refazer, orçamento real, portal 95×220 cm, correções de segurança, PWA, Capacitor, Docker, CI |
| 3 — Ajustes | `be06f55`, `9242f53` | Playwright declarado, scripts multiplataforma (Windows), APK de estrutura rotulado, layout sem cortes, backdrops locais, exportação com upload |
| 4 — Redesign | `7db2d6e`, `8c687fb` | Visual claro de estúdio (violeta/coral), ilustrações SVG próprias, catálogo por categorias, prévias de cenário, guia de deploy GCP |

Detalhes do que mudou em cada etapa:

**Servidor (`server.ts` + `server/`)**
- `server/db.ts`: SQLite nativo do Node (`node:sqlite`, Node ≥ 22.13) com migrações versionadas
  (`schema_migrations`). Tabelas: `users`, `orgs`, `memberships`, `sessions`, `projects`, `assets`.
- `server/auth.ts`: sessão opaca aleatória (32 bytes; só o hash fica no banco; expira em 14 dias); cookie
  `fd_sid` HttpOnly, SameSite=Lax, Secure em HTTPS. Google OAuth com `state` e `redirect_uri` baseado em
  `APP_URL`; `postMessage` restrito à origem do app. Conta demo: cada acesso cria usuário + organização
  isolados, sem dados pessoais, apagados após 7 dias.
- `server/projects.ts`: CRUD de projetos **sempre filtrado pela organização da sessão**; controle de versão
  (409 em conflito); duplicar, lixeira, restaurar, excluir definitivo; upload de imagens próprias
  (`/api/assets`, só JPG/PNG/WEBP/GIF verificados pelos bytes, 8 MB); a lista envia um resumo do cenário para
  as miniaturas.
- `server/security.ts`: CSRF (cabeçalho `X-FD-CSRF: 1` + checagem de origem), rate limit, e `safeFetch` do
  proxy de imagens contra SSRF (bloqueia IPs internos inclusive após DNS, revalida redirecionamentos,
  timeout, limite de bytes, só `image/*`).
- `server.ts`: rotas originais do AI Studio mantidas (busca de imagens, sugestão de tema, geração de
  estampa). **Sem chave de IA, a geração de estampa responde 503 com aviso honesto, nunca imagem
  aleatória.** Modelos configuráveis por `GEMINI_TEXT_MODEL` e `GEMINI_IMAGE_MODEL`.

**Front-end (`src/`)**
- `App.tsx`: Entrada → Projetos → Editor.
- `components/LoginScreen.tsx`, `ProjectsScreen.tsx` (prévias, busca, status, lixeira),
  `Editor.tsx` (cabeçalho, etapas, autosave, rascunho local com recuperação, conflito de versão, atalhos de
  desfazer/refazer), `ScenePreview.tsx` (miniatura SVG fiel ao estado), `ui.tsx` (marca, grupos
  recolhíveis, ilustrações SVG).
- `useHistory.ts` (desfazer/refazer agrupando gestos), `quote.ts` (itens do orçamento contados do cenário),
  `api.ts` (cliente da API + CSRF), `defaults.ts`, `utils.ts` (conversão cm↔px, datas sem erro de fuso).
- `index.css`: tokens da marca (`--color-fd-*`). Os componentes legados recebem tema claro pela classe
  `.fd-legacy` (remapeia variáveis de cor só na interface); **o palco e a folha impressa usam `.fd-canvas`,
  que restaura as cores reais** — isso garante fidelidade do JPG exportado.

**Android / PWA / Deploy**
- PWA: `public/manifest.webmanifest`, `public/sw.js` (não guarda `/api`), ícones em `public/icons/`.
- Capacitor: `capacitor.config.ts`, pasta `android/`. O APK só é funcional com `CAP_SERVER_URL` (URL HTTPS do
  servidor); sem ela, o workflow gera um artefato rotulado `ESTRUTURA-sem-servidor`.
- `Dockerfile`, `scripts/start.cjs`, `deploy/gcp/`, `docs/deploy-gcp.md`, `fly.toml`, `render.yaml`.

## 4. Regras que não podem ser quebradas

1. **Preservar todas as funções** do editor vindas do AI Studio: painéis redondo/retangular/arco/trio,
   vários painéis, ajuste de imagem (encaixe, posição, escala), arrastar/redimensionar/camadas,
   zoom/pan/travar, texto, balões (arco/coluna, cores, rotação), 8 modelos de móveis, boleiras/bolo,
   números neon, escada, 3 bandejas, chão/textura/imagem/cor, brilho, grade/guias, temas, busca de
   imagens, IA, upload, exportar JPG, compartilhar, orçamento, impressão, WhatsApp e Google Agenda.
2. **Portal é sempre retangular, 95 cm × 220 cm**, salvo medida informada pela decoradora. Medidas
   reais em cm (1 px = 1,2 cm na maquete). Não transformar todo painel retangular em portal.
3. **Isolamento**: nenhuma consulta de projeto ou imagem pode ignorar `org_id` da sessão.
4. **Sem segredos no código ou commits.** Chaves só em variáveis de ambiente (`.env` fora do Git).
5. **IA indisponível = aviso honesto.** Nunca substituir por imagem aleatória.
6. **Cores do palco/objetos não mudam** com o tema da interface (`.fd-canvas`).
7. Textos para a decoradora em **português simples**, sem termos técnicos (API, proxy, chave, modelo).
8. Não reproduzir marca, telas, textos ou imagens de produtos concorrentes; referências servem só como
   inspiração de fluxo.

## 5. Como rodar

Requisito: **Node.js 22.13 ou mais novo**.

```bash
npm ci
npm run dev          # desenvolvimento em http://localhost:3000
npm run build
npm start            # produção (funciona no Windows); dados em ./data ou em $DATA_DIR
```

Variáveis em `.env.example` (nenhuma é obrigatória para testar): `PORT`, `NODE_ENV`, `DATA_DIR`, `APP_URL`,
`GEMINI_API_KEY`, `GEMINI_TEXT_MODEL`, `GEMINI_IMAGE_MODEL`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
`DISABLE_DEMO`, `CAP_SERVER_URL`.

## 6. Como verificar (checklist para o Gemini)

Rode e confirme que tudo passa antes e depois de qualquer mudança:

```bash
npm run lint          # TypeScript sem erros
npm test              # build + 11 testes de API
npm run test:e2e      # fluxo completo no navegador (celular)
npm run test:visual   # 4 larguras × 6 categorias, sem cortes e com contraste mínimo
npm audit             # deve retornar 0 vulnerabilidades
```

O que os testes cobrem:
- `tests/api.test.mjs`: dois usuários não acessam projetos um do outro; dados e proposta sobrevivem ao
  reinício do servidor; sessão segura e logout; CSRF; conflito de versão; lixeira; upload isolado;
  bloqueio de SSRF; IA sem chave responde 503; OAuth com `state` e `redirect_uri` correto.
- `tests/e2e.mjs`: entrar em modo de teste, criar projeto, palco visível no celular, catálogo completo,
  portal 95×220, desfazer/refazer, autosave, orçamento com itens do cenário, reabrir após recarregar,
  upload aplicado, **JPG conferido por pixel** (imagem enviada + fundo do tema), duplicar/lixeira/restaurar,
  segunda conta sem acesso, PWA.
- `tests/visual-check.mjs`: nenhum controle cortado ou escondido sob o palco; contraste de texto ≥ 3:1.

CI no GitHub Actions: `.github/workflows/ci.yml` (lint, API, E2E, visual) e
`.github/workflows/android-apk.yml` (APK debug).

## 7. Mapa rápido de arquivos

| Área | Arquivos |
|---|---|
| Servidor | `server.ts`, `server/db.ts`, `server/auth.ts`, `server/projects.ts`, `server/security.ts` |
| Telas | `src/App.tsx`, `src/components/LoginScreen.tsx`, `ProjectsScreen.tsx`, `Editor.tsx` |
| Editor do AI Studio (preservado) | `src/components/PartyMockup.tsx`, `ImageSearch.tsx`, `ClientProposal.tsx` |
| Visual | `src/index.css`, `src/components/ui.tsx`, `src/components/ScenePreview.tsx`, `public/backdrops/` |
| Lógica | `src/quote.ts`, `src/useHistory.ts`, `src/api.ts`, `src/utils.ts`, `src/types.ts`, `src/data.ts`, `src/defaults.ts` |
| Testes | `tests/api.test.mjs`, `tests/e2e.mjs`, `tests/visual-check.mjs` |
| Entrega | `Dockerfile`, `scripts/start.cjs`, `capacitor.config.ts`, `android/`, `deploy/gcp/`, `docs/deploy-gcp.md` |

## 8. Deploy no Google Cloud (situação atual)

- Ainda **não há servidor publicado** nem URL HTTPS de teste.
- Cloud Run **não serve** para este app: o disco é efêmero e o SQLite precisa de disco persistente.
- Caminho preparado: **VM do Compute Engine (e2-micro) + disco persistente + Docker + Caddy (HTTPS)**,
  com backup diário. Passo a passo em `docs/deploy-gcp.md`; arquivos em `deploy/gcp/`.
- Depende do proprietário: vincular faturamento ao projeto do Google Cloud (mesmo no nível gratuito),
  ter um domínio (ou usar `IP.sslip.io` para teste) e conferir os preços antes de criar recursos.
- Depois do deploy: definir `APP_URL`, configurar o OAuth do Google com redirect `APP_URL/auth/callback`
  e criar a variável `CAP_SERVER_URL` no GitHub para gerar o APK funcional.

## 9. Próximos passos sugeridos

1. Barra do item selecionado no palco: largura/altura em cm, duplicar, excluir, travar, frente/trás;
   réguas em cm.
2. Ambientes (fundos de salão desenhados) e catálogo com busca e miniaturas.
3. Orçamento em PDF com a marca da decoradora (logo, cores, validade, sinal e pagamento) e tela
   "Minha empresa".
4. Versões do projeto e "grupos salvos" (reaproveitar uma mesa ou arco montado).
5. Publicar no Google Cloud e gerar o APK conectado ao servidor.

## 10. Limitações conhecidas

- `PartyMockup.tsx` (~4.800 linhas) e `ImageSearch.tsx` (~3.400 linhas) continuam grandes; a simulação é
  DOM/SVG com perspectiva CSS, não um motor 3D.
- A busca de imagens depende de sites externos (Google/DuckDuckGo/Unsplash) e pode falhar; há banco local
  de apoio e fallback visual local.
- Sem `GEMINI_API_KEY`, sugestões de tema usam paletas locais e a geração de estampa fica indisponível.
- A conta de demonstração apaga os projetos após 7 dias.
