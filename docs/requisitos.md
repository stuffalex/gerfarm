# Documento de Requisitos - Sistema de Gestão Agropecuária (AgroControl)

## 1. Visão Geral do Produto
O **AgroControl** é um sistema integrado para gestão de fazendas de gado de corte e produção agrícola (Safras/Safrinhas). O sistema abrange a rastreabilidade animal, manejo reprodutivo (nascimentos/amamentação), controle temporal de lotes de engorda, colheitas por safra, e movimentações unificadas de estoque.

---

## 2. Escopo e Objetivos
* **Pecuária:** Gerenciar ciclo de vida do gado, maternidade (mãe x bezerro), tempo de amamentação e engorda por lote.
* **Agricultura:** Acompanhar cronograma de safra e safrinha, registro de colheitas e destino dos grãos.
* **Estoque:** Registrar entradas e saídas de grãos, insumos e consumo animal com rastro auditável.

---

## 3. Requisitos Funcionais (RF)

### 3.1. Módulo Pecuário
* **RF-PEC-01: Cadastro de Animais**
  * O sistema deve cadastrar animais com brinco/RFID, sexo, raça, data de nascimento e peso inicial.
* **RF-PEC-02: Vínculo Maternidade e Amamentação**
  * O sistema deve permitir associar a matriz (mãe) ao bezerro recém-nascido.
  * O sistema deve registrar a data de início da amamentação e calcular a data prevista de desmame (ex: 210 dias).
  * O sistema deve emitir alertas para animais próximos da data de desmame.
* **RF-PEC-03: Gestão de Lotes de Engorda**
  * O sistema deve permitir criar lotes de engorda com `dataInicio` e `dataFimPrevista`.
  * O sistema deve permitir alocar/desalocar animais nos lotes.
  * O sistema deve registrar o fechamento do lote (`dataFimEfetiva`), peso final e calcular o Ganho Médio Diário (GMD).

### 3.2. Módulo Agrícola (Grãos e Safras)
* **RF-AGR-01: Gestão de Safras e Safrinhas**
  * O sistema deve permitir cadastrar safras especificando o tipo (`SAFRA_PRINCIPAL` ou `SAFRINHA`), cultura (Soja, Milho, etc.), `dataInicioPlantio`, `dataFimPlantio`, `dataInicioColheita` e `dataFimColheita`.
* **RF-AGR-02: Registro de Colheita**
  * O sistema deve registrar colheitas associadas a uma safra, informando data, quantidade colhida (toneladas/sacas) e silo/depósito de destino.

### 3.3. Módulo de Estoque
* **RF-EST-01: Controle de Itens de Estoque**
  * O sistema deve cadastrar itens categorizados por `GRAO`, `INSUMO`, `SUPLEMENTO` e `MEDICAMENTO`.
* **RF-EST-02: Movimentação de Entrada e Saída**
  * O sistema deve creditar estoque automaticamente ao registrar uma colheita ou compra.
  * O sistema deve permitir registrar saídas por venda ou consumo animal (ex: uso de milho da safrinha para ração do lote de engorda).

---

## 4. Requisitos Não Funcionais (RNF)

* **RNF-01: Integridade Temporal**
  * Todas as datas de fim (`dataFim`, `dataFimColheita`, `dataDesmame`) devem ser estritamente maiores ou iguais às respectivas datas de início.
* **RNF-02: Desempenho e Disponibilidade**
  * Respostas de consultas de estoque e lote devem ocorrer em menos de 500ms.
* **RNF-03: Compatibilidade e Tecnologia**
  * Backend desenvolvido em **Java 25** com **Spring Boot**.
  * Frontend desenvolvido em **Angular**.
  * Banco de Dados relacional **PostgreSQL** com suporte a JPA/Hibernate.

---

## 5. Regras de Negócio (RN)

* **RN-01 (GMD):** O Ganho Médio Diário é calculado como `(Peso Final - Peso Inicial) / (Data Fim Efetiva - Data Início)`.
* **RN-02 (Estoque Insuficiente):** Uma movimentação de saída por consumo animal não pode ser realizada se a quantidade solicitada exceder o saldo atual em estoque.
* **RN-03 (Desmame Automático):** Ao confirmar o desmame efetivo, o status do bezerro deve mudar de `AMAMENTANDO` para `RECRIA` ou `ENGORDA`.
