# Termo de Encerramento

## SubTracker

| Campo | Informação |
|---|---|
| Projeto | SubTracker - Gestão Inteligente de Assinaturas, Detecção por Extrato e Otimização de Recorrências |
| Disciplina | Gerência de Projetos de TI (GPTI) |
| Revisão | 29/11/2026 |
| Linha de base documental | Plano do Projeto v3.1, EAP revisada em 28/11/2026 e Dicionário da EAP v2.1 |
| Repositório | SouzTH/SubTracker |
| Versões analisadas | Status Reports 1, 2 e 3; Status Report Final (corte em 29/11/2026, como atualização complementar); plano, EAP e repositório em 29/11/2026 |
| Revisão do repositório | commit `30ec3da` (`Alinhamento dos documentos de GPTI`); atualizações e testes posteriores conforme o Status Report Final (29/11/2026) |

## 1. Objetivo deste termo

Este documento registra o encerramento da etapa de trabalho da equipe de desenvolvimento web, consolida os resultados previstos pela documentação GPTI e informa o esforço observado no histórico de commits.

A avaliação é documental e técnica. O **Status Report 1**, com corte em 06/10/2026, é um registro histórico da entrega de front-end simulada e não representa o estado atual do repositório. Nenhum aceite formal foi localizado; este termo não substitui decisão do patrocinador.

O Status Report Final, com corte em 29/11/2026, é usado como evidência complementar do estado mais recente; não substitui os Status Reports 1, 2 ou 3 nem altera seus cortes históricos. As equipes de gerência e de desenvolvimento aprovaram este termo de encerramento em conjunto, conforme a seção de aprovações. Essa aprovação interna não substitui a decisão final do patrocinador, que permanece pendente.

## 2. Critérios de avaliação

A avaliação foi feita contra os seguintes documentos:

- declaração de escopo, requisitos RQ01-RQ08 e critérios gerais do Plano do Projeto;
- pacotes 1.3.1 a 1.3.6 da EAP e do Dicionário da EAP;
- casos de uso UC01-UC18;
- situação levantada pelo Status Report 1;
- estado do repositório e testes de aceite registrados no Status Report Final em 29/11/2026.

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
| 1.3.1 Estrutura de front-end e rotas | Verificado nos critérios testados | 2 de 3 testes passaram; o critério já havia passado no SR1. O teste de layout em 360 px permanece manual e não testado. | Verificado; aceite formal do patrocinador pendente |
| 1.3.2 Assinaturas e dashboard | Parcialmente atendido | 5 de 6 testes passaram; o rótulo de cobrança vencida «Em -N dias» falhou (Q-01). | Pendente; corrigir e retestar |
| 1.3.3 Serviços e cancelamento | Não atendido | 0 de 3 testes passaram; faltam busca de serviço e tutorial, e o link externo não foi testado. | Lacuna aberta |
| 1.3.4 Tetos e consumo orçamentário | Parcialmente atendido | 3 de 5 testes passaram; faltam exclusão de teto (UC12) e criação de teto novo sem depender dos valores do seed. | Pendente |
| 1.3.5 Extratos, histórico e conciliação | Parcialmente atendido | 2 de 4 testes passaram; `.txt` é aceito, CSV incompatível aparece como «Analisado» e os três layouts bancários não foram testados. | Pendente; validar formato e layouts |
| 1.3.6 Relatório e tutorial | Parcialmente atendido | 2 de 3 testes passaram para relatório e projeção; o tutorial (UC18) não está disponível. | Pendente |

O Status Report Final registra, no conjunto de 64 testes, **32 aprovados, 20 reprovados, 1 parcial e 11 não testáveis**. Somente os pacotes 1.3.1 e 1.4.2 foram marcados como verificados; isso não equivale a aceite formal do patrocinador.

## 4. Avaliação dos requisitos

| Requisito | Resultado |
|---|---|
| RQ01 | Parcial. Testes de totais e consumo passaram; o rótulo de cobrança vencida falhou (T1.3.2.5). |
| RQ02 | Parcial. T1.3.5.1 e T1.3.5.3 passaram; validação do formato e teste com três layouts seguem pendentes. |
| RQ03 | Atendido nos testes registrados. Operações do front-end e testes da API de assinaturas passaram; aceite formal do patrocinador permanece pendente. |
| RQ04 | Parcial. Consumo foi testado, mas UC12 (exclusão de teto) falhou e criar teto novo não foi demonstrado. |
| RQ05 | Não atendido. Busca/manutenção do catálogo e perfil Administrador não estão demonstrados; teste do link externo não foi executado. |
| RQ06 | Parcial. Distribuição e projeção passaram; falta o tutorial (UC18). |
| RQ07 | Parcial. Layout em 360 px não foi testado e o perfil de administrador não existe. |
| RQ08 | Parcial. O teste de importação falhou para `.txt` e CSV incompatível; não há conexão bancária direta nem pagamento real demonstrados. |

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

Os commits não registram horas trabalhadas nem duração entre início e término. Portanto, este documento não atribui uma hora por commit como apontamento real. As horas relatadas abaixo vêm dos Status Reports 2, 3 e Final. A estimativa de 8 h de Thiago no Status Report Final e a estimativa agregada de GPTI de 5 h por semana são identificadas separadamente e não são tratadas como apontamentos reais.

### 6.2 Baselines documentais

| Referência | Trabalho | Contingência | Total |
|---|---:|---:|---:|
| Linha de base histórica anterior (Dicionário/Plano) | 228 h | 23 h | 251 h |
| Linha de base agregada adotada pela revisão atual | 138 h | 14 h | 152 h |
| Status Report 2, custo realizado parcial | — | — | 14 h confirmadas em relatos |
| Status Report 3 (corte 15/11), horas relatadas | — | — | 35,5 h de 3 desenvolvedores |
| Status Report Final, CR parcial | — | — | 43,5 h: 35,5 h relatadas até 15/11 + 8 h estimadas para Thiago |
| Estimativa agregada de GPTI até 29/11 | — | — | 40,7 h estimadas; não incluídas no CR |

A linha de base agregada adotada no Plano é de **138 h de trabalho + 14 h de contingência = 152 h**. O Status Report Final também apresenta cálculos usando 228 h de ONT e 23 h de contingência, da decomposição histórica do Dicionário. Não há reconciliação ou aprovação formal que permita tratar essas duas bases como equivalentes; por isso, este termo as mantém distintas. A estimativa GPTI de 40,7 h também não altera a linha de base nem é somada ao CR.

### 6.3 Horas relatadas por pessoa

| Pessoa/grupo | Relatado até 15/11 | Estimado depois de 15/11 | Situação até 29/11 |
|---|---:|---:|---|
| Ronald | 11,5 h | NI | Horas posteriores a 15/11 não informadas |
| Rodrigo | ~10 h | NI | Relato aproximado em quatro semanas; horas posteriores a 15/11 não informadas |
| Thiago | 14 h | 8 h | As 8 h de 22 e 23/11 são estimadas a partir de commits, não apontadas |
| **Total PSW** | **35,5 h** | **8 h** | **43,5 h parciais** no Status Report Final; mistura horas relatadas e estimadas |
| Davi, João, Michael e Vinicius (GPTI) | NI | Não distribuído individualmente | Não há apontamento individual; estimativa agregada de 40,7 h para o grupo |

As 40,7 h de GPTI correspondem à estimativa informada de **5 h por semana para o grupo inteiro**, não por pessoa. O Plano registra início em 03/10/2026; entre 03/10 e 29/11 decorrem 57 dias, equivalentes a 8,14 semanas. Cálculo: 5 × 57 ÷ 7 = **40,7 h**. No período de 16 a 29/11, a parcela estimada é 10 h (duas semanas). A estimativa não foi repartida entre integrantes ou pacotes e não representa horas comprovadamente trabalhadas.

As 35,5 h relatadas até 15/11 são um subtotal parcial de três desenvolvedores; as 8 h posteriores de Thiago são uma estimativa. Nenhum desses valores representa o total de horas efetivamente trabalhadas no projeto.

### 6.4 Horas por atividade e funcionalidade

| Área / pacote | Horas documentadas | Observação |
|---|---:|---|
| 1.4.1 Estrutura da API e banco | Aproximadamente 25,5 h | Ronald e Thiago; alocação não foi ratificada pelo responsável nominal Rodrigo |
| 1.5.1 Integração front-end/API | Aproximadamente 10 h atribuídas a Rodrigo | Validação e atribuição final pendentes |
| 1.1.1 Documentação e acompanhamento | 16 h registradas na tabela de VA do SR3 | Fonte e responsável não demonstrados; não entram no CR parcial do Status Report Final sem confirmação |
| 1.1.2 Monitoramento e comunicação | 20 h registradas na tabela de VA do SR3 | Fonte e responsável não demonstrados; não entram no CR parcial do Status Report Final sem confirmação |
| GPTI (grupo) | 40,7 h estimadas até 29/11 | Estimativa agregada de 5 h/semana; sem alocação individual ou por pacote; não entra no CR |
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

- correção do rótulo de cobrança vencida no pacote 1.3.2 (Q-01);
- UC05, UC07 e UC08: cadastro, edição e exclusão do catálogo de serviços;
- UC12: exclusão efetiva de teto;
- UC15: histórico persistente de arquivos importados;
- UC16: registro persistente de descarte de lançamento;
- UC18: tutorial completo e orientações mais detalhadas de cancelamento dentro da aplicação;
- perfil administrativo distinto do usuário comum;
- rejeição clara de CSV incompatível, PDF e arquivo vazio;
- endpoints de serviços (1.4.3), extratos (1.4.5) e relatório (1.4.6);
- testes manuais pendentes, incluindo layout móvel em 360 px, link externo de cancelamento, três layouts bancários, instalação em máquina limpa e teste com usuários;
- reteste independente da versão corrigida e evidência formal de aceite do patrocinador.

## 8. Situação geral do projeto

O estado atual, em 29/11/2026, contém frontend React/Vite/TypeScript, API Express/TypeScript, Prisma e PostgreSQL. Isso representa avanço em relação ao front-end histórico testado no SR1 e às premissas antigas de `json-server`. O Status Report Final registra 32 testes aprovados, 20 reprovados, 1 parcial e 11 não testáveis; apenas os pacotes 1.3.1 e 1.4.2 foram marcados como verificados, ainda sem aceite formal do patrocinador.

## 9. Lições aprendidas

Durante o projeto, aprendemos a trabalhar em equipe e a nos apoiar nos períodos de indisponibilidade. Quando um integrante não podia realizar as tarefas previstas em determinado dia, outra pessoa do grupo assumia aquelas atividades para manter o trabalho em andamento. Essa experiência mostrou a importância de compartilhar o contexto das tarefas e combinar a cobertura entre os integrantes, para que o andamento não dependa de uma única pessoa.

Também aprendemos que é importante documentar os fatos e as atividades enquanto o trabalho acontece. Quando faltava documentação, precisávamos voltar a conversas e registros para recuperar informações que haviam se perdido no caminho. Isso dificultava o acompanhamento e a consolidação do que foi realizado. Em trabalhos futuros, devemos registrar decisões, atividades, responsáveis e horas no momento em que ocorrerem, mantendo esses registros acessíveis ao grupo.

Além de documentar os fatos, aprendemos a nos comunicar melhor com pessoas que não faziam parte do nosso ciclo social. Por meio de conversas presenciais informais, reuniões e diálogos no Teams, trocávamos informações com o grupo da PSW e fortalecíamos o alinhamento entre as equipes. Essa experiência mostrou que adaptar a comunicação aos diferentes interlocutores e manter o diálogo aberto facilita a colaboração e a troca de informações ao longo do projeto.

Por fim, aprendemos a importância da proatividade. A equipe avançava melhor quando algum integrante tomava a iniciativa de incentivar os demais, identificar o que precisava ser feito e agir para dar continuidade às tarefas. Em projetos futuros, queremos manter essa iniciativa compartilhada, comunicando bloqueios e próximos passos e estimulando a participação de todo o grupo.


## 10. Conclusão

A equipe web entregou estrutura navegável, telas de assinatura, painel, relatório, tetos em parte da implementação, importação de CSV e integração com API. Conforme o Status Report Final, os testes registraram 32 aprovações, 20 reprovações, 1 resultado parcial e 11 casos não testáveis, de 64. Os pacotes 1.3.1 e 1.4.2 foram verificados; o restante do escopo mantém pendências, incluindo a cobrança vencida (1.3.2), serviços, tetos, importação, tutorial e endpoints das APIs.

Os Status Reports 1, 2 e 3 preservam seus cortes históricos; o Status Report Final complementa o quadro em 29/11. Permanecem pendentes o aceite do patrocinador, retestes manuais, decisões formais e apontamentos completos. A estimativa de 40,7 h para GPTI é agregada e não comprovada, portanto não altera as horas realizadas ou o CR. Portanto, o encerramento desta versão é:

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
