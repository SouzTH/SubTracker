# Termo de Abertura do Projeto

# SubTracker

**Versão:** 1.2  
**Data da revisão documental:** 28/11/2026

> Esta revisão acrescenta o estado observado do repositório e esclarece a diferença entre datas originais e propostas de replanejamento. Não altera nem substitui aprovação formal do patrocinador.

## Patrocinador

Diogo Silveira Mendonça

### Autoridade

**Dependem do patrocinador:** as tarefas, mudanças significativas de escopo, alteração das datas dos marcos, uso de recursos financeiros e cancelamento do projeto.

## Gerentes do Projeto

- Davi Luiz Rodrigues da Conceição
- João Henrique Lima Gualberto
- Michael Patrick Ferreira da Silva Borba
- Vinicius da Silva Mendes

### Autoridade dos Gerentes do Projeto

Os gerentes do projeto são designados pelo patrocinador para conduzir o planejamento e o acompanhamento das atividades feitos pela equipe de programadores.

**Podem decidir:** distribuição de tarefas entre os membros da equipe de gerência, replanejamento de atividades dentro dos prazos dos marcos e organização da comunicação.

## Equipe de Desenvolvimento

- Ronald Teixeira de Assis
- Rodrigo Américo Nascimento D'Icarahy
- Thiago Souza da Silva

---

# Sumário

1. Identificação do Projeto
2. Justificativa e Finalidade
3. Objetivos do Projeto
    - 3.1 Objetivo Geral
    - 3.2 Objetivos Mensuráveis
4. Critérios de Sucesso
5. Descrição de Alto Nível e Escopo
    - 5.1 Descrição do Produto
    - 5.2 Funcionalidades no Escopo
    - 5.3 Funcionalidades Fora do Escopo
6. Requisitos e Limites de Alto Nível
    - 6.1 Requisitos de Alto Nível
    - 6.2 Limites de Alto Nível
7. Entregas Principais e Marcos
    - 7.1 Entregas Principais
    - 7.2 Cronograma de Marcos
8. Premissas
9. Restrições Iniciais
10. Riscos Iniciais do Projeto
11. Recursos Financeiros Pré-aprovados
12. Partes Interessadas Principais
13. Requisitos para Aprovação do Projeto
14. Critérios de Encerramento ou Cancelamento
15. Aprovação

---

# 1. Identificação do Projeto

O projeto tem como objetivo o desenvolvimento de uma aplicação web responsiva denominada **SubTracker**, voltada ao gerenciamento e acompanhamento de assinaturas recorrentes.

A equipe do projeto é composta por desenvolvedores web e gerentes de projeto, atuando de forma integrada para garantir a entrega do produto e o alcance dos objetivos estabelecidos.

Os desenvolvedores são responsáveis pela elicitação e documentação de requisitos, implementação das funcionalidades, desenvolvimento do sistema, realização de testes e disponibilização da aplicação em ambiente de produção.

Os gerentes de projeto são responsáveis pelo planejamento, acompanhamento e controle das atividades, assegurando que o projeto seja conduzido de acordo com as práticas de gerenciamento, bem como pelo monitoramento de prazos, recursos, riscos e comunicação entre os membros da equipe.

---

# 2. Justificativa e Finalidade

## 2.1 Justificativa

A crescente quantidade de serviços por assinatura tem distribuído cobranças recorrentes ao longo do mês, dificultando que os usuários mantenham uma visão consolidada de seus compromissos financeiros. Essa falta de centralização pode levar à perda de percepção dos custos totais envolvidos e à manutenção de assinaturas pouco utilizadas ou que já não agregam valor ao usuário. Diante desse cenário, surge a necessidade de uma solução que organize essas informações de forma clara e acessível, auxiliando no controle e acompanhamento dos gastos recorrentes.

## 2.2 Finalidade

O projeto SubTracker tem como finalidade centralizar informações sobre assinaturas e apresentar ao usuário uma visão cronológica, simples e previsível de seus compromissos financeiros recorrentes. Dessa forma, busca proporcionar maior transparência sobre os gastos com serviços contratados, apoiando decisões mais conscientes relacionadas à manutenção, pausa ou cancelamento de assinaturas e contribuindo para um melhor planejamento financeiro pessoal.

---

# 3. Objetivos do Projeto

## 3.1 Objetivo Geral

Desenvolver uma aplicação web responsiva denominada SubTracker, destinada ao gerenciamento de assinaturas recorrentes.

## 3.2 Objetivos Mensuráveis

**Programadores**

- Implementar os casos de uso definidos para a primeira versão do projeto.
- Garantir a integração entre frontend, backend e banco de dados até o Marco 3.
- Concluir os testes de segurança até o Marco 3.
- Desenvolver uma aplicação web responsiva compatível com diferentes tamanhos de tela.
- Disponibilizar o código-fonte e os artefatos do projeto no repositório GitHub da equipe.
- Concluir toda a documentação prevista pelo projeto até o Marco 3.

**Gerência**

- Realizar o acompanhamento periódico do cronograma e registrar a evolução das atividades planejadas.
- Identificar, registrar e monitorar os principais riscos do projeto durante sua execução.
- Garantir que as entregas sejam realizadas dentro dos prazos estabelecidos no planejamento.

---

# 4. Critérios de Sucesso

O projeto será considerado bem-sucedido se:

- As funcionalidades previstas no escopo forem implementadas e estiverem operacionais.
- A aplicação permitir o gerenciamento de assinaturas recorrentes de forma centralizada.
- O sistema apresentar corretamente os cálculos e projeções financeiras previstos.
- A integração entre frontend, backend e banco de dados estiver concluída e funcionando adequadamente.
- A documentação do projeto estiver completa e disponível no repositório.
- Os artefatos de gerenciamento produzidos pela equipe estiverem atualizados e refletirem o andamento do projeto.
- Os riscos identificados durante a execução forem monitorados e tratados adequadamente.

---

# 5. Descrição de Alto Nível e Escopo

## 5.1 Descrição do Produto

O SubTracker é uma aplicação web responsiva destinada ao gerenciamento de assinaturas recorrentes. O sistema permite que os usuários centralizem informações sobre serviços contratados, acompanhem cobranças periódicas, visualizem gastos recorrentes e obtenham projeções financeiras relacionadas às suas assinaturas.

Além do cadastro manual de assinaturas, a plataforma oferece mecanismos de importação de extratos bancários para auxiliar na identificação de despesas recorrentes, gerenciamento de tetos orçamentários por categoria e emissão de relatórios financeiros que apoiem a tomada de decisão sobre a manutenção ou cancelamento de serviços.

## 5.2 Funcionalidades no Escopo

- Gestão de assinaturas e serviços, incluindo catálogo, serviços personalizados e controle de status.
- Importação de extratos bancários e conciliação de lançamentos recorrentes.
- Registro e consulta do histórico de cobranças.
- Cálculo e projeção de gastos recorrentes, mensais, anuais e por categoria, com tetos orçamentários.
- Painel de acompanhamento e relatório de impacto financeiro.
- Links e orientações para cancelamento junto aos provedores.

**Estado observado do repositório em 28/11/2026:** há frontend React e API Express com Prisma/PostgreSQL e autenticação. O frontend processa CSV; não foram localizadas rotas para manutenção de catálogo, histórico de importações ou descarte persistente, nem perfil de Administrador ou publicação em produção. A inspeção estática identifica 12 UCs com implementação no repositório; UC05, UC07, UC08, UC12, UC15 e UC16 permanecem incompletos. Esse registro não equivale a teste ou aceite e não altera o escopo aprovado.

## 5.3 Funcionalidades Fora do Escopo

- Pagamento real de assinaturas.
- Processamento financeiro real.
- Cancelamento automático junto aos provedores.
- Integração direta com bancos para movimentação financeira.
- Integração com cartões de crédito.
- Sincronização automática com serviços de assinatura externos.
- Aplicativos nativos para dispositivos móveis.

---

# 6. Requisitos e Limites de Alto Nível

## 6.1 Requisitos de Alto Nível

- Permitir o cadastro, consulta, atualização e exclusão de assinaturas.
- Permitir a manutenção e consulta de serviços disponibilizados pelo sistema.
- Possibilitar a importação de extratos bancários para identificação de despesas recorrentes.
- Calcular e projetar gastos mensais e anuais relacionados às assinaturas cadastradas.
- Permitir a definição de tetos orçamentários por categoria e o acompanhamento do seu consumo.
- Disponibilizar relatórios de impacto financeiro e distribuição de gastos por categoria.
- Fornecer acesso a orientações e links oficiais para cancelamento das assinaturas.
- Disponibilizar interface web responsiva para diferentes dispositivos.

## 6.2 Limites de Alto Nível

- **Operações financeiras:** o projeto não inclui nenhuma operação financeira real. O sistema apenas registra e analisa informações, sem pagar, cobrar ou processar valores.
- **Ações junto aos provedores:** o sistema não age em nome do usuário. O cancelamento é sempre feito por ele, com apoio de links e orientações.
- **Fontes de dados:** os dados entram apenas por cadastro manual ou importação de extratos. Não há conexão direta com bancos, cartões ou plataformas de assinatura.
- **Plataforma:** a entrega é uma aplicação web responsiva, sem aplicativos nativos.
- **Dados sensíveis:** o sistema não armazena dados de cartões de pagamento.

---

# 7. Entregas Principais e Marcos

## 7.1 Entregas Principais

- Business Case.
- Termo de Abertura.
- Plano do Projeto.
- Estrutura Analítica do Projeto (EAP).
- Dicionário da EAP.
- Sistema SubTracker.
- Manual de utilização e documentação disponibilizados no repositório GitHub.

## 7.2 Cronograma de Marcos

### Marco 1 - Documentos de Gerência (05/10/2026)

Entregáveis:

- Business Case.
- Termo de Abertura.
- Plano do Projeto.
- Estrutura Analítica do Projeto (EAP).
- Dicionário da EAP.

### Marco 2 - Primeira Versão Funcional do Sistema

**Data da baseline original:** 06/10/2026. O Plano do Projeto propõe 17/11/2026 como data replanejada; não foi localizada aprovação formal dessa alteração nem evidência de aceite do marco.

Entregáveis:

- Frontend implementado.
- Funcionalidades principais previstas para a primeira versão.

### Marco 3 - Integração do Sistema e Encerramento do Projeto

**Data no Termo original:** não preenchida. O Plano do Projeto propõe 07/12/2026 a 11/12/2026; a data oficial e a aprovação do replanejamento ainda precisam ser confirmadas pelo patrocinador.

Entregáveis:

- Integração entre frontend, backend e banco de dados.
- Correção dos principais problemas identificados durante os testes.
- Documentação final do projeto.
- Manual de utilização.
- Repositório GitHub atualizado.

---

# 8. Premissas

| Premissa                                                                       | Risco associado                                                                                    |
| ------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------- |
| O usuário fornecerá manualmente os dados de suas assinaturas                   | Dados não informados ou incompletos, gerando cálculos e projeções incorretos                       |
| Os valores das assinaturas estarão disponíveis para cadastro                   | Valores indisponíveis ou imprecisos, comprometendo os cálculos                                     |
| O usuário será responsável por manter seus dados atualizados                   | Dados desatualizados, gerando gastos recorrentes e projeções incorretos                            |
| O catálogo inicial de serviços será previamente cadastrado                     | Catálogo incompleto ou não concluído a tempo, obrigando o usuário a cadastrar serviços manualmente |
| Os cálculos dependerão dos dados informados pelo usuário                       | Resultados incorretos por erro de digitação ou de informação do usuário                            |
| Os extratos bancários importados estarão em formatos que o sistema consiga ler | Falha na importação de extratos por formato não suportado                                          |
| O projeto será desenvolvido como aplicação web                                 | Mudanças nos requisitos, como pedido de outra plataforma ou de aplicativo nativo                   |
| Os integrantes terão acesso aos recursos necessários para desenvolvimento      | Atraso no desenvolvimento                                                                          |
| As entregas seguirão o cronograma definido pelo patrocinador                   | Atraso no desenvolvimento                                                                          |

---

# 9. Restrições Iniciais

- O projeto possui prazo definido para entrega.
- Não haverá integração obrigatória com instituições financeiras.
- Não será realizado processamento financeiro real.
- O projeto deverá utilizar as tecnologias definidas pelo patrocinador.
- Mudanças significativas de escopo deverão ser previamente avaliadas pelo patrocinador.

---

# 10. Riscos Iniciais do Projeto

| Risco                                              | Probabilidade | Impacto | Resposta                                              |
| -------------------------------------------------- | ------------- | ------- | ----------------------------------------------------- |
| Atraso no desenvolvimento                          | Média         | Alta    | Replanejamento das atividades                         |
| Ausência de integrantes da equipe                  | Baixa         | Alta    | Redistribuição das tarefas ou cancelamento do projeto |
| Mudanças nos requisitos                            | Alta          | Média   | Revisões frequentes do escopo                         |
| Dificuldades de comunicação entre os participantes | Média         | Média   | Alertar o patrocinador                                |
| Baixa participação dos integrantes da equipe       | Baixa         | Alta    | Alertar o patrocinador                                |



---

# 11. Recursos Financeiros Pré-aprovados

Nenhum recurso financeiro foi pré-aprovado para este projeto. O desenvolvimento utilizará apenas recursos já disponíveis à equipe: horas dos integrantes, repositório GitHub e ferramentas de uso gratuito.

---

# 12. Partes Interessadas Principais

- Patrocinador
- Gerentes do Projeto
- Equipe de Desenvolvimento
- Usuários interessados em controlar assinaturas e gastos recorrentes.
- Empresas de assinatura e seus stakeholders.

---

# 13. Requisitos para Aprovação do Projeto

- A documentação prevista para aprovação deve estar concluída e disponibilizada no repositório do GitHub, dentro do prazo estabelecido pela disciplina.
- O projeto deve ser avaliado e aprovado pelo patrocinador, com a validação registrada ao final.

---

# 14. Critérios de Encerramento ou Cancelamento

## Encerramento

O projeto será considerado encerrado quando:

- Todas as entregas forem concluídas e disponibilizadas no repositório GitHub.
- O produto final for aprovado pelo patrocinador.

## Cancelamento

O projeto poderá ser cancelado caso:

- Haja omissão grande de membros da equipe.
- Não seja mais possível entregar o sistema no prazo definido, mesmo após replanejamento.

---

# 15. Aprovação

| Papel        | Nome                    | Assinatura | Data |
| ------------ | ----------------------- | ---------- | ---- |
| Patrocinador | Diogo Silveira Mendonça |            |      |


