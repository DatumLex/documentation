# DevOps — Req Track (Rastreabilidade de Requisitos)

### Introdução

Este documento estabelece o processo, os critérios e as evidências de **Req Track (Requirements Tracking)** da equipe **LegacyTech** no projeto **DatumLex**, atendendo à entrega da task [#209 — Trace Requirements to Delivery](https://github.com/DatumLex/datumlex-core/issues/209).

Um software é uma ferramenta tecnológica criada para resolver um problema real de pessoas e organizações. O papel do **Req Track** — sob responsabilidade de macrogestão do **Product Owner (PO)** em colaboração com o time — é garantir a **rastreabilidade bidirecional** entre o problema do cliente e o código versionado:

- **Sentido direto (do cliente ao código):** provar como uma dor real do cliente se transformou em proposta de solução, requisito, item priorizado no Product Backlog, história pronta pelo Definition of Ready (DoR), tarefa no Sprint Backlog, alteração no controle de versão (branch, commit e Pull Request), teste automatizado e aceite.
- **Sentido inverso (do código ao cliente):** permitir que qualquer revisor abra um arquivo ou Pull Request em `datumlex-core` e volte pelos links até o requisito de negócio que justificou aquela mudança.

---

### 1. Definição de Req Track e fronteira `Desenvolvimento != DevOps`

No fluxo de engenharia do projeto, **Desenvolvimento (Req Track)** e **DevOps** cumprem papéis complementares e conectados por evidências objetivas:

- **Req Track (do Problema ao Version Control):** assegura que o time construa **o produto certo**, com base no tripé **Pessoas → Processos → Ferramentas**, conectando `Cliente (Problema)` → `Proposta de Solução` → `Requisitos / MVP` → `Product Backlog` → `DoR` → `Sprint Backlog` → `Version Control`, com registro contínuo em `Docs`.
- **Esteira DevOps (do Version Control à Operação):** assegura que o produto seja construído, validado e publicado **do jeito certo**, integrando [Integração Contínua (CI)](continuous-integration.md), [Testes Unitários](test-units.md), testes com PostgreSQL, QA, [Deploy Controlado (CD)](continuous-deployment.md) e monitoramento.

```mermaid
flowchart LR
    C["Cliente (Xertica)<br/>Problema real"] <--> PS["Proposta de Solução<br/>Visão · Personas · PDF v3.0"]
    PS --> REQ["Solução / Requisitos<br/>client-alignment · roadmap"]
    REQ -->|MVP| PB["Product Backlog<br/>Epic · User Story · MoSCoW · Planning Poker"]
    PB -->|DoR| SB["Sprint Backlog<br/>Tasks · Responsáveis · Dependências"]
    SB --> VC["Version Control (Git)<br/>Branch · Commit · PR · Código"]
    VC --> CI["CI / Testes / BD / QA<br/>Pipeline 2 estágios"]
    CI --> CD["CD / Monitoramento<br/>Publicação controlada"]
    REQ -.-> DOCS["Docs (DatumLex/documentation)"]
    PB -.-> DOCS
    SB -.-> DOCS
    CI -.-> DOCS
    CD -.-> DOCS
```

---

### 2. Problemas identificados no Scrum e como combater com DevOps

A auditoria das Sprints 1–3 e o diagnóstico de engenharia da Sprint 4 identificaram falhas reais de rastreabilidade e processo. Em vez de ocultá-las, a equipe documentou os problemas e instituiu controles técnicos e processuais na Sprint 4:

| Problema identificado | Consequência observada | Como combater com Processo + DevOps |
|---|---|---|
| Falta de rastreabilidade completa em commits e PRs | Dificuldade em comprovar qual requisito ou task originou determinada alteração no código (ex.: PR `#197` sem `Refs #132` no commit). | Padronizar branches, commits e tornar obrigatório o template de PR ([`.github/pull_request_template.md`](https://github.com/DatumLex/datumlex-core/blob/main/.github/pull_request_template.md)) com vínculos `Refs #`, `DoR` e `DoD`. |
| Histórias sem estimativa ou sem `Readiness review` registrado | Dificuldade de prever capacidade da sprint e de auditar quando a história atingiu prontidão (DoR). | Aplicar o [Definition of Ready](../agile/definition-of-ready.md) antes da transição `Backlog → Ready`, registrando o `Readiness review` na issue (como aplicado em `#209`). |
| Issues encerradas sem evidência documental completa | Tasks fechadas apenas por existência de código (ex.: `#131` sem documento separado de contrato), gerando risco de aceite prematuro. | Exigir evidências objetivas do [Definition of Done](../agile/definition-of-done.md) antes do fechamento e manter User Stories abertas quando houver pendências nos critérios de aceite. |
| Testes desatualizados ou acoplados | Falhas na validação do comportamento esperado após mudanças de contrato ou ambiente. | Revisar e ampliar testes unitários e de integração junto com a entrega ([`test-units.md`](test-units.md)). |
| Workflows independentes sem barreira de qualidade compartilhada | Execuções desnecessárias e código com falha de lint/unitário chegando a etapas pesadas. | Consolidar pipeline único em dois estágios sequenciais (`Commit Build` → `Secondary Build` em [`continuous-integration.md`](continuous-integration.md), PR `#216`). |
| Divergência entre o andamento das tasks e a conclusão das histórias | Tasks filhas fechadas (`2/2`) enquanto critérios da User Story pai permanecem parciais (ex.: US-38 `#130`). | Separar explicitamente conclusão técnica de task e **aceite de valor pelo PO** na User Story, registrando gaps e acompanhamento de SLA das tasks. |

#### Controles por etapa do Req Track

| Etapa | Risco principal | Regra e artefato no DatumLex |
|---|---|---|
| **Proposta de solução** | Objetivo indefinido ou desconectado da dor real. | Documentar problema, público-alvo, valor e modelo de sustentação em [Product Vision](../product/product-vision.md), [Personas](../product/personas.md), [Market References](../product/market-references.md) e [Proposta Arquitetura/Custos/Suporte v3.0](../presentation/DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf). |
| **Requisitos** | Requisitos ambíguos ou mudanças informais não registradas. | Registrar cada alinhamento com data, fonte e impacto em [Client Alignment](../product/client-alignment.md). |
| **MVP** | Crescimento descontrolado do escopo (*scope creep*) com prazo fixo. | Fixar calendário e custo, flexibilizando o escopo guiado pela Visão em [Product Roadmap](../product/product-roadmap.md) e `Won't Have this time` no [README](../README.md#wont-have-this-time--sprints-13). |
| **Product Backlog** | Histórias incompletas ou sem ordem de valor de negócio. | Estruturar `Epic → User Story → Task` no [GitHub Project](https://github.com/orgs/DatumLex/projects/1), priorizar com **MoSCoW** e estimar esforço relativo com **Planning Poker** ([guia](../agile/moscow-and-planning-poker.md)). |
| **Definition of Ready (DoR)** | Iniciar desenvolvimento sem insumos, contrato ou critérios claros. | Validar e registrar o [Definition of Ready](../agile/definition-of-ready.md) antes de mover o item para `Ready`. |
| **Sprint Backlog** | Falta de dono, visibilidade de bloqueios ou acompanhamento. | Quebrar histórias prontas em tasks atribuídas com dependências explícitas e monitorar prazos de execução (SLA na Sprint 4). |
| **Controle de versão** | Código sem vínculo com a task ou commit direto na `main`. | Aplicar [Branch Standards](../development/branch-standards.md), [Commit Standards](../development/commit-standards.md) e merge apenas via PR revisado. |
| **Pipeline CI** | Regressões ou código fora do padrão entrando na `main`. | Bloquear merge via checks obrigatórios em dois estágios ([`continuous-integration.md`](continuous-integration.md)). |
| **Definition of Done (DoD)** | Encerramento prematuro sem testes ou validação do PO. | Verificar critérios de aceite, evidências de testes/CI, documentação atualizada e parecer explícito do PO ([`definition-of-done.md`](../agile/definition-of-done.md)). |

---

### 3. Responsáveis (Pessoas → Processos → Ferramentas)

| Papel | Foco no Scrum | Atribuição no Req Track |
|---|---|---|
| **Product Owner (PO)** — Pedro Mattos | Macrogestão (Visão, ROI, escopo, priorização, releases) | Levantar dores com o cliente (Xertica), manter Product Vision, Roadmap e Backlog ordenado por valor de negócio, validar critérios de aceite, registrar parecer de PO e gerenciar gaps. |
| **Scrum Master (SM)** — Ed Wilson | Processos e remoção de impedimentos | Facilitar cerimônias (Planning, Daily, Review, Retrospectiva), zelar pela coerência do board, apoiar rastreabilidade documental e atuar em escalonamentos de bloqueio/SLA. |
| **Desenvolvedores** — Abimael Souza, Johnatan Coelho | Microgestão e entrega técnica | Quebrar histórias em tasks, confirmar prontidão técnica (DoR), criar branches/commits/PRs vinculados às issues, implementar código e testes automatizados. |
| **Revisor / QA (responsabilidade compartilhada)** | Qualidade e verificação independente | Revisar PRs de forma independente, verificar aderência aos critérios de aceite, evidências de teste e conformidade com o DoD antes do merge. |
| **DevOps** | Automação e confiabilidade da entrega | Manter CI em dois estágios, template de rastreabilidade de PR, monitoramento de SLA, controle de CD e evidências auditáveis. |

---

### 4. Evolução do MVP — Planejado vs. Realizado (Sprints 1 a 4)

A entrega seguiu o princípio ágil de **prazo fixo** (calendário acadêmico imutável) com **escopo adaptado pela Visão e pela evidência técnica real**:

| Marco / Sprint | Escopo planejado | Escopo efetivamente entregue e ajustes reais | Evidência principal |
|---|---|---|---|
| **Sprint 1** *(Set/2026)* | Pipeline DataJud → DW PostgreSQL → API → Dashboard para **TJDFT** (Responsabilidade Civil, a partir de 2023) com indicador inicial de mérito. | **Entregue:** coleta DataJud do **TJDFT**, modelo dimensional, primeiros indicadores de mérito, gráficos e filtros iniciais no painel. | `88/89` issues da Sprint 1 fechadas; apresentação Sprint 1. |
| **Sprint 2** *(Out/2026)* | Aprofundar Responsabilidade Civil com TJDFT + STJ + BDJur, NLP explicável, filtros multiselect e exportação em **PDF** (antecipada da Sprint 3 em 22–25/09). | **Entregue com pivô documentado:** incorporação de **TJSP** (`TJDFT + TJSP`), leitura de ementas, NLP inicial e exportação em **PDF**. O **BDJur** apresentou bloqueio técnico de acesso (documentado na [PR #180](https://github.com/DatumLex/datumlex-core/pull/180)), motivando a adoção de **Pangea/BNP** e **Senado RIL** como fontes oficiais abertas. | `34/46` issues fechadas; PRs `#178`–`#192`. |
| **Sprint 3 Review** *(23/11/2026 — `main`)* | Exportação em **XLSX (US-38)**, narrativas fundamentadas com IA (**US-39**), expansão de assuntos e fluxo profissional. | **Entregue na `main` e demonstrado ao cliente:** expansão para **9 tribunais** (`STJ`, `TJDFT`, `TJSP`, `TJMG`, `TJRJ`, `TJRS`, `TJPR`, `TRF1`, `TRF3`), quase **28 mil registros oficiais** (`13.594` DataJud + `11.403` jurisprudência + `2.771` precedentes + `142` doutrinas), **248 vínculos** de precedentes (NLP léxico), **8 acórdãos / 24 evidências literais** (NLP v2), **exportação em Excel (`.xlsx`)**, dois assistentes com **Google Gemini** fundamentados nas fontes e **398 testes aprovados**. Também foi adotado controle de acesso RBAC (`Master / Admin / Padrão`) por tribunal para segurança e governança, preservando o painel analítico único. | PRs `#197`, `#198`, `#199`, `#200`, `#201`, `#203`, `#205`; apresentação Sprint 3 (`23/11`). |
| **Hardening Feira de Soluções** *(25/11–03/12/2026 — branch `fix/recover-datumlex-delivery`)* | Consolidar arquitetura em nuvem, proposta de custos/suporte 36 meses e evolução do NLP para a Feira de Soluções. | **Demonstrado ao cliente e documentado no PDF v3.0:** expansão do acervo para **32.000+ registros** e **46 decisões / 135 evidências**, motor `spaCy + scikit-learn TF-IDF` e Quality Gate no SonarCloud na [PR #208](https://github.com/DatumLex/datumlex-core/pull/208) *(mantida fora da `main` — status `CLOSED` sem merge; a `main` preservou a linha base de `23/11`)*. Após a Feira de Soluções (`03/12`), o backend no Railway foi desativado para evitar cobranças em nuvem. | [PDF v3.0](../presentation/DatumLex_Plano_Arquitetura_Escalabilidade_Custos_Suporte_v3.pdf); [sprint-3-delivery.md](../agile/sprint-3-delivery.md). |
| **Sprint 4 — Engenharia e DevOps** *(Dez/2026 — `main`)* | Comprovar `Desenvolvimento != DevOps` com Req Track, CI, testes unitários/PostgreSQL, CD controlado e monitoramento (`#209`–`#214`, `#219`). | **Em validação na `main`:** Ruff estrito ([PR #215](https://github.com/DatumLex/datumlex-core/pull/215)), CI em 2 estágios + template de PR ([PR #216](https://github.com/DatumLex/datumlex-core/pull/216)), monitor de SLA ([PR #217](https://github.com/DatumLex/datumlex-core/pull/217)), ampliação de testes unitários ([PR #218](https://github.com/DatumLex/datumlex-core/pull/218), [PR #221](https://github.com/DatumLex/datumlex-core/pull/221)), controle de CD no Render e saúde da API ([PR #220](https://github.com/DatumLex/datumlex-core/pull/220)) e este documento de **Req Track (`#209`)**. | [continuous-integration.md](continuous-integration.md), [continuous-deployment.md](continuous-deployment.md), [test-units.md](test-units.md) e este documento. |

---

### 5. Estudo de Caso Ponta a Ponta (Issue `#209`): US-38 — Export Research Data as a Spreadsheet

Conforme especificado na task [#209](https://github.com/DatumLex/datumlex-core/issues/209), a rastreabilidade completa é demonstrada abaixo usando a **US-38 (`#130`)** — do pedido original do cliente até o código, os testes, os gaps reais e as ações corretivas.

#### Etapa 5.1 — Necessidade do Cliente → Proposta de Solução → Requisito

| Elo | Evidência verificável | Síntese |
|---|---|---|
| **Visão e Dores** | [product-vision.md](../product/product-vision.md) · [personas.md](../product/personas.md#persona-3--researcher-or-legal-operations-professional-secondary) | Advogados, pesquisadores e profissionais de *legal operations* perdem tempo consolidando portais fragmentados e precisam exportar evidências estruturadas com metadados para continuar análises fora da plataforma. |
| **Pedido original do cliente (Xertica)** | [client-alignment.md](../product/client-alignment.md#decision-history) *(troca de 15/09/2026, ~00:33–00:44)* | Em resposta às 9 perguntas do PO, o cliente destacou que a exportação em **PDF e planilha** é importante para uso profissional: o PDF apoia pareceres e reuniões com clientes, enquanto a **planilha** apoia pesquisa aprofundada e operações jurídicas. |
| **Decisão de escopo e release** | [client-alignment.md](../product/client-alignment.md#september-22-proposal-and-september-25-review) *(22/09 e 25/09/2026)* | O PO propôs antecipar o PDF para a Sprint 2 e manter a exportação em **planilha (XLSX)** na **Sprint 3**; o cliente validou essa sequência em 25/09, reconciliada no backlog em 07/10. |
| **Roadmap** | [product-roadmap.md](../product/product-roadmap.md#sprint-3--exports-grounded-narratives-and-expanded-subjects) | Consolida a exportação XLSX como parte do objetivo oficial da Sprint 3 (`02/11` a `22/11/2026`). |

#### Etapa 5.2 — Product Backlog (Epic → User Story → Critérios de Aceite)

| Nível | Item / Link | Detalhes registrados |
|---|---|---|
| **Visão de Produto (README)** | [US-16 no Product Backlog](../README.md#product-backlog) | *Should Have* · `5 SP` · Sprint 3 — *"As a legal operations professional, I want to export filtered evidence and analytical metadata to XLSX, so that I can audit and continue the research in a spreadsheet."* *(Nota: a numeração de produto no README é independente da numeração de implementação no GitHub Project, conforme documentado em [moscow-and-planning-poker.md](../agile/moscow-and-planning-poker.md#keep-the-readme-and-project-consistent)).* |
| **Epic** | [#126 — Epic 11: Professional Reports, Exports, and Grounded AI](https://github.com/DatumLex/datumlex-core/issues/126) | Milestone: `Sprint 3` · Agrupa `US-38 (#130)` e `US-39 (#133)` após a movimentação do PDF (`#127`) para a Sprint 2 (`#160`). |
| **User Story (Implementação)** | [#130 — US-38: Export Research Data as a Spreadsheet](https://github.com/DatumLex/datumlex-core/issues/130) | **Prioridade:** `Should Have` · **Estimate:** `5 SP` (Fibonacci) · **Milestone:** `Sprint 3` · **Status na issue:** `OPEN` *(mantida aberta por rigor de DoD devido a gaps parciais listados na Seção 5.6)*. |

**Critérios de Aceite originais da US-38 (`#130`):**
1. *The workbook separates summary, source records, theses, methodology, and data dictionary information.*
2. *Columns, units, nulls, exclusions, IDs, and source links are documented.*
3. *Exported rows and aggregates reconcile with the selected analytical context.*

#### Etapa 5.3 — Verificação do Definition of Ready (DoR) na US-38 (`#130`)

Aplicando o checklist oficial de [definition-of-ready.md](../agile/definition-of-ready.md#readiness-checklist) sobre o estado da `#130` na entrada da Sprint 3:

| Critério do DoR | Evidência disponível antes da Sprint 3 | Situação |
|---|---|---|
| **Objetivo e escopo claros** | User Story no formato 3 Cs (`As a / I want / so that`), parent Epic `#126`, escopo e fronteiras explícitas no corpo da `#130`. | ✅ Atendido |
| **Critérios de aceite verificáveis** | 3 critérios objetivos listados no corpo da `#130` + detalhamento técnico de segurança (textos longos, formula injection, caracteres especiais, limites) na `#131`. | ✅ Atendido |
| **Regras e insumos suficientes** | Referências ao contexto analítico canônico (`#165` / `#164`), dicionário de dados (`#104`) e esquema de evidências (`#114`). | ✅ Atendido |
| **Dependências de início resolvidas** | Filtros dinâmicos e base DataJud/corpus integrados na Sprint 2 (`#164`, `#127`). | ✅ Atendido |
| **Acesso disponível** | Repositório `datumlex-core`, ambiente Python/Django e permissões de desenvolvimento ativos para o time. | ✅ Atendido |
| **Plano viável e estimativa** | Estimativa de `5 SP` definida em `17/09/2026` ([user-stories.md](../agile/user-stories.md#sprint-3)) e tarefas filhas `#131`/`#132` atribuídas a `JohnatanCoelho`. | ⚠️ Parcial *(faltou assignee na história pai `#130` e datas de início registradas)* |
| **Validação planejada** | Seções `Evidence` e `Completion evidence` definidas em `#130`, `#131` e `#132`. | ✅ Atendido |
| **Registro formal de `Readiness review`** | Não houve comentário formal de `Readiness review` na `#130` antes do início da implementação. | ❌ **Gap #1** *(registrado na Seção 5.6 e corrigido no processo da Sprint 4)* |

#### Etapa 5.4 — Sprint Backlog → Controle de Versão (Tasks, Branch, Commits, PRs e Código)

| Elo | Artefato / Link verificável | Data / Responsável | Observação de rastreabilidade |
|---|---|---|---|
| **Task 1 (Contrato)** | [#131 — TASK: Specify the spreadsheet export contract](https://github.com/DatumLex/datumlex-core/issues/131) | Fechada · `JohnatanCoelho` | Vinculada à `#130`; fechada apontando evidência técnica da PR `#197`, mas sem arquivo separado de contrato (**Gap #2**). |
| **Task 2 (Implementação e Testes)** | [#132 — TASK: Implement and test spreadsheet export](https://github.com/DatumLex/datumlex-core/issues/132) | Fechada em `2026-11-13` · `JohnatanCoelho` | Comentário de entrega com validação dos 6 testes automatizados e comentário de rastreabilidade em `2026-11-18`. |
| **Branch** | `feat/132-Implement-spreadsheet-export` | `JohnatanCoelho` | Segue o padrão `<type>/<issue-number>-<description>` de [branch-standards.md](../development/branch-standards.md), vinculando explicitamente à `#132`. |
| **Commit principal** | [`2630d2b`](https://github.com/DatumLex/datumlex-core/commit/2630d2be5bc308a5944c644a3b1d5e912bdf8925) (`feat: new export in excel the datas`) | `2026-11-13` · `JohnatanCoelho` | Implementa o gerador OOXML (`.xlsx`), rota `/api/report.xlsx/`, botão de download no frontend e 6 testes. *Não continha `Refs #132` no corpo do commit* (**Gap #3**). |
| **Pull Request principal** | [PR #197 — `feat: new export in excel the datas`](https://github.com/DatumLex/datumlex-core/pull/197) | Merged `2026-11-13` na `main` | Arquivos alterados: `backend/src/routes/excel_report.py`, `backend/src/services/excel_report.py`, `backend/tests/test_excel_report.py`, `backend/config/urls.py`, `backend/src/accounts/middleware.py`, `backend/README.md`, `frontend/src/App.jsx`, `frontend/src/api.js`. |
| **Pull Request complementar (Filtros)** | [PR #200 — `fix(filters): group duplicate CNJ subject names...`](https://github.com/DatumLex/datumlex-core/pull/200) (commit [`f477e89`](https://github.com/DatumLex/datumlex-core/commit/f477e8956d29d1d145fbbb54ca3cfa734aa61de2)) | Merged `2026-11-16` na `main` · `Bima0195` | Garantiu filtragem por assuntos agrupados da TPU/CNJ e contagens sem duplicidade também na exportação. |
| **Código-fonte auditável na `main`** | [`backend/src/routes/excel_report.py`](https://github.com/DatumLex/datumlex-core/blob/main/backend/src/routes/excel_report.py) · [`backend/src/services/excel_report.py`](https://github.com/DatumLex/datumlex-core/blob/main/backend/src/services/excel_report.py) | `main` | Gera workbook `.xlsx` válido com 4 abas (`Documentos`, `Indicadores`, `Trimestres`, `Contexto`), proteção contra *formula injection* (`t="inlineStr"`), remoção de caracteres XML inválidos, preservação de zeros à esquerda em números CNJ e `Cache-Control: no-store`. |

#### Etapa 5.5 — Evidências de Testes e Validação (Filtros, Registros e Segurança)

| Evidência | Link / Fonte | O que comprova objetivamente |
|---|---|---|
| **Suíte automatizada de exportação XLSX (6 testes)** | [`backend/tests/test_excel_report.py`](https://github.com/DatumLex/datumlex-core/blob/main/backend/tests/test_excel_report.py) | 1) `test_all_documents_filters_and_types`: consulta `/api/report.xlsx/?start=2023-01-01&end=2023-12-31&subject=10433` retorna HTTP `200`, `Content-Type` `spreadsheetml.sheet`, `Cache-Control: no-store`, cabeçalho + **105 registros esperados = 106 linhas**, número CNJ preservado como `inlineStr` (`00000000020238070001`), e filtros sem resultado (`start=2024-...` ou `subject=999999`) retornam apenas a linha de cabeçalho (`1` linha).<br/>2) `test_permissions_validation_and_method`: usuário autorizado só no TJDFT recebe `403` para `STJ`/`TJDFT,STJ`, `400` para data `< 2010` ou `outcome=granted`, `405` em `POST`, e `401` sem autenticação.<br/>3) `test_formula_text_xml_escaping_and_numbers`: textos iniciando com `=HYPERLINK(...)` são gravados como texto literal (zero tags `<f>` de fórmula).<br/>4) `test_explicit_utf8_and_unicode_roundtrip`: acentos, símbolos e caracteres Unicode preservados em UTF-8 estrito.<br/>5) `test_malformed_controls_and_surrogates`: caracteres de controle/surrogates removidos sem corromper o XML.<br/>6) `test_large_unicode_export_and_literal_formula_prefixes`: exportação de **10.000 linhas** sem fórmulas executáveis (`=`, `+`, `-`, `@`). |
| **Execução da suíte no CI em 2 estágios (`main`)** | [GitHub Actions Run #48445321320](https://github.com/DatumLex/datumlex-core/actions/runs/48445321320) *(via [PR #216](https://github.com/DatumLex/datumlex-core/pull/216))* | Executa `backend/tests/test_excel_report.py` no **Secondary Build com PostgreSQL isolado** (291 testes PostgreSQL aprovados na validação mais recente descrita em [`continuous-integration.md`](continuous-integration.md#7-resultados-e-evid%C3%AAncias)). |
| **Evidência de download via navegador (auditoria Sprint 3)** | `auditoria/evidencias/browser-exports.log` *(registrado na auditoria da entrega)* | Confirmou download de arquivo `.xlsx` válido (assinatura ZIP no cabeçalho) e resposta HTTP `200 application/vnd.openxmlformats-officedocument.spreadsheetml.sheet` no endpoint `/api/report.xlsx/`. |

#### Etapa 5.6 — Registro Explícito de Gaps (Critério 4 da `#209`) e Melhorias Implantadas na Sprint 4

Em aderência direta ao critério *"Record any missing link as a gap"* da issue `#209`, os elos ausentes ou parciais encontrados na auditoria da US-38 estão registrados abaixo:

| ID | Etapa afetada | Gap real identificado na auditoria | Impacto / Situação na US-38 (`#130`) | Ação corretiva já implantada ou planejada |
|---|---|---|---|---|
| **G-01** | **DoR** | Ausência de comentário formal de `Readiness review` na `#130` e de data real de início em `#131`/`#132` antes do início da codificação. | Rastreabilidade temporal da entrada na Sprint 3 precisou ser reconstruída a partir da data do commit (`13/11`). | Na Sprint 4, o PO aplicou o `Readiness review` antes de iniciar `#209` (`09/12`) e o template de PR passou a exigir seção explícita de **Readiness (DoR)**. |
| **G-02** | **Sprint Backlog / Especificação (`#131`)** | A task `#131` (*Specify the spreadsheet export contract*) foi fechada sem documento de contrato separado, apenas referenciando a implementação da PR `#197`. | Contrato da planilha existe no código (`excel_report.py`) e nos testes, mas não em documento versionado prévio à codificação. | Documentado explicitamente no comentário de `18/11` na `#131` e neste mapa de rastreabilidade; próximas entregas exigem contrato versionado antes do fechamento de task de especificação. |
| **G-03** | **Version Control (`#132` / PR `#197`)** | O commit `2630d2b` e a descrição da PR `#197` não incluíram `Refs #132` / `Resolves #132` (vínculo existia apenas no nome da branch `feat/132-...` e foi complementado em comentário posterior em `18/11`). | Quebra parcial do rastreamento automático Git → Issue na data do merge. | Na Sprint 4, [PR #216](https://github.com/DatumLex/datumlex-core/pull/216) adicionou [`.github/pull_request_template.md`](https://github.com/DatumLex/datumlex-core/blob/main/.github/pull_request_template.md) exigindo `Refs #<task>`, `DoR` e `DoD` em toda PR. |
| **G-04** | **Critérios de Aceite / Produto (US-38 `#130`)** | Os critérios originais da `#130` pediam abas de *summary, source records, **theses**, methodology e **data dictionary*** + *source links*. O código entregue em `routes/excel_report.py` entrega 4 abas (**`Documentos`**, **`Indicadores`**, **`Trimestres`**, **`Contexto`**) — **ainda não inclui** abas dedicadas de **Teses** e **Dicionário de dados**, **links diretos por registro** nem exportação filtrada por `outcome != "all"` (hoje retorna HTTP `400` exigindo `outcome=all`). | Entrega funcional cobre exportação segura e reconciliada dos registros DataJud e indicadores, mas **não satisfaz integralmente** os 3 critérios da `#130`. | Por rigor de DoD, a **US-38 (`#130`) permanece `OPEN` com Aceite Parcial do PO** e backlog de evolução explícito — não foi fechada indevidamente como 100% concluída. |
| **G-05** | **Aceite do PO / Fechamento** | Não havia parecer formal de `Product Owner acceptance` registrado na `#130` nem na revisão de encerramento da Sprint 3. | Faltava registrar o veredito de valor de negócio e a decisão sobre os itens parciais. | Parecer formal de **Aceite Parcial com Gaps** preparado pelo PO na Sprint 4 para registro na `#130` e validação ao vivo na `#209`. |

---

### 6. Critérios de aprovação do Req Track (DoD da Issue `#209`)

- [x] Necessidade original do cliente vinculada à US-38 (`#130`) e aos seus critérios de aceite.
- [x] Verificação do Definition of Ready (DoR) aplicada à US-38 com pontos atendidos e lacunas registradas.
- [x] Vínculo explícito entre `Epic #126` → `US-38 #130` → `Tasks #131/#132` → `branch`, `commits` e `PRs #197/#200` → código-fonte.
- [x] Evidências de testes automatizados (`test_excel_report.py`), CI (`runs/48445321320`) e validação de exportação vinculadas.
- [x] Todos os elos ausentes e desvios funcionais registrados transparentemente como gaps (`G-01` a `G-05`).
- [ ] Revisão ao vivo do exemplo pelo Product Owner com o professor e registro do feedback na issue `#209` *(prevista para `2026-12-11`)*.

---

### Referências

- [Issue #209 — Trace Requirements to Delivery](https://github.com/DatumLex/datumlex-core/issues/209)
- [Product Vision](../product/product-vision.md) · [Personas](../product/personas.md) · [Client Alignment](../product/client-alignment.md) · [Product Roadmap](../product/product-roadmap.md)
- [Product Backlog (README)](../README.md#product-backlog) · [User Stories Catalog](../agile/user-stories.md) · [MoSCoW & Planning Poker](../agile/moscow-and-planning-poker.md)
- [Definition of Ready](../agile/definition-of-ready.md) · [Definition of Done](../agile/definition-of-done.md) · [Product Owner Guide](../agile/product-owner-guide.md)
- [End-to-End Development Process](../development/development-process.md) · [Branch Standards](../development/branch-standards.md) · [Commit Standards](../development/commit-standards.md)
- [Integração Contínua (CI)](continuous-integration.md) · [Testes Unitários](test-units.md) · [Deploy Contínuo (CD)](continuous-deployment.md)
