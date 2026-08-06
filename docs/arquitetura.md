# Arquitetura e Infraestrutura - AgroControl (GerFarm)
**Opção Escolhida: Local-First + Keycloak + Tailscale VPN + BI com Metabase**

---

## 1. Visão Geral da Arquitetura

O AgroControl roda **dentro da fazenda** em um único computador/mini-servidor (pode ser um PC comum ou um mini PC barato como um Intel NUC ou Raspberry Pi 5). Toda a operação diária **não depende de internet**. O acesso remoto (pelo celular ou de fora da fazenda) é feito de forma segura via **Tailscale** — uma VPN moderna que não exige configuração de roteador.

```
╔══════════════════════════════════════════════════════════════╗
║                   FAZENDA (Rede Local)                       ║
║                                                              ║
║  ┌─────────────┐     ┌──────────────────┐                   ║
║  │  Angular    │────▶│  Spring Boot API │                   ║
║  │  (Navegador)│     │  Java 25         │                   ║
║  └─────────────┘     └────────┬─────────┘                   ║
║                               │                             ║
║              ┌────────────────┼───────────────┐             ║
║              ▼                ▼               ▼             ║
║     ┌──────────────┐ ┌──────────────┐ ┌────────────────┐   ║
║     │  PostgreSQL  │ │   Keycloak   │ │   Metabase     │   ║
║     │  (Banco de   │ │  (Login /    │ │  (Relatórios / │   ║
║     │   Dados)     │ │   OAuth2)    │ │     BI)        │   ║
║     └──────────────┘ └──────────────┘ └────────────────┘   ║
║                                                              ║
╚══════════════════════════════════════════════════════════════╝
                              │
                    ┌─────────▼──────────┐
                    │   Tailscale (VPN)  │
                    │  Túnel seguro      │
                    └─────────┬──────────┘
                              │
              ┌───────────────┼──────────────┐
              ▼               ▼              ▼
     ┌──────────────┐  ┌───────────┐  ┌───────────────┐
     │ Seu Celular  │  │ Notebook  │  │  App Mobile   │
     │ (remoto)     │  │ (remoto)  │  │  (futuro)     │
     └──────────────┘  └───────────┘  └───────────────┘
```

---

## 2. O Que É Cada Peça (Explicação Didática)

### 🖥️ 2.1. O Mini-Servidor da Fazenda

**O que é:** Um computador comum (pode ser um PC antigo, um mini PC ou até um notebook velho) que fica ligado na fazenda. Ele roda todos os serviços abaixo via **Docker** — sem precisar instalar nada manualmente.

**Por que Docker?** Docker é como uma "caixinha" que contém o programa + tudo que ele precisa para rodar, sem bagunçar o sistema operacional. Você sobe e derruba serviços com um único comando.

**Requisito mínimo do hardware:**
| Item | Mínimo Recomendado |
|---|---|
| RAM | 8 GB |
| CPU | 4 núcleos (Intel i3/i5, AMD Ryzen 3, ou similar) |
| Armazenamento | SSD de 256 GB |
| Sistema Operacional | Ubuntu Server 22.04 LTS (Linux, gratuito, estável) |
| Rede | Cabo Ethernet ou Wi-Fi estável |

---

### 🐘 2.2. PostgreSQL — O Banco de Dados

**O que é:** Onde todos os dados do sistema são guardados — animais, lotes, safras, estoque, histórico de movimentações. É o "cofre" de informações do sistema.

**Por que local?** Porque a fazenda pode ficar sem internet por dias e o sistema precisa continuar funcionando normalmente. Os dados ficam fisicamente em disco na fazenda.

**Backup automático:** Um script agendado roda toda madrugada e salva um arquivo `.sql` (cópia completa do banco) em uma pasta. Esse arquivo pode ser sincronizado automaticamente com o Google Drive usando a ferramenta `rclone`.

---

### 🔑 2.3. Keycloak — Autenticação Segura (OAuth2 + OIDC)

**O que é:** É o serviço responsável por **quem pode entrar no sistema** e **o que cada pessoa pode fazer**. Implementa os protocolos **OAuth2** e **OpenID Connect (OIDC)** — os mesmos padrões usados pelo botão "Entrar com Google" em qualquer site.

**Por que Keycloak?**
- Open-source e gratuito
- Feito em Java (mesmo ecossistema do Spring Boot)
- Integração nativa com Spring Security
- Padrão de mercado para sistemas corporativos Java
- Gerencia usuários, senhas, perfis e permissões com interface web própria

**Como funciona o login, passo a passo:**
1. Operador abre o sistema no navegador (`http://fazenda.local`)
2. Angular detecta que não há sessão válida e redireciona para a tela de login do Keycloak
3. Operador digita usuário e senha no Keycloak
4. Keycloak valida as credenciais e devolve um **token JWT** (um código digital de curta duração, como um crachá temporário)
5. Angular armazena o token e o envia automaticamente em cada requisição para o Spring Boot
6. Spring Boot verifica o token com o Keycloak antes de responder — se inválido, bloqueia

**Perfis de acesso (Roles):**

| Perfil | O que pode fazer |
|---|---|
| `ADMIN` | Acesso total — cadastros, configurações, relatórios, gerenciar usuários |
| `OPERADOR` | Registrar animais, movimentações, colheitas, fechar lotes |
| `VIEWER` | Somente visualizar dashboards e exportar relatórios |

---

### 🔒 2.4. Tailscale — Acesso Remoto Seguro (VPN Moderna)

**O que é:** Uma VPN moderna e extremamente simples. Cria uma **rede privada virtual** entre todos os seus dispositivos autorizados (PC da fazenda, seu notebook, celular) sem precisar mexer em nenhuma configuração de roteador.

**Por que Tailscale e não VPNs tradicionais?**
A configuração tradicional de VPN exige abrir portas no roteador, ter IP fixo e configurar certificados — tudo complexo e inseguro se feito errado. Com Tailscale:
1. Instale o aplicativo no servidor da fazenda → ele recebe um IP privado fixo, ex: `100.64.0.10`
2. Instale no seu celular e faça login com a mesma conta Google
3. De qualquer lugar do mundo, seu celular enxerga o servidor como se estivesse na mesma sala

**Acesso remoto ao sistema:**
- Navegador: `http://100.64.0.10` → abre o sistema
- Metabase: `http://100.64.0.10:3000` → abre os relatórios
- App Mobile (futuro): faz requisições para `http://100.64.0.10:8080` via API

**Plano gratuito:** Tailscale é **gratuito para uso pessoal e pequenos times** (até 100 dispositivos).

---

### 📊 2.5. Metabase — Relatórios e Business Intelligence (BI)

**O que é:** Uma ferramenta open-source de Business Intelligence que conecta diretamente no PostgreSQL e permite criar **dashboards, gráficos, relatórios e exportações** com interface visual, sem escrever SQL na mão.

**Por que Metabase?**
- Open-source e gratuito (versão Community)
- Interface intuitiva — qualquer pessoa consegue criar perguntas ao banco de dados
- Exportação em CSV, Excel, PDF
- Alertas automáticos por e-mail (ex: "avise quando estoque de milho cair abaixo de X toneladas")
- Futuro: pode ser **embutido dentro do Angular** como painel integrado (Embedded Analytics)

**Relatórios que serão criados:**

| Relatório | Descrição |
|---|---|
| GMD por Lote | Ganho Médio Diário de cada lote, comparativo entre lotes |
| Produtividade por Safra | Toneladas colhidas por safra, comparativo entre anos/culturas |
| Curva de Estoque | Entrada e saída de grãos/insumos ao longo do tempo |
| Maternidade e Desmames | Bezerros ativos em amamentação e alertas de desmame próximo |
| Balanço de Movimentações | Resumo mensal de entradas e saídas por categoria de item |
| Exportação Gerencial | Relatório completo exportável em Excel para uso externo |

**Integração BI futura (Power BI / Looker Studio):**
O PostgreSQL local pode ser acessado via Tailscale por ferramentas externas como o **Power BI Desktop** (que roda no seu computador e conecta via ODBC/JDBC) ou o **Looker Studio do Google** (gratuito), permitindo relatórios ainda mais avançados sem custo.

---

## 3. Diagrama de Fluxo de Autenticação

```
[Usuário abre o navegador em http://fazenda.local]
        │
        ▼
[Angular SPA verifica: existe token válido?]
        │
        ├── SIM ──▶ [Carrega a tela normalmente]
        │
        └── NÃO ──▶ [Redireciona para Keycloak]
                            │
                    [Tela de Login Keycloak]
                            │ usuário + senha
                            ▼
                    [Keycloak valida credenciais]
                            │
                    [Emite Token JWT + Refresh Token]
                            │
                            ▼
                    [Angular recebe e armazena token]
                            │
                    [Redireciona de volta ao sistema]
                            │
                            ▼
              [Angular faz requisição à API Spring Boot]
              [Inclui token no header: Authorization: Bearer ...]
                            │
                            ▼
              [Spring Boot valida token via Keycloak]
                            │
                    ┌───────┴───────┐
                  Válido         Inválido
                    │               │
                    ▼               ▼
              [Processa e     [Retorna 401
               responde]       Unauthorized]
```

---

## 4. Pilha Completa de Serviços (docker-compose.yml)

Todos os serviços sobem com **um único comando** executado no servidor da fazenda:

```bash
docker compose up -d
```

**Mapa de portas e serviços:**

| Serviço | Porta | Endereço de Acesso (Rede Local) |
|---|---|---|
| Angular (Frontend) | `80` | `http://fazenda.local` ou `http://[IP-local]` |
| Spring Boot (API) | `8080` | `http://fazenda.local:8080` |
| Keycloak (Auth) | `8180` | `http://fazenda.local:8180` |
| PostgreSQL (BD) | `5432` | Acesso interno apenas (não exposto externamente) |
| Metabase (BI) | `3000` | `http://fazenda.local:3000` |

---

## 5. Integração Mobile (Roadmap Futuro)

Quando o app mobile for desenvolvido (Flutter ou React Native), ele se integra **sem nenhuma mudança na infraestrutura**:

1. **Login:** Faz autenticação via **Keycloak** usando OAuth2 (mesmo protocolo do web)
2. **API:** Consome a mesma **API Spring Boot** via Tailscale (`http://100.64.0.10:8080`)
3. **Relatórios:** Acessa **Metabase** via deep link ou iframe dentro do app
4. **Offline parcial:** O app pode usar cache local para leitura básica quando sem internet

---

## 6. Estratégia de Backup

| Tipo | Ferramenta | Frequência | Destino |
|---|---|---|---|
| Banco de dados completo | `pg_dump` (script agendado via cron) | Diário às 02:00h | Pasta `/backups` local |
| Sincronização remota | `rclone` + Google Drive | Após cada backup diário | Google Drive (gratuito, 15GB) |
| Configurações Docker | Arquivo `docker-compose.yml` | A cada alteração | Repositório Git privado (GitHub) |
| Dados do Metabase | Volume Docker incluído no `pg_dump` | Diário | Junto ao backup do banco |

---

## 7. Custo Total do Projeto

| Item | Tipo | Custo |
|---|---|---|
| Hardware (mini PC ou PC existente) | Único (se necessário) | R$ 0 a R$ 1.500 |
| Ubuntu Server 22.04 LTS | Gratuito | R$ 0/mês |
| Docker / Docker Compose | Gratuito | R$ 0/mês |
| Tailscale (plano gratuito) | Gratuito até 100 dispositivos | R$ 0/mês |
| Keycloak Community | Gratuito (open-source) | R$ 0/mês |
| PostgreSQL | Gratuito (open-source) | R$ 0/mês |
| Metabase Community | Gratuito (open-source) | R$ 0/mês |
| Spring Boot / Angular | Gratuito (open-source) | R$ 0/mês |
| Google Drive (backup) | Gratuito até 15GB | R$ 0/mês |
| **TOTAL MENSAL** | — | **R$ 0/mês** |

> O único investimento é o hardware inicial, caso não haja um computador disponível na fazenda. Um mini PC usado com as especificações necessárias pode ser encontrado por R$ 800 a R$ 1.200.
