# Status Report Final: SubTracker

Encerramento · Grupo de gerência (GPTI): Davi Luiz Rodrigues da Conceição, João Henrique Lima Gualberto, Michael Patrick Ferreira da Silva Borba e Vinicius da Silva Mendes

**Como ler.** NI = não informado: o dado não foi fornecido até a data de status e nenhum valor foi estimado. **[confirmar]** marca um dado que o grupo precisa validar. **[preencher]** marca um dado que só o grupo tem. Este relatório continua o SR1, o SR2 e o SR3 (versão revisada de 16/11) e mede o projeto contra a linha de base da AV1: escopo, EAP, Dicionário, cronograma e orçamento. Mudança sem decisão do patrocinador não altera a linha de base.

## 1. Data de status e período coberto

| Item | Conteúdo |
|---|---|
| Data de status | 29/11/2026 (domingo; os números de prazo valem até o último dia útil, 27/11) |
| Período coberto | 16/11/2026 (dia seguinte ao corte do SR3) a 29/11/2026 |
| Marco 2 | Planejado para 17/11 (Plano). Aceite previsto para 30/11 [confirmar] |
| Evidência usada | (1) 64 testes de aceite derivados dos critérios do Dicionário, em duas rodadas (inicial e reteste) [data da execução]; (2) histórico de commits do repositório `SubTracker` desde 16/11, em todas as branches locais; (3) SR1, SR2 e SR3; (4) relato da reunião de 29/11 |
| Limites | Os commits mostram só trabalho enviado ao repositório. As horas de 22 e 23/11 são estimadas (seção 6). As horas de Ronald, Rodrigo e da gerência depois de 15/11 são NI. Os testes manuais pendentes estão na seção 3.3 |
| Taxa de valoração | R$ 10,00 por hora, igual para todos (Plano, seção 7.1); índices em horas e em R$ coincidem |

## 2. Situação geral de escopo, prazo, custo e participação

**VERMELHO: o escopo da EAP não está integralmente entregue.**

| Dimensão | Cor | Justificativa |
|---|---|---|
| Escopo | **VERMELHO** | 2 de 18 pacotes testados têm critério verificado (1.3.1 e 1.4.2). 32 de 64 testes passaram, 20 falharam, 1 foi parcial e 11 não foram testáveis. Os pacotes 1.3.3, 1.4.3, 1.4.5 e 1.4.6 não têm nenhum teste aprovado |
| Prazo | **VERMELHO** | IDP de 0,24 (VA 48,4 h ÷ VP 202,6 h). O caminho crítico ainda tem até 63,6 h por fazer, contra 24,0 h de capacidade nominal de 30/11 a 11/12. Pela capacidade, o trabalho restante termina por volta de 07/01/2027 |
| Custo | **Em risco (indicativo)** | IDC de 1,11 (VA 48,4 h ÷ CR 43,5 h) e ENT de 204,9 h a 223,1 h contra 251 h de limite com contingência. O CR é parcial (só Ronald, Rodrigo e Thiago até 15/11, mais 8 h estimadas de Thiago), então o IDC está inflado e o ENT subestimado. A estimativa agregada de 40,7 h para GPTI (seção 6) não foi incorporada ao CR nem aos índices |
| Participação e comunicação | **VERMELHO** | Nos commits de 16 a 29/11, o trabalho de desenvolvimento é de Thiago (8 entregas em 22 e 23/11). Ronald e Rodrigo, donos dos pacotes 1.3.5, 1.4.5, 1.3.6 e 1.4.6, não têm commit no período. Houve reunião em 29/11 (seção 8.1); reunião semanal e revisão do cronograma: ver seção 8.1 |

### 2.1 Evolução

| Indicador | SR1 (06/10) | SR2 (02/11) | SR3 (15/11) | Final (29/11) |
|---|---|---|---|---|
| Escopo | VERMELHO | VERMELHO | VERMELHO | **VERMELHO** |
| Prazo | Fora do SR1 | Não determinada | VERMELHO | **VERMELHO** |
| Custo | Fora do SR1 | Não determinada | Não determinada | **Em risco (indicativo)** |
| Pacotes com critério verificado | 1 de 6 (front-end) | 1 de 6 | 1 de 6 (sem reteste) | **2 de 18** (testes de aceite) |
| VP | — | 158,2 h | 178,6 h | **202,6 h** |
| VA (adotado) | — | 16 h | 29,2 h | **48,4 h** |
| CR (parcial) | — | 14 h | 35,5 h | **43,5 h** |
| IDP | — | — | 0,16 | **0,24** |
| IDC (indicativo) | — | — | 0,82 a 0,90 | **1,11** (CR parcial) |
| Software | Marco 1, json-server | Inalterado | Front-end ligado à API real | API real e front-end integrados; `develop` na `main` (23/11) |

### 2.2 As três perguntas do SR2, hoje

1. **O caminho crítico ainda entrega o Marco 2 na data planejada? Não.** O Marco 2 estava planejado para 17/11. Pelo teste de 29/11, 1.4.5 e 1.4.6 não têm endpoint, e 1.3.5 e 1.3.6 estão parciais. Pela capacidade nominal de 2,4 h por dia útil, as 63,6 h restantes do caminho crítico terminam por volta de **07/01/2027** (seção 4.2). O que pode ser demonstrado é o escopo verificado (seção 4.3).
2. **O valor agregado mostra trabalho feito no ritmo e no custo planejados? No ritmo, não; no custo, indicativo.** IDP de 0,24. O IDC de 1,11 fica acima de 1 porque o CR é parcial; com as horas de Ronald, Rodrigo e da gerência depois de 15/11, ele cairia.
3. **As horas que faltam cabem na capacidade que resta até o Marco 2? Não.** Faltam até 63,6 h no caminho crítico, contra 24,0 h de capacidade nominal dos desenvolvedores até 11/12 (déficit de 39,6 h).

## 3. Escopo desde o Status Report 3

### 3.1 Entregas do período (16/11 a 29/11)

Autoria e merges conforme o histórico do repositório `SubTracker`.

| Entrega | Pacote da EAP | Evidência (commit) | Autor | Resultado do teste de aceite |
|---|---|---|---|---|
| Distinção entre recurso inexistente (404) e acesso proibido (403) na checagem de dono do recurso | 1.4.2 API de Assinaturas | `7db0225` (22/11), merge `ce35aea` | Thiago Souza Da Silva | T1.4.2.5 PASSOU: usuário B com token válido recebe `403` em GET, PATCH e DELETE na assinatura de A, que permanece intacta |
| Instalação de dependências, geração do cliente Prisma e SMTP de desenvolvimento no back-end | 1.4.1 Estrutura da API e banco | `bf8689f` (22/11), merge `ddcb135` | Thiago Souza Da Silva | T1.4.1.1 PASSOU (Docker, 4 migrações e seed); T1.4.1.4 PASSOU (cadastro, login, refresh e logout) |
| Verificação de `response.ok` antes de ler o JSON e tratamento de estados e invalidação de consultas no front-end | 1.3.2 Assinaturas e dashboard; 1.5.1 Integração | `ce908c6` (22/11), merge `88580c1` | Thiago Souza Da Silva | T1.3.2.1, .2, .3, .4 e .6 PASSARAM; T1.5.1.1 PASSOU (login, criação, painel, edição, reload e exclusão) |
| HTML semântico, navegação por `Link`, chaves únicas em listas e remoção do banco simulado (mock) | 1.3.1 Estrutura do front-end; 1.5.1 Integração | `11dbc92` (22/11), merge `72bba67` | Thiago Souza Da Silva | T1.3.1.1 PASSOU (5 itens de menu sem tela vazia ou 404); T1.5.1.1 e T1.5.1.2 PASSARAM com dados persistidos pela API |
| Remoção de wrappers de API sem uso, melhoria de semântica de acessibilidade e de estilos inline | 1.3.1 Estrutura do front-end | `4e366fa` (22/11), merge `b31518f` | Thiago Souza Da Silva | `npm run build` sem erro; T1.3.1.2 (layout em 360 px) não testável no ambiente |
| Especificação do formato de importação alinhada à implementação | 1.3.5 Extratos e conciliação (documentação) | `0351e93` (22/11), merge `a5cab83` | Thiago Souza Da Silva | T1.3.5.2 FALHOU: `.txt` aceito, PDF sem mensagem e CSV incompatível «Analisado» com zero resultados; ver seção 9 |
| README com instruções de instalação, stack e arquitetura sincronizados com o código | 1.5.3 Ajustes e validação final | `dc0822f` (23/11) | Thiago Souza Da Silva | T1.5.3.2 não testável: instalação feita no ambiente atual, não em máquina limpa |
| Integração da `develop` na `main` | 1.6.1 Documentação final e entrega | `36c64b0` (23/11) | Thiago Souza Da Silva | T1.6.1.2 PASSOU: `develop` incorporada em `main`, sem branches antigas remotas |

Nenhum commit do período trata de: API de serviços (1.4.3), upload e conciliação de extratos no back-end (1.4.5), relatório e projeção na API (1.4.6), tutorial (1.3.3, 1.3.6), exclusão de teto (UC12, em 1.3.4 e 1.4.4), busca de serviço (1.3.3) e validação do formato do CSV (1.3.5). Os testes de aceite confirmam que esses itens seguem sem entrega.

### 3.2 Pacotes: verificados, pendentes e não demonstrados

| Pacote | Passaram / total | Situação | Pendência |
|---|---|---|---|
| 1.3.1 Estrutura do front-end | 2 / 3 | **Verificado** (SR1 e testes de 29/11) | Layout em 360 px (manual) |
| 1.3.2 Assinaturas e dashboard | 5 / 6 | Pendente | Rótulo «Em -N dias» em cobrança vencida (Q-01) |
| 1.3.3 Serviços e cancelamento | 0 / 3 | Pendente | Busca de serviço, tutorial, link externo (manual) |
| 1.3.4 Tetos | 3 / 5 | Pendente | Exclusão de teto (UC12); criação de teto novo (todas as categorias vêm com teto do seed) |
| 1.3.5 Extratos e conciliação | 2 / 4 | Pendente | Validação do formato do CSV; 3 layouts de banco (manual) |
| 1.3.6 Relatório e tutorial | 2 / 3 | Pendente | Tutorial de uso e cancelamento (UC18) |
| 1.4.1 API e banco | 3 / 4 | Pendente | Schema com 2 das 5 entidades |
| 1.4.2 API de Assinaturas | 6 / 6 | **Verificado** (testes de 29/11) | Nenhuma; aceite do patrocinador pendente |
| 1.4.3 API de Serviços | 0 / 2 | Pendente | Endpoints inexistentes |
| 1.4.4 API de Tetos | 1 / 3 | Pendente | Consumo calculado na API; DELETE |
| 1.4.5 API de Extratos | 0 / 3 | Pendente | Endpoints inexistentes |
| 1.4.6 API de Relatório | 0 / 3 | Pendente | Endpoints inexistentes |
| 1.5.1 Integração | 2 / 5 (1 parcial) | Pendente | Serviços, relatório e extrato fora da API |
| 1.1.1 Documentação | 2 / 4 | Pendente | Versões dos documentos (Plano v3.0 e Dicionário v2.0 no repositório do código na execução dos testes, contra v4.0 e v2.1 na gerência; documentação atualizada em 29/11, a reexecutar); aprovação do patrocinador |
| 1.2.1 Levantamento | 1 / 2 | Pendente | Ata de confirmação da priorização |
| 1.2.2 Prototipagem | 2 / 3 | Pendente | UC12 e tutorial no fluxo |
| 1.5.3 Ajustes finais | 0 / 2 | Pendente | Teste em máquina limpa |
| 1.6.1 Entrega | 1 / 3 | Pendente | Alinhamento final dos documentos; aceite do patrocinador |

Os pacotes 1.1.2 e 1.5.2 não têm teste de aceite. **Total: 32 passaram, 20 falharam, 1 parcial e 11 não testáveis, de 64.**

### 3.3 Não demonstrados (testes manuais pendentes)

Largura de 360 px e desktop completo (T1.3.1.2); abertura da página externa do link de cancelamento (T1.3.3.2, Q-02); CSVs de três bancos (T1.3.5.4, Q-09); expiração real do token de 1 h pela interface (T1.5.1.5); instalação a partir do README em máquina limpa (T1.5.3.2); teste com 5 usuários finais (1.5.2).

### 3.4 Requisitos do Marco 1 (SR1, seção 4)

| Requisito | Situação no SR3 | Situação em 29/11 | Evidência |
|---|---|---|---|
| RQ01 Total mensal, próximas cobranças e consumo | Parcial | Parcial | T1.3.2.1, T1.3.2.2, T1.3.2.4 e T1.3.4.2 passaram; T1.3.2.5 falhou (rótulo de cobrança vencida) |
| RQ02 Extratos recorrentes e confirmação em lote | Parcial | Parcial | T1.3.5.1 e T1.3.5.3 passaram; sem teste com 3 layouts |
| RQ03 Cadastrar, consultar, editar, pausar e excluir assinatura | Operações atendidas | **Atendido** | T1.3.2.1 a T1.3.2.4 e T1.4.2.1 a T1.4.2.6 passaram |
| RQ04 Teto por categoria e consumo | Parcial | Parcial | T1.3.4.2 e T1.3.4.3 passaram; sem exclusão (T1.3.4.4) |
| RQ05 Cancelamento do provedor e catálogo (administrador) | Parcial | **Não atendido** | T1.3.3.1 e T1.3.3.3 falharam; T1.3.3.2 não testável |
| RQ06 Distribuição, ranking, projeção e custo anual | Funções atendidas | Funções atendidas | T1.3.6.1 e T1.3.6.2 passaram; falta o tutorial (T1.3.6.3) |
| RQ07 Usabilidade móvel e perfis distintos | Parcial | Parcial | 360 px não testado; perfil de administrador inexistente (Q-04) |
| RQ08 CSV como formato, sem pagamento nem conexão a bancos | Parcial | Parcial | T1.3.5.2 falhou: `.txt` aceito, CSV incompatível «Analisado» |

### 3.5 As três perguntas do controle do escopo

1. **O que está na EAP foi entregue? Não integralmente.** Sem entrega: UC05, UC07, UC08 (serviços), UC12 (exclusão de teto), UC15, UC16 (histórico e descarte de extratos), tutorial (UC18), API de serviços, API de extratos e API de relatório.
2. **O que foi entregue está na EAP? Em parte.** Há trabalho fora da EAP: autenticação com refresh token, recuperação de senha, perfil, Swagger, Docker, Prisma e PostgreSQL (CHG-05 e CHG-06), «Confirmar Pagamento» (CHG-04) e o alinhamento da especificação de importação (`0351e93`, ver seção 9). Nenhum teve decisão do patrocinador [confirmar].
3. **O que foi entregue atende ao aceite do Dicionário?** Na reunião de 29/11 foi respondido que o software estava pronto; os testes de aceite do mesmo dia não confirmam: 32 de 64 passaram, 20 falharam, 1 foi parcial e 11 não foram testáveis (Q-32). Para 1.3.1 e 1.4.2, sim, pelos testes de 29/11; o aceite formal do patrocinador não foi dado. Para os demais, não.

## 4. Cronograma, caminho crítico e Marco 2

### 4.1 Cronograma completo (20 atividades)

★ = caminho crítico. NI = não informado. Datas planejadas da linha de base (Plano, seção 5.2). Início real vem de commit ou teste; fim real é NI para todas, porque nenhuma atividade foi aceita formalmente.

| ID | Atividade | Responsável (Dicionário) | Início plan. | Fim plan. | Início real | Fim real | Duração restante | Situação |
|---|---|---|---|---|---|---|---|---|
| 1.1.1 | Documentação e acompanhamento | Gerência | 03/10 | 05/10 | NI | NI | NI | artefatos presentes (T1.1.1.1, T1.1.1.2 passaram); versões e aprovação pendentes (T1.1.1.3 falhou, T1.1.1.4 não testável) |
| 1.1.2 | Monitoramento, riscos e comunicação | Gerência | 05/10 | 11/12 | NI | NI | NI | SR1 a SR3 entregues; sem teste de aceite; reuniões semanais 0 de 5 até 15/11 (SR3) |
| 1.2.1 | Levantamento e rastreabilidade | Ronald, Rodrigo, Thiago | 03/10 | 05/10 | NI | NI | NI | matriz cobre os UCs ativos (T1.2.1.1 passou); ata de priorização ausente (T1.2.1.2) |
| 1.2.2 | Prototipagem e matrizes | Ronald, Rodrigo, Thiago | 03/10 | 10/10 | NI | NI | NI | 7 telas e matrizes presentes (T1.2.2.1 e .2); fluxo sem UC12 e sem tutorial (T1.2.2.3 falhou) |
| 1.3.1 | Estrutura de front-end e rotas | Ronald | 06/10 | 12/10 | NI | NI | 0 | Verificada; critério verificado no SR1; 2 de 3 testes de 29/11 passaram; 360 px é teste manual pendente |
| 1.3.2 | Assinaturas e dashboard | Ronald | 06/10 | 31/10 | 06/11 | NI | NI | 5 de 6 testes passaram; T1.3.2.5 falhou («Em -N dias») |
| 1.3.3 | Serviços e cancelamento | Thiago | 12/10 | 31/10 | NI | NI | NI | 0 de 3 testes passaram; sem busca, sem tutorial |
| 1.3.4 | Tetos e consumo orçamentário | Equipe de desenvolvimento* | 12/10 | 31/10 | 06/11 | NI | NI | 3 de 5 testes passaram; sem exclusão (UC12) |
| 1.3.5 ★ | Extratos, histórico e conciliação | Rodrigo | 06/10 | 17/11 | NI | NI | NI | UC13 e UC14 funcionam (T1.3.5.1, T1.3.5.3); formato do CSV não validado (T1.3.5.2 falhou) |
| 1.3.6 ★ | Relatório e tutorial | Ronald e Thiago | 10/11 | 17/11 | NI | NI | NI | relatório e projeção funcionam (T1.3.6.1, T1.3.6.2); sem tutorial (T1.3.6.3 falhou) |
| 1.4.1 | Estrutura da API e modelagem do banco | Rodrigo | 06/10 | 12/10 | 19/10 | NI | NI | 3 de 4 testes passaram; schema com 2 das 5 entidades (T1.4.1.2 falhou) |
| 1.4.2 | API de Assinaturas | Ronald | 12/10 | 31/10 | 19/10 | NI | NI | Verificada; 6 de 6 testes passaram, incluindo isolamento entre usuários (T1.4.2.5); fica em 20% até o aceite do patrocinador (100% no cenário teto) |
| 1.4.3 | API de Serviços | Thiago | 12/10 | 31/10 | NI | NI | NI | sem endpoint |
| 1.4.4 | API de Tetos | Equipe de desenvolvimento* | 12/10 | 31/10 | 19/10 | NI | NI | 1 de 3 testes passou; sem DELETE e sem consumo calculado |
| 1.4.5 ★ | Importação de extratos e conciliação | Rodrigo | 06/10 | 17/11 | NI | NI | NI | sem endpoint |
| 1.4.6 ★ | Relatório, projeção e acesso | Ronald e Thiago | 10/11 | 17/11 | NI | NI | NI | sem endpoint |
| 1.5.1 ★ | Integração front-end/back-end | Ronald, Rodrigo, Thiago | 18/11 | 24/11 | 06/11 | NI | NI | 2 de 5 testes passaram e 1 parcial; serviços, relatório e extrato fora da API |
| 1.5.2 ★ | Testes de validação funcional | Ronald, Rodrigo, Thiago | 25/11 | 03/12 | NI | NI | NI | sem evidência de execução do teste com usuários |
| 1.5.3 ★ | Ajustes e validação final | Ronald, Rodrigo, Thiago | 04/12 | 11/12 | 23/11 | NI | NI | README sincronizado em 23/11 (`dc0822f`); teste em máquina limpa pendente (T1.5.3.2) |
| 1.6.1 | Documentação final e entrega | Gerência | 07/12 | 11/12 | 23/11 | NI | NI | `develop` integrada em `main` em 23/11 (T1.6.1.2 passou); aceite do patrocinador pendente |

\*O Dicionário não nomeia a pessoa; a decisão D5 do Plano (responsável pelos Tetos) segue sem resposta.

### 4.2 Caminho crítico, desvio e data prevista

- **Caminho crítico da linha de base:** 1.3.5 e 1.4.5 (06/10 a 17/11), depois 1.3.6 e 1.4.6 (término em 17/11), depois 1.5.1, 1.5.2, 1.5.3 e 1.6.1 (entrega final em 11/12).
- **Situação do caminho crítico em 29/11:** 1.3.5 e 1.3.6 têm as funções de importação, conciliação e relatório do Marco 1, mas falham em validação de formato e tutorial. 1.4.5 e 1.4.6 não têm endpoint. 1.5.1 tem 2 de 5 testes aprovados. 1.5.2 não tem evidência de execução.
- **Data prevista, por capacidade.** O esforço restante real é NI, então a conta usa o limite superior: esforço planejado menos o crédito já concedido. 1.3.5 (12,8 h), 1.4.5 (12 h), 1.3.6 (6,4 h), 1.4.6 (6 h), 1.5.1 (8 h), 1.5.2 (12 h) e 1.5.3 (6,4 h) somam **63,6 h**. A capacidade nominal dos 3 desenvolvedores é de 2,4 h por dia útil (3 × 4 h por semana ÷ 5). 63,6 ÷ 2,4 = 26,5 dias úteis. Contados a partir de 30/11, com os feriados de 25/12 e 01/01, o fim cai por volta de **07/01/2027**. A data vem do caminho crítico, não do IDP.
- **Capacidade até 11/12:** 10 dias úteis × 2,4 h = 24,0 h, contra 63,6 h necessárias. Déficit de **39,6 h**.
- **Disponibilidade real** (provas e outras disciplinas) é NI; a conta é nominal.
- **Sem reserva de prazo** entre 1.5.3 e a entrega (Plano, seção 5.3).
- **Limite do Plano (13.2):** atraso acima de 3 dias úteis no caminho crítico. 1.3.5, 1.4.5, 1.3.6 e 1.4.6 passaram do fim planejado (17/11) sem critério verificado; o limite foi ultrapassado. Este relatório é o aviso ao patrocinador; o registro de mudança é CHG-08 (a abrir).

### 4.3 Marco 2

Planejado para 17/11, com demonstração conduzida por Ronald [confirmar se ocorreu]. O aceite está previsto para 30/11 [confirmar].

| Item | Situação em 29/11 |
|---|---|
| Pode ser demonstrado (testes de 29/11) | Cadastro, login, refresh e logout; rotas protegidas; CRUD de assinaturas pela interface e pela API, com isolamento entre usuários; alteração de teto; importação de CSV válido e conciliação em lote; relatório com distribuição, ranking, projeção e custo anual |
| Não pode ser demonstrado | Busca de serviço e tutorial; exclusão de teto; rejeição de CSV incompatível; API de serviços, de extratos e de relatório |
| Riscos | Rótulo «Em -N dias» visível no painel (Q-01) |

## 5. Valor agregado e custo

**Regra de crédito (SR2):** 20% ao começar, com início real comprovado (commit ou teste aprovado), e 100% quando o critério do Dicionário é verificado e aceito. VP pela distribuição linear nos dias úteis do Plano, até 27/11, com feriados em 12/10, 02/11 e 20/11. Atividade com fim planejado até 27/11 entra com o esforço inteiro; com início depois, com 0.

### 5.1 Valor agregado por atividade

| ID | Esforço plan. (h) | VP em 27/11 (h) | Horas gastas | Esforço restante (limite superior, h) | Regra de crédito | VA adotado (h) |
|---|---|---|---|---|---|---|
| 1.1.1 | 20 | 20,0 | NI | 16,0 | 20%: artefatos presentes (T1.1.1.1, T1.1.1.2 passaram); versões e aprovação pendentes (T1.1.1.3 falhou, T1.1.1.4 não testável) | 4,0 |
| 1.1.2 | 12 | 9,45 | NI | 9,6 | 20%: SR1 a SR3 entregues; sem teste de aceite; reuniões semanais 0 de 5 até 15/11 (SR3) | 2,4 |
| 1.2.1 | 10 | 10,0 | NI | 8,0 | 20%: matriz cobre os UCs ativos (T1.2.1.1 passou); ata de priorização ausente (T1.2.1.2) | 2,0 |
| 1.2.2 | 14 | 14,0 | NI | 11,2 | 20%: 7 telas e matrizes presentes (T1.2.2.1 e .2); fluxo sem UC12 e sem tutorial (T1.2.2.3 falhou) | 2,8 |
| 1.3.1 | 16 | 16,0 | NI | 0,0 | 100%: critério verificado no SR1; 2 de 3 testes de 29/11 passaram; 360 px é teste manual pendente | 16,0 |
| 1.3.2 | 20 | 20,0 | NI | 16,0 | 20%: 5 de 6 testes passaram; T1.3.2.5 falhou («Em -N dias») | 4,0 |
| 1.3.3 | 12 | 12,0 | NI | 12,0 | 0%: 0 de 3 testes passaram; sem busca, sem tutorial | 0,0 |
| 1.3.4 | 12 | 12,0 | NI | 9,6 | 20%: 3 de 5 testes passaram; sem exclusão (UC12) | 2,4 |
| 1.3.5 | 16 | 16,0 | NI | 12,8 | 20%: UC13 e UC14 funcionam (T1.3.5.1, T1.3.5.3); formato do CSV não validado (T1.3.5.2 falhou) | 3,2 |
| 1.3.6 | 8 | 8,0 | NI | 6,4 | 20%: relatório e projeção funcionam (T1.3.6.1, T1.3.6.2); sem tutorial (T1.3.6.3 falhou) | 1,6 |
| 1.4.1 | 10 | 10,0 | ~25,5 (SR3) [confirmar] | 8,0 | 20%: 3 de 4 testes passaram; schema com 2 das 5 entidades (T1.4.1.2 falhou) | 2,0 |
| 1.4.2 | 8 | 8,0 | NI | 6,4 | 20%: 6 de 6 testes passaram, incluindo isolamento entre usuários (T1.4.2.5); fica em 20% até o aceite do patrocinador (100% no cenário teto) | 1,6 |
| 1.4.3 | 8 | 8,0 | NI | 8,0 | 0%: sem endpoint | 0,0 |
| 1.4.4 | 6 | 6,0 | NI | 4,8 | 20%: 1 de 3 testes passou; sem DELETE e sem consumo calculado | 1,2 |
| 1.4.5 | 12 | 12,0 | NI | 12,0 | 0%: sem endpoint | 0,0 |
| 1.4.6 | 6 | 6,0 | NI | 6,0 | 0%: sem endpoint | 0,0 |
| 1.5.1 | 10 | 10,0 | ~10 (SR3) [confirmar] | 8,0 | 20%: 2 de 5 testes passaram e 1 parcial; serviços, relatório e extrato fora da API | 2,0 |
| 1.5.2 | 12 | 5,14 | NI | 12,0 | 0%: sem evidência de execução do teste com usuários | 0,0 |
| 1.5.3 | 8 | 0 | NI | 6,4 | 20%: README sincronizado em 23/11 (`dc0822f`); teste em máquina limpa pendente (T1.5.3.2) | 1,6 |
| 1.6.1 | 8 | 0 | NI | 6,4 | 20%: `develop` integrada em `main` em 23/11 (T1.6.1.2 passou); aceite do patrocinador pendente | 1,6 |
| **Total** | **228** | **202,59** | **43,5 (parcial)** | | | **48,4** |

Horas gastas por pacote: até 15/11, pelo mapeamento do SR3 (seção 5.1, Q-25). As 8 h estimadas do período (22 e 23/11, Thiago) não são rateadas por pacote. O esforço restante é um limite superior (planejado menos crédito), porque ninguém informou o esforço restante real.

### 5.2 Totais

| Total | Valor | De onde saiu |
|---|---|---|
| VP | **202,6 h** (R$ 2.026) | 188 h dos 16 pacotes com fim planejado até 27/11, mais a distribuição linear de 1.1.2 (9,45 h) e de 1.5.2 (5,14 h) |
| VA | **48,4 h** (adotado) | 16 h de 1.3.1 (100%) + 20% do esforço de 14 pacotes com início comprovado (1.1.1, 1.1.2, 1.2.1, 1.2.2, 1.3.2, 1.3.4, 1.3.5, 1.3.6, 1.4.1, 1.4.2, 1.4.4, 1.5.1, 1.5.3, 1.6.1). Ver cenários abaixo |
| CR | **43,5 h** (parcial) | 35,5 h até 15/11 (Ronald 11,5 h, Thiago 14 h, Rodrigo ~10 h, SR3) + 8 h estimadas de Thiago (22 e 23/11, seção 6). Horas de Ronald e Rodrigo depois de 15/11 e da gerência: NI. Se a dupla contagem de 19/10 (Q-19) se confirmar: 40,5 h |

**Cenários de VA.**

| Cenário | VA | Critério | Uso |
|---|---|---|---|
| Estrito | 16,0 h | Só 1.3.1, verificado e aceito | Piso |
| **Adotado** | **48,4 h** | 1.3.1 a 100% + 20% dos pacotes com início comprovado, incluindo 1.4.2 a 20% (política do SR3: 100% exige o aceite do patrocinador, que não houve) | Base dos índices |
| Teto | 54,8 h | Como o adotado, com 1.4.2 a 100% (critério verificado em 6 de 6 testes; o Dicionário v2.1 fala em «persistência real») [confirmar versão do Dicionário] | Só se o patrocinador aceitar |

### 5.3 Variações e índices

| Medida | Fórmula | Estrito (VA 16,0 h) | **Adotado (VA 48,4 h)** | Teto (VA 54,8 h) |
|---|---|---|---|---|
| VPr | VA − VP | -186,6 h | **-154,2 h** | -147,8 h |
| VC | VA − CR | -27,5 h | **4,9 h** | 11,3 h |
| IDP | VA ÷ VP | 0,08 | **0,24** | 0,27 |
| IDC | VA ÷ CR | 0,37 | **1,11** | 1,26 |

Contas do cenário adotado: VPr = 48,4 − 202,6 = -154,2 h; VC = 48,4 − 43,5 = 4,9 h; IDP = 48,4 ÷ 202,6 = 0,24; IDC = 48,4 ÷ 43,5 = 1,11. Com CR de 40,5 h (Q-19), VC = 7,9 h e IDC = 1,20.

**Leitura.** O IDP de 0,24 mostra, sobretudo, pacotes sem verificação: só 1.3.1 tem crédito integral (1.4.2 foi verificado, mas espera o aceite) e 14 pacotes recebem 20%. Ele não serve para prever prazo, que vem do caminho crítico e da capacidade (seção 4.2). O IDC acima de 1 não indica eficiência: o CR cobre 3 dos 7 integrantes até 15/11 e só as 8 h estimadas depois disso, sem as 36 h planejadas da gerência.

### 5.4 Previsão

ONT = 228 h; limite com contingência = 251 h. Premissa declarada: o desvio de custo continua (ENT = ONT ÷ IDC). Como limite inferior, vale a premissa de desvio pontual (ENT = CR + ONT − VA).

| Cenário | CR | IDC | ENT = ONT ÷ IDC | EPT = ENT − CR | VNT = ONT − ENT | IDPT = (ONT − VA) ÷ (ONT − CR) | ENT pontual |
|---|---|---|---|---|---|---|---|
| Adotado | 43,5 h | 1,11 | 204,9 h | 161,4 h | 23,1 h | 0,97 | 223,1 h |
| Adotado, CR 40,5 h | 40,5 h | 1,20 | 190,8 h | 150,3 h | 37,2 h | 0,96 | 220,1 h |
| Estrito | 43,5 h | 0,37 | 619,9 h | 576,4 h | -391,9 h | 1,15 | 255,5 h |
| Teto | 43,5 h | 1,26 | 181,0 h | 137,5 h | 47,0 h | 0,94 | 216,7 h |

Na premissa pontual e no cenário adotado, o ENT de 223,1 h fica dentro dos 251 h. Na premissa de desvio contínuo, o resultado depende do CR: com o CR parcial o ENT é subestimado, e no cenário estrito ele chega a 619,9 h, muito acima do limite. O IDPT de 0,97 (abaixo de 1) indica que, com o CR atual, o trabalho restante cabe no orçamento sem eficiência acima do planejado; como o CR é parcial, a leitura é indicativa. **Uso da contingência de 23 h:** nenhum registro de uso e nenhuma aprovação do patrocinador localizada [confirmar].

## 6. Recursos

Planejado conforme o Plano, seção 7.6. Capacidade da linha de base: 4 h por semana por pessoa (0,8 h por dia útil). De 30/11 a 11/12 restam 10 dias úteis (8 h por pessoa).

**Estimativa de Thiago:** foram atribuídas 4 h a cada dia com ao menos uma entrega no repositório (22 e 23/11), totalizando 8 h. É uma estimativa baseada em commits, não um apontamento da PSW.

| Pessoa | Disciplina | Planejado (h) | Apontado até 15/11 (h) | Estimado 16 a 29/11 (h) | Total (h) | Capacidade nominal 30/11 a 11/12 |
|---|---|---|---|---|---|---|
| Ronald | PSW | 70,3 | 11,5 | NI (sem commit no período) | 11,5 + NI | 8 h |
| Rodrigo | PSW | 57,3 | ~10 | NI (sem commit no período) | ~10 + NI | 8 h |
| Thiago | PSW | 64,3 | 14 | 8 (22 e 23/11) | 22 | 8 h |
| Davi | GPTI | 9 | NI | NI (estimativa não distribuída) | NI individual | 8 h |
| João | GPTI | 9 | NI | NI (estimativa não distribuída) | NI individual | 8 h |
| Michael | GPTI | 9 | NI | NI (estimativa não distribuída) | NI individual | 8 h |
| Vinicius | GPTI | 9 | NI | NI (estimativa não distribuída) | NI individual | 8 h |
| **Total PSW** | | 192 | 35,5 | 8 | **43,5 (parcial)** | 24 h |
| **Total GPTI** | | 36 | NI | **10 (estimativa agregada)** | **40,7 (estimativa agregada acumulada)** | 32 h |

Horas estimadas de Thiago por dia: 22/11 (`bf8689f`, `7db0225`, `ce908c6`, `11dbc92`, `4e366fa`, `0351e93`): 4 h; 23/11 (`dc0822f`, `36c64b0`): 4 h.

**Estimativa agregada de GPTI:** o grupo indicou 5 h por semana no total, sem divisão por integrante. O Plano prevê início em 03/10/2026; até 29/11 são 57 dias decorridos (57 ÷ 7 = 8,14 semanas), portanto a estimativa acumulada é **40,7 h** (5 × 57 ÷ 7). O período de 16 a 29/11 corresponde a duas semanas, ou **10 h**. Como comparação, o Plano distribui 36 h entre os quatro integrantes; a estimativa agregada fica 4,7 h acima desse total planejado. Essa projeção não é apontamento ou reconstrução de horas reais, não pode ser atribuída individualmente ou por pacote e não altera a linha de base. Permanece fora do CR, IDC e ENT; esses indicadores continuam usando somente os valores explicitados nas seções 5.2 a 5.4.

Das 192 h planejadas para os desenvolvedores, 156,5 h não têm relato de horas (192 − 35,5 h relatadas até 15/11). A diferença de 148,5 h (192 − 43,5 h) considera também as 8 h estimadas de Thiago e não deve ser lida como saldo calculado apenas com apontamentos. **Início da medição de horas:** primeira semana com relato de Ronald, 19 a 23/10; de Thiago, 19/10; de Rodrigo, NI (SR3, seção 4.2.1); todas reconstituídas. As horas de 22 e 23/11 são estimadas, não reconstituídas por relato.

## 7. Engajamento das partes interessadas

Níveis: **D** desconhecedor · **R** resistente · **N** neutro · **A** apoiador · **L** líder. Desejado conforme a estratégia do Plano (seção 10). Atual: [preencher na reunião de acompanhamento].

| Parte interessada | Estratégia (Plano) | Desejado | Evidência em 16 a 29/11 | Indício frente ao esperado | Atual |
|---|---|---|---|---|---|
| Patrocinador (Diogo Silveira Mendonça) | Gerenciar de perto | L | Decisões D1 a D5 e CHG-01 a CHG-06 sem resposta no SR3; resposta depois de 15/11: [preencher] | Abaixo | NI |
| Gerência (Davi, João, Michael, Vinicius) | Gerenciar de perto | L | Testes de aceite de 64 casos executados e retestados (relatório de testes); documentação atualizada e acesso ao repositório da PSW pedido para fazer alterações (reunião de 29/11); horas NI | Parcial: testes e documentação feitos; horas NI | NI |
| Ronald | Gerenciar de perto | A | Nenhum commit em 16 a 29/11; dono dos pacotes 1.4.2 (verificado), 1.3.5 e 1.3.6 | Abaixo | N |
| Thiago | Gerenciar de perto | A | 8 entregas em 22 e 23/11, de back-end, front-end, README e merge (seção 3.1) | Dentro | A |
| Rodrigo | Gerenciar de perto | A | Nenhum commit em 16 a 29/11; dono de 1.3.5 e 1.4.5, sem entrega em nenhum dos dois | Abaixo | N |
| Usuários finais | Informar e consultar | A | Teste com 5 usuários previsto em 1.5.2 (25/11 a 03/12): [preencher resultado] | NI | NI |
| Administrador do catálogo | Manter informado | A | UC05, UC07 e UC08 não implementados; perfil de administrador inexistente | Abaixo | NI |
| Provedores de serviço | Monitorar | N | Verificação dos links não demonstrada (T1.3.3.2) | NI | NI |
| Instituições financeiras | Monitorar | N | Só o layout `teste.csv`; sem amostras de 3 bancos (T1.3.5.4) | Abaixo | NI |

**Plano de ação para o engajamento abaixo do esperado (Ronald e Rodrigo).** Prazos propostos pela gerência; o grupo confirma.

| Ação | Quem | Responsável | Prazo |
|---|---|---|---|
| Conversa individual sobre disponibilidade até 11/12 e envio das horas apontadas desde 16/11 | Ronald e Rodrigo | Davi | 30/11 |
| Ronald confirma se conclui 1.3.6 e 1.4.6 e a correção de Q-01 | Ronald | Davi | 01/12 |
| Rodrigo informa se inicia 1.3.5 e 1.4.5; se não, a gerência leva ao patrocinador a redução (CHG-02) | Rodrigo | Davi | 01/12 |
| Cobertura entre pares para o que não avançar | Thiago | João | 02/12 |

## 8. Comunicações e riscos

### 8.1 Comunicações planejadas e evidências

| Comunicação planejada | Frequência | Ocorreu até 15/11 (SR3) | Atualização de 16 a 29/11 |
|---|---|---|---|
| Reunião da equipe | Semanal | Parcial: 0 de 5 reuniões formais; duas por chat (13 e 14/11) | Reunião em 29/11 [confirmar participantes]: conversa breve sobre o que foi feito; foi respondido que o software estava pronto; testes de aceite feitos; documentação atualizada; membros da gerência pediram acesso ao repositório da PSW para fazer alterações |
| Revisão do cronograma e do caminho crítico | Semanal | Não | Não registrada na reunião de 29/11 [confirmar] |
| Atualização do GitHub | Contínua | Parcial | 8 entregas em 22 e 23/11 (seção 3.1); nenhuma entrega de 16 a 21/11 e de 24 a 29/11 no desenvolvimento |
| Relatório de status ao patrocinador | Marcos 1, 2 e 3 | Parcial | [preencher: envio e data] |
| Demonstração do sistema | Marco 2 (17/11) e Marco 3 (11/12) | Ainda não | [preencher] |
| Validação com usuários | Uma vez, em 1.5.2 | Ainda não | [preencher] |
| Pedido de mudança | Sob demanda | Parcial: CHG-01 a CHG-06, sem decisão | [preencher] |
| Alerta de risco ao patrocinador | Imediato | NI | [preencher] |

**Mensagem enviada e recebida.** [preencher: pelo menos uma mensagem do período, com canal, dono, data e se a parte certa recebeu].

### 8.2 Riscos

«Atingido» considera o gatilho do Plano e as evidências do repositório e dos testes. Risco ocorrido vira questão, com dono e prazo.

| ID | Risco | Gatilho atingido? | Resposta e evidência | Eficaz? | Questão ligada |
|---|---|---|---|---|---|
| R1 | Layouts de CSV e leitor de extratos (1.3.5 e 1.4.5) | **Sim e ocorreu:** `.txt` aceito, CSV incompatível «Analisado» (T1.3.5.2); sem endpoint (T1.4.5.1 a .3); sem amostras de 3 bancos (T1.3.5.4) | Mitigar com 3 layouts: nenhum commit do período trata do leitor. Contingência do R1 (até 8 h): uso registrado [confirmar] | Não | Q-07, Q-09, Q-23 |
| R2 | Capacidade: 192 h para 108 h | Sim: restam até 63,6 h no caminho crítico contra 24 h de capacidade até 11/12 | Escalado ao patrocinador (D4); sem decisão | Não | Q-16 |
| R3 | Ausência de integrante deixa módulo sem dono | **Sim:** Ronald e Rodrigo sem commit em 16 a 29/11 | Cobertura entre pares: Thiago entregou 8 itens de back-end, front-end, README e merge; 1.3.5, 1.4.5, 1.3.6 e 1.4.6 não avançaram | Parcial | Q-23 |
| R4 | Back-end real exigido tarde | **Sim e ocorreu:** o back-end real (Express, Prisma e PostgreSQL) é a base do front-end; o banco simulado foi removido (`11dbc92`) | Evitar (decidir D1): sem decisão registrada. 1.4.2 verificado em 6 de 6 testes sobre ele | Não | CHG-06 |
| R5 | Dados financeiros pessoais | Não registrado | Extratos sintéticos (`teste.csv`) | NI | — |
| R6 | Pendências de escopo e mudança de requisitos | **Sim:** UC pendentes sem decisão; alinhamento da especificação de importação (`0351e93`) | Controle de mudanças: CHG sem decisão | Parcial | CHG-01 a CHG-06 |
| R7 | Integração tardia e incompatibilidades | **Sim** | Integração: `develop` integrada em `main` (`36c64b0`, 23/11); T1.6.1.2 passou | **Sim** | Q-21 (encerrada) |
| R8 | Falha de comunicação ou baixa participação | **Sim** (SR3); depois de 15/11: reunião em 29/11 [confirmar participantes] | Reunião de acompanhamento feita em 29/11, com ata a anexar; alerta ao patrocinador: [preencher] | Parcial | Q-24 |
| R9 | Link de cancelamento inválido | Ainda não: T1.3.3.2 não testável | — | — | Q-02 |
| R10 | `develop` e `main` em conflito | **Sim** | `36c64b0` (merge da `develop` na `main`, 23/11); T1.6.1.2 passou | **Sim** | Q-21 |
| R11 | Relatos de horas tardios; CR e VA pouco confiáveis | **Sim:** as horas de 22 e 23/11 são estimadas e as de Ronald, Rodrigo e gerência depois de 15/11 são NI | Relato padronizado: [preencher] | Não | Q-16, Q-25 |

**Quantos riscos tiveram o gatilho atingido:** 9 dos 12 registrados (R1 a R4, R6 a R8, R10 e R11). R5 e O1 estão NI e R9 ainda não ocorreu. R7 e R10 foram resolvidos pelo merge de 23/11. **Reserva de contingência (23 h):** uso registrado de 0 h [confirmar]; nenhum risco teve aprovação do patrocinador para usá-la.

