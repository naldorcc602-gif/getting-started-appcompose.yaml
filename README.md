[README.md](https://github.com/user-attachments/files/30377479/README.md)
# CRM — Sistema de Gestão de Relacionamento com Clientes

Sistema CRM full-stack pronto para produção: gestão de contatos, leads, pipeline de vendas (Kanban), tarefas, calendário e relatórios, com autenticação multiusuário e controle de acesso por papel (RBAC).

## Stack técnica

| Camada     | Tecnologia |
|------------|------------|
| Backend    | Node.js 20 + TypeScript + Express + Drizzle ORM |
| Banco      | PostgreSQL 16 |
| Frontend   | React 18 + TypeScript + Vite + Tailwind CSS |
| Autenticação | JWT (access token 15min) + refresh token opaco rotativo |
| Testes     | Jest + Supertest (26 testes, unitários + integração) |
| Deploy     | Docker multi-stage + Docker Compose + Nginx |

## Arquitetura

```
crm/
├── backend/            API REST (porta 4000)
│   └── src/
│       ├── config/      validação de variáveis de ambiente (Zod)
│       ├── db/          schema Drizzle, client, migrations, seed
│       ├── middleware/  auth, RBAC, rate limit, validação, erros
│       └── modules/     auth, users, companies, contacts, leads,
│                        pipelines, deals, tasks, dashboard
│                        (cada módulo: schema.ts / service.ts /
│                         controller.ts / routes.ts)
└── frontend/           SPA (porta 5173 em dev / 8080 via Docker)
    └── src/
        ├── api/          cliente HTTP + funções por domínio
        ├── context/      AuthContext, ToastContext
        ├── components/   componentes reutilizáveis
        ├── layouts/      layout com navegação lateral
        └── pages/        Login, Dashboard, Pipeline, Leads,
                           Contatos, Tarefas, Calendário, Usuários
```

### Decisões de design relevantes

- **RBAC por papel + ownership**: três papéis (`ADMIN`, `MANAGER`, `AGENT`). Vendedores (`AGENT`) só acessam os próprios registros; gerentes e administradores têm visão completa. Aplicado tanto no backend (fonte da verdade) quanto refletido na UI.
- **Refresh token rotativo**: cada uso do refresh token o invalida e emite um novo par, mitigando repetição de token roubado. Tokens são opacos (não JWT) e armazenados como hash no banco — o valor em texto puro nunca é persistido.
- **Conversão de lead → negócio em transação**: a rota `POST /leads/:id/convert` cria o `deal` e atualiza o `lead` atomicamente (`db.transaction`), evitando estados inconsistentes.
- **Pool de conexões dimensionado para concorrência**: 20 conexões por instância do backend, com orientação de escalonamento horizontal via múltiplas réplicas atrás de um load balancer — necessário para o requisito de centenas de usuários simultâneos.
- **Índices em todas as colunas de filtro/ordenação frequente** (owner, status, datas, chaves estrangeiras).
- **Rate limiting** diferenciado: geral (300 req/15min) e reforçado para rotas de autenticação (10 req/15min) contra força bruta.
- **Nginx como proxy reverso** em produção: serve os arquivos estáticos do frontend e repassa `/api/*` ao backend no mesmo domínio, eliminando problemas de CORS em produção.

## Como rodar localmente (sem Docker)

Pré-requisitos: Node.js 20+, PostgreSQL 16+.

```bash
# 1. Banco de dados
createdb crm_dev

# 2. Backend
cd backend
cp .env.example .env        # ajuste DATABASE_URL se necessário
npm install
npm run db:migrate          # aplica as migrations (Drizzle)
npm run db:seed             # cria usuários de demonstração e dados de exemplo
npm run dev                 # http://localhost:4000

# 3. Frontend (em outro terminal)
cd frontend
npm install
npm run dev                 # http://localhost:5173
```

### Credenciais de demonstração (criadas pelo seed)

| Papel | E-mail | Senha |
|-------|--------|-------|
| Administrador | admin@crm.local | Admin@12345 |
| Gerente | manager@crm.local | Manager@12345 |
| Vendedor | agent@crm.local | Agent@12345 |

**Altere essas senhas imediatamente em qualquer ambiente real.**

## Como rodar com Docker Compose (produção)

```bash
cp .env.example .env    # defina POSTGRES_PASSWORD, JWT_ACCESS_SECRET, JWT_REFRESH_SECRET
docker compose up -d --build
```

- Frontend: `http://localhost:8080`
- API: `http://localhost:8080/api/v1` (via proxy Nginx) ou `http://localhost:4000` direto
- As migrations são aplicadas automaticamente na inicialização do container do backend (`docker-entrypoint.sh`)
- Rode o seed manualmente na primeira subida, se desejar dados de exemplo: `docker compose exec backend node dist/db/seed.js`

## CI/CD

Pipeline configurado em `.github/workflows/ci.yml`, disparado em push/PR para `main`/`develop`:

1. **Backend**: lint → aplica migrations em Postgres efêmero → testes → build
2. **Frontend**: lint → type-check + build
3. **Docker**: valida que as duas imagens (`backend/Dockerfile`, `frontend/Dockerfile`) buildam com sucesso

Para usar, basta hospedar o repositório no GitHub — o workflow já está pronto, sem configuração adicional além de secrets do repositório se você quiser adicionar um job de deploy automático depois.

## Testes

```bash
cd backend
npm test              # 26 testes (unitários + integração com banco real)
npm run build          # valida a compilação TypeScript
npm run lint            # ESLint
```

Os testes de integração usam um banco `crm_test` dedicado (ver `tests/setupEnv.ts`) e limpam todas as tabelas entre casos (`tests/helpers/testDb.ts`), sem mocks no acesso a dados — validam o comportamento real do RBAC, das transações e das regras de negócio.

## Segurança implementada

- Senhas com hash bcrypt (nunca armazenadas em texto puro)
- Refresh tokens rotativos e revogáveis, hash SHA-256 no banco
- Helmet (CSP, HSTS, X-Frame-Options, etc.)
- Rate limiting geral e reforçado em rotas de autenticação
- Validação estrita de entrada com Zod em todas as rotas (schema + tipo)
- RBAC aplicado no backend em cada service (não apenas na UI)
- Usuário não-root nos containers Docker
- CORS restrito à origem configurada
- Mensagens de erro genéricas em login (não revelam se o e-mail existe)
- Logs estruturados com redação automática de dados sensíveis (senhas, tokens, autorização)

## Limitações conhecidas e próximos passos recomendados

Este é um sistema funcional e testado, mas alguns itens ficam como recomendação para um go-live formal em escala maior:

- **Observabilidade**: adicionar APM (ex. OpenTelemetry) e agregação de logs centralizada (ex. Loki/ELK) além do logger estruturado já presente.
- **Backups automatizados** do PostgreSQL e plano de disaster recovery.
- **2FA** para contas administrativas.
- **Testes E2E de navegador** (Playwright/Cypress) cobrindo os fluxos de UI — hoje a cobertura de testes automatizados está no backend (API); o frontend foi validado manualmente via build e integração HTTP real.
- **Paginação por cursor** em vez de offset para as listagens, caso o volume de registros cresça muito (a paginação atual por página é adequada para a escala inicial).
