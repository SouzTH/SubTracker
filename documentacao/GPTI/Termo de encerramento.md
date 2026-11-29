# Termo de Encerramento

## SubTracker

| Campo | Informação |
|---|---|
| Projeto | SubTracker - Gestão Inteligente de Assinaturas, Detecção por Extrato e Otimização de Recorrências |
| Disciplina | Gerência de Projetos de TI (GPTI) |
| Revisão | 29/11/2026 |
| Linha de base documental | Plano do Projeto v3.1, EAP revisada em 28/11/2026 e Dicionário da EAP v2.1 |
| Repositório | SouzTH/SubTracker |
| Versão analisada | commit `30ec3da` (`Alinhamento dos documentos de GPTI`) |

## 1. Objetivo deste termo

Este documento registra o encerramento da etapa de trabalho da equipe de desenvolvimento web, consolida os resultados previstos pela documentação GPTI e informa o esforço observado no histórico de commits.

A avaliação é documental e técnica. O **Status Report 1**, com corte em 06/10/2026, é um registro histórico da entrega de front-end simulada e não representa o estado atual do repositório. Nenhum aceite formal foi localizado; este termo não substitui decisão do patrocinador.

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

### 5.1 Estrutura e identidade visual

Foram criadas a estrutura React/Vite/TypeScript, navegação, layout responsivo, tela de login/cadastro, componentes compartilhados e ajustes de acessibilidade. Os commits relevantes incluem `8a484b3`, `fa23c10`, `ebe930b`, `266b895`, `4e366fa`, `11dbc92` e `ce908c6`.

### 5.2 Assinaturas e dashboard

Foram implementadas telas e fluxos de cadastro, edição, listagem, detalhamento, pausa/reativação e exclusão, além da integração da interface com os dados. Os commits relevantes incluem `1bce692`, `dfb9420`, `19774b4`, `dd1f287`, `d14f72f`, `266b895`, `53b4d62`, `3901965`, `4f3212e`, `ce908c6`, `11dbc92` e `4e366fa`.

### 5.3 Serviços e cancelamento

Existe interface de detalhes com referência a serviços e link de cancelamento, mas não houve implementação comprovada de CRUD de catálogo nem perfil Administrador. Não foram localizados commits front-end que possam ser atribuídos exclusivamente a UC05, UC07 ou UC08.

### 5.4 Tetos e consumo

O repositório atual contém orçamento/teto no modelo e indicador de consumo no painel em parte da implementação. Não foi localizada evidência de commit que implemente exclusão de teto ou UC12 integral.

### 5.5 Extratos e conciliação

Foi implementada a importação de extratos no front-end, análise de lançamentos e integração das telas com a API. Os commits mais diretamente relacionados são `1bce692`, `3901965`, `53b4d62` e `4f3212e`.

### 5.6 Relatório

Foi criada a tela de relatório financeiro. Não foi localizado commit específico de tutorial de uso ou instruções completas de cancelamento dentro da aplicação.

## 6. Tempo por funcionalidade

### 6.1 Método utilizado

Os commits do repositório não registram duração real de trabalho: não há horas de início e término em cada commit. Por isso, o tempo abaixo é uma **estimativa baseada no histórico**, não apontamento oficial.

Foram considerados:

- commits não exclusivamente de documentação GPTI;
- commits no diretório `frontend/` como evidência principal da equipe de web;
- atribuição por assunto do commit e área alterada;
- uma unidade de esforço estimada de **1 hora por commit funcional**;
- separação de commits exclusivos de backend e commits exclusivos de documentação.

Commits que tiveram assunto amplo e puderam servir a mais de um pacote foram classificados pelo propósito principal, evitando soma duplicada.

### 6.2 Estimativa por pacote

| Pacote | Commits considerados | Estimativa | Evidência principal |
|---|---:|---:|---|
| 1.3.1 Estrutura de front-end e rotas | 5 | 5 h | `8a484b3`, `fa23c10`, `ebe930b`, `266b895`, `121b6ed` |
| 1.3.2 Assinaturas e dashboard | 6 | 6 h | `dfb9420`, `19774b4`, `dd1f287`, `53b4d62`, `4f3212e`, `ce908c6` |
| 1.3.3 Serviços e cancelamento | 0 identificáveis | 0 h | Nenhum commit front-end específico localizado |
| 1.3.4 Tetos e consumo orçamentário | 0 identificáveis | 0 h | Nenhum commit específico localizado |
| 1.3.5 Extratos, histórico e conciliação | 2 | 2 h | `1bce692`, `3901965` |
| 1.3.6 Relatório e tutorial | 1 identificável | 1 h | Tela de relatório incluída no conjunto inicial e posterior de telas |
| Funcionalidades extras de autenticação | 2 | 2 h | `121b6ed`, `11dbc92` |
| Ajustes transversais de interface/API | 3 | 3 h | `ce908c6`, `11dbc92`, `4e366fa` |
| **Total estimado por este método** | **19 atribuições** | **19 h** | Não é apontamento real; atribuições transversais foram mantidas separadas |

As 19 atribuições não representam um total oficial de horas individuais. Os commits foram classificados por finalidade principal, sem duplicar um mesmo commit entre pacotes da EAP; ajustes transversais permanecem separados das lacunas dos pacotes.

### 6.3 Resultado agregado

- período observado da implementação front-end: **09/09/2026 a 22/11/2026**;
- quantidade de commits encontrados no diretório `frontend/`: **18**, incluindo ajustes e autenticação;
- esforço estimado distribuído nos pacotes: **14 h**;
- esforço adicional estimado em autenticação e ajustes transversais: **5 h**;
- esforço não contabilizado como trabalho concluído: **0 h comprovados em 1.3.3 e 1.3.4**;
- estimativa total adotada neste termo: **19 h de trabalho web**.

Esses valores não equivalem ao apontamento do cronograma, às horas planejadas no Dicionário nem à duração efetiva. O Dicionário registra estimativas planejadas por pacote, mas não apresentou ratificação ou apontamento real da equipe.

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

## 8. Conclusão

A equipe web entregou estrutura navegável, telas de assinatura, painel, relatório, tetos em parte da implementação, importação de CSV e integração com API. Contudo, os pacotes 1.3.3, 1.3.4, 1.3.5 e 1.3.6 não possuem evidência suficiente para aceite integral segundo os critérios do Dicionário da EAP.

O Status Report 1 recomendava não aceitar cinco dos seis pacotes no corte histórico. A situação atual exige verificação funcional independente antes de qualquer aceite formal. Portanto, o encerramento desta versão é:

- **encerrado como trabalho técnico registrado**;
- **não encerrado como pacote formalmente aceito**;
- **pendente de correções, reteste e decisão do patrocinador**.

## 9. Aprovações

| Parte | Nome | Decisão | Data |
|---|---|---|---|
| Patrocinador | Diogo Silveira Mendonça | Pendente | |
| Gerência do projeto | Davi Luiz Rodrigues da Conceição, João Henrique Lima Gualberto, Michael Patrick Ferreira da Silva Borba e Vinicius da Silva Mendes | Pendente | |
| Equipe de desenvolvimento web | Ronald Teixeira de Assis, Rodrigo Américo Nascimento D'Icarahy e Thiago Souza da Silva | Pendente | |
