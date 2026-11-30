# API de academias e check-ins

API REST de estudo para cadastro de usuários e academias e controle de check-ins. O foco é separar as regras de negócio da camada HTTP e da persistência, de modo que os casos de uso possam ser testados em memória.

## Recursos

- Cadastro e autenticação de usuários, perfil e renovação de sessão.
- Cadastro, busca por nome e busca por proximidade de academias.
- Registro e validação de check-ins, histórico do usuário e métricas.

## Stack e estrutura

**TypeScript, Fastify, Zod, Prisma, PostgreSQL e Vitest.** As rotas e middlewares estão em [src/http/](src/http/), as regras em [src/use-cases/](src/use-cases/) e os contratos e adaptadores em [src/repositories/](src/repositories/).

## Executar localmente

Use Node.js 22 LTS, npm e PostgreSQL. O arquivo [docker-compose.yml](docker-compose.yml) define um banco local. Preencha `DATABASE_URL` e adicione um `JWT_SECRET` próprio no `.env` antes de iniciar.

```bash
npm ci
cp .env-example .env
docker compose up -d
npx prisma migrate dev
npx prisma generate
npm run start:dev
```

## Testes

```bash
npm test
npm run test:e2e
```

Os testes unitários usam repositórios em memória. Para os testes de integração, disponibilize o PostgreSQL configurado no ambiente de teste. Consulte os [scripts do projeto](package.json) para execução em modo watch e cobertura.
