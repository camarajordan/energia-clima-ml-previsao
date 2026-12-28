# Plano de Narrativa — `energia-ml`

> **Alinhamento:** segue `.agents/skills/narrativa-case-dados/SKILL.md` e `docs/DESIGN_SYSTEM.md`.
> **Estilo:** fluxo natural de artigo (estilo Valerie Junk), fiel à entrega de 2026/2, sem tom de auditoria, zero ponto mediano, sem SVG artificial e mantendo a apresentação interativa recolhida (`apresentacao`).

---

## 1. Estrutura dos 5 Blocos (`1)` a `5)`)

| Bloco | Layout | Título | Conteúdo visual ou código |
| :--- | :--- | :--- | :--- |
| **1)** | Largura total | `1) Por que prever a carga elétrica diária com dados de clima?` | `assets/energia-ml-mapa-brasil.png` (mapa do Brasil por subsistema em 2024) |
| **2)** | 2 colunas (`case-split`) | `2) Preparando a base diária no Athena sem vazamento temporal` | `<pre><code>` real de `comparacao_modelos/preparacao.py` (`criar_defasagens` e corte `modo="2024"`) |
| **3)** | 2 colunas (`case-split`) + largura total | `3) Comparando Regressão Linear, Random Forest e Gradient Boosting` | `<pre><code>` real de `comparacao_modelos/02_gradient_boosting.py` (`com_log` e `gradient_boosting`) + `assets/energia-ml-comparacao-3d.png` e `assets/energia-ml-zoom-carnaval-verao.png` abaixo |
| **4)** | Largura total | `4) O que explica a previsão: histórico, calendário e o calor acima de 24 °C` | `assets/energia-ml-ablacao-receita.png` + `assets/energia-ml-efeito-ar-condicionado.png` |
| **5)** | Largura total | `5) Próximos passos` | Lista da Etapa 6 + apresentação interativa recolhida (`<details class="case-presentation">`) + stack + downloads |

---

## 2. Inventário de Imagens Originais (`assets/`, redimensionadas para `1800px`)

| Arquivo | Onde entra | Papel editorial |
| :--- | :--- | :--- |
| `energia-ml-mapa-brasil.png` | Prancha `002` e Bloco `1)` (largura total) | Panorama nacional de sensibilidade térmica e `MAPE` em 2024 |
| `energia-ml-comparacao-3d.png` | Bloco `3)` (`posFiguras`, largura total) | Comparação 3D das superfícies aprendidas no SE em 2024 |
| `energia-ml-zoom-carnaval-verao.png` | Bloco `3)` (`posFiguras`, largura total) | Recorte diário do Carnaval e ondas de calor (fev e mar/2024) |
| `energia-ml-ablacao-receita.png` | Bloco `4)` (`figuras`, largura total) | Ablação (`H1`/`H3`/`H4`), permutação (`H5`) e decomposição de 12/03/2024 |
| `energia-ml-efeito-ar-condicionado.png` | Bloco `4)` (`posFiguras`, largura total) | Estratificação semanal e resposta não linear acima de 24 °C |

---

## 3. Trechos Reais de Código Python (`<pre><code>`)

| Bloco | Arquivo-fonte | Trecho |
| :--- | :--- | :--- |
| **`2)`** | `etapa_4/comparacao_modelos/preparacao.py` | `criar_defasagens` e divisão cronológica `modo="2024"` |
| **`3)`** | `etapa_4/comparacao_modelos/02_gradient_boosting.py` | `com_log` (`TransformedTargetRegressor`) e `gradient_boosting` (`Pipeline` com `HistGradientBoostingRegressor`) |

---

## 4. Apresentação Interativa Recolhida

Mantida no campo `apresentacao` da entrada `energia-ml` em `scripts/app.js`:

- **Título:** `Apresentação interativa do projeto (14 slides)`
- **URL:** `https://energiaclimapuc2026.z15.web.core.windows.net/`
- **Comportamento:** `<details class="case-presentation">` recolhido por padrão com `iframe loading="lazy"` e link alternativo para nova aba.
