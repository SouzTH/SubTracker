# AV2 de GPTI

Repositório: https://github.com/SouzTH/SubTracker

A nota abaixo soma os três relatórios e o termo de encerramento. A nota é do grupo.

O Teams trouxe dois links. O termo está em `documentacao/GPTI/Termo de encerramento.md`. O segundo link apontava `documentacao/GPTI/Status_Report_Final3.md`. Em 07/12, às 18:13, esse conteúdo passou a ocupar o arquivo `Status_Report_3.md`. O relatório de 16/11, que recebe os 19 pontos abaixo, está no commit `71e04759`.

| Aluno | Nota |
| --- | ---: |
| Davi Luiz Rodrigues da Conceição | 67/100 |
| Michael Patrick Ferreira da Silva Borba | 67/100 |
| João Henrique Lima Gualberto | 67/100 |
| Vinicius da Silva Mendes | 67/100 |

| Relatório | Arquivo | Nota |
| --- | --- | ---: |
| Status Report 1 | `documentacao/GPTI/Status_Report_1.md` | 22/25 |
| Status Report 2 | `documentacao/GPTI/Status_Report_2.md` | 16/25 |
| Status Report 3 | `documentacao/GPTI/Status_Report_3.md` no commit `71e04759` | 19/25 |
| Termo de encerramento | `documentacao/GPTI/Termo de encerramento.md` | 10/25 |

## Status Report 1 — 22/25

**O que custou pontos.** Os 3 pontos perdidos são do escopo do marco 1. O que o relatório conta como resultado precisa estar ligado a uma execução registrada, e aqui o próprio texto mostra lacunas. A seção 1 diz que parte da bateria foi executada pelo GitHub Copilot. O roteiro diz que a máquina, as versões do ambiente e as credenciais usadas "permanecem NI". O commit ou a tag testada não foi identificado (Q-13). No fim, as pendências 2 e 3 registram divergências nos itens 4, 5, 6, 11 e 12 que não foram conciliadas, e uma lista de itens "apontados para reprodução" sem reteste. Para ficar certo, o grupo roda cada item do questionário numa máquina identificada, anota o commit testado e guarda a evidência de cada resultado. Quando houver divergência, o item é repetido antes de virar conclusão.

**O que ficou bom.** A recomendação por pacote ("aceitar o pacote 1.3.1 e não aceitar os pacotes 1.3.2 a 1.3.6") vem amarrada a fatos e ao critério do Dicionário. Vocês também registraram como acréscimo o que estava fora da EAP ("Confirmar Pagamento", CHG-04) em vez de contar como entregue. A matriz RQ01–RQ08 fica só no marco 1 e não fecha nenhum requisito antes da hora.

**Para melhorar.** Algumas questões ficaram com "responsável a nomear" (Q-05, Q-13, Q-14). Uma questão sem nome tende a ficar sem dono. Coloquem uma pessoa, mesmo que provisória, e troquem depois se for o caso.

## Status Report 2 — 16/25

**O que custou pontos.** São 4 pontos de escopo, 4 de prazo, 4 de custo, 2 de recursos e 2 de decisão.

- **Prazo (2 pontos).** O cronograma da seção 5 tem as colunas pedidas, mas só o 1.4.1 tem início real. As outras datas reais e toda a duração restante estão NI. Não há semáforo por atividade, só "Situação", e a data prevista do marco ficou NI (seção 6). Para ficar certo, cada atividade recebe as datas reais tiradas dos commits e a duração restante. O vermelho vem com o motivo, e a data do marco sai do caminho crítico atualizado.
- **Custo (5 pontos).** A estrutura está certa: tabela por atividade, regra 20/80 escrita, totais com origem e fórmulas de VPr, VC, IDP, IDC, ENT e EPT. Faltou fechar a conta. O esforço restante está NI em todas as atividades, menos o 1.3.1. As horas anteriores ao início da medição ficaram NI, quando podiam entrar como o planejado, desde que isso fosse dito no texto. IDP e IDC foram declarados "não calculados", e ENT e EPT ficaram sem valor. A regra de vocês também não foi aplicada ao 1.4.1: ele tem início real em 19/10 no cronograma, e pela regra 20/80 já valia 2 h de VA (20% de 10 h). Na tabela de VA ele aparece como NI.
- **Recursos (1 ponto).** A seção 10 traz as horas por pessoa, separadas em desenvolvimento e gerência, e a capacidade nominal. Mas a pergunta central ficou sem resposta ("Não é possível responder", seção 3, pergunta 3), e as horas da gerência estão NI. Para ficar certo, comparem o restante estimado com a capacidade e digam se cabe.
- **Decisão (1 ponto).** Q-16 a Q-19 têm dono, data e impacto, e a seção 12 tem responsável e prazo. Faltaram as opções de cada decisão e o efeito em horas. "Decidir CHG-03 a CHG-05" aparece sem alternativas.

**O que ficou bom.** O relatório é honesto sobre o que não sabe: marca NI em vez de inventar número e explica por que cada índice não foi calculado. A seção 7 separa as 14 h sem atividade confirmada e mostra que, se forem do 1.4.1, já passam das 10 h planejadas.

**Para melhorar.** O 1.4.1 ficou com "Critério do Dicionário não verificado", mesmo com o código no repositório. Quando o código existe, vale conferir o critério na hora em vez de deixar para o próximo relatório. O SR2 também cita o Plano v4.0, e o Plano na `main` está na versão 3.1. Mantenham a referência da linha de base igual em todos os documentos.

## Status Report 3 — 19/25

A nota é do arquivo no commit `71e04759`, com data de status 16/11/2026. São 7 pontos de escopo, prazo e custo, 6 de partes interessadas, 6 de comunicações e 0 de riscos.

**O que custou pontos.** Os 6 pontos de riscos. Na tabela da seção 8, a coluna "Resposta aplicada" registra quase sempre "sem evidência de execução" ou "não decidida", e a coluna "Eficaz?" diz "Não" na maior parte das linhas. A resposta ao R8 ("reunião de 17/11 e alerta ao patrocinador") era futura na data de status. O R5 tem "Extratos sintéticos" com eficácia NI, e o R6 só registra CHG sem decisão. A reserva aparece como "uso registrado de 0 h", sem ligação com nenhum evento.

A revisão de 07/12 às 18:09 (commit `b1ce4ee`) reescreveu essa tabela com colunas de resposta executada e efeito observado. Mesmo assim, a maior parte das linhas continua dizendo "Nenhuma execução comprovada", "Resposta não demonstrada" ou "Resposta ainda não executada", por isso a nota de riscos não muda. Uma resposta executada com efeito tem três partes: o que foi feito, por quem e quando, com prova; e o que mudou no risco por causa disso. Por exemplo, para o R3: "em DD/MM, Ronald assumiu o leitor de CSV do 1.4.5 (commit X); o pacote saiu de zero commits para três testes aprovados". "Organizar cobertura entre pares" ou "Escalar" sozinhos são plano, não resposta.

**O que ficou bom.** As seções 3 e 4 medem participação com dados: commits por pessoa e por semana, a gerência sem commit depois de 19/10, e as reuniões previstas contra as realizadas (0 de 6). A seção 9 trata o backend real como mudança não aprovada (CHG-06), com o impacto em horas. A seção 11 pede decisões ao patrocinador com opções e o efeito de cada uma.

**Para melhorar.** O engajamento deve ser individual, inclusive para cada integrante da gerência, com o nível atual preenchido e a prova de que o plano de ação foi executado. Aqui a coluna "Atual" da matriz está NI para todos, e as ações da seção 3.5 são todas para depois de 16/11. Em riscos, informem a reserva consumida e a restante, o risco que a consumiu e uma situação geral de risco do projeto. Confiram também as contas da seção 7: o 1.1.2 aparece como "10,51 (26 × 28 ÷ 47)", mas essa conta dá 15,49. As mensagens do Teams ficaram como "prints a anexar". Anexem a mensagem, com data e destinatário.

## Termo de encerramento — 10/25

O arquivo está em `documentacao/GPTI/Termo de encerramento.md`, na `main`, commit `d4df12a3`. As duas portas passam. A seção 9 tem lições aprendidas. A seção 11, sob "Decisão do patrocinador", tem a coluna "Assinatura (manual ou eletrônica)" na linha "Patrocinador | Diogo Silveira Mendonça", em branco. Essa coluna entrou na revisão de 07/12 às 18:09 (commit `b1ce4ee`).

São 3 pontos do termo de abertura, 3 das seis áreas, 1 do que ficou de fora, 2 de desempenho e arquivo e 1 de lições.

**O que custou pontos.**

- **Termo de abertura (2 pontos).** As seções 3 e 4 dão o resultado por pacote e por requisito, mas não retomam os critérios de sucesso do Termo de Abertura (seção 4 dele) um a um. Também não dizem por que cada um foi ou não cumprido. Exemplos são "integração entre frontend, backend e banco concluída" e "riscos monitorados e tratados adequadamente".
- **Seis áreas (3 pontos).** Escopo, qualidade (64 testes) e custo (horas da seção 6) aparecem. Tempo e comunicações não têm revisão do que foi entregue nem da causa (1 ponto). Nenhum risco é encerrado no termo, e os riscos abertos no SR3 não aparecem (2 pontos).
- **O que ficou de fora (3 pontos).** A seção 7 lista onze itens "fora de um encerramento integral". Nenhum saiu por solicitação de mudança aprovada, e o termo não os cancela registrando a condição e a causa.
- **Desempenho e arquivo (3 pontos).** A seção 6 compara as horas previstas com as relatadas, mas a conta é parcial e o termo não explica a causa do desvio. Os documentos vivos (Plano, EAP, Dicionário, relatórios) são citados por nome, sem link e sem o estado final de cada um.
- **Lições (4 pontos).** A seção 9 tem quatro parágrafos: cobertura entre colegas, documentar na hora, falar com quem está fora do grupo e proatividade. Falta o fato concreto, com data, pessoa ou evento, e a causa. A primeira lição, de cobertura entre pares, também não bate com o SR3, que registra "sem evidência de cobertura entre pares" e 0 de 6 reuniões. Uma lição que ensina diz o que aconteceu, por que aconteceu e o que vocês fariam diferente.

**O que ficou bom.** A seção 6 separa hora relatada de hora estimada e não soma as 40,7 h estimadas de GPTI ao custo real. A seção 11 deixa claro que o encerramento formal depende da decisão e da assinatura do patrocinador.

**Para melhorar.** A seção 6.2 registra uma "linha de base agregada adotada pela revisão atual" de 138 h + 14 h, e o Plano v3.1 faz o mesmo. A linha de base só muda com solicitação de mudança aprovada. Sem ela, o termo mede contra a linha de base original e registra a nova proposta como pedido pendente.
