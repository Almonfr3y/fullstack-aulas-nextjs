# Aulas de Fullstack — API com Next.js e Prisma

Código desenvolvido acompanhando as aulas de Desenvolvimento Fullstack (UVV), passo a passo. A versão completa do projeto está em [Projeto_Fullstack](https://github.com/Almonfr3y/Projeto_Fullstack).

| Etapa | O que foi feito |
| --- | --- |
| Setup | Next.js, Prisma e PostgreSQL no Docker |
| Rotas | `GET`/`POST` de categorias e fornecedores |
| Validação | Zod, tratamento de erros centralizado e middleware de log |
| Autenticação | Registro, login e logout com JWT em cookie httpOnly e autorização por papel (role) |

**Stack:** Next.js 16 · Prisma 7 · PostgreSQL 16 · Zod · jose · bcryptjs

## Como rodar

```bash
docker compose up -d
# crie um .env com DATABASE_URL e JWT_SECRET
npm install
npx prisma migrate dev
npm run dev
```
