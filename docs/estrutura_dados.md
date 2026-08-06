# Estrutura de Dados, DDL e Organização do Código - AgroControl (GerFarm)

---

## 1. Modelo Relacional / Entidades

```
                       +-------------------+
                       |      Animal       |<------+ (Mãe / Self Ref)
                       +-------------------+-------+
                       | id (PK)           |
                       | identificador     |
                       | mae_id (FK)       |
                       | lote_engorda_id(FK|
                       +---------+---------+
                                 |
                                 v
                       +-------------------+
                       |    LoteEngorda    |
                       +-------------------+
                                 |
                                 v
+------------------+   +-------------------+   +-----------------------+
|      Safra       |-->|     Colheita      |-->| MovimentacaoEstoque   |
+------------------+   +-------------------+   +-----------------------+
                                                       |
                                                       v
                                               +-----------------------+
                                               |      ItemEstoque      |
                                               +-----------------------+
```

---

## 2. DDL SQL (PostgreSQL / Supabase)

```sql
-- Enums
CREATE TYPE tipo_safra_enum AS ENUM ('SAFRA_PRINCIPAL', 'SAFRINHA');
CREATE TYPE sexo_animal_enum AS ENUM ('MACHO', 'FEMEA');
CREATE TYPE status_animal_enum AS ENUM ('AMAMENTANDO', 'RECRIA', 'EM_ENGORDA', 'VENDIDO', 'ABATIDO', 'MATRIZ');
CREATE TYPE tipo_item_enum AS ENUM ('GRAO', 'INSUMO', 'SUPLEMENTO', 'MEDICAMENTO');
CREATE TYPE tipo_movimentacao_enum AS ENUM ('ENTRADA_COLHEITA', 'ENTRADA_COMPRA', 'SAIDA_VENDA', 'SAIDA_CONSUMO_ANIMAL');

-- Tabela LoteEngorda
CREATE TABLE tb_lote_engorda (
    id BIGSERIAL PRIMARY KEY,
    codigo_lote VARCHAR(50) NOT NULL UNIQUE,
    data_inicio DATE NOT NULL,
    data_fim_prevista DATE NOT NULL,
    data_fim_efetiva DATE,
    peso_medio_entrada NUMERIC(10, 2) NOT NULL,
    peso_medio_saida NUMERIC(10, 2),
    CONSTRAINT chk_lote_datas CHECK (data_fim_prevista >= data_inicio)
);

-- Tabela Animal
CREATE TABLE tb_animal (
    id BIGSERIAL PRIMARY KEY,
    identificador VARCHAR(50) NOT NULL UNIQUE,
    sexo sexo_animal_enum NOT NULL,
    data_nascimento DATE NOT NULL,
    mae_id BIGINT REFERENCES tb_animal(id),
    lote_engorda_id BIGINT REFERENCES tb_lote_engorda(id),
    data_inicio_amamentacao DATE,
    data_fim_amamentacao_estimada DATE,
    data_desmame_efetivo DATE,
    status status_animal_enum NOT NULL,
    foto_url TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by TEXT,
    updated_by TEXT
);

-- Tabela Safra
CREATE TABLE tb_safra (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    tipo tipo_safra_enum NOT NULL,
    cultura VARCHAR(50) NOT NULL,
    data_inicio_plantio DATE NOT NULL,
    data_fim_plantio DATE NOT NULL,
    data_inicio_colheita DATE NOT NULL,
    data_fim_colheita DATE NOT NULL,
    CONSTRAINT chk_safra_plantio CHECK (data_fim_plantio >= data_inicio_plantio),
    CONSTRAINT chk_safra_colheita CHECK (data_fim_colheita >= data_inicio_colheita)
);

-- Tabela ItemEstoque
CREATE TABLE tb_item_estoque (
    id BIGSERIAL PRIMARY KEY,
    nome VARCHAR(100) NOT NULL,
    tipo tipo_item_enum NOT NULL,
    quantidade_atual NUMERIC(12, 2) NOT NULL DEFAULT 0.00,
    quantidade_minima_alerta NUMERIC(12, 2) DEFAULT 0.00,
    unidade_medida VARCHAR(20) NOT NULL
);

-- Tabela Colheita
CREATE TABLE tb_colheita (
    id BIGSERIAL PRIMARY KEY,
    safra_id BIGINT NOT NULL REFERENCES tb_safra(id),
    item_estoque_id BIGINT NOT NULL REFERENCES tb_item_estoque(id),
    data_colheita DATE NOT NULL,
    quantidade_produzida NUMERIC(12, 2) NOT NULL
);

-- Tabela MovimentacaoEstoque (append-only — nunca deletar ou editar)
CREATE TABLE tb_movimentacao_estoque (
    id BIGSERIAL PRIMARY KEY,
    item_estoque_id BIGINT NOT NULL REFERENCES tb_item_estoque(id),
    safra_id BIGINT REFERENCES tb_safra(id),
    lote_engorda_id BIGINT REFERENCES tb_lote_engorda(id),
    tipo tipo_movimentacao_enum NOT NULL,
    quantidade NUMERIC(12, 2) NOT NULL,
    data_movimentacao TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_by TEXT
);

-- Tabela de Perfis de Usuário (vinculada ao Supabase Auth)
CREATE TABLE public.user_profiles (
    id UUID REFERENCES auth.users(id) PRIMARY KEY,
    email TEXT,
    nome TEXT,
    role TEXT DEFAULT 'OPERADOR' CHECK (role IN ('ADMIN', 'OPERADOR', 'VIEWER')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Habilitar RLS em todas as tabelas
ALTER TABLE tb_animal ENABLE ROW LEVEL SECURITY;
ALTER TABLE tb_lote_engorda ENABLE ROW LEVEL SECURITY;
ALTER TABLE tb_safra ENABLE ROW LEVEL SECURITY;
ALTER TABLE tb_item_estoque ENABLE ROW LEVEL SECURITY;
ALTER TABLE tb_colheita ENABLE ROW LEVEL SECURITY;
ALTER TABLE tb_movimentacao_estoque ENABLE ROW LEVEL SECURITY;

-- Índices de performance
CREATE INDEX idx_animal_status ON tb_animal(status);
CREATE INDEX idx_animal_desmame ON tb_animal(data_fim_amamentacao_estimada);
CREATE INDEX idx_animal_lote ON tb_animal(lote_engorda_id);
CREATE INDEX idx_movimentacao_item ON tb_movimentacao_estoque(item_estoque_id);
CREATE INDEX idx_movimentacao_data ON tb_movimentacao_estoque(data_movimentacao);
```

---

## 3. Package by Feature — Spring Boot (Java 25)

### Por Que Package by Feature?

O padrão **Package by Feature** organiza o código por **domínio de negócio** (feature), não por tipo técnico (controllers, services, repositories). Para um sistema complexo como o AgroControl, isso traz:

- 🔍 **Navegação intuitiva:** Tudo de "animal" fica em um só lugar
- 🔒 **Encapsulamento real:** Cada feature pode ter suas classes package-private
- 📦 **Escalabilidade:** Novos módulos sem impacto nos existentes
- 🔀 **Refatoração segura:** Isola mudanças em um único pacote
- 🧪 **Testes coesos:** Teste de feature completa em um diretório

### Estrutura do Backend

```
src/main/java/com/agrocontrol/
│
├── AgroControlApplication.java               ← Entry point
│
├── shared/                                   ← Compartilhado entre features
│   ├── config/
│   │   ├── SecurityConfig.java               ← Spring Security + Supabase JWT
│   │   ├── CorsConfig.java                   ← CORS para Angular
│   │   ├── SupabaseStorageConfig.java        ← AWS S3 Client para Supabase Storage
│   │   └── FlywayConfig.java                 ← Configuração de migrações
│   ├── audit/
│   │   ├── AuditEntity.java                  ← @CreatedBy, @CreatedDate (base)
│   │   └── AuditingConfig.java               ← Habilita auditoria JPA
│   ├── exception/
│   │   ├── BusinessException.java            ← Exception base de negócio
│   │   ├── ResourceNotFoundException.java
│   │   ├── InsufficientStockException.java
│   │   └── GlobalExceptionHandler.java       ← @ControllerAdvice
│   ├── storage/
│   │   └── StorageService.java               ← Upload/Download Supabase Storage
│   └── dto/
│       └── PageResponseDTO.java              ← Wrapper de paginação genérico
│
├── animal/                                   ← 🐄 Feature: Animais
│   ├── Animal.java                           ← @Entity
│   ├── AnimalRepository.java                 ← JpaRepository + queries customizadas
│   ├── AnimalService.java                    ← Regras de negócio RN-03, RNF-01
│   ├── AnimalController.java                 ← REST API /api/animais
│   ├── dto/
│   │   ├── AnimalRequestDTO.java             ← Record Java 25
│   │   ├── AnimalResponseDTO.java            ← Record Java 25
│   │   └── AnimalDesmameDTO.java
│   └── enums/
│       ├── SexoAnimal.java
│       └── StatusAnimal.java
│
├── lote/                                     ← 🏗️ Feature: Lotes de Engorda
│   ├── LoteEngorda.java                      ← @Entity
│   ├── LoteEngordaRepository.java
│   ├── LoteEngordaService.java               ← Calcula GMD (RN-01)
│   ├── LoteEngordaController.java            ← /api/lotes
│   └── dto/
│       ├── LoteRequestDTO.java
│       ├── LoteResponseDTO.java
│       ├── LoteFechamentoDTO.java
│       └── LoteGmdDTO.java
│
├── safra/                                    ← 🌱 Feature: Safras
│   ├── Safra.java                            ← @Entity
│   ├── SafraRepository.java
│   ├── SafraService.java
│   ├── SafraController.java                  ← /api/safras
│   ├── enums/
│   │   └── TipoSafra.java
│   ├── dto/
│   │   ├── SafraRequestDTO.java
│   │   └── SafraResponseDTO.java
│   │
│   └── colheita/                             ← Sub-feature aninhada dentro de safra
│       ├── Colheita.java                     ← @Entity
│       ├── ColheitaRepository.java
│       ├── ColheitaService.java              ← Trigger de entrada no estoque
│       ├── ColheitaController.java           ← /api/safras/{id}/colheitas
│       └── dto/
│           ├── ColheitaRequestDTO.java
│           └── ColheitaResponseDTO.java
│
├── estoque/                                  ← 📦 Feature: Estoque
│   ├── ItemEstoque.java                      ← @Entity
│   ├── ItemEstoqueRepository.java
│   ├── ItemEstoqueService.java
│   ├── ItemEstoqueController.java            ← /api/estoque
│   ├── enums/
│   │   └── TipoItem.java
│   ├── dto/
│   │   ├── ItemEstoqueRequestDTO.java
│   │   └── ItemEstoqueResponseDTO.java
│   │
│   └── movimentacao/                         ← Sub-feature: Movimentações
│       ├── MovimentacaoEstoque.java          ← @Entity (append-only)
│       ├── MovimentacaoRepository.java
│       ├── MovimentacaoService.java          ← Valida saldo (RN-02)
│       ├── MovimentacaoController.java       ← /api/estoque/movimentacoes
│       ├── enums/
│       │   └── TipoMovimentacao.java
│       └── dto/
│           ├── MovimentacaoRequestDTO.java
│           └── MovimentacaoResponseDTO.java
│
└── relatorio/                                ← 📊 Feature: Relatórios
    ├── RelatorioController.java              ← /api/relatorios
    ├── RelatorioService.java
    └── dto/
        ├── GmdRelatorioDTO.java
        ├── EstoqueRelatorioDTO.java
        └── SafraRelatorioDTO.java
```

### Convenções por Camada

| Classe | Responsabilidade | Anotação Principal |
|---|---|---|
| `Entity` (ex: `Animal`) | Mapeamento da tabela do banco | `@Entity`, `@Table` |
| `Repository` | Acesso ao banco, queries JPA | `@Repository` |
| `Service` | Regras de negócio, orquestração | `@Service`, `@Transactional` |
| `Controller` | Recebe requisições HTTP, valida entrada | `@RestController`, `@PreAuthorize` |
| `DTO` (Records) | Transferência de dados API | `public record XxxDTO(...)` |
| `Enum` | Tipos enumerados do domínio | `enum` |

### Exemplo de Entidade com Auditoria (Java 25 Records + JPA)

```java
// animal/Animal.java
package com.agrocontrol.animal;

import com.agrocontrol.lote.LoteEngorda;
import com.agrocontrol.shared.audit.AuditEntity;
import com.agrocontrol.animal.enums.SexoAnimal;
import com.agrocontrol.animal.enums.StatusAnimal;
import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "tb_animal")
public class Animal extends AuditEntity {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true)
    private String identificador;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private SexoAnimal sexo;

    @Column(nullable = false)
    private LocalDate dataNascimento;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "mae_id")
    private Animal mae;

    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "lote_engorda_id")
    private LoteEngorda loteEngorda;

    private LocalDate dataInicioAmamentacao;
    private LocalDate dataFimAmamentacaoEstimada;
    private LocalDate dataDesmameEfetivo;
    private String fotoUrl;

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private StatusAnimal status;
}
```

### Exemplo de DTO como Record Java 25

```java
// animal/dto/AnimalRequestDTO.java
package com.agrocontrol.animal.dto;

import com.agrocontrol.animal.enums.SexoAnimal;
import jakarta.validation.constraints.*;
import java.time.LocalDate;

public record AnimalRequestDTO(
    @NotBlank String identificador,
    @NotNull SexoAnimal sexo,
    @NotNull @PastOrPresent LocalDate dataNascimento,
    Long maeId,
    Long loteEngordaId
) {}
```

### Exemplo de Controller com Autorização

```java
// animal/AnimalController.java
package com.agrocontrol.animal;

@RestController
@RequestMapping("/api/animais")
@RequiredArgsConstructor
public class AnimalController {

    private final AnimalService service;

    @GetMapping
    @PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR', 'VIEWER')")
    public ResponseEntity<Page<AnimalResponseDTO>> listar(Pageable pageable) {
        return ResponseEntity.ok(service.listar(pageable));
    }

    @PostMapping
    @PreAuthorize("hasAnyRole('ADMIN', 'OPERADOR')")
    public ResponseEntity<AnimalResponseDTO> cadastrar(@Valid @RequestBody AnimalRequestDTO dto) {
        return ResponseEntity.status(201).body(service.cadastrar(dto));
    }

    @DeleteMapping("/{id}")
    @PreAuthorize("hasRole('ADMIN')")
    public ResponseEntity<Void> deletar(@PathVariable Long id) {
        service.deletar(id);
        return ResponseEntity.noContent().build();
    }
}
```

---

## 4. Package by Feature — Angular

### Por Que Package by Feature no Angular?

- Features isoladas como módulos autônomos com rotas lazy-loaded
- Compartilhamento via `shared/` e `core/`
- Fácil de adicionar novos módulos (ex: módulo Mobile no futuro)
- Separação clara entre lógica de negócio (services) e apresentação (components)

### Estrutura do Frontend

```
src/app/
│
├── core/                                     ← Singleton — instanciado UMA VEZ
│   ├── auth/
│   │   ├── auth.service.ts                   ← Login/logout Supabase Auth
│   │   └── auth.guard.ts                     ← Protege rotas (CanActivateFn)
│   ├── supabase/
│   │   └── supabase.service.ts               ← Cliente Supabase singleton
│   ├── http/
│   │   └── auth.interceptor.ts               ← Injeta Bearer token em todas req.
│   └── types/
│       └── database.types.ts                 ← Gerado por: supabase gen types
│
├── shared/                                   ← Reutilizável entre features
│   ├── components/
│   │   ├── loading-spinner/
│   │   ├── alert-card/
│   │   ├── confirm-dialog/
│   │   └── data-table/
│   ├── pipes/
│   │   ├── status-animal.pipe.ts
│   │   └── tipo-item.pipe.ts
│   └── models/
│       └── page-response.model.ts
│
├── features/
│   │
│   ├── animal/                               ← 🐄 Feature: Animais
│   │   ├── animal.routes.ts                  ← Lazy-loaded routes
│   │   ├── components/
│   │   │   ├── animal-list/
│   │   │   │   ├── animal-list.component.ts
│   │   │   │   ├── animal-list.component.html
│   │   │   │   └── animal-list.component.scss
│   │   │   ├── animal-form/
│   │   │   ├── animal-detail/
│   │   │   └── animal-desmame/
│   │   ├── services/
│   │   │   ├── animal.service.ts             ← Chama Spring Boot API
│   │   │   └── animal-foto.service.ts        ← Upload foto no Supabase Storage
│   │   └── models/
│   │       └── animal.model.ts
│   │
│   ├── lote/                                 ← 🏗️ Feature: Lotes de Engorda
│   │   ├── lote.routes.ts
│   │   ├── components/
│   │   │   ├── lote-list/
│   │   │   ├── lote-form/
│   │   │   ├── lote-detail/
│   │   │   └── lote-fechamento/
│   │   ├── services/
│   │   │   └── lote.service.ts
│   │   └── models/
│   │       └── lote.model.ts
│   │
│   ├── safra/                                ← 🌱 Feature: Safras e Colheitas
│   │   ├── safra.routes.ts
│   │   ├── components/
│   │   │   ├── safra-list/
│   │   │   ├── safra-form/
│   │   │   └── colheita-form/
│   │   ├── services/
│   │   │   ├── safra.service.ts
│   │   │   └── colheita.service.ts
│   │   └── models/
│   │       └── safra.model.ts
│   │
│   ├── estoque/                              ← 📦 Feature: Estoque
│   │   ├── estoque.routes.ts
│   │   ├── components/
│   │   │   ├── estoque-list/
│   │   │   ├── movimentacao-form/
│   │   │   └── movimentacao-historico/
│   │   ├── services/
│   │   │   ├── estoque.service.ts
│   │   │   ├── movimentacao.service.ts
│   │   │   └── estoque-realtime.service.ts   ← Supabase Realtime WebSocket
│   │   └── models/
│   │       └── estoque.model.ts
│   │
│   ├── relatorio/                            ← 📊 Feature: Relatórios / BI
│   │   ├── relatorio.routes.ts
│   │   ├── components/
│   │   │   ├── relatorio-dashboard/
│   │   │   ├── gmd-chart/
│   │   │   ├── estoque-chart/
│   │   │   └── safra-chart/
│   │   └── services/
│   │       └── relatorio.service.ts
│   │
│   └── dashboard/                            ← 🏠 Feature: Dashboard / Home
│       ├── dashboard.routes.ts
│       ├── components/
│       │   ├── dashboard/
│       │   ├── alerta-desmame-card/
│       │   ├── estoque-baixo-card/
│       │   └── lotes-ativos-card/
│       └── services/
│           └── dashboard.service.ts
│
└── app.routes.ts                             ← Roteamento raiz com lazy loading
```

### Configuração de Rotas com Lazy Loading

```typescript
// app.routes.ts
import { Routes } from '@angular/router';
import { authGuard } from './core/auth/auth.guard';

export const routes: Routes = [
  { path: 'login', loadComponent: () => import('./features/auth/login/login.component') },
  {
    path: '',
    canActivate: [authGuard],
    children: [
      { path: '', redirectTo: 'dashboard', pathMatch: 'full' },
      { path: 'dashboard',  loadChildren: () => import('./features/dashboard/dashboard.routes') },
      { path: 'animais',    loadChildren: () => import('./features/animal/animal.routes') },
      { path: 'lotes',      loadChildren: () => import('./features/lote/lote.routes') },
      { path: 'safras',     loadChildren: () => import('./features/safra/safra.routes') },
      { path: 'estoque',    loadChildren: () => import('./features/estoque/estoque.routes') },
      { path: 'relatorios', loadChildren: () => import('./features/relatorio/relatorio.routes') },
    ]
  }
];
```

### Configuração do HTTP Client com Interceptor

```typescript
// app.config.ts
import { ApplicationConfig } from '@angular/core';
import { provideRouter } from '@angular/router';
import { provideHttpClient, withInterceptors } from '@angular/common/http';
import { routes } from './app.routes';
import { authInterceptor } from './core/http/auth.interceptor';

export const appConfig: ApplicationConfig = {
  providers: [
    provideRouter(routes),
    provideHttpClient(withInterceptors([authInterceptor]))
  ]
};
```

---

## 5. Migrações Flyway (Versionamento de Schema)

As migrações ficam em `src/main/resources/db/migration/` e são executadas automaticamente ao iniciar o Spring Boot.

```
src/main/resources/db/migration/
├── V1__create_enums.sql
├── V2__create_lote_engorda.sql
├── V3__create_animal.sql
├── V4__create_safra.sql
├── V5__create_item_estoque.sql
├── V6__create_colheita.sql
├── V7__create_movimentacao_estoque.sql
├── V8__create_user_profiles.sql
├── V9__enable_rls.sql
└── V10__create_indexes.sql
```

> **Convenção:** `V{número}__{descricao_snake_case}.sql` — nunca editar uma migração já aplicada, sempre criar uma nova.
