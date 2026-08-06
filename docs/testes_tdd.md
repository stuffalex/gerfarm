# Testes de Negócio — AgroControl (GerFarm)
**Código Java funcional · Organizado por Requisito de Negócio**

---

## Estrutura de Testes

```
src/test/java/com/agrocontrol/
├── animal/
│   ├── AnimalServiceTest.java
│   └── AnimalRepositoryTest.java
├── lote/
│   ├── LoteEngordaServiceTest.java
│   └── LoteEngordaRepositoryTest.java
├── safra/
│   ├── SafraServiceTest.java
│   └── colheita/
│       └── ColheitaServiceTest.java
├── estoque/
│   └── movimentacao/
│       ├── MovimentacaoServiceTest.java
│       └── MovimentacaoRepositoryTest.java
└── integration/
    ├── PecuariaFluxoTest.java
    ├── AgricolaEstoqueFluxoTest.java
    ├── EstoqueFluxoTest.java
    └── SegurancaTest.java

src/test/resources/
└── application-test.properties
```

---

## `application-test.properties`

```properties
spring.datasource.url=jdbc:h2:mem:agrocontrol_test;DB_CLOSE_DELAY=-1;MODE=PostgreSQL
spring.datasource.driver-class-name=org.h2.Driver
spring.datasource.username=sa
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=create-drop
spring.flyway.enabled=false
supabase.jwt.secret=test-secret-key-32-chars-minimum!!
```

---

## RN-03 · RF-PEC-02 — Amamentação e Desmame de Bezerros

> **Regra:** O sistema deve calcular a data estimada de desmame como 210 dias após o início da amamentação e alertar quando próximo.

### `AnimalServiceTest.java`

```java
package com.agrocontrol.animal;

import com.agrocontrol.animal.dto.AnimalDesmameDTO;
import com.agrocontrol.animal.dto.AnimalMaternidadeDTO;
import com.agrocontrol.animal.dto.AnimalRequestDTO;
import com.agrocontrol.animal.enums.SexoAnimal;
import com.agrocontrol.animal.enums.StatusAnimal;
import com.agrocontrol.shared.exception.BusinessException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.time.LocalDate;
import java.util.List;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class AnimalServiceTest {

    @Mock AnimalRepository repository;
    @InjectMocks AnimalService service;

    private Animal animal(Long id, StatusAnimal status) {
        Animal a = new Animal();
        a.setId(id);
        a.setIdentificador("BRINCO-" + id);
        a.setSexo(SexoAnimal.MACHO);
        a.setDataNascimento(LocalDate.of(2025, 1, 1));
        a.setStatus(status);
        return a;
    }

    // RF-PEC-02 — Data de desmame = início + 210 dias
    @Test
    void data_desmame_estimada_deve_ser_210_dias_apos_inicio_amamentacao() {
        Animal a = animal(1L, StatusAnimal.RECRIA);
        when(repository.findById(1L)).thenReturn(Optional.of(a));
        when(repository.save(any())).thenAnswer(i -> i.getArgument(0));

        Animal resultado = service.registrarAmamentacao(1L,
            new AnimalMaternidadeDTO(null, LocalDate.of(2026, 1, 1)));

        assertThat(resultado.getDataFimAmamentacaoEstimada())
            .isEqualTo(LocalDate.of(2026, 8, 1)); // 01/01 + 210 dias
        assertThat(resultado.getStatus()).isEqualTo(StatusAnimal.AMAMENTANDO);
    }

    // RF-PEC-02 — Consistência do cálculo para data arbitrária
    @Test
    void calculo_de_desmame_deve_ser_consistente_para_qualquer_data_de_inicio() {
        Animal a = animal(2L, StatusAnimal.RECRIA);
        when(repository.findById(2L)).thenReturn(Optional.of(a));
        when(repository.save(any())).thenAnswer(i -> i.getArgument(0));

        LocalDate inicio = LocalDate.of(2026, 3, 15);
        Animal resultado = service.registrarAmamentacao(2L,
            new AnimalMaternidadeDTO(null, inicio));

        assertThat(resultado.getDataFimAmamentacaoEstimada())
            .isEqualTo(inicio.plusDays(210));
    }

    // RN-03 — Desmame efetivo muda status para RECRIA e preserva histórico
    @Test
    void confirmar_desmame_deve_mudar_status_para_recria_e_preservar_datas() {
        Animal a = animal(3L, StatusAnimal.AMAMENTANDO);
        a.setDataInicioAmamentacao(LocalDate.of(2026, 1, 1));
        when(repository.findById(3L)).thenReturn(Optional.of(a));
        when(repository.save(any())).thenAnswer(i -> i.getArgument(0));

        Animal resultado = service.confirmarDesmame(3L,
            new AnimalDesmameDTO(LocalDate.of(2026, 7, 20)));

        assertThat(resultado.getStatus()).isEqualTo(StatusAnimal.RECRIA);
        assertThat(resultado.getDataDesmameEfetivo()).isEqualTo(LocalDate.of(2026, 7, 20));
        assertThat(resultado.getDataInicioAmamentacao()).isNotNull();
    }

    // RNF-01 — Data de desmame efetivo não pode ser anterior ao início
    @Test
    void desmame_anterior_ao_inicio_amamentacao_deve_ser_rejeitado() {
        Animal a = animal(4L, StatusAnimal.AMAMENTANDO);
        a.setDataInicioAmamentacao(LocalDate.of(2026, 1, 1));
        when(repository.findById(4L)).thenReturn(Optional.of(a));

        assertThatThrownBy(() -> service.confirmarDesmame(4L,
                new AnimalDesmameDTO(LocalDate.of(2025, 12, 31))))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("anterior ao início da amamentação");
    }

    // RF-PEC-02 — Alertas retornam apenas animais dentro da janela de 30 dias
    @Test
    void alertas_de_desmame_devem_retornar_apenas_animais_dentro_da_janela() {
        LocalDate hoje = LocalDate.now();
        Animal dentro  = animal(10L, StatusAnimal.AMAMENTANDO);
        dentro.setDataFimAmamentacaoEstimada(hoje.plusDays(10));

        when(repository.findAnimaisProximosDesmame(hoje, hoje.plusDays(30)))
            .thenReturn(List.of(dentro));

        List<Animal> resultado = service.listarAnimaisProximosDesmame(30);

        assertThat(resultado).hasSize(1);
        assertThat(resultado.getFirst().getId()).isEqualTo(10L);
    }

    // RF-PEC-01 — Animal pode ser cadastrado sem vínculo de maternidade
    @Test
    void cadastro_de_animal_sem_mae_deve_ser_permitido() {
        when(repository.save(any())).thenAnswer(i -> i.getArgument(0));

        Animal resultado = service.cadastrar(new AnimalRequestDTO(
            "BRINCO-100", SexoAnimal.FEMEA,
            LocalDate.of(2025, 6, 1), null, null));

        assertThat(resultado.getMae()).isNull();
    }
}
```

### `AnimalRepositoryTest.java`

```java
package com.agrocontrol.animal;

import com.agrocontrol.animal.enums.SexoAnimal;
import com.agrocontrol.animal.enums.StatusAnimal;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.orm.jpa.DataJpaTest;
import org.springframework.test.context.ActiveProfiles;

import java.time.LocalDate;
import java.util.List;

import static org.assertj.core.api.Assertions.assertThat;

@DataJpaTest
@ActiveProfiles("test")
class AnimalRepositoryTest {

    @Autowired AnimalRepository repository;

    private Animal salvar(String brinco, StatusAnimal status, LocalDate desmame) {
        Animal a = new Animal();
        a.setIdentificador(brinco);
        a.setSexo(SexoAnimal.MACHO);
        a.setDataNascimento(LocalDate.of(2025, 1, 1));
        a.setStatus(status);
        a.setDataFimAmamentacaoEstimada(desmame);
        return repository.save(a);
    }

    @Test
    void busca_por_status_deve_retornar_apenas_animais_com_status_correspondente() {
        salvar("A1", StatusAnimal.AMAMENTANDO, null);
        salvar("A2", StatusAnimal.AMAMENTANDO, null);
        salvar("A3", StatusAnimal.EM_ENGORDA, null);

        List<Animal> resultado = repository.findByStatus(StatusAnimal.AMAMENTANDO);

        assertThat(resultado).hasSize(2)
            .extracting(Animal::getIdentificador)
            .containsExactlyInAnyOrder("A1", "A2");
    }

    @Test
    void query_de_desmame_proximo_deve_excluir_animais_fora_da_janela() {
        LocalDate hoje = LocalDate.now();
        salvar("D1", StatusAnimal.AMAMENTANDO, hoje.plusDays(10));  // dentro ✓
        salvar("D2", StatusAnimal.AMAMENTANDO, hoje.plusDays(35));  // fora ✗
        salvar("D3", StatusAnimal.AMAMENTANDO, hoje.minusDays(1)); // passado ✗

        List<Animal> resultado = repository.findAnimaisProximosDesmame(hoje, hoje.plusDays(30));

        assertThat(resultado).hasSize(1);
        assertThat(resultado.getFirst().getIdentificador()).isEqualTo("D1");
    }
}
```

---

## RN-01 · RF-PEC-03 — Lotes de Engorda e Cálculo de GMD

> **Regra RN-01:** GMD = (Peso Médio Saída − Peso Médio Entrada) ÷ Dias do Lote.

### `LoteEngordaServiceTest.java`

```java
package com.agrocontrol.lote;

import com.agrocontrol.animal.Animal;
import com.agrocontrol.animal.AnimalRepository;
import com.agrocontrol.animal.enums.StatusAnimal;
import com.agrocontrol.lote.dto.LoteFechamentoDTO;
import com.agrocontrol.lote.dto.LoteRequestDTO;
import com.agrocontrol.shared.exception.BusinessException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class LoteEngordaServiceTest {

    @Mock LoteEngordaRepository loteRepository;
    @Mock AnimalRepository animalRepository;
    @InjectMocks LoteEngordaService service;

    private LoteEngorda lote(Long id, LocalDate inicio) {
        LoteEngorda l = new LoteEngorda();
        l.setId(id);
        l.setCodigoLote("LOTE-" + id);
        l.setDataInicio(inicio);
        l.setDataFimPrevista(inicio.plusDays(120));
        l.setPesoMedioEntrada(new BigDecimal("300.00"));
        return l;
    }

    private Animal animal(Long id, StatusAnimal status) {
        Animal a = new Animal();
        a.setId(id);
        a.setStatus(status);
        return a;
    }

    // RN-01 — Cenário padrão: 100 dias, 300kg → 450kg = GMD 1.50
    @Test
    void gmd_de_100_dias_com_ganho_de_150kg_deve_ser_1_50() {
        LoteEngorda l = lote(1L, LocalDate.of(2026, 1, 1));
        l.setDataFimEfetiva(LocalDate.of(2026, 4, 11)); // 100 dias
        l.setPesoMedioSaida(new BigDecimal("450.00"));

        assertThat(service.calcularGmd(l))
            .isEqualByComparingTo(new BigDecimal("1.50"));
    }

    // RN-01 — Resultado com 2 casas decimais para valores fracionados
    @Test
    void gmd_deve_ser_arredondado_para_2_casas_decimais() {
        LoteEngorda l = lote(2L, LocalDate.of(2026, 1, 1));
        l.setDataFimEfetiva(LocalDate.of(2026, 3, 23)); // 81 dias
        l.setPesoMedioEntrada(new BigDecimal("280.00"));
        l.setPesoMedioSaida(new BigDecimal("400.00")); // 120 / 81 = 1.4814...

        BigDecimal gmd = service.calcularGmd(l);

        assertThat(gmd.scale()).isEqualTo(2);
        assertThat(gmd).isEqualByComparingTo(new BigDecimal("1.48"));
    }

    // RNF-01 — Data fim prevista anterior ao início deve ser rejeitada
    @Test
    void criar_lote_com_data_fim_anterior_ao_inicio_deve_ser_rejeitado() {
        assertThatThrownBy(() -> service.criar(new LoteRequestDTO(
                "LOTE-X",
                LocalDate.of(2026, 5, 10),
                LocalDate.of(2026, 5, 1), // anterior!
                new BigDecimal("300.00"))))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("Data fim prevista deve ser maior ou igual");
    }

    // RNF-01 — Fechamento com data efetiva anterior ao início deve ser rejeitado
    @Test
    void fechar_lote_com_data_fim_efetiva_anterior_ao_inicio_deve_ser_rejeitado() {
        when(loteRepository.findById(3L)).thenReturn(Optional.of(lote(3L, LocalDate.of(2026, 1, 1))));

        assertThatThrownBy(() -> service.fechar(3L, new LoteFechamentoDTO(
                LocalDate.of(2025, 12, 31), // anterior!
                new BigDecimal("450.00"))))
            .isInstanceOf(BusinessException.class);
    }

    // RF-PEC-03 — Alocar animal muda seu status para EM_ENGORDA
    @Test
    void alocar_animal_em_lote_deve_mudar_status_para_em_engorda() {
        when(loteRepository.findById(4L)).thenReturn(Optional.of(lote(4L, LocalDate.of(2026, 1, 1))));
        Animal a = animal(10L, StatusAnimal.RECRIA);
        when(animalRepository.findById(10L)).thenReturn(Optional.of(a));
        when(animalRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        service.alocarAnimal(4L, 10L);

        assertThat(a.getStatus()).isEqualTo(StatusAnimal.EM_ENGORDA);
        assertThat(a.getLoteEngorda().getId()).isEqualTo(4L);
    }

    // RF-PEC-03 — Animal já em lote ativo não pode ser alocado em outro
    @Test
    void alocar_animal_ja_em_lote_ativo_deve_ser_rejeitado() {
        Animal a = animal(20L, StatusAnimal.EM_ENGORDA);
        a.setLoteEngorda(lote(5L, LocalDate.of(2026, 1, 1)));

        when(loteRepository.findById(6L)).thenReturn(Optional.of(lote(6L, LocalDate.of(2026, 2, 1))));
        when(animalRepository.findById(20L)).thenReturn(Optional.of(a));

        assertThatThrownBy(() -> service.alocarAnimal(6L, 20L))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("já está alocado");
    }

    // RF-PEC-03 — Desalocar animal reverte status para RECRIA
    @Test
    void desalocar_animal_deve_reverter_status_para_recria_e_remover_vinculo() {
        LoteEngorda l = lote(7L, LocalDate.of(2026, 1, 1));
        Animal a = animal(30L, StatusAnimal.EM_ENGORDA);
        a.setLoteEngorda(l);

        when(loteRepository.findById(7L)).thenReturn(Optional.of(l));
        when(animalRepository.findById(30L)).thenReturn(Optional.of(a));
        when(animalRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        service.desalocarAnimal(7L, 30L);

        assertThat(a.getLoteEngorda()).isNull();
        assertThat(a.getStatus()).isEqualTo(StatusAnimal.RECRIA);
    }
}
```

---

## RF-AGR-01 · RF-AGR-02 — Safras e Colheitas

> **Regra:** Colheita fora da janela da safra deve ser rejeitada. Colheita válida credita o estoque automaticamente.

### `SafraServiceTest.java`

```java
package com.agrocontrol.safra;

import com.agrocontrol.safra.dto.SafraRequestDTO;
import com.agrocontrol.safra.enums.TipoSafra;
import com.agrocontrol.shared.exception.BusinessException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.time.LocalDate;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class SafraServiceTest {

    @Mock SafraRepository repository;
    @InjectMocks SafraService service;

    // RNF-01 — Data fim plantio anterior ao início deve ser rejeitada
    @Test
    void criar_safra_com_periodo_plantio_invertido_deve_ser_rejeitado() {
        assertThatThrownBy(() -> service.criar(new SafraRequestDTO(
                "Soja 2026", TipoSafra.SAFRA_PRINCIPAL, "Soja",
                LocalDate.of(2026, 5, 20), LocalDate.of(2026, 5, 10), // fim < início
                LocalDate.of(2026, 9, 1),  LocalDate.of(2026, 11, 30))))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("Data fim plantio deve ser >= data início plantio");
    }

    // RNF-01 — Data fim colheita anterior ao início deve ser rejeitada
    @Test
    void criar_safra_com_periodo_colheita_invertido_deve_ser_rejeitado() {
        assertThatThrownBy(() -> service.criar(new SafraRequestDTO(
                "Soja 2026", TipoSafra.SAFRA_PRINCIPAL, "Soja",
                LocalDate.of(2026, 1, 1),  LocalDate.of(2026, 3, 31),
                LocalDate.of(2026, 9, 15), LocalDate.of(2026, 9, 1)))) // fim < início
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("Data fim colheita deve ser >= data início colheita");
    }

    // RF-AGR-01 — Safra válida é persistida corretamente
    @Test
    void criar_safra_valida_deve_persistir_todos_os_campos() {
        when(repository.save(any())).thenAnswer(i -> i.getArgument(0));

        Safra criada = service.criar(new SafraRequestDTO(
            "Safrinha Milho 2026", TipoSafra.SAFRINHA, "Milho",
            LocalDate.of(2026, 1, 10), LocalDate.of(2026, 2, 28),
            LocalDate.of(2026, 7, 1),  LocalDate.of(2026, 9, 30)));

        assertThat(criada.getNome()).isEqualTo("Safrinha Milho 2026");
        assertThat(criada.getTipo()).isEqualTo(TipoSafra.SAFRINHA);
    }
}
```

### `ColheitaServiceTest.java`

```java
package com.agrocontrol.safra.colheita;

import com.agrocontrol.estoque.ItemEstoque;
import com.agrocontrol.estoque.ItemEstoqueRepository;
import com.agrocontrol.estoque.movimentacao.MovimentacaoEstoque;
import com.agrocontrol.estoque.movimentacao.MovimentacaoRepository;
import com.agrocontrol.estoque.movimentacao.enums.TipoMovimentacao;
import com.agrocontrol.safra.Safra;
import com.agrocontrol.safra.SafraRepository;
import com.agrocontrol.safra.colheita.dto.ColheitaRequestDTO;
import com.agrocontrol.safra.enums.TipoSafra;
import com.agrocontrol.shared.exception.BusinessException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.time.LocalDate;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class ColheitaServiceTest {

    @Mock ColheitaRepository colheitaRepository;
    @Mock SafraRepository safraRepository;
    @Mock ItemEstoqueRepository itemEstoqueRepository;
    @Mock MovimentacaoRepository movimentacaoRepository;
    @InjectMocks ColheitaService service;

    private Safra safraMilho() {
        Safra s = new Safra();
        s.setId(1L);
        s.setTipo(TipoSafra.SAFRINHA);
        s.setDataInicioColheita(LocalDate.of(2026, 7, 1));
        s.setDataFimColheita(LocalDate.of(2026, 9, 30));
        return s;
    }

    private ItemEstoque silo(BigDecimal saldo) {
        ItemEstoque i = new ItemEstoque();
        i.setId(1L);
        i.setNome("Milho - Silo 01");
        i.setQuantidadeAtual(saldo);
        return i;
    }

    // RF-AGR-02 — Colheita válida credita estoque e registra movimentação ENTRADA_COLHEITA
    @Test
    void colheita_valida_deve_creditar_estoque_e_criar_movimentacao_entrada() {
        when(safraRepository.findById(1L)).thenReturn(Optional.of(safraMilho()));
        when(itemEstoqueRepository.findById(1L)).thenReturn(Optional.of(silo(BigDecimal.ZERO)));
        when(colheitaRepository.save(any())).thenAnswer(i -> i.getArgument(0));
        when(itemEstoqueRepository.save(any())).thenAnswer(i -> i.getArgument(0));
        when(movimentacaoRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        service.registrar(new ColheitaRequestDTO(
            1L, 1L, LocalDate.of(2026, 7, 15), new BigDecimal("500.00")));

        ArgumentCaptor<ItemEstoque> itemCaptor = ArgumentCaptor.forClass(ItemEstoque.class);
        verify(itemEstoqueRepository).save(itemCaptor.capture());
        assertThat(itemCaptor.getValue().getQuantidadeAtual())
            .isEqualByComparingTo(new BigDecimal("500.00"));

        ArgumentCaptor<MovimentacaoEstoque> movCaptor = ArgumentCaptor.forClass(MovimentacaoEstoque.class);
        verify(movimentacaoRepository).save(movCaptor.capture());
        assertThat(movCaptor.getValue().getTipo()).isEqualTo(TipoMovimentacao.ENTRADA_COLHEITA);
        assertThat(movCaptor.getValue().getQuantidade()).isEqualByComparingTo(new BigDecimal("500.00"));
    }

    // RF-AGR-02 — Colheita fora da janela da safra deve ser rejeitada sem efeitos colaterais
    @Test
    void colheita_fora_da_janela_da_safra_deve_ser_rejeitada_sem_alterar_estoque() {
        when(safraRepository.findById(1L)).thenReturn(Optional.of(safraMilho())); // janela: jul-set
        when(itemEstoqueRepository.findById(1L)).thenReturn(Optional.of(silo(BigDecimal.ZERO)));

        assertThatThrownBy(() -> service.registrar(new ColheitaRequestDTO(
                1L, 1L, LocalDate.of(2026, 5, 15), // maio — fora!
                new BigDecimal("500.00"))))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("fora da janela");

        verify(movimentacaoRepository, never()).save(any());
        verify(itemEstoqueRepository, never()).save(any());
    }
}
```

---

## RN-02 · RF-EST-02 — Movimentações de Estoque

> **Regra RN-02:** Saída de estoque deve ser bloqueada quando quantidade solicitada excede saldo disponível.  
> **Regra Auditoria:** Movimentações são append-only — sem edição ou exclusão.

### `MovimentacaoServiceTest.java`

```java
package com.agrocontrol.estoque.movimentacao;

import com.agrocontrol.estoque.ItemEstoque;
import com.agrocontrol.estoque.ItemEstoqueRepository;
import com.agrocontrol.estoque.movimentacao.dto.MovimentacaoRequestDTO;
import com.agrocontrol.estoque.movimentacao.enums.TipoMovimentacao;
import com.agrocontrol.shared.exception.BusinessException;
import com.agrocontrol.shared.exception.InsufficientStockException;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.math.BigDecimal;
import java.util.Optional;

import static org.assertj.core.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class MovimentacaoServiceTest {

    @Mock MovimentacaoRepository movimentacaoRepository;
    @Mock ItemEstoqueRepository itemEstoqueRepository;
    @InjectMocks MovimentacaoService service;

    private ItemEstoque item(BigDecimal saldo) {
        ItemEstoque i = new ItemEstoque();
        i.setId(1L);
        i.setNome("Milho");
        i.setQuantidadeAtual(saldo);
        return i;
    }

    private MovimentacaoRequestDTO dto(TipoMovimentacao tipo, BigDecimal qtd) {
        return new MovimentacaoRequestDTO(1L, tipo, qtd, null, null);
    }

    // RF-EST-02 — Entrada por compra credita o saldo
    @Test
    void entrada_por_compra_deve_creditar_saldo_do_item() {
        when(itemEstoqueRepository.findById(1L)).thenReturn(Optional.of(item(new BigDecimal("100.00"))));
        when(itemEstoqueRepository.save(any())).thenAnswer(i -> i.getArgument(0));
        when(movimentacaoRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        service.registrar(dto(TipoMovimentacao.ENTRADA_COMPRA, new BigDecimal("50.00")));

        ArgumentCaptor<ItemEstoque> captor = ArgumentCaptor.forClass(ItemEstoque.class);
        verify(itemEstoqueRepository).save(captor.capture());
        assertThat(captor.getValue().getQuantidadeAtual())
            .isEqualByComparingTo(new BigDecimal("150.00"));
    }

    // RF-EST-02 — Saída por venda debita o saldo
    @Test
    void saida_por_venda_deve_debitar_saldo_do_item() {
        when(itemEstoqueRepository.findById(1L)).thenReturn(Optional.of(item(new BigDecimal("200.00"))));
        when(itemEstoqueRepository.save(any())).thenAnswer(i -> i.getArgument(0));
        when(movimentacaoRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        service.registrar(dto(TipoMovimentacao.SAIDA_VENDA, new BigDecimal("80.00")));

        ArgumentCaptor<ItemEstoque> captor = ArgumentCaptor.forClass(ItemEstoque.class);
        verify(itemEstoqueRepository).save(captor.capture());
        assertThat(captor.getValue().getQuantidadeAtual())
            .isEqualByComparingTo(new BigDecimal("120.00"));
    }

    // RN-02 — Saída maior que saldo deve ser rejeitada sem alterar estado
    @Test
    void saida_maior_que_saldo_deve_ser_rejeitada_sem_alterar_estoque() {
        when(itemEstoqueRepository.findById(1L)).thenReturn(Optional.of(item(new BigDecimal("5.00"))));

        assertThatThrownBy(() -> service.registrar(
                dto(TipoMovimentacao.SAIDA_CONSUMO_ANIMAL, new BigDecimal("10.00"))))
            .isInstanceOf(InsufficientStockException.class)
            .hasMessageContaining("Disponível: 5.0")
            .hasMessageContaining("Solicitado: 10.0");

        verify(itemEstoqueRepository, never()).save(any());
        verify(movimentacaoRepository, never()).save(any());
    }

    // RN-02 — Saída exatamente igual ao saldo deve ser permitida (limite da fronteira)
    @Test
    void saida_igual_ao_saldo_deve_ser_permitida_zerando_o_estoque() {
        when(itemEstoqueRepository.findById(1L)).thenReturn(Optional.of(item(new BigDecimal("50.00"))));
        when(itemEstoqueRepository.save(any())).thenAnswer(i -> i.getArgument(0));
        when(movimentacaoRepository.save(any())).thenAnswer(i -> i.getArgument(0));

        assertThatNoException().isThrownBy(() ->
            service.registrar(dto(TipoMovimentacao.SAIDA_VENDA, new BigDecimal("50.00"))));

        ArgumentCaptor<ItemEstoque> captor = ArgumentCaptor.forClass(ItemEstoque.class);
        verify(itemEstoqueRepository).save(captor.capture());
        assertThat(captor.getValue().getQuantidadeAtual()).isEqualByComparingTo(BigDecimal.ZERO);
    }

    // Auditoria — Movimentações são imutáveis
    @Test
    void tentativa_de_editar_movimentacao_deve_ser_rejeitada() {
        assertThatThrownBy(() -> service.editar(1L, any()))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("imutáveis");
    }

    @Test
    void tentativa_de_deletar_movimentacao_deve_ser_rejeitada() {
        assertThatThrownBy(() -> service.deletar(1L))
            .isInstanceOf(BusinessException.class)
            .hasMessageContaining("imutáveis");
    }

    // RF-EST-02 — Estorno gera movimentação oposta sem modificar o histórico original
    @Test
    void estorno_deve_criar_movimentacao_oposta_e_restaurar_saldo() {
        ItemEstoque i = item(new BigDecimal("70.00"));
        MovimentacaoEstoque original = new MovimentacaoEstoque();
        original.setId(1L);
        original.setItemEstoque(i);
        original.setTipo(TipoMovimentacao.SAIDA_VENDA);
        original.setQuantidade(new BigDecimal("30.00"));

        when(movimentacaoRepository.findById(1L)).thenReturn(Optional.of(original));
        when(itemEstoqueRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));
        when(movimentacaoRepository.save(any())).thenAnswer(inv -> inv.getArgument(0));

        service.estornar(1L);

        ArgumentCaptor<MovimentacaoEstoque> movCaptor = ArgumentCaptor.forClass(MovimentacaoEstoque.class);
        verify(movimentacaoRepository, times(1)).save(movCaptor.capture());
        assertThat(movCaptor.getValue().getTipo()).isEqualTo(TipoMovimentacao.ENTRADA_COMPRA);
        assertThat(movCaptor.getValue().getQuantidade()).isEqualByComparingTo(new BigDecimal("30.00"));

        ArgumentCaptor<ItemEstoque> itemCaptor = ArgumentCaptor.forClass(ItemEstoque.class);
        verify(itemEstoqueRepository).save(itemCaptor.capture());
        assertThat(itemCaptor.getValue().getQuantidadeAtual())
            .isEqualByComparingTo(new BigDecimal("100.00")); // 70 + 30
    }
}
```

---

## Testes de Fluxo — Integração Ponta a Ponta

### `PecuariaFluxoTest.java`

```java
package com.agrocontrol.integration;

import com.agrocontrol.animal.dto.*;
import com.agrocontrol.animal.enums.SexoAnimal;
import com.agrocontrol.lote.dto.*;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.MvcResult;
import org.springframework.transaction.annotation.Transactional;

import java.math.BigDecimal;
import java.time.LocalDate;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class PecuariaFluxoTest {

    @Autowired MockMvc mockMvc;
    @Autowired ObjectMapper mapper;

    @Test
    @WithMockUser(roles = "ADMIN")
    void ciclo_completo_bezerro_amamentacao_desmame_engorda_fechamento_lote() throws Exception {
        // 1. Cadastrar animal
        String dtoAnimal = mapper.writeValueAsString(new AnimalRequestDTO(
            "BRINCO-001", SexoAnimal.MACHO, LocalDate.of(2025, 6, 1), null, null));

        MvcResult res = mockMvc.perform(post("/api/animais")
                .contentType(MediaType.APPLICATION_JSON).content(dtoAnimal))
            .andExpect(status().isCreated()).andReturn();

        Long animalId = mapper.readTree(res.getResponse().getContentAsString()).get("id").asLong();

        // 2. Registrar amamentação — deve calcular desmame em 210 dias
        String dtoMaternidade = mapper.writeValueAsString(
            new AnimalMaternidadeDTO(null, LocalDate.of(2026, 1, 1)));

        mockMvc.perform(put("/api/animais/{id}/maternidade", animalId)
                .contentType(MediaType.APPLICATION_JSON).content(dtoMaternidade))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.status").value("AMAMENTANDO"))
            .andExpect(jsonPath("$.dataFimAmamentacaoEstimada").value("2026-08-01"));

        // 3. Confirmar desmame — status muda para RECRIA
        String dtoDesmame = mapper.writeValueAsString(
            new AnimalDesmameDTO(LocalDate.of(2026, 7, 20)));

        mockMvc.perform(put("/api/animais/{id}/desmame", animalId)
                .contentType(MediaType.APPLICATION_JSON).content(dtoDesmame))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.status").value("RECRIA"));

        // 4. Criar lote e alocar animal — status muda para EM_ENGORDA
        String dtoLote = mapper.writeValueAsString(new LoteRequestDTO(
            "LOTE-2026-01", LocalDate.of(2026, 1, 1),
            LocalDate.of(2026, 5, 1), new BigDecimal("300.00")));

        MvcResult resLote = mockMvc.perform(post("/api/lotes")
                .contentType(MediaType.APPLICATION_JSON).content(dtoLote))
            .andExpect(status().isCreated()).andReturn();

        Long loteId = mapper.readTree(resLote.getResponse().getContentAsString()).get("id").asLong();

        mockMvc.perform(put("/api/lotes/{loteId}/animais/{animalId}", loteId, animalId))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.status").value("EM_ENGORDA"));

        // 5. Fechar lote — RN-01: GMD deve ser 1.50 kg/dia
        String dtoFechamento = mapper.writeValueAsString(new LoteFechamentoDTO(
            LocalDate.of(2026, 4, 11), // 100 dias
            new BigDecimal("450.00")));

        mockMvc.perform(put("/api/lotes/{id}/fechar", loteId)
                .contentType(MediaType.APPLICATION_JSON).content(dtoFechamento))
            .andExpect(status().isOk())
            .andExpect(jsonPath("$.gmd").value(1.50));
    }
}
```

### `AgricolaEstoqueFluxoTest.java`

```java
package com.agrocontrol.integration;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

import static org.hamcrest.Matchers.containsString;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class AgricolaEstoqueFluxoTest {

    @Autowired MockMvc mockMvc;

    // RF-AGR-02 — Colheita válida credita estoque e cria movimentação
    @Test
    @WithMockUser(roles = "OPERADOR")
    void colheita_dentro_da_janela_deve_creditar_estoque_automaticamente() throws Exception {
        // Safra e item pré-criados via fixture (IDs 1 e 1)
        String json = """
            { "safraId":1, "itemEstoqueId":1,
              "dataColheita":"2026-07-15", "quantidadeProduzida":500.00 }
            """;

        mockMvc.perform(post("/api/safras/1/colheitas")
                .contentType(MediaType.APPLICATION_JSON).content(json))
            .andExpect(status().isCreated());

        mockMvc.perform(get("/api/estoque/1"))
            .andExpect(jsonPath("$.quantidadeAtual").value(500.00));

        mockMvc.perform(get("/api/estoque/movimentacoes?itemEstoqueId=1"))
            .andExpect(jsonPath("$.content[0].tipo").value("ENTRADA_COLHEITA"))
            .andExpect(jsonPath("$.content[0].quantidade").value(500.00));
    }

    // RF-AGR-02 — Colheita fora da janela retorna 422 e não altera o estoque
    @Test
    @WithMockUser(roles = "OPERADOR")
    void colheita_fora_da_janela_deve_retornar_422_sem_efeito_no_estoque() throws Exception {
        String json = """
            { "safraId":1, "itemEstoqueId":1,
              "dataColheita":"2026-05-15", "quantidadeProduzida":500.00 }
            """;

        mockMvc.perform(post("/api/safras/1/colheitas")
                .contentType(MediaType.APPLICATION_JSON).content(json))
            .andExpect(status().isUnprocessableEntity())
            .andExpect(jsonPath("$.message", containsString("fora da janela")));

        mockMvc.perform(get("/api/estoque/1"))
            .andExpect(jsonPath("$.quantidadeAtual").value(0.00));
    }
}
```

### `EstoqueFluxoTest.java`

```java
package com.agrocontrol.integration;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.transaction.annotation.Transactional;

import static org.hamcrest.Matchers.containsString;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
@Transactional
class EstoqueFluxoTest {

    @Autowired MockMvc mockMvc;

    // RN-02 — Saída maior que saldo retorna 422 e saldo permanece intacto
    @Test
    @WithMockUser(roles = "OPERADOR")
    void saida_maior_que_saldo_retorna_422_e_nao_altera_estoque() throws Exception {
        // Saldo do item 1 = 5.00 (pré-configurado via fixture)
        String json = """
            { "itemEstoqueId":1, "tipo":"SAIDA_CONSUMO_ANIMAL",
              "quantidade":10.00, "loteEngordaId":1 }
            """;

        mockMvc.perform(post("/api/estoque/movimentacoes")
                .contentType(MediaType.APPLICATION_JSON).content(json))
            .andExpect(status().isUnprocessableEntity())
            .andExpect(jsonPath("$.message", containsString("Disponível: 5.0")));

        mockMvc.perform(get("/api/estoque/1"))
            .andExpect(jsonPath("$.quantidadeAtual").value(5.00));
    }

    // Auditoria — Endpoints de edição e exclusão de movimentações não devem existir
    @Test
    @WithMockUser(roles = "ADMIN")
    void movimentacoes_nao_devem_aceitar_delete_ou_put() throws Exception {
        mockMvc.perform(delete("/api/estoque/movimentacoes/1"))
            .andExpect(status().isMethodNotAllowed());

        mockMvc.perform(put("/api/estoque/movimentacoes/1")
                .contentType(MediaType.APPLICATION_JSON).content("{}"))
            .andExpect(status().isMethodNotAllowed());
    }
}
```

### `SegurancaTest.java`

```java
package com.agrocontrol.integration;

import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.context.SpringBootTest;
import org.springframework.http.MediaType;
import org.springframework.security.test.context.support.WithMockUser;
import org.springframework.test.context.ActiveProfiles;
import org.springframework.test.web.servlet.MockMvc;

import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@SpringBootTest
@AutoConfigureMockMvc
@ActiveProfiles("test")
class SegurancaTest {

    @Autowired MockMvc mockMvc;

    @Test
    void requisicao_sem_token_deve_retornar_401() throws Exception {
        mockMvc.perform(get("/api/animais")).andExpect(status().isUnauthorized());
    }

    @Test
    @WithMockUser(roles = "VIEWER")
    void viewer_nao_pode_criar_registros() throws Exception {
        mockMvc.perform(post("/api/animais")
                .contentType(MediaType.APPLICATION_JSON).content("{}"))
            .andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "OPERADOR")
    void operador_nao_pode_deletar_registros() throws Exception {
        mockMvc.perform(delete("/api/animais/1")).andExpect(status().isForbidden());
    }

    @Test
    @WithMockUser(roles = "ADMIN")
    void admin_tem_acesso_completo_a_todos_os_endpoints() throws Exception {
        mockMvc.perform(get("/api/animais")).andExpect(status().isOk());
    }

    @Test
    @WithMockUser(roles = "VIEWER")
    void viewer_pode_acessar_endpoints_de_leitura() throws Exception {
        mockMvc.perform(get("/api/animais")).andExpect(status().isOk());
        mockMvc.perform(get("/api/estoque")).andExpect(status().isOk());
        mockMvc.perform(get("/api/lotes")).andExpect(status().isOk());
    }
}
```

---

## Mapa Requisito → Arquivo de Teste

| Requisito | Arquivo |
|---|---|
| RN-01 GMD | `LoteEngordaServiceTest`, `PecuariaFluxoTest` |
| RN-02 Saldo insuficiente | `MovimentacaoServiceTest`, `EstoqueFluxoTest` |
| RN-03 Desmame / Status | `AnimalServiceTest`, `PecuariaFluxoTest` |
| RNF-01 Datas inválidas | `AnimalServiceTest`, `LoteEngordaServiceTest`, `SafraServiceTest` |
| RF-PEC-01/02/03 | `AnimalServiceTest`, `AnimalRepositoryTest`, `LoteEngordaServiceTest` |
| RF-AGR-01/02 | `SafraServiceTest`, `ColheitaServiceTest`, `AgricolaEstoqueFluxoTest` |
| RF-EST-02 + Auditoria | `MovimentacaoServiceTest`, `EstoqueFluxoTest` |
| Segurança / Roles | `SegurancaTest` |
