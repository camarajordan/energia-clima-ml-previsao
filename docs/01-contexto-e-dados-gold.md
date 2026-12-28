# Contexto, Fontes e Camada Gold (Etapas 1 a 3)

Este documento resume os artefatos originais das Etapas 1, 2 e 3 do projeto **Energia & Clima — Modelagem Preditiva (Eixo 5, 2026/2)**, bem como a captura inicial do `README.md` entregue na Etapa 1.

---

## 1. Contexto e Problema

O projeto dá continuidade à infraestrutura de Big Data na AWS estruturada no Eixo 4 (`db_energia_clima_puc`), tendo o **Operador Nacional do Sistema Elétrico (ONS)** como cliente fictício. O foco saiu da análise descritiva histórica para a modelagem preditiva: usar séries climáticas, hidrológicas e elétricas para antecipar a carga de energia nos quatro subsistemas do Sistema Interligado Nacional (`SE`, `S`, `NE` e `N`).

A captura da Etapa 1 (`t1_17817691_websnappr20260824-819869-w9sbmg.png`) registra os integrantes (Dayane Martins de Brito, Jordan Machado Camara, Luiz Augusto dos Santos Junior e Samuel Natã de Oliveira Moura), o orientador (Prof. Cristiano Geraldo Teixeira Silva) e o roteiro de documentação em seis etapas.

---

## 2. Fontes Públicas e Arquitetura Medalhão

| Fonte | Forma de acesso | Principais dados | Papel na solução |
| :--- | :--- | :--- | :--- |
| **ONS** | Dados públicos (Amazon S3) | Carga diária, geração, capacidade instalada e hidrologia | Variáveis energéticas e alvo (`val_cargaenergiamwmed`) |
| **INMET** | Dados públicos (Google BigQuery para S3 em Parquet) | Temperatura, precipitação, vento e radiação solar | Variáveis climáticas agregadas para grão diário |
| **IBGE** | Dados públicos (API) | Municípios, UFs e regiões | Padronização geográfica e vínculo UF para Subsistema |

O pipeline original separa os dados em três camadas:

- **Bronze (Amazon S3):** preservação dos arquivos próximos ao formato de origem.
- **Silver (AWS Glue / PySpark):** padronização de nomes, tipos, fuso horário e datas (`event_date`), escrita em Parquet particionado por ano e mês.
- **Gold (Amazon Athena / Glue Data Catalog):** modelo dimensional integrado para BI e Machine Learning.

---

## 3. Hipóteses Definidas na Etapa 1 (`H1` a `H5`)

| Hipótese | Descrição | Escopo nesta entrega |
| :--- | :--- | :--- |
| **H1** | Incorporar variáveis climáticas aos dados históricos de carga melhora a previsão da demanda elétrica. | Avaliada (ablação sem clima). |
| **H2** | Precipitação, vazão e armazenamento explicam e preveem a geração hidrelétrica. | Fora desta frente focada em carga (`val_cargaenergiamwmed`). |
| **H3** | Atributos temporais (mês, dia da semana, sazonalidade e defasagens) aumentam a capacidade preditiva. | Avaliada (ablação sem calendário e sem defasagens). |
| **H4** | Modelos não lineares superam modelos lineares simples. | Avaliada (comparação direta com e sem defasagens). |
| **H5** | A importância das variáveis identifica quais fatores climáticos e temporais pesam mais na previsão. | Avaliada (importância por permutação no teste de 2024). |

---

## 4. Volume e Qualidade da Camada Gold

Ao final do pré-processamento (Etapa 3), a camada Gold consolidou **7 tabelas** e **2.561.702 registros**:

| Tabela | Registros |
| :--- | ---: |
| `gold_dim_localizacao` | 633 |
| `gold_dim_tempo` | 3.289 |
| `gold_dim_usina` | 4.026 |
| `gold_fato_carga` | 13.152 |
| `gold_fato_clima` | 1.703.674 |
| `gold_fato_geracao` | 231.126 |
| `gold_fato_hidrologia` | 605.802 |
| **Total** | **2.561.702** |

### Indicadores de qualidade verificados na entrega

- **Consistência Silver para Gold:** 0 diferenças de contagem nas tabelas validadas.
- **Integridade de chaves:** 0 chaves nulas nas dimensões e fatos principais.
- **Cobertura temporal elétrica (2016 a 2024):** 3.288 dias contínuos (0 dias faltantes em carga, geração e hidrologia).
- **Valores ausentes no INMET (preservados na Gold):**
  - Precipitação: `364.704` nulos (`21,41%`)
  - Velocidade média do vento: `311.196` nulos (`18,27%`)
  - Radiação global: `279.592` nulos (`16,41%`)
  - Temperatura: `255.041` nulos (`14,97%`)
- **Estações meteorológicas:** `633` na dimensão de localização (`472` com alta cobertura temporal).
- **Valores de temperatura fora da faixa de referência:** `1.005` ocorrências identificadas (333 em máxima, 336 em média e 336 em mínima), filtradas na query SQL de `preparacao.py`.
- **Dias sem leitura climática no cruzamento por subsistema:** `1.084` ocorrências subsistema-dia preservadas via `LEFT JOIN` para manter a continuidade do calendário e das defasagens temporais.
