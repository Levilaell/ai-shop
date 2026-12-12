# ai-shop

Pipeline de afiliados com IA (TikTok Shop): painel de controle + worker que
orquestra a pipeline de marketing de afiliados como uma máquina de estados,
com dois pontos de aprovação humana e um portão de compliance obrigatório.
Publicação é manual na v1.

```
Seleção de produto → Roteiro (Claude) → Vídeo (HeyGen) → Compliance
→ Publicação manual → Tracking de vendas → Feedback
```

## Stack

- TypeScript end-to-end, monorepo pnpm workspaces
- Supabase (Postgres + Auth + RLS + Realtime), fila pgmq no Postgres
- Next.js (dashboard) e worker Node separado
- Claude (roteiro) e HeyGen (vídeo) atrás de interfaces trocáveis

## Começando

Pré-requisitos: Node >= 22, pnpm e Docker (para o stack local do Supabase).

```bash
pnpm install
pnpm db:start    # sobe Postgres + Auth + Realtime + Studio
pnpm db:reset    # recria o banco: migrations + seed
pnpm typecheck   # valida o TypeScript do monorepo
pnpm test
```

## Documentação

- [`docs/README.md`](docs/README.md) — visão geral, estrutura, RLS e setup detalhado
- [`docs/HANDOFF.md`](docs/HANDOFF.md) — estado atual e decisões
- [`docs/SPEC.md`](docs/SPEC.md) — especificação de build original
