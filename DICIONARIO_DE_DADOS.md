# Dicionário de Dados — DW Dengue Brasil (`v1.0.1`)

Documentação das tabelas dimensionais, tabelas fato e *views* analíticas do Data Warehouse `dw_dengue`, implementado em PostgreSQL e construído pelo pipeline ETL deste repositório. A cobertura nominal é de 5.571 municípios brasileiros, de 2010 a 2025.

> **Versão desta documentação:** 1.0.1  
> **Escopo:** dengue, 2010–2025  
> **Status:** versão 1 encerrada  
> **DOI do conjunto de dados:** https://doi.org/10.5281/zenodo.24680132
>
> A versão 1.0.1 é uma atualização documental de fechamento da versão 1. Ela não altera os dados consolidados, o esquema dimensional nem o pipeline ETL. A futura versão 2.0.0 ampliará o escopo para dengue, zika e chikungunya e terá um esquema incompatível com o modelo descrito neste dicionário.

## Convenções

- **PK:** chave primária (*primary key*).
- **FK:** chave estrangeira (*foreign key*).
- **UK:** restrição de unicidade (*unique key*).
- **NN:** coluna definida como `NOT NULL` no `schema.sql`.
- Colunas sem a marcação **NN** admitem `NULL`, salvo quando fazem parte de uma chave primária.
- Os tipos, tamanhos, restrições e ordem das colunas descritos neste dicionário seguem o arquivo `sql/schema.sql`.
- As tabelas e *views* são criadas sem qualificação de esquema no DDL; portanto, ficam no primeiro esquema válido do `search_path` da sessão que executa o arquivo.
- O período **2010–2025** é o período nominal do DW. A disponibilidade efetiva de alguns indicadores varia conforme a periodicidade e o calendário de publicação de cada fonte.

---

## 1. Dimensões conformadas

### `d_localidade`

Cadastro dos municípios brasileiros do IBGE, enriquecido com a região de saúde do SUS.

| Coluna | Tipo | Chave / restrição | Descrição / domínio | Fonte |
| :--- | :--- | :---: | :--- | :--- |
| `id_localidade` | `INT` | PK, NN, identidade | Chave substituta (*surrogate key*) do município, gerada por padrão como identidade | Gerada no ETL / PostgreSQL |
| `cod_ibge` | `INT` | UK, NN | Código oficial do município no IBGE, com 7 dígitos | IBGE |
| `uf` | `CHAR(2)` | NN | Sigla da Unidade Federativa (ex.: `ES`, `SP`, `MG`) | IBGE |
| `regional` | `VARCHAR(100)` | — | Nome da região de saúde do SUS; admite `NULL` quando o vínculo não está disponível | OpenDataSUS |
| `cidade` | `VARCHAR(60)` | NN | Nome oficial do município | IBGE |

### `d_tempo`

Calendário epidemiológico no padrão SINAN/CDC, de domingo a sábado, cobrindo 2010–2025.

| Coluna | Tipo | Chave / restrição | Descrição / domínio | Fonte |
| :--- | :--- | :---: | :--- | :--- |
| `id_tempo` | `INT` | PK, NN, identidade | Chave substituta da semana epidemiológica, gerada por padrão como identidade | Gerada no ETL / PostgreSQL |
| `ano` | `INT` | NN, UK* | Ano epidemiológico, de `2010` a `2025` | Derivado |
| `mes` | `INT` | NN, UK* | Mês de referência, de `1` a `12` | Derivado |
| `semana_epidemiologica` | `INT` | NN, UK* | Número da semana epidemiológica, de `1` a `53` | Derivado (SINAN/CDC) |
| `estacao` | `CHAR(1)` | NN | Estação do ano no Hemisfério Sul: `V` = verão, `O` = outono, `I` = inverno, `P` = primavera | Derivado |

\* A unicidade é composta: `UNIQUE (ano, mes, semana_epidemiologica)`.

### `d_perfil`

Estratificação demográfica das notificações de dengue.

| Coluna | Tipo | Chave / restrição | Descrição / domínio | Fonte |
| :--- | :--- | :---: | :--- | :--- |
| `id_perfil` | `INT` | PK, NN, identidade | Chave substituta do perfil demográfico, gerada por padrão como identidade | Gerada no ETL / PostgreSQL |
| `sexo` | `CHAR(1)` | NN, UK* | Sexo do paciente: `M` = masculino, `F` = feminino, `I` = ignorado | SINAN |
| `faixa_etaria` | `VARCHAR(20)` | NN, UK* | Faixa etária padronizada, em 19 faixas | SINAN, derivado no ETL |
| `gestante` | `CHAR(1)` | NN, UK* | Situação gestacional: `S` = sim, `N` = não, `A` = não se aplica, `I` = ignorado | SINAN |
| `ordem_faixa` | `SMALLINT` | NN | Ordem da faixa etária para ordenação analítica, de `1` a `19` | Derivado no ETL |

\* A unicidade é composta: `UNIQUE (sexo, faixa_etaria, gestante)`.

> Na versão 1, os trimestres gestacionais registrados no SINAN são consolidados na categoria `S` de `gestante`; o trimestre não é preservado como atributo separado.

---

## 2. Tabelas fato

### `f_notificacao_dengue`

**Grão:** município × semana epidemiológica × perfil demográfico.  
**Período nominal:** 2010–2025.

| Coluna | Tipo | Chave / restrição | Unidade / domínio | Descrição | Fonte |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `id_localidade` | `INT` | PK, FK, NN | — | Referência a `d_localidade` | IBGE / SINAN |
| `id_tempo` | `INT` | PK, FK, NN | — | Referência a `d_tempo` | SINAN |
| `id_perfil` | `INT` | PK, FK, NN | — | Referência a `d_perfil` | SINAN |
| `qtd_notificacoes` | `INT` | NN, padrão `0`, `>= 0` | Contagem | Total de casos notificados de dengue no recorte | SINAN (`DENGBR10`–`DENGBR25`) |
| `obito` | `INT` | NN, padrão `0`, `>= 0` | Contagem | Total de óbitos por dengue registrados no recorte | SINAN (`DENGBR10`–`DENGBR25`) |

> **Nota sobre o Espírito Santo:** a partir de 2020, o Espírito Santo (`ES`) migrou suas notificações para o sistema estadual e-SUS VS, podendo apresentar subnotificação nos arquivos nacionais do SINAN. Essa quebra de comparabilidade deve ser considerada em análises temporais e territoriais que incluam o estado.
>
> `obito` representa os óbitos registrados na fonte de notificação utilizada nesta versão. Não é uma medida de óbitos do SIM.

### `f_indicadores_municipais`

**Grão:** município × ano.  
**Período nominal:** 2010–2025.

Valores não publicados oficialmente, ainda não consolidados ou indisponíveis para determinado município e ano são mantidos como `NULL`, sem imputação artificial, salvo a interpolação populacional de 2023 descrita abaixo.

| Coluna | Tipo | Chave / restrição | Unidade / escala | Descrição | Fonte |
| :--- | :--- | :---: | :--- | :--- | :--- |
| `id_localidade` | `INT` | PK, FK, NN | — | Referência a `d_localidade` | IBGE |
| `ano` | `INT` | PK, NN | Ano | Ano de referência, de `2010` a `2025` | — |
| `populacao` | `INT` | `>= 0` | Habitantes | População residente estimada ou censitária; em 2023, interpolada entre o Censo 2022 e a EstimaPop 2024 | IBGE / SIDRA |
| `pib_per_capita` | `DOUBLE PRECISION` | — | R$ | PIB municipal per capita, sujeito à defasagem oficial de publicação do IBGE | IBGE / SIDRA |
| `idhm` | `DOUBLE PRECISION` | — | 0 a 1 | Índice de Desenvolvimento Humano Municipal, disponível nos anos censitários da fonte | Atlas do Desenvolvimento Humano / Ipeadata |
| `indice_gini` | `DOUBLE PRECISION` | — | 0 a 1 | Índice de Gini de desigualdade de renda, disponível nos anos censitários da fonte | Atlas do Desenvolvimento Humano / Ipeadata |
| `mortalidade_infantil` | `DOUBLE PRECISION` | — | Óbitos por 1.000 nascidos vivos | Taxa de mortalidade infantil calculada a partir de óbitos infantis e nascidos vivos | SIM e SINASC / TabNet-DATASUS |
| `acs` | `DOUBLE PRECISION` | — | Profissionais | Quantidade de Agentes Comunitários de Saúde por habitante, CBO `515105`, armazenada em ponto flutuante nesta versão | CNES / TabNet-DATASUS |
| `ubs` | `DOUBLE PRECISION` | — | Estabelecimentos | Quantidade de Unidades Básicas de Saúde por habitante, armazenada em ponto flutuante nesta versão | CNES / TabNet-DATASUS |
| `despesas` | `DOUBLE PRECISION` | — | R$/habitante | Despesa total em saúde por habitante, indicador 2.1 do SIOPS | SIOPS |
| `abast_agua` | `DOUBLE PRECISION` | — | % | Percentual de atendimento de abastecimento de água: SNIS até 2022; SINISA `IAG0001` em 2023–2024; `NULL` em 2025 | SNIS / SINISA |
| `esgoto` | `DOUBLE PRECISION` | — | % | Percentual de atendimento de esgotamento sanitário: SNIS até 2022; SINISA `IES0001` em 2023–2024; `NULL` em 2025 | SNIS / SINISA |
| `populacao_urbana` | `DOUBLE PRECISION` | — | % | Percentual da população residente em área urbana | SNIS / SINISA / IBGE |

> Com exceção de `populacao`, o DDL da versão 1 não impõe restrições `CHECK` de domínio aos indicadores municipais. Os intervalos indicados na coluna “Unidade / escala” são os domínios esperados das fontes, não restrições físicas da tabela.

### `f_clima`

**Grão:** município × semana epidemiológica.  
**Período nominal:** 2010–2025.

| Coluna | Tipo | Chave / restrição | Unidade | Agregação semanal | Descrição | Fonte |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| `id_localidade` | `INT` | PK, FK, NN | — | — | Referência a `d_localidade` | IBGE |
| `id_tempo` | `INT` | PK, FK, NN | — | — | Referência a `d_tempo` | Derivado |
| `precipitacao_mm` | `DOUBLE PRECISION` | — | mm | `SUM` | Precipitação acumulada na semana, a partir da média espacial municipal | ERA5-Land (`brclim`) |
| `temperatura_media` | `DOUBLE PRECISION` | — | °C | `AVG` | Média semanal da temperatura média diária nativa (`2m_temperature_mean`) | ERA5-Land (`brclim`) |
| `temperatura_maxima` | `DOUBLE PRECISION` | — | °C | `MAX` | Temperatura máxima registrada na semana | ERA5-Land (`brclim`) |
| `temperatura_minima` | `DOUBLE PRECISION` | — | °C | `MIN` | Temperatura mínima registrada na semana | ERA5-Land (`brclim`) |
| `umidade_relativa` | `DOUBLE PRECISION` | — | % | `AVG` | Umidade relativa média semanal | ERA5-Land (`brclim`) |

As medidas climáticas admitem `NULL` quando o valor correspondente não está disponível para o município e a semana. O DDL também contém um `ALTER TABLE ... ADD COLUMN IF NOT EXISTS` para garantir `temperatura_minima` em bancos criados por uma versão anterior do esquema.

---

## 3. Índices

Além dos índices associados às chaves primárias e às restrições de unicidade, o `schema.sql` cria os seguintes índices:

| Índice | Tabela | Coluna |
| :--- | :--- | :--- |
| `idx_localidade_uf` | `d_localidade` | `uf` |
| `idx_localidade_regional` | `d_localidade` | `regional` |
| `idx_tempo_ano` | `d_tempo` | `ano` |
| `idx_fato_dengue_tempo` | `f_notificacao_dengue` | `id_tempo` |
| `idx_fato_dengue_perfil` | `f_notificacao_dengue` | `id_perfil` |
| `idx_indicadores_ano` | `f_indicadores_municipais` | `ano` |
| `idx_clima_tempo` | `f_clima` | `id_tempo` |

---

## 4. Views analíticas

### `vw_dengue_anual_municipio`

**Grão:** município × ano presente em `f_indicadores_municipais`.

A view agrega notificações e óbitos por município e ano e associa o resultado, por `LEFT JOIN`, às linhas de `f_indicadores_municipais`. Município-anos sem notificações aparecem com `total_notificacoes = 0` e `total_obitos = 0`, desde que exista a linha correspondente de indicadores municipais.

A taxa de incidência é calculada e arredondada para duas casas decimais:

```text
taxa_incidencia_100k = ROUND((total_notificacoes / populacao) × 100000, 2)
```

A taxa é `NULL` quando `populacao` é `NULL` ou menor ou igual a zero.

| Coluna | Tipo resultante | Descrição |
| :--- | :--- | :--- |
| `cod_ibge` | `INT` | Código IBGE do município |
| `uf` | `CHAR(2)` | Sigla da Unidade Federativa |
| `regional` | `VARCHAR(100)` | Nome da região de saúde |
| `cidade` | `VARCHAR(60)` | Nome do município |
| `ano` | `INT` | Ano de referência dos indicadores |
| `total_notificacoes` | `BIGINT` | Soma anual de `qtd_notificacoes`; `0` quando não há notificações |
| `total_obitos` | `BIGINT` | Soma anual de `obito`; `0` quando não há óbitos registrados |
| `taxa_incidencia_100k` | `NUMERIC` | Notificações por 100 mil habitantes, arredondadas para duas casas decimais |
| `populacao` | `INT` | População municipal no ano |
| `pib_per_capita` | `DOUBLE PRECISION` | PIB municipal per capita, em R$ |
| `idhm` | `DOUBLE PRECISION` | Índice de Desenvolvimento Humano Municipal |
| `indice_gini` | `DOUBLE PRECISION` | Índice de Gini |
| `mortalidade_infantil` | `DOUBLE PRECISION` | Óbitos infantis por 1.000 nascidos vivos |
| `acs` | `DOUBLE PRECISION` | Quantidade de Agentes Comunitários de Saúde por habitante |
| `ubs` | `DOUBLE PRECISION` | Quantidade de Unidades Básicas de Saúde por habitante |
| `despesas` | `DOUBLE PRECISION` | Despesa em saúde por habitante, em R$/habitante |
| `abast_agua` | `DOUBLE PRECISION` | Percentual de atendimento de abastecimento de água |
| `esgoto` | `DOUBLE PRECISION` | Percentual de atendimento de esgotamento sanitário |
| `populacao_urbana` | `DOUBLE PRECISION` | Percentual de população urbana |

### `vw_dengue_semanal_clima`

**Grão:** município × semana epidemiológica presente em `f_clima`.

A view parte das linhas de `f_clima`, associa localidade e tempo e usa `LEFT JOIN` com as notificações semanais agregadas. Assim, semanas climáticas sem notificações são preservadas com `total_notificacoes = 0` e `total_obitos = 0`. Município-semanas sem linha em `f_clima` não aparecem na view.

| Coluna | Tipo resultante | Descrição |
| :--- | :--- | :--- |
| `cod_ibge` | `INT` | Código IBGE do município |
| `uf` | `CHAR(2)` | Sigla da Unidade Federativa |
| `regional` | `VARCHAR(100)` | Nome da região de saúde |
| `cidade` | `VARCHAR(60)` | Nome do município |
| `ano` | `INT` | Ano epidemiológico |
| `mes` | `INT` | Mês de referência |
| `semana_epidemiologica` | `INT` | Número da semana epidemiológica |
| `estacao` | `CHAR(1)` | Código da estação: `V`, `O`, `I` ou `P` |
| `total_notificacoes` | `BIGINT` | Soma semanal de `qtd_notificacoes`; `0` quando não há registro |
| `total_obitos` | `BIGINT` | Soma semanal de `obito`; `0` quando não há registro |
| `precipitacao_mm` | `DOUBLE PRECISION` | Precipitação semanal acumulada, em mm |
| `temperatura_media` | `DOUBLE PRECISION` | Temperatura média semanal, em °C |
| `temperatura_maxima` | `DOUBLE PRECISION` | Temperatura máxima semanal, em °C |
| `temperatura_minima` | `DOUBLE PRECISION` | Temperatura mínima semanal, em °C |
| `umidade_relativa` | `DOUBLE PRECISION` | Umidade relativa média semanal, em % |

---

## 5. Notas de interpretação

- **Notificações não equivalem necessariamente a casos confirmados.** `qtd_notificacoes` reproduz a contagem de notificações de dengue agregada pelo pipeline a partir do SINAN.
- **Óbitos da versão 1 são óbitos da notificação.** `obito` e `total_obitos` não incorporam uma série separada de óbitos por causa básica do SIM.
- **Espírito Santo, 2020+:** a migração estadual para o e-SUS VS produz subnotificação nos arquivos nacionais do SINAN e quebra a comparabilidade direta da série do estado.
- **Indicadores anuais têm disponibilidades diferentes.** IDHM e Gini são indicadores censitários; PIB municipal possui defasagem de publicação; água e esgoto mudam de SNIS para SINISA e estão `NULL` em 2025 nesta versão.
- **População de 2023 é interpolada.** O valor é a média aritmética entre o Censo 2022 e a EstimaPop 2024.
- **Clima é uma estimativa de reanálise.** As variáveis de `f_clima` derivam do ERA5-Land por estatísticas zonais municipais do `brclim`, não de estações meteorológicas municipais individuais.
- **Tipos em ponto flutuante.** Na versão 1, indicadores municipais não inteiros, `acs`, `ubs` e variáveis climáticas são armazenados como `DOUBLE PRECISION`, mesmo quando representam contagens ou percentuais.

---

## 6. Histórico de versões

### v1.0.1 — dezembro de 2026

- Atualização documental de fechamento da versão 1.
- Identificação explícita do escopo, do status encerrado e da transição para a futura versão 2.0.0.
- Correção da documentação de `estacao` para `CHAR(1)`, com códigos `V`, `O`, `I` e `P`.
- Inclusão de `ordem_faixa`, presente no `schema.sql` e ausente na versão anterior do dicionário.
- Correção dos tipos documentados para `DOUBLE PRECISION` nos indicadores municipais não inteiros, em `acs`, `ubs` e nas variáveis climáticas.
- Inclusão de tamanhos de `VARCHAR`, nulabilidade, valores padrão, restrições, unicidades compostas e ordem real das colunas conforme o `schema.sql`.
- Detalhamento das colunas resultantes das duas *views* analíticas, da lista de índices e de notas de interpretação.
- Nenhuma alteração nos dados consolidados, no esquema dimensional ou no pipeline ETL.

### v1.0.0 — 2026

- Primeira versão pública do dicionário de dados do `dw_dengue`.
- Documentação das três dimensões, três tabelas fato e duas *views* analíticas do modelo centrado em dengue.
