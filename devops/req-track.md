## Req Track — Problemas do Scrum e soluções com DevOps

O Req Track (Requirements Tracking) tem como objetivo garantir a rastreabilidade dos requisitos, desde a proposta de solução até a entrega do código e sua validação.

### 1. Quais foram os problemas identificados?

A auditoria da Sprint 2 e o diagnóstico de CI da Sprint 4 registraram problemas relevantes para o processo.

| Problema | Consequência | Como combater com DevOps |
|---|---|---|
| Falta de rastreabilidade completa | Dificuldade em comprovar qual requisito foi implementado. | Vincular requisitos, issues, commits e Pull Requests. |
| Histórias sem estimativas | Dificuldade de planejamento da capacidade da Sprint. | Refinar e dimensionar as histórias antes do planejamento. |
| Issues encerradas sem evidências suficientes | Funcionalidades consideradas concluídas sem comprovação integral. | Estabelecer critérios de conclusão e exigir evidências. |
| Testes desatualizados | Falhas na validação do comportamento da aplicação. | Revisar testes quando houver mudanças no contrato. |
| Workflows independentes sem controle compartilhado de qualidade | Execuções desnecessárias e desperdício de recursos. | Organizar a pipeline com etapas dependentes. |
| Divergência entre o andamento das tarefas e a conclusão das histórias | Visão imprecisa do progresso do produto. | Verificar individualmente as tarefas e os critérios de aceite da história. |

### 2. Combater os problemas em cada etapa do Req Track

| Etapa | Risco | Regra proposta |
|---|---|---|
| Proposta de solução | Objetivo indefinido. | Documentar o problema e o valor esperado. |
| Requisitos | Requisitos ambíguos. | Identificar e documentar cada requisito. |
| MVP | Crescimento descontrolado do escopo. | Priorizar funcionalidades essenciais. |
| Product Backlog | Histórias incompletas. | Definir prioridade, descrição e critérios de aceite. |
| Definition of Ready (DoR) | Iniciar tarefas sem preparação. | Verificar se o item está suficientemente refinado. |
| Sprint Backlog | Falta de acompanhamento. | Registrar responsáveis operacionais, dependências e andamento. |
| Controle de versão | Código sem vínculo com o requisito. | Padronizar branches, commits e Pull Requests. |
| Pipeline CI | Código com falhas chegando à branch principal. | Automatizar verificações e testes unitários. |
| Definition of Done (DoD) | Encerramento prematuro. | Exigir evidências de conclusão e qualidade. |