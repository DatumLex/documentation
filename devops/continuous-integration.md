# DevOps — Integração Contínua (CI) e SLA | DatumLex

### Introdução

Este documento estabelece os parâmetros e requisitos técnicos de Integração Contínua e monitoramento de SLA da equipe Legacy Tech no DatumLex.

O cliente interno é o próprio time de desenvolvimento. O objetivo é permitir que as novas tasks da quarta sprint sejam desenvolvidas, testadas e integradas por um processo automatizado, rastreável e seguro.

A organização utiliza as páginas de CI e processo da SQLutions como referência, adaptadas à arquitetura e às evidências do DatumLex.

### 1. Definição de Integração Contínua

A Integração Contínua executa verificações automatizadas sobre as contribuições para identificar falhas de qualidade, comportamento e integração antes de incorporar as alterações à `main`.

Linux é o ambiente oficial. Uma única pipeline no GitHub Actions possui dois estágios sequenciais:

| Estágio | Responsabilidade |
|---|---|
| Commit Build | Verificar dependências, qualidade, formatação, testes unitários e validações rápidas. |
| Secondary Build | Validar PostgreSQL, migrações, coleta, importação, extração, processamento, agendamento, ETL, NLP, documentos, build do frontend e cobertura. |

São utilizados Python, Django, PostgreSQL, Node.js, React/Vite, Ruff, ESLint, pytest e unittest. O Secondary Build depende da aprovação do Commit Build.

O identificador da versão é o código único de um commit no Git. Ele permite conferir se os testes e a eventual publicação correspondem à mesma versão.

### 2. Quando as validações são executadas?

- Durante o desenvolvimento: executar localmente as verificações pertinentes.
- Pull Requests para a `main`: executar os dois estágios obrigatórios.
- Após integração na `main`: validar a versão integrada antes de avaliar sua publicação.
- Correção de bugs: executar um teste de regressão que reproduza o problema.
- Refatoração: preservar os comportamentos existentes por meio dos testes.
- Execuções agendadas apenas para indicadores: coletar métricas, sem representar aprovação dos builds.

### 3. Responsáveis pela aplicação e correção

| Responsável | Atribuição |
|---|---|
| Desenvolvedor (DEV) | Implementar testes, corrigir falhas e manter status e responsável da task atualizados. |
| Revisor de código | Avaliar alterações, testes, cobertura e rastreabilidade de forma independente. |
| DevOps | Manter pipeline, automação do SLA, histórico persistente e evidências. |
| Product Owner (PO) | Avaliar prioridade e garantir a atribuição de um responsável. |
| Scrum Master (SM) | Atuar nos escalonamentos e na remoção de impedimentos. |
| Administrador do repositório | Manter permissões, checks e proteções da `main`. |

### 4. Qual a estratégia?

A estratégia oferece retorno rápido antes de executar as validações mais completas.

| Técnica | Objetivo |
|---|---|
| Validação de dependências | Identificar inconsistências na preparação do ambiente. |
| Ruff e verificações do frontend | Preservar qualidade e formatação do código. |
| Testes unitários | Validar comportamentos isolados e prevenir regressões. |
| Integração com PostgreSQL | Verificar componentes com um banco real, descartável e isolado. |
| Validação de migrações | Identificar inconsistências na evolução da estrutura do banco. |
| Build do frontend | Confirmar a compilação da aplicação. |
| Cobertura | Evidenciar código exercitado e lacunas de teste. |
| Checks obrigatórios | Impedir aprovação de validações incompletas ou reprovadas. |

#### Padrão de execução

**Commit Build — validar rapidamente:** preparar dependências, executar qualidade e formatação, testes unitários, testes de utilitários do frontend e testes dos controles de CI, CD e SLA. Testar os controles de CD não executa deploy.

**Secondary Build — validar a integração:** iniciar somente após sucesso do primeiro estágio; usar PostgreSQL isolado; validar migrações e a suíte completa do backend; executar os processos de dados; compilar o frontend e gerar cobertura.

**Consolidação — verificar a elegibilidade:** reunir resultados, duração e cobertura; vincular evidências à task, versão e Pull Request; respeitar revisão independente e proteções da `main`.

Os contextos existentes `Test 1 - Reference idempotency` e `Test 3 - NLP evidence integrity` devem exigir os dois estágios completos e aprovados. Falha, cancelamento, ausência ou estágio ignorado não equivalem a aprovação.

Os testes relevantes antes distribuídos no job Windows permanecem na suíte Linux. Os dois testes específicos de PowerShell continuam disponíveis como diagnóstico manual, sem obrigatoriedade de Windows e sem contornar políticas de execução. Quatro testes de processamento saíram da seleção rápida, mas continuam na suíte PostgreSQL; a descoberta completa não foi reduzida.

> Por que dois estágios: reduzir o tempo de retorno ao desenvolvedor e executar a integração somente após a aprovação das verificações iniciais.

### 5. Critérios de aprovação

- Todos os testes obrigatórios aprovados.
- Qualidade e formatação aprovadas.
- Commit Build e Secondary Build concluídos com sucesso.
- Checks obrigatórios de integridade aprovados.
- Funcionalidades e regras de negócio preservadas.
- Evidências vinculadas à task, versão e Pull Request.
- Aprovação independente conforme a proteção da `main`.
- Nenhuma remoção de teste ou desativação de regra apenas para aprovar o pipeline.

Não se apresenta uma meta sugerida de cobertura como controle já implementado. Um limite para código novo precisa ser formalizado e configurado antes de ser declarado bloqueio automático.

### 6. Monitoramento de SLA das tasks

#### Escopo e prazos

Monitorar exclusivamente as tasks #209 a #214 da Sprint 4 no Product Backlog. A verificação ocorre a cada hora, considerando horas corridas.

| Condição | Prazo desde o início da condição | Notificação |
|---|---:|---|
| Task permanece em In Progress | 24 horas | DEV responsável e PO |
| Task permanece em In Progress | 36 horas | SM, como escalonamento |
| Task permanece sem responsável, independentemente do status | 24 horas | PO, solicitando atribuição de DEV |
| Task permanece sem responsável, independentemente do status | 36 horas | SM, como escalonamento |

Sem responsável, não existe DEV para mencionar; o comentário deve explicitar essa condição. As contas GitHub do PO e do SM precisam ser configuradas e verificadas antes da ativação.

#### Regras de contagem

- Iniciar a contagem de In Progress na transição confiavelmente observada para esse status.
- Iniciar a contagem de ausência de dono quando essa condição for confiavelmente observada.
- Manter as duas contagens independentes: uma task em Backlog com dono não inicia contagem; uma task em Backlog sem dono inicia a contagem de ausência de responsável.
- Contar 24 e 36 horas a partir do mesmo início de cada condição. O escalonamento ocorre 12 horas após o primeiro limite.
- Sair de In Progress encerra seu intervalo; atribuir um DEV encerra o intervalo sem dono. Uma condição não reinicia a outra.
- Preservar intervalos anteriores. Uma nova ocorrência inicia um novo intervalo.
- Não usar `updated_at` da issue como horário de mudança de status.
- Sem histórico confiável, usar a primeira observação e registrar que o tempo medido é um limite inferior, não a duração real conhecida.

#### Notificações e histórico

Registrar comentários na issue com menções às contas GitHub dos responsáveis. Preservar condição, início observado, tempo decorrido, limite, destinatários e identificador da notificação enviada.

Consolidar condições simultâneas em um comentário, sem repetir destinatários. Notificar cada limite uma vez por ocorrência. Enquanto o problema persistir, repetir lembretes a cada 24 horas após a última notificação bem-sucedida da condição, incluindo o SM após o escalonamento.

Avaliar o limite de 36 horas independentemente dos lembretes para não atrasar o escalonamento. O agendamento horário pode sofrer atraso; não há garantia de envio exatamente no instante de 24 ou 36 horas.

Restaurar o histórico persistente confiável antes de processar as tasks. Simulações não devem comentar nem reiniciar o histórico. Em falha de API ou restauração, interromper as notificações e registrar erro sem informações confidenciais.

#### Situação da implementação

**As regras novas de aviso ao PO, escalonamento em 36 horas e contagem independente de tasks sem dono são requisitos documentados, ainda pendentes de implementação e validação.** Os 32 testes de SLA anteriormente aprovados validam a versão anterior, não essas funcionalidades novas.

A ativação depende de `SLA_PROJECTS_TOKEN` com leitura do Projects da organização, permissão de escrita de comentários nas issues e contas DEV/PO/SM verificadas. O histórico existente deve ser preservado durante a evolução da automação.

Devem ser testados: Backlog, In Progress abaixo e acima dos limites, ausência de dono, transições de status e responsável, condições simultâneas, duplicidades, lembretes, falta de destinatário e falha de API ou restauração.

O SLA integra esta documentação de CI como acompanhamento do processo de desenvolvimento. Seu workflow horário não constitui outra pipeline de CI da aplicação. O atraso gera alertas; não foi criado um bloqueio de merge por SLA.

```mermaid
flowchart TD
    A[Verificar tasks a cada hora e restaurar histórico] --> B[Acompanhar In Progress e ausência de dono]
    B --> C{24 horas?}
    C -->|Sim| D[Avisar DEV e PO ou somente PO se não houver dono]
    B --> E{36 horas?}
    E -->|Sim| F[Escalar ao SM]
    D --> G[Evitar duplicidade e preservar histórico]
    F --> G
    G --> H[Lembrar a cada 24 horas enquanto persistir]
```

### 7. Resultados e evidências

A validação local pareada utilizou Linux via WSL2, Python 3.13.18, Node.js 24.24.0 e PostgreSQL 17.12, sem banco de produção.

| Validação | Resultado após a correção |
|---|---:|
| Testes unitários rápidos do backend | 83 aprovados |
| Suíte PostgreSQL | 291 aprovados, 3 ignorados preexistentes |
| Controles de CI | 26 aprovados |
| Controles de CD e saúde da API | 29 aprovados |
| SLA anterior | 32 aprovados |
| Ruff e formatação afetada | Aprovados |
| Cobertura de linhas do backend | 86,11% |
| Cobertura de ramificações do backend | 75,03% |

Os três testes ignorados correspondem a dois casos exclusivos de PowerShell e um caso opcional dependente de evidência NLP local. Os dois diagnósticos PowerShell passaram em contexto normal de usuário Windows.

Os testes e o build do frontend passaram. A cobertura de utilitários Node foi de 32/32 linhas e 28/28 ramificações; isso não representa cobertura completa dos componentes React. A medição suplementar dos controles foi de 72%, com limitação de subprocessos, e não substitui a cobertura dos estágios.

| Estágio | Antes | Depois |
|---|---:|---:|
| Commit Build | 37,419 s | 20,896 s |
| Secondary Build | 67,897 s | 48,005 s |
| Total | 105,316 s | 68,901 s |

Os testes rápidos anteriores eram 87; os quatro casos transferidos permanecem na suíte completa. A suíte PostgreSQL e a cobertura foram preservadas. Os tempos são uma observação local pareada, não garantia de desempenho no GitHub Actions.

Comandos reproduzíveis, executados no repositório de código `datumlex-core` com PostgreSQL descartável:

```text
python scripts/ci/pipeline.py all
python -m unittest discover -s scripts/ci/tests -v
python -m unittest discover -s scripts/devops/tests -v
python -m unittest discover -s scripts/tests -v
python scripts/ci/lint.py backend
```

A simulação local controlada está disponível em `all --simulate-unit-failure --output output/ci/failure-demo`. Nunca fornecer credenciais de produção como `CI_DATABASE_URL`.

Evidências históricas:

- [CI completo anterior na main](https://github.com/DatumLex/datumlex-core/actions/runs/48445321320).
- [Execução de indicadores com builds ignorados](https://github.com/DatumLex/datumlex-core/actions/runs/48464365725), que não autoriza publicação.
- [Falha anterior de credencial do SLA](https://github.com/DatumLex/datumlex-core/actions/runs/48525136848), ocorrida antes da restauração do estado.

A correção Linux local `61faacbae865bf3ec725e76d3cecbbe4568f5a96` corresponde aos arquivos testados. A comparação partiu de `96d5cb07d78837342abaf2e027d8f26b8e0b4f62`, com checksum de integridade do conjunto de alterações `493265dc224a43c72857739dd13af799b56a6a98fb3b37aa67f36e0ae3bd08a7`.

Os relatórios locais do código estão em `documentation/devops/linux-two-stage-validation-2026-12-10.md` e `documentation/devops/evidence/linux-two-stage-ci-2026-12-10.json`, ainda não publicados na main do código. Os links históricos não comprovam a correção Linux não publicada.

### 8. Pendências e limites

- Publicar e validar a correção Linux no GitHub Actions mediante autorização específica para o código.
- Demonstrar no ambiente hospedado o bloqueio do segundo estágio após falha unitária e remover a falha temporária.
- Confirmar proteções e aprovação independente para a versão candidata.
- Implementar e validar as novas regras de SLA sem perder histórico.
- Demonstrar rastreabilidade e eficácia pelas novas tasks da Sprint 4, sem reexecutar indiscriminadamente sprints anteriores.

O [deploy está documentado separadamente](continuous-deployment.md). A aprovação do CI não autoriza, por si só, publicação em produção.

### Diagrama do CI

```mermaid
flowchart TD
    A[Task e Pull Request] --> B[Commit Build em Linux]
    B --> C{Aprovado?}
    C -->|Não| D[Bloquear integração e não executar Secondary Build]
    C -->|Sim| E[Secondary Build com PostgreSQL isolado]
    E --> F{Aprovado?}
    F -->|Não| D
    F -->|Sim| G[Checks obrigatórios e revisão independente]
    G --> H[Elegível para integração]
```

### Referências

[Ambiente de CI da SQLutions](https://github.com/SQLutionsFATEC/API-5-Semestre/wiki/DevOps-%E2%80%90-Continuous-Integration) e [processo de CI](https://github.com/SQLutionsFATEC/API-5-Semestre/wiki/Processo-%E2%80%90-Continuous-Integration), consultados em 10 de dezembro de 2026, versão da Wiki `bf8153ae8590bf83de15484ef8acb67b15c04324`. Não foram transferidos resultados de produção, credenciais ou estimativas de custo da referência.
