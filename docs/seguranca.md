# Documento de Segurança - AgroControl (GerFarm)

## 1. Visão Geral

A segurança do AgroControl é implementada em **9 camadas independentes e complementares**, cobrindo as principais ameaças listadas no **OWASP Top 10** sem nenhum custo de licença — toda a stack de segurança é open-source e nativa das tecnologias escolhidas.

O princípio central adotado é o de **defesa em profundidade**: cada camada assume que a anterior pode falhar. Assim, uma vulnerabilidade isolada nunca compromete o sistema inteiro.

---

## 2. Mapa de Camadas de Segurança

```
[ Internet / Dispositivo Remoto ]
            │
            ▼
  🔒 Camada 1 — Tailscale VPN (WireGuard)
            │
            ▼
  🌐 Camada 2 — HTTPS / TLS
            │
            ▼
  🔑 Camada 3 — Keycloak OAuth2 + OIDC (Autenticação)
            │
            ▼
  🎭 Camada 4 — Spring Security + Roles (Autorização)
            │
            ▼
  🎫 Camada 5 — Tokens JWT de Curta Duração
            │
            ▼
  🛡️ Camada 6 — CORS (Cross-Origin Resource Sharing)
            │
            ▼
  ✅ Camada 7 — Validação e Sanitização de Dados
            │
            ▼
  📋 Camada 8 — Auditoria e Rastreabilidade
            │
            ▼
  🐘 PostgreSQL — Isolado na rede interna Docker
            │
            ▼
  💾 Camada 9 — Backup Criptografado (Google Drive)
```

---

## 3. Detalhamento de Cada Camada

---

### 🔒 Camada 1 — Tailscale VPN (Rede Isolada)
**Ferramenta:** Tailscale (protocolo WireGuard)
**Referência OWASP:** A05 - Security Misconfiguration, A01 - Broken Access Control

**O que faz:**
Cria uma rede privada virtual entre os dispositivos autorizados. O servidor da fazenda **não tem nenhuma porta aberta para a internet pública**. O acesso remoto só é possível se o dispositivo estiver autenticado na rede Tailscale com a conta autorizada.

**Por que é necessário:**
- A exposição direta de serviços à internet é a origem da maioria dos ataques — bots escaneiam automaticamente IPs públicos em busca de portas abertas
- O protocolo WireGuard (base do Tailscale) usa criptografia de nível militar (ChaCha20, Poly1305, Curve25519)
- Sem estar na rede Tailscale, é fisicamente impossível alcançar qualquer serviço da fazenda, mesmo sabendo o IP

**Comportamento:**
- Dispositivos autorizados recebem IPs privados fixos (ex: `100.64.0.10`)
- Todo tráfego entre dispositivos é criptografado ponta-a-ponta
- Remoção de um dispositivo da rede Tailscale bloqueia o acesso imediatamente, sem necessidade de trocar senhas

---

### 🌐 Camada 2 — HTTPS / TLS (Tráfego Criptografado)
**Ferramenta:** Certificado SSL autoassinado (rede local) / Let's Encrypt (se necessário)
**Referência OWASP:** A02 - Cryptographic Failures

**O que faz:**
Todo tráfego entre o navegador/app e o servidor é criptografado. Mesmo que alguém intercepte os pacotes na rede local da fazenda, não consegue ler o conteúdo.

**Por que é necessário:**
- Sem HTTPS, credenciais, tokens e dados trafegam em texto puro — legíveis por qualquer dispositivo conectado na mesma rede Wi-Fi
- Protege contra ataques do tipo *man-in-the-middle* (alguém se colocando entre o cliente e o servidor)

**Observação:**
Via Tailscale, o WireGuard já provê criptografia ponta-a-ponta, formando uma **dupla camada de criptografia** no acesso remoto.

---

### 🔑 Camada 3 — Autenticação com Keycloak (OAuth2 + OIDC)
**Ferramenta:** Keycloak (self-hosted, container Docker)
**Protocolo:** OAuth2 + OpenID Connect (OIDC)
**Referência OWASP:** A07 - Identification and Authentication Failures

**O que faz:**
Nenhum usuário acessa o sistema sem provar sua identidade. O Keycloak é o único responsável por autenticar usuários — o Angular e o Spring Boot **nunca armazenam senhas**.

**Por que é necessário:**
- Senhas ficam no Keycloak com hash seguro (algoritmo bcrypt/Argon2), nunca no banco de dados da aplicação
- Se o banco de dados da aplicação for comprometido, as credenciais dos usuários permanecem protegidas
- Keycloak possui **proteção nativa contra força bruta**: após N tentativas falhas, a conta é bloqueada automaticamente por tempo configurável

**Recursos de segurança nativos do Keycloak:**
| Recurso | Descrição |
|---|---|
| Brute-force protection | Bloqueio automático após tentativas falhas |
| Password policy | Exige complexidade mínima (tamanho, caracteres especiais) |
| MFA (futuro) | Suporte nativo a autenticação em dois fatores (TOTP/OTP) |
| Session management | Invalidação de sessões remotamente pelo administrador |
| Audit log | Registro de todos os eventos de login, logout e falhas |

---

### 🎭 Camada 4 — Autorização por Perfil (RBAC)
**Ferramenta:** Spring Security (`@PreAuthorize`) + Angular Route Guards
**Padrão:** Role-Based Access Control (RBAC)
**Referência OWASP:** A01 - Broken Access Control

**O que faz:**
Mesmo autenticado, cada usuário só acessa o que o perfil dele permite. A proteção é **dupla**: o Angular esconde elementos de interface; o Spring Boot bloqueia as chamadas à API.

**Perfis de acesso definidos:**

| Perfil (`Role`) | Permissões |
|---|---|
| `ADMIN` | Acesso total — cadastros, configurações, gerenciamento de usuários, relatórios |
| `OPERADOR` | Registrar e editar animais, movimentações, colheitas, fechar lotes |
| `VIEWER` | Somente visualizar dashboards e exportar relatórios — sem escrita |

**Implementação técnica:**

```java
// Exemplo no Spring Boot — apenas ADMIN pode deletar animais
@DeleteMapping("/{id}")
@PreAuthorize("hasRole('ADMIN')")
public ResponseEntity<Void> deletarAnimal(@PathVariable Long id) { ... }

// Apenas OPERADOR ou ADMIN podem registrar movimentações
@PostMapping("/movimentacoes")
@PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
public ResponseEntity<MovimentacaoDTO> registrar(...) { ... }
```

**Por que é necessário:**
- Um funcionário da fazenda não pode excluir registros históricos ou modificar configurações do sistema
- A validação no backend é independente do frontend: mesmo que alguém burle a interface, a API recusa

---

### 🎫 Camada 5 — Tokens JWT de Curta Duração
**Ferramenta:** Keycloak (emissão de access token + refresh token)
**Referência OWASP:** A07 - Identification and Authentication Failures

**O que faz:**
O `access token` (crachá digital enviado em cada requisição) **expira em 15 minutos**. Um `refresh token` de vida mais longa renova o acesso automaticamente e de forma transparente para o usuário.

**Ciclo de vida dos tokens:**

| Token | Validade | Armazenamento |
|---|---|---|
| `access_token` | 15 minutos | Memória do Angular (não em localStorage) |
| `refresh_token` | 1 dia | HttpOnly Cookie (inacessível por JavaScript) |
| Logout | Invalidação imediata | Keycloak revoga os tokens no servidor |

**Por que é necessário:**
- Se um `access_token` for interceptado, fica inútil em no máximo 15 minutos
- O `refresh_token` em HttpOnly Cookie não é acessível por scripts JavaScript maliciosos (proteção contra XSS)
- Logout real: o Keycloak invalida o token no servidor, não apenas apaga o cookie local

---

### 🛡️ Camada 6 — CORS (Cross-Origin Resource Sharing)
**Ferramenta:** Configuração no Spring Boot (`CorsConfigurationSource`)
**Referência OWASP:** A05 - Security Misconfiguration

**O que faz:**
O Spring Boot só aceita requisições HTTP de origens explicitamente listadas (o endereço do Angular). Qualquer outro site que tente chamar a API é bloqueado pelo navegador.

**Por que é necessário:**
- Protege contra ataques **CSRF** (Cross-Site Request Forgery): um site malicioso não pode fazer ações na API em nome de um usuário logado
- Impede que terceiros consumam a API do sistema sem autorização

**Configuração aplicada:**
```java
// Apenas a origem do Angular é aceita
configuration.setAllowedOrigins(List.of("http://fazenda.local", "http://100.64.0.10"));
configuration.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
configuration.setAllowCredentials(true);
```

---

### ✅ Camada 7 — Validação e Sanitização de Dados
**Ferramenta:** Spring Boot Validation + JPA/Hibernate (prepared statements)
**Referência OWASP:** A03 - Injection

**O que faz:**
Todo dado enviado à API é validado e sanitizado no servidor antes de ser processado. O JPA/Hibernate usa **prepared statements** por padrão, tornando SQL Injection inviável.

**Proteções implementadas:**

| Ameaça | Proteção |
|---|---|
| SQL Injection | JPA/Hibernate com prepared statements — dados nunca concatenados em SQL |
| Dados inválidos | `@NotNull`, `@Min`, `@Size`, `@DateTimeFormat` em todos os DTOs |
| Datas inconsistentes | Validação da RNF-01 na camada de Service (data fim ≥ data início) |
| Campos em branco | `@NotBlank` nos campos obrigatórios |
| Valores negativos | `@Min(0)` em quantidades e pesos |

**Por que é necessário:**
- O frontend pode ser desativado ou burlado — o backend nunca assume que os dados recebidos são válidos
- SQL Injection é o ataque de injeção mais comum em sistemas de negócio com banco de dados relacional

---

### 📋 Camada 8 — Auditoria e Rastreabilidade
**Ferramenta:** Spring Data Auditing (`@CreatedBy`, `@LastModifiedBy`, `@CreatedDate`, `@LastModifiedDate`)
**Referência OWASP:** A09 - Security Logging and Monitoring Failures

**O que faz:**
Toda entidade registra automaticamente **quem criou, quem modificou e quando**. As movimentações de estoque são **append-only** (imutáveis) — nunca editadas, apenas novas entradas são inseridas.

**Campos de auditoria em todas as entidades:**
```java
@CreatedDate
private LocalDateTime criadoEm;

@LastModifiedDate
private LocalDateTime atualizadoEm;

@CreatedBy
private String criadoPor;   // username do Keycloak

@LastModifiedBy
private String atualizadoPor;
```

**Por que é necessário:**
- Se houver discrepância em estoque ou registros, é possível rastrear exatamente **quem fez o quê e quando**
- Movimentações de estoque imutáveis garantem integridade histórica — não é possível editar ou apagar um lançamento, apenas estornar com um novo lançamento oposto
- Essencial para rastreabilidade animal (obrigação legal no Brasil para gado com certificação)
- Detecta acessos não autorizados ou comportamentos anômalos retroativamente

---

### 💾 Camada 9 — Backup Criptografado
**Ferramenta:** `pg_dump` (PostgreSQL) + `rclone` (sincronização com Google Drive)
**Referência OWASP:** Disponibilidade e Recuperação de Desastre

**O que faz:**
Um script agendado (`cron`) roda toda madrugada, gera um dump completo do banco e envia para o Google Drive com criptografia opcional. Em caso de falha de hardware, o banco é restaurado a partir do último backup.

**Rotina de backup:**

| Etapa | Ferramenta | Horário |
|---|---|---|
| Geração do dump | `pg_dump -Fc agrocontrol > backup_YYYYMMDD.dump` | 02:00h |
| Compressão e criptografia | `rclone crypt` (chave sua, o Google não lê) | Após o dump |
| Envio para Google Drive | `rclone copy` | Após criptografia |
| Retenção | Últimos 30 arquivos mantidos | Automático |
| Alerta de falha | Notificação por e-mail se o script falhar | Imediato |

**Por que é necessário:**
- Falha de hardware (HD queimado, queda física do servidor) não pode significar perda de dados da propriedade
- Mesmo o Google (provedor do Drive) não consegue ler os dados se criptografados com chave proprietária
- Restauração de um backup é uma operação de um único comando

---

## 4. Cobertura das Ameaças OWASP Top 10

| # | Ameaça OWASP | Camadas de Proteção |
|---|---|---|
| A01 | Broken Access Control | Camadas 3, 4 (Keycloak + Roles) |
| A02 | Cryptographic Failures | Camadas 1, 2, 5, 9 (WireGuard, HTTPS, JWT, rclone crypt) |
| A03 | Injection | Camada 7 (JPA prepared statements + Validation) |
| A04 | Insecure Design | Arquitetura Local-First + princípio de menor privilégio |
| A05 | Security Misconfiguration | Camadas 1, 6 (Tailscale, CORS) |
| A06 | Vulnerable Components | Atualizações regulares de imagens Docker (rotina de manutenção) |
| A07 | Auth & Session Failures | Camadas 3, 5 (Keycloak + JWT curta duração) |
| A08 | Software & Data Integrity | Camada 8 (Auditoria append-only) |
| A09 | Logging & Monitoring | Camada 8 + logs nativos do Keycloak e Spring Boot |
| A10 | Server-Side Request Forgery | Rede interna isolada via Docker + sem chamadas externas desnecessárias |

---

## 5. Ameaças x Proteção — Resumo Rápido

| Ameaça | Proteção Aplicada |
|---|---|
| Invasão por senha fraca / força bruta | Keycloak com bloqueio automático após tentativas falhas |
| Funcionário acessando o que não deve | Roles `ADMIN` / `OPERADOR` / `VIEWER` com validação no backend |
| Token roubado sendo reutilizado | JWT com expiração de 15 minutos |
| Acesso remoto não autorizado | Tailscale VPN — sem conta ativa, sem acesso físico possível |
| Ataque direto ao banco de dados | PostgreSQL sem porta exposta externamente (rede interna Docker) |
| Interceptação de dados na rede | HTTPS + WireGuard (dupla criptografia no acesso remoto) |
| Site externo chamando a API | CORS configurado para aceitar apenas a origem do Angular |
| SQL Injection | JPA/Hibernate com prepared statements por padrão |
| XSS (scripts maliciosos) | Tokens em HttpOnly Cookie, não em localStorage |
| Perda de dados por falha de hardware | Backup diário automático criptografado no Google Drive |
| Ação interna sem responsável | Auditoria `@CreatedBy` em todas as entidades + logs do Keycloak |
| Sessão de usuário demitido | Invalidação imediata da conta no Keycloak pelo ADMIN |

---

## 6. O Que Não Teremos (e Por Quê)

| Recurso | Motivo da Ausência |
|---|---|
| WAF (Web Application Firewall) | Complexidade desnecessária para escala atual — Tailscale já bloqueia tráfego não autorizado antes de chegar à aplicação |
| IDS/IPS (Intrusion Detection) | Custo e complexidade elevados; revisável quando a fazenda escalar para múltiplos sites |
| MFA no lançamento | Planejado como evolução futura — Keycloak tem suporte nativo, basta habilitar |

---

## 7. Roadmap de Segurança Futura

| Recurso | Sprint Previsto | Motivo |
|---|---|---|
| MFA (Autenticação em dois fatores via OTP) | Pós-lançamento v1 | Keycloak suporta nativamente — apenas habilitar e configurar |
| Alertas de login suspeito (horário incomum, IP novo) | Pós-lançamento v1 | Integração com sistema de eventos do Keycloak |
| Rotação automática de certificados SSL | Sprint 6 | Let's Encrypt com renovação automática via certbot |
| Auditoria de relatórios Metabase | Pós-lançamento v1 | Registro de quem acessou e exportou quais relatórios |
