# Dicionário da EAP - SubTracker

**Versão:** 2.1  
**Data da revisão documental:** 28/11/2026

> Esta revisão atualiza os recursos e o estado do repositório, sem declarar aceite funcional. As estimativas detalhadas abaixo são a decomposição anterior (228 h de pacotes + 23 h de contingência), não ratificada como alocação do total agregado de 152 h adotado no Business Case e no Plano para esta revisão. A distribuição das 138 h de trabalho e das 14 h de contingência por pacote/pessoa permanece pendente; os valores antigos são preservados para rastreabilidade, não como baseline vigente.

> As datas de início e término abaixo são datas planejadas na versão anterior, não evidência de execução. O Termo de Abertura registra Marco 2 em 06/10/2026; o Plano propõe 17/11/2026 e Marco 3 de 07 a 11/12/2026. Não foi localizada aprovação formal do replanejamento nem aceite dos marcos.

## 1. Finalidade

Este documento detalha os pacotes de trabalho da EAP do SubTracker, com foco em entregas, responsáveis, estimativas de esforço, dependências, riscos e critérios de aceite observáveis.

## 2. Visão Geral da EAP

| Código | Elemento | Nível | Responsável | Origem (UC/requisito) |
| ------ | -------- | ----- | ----------- | --------------------- |
| 1.1.1 | Documentação e acompanhamento do projeto | Pacote | Gerência | Gestão |
| 1.1.2 | Monitoramento, riscos e comunicação | Pacote | Gerência | Gestão e riscos |
| 1.2.1 | Levantamento, priorização e rastreabilidade | Pacote | Ronald, Rodrigo, Thiago | UC01–UC18 |
| 1.2.2 | Prototipagem e matrizes de requisitos | Pacote | Ronald, Rodrigo, Thiago | Prototipagem e requisitos |
| 1.3.1 | Estrutura de front-end e rotas | Pacote | Ronald | UC01–UC18 |
| 1.3.2 | Assinaturas e dashboard | Pacote | Ronald | UC01–UC04, UC17 |
| 1.3.3 | Serviços e cancelamento | Pacote | Thiago | UC05–UC08, UC18 |
| 1.3.4 | Tetos e consumo orçamentário | Pacote | Equipe de desenvolvimento | UC09–UC12 |
| 1.3.5 | Extratos, histórico e conciliação | Pacote | Rodrigo | UC13–UC16 |
| 1.3.6 | Relatório e tutorial | Pacote | Ronald e Thiago | UC17–UC18 |
| 1.4.1 | Estrutura da API e modelagem do banco | Pacote | Rodrigo | Requisito de alto nível |
| 1.4.2 | API de Assinaturas | Pacote | Ronald | UC01–UC04 |
| 1.4.3 | API de Serviços | Pacote | Thiago | UC05–UC08 |
| 1.4.4 | API de Tetos | Pacote | Equipe de desenvolvimento | UC09–UC12 |
| 1.4.5 | Importação de extratos e conciliação | Pacote | Rodrigo | UC13–UC16 |
| 1.4.6 | Relatório, projeção e acesso | Pacote | Ronald e Thiago | UC17–UC18 |
| 1.5.1 | Integração front-end/back-end | Pacote | Ronald, Rodrigo, Thiago | Integridade do sistema |
| 1.5.2 | Testes de validação funcional | Pacote | Ronald, Rodrigo, Thiago | UC01–UC18 |
| 1.5.3 | Ajustes e validação final | Pacote | Ronald, Rodrigo, Thiago | Critérios de sucesso |
| 1.6.1 | Documentação final e entrega | Pacote | Gerência + equipe | Encerramento do projeto |

## 2.1 Convenção de responsabilidade

As atribuições individuais de prestação de contas são propostas da versão atual e dependem de ratificação formal. Para manter a coerência entre os documentos:

- Ronald: assinaturas e painel;
- Rodrigo: extratos e conciliação;
- Thiago: serviços e tetos;
- Gerência: pacotes 1.1.1, 1.1.2 e 1.6.1;
- Matheus não integra a equipe de desenvolvimento.

Davi, João, Michael e Vinicius aparecem no Plano como divisão nominal proposta dentro da gerência. Enquanto não houver ratificação, o responsável documental continua sendo o bloco "Gerência", conforme esta tabela.

## 3. Dicionário dos Elementos

### 3.1 Código 1.1.1 - Documentação e acompanhamento do projeto

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Planejar, acompanhar e documentar o progresso do projeto, incluindo entregáveis de gestão, cronograma e comunicação interna. |
| Entregas | Business Case atualizado, Termo de Abertura, Plano do Projeto, EAP e Dicionário da EAP, registros de acompanhamento. |
| Responsável | Gerência (Davi, João, Michael, Vinicius). |
| Início e término previstos | 03/10/2026 a 05/10/2026 |
| Marco relacionado | Marco 1 |
| Critérios de aceitação | Documentos revisados e consistentes com o escopo da versão 1; aprovação do patrocinador/gerência. |
| Dependências | Nenhuma |
| Recursos necessários | Repositório GitHub, documentos de contexto, comunicação por reunião e arquivo de controle. |
| Custo estimado | 20 horas de esforço |
| Premissas e restrições | O projeto é acadêmico; a capacidade de gestão foi informada como 4 h/semana por gerente. O escopo foi consolidado conforme a Fonte de Verde. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; dificuldades de comunicação; baixa participação dos integrantes. |

### 3.2 Código 1.1.2 - Monitoramento, riscos e comunicação

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Registrar riscos, indicadores de progresso e comunicação interna para manter o projeto dentro do cronograma e do escopo previsto. |
| Entregas | Registro de riscos, plano de comunicação, indicadores de acompanhamento e ações de replanejamento. |
| Responsável | Gerência. |
| Início e término previstos | 05/10/2026 a 11/12/2026 |
| Marco relacionado | Marcos 1, 2 e 3 |
| Critérios de aceitação | Riscos atualizados, acompanhamento do cronograma e comunicação registrada. |
| Dependências | 1.1.1 |
| Recursos necessários | Repositório GitHub, reuniões, registros de acompanhamento e documentos de gestão. |
| Custo estimado | 12 horas de esforço |
| Premissas e restrições | A gestão funciona com 4 h/semana por gerente e sem orçamento financeiro formal. |
| Riscos associados | Atraso no desenvolvimento; ausência de integrantes; mudanças nos requisitos; dificuldades de comunicação. |

### 3.3 Código 1.2.1 - Levantamento, priorização e rastreabilidade

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Consolidar os requisitos da versão 1, confirmar as prioridades e manter a rastreabilidade entre requisitos, UC e entregas de produto. |
| Entregas | Matriz de priorização, matriz UC x requisito, lista de requisitos e rastreabilidade do escopo. |
| Responsável | Ronald, Rodrigo e Thiago. |
| Início e término previstos | 03/10/2026 a 05/10/2026 |
| Marco relacionado | Marco 1 |
| Critérios de aceitação | Todos os UC01–UC18 estão mapeados e a priorização foi confirmada pela equipe. |
| Dependências | 1.1.1 |
| Recursos necessários | Fonte de Verde, Termo de Abertura, prototipagem e documentação do repositório. |
| Custo estimado | 10 horas de esforço |
| Premissas e restrições | O escopo principal foi definido pela Fonte de Verde e pelo Termo; não há promessa de implementação de módulos fora do escopo. |
| Riscos associados | Mudanças nos requisitos; baixa participação dos integrantes; dificuldades de comunicação. |

### 3.4 Código 1.2.2 - Prototipagem e matrizes de requisitos

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Validar o fluxo do sistema por meio do protótipo e das matrizes de CRUD, perfil x funcionalidade e priorização das telas. |
| Entregas | Protótipo das 7 telas, matrizes CRUD e perfil x funcionalidade, priorização do escopo. |
| Responsável | Ronald, Rodrigo e Thiago. |
| Início e término previstos | 03/10/2026 a 10/10/2026 |
| Marco relacionado | Marco 1 |
| Critérios de aceitação | Prototipagem concluída e consistente com o fluxo de usuário e com os casos de uso da versão 1. |
| Dependências | 1.2.1 |
| Recursos necessários | Repositório, prototipagem e material de requisitos. |
| Custo estimado | 14 horas de esforço |
| Premissas e restrições | O protótipo foi tratado como concluído no repositório e como base para a implementação da versão 1. |
| Riscos associados | Mudanças nos requisitos; dificuldades de comunicação; atraso no desenvolvimento. |

### 3.5 Código 1.3.1 - Estrutura de front-end e rotas

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Definir a estrutura de interface do front-end, incluindo layout, organização dos módulos e rotas da aplicação web responsiva. |
| Entregas | Estrutura inicial do projeto React/Vite/TypeScript, rotas e layout base. |
| Responsável | Ronald. |
| Início e término previstos | 06/10/2026 a 12/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | Rotas e estrutura organizadas e navegáveis, com layout base estável para os módulos do sistema. |
| Dependências | 1.2.2 |
| Recursos necessários | React 19 + Vite + TypeScript, Tailwind CSS, react-router-dom. |
| Custo estimado | 16 horas de esforço |
| Premissas e restrições | O estado real do repositório já possui front-end React + Vite + TypeScript, sem backend real nem hospedagem. |
| Riscos associados | Atraso no desenvolvimento; dificuldades de comunicação; mudanças nos requisitos. |

### 3.6 Código 1.3.2 - Assinaturas e dashboard

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Implementar a gestão de assinaturas, incluindo cadastro, edição, ativação/pausa, exclusão e as telas de painel e dashboard relacionadas. |
| Entregas | Tela de painel, formulário de assinatura, listagem, edição e detalhamento de assinatura. |
| Responsável | Ronald. |
| Início e término previstos | 06/10/2026 a 31/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC01–UC04 operacionais no front-end e consistentes com os dados de teste e a lógica da aplicação. |
| Dependências | 1.3.1 |
| Recursos necessários | React, Tailwind, react-hook-form, Zod, TanStack Query, API Express/TypeScript e pacote `@subtracker/shared`. |
| Custo estimado | 20 horas de esforço |
| Premissas e restrições | O histórico de cobranças é parte da assinatura; não há tabela de cobrança separada no escopo da versão 1. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; dificuldade de comunicação. |

### 3.7 Código 1.3.3 - Serviços e cancelamento

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Desenvolver o módulo de serviços, incluindo cadastro e manutenção do catálogo e orientações/link de cancelamento. |
| Entregas | Cadastro e consulta de serviços, visualização de links de cancelamento e orientações. |
| Responsável | Thiago. |
| Início e término previstos | 12/10/2026 a 31/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC05–UC08 disponíveis na interface e com fluxo de cancelamento informado ao usuário. |
| Dependências | 1.3.1 |
| Recursos necessários | React, rotas, formulário, contexto/estado e dados de serviço. |
| Custo estimado | 12 horas de esforço |
| Premissas e restrições | O cancelamento é orientativo e não automático; o sistema não integra com provedores externos. |
| Riscos associados | Mudanças nos requisitos; atraso no desenvolvimento; dificuldades de comunicação. |

### 3.8 Código 1.3.4 - Tetos e consumo orçamentário

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Implementar a gestão de tetos orçamentários, permitindo cadastro, consulta e acompanhamento do consumo por categoria. |
| Entregas | Formulário de tetos, visão de consumo e indicadores de orçamento por categoria. |
| Responsável | Equipe de desenvolvimento. |
| Início e término previstos | 12/10/2026 a 31/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC09–UC12 operacionais, com indicadores de consumo e atualização de valores orçamentários. |
| Dependências | 1.3.1 |
| Recursos necessários | React, Tailwind, estado local e dados de categoria. |
| Custo estimado | 12 horas de esforço |
| Premissas e restrições | Categoria é domínio-base com seed populado, sem manutenção independente. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; baixa participação dos integrantes. |

### 3.9 Código 1.3.5 - Extratos, histórico e conciliação

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | A interface permite selecionar e processar arquivos CSV e identificar lançamentos reconhecidos; não há suporte a OFX. |
| Entregas | Importação CSV no frontend e conciliação escolhida pelo usuário. Histórico persistente de arquivos e descarte persistente de lançamentos não foram localizados. |
| Responsável | Rodrigo. |
| Início e término previstos | 06/10/2026 a 17/11/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC13–UC16 funcionais e com histórico preservado; importação aceita CSV e rejeita layouts incompatíveis. |
| Dependências | 1.3.1 |
| Recursos necessários | React, controles de upload, parser CSV no frontend e chamadas à API de assinaturas para criar/atualizar registros. |
| Custo estimado | 16 horas de esforço |
| Premissas e restrições | O repositório possui importação CSV no frontend; OFX, histórico de importações e descarte persistente não foram localizados. A inspeção não comprova teste funcional nem aceite. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; falha na importação de extratos. |

### 3.10 Código 1.3.6 - Relatório e tutorial

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Exibir o relatório financeiro e disponibilizar o tutorial de uso e instruções de cancelamento para o usuário. |
| Entregas | Tela de relatório, projeção de impacto e tutorial com link direto para cancelamento. |
| Responsável | Ronald e Thiago. |
| Início e término previstos | 10/11/2026 a 17/11/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC17 e UC18 acessíveis na aplicação e com informações que apoiam a tomada de decisão do usuário. |
| Dependências | 1.3.2, 1.3.3, 1.3.4, 1.3.5 |
| Recursos necessários | React, gráficos e navegação por telas. |
| Custo estimado | 8 horas de esforço |
| Premissas e restrições | O relatório é de projeção e impacto financeiro; não há operação financeira real. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; dificuldades de comunicação. |

### 3.11 Código 1.4.1 - Estrutura da API e modelagem do banco

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Definir a estrutura da API e a modelagem do banco com as cinco entidades do domínio: Assinatura, Serviço, Categoria, Extrato Importado e Teto Orçamentário. |
| Entregas | API Express/TypeScript, schema Prisma e migrations para PostgreSQL; os modelos atuais incluem usuário, assinaturas, orçamentos, sessões de atualização e tokens de redefinição de senha. |
| Responsável | Rodrigo. |
| Início e término previstos | 06/10/2026 a 12/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | Estrutura de dados e API alinhadas com os casos de uso da primeira versão e com o modelo do repositório atual. |
| Dependências | 1.2.1 |
| Recursos necessários | Express, TypeScript, Prisma, PostgreSQL em Docker, variáveis de ambiente e documentação do domínio. |
| Custo estimado | 10 horas de esforço (estimativa anterior não ratificada; ver nota inicial) |
| Premissas e restrições | O backend e o banco local existem no repositório; não há evidência de hospedagem de produção. |
| Riscos associados | Atraso no desenvolvimento; dificuldades de comunicação; mudanças nos requisitos. |

### 3.12 Código 1.4.2 - API de Assinaturas

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Implementar endpoints e regras de negócio para cadastro, consulta, atualização e remoção de assinaturas, além de controles de status. |
| Entregas | API de assinaturas, regras de edição e eventos de status. |
| Responsável | Ronald. |
| Início e término previstos | 12/10/2026 a 31/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | Endpoints de assinaturas implementados com persistência Prisma/PostgreSQL e autenticação; atendimento e aceite dos UC01–UC04 dependem de validação funcional. |
| Dependências | 1.4.1 |
| Recursos necessários | Express, Prisma/PostgreSQL, rotas protegidas de assinaturas e validação compartilhada com Zod. |
| Custo estimado | 8 horas de esforço |
| Premissas e restrições | O sistema não realiza cobrança real; todas as operações são de registro e acompanhamento. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; baixa participação do time. |

### 3.13 Código 1.4.3 - API de Serviços

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Implementar a manutenção do catálogo de serviços e as operações de orientação e cancelamento junto ao provedor. |
| Entregas | CRUD de serviços e API de catálogo planejados; o repositório consultado mantém catálogo estático no frontend e não possui rotas de serviços. |
| Responsável | Thiago. |
| Início e término previstos | 12/10/2026 a 31/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC05–UC08 permanecem critérios planejados; não há evidência de implementação da API/CRUD de serviços. A consulta estática e o link de cancelamento não demonstram o atendimento de UC05, UC07 ou UC08. |
| Dependências | 1.4.1 |
| Recursos necessários | Persistência/API de serviços e interface de administração, ainda não localizadas no repositório. |
| Custo estimado | 8 horas de esforço |
| Premissas e restrições | O cancelamento é sempre conduzido pelo usuário; não há integração automática com provedores externos. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; baixa participação dos integrantes. |

### 3.14 Código 1.4.4 - API de Tetos

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Implementar o gerenciamento de tetos orçamentários, incluindo cadastro, consulta, atualização e consumo por categoria. |
| Entregas | Endpoints e dados para cadastro/consulta/uso de tetos orçamentários. |
| Responsável | Equipe de desenvolvimento. |
| Início e término previstos | 12/10/2026 a 31/10/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | A API permite consultar e atualizar orçamentos; UC09–UC11 têm implementação identificável. UC12 (exclusão) permanece incompleto; definir teto igual a zero não é exclusão literal. |
| Dependências | 1.4.1 |
| Recursos necessários | Express, Prisma/PostgreSQL, rotas autenticadas de orçamento e regras de cálculo por categoria. |
| Custo estimado | 6 horas de esforço |
| Premissas e restrições | Categoria é base do domínio e não há módulo de manutenção independente. |
| Riscos associados | Mudanças nos requisitos; atraso no desenvolvimento; dificuldades de comunicação. |

### 3.15 Código 1.4.5 - Importação de extratos e conciliação

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | API de importação, histórico e descarte estavam previstos; no repositório consultado, a leitura CSV ocorre no frontend e os resultados são aplicados às assinaturas. |
| Entregas | Não foram localizados endpoints para upload/processamento, histórico de importação ou descarte persistente. A interface realiza a seleção e conciliação CSV. |
| Responsável | Rodrigo. |
| Início e término previstos | 06/10/2026 a 17/11/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC13–UC14 têm implementação identificável na interface; UC15–UC16 permanecem incompletos. Aceite e limiares do Plano dependem de testes documentados. |
| Dependências | 1.4.1 |
| Recursos necessários | Parser CSV no frontend e API de assinaturas; uma API de importações não foi localizada. |
| Custo estimado | 12 horas de esforço |
| Premissas e restrições | OFX ainda não foi implementado. O sistema não conecta diretamente a bancos ou cartões. |
| Riscos associados | Atraso no desenvolvimento; falha na importação; mudanças nos requisitos. |

### 3.16 Código 1.4.6 - Relatório, projeção e acesso

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Gerar relatórios de impacto financeiro e disponibilizar a projeção do gasto recorrente e acesso ao tutorial de cancelamento. |
| Entregas | Métricas de projeção, relatórios e controle de acesso. |
| Responsável | Ronald e Thiago. |
| Início e término previstos | 10/11/2026 a 17/11/2026 |
| Marco relacionado | Marco 2 |
| Critérios de aceitação | UC17 e UC18 atendidos e acessíveis a partir da interface, com projeção e links de cancelamento. |
| Dependências | 1.4.2, 1.4.3, 1.4.4, 1.4.5 |
| Recursos necessários | Dados obtidos pela API de assinaturas/orçamentos e visualização do relatório no frontend. Tutorial dentro da aplicação não foi localizado. |
| Custo estimado | 6 horas de esforço |
| Premissas e restrições | O cálculo é baseado em dados cadastrados pelo usuário e não em movimentação financeira real. |
| Riscos associados | Mudanças nos requisitos; atraso no desenvolvimento; dificuldades de comunicação. |

### 3.17 Código 1.5.1 - Integração front-end/back-end

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Integrar o frontend à API Express e ao PostgreSQL, usando autenticação e os endpoints disponíveis para assinaturas, perfil e orçamentos. |
| Entregas | Integração implementada nos módulos disponíveis; integração de CRUD de serviços e API de importações não foi localizada. |
| Responsável | Ronald, Rodrigo e Thiago. |
| Início e término previstos | 18/11/2026 a 24/11/2026 |
| Marco relacionado | Marco 3 |
| Critérios de aceitação | Operações CRUD e importação respondendo corretamente em end-to-end. |
| Dependências | 1.3.2, 1.3.3, 1.3.4, 1.3.5, 1.4.2, 1.4.3, 1.4.4, 1.4.5 |
| Recursos necessários | Frontend, API Express/TypeScript, Prisma/PostgreSQL em Docker, dados sintéticos e GitHub. |
| Custo estimado | 10 horas de esforço |
| Premissas e restrições | A API e o banco existem no repositório; execução integrada, hospedagem e aceite precisam de evidências próprias. |
| Riscos associados | Atraso no desenvolvimento; dificuldades de comunicação; mudanças nos requisitos. |

### 3.18 Código 1.5.2 - Testes de validação funcional

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Validar o comportamento funcional do sistema contra os requisitos da versão 1, incluindo fluxos principais e cenários de erro. |
| Entregas | Checklist de testes, evidências e correções de falhas observadas. |
| Responsável | Ronald, Rodrigo e Thiago. |
| Início e término previstos | 25/11/2026 a 03/12/2026 |
| Marco relacionado | Marco 3 |
| Critérios de aceitação | Fluxos principais e críticos concluídos e sem divergência importante com o escopo definido. |
| Dependências | 1.5.1 |
| Recursos necessários | Ambiente de teste local, dados de exemplo, repositório e documentação. |
| Custo estimado | 12 horas de esforço |
| Premissas e restrições | Os testes têm foco em integração e validação funcional, não em produção real. |
| Riscos associados | Atraso no desenvolvimento; baixa participação dos integrantes; dificuldades de comunicação. |

### 3.19 Código 1.5.3 - Ajustes e validação final

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Corrigir falhas identificadas nos testes, finalizar fluxos críticos e ajustar a apresentação e a documentação para entrega final. |
| Entregas | Sistema ajustado, registros de correção e versão pronta para avaliação final. |
| Responsável | Ronald, Rodrigo e Thiago. |
| Início e término previstos | 04/12/2026 a 11/12/2026 |
| Marco relacionado | Marco 3 |
| Critérios de aceitação | Sistema estável para a entrega final e documentação suficientemente alinhada ao projeto entregue. |
| Dependências | 1.5.2 |
| Recursos necessários | Repositório, ambiente local, documentação e ajustes finais. |
| Custo estimado | 8 horas de esforço |
| Premissas e restrições | O cronograma final é 07/12/2026 a 11/12/2026, com validação acadêmica e sem operação financeira real. |
| Riscos associados | Atraso no desenvolvimento; mudanças nos requisitos; baixa participação dos integrantes. |

### 3.20 Código 1.6.1 - Documentação final e entrega

| Campo | Descrição |
| ----- | --------- |
| Descrição do trabalho | Encerrar o projeto com documentação final, revisão de artefatos e entrega para avaliação acadêmica. |
| Entregas | Documentação final do projeto, EAP e Dicionário finalizados e artefatos atualizados no repositório. |
| Responsável | Gerência + equipe. |
| Início e término previstos | 07/12/2026 a 11/12/2026 |
| Marco relacionado | Marco 3 |
| Critérios de aceitação | Entregas finais revisadas, publicadas e consistentes com a documentação e a versão entregue. |
| Dependências | 1.5.3 |
| Recursos necessários | Repositório, documentos finais, Git e feedback dos stakeholders. |
| Custo estimado | 8 horas de esforço |
| Premissas e restrições | O projeto encerra na segunda semana de dezembro de 2026, em linha com o cronograma acadêmico informado. |
| Riscos associados | Atraso no desenvolvimento; ausência de integrantes; dificuldades de comunicação. |

## 4. Observações

- O custo estimado foi tratado em horas de esforço; não há valor/hora oficial, salário ou orçamento real definido para a equipe.
- O Business Case usa R$ 10,00/h como hipótese para análise econômica; isso não comprova valor-hora acordado nem custo realizado.
- O repositório usa PostgreSQL em Docker no ambiente local. Não há evidência de implantação em produção nem de contratação de hospedagem.
- A estimativa agregada adotada para esta revisão é de 138 h de trabalho + 14 h de contingência = 152 h. A distribuição por pacote e pessoa não foi ratificada.
- A tabela detalhada deste Dicionário soma 228 h de pacotes + 23 h de contingência. Esses valores são uma estimativa anterior não ratificada e não devem ser somados como baseline vigente.
- A capacidade de 252 h decorre da premissa antiga (3 desenvolvedores + 4 gerentes, 4 h/semana por pessoa, 9 semanas); não constitui evidência de capacidade disponível, esforço restante ou horas realizadas.

## 5. Premissas Registradas e Lacunas Relevantes

| Item | Confirmação |
| ---- | ----------- |
| Programação | Ronald, Rodrigo e Thiago |
| Matheus | Não integra a programação; o papel foi indicado como fora do time de desenvolvimento |
| Dedicação | 4 h/semana por pessoa, sem considerar provas e feriados, salvo nova informação |
| Marcos | Termo de Abertura: Marco 1 = 05/10/2026 e Marco 2 = 06/10/2026; Plano: Marco 2 = 17/11/2026 e Marco 3 = 07/12/2026 a 11/12/2026. A diferença é uma proposta de replanejamento sem aprovação formal localizada. |
| Escopo | UC01–UC18 mantidos |
| Cobranças | Vinculada à Assinatura; sem tabela própria |
| Infraestrutura | Acadêmica, sem custo real de produção |
| Custo | 152 h e R$ 1.520,00 como referência agregada do Business Case; alocação detalhada e horas realizadas pendentes |
| Reserva | 14 h agregadas (10% de 138 h), separadas dos pacotes; distribuição por risco pendente |

- O repositório consultado em 28/11/2026 contém frontend React + Vite + TypeScript e API Express + Prisma + PostgreSQL, com autenticação. Não há evidência de hospedagem em produção.
- A inspeção estática identifica 12 UCs com implementação no repositório (UC01–UC04, UC06, UC09–UC11, UC13, UC14, UC17 e UC18); UC05, UC07, UC08, UC12, UC15 e UC16 permanecem incompletos. Isso não equivale a teste ou aceite.
- Login, cadastro e recuperação de senha são funcionalidades adicionais ao conjunto de UCs; não foi localizada mudança formal aprovada para incorporá-las.
- A implementação atual diverge da premissa de `json-server` presente nas estimativas detalhadas originais; a formalização dessa mudança e a revisão da alocação de esforço permanecem pendentes.
- As responsabilidades registradas para os pacotes são propostas da versão anterior, salvo confirmação formal posterior da equipe.