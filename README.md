# Data Warehouse Dengue Brasil (`dw_dengue`)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25534859.svg)](https://doi.org/10.5281/zenodo.25534859)
[![Tableau Public](https://img.shields.io/badge/Tableau%20Public-Observat%C3%B3rio%20da%20Dengue-E97627)](https://public.tableau.com/shared/ZJWQ6FZ4Y?:display_count=n&:origin=viz_share_link)
[![Dados: CC BY 4.0](https://img.shields.io/badge/Dados-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Código: MIT](https://img.shields.io/badge/C%C3%B3digo-MIT-blue.svg)](LICENSE)

> **Versão desta documentação:** 1.0.1  
> **Escopo:** dengue, 2010–2025  
> **Status:** versão 1 encerrada  
> **DOI do conjunto de dados:** https://doi.org/10.5281/zenodo.25534859
>
> Esta versão corresponde ao modelo original centrado em dengue. A versão 2.0.0, em desenvolvimento, ampliará o escopo para dengue, zika e chikungunya e terá um esquema incompatível com o modelo descrito neste README.

Pipeline **ETL ponta a ponta** e modelagem multidimensional (**constelação de fatos**) em **PostgreSQL**, integrando notificações e óbitos de dengue, variáveis meteorológicas semanais e indicadores socioeconômicos, estruturais e de saneamento dos **5.571 municípios brasileiros (2010–2025)**.

---

## 1. Arquitetura e modelagem dimensional

O banco de dados (`sql/schema.sql`) foi projetado para consultas analíticas (**OLAP**), com índices nas chaves estrangeiras e nos atributos de filtro frequente (`uf`, `regional` e `ano`), além de *views* pré-agregadas que evitam a duplicação de métricas entre tabelas fato de granularidades distintas.

A definição detalhada das tabelas, atributos, tipos e regras de negócio está no [Dicionário de Dados](DICIONARIO_DE_DADOS.md).

### Dimensões conformadas

| Tabela | Grão / descrição | Volume |
| --- | --- | ---: |
| `d_localidade` | Municípios oficiais do IBGE (código de 7 dígitos), enriquecidos com a região de saúde do SUS | 5.571 |
| `d_tempo` | Calendário epidemiológico com ano, mês, semana epidemiológica (1–53) e estação do ano, de 2010 a 2025 | — |
| `d_perfil` | Combinações válidas de sexo (`M`, `F`, `I`), faixa etária (19 faixas ordenadas) e situação gestacional (`S`, `N`, `A`, `I`) | 153 |

### Tabelas fato

| Tabela | Grão | Principais métricas | Período nominal |
| --- | --- | --- | --- |
| `f_notificacao_dengue` | Município × semana epidemiológica × perfil | `qtd_notificacoes`, `obito` | 2010–2025 |
| `f_clima` | Município × semana epidemiológica | `precipitacao_mm`, `temperatura_media`, `temperatura_maxima`, `temperatura_minima`, `umidade_relativa` | 2010–2025 |
| `f_indicadores_municipais` | Município × ano | `populacao`, `pib_per_capita`, `idhm`, `indice_gini`, `mortalidade_infantil`, `acs`, `ubs`, `despesas`, `abast_agua`, `esgoto`, `populacao_urbana` | 2010–2025 |

> **Disponibilidade dos indicadores:** 2010–2025 é o período nominal de `f_indicadores_municipais`. A disponibilidade efetiva varia por indicador, conforme a periodicidade e o calendário de publicação de cada fonte. Valores ainda não publicados ou não consolidados oficialmente são mantidos como `NULL`, sem imputação artificial.

### Views analíticas

- **`vw_dengue_anual_municipio`:** cruza notificações e óbitos pré-agregados por ano com os 11 campos de `f_indicadores_municipais` — população e 10 indicadores municipais — e calcula a taxa de incidência por 100 mil habitantes (`taxa_incidencia_100k`).
- **`vw_dengue_semanal_clima`:** cruza notificações e óbitos agregados por semana epidemiológica com as variáveis meteorológicas de `f_clima`, preservando semanas com zero casos.

---

## 2. Tecnologias utilizadas

- **Banco de dados:** PostgreSQL, com DDL, índices OLAP, *views* analíticas e carga em lote via `COPY` e `ON CONFLICT DO UPDATE` / `TRUNCATE` transacional.
- **Linguagem e ETL:** Python 3.13 e Jupyter Notebook (`etl_dw_dengue.ipynb`).
- **Processamento de dados:** `pandas`, `numpy`, `duckdb` — para agregação semanal em baixo consumo de memória sobre arquivos Parquet — e `openpyxl`.
- **Integração e coleta:** `SQLAlchemy`, `psycopg2-binary`, `python-dotenv`, `requests` e `beautifulsoup4`, para automação de formulários TabNet/DATASUS, downloads resumíveis via HTTP `Range` e acesso a APIs REST/OData.
- **Visualização e BI:** Tableau Public, com painel interativo multipáginas conectado à constelação de fatos.

---

## 3. Estrutura do repositório

```text
Data-Warehouse-Dengue-Brasil/
├── docs/
│   └── preview_observatorio.png  # Prévia visual do painel no Tableau Public
├── sql/
│   └── schema.sql                # DDL: dimensões, fatos, índices OLAP e views
├── DICIONARIO_DE_DADOS.md        # Definição das tabelas, atributos e regras
├── etl_dw_dengue.ipynb           # Pipeline ETL unificado e documentado
├── requirements.txt              # Dependências Python do projeto
├── .env.example                  # Modelo de configuração da conexão
├── .gitignore                    # Bloqueia .env e pastas de dados brutos pesados
├── LICENSE                       # Licença MIT do código
└── README.md                     # Documentação do projeto
```

> **Nota sobre dados brutos:** as pastas `dados_dengue/`, `dados_era5/` e `dados_indicadores/` não são versionadas no Git devido ao alto volume de dados. O `.gitignore` evita que esses arquivos e o `.env`, com credenciais locais, sejam enviados ao repositório. Os dados consolidados podem ser baixados pelo [Zenodo](https://doi.org/10.5281/zenodo.24680132).

---

## 4. Como reproduzir o projeto

### Pré-requisitos

- Python 3.13;
- PostgreSQL instalado e em execução;
- arquivos locais indicados no passo 6, para as fontes não automatizadas via API.

### Passo a passo

1. **Clone o repositório:**

   ```bash
   git clone https://github.com/felipeduque591/Data-Warehouse-Dengue-Brasil.git
   cd Data-Warehouse-Dengue-Brasil
   ```

2. **Crie um ambiente virtual e instale as dependências:**

   ```bash
   python -m venv .venv
   ```

   No Windows (PowerShell):

   ```powershell
   .venv\Scripts\Activate.ps1
   ```

   No Linux/macOS:

   ```bash
   source .venv/bin/activate
   ```

   Com o ambiente ativado, instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

3. **Crie o banco de dados vazio no PostgreSQL:**

   ```sql
   CREATE DATABASE dw_dengue;
   ```

4. **Crie a estrutura do data warehouse:**

   Execute o arquivo `sql/schema.sql` no banco `dw_dengue` recém-criado. Esse arquivo cria as dimensões, as tabelas fato, os índices e as *views* analíticas.

5. **Configure as variáveis de ambiente:**

   Copie `.env.example` para `.env` na raiz do projeto e informe a string de conexão local. Exemplo de formato:

   ```dotenv
   DATABASE_URL=postgresql+psycopg2://usuario:senha@localhost:5432/dw_dengue
   ```

   Substitua `usuario` e `senha` pelas credenciais do seu PostgreSQL local. O arquivo `.env` não deve ser versionado.

6. **Disponibilize os arquivos locais não automatizados via API:**

   - `dados_dengue/` — CSVs anuais de notificações de dengue do SINAN (`DENGBR10.csv` a `DENGBR25.csv`);
   - `dados_indicadores/despesas/` — CSV exportado do SIOPS (`dados_SIOPS.csv`);
   - `dados_indicadores/snis/` — CSV da série histórica do SNIS (2010–2022);
   - `dados_indicadores/sinisa/` — planilhas `.xlsx` municipais de água e esgoto do SINISA (2023–2024).

   As bases do IBGE, do SUS, do Zenodo/ERA5-Land (`brclim`), do Ipeadata e do TabNet/DATASUS — SIM, SINASC, CNES UBS e CNES ACS — são baixadas automaticamente pelo notebook.

7. **Execute o pipeline:**

   Abra `etl_dw_dengue.ipynb` no VS Code ou no Jupyter e execute as células em ordem, da **Seção 0** até a **Seção 6**.

---

## 5. Exemplo de consulta analítica (SQL)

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

## 6. Fontes de dados e referências

| Domínio | Base / órgão | Coleta no pipeline | Referência / acesso |
| --- | --- | --- | --- |
| **Localidades** | IBGE — API de Localidades | Automática (REST API) | [API de Localidades do IBGE](https://servicodados.ibge.gov.br/api/v1/localidades/municipios) |
| **Regiões de saúde** | Ministério da Saúde / OpenDataSUS | Automática (ZIP/CSV) | [OpenDataSUS](https://opendatasus.saude.gov.br/) — macrorregiões e regiões de saúde |
| **Dengue (notificações e óbitos)** | SINAN / DATASUS (`DENGBR`) | Local (`dados_dengue/`) | [DATASUS — transferência de arquivos](https://datasus.saude.gov.br/transferencia-de-arquivos/) |
| **Clima municipal** | ERA5-Land — indicadores zonais municipais (`brclim` / Copernicus ECMWF) | Automática (API Zenodo + DuckDB) | Saldanha, R. et al. (2024). *Zonal statistics datasets of climate indicators for Brazilian municipalities*. Environmental Data Science. [Comunidade `brclim` no Zenodo](https://zenodo.org/communities/brclim) |
| **População e PIB municipal** | IBGE / SIDRA (Censos 2010/2022, EstimaPop e PIB) | Automática (API SIDRA) | [API SIDRA](https://apisidra.ibge.gov.br/) — tabelas 202, 4714, 6579 e 5938 |
| **IDHM e índice de Gini** | Atlas do Desenvolvimento Humano / Ipeadata | Automática (API OData4) | [Ipeadata OData4](http://www.ipeadata.gov.br/api/odata4) — séries `ADH_IDHM` e `ADH_GINI` |
| **Mortalidade infantil** | SIM (óbitos infantis) e SINASC (nascidos vivos) | Automática (TabNet/DATASUS) | TabNet/DATASUS |
| **Estrutura de saúde (UBS e ACS)** | CNES — estabelecimentos e profissionais (CBO 515105) | Automática (TabNet/DATASUS) | TabNet/DATASUS |
| **Despesas em saúde** | SIOPS — Ministério da Saúde (indicador 2.1, R$/hab) | Local (`dados_indicadores/despesas/`) | [SIOPS](https://www.gov.br/saude/pt-br/acesso-a-informacao/siops) |
| **Saneamento e urbanização** | SNIS (até 2022) e SINISA (2023–2024) — Ministério das Cidades | Local (`snis/` e `sinisa/`) | [SNIS](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/snis) / [SINISA](https://www.gov.br/cidades/pt-br/acesso-a-informacao/acoes-e-programas/saneamento/sinisa) |

### Notas metodológicas

- **Compatibilização IBGE (6 vs. 7 dígitos):** sistemas legados do DATASUS (SINAN, SIM, SINASC e CNES) utilizam os seis primeiros dígitos do código municipal, sem o dígito verificador. O pipeline realiza o cruzamento padronizado com a chave oficial de sete dígitos de `d_localidade`.
- **Homogeneidade climática (ERA5-Land):** toda a série 2010–2025 de `f_clima` utiliza exclusivamente os indicadores zonais municipais derivados do ERA5-Land (`brclim`/Zenodo), adotando a **média espacial (`mean`)** dentro do polígono municipal para todas as variáveis e a **temperatura média diária nativa** (`2m_temperature_mean`). A agregação por semana epidemiológica (padrão SINAN/CDC, de domingo a sábado) aplica `SUM` para precipitação, `MAX`/`MIN` para extremos térmicos e `AVG` para temperatura média e umidade relativa.
- **Interpolação populacional (2023):** como o IBGE não publicou a EstimaPop para 2023, a população municipal desse ano é estimada pela média aritmética entre o Censo 2022 e a EstimaPop 2024.
- **Transição SNIS → SINISA e lacunas oficiais:** a série de abastecimento de água e esgotamento sanitário utiliza o SNIS até 2022 e os indicadores oficiais do SINISA (`IAG0001` e `IES0001`) em 2023–2024, com teto metodológico de 100%. Valores ainda não consolidados oficialmente — como PIB municipal dos anos mais recentes, IDHM/Gini censitários e SINISA 2025 — são mantidos como `NULL`, sem imputação artificial.
- **Migração do Espírito Santo (2020+):** a partir de 2020, o Espírito Santo migrou suas notificações de dengue do SINAN para o sistema próprio e-SUS VS, gerando sub-registro expressivo na base nacional do SINAN a partir desse período. Essa quebra de comparabilidade deve ser considerada em qualquer análise temporal ou territorial que inclua o estado.

---

## 7. Visualização interativa — Observatório da Dengue (Tableau Public)

Para facilitar a exploração dos dados integrados no `dw_dengue` (2010–2025) por pesquisadores e gestores de saúde, foi desenvolvido um painel interativo publicado no **Tableau Public**. A interface consome a arquitetura em constelação de fatos — notificações, indicadores municipais e clima — e organiza a navegação em cinco módulos inspirados no modelo de Donabedian adaptado à vigilância epidemiológica.

> **Acesso direto:** [Abrir o Observatório da Dengue no Tableau Public](https://public.tableau.com/shared/ZJWQ6FZ4Y?:display_count=n&:origin=viz_share_link)

![Prévia do Observatório da Dengue](docs/preview_observatorio.png)

### Estrutura dos painéis

| Página | Eixo analítico | Principais recursos e visualizações |
| --- | --- | --- |
| **1. Panorama** | Desfechos epidemiológicos | Cartões de KPIs nacionais, mapa coroplético municipal dinâmico (incidência, mortalidade, letalidade e notificações) e análise de quadrante/desempenho territorial |
| **2. Contexto e estrutura** | Determinantes socioambientais e saúde | Cruzamento dinâmico de 10 indicadores municipais — saneamento, IDHM, Gini, PIB per capita, UBS, ACS e despesas em saúde — contra desfechos da dengue, por meio de mapa, comparativo regional e dispersão com regressão linear ($R^2$ e p-valor) |
| **3. Perfil e sazonalidade** | Dinâmica temporal e demográfica | Série histórica anual (2010–2025) com eixo duplo (volume × letalidade), curva sazonal por semana epidemiológica e estação, pirâmide etária por sexo e taxa de letalidade por faixa etária |
| **4. Dinâmica climática** | Variáveis meteorológicas | Seletor dinâmico para temperaturas (média, máxima e mínima), precipitação e umidade relativa (ERA5-Land), com mapa municipal, defasagem semanal (*lag* climático × notificações) e série interanual |
| **5. Governança e metodologia** | Transparência e reprodutibilidade | Documentação da arquitetura dimensional, inventário das fontes integradas, glossário de fórmulas/agregações, limitações metodológicas e licença aberta dos dados (**CC BY 4.0**) |

### Recursos de interatividade e notas técnicas

- **Filtros globais sincronizados:** `Ano`, `UF`, `Regional de Saúde` e `Cidade` atuam de forma integrada entre as páginas analíticas, além da filtragem cruzada por clique nos mapas.
- **Parâmetros dinâmicos:** permitem alternar métricas epidemiológicas, determinantes estruturais, variáveis climáticas e o limiar mínimo de casos (*corte de casos*), para evitar distorções na letalidade de municípios com baixo volume de notificações.
- **Agregação de indicadores:** indicadores estruturais e climáticos são agregados pela **média** no recorte selecionado, para evitar somas cumulativas artificiais entre anos ou municípios.
- **Ressalva metodológica (ES 2020+):** a migração das notificações do Espírito Santo do SINAN para o e-SUS VS a partir de 2020 está sinalizada nas notas de rodapé e na página de governança do painel.

---

## 8. Acesso aos dados, licenças e citação

O conjunto de dados consolidado do `dw_dengue` — tabelas fato e dimensões em formato aberto, acompanhadas do dicionário de dados — está arquivado no **Zenodo**.

- **Conjunto de dados no Zenodo (DOI):** https://doi.org/10.5281/zenodo.25534859
- **Painel interativo (Tableau Public):** [Observatório da Dengue (2010–2025)](https://public.tableau.com/shared/ZJWQ6FZ4Y?:display_count=n&:origin=viz_share_link)

### Licenças

- **Código-fonte e scripts:** licença [MIT](LICENSE).
- **Dados consolidados publicados no Zenodo:** licença [Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/), permitindo reutilização e adaptação mediante atribuição.

As licenças acima não alteram os termos de uso das bases originais mantidas pelos respectivos órgãos e instituições.

### Como citar

Se utilizar este repositório, o painel ou a base de dados em pesquisas ou publicações, cite como:

```bibtex
@dataset{santos_2026_dw_dengue,
  author    = {Santos, Felipe Duque dos},
  title     = {DW Dengue Brasil: Data Warehouse Multidimensional de Dengue, Clima (ERA5-Land) e Indicadores Municipais (2010--2025)},
  version   = {1.0.1},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.25534859},
  url       = {https://doi.org/10.5281/zenodo.25534859}
}
```

---

## 9. Histórico de versões

### v1.0.1 — dezembro de 2026

- Atualização documental de fechamento da versão 1.
- Identificação explícita do escopo, do status encerrado e da transição para a futura versão 2.0.0.
- Correções no comando de clonagem, na ativação do ambiente virtual e no BibTeX.
- Padronização das informações sobre Python, estrutura do repositório, disponibilidade dos indicadores, contagem de indicadores e licenças do código e dos dados.
- Revisão do DICIONARIO_DE_DADOS.md contra o sql/schema.sql, com tipos, precisões, restrições, índices e colunas das views detalhados.
- Nenhuma alteração nos dados consolidados, no esquema dimensional ou no pipeline ETL.

### v1.0.0 — 2026

- Primeira versão pública do `dw_dengue`.
- Modelo dimensional centrado em dengue, clima municipal e indicadores municipais, com cobertura nominal de 2010 a 2025.
- Pipeline ETL em Python, esquema PostgreSQL, *views* analíticas, dicionário de dados, conjunto de dados publicado no Zenodo e painel Observatório da Dengue no Tableau Public.
