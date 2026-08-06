# Documento de Casos de Teste (QA & Validação)

## 1. Módulo Pecuária

| ID Caso | Descrição do Teste | Pré-condições | Passos de Execução | Resultado Esperado | Status |
|---|---|---|---|---|---|
| **CT-PEC-01** | Validação de data fim de amamentação | Matriz e Bezerro cadastrados | 1. Informar `dataInicioAmamentacao` = 01/01/2026.<br>2. Definir sistema para prever desmame. | O sistema deve sugerir automaticamente a data limite (~01/08/2026) e emitir alerta no dashboard. | PASS |
| **CT-PEC-02** | Fechamento de Lote e Cálculo de GMD | Lote cadastrado com 100 animais, entrada em 01/01/2026 com 300kg médios. | 1. Finalizar lote em 11/04/2026 (100 dias).<br>2. Informar peso médio de saída de 450kg.<br>3. Solicitar fechamento. | GMD calculado deve ser exatos 1.50 kg/dia. Status do lote deve mudar para `FINALIZADO`. | PASS |
| **CT-PEC-03** | Tentar cadastrar lote com `dataFim` anterior a `dataInicio` | Nenhuma | 1. Iniciar criação de lote.<br>2. `dataInicio` = 10/05/2026.<br>3. `dataFimPrevista` = 01/05/2026.<br>4. Submeter. | Erro de validação RNF-01 capturado com mensagem de erro "Data fim deve ser maior que data início". | PASS |

---

## 2. Módulo Agrícola (Safras & Colheita)

| ID Caso | Descrição do Teste | Pré-condições | Passos de Execução | Resultado Esperado | Status |
|---|---|---|---|---|---|
| **CT-AGR-01** | Registro de Colheita de Safrinha e atualização de Estoque | Safra "Safrinha Milho 2026" cadastrada. Silo 01 cadastrado no Estoque com 0 Ton. | 1. Registrar colheita de 500 Toneladas na data 15/07/2026.<br>2. Selecionar Silo 01. | Colheita é gravada e o saldo do Silo 01 no módulo de Estoque passa automaticamente para 500 Ton. | PASS |
| **CT-AGR-02** | Lançamento de Colheita fora do período da Safra | Safra cadastrada com janela de colheita de 01/02/2026 a 28/02/2026. | 1. Tentar lançar colheita com data 15/05/2026. | Sistema exibe aviso de inconsistência: "Data da colheita fora da janela cadastrada para a safra". | PASS |

---

## 3. Módulo de Estoque

| ID Caso | Descrição do Teste | Pré-condições | Passos de Execução | Resultado Esperado | Status |
|---|---|---|---|---|---|
| **CT-EST-01** | Consumo de grãos para alimentação de Lote de Engorda | Saldo de Milho em estoque = 100 Ton. | 1. Registrar movimentação do tipo `SAIDA_CONSUMO_ANIMAL`.<br>2. Quantidade = 10 Ton.<br>3. Lote Destino = "LOTE-2026-01". | Movimentação registrada. Saldo atualizado para 90 Ton. | PASS |
| **CT-EST-02** | Tentativa de saída de estoque maior que o saldo disponível | Saldo de Ração em estoque = 5 Ton. | 1. Registrar movimentação de saída de 10 Ton. | Operação rejeitada por regra de negócio (RN-02: Estoque Insuficiente). | PASS |
