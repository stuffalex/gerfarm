# Documento de Stack Tecnológica e Arquitetura - AgroControl (GerFarm)

**Arquitetura Definida:** Local-First + Keycloak OAuth2 + Tailscale VPN + BI com Metabase

> Consulte [arquitetura.md](./arquitetura.md) para a descrição completa e didática de cada componente de infraestrutura.

---

## 1. Visão Geral da Stack

O sistema **AgroControl (GerFarm)** opera em modo **Local-First**: todos os serviços rodam em um mini-servidor físico instalado na fazenda. A operação diária **não depende de internet**. O acesso remoto seguro é provido via **Tailscale VPN**. Os dados ficam 100% na fazenda.

---

## 2. Stack Oficial Completa

### 2.1. Backend
* **Linguagem:** Java 25
* **Framework Principal:** Spring Boot
* **Módulos Spring:**
  * **Spring Boot Starter Web:** Exposição de APIs RESTful.
  * **Spring Data JPA + Hibernate:** Persistência e mapeamento objeto-relacional.
  * **Spring Boot Starter Validation:** Validação de DTOs (`@NotNull`, `@Min`, constraints customizadas).
  * **Spring Security + Keycloak Adapter:** Autenticação OAuth2/OIDC — integração nativa com Keycloak.
* **Autenticação e Autorização:** OAuth2 + OpenID Connect (OIDC) via **Keycloak**.
* **Versionamento de Schema:** **Flyway** (migrações SQL versionadas e rastreáveis).
* **Gerenciador de Build:** Maven (`pom.xml`).
* **Plataforma de Aceleração:** **JHipster** — gerador de código que produz o projeto Spring Boot + Angular + Keycloak configurados, reduzindo ~30% do tempo de setup e boilerplate.

### 2.2. Frontend
* **Framework:** Angular
* **Linguagem:** TypeScript
* **Autenticação:** `angular-oauth2-oidc` — biblioteca para consumo de tokens JWT do Keycloak.
* **Componentes UI:** Angular Material + SCSS.
* **Estado Reativo:** RxJS / Angular Signals.
* **Comunicação Backend:** Angular `HttpClient` com interceptors para injeção automática do Bearer Token.
* **Validações:** `ReactiveFormsModule`.

### 2.3. Banco de Dados
* **SGBD:** PostgreSQL (rodando localmente via Docker)
* **ORM:** JPA / Hibernate
* **Localização:** 100% local na fazenda (sem nuvem)
* **Backup:** `pg_dump` diário + sincronização para Google Drive via `rclone`

### 2.4. Autenticação e Segurança
* **Provedor de Identidade:** **Supabase Auth** (substitui Keycloak — gerenciado em nuvem, sem servidor local)
* **Protocolo:** OAuth2 + OpenID Connect (OIDC)
* **Perfis de Acesso:** `ADMIN`, `OPERADOR`, `VIEWER` — armazenados em `user_profiles` + JWT Claims
* **Tokens:** JWT HMAC-SHA256, validados pelo Spring Boot via `NimbusJwtDecoder`
* **MFA:** Suportado nativamente pelo Supabase Auth (TOTP, SMS)

### 2.5. Acesso Remoto
* **VPN:** Tailscale (gratuito, sem configuração de roteador)
* **Como funciona:** Dispositivos autorizados recebem IP privado fixo via WireGuard
* **Uso:** Acesso remoto ao sistema Angular quando fora da fazenda; Spring Boot pode rodar local ou em nuvem (Railway/Render)

### 2.6. Business Intelligence e Relatórios
* **Ferramenta:** Metabase Community (self-hosted via Docker) **ou** Supabase Dashboard (para consultas rápidas)
* **Conexão:** Metabase → Supabase PostgreSQL (via string de conexão com porta 5432)
* **Capacidades:** Dashboards interativos, exportação CSV/Excel/PDF, alertas por e-mail
* **Futura expansão:** Power BI Desktop (via ODBC) ou Looker Studio (Google, gratuito)

### 2.7. Infraestrutura
* **Banco de Dados:** Supabase Cloud (PostgreSQL gerenciado, free tier)
* **API Backend:** Spring Boot local ou deploy em Railway/Render
* **Frontend:** Angular local na fazenda ou deploy em Vercel/Netlify
* **Ferramenta de Dev Local:** Supabase CLI (roda PostgreSQL + Auth + Storage localmente via Docker para desenvolvimento)
* **Acesso Remoto:** Tailscale VPN

---

## 3. Serviços e Endereços

| Serviço | Onde Roda | Endereço / Porta |
|---|---|---|
| Angular (Frontend) | Local na fazenda | `http://fazenda.local` |
| Spring Boot (API REST) | Local ou Railway/Render | `http://fazenda.local:8080` |
| PostgreSQL (BD) | **Supabase Cloud** | `db.[ref].supabase.co:5432` (JDBC) |
| Auth (JWT) | **Supabase Auth** | `[ref].supabase.co/auth/v1` |
| Storage (Arquivos) | **Supabase Storage** | `[ref].supabase.co/storage/v1` |
| Realtime (WebSocket) | **Supabase Realtime** | `[ref].supabase.co/realtime` |
| Metabase (BI) | Docker local | `http://fazenda.local:3000` |

---

## 4. Módulos da Aplicação

| Módulo | Pacote Backend | Feature Angular | BI (Metabase) |
|---|---|---|---|
| Pecuária - Animais | `com.agrocontrol.animal` | `features/animal/` | Dashboard GMD, Desmames |
| Pecuária - Lotes | `com.agrocontrol.lote` | `features/lote/` | Comparativo de lotes |
| Agricultura - Safras | `com.agrocontrol.safra` | `features/safra/` | Dashboard Produtividade |
| Estoque | `com.agrocontrol.estoque` | `features/estoque/` | Curva de Estoque |
| Relatórios | `com.agrocontrol.relatorio` | `features/relatorio/` | Exportações |
| Dashboard / Home | — | `features/dashboard/` | — |
| Auth | `com.agrocontrol.shared.config` | `core/auth/` | — |

---

## 5. Diretrizes de Desenvolvimento

### Organização de Código — Package by Feature
* Código organizado por **domínio de negócio** (feature), não por tipo técnico
* Cada feature é autocontida: `Entity`, `Repository`, `Service`, `Controller`, `DTO`, `Enum` no mesmo pacote
* Classes de uso interno à feature devem ser `package-private` quando possível
* Código genuinamente compartilhado fica em `shared/`
* Detalhamento completo em [estrutura_dados.md](./estrutura_dados.md)

### Backend (Java 25 + Spring Boot)
* Estrutura: **Package by Feature** — `com.agrocontrol.{feature}`
* DTOs usando **Records** do Java 25 para imutabilidade e concisão
* Tratamento global de exceções com `@ControllerAdvice` / `@ExceptionHandler`
* Todas as RNs validadas na camada `Service` (nunca no `Controller`)
* Roles via `@PreAuthorize("hasRole('ADMIN')")` — roles lidas do JWT do Supabase Auth
* **JDBC sempre na porta 5432** (nunca 6543 — incompatível com Hibernate Prepared Statements)

### Frontend (Angular)
* Estrutura: **Package by Feature** — `features/{feature}/`
* Lazy loading para cada feature via `loadChildren`
* `core/` para singletons: `AuthService`, `SupabaseService`, `AuthInterceptor`, `AuthGuard`
* `shared/` para componentes reutilizáveis entre features
* Supabase JS SDK para Auth, Realtime e Storage — apenas `anonKey` no frontend
* **Nunca expor `service_role_key` no código Angular**
* Chamar `removeChannel()` em `ngOnDestroy()` para cancelar inscrições Realtime

### Integração Backend × Frontend
* Angular → Spring Boot: HTTPS + JSON com `Authorization: Bearer <JWT Supabase>`
* Angular → Supabase: diretamente via SDK JS (Storage, Realtime, Auth)
* Spring Boot → Supabase: JDBC porta 5432 + `service_role_key` para Storage S3
* CORS configurado no Spring Boot para aceitar apenas a origem Angular

### Mobile (Roadmap)
* Mesma API Spring Boot consumida pelo app mobile (Flutter ou React Native)
* Mesmo Supabase Auth para autenticação (OAuth2 PKCE flow nativo)
* Mesma Tailscale VPN para acesso seguro
