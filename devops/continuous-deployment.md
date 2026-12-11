# DevOps — Deploy e Entrega Contínua (CD) | DatumLex

### Introdução

Este documento estabelece os parâmetros e requisitos técnicos de deploy da equipe Legacy Tech no DatumLex.

O cliente interno é o time de desenvolvimento. O objetivo é disponibilizar versões aprovadas pelo CI com autorização, rastreabilidade, verificações de saúde e preparação para recuperação, preservando o PostgreSQL existente.

### 1. Definição de deploy e Entrega Contínua

Deploy é a publicação de uma versão da aplicação no ambiente de hospedagem. A Entrega Contínua prepara versões validadas para publicação controlada.

O identificador da versão é o código único de um commit no Git. A publicação deve utilizar exatamente a versão aprovada pelo CI.

| Componente | Hospedagem de referência |
|---|---|
| Frontend | Render Static Site: datumlex-demo-web, diretório frontend |
| Backend | Render Web Service: datumlex-demo-api, diretório backend |
| Banco | PostgreSQL existente no Render |

O Render concentra a operação em uma plataforma acessível, preservando a arquitetura. Não são necessários novos serviços pagos, migração para MySQL, AWS ou outra plataforma de containers.

### 2. Quando o deploy é executado?

- Após integração na `main`: verificar a execução completa do CI para a versão atual.
- Antes da publicação: confirmar autorização, ativação, credenciais e condições de recuperação.
- Durante a publicação: acompanhar a operação e conferir a versão publicada.
- Após a publicação: executar health checks e smoke tests.
- Em falha: interromper o avanço, preservar evidências e avaliar recuperação.

**Manter `CD_ENABLED=false`.** Na última inspeção, a variável remota não estava configurada e o workflow local utilizava false como padrão; portanto, a publicação estava efetivamente desabilitada. Não se afirma que um valor remoto foi alterado nesta atualização.

A nova implementação não executou uma publicação real. A versão anteriormente observada nos serviços Render foi `bc45cda8cf0546f6814943beb83c97ef17d87ec4`, com deploy automático nativo desligado.

### 3. Responsáveis pela publicação e recuperação

| Responsável | Atribuição |
|---|---|
| Desenvolvedor | Informar alterações, dependências e impactos de migração. |
| Revisor de código | Avaliar riscos e alterações de forma independente. |
| DevOps | Manter controles, verificações, evidências e procedimento de recuperação. |
| Responsável pelo ambiente | Administrar credenciais, permissões e autorização de publicação. |
| Time de desenvolvimento | Verificar fluxos essenciais e colaborar na recuperação. |

### 4. Qual a estratégia?

| Técnica | Objetivo |
|---|---|
| Verificação da origem do CI | Aceitar somente execução oficial, completa e aprovada por push na main. |
| Identificador da versão | Conferir a mesma versão no CI e no Render. |
| Controle de ativação | Bloquear publicação sem autorização e requisitos atendidos. |
| Secrets | Evitar credenciais em código, documentação e logs. |
| Controle de gatilhos externos | Evitar publicações paralelas ou duplicadas. |
| Health checks e smoke tests | Verificar saúde da API, PostgreSQL e resposta do frontend. |
| Evidências persistentes | Registrar resultado, duração, versão e diagnóstico. |
| Recuperação revisada | Considerar a compatibilidade do código com o banco antes de reverter. |

#### Padrão de execução

**Preparar:** verificar origem do CI, conclusão dos dois estágios Linux e checks de integridade, versão atual da main, autorização e evidências de recuperação.

**Publicar:** conferir serviços, repositório, branch, diretórios e deploy automático desligado; solicitar a versão aprovada para o backend; aguardar confirmação da versão e saúde; publicar e verificar o frontend.

**Verificar:** registrar identificador da publicação, versão anterior e atual, resultado, duração e falhas sanitizadas. Se a versão desejada já estiver publicada, verificar seu funcionamento sem criar publicação duplicada. Se a main mudar, interromper os próximos passos.

O processo é sequencial, não atômico. Uma publicação parcial exige avaliação do operador; não há garantia demonstrada de indisponibilidade zero.

O workflow de CD não cria outra pipeline de CI. Os scripts pertinentes são `.github/workflows/cd.yml` e `scripts/devops/deploy_render.py`. Os relatórios têm caminhos fixos `output/cd/deployment.json` e `output/cd/api-health.json`; destinos arbitrários e rotas não permitidas são rejeitados.

#### Credenciais e autorização

A existência de `RENDER_API_KEY` foi verificada por metadados; o valor e sua validade não foram recuperados. `CD_READINESS_JSON` estava ausente no escopo inspecionado.

A configuração de prontidão exige versão aprovada, validade futura com fuso horário, revisor independente e referências reais de restauração, revisão de migrações e controle de gatilhos. São declarações revisadas pelo operador, não prova criptográfica nem substituto de testes reais.

Configurar credenciais em **Settings > Secrets and variables > Actions**. Configurar revisores e restrição à main em **Settings > Environments > render-production**. Na inspeção registrada, esse ambiente não possuía revisores obrigatórios nem restrições de branch; nomear o ambiente no YAML não cria essas proteções.

Não preencher referências fictícias nem ativar CD para testar a documentação.

### 5. Critérios de aprovação

- CI oficial completo e aprovado por push na main para a versão atual.
- Commit Build, Secondary Build Linux e checks de integridade aprovados, sem ignorados ou cancelados.
- Correspondência entre versão validada e publicada.
- Autorização independente e ativação explícita.
- Credenciais e configurações válidas.
- Controle dos gatilhos externos.
- Migrações e recuperação revisadas.
- Health checks e smoke tests aprovados.
- Evidências do resultado e duração preservadas.

Execuções de Pull Request, indicadores agendados e versões desatualizadas não autorizam deploy. Execução manual e transporte local `--use-gh` são apenas avaliações; sua combinação com execução real é rejeitada.

### 6. Segurança, PostgreSQL e recuperação

O build existente do backend executa `migrate --noinput` e `bootstrap_support`. Embora o novo publicador não execute SQL diretamente, um deploy real pode executar esses comandos existentes.

A migração `0002_resource_schema.py` registra transição destrutiva do modelo anterior. A reversão de `0004_stj_merit_outcomes.py` não restaura os dados anteriores. O estado das migrações em produção e uma restauração efetivamente testada continuam sem comprovação.

- Preservar infraestrutura e dados existentes.
- Não expor tokens, senhas, cookies ou erros brutos de credenciais.
- Não utilizar PostgreSQL de produção nos testes.
- Não restaurar automaticamente o banco de produção.
- Não presumir que voltar o código desfaz alterações no banco.
- Reverter o código somente se houver compatibilidade com a estrutura atual.
- Exigir autorização separada e ensaio isolado para restauração do banco.

#### Gatilhos externos

O arquivo local `frontend/vercel.json` prepara `git.deploymentEnabled=false`. Metadados do bot oficial identificaram `frontend` como diretório do projeto Vercel. O arquivo ainda não havia sido publicado nem confirmado operacionalmente.

Uma configuração local não desliga integrações remotas, hooks desconhecidos ou publicações manuais. A Vercel ainda possui uma publicação anterior. O desligamento do gatilho Railway foi informado pelo responsável, sem verificação administrativa independente.

Não excluir integrações, pausar a aplicação anterior ou alterar domínios como alternativa à falta de acesso. Confirmar o controle dos gatilhos antes de publicar código que possa disparar produção.

### 7. Resultados e evidências

Os testes locais dos controles de CD e saúde da API apresentaram **29 aprovações**. Isso não comprova publicação real.

Comandos de avaliação no repositório de código `datumlex-core`:

```text
python -m unittest discover -s scripts/devops/tests -v
python scripts/devops/deploy_render.py --run-id 48445321320 --use-gh
```

Sem prontidão, o resultado esperado é bloqueio com `CD_READINESS_MISSING`. A execução de indicadores é rejeitada com `CI_PROVENANCE_REJECTED`. A falha original do CD ocorreu ao interpretar configuração de prontidão vazia; o tratamento local passou a identificar a condição específica sem expor credenciais.

Verificações da aplicação anteriormente publicada confirmaram:

- Frontend e arquivos HTML, JavaScript e CSS responderam com sucesso.
- O frontend utiliza a API do Render.
- A API respondeu com PostgreSQL disponível.
- Verificações de CORS e CSRF passaram; sessão anônima respondeu 401.
- O usuário realizou login, manteve sessão após recarregar e navegou para Fontes e cobertura.

A primeira chamada de saúde expirou após 40 segundos; uma posterior respondeu 200. Não foi determinada causa definitiva, nem medida uma taxa de disponibilidade. Nenhuma senha ou valor de cookie foi armazenado.

Essas evidências são da versão existente, não do novo pipeline de publicação.

- [CI completo anterior](https://github.com/DatumLex/datumlex-core/actions/runs/48445321320).
- [Avaliação original de CD bloqueada](https://github.com/DatumLex/datumlex-core/actions/runs/48445737228).
- [Metadados oficiais do diretório frontend da Vercel](https://github.com/DatumLex/datumlex-core/pull/220#issuecomment-7570836145).

### 8. Monitoramento e pendências

O monitoramento da API é horário, no minuto 17, com execução manual, no máximo três tentativas de leitura e retenção de artefatos por 30 dias. O agendamento pode atrasar. Falhas aparecem no Actions; não foi configurado canal externo de mensagens.

O **SLA das tasks pertence ao [documento de CI e SLA](continuous-integration.md#6-monitoramento-de-sla-das-tasks)**. Monitoramento da API e SLA de desenvolvimento têm finalidades distintas.

Permanecem pendentes:

- Validação hospedada das correções de código mediante autorização.
- Credenciais, aprovação independente e proteções de publicação.
- Evidências reais de backup e restauração isolada.
- Revisão das migrações e confirmação dos gatilhos externos.
- Autorização específica para demonstrar publicação e recuperação reais.
- Acompanhamento da continuidade do PostgreSQL: a expiração anteriormente observada era 22 de dezembro de 2026, sujeita a confirmação pelo responsável.

Não há evidência de rollback real, restauração bem-sucedida, capacidade de escala, custo ou objetivo de recuperação medido. Esta atualização documental não executa deploy nem modifica PostgreSQL.

### Diagrama do processo

```mermaid
flowchart TD
    A[CI completo aprovado na main] --> B[Conferir origem e identificador da versão]
    B --> C[Revisar autorização e recuperação]
    C --> D{Publicação habilitada e aprovada?}
    D -->|Não| E[Registrar avaliação ou bloqueio]
    D -->|Sim| F[Publicar backend no Render]
    F --> G[Conferir versão e saúde com PostgreSQL]
    G --> H[Publicar e verificar frontend]
    H --> I[Registrar resultado e duração]
    F -->|Falha| J[Interromper e avaliar recuperação]
    G -->|Falha| J
    H -->|Falha| J
```

### Referências

[Ambiente de deploy da SQLutions](https://github.com/SQLutionsFATEC/API-5-Semestre/wiki/DevOps-%E2%80%90-Deploy) e [processo de deploy](https://github.com/SQLutionsFATEC/API-5-Semestre/wiki/Processo-%E2%80%90-Deploy), consultados em 10 de dezembro de 2026, versão da Wiki `bf8153ae8590bf83de15484ef8acb67b15c04324`.

O DatumLex mantém Render, PostgreSQL e aprovação da versão exata pelo CI. Não adota automaticamente a infraestrutura AWS/Cloudflare/MySQL, a imagem mutável latest ou alegações de custo e capacidade da referência.
