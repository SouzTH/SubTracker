# AV2 de PSW — SubTracker

Repositório `SouzTH/SubTracker`, branch `main`, commit `d4df12a3`.

A nota do produto é a do grupo. Quem não tem commit em código da aplicação de 07/10 até 08/12 às 18:30 recebe 60% dessa nota.

| Aluno | Nota |
| --- | ---: |
| Thiago Souza da Silva | 100 |
| Ronald Teixeira de Assis | 100 |
| Rodrigo Americo Nascimento D'Icarahy | 100 |
| Matheus Jasbick Conceicao Machado | 0 |

## Nota do produto: 100/100

| Bloco | Pontos |
| --- | ---: |
| API e persistência | 25 / 25 |
| Validação | 15 / 15 |
| JWT | 30 / 30 |
| Acesso ao dado | 30 / 30 |

## API e persistência — 25

| Item | Pontos | Arquivo | O que foi visto |
| --- | ---: | --- | --- |
| Express no lugar do json-server | 8 / 8 | `backend/src/app.ts`, `backend/src/routes/` | Rotas de autenticação, assinaturas e metas |
| Dado continua após reiniciar | 12 / 12 | `backend/prisma/schema.prisma`, `backend/src/repositories/prisma/` | Prisma com PostgreSQL |
| Frontend chama a API | 5 / 5 | `frontend/src/lib/api.ts` | Todas as telas usam esta API |

## Validação — 15

| Item | Pontos | Arquivo | O que foi visto |
| --- | ---: | --- | --- |
| Zod no front | 5 / 5 | `pages/Login/`, `screens/Profile.tsx`, `screens/AddSubscription.tsx`, `screens/EditSubscription.tsx` | Formulários com `zodResolver` |
| Zod no back, mesmo contrato | 7 / 7 | `shared/src/`, `backend/src/controllers/` | A API valida com o pacote `shared` |
| Erro volta na resposta | 3 / 3 | `backend/src/middleware/errorHandler.ts` | 400 com campo e mensagem |

## JWT — 30

| Item | Pontos | Arquivo | O que foi visto |
| --- | ---: | --- | --- |
| Telas e rotas de login e registro | 8 / 8 | `pages/Login/Login.tsx`, `Cadastro.tsx`, `routes/auth.routes.ts` | Presentes e funcionando |
| Senha com hash | 6 / 6 | `controllers/auth.controller.ts` | bcrypt; no banco, `$2a$10$…` |
| Token devolvido, reenviado e apagado ao sair | 8 / 8 | `lib/passport.ts`, `frontend/src/lib/api.ts` | Passport JWT; sair limpa o armazenamento |
| Renovação | 8 / 8 | `controllers/auth.controller.ts`, `lib/refreshCookie.ts` | Cookie `httpOnly`, sessão no banco, troca a cada uso |

## Acesso ao dado — 30

Há um perfil só, então os 5 pontos de perfil entram na conferência do dono.

| Item | Pontos | Arquivo | O que foi visto |
| --- | ---: | --- | --- |
| Dono sai do token, lista filtrada | 10 / 10 | `PrismaSubscriptionRepository.ts`, `PrismaBudgetRepository.ts` | `userId` vem de `req.userId` |
| Sem token, 401 | 5 / 5 | `middleware/auth.ts` | Todas as rotas protegidas |
| Recurso de outra pessoa | 10 / 10 | `PrismaSubscriptionRepository.ts` | 403 em ler, editar e excluir |
| Conferência do dono | 5 / 5 | idem | Dono enviado no corpo ou na URL é ignorado |

## O que foi executado

Ambiente: PostgreSQL 16 em Docker, API e frontend em contêineres Node 20. Dados de teste, sem envio de e-mail.

| Execução | Resultado |
| --- | --- |
| `npm ci` e `prisma migrate deploy` | Quatro migrações aplicadas |
| `npm run build` no frontend | Compilou |
| Cadastro de dois usuários | 201 nos dois; e-mail repetido, 409 |
| Login dos dois | 200; senha errada, 401 |
| Renovação | 200 com token novo; reuso do cookie anterior, 401 |
| Token com validade de 20 s | Vencido, 401; após renovar, 200 |
| Renovação pela tela | `POST /subscriptions` 401, `refresh` 200, `POST` 201, sem sair da tela |
| Reinício da API | Assinatura e meta continuaram; login e renovação, 200 |
| Segundo usuário: listar | Lista vazia |
| Segundo usuário: GET, PATCH e DELETE do recurso do primeiro | 403, 403, 403; o registro ficou intacto |
| `userId` do outro no POST, no PATCH e na URL | Ignorado |
| Nove rotas protegidas sem token; token falso | 401 |
| Entradas inválidas em registro, assinatura, metas e perfil | 400 com os campos |
| Tela: cadastro, nova assinatura, pagar, pausar, editar, excluir, metas | Funcionaram |
| Tela: sair | Armazenamento vazio, renovação 401, `/painel` volta ao login |
| Tela: redefinir senha e entrar com a nova | Funcionou, com token de teste inserido no banco; o envio do e-mail não foi testado |
| Tela: duplo clique em "Salvar assinatura" | Um registro |
| Tela: dois cliques em "Confirmar e Monitorar" (importação) | Sem intervalo (automatizado), dois registros; com 80 ms, um |

## Observações

- `frontend/src/screens/ImportStatement.tsx`: o botão só se desabilita após a tela atualizar. A duplicação não ocorreu com intervalo de duplo clique comum.
- A API aceita dois `POST /subscriptions` iguais e grava os dois.
- `frontend/src/schemas/`: assinatura e recuperação de senha têm cópia local dos schemas. As regras de campo hoje são iguais às de `shared/`, mas podem divergir.
- `shared/src/subscription.ts`: `nextCharge` aceita qualquer texto numa requisição direta (`"amanha"` foi gravado).
- JSON malformado no corpo responde 500 em vez de 400.
- `frontend/src/App.tsx`: depois de renovar, `ProtectedRoute` regrava o token antigo. A sessão se recupera com uma segunda renovação.
