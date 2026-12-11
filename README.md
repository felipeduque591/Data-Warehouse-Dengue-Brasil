# Data Warehouse Dengue Brasil (`dw_dengue`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24680132.svg)](https://doi.org/10.5281/zenodo.24680132)
[![Tableau Public](https://img.shields.io/badge/Tableau_Public-Observat%C3%B3rio_da_Dengue-E97627?logo=tableau&logoColor=white)](https://public.tableau.com/shared/TZGPPN9F9?:display_count=n&:origin=viz_share_link)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

Pipeline **ETL ponta a ponta** e modelagem multidimensional (**Constelação de Fatos**) em **PostgreSQL** integrando notificações e óbitos de dengue, variáveis meteorológicas semanais e indicadores socioeconômicos, estruturais e de saneamento dos **5.571 municípios brasileiros (2010–2025)**.

---

## 1. Arquitetura e Modelagem Dimensional

O banco de dados (`sql/schema.sql`) foi projetado para consultas analíticas (**OLAP**), com índices nas chaves estrangeiras e atributos de filtro frequente (`uf`, `regional`, `ano`), além de *views* pré-agregadas que evitam duplicação de métricas entre tabelas fato de granularidades distintas.

### Dimensões Conformadas
| Tabela | Grão / Descrição | Volume |
| :--- | :--- | ---: |
| `d_localidade` | Municípios oficiais do IBGE (código de 7 dígitos) enriquecidos com Região de Saúde (SUS) | 5.571 |
| `d_tempo` | Calendário epidemiológico (ano, mês, semana epidemiológica 1–53 e estação do ano, 2010–2025) | 1.000 |
| `d_perfil` | Combinações válidas de sexo (`M`, `F`, `I`), faixa etária (19 faixas ordenadas) e situação gestacional (`S`, `N`, `A`, `I`) | 153 |

### Tabelas Fato
| Tabela | Grão | Principais Métricas | Período |
| :--- | :--- | :--- | :---: |
| `f_notificacao_dengue` | Município × Semana Epidemiológica × Perfil | `qtd_notificacoes`, `obito` | 2010–2025 |
| `f_clima` | Município × Semana Epidemiológica | `precipitacao_mm`, `temperatura_media`, `temperatura_maxima`, `temperatura_minima`, `umidade_relativa` | 2010–2025 |
| `f_indicadores_municipais` | Município × Ano | `populacao`, `pib_per_capita`, `idhm`, `indice_gini`, `mortalidade_infantil`, `acs`, `ubs`, `despesas`, `abast_agua`, `esgoto`, `populacao_urbana` | 2010–2025 |

### Views Analíticas
- **`vw_dengue_anual_municipio`:** cruza notificações e óbitos pré-agregados por ano com os 11 indicadores municipais e calcula automaticamente a taxa de incidência por 100 mil habitantes (`taxa_incidencia_100k`).
- **`vw_dengue_semanal_clima`:** cruza notificações e óbitos agregados por semana epidemiológica com as variáveis meteorológicas da `f_clima`, preservando semanas com zero casos.

---

## 2. Tecnologias Utilizadas

- **Banco de Dados:** PostgreSQL (DDL, índices OLAP, *views* analíticas e carga em lote via `COPY` + `ON CONFLICT DO UPDATE` / `TRUNCATE` transacional).
- **Linguagem e ETL:** Python 3.13+, Jupyter Notebook (`etl_dw_dengue.ipynb`).
- **Processamento de Dados:** `pandas`, `numpy`, `duckdb` (agregação semanal em baixo consumo de memória sobre arquivos Parquet), `openpyxl`.
- **Integração e Coleta:** `SQLAlchemy`, `psycopg2-binary`, `python-dotenv`, `requests`, `beautifulsoup4` (automação de formulários TabNet/DATASUS, downloads resumíveis via HTTP `Range` e APIs REST/OData).
- **Visualização e BI:** Tableau Public (painel interativo multipáginas conectado à constelação de fatos).

---

## 3. Estrutura do Repositório

```text
DW_Dengue/
├── docs/
│   └── preview_observatorio.png  # Prévia visual do painel no Tableau Public
├── sql/
│   └── schema.sql                # DDL completo: dimensões, fatos, índices OLAP e views
├── etl_dw_dengue.ipynb           # Pipeline ETL unificado, idempotente e documentado
├── requirements.txt              # Dependências Python do projeto
├── .env.example                  # Modelo de configuração da string de conexão
├── .gitignore                    # Bloqueia .env e pastas de dados brutos pesados
└── README.md                     # Documentação do projeto
```

> **Nota sobre dados brutos:** As pastas `dados_dengue/`, `dados_era5/` e `dados_indicadores/` não são versionadas no Git devido ao alto volume de dados (gigabytes). O `.gitignore` garante que nem esses arquivos nem o `.env` com credenciais locais sejam enviados ao repositório. Os dados consolidados podem ser baixados diretamente pelo [Zenodo](https://doi.org/10.5281/zenodo.24680132).

---

## 4. Como Reproduzir o Projeto

### Pré-requisitos
- Python 3.10 ou superior
- PostgreSQL instalado e em execução

### Passo a passo

1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/](https://github.com/)<seu-usuario>/<nome-do-repositorio>.git
   cd DW_Dengue
   ```

2. **Crie um ambiente virtual (recomendado) e instale as dependências:**
   ```bash
   python -m venv .venv
   # Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   # Linux/macOS:
   source .venv/bin/activate

   pip install -r requirements.txt
   ```

3. **Crie o banco de dados vazio no PostgreSQL:**
   ```sql
   CREATE DATABASE dw_dengue;
   ```

4. **Configure as variáveis de ambiente:**
   Copie o arquivo `.env.example` para `.env` na raiz do projeto e informe sua string de conexão local:
   ```env
   DATABASE_URL=postgresql+psycopg2://usuario:senha@localhost:5432/dw_dengue
   ```

5. **Disponibilize os arquivos locais não automatizados via API:**
   - `dados_dengue/` — CSVs anuais de notificações de dengue do SINAN (`DENGBR10.csv` a `DENGBR25.csv`).
   - `dados_indicadores/despesas/` — CSV exportado do SIOPS (`dados_SIOPS.csv`).
   - `dados_indicadores/snis/` — CSV da série histórica do SNIS (2010–2022).
   - `dados_indicadores/sinisa/` — Planilhas `.xlsx` municipais de Água e Esgoto do SINISA (2023–2024).

   *(As bases do IBGE, SUS, Zenodo/ERA5-Land (`brclim`), Ipeadata e TabNet/DATASUS — SIM, SINASC, CNES UBS e CNES ACS — são baixadas automaticamente pelo notebook.)*

6. **Execute o pipeline:**
   Abra `etl_dw_dengue.ipynb` no VS Code ou Jupyter e execute as células em ordem (**Seção 0** até **Seção 6**).

---

## 5. Exemplo de Consulta Analítica (SQL)

Top 10 municípios do Espírito Santo (`ES`) com maior taxa de incidência de dengue por 100 mil habitantes em 2024:

```sql
SELECT
    cidade,
    regional,
    populacao,
    total_notificacoes,
    total_obitos,
    taxa_incidencia_100k,
    despesas,
    ubs,
    acs
FROM vw_dengue_anual_municipio
WHERE uf = 'ES'
  AND ano = 2024
ORDER BY taxa_incidencia_100k DESC NULLS LAST
LIMIT 10;
```

---

## 6. Fontes de Dados e Referências

| Domínio | Base / Órgão | Coleta no Pipeline | Referência / Acesso |
| :--- | :--- | :--- | :--- |
| **Localidades** | IBGE — API de Localidades | Automática (REST API) | [servicodados.ibge.gov.br/api/v1/localidades](https://servicodados.ibge.gov.br/api/v1/localidades/municipios) |
| **Regiões de Saúde** | Ministério da Saúde / OpenDataSUS | Automática (ZIP/CSV) | [OpenDataSUS — Macrorregiões e Regiões de Saúde](https://opendatasus.saude.gov.br/) |
| **Dengue (Notificações e Óbitos)** | SINAN / DATASUS (`DENGBR`) | Local (`dados_dengue/`) | [DATASUS / OpenDataSUS — SINAN Dengue](https://datasus.saude.gov.br/transferencia-de-arquivos/) |
| **Clima Municipal** | ERA5-Land — Indicadores Zonais Municipais (`brclim` / Copernicus ECMWF) | Automática (API Zenodo + DuckDB) | Saldanha, R., Akbarinia, R., Pedroso, M., Ribeiro, M., Cardoso, C., Pena, E., Valiati, V., & Barcellos, C. (2024). *Zonal statistics datasets of climate indicators for Brazilian municipalities*. Environmental Data Science. [Zenodo Community `brclim`](https://zenodo.org/communities/brclim) |
| **População e PIB Municipal** | IBGE / SIDRA (Censos 2010/2022, EstimaPop, PIB) | Automática (API SIDRA) | [apisidra.ibge.gov.br](https://apisidra.ibge.gov.br/) (Tabelas 202, 4714, 6579 e 5938) |
| **IDHM e Índice de Gini** | Atlas do Desenvolvimento Humano / Ipeadata | Automática (API OData4) | [ipeadata.gov.br/api/odata4](http://www.ipeadata.gov.br/api/odata4) (`ADH_IDHM`, `ADH_GINI`) |
| **Mortalidade Infantil** | SIM (Óbitos Infantis) e SINASC (Nascidos Vivos) | Automática (TabNet/DATASUS) | [tabnet.datasus.gov.br](http://tabnet.datasus.gov.br/) |
| **Estrutura de Saúde (UBS e ACS)** | CNES — Estabelecimentos e Profissionais (CBO 515105) | Automática (TabNet/DATASUS) | [tabnet.datasus.gov.br](http://tabnet.datasus.gov.br/) |
| **Despesas em Saúde** | SIOPS — Ministério da Saúde (Indicador 2.1, R$/hab) | Local (`dados_indicadores/despesas/`) | [SIOPS — Sistema de Informações sobre Orçamentos Públicos em Saúde](https://www.gov.br/saude/pt-br/acesso-a-informacao/siops) |
| **Saneamento e Urbanização** | SNIS (≤ 2022) e SINISA (2023–2024) — Ministério das Cidades | Local (`snis/` e `sinisa/`) | [SNIS](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/snis) / [SINISA](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa) |

### Notas Metodológicas
- **Compatibilização IBGE (6 vs. 7 dígitos):** Sistemas legados do DATASUS (SINAN, SIM, SINASC, CNES) utilizam os 6 primeiros dígitos do código municipal (sem o dígito verificador). O pipeline realiza o cruzamento padronizado com a chave oficial de 7 dígitos da `d_localidade`.
- **Homogeneidade Climática (ERA5-Land):** Toda a série 2010–2025 de `f_clima` utiliza exclusivamente os indicadores zonais municipais derivados do ERA5-Land (`brclim`/Zenodo), adotando a **média espacial (`mean`)** dentro do polígono municipal para todas as variáveis e a **temperatura média diária nativa** (`2m_temperature_mean`). A agregação por semana epidemiológica (padrão SINAN/CDC, domingo a sábado) aplica `SUM` para precipitação, `MAX`/`MIN` para extremos térmicos e `AVG` para temperatura média e umidade relativa.
- **Interpolação Populacional (2023):** Como o IBGE não publicou a EstimaPop para 2023, a população municipal desse ano é estimada pela média aritmética entre o Censo 2022 e a EstimaPop 2024.
- **Transição SNIS → SINISA e Lacunas Oficiais:** A série de abastecimento de água e esgotamento sanitário utiliza o SNIS até 2022 e os indicadores oficiais do SINISA (`IAG0001` e `IES0001`) em 2023–2024, com teto metodológico de 100%. Valores ainda não consolidados oficialmente (como PIB Municipal nos anos mais recentes, IDHM/Gini censitários e SINISA 2025) são mantidos como `NULL` sem imputação artificial.
- **Migração do Espírito Santo (2020+):** A partir de 2020, o estado do Espírito Santo migrou suas notificações de dengue do SINAN para o sistema próprio e-SUS VS, gerando sub-registro expressivo na base nacional do SINAN a partir desse período.

---

## 7. Visualização Interativa — Observatório da Dengue (Tableau Public)

[![Tableau Public](https://img.shields.io/badge/Tableau_Public-Observat%C3%B3rio_da_Dengue-E97627?style=for-the-badge&logo=tableau&logoColor=white)](https://public.tableau.com/shared/TZGPPN9F9?:display_count=n&:origin=viz_share_link)

Para facilitar a exploração dos dados integrados no `dw_dengue` (2010–2025) por pesquisadores e gestores de saúde, foi desenvolvido um painel interativo publicado no **Tableau Public**. A interface consome diretamente a arquitetura em **Constelação de Fatos** (notificações, indicadores municipais e clima) e organiza a navegação em cinco módulos inspirados no modelo de Donabedian adaptado à vigilância epidemiológica.

> **Acesso direto:** [Abrir Observatório da Dengue no Tableau Public](https://public.tableau.com/shared/TZGPPN9F9?:display_count=n&:origin=viz_share_link)

![Prévia do Observatório da Dengue](docs/preview_observatorio.png)

### Estrutura dos Painéis

| Página | Eixo Analítico | Principais Recursos e Visualizações |
| :--- | :--- | :--- |
| **1. Panorama** | Desfechos Epidemiológicos | Cartões de KPIs nacionais, mapa coroplético municipal dinâmico (incidência, mortalidade, letalidade e notificações) e análise de quadrante/desempenho territorial. |
| **2. Contexto e Estrutura** | Determinantes Socioambientais e Saúde | Cruzamento dinâmico de 10 indicadores estruturais (saneamento, IDHM, Gini, PIB per capita, UBS, ACS, despesas em saúde) contra desfechos da dengue via mapa, comparativo regional e dispersão com regressão linear ($R^2$ e p-valor). |
| **3. Perfil e Sazonalidade** | Dinâmica Temporal e Demográfica | Série histórica anual (2010–2025) com eixo duplo (volume × letalidade), curva sazonal por Semana Epidemiológica e Estação, pirâmide etária por sexo e taxa de letalidade por faixa etária. |
| **4. Dinâmica Climática** | Variáveis Meteorológicas | Seletor dinâmico para temperaturas (média, máxima e mínima), precipitação e umidade relativa (ERA5-Land), com mapa municipal, defasagem semanal (*lag* climático × notificações) e série interanual. |
| **5. Governança e Metodologia** | Transparência e Reprodutibilidade | Documentação da arquitetura dimensional, inventário das fontes integradas, glossário de fórmulas/agregações, limitações metodológicas e licença aberta (**CC BY 4.0**). |

### Recursos de Interatividade e Notas Técnicas

- **Filtros Globais Sincronizados:** `Ano`, `Macrorregião`, `UF`, `Regional de Saúde` e `Cidade` atuam de forma integrada entre as páginas analíticas, além de filtragem cruzada por clique nos mapas.
- **Parâmetros Dinâmicos:** permitem alternar métricas epidemiológicas, determinantes estruturais, variáveis climáticas e o limiar mínimo de casos (*corte de casos*) para evitar distorções na letalidade de municípios com baixo volume de notificações.
- **Rigidez de Agregação:** indicadores estruturais e climáticos são agregados pela **média** no recorte selecionado para evitar somas cumulativas artificiais entre anos ou municípios.
- **Ressalva Metodológica (ES 2020+):** a migração das notificações do Espírito Santo do SINAN para o e-SUS VS a partir de 2020 está sinalizada nas notas de rodapé e na página de Governança.

---

## 8. Acesso aos Dados, Licença e Citação

O conjunto de dados consolidado do `dw_dengue` (tabelas fato e dimensões em formato aberto, acompanhadas do dicionário de dados) está arquivado de forma permanente no **Zenodo** sob a licença **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)**, permitindo reutilização e adaptação mediante atribuição.

- **Dataset no Zenodo (DOI):** [https://doi.org/10.5281/zenodo.24680132](https://doi.org/10.5281/zenodo.24680132)
- **Painel Interativo (Tableau Public):** [Observatório da Dengue (2010–2025)](https://public.tableau.com/shared/TZGPPN9F9?:display_count=n&:origin=viz_share_link)

Se utilizar este repositório, o painel ou a base de dados em pesquisas ou publicações, cite como:

```bibtex
@dataset{santos_2026_dw_dengue,
  author       = {Santos, Felipe Duque dos},
  title        = {dw\_dengue: Data Warehouse Municipal de Dengue, Determinantes Socioambientais e Clima no Brasil (2010–2025)},
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.24680132},
  url          = {[https://doi.org/10.5281/zenodo.24680132](https://doi.org/10.5281/zenodo.24680132)}
}
```