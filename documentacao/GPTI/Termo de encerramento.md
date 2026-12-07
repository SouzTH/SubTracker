# Termo de Encerramento

## SubTracker

| Campo | Informação |
|---|---|
| Projeto | SubTracker - Gestão Inteligente de Assinaturas, Detecção por Extrato e Otimização de Recorrências |
| Disciplina | Gerência de Projetos de TI (GPTI) |
| Revisão | 29/11/2026 |
| Linha de base documental | Plano do Projeto v3.1, EAP revisada em 28/11/2026 e Dicionário da EAP v2.1 |
| Repositório | SouzTH/SubTracker |
| Versões analisadas | Status Reports 1, 2 e 3; plano, EAP e repositório em 29/11/2026 |
| Revisão do repositório | commit `30ec3da` (`Alinhamento dos documentos de GPTI`) |

## 1. Objetivo deste termo

Este documento registra o encerramento da etapa de trabalho da equipe de desenvolvimento web, consolida os resultados previstos pela documentação GPTI e informa o esforço observado no histórico de commits.

A avaliação é documental e técnica. O **Status Report 1**, com corte em 06/10/2026, é um registro histórico da entrega de front-end simulada e não representa o estado atual do repositório. Nenhum aceite formal foi localizado; este termo não substitui decisão do patrocinador.

As equipes de gerência e de desenvolvimento aprovaram este termo de encerramento em conjunto, conforme a seção de aprovações. Essa aprovação interna não substitui a decisão final do patrocinador, que permanece pendente.

## 2. Critérios de avaliação

A avaliação foi feita contra os seguintes documentos:

- declaração de escopo, requisitos RQ01-RQ08 e critérios gerais do Plano do Projeto;
- pacotes 1.3.1 a 1.3.6 da EAP e do Dicionário da EAP;
- casos de uso UC01-UC18;
- situação levantada pelo Status Report 1;
- estado do repositório observado em 28/11/2026.

Os critérios de pacote são os registrados no Dicionário da EAP:

| Pacote | Critério resumido |
|---|---|
| 1.3.1 | Estrutura de front-end, rotas e layout navegável |
| 1.3.2 | UC01-UC04 operacionais no front-end |
| 1.3.3 | UC05-UC08 disponíveis e cancelamento informado |
| 1.3.4 | UC09-UC12 operacionais e consumo orçamentário atualizado |
| 1.3.5 | UC13-UC16 funcionais, CSV válido e layouts incompatíveis rejeitados |
| 1.3.6 | UC17 e UC18 acessíveis, relatório útil e tutorial disponível |

## 3. Resultado do encerramento por pacote

| Pacote | Resultado da avaliação | Evidência consolidada | Situação |
|---|---|---|---|
| 1.3.1 Estrutura de front-end e rotas | Parcialmente atendido | O repositório possui React 19, Vite, TypeScript, rotas e layouts responsivos. O Status Report 1 registrou aprovação deste pacote no corte original. | Encerrado tecnicamente, sujeito a reteste |
| 1.3.2 Assinaturas e dashboard | Parcialmente atendido | Há telas e lógica de cadastro, edição, pausa, exclusão, painel e integração com API. O Status Report 1 havia falhado o pacote por divergência da cobrança vencida. | Pendente a verificação funcional final |
| 1.3.3 Serviços e cancelamento | Não atendido integralmente | A interface ainda não demonstra cadastro, edição e exclusão do catálogo, nem perfil Administrador. O link de cancelamento existe em partes da tela de detalhes. | Lacuna aberta |
| 1.3.4 Tetos e consumo orçamentário | Não atendido integralmente | Há consumos e orçamentos no modelo atual, mas não foi localizada exclusão de teto (UC12). | Lacuna aberta |
| 1.3.5 Extratos, histórico e conciliação | Não atendido integralmente | Existe importação de CSV e integração de assinaturas. Não foram localizadas API própria, histórico persistente de arquivos ou descarte persistente que comprovem UC15 e UC16. | Lacuna aberta |
| 1.3.6 Relatório e tutorial | Não atendido integralmente | Existe tela de relatório e cálculos de distribuição/projeção; não foi localizado tutorial de uso dentro da aplicação. | Lacuna aberta |

## 4. Avaliação dos requisitos

| Requisito | Resultado |
|---|---|
| RQ01 | Parcial. Total, próximas cobranças e consumo foram identificados em parte do repositório; o estado final requer reteste. |
| RQ02 | Parcial. CSV e conciliação existem no front-end, mas histórico e descarte persistente não foram comprovados. |
| RQ03 | Parcial. Cadastro, edição, pausa e exclusão estão implementados em parte; o aceite exige teste ponta a ponta. |
| RQ04 | Parcial. Tetos e consumo existem, mas UC12 não foi atendida. |
| RQ05 | Não atendido integralmente. Falta manutenção do catálogo e perfil Administrador; o link de cancelamento existe. |
| RQ06 | Parcial. Relatório existe; falta tutorial e verificação independente dos cálculos no estado final. |
| RQ07 | Parcial. Interface responsiva existe, mas perfis distintos não foram encontrados. |
| RQ08 | Parcial. CSV é o formato identificado; não há evidência de pagamento real ou integração bancária direta. |

## 5. Registro de trabalhos da equipe web

### 5.1 Responsabilidades de produto e gerência

A execução do projeto está organizada conforme a RAM do Plano do Projeto:

- Ronald: Assinaturas e painel (1.3.2 e 1.4.2);
- Rodrigo: Extratos e conciliação (1.3.5 e 1.4.5);
- Thiago: Serviços e Tetos (1.3.3, 1.3.4, 1.4.3 e 1.4.4);
- Gerência: documentação, monitoramento, comunicação e encerramento (1.1.1, 1.1.2 e 1.6.1);
- Matheus Jasbick não integra a equipe de desenvolvimento.

A divisão nominal da gerência é registrada como proposta do Plano: Davi em 1.1.1 e relatórios ao patrocinador; João em 1.1.2 e comunicação; Michael em 1.6.1; Vinicius no controle de mudanças e acompanhamento de esforço. Os pacotes permanecem sob responsabilidade do bloco "Gerência" até que a divisão nominal seja ratificada formalmente.

### 5.2 Estrutura e identidade visual

Foram criadas a estrutura React/Vite/TypeScript, navegação, layout responsivo, tela de login/cadastro, componentes compartilhados e ajustes de acessibilidade. Os commits relevantes incluem `8a484b3`, `fa23c10`, `ebe930b`, `266b895`, `4e366fa`, `11dbc92` e `ce908c6`.

### 5.3 Assinaturas e dashboard

Foram implementadas telas e fluxos de cadastro, edição, listagem, detalhamento, pausa/reativação e exclusão, além da integração da interface com os dados. Os commits relevantes incluem `1bce692`, `dfb9420`, `19774b4`, `dd1f287`, `d14f72f`, `266b895`, `53b4d62`, `3901965`, `4f3212e`, `ce908c6`, `11dbc92` e `4e366fa`.

### 5.4 Serviços e cancelamento

Existe interface de detalhes com referência a serviços e link de cancelamento, mas não houve implementação comprovada de CRUD de catálogo nem perfil Administrador. Não foram localizados commits front-end que possam ser atribuídos exclusivamente a UC05, UC07 ou UC08.

### 5.5 Tetos e consumo

O repositório atual contém orçamento/teto no modelo e indicador de consumo no painel em parte da implementação. Não foi localizada evidência de commit que implemente exclusão de teto ou UC12 integral.

### 5.6 Extratos e conciliação

Foi implementada a importação de extratos no front-end, análise de lançamentos e integração das telas com a API. Os commits mais diretamente relacionados são `1bce692`, `3901965`, `53b4d62` e `4f3212e`.

### 5.7 Relatório

Foi criada a tela de relatório financeiro. Não foi localizado commit específico de tutorial de uso ou instruções completas de cancelamento dentro da aplicação.

## 6. Tempo por funcionalidade

### 6.1 Método utilizado

Os commits não registram horas trabalhadas nem duração entre início e término. Portanto, este documento não atribui uma hora por commit como apontamento real. As horas abaixo vêm dos relatos documentados nos Status Reports 2 e 3 e das linhas-base dos documentos GPTI.

### 6.2 Baselines documentais

| Referência | Trabalho | Contingência | Total |
|---|---:|---:|---:|
| Linha de base histórica anterior (Dicionário/Plano) | 228 h | 23 h | 251 h |
| Linha de base agregada adotada pela revisão atual | 138 h | 14 h | 152 h |
| Status Report 2, custo realizado parcial | — | — | 14 h confirmadas em relatos |
| Status Report 3, custo realizado parcial | — | — | 35,5 h confirmadas em relatos de 3 desenvolvedores |

A baseline agregada atual é de **138 h de trabalho + 14 h de contingência = 152 h**. A decomposição anterior de 228 h + 23 h permanece apenas como referência histórica não ratificada.

### 6.3 Horas relatadas por pessoa

| Pessoa | Relato consolidado no SR2/SR3 | Situação |
|---|---:|---|
| Ronald | 11,5 h | 6 h (19 a 23/10) + aproximadamente 5,5 h (10 a 13/11) |
| Rodrigo | 10 h | Relato aproximado em quatro semanas, sem divisão por semana |
| Thiago | 14 h | 8 h até 02/11 + 6 h na semana de 03 a 09/11 |
| Davi | NI | Nenhuma hora apontada |
| João | NI | Nenhuma hora apontada |
| Michael | NI | Nenhuma hora apontada |
| Vinicius | NI | Nenhuma hora apontada |
| **Total parcial** | **35,5 h** | Apenas 3 das 7 pessoas |

O valor de 35,5 h é o **custo realizado parcial registrado nos reports**. Não representa o total de horas efetivamente trabalhadas no projeto.

### 6.4 Horas por atividade e funcionalidade

| Área / pacote | Horas documentadas | Observação |
|---|---:|---|
| 1.4.1 Estrutura da API e banco | Aproximadamente 25,5 h | Ronald e Thiago; alocação não foi ratificada pelo responsável nominal Rodrigo |
| 1.5.1 Integração front-end/API | Aproximadamente 10 h atribuídas a Rodrigo | Validação e atribuição final pendentes |
| 1.1.1 Documentação e acompanhamento | 16 h registradas na tabela de VA do SR3 | Fonte e responsável não demonstrados; não entra no CR parcial de 35,5 h sem confirmação |
| 1.1.2 Monitoramento e comunicação | 20 h registradas na tabela de VA do SR3 | Fonte e responsável não demonstrados; não entra no CR parcial de 35,5 h sem confirmação |
| 1.3.x Front-end | Sem apontamento completo por integrante | Apenas o histórico de commits pode sustentar a execução |
| Demais pacotes | NI | Sem relato suficiente por pacote |

Os relatos de Ronald e Thiago foram reconstituídos após as semanas trabalhadas e podem conter dupla contagem ou alocação incorreta entre pacotes. Por isso, a distribuição acima é indicativa e depende de confirmação da equipe.

### 6.5 Evidência de commits por funcionalidade

Os commits comprovam a existência de trabalho, mas não o tempo efetivamente gasto:

| Funcionalidade | Evidência de commit |
|---|---|
| Estrutura e navegação web | `8a484b3`, `fa23c10`, `ebe930b`, `266b895`, `11dbc92`, `4e366fa` |
| Assinaturas e dashboard | `dfb9420`, `19774b4`, `dd1f287`, `53b4d62`, `3901965`, `4f3212e`, `ce908c6` |
| Extratos no front-end | `1bce692`, `3901965`, `53b4d62` |
| API e autenticação | `ede571b`, `c2ce5af`, `b957d0a`, `121b6ed`, `8bebc15`, `bf8689f`, `7db0225` |
| Integração front-end/API | `4f3212e`, `ce908c6`, `11dbc92` |


## 7. Entregas não concluídas

Os seguintes itens permanecem fora de um encerramento integral:

- UC05, UC07 e UC08: cadastro, edição e exclusão do catálogo de serviços;
- UC12: exclusão efetiva de teto;
- UC15: histórico persistente de arquivos importados;
- UC16: registro persistente de descarte de lançamento;
- UC18: tutorial completo e orientações mais detalhadas de cancelamento dentro da aplicação;
- perfil administrativo distinto do usuário comum;
- rejeição clara de CSV incompatível, PDF e arquivo vazio;
- reteste independente da versão corrigida e evidência formal de aceite.

## 8. Situação geral do projeto

O estado atual, em 29/11/2026, contém frontend React/Vite/TypeScript, API Express/TypeScript, Prisma e PostgreSQL. Isso representa avanço em relação ao front-end histórico testado no SR1 e às premissas antigas de `json-server`.

## 9. Lições aprendidas

Durante o projeto, aprendemos a trabalhar em equipe e a nos apoiar nos períodos de indisponibilidade. Quando um integrante não podia realizar as tarefas previstas em determinado dia, outra pessoa do grupo assumia aquelas atividades para manter o trabalho em andamento. Essa experiência mostrou a importância de compartilhar o contexto das tarefas e combinar a cobertura entre os integrantes, para que o andamento não dependa de uma única pessoa.

Também aprendemos que é importante documentar os fatos e as atividades enquanto o trabalho acontece. Quando faltava documentação, precisávamos voltar a conversas e registros para recuperar informações que haviam se perdido no caminho. Isso dificultava o acompanhamento e a consolidação do que foi realizado. Em trabalhos futuros, devemos registrar decisões, atividades, responsáveis e horas no momento em que ocorrerem, mantendo esses registros acessíveis ao grupo.

Além de documentar os fatos, aprendemos a nos comunicar melhor com pessoas que não faziam parte do nosso ciclo social. Por meio de conversas presenciais informais, reuniões e diálogos no Teams, trocávamos informações com o grupo da PSW e fortalecíamos o alinhamento entre as equipes. Essa experiência mostrou que adaptar a comunicação aos diferentes interlocutores e manter o diálogo aberto facilita a colaboração e a troca de informações ao longo do projeto.

Por fim, aprendemos a importância da proatividade. A equipe avançava melhor quando algum integrante tomava a iniciativa de incentivar os demais, identificar o que precisava ser feito e agir para dar continuidade às tarefas. Em projetos futuros, queremos manter essa iniciativa compartilhada, comunicando bloqueios e próximos passos e estimulando a participação de todo o grupo.


## 10. Conclusão

A equipe web entregou estrutura navegável, telas de assinatura, painel, relatório, tetos em parte da implementação, importação de CSV e integração com API. Contudo, os pacotes 1.3.3, 1.3.4, 1.3.5 e 1.3.6 não possuem evidência suficiente para aceite integral segundo os critérios do Dicionário da EAP.

Os Status Reports 1, 2 e 3 mostram progresso parcial, mas também falta de retestes, decisões formais, apontamento completo e controle das mudanças. Portanto, o encerramento desta versão é:

- **aprovado pela equipe de gerência**;
- **aprovado pela equipe de desenvolvimento**;
- **pendente da decisão final e assinatura do patrocinador**;
- **com correções, retestes e ratificação formal das horas mantidos como pendências de acompanhamento**.

## 11. Aprovações

| Parte | Nome | Decisão | Data |
|---|---|---|---|
| Gerência do projeto | Davi Luiz Rodrigues da Conceição, João Henrique Lima Gualberto, Michael Patrick Ferreira da Silva Borba e Vinicius da Silva Mendes | Aprovado, conforme registro deste termo | 29/11/2026 |
| Equipe de desenvolvimento web | Ronald Teixeira de Assis, Rodrigo Américo Nascimento D'Icarahy e Thiago Souza da Silva | Aprovado, conforme registro deste termo | 29/11/2026 |

### Decisão do patrocinador

| Parte | Nome | Decisão | Data | Assinatura (manual ou eletrônica) |
|---|---|---|---|---|
| Patrocinador | Diogo Silveira Mendonça | **Pendente** — [ ] Aprovar [ ] Rejeitar |  |  |

**Condição de encerramento formal:** a decisão e a assinatura do patrocinador não foram fornecidas neste registro. A linha pendente não representa aprovação; este documento registra o estado da avaliação e não deve ser interpretado como autorização final de encerramento até que o patrocinador selecione Aprovar ou Rejeitar e preencha a data e a assinatura.
