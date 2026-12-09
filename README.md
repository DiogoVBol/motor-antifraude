# Motor Antifraude: Métodos para Definir Bons Limiares para Regras Duras

![Python](https://img.shields.io/badge/Python-3.12-3776AB?style=flat&logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-2.x-FFF000?style=flat&logo=duckdb&logoColor=black)
![Plotly](https://img.shields.io/badge/Plotly-Interativo-3F4F75?style=flat&logo=plotly&logoColor=white)
![uv](https://img.shields.io/badge/uv-Package%20Manager-DE5FE9?style=flat)
![Status](https://img.shields.io/badge/Status-Fase%201%20Conclu%C3%ADda-059669?style=flat)

Simulação prática de um **motor antifraude baseado em regras duras**, investigando de forma quantitativa e reproduzível **diferentes métodos para definir, calibrar e combinar bons limiares (thresholds)** de decisão.

Em operações reais de risco e prevenção a fraudes, regras duras continuam sendo indispensáveis por serem rápidas, determinísticas, explicáveis e fáceis de auditar. O grande gargalo raramente é a regra em si, mas **como escolher seus pontos de corte**: definir limiares "no olhômetro" costuma gerar excesso de fricção em clientes legítimos (falsos positivos) ou deixar passar fraudes óbvias (baixa captura).

---

## Métodos de Calibração de Limiares Investigados

Este projeto implementa e compara sistematicamente seis abordagens complementares sobre a mesma janela temporal:

1. **Baseline Heurístico / Percentis de Negócio:** cortes fixos e percentis históricos (`P95`, `P99`, `P99.5`) por segmento (canal, faixa de valor, perfil do cartão).
2. **Otimização sob Orçamento de Fricção (*Recall @ FPR fixo* / *Alert Rate fixo*):** maximizar a captura de fraude respeitando um teto rígido de bloqueio ou desafio 2FA em transações legítimas.
3. **Otimização Baseada em Custo Financeiro (*Expected Value / Profit-Driven*):** balancear o custo do *chargeback* evitado contra o custo do falso positivo (perda de margem, atrito e abandono de compra) para maximizar o resultado líquido.
4. **Extração Estatística de Cortes (Árvores Rasas / *Rule Induction*):** usar árvores de decisão rasas (profundidade 1–3) e ganho de informação apenas como ferramenta de mineração de pontos de corte interpretáveis para convertê-los em regras explícitas.
5. **Calibração Conjunta & Fronteira de Pareto (Gestão de *Overlap*):** otimizar múltiplas regras combinadas em `OR`, medindo o ganho marginal de cada regra (eliminação de redundâncias) e o trade-off global entre fraude evitada e fricção.
6. **Teste de Estabilidade Temporal (*Out-of-Time*):** avaliar se os limiares calibrados mantêm taxa de falso positivo e captura estáveis mês a mês no período futuro (`2019`).

---

## Base de Dados

O projeto utiliza a base sintética transacional da **IBM** (*Credit Card Transactions*), publicada por Erik Altman no Kaggle:
- **Fonte:** [ealtman2019/credit-card-transactions](https://www.kaggle.com/datasets/ealtman2019/credit-card-transactions)

Ela foi escolhida por conter **atributos semânticos legíveis** (canal, MCC, cidade/estado, valor, erros de autorização, limite do cartão e dados do portador) e histórico contínuo por usuário/cartão — permitindo construir e calibrar regras duras realistas, ao contrário de bases anonimizadas por PCA.

| Arquivo bruto (`data/raw/`) | Tabela processada (`data/processed/`) | Volume | Descrição |
| :--- | :--- | ---: | :--- |
| `credit_card_transactions-ibm_v2.csv.zip` | `transactions.parquet` | 24.386.900 | Transações com timestamp, valor, canal, MCC, local, erros e alvo (`is_fraud`) |
| `sd254_cards.xls` *(CSV UTF-8)* | `cards.parquet` | 6.146 | Bandeira, tipo (crédito/débito), chip, limite de crédito e flags do cartão |
| `sd254_users.xls` *(CSV UTF-8)* | `users.parquet` | 2.000 | Dados demográficos, localização residencial, renda, dívida total e FICO Score |

> **Nota:** Os arquivos brutos e processados não são versionados no repositório devido ao tamanho (>275 MB compactado / ~288 MB em Parquet ZSTD).

---

## Principais Achados da Fase 1 (EDA Inicial)

Na exploração completa dos **24,38 milhões de registros** (100% de cobertura nos joins entre transações, cartões e clientes):

- **Volumetria e Desbalanceamento:** **24.386.900 transações** (`1991-01-02` a `2020-02-28`), com **29.757 fraudes (0,1220%)**.
- **Volume Financeiro:** **US$ 1,19 bilhão** em compras positivas, sendo **US$ 3,55 milhões** em fraudes. Há ainda **1.244.683 estornos** (`amount < 0`, sendo **1.125** marcados como fraude), que exigem tratamento explícito no pipeline.
- **Ticket (compras > 0):** Fraudes apresentam média de **US$ 123,98** (mediana **US$ 75,48**) contra **US$ 51,42** (mediana **US$ 33,15**) em transações legítimas.
- **Canal (`use_chip`):** `Online Transaction` concentra **18.349 das 29.757 fraudes** (taxa de **0,676%**), frente a **0,077%** em `Chip Transaction` e **0,043%** em `Swipe Transaction`.
- **Geografia:** Transações **internacionais** chegam a **4,134%** de fraude (**6.503** fraudes em `157.314` transações), contra apenas **0,019%** quando a compra ocorre no mesmo estado do portador.
- **Velocidade e Erros:** Compras no mesmo cartão em intervalos curtos (**≤ 15 min**: **0,189%** | **15–60 min**: **0,238%**) têm incidência muito superior a intervalos `> 6h` (**~0,065%–0,069%**). Transações com `Errors?` registram **0,331%** de fraude vs **0,119%** sem erro.

---

## Estratégia Temporal (Split Out-of-Time)

Para evitar *data leakage* (os mesmos 2.000 clientes geram sequências ao longo de décadas) e validar a estabilidade dos pontos de corte em janela recente, o projeto adota o recorte **2015–2019** (**8.579.208 transações** | **11.693 fraudes** | **0,1363%**):

- **Descoberta / Calibração de Limiares:** `2015–2017`
- **Validação & Otimização Conjunta de Fricção:** `2018`
- **Teste Cego (*Out-of-Time* — Estabilidade dos Limiares):** `2019` (`1.723.938` transações | `2.087` fraudes)

> O ano de **2020** foi excluído intencionalmente da janela de avaliação por ser parcial (`jan–fev`, `336.500` transações) e possuir **0 fraudes rotuladas**.

---

## Estrutura do Projeto

```text
motor-antifraude/
├── data/
│   ├── raw/                  # Arquivos originais baixados do Kaggle (não versionado)
│   └── processed/            # Arquivos Parquet ZSTD tipados (não versionado)
├── reports/
│   └── eda_inicial_fraude_ibm.html   # Relatório HTML interativo da Fase 1
├── src/
│   ├── prepare_data.py       # Ingestão, tipagem e validação via DuckDB -> Parquet
│   └── build_eda_report.py   # Agregações em DuckDB + geração do relatório Plotly/HTML
├── pyproject.toml            # Dependências gerenciadas com uv
└── README.md
```

---

## Como Executar Localmente

1. **Instale as dependências com `uv`:**
   ```bash
   uv sync
   ```

2. **Baixe os dados do Kaggle** ([link](https://www.kaggle.com/datasets/ealtman2019/credit-card-transactions)) e coloque os arquivos em `data/raw/`:
   - `credit_card_transactions-ibm_v2.csv.zip`
   - `sd254_cards.xls`
   - `sd254_users.xls`

3. **Converta os dados brutos para Parquet e valide a integridade:**
   ```bash
   uv run python src/prepare_data.py
   ```

4. **Gere o Relatório HTML Interativo de EDA:**
   ```bash
   uv run python src/build_eda_report.py
   ```
   O relatório será salvo em `reports/eda_inicial_fraude_ibm.html`.

---

## Roadmap do Projeto

- [x] **Fase 1:** Ingestão em Parquet (DuckDB) & Relatório HTML Interativo de EDA
- [ ] **Fase 2:** Engenharia de variáveis de regra (*Point-in-Time*: velocidade, desvio de ticket, geografia, histórico de erros) & Framework de métricas (FPR, Recall, Impacto Financeiro)
- [ ] **Fase 3:** Estudo comparativo de métodos de limiarização (Percentis, *Recall @ FPR*, Custo Financeiro, Árvores Rasas)
- [ ] **Fase 4:** Otimização conjunta do motor (Fronteira de Pareto / *Overlap*) & Avaliação de estabilidade *Out-of-Time* (`2019`)
