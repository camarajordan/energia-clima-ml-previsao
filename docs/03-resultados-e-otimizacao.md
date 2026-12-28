# Resultados, Interpretação e Otimização (Etapas 5 e 6)

Este documento consolida os achados da Etapa 5 (`analise_resultados.md`) e o fechamento técnico e gerencial da Etapa 6 (`Otimizacao.md`), incluindo o conteúdo da apresentação interativa final (14 slides).

---

## 1. Estudo de Ablação (`H1`, `H3` e `H4`)

Avaliação do impacto de remover cada grupo de variáveis no teste de 2024:

| Cenário | GB MAE (MWmed) | GB RMSE (MWmed) | GB R² | GB MAPE (%) | RF MAE (MWmed) | RF MAPE (%) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **Completo (Clima + Calendário + Histórico)** | **424,74** | **691,18** | **0,9978** | **2,20%** | 577,26 | 3,09% |
| Sem variáveis climáticas (`H1`) | 570,90 | 952,18 | 0,9958 | 2,67% | 543,65 | 2,67% |
| Sem Calendário / Feriados (`H3`) | 783,73 | 1.280,54 | 0,9923 | 3,67% | 801,68 | 3,95% |
| Sem Histórico Recente / lags (`H3` e `H4`) | 632,06 | 859,09 | 0,9965 | 3,79% | 1.024,53 | 5,41% |

- **Clima (`H1`):** remover os dados meteorológicos do INMET eleva o `MAE` do Gradient Boosting em `+34,4%` e o `RMSE` em `+37,8%`. No Random Forest, a imputação pela mediana adicionou ruído, fazendo o erro cair levemente ao retirar o clima (`3,09%` para `2,67%`).
- **Calendário e histórico (`H3`):** excluir dia da semana e feriados eleva o `MAE` do Gradient Boosting em `+84,5%`; excluir os lags leva o `MAPE` a `3,79%`.
- **Não linearidade (`H4`):** sem defasagens (apenas clima e calendário), a Regressão Linear tem `8,19%`, o Random Forest cai para `5,41%` e o Gradient Boosting chega a `3,79%`.

---

## 2. Importância das Variáveis por Permutação (`H5`)

Aumento do `MAPE` (em pontos percentuais) ao embaralhar cada coluna no teste de 2024, excluindo `id_subsistema` (que troca a escala regional):

| Ordem | Variável | Bloco | ΔMAPE GB (p.p.) | ΔMAPE RF (p.p.) |
| :---: | :--- | :--- | ---: | ---: |
| 1 | `carga_lag_1` | Defasagem | +19,03 p.p. | +12,06 p.p. |
| 2 | `carga_lag_7` | Defasagem | +5,33 p.p. | +11,99 p.p. |
| 3 | `dia_semana` | Calendário | +3,24 p.p. | +2,26 p.p. |
| 4 | `carga_media_7d` | Defasagem | +0,99 p.p. | +21,23 p.p. |
| 5 | `temp_max` | Clima (INMET) | +0,51 p.p. | 0,00 p.p. |
| 6 | `feriado` | Calendário | +0,33 p.p. | +0,12 p.p. |
| 7 | `temp_media` | Clima (INMET) | +0,29 p.p. | 0,00 p.p. |
| 8 a 12 | `dia_ano`, `temp_min`, `radiacao_global`, `mes`, `vento_vel_media` | Clima / Calendário | +0,01 a +0,06 p.p. | ≤ 0,00 p.p. |

O Random Forest concentrou o peso nas defasagens e zerou a contribuição das temperaturas máxima e média, enquanto o Gradient Boosting usou o histórico para ancorar a escala e acionou `temp_max`, `feriado` e `temp_media` para ajustar choques climáticos e de calendário.

---

## 3. Resposta Não Linear à Temperatura e Eventos de 2024

Mantendo os demais preditores constantes nos dias úteis de 2024 e variando apenas a temperatura média simulada entre `14 °C` e `32 °C`, a variação aprendida pelo Gradient Boosting foi:

- **Sudeste/Centro-Oeste (`SE`):** `+14,8%` (disparo forte acima de `24 °C`)
- **Sul (`S`):** `+9,6%`
- **Nordeste (`NE`):** `+2,4%`
- **Norte (`N`):** `+1,8%`

### Decomposição do dia real `12/03/2024` (SE, máxima de `31,3 °C`)

1. Base em fim de semana com clima ameno (`20 °C`): `41,36 mil MWmed`.
2. Rotina de dia útil (terça-feira): `+3,76 mil MWmed` (subtotal `45,12 mil MWmed`).
3. Onda de calor real (`31,3 °C`): `+4,09 mil MWmed` (previsão final `49,21 mil MWmed`).
4. Carga real do ONS: `49,39 mil MWmed` (diferença de `176,7 MWmed`, ou `0,36%`).

### Distribuição dos `1.464` erros absolutos diários (Gradient Boosting)

- **Mediana:** `232,1 MWmed`
- **Q3 (75% dos dias):** `521,1 MWmed`
- **P95:** `1.580,7 MWmed` (máximo de `4.186,1 MWmed`)

No diagnóstico de resíduos, o ponto mais distante nos gráficos 3D do Sudeste foi a segunda-feira **`08/01/2024`**: sua referência semanal (`carga_lag_7`) apontou para **`01/01/2024`** (feriado de Confraternização Universal, `35,1 mil MWmed`), gerando diferença de `+12,0 mil MWmed` frente à carga útil normal (`47,1 mil MWmed`).

---

## 4. Governança, LGPD e Roteiro da Etapa 6 (`Otimizacao.md`)

- **LGPD:** todas as bases são públicas e agregadas por subsistema ou estação meteorológica (`ONS`, `INMET` e `IBGE`), sem dados pessoais ou identificadores individuais de consumidores.
- **Segurança e reprodutibilidade:** credenciais AWS isoladas fora do Git; código versionado no repositório oficial da equipe; divisão temporal sem embaralhamento.
- **Evoluções mapeadas para produção:**
  1. Tratamento de dias úteis pós-feriado (`feriado_lag_7`, `feriado_lag_1`, `ponte_feriado` e `carga_lag_14_util`).
  2. Atributos termodinâmicos `CDD_24 = max(0, temp_media - 24)` (acumulado em 3 e 7 dias) e `HDD_18 = max(0, 18 - temp_media)` para o Sul, além de detecção de outliers e regressão quantílica (`P10` a `P90`).
  3. Arquitetura híbrida (tendência linear + Gradient Boosting nos resíduos), restrições monotônicas positivas acima de `24 °C` em `LightGBM`/`XGBoost` e retreinamento `walk-forward`.
  4. Materialização de `gold_carga_clima_subsistema_diario` no Athena, Feature Store temporal, orquestração `D+1` e monitoramento de drift por subsistema (ex.: `MLflow`).
  5. Expansão multi-target para geração solar, eólica e hidrelétrica (`H2`).
- **Apresentação interativa final (14 slides, 27/11/2026):** publicada em https://energiaclimapuc2026.z15.web.core.windows.net/ (construída com Quarto, Reveal.js, Manim e Plotly).
