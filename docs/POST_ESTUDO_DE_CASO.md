# Energia & Clima — Modelagem Preditiva (ML)

> **Versão consolidada** (espelha o artigo publicado no `camarajordan.dev`, fiel à entrega de 2026/2).
> **Contexto:** Projeto acadêmico desenvolvido em equipe na PUC Minas (Tecnologia em Banco de Dados, Eixo 5, 2026/2).

---

## 1) Por que prever a carga elétrica diária com dados de clima?

No quinto eixo de Tecnologia em Banco de Dados na PUC Minas (2026/2), nossa equipe deu continuidade ao Data Lake Energia & Clima construído no semestre anterior na AWS (`db_energia_clima_puc`, com 2,56 milhões de registros públicos de ONS, INMET e IBGE entre 2016 e 2024). A pergunta central foi prática: quanto o histórico recente, o calendário e a temperatura ajudam a prever a carga elétrica diária nos quatro subsistemas do Brasil?

Como recorte de escopo, concentramos os modelos na previsão diária de demanda elétrica (`val_cargaenergiamwmed`, em MWmed) voltada à programação de curto prazo (`D+1`). A hipótese de geração hidrelétrica (`H2`, ligada a vazão e reservatórios) ficou fora desta frente experimental, e partimos de um baseline mensal (`modelo2.py`, só tendência e mês) antes de migrar para a escala diária com clima.

> **Imagem (largura total):** `assets/energia-ml-mapa-brasil.png`

---

## 2) Preparando a base diária no Athena sem vazamento temporal

*(Layout 2 colunas: texto e lista à esquerda, bloco de código Python real à direita.)*

A primeira abordagem da equipe (`modelo2.py`) agregava a carga por mês usando apenas tendência temporal e dummies de mês. Na validação de 2023 a 2024, médias mensais apagaram ondas de calor e feriados e subestimaram a demanda recente (`MAPE` entre 7,09% no Sul e 16,09% no Norte). Passamos então para a granularidade diária em `preparacao.py`, cruzando os 13.152 registros de `gold_fato_carga` com 1,70 milhão de leituras do INMET no Amazon Athena.

Na própria query SQL, filtramos 1.005 leituras fora da faixa plausível de sensores e mantivemos `LEFT JOIN` para preservar 1.084 ocorrências subsistema-dia sem estação meteorológica, sem quebrar a sequência do calendário. Em Python, adicionamos feriados nacionais e pontos facultativos (como Carnaval) e defasagens estritamente causais por subsistema, sempre olhando apenas para o passado.

- Treino inicial de 2016 a 2022 (10.200 registros) e validação em 2023 (1.460 registros) para selecionar hiperparâmetros sem tocar em 2024.
- Retreinamento em 2016 a 2023 (11.660 registros com lags) para incorporar o comportamento mais recente antes da avaliação final.
- Teste holdout cronológico em todo o ano bissexto de 2024 (1.464 dias nos quatro subsistemas), sem embaralhamento.

```python
def criar_defasagens(df):
    df = df.sort_values(["id_subsistema", "event_date"]).copy()
    g_carga = df.groupby("id_subsistema")["val_cargaenergiamwmed"]
    g_temp = df.groupby("id_subsistema")["temp_media"]

    df["carga_lag_1"] = g_carga.shift(1)
    df["carga_lag_7"] = g_carga.shift(7)
    df["carga_media_7d"] = g_carga.transform(
        lambda s: s.shift(1).rolling(7, min_periods=7).mean()
    )
    df["temp_media_lag_1"] = g_temp.shift(1)
    df["temp_media_3d"] = g_temp.transform(
        lambda s: s.rolling(3, min_periods=1).mean()
    )
    return df.dropna(
        subset=["carga_lag_1", "carga_lag_7", "carga_media_7d"]
    ).reset_index(drop=True)

# Divisão estritamente cronológica (modo="2024")
anos = df["event_date"].dt.year
treino = df[anos <= 2022].copy()
validacao = df[anos == 2023].copy()
teste = df[anos == 2024].copy()
```

---

## 3) Comparando Regressão Linear, Random Forest e Gradient Boosting

*(Layout 2 colunas: texto à esquerda, código Python real à direita, seguido pelo gráfico em largura total.)*

Como o Sudeste/Centro-Oeste consome cerca de 44,5 mil MWmed e o Norte cerca de 7,8 mil MWmed, encapsulamos o alvo em escala logarítmica com `TransformedTargetRegressor` (`np.log` e `np.exp`) nos modelos em árvore e na regressão com defasagens. Isso equilibra o erro relativo entre subsistemas de portes muito distintos.

Sobre o mesmo teste de 2024, avaliamos cinco abordagens: Regressão Linear diária sem histórico (8,19%), regra semanal `carga_lag_7` (4,48%), Random Forest com 400 árvores paralelas (3,09%), Regressão Linear log-log com defasagens (2,77%) e `HistGradientBoostingRegressor` (2,20%, `MAE` de 424,74 MWmed, `RMSE` de 691,18 MWmed e `R²` de 0,9978).

O Gradient Boosting venceu nos quatro subsistemas (1,86% no NE, 1,96% no N, 1,98% no SE e 2,99% no S). Além de generalizar melhor (1,57% no treino contra 2,20% no teste, enquanto o Random Forest saltou de 1,17% para 3,09%), tratou nativamente os valores ausentes do INMET sem depender de imputação pela mediana.

```python
def com_log(modelo):
    return TransformedTargetRegressor(
        regressor=modelo, func=np.log, inverse_func=np.exp
    )

def gradient_boosting(colunas: list[str], **params) -> Pipeline:
    cats = [c for c in colunas if c in CATEGORICAS]
    nums = [c for c in colunas if c not in CATEGORICAS]
    prep = ColumnTransformer(
        [
            ("cat", OrdinalEncoder(
                handle_unknown="use_encoded_value",
                unknown_value=-1,
            ), cats),
            ("num", "passthrough", nums),
        ],
        verbose_feature_names_out=False,
    )
    hgb = HistGradientBoostingRegressor(
        categorical_features=list(range(len(cats))) if cats else None,
        random_state=SEED,
        **params,
    )
    return Pipeline([("prep", prep), ("reg", com_log(hgb))])
```

> **Imagem (largura total):** `assets/energia-ml-comparacao-3d.png`
> **Imagem (largura total):** `assets/energia-ml-zoom-carnaval-verao.png`

---

## 4) O que explica a previsão: histórico, calendário e o calor acima de 24 °C

*(Largura total para preservar a leitura dos múltiplos painéis.)*

Para validar as hipóteses da Etapa 1 (`H1`, `H3`, `H4` e `H5`), combinamos importância por permutação e estudo de ablação no teste de 2024. O histórico recente ancora o nível da curva, mas calendário e clima são decisivos quando o padrão sai da rotina.

- **Inércia recente (`H3`):** embaralhar `carga_lag_1` aumenta o `MAPE` em 19,03 pontos percentuais e `carga_lag_7` em 5,33 p.p.; sem defasagens, o Gradient Boosting ainda mantém 3,79% (contra 5,41% no Random Forest e 8,19% na Regressão Linear, confirmando `H4`).
- **Calendário e feriados (`H3`):** `dia_semana` (+3,24 p.p.) e `feriado` (+0,33 p.p.) separam dias úteis, fins de semana e eventos como o Carnaval; remover esse bloco eleva o `MAE` em 84,5% (para 783,73 MWmed).
- **Variáveis climáticas do INMET (`H1`):** `temp_max` (+0,51 p.p.) e `temp_media` (+0,29 p.p.) corrigem extremos térmicos; retirar o clima faz o `MAE` subir 34,4% (para 570,90 MWmed) e o `RMSE` crescer 37,8% (para 952,18 MWmed).

> **Imagem (largura total):** `assets/energia-ml-ablacao-receita.png`

Ao variar apenas a temperatura média nos dias úteis de 2024 e manter o restante constante, o modelo revela o comportamento não linear da refrigeração: até cerca de 22 °C a carga varia pouco, mas acima de 24 °C acelera fortemente (+14,8% no Sudeste/Centro-Oeste e +9,6% no Sul entre 14 °C e 32 °C, contra +2,4% no Nordeste e +1,8% no Norte). Na onda de calor de 12/03/2024 (31,3 °C no SE), o componente térmico somou +4,09 mil MWmed e levou a previsão a 49,21 mil MWmed frente aos 49,39 mil MWmed reais (diferença de 0,36%).

> **Imagem (largura total):** `assets/energia-ml-efeito-ar-condicionado.png`

---

## 5) Próximos passos

A entrega original de 2026/2 está preservada aqui como foi publicada no repositório da equipe e apresentada na reunião geral da disciplina (os 14 slides interativos seguem recolhidos logo abaixo). A partir do diagnóstico de resíduos da Etapa 5 e do plano de otimização da Etapa 6 (`Otimizacao.md`), a equipe mapeou quatro frentes de evolução:

- Sinalizar dias úteis cuja referência de sete dias atrás foi feriado (`feriado_lag_7` e `carga_lag_14_util`), caso observado em 08/01/2024 frente ao feriado de 01/01/2024, além de emendas de feriados.
- Incluir variáveis termodinâmicas como graus-dia de resfriamento acima de 24 °C (`CDD_24`) e de aquecimento abaixo de 18 °C (`HDD_18`) para refinar o ajuste no Sul e em ondas de calor consecutivas.
- Avaliar arquitetura híbrida (tendência linear para novos tetos estruturais somada a Gradient Boosting nos resíduos) com retreinamento em janela deslizante (`walk-forward`), acompanhando saltos como o do Norte em 2024.
- Materializar uma tabela diária limpa na camada Gold (`gold_carga_clima_subsistema_diario`), adicionar Feature Store temporal e monitorar drift por subsistema antes de estender os modelos para geração solar, eólica e hidrelétrica (`H2`).

### Apresentação interativa (recolhida)
`https://energiaclimapuc2026.z15.web.core.windows.net/` (14 slides, `<details class="case-presentation">`).
