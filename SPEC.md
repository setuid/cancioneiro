# Cancioneiro — Especificação Técnica v0.5

> Um instrumento de composição para compositores de canção brasileira e jazz, com parceiro analítico embutido e histórico vivo da evolução das ideias.

-----

## 0. Resumo executivo

Cancioneiro é uma aplicação web para compositores de MPB, samba, bossa, choro e jazz que **participa** do ato criativo sem substituir o compositor. Oferece um canvas multicamadas tempo-alinhado onde conceito, forma, harmonia, melodia e letra convivem no mesmo espaço, com análise reativa em tempo real e playback sintetizado. Seis sistemas singulares transformam o caderno em instrumento criativo:

- **Atelier de Constraints** — restrições produtivas para quebrar bloqueios e forçar vocabulário novo.
- **Espelho** — análise longitudinal de toda a obra do compositor; revela padrões inconscientes contrastados com canônicos.
- **Diálogo** — biblioteca canônica estruturada que compara em tempo real com a faixa em desenvolvimento.
- **Versões** — histórico vivo da faixa como grafo navegável de marcos e caminhos alternativos.
- **Derivação** — clonagem explícita de faixas próprias ou obras canônicas como ponto de partida, com linhagem opcional.
- **Propostas** (v1.5) — colaboração entre compositores via sugestões de mudança ancoradas ao canvas.

Zero geração por IA. Multi-artista desde o MVP. Compartilhamento protegido. Stack: React + TypeScript + Supabase + Tailwind + Tone.js + D3 + WaveSurfer. MVP em 22-24 semanas.

-----

## 1. Visão e posicionamento

### 1.1 O problema

Compositores autorais de canção sofisticada (MPB, samba, jazz, bossa, choro) enfrentam problemas que nenhuma ferramenta atual resolve adequadamente:

1. **Bloqueio da página em branco** e recorrência a padrões familiares.
1. **Vícios composicionais invisíveis** — as mesmas tonalidades, progressões e estruturas sem consciência.
1. **Tradição como fonte passiva** — Jobim no Spotify, real book como PDF.
1. **Perda do estado criativo** — caminhos testados e abandonados somem; só o resultado final fica.
1. **Solidão do processo criativo** — parceria difícil de operacionalizar.
1. **Dificuldade de pensar o álbum como obra**.
1. **Desconexão entre ideia mental e ideia capturada** (endereçado parcialmente em v1.5).

DAWs, Hookpad, Notion, papel, Voice Memos — nada resolve integralmente. Geração IA produz respostas genéricas que violam autoria.

### 1.2 O produto

Cancioneiro é um ateliê digital ativo — não apenas onde a música fica, mas **como** ela é trabalhada. Quatro ideias organizam o produto:

**Um canvas multicamadas tempo-alinhado** onde cada compasso é coluna e cada dimensão (forma, harmonia, função, melodia, letra, prosódia) é uma faixa horizontal. Análise reativa observa. Motor de playback toca.

**Seis sistemas de diferenciação** que transformam o caderno em instrumento:

- Atelier de Constraints, Espelho, Diálogo, Versões, Derivação, Propostas.

**Uma infraestrutura de acervo e colaboração**: demos, compartilhamento protegido, comentários ancorados.

**Uma biblioteca canônica estruturada** de 20 obras (MPB/samba/bossa/choro/jazz) que serve simultaneamente como enciclopédia, interlocutora e repositório de esqueletos clonáveis.

### 1.3 Princípios de design

1. **Obra antes de faixa, faixa antes de produção.**
1. **Teoria a serviço do compositor, não substituição dele.** Zero IA generativa.
1. **Foco estilístico: canção sofisticada.** MPB, samba, jazz, bossa, choro. Não trap, funk, EDM ou música erudita.
1. **Zero-maintenance infra.** Supabase + React + Vercel.
1. **Multi-artista desde o MVP.** Selo digital, não caderno pessoal.
1. **Compartilhamento sério.** Senha + expiração.
1. **Letra é opcional por faixa.**
1. **Multicamadas tempo-alinhadas como coração do produto.**
1. **Análise reativa desacoplada.** Observa, não age.
1. **Teclado antes do mouse.**
1. **A tradição é ativa, não enciclopédica.**
1. **Padrões são espelhos, não julgamentos.**
1. **Constraints são convites, não imposições.**
1. **Caminhos abandonados são patrimônio, não lixo.** Nenhuma ideia testada deve ser perdida.
1. **Linhagem é consciência, não obrigação.** Derivar é livre; registrar a origem é escolha do compositor.
1. **Vocabulário musical, sempre.** Nenhum termo técnico de versionamento aparece na UI (não "branch", "commit", "merge", "fork", "diff"). Termos adotados: Marco, Caminho, Combinação, Derivação, Comparação, Autoria.

### 1.4 Público-alvo

Compositores intermediários a avançados trabalhando com canção brasileira, jazz e adjacências. Produzem obra autoral, pensam álbum, usam referências canônicas como vocabulário, estão dispostos a se confrontar com seus próprios padrões.

### 1.5 Fora de escopo

- Geração de música/letra/harmonia por IA.
- DAW / gravação multicanal / mixagem.
- Distribuição para streaming.
- Colaboração síncrona em tempo real.
- Watermark de áudio (v2+).
- Estilos: trap, funk, rap, EDM, música erudita.
- Captura de melodia por voz (v1.5+).
- Repositório público do compositor (v2+).
- Navegação temporal entre edições (só entre marcos no MVP).

-----

## 2. Modelo conceitual

### 2.1 Hierarquia

```
Artist
  └─ Album
      └─ Track (com Caminho ativo atual)
          └─ Path (Caminho — linhagem de Marcos)
              └─ Milestone (Marco — snapshot nomeado da faixa)
                  └─ Section → Bar → Chords/Notes/Syllables

          Camadas transversais à faixa:
          ├─ Concept (texto + abordagem escolhida)
          ├─ References (canônicas, internas, externas)
          ├─ Notes (Markdown global ou por bar)
          ├─ Motifs (v1.1)
          ├─ Demos (áudios versionados)
          ├─ Credits (múltiplos por papel)
          ├─ Active Constraints
          └─ Derivation (linhagem opcional — faixa ou obra canônica de origem)

Sistemas globais do compositor:
  ├─ Constraints Library
  ├─ Espelho (análise longitudinal do artista)
  ├─ Diálogo (motor comparativo canônico)
  └─ Biblioteca Canônica
```

### 2.2 O canvas multicamadas — modelo mental central

Grade bidimensional:

- **Eixo X**: compassos agrupados por seção da forma.
- **Eixo Y**: camadas empilhadas verticalmente.

Camadas (ordem padrão):

1. **Forma** — rótulos de seção.
1. **Harmonia** — cifras estendidas.
1. **Função** — grau e função harmônica (análise).
1. **Melodia** — contorno colorido por relação com acorde.
1. **Letra** (se `has_lyrics`).
1. **Prosódia** — tônicas vs. tempos fortes (análise).
1. **Demos** — régua de cobertura.
1. **Anotações** — pins.

Cada camada colapsável. Default MVP: todas visíveis.

### 2.3 Granularidade de tempo (MVP)

Unidade atômica: **beat**. 4 em 4/4, 3 em 3/4. Posicionamento por `bar_id + beat_position` inteiro. Ticks fracionários em v1.5.

### 2.4 Marco e Caminho — o modelo temporal da faixa

Este é o modelo de versionamento, desenhado para esconder toda a complexidade técnica atrás de vocabulário musical.

**Marco (Milestone)**: um snapshot nomeado da faixa num momento escolhido pelo compositor. Contém todo o estado da faixa naquele instante: seções, bars, acordes, notas, letras. Marcos são criados **exclusivamente pelo compositor** via ação explícita ("Fixar marco"). Edições entre marcos formam um **rascunho vivo**, não-navegável retrospectivamente — ou seja, não há histórico de cada tecla; só existe o estado atual do rascunho e os marcos fixados.

**Caminho (Path)**: uma linhagem ordenada de marcos. Toda faixa começa com um Caminho chamado "Principal". O compositor pode, a partir de qualquer marco, criar um **Caminho alternativo** nomeado (ex: "versão em 3/4", "sem ponte", "reharm modal"). Caminhos alternativos são independentes: editar num não afeta o outro. O compositor escolhe qual Caminho está "ativo" em cada momento.

**Rascunho vivo (Draft)**: o estado editável atual da faixa, sempre referenciando o Caminho ativo. Quando o compositor clica "Fixar marco", o rascunho vivo vira um novo marco no topo do Caminho ativo.

**Combinação**: ação explícita em que o compositor traz elementos de um Caminho para outro — por camada (ex: "trazer harmonia do Caminho X para o Principal, manter o resto"). Nunca automática.

**Comparação**: visualização lado-a-lado de dois marcos ou dois Caminhos, com diferenças destacadas visualmente no canvas.

### 2.5 Derivação — linhagem da faixa

Uma nova faixa pode ser **derivada** de:

- Outra faixa do próprio artista.
- Outra faixa de artista do mesmo selo (v1.1).
- Uma obra canônica da biblioteca.
- Nada (faixa original).

A derivação registra a origem como referência permanente. É **opcional**: o compositor escolhe por derivação se quer declarar ou não. Se declara, aparece visivelmente no header da faixa ("Derivada de Corcovado — Jobim"); se não declara, a faixa é tratada como original.

Derivação pré-preenche a nova faixa com: forma, progressão harmônica, tonalidade (opcionalmente transposta), tempo, estilo-tag. Melodia e letra **não** são copiadas por padrão — a derivação é esqueleto, não plágio.

### 2.6 Camadas transversais

- **Conceito**: Markdown + abordagem escolhida. Painel lateral.
- **Referências**: internas, canônicas, URLs externas. Painel lateral.
- **Anotações**: Markdown global à faixa ou ancorado a compasso.
- **Motivos (v1.1+)**: entidades de primeira classe.
- **Demos**: áudios versionados, aba dedicada.
- **Créditos**: múltiplos por papel.
- **Constraints Ativas**.
- **Derivação**: linhagem opcional de origem.

### 2.7 Estados

- **Faixa**: `seed` → `sketching` → `developing` → `complete` → `archived`
- **Álbum**: `concept` → `in_progress` → `released` → `archived`

-----

## 3. Frameworks composicionais embutidos

### 3.1 Abordagens de composição (Concept)

```yaml
approaches:
  guinga:
    name: "Método Guinga"
    description: "Começar por uma célula melódica. A harmonia segue a melodia."
    suggested_focus_order: [melody, harmony, form, lyrics]
  jobim:
    name: "Método Jobim"
    description: "Começar pela harmonia. A melodia acomoda."
    suggested_focus_order: [harmony, melody, form, lyrics]
  chico:
    name: "Método Chico"
    description: "Começar pela letra e prosódia. A música nasce da fala."
    suggested_focus_order: [lyrics, melody, harmony, form]
  hermeto:
    name: "Método Hermeto"
    description: "Partir de um elemento extramusical — som, foto, frase, paisagem."
    suggested_focus_order: [concept, any]
```

Cada abordagem carrega prompts de entrada específicos para o Conceito.

### 3.2 Formas suportadas

```yaml
forms:
  aaba_32: "AABA (32 compassos) — jazz standard, bossa"
  abac: "ABAC — MPB, standards variantes"
  samba_cancao: "Samba-canção (Intro?, A, B, A', Coda?)"
  modal: "Forma modal (Vamp, Tema, Desenvolvimento, Retomada)"
  through_composed: "Através-composta — Chico, Edu, Guinga"
  binary: "Binária AB — choros"
  suite: "Suíte — jazz, MPB conceitual"
  free: "Forma livre — compositor define"
```

### 3.3 Arcos narrativos de álbum

```yaml
album_arcs:
  thematic_arc: "Exposição → Desenvolvimento → Clímax → Resolução"
  suite: "Suíte / movimentos ligados"
  song_cycle: "Ciclo de canções"
  landscape: "Álbum-paisagem"
  narrative: "Álbum-narrativo"
  collage: "Colagem conceitual"
```

### 3.4 Vocabulário harmônico

Cidadão de primeira classe: cifras estendidas (triade → 7M → 9/11/13 com alterações), baixos invertidos, análise funcional (grau, função, modal), substituições (tritônica, SubV, empréstimo modal, diminutos de passagem, pedais), voice leading (v1.1).

### 3.5 Análise prosódica (pt-BR)

Separação silábica, identificação de tônica, mapeamento tônicas/tempos fortes, rimas (toantes, consoantes, internas), contagem métrica.

-----

## 4. As seis matadoras

### 4.1 Atelier de Constraints

**O que é**: biblioteca curada de restrições composicionais produtivas, ativáveis por faixa.

**Filosofia**: constraints são tradição fértil — Stravinsky, Oulipo, jazz modal, partido alto. Compor sob restrição é estratégia antiga e poderosa.

#### 4.1.1 Categorias (exemplos)

**Harmônicas**: só acordes com sétima maior; nunca tocar a tônica; máximo 3 acordes distintos; modulação obrigatória a cada 4 compassos; progressão em pedal de dominante; só dominantes e tônicas; sem ii-V-I em nenhum momento.

**Melódicas**: âmbito de oitava limitado; melodia nunca toca a fundamental do acorde vigente; melodia só em tempos fracos; usar apenas 5 notas na faixa; nenhum salto maior que terça; motivo de 3 notas recorrente em toda seção A.

**Formais**: cada seção em modo diferente da mesma tônica; estrutura ABCA onde C nega tonalmente A; reprise da seção A nunca idêntica; coda em tonalidade de subdominante; forma em espelho ABCBA.

**Rítmicas**: compassos alternados 4/4 e 3/4; anacruse obrigatória; síncopa em todos os tempos 2; ritmo de tresillo como espinha; tempo muda 10% entre seções.

**Líricas**: toda rima interna, nunca final; sem palavras com mais de 2 sílabas; anáfora obrigatória a cada 4 versos; todas as tônicas em tempo forte; refrão em tempo verbal diferente das estrofes.

**Estruturais (álbum)**: nenhuma faixa na mesma tonalidade; álbum começa e termina no mesmo modo; faixas ímpares instrumentais, pares com letra; tempo decresce monotonicamente.

**Conceituais**: escrever como se fosse contemporâneo de Noel Rosa; emular densidade harmônica de Guinga; escrever para trio piano/baixo/bateria apenas; cada compasso tem exatamente um acorde.

**MVP**: 30 constraints implementadas. v1.1: 50+. v1.5: customizáveis pelo compositor.

#### 4.1.2 Mecânica de ativação

- **Desafio do dia**: 3 constraints aleatórias de categorias distintas para escolha.
- **Estou travado**: 1 constraint forte de categoria relevante à camada onde cursor está.
- **Navegação manual**: compositor escolhe.

Ao ativar, constraint aparece como badge no header da faixa. Cada constraint tem **verificador declarativo** reutilizando a infraestrutura do motor analítico. Violações geram alertas lilás no Observatório. Compositor pode violar com consciência (dismiss) ou ajustar. Múltiplas constraints simultâneas são permitidas.

### 4.2 Espelho (análise longitudinal)

**O que é**: dashboard dedicado por compositor que agrega estatística sobre toda a obra no Cancioneiro, revelando padrões inconscientes.

**Filosofia**: todo compositor tem vícios. A diferença entre compositor consciente e inconsciente é saber quais são os próprios. Cancioneiro, por ter o acervo inteiro sob análise estruturada, devolve essa consciência.

#### 4.2.1 Dimensões analisadas

**Tonalidade e modo** — distribuição, proporção maior/menor, uso de modos, tonalidades nunca usadas.

**Tempo e compasso** — distribuição BPM, fórmulas de compasso, correlações (ex: "seu tempo médio em faixas com letra é 78 BPM").

**Forma** — distribuição, comprimento médio de seção.

**Harmonia** — top 10 progressões recorrentes, cadências preferidas, frequência de acordes, substituições, densidade harmônica, ritmo harmônico.

**Melodia** — âmbito médio, distribuição de intervalos, direção predominante, uso de chord tones vs. tensions, nota mais frequente.

**Letra** (quando aplicável) — métrica poética, esquema rímico, vocabulário recorrente.

**Arco do álbum** (v1.1) — padrão de abertura/fechamento, posição usual da faixa-título, variação de tempo.

#### 4.2.2 Contraste com canônicos

Cada dimensão contrastada com compositores canônicos. Exemplos:

- "Seu âmbito melódico médio: 9 semitons. Jobim: 14. Guinga: 18."
- "73% das suas faixas começam com ii-V-I. Jobim: 32%. Chico: 18%. Monk: 5%."
- "Você nunca escreveu em 3/4. Jobim: 11% das obras."

Não é julgamento — é consciência.

#### 4.2.3 Alertas longitudinais

Quando trabalhando em nova faixa (toggle opcional):

- "Esta é a quinta faixa em F maior consecutiva."
- "A progressão Dm7-G7-CMaj7-Am7 aparece em 6 das suas 14 faixas."
- "Você não escreve em tonalidade menor há 8 faixas."

Cor verde no Observatório.

#### 4.2.4 Abas do Espelho

**MVP (3 abas)**: Panorama, Harmonia, Melodia.
**v1.1 (3 abas adicionais)**: Letra, Contraste Canônico, Territórios Inexplorados.

Rota dedicada: `/artists/:slug/espelho`.

### 4.3 Diálogo (tradição como interlocutor)

**O que é**: motor que compara em tempo real a faixa em desenvolvimento com obras da biblioteca canônica.

**Filosofia**: tradição só ensina quando próxima do problema. Ver que sua seção A tem estrutura similar à de Corcovado com diferença específica no compasso 6 é aprendizado contextual.

#### 4.3.1 Biblioteca canônica estruturada

Cada obra tem: metadados (compositor, título, ano, álbum), forma estruturada, tonalidade e modo, tempo e compasso, progressão completa por seção em cifra estendida, análise funcional por acorde, contorno melódico simplificado, métrica e rima (se tem letra), tags de estilo, comentário musicológico curto (200-400 palavras), link externo.

**Seed MVP (20 obras)** — curadoria deliberada:

- *Jobim (5)*: Corcovado, Wave, Desafinado, Triste, Águas de Março.
- *Chico (3)*: Construção, O Que Será, Pedro Pedreiro.
- *Guinga (2)*: Saci, Di Menor.
- *Milton (2)*: Cravo e Canela, Nada Será Como Antes.
- *Edu Lobo (1)*: Beatriz.
- *Ivan Lins (1)*: Dinorah.
- *Monk (2)*: 'Round Midnight, Well You Needn't.
- *Wayne Shorter (1)*: Footprints.
- *Bill Evans (1)*: Waltz for Debby.
- *Cartola (1)*: As Rosas Não Falam.
- *Pixinguinha (1)*: Carinhoso.

v1.1: 40-50 obras. v1.5: 100 obras. v2: crowdsourcing.

#### 4.3.2 Motor de similaridade estrutural

Dimensões: forma, tonalidade/modo (com transposição), progressão local (janela deslizante 4-8 acordes), cadência em posição equivalente, estilo, tempo/compasso.

Algoritmo MVP: indexa candidatos por forma + tonalidade; busca progressões similares em janela; score combinado; top 3 oferecidos.

Performance: <200ms em biblioteca de 20 obras.

#### 4.3.3 Modos de interação

**Modo passivo (default)**: painel lateral mostra sussurros durante a composição — *"Sua seção A parece com a A de Corcovado (80%). Ver?"*

**Modo ativo (compositor clica)**: visualização lado-a-lado com sua seção e a canônica (transposta para sua tonalidade), diferenças destacadas, análise inline dos acordes canônicos.

**Modo de consulta direta**: botão "o que a tradição faria aqui?" no cursor.

**Biblioteca navegável**: rota `/biblioteca` com filtros por compositor, forma, estilo, tonalidade, ano. Ficha de cada obra em `/biblioteca/:slug`.

#### 4.3.4 Comentário musicológico

Cada obra tem 200-400 palavras sobre **decisões composicionais**. Autoria humana do Victor (possivelmente com parceiro musicólogo). **Não gerar com IA** — a qualidade depende de autoria autêntica.

### 4.4 Versões (histórico vivo da faixa)

**O que é**: sistema de Marcos e Caminhos que torna toda faixa um grafo navegável de momentos e exploraçōes alternativas.

**Filosofia**: caminhos abandonados são patrimônio. Uma ideia testada e descartada hoje pode ser a resposta certa daqui a seis meses.

#### 4.4.1 Marcos

- Criados **manualmente** pelo compositor via ação "Fixar marco".
- Snapshot completo do estado da faixa (seções, bars, acordes, notas, letras).
- Nomeados pelo compositor (ex: "rascunho inicial", "com bridge modulando", "versão final do refrão").
- Opcionalmente descrição em Markdown (o "porquê").
- Imutáveis uma vez fixados.
- Visualizados como pontos numa timeline do Caminho ativo.

Edições entre marcos são rascunho vivo, **não-navegáveis retrospectivamente**. Se o compositor quiser preservar algo, fixa um marco. Isso mantém a UX simples e evita explosão de estado.

#### 4.4.2 Caminhos

- Toda faixa nasce com Caminho "Principal".
- A partir de qualquer marco, compositor pode **bifurcar** criando um Caminho alternativo nomeado.
- Exemplos reais de uso:
  - "sem letra" (versão instrumental)
  - "reharm modal" (harmonia reimaginada)
  - "em Bb" (transposição com ajustes)
  - "versão 3/4" (mesma matéria em compasso ternário)
  - "arranjo trio" (pensada para formação diferente)
- Caminhos alternativos são independentes: editar num não afeta o outro.
- Compositor escolhe qual Caminho está ativo (seletor no header).
- Cada Caminho tem seu próprio rascunho vivo e sequência de marcos.

#### 4.4.3 Comparação

Visualização lado-a-lado de dois marcos (do mesmo Caminho ou de Caminhos distintos). O canvas mostra:

- Coluna esquerda: marco A.
- Coluna direita: marco B.
- Diferenças destacadas por camada (cor indicando "mudou", "adicionou", "removeu").
- Navegação sincronizada (rolar um rola o outro).

#### 4.4.4 Combinação

Ação explícita em que o compositor traz elementos de um Caminho para outro. Nunca automática.

Mecânica:

1. Compositor está no Caminho X, clica "Combinar de outro Caminho".
1. Escolhe Caminho Y e marco de referência.
1. Interface pergunta **por camada**: "Trazer Forma? Harmonia? Melodia? Letra? Anotações?"
1. Compositor marca o que quer combinar.
1. Combinação aplicada ao rascunho vivo do Caminho X. Compositor revisa e fixa marco se quiser.

Combinação **não** mescla automaticamente camadas conflitantes — sempre sobrescreve o que foi marcado e mantém o resto.

#### 4.4.5 Navegação e UI

- **Timeline do Caminho ativo**: banda horizontal discreta abaixo do header da faixa, mostrando marcos em sequência com nomes.
- **Seletor de Caminho**: dropdown no header ("Principal ▼").
- **Criar Caminho alternativo**: a partir de um marco selecionado, botão "Bifurcar".
- **Ver grafo completo**: modal ou rota `/.../tracks/:n/versoes` mostrando todos os Caminhos e seus marcos em visualização de árvore (D3 tree layout).
- **Voltar a marco**: dupla interpretação:
  - "Ver" marco X: canvas renderiza em modo somente-leitura aquele estado.
  - "Retomar a partir de" marco X: cria novo Caminho alternativo a partir dele, porque não podemos sobrescrever marcos fixados.

#### 4.4.6 Limites no MVP

- **Sem navegação temporal entre edições** dentro do rascunho — só entre marcos.
- **Sem limite duro** de marcos ou Caminhos, mas UI sugere nomear para não se perder.
- **Combinação só por camada** — não há combinação granular por bar ou beat no MVP.
- v1.1: combinação granular; grafo de Caminhos visível por default.

### 4.5 Derivação (fork explícito)

**O que é**: criar nova faixa usando outra faixa (própria ou canônica) como ponto de partida.

**Filosofia**: compositores sempre "citaram" uns aos outros. Caetano dialoga com João, Chico com Noel, Djavan com Milton. No Cancioneiro, essa prática é explícita, opcional e operacional.

#### 4.5.1 Fontes de derivação

- **Faixa própria** (MVP).
- **Obra canônica da biblioteca** (MVP).
- **Faixa de outro artista do mesmo selo** (v1.1).
- **Faixa de artista externo via repositório público** (v2+).

#### 4.5.2 O que é copiado

Por default, derivação copia apenas o **esqueleto**:

- Forma (seções e comprimentos).
- Progressão harmônica completa.
- Tonalidade (opcionalmente transposta no momento da derivação).
- Tempo e compasso.
- Tags de estilo.

**Não copia por default**:

- Melodia (precisa ser escrita).
- Letra (precisa ser escrita).
- Conceito, referências, notas, demos, motivos, marcos anteriores.

Compositor pode optar por **derivação expandida** que copia também melodia e/ou letra — mas a UI avisa que isso compromete a originalidade autoral.

#### 4.5.3 Linhagem opcional

No momento da derivação, compositor escolhe:

- **Com linhagem**: nova faixa registra origem permanentemente. Aparece visivelmente no header ("Derivada de Corcovado — Jobim"). Fica também visível nos créditos da faixa.
- **Sem linhagem**: nova faixa é tratada como original. Nenhum registro de origem.

Ambas são legítimas. "Sem linhagem" não é plágio — é o compositor assumindo que o ponto de partida é seu (prática antiquíssima em jazz de "tirar mudanças" de standards sem citar).

#### 4.5.4 UX de derivação

**Derivar de faixa própria**: botão "Derivar esta faixa" no menu da faixa → modal (nome da nova faixa, álbum destino, transposição opcional, expandida sim/não, linhagem sim/não) → nova faixa criada com rascunho preenchido.

**Derivar de obra canônica**: na ficha da obra canônica na biblioteca, botão "Derivar esta obra" → mesmo modal → nova faixa criada.

**Visualização de linhagem**: se declarada, aparece como badge no header da faixa ("↘ Corcovado — Jobim") clicável, abrindo a obra de origem lado-a-lado para consulta durante a composição.

### 4.6 Propostas (colaboração por sugestão) — v1.5

**O que é**: um parceiro externo acessa uma faixa via link especial e pode **propor mudanças concretas**, ao invés de apenas comentar. O dono vê a proposta como diff visual no canvas e aceita/rejeita por camada.

**Filosofia**: comentário descreve a mudança; proposta **é** a mudança candidata. Em música de parceria, "e se a gente fizesse assim aqui?" vira uma proposta ancorada e revisável.

#### 4.6.1 Mecânica (v1.5)

1. Dono da faixa gera um **link de colaboração** (variante de share link com permissão de proposta).
1. Parceiro abre o link, autentica (conta do Cancioneiro ou identificação leve).
1. Parceiro vê a faixa em modo de composição somente-para-propor: todas as edições feitas por ele ficam num **Caminho-proposta** isolado.
1. Parceiro fixa marcos, escreve mudanças, descreve o que fez em nota.
1. Parceiro submete "Proposta" ao dono.
1. Dono recebe notificação, abre visualização **diff**: seu Caminho atual × Caminho-proposta do parceiro.
1. Dono aceita por camada, por seção, ou integralmente. Rejeita com nota opcional.
1. Aceitação gera novo marco no Caminho do dono com créditos ao parceiro (link em `credits`).

#### 4.6.2 Preparação no MVP

A arquitetura MVP precisa deixar Propostas viáveis sem implementar a UX completa. Isso significa:

- Tabela `track_paths` já suporta paths com `path_type` (principal, alternativo, proposta).
- `credits` já aceita atribuição por marco (campo `milestone_id`).
- `share_links` preparado para evoluir com `permission_level`.

Implementação completa da UX de Propostas: **v1.5**.

-----

## 5. Arquitetura técnica

### 5.1 Stack

- **Frontend**: React 18 + Vite + TypeScript strict
- **Styling**: Tailwind CSS
- **Estado UI**: Zustand com subscribe seletivo
- **Estado servidor**: TanStack Query
- **Validação**: zod em todos os limites
- **Auth + DB + Storage**: Supabase
- **Áudio demos**: WaveSurfer.js v7
- **Playback sintetizado**: Tone.js + samples + 3 grooves (MVP)
- **Teoria musical**: `@tonaljs/tonal`
- **Visualizações**: D3.js (Espelho dashboard, grafo de Versões, voice leading v1.1)
- **Editor de texto**: Tiptap
- **Prosódia pt-BR**: `hyphen-pt` + regras próprias
- **Deploy**: Vercel + Supabase

### 5.2 Modelo de dados

```sql
-- PERFIS E ARTISTAS ---------------------------------------------------

create table profiles (
  id uuid primary key references auth.users(id),
  display_name text not null,
  role text not null check (role in ('admin','artist','viewer')) default 'artist',
  created_at timestamptz default now()
);

create table artists (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  name text not null,
  bio text,
  avatar_url text,
  created_at timestamptz default now()
);

create table artist_members (
  artist_id uuid references artists(id) on delete cascade,
  profile_id uuid references profiles(id) on delete cascade,
  role text check (role in ('owner','collaborator')) default 'owner',
  primary key (artist_id, profile_id)
);

-- ÁLBUNS -----------------------------------------------------

create table albums (
  id uuid primary key default gen_random_uuid(),
  artist_id uuid references artists(id) on delete cascade not null,
  slug text not null,
  title text not null,
  concept_text text,
  narrative_arc text,
  cover_art_url text,
  status text check (status in ('concept','in_progress','released','archived')) default 'concept',
  release_date date,
  created_at timestamptz default now(),
  updated_at timestamptz default now(),
  unique (artist_id, slug)
);

-- FAIXAS COM VERSIONAMENTO (Matadora 4 e 5) --------------------------

create table tracks (
  id uuid primary key default gen_random_uuid(),
  album_id uuid references albums(id) on delete cascade not null,
  position int not null,
  title text not null,
  state text check (state in ('seed','sketching','developing','complete','archived')) default 'seed',
  approach text,
  form_id text,
  key_signature text,
  tempo_bpm int,
  time_signature text,
  style_tags text[],
  concept_text text,
  has_lyrics boolean default false,
  layer_visibility jsonb,
  dialogo_enabled boolean default true,
  active_path_id uuid,                      -- qual Caminho está ativo agora
  -- Derivação (linhagem opcional)
  derived_from_track_id uuid references tracks(id),
  derived_from_canonical_id uuid,           -- referência a canonical_works
  derivation_metadata jsonb,                -- { transposition, expanded, declared }
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

create table track_paths (
  id uuid primary key default gen_random_uuid(),
  track_id uuid references tracks(id) on delete cascade not null,
  label text not null,                      -- "Principal", "em 3/4", "sem letra"
  description text,
  parent_milestone_id uuid,                 -- marco de onde bifurcou (null = path principal)
  path_type text check (path_type in ('main','alternative','proposal')) default 'alternative',
  draft_state jsonb,                        -- rascunho vivo atual deste Caminho
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- Chave estrangeira tardia (evita ciclo na criação)
alter table tracks add constraint fk_active_path foreign key (active_path_id) references track_paths(id);

create table track_milestones (
  id uuid primary key default gen_random_uuid(),
  path_id uuid references track_paths(id) on delete cascade not null,
  position int not null,                    -- ordem no caminho
  label text not null,                      -- "rascunho inicial", "com bridge modulando"
  description_markdown text,
  snapshot jsonb not null,                  -- estado completo da faixa nesse momento
  created_by uuid references profiles(id) not null,
  created_at timestamptz default now(),
  unique (path_id, position)
);

-- SNAPSHOT FORMAT (dentro de milestones.snapshot):
-- {
--   sections: [{ label, bars_count, bars: [{ chords:[...], melody:[...], lyrics:{...}, notes_anchored:[...] }] }],
--   form_id, key_signature, tempo_bpm, time_signature, has_lyrics,
--   active_constraints: [...]
-- }
-- O rascunho vivo (track_paths.draft_state) usa o mesmo formato.

-- ESTRUTURA TEMPO-ALINHADA (tabelas derivadas — só preenchidas para path/milestone ativo para consulta rápida) ------
-- Estratégia: o "estado canônico" da faixa é o rascunho vivo (JSONB) do Caminho ativo.
-- As tabelas abaixo são um cache denormalizado opcional para queries analíticas longitudinais.
-- No MVP, podemos operar 100% com JSONB e gerar stats longitudinais a partir daí.

-- Observação: versão simplificada — se perf exigir, v1.1 introduz tabelas relacionais derivadas.

-- CAMADAS TRANSVERSAIS (nível de faixa, não de path/milestone) -------

create table track_notes (
  id uuid primary key default gen_random_uuid(),
  track_id uuid references tracks(id) on delete cascade not null,
  bar_ref jsonb,                            -- { section_pos, bar_pos } ou null
  body_markdown text not null,
  created_at timestamptz default now()
);

create table track_references (
  id uuid primary key default gen_random_uuid(),
  track_id uuid references tracks(id) on delete cascade not null,
  kind text check (kind in ('internal_track','youtube','spotify','canonical','text','image')) not null,
  target_track_id uuid references tracks(id),
  canonical_work_id uuid references canonical_works(id),
  url text,
  title text,
  note text,
  created_at timestamptz default now()
);

create table motifs (
  id uuid primary key default gen_random_uuid(),
  track_id uuid references tracks(id) on delete cascade not null,
  label text not null,
  notes_definition jsonb not null,
  created_at timestamptz default now()
);

-- CONSTRAINTS (Matadora 1) -------------------------------------------

create table constraints_library (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  name text not null,
  category text check (category in ('harmonic','melodic','formal','rhythmic','lyric','structural','conceptual')) not null,
  description text not null,
  rule_definition jsonb not null,
  difficulty text check (difficulty in ('easy','medium','hard')) default 'medium',
  tradition_examples jsonb,
  is_official boolean default true,
  created_by uuid references profiles(id),
  created_at timestamptz default now()
);

create table track_active_constraints (
  track_id uuid references tracks(id) on delete cascade not null,
  constraint_id uuid references constraints_library(id) on delete cascade not null,
  activated_at timestamptz default now(),
  dismissed_violations jsonb,
  primary key (track_id, constraint_id)
);

-- BIBLIOTECA CANÔNICA (Matadora 3 e Derivação) -----------------------

create table canonical_works (
  id uuid primary key default gen_random_uuid(),
  slug text unique not null,
  composer text not null,
  title text not null,
  year int,
  album text,
  key_signature text,
  tempo_bpm int,
  time_signature text,
  form_id text,
  style_tags text[],
  musicological_comment text,
  external_url text,
  structure jsonb not null,                 -- mesma forma do snapshot
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- ESPELHO (Matadora 2) — cache longitudinal -------------------------

create table artist_longitudinal_stats (
  artist_id uuid primary key references artists(id) on delete cascade,
  last_computed_at timestamptz default now(),
  stats jsonb not null,
  is_stale boolean default false
);

-- DEMOS E CRÉDITOS ---------------------------------------------------

create table demos (
  id uuid primary key default gen_random_uuid(),
  track_id uuid references tracks(id) on delete cascade not null,
  label text not null,
  storage_path text not null,
  duration_seconds numeric,
  file_size_bytes bigint,
  mime_type text,
  recorded_at date,
  notes text,
  is_primary boolean default false,
  created_at timestamptz default now()
);

create table credits (
  id uuid primary key default gen_random_uuid(),
  subject_type text check (subject_type in ('track','album','milestone')) not null,
  subject_id uuid not null,
  credited_name text not null,
  linked_profile_id uuid references profiles(id),
  role text not null,
  position int default 0
);

-- COMENTÁRIOS E COMPARTILHAMENTO -------------------------------------

create table comments (
  id uuid primary key default gen_random_uuid(),
  subject_type text check (subject_type in ('artist','album','track','demo')) not null,
  subject_id uuid not null,
  author_profile_id uuid references profiles(id),
  author_display_name text,
  body text not null,
  audio_timestamp_seconds numeric,
  bar_ref jsonb,
  created_at timestamptz default now()
);

create table share_links (
  id uuid primary key default gen_random_uuid(),
  token text unique not null,
  subject_type text check (subject_type in ('album','track')) not null,
  subject_id uuid not null,
  password_hash text,
  expires_at timestamptz,
  allow_comments boolean default false,
  permission_level text check (permission_level in ('read','comment','propose')) default 'read',  -- v1.5
  created_by uuid references profiles(id) not null,
  created_at timestamptz default now(),
  last_accessed_at timestamptz,
  access_count int default 0
);

create table share_access_log (
  id uuid primary key default gen_random_uuid(),
  share_link_id uuid references share_links(id) on delete cascade not null,
  accessed_at timestamptz default now(),
  ip_hash text,
  user_agent text
);
```

### 5.3 Modelo de estado: snapshot JSONB como fonte da verdade

**Decisão arquitetural chave**: o estado de uma faixa num dado Marco é um **único documento JSONB** com toda a estrutura (forma, seções, bars, acordes, notas, letras, constraints ativas). Isso simplifica drasticamente:

- Criar um Marco = serializar o rascunho vivo para JSONB e inserir em `track_milestones`.
- Carregar um Marco = deserializar JSONB.
- Comparar dois Marcos = diff estrutural em JSONB.
- Combinar Caminhos = merge seletivo por caminho no JSONB.
- Bifurcar Caminho = copiar Marco como primeiro Marco do novo Caminho.

Trade-off aceito: queries analíticas longitudinais (Espelho) precisam iterar sobre JSONB de muitos marcos. No MVP com dezenas de faixas por artista, performance é aceitável. Se virar gargalo em v1.5, introduzimos tabelas relacionais denormalizadas como cache.

### 5.4 Arquitetura de módulos

```
src/lib/composition/
├── model/
│   ├── types.ts                       # tipos do modelo (snapshot, path, milestone)
│   ├── snapshot.ts                    # serializar/deserializar JSONB
│   ├── store.ts                       # Zustand store (rascunho vivo)
│   └── mutations.ts                   # mutadores puros sobre o rascunho
│
├── versioning/                        # MATADORA 4 (Versões)
│   ├── types.ts                       # Path, Milestone, Comparison
│   ├── milestone.ts                   # criar, ler, comparar marcos
│   ├── path.ts                        # bifurcar, ativar, listar caminhos
│   ├── combine.ts                     # combinação seletiva por camada
│   ├── diff.ts                        # diff estrutural entre snapshots
│   └── index.ts
│
├── derivation/                        # MATADORA 5 (Derivação)
│   ├── types.ts                       # DerivationSource, DerivationOptions
│   ├── derive.ts                      # criar nova faixa derivada
│   ├── transpose.ts                   # transposição de snapshot
│   └── index.ts
│
├── analysis/
│   ├── chord-parser.ts
│   ├── harmony-analysis.ts
│   ├── melody-analysis.ts
│   ├── prosody-pt-br.ts
│   ├── cross-layer-checks.ts
│   └── index.ts
│
├── constraints/                       # MATADORA 1
│   ├── types.ts
│   ├── registry.ts
│   ├── verifier.ts
│   ├── rules/
│   └── index.ts
│
├── longitudinal/                      # MATADORA 2 (Espelho)
│   ├── types.ts
│   ├── aggregator.ts
│   ├── metrics/
│   ├── canonical-contrast.ts
│   └── index.ts
│
├── canonical/                         # MATADORA 3 (Diálogo)
│   ├── types.ts
│   ├── loader.ts
│   ├── similarity.ts
│   ├── index.ts
│   └── data/
│
└── playback/
    ├── engine.ts
    ├── voicing.ts
    ├── grooves/
    └── scheduler.ts
```

Regra arquitetural: `lib/composition/` não importa React. Pure logic, testável com Vitest.

### 5.5 Fluxo reativo e performance

1. Compositor edita o rascunho vivo do Caminho ativo.
1. Mutação aplicada ao store.
1. Seletores memoizados detectam mudança.
1. `analyzeTrack()` recalcula análises locais (harmônica, melódica, prosódica, cross-layer).
1. Se houver constraints ativas, `verifyAllActive()` roda.
1. Se `dialogo_enabled`, `findSimilar()` busca obras canônicas (debounced 500ms).
1. Mudanças marcam `artist_longitudinal_stats.is_stale = true` (recomputado em background).
1. Quando compositor clica "Fixar marco", rascunho é snapshotado em `track_milestones`.

**Performance**:

- Análise de faixa atual: <50ms.
- Diálogo canônico: <200ms (debounced).
- Criar marco: <300ms (serialização + insert).
- Comparação entre marcos: <100ms.
- Recomputação longitudinal: em background, até alguns segundos sem travar UI.

### 5.6 Playback (MVP: 3 grooves; v1.1: 5 grooves)

Tone.js + voicing jazz/MPB + samples piano + violão nylon.

**MVP**: bossa, samba, swing.
**v1.1**: valsa, bolero.

Controles: play/pause (espaço), loop seção/bar, mute por camada, velocidade, metrônomo, contagem.

### 5.7 Segurança e acesso

RLS em todas as tabelas:

- `artists`, `albums`, `tracks`, `track_paths`, `track_milestones`, camadas: por membership ao artista; admin vê tudo.
- `constraints_library`, `canonical_works`: leitura pública; escrita admin.
- `track_active_constraints`, `artist_longitudinal_stats`: por membership.
- `share_links`: criador + admin.
- `comments`: por share link válido ou membership.

Tokens de share: 16+ chars base62, server-side. Senha bcrypt. Expiração validada.

### 5.8 Storage

- `covers`: público, 5MB, JPG/PNG/WebP.
- `demos`: privado, URL assinada 1h, 20MB/arquivo, 500MB/faixa, MP3/WAV/FLAC.

-----

## 6. UX / Telas

### 6.1 Rotas

```
/                                              landing / login gate
/login
/dashboard                                     artistas + álbuns recentes
/admin                                         (role=admin)
/artists/:slug                                 perfil do artista
/artists/:slug/espelho                         Espelho (Matadora 2)
/artists/:slug/albums/:slug                    álbum
/artists/:slug/albums/:slug/tracks/:n          faixa (canvas multicamadas)
/artists/:slug/albums/:slug/tracks/:n/versoes  grafo de Versões (Matadora 4)
/biblioteca                                    biblioteca canônica (Matadora 3)
/biblioteca/:slug                              obra canônica (ficha + derivar)
/constraints                                   biblioteca de constraints (Matadora 1)
/share/:token                                  público
/settings
```

### 6.2 Dashboard

Artistas gerenciados, álbuns recentes, CTA novo álbum. Card "Espelho disponível" se acervo tem ≥ 5 faixas.

### 6.3 Visão de álbum

Três colunas desktop: metadados + lista faixas (drag-drop) + comentários. Cada faixa mostra estado, demo primário, indicador de letra, indicador de derivação se declarada.

### 6.4 Visão de faixa — canvas multicamadas

**Header sticky (com Versões e Derivação integrados)**:

```
[←] [Título da Faixa] [estado]    [Caminho: Principal ▼]  [Marco: rascunho inicial]   [📌 Fixar marco] [🔀 Bifurcar] [▶ Play] [🔗 Share]
```

Se faixa tem derivação declarada: badge abaixo do título "↘ Derivada de Corcovado — Jobim" clicável.

Badges de constraints ativas à direita do título.

**Timeline discreta de Marcos** (banda horizontal fina abaixo do header):

```
● rascunho inicial — ● com bridge — ● refrão revisto — [rascunho vivo atual]
```

Clicar em marco → dropdown: "Ver" (somente leitura), "Retomar" (cria novo Caminho), "Combinar deste marco".

**Sidebar esquerda**: toggles de camadas. Abaixo, botões das matadoras:

- 🎯 Atelier
- 🌊 Diálogo
- 🪞 Espelho (alertas longitudinais on/off para esta faixa)
- 🔀 Versões (abrir grafo completo)
- ↘ Derivar (criar nova faixa a partir desta)

**Canvas central**: grade multicamadas (como v0.4).

**Painel contextual direito** (abas):

- Conceito
- Referências
- Motivos
- Atelier (constraints ativas + biblioteca)
- Diálogo (matches canônicos)
- Observatório (alertas agregados)

**Observatório — paleta de alertas**:

- 🟡 amarelo — atenção (prosódia, avoid note, inconsistência)
- 🔵 azul — observação neutra
- 🟣 roxo — padrão estrutural
- 🟢 verde — padrão longitudinal (Espelho)
- 🟪 lilás — violação de constraint ativa
- 🌊 azul especial — sussurro do Diálogo

### 6.5 Grafo de Versões — nova tela

Rota `/.../tracks/:n/versoes`. Visualização em árvore (D3 tree layout):

- Nó raiz: primeiro marco do Caminho Principal.
- Nós filhos: marcos subsequentes.
- Ramos: Caminhos alternativos bifurcando.
- Cada nó mostra: label do marco, data, quantas camadas têm conteúdo.
- Clicar num nó: opções "Ver", "Retomar", "Combinar com Caminho ativo".
- Drag para reorganizar visual (não afeta dados).
- Botão "Comparar" seleciona 2 nós para diff.

### 6.6 Espelho

Rota `/artists/:slug/espelho`.

**MVP (3 abas)**:

- **Panorama**: 5-7 cards com estatísticas reveladoras, comparadas com canônicos.
- **Harmonia**: top 10 progressões, cadências, frequência de acordes, substituições.
- **Melodia**: âmbito, intervalos, contornos típicos.

**v1.1 (3 abas adicionais)**: Letra, Contraste Canônico (escolher 1-3 canônicos), Territórios Inexplorados.

### 6.7 Biblioteca canônica

Rota `/biblioteca`. Filtros por compositor, forma, estilo, tonalidade, ano. Grid.

Rota `/biblioteca/:slug`: ficha completa com metadados, forma estruturada, progressão analisada, contorno melódico, letra (se houver), comentário musicológico, link externo. Botões: "Usar como referência em faixa", "Derivar esta obra" (→ cria nova faixa com modal de derivação).

### 6.8 Biblioteca de constraints

Rota `/constraints`. Categorias navegáveis. CTA "Desafio do dia" (3 random).

### 6.9 Visão pública (share link)

Canvas **nunca** mostrado em público. Apenas áudio, letra (se houver), créditos, comentários.

### 6.10 Admin

Gestão de artistas, álbuns, faixas. Adicionar/editar obras canônicas. Gerenciar biblioteca de constraints. Links, acessos, storage.

### 6.11 Identidade visual

- Tipografia: serifa título (Playfair/Cormorant), sans UI (Inter/IBM Plex), mono cifras (JetBrains Mono).
- Paleta: off-white fundo (#FAF7F2), preto tipográfico (#1A1A1A), acento morno (burgundy #7A2E3E ou azul petróleo #2C4A5E).
- Paleta análise: verde (chord tone), amarelo (tensão), laranja (avoid), cinza (cromatismo), lilás (constraint), verde (longitudinal), azul especial (diálogo).
- Ícones: Lucide.
- Espaçamento generoso.
- Dark mode disponível, não default.

-----

## 7. Roadmap faseado

### 7.1 MVP (22-24 semanas)

**Bloco 1 — Fundação (semanas 1-3)**

- Setup stack, schema completo, RLS, auth, layout base.
- CRUDs básicos (artista, álbum, faixa).
- Admin mínimo.

**Bloco 2 — Motores analíticos (semanas 4-7)**

- `composition/model/` (snapshot JSONB, store, mutações).
- `composition/analysis/` completo.
- Testes Vitest ≥ 80%.

**Bloco 3 — Canvas multicamadas (semanas 8-11)**

- Canvas shell + seções + bars + todas as camadas editáveis.
- Análise inline, Observatório, zoom, foco, atalhos.

**Bloco 4 — Playback (semanas 12-14)**

- Tone.js + voicing + 3 grooves (bossa, samba, swing).
- Samples, lazy load, sincronização visual.

**Bloco 5 — Matadora 4 (Versões) (semanas 15-17)**

- `composition/versioning/` com milestone, path, combine, diff.
- UI: header com seletor de Caminho, timeline de Marcos, ações (Fixar/Bifurcar/Retomar/Combinar).
- Grafo de Versões (rota dedicada).
- Comparação lado-a-lado entre marcos.

**Bloco 6 — Matadora 5 (Derivação) (semana 18)**

- `composition/derivation/` (derivar de faixa própria ou canônica, transposição).
- UI: botão Derivar, modal com opções, badge de linhagem no header.

**Bloco 7 — Matadora 1 (Atelier de Constraints) (semanas 19-20)**

- `composition/constraints/` com registry, verifier, 30 rules iniciais.
- UI: biblioteca navegável, ativação, badges, alertas no Observatório, Desafio do dia.

**Bloco 8 — Matadora 3 (Diálogo) (semanas 20-22)**

- `composition/canonical/` com loader, similarity engine.
- 20 obras em JSON (dados estruturados).
- Comentários musicológicos das 20 obras (trabalho paralelo do Victor desde a semana 1).
- UI: biblioteca browse, ficha com derivação, painel Diálogo no canvas, comparação lado-a-lado.

**Bloco 9 — Matadora 2 (Espelho) (semanas 22-23)**

- `composition/longitudinal/` com aggregator e ~12 métricas.
- Job background de recomputação.
- UI Espelho: 3 abas (Panorama, Harmonia, Melodia).
- Alertas longitudinais opcionais no Observatório.

**Bloco 10 — Acervo e compartilhamento (semana 24)**

- Upload demos + WaveSurfer.
- Comentários.
- Share links.
- Visão pública.
- Deploy produção.

**Paralelismos possíveis**: comentários musicológicos, curadoria das 20 obras e design da biblioteca podem ser trabalho paralelo das semanas 1-20.

### 7.2 v1.1 (6-8 semanas)

- **Versões**: combinação granular por bar/beat; grafo visível por default.
- **Derivação**: fork de faixa de outro artista do selo.
- **Atelier**: 50+ constraints.
- **Diálogo**: biblioteca expandida para 40-50 obras; voice leading visualizado.
- **Espelho**: 3 abas adicionais (Letra, Contraste Canônico, Territórios).
- **Playback**: 5 grooves (valsa, bolero).
- Reharm sugerido contextual.
- Motivos como entidades de primeira classe.
- Comentários ancorados a bar no canvas e a timestamp em demos.
- Export MusicXML + PDF.

### 7.3 v1.5 (8-10 semanas)

- **Matadora 6 (Propostas)**: UX completa de colaboração por proposta de mudança.
- Piano roll editor.
- Render partitura via OpenSheetMusicDisplay.
- Biblioteca canônica 100 obras.
- Arco narrativo do álbum com visualização.
- Ticks (síncopa real).
- Captura de melodia por voz (pitch detection).
- Constraints customizáveis pelo compositor.

### 7.4 v2+ (especulativo)

- **Repositório público do compositor**: acervo opcional publicamente forkable, com atribuição e linhagem transparente. Grafo de influência navegável entre compositores.
- Crowdsourcing da biblioteca canônica.
- Watermark áudio.
- Import MusicXML, Export MIDI.
- Integração com DAWs.
- App mobile.
- Outros idiomas para prosódia.

-----

## 8. Diretrizes para o Claude Code

### 8.1 Estrutura de pastas

```
cancioneiro/
├── src/
│   ├── app/
│   │   ├── (public)/
│   │   ├── (authenticated)/
│   │   │   ├── dashboard/
│   │   │   ├── artists/
│   │   │   │   └── [slug]/
│   │   │   │       ├── espelho/
│   │   │   │       └── albums/
│   │   │   │           └── [slug]/
│   │   │   │               └── tracks/
│   │   │   │                   └── [position]/
│   │   │   │                       └── versoes/
│   │   │   ├── biblioteca/
│   │   │   └── constraints/
│   │   └── share/
│   ├── components/
│   │   ├── ui/
│   │   ├── canvas/
│   │   │   ├── Canvas.tsx
│   │   │   ├── layers/
│   │   │   ├── Bar.tsx, Section.tsx
│   │   │   ├── Observatory.tsx
│   │   │   ├── MilestoneTimeline.tsx        # Matadora 4
│   │   │   ├── PathSelector.tsx             # Matadora 4
│   │   │   ├── AtelierPanel.tsx             # Matadora 1
│   │   │   └── DialogoPanel.tsx             # Matadora 3
│   │   ├── versioning/                      # Matadora 4
│   │   │   ├── VersionGraph.tsx
│   │   │   ├── ComparisonView.tsx
│   │   │   └── CombineDialog.tsx
│   │   ├── derivation/                      # Matadora 5
│   │   │   ├── DeriveDialog.tsx
│   │   │   └── LineageBadge.tsx
│   │   ├── espelho/                         # Matadora 2
│   │   ├── biblioteca/                      # Matadora 3
│   │   ├── constraints/                     # Matadora 1
│   │   ├── album/
│   │   ├── shared/
│   │   └── audio/
│   ├── lib/
│   │   ├── composition/                     # ver 5.4
│   │   ├── supabase/
│   │   ├── frameworks/
│   │   └── utils/
│   ├── stores/
│   ├── hooks/
│   └── types/
├── public/
│   ├── samples/
│   └── canonical-data/
├── supabase/
│   └── migrations/
├── tests/
│   ├── unit/
│   └── e2e/
├── docs/
│   ├── canonical-works/                     # comentários musicológicos
│   └── constraints-catalog/
└── CLAUDE.md
```

### 8.2 CLAUDE.md — conteúdo essencial

- **Identidade**: instrumento de composição para compositores de canção brasileira e jazz; zero IA generativa; seis matadoras (Atelier, Espelho, Diálogo, Versões, Derivação, Propostas — esta em v1.5).
- **Stack**: React 18 + TS strict + Vite + Tailwind + Supabase + Tone.js + @tonaljs/tonal + WaveSurfer v7 + Tiptap + D3.
- **Convenções**:
  - TypeScript strict.
  - Zod em todos os limites.
  - React Query para Supabase.
  - RLS sempre ativado.
  - `lib/composition/` é pure logic — sem React.
  - Testes Vitest ≥ 80% em `lib/composition/`.
  - Playwright em fluxos críticos.
- **Regras de ouro**:
  - Nenhuma IA generativa.
  - **Vocabulário musical em toda UI**. Proibido uso de "branch", "commit", "merge", "fork", "diff" na UI. Use "Caminho", "Marco", "Combinação", "Derivação", "Comparação".
  - Densidade alta com elegância.
  - Performance: análise <50ms; diálogo <200ms; criar marco <300ms; playback sem glitch em 50+ compassos.
  - Tradição é ativa, não enciclopédica.

### 8.3 Ordem de implementação estritamente recomendada

1. Schema Supabase + migrations + RLS. Validar.
1. Auth shell + rotas autenticadas + layout base.
1. CRUDs básicos (artista, álbum, faixa).
1. `lib/composition/analysis/chord-parser.ts` + testes.
1. `lib/composition/analysis/harmony-analysis.ts` + testes.
1. `lib/composition/analysis/prosody-pt-br.ts` + testes.
1. `lib/composition/analysis/melody-analysis.ts` + testes.
1. `lib/composition/analysis/cross-layer-checks.ts` + testes.
1. `lib/composition/model/` — snapshot JSONB, store, mutações + testes.
1. Canvas shell.
1. HarmonyLayer.
1. MelodyLayer.
1. LyricsLayer + ProsodyLayer.
1. Demais camadas.
1. Observatório.
1. Modos de foco, zoom, atalhos.
1. `lib/composition/playback/` — engine + voicing.
1. 3 grooves (bossa, samba, swing).
1. Sincronização visual playback.
1. **`lib/composition/versioning/`** — milestone, path, combine, diff + testes.
1. **UI de Versões: seletor de Caminho, timeline de Marcos, ações Fixar/Bifurcar/Retomar.**
1. **Grafo de Versões (rota /…/versoes).**
1. **Comparação lado-a-lado e Combinação.**
1. **`lib/composition/derivation/`** + testes.
1. **UI de Derivação: botão, modal, badge de linhagem.**
1. `lib/composition/constraints/` + 30 rules + testes.
1. Biblioteca de constraints UI + Desafio do dia.
1. `lib/composition/canonical/` — loader + similarity + testes.
1. Dados das 20 obras canônicas em JSON.
1. Comentários musicológicos das 20 obras (Victor, em paralelo).
1. Biblioteca canônica UI + Derivação de obra canônica + painel Diálogo.
1. `lib/composition/longitudinal/` — aggregator + 12 métricas + testes.
1. Job background de recomputação.
1. Espelho UI (3 abas MVP).
1. Alertas longitudinais no Observatório.
1. Demos + WaveSurfer + upload.
1. Comentários.
1. Share links + visão pública.
1. Admin completo.
1. Polimento e deploy.

### 8.4 Módulos críticos

**`composition/analysis/`**: parser de cifra, análise harmônica, prosódia pt-BR, análise melódica, cross-layer. Detalhes iguais à v0.4.

**`composition/model/snapshot.ts`**: funções `serialize(rawModel): SnapshotJSON` e `deserialize(json): Model`. Idempotentes. Versionamento de schema embutido no próprio JSONB (`schema_version: 1`) para permitir migração futura.

**`composition/versioning/milestone.ts`**:

- `createMilestone(pathId, label, description): Milestone` — snapshotia rascunho atual.
- `loadMilestone(id): Snapshot` — carrega estado.
- `compareMilestones(a, b): Comparison` — diff estrutural.

**`composition/versioning/path.ts`**:

- `forkPath(fromMilestoneId, newLabel): Path` — bifurca a partir de marco.
- `activatePath(trackId, pathId): void` — ativa caminho (atualiza `tracks.active_path_id`).
- `listPaths(trackId): Path[]`.

**`composition/versioning/combine.ts`**:

- `combinePaths(destPathId, srcPathId, srcMilestoneId, layers: Layer[]): void` — traz camadas selecionadas.
- Nunca mescla automaticamente — sobrescreve camadas marcadas.

**`composition/versioning/diff.ts`**:

- `structuralDiff(snapA, snapB): Diff` — por camada, por seção, por bar.
- Output rico para UI renderizar diferenças coloridas.

**`composition/derivation/derive.ts`**:

- `deriveFromTrack(sourceTrackId, options): Track` — cria nova faixa.
- `deriveFromCanonical(canonicalId, options): Track`.
- Options: transpose, expanded, declareLineage, targetAlbumId, newTitle.

**`composition/derivation/transpose.ts`**:

- `transposeSnapshot(snapshot, semitones): Snapshot` — transpõe acordes, notas, armadura.

**`composition/constraints/`**: verifier + 30 rules + DSL declarativo. Detalhes v0.4.

**`composition/canonical/similarity.ts`**: score combinado por dimensões. Algoritmo simples MVP.

**`composition/longitudinal/`**: aggregator + métricas. Roda sobre rascunhos vivos + marcos principais. Cache via `artist_longitudinal_stats`.

### 8.5 Testes esperados

**Unitários (Vitest)**:

- `chord-parser`: ≥ 50 casos.
- `harmony-analysis`: Corcovado, Autumn Leaves, Well You Needn't, Blue Bossa.
- `prosody-pt-br`: ≥ 30 versos MPB.
- `melody-analysis`: fixtures por acorde.
- `cross-layer-checks`: por tipo.
- `versioning/milestone`: criar, carregar, comparar marcos.
- `versioning/path`: bifurcar, ativar, listar.
- `versioning/combine`: combinar camadas seletivamente.
- `versioning/diff`: casos triviais a complexos.
- `derivation/derive`: de faixa, de canônica, com/sem transposição, com/sem expansão.
- `derivation/transpose`: validar transposição de cifras estendidas.
- `constraints/rules/*`: cada rule ≥ 3 casos.
- `canonical/similarity`: Corcovado-like retorna Corcovado.
- `longitudinal/metrics/*`: fixtures de acervo sintético.

**E2E (Playwright)**:

- Criar artista, álbum, faixa.
- Escolher forma → estrutura gerada.
- Editar harmonia → análise funcional aparece.
- Adicionar letra → prosódia marca.
- Tocar faixa.
- Fixar marco.
- Bifurcar Caminho, editar divergentemente, voltar ao principal.
- Combinar harmonia de um Caminho para outro.
- Derivar de obra canônica → nova faixa com linhagem.
- Ativar constraint → violação dispara alerta.
- Desafio do dia.
- Biblioteca canônica → comparar com faixa própria.
- Espelho após ≥ 3 faixas.
- Share link com senha, expiração.

### 8.6 Bibliotecas

`@tonaljs/tonal`, `tone`, `wavesurfer.js` v7, `d3` e plugins, `@tiptap/*`, `zod`, `@tanstack/react-query`, `zustand`, `hyphen-pt`, `lucide-react`, `tailwindcss`, `shadcn/ui`, `@supabase/supabase-js`.

### 8.7 Dados de seed a produzir

- **30 constraints** implementadas em `src/lib/composition/constraints/rules/`.
- **20 obras canônicas** em `public/canonical-data/*.json` (esqueleto estrutural).
- **20 comentários musicológicos** em `docs/canonical-works/*.md` (autoria humana).

-----

## 9. Decisões em aberto para Victor

1. **Nome do produto**: "Cancioneiro" — confirma?
1. **Modelo de acesso**: gratuito aberto? freemium? só convidados?
1. **Domínio**: cancioneiro.app, .com.br?
1. **Identidade visual**: designer ou iteração interna?
1. **Autoria dos comentários musicológicos**: só Victor ou convida parceiro?
1. **Curadoria das 20 obras**: lista proposta na 4.3.1 te satisfaz?
1. **Samples de áudio**: pacotes gratuitos ou gravar com percussionista?
1. **Espelho**: default ligado com toggle, ou opt-in?
1. **Marcos**: compositor precisa preencher descrição ou só label basta? (proposta: só label obrigatório; descrição opcional)
1. **Grafo de Versões**: abrir em modal ou em rota dedicada? (proposta: rota dedicada + preview rápido no canvas via popover)

-----

## 10. Resumo de uma página

**Cancioneiro** é um instrumento de composição para MPB, samba, bossa, choro e jazz que **participa** do ato criativo. Num canvas multicamadas tempo-alinhado, todas as dimensões da faixa (forma, harmonia, função, melodia, letra, prosódia, demos, anotações) convivem e conversam via análise reativa em tempo real. Motor de playback toca voicings e grooves estilísticos. Seis sistemas singulares fazem do produto um instrumento, não caderno:

**Atelier** propõe restrições produtivas para quebrar bloqueios. **Espelho** analisa longitudinalmente toda a obra e revela padrões inconscientes, contrastados com canônicos. **Diálogo** traz a biblioteca canônica estruturada como interlocutora ativa em tempo real. **Versões** torna a evolução das ideias um grafo navegável de Marcos e Caminhos — nenhuma ideia testada é perdida. **Derivação** permite clonar faixas próprias ou obras canônicas como esqueleto, com linhagem opcional e explícita. **Propostas** (v1.5) transforma parceria distante em colaboração por sugestões ancoradas ao canvas.

Zero IA generativa. Multi-artista desde o MVP. Compartilhamento protegido. Vocabulário musical em toda UI — nenhum termo técnico de versionamento exposto. Stack React + TypeScript + Supabase + Tailwind + Tone.js + D3 + WaveSurfer. MVP em 22-24 semanas em 10 blocos sequenciais, com paralelismo possível em curadoria e comentários musicológicos.

-----

*Fim da especificação — v0.5 (final para handoff, com seis matadoras integradas)*
