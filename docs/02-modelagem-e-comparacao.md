# Modelagem e Comparação de Algoritmos (Etapa 4)

A Etapa 4 foi entregue em duas frentes complementares: um baseline mensal simples (`modelo2.py`) e a comparação de modelos na granularidade diária integrando clima do INMET e histórico recente (`comparacao_modelos/`).

---

## 1. Parte I: Baseline Mensal (`modelo2.py`)

O script `modelo2.py` consulta `gold_fato_carga` no Amazon Athena (`2016` a `2024`) e agrega os `13.152` registros diários em `432` médias mensais (`108` por subsistema). O ajuste aplica regressão linear por mínimos quadrados individualmente em cada subsistema usando apenas tendência temporal e dummies de mês (sem clima).

- **Divisão cronológica:** treino `2016` a `2022`, teste `2023` a `2024` e projeção para `2025`.
- **Resultado no teste (MAPE):**

| Subsistema | MAPE Regressão Mensal | MAPE Baseline (mesmo mês do ano anterior) |
| :--- | ---: | ---: |
| Sul | 7,09% | 8,09% |
| Sudeste/Centro-Oeste | 7,47% | 6,82% |
| Nordeste | 8,56% | 7,66% |
| Norte | 16,09% | 10,83% |

A regressão mensal superou o baseline apenas no Sul. Médias mensais suavizaram extremos térmicos e feriados, motivando a migração para a escala diária.

---

## 2. Parte II: Base Diária e Protocolo sem Vazamento (`preparacao.py`)

O módulo `comparacao_modelos/preparacao.py` cruza `gold_fato_carga` com a média diária por subsistema de `gold_fato_clima` e `gold_dim_localizacao` no Amazon Athena (`2016-01-01` a `2024-12-31`), filtrando leituras anômalas em SQL (ex.: temperatura média fora de `-10 °C` a `50 °C` e radiação fora de `0` a `4.500 kJ/m²`).

### Grupos de variáveis construídos

- **Categóricas:** `id_subsistema`, `dia_semana`, `mes`.
- **Clima (INMET):** `temp_max`, `temp_media`, `temp_min`, `precipitacao_total`, `radiacao_global`, `vento_vel_media`, `temp_media_lag_1` e `temp_media_3d`.
- **Calendário:** `feriado` (via `holidays.Brazil`, cobrindo feriados públicos e pontos facultativos como Carnaval e Corpus Christi), `dia_ano` e `tendencia`.
- **Defasagens causais da carga (lags):** `carga_lag_1`, `carga_lag_7` e `carga_media_7d` (com `shift(1).rolling(7)` por subsistema, sem olhar para o futuro).

### Divisão cronológica (`modo="2024"`)

| Etapa | Período | Registros | Papel |
| :--- | :--- | ---: | :--- |
| Treino inicial | `2016` a `2022` | 10.200 | Ajuste durante busca de hiperparâmetros |
| Validação | `2023` | 1.460 | Seleção de hiperparâmetros sem tocar em 2024 |
| Retreinamento | `2016` a `2023` | 11.660 (c/ lags) / 11.688 (s/ lags) | Incorporação do histórico mais recente |
| Teste holdout | `2024` | 1.464 | Avaliação final nos 4 subsistemas |

---

## 3. Modelos Avaliados e Hiperparâmetros

Para equilibrar a diferença de escala entre o Sudeste/Centro-Oeste (cerca de `44,5 mil MWmed` em 2024) e o Norte (cerca de `7,8 mil MWmed`), os modelos em árvore e a regressão com defasagens usam `TransformedTargetRegressor` com `np.log` e `np.exp`.

- **Regressão Linear diária sem lags (`01_regressao_linear.py`):** `SimpleImputer(median)` + `StandardScaler` + `OneHotEncoder(drop="first")` + `LinearRegression`.
- **Regressão Linear + Lags log-log (`03_random_forest.py`):** alvo e defasagens em escala logarítmica.
- **Random Forest (`03_random_forest.py`):** `n_estimators=400`, `max_features=0.7`, `min_samples_leaf=5` (`MAPE` validação `2023`: `3,19%`; treino `2016-2023`: `1,17%`, `R² = 0,9992`).
- **Gradient Boosting (`02_gradient_boosting.py`):** `HistGradientBoostingRegressor` com `OrdinalEncoder`, tratamento nativo de ausentes, `learning_rate=0.03`, `max_iter=400`, `max_leaf_nodes=15`, `min_samples_leaf=10` (`MAPE` validação `2023`: `3,57%`; treino `2016-2023`: `1,57%`, `R² = 0,9989`).
- **Baseline ingênuo semanal:** repetição direta de `carga_lag_7`.

---

## 4. Placar Global e por Subsistema no Teste de 2024

### Métricas globais (`1.464` dias nos 4 subsistemas)

| Modelo | MAE (MWmed) | RMSE (MWmed) | R² | MAPE (%) |
| :--- | ---: | ---: | ---: | ---: |
| **Gradient Boosting (Vencedor)** | **424,74** | **691,18** | **0,9978** | **2,20%** |
| Regressão Linear + Lags (log) | 499,06 | 769,97 | 0,9972 | 2,77% |
| Random Forest | 577,26 | 908,39 | 0,9961 | 3,09% |
| Baseline Ingênuo (`carga_lag_7`) | 961,80 | 1.684,20 | 0,9867 | 4,48% |
| Regressão Linear (clima, sem lags) | 1.793,38 | 2.899,57 | 0,9607 | 8,19% |

### MAPE (%) por subsistema em 2024

| Subsistema | Temp. Média 2024 | Carga Média 2024 | Linear s/ lags | Linear + Lags | Ingênuo (lag 7) | Random Forest | Gradient Boosting |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: |
| **Sudeste/Centro-Oeste (SE)** | 23,7 °C | 44,5 mil MWmed | 10,35% | 2,17% | 5,11% | 2,59% | **1,98%** |
| **Sul (S)** | 19,4 °C | 13,5 mil MWmed | 7,15% | 4,08% | 7,23% | 4,16% | **2,99%** |
| **Nordeste (NE)** | 26,3 °C | 13,1 mil MWmed | 5,16% | 2,04% | 3,00% | 2,14% | **1,86%** |
| **Norte (N)** | 27,3 °C | 7,8 mil MWmed | 10,10% | 2,80% | 2,56% | 3,46% | **1,96%** |
