# 02 · Arquitetura

## Visão de alto nível

```
┌──────────────────────────── Cliente (PWA) ─────────────────────────────┐
│ Expo + React Native Web                                                 │
│  ├─ Núcleo: navegação, auth, perfil, gaveta, design system              │
│  ├─ Registro de sistemas  ──►  @kodice/system-ordem-paranormal (UI)     │
│  │                         └►  @kodice/system-dnd5e (futuro)            │
│  ├─ Motor de dados (@kodice/dice)                                       │
│  └─ Cache offline (IndexedDB) + Service Worker                          │
└───────────────▲─────────────────────────────────────────────────────────┘
                │ HTTPS / JSON (REST)  ·  JWT
┌───────────────┴──────────────────── API ───────────────────────────────┐
│ NestJS                                                                  │
│  auth · users · permissions · systems · characters · notes · gallery    │
│  rolls · files                                                          │
│  └─ characters valida `data` com o schema do sistema (@kodice/systems)  │
└───────┬───────────────────────────────────────────────┬────────────────┘
        │ Prisma                                         │ S3 API
┌───────▼──────────┐                           ┌─────────▼─────────┐
│ SQL Server (Docker)│                          │ MinIO (Docker)     │
└────────────────────┘                          └────────────────────┘
```

## Monorepo

Gerenciado com **pnpm workspaces + Turborepo**, para o app, a API e os módulos de sistema
compartilharem tipos e validação.

```
kodice/
├─ apps/
│  ├─ mobile/                 # Expo (expo-router), alvo web → PWA
│  └─ api/                    # NestJS
├─ packages/
│  ├─ shared/                 # DTOs, enums, tipos de permissão (cliente + API)
│  ├─ dice/                   # parser e motor de rolagem ("2d20kh1+5")
│  ├─ systems-core/           # contrato SystemDefinition + registro
│  ├─ system-ordem-paranormal/
│  │   ├─ rules/              # schema (zod), cálculos, tabelas de regra (dados)
│  │   └─ ui/                 # componentes da ficha (React Native)
│  └─ ui/                     # design system (tokens, componentes base)
├─ infra/
│  └─ docker-compose.yml      # sqlserver, minio, (mailhog p/ e-mail de dev)
├─ docs/
└─ prototipo/
```

> `rules/` não importa React: é usado também pela API para validar e recalcular fichas.

## Contrato de sistema plugável

Todo sistema implementa o mesmo contrato. O núcleo só conversa com ele por aqui.

```ts
// packages/systems-core/src/system-definition.ts
export interface SystemDefinition<TSheet = unknown> {
  id: string;                    // 'ordem-paranormal'
  name: string;                  // 'Ordem Paranormal RPG'
  version: string;               // versão do schema da ficha: '1.0.0'
  status: 'ativo' | 'beta' | 'em_breve';
  theme: SystemTheme;            // cores/ícone da gaveta e da ficha

  // Regras (puras, sem React) — usadas no cliente e na API
  sheetSchema: ZodType<TSheet>;                 // valida o JSON da ficha
  createEmptySheet(): TSheet;                   // ficha nova
  computeDerived(sheet: TSheet): DerivedStats;  // PV máx., Defesa, bônus…
  migrations: SheetMigration[];                 // 1.0.0 → 1.1.0 …
  rollActions(sheet: TSheet): RollAction[];     // testes disponíveis na ficha

  // UI (apenas no cliente)
  ui: {
    CreationWizard: ComponentType<WizardProps<TSheet>>;
    SheetView: ComponentType<SheetViewProps<TSheet>>;
    SheetSummaryCard: ComponentType<{ sheet: TSheet }>;
  };
}
```

**Adicionar um sistema novo** = criar `packages/system-<id>`, implementar o contrato, registrar
em `systems-core` e cadastrar o `id` na tabela `GameSystem`. Nenhuma tabela nova é necessária.

### Rolagens declarativas

`rollActions` devolve ações que o motor de dados executa, mantendo as regras fora da UI:

```ts
// Ordem Paranormal: teste de perícia = rolar N d20 (N = atributo), ficar com o maior, somar bônus.
{ id: 'pericia:investigacao', label: 'Investigação', expression: '3d20kh1+5' }
// Atributo 0 → rolar 2d20 e ficar com o menor
{ id: 'pericia:luta', label: 'Luta', expression: '2d20kl1+0' }
```

O pacote `@kodice/dice` entende `NdX`, `kh`/`kl` (keep highest/lowest), `+/-` e múltiplos termos,
e devolve cada dado rolado (para exibir na UI) e o total.

## Modelo de dados (SQL Server)

Dados comuns em colunas relacionais; dados específicos de cada sistema num JSON validado.

```
User ─┬─< UserRole >── Role ──< RolePermission >── Permission
      ├─< RefreshToken
      ├─< Character >── GameSystem
      │      ├─< CharacterShare >── User (destinatário)
      │      ├─< Note (opcional: nota ligada à ficha)
      │      ├─< GalleryImage
      │      └─< RollLog
      ├─< Note (systemId obrigatório)
      └─< GalleryImage (systemId obrigatório)
```

| Tabela | Colunas principais |
|---|---|
| `User` | id (uniqueidentifier), email (único), passwordHash, displayName, username (único), avatarUrl, bio, status (ativo/bloqueado), emailVerifiedAt, createdAt, updatedAt |
| `Role` / `Permission` | RBAC global: papéis `admin`, `user`; permissões `users.manage`, `systems.manage`… |
| `GameSystem` | id ('ordem-paranormal'), name, status, sortOrder, currentSchemaVersion |
| `Character` | id, ownerId, systemId, schemaVersion, name, portraitImageId, **data NVARCHAR(MAX) CHECK (ISJSON(data)=1)**, isArchived, rowVersion, createdAt, updatedAt |
| `CharacterShare` | characterId, userId, level (`viewer`/`editor`), createdAt |
| `Note` | id, ownerId, systemId, characterId?, title, content (markdown), tags, pinned, updatedAt |
| `GalleryImage` | id, ownerId, systemId, characterId?, storageKey, mimeType, sizeBytes, width, height, caption |
| `RollLog` | id, userId, systemId, characterId?, label, expression, resultJson, total, createdAt |

Decisões:

- **ORM:** Prisma (suporta SQL Server, migrations versionadas, tipos gerados).
- **JSON da ficha:** `NVARCHAR(MAX)` + `ISJSON` funciona em SQL Server 2022. Em SQL Server 2025
  dá para migrar para o tipo `json` nativo sem mudar a API. Campos usados em busca/lista
  (ex.: NEX, classe) podem virar colunas computadas indexadas com `JSON_VALUE`.
- **Concorrência:** `rowVersion` na ficha; a API recusa salvamento com versão antiga (HTTP 409)
  e o cliente oferece "manter a minha / usar a do servidor".
- **Versão de schema:** cada ficha guarda `schemaVersion`; ao ler, o módulo aplica
  `migrations` pendentes. Fichas antigas nunca quebram.

## API (NestJS)

- Um módulo Nest por módulo de produto: `AuthModule`, `UsersModule`, `PermissionsModule`,
  `SystemsModule`, `CharactersModule`, `NotesModule`, `GalleryModule`, `RollsModule`.
- Rotas REST versionadas: `/api/v1/...`. Documentação automática com Swagger (`/api/docs`).
- Validação de entrada com `class-validator` nos DTOs do núcleo e `zod` (do módulo do sistema)
  no campo `data` da ficha.
- Autorização: `@Roles()`/`@Permissions()` para permissões globais e um `CharacterAccessGuard`
  para checar dono/compartilhamento em rotas de ficha.

### Autenticação

- Senha com **argon2id**.
- **Access token JWT** (15 min) + **refresh token** rotativo (30 dias) guardado com hash em
  `RefreshToken`; revogado no logout e na troca de senha.
- No PWA, refresh token em cookie `HttpOnly; Secure; SameSite=Strict`; access token em memória.
- Limite de tentativas de login (rate limit por IP + e-mail).
- E-mail transacional (verificação, recuperação de senha) via provedor SMTP; MailHog em dev.

## Cliente (Expo)

- **expo-router** com grupos: `(auth)`, `(app)/gaveta`, `(app)/[systemId]/(tabs)/fichas|rolagens|anotacoes|galeria`, `(app)/perfil`, `(app)/admin`.
- Estado de servidor com **TanStack Query** (cache, retry, persistência offline).
- Formulários com **react-hook-form + zod** (mesmos schemas da API).
- Tema por sistema: o `SystemDefinition.theme` troca a cor de destaque ao entrar no sistema.

### PWA

- `app.json` → `web.output: "single"` e manifest (nome, ícones, `display: standalone`, cores).
- Service Worker com **Workbox** gerado no build web (`expo export -p web`): cache do shell do
  app e das fichas abertas recentemente.
- Edições offline vão para uma fila no IndexedDB e são enviadas quando a conexão volta,
  respeitando o `rowVersion` (conflito → pergunta ao usuário).

## Infraestrutura de desenvolvimento

```yaml
# infra/docker-compose.yml (resumo)
services:
  sqlserver:
    image: mcr.microsoft.com/mssql/server:2022-latest
    environment: { ACCEPT_EULA: "Y", MSSQL_SA_PASSWORD: "${MSSQL_SA_PASSWORD}" }
    ports: ["1433:1433"]
    volumes: [mssql-data:/var/opt/mssql]
  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    ports: ["9000:9000", "9001:9001"]
  mailhog:
    image: mailhog/mailhog
    ports: ["1025:1025", "8025:8025"]
```

Segredos ficam em `.env` (fora do controle de versão), com `.env.example` documentado.

## Qualidade

- TypeScript estrito em todo o monorepo; ESLint + Prettier.
- Testes: Vitest/Jest nos pacotes `dice` e `system-*/rules` (cálculos de regra têm cobertura
  alta); testes e2e da API com banco em container; Playwright no build web para fluxos críticos.
- CI (GitHub Actions): lint, typecheck, testes, build web.
