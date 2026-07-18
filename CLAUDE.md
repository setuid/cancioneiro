# CLAUDE.md — Guia para Claude Code neste repositório

Este arquivo governa como qualquer sessão do Claude Code trabalha no Cancioneiro.
A especificação completa está em `SPEC.md` — leia-a antes de mudanças estruturais.

---

## 1. Identidade do produto

Cancioneiro é um **instrumento de composição** para compositores de canção
sofisticada brasileira e jazz (MPB, samba, bossa, choro). Não é um caderno
passivo, não é uma DAW, não é um gerador de música.

**Zero IA generativa.** Nunca sugerir melodia, harmonia, letra ou forma gerada
por modelo. Análise reativa sim; geração criativa não. Esta regra é
inegociável e define o produto.

As seis matadoras (ver `SPEC.md` §4):

1. **Atelier de Constraints** — restrições produtivas.
2. **Espelho** — análise longitudinal do compositor.
3. **Diálogo** — biblioteca canônica como interlocutora.
4. **Versões** — Marcos e Caminhos (versionamento com vocabulário musical).
5. **Derivação** — clonagem explícita com linhagem opcional.
6. **Propostas** — colaboração por sugestão (v1.5, não MVP).

---

## 2. Stack

- **Frontend**: React 18 + Vite + TypeScript `strict`
- **Styling**: Tailwind CSS + shadcn/ui
- **Estado UI**: Zustand (subscribe seletivo)
- **Estado servidor**: TanStack Query
- **Validação**: `zod` em todos os limites (input do usuário, boundaries de API,
  parse de JSONB do Supabase)
- **Auth + DB + Storage**: Supabase (RLS sempre ativado)
- **Áudio (demos)**: WaveSurfer.js v7
- **Playback sintetizado**: Tone.js + samples
- **Teoria musical**: `@tonaljs/tonal`
- **Visualizações**: D3.js (Espelho, grafo de Versões)
- **Editor de texto**: Tiptap
- **Prosódia pt-BR**: `hyphen-pt` + regras próprias
- **Deploy**: Vercel + Supabase

---

## 3. Convenções

### 3.1 Fronteiras arquiteturais (não vazar)

- **`src/lib/composition/` é *pure logic*.** Nunca importar `react`,
  `zustand`, `@tanstack/react-query`, Supabase client, ou qualquer coisa com
  side effect. Se precisar de estado, receba-o como argumento. Se precisar
  persistir, retorne dados e deixe a camada UI persistir. Regra reforçada por
  ESLint `no-restricted-imports`.
- **UI nunca importa Supabase direto.** Sempre via hooks (`useTrack`,
  `useMilestones`) que encapsulam TanStack Query. Isso mantém componentes
  testáveis com dados sintéticos.
- **Camada de rotas é fina.** Rotas resolvem params, chamam hooks, montam
  componentes. Sem lógica de negócio em `src/app/`.

### 3.2 Tipos

- TypeScript `strict` — sem `any`, sem `@ts-ignore` sem comentário
  explicando *por quê*.
- Nunca `as SomeType` para calar o compilador. Se precisar afirmar tipo,
  passe por `zod.parse()` no boundary.
- Tipos do modelo composicional (Snapshot, Path, Milestone, Bar, Chord)
  vivem em `src/lib/composition/model/types.ts`. Não duplicar.

### 3.3 Testes

- **Vitest ≥ 80%** em `src/lib/composition/`. Meta não-negociável para
  `analysis/`, `versioning/`, `derivation/`, `constraints/`, `canonical/`,
  `longitudinal/`.
- Fixtures reais: Corcovado, Autumn Leaves, Well You Needn't, Blue Bossa
  para testes de harmonia. ≥ 30 versos de MPB para prosódia.
- Playwright em fluxos críticos (criar faixa, fixar marco, bifurcar,
  combinar, derivar, ativar constraint, share link com senha).

### 3.4 Estilo de código

- Sem barrel files gigantes. `index.ts` só quando faz sentido para consumo
  externo do módulo, e nunca reexportando tudo.
- Nomes em **português** para conceitos de domínio (`marco`, `caminho`,
  `combinacao`, `derivacao`). Nomes em **inglês** para conceitos técnicos
  (`snapshot`, `parser`, `verifier`, `loader`). Ver §4 para tradução.
- Comentários explicam *por quê*, não *o quê*. Regra: se remover o comentário
  não confundiria o leitor, não escrever.

---

## 4. Regras de ouro

### 4.1 Zero IA generativa

Nunca chamar um modelo de linguagem para gerar melodia, harmonia, letra,
forma, título, conceito, comentário musicológico ou qualquer conteúdo
criativo. Análise, similaridade estrutural, verificação de constraints —
tudo determinístico. Comentários musicológicos são autoria humana (Victor).

### 4.2 Vocabulário musical em toda UI

**Proibido na UI**: "branch", "commit", "merge", "fork", "diff", "revert",
"checkout", "rebase", "HEAD".

**Use sempre**:

| Conceito de VCS       | Nosso vocabulário         |
| --------------------- | ------------------------- |
| commit / snapshot     | **Marco** (Milestone)     |
| branch                | **Caminho** (Path)        |
| merge (parcial)       | **Combinação**            |
| fork (de outra faixa) | **Derivação**             |
| diff                  | **Comparação**            |
| author / blame        | **Autoria**               |
| working tree          | **rascunho vivo**         |
| checkout de commit    | **Ver marco** / **Retomar a partir de** |

Isso vale para: labels de botão, títulos de modal, copy de tooltip,
mensagens de toast, textos de erro. Vale até para mensagens de log
visíveis ao usuário. **Não vale** para nomes de tabela do banco, tipos
TypeScript internos, ou nomes de função em `lib/composition/versioning/` —
ali é código, use inglês técnico (`Milestone`, `Path`, `structuralDiff`).

Sugestão de guarda: teste que faz grep no bundle final por palavras
proibidas em contexto de string literal.

### 4.3 Snapshot JSONB é a fonte da verdade

O estado de uma faixa num dado Marco vive em **um único documento JSONB**
(`track_milestones.snapshot`). O rascunho vivo é o mesmo formato em
`track_paths.draft_state`.

- **Toda migração de formato passa por `schema_version` no próprio JSONB.**
  Começamos em `schema_version: 1`. Nenhum snapshot pode existir sem esse
  campo. Migradores em `src/lib/composition/model/migrations/`.
- Não denormalizar em tabelas relacionais no MVP. Se performance analítica
  virar gargalo em v1.1, aí sim.
- Serialização/deserialização passa por `zod` — nunca confiar no JSONB do
  Supabase sem validar.

### 4.4 Performance

Metas duras (medir com performance marks em dev):

- Análise de faixa atual: **< 50 ms**.
- Diálogo canônico (busca de similaridade): **< 200 ms** (debounced 500 ms).
- Criar Marco (serializar + insert): **< 300 ms**.
- Comparação entre Marcos: **< 100 ms**.
- Playback: sem glitch em faixa de 50+ compassos.
- Recomputação longitudinal (Espelho): em background, pode levar segundos,
  mas nunca travar a UI. Job com fila; UI mostra `is_stale`.

### 4.5 Segurança

- **RLS ativado em todas as tabelas.** Nenhuma migração merge-a sem policies
  correspondentes.
- Tokens de share: 16+ chars base62, gerados server-side.
- Senha de share: bcrypt.
- URLs assinadas de demos: expiram em 1 h.
- Nunca logar payload de faixa completo — vaza obra em desenvolvimento.

### 4.6 Escopo estrito

Não implementar features fora da spec sem discussão. Especificamente **fora
do MVP**:

- Piano roll editor, render de partitura (v1.5).
- Constraints customizáveis pelo usuário (v1.5).
- Colaboração síncrona em tempo real (nunca).
- Watermark de áudio (v2+).
- Estilos não brasileiros/jazz (trap, funk, EDM, erudita) — **nunca**.
- Geração por IA — **nunca**.

---

## 5. Estrutura de pastas

Ver `SPEC.md` §8.1. Resumo:

```
src/
├── app/                    # rotas (finas)
├── components/             # UI (canvas/, versioning/, derivation/, ...)
├── lib/
│   ├── composition/        # PURE LOGIC — sem React, sem Supabase
│   │   ├── model/          # snapshot, store shape, mutations, migrations
│   │   ├── analysis/       # chord-parser, harmony, melody, prosody, cross-layer
│   │   ├── versioning/     # milestone, path, combine, diff
│   │   ├── derivation/     # derive, transpose
│   │   ├── constraints/    # registry, verifier, rules/
│   │   ├── canonical/      # loader, similarity, data/
│   │   ├── longitudinal/   # aggregator, metrics/
│   │   └── playback/       # engine, voicing, grooves/
│   ├── supabase/           # client, hooks, types gerados
│   ├── frameworks/         # abordagens, formas, arcos de álbum
│   └── utils/
├── stores/                 # Zustand stores (thin wrappers sobre model/store)
└── hooks/                  # TanStack Query hooks + hooks de UI

supabase/migrations/        # schema + RLS
public/
├── samples/                # samples de piano/violão para Tone.js
└── canonical-data/         # JSONs das 20 obras
docs/
├── canonical-works/        # comentários musicológicos (autoria humana)
└── constraints-catalog/    # descrição em prosa das 30 constraints
tests/
├── unit/                   # Vitest — na verdade colocalizados em src/**
└── e2e/                    # Playwright
```

---

## 6. Ordem de implementação

Ver `SPEC.md` §8.3 para lista completa. Fases mentais:

- **Fase A (semanas 1-7)** — Fundações irreversíveis: schema + RLS, `model/`,
  `analysis/`. Investir pesado em testes.
- **Fase B (semanas 8-14)** — Canvas multicamadas + playback. Fazer *spike*
  de performance do canvas antes de polir.
- **Fase C (semanas 15-18)** — Versões e Derivação. Matadoras que mexem no
  modelo.
- **Fase D (semanas 19-23)** — Constraints, Diálogo, Espelho. Matadoras
  observacionais.
- **Semana 24** — Demos, comentários, share, deploy.

---

## 7. Como o Claude Code deve trabalhar aqui

- Antes de propor mudança em modelo de dados, ler `SPEC.md` §5.2 inteiro.
- Antes de propor mudança em UI de versionamento, revisar §2.4 e §4.4 —
  vocabulário musical é lei.
- Ao gerar migrations Supabase, sempre incluir `-- +up` / `-- +down` ou
  equivalente e RLS policies na mesma migration.
- Ao criar novo módulo em `lib/composition/`, começar pelos testes.
- Ao criar novo componente na UI, verificar se já existe primitiva em
  `components/ui/` (shadcn) antes de escrever do zero.
- Nunca fazer commit sem rodar `npm run typecheck` e `npm test`.
- Nunca fazer commit que introduz `any`, `@ts-ignore`, ou `eslint-disable`
  sem comentário explicando.
- Perguntar ao Victor antes de resolver as decisões em aberto de `SPEC.md`
  §9. Não decidir por conta própria.
