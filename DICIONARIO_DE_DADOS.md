# Dicionário de Dados — DW Dengue Brasil (`v1.0.0`)

Documentação das tabelas dimensionais, tabelas fato e *views* analíticas do Data Warehouse `dw_dengue` (cobertura: 5.571 municípios brasileiros, 2010–2025).

---

## 1. Dimensões Conformadas

### `d_localidade`
Cadastro dos municípios brasileiros (IBGE) enriquecido com a divisão de Regiões de Saúde (SUS).

| Coluna | Tipo | Chave | Descrição / Domínio | Fonte |
| :--- | :--- | :---: | :--- | :--- |
| `id_localidade` | `INTEGER` | PK | Chave substituta (*surrogate key*) do município | Gerada no ETL |
| `cod_ibge` | `INTEGER` | UK | Código oficial do município no IBGE (7 dígitos) | IBGE |
| `cidade` | `VARCHAR` | — | Nome oficial do município | IBGE |
| `uf` | `CHAR(2)` | — | Sigla da Unidade Federativa (ex.: `ES`, `SP`, `MG`) | IBGE |
| `regional` | `VARCHAR` | — | Nome da Região de Saúde do SUS | OpenDataSUS |

---

### `d_tempo`
Calendário epidemiológico oficial no padrão SINAN/CDC (domingo a sábado, 2010–2025).

| Coluna | Tipo | Chave | Descrição / Domínio | Fonte |
| :--- | :--- | :---: | :--- | :--- |
| `id_tempo` | `INTEGER` | PK | Chave substituta da semana epidemiológica | Gerada no ETL |
| `ano` | `INTEGER` | — | Ano epidemiológico (`2010` a `2025`) | Derivado |
| `mes` | `INTEGER` | — | Mês de referência (`1` a `12`) | Derivado |
| `semana_epidemiologica` | `INTEGER` | — | Número da semana epidemiológica (`1` a `53`) | Derivado (SINAN/CDC) |
| `estacao` | `VARCHAR` | — | Estação do ano no Hemisfério Sul (`Verão`, `Outono`, `Inverno`, `Primavera`) | Derivado |

---

### `d_perfil`
Estratificação demográfica das notificações de dengue.

| Coluna | Tipo | Chave | Descrição / Domínio | Fonte |
| :--- | :--- | :---: | :--- | :--- |
| `id_perfil` | `INTEGER` | PK | Chave substituta do perfil demográfico | Gerada no ETL |
| `sexo` | `CHAR(1)` | — | Sexo do paciente (`M` = Masculino, `F` = Feminino, `I` = Ignorado) | SINAN |
| `faixa_etaria` | `VARCHAR` | — | Faixa etária padronizada (19 faixas ordenadas) | SINAN (derivado) |
| `gestante` | `CHAR(1)` | — | Situação gestacional (`S` = Sim, `N` = Não, `A` = Não se aplica, `I` = Ignorado) | SINAN |

---

## 2. Tabelas Fato

### `f_notificacao_dengue`
*Grão: Município × Semana Epidemiológica × Perfil Demográfico (2010–2025).*

| Coluna | Tipo | Chave | Unidade / Domínio | Descrição | Fonte |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `id_localidade` | `INTEGER` | PK, FK | — | Referência a `d_localidade` | IBGE / SINAN |
| `id_tempo` | `INTEGER` | PK, FK | — | Referência a `d_tempo` | SINAN |
| `id_perfil` | `INTEGER` | PK, FK | — | Referência a `d_perfil` | SINAN |
| `qtd_notificacoes` | `INTEGER` | — | Contagem | Total de casos notificados de dengue no recorte | SINAN (`DENGBR10`–`DENGBR25`) |
| `obito` | `INTEGER` | — | Contagem | Total de óbitos por dengue registrados no recorte | SINAN (`DENGBR10`–`DENGBR25`) |

> **Nota:** A partir de 2020, o Espírito Santo (`ES`) migrou suas notificações para o sistema estadual e-SUS VS, podendo apresentar subnotificação nos arquivos nacionais do SINAN.

---

### `f_clima`
*Grão: Município × Semana Epidemiológica (2010–2025).*

| Coluna | Tipo | Chave | Unidade | Regra de Agregação Semanal | Descrição | Fonte |
| :--- | :--- | :---: | :---: | :--- | :--- | :--- |
| `id_localidade` | `INTEGER` | PK, FK | — | — | Referência a `d_localidade` | IBGE |
| `id_tempo` | `INTEGER` | PK, FK | — | — | Referência a `d_tempo` | Derivado |
| `precipitacao_mm` | `NUMERIC` | — | mm | `SUM` | Precipitação acumulada na semana (média espacial municipal) | ERA5-Land (`brclim`) |
| `temperatura_media` | `NUMERIC` | — | °C | `AVG` | Média semanal da temperatura média diária nativa (`2m_temperature_mean`) | ERA5-Land (`brclim`) |
| `temperatura_maxima` | `NUMERIC` | — | °C | `MAX` | Temperatura máxima registrada na semana | ERA5-Land (`brclim`) |
| `temperatura_minima` | `NUMERIC` | — | °C | `MIN` | Temperatura mínima registrada na semana | ERA5-Land (`brclim`) |
| `umidade_relativa` | `NUMERIC` | — | % (0–100) | `AVG` | Umidade relativa média semanal | ERA5-Land (`brclim`) |

---

### `f_indicadores_municipais`
*Grão: Município × Ano (2010–2025). Valores não publicados oficialmente são mantidos como `NULL`.*

| Coluna | Tipo | Chave | Unidade / Escala | Descrição | Fonte |
| :--- | :--- | :---: | :---: | :--- | :--- |
| `id_localidade` | `INTEGER` | PK, FK | — | Referência a `d_localidade` | IBGE |
| `ano` | `INTEGER` | PK | Ano | Ano de referência (`2010` a `2025`) | — |
| `populacao` | `INTEGER` | — | Habitantes | População residente estimada/censitária (2023 interpolado entre 2022 e 2024) | IBGE / SIDRA |
| `populacao_urbana` | `NUMERIC` | — | % (0–100) | Percentual de população urbana | SNIS / SINISA / IBGE |
| `pib_per_capita` | `NUMERIC` | — | R$ | PIB municipal per capita (sujeito à defasagem oficial do IBGE) | IBGE / SIDRA |
| `idhm` | `NUMERIC` | — | 0 a 1 | Índice de Desenvolvimento Humano Municipal (ano censitário) | ADH / Ipeadata |
| `indice_gini` | `NUMERIC` | — | 0 a 1 | Índice de Gini de desigualdade de renda (ano censitário) | ADH / Ipeadata |
| `mortalidade_infantil` | `NUMERIC` | — | Óbitos / 1.000 NV | Taxa de mortalidade infantil calculada via SIM e SINASC | TabNet / DATASUS |
| `acs` | `INTEGER` | — | Profissionais | Quantidade de Agentes Comunitários de Saúde (CBO 515105) | CNES / TabNet |
| `ubs` | `INTEGER` | — | Estabelecimentos | Quantidade de Unidades Básicas de Saúde | CNES / TabNet |
| `despesas` | `NUMERIC` | — | R$/hab | Despesa total em saúde por habitante (Indicador 2.1) | SIOPS |
| `abast_agua` | `NUMERIC` | — | % (0–100) | Percentual de atendimento de abastecimento de água (SNIS ≤ 2022; SINISA `IAG0001` 2023–2024; `NULL` em 2025) | SNIS / SINISA |
| `esgoto` | `NUMERIC` | — | % (0–100) | Percentual de atendimento de esgotamento sanitário (SNIS ≤ 2022; SINISA `IES0001` 2023–2024; `NULL` em 2025) | SNIS / SINISA |

---

## 3. Views Analíticas (PostgreSQL e DuckDB)

| View | Grão | Descrição |
| :--- | :--- | :--- |
| `vw_dengue_anual_municipio` | Município × Ano | Integra notificações e óbitos agregados anualmente aos 11 indicadores municipais e calcula `taxa_incidencia_100k = (total_notificacoes * 100000.0) / populacao`. |
| `vw_dengue_semanal_clima` | Município × Semana Epidemiológica | Integra notificações e óbitos semanais às 5 variáveis climáticas da `f_clima`, preservando semanas com zero casos via `LEFT JOIN`. |