# Planejamento e Cronograma - AgroControl (GerFarm)

## Premissas do Planejamento

| Item | Valor |
|---|---|
| Horas dedicadas por dia | 4h/dia útil |
| Dias úteis por semana | 5 dias |
| Horas por mês (estimativa) | ~80h/mês |
| Perfil da desenvolvedora | Sênior full-time (8h/dia em outro emprego) |
| Plataforma de aceleração | JHipster (geração de código Spring Boot + Angular + Keycloak) |
| Previsão total de horas | ~340h |
| **Previsão total de prazo** | **~4.5 meses** |

> Com o uso do **JHipster** para geração de boilerplate (entidades, CRUDs, configuração de segurança), estima-se redução de **~20-30%** no tempo de desenvolvimento, podendo chegar a **~3.5 a 4 meses**.

---

## Visão do Cronograma por Sprint

```
Mês 1       Mês 2       Mês 3       Mês 4       Mês 5
│           │           │           │           │
▼           ▼           ▼           ▼           ▼
[Sprint 0]──[Sprint 1]──[Sprint 2]──[Sprint 3]──[Sprint 4]──[Sprint 5]──[Sprint 6]
  Infra       Backend     Backend     Frontend    Frontend    BI/         QA +
  e Setup     Pecuária    Agric +     Pecuária    Agric +     Relatórios  Deploy
              (APIs)      Estoque                 Estoque
```

---

## Cronograma Detalhado por Sprint

---

### 🔧 Sprint 0 — Setup e Infraestrutura
**Duração:** 3 semanas (~60h)

| Tarefa | Área |
|---|---|
| Instalar Ubuntu Server no mini-PC da fazenda | Infra |
| Instalar Docker + Docker Compose | Infra |
| Criar `docker-compose.yml` base com PostgreSQL e Keycloak | Infra |
| Instalar e configurar Tailscale (servidor + dispositivos pessoais) | Infra/Segurança |
| Configurar Keycloak: Realm `agrocontrol`, Clients, Roles (ADMIN, OPERADOR, VIEWER) | Segurança |
| Criar projeto Spring Boot base com JHipster + Spring Security + Keycloak | Backend |
| Criar projeto Angular base com JHipster + autenticação OAuth2 (`angular-oauth2-oidc`) | Frontend |
| Configurar versionamento de banco com Flyway | Backend/BD |
| Configurar script de backup automático (`pg_dump` + `rclone` para Google Drive) | Infra |
| Testar acesso remoto completo via Tailscale | Infra |

---

### 🐄 Sprint 1 — Backend: Módulo Pecuária
**Duração:** 2 semanas (~40h)

| Tarefa | Área |
|---|---|
| Entidades JPA: `Animal`, `LoteEngorda` com mapeamentos e enums | Backend |
| Migrations Flyway para tabelas `tb_animal` e `tb_lote_engorda` | Backend/BD |
| API REST: CRUD completo de Animais (`/api/animais`) | Backend |
| API REST: Vínculo mãe → bezerro, registro de início de amamentação | Backend |
| Lógica: cálculo automático da data prevista de desmame (+210 dias) | Backend |
| Lógica: alertas de desmame próximo (query de animais dentro de 30 dias) | Backend |
| API REST: CRUD de Lotes de Engorda + alocação/desalocação de animais | Backend |
| Lógica: fechamento de lote com cálculo de GMD (RN-01) | Backend |
| Validações: check de datas (RNF-01), mudança de status no desmame (RN-03) | Backend |
| Testes de integração para todas as APIs do módulo | Backend/QA |

---

### 🌾 Sprint 2 — Backend: Módulo Agrícola + Estoque
**Duração:** 2 semanas (~40h)

| Tarefa | Área |
|---|---|
| Entidades JPA: `Safra`, `Colheita`, `ItemEstoque`, `MovimentacaoEstoque` | Backend |
| Migrations Flyway para as tabelas dos módulos agrícola e estoque | Backend/BD |
| API REST: CRUD de Safras (`/api/safras`) | Backend |
| API REST: Registro de Colheita + trigger de entrada no estoque | Backend |
| API REST: CRUD de Itens de Estoque | Backend |
| API REST: Movimentações (entrada por compra, saída por venda/consumo) | Backend |
| Lógica: validação de estoque suficiente antes de saída (RN-02) | Backend |
| Lógica: alerta de colheita fora da janela da safra | Backend |
| Testes de integração para todas as APIs dos módulos | Backend/QA |

---

### 🖥️ Sprint 3 — Frontend Angular: Módulo Pecuária
**Duração:** 2 semanas (~40h)

| Tarefa | Área |
|---|---|
| Layout base da aplicação: sidebar, header, rotas e guards de perfil | Frontend |
| Módulo Animais: listagem paginada, filtros, cadastro, edição | Frontend |
| Componente: vínculo mãe/bezerro (campo de busca por identificador) | Frontend |
| Módulo Lotes de Engorda: criação, visualização de animais por lote | Frontend |
| Fluxo: alocação de animais ao lote (seleção múltipla) | Frontend |
| Fluxo: fechamento de lote (formulário com peso médio de saída e data) | Frontend |
| Dashboard de alertas: card de desmames próximos, lotes em aberto | Frontend |
| Proteção de rotas e ações por perfil (ADMIN, OPERADOR, VIEWER) | Frontend/Segurança |

---

### 🌱 Sprint 4 — Frontend Angular: Módulo Agrícola + Estoque
**Duração:** 2 semanas (~40h)

| Tarefa | Área |
|---|---|
| Módulo Safras: listagem, cadastro, cronograma de datas | Frontend |
| Módulo Colheitas: registro com seleção de safra e silo de destino | Frontend |
| Módulo Estoque: listagem de itens com saldo atual em destaque | Frontend |
| Módulo Movimentações: histórico com filtro por tipo, data e item | Frontend |
| Indicadores de saldo baixo com destaque visual (cor de alerta) | Frontend |
| Integração completa com todas as APIs do backend (módulos 1 e 2) | Frontend |

---

### 📊 Sprint 5 — Módulo de Relatórios e BI (Metabase)
**Duração:** 2 semanas (~40h)

| Tarefa | Área |
|---|---|
| Adicionar Metabase ao `docker-compose.yml` | Infra |
| Conectar Metabase ao PostgreSQL local | Infra/BI |
| Criar dashboard: GMD por Lote (gráfico de barras comparativo) | BI |
| Criar dashboard: Produtividade por Safra (comparativo por cultura e ano) | BI |
| Criar dashboard: Curva de Estoque (linha do tempo de entradas/saídas) | BI |
| Criar dashboard: Alertas de Desmame (tabela de animais a desmamar em 30 dias) | BI |
| Criar relatório: Exportação Gerencial (Excel/PDF por período) | BI |
| Configurar alertas automáticos do Metabase por e-mail | BI |
| Adicionar link para Metabase no menu principal do Angular | Frontend |
| (Opcional) Embedded Metabase: incorporar dashboards dentro do Angular via iframe | Frontend/BI |

---

### ✅ Sprint 6 — QA, Ajustes Finais e Deploy
**Duração:** 1.5 semana (~30h)

| Tarefa | Área |
|---|---|
| Testes end-to-end com cenários reais (CT-PEC-01, CT-PEC-02, CT-PEC-03, etc.) | QA |
| Ajustes de UX e comportamento baseados em uso real | Frontend |
| Revisão de performance: queries lentas, índices no PostgreSQL | Backend/BD |
| Revisão de segurança: permissões Keycloak, CORS, HTTPS interno | Segurança |
| Documentação do operador: manual de uso (PDF) | Docs |
| Validar backup automático: simular restore de um backup | Infra |
| Configurar `docker-compose.yml` de produção com restart automático | Infra |
| Treinamento dos usuários da fazenda (ADMIN + OPERADOR) | Entrega |

---

## Resumo de Esforço por Área

| Área | Estimativa de Horas |
|---|---|
| Infraestrutura e DevOps | ~60h |
| Backend (Spring Boot + Java 25) | ~80h |
| Frontend (Angular) | ~80h |
| Segurança (Keycloak + OAuth2) | ~30h (incluso no Sprint 0) |
| BI e Relatórios (Metabase) | ~40h |
| QA e Ajustes | ~30h |
| Documentação e Treinamento | ~20h |
| **TOTAL** | **~340h (~4.5 meses)** |

---

## Tecnologias e Ferramentas por Sprint

| Sprint | Backend | Frontend | Infra | BI |
|---|---|---|---|---|
| S0 | Spring Boot + Keycloak | Angular + OAuth2 OIDC | Docker, Tailscale, Flyway | — |
| S1 | Spring Data JPA, Validation | — | PostgreSQL | — |
| S2 | Spring Data JPA, Validation | — | PostgreSQL | — |
| S3 | — | Angular Material, RxJS, Guards | — | — |
| S4 | — | Angular Material, RxJS | — | — |
| S5 | — | iFrame embedding (opcional) | Metabase | Metabase, rclone |
| S6 | — | — | Docker produção, backup | — |
