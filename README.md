# 🧭 Assistente de Planejamento com IA

Um Planner no Notion e seis habilidades de IA que transformam **qualquer objetivo** (estudo, carreira ou negócio) em plano de ação, rotina semanal, riscos mapeados e acompanhamento.

> **Problema:** a maioria dos objetivos não falha por falta de vontade, e sim por falta de método. O plano para na primeira semana corrida e, quando usamos IA, repetimos os mesmos prompts sem que a resposta converse com a rotina real.
>
> **O que fiz:** modelei um Planner com 5 bases relacionadas no Notion (relações, rollups e fórmulas de progresso, risco e aderência) e escrevi 6 habilidades de IA reutilizáveis, que leem as bases, respondem em formato fixo e registram o resultado depois da minha aprovação — no Notion AI e no Claude, via conector do Notion.
>
> **Resultado:** o método completo foi testado de ponta a ponta numa demonstração (certificação PL-300 em 10 semanas). Os testes revelaram **4 falhas nas instruções, que corrigi** — por exemplo, o semáforo da revisão dava 🟢 com o plano atrasado ([detalhes](#ajustes-que-fiz-depois-dos-testes)). Hoje uso o assistente no meu próprio plano de carreira em dados.

**Ferramentas:** Notion (bases relacionais, rollups, fórmulas, visualizações) · Notion AI · Claude (Skills + conector do Notion) · engenharia de prompt

> Projeto Final da Trilha de Planejamento com IA. Todos os dados da demonstração são **fictícios**.

## 📋 Sumário

1. [O problema e o diferencial](#1-o-problema-e-o-diferencial)
2. [Recursos usados e por quê](#2-recursos-usados-e-por-quê)
3. [Estrutura do Planner](#3-estrutura-do-planner)
4. [As habilidades](#4-as-habilidades)
5. [Demonstração: certificação PL-300 em 10 semanas](#5-demonstração-certificação-pl-300-em-10-semanas)
6. [Como reproduzir](#6-como-reproduzir)
7. [Autoria](#-autoria)

---

## 1. O problema e o diferencial

**O problema:** a maioria dos objetivos não falha por falta de vontade, e sim por falta de método. A gente define a meta, faz uma lista solta de tarefas e, na primeira semana corrida, o plano para. Quando usamos IA para ajudar, repetimos os mesmos prompts a cada conversa e a resposta não conversa com a nossa rotina real.

**O que o assistente faz:** guarda o método em **habilidades reutilizáveis** e guarda os dados num **Planner com bases relacionadas**. Cada habilidade lê o que já está no Planner, responde num formato fixo e, depois da minha aprovação, registra o resultado na base certa.

**Diferenciais**

- **Números, não achismo:** o plano só aceita até 80% do tempo disponível (20% de folga), e a revisão usa um semáforo com regra objetiva (% concluído × % do tempo decorrido).
- **Obstáculos com sinal de alerta mensurável** ("menos de 4 h na semana"), ligados a um plano B que a revisão semanal confere automaticamente.
- **Uma habilidade extra, Destravar Tarefa,** para a etapa que a Trilha não cobre: o momento em que uma tarefa empaca.
- **Confirmação antes de escrever:** nenhuma habilidade cria ou altera registros sem eu aprovar.

---

## 2. Recursos usados e por quê

| Recurso | Onde | Por que escolhi |
|---|---|---|
| Bases de dados | Notion | Cada etapa do método vira uma base com propriedades padronizadas, então a IA sempre sabe o que ler e onde escrever. |
| Relações | Notion | Ligam objetivo ↔ tarefas ↔ blocos de rotina ↔ obstáculos ↔ check-ins. Abrindo o objetivo, vejo tudo dele. |
| Rollup | Notion | Calcula o **Progresso** do objetivo (% de tarefas concluídas) sem eu atualizar nada à mão. |
| Fórmulas | Notion | **Concluída?**, **Risco** (Probabilidade × Impacto) e **Aderência** (horas realizadas ÷ planejadas). |
| Status | Notion | Agrupa tarefas em A fazer / Em andamento / Concluída, com a opção **Travada** que aciona a habilidade extra. |
| Visualizações | Notion | Quadro por status, calendário de prazos, semana por dia e obstáculos ordenados pelo maior risco. |
| Skills (Habilidades) | Notion AI | As instruções ficam salvas como páginas-habilidade e podem ser acionadas em qualquer conversa, sem copiar prompt. |
| Skills + conector do Notion | Claude | No lugar do ChatGPT (a conta gratuita de lá não permite habilidades), levei as habilidades para o Claude no formato SKILL.md (pasta [`claude-skills/`](claude-skills)). Com o conector do Notion, o Claude lê as bases e registra os resultados direto no Planner, sem copiar e colar. Foi no Claude que fiz os testes desta demonstração. |

> Plano gratuito do Notion: a IA tem limite de uso, então cada habilidade pede todas as informações que faltam **em uma única mensagem**.

---

## 3. Estrutura do Planner

```
🎯 Objetivos ──┬── Ações ─────────── ✅ Plano de Ação ── Blocos de rotina ── 🗓️ Rotina
               ├── Obstáculos ────── 🚧 Obstáculos
               └── Check-ins ─────── 📈 Acompanhamento
```

### 🎯 Objetivos

| Propriedade | Tipo | Para que serve |
|---|---|---|
| Nome | Título | O objetivo escrito de forma específica |
| Categoria | Seleção | Estudo, Carreira ou Negócio |
| Por quê | Texto | Motivação, usada para revisar prioridades |
| Métrica de sucesso | Texto | Como saber que deu certo |
| Data início / Prazo | Data | Base do cálculo de tempo decorrido |
| Horas por semana | Número | Limite de capacidade usado pelo plano e pela rotina |
| Status | Status | Não iniciado, Em andamento, Pausado, Concluído |
| Ações / Obstáculos / Check-ins | Relação | Ligações com as outras bases |
| Progresso | Rollup | % de tarefas com **Concluída?** marcada |

### ✅ Plano de Ação

Tarefa (título) · Objetivo (relação) · Fase (seleção) · Prioridade (Alta, Média, Baixa) · Estimativa (h) · Prazo · Status (Não iniciada, Em andamento, **Travada**, Concluída) · Concluída? (fórmula) · Blocos de rotina (relação).

### 🗓️ Rotina

Bloco (título) · Dia (seleção) · Horário · Duração (h) · Tipo (Estudo profundo, Prática, Revisão, Reserva) · Tarefa (relação).

### 🚧 Obstáculos

Obstáculo (título) · Objetivo (relação) · Probabilidade (1-3) · Impacto (1-3) · **Risco** (fórmula) · Sinal de alerta · Prevenção · Plano B · Status (Monitorando, Ocorreu, Resolvido).

### 📈 Acompanhamento

Check-in (título) · Data · Objetivo (relação) · Horas planejadas · Horas realizadas · **Aderência** (fórmula) · Tarefas concluídas · Energia (1-5) · O que funcionou · O que travou · Ajustes.

**Fórmulas usadas**

```
Concluída?  →  if(prop("Status") == "Concluída", true, false)
Risco       →  prop("Probabilidade (1-3)") * prop("Impacto (1-3)")
Aderência   →  if(prop("Horas planejadas") > 0, round(prop("Horas realizadas") / prop("Horas planejadas") * 100) / 100, 0)
```

![Página principal do Planner](imagens/01-planner-visao-geral.png)

---

## 4. As habilidades

Cada habilidade segue a mesma estrutura: **quando usar → entradas → passo a passo → formato da resposta → registro no Planner**. O objetivo, as datas e as horas são sempre entradas, por isso o método serve para qualquer objetivo.

| # | Habilidade | O que faz | Base que alimenta |
|---|---|---|---|
| 1 | [Esclarecer e Registrar o Objetivo](habilidades/01-esclarecer-objetivo.md) | Faz até 5 perguntas sobre o que falta e devolve o objetivo com métrica, prazo e horas por semana. Avisa se o prazo for irreal. | 🎯 Objetivos |
| 2 | [Transformar o Objetivo em Plano de Ação](habilidades/02-plano-de-acao.md) | Quebra em 3–6 fases e tarefas de até 10 h, com primeira tarefa curta e limite de 80% do tempo disponível. | ✅ Plano de Ação |
| 3 | [Adaptar o Plano à Rotina](habilidades/03-adaptar-rotina.md) | Encaixa as tarefas em blocos de 30 min a 3 h conforme energia e agenda, com um bloco de reserva por semana. | 🗓️ Rotina |
| 4 | [Antecipar Obstáculos e Definir Alternativas](habilidades/04-antecipar-obstaculos.md) | Lista 3–5 riscos específicos (tempo, energia, conhecimento, externos) com sinal de alerta, prevenção e plano B. | 🚧 Obstáculos |
| 5 | [Revisar o Progresso](habilidades/05-revisar-progresso.md) | Calcula progresso, tempo decorrido e aderência, dá um semáforo 🟢🟡🔴, confere sinais de alerta e propõe 3 ajustes e 3 próximas ações. | 📈 Acompanhamento |
| 6 | [Destravar Tarefa](habilidades/06-destravar-tarefa.md) *(extra)* | Identifica por que a tarefa empacou e devolve micro-passos de até 25 min e um primeiro passo para hoje. | ✅ Plano de Ação |

### Instruções aplicadas em todas as habilidades

- Perguntar tudo o que falta **em uma única mensagem** (economiza o limite da IA no plano gratuito).
- **Não inventar dados**; quando precisar supor, marcar como *(suposição)*.
- Responder sempre em **tabela com os mesmos nomes de propriedade** da base de destino.
- **Só registrar no Notion depois da minha aprovação** e nunca excluir nada sem confirmação.
- Ser direto quando o plano estiver irreal, baseando a resposta em números.

---

## 5. Demonstração: certificação PL-300 em 10 semanas

**Persona fictícia:** Lucas, assistente administrativo que quer migrar para dados.
**Objetivo:** passar na certificação Microsoft PL-300 (Power BI) entre 01/12/2026 e 09/02/2027, com 8 h por semana. Métrica: nota ≥ 700.

### Passo 1 — Esclarecer o objetivo

**Pedido:** *"Use a habilidade esclarecer-objetivo. Este é um exemplo fictício: o Lucas, assistente administrativo, quer tirar a certificação de Power BI para conseguir vaga júnior em dados. Ele tem umas 8 horas por semana."*

![Habilidade 1 respondendo](imagens/02-habilidade-esclarecer.png)

A habilidade organizou o objetivo direto na ficha da base Objetivos. Como o pedido não trazia data de início nem prazo, ela preencheu esses campos e marcou cada um como **(suposição)**, em vez de apresentá-los como fatos:

| Propriedade | Valor |
|---|---|
| Nome | Certificação Power BI (PL-300) |
| Categoria | Estudo |
| Por quê | Conseguir uma vaga júnior na área de dados, saindo do trabalho de assistente administrativo |
| Métrica de sucesso | Ser aprovado na prova PL-300 (nota mínima de 700 de 1000) |
| Data início | 30/11/2026 *(suposição)* |
| Prazo | 05/03/2027 *(suposição)* |
| Horas por semana | 8 h |

Depois de confirmar as datas, o objetivo foi registrado no Planner com início em 01/12/2026 e prazo em 09/02/2027.

### Passo 2 — Plano de ação

Resultado: 9 tarefas em 6 fases, 48,5 h planejadas para 80 h disponíveis (10 semanas × 8 h), dentro do limite de 80%. Caminho crítico: **Estudar DAX** (10 h).

**Teste: refazer o plano com um pedido novo.** Pedido: *"Refaça o plano incluindo publicar o relatório no GitHub como portfólio."* A habilidade acrescentou a tarefa abaixo e recalculou o total para 54,5 h de 80 h (68%), ainda dentro do limite:

| Tarefa | Fase | Prioridade | Estimativa (h) | Prazo |
|---|---|---|---|---|
| Estudar Git e GitHub e publicar o relatório no portfólio | 4. Visualizar e analisar | Baixa | 6 | 26/01/2027 |

A prioridade ficou Baixa porque a tarefa serve ao "Por quê" (conseguir vaga), mas não à métrica (nota ≥ 700). O caminho crítico continuou sendo DAX.

![Plano de Ação em quadro por status](imagens/03-plano-de-acao.png)

### Passo 3 — Rotina

Primeira versão: 5 blocos por semana (8 h), com estudo profundo na segunda à noite e no sábado de manhã, prática na quarta, revisão de 30 min na sexta e uma reserva no domingo.

**Teste: rotina mudou.** Depois da revisão da semana 2, as noites de segunda e quarta deixaram de render por cansaço. Pedido: *"Adapte a rotina: segunda e quarta à noite estou com pouca energia; sábado de manhã e domingo à tarde estão livres."* A habilidade substituiu os blocos no Planner:

| Bloco | Dia | Horário | Duração (h) | Tipo | Tarefa |
|---|---|---|---|---|---|
| Revisão de segunda | Segunda | 19:30–20:00 | 0,5 | Revisão | Power Query |
| Revisão de quarta | Quarta | 19:30–20:00 | 0,5 | Revisão | Power Query |
| Agendar exame na sexta | Sexta | 07:00–07:30 | 0,5 | Prática | Agendar o exame |
| Estudo profundo de sábado | Sábado | 09:00–12:00 | 3 | Estudo profundo | Power Query |
| Estudo profundo de domingo | Domingo | 15:00–17:30 | 2,5 | Estudo profundo | Power Query |
| Reserva de domingo | Domingo | 17:30–18:30 | 1 | Reserva | — |

Total: 8 h, o mesmo limite do objetivo. As tarefas difíceis foram para os horários de mais energia, e o bloco curto de sexta ficou com a tarefa de 30 min que vencia primeiro. Dica da resposta: tratar o sábado de manhã como compromisso fixo, porque é o único bloco que rendeu nas duas semanas.

![Rotina por dia da semana](imagens/04-rotina.png)

### Passo 4 — Obstáculos

| Obstáculo | Risco | Sinal de alerta | Plano B |
|---|---|---|---|
| Festas de fim de ano reduzem o tempo | 6 | Menos de 4 h na semana | Usar a reserva de domingo e cortar a revisão de sexta |
| Travar em DAX | 6 | Tarefa parada há mais de 1 semana | Acionar **Destravar Tarefa** |
| Nota baixa no simulado final | 6 | Simulado abaixo de 650 | Remarcar o exame focando no domínio mais fraco |
| Cansaço depois do trabalho | 4 | Pular 2 blocos seguidos | Trocar o bloco da noite por revisão de 30 min |

![Habilidade 4 respondendo](imagens/05-habilidade-obstaculos.png)

### Passo 5 — Revisão da semana 2

Dados: 7 h de 8 na semana 1, 5 h de 8 na semana 2 (aderência de 63%), 2 de 9 tarefas concluídas. O sinal de alerta do cansaço apareceu.

![Habilidade 5 respondendo](imagens/06-habilidade-revisao.png)

**Resposta da habilidade (registrada no check-in da semana 2):**

> **Status: 🟡 atenção.** O esforço concluído (8%) está 11 pontos abaixo do tempo decorrido (19%), e a aderência caiu para 63%.
>
> | Indicador | Valor |
> |---|---|
> | Esforço concluído | 4 h de 48,5 h (8%) |
> | Tarefas concluídas | 2 de 9 (22%) |
> | Tempo decorrido | 13 de 70 dias (19%) |
> | Aderência da semana | 5 h de 8 h (63%) |
>
> **Sinal de alerta ativo:** cansaço depois do trabalho. Plano B: trocar os blocos da noite por revisões de 30 min.
>
> **Ajustes:** segunda e quarta viram revisões de 30 min e as 2,5 h que sobram vão para o domingo; proteger o sábado de manhã; se a semana 3 também ficar abaixo de 70%, rever o prazo.
>
> **Próximas ações:** agendar o exame até 15/12 (vence amanhã), concluir Power Query até 20/12 e começar os exercícios de DAX de 20 min.

### Passo 6 — Destravar uma tarefa

Cenário: a tarefa de Git e GitHub ficou uma semana sem começar. Pedido: *"Travei em Estudar Git e GitHub, é coisa demais: instalar, comandos, repositório…"*

> **Motivo do travamento:** é grande demais. "Estudar Git e GitHub" parecia um curso inteiro, sem ponto de partida.
>
> **Micro-passos**
> - [ ] Instalar o Git e conferir com `git --version` (10 min)
> - [ ] Configurar nome e e-mail no Git (5 min)
> - [ ] Criar conta no GitHub e um repositório vazio `relatorio-vendas-power-bi` (10 min)
> - [ ] Clonar o repositório e praticar `add`, `commit` e `push` com um README de teste (25 min)
> - [ ] Subir o arquivo do relatório e 3 prints das páginas (20 min)
> - [ ] Escrever no README o problema, os dados fictícios e os principais insights (25 min)
> - [ ] Fixar o repositório no perfil do GitHub (5 min)
>
> **Primeiro passo hoje:** instalar o Git e rodar `git --version` (10 min).
>
> **Atualizar no Planner:** Status de Travada para Em andamento; estimativa de 6 h para 2 h, porque o objetivo é publicar um projeto, não dominar Git.

Os micro-passos foram salvos como checklist dentro da página da tarefa no Planner.

![Habilidade Destravar Tarefa respondendo](imagens/07-habilidade-destravar.png)

### Ajustes que fiz depois dos testes

- **Revisar o Progresso dava 🟢 quando o plano estava atrasado.** Na primeira versão, o semáforo comparava a *quantidade* de tarefas concluídas (22%) com o tempo decorrido (19%). Só que as duas tarefas concluídas eram as menores do plano (4 h de 48,5 h). Troquei a regra para usar o **esforço concluído** (horas estimadas das tarefas concluídas) e acrescentei dois gatilhos de 🟡: aderência da semana abaixo de 70% e tarefa vencendo em até 2 dias sem ter começado. Com a regra nova, a mesma semana virou 🟡, que é o que de fato acontecia.
- **Plano de Ação não sabia o que fazer com uma tarefa fora da métrica.** A tarefa de Git e GitHub ajuda a conseguir vaga, mas não a passar no exame. A instrução não dizia nada sobre isso. Acrescentei: conferir cada tarefa contra a métrica e, se ela servir só ao "Por quê", manter com prioridade Baixa e avisar.
- **Destravar Tarefa não revia a estimativa.** Os micro-passos somaram 1 h 40, mas a tarefa continuava estimada em 6 h, o que também a fazia parecer maior do que era. Acrescentei: somar os minutos dos micro-passos e sugerir atualizar a estimativa quando a diferença for grande.
- **Esclarecer o Objetivo ficava em dúvida na Categoria.** Uma certificação feita para conseguir emprego pode ser Estudo ou Carreira. Acrescentei a regra: a categoria é o tipo do resultado imediato (certificação = Estudo).

---

## 6. Como reproduzir

1. Crie no Notion as cinco bases com as propriedades da seção 3 (ou importe os CSVs da pasta [`planner/`](planner) e converta as colunas de texto em relações).
2. Crie uma página para cada arquivo da pasta [`habilidades/`](habilidades) e marque-a como habilidade no Notion. Para usar no Claude, envie as pastas de [`claude-skills/`](claude-skills) como habilidades e conecte o Notion.
3. Comece pela habilidade 1 com o seu objetivo e siga a ordem.

## Estrutura do repositório

```
assistente-planejamento-ia/
├── README.md
├── habilidades/   # instruções das 6 habilidades
├── claude-skills/ # as mesmas habilidades no formato SKILL.md (Claude)
├── planner/       # CSVs com os dados fictícios do exemplo
└── imagens/       # prints do Planner e das habilidades
```

---

## 👤 Autoria

**Ana Paula Machado Condessa** — Analista de Dados em formação (Pós-Tech em Data Analytics, FIAP)  
[LinkedIn](https://www.linkedin.com/in/anapaulacondessa/) · [GitHub](https://github.com/apcondessa)
