# Energia & Clima — Modelagem Preditiva (ML)

> **Status:** Estudo de caso implementado no portfólio (`scripts/app.js`, prancha `002` em `index.html`). Artigo consolidado em [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md).
> **Origem:** Projeto acadêmico desenvolvido em equipe na PUC Minas (Curso de Tecnologia em Banco de Dados, Eixo 5, 2026/2).

---

## Metadados do Projeto

| Campo | Valor |
| :--- | :--- |
| **ID no portfólio** | `energia-ml` |
| **Título** | Energia & Clima — Modelagem Preditiva (ML) |
| **Período** | `2026/2` (Eixo 5, Arquitetura de Dados em Nuvem, PUC Minas) |
| **Área** | `Machine Learning` |
| **Stack** | `Python, scikit-learn, HistGradientBoosting, Séries Temporais, AWS Athena` |
| **Status** | Concluído (entregue em 2026/2) |
| **Equipe** | Dayane Martins de Brito, Jordan Machado Camara, Luiz Augusto dos Santos Junior, Samuel Natã de Oliveira Moura |
| **Orientador** | Prof. Cristiano Geraldo Teixeira Silva |
| **Tipo de dados** | 100% públicos (`ONS`, `INMET` e `IBGE`) |
| **Repositório da equipe** | https://github.com/Tecnologia-em-Banco-de-Dados-PUC-Minas/eixo5_equipe2_20262 |
| **Apresentação interativa** | https://energiaclimapuc2026.z15.web.core.windows.net/ |

---

## Arquivos-Fonte Originais (somente referência, sem cópia binária)

Nenhum arquivo binário (`.png`, `.gif`, `.zip`, `.csv`) foi copiado para esta pasta. Os materiais permanecem nos caminhos originais abaixo:

| Artefato | Caminho de referência | Tamanho | Papel no projeto |
| :--- | :--- | :--- | :--- |
| **Entrega da Etapa 1** | `downloads/2026-2/294232_eixo_5_projeto_arquitetura_de_dados_em_nuvem_turma_01_20262/1386167_entrega_da_tarefa_da_etapa_1/t1_17817691_websnappr20260824-819869-w9sbmg.png` | 524.178 bytes | Captura do `README.md` inicial da Etapa 1 no GitHub |
| **Mapa do Brasil por subsistema** | `assets/energia-ml-mapa-brasil.png` | 474.379 bytes | Sensibilidade térmica e `MAPE` por subsistema em 2024 (capa da prancha `002`) |
| **Comparação 3D dos modelos** | `assets/energia-ml-comparacao-3d.png` | 824.471 bytes | Superfícies 3D de Regressão Linear, Random Forest e Gradient Boosting no SE |
| **Zoom Carnaval e verão 2024** | `assets/energia-ml-zoom-carnaval-verao.png` | 775.177 bytes | Recorte diário de fevereiro e março de 2024 nos 4 subsistemas |
| **Ablação, permutação e decomposição** | `assets/energia-ml-ablacao-receita.png` | 351.717 bytes | Ablação (`H1`/`H3`/`H4`), permutação (`H5`) e cascata real de 12/03/2024 |
| **Efeito ar-condicionado** | `assets/energia-ml-efeito-ar-condicionado.png` | 688.967 bytes | Estratificação semanal e resposta não linear acima de 24 °C |

### Fontes oficiais consultadas (leitura read-only)

Localizadas em `/Users/jordanc./.gemini/antigravity/scratch/energia-clima-ml/entrega_oficial/projeto/`:

- `inicio_do_projeto.md` (Etapa 1: contexto, métricas e hipóteses `H1` a `H5`)
- `coleta_dados.md` (Etapa 2: fontes, arquitetura Medalhão e governança)
- `pre_processamento.md` (Etapa 3: qualidade e consolidação da camada Gold)
- `etapa_4/aprendizado_maquina.md` e `etapa_4/modelo2.py` (Etapa 4: baseline mensal)
- `etapa_4/comparacao_modelos/preparacao.py` (extração do Athena, feriados e defasagens causais)
- `etapa_4/comparacao_modelos/01_regressao_linear.py` (Regressão Linear diária)
- `etapa_4/comparacao_modelos/02_gradient_boosting.py` (`HistGradientBoostingRegressor` com alvo em log)
- `etapa_4/comparacao_modelos/03_random_forest.py` (`RandomForestRegressor` e consolidação comparativa)
- `etapa_5/analise_resultados.md` (Etapa 5: análise crítica, ablação e resposta térmica)
- `Otimizacao.md` (Etapa 6: governança, diagnóstico de resíduos e trabalhos futuros)

---

## Resumo da Entrega

O projeto dá continuidade ao Data Lake Medalhão na AWS construído no Eixo 4 (`db_energia_clima_puc`, 2016 a 2024, `2.561.702` registros na camada Gold). O objetivo é prever a carga elétrica diária (`val_cargaenergiamwmed`, em MWmed) nos quatro subsistemas do Sistema Interligado Nacional (`SE`, `S`, `NE` e `N`), integrando consumo do ONS, estações meteorológicas do INMET e mapeamento geográfico do IBGE.

No teste cronológico inédito de 2024 (`1.464` dias nos quatro subsistemas), o `HistGradientBoostingRegressor` com transformação logarítmica do alvo obteve o melhor resultado: `MAPE` de `2,20%`, `MAE` de `424,74 MWmed`, `RMSE` de `691,18 MWmed` e `R²` de `0,9978`, superando a Regressão Linear com defasagens (`2,77%`), o Random Forest (`3,09%`), a regra semanal `carga_lag_7` (`4,48%`) e a Regressão Linear diária sem histórico (`8,19%`).

---

## Documentos desta Pasta

1. [`01-contexto-e-dados-gold.md`](./01-contexto-e-dados-gold.md): contexto das Etapas 1 a 3, fontes públicas, hipóteses `H1` a `H5` e qualidade da camada Gold.
2. [`02-modelagem-e-comparacao.md`](./02-modelagem-e-comparacao.md): evolução do baseline mensal (`modelo2.py`) à comparação diária (`preparacao.py` e scripts `01` a `03`), hiperparâmetros e placar de 2024.
3. [`03-resultados-e-otimizacao.md`](./03-resultados-e-otimizacao.md): ablação, importância por permutação, resposta térmica acima de 24 °C, governança/LGPD e plano da Etapa 6.
4. [`PLANO_NARRATIVA.md`](./PLANO_NARRATIVA.md): estrutura dos 5 blocos (`1)` a `5)`), layout 2 colunas e largura total, figuras originais e blocos de código Python.
5. [`POST_ESTUDO_DE_CASO.md`](./POST_ESTUDO_DE_CASO.md): versão consolidada do artigo publicado no site.
