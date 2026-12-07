<div align="center">

# 🔐 Keyora

**Gestão de segredos self-hosted. Segura, auditável e simples para developers.**

Guarda credenciais, chaves de API e configuração sensível num único sítio, cifradas com envelope encryption, e entrega-as à tua aplicação no arranque, sem ficheiros `.env` espalhados pelas máquinas.

![Keyora em acção](Keyora_%20Secure%20Secrets,%20Simplified%20Development.gif)

[Funcionalidades](#-funcionalidades) · [Arquitectura](#-arquitectura) · [Início rápido](#-início-rápido) · [CLI](#-keyora-cli) · [Segurança](#-segurança) · [Contribuir](#-contribuir)

</div>

---

## 📌 O que é a Keyora?

A Keyora é uma plataforma open source de **gestão de segredos** composta por três peças que partilham o mesmo contrato OpenAPI:

| Componente | Pasta | O que faz | Stack |
| --- | --- | --- | --- |
| **Keyora API** | [`keyora-api/`](keyora-api) | Backend que guarda, cifra, versiona e autoriza o acesso aos segredos. Fonte de verdade para permissões e auditoria. | NestJS 11, TypeORM, PostgreSQL 17, Redis 7.4, BullMQ |
| **Keyora Web** | [`keyora-web/`](keyora-web) | Consola de administração e portal público. Inclui um gateway que gere as sessões do browser. | React 19, TanStack Start/Router/Query, Tailwind 4, Radix UI |
| **Keyora CLI** | [`keyora-cli/`](keyora-cli) | Comando `keyora`. Autentica-se, obtém os segredos autorizados e arranca a tua aplicação com eles como variáveis de ambiente. | Node.js, Commander, Zod, Undici, keyring do sistema |

O fluxo típico:

```sh
keyora login                 # autentica-te pelo teu IdP (OIDC + PKCE)
keyora init                  # escolhe organização, projecto e ambiente
keyora run -- npm run dev    # a app arranca com os segredos já injectados
```

Funciona com qualquer linguagem que leia variáveis de ambiente: Node.js, Python, Go, Java, .NET, PHP e outras.

---

## ✨ Funcionalidades

### Segredos
- Organizações → projectos → ambientes → segredos, com **isolamento multi-tenant**.
- **Versionamento** completo, histórico e restauro de versões anteriores (o restauro cria uma nova versão).
- **Importação** de ficheiros `.env`, **comparação** entre ambientes, **promoção** de segredos (ex.: `STAGING` → `PROD`) e eliminação em lote.
- **Revelação controlada** na consola: exige confirmação, é auditada e fecha automaticamente ao fim de 30 segundos.

### Criptografia
- **Envelope encryption**: cada ambiente tem a sua DEK (AES-256-GCM), protegida por uma KEK externa.
- **Fornecedores de chave**: `local` (desenvolvimento), **AWS KMS** (produção) e **OpenBao Transit** (em desenvolvimento).
- **AAD** por recurso: cada valor está ligado à organização, projecto, ambiente, segredo, versão e DEK, por isso um valor cifrado não pode ser trocado de sítio.
- **Rotação** de DEK com reencriptação de todo o histórico em background e **rewrap** para mudar de KEK.

### Identidade e acesso
- Login **OIDC** com PKCE S256 e **Device Authorization**. Funciona com Keycloak, Entra ID, Google Workspace ou outro IdP compatível. O MFA fica a cargo do IdP.
- **RBAC** com papéis predefinidos e **políticas contextuais** (DENY prevalece sobre ALLOW).
- **Machine identities** e **service accounts** para CI/CD e workloads (tokens OIDC de workload ou credenciais bootstrap temporárias).
- **Acesso just-in-time**: pedidos de acesso temporário com aprovação, rejeição e revogação.
- Equipas, membros de projecto e gestão de sessões, com revogação.

### Observabilidade e auditoria
- **Auditoria** append-only em PostgreSQL, gravada na mesma transacção da operação, com exportação assíncrona para Elasticsearch.
- Eventos de segurança, dashboard de actividade e notificações.
- Métricas Prometheus (`/api/v1/metrics`), traces OpenTelemetry e logs estruturados com Pino.

### Papéis predefinidos

| Papel | Resumo |
| --- | --- |
| `ORGANIZATION_OWNER` | Todas as permissões, incluindo ler valores |
| `ORGANIZATION_ADMIN` | Todas as permissões excepto `secrets.value.read` |
| `SECURITY_ADMIN` | Chaves, rotação, políticas, identidades, auditoria e aprovações |
| `PROJECT_ADMIN` | Gestão de projectos, ambientes e segredos, e aprovação de acessos |
| `DEVOPS` | Gestão de projectos, ambientes e segredos |
| `DEVELOPER` | Leitura de metadados, leitura em runtime (via CLI) e pedidos de acesso |
| `AUDITOR` | Leitura de metadados e auditoria |
| `READ_ONLY` | Leitura de metadados |

> Um `DEVELOPER` pode **correr** a aplicação com os segredos através de `keyora run`, mas não vê os valores na consola.

---

## 🏗 Arquitectura

```mermaid
flowchart LR
    Browser[Browser] -->|HTTPS + cookie de sessão| Nginx
    CLI[Keyora CLI] -->|HTTPS + Bearer| Nginx
    Nginx -->|Portal e consola| Web[Keyora Web<br/>TanStack Start]
    Nginx -->|/web-api e /oidc/callback| Gateway[Gateway Web]
    Nginx -->|/api/v1| API[Keyora API<br/>NestJS]
    Gateway -->|REST + Bearer da sessão| API
    Gateway -->|Sessões cifradas AES-256-GCM| Redis[(Redis)]
    API --> PG[(PostgreSQL)]
    API --> KMS[AWS KMS / OpenBao / local]
    API --> Redis
    API -->|BullMQ: rotação, outbox| Jobs[Workers]
    Jobs --> ES[(Elasticsearch)]
    Browser -->|Login + MFA| IdP[Fornecedor OIDC]
    API -->|Code exchange + JWKS| IdP
```

### Keyora API: arquitectura hexagonal

```
keyora-api/src/
├── main.ts / app.module.ts      # composição NestJS
├── config/                      # leitura de configuração (suporta *_FILE para secret mounts)
├── database/                    # entidades, data source e migrations TypeORM explícitas
├── shared/
│   ├── domain/                  # modelo, papéis e permissões
│   ├── application/ports/       # portas de persistência e cache
│   ├── infrastructure/          # unit of work TypeORM, Redis, observabilidade
│   └── presentation/http/       # guard de segurança, DTOs, OpenAPI
└── modules/                     # um módulo por domínio
    ├── auth, sessions, users, organizations, teams, roles, permissions, policies
    ├── projects, environments, secrets, secret-versions, runtime
    ├── encryption, key-management, key-providers, jobs
    ├── machine-identities, service-accounts, access-requests, approvals
    └── audit, security, dashboard, notifications, integrations, settings, health
```

Cada módulo segue a separação `domain → application (casos de uso + ports) → infrastructure (adapters) → presentation (controllers HTTP)`. Os controllers só delegam em casos de uso.

### Modelo criptográfico (resumo)

```
Segredo (texto)  ──AES-256-GCM + AAD──▶  ciphertext + IV + tag   (PostgreSQL)
        DEK (por ambiente, versionada)  ──wrap──▶  envelope       (PostgreSQL)
        KEK (AWS KMS / OpenBao / local) ──────────────────────────  (fora da base)
```

- IV de 96 bits gerado por um contador PostgreSQL (prefixo fixo + contador de 64 bits), sem reutilização de nonce.
- Contexto KMS com organização, projecto, ambiente e versão da chave.
- Uma DEK nova recebe as escritas novas antes de a migração do histórico começar.

Detalhes completos em [`keyora-api/docs/ARCHITECTURE.md`](keyora-api/docs/ARCHITECTURE.md).

---

## 🚀 Início rápido

### Pré-requisitos

- **Node.js 24 LTS** (mínimo 22.12)
- **Docker** e **Docker Compose** (com suporte a `!reset`/`!override` para o ambiente Keycloak)
- **OpenSSL**
- Linux ou macOS para os scripts de desenvolvimento

### 1. Clonar o repositório com os submódulos

A API, a Web e o CLI são submódulos Git. Os scripts esperam as três pastas lado a lado, que é exactamente como ficam depois de clonar:

```sh
git clone --recurse-submodules https://github.com/isaacisvaldo/keyora-infra.git
cd keyora-infra
```

Se já clonaste sem os submódulos: `git submodule update --init --recursive`.

### 2. Opção A: tudo local com Keycloak (recomendado para experimentar)

Um só comando arranca PostgreSQL, Redis, API, Web, gateway, Nginx com HTTPS e um **Keycloak** já configurado, com um administrador e dados de demonstração:

```sh
cd keyora-api
./scripts/init-web-local.sh
```

1. Importa a CA `keyora-api/.local/oidc-dev/tls/ca.pem` como autoridade de confiança no browser.
2. Abre **https://127.0.0.1:9443/login**.
3. Entra com o utilizador `keyora-dev`. A palavra-passe gerada está em:
   ```sh
   cat .local/oidc-dev/config/password
   ```

Para parar e conservar os dados: `./scripts/init-web-local.sh stop`

### 2. Opção B: com o teu próprio IdP

```sh
cd keyora-api
./scripts/init-dev.sh                       # gera .local/ com segredos de desenvolvimento
# edita .local/oidc.json com o teu cliente OIDC (callback: https://127.0.0.1/oidc/callback)
export KEYORA_OIDC_PROVIDER=company
export KEYORA_OIDC_ISSUER=https://id.example.invalid/realms/keyora
./scripts/init-web-dev.sh                   # API + Web + gateway em https://127.0.0.1

# primeira instalação: associa o administrador ao `sub` do teu IdP
docker compose -f compose.yaml -f compose.web.yaml --profile tls \
  exec api npm run bootstrap:admin -- company '<sub-verificado>' 'Administrador Keyora'
```

| Endereço | O quê |
| --- | --- |
| https://127.0.0.1 | Portal e consola |
| https://127.0.0.1/api/v1/health/ready | Health check da API |
| https://127.0.0.1/cli | Guia do CLI |
| http://localhost:3000/api/v1/docs | Swagger (com `KEYORA_SWAGGER_ENABLED=true`) |

Para parar: `./scripts/stop-web-dev.sh`

### 2. Opção C: só a API

```sh
cd keyora-api
./scripts/init-dev.sh
docker compose up --build -d
curl http://localhost:3000/api/v1/health/ready
docker compose run --rm api npm run seed:dev   # dados de demonstração
```

### 3. Ligar o CLI

```sh
cd keyora-cli && npm install && npm run install:global   # ou: npm install -g @keyora/cli

keyora --profile local config set-server https://127.0.0.1 \
  --ca "/caminho/para/keyora-api/.local/tls/ca.pem" \
  --issuer https://id.example.invalid/realms/keyora \
  --provider company \
  --callback https://127.0.0.1/oidc/callback
keyora config use local
keyora login

cd /a/tua/aplicacao
keyora init
keyora run -- npm run dev
```

Guia completo de integração em [`keyora-web/docs/INTEGRACAO.md`](keyora-web/docs/INTEGRACAO.md).

---

## 💻 Keyora CLI

| Comando | Para quê |
| --- | --- |
| `keyora login` | Login PKCE no browser (`--device`, `--no-browser` para servidores sem interface gráfica) |
| `keyora logout` | Revoga a sessão e remove-a do gestor de credenciais |
| `keyora whoami` | Mostra a identidade actual |
| `keyora init` | Cria o `keyora.config.json` com organização, projecto e ambiente |
| `keyora projects` / `keyora environments` | Lista os recursos autorizados |
| `keyora run -- <cmd>` | Executa `<cmd>` com os segredos injectados no ambiente |
| `keyora status` / `keyora doctor` | Estado da ligação e diagnóstico (TLS, sessão, permissões, keyring) |
| `keyora config set-server/list/use` | Gere perfis de instâncias |

O `keyora.config.json` **pode ir para o Git** porque não contém segredos:

```json
{
  "version": 1,
  "organization": "demo-org",
  "project": "auth-service",
  "environment": "DEV",
  "apiUrl": "https://secrets.example.invalid/api/v1",
  "variables": { "APP_COLOR": "blue" }
}
```

**Precedência** (da menor para a maior): ambiente do processo pai → `variables` do projecto → segredos da API.
Nomes perigosos como `PATH`, `NODE_OPTIONS`, `LD_PRELOAD`, `DYLD_INSERT_LIBRARIES` e `KEYORA_*` são **bloqueados**.

As sessões humanas ficam guardadas no **Keychain** (macOS), no **Credential Manager** (Windows) ou no **Secret Service** (Linux).

**Exemplos prontos** em [`keyora-cli/examples/`](keyora-cli/examples): Node.js, NestJS, Python, Go, Java, Docker, PM2, Kubernetes, GitHub Actions, GitLab CI e Jenkins.

Referência completa, incluindo os códigos de saída: [`keyora-cli/docs/COMMANDS.md`](keyora-cli/docs/COMMANDS.md).

---

## 🔌 API REST

Prefixo `/api/v1`. Autenticação por `Authorization: Bearer <token>` e `X-Organization-Id` nas rotas organizacionais.

| Área | Endpoints principais |
| --- | --- |
| Auth | `/auth/oidc/start`, `/auth/oidc/complete`, `/auth/device/*`, `/auth/workload`, `/auth/service-account`, `/auth/refresh`, `/auth/me`, `/auth/logout` |
| Organizações | `/organizations`, `/organizations/:id/members`, `/teams`, `/roles`, `/permissions`, `/policies` |
| Projectos e ambientes | `/projects`, `/projects/:id/environments`, `/environments/:id` |
| Segredos | `/environments/:id/secrets` (+ `/import`, `/compare`, `/bulk-delete`), `/secrets/:id/reveal`, `/secrets/:id/versions`, `/secrets/:id/promote` |
| Chaves | `/environments/:id/keys`, `/keys/:id/rotate`, `/keys/:id/rewrap`, `/key-providers`, `/rotation-jobs/:id` |
| Runtime (CLI) | `POST /runtime/secrets`, `/runtime/projects` |
| Máquinas | `/machine-identities`, `/machine-identities/:id/credentials`, `/machine-identities/:id/revoke` |
| Acesso JIT | `/access-requests` (+ `/approve`, `/reject`, `/revoke`) |
| Observabilidade | `/audit-logs`, `/security/events`, `/dashboard/*`, `/notifications`, `/metrics`, `/health/live`, `/health/ready` |

- Contrato completo: [`keyora-api/docs/openapi.json`](keyora-api/docs/openapi.json) (64 rotas)
- Descrição: [`keyora-api/docs/API.md`](keyora-api/docs/API.md)

Os erros devolvem `{ statusCode, code, requestId }`. As respostas com valores levam `Cache-Control: no-store`.

---

## ⚙️ Configuração

A API aceita valores sensíveis através de ficheiros (`*_FILE`), para funcionar com secret mounts do Docker e do Kubernetes.

| Variável | Descrição |
| --- | --- |
| `DATABASE_URL_FILE` | Ficheiro com o URI PostgreSQL |
| `REDIS_URL_FILE` | Ficheiro com o URI Redis |
| `KEYORA_OIDC_CONFIG_FILE` | JSON com os fornecedores OIDC (`id`, `issuer`, `clientId`, `redirectUri`, `algorithms`, `acr`, `workloadAudiences`) |
| `KEYORA_KEY_PROVIDER` | `local` \| `aws-kms` \| `openbao` |
| `KEYORA_LOCAL_MASTER_KEY_FILE` | Chave mestra local (**só para desenvolvimento**) |
| `KEYORA_KMS_KEY_ARN`, `AWS_REGION`, `KEYORA_KMS_ALLOWED_ARNS` | Configuração AWS KMS |
| `KEYORA_OPENBAO_ADDR`, `KEYORA_OPENBAO_KEY`, `KEYORA_OPENBAO_MOUNT`, `KEYORA_OPENBAO_TOKEN_FILE` | Configuração OpenBao Transit |
| `KEYORA_TRUST_PROXIES` | IP/CIDR exacto do proxy reverso |
| `KEYORA_CORS_ORIGINS` | Origens permitidas da Web |
| `KEYORA_AUDIT_ENABLED`, `KEYORA_ROTATION_ENABLED` | Activa a auditoria e a rotação |
| `KEYORA_SWAGGER_ENABLED` | Expõe `/api/v1/docs` |
| `KEYORA_ELASTICSEARCH_URL`, `KEYORA_ELASTICSEARCH_TOKEN` | Exportação da auditoria |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Traces OpenTelemetry |

O gateway Web usa `KEYORA_WEB_ORIGIN`, `KEYORA_API_URL`, `KEYORA_WEB_TRUST_PROXY`, `KEYORA_WEB_SESSION_KEY_FILE` (32 bytes binários), `REDIS_URL_FILE`, `KEYORA_OIDC_PROVIDER` e `KEYORA_OIDC_ISSUER`. Ver [`keyora-web/.env.example`](keyora-web/.env.example).

---

## 🛡 Segurança

A Keyora foi desenhada com um **modelo de ameaças explícito**: [`keyora-api/docs/THREAT-MODEL.md`](keyora-api/docs/THREAT-MODEL.md).

Principais controlos:

- **Isolamento de tenants**: consultas filtradas por tenant, FKs compostas e autorização no âmbito do recurso (contra BOLA/IDOR).
- **Falha fechada**: se o KMS ou outra dependência crítica falhar, a operação é recusada.
- **Auditoria transaccional**: uma leitura que devolve valores só responde depois de o registo de auditoria ser gravado.
- **Tokens curtos**: os access tokens duram no máximo 5 minutos e a sessão humana pode ser renovada até 8 horas, com rotação de refresh tokens.
- **Browser sem tokens**: o gateway guarda as sessões cifradas em Redis e o browser só recebe um cookie `HttpOnly`/`Secure`/`SameSite`.
- **CLI**: valida o TLS e o hostname, bloqueia redireccionamentos e instâncias diferentes da configurada, e remove da herança as credenciais do CLI e os tokens de CI.
- **Buffers de chave limpos** em `finally`.
- **CI**: typecheck, testes, `npm audit`, **gitleaks** e **Semgrep** (SAST).

Documentos de segurança:
- [`keyora-api/docs/OPERATIONS.md`](keyora-api/docs/OPERATIONS.md): bootstrap, backups, restauro e mudança de KEK
- [`keyora-web/docs/SEGURANCA.md`](keyora-web/docs/SEGURANCA.md): fronteiras de confiança da consola
- [`keyora-cli/SECURITY.md`](keyora-cli/SECURITY.md): fronteiras do CLI e resposta a incidentes

### Reportar vulnerabilidades

**Não abras issues públicas para falhas de segurança.** Usa o canal privado do GitHub (*Security → Report a vulnerability*) e inclui a versão, a plataforma e uma reprodução **com dados fictícios**.

---

## 🚢 Produção

Resumo (guia completo em [`OPERATIONS.md`](keyora-api/docs/OPERATIONS.md)):

1. PostgreSQL 17 com TLS, com uma role de migrations e outra de runtime separadas (`deploy/postgres-privileges.sql`).
2. Redis 7.4 dedicado, com autenticação, TLS e `noeviction`.
3. AWS KMS com uma chave simétrica regional e IAM mínimo (`kms:GenerateDataKey`, `kms:Decrypt`, `kms:DescribeKey`).
4. Cliente OIDC no IdP com PKCE S256 e MFA.
5. `npm run db:migrate` e depois `npm run bootstrap:admin` (uma única vez).
6. Nginx com certificados válidos. Expõe só a porta TLS do proxy e restringe `/metrics` e `/health/ready` à rede interna.
7. Imagens Docker: a API (`keyora-api/Dockerfile`, publicada no GHCR ao criar tags `v*`) e a Web (alvos `web` e `gateway` em `keyora-web/Dockerfile`).

### Limitações conhecidas

- O adapter **OpenBao** ainda está em desenvolvimento e a sua activação em produção está bloqueada.
- A autenticação directa de workloads por **AWS STS/IAM** ainda não existe (usa OIDC de workload ou service accounts).
- As listagens administrativas devolvem no máximo **100 recursos** (ainda sem paginação).
- O isolamento usa um esquema partilhado. Instalações que exijam isolamento ao nível da base de dados devem validar RLS ou bases dedicadas.
- A entrega externa de notificações e a rotação de credenciais nos serviços de origem precisam de adapters próprios.

---

## 🧪 Desenvolvimento e testes

```sh
# API
cd keyora-api
npm install && npm run typecheck && npm test && npm run build && npm run openapi

# CLI
cd keyora-cli
npm install && npm run typecheck && npm run lint && npm test && npm run contract:check

# Web
cd keyora-web
npm install && npm run typecheck && npm test && npm run test:gateway && npm run contract:check
npx playwright install chromium && npm run test:e2e
```

- Os testes da API usam **PGlite** (PostgreSQL embebido). Define `TEST_DATABASE_URL` e `TEST_REDIS_URL` para testar com serviços reais.
- O CI do CLI corre em Linux, macOS e Windows.
- **Contrato partilhado**: quando a API mudar, corre `npm run openapi` em `keyora-api` e depois `npm run contract` em `keyora-cli` e em `keyora-web`.

---

## 🗺 Roadmap

- [ ] Validação completa com AWS KMS, Elasticsearch e IdPs reais em produção
- [ ] OpenBao Transit pronto para produção
- [ ] Autenticação de workloads por AWS STS/IAM
- [ ] Paginação nas listagens administrativas
- [ ] Notificações externas (email, Slack, webhooks)
- [ ] Rotação automática de credenciais nos serviços de origem
- [ ] Supervisor no CLI para recarregar a aplicação quando a configuração muda
- [ ] Convites por email, transferência de propriedade e edição de papéis na consola

---

## 🤝 Contribuir

Contribuições são bem-vindas!

1. Faz um fork do repositório do componente que queres alterar (`keyora-api`, `keyora-web` ou `keyora-cli`).
2. Cria uma branch: `git checkout -b feat/a-minha-funcionalidade`.
3. Garante que `typecheck`, `lint` e `test` passam.
4. Se alterares a API, actualiza o `openapi.json` e sincroniza os contratos.
5. Usa [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`…).
6. Abre um Pull Request a explicar **o quê** e **porquê**.

Nunca incluas segredos reais em commits, testes ou issues. Usa sempre dados fictícios (`example.invalid`).

---

## 📄 Licença

<!-- TODO: escolher a licença (ex.: MIT, Apache-2.0 ou AGPL-3.0) e adicionar o ficheiro LICENSE -->
A definir.

---

<div align="center">

Feito com ❤️ por **Isaac Bunga** · Se este projecto te foi útil, deixa uma ⭐

</div>
