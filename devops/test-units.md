### Introdução

Este documento estabelece os parâmetros e requisitos técnicos de Testes Unitários dentro da dimensão de DevOps da equipe Legacy Tech.

### 1. Definição de unidade

Os Testes Unitários atuam na validação isolada das menores unidades de código manipuláveis do sistema, como funções de importação e coleta de dados, testes de pipeline, NLP, integridade com o banco, métodos de serviços de API e componentes visuais individuais.

### 2. Quando os testes são implementados? 

Os testes unitários devem ser implementados durante o desenvolvimento, preferencialmente na mesma entrega da funcionalidade.

| Momento | Quando implementar | Exemplo no DatumLex |
|---|---|---|
| **Nova funcionalidade** | Quando uma nova regra ou comportamento é desenvolvido. | Implementação do cálculo de dias de um período. |
| **Correção de bugs** | Quando um defeito é identificado, preferencialmente antes da correção. | Corrigir uma falha no tratamento de anos bissextos. |
| **Alteração de regra de negócio** | Quando o comportamento esperado da aplicação é modificado. | Alteração da data mínima permitida nas consultas. |
| **Refatoração de código** | Quando o comportamento que será preservado ainda não possui cobertura suficiente. | Reestruturação da função de validação de períodos. |
| **Identificação de lacunas de cobertura** | Quando são encontrados cenários relevantes ainda não testados. | Consultas com datas inicial e final iguais. |

### 3. Responsáveis pela aplicação e correção de testes 

| Responsável | Atribuição |
|-------------|------------| 
| Desenvolvedor	| Implementar testes e corrigir falhas relacionadas ao código. |
| Revisor de código | Verificar a qualidade e a cobertura dos testes. | 
| DevOps | Manter o pipeline e garantir a execução automatizada dos testes. |

### 4. Qual a estratégia? 

A estratégia adotada será baseada em testes unitários automatizados, com foco na validação das regras de negócio e na prevenção de regressões integrados ao pipeline de CI/CD.

| Técnica |	Objetivo |
|---------|----------|
| Particionamento de equivalência |	Validar entradas válidas e inválidas. |
| Análise de valores-limite |	Verificar comportamentos nos limites permitidos. |
| Testes de exceção	| Garantir o tratamento correto de entradas inválidas. |
| Testes de regressão | Evitar que erros corrigidos voltem a ocorrer. |
| Mocking |	Isolar dependências externas, como banco de dados, serviços e relógio do sistema. |

#### Padrão de implementação

Para implementação de testes unitários, será adotado o padrão AAA (Arrange, Act, Assert), uma abordagem que organiza cada teste em três etapas, facilitando a leitura, manutenção e a identificação de falhas. 

***Arrange (Preparar)***: etapa responsável por preparar o ambinte necessário para a execução do teste. 

- Definir os dados de entrada; 
- Configurar objetos e variáveis; 
- Isolar depedências externas utilizando mocks; 
- Definir o resultado esperado conforme a regra de negócio; 

***Act (Executar)***: etapa responsável por executar a função ou método que está sendo testado. 
- Executar a unidade de código; 
- Capturar o resultado retornado; 
- Foco em apenas um comportamento específico; 

***Assert (Verificar)***: etapa responsável por validar se o comportamento obtido corresponde ao resultado esperado. 

- Comparar resultados; 
- Verificar exceções esperadas; 
- Validar o cumprimento das regras de negócios; 
- Identificar comportamentos incorretos; 

> Porque usar o padrão AAA: 
> Padronização de estrutura de implementação para todos os desenvolvedores, além de legibilidade para melhor compreensão do objetivo de cada teste, manutentabilidade, identificação de falhas, isolamento, escalabilidade, revisão de código e automação. 

### 5. Critérios de aprovação 

- 100% dos testes unitários aprovados.
- 80% de cobertura mínima sugerida para código novo.
- Bloqueio do merge em caso de falhas ou cobertura insuficiente.
- Preservação das regras de negócio.
- Execução automatizada a cada Pull Request.

### Diagrama que explica todo o processo 

<img width="2542" height="2038" alt="mermaid-diagram" src="https://github.com/user-attachments/assets/2ae463bc-6692-4f5a-9049-e1ab56247efe" />
